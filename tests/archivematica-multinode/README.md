# Archivematica multinode test

The test installs the Storage Service and an Archivematica pipeline on
different hosts and runs four MCPClient instances on the pipeline host. It
then processes four transfers at the same time, one for each instance, and
checks that the Storage Service host stores the resulting AIPs.

The installation follows the "Deploy separate SS and pipeline" procedure of
the `archivematica-src` role. The hosts do not share storage: the Storage
Service reaches the shared directory of the pipeline over SSH, through a
pipeline local filesystem space.

The hosts are Podman containers on one Compose network:

- `storage-service` runs MySQL, Nginx and the Storage Service. It also holds
  the transfer source and the AIP store.
- `pipeline` runs MySQL, Elasticsearch, Gearman, ClamAV, Nginx, the
  dashboard, MCPServer and the MCPClient instances.

Ansible reaches both hosts through SSH ports published on localhost, so it
cannot resolve the names the hosts use for each other. The role needs that
for one task, the scan of the SSH host key of the pipeline, and
`../common/prepare-ansible-roles` makes the Storage Service host run that
scan instead.

## Software requirements

- Podman
- uv
- curl
- jq

## Tested environments

The workflow runs the test on each of these operating systems:

- Ubuntu 24.04
- Ubuntu 26.04
- Rocky Linux 9

It installs the `qa/1.x` branch of Archivematica and the `qa/0.x` branch of
the Storage Service. Both hosts of an environment run the same operating
system.

## Installing Ansible

Create the virtual environment with the locked Python requirements and
activate it:

```shell
uv sync --locked
source .venv/bin/activate
```

## Starting the Compose environment

Copy your SSH public key as the `ssh_pub_key` file next to the Compose file:

```shell
cp $HOME/.ssh/id_rsa.pub ssh_pub_key
```

Set the Docker image and tag to use for both hosts:

```shell
export DOCKER_IMAGE_NAME=ubuntu
export DOCKER_IMAGE_TAG=26.04
```

Start the Compose services:

```shell
podman-compose up --detach
```

## Installing the Ansible roles

Install the playbook requirements:

```shell
../common/prepare-ansible-roles requirements.yml
```

## Installing the Storage Service

Run the Storage Service playbook without the tasks that connect it to the
pipeline, which does not exist yet:

```shell
export ANSIBLE_HOST_KEY_CHECKING=False
ansible-playbook -i inventory.yml storage-service.yml \
    --skip-tags amsrc-remote-pipeline \
    -v
```

## Installing the pipeline

Run the pipeline playbook. It registers the pipeline in the Storage Service:

```shell
export ANSIBLE_HOST_KEY_CHECKING=False
ansible-playbook -i inventory.yml pipeline.yml \
    -v
```

## Connecting the Storage Service to the pipeline

Run the tasks of the Storage Service playbook that were skipped before:

```shell
export ANSIBLE_HOST_KEY_CHECKING=False
ansible-playbook -i inventory.yml storage-service.yml \
    --tags amsrc-remote-pipeline \
    -v
```

They authorize the SSH key of the Storage Service in the pipeline host,
create the pipeline local filesystem space and move the currently processing
location of the pipeline to that space.

## Testing the installation

Check the Archivematica and Storage Service APIs:

```shell
../common/check-archivematica-apis
```

Check that the four MCPClient instances are running and have workers
registered in Gearman:

```shell
./check-mcpclient-instances
```

## Testing the transfers

MCPServer processes as many packages at once as there are MCPClient
instances. Start a transfer for each instance from the sample data of the
Storage Service host:

```shell
TRANSFER_UUIDS=()
for instance in 1 2 3 4; do
    TRANSFER_UUIDS+=("$(./start-transfer "multinode-test-${instance}")")
done
```

Wait for the transfers and resulting SIPs to finish:

```shell
for transfer_uuid in "${TRANSFER_UUIDS[@]}"; do
    ../common/wait-for-archivematica-transfer "$transfer_uuid"
done
```

Check that the Storage Service host stores the AIPs and that their fixity
checks pass:

```shell
for transfer_uuid in "${TRANSFER_UUIDS[@]}"; do
    ./check-stored-aip "$transfer_uuid"
done
```

Check that every job of the transfers and of their SIPs completed.
Archivematica reports a transfer or a SIP as complete even when some of its
jobs failed, for example when a normalization command fails:

```shell
for transfer_uuid in "${TRANSFER_UUIDS[@]}"; do
    ./check-jobs "$transfer_uuid"
done
```

## Inspecting the hosts

Open a shell on a host:

```shell
podman-compose exec --user root pipeline bash
podman-compose exec --user root storage-service bash
```

Collect the container, journal and application logs of both hosts:

```shell
../common/collect-test-logs logs pipeline storage-service
```

## Removing the Compose environment

```shell
podman-compose down
```

Remove the environment before testing another operating system, because the
hosts keep what the previous installation left.

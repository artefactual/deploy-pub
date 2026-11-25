# Archivematica multinode test

The test installs the Storage Service and an Archivematica pipeline on
different hosts and runs four MCPClient instances on the pipeline host. It
then processes four transfers at the same time, one for each instance, and
checks that the Storage Service host stores the resulting AIPs.

## Software requirements

- Podman
- uv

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

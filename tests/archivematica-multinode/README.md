# Archivematica multinode test

The test installs the Storage Service and an Archivematica pipeline on
different hosts and runs four MCPClient instances on the pipeline host. It
then processes four transfers at the same time, one for each instance, and
checks that the Storage Service host stores the resulting AIPs.

## Software requirements

- uv

## Installing Ansible

Create the virtual environment with the locked Python requirements and
activate it:

```shell
uv sync --locked
source .venv/bin/activate
```

### The `delete` sub-command
```
usage: delete [-h] [-s SERVER [SERVER ...]] [-v VOLUME [VOLUME ...]]
              [{hosts,volume}]

The 'delete' sub-command will let you delete nvmesh objects in your cluster or
nvmesh-shell runtime environment. E.g. 'delete hosts' will delete host/server
entries in your nvmesh-shell environment and 'delete volume' will delete NVmesh
volumes in your NVMesh cluster

positional arguments:
  {hosts,volume}        Delete hosts/servers to this shell environment or NVMesh
                        in the NVMesh cluster

optional arguments:
  -h, --help            show this help message and exit
  -s SERVER [SERVER ...], --server SERVER [SERVER ...]
                        Specify a single server or a list of servers.
  -v VOLUME [VOLUME ...], --volume VOLUME [VOLUME ...]
                        Specify a single volume or a list of volumes.
```
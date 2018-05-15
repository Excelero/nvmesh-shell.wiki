### The `delete` sub-command
```
usage: delete [-h] [-s SERVER [SERVER ...]] [{hosts}]

The 'delete' sub-command will let you delete nvmesh objects in your cluster or
nvmesh-shell runtime environment. E.g. 'delete hosts' will delete host/server
entries in your nvmesh-shell environment.

positional arguments:
  {hosts}               Add hosts/servers to this shell environment

optional arguments:
  -h, --help            show this help message and exit
  -s SERVER [SERVER ...], --server SERVER [SERVER ...]
                        Specify a single server or a list of servers.
```
### The `detach` subcommand
```
usage: detach [-h] -c CLIENT [CLIENT ...] -v VOLUME [VOLUME ...]

The 'detach' sub-command will let you detach NVMesh volumes in your NVMesh
cluster.

optional arguments:
  -h, --help            show this help message and exit
  -c CLIENT [CLIENT ...], --client CLIENT [CLIENT ...]
                        Specify a single server or a space seprataed list of
                        servers.
  -v VOLUME [VOLUME ...], --volume VOLUME [VOLUME ...]
                        Specify a single volume or a space seprataed list of
                        volumes.
```
Example: `detach -v all -c all` will detach all volumes on all clients in the NVMesh cluster.
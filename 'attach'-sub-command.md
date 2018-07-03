### The `attach` subcommand
```usage: attach [-h] -c CLIENT [CLIENT ...] -v VOLUME [VOLUME ...]

The 'attach' sub-command will let you attach NVMesh volumes to the clients in
your NVMesh cluster.

optional arguments:
  -h, --help            show this help message and exit
  -c CLIENT [CLIENT ...], --client CLIENT [CLIENT ...]
                        Specify a single server or a space seprataed list of
                        servers.
  -v VOLUME [VOLUME ...], --volume VOLUME [VOLUME ...]
                        Specify a single volume or a space seprataed list of
                        volumes.
```

Example: `attach -v all -c all` will attach all volumes to all clients in the NVMesh cluster. 
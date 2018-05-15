### The `stop` subcommand
```
usage: stop [-h] [-d] [-g {True,False}] [-s SERVER [SERVER ...]]
            [{clients,targets,managers,cluster,mcm}]

The 'stop' sub-command will stop the selected NVMesh services on all managers,
targets, and clients. Or it will stop the entire NVMesh cluster. It uses SSH
connectivity to manage the NVMesh services. E.g. 'stop clients' will stop all
the NVMesh clients throughout the cluster.

positional arguments:
  {clients,targets,managers,cluster,mcm}
                        Specify the NVMesh service type you want to stop.

optional arguments:
  -h, --help            show this help message and exit
  -d, --details         List and view the service details.
  -g {True,False}, --graceful {True,False}
                        Graceful stop of all NVMesh targets in the cluster.
                        The default is set to 'True'
  -s SERVER [SERVER ...], --server SERVER [SERVER ...]
                        Specify a single or a list of managers, targets or
                        clients.
```
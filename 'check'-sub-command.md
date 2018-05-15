### The `check` sub-command

```
sage: check [-h] [-d] [-s SERVER [SERVER ...]]
             [{clients,targets,managers,cluster}]

The 'check' sub-command checks and let you list the status of the actual
NVMesh services running in your cluster. It is using SSH connectivity to the
NVMesh managers, clients and targets to verify the service status. E.g. 'check
targets' will check the NVMesh target services throughout the cluster.

positional arguments:
  {clients,targets,managers,cluster}
                        Specify where you want to check the NVMesh services
                        status.

optional arguments:
  -h, --help            show this help message and exit
  -d, --details         List and view the detailed service information.
  -s SERVER [SERVER ...], --server SERVER [SERVER ...]
                        Specify a single or a list of managers, targets or
                        clients.
```
### The `start` sub-command
```
usage: start [-h] [-d] [-s SERVER [SERVER ...]]
             [{clients,targets,managers,cluster,mcm}]

The 'start' sub-command will start the selected NVMesh services on all
managers, targets, and clients. Or it will start the entire NVMesh cluster. It
uses SSH connectivity to manage the NVMesh services. E.g. 'start cluster' will
start all the NVMesh services throughout the cluster.

positional arguments:
  {clients,targets,managers,cluster,mcm}
                        Specify the NVMesh service type you want to stop

optional arguments:
  -h, --help            show this help message and exit
  -d, --details         List and view the service details.
  -s SERVER [SERVER ...], --server SERVER [SERVER ...]
                        Specify a single or a list of servers.
```
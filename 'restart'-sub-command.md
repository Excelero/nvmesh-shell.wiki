### The `restart` sub-command
```
usage: restart [-h] [-d] [-g {True,False}] [-s SERVER [SERVER ...]]
               [{clients,targets,managers,cluster,mcm}]

The 'restart' sub-command will restart the selected NVMesh services on all
managers, targets, and clients. Or it will restart the entire NVMesh cluster.
It uses SSH connectivity to manage the NVMesh services. E.g. 'restart
managers' will restart the NVMesh management service.

positional arguments:
  {clients,targets,managers,cluster,mcm}
                        Specify the NVMesh service which you want to restart.

optional arguments:
  -h, --help            show this help message and exit
  -d, --details         List and view the service details.
  -g {True,False}, --graceful {True,False}
                        Restart with a graceful stop of the targets in the
                        cluster.The default is set to True
  -s SERVER [SERVER ...], --server SERVER [SERVER ...]
                        Specify a single or a list of servers.
```
# The `list` subcommand
```
usage: list [-h] [-a] [-c CLASSES [CLASSES ...]] [-d] [-j]
            [-s SERVERS [SERVERS ...]] [-t] [-v VOLUMES [VOLUMES ...]]
            [-p VPGS [VPGS ...]]
            [{cluster,targets,clients,volumes,manager,sshuser,apiuser,vpgs,driveclasses,targetclasses}]

positional arguments:
  {cluster,targets,clients,volumes,manager,sshuser,apiuser,vpgs,driveclasses,targetclasses}
                        Define/specify the NVMesh object you want to list or
                        view.

optional arguments:
  -h, --help            show this help message and exit
  -a, --all             List and view all NVMesh objects throughout the
                        cluster
  -c CLASSES [CLASSES ...], --classes CLASSES [CLASSES ...]
                        View a single or a list of NVMesh drive or target
                        classes.
  -d, --details         Show more details.
  -j, --json            Format output as JSON.
  -s SERVERS [SERVERS ...], --servers SERVERS [SERVERS ...]
                        List or view NVMesh objects of a single server or a
                        list of servers.
  -t, --tsv             Format output as tabulator separated values.
  -v VOLUMES [VOLUMES ...], --volumes VOLUMES [VOLUMES ...]
                        View a single volume or a list of volumes.
  -p VPGS [VPGS ...], --vpgs VPGS [VPGS ...]
                        View a single or a list of volume provisioning groups.
```
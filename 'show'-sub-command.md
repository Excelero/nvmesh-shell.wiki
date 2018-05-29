### The `show` subcommand
```
usage: list [-h] [-a] [-c CLASSES [CLASSES ...]] [-d] [-j]
            [-s SERVERS [SERVERS ...]] [-t] [-v VOLUMES [VOLUMES ...]]
            [-p VPGS [VPGS ...]]
            [{cluster,targets,clients,volumes,manager,sshuser,apiuser,vpgs,driveclasses,targetclasses}]

List and view specific Nvmesh objects and its properties. The 'list sub-command 
allows output in a table, tabulator separated value or JSON format. 
By default it will list all the objects and their properties in the cluster. 
E.g 'list targets' will list all targets.
In case you want to see the properties of only one or just a few you need to use the '-s' or '--server' option to
specify single or a list of servers/targets. 
E.g. 'list targets -s target1 target2 '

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
  -S, --short-names     Show short hostnames in the console output.

  -t, --tsv             Format output as tabulator separated values.
  -v VOLUMES [VOLUMES ...], --volumes VOLUMES [VOLUMES ...]
                        View a single NVMesh volume or a list of volumes.
  -p VPGS [VPGS ...], --vpgs VPGS [VPGS ...]
                        View a single or a list of NVMesh volume provisioning groups.
```
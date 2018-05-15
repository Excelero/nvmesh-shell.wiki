### The `define` sub-command

```
usage: define [-h] [-t] [-p PASSWORD] [-u USER] [-s SERVER [SERVER ...]]
              [{manager,sshuser,sshpassword,apiuser,apipassword}]

The 'define' sub-command defines/sets the shell runtime variables. It can be
used to set them temporarily or persistently. Please note that in its current
version allows to set only one NVMesh manager. If you try to provide a list it
will use the first manager name out of that list. E.g. 'define apiuser' will
set the NVMesh API user name to be used for all the operations involving the
API

positional arguments:
  {manager,sshuser,sshpassword,apiuser,apipassword}
                        Specify the NVMesh shell runtime variable you want to
                        define.

optional arguments:
  -h, --help            show this help message and exit
  -t, --persistent      Define/Set the NVMesh runtime variable persistently.
  -p PASSWORD, --password PASSWORD
                        The password for the user to be used.
  -u USER, --user USER  The username name for the user to be used.
  -s SERVER [SERVER ...], --server SERVER [SERVER ...]
                        Define/Set the NVMesh management server
```
### The `testssh` subcommand
```
usage: testssh [-h] [-s SERVER [SERVER ...]]

Test the SSH connectivity to all, a list of, or individual servers and hosts.
Excample: testssh -s servername

optional arguments:
  -h, --help            show this help message and exit
  -s SERVER [SERVER ...], --server SERVER [SERVER ...]
                        Specify a server or a list of servers and/or hosts
```
Example: `testssh` will test the SSH connection from your nvmesh-shell client to all the target, clients and managers.
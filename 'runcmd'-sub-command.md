### The `runcmd` sub-command
```
usage: runcmd [-h] -c COMMAND [COMMAND ...] [-p]
              [{clients,targets,managers,cluster}]

Run a remote shell command across the whole NVMesh cluster, or just the
targets, clients or managers. Example: runcmd targets -p -c uname

positional arguments:
  {clients,targets,managers,cluster}
                        Specify the scope where you want to run the command.

optional arguments:
  -h, --help            show this help message and exit
  -c COMMAND [COMMAND ...], --command COMMAND [COMMAND ...]
                        The command you want to run on the servers.
  -p, --host-prefix     Adds the hostname at the beginning of each line. This
                        helps to identify the content when piping into a grep
                        or similar tasks.
``
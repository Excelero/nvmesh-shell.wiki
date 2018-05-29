### The `runcmd` sub-command
```
usage: runcmd [-h] -c COMMAND [COMMAND ...] [-p] [-P]
              [-s SERVERS [SERVERS ...]]
              [{clients,targets,managers,cluster}]

Run a remote shell command across the whole NVMesh cluster, or just the
targets, clients, managers or a list of selected servers and hosts. Excample:
runcmd managers -c systemctl status mongod

positional arguments:
  {clients,targets,managers,cluster}
                        Specify the scope where you want to run the command.

optional arguments:
  -h, --help            show this help message and exit
  -c COMMAND [COMMAND ...], --command COMMAND [COMMAND ...]
                        The command you want to run on the servers.
  -p, --host-prefix     Adds the host name at the beginning of each line. This
                        helps to identify the content when piping into a grep
                        or similar tasks.
  -P, --parallel        Runs the remote command on the remote hosts in
                        parallel.
  -s SERVERS [SERVERS ...], --servers SERVERS [SERVERS ...]
                        Specify list of servers and or hosts.

```
### The `add` subcommand
```
usage: add [-h] [-r RAID_LEVEL] [-v VPG] [-o DOMAIN] [-D DESCRIPTION]
           [-l LIMIT_BY_DISK [LIMIT_BY_DISK ...]]
           [-L LIMIT_BY_TARGETS [LIMIT_BY_TARGETS ...]] [-n NAME]
           [-N NUMBER_OF_MIRRORS] [-c COUNT]
           [-t TARGET_CLASS [TARGET_CLASS ...]]
           [-d DRIVE_CLASS [DRIVE_CLASS ...]] [-w STRIPE_WIDTH]
           [-s SERVERS [SERVERS ...]] [-S SIZE]
           [{hosts,volume}]

The 'add' sub-comand will let you add nvmesh objects to your cluster or
nvmesh-shell runtime environment. E.g. 'add hosts' will add host/server
entries to your nvmesh-shell environment while 'add volume' will create and
add a new volume to the NVMesh cluster.

positional arguments:
  {hosts,volume}        Add hosts to this shell environment or add/create
                        new volumes to the NVMesh cluster 

optional arguments:
  -h, --help            show this help message and exit
  -r RAID_LEVEL, --raid_level RAID_LEVEL
                        The RAID level of the volume. Options: lvm, 0, 1, 10
  -v VPG, --vpg VPG     Optional - The volume provisioning group to use.
  -o DOMAIN, --domain DOMAIN
                        Optional - Domain to use.
  -D DESCRIPTION, --description DESCRIPTION
                        Optional - Description
  -l LIMIT_BY_DISK [LIMIT_BY_DISK ...], --limit-by-disk LIMIT_BY_DISK [LIMIT_BY_DISK ...]
                        Optional - Limit volume allocation to specific drives.
  -L LIMIT_BY_TARGETS [LIMIT_BY_TARGETS ...], --limit-by-targets LIMIT_BY_TARGETS [LIMIT_BY_TARGETS ...]
                        Optional - Limit volume allocation to specific target
                        nodes.
  -n NAME, --name NAME  Name of the volume, must be unique, will be the ID of
                        the volume.
  -N NUMBER_OF_MIRRORS, --number-of-mirrors NUMBER_OF_MIRRORS
                        Number of mirrors to use.
  -c COUNT, --count COUNT
                        Number of volumes to create and add. 100 Max.
  -t TARGET_CLASS [TARGET_CLASS ...], --target-class TARGET_CLASS [TARGET_CLASS ...]
                        Optional - Limit volume allocation to specific target
                        classes.
  -d DRIVE_CLASS [DRIVE_CLASS ...], --drive-class DRIVE_CLASS [DRIVE_CLASS ...]
                        Optional - Limit volume allocation to specific drive
                        classes.
  -w STRIPE_WIDTH, --stripe-width STRIPE_WIDTH
                        Number of disks to use. Required for R0 and R1.
  -s SERVERS [SERVERS ...], --servers SERVERS [SERVERS ...]
                        Specify a single server or a list of servers.
  -S SIZE, --size SIZE  Specify a the size of the new volume. The volumes size
                        value is base*2/binary. Example: -S 12GB or 12GiB will
                        create a volume with a size of 12884901888 bytes.Some
                        valid input formats samples: xGB, x GB, x gigabyte, x
                        GiB or xG

```
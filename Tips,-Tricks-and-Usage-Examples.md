#### Change the NVMesh yum repository link throughout the whole NVMesh cluster
```nvmesh # runcmd cluster -P -p -c “sed  -i 's,^baseurl=https://<username>:<password>@repo.excelero.com/repos/NVMesh/redhat/7.4,baseurl=https://excelero:excelero1234@repo.excelero.com/repos/NVMesh/redhat/7.5,g' /etc/yum.repos.d/nvmesh.repo”```

#### Delete all the volumes in an NVMesh cluster
```# for volume in $(nvmesh-shell show volumes -t | awk '{ print $1}'); do nvmesh-shell delete volume -v $volume; done```

#### Delete all the volumes in an NVMesh cluster where the volume name contains "test"
```# for volume in $(nvmesh-shell show volumes -t | grep test | awk '{ print $1}'); do nvmesh-shell delete volume -v $volume; done```

#### Attach all the volumes to all the clients in an NVMesh cluster
```# for volume in $(nvmesh-shell show volumes -t | awk '{ print $1}'); do nvmesh-shell runcmd clients -P -p -c nvmesh_attach_volumes $volume; done```

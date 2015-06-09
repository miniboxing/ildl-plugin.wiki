The following minimum specs are necessary for both the virtual machine and replicating the benchmarks:

* amd64 architecture (64-bit x86)
* 10 GB hard-drive space (compressed VM has 3GB, decompressed 6GB)
* 8 GB of RAM (the VM requires 4GB of RAM, if you can't afford that much, it will also work with 3GB, but you need to adjust it in the VMware Player: from the menu bar, choose Virtual Machine, then Virtual Machine Settings and Memory)

## Downloading

The uploaded virtual machine is available using these two alternative links:

* http://chara.epfl.ch/~ureche/iLDL-VM-v1.0.tar.gz
* https://www.dropbox.com/s/79j38h2asvd9rlw/iLDL-VM-v1.0.tar.gz?dl=0

The hash code for the vm archive is:

```shell
$ md5sum iLDL-VM-v1.0.tar.gz
fe1e6ee14125fe749137303c1f881edb  iLDL-VM-v1.0.tar.gz
$ sha1sum iLDL-VM-v1.0.tar.gz
7dac9136e94226d99aaa9c0e164820369eb6bd2f  iLDL-VM-v1.0.tar.gz
```

After downloading and checking the hash, please expand the .tar.gz archive.

## Installing VMware Player

To start the virtual machine you need the VMware’s VM Player. It is free and can be downloaded from [VMware’s website](https://my.vmware.com/web/vmware/free#desktop_end_user_computing/vmware_player/7_0). You can find two versions: one for Windows and one for Linux variants.
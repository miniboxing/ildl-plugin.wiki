In this section we describe the steps required to run the `ildl-plugin` demo virtual machine.

## Requirements

The following minimum specs are necessary for the virtual machine:

* 10 GB hard-drive space (compressed VM has 3GB, decompressed 6GB)
* 8 GB of RAM (the VM requires 4GB of RAM, if you can't afford that much, it will also work with 3GB, but you need to adjust it in the VMware Player: from the menu bar, choose Virtual Machine, then Virtual Machine Settings and Memory)

> **We strongly recommend replicating the benchmarks directly on the host machine. We tried to replicate the benchmarks in the virtual machine and were unable to, most likely due to the 32-bit system architecture and the overhead of virtualization.**

## Downloading

The uploaded virtual machine is available using these two alternative links:

* https://www.dropbox.com/s/p3wldw737y01bc6/iLDL-VM-v1.1.tar.gz?dl=0
* http://chara.epfl.ch/~ureche/iLDL-VM-v1.1.tar.gz

The hash code for the vm archive is:

```
md5sum  5a80dad200d5efdc0bf2805f221eb6d9
sha1sum e99936c9e7be7d3c0a3f25d36004f9175f2c800a
```

After downloading and checking the hash, please expand the .tar.gz archive.

## Installing VMware Player

To start the virtual machine you need the VMware’s VM Player. It is free and can be downloaded from [VMware’s website](https://my.vmware.com/web/vmware/free#desktop_end_user_computing/vmware_player/7_0). The installation should be self-explanatory.

## Starting the Virtual Machine

Once VMware Player is installed, you should be able to `Open` and `Play` the virtual machine.

In the virtual machine, open the `Tutorial` directory and double-click the [`Step by step guide`](https://github.com/miniboxing/ildl-plugin/wiki/OOPSLA-%7E-Step-by-step). This is a wiki page that will guide you through exploring the artifact source code, the benchmarks and the transformation. You will be able to explore the artifact in the ScalaIDE, allowing you to navigate easily.

In the `Links` directory, you will find three links:
* a link to the workspace, with the following projects:
  * [ildl-plugin](https://github.com/miniboxing/ildl-plugin) (main artifact)
  * [scala-streams](https://github.com/biboudis/scala-streams) (external benchmark)
  * [optimistic-respecialization](https://github.com/biboudis/optimistic-spec-article) (external benchmark)
  * [miniboxing plugin](https://github.com/miniboxing/miniboxing-plugin) (used by the external benchmarks)
* a link to the `ScalaIDE` with all the projects set up
* a link to a `Terminal`, where you can run the `ildl-scalac` and `ildl-scala` scripts (you will use them throughout the project exploration)

The `README` file on the desktop contains some more information about the setup.

> **Please note that the virtual machine does require an Internet connection to access maven repositories.**

### From Here:

Please make a choice of installation:

 * now that the VM is up and running, check out the [**Step by Step Guide**](https://github.com/miniboxing/ildl-plugin/wiki/OOPSLA-%7E-Step-by-step).
 * or jump to [using a local installation](https://github.com/miniboxing/ildl-plugin/wiki/Setup-%7E-Local)
 * return to the [home page](https://github.com/miniboxing/ildl-plugin/wiki)
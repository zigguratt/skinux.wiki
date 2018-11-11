## Introduction
Welcome to the Skinux wiki! In case you were wondering, _Skinux_ is a contraction of _Skinny Linux_. It's been an idea of mine for a long time to have an extremely minimal Linux installation and run absolutely everything possible in virtual machines. Since I had that idea  [_Qubes OS_](https://www.qubes-os.org/) has come along, which is a fairly complete realisation of my vision using the [_Xen hypervisor_](https://www.xenproject.org/) system.

I'll be doing a lot more in this area with Linux containers, possibly in the form of [`systemd-nspawn`](https://wiki.archlinux.org/index.php/systemd-nspawn) as it's built into almost all distributions today. This would provide me with a similar setup to Qubes OS but it would be much more lightweight as there's no virtual machine overhead.

But in the meantime this is my attempt at the most minimal graphical Linux system possible — using an established distribution, as opposed to opting for [_Alpine_](https://alpinelinux.org/) or something similarly limited — on top of which I can start to build containers for the packages I want to add to the system.

It's an experiment in isolation, keeping a base system in as pristine a state as possible whilst allowing the installation of software that would normally modify your base system with its various support files and configurations, not to mention its dependencies.

## `systemd-nspawn`
It's quite easy to set up a standard `systemd-nspawn` container, albeit without a graphical interface. On Skinux, you can issue the following commands:

```
$ export PROJECT=test
$ mkdir $PROJECT
$ sudo pacstrap -i -c ./$PROJECT base --ignore linux base-devel
$ sudo systemd-nspawn -b -D $PROJECT
```

This will boot the container as if it's an actual machine. You'll be left at a login prompt, at which point you log in as `root` with no password. Of course, the first things to do would be to create a new non-root user and disable root login.

```
# useradd -c "Regular User" -d /home/user -m -s /bin/bash user
# echo "%user ALL=(ALL:ALL) ALL" > /etc/sudoers.d/user
# chmod 440 /etc/sudoers.d/user
# passwd user
# passwd --lock root
# reboot
```

Now you can log in as `user` and only elevate your privileges when necessary.

Using an `nspawn` container like this allows you to install any software you like without polluting your base system. When you don't want to use the container anymore, just issue `sudo rm -rf $PROJECT` and it's all gone. This is the basis of what I want to do with graphical software as well. With the proper sharing of resources you can keep your base system clean and contain any system changes to a container.
It's quite easy to set up a standard `systemd-nspawn` container, albeit without a graphical interface. On an Arch-based distribution you can issue the following commands:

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
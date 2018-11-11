Welcome to the Skinux wiki! In case you were wondering, _Skinux_ is a contraction of _Skinny Linux_. It's been an idea of mine for a long time to have an extremely minimal Linux installation and run absolutely everything possible in virtual machines. Since I had that idea  [_Qubes OS_](https://www.qubes-os.org/) has come along, which is a fairly complete realisation of my vision using the [_Xen hypervisor_](https://www.xenproject.org/) system.

I'll be doing a lot more in this area with Linux containers, possibly in the form of [`systemd-nspawn`](https://github.com/zigguratt/skinux/wiki/systemd-nspawn) as it's built into almost all distributions today. This would provide me with a similar setup to Qubes OS but it would be much more lightweight as there's no virtual machine overhead.

But in the meantime this is my attempt at the most minimal graphical Linux system possible — using an established distribution, as opposed to opting for [_Alpine_](https://alpinelinux.org/) or something similarly limited — on top of which I can start to build containers for the packages I want to add to the system.

It's an experiment in isolation, keeping a base system in as pristine a state as possible whilst allowing the installation of software that would normally modify your base system with its various support files and configurations, not to mention its dependencies.

Eventually there will be a fair number of pages on this wiki. To get instructions on how to install Skinux to various media, refer to the pages with titles that start with _Install to_. At the time of writing there is only one:

1. [Install to USB Flash Drive](https://github.com/zigguratt/skinux/wiki/Install-to-USB-flash-drive)

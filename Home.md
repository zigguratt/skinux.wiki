Welcome to Skinux! In case you were wondering, _Skinux_ is a contraction of _Skinny Linux_. It's been an idea of mine for a long time to have an extremely minimal Linux installation and run absolutely everything possible in virtual machines. Since I had that idea  [_Qubes OS_](https://www.qubes-os.org/) has come along, which is a fairly complete realisation of my vision using the [_Xen hypervisor_](https://www.xenproject.org/) system.

I'll be doing a lot more in this area with Linux containers, possibly in the form of [`systemd-nspawn`](https://github.com/zigguratt/skinux/wiki/systemd-nspawn) as it's built into almost all distributions today. This would provide me with a similar setup to Qubes OS but it would be much more lightweight as there's no virtual machine overhead.

But in the meantime this is my attempt at the most minimal graphical Linux system possible — using a well-established distribution, as opposed to opting for [_Alpine_](https://alpinelinux.org/) or something similarly limited — on top of which I can start to build containers for the packages I want to add to the system.

It's an experiment in isolation, keeping a base system in as pristine a state as possible whilst allowing the installation of software that would normally modify your base system with its various support files and configurations, not to mention its dependencies.

## Arch Linux
For my minimalist efforts here I have chosen to use [_Arch Linux_](https://www.archlinux.org/). Arch Linux bills itself as
>a lightweight and flexible Linux® distribution that tries to Keep It Simple.

Lightweight and flexible, yes. In spades. Simple? Not so much. But they can get away with saying that by defining _simplicity_ as "without unnecessary additions or modifications". Arch is a Linux distribution that doesn't hold your hand except by way of extensive documentation. It has many advantages, amongst which are the complete lack of bloatware and the rolling release model. You will never have to upgrade to a new version of Arch: simply execute `pacman -Syu` on occasion to update any software that has been modified since the last invocation of that command. Likewise, you'll never have software on your system that you didn't put there yourself.

## This wiki
Eventually there will be a fair number of pages on this wiki. For instructions on how to install Skinux to various media, please refer to the pages with titles that start with _Install to_. At the time of writing there is only one:

1. [Install to a USB flash drive](https://github.com/zigguratt/skinux/wiki/Install-to-a-USB-flash-drive)

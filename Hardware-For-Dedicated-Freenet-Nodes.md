While most people install Freenet on their primary desktop or laptop computer, there can be significant downsides to using Freenet this way, including difficulty keeping Freenet running 24/7, required reboots due to operating system updates, sharing the system with other people, and high power usage.

A good solution is to run Freenet on a separate "headless" computer with no screen (i.e., a server) that you can still access from your existing desktop. This works well in practice because most Freenet applications, including the [[FProxy]] web interface, are accessed through a web browser and do not require any other desktop software. 

Additionally, it prevents Freenet from taking up limited resources on your desktop that may be needed for other things.

## Security warning

Most newer Intel/AMD hardware, including desktop computers, use proprietary firmware and come with a separate "black box" security processor inside that cannot be controlled or (easily) disabled. This undermines the owners control over their own computer, and can introduce potentially serious security vulnerabilities that *cannot be fixed or avoided*.

Note however that on any modern x86 platform, even open source firmware such as Coreboot still generally requires using a proprietary "blob" of code from Intel/AMD to initialize certain parts of the hardware. While this is not ideal, it is still significantly better than using proprietary firmware. 

## Headless Freenet hardware options

A wide variety of suitable hardware is available, from low powered ARM boards, to high end rack mounted server equipment. 

When possible, you should only buy and use computers that give **you** full control over the machine, so many of the options below are selected specifically for their ability to run open source firmware (even if it does not ship that way by default) and/or disable the security processor, on systems that have one.

### Raspberry Pi 3

* Price: **$35**
* Power usage: **~5w**
* Fanless: **Yes**
* Performance: **Low**
* RAM: **1GB** (shared with GPU)
* Open source firmware: **Optional** (see below)
* Security processor: **No**

The fact that the Raspberry Pi 3 is extremely cheap, and can be configured to use _completely_ [open source firmware](https://github.com/christinaa/rpi-open-firmware) and software, are the only reasons it is included in this list. 

Several Freenet users have run a node from these boards, however if at all possible **you should choose something else**.

Storage is limited to the MicroSD card, and a few USB 2.0 ports. This presents stability and reliability issues, as MicroSD cards are very slow and will wear out very quickly when used for Freenet, and USB connected hard drives are prone to disconnect from the machine unexpectedly and/or lead to errors that are difficult to diagnose.

### PC Engines APU2 ([C2](https://pcengines.ch/apu2c2.htm)/[C4](https://pcengines.ch/apu2c4.htm))

* Price: **$106/$128**
* Power usage: **~10w**
* Fanless: **Yes**
* Performance: **Moderate**
* RAM: **2GB/4GB**
* Open source firmware: **Partial** (Coreboot with AMD AGESA "blob" included)
* Security processor: **Yes**
    * Can be disabled?: **Unknown**

The APU2 is designed for use as a network appliance (router/firewall), however it uses an AMD x86_64 processor with 4 cores, and can run standard Linux distributions such as Debian.

It has 3 separate gigabit network ports with Intel chipsets, an mSATA slot for an SSD, an internal SATA port for a hard drive, an SD card slot, 2x USB 3.0 ports, and 2 mini PCIe slots for expansion.

With the exception of the security processor, this is a very open and user-friendly board that could easily handle running Freenet, provided that you don't need or want to use potentially resource-heavy Freenet plugins.

#### Recommended configuration for use

Install Debian to a small SSD in the mini PCIe slot (PC Engines sells a 16GB SSD for $17), then install Freenet on a normal hard drive or larger SSD connected to the SATA port. 

You will need an enclosure that is suitable for properly mounting the board (it *requires* a heat spreader attached to the enclosure). You may be able to mount a 2.5" SSD/drive inside the [official case](https://pcengines.ch/case1d2blku.htm), but alternatively [Calexium](http://store.calexium.com/en/cases/324-pc-engines-alix-2d22d32d13-apu1apu2-case-with-hdd-wifi-black-3700667301379.html), [linITX](https://linitx.com/product/linitx-alix-apu-rackmount-chassis/12745), and [Varia](http://varia-store.com/Hardware/PC-Engines-Accessories/19-DualRack-Box/Basic-module/19-DualRack-System-for-PC-Engines-ALIX-APU-boards::694.html) sell enclosures for the APU2 that have space for a larger drive too.

### MinnowBoard Turbot [DUAL](https://store.netgate.com/Turbot2.aspx)/[QUAD](https://store.netgate.com/Turbot4.aspx)

* Price: **$145/$189**
* Power usage: **~10w**
* Fanless: **Yes**
* Processor: Intel Atom E3826/E3845
* Performance: **High**
* RAM: **2GB**
* Open source firmware: **Optional** (Coreboot with Intel FSP "blob")
* Security processor: **Yes**
    * Can be disabled?: **Possibly**

These are primarily hobbyist platforms with expansion options, but they have fairly high performance Bay Trail Atom processors, gigabit Ethernet with Intel chipsets, and a standard SATA port for a hard drive or SSD.

#### Recommended configuration for use

Mount the board inside any case that works, install Debian to a *reliable* microSD card, disable swap, and install Freenet on a 2nd SSD/drive connected to the SATA port.

### [Raptor Engineering TALOSII](https://raptorcs.com/TALOSII/)

* Price: **$2,400 (board+CPU only)**
* Power usage: **~100w+**
* Fanless: **No**
* Processor: IBM POWER9
* Performance: **Very High**
* RAM: **N/A**
* Open source firmware: **Yes** (completely open source, no "blobs")
* Security processor: **No**

These can also be used as a full workstation, and are fairly expensive, but are being included here because of the heavy focus on security and openness:

> Designed with a fully owner-controlled CPU domain, you can audit and modify any portion of the open source firmware on the Talos™ II mainboard, all the way down to the CPU microcode.
> An owner-controlled, CPU-based secure boot mode also is available at any time. 

### Lenovo ThinkPad T430s

* Price: **$80-$250 (check Ebay)**
* Power usage: **~20w**
* Fanless: **No**
* Processor: Intel Core i7-3520M
* Performance: **Very High**
* RAM: **4GB standard, 16GB max**
* Open source firmware: **Optional** ([Coreboot](https://www.coreboot.org/Board:lenovo/t430s) with minor "blobs")
* Security processor: **Yes**
    * Can be disabled?: **Yes**

These are well liked business laptops that are still available used, but are no longer sold as new. They can be purchased on Ebay and upgraded with additional RAM or storage if needed.

While they would make a fairly good low power server, they can additionally be used as a workstation for accessing Freenet.

#### Recommended configuration

Upgrade the RAM to at least 8GB (16GB if being used as a workstation), install Debian to the internal drive and install Freenet to either the internal drive or a 2nd drive installed in the drive bay.
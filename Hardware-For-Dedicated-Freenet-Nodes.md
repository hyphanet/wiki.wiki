While most people install Freenet on their primary desktop or laptop computer, there can be significant downsides to using Freenet this way, including difficulty keeping Freenet running 24/7, required reboots due to operating system updates, sharing the system with other people, and high power usage.

A good solution is to run Freenet on a separate "headless" computer with no screen (i.e., a server) that you can still access from your existing desktop (alternatively, some of the same hardware can be used as a dedicated Freenet "workstation" as well).

This works well in practice because most Freenet applications, including the [[FProxy]] web interface, are accessed through a web browser and do not require any other desktop software. 

Additionally, it prevents Freenet from taking up limited resources on your desktop that may be needed for other things.

## Security warning

Most newer Intel/AMD hardware, including desktop computers, use proprietary firmware and come with a [separate "black box" security processor](https://hackaday.com/2016/01/22/the-trouble-with-intels-management-engine/) inside that cannot be controlled or (easily) disabled. This undermines the owners control over their own computer, and can introduce potentially [serious security flaws](https://arstechnica.com/information-technology/2017/05/intel-patches-remote-code-execution-bug-that-lurked-in-cpus-for-10-years/) that *cannot be fixed by the owner*.

Note that even open source firmware like Coreboot needs proprietary "blobs" of code on newer Intel/AMD hardware (the [FSP](https://firmware.intel.com/learn/fsp/about-intel-fsp) or [AGESA](https://en.wikipedia.org/wiki/AGESA)). While this is not ideal, it is still preferable to proprietary firmware, which is often discovered leaving well known [serious vulnerabilities](https://hackaday.com/2017/04/04/gigabytes-the-dust-with-uefi-vulnerabilities/) open to attack. 

## Headless Freenet hardware options

A wide variety of suitable hardware is available, from low powered ARM boards, to high end rack mounted server equipment.

Many of the options below are selected specifically for low power use, for their ability to run open source firmware (even if it does not ship that way by default) and the ability disable the security processor (on systems that have one). However, there are quite a few excellent hardware options that happen to have both a security processor that cannot be disabled and that run proprietary firmware, it is up to you to decide what is most important.

There is no particular order to the hardware listed on this page, if you need help figuring out what to run Freenet on, please ask someone on our [IRC channel](https://github.com/freenet/wiki/wiki/Contact).


### Lenovo ThinkPad T430s

* Price: **$80-$250 (check Ebay)**
* Power usage: **~20w**
* Fanless: **No**
* Processor: **Intel [Core i7-3520M](https://ark.intel.com/products/64893/Intel-Core-i7-3520M-Processor-4M-Cache-up-to-3_60-GHz) (dual core, 2.9Ghz)**
* Performance: **Very High**
* RAM: **4GB standard, 16GB max**
* Open source firmware: **Optional** ([Coreboot](https://www.coreboot.org/Board:lenovo/t430s) with very minor "blobs")
* Security processor: **Yes** (Intel ME)
    * Can be disabled?: **Yes**

These are well liked business laptops that are still available used on Ebay for very low prices, but are no longer sold as new. They can be upgraded with additional RAM or storage if needed, and are known to be able to run open source firmware **and** the security processor can be disabled/neutralized.

While they would make a fairly good low power Freenet node, they can additionally be used as a workstation for accessing Freenet.

#### Recommended configuration

Upgrade the RAM to at least 8GB (16GB if being used as a workstation), install Debian to the internal drive and install Freenet to either the internal drive or a 2nd drive installed in the drive bay.

Optionally replace the firmware with Coreboot and disable the security processor (both low risk).

### Raspberry Pi 3

* Price: **$35**
* Power usage: **~5w**
* Fanless: **Yes**
* Processor: **Broadcom BCM2837** (quad core, 1.2Ghz, [Cortex-A53](https://en.wikipedia.org/wiki/ARM_Cortex-A53))
* Performance: **Low**
* RAM: **1GB** (shared with GPU)
* Open source firmware: **Optional** (see below)
* Security processor: **No**

The fact that the Raspberry Pi 3 is extremely cheap, and can be configured to use _completely_ [open source firmware](https://github.com/christinaa/rpi-open-firmware) and software, are the only reasons it is included in this list. 

Several Freenet users have run a node on these boards, however if at all possible **you should choose something else** for performance and reliability.

Storage is limited to the MicroSD card, and a few USB 2.0 ports. MicroSD cards are generally very slow and will wear out very quickly when used for Freenet, and USB connected hard drives are prone to disconnect from the machine unexpectedly and/or lead to errors that are difficult to diagnose.

There *are* industrial microSD cards available that can handle the significant wear on the card from running Freenet, but they are still fairly slow, are usually just 2-8GB, and are 2-3x more expensive than normal microSD cards of the same size. They are also much more difficult to find for sale.

#### Recommended configuration for use

If you *insist* on running Freenet on a Raspberry Pi 3, or have nothing else available, you should install Raspbian to a *reliable* microSD card, disable swap, and install Freenet on an SSD connected to one of the USB ports (ideally you should connect it through a powered USB hub as well). Make sure you use a high quality power supply for the Raspberry Pi 3 itself, as cheap power supplies have been known to cause freezing/hanging and can cause the board to get much hotter than normal.

### PC Engines APU2 ([C4](https://pcengines.ch/apu2c4.htm))

* Price: **$128**
* Power usage: **~10w**
* Fanless: **Yes**
* Processor: **[AMD GX-412TC](https://www.amd.com/en/system/files?file=2017-06/g-series-soc-product-brief.pdf)** (quad core, 1Ghz)
* Performance: **Moderate**
* RAM: **4GB**
* Open source firmware: **Partial** (Coreboot with AMD AGESA "blob")
* Security processor: **Yes**
    * Can be disabled?: **Unknown**

The APU2 is designed for use as a network appliance (router/firewall), however it uses an AMD x86_64 processor with 4 cores, and can run standard Linux distributions such as Debian.

It has 3 separate gigabit network ports with Intel chipsets, an mSATA slot for an SSD, an internal SATA port for a hard drive, an SD card slot, 2x USB 3.0 ports, and 2 mini PCIe slots for expansion.

With the exception of the security processor, this is a very open and user-friendly board that could easily handle running Freenet. They have only 4GB of RAM, which is more than enough to run Freenet itself, but you may encounter issues if you wish to install and use Freenet plugins such as WoT or Sone.

#### Recommended configuration for use

Install Debian to a small SSD in the mSATA slot (PC Engines sells a [16GB SSD](https://pcengines.ch/msata16e.htm) for $17), then install Freenet on a normal hard drive or larger SSD connected to the SATA port. 

You will need an enclosure that is suitable for properly mounting the board (it *requires* a heat spreader attached to the enclosure). You may be able to mount a 2.5" SSD/drive inside the [official case](https://pcengines.ch/case1d2blku.htm), but alternatively [Calexium](http://store.calexium.com/en/cases/324-pc-engines-alix-2d22d32d13-apu1apu2-case-with-hdd-wifi-black-3700667301379.html), [linITX](https://linitx.com/product/linitx-alix-apu-rackmount-chassis/12745), and [Varia](http://varia-store.com/Hardware/PC-Engines-Accessories/19-DualRack-Box/Basic-module/19-DualRack-System-for-PC-Engines-ALIX-APU-boards::694.html) sell enclosures for the APU2 that have space for a larger drive too.

### MinnowBoard Turbot [DUAL](https://store.netgate.com/Turbot2.aspx)/[QUAD](https://store.netgate.com/Turbot4.aspx)

* Price: **$145/$189**
* Power usage: **~10w**
* Fanless: **Yes**
* Processor: **Intel Atom [E3826](https://ark.intel.com/products/78477/Intel-Atom-Processor-E3826-1M-Cache-1_46-GHz)/[E3845](https://ark.intel.com/products/78475/Intel-Atom-Processor-E3845-2M-Cache-1_91-GHz)**
* Performance: **High**
* RAM: **2GB**
* Open source firmware: **Optional** (Coreboot with Intel FSP "blob")
* Security processor: **Yes**
    * Can be disabled?: **Possibly**

These are primarily hobbyist platforms with expansion options, but they have fairly high performance Bay Trail Atom processors, gigabit Ethernet with Intel chipsets, and a standard SATA port for a hard drive or SSD.

They have only 2GB of RAM, which is plenty to run Freenet, but you may encounter issues if you wish to install and use Freenet plugins such as WoT or Sone.

#### Recommended configuration for use

Mount the board inside any case that works, install Debian to a *reliable* microSD card, disable swap, and install Freenet on a 2nd SSD/drive connected to the SATA port.

### [Raptor Engineering TALOSII](https://raptorcs.com/TALOSII/)

* Price: **$2,400 (board+CPU only)**
* Power usage: **~100w+**
* Fanless: **No**
* Processor: **[IBM POWER9](https://en.wikipedia.org/wiki/POWER9)**
* Performance: **Very High**
* RAM: **N/A**
* Open source firmware: **Yes** (completely open source, no "blobs")
* Security processor: **No**

These can also be used as a full workstation, and are fairly expensive, but are included here because of the heavy focus on security and openness:

> Designed with a fully owner-controlled CPU domain, you can audit and modify any portion of the open source firmware on the Talos™ II mainboard, all the way down to the CPU microcode.
> An owner-controlled, CPU-based secure boot mode also is available at any time. 


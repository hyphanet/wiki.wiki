A list of projects built on top of Freenet, their descriptions and developers.

You can use **[[FCPv2]] (the Freenet client protocol)** to build your own.

The ones which are not labeled as official are the ones which we would be interested in new developers working on the most. Please consider helping us with those!

* [[Fundraising]]
Of course the others deserve developers as well though. Software is never finished, and we can always find something for you to work on at any of the applications.

(atm this is incomplete and possibly inaccurate)

**NOTICE:** For viewing the links with addresses starting with "<http://127.0.0.1:8888>", you might have to install Freenet.

Core
----

- [ads](https://github.com/waldheinz/ads) - partial Haskell rewrite of fred. Lacks critically important security features. Not officially reviewed. [waldheinz](http://github.com/waldheinz)

- [contrib](http://github.com/freenet/contrib-staging) - third-party libraries used by fred. [infinity0](http://github.com/infinity0), [nextgens](http://github.com/nextgens)

- [[FOE]] - **F**reenet **O**SGi **e**xperiment . An [OSGi](https://en.wikipedia.org/wiki/OSGi) version of Freenet. Not officially reviewed. [saces](http://github.com/saces)

- [[fred]] - **f**reenet **re**ference **d**aemon - the Freenet core itself. 
    - Release manager: [ArneBab](http://github.com/ArneBab)
    - Active developers:
        - [toad](http://github.com/toad)
        - [nextgens](http://github.com/nextgens)
        - [xor-freenet](http://github.com/xor-freenet)
        - [Thynix](http://github.com/Thynix)
        - [Bombe](http://github.com/Bombe)
        - [TheSeeker](http://github.com/TheSeeker)
        - [ArneBab](http://github.com/ArneBab)
        - [bertm](http://github.com/bertm)
        - [unixninja92](http://github.com/unixninja92)
        - And many others

Plugins
-------

- [FLIRCP](https://github.com/SeekingFor/FLIRCP) - Freenet Lightweight IRC Plugin is a re-implementation of [[FLIP]] with the advantage of being a plugin, not a standalone application. Not official yet. See also: [[IRC over Freenet|IRC-over-Freenet]].

- [FlogHelper](http://github.com/freenet/plugin-FlogHelper-staging) - a tool for publishing blogs in Freenet ("flogs"). Included as official plugin. [Artefact2](http://github.com/Artefact2)

- [Freekiwiki](http://freekiwiki.sourceforge.net/) - Wiki over Freenet. Does not work anymore. See also: [[Wiki over Freenet|Wiki-over-Freenet]].

- [Freemail](http://github.com/freenet/plugin-Freemail-staging) - an E-Mail system built on top of Freenet. Is usable and officially included, but needs to be changed to use CAPTCHAs from [[Web of Trust|Web-of-Trust]] to become spam proof.

- [freenet-plugin-bare-guide](https://github.com/ArneBab/freenet-plugin-bare-guide) - guide for implementing a Freenet plugin. [ArneBab](http://github.com/ArneBab)

- [[Freetalk]] - a forum system built on top of Freenet. Core system is implemented but needs polishing until it can become official. [xor-freenet](http://github.com/xor-freenet), [bback](http://github.com/bback)

- [Fritter](http://127.0.0.1:8888/USK@cF9ctaSzA8w2JAfEqmIlN49tfrPdz2Q5M68m1m5r9W0,NQiPGX7tNcaXVRXljGJnFlKhnf0eozNQsb~NwmBAJ4k,AQACAAE/Fritter-site/2/) - a program that supports Twitter-style microblogging over Freenet. It is designed to be very simple, both to use and to implement, very fast, and support anonymous, censorship-resistant speech thanks to the underlying Freenet architecture. You need Freenet to access the link to it.

- [gitfreenet](https://github.com/Ademan/gitfreenet) - allows Mercurial and Git clients to store and retrieve repositories using Freenet. Not finished yet. Not officially reviewed. [Ademan](http://github.com/Ademan)

- [jfniki](http://127.0.0.1:8888/USK@kRM~jJVREwnN2qnA8R0Vt8HmpfRzBZ0j4rHC2cQ-0hw,2xcoQVdQLyqfTpF2DpkdUIbHFCeL4W~2X1phUYymnhM,AQACAAE/jfniki_releases/20/) - Wiki over Freenet. See also: [[Wiki over Freenet|Wiki-over-Freenet]].

- [KeepAlive](https://github.com/redwerk/plugin-KeepAlive/releases) - Keep freenet keys working by uploading missing blocks when availability gets too low.

- [KeyUtils](https://github.com/freenet/plugin-KeyUtils), formerly KeyExplorer - a tool for looking at the low-level data of [[Freenet Keys|Freenet-Key]]. Officially included. [saces](http://github.com/saces)

- [[Library]] - a search engine for searching Freenet sites. Officially included. ([github](http://github.com/freenet/plugin-Library-staging)) - [infinity0](http://github.com/infinity0), [platy](http://github.com/platy), [j16sdiz](http://github.com/j16sdiz)

- [N2NChat](https://github.com/Thynix/N2NChat) - real-time chat rooms between groups of people that are connected as friends on Freenet.

- [ShareWiki](http://localhost:8888/USK@3m9~UmzGd5IZaXUbSwPw93wHIz5AtqsWNnJR-5prXbs,4jemsUNA1C4Fep9X5uXb5bnlTE4tVm8YgEjy4k4cvq4,AQACAAE/ShareWiki/2/) - an unofficial plugin for the fast creation of small freesites. It is a modification of ShareLink. [Tutorial](http://localhost:8888/USK@sSt6hfV6p2CjI9ktXZ0lmpgx9JHVZPn5AqW3hW7qpEI,KOBaOBGwYZvGUgGcSJ6l4Ht90yGmd6Sl9L~xBtEh6zA,AQACAAE/ShareWiki%20example/3/)

- [Shoeshop](https://d6.gnutella2.info/freenet/USK@MYLAnId-ZEyXhDGGbYOa1gOtkZZrFNTXjFl1dibLj9E,Xpu27DoAKKc8b0718E-ZteFrGqCYROe7XBBJI57pB4M,AQACAAE/Shoeshop/3/) - utilities and helpers for sneakernet: export files and sites as fblob, import fblobs. Not official yet: Not reviewed. Also, according to saces, it lacks persistence and job management needs improvements.

- [[Sone]] – a social network implementation á la Facebook. Not official due to performance issues and because someone has to review the code yet.

- [[Spider]], replacement for the [[XMLSpider]] crawler which served as backend for the Library search engine. [platy](http://github.com/platy), [j16sdiz](http://github.com/j16sdiz)

- [ThawIndexBrowser](http://github.com/freenet/plugin-ThawIndexBrowser-staging) - a tool for looking at file lists which were uploaded by [[Thaw]]. Officially included. [saces](http://github.com/saces)

- [UPnP](https://github.com/freenet/plugin-UPnP) - allows Freenet to contact your router to discover its IP address and open the required UDP ports. Will soon be replaced by the full rewrite [UPnP2](https://github.com/freenet/plugin-UPnP2). Official. [nextgens](http://github.com/nextgens)

- [UPnP2](https://github.com/freenet/plugin-UPnP2) - allows Freenet to contact your router to discover its IP address and open the required UDP ports. Full rewrite of the original [UPnP](https://github.com/freenet/plugin-UPnP) plugin. To become officially reviewed soon. [007pig](http://github.com/007pig)

- [[Web of Trust|Web-Of-Trust]] - a collaborative spam filter framework for building other apps on top. Used by FlogHelper, Freetalk, Freemail, Sone. Officially included. [xor-freenet](http://github.com/xor-freenet)

- [WoTNS](https://github.com/Bombe/WoTNS) - Web of Trust Name Service aims at building a [DNS](https://en.wikipedia.org/wiki/Domain_Name_System)-like service on top of Freenet. Based on [[Web of Trust|Web-Of-Trust]]. Could be superseded by implementing [shortest unique nickname generation](https://bugs.freenetproject.org/view.php?id=6072) at Web of Trust. [Bombe](http://github.com/Bombe)

(also see the [plugin list in the bugtracker](https://bugs.freenetproject.org/view.php?id=6343). We should merge that here)

External
--------

- [babcom](http://draketo.de/proj/freecom/) - tool to allow regular websites to use the Freenet plugin [[Sone]] for allowing visitors to post comments on the site. Also can be found on GitHub [here](https://github.com/ArneBab/babcom). [ArneBab](http://github.com/ArneBab)

- [BOF](http://127.0.0.1:8888/freenet:USK@2PktPfXYLYJ4Ra0tOG3aWRbBhPwr~uCbsLN8TMu4s50,BNvgtnRqAliOqfHK4R1QzILri4BI1A7DvUmTI44rHio,AQACAAE/bof/2/) - Bitcoin over freenet

- [Docker container - nextgens/freenet](https://hub.docker.com/r/nextgens/freenet/) - a repository meant to bootstrap a fresh Freenet node. Planned to become official soon. [nextgens](http://github.com/nextgens)

- [Docker container - infincia/docker-freenet](https://hub.docker.com/r/infincia/docker-freenet/) - Docker image that uses pre-verified Freenet binaries inside a read-only image, rather than the Freenet installer. [steveatinfincia](http://github.com/steveatinfincia)

- [Docker container - darkability/freenet](https://hub.docker.com/r/darkability/freenet/) - Freenet setup process based on Java 8 Docker image. Not official: Not reviewed yet; will not work without undocumented tweaks.

- [Docker container - hsaito/freenetbox](https://hub.docker.com/r/hsaito/freenetbox/) - An experimental Freenet in a box image. Not official: Not reviewed yet; uses the regular Freenet installer instead of decoupling dependencies; does not check signature of downloaded installer.

- [[FLIP]] - Freenet Lightweight IRC Program is an application to provide chat over Freenet using the [IRC protocol](https://en.wikipedia.org/wiki/Internet_Relay_Chat). Not official yet: Not secure against spam, has performance issues. See also: [[IRC over Freenet|IRC-over-Freenet]].

- [[FMS]] - The most used forum system on Freenet. Not official because it is C++ which is not as secure as Java.

- [jFMS](http://127.0.0.1:8888/USK@vytzawkXsTcNzUh~utLVBWrh97i4aBx-rMVFDQo-wlw,qszc-N3w8IPEpOZt18IUapGdENTtqEuSfss5l64Mdoc,AQACAAE/jfms/8/) - jFMS is a Java implementation of the Freenet Message System (FMS) using the JavaFX toolkit. It is a graphical application in style of a classic newsreader or email client. [Mirror](https://github.com/desyncr/jfms).

- [fniki](http://127.0.0.1:8888/USK@Gq-FBhpgvr11VGpapG~y0rGFOAHVfzyW1WoKGwK-fFw,MpzFUh5Rmw6N~aMKwm9h2Uk~6aTRhYaY0shXVotgBUc,AQACAAE/fniki/30/) - Wiki over Freenet. See also: [[Wiki over Freenet|Wiki-over-Freenet]].

- [FreeChat](https://github.com/DennisRein/free-chat-2) - Android Chat app that uses Freenet as backend to provide truly confidential messaging with friends.

- [Frost](http://jtcfrost.sourceforge.net/) - an old forum system which is not spam-proof and thus not officially included. The user interface is very nice though and it should be adapted to use FMS or Freetalk as backend. [Documentation](http://freenetproject.org/frost.html).

- [Freenet browser extension](https://github.com/steveatinfincia/freenet-browser-extension) - A simple web browser extension for Freenet, currently built to work on Chrome, but should work on Firefox too. Not officially reviewed. [steveatinfincia](http://github.com/steveatinfincia)

- [FreenetForTraveler](http://romngit.bitbucket.org/freenetfortraveler/) - an alternative launcher for Freenet that can be run from an external drive. Its goal is to provide a standalone Freenet which doesn’t require installation of Java and Freenet itself on the local system.

- [FreePlay3](http://127.0.0.1:8888/USK@MYLAnId-ZEyXhDGGbYOa1gOtkZZrFNTXjFl1dibLj9E,Xpu27DoAKKc8b0718E-ZteFrGqCYROe7XBBJI57pB4M,AQACAAE/FreePlay3/2/) - Play mp3s from Freenet. Might have dropped out.

- [freesitemgr](https://github.com/freenet/lib-pyFreenet) - A console-based Freesite insertion utility. Similar to jSite. Part of lib-pyFreenet.

- [egit-freenet](http://j16sdiz.github.io/egit-freenet/) - Git over Freenet - distributed source code management system. See also: [[Fork-and-merge DSCM|Fork-and-merge-DSCM]].

- [[gitocalypse]] - Git over Freenet - distributed source code management system. See also: [[Fork-and-merge DSCM|Fork-and-merge-DSCM]].

- [Icicle](https://github.com/louboco/Icicle) - Control a Freenet node from an Android device

- [[Infocalypse]] - Mercurial over Freenet - distributed source code management system. See also: [[Fork-and-merge DSCM|Fork-and-merge-DSCM]].

- [[jSite]] - a tool for uploading HTML sites into Freenet.

- [munin-freenet](https://github.com/Artefact2/munin-freenet) - Munin monitoring scripts for Freenet. Not official because a review would be needed.

- [munin-plugin-freenet](https://github.com/avar/munin-plugin-freenet) - Munin monitoring scripts for Freenet. Not official because a review would be needed.

- [RelayBot](https://github.com/Thynix/RelayBot) - an IRC bot which supports [[FLIP]] to connect regular IRC with [[IRC over Freenet|IRC-Over-Freenet]]. [Thynix](http://github.com/Thynix)

-   [Syndie](http://syndie.i2p2.de/) - Distributed forum system which can also use other networks such as I2P or Tor.
-   [[Thaw]] - an external user interface for Freenet.

-   [Windows tray icon](https://github.com/freenet/wintray) - launcher for Freenet. Officially bundled with the [Windows installer](https://github.com/freenet/wininstaller-innosetup).

- [Noderef-decoder](https://bitbucket.org/ArneBab/freenet-nodref-decoder) - utility to decode partially base64 encoded noderefs.

Installers
----------

See also: [[Distro packages|Distro-Packages]]

-   [Android Port of Freenet](https://github.com/NiteshBharadwaj/Fred-Staging-Android) - not complete yet. Not officially reviewed. If you want to finish it, read [this](https://bugs.freenetproject.org/view.php?id=6765) bugtracker entry first. [NiteshBharadwaj](http://github.com/NiteshBharadwaj)

-   [Freenet Mobile](https://github.com/freenet-mobile/app) - Freenet for Android. Currently beta 0.1. [Release message](https://www.mail-archive.com/devl@freenetproject.org/msg55158.html). Not official. [freenet-mobile](https://github.com/freenet-mobile).

-   [AUR package](https://aur.archlinux.org/packages/freenet/) - for the operating system ArchLinux. Not official yet.

-   [Debian package](https://github.com/freenet/debian) - for the operating system Debian Linux. Not official yet, has not been maintained for a while. A maintainer would be highly appreciated!

-   [Gentoo package](https://packages.gentoo.org/package/net-p2p/freenet) - for the operating system Gentoo Linux. Included in the main portage tree: simply emerge freenet. Not official yet.

-   [Java installer](https://github.com/freenet/java_installer) - fallback installer for operating systems for which there is no specific installer. Should work as long as there is a Java Runtime Environment (JRE) available. Official.

-   [Mac installer / tray app](https://github.com/freenet/mactray) - for the operating system Mac OS X. This both is the tray icon and the installer in one binary. Official. [steveatinfincia](http://github.com/steveatinfincia).

-   [NixOS package](https://github.com/NixOS/nixpkgs/tree/master/pkgs/applications/networking/p2p/freenet) - for the operating system NixOS. Not officially reviewed yet.

-   [Windows installer (InnoSetup)](https://github.com/freenet/wininstaller-innosetup) - installer for Windows 7 SP 1 to 10. Official. Ships the [Windows tray icon](https://github.com/freenet/wintray), which can be considered as a subproject as well.

Libraries
---------

These are not full applications on their own, but tools which can be used by programmers for writing applications which use Freenet.

-   [fcp-go](https://github.com/TheSeeker/fcp-go) - a Go (golang) library for using Freenet via [[FCPv2]]. Not finished yet. Not officially reviewed. [TheSeeker](http://github.com/TheSeeker)

-   [FLIC](https://github.com/SeekingFor/FLIC) - Freenet Library for Interactive Communication is a library for fast communication over Freenet. It could serve as backend for low latency messaging systems such as [[IRC over Freenet|IRC-over-Freenet]]. Not official yet.

-   [jFCPlib](https://github.com/Bombe/jFCPlib) – an implementation of [[FCPv2]] in Java

-   [lib-CppFCPLib](https://github.com/freenet/lib-CppFCPLib) - a C++ library for using Freenet via [[FCPv2]]. Not finished yet.

-   [lib-pyFreenet](https://github.com/freenet/lib-pyFreenet) - a Python library for using Freenet via [[FCPv2]]. Also includes freesitemgr, a console-based Freesite insertion utility. [Tutorial](http://localhost:8888/USK@38~ZdMc3Kgjq16te1A7UvRrAZadwviLgePY~CzCq32c,Z9vOKndIpemk~hfwg5yQvZKetfrm6AXs36WKVCvIOBo,AQACAAE/pyFreenet/1/)

-   [lib-rubyFreenet](https://archives.freenetproject.org/github-backups-official/lib-rubyFreenet.git/) - a Ruby library for using Freenet via [[FCPv2]]. Was official once, but then was not maintained for a while and thus was archived. Could easily become official again if someone decided to maintain it! [mirror](https://github.com/desyncr/lib-rubyFreenet)

-   [ruby-fcp](https://github.com/desyncr/ruby-fcp) - a Ruby library for using Freenet via [[FCPv2]].

Further lists of projects, sorted by their type
-----------------------------------------------

These should contain the same projects as this page. In addition, they will tell more details about the goal of the given type of software, and explain each of the solutions in more detail.

-   [[Distro packages|Distro-Packages]] - installers for various operating systems.
-   [[Fork-and-merge DSCM|Fork-and-merge-DSCM]] - distributed source code management systems.
-   Forkable scalable [[B-tree indexes|B-tree-index]] - key building block for searches
-   [[IRC over Freenet|IRC-Over-Freenet]] - likely to be quite slow for some time!
-   [[Wiki over Freenet|Wiki-Over-Freenet]] - there are several prototype implementations and several approaches.
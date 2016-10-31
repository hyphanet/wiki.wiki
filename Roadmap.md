### 0.8

#### Features that we cannot possibly release without==

##### Fix the installers

The windows installer often breaks and we currently need a 32 bit Java for the wrapper.

#### Features that will probably go in

##### Fix or remove Library

The new format indexes are easy to update and up to date, but the search usually fails. The code has been updated to keep the metadata for each btree node in the node above, we simply need somebody to run the spider on a fast machine to rebuild such an index. Hopefully performance will then be reasonable. Alternatively just remove search for the time being and depend on the index sites and bookmarks. In 1474: Replaced outdated indexes, not activating Library by default.

##### Darknet enhancements

See [[0.8.5|Roadmap#0.8.5]]. 

The easy parts from this would be very useful, given we want Freenet to grow virally as a darknet. Hopefully this will help with marketing in general, especially as we are having to show fairly strong caveats for opennet in the first time setup wizard. Parts of the darknet enhancements have already been implemented. Specifically, we want to implement most stuff related to FOAF connections and invites.

#### Already implemented

##### Fixed wininstaller

The [[Windows installer]] must work reliably. The alpha has been deployed. The main difficulty is that the current code cannot shut down the installer reliably, so it has to be done by hand in updating, and uninstall sometimes doesn't work immediately. We need to fix this before 0.8.0. However, the service code has been gotten rid of, so install mostly works. There are also issues with virus checkers; some of them have whitelisting programs.

##### More peers for faster opennet nodes.

Maximum number of connections is variable from 10 to 140, based on output bandwidth.

##### [[Plugin]] updating over Freenet.

##### Bulk vs realtime flag for requests

Bulk requests are optimised for throughput, realtime requests optimised for latency. Fproxy uses realtime requests, big downloads would generally use bulk requests.

##### Datastore I/O reduction.

Specialized structure replacing bloom filters for the store: keeps a map of the first few bits of the key. This is implemented in the store-io branch which has not yet been deployed.

##### Freemail

Zidel improved Freetalk to integrate with the Web of Trust, with shorter addresses, using CAPTCHAs to prevent spam, better performance and reliability, and have a web interface, for his [[Google Summer of Code]] project.

##### Removed db4o

During summer 2014 toad ripped out db4o. This was deployed as purge-db4o in release 1468, with an urgent bugfix in 1469. This will need to be mandatory and there may still be rough edges to check on.

##### Multi-container freesites

Thanks saces. Finally merged for persistent requests in purge-db4o.

##### Make wrapper.jar updatable.

This is implemented and apparently working in most cases (very old installs may have problems). Hence we have fixed some nasty bugs by updating the wrapper. It is planned eventually to split up `freenet-ext.jar` more fully.

##### fixed MP3 filter + audio tag.

##### Optimisations to CPU, disk I/O

##### Auto-update improvements

Make it easier to change the auto-update keys should that be necessary. Also some small changes to plugin updating to enable us to update essential plugins, and avoid forcing non-essential updates immediately, i.e. use the old one and download the new one, deploy it after asking the user or after rebooting.

##### Easy way to insert big freesites

Provided by jSite and freesitemgr (from [pyFreenet](https://github.com/freenet/pyFreenet)) for sites up to several hundred files and several GiB of data.

#### Features we could merge

##### Ogg Vorbis, Ogg Theora

Sajack's branches support filtering these common, open audio/video formats. These will be merged before 0.8.0.

##### RSS, ATOM and SVG filters

Requires a new `freenet-ext.jar` with the JDOM library, but the code already exists. It may need testing though. The CSS filter by the same author required a lot of work to get polished and tested and working properly.

##### Sone

The popular microblogging/social chat app would be worth making official. It has scalability problems but the solutions are fairly clear and can be dealt with later.

##### [[Wiki over Freenet|Jfniki]]

Jfniki is probably worth making official, provided it is in an appropriate form (using toadlets).

#### Features that would be useful and aren't too difficult


## See also

* [Roadmap](https://bugs.freenetproject.org/roadmap_page.php) on the bug tracker.


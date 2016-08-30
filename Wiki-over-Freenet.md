Overview
--------

A wiki over Freenet would be really awesome. In fact it could be a killer app. But it is not easy to implement. The main challenges:

-   Scale and reinsertion. A Wikipedia-sized wiki would be rather large, with millions of keywords. It needs to be possible to lookup a keyword efficiently, and it needs to be possible to make a few changes and update the wiki without uploading everything. However, smaller wiki's could also be very, very useful.
-   No real time editing. Because there is no central server, edits cannot be integrated instantly.
-   No anonymous editing. We cannot simply publish the private keys and let everyone spam it. Freenet services are regularly DoS targets (see Frost e.g.), and there is no way to ban IPs unlike on real wiki's.

The obvious solutions for the latter two problems are:

-   Central "server" with an edit queue. One user publishes a wiki, the plugin allows users to edit pages and then send him the diffs. He can decide whether or not to merge proposed changes, and publish an updated version.
-   Fork-and-merge approach. Any user who edits the wiki automatically creates their own fork, reinserting the changed pages and their parents right up the tree. This is an application of [fork-and-merge DSCMs](fork-and-merge_DSCM "wikilink"). The fork can (mostly) automatically track the original, and users can merge changes from each others' trees, mostly automatically.

Scaling issues can be resolved with [B-tree indexes](https://en.wikipedia.org/wiki/B-tree#An_index_speeds_the_search), which are efficiently forkable so fit well with the fork-and-merge approach. However, we probably want published wiki's to be accessible via [[FProxy]] without the wiki plugin, which will require either new metadata or support in FProxy for b-tree indexes.

In any case, we will need some way to protect from spam. Options:

-   Use [Web of Trust](Web-of-Trust "wikilink") identities, and always edit under a pseudonym. Use WoT to announce forks.
-   Allow truly anonymous one-off contributions, either using a temporary WoT identity or using a separate per-contribution introduction system such as CAPTCHAs.

The fork-and-merge approach creates a new tree so if the tree is to be maintained it really requires a persistent identity, as with the first approach.

In any case, it would be best if wiki over Freenet software could be bundled with Freenet, meaning it should be a plugin, written in Java.

Implementations
---------------

One of the first implementations was [Freekiwiki](http://freekiwiki.sf.net/) by Volodya (aka Anarhist). This is roughly on the server model although may eventually support servers pulling from each other. It is directly based on MediaWiki. It is not currently working and there are no published wikis as of 1 March 2010. Anarhist was discussing it but did not have access to Freenet or Java development tools, and there are bundling issues with the plugin. It is unlikely to scale to wikipedia-scale wikis and the current code uses a KSK queue so is spammable.

A more recent development is [Fniki](http://127.0.0.1:8888/USK@Gq-FBhpgvr11VGpapG~y0rGFOAHVfzyW1WoKGwK-fFw,MpzFUh5Rmw6N~aMKwm9h2Uk~6aTRhYaY0shXVotgBUc,AQACAAE/fniki/30/), Wiki over Mercurial over Freenet using python scripts for editing and FMS for it's WoT and commit notification. This is a semi-centralized system that requires the site-publisher to remain active, fetching any changes submitted and merging them into the final published wiki page. This may also have scalability problems, but is actively developed and may turn into a Freenet plugin someday.

Even more recently, [jfniki](http://127.0.0.1:8888/USK@kRM~jJVREwnN2qnA8R0Vt8HmpfRzBZ0j4rHC2cQ-0hw,2xcoQVdQLyqfTpF2DpkdUIbHFCeL4W~2X1phUYymnhM,AQACAAE/jfniki_releases/20/) is a port to Java that does not depend on having Mercurial installed. This is a plugin, it does fork-and-merge and WoT or FMS based announcement of versions, and very promising. It doesn't scale to wikipedia-sized wikis yet, but this is not an immediate problem.

**saces** is working on a git plugin for Freenet as of 1 March 2010. This will be a server, with complete control over bundling etc, but will integrate cleanly with command line tools. It will reuse objects when forking, reinserting only what is necessary. He suggests that we could have one repository per wiki term in a git-based wiki, but have them reuse objects within an uber-repository. See [here](http://github.com/saces/SchwachkopfEinsteck), which literally translates as "git plugin".

Related software
----------------

[ikiwiki](http://ikiwiki.info) is a wiki backed by git.

[Levitation](http://levit.at/ion/wiki/Main_Page) is a converter from a MediaWiki (e.g. Wikipedia) dump to a Git repository with history. See also the [announcement](http://scytale.name/blog/2009/11/announcing-levitation).

Anarhist also mentioned friki. FIXME: Look this up.

[WikiShare](http://qubit7.mine.nu:83/WikiShare) might also be relevant.

[Fossil](http://www.fossil-scm.org/index.html/doc/tip/www/index.wiki) distributed SCM with distributed bugtracker and distributed wiki

[Infocalypse](http://mercurial.selenic.com/wiki/Infocalypse) provides sharing Mercurial repositories over Freenet and is the backend for fniki.

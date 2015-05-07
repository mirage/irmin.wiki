- [What a Distributed, Version-Controlled ARP Cache Gets You](http://www.somerandomidiot.com/blog/2015/04/24/what-a-distributed-version-controlled-ARP-cache-gets-you/).
Blog post describing how Irmin can be used with Mirage to store the network stack's ARP cache, which allows the history to be viewed using the git tools.

- [CueKeeper: Gitting Things Done in the Browser](http://roscidus.com/blog/blog/2015/04/28/cuekeeper-gitting-things-done-in-the-browser/).
A GTD-based todo list running client-side in the browser, using Irmin compiled to JavaScript to provide history, revert and synchronisation between tabs. The data is stored using an IndexedDB Irmin backend.

- [Using Irmin to add fault-tolerance to the Xenstore database](http://openmirage.org/blog/introducing-irmin-in-xenstore).  Porting the Xen hypervisor toolstack to support Git persistence via Irmin.

- [Introducing Irmin: Git-like distributed, branchable storage](http://openmirage.org/blog/introducing-irmin). This is the first post that describes Irmin, the new Git-like storage layer for Mirage OS 2.0. 
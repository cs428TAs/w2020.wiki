## Motivation
- https://brennonbrimhall.github.io/2020/01/06/git-at-434gb/
- https://cacm.acm.org/magazines/2016/7/204032-why-google-stores-billions-of-lines-of-code-in-a-single-repository

Git has certain inefficiencies that become performance bottlenecks when there are large numbers of files.  This project would be to implement a system with functionality similar to Git, but with the ability to scale to TB of data.

Thus, this system would need to:
* Have a way of efficiently doing binary diffs (see http://www.daemonology.net/bsdiff/)
* Allow atomic commits
* Allow for repositories to be peered via Paxos algorithm
* Allow clients to connect to a peer to retrieve only the files/history they need
* Be cryptographically secure (i.e., commits signed by private keys, data corruption is detectable, some files may be restricted based on access roles)
## Roles
- Brennon Brimhall (Chief Architect)
- Jordan Hildebrandt (Project Manager)
- Thomas Patrick (UX Lead)
- James Ashdown (QA Lead)

Subject to change.  Org chart and roles document to come.

## Meeting Schedule (Tentative)
Mon 4-5pm
Wed 3-4pm

## Motivation
Git [has certain inefficiencies](https://brennonbrimhall.github.io/2020/01/06/git-at-434gb/) that become performance bottlenecks at scale (large numbers of files and/or large numbers of file versions).  This project would be to implement a system with functionality similar to Git, but with the ability to scale to TB and beyond.

## Design
Our design is going to be based off of Google's internal version control system (codenamed Piper; see [paper](https://cacm.acm.org/magazines/2016/7/204032-why-google-stores-billions-of-lines-of-code-in-a-single-repository/fulltext) and [video](https://www.youtube.com/watch?v=W71BTkUbdqE)) and Git.

We are currently working through the exact features that we'd like to implement.  As of right now, we're considering implementing the following (living document):
* Changing the hash function to be a keyed SHA3-512 instead of vanilla SHA1 
* Bucketing hashed objects for better read performance
* Configurable storage strategies
    * Offer multiple compression algorithms
    * Have a way of efficiently doing binary diffs (see http://www.daemonology.net/bsdiff/) and ascii diffs
* Indexing based on file name
* Automatic encryption of stored data, including references to other data
    * AES-256
* Support for multiple users
    * Commits signed by private keys
        * ECDSA?
    * Some files may be restricted based on access roles
        * May implement by storing files owners, groups, and modes like a POSIX filesystem
* Allow atomic commits
* Allow for repositories to be peered via Paxos algorithm
* Allow clients to connect to a peer to retrieve only the files/history they need (virtual filesystem) to reduce the amount of objects that must be considered when diffing
    * FUSE
    * Custom REST protocol
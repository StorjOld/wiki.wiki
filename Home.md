# Welcome to the Storj Technical Wiki

This wiki will act as an evolving repository of technical documentation for **Storj**, a decentralized P2P platform for secure, private and end-to-end encrypted cloud storage.

## Status

### Bleeding Updates

You may now view real-time updates from Storj team members at [storj.io/status](http://storj.io/status).

### DriveShare

DriveShare [farming software](https://github.com/storj/downstream-farmer) and [verification node software](https://github.com/storj/downstream-node) has proven to support farmers storing over 1 TB (with a shard size of 1 GB), however the current test infrastructure (deployable via [Ansible scripts](https://github.com/Storj/ansible-dsnode)) needs to be simplified and updated to allow status messaging between uploaders, verification nodes (if applicable) and farmers. 

### RoundTrip

RoundTrip, a test client that can submit and retrieve files from Storj DriveShare farmers, was initially going to be a [fork of `upstream`](https://github.com/Storj/upstream/tree/roundtrip) using [StorjTorrent](https://github.com/storj/storjtorrent) (a `libtorrent` client wrapper). However, recent architecture discussions will most likely see this client reworked to use [`libswift`](http://libswift.org/)--a multiparty transport protocol--instead.

### MetaDisk 

MetaDisk's latest proof-of-concept is running on [node1.metadisk.org](http://node1.metadisk.org). Presently, it takes uploaded files, encrypts them convergently and stores the encrypted file on three free file hosts. File metadata is subsequently committed to the Florincoin blockchain.

This proof-of-concept will be substantially reworked in the near future to integrate with the Storj farming network.

To learn more about MetaDisk, you can review the existing [repositories](https://github.com/storj/metadisk) and the [MetaDisk website](http://metadisk.org).

## Getting Started

To get a high-level view of what Storj is all about, please review the [current whitepaper](http://storj.io/storj.pdf). An architecture document and technical roadmap is also in the works to more fully describe transactions and data management on the Storj platform.

## Contributing

To learn more about contributing to the Storj project, please review the [Contribution Guidelines](https://github.com/Storj/wiki/wiki/Contribution-Guidelines).

 
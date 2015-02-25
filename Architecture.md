# Storj Platform Architecture

*Note: This is an early, incomplete draft document that is actively being revised and reorganized. Sections may be added, moved and removed frequently.*

*This architecture document is intended to complement the Storj whitepaper; it is assumed the reader is already familiar with the concepts presented in the paper.*

## Definitions

- Shard - Piece of an encrypted file. 

## 1) Sharding and Encryption

Before a user uploads their file to the Storj network, they must split their file into piece and uniquely encrypt each piece (called a shard). Each shard is [erasure coding](http://searchstorage.techtarget.com/definition/erasure-coding) (with a unique k and n) applied. This would prevent malicious farmers from successfully "ransoming the last piece" of a given shard. Simple redundancy may also be used. 

## 2) Shard Size - "Right Shoe for the Right Foot"

To minimize overhead on the network, chunks should be dynamically sized depending on their anticipated utilization and mutability. Files which are less likely to be modified (e.g. archival files) can be collected into larger shards, while more frequently accessed files can be collected and/or broken down into smaller shards.

Intelligent sharding could be achieved by various drop-in modules in the uploader software. Different options (which may be combined) could include:

* Examining the "created" and "last accessed" statistics on given files and using this to determine likelihood of mutability.
* Grouping files by file type: document files may be more likely to change than PDFs, for example.
* Specifying a simple minimum shard size (e.g. 100 MB) and grouping files together if they are smaller than that shard size.
* Train an intelligent classifier to learn how you organize your files and predict the optimal shard size and organization. See [this](http://clgiles.ist.psu.edu/papers/AAAI-97.intelligent.file.organization.pdf) and [this](http://www.allhands.org.uk/2007/proceedings/papers/810.pdf).

Once the sharding process is complete, you will have a collection of shards ready to upload with anticipated lifetimes for each (i.e. before you would need to modify the shard contents).

## 3) Data Transfer

Instead of using BitTorrent or `libtorrent`, Storj will use the Swift transfer protocol `libswift` (libswift.org). LibSwift is newer than BitTorrent, but has several advantages including not requiring any metadata (e.g. no torrent files), LEDBAT, etc. Most importantly, it works at the protocol level so is ultimately much simpler than BitTorrent.

## 4) Farmer Selection

Using TeleHash (or even ZeroMQ), you would broadcast a storage request to the Storj network depending on your storage needs. The simplest contract would include a desired price point for a given amount of storage. A farmer willing to meet this price point could respond affirmatively through the same decentralized messaging network.

### 5) Reputation Querying - "Watch and Listen"

Before engaging a contract with a specified farmer, an uploader can query the network to request each node's trust score of the farmer in question. In a PageRank reputation system, the trust score could come from direct interactions with the farmer in question, or through trust scores/trust graphs retrieved from other trusted nodes. The uploader can continue to query the network until he is satisfied that his trust score is representative of the farmer's integrity.

Essentially, the 'bootstrap process' of an uploader (or any node for that matter) interacting with the network is to generate a PageRank reputation graph of the network (from one's self and peer nodes). Each nodes reputation rankings would, in turn, be weighted by their own reputation rankings from other nodes on the network.

Each node's reputation rankings would be cryptographically signed. Cryptographic signing would allow an entity to change IP addresses and broadcast their new association without losing their established trust. 

This bootstrapping process allows you to both generate a list of nodes you may interact with and also determine their relative reputations.

As an uploader (or node) continues to interact with other nodes on the network through farming contracts, he can continuously update his local reputation matrix. By automatically engaging in "observer groups" (see Reputation section), he can continue to adapt and fine-tune his trust matrix in near real-time. Trust rankings based on the uploader's own interactions would almost certainly be weighted higher than "second-hand" trust scores and could even be kept in a separate trust matrix.

Alternatively, if challenge and verification transactions are broadcast (see next section), a trust matrix could be built by scanning and analyzing a blockchain.

Once a node is sufficiently satisfied that he has an accurate trust matrix of the network (built through direct and indirect observations), he can begin to interact through farming contracts.

However, if you are a "newbie" to the network, you'll also want to ensure your reputation is high enough so other farmers will be willing to interact with you. This could be possible by enabling a manual trust boost by friendly nodes (e.g. `node trust [your_node_id] +10` in an appropriate CLI). This would be akin to "letters of recommendation" for a potential student or employee.

It is possible that new farmers and new uploaders could end up pairing with each other in the beginning until their reputation values are high enough to engage more frequently with the network at large. Because of this, you may wish to maintain a local copy of your files until you are able to interact with sufficiently trusted nodes.

## 6) Contract Negotiation - "Haggling"

Once an uploader has a sufficient trust matrix, he can broadcast his contract request in a standardized format containing some or all of the following:

* The size of the shard to be stored (a standardized size).
* The reward for first heartbeat (covering transfer of the shard)
* The reward for intermediate heartbeats (for verifying the farmer still has the shard, e.g. 1 SJCX/heartbeat).
* The reward per shard retrieval (if the uploader wishes to retrieve the shard from the farmer at least once). [An uploader could also "pre-pay" for a certain number of shard retrievals. A farmer would then provide a single-use token for each shard retrieval. These tokens could be shared with others to allow third-party's to retrieve shard content.]
* The number of heartbeats.
* The heartbeat rate.
* The amount of data checked per heartbeat.
* The algorithm used to verify the file type (e.g. Swizzle, Merkle, etc.).
* Contract term/length.
* Variability type: if contract is "fixed", the values remain the same if the contract is renewed. If the contract is "variable", terms may be renegotiated prior to renewal. (Much of this could eventually be handled by a smart contract system, such as Ethereum).
* Contract version (new contract types could be created over time, however by including a version a node could determine if it is able to support a given type of contract).

Contracts would be encoded in an efficient binary format (e.g. SMILE) and transferred over the TeleHash (or other) decentralized communication framework.

In addition, a farmer may also broadcast his availability and indicate the types of contract (and range of parameters he is willing to accept). A contract could be agreed upon when parties find partners that meet their respective criteria.

Once a contract is agreed upon by the uploader and a farmer, a micropayment channel between the two parties. The micropayment structure would be a structured similar to a dumbbell:

1. The initial "down payment" of SJCX would be large enough to cover the cost of transferring the shard from the uploader to the farmer. This payment would be "made" after the farmer verifiably passes the first heartbeat.
- Subsequent microchannel "payments" would be made after the farmer verifiably passes each subsequent heartbeat.
- The final "end payment" would be paid if the uploader decides to retrieve his shard from the farmer.

Payments (1) and (3) would be larger than the heartbeat payments, hence the dumbbell metaphor.

Once the contract term completes, if the uploader does not wish to retrieve the shard yet, it may be cheaper for him to keep "extending the bar" rather than deal with the cost of transferring the shard to a new farmer.

Alternatively, if one party wishes to leave the contract earlier, they could publish the heartbeat proof to the network (so other nodes may see it) and then publish the signed transaction with the SJCX amount that is less-than-agreed upon.

*The dumbbell payment system will allow for interesting emergent behavior in the network. For some farmers, bandwidth will be expensive, so they can compete by accepting lower intermediate heartbeat payments to compensate for higher "bell" payments for shard uploading and downloading. Low-bandwidth farmers may become more suited for archiving less mutable shards and high-bandwidth farmers may be more competitive at hosting highly-mutable shards (or content for a CDN). High-bandwidth farmers could accept smaller "bell" payments and higher and/or more frequent heartbeat payments.*

### 7) Contract Matching and Market Dynamics

Contract dynamics can follow similar principles seen in other exchanges. Entities can place "limit orders" or "market orders" setting the price or terms of a possible contract. If an entity finds that there are better terms, he would immediately match with the other node and begin a contract. If there isn't a match, the order would sit until someone else places a matching order.

It is likely that farmers will want to mostly be placing market orders until their space is filled, otherwise they may sit idle with underutilized drive space.

Different modules could be used to compare contracts, but the following basic formula could be used:

   (value of data - cost of storage) - (expected retrievals * retrieval cost) - insertion cost - (loss for slow retrieval * time to retrieve)

During initialization of the uploader's software, this formula could be generated and modified automatically (or manually, depending on the uploader's preference). There could also be standardized base profiles such as "personal," "business," "backup," "large data," etc. Over time, these profiles would be adjusted and optimized depending on usage. Short-term contracts would allow these profiles to update more rapidly.

An uploader could swap in different modules to enable more advanced optimization as well (e.g. using neural networks or other adaptive algorithms).

### "Fail-over" Contracts

[TODO]

While a contract is engaged, an uploader may continuously scan the network for additional suitable farmers on a regular basis so that, should a contract fail (or farmer disappear), content can be transferred more quickly from available sources (either the uploader or another farmer, depending on the shard).

There could even be short-term, renewable "fail-over" contracts where a farmer agrees to hold a given amount of space open during the term of the contract (enough to hold the shard). These could be negotiated under separate terms and would be useful specifically in cases where it is extremely important to minimize any delays in re-achieving the desired shard redundancy.

Such contracts would likely be very short-term (e.g. 1 hour) as it would almost always be more profitable for a farmer to host actual data (unless the incentive is high enough).

### Geographic Distribution

[TODO]

### Disputes - "Tell the News"

If, during the course of a contract, one party engages in malicious behavior (effectively breaking the contract), both parties could broadcast the transaction history to the network so other nodes could update their trust values accordingly.

To help maintain fair contracts, it is beneficial to have a decent number of "observer nodes" that each party (uploader and farmer) syndicates their interactions to. This "jury of your peers" could help identify cheating and minimize the power imbalance that could occur if a highly trusted node interacts malicious with a less trusted or "green"/new node.

## Reputation System and Legitimizing Contracts

Reputation is a key aspect of the Storj platform. In the most abstract form, a trust system takes events--observed or reported--and converts them into probabilities for future events. For instance, you could take a list of observed heartbeats and file retrievals from a farmer and use Bayesian inference to predict the probability of whether a file will be retrievable from a given farmer.

### Signed Broadcasts

Nodes wishing to build their trust graphs may watch other nodes and participate in "observer" groups. Such observers would watch for cryptographically signed broadcasts from an uploader indicating the offloading of challenge sets and their corresponding timings. These observer nodes could then watch the verifier node to ensure that the challenges are broadcast at the appropriate time. If they are not, each observer node could lower their trust level for the given node. In a PageRank-like reputation system, this would enable a poor reputation to be relayed to the rest of the network faster, especially if the observer nodes themselves have good reputations.

By taking part in many "observer groups" to the satisfaction of involved parties (e.g. a farmer and uploader), an observer's own reputation could increase. Thus, observing could be a "cheap" way to build reputation initially (and even on an ongoing basis) without needing to risk as many contracts or interactions with less trusted nodes.

Observer nodes could listen to as much or as little data as they wish that is broadcasted from other nodes (by subscribing to them). Nodes could even collectively build a "trust explorer" to allow exploring contract history (akin to blockchain.info).

### Watching Contracts

Specifically, when a farmer and uploader wish to finalize a contract negotiation, they can broadcast their contracts to local nodes which would record them into a "contract ledger." The observer nodes would then watch for events associated with those contracts in order to build or remove trust for each node involved in the contract.

### Data Proxying

Data proxying may be used to help remedy instances where a relative imbalance in trust between two nodes is abused. Imagine a situation where a novice uploader (with an under-established reputation) prepays to upload a file shard to a farmer. A farmer successfully validates his maintenance of the shard by passing several heartbeats then, when the uploader wishes to retrieve his shard, the farmer refuses. The uploader may significantly debase his trust of the farmer, however because of the uploader's unestablished reputation (and the well-established reputation of the farmer), his trust rating may not hold a great deal of weight with other nodes.

To get around this problem, the uploader can arrange to have his shard retrieved through a trusted third party with established trust on the network. If the withholding farmer does not comply, this trusted party can also report his low trust of the node. Unlike in the uploader's case, the rating of the trusted node will be weighted more highly on the network and thus be more damaging to the reputation of the belligerent farmer.

Such data proxying can serve to help dis-incentivize cheating.

## Payment -- "Time to Pay Up"

Payments could be managed by each node running their own instance of `counterpartyd` or using a trusted node that has access to an uploader's private keys (a la Coinbase).

### Retrieving Shards

In addition to a farmer directly retrieving a shard from a farmer, a verification node can act as an intermediary between a farmer and several parties (e.g. content consumers on a website). A farmer could receive requests for data, then send access keys to a verification node asking for payment for the download.

A third-party could then begin downloading shard chunks (pieces of each shard) from the farmer and the verification node can increment a micropayment channel as the downloader confirms that each chunk is received.

Tokens could also enable a JavaScript application in a browser, for example, download content directly from a farmer without having to worry about payment (as long as it has several secret one-time use keys to access the data).

---
**(Alternative System)**

## Challenges and Verification

As discussed in the Storj whitepaper, challenges are used to verify that a farmer is still holding a given file shard. The Storj `downstream` stack currently uses Merkle or Swizzle routines to generate these challenges, but other systems agreeable to the uploader and farmer may also be swapped in.

Before a user uploads an encrypted shard to a farmer, he can encode the shard and generate a series of challenge sets to be used for verification. These challenge sets include both a "challenge" and an "answer."

A challenge meta-scheme such as [HAIL](http://eprint.iacr.org/2008/489.pdf) (developed by RSA) may also prove to be quite useful and can encompass many of the challenge and verification schemes we wish to use.

### Verification and Shard Offloading

While an uploader may issue challenges to farmers holding his shards, this may not always be practical if the uploader's computer goes offline, or he does not wish to set up an external server to manage challenges for him.

In this case, the uploader can submit his challenge sets to one or more "verifier" nodes who are economically incentivized to issue challenges to specified farmers on the uploader's behalf. The verifier's job is to issue these challenges at predetermined times in the future.

After securing the challenge set with a trusted peer, the uploader can then transfer his encoded shard(s) to the desired farmers.

Verifier nodes are rewarded by the uploader only if the challenges they submit are published to peers on the network after the specified node.  The challenge could be published to a blockchain for verification, or broadcast to peers who would automatically update their local trust graphs of the involved nodes.

#### Verification Transactions

In a blockchain-based system, a verification transaction could be performed as follows:

An uploader sends coins to a transaction that has two possible outputs:
* The verifier's address
* The block miner's address

The coins will go to the verifier's address provided that the verifier submits a secret key `k` (the seed for the challenge pair the verifier is holding) after given time `t`. If `k` is submitted before time `t`, then the coins are released to the block miner's address.

*Note: An uploader refund option is also needed here.*

#### Proof Transaction

A similar system would be in place to allow farmer's to get compensated each time they pass a challenge.

An uploader sends coins to a transaction that has two possible outputs:
* A given farmer's address
* The uploader's own address

The coins will go to the farmer's address provided that the farmer submits a value `p` such that the SHA256 hash of `p` matches a hashed challenge response value. If the proof is not submitted within a certain number of seconds after time `t`, the coins would be sent to the uploader's address (in effect, providing a refund).

To help prevent collusion between farmers and verifier nodes, challenges could be disbursed to a large percentage of nodes. Collusion would be highlighted by certain farmers meeting challenges distributed by certain verification nodes, but not by most verification nodes. An uploader (and any nodes watching these transactions) could then lower their trust values through a PageRank-like reputation system.

---

#### Verification Node Alternatives

If an uploader does not wish to work with a semi-anonymous verification node, he could simply offload the challenges to one or more third-party devices he (or trusted friends or family members) control: a VPS, mobile phone or additional computer could all suffice with the correct software.

In addition, trusted entities could build a "traditional" business running their own verification nodes. An uploader could contract with this service to issue challenges on their behalf.

Ideally, such alternatives could be mixed and matched depending on the uploader's tastes.

# Other Resources

The Tribler team (and associates) have performed a lot of excellent research, e.g.:

* [Vlad Dumitrescu's thesis](http://repository.tudelft.nl/assets/uuid:d2a72d3f-d28b-4d9d-998a-b030c2f28aed/thesis.pdf)
* [Dispersy](https://github.com/Tribler/dispersy)
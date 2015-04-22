# Storj Platform Architecture

*Note: This is an early, incomplete draft document that is actively being revised and reorganized. Sections may be added, moved and removed frequently.*

*This architecture document is intended to complement the Storj whitepaper; it is assumed the reader is already familiar with the concepts presented in the paper.*

## Definitions

- Shard - A piece of an encrypted file assigned to a farmer.
- Farmer - A node offering storage to the network.
- Uploader - A node purchasing storage services from a set of farmers.

## Core Concept

Storj’s core is a set of interlocking data transfer, storage verification, negotiation, and payment modules that enable a reliable storage marketplace. The network will be based on enforceable contracts between parties, and thus heavily market-driven.

Additional features such as file preparation and reputation will be implemented as configurable modules, and will allow for 3rd party alterations or replacements. Storj core will include basic modules pre-configured to safe settings.

Storj platform would divided into 5 layers, which are ‘Messaging’, ‘Router’, ‘Service Provider’, ‘Service Consumer’, ‘Payment Channel’. All layers are abstracted like [OSI reference model](http://en.wikipedia.org/wiki/OSI_model), which means these layers can be substituted individually. 

![](http://i.imgur.com/Vh9C4IW.png)

## Communication and Data Transfer

Communication between nodes will be handled by Telehash, or a similar decentralized communication framework. Messages will be signed, publicly broadcast, and auditable by interested third parties.

Instead of using BitTorrent via the `libtorrent` library, Storj will use the Swift transfer protocol `libswift` (libswift.org). LibSwift is newer than BitTorrent, but has several advantages including not requiring any metadata (e.g. no torrent files), LEDBAT, etc. Most importantly, it works at the protocol level so is ultimately much simpler than BitTorrent.

## File Preparation

Before a user uploads their file to the Storj network, they must split their file into one or more pieces, called shards.

### Shard Size - "Right Shoe for the Right Foot"

To minimize overhead on the network, shard size should be selected depending on anticipated utilization and mutability. Files which are less likely to be modified (e.g. archival files) can be collected into larger shards, while more frequently accessed files can be collected and/or broken down into smaller shards.

Intelligent sharding could be achieved by various drop-in modules in the uploader software. Different options (which may be combined) could include:

* Examining the "created" and "last accessed" statistics on given files and using this to determine likelihood of mutability.
* Grouping files by file type: document files may be more likely to change than PDFs, for example.
* Specifying a simple minimum shard size (e.g. 100 MB) and grouping files together if they are smaller than that shard size.
* Train an intelligent classifier to learn how you organize your files and predict the optimal shard size and organization. See [this](http://clgiles.ist.psu.edu/papers/AAAI-97.intelligent.file.organization.pdf) and [this](http://www.allhands.org.uk/2007/proceedings/papers/810.pdf).

### Challenge Preparation

Current verification algorithms require some pre-processing of the shards. The pre-processing required for verification modules “swizzle” and “merkle” are covered in more depth elsewhere.

Once the preparation process is complete, you will have a collection of shards ready to upload with anticipated lifetimes for each (i.e. before you would need to modify the shard contents and/or retrieve the file and recalculate challenges).

### Optional Modules

A recommended module will be included that uniquely encrypts each shard. This prevents malicious farmers and third parties from reading stored data. 

Another recommended module will be included to apply [erasure coding](http://searchstorage.techtarget.com/definition/erasure-coding) to each shard. This would prevent malicious farmers from successfully "ransoming the last piece" of a given shard. Erasure encoding can introduce significant overhead, so the module will come with a variety of default profiles. 

## Contracting

Once an uploader’s file is prepared for the network, he would broadcast a storage request to the Storj network. The simplest contract request would include a desired price point for a given amount of storage. A farmer willing to meet this price point could respond affirmatively through the same decentralized messaging network.

### Contract Negotiation - "Haggling"

Once an uploader has a sufficient trust matrix, he evaluates his storage needs, and formulates a contract request. Contract formats will be versioned, allowing for continuous development, and the addition of third-party features. Early contract versions will be limited to basic functionality, and may enforce recommended standards of verification and encryption.

Contract requests will be encoded in an efficient binary format (e.g. SMILE) and broadcast to the network. This standardized format will contain some or all of the following:

* The size of the shard to be stored (a standardized size).
* The reward for first heartbeat (covering transfer of the shard)
* The reward for intermediate heartbeats (for verifying the farmer still has the shard, e.g. 1 SJCX/heartbeat).
* The reward per shard retrieval (if the uploader wishes to retrieve the shard from the farmer at least once). This could be measured per whole retrieval, or per slice retrieved.
* The number of heartbeats.
* The heartbeat rate.
* The amount of data checked per heartbeat.
* The algorithm used to verify the file type (e.g. Swizzle, Merkle, etc.).
* Contract term/length.
* Shard encryption enforcement (the farmer may require payload encryption, and specify a test to verify this).
* Variability type: if contract is "fixed", the values remain the same if the contract is renewed. If the contract is "variable", terms may be renegotiated prior to renewal. (Much of this could eventually be handled by a smart contract system, such as Ethereum).
* Contract version (new contract types could be created over time, however by including a version a node could determine if it is able to support a given type of contract).

In addition, a farmer may also broadcast his availability and indicate the types of contract (and range of parameters) he is willing to accept. A contract could be agreed upon when parties find partners that meet their respective criteria, or a negotiation process could be entered between two near-matches.

### Contract Dynamics

Contract dynamics can follow similar principles seen in exchanges. Entities can place "limit orders" or "market orders" setting the price or terms of a possible contract. If an entity finds that there are better terms, he would immediately match with the other node and begin a contract. If there isn't a match, the order would sit until someone else places a matching order.

It is likely that farmers will want to mostly be placing market orders until their space is filled, otherwise they may sit idle with underutilized drive space.

This will require farmers and data consumers to be able to determine the effective value of the contract to them.  Determining this effective value will require a detailed model of payoff of accepting or entering a contract given the network conditions and the farmer or consumer parameters, such as cost of bandwidth, cost of storage hardware, value of the data, expected frequency of retrieval, file lifetime, etc...

Contract comparison modules will be fully swappable, but the default formula will be similar to this:

   (value of data - cost of storage) - (expected retrievals * retrieval cost) - (loss for slow retrieval * time to retrieve) - insertion cost

During initialization of the uploader's software, this formula could be generated and modified automatically (or manually, depending on the uploader's preference). There could also be standardized base profiles such as "personal," "business," "backup," "large data," etc. Over time, these profiles would be adjusted and optimized depending on usage. Short-term contracts would allow these profiles to update more rapidly.

An uploader could swap in different modules to enable more advanced optimization as well (e.g. using neural networks or other adaptive algorithms).

### Optional Modules

A recommended module, “Chizer” will be included. Chizer uses the chi-square test to ensure that received shards have high entropy. Shards with high entropy can be safely assumed to be encrypted. Nodes can use Chizer, or another “encryption firewall” module to negotiate and verify encryption requirements.

### "Fail-over" Contracts

While a contract is engaged, an uploader may continuously scan the network for additional suitable farmers on a regular basis so that, should a contract fail (or farmer disappear), content can be transferred more quickly from available sources (either the uploader or another farmer, depending on the shard).

There could even be short-term, renewable "fail-over" contracts where a farmer agrees to hold a given amount of space open during the term of the contract (enough to hold the shard). These could be negotiated under separate terms and would be useful specifically in cases where it is extremely important to minimize any delays in re-achieving the desired shard redundancy.

Such contracts would likely be short-term hedges (e.g. 1 hour) as the opportunity costs incurred by holding open disk space is roughly equivalent to the cost of storing data, plus insertion and retrieval fees.

### Geographic Distribution

Uploaders interested in spreading their file geographically can take a variety of actions to identify potential partner node locations. Geographic distribution will protect against regional disasters, improve the function of CDN-like services via establishment of delivery zones, and allow uploaders to chose to confine their economic transactions to a specific zone (e.g., a government ensuring no file shards are stored outside its borders)

The most basic method is using traceroute on the IP address of a potential partner node. This can be supplemented by a distributed service to filter out the IP addresses of known location-masking services like TOR and VPN. Nodes could also use third-party IP geolocation services to make educated guesses.

Entities with external trust, like data-centers, businesses, and universities, could conceivably publish and self-certify the physical location of their nodes.

## Shard Lifecycle

The lifecycle of a shard stored on the network is fairly simple. The uploader transfers a shard to the farmer, and issues a series of periodic challenges called “heartbeats” to verify shard storage. The uploader may initiate a retrieval at any point. At the end of a contract the farmer may drop the shard.

### Shard Insertion

After contract negotiation has concluded, the uploader initiates shard transfer. Shards will be transferred over the Swift protocol, and verification will take advantage of libswift’s built-in datagram-level integrity checks. As the uploader transfers shard slices, Swift prepends each datagram with its own hash, as well as the hashes of brothers and uncles necessary to connect it to the merkle root. 

As the farmer receives each slice, he verifies its hash, as well as its branch of the merkle tree, and signs acceptance. In return the uploader increments the micropayment channel. The insertion payment is the sum of these slice-verification payments. The farmer stores the shard’s merkle tree.

The uploader is responsible for storing the private key to decrypt the original file, as well as the merkle root of the shards. This enables later retrieval and verification.

### Heartbeats

As discussed in the Storj whitepaper, the uploader issues challenges at pre-agreed intervals. A signed challenge is broadcast by the uploader to the farmer and nearby nodes, and the farmer is given a set period to respond. Failed responses usually indicate a dropped or altered shard, while no response indicates that the farmer is offline or refusing to participate in the challenge process.

Challenge and response formats and timing will vary based on pre-agreed factors. Tunable factors include verification method, amount of shard to be verified, response window, and heartbeat interval, among other things.

A failed heartbeat indicating damage or alteration to the shard could be repaired with the assistance of the uploader and the piece of the original file corresponding to that shard. For example, an uploader choosing not to terminate the contract could leverage libswift’s kilobyte level data integrity scheme to provide corrections for the at-fault farmer.

A challenge meta-scheme such as [HAIL](http://eprint.iacr.org/2008/489.pdf) (developed by RSA) may also prove to be quite useful and can encompass many of the challenge and verification schemes we wish to use.

### Shard Retrieval

To initiate shard retrieval, the uploader (or an authorized party) broadcasts a signed retrieval request. The farmer verifies that the signature of the request is contractually authorized to retrieve the shard and then initiates the shard transfer.

The farmer begins by transferring the merkle tree that describes shard slice hashes, and then proceeds to transfer slices. The retriever verifies the integrity of the tree with his stored merkle root, and uses the tree to verify slices as they come in. Each slice verification concludes with a micropayment to the farmer and the verification process completes with a signed message indicating acceptance and (if necessary) positive termination of the contract.  The retrieval payment is the sum of these slice-verification micropayments.

If the farmer-provided merkle tree fails verification, or a slice fails verification, the retriever broadcasts a failure message to nearby nodes. For slice verifications, his message contains the expected hash of the slice that failed verification. The farmer is given a chance to refute the failure message by providing a corrected shard slice with the expected hash.

## Payment -- "Time to Pay Up"

Payments could be managed by each node running their own instance of `counterpartyd` or using a trusted node that has access to an uploader's private keys (a la Coinbase).

Once a contract is agreed upon by the uploader and a farmer, a micropayment channel between the two parties will be opened. The micropayment structure would be a similar to a dumbbell:

1. The initial "down payment" of SJCX would be large enough to cover the cost of transferring the shard from the uploader to the farmer. This payment would be "made" after the farmer verifiably passes the first heartbeat.
- Subsequent microchannel "payments" would be made after the farmer verifiably passes each subsequent heartbeat.
- The final "end payment" would be paid if the uploader decides to retrieve his shard from the farmer.

Payments (1) and (3) would be larger than the heartbeat payments, hence the dumbbell metaphor.

Once the contract term completes, if the uploader does not wish to retrieve the shard yet, it may be cheaper for him to keep "extending the bar" rather than deal with the cost of transferring the shard to a new farmer.  Due to the nature of micropayments this will require closing the old micropayment channel and opening a new one with a new bond amount.

Either party may terminate the contract early by refusing to participate in the heartbeat process. Early termination may be published by the either party, or inferred by the network as heartbeats cease. In the future, mechanisms may be introduced for early termination after advance notice of a specific number of heartbeats, or other gentle methods.

*The dumbbell payment system will allow for interesting emergent behavior in the network. For some farmers, bandwidth will be expensive, so they can compete by accepting lower intermediate heartbeat payments to compensate for higher "bell" payments for shard uploading and downloading. Low-bandwidth farmers may become more suited for archiving less mutable shards and high-bandwidth farmers may be more competitive at hosting highly-mutable shards (or content for a CDN). High-bandwidth farmers could accept smaller "bell" payments and higher and/or more frequent heartbeat payments.*

### Recorded Contract Status

The transaction built in the micro-payment channel will include a status code in the OP_RETURN field. This status will be updated each time the micropayment channel is incremented. Status codes will be prefixed for easy identification and to prevent overlap with random data.

In early versions the state will be a simple "resolved successfully" or "incomplete." A published transaction with an "incomplete" status indicates some party defaulting on the contract. More statuses and metadata (eg. successful heartbeats, tolerated failures, etc) can be added in later versions.

Because contract status is updated each time the micropayment channel is incremented, and then permanently stored in the blockchain, other nodes can easily scan the blockchain to examine the past actions of potential partner nodes.

### Multi-sig Micropayment Channels

In some cases the farmer and uploader may opt to pre-select an arbitration nodes. The micropayment channel is then set up with 2-of-3 multi-sig, with 1 key for each party. If the transaction completes satisfactorily, both farmer and uploader sign, and no arbitration is needed. If there is a dispute, the farmer and uploader submit their resolution transactions to the arbitrator, who signs and submits one of them, based on his decision.

More complex arbitration arrangements are conceivable with m-of-n key distribution or threshold signatures.

### Alternate Retrieval Payment Systems

In addition to an uploader directly retrieving a shard from a farmer, a verification node can act as an intermediary between a farmer and several parties (e.g. content consumers on a website). A farmer could receive requests for data, then send access keys to a verification node asking for payment for the download.

A third-party could then begin downloading shard slices (pieces of each shard) from the farmer and the verification node can increment a micropayment channel as the uploader confirms that each slice is received.

An uploader could also "pre-pay" for a certain number of shard retrievals. A farmer would then provide a single-use token for each shard retrieval. These tokens could be shared with others to allow third-parties to retrieve shard content. Tokens could also enable a JavaScript application in a browser, for example, download content directly from a farmer without having to worry about payment (as long as it has several secret one-time use keys to access the data).

## Reputation System and Legitimizing Contracts

Reputation is a key aspect of the Storj platform. In the most abstract form, a reputation system takes events--observed or reported--and converts them into probabilities for future events. For instance, you could take a list of observed heartbeats and shard retrievals from a farmer and use Bayesian inference to predict the probability of whether a shard will be retrievable from a given farmer.

Each node maintains a local PageRank reputation graph of the network. This graph associates other nodes’ cryptographic signatures with a trust ranking. Using a signature will allow an entity to change IP addresses and broadcast their new association without losing their established trust.

As an uploader (or node) continues to interact with other nodes on the network through farming contracts, he can continuously update his local reputation matrix. By automatically engaging in "observer groups" (see Reputation section), he can continue to adapt and fine-tune his trust matrix in near real-time. Trust rankings based on the uploader's own interactions would almost certainly be weighted higher than "second-hand" trust scores and could even be kept in a separate trust matrix.

### Reputation Querying - "Watch and Listen"

Essentially, the 'bootstrap process' of a new node interacting with the network is to generate a reputation graph of the network. Before engaging a contract with another node, nodes will query the network to request each node's trust score of the partner in question. In a PageRank reputation system, the trust score could come from direct interactions with the node in question, or through trust scores/trust graphs retrieved from other trusted nodes. 

The node can continue to query the network until he is satisfied that his trust score is representative of the partner’s integrity.This bootstrapping process allows nodes to both generate a list of partner nodes they are willing to contract with, and also determine their relative reputations.

Alternatively, if challenge and verification transactions are broadcast (see next section), a trust matrix could be built by scanning and analyzing a blockchain.

Once a node is sufficiently satisfied that it has an accurate trust matrix of the network (built through direct and indirect observations), it can begin to interact through farming contracts.

### Disputes - "Tell the News"

If, during the course of a contract, one party engages in malicious behavior (effectively breaking the contract), both parties could broadcast the transaction history to the network so other nodes could update their trust values accordingly.

To help maintain fair contracts, it is beneficial to have a decent number of "observer nodes" that each party (uploader and farmer) syndicates their interactions to. This "jury of your peers" could help identify cheating and minimize the power imbalance that could occur if a highly trusted node interacts malicious with a less trusted or "green"/new node.

### Reputation Bootstrapping

If a node is new to the network, it will want to ensure its reputation is high enough that other nodes will be willing to interact with it. This could be possible by enabling a manual trust boost by friendly nodes (e.g. manually entering `node trust [new_node_id] +10` in an appropriate CLI). This would be akin to "letters of recommendation" for a potential student or employee. Because nodes consider the source of a message in reputation computation, reputation earned this way will always reflect the reputation of the recommending node.

It is possible that new farmers and new uploaders could end up pairing with each other in the beginning until their reputation values are high enough to engage more frequently with the network at large. Because of this, new uploaders may wish to maintain a local copy of their files until they are able to interact with sufficiently trusted nodes.

### Observers and Signed Broadcasts

Nodes wishing to build their trust graphs may watch other nodes and participate in "observer" groups. Such observers would watch for cryptographically signed broadcasts from an uploader indicating the offloading of challenge sets and their corresponding timings. These observer nodes could then watch the verifier node to ensure that the challenges are broadcast at the appropriate time. If they are not, each observer node could lower their trust level for the given node. In a PageRank-like reputation system, this would enable a poor reputation to be relayed to the rest of the network faster, especially if the observer nodes themselves have good reputations.

For instance, when a farmer and uploader wish to finalize a contract negotiation, they can broadcast their contracts to local nodes which would record them into a "contract ledger." The observer nodes would then watch for events associated with those contracts in order to build or remove trust for each node involved in the contract.

By taking part in many "observer groups" to the satisfaction of involved parties (e.g. a farmer and uploader), an observer's own reputation could increase. Thus, observing could be a "cheap" way to build reputation initially (and even on an ongoing basis) without needing to risk as many contracts or interactions with less trusted nodes.

Observer nodes could even collectively build a "trust explorer" to allow exploring contract history (akin to blockchain.info).

### TrustDavis

![](http://i.imgur.com/VkbRZN7.png)

[TrustDavis](http://web.cs.ucdavis.edu/~defigued/index_files/trustdavis.pdf) is an  online  reputation  system
that provides insurance against trade fraud by leveraging existing relationships between players. In Storj,
farmer would have insurers who believe the farmer never breaks contracts. The farmer would pay fee(premium) to be insured to insurer. The insurers would pay insurance that is bigger than premium. If contracts would finish successfully, insurers receive premium and insurance they paid. If contracts failed, insurers would receive premium, but insurance would go to the uploader's pocket.

The farmer could hedge the risk with some premium. The more number of their success contracts would increase, the less the premium would be because the trust would increase. On the contrary, once the farmer would break a contract, insurers would never insure them.

What happens when the farmer would claim but uploader would claim against it? We would make the use of [Prisoner's Dilemma](http://en.wikipedia.org/wiki/Prisoner%27s_dilemma). Insurers would vote which one is correct. Majority would win, and minority insurer’s premium would be confiscated. Insurers would be afraid of confiscation so they would be honest. And because all contracts could be verified by 3rd party, we could impose fatal punishments to ‘liars’.

The sequence of TrustDavis would be like below:
* The counterparty contract stores sjcxs from insurers,uploaders and farmers(number of insures of uploader and famer must be same)
* The counterparty contract accepts the claims from farmer and uploader
  1. if uploader and farmer claims ‘success, then ‘success’
  1. if uploader claims and farmer says nothing(expired), then ‘failed on farmer side’
  1. if farmer claims and uploader says nothing(expired), then ‘failed on uploader side’
* if uploader/farmer claims and farmer/uploader claims againt it:
  1. insurers for uploader and farmer check which is correct
  1. vote the check result.
  1. decide the result by majority.
  1. if result is not even, minority insurers lost premium.
  1. if result is even, all insurers lost premium and both uploader and famer get insurance.


### Data Proxying

Data proxying may be used to help remedy instances where a relative imbalance in trust between two nodes is abused. Imagine a situation where a novice uploader (with an under-established reputation) prepays to upload a file shard to a farmer. A farmer successfully validates his maintenance of the shard by passing several heartbeats then, when the uploader wishes to retrieve his shard, the farmer refuses. The uploader may significantly debase his trust of the farmer, however because of the uploader's unestablished reputation (and the well-established reputation of the farmer), his trust rating may not hold a great deal of weight with other nodes.

To get around this problem, the uploader can arrange to have his shard retrieved through a trusted third party with established trust on the network. If the withholding farmer does not comply, this trusted party can also report his low trust of the node. Unlike in the uploader's case, the rating of the trusted node will be weighted more highly on the network and thus be more damaging to the reputation of the belligerent farmer.

Such data proxying can serve to help dis-incentivize cheating.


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

A similar system would be in place to allow farmers to get compensated each time they pass a challenge.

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

# Flowchart of Storj
[This pdf](https://github.com/storj/wiki/raw/master/storj_flowchart.pdf) shows the part of flowchart of Storj. For now only farmer and uploader are considered.


# Other Resources

The Tribler team (and associates) have performed a lot of excellent research, e.g.:

* [Vlad Dumitrescu's thesis](http://repository.tudelft.nl/assets/uuid:d2a72d3f-d28b-4d9d-998a-b030c2f28aed/thesis.pdf)
* [Dispersy](https://github.com/Tribler/dispersy)
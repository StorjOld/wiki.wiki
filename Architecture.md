# Storj Platform Architecture

*Note: This is an early, incomplete draft document that is actively being revised. This architecture document is intended to complement the Storj whitepaper; it is assumed the reader is already familiar with the concepts presented in the paper.*

## Challenges and Verification

As discussed in the Storj whitepaper, challenges are used to verify that a farmer is still holding a given file shard. The Storj `downstream` stack currently uses Merkle or Swizzle routines to generate these challenges, but other systems agreeable to the uploader and farmer may also be swapped in.

Before a user uploads an encrypted shard to a farmer, he can encode the shard and generate a series of challenge sets to be used for verification. These challenge sets include both a "challenge" and an "answer."

### Verification and Shard Offloading

While an uploader may issue challenges to farmers holding his shards, this may not always be practical if the uploader's computer goes offline, or he does not wish to set up an external server to manage challenges for him.

In this case, the uploader can submit his challenge sets to one or more "verifier" nodes who are economically incentivized to issue challenges to specified farmers on the uploader's behalf. The verifier's job is to issue these challenges at predetermined times in the future.

After securing the challenge set with a trusted peer, the uploader can then transfer his encoded shard(s) to the desired farmers.

Verifier nodes are rewarded by the uploader only if the challenges they submit are published to peers on the network after the specified node.  The challenge could be published to a blockchain for verification, or broadcast to peers who would automatically update their local trust graphs of the involved nodes.

#### Verification Transactions

In a blockchain-based system, a verification transaction could be performed as follows:

An uploader sends coins to a transaction that has two possible outputs:
* **The verifier's address**
* The block miner's address

I


## Reputation System

Reputation is a key aspect of the Storj platform. In the most abstract form, a trust system takes events--observed or reported--and converts them into probabilities for future events. For instance, you could take a list of observed heartbeats and file retrievals from a farmer and use Bayesian inference to predict the probability of whether a file will be retrievable from a given farmer.

### Data Proxying

Data proxying may be used to help remedy instances where a relative imbalance in trust between two nodes is abused. Imagine a situation where a novice uploader (with an under-established reputation) prepays to upload a file shard to a farmer. A farmer successfully validates his maintenance of the shard by passing several heartbeats then, when the uploader wishes to retrieve his shard, the farmer refuses. The uploader may significantly debase his trust of the farmer, however because of the uploader's unestablished reputation (and the well-established reputation of the farmer), his trust rating may not hold a great deal of weight with other nodes.

To get around this problem, the uploader can arrange to have his shard retrieved through a trusted third party with established trust on the network. If the withholding farmer does not comply, this trusted party can also report his low trust of the node. Unlike in the uploader's case, the rating of the trusted node will be weighted more highly on the network and thus be more damaging to the reputation of the belligerent farmer.

Such data proxying can serve to help disincentivize cheating.

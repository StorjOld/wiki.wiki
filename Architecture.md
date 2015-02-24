# Storj Platform Architecture

*Note: This is an early draft document that is actively being revised.*

## Trust Model

Trust is a key aspect of the Storj platform. In the most abstract form, a trust system takes events--observed or reported--and converts them into probabilities for future events. For instance, you could take a list of observed heartbeats and file retrievals from a farmer and use Bayesian inference to predict the probability of whether a file will be retrievable from a given farmer.

### Data Proxying

Data proxying may be used to help remedy instances where a relative imbalance in trust between two nodes is abused. Imagine a situation where a novice uploader (with an under-established reputation) prepays to upload a file shard to a farmer. A farmer successfully validates his maintenance of the shard by passing several heartbeats then, when the uploader wishes to retrieve his shard, the farmer refuses. The uploader may significantly debase his trust of the farmer, however because of the uploader's unestablished reputation (and the well-established reputation of the farmer), his trust rating may not hold a great deal of weight with other nodes.

To get around this problem, the uploader can arrange to have his shard retrieved through a trusted third party with established trust on the network. If the withholding farmer does not comply, this trusted party can also report his low trust of the node. Unlike in the uploader's case, the rating of the trusted node will be weighted more highly on the network and thus be more damaging to the reputation of the belligerent farmer.

Such data proxying can serve to help disincentivize cheating.

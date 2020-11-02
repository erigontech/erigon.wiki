This is a rough plans of experiments and potential Data Model transformations. Such transformations should be performed in certain sequence, to make sure we get benefits at every transformation, while paying minimal upfront cost.

### Splitting block body records into individual transaction records

A side-effect of this transformation is dropping block hash from the keys, so that keys become 12 bytes (block num + tx id) instead of 40 bytes (block num + block hash).

### Removing hash from the `txSenders` key

Dependent on the previous change.
The benefit of this change (apart from reduction of the db space, which is marginal) is the ability to construct senders without knowing block hashes at all (so lookup into canonical header hash table).


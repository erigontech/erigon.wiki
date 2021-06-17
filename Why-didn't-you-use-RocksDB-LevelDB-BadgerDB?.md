We often get asked why we opted for our current storage engine, [MDBX](https://github.com/erthink/libmdbx).

# Why not LevelDB / RocksDB?

Answer is pretty simple: no transactions.

Transactions allow us to "stitch together" more complex data objects from more normalised form that is stored in the DB, without loss of consistency (if you do it all in a single read-only transaction). This is used quite a lot in the RPC daemon and simplifies the code a lot. You do not need to explicitly link all the data in the application-level code, you just trust that the database will give you consistent snapshot.

Other than that, Level and Rocks are not ACID. This makes them extremely brittle and prone to corruption on application crash or power failure. Given that node sync from genesis is not cheap or instantaneous, this is a non-starter for us.

# Why not BadgerDB?

BadgerDB, unlike Level or Rocks, does provide transactions. However, there is a next issue we run into: LSM architecture.

Badger is based on [Log-structured merge-tree](https://en.wikipedia.org/wiki/Log-structured_merge-tree). LSM databases (Badger, LevelDB) are slower on average for random reads, and that read times are more volatile. B+tree is faster and more predictable for random reads. LSM databases are great when you need to read large sequential ranges of data, which is not our case.

# Why not BoltDB?

Unlike Badger, Bolt is a Go library, providing storage engine based on B+tree. It originally fit well, and we had BoltDB backend available until September 2020.

Bolt is not actively maintained anymore, and its being a Go library precludes usage and binary compatibility with [Silkworm](https://github.com/torquem-ch/silkworm) and [Akula](https://github.com/rust-ethereum/akula). For this reason we switched to LMDB

# Why not LMDB?

[See this post.](https://github.com/ledgerwatch/erigon/wiki/Criteria-for-transitioning-from-Alpha-to-Beta#switch-from-lmdb-to-mdbx)

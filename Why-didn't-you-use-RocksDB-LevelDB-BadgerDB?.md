There is a very early text on this, but it is in relation to BoltDB. Many other reasons came in since then. https://medium.com/@akhounov/turbo-geth-status-534c10709206 (scroll down to the point 10). Since then, the other reason was that ACID transaction allowed using mutable data structures (flat state representation) without too much risk of corruption, instead of copy-on-write structures (tries basically), which is hard to corrupt even in a database without ACID

In the current data model, I think it would be impossible to implement turbo-geth with either LevelDB or RocksDB. ACID is now a must,
or at least ACI.

Internally, BoltDB/LMDB/MDBX all use copy-on-write structures to provide another very useful feature that we use - Multi-Version-Concurrency-Control. But in this case the copy-on-write structure are implemented not in the application level code (tries), but as a part of the database, which is arguably more efficient.

MVCC allows us to "stitch together" more complex data objects from more normalised form that is stored in the DB, without loss of consistency (if you do it all in a single read-only transaction). This is used quite a lot in the RPC daemon and simplifies the code a lot. You do not need to explicitly link all the data in the application-level code, you just trust that the database will give you consistent snapshot.
Essentially, I would say that BoltDB/LMDB/MBDX feel much more like an old school database (with main difference being lack of secondary indexing built-in and lack of SQL) than things like LevelDB, RocksDB, etc, where there are performance trade-off that put some burden on the applications and restrict their freedom of choice of data models.

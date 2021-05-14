## Block body non-available

This is a hypothetical situation where in the Block Bodies download stage, certain bodies are not available, even though headers for them were available. In such cases, block bodies download stage needs to be aborted, so that headers stage can figure out the reorg.

## Move pre-verified headers from source files into `embed` files.
Also make the files binary to reduce the space in the repository

## Verifying uncles in the block bodies download

## Parallel header verification
Once download is past pre-verified headers, it starts verification header by header, in a single go-routine. Perhaps it is alright though.

## Stage5 seems to be slower
The only explanation I have for now is that download.v2 keeps building header chain in memory while the other stages are working. Perhaps we should turn it off for the initial cycle, because it would be wasteful in most cases. I will do that. But generally, this background chain building (together with remembering blocks coming via NewBlock messages) ensures very quick turn-around through stage1 and stage2 in the fully-synced state. When staged sync comes back to the stage1, in most cases, the header chain and all the bodies will already be loaded
that is by design to make download.v2 quicker to react to the new blocks, especially if there is good peer connectivity

## Printing messages about ethash caches
```
Disk storage enabled for ethash DAGs     dir=/home/chase/.local/share/tg-ethash
```

## Batch size is hard-coded to 512Mb

## Storage mode is hard-coded to default

## vmConfig for Stage5 is hardcoded to always produce receipts

## Panic after unwind (sometimes)
https://github.com/ledgerwatch/turbo-geth/issues/1926

Restart allows you to proceed though

## Errors when responding to receipt requests (not only for v2)
```
ERROR[05-14|09:52:59.951] Failed to derive block receipts fields   hash="a12770…13d6b8" number=2207586  err="transaction and senders count mismatch"
```
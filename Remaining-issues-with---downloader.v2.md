## Block body non-available

This is a hypothetical situation where in the Block Bodies download stage, certain bodies are not available, even though headers for them were available. In such cases, block bodies download stage needs to be aborted, so that headers stage can figure out the reorg.

## Move pre-verified headers from source files into `embed` files.
Also make the files binary to reduce the space in the repository

## Verifying uncles in the block bodies download

## Parallel header verification
Once download is past pre-verified headers, it starts verification header by header, in a single go-routine. Perhaps it is alright though.

## Stage5 seems to be slower
Current hunch is that slowdown may be caused by transaction pool activation not after the initial cycle, but before it.

## Printing messages about ethash caches
```
Disk storage enabled for ethash DAGs     dir=/home/chase/.local/share/tg-ethash
```

## Panic after unwind (sometimes)
https://github.com/ledgerwatch/turbo-geth/issues/1926

Restart allows you to proceed though

## Errors when responding to receipt requests (not only for v2)
```
ERROR[05-14|09:52:59.951] Failed to derive block receipts fields   hash="a12770…13d6b8" number=2207586  err="transaction and senders count mismatch"
```

## High memory usage in Stage3, remaining high in later stages

## When a stage is interrupted, next stage is started but without progress

## Two ENR being created
tg creates two ENRs because it starts P2P stack twice: once as sentry `download.NewSentryServer()` and once as usual `tg.Serve()`


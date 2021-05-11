## Block body non-available

This is a hypothetical situation where in the Block Bodies download stage, certain bodies are not available, even though headers for them were available. In such cases, block bodies download stage needs to be aborted, so that headers stage can figure out the reorg.

## Support for remaining test networks
Rinkeby, Aleut. Also move pre-verified headers from source files into `embed` files.

## Verifying uncles in the block bodies download

## Event newBlockHeader is not sent

## Internal sentry creates `nodes_` directories outside of `datadir`
It tries to create it in the current dir

## Parallel header verification
Once download is past pre-verified headers, it starts verification header by header, in a single go-routine. Perhaps it is alright though.

## Stage 1 appears to be stuck when it is not
It spends a lot of time in `InsertHeaders` function, verifying PoW, but does not print progress. It appears to the users that it is stuck, though it eventually completes.

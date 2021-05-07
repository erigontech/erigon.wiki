## Potential issue with deadlock or not unwinding
Deadlock issue was fixed, it was because txPool was not passed into the new staging sync and so it did not start the pool.
Now the deadlock seems to be occurring quite frequently in the bodies download stage.

## Block body non-available

This is a hypothetical situation where in the Block Bodies download stage, certain bodies are not available, even though headers for them were available. In such cases, block bodies download stage needs to be aborted, so that headers stage can figure out the reorg.

## Support for remaining test networks
Rinkeby, Aleut. Also move pre-verified headers from source files into `embed` files.

## Verifying uncles in the block bodies download

## Fix endianness of `uint256.Int` for the `Status` message from core to sentry.

## Event newBlockHeader is not sent

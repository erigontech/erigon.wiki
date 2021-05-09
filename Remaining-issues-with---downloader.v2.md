## Block body non-available

This is a hypothetical situation where in the Block Bodies download stage, certain bodies are not available, even though headers for them were available. In such cases, block bodies download stage needs to be aborted, so that headers stage can figure out the reorg.

## Support for remaining test networks
Rinkeby, Aleut. Also move pre-verified headers from source files into `embed` files.

## Verifying uncles in the block bodies download


## Event newBlockHeader is not sent

## Implement checkpoint challenge
Send empty responses instead of no response for `GetBlockHeaders` if data is not available
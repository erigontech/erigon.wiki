## Potential issue with deadlock or not unwinding
Deadlock issue was fixed, it was because txPool was not passed into the new staging sync and so it did not start the pool.
Now the deadlock seems to be occurring quite frequently in the bodies download stage.

## Block body non-available

This is a hypothetical situation where in the Block Bodies download stage, certain bodies are not available, even though headers for them were available. In such cases, block bodies download stage needs to be aborted, so that headers stage can figure out the reorg.

## Support for remaining test networks
Rinkeby, Aleut. Also move pre-verified headers from source files into `embed` files.

## Verifying uncles in the block bodies download

## Broadcasting of blocks needs to be revisited (done)

Broadcasting was removed from the headers insertion logic, because it was creating lots of go-routines and overwhelm the machine. Broadcast can happen any the bodies download.

## Save peer IDs that sent headers that ended up having un-available parent

When anchor expires after 10 tries to be extended down, it needs to generate penalty message for the peer that originated that anchor

## fire anchor extension queries from the function where anchor is either created, or extended down (in progress)
This will allow the headers to be fetched and form a chain while other stages are being executed (speeds up visibility of new blocks)

## Add option to connect to external sentry(s)
By default, embedded sentry is used, which in beginning will be option for most users.

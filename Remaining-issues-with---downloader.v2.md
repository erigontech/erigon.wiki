## Potential issue with deadlock or not unwinding
After a while, the node stops doing anything, until is restarted. I did `kill -6` and the log is here:
https://gist.github.com/AlexeyAkhunov/b5d26546942e5c4b10da3391c854cdb2

## Block body non-available

This is a hypothetical situation where in the Block Bodies download stage, certain bodies are not available, even though headers for them were available. In such cases, block bodies download stage needs to be aborted, so that headers stage can figure out the reorg.

## Support for remaining test networks
Rinkeby, Aleut. Also move pre-verified headers from source files into `embed` files.

## Verifying uncles in the block bodies download

## Broadcasting of blocks needs to be revisited

Broadcasting was removed from the headers insertion logic, because it was creating lots of go-routines and overwhelm the machine. Broadcast can happen any the bodies download.

## Save peer IDs that sent headers that ended up having un-available parent

When anchor expires after 10 tries to be extended down, it needs to generate penalty message for the peer that originated that anchor

## fire anchor extension queries from the function where anchor is either created, or extended down
This will allow the headers to be fetched and form a chain while other stages are being executed (speeds up visibility of new blocks)

## Add option to connect to external sentry(s)
By default, embedded sentry is used, which in beginning will be option for most users.

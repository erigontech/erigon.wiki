## Block body non-available

This is a hypothetical situation where in the Block Bodies download stage, certain bodies are not available, even though headers for them were available. In such cases, block bodies download stage needs to be aborted, so that headers stage can figure out the reorg.

## Move pre-verified headers from source files into `embed` files.
Also make the files binary to reduce the space in the repository

## Parallel header verification
Once download is past pre-verified headers, it starts verification header by header, in a single go-routine. Perhaps it is alright though.

## Stage7 (execution) seems to be slower

## Stage3 has unpredictable/volatile duration

## Sometimes stage1 gets stuck while still downloading preverified headers
most probably due to a bug with marking of preverified links


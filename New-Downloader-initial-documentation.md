## Motivation
Infrastructure for downloading headers, block bodies, and receipts that was inherited from go-ethereum does not integrate well with the concept of "Staged Sync" in turbo-geth. The code for this infrastructure is mostly contained in `eth/downloader` package. We would like
to replace it with more minimalistic infrastructure that fits better into "Staged Sync" concept with more judicious use of concurrency and
greater control over database objects, such as transactions.

## Current code
Code for the new downloader process is split between packages `cmd/headers/download`, `turbo/stages`, `turbo/stages/headerdownload`, `/turbo/stages/bodydownload`.

## High-level idea about header download
Header downloader process (represented by the type `headerdownload.HeaderDownload`) maintains data structure containing the collection of "chain bundles". Each chain bundle consists of one anchor and some chain links. Each link corresponds to a block header. Links are connected to each other by `ParentHash` fields. If `ParentHash` of some links do not point to another link in the same bundle, they all must point to the anchor of this bundle. Here is graphic representation of chain bundle:

![Chain bundle 1](https://github.com/ledgerwatch/turbo-geth/blob/master/docs/programmers_guide/chain-bundle-1.png)

And this is an example of multiple links pointing to the same anchor:

![Chain bundle 2](https://github.com/ledgerwatch/turbo-geth/blob/master/docs/programmers_guide/chain-bundle-2.png)

As Header downloader process generates messages to be sent to other network peers, and as it receives messages from the peers, it
keeps updating its collection of chain bundle. In many cases, new messages from other peers contain more block headers, and
processing of these messages results in extending the existing bundles, merging bundles together, or appearance of new bundles.
All such processing is performed by the member function `ProcessSegment` declared in the file `turbo/stages/headerdownload/headers_algo.go`.
As the name of the function suggests, it processes "segments" that are received from the peers. What are the segments?


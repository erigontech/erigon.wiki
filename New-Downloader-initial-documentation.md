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



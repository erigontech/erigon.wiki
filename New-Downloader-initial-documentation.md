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
As the name of the function suggests, it processes "chain segments" that are received from the peers. What are the chain segments?

Chain segments are simply sequences of headers connected to one another, without any branching. For example, this is a chain segment:

![Chain segment](https://github.com/ledgerwatch/turbo-geth/blob/master/docs/programmers_guide/chain-segment.png)

But this is not:

![Not chain segment](https://github.com/ledgerwatch/turbo-geth/blob/master/docs/programmers_guide/not-chain-segment.png)

All the messages containing groups of headers are first split into segments before they are passed to the `ProcessSegment` function.
This makes processing algorithms simpler than they would have been if branching bundles needed to be considered.

The goal of adding more segments is to eventually construct a continous chain of headers starting from some pre-determined lowest point.
This chain can be then verified (in the sense of Proof Of Work or Proof of Authority verification), and committed to the database.
Once a chain of headers is committed to the database, the headers it contains may be evicted from memory to make space for more recent headers, and so on. Eventually, the heaviest existing header chain (also known as "canonical chain") is assembled from segments,
verified, and committed to the database, and turbo-geth can move to the next stage (downloading block bodies).

## Storing chain links in memory

Every chain link is represented by this structure:
```
type Link struct {
	blockHeight uint64
	header      *types.Header
	hash        common.Hash // Hash of the header
	next        []*Link     // Allows iteration over links in ascending block height order
	persisted   bool        // Whether this link comes from the database record
	preverified bool        // Ancestor of pre-verified header
	idx         int         // Index in the heap
}
```

Field `blockHeight` has block height (also known as block number), for faster comparisons when the chain link is used in
data structures like binary heap (extracting block height from the `header.Number`, which is `*big.Int` has non-trivial penalty,
apparently). Field `header` is simply a pointer to the block header associated with this chain link. Field `hash` is a shorthand
for `header.Hash()`, because the latter may also involve some extra work. Field `next` is essentially the reverse of the
`header.ParentHash` links and allows traversing the chain links from parents to children, which is necessary in some cases.


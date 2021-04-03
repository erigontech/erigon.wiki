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
apparently).

Field `header` is simply a pointer to the block header associated with this chain link. Field `hash` is a shorthand
for `header.Hash()`, because the latter may also involve some extra work.

Field `next` is essentially the reverse of the
`header.ParentHash` links and allows traversing the chain links from parents to children, which is necessary for some algorithms.
Field `persisted` is a flag that is set when a chain link gets committed into the database (persisted).

Field `preverified`
(it will probably be replaced by just `verified` soon) is a flag that is set for set of headers that are known to belong to the
canonical chain (i.e. they have been added to the chain and the probability of them being removed is very close to zero).
The hashes of such pre-verified headers are listed in the file `turbo/stages/preverified_hashes_mainnet.go` and similar (for other
network). Any header that is a parent of a pre-verified header, is considered to be pre-verified. Theoretically, it would be
enough to only specify one pre-verified header. But in practice, it makes sense to have a lot of them so that verification
does not require loading the entire header chain first.

Field `idx` has a very specific purpose. When chain link objects are placed into a priority queue (binary heap), it is useful
to remove elements not always from the head of the priority queue (top of the binary heap), but from any location. Implementation
of binary heap in Go allows that using function `heap.Remove`, which requires integer argument - position of the element in the
heap. Using `idx` field, the actual position of chain links within binary heap is tracked (it gets updated in the `Swap` function).

## Priority queues for persisted and non-persisted chain links

Header download process only allows limited number of chain link in memory (by default 1048576). Currently, half of these "slots" are allocated to the persisted chain links, while another half - to the non-persisted chain links. In order to decide which chain links
to evict when the slots become full, two priority queues are used - one for persisted chain links, another - for non-persisted chain
links. The persisted links priority queue puts the link with the lowest block height on the top, therefore the "oldest" headers are getting
cleaned up from memory first. The non-persisted link priority queue, on the other hand, puts the link with the highest block height on the
top, therefore the "youngest" headers are getting clean up from memory first. The "youngest" headers that got removed, will need to
be re-downloaded again.
The idea about keeping "younger" persisted links and "older" non-persisted links is based on the observation that most processing
is happening on the "boundary" between persisted and non-persisted chains.

![Chain link persisted](https://github.com/ledgerwatch/turbo-geth/blob/master/docs/programmers_guide/chain-links-persistent.png)

## How new headers are queried from the peers?

In order to keep up the "supply" of new header segments downloaded from the network peers, the header download process regularly issues
two types of queries to the peers:
1. Skeleton query. It is implemented by `RequestSkeleton` function in the `turbo/stages/headerdownload/header_algos.go` file. Skeleton
query takes advantage of the `Skip` attribute of the `eth` protocol message `GetBlockHeaders`. If `Skip` is set to zero, then the
protocol message means querying block headers forming chain segement, i.e., they are following one another. If `Skip` is not zero
(in the case of `RequestSkeleton` it is `8*192=1536`), the protocol message means querying headers separated by 1536 other headers from each other.
For example, message `GetBlockHeaders{Number: 1000, Length: 5, Skip: 6}`, queries headers with block heights `1000`, `1006`, `1012`,
`1018`, 1024`. Note that skeleton queries are only generated when current number of non-persisted chain bundles (which is equal to number
of anchors) is below certain threshold (currently 16). This is because processing an answer to a skeleton request would normally create up to 192 new anchors, and then it will take some time for the second type of queries (anchor extension queries) to fill the gaps and so reduce the number of anchors.
2. Anchor extension query. It is implemented by `RequestMoreHeaders` function in the `turbo/stages/headerdownload/header_algos.go` file.
The function uses an auxiliary data structure, `anchorQueue` to decide which anchors to select for queries first. This structure,
`anchorQueue` is a priority queue of anchors, priorities by the timestamp of latest anchor extension query issued for an anchor.
Anchors for which the extension queries were not issued for the longest time, come on top. The anchor on top gets repeated query,
but only after certain timeout (currently 5 second) since the last query, and only of the anchor still exists (i.e. it has not been
extended yet). Also, if an anchor gets certain number of extension requests issued (currently 10), but without luck of being extended,
that anchor gets invalidated, and all its descendants get deleted from consideration (`invalidateAnchor` function). This would happen
if anchor was "fake", i.e. it corresponds to a header without existing ancestors.



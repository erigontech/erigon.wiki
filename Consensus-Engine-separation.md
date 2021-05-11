## Validation of headers

![](https://github.com/ledgerwatch/turbo-geth/blob/master/docs/Consensus-Engine-Page-1.png)

## Validation of uncles (EtHash)

![](https://github.com/ledgerwatch/turbo-geth/blob/master/docs/Consensus-Engine-Page-4.png)

## Use of smart contract state for Consensus Engine

![](https://github.com/ledgerwatch/turbo-geth/blob/master/docs/Consensus-Engine-Page-2.png)

## Solution for Staged sync

![](https://github.com/ledgerwatch/turbo-geth/blob/master/docs/Consensus-Engine-Page-3.png)

## Fork choice rule

For choice rule can be thought of a partial order relationship among the set of possible headers.
Being partial order, fork choice rule is:
1. reflexive or irreflexive, depending on whether non-strict or strict definition is required. header `A` is either better than itself (non-strict, `<=`), or not better than itself (strict, `<`)
2. anti-symmetric. if `A` better than `B`, then `B` is worse than `A`)
3. transitive. if `A` better than `B` and `B` is better than `

Core is asking the Consensus Engine to infer the relation between given headers, and perform topological sort.

![](https://github.com/ledgerwatch/turbo-geth/blob/master/docs/Consensus-Engine-Page-5.png)
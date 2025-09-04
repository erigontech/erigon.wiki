This document will list each major type defined and used by Erigon. They are found in `github.com/erigontech/erigon/execution/types` and `github.com/erigontech/erigon-lib/common`

## Address and Hash

**package:** `github.com/erigontech/erigon-lib/common`

```go
type Address [20]byte
```

Address represents the 20-byte address of an Ethereum account.

```go
type Hash [32]byte
```

Hash represents the 32-byte Keccak256 hash of arbitrary data. Address represents the 20-byte standard Ethereum Address.

Both Hash and Address are byte arrays.

## Transaction

```go
type Transaction struct {
    data txdata
    time time.Time

    // caches
    hash atomic.Value
    size atomic.Value
    from atomic.Value
}

type txdata struct {
    AccountNonce uint64
    Price        uint256.Int
    GasLimit     uint64
    Recipient    *common.Address
    Amount       uint256.Int
    Payload      []byte

    // Signature values
    V uint256.Int
    R uint256.Int
    S uint256.Int

    // This is only used when marshaling to JSON.
    Hash *common.Hash `json:"hash" rlp:"-"`
}

type Transactions []*Transaction
```

Represents an Ethereum Transaction.

- **from**: Transaction's sender.
- **txData.AccountNonce**: Transaction's nonce.
- **txdata.Price**: Price of each unit of gas.
- **txdata.GasLimit**: Maximum amount of units of gas the transaction can use.
- **txdata.Recipient**: Recipient of the transaction.
- **txdata.Amount**: Amount of ether sent along the transaction.
- **txdata.Payload**: Transaction's data, meant to execute contract code.
- **Transactions type**: An alias for an array of Transaction. Instead of `[]Transaction`, `Transactions` can be used.

## Block Header

**package:** `github.com/erigontech/erigon/execution/types`

```go
type Header struct {
    ParentHash  common.Hash
    UncleHash   common.Hash
    Coinbase    common.Address
    Root        common.Hash
    TxHash      common.Hash
    ReceiptHash common.Hash
    Difficulty  *big.Int
    Number      *big.Int
    GasLimit    uint64
    GasUsed     uint64
    Time        uint64
    Extra       []byte
    MixDigest   common.Hash
    Nonce       BlockNonce
}
```

Represents a block header.

- **ParentHash**: The hash of the block that comes before the header's block.
- **UncleHash**: The uncle hash if there is one.
- **Coinbase**: The address of the miner that mined the block.
- **Root**: Merkle root of the header.
- **TxHash**: The hash of the block's transactions.
- **ReceiptHash**: The hash of the block's transaction receipts.
- **Difficulty**: The total difficulty of the block.
- **Number**: The associated block number.
- **GasLimit**: The block's gas limit.
- **GasUsed**: The gas used by the transactions included in the block.
- **Time**: Block's timestamp.

## Block

```go
type Block struct {
    header       *Header
    uncles       []*Header
    transactions Transactions

    hash atomic.Value
    size atomic.Value

    td *big.Int

    // These fields are used by package eth to track
    // inter-peer block relay.
    ReceivedAt   time.Time
    ReceivedFrom interface{}
}
```

Represents a block of the chain.

- **header**: Block's header.
- **uncles**: Block's uncles headers block.
- **transactions**: Array of transactions included in the block.
- **td**: Total difficulty accumulated up to the block. Sum of all previous blocks' difficulties + block difficulty.

## Account

**package:** `github.com/erigontech/erigon/execution/types/accounts`

```go
type Account struct {
    Initialised bool
    Nonce       uint64
    Balance     uint256.Int
    Root        common.Hash
    CodeHash    common.Hash
    Incarnation uint64
}
```

- **Nonce**: Number of type `uint64`. Nonce of the account (aka. the transaction of the account).
- **Balance**: Balance is denominated in wei, and there are 10^18 wei in each Ether.
- **Root**: Merkle root of the smart contract storage, organized into a tree. Non-contract accounts cannot have storage, therefore root makes sense only for smart contract accounts.
- **Code hash**: Hash of the bytecode (deployed code) of a smart contract.
- **Incarnation**: A digit which increases each `SELFDESTRUCT` or `CREATE2` opcodes. In fact, it would be possible to create an account with very big storage (increase storage size during many blocks). Then delete this account (`SELFDESTRUCT`). This attack vector would cause nodes to hang for several minutes.

**Important Note:** Accounts are not directly linked to their addresses; they are linked as key-value in the database.
# Introduction
Scorum is a blockchain powered sports media platform built for sports fans worldwide and designed to reward content creators and creators in a fair and transparent economy. <br/> https://scorumcoins.com/ <br/>
Source code  of a Scorum node is available at https://github.com/scorum/scorum 

# Chains
There are two running chains: main and test exposing rpc via websockets and http

### TestNet
https://testnet.scorum.work <br/> wss://testnet.scorum.work

### MainNet
https://prodnet.scorum.com <br/> wss://prodnet.scorum.com 

### Clients

There are few clients to connect to Scorum chains

* Javascript https://github.com/scorum/scorum-js
* Golang https://github.com/scorum/scorum-go 

# Golang API Methods

### GetAccountScrToScrTransfers
```go
GetAccountScrToScrTransfers(name string, from int32, limit int32)
```
Retrieve account trasnfers history <br/>
Account operations are numerated from 0 to N where N is the most recent operation. <br/> 
This method returns operations in the range `[from - limit, from]`, where
* *from* - the absolute sequence number (`id`) of operation, -1 means most recent.
* *limit* - the maximum number of items that can be returned. Range `[1 to 100]`, must be lesser than `from` parameter.
* Example: for `operations=[0,.., 8,9,10,11,12,.., N]`, `from=10`, `limit=3` result is `[8,9,10]`

<details><summary>Request example</summary>
<p>

```json
{
  "method": "call",
  "params": [
    "account_history_api",
    "get_account_scr_to_scr_transfers",
    [
      "kristie",
      -1,
      20
    ]
  ],
  "id": 1
}
```

</p>
</details>

<details><summary>Response example</summary>
<p>

```json
{
  "id": 1,
  "result": [
    [
      0,
      {
        "trx_id": "ecf56d3646b0af2fea6a6009c734593cb8f5a74e",
        "block": 7563,
        "trx_in_block": 0,
        "op_in_trx": 0,
        "virtual_op": 0,
        "timestamp": "2018-03-27T15:48:06",
        "op": [
          "transfer",
          {
            "from": "sheldon",
            "to": "kristie",
            "amount": "1.000000000 SCR",
            "memo": ""
          }
        ]
      }
    ],
    [
      1,
      {
        "trx_id": "4c64fe61753beefbb514fc275dadc48dab9236de",
        "block": 28113,
        "trx_in_block": 0,
        "op_in_trx": 0,
        "virtual_op": 0,
        "timestamp": "2018-03-28T08:55:51",
        "op": [
          "transfer",
          {
            "from": "sheldon",
            "to": "kristie",
            "amount": "1.000000000 SCR",
            "memo": ""
          }
        ]
      }
    ]
  ]
}
```

</p>
</details>

### GetChainProperties
```go
GetChainProperties()
```

Get blockchain dynamic global properties, e.g. head block number, average block size, node time, head block id, current witness etc. 

<details><summary>Request example</summary>
<p>


```json
{
  "method": "call",
  "params": [
    "chain_api",
    "get_chain_properties", [ ]
  ],
  "id": 1
}
```

</p>
</details>

<details><summary>Response example</summary>
<p>


```json
{
  "id": 1,
  "result": {
    "id": 0,
    "average_block_size": 0,
    "current_reserve_ratio": 1,
    "max_virtual_bandwidth": "0",
    "chain_id": "d3c1f19a4947c296446583f988c43fd1a83818fabaf3454a0020198cb361ebd2",
    "head_block_id": "000fdde644da5123c63ce4d0fd6f7133cf62e6fd",
    "head_block_number": 1039846,
    "last_irreversible_block_number": 1039827,
    "current_aslot": 1043280,
    "time": "2018-05-02T14:54:00",
    "current_witness": "scorumwitness25",
    "median_chain_props": {
      "account_creation_fee": "0.000000025 SCR",
      "maximum_block_size": 131072
    },
    "majority_version": "0.0.1",
    "hf_version": "0.0.0"
  }
}
```

</p>
</details>

### GetBlock
```go
GetBlock(blockNum uint32)
```

Get a full signed block by the given block number

<details><summary>Request example</summary>
<p>


```json
{
  "method": "call",
  "params": [
    "blockchain_history_api",
    "get_block", [ 56891]
  ],
  "id": 1
}
```

</p>
</details>

<details><summary>Response example</summary>
<p>


```json
{
  "id": 1,
  "result": {
    "previous": "0000de3a5d759541d0184bcc1cb9b76303894b72",
    "timestamp": "2018-03-29T08:54:51",
    "witness": "scorumwitness12",
    "transaction_merkle_root": "0000000000000000000000000000000000000000",
    "extensions": [
      
    ],
    "witness_signature": "20304890af58022e039f49ba4b2c3ba7bff48bce37b6ad436c184e6a205eb8ef894a93c10837006af864702b021ffbcf6460b99b41fd73d00b698c4bb8281b358b",
    "transactions": [
      "977e6fc407e03707d6320a287213614a7269ae26",
      {
        "ref_block_num": 3791,
        "ref_block_prefix": 148137648,
        "expiration": "2018-04-10T07:21:45",
        "operations": [
          [
            "transfer",
            {
              "from": "tt-55-5",
              "to": "tt-55-5",
              "amount": "50.000000000 SCR",
              "memo": ""
            }
          ]
        ],
        "extensions": [ ],
        "signatures": ["2010356874f9b453163110da5fd5d821f885c2d54e5872ade1dbc1d7218ae0d52a62d4879053e9eafb644e9320223a58f65aaa1c5f3c30ead8d27e9631a3043867"]
      }
    ],
    "block_id": "0000de3b0d0043362d71e8349eefe91d265fff5b",
    "signing_key": "SCR5t2hgmTcVTn2sb5gmDEa2cCjmcd3frjPdrJFQczw27YstnGzuR",
    "transaction_ids": [ ]
  }
}
```

</p>
</details>

### BroadcastTransactionSynchronous
```go
BroadcastTransactionSynchronous(tx Transaction)
```

Broadcast transaction and wait for its repsone.

<details><summary>Request example</summary>
<p>


```json
{
  "method": "call",
  "params": [
    "network_broadcast_api",
    "broadcast_transaction_synchronous",
    [
      {
        "ref_block_num": 57794,
        "ref_block_prefix": 2616408844,
        "expiration": "2018-03-29T09:51:06",
        "operations": [
          [
            "transfer",
            {
              "from": "kristie",
              "to": "roselle",
              "amount": "0.000000100 SCR",
              "memo": "dep2"
            }
          ]
        ],
        "signatures": ["201da0649a866f2bce071ab798b74ab0a28cb95ee86f324077a76f0e5e414b70a34fa076cde197f2373c11b175b04c2c23e1a8b4316df3c81faab3560a5684a160"]
      }
    ]
  ],
  "id": 3
}
```

</p>
</details>

<details><summary>Response example</summary>
<p>


```json
{
  "id": 3,
  "result": {
    "id": "3dcbfbbf9ed9e47dd1c3a040f5487406a3338970",
    "block_num": 57817,
    "trx_num": 0,
    "expired": false
  }
}
```

</p>
</details>

### GetOperationsInBlock
```go
GetOperationsInBlock(blockNum uint32, operationFilter applied_operation_type)
```

Retrieve operations provided in the given block. <br/>
Parameter `operationFilter` can take one of the next values: `all, not_virt, virt, market`. <br/>
For stock purposes use `market` filter.

<details><summary>Request example</summary>
<p>


```json
{
  "method": "call",
  "params": [
    "blockchain_history_api",
    "get_ops_in_block",
    [
      127,
      "market"
    ]
  ],
  "id": 1
}
```

</p>
</details>

<details><summary>Response example</summary>
<p>


```json
{
  "id": 1,
  "result": [
    [
      126,
      {
        "trx_id": "8f4e4dabea6ce0fbfcf4096e105342fbc470a60c",
        "block": 127,
        "trx_in_block": 0,
        "op_in_trx": 0,
        "timestamp": "2018-03-27T09:36:18",
        "op": [
          "transfer",
               {
                  "from":"tt-55-5",
                  "to":"tt-55-5",
                  "amount":"50.000000000 SCR",
                  "memo":""
               }
        ]
      }
    ],
    [
      127,
      {
        "trx_id": "0000000000000000000000000000000000000000",
        "block": 127,
        "trx_in_block": 1,
        "op_in_trx": 1,
        "timestamp": "2018-03-27T09:36:21",
        "op": [
          "transfer",
               {
                  "from":"aaa",
                  "to":"bbbb",
                  "amount":"500.000000000 SCR",
                  "memo":""
               }
        ]
      }
    ]
  ]
}
```

</p>
</details>

### Last irreversible block
Response of the `GetChainProperties()` method has a property called **last_irreversible_block_number**. <br/>
Any transaction in a block created before this number is treated as fixed in the blockchain and cannot be reverted.

# Deposit system
### Incoming
Transaction processing flow for any deposit system (**DS**) in particular stock exchange might be implemented as:
* There is a monitor listening for changes in the given **DS**’s Scorum account. 
* Periodically, e.g. once in `10` seconds the `GetAccountScrToScrTransfers` method is called, passing `-1` as the `from argument` and `1` as the `limit` argument. The response contains only one (the most recent) operation and its `sequence number`. 
* The `sequence number` of operation is compared with the `sequence number` retrieved at the previous call of `GetAccountScrToScrTransfers`. If there is any `difference` (`curr - prev > 0`) then some transactions have occurred. 
* **DS** stores the `sequence number`. It will be needed to prevent going through the whole history again if the monitor was restarted.
* `GetAccountScrToScrTransfers` is called passing current `sequence number` and the `difference`. A set of newly occured operations is returned in response.
* **DS** calls `GetChainProperties` to get `LastIrreversibleBlockNumber`. 
* **DS** takes only Transfers occurred before and within `LastIrreversibleBlockNumber` block
* **DS** reads the `Memo` field from the Transfer operation object. `Memo` is how deposit matched with the incoming transfers. In a simple case the `Memo` field should contain the exact deposit number. More advance usage - having a table with deposit numbers and unique generated number. `Memo` -> `Unique number` -> `Deposit number`. It allows **DS** to hide the real deposit numbers. 
* The corresponding deposit is updated with the transfer amount in SCR. If there is no such a deposit the transfer should be stored for later investigation.

This is how the Send To form looks like in the Scorum wallet https://wallet.scorum.com 

<p align="center">
<img src="https://github.com/scorum/scorum/wiki/images/web_wallet_transfers.png" alt="Scorum Wallet Transfers" width="309" height="392">
</p>

* **To** - contains Scorum account Exchange name
* **Memo** - deposit number. This is how incoming transfer is matched with the deposit
* **Amount** - amount of SCR to transfer

### Outgoing
* Transactions are broadcasted by using the `BroadcastTransactionSynchronous` method. Each transaction might contain one or more operations and should be signed with one or more accounts signatures. 
* Response of the method returns a block number the transaction assigned to.
* To make sure that the transaction is irreversible then block number should be compared with `LastIrreversibleBlockNumber` returned by `GetChainProperties`.
* As soon as block become irreversible call `GetOperationsInBlock` and make sure that the given transaction is listed in the block.

### Deposit example
https://github.com/scorum/scorum-go/tree/master/examples/deposits 

The example represent a deposits system (**DS**) and consists of two main parts:
* Incoming transfers monitor
  * Pull history operations each 10 seconds
  * Take only operations created in blocks with number <= LastIrreversibleBlockNumber
  * Increase deposits balances with the transferred amounts
* Payout
  * Choose a random deposit
  * Make a transfer transaction
  * Update deposits balances with the transferred amounts

<p align="center">
<img src="https://github.com/scorum/scorum/wiki/images/monitor_transfers_scheme.png" alt="Monitor Transfers Scheme">
</p>

<p align="center">
<img src="https://github.com/scorum/scorum/wiki/images/broadcast_transfers_scheme.png" alt="Broadcast Transfers Scheme">
</p>
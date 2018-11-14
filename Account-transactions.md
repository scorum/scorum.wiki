# Introduction
Scorum is a blockchain powered sports media platform built for sports fans worldwide and designed to reward content creators and creators in a fair and transparent economy. <br/> https://scorumcoins.com/ <br/>
Source code  of a Scorum node is available at https://github.com/scorum/scorum 

# Chains
There are two running chains: main and test exposing rpc via websockets and http

### TestNet
https://testnet.scorum.com <br/> wss://testnet.scorum.com

### MainNet
https://prodnet.scorum.com <br/> wss://prodnet.scorum.com 

### Clients

There are few clients to connect to Scorum chains

* Javascript https://github.com/scorum/scorum-js
* Golang https://github.com/scorum/scorum-go 

# Methods

### GetAccountScrToScrTransfers(name string, from int32, limit int32)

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

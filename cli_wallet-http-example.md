```bash
./cli_wallet --rpc-http-endpoint 127.0.0.1:8093 --rpc-http-allowip 127.0.0.1
```

```bash
curl http://127.0.0.1:8093 --data '{"jsonrpc": "2.0", "method": "update_witness", "params": ["leonarda", "leonarda.com", "SCR7zPNg5nAsJjP9gvMfQ4UnAwDwf91WPYC8KFzobtMuQ52ns1D6T", { "account_creation_fee": "0.100000000 SCR", "maximum_block_size": 131072 }, true], "id": 1}'
```

```json
{
    "id": 1,
    "result": {
        "ref_block_num": 43373,
        "ref_block_prefix": 3024926801,
        "expiration": "2018-10-19T12:45:48",
        "operations": [
            [
                "witness_update",
                {
                    "owner": "leonarda",
                    "url": "leonarda.com",
                    "block_signing_key": "SCR7zPNg5nAsJjP9gvMfQ4UnAwDwf91WPYC8KFzobtMuQ52ns1D6T",
                    "proposed_chain_props": {
                        "account_creation_fee": "0.100000000 SCR",
                        "maximum_block_size": 131072
                    }
                }
            ]
        ],
        "extensions": [],
        "signatures": [
            "1f3b6bc5a469ad9d953044101802981959f52e322d92bcde733b735864dae055050a381246c11a22b3217b33e412f5473c0eed151148e6f87e1b09c4d9a9e58c18"
        ],
        "transaction_id": "59aeda3ea8b840d6534be16acc50459e489e946e",
        "block_num": 2271598,
        "transaction_num": 0
    }
}
```
### 0. [System requirements](https://github.com/scorum/scorum#system-requirements)
### 1. Download and setup project
There are two ways:
* [using docker image](https://github.com/scorum/scorum/wiki/How-to:-run-node-using-docker-image)
* [using pre-compiled binary](https://github.com/scorum/scorum/wiki/How-to:-run-node-using-scorumd-binary)

### 2. Edit configuration file

**2.a.** Use existing template config for witness node

Download [this file](https://github.com/scorum/scorum/wiki/config.ini.witness.example) and save as/replace existing _config.ini_ in root folder of your node.

**2.b.** Or edit template generated on start of your node

Add neccessary parameters to config file:
* specify at least one correct seed-node address (needs to sync your node with existing blockchain)
```ini
seed-node = seed1.scorum.com
seed-node = seed2.scorum.com
seed-node = seed3.scorum.com
seed-node = seed4.scorum.com
seed-node = seed5.scorum.com
seed-node = seed6.scorum.com
seed-node = seed7.scorum.com
seed-node = seed8.scorum.com
```
* Leave **blockchain_monitoring**, add **witness** (needs to produce blocks by your node) and remove other plugins in **enable-plugin** field
```ini
enable-plugin = blockchain_monitoring witness
```
* Uncomment and add **active_sp_holders_reward_operation, producer_reward_operation** to history-blacklist-ops field (needs to reduce hard disk memory usage)
```ini
history-blacklist-ops = active_sp_holders_reward_operation, producer_reward_operation
```
* Other parameters you could edit based on your needs. More details you could find [here](https://github.com/scorum/scorum/wiki/How-to:-edit-configuration-file-of-node)

### 3. Synchronize your node with network
Start your node. In logs should present rows like:
```
2018-08-13T12:16:25.855407 p2p    node.cpp:3304                 send_sync_block_to_n ] Successfully pushed sync block 9995 (id:0000270b493a9a2762cfafc7b1094047b2657b75)                        (task: send_sync_block_to_node_delegate)
2018-08-13T12:16:25.856107 p2p    node.cpp:3304                 send_sync_block_to_n ] Successfully pushed sync block 9996 (id:0000270caea8dc42952abdbc91478fe3639e0e5c)                        (task: send_sync_block_to_node_delegate)
```
or
```
2018-08-13T12:16:25.857437 th_a   application.cpp:574           handle_block         ] Syncing Blockchain --- Got block: #10000 time: 2018-03-23T23:57:03                       (task: invoke handle_block)
```

Wait until in logs will appear something like:
```
2018-08-13T14:27:27.118801 th_a   application.cpp:603           handle_block         ] Got 1 transactions on block 4049072 by abolinbsu -- latency: 118 ms			(task: invoke handle_block)
2018-08-13T14:27:30.124238 th_a   application.cpp:603           handle_block         ] Got 0 transactions on block 4049073 by andrew -- latency: 124 ms			(task: invoke handle_block)
```

### 4. Update your account to witness account
* Read guide about [cli_wallet](https://github.com/scorum/scorum/wiki/How-to-run-cli_wallet) and set it up
* Using _cli_wallet_ connect to your running node. By default is
```bash
./cli_wallet -s ws://localhost:8090
```
* generate new keys for signig blocks
```
unlocked >>> suggest_brain_key
# output like:
{
  "brain_priv_key": "STYLING JUICILY PARMAK CLIMA MOAN JASMONE ACTIN PENTIT BLACKIT CULTURE FEER BOHEA PERACID TURDINE LORDLY ULE",
  "wif_priv_key": "5KDpEALUMGCcbX68u8VubX7kssKr1V9VFDtUgeWVqdJx26ddAAx",
  "pub_key": "SCR5Y7q28pQfTKEYKGub2uGFw33wCo3aSK67Y2cSpvYeB9otcH714"
}
# save those keys, they will be used in next steps
```
* update your account to witness using `update_witness`
```
unlocked >>> update_witness "ACCOUNTNAME" "URL" "PUB_KEY" {"account_creation_fee": "0.100000000 SCR", "maximum_block_size": 131072} true
# here replace 
# ACOUNTNAME with your account name
# URL with any url/text you want (your account name, your website, etc.)
# PUB_KEY with pub_key generated in previous step
```
* output should look like
```
{
  "ref_block_num": 4241,
  "ref_block_prefix": 3874182660,
  "expiration": "2018-08-20T15:58:00",
  "operations": [[
      "witness_update",{
        "owner": "testwitness",
        "url": "testwitness",
        "block_signing_key": "SCR1111111111111111111111111111111114T1Anm",
        "proposed_chain_props": {
          "account_creation_fee": "0.100000000 SCR",
          "maximum_block_size": 131072
        }
      }
    ]
  ],
  "extensions": [],
  "signatures": [
    "1f4d5ddbd4e51a1c233f6e4234c0277543aa149fc5551478b2509ed409b9f77183184ec5631e949d33ca5e201fa858bbfc0a414a45a4bca0407fd90e0e58aa1ac2"
  ],
  "transaction_id": "8957e9b0872d08d616688d0ddcfe0e17c6b71b56",
  "block_num": 921746,
  "transaction_num": 0
}
```
* to check if your operation was successfully accepted by network do:
```
unlocked>> get_ops_in_block BLOCK_NUM 0
# where BLOCK_NUM is 'block_num' filed you received as response in previous step
# example:
unlocked>> get_ops_in_block 921746 0
...
      "op": [
        "witness_update",{
          "owner": "testwitness",
          "url": "testwitness",
          "block_signing_key": "SCR1111111111111111111111111111111114T1Anm",
          "proposed_chain_props": {
            "account_creation_fee": "0.100000000 SCR",
            "maximum_block_size": 131072
          }
...
```
* now you could close `cli_wallet` using `Ctrl+D`.

### 5. Add witness credentials to node config file

* **Stop your node**
* Add your account name and `wif_priv_key` generated in 4. step to config file . Example:
```ini
witness = "my_account_name"
private-key = 5KDpEALUMGCcbX68u8VubX7kssKr1V9VFDtUgeWVqdJx26ddAAx
```
* Start again your node

### 6. Vote for your witness

* Again run `cli_wallet` and vote for your own account to became witness
```
unlocked >>> vote_for_witness ACCOUNTNAME ACCOUNTNAME true true
# replace ACCOUNTNAME with your account name
```

### X. Remove witness from the schedule
If you want to update/resync node it can take valuable time of mining schedule. To avoid mising block witness must reset own mining key. Login with `cli_wallet` (see instructions above) and set empty key `SCR1111111111111111111111111111111114T1Anm`:
```
unlocked >>> update_witness ACCOUNTNAME "URL" "SCR1111111111111111111111111111111114T1Anm" {"account_creation_fee": "0.100000000 SCR", "maximum_block_size": 131072} true
```

To became witness again we recommend repeat steps 4. and 5. If you want to use old `PUB_KEY` then just `update_witness` command execution will be enough.


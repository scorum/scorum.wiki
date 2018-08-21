### 0. Basics
By default config file is located in
* `witness_node_data_dir` folder if you are running node from `scorumd` binary
* in mounted directory you have specified executing `docker run` command

Some parameters in config file could be specified multiple times. In such cases there are comments

Config templates:
* [default config](https://github.com/scorum/scorum/wiki/config.ini.example/)
* [witness config](https://github.com/scorum/scorum/wiki/config.ini.witness.example/)
* [rpc config](https://github.com/scorum/scorum/wiki/config.ini.rpc.example/)

### 1. Network parameters
* `p2p-endpoint` - peer port. Required in most cases: if you want to synchronize your node with network or run witness node
```ini
p2p-endpoint = 0.0.0.0:2001
```
* `seed-node` - address of seed nodes to synchronize with. [List of seed nodes](https://github.com/scorum/scorum/wiki/Seeds)
```ini
seed-node = seed1.scorum.com
seed-node = seed2.scorum.com
```
* `rpc-endpoint` - client port. Could be not specified if you are planning to use your node only as seed node. Should be opened to connect with [cli_wallet](https://github.com/scorum/scorum/wiki/How-to-run-cli_wallet)
```ini
rpc-endpoint = 0.0.0.0:8090
```

### 2. Files parameters
* `data-dir` - Root directory containing by default database (_blockhain_ dir), log files (_logs_ dir), p2p configuration (_p2p_ dir), config.ini file. Default value is `witness_node_data_dir`
```ini
data-dir = "witness_node_data_dir"
```
* `shared-file-dir` - Directory where database (shared memory file) is located. Relative values depends on `data-dir` value. Default value is `blockhain`, default path is `witness_node_data_dir/blockchain`
```ini
shared-file-dir = "blockchain"
```
* `shared-file-size` - Maximum size of database file (consumed hard disk space). Parameter could be updated with bigger value without node resync. Default value is `5G`.
```ini
shared-file-size = 5G
```

**WARNING** You should [add some history operations to blacklist](https://github.com/scorum/scorum/wiki/How-to%3A-edit-configuration-file-of-node#6-statistics-and-history-parameters) to fit in `5GB` limit! Otherwise node will require more then `130GB`

### 3. Plugins & APIs parameters

Detailed **technical documentation** you could see [here](http://scblockchain.scorum.com/docs/release/html/index.html)

**`public-api`** - list of public APIs to listen `curl` or `cli_wallet` requests.
* `database_api` - do not require any plugin
* `login_api` - do not require any plugin
* `network_brodcast_api` - do not require any plugin
* `account_by_key_api` - require _account_by_key_ plugin
* `blockchain_history_api` - require _blockhain_hisory_ plugin
* `account_history_api` - require _blockhain_hisory_ plugin
* `account_statistic_api` - require _account_statistics_ plugin
* `blockchain_statistics_api`  - require _blockhain_monitoring_ plugin
* `node_monitoring_api`  - require _blockhain_monitoring_ plugin
* `tags_api` - require _tags_ plugin

```ini
public-api = database_api login_api network_brodcast_api blockchain_history_api account_history_api
```

**`enable-plugin`** - list of plugins to enable.
* `blockchain_history` - provides blockchain_history_api_ and _account_history_api_
* `account_by_key` - provides _account_by_key_api_
* `account_statistics` - provides _account_statistics_api_
* `blockchain_monitoring` provides _blockchain_statistics_api_ and _node_monitoring_api_
* `witness` - do not provide any API
* `tags` - provides _tags_api_

```ini
enable-plugin = blockchain_history witness
```

**WARNING** - any addition/removing of plugins in config will force your node to enable **replay/resync** modes

### 4. Witness parameters
To enable witness should be specified **witness** plugin in `enable-plugin` parameter.
* `witness` - name of account to be witness.
```ini
witness = "my_account"
```
* `private-key` - private key you get after [updating your account to witness](https://github.com/scorum/scorum/wiki/How-to-run-your-own-witness-node#4-update-your-account-to-witness-account)
```ini
private-key = 5Hv9K8woDyRzKx88egW2PwRLbcLU12JZe14oa3EWc1u2WPcAy2n
```

### 5. Replay and resync parameters
* `replay-blockchain` - Delete shared memory files and restore database from saved index file (e.g. locally, without connection to network). Defailt is `false`
```ini
replay-blockchain = false
```
* `resync-blockchain`- Delete shared memory files and sync nodes with network.
```ini
resync-blockchain = false
```

### 6. Statistics and history parameters
To enable account statistics should be specified **account_statistics** plugin in `enable-plugin` parameter.
* `account-stats-bucket-size`
* `account-stats-history-per-bucket`
* `account-stats-tracked-accounts`

To enable blockchain statistics should be specified **blockchain_monitoring** plugin in `enable-plugin` parameter.
* `chain-stats-bucket-size`
* `chain-stats-history-per-bucket`

Operations balcklist/whitelist:
* `history-whitelist-ops` - Defines a list of operations which will be explicitly logged.
* `history-blacklist-ops` - Defines a list of operations which will be explicitly ignored.
```ini
history-blacklist-ops = active_sp_holders_reward_operation, producer_reward_operation
# those operations should be backlisted to avoid too high disk space usage
```

### 7. Logging parameters
* `log-appender`
* `log-logger`

Example:
```ini
log-appender = {"appender":"stderr","stream":"std_error"}
log-appender = {"appender":"node",  "stream":"logs/node.log",  "rotation_interval_minutes":"60", "rotation_limit_hours":"96"}
log-appender = {"appender":"rpc",   "stream":"logs/rpc.log",   "rotation_interval_minutes":"60", "rotation_limit_hours":"96"}
log-logger = {"name":"default","level":"info","appender":"stderr, node, remote"}
log-logger = {"name":"p2p","level":"info","appender":"node, remote"}
log-logger = {"name":"rpc","level":"info","appender":"rpc, remote"}                                                                  
```

### 8. Other parameters

* `genesis-json` - Base genesis file. If you want to start your own network you could specify here file with genesis accounts and chain state.
* `enable-stale-production` - *WARNING!* Your node will start producing blocks regardless of current time and schedule. Set `true` only if you want to test/start separated network. Default is `false`.
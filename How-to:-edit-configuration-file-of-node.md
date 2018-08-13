### 0. Basics
By default config file is located in
* `witness_node_data_dir` folder if you are running node from `scorumd` binary
* in mounted directory you have specified executing `docker run` command

After clear start of node there is generated [default config](https://github.com/scorum/scorum/wiki/config.ini.example/).
Some parameters in config file could be specified multiple times. In such cases there are comments

### 1. Network parameters
* `p2p-endpoint` - peer port. Required in most cases: if you want to syncronize your node with network or run witness node
* `seed-node` - address of seed nodes to synchronize with. [List of seed nodes](https://github.com/scorum/scorum/wiki/Seeds)
* `rpc-endpoint` - client port. Could be not specified if you are planning to use your node only as seed node. Should be oppened to connect with [cli_wallet](https://github.com/scorum/scorum/wiki/How-to-run-cli_wallet)

### 2. Files parameters
* `data-dir` - Root directory containing by default database (_blockhain_ dir), log files (_logs_ dir), p2p configuration (_p2p_ dir), config.ini file. Default value is `witness_node_data_dir`
* `shared-file-dir` - Directory where database (shared memory file) is located. Relative values depends on `data-dir` value. Default value is `blockhain`, default path is `witness_node_data_dir/blockchain`
* `shared-file-size` - Maximum size of database file. *WARNING* if specified value is lesser than expected amount then node will crash after reaching limit. Parameter could be updated with bigger value without node resync. Default value is `20G`. Value to run FULL node `130G`.

### 3. Plugins & APIs
* `public-api` - list of public APIs to request using `curl` or `cli_wallet`.
```
database_api login_api account_by_key_api blockchain_history_api account_history_api account_statistic_api blockchain_statistics_api tags_api
```
* `enable-plugin` - list of plugins to enable.
```
blockchain_history account_by_key account_statistics blockchain_monitoring witness tags
```

### 4. Witness parameters
To enable witness should be specified **witness** plugin in `enable-plugin` parameter.
* `witness` - name of account to be witness.
* `private-key` - WIF PRIVATE KEY to be used by one or more witnesses or miners.

### 5. Replay and resync modes
* `replay-blockchain` - Delete shared memory files and restore database from saved index file (e.g. locally, without connection to network). Defailt is `false`
* `resync-blockchain`- Delete shared memoty files and sync nodes with network.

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
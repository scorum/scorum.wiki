### 0. Basics
By default config file is located in
* `witness_node_data_dir` folder if you are running node from `scorumd` binary
* in mounted directory you have specified executing `docker run` command

After clear start of node there is generated [default config](https://github.com/scorum/scorum/wiki/config.ini.example/).
Some parameters in config file could be specified multiple times. In such cases there are comments

### 1. Network parameters
* `p2p-endpoint` - peer port. Required in most cases: if you want to syncronize your node with node or run witness node
* `seed-node` - address of seed nodes to synchronize with. [List of seed nodes](https://github.com/scorum/scorum/wiki/Seeds)
* `rpc-endpoint` - client port. Could be not specified if you are planning to use your node only as seed node. Should be oppened to connect with [cli_wallet](https://github.com/scorum/scorum/wiki/How-to-run-cli_wallet)

### 2. Files parameters
* `data-dir` - Root directory containing by default database (_blockhain_ dir), log files (_logs_ dir), p2p configuration (_p2p_ dir), config.ini file. Default value is `witness_node_data_dir`
* `shared-file-dir` - Directory where database (shared memory file) is located. Relative values depends on `data-dir` value. Default value is `blockhain`, default path is `witness_node_data_dir/blockchain`
* `shared-file-size` - Maximum size of database file. *WARNING* if specified value is lesser than expected amount then node will crash after reaching limit. Parameter could be updated with bigger value without node resync. Default value is `20G`. Value to run FULL node `130G`.

### 3. Plugins & APIs
* `public-api` - list of public APIs to request using `curl` or `cli_wallet`.
* `enable-plugin` - list of plugins to enable.

### 4. Witness parameters
* `witness` - name of account to be witness.
* `private-key` - WIF PRIVATE KEY to be used by one or more witnesses or miners.

### 5. Statistics parameters

### 6. Logging parameters
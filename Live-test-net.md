## How to run your node and connect to the Scorum live test net ?

### With docker container
1. create `data_dir` for scorumd
```bash
mkdir ~/scorumd
```
2. Create config.ini [example](config.ini.example)
```bash
touch ~/scorumd/config.ini
# edit config.ini with your favorite editor
```
3. Set your witness information
```ini
witness-name = "your_user_name"
private-key = YOURPRIVATEKEY
```
4. Run docker container
```bash
docker run -d -t -i -v /path/to/data_dir/:/var/lib/scorumd scorum/testnet:0.0.9.1685c6e
```
5. Check log files
```bash
tail -f ~/scorumd/logs/current
```

### With precompiled binaries (Ubuntu 16.04)
1. Download
[scorumd_0.0.9_1685c6e.tar.gz](https://scblockchain.blob.core.windows.net/testnet/scorumd_0.0.9_1685c6e.tar.gz)
2. Extract
```bash
tar -xf scorumd_0.0.9_1685c6e.tar.gz
```
3. Run
```bash
./scorumd
```
4. Setup your witness, stop `scorumd` process and edit `config.ini` file:
```ini
# setup witness
witness-name = "your_user_name"
private-key = YOURPRIVATEKEY

# setup seed-nodes
seed-node = seed1-testnet.scorum.com:2001
seed-node = seed1-testnet.scorum.com:2002
seed-node = seed1-testnet.scorum.com:2003
seed-node = seed1-testnet.scorum.com:2004

# setup rpc endpoint
rpc-endpoint = 0.0.0.0:8090

# enable stale production
enable-stale-production = true
```
### Compiling binaries
1. Checkout and build scorumd
```bash
git clone https://github.com/scorum/scorum.git
cd scorum
git submodule update --init --recursive
mkdir build && cd build

cmake \
-DCMAKE_INSTALL_PREFIX=/usr/local/scorumd-full \
-DCMAKE_BUILD_TYPE=Release \
-DLOW_MEMORY_NODE=OFF \
-DCLEAR_VOTES=OFF \
-DSKIP_BY_TX_ID=ON \
-DBUILD_SCORUM_TESTNET=OFF \
..

make -j$(nproc)
```
2. Run scorumd it will generate witness_node_data_dir/config.ini
```bash
cd programs/scorumd
./scorumd
```
3. Stop `scorumd` and edit `config.ini` step 4 above
4. Rerun `scorumd`


* If you compiled binaries yourself with different genesis, you need use this [genesis.json](https://raw.githubusercontent.com/scorum/scorum/develop/genesis.json)
```
./scorumd --genesis-json genesis.json
```

## Chain info

### Chain id
```
2bb5598581b66ce483886e3fbe8baeeac8d94e9f8b84ac678310174d766ba9a0
```

### You could connect to your node with `cli_wallet`
```
cli_wallet --server-rpc-endpoint ws://{your_doker_container_ip_address}:{rpc_port}
```

### Seeds
```
seed1-testnet.scorum.com:2001
seed1-testnet.scorum.com:2002
seed1-testnet.scorum.com:2003
seed1-testnet.scorum.com:2004
```

### Open rpc
```
blockchain.scorum.com:8001
blockchain.scorum.com:8002
blockchain.scorum.com:8003
blockchain.scorum.com:8004
```

### 
[Grab one of existent accounts](Testnet+existent+accounts)

### Checksum
2370f33bbd03a5f5c6eae2c5226295b235afc7ed348d2284d3f3a1f0d8866db7  scorumd_0.0.9_1685c6e.tar.gz
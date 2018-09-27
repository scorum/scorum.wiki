## How to run your node and connect to the Scorum live test net ?

### With docker container
1. create `data_dir` for scorumd
```bash
mkdir ~/scorumd
```
2. Create config.ini [example](https://github.com/scorum/scorum/wiki/config.ini.witness.example)
```bash
# edit ~/scorumd/config.ini with your favorite editor
```
3. Set your witness information
```ini
witness-name = "witness_name"
private-key = BLOCKSIGNINGKEY
```
4. Run docker container
```bash
docker run -d -t -i -v ~/my_folder/:/var/lib/scorumd scorum/testnet:0.2.2.58c8a5b
```
5. Check log files
```bash
tail -f ~/my_folder/logs/node.log
```

### With precompiled binaries (Ubuntu 16.04)
1. Download
[scorumd_0.2.2_58c8a5b.tar.gz](https://scblockchain.blob.core.windows.net/testnet/scorumd_0.2.2_58c8a5b.tar.gz)
2. Extract
```bash
tar -xf scorumd_0.2.2_58c8a5b.tar.gz
```
3. Run
```bash
./scorumd
```
4. Setup your witness - stop `scorumd` process and edit `config.ini` file:
```ini
# setup witness
witness-name = "witness_name"
private-key = BLOCKSIGNINGKEY

# setup seed-nodes
seed-node = seed1-test.scorum.com:2001
seed-node = seed2-test.scorum.com:2001


# setup rpc endpoint
rpc-endpoint = 0.0.0.0:8001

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
-DSCORUM_LOW_MEMORY_NODE=OFF \
-DSCORUM_CLEAR_VOTES=OFF \
-DSCORUM_SKIP_BY_TX_ID=OFF \
-DSCORUM_LIVE_TESTNET=ON \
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
d3c1f19a4947c296446583f988c43fd1a83818fabaf3454a0020198cb361ebd2
```

### You could connect to your node with `cli_wallet`
```
cli_wallet --server-rpc-endpoint ws://{your_doker_container_ip_address}:{rpc_port}
```

### Seeds
```
seed1-test.scorum.com:2001
seed2-test.scorum.com:2001
```

### Open rpc
```
test.scorum.com:8001
```

### 
[Grab one of existent accounts](Testnet+existent+accounts)
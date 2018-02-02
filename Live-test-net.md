## How to run your node and connect to the Scorum live test net ?

### With docker container
```bash
docker run -d -t -i \
-e SCORUMD_WITNESS_NAME='{your_witness_name}' \
-e SCORUMD_PRIVATE_KEY='{your_witness_private_key}' \
-e SCORUMD_SEED_NODES='node1-testnet.scorum.com:2001 node2-testnet.scorum.com:2001' \
scorum/testnet:0.0.5
```

### With precompiled binaries (Ubuntu 16.04)
1. Download
[scorum-test-net-0.0.5.tar.bzip2](https://scorumcoins.blob.core.windows.net/testnet/0.0.4/scorum-test-net-0.0.5.tar.bzip2)
2. Extract
```bash
tar -xf scorum-test-net-0.0.5.tar.bzip2
```
3. Run
```bash
./scorumd
```
4. Setup your witness, stop `scorumd` process and edit `config.ini` file:
```ini
witness-name = "your_user_name"
private-key = YOURPRIVATEKEY
seed-node = node1-testnet.scorum.com:2001
seed-node = node2-testnet.scorum.com:2001
```
### Compiling binaries
1. Checkout and build scorumd
```bash
git clone https://github.com/scorum/scorum.git
cd scorum
git checkout live-testnet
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


* If you compiled binaries yourself with different genesis, you need use this [genesis.json](https://scorumcoins.blob.core.windows.net/testnet/0.0.4/genesis.json)
```
./scorumd --genesis-json genesis.json
```

## Chain info

### Chain id
```
c035009cd79ca5f655d6286b3b2e50cce46aa69bb68af18dd5edee583487833d
```

### You could connect to your node with `cli_wallet`
```
cli_wallet --server-rpc-endpoint ws://{your_doker_container_ip_address}:8090
```

### Seeds
```
node1-testnet.scorum.com:2001 
node2-testnet.scorum.com:2001
```

### Open rpc
```
node1-testnet.scorum.com:8090
node2-testnet.scorum.com:8090
node3-testnet.scorum.com:8090
node4-testnet.scorum.com:8090
node5-testnet.scorum.com:8090
```

### 
[Grab one of existent accounts](Testnet+existent+accounts)

### Checksum
* [scorum-test-net-0.0.5.tar.bzip2.md5](https://scorumcoins.blob.core.windows.net/testnet/0.0.4/scorum-test-net-0.0.5.tar.bzip2.md5)
* [scorumd.md5](https://scorumcoins.blob.core.windows.net/testnet/0.0.4/scorumd.md5)
* [cli_wallet.md5](https://scorumcoins.blob.core.windows.net/testnet/0.0.4/cli_wallet.md5)
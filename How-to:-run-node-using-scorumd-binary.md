### 0. [System requirements](https://github.com/scorum/scorum#system-requirements)
### 1. Get binaries
* Download binaries from [azure blob](https://scblockchain.blob.core.windows.net/release/scorumd_0.1.1_d671c68.tar.gz)
* Or clone & build project
```bash
~$ git clone https://github.com/scorum/scorum.git
~$ cd scorum; mkdir build; cd build; cmake ..; cd ..
```
Additional information for building see [here](https://github.com/scorum/scorum/blob/develop/doc/building.md)

### 2. Prepare configuration file
You could copy [this config example](https://github.com/scorum/scorum/wiki/config.ini.example)

Also you could generate template by 
```bash
cd programs/scorumd
./scorumd
Ctrl^C
```
It will create *witness_node_data_dir* and generate *config.ini* inside.

### 3. Run binary
Run:
```bash
./scorumd --config-file {path_to_config_ini}
```

### 4. Check running node
Check logs in *witness_node_data_dir/logs/node.log*

Or check node using *cli_wallet*:
```
# Open new terminal
cd build/programs/cli_wallet
./cli_wallet
> info
```
Inside wallet run *info* it will show blockchain information and how many blocks were generated.

### 5. Next steps
* Edit *config.ini* [according to your needs](https://github.com/scorum/scorum/wiki/How-to:-edit-configuration-file-of-node)
* Synchronize your node with network
* [Update node to witness node](https://github.com/scorum/scorum/wiki/How-to-run-your-own-witness-node)

# How to run node (in testing purpose)
Do build with cmake in *build* folder. Than do:
```bash
cd programs/scorumd
./scorumd
Ctrl^C
```
It will create *witness_node_data_dir* and generate *config.ini* inside. Edit *config.ini*
```ini
rpc-endpoint = 127.0.0.1:8090
```

If you run node in OWNNET (with your genesis) use at least one witness with 'enable-stale-production' option.
For example:

```ini
witness = "initdelegate"
private-key = 5K8WVuHhpPSdSVtPEWbK9KTLEYLiRBVdrDt8nv3RBGL1ztCiWmD
enable-stale-production = true
```
Ensure there is 'witness' plugin in enable-plugin option

Run:
```bash
./scorumd
```
Open new terminal
```
cd build/programs/cli_wallet
./cli_wallet
> info
```
Inside wallet run *info* it will show block chain information and how many blocks generated.
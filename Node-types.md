# Node types

### Get current scorumd
Use docker to build from Dockerfile or download from scorum dockerhub (for instance scorum/release).
Default docker image has `scorumd-default` and `scorumd-full` executables for low memory and full memory
nodes respectively.

#### Low memory node?
Above runs low memory node, which is suitable for:
- seed nodes
- witness nodes

### Configure for your use case
#### Full API node
You can use `contrib/config.ini.rpc` as a base for your `config.ini` file.
Do not forget to set seed-node options. For instance:
`contrib/seeds.ini.mainnet` or `contrib/seeds.ini.testnet`

### Resources usage

Please make sure that you have enough resources available.
Check `shared-file-size =` in your `config.ini` to reflect your needs.
Set it to at least 25% more than current size.

Provided values are expected to grow significantly over time.

#### Full node
Shared memory file for full node uses over **4GB**
with:
```
history-blacklist-ops = active_sp_holders_reward_operation, active_sp_holders_reward_legacy_operation
```

#### Seed/Witness node
Shared memory file for seed node uses over **300MB**

#### Other use cases
Shared memory file size varies, depends on your specific configuration but it is expected to be somewhere between "seed node" and "full node" usage.

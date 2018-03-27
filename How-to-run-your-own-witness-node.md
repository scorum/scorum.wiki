## From docker image:
1. docker pull scorum/release
2. mkdir /home/user/nodes/mynode
3. create /home/user/nodes/mynode/config.ini
4. run container with cli command:
_docker run -d -t -i -v {absolute path to config.ini parent directory}:/var/lib/scorumd -p {p2p port on host machine}:{p2p-edpoint port from config.ini} -p {rpc port on host machine}:{rpc-endpoint from config.ini} scorum/release:latest_
### run container command example:
```
docker run -d -t -i -v /home/user/nodes/mynode/:/var/lib/scorumd -p 10021:2001 -p 10081:8090 scorum/release:latest 
```
5. [update your account to witness](https://github.com/scorum/scorum/wiki/How-to-update-your-account-to-witness), you should use public key for private key from config.ini. You can use cli_wallet command: "update_witness"
6. vote for your witness. You can use cli_wallet command: "vote_for_witness"


### [example config.ini:](https://github.com/scorum/scorum/wiki/config.ini.example/_edit) 

**important parts in config.ini:**
* at least one correct seed-node address (need to sync your node with existing blockchain)
* **witness** in **enable-plugin** field (need to produce blocks by your node)
* correct signing private key in **private-key** field (need to produce blocks by your node)
* correct witness account name in **witness** field (need to produce blocks by your node)


## From pre-compiled binaries:
1. mkdir /home/user/nodes/mynode
2. create /home/user/nodes/mynode/config.ini same as in example, but with your account name in **witness** and your private signing key in **private-key**
3. ./scorumd --config-file /home/user/nodes/mynode/config.ini
4. [update your account to witness](https://github.com/scorum/scorum/wiki/How-to-update-your-account-to-witness), you should use public key for private key from config.ini. You can use cli_wallet command: "update_witness"
5. vote for your witness. You can use cli_wallet command: "vote_for_witness"
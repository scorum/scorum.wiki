### 1. Install docker
```bash
~$ sudo apt-get update; sudo apt-get install -y docker-engine
```
If you will have some troubles with installing `docker` see [this guide](https://askubuntu.com/questions/938700/how-do-i-install-docker-on-ubuntu-16-04-lts)

### 2. Download docker image
```bash
~$ docker pull scorum/release:latest
```
There is possibility that there could be problems using `latest` tag version. Then use the newest record from scorum [image versions](https://hub.docker.com/r/scorum/release/tags/). E.g. command will look like
```bash
~$ docker pull scorum/release:0.1.1.d671c68
```

### 3. Run docker image
```bash
~$ docker run -d -t -i --name {local_image_name} -v {path_to_mount_dir}:/var/lib/scorumd -p {peer_port}:{image_peer_port} -p {rpc_port}:{image_peer_port} {docker_hub_image}
```
where:
* `local_image_name` is name of docker image to use on your machine. For example `test_node`. Parameter could be skipped.
* `path_to_mount_dir` - any directory you will prefer. You should have read+write access to it. In that folder by default will be placed database (_blockchain_ dir), log files (_logs_ dir), p2p config files (_p2p_ dir) and default config file ([config.ini](https://github.com/scorum/scorum/wiki/config.ini.example/_edit)).
* `peer_port` is port number opened on your machine for peers from the network.
* `image_peer_port` is `p2p-endpoint` port specified in _config.ini_. This port is used inside docker image. Default is `2001`.
* `rpc_port` is port number opened on your machine for [clients|(https://github.com/scorum/scorum/wiki/How-to-run-cli_wallet)] from the network.
* `image_peer_port` is `rpc-endpoint` port specified in _config.ini_. This port is used inside docker image. Default is `8090`.
* `docker_hub_image` is name of docker image on [docker hub](https://hub.docker.com): `scorum/release:latest`, `scorum/release:0.1.1.d671c68` or other.

Example of docker run command:
```bash
~$ docker run -d -t -i --name test_node -v /home/user/nodes/mynode:/var/lib/scorumd -p 2001:2001 -p 8001:8090 scorum/release:0.1.1.d671c68
```

### 4. Run FULL node using docker image
Example of docker run command:
```bash
~$ docker run -d -t -i --name test_node -e node="FULL" -v /home/user/nodes/mynode:/var/lib/scorumd -p 2001:2001 -p 8001:8090 scorum/release:0.1.1.d671c68
```

### 5. Check running node
Execute `docker ps` command. You should see something like:
```
CONTAINER ID        IMAGE                          COMMAND                  CREATED             STATUS           PORTS                                           NAMES
887c4e22bc75        scorum/release:0.1.1.d671c68   "/bin/bash /usr/lo..."   6 days ago          Up 6 days        0.0.0.0:2001:2001/tcp, 0.0.0.0:8001->8090/tcp   test_node

```

Check node logs. You could use:
```bash
~$ less /home/user/nodes/mynode/loga/node.log
# or 
~$ docker logs -f test_node
```

You should see similar log:
```
2018-08-13T09:30:00.045704 th_a   application.cpp:164           reset_p2p_node       ] Configured p2p node to listen on 0.0.0.0:2001
2018-08-13T09:30:00.045748 th_a   application.cpp:169           reset_p2p_node       ] head_block_id: 0000000000000000000000000000000000000000 
2018-08-13T09:30:00.046840 th_a   application.cpp:218           reset_websocket_serv ] Configured websocket rpc to listen on 0.0.0.0:8090
2018-08-13T09:30:00.047617 th_a   main.cpp:168                  main                 ] starting plugins
2018-08-13T09:30:00.053486 th_a   main.cpp:172                  operator()           ] Started node on a chain with 0 blocks.
```

### 6. Next steps
* [custom configuration of node](https://github.com/scorum/scorum/wiki/How-to:-edit-configuration-file-of-node)
* synchronize your node with other nodes in network
* [update your node to witness node](https://github.com/scorum/scorum/wiki/How-to-run-your-own-witness-node)

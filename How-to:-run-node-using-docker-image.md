### 1. Install docker
```
~$ sudo apt-get update; sudo apt-get install -y docker-engine
```
If you will have some troubles with installing `docker` see [this guide](https://askubuntu.com/questions/938700/how-do-i-install-docker-on-ubuntu-16-04-lts)

### 2. Dodwnload docker image
```
~$ docker pull scorum/release:lastest
```
There is possibility that there could be problems using `latest` tag version. Then use the newest record from scorum [image versions](https://hub.docker.com/r/scorum/release/tags/). E.g. command will look like
```
~$ docker pull scorum/release:0.1.1.d671c68
```

### 3. Run docker image
```
~$ docker run -d -t -i -v {path_to_mount_dir}:/var/lib/scorumd -p {peer_port}:{image_peer_port} -p {rpc_port}:{image_peer_port} {docker_image}
```
where:
* `path_to_mount_dir` - any directory you will prefer. You should have read+write access to it. In that folder by default will be placed database (_blockchain_ dir), log files (_logs_ dir), p2p config files (_p2p_ dir) and default config file ([config.ini](https://github.com/scorum/scorum/wiki/config.ini.example/_edit)).
* `peer_port` is port number opened on your machine for peers from the network.
* `image_peer_port` is `p2p-endpoint` port specified in _config.ini_. This port is used inside docker image. Default is `2001`.
* `rpc_port` is port number opened on your machine for [clients|(https://github.com/scorum/scorum/wiki/How-to-run-cli_wallet)] from the network.
* `image_peer_port` is `rpc-endpoint` port specified in _config.ini_. This port is used inside docker image. Default is `8090`.
* `docker_image` is name of docker image: `scorum/release:latest`, `scorum/release:0.1.1.d671c68` or other.

Example of docker run command:
```
~$ docker run -d -t -i -v /home/user/nodes/mynode:/var/lib/scorumd -p 2001:2001 -p 8001:8090 scorum/release:0.1.1.d671c68
```

### 4. Check running node
Execute `docker ps`, you should see smth like:
```
CONTAINER ID        IMAGE                          COMMAND                  CREATED             STATUS           PORTS                                           NAMES
887c4e22bc75        scorum/release:0.1.1.d671c68   "/bin/bash /usr/lo..."   6 days ago          Up 6 days        0.0.0.0:2001:2001/tcp, 0.0.0.0:8001->8090/tcp   test_node

```
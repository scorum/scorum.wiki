## How to run your node and connect to the Scorum live test net
```
docker run -d -t -i \
-e SCORUMD_WITNESS_NAME='{your_witness_name}' \
-e SCORUMD_PRIVATE_KEY='{your_witness_private_key}' \
scorum/testnet:0.0.4
```

### You could connect to your node with cli_wallet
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


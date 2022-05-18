# Using binary
cli_wallet -s wss://testnet.scorum.work

# With docker image
docker run --rm -it -w /var/lib/scorumd -v `pwd`:/var/lib/scorumd --entrypoint cli_wallet scorum/testnet:0.5.0.2a920e07 -s wss://testnet.scorum.work
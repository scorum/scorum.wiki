## Using binary
    cli_wallet -s wss://testnet.scorum.work

## With docker image
    docker run --rm -it \
        --workdir /var/lib/scorumd \
        --volume `pwd`:/var/lib/scorumd \
        --entrypoint cli_wallet \
        scorum/testnet:0.7.0.09b854e \
        -s wss://testnet.scorum.work

For mainnet use `scorum/release:0.7.0.09b854e` docker image. And `wss://prodnet.scorum.com` url.

## Initialization
1. Use the following command to set your password. 
```
new>> set_password 123456
# where 123456 - any password you want
```
2. Unlock the wallet with your password 
```
locked>> unlock 123456
# where 123456 - password you have set in previous step
```
3. Link the wallet to your [account](https://wallet.scorum.com/en-us/sign-in) with 
```
unlocked>> import_key PRIVATE_KEY
# where PRIVATE_KEY is private key which you received during creation of your account.
```
4. Check that your account is linked. 
```
unlocked>> list_my_accounts
# With this command you will get a list of all accounts linked with the wallet. Looks like:
list_my_accounts 
test_account    0.000000000 SCR          5.000000000 SP
----------------------------------------------------------------------------------------------------
TOTAL           0.000000000 SCR          5.000000000 SP
```
5. Get `help`
```
unlocked>> help
```
6. Get help for certain method
```
unlocked>> gethelp method
```
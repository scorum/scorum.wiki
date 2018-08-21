0. Locate `cli_wallet`
* Download it together with `scorumd` binary [azure blob link](https://scblockchain.blob.core.windows.net/release/scorumd_0.1.1_d671c68.tar.gz)
* If you are [using docker image](https://github.com/scorum/scorum/wiki/How-to:-run-node-using-docker-image) then execute in terminal next command (when your node is running):
```bash
docker cp {local_image_name}:/usr/local/scorumd-default/bin/cli_wallet .
```
* If you are [using source code of scorum project](https://github.com/scorum/scorum/wiki/How-to:-run-node-using-scorumd-binary) then you could find `cli_wallet` in build folder:
```bash
cp build/programs/cli_wallet .
```
1. Start `cli_wallet`.
```
./cli_wallet -s ws://localhost:8090
# where localhost:8090 is rpc-endpoint specified in config.ini of your node
```
2. Use the following command to set your password. 
```
new>> set_password 123456
# where 123456 - any password you want
```
3. Unlock the wallet with your password 
```
locked>> unlock 123456
# where 123456 - password you have set in previous step
```
4. Link the wallet to your [account](https://wallet.scorum.com/en-us/sign-in) with 
```
unlocked>> import_key PRIVATE_KEY
# where PRIVATE_KEY is private key which you received during creation of your account.
```
5. Check that your account is linked. 
```
unlocked>> list_my_accounts
# With this command you will get a list of all accounts linked with the wallet. Looks like:
list_my_accounts 
test_account    0.000000000 SCR          5.000000000 SP
----------------------------------------------------------------------------------------------------
TOTAL           0.000000000 SCR          5.000000000 SP
```
6. Get `help`
```
unlocked>> help
```
7. Get help for certain method
```
unlocked>> gethelp method
```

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
./cli_wallet
```
2. Use the following command to set your password. 
```
>> set_password yourpassword
```
3. Unlock the wallet with your password 
```
>> unlock yourpassword
```
4. Link the wallet to your account with 
```
>> import_key PRIVATE_KEY
```
5. Check that your account is linked. 
```
>> list_my_accounts
``` 
With this command you will get a list of all accounts linked with the wallet.

6. Get `help`
```
>> help
```
6. Get help for certain method
```
>> gethelp method
```

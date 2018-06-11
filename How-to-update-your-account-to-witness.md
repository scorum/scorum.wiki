## Create/update witness

1. Start `cli_wallet`.
```
./cli_wallet
```
2. Unlock the wallet with your password.
```
locked >>> unlock yourpassword
```
3. Generate block signing key
```
unlocked >>> suggest_brain_key 
```
output example:
```
{
  "brain_priv_key": "STYLING JUICILY PARMAK CLIMA MOAN JASMONE ACTIN PENTIT BLACKIT CULTURE FEER BOHEA PERACID TURDINE LORDLY ULE",
  "wif_priv_key": "5KDpEALUMGCcbX68u8VubX7kssKr1V9VFDtUgeWVqdJx26ddAAx",
  "pub_key": "SCR5Y7q28pQfTKEYKGub2uGFw33wCo3aSK67Y2cSpvYeB9otcH714"
}
```
4. Update your account to make it witness with update_witness call
```cpp
update_witness (string &witness_name, string url, public_key_type block_signing_key, chain_properties props, bool broadcast=false)
```
Update a witness object owned by the given account.
Parameters:
* `witness_name` name of the witness account.
* `url` URL containing some information about the witness. The empty string makes it remain the same.
* `block_signing_key` new block signing public key
* `props` The chain properties the witness is voting on.
* `broadcast` true if you wish to broadcast the transaction. 
```
unlocked >>> update_witness accountname "https://url-with-witness-info.com" "PUB_KEY_FROM_STEP_3" {"account_creation_fee": "0.100000000 SCR", "maximum_block_size": 131072} true
```

## Remove witness from mining schedule

If you want to update/resynch node it can take valuable time of mining schedule. To avoid mising block witness must reset own mining key.
Login wallet (see instruction above) and set empty key `SCR1111111111111111111111111111111114T1Anm`:

```
unlocked >>> update_witness accountname "https://url-with-witness-info.com" "SCR1111111111111111111111111111111114T1Anm" {"account_creation_fee": "0.100000000 SCR", "maximum_block_size": 131072} true
```
It repeats all data from previous steps exclude public key. When witness will be ready to sign blocks again he(she) should restore valid key the same manner (replace empty key)



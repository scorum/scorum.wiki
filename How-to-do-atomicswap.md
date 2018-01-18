## Overview

'Atomic Swap' (AT) is a protocol for performing secure cryptocurrency transfers between different blockchains.
Actors for AT are: **initiator** (**I**) and **participant** (**P**)
Environment are: **blockchain #1** (**B1**) and **blockchain #2** (**B2**)

**I** requires two address, one in **B1** (**I_b1**) and one in **B2** (**I_b2**).
**P** requires two address to. There are **P_b1**, **P_b2**.

To start AT, **I** create contract (**C_I**) in **B1** that obligates **I** to transfer tokens from address
 **I_b1** to address **P_b1**. In turn, to start AT in **B2**, **P** create contract (**C_P**) in **B2** that obligates **P** to transfer tokens from address **P_b2** to address **I_b2**.
Contacts **C_I**, **C_P** contain info about deal details. In AT both participants **I** and **P** have abilities 
to see contract of each other (audit operation).

The contracts may be redeemed due to the secret and its hash. At the beginning, **I** redeems **C_P** with his private secret (**P** knows only hash of the secret before this moment). After that, **P** knows the secret and can redeem **C_I** and finish AT.

As a result, **P** gets tokens from **I** in **B1**. But for that **I** gets tokens from **P** in **B2**.

## More about secret and its hash

Initially only **I** knows secret string. **I** uses this string to create (**C_I**).
After that, **I** must give hash of the secret (not secret!) **P**. And **P** uses hash of the secret to 
create **C_P**. AT implementations in **B1** and **B2** must use same hash algorithm.

To declassify secret for **P**, **I** redeem contract (**C_P**), in fact, transfer tokens from  **P_b2** to **I_b2**. To get the tokens, **I** have to unveil secret for **P**.
With secret **P** has got ability to redeem contract (**C_I**), in fact, transfer tokens from  **I_b1** to **P_b1**.

## Scorum API

Scorum implementation provides following wallet API for AT:

- **C_I** creation
```cpp
    atomicswap_initiate_result_api_obj atomicswap_initiate(const std::string& initiator,
                                                           const std::string& participant,
                                                           const asset& amount,
                                                           const std::string& metadata,
                                                           const uint8_t secret_length,
                                                           const bool broadcast);
```
 _secret_length_ - Use 0 to produce random length secret. Use 32 for negotiation with Ethereum.
- **C_P** creation
```cpp
    annotated_signed_transaction atomicswap_participate(const std::string& secret_hash,
                                                        const std::string& participant,
                                                        const std::string& initiator,
                                                        const asset& amount,
                                                        const std::string& metadata,
                                                        const bool broadcast);
```
- To audit either **C_I** or **C_P** (to see contract of each other)
```cpp
    atomicswap_contract_info_api_obj
    atomicswap_auditcontract(const std::string& from, const std::string& to, const std::string& secret_hash);
```
- To redeem either **C_I** or **C_P**
```cpp
    annotated_signed_transaction
    atomicswap_redeem(const std::string& from, const std::string& to, const std::string& secret, const bool broadcast);
```
- To obtain the secret after **I** redeeming (**P** does that operation)
```cpp
    std::string
    atomicswap_extractsecret(const std::string& from, const std::string& to, const std::string& secret_hash);
```
- To abort AT via **C_P** rejection (**P** does that operation)
```cpp
    annotated_signed_transaction atomicswap_refund(const std::string& participant,
                                                   const std::string& initiator,
                                                   const std::string& secret_hash,
                                                   const bool broadcast);
```
- To see list of contracts
```cpp
    std::vector<atomicswap_contract_api_obj> get_atomicswap_contracts(const std::string& owner);
```

## How to test
### Scorum blockchains only

There are Scorum 1 (**B1**) and Scorum 2 (**B2**) blockchain in following test. 
**In this case blockchains have the same API for AT.**

Let Andrew want to exchange 0.015 SCR in **B1** to 0.010 SCR in **B2**. He asks Bob to help him, but Andrew does not trust him very much.
Andrew has two address: "andrew" (in **B1**), "andrew2" (in **B2**).
Bob has two address: "bob" (in **B1**), "bob2" (in **B2**).
Andrew wants to exchange and he became initiator (**I**).

At the beginning, Andrew (**I**) owns 0.020 SCR on "andrew" (**I_b1**) and 0.000 SCR on "andrew2" (**I_b2**). 
Bob (**P**) owns 0.010 SCR on "bob2" (**P_b2**) and 0.001 SCR on "bob" (**P_b1**).
Bob have to known Andrew addresses: **I_b1**, **I_b2**. As well as Andrew have to known Bob addresses: **P_b1**, **P_b2**.

AT consists of two transfers. There are 0.015 SCR in **B1** from **I_b1** to **P_b1** and
transfer 0.010 SCR in **B2** from **P_b2** to **I_b2**.

To start, Andrew enters to **B1** private wallet and calls _atomicswap_initiate_ with parameters: 
```
initiator = "andrew"
participant = "bob"
amount = "0.015 SCR"
metadata = "Some additional Andrew data..." 
```
This operation create hexadecimal secret string and RIPEMD160 hash of the secret. E.g.: 
```
"3e0b064c97247732a3b345ce7b2a835d928623cb2871c26db4c2539a38e61a16"
"29c36b8dd380e0426bdc1d834e74a630bfd5d111"
```
Andrew can pass the hash string (not the secret!) through any communication channel (email/messenger)
to Bob. At last, this operation create contract that lives in **B1** 48 hours (or shorter, until AT final) and Andrew can't refund it all this time.

Bob enters to **B1** private wallet and calls _atomicswap_auditcontract_ with parameters that he knows:
```
from = "andrew"
to = "bob"
secret_hash = "29c36b8dd380e0426bdc1d834e74a630bfd5d111" 
```
Bob must check contract information to prevent fraud on the part of Andrew.

After that, Bob enters to **B2** private wallet and calls _atomicswap_participate_ with parameters:
```
secret_hash = "29c36b8dd380e0426bdc1d834e74a630bfd5d111"
participant = "bob2"
initiator = "andrew2"
amount = "0.010 SCR"
metadata = "Some additional Bob data..." 
```
This operation create contract that lives in **B2** 24 hours. Bob can refund it ahead of time, 
but only before the contract will redeemed.

Andrew enters to **B2** private wallet and calls _atomicswap_auditcontract_ with parameters:
```
from = "bob2"
to = "andrew2"
secret_hash = "29c36b8dd380e0426bdc1d834e74a630bfd5d111" 
```
to prevent fraud on the part of Bob.
 
If everything fine, Andrew calls  _atomicswap_redeem_ with parameters:
```
from = "bob2"
to = "andrew2"
secret = "3e0b064c97247732a3b345ce7b2a835d928623cb2871c26db4c2539a38e61a16" 
```
This operation releaves secret and does first transfer 10 SCR in **B2** from **P_b2** to **I_b2**.

Bob enters to **B2** private wallet and calls _atomicswap_extractsecret_ with parameters:
```
from = "bob2"
to = "andrew2"
secret_hash = "29c36b8dd380e0426bdc1d834e74a630bfd5d111" 
```
to get releaved secret. Now Bob knows the secret to do second transfer.

Bob enters to **B1** private wallet and calls _atomicswap_redeem_ with parameters:
```
from = "andrew"
to = "bob"
secret = "3e0b064c97247732a3b345ce7b2a835d928623cb2871c26db4c2539a38e61a16" 
```
This operation transfer 15 SCR in **B1** from **I_b1** to **P_b1**.

Now Andrew (**I**) owns 0.005 SCR on "andrew" (**I_b1**) and 0.010 SCR on "andrew2" (**I_b2**). 
Bob (**P**) owns 0.000 SCR on "bob2" (**P_b2**) and 0.016 SCR on "bob" (**P_b1**).

### Single Scorum blockchain

Current Scorum implementation of AT allows to go in the same blockchains. In this case it is look like 
two transferring: from **I1_b1** to **P1_b1** and from **P2_b1** to **I2_b1** (in this case **I** and **P** must have two address (instead of one) in the same blockchain).

### Swap between Scorum and Litecoin

In this case **B1** is Litecoin, **B2** is Scorum blockchain.
For Litecoin let's use [decred](https://github.com/decred/atomicswap/) implementation of AT.
For Scorum let's use implementation mentioned earlier.

Andrew has two address: _irrelevant_ (not used in input) (in **B1**), "andrew2" (in **B2**).
Bob has two address: "n4BXzQdV3VpSM6bNhFc6vfS6PQuekU9is7" (in **B1**), "bob2" (in **B2**).
Andrew wants to exchange and he became initiator (**I**).

AT consists of two transfers. There are 0.2 LTC in **B1** from **I_b1** to **P_b1** and
transfer 0.005 SCR in **B2** from **P_b2** to **I_b2**.

Andrew enters to **B1** private wallet and calls _ltcatomicswap initiate_ with parameters: 
```
participant address = "n4BXzQdV3VpSM6bNhFc6vfS6PQuekU9is7"
amount = "0.2"
```
This operation create hexadecimal secret string and RIPEMD160 hash of the secret. E.g.: 
```
"3e0b064c97247732a3b345ce7b2a835d928623cb2871c26db4c2539a38e61a16"
"29c36b8dd380e0426bdc1d834e74a630bfd5d111"
```
Andrew can pass the hash string (not the secret!) through any communication channel (email/messenger)
to Bob. This operation also return contract and contract transaction hexadecimal string that are used for next AT operations. E.g.:
```
"63a61429c36b8dd380e0426bdc1d834e74a630bfd5d1118876a914ebcf822c4a2cdb5f6a6b9c4a59b74d66461da5816704d728bd59b17576a91406fb26221375b1cbe2c17c14f1bc2510b9f8f8ff6888ac"
"010000000267864c7145e43c84d13b514518cfdc7ca5cf2b04764ed2672caa9c8f6338a3e3010000006b483045022100901602e523f25e9659951d186eec7e8b9df9d194e8013fb6d7a05e4eafdbb61602207b66e0179a42c54d4fcfca2b1ccd89d56253cc83724593187713f6befb37866201210288ef714849ce7735b64ed886d056b80d0a384ca299090f684820d31e7682825afeffffff3ac58ce49bcef3d047ea80281659a78cd7ef8537ca2bfce336abdce41450d2d7000000006b483045022100bd1246fc18d26a9cc85c14fb60655da2f2e845af906504b8ba3acbb1b0ebf08202201ec2cd5a0c94e9e6b971ec3198be0ff57e91115342cd98ccece98d8b18294d86012103406e35c37b3b85481db7b7f7807315720dd6486c25e4f3af93d5d5f21e743881feffffff0248957e01000000001976a914c1925e7398d325820bba18726c387e9d80047ef588ac00e1f5050000000017a9142d913627b881255c417787cc255ccad9a33ce48d8700000000"
```
Andrew can pass these contract strings through any communication channel (email/messenger).

Bob enters to **B1** private wallet and calls _ltcatomicswap auditcontract_ with parameters that he knows:
```
contract= "63a61429c36b8dd380e0426bdc1d834e74a630bfd5d1118876a914ebcf822c4a2cdb5f6a6b9c4a59b74d66461da5816704d728bd59b17576a91406fb26221375b1cbe2c17c14f1bc2510b9f8f8ff6888ac"
contract transaction = "010000000267864c7145e43c84d13b514518cfdc7ca5cf2b04764ed2672caa9c8f6338a3e3010000006b483045022100901602e523f25e9659951d186eec7e8b9df9d194e8013fb6d7a05e4eafdbb61602207b66e0179a42c54d4fcfca2b1ccd89d56253cc83724593187713f6befb37866201210288ef714849ce7735b64ed886d056b80d0a384ca299090f684820d31e7682825afeffffff3ac58ce49bcef3d047ea80281659a78cd7ef8537ca2bfce336abdce41450d2d7000000006b483045022100bd1246fc18d26a9cc85c14fb60655da2f2e845af906504b8ba3acbb1b0ebf08202201ec2cd5a0c94e9e6b971ec3198be0ff57e91115342cd98ccece98d8b18294d86012103406e35c37b3b85481db7b7f7807315720dd6486c25e4f3af93d5d5f21e743881feffffff0248957e01000000001976a914c1925e7398d325820bba18726c387e9d80047ef588ac00e1f5050000000017a9142d913627b881255c417787cc255ccad9a33ce48d8700000000"
```

Bob enters to **B2** private wallet and calls _atomicswap_participate_ with parameters:
```
secret_hash = "29c36b8dd380e0426bdc1d834e74a630bfd5d111"
participant = "bob2"
initiator = "andrew2"
amount = "0.010 SCR"
metadata = "Some additional Bob data..." 
```

Andrew enters to **B2** private wallet and calls _atomicswap_auditcontract_ with parameters:
```
from = "bob2"
to = "andrew2"
secret_hash = "29c36b8dd380e0426bdc1d834e74a630bfd5d111" 
```

If everything fine, Andrew calls  _atomicswap_redeem_ with parameters:
```
from = "bob2"
to = "andrew2"
secret = "3e0b064c97247732a3b345ce7b2a835d928623cb2871c26db4c2539a38e61a16" 
```
to transfer 0.005 SCR in **B2** from **P_b2** to **I_b2**

Bob enters to **B2** private wallet and calls _atomicswap_extractsecret_ with parameters:
```
from = "bob2"
to = "andrew2"
secret_hash = "29c36b8dd380e0426bdc1d834e74a630bfd5d111" 
```

Bob enters to **B1** private wallet and calls _ltcatomicswap redeem_ with parameters that he knows:
```
contract = "63a61429c36b8dd380e0426bdc1d834e74a630bfd5d1118876a914ebcf822c4a2cdb5f6a6b9c4a59b74d66461da5816704d728bd59b17576a91406fb26221375b1cbe2c17c14f1bc2510b9f8f8ff6888ac"
contract transaction = "010000000267864c7145e43c84d13b514518cfdc7ca5cf2b04764ed2672caa9c8f6338a3e3010000006b483045022100901602e523f25e9659951d186eec7e8b9df9d194e8013fb6d7a05e4eafdbb61602207b66e0179a42c54d4fcfca2b1ccd89d56253cc83724593187713f6befb37866201210288ef714849ce7735b64ed886d056b80d0a384ca299090f684820d31e7682825afeffffff3ac58ce49bcef3d047ea80281659a78cd7ef8537ca2bfce336abdce41450d2d7000000006b483045022100bd1246fc18d26a9cc85c14fb60655da2f2e845af906504b8ba3acbb1b0ebf08202201ec2cd5a0c94e9e6b971ec3198be0ff57e91115342cd98ccece98d8b18294d86012103406e35c37b3b85481db7b7f7807315720dd6486c25e4f3af93d5d5f21e743881feffffff0248957e01000000001976a914c1925e7398d325820bba18726c387e9d80047ef588ac00e1f5050000000017a9142d913627b881255c417787cc255ccad9a33ce48d8700000000"
secret = "3e0b064c97247732a3b345ce7b2a835d928623cb2871c26db4c2539a38e61a16"
```
to transfer 0.2 LTC in **B1** from **I_b1** to **P_b1**

### Swap between Scorum and Ethereum

//on development...


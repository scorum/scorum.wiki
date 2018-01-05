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
                                                           const std::string& secret,
                                                           const std::string& metadata,
                                                           const bool broadcast);
```
- **C_P** creation
```cpp
    annotated_signed_transaction atomicswap_participate(const std::string& participant,
                                                        const std::string& initiator,
                                                        const asset& amount,
                                                        const std::string& secret_hash,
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

## How to test on Scorum blockchains only

There are Scorum 1 (**B1**) and Scorum 2 (**B2**) blockchain in following test. 
**In this case blockchains have the same API for AT.**

Let Andrew want to exchange 0.015 SCR in **B1** to 0.010 SCR in **B2**. He asks Bob to help him, but Andrew does not trust him very much.
Andrew has two address: "andrew" (in **B1**), "andrew2" (in **B2**).
Bob has two address: "bob" (in **B1**), "bob2" (in **B2**).
Andrew wants and became initiator (**I**).
Andrew (**I**) owns 0.020 SCR on "andrew" (**I_b1**) and 0.000 SCR on "andrew2" (**I_b2**). 
Bob (**P**) owns 0.010 SCR on "bob2" (**P_b2**) and 0.001 SCR on "bob" (**P_b1**).
Bob have to known Andrew addresses: **I_b1**, **I_b2**. As well as Andrew have to known Bob addresses: **P_b1**, **P_b2**.

AT consists of two transfers. There are 0.015 SCR in **B1** from **I_b1** to **P_b1** and
transfer 0.010 SCR in **B2** from **P_b2** to **I_b2**.

At the beginning, Andrew enters to **B1** private wallet and calls _atomicswap_initiate_ with parameters: 
```
initiator = "andrew",
participant = "bob"
amount = "0.015 SCR"
metadata = "Some additional Andrew data..." 
```
This call create hexadecimal secret string and RIPEMD160 hash of the secret (e.g. 
"3e0b064c97247732a3b345ce7b2a835d928623cb2871c26db4c2539a38e61a16", "29c36b8dd380e0426bdc1d834e74a630bfd5d111").
Andrew can pass the hash string (not the secret!) through any communication channel (email/messenger)
to Bob. At last, this operation create contract that lives in **B1** 48 hours and Andrew can't refund it
all this time.

Bob enters to **B1** private wallet and calls _atomicswap_auditcontract_ with parameters that he knows:
```
from = "andrew",
to = "bob"
secret_hash = "29c36b8dd380e0426bdc1d834e74a630bfd5d111" 
```
Bob must check contract information to prevent fraud on the part of Andrew.

After that, Bob enters to **B2** wallet and calls _atomicswap_participate_ with parameters:
```
secret_hash = "29c36b8dd380e0426bdc1d834e74a630bfd5d111"
participant = "bob2"
initiator = "andrew2",
amount = "0.010 SCR"
metadata = "Some additional Bob data..." 
```
This operation create contract that lives in **B2** 24 hours. Bob can refund it ahead of time, 
but only before the contract will redeemed.

Andrew enters to **B2** wallet and calls _atomicswap_auditcontract_ with parameters:
```
from = "bob2",
to = "andrew2"
secret_hash = "29c36b8dd380e0426bdc1d834e74a630bfd5d111" 
```
to prevent fraud on the part of Bob.
 
If everything fine, Andrew calls  _atomicswap_redeem_ with parameters:
```
from = "bob2",
to = "andrew2"
secret = "3e0b064c97247732a3b345ce7b2a835d928623cb2871c26db4c2539a38e61a16" 
```
This operation releaves secret and does first transfer 10 SCR in **B2** from **P_b2** to **I_b2**.

Bob enters to **B2** wallet and calls _atomicswap_extractsecret_ with parameters:
```
from = "bob2",
to = "andrew2"
secret_hash = "29c36b8dd380e0426bdc1d834e74a630bfd5d111" 
```
to get releaved secret. Now Bob knows the secret to do second transfer.

Bob enters to **B1** wallet and calls _atomicswap_redeem_ with parameters:
```
from = "andrew",
to = "bob"
secret = "3e0b064c97247732a3b345ce7b2a835d928623cb2871c26db4c2539a38e61a16" 
```
This operation transfer 15 SCR in **B1** from **I_b1** to **P_b1**.

Now Andrew (**I**) owns 0.005 SCR on "andrew" (**I_b1**) and 0.010 SCR on "andrew2" (**I_b2**). 
Bob (**P**) owns 0.000 SCR on "bob2" (**P_b2**) and 0.016 SCR on "bob" (**P_b1**).

## How to test on single Scorum blockchain

Current Scorum implementation of AT allows to go in the same blockchains. In this case it is look like 
two transferring: from **I1_b1** to **P1_b1** and from **P2_b1** to **I2_b1** (in this case **I** and **P** must have two address (instead of one) in the same blockchain).

### How to test Scorum <-> Litecoin swap

In this case **B1** is Litecoin, **B2** is Scorum.

//TODO

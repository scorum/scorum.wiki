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

## API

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
### Review AT case initiated in Litecoin and participated in Scorum

In this case **B1** is Litecoin, **B2** is Scorum.

//TODO

## How to test on Scorum blockchains only

There are Scorum 1 (**B1**) and Scorum 2 (**B2**) blockchain in following test. **Blockchains have the same API for AT.**

Let Andrew want to exchange 15 SCR in **B1** to 10 SCR in **B2**. He asks Bob to help him.
Andrew has two address: "andrew" (in **B1**), "andrew2" (in **B2**).
Bob has two address: "bob" (in **B1**), "bob2" (in **B2**).
Andrew wants and became initiator.
Andrew (is **I**) owns 15 SCR on "andrew" (**I_b1**)
and 0 SCR on "andrew2" (**I_b2**). There is Bob (is **P**) owns 10 SCR on "bob2" (**P_b2**) and 1 LTC on "bob" (**P_b1**).

At the beginning, Alice enters to Litecoin wallet and calls _atomicswap_initiate_ with parameters: 
```
initiator = "1Cdid9KFAaatwczBwBttQcwXYCpvK8h7FK",
participant = "1GdK9UzpHBzqzX2A9JFP3Di4weBwqgmoQA"
amount = "15.000 LTC"
secret = "the Alice secret"
metadata = 
```
```json
"{"owner": "Alice", "title": "Exchange operation", "from": "15 LTC", "to": "10 SCR"}"
```
She obtains RIPEMD160 hash of the secret "f8640b49daaca7d90f1ad1dfc37e3d75292eb4da" and share it for Bob.
Alice can pass the hash through any communication channel (email/messenger).

API allows to obtain the hash without any external actions from Alice. Look at the view
after _atomicswap_initiate_ evoking, if Alice left 'secret' parameter empty (API has generated the secret string):
```
------------------------------------------------------------------------------------------
From:                                                   1Cdid9KFAaatwczBwBttQcwXYCpvK8h7FK
To:                                                     1GdK9UzpHBzqzX2A9JFP3Di4weBwqgmoQA
Amount:                                                                         15.000 LTC
------------------------------------------------------------------------------------------
SECRET:                                      oczdiv8giQy3bPYQiSBzFtrefMuByw2D4neCK5UtLTNKe
Secret Hash:                                      63cd4c0447ff8055e5092f19bcb4d51e3326c623
```
* the hash has calculated here ('Secret Hash' field)

Bob enters to Scorum wallet and calls _atomicswap_participate_ with parameters:
```
participant = "bobMy"
initiator = "alice22",
amount = "10.000 SCR"
secret_hash = "f8640b49daaca7d90f1ad1dfc37e3d75292eb4da"
metadata = 
```
```json
"{"owner": "Bob", "title": "Exchange operation", "from": "10 SCR", "to": "15 LTC"}"
```
Bob has known Alice address and the hash already.
 
Alice enters to Scorum wallet to audit Bob contract. She calls _atomicswap_auditcontract_ with parameters:
```
from = "bobMy"
to = "alice22",
secret_hash = "f8640b49daaca7d90f1ad1dfc37e3d75292eb4da"
```
to see (use GUI to view more friendly output):
```
------------------------------------------------------------------------------------------
From:                                                                                bobMy
To:                                                                                alice22
Amount:                                                                         10.000 SCR
Created:                                                               2018-01-03T09:17:39
Deadline:                                                              2018-01-04T09:17:39
------------------------------------------------------------------------------------------
Secret Hash:                                      f8640b49daaca7d90f1ad1dfc37e3d75292eb4da
------------------------------------------------------------------------------------------
Metadata: {"owner": "Bob", "title": "Exchange operation", "from": "10 SCR", "to": "15 LTC"}
```
* note that contract has 24 hour lifetime 

Bob enters to Litecoin to audit Alice contract. He calls _atomicswap_auditcontract_ with parameters:
```
from = "1Cdid9KFAaatwczBwBttQcwXYCpvK8h7FK"
to = "1GdK9UzpHBzqzX2A9JFP3Di4weBwqgmoQA",
secret_hash = "f8640b49daaca7d90f1ad1dfc37e3d75292eb4da"
```
to see:
```
------------------------------------------------------------------------------------------
From:                                                   1Cdid9KFAaatwczBwBttQcwXYCpvK8h7FK
To:                                                     1GdK9UzpHBzqzX2A9JFP3Di4weBwqgmoQA
Amount:                                                                         15.000 LTC
Created:                                                               2018-01-03T10:12:01
Deadline:                                                              2018-01-05T10:12:01
------------------------------------------------------------------------------------------
Secret Hash:                                      f8640b49daaca7d90f1ad1dfc37e3d75292eb4da
------------------------------------------------------------------------------------------
Metadata: 
{"owner": "Alice", "title": "Exchange operation", "from": "15 LTC", "to": "10 SCR"}
```
* note that contract has 48 hour lifetime 

Bob has no Alice secret to redeem Alice contract (to get 15 LTC) at this moment.
But Alice has. If Alice is satisfied with Bob contract she redeems it evoking _atomicswap_redeem_ with parameters:
```
from = "bobMy"
to = "alice22",
secret = "the Alice secret"
```
Alice has got the 10 SCR on "alice22". She can't refund her contract (48 hours) and Bob has got the secret.
After that, Bob calls _atomicswap_extractsecret_ with parameters:
```
from = "bobMy"
to = "alice22",
secret_hash = "f8640b49daaca7d90f1ad1dfc37e3d75292eb4da"
```
to get "the Alice secret".
Finally, Bob enters to Litecoin wallet to evoke _atomicswap_redeem_ with parameters:
```
from = "1Cdid9KFAaatwczBwBttQcwXYCpvK8h7FK"
to = "1GdK9UzpHBzqzX2A9JFP3Di4weBwqgmoQA",
secret = "the Alice secret"
```
Bob has got the 15 LTC on "1GdK9UzpHBzqzX2A9JFP3Di4weBwqgmoQA".
Now Bob owns 16 LTC on "1GdK9UzpHBzqzX2A9JFP3Di4weBwqgmoQA" and Alice owns 10 SCR on "alice22".
That is all.

## How to test on Scorum blockchain only

Current Scorum implementation of AT allows to go in the same blockchains. In this case it is look like 
two transferring: from **I1_b1** to **P1_b1** and from **P2_b1** to **I2_b1** (in this case **I** and **P** have two address in the same blockchain instead of one).

## Overview

'Atomic Swap' (AT) is a protocol for performing secure cryptocurrency transfers between different blockchains.
Actors for AT are: **initiator** (**I**) and **participant** (**P**)
Environment are: **blockchain #1** (**B1**) and **blockchain #2** (**B2**)

**I** requires two address, one in **B1** (**I_b1**) and one in **B2** (**I_b2**).
**P** requires two address to. There are **P_b1**, **P_b2**.

To start AT, **I** create contract (**C_I**) in **B1** that obligates **I** to transfer tokens from address
 **I_b1** to address **P_b1**. In turn, to start AT in **B2**, **P** create contract (**C_P**) in **B2** that obligates **P** to transfer tokens from address **P_b2** to address **I_b2**.
Contacts **C_I**, **C_P** contain info about deal details. In AT both participants **I** and **P** have abilities 
to see contract of each other.

The contracts may be redeemed due to the secret and secret hash. At the beginning, **I** redeems **C_P** with his private secret (**P** knows only secret hash before this moment). After that, **P** knows the secret and can redeem **C_I** and finish AT.

As a result, **P** gets tokens from **I** in **B1**. But for that **I** gets tokens from **P** in **B2**.

## More about secret and his hash

Initially only **I** knows secret string. **I** uses this string to create (**C_I**).
After that, **I** must give secret hash (not secret!) **P**. And **P** uses secret hash to 
create **C_P**. AT implementations in **B1** and **B2** must use same hash algorithm.

To declassify secret for **P**, **I** redeem contract (**C_P**), in fact, transfer tokens from  **P_b2** to **I_b2**. To get the money **I** is forced to declassify secret for **P**.
With secret **P** has got ability to redeem contract (**C_I**), in fact, transfer tokens from  **I_b1** to **P_b1**.

## How to test

Current Scorum implementation of AT allows to go in the same blockchains. In this case it is look like 
two transferring: from **I1_b1** to **P1_b1** and from **P2_b1** to **I2_b1**.
Scorum implementation provides following API for AT:

```cpp
    atomicswap_initiate_result_api_obj atomicswap_initiate(const std::string& initiator,
                                                           const std::string& participant,
                                                           const asset& amount,
                                                           const std::string& secret,
                                                           const std::string& metadata,
                                                           const bool broadcast);
```
```cpp
    annotated_signed_transaction atomicswap_participate(const std::string& participant,
                                                        const std::string& initiator,
                                                        const asset& amount,
                                                        const std::string& secret_hash,
                                                        const std::string& metadata,
                                                        const bool broadcast);
```
```cpp
    atomicswap_contract_info_api_obj
    atomicswap_auditcontract(const std::string& from, const std::string& to, const std::string& secret_hash);
```
```cpp
    annotated_signed_transaction
    atomicswap_redeem(const std::string& from, const std::string& to, const std::string& secret, const bool broadcast);
```
```cpp
    std::string
    atomicswap_extractsecret(const std::string& from, const std::string& to, const std::string& secret_hash);
```
```cpp
    annotated_signed_transaction atomicswap_refund(const std::string& participant,
                                                   const std::string& initiator,
                                                   const std::string& secret_hash,
                                                   const bool broadcast);
```
```cpp
    std::vector<atomicswap_contract_api_obj> get_atomicswap_contracts(const std::string& owner);
```

*//TODO*



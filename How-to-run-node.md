# How to run node
Do build with cmake in *build* folder. Than do:
```bash
cd programs/scorumd
./scorumd
Ctrl^C
```
It will create *witness_node_data_dir* and generate *config.ini* inside. Edit *config.ini*
```ini
rpc-endpoint = 127.0.0.1:8090
witness = "initdelegate"
private-key = 5K8WVuHhpPSdSVtPEWbK9KTLEYLiRBVdrDt8nv3RBGL1ztCiWmD
```
Run:
```bash
./scorumd
```
Open new terminal
```
cd build/programs/cli_wallet
./cli_wallet
> info
```
Inside wallet run *info* it will show block chain information and how many blocks generated.

Example *info*:
```json
{
  "id": 0,
  "head_block_number": 3,
  "head_block_id": "0000000354f5e87c6e7247cb2dc0ae05be737ab7",
  "time": "2017-10-20T12:23:21",
  "current_witness": "initdelegate",
  "total_pow": "18446744073709551615",
  "num_pow_witnesses": 0,
  "virtual_supply": "0.000 SCORUM",
  "current_supply": "0.000 SCORUM",
  "confidential_supply": "0.000 SCORUM",
  "current_sbd_supply": "0.000 SBD",
  "confidential_sbd_supply": "0.000 SBD",
  "total_vesting_fund_scorum": "0.000 SCORUM",
  "total_vesting_shares": "0.000000 VESTS",
  "total_reward_fund_scorum": "0.000 SCORUM",
  "total_reward_shares2": "0",
  "pending_rewarded_vesting_shares": "0.000000 VESTS",
  "pending_rewarded_vesting_scorum": "0.000 SCORUM",
  "sbd_interest_rate": 0,
  "sbd_print_rate": 10000,
  "maximum_block_size": 393216000,
  "current_aslot": 56867,
  "recent_slots_filled": "3",
  "participation_count": 2,
  "last_irreversible_block_num": 0,
  "vote_power_reserve_rate": 40,
  "current_reserve_ratio": 200000000,
  "average_block_size": 2,
  "max_virtual_bandwidth": "47352014438400000000",
  "witness_majority_version": "0.0.0",
  "hardfork_version": "0.0.0",
  "head_block_num": 3,
  "head_block_age": "2 seconds old",
  "participation": "1.56250000000000000",
  "median_sbd_price": {
    "base": "0.000 SCORUM",
    "quote": "0.000 SCORUM"
  },
  "account_creation_fee": "0.001 SCORUM",
  "post_reward_fund": {
    "id": 0,
    "name": "post",
    "reward_balance": "0.000 SCORUM",
    "recent_claims": "0",
    "last_update": "2017-10-20T12:23:21",
    "content_constant": "2000000000000",
    "percent_curation_rewards": 2500,
    "percent_content_rewards": 10000,
    "author_reward_curve": "linear",
    "curation_reward_curve": "square_root"
  }
}
```


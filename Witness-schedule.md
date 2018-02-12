Updating witness schedule occurs every block divisible by 21(SCORUM_MAX_WITNESSES). Distance between such 2 consecutive blocks is called round.This procedure invokes next steps:
1. Choosing 20(SCORUM_MAX_VOTED_WITNESSES) or less witnesses from DB with not NULL signing_key.
2. Choosing 1(SCORUM_MAX_RUNNER_WITNESSES) runner with not NULL signing_key. Runner is the witness with minimal virtual_scheduled_time and it wasn't chosen at step 1.
3. Shuffle them all to get random order of signing block.
4. Check witnesses running version. If more than 17 witnesses run the same version, the version is saved as a witness majority_version.
5. Check hardfork version witnesses voted for. If more than 17 witnesses has voted for the same hardfork, the hardfork is applied.
6. Calculate account_creation_fee and maximum_block_size for round as median meanings suggested by all selected members.

Note: If selected witness stops signing blocks he excludes from selection after 12 hours he started doing that. Excluding is done by resetting signing_key to NULL
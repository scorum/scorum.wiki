## Checking invariants

System controls invariants on start and during block generation (about every 3 seconds).
If error is happened when node starting, we get application aborting:

```test
536087ms th_a       application.cpp:344           startup              ] Starting Scorum node in write mode.
536166ms th_a       database.cpp:2430             validate_invariants  ] 10 assert_exception: Assert Exception
WHAT IS HAPPENED: 
    {}
    th_a  database.cpp:WHERE IS HAPPENED validate_invariants
536166ms th_a       database.cpp:2430             validate_invariants  ] head_block_num(): 0 
536166ms th_a       database.cpp:142              open                 ] 10 assert_exception: Assert Exception
WHAT IS HAPPENED: 
    {}
    th_a  database.cpp:WHERE IS HAPPENED validate_invariants
rethrow
    {"head_block_num()":0}
    th_a  database.cpp:2430 validate_invariants
536166ms th_a       database.cpp:142              open                 ] data_dir: DATA_DIR shared_mem_dir: SHARED_MEM_DIR shared_file_size: SHARED_FILE_SIZE 
```

If it is happened when block generating, we get log warning in release build and 
can't produce block in debug build.

Example for release build:

```test
384004ms th_a       database.cpp:1682             apply_block          ] 10 assert_exception: Assert Exception
WHAT IS HAPPENED: 
    {}
    th_a  database.cpp:WHERE IS HAPPENED validate_invariants
rethrow
    {"head_block_num()":71 <- BLOCK NUMBER}
    th_a  database.cpp:2430 validate_invariants
384004ms th_a       database.cpp:1682             apply_block          ] next_block: {"previous":"00000045c700ba576cc7938192e0e3434dace08f","timestamp":"2018-02-08T12:06:24","witness":"initdelegate","transaction_merkle_root":"0000000000000000000000000000000000000000","extensions":[],"witness_signature":"201c4e9e1a4d3faf9203571819d8c84abcc9a1c2e14c96220513fd3373994d96001725e4f80780587f654e5014fcdd0e989330c5cbec82d8fde6353fb32579b75d","transactions":[]} 
```

Example for debug build:

```test

2781413ms th_a       witness_plugin.cpp:687        maybe_produce_block  ] 10 assert_exception: Assert Exception
WHAT IS HAPPENED: 
    {}
    th_a  database.cpp:WHERE IS HAPPENED validate_invariants
rethrow
    {"head_block_num()":9 <- BLOCK NUMBER}
    th_a  database.cpp:2430 validate_invariants <- WHERE

    {"next_block":{"previous":"00000008b04f3fa46ad954061a50133189e29d74","timestamp":"2018-02-08T10:44:33","witness":"initdelegate","transaction_merkle_root":"0000000000000000000000000000000000000000","extensions":[],"witness_signature":"1f6c17b787c7c756364aa3f8ed3f750d6f3c81bb8c47903bf27b962b5f630b982f162c91cfbe1978947cbcf82bfec1661bfc841cac6cffc030dced123b88f950fb","transactions":[]}}
    th_a  database.cpp:1680 apply_block <- WHERE

    {}
    th_a  database.cpp:1717 apply_block <- WHERE

    {}
    th_a  database.cpp:665 _push_block <- WHERE

    {}
    th_a  database.cpp:541 operator()

    {"witness_owner":"initdelegate" <- WHO SCREAMED} 
    th_a  database.cpp:737 operator()
2797942ms p2p        node.cpp:956                  p2p_network_connect_ ] Starting an iteration of p2p_network_connect_loop().
2797942ms p2p        node.cpp:1912                 display_current_conn ] Currently have 0 of [20/200] connections
2797943ms p2p        node.cpp:1913                 display_current_conn ]    my id is 5eb9cbac95f1c0e11d90a7ad805359a7fa51eee2cfed42907e3e54cfe4f92d6ba9
2797943ms p2p        node.cpp:1912                 display_current_conn ] Currently have 0 of [20/200] connections
2797943ms p2p        node.cpp:1913                 display_current_conn ]    my id is 5eb9cbac95f1c0e11d90a7ad805359a7fa51eee2cfed42907e3e54cfe4f92d6ba9
2797959ms th_a       witness_plugin.cpp:688        maybe_produce_block  ] Clearing pending transactions and attempting again <- BLOCK PRODUCER HAS CATCHED EXCEPTION
```
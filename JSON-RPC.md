# get_block_info
  * method: post
  * url: http://localhost:1234/
  * request
    ```
    {
        "jsonrpc": "2.0",
        "id": 1,
        "method": "get_block_info",
        "params": {
            "block_height": "1",
            "include_txs":true
        }
    }
    ```
  * response
    ```
    {
        "jsonrpc": "2.0",
        "id": 1,
        "result": {
            "Blockhash": "0x513a4c3cb13edeacc35973f1e3e9a4a59a15279c72c38812aa28bda8e1a2e6c0",
            "Header": {
                "PreviousBlockHash": "0xd971d13fc170019f38f8cc0b98025b81beda1005d6d69304c8feb069bc13e52c",
                "MerkleTreeRootOfTransactions": "0x3656a993e9acb8d005c8e8991b76c0f6a64ad0fac8d0019c255632c9a43a2d47",
                "MerkleTreeRootOfWorldState": "0xf1bb256349dff5b22631dac47d7a2d9d288b35cc2a866d94a9145806a05ca5ac",
                "Index": "1",
                "Time": "2018-08-03T11:11:56.832073Z",
                "ChainId": "0xbf90a1dc9213a30ee8d30cc996f73a46c93f3072950db16d3ee68977d26d3918"
            },
            "Body": {
                "TransactionsCount": 1,
                "Transactions":[
                    "xxxxxxx",
                    "xxxxxxx"
                ]
            },
            "CurrentTransactionPoolSize": 0
        }
    }
    ```

# get_block_height
  * method: post
  * url: http://localhost:1234/
  * request
    ```
    {
        "jsonrpc": "2.0",
        "id": 1,
        "method": "get_block_height",
        "params": {}
    }
    ```
  * response
    ```
    {
        "jsonrpc": "2.0",
        "id": 1,
        "result": {
            "block_height": "4"
        }
    }
    ```

# get_tx_result
  * method: post
  * url: http://localhost:1234/
  * request
    ```
    {
        "jsonrpc": "2.0",
        "id": 1,
        "method": "get_tx_result",
        "params": {
            "txhash": "0xa8af11051857b79fd411acec1db55dc5a04c31d0cf276075c9e8d17c2112422b"
        }
    }
    ```
  * response
    ```
    {
        "jsonrpc": "2.0",
        "id": 1,
        "result": {
            "tx_status": "Mined",
            "tx_info": {
               "TxId": "0xa8af11051857b79fd411acec1db55dc5a04c31d0cf276075c9e8d17c2112422b",
               "From": "0x046a102ff41721d470553eee31c4aead4c18",
               "To": "0xda16b80557c2232149449618b6797f513029",
               "Method": "PublishOutValueAndSignature",
               "IncrementId": 1
             },
            "return": "0x"
        }
    }
    ```
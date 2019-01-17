## 1 Wallet(/wallet)
### 1.1 Create account - create_account [password]
### 1.2 List account - list_accounts
### 1.3 sign - sign_hash [address, passwoord, hash]

## 2 Chain(/chain)
### 2.1 Get support commands - get_commands
* method: post
* url: http://localhost:1234/chain
* request
  ```
  {
  	"jsonrpc":"2.0",
  	"method":"get_commands",
  	"params":{},
  	"id":0
  }
  ```
* response
  ```
  {
      "jsonrpc": "2.0",
      "id": 0,
      "result": {
          "result": {
              "commands": [
                  "broadcast_tx",
                  "broadcast_txs",
                  "call",
                  "check_proposal",
                  "connect_chain",
                  "dpos_isalive",
                  "get_block_height",
                  "get_block_info",
                  "get_commands",
                  "get_contract_abi",
                  "get_db_value",
                  "get_invalid_block",
                  "get_merkle_path",
                  "get_rollback_times",
                  "get_tx_result",
                  "get_txpool_size",
                  "get_txs_result",
                  "node_isforked"
              ]
          }
      }
  }
  ```
### 2.2 connect to chain - connect_chain
* method: post
* url: http://localhost:1234/chain
* request
  ```
  {
  	"jsonrpc": "2.0",
  	"method":"connect_chain",
  	"params":{},
  	"id":1
  }
  ```
* response
  ```
  {
      "jsonrpc": "2.0",
      "id": 1,
      "result": {
          "result": {
              "AElf.Contracts.Genesis": "ELF_6jPmaBi4U8Q6E1skXLM9ubDykwYmMUpm3QbeqZSZV3NyotD",
              "AElf.Contracts.CrossChain": "ELF_3M7ZNgNXGEMCKZqH9gQGfJZznTzuB9uGN778fs2AQBPxvLL",
              "AElf.Contracts.Authorization": "ELF_4fTFpCNDKqwe89Kspv9fMkbgwcBqZ3n3cYfx2NiJgFMcTzj",
              "AElf.Contracts.Token": "ELF_4Qna4KWEr9XyxewGNHku1gwUvqtfsARSHcwjd3WXBpLw9Yx",
              "AElf.Contracts.Consensus": "ELF_hQZE5kPUVH8BtVMvKfLVMYeNRYE1xB2RzQVn1E5j5zwb9t",
              "AElf.Contracts.Dividends": "ELF_31mYS4XUELqkCC7gpBvdakKStZfDvXCSc2uzdX9o2vzhVrq",
              "chain_id": "AELF"
          }
      }
  }
  ```
### 2.3 Get contract Abi - get_contract_abi [address]
* method: post
* url: http://localhost:1234/chain
* request
  ```
  {
      "jsonrpc": "2.0",
      "id": 0,
      "method": "get_merkle_path",
      "params": {
        "txid": "ea00df5825e4d262b5445d497469810f24b67fb27b8f38a00d08de53eac94122"
      }
  }
  ```
* response
  ```
  {
      "jsonrpc": "2.0",
      "id": 1,
      "result": {
          "address": "ELF_6jPmaBi4U8Q6E1skXLM9ubDykwYmMUpm3QbeqZSZV3NyotD",
          "abi": "0a2841456c662e436f6e7472616374732e47656e657369732e4261736963436f6e74726163745a65726f12280a1b43757272656e74436f6e747261637453657269616c4e756d6265721a05756c6f6e672001300112450a0f476574436f6e7472616374496e666f12260a1341456c662e436f6d6d6f6e2e41646472657373120f636f6e7472616374416464726573731a06737472696e672001300112570a11496e6974536d617274436f6e747261637412150a05756c6f6e67120c73657269616c4e756d626572120f0a03696e74120863617465676f7279120e0a06627974655b5d1204636f64651a06627974655b5d2801300112420a134465706c6f79536d617274436f6e7472616374120f0a03696e74120863617465676f7279120e0a06627974655b5d1204636f64651a06627974655b5d2801300112590a13557064617465536d617274436f6e747261637412260a1341456c662e436f6d6d6f6e2e41646472657373120f636f6e747261637441646472657373120e0a06627974655b5d1204636f64651a06627974655b5d2801300112660a134368616e6765436f6e74726163744f776e657212260a1341456c662e436f6d6d6f6e2e41646472657373120f636f6e747261637441646472657373121f0a1341456c662e436f6d6d6f6e2e4164647265737312086e65774f776e65721a04766f6964300112530a10476574436f6e74726163744f776e657212260a1341456c662e436f6d6d6f6e2e41646472657373120f636f6e7472616374416464726573731a1341456c662e436f6d6d6f6e2e4164647265737320013001124f0a0f476574436f6e74726163744861736812260a1341456c662e436f6d6d6f6e2e41646472657373120f636f6e7472616374416464726573731a1041456c662e436f6d6d6f6e2e48617368200130011a8e010a2e41456c662e436f6e7472616374732e47656e657369732e436f6e74726163744861734265656e4465706c6f796564121e0a1341456c662e436f6d6d6f6e2e41646472657373120743726561746f72121e0a1341456c662e436f6d6d6f6e2e41646472657373120741646472657373121c0a1041456c662e436f6d6d6f6e2e486173681208436f6465486173681a700a3141456c662e436f6e7472616374732e47656e657369732e53696465436861696e4372656174696f6e5265717565737465641a1e0a1341456c662e436f6d6d6f6e2e41646472657373120743726561746f721a1b0a1041456c662e436f6d6d6f6e2e486173681207436861696e49641a8e010a2a41456c662e436f6e7472616374732e47656e657369732e4f776e65724861734265656e4368616e676564121e0a1341456c662e436f6d6d6f6e2e41646472657373120741646472657373121f0a1341456c662e436f6d6d6f6e2e4164647265737312084f6c644f776e6572121f0a1341456c662e436f6d6d6f6e2e4164647265737312084e65774f776e6572",
          "error": ""
      }
  }
  ```
### 2.4 Call contract readonly method - call [rawtx]
* method: post
* url: http://localhost:1234/chain
* request
  ```
  {
      "jsonrpc": "2.0",
      "id": 0,
      "method": "call",
      "params": {
        "rawtx": "xxxxxxxxxxxx"
      }
  }
  ```
* response
  ```
  {
    "result": {
        "result":{
            "return":xxxxxxxxxxx
          }
    }
  }
  ```
### 2.5 broadcast transaction - broadcast_tx [rawtx]
* method: post
* url: http://localhost:1234/chain
* request
  ```
  {
  	"jsonrpc":"2.0",
  	"method":"broadcast_tx",
  	"params":{
  		"rawtx":"xxxxxxxxxxxx"
  	},
  	"id":0
  }
  ```
* response
  ```
  {
    "txId": "ea00df5825e4d262b5445d497469810f24b67fb27b8f38a00d08de53eac94122"
  }
  ```
### 2.6 Batch broadcast transaction - broadcast_txs [rawtxs]
* method: post
* url: http://localhost:1234/chain
* request
  ```
  {
      "jsonrpc": "2.0",
      "id": 0,
      "method": "broadcast_txs",
      "params": {
        "rawtxs": "xxxxxxxxxxxx"
      }
  }
  ```
* response
  ```
  {
    ["325bfdc5bf767e57800d90228017cee0c8c3c9840c69702a4af7f24d26130617",
  "ecbf48852b1f1fc60a0acb7705f8db5050517f5c1c9e9b75ca37169a5c7ebf9e",
  "cf10c465508656b43daf4e8cd0c2a8988d69a3f7bbdd935936074b4def6350bc",
  "ecbf48852b1f1fc60a0acb7705f8db5050517f5c1c9e9b75ca37169a5c7ebf9e"]
  }
  ```
### 2.7 Get merkle path - get_merkle_path [txid]
* method: post
* url: http://localhost:1234/chain
* request
  ```
  {
      "jsonrpc": "2.0",
      "id": 0,
      "method": "get_merkle_path",
      "params": {
        "txid": "ea00df5825e4d262b5445d497469810f24b67fb27b8f38a00d08de53eac94122"
      }
  }
  ```
* response
  ```
  {
    "jsonrpc": "2.0",
    "id": 0,
    "result": {
        "merkle_path": "0a220a204d00bb6f106b4aa457efb414cbe9b5e6aab1446a48509af7f1c59bdefc0e9a200a220a20d1ea6c99a6d57e0b31cc288546f920eb9d3d24915318c5f11bfeeb6e684a232b0a220a2076dad3b9c7c1f546b0fa56ae99ed6c08a1bdd12c9e7747c668277838293f7b09",
        "parent_height": 9888
    }
  }
  ```
### 2.8 Get transaction details - get_tx_result [txhash]
* method: post
* url: http://localhost:1234/chain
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

### 2.9 Batch get transaction result - get_txs_result [blockhash, offset, num]
* method: post
* url: http://localhost:1234/chain
* request
  ```
  {
  	"jsonrpc":"2.0",
  	"method":"get_txs_result",
  	"params":{
  		"blockhash":"28a5b78bf7b7ad3b3d96daba5a5d52d59d03c742097812eabd0cc6c36ed663e1",
  		"offset":0,
  		"num":10
  	},
  	"id":0
  }
  ```
* response
  ```
  {
      "jsonrpc": "2.0",
      "id": 0,
      "result": {
          "result": [
              {
                  "tx_status": "Failed",
                  "tx_info": {
                      "TxId": "6c24660eb50d3f414da3dc8d1be4f75587e40fda3010048c1259092b08e5c5fe",
                      "From": "ELF_3SMq6XUt2ogboq3fTXwKF6bs3zt9f3EBqsMfDpVzvaX4U4K",
                      "To": "ELF_4Qna4KWEr9XyxewGNHku1gwUvqtfsARSHcwjd3WXBpLw9Yx",
                      "RefBlockNumber": 95,
                      "RefBlockPrefix": "9ac4f95b",
                      "Method": "ClaimTransactionFees",
                      "params": "99",
                      "SignatureState": "SignatureValid",
                      "RefBlockState": "RefBlockValid",
                      "ExecutionState": "TransactionExecuted",
                      "ExecutedInBlock": 100
                  },
                  "tx_error": "Fee pool address is not set."
              },
              {
                  "tx_status": "Mined",
                  "tx_info": {
                      "TxId": "ba5bdc4341078e771284a80eea6b6635d90f41dd137b0a84b5446136db2a9e62",
                      "From": "ELF_3SMq6XUt2ogboq3fTXwKF6bs3zt9f3EBqsMfDpVzvaX4U4K",
                      "To": "ELF_hQZE5kPUVH8BtVMvKfLVMYeNRYE1xB2RzQVn1E5j5zwb9t",
                      "RefBlockNumber": 95,
                      "RefBlockPrefix": "9ac4f95b",
                      "Method": "PackageOutValue",
                      "params": "",
                      "SignatureState": "SignatureValid",
                      "RefBlockState": "RefBlockValid",
                      "ExecutionState": "TransactionExecuted",
                      "ExecutedInBlock": 100
                  },
                  "block_number": 100,
                  "block_hash": "28a5b78bf7b7ad3b3d96daba5a5d52d59d03c742097812eabd0cc6c36ed663e1",
                  "return": ""
              }
          ]
      }
  }
  ```
### 2.10 Get block height - get_block_height
* method: post
* url: http://localhost:1234/chain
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
### 2.11 Get block info - get_block_info [block_height, include_txs]
* method: post
* url: http://localhost:1234/chain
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
### 2.12 Get transaction pool size - get_txpool_size
* method: post
* url: http://localhost:1234/chain
* request
```
{
	"jsonrpc": "2.0",
	"method":"get_txpool_size",
	"params":{},
	"id":1
}
```
* response
```
{
    "jsonrpc": "2.0",
    "id": 1,
    "result": {
        "CurrentTransactionPoolSize": 22
    }
}
```
### 2.13 Check dpos - dpos_isalive
* method: post
* url: http://localhost:1234/chain
* request
```
{
	"jsonrpc": "2.0",
	"method":"dpos_isalive",
	"params":{},
	"id":1
}
```
* response
```
{
    "jsonrpc": "2.0",
    "id": 1,
    "result": {
        "IsAlive": true
    }
}
```
### 2.14 Check chain fork status - node_isforked
* method: post
* url: http://localhost:1234/chain
* request
```
{
	"jsonrpc": "2.0",
	"method":"node_isforked",
	"params":{},
	"id":1
}
```
* response
```
{
    "jsonrpc": "2.0",
    "id": 1,
    "result": {
        "IsForked": false
    }
}
```
## 3 Net(/net)
### 3.1 Get peers - get_peers
* method: post
* url: http://localhost:1234/net
* request
```
{
	"jsonrpc":"2.0",
	"method":"get_peers",
	"params":{},
	"id":1
}
```
* response
```
{
    "jsonrpc": "2.0",
    "id": 1,
    "result": {
        "auth": 0,
        "peers": [
            {
                "address": {
                    "IpAddress": "192.168.197.34",
                    "Port": 6800
                },
                "isBp": true
            },
            {
                "address": {
                    "IpAddress": "192.168.197.29",
                    "Port": 6800
                },
                "isBp": true
            }
        ]
    }
}
```

### 3.2 Add peer - add_peer [address]
* method: post
* url: http://localhost:1234/net
* request
```
{
	"jsonrpc":"2.0",
	"method":"add_peer",
	"params":{
		"address":"192.168.197.13:6800"

	},
	"id":1
}
```
* response
```
{
    "jsonrpc": "2.0",
    "id": 1,
    "result": {
        "result": true
    }
}
```
### 3.3 Remove peer - remove_peer [address]
* method: post
* url: http://localhost:1234/net
* request
```
{
	"jsonrpc":"2.0",
	"method":"remove_peer",
	"params":{
		"address":"192.168.197.13:6800"
	},
	"id":1
}
```
* response
```
{
    "jsonrpc": "2.0",
    "id": 1,
    "result": {
        "result": true
    }
}
```

## Request with command(curl)
### eg1: get_block_info
curl -H "Content-Type:application/json" -H "Accept:application/json" -X POST --data '{"jsonrpc":"2.0","method":"get_block_info","params":{"block_height":1,"include_txs":true},"id":0}' http://localhost:1234/chain

### eg2: connect_chain
curl -H "Content-Type:application/json" -H "Accept:application/json" -X POST --data '{"jsonrpc":"2.0","method":"connect_chain","params":{},"id":0}' http://localhost:1234/chain

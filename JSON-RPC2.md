## 1 Wallet(/wallet)
### 1.1 List account - ListAccounts
* method: post
* url: http://localhost:5000/wallet
* request
  ```
  {
    "jsonrpc":"2.0",
    "method":"ListAccounts",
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
      [
        "ELF_4gm4LrS3MAHYuWGMqEcjGJYgtuGQsJDP8bKbci4zUSXNwgv",
        "ELF_4KBKcTShzurWLvjAGnQS47yMnbLR5X81LU1LgCT2eDTmhcN",
        "ELF_4RGMCjHMjRn4ULvndHNkBk5Wcxd2meg6dF1K4cZUC8GoDat"
      ]
    }
  }
  ```
### 1.2 sign - SignHash [address, passwoord, hash]
* method: post
* url: http://localhost:5000/wallet
* request
  ```
  {
    "jsonrpc": "2.0",
    "method": "SignHash",
    "params": {
      "address": "ELF_6jPmaBi4U8Q6E1skXLM9ubDykwYmMUpm3QbeqZSZV3NyotD",
      "password": "123",
        "hash": "GMqEcjGJYgtuGQsJDP8bKbci4zUSXNwgv"
    },
    "id": 1
  }
  ```
* response
  ```
  {
    "jsonrpc": "2.0",
    "id": 1,
    "result": {
      "Signature": "1c34fbdadf23b944ec5926be909bfba1d892289a9c1aa8ef00f06599675cdfd9"
    }
  }
  ```
## 2 Chain(/chain)
### 2.1 Get support commands - GetCommands
* method: post
* url: http://localhost:5000/chain
* request
  ```
  {
    "jsonrpc":"2.0",
    "method":"GetCommands",
    "params":{},
    "id": 1
  }
  ```
* response
  ```
  {
    "jsonrpc": "2.0",
    "result": {
      "Commands": [
        "BroadcastTransaction",
        "BroadcastTransactions",
        "Call",
        "ConnectChain",
        "GetBlockHeight",
        "GetBlockInfo",
        "GetBlockStateSet",
        "GetCommands",
        "GetContractAbi",
        "GetBlockStateSet",
        "GetDposStatus",
        "GetInvalidBlockCount",
        "GetNodeStatus",
        "GetParentChainBlockInfo",
        "GetProposal",
        "GetRollBackTimes",
        "GetTransactionMerklePath",
        "GetTransactionPoolSize",
        "GetTransactionResult",
        "GetTransactionsResult"
      ]
    },
    "id": 1
  }
  ```
### 2.2 connect to chain - ConnectChain
* method: post
* url: http://localhost:5000/chain
* request
  ```
  {
    "jsonrpc": "2.0",
    "method":"ConnectChain",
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
      "AElf.Contracts.Genesis": "ELF_6jPmaBi4U8Q6E1skXLM9ubDykwYmMUpm3QbeqZSZV3NyotD",
      "AElf.Contracts.CrossChain": "ELF_3M7ZNgNXGEMCKZqH9gQGfJZznTzuB9uGN778fs2AQBPxvLL",       
      "AElf.Contracts.Authorization": "ELF_4fTFpCNDKqwe89Kspv9fMkbgwcBqZ3n3cYfx2NiJgFMcTzj",
      "AElf.Contracts.Token": "ELF_4Qna4KWEr9XyxewGNHku1gwUvqtfsARSHcwjd3WXBpLw9Yx",
      "AElf.Contracts.Consensus.DPoS": "ELF_hQZE5kPUVH8BtVMvKfLVMYeNRYE1xB2RzQVn1E5j5zwb9t",
      "AElf.Contracts.Dividends": "ELF_31mYS4XUELqkCC7gpBvdakKStZfDvXCSc2uzdX9o2vzhVrq",
      "ChainId": "AELF"
    }
  }
  ```
### 2.3 Get contract Abi - GetContractAbi [address]
* method: post
* url: http://localhost:5000/chain
* request
  ```
  {
    "jsonrpc": "2.0",
    "method": "GetContractAbi",
    "params": {
      "address": "ELF_6jPmaBi4U8Q6E1skXLM9ubDykwYmMUpm3QbeqZSZV3NyotD"
    },
    "id": 1
  }
  ```
* response
  ```
  {
    "jsonrpc": "2.0",
    "id": 1,
    "result": {
      "Address": "ELF_6jPmaBi4U8Q6E1skXLM9ubDykwYmMUpm3QbeqZSZV3NyotD",
      "Abi": "0a2841456c662e436f6e7472616374732e47656e657369732e4261736963436f6e74726163745a65726f12280a1b43757272656e74436f6e747261637453657269616c4e756d6265721a05756c6f6e672001300112450a0f476574436f6e7472616374496e666f12260a1341456c662e436f6d6d6f6e2e41646472657373120f636f6e7472616374416464726573731a06737472696e672001300112570a11496e6974536d617274436f6e747261637412150a05756c6f6e67120c73657269616c4e756d626572120f0a03696e74120863617465676f7279120e0a06627974655b5d1204636f64651a06627974655b5d2801300112420a134465706c6f79536d617274436f6e7472616374120f0a03696e74120863617465676f7279120e0a06627974655b5d1204636f64651a06627974655b5d2801300112590a13557064617465536d617274436f6e747261637412260a1341456c662e436f6d6d6f6e2e41646472657373120f636f6e747261637441646472657373120e0a06627974655b5d1204636f64651a06627974655b5d2801300112660a134368616e6765436f6e74726163744f776e657212260a1341456c662e436f6d6d6f6e2e41646472657373120f636f6e747261637441646472657373121f0a1341456c662e436f6d6d6f6e2e4164647265737312086e65774f776e65721a04766f6964300112530a10476574436f6e74726163744f776e657212260a1341456c662e436f6d6d6f6e2e41646472657373120f636f6e7472616374416464726573731a1341456c662e436f6d6d6f6e2e4164647265737320013001124f0a0f476574436f6e74726163744861736812260a1341456c662e436f6d6d6f6e2e41646472657373120f636f6e7472616374416464726573731a1041456c662e436f6d6d6f6e2e48617368200130011a8e010a2e41456c662e436f6e7472616374732e47656e657369732e436f6e74726163744861734265656e4465706c6f796564121e0a1341456c662e436f6d6d6f6e2e41646472657373120743726561746f72121e0a1341456c662e436f6d6d6f6e2e41646472657373120741646472657373121c0a1041456c662e436f6d6d6f6e2e486173681208436f6465486173681a700a3141456c662e436f6e7472616374732e47656e657369732e53696465436861696e4372656174696f6e5265717565737465641a1e0a1341456c662e436f6d6d6f6e2e41646472657373120743726561746f721a1b0a1041456c662e436f6d6d6f6e2e486173681207436861696e49641a8e010a2a41456c662e436f6e7472616374732e47656e657369732e4f776e65724861734265656e4368616e676564121e0a1341456c662e436f6d6d6f6e2e41646472657373120741646472657373121f0a1341456c662e436f6d6d6f6e2e4164647265737312084f6c644f776e6572121f0a1341456c662e436f6d6d6f6e2e4164647265737312084e65774f776e6572"
    }
  }
  ```
### 2.4 Call contract readonly method - Call [rawTransaction]
* method: post
* url: http://localhost:5000/chain
* request
  ```
  {
    "jsonrpc": "2.0",
    "method": "Call",
    "params": {
    "rawTransaction": "xxxxxxxxxxxx"
    },
    "id": 1
  }
  ```
* response
  ```
  {
    "jsonrpc": "2.0",
    "id": 1,
    "result": {
      "Return":xxxxxxxxxxx
    }
  }
  ```
### 2.5 broadcast transaction - BroadcastTransaction [rawTransaction]
* method: post
* url: http://localhost:5000/chain
* request
  ```
  {
    "jsonrpc":"2.0",
    "method":"BroadcastTransaction",
    "params":{
  	"rawTransaction":"xxxxxxxxxxxx"
    },
    "id": 1
  }
  ```
* response
  ```
  {
    "jsonrpc": "2.0",
    "id": 1,
    "result": {
      "TransactionId": "ea00df5825e4d262b5445d497469810f24b67fb27b8f38a00d08de53eac94122"
    }
  }
  ```
### 2.6 Batch broadcast transaction - BroadcastTransactions [rawTransactions]
* method: post
* url: http://localhost:5000/chain
* request
  ```
  {
    "jsonrpc": "2.0",
    "method": "BroadcastTransactions",
    "params": {
      "rawTransactions": "xxxxxxxxxxxx"
    },
    "id": 1
  }
  ```
* response
  ```
  {
    "jsonrpc": "2.0",
    "id": 1,
    "result": {
      [
        "325bfdc5bf767e57800d90228017cee0c8c3c9840c69702a4af7f24d26130617",
        "ecbf48852b1f1fc60a0acb7705f8db5050517f5c1c9e9b75ca37169a5c7ebf9e",
        "cf10c465508656b43daf4e8cd0c2a8988d69a3f7bbdd935936074b4def6350bc",
        "ecbf48852b1f1fc60a0acb7705f8db5050517f5c1c9e9b75ca37169a5c7ebf9e"
      ]
  }
  ```
### 2.7 Get merkle path - GetTransactionMerklePath [transactionId]
* method: post
* url: http://localhost:5000/chain
* request
  ```
  {
    "jsonrpc": "2.0",
    "method": "GetTransactionMerklePath",
    "params": {
      "transactionId": "ea00df5825e4d262b5445d497469810f24b67fb27b8f38a00d08de53eac94122"
    },
    "id": 1
  }
  ```
* response
  ```
  {
    "jsonrpc": "2.0",
    "id": 1,
    "result": {
        "MerklePath": "0a220a204d00bb6f106b4aa457efb414cbe9b5e6aab1446a48509af7f1c59bdefc0e9a200a220a20d1ea6c99a6d57e0b31cc288546f920eb9d3d24915318c5f11bfeeb6e684a232b0a220a2076dad3b9c7c1f546b0fa56ae99ed6c08a1bdd12c9e7747c668277838293f7b09",
        "ParentHeight": 9888
    }
  }
  ```
### 2.8 Get transaction details - GetTransactionResult [transactionId]
* method: post
* url: http://localhost:5000/chain
* request
  ```
  {
    "jsonrpc": "2.0",
    "method": "GetTransactionResult",
    "params": {
      "transactionId": "0xa8af11051857b79fd411acec1db55dc5a04c31d0cf276075c9e8d17c2112422b"
    },
    "id": 1
  }
  ```
* response
  ```
  {
    "jsonrpc": "2.0",
    "id": 1,
    "result": {
      "TransactionStatus": "Mined",
      "TransactionInfo": {
        "TransactionId": "0xa8af11051857b79fd411acec1db55dc5a04c31d0cf276075c9e8d17c2112422b",
        "From": "0x046a102ff41721d470553eee31c4aead4c18",
        "To": "0xda16b80557c2232149449618b6797f513029",
        "Method": "PublishOutValueAndSignature"
      },
      "Return": "0x"
    }
  }
  ```

### 2.9 Batch get transaction result - GetTransactionsResult [blockhash, offset, num]
* method: post
* url: http://localhost:5000/chain
* request
  ```
  {
    "jsonrpc":"2.0",
    "method":"GetTransactionsResult",
    "params":{
  	"blockHash":"28a5b78bf7b7ad3b3d96daba5a5d52d59d03c742097812eabd0cc6c36ed663e1",
  	"offset":0,
  	"num":10
    },
    "id": 1
  }
  ```
* response
  ```
  {
    "jsonrpc": "2.0",
    "id": 1,
    "result": {
      [
        {
          "TransactionStatus": "Failed",
          "TransactionInfo": {
          "TransactionId": "6c24660eb50d3f414da3dc8d1be4f75587e40fda3010048c1259092b08e5c5fe",
          "From": "ELF_3SMq6XUt2ogboq3fTXwKF6bs3zt9f3EBqsMfDpVzvaX4U4K",
          "To": "ELF_4Qna4KWEr9XyxewGNHku1gwUvqtfsARSHcwjd3WXBpLw9Yx",
          "RefBlockNumber": 95,
          "RefBlockPrefix": "9ac4f95b",
          "Method": "ClaimTransactionFees",
          "Params": "99",
          "SignatureState": "SignatureValid",
          "RefBlockState": "RefBlockValid",
          "ExecutionState": "TransactionExecuted",
          "ExecutedInBlock": 100
        }
      },
      {
          "TransactionStatus": "Mined",
          "TransactionInfo": {
          "TransactionId": "ba5bdc4341078e771284a80eea6b6635d90f41dd137b0a84b5446136db2a9e62",
          "From": "ELF_3SMq6XUt2ogboq3fTXwKF6bs3zt9f3EBqsMfDpVzvaX4U4K",
          "To": "ELF_hQZE5kPUVH8BtVMvKfLVMYeNRYE1xB2RzQVn1E5j5zwb9t",
          "RefBlockNumber": 95,
          "RefBlockPrefix": "9ac4f95b",
          "Method": "PackageOutValue",
          "Params": "",
          "SignatureState": "SignatureValid",
          "RefBlockState": "RefBlockValid",
          "ExecutionState": "TransactionExecuted",
          "ExecutedInBlock": 100
        },
        "BlockNumber": 100,
        "BlockHash": "28a5b78bf7b7ad3b3d96daba5a5d52d59d03c742097812eabd0cc6c36ed663e1",
        "Return": ""
      }
      ]
    }
  }
  ```
### 2.10 Get block height - GetBlockHeight
* method: post
* url: http://localhost:5000/chain
* request
  ```
  {
    "jsonrpc": "2.0",
    "method": "GetBlockHeight",
    "params": {},
    "id": 1
  }
  ```
* response
  ```
  {
    "jsonrpc": "2.0",
    "id": 1,
    "result": {
      "BlockHeight": "4"
    }
  }
  ```
### 2.11 Get block info - GetBlockInfo [blockHeight, includeTransactions]
* method: post
* url: http://localhost:5000/chain
* request
  ```
  {
    "jsonrpc": "2.0",
    "method": "GetBlockInfo",
    "params": {
      "blockHeight": "1",
      "includeTransactions":true
    },
    "id": 1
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
        "Time": "2018-08-03T11:11:56.832073Z",
        "ChainId": "0xbf90a1dc9213a30ee8d30cc996f73a46c93f3072950db16d3ee68977d26d3918"
     },
     "Body": {
        "TransactionsCount": 1,
        "Transactions":[
            "xxxxxxx",
            "xxxxxxx"
        ]
     }
    }
  }
  ```
### 2.12 Get transaction pool size - GetTransactionPoolSize
* method: post
* url: http://localhost:5000/chain
* request
  ```
  {
    "jsonrpc": "2.0",
    "method":"GetTransactionPoolSize",
    "params":{},
    "id": 1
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
### 2.13 Check dpos - GetDposStatus
* method: post
* url: http://localhost:5000/chain
* request
  ```
  {
    "jsonrpc": "2.0",
    "method":"GetDposStatus",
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
### 2.14 Check chain fork status - GetNodeStatus
* method: post
* url: http://localhost:5000/chain
* request
  ```
  {
    "jsonrpc": "2.0",
    "method":"GetNodeStatus",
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
### 2.15 Check block status - GetBlockStateSet
* method: post
* url: http://localhost:5000/chain
* request
  ```
  {
  "jsonrpc": "2.0",
  "method":"GetBlockStateSet",
  "params":{
      "blockHash":"c11ef2b93f8ebc68242ef242ec5ed35a381e291bba13b4e72a0789042caf085a"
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
        "BlockHash": "c11ef2b93f8ebc68242ef242ec5ed35a381e291bba13b4e72a0789042caf085a",
        "PreviousHash": "d4652580c8ba3e161e617527a3e0725769beaf609c7aa0d2e1c538fa51d28a96",
        "BlockHeight": "200",
        "Changes": {
            "ELF_3sXEJQhEYUXaYgtdX4aePekYeM8yTkgtQ4T1wff2XhawjF6/CurrentRoundNumberField": "ZA==",
            "ELF_3sXEJQhEYUXaYgtdX4aePekYeM8yTkgtQ4T1wff2XhawjF6/RoundsMap/\"100\"": "CGQSpQIKggEwNGFhYTM1YzA1YTliYjM3MjhiMTY1YmU5ZWI2ZDk0MjA3ZjVmZjExMzQ3ZThlZWY4NWU1ZjA1ZGI5NWU5ZTc3MWYyOWE1OGNiNWJhNTM1NmFiN2Y3ZTAxY2Y2NDIxY2NkZGUxOTUwNWU4OTZmYTdhNjMyNWRhNzQzOGU5MTE5YjNmEp0BCAEQATIMCMfMzeMFENjP/tABOMQBWoIBMDRhYWEzNWMwNWE5YmIzNzI4YjE2NWJlOWViNmQ5NDIwN2Y1ZmYxMTM0N2U4ZWVmODVlNWYwNWRiOTVlOWU3NzFmMjlhNThjYjViYTUzNTZhYjdmN2UwMWNmNjQyMWNjZGRlMTk1MDVlODk2ZmE3YTYzMjVkYTc0MzhlOTExOWIzZoABARigHyAB"
         }
      }
  }
  ```

## 3 Net(/net)
### 3.1 Get peers - GetPeers
* method: post
* url: http://localhost:5000/net
* request
  ```
  {
    "jsonrpc":"2.0",
    "method":"GetPeers",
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
        "Auth": 0,
        "Peers": [
            {
                "Address": {
                    "IpAddress": "192.168.197.34",
                    "Port": 6800
                },
                "IsBp": true
            },
            {
                "Address": {
                    "IpAddress": "192.168.197.29",
                    "Port": 6800
                },
                "IsBp": true
            }
        ]
    }
  }
  ```

### 3.2 Add peer - AddPeer [address]
* method: post
* url: http://localhost:5000/net
* request
  ```
  {
    "jsonrpc":"2.0",
    "id": 1,
    "method":"AddPeer",
    "params":{
	"address":"192.168.197.13:6800"
    }
  }
  ```
* response
  ```
  {
    "jsonrpc": "2.0",
    "id": 1,
    "result": {
        true
    }
  }
  ```
### 3.3 Remove peer - RemovePeer [address]
* method: post
* url: http://localhost:5000/net
* request
  ```
  {
    "jsonrpc":"2.0",
    "id":1,
    "method":"RemovePeer",
    "params":{
	"address":"192.168.197.13:6800"
    }
  }
  ```
* response
  ```
  {
    "jsonrpc": "2.0",
    "id": 1,
    "result": {
        true
    }
  }
  ```

## Request with command(curl)
### eg1: GetBlockInfo
curl -H "Content-Type:application/json" -H "Accept:application/json" -X POST --data '{"jsonrpc":"2.0","method":"GetBlockInfo","params":{"blockHeight":1,"includeTransactions":true},"id":0}' --url http://localhost:5000/chain

### eg2: ConnectChain
curl -H "Content-Type:application/json" -H "Accept:application/json" -X POST --data '{"jsonrpc":"2.0","method":"ConnectChain","params":{},"id":0}' --url http://localhost:5000/chain

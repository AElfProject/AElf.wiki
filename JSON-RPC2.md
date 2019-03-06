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
    "id": 1,
    "result": [
      "BroadcastTransaction",
      "BroadcastTransactions",
      "Call",
      "ConnectChain",
      "GetBlockHeight",
      "GetBlockInfo",
      "GetBlockStateSet",
      "GetChainStatus",
      "GetCommands",
      "GetContractAbi",
      "GetTransactionResult",
      "GetTransactionsResult"
    ]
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
      "AElf.Contracts.Genesis": "6jPmaBi4U8Q6E1skXLM9ubDykwYmMUpm3QbeqZSZV3NyotD",
      "AElf.Contracts.CrossChain": "3M7ZNgNXGEMCKZqH9gQGfJZznTzuB9uGN778fs2AQBPxvLL",       
      "AElf.Contracts.Authorization": "4fTFpCNDKqwe89Kspv9fMkbgwcBqZ3n3cYfx2NiJgFMcTzj",
      "AElf.Contracts.Token": "4Qna4KWEr9XyxewGNHku1gwUvqtfsARSHcwjd3WXBpLw9Yx",
      "AElf.Contracts.Consensus.DPoS": "hQZE5kPUVH8BtVMvKfLVMYeNRYE1xB2RzQVn1E5j5zwb9t",
      "AElf.Contracts.Dividends": "31mYS4XUELqkCC7gpBvdakKStZfDvXCSc2uzdX9o2vzhVrq",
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
      "address": "6jPmaBi4U8Q6E1skXLM9ubDykwYmMUpm3QbeqZSZV3NyotD"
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
      "Address": "6jPmaBi4U8Q6E1skXLM9ubDykwYmMUpm3QbeqZSZV3NyotD",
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
    "result": [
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
      "transactionId": "8368ce224590b18458bda58ba324d1bd4647bdfad20a7444e4652a60ca5c5cf7"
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
        "TransactionId": "8368ce224590b18458bda58ba324d1bd4647bdfad20a7444e4652a60ca5c5cf7",
        "Status": "Mined",
        "Logs": [
            {
                "Address": "3AhZRe8RvTiZUBdcqCsv37K46bMU2L2hH81JF8jKAnAUup9",
                "Topics": [
                    "h7QuQMKikOAdh7chvzgcPF4lnR6wpGYOQf2/i8c/fd0=",
                    "7sOpl2DV7eC6lP3+2ZonpGB2Ve+jvzBjou8EJ3XTMQg=",
                    "tG1zXS1F39BW0KbnAXgkhAnvKs2JyUpoyLh/NAdv83c="
                ],
                "Data": "CJBO"
            }
        ],
        "Bloom": "AAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAABAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAACgAAAAIAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAABAAAAAAIAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAABAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAiAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAABAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAiAAAAAAAA==",
        "BlockNumber": "588"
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
    "blockHash":"4d0ace38e4231cc62c215677f6bd4dcd10d7623aa04a02de2499bcad8a075dbc",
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
    "result": [
      {
        "TransactionId": "02a7b536b014bd6f9d95b4035c70dadb37ccf76edf6a6d4a143fcba5afc9981d",
        "Status": "Mined",
        "Logs": [
         {
           "Address": "59A6QWHwvwwMVur6kqZWJwsdmpcHX4SHepZQxwUMcJMhfiH",
           "Topics": [
             "Jgl9iS81XnCeHlpfwGITuG/004cYVMP+7HAb5S4bau0="
           ],
           "Data": "CAI="
          }
         ],
         "Bloom": "AAAABAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAACAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAgAAAAAAAAAAAAAAAAAAAAAEAAAAAAABAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAgAAAAAAAAAAAAAAAAAAAAAAAAA==",
         "BlockNumber": "3"
       }
     ]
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
    "result": 224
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
        "BlockHash": "69f983fff6f9c782e922a3833d8b1bf46ffba4c78778c3b72821ff9f947c82c2",
        "Header": {
            "PreviousBlockHash": "4c2b258bed4368d75a3fcb63ed7dd11c50cbe64094aae1083679a1107dd5e441",
            "MerkleTreeRootOfTransactions": "2d59602642fd98a073605a922757268a5fea3df838679168c8ab6000005f72e1",
            "MerkleTreeRootOfWorldState": "6c49e50a020bfc8d1be6643c1d2756a94f00b8a7ec5e7f44ef706be402b44e17",
            "SideChainTransactionsRoot": null,
            "Height": "100",
            "Time": "2019-03-05T10:15:04.1946747Z",
            "ChainId": "AELF",
            "Bloom": ""
        },
        "Body": {
            "TransactionsCount": 2,
            "Transactions": [
                "45f5204097909ab01ee132865cb6cf5ffe4733fd922e81430443b9a2a5fd29de",
                "b713762150cf8d98f0b5f5b6fee30ec8b51262cdb11aa801607b3eb947617ac2"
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
### 2.16 Get Chain Status - GetChainStatus
* method: post
* url: http://localhost:5000/chain
* request
  ```
  {
    "jsonrpc": "2.0",
    "method":"GetChainStatus",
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
      "Branches": {
        "c175209bcff5b958b7dbc32fb3f40bec09645cab55749bb2cd7f1c4d90ba242c": "133"
      },
      "NotLinkedBlocks": [],
      "LongestChainHeight": 133,
      "LongestChainHash": "c175209bcff5b958b7dbc32fb3f40bec09645cab55749bb2cd7f1c4d90ba242c",
      "GenesisBlockHash": "2d81f5907aef609d9452367eb5b7bddde9f8c5e16e138867f8bfc13e82b33d24",
      "LastIrreversibleBlockHash": "561bd48e00d23a7a3533409ebeeb2e5032c979760b13e1fa4160dc198c880c89",
      "LastIrreversibleBlockHeight": 132,
      "BestChainHash": "c175209bcff5b958b7dbc32fb3f40bec09645cab55749bb2cd7f1c4d90ba242c",
      "BestChainHeight": 133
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
    "result": [
        "192.168.197.56:6803",
        "192.168.197.56:6802"
    ]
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

## Prerequisite

This is an initial tutorial for cross chain indexing and transaction verification. Before it was started, please make 
sure you know well about how to start a `AElf` node. If not, please read [this](https://github.com/AElfProject/AElf/wiki/Build-and-Configure) for reference. It is recommended to use the following branch for testing:

https://github.com/AElfProject/AElf/tree/feature-sidechain-indexing

## What you need

* `AElf` nodes. 

    For this tutorial, three AElf nodes are needed at least. One node ***N<sub>p</sub>*** is for parent chain ***P***, and the other two ***N<sub>a</sub>*** , ***N<sub>b</sub>*** are 
    for side chains  ***A***, ***B***. Like this,

    Chain ***A*** Id = `"0xafa43d9303fd2ab56aa44e7028b9611594be"`
        
    Chain ***B*** Id = `"0x32796e95ae7152aa7a554c181d3653c188f1"`

    Chain ***P*** Id = `"0xffd2390c07145bad3c40855347596827e873"`
    
    The objective of below introduction is to verify the transaction from chain ***A*** on chain ***B***.

* IP Address
    
    For clarity, one address for one node is needed and nodes can communicate with its own side/parent chain(s). In this demo, 

    ***N<sub>a</sub>*** IP = `"192.168.199.136"`
        
    ***N<sub>b</sub>*** IP = `"192.168.197.11"`

    ***N<sub>p</sub>*** IP = `"192.168.197.15"`

* Key file and certificate.

    In consideration of communication security, credential should be provided for nodes. Using `AElf.CLI`, key file 
    and certificate file can be generated very quickly. 
    Refer to [Private Testnet](https://github.com/AElfProject/AElf/wiki/Private-Testnet) for `AElf.CLI` startup and usage.

    Use generation command 
        ```
        cert gen <chain_id> <IP>
        ``` 
    which would return the generated file path. Prefix of generated file is <chain_id>. For example, in MacOS,
    
    ```bash
    aelf> cert gen 0x32796e95ae7152aa7a554c181d3653c188fO2 192.168.199.136
    [Certificate] /Users/$(whoami)/.local/share/aelf/certs/0x32796e95ae7152aa7a554c181d3653c188fO2.cert.pem
    [Key] /Users/$(whoami)/.local/share/aelf/certs/0x32796e95ae7152aa7a554c181d3653c188fO2.key.pem
    ```
    And then, share certificates with node's side/parent chain(s) and put others certificate in the same directory.

    ***N<sub>p</sub>*** keeps certificates from ***N<sub>a</sub>*** and ***N<sub>b</sub>*** .
    
    ***N<sub>a</sub>*** keeps certificates from ***N<sub>p</sub>*** .

    ***N<sub>b</sub>*** keeps certificates from ***N<sub>p</sub>*** .


* Configuration
    
    Parent/Side chains information should be recorded in node configuration. Default directory is /Users/$(whoami)/.local/share/aelf/config/.

    ***N<sub>a</sub>*** grpc-local.json
    
    ```
    {
      "LocalSideChainServerPort":"50052",
      "LocalParentChainServerPort":"50053",
      "ClientToParentChain":true,
      "LocalServerIP":"192.168.199.136",
      "WaitingIntervalInMillisecond":10,
      "SideChainServer":true,
      "ParentChainServer":false
    }
    ```

    ***N<sub>a</sub>*** grpc-remote.json
    
    ```
    {
      "ParentChain":
      {
        "0xffd2390c07145bad3c40855347596827e873": 
        {
          "Port":"50053",
          "Address":"192.168.197.15"
        }
      },
      "ChildChains":{}
    }
    ```

    ***N<sub>b</sub>*** grpc-local.json
    
    ```
    {
      "LocalServerIP" : "192.168.197.11",
      "LocalSideChainServerPort" : "50052",
      "LocalParentChainServerPort": "50053",
      "ClientToParentChain" : true,
      "WaitingIntervalInMillisecond" : 10,
      "SideChainServer" : true,
      "ParentChainServer": false
    }
    ```

    ***N<sub>b</sub>*** grpc-remote.json
    
    ```
    {
      "ParentChain":
      {
        "0xffd2390c07145bad3c40855347596827e873":
        {
          "Port":"50053",
          "Address":"192.168.197.15"
        }
      },
      "ChildChains":{}
    }
    ```
    ***N<sub>p</sub>*** grpc-local.json
    
    ```
    {
      "LocalServerIP" : "192.168.197.15",
      "LocalSideChainServerPort" : "50052",
      "LocalParentChainServerPort": "50053",
      "ClientToSideChain" : true,
      "WaitingIntervalInMillisecond" : 10,
      "SideChainServer" : false,
      "ParentChainServer": true
    }
    ```

    ***N<sub>p</sub>*** grpc-remote.json
    
    ```
    {
      "ParentChain":{},
      "ChildChains":
      {
        "0x32796e95ae7152aa7a554c181d3653c188f1":
        {
          "Port":"50052",
          "Address":"192.168.197.11"
        },
        "0xafa43d9303fd2ab56aa44e7028b9611594be":
        {
          "Port":"50052",
          "Address":"192.168.199.136"
        }
      }
    }
    ```
## Run
  
  Not too many details but please check whether certificate files exist and server ports (`50052`, `50053` in this demo) are not in use.

## Block Indexing

  Side chain block can be indexed by parent chain with above configuration. 
  With interface `get_block_info` in [RPC](https://github.com/AElfProject/AElf/wiki/JSON-RPC), block indexing result is presented as below.

  * Request block data at height 4
 
    
        POST /chain HTTP/1.1
        Host: 192.168.197.15:8000
        Content-Type: application/json
        Accept: application/json
        Cache-Control: no-cache
        Postman-Token: df2f3ead-3e55-9a61-77f5-e3ec10ad84b1
        {
          "jsonrpc": "2.0",
          "method" : "get_block_info",
          "id" : 1,
          "params" :{
            "block_height": "4",
            "include_txs" : "true"
          }
        }
    
  * Block data 

      ```
      {
        "jsonrpc": "2.0",
        "id": 1,
        "result": {
            "result": {
                "Blockhash": "0x253df72a82ac25b42defd25fa8d6ed4297c76c026af4ce9a729d6f3e11f79a1b",
                "Header": {
                    "PreviousBlockHash": "0xfd3be3d816a37df0ede446ade48293aa596f013ca61dca40bd0fa121a0b4db5b",
                    "MerkleTreeRootOfTransactions": "0xb01634ee97cab5232d9763c1d22cfbfdd90271934b4b78abc94b16c693303855",
                    "MerkleTreeRootOfWorldState": "0x",
                    "SideChainTransactionsRoot": "0x1e2880e6400788871a7ec83c2fbbe2b4bbac3b438e8f15e69f3a4fcb8605bd7a",
                    "Index": "4",
                    "Time": "2018-09-30T04:07:40.3026909Z",
                    "ChainId": "0xffd2390c07145bad3c40855347596827e873"
                },
                "Body": {
                    "TransactionsCount": 1,
                    "IndexedSideChainBlcokInfo": {
                        "0x32796e95ae7152aa7a554c181d3653c188f1": {
                            "Height": 3,
                            "BlockHash": "0xe06e1295958b8dfa856e10ad18322813935e54ff576cafa513def3bd835469e5",
                            "TransactionMerkleTreeRoot": "0xd71ccbdcb82092f9cf17461006f41c6c1c91eb4abcac5b9f1e55cc0dff1d7e18"
                        },
                        "0xafa43d9303fd2ab56aa44e7028b9611594be": {
                            "Height": 2,
                            "BlockHash": "0xddf9ec0a76fe1ec4145344122f0ba38fbf90c80d7fb03c8e89b90a8c845a4ff7",
                            "TransactionMerkleTreeRoot": "0x914aa0ed4273b58b7b33d0b984b5697a627b5fc93ed04239d9517a2880ff30e9"
                        }
                    },
                    "Transactions": [
                        "0xa957ca0c418cfadb074d4dffebd00d21915e3781029dba506acbbd06481be4f2"
                    ]
                },
                "CurrentTransactionPoolSize": 0
            }
        }
      }
      ```

  As shown, block at height 2 from Chain ***A*** and block at height 3 from Chain ***B*** are indexed by block at height 
  4 from Chain ***P***.

  
## Verification

  Cross chain transaction can be verified easily with merkle path provided. For example, existence of transaction from 
  Chain ***B***, ***T<sub>b</sub>*** , can verified on Chain ***A***.
  
  * Get merkle path from ***N<sub>b</sub>***
    
    Merkle path of ***T<sub>b</sub>*** is generated using `AElf.CLI` like this: 
    
    ```
    aelf> get_merkle_path 0x59270d5b23f6cae154baa82087197b4c3d080d21d0c0193cecb8ff023b26912b
    {
      "merkle_path": "0x0a220a20dbd383779a29f98b67b930e6ec86923bdba0c1610e45a378c2b675567a13fd160a220a2040ceacbf3ad5e4b60ceea078d4e73bede25a679b0ff40feb727ca269aef7ef770a220a205d89730aec6cd74c8d1338255628925f58ac44dfcd98d76ca70c62b5b3c24c2b",
      "parent_height": 6
    }
    ```
    
  * Get basic information of Chain ***A***
    
    ```
    aelf> connect_chain
    {
     "BasicContractZero": "0x6dace0cc990afbc398467033d3655ad1e082",
     "SideChainContract": "0xd650f49ba29167ea87465dde58d30f33b8ef",
     "chain_id": "0xafa43d9303fd2ab56aa44e7028b9611594be"
    }
       
    aelf> load_contract_abi 0xd650f49ba29167ea87465dde58d30f33b8ef
    ```
       
    Contract Address = `SideChainContact Address` (`connect_chain` command returns this address)
    
    MethodName = `VerifyTransaction`
    
    Parameters = `<txid>`, `<merkle_path>`, `<parent_height>` 
    
    
   * Send verification transaction to ***N<sub>a</sub>***
   
    
      ```
      aelf> broadcast_tx {"from":"0x041081528a19e2250891b4156720130c13db","to":"0xd650f49ba29167ea87465dde58d30f33b8ef","method":"VerifyTransaction","params":["0x59270d5b23f6cae154baa82087197b4c3d080d21d0c0193cecb8ff023b26912b","0x0a220a20dbd383779a29f98b67b930e6ec86923bdba0c1610e45a378c2b675567a13fd160a220a2040ceacbf3ad5e4b60ceea078d4e73bede25a679b0ff40feb727ca269aef7ef770a220a205d89730aec6cd74c8d1338255628925f58ac44dfcd98d76ca70c62b5b3c24c2b","6"]}
      ```
      
   * Get transaction result
      
      ```
      aelf> get_tx_result 0x941f9a36eaa5d5df6aa64b20f05671b95cd8facc9a6c1867449538dd28619396
      {
        "tx_s": "Executed",
        "tx_status": "Mined",
        "tx_info": {
          "TxId": "0x941f9a36eaa5d5df6aa64b20f05671b95cd8facc9a6c1867449538dd28619396",
          "From": "0x041081528a19e2250891b4156720130c13db",
          "To": "0xd650f49ba29167ea87465dde58d30f33b8ef",
          "RefBlockNumber": 10,
          "RefBlockPrefix": "0x05c26938",
          "Method": "VerifyTransaction",
          "params": "0x59270d5b23f6cae154baa82087197b4c3d080d21d0c0193cecb8ff023b26912b, 0x0a220a20dbd383779a29f98b67b930e6ec86923bdba0c1610e45a378c2b675567a13fd160a220a2040ceacbf3ad5e4b60ceea078d4e73bede25a679b0ff40feb727ca269aef7ef770a220a205d89730aec6cd74c8d1338255628925f58ac44dfcd98d76ca70c62b5b3c24c2b, 6"
        },
        "block_number": 11,
        "block_hash": "0x74c1e4a7aee8c287416d2f2ee6cab8459ca598bd35b37e036dcb7926c03405b8",
        "return": "0x01"
      }
      ```    
    
      It means the verification succeed if returns `0x01`.
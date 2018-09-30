## Prerequisite

This is an initial tutorial for cross chain indexing and transaction verification. Before it was started, please make 
sure you know well about how to start a AElf node. If not, please read [this](https://github.com/AElfProject/AElf/wiki/Build-and-Configure) for reference.

## What you need

* AElf nodes. 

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

    ***N<sub>a</sub>*** grpclocal.json
    
    ```
    {
      "LocalSideChainServerPort":"50052",
      "LocalParentChainServerPort":"50053",
      "Client":true,
      "LocalServerIP":"192.168.199.136",
      "WaitingIntervalInMillisecond":10,
      "SideChainServer":true,
      "ParentChainServer":false
    }
    ```

    ***N<sub>a</sub>*** grpcremote.json
    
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

    ***N<sub>b</sub>*** grpclocal.json
    
    ```
    {
      "LocalServerIP" : "192.168.197.11",
      "LocalSideChainServerPort" : "50052",
      "LocalParentChainServerPort": "50053",
      "Client" : true,
      "WaitingIntervalInMillisecond" : 10,
      "SideChainServer" : true,
      "ParentChainServer": false
    }
    ```

    ***N<sub>b</sub>*** grpcremote.json
    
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
    ***N<sub>p</sub>*** grpclocal.json
    
    ```
    {
      "LocalServerIP" : "192.168.197.15",
      "LocalSideChainServerPort" : "50052",
      "LocalParentChainServerPort": "50053",
      "Client" : true,
      "WaitingIntervalInMillisecond" : 10,
      "SideChainServer" : false,
      "ParentChainServer": true
    }
    ```

    ***N<sub>p</sub>*** grpcremote.json
    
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
* 

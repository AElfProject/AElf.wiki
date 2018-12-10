## The command line tool
CLI2 is built on top of the js library [aelf.js](https://github.com/AElfProject/aelf-sdk.js).

To use the tool just run it with `dotnet` like:
```bash
> dotnet AElf.CLI2.dll 
AElf 1.0.0
Copyright (C) 2018 AElf.CLI2
ERROR(S):
No verb selected.

  create             Create a new account.

  interactive        Open the interactive console.

  deploy             Deploy a smart contract.

  get-abi            Get the abi for a contract or contract method.

  send               Send a transaction to a contract.

  get-tx-result      Get a transaction result.

  get-blk-height     Get the block height.

  get-blk-info       Get the block info for a block height.

  get-merkle-path    Get the merkle path info for an executed transaction.

  help               Display more information on a specific command.

  version            Display version information.

```

If you run the dll without providing any arguments, it lists out all the commands provided by this cli.

You can get the options detail for a specific command like:
```
> dotnet AElf.CLI2.dll help create
AElf 1.0.0
Copyright (C) 2018 AElf.CLI2

  -d, --datadir     The directory that contains the files. Default from env 
                    variable: AELF_CLI_DATADIR

  -e, --endpoint    The endpoint for the rpc service. Default from env 
                    variable: AELF_CLI_ENDPOINT

  -a, --account     The account to be used to interact with the blockchain. 
                    Default from env variable: AELF_CLI_ACCOUNT

  -p, --password    The passwod for unlocking the account.

  --help            Display this help screen.

  --version         Display version information.
```

The `create` command doesn't have command specific options besides the four common options shared by all the commands:

1. The `--datadir` option provides the folder that contains the necessary input files (e.g. stored private keys). As this option will be frequently used and may not change from each run, we also provides an environment variable for the default value. It can be set as:
    ```bash
    export AELF_CLI_DATADIR=~/.local/share/aelf
    ```

 1. The `--endpoint` option is the rpc endpoint that we are going to connect to. If you are always connecting to a particular endpoint, you can set the default value using environment variable as well:
    ```bash
    export AELF_CLI_ENDPOINT=http://localhost:1234
    ```

1. The `--account` option suggests the account to be used for interacting with the chain. If you are always using the same account, you can set the default value using environment variable.

    ```bash
    export AELF_CLI_ACCOUNT=ELF_2jzk2xXHdru6oCGiSyy6mqxTtkWyFbdgBkmrPwNnT5Higm6Tum
    ```
    Take note that the private key file for the account must be found in `<datadir>/keys` folder. For example, as the value we set in these examples. The private key file `~/.local/share/aelf/keys/ELF_2jzk2xXHdru6oCGiSyy6mqxTtkWyFbdgBkmrPwNnT5Higm6Tum.ak` must exist.

Please take not that not all commands require these options. For example, if you are not sending transactions to the chain, `--account` is not required.

As the private keys are encrypted in the `.ak` file, a password is required for unlocking the account. User will be prompted to enter password for the commands requiring account. However, you can also provide the password by the option `--password`. But we don't recommend to do it this way.

## Examples
1. Create an account

    ```bash
    > export AELF_CLI_DATADIR=~/.local/share/aelf
    > dotnet AElf.CLI2.dll create
    Your wallet info is :
    Mnemonic    : refuse bring kitten runway satoshi method patient later yard concert job dragon
    Private Key : 140b77f91b6f48748bcba43d93beba6b0b3a067bce3e91cdc4de698ecfa7edec
    Address     : ELF_nCXr7Bs8d7zkR5ixmM4QHQC1oN5CCaUVZW7VvhxXfhxz1mZMB
    Saving account info to file? (Y/N): y
    Enter a password: 
    Confirm password: 
    Account info has been saved to "~/.local/share/aelf/keys/ELF_nCXr7Bs8d7zkR5ixmM4QHQC1oN5CCaUVZW7VvhxXfhxz1mZMB.ak"

    ```

1. Deploy a contract

    ```bash
    > export AELF_CLI_DATADIR=~/.local/share/aelf
    > dotnet AElf.CLI2.dll deploy 1 ../../../../AElf.Contracts.Token/bin/Debug/netstandard2.0/AElf.Contracts.Token.dll --endpoint=http://localhost:1234 --account=ELF_2jzk2xXHdru6oCGiSyy6mqxTtkWyFbdgBkmrPwNnT5Higm6Tum
    Unlocking account ...
    Enter the password: 
    Deploying contract ...                                                          
    TxHash is: 5af49dfbd53b1607955e5ac1a62efceb5945136b9f8cfe9d2f7b3352a1740482     
    TxStatus is: Mined                                                              
    Address is: ELF_2GimnsxGhZXiScZjW8xhDhHYWdYdyfZPbyWcj1AoM4PWUcq5VJ              
    ```
1. Query an ABI (for a contract)
    ```bash
    > dotnet AElf.CLI2.dll get-abi ELF_2GimnsxGhZXiScZjW8xhDhHYWdYdyfZPbyWcj1AoM4PWUcq5VJ --endpoint=http://localhost:1234
    {
        "Name": "AElf.Contracts.Token.TokenContract",
        "Methods": [
            ...
            {
                "Name": "Initialize",
                "Params": [
                    {
                    "Type": "string",
                    "Name": "symbol"
                    },
                    {
                    "Type": "string",
                    "Name": "tokenName"
                    },
                    {
                    "Type": "ulong",
                    "Name": "totalSupply"
                    },
                    {
                    "Type": "uint",
                    "Name": "decimals"
                    }
                ],
                "ReturnType": "void"
            },
            {
                "Name": "Transfer",
                "Params": [
                    {
                    "Type": "AElf.Common.Address",
                    "Name": "to"
                    },
                    {
                    "Type": "ulong",
                    "Name": "amount"
                    }
                ],
                "ReturnType": "void"
            },
            ...
        ],
        "Events": [...]
    }
    ```
1. Query ABI for method
    ```bash
    > dotnet AElf.CLI2.dll get-abi ELF_2GimnsxGhZXiScZjW8xhDhHYWdYdyfZPbyWcj1AoM4PWUcq5VJ Initialize  --endpoint=http://localhost:1234
    {
        "Name": "Initialize",
        "Params": [
            {
            "Type": "string",
            "Name": "symbol"
            },
            {
            "Type": "string",
            "Name": "tokenName"
            },
            {
            "Type": "ulong",
            "Name": "totalSupply"
            },
            {
            "Type": "uint",
            "Name": "decimals"
            }
        ],
        "ReturnType": "void"
    }
    ```

1. Send a transaction

    ```bash
    > dotnet AElf.CLI2.dll send ELF_2GimnsxGhZXiScZjW8xhDhHYWdYdyfZPbyWcj1AoM4PWUcq5VJ Initialize '["ELF", "ELF Token", 1000000000, 0]' --endpoint=http://localhost:1234 --account=ELF_2jzk2xXHdru6oCGiSyy6mqxTtkWyFbdgBkmrPwNnT5Higm6Tum
    Unlocking account ...
    Enter the password: 
    {                   
        hash: "cdb31bb11a2730db3c765941a4260ddeeeed8c38d39f33f7f16cc3dda820a304"
    } 
    ```

1. Get transaction result (Note: `--account` is not required)

    ```bash
    > dotnet AElf.CLI2.dll get-tx-result cdb31bb11a2730db3c765941a4260ddeeeed8c38d39f33f7f16cc3dda820a304 --endpoint=http://localhost:1234 
    {
        "result": {
            "tx_status": "Mined",
            "tx_info": {
            "TxId": "cdb31bb11a2730db3c765941a4260ddeeeed8c38d39f33f7f16cc3dda820a304",
            "From": "ELF_2jzk2xXHdru6oCGiSyy6mqxTtkWyFbdgBkmrPwNnT5Higm6Tum",
            "To": "ELF_2GimnsxGhZXiScZjW8xhDhHYWdYdyfZPbyWcj1AoM4PWUcq5VJ",
            "RefBlockNumber": 3818,
            "RefBlockPrefix": "45682ada",
            "Method": "Initialize",
            "params": "ELF, ELF Token, 1000000000, 0",
            "SignatureState": "SignatureValid",
            "RefBlockState": "RefBlockValid",
            "ExecutionState": "TransactionExecuted",
            "ExecutedInBlock": 3819
            }
            "return": ""
        }
    }
    ```

1. Get block height

    ```bash
    > dotnet AElf.CLI2.dll get-blk-height  --endpoint=http://localhost:1234
    {
        "result": {
            "block_height": "3934"
        }
    }

    ```

1. Get block info

    ```bash
    > dotnet AElf.CLI2.dll get-blk-info 3934 true --endpoint=http://localhost:1234
    {
        "result": {
            "Blockhash": "d4efe5ad8f4fbaef0799b6bf6f055831ff9bb4ce44a290dcc9d38b074c9a461d",
            "Header": {
                "PreviousBlockHash": "95ea4865bfcb9d9e0954c05e2155b2b78aade522bca58ca80cda4de3aa2b283f",
                "MerkleTreeRootOfTransactions": "26a6f74220079ae15033ae75c2ddc4fc10d6fcb7cea2690f137396f9ee054a54",
                "MerkleTreeRootOfWorldState": "c4fa93e2db994ea82c263b7dd4a32acc411bad4a08baa03708c2babb9e883db9",
                "SideChainTransactionsRoot": "e3b0c44298fc1c149afbf4c8996fb92427ae41e4649b934ca495991b7852b855",
                "Index": "3934",
                "Time": "2018-12-10T07:22:06.229809Z",
                "ChainId": "AELF"
            },
            "Body": {
                "TransactionsCount": 2,
                "IndexedSideChainBlcokInfo": {},
                "Transactions": [
                    "ef8add5e09cef123e4f9422944b907d6e5403e05cc17650380ac027a3aaaf372",
                    "04f2263b302e39a0588256b92c273c945c306441b5781f2a5dc6bf5bd2857ead"
                ]
            },
            "CurrentTransactionPoolSize": 1
        }
    }
    ```

1. Get merkle path

    ```bash
    > dotnet AElf.CLI2.dll get-merkle-path ef8add5e09cef123e4f9422944b907d6e5403e05cc17650380ac027a3aaaf372 --endpoint=http://localhost:1234
    {
        "merkle_path": "0a220a2004f2263b302e39a0588256b92c273c945c306441b5781f2a5dc6bf5bd2857ead",
        "parent_height": 0
    }
    ```

## Interactive mode

Besides using the standard commands directly, you can also use `interactive` mode where you can use javascript to interact with the chain.

```bash
> dotnet AElf.CLI2.dll interactive --endpoint=http://localhost:1234 --account=ELF_2jzk2xXHdru6oCGiSyy6mqxTtkWyFbdgBkmrPwNnT5Higm6Tum
Unlocking account ...
Enter the password: 
Welcome to aelf interactive console. Type exit to terminate the program. Type dir to list objects.
The following objects exist:
_account             _assignToUnderscore  _config                              
_fromString          _getArrayLength      _getOwnProperty                       
_getOwnPropertyNames _repeatedCalls       _requestor                            
_saveAccount         _toString            aelf                                  
Aelf                 chain                console                               
crypto               global               require                               
timer                                                                           
> contract = aelf.chain.contractAt('ELF_2GimnsxGhZXiScZjW8xhDhHYWdYdyfZPbyWcj1AoM4PWUcq5VJ', _account)
> contract.Transfer('ELF_ZGJpxsrpucqBQLKQmUAh27hyD5NNYFLLoBqAjEkZWbdAiDYC6', 100)
{                                                                                 
    hash: "44b095410987db499f657455564bc7f4e0fdfe61cf892df9cf5cc1b27c416333"      
}                                                                               
> aelf.chain.getTxResult('44b095410987db499f657455564bc7f4e0fdfe61cf892df9cf5cc1b27c416333')
{                                                                                 
    result: {                                                                         
        block_hash:                                                                 "ffc3f74ab39fa6b2f2a6eb494153f5945f9ca73c78fcfe2aef0e9d94a578e027",
        block_number: 3978,                                                             
        return: "",                                                                     
        tx_info: {                                                                        
            ExecutedInBlock: 3978,                                                          
            ExecutionState: "TransactionExecuted",                                          
            From: "ELF_2jzk2xXHdru6oCGiSyy6mqxTtkWyFbdgBkmrPwNnT5Higm6Tum",                 
            Method: "Transfer",                                                             
            params: "ELF_ZGJpxsrpucqBQLKQmUAh27hyD5NNYFLLoBqAjEkZWbdAiDYC6, 100",           
            RefBlockNumber: 3977,                                                           
            RefBlockPrefix: "88d78215",                                                     
            RefBlockState: "RefBlockValid",                                                 
            SignatureState: "SignatureValid",                                               
            To: "ELF_2GimnsxGhZXiScZjW8xhDhHYWdYdyfZPbyWcj1AoM4PWUcq5VJ",                   
            TxId: "44b095410987db499f657455564bc7f4e0fdfe61cf892df9cf5cc1b27c416333"      
        },                                                                              
        tx_status: "Mined",                                                             
        tx_trc: "..."                            
    }                                                                             
}   
> contract.BalanceOf('ELF_ZGJpxsrpucqBQLKQmUAh27hyD5NNYFLLoBqAjEkZWbdAiDYC6')
{                                                                                 
    return: "64"                                                                  
}                                                                               
> 0x64
100                                                                             
> exit
```
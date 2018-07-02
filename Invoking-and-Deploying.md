## User Client
Currently, the `AElf.CLI` program is used for users to interact with the network.

## Unlock Account
All interactions (including contract deployment) with smart contracts are done via transactions. To be able to send your transaction to the network, you need to unlock your account managed by the `AElf.CLI` so that your transaction can be signed with your private key.

To unlock an account, type the following command in the `AElf.CLI` console:

```bash
account unlock <address> notimeout
```

*Note: the notimeout flag at the end means that the account will be unlocked until you exit the program.*

## Invoking Contract Method
In order to invoke a method a contract method, your `AElf.CLI` program has to know the schema of the contract. The schema of the contract is kept in the ABI format. The ABI for a contract can be queried from `AElf.CLI` via an RPC call.

To retrieve and load the ABI of a contract, type the following command in the `AElf.CLI` console: 

```bash
load-contract-abi <contract_address>
```

*Note: The contract address should be in hexadecimal format. If no contract address is provided, the genesis contract abi will be loaded.*

Once loaded, you can use the `broadcast_tx` command to send a transaction to the network. The argument of this command is the transaction definition which contains the following fields:

- `from`: your account (created with account new.
- `to`: the address of the target smart contract
- `incr`:the current increment of the account (like nonce)
- `Method`: the name of the method to be called on the target smart contract
- `Params`: the parameters of the executed method (put it in a JSON array)



So the command will be like:

```bash
broadcast_tx '{"from":"<address>","to":"<address>","method":"<methodName>","incr":"<incr>","params":["<param1>","<param2>"..]}'
```



## Deploying a Contract

In AElf's ecosystem, each chain is managed by a system contract called `SmartContractZero`. A genesis contract deployed together with chain creation serves as the initial `SmartContractZero`. Contract deployment to the chain is done by calling invoking the `DeploySmartContract` method of the `SmartContractZero`. In `AElf.CLI`, we provide a dedicated command `deploy-contract` for making such calls.

The following are the steps to deploy your contract:
1. Connect to the node:

   ```bash
   connect-chain
   ```

1. Load the ABI of the `SmartContractZero`:

   ```bash
   load-contract-abi
   ```

1. Get the increment id (nonce) of your account:

   ```bash
   get_increment_id <from_address>
   ```

1. Deploy your contract:

   ```bash
   deploy-contract <contractname> <incr> <from_address>
   ```

   Where:
   - `contractname`: the name of the dll that should be located in `<root>/contracts` (see [here](Build-and-Configure#configure))
   - `incr`: the current increment id (nonce) of the your address
   - `from`: the address of your account sending the transaction


## Retrieving Transaction Result

The following command is used to retrieve the result of your broadcasted transaction:

```bash
get_tx_result <transaction_id>
```

The transaction result represents transactoin status and return value.

Note that the returned value would be the exception if the execution failed. 

The returned value is serialized data which can be deserialized with the following command:

```bash
get_deserialized_result <type> <serialized_data>
```

Where the `type` is the return type of the contract method.
Currently supported type of this command are:
`bool`, `byte[]`, `int`, `uint`, `long`, `ulong`, `string`

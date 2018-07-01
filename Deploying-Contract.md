## Calling and deploying smart contracts:
This section walks you through the step that will enable you to deploy and invoke smart contracts. 

First you need to unlock the account you’re going to use to sign the transaction, this is done with the following command :

`account unlock <address> notimeout`

Note: the notimeout flag at the end means that the account will be unlocked until you exit the program.

### Invoking a smart contract :
The first step to calling a smart contract is loading it’s definition into the program. The following command loads the definition (Contract address in hexadecimal format needs to be provided, if it is not genesis contract.):

`load-contract-abi <contract_address>`

Once loaded, you can use the broadcast_tx command to send the transaction that will invokes the smart contract, the transaction is given in JSON format like this:

`broadcast_tx {"from":"<address>","to":"<address>","method":"<methodName>","incr":"<incr>","params":["<param1>","<param2>"..]}`

- “from” field is your account (created with account new).
- “to” field is the address of the smart contract. 
- “incr” field is the current increment of the account (like nonce).
- “Method” : the method to call on the smart contract at the specified “to” address.
- “Params” : the parameters of the executed method.


### Deploy :

First you need to connect to the node with the “connect” command and then load the genesis smart contract with the following command :

`connect-chain`

`load-contract-abi`

`get_increment_id <from_address>`

All of these need no arguments.

`deploy-contract <contractname> <incr> <from_address>`

- “Contractname” is the name of the dll that should be located in root/contracts/
- “Incr” is the current increment of the “from” address.
- “From” is the address from which to deploy.


### Result :

You can get transaction executing result if you have transaction Id.

`get_tx_result <transaction_id>`

The transaction result represents transactoin status and return value. Note that Return value would be the exception if execution failed. 

The return value is serialized data which can be deserialized with cmd(for now, byte[], int, uint, long, ulong, bool, string are supported):

`get_deserialized_result <type> <serialized_data>`

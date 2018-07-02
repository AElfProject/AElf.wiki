This page will provide you step by step instructions to launch a private testnet. There's two tutorials here, the first one will show you in detail how to create an account and launch a single node. The second will explain how to setup and configure three nodes to demonstrate our consensus algorithm.

## Docker Setup (Private Standalone Node)

> ***Note:** Before use docker method, you should install docker software first.*

1. Create an account using `AElf.CLI`

   ```bash
   sudo docker run -it -v /tmp/aelf:/app/aelf aelf/node:latest dotnet AElf.CLI.dll <port>
   ```

2. Setup your account as producers

   Put your account address in the minersinfo config (`/tmp/aelf/config/minersinfo`) like:

    ```json
    {
      "producers":{
        "1": {
          "address": "<address1>"
        }
      }
    }
    ```

2. Launch an aelf standalone node

   ```bash
   sudo docker run -it -v /tmp/aelf:/app/aelf aelf/node:latest dotnet AElf.Launcher.dll -t keyvalue -m true --nodeaccount --port <port> --rpc.port <rpc port> -g true
   ```

## Manual Setup (Private Standalone Node)

The following video gives you a visual guide on how to set up the account and node. The detailed steps and commands are listed and explained after it.

<script src="https://asciinema.org/a/dJNZt8lf2mwpMrcPor0dxEgmY.js" id="asciicast-dJNZt8lf2mwpMrcPor0dxEgmY" async></script>

[![asciicast](https://asciinema.org/a/dJNZt8lf2mwpMrcPor0dxEgmY.png)](https://asciinema.org/a/dJNZt8lf2mwpMrcPor0dxEgmY)

> ***Correction Note:** In this video, the path for `minersinfo` config file should be `/Users/<user>/.local/share/aelf/config/minersinfo`
instead of `/Users/<user>/.local/share/aelf/configminersinfo`.*

1. Account creation and locking [00:00 - 01:17]

    * Use the command `account new` to create a new account managed by the `AElf.CLI`. The account will be a private key public key pair stored in `<root>/keys/` folder.
    * Use the command `account list` to view all the accounts managed by the `AElf.CLI`.
    * Use the command `account unlock` to unlock the encrypted key-pair for transaction signing. Notice that on the video there's a `notimeout` option, this will unlock the account until the `AElf.CLI` is quit.

1. Config Folder [01:17 - 03:52]

1. Running the node [03:52 - 06:02]

# Private network : AElf on a local machine, setup 3 block producers.

This page will guide you through the steps for creating your local testnet, if you heven't already you must first go through the setup phase [here](https://github.com/AElfProject/AElf/wiki/setup).

In order to create a functioning AElf network you will need 3 block producer nodes running our software. 

1. The first step is to create the key pairs for every miner, so you need to run our command line program:  
```dotnet run --c Release --no-build --project AElf.CLI/AElf.CLI.csproj```  
At this point the command line should prompt you for a command. Run the following command 3 times: ```account new``` and when asked, input the password that will be used to encrypt/decrypt the generated key pair. 
This effectively creates the 3 key pairs (one for each node). You can use the ```account list``` command to check if the key pairs were successfully created.
2. The second step is to create the miners configuration file in *root*/config/.
  * Create a file called "MinerInfo" and paste the following JSON code inside it: 
```json
{
  "producers":{
    "1": {
      "address": "<address1>"
    },
    "2": {
      "address": "<address2>"
    },
    "3": {
      "address": "<address3>"
    }
  }
}
```
  * Replace each `<address>` with the ones you created previously.  
3. Run these commands in three separate terminal, in the following order:
  * ```dotnet run --no-build --project AElf.Kernel/AElf.Kernel.csproj --host 127.0.0.1 --port 6800 --n true -m true --nodeaccount <address1>```  
  * ```dotnet run --no-build --project AElf.Kernel/AElf.Kernel.csproj --host 127.0.0.1 --port 6801 -m true --nodeaccount <address2>```  
  * ```dotnet run --no-build --project AElf.Kernel/AElf.Kernel.csproj --host 127.0.0.1 --port 6802 -m true --nodeaccount <address3>```  
Replace the addresses with the ones you crated in step one. 
4. After this you should have 3 nodes running our DPoS consensus protocol, all 3 consoles should be printing DPoS information.


## Docker setup

Note: Before use docker method, you should install docker software first.

Run aelf CLI and launcher via docker, below are detail steps:

1. Download scripts file from https://github.com/AElfProject/AElf/tree/dev/scripts

2. Run docker_cli.sh script to launch cli command tool.
   command: ./aelf-cli.sh <port>
   
3. Run cli commands after aelf command line ready, command like below:
   * account new
   * account list
   * account unlock <account> notimeout
   * connect_chain
   * load_contract_abi
 
4. Open another command shell to run docker_launcher.sh script to start node service.
   command: ./aelf-node.sh <account> <port>
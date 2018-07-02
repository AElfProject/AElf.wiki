## Private Standalone Node

### Docker Setup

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

### Manual Setup

The following video gives you a visual guide on how to set up the account and node. The detailed steps and commands are listed and explained after it.

[![Steps](https://asciinema.org/a/dJNZt8lf2mwpMrcPor0dxEgmY.png)](https://asciinema.org/a/dJNZt8lf2mwpMrcPor0dxEgmY)

**Correction:** In this video, the path for `minersinfo` config file should be `/Users/<user>/.local/share/aelf/config/minersinfo`
instead of `/Users/<user>/.local/share/aelf/configminersinfo`.

1. Account creation and locking [00:00 - 01:17]

    * Use the command `account new` to create a new account managed by the `AElf.CLI`. The account will be a private key public key pair stored in `<root>/keys/` folder.
    * Use the command `account list` to view all the accounts managed by the `AElf.CLI`.
    * Use the command `account unlock` to unlock the encrypted key-pair for transaction signing. Notice that on the video there's a `notimeout` option, this will unlock the account until the `AElf.CLI` is quit.

1. Config Folder [01:17 - 03:52]

1. Running the node [03:52 - 06:02]

## Private Network (3 Nodes Local Network)
This section guides you through the steps for creating your local testnet. You need to have built the software, if you heven't done so, please see [here](Build-and-Configure).

Follow the steps to set up 3 block miner nodes:

1. Create the key pairs for all 3 miners in `AElf.CLI`
    ```bash
    dotnet AElf.CLI.dll
    ```
    * Type command `account new` in `AElf.CLI` console, when prompted type the password for key pair encryption. Do this for 3 times so that you have one account for each miner.

      You can use the command `account list` to check if the key pairs were successfully created.
1. Create the miners configuration file in `<root>/config/minerinfo` and put the generated account addresses in the following JSON format: 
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
1. Start the miners in 3 separate terminals

    ```bash
    dotnet run --no-build --project AElf.Kernel/AElf.Kernel.csproj --host 127.0.0.1 --port 6800 -n true -m true --nodeaccount <address1>
    ```

    ```bash
    dotnet run --no-build --project AElf.Kernel/AElf.Kernel.csproj --host 127.0.0.1 --port 6801 -m true --nodeaccount <address2>
    ```

    ```bash
    dotnet run --no-build --project AElf.Kernel/AElf.Kernel.csproj --host 127.0.0.1 --port 6802 -m true --nodeaccount <address3>
    ```
    The first miner has an additional argument `-n true` which suggests it starts a new chain. All 3 miners have different values for `--port` and `--nodeaccount`.

Now you should have 3 nodes running the DPoS consensus protocol, all 3 consoles should be printing DPoS information.


### Docker Setup

> ***Note:** Before use docker method, you should install docker software first.*
Run aelf CLI and launcher via docker, below are detail steps:

1. Download the docker scripts file from our [repository](https://github.com/AElfProject/AElf/tree/dev/scripts).

1. Run `aelf_cli.sh` script to launch cli command tool

   ```bash
   ./aelf-cli.sh <port>
   ```
   
1. Run cli commands after aelf command line ready, command like below:
   * account new
   * account list
   * account unlock <account> notimeout
   * connect_chain
   * load_contract_abi
 
1. Open another command shell to run docker_launcher.sh script to start node service.
   command: ./aelf-node.sh <account> <port>
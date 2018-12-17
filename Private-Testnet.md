<a name="private-standalone-node"></a>
## Private Standalone Node 

### Docker Setup

> **Note:** Before use docker method, you should install docker software first.

1. Create an account using `AElf.CLI`

   ```bash
   sudo docker run -it -v /tmp/aelf:/app/aelf aelf/node:latest dotnet AElf.CLI.dll <port>
   ```

2. Setup your account as producers

   Put your account address in the miners config (`/tmp/aelf/config/miners.json`) like:

    ```json
    {
      "producers":{
        "1": {
          "address": "<address1>",
          "public_key": "<public_key>"
        }
      }
    }
    ```

2. Launch an aelf standalone node

   ```bash
   sudo docker run -it -v /tmp/aelf:/app/aelf aelf/node:latest dotnet AElf.Launcher.dll -t inmemory -m true --nodeaccount <nodeaccount> --port <port> --rpc.port <rpc port> -g true
   ```

### Manual Setup

The following video gives you a visual guide on how to set up the account and node. The detailed steps and commands are listed and explained after it.

[![Steps](https://asciinema.org/a/dJNZt8lf2mwpMrcPor0dxEgmY.png)](https://asciinema.org/a/dJNZt8lf2mwpMrcPor0dxEgmY)

**Correction:** In this video, the path for `miners` config file should be `config/miners` instead of `configminers`.

1. Account creation and locking [00:00 - 01:17]

    * Use the command `account new` to create a new account managed by the `AElf.CLI`. The account will be a private key public key pair stored in `<root>/keys/` folder.
    * Use the command `account list` to view all the accounts managed by the `AElf.CLI`.
    * Use the command `account unlock` to unlock the encrypted key-pair for transaction signing. Notice that on the video there's a `notimeout` option, this will unlock the account until the `AElf.CLI` is quit.

1. Config Folder [01:17 - 03:52]

1. Running the node [03:52 - 06:02]

<a name="private-network-with-3-local-nodes"></a>
## Private Network (3 Nodes Local Network) 

### Manual Setup
This section guides you through the steps for creating your local testnet. You need to have built the software, if you heven't done so, please see [here](Build-and-Configure).

Follow the steps to set up 3 block miner nodes:

1. Create the key pairs for all 3 miners in `AElf.CLI`
    ```bash
    dotnet AElf.CLI.dll
    ```
    * Type command `account new` in `AElf.CLI` console, when prompted type the password for key pair encryption. Do this for 3 times so that you have one account for each miner.

      You can use the command `account list` to check if the key pairs were successfully created.
1. Create the miners configuration file in `<root>/config/miner.json` and put the generated account addresses in the following JSON format:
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
    dotnet run --no-build --project AElf.Launcher/AElf.Launcher.csproj --chain.new true --mine.enable true --dpos.generator true --node.host 127.0.0.1 --node.port 6800 --node.account <address1> --db.type inmemory -c Release
    ```

    ```bash
    dotnet run --no-build --project AElf.Launcher/AElf.Launcher.csproj --mine.enable true --node.host 127.0.0.1 --node.port 6801 --node.account <address2> --db.type inmemory -c Release
    ```

    ```bash
    dotnet run --no-build --project AElf.Launcher/AElf.Launcher.csproj --mine.enable true --node.host 127.0.0.1 --node.port 6802 --node.account <address3> --db.type inmemory -c Release
    ```
    > The first miner has an additional argument `-chain.new true` which suggests it starts a new chain. All 3 miners have different values for `--port` and `--nodeaccount`.

    > Note that the address in the node.account option is in Hex format

Now you should have 3 nodes running the DPoS consensus protocol, all 3 consoles should be printing DPoS information.


### Docker Setup

> **Note:** Before use docker method, you should install docker software first.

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

1. Open another command shell to run `aelf-node.sh` script to start node service.
    ```bash
    ./aelf-node.sh <account> <port>
    ```

## Private cluster BP

> **Note:** Before set up cluster BP, you should follow the steps in [Build-and-Configure](Build-and-Configure) to build aelf project and create config folder on each node in the cluster.

### 1. Deploy worker node

 1. Modify the content of the "actor.json" in the `<aelf project>/AElf.Kernel/Concurrency/Config` folder in your own need, Then copy them to aelf config folder for this node. The contents of these files are described as following examples:

   **actor.json**:
   ```JSON
    {
      "HostName": "127.0.0.1",
      "Port": 32551,
      "Seeds": [
        {
          "HostName": "127.0.0.1",
          "Port": 32551
        },
        {
          "HostName": "127.0.0.1",
          "Port": 32552
        }
      ]
    }
   ```
   - HostName : IP of this node
   - Port : port of this worker node
   - ConcurrencyLevel : maximum concurrency level, i.e. maximum number of parallel groups that will be produced by grouping module. Can be seen as maximum number of the actors will be in use.
   - Seeds: the seed nodes info of cluster, **this option must contain the info of the first worker node you will start up**, we suggest at least set two seed node.

 2. Start up the worker nodes with following command:
   ```bash
   dotnet AElf.Concurrency.Worker.dll --db.type <database type> --db.host <database ip> --db.port <database port>
   ```
   > you can choose one of the following databases: **redis**, **ssdb**

 3. Repeat above two steps to all the nodes. You will see the welcome messages from the seed node once the node join the cluster successfully.

### 2. Deploy testnet node in cluster mode
 1. Modify the content of the "actor.json" and "parallel.json" in the `<aelf project>/AElf.Kernel/Concurrency/Config` folder in your own need, Then copy them to config folder for this testnet node.The contents of these files are described as following examples:

   **actor.json**:
   ```JSON
    {
      "IsCluster": true,
      "HostName": "127.0.0.1",
      "Port": 0,
      "ConcurrencyLevel": 8,
      "Seeds": [
        {
          "HostName": "127.0.0.1",
          "Port": 32551
        },
        {
          "HostName": "127.0.0.1",
          "Port": 32552
        }
      ]
    }
   ```
   - IsCluster: whether the node works in cluster mode or not.
   - HostName : IP of this node
   - Port : port of this node, will be assigned by system if set to 0
   - ConcurrencyLevel : maximum concurrency level, i.e. maximum number of parallel groups that will be produced by grouping module. Can be seen as maximum number of the actors will be in use. Suggest to set this option to a number that slightly larger that the total number of cpu cores in cluster.
   - Seeds: the seed nodes info of cluster, **this option must contain the info of the first worker node you will start up**, we suggest at least set two seed node.

**parallel.json**
```JSON
{
    "IsParallelEnable": true
}
```
- IsParallelEnable: Whether launch AElf in parallel mode or not, this option must set to true in cluster mode.

 2. Start up the testnet node with the steps in section [Priavte Standalone Node](#private-standalone-node) or [Private Network (3 Nodes Local Network)](#private-network-with-3-local-nodes) along with following additional options when starting up the launcher:
 - the corresponding database options
 - bootnode options, e.g., ``--bootnodes <addr1>:<port1> <addr2>:<port2>`` for node ``<addr0>:<port0>`` when starting up a network with 3 nodes ``<addr0>:<port0>``, ``<addr1>:<port1>``, ``<addr2>:<port2>``. 

You will see the welcome message from the seed node if the testnet node has started up correctly




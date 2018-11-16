## Prerequisite

1. In order to test our software you need to install the .net core runtime. If you haven’t already, please refer to the [official website](https://www.microsoft.com/net/download/).
2. Install Protobuf (V3.6.0 or higher).

## Build with Source

1. Clone our [repository](https://github.com/AElfProject/AElf) and stay on the `dev` branch

    ```bash
    git clone https://github.com/AElfProject/AElf.git aelf
    ```

1. Go into the aelf directory

    ```bash
    cd aelf
    ```

1. Build AElf solution

    ```bash
    dotnet build --configuration Release
    ```

    If this successfully completes, you should see `0 Error(s)`. You will see some warnings but that’s normal and you can safely ignore them.

## Configure
1. Make sure that the aelf **`<root>`** folder exists on the machine

    **Mac/Linux:**
    ```/Users/<user>/.local/share/aelf```

    **Windows:**
    ```C:\Users\<user>\AppData\Local\aelf```

    > ***Note:** Repalce **`<user>`** with your username on the machine. In the rest of this document this folder will be referred to as the **`<root>`** folder.*

1. Create folders for config, chain and contract files
    * Create a `config` folder
      ```bash
      mkdir <root>/config
      ```
    * Create a `miners.json` file
      ```bash
      touch <root>/config/miners.json
      ```
    * Create a `chain` folder
      ```bash
      mkdir <root>/chain
      ```
    * Create a `cotnracts` folder
      ```bash
      mkdir <root>/contracts
      ```

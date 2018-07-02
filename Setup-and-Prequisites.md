## Prerequisite

In order to test our software you need to install the .net core runtime. If you haven’t already, please refer to the [official website](https://www.microsoft.com/net/download/).

## Setup with Source

The following steps will walk you through the common procedure for setting up the configuration for testing our node software.

1. The first step is to clone our [repository](https://github.com/AElfProject/AElf) and stay on the `dev` branch.

    * Open a terminal and clone the repository with the following command :  

      ```bash
      git clone https://github.com/AElfProject/AElf.git aelf
      ```

    * Go into the aelf directory

      ```bash
      cd aelf
      ```
    * Build AElf solution:

      ```bash
      dotnet build --configuration Release
      ```
      If this successfully completes, you should see `0 Error(s)`. You will see some warnings but that’s normal and you can safely ignore them.

2. Make sure that the `<ConfigFolder>` exists on the machine:

    **Mac/Linux:**
    ```/Users/<user>/.local/share/aelf```

    **Windows:**
    ```C:\Users\<user>\AppData\Local\aelf```

    > *Note: Repalce `<user>` with your username on the machine. In the rest of this document this folder will be referred to as the **\<root>** folder.*

3. Create folders for config files
    * Create a `cotnracts` folder
      ```bash
      mkdir <root>/contracts
      ```
    * Create a `minersinfo` file
      ```bash
      touch <root>/config/minersinfo
      ```

## Setup cluster
In progress ...

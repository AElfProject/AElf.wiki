## Private network : AElf on a local machine, setup 3 block producers.

This page will guide you through the steps for creating your local testnet, if you heven't already you must first go through the setup phase [here](https://github.com/AElfProject/AElf/wiki/setup).

In order to create a functioning AElf network you will need 3 block producer nodes running our software. 

1. The first step is to create the key pairs for every miner, so you need to run our command line program:  
```dotnet run --no-build --project AElf.CLI/AElf.CLI.csproj```  
At this point the command line should prompt you for a command. Run the following command 3 times: ```account new``` and when asked, input the password that will be used to encrypt/decrypt the generated key pair. 
This effectively creates the 3 key pairs (one for each node). You can use the ```account list``` command to check if the key pairs were successfully created.
2. The second step is to set up the miners configuration file: 
Copy the "miners.json" file: in root/config/ 
Run these commands in three separate terminal, in the following order:
  * ```dotnet run --no-build --project AElf.Kernel/AElf.Kernel.csproj --host 127.0.0.1 --port 6800 --n true -m true --nodeaccount <address1>```  
  * ```dotnet run --no-build --project AElf.Kernel/AElf.Kernel.csproj --host 127.0.0.1 --port 6801 -m true --nodeaccount <address2>```  
  * ```dotnet run --no-build --project AElf.Kernel/AElf.Kernel.csproj --host 127.0.0.1 --port 6802 -m true --nodeaccount <address3>```  
Replace the addresses with the ones you crated in step one. 
3. After this you should have 3 nodes running our DPoS consensus protocol, all 3 consoles should be printing DPoS information.
## Prerequisites:

In order to test our software you need to install the .net core runtime. If you haven’t already, please refer to the official website: https://www.microsoft.com/net/download/.

## Setup with source:

The following steps will walk you through the common procedure for setting up the configuration for testing our node software.

1. The first step is to clone this repository : https://github.com/AElfProject/AElf and stay on the dev branch.
  * Open a terminal and clone the repository with the following command :  
   ```git clone https://github.com/AElfProject/AElf.git aelf ```
  * Move into the aelf directory ```cd aelf```
  * Build AElf with the following command:  
```dotnet build --configuration Release```  
If this succeeds you should see "0 Error(s)". You will see some warnings but that’s perfectly normal and you can safely ignore them.
2. Make sure that the config folder exists on the machine:
  * mac/linux: ```“/Users/<user>/.local/share/aelf/config``` (replace user)
  * windows: ```C:\Users\<user>\AppData\Local\aelf\config``` (replace the drive letter)
	Note that in the rest of this document the "aelf" folder will be referred to as the **root** folder.
3. Clone AElf repo
  * git clone https://github.com/AElfProject/AElf.git 
 
4. Build project (replace system user name and choose your own path)
   ```cd AElf/```
   ```dotnet restore && dotnet build && dotnet publish --configuration Release -o /Users/<username>/RecordAElf/AElf/AElfApp```
5. Create folder for config file (replace system user name)
   ```mkdir /Users/<username>/.local/share/aelf ```
   ```mkdir /Users/<username>/.local/share/aelf/contracts ```
   ```touch /Users/<username>/.local/share/aelf/config/minersinfo ```
6. Launch CLI in build directory
   ```dotnet AElf.CLI.dll 4000 ```
7. Use "account new" and other cmds

## Setup with docker

## Setup cluster
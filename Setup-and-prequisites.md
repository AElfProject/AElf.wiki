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

From here you'll be able to follow our guide for creating a local aelf network. The steps are explained in detail [here](https://github.com/AElfProject/AElf/wiki/Private-test-net). 

[![Steps](https://asciinema.org/a/Jp3fEwtGSAr2A2fADNBNrFDDd.png)](https://asciinema.org/a/Jp3fEwtGSAr2A2fADNBNrFDDd)

## Setup with docker

## Setup cluster

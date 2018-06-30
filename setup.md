## Prerequisites:
 - In order to test our software you need to install the .net core runtime. If you haven’t already, please refer to the official website: https://www.microsoft.com/net/download/macos.

## Setup:
  - The following steps will walk you through the common steps to set up the common configuration for testing our node software. You must use a terminal for each of the following operations.
    - The first step is to clone this repository : https://github.com/AElfProject/AElf and stay on the dev branch.
      - “git clone https://github.com/AElfProject/AElf.git aelf” 
      - Move into the directory “cd aelf”
    - Build AElf with the following command:
      - dotnet build --configuration Release
      - If this succeeded you should see “0 Error(s)”. You will see some warnings but that’s perfectly normal and you can safely ignore them.
    - Make sure that the config folder exists on the machine:
      - mac/linux: “/Users/<user>/.local/share/aelf/config” (replace user)
      - windows: “C:\Users\<user>\AppData\Local\aelf\config”
    - Note that in the rest of this document the “aelf” folder will be referred to as the root folder.

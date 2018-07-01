# Writing Contract on AElf Platform

## Prerequisite
1. AElf's C# smart contract is based on `netstandard2.0`. We recommend you to install [.NET Core SDK](https://www.microsoft.com/net/learn/get-started/macos).
2. AElf's C# SDK is required for smart contract development. You can get this by building from the source.

## Writing a C# Smart Contract
1. Create a `netstandard2.0` project
2. Include the SDK library and other libraries into your project
3. Writing a class inheriting `CSharpSmartContract` of the SDK

## Example
### Hello World
**File Structure**
```
.
├── HelloWorld.cs
├── HelloWorld.csproj
├── Reference
    └── AElf.Sdk.CSharp.dll
```

**HellowWorld.csproj**
```xml
<Project Sdk="Microsoft.NET.Sdk">
  <PropertyGroup>
    <TargetFramework>netstandard2.0</TargetFramework>
  </PropertyGroup>
  <ItemGroup>
    <Reference Include="AElf.Sdk.CSharp, Version=1.0.0.0, Culture=neutral, PublicKeyToken=null">
      <HintPath>Reference\AElf.Sdk.CSharp.dll</HintPath>
    </Reference>
  </ItemGroup>
</Project>
```

**HelloWorld.cs**
```C#
using AElf.Sdk.CSharp;

namespace HelloWorld
{
    public class HelloWorld : CSharpSmartContract
    {
        public string Greet()
        {
            return "Hello world!";
        }
    }
}
```

Once you have completed the source code, you can compile it into dll and use  AElf.CLI to deploy it.

## Data Types
All data in smart contract has to be saved in an SDK Field or in a Map. Both Field and Map have to have a name to uniquely identify the data in the contract state which is stored in a database.

Currently, the following data types are supported in smart contracts:

|C# Type| SDK Field |Map (T is type of key)|
|-------|-----------|-------------|
|   bool|  BoolField|MapToBool\<T>|
|    int| Int32Field|MapToInt32\<T>|
|   uint|UInt32Field|MapToUInt32\<T>|
|   long| Int64Field|MapToInt64\<T>|
|  ulong|UInt64Field|MapToUInt64\<T>|
| string|StringField|MapToString\<T>|
|byte[ ]| BytesField|MapToBytes\<T>|
|IMessage| PbField\<IMessage>|Map\<T, IMessage>|
|UserType|UserTypeField\<UserType>|MapToUserType\<T, UserType>|
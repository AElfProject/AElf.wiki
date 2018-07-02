# Contract Development on AElf Platform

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
```bash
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

*Note: T has to be a protobuf message type.*

### Define Field
```C#
private StringField _tokenName = new StringField("_TokenName_");
```

### Getting Value
```C#
string name = _tokenName.GetValue();
```

### Setting Value
```C#
_tokenName.SetValue("MyToken");
```

## Events
Event is used to log what is done by each transaction. Events will be serialized to protobuf messages and logged into `TransactionResult` in the block.

### Define Event
An Event class is one that has only public fields with the above allowed types. To define an Event class, you have to inherit the `Event` class provided in the SDK. Fields can be marked with `Indexed` attribute so that the value will be indexed to support easy filtering.
```C#
public class Transferred : Event
{
    [Indexed]
    public Hash From;
    [Indexed]
    public Hash To;
    public ulong Amount;
}
```

### Fire Event
To fire the event, instantiate an event with all the fields set and call the `Fire()` method.
```C#
new Transferred()
{
    From = senderAddress,
    To = toAddress,
    Amount = amount
}.Fire();
```

### API
The SDK provides a few API functions for the smart contract to interact with the chain.

1. `Api.GetTransaction()` for getting the transaction being executed
1. `Api.GetChainId()` for getting the current chain id
1. `Api.GetContractAddress()` for getting the address of the executing contract
1. `Api.GetPreviousBlockHash()` for getting the id of the previous block
1. `Api.GetContractOwner()` for getting the owner of the current contract (whose initial value will be the creator)
1. `Api.Call(Hash targetAddress, string methodName, params object[] args)` for making inline message call to another contract
1. `Api.GetCallResult<T>()` for retrieving the returned value of the inline message call
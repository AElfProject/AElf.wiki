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
using AElf.Kernel;
using AElf.Sdk.CSharp;
using AElf.Types.CSharp.MetadataAttribute;

namespace HelloWorld
{
    public class HelloWorld : CSharpSmartContract
    {
        //Currently it's necessary to have this contract-lock to avoid all the inconvenience
        [SmartContractFieldData("${this}._lock", DataAccessMode.ReadWriteAccountSharing)]
        public object _lock;
        
        //Use this attribute for every function of this contract
        //to "lock" the functions and make this contract executes in sequence
        [SmartContractFunction("${this}.Greet", new string[]{}, new []{"${this}._lock"})]
        public string Greet()
        {
            return "Hello world!";
        }
    }
}
```

Once you have completed the source code, you can compile it into dll and use  AElf.CLI to deploy it.

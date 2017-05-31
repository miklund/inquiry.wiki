# Getting Started with inQuiry

inQuiry is an F# type provider for inRiver PIM. This means that inQuiry is be able to generate a strongly typed API for your inRiver entity model from your database. It provides type safety and security, in the sense that if your code is not aligned with the entity model, the project will no longer compile.

inQuiry is more an extension to the existing Remoting API rather than a replacement. You can at any time access the underlying `Entity` objects in order to perform operations where the strong types are not beneficial.

This means that inQuiry is a tool that will let you do _more with less code_ and when the tool does not work for you, you can revert back to use the Remoting API at any time.

## Setting up a project

Start with creating a new F# Console project. These are available in any Visual Studio under `Other Languages`.

![Create a new F# console project](./img/new-project.png)

inQuiry is an F# type provider and will only work with F#. You will not be able to use inQuiry from a C# project. (more later how C# can be integrated to inQuiry)

Right click on the project in Solution Explorer and choose `Manage NuGet Packages`. Click `Browse` and search for `inQuiry`. Add the package to your project.

![Add inQuiry to your project](./img/manage-nuget-packages.png)

You can also add it from the `Package Manager Console` that you find in the menu bar `View/Other Windows/Package Manager Console` and then type the following command.

```powershell
Install-Package inQuiry
```

Or you can also use the excellent [Paket](https://fsprojects.github.io/Paket/) to pull down and install inQuiry in your project.

## Connecting to your server

In order for inQuiry to generate types for your entities, you need to provide it with connection details to your inRiver server. This is done by aliasing the `inRiverProvider` with inRiver Server connection details.

```fsharp
type pim = inRiverProvider<"http://localhost:8080", "pimuser1", "pimuser1">
```

The types will be generated on the `pim` type, and this will only be used compile time.

Your program will also need connection details for connecting to inRiver Server in runtime. These connection details are placed in `App.config` as you might want to change it to connect to different environments without recompiling the binary.

```xml
<configuration>
  <appSettings>
    <add key="inQuiry:inRiverHost" value="http://localhost:8080" />
    <add key="inQuiry:inRiverUserName" value="pimuser1" />
    <add key="inQuiry:inRiverPassword" value="pimuser1" />
  </appSettings>
</configuration>
```

In short, the type provider needs connection details in code to generate types in compile time, and your program needs connection details in configuration to perform inRiver operations in runtime.

## Example program

Open up the `Program.fs`, or create a new file with the following code.

```fsharp
open inQuiry.TypeProvider
open inQuiry.Model

type pim = inRiverProvider<"http://localhost:8080", "pimuser1", "pimuser1">

[<EntryPoint>]
let main argv = 
    let product = pim.Product("inQuiryProduct")
    ignore <| pim.Product.save product
    0 // return an integer exit code
```

Let's go through it line by line.

1. `open inQuiry.TypeProvider`  
   Will connect to inRiver server and generate the types.

1. `open inQuiry.Model`  
   This is the namespace where types are generated.

1. `type pim = inRiverProvider<"http://localhost:8080", "pimuser1", "pimuser1">`  
   Generate types for your entity model on the pim alias.

1. `let product = pim.Product("inQuiryProduct")`  
   Creates a new instance of product

1. `ignore <| pim.Product.save product`  
   Save product to inRiver. It returns the saved product, but we'll ignore it for now.

This code was written with the inRiver demo database. The constructor parameters may be different in your database.

Run the code and verify that you'll get a product in the database.

![The saved product in inRiver](./img/inriver-product.png)
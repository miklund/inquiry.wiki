# Using inQuiry from F# Script (FSX)

One powerful feature with integrating to inRiver from F# is the ability to script the integration through FSX. This means your code will be intepretated instead of compiled, but you still have the ability to use inQuiry to provide a strongly typed API.

Start by downloading inQuiry through [nuget.exe](https://dist.nuget.org/index.html).

```cmd
nuget.exe install inQuiry
```

Create a new text file called `CreateProduct.fsx` and write the following code.

```fsharp
#r "inQuiry.0.1.0\lib\inRiver.Remoting.dll"
#r "inQuiry.0.1.0\lib\inQuiry.dll"

open inQuiry.TypeProvider
open inQuiry.Model

// generate strong types
type pim = inRiverProvider<"http://localhost:8080", "pimuser1", "pimuser1">

// setup connection to inRiver
inQuiry.inRiverService.connection <- {
        host = "http://localhost:8080"
        userName = "pimuser1"
        password = "pimuser1"
    }

// create a new product
pim.Product("AnotherinQuiryProduct")
// save it to inRiver Server
|> pim.Product.save
```

The reason that connection details are entered twice, is the first time the FSI intepretator is using them in _compile time_ to generate the `Product` entity type, and the second time its for the connection in runtime in order to do `pim.Product.save`.

Now execute the script with the following command.

```cmd
fsi CreateProduct.fsx
```

And then verify in the web interface that your product was created.

![The product was saved in inRiver](./img/saved-product.png)
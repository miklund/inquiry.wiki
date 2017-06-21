# Writing an XML File Import for inRiver using inQuiry

Most important aspects of inRiver for a developer is to get data into inRiver, and getting data out of inRiver. In this tutorial we will take a look at getting XML data into inRiver by using F# and type providers.

We will create an inbound connector for inRiver Connect. This connector will read an XML file from a folder on the hard drive, and it will map the XML to the entity model in inRiver.

Here is an example of the XML that we'll be importing.

```xml
<?xml version="1.0" encoding="utf-8" ?>
<Product>
  <ProductNumber>002.638.50</ProductNumber>
  <ProductMainCategory>living</ProductMainCategory>
  <ProductBrand>bosch</ProductBrand>
  <ProductShortDescription>
    <string>
      <value language="en">
        <![CDATA[Adjustable shelves; adapt space between shelves according to your needs.]]>
      </value>
      <value language="de">
        <![CDATA[Schätzungsweise alle fünf Sekunden kauft jemand irgendwo auf der Welt ein BILLY Regal. Beachtlich, wenn man bedenkt, dass es schon 1979 ins Sortiment kam. BILLY: der ewig moderne Favorit vieler Buchliebhaber.]]>
      </value>
      <value language="da">
        <![CDATA[Det anslås, at der sælges 1 BILLY reol hvert 5. sekund et eller andet sted i verden. Det er ret imponerende, når man tager i betragtning, at vi lancerede BILLY i 1979. Det er læsehestenes førstevalg, og den går aldrig af mode.]]>
      </value>
      <value language="fr">
        <![CDATA[Tablettes réglables : à placer selon vos besoins. Un seul élément peut servir de rangement dans un espace retreint, ou servir de base pour une solution de rangement plus importante lorsque les besoins évoluent.]]>
      </value>
      <value language="sv">
        <![CDATA[Var femte sekund säljer vi bokhyllan BILLY någonstans i världen. Ganska imponerande med tanke på att vi lanserade den redan 1979. Det är bokälskarens favorit som alltid håller stilen.]]>
      </value>
      <value language="fi">
        <![CDATA[On arvioitu, että joka viides sekunti maailmassa myydään yksi BILLY-kirjahylly. Tämä on mieletön juttu, sillä BILLY on löytynyt valikoimastamme jo vuodesta 1979 lähtien. Se on lukutoukkien paras kaveri, joka näyttää tyylikkäältä vuodesta toiseen.]]>
      </value>
    </string>
  </ProductShortDescription>
</Product>
```

We create a new F# library project and install `inQuiry` nuget package.

```powershell
Install-Package inQuiry
```

In order to create an import connector we need to implement `IInboundConnector` in `inRiver.Integration`. We're going to use a shortcut `FileImport` that is also available in `inRiver.Integration`. This means that we need to reference the `inRiver.Integration.exe` file, usually located in `C:\Program Files\inRiver AB\inRiver Connect.inRiver.Integration.exe`.

In order to parse XML we're going to use an XML type provider from `FSharp.Data`. You'll get this by getting its nuget package.

```powershell
Install-Package Fsharp.Data
```

Here is the code that will import an XML file of the given format into inRiver. _(detailed explanation follows below)_

```fsharp
namespace inQuiry.importPlugin

open inRiver.Integration.Reporting
open inQuiry.TypeProvider
open inQuiry.Model
open FSharp.Data

type Product = XmlProvider<"""<Product><ProductNumber>D123</ProductNumber><ProductMainCategory>jacket</ProductMainCategory><ProductBrand>NewBrand</ProductBrand><ProductShortDescription><string><value language="en"><![CDATA[Softshell with additional ventilation openings]]></value><value language="de"><![CDATA[Softshell mit zusätzlichen Lüftungsöffnungen]]></value><value language="da"><![CDATA[Softshell med ekstra ventilationsåbninger]]></value><value language="fr"><![CDATA[Softshell avec des ouvertures d'aération supplémentaires]]></value><value language="sv"><![CDATA[Softshell med extra ventilationsöppningar]]></value><value language="fi"><![CDATA[Softshell med ekstra ventilationsåbninger]]></value></string></ProductShortDescription></Product>""">

type inRiver = inRiverProvider<"http://localhost:8080", "pimuser1", "pimuser1">

type XmlImport () = 
    inherit inRiver.Integration.Import.FileImport ()
    
    override this.InitFileImportSettings () = ()

    override this.ShouldProcessFile filePath = true

    override this.ProcessFile filePath =
        // parse xml
        let xml = Product.Parse (System.IO.File.ReadAllText filePath)
        // create inRiver product
        inRiver.Product(number = xml.ProductNumber)
        // set xml values to inRiver product
        |> set (fun p -> 
            // try to map xml.ProductMainCategory to product.MainCategory
            p.MainCategory <- inRiver.MainCategory.tryParse xml.ProductMainCategory
            // try to map xml.ProductBrand to inRiver.product.Brand
            p.Brand <- inRiver.Brand.tryParse xml.ProductBrand
            // transform the ProductShortDescription xml to a LocaleString
            p.ShortDescription <- xml.ProductShortDescription.String.Values |> Array.map (fun v -> v.Language, v.Value) |> Map.ofSeq
            )
        // save
        |> inRiver.Product.save
        // report
        |> (fun result -> ReportManager.Instance.Write(this.Id, (sprintf "Created product %d" (result |> Result.get).Id)))
```

Here's whats happening line by line.

1. Even if an F# program does not require a namespace declaration the import connector must have this.

3. You must open `inQuiry.TypeProvider` and `inQuiry.Model`. Other openings are for convenience.

8. For parsing the XML, we're using an XML type provider from `FSharp.Data`. Here we provide the type provider with an example XML for it to generate the types we'll use while processing the file.

10. Defining the inQuiry inRiver type provider for generating the types. The connection details here are only used for generating types in compile time, not in runtime for importing the data.

12. Our class `XmlImport` is based on `inRiver.Integration.Import.FileImport` for convenience. It will pick files dropped in a specific path and use for importing.

21. A new file has been dropped in the import file path. We use the XML type provider to parse the contents of the XML file into the strongly typed `xml` value.

23. Create a new instance of an inRiver product with product number from the XML file.

25. Start setting a bunch of values on the new product.

27. `MainCategory` is a CVL. We will try to parse the `xml.ProductMainCategory` into a CVL value. If no matching value is found, `product.MainCategory` will be set to None.

31. `xml.ProductShortDescription.String.Values` is an Array of `Values` that has the properties `Language` and `Value`. The generated API here is a bit confusing, but we map each instance of `Value` into a tuple of language and value. We can then turn this tuple into a map with language as key and value as value. This is exactly what the `LocaleString` representation in inQuiry is.

34. Persist the new product to inRiver. This returns an instance of the persisted product.

36. Report the successful result to inRiver.

Once you compile this, you will get a bunch of DLLs in you `bin/` folder. Copy all required DLLs into the `inRiver Connect/InboundConnectors` folder. Mine is located here: `C:\Program Files\inRiver AB\inRiver Connect\InboundConnectors`.

* FSharp.Core.dll
* FSharp.Data.dll
* inQuiry.dll
* inQuiry.importPlugin.dll <-- this is our import connector plugin assembly

This would work out of the box, if it wasn't because it doesn't. Our first issue is that `inQuiry.dll` is expecting `Fsharp.Core.dll` version 4.4.1.0 and `FSharp.Data.dll` is expecting version 4.3.0.0. This is a very common problem in F# development. Just add the following assembly redirect to `inRiver.Integration.config`.

```xml
<runtime>
    <assemblyBinding xmlns="urn:schemas-microsoft-com:asm.v1">
        <dependentAssembly>
            <assemblyIdentity name="FSharp.Core" publicKeyToken="b03f5f7f11d50a3a" culture="neutral"/>
            <bindingRedirect oldVersion="0.0.0.0-4.4.1.0" newVersion="4.4.1.0"/>
        </dependentAssembly>
    </assemblyBinding>
</runtime>
```

The second problem is that inQuiry need connection details. We could add this to our implementation with the following code.

```fsharp
// setup runtime connection details for inRiver
inQuiry.inRiverService.connection <- {
        host = "http://localhost:8080"
        userName = "pimuser1"
        password = "pimuser1"
    }
```

However, we really don't want this compiled in the assembly. Instead we add the following appSettings to `inRiver.Integration.config`.

```xml
<appSettings>
    <add key="inQuiry:inRiverHost" value="http://localhost:8080" />
    <add key="inQuiry:inRiverUserName" value="pimuser1" />
    <add key="inQuiry:inRiverPassword" value="pimuser1" />
</appSettings>
```

Restart the inRiver Connect 6 service. Now you should be able to create a new connector in the Supply application.

![Create a new connector in Supply application](img/supply_1.png)

You can go in and fix the settings before you start the connector.

![Modify the settings before you start the import connector](img/supply_2.png)

Once you've started the connector you can drop xml files in the configured folder and they will be picked up immediatly and imported to inQuiry. You will get an message in "Latest events" if the import was successful or a failure.

![Once the connector is running you will get new products imported](img/supply_3.png)
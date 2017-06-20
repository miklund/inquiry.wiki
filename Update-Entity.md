# Update an Entity

From the inRiver wiki, this is how you update an entity.

```csharp
// Get product entity type
EntityType productEntityType = RemoteManager.ModelService.GetEntityType("Product");
// Create entity object
Entity product = Entity.CreateEntity(productEntityType);
// Set product number, it is a mandatory field
Field productNumber = product.GetField("ProductNumber");
productNumber.Data = "ANewProductNumber";
// Add the new product to PIM
_product = RemoteManager.DataService.AddEntity(product);
 
// Get the productNumber field from the product and update the data.
productNumber = _product.GetField("ProductNumber");
productNumber.Data = "UpdatedProductNumber";
 
// Commit the product with the changes.
_product = RemoteManager.DataService.UpdateEntity(_product);
```

With inQuiry we have a strongly typed API which reduced this code to

```fsharp
// create new product, and set product number
pim.Product(number = "ANewproductNumber")
// save the new product to inRiver server
|> pim.Product.save |> Result.get
// update the product number
|> set (fun product -> product.Number <- Some "UpdatedProductNumber")
// update the changes in inRiver server
|> pim.Product.save
```

The inQuiry example does exactly the same thing as the inRiver Remoting API example, but with half the amount of code and much more explicit.

Instead of creating products we can get products by their unique fields. If product number is considered a unique field there will be a static member on the `pim.Product` generated like this `pim.Product.getByNumber`.

---

Scenario: We have a list of product numbers that we want to prefix with `SB` in inRiver.

```fsharp
// our product numbers
["001"; "002"; "003"]
// fetch the products from inRiver
|> List.map (pim.Product.getByNumber >> Result.get)
// prefix the product numbers
|> List.map (set (fun product -> product.Number <- Some ("SB" + product.Number.Value)))
// save to inRiver
|> List.map pim.Product.save
```

The `pim.Product.getByNumber` returns `Result<'T,'TError>` discriminated union, which means that the result can be `Ok product` or `Error exn`. If we rather want to throw an exception when error occurs we can like done here, join this function with `Result.get` which returns the product or fails.

The syntax of setting a new value to product is a bit weird because inRiver allow you to set each property to either a value or null. This means that each of our properties are `option<'a>`. They can either have `Some value` or be `None`. Of course, if you try to set a mandatory property to `None` you will get an exception.
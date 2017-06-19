# Configuration Options for inQuiry

Configuration options applies at two different times. They can apply in compile-time when the type provider is generating the strong types, or they can apply in runtime when the code is running. First comes the configuration options that work as parameters to the type provider.

```fsharp
type pim = inRiverProvider<"http://localhost:8080", "pimuser1", "pimuser1">
```

These connection parameters to the type provider are

* Host
* User name
* Password

The connection details are only used in compile time and are not compiled into the assembly. For your library to connect to the inRiver server in runtime you'll need a separate set of connection details in the appSettings of your application.

```xml
<add key="inQuiry:inRiverHost" value="http://localhost:8080"/>
<add key="inQuiry:inRiverUserName" value="pimuser1"/>
<add key="inQuiry:inRiverPassword" value="pimuser1"/>
```

This might seem strange at first having two sets of connection details, but makes sense when you start thinking about it. When you instansiate the `inRiverProvider` you will most probably generate your types from a development environment. But when you run your compiled program you want to configure it to run against test, stage and production environments.

## AppSettings

Here are the different application settings that you can use to change the behavior of inQuiry in compile-time and run-time.

| Key | Type | Example | Required | Compile-time | Run-time | Comment |
| --- | ---- | ------- | -------- | ------------ | -------- | ------- |
| inQuiry:inRiverHost | string | http://localhost:8080 | yes | no | yes | |
| inQuiry:inRiverUserName | string | pimuser1 | yes | no | yes | |
| inQuiry:inRiverPassword | string | pimpass1 | yes | no | yes | |
| inQuiry:fieldNamingConvention | bool | true | no | yes | no | The convention for naming fields is to prefix each field with entity name. If this configuration value is set to true the entity name will be omitted when generating properties and method/constructor parameters. If this configuration value is  set to false, all property names and method/constructor parameters will keep the entity name as prefix. Default value is true. |
| inQuiry:deleteOrphanedFiles | bool | true | no | no | yes | Controls if orphaned files should be deleted. This requires that you don't do weird things in your entity model like referencing same file from two different entities. Default value is false. |
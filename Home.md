The API
===
Builders have been created to help you create the workflows to use EnvCrypt's functionality. They have been created with customisation in mind (`.With...()`), but are constructed with default depedencies. When you want to run the workflow you must to call `Build()` before you call `Run()`. Examples of workflows are `GenerateKeyWorkflow`, and `AddPlainTextEntryWorkflow`.

Static factories have been created to make it easier for you to construct simple objects. For example, `LoadKeyFromXmlFileFactory` (load the XML key into memory), and `DatFromXmlFileFactory` (load the XML DAT into memory).

An example of creating a new AES key where the XML output is sent to the custom class `ToConsoleTextWriter`.

```csharp
new GenerateRsaKeyBuilder()
    .WithKeyPersister(AsymmetricKeyFilePersisterFactory.GetRsaKeyPersister(new ToConsoleTextWriter()))
    .Build()
    .Run(rsaKeyPersisterOpts);
```

Alternatively the key can be saved to file, which is the default. The below shows how you can leave the creation of the `RsaKeyPersister` to the Builder.

```csharp
new GenerateRsaKeyBuilder()
    .Build()
    .Run(rsaKeyPersisterOpts);
```
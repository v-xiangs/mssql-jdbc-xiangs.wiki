As of v6.3.0-preview, the azure-keyvault dependency is updated to version 1.0.0. However, the new version is not compatible with the previous version, therefore breaks the existing implementation in the driver. The new implementation in the driver requires API change which in turn breaks client programs that use Azure Key Vault feature.

Previously, in order to construct `SQLServerColumnEncryptionAzureKeyVaultProvider` object, client code needs to construct a `SQLServerKeyVaultAuthenticationCallback` object first by implementing `SQLServerKeyVaultAuthenticationCallback` interface (with `clientID` and `clientKey`) and also provide an `ExecutorService` object. By doing so, user needs to handle `SQLServerKeyVaultAuthenticationCallback` interface and take care of the `ExecutorService` object (e.g. shutdown) by themselves.

Now, with the latest version of AKV, user can create `SQLServerColumnEncryptionAzureKeyVaultProvider` object directly with `clientID` and `clientKey`. Without implementing interface or providing `ExecutorService`, it reduces complexity on user side.

***For example:***
```
SQLServerColumnEncryptionAzureKeyVaultProvider akvProvider = new SQLServerColumnEncryptionAzureKeyVaultProvider(clientID, clientKey);
```


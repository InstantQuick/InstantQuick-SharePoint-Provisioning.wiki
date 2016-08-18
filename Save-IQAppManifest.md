# Save-IQAppManifest
    
## SYNOPSIS
Saves an [IQAppProvisioningBaseClasses.Provisioning.AppManifestBase] instance as serialized JSON to disk or to Azure storage.
    
## SYNTAX
~~~
Save-IQAppManifest [[-AppManifest] <AppManifestBase>] [<CommonParameters>]
~~~
    
## DESCRIPTION
Save-IQAppManifest uses the StorageType property to determine how to save the manifest.
    
Valid values are defined by the [IQAppProvisioningBaseClasses.Provisioning.StorageTypes] enum and are [IQAppProvisioningBaseClasses.Provisioning.StorageTypes]::FileSystem (1) and [IQAppProvisioningBaseClasses.Provisioning.StorageTypes]::AzureStorage (2).
    
If the value is FileSystem (1) you must set the AppManifestBase.BaseFilePath property to a valid path prior to using this command.
    
If the value is AzureStorage (2) you must call the AppManifestBase.SetAzureStorageInfo method prior to using this command. 
    
The generated file will be named manifest.json. If a manifest.json already exists at the specified location it will be overwritten.
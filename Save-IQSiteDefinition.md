# Save-IQSiteDefinition
    
## SYNOPSIS
Saves an [IQAppProvisioningBaseClasses.Provisioning.SiteDefinition] instance as serialized JSON to disk or to Azure storage.
    
    
## SYNTAX
~~~
Save-IQSiteDefinition [[-SiteDefinition] <SiteDefinition>] [<CommonParameters>]
~~~    
    
## DESCRIPTION
Save-IQSiteDefinition uses the StorageType property to determine how to save the manifest.
    
Valid values are defined by the [IQAppProvisioningBaseClasses.Provisioning.StorageTypes] enum and are [IQAppProvisioningBaseClasses.Provisioning.StorageTypes]::FileSystem (1) and [IQAppProvisioningBaseClasses.Provisioning.StorageTypes]::AzureStorage (2).
    
If the value is FileSystem (1) you must set the SiteDefinition.BaseFilePath property to a valid path prior to using this command.
    
If the value is AzureStorage (2) you must call the SiteDefinition.SetAzureStorageInfo method prior to using this command. 
    
The generated file will be named sitedefinition.json. If a sitedefinition.json already exists at the specified location it will be overwritten.
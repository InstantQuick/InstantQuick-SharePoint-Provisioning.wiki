#Install-IQAppManifest

## SYNOPSIS
Provisions items in a SharePoint site based on the contents of the manifest and any associated files.
    
    
## SYNTAX
~~~
Install-IQAppManifest [-ClientContext] <ClientContext> [-Web] <Web> [-AbsoluteJSONPath <String>] [-AppManifest <AppManifestBase>] [-VerboseNotify]
~~~
    
## DESCRIPTION
Provisions items in a SharePoint site based on the contents of the manifest and any associated files. 
   
The manifest can either be provided using an existing instance of IQAppProvisioningBaseClasses.Provisioning.AppManifestBase or be read from a file. 
    
If provisioning from Azure Storage, you must first load the manifest using the New-IQAppManifest command.
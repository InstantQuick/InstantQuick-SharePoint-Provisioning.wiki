# New-IQAppManifest

## NAME
New-IQAppManifest
    
# SYNOPSIS
Creates an instance of an AppManifestBase object from scratch or from JSON
   
    
## SYNTAX
New-IQAppManifest [[-JSON] <String>] [[-JSONFilePath] <String>] [[-PreserveBaseFilePath] <Boolean>] [[-StorageAccount] <String>] [[-AccountKey] <String>] [[-Container] <String>] [<CommonParameters>]
    
    
## DESCRIPTION
New-IQAppManifest returns an object of type IQAppProvisioningBaseClasses.Provisioning.AppManifestBase as a new object or from JSON.
    
The JSON can be in the form of a string or a file located in a file system volume or Azure Storage.
    
If the file is located in Azure storage, it must be named manifest.json.
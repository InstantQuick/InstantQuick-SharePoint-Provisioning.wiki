# Install-IQSiteDefinition
    
## SYNOPSIS
Configures a pre-existing SharePoint site, provisions zero or more manifests, and creates zero or more subsites also with optional manifests.
    
    
## SYNTAX
~~~
Install-IQSiteDefinition [-ClientContext] <ClientContext> [-Web] <Web> [[-AbsoluteJSONPath] <String>] [-SiteDefinition <SiteDefinition>] [-VerboseNotify] [<CommonParameters>]
~~~    
    
## DESCRIPTION
Configures a pre-existing SharePoint site, provisions zero or more manifests, and creates zero or more subsites also with optional manifests.
    
The site definition can either be provided using an existing instance of IQAppProvisioningBaseClasses.Provisioning.SiteDefinition or be read from a file. 
    
If provisioning from Azure Storage, you must first load the site definition using the New-IQSiteDefinition command.
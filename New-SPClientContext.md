# New-SPClientContext

## NAME

New-SPClientContext
    
## SYNOPSIS
Connects to SharePoint 2013, SharePoint 2016, or SharePoint Online and returns a new Microsoft.SharePoint.Client.ClientContext instance.
    
    
## SYNTAX
~~~
New-SPClientContext [-SiteURL] <String> \[\[-Online]] [-UserName] <String> [-Password] <String>
~~~    
    
## DESCRIPTION
Connects to SharePoint 2013, SharePoint 2016, or SharePoint Online and returns a new Microsoft.SharePoint.Client.ClientContext instance. The new ClientContext will contain fully loaded Site and Web properties.
    
Most operations in this provisioning module require an Microsoft.SharePoint.Client.ClientContext instance and those that do assume the Site and Web properties are loaded and available.
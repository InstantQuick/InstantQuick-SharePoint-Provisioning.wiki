# Get-NavigationCreator
    
## SYNOPSIS
Reads the top or left navigation nodes from a SharePoint site or web and optionally adds them to a manifest.
    
    
## SYNTAX
~~~
Get-NavigationCreator [-ClientContext] <ClientContext> [-Web <Web>] [-NavigationCollection <String>] [-AppManifest <AppManifestBase>] [-VerboseNotify] [<CommonParameters>]
~~~    
    
## DESCRIPTION
Reads the top or left navigation nodes from a SharePoint site or web and optionally adds them to a manifest.

Valid values for NavigationCollection are 'Top' and 'Left'.
    
For more detail about the operation as it executes, include the -VerboseNotify switch.
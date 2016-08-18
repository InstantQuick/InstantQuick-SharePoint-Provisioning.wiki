# Get-RemoteEventReceiverCreators
    
## SYNOPSIS
Reads the RemoteEventReceivers from a SharePoint site or web and optionally adds them to a manifest.
    
    
## SYNTAX
~~~
Get-RemoteEventReceiverCreators [-ClientContext] <ClientContext> [-Web <Web>] [-AppManifest <AppManifestBase>] [-VerboseNotify] [<CommonParameters>]
~~~    
    
## DESCRIPTION
Reads the RemoteEventReceivers from a SharePoint site or web and optionally adds them to a manifest. 
    
**Note that remote event receivers associated with a list are included when you use the Get-ListCreator command.**
    
For more detail about the operation as it executes, include the -VerboseNotify switch.
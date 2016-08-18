# Get-LookAndFeelCreator
    
## SYNOPSIS
Reads the branding information from a SharePoint site or web and optionally adds it to a manifest.
    
    
## SYNTAX
~~~
Get-LookAndFeelCreator [-ClientContext] <ClientContext> [-Web <Web>] [-AppManifest <AppManifestBase>] [-VerboseNotify] [<CommonParameters>]
~~~    
    
## DESCRIPTION
Reads the branding information from a SharePoint site or web and optionally adds it to a manifest.
    
Values include :
* Site Title
* Site Logo Url
* AlternateCssUrl
* DefaultMasterPageUrl
* CustomMasterPageUrl
* The current composed look
    
**Note that this command does not read the actual files associated with these values. To include the files use the Get-FileCreatorAndFolders command for each file as necessary.**
    
For more detail about the operation as it executes, include the -VerboseNotify switch.
# Uninstall-IQAppManifest
    
## SYNOPSIS
Removes items from a SharePoint site based on the contents of the manifest.
    
    
## SYNTAX
~~~
Uninstall-IQAppManifest [-ClientContext] <ClientContext> [-Web] <Web> [[-AbsoluteJSONPath] <String>] [-AppManifest <AppManifestBase>] [-VerboseNotify] [-Force] [<CommonParameters>]
~~~    
    
## DESCRIPTION
Removes items from a SharePoint site based on the contents of the manifest.
    
**Note that this operation is destructive and should be used with extreme caution.**
    
Files that are not part of a document library are only removed if the FileCreator.DeleteOnCleanup property is set to true.
    
All content in lists or libraries included in the manifest is deleted.
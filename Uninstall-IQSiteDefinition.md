# Uninstall-IQSiteDefinition
    
## SYNOPSIS
Removes items including subsites from a SharePoint site based on the contents of the site definition.
    
    
## SYNTAX
~~~
Uninstall-IQSiteDefinition [-ClientContext] <ClientContext> [-Web] <Web> [[-AbsoluteJSONPath] <String>] [-SiteDefinition <SiteDefinition>] [-VerboseNotify] [-Force] [<CommonParameters>]
~~~    
    
## DESCRIPTION
Removes items including subsites from a SharePoint site based on the contents of the site definition.
    
**Note that this operation is destructive and should be used with extreme caution.**
    
Files that are not part of a document library or sub-site are only removed if the FileCreator.DeleteOnCleanup property is set to true.
    
All content in lists, libraries, and sub-sites included in the site definition is deleted.
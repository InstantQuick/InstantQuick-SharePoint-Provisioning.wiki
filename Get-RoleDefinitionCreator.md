# Get-RoleDefinitionCreator
    
## SYNOPSIS
Reads a RoleDefinition (aka Permission Level) from a SharePoint site and optionally adds it to a manifest.
    
    
## SYNTAX
~~~
Get-RoleDefinitionCreator [-ClientContext] <ClientContext> [-Web] <Web> [-RoleDefinitionName] <String> [-AppManifest <AppManifestBase>] [-VerboseNotify] [<CommonParameters>]
~~~    
    
## DESCRIPTION
Reads a RoleDefinition (aka Permission Level) from a SharePoint site and optionally adds it to a manifest. For more detail about the operation as it executes, include the -VerboseNotify switch.
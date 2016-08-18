## Overview 

The Angular and Bootstrap sample was created as a sample. You can read more about it [here](http://www.instantquick.com/index.php/iqparts-design-isolating-angularjs-and-bootstrap). 

The package demonstrates provisioning of:
* Lists
* Including files from libraries using WebCreatorBuilder options
* Web Parts

It is possible to recreate the package if you have access to a site where this package is installed by using individual [[Creator Builders]] and identifying the specific elements to include in the package. On the other hand it is much easier to use the [[Get-WebCreator]] cmdlet to create a package by comparing a site that has customizations to a clean site without any customizations and then supplement the result by fetching the individual files needed with [[Get-FileCreatorAndFolders]].   

To use this you will need access to a SharePoint 2013, SharePoint Online, or SharePoint 2016 tenant where you have the ability to create site collections.
To follow all of the steps in this article you will need three seperate **site collections**.

**(1)** A new Team site with no content or customizations that we will call the **base** site.

**(2)** A new Team site with no content or customizations that we will call the **source** site.

**(3)** A new Team site with no content or customizations that we will call the **target** site.

**(4)** A directory where your package and related files are stored  

## Deploy the Sample to the Source Site
**(1)** Download the package from here: [Angular and Bootstrap Parts](https://github.com/InstantQuick/InstantQuick-SharePoint-Provisioning/raw/master/SamplePackages/AngularBootstrapParts.zip) and extract the files. 

**(2)** Next open PowerShell ISE and enter the following script (substituting your own values where required):

**Note: Include the -Online switch for New-SPClientContext in all samples below if you are using SharePoint Online**

~~~
$man = New-IQAppManifest -JSONFilePath "[PathToTheSamplePackageFolder]\manifest.json"

$user = "[USERNAME]"
$password = "[PASSWORD]"
$source = "[URL_TO_SOURCE_SITE]"

$ctx = New-SPClientContext -SiteURL $source -UserName $user -Password $password

Install-IQAppManifest -ClientContext $ctx -Web $ctx.Web -AppManifest $man -VerboseNotify
~~~ 

**(3)** Run the script
As the Install-IQAppManifest runs, you will see detailed output that tells you what is happening. When it finishes, open your site and have a look!

## Create a New Package from the Source Site
**(1)** Return to PowerShell ISE and enter the following (substituting your own values where required):

**Note: Include the -Online switch for New-SPClientContext in all samples below if you are using SharePoint Online**
~~~
$user = "[USERNAME]"
$password = "[PASSWORD]"

$source = "[URL_TO_SOURCE_SITE]"
$base = "[URL_TO_BASE_SITE]"

$man = New-IQAppManifest
$man.BaseFilePath = "[OUTPUT_PATH]"
$man.ManifestName = "AngularJS and Bootstrap Web Parts"
$man.Description = "Provisioning sample packages for configurable Web Parts based on AngularJS and Bootstrap"
Save-IQAppManifest $man

$ctxSource = New-SPClientContext -SiteURL $source -UserName $username -Password $password
$ctxBase = New-SPClientContext -SiteURL $base -UserName $username -Password $password

$options = New-Object IQAppManifestBuilders.WebCreatorBuilderOptions
$options.IncludeNavigation = $false
$options.IncludeRemoteEventReceivers = $false
$options.IncludeSiteCustomActions = $false
$options.IncludeWebCustomActions = $false
$options.IncludeLookAndFeel = $false
$options.IncludeFilesFromTheseLibraries.Add("AngularJS and Bootstrap Web Parts Documentation")
$options.IncludeFilesFromTheseLibraries.Add("IQAppCore")
$options.IncludeFilesFromTheseLibraries.Add("Site Assets")

Get-WebCreator $ctxSource $ctxBase -AppManifest $man -Options $options -VerboseNotify 

Get-FileCreatorAndFolders -ClientContext $ctxSource -Web $ctxSource.Web -FileWebRelativeUrl "/_catalogs/wp/AngularJS IQApp Container Content Editor.dwp" -AppManifest $man -VerboseNotify
Get-FileCreatorAndFolders -ClientContext $ctxSource -Web $ctxSource.Web -FileWebRelativeUrl "/_catalogs/wp/AngularJS IQApp Container Page Viewer.dwp" -AppManifest $man -VerboseNotify

Save-IQAppManifest $man
~~~

**(2)** Run the script and examine the output as it runs - it should find a few fields, content types, and lists.

**(3)** Navigate to [OUTPUT_PATH] and examine its contents including the contents of manifest.json.

**Tip: You can view the formatted output in PowerShell using** 
~~~
ConvertTo-Json -InputObject $man -Depth 6
~~~
**or send it to the clipboard as follows**
~~~
ConvertTo-Json -InputObject $man -Depth 6 | clip
~~~

## Test the New Package
**(1)** Return to PowerShell ISE and enter the following (substituting your own values where required):

**Note: Include the -Online switch for New-SPClientContext in all samples below if you are using SharePoint Online**
~~~
$user = "[USERNAME]"
$password = "[PASSWORD]"
$target = "[URL_TO_TARGET_SITE]"

$man = New-IQAppManifest -JSONFilePath "[OUTPUT_PATH]\manifest.json"

$ctxTarget = New-SPClientContext -SiteURL $target -UserName $user -Password $password

Install-IQAppManifest -ClientContext $ctxTarget -Web $ctxTarget.Web -AppManifest $man -VerboseNotify
~~~

**(2)** Run the script and examine the output as it runs.

**(3)** Navigate to [URL_TO_TARGET_SITE] and see that it matches the source site.
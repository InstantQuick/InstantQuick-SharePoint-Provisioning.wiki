# Getting Started with InstantQuick SharePoint Provisioning
This repository contains an installer for a PowerShell module located here: **[Setup]**(https://github.com/InstantQuick/InstantQuick-SharePoint-Provisioning/raw/master/Installer/1.0.0.0/IQPowerShellProvisioning.msi).  

The module consists of a PowerShell module file with the extension .psm1 that is installed to **%Program Files%)\SharePointProvisioning\IQAppProvisioningModule** and a set of .NET assemblies that are installed to **%Program Files%\SharePointProvisioning\IQAppProvisioningModule\Assemblies**. When you run the installer, it will add the module to your PowerShell modules so that the module will load automatically when you launch PowerShell or PowerShell ISE. 

To verify your installation, open PowerShell or PowerShell ISE, and see if you can execute the New-IQAppManifest cmdlet.

[[images/verifyinstall.png]] 






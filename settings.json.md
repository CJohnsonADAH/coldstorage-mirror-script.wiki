The **settings.json** file provides configurable settings for the `coldstorage.ps1` PowerShell script. It is a plain text file with data encoded in the [JSON] data interchange format. You can review settings by viewing the contents of this file, or with the [`coldstorage settings`][coldstorage-settings] command.

Settings in this file provide locations for external programs that the `coldstorage` script relies on to perform particular tasks, Internet addresses for important resources (like the ADPNet drop server), and descriptive data about the digital preservation repositories that the script manages.

Global default values for `coldstorage.ps1` settings are stored in `settings.json`. These default values **MAY** be overridden by alternate values in a file named `settings-MACHINE.json`, where **MACHINE** is the computer name for the workstation where the script is being run.

### Example ###

For instance, script settings for the machine `ADAH-CJOHNSON20` are stored in `settings.json` and (possibly) `settings-ADAH-CJOHNSON20.json`. Any settings in the `settings-ADAH-CJOHNSON20.json` file override the defaults set in the `settings.json` file; here, the settings for executable locations are used to override the default locations (on ADAHColdStorage's network share drive) with local file-system locations for the same commands (installed on the workstation's hard drive).

~~~
PS U:\> Get-Content U:\Scripts\coldstorage-mirror-script\settings.json
{
        "BagIt": "//ADAHColdStorage/Share/Scripts/bagit",
        "ClamAV": "//ADAHColdStorage/Share/Binaries/clamav-0.102.4-win-x64-portable",
        "7za": "//ADAHColdStorage/Share/Binaries/7z-1900/x64",
        "Python": "//ADAHColdStorage/Share/Binaries/WinPython64/python-3.9.0rc1.amd64",
        "AWS": "//ADAHColdStorage/Share/Binaries/AWS-CLI",
        "Institution": "Alabama Department of Archives and History",
        "Drop-Server-SFTP": "adah@drop.adpn.org",
        "Drop-Server-URL": "http://drop.adpn.org/drop-server/adah/drop_au_content_in_here/",
        "ADPNet-Node": "ADAH",
        "ADPNet-Plugin-Jar": "http://configuration.adpn.org/overhead/takeover/plugins/AuburnDirectoryPlugin.jar",
        "ADPNet-Plugin-Package": "sftp://adpnadah.alabama.gov/cache0/adpnet-plugins/",
        "ADPNet-Plugin-Cache": "//ADAHColdStorage/Share/ADPNet-Plugins",
        "Lockss-Box-SFTP": "adahcoldstorage@adpnadah.alabama.gov",
        "AU-Titles": {
                "Digitization-Masters": {
                        "./Q_numbers/Master/Q*": "Q-Numbers Masters: {0}//[^A-Za-z0-9]+/-/",
                        "./Q_numbers/Altered/Q*": "Q-Numbers Altered: {0}//[^A-Za-z0-9]+/-/"
                }
        }
}

PS U:\> Get-Content U:\Scripts\coldstorage-mirror-script\settings-ADAH-CJOHNSON20.json
{
    "BagIt":  "~/OneDrive - Alabama OIT/bin/bagit",
    "ClamAV":  "~/OneDrive - Alabama OIT/clamav-0.102.3-win-x64-portable",
    "7za": "~/OneDrive - Alabama OIT/bin/7z-1900/x64",
    "Python": "~/OneDrive - Alabama OIT/bin/WPy64-3910/python-3.9.1.amd64",
    "AWS": "C:/Program Files/Amazon/AWSCLIV2",
    "Drop-Server-Proxy": "http://localhost:1080/",
    "Drop-Server-Tunnel": "localhost:1080 | charlesw.johnson@adpnadah.alabama.gov,localhost:80",
    "SSH-ID": {
        "charlesw.johnson@adpnadah.alabama.gov": "~/OneDrive - Alabama OIT/Identity/.ssh/id_rsa"
    }
}
~~~

### See Also ###

* [`coldstorage settings`](coldstorage-settings) command
* [JSON] (JavaScript Object Notation) data interchange format

[JSON]: https://en.wikipedia.org/wiki/JSON

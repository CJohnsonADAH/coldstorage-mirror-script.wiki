Use the **`coldstorage settings`** command to retrieve the value of one or more configuration settings in the [`settings.json`][settings.json] file.

### Usage ###

    coldstorage.ps1 settings
    coldstorage.ps1 settings [NAME]

Without parameters, `coldstorage settings` displays all settings in the script's configuration files, presented as key-value pairs. When provided with parameter **NAME**, `coldstorage settings` displays the value of the setting named **NAME**.

### Examples ###

~~~
PS W:\> & coldstorage settings

Drop-Server-URL       : http://drop.adpn.org/drop-server/adah/drop_au_content_in_here/
ADPNet-Node           : ADAH
ADPNet-Plugin-Package : sftp://adpnadah.alabama.gov/cache0/adpnet-plugins/
Lockss-Box-SFTP       : adahcoldstorage@adpnadah.alabama.gov
7za                   : ~/OneDrive - Alabama OIT/bin/7z-1900/x64
ADPNet-Plugin-Jar     : http://configuration.adpn.org/overhead/takeover/plugins/AuburnDirectoryPlugin.jar
AWS                   : C:/Program Files/Amazon/AWSCLIV2
AU-Titles             : @{Digitization-Masters=}
Python                : ~/OneDrive - Alabama OIT/bin/WPy64-3910/python-3.9.1.amd64
Drop-Server-SFTP      : adah@drop.adpn.org
SSH-ID                : @{charlesw.johnson@adpnadah.alabama.gov=~/OneDrive - Alabama OIT/Identity/.ssh/id_rsa}
Institution           : Alabama Department of Archives and History
ClamAV                : ~/OneDrive - Alabama OIT/clamav-0.102.3-win-x64-portable
Drop-Server-Tunnel    : localhost:1080 | charlesw.johnson@adpnadah.alabama.gov,localhost:80
ADPNet-Plugin-Cache   : //ADAHColdStorage/Share/ADPNet-Plugins
BagIt                 : ~/OneDrive - Alabama OIT/bin/bagit
Drop-Server-Proxy     : http://localhost:1080/

PS W:\> & coldstorage settings "Institution"
Alabama Department of Archives and History
~~~

### See Also ###
* [settings.json]

[settings.json]: settings.json

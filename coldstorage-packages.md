Use the **`coldstorage packages`** command to report back information about the status, packaging and extent of [preservation packages] within a Cold Storage server [Repository].

You can use optional switches to determine whether or not the command checks for [zipped preservation packages], and whether or not it issues requests to determine which packages have or have not been transmitted to [AWS Cloud Storage]. You can use command-line switches to determine whether data is reported back in the form of human-readable plain text, PowerShell Objects suitable for the [pipeline], or machine-readable data laid out in [CSV] format, which can be imported into a database or spreadsheet for further analysis and reporting.

### Usage ###

~~~
coldstorage.ps1 packages -Items PATH1 [PATH2]... [-Unbagged] [-Zipped|-Unzipped] [-InCloud|-NotInCloud] [-Report] [-FullName] [-PassThru] [-Output CSV|JSON|...]
~~~

[AWS Cloud Storage]: aws-cloud-storage
[AWS]: aws-cloud-storage
[zipped preservation packages]: zipped-preservation-package
[preservation packages]: preservation-packages
[Repository]: repository
[pipeline]: pipeline
[CSV]: CSV

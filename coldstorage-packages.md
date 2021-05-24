Use the **`coldstorage packages`** command to report back information about the status, packaging and extent of [preservation packages] within a Cold Storage server [Repository].

You can use optional switches to determine whether or not the command checks for [zipped preservation packages], and whether or not it issues requests to determine which packages have or have not been transmitted to [AWS Cloud Storage]. You can use command-line switches to determine whether data is reported back in the form of human-readable plain text, PowerShell Objects suitable for the [pipeline], or machine-readable data laid out in [CSV] or [JSON] format, which can be imported into a database or spreadsheet for further analysis and reporting.

### Usage ###

~~~
coldstorage.ps1 packages -Items PATH1 [PATH2]... [-Recurse] [-Unbagged] [-Zipped|-Unzipped] [-InCloud|-NotInCloud] [-Report|-FullName|-PassThru] [-Output CSV|JSON|...]
~~~

### Options ###

* **`-Recurse`**: If you use the optional `-Recurse` flag, `coldstorage packages` will return all packages anywhere in the specified directories *and in any of their child directories*. If you omit the flag, it will return only packages located directly within the specified directories, without descending further down into the directory tree.

* **`-Zipped`**: Return information on *whether or not* packages have been zipped into [zipped preservation packages].

* **`-InCloud`**: Send requests to retrieve information on *whether or not* zipped packages have been transmitted into [AWS cloud storage](aws-cloud-storage).

* **`-Report`**: Return the list of packages in a report with additional information about packaging, preservation status, and extent of the digital content within the package. The format of this report can be configured using the `-Output` switch.

* **`-FullName`**: Return a list of plain-text, fully-qualified file system paths for all packages matching the requested criteria.

* **`-PassThru`**: Return a list of PowerShell Objects with file-system path information and preservation packaging information bundled in, suitable for piping to commands like [`coldstorage zip`](coldstorage-zip) or [`coldstorage to cloud`](coldstorage-to-cloud).

* **`-Output`**: Set the format for the output of `-Report`. By default, `-Report` displays information about packages in a plain-text, human readable format, with one package per line. `-Output CSV` formats the information into a CSV data table suitable for import into a spreadsheet or database. `-Output JSON` formats the information into a JSON-formatted array of hashtables, suitable for processing by JSON-aware tools.

* **`-Unbagged`**: Filter the list of packages returned to include only packages that have *not* yet been bagged into [bagged packages]. (This may be useful to provide a list of action items to process with [`coldstorage bag`](coldstorage-bag).)

* **`-Unzipped`**: Filter the list of packages returned to include only packages that have *not* yet been zipped into [zipped preservation packages]. (This may be useful to provide a list of action items to process with [`coldstorage zip`](coldstorage-zip).)

* **`-NotInCloud`**: Filter the list of packages returned to include only those packages that have *not* yet been transmitted to [AWS cloud storage](aws-cloud-storage). (This may be useful to provide a list of action items to process with [`coldstorage to cloud`](coldstorage-to-cloud).)

[bagged packages]: bagged-packaes
[AWS Cloud Storage]: aws-cloud-storage
[AWS]: aws-cloud-storage
[zipped preservation packages]: zipped-preservation-package
[preservation packages]: preservation-packages
[Repository]: repository
[pipeline]: pipeline
[CSV]: CSV
[JSON]: JSON

### Examples ###

Plain-text report:

~~~
PS C:\> & coldstorage packages -Items \\ADAHColdStorage\Digitization\Masters\AMG\Negatives\Master\Birmingham_News\BN0000001_BN0000500 -Recurse -Report
.\BN0000023_01.tif (BAGGED), 1 file, 28.17 MiB # bag: .\BN0000023_01_tif_bagged_20210511150559
.\BN0000075_01.tif (BAGGED), 1 file, 26.58 MiB # bag: .\BN0000075_01_tif_bagged_20210511151438
.\BN0000075_02.tif (BAGGED), 1 file, 26.47 MiB # bag: .\BN0000075_02_tif_bagged_20210511151503
.\BN0000075_03.tif (BAGGED), 1 file, 26.47 MiB # bag: .\BN0000075_03_tif_bagged_20210511151529
[...]
~~~

CSV data table:

~~~
PS C:\> & coldstorage packages -Items \\ADAHColdStorage\Digitization\Masters\AMG\Negatives\Master\Birmingham_News\BN0000001_BN0000500  -Recurse -Report -Output CSV
"Date","Name","Bag","Bagged","Files","Contents","Bytes","Size","Context"
"05-24-2021",".\BN0000023_01.tif","BAGGED","1","1","1 file","29536524","28.17 MiB","\\ADAHColdStorage\Digitization\Masters\AMG\Negatives\Master\Birmingham_News\BN0000001_BN0000500"
"05-24-2021",".\BN0000075_01.tif","BAGGED","1","1","1 file","27869414","26.58 MiB","\\ADAHColdStorage\Digitization\Masters\AMG\Negatives\Master\Birmingham_News\BN0000001_BN0000500"
"05-24-2021",".\BN0000075_02.tif","BAGGED","1","1","1 file","27753192","26.47 MiB","\\ADAHColdStorage\Digitization\Masters\AMG\Negatives\Master\Birmingham_News\BN0000001_BN0000500"
"05-24-2021",".\BN0000075_03.tif","BAGGED","1","1","1 file","27753192","26.47 MiB","\\ADAHColdStorage\Digitization\Masters\AMG\Negatives\Master\Birmingham_News\BN0000001_BN0000500"
[...]
~~~

### Dependencies ###
The `coldstorage packages -InCloud` and `coldstorage packages -NotInCloud` modes rely on the `aws` CLI tool. The `AWS` setting in [`settings.json`](settings.json) specifies the directory location of the `aws` CLI executable:

~~~
{
// ...
"AWS": "//ADAHColdStorage/Share/Binaries/AWS-CLI",
// ...
}
~~~

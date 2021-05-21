Use the **`coldstorage zip`** command to compress [bagged packages] into [zipped preservation packages].

### Usage ###

~~~
coldstorage.ps1 zip -Items PATH1 [PATH2]... [-NoScan] [-PassThru]
~~~

### Options ###

* **`-Bundle`**: If you use the optional `-Bundle` flag, `coldstorage bag` will [bundle](bundles) the contents of the target directories as a single [preservation package](preservation-packages) before processing them into [BagIt-formatted bagged packages][bagged packages].
* **`-PassThru`**: If you use the optional `-PassThru` flag, `coldstorage zip` will put output into the [pipeline] for each [zipped preservation package] that the command either creates or recognizes (if it was previously created). Packages in the [pipeline] can be piped to commands like [`coldstorage to cloud`](coldstorage-to-cloud)

#### Example: ####

~~~
coldstorage.ps1 zip -Items \\ADAHColdStorage\Digitization\Masters\Digitized_newspapers\Title\Wetumpka_Herald\2009_01_06
coldstorage.ps1 zip -Items \\ADAHColdStorage\Digitization\Masters\Digitized_newspapers\Title\Wetumpka_Herald\2009_01_06 -NoScan
coldstorage.ps1 zip -Items \\ADAHColdStorage\Digitization\Masters\Digitized_newspapers\Title\Wetumpka_Herald\2009_01_06 -PassThru | coldstorage.ps1 to cloud -Items
~~~

### Effects ###

1.    Each [bagged preservation package] will be validated using the [BagIt.py] command-line script to validate the content of the package payload against the [checksums] recorded in its manifest.

[checksums]: checksum

2.    The content and manifest of each [bagged preservation package] will be compressed into a ZIP-formatted archive file linked to the [zipped package], which will be stored in the nearest available `.coldstorage\ZIP` directory.

### Dependencies ###

The `coldstorage zip` command relies on the `7za` command-line tool from the 7-Zip software suite to compress the contents of [bagged packages] into a ZIP-formatted archive. The `7za` setting in [`settings.json`][settings.json] specifies the location of the `7za.exe` command-line executable.

    {
    // ...
    "7za": "//ADAHColdStorage/Share/Binaries/7z-1900/x64",
    // ...
    }

The `coldstorage zip` command also relies on the `bagit.py` command-line script and a Python scripting environment to run it. The `BagIt` setting in [`settings.json`][settings.json] specifies the location of the `bagit.py` script; the `Python` setting specifies the location of the Python executable:

    {
    // ...
    "BagIt": "//ADAHColdStorage/Share/Scripts/bagit",
    "Python": "//ADAHColdStorage/Share/Binaries/WinPython64/python-3.9.0rc1.amd64",
    // ...
    }

`bagit.py` is available through the [bagit-python open-source software package from the Library of Congress](https://github.com/LibraryOfCongress/bagit-python). Open-source Python interpreters are available from many sources; we currently use [WinPython](https://winpython.github.io/).


[pipeline]: pipeline
[preservation packages]: preservation-packages
[bagged packages]: bagged-packages
[bagged preservation package]: bagged-packages
[loose file]: loose-file
[bundled directory]: bundles
[hardlinks]: hardlinks
[settings.json]: settings.json
[BagIt format]: https://en.wikipedia.org/wiki/BagIt
[BagIt.py]: bagit.py
[zipped package]: zipped-preservation-package

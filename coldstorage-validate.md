Use the **`coldstorage validate`** command to perform a file integrity check on a [preservation package] or [zipped bag].

### Usage ###

~~~
coldstorage.ps1 validate [-Items|-Repository] LOCATION1 [LOCATION2]... [-Report] [-PassThru] [-Verbose]
~~~

### Options ###

* **`-Report`**: If you use the optional `-Report` flag, `coldstorage validate` will include a summary report at the end of the validation indicating how many packages were checked, and how many passed validation.
* **`-PassThru`**: If you use the optional `-PassThru` flag, `coldstorage validate` will put output into the [pipeline] for each [bagged preservation package] or [zipped bag] that passes validation. Packages in the pipeline will include new Members `.CSItemValidated` and `.CSItemValidationMethod` indicating the validation test that the item passed.

### Dependencies ###

The `coldstorage validate` command relies on the `bagit.py` command-line script and a Python scripting environment to run it. The `BagIt` setting in [`settings.json`][settings.json] specifies the location of the `bagit.py` script; the `Python` setting specifies the location of the Python executable:

    {
    // ...
    "BagIt": "//ADAHColdStorage/Share/Scripts/bagit",
    "Python": "//ADAHColdStorage/Share/Binaries/WinPython64/python-3.9.0rc1.amd64",
    // ...
    }

`bagit.py` is available through the [bagit-python open-source software package from the Library of Congress](https://github.com/LibraryOfCongress/bagit-python). Open-source Python interpreters are available from many sources; we currently use [WinPython](https://winpython.github.io/).

[preservation package]: preservation-packages
[zipped bag]: zipped-preservation-package
[pipeline]: pipeline
[preservation packages]: preservation-packages
[bagged packages]: bagged-packages
[bagged preservation package]: bagged-packages
[loose file]: loose-file
[bundled directory]: bundles
[hardlinks]: hardlinks
[settings.json]: settings.json
[BagIt format]: https://en.wikipedia.org/wiki/BagIt

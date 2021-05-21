Use the **`coldstorage bag`** command to enclose [preservation packages] into [bagged packages] using the [BagIt digital curation standard][BagIt format].

### Usage ###

~~~
coldstorage.ps1 bag [-Bundle] -Items PATH1 [PATH2]... [-PassThru]
~~~

### Options ###

* **`-Bundle`**: If you use the optional `-Bundle` flag, `coldstorage bag` will [bundle](bundles) the contents of the target directories as a single [preservation package](preservation-packages) before processing them into [BagIt-formatted bagged packages][bagged packages].
* **`-PassThru`**: If you use the optional `-PassThru` flag, `coldstorage bag` will put output into the [pipeline] for each [bagged preservation package] that the command either creates or recognizes (if it was previously created). Packages in the [pipeline] can be piped to commands like [`coldstorage zip`](coldstorage-zip)

#### Example: ####

~~~
coldstorage.ps1 bag -Items \\ADAHColdStorage\Digitization\Masters\Digitized_newspapers\Title\Wetumpka_Herald\2009_01_06
coldstorage.ps1 bag -Bundle -Items \\ADAHColdStorage\Digitization\Masters\Digitized_newspapers\Title\Wetumpka_Herald\2009_01_06
coldstorage.ps1 bag -Items \\ADAHColdStorage\Digitization\Masters\Digitized_newspapers\Title\Wetumpka_Herald\2009_01_06 -PassThru | coldstorage.ps1 zip -Items
~~~

### Effects ###

1.    The preservation package will be scanned for malware using the ClamAV scanning tool. 

2.    The preservation package will be enclosed within a [BagIt-formatted bagged package][bagged packages].
      
      *    If the item is a [bundled directory], the `coldstorage bag` script will reorganize the contents of the directory into the [BagIt format]. The current contents of the directory will be relocated for preservation into a subdirectory named `data` (the BagIt "payload" directory). The command will generate a set of meta-data files describing and providing digital checksums for the payload contents (the Bagit "manifest" files). These files will be placed within the original directory.
           
           For example, after being bagged, a bundled directory of Q-number Master files might look like this:
           
           ~~~
           \\ADAHColdStorage\Digitization\Masters\Q-numbers\Master\Q0000150001_Q0000150500m\
               bagit.txt
               baginfo.txt
               manifest-sha256.txt
               manifest-sha512.txt
               tagmanifest-sha256.txt
               tagmanifest-sha512.txt
               data\
                    Q0000150001.tif
                    Q0000150002.tif
               […]
           ~~~

      *    If the the item is a [loose file], the `coldstorage bag` script will create a counterpart directory, containing the loose file as its sole child item. This directory will then be enclosed within a BagIt-formatted bagged package. The original file will be made accessible both (1) from within the payload directory of the bagged package, and also (2) from its original location on the server file system, using file system [hardlinks].

           ~~~
           PS W:\> ( Get-ChildItem "\Digitization\Masters\ADAH_pubs\Newsletter\ADAH_newsletter_1983a_01*" ).FullName ; ( Get-ChildItem "\Digitization\Masters\ADAH_pubs\Newsletter\ADAH_newsletter_1983a_01_tif_bagged_20210216163200" -Recurse ).FullName
           
           W:\Digitization\Masters\ADAH_pubs\Newsletter\ADAH_newsletter_1983a_01.tif
           W:\Digitization\Masters\ADAH_pubs\Newsletter\ADAH_newsletter_1983a_01_tif_bagged_20210216163200
           W:\Digitization\Masters\ADAH_pubs\Newsletter\ADAH_newsletter_1983a_01_tif_bagged_20210216163200\data
           W:\Digitization\Masters\ADAH_pubs\Newsletter\ADAH_newsletter_1983a_01_tif_bagged_20210216163200\bag-info.txt
           W:\Digitization\Masters\ADAH_pubs\Newsletter\ADAH_newsletter_1983a_01_tif_bagged_20210216163200\bagit.txt
           W:\Digitization\Masters\ADAH_pubs\Newsletter\ADAH_newsletter_1983a_01_tif_bagged_20210216163200\manifest-sha256.txt
           W:\Digitization\Masters\ADAH_pubs\Newsletter\ADAH_newsletter_1983a_01_tif_bagged_20210216163200\manifest-sha512.txt
           W:\Digitization\Masters\ADAH_pubs\Newsletter\ADAH_newsletter_1983a_01_tif_bagged_20210216163200\tagmanifest-sha256.txt
           W:\Digitization\Masters\ADAH_pubs\Newsletter\ADAH_newsletter_1983a_01_tif_bagged_20210216163200\tagmanifest-sha512.txt
           W:\Digitization\Masters\ADAH_pubs\Newsletter\ADAH_newsletter_1983a_01_tif_bagged_20210216163200\data\ADAH_newsletter_1983a_01.tif
           ~~~

### Dependencies ###

The `coldstorage bag` command relies on the `bagit.py` command-line script and a Python scripting environment to run it. The `BagIt` setting in [`settings.json`][settings.json] specifies the location of the `bagit.py` script; the `Python` setting specifies the location of the Python executable:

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

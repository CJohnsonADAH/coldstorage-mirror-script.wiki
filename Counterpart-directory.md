When you [bag] and [zip] a [loose file] for preservation, `coldstorage.ps1` creates a **counterpart directory** that contains a reference copy of the preserved file together with [BagIt] preservation metadata. The script uses filesystem [hardlinks] to store the original and the reference copy without doubling the storage space required.

### Naming Convention ###
Counterpart directories follow a **common naming convention** based on the original copy's filename and a timestamp of when it was bagged:

* Counterpart directory names are based on the entire base file name of the [loose file], including the [file extension] but not including the directory that contains it.
* Non-alphanumeric characters in the base file name are converted to an underscore (`_`).
* A timestamp is added to the end of the counterpart directory name, with the tag `bagged` as a prefix. Format: `_bagged_YYYYMMDD`.

[file extension]: file-extension

Example: 

~~~
PS W:\Digitization\Masters\AMG\Negatives\Master\Birmingham_News\BN0000001_BN0000500> & coldstorage packages -Items .\BN0000023_01.tif -Report
.\BN0000023_01.tif (BAGGED), 1 file, 28.17 MiB # bag: .\BN0000023_01_tif_bagged_20210511150559
~~~

### Folder Contents ###

A counterpart directory contains a reference copy of the preserved file, together with [BagIt] preservation metadata. The `coldstorage.ps1` script uses filesystem [hardlinks] when you [bag] a [loose file] to create references to the same digital storage location from the original location and from the reference copy location, so that the counterpart directory can refer to the same digital content without doubling storage space requirements.

The contents of the counterpart directory follow the [BagIt] digital curation standard:

~~~
PS W:\Digitization\Masters\AMG\Negatives\Master\Birmingham_News\BN0000001_BN0000500> & coldstorage packages -Items .\BN0000023_01.tif -Report
.\BN0000023_01.tif (BAGGED), 1 file, 28.17 MiB # bag: .\BN0000023_01_tif_bagged_20210511150559

PS W:\Digitization\Masters\AMG\Negatives\Master\Birmingham_News\BN0000001_BN0000500> Dir .\BN0000023_01_tif_bagged_20210511150559 -Recurse


    Directory: W:\Digitization\Masters\AMG\Negatives\Master\Birmingham_News\BN0000001_BN0000500\BN0000023_01_tif_bagged_20210511150559


Mode                 LastWriteTime         Length Name                                                                                                                                                                                                                         
----                 -------------         ------ ----                                                                                                                                                                                                                         
d-----         5/11/2021   3:05 PM                data                                                                                                                                                                                                                         
-a----         5/11/2021   3:06 PM            141 bag-info.txt                                                                                                                                                                                                                 
-a----         5/11/2021   3:06 PM             55 bagit.txt                                                                                                                                                                                                                    
-a----         5/11/2021   3:06 PM             88 manifest-sha256.txt                                                                                                                                                                                                          
-a----         5/11/2021   3:06 PM            152 manifest-sha512.txt                                                                                                                                                                                                          
-a----         5/11/2021   3:06 PM            323 tagmanifest-sha256.txt                                                                                                                                                                                                       
-a----         5/11/2021   3:06 PM            579 tagmanifest-sha512.txt                                                                                                                                                                                                       


    Directory: W:\Digitization\Masters\AMG\Negatives\Master\Birmingham_News\BN0000001_BN0000500\BN0000023_01_tif_bagged_20210511150559\data


Mode                 LastWriteTime         Length Name                                                                                                                                                                                                                         
----                 -------------         ------ ----                                                                                                                                                                                                                         
-ar---         8/18/2020   8:36 AM       29536524 BN0000023_01.tif                                                                                                                                                                                                             
~~~

### See Also ###

* [Loose File](loose-file)
* [`coldstorage bag`](coldstorage-bag) command

[preservation packages]: preservation-packages
[Electronic Records Instances]: electronic-records-instances
[bag]: bagged-packages
[BagIt]: bagged-packages
[zip]: zipped-preservation-package
[counterpart directory]: counterpart-directory
[hardlinks]: hardlinks
[loose file]: loose-file

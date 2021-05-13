**Loose Files** are [preservation packages] of digital content on ADAH's Cold Storage server that are preserved separately as individual files, not [bundled together](bundles) with the other files in a directory. Digital content is packaged into loose files by default unless (a) it is placed within a directory that follows the naming convention for [Electronic Records Instances], or (b) the directory that contains it has been explicitly [bundled](bundles) by placing an `index.html` file within it.

[preservation packages]: preservation-packages
[Electronic Records Instances]: electronic-records-instances

### Preservation Package Bagging ###

When you [bag] and [zip] a loose file for preservation, `coldstorage.ps1` creates a [counterpart directory] that contains a reference copy of the preserved file together with [BagIt] preservation metadata. The script uses filesystem [hardlinks] to store the original and the reference copy without doubling the storage space required. Counterpart directories follow a common naming convention based on the original copy's filename and a timestamp of when it was bagged:

~~~
PS W:\Digitization\Masters\AMG\Negatives\Master\Birmingham_News\BN0000001_BN0000500> & U:\Scripts\coldstorage-mirror-script-development\coldstorage packages -Items .\BN0000023_01.tif -Report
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

[bag]: bagged-packages
[BagIt]: bagged-packages
[zip]: zipped-preservation-package
[counterpart directory]: counterpart-directory
[hardlinks]: hardlinks

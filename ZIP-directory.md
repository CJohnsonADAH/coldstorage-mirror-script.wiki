The **`ZIP` directory** stores the ZIP-formatted compressed archive files for [zipped preservation packages]. There is a single, shared `ZIP` directory for [Cold Storage Repositories][repository] that store all their [zipped preservation packages] in a single [AWS bucket](buckets). [Repositories][repository] that spread [zipped preservation packages] across several [AWS buckets](buckets) have several `ZIP` directories, one for each [bucket](buckets) location; each is stored within the [`.coldstorage` properties directory](.coldstorage) for that file-system location, along with the [`aws.json`](aws.json) file.

To make more efficient use of available storage space, `ZIP` folders **MAY** be linked to a location on a different disk volume from the [Cold Storage Repository][repository] that they are connected with, using a file-system [Junction].

### Typical Contents ###

Zero, one or many ZIP-formatted compressed archive files, each corresponding to a [zipped preservation package]. Each ZIP file has a unique name based on the [preservation package] it contains, the [Repository] it is preserved in, and the file-system location of the [preservation package] within its [Repository]. The filename also includes a timestamp marked with the prefix "_z" (the format is [YEAR][MONTH][DAY][HOUR][MINUTE][SECOND]) indicating when the compressed archive was created, and a checksum marked with the prefix "_md5_" (the format is a string of 32 hex digits in the range 0-9a-f), indicating the MD5 checksum for the binary data in the compressed archive.

### Example ###

~~~
PS W:\Digitization\Masters\Digitized_newspapers\Title\Wetumpka_Herald> Get-ChildItem .coldstorage\ZIP -Recurse


    Directory: W:\Digitization\Masters\Digitized_newspapers\Title\Wetumpka_Herald\.coldstorage\ZIP


Mode                 LastWriteTime         Length Name                                                                                                                                                      
----                 -------------         ------ ----                                                                                                                                                      
-a----         4/20/2021  10:48 AM      666458737 Digitization-Masters-Digitized-newspapers-Title-Wetumpka-Herald-2009_01_06_z20210420104814_md5_6cd524faf95b9e84c41e478c9e78f3c7.zip                       
-a----         4/20/2021  10:48 AM      749774158 Digitization-Masters-Digitized-newspapers-Title-Wetumpka-Herald-2009_07_12_z20210420104834_md5_d6fd03fe7c7ed103d27d40f7ec839749.zip                       
-a----         4/20/2021  10:48 AM      664629247 Digitization-Masters-Digitized-newspapers-Title-Wetumpka-Herald-2010_01_06_z20210420104854_md5_9bb502bf4b3f9199865634149500f17b.zip                       
-a----         4/20/2021  10:49 AM      660688916 Digitization-Masters-Digitized-newspapers-Title-Wetumpka-Herald-2010_07_12_z20210420104914_md5_01729ef4386a742be303a85b48d2eb54.zip                       
-a----         4/20/2021  10:49 AM      570340413 Digitization-Masters-Digitized-newspapers-Title-Wetumpka-Herald-2011_01_06_z20210420104932_md5_e5149eb38016378ae971c60d8843c513.zip                       
-a----         4/20/2021  10:49 AM      499017323 Digitization-Masters-Digitized-newspapers-Title-Wetumpka-Herald-2011_07_12_z20210420104949_md5_4cce021d33269c9066e0f656885a89e3.zip                       
-a----         4/20/2021  10:50 AM      488987261 Digitization-Masters-Digitized-newspapers-Title-Wetumpka-Herald-2012_01_06_z20210420105005_md5_56b112a968f5a50122f070bdd0466de2.zip                       
-a----         4/20/2021  10:50 AM      699678037 Digitization-Masters-Digitized-newspapers-Title-Wetumpka-Herald-2012_07_12_z20210420105023_md5_13120cfc97d1a757f63e8c3647236e69.zip                       
~~~

[repository]: repository
[Repository]: repository
[preservation package]: preservation-packages
[zipped preservation package]: zipped-preservation-package
[zipped preservation packages]: zipped-preservation-package
[Junction]: junction

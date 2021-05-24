[Preservation packages](preservation-packages) that are prepared for preservation in [AWS cloud storage](aws-cloud-storage) are compressed into a ZIP archive. Filenames are based on the directory location of the preservation package on the ADAHColdStorage preservation server, with a naming convention that also preserves a timestamp for the creation of the archive and an MD5 checksum that hashes the contents of the compressed archive.

*   **All zipped packages are bagged packages.** To produce a zipped preservation package, you must first process your digital content into a [bagged package] with a BagIt-formatted directory. (It is the contents of the BagIt-formatted directory that are stored in the ZIP archive file, when this is created.)

*   **Zipped preservation packages have a ZIP file.** The "ZIP file" is a binary archive file in the [ZIP archive format](https://en.wikipedia.org/wiki/ZIP_(file_format)). The file contains a full copy of the digital content and preservation metadata in the [bagged package], compressed into a single file using lossless data compression. It is in a suitable format to transmit to [AWS cloud storage] or to preserve in another external data store.

*   **To compress a [bagged package] into a zipped preservation package:** Use the [`coldstorage zip`](coldstorage-zip) command.

    *Ex.:* `coldstorage zip -Items \\ADAHColdStorage\Digitization\Masters\AMG\Negatives\Master\Birmingham_News\BN0000001_BN0000500`

[preservation package]: preservation-packages
[bagged package]: bagged-packages
[Repository]: repository
[AWS cloud storage]: aws-cloud-storage

### Naming Convention ###

The ZIP archive for a zipped preservation package is given a file name according to its location on the ColdStorage server, the filename of the package's BagIt-formatted directory, a timestamp indicating when the ZIP file was created, and an MD5 checksum to allow a fixity check on the compressed contents of the ZIP file. The components are:

1. The name of the [Repository] the [preservation package] resides in;
2. The file system path of the subdirectory within that Repository where the [bagged package] is located;
3. The directory name of the [BagIt-formatted directory] for the [bagged package];
4. The tag `_z`, followed by a timestamp indicating when the ZIP file was created (in the format *YYYYmmddHHMMSS*)
5. The tag `_md5_`, followed by a series of hex digits indicating the expected `MD5` checksum of the ZIP file's binary content
6. Components of the filename are separated by a hyphen (`-`). Any characters other than alphanumeric characters (0-9, a-z) or underscores (`_`) within the components are converted to hyphens (`-`).

For example:

* The [preservation package] for the [loose file] `MP0000001_01.tif` consists of the [loose file] and a BagIt-formatted [counterpart directory] named `MP0000001_01_tif_bagged_20210513125140`
* The loose file and its counterpart directory are part of the **Digitization Masters** [Repository]
* Within that Repository, they are located in the subdirectory `.\AMG\Negatives\Master\Mobile_Press_Register\MP0000001-MP0000500`
* The [bagged package] was zipped using the [`coldstorage zip`](coldstorage-zip) command on May 20, 2021, at 11:42:48 AM.
* The [MD5 checksum] of the zip file produced is `c9a13fbf05767fa9c8320e8efd50e42d`.

Thus, the resulting filename for the ZIP file in this zipped preservation package is:

~~~
Digitization-Masters-AMG-Negatives-Master-Mobile-Press-Register-MP0000001-MP0000500-MP0000001_01_tif_bagged_20210513125140_z20210520114248_md5_c9a13fbf05767fa9c8320e8efd50e42d.zip
~~~

[loose file]: loose-file
[counterpart directory]: counterpart-directory
[MD5]: md5-checksum
[MD5 checksum]: md5-checksum


### Stages of preserving digital content: ###

1. One or more files are **[bundled](bundled) into [preservation packages](preservation-packages)**.
2. Preservation packages are **enclosed within [BagIt-formatted bags](bagged-packages)**.
3. [Bagged packages](bagged-packages) are **provided with a manifest for packaging as a LOCKSS Archival Unit (AU)**.
4. [Bagged packages](bagged-packages) are **compressed into zipped preservation packages**.

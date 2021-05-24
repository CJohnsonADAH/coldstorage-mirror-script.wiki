ADAH uses the [BagIt standard file system convention](https://en.wikipedia.org/wiki/BagIt) as a format for storing and transferring [preservation packages][] on the ADAHColdStorage server. Bagging preservation packages preserves checksums that allow for automatic fixity checks and validation for data transfers and for long-term preservation.

[repository]: repository
[counterpart directory]: counterpart-directory
[loose file]: loose-file

*    **Bagged packages have a payload of digital content.** For a [bundled directory](bundles), the digital content of the [preservation package] is located within the `data` payload directory of the BagIt-formatted directory. For a [loose file](loose-file), references to the digital content are linked to both the original location of the file, and also the `data` subdirectory of the BagIt-formatted [counterpart directory].

     * Example for bundles: the contents of the `GOV_ER_001_001_RileyPhotographs2003-2011_201104` preservation package in the `ElectronicRecords Unprocessed` [repository] are located in a `data` subdirectory at `\\ADAHColdStorage\ElectronicRecords\Unprocessed\GOV_ER_001_001_RileyPhotographs2003-2011_201104\data`)
     * Example for loose files: the contents of the `BN0000023_01.tif` preservation package, stored as a [loose file] in the `Digitization Masters` [repository], in the `\\ADAHColdStorage\Digitization\Masters\AMG\Negatives\Master\Birmingham_News\BN0000001_BN0000500` subdirectory, can be referenced in either of two locations: (1) the original file-system location, `\\ADAHColdStorage\Digitization\Masters\AMG\Negatives\Master\Birmingham_News\BN0000001_BN0000500\BN0000023_01.tif`; or, (2) the `data` subdirectory of its [counterpart directory], i.e., `\\ADAHColdStorage\Digitization\Masters\AMG\Negatives\Master\Birmingham_News\BN0000001_BN0000500\BN0000023_01_tif_bagged_20210511150559\data`

* **Bagged packages have a BagIt-formatted directory.** For a [bundled directory](bundles), the BagIt-formatted directory is stored directly within the same file-system directory where the digital content of the preservation package was originally located. For a [loose file](loose-file), the BagIt-formatted directory is stored alongside a reference to the original file, in a [counterpart directory](counterpart-directory) with a name derived from the original filename.

* **To enclose an existing preservation package in a Bag-It formatted bag,** use the [`coldstorage bag`](coldstorage-bag) command:

    ~~~
    coldstorage.ps1 bag -Items \\ADAHColdStorage\Digitization\Masters\Digitized_newspapers\Title\Wetumpka_Herald\2009_01_06
    ~~~

[preservation package]: preservation-packages
[preservation packages]: preservation-packages

### Stages of preserving digital content: ###

1. One or more files are **[bundled](bundled)** into **[preservation packages](preservation-packages)**.
2. Preservation packages are **enclosed** within **BagIt-formatted bags**.
3. [Bagged packages](bagged-packages) are **described with a manifest** for a **LOCKSS Archival Unit (AU)**.
4. [Bagged packages](bagged-packages) are **compressed** into **[zipped preservation packages](zipped-preservation-package)**.

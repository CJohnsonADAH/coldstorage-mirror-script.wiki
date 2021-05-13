ADAH uses the [BagIt standard file system convention](https://en.wikipedia.org/wiki/BagIt) as a format for storing and transferring [preservation packages][] on the ADAHColdStorage server. Bagging preservation packages preserves checksums that allow for automatic fixity checks and validation for data transfers and for long-term preservation.

To enclose an existing preservation package in a Bag-It formatted bag, use the [`coldstorage bag`](coldstorage-bag) command:

    coldstorage.ps1 bag -Items \\ADAHColdStorage\Digitization\Masters\Digitized_newspapers\Title\Wetumpka_Herald\2009_01_06

[preservation packages]: preservation-packages

### Stages of preserving digital content: ###

1. One or more files are **[bundled](bundled)** into **[preservation packages](preservation-packages)**.
2. Preservation packages are **enclosed** within **BagIt-formatted bags**.
3. [Bagged packages](bagged-packages) are **described with a manifest** for a **LOCKSS Archival Unit (AU)**.
4. [Bagged packages](bagged-packages) are **compressed** into **[zipped preservation packages](zipped-preservation-package)**.

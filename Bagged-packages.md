ADAH uses the [BagIt standard file system convention](https://en.wikipedia.org/wiki/BagIt) as a format for storing and transferring [preservation packages][] on the ADAHColdStorage server. Bagging preservation packages preserves checksums that allow for automatic fixity checks and validation for data transfers and for long-term preservation.

To enclose an existing preservation package in a Bag-It formatted bag, use:

    coldstorage.ps1 bag -Items \\ADAHColdStorage\Digitization\Masters\Digitized_newspapers\Title\Wetumpka_Herald\2009_01_06

[preservation packages]: preservation-packages

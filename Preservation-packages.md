Digital content on ADAH's cold storage server is organized into **preservation packages**. Packages are either:

1. a [loose file](loose-file), which is preserved as a single file
2. a [bundled directory](bundles), which is preserved as a group of files bundled together within a directory

Some directories are recognized as bundles automatically, if the name of the directory matches the naming convention for `ElectronicRecords\Unprocessed`:

     GOV_ER_001_002_RileyAdminFiles_20110412

Directories that do not match that naming convention can be marked as a bundle by the presence of an `index.html` file in the directory. You can use the `coldstorage bundle` command to create the needed `index.html` file.

    coldstorage bundle -Items \\ADAHColdStorage\Digitization\Masters\Digitized_newspapers\Wetumpka_Herald\2009


### Stages of preserving digital content: ###

1. One or more files are **[bundled](bundled) into [preservation packages](preservation-packages)**.
2. Preservation packages are **enclosed within [BagIt-formatted bags](bagged-packages)**.
3. [Bagged packages](bagged-packages) are **provided with a manifest for packaging as a LOCKSS Archival Unit (AU)**.
4. [Bagged packages](bagged-packages) are **compressed into zipped preservation packages**.

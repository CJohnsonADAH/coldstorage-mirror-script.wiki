**Bundles** are [preservation packages] of digital content on ADAH's cold storage server, which are preserved together as a group of files bundled together within a directory. Some directories are recognized as bundles automatically, when they match a naming convention for [Electronic Records Instances]. Directories that do not match that naming convention can be marked as a bundle explicitly by placing an `index.html` file within the directory.

[preservation packages]: preservation-packages
[Electronic Records Instances]: electronic-records-instances

### ER Instance Naming Convention ###

Some directories are recognized as bundles automatically, if the name of the directory matches the naming convention for [Electronic Records Instances] in `ElectronicRecords\Unprocessed`:

     GOV_ER_001_002_RileyAdminFiles_20110412

### Explicitly Bundled Directories ###

Other directories that do not match that naming convention can be marked as a bundle by the presence of an `index.html` file in the directory. You can use the [`coldstorage bundle`](coldstorage-bundle) command to create the needed `index.html` file.

    coldstorage bundle -Items \\ADAHColdStorage\Digitization\Masters\Digitized_newspapers\Wetumpka_Herald\2009

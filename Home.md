**coldstorage.ps1** is a Swiss-army-knife command-line script that provides a set of tools for handling data on the Alabama Department of Archives and History's digital preservation server, `ADAHColdStorage`. It includes:

* [`coldstorage mirror`](coldstorage-mirror), a tool for mirroring digital content from working locations to preservation locations, or from preservation locations to backup copy locations

* [`coldstorage bundle`](coldstorage-bundle), [`coldstorage bag`](coldstorage-bag), [`coldstorage manifest`](coldstorage-manifest), [`coldstorage zip`](coldstorage-zip), etc. -- tools for organizing and packaging digital content for long-term preservation on `ADAHColdStorage` and on remote digital preservation services like [ADPNet](http://adpn.org/) and AWS S3 cloud storage.

* [`coldstorage rebag`](coldstorage-rebag)

* [`coldstorage unbag`](coldstorage-unbag)

### Tools for Validating Preserved Content ###

* [`coldstorage check`](coldstorage-check), [`coldstorage validate`](coldstorage-validate), etc. -- tools for validating packaged digital content that is being preserved on the `ADAHColdStorage` server

### Tools for Managing Off-Site Preservation Storage ###

* [`coldstorage to adpnet`](coldstorage-to-adpnet), a tool for packaging digital content as LOCKSS Archival Units (AUs) and staging it for distributed digital preservation in the ADPNet LOCKSS network.

* [`coldstorage to cloud`](coldstorage-to-cloud), [`coldstorage in cloud`](coldstorage-in-cloud), [`coldstorage vs cloud`](coldstorage-vs-cloud), [`coldstorage bucket`](coldstorage-bucket), etc. -- tools for transmitting copies of preservation packages for long-term preservation in AWS cloud storage, using the Glacier-Deep Archive storage class.

### Tools for Reporting ###

* [`coldstorage stats`](coldstorage-stats)

* [`coldstorage packages`](coldstorage-packages)

### Tools for Automated Processing ###

* [`coldstorage script`](coldstorage-script)

### Tools for Configuring the ColdStorage Script ###

* [`coldstorage update`](coldstorage-update)

* [`coldstorage settings`](coldstorage-settings)

* [`coldstorage detail`](coldstorage-detail)

* [`coldstorage list`](coldstorage-list)

* [`coldstorage settle`](coldstorage-settle)

### Miscellaneous ###

* [`coldstorage ripe`](coldstorage-ripe)

* [`coldstorage zipname`](coldstorage-zipname)

* [`coldstorage repository`](coldstorage-repository)

* [`coldstorage test`](coldstorage-test)

* [`coldstorage bleep`](coldstorage-bleep)

* [`coldstorage echo`](coldstorage-echo)


### I need to... ###
* [I need to check the version of the coldstorage script that I am using][]
* [I need to link a directory of preservation packages on ADAHColdStorage to a new S3 storage bucket in AWS cloud storage][]

[I need to check the version of the coldstorage script that I am using]: i-need-to-check-the-version-of-the-coldstorage-script-that-i-am-using
[I need to link a directory of preservation packages on ADAHColdStorage to a new S3 storage bucket in AWS cloud storage]: i-need-to-link-a-directory-of-preservation-packages-on-adahcoldstorage-to-a-new-s3-storage-bucket-in-aws-cloud-storage

### Special Files and Directories ###

* [.coldstorage](.coldstorage) subdirectory
* [settings.json](settings.json) script configuration file
* [aws.json](aws.json) cloud storage configuration file

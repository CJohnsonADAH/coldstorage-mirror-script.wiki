Objects in AWS S3 cloud storage are organized into **Buckets**. Each Bucket is a named container which contains zero, one or many digital Objects. Buckets are roughly comparable to *Folders* on a PC file system, and Objects are roughly comparable to the *Files* in those Folders.

In the ADAH digital content preservation plan, each Bucket represents a portion of our `ElectronicRecords` or `Digitization` collections. The Objects in those Buckets each contain the compressed contents of a [zipped preservation package](zipped-preservation-package). Zipped preservation packages are preserved using the [S3 Glacier-Deep Archive] class.

### ElectronicRecords Naming Convention (Electronic Records Born-Digital Materials) ###
Buckets for `ElectronicRecords` are named based on the stage of processing which are preserved in them:

* `er-collections-unprocessed`
* `er-collections-processed`

### Digitization Naming Convention (Digital Assets Digitized Materials) ###
Buckets for `Digitization` preservation packages are named based on locations within the Digital Assets preservation directory which are preserved in them:

* `da-masters-digitized-newspapers-title-wetumpka-herald`
* `da-masters-digitized-newspapers-title-wilcox-progressive-era`
* `da-masters-q-numbers-altered`
* `da-masters-q-numbers-master`
* `da-masters-supreme-court`
* `da-masters-wpa`
* `da-masters-wwi-cards`

### References ###

* [Buckets overview - Amazon Simple Storage Service](https://docs.aws.amazon.com/AmazonS3/latest/userguide/UsingBucket.html)
* [Amazon S3 Glacier and S3 Glacier Deep Archive][S3 Glacier-Deep Archive]

[S3 Glacier-Deep Archive]: https://docs.aws.amazon.com/prescriptive-guidance/latest/backup-recovery/amazon-s3-glacier.html

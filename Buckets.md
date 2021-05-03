Objects in [AWS S3 cloud storage] are organized into **Buckets**. Each Bucket is a named container which contains zero, one or many digital Objects. Buckets are roughly comparable to *Folders* on a PC file system, and Objects are roughly comparable to the *Files* in those Folders.

[AWS S3 cloud storage]: aws-cloud-storage

In the ADAH digital content preservation plan, each Bucket represents a portion of our `ElectronicRecords` or `Digitization` collections. The Objects in each Bucket contain the compressed contents of a [zipped preservation package](zipped-preservation-package). Zipped preservation packages are preserved using the [S3 Glacier-Deep Archive] class.

Each [Cold Storage Repository](repository) has its own [bucket naming convention] which determines how many AWS Buckets will be created and how they will be named. Real-world examples of AWS bucket names include: `er-collections-unprocessed`, `er-collections-processed`, `da-masters-q-numbers-master`, `da-masters-supreme-court`, `da-masters-digitized-newspapers-title-wetumpka-herald`, etc.

[bucket naming convention]: bucket-naming-convention

### References ###

* [Buckets overview - Amazon Simple Storage Service](https://docs.aws.amazon.com/AmazonS3/latest/userguide/UsingBucket.html)
* [Amazon S3 Glacier and S3 Glacier Deep Archive][S3 Glacier-Deep Archive]

[S3 Glacier-Deep Archive]: https://docs.aws.amazon.com/prescriptive-guidance/latest/backup-recovery/amazon-s3-glacier.html

**AWS Cloud Storage** refers to the [S3 cloud storage space] that ADAH purchases from [Amazon Web Services] (AWS). Digital content preserved in AWS cloud storage is stored remotely in Amazon data centers; we pay for storage monthly based on the total storage space and the retrieval services that we use. AWS cloud storage is sometimes referred to as **"S3"** or **"AWS S3"** after the name of the Amazon storage service (Simple Storage Service) that provides the object store for our content in the cloud.

### Notes ###

* **Copy-3 Location.** AWS cloud storage provides remote, distributed, high-reliability and high-availability locations to store [Copy-3] preservation copies of digital content.
* **ZIP File Packaging.** Digital contents are stored in AWS cloud storage by packaging them into [zipped preservation packages] and storing a copy of the compressed ZIP archive, together with preservation meta-data, in an [S3 Bucket].
* **Glacier Storage.** We use [S3 Glacier Deep Archive] storage class for very low cost, long-term data storage.

### Commands ###

* [`coldstorage to cloud`][coldstorage to cloud] command
* [`coldstorage bucket`](coldstorage-bucket) command

### Concepts and Conventions ###
* [Buckets](Buckets)
* [Bucket naming convention](bucket-naming-convention)

[coldstorage to cloud]: coldstorage-to-cloud
[Copy-3]: copy-3
[S3 Glacier Deep Archive]: https://docs.aws.amazon.com/prescriptive-guidance/latest/backup-recovery/amazon-s3-glacier.html
[zipped preservation packages]: zipped-preservation-package
[S3 Bucket]: Buckets
[S3 cloud storage space]: https://aws.amazon.com/s3/
[Amazon Web Services]: https://aws.amazon.com

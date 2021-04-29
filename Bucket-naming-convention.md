Each [Cold Storage Repository](repository) has its own **[bucket naming convention]**, which determines how many AWS Buckets will be created and how they will be named. Bucket names can be reported using the [`coldstorage bucket`](coldstorage-bucket) command.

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

### See Also ###
* [`coldstorage bucket`](coldstorage-bucket) command



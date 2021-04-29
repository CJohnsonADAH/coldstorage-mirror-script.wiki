Cold Storage server [preservation packages] are organized into **Repositories**. Repositories are grouped according to the origin and the nature of the digital [preservation packages] stored within them &#8212; in particular, whether:

* they contain content from **Digitization** of paper, film, tape, or other tangible records, produced and managed by Digital Assets scanning and other digitization projects; **OR**
* they contain content from **Electronic Records** received as born-digital content in electronic data formats, managed by Collections 

Cold Storage Repositories may be **PRESERVATION REPOSITORIES**, or they may be **WORKING-MIRROR REPOSITORIES**. Preservation repositories contain [preservation packages] in defined preservation formats, together with long-term preservation meta-data. These packages will be not only stored on the Cold Storage server, but also transmitted to redundant preservation services like [AWS Cloud Storage] and [ADPNet]. Working-mirror repositories are mirror locations for working files used in processing digitized and born-digital records. Working-mirror repositories provide redundant copies of critical working files for short-term backup and data recovery, but they do not maintain long-term permanent preservation formats or meta-data.

### Preservation Repository Locations ###

* `Digitization\Masters`: Digital Assets Master Files
* `Digitization\Access`: Digital Assets Access Files
* `ElectronicRecords\Unprocessed`: Electronic Records pre-processing master copies (as originally transmitted and received)
* `ElectronicRecords\Processed`: Electronic Records post-processing collections (as processed for researcher access)

[preservation packages]: preservation-packages
[AWS Cloud Storage]: aws-cloud-storage
[ADPNet]: adpnet

**ADAH uses a Three-Copy system** for long-term preservation of digital content.

1. **[Copy-1]** is the *primary copy*, stored on-premises at the Alabama Department of Archives and History on our ADAHColdStorage preservation server. Copy-1 copies are packaged into [preservation packages] and stored together with preservation meta-data for auditing and validating long-term preservation, performing fixity checks, etc.

2. **[Copy-2]** is the *secondary local copy*, stored on alternate media on-premises at the Alabama Department of Archives and History. These are mirrored automatically with the contents and organization of the [Copy-1] preservation copies. Copy-2 locations provide working access points for digital content and redundant copies for local data recovery and error correction.

3. **Copy-3** is the *tertiary remote copy*, stored off-premises in geographically distributed data storage services. Copy-3 copies are managed and stored using `coldstorage` script commands like [`coldstorage to cloud`](coldstorage-to-cloud), [`coldstorage to adpnet`], etc., or by storage service's native web interfaces (like the AWS Console or Preservica). The department currently uses a variety of Copy-3 services for different classes of digital content, including [AWS cloud storage], the [ADPNet LOCKSS network], and [Preservica].

### Notes ###

* Copy-3 copies should be located **off-site**, and geographically distributed, to provide recovery points and redundancy in case of natural disasters or other threats against ADAH's premises or computer systems.

* Copy-3 copies should typically be uploaded once and then retrieved only very rarely. They may be retrieved *en masse* in case of once-in-a-lifetime disasters affecting all ADAH premises or computer systems, or as single preservation packages for limited data recovery in case of partial losses or data corruption affecting both on-site copies of a given package. 

* A few randomly-selected Copy-3 copies may be accessed or retrieved on a regularly, rarely occurring schedule (for example, one preservation package accessed once a year), for purposes of testing the functionality of our data access and recovery processes.


[Copy-1]: copy-1
[Copy-2]: copy-2
[`coldstorage to adpnet`]: coldstorage-to-adpnet
[`coldstorage to cloud`]: coldstorage-to-cloud
[AWS cloud storage]: aws-cloud-storage
[ADPNet LOCKSS network]: adpnet
[Preservica]: preservica


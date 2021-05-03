**ADAH uses a Three-Copy system** for long-term preservation of digital content.

1. **Copy-1** is the *primary copy*, stored on-premises at the Alabama Department of Archives and History on our ADAHColdStorage preservation server. Copy-1 copies are packaged into [preservation packages] and stored together with preservation meta-data for auditing and validating long-term preservation, performing fixity checks, etc.

2. **[Copy-2]** is the *secondary local copy*, stored on alternate media on-premises at the Alabama Department of Archives and History. These are mirrored automatically with the contents and organization of the [Copy-1] preservation copies. Copy-2 locations provide working access points for digital content and redundant copies for local data recovery and error correction.

3. **[Copy-3]** is the *tertiary remote copy*, stored off-premises in geographically distributed data storage services. Copy-3 copies are managed and stored using `coldstorage` script commands like [`coldstorage to cloud`](coldstorage-to-cloud), [`coldstorage to adpnet`], etc., or by storage service's native web interfaces (like the AWS Console or Preservica). The department currently uses a variety of Copy-3 services for different classes of digital content, including [AWS cloud storage], the [ADPNet LOCKSS network], and [Preservica].

[Copy-1]: copy-1
[Copy-2]: copy-2
[Copy-3]: copy-3
[`coldstorage to adpnet`]: coldstorage-to-adpnet
[`coldstorage to cloud`]: coldstorage-to-cloud
[AWS cloud storage]: aws-cloud-storage
[ADPNet LOCKSS network]: adpnet
[Preservica]: preservica
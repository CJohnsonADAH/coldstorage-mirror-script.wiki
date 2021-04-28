Use the **`coldstorage to adpnet`** command to prepare [preservation packages] for ingest into the [ADPNet] LOCKSS preservation network and stage them on the ADPNet drop server.

### Usage ###

    coldstorage to adpnet -Items [PATH1]...

### Effects ###

1. The preservation package will be checked for [BagIt formatting](bagged-packages).

2. The bagged preservation package will be checked for a LOCKSS manifest file. If it does not have a LOCKSS manifest file, one will be created using the [`coldstorage manifest`](coldstorage-manifest] command.

3. The preservation package will be packaged as a LOCKSS Archival Unit (AU). File contents and meta-data will be uploaded to ADAH's staging area on the ADPNet drop server using SFTP.

4. The script will output a well-formed ADPNet AU Report, which you should copy and paste in an e-mail to send to the ADPNet Tech Policy Committee.

[preservation packages]: preservation-packages
[ADPNet]: http://adpn.org/

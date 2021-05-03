[Preservation packages](preservation-packages) that are prepared for preservation in [AWS cloud storage](aws-cloud-storage) are compressed into a ZIP archive. Filenames are based on the directory location of the preservation package on the ADAHColdStorage preservation server, with a naming convention that also preserves a timestamp  for the creation of the archive and an MD5 checksum that hashes the contents of the compressed archive.

### To compress a bagged preservation package into a zipped preservation package: ###

    coldstorage zip -Items PATH

### Stages of preserving digital content: ###

1. One or more files are **[bundled](bundled) into [preservation packages](preservation-packages)**.
2. Preservation packages are **enclosed within [BagIt-formatted bags](bagged-packages)**.
3. [Bagged packages](bagged-packages) are **provided with a manifest for packaging as a LOCKSS Archival Unit (AU)**.
4. [Bagged packages](bagged-packages) are **compressed into zipped preservation packages**.

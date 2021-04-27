Preservation packages are prepared for preservation in [AWS cloud storage](aws-cloud-storage) are compressed into a ZIP archive. Filenames are based on the directory location of the preservation package on the ADAHColdStorage preservation server, with a naming convention that also preserves a timestamp  for the creation of the archive and an MD5 checksum that hashes the contents of the compressed archive.

Stages of preserving digital content:

1. One or more files are **bundled into preservation packages**.
2. Preservation packages are **enclosed within BagIt-formatted bags**.
3. Bagged packages are **provided with a manifest for packaging as a LOCKSS Archival Unit (AU)**.
4. Bagged packages are **compressed into zipped preservation packages**.

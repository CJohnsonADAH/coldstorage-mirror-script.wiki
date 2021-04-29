An **`aws.json`** file provides configurable settings for the `coldstorage.ps1` PowerShell script to interact with [Amazon Web Services Cloud Storage] (AWS) resources for a collection of [preservation packages](preservation-packages) within a Cold Storage server repository. It is a plain text file with data encoded in the [JSON] data interchange format. `aws.json` files are located within [`.coldstorage` properties subdirectories](.coldstorage) within repository locations.

Settings in this file provide descriptive data and links to [AWS][Amazon Web Services Cloud Storage] resources for [preservation packages](preservation-packages) within the directories that they govern. Properties in an `aws.json` file apply to all the preservation packages in the folder they are stored in. They also apply to all the preservation packages in any child folders contained within that folder, **UNLESS** they are overridden by another `aws.json` file within those child folders.

### Example ###

~~~
PS \\ADAHColdStorage\Digitization\Masters\Digitized_newspapers\Title\Wetumpka_Herald> Get-Content .\.coldstorage\aws.json
{
    "Bucket":  "da-masters-digitized-newspapers-title-wetumpka-herald"
}
~~~

[Amazon Web Services Cloud Storage]: aws-cloud-storage

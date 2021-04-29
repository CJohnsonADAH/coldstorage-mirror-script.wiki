Use the **`coldstorage bucket`** command to report back information about [AWS Buckets](buckets) or to *set up and configure* [AWS Buckets](buckets) for a given [preservation package](preservation-packages) or a given location within the Cold Storage server's digital preservation repositories.

The Bucket for a package or location **MAY** be determined by the setting in an [`aws.json`](aws.json) configuration file for the package's parent directory, or one of the parent directory's ancestor directories. (See the [`coldstorage settle`](coldstorage-settle) command for more information.) If it is not set in `aws.json`, the `coldstorage bucket` command will generate a best-guess of the appropriate Bucket name, based on the [repository's bucket naming convention](bucket-naming-convention) and the location of the preservation package.

### Usage ###

~~~
coldstorage.ps1 bucket [-Items] [PATH1] [PATH2]... [-Force]
coldstorage.ps1 bucket -Make [-Items] [PATH1] [PATH2]... [-Force]
~~~

#### Get a Bucket Name or Information About a Bucket ####

~~~
coldstorage.ps1 bucket [-Items] [PATH1] [PATH2]... [-Force]
~~~

**PATH1**, **PATH2**, etc. are the locations of directories or [preservation packages](preservation-packages) within a Cold Storage repository. If these are omitted, `coldstorage bucket` will report on the current directory.

By default, `coldstorage bucket` will report back the bucket name configured in [`aws.json`](aws.json) if one is available. To force `coldstorage bucket` to use its rules to re-generate an appropriate bucket name regardless of the contents of configuration files, use the `-Force` flag.

### Set up and Configure a New Bucket in AWS Cloud Storage ###

~~~
coldstorage.ps1 bucket -Make [-Items] [PATH1] [PATH2]... [-Force]
~~~

**PATH1**, **PATH2**, etc. are the locations of directories or [preservation packages](preservation-packages) within a Cold Storage repository. If these are omitted, `coldstorage bucket` will set up an AWS bucket for items within the current directory.

Use the `-Make` flag to create a new Bucket in AWS cloud storage with a name corresponding to the output from `coldstorage bucket`. Typically, you would do this after you have settled on a bucket name for a location within the Cold Storage repository using [`coldstorage settle`](coldstorage-settle).

By default, `coldstorage bucket -Make` will use the bucket name configured in [`aws.json`](aws.json) if one is available. To override configuration settings and force `coldstorage bucket` to generate an appropriate bucket name using its internal rules, use the `-Force` flag.


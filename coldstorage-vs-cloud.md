Use the **`coldstorage vs cloud`** command to **CONTRAST** locally stored [zipped preservation packages] (on ADAHColdStorage) with [AWS cloud storage]:

1. You can **LIST** [zipped preservation packages] preserved locally but **NOT YET** in [AWS cloud storage]; or
2. You can **LIST** [zipped preservation packages] still in [AWS cloud storage] but **NO LONGER** preserved locally

### Usage ###

~~~
coldstorage vs cloud -Items PATH1 [PATH2]... [-FullName] [-PassThru] [-Side local|remote]
~~~

The **PATH1**, **PATH2**, etc. parameters **MAY** be file-system paths to a [preservation package], or paths that directly point to the ZIP archive of a [zipped preservation package]. The command will determine the appropriate [AWS bucket] to examine for each package, and will request listings of those buckets to determine whether the ZIP archive for that package is currently preserved in cloud storage.

By default, the command outputs a list of simple file names that represent both the local filename (on the ADAHColdStorage server) and the Object key (in the AWS bucket) for each ZIP file that is preserved in both locations.

Use the optional `-FullName` switch to switch output to include the full local path (on the ADAHColdStorage server) to each ZIP file that is currently also preserved in the AWS bucket.

Use the optional `-PassThru` switch to switch output to an extended PowerShell [FileInfo] object representing the local path (on the ADAHColdStorage server) to each ZIP file that is currently also preserved in the AWS bucket. These objects may be [piped] to act as input for another `coldstorage` script command.

## Dependencies ###

The `coldstorage in cloud` command relies on the `aws` CLI tool. The `AWS` setting in [`settings.json`](settings.json) specifies the directory location of the `aws` CLI executable:

~~~
{
// ...
"AWS": "//ADAHColdStorage/Share/Binaries/AWS-CLI",
// ...
}
~~~

### See also: ###

*    [`coldstorage to cloud`](coldstorage-to-cloud) command, to **ADD** [zipped preservation packages] to [AWS cloud storage]
*    [`coldstorage in cloud`](coldstorage-in-cloud) command, to **LIST** the [zipped preservation packages] currently backed with a [Copy-3] preserved in [AWS cloud storage]
*    [`coldstorage bucket`](coldstorage-bucket) command, to **REPORT** or **CREATE** [AWS buckets](buckets) for one or more [zipped preservation packages]


[AWS buckets]: buckets
[AWS cloud storage]: aws-cloud-storage
[Copy-3]: copy-3
[preservation package]: preservation-package
[zipped preservation package]: zipped-preservation-package
[zipped preservation packages]: zipped-preservation-package

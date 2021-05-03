Use the **`coldstorage to cloud`** command to **ADD** [zipped preservation packages] to [AWS cloud storage], by means of a network upload.

[AWS cloud storage]: aws-cloud-storage

### Usage ###

~~~
coldstorage to cloud -Items PATH1 [PATH2]... [-WhatIf]
coldstorage to cloud -Diff -Items CONTAINER1 [CONTAINER2]... [-WhatIf]
~~~

#### Direct uploads: ####

~~~
coldstorage to cloud -Items PATH1 [PATH2]... [-WhatIf]
~~~

The **PATH1**, **PATH2**, etc. parameters **MAY** be file-system paths to a [preservation package], or paths that directly point to the ZIP archive of a [zipped preservation package]. The command will upload the ZIP archive for each preservation package specified to the appropriate AWS [bucket] for that file-system location.

Use the optional `-WhatIf` switch to perform a What-If dry run -- i.e., to show what files *would be* uploaded to cloud locations *if* you were to run the command without the `-WhatIf` switch.

#### Differential uploads (upload files not yet uploaded): ####

~~~
coldstorage to cloud -Diff -Items CONTAINER1 [CONTAINER2]... [-WhatIf]
~~~

The **CONTAINER1**, **CONTAINER2**, etc. parameters **SHOULD** be file-system paths to one or more directories containing the ZIP archives of [zipped preservation packages]. The command will compare the current contents of each directory to the contents of the AWS [bucket] corresponding to that file-system location, and it will upload only the ZIP archives that are currently not yet stored in the AWS [bucket].

Use the optional `-WhatIf` switch to perform a What-If dry run -- i.e., to show what files *would be* uploaded to cloud locations *if* you were to run the command without the `-WhatIf` switch.

### Dependencies ###

The `coldstorage to cloud` command relies on the `aws` CLI tool. The `AWS` setting in [`settings.json`][settings.json] specifies the directory location of the `aws` CLI executable:

~~~
{
// ...
"AWS": "//ADAHColdStorage/Share/Binaries/AWS-CLI",
// ...
}
~~~

[preservation package]: preservation-packages
[zipped preservation package]: zipped-preservation-package
[zipped preservation packages]: zipped-preservation-package
[bucket]: buckets

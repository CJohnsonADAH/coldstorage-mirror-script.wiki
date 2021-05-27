In PowerShell environments, a **pipeline** is a series of commands connected by pipes (`|`), where the *output* from each command in the sequence is passed along the pipeline to serve as the *input* for the next command. The `coldstorage.ps1` script is designed to take advantage of the [PowerShell pipeline][1] so that you can pass one or more [preservation packages](preservation-packages) through several packaging or processing operations in sequence.

[1]: https://docs.microsoft.com/en-us/powershell/module/microsoft.powershell.core/about/about_pipelines?view=powershell-7.1

### Usage ###

`coldstorage.ps1` commands that support pipelining typically use the `-Items` switch to indicate accepting piped input, and the `-PassThru` switch to indicate that each processed package should be passed along to the next processing stage.

### Support ###

The following `coldstorage` commands can receive piped files or preservation packages as **INPUTS**, and/or pass along preservation packages as **OUTPUTS** for further processing.

Command | IN: -Items accepts piped inputs | OUT: -PassThru passes piped output
-- | -- | --
[`coldstorage mirror`](coldstorage-mirror) | ✔️ `-Items` | ❌
[`coldstorage bundle`](coldstorage-bundle) | ✔️ `-Items` | ✔️ `-PassThru`
[`coldstorage bag`](coldstorage-bag) | ✔️ `-Items` | ✔️ `-PassThru`
[`coldstorage rebag`](coldstorage-rebag) | ✔️ `-Items` | ✔️ `-PassThru`
[`coldstorage unbag`](coldstorage-unbag) | ✔️ `-Items` | ✔️ `-PassThru`
[`coldstorage manifest`](coldstorage-manifest) | ✔️ `-Items` | ❌
[`coldstorage zip`](coldstorage-zip) | ✔️ `-Items` | ✔️ `-PassThru`
[`coldstorage to`](coldstorage-to) | ✔️ `-Items` | ❌
[`coldstorage in`](coldstorage-in) | ✔️ `-Items` | ❌
[`coldstorage vs`](coldstorage-vs) | ✔️ `-Items` | ❌
[`coldstorage validate`](coldstorage-validate) | ✔️ `-Items` | ❌
[`coldstorage packages`](coldstorage-packages) | ✔️ `-Items` | ✔️ `-PassThru`
[`coldstorage bucket`](coldstorage-bucket) | ✔️ `-Items` | ❌ (string output)
[`coldstorage zipname`](coldstorage-zipname) | ✔️ `-Items` | ❌ (string output)
[`coldstorage echo`](coldstorage-echo) | ✔️ `-Items` | ❌

### Examples ###

~~~
coldstorage bag -Items \\ADAHColdStorage\Digitization\Masters\AMG\Sleeves\Huntsville_Times -Recurse -PassThru | coldstorage zip -Items -PassThru | coldstorage to cloud -Items
~~~

This identifies all of the [preservation packages] in the current directory or any of its subdirectories, and passes them through the following packaging and processing steps:

1.  First, digital content for each of the [preservation packages] is packaged into a [bagged package] using the [`coldstorage bag`](coldstorage-bag) command.

    Then the completed [bagged package] is passed through the pipeline to the next step, in which...

2. Next, each [bagged package] is compressed into a [zipped preservation package] using the [`coldstorage zip`](coldstorage-zip) command.

    Then the completed [zipped preservation package] is passed through the pipeline to the next step, in which...

3. Finally, each [zipped preservation package] is matched to a [bucket] based on Cold Storage [repository] and file-system location, and then transmitted to [AWS Cloud Storage], using the [`coldstorage to cloud`](coldstorage-to-cloud) command.

In the PowerShell command-line environment, the console will display any backchannel notices or warning messages from any of the commands in the pipeline sequence, and it will display the output from the final command in the sequence, i.e., [`coldstorage to cloud`](coldstorage-to-cloud).

[bagged package]: bagged-package
[bagged packages]: bagged-package
[preservation packages]: preservation-packages
[zipped preservation package]: zipped-preservation-package
[bucket]: buckets
[repository]: Repository
[AWS Cloud Storage]: aws-cloud-storage

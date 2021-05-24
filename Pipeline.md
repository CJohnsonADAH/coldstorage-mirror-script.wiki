The `coldstorage.ps1` script is designed to take advantage of the [PowerShell pipeline][1] to pass data &#8212; especially the location of [preservation packages](preservation-packages) &#8212; from one operation to the next.

[1]: https://docs.microsoft.com/en-us/powershell/module/microsoft.powershell.core/about/about_pipelines?view=powershell-7.1

### Examples ###

~~~
PS G:\ADAHDATA\Digitization\Masters\AMG\Sleeves\Huntsville_Times> & coldstorage bag -Items . -Recurse -PassThru | & coldstorage zip -Items -PassThru | & coldstorage to cloud -Items
~~~

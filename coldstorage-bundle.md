Use the **`coldstorage bundle`** command to [bundle](bundles) directories of digital content together into a common [preservation package](preservation-packages) that you can later process with [`coldstorage bag`](coldstorage-bag) and [`coldstorage zip`](coldstorage-zip).

* ***Shortcut:*** If you plan to bundle a [preservation package](preservation-packages) and then [bag](bagged-preservation-package) it immediately, you can use the [`coldstorage bag -Bundle`](coldstorage-bag) command switch instead of `coldstorage bundle`. 

### Usage ###

~~~
coldstorage.ps1 bundle -Items DIR1 [DIR2]...
coldstorage.ps1 bag -Bundle DIR1 [DIR2]...
~~~

#### Examples ####

~~~
coldstorage.ps1 bundle -Items \\ADAHColdStorage\Digitization\Masters\Digitized_newspapers\Title\Wetumpka_Herald\2009_01_06
coldstorage.ps1 bag -Bundle \\ADAHColdStorage\Digitization\Masters\Digitized_newspapers\Title\Wetumpka_Herald\2009_01_06
~~~

### Effects ###

1.    One `index.html` file will be created and placed in each directory provided as a command-line argument.

     * For compatibility with [LOCKSS](lockss) and similar web crawlers, the `index.html` consists of a list of relative links to every file contained in the bundled directory and all of its subdirectories.

     * The contents of the `index.html` file are not significant to the [bundling](bundles) functions of the script; any file named `index.html` will serve the same function.

2.    Due to the presence of the `index.html` file, each will be recognized as a [bundled directory](bundles) and treated as a single [preservation package](preservation-packages).

[preservation packages]: preservation-packages
[bagged packages]: bagged-packages
[loose file]: loose-file
[bundled directory]: bundles
[hardlinks]: hardlinks
[settings.json]: settings.json
[BagIt format]: https://en.wikipedia.org/wiki/BagIt

### See Also ###

* [`coldstorage bag`](coldstorage-bag)
* [Bundles](bundles)

In AWS S3 cloud storage, digital content is organized into groups called ["Buckets."](buckets) Each [Bucket](buckets) contains a group of zero, one or more "Objects." For our purposes, each "Object" in a bucket will be one [zipped preservation package](zipped-preservation-package); each Bucket represents one or more directories of preserved digital content on `ADAHColdStorage`.

If you are preserving a new collection of digitized content to AWS cloud storage, you may need to create a new Bucket to hold it, and to link that bucket to the directory on `ADAHColdStorage` where your preservation packages are stored. Here's how you do that:

1.    Open PowerShell
2.    Change your working directory to the directory that you want to link to the new S3 storage bucket. For example, to link `\\ADAHColdStorage\Digitization\Masters\Digitized_newspapers\Title\Wetumpka_Herald` to a new AWS Bucket, use:

      ~~~
      cd \\ADAHColdStorage\Digitization\Masters\Digitized_newspapers\Title\Wetumpka_Herald
      ~~~

3.    Use the `coldstorage bucket` command to get the script's suggestion for the new bucket's name. This is what you usually want to use:

      ~~~
      $Bucket = ( & coldstorage bucket -Items . -Force ) ; $Bucket
      ~~~

      Example output:

      ~~~
      da-masters-digitized-newspapers-title-wetumpka-herald
      ~~~

      If this looks fine, proceed to step 4. If you would rather change the new Bucket's name to something else -- following [Amazon's Bucket naming rules](https://docs.aws.amazon.com/AmazonS3/latest/userguide/bucketnamingrules.html), consisting only of lowercase letters, numbers, dots and hyphens -- use a command line this:

      ~~~
      $Bucket = 'da-masters-different-bucket-name'
      ~~~

4.    Use the `coldstorage settle` command to link this directory to the bucket you will create. If you used one of the commands above to store the name you want to use in the variable `$Bucket`, you can use this command:

      ~~~
      & coldstorage settle here -Bucket "${Bucket}"
      ~~~

5.    Use the `coldstorage bucket` command to verify that this directory is now linked to the Bucket name that you want.

      ~~~
      & coldstorage bucket -Items .
      ~~~

      Sample output:

      ~~~
      da-masters-digitized-newspapers-title-wetumpka-herald
      ~~~

6.    Use the `coldstorage bucket -Make` command to create and set up the Bucket in AWS cloud storage:

      ~~~
      & coldstorage bucket -Items . -Make
      ~~~

      Sample output:

      ~~~
      Versioning Create                                                             PublicAccess URI
      ---------- ------                                                             ------------ ---
      Enabled    @{Location=/da-masters-digitized-newspapers-title-wetumpka-herald} Blocked      s3://da-masters-digitized-newspapers-title-wetum...
      ~~~


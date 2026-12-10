# Migration from wgtpkg to afmpkg

The widget standard is now obsolete and the way it is
integrated within DNF/RPM is not using a zip package file.

The new packaging doesn't rely anymore on the configuration
file `config.xml` but exploits files of directory `.rpconfig`.

These files are:

* `manifest.yml`: description of the application
* `signature-author.p7`: signature of the author if present
* `signature-XXX.p7`: signature of distributors if any

A specific program has been created to migrate `config.xml`
to `manifest.yml`.

The program is called `wgt-migrate`. It is called like below:

```
wgt-migrate FILE > RESULT
```

Where:

* FILE is the path to the configuration file to convert
* RESULT is the path of the created manifest file

So the migration from wgtpkg to afmpkg could be as below:

```
mkdir .rpconfig
wgt-migrate config.xml > .rpconfig/manifest.yml
git add .rpconfig/manifest.yml
git rm config.xml
```

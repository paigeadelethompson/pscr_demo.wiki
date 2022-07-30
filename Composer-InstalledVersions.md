##### Notice: Wiki was automatic generated from project sources as project API documentation. Do not edit manually!Composer\InstalledVersions
===============This class is copied in every Composer installed project and available to allSee also https://getcomposer.org/doc/07-runtime.md#installed-versions

To require its presence, you can require `composer-runtime-api ^2.0`
* Class name:InstalledVersions
* Namespace:\ComposerProperties
----------
###installedprivate  installed



* Visibility: **private**
###canGetVendorsprivate  canGetVendors



* Visibility: **private**
###installedByVendorprivate  installedByVendor = array()



* Visibility: **private**Methods
-------
###getInstalledPackagesstring[] Composer\InstalledVersions::getInstalledPackages()Returns a list of all package names which are present, either by being installed, replaced or provided



* Visibility: **public*** This method is **static**.
###getInstalledPackagesByTypestring[] Composer\InstalledVersions::getInstalledPackagesByType(string type)Returns a list of all package names with a specific type e.g. 'library'



* Visibility: **public*** This method is **static**.#### Arguments*type **string**
###isInstalledbool Composer\InstalledVersions::isInstalled(string packageName, bool includeDevRequirements)Checks whether the given package is installed

This also returns true if the package name is provided or replaced by another package

* Visibility: **public*** This method is **static**.#### Arguments*packageName **string***includeDevRequirements **bool**
###satisfiesbool Composer\InstalledVersions::satisfies(\Composer\Semver\VersionParser parser, string packageName, string|null constraint)Checks whether the given package satisfies a version constraint

e.g. If you want to know whether version 2.3+ of package foo/bar is installed, you would call:

Composer\InstalledVersions::satisfies(new VersionParser, 'foo/bar', '^2.3')

* Visibility: **public*** This method is **static**.#### Arguments*parser **Composer\Semver\VersionParser** -Install composer/semver to have access to this class and functionality*packageName **string***constraint **string|null** -A version constraint to check for, if you pass one you have to make sure composer/semver is required by your package
###getVersionRangesstring Composer\InstalledVersions::getVersionRanges(string packageName)Returns a version constraint representing all the range(s) which are installed for a given package

It is easier to use this via isInstalled() with the $constraint argument if you need to check
whether a given version of a package is installed, and not just whether it exists

* Visibility: **public*** This method is **static**.#### Arguments*packageName **string**
###getVersionstring|null Composer\InstalledVersions::getVersion(string packageName)



* Visibility: **public*** This method is **static**.#### Arguments*packageName **string**
###getPrettyVersionstring|null Composer\InstalledVersions::getPrettyVersion(string packageName)



* Visibility: **public*** This method is **static**.#### Arguments*packageName **string**
###getReferencestring|null Composer\InstalledVersions::getReference(string packageName)



* Visibility: **public*** This method is **static**.#### Arguments*packageName **string**
###getInstallPathstring|null Composer\InstalledVersions::getInstallPath(string packageName)



* Visibility: **public*** This method is **static**.#### Arguments*packageName **string**
###getRootPackagearray Composer\InstalledVersions::getRootPackage()



* Visibility: **public*** This method is **static**.
###getRawDataarray[] Composer\InstalledVersions::getRawData()Returns the raw installed.php data for custom implementations



* Visibility: **public*** This method is **static**.
###getAllRawDataarray[] Composer\InstalledVersions::getAllRawData()Returns the raw data of all installed.php which are currently loaded for custom implementations



* Visibility: **public*** This method is **static**.
###reloadvoid Composer\InstalledVersions::reload(array[] data)Lets you reload the static array from another file

This is only useful for complex integrations in which a project needs to use
this class but then also needs to execute another project's autoloader in process,
and wants to ensure both projects have access to their version of installed.php.

A typical case would be PHPUnit, where it would need to make sure it reads all
the data it needs from this class, then call reload() with
`require $CWD/vendor/composer/installed.php` (or similar) as input to make sure
the project in which it runs can then also use this class safely, without
interference between PHPUnit's dependencies and the project's dependencies.

* Visibility: **public*** This method is **static**.#### Arguments*data **array[]** -A vendor/composer/installed.php data set
###getInstalledarray[] Composer\InstalledVersions::getInstalled()



* Visibility: **private*** This method is **static**.
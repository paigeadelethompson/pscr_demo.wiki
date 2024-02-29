##### Notice: Wiki was automatic generated from project sources as project API documentation. Do not edit manually!Composer

===============ClassLoader implements a PSR-0, PSR-4 and classmap class
loader.\$loader = new ();

    // register classes with namespaces
    $loader->add('Symfony\Component', __DIR__.'/component');
    $loader->add('Symfony',           __DIR__.'/framework');

    // activate the autoloader
    $loader->register();

    // to enable searching the include path (eg. for PEAR packages)
    $loader->setUseIncludePath(true);

In this example, if you try to use a class in the Symfony namespace or
one of its children (Symfonyfor instance), the autoloader will first
look for the class under the component/ directory, and it will then
fallback to the framework/ directory if not found before giving up.

This class is loosely based on the Symfony UniversalClassLoader. \*
Class name:ClassLoader \* Namespace: ———- \###vendorDirprivate vendorDir

- Visibility: **private** \###prefixLengthsPsr4private prefixLengthsPsr4
  = array()

- Visibility: **private** \###prefixDirsPsr4private prefixDirsPsr4 =
  array()

- Visibility: **private** \###fallbackDirsPsr4private fallbackDirsPsr4 =
  array()

- Visibility: **private** \###prefixesPsr0private prefixesPsr0 = array()

- Visibility: **private** \###fallbackDirsPsr0private fallbackDirsPsr0 =
  array()

- Visibility: **private** \###useIncludePathprivate useIncludePath =
  false

- Visibility: **private** \###classMapprivate classMap = array()

- Visibility: **private** \###classMapAuthoritativeprivate
  classMapAuthoritative = false

- Visibility: **private** \###missingClassesprivate missingClasses =
  array()

- Visibility: **private** \###apcuPrefixprivate apcuPrefix

- Visibility: **private** \###registeredLoadersprivate registeredLoaders
  = array()

- ## Visibility: **private**Methods

  \###\_\_constructmixed Composer::\_\_construct(?string vendorDir)

- Visibility: **public**\#### Arguments\*vendorDir **?string**
  \###getPrefixesstring\[\] Composer::getPrefixes()

- Visibility: **public** \###getPrefixesPsr4array\[\]
  Composer::getPrefixesPsr4()

- Visibility: **public** \###getFallbackDirsarray\[\]
  Composer::getFallbackDirs()

- Visibility: **public** \###getFallbackDirsPsr4array\[\]
  Composer::getFallbackDirsPsr4()

- Visibility: **public** \###getClassMapstring\[\]
  Composer::getClassMap()

- Visibility: **public** \###addClassMapvoid
  Composer::addClassMap(string\[\] classMap)

- Visibility: **public**\#### Arguments\*classMap **string\[\]** -Class
  to filename map \###addvoid Composer::add(string prefix,
  string\[\]\|string paths, bool prepend)Registers a set of PSR-0
  directories for a given prefix, either appending or prepending to the
  ones previously set for this prefix.

- Visibility: **public**\#### Arguments*prefix **string** -The
  prefix*paths **string\[\]\|string** -The PSR-0 root
  directories\*prepend **bool** -Whether to prepend the directories
  \###addPsr4void Composer::addPsr4(string prefix, string\[\]\|string
  paths, bool prepend)Registers a set of PSR-4 directories for a given
  namespace, either appending or prepending to the ones previously set
  for this namespace.

- Visibility: **public**\#### Arguments*prefix **string** -The
  prefix/namespace, with trailing '\\*paths **string\[\]\|string** -The
  PSR-4 base directories\*prepend **bool** -Whether to prepend the
  directories \###setvoid Composer::set(string prefix,
  string\[\]\|string paths)Registers a set of PSR-0 directories for a
  given prefix, replacing any others previously set for this prefix.

- Visibility: **public**\#### Arguments*prefix **string** -The
  prefix*paths **string\[\]\|string** -The PSR-0 base directories
  \###setPsr4void Composer::setPsr4(string prefix, string\[\]\|string
  paths)Registers a set of PSR-4 directories for a given namespace,
  replacing any others previously set for this namespace.

- Visibility: **public**\#### Arguments*prefix **string** -The
  prefix/namespace, with trailing '\\*paths **string\[\]\|string** -The
  PSR-4 base directories \###setUseIncludePathvoid
  Composer::setUseIncludePath(bool useIncludePath)Turns on searching the
  include path for class files.

- Visibility: **public**\#### Arguments\*useIncludePath **bool**
  \###getUseIncludePathbool Composer::getUseIncludePath()Can be used to
  check if the autoloader uses the include path to check for classes.

- Visibility: **public** \###setClassMapAuthoritativevoid
  Composer::setClassMapAuthoritative(bool classMapAuthoritative)Turns
  off searching the prefix and fallback directories for classes that
  have not been registered with the class map.

- Visibility: **public**\#### Arguments\*classMapAuthoritative **bool**
  \###isClassMapAuthoritativebool
  Composer::isClassMapAuthoritative()Should class lookup fail if not
  found in the current class map?

- Visibility: **public** \###setApcuPrefixvoid
  Composer::setApcuPrefix(string\|null apcuPrefix)APCu prefix to use to
  cache found/not-found classes, if the extension is enabled.

- Visibility: **public**\#### Arguments\*apcuPrefix **string\|null**
  \###getApcuPrefixstring\|null Composer::getApcuPrefix()The APCu prefix
  in use, or null if APCu caching is not enabled.

- Visibility: **public** \###registervoid Composer::register(bool
  prepend)Registers this instance as an autoloader.

- Visibility: **public**\#### Arguments\*prepend **bool** -Whether to
  prepend the autoloader or not \###unregistervoid
  Composer::unregister()Unregisters this instance as an autoloader.

- Visibility: **public** \###loadClasstrue\|null
  Composer::loadClass(string class)Loads the given class or interface.

- Visibility: **public**\#### Arguments\*class **string** -The name of
  the class \###findFilestring\|false Composer::findFile(string
  class)Finds the path to the file where the class is defined.

- Visibility: **public**\#### Arguments\*class **string** -The name of
  the class \###getRegisteredLoadersself\[\]
  Composer::getRegisteredLoaders()Returns the currently registered
  loaders indexed by their corresponding vendor directories.

- Visibility: **public**\* This method is **static**.
  \###findFileWithExtensionstring\|false
  Composer::findFileWithExtension(string class, string ext)

- Visibility: **private**\#### Arguments*class **string***ext **string**

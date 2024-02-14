# About
Everything's Dependency manager, or "DEPS" (from now on) is a simple package manager that uses public repositories to load and install almost any package or library that was made for PHP.

# Dependencies
You need to have SQLite3 Library installed and loaded in PHP.

# Sample usage:
```
Syntax: php deps.php [action] (argument)

php deps.php list
php deps.php update
php deps.php list 15
php deps.php install PACKAGE
php deps.php remove PACKAGE
```
To get that list, type `php deps.php`.

# How is it working?
1) It updates the local INDEX.db file
2) After that, any package operations like install, list, etc. are made using this INDEX.db file.
3) Package row has 3 main attributes: name, package URL, meta URL.
4) When user is installing the package, that package is being downloaded using the **package URL**, **which is a path to a ZIP file containing the package**.
5) After that, it's being unzipped, and then the** meta URL comes into place.** Meta URL is a path to a PHP file, containing **all needed imports** for the **autoload **script.
6) Every metafile is included in `deps/autoload.php`, and marked so it can be later removed, using "remove" operation, which removes the package folder and the code from autoload.

# Where is it stored?
- All of the resources needed for the dependency manager are stored in the [Storage](https://github.com/EverythingPHP/Storage) repository.
- If somebody wants to add a package to the global INDEX.db, you need to create an issue, with all of the needed info for the package (about that later).

# Package itself
Package has 6 main fields:
- Name (name). This is what users will use to install your package.
- Package URL (package). This is what package manager will use to download the main portion of the package.
- Meta URL (meta_url). This is what will be included in autoload.
- Title (title). An additional field, where you can specify full package name, like "Something - that you need!"
- Description (desc).An additional field, where you can specify some short package description (up to 90 symbols), like "A simple package that you really need to install."

# Adding a package
1) Prepare it
You need to have package URL ready, with a direct, .zip file hosted somewhere on github.
2) Metafile
You need to create your own metafile. An example is provided in the [Storage](https://github.com/EverythingPHP/Storage) repository.
3) Try it
Manually add a package, test it out, check out that everything works.
4) Contribute
Create an issue with all of the package details, and a link to a metafile.
5) Wait.
I'll add your package ASAP.

# Manual installation
1) Get your package
Download it somewhere, and unzip to, for example "deps/something".
2) Add it to autoload.
Add this sample code to autoload, and modify it to your needs:
```php
<?php /* MARK_something */  ?>
<?php
 // Any PHP code that's needed to include the package.
?>
<?php /* END_something */  ?>
```
3) .. you're done. Congrats!

After that, you can rather undo the steps to uninstall the package, or just use the package manager (it'll work, trust me)

# Having troubles?
Create an issue. 

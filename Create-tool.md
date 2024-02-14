# About
Create tool allows you to fastly create Everything websites.

# Usage
`php create.php` in the website folder.

# Custom pages, except the index don't work?
SET UP THE REWRITE TO INDEX.PHP, AND DOUBLE-CHECK SUBFOLDER VARIABLE IN THE CONFIG.

AFTER THAT CREATE AN ISSUE, THANKS!

# Dependencies
None, except for the main functions file.

If you want to include dependencies like a pro - use our [DEPS](https://github.com/EverythingPHP/Everything/wiki/Dependency-manager).

Autoload from DEPS isn't included by default, but you can connect it in index.php like this:

`include 'deps/autoload.php';`

# Structure
- Index.php
The guy that routes everything to "templates".
- templates/main.php
The main template. Here you can have basic HTML or PHP markup, or a combination of them, include other templates, and the main file (`$file`).
- templates/***.php
Those are user-defined templates, they're not required, but a few are used by default (menu.php, footer.php, index.php).
- config.php 
Here you can define some variables you need to use in the website templates, or anywhere on the site.

# Mods
If you want to do some modifications, like inserting a PHP code block - do it in the templates. 

Template is a regular PHP file, so you can do anything that you want in it, except for sessions (start them in main.php at the beginning, or in index.php).

# Issues
Having an issue? Create it in this repo, mentioning that you used "create".
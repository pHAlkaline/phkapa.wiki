## Requirements
  * HTTP Server with mod_rewrite or similar.
  * PHP 5.3 or higher.
  * PHP Ext mcrypt.
  * MySQL 5.1 or higher.
  * All built-in drivers require PDO. You should make sure you have the correct PDO extensions installed.

## With Composer

You can install pHKapa using [Composer](https://getcomposer.org/)

Download Composer or update: 
`composer self-update`

Run:

Run:

If Composer is installed globally, run:

`composer create-project -s stable phalkaline/phkapa [phkapa_directory]` for stable version 

`composer create-project -s dev phalkaline/phkapa [phkapa_directory]` for latest dev version

else 

`php composer.phar create-project -s stable phalkaline/phkapa [phkapa_directory]` for stable version

`php composer.phar create-project -s dev phalkaline/phkapa [phkapa_directory]` for latest dev version

and goto http://wiki.phkapa.net/doku.php/install to start using .. .

## With Git and Composer 

Run:

`git clone https://github.com/pHAlkaline/phkapa.git`

`cd [phkapa directory] `

`composer update`

and goto http://wiki.phkapa.net/doku.php/install to start using ...

## With Git

Run:

`git clone https://github.com/pHAlkaline/phkapa.git`

`cd [phkapa directory] `

`git clone -b 2.9.2 http://github.com/cakephp/cakephp.git vendor/cakephp/cakephp`

`cd [phkapa directory]/app/Plugin `

`git clone --single-branch --branch 2.2 git://github.com/cakephp/debug_kit.git DebugKit`

`git clone https://github.com/ceeram/clear_cache.git ClearCache`

and goto http://wiki.phkapa.net/doku.php/install to start using ...


## Requirements
  * HTTP Server. For example: Apache. mod_rewrite is preferred, but by no means required
  * PHP 5.2.8 or greater.
  * MySQL 5 or higher
  * All built-in drivers require PDO. You should make sure you have the correct PDO extensions installed.

## Git/Composer install 

Run:

`git clone https://github.com/pHAlkaline/phkapa.git`

`cd [phkapa directory] `

`composer update`

and goto http://wiki.phkapa.net/doku.php/install to start using ...

## Use Composer

You can install pHKapa using [Composer](https://getcomposer.org/)

Download Composer or update: 
`composer self-update`

Run:

`php composer.phar create-project -s dev phalkaline/phkapa [phkapa_directory]`

If Composer is installed globally, run:

`composer create-project -s stable phalkaline/phkapa [phkapa_directory]`

and goto http://wiki.phkapa.net/doku.php/install to start using .. .

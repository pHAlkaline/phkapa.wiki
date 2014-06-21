Download PHKAPA.

Submodules install ( cakephp and dompdf )

---------

cd /var/www/yourapp/

git submodule add https://github.com/cakephp/cakephp.git lib/cakephp

git add .gitmodules


git submodule add https://github.com/dompdf/dompdf.git vendors/dompdf

git add .gitmodules


cd vendors/dompdf

git submodule init

git submodule update


------
and goto http://wiki.phkapa.net/doku.php/install to start using .. .
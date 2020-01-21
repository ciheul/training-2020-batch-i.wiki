Dalam mengembangkan aplikasi dengan menggunakan Laravel, perlu mempersiapkan environtment kerja yang mendukung.
Beberapa environtment yang perlu disiapkan berikut cara instalasinya (untuk OS berupa Ubuntu) adalah sebagai berikut :

# MySQL
Jalankan perintah berikut pada Terminal untuk melakukan instalasi MySQL
```
sudo apt-get install mysql-server
```
atau
```
sudo apt-get install mariadb-server
```
# PostgreSQL
Jalankan perintah berikut pada Terminal untuk melakukan instalasi PostgreSQL.
```
sudo apt-get install postgresql postgresql-contrib
```
# NodeJs
Jalankan perintah berikut pada Terminal untuk melakukan instalasi NodeJS
```
sudo apt-get install nodejs
```
Install npm
```
sudo apt-get install npm
```
# PHP 7.2
Instalasi PHP membutuhkan repository berupa PPA Ondrej. Maka dari itu, perlu menambahkan repositori tersebut dengan menjalankan perintah berikut pada Terminal
```
sudo apt-get install software-properties-common phyton-software-properties
sudo add-apt-repository -y ppa:ondrej/php
```
Kemudian install PHP dengan menjalankan perintah berikut:
```
sudo apt-get install php7.2
```
# Composer
Jalankan perintah berikut pada Terminal untuk melakukan instalasi Composer.
```
sudo apt-get install wget php-cli php-zip unzip
php -r "copy('https://getcomposer.org/installer', 'composer-setup.php');"
HASH="$(wget -q -O -https://composer.github.io/installer.sig)"
php -r "if (hash_file('SHA384', 'composer-setup.php') === "$HASH') { echo 'Installer verified'; } else { echo 'Installer corrupt'; unlink('composer-setup.php'); } echo PHP_EOL;"
sudo php composer-setup.php --install-dir=/usr/local/bin --filename=composer
```
# Github 
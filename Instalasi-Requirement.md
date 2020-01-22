Dalam mengembangkan aplikasi dengan menggunakan Laravel, perlu mempersiapkan requirement yang mendukung.
Wiki ini akan menjelaskan mengenai requirement yang dibutuhkan berikut cara instalasinya pada Ubuntu 16.04.

### Update Package Manager Cache
Sebelum melakukan instalasi perangkat pendukung pengembangan aplikasi menggunakan Laravel, jalankan perintah di bawah ini untuk update cache package manager.
```
$ sudo apt-get update
```

# MySQL / MariaDB 10+
MySQL merupakan salah satu open-source database management system. Jalankan perintah berikut pada Terminal untuk melakukan instalasi MySQL
```
$ sudo apt-get install mysql-server
```
atau perintah berikut untuk melakukan instalasi MariaDB
```
$ sudo apt-get install mariadb-server
```
Untuk memeriksa status MySQL, dapat menggunakan perintah berikut:
```
$ systemctl status mysql.service
```
Apabila MySQL tidak menyala secara otomatis, jalankan perintah berikut untuk menyalakan MySQL,
```
$ sudo systemctl start mysql
```

***

# PostgreSQL
PostgreSQL merupakan pilihan database management system yang lain. Untuk melakukan instalasi PostgreSQL, jalankan perintah berikut pada Terminal.
```
sudo apt-get install postgresql postgresql-contrib
```

***

# Node.js
Node.js merupakan sebuah platform JavaScript yang digunakan mengembangkan aplikasi berbasis web. Jalankan perintah berikut pada Terminal untuk melakukan instalasi NodeJS
```
$ sudo apt-get install nodejs
```
Untuk mempermudah instalasi modul dan package pada Node.js, maka perlu melakukan instalasi Node.js package manager berupa `npm`. Instalasi npm dilakukan dengan menjalankan perintah berikut pada Terminal.
```
$ sudo apt-get install npm
```
Untuk memeriksa apakah Node.js telah berjalan di dalam sistem sekaligus memeriksa versi dari Node.js yang digunakan, dapat dilakukan dengan menjalankan perintah berikut:
```
$ nodejs -v
```

***

# Bower
Bower berfungsi untuk mengelola komponen-komponen yang digunakan dalam pengembangan aplikasi berbasis web seperti framework, library, asset serta utility. Instalasi bower dapat dilakukan dengan menjalankan perintah berikut pada Terminal,
```
$sudo npm install -g bower
```
Untuk memeriksa apakah bower telah berjalan di dalam sistem sekaligus memeriksa versi dari bower yang digunakan, dapat dilakukan dengan menjalankan perintah berikut:
```
$ bower --version
```

***

# PHP 7.2
PHP merupakan salah satu bahasa pemrograman yang digunakan untuk mengembangkan aplikasi berbasis web. Instalasi PHP7.2 membutuhkan repository PPA Ondřej Surý’s. Maka dari itu, perlu menambahkan repositori tersebut dengan menjalankan perintah berikut pada Terminal
```
$ sudo apt-get install software-properties-common phyton-software-properties
sudo add-apt-repository -y ppa:ondrej/php
```
Kemudian install PHP dengan menjalankan perintah berikut:
```
sudo apt-get install php7.2
```
Untuk melihat versi php yang berjalan di dalam sistem dapat dilakukan dengan menjalankan perintah berikut pada Terminal,
```
$ php -v
```

***

# Composer
Composer merupakan perkakas depedency management yang berfungsi untuk membantu dalam melakukan instalasi dan update dependency dalam suatu project yang dikembangkan dalam bahasa pemrograman PHP.

Instalasi composer membutuhkan beberapa dependency. `curl` digunakan untuk mengunduh Composer, `php-cli` untuk instalasi dan running Composer, serta `php-mbstring` untuk menjalankan fungsi pada library yang dijalankan dengan menggunakan Composer. Instalasi `git` dan `unzip` juga diperlukan agar Composer dapat mengunduh dependency project yang ada pada Github serta melakukan ekstraksi package. Instalasi kelima dependency tersebut dapat dilakukan secara bersamaan dengan menjalankan perintah berikut:
```
$ sudo apt-get install wget php-cli php-zip unzip
```
Proses instalasi Composer menggunakan script yang ditulis menggunakan bahasa pemrograman PHP. Script ini dapat diunduh dengan menjalankan perintah di bawah ini. **Pastikan directory pada saat menjalankan perintah berikut berada pada home directory**.
```
$ php -r "copy('https://getcomposer.org/installer', 'composer-setup.php');"
```
Jalankan script untuk melakukan verifikasi Composer Public Keys/Signatures pada installer yang diunduh sama dengan nilai hash SHA-384 dari installer Composer yang terbaru.
```
$ HASH="$(wget -q -O -https://composer.github.io/installer.sig)"
$ php -r "if (hash_file('SHA384', 'composer-setup.php') === "$HASH') { echo 'Installer verified'; } else { echo 'Installer corrupt'; unlink('composer-setup.php'); } echo PHP_EOL;"
```
Apabila installer telah ter-verifikasi, maka jalankan perintah untuk melakukan instalasi Composer.
```
$ sudo php composer-setup.php --install-dir=/usr/local/bin --filename=composer
```
Untuk memeriksa apakah Composer telah berhasil di-install, jalankan perintah berikut pada terminal,
```
$ composer
```

***

# Laravel
Laravel merupakan salah satu open source PHP framework yang digunakan untuk mengembangkan aplikasi. Untuk membuat project yang dengan memanfaatkan framework Laravel, dapat menjalahkan perintah berikut pada Terminal,
```
$ sudo composer create-project Laravel/Laravel <nama_project> --prefer-dist
```

***

# Sublime
Sublime merupakan aplikasi text editor yang digunakan untuk memudahkan dalam menulis code program. Untuk melakukan instalasi Sublime Text, perlu untuk melakukan instalasi apt-key terlebih dahulu dengan menjalankan perintah berikut:
```
$ wget -qO https://download.sublimetext.com/sublimehq-pb.gpg | sudo apt-key add -
```
Tambah repository apt dengan menjalankan perintah beirkut:
```
$ echo "deb https://download.sublimetext.com/apt/stable/" | sudo tee /etc/apt/sources.list.d/sublime-text.list"
```
Install Sublime dengan menjalankan perintah berikut pada Terminal:
```
$ sudo apt-get install sublime-text
```
Apabila instalasi telah selesai dilakukan, aplikasi Sublime Text dapat dibuka melalui desktop app launcher.

***

# Git
Git merupakan salah satu perkakas Version Control System (VCS). Cara untuk melakukan Instalasi pada Ubuntu adalah dengan menjalankan perintah berikut:
```
$ apt-get install git-core
```
Untuk memeriksa versi git yang berjalan di dalam sistem, dapat menjalankan perintah berikut pada Terminal,
```
$ git --version
```
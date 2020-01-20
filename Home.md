# Laravel

Laravel merupakan web framework dengan arsitektur model-view-controller (MVC) berbasis open-source yang ditulis dengan bahasa pemrograman PHP.

Penulis Laravel, Taylor Otwell, menyimpulkan keutamaan fitur pada Laravel sebagai berikut (PHPWorld Conference 2014) :
* Aim for simplicity
* Minimal Configuration
* Terse, memorable, expressive syntax
* Powerful infrastructure for modern PHP
* Great for beginners and advanced developers
* Embraces the PHP community

# Arsitektur Laravel

![Laravel Architecture](https://github.com/ciheul/training-2020-batch-i/blob/master/public/image/Laravel-architecture.png)

Diagram di atas menjelaskan skenario sederhana terhadap web request dari browser pengguna ke Laravel dan web response dari Laravel ke browser pengguna. Berikut adalah penjelasan alur:
1. Browser mengirimkan request ke Web Server
2. Web Server (Nginx/Apache) meneruskan request ke aplikasi Laravel
3. Request diteruskan ke aplikasi Laravel setelah melewati beberapa layers of middleware
4. Route akan memilih controller yang meng-handle request berdasarkan URL yang dituju.
5. Setiap controller biasanya melakukan hal-hal berikut ini:
   1. Berkomunikasi dengan Database melalui models
   2. Memproses response dalam format HTML atau format lainnya menggunakan views (blade)
   3. Memproses response dalam bentuk text atau json
   4. Mengembalikan Exception
6. Objek HttpResponse diproses menjadi String ketika meninggalkan Laravel
7. Content / data ditampilkan pada browser



Laravel menggunakan Arsitektur Model-View-Controller (MVC) yang memisahkan kelas-kelas berdasarkan tanggung jawab masing-masing, antara lain:
* Komunikasi dengan Database (Model)
* Request-processing (Controller)
* Templating untuk presentasi (Views)



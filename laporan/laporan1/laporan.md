# Laporan Modul 1: Perkenalan Laravel
**Mata Kuliah:** Workshop Web Lanjut   
**Nama:** Rivan Ghaezka Attallah  
**NIM:** 2024573010095
**Kelas:** TI 2B

---

## Abstrak 
Laporan ini membahas secara menyeluruh framework Laravel, salah satu framework PHP yang populer untuk pengembangan aplikasi web. Dalam laporan ini dijelaskan pengenalan Laravel, termasuk karakteristik utama seperti penggunaan arsitektur MVC (Model–View–Controller), sifat opinionated framework, serta fitur-fitur penting yang memudahkan pengembangan aplikasi, seperti Blade templating, Eloquent ORM, routing, controllers, migrations, Artisan CLI, dan testing. Selain itu, laporan ini memaparkan struktur folder dan file dalam proyek Laravel, cara kerja alur MVC melalui diagram, serta refleksi mengenai kelebihan dan tantangan penggunaan Laravel, khususnya bagi pemula. Tujuan penyusunan laporan ini adalah untuk mendokumentasikan pemahaman dasar tentang Laravel, memberikan gambaran menyeluruh tentang fitur-fitur dan komponen yang tersedia, serta menjadi referensi belajar yang praktis bagi pengembang yang ingin memahami dan menggunakan framework ini dalam membangun aplikasi web.

---

## 1. Pendahuluan
Apa itu Laravel?
Laravel adalah framework PHP open-source yang dirancang untuk memudahkan pengembangan aplikasi web dengan menyediakan struktur yang rapi, sintaks yang elegan, dan fitur-fitur bawaan yang lengkap. Framework ini memanfaatkan arsitektur MVC (Model–View–Controller) untuk memisahkan logika aplikasi, tampilan, dan alur data, sehingga kode menjadi lebih terstruktur, mudah dibaca, dan mudah dipelihara. Laravel juga bersifat opinionated, artinya framework ini menyediakan aturan dan praktik terbaik yang memandu pengembang agar dapat membangun aplikasi secara konsisten dan efisien.

Karakteristik utama Laravel:
1. MVC (Model–View–Controller):
Laravel menggunakan pola arsitektur MVC yang membantu memisahkan tanggung jawab dalam aplikasi, sehingga pengelolaan kode menjadi lebih sistematis dan terstruktur.
2. Eloquent ORM:
Fitur ini memungkinkan pengembang untuk mengakses dan memanipulasi database menggunakan objek PHP, sehingga menulis query SQL secara manual menjadi lebih minim.
3. Blade Templating Engine:
Blade adalah mesin template bawaan Laravel yang memungkinkan pembuatan tampilan dinamis dengan sintaks sederhana, mendukung inheritance, dan kontrol alur seperti looping dan kondisi.
4. Routing:
Laravel menyediakan sistem routing yang fleksibel untuk menghubungkan URL dengan logika aplikasi (controller), sehingga pengaturan jalur akses menjadi lebih mudah dan terorganisir.
5. Artisan CLI:
Command Line Interface (CLI) Laravel yang disebut Artisan memudahkan pengembang untuk membuat file controller, model, migration, menjalankan server, dan tugas rutin lainnya secara otomatis.
6. igration & Seeders:
Migration digunakan untuk mengatur versi skema database, sedangkan seeders untuk mengisi database dengan data awal. Kedua fitur ini memudahkan kolaborasi tim pengembang dan pengelolaan database.
7. Testing Otomatis:
Laravel mendukung pengujian otomatis dengan PHPUnit, sehingga pengembang dapat memastikan setiap fitur berjalan sesuai harapan sebelum diterapkan ke aplikasi nyata.
8. Security:
Laravel menyediakan fitur keamanan bawaan, seperti hashing password, proteksi CSRF, autentikasi, dan validasi input, sehingga aplikasi lebih aman dari serangan umum.

Laravel cocok digunakan untuk berbagai jenis aplikasi web, mulai dari:
1. Sistem Manajemen Konten (CMS)
2. Aplikasi E-commerce
3. API Backend untuk Mobile atau Web App
4. Aplikasi SaaS (Software as a Service)
5. Sistem Informasi atau Enterprise Application

---

## 2. Komponen Utama Laravel (ringkas)
Berikut penjelasan komponen Laravel:
1. Blade (Templating):
Blade adalah mesin template bawaan Laravel yang memungkinkan pembuatan tampilan dinamis dengan sintaks sederhana, mendukung inheritance, kondisi, dan looping.
2. Eloquent (ORM):
Eloquent adalah Object Relational Mapping (ORM) Laravel yang memudahkan interaksi dengan database menggunakan model PHP, sehingga pengembang tidak perlu menulis query SQL secara langsung.
3. Routing:
Routing adalah sistem yang menghubungkan URL atau request pengguna ke fungsi tertentu di controller, sehingga alur aplikasi menjadi terstruktur dan mudah dikontrol.
4. Controllers:
Controller bertugas mengatur logika aplikasi, menghubungkan model dan view, serta memproses request dari pengguna sebelum menampilkan hasil.
5. Migrations & Seeders:
Migrations digunakan untuk mengatur versi skema database, sedangkan seeders digunakan untuk mengisi database dengan data awal atau contoh.
6. Artisan CLI:
Artisan adalah Command Line Interface Laravel yang memungkinkan pengembang menjalankan perintah otomatis seperti membuat model, controller, migration, dan menjalankan server.
7. Testing (PHPUnit):
Laravel mendukung pengujian otomatis dengan PHPUnit untuk memastikan setiap fitur aplikasi berjalan sesuai harapan sebelum diterapkan.

----

## 3. Berikan penjelasan untuk setiap folder dan files yang ada didalam struktur sebuah project laravel.
Struktur project Laravel terdiri dari beberapa folder dan file penting dengan fungsi masing-masing. Di root folder, terdapat fileartisa untuk menjalankan perintah CLI, composer.json dan package.json untuk dependensi PHP dan JavaScript,.env untuk konfigurasi environment, serta folder public yang berisi file yang bisa diakses publik termasukindex.ph.

Folder app menyimpan inti aplikasi, seperti model, controller, middleware, dan service provider, sedangkan bootstrap berisi konfigurasi inisialisasi dan cache. Folderconfig menyimpan konfigurasi aplikasi, *database** berisi migration, factory, dan seeder, dan *resources** menyimpan view, localization, serta asset mentah.

Folderroutes mengatur semua routing aplikasi, storage untuk file upload, cache, session, dan log, dan *tests** digunakan untuk pengujian fitur dan unit. Terakhir, *vendor** berisi library pihak ketiga yang dikelola Composer. Struktur ini membuat Laravel terorganisir, memisahkan logika bisnis dari tampilan, dan memudahkan pengembangan serta pemeliharaan aplikasi.

---

## 4. Diagram MVC dan Cara kerjanya
![Diagram MVC](./gambar/mvc.png)


---

MVC adalah pola arsitektur perangkat lunak yang membagi aplikasi menjadi tiga komponen utama, yaitu Model, View, dan Controller. Tujuannya adalah memisahkan logika aplikasi dari tampilan sehingga kode lebih terstruktur, mudah dipelihara, dan scalable. Model bertanggung jawab untuk mengelola data dan logika bisnis, View berfungsi menampilkan informasi kepada pengguna (UI), dan Controller menangani input pengguna serta menghubungkan Model dengan View.

Alur cara kerja MVC secara umum adalah:

* User melakukan interaksi: Pengguna melakukan aksi, seperti klik tombol, submit form, atau membuka halaman web, yang menghasilkan request ke aplikasi.
* Controller menerima request: Controller menerima request dari user dan menentukan apa yang harus dilakukan dengan data.
* Controller memanggil Model: Controller meminta Model untuk memproses data, misalnya mengambil data dari database atau menyimpan data baru.
* Model mengelola data: Model melakukan operasi yang diminta dan mengembalikan data yang telah diproses ke Controller.
* Controller memanggil View: Controller memilih View yang sesuai untuk menampilkan data, dan meneruskan data dari Model ke View.
* View menampilkan data ke user: View menampilkan informasi dalam bentuk UI sehingga pengguna dapat melihat hasilnya.

Secara sederhana, alur MVC dapat divisualisasikan sebagai: **User → Controller → Model → Controller → View → User**, di mana Controller menjadi penghubung antara input pengguna, pengolahan data, dan tampilan hasil.

---

## 6. Kelebihan & Kekurangan (refleksi singkat)
Kelebihan Laravel menurut saya: Laravel sangat memudahkan pengembangan aplikasi web karena menyediakan banyak fitur bawaan yang lengkap. Framework ini menggunakan arsitektur MVC sehingga kode lebih terstruktur dan mudah dipelihara. Fitur seperti Eloquent ORM membuat manipulasi database menjadi lebih sederhana dan intuitif, sementara Blade templating engine mempermudah pembuatan tampilan dinamis. Selain itu, Laravel memiliki ekosistem yang luas, dokumentasi lengkap, serta komunitas aktif, sehingga memudahkan belajar dan mencari solusi masalah.

Hal yang mungkin menjadi tantangan bagi pemula: Bagi pemula, banyaknya konsep dan fitur yang disediakan Laravel bisa terasa membingungkan. Misalnya, penggunaan routing, middleware, service provider, dan dependency injection membutuhkan pemahaman dasar PHP yang cukup kuat. Selain itu, konfigurasi environment dan manajemen package melalui Composer juga bisa menjadi kendala awal. Pemula mungkin perlu waktu untuk terbiasa dengan alur kerja Laravel dan cara kerja fitur-fitur seperti migration, seeder, dan artisan CLI.

---

## 7. Referensi

Laravel Documentation — https://laravel.com/docs

Ulas.in: Cara Memasukkan Gambar di Markdown — https://www.ulas.in/komputer/markdown-memasukkan-gambar/

Dayle Rees, Laravel: Code Bright — https://daylerees.com

---
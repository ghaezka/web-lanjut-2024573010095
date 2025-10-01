# Laporan Modul 2: Laravel Fundamental
*Mata Kuliah:* Workshop Web Lanjut  
*Nama:* Rvan Ghaezka Attallah
*NIM:* 2024573010095
*Kelas:* TI 2B

---

## Abstrak 
Laporan ini membahas dasar-dasar Laravel Fundamentals yang meliputi struktur proyek, konsep MVC, penggunaan Blade sebagai templating engine, Eloquent ORM untuk pengelolaan database, serta fitur-fitur penting lain seperti routing, controller, migration, dan artisan CLI. Pembahasan disusun secara runtut untuk memberikan gambaran menyeluruh tentang bagaimana Laravel bekerja sebagai framework PHP modern. Tujuan pembuatan laporan ini adalah untuk memahami konsep fundamental dalam Laravel, melatih kemampuan dalam mengembangkan aplikasi berbasis PHP dengan framework tersebut, serta menjadi referensi pembelajaran yang dapat digunakan saat mengerjakan proyek ataupun praktikum.

---

## 1. Dasar Teori
*1.1 Model View Controller*  
Model View Controller (MVC) adalah pola arsitektur yang digunakan Laravel untuk memisahkan logika aplikasi menjadi tiga bagian utama:
- Model  
Model berfungsi untuk berinteraksi dengan database. Di dalamnya terdapat aturan, relasi, dan logika bisnis yang berkaitan dengan data, misalnya mengambil data dari tabel, menyimpan data baru, atau memperbarui data. 
- View  
View adalah bagian tampilan (UI) yang dilihat oleh pengguna. Pada Laravel, view biasanya dibuat dengan Blade templating engine sehingga mudah dalam menyusun layout, menampilkan data, serta mengatur desain antarmuka aplikasi.  
- Controller  
Controller berfungsi sebagai penghubung antara Model dan View. Semua logika pengolahan data ditempatkan di sini, seperti menerima request dari user, mengambil data dari model, lalu mengirimkannya ke view agar bisa ditampilkan.

*1.2 Konsep Routing di Laravel*  
Routing di Laravel adalah mekanisme untuk menentukan bagaimana aplikasi merespons sebuah request (permintaan) dari pengguna melalui URL. Setiap route menghubungkan URL tertentu dengan aksi yang akan dijalankan, misalnya menampilkan tampilan (view), memanggil fungsi dalam controller, atau menjalankan logika tertentu.

Secara umum, routing di Laravel ditulis di file routes/web.php (untuk request berbasis web) atau routes/api.php (untuk request berbasis API).  

- Fungsi Middleware.  
Middleware di Laravel adalah lapisan perantara (filter) yang berada di antara request dari pengguna dan response dari aplikasi. Middleware digunakan untuk memeriksa, memodifikasi, atau membatasi akses sebelum request diteruskan ke controller.

- Bagaimana cara Laravel menangani Request dan Response.  
Laravel menangani request dan response melalui alur yang terstruktur. Saat pengguna mengakses aplikasi melalui browser, request pertama kali masuk ke file public/index.php yang menjadi entry point. Dari sini, request diteruskan ke HTTP Kernel yang kemudian melewati berbagai middleware. Middleware berfungsi sebagai filter untuk memeriksa, memodifikasi, atau menolak request sebelum dilanjutkan. Setelah itu, request diarahkan ke Router yang menentukan jalur sesuai dengan definisi di routes/web.php atau routes/api.php. Router dapat langsung mengirimkan view atau meneruskan request ke controller. Jika menggunakan controller, maka controller akan memproses logika aplikasi dengan berinteraksi pada model untuk mengambil atau mengolah data dari database, lalu menyiapkan hasil untuk ditampilkan. Hasil ini kemudian dibentuk menjadi response, baik berupa HTML (view), JSON (untuk API), redirect, maupun file. Sebelum response sampai ke pengguna, Laravel dapat kembali melewatkannya melalui middleware keluar untuk memastikan keamanan atau modifikasi tambahan. Terakhir, response dikirim ke browser sehingga pengguna dapat melihat hasil dari request yang telah diproses.

- Peran Controller dan View.  
Dalam arsitektur MVC di Laravel, Controller berperan sebagai penghubung antara Model dan View. Controller menerima request dari pengguna, kemudian mengolah data dengan memanggil model jika diperlukan, serta menyiapkan data untuk dikirimkan ke view. Sementara itu, View berperan sebagai bagian tampilan yang menyajikan data tersebut kepada pengguna dalam bentuk antarmuka yang mudah dipahami. Dengan adanya pemisahan ini, logika aplikasi tetap rapi di dalam controller, sedangkan tampilan dikelola secara terpisah di view, sehingga kode lebih terstruktur, mudah dipelihara, dan efisien dalam pengembangan aplikasi.

- Fungsi Blade Templating Engine.  
Blade Templating Engine adalah sistem template bawaan Laravel yang berfungsi untuk mempermudah pembuatan tampilan aplikasi. Blade memungkinkan pengembang menulis kode PHP secara ringkas di dalam file view dengan ekstensi .blade.php. Melalui Blade, kita dapat menggunakan fitur seperti pewarisan layout (template inheritance), penggunaan komponen, perulangan, percabangan, hingga menampilkan data dari controller dengan sintaks yang sederhana. Dengan adanya Blade, pengelolaan tampilan menjadi lebih terstruktur, efisien, dan mudah dipelihara, karena kita bisa memisahkan bagian layout utama dengan konten halaman secara rapi.
---

## 2. Langkah-Langkah Praktikum

*2.1 Praktikum 1 – Route, Controller, dan Blade View*

*Tambahkan route pada routes/web.php.*   
  
- Membuka folder projects dan membuka direktori helo-laravel.
- Buka file routes/web.php dan edit kode nya menjadi seperti ini:
![routes](gambar/1.png "routes")

*Buat controller WelcomeController.*
- Buka terminal dan pilih git bash.
- Jalankan perintah berikut untuk membuat controller.
- Buka file controller yang telah dibuat lalu ubah hingga seperti berikut:
![controller](gambar/2.png "controller")
  
*Buat view mywelcome.blade.php.*
- Buat file baru pada resources/views dengan nama mywelcome.blade.php. lalu isi dengan kode berikut:
![blade](gambar/3.png "blade")

Screenshot Hasil:
![laravel](gambar/4.png "laravel")

2.2 Praktikum 2 – Membuat Aplikasi Sederhana "Calculator"

*Tambahkan route untuk kalkulator.*  
- Buat sebuah project Laravel baru di dalam folder projects dengan nama calculator.
- Buka file routes/web.php pada project tersebut. 
- Tambahkan route berikut ke dalam file tersebut.  
![routescc](gambar/5.png "routescc")

*Buat controller CalculatorController.*  
- Buat controller baru pada git bash menggunkan kode berikut:  
![cc](gambar/6.png "cc")
-  Buka file app/Http/Controllers/CalculatorController.php dan ubah isinya menjadi:
![ccr](gambar/7.png "ccr")

*Tambahkan view calculator.blade.php.*  
- Buat sebuah file baru di resources/views dengan nama calculator.blade.php. Lalu isi file tersebut dengan kode berikut:  
![bladecc](gambar/8.png "bladecc")
- Jalankan aplikasi dan coba dengan beberapa input berbeda.

Screenshot Hasil:
![1](gambar/hasil%20tambah.png "1")
![2](gambar/hasil%20kurang.png "2")
![3](gambar/hasil%20kali.png "3")
![4](gambar/hasil%20bagi.png "4")
---

## 3. Hasil dan Pembahasan
Jelaskan apa hasil dari praktikum yang dilakukan.
- Apakah aplikasi berjalan sesuai harapan?  
aplikasi berjalan sesuai harapan. Route berhasil memanggil controller, dan controller meneruskan data ke view. Pada aplikasi kalkulator, perhitungan dapat berjalan dengan baik untuk operasi tambah, kurang, kali, dan bagi.
- Apa yang terjadi jika ada input yang salah (misalnya pembagian dengan 0)? 
Saat menginput bilangan pembagian dengan bilangan nol maka hasil yang didapatkan adalah 0.
- Bagaimana validasi input bekerja di Laravel?  
Validasi input di Laravel dapat dilakukan dengan menggunakan fitur Request Validation sehingga sistem lebih aman.
- Apa peran masing-masing komponen (Route, Controller, View) dalam program yang dibuat?  
*Route*: Menentukan arah permintaan.  
*Controller*: Memproses Logika.
*View*: Menampilkan hasil ke pengguna.

---

## 4. Kesimpulan  
Laravel mempermudah pengembangan aplikasi web dengan konsep MVC. Routing, controller, dan view saling terhubung untuk menangani request dan menghasilkan response. Blade memudahkan pembuatan tampilan, sementara middleware memberikan lapisan keamanan tambahan. Praktikum ini juga menunjukkan pentingnya validasi input dalam membangun aplikasi yang handal.


---

## 5. Referensi
Cantumkan sumber yang Anda baca (buku, artikel, dokumentasi) — minimal 2 sumber. Gunakan format sederhana (judul — URL).

---
1. Laravel documentation, https://laravel.com/docs
2. Laravel Fundamentals, https://hackmd.io/@mohdrzu/B1zwKEK5xe
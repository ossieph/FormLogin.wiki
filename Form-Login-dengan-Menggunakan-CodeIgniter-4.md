Membuat Form Login dengan Menggunakan CodeIgniter 4

1. Pertama, membuat database terlebih dahulu dengan nama "login", kemudian membuat tabel dengan nama "users".

   

2. Selanjutnya melakukan konfigurasi koneksi database pada framework CodeIgniter, dengan membuka file .env, kemudian pada bagian hostname diganti 
   menjadi 'localhost, username menjadi "root", bagian password dikosongi, dan pada bagian database diganti dengan "login".

   

3. Membuat file baru didalam direktosi app/views dengan nama "login.php". File ini berfungsi untuk menampilkan halaman login.

   

4. Kemudian membuat file baru didalam direktori app/controllers dengan nama "Users.php". Pada Controller ini berfungsi menampilkan form login, 
   verifikasi email dan passoword.



5. Membuat file baru didalam direktori app/models dengan nama "UsersModel.php". Pada file ini berfungsi untuk menyimpan Model, dan komponen terkain   
   dengan databse atau penyimpanan.

   

6. Selanjutnya membuat dasbord-nya, dengan cara membuat file baru dengan nama "dashboard.php" didalam direktori app/views. File ini digunakan untuk 
   menampilkan hasil dari login. Jika login berhasil maka akan menampilkan halaman dasbord ini.

   

7. Menjalankan form login dengan mengetikkan link http://localhost:8080 kemudian mengisi pada bagian email : ossieph26@gmail.com dan password :  ossieph26@gmail.com seperti gambar dibawah ini : 

  

   Jika email dan password tersedia pada database yang dibuat di atas, maka akn muncul halaman dasbord yang telah dibuat seperti gambar dibawah ini  

   
8. Kemudian jika memasukan email dan password yang belum terdapat di database seperti dibawah ini : 

   
   
   Maka akan muncul peringatan Gagal dan akan tetap di halam login seperti dibawah ini : 

   
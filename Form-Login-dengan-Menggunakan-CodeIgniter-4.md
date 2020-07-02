Membuat Form Login dengan Menggunakan CodeIgniter 4

1. Pertama, membuat database terlebih dahulu dengan nama "ci4", kemudian membuat tabel dengan nama "tb_personal".

   ![1](https://user-images.githubusercontent.com/62318886/86364370-4b2a2b00-bca2-11ea-90a0-1fdfdf929a52.PNG)

2. Selanjutnya melakukan konfigurasi koneksi database pada framework CodeIgniter, dengan membuka file .env, kemudian pada bagian hostname diganti 
   menjadi 'localhost, username menjadi "root", bagian password dikosongi, dan pada bagian database diganti dengan "ci4".

   ![2](https://user-images.githubusercontent.com/62318886/86364392-50877580-bca2-11ea-8bc3-e17b203e680b.PNG)

3. Membuat file baru didalam direktosi app/views dengan nama "login.php". File ini berfungsi untuk menampilkan halaman login.

   ![3](https://user-images.githubusercontent.com/62318886/86364492-70b73480-bca2-11ea-930c-ac37a42b3a4e.PNG)

4. Kemudian membuat file baru didalam direktori app/controllers dengan nama "Personal.php". Pada Controller ini berfungsi menampilkan form login, 
   verifikasi email dan passoword.

   ![5](https://user-images.githubusercontent.com/62318886/86364601-96dcd480-bca2-11ea-9c2d-dc0b4f972026.PNG)   

   ![6](https://user-images.githubusercontent.com/62318886/86364605-993f2e80-bca2-11ea-9841-b01cedc77cd2.PNG)

5. Membuat file baru didalam direktori app/models dengan nama "Personal_m.php". Pada file ini berfungsi untuk menyimpan Model, dan komponen terkain   
   dengan databse atau penyimpanan.


6. Selanjutnya membuat dasbord-nya, dengan cara membuat file baru dengan nama "dasbord.php" didalam direktori app/views. File ini digunakan untuk 
   menampilkan hasil dari login. Jika login berhasil maka akan menampilkan halaman dasbord ini.


7. Menjalankan form login dengan mengetikkan link http://localhost:8080 kemudian mengisi pada bagian email : ossieph25@gmail.com dan password :  
   wawa seperti gambar dibawah ini : 


   Jika email dan password tersedia pada database yang dibuat di atas, maka akn muncul halaman dasbord yang telah dibuat seperti gambar dibawah ini  



8. Kemudian jika memasukan email dan password yang belum terdapat di database seperti dibawah ini : 




   Maka akan muncul peringatan seperti dibawah ini : 
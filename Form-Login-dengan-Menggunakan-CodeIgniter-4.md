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

   ![4](https://user-images.githubusercontent.com/62318886/86364800-d9061600-bca2-11ea-8bdf-ed77eb196932.PNG)

6. Selanjutnya membuat dasbord-nya, dengan cara membuat file baru dengan nama "dasbord.php" didalam direktori app/views. File ini digunakan untuk 
   menampilkan hasil dari login. Jika login berhasil maka akan menampilkan halaman dasbord ini.

   ![7](https://user-images.githubusercontent.com/62318886/86364808-db687000-bca2-11ea-891a-a96d165504b1.PNG)

7. Menjalankan form login dengan mengetikkan link http://localhost:8080 kemudian mengisi pada bagian email : ossieph25@gmail.com dan password :  wawa seperti gambar dibawah ini : 

   ![8](https://user-images.githubusercontent.com/62318886/86364812-dd323380-bca2-11ea-9c13-5c2eed88d0a8.PNG)

   Jika email dan password tersedia pada database yang dibuat di atas, maka akn muncul halaman dasbord yang telah dibuat seperti gambar dibawah ini  

   ![9](https://user-images.githubusercontent.com/62318886/86364814-defbf700-bca2-11ea-9f81-f04170ab4190.PNG)

8. Kemudian jika memasukan email dan password yang belum terdapat di database seperti dibawah ini : 

   ![10](https://user-images.githubusercontent.com/62318886/86364817-e15e5100-bca2-11ea-97ba-85cb4498938c.PNG)
   
   Maka akan muncul peringatan Gagal dan akan tetap di halam login seperti dibawah ini : 

   ![11](https://user-images.githubusercontent.com/62318886/86365531-d2c46980-bca3-11ea-9317-0120ef7aaf63.PNG)
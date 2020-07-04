Membuat Form Login dengan Menggunakan CodeIgniter 4

1. Pertama, membuat database terlebih dahulu dengan nama "login", kemudian membuat tabel dengan nama "users".

   ![1](https://user-images.githubusercontent.com/62318886/86505516-cf3df900-bdef-11ea-9f38-143c19ce258a.PNG)

2. Selanjutnya melakukan konfigurasi koneksi database pada framework CodeIgniter, dengan membuka file .env, kemudian pada bagian hostname diganti 
   menjadi 'localhost, username menjadi "root", bagian password dikosongi, dan pada bagian database diganti dengan "login".

   ![3](https://user-images.githubusercontent.com/62318886/86505517-d6650700-bdef-11ea-8f5b-dd5ce1979198.PNG)

3. Membuat file baru didalam direktosi app/views dengan nama "login.php". File ini berfungsi untuk menampilkan halaman login.

   ![4](https://user-images.githubusercontent.com/62318886/86505526-fbf21080-bdef-11ea-978a-c4233570d2ff.PNG)

4. Kemudian membuat file baru didalam direktori app/controllers dengan nama "Users.php". Pada Controller ini berfungsi menampilkan form login, 
   verifikasi email dan passoword.

   ![5](https://user-images.githubusercontent.com/62318886/86505533-0dd3b380-bdf0-11ea-9e06-d5ec9971813c.PNG)

   ![6](https://user-images.githubusercontent.com/62318886/86505535-12986780-bdf0-11ea-8099-2912f16b88e2.PNG)

   ![7](https://user-images.githubusercontent.com/62318886/86505537-162bee80-bdf0-11ea-887c-06ae8d165e0d.PNG)

   ![8](https://user-images.githubusercontent.com/62318886/86505538-1a580c00-bdf0-11ea-94cd-96c57105aad7.PNG)

5. Membuat file baru didalam direktori app/models dengan nama "UsersModel.php". Pada file ini berfungsi untuk menyimpan Model, dan komponen terkait dengan databse atau penyimpanan.

   ![9](https://user-images.githubusercontent.com/62318886/86505554-4ecbc800-bdf0-11ea-91c8-8aaaaedc8c05.PNG)

6. Selanjutnya membuat dasbord-nya, dengan cara membuat file baru dengan nama "dashboard.php" didalam direktori app/views. File ini digunakan untuk 
   menampilkan hasil dari login. Jika login berhasil maka akan menampilkan halaman dasbord ini.

   ![18](https://user-images.githubusercontent.com/62318886/86505698-59875c80-bdf2-11ea-880e-74a425924081.PNG)

7. Setelah membuat tampilan dari dashboard, membuat file Controller dashboardnya di direktori app/controller dengan nama Dashboard.php.

   ![10](https://user-images.githubusercontent.com/62318886/86505700-660bb500-bdf2-11ea-91f8-cec9cb8254ed.PNG)


8. Selanjutnya membuat tampilan Registrasi didalam direktori app/view, dengan code sebagai berikut :

   ![11](https://user-images.githubusercontent.com/62318886/86505713-8e93af00-bdf2-11ea-9193-c55f939fb00a.PNG)

9. Dan ini halaman Register yang ditampilkan di browser:

   ![17](https://user-images.githubusercontent.com/62318886/86505707-7c197580-bdf2-11ea-884d-08b5fd6aa6ab.PNG)

10. Menjalankan form login dengan mengetikkan link http://localhost:8080 kemudian mengisi pada bagian email : ossieph26@gmail.com dan password :  ossieph26@gmail.com seperti gambar dibawah ini : 

    ![13](https://user-images.githubusercontent.com/62318886/86505744-c6025b80-bdf2-11ea-8842-cad6ebaabb2b.PNG)

    Jika email dan password tersedia pada database yang dibuat di atas, maka akn muncul halaman dasbord yang telah dibuat seperti gambar dibawah ini  

    ![14](https://user-images.githubusercontent.com/62318886/86505745-c69af200-bdf2-11ea-9a43-5b469e38c367.PNG)

11. Kemudian jika memasukan email dan password yang belum terdapat di database seperti dibawah ini : 

    ![15](https://user-images.githubusercontent.com/62318886/86505747-c7cc1f00-bdf2-11ea-9a22-1cdd3f2adde3.PNG)
   
    Maka akan muncul peringatan Gagal dan akan tetap di halam login seperti dibawah ini : 

   ![16](https://user-images.githubusercontent.com/62318886/86505749-c864b580-bdf2-11ea-980e-12a593326771.PNG)
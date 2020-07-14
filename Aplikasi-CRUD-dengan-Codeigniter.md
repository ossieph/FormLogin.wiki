Langkah - Langkah membuat Aplikasi CRUD Codeigniter

1. Creat - Membuat Data Baru

   Untuk Menambahkan Data Baru, terlebih dahulu membuat sebuah view dan fungsi baru pada Controller Users.php

   a. Membuat file register.php di app/views

      ![11](https://user-images.githubusercontent.com/62318886/87298102-d2459180-c533-11ea-9d53-06e7c4e4d2e6.PNG)

     View diatas berisi form HTML dengan action mengarah ke url register.

   b. Menambahkan fungsi register pada controler Users.php di app/Controllers

      ![38](https://user-images.githubusercontent.com/62318886/87298768-f0f85800-c534-11ea-9470-d7b82acf217b.PNG)

   c. Kemudian menambahkan fungsi beforeUpdate dan beforeInsert pada UserModel.php di app/Models

      ![9](https://user-images.githubusercontent.com/62318886/87298995-6b28dc80-c535-11ea-88ac-0d22db13d470.PNG)     

   d. Dan ini merupakan tampilan dari tambah akun dengan mengklik link "Tambah Akun"
  
      ![39](https://user-images.githubusercontent.com/62318886/87300301-cd82dc80-c537-11ea-81cb-8340e955b2fa.PNG)
   
      ![31](https://user-images.githubusercontent.com/62318886/87300382-e9867e00-c537-11ea-8a61-ce1b58b4faa9.PNG)

2. Update Data

   a. Untuk update data, terlebih dahulu menambahkan link untuk memanggil form edit yang ditampilkan pada dashbord.php di app/Views seperti gambar dibawah ini :

      ![21](https://user-images.githubusercontent.com/62318886/87300972-fa83bf00-c538-11ea-9440-2fad24abd910.PNG)
      
   b. Kemudian menambahkan fungsi edit dan update di controller Dashboard.php. Pada code dibawah terdapat fungsi edit yang digunakan untuk menampilkan form untuk mengedit data, dan fungsi update digunakan utnuk mengupdate data dari form ke database.

      ![20](https://user-images.githubusercontent.com/62318886/87300695-7e897700-c538-11ea-8b5e-292fc99c330f.PNG)

   c. Selanjutnya menambahkan fungsi edituser dan update user kedalam TambahModel.php
 
      ![22](https://user-images.githubusercontent.com/62318886/87300711-877a4880-c538-11ea-99aa-74019f1ce060.PNG)
 
   d. Ini merupakan tampilan dari Update data

      ![34](https://user-images.githubusercontent.com/62318886/87301389-b2b16780-c539-11ea-9287-73883201cea5.PNG)

      ![35](https://user-images.githubusercontent.com/62318886/87301360-a4fbe200-c539-11ea-93f2-17fd20e6088f.PNG)

       

3. Delete - Mengapus Data

   a. Menambahkan link untuk aksi delete pada dasboard.php.

      ![19](https://user-images.githubusercontent.com/62318886/87302430-957d9880-c53b-11ea-8399-3bcbd34b70ad.PNG)


   b. Selanjutnya menambahkan fungsi delete di dalam controler Dashboard.php

      ![27](https://user-images.githubusercontent.com/62318886/87302472-ac23ef80-c53b-11ea-933d-bab4e0a25d01.PNG)

   c. Menambahkan fungsi deleteUser pada file TambahModel.php untuk menghapus data dengan parameter id

      ![28](https://user-images.githubusercontent.com/62318886/87302490-b1813a00-c53b-11ea-9b6c-6260ac239b7f.PNG)

   d. Saat akan menghapus data maka akan muncul kotak dialog seperti gambar dibawah ini 

      ![36](https://user-images.githubusercontent.com/62318886/87302785-32d8cc80-c53c-11ea-9fb5-23b76e5c7f9e.PNG)

      ![37](https://user-images.githubusercontent.com/62318886/87302979-8fd48280-c53c-11ea-9bcc-a9b91c3c7d0f.PNG)

4. Read - Membaca Data

   a. Membuat file model terlebih dahulu dengan nama TambahModel.php di app/Models

      ![40](https://user-images.githubusercontent.com/62318886/87303636-b1823980-c53d-11ea-86cd-28dae47ea11a.PNG)

   b. Membuat file Controller dengan nama Dashboard.php di App/Controller
 
      ![41](https://user-images.githubusercontent.com/62318886/87303645-b3e49380-c53d-11ea-8334-e39cd94468cf.PNG)

     Pada code diatas terdapat fungsi getUser tanpa menggunakan parameter id, maka data yang akan ditampilkan semua baris. Dan data tersebut 
     disimpan pada variabel $data['users'] dan  data tersebut akan dikirimkan ke view untuk ditampilkan. 

   c. Membuat file view dengan nama dasbord.php di app/Views. Data hasil query dalam variabel $user yang akan ditampilkan melalui peruntah foreach.
 
      ![19](https://user-images.githubusercontent.com/62318886/87303655-b6df8400-c53d-11ea-9856-dc2ae853789e.PNG)



Contoh Gambar saat menjalankan Program

  1. Menambahkan data baru terlebih dahulu.

     ![31](https://user-images.githubusercontent.com/62318886/87304662-5cdfbe00-c53f-11ea-8981-bdd6cfbe5d6a.PNG)

  2. Kemudian jika saat menambahkan data berhasil akan muncul tulisa "Register Berhasil". Kemudian melakukan login

     ![32](https://user-images.githubusercontent.com/62318886/87304679-62d59f00-c53f-11ea-905e-edaed29db9af.PNG)

  3. Saat berhasil login maka akan sistem akan membaca data - data yang terdapat di dalam database.

     ![33](https://user-images.githubusercontent.com/62318886/87304753-7f71d700-c53f-11ea-87e5-eba5dd68a1f0.PNG)

  4. Setelah itu jika ingin menupdate data klik "edit" maka akn muncul halaman berikut ini.

     ![34](https://user-images.githubusercontent.com/62318886/87305015-fa3af200-c53f-11ea-8337-5f984cf55522.PNG)

  5. Saat selesai mengupdate data maka data akan muncul seperti gambar di bawah ini.

     ![35](https://user-images.githubusercontent.com/62318886/87305022-fdce7900-c53f-11ea-9071-334cee699e6b.PNG)

  6. Selanjutnya Menghapus salah satu data, saat mengklik "delete" maka akan muncul kotak dialog seperti gambar dibawah ini.
   
     ![36](https://user-images.githubusercontent.com/62318886/87305163-3c643380-c540-11ea-8bf8-b7d27214a710.PNG)

  7. Dan ini adalah gambar data diatas yang berhasil dihapus.

     ![37](https://user-images.githubusercontent.com/62318886/87304810-99131e80-c53f-11ea-976f-e2e165298442.PNG)

Permasalahan dalam Pembuatan Aplikasi CRUD:
     
    Permasalahan yang saya alami dalam pembuatan aplikasi crud ini adalah saat saya akan mengupload projek ini ke github. 
    Saya ingin mengupload file - file ini kedalam repository baru dengan nama "AplikasiCRUD' dengan langkah - langkah seperti 
    sebelumnya, numun pada saya mengupload  file projek ini tidak bisa masuk kedalam repository baru padahal alamat url yang u.
    dituju sudah benar dan sesuai, file projek ini malah masuk kedalam repository LoginForm yang mengakibatkan file - file 
    Aplikasi CRUD ini tercampur dengan file - file Login Form. Saya sempat bertanya kepada Asisten Praktikum dan mencoba mengikuti 
    langkah - langkah yang diberikan oleh Asisten Praktikum namun juga belum bisa atau mungkin saya yang belum begitu paham. 
    Saya juga sudah mencoba mencari solusi masalah ini diinternet namun juga belum ketemu.
    
    
    
    
    
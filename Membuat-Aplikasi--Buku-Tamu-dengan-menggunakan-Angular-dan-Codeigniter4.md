Disini kita akan melakukan pembuatan web sesuai perintah soal 

1.Integrasikan front-end Angular dengan back-end Code Igniter pada aplikasi buku tamu yang telah
disampaikan dalam meteri kuliah. Tabel-tabel yang digunakan digabung dalam satu database.
Aplikasi back-end bisa melakukan aksi CRUD pada buku alamat.

2.Lengkapi aplikasi front-end dengan fungsi Login, jika username dan password sesuai akan masuk
ke halaman utama, jika tidak sesuai tetap di laman login

Angular adalah sebuah platform untuk mengembangkan front–end dari sebuah aplikasi web yang berbasis open source.


BackEnd Menggunakan CodeIgniter (CI) BackEnd website adalah bagian dari website yang digunakan untuk mengolah data dari content / isi dari sebuah website.



**Langsung saja memulai project ini **


1.Membuat Aplikasi Angular
Tahap pertama adalah membuat aplikasi angular. Melalui terminal, jalankan perintah berikut:


<img width="382" alt="1" src="https://user-images.githubusercontent.com/62320636/88554534-d522a500-d050-11ea-813e-5b8cffb5a98a.PNG">



Pastikan perangkat Anda terhubung internet saat melakukan instalasi. Gambar diatas menunjukkan bahwa saat insalasi, kita juga membuat file untuk mengatur router. Itulah fokus pembasan pada materi ini.

2.Membuat Modul 
Percobaan ini kita membuat untuk bagian halaman utama pada aplikasi tersebut,dengan perintah berikut:


<img width="515" alt="2" src="https://user-images.githubusercontent.com/62320636/88554836-2e8ad400-d051-11ea-9a26-35f3786741be.PNG">



Hasil pada folder tersebut membuat


<img width="238" alt="baru21" src="https://user-images.githubusercontent.com/62320636/88555150-9ccf9680-d051-11ea-82d3-b8f4901a32d0.PNG">


3.Memasang Material Design
Jalankan perintah berikut untuk memasang Material Design:


<img width="803" alt="3" src="https://user-images.githubusercontent.com/62320636/88555241-bbce2880-d051-11ea-8529-32dcbb90ff56.PNG">


Lalu untuk mencobanya ketikan perintah berikut:


<img width="632" alt="3 1" src="https://user-images.githubusercontent.com/62320636/88555287-cd173500-d051-11ea-958b-a9e242393288.PNG">



4.Karena kita menggunakan beberapa modul dalam aplikasi ini, maka kita perlu membuat file khusus untuk memasang material desain yang nantinya dapat di masukkan kedalam modul-modul yang kita buat. Tujuannya adalah agar kita tidak menyusipkan perintah import yang terlalu banyak dan berulang-ulang.


<img width="793" alt="4" src="https://user-images.githubusercontent.com/62320636/88555350-e61fe600-d051-11ea-8b60-e62b2059447b.PNG">



5.Selanjutnya adalah dengan menambahkan atau import module material desain kita pada file app.module.ts sesuaikan dengan dibawah ini:


<img width="528" alt="5" src="https://user-images.githubusercontent.com/62320636/88555494-1d8e9280-d052-11ea-94e5-47b48e6b6ea0.PNG">



6.Tahap berikutnya adalah mengatur routing untuk semua halaman. Setiap aplikasi dijalankan maka sebenarnya secara default akan mengarah ke halaman app.component.ts. Oleh sebab itu, file HTML terkait yakni app.component.html akan menjadi kontainer utama aplikasi. Sehingga dalam file tersebut harus dimasukkan <router-outlet> yang digunakan sebagai sarana untuk menampilkan halaman-halaman lain.


<img width="412" alt="6" src="https://user-images.githubusercontent.com/62320636/88555699-5464a880-d052-11ea-9b6e-f86d00d7f031.PNG">



7.Berikutnya adalah dengan membuat desain pada login,halaman utama,dan tamu  dengan UI sederhana dengan melakukan perintah berikut ini:


<img width="324" alt="22" src="https://user-images.githubusercontent.com/62320636/88556279-09976080-d053-11ea-84b1-ddd65130084e.PNG">


Kemudian buka file login.compoent.htm dan sesuaikan kode menjadi seperti berikut:


<img width="552" alt="23" src="https://user-images.githubusercontent.com/62320636/88556378-27fd5c00-d053-11ea-9287-f7c1cc693fe2.PNG">


Tambahkan juga pada css nya agar terlihat lebih rapi:


<img width="307" alt="24" src="https://user-images.githubusercontent.com/62320636/88556432-39466880-d053-11ea-9eb9-2689c49298cf.PNG">


Selanjutnya adalah untuk menambahkan user dan password :


<img width="470" alt="25" src="https://user-images.githubusercontent.com/62320636/88556600-685cda00-d053-11ea-8183-77d0f2167e05.PNG">



Pada file tamu tambahkan kode berikut ini:


<img width="666" alt="tamu html" src="https://user-images.githubusercontent.com/62320636/88557178-1799b100-d054-11ea-9713-f14f5d37de8a.PNG">



Dan pada css ditambahkan kode berikut ini:


<img width="283" alt="26" src="https://user-images.githubusercontent.com/62320636/88557315-431c9b80-d054-11ea-8c02-06a4af9b1540.PNG">



Maka hasilnya pada login dan pada halaman utama tamu adalah


login


<img width="960" alt="login" src="https://user-images.githubusercontent.com/62320636/88557384-592a5c00-d054-11ea-89d4-3f2c81f5ff44.PNG">


tamu


<img width="960" alt="tamu" src="https://user-images.githubusercontent.com/62320636/88557429-65161e00-d054-11ea-9a3c-012e3dce6386.PNG">



8.Karna,disini kita akan menggunakan penambahan data ,maka disini kita akan membuat komponen baru dengan nama tambah data yang akan digunakan pada add user yang tertera pada halaman utama tamu dengan perintah berikut:


<img width="385" alt="ng g c tambah data" src="https://user-images.githubusercontent.com/62320636/88558128-5bd98100-d055-11ea-8c98-350e02ea0482.PNG">


hasil dari filenya akan seperti ini:


<img width="232" alt="dasdadad" src="https://user-images.githubusercontent.com/62320636/88558256-7dd30380-d055-11ea-83d6-35fc677267ab.PNG">


Selanjutnya adalah dengan kita menambahkan script kode pada tampilan ketika kita akan mengklik add user tersebut dengan perintah berikut:


<img width="603" alt="28" src="https://user-images.githubusercontent.com/62320636/88558397-a78c2a80-d055-11ea-9878-c525c4ef84b7.PNG">


Tahap selanjutnya adalah dengan membuka app.module.ts karna kita akan membuat dialog pada saat add user itu diklik dan tambahkan component baru seperti berikut ini:


<img width="213" alt="dsadsa" src="https://user-images.githubusercontent.com/62320636/88558568-e7531200-d055-11ea-8077-2997eb0d91bf.PNG">



Lalu,pada component ts pada tam kita isikan kode berikut ini:


<img width="568" alt="asdasd" src="https://user-images.githubusercontent.com/62320636/88558789-36994280-d056-11ea-95fa-e998d9550963.PNG">



Maka hasilnya akan terlihat seperti ini:


<img width="357" alt="asdasdasdasda" src="https://user-images.githubusercontent.com/62320636/88559398-f8505300-d056-11ea-97b5-015d7ba0ad4f.PNG">



Selanjunya adalah dengan membuat rest api dengan menggunakan codeigniter4


9.Install terlebih dahulu codeigniter 4 terlebih dahulu


10.Mengubah nama dari framework menjadi ci4_restapi seperti dibawah ini:


<img width="526" alt="3" src="https://user-images.githubusercontent.com/62320636/88560814-ccce6800-d058-11ea-9d81-d30fee636c85.PNG">



11.dan jangan lupa perlu mengubah environmentnya terlebih dahulu ke development.


<img width="493" alt="4" src="https://user-images.githubusercontent.com/62320636/88561007-0ef7a980-d059-11ea-9385-96319fcb1615.PNG">



12.Apabila sudah selesai mengubah environment ke development, silahkan uncomment kode di bawah ini (hapus tanda # nya):


<img width="429" alt="5" src="https://user-images.githubusercontent.com/62320636/88561189-46feec80-d059-11ea-8303-8a41bb8d0b4e.PNG">



13.Membuat koneksi ke dalam databasenya dengan membuat sebagai berikut:


<img width="960" alt="6" src="https://user-images.githubusercontent.com/62320636/88561270-6433bb00-d059-11ea-81dd-02910b72e67e.PNG">



14.Tahap ini kita akan membuat modelnya terlebih dahulu:


<img width="447" alt="7MODEL" src="https://user-images.githubusercontent.com/62320636/88561442-9d6c2b00-d059-11ea-9729-40d76e8590b6.PNG">



15.Lalu membuat controller dengan memberi nama Tamu.php


<img width="410" alt="8CONT" src="https://user-images.githubusercontent.com/62320636/88561533-bd9bea00-d059-11ea-90fc-f7ebae1da0f6.PNG">



16.Langkah berikutnya Anda bisa menambahkan kode di bawah ini pada direktori app/Config/Routes.php:


<img width="478" alt="9" src="https://user-images.githubusercontent.com/62320636/88561627-dc9a7c00-d059-11ea-9e29-444ffa2cf6c9.PNG">



17.Selanjutnya adalah dengan membuat fungsi data


<img width="428" alt="10INSEERT" src="https://user-images.githubusercontent.com/62320636/88561898-37cc6e80-d05a-11ea-8865-5efb432b1bf3.PNG">



<img width="364" alt="10 1 insert" src="https://user-images.githubusercontent.com/62320636/88561915-3d29b900-d05a-11ea-9d0c-d5d51eca0d51.PNG">



18.Lalu,fungsi show dan edit:


<img width="346" alt="show dan edit 11" src="https://user-images.githubusercontent.com/62320636/88562175-8aa62600-d05a-11ea-84b3-42482324053a.PNG">



19.Fungsi update juga ditambahkan:


<img width="512" alt="12update" src="https://user-images.githubusercontent.com/62320636/88562221-9a256f00-d05a-11ea-8664-8dfb851207d5.PNG">



<img width="425" alt="12 update" src="https://user-images.githubusercontent.com/62320636/88562238-a14c7d00-d05a-11ea-8a82-96a8502eef06.PNG">



20.Lalu mari kita coba dengan menggunakan aplikasi postman ,Postman adalah sebuah aplikasi yang berfungsi sebagai REST CLIENT untuk uji coba REST API.


<img width="960" alt="postma tamu" src="https://user-images.githubusercontent.com/62320636/88562368-ce992b00-d05a-11ea-9f0f-70dfc12f13d5.PNG">
maka terlihat berhasil



21.Langkah selanjutnya adalah dengan mengabbungkan antar restapi dengan project buku tamu yang telah kita buat dengan koneksi menggunkan restapi



22.ubahlah nama pada ci4_restapi tersebut dengan nama restapi

 
<img width="525" alt="restapi" src="https://user-images.githubusercontent.com/62320636/88562679-318ac200-d05b-11ea-9a83-30e588f7670d.PNG">



23.Lalu masuk pada  app.module.ts untuk menabahkan httpclient seperti dibawah ini:


<img width="540" alt="asddsdadsd213" src="https://user-images.githubusercontent.com/62320636/88562836-63038d80-d05b-11ea-9dda-2c464eb25beb.PNG">



24.Selanjutnya adalah dengan membuat api.service.ts dengan menjalankan perintah berikut ini melalui terminal:


<img width="333" alt="modul uas" src="https://user-images.githubusercontent.com/62320636/88562990-9c3bfd80-d05b-11ea-844a-ec45fce26315.PNG">



25.Maka akan terbentuk 2 buah file:


<img width="251" alt="3213131313" src="https://user-images.githubusercontent.com/62320636/88563069-b4ac1800-d05b-11ea-809f-965c8e716f5e.PNG">



26.Lalu pada api.service.ts tambahkankode berikut ini:


<img width="414" alt="dasdadasdasdads" src="https://user-images.githubusercontent.com/62320636/88563210-e9b86a80-d05b-11ea-81c6-b43065743b0d.PNG">



27.Dan pada tamu.component.ts agar berjalan tambahkan:


<img width="575" alt="dsadasdsadsadatamu12222222" src="https://user-images.githubusercontent.com/62320636/88563256-f937b380-d05b-11ea-9470-a5c6074bc5d4.PNG">



28.Maka hasilnya akan terlihat seperti ini:


<img width="960" alt="dsadasdadadasdadadadadasdasdas" src="https://user-images.githubusercontent.com/62320636/88564989-2a18e800-d05e-11ea-8103-b6ae68c6c50b.PNG">



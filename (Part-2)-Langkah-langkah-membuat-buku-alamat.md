Setelah mengikuti langkah-langkah pada part 1, maka selanjutnya adalah memodifikasi agar data yang digunakan pada aplikasi Angular adalah data yang sebenarnya dan tersimpan pada server, untuk melakukannya maka dilakukan langkah-langkah seperti berikut ini :
1. Membuat API Codeigniter
Membuat API menggunakan Codeiginter dengan cara :
* a. Menyediakan Apache web service seperi XAMPP pada perangkat komputer
* b. Mengunduh Codeigniter pada repository github bapak dosen
* c. Setelah itu mengextrasi file aplikasi dan memindahkannya pada folder htdocs pada XAMPP
* d. Ubah nama folder menjadi rest-api

![1](https://user-images.githubusercontent.com/62319995/78966029-f2c31180-7b28-11ea-99de-8f84b015b9db.JPG)

2. Mengatur koneksi HTTP Angular
Setelah itu atur koneksi HTTP Angular dengan cara :
* a. Menambah modul HTTP pada file app.module.ts seperti dibawah ini :

![2](https://user-images.githubusercontent.com/62319995/78966033-f5256b80-7b28-11ea-82bf-a17ea6a9a580.JPG)
![3](https://user-images.githubusercontent.com/62319995/78966034-f5be0200-7b28-11ea-903c-c2afb47465e7.JPG)

* b. Menjalankan perintah "ng g service api" pada command prompt yang akan membuat 2 file otomatis

![4](https://user-images.githubusercontent.com/62319995/78966038-f6ef2f00-7b28-11ea-8f40-858667bbb845.JPG)

* c. Menuliskan kode pada api.service.ts

![5](https://user-images.githubusercontent.com/62319995/78966040-f787c580-7b28-11ea-8032-c18063a1d354.JPG)

* d. Setelah itu memanggil data dengan cara menambahkan kode pada app.component.ts

![6](https://user-images.githubusercontent.com/62319995/78966042-f8205c00-7b28-11ea-983e-b2da21073935.JPG)

3. Menampilkan data server
Setelah mengatur koneksi HTTP Angular maka cara selanjutnya adalah menampilkan data server
Menampilkan data server memerlukan sebuah database yang akan dibuat pada langkah-langkah berikut ini :
* a. Membuat Mysql database, untuk membuatnya kita dapat menggunakan software SQLyog atau juga dengan membuka aplikasi Phpmyadmin dengan alamat localhost/Phpmyadmin.
* b. Membuat database baru dengan nama buku_alamat

![7](https://user-images.githubusercontent.com/62319995/78966044-f9518900-7b28-11ea-8130-18bf888bd3f8.JPG)

* c. setelah itu membuat table baru dengan nama alamat

![8](https://user-images.githubusercontent.com/62319995/78966046-f9ea1f80-7b28-11ea-9259-7babf648ecb2.JPG)

* d. Setelah itu menyediakan data pada API Codeigniter agar API dapat membaca data yang tersimpan pada Mysql database dengan cara mengatur koneksi database pada codeigniter. Cara membuat koneksinya adalah dengan membuka file application/config/database.php, lalu isikan "buku_alamat" pada atribut database

![9](https://user-images.githubusercontent.com/62319995/78966047-fa82b600-7b28-11ea-9021-8bf8e0b384ef.JPG)

4. Menampilkan data pada aplikasi Angular
Setelah itu, untuk menampilkan data pada aplikasi Angular maka dapat dilakukan langkah-langkah sebagai berikut :
* a. Mengupdate file api.service.ts menjadi seperti di bawah ini :

![10](https://user-images.githubusercontent.com/62319995/78966049-fb1b4c80-7b28-11ea-9d8c-179d474bc23b.JPG)

* b. Mengupdate file app.component.ts menjadi seperti berikut ini :

![11](https://user-images.githubusercontent.com/62319995/78966225-6b29d280-7b29-11ea-826b-9d4f5b681824.JPG)

* c. Menjalankan aplikasi Angular pada browser dan melihat apakan data yang disediakan pada API Codeigniter sudah tersedia

![12](https://user-images.githubusercontent.com/62319995/78966229-6d8c2c80-7b29-11ea-8261-0b10b856f017.JPG)

* d. setelah memastikan bahwa data yang dibuat telah tersedia pada aplikasi Angular maka selanjutnya adalah mengupdate file app.component.html menjadi seperti dibawah ini

![13](https://user-images.githubusercontent.com/62319995/78966231-6f55f000-7b29-11ea-8cac-e7a8d4b9ea4a.JPG)

* e. Setelah itu, maka pada aplikasi Angular akan tampil data pada list seperti ini

![14](https://user-images.githubusercontent.com/62319995/78966233-70871d00-7b29-11ea-9e77-f584efd4aa08.JPG)

5. Menambahkan data baru
Berikutnya adalah cara untuk menambahkan data baru pada list daftar alamat, langkah-langkahnya adalah sebagai berikut
* a. Menambahkan kode simpan(data) pada file api.service.ts. simpan(data) akan berfungsi untuk mengirimkan data ke server dengan metode POST.

![15](https://user-images.githubusercontent.com/62319995/78966234-711fb380-7b29-11ea-8bc7-2071f08c71f4.JPG)

* b. Menambahkan code pada file tambah-alamat.component.ts seperti di bawah ini

![16](https://user-images.githubusercontent.com/62319995/78966586-7c271380-7b2a-11ea-8332-8dd0823de6ea.JPG)

* c. Menambahkan code pada file tambah-alamat.component.html menjadi seperti di bawah ini

![17](https://user-images.githubusercontent.com/62319995/78966596-7e896d80-7b2a-11ea-9b00-4c7d697215be.JPG)

* d. Menambahkan modul Form pada file app.module.ts

![18](https://user-images.githubusercontent.com/62319995/78966599-80533100-7b2a-11ea-82c8-77b5dbc08714.JPG)

* e. Selain menambahkan alamat baru, data pada Mysql database juga harus otomatis di perbarui sehingga perlu untuk menambahkan kode pada file app.component.ts dengan code sebagai berikut

![19](https://user-images.githubusercontent.com/62319995/78966600-80ebc780-7b2a-11ea-8359-00ecbf31f17c.JPG)

6. Menampilkan data
Menampilkan data pada tahap ini adalah menampilkan data yang sebenarnya(ada pada Mysql database). Cara untuk menampilkannya adalah sebagai berikut :
* a. Menambahkan kode trigger pada tombol yang akan membuka dialog detail alamat pada file app.component.html

![20](https://user-images.githubusercontent.com/62319995/78966604-821cf480-7b2a-11ea-8bd1-5eb84c3a18e8.JPG)

* b. Menambahkan kode pada file app.component.ts menjadi seperti di bawah ini

![21](https://user-images.githubusercontent.com/62319995/78966611-82b58b00-7b2a-11ea-93a7-0501ea059493.JPG)

* c. Menambahkan kode pada file detail-alamat.component.ts seperti di bawah ini

![22](https://user-images.githubusercontent.com/62319995/78966612-83e6b800-7b2a-11ea-849e-61119a589087.JPG)

* d. Mengubah dan menyesuaikan kode pada file detail-alamat.component.html seperti di bawah ini

![23](https://user-images.githubusercontent.com/62319995/78966621-85b07b80-7b2a-11ea-9cf8-dfe78e40287c.JPG)

7. Memperbarui data
Agar dapat melakukan pembaruan data pada aplikasi Angular maka akan memodifikasi file tambah-alamat.component.ts, langkah-langkah yang harus dilakukan adalah sebagai berikut :
* a. Membuka file app.component.html dan memastikan tombol edit data sudah memuat perintah untuk membuka dialog

![24](https://user-images.githubusercontent.com/62319995/78966627-86e1a880-7b2a-11ea-84f4-0e9a84ee7f99.JPG)

* b. Menambahkan kode pada file app.component.ts seperti di bawah ini

![25](https://user-images.githubusercontent.com/62319995/78966631-8812d580-7b2a-11ea-88fe-9e9228decad2.JPG)

* c. Menambahkan kode pada file tambah-alamat.component.ts dengan kode di bawah ini

![26](https://user-images.githubusercontent.com/62319995/78966772-e3dd5e80-7b2a-11ea-8c16-a6243b4a7fb9.JPG)

* d. Menambahkan kode pada file app.component.ts dengan kode di bawah ini

![27](https://user-images.githubusercontent.com/62319995/78966777-e6d84f00-7b2a-11ea-996f-bd62a49a6dfa.JPG)

8. Menghapus data
Agar dapat melakukan hapus data maka diperlukan langkah-langkah sebagai berikut
* a. Memodifikasi kode konfirmasiHapus pada file app.component.ts dengan kode seperti di bawah ini

![28](https://user-images.githubusercontent.com/62319995/78966783-e8097c00-7b2a-11ea-8d8f-474d1ae82cf6.JPG)

* b. Pastikan bahwa tombol delete pada file app.component.html sudah dilengkapi dengan parameter "id" data

![29](https://user-images.githubusercontent.com/62319995/78966786-e93aa900-7b2a-11ea-9504-c2f773a5fd3c.JPG)

9. Mendistribusikan Aplikasi ke Website
Cara agar Aplikasi dapat di jalankan di dalam website adalah dengan melakukan langkah-langkah berikut ini:
* a. Menjalankan perintah "ng build --base-href ./" pada command prompt

![30](https://user-images.githubusercontent.com/62319995/78966789-e9d33f80-7b2a-11ea-8373-d124c5f95ff0.JPG)

* b. Perintah diatas akan membuat folder dist pada proyek Angular. Setelah itu potong dan pindahkan ke dalam folder htdocs pada XAMPP setelah itu ubah nama folder menjadi buku_alamat, berikut adalah isi dari folder tersebut

![31](https://user-images.githubusercontent.com/62319995/78966792-eb046c80-7b2a-11ea-8a4d-96f39c10cd6c.JPG)

Setelah melakukan langkah-langkah di atas maka kita dapat mengakses aplikasi Angular yang telah kita buat dengan mengakses alamat "https://localhost/buku-alamat/" pada browser kita, maka hasil nya adalah sebagai berikut ini
1. Menambah data

Untuk menambah data klik "Tambah Alamat"

![32](https://user-images.githubusercontent.com/62319995/78966933-4fbfc700-7b2b-11ea-9ab1-c020a93169e8.JPG)

Setelah itu akan muncul dialog Tambah Alamat, Isilah dengan data yang diinginkan

![33](https://user-images.githubusercontent.com/62319995/78966941-52bab780-7b2b-11ea-83ca-fadb620fd006.JPG)

Lalu, akan muncul alert seperti berikut ini saat data berhasil di tambahkan

![34](https://user-images.githubusercontent.com/62319995/78966943-53ebe480-7b2b-11ea-990a-0ae9757b0971.JPG)

Dan data baru yang telah di buat akan muncul pada list seperti di bawah ini
![35](https://user-images.githubusercontent.com/62319995/78966944-551d1180-7b2b-11ea-9ebf-01e5f3cca0bb.JPG)

2. Mengedit data

Untuk mengedit data, buka trigger di samping data yang akan di edit, kemudian klik "edit"

![36](https://user-images.githubusercontent.com/62319995/78966949-56e6d500-7b2b-11ea-884c-64fec2b4cddb.JPG)

Setelah itu edit data sesuai dengan yang diinginkan, dan klik "simpan", maka secara otomtis data akan muncul pada list daftar alamat dan juga tersimpan pada Mysql database.

![37](https://user-images.githubusercontent.com/62319995/78966950-58180200-7b2b-11ea-8817-493abfc9e71b.JPG)

3. Menhhapus data

Untuk menghapus data, buka trigger di samping data yang akan di hapus, kemudian klik "delete"

![38](https://user-images.githubusercontent.com/62319995/78966953-59492f00-7b2b-11ea-97d7-4095a218a60c.JPG)

Setelah itu, akan muncul dialog konfirmasi hapus, jika yakin untuk menghapus data, maka klik "ya, hapus!"

Setelah itu, secara otomtis data akan terhapus pada list daftar alamat dan juga terhapus pada Mysql database.

![39](https://user-images.githubusercontent.com/62319995/78966961-5b12f280-7b2b-11ea-873b-71307a169a08.JPG)


![40](https://user-images.githubusercontent.com/62319995/78966964-5c441f80-7b2b-11ea-82ea-52350d9aa0e3.JPG)

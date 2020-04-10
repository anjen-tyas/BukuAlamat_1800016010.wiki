Pada praktikum kali ini, kami ditugaskan untuk membuat project baru dengan nama "Buku Alamat", langkah-langkah yang digunakan pada pembuatan project kali ini adalah sebagai berikut :
1. Langkah pertama membaut project baru dengan perintah "ng new Buku-Alamat" pada NodeJS command prompt seperti di bawah ini.
![3](https://user-images.githubusercontent.com/62319995/78631507-cb6d0a00-78c6-11ea-9ce3-4823a37850ad.JPG)

2. Setelah itu masuk ke dalam folder Buku-Alamat dengan perintah "cd Buku-Alamat", setelah itu jalankan perintah "ng serve" yang akan membuat sistem Angular membuat server portable yang dapat diakses pada domain localhost dengan port 4200.
![4](https://user-images.githubusercontent.com/62319995/78631515-ce67fa80-78c6-11ea-8955-94e444961ffd.JPG)

3. Lalu, memasang template pada project, dengan perintah "ng add @angular/material" seperti dibawah ini, selain memasang template kita juga dapat memilih tema yang telah di sediakan.
![5](https://user-images.githubusercontent.com/62319995/78631598-feaf9900-78c6-11ea-8578-e2148405294b.JPG)

4. dengan mengikuti langkah-langkah yang telah dituliskan pada link yang dibagi bapak dosen, maka hasil codingan pada project saya adalah sebagai berikut :
* app.module.ts
![1](https://user-images.githubusercontent.com/62319995/78631664-2b63b080-78c7-11ea-8dfc-b7952ba7f3aa.JPG)
![2](https://user-images.githubusercontent.com/62319995/78631669-2dc60a80-78c7-11ea-8c1e-876103cf1134.JPG)

* app.component.html
![6](https://user-images.githubusercontent.com/62319995/78631795-741b6980-78c7-11ea-867b-cf96ca86e82b.JPG)
![7](https://user-images.githubusercontent.com/62319995/78631787-6fef4c00-78c7-11ea-81cb-501982d45c51.JPG)
![8](https://user-images.githubusercontent.com/62319995/78631791-7251a600-78c7-11ea-959e-85a167b1c05b.JPG)

* app.component.ts
![9](https://user-images.githubusercontent.com/62319995/78631894-b5ac1480-78c7-11ea-917b-f0d2c21968b7.JPG)
![10](https://user-images.githubusercontent.com/62319995/78631900-b80e6e80-78c7-11ea-9d93-620178f5687b.JPG)

* app.component.css
![25](https://user-images.githubusercontent.com/62319995/78632111-5a2e5680-78c8-11ea-8d0b-9cd53893f808.JPG)

5. Selain itu untuk membuat form tambah-alamat, detail-alamat, dialog-konfirmasi maka gunakan perintah :
* ng generate component tambah-alamat
![11](https://user-images.githubusercontent.com/62319995/78632138-6f0aea00-78c8-11ea-89bf-3b9e71a8ec24.JPG)

* ng generate component detail-alamat
![12](https://user-images.githubusercontent.com/62319995/78632147-716d4400-78c8-11ea-8337-3a62458996f2.JPG)

* ng generate component dialog-konfirmasi
![13](https://user-images.githubusercontent.com/62319995/78632149-7205da80-78c8-11ea-8ecf-3c2ea55a8edd.JPG)

6. Dan dengan mengikuti langkah-langkah yang telah dituliskan pada link yang dibagi bapak dosen, maka hasil codingan pada project saya adalah sebagai berikut :
* tambah-alamat.component.html
![15](https://user-images.githubusercontent.com/62319995/78632188-8fd33f80-78c8-11ea-921c-034f40262d7a.JPG)
![16](https://user-images.githubusercontent.com/62319995/78632190-92359980-78c8-11ea-872d-131d42086a7b.JPG)

* tambah-alamat.component.ts
![14](https://user-images.githubusercontent.com/62319995/78632218-ab3e4a80-78c8-11ea-9970-a29fec0d18a6.JPG)

* detail-alamat.component.html
![17](https://user-images.githubusercontent.com/62319995/78632261-c741ec00-78c8-11ea-9cd9-b6185fc2efed.JPG)

* dialog-konfirmasi.component.html
![18](https://user-images.githubusercontent.com/62319995/78632264-c7da8280-78c8-11ea-8357-049caec23a2c.JPG)

* dialog-konfirmasi.component.ts
![19](https://user-images.githubusercontent.com/62319995/78632255-c4df9200-78c8-11ea-8fb3-3dfe1a287de8.JPG)

7. Setelah itu, maka tampilan akan menjadi seperti ini
* Halaman Depan
![20](https://user-images.githubusercontent.com/62319995/78632402-1be56700-78c9-11ea-89ba-ab6dba55d6a8.JPG)

* Pop Up Tambah Alamat
![21](https://user-images.githubusercontent.com/62319995/78632425-2e5fa080-78c9-11ea-9c0c-951ef9d2aa8e.JPG)

* Pop Up Detail Alamat

![22](https://user-images.githubusercontent.com/62319995/78632437-36b7db80-78c9-11ea-9d8d-2bbfda52ce39.JPG)
![23](https://user-images.githubusercontent.com/62319995/78632438-37e90880-78c9-11ea-8254-7fb00b433692.JPG)

* Pop Up Hapus Data

![22](https://user-images.githubusercontent.com/62319995/78632437-36b7db80-78c9-11ea-9d8d-2bbfda52ce39.JPG)
![24](https://user-images.githubusercontent.com/62319995/78632433-34ee1800-78c9-11ea-8a0d-3ae535766caa.JPG)

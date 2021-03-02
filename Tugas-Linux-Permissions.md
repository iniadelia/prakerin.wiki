Buat user, folder, group masing-masing di server minimal 3 dan ubah permission file menjadi:

1. chmod g+w filename
2. chmod g-w filename
3. chmod o+w filename
4. chmod o-rwx foldername

Didalam Linux kita akan menemukan 3 jenis atau kelas berbeda, yaitu:

   **Owner** : Pengguna yang membuat dan memiliki file / direktori

   **Group** : Semua pengguna yang merupakan anggota dalam grup yang sama

   **Others** : Semua pengguna lainnya dalam sistem yang bukan owner atau member dari sebuah group

Perintah yang bisa dilakukan di dalam Linux adalah:

   **Read** = **r** = memberikan kepada group / user untuk hanya sekedar membaca / melihat.

   **Write** = **w** = memberikan kepada group / user untuk bisa menulis file tersebut.

   **Executable** = **x** = memberikan kepada group / user untuk bisa mengeksekusi file tersebut.

Didalam chmod yang berbasis linux chmode nya harus berupa angka – angka, dan setiap angka – angka tersebut mempunya arti. berikut daftar arti dari angka – angka tersebut :

0 = —

1 = 

2 = -w-

3 = -wx

4 = r–

5 = r-x

6 = rw-

7 = rwx


**1. User, folder, group yang ke 1:** 

1. Pertama kalian login pada debian kalian, setekah itu kita membuat user baru terlebih dahulu dengan menggunakan perintah **useradd namauser**

    contoh: **useradd adel**

![](https://github.com/iniadelia/prakerin/blob/main/A.png)

2. Kemudian kita buat group baru dengan menggunakan perintah **groupadd**

    contoh: **groupadd prakerin1**

![](https://github.com/iniadelia/prakerin/blob/main/2.png)

3. Setelah itu kita buat folder baru dengan menggunakan perintah **mkdir namafolder**

    contoh: **mkdir PRAKERIN1**

![](https://github.com/iniadelia/prakerin/blob/main/b.png)

4. Jika sudah lalu kita daftarkan folder tersebut sebagai home direktori dari user yang telah di buat dengan menggunakan perintah **usermod -a namauser -d namafolder -G namagroup**

    contoh: **usermod -a adel -d PRAKERIN1 -G prakerin1**
  
![](https://github.com/iniadelia/prakerin/blob/main/c.png)

5. Langkah selanjutnya kita bisa lihat daftar user dan group dengan menggunakan perintah **cat /etc/apt/group**

![](https://github.com/iniadelia/prakerin/blob/main/5.png)

Dan akan menampilkan tampilan seperti berikut

![](https://github.com/iniadelia/prakerin/blob/main/6.png)

6. Kemudian untuk membuat file di dalam folder dengan cara kalian masuk terlebih dahulu ke folder yang tadi kita buat dengan menggunakan perintah **cd namafolder**

    contoh: **cd PRAKERIN1**

kemudian kalian masukkan perintah **touch namafile.txt** untuk membuat file dan kalian bia membuat nya sesuai yang kalian inginkan.

  contoh: **touch laporan_adel.txt**

dan apabila kalian ingin mengecek file yang telah kalian buat kalian bisa mengunakan perintah **ls**

Atau bisa juga dengan menggunakan perintah **ls-lah** perintah ini bisa kalian gunakan apabila kalian ingin mengeceknya lebih detail.

![](https://github.com/iniadelia/prakerin/blob/main/7.png) 

7. Kemudian kita ubah Permission file sebelumnya dengan menggunakan perintah **chmod g+w filename**

     contoh:  **chmod g+w laporan_adel.txt**
              **chmod g-w laporan_rara.txt**

Kemudian masukkan perintah **ls -lah** untuk menampilkan hasil secara detail.

![](https://github.com/iniadelia/prakerin/blob/main/24.png)

8.  Kemudian kita ubah kepemilikan File/Folder ke user lain dengan menggunakan  perintah chown dan masukkan perintah ls untuk mengecek nya lebih detail.

   Perintah: **chown -R user :group namafile**

   Contoh: **chown -R adel:prakerin1 laporan_adel.txt**

Dan bisa di lihat bahwa kepemilikan sudah berubah menjadi milik user adel.

![](https://github.com/iniadelia/prakerin/blob/main/chwon.png)

9. Kemudian kita lakukan pengujian dengan cara:

   * Masukkan perintah **su namauser**
   * Lalu perintah **nano namafile**
   * Jika sudah klik press **enter to continue**

![](https://github.com/iniadelia/prakerin/blob/main/26.png)

Setelah itu akan menampilkan tampilan sebagai berikut, dan bisa di lihat  ada pemberitahuan bahwa laporan_adel bisa di tulis dan di simpan oleh user laura.

![](https://github.com/iniadelia/prakerin/blob/main/27.png)

11.  Disini saya ubah kepemilikan File/Folder ke user lain.

  Perintah: **chown -R user :group namafile**

  Contoh: **chown -R rara:prakerin1 laporan_yurina.txt**

Dan bisa di lihat bahwa kepemilikan sudah berubah menjadi milik user rara.

![](https://github.com/iniadelia/prakerin/blob/main/61.png)

11. Kemudian kita lakukan pengujian lagi dengan cara:

   * Masukkan perintah **su namauser**
   * Lalu perintah **nano namafile**
   * Jika sudah klik press **enter to continue**

![](https://github.com/iniadelia/prakerin/blob/main/62.png)

Setelah itu akan menampilkan tampilan sebagai berikut, dan bisa di lihat  ada pemberitahuan bahwa **'file laporan_yurina.txt not unwritable'**

![](https://github.com/iniadelia/prakerin/blob/main/63.png)

Dan saat ingin di simpan memunculkan pemberitahuan **'ERROR Writing laporan_yurina.txt'** ini menandakan bahwa  user adel tidak bisa mengedit dan menulis laporan ini dan hanya bisa mengakses atau melihat. kecuali user root memberi akses kepada user adel untuk menulis.

![](https://github.com/iniadelia/prakerin/blob/main/64.png)


**2. User, folder, group yang kedua:**

1. Masukkan perintah **useradd namauser**

    contoh: **useradd anggit**

![](https://github.com/iniadelia/prakerin/blob/main/g.png)

2. Kemudian kita buat group baru dengan menggunakan perintah **groupadd**

    contoh: **groupadd prakerin2**

![](https://github.com/iniadelia/prakerin/blob/main/h.png)

3. Setelah itu kita buat folder baru dengan menggunakan perintah **mkdir namafolder**

    contoh: **mkdir PRAKERIN2**

![](https://github.com/iniadelia/prakerin/blob/main/i.png)

4. Kemudian Masukkan perintah **usermod -a namauser -d namafolder -G namagroup**

contoh: **usermod -a anggit -d PRAKERIN1 -G prakerin2**

![](https://github.com/iniadelia/prakerin/blob/main/Screenshot_1.png)

5. Langkah selanjutnya kita bisa lihat daftar user dan group dengan menggunakan perintah **cat /etc/apt/group**

![](https://github.com/iniadelia/prakerin/blob/main/j.png)

Dan akan menampilkan tampilan seperti berikut

![](https://github.com/iniadelia/prakerin/blob/main/k.png)

6. Kemudian Maasukan perintah **cd namafolder**

    contoh: **cd PRAKERIN2**

Dan masukkan perintah **touch namafile.txt**

 contoh: **touch laporan_anggit.txt** 

Kalian bisa mengunakan perintah **ls** Atau bisa juga dengan menggunakan perintah **ls-lah** perintah ini bisa kalian gunakan apabila kalian ingin mengeceknya lebih detail. 

![](https://github.com/iniadelia/prakerin/blob/main/l.png)

7. Kemudian kita ubah Permission file sebelumnya dengan menggunakan perintah **chmod o+w filename**

contoh:  **chmod o+w laporan_anggit.txt**

Kemudian masukkan perintah **ls -lah** untuk menampilkan hasil secara detail

![](https://github.com/iniadelia/prakerin/blob/main/Screenshot_1.png)

8.  Kemudian kita ubah kepemilikan File/Folder ke user lain dengan menggunakan  perintah chown dan masukkan perintah **ls** untuk mengecek nya lebih detail.

Perintah: **chown -R user :group namafile**

Contoh: **chown -R anggit:prakeri2 1 laporan_daffa.txt**

Dan bisa di lihat bahwa kepemilikan sudah berubah menjadi milik user anggit.

![](https://github.com/iniadelia/prakerin/blob/main/y.png)

9. Kemudian kita lakukan pengujian dengan cara:

   * Masukkan perintah **su namauser**
   * Lalu perintah **nano namafile**
   * Jika sudah klik press **enter to continue**

![](https://github.com/iniadelia/prakerin/blob/main/66.png)

Setelah itu akan menampilkan tampilan sebagai berikut, dan bisa di lihat  ada pemberitahuan bahwa **'file laporan_daffa.txt not unwritable'**

![](https://github.com/iniadelia/prakerin/blob/main/67.png)

Dan saat ingin di simpan memunculkan pemberitahuan **'ERROR Writing laporan_daffa.txt'** ini menandakan bahwa  user fathan tidak bisa mengedit dan menulis laporan ini dan hanya bisa mengakses atau melihat. kecuali user root memberi akses kepada user fathan untuk menulis.

![](https://github.com/iniadelia/prakerin/blob/main/68.png)


**3. User, folder, group yang ketiga:**

1. Masukkan perintah **useradd namauser**

    contoh: **useradd hezran**

![](https://github.com/iniadelia/prakerin/blob/main/m.png)

2. Kemudian kita buat group baru dengan menggunakan perintah **groupadd**
    
   contoh: **groupadd prakerin3**

![](https://github.com/iniadelia/prakerin/blob/main/n.png)

3. Setelah itu kita buat folder baru dengan menggunakan perintah **mkdir namafolder**

    contoh: **mkdir PRAKERIN3**

![](https://github.com/iniadelia/prakerin/blob/main/o.png)

4. Kemudian Masukkan perintah **usermod -a namauser -d namafolder -G namagroup**

contoh: **usermod -a hezran -d PRAKERIN3 -G prakerin3**

![](https://github.com/iniadelia/prakerin/blob/main/p.png)

5. Langkah selanjutnya kita bisa lihat daftar user dan group dengan menggunakan perintah **cat /etc/apt/group**

![](https://github.com/iniadelia/prakerin/blob/main/q.png)

Dan akan menampilkan tampilan seperti berikut

![](https://github.com/iniadelia/prakerin/blob/main/r.png)

6. Kemudian Maasukan perintah **cd namafolder**

    contoh: **cd PRAKERIN3**

Dan masukkan perintah **touch namafile.txt**

 contoh: **touch laporan_hezran.txt** 

Kalian bisa mengunakan perintah **ls** Atau bisa juga dengan menggunakan perintah **ls-lah** perintah ini bisa kalian gunakan apabila kalian ingin mengeceknya lebih detail. 

![](https://github.com/iniadelia/prakerin/blob/main/s.png)

7. Kemudian kita ubah Permission file sebelumnya dengan menggunakan perintah **chmod o-rwx filename**

contoh:  **chmod o-rwx laporan_hezran.txt**

Kemudian masukkan perintah **ls -lah** untuk menampilkan hasil secara detail

![](https://github.com/iniadelia/prakerin/blob/main/z.png)

Kemudian kita ubah kepemilikan File/Folder ke user lain dengan menggunakan  perintah chown dan masukkan perintah **ls** untuk mengecek nya lebih detail.

Perintah: **chown -R user :group namafile**

Contoh: **chown -R hezran:prakerin3 1 laporan_usman.txt**

Dan bisa di lihat bahwa kepemilikan sudah berubah menjadi milik user hezran

![](https://github.com/iniadelia/prakerin/blob/main/70.png)

9. Kemudian kita lakukan pengujian dengan cara:

   * Masukkan perintah **su namauser**
   * Lalu perintah **nano namafile**
   * Jika sudah klik **press enter to continue**
![](https://github.com/iniadelia/prakerin/blob/main/71.png)

Setelah itu akan menampilkan tampilan sebagai berikut, dan bisa di lihat  ada pemberitahuan bahwa **'file laporan_usman.txt not unwritable'**

![](https://github.com/iniadelia/prakerin/blob/main/72.png)

Dan saat ingin di simpan memunculkan pemberitahuan **'ERROR Writing laporan_usman.txt'** ini menandakan bahwa  user naufal tidak bisa mengedit dan menulis laporan ini dan hanya bisa mengakses atau melihat. kecuali user root memberi akses kepada user naufal untuk menulis.

![](https://github.com/iniadelia/prakerin/blob/main/73.png)

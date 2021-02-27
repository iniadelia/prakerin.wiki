**Linux** adalah sistem operasi yang sudah tidak asing lagi sekarang ini. Sistem operasi ini kebanyakan menggunakan teks perintah untuk melakukan instalasi, memindahkan dan menyalin file, atau mengoperasikannya. Ada banyak Perintah Linux tetapi ada dua perintah yang sering dipakai penting untuk diketahui yaitu CHMOD dan CHOWN.

CHMOD dan CHOWN ini banyak digunakan untuk mengatur hak akses dan kepemilikan file dan folder di dalam Linux. Sekilas, dua perintah itu mempunya fungsi yang sama, padahal tidak. 

Didalam Linux kita akan menemukan 3 jenis atau kelas berbeda, yaitu:

**Owner** : Pengguna yang membuat dan memiliki file / direktori.

**Group**: Semua pengguna yang merupakan anggota dalam grup yang sama.

**Others** : Semua pengguna lainnya dalam sistem yang bukan owner atau member dari sebuah group.


**A. CHMOD**

**Chmod**merupakan perintah di Linux yang namanya berasal dari kata change mode (ubah mode). Perintah ini digunakan untuk mengubah mode dari file atau folder.

Ada tiga jenis hak akses yang biasanya dipakai chmod beserta simbolnya, yaitu:

**Read**= **r**= memberikan kepada group / user untuk hanya sekedar membaca / melihat.

**Write**= **w** = memberikan kepada group / user untuk bisa menulis file tersebut.

**Executable** = **x** = memberikan kepada group / user untuk bisa mengeksekusi file tersebut.

Umumnya ketmenggunakan perintah chmod menggunakan angka untuk mendeklarasikan tipe hak akses yang diinginkan.

Numerik          Karakter            Penjelasan


0                           ---                No permission


1                           -                         Execute


2                         -w-                         Write


3                         -wx                Write and Execute


4                           r-                        Read


5                           r-x                Read and Execute


6                           rw-               Read and Write


7                          rwx           Read, Write, and Execute


Atau 7 berasal dari 1+2+4 yang artinya 1 (execute), 2 (write), 4 (read) jadi 7 menjadi (execute, write, dan read).

Contoh:

1. Pertama kalian bisa login dulu pada debian yang sebelumnya sudah kalian install, Kemudian kalian masuk ke direktori atau foder yang telah kalian buat sebelumnya.
        
   Perintah: **cd namafolder**
  
   Contoh: **cd linux**

Kemudian kalian kelikkan perintah **ls -lah** untuk melihat detail apa saja yang terdapat dalam folder tesebut.

   ![](https://github.com/iniadelia/prakerin/blob/main/1.png)

2. Kemudian selanjutnya kita masukkan peritah Chmod

   Perintah: **chmod 755 namafile**
        
   Contoh: **chmod 755 debian.txt**

Dan masukkan perintah **ls -lah** untuk mengeceknya, bisa di lihat telah berubah.

   ![](https://github.com/iniadelia/prakerin/blob/main/2.png)

3. Oke jika masih bingung, kita beri conton lagi dengan mengubah permission linux menjadi 543.
    
   Perintah: **chmod 543 namafile**
   
   Contoh: **chmod 543 linux.txt**

Dan tidak lupa masukkan perintah **ls -lah** untuk melihat atau mengecek perubahnnya.

   ![](https://github.com/iniadelia/prakerin/blob/main/4.png)


**B. Chown**

**Chown** merupakan perintah di Linux yang berasal dari singkatan dari change owner (ubah mode). Perintah ini digunakan untuk mengubah kepemilikan pada suatu file atau folder kepada user tertentu. Tujuannya adalah supaya hanya user yang mempunyai file atau folder itu yang bisa membukanya.

Contoh:

1. Pertama kita masuk ke Direktori atau folder yang telah kita buat sebelumnya.
        
   Perintah: **cd namafolder**
  
   Contoh: **cd linux** 

Kemudian masukkan perintah chown
        
   Perintah: **chown -R user:group namafile.txt**

   Contoh: **chown -R adel:prakerin1  debian.txt**

Masukkan perintah **ls -lah** untuk menegeceknya. dan bisa dilihat kepemiikan telah berubah.

   ![](https://github.com/iniadelia/prakerin/blob/main/5.png)

2. Kemudian kita lakukan pengujian untuk hak akses tersebut.

   -Masukkan perintah **su namauser** (untuk namauser kalian bisa gunakan nama lain). 

   -Masukkan perintah **nano namafile.txt** Contoh: **nano debian.txt**

   -Dan tekan **Enter**.

   ![](https://github.com/iniadelia/prakerin/blob/main/5.png)

3. Dan akan menampilkan tampilan dimana ada pemberitahuan bahwa **File'debian.txt'is unwritable** yang berarti user laura tidak di berikan akses untuk menulis di dalam file tersebut.

   ![](https://github.com/iniadelia/prakerin/blob/main/6.png)

Jika sudah tekan **Ctrl + O --> Ctrl + X --> Y**

Kita coba untuk menulis dan ada pemberitahuan **'Error Writing debian.txt:Permission danied'** yang berarti tidak di berikan izin untuk user tersebut.

   ![](https://github.com/iniadelia/prakerin/blob/main/7a.png)

4. Selanjutnya kita lihat apakah kalimat yang kita ketik tersebut muncul atau tidak dengan            

   Perintah **cat namafile.txt**

   Contoh : **cat debian.txt**
    
Jika tampilan seperti dibawah ini maka permission 755 / -rwxr-xr-x menandakan bahwa:

   ![](https://github.com/iniadelia/prakerin/blob/main/8.png)

   * User / pemilik dapat membaca, menulis dan dapat mengeksekusi. 

   * Group dapat mengeksekusi dan membaca.

   * Other hanya dapat mengeksekusi

5. Contoh lainnya sebagai berikut. kalian bisa masuk kedalam folder yang yang telah ada filenya yang sudah kalian buat terlebih dahuli. 
       
   Perintah : **cd namafolder**  
    
   Contoh : **cd linux**

Kemudian ketik perintah chown
        
   Perintah: **chown -R user:group namafile.txt**
   
   Contoh: **chown -R laura:prakerin1  linux.txt**

Lakukan pengecekkan dengan perintah **ls -lah** dan dapat dilihat bahwa disitu tertulis permissionnya -r -xr---wx yang mengartikan:

   * User / pemilik hanya dapat membaca.

   * Group hanya dapat membaca, dan mengeksekusi. 

   * Other tidak dapat membaca, hanya dapat menulis dan dapat mengeksekusi. 

   ![](https://github.com/iniadelia/prakerin/blob/main/9.png)

6. Kemudian kita lakukan pengujian :

   -Masukkan perintah **su namauser** Disini user anggit merupakan user dari group2 dimana user anggit bukan termasuk group prakerin1.

   -Masukkan perintah **nano namfile.txt** Contoh: **nano linux.txt**

   -kemudian tekan **Enter**

   ![](https://github.com/iniadelia/prakerin/blob/main/10.png)

7. Disini ada pemberitahuan **'Error reading Training_K1.txt: Permission danied'** yang mengartikan bahwa permission denied,berarti tidak diberikan izin untuk user tersebut

Kita coba untuk mengetik kalimat apa saja, setelah tekan **Ctrl + O --> Ctrl + X --> Y** 

   ![](https://github.com/iniadelia/prakerin/blob/main/11.png)

8. Kemudian kita lihat apakah kalimat yang kita ketik tersebut muncul atau tidak dengan
        
   Perintah: **cat namafile.txt**
        
   Contoh : **cat linux.txt**

   ![](https://github.com/iniadelia/prakerin/blob/main/12.png)

Jika tampilan seperti dibawah ini maka permission 543/ permissionnya -r -xr---wx yang mengartikan:

   -User / pemilik hanya dapat membaca.

   -Group hanya dapat membaca, dan mengeksekusi. 

   -Other tidak dapat membaca, hanya dapat menulis dan dapat mengeksekusi.

   ![](https://github.com/iniadelia/prakerin/blob/main/13.png)
**FTP (File Transfer Protocol)** adalah internet service yang dirancang untuk membuat sambungan ke server internet tertentu atau komputer, sehingga user dapat mengirimkan file ke komputer (download) atau mengirimkan file ke server (upload). 

  * FTP saat ini banyak digunakan untuk melakukan pertukaran data, Karena lebih mudah daripada menggunakan perangkat kabel atau fisik.

Sebelum melakukan konfigrasi, Install WinSPC terlebih dahulu untuk melakukan pengujian. WinSPC dapat didownload di [https://winscp.net/eng/download.php](https://winscp.net/eng/download.php)

**Langkah-langkah Konfigurasi**

1.Pertama masuk ke debian dan login sebagai user root dan masukkan perintah **su**

  ![](https://github.com/iniadelia/prakerin/blob/main/c1.png)

2. Kemudian siapkan repository terlebih dahulu pada **nano etc/apt/sources.list**

  ![](https://github.com/iniadelia/prakerin/blob/main/c2.png)

  Dan masukan Repository.

  ![](https://github.com/iniadelia/prakerin/blob/main/c3.png)
    
   Kemudian update dengan **apt-get update**

   ![](https://github.com/iniadelia/prakerin/blob/main/c4.png)

3. Setelah itu install paket ProFTP dengan perintah **apt-get install proftpd**

   ![](https://github.com/iniadelia/prakerin/blob/main/c5.png)  

4. Setelah itu Buatlah user baru untuk mengakses FTP, Dan buatlah password, setelah itu tekan enter saja pada bagian selanjutnya, Jika sudah ketik **y**

    Perintah: **adduser namauser** 

    Contoh: **adduser del**

   ![](https://github.com/iniadelia/prakerin/blob/main/c6.png)  

5. Setelah itu pindah ke direktori protpd dengan menggunakan perintah **cd /etc/proftpd**

   ![](https://github.com/iniadelia/prakerin/blob/main/c7.png)  

6. Kemudian buat direktori baru dengan menggunakan perintah:

    Perintah: **mkdir namafolder**

    Contoh: **mkdir ftpserveradel**

   ![](https://github.com/iniadelia/prakerin/blob/main/c8.png)

7. Setelah itu ubah Permission nya.
    
   Perintah: **chmod 655 namafolder**
    
   Contoh: **chmod 655 ftpserveradel**

   ![](https://github.com/iniadelia/prakerin/blob/main/c9.png)

8. Kemudian buat group baru.

   Perintah: **addgroup namagroup**
 
   Contoh: **addgroup prakerinadel**
  
   ![](https://github.com/iniadelia/prakerin/blob/main/c10.png)

9. Restart FTP dengan menggunakan perintah **systemctl restart proftpd**

   ![](https://github.com/iniadelia/prakerin/blob/main/c11.png)

10. Kemudian cek status FTP sudah running atau belum dengan menggunakan perintah **systemctl status proftpd**

   ![](https://github.com/iniadelia/prakerin/blob/main/c12.png)


**Pengujian**

11. Pertama buka WinSPC yang sebelumnya sudah terinstall, 

   * Lalu login dengan memasukkan **ip address** pada bagian **hostname**

   * Dan masukkan **username** dan **password** yang telah di buat.

  ![](https://github.com/iniadelia/prakerin/blob/main/c13.png)

   Kemudian masukkan password kembali untuk masuk ke session tersebut.

   ![](https://github.com/iniadelia/prakerin/blob/main/c15.png)

12. Kemudian transfer file dari file manager kita ke FTP server dengan cara men-drag file nya.

   ![](https://github.com/iniadelia/prakerin/blob/main/c16.png)

   Setelah itu klik ok untuk mentransfer filenya.

   ![](https://github.com/iniadelia/prakerin/blob/main/c17.png)

13. Setelah itu buka FTP server pada browser dengan menuliskan  **ftp://ipaddress**
   
   * Login dengan mengisikan **username** dan **password** yang telah di buat.

   ![](https://github.com/iniadelia/prakerin/blob/main/c18.png)

14. Kemudian akan menampilkan tampilan sebagai berikut, dan download file tersebut dengan meng-klik file tersebut.

   ![](https://github.com/iniadelia/prakerin/blob/main/19.png)

15. Dan file tersebut sudah tersimpan .

    ![](https://github.com/iniadelia/prakerin/blob/main/c22.png)

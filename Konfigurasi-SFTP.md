**SFTP (SSH File Transfer Protocol)** atau Secure File Transfer Protocol Tool ini adalah sistem protokol yang terpisah dari FTP, tapi bekerja menggunakan cara yang sama. 

   * Tujuan SFTP adalah untuk mengamankan pengiriman atau pertukaran informasi antara server dengan klien.

Sesuai dengan kepanjangannya, SFTP adalah bagian dari SSH (Secure Shell). 
Perbedaan SFTP dengan FTP terletak pada bagian Port dan Keamanan. 

   * Pada bagian port, SFTP menggunakan port 22 sedangkan FTP menggunakan port 21.
   * Pada bagian keamanan, file yang terkirim melalui SFTP akan ter-enkripsi jadi lebih aman sedangkan file yang terkirim melalui FTP tidak ter-enkripsi.

**Langkah-langkah Konfigurasi**

1. Pertama masuk ke debian dan login sebagai user root dan masukkan perintah **su.**

  ![](https://github.com/iniadelia/prakerin/blob/main/b1.png)

2. Kemudian buatlah group.

   Perintah: **groupadd namagroup**

   Contoh: **group sftp_server**

  ![](https://github.com/iniadelia/prakerin/blob/main/b2.png)

3. Setelah itu user baru.

   Perintah: **adduser linux**

   Contoh: **adduser linux**
  
  ![](https://github.com/iniadelia/prakerin/blob/main/b3.png)

Dan buat user kedua     

  ![](https://github.com/iniadelia/prakerin/blob/main/b4.png)

4. Setelah itu masukkan user kedalam group yang sudah di buat.

   Perintah: **usermod -a -G namagroup namauser**

   Contoh: **usermod -a -G sftp_server linux**

  ![](https://github.com/iniadelia/prakerin/blob/main/b5.png)

5. Kemudian masukkan perintah **cat /etc/group** untuk mengecek apakah user telah masuk atau belum.

  ![](https://github.com/iniadelia/prakerin/blob/main/b6.png)

Dan bisa dilihat bahwa user telah masuk ke dalam group. 

   ![](https://github.com/iniadelia/prakerin/blob/main/b7.png)

7. Setelah itu masuk ke direktori user yang telah di buat.

  Perintah: **cd /home/user**

  Contoh: **cd /home/linux**

Kemudian buat direktori baru.

  Perintah: **mkdir namafolder**

  Contoh: **mkdir sftp_linux**

lalu cek dengan menggunakan perintah **ls -lah** 

  ![](https://github.com/iniadelia/prakerin/blob/main/b8.png)

8. Kemudian ubah kepemilikan owner dan group pada direktori yang tadi di buat.

  Perintah: **chown user.group namafolder**

  Contoh: **chown linux.sftp_server sftp_linux**

  ![](https://github.com/iniadelia/prakerin/blob/main/b9.png)

9. Setelah itu berikan permission pada direcotry tersebut agar hanya anggota dari group itu saja yang dapat merubah dan mengoperasikan directori tersebut,berikan permission dengan perintah **chmod 775 namafile**.

chmod 775 berarti:

   * 7 pada digit pertama mengartikan bahwa owner di beberikan permission read,write dan excute.
   * 7 pada digit ke dua mengartikan bahwa  grup dan anggota nya deberikan permission read,write dan execute.
   * 5 pada digit ke tiga mengartikan bahwa other atau user lain hanya mendapatkan permission read dan excute.

  ![](https://github.com/iniadelia/prakerin/blob/main/b10.png)

10. Kemudian pindah ke direktori **/etc/ssh**, lalu cek apakah ada filename sshd_config.

  Perintah: **cd /etc/ssh**

  ![](https://github.com/iniadelia/prakerin/blob/main/b11.png)
        
11. Setelah itu buat backup file tersebut dengan perintah cp/copy.

    Perintah: **cp sshd_config sshd_config.backup**

   ![](https://github.com/iniadelia/prakerin/blob/main/b12.png)

12. Kemudian masuk ke perintah **nano sshd/-config.**

   ![](https://github.com/iniadelia/prakerin/blob/main/b13.png)

Dan Konfigurasi seperti gambar di bawah.

     Match Group namagrup

     X11Forwarding no

     Allowforwarding no
 
     ChrootDirectory /home

     ForceCommand internal-sftp

Jika sudah save dengan ctrl + x lalu y dan enter.

   ![](https://github.com/iniadelia/prakerin/blob/main/b14.png)

13. Selanjutnya Restart sshd dengan menggunakan perintah **systemctl restart sshd**.

   ![](https://github.com/iniadelia/prakerin/blob/main/b15.png)

14. Kemudian Cek sshd apakan sudah listen atau belum, Dengan menggunakan perintah **netstat -tulpen**.

   ![](https://github.com/iniadelia/prakerin/blob/main/b15a.png)

Dan dapat dilihat bahwa sshd telah listen.

   ![](https://github.com/iniadelia/prakerin/blob/main/b15b.png)

**Pengujian**

1. Pertama buka WinSCP, Pilih file protocol SFTP lalu masukan ip server, Login menggunakan user yang telah tadi dibuat dan yang telah dimasukan kedalam grup.

   ![](https://github.com/iniadelia/prakerin/blob/main/b16.png)

2. Kemudian masuk ke direktori yang telah di buat tadi dan coba lah upload file disana, Dengan cara men-drag file tersebut ke direktori atau folder.

   ![](https://github.com/iniadelia/prakerin/blob/main/b17.png)

Dan dapat dilihat bahwa file berhasil di tranfer.

    ![](https://github.com/iniadelia/prakerin/blob/main/b18png)

Dan bagaimana jika login dengan menggunakan user yang tidak tergabung dalam group, Apakah transfer file dapat berhasil atau tidak? Mari uji Coba.

1. Pertama buka WinSCP, Pilih file protocol SFTP lalu masukan ip server, Login menggunakan user yang telah tadi dibuat dan yang tidak tergabung dalam grup.

   ![](https://github.com/iniadelia/prakerin/blob/main/b19.png)

2. Kemudian masuk ke direktori yang telah di buat tadi dan coba lah upload file disana, Dengan cara men-drag file tersebut ke direktori atau folder.

   ![](https://github.com/iniadelia/prakerin/blob/main/b20.png)

3. Dapat dilihat **permission denied** yang berarti user yang bukan / tidak terdaftar dalam grup tersebut tidak dapat mentransfer file. Itulah fungsi mengubah kepemilikan group pada konfigurasi untuk membatasi user yang bisa mengakses direktori tersebut.

   ![](https://github.com/iniadelia/prakerin/blob/main/b21.png)


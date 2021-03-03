**SFTP (SSH File Transfer Protocol)** atau Secure File Transfer Protocol Tool ini adalah sistem protokol yang terpisah dari FTP, tapi bekerja menggunakan cara yang sama. 

   * Tujuan SFTP adalah untuk mengamankan pengiriman atau pertukaran informasi antara server dengan klien.

Sesuai dengan kepanjangannya, SFTP adalah bagian dari SSH (Secure Shell). 
Perbedaan SFTP dengan FTP terletak pada bagian Port dan Keamanan. 

   * Pada bagian port, SFTP menggunakan port 22 sedangkan FTP menggunakan port 21.
   * Pada bagian keamanan, file yang terkirim melalui SFTP akan ter-enkripsi jadi lebih aman sedangkan file yang terkirim melalui FTP tidak ter-enkripsi.

**Langkah-langkah Konfigurasi**

1. Pertama masuk ke debian dan login sebagai user root dan masukkan perintah **su.**


2. Kemudian buatlah group.

    Perintah: **groupadd namagroup**

    Contoh: **group sftp_server**


3. Setelah itu user baru.

    Perintah: **adduser linux**

    Contoh: **adduser linux**


Dan buat user kedua     

4.  Setelah itu masukkan user kedalam group yang sudah di buat.

    Perintah: **usermod -a -G namagroup namauser**

    Contoh: **usermod -a -G sftp_server linux**


5. Kemudian masukkan perintah **cat /etc/group** untuk mengecek apakah user telah masuk atau belum.

Dan bisa dilihat bahwa user telah masuk ke dalam group. 

7. Setelah itu masuk ke direktori user yang telah di buat.

    Perintah: **cd /home/user**

    Contoh: **cd /home/linux**

Kemudian buat direktori baru.

    Perintah: **mkdir namafolder**

    Contoh: **mkdir sftp_linux**

lalu cek dengan menggunakan perintah **ls -lah** 

8. Kemudian ubah kepemilikan owner dan group pada direktori yang tadi di buat.

    Perintah: **chown user.group namafolder**

    Contoh: **chown linux.sftp_server sftp_linux**


9. Setelah itu berikan permission pada direcotry tersebut agar hanya anggota dari group itu saja yang dapat merubah dan mengoprasikan directory tersebut,berikan permission dengan perintah chmod 775 namafile
chmod 775 berarti:

   * 7 pada digit pertama mengartikan bahwa owner debirikan permission read,write dan excute 
   * 7 pada digit ke dua mengartikan bahwa suatu grup dan anggota nya deberikan permission read,write dan execute
   * 5 pada digit ke tiga mengartikan bahwa suatu other atau user lain hanya mendapatkan permission read dan excute

10. Kemudian pindah ke direktori **/etc/ssh**, lalu cek apakah ada filename sshd_config.
      Perintah: cd /etc/ssh & ls -lah. 
        
11. Setelah itu buat backup file tersebut dengan perintah cp/copy.

   Perintah: cp sshd_config sshd_config.backup

12. Kemudian masuk ke perintah nano sshd/-config.

Dan Konfigurasi seperti gambar di bawah.
        Match Group namagrup

        X11Forwarding no

        Allowforwarding no

        ChrootDirectory /home

        ForceCommand internal-sftp

Jika sudah save dengan ctrl + x lalu y dan enter.


13. Selanjutnya Restart sshd dengan menggunakan perintah systemctl restart sshd

14. Kemudian Cek sshd apakan sudah listen atau belum, Dengan menggunakan perintah netstat -tulpen.

Dan dapat dilihat bahwa sshd telah listen.


Pengujian

1. Pertama buka WinSCP, Pilih file protocol SFTP lalu masukan ip server, Login menggunakan user yang telah tadi dibuat dan yang telah dimasukan kedalam grup.


2. Kemudian masuk ke directori yang telah di buat tadi dan coba lah upload file disana, Dengan cara men-drag file tersebut ke direktori atau folder.


Dan dapat dilihat bahwa file berhasil di tranfer.

Dan bagaimana jika login dengan menggunakan user yang tidak tergabung dalam group, Apakah transfer file dapat berhasil atau tidak? Mari uji Coba.

1. Pertama buka WinSCP, Pilih file protocol SFTP lalu masukan ip server, Login menggunakan user yang telah tadi dibuat dan yang tidak tergabung dalam grup.

2. Kemudian masuk ke directori yang telah di buat tadi dan coba lah upload file disana, Dengan cara men-drag file tersebut ke direktori atau folder.

3. Dapat dilihat bahwabisa dilihat permission denied yang berarti user yang bukan / tidak terdaftar dalam grup tersebut tifak dapat mentransfer file. Itulah fungsi mengubah kepemilikan group pada konfigurasi untuk membatasi user yang bisa mengakses direktori tersebut.



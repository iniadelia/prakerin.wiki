**Installasi Web Server Apache**

Alat dan bahan:
1. Aplikasi VirtualBox.
2. File ISO debian 9.5 DVD-1.
3. Debian 9.5 yang sudah terinstall.
4. Aplikasi Browser. 

**Langkah-langkah installasi:**
1. Pertama kalian buka Debian 9.5 yang sebelumnya sudah terinstall di VirtualBox. Kemudian kalian bisa login dengan Username dan Password, dan juga masukkan perintah **su** lalu masukkan password kembali.

   ![](https://github.com/iniadelia/prakerin/blob/main/1.png)

2. Setelah itu masukkan perintah **apt-get install apache2** untuk menginstall apache lalu ketik **y**.
  
   ![](https://github.com/iniadelia/prakerin/blob/main/2.png)

3. Kemudian akan ada perintah untuk memasukkan ISO Debian.

   ![](https://github.com/iniadelia/prakerin/blob/main/3.png)

4. Untuk memasukkan ISO Debian kalian bisa klik **device** lalu **optical drive** dan klik pada bagian ISO Debian 9.5, jika sudah kalian bisa klik **Enter** untuk melanjutkan proses installasi dan tunggu hingga proses nya selesai.
   
   ![](https://github.com/iniadelia/prakerin/blob/main/4.png)

5. Setelah itu masukkan perintah **apt-get install net-tools**.
   
   ![](https://github.com/iniadelia/prakerin/blob/main/5.png)

6. Lalu ketikkan perintah **ifconfig** untuk melihat IP Address pada debian yang saat ini kalian gunakan untuk menginstall Apache.
 
   ![](https://github.com/iniadelia/prakerin/blob/main/6.png)

7. Kemudian masukkan Perintah **cd /var/www/** untuk berpindah ke direktori tersebut, kemudian ketik **ls -lah** untuk menampilkan isi direktori tersebut.

   ![](https://github.com/iniadelia/prakerin/blob/main/7.png)

8. Lalu kalian bisa buat direktori baru, dan disini saya membuat direktori dengan nama file **prakerin**. dengan menggunakan perintah **mkdir -p prakerin**.

9. Kemudian masukkan perintah chmod -R 755_(nama file)_, karena disini nama file yang saya gunakan adalah prakerin maka perintahnya **chmod -R 755 prakerin**.

10. Selanjutnya kalian masuk ke direktori yang tadi telah kita buat dengan menggunakan perintah **cd prakerin** dan kalian buat file baru. disini saya membuat file baru dengan nama test dengan menggunakan perintah **touch test.txt**.

11. Lalu masuk ke file yang baru saja kita buat dengan menggunakan perintah **nano test.txt**.

12. Kemudian kalian bisa masukkan atau ketikkan apa saja yang kalian mau, misalnya saya menulis **prakerin Web Server**. Jika sudah kalian bisa simpan dengan tekan **ctrl+x -y -Enter**.

13. 

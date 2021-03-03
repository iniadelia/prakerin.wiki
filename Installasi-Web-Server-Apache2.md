**Installasi Web Server Apache**

Alat dan bahan:
1. Aplikasi VirtualBox.
2. File ISO debian 9.5 DVD-1.
3. Debian 9.5 yang sudah terinstall.
4. Aplikasi Remote Server Putty
5. Aplikasi Browser. 

**Langkah-langkah installasi:**
1. Pertama kalian buka Debian 9.5 yang sebelumnya sudah terinstall di VirtualBox. Kemudian kalian bisa login dengan Username dan Password, dan juga masukkan perintah **su** lalu masukkan password kembali.

![](https://github.com/iniadelia/prakerin/blob/main/e1.png)

2. setelah itu kalian buka Putty dan masukkan perintah **nano /etc/apt/sources.list**.

![](https://github.com/iniadelia/prakerin/blob/main/g1a.png)

3. Setelah itu kalian bisa isi repository seperti contoh di bawah ini. disini saya menggunakan repository kambing.ui dan kalian bisa copy di [Repository debian](https://www.linuxsec.org/2019/08/repository-lokal-debian-buster.html). Jika sudah kalian bisa simpan dengan tekan **ctrl+x -y -Enter**.

![](https://github.com/iniadelia/prakerin/blob/main/g1b.png)

Jika sudah kemudian kalian masukkan perintah **apt-get update** untuk meng update paket tersebut.

![](https://github.com/iniadelia/prakerin/blob/main/g1c.png)

4. Jika sudah kalian masukkan perintah **apt-get install apache2** untuk menginstall apache lalu ketik **y**.
  
![](https://github.com/iniadelia/prakerin/blob/main/g1.png)

5. Setelah itu masukkan perintah **apt-get install net-tools**.
   
![](https://github.com/iniadelia/prakerin/blob/main/g2.png)

6. Lalu kalian kembali ke Debian dan ketikkan perintah **ifconfig** untuk melihat IP Address pada debian yang saat ini kalian gunakan untuk menginstall Apache.
 
![](https://github.com/iniadelia/prakerin/blob/main/g3.png)

7. Kemudian kalian kembali lagi ke putty dan masukkan Perintah **cd /var/www/** untuk berpindah ke direktori tersebut, kemudian ketik **ls -lah** untuk menampilkan isi direktori tersebut.

![](https://github.com/iniadelia/prakerin/blob/main/g4.png)

8. Lalu kalian bisa buat direktori baru, dan disini saya membuat direktori dengan nama file **prakerin**. dengan menggunakan perintah **mkdir -p prakerin**.

![](https://github.com/iniadelia/prakerin/blob/main/g5.png)

9. Kemudian masukkan perintah chmod -R 755_(nama file)_, karena disini nama file yang saya gunakan adalah prakerin maka perintahnya **chmod -R 755 prakerin**.

![](https://github.com/iniadelia/prakerin/blob/main/g6.png)

10. Selanjutnya kalian masuk ke direktori yang tadi telah kita buat dengan menggunakan perintah **cd prakerin** dan kalian buat file baru. disini saya membuat file baru dengan nama test dengan menggunakan perintah **touch test.txt**.
   
![](https://github.com/iniadelia/prakerin/blob/main/g7.png)

11. Lalu masuk ke file yang baru saja kalian buat dengan menggunakan perintah **nano test.txt**.

![](https://github.com/iniadelia/prakerin/blob/main/g8.png)

12. Kemudian kalian bisa masukkan atau ketikkan apa saja yang kalian mau. misalnya saya menulis **prakerin Web Server**, Jika sudah kalian bisa simpan dengan tekan **ctrl+x -y -Enter**.

![](https://github.com/iniadelia/prakerin/blob/main/g9.png)

13. Selanjutnya kalian pindah direktori dengan perintah **cd /etc/apache2**, lalu **cd sites-available**. jika sudah kalian bisa masukkan perintah **ls -lah** untuk menampilkan file yang terdapat dalam direktori tersebut.

![](https://github.com/iniadelia/prakerin/blob/main/g10.png)

14. Lalu copy file **000-default.conf** dengan menggunakan nama yang berbeda. disini saya akan meng-copy dengan menggunakan nama **prakerin.conf**. untuk meng-copy nya kalian bisa menggunakan perintah **cp 000-default.conf prakerin.conf**. 

![](https://github.com/iniadelia/prakerin/blob/main/g11.png)

lalu buka file yang telah di copy tadi dengan menggunakan perintah **nano prakerin.conf**.

![](https://github.com/iniadelia/prakerin/blob/main/g12.png)

15. Selanjutnya kalian bisa menambahkan nama direktori yang telah di buat tadi pada bagian **document root**. karena tadi saya membuat dengan nama prakerin maka saya tambahkan **/prakerin** setelah **/html**. Jika sudah kalian bisa simpan dengan tekan **ctrl+x -y -Enter**.

![](https://github.com/iniadelia/prakerin/blob/main/g13.png)

16. Kemudian masukkan perintah **a2ensite parkerin.conf** untuk mengaktifkan vhost yang telah di buat pada apache.

![](https://github.com/iniadelia/prakerin/blob/main/g15.png)

17. Kemudian massukkan perintah **cd /var/www** untuk berpindah ke diktori**cd /var/www**. Lalu pindahkan direktori prakerin ke dalam folder html dengan menggunakan perintah **mv prakerin -t html** setelah itu ketikkan **ls -lah** untuk menampilkan isi direktori **/var/www**.

![](https://github.com/iniadelia/prakerin/blob/main/g14.png)

18. Selanjutnya kita masuk ke direktori **html** dengan menggunakan perintah **cd html** dan ketikkan perintah **ls -lah** untuk menampilkan isi direktori prakerin yang telah di pindahkan tadi. bisa dilihat di bawah ini bahwa direktori **prakerin** sudah ada dalam **cd html**.

![](https://github.com/iniadelia/prakerin/blob/main/g16.png)

19. Kemudian masukkan perintah **systemctl restart apache2** untuk merestart apache nya.

![](https://github.com/iniadelia/prakerin/blob/main/g17.png)

20. Setelah itu kalian bisa buka web browser, disini saya buka chrome kemudian kalian tulis IP Address seperti contoh saya menulis IP Address saya yaitu **192.168.43.7**, lalu chrome akan menampilkan tampilan sebagai berikut.

![](https://github.com/iniadelia/prakerin/blob/main/g18.png)

21. Kemudian setelah kalian ketik IP Address, kalian bisa tambahkan nama folder kalian setelah IP Address. seperti contoh disini saya menulis **192.168.43.7/prakerin/** lalu kalian klik file **test.txt** untuk melihat isi file tersebut.

![](https://github.com/iniadelia/prakerin/blob/main/g19.png)

22. Dan bisa di lihat WebServer apache telah berhasil di install.

![](https://github.com/iniadelia/prakerin/blob/main/g20.png)


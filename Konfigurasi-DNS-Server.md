**Domain Name Server** atau **DNS** adalah sebuah sistem yang menghubungkan Uniform Resource Locator (URL) dengan Internet Protocol Address (IP Address). 

   * Normalnya, untuk mengakses internet, Kita perlu mengetikkan IP Address sebuah website.
   * Namun dengan DNS Kita hanya perlu mengingat nama domain dan memasukkannya dalam address bar.

DNS adalah sistem yang meringkas kegiatan tersebut. DNS akan menerjemahkan domain tersebut ke dalam IP Address yang komputer pahami.

**Langkah-langkah Konfigurasi:**

1. Pertama masuk ke debian dan login sebagai user root dan masukkan perintah **su**

![](https://github.com/iniadelia/prakerin/blob/main/e1.png)

2. Kemudian siapkan repositori terlebih dahulu kemudian update dengan **apt-get update**

![](https://github.com/iniadelia/prakerin/blob/main/e2.png)

3. Setelah itu install paket bind9 dengan perintah **apt-get install bind9**

![](https://github.com/iniadelia/prakerin/blob/main/e3.png)  

4. Kemudian masukkan perintah **nano /etc/hostname** 

![](https://github.com/iniadelia/prakerin/blob/main/e4.png)

Dan edit file dengan mengisi hostname yang ingin dipakai untuk dns. 
Save dengan tekan **ctrl+x** lalu **y** lalu **enter**

![](https://github.com/iniadelia/prakerin/blob/main/e5.png)

5. Kemudian masuk ke file hosts dengan perintah **nano /etc/hosts** 

![](https://github.com/iniadelia/prakerin/blob/main/e6.png)

Kemudian edit  menjadi ip address dns dan juga hostname dns.

![](https://github.com/iniadelia/prakerin/blob/main/e7.png)

6. Ketikan perintah **nano /etc/network/interfaces**

![](https://github.com/iniadelia/prakerin/blob/main/e8.png)

Dan isi interface enp0s8 dengan ip address yang sesuai.

![](https://github.com/iniadelia/prakerin/blob/main/e9.png)

7. Setelah itu pindah ke direktori bind dengan menggunakan perintah **cd /etc/bind** dan masukkan perintah **ls** untuk melihat file yang ada.

![](https://github.com/iniadelia/prakerin/blob/main/e10.png)

8.  Kemudian copy file db.127 dan file db.local dengan menggunakan perintah: 
   * **cp db.127 [namafile]** **cp db.local [namafile]** 
   * Lalu perintah **ls** untuk melihat hasilnya.

![](https://github.com/iniadelia/prakerin/blob/main/e11.png) 

9.  Setelah itu masukkan perintah **nano named.conf.default.zones**

![](https://github.com/iniadelia/prakerin/blob/main/e12.png)

Dan ubah 3 oktet ip nya menjadi 3 oktet pertama dari ip dns kita yang ditulis dari belakang ke depan serta ubah menjadi hostname dns kita lalu ubah file menjadi file yang telah dicopy.

![](https://github.com/iniadelia/prakerin/blob/main/e13.png)

10. Kemudian masukkan perintah **nano db.23**

![](https://github.com/iniadelia/prakerin/blob/main/e14.png)

   * Dan ubah **localhost** menjadi **hostname domain**
   * Angka **1** merupakan oktet terakhir dari ip address dns saya.
  
![](https://github.com/iniadelia/prakerin/blob/main/e15.png)

11. Setelah itu masukkan perintah **nano db.domain**

![](https://github.com/iniadelia/prakerin/blob/main/e16.png)

   * Lalu ubah **localhost** menjadi **nama domain**
   * Dan **ip** menjadi **ip address dns**

![](https://github.com/iniadelia/prakerin/blob/main/e17.png)

12. Setelah itu masukkan perintah **nano /etc/resolv.conf** 

![](https://github.com/iniadelia/prakerin/blob/main/e18.png)
  
   * Lalu ubah **nameserver** menjadi **ip address**
   * Dan **search** menjadi **domain**

![](https://github.com/iniadelia/prakerin/blob/main/e19.png)  

13. Kemudian restart network dengan perintah **/etc/init.d/networking restart** hingga status nya ok.
   * Jika status failed coba cek pada konfigurasi sebelumnya. Dan masukkan perintah **journalctl -x** untuk melihat letak errornya.

![](https://github.com/iniadelia/prakerin/blob/main/e20.png)
 
14. Kemudian cek apakah dns telah listen dengan perintah **netstat -tulpen**

   * Dan Jika masih belum muncul cobalah untuk **reboot** terlebih dahulu.

![](https://github.com/iniadelia/prakerin/blob/main/e21.png)

15. Kemudian install paket dnsutils dengan menggunakan perintah **apt-get install dnsutils**

![](https://github.com/iniadelia/prakerin/blob/main/e22.png)

16. Setelah itu cek apakah dns sudah berhasil atau belum dengan menggunkan perintah **nslookup ip address**

Contoh: **nslookup 12.12.12.1**

![](https://github.com/iniadelia/prakerin/blob/main/e23.png)

17. Kemudian cek kembali dengan menggunakan perintah  **nslookup [domain name]** 

Contoh: **nslookup Adelia.com**

Dan jika menampilkan hasil seperti ini maka dns telah berhasil.

![](https://github.com/iniadelia/prakerin/blob/main/e24.png)




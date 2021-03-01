**DHCP** (Dynamic Host Configuration Protocol) adalah protokol yang dipakai untuk memudahkan penyebaran alamat IP (internet protocol) secara otomatis ke perangkat lainnya. 

Dalam jaringan komputer, terdapat istilah **server** dan **client**. 

   * **Server** adalah perangkat yang menyimpan seluruh data, mengelola, dan mengatur segala aktivitas yang ada di jaringan tersebut. 
   * **Client** adalah perangkat yang meminta layanan dari server. 

Pada DHCP pun dikenal istilah **DHCP server** dan **DHCP client**. Lalu apa perbedaan keduanya? 

   * **DHCP Server** adalah sebuah perangkat yang bertugas untuk mengatur dan memberikan alamat IP secara otomatis kepada komputer client yang ada. 
   * Sementara itu, komputer /perangkat lain seperti handphone yang menerima alamat IP dari DHCP server disebut **DHCP Client.** 

Alat dan Bahan yang di butuhkan:

1. VirtualBox
2. Debian 9.5
3. Clien Windows 10

**Konfigurasi DHCP:**

Setelah mengetahui apa itu DHCP, DHCP Server , Client, Serta alat dan bahan yang di perlukan telah siap mari kita lanjut untuk melakukan konfigurasinya. Langkah-langkahnya seperti berikut :

1. Pertama Login menggunakan Username dan Password yang telah di buat.

   ![](https://github.com/iniadelia/prakerin/blob/main/1.png)
    
2. Kemudian masukan perintah **nano /etc/apt/sources.list**

   ![](https://github.com/iniadelia/prakerin/blob/main/2.png)

3. Lalu masukan repository lokal kalian bisa menggunakan Repository [https://www.linuxsec.org/2019/01/repo-lokal-debian-stretch.html](disini)
    
   ![](https://github.com/iniadelia/prakerin/blob/main/3.png)

4. Kemudian masukkan Perintah **apt-get update** untuk mengupdate repository. Dan gunakan adapter Bridge yang terhubung Internet untuk update repository tersebut.

   ![](https://github.com/iniadelia/prakerin/blob/main/4.png)

5.  Install DHCP Server nya menggunakan perintah **apt-get install isc-dhcp-server**

   ![](https://github.com/iniadelia/prakerin/blob/main/4a.png)

6. Setelah itu masukkan perintah nano /etc/network/interfaces

   ![](https://github.com/iniadelia/prakerin/blob/main/5.png)

Dan ubah address, gateway, dan name server sesuai koneksi yang terkoneksi dalam jaringan. 

   ![](https://github.com/iniadelia/prakerin/blob/main/6.png)

7. Kemudian masukkan perintah **nano /etc/hosts** untuk mengganti hostname lama dengan hostname yang baru.

   ![](https://github.com/iniadelia/prakerin/blob/main/7.png)

Disini kita ganti hostnamenya dan ganti IP Address yang sesuai pada PC/Laptop kalian.

   ![](https://github.com/iniadelia/prakerin/blob/main/8.png)

8.  Lalu masukkan Perintah  **nano /etc/resolv.conf**

   ![](https://github.com/iniadelia/prakerin/blob/main/9.png)

   ![](https://github.com/iniadelia/prakerin/blob/main/10.png)

9.  Lalu masukkan perintah  **nano /etc/dhcp/dhcpd.conf** untuk pemberian alamat IP Address yang akan dibagikan kepada client.

   ![](https://github.com/iniadelia/prakerin/blob/main/10a.png)

hapus pagar pada tanda yang dimerahkan dan hilangkan pagar untuk mengaktifkannya

   ![](https://github.com/iniadelia/prakerin/blob/main/10c.png)

   ![](https://github.com/iniadelia/prakerin/blob/main/10d.png)

   * Cari **"A slightly different configuration for an internal subnet"** pada dhcpd.conf 
   * Lalu ubah subnet, range, option domain-name-server, option routers dan option broadcast-address. 
   * Hilangkan tanda **“#”** pada awal baris dari mulai subnet sampai tutup kurung.

Disini saya menggunakan IP class c dengan prefix /24, berikut contohnya seperti gambar dibawah ini :

   ![](https://github.com/iniadelia/prakerin/blob/main/10b.png)

10. Masukkan perintah **nano /etc/default/isc-dhcp-server** untuk memasukkan nama interface yang dijadikan sebagai dhcp server.

   ![](https://github.com/iniadelia/prakerin/blob/main/10e.png)

Lalu kita cari  **"interfacesv4"** ubah menjadi **"enp0s8"** Hilangkan tanda **“#”** pada awal baris tersebut. 

   ![](https://github.com/iniadelia/prakerin/blob/main/11.png)

11. Kemudian masukkan perintah **nano /etc/sysctl.conf** 

   ![](https://github.com/iniadelia/prakerin/blob/main/10f.png)

Dan hapus pagar pada bagian yang di beri warna merah.

   ![](https://github.com/iniadelia/prakerin/blob/main/13.png)
   
Lalu ubah route menjadi **1**

   ![](https://github.com/iniadelia/prakerin/blob/main/12.png)   

12. Masukkan perintah **nano/etc/init.d/networking restart** untuk merestart konfigurasi dhcp server.

   ![](https://github.com/iniadelia/prakerin/blob/main/14.png)

13. Kemudian masukkan perintah **systemctl status isc-dhcp-server** maka jika berhasil hasilnya akan terlihat active berwarna hijau.

   ![](https://github.com/iniadelia/prakerin/blob/main/15.png)

14. Jika sudah lakukan pengujian dengan cara:

   * Setting adapter DHCP Client sebagai Internal network karena pada server yang menjadi jaringan DHCP adalah Internal network.

     ![](https://github.com/iniadelia/prakerin/blob/main/18.png)
        
   * Jika sudah masuk DHCP Client, cek **pada Open network & Internet setting**.

     ![](https://github.com/iniadelia/prakerin/blob/main/19.png)
            
   * Lalu klik kanan pada interfaces, dan klik Status. Jika sudah klik Details.

     ![](https://github.com/iniadelia/prakerin/blob/main/19%20a.png)
                
Dan jika menampilkan tampilan di bawah ini, Konfigurasi DHCP telah berhasil.

   ![](https://github.com/iniadelia/prakerin/blob/main/20.png)
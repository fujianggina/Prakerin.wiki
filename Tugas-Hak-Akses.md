1. Buatlah user masing-masing sesuai dengan divisinya dan 5 file laporan di setiap foldernya. dengan permission yang tepat, sesuai user dan groupnya masing-masing. dengan perintah chmod,chown,(user,group,other / ugo)



Divisi 1

Group = Manajer Tech Leader

Folder = Technical Support

User = 5 



Divisi 2

Group = Tech Leader Developer 

Folder = System Analyst

User = 5



***



DIVISI 1

1. Buatlah user sesuai dengan yang kalian inginkan dengan menggunakan perintah berikut :

Perintah = **useradd**

![](https://1.bp.blogspot.com/-CbwB6Jp8Z3E/X7PQsivqoYI/AAAAAAAABLw/6Rx0WMbfgxIgRo0-LXZqaGqMQSN-8OQhgCLcBGAsYHQ/s394/Screenshot_1.png)


2. - Buatlah Folder / directory dengan perintah **mkdir**

- Lalu buatlah grup dengan memasukkan perintah **groupadd**

- Buat usermod dengan perintah **usermod -a ( user ) -d ( directoryname) -G (Groupname)**. Kegunaan usermod itu untuk memodifikasi group dari setiap user.

![](https://1.bp.blogspot.com/-MH-j-8QiOUY/X7PQy8h7HsI/AAAAAAAABL0/V2Z8EmHhWNELu1VWU3SP9XrVNK3czKYvgCLcBGAsYHQ/s403/Screenshot_2.png)

![](https://1.bp.blogspot.com/-zoq0tHN6fZc/X7PQ6KX32bI/AAAAAAAABL4/7xRJAtJ4DHcxQr6sHjJ519moAVtW6aGNwCLcBGAsYHQ/s597/Screenshot_43.png)

![](https://1.bp.blogspot.com/-ZHQgJYx6iuM/X7PRAWN9gAI/AAAAAAAABMA/hAhCW46vsH4wbs3Jbz5Epnag63WESZwUQCLcBGAsYHQ/s736/Screenshot_3.png)


3. Selanjutnya kita akan membuat file di dalam folder dengan menggunakan perintah **touch (nama file)**

- Jika ingin melihat hasilnya ketikkan perintah **ls**.


![](https://1.bp.blogspot.com/-BR1vsNJ8QLg/X7PRRbJd7qI/AAAAAAAABMU/i2tVKnXPXXI33qkWujIhq1bTC5W3hPWigCLcBGAsYHQ/s534/Screenshot_4.png)

![](https://1.bp.blogspot.com/-NdkOWRv5Jw4/X7PRTNc9t7I/AAAAAAAABMY/kIm6A9unaJ8h_J-OOast5FrKLzOKHtc2QCLcBGAsYHQ/s680/Screenshot_5.png)

4. Ubah permission file menggunakan perintah **chmod g+w (namafile.txt)**

Contoh = **chmod g+w laporan_TS1.txt**

- Kemudian cek menggunakan **ls -lah**.

![](https://1.bp.blogspot.com/-hVCDyp8aofc/X7PRnhOIByI/AAAAAAAABMk/jVfTyo656aA6LunEyPwQoAd0uXGBBN2JACLcBGAsYHQ/s572/Screenshot_7.png)

![](https://1.bp.blogspot.com/-Zy0Pv_RlemA/X7PRpFgnIDI/AAAAAAAABMo/wXI9NEWnqOY28kwSINRNYtCbQaPE4NvcwCLcBGAsYHQ/s537/Screenshot_8.png)


5. Disini kita akan mengubah kepemilikan file / folder ke user lain dengan perintah **chown -R (User:user) (/home/(user asli debian/directoryname)**

Contoh = **chown -R malfoy:malfoy /home/anggi/Technical_Support**

- dan jika ingin mengecheck **ls -lah**

![](https://1.bp.blogspot.com/-pdVO6NlwCpE/X7PR6mzXUjI/AAAAAAAABM0/GZuohK2YnIYyosvzrWoMMDwwfJJospfbwCLcBGAsYHQ/s777/Screenshot_9.png)


6. Lalu lakukanlah pengujian dengan menggunakan perintah **su ( nama user)** kemudian masukkan perintah **nano laporan_TS1.txt**

![](https://1.bp.blogspot.com/-vgcfrEERMvA/X7PSDBBAmZI/AAAAAAAABM4/rJVAM9g33QgdvGBYJVcobEnOujxze2acQCLcBGAsYHQ/s476/Screenshot_10.png)


7. Jika terdapat **Unwritable** itu berarti user malfoy tidak dapat akses untuk meulis/mengetik, kecuali jika root memberi akses kepada user yang dimasukkan.

![](https://1.bp.blogspot.com/-b9aYwjVHm0M/X7PSK2ZpE2I/AAAAAAAABNA/HhFIBrTyEmkCwuRaF1_DdwTDRI_dX7jUQCLcBGAsYHQ/s779/Screenshot_11.png)





DIVISI 2

1. - Buat User terlebih dahulu dengan perintah **useradd**

- Buat directory dengan perintah **mkdir**

- Lalu buatlah group dengan perintah **groupadd**

- Buat **usermod -a (nama user) -d (directory name) -G (groupname)** 

Contoh = **usermod -a beel -d System_Analyst -G tech_leader_developer**

![](https://1.bp.blogspot.com/-vRxmKEUsMG4/X7PYdt2z5_I/AAAAAAAABNQ/La1lO8NhYRci0eHJUvY2S4oapXxwHP8BgCLcBGAsYHQ/s691/Screenshot_26.png)


2. - Kemudian buatlah file didalam folder dengan perintah **touch (namafile.txt)**

- Jika ingin melihat hasilnya gunakan perntah **ls**

![](https://1.bp.blogspot.com/-LsJo75XvPjg/X7PYjAH34CI/AAAAAAAABNU/Pukl07Iavv0SX25XMTaxdRfjjrwpKpc4ACLcBGAsYHQ/s509/Screenshot_27.png)

![](https://1.bp.blogspot.com/-EmGgHAm4ZHY/X7PewSFmOLI/AAAAAAAABOw/n1i8o2knbmopkn3oid6tHbk4Oh8fpq4NACLcBGAsYHQ/s681/Screenshot_28.png)

3.Disini saya akan mengubah permission file dengan perintah **chmod ug+rwx namafile.txt** kemudian cek dengan perintah **ls -lah** 

![](https://1.bp.blogspot.com/-AbEWk7oKxnI/X7PatjOG_TI/AAAAAAAABN4/ACrOZAi1Mp0riko4_a_rMhFx7RJce5jVwCLcBGAsYHQ/s589/Screenshot_49.png)


 4. Lalu kita akan mengubah kepemilikan folder ke user lain dengan perintah **chown -R (namauser:namauser) (/home/user asli debian/directoryname)**

- Dan cek dengan perintah **ls -lah** 

![](https://1.bp.blogspot.com/-pvnoGV9tkJg/X7PZGWuJNkI/AAAAAAAABNc/gxHGKazJ59YuihoeCnN6PWBWGCceZqqmgCLcBGAsYHQ/s712/Screenshot_32.png)


5. Selanjutnya lakukan pengujian dengan perintah **su (nama user)** lalu masukkan kembali perintah nano **laporan_SA1.txt**

![](https://1.bp.blogspot.com/-AFr7taeCQuU/X7PZXApRuhI/AAAAAAAABNk/-sorHQeF-MwakkkB1xuESv13w9Ux-ydYwCLcBGAsYHQ/s408/Screenshot_33.png)


6. Jika terdapat tulisan **unwritable** berarti user yang dimasukkan tidak memiki akses, kecuali root memberi akses kepada user.

![](https://1.bp.blogspot.com/-cBiLQR6xRGQ/X7PbFxCJXlI/AAAAAAAABOI/GKs_MphnezMossw7Ba_f0qTU1NkMpqakACLcBGAsYHQ/s798/Screenshot_46.png)



7. Terakhir silahkan masukkan perintah **chgrup groupname namafile.txt** untuk merubah kepemilikan group terhadapat directory.

![](https://1.bp.blogspot.com/-clBh2na3SVo/X7PbjLZ1oqI/AAAAAAAABOc/MDr8ttF0vhgKq5fRIlED9NVBnfAlYHw2gCLcBGAsYHQ/s661/Screenshot_37.png)

![](https://1.bp.blogspot.com/-Qx_nK3DvEjQ/X7PbqE6GlqI/AAAAAAAABOg/QT-JEvIiRwMPn1fWkA4OofaL3luOPBbVgCLcBGAsYHQ/s653/Screenshot_48.png)

2.> Tentukan subnet yang diperlukan untuk membangun network untuk 120 orang CIDR / untuk setiap divisi?

IP Address           = 172.16.7.1/25

Rumus                = 2 ^ (32 - 35 ) = 2^7 =128

Network              = 172.16.7.0

Broadcast            = 172.16.7.127

IP Host Minimal      = 172.16.7.1

IP Host Maximal      = 172.16.7.126

Range Host IP Aktif  = 172.16.7.1 - 172.16.7.126

Subnetmask           = 255.255.255.(256 - 128 ) = 255.255.255.128
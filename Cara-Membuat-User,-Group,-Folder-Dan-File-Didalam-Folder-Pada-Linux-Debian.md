1. Langkah pertama silahkan login terlebih dahulu, lalu masukkan perintah : Useradd (nama user) kemudian enter.

![](https://1.bp.blogspot.com/-QeUmzc75bPc/X6O1PoGy5xI/AAAAAAAABDM/UXcDMpiKK3MxO4t3MEksN2WoC6mtBcNwgCLcBGAsYHQ/s350/Screenshot_14.png)


2. Selanjutnya buat group, karna disini saya menggunakan struktur perkantoran jadi saya memasukkan perintah sebagai berikut : 
- Groupadd direktur_bisnis_PU
Lalu enter.

 ![](https://1.bp.blogspot.com/-FlSm3n03WDc/X6O1VmLsx5I/AAAAAAAABDQ/yO9xSfIPUBoh9l0WFqK_BtAIMDzulrhfwCLcBGAsYHQ/s417/Screenshot_15.png)


3. Setelah membuat group, kita akan membuat folder dengan perintah :
- mkdir (nama group) Contoh = mkdir manajer_bisnis
 
![](https://1.bp.blogspot.com/-lU6UOra61jo/X6O1hCNeR4I/AAAAAAAABDY/p-oGVlDA8bIcZHLy1oZJCo0jLVop-EAYACLcBGAsYHQ/s363/Screenshot_16.png)


4. lalu daftarkan folder sebagai home direktori yang telah dibuat dengan menggunakan perintah :
- usermod -a ( nama user) -d (nama folder) -G (nama group)

![](https://1.bp.blogspot.com/-dp6gWC2u_9E/X6O4F-3jWdI/AAAAAAAABEQ/O89-mMfUvUk4y2MGkQjI3B6iZ4zvoh_qACLcBGAsYHQ/s652/Screenshot_17.png)
 

5. Masukkan perintah untuk melihat group yang telah dibuat :
- cat /etc/group
 
![](https://1.bp.blogspot.com/-xprXSpkAFbo/X6O2TAMFW7I/AAAAAAAABDw/tLwXicP5WrcIbhNGDofFVa-VSpXES4bvwCLcBGAsYHQ/s360/Screenshot_18.png)


6. Kemudian hasilnya akan menjadi seperti ini :
 
![](https://1.bp.blogspot.com/-GjQZ4hJUnAI/X6O2Zn0Y_GI/AAAAAAAABD4/fsTGI2STyEMSYPXAN_qfBZqhqK_XU9nbACLcBGAsYHQ/s602/Screenshot_2.png)


7. Dan ini hasil setelah membuat 10 user, folder dan group :
 
![](https://1.bp.blogspot.com/-3O759iu3UJ8/X6O2hoHINII/AAAAAAAABD8/s7YzlhbC8rUnkRxxG88qNFBvpXvImr1VQCLcBGAsYHQ/s346/Screenshot_22.png)


Selanjutnya kita akan membuat file didalam folder, berikut =

1. Masuklah ke folder yang telah kita buat sebelumnya dengan perintah cd namafolder/.

2. Silahkan masukkan perintah touch namafile.txt untuk membuat teks.

3. Gunakan perintah ls untuk mengecek atau bisa juga dengan perintah ls -lah.

![](https://1.bp.blogspot.com/-5hBUuuGix9o/X8C3EfU5l1I/AAAAAAAABXQ/O9keuggJ4UkP-KFQuyhk325CHHTG0BnpwCLcBGAsYHQ/s614/Screenshot_3.png)
 

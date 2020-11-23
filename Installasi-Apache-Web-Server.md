1. Lakukan pengecekan dengan perintah **pin google.com** untuk mengoneksikan internet apakah sudah terhubung atau tidak.

![](https://1.bp.blogspot.com/-UafRl8NzuZU/X7t1QF7B35I/AAAAAAAABRc/rqQJEbuz35Ie5QkWJ6aTVh5hQCNEZGerACLcBGAsYHQ/s609/Screenshot_1.png)


2. Lalu install packet apache menggunakan perintah **apt install apache2 -y** .

![](https://1.bp.blogspot.com/-ROksxEwgzG8/X7t1ZeULVoI/AAAAAAAABRg/iN9lapVMrooPAZQGgPZE0Q-30DlOffqJwCLcBGAsYHQ/s803/Screenshot_3.png)


- Tunggu hingga proses install selesai.

![](https://1.bp.blogspot.com/-vPUQpp0vUJw/X7t1kPrfXFI/AAAAAAAABRk/fVWdcX1_0JE0Xa6ZjBDyG79shJ34SjNPACLcBGAsYHQ/s800/Screenshot_4.png)


3. Silahkan masukkan perintah **systemctl status apache2** untuk menampilkan apakah service sudah berjalan atau tidak.

![](https://1.bp.blogspot.com/-wYSSbalO-dI/X7t1rZtPS1I/AAAAAAAABRs/pc5Zj_kIKu4PFKP3JLJOMZw3sJsn71lOACLcBGAsYHQ/s801/Screenshot_7.png)


4. Untuk mengetahui apakah semuanya telah berfungsi dengan benar, bukalah chrome lalu masukkan IP server kalian dan kalian akan melihat halaman default apache tersebut.

![](https://1.bp.blogspot.com/-eiC8kYXen5s/X7t1x0loyAI/AAAAAAAABRw/1J1C6wwELDoCoC5cIRYarmmVo8Es6Ap4wCLcBGAsYHQ/s1133/Screenshot_17.png)


5. Masuklah kedalam file apache dengan perintah : **cd /etc/apache2** , dan jika kalian ingin mengecek gunakan perintah **ls -lah**.

![](https://1.bp.blogspot.com/-K1S2qqAljZY/X7t17kxzh5I/AAAAAAAABR4/Ug3_Y7lRPWgTYQfws4dhvDV0ju8LxefRgCLcBGAsYHQ/s577/Screenshot_10.png)


6. masuk kedalam folder sites-available dengan perintah : **cd sites-available**.

Jika inin mengecek keseluruhan masukkan perintah **ls -lah**.

![](https://1.bp.blogspot.com/-uILSv7z8C2o/X7t2CjGWzyI/AAAAAAAABSA/jYQgtXua18UO-B70S1_9zMGSr0zMFtaMACLcBGAsYHQ/s522/Screenshot_11.png)


7. Masukkan perintah **less 000-default.conf** untuk menampilkan konten atau output dari suatu perintah ke dalam halaman  000-default.conf.

![](https://1.bp.blogspot.com/-LbPAuHjKCi8/X7t2JcKM0qI/AAAAAAAABSE/8XFMC28VhDwxOGThON3OQUMupXze5yWcQCLcBGAsYHQ/s731/Screenshot_12.png)


8. Jika ingin menampilkan konten atau atau output dari suatu perintah ke dalam halama default-ss1.conf, silahkan masukkan perintah : **less default-ss1.conf**

![](https://1.bp.blogspot.com/-W_l7QgimDVc/X7t2PzdNX_I/AAAAAAAABSI/Wys4AFubJ_ACfVRaZLKqffFyI4p7kLhiACLcBGAsYHQ/s785/Screenshot_14.png)

9. Selanjutnya jika ingin keluar dari folder sites-available gunakan perintah **cd ..** 

Masukkan perintah **ls -lah** untuk mengecek.

![](https://1.bp.blogspot.com/-gYUU4xt4bk4/X7t2aThmRQI/AAAAAAAABSU/aZ6x9ftjztw0F0zWg7ZOwUHHvOLJeFj2QCLcBGAsYHQ/s812/Screenshot_18.png)


10. Kemudian masuk ke dalam folder sites-enabled dengan perintah **cd sistem-enabled** 

Untuk menampilkan hasil masukkan perintah **ls -lah**

![](https://1.bp.blogspot.com/-VSIprx8T7gw/X7t2hUH8wfI/AAAAAAAABSc/S8Y0Qk6Otm4nYSJrKTaRv8zjL-5oEVAAwCLcBGAsYHQ/s795/Screenshot_19.png)

11. Masukkan perintah **cat 000-default.conf** untuk melihat isi file.

![](https://1.bp.blogspot.com/-4lXC2CwU-IE/X7t2oO41C3I/AAAAAAAABSg/oU-BVwrn9CM8W67u_J0rv4R1Ly_BlolBgCLcBGAsYHQ/s791/Screenshot_16.png)
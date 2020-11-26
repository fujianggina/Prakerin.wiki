1. Silahkan install lynx pada debian dengan masukkan perintah = **apt install lynx**

![](https://1.bp.blogspot.com/-OlpgzTukp38/X7581tlDODI/AAAAAAAABS4/A6fKb68cpqQxKKH82WLngy7Qnj0iy6_RACLcBGAsYHQ/s802/Screenshot_1.png)

2. Kemudian buatlah 2 directory dengan perintah **mkdir**.

Perintah = **mkdir  -p /var/www/directoryname.com/public_html**

Contoh = 
- **mkdir -p /var/www/anggi.com/public_html**

- **mkdir -p /var/www/anggina.com/public_html**

![](https://1.bp.blogspot.com/-zwPsVFPnHnE/X7589J5ZECI/AAAAAAAABS8/bsPpj_mFvqQDG-kPAAES6Js39kqJXhjQwCLcBGAsYHQ/s641/Screenshot_2.png)

3. Ubah hak akses  **/var/www** menjadi **755**, masukkan perintah = **chmod -R 755 /var/www**

![](https://1.bp.blogspot.com/-H70ZU1dXDPs/X759J5haZWI/AAAAAAAABTM/AfH90KZyUh8KSkXCRrcspVmO9N-5LmW-QCLcBGAsYHQ/s452/Screenshot_3.png)

4. Lalu masuklah ke dalam folder yang telah dibuat sebelumnya, dengan perintah =

Perintah = **cd /var/www/directory.name/public_html**

![](https://1.bp.blogspot.com/-AJ047qkDp5c/X759SFMa8lI/AAAAAAAABTQ/T_bXvI-E7eQSetvs4tsGF0PgOJiMczjFgCLcBGAsYHQ/s551/Screenshot_4.png)

5. Buat file dengan perintah = **Touch namafile.html**

Contoh = **touch index.html**

![](https://1.bp.blogspot.com/-v4ZwDx6qHOM/X759Z4nh_uI/AAAAAAAABTY/4H5HfXPuBl8qnCsaHSmG1tfAllcAso4VwCLcBGAsYHQ/s485/Screenshot_5.png)

6. Selanjutnya masuk ke dalam file yang dibuat sebelumnya.

Perintah = **nano namafile.html**

![](https://1.bp.blogspot.com/-kutYT4lsZ5E/X759-mSL78I/AAAAAAAABTk/HU-Pa8FvYPopR6Ih8FxCWASQHjcBTIVXgCLcBGAsYHQ/s492/Screenshot_6.png)

7. Gunakan tag untuk membuat teks.

Masukkan perintah = < h1 > Kata apapun yang ingin kalian masukkan < /h1 >

Contoh = < h1 >assalamualaikum< /h1 >

![](https://1.bp.blogspot.com/-Bv7jLXIJqqI/X75-FE7YnCI/AAAAAAAABTo/N4g3K81in-ouAFtch40xTYN0O8wpaMAqgCLcBGAsYHQ/s799/Screenshot_7.png)

8. Silahkan keluar dari folder dengan perintah = **cd ..**

![](https://1.bp.blogspot.com/-UDnKdsqcLIQ/X75-S4DH4RI/AAAAAAAABTw/KpM3IWqmEaQo3bkY6kIZfRXCn58GQnRxgCLcBGAsYHQ/s434/Screenshot_8.png)

9. Masuk ke dalam folder yang kedua, gunakan perintah = **cd directoryname.com**

Contoh = **cd /var/www/anggina.com/public_html**

![](https://1.bp.blogspot.com/-fPF7fqQXmeE/X75-ZtfXTZI/AAAAAAAABT4/7NeaNXfPs04JK24XDmkZp1h49yyah02JgCLcBGAsYHQ/s519/Screenshot_9.png)

10. Masuklah ke dalam file yang telah dibuat dengan perintah = **nano namafile.html**

Contoh = **nano index.html**

![](https://1.bp.blogspot.com/-MxhO4GxOzTE/X75-hGPfmGI/AAAAAAAABT8/uHLiYEiJ_GQdRDP1s3Jit3Ea8JMnAmI4QCLcBGAsYHQ/s569/Screenshot_10.png)

11. Gunakan tag untuk membuat teks.

Perintah= < h1 > kata apa saja yang ingin diketik < /h1 >

Contoh = < h1 > waalaikumsalam< /h1 >

![](https://1.bp.blogspot.com/-tZZdpGjA7vU/X75-3TpAfII/AAAAAAAABUQ/HdQL7JlvgCcoiZlTu4XUYNacuCCC7LBkACLcBGAsYHQ/s799/WhatsApp%2BImage%2B2020-11-25%2Bat%2B17.15.39.jpeg)

12. Masuklah ke dalam folder.

Perintah = **cd /etc/apache2**

Contoh = **cd /etc/apache2/sites-available**

![](https://1.bp.blogspot.com/-C0fKYgalyJw/X75_JudtcBI/AAAAAAAABUc/o-yOoiuvLRQLSJQkQGE6bc70xUGKOXl6ACLcBGAsYHQ/s658/Screenshot_12.png)

13. Kemudian salinlah 000-default.conf.

Perintah = **cp 000-default.conf namafile.com.conf**

![](https://1.bp.blogspot.com/-37NUww6fEVk/X75_RlAi9pI/AAAAAAAABUg/QPjwxx7CTy0yuQgyfjcGoYSGyTfj7kBpACLcBGAsYHQ/s638/Screenshot_13.png)

14. Tetap berada dalam folder sites-available, lalu buka file yang telah dibuat.

Perintah = **nano namafile.com.conf**

![](https://1.bp.blogspot.com/-BiizE668F7E/X75_lyo_lLI/AAAAAAAABUs/7PAE3eXScT0oAoz_TzE7PHNG8zhLIovlACLcBGAsYHQ/s522/Screenshot_18.png)

15. Ikutilah semua yang telah dikotaki, pastikan sesuai dengan yang sudah dikonfig, jika sudah silahkan save dengan cara **Ctrl O + Enter + Ctrl X**. 

![](https://1.bp.blogspot.com/-PJepQCB6zXA/X75_xR_6meI/AAAAAAAABUw/KvTqOC2ae80XjMzhfG4pncAvZJD2u9CyQCLcBGAsYHQ/s793/Screenshot_19.png)

16. Copylah file 1 ke file 2 dengan perintah = **cp (file yang ingin dicopy)    (file yang dituju)**.

![](https://1.bp.blogspot.com/-3HAiMxPp8Sc/X75_5K2FsgI/AAAAAAAABU4/2qKi4YcoyQIKaWl6vtjJq25BgHoeOM78gCLcBGAsYHQ/s653/Screenshot_20.png)


17. Masuk ke dalam file yang kalian tuju saat meng-copy.

Perintah = **nano namafile.com.conf**

Contoh = **nano anggina.com.conf**

![](https://1.bp.blogspot.com/-jsmJj4qy9xY/X76DFFHGkcI/AAAAAAAABVI/ZYNTwgdiXjgkWlVLg79376mt1EYkZHSQwCLcBGAsYHQ/s543/Screenshot_21.png)

18. Isi file tersebut sesuai yang telah di konfig, klik **Ctrl O+Enter+Ctrl X untuk mengesave**.

![](https://1.bp.blogspot.com/-NWkuxjVZnIE/X76DL5_QYRI/AAAAAAAABVM/8GCJK4BjjFk_GdyMCqS_SfIL4E1ZdCR2QCLcBGAsYHQ/s797/Screenshot_22.png)

19. Aktifkan virtual host dengan perintah = **a2ensite namafile**

Contoh = 
- **a2ensite anggi.com.conf**

- **a2ensite anggina.com.conf**


![](https://1.bp.blogspot.com/-khMfyNN0AqY/X76DXSktiYI/AAAAAAAABVU/BjzAUsk5rQE1Si4vqDYDhNEVEd3ekZs_wCLcBGAsYHQ/s608/Screenshot_23.png)


20. Masukkan perintah **nano /etc/hosts**  untuk membuka file.

![](https://1.bp.blogspot.com/-aEburVuTiaw/X78f_ojHZdI/AAAAAAAABWM/7XuqEZQInU08-dBxO7HThJwklA4kEjUngCLcBGAsYHQ/s498/Screenshot_24.png)


21. Kemudian masukkan IP Adress server dan tambahkan domain name, gunakan **Ctrl O + Enter + Ctrl X**.

![](https://1.bp.blogspot.com/-ChctHBdx1KU/X78gF6_fFdI/AAAAAAAABWQ/jjen5bbyYWg_OxpH6WQK8N16NR5k_ijCACLcBGAsYHQ/s798/Screenshot_25.png)

22. Kemudian muat ulang apache2.

Perintah = **systemctl reload apache2**

![](https://1.bp.blogspot.com/-rMx7sFH0SjI/X76Dhgwg2QI/AAAAAAAABVc/cvn3QpkAisUF82E5yhrXc4TSylBNzAQXACLcBGAsYHQ/s566/Screenshot_27.png)





**TEST BY LYNX**

23. Masuk ke dalam lynx kalian terlebih dahulu menggunakan perintah = **lynx domainname.com**

Contoh = **lynx anggi.com**

![](https://1.bp.blogspot.com/-Ee5o0mC3xnk/X76Dpl-PUgI/AAAAAAAABVk/0mv_-d2qbSQPrnb6rRENJrRUADNz5pHfwCLcBGAsYHQ/s526/Screenshot_28.png)

24. Jika konfigurasi kalian berhasil, maka tampilan yang akan keluar seperti ini. Dan jika ingin keluar klik "Q" dan "Y".

![](https://1.bp.blogspot.com/-V8ehJ1FOhMg/X76Dv_SER2I/AAAAAAAABVo/hrtX5v2bXwIbsx-QoAbATKLegBbWc_RXACLcBGAsYHQ/s800/Screenshot_29.png)

25. Masuk ke dalam lynx kalian yang lain, masukkan perintah = **lynx domainname.com**

Contoh = **lynx anggina.com**

![](https://1.bp.blogspot.com/-ttAgmL3Xjps/X76D277hjoI/AAAAAAAABVw/mCd_wJABsFQftErC6oJj6HHtNPJUN70pQCLcBGAsYHQ/s522/Screenshot_30.png)

26. Dan inilah hasil akhir dari konfigurasi hari ini.

![](https://1.bp.blogspot.com/-drRRkwfEhfw/X76D8LtuWxI/AAAAAAAABV4/6NJTcDPpCwYOnfyHzaWVb8y7j3cGubgiACLcBGAsYHQ/s797/WhatsApp%2BImage%2B2020-11-25%2Bat%2B17.15.40.jpeg)
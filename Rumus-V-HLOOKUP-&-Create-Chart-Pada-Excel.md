* VLOOKUP

VLOOKUP merupakan rumus excel yang berfungsi untuk mencari data pada kolom pertama sebuah table data, kemudian mengambil nilai dari sel manapun dibaris yang sama pada table data tersebut.

Bentuk penulisan fungsinya yaitu :

=VLOOKUP(lookup_value,table_array,row_index_num) atau bisa juga dibaca =VLOOKUP(nilai kunci,letak table,nomor kolom).

* HLOOKUP

Fungsi yang digunakan untuk mengambil suatu nilai dari tabel lain yang akan dijadikan referensi dengan membaca data secara horisontal.

Bentuk penulisan fungsi HLOOKUP yaitu :

=HLOOKUP(lookup_value,table_array,row_index_num) atau bisa juga dibaca =HLOOKUP(nilai kunci,letak table,nomor baris).



**Contoh Soal VLOOKUP dan HLOOKUP**

![](https://1.bp.blogspot.com/-rEz-usvt1MA/YCtF03MUkgI/AAAAAAAABYI/JAlRukMTBLopokdyRu1g9ClCcQWpQL1IQCLcBGAsYHQ/s937/Screenshot_4.png)

**Menghitung Gaji Pokok**

Untuk menghitung gaji pokok ini, gunakan vlookup pada sel D5. Setelah diisi, silahkan copy formula hingga sel D9.

     - lookup_value diisi dengan nilai sebagai dasar (nilai kunci) pembacaan tabel data.

     - table_array merupakan range data yang disusun tegak atau vertikal yang berfungsi sebagai tabel yang akan dibaca.

     - col_index_num nomor urut kolom untuk pembacaan tabel yang dimulai dari kolom paling kiri.

Perhitungannya bisa dilihat dari tabel dibawah ini :
![](https://1.bp.blogspot.com/-Q6Gk9Sla8L0/YCtGdoovdRI/AAAAAAAABYY/U0tIqHhZc2IRZTUDdn-24mi6qplMWfy0QCLcBGAsYHQ/s928/Screenshot_5.png)


**Menghitung Tunjangan**

Gunakan fungsi VLOOKUP di sel E5, kemudian copy formula hingga sel E9. Perhatikan gambar berikut ini :
![](https://1.bp.blogspot.com/-xmPt5h68-mU/YCtHAFnS6HI/AAAAAAAABYk/4y9mA1gs9qQHfv_ECYAHqKpR7kb5lb6iACLcBGAsYHQ/s940/Screenshot_6.png)


**Menghitung Transportasi**

Gunakan Fungsi di VLOOKUP di sel F5, copy formula hingga sel F9.

Rumus penulisan untuk sel F5 :

**=VLOOKUP(B5;B15:E18).**

![](https://1.bp.blogspot.com/-KyjfZgQKN9M/YCtHI9q-kmI/AAAAAAAABYo/gZvMC4WrNMMJ9TLfEOqU-HLzA3c-AQ7FgCLcBGAsYHQ/s918/Screenshot_7.png)


**Menghitung Total Gaji**

Gunakan fungsi SUM di sel G5, copy formula atau drag hingga sel G9.

Rumus untuk sel G5 :

**=SUM(D5:F5)**

![](https://1.bp.blogspot.com/-hpCXBGXpn6c/YCtHX6Byy4I/AAAAAAAABYw/HSdaXk5bZ_YZymsYer913IFlRjxcm7T7gCLcBGAsYHQ/s912/Screenshot_8.png)


**Menghitung Pajak**

Gunakan Fungsi HLOOKUP pada sek H5, kemudian copy hingga H9, Seperti gambar berikut :

Rumus nya yaitu :

=HLOOKUP(B5;G13:I15;2)*D5 

![](https://1.bp.blogspot.com/-mP46oGVb9Vg/YCtHpwwPxUI/AAAAAAAABY8/vrplc-ktyjU38Yl-UwsT7hq2r05eU8QYgCLcBGAsYHQ/s922/Screenshot_10.png)



**Menghitung Gaji Bersih**

Gunakan fungsi SUM di sel i5, copy formula hingga sel i9. Perhatikan gambar tersebut :

Rumus :

**=SUM(G5-H5) atau dengan rumus =G5-H5**
![](https://1.bp.blogspot.com/-H3abO1PLKBY/YCtIMX2cUAI/AAAAAAAABZE/-U4bNNZvt3kqnQstMi7t_z2Ptz7cM3l3ACLcBGAsYHQ/s919/Screenshot_11.png)


**Menghitung Total**

Pada perhitungan terakhir ini yaitu menghitung total masing-masing bagian, dengan menggunakan fungsi SUM pada sel D10.

Rumus : 

**=SUM(D5:D9)**, Kemudian copy formula secara ke samping.

Jika sudah semua dihitung, maka hasil nya akan seperti ini :

![](https://1.bp.blogspot.com/-Z3H8JPdYdjo/YCtIe8Pi7-I/AAAAAAAABZM/L_xzNMcCqFk-PeJndYbAQdyx5LP-zchoACLcBGAsYHQ/s922/Screenshot_12.png)


Create Chart

- Drag fromula dari B3 hingga B10, kemudian buka tool insert pilih **Recommended Charts**.
![](https://1.bp.blogspot.com/-2zsbVrwByFg/YCtI651zM9I/AAAAAAAABZU/Q5G1cjvO_wUQ3yIB3uHJbpPdnOVtXckZACLcBGAsYHQ/s919/Screenshot_3.png)


- Pilihlah charts yang diinginkan lalu klik **ok**.

![](https://1.bp.blogspot.com/-76EY643f584/YCtJFRFjzBI/AAAAAAAABZY/oDa9PiftIeI_Q6jnqKqiT5nVR7tVp0bBACLcBGAsYHQ/s631/Screenshot_1.png)



- Di design bisa memilih design yang sesuai dengan kalian, dan jika sudah maka hasilnya akan menjadi seperti gambar di bawah ini :
![](https://1.bp.blogspot.com/-JkD0AwGOxcM/YCtJNOy0RsI/AAAAAAAABZg/6rkw3QL68SsTwqg15RldTgEcHbuGVXH-ACLcBGAsYHQ/s1340/Screenshot_13.png)

Rumus Excel Left, Right, & Mid adalah fungsi teks yang paling sering digunakan untuk melakukan manipulasi data string (teks). 

Ketiga rumus tersebut termasuk kedalam fungsi teks (teks function) pada Microsoft Excel.

> **Left**: Rumus Excel untuk mengambil karakter/kata dari arah kiri.

> **Right**: Rumus Excel untuk mengambil karakter/kata dari arah kanan.

> **Mid**: Rumus Excel untuk mengambil karakter/kata dari sebelah kiri pada posisi tertentu atau tengah-tengah sebuah teks.

**Rumus Left**

Contoh Penulisan Rumus Left dalam excel 

**=LEFT(Teks;JumlahKarakter)**

* Left: Nama fungsi Excel.

* Teks: Merupakan teks baik yang diketik langsung, refrensi sel, maupun teks hasil sebuah rumus excel yang ingin kita ambil sebagian karakternya dari sebelah kiri.

* Jumlah Karakter: Jumlah karakter yang ingin kita ambil dari sebelah kiri.

Contoh Rumus Left

![](https://1.bp.blogspot.com/-6twkNiYq7UE/YDnxLrT2qII/AAAAAAAABe0/_FmO-mbTEtMxjbvPpbEkBcaAWlzjxR6RQCLcBGAsYHQ/s636/Screenshot_1.png)

* Ketika menggunakan fungsi left untuk mengambil sejumlah karakter string pastikan jumlah karakter bernilai lebih besar dari nol, Jika kurang dari nol maka keluaran akan menghasilkan pesan kesalahan berupa #VALUE! (Perhatikan no2).

* Jika jumlah karakter dikosongkan, maka dapat diasumsikan sebagai 1 (Perhatikan Nomor 4).

* Jika jumlah karakter lebih besar dari panjang teks, maka fungsi left akan mengambil keluruh string yang ada (Perhatikan no6).

**Rumus Right**

Fungsi Right mengambil beberapa karakter teks dari arah kanan ke kiri atau bisa juga di artikan fungsi excel yang digunakan untuk mengambil bagian kanan dari data teks sebanyak karakter tertentu.

cara penulisan rumus Right pada excel

**=RIGHT(Teks;JumlahKarakter)**

Perhatikan berikut ini ;

* Right: Nama fungsi excel.

* Teks: Merupakan teks yang akan diambil sebagian karakternya dari sebelah kanan.

* Jumlah Karakter: Jumlah karakter yang akan diambil dari arah kanan ke kiri

**Contoh Rumus Right, seperti berikut ini**

![](https://1.bp.blogspot.com/-0MCbNeoEkiU/YDnxNzKyyTI/AAAAAAAABe4/C71YQkO1S6wHwEjroSoJu2yX6f-rl-2qgCLcBGAsYHQ/s546/Screenshot_2.png)

> Argumen jumlah karakter pada fungsi Right harus lebih besar atau sama dengan nol.

> Jika bernilai nol maka akan menghasilkan teks kosong (contoh 3). Apabila bernilai negatif (kurang dari nol) maka akan menghasilkan pesan kesalahan (#VALUE!) (contoh 2).

> Argumen jumlah karakter bisa juga tidak diisi (dikosongkan), jika demikian maka fungsi Right hanya akan mengambil satu karakter dari kanan (Contoh 6).

> Apabila jumlah karakter lebih besar dari panjang teks, fungsi Right akan mengambil semua teks (Contoh 7).

**Rumus Mid**

Rumus Excel MID adalah fungsi teks yang digunakan untuk mengambil karakter atau beberapa karakter tengah dari suatu sel yang memuat string (teks). 

Rumusnya ;

**=MID(text;start_num;num_chars)**

**Mid**: Nama fungsi Excel.

**Teks**: Teks yang kita ambil sebagian kata atau karakternya

**start_num** adalah nilai index karakter awal, index karakter dimulai dari angka 1. misalnya : "Teman" dengan index 1=T, 2=E, 3=M, 4=A dan 5=N.

**num_chars** merupakan banyaknya karakter yang diambil berupa nilai bilangan bulat.

Berikut,cara penulisan rumus mid

![](https://1.bp.blogspot.com/-qpaRRUsbenE/YDnxPKh0E7I/AAAAAAAABe8/mmvceKdESzUhmMeywEsLm4Vc8wAFywobACLcBGAsYHQ/s424/Screenshot_4.png)

* Jika awal karakter lebih besar dari pada panjang teks, maka fungsi MID akan mengeluarkan teks kosong (perhatikan pada nomor 6).

* Jika awal karakter lebih kecil dari pada panjang teks, namun jumlah karakter melebihi panjang teks, maka fungsi MID akan mengeluarkan karakter dari karakter awal hingga ujung teks (Perhatikan nomor 3 & 5).

* Jika awal karakter atau jumlah karakter lebih kecil dari 1, maka fungsi MID akan memberikan keluaran nilai kesalahan #VALUE! (Perhatikan nomor 1&4).
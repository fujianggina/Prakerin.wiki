Rumus SUMIF diunakan untuk melakukan penjumlahan dengan kriteria tertentu. Kalian dapat menggunakan rumus SUMIF untuk menentukan nilai rentang yang memenuhi kriteria yang telah ditentukan.

Rumusnya ;

**=SUMIF(RANGE,CRITERIA,[SUM_RANGE])**

**RANGE** merupakan rentang sel yang akan kamu evaluasi menurut kriteria. Sel disetiap rentang harus merupakan angka, atau nama, array, atau referensi yang berisi angka. Rentang yang dipilih dapat berisi tanggal dalam format Excel standar.

**CRITERIA** dalam bentuk angka, ekspresi, referensi sel, teks atau fungsi yang menentukan sel mana yang akan ditambahkan. Kriteria tes atau kriteria apapun yang mencakup simbol logika atau matematika harus disertakan dalam tanda kutip ganda("..."). Jika kriteria adalah numerik, maka tanda kutip ganda tidak dibutuhkan.

**SUM_RANGE (OPTIONAL)** merupakan sel aktual yang ditambahkan, jika kamu ingin menambahkan sel yang lain dari yang sudah ditentukan dalam argumen rentang. Jika argumen SUM_RANGE dihilangkan, Excel menambahkan sel yang ditentukan dalam argumen range (sel yang sama dimana kriteria ditetapkan).

![](https://1.bp.blogspot.com/--mTIwi1OCJg/YDn8l-omXNI/AAAAAAAABfI/4gb5_EdDgiUkx5FykCedM8GGv2ogQzIywCLcBGAsYHQ/s539/Screenshot_1.png)

* **=SUMIF(B2:B8;100)** Rumus tersebut digunakan untuk menjumlahkan setiap sel yang bernilai 100 dari range B2:B8.

* **=SUMIF(B2:B8;">"&B5)** Rumus tersebut digunakan untuk menjumlahkan setiap sel yang bernilai lebih dari 100 dari range B2 hingga B8

* Angka yang lebih dari 100 pada range B2:B8 adalah 200,300,200. dan kenapa itu bisa 700 karena setiap yang melebihi 100 itu ditambah, seperti 200+300+200 maka hasilnya akan 700

* **=SUMIF(B2:B8;"<"&B5)** Rumus tersebut digunakan untuk menjumlahkan setiap sel yang bernilai kurang dari 100 pada range B2:B8.

* Dan angka yang kurang dari 100 yaitu 50 dan 50, lalu ditambah menjadi 50+50=100.
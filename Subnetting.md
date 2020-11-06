Subnetting adalah tekhnik memecah network (jaringan komputer) menjadi beberapa subnetwork yang lebih kecil. Subnetting hanya dapat dilakukan pada IP Address kelas A, kelas B dan kelas C saja. Dan dengan tekhnik subnetting, maka suatu network dapat menciptakan beberapa network tambahan, tetapi hal itu sayangnya bisa mengurangi jumlah maksimun host yang ada dalam setiap network tersebut.

Berikut adalah contoh hasil dari data subnetmask default dengan menggunakan cara notasi desimal berikut

Kelas alamat : Kelas C
Subnet mask (biner) : 11111111.11111111.11111111.00000000
Subnet mask (desimal) : 255.255.255.0

PERHITUNGAN SUBNET

Rumus menghitung jumlah IP AAddress dalam subnetmask : 

2 ( 32 - n ) Dimana n : Prefix subnet

Contoh soal =

1.192.168.50.1/24

2 (32-24) = 2^8 = 256

Seluruh host = 256-2 = 254 1 untuk  Network ID dan 1 untuk Broadcast

Range Aktif = 192.168.50.1 s/d 192.168.50.254

Network = 192.168.50.0

Broadcast = 192.168.50.255

IP Host Minimal= 192.168.50.1 

IP Host Maximal = 192.168.50.254

Subnetmask = 255.255.255.(256-256)= 255.255.255.0


2. 192.168.54.1/25

2 (32-25) = 2^7 = 128

Seluruh host = 128-2 = 126 1 untuk  Network ID dan 1 untuk Broadcast

Range Aktif = 192.168.54.1 s/d 192.168.54.126

Network = 192.168.54.0

Broadcast = 192.168.54.127

IP Host Minimal = 192.168.54.1 

IP Host Maximal = 192.168.54.126

Subnetmask = 255.255.255.(256-128)= 255.255.255.128


3. 192.168.10.1/26

2 (32-26) = 2^6 = 64

Seluruh host = 64-2 = 62 1 untuk  Network ID dan 1 untuk Broadcast

Range Aktif = 192.168.10.1 s/d 192.168.10.62

Network = 192.168.10.0

Broadcast = 192.168.10.63

IP Host Minimal = 192.168.10.1 

IP Host Maximal = 192.168.10.62

Subnetmask = 255.255.255.(256-64)= 255.255.255.192


4. 192.168.20.2/27

2 (32-27) = 2^5 = 32

Seluruh host = 32-2 = 30 1 untuk  Network ID dan 1 untuk Broadcast

Range Aktif = 192.168.20.1 s/d 192.168.20.30

Network = 192.168.20.0

Broadcast = 192.168.20.31

IP Host Minimal = 192.168.20.1 

IP Host Maximal = 192.168.20.30

Subnetmask = 255.255.255.(256-32) = 255.255.255.224


5. 192.168.40.7/28

2 (32-28) = 2^4 = 16

Seluruh host = 16-2 = 14 1 untuk  Network ID dan 1 untuk Broadcast

Range Aktif = 192.168.40.1 s/d 192.168.40.14

Network = 192.168.40.0

Broadcast = 192.168.40.15

IP Host Minimal = 192.168.40.1 

IP Host Maximal = 192.168.40.14

Subnetmask = 255.255.255.(256-16)= 255.255.255.240


6. 192.168.60.2/29

2 (32-29) = 2^3 = 8

Seluruh host = 8-2 = 6 1 untuk  Network ID dan 1 untuk Broadcast

Range Aktif = 192.168.60.1 s/d 192.168.60.6

Network = 192.168.60.0

Broadcast = 192.168.60.7

IP Host  Minimal = 192.168.60.1 

IP Host Maximal = 192.168.60.6

Subnetmask = 255.255.255.(256-8)= 255.255.255.248


7. 192.168.22.1/28

2 (32-28) = 2^4 = 16

Seluruh host = 16-2 = 14 1 untuk  Network ID dan 1 untuk Broadcast

Range Aktif = 192.168.22.1 s/d 192.168.22.14

Network = 192.168.22.0

Broadcast = 192.168.22.15

IP Host Minimal = 192.168.22.1 

IP Host Maximal = 192.168.22.14

Subnetmask = 255.255.255.(256-16) = 255.255.255.240

8. 172.16.0.1/25

2 (32-25) = 2^7 = 128

Seluruh host = 128-2 = 126 1 untuk  Network ID dan 1 untuk Broadcast

Range Aktif = 172.16.0.1 s/d 172.16.0.126

Network = 172.16.0.0

Broadcast = 172.16.0.127

IP Host Minimal = 172.16.0.1 

IP Host Maximal = 172.16.0.126

Subnetmask = 255.255.255.(256-128) = 255.255.255.128

9. 172.16.2.1/26

2 (32-26) = 2^6 = 64

Seluruh host = 64-2 = 62 1 untuk  Network ID dan 1 untuk Broadcast

Range Aktif = 172.16.2.1 s/d 172.16.2.62

Network = 172.16.2.0

Broadcast = 172.16.2.63

IP Host Minimal = 172.16.2.1 

IP Host Maximal =172.16.2.62

Subnetmask = 255.255.255.(256-64) = 255.255.255.192

10. 172.16.1.1/27

2 (32-27) = 2^5 = 32

Seluruh host = 32-2 = 30  1 untuk  Network ID dan 1 untuk Broadcast

Range Aktif = 172.16.1.1 s/d 172.16.1.30

Network = 172.16.1.0

Broadcast = 172.16.1.31

IP Host Minimal = 172.16.1.1 

IP Host Maximal = 172.16.1.30

Subnetmask = 255.255.255.(256-32) = 255.255.255.224

11. 192.168.20.1/28

2 (32-28) = 2^4 = 16

Seluruh host = 16-2 = 14 1 untuk  Network ID dan 1 untuk Broadcast

Range Aktif = 192.168.20.1 s/d 192.168.20.14

Network = 172.168.20.0

Broadcast = 192.168.20.15

IP Host Minimal = 192.168.20.1 

IP Host Maximal = 192.168.20.14

Subnetmask = 255.255.255.(256-16) = 255.255.255.240



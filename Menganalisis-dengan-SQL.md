Selamat datang di latihan SQL!
Dalam pelajaran ini, kamu akan menganalisis database sebagaimana dilakukan di perusahaan asli.
Kamu akan melakukan analisis dengan menerapkan apa yang telah dipelajari dari 3 pelajaran SQL sebelumnya.

# Menganalisis Data
Saya telah membuka situs e-commerce fashion, dan saya ingin meminta bantuanmu untuk melakukan analisis data di database situs tersebut. 

# Database Situs
![image](https://user-images.githubusercontent.com/36031213/192219878-1e3db4f7-58bd-4bc8-9f47-635a467c5c6e.png)

# Konten Database
![image](https://user-images.githubusercontent.com/36031213/192220016-bfd2b63c-781d-4911-92a5-aa5ff7c5a974.png)

# Data Pengguna
![image](https://user-images.githubusercontent.com/36031213/192221483-69d91b8c-cf78-4d74-b647-f33389a9d24e.png)

# Tabel users
Data disimpan di dalam tabel users seperti yang ditampilkan dalam contoh bawah ini. Kolom gender dengan nilai 0 adalah pengguna pria dan nilai 1 adalah pengguna wanita.

![image](https://user-images.githubusercontent.com/36031213/192221630-4a2db650-0950-4067-afa6-0b8aea70b240.png)

# Penerapan
![image](https://user-images.githubusercontent.com/36031213/192224595-f8dfbe76-5c88-4747-a38a-92a634f47163.png)

`select AVG (age) 
from users`

`-- dapatkan semua pengguna pria yang berumur dibawah 20 tahun
select *
from users
WHERE gender = 0
and age < 20`

 
`/* 
dapatkan jumlah total usia unik pengguna dan
kelompokan pengguna tersebut berdasarkan usia
*/
SELECT age, COUNT(*)
FROM users
GROUP BY age;
`
# Analisis Produk (1)
![image](https://user-images.githubusercontent.com/36031213/192227648-79161c6b-cee8-4cd6-97e5-dba92447148c.png)

# Tabel Items
Kolom tabel items disusun sesuai contoh dikiri, dan disimpan seperti contoh dikanan. Dikolom gender, code barang untuk pria adalah 0 dan untuk wanita adalah 1. Sedangkan, untuk barang gender netral adalah 2.
![image](https://user-images.githubusercontent.com/36031213/192227858-4b032165-f9f5-40e8-a5d8-583d6c99fe16.png)

# Penerapan
![image](https://user-images.githubusercontent.com/36031213/192228009-fd0d6d9e-e7d4-47d1-9e48-fd070c411c6b.png)

`-- dapatkan setiap nama barang unik (tanpa duplikat)

SELECT DISTINCT(name)
FROM items;`

`/*
dapatkan nama dan harga setiap produk dan
tampilkan secara mengecil berdasarkan harga
*/

SELECT name, price
FROM items
ORDER BY price DESC;`

`-- dapatkan semua baris dengan nilai string "kaos"

SELECT *
FROM items
WHERE name LIKE '%kaos%';`


# Analisis Produk (2)
Sepertinya kamu sudah menyelesaikan proses analisis produk.

Sudah!
Sekarang saya mau melihat berapa banyak laba dari setiap barang yang terjual!

Bagus sekali.
Untuk melakukannya, kamu harus menggunakan operator aritmatika.
Biar saya jelaskan dalam slide berikutnya!

# Menghitung Laba per Barang
Laba untuk setiap barang terjual dapat dihitung dengan rumus:
harga barang - biaya barang.
Saat menulisnya dalam code, seperti dalam contoh disebelah kanan, kamu bisa mengurangi nilai kolom cost dari kolom price untuk mendapatkan nilai laba.

![image](https://user-images.githubusercontent.com/36031213/192229755-9e0d31a5-2fec-4275-afae-9086bff6e826.png)

# Fungsi Agregat & Operator Aritmetika
Fungsi agregat seperti **MAX, MIN, SUM, dan AVG** dapat digabungkan dengan empat operator aritmatik seperti contoh di bawah ini. Dengan menggabungkan hitungan laba dan margin laba, kamu bisa menentukan produk dengan laba tertinggi atau menghitung laba rata-rata untuk semua produk.

# ORDER BY & Operator Aritmetika
ORDER BY juga dapat digunakan dengan ke empat operator aritmatika seperti yang di tunjukkan di bawah. Menggunakannya dengan laba yang telah dihitung, Anda dapat menyusun data laba tersebut secara menurun atau menaik.

![image](https://user-images.githubusercontent.com/36031213/192230206-99b89738-788d-48f2-96a4-d12eec32ddf8.png)

# Penerapan
![image](https://user-images.githubusercontent.com/36031213/192230321-d9f78724-34e6-406d-b238-04bd04644511.png)

![image](https://user-images.githubusercontent.com/36031213/192234584-4841acce-4862-4213-a5b7-f1f42f321e5a.png)
![image](https://user-images.githubusercontent.com/36031213/192234638-78da9bb4-6d29-4fc5-a33e-d8882063ae40.png)
![image](https://user-images.githubusercontent.com/36031213/192234671-a82d034a-7803-4b19-a4de-deac30758719.png)

# Analisis Produk (3)
Jaket kulit nampaknya yang paling menguntungkan!

Benarkah?
Terima kasih, Ken!
Sekarang, ayo coba bandingkan produk baru kita, hoodie abu-abu dengan barang lainnya. Untuk menyelesaikan tugas ini kamu harus menggunakan subkueri.

Subkueri. . . . Hmm, mungkin saya akan menggunakan Slide Library untuk merefresh pengetahuanku!

# Penerapan
![image](https://user-images.githubusercontent.com/36031213/192234919-635b379d-87f3-4173-9512-a69040100944.png)

![image](https://user-images.githubusercontent.com/36031213/192236031-a3e66366-216f-431c-a831-aabee410787b.png)
![image](https://user-images.githubusercontent.com/36031213/192236093-5f95f925-725d-4da4-9b5e-79195bcb8149.png)

`-- dapatkan semua produk yang harganya lebih tinggi dari harga "hoodie abu-abu"
SELECT name, price
FROM items
WHERE price > (
  SELECT price
  FROM items
  WHERE name = "hoodie abu-abu"
);
`

`
-- dapatkan semua produk yang labanya lebih tinggi dari laba "hoodie abu-abu"
SELECT name, price - cost
FROM items
WHERE price <= 70 AND price - cost > (
  SELECT price - cost
  FROM items
  WHERE name = "hoodie abu-abu"
);
`
# Menganalisis Data Penjualan
Sekarang tolong analisis data penjualan produk yang disimpan di dalam tabel sales_record.

Jadi, tabel ini bisa menunjukkan berapa kali suatu produk terjual?

Tepat sekali!

# Tabel sales_records
Dalam tabel sales_records ada 3 kolom: id produk yang dibeli (item_id), id orang yang membeli (user_id), dan tanggal pembelian (purchased_at).
![image](https://user-images.githubusercontent.com/36031213/192238971-7fa47ef5-089f-4a6f-a589-dabe4e3d3fb1.png)

# Penerapan
![image](https://user-images.githubusercontent.com/36031213/192239175-7320c0d2-82e8-46b9-a8e6-263394dce9a9.png)
![image](https://user-images.githubusercontent.com/36031213/192240852-79582e63-d33f-4697-84f2-21feab55f7e1.png)
![image](https://user-images.githubusercontent.com/36031213/192240903-219effb7-597b-4729-a968-58d583478cec.png)

#Analisis dengan Tabel Gabungan (1)
Penerapan

![image](https://user-images.githubusercontent.com/36031213/192241140-12ba7a2f-37a7-45c2-b75e-694453907fe5.png)
![image](https://user-images.githubusercontent.com/36031213/192242672-0b5489c9-d313-4b6d-b4db-1e1ad8a16e11.png)
![image](https://user-images.githubusercontent.com/36031213/192242740-d2b732f0-832e-41d8-917e-e02b2d4d833b.png)

# Analisis Harian
Saya berhasil menggabungkan tabel untuk mendapatkan total laba dan data lainnya!

Wah, terima kasih ya!
Nah sekarang saya mau melihat dinamika penjualan sehari-harinya. Caranya adalah menggunakan pengelompokan.

Pengelompokan? berarti saya bisa menggunakan GROUP BY untuk mengumpulkan data tersebut! Baiklah akan kucoba!

# Penerapan
![image](https://user-images.githubusercontent.com/36031213/192242949-5ba01f0d-f93a-447a-ad9a-67069fe3b924.png)
![image](https://user-images.githubusercontent.com/36031213/192243371-117452ff-549d-4f4d-b337-4ed061493dcd.png)
![image](https://user-images.githubusercontent.com/36031213/192243414-eac5feaa-97a2-4e22-87bf-abb482c8a606.png)

# Analisis Data Pengguna Kompleks
![image](https://user-images.githubusercontent.com/36031213/192243545-571aa523-88ab-435d-8bf0-7b25bfddb868.png)
![image](https://user-images.githubusercontent.com/36031213/192243641-ae0ba06e-f04b-4a36-a10f-cac4fe048da9.png)

![image](https://user-images.githubusercontent.com/36031213/192244052-09d04a10-b187-4c7a-917a-5b355ddc5848.png)
![image](https://user-images.githubusercontent.com/36031213/192244087-4f3f4a10-b4dc-4803-b686-4e92b71f5be1.png)

# Analisis Data Produk Kompleks
Sepertinya Anda sudah bisa menggabungkan beberapa kueri untuk memperoleh beragam jenis data. Saya yakin Anda sudah memahami SQL dengan baik.

Terima kasih!

Ini adalah bagian terakhir latihan di pelajaran ini.
Kueri SQL akan menjadi lebih rumit, tetapi sabarlah untuk mempelajarinya, saya yakin Anda pasti bisa menguasainya.

Akan kuusahakan!

# Penerapan
![image](https://user-images.githubusercontent.com/36031213/192244389-dfec6199-0854-41dc-8f35-07e18249ebb8.png)

![image](https://user-images.githubusercontent.com/36031213/192244690-306840dd-8364-4f97-b032-622604f21d70.png)
![image](https://user-images.githubusercontent.com/36031213/192244724-2a0cfeb3-b053-4e57-bf5a-c0dbd4809b7e.png)
![image](https://user-images.githubusercontent.com/36031213/192244758-b52c0d0d-2136-4b9a-950b-7ff3d269d8cd.png)

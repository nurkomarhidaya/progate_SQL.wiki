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





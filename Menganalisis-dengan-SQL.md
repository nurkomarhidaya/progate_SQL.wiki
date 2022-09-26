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






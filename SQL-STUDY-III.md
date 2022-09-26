Dalam pelajaran ini, Anda akan mempelajari cara mengerjakan sejumlah tabel dan menggunakan
statement SQL jenis baru untuk mendapatkan data dengan cara yang lebih advance.
Ayo kita pelajari analisis data tingkat advance!

# Tabel Baru
- Setelah mulai terbiasa dengan SQL, sekarang waktunya mencoba analisis data yang lebih rumit! Ken, coba mulai analisa sebuah topik yang menarik. Apa kira-kira?
- Saya sedang tertarik dengan sepak bola!
- Bagus! Jadi kita bisa melakukan analisis tim sepak bola. Cukup menarik kah?
- Menarik Guru Domba! Saya ingin tahu lebih banyak tentang pemain favorit saya!

# Tabel players
![image](https://user-images.githubusercontent.com/36031213/192082139-85ea609e-3993-4c06-b45c-dba34eb18b66.png)

# Penerapan
![image](https://user-images.githubusercontent.com/36031213/192082159-19a0057b-e823-4208-8de2-7f55de69838d.png)
![image](https://user-images.githubusercontent.com/36031213/192082357-338536cb-bc7b-46ff-87f9-c84db6ffac04.png)

![image](https://user-images.githubusercontent.com/36031213/192082346-94f151e7-99f9-489c-96aa-f1aabd53f86c.png)
![image](https://user-images.githubusercontent.com/36031213/192082352-fee88b96-1b4d-4504-99a3-9053cab94f31.png)

# Menggunakan 2 Statement SQL
- Saya pikir Will adalah pencetak gol terbanyak, tapi setelah melihat data, sepertinya saya salah.
- Ya, mengambil kesimpulan melalui data sangatlah penting. Ngomong-ngomong, apakah kamu merasa  untuk mendapatkan data ini, penulisan code-nya agak panjang? 
- Ya, saya merasa untuk mendapatkan data ini, penulisan 2 statement SQL ini sedikit panjang. 
- Baiklah, saya akan mengajari Anda teknik yang lebih advance, yaitu subkueri! Dengan subkueri, Anda bisa mendapatkan data yag sama hanya dengan 1 statement SQL!

# Subkueri
Dalam SQL, Anda dapat menulis statement dalam statement, statement ini dinamakan subkueri. Hal ini memungkinkan Anda menggabungkan beberapa statement SQL menjadi 1 sehingga Anda bisa mendapatkan data yang lebih kompleks. Contoh di bawah ini menunjukkan cara mendapatkan "nama pemain dengan skor yang lebih tinggi dari Will".

![image](https://user-images.githubusercontent.com/36031213/192082618-69e74eb2-918b-4b2a-9694-ae78c982eb42.png)

# Menulis Subkueri
Anda dapat membuat subkueri dengan meletakkannya dalam tanda kurung, seperti di bawah ini. Menulis subkueri umumnya sama seperti menulis statement SQL, kecuali subkueri tidak memerlukan titik koma. Hanya satu titik koma yang diperlukan di akhir statement SQL.
![image](https://user-images.githubusercontent.com/36031213/192082671-88e84699-e27e-49bc-8a7f-dba9c248d546.png)

# Alur Menjalankan Code
Jika statement SQL mencakup subkueri, code subkueri-nya akan dijalankan terlebih dahulu sebelum bagian luar statement SQL-nya, seperti contoh di bawah ini.
![image](https://user-images.githubusercontent.com/36031213/192176886-1a1f4335-1d63-4ea4-9a85-7f777c61e60f.png)

![image](https://user-images.githubusercontent.com/36031213/192176917-d2bff2b6-f07d-4579-87e8-dd516ef44b88.png)

![image](https://user-images.githubusercontent.com/36031213/192195063-1cc6a12a-feab-4b01-8ec5-e69c773929f4.png)
![image](https://user-images.githubusercontent.com/36031213/192195076-3c44d23b-59e3-4549-9e95-1fa2926b27bd.png)

# Membuat Data Lebih Mudah Dibaca
Guru Domba, berkat Anda, saya sudah memahami subkueri! Akan tetapi, adakah cara untuk menyimpan hasil pengelolahan data agar mudah dicari pas saya membutuhkanya? 

Ada! Kita dapat menggunakan AS untuk menyimpan dan mengubah nama hasil pengolahan data kita. Saya akan menunjukkan caranya.

# Menggunakan AS
Dengan menggunakan **AS**, Anda dapat membuat label sementara untuk tabel dan nama kolom. Untuk melakukannya, gunakan syntax: _column_name AS "Nama Baru"_.
Ini akan menampilkan _column_name sebagai Nama Baru_.
![image](https://user-images.githubusercontent.com/36031213/192195640-ff684865-8f88-41e2-b142-fffdef3cd2f6.png)

# Penerapan
![image](https://user-images.githubusercontent.com/36031213/192195769-908068b4-ab19-4194-b27d-8b3399c196d8.png)

![image](https://user-images.githubusercontent.com/36031213/192196948-60ebcd15-36c9-44cf-aa58-3826b44fa2aa.png)
![image](https://user-images.githubusercontent.com/36031213/192196971-e4434998-516c-4fcb-8359-85f011c50841.png)

# Tabel countries
![image](https://user-images.githubusercontent.com/36031213/192197022-fd982c02-edfb-42db-888a-51a5a8c01048.png)

# Penerapan
![image](https://user-images.githubusercontent.com/36031213/192197059-8340467a-f1bb-46f2-917e-ec3bc84e71d0.png)
![image](https://user-images.githubusercontent.com/36031213/192197383-85d29cb2-8cf1-4c0f-b0cd-5348cbb6cacd.png)

# Menggabungkan Tabel (1)
Saya sudah memikirkannya, apakah kita bisa menggunakan data pemain dan data spesifik negara sekaligus? Saya ingin tahu apakah pemain dari sebuah negara memiliki kesamaan!

Pemikiran yang bagus, Ken! Tentu, kita bisa menggunakan beberapa tabel sekaligus. Kita harus melakukan persiapan agar dapat menggunakan tabel players dan tabel countries. 

# Menggabungkan Tabel (2)
Untuk menggunakan tabel secara bersamaan, kita harus menambahkan dua kolom, yaitu foreign key (kunci asing) dan primary key (kunci utama)! Karena sudah ada kunci utama (id) di tabel countries, kita cukup menambahkan kunci asing (country_id) ke tabel players.

Terima kasih, Guru! jadi kedua baris akan terhubung jika foreign key dan primary key sama?

Tepat sekali. Saya akan mengajari Anda lebih banyak tentang foreign key dan primary key di slide berikutnya.
![image](https://user-images.githubusercontent.com/36031213/192197546-a4bd7f25-e110-4c34-86a8-ee504719782d.png)

# Cara Penggabungan Tabel
Di SQL, foreign key dan primary key digunakan untuk menyambungkan tabel. Dengan menentukan primary key di tabel lain dengan foreign key, Anda dapat menyambungkan tabel.
![image](https://user-images.githubusercontent.com/36031213/192197633-333a4aa5-29e1-429f-8ec9-6a4dd1e139b7.png)

# Manfaat Menggabungkan Tabel
Menggabungkan dua tabel memiliki keuntungan lebih dibandingkan menggabungkan kolom. Salah satunya adalah memudahkan pengelolaan data, seperti yang ditampilkan di bawah ini.
![image](https://user-images.githubusercontent.com/36031213/192197708-19ba2a68-92be-4e7a-938f-729009a2cb3f.png)

# Penerapan
![image](https://user-images.githubusercontent.com/36031213/192197946-841c465e-a656-4bba-994a-b9a9390b296f.png)
![image](https://user-images.githubusercontent.com/36031213/192198066-77cff411-d3c1-46d5-9a2f-a67a978e0950.png)

# Menggabungkan Tabel
Mantap! Kita dapat menggunakan ke dua data pemain dan data negara sekaligus! Tetapi saya merasa sedikit sulit untuk memahaminya. Adakah cara yang lebih mudah?

Tentu saja, kita bisa menggabungkan tabel menggunakan JOIN. Jika Anda menggunakan JOIN, Anda bisa mendapatkan data dari hasil tabel yang digabungkan dengan cara yang sama layaknya dari satu tabel.

Serius? Ajari saya lebih lanjut donk tentang JOIN!

# Apa itu JOIN?
**JOIN** digunakan untuk menggabungkan beberapa tabel menjadi satu. Kondisi untuk penggabungan ditentukan dengan **ON**. Setelahnya, Anda bisa mendapatkan data dari tabel hasil gabungan selayaknya dari satu tabel. Di bawah ini adalah contoh cara menggabungkan dua tabel, **tabel_a** dan **tabel_b**.
![image](https://user-images.githubusercontent.com/36031213/192199529-edf5f6a7-60ed-4b68-8de5-78d7821f7928.png)

# Kondisi Penggabungan
Untuk menulis kondisi penggabungan, gunakan syntax: _ON table_a.column_name = table_b.column_name_.
Dalam contoh di bawah bagian kanan, _country_id_ tabel _players_ dan _id_ tabel _countries_ digunakan untuk penggabungan.

![image](https://user-images.githubusercontent.com/36031213/192199707-4d181061-052d-43f3-9c53-974c700d02f2.png)

# Perintah Eksekusi untuk JOIN
Seperti yang ditampilkan contoh dibawah ini, jika statement SQL berisi klausa JOIN, JOIN akan dijalankan terlebih dahulu. Berikutnya, SELECT akan dijalankan di tabel gabungan.
![image](https://user-images.githubusercontent.com/36031213/192200334-2938efb6-5814-4f5c-91b1-e6993c106d25.png)

# Penerapan
![image](https://user-images.githubusercontent.com/36031213/192201447-2c4673fb-0d36-4c64-bcdf-b93f0a45e072.png)
![image](https://user-images.githubusercontent.com/36031213/192201830-79db62f5-cd44-435f-a3bb-e97a2970192d.png)

# Mendapatkan Data dengan JOIN
JOIN memang sangat berguna! Saya ingin menggunakannya lebih sering! 

Semangat yang bagus!
Apakah Anda melihat ada dua kolom name di tabel yang digabungkan?

Ya! Itu akan sangat membingungkan saat harus mendapatkan baris dari hanya salah satu kolom name. 

Tidak perlu khawatir, Ken. Ada method untuk menentukan kolom dengan nama yang sama beberapa tabel. 

# Menentukan Kolom Bernama Sama di Beberapa Tabel (1)
Jika terdapat nama kolom yang sama di lebih dari satu tabel, nama tersebut harus ditentukan dengan: table_name.column.name. Di bawah ini adalah contoh kolom name yang terdapat di beberapa tabel.
![image](https://user-images.githubusercontent.com/36031213/192201983-7a68133a-596f-40a9-8370-4e1fa58b64f7.png)

Menentukan Kolom Bernama Sama di Beberapa Tabel (2)
Syntax _table_name.column_name_ juga bisa ada di klausa _WHERE_. Saat menangani beberapa tabel, penting untuk diingat bahwa mungkin terdapat nama kolom yang sama di tabel yang berbeda
![image](https://user-images.githubusercontent.com/36031213/192203185-f7d00e45-b350-4daf-ab21-4b7e28bf3261.png)

# Alur Pengerjaan Code
Coba periksa alur pengerjaan statement SQL. Perhatikan bahwa FROM & JOIN dijalankan diawal karena tabel harus dibentuk sebelum pencarian SQL dapat dijalankan.
![image](https://user-images.githubusercontent.com/36031213/192203273-23eb997f-eaf4-498c-ac70-49276db58e30.png)

# Penerapan
![image](https://user-images.githubusercontent.com/36031213/192203503-96d61d2a-485a-434a-9d4a-9e1052ac64c7.png)

![image](https://user-images.githubusercontent.com/36031213/192206307-8e8897e9-3a8a-46d0-aa01-855b09bf6d9f.png)
![image](https://user-images.githubusercontent.com/36031213/192206334-7f01cc5b-eca3-42a4-a754-088bb82b0dab.png)

# Tabel teams (1)
![image](https://user-images.githubusercontent.com/36031213/192206418-683c71a8-f28a-4ff6-bfe9-e41af104dc8c.png)

# Tabel teams (2)
![image](https://user-images.githubusercontent.com/36031213/192206593-1c1824ae-33b1-48e6-b202-d129555f9aaa.png)

# Memasukan Baris NULL
Saat menggunakan **JOIN**, pengerjaan code dijalankan berdasarkan tabel yang ditentukan dengan **FROM**. Namun, baris dengan nilai foreign key NULL, seperti yang ditampilkan contoh di bawah ini, tidak akan ditampilkan di hasil yang dijalankan.
![image](https://user-images.githubusercontent.com/36031213/192206855-820763d1-a06b-4d1c-941c-f6c5192b5e39.png)

# Penerapan
![image](https://user-images.githubusercontent.com/36031213/192206916-45eb4ae8-afdd-4e5f-a676-077116310e78.png)

![image](https://user-images.githubusercontent.com/36031213/192209374-f7bff3bb-d584-4b49-8549-83fe7aacf311.png)
![image](https://user-images.githubusercontent.com/36031213/192209409-b04a1c89-48ad-4ebc-86e8-9b6fb6b48db5.png)

# Perbandingan dengan NULL
![image](https://user-images.githubusercontent.com/36031213/192209597-bd72233f-b30e-4393-a840-63b6929a259e.png)

# LEFT JOIN
Menggunakan LEFT JOIN Anda bisa mendapatkan semua data tabel yang ditentukan di klausa FROM. Baris dengan nilai foreign key NULL juga akan ditampilkan dihasil yang dijalankan, sebagai NULL.
![image](https://user-images.githubusercontent.com/36031213/192209720-a3ba47a6-3311-40fe-8edf-9a42efb08dd6.png)

# Penerapan
![image](https://user-images.githubusercontent.com/36031213/192209845-3efa6c79-b986-4068-94a2-21b51889b799.png)
![image](https://user-images.githubusercontent.com/36031213/192210200-6b873de8-daf5-475b-8e95-eb95aad15ea1.png)
![image](https://user-images.githubusercontent.com/36031213/192210231-bfe7098f-8b24-4347-82cc-51aff362370e.png)

# Menggabungkan 3 Tabel atau Lebih
Penggabungan tabel memang sangat berguna! Saya penasaran, dapatkah saya menggabungkan 3 tabel sekaligus?

Tentu saja! Anda dapat menggabungkan banyak tabel menggunakan JOIN berulang kali!

# JOIN dengan Beberapa Tabel
JOIN adalah statement SQL tunggal yang dapat digunakan lebih dari sekali. Perhatikan bahwa, meskipun Anda menggunakan JOIN lebih dari satu kali, Anda hanya perlu menulis FROM satu kali.
![image](https://user-images.githubusercontent.com/36031213/192210460-7e8232d1-49cf-44bf-80b7-d851683f00cf.png)

# Penerapan
![image](https://user-images.githubusercontent.com/36031213/192210522-3aca53a4-cfbd-45be-8d83-db2c9b20c109.png)

![image](https://user-images.githubusercontent.com/36031213/192210828-aeea6b06-5958-470f-8595-ad6040fed2ed.png)

`SELECT *
FROM players
JOIN countries
ON players.country_id = countries.id
LEFT JOIN teams
ON players.previous_team_id = teams.id
;`

# Mempraktikkan Hal Yang Sudah Anda Pelajari
# Penerapan
![image](https://user-images.githubusercontent.com/36031213/192211386-6ba7e590-fe40-41e1-88b2-3df88c1e92eb.png)

EXERCISE 1,2 and 3

`SELECT name AS "nama pemain", height AS "tinggi pemain"
FROM players
WHERE height > (
  SELECT AVG(height)
  FROM players
)
;`

`SELECT *
FROM players
JOIN countries
ON players.country_id = countries.id
WHERE countries.name = "Jepang"
AND height >= 180
;`

`SELECT countries.name AS "nama negara", AVG(goals) AS "skor rata-rata" 
FROM players
JOIN countries
ON players.country_id = countries.id
GROUP BY countries.name
;`


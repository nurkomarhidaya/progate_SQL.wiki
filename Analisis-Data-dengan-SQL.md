![image](https://user-images.githubusercontent.com/36031213/191149964-2f536f46-2fbe-4812-8789-4a52fdab9db4.png)

# Database
**Database** adalah tempat untuk menyimpan string dan angka. Contohnya, seluruh data "postingan" media sosial seperti Twitter dan "pelajaran" di Progate akan disimpan didalam database. ("string" adalah sederet karakter)

![image](https://user-images.githubusercontent.com/36031213/191150165-51a94f6a-355b-4e15-8f6d-62ff86fba1db.png)

# Struktur Database
Database mengelola data didalam tabel seperti gambar dikiri. Secara vertikal, data disusun dalam kolom dan secara horizontal, data disusun dalam baris. Didalam database, kita bisa membuat banyak tabel.

![image](https://user-images.githubusercontent.com/36031213/191151484-ebd3c581-ffc7-4940-9dbb-6e511f89628a.png)

# Tabel untuk Pelajaran ini
Untuk pelajaran ini, kita akan menggunakan tabel bernama purchases yang berisi data tentang pesanan belanja yang dibuat oleh karakter-karakter Progate. Mari kita lihat lebih detail melalui latihan dihalaman berikutnya.

![image](https://user-images.githubusercontent.com/36031213/191154573-a3f45b3f-3d44-4ea1-8b4a-fd740b04054a.png)


![image](https://user-images.githubusercontent.com/36031213/191151627-c64b5039-aa7d-4a80-b1e2-61704027ff5e.png)

![image](https://user-images.githubusercontent.com/36031213/191151825-6d8f1f85-ca9a-4124-8111-9fe74c401c89.png)

# Apa itu Kueri?

![image](https://user-images.githubusercontent.com/36031213/191151934-1b7e6c26-8417-496d-b93d-ff34b4e95b4f.png)

# SELECT
Dalam SQL, kita menggunakan klausa SELECT untuk mendapatkan data dari database. SELECT digunakan untuk memilih dan mengakses kolom data yang ingin anda olah.

![image](https://user-images.githubusercontent.com/36031213/191152322-2df95c0d-8301-45ef-9047-33c23dfb3555.png)

# FROM
Biasanya setiap database terdiri dari beberapa tabel. Karena inilah, kita harus menggunakan klausa FROM untuk memilih salah satu tabel tersebut. Dengan menggunakan SELECT & FROM, maka kita dapat secara spesifik memilih kolom tertentu dari tabel tertentu untuk diakses dan diolah.

![image](https://user-images.githubusercontent.com/36031213/191152667-996fcd94-6271-424a-927b-7f1b71aaaafa.png)

# Menyelesaikan Kueri SQL
Untuk "mengakhiri" statement SQL, berikan titik koma di akhir statement tersebut. Anda dapat menulis statement SQL dalam satu baris, tapi agar mudah dibaca, gunakan baris baru untuk setiap pernyataan klausa-nya. SQL tidak case-sensitive, Anda bebas untuk menggunakan huruf besar atau kecil, tetapi kami sarankan agar Anda mengikuti format penulisan seperti gambar dibawah.

![image](https://user-images.githubusercontent.com/36031213/191152949-66ad6075-061c-4fb1-9f3b-d0e8d8e2bdac.png)

# Exercise1.sql - Exercise2.sql
![image](https://user-images.githubusercontent.com/36031213/191153351-48af8894-bef0-4885-8d29-9972fc764fb7.png)

# Memilih Banyak Kolom
![image](https://user-images.githubusercontent.com/36031213/191153549-fcf985e1-9396-4b1d-b1b4-03c1fd59c8c9.png)

# Mengambil Data dari Beberapa Kolom
Jika Anda ingin mengambil data dari beberapa kolom, gunakan koma untuk memisahkan setiap nama kolom, seperti dibawah ini.
![image](https://user-images.githubusercontent.com/36031213/191153671-0fb2f882-76d6-4e22-87de-78c759dbb288.png)

# Memilih dari Semua Kolom
Jika Anda ingin mendapatkan data dari semua kolom dalam tabel, gunakan simbol ( * ).

![image](https://user-images.githubusercontent.com/36031213/191155545-9ebc78a5-a69f-4b14-9b5d-278dfd8757a8.png)

# Exercise1.sql dan Exercise1.sql
![image](https://user-images.githubusercontent.com/36031213/191156144-dbfa745b-1da0-4185-a629-59d2bc994c90.png)

# Mendapatkan Baris Tertentu
![image](https://user-images.githubusercontent.com/36031213/191156354-2c4610a8-ed2a-4a39-a8d1-5676214fdaa9.png)

# WHERE
Untuk mendapatkan baris tertentu, gunakan klausa **WHERE**. Sampai disini, kita sudah mempelajari cara untuk mengakses kolom di tabel tertentu untuk mendapatkan baris-barisnya. Dengan menggunakan **WHERE** kita dapat secara spesifik menunjukkan baris yang memiliki data tertentu.

![image](https://user-images.githubusercontent.com/36031213/191392724-5d8275b0-fc8a-408b-b112-bff86ba952f8.png)

# WHERE (lanjutan)
Gunakan tanda = seperti contoh di bawah ini untuk menunjukkan baris mana yang ingin Anda ambil dari tabel dalam database

![image](https://user-images.githubusercontent.com/36031213/191392867-f8433d73-9f12-4c68-b5d1-b8671d9b32a2.png) 
![image](https://user-images.githubusercontent.com/36031213/191392835-eeec658d-4a3e-4c63-a20a-7b254903efdd.png)

# Mengambil Baris "Makanan"
Disini kita akan belajar cara mendapatkan baris yang nilai kolom "category"-nya adalah "makanan". Jangan lupa akan peraturan jenis data dalam SQL. Data berbentuk teks seperti "makanan"_ harus dimasukkan dalam tanda kutip_. Kita akan belajar tentang jenis data yang lain dalam pelajaran selanjutnya.

![image](https://user-images.githubusercontent.com/36031213/191393732-db4687f2-fde6-4178-a915-63d6db70d786.png)

# Penerapan
![image](https://user-images.githubusercontent.com/36031213/191393813-28465b4c-310d-442f-ad18-91db5ff06caa.png)
![image](https://user-images.githubusercontent.com/36031213/191394107-0caf12fc-6357-4e56-b15b-1b71e6820c9c.png)

# Beberapa Kolom dengan Kondisi
![image](https://user-images.githubusercontent.com/36031213/191394207-e7393b45-ef51-4699-b09f-57511a61593d.png)

# Jenis Data
Ada peraturan menyimpan data di dalam database, namanya **jenis data**. Hal ini digunakan untuk menyatakan berbagai jenis data seperti teks (string), angka (integer/number), dan bahkan tanggal (date).

![image](https://user-images.githubusercontent.com/36031213/191394284-c9fada6a-6bac-4798-a204-d757cccfca20.png)

# Jenis Data (lanjutan)
Setiap kolom dalam tabel memiliki jenis data yang berbeda. Jenis data tabel yang akan digunakan dalam pelajaran ini dapat dilihat dari gambar dibawah ini
![image](https://user-images.githubusercontent.com/36031213/191394336-47f49c8d-c110-487a-b010-0bfdd0388f45.png)

# Data Angka
Mari kita coba menulis kueri untuk menampilkan semua baris yang memenuhi syarat "produk dengan harga $10". Harga dalam kolom "price" disimpan sebagai jenis data integer. Ingatlah, untuk jenis data angka/integer _Anda tidak perlu menggunakan tanda petik_.

![image](https://user-images.githubusercontent.com/36031213/191394562-70af2450-cb9a-4fc5-bf7e-680cb5047477.png)

# Data Tanggal
Selanjutnya, kita akan menampilkan baris dengan tanggal "2018-10-10". Data dalam kolom "purchased_at" disimpan sebagai jenis data "tanggal". Untuk jenis data tanggal, _diperlukan tanda kutip_. Jadi, jangan lupa menulis tanda kutip pada setiap penulisan nilai data tanggal!
![image](https://user-images.githubusercontent.com/36031213/191394661-1a91ddb5-e895-4915-9986-930bec43736a.png)

# Tinjauan Ulang Jenis Data
Kita harus mempertimbangkan berbagai karakteristik setiap jenis data. Tapi, untuk pelajaran ini, Anda hanya perlu mengingat 3 jenis data seperti yang ditampilkan dalam gambar dibawah.
![image](https://user-images.githubusercontent.com/36031213/191394708-7b31243a-52d8-4c14-8f24-076bf866227f.png)

# Terapan
![image](https://user-images.githubusercontent.com/36031213/191394749-030709ff-e814-43d0-9330-16a681fdddaa.png)

![image](https://user-images.githubusercontent.com/36031213/191394928-c0b3afff-9cbf-44cc-960e-bbcde9fd2f92.png)
![image](https://user-images.githubusercontent.com/36031213/191394948-3ba2c178-6ee9-4534-a44e-d1d2c3e4c531.png)

# Menampilkan Data Dengan Harga "$10 atau lebih"
![image](https://user-images.githubusercontent.com/36031213/191395009-127be200-3b95-43d0-9b87-5f00221f95ae.png)
![image](https://user-images.githubusercontent.com/36031213/191395023-24494d8b-5022-41ee-8891-2f09b52efc7b.png)

# Operator Perbandingan
Selain tanda =, terdapat simbol lain yang dapat digunakan dalam klausa **WHERE**. Mereka disebut operator perbandingan. Seperti operator **lebih dari** dan **kurang dari** pada gambar dikiri bawah. Dengan ini, Anda dapat membuat kondisi seperti "jika kolom harga lebih dari atau sama dengan $10" untuk menampilkan baris dengan data yang sesuai

![image](https://user-images.githubusercontent.com/36031213/191395193-e938d73d-36e3-43f1-89dd-ab28d195edf8.png)

# Operator Perbandingan (lanjutan)
Selain data angka didalam kolom "price", operator perbandingan dapat digunakan pada jenis data "tanggal" seperti pada kolom "purchased_at". Jangan lupa gunakan tanda kutip untuk nilai tanggalnya!
![image](https://user-images.githubusercontent.com/36031213/191395306-d478a81f-260c-4ab2-83c1-fd0b3263b9d1.png)

# Penerapan
![image](https://user-images.githubusercontent.com/36031213/191395564-29414cc5-dd9f-4b0c-a057-a984a7ec3e3b.png)
![image](https://user-images.githubusercontent.com/36031213/191395584-22f03a94-7648-48ab-a077-1ac50c5b2b23.png)
![image](https://user-images.githubusercontent.com/36031213/191395613-dbc24c45-77f2-4cb8-8659-a38dec9bb68c.png)

# Baris yang Berisi "Puding"
![image](https://user-images.githubusercontent.com/36031213/191395689-34bbbd09-6b15-44ea-8d75-d722466f2305.png)
![image](https://user-images.githubusercontent.com/36031213/191395711-601cb15d-30ed-4fc5-b4a8-daab60328238.png)

# Operator LIKE
Saat ingin menampilkan baris yang berisi karakter tertentu, gunakan operator **LIKE**. Sebagaimana ditampilkan di bawah, kamu bisa menetapkan kondisi untuk menampilkan "baris yang berisi string tertentu" di kolom yang diinginkan.
![image](https://user-images.githubusercontent.com/36031213/191395871-bd4d7f52-d185-4c92-a498-69b3b036f6f5.png)

# Wildcard
Untuk menggunakan operator **LIKE**, Anda harus belajar tentang **wildcard**. Dalam dunia pemrograman, "wildcard" adalah _simbol untuk menggantikan satu / beberapa karakter dalam sebuah string_. Simbol wildcard (%) dapat digunakan dengan operator **LIKE**. Berikut ini adalah contoh menggunakan wildcard untuk menampilkan semua baris yang berisi "puding" di kolom "name".
![image](https://user-images.githubusercontent.com/36031213/191396055-7b7117b3-2892-427f-a110-27912363f5e9.png)

# Penerapan
![image](https://user-images.githubusercontent.com/36031213/191397066-e5204a75-4bc2-460e-b557-ba11b9c671c0.png)
![image](https://user-images.githubusercontent.com/36031213/191397092-f46df626-c65d-4682-85c8-7e32bdd7c258.png)

# Menggunakan LIKE dengan Wildcard
![image](https://user-images.githubusercontent.com/36031213/191397151-34f89d72-f178-45db-85ed-2fce50ab3658.png)

# Pencarian Prefiks
Wildcard bisa digunakan di awal dan akhir sebuah string. Seperti di bawah ini, wildcard "puding%" bisa digunakan untuk mencari "puding" dan semua nilai di database yang diawali dengan "puding" (lihat contoh dibawah). Pencarian ini disebut pencarian prefiks.
![image](https://user-images.githubusercontent.com/36031213/191397239-a2a22395-68bc-4b76-a748-5ea857edec7f.png)

# Pencarian Postfiks
Kamu juga bisa mencari nilai-nilai dengan akhir string tertentu, misalnya "%puding" (lihat contoh dibawah ini). Semua nilai yang diakhiri dengan string "puding" akan ditampilkan. Pencarian semacam ini disebut **pencarian postfiks**.
![image](https://user-images.githubusercontent.com/36031213/191397341-1c8a2f50-4b8d-43cd-95ba-66c0961319ba.png)

# Penerapan
![image](https://user-images.githubusercontent.com/36031213/191397410-7b9aa6f1-8bbf-4db2-81d5-bd6113e67002.png)

![image](https://user-images.githubusercontent.com/36031213/191397960-d458871c-5fb5-4841-ae09-3a8ad79a6df9.png)
![image](https://user-images.githubusercontent.com/36031213/191397990-0630ba7e-195c-4245-830b-1368dd22b6d0.png)

# Menggunakan Kondisi Negatif
![image](https://user-images.githubusercontent.com/36031213/191398104-8fd057c2-b10e-4fca-847d-43c57b4402a6.png)
![image](https://user-images.githubusercontent.com/36031213/191398125-3269d2d4-b694-4cef-ae0b-a06c6282cc11.png)

# Operator NOT
Untuk menampilkan baris yang tidak memiliki nilai tertentu, gunakan operator **NOT**. Sebenarnya, **NOT** bisa digunakan didepan semua operator yang sudah kita pelajari. Dengan begitu, semua baris yang _tidak memenuhi kondisi yang ditentukan_ akan ditampilkan.
![image](https://user-images.githubusercontent.com/36031213/191398341-07a795fb-40c9-4fc0-9e18-0ff45d8ea9b7.png)

# Penerapan
![image](https://user-images.githubusercontent.com/36031213/191398400-cb7250ee-5d92-42d7-bda4-153b53113be3.png)

![image](https://user-images.githubusercontent.com/36031213/191399412-2ac2ea0d-9363-482c-b0d4-85d6b25f79eb.png)
![image](https://user-images.githubusercontent.com/36031213/191399438-a8f37f44-8ab9-4457-9fbc-05eac7ed8931.png)

# Baris dengan Kolom NULL
![image](https://user-images.githubusercontent.com/36031213/191399512-01b53782-c5a7-4589-8653-6b2f0dcee69a.png)

# Apa itu NULL?
![image](https://user-images.githubusercontent.com/36031213/191399565-588b1c8f-9879-48af-bc83-39227d1f23d9.png)
![image](https://user-images.githubusercontent.com/36031213/191399617-02707cdc-b472-428a-bf85-d5270261a431.png)

# Menampilkan Baris dengan Nilai NULL
Untuk memilih baris yang berisi nilai NULL dikolom tertentu, gunakan IS NULL. Sebagai contoh di bawah ini, dengan kondisi misalnya "WHERE column_name IS NULL" kita bisa mencari baris dimana kolomnya bernilai NULL. Ini berguna disituasi dimana kita mau mencari kolom yang kita lewatkan tanpa sengaja.

![image](https://user-images.githubusercontent.com/36031213/191399741-bce78d08-1345-404f-a60e-0aaf9395345d.png)

# Menampilkan Baris Tanpa Nilai NULL
Sebaliknya, **IS NOT NULL** dapat digunakan untuk menampilkan baris yang tidak berisi nilai NULL untuk kolom tertentu.
![image](https://user-images.githubusercontent.com/36031213/191399832-10764e33-e8aa-4e12-996f-838b2c73811a.png)

# Membandingkan Nilai dengan NULL
Untuk mendapatkan baris dimana kolom tertentu berisi atau tidak berisi NULL, kamu tidak dapat menggunakan operator =. Hati-hati jangan sampai melakukan kesalahan ini.
![image](https://user-images.githubusercontent.com/36031213/191399927-07f3b4e0-d6c4-4bc8-8471-d785a4f5d577.png)
![image](https://user-images.githubusercontent.com/36031213/191400335-633e47bc-83f1-47f5-9da9-cc222d877034.png)
![image](https://user-images.githubusercontent.com/36031213/191400365-974ca31b-c0fc-408b-b1e7-19d87a96fe96.png)

# Mencari Makanan Guru Domba
![image](https://user-images.githubusercontent.com/36031213/191400810-377d33eb-bc81-4b0b-9a10-517afce614af.png)

# Operator AND
Dengan menggunakan AND, kita bisa menentukan beberapa kondisi atau syarat untuk klausa WHERE. Gunakan struktur "WHERE kondisi1 AND kondisi2" untuk mencari baris yang memenuhi kedua kondisi.
![image](https://user-images.githubusercontent.com/36031213/191400878-51963828-914c-4eda-874a-7b4223a9b3a1.png)

# Operator OR
Seperti operator **AND**, operator **OR** dapat digunakan di kueri SQL untuk memasukkan beberapa kondisi. Gunakan struktur "WHERE kondisi1 OR kondisi2" untuk mencari baris yang memenuhi salah satu kondisi (atau keduanya).
![image](https://user-images.githubusercontent.com/36031213/191401452-3e458ffa-a36d-4c28-b68c-462949e0dd12.png)

# Penerapan
![image](https://user-images.githubusercontent.com/36031213/191401511-90dd8242-14ca-4ce8-9e51-9e0196865ac0.png)

![image](https://user-images.githubusercontent.com/36031213/191401823-b0c958a2-77c7-46ff-ba74-8c8b27b9c0c1.png)
![image](https://user-images.githubusercontent.com/36031213/191401863-5908442d-c1fb-4333-972b-6563d7070020.png)

# Mengurutkan Baris
![image](https://user-images.githubusercontent.com/36031213/191402168-99f9f7ed-1b2c-4148-8165-bb1519585980.png)
![image](https://user-images.githubusercontent.com/36031213/191402198-fc1157f5-bda0-49de-8a12-bada37c89e62.png)

# ORDER BY (1)
Dalam SQL, kamu bisa mengurutkan baris menggunakan **ORDER BY**. Kamu juga bisa memilih kolom tertentu yang ingin kamu urutkan, seperti contoh berikut ini. Kamu juga harus menentukan bagaimana cara pengurutannya di bagian akhir kueri.

![image](https://user-images.githubusercontent.com/36031213/191404018-95775755-efff-40df-a46f-baf769788f8e.png)

# Urutan Naik & Turun
**ORDER BY** memerlukan method untuk mengurutkan data secara "menurun (DESC)" atau "menaik (ASC)". Urutan naik akan meletakkan nilai terkecil terlebih dahulu. Sedangkan urutan turun akan meletakkan nilai terbesar terlebih dahulu. Dalam code SQL, **ASC** digunakan untuk "ascending (menaik)" sedangkan **DESC** digunakan untuk "descending (menurun)".
![image](https://user-images.githubusercontent.com/36031213/191404219-2da2752c-02da-4cb0-9b0e-fd373c39c258.png)

# ORDER BY (2)
Jika menuliskan **ORDER BY** di akhir sebuah statement SQL, hasil akan diurutkan seperti contoh di bawah ini.
![image](https://user-images.githubusercontent.com/36031213/191404356-07b936e8-33bb-401a-aeef-18fce5ff00e2.png)

# ORDER BY (3)
karena **ORDER BY** digunakan diakhir statement SQL, **ORDER BY** dapat digunakan dengan klausa WHERE seperti gambar dibawah.
![image](https://user-images.githubusercontent.com/36031213/191406479-a9173241-ff9d-46ef-a54d-21693adc94a4.png)

# Penerapan
![image](https://user-images.githubusercontent.com/36031213/191406795-f05fae1a-b762-4584-a485-f0c15f7823f0.png)
![image](https://user-images.githubusercontent.com/36031213/191406827-cb4e9342-1025-4b54-9b75-6d44d270ddb4.png)
![image](https://user-images.githubusercontent.com/36031213/191406840-cc5af7d6-8ab4-4856-ab3a-3015a95e373e.png)

# Hanya Menampilkan Baris yang Diperlukan
![image](https://user-images.githubusercontent.com/36031213/191406884-34c7d453-f388-4be6-bcfc-6e13de86cde0.png)

# LIMIT (1)
Untuk menentukan "jumlah maksimum hasil" tertentu, gunakan **LIMIT**.
Lihat cara kerjanya pada contoh di bawah ini.

![image](https://user-images.githubusercontent.com/36031213/191406984-b2163e63-ca67-481f-8476-abd50e70753c.png)

# LIMIT (2)
Seperti **ORDER BY, LIMIT** digunakan di akhir sebuah kueri SQL.
Jadi, kamu bisa menggunakannya untuk membatasi jumlah hasil.

![image](https://user-images.githubusercontent.com/36031213/191407095-d0cb92a7-527e-47ce-9ec4-d6d457dd064b.png)

# LIMIT (3)
Selain itu, seperti **ORDER BY, LIMIT **juga bisa digunakan bersamaan dengan klausa **WHERE**.
![image](https://user-images.githubusercontent.com/36031213/191408097-9d735a4f-3a33-40be-acc3-ee2b28a6288f.png)

# Penerapan
![image](https://user-images.githubusercontent.com/36031213/191649229-bfb79898-b3c3-474a-bd8b-1a35b98ee85a.png)

![image](https://user-images.githubusercontent.com/36031213/191649301-541764a8-9f96-4448-8fe8-16d6ae5c24bd.png)

![image](https://user-images.githubusercontent.com/36031213/191649348-55739182-ed07-48e9-a8ca-c2f587d13f7f.png)

# Tinjauan Ulang Pelajaran
![image](https://user-images.githubusercontent.com/36031213/191652030-a8aa936f-8068-4745-83dc-b5b9e61f61c5.png)

# 【Tambahan】Menggabungkan ORDER BY dengan LIMIT
**ORDER BY** dan **LIMIT **ditulis diakhir kueri SQL, tapi mereka dapat digunakan bersamaan dalam satu pernyataan. Pada saat menggunakannya secara bersamaan, **LIMIT** harus ditulis paling akhir. _Berikut ini adalah contoh cara menampilkan hanya 5 harga teratas_.

![image](https://user-images.githubusercontent.com/36031213/191652153-4e9e9f48-35ef-4042-873b-335753fd9b30.png)

# Penerapan
![image](https://user-images.githubusercontent.com/36031213/191652293-3a70c61c-3b2a-44af-932a-5efa857899a9.png)
![image](https://user-images.githubusercontent.com/36031213/191652346-a2dc936f-196f-4151-bf0d-cde37ff7fe5b.png)

![image](https://user-images.githubusercontent.com/36031213/191654272-75c41da7-8b32-4e88-a976-6c6a74bc4f2e.png)
![image](https://user-images.githubusercontent.com/36031213/191654292-b63fcd97-b7c7-4cea-8492-3791c6869464.png)
![image](https://user-images.githubusercontent.com/36031213/191654310-1eebc0b5-b904-445a-ad65-b3e34e63b1f0.png)
![image](https://user-images.githubusercontent.com/36031213/191654335-4a0477c1-0256-49cb-aa6d-439a293dc23f.png)
![image](https://user-images.githubusercontent.com/36031213/191654348-021ea15b-43bc-472a-a3e0-c1519d698255.png)
![image](https://user-images.githubusercontent.com/36031213/191654369-ad36dfc1-6671-4e7c-bd9f-c930cf49ba9c.png)

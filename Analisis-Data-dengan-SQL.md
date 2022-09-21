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

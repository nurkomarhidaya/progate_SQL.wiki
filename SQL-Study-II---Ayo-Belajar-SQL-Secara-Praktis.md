Dalam pelajaran ini, kita akan mempelajari teknik SQL yang lebih praktis dan berguna,
untuk mempermudah Anda dalam mengolah dan menganalisa data yang lebih rumit.
cara menggunakan funtion agregat dan pengelompokkan. 
kita akan menggunakan teknik SQL utuk menganalisa kebiasaan belanja.

# Mengolah Hasil
![image](https://user-images.githubusercontent.com/36031213/191657639-5a0237d7-1353-4300-aaed-2afff66dd536.png)
![image](https://user-images.githubusercontent.com/36031213/191657663-0987f930-4d6f-4f7f-8c34-893e9368794f.png)

# Mengecualikan Data Duplikat
![image](https://user-images.githubusercontent.com/36031213/191878652-eb2a80fe-4214-4568-ac00-8ed6b978ee31.png)
![image](https://user-images.githubusercontent.com/36031213/191878665-3fd7ea0a-1626-4a44-8ddb-288f00c9bcd7.png)

# DISTINCT

Dengan menggunakan **DISTINCT**, Anda dapat mengecualikan baris yang memiliki data yang sama dari hasil pencarian. Anda dapat menentukan nama kolom untuk mendapatkan baris unik dan mengecualikan duplikatnya. Untuk melakukan hal ini, gunakan syntax berikut: **DISTINCT( column_name )**

![image](https://user-images.githubusercontent.com/36031213/191878727-d13f509a-d287-4d61-aafe-304616219385.png)

# Menggunakan DISTINCT
Sebagaimana ditampilkan dibawah, Anda dapat menggunakan **DISTINCT** dalam pernyataan **SELECT** untuk mengecualikan baris duplikat. Dalam contoh dibawah, pernyataan memilih kolom name dari tabel purchases dengan mengecualikan duplikat.

![image](https://user-images.githubusercontent.com/36031213/191878840-a4fc49d2-00a5-4ef8-8b12-8cbdd20648d1.png)

# Penerapan
![image](https://user-images.githubusercontent.com/36031213/191926499-62f06dce-6f95-4148-849a-c6e50e8d2ffe.png)

![image](https://user-images.githubusercontent.com/36031213/191927053-79ad31e5-8491-4a04-9a57-54c94fc69b1d.png)
![image](https://user-images.githubusercontent.com/36031213/191927088-575021e6-11cc-49a9-b5c8-b601b9602a91.png)
![image](https://user-images.githubusercontent.com/36031213/191927130-ebfed01f-22ce-4efd-9fce-85add3e65b8e.png)

# Menggunakan Operator Aritmetika
![image](https://user-images.githubusercontent.com/36031213/191927272-ec3f3d8c-7a38-4ac5-9a9d-4c1bbc787af2.png)
![image](https://user-images.githubusercontent.com/36031213/191927300-cf908f72-2d22-416b-a615-3de5e146817f.png)

# Operator Aritmetika
Penghitungan dapat dilakukan di SQL dengan operator aritmetika. Sebagaimana ditampilkan di bawah, dengan menggunakan operator ini, Anda dapat melakukan penghitungan di baris pada kolom yang Anda tentukan.

![image](https://user-images.githubusercontent.com/36031213/191927516-8946cdc1-03ca-485c-af99-dbb5a9036a79.png)

# Menggunakan Operator Aritmetika
Agar bisa mendapatkan harga termasuk pajak, kita akan mengkalikan kolom price dengan 1.09 (untuk tarif pajak sebesar 9%). Dalam kueri SQL, untuk mendapatkan nilai hasil penghitungan, operator aritmetika dapat digunakan setelah kata kunci SELECT .
![image](https://user-images.githubusercontent.com/36031213/191927760-f3692508-c31d-4eeb-bf8d-18c32eae94b4.png)

# Penerapan
![image](https://user-images.githubusercontent.com/36031213/191927909-071c25e3-cbf1-4cc7-ac54-74efb0e6c7d1.png)
![image](https://user-images.githubusercontent.com/36031213/191928312-7405e957-da85-49ee-a91c-032d7a081c56.png)

# Menggunakan Function
![image](https://user-images.githubusercontent.com/36031213/191928398-f6b5b5fa-1dca-4b60-9206-34ddbd00ee24.png)

# Mengumpulkan Jumlah Total
![image](https://user-images.githubusercontent.com/36031213/192067110-3cf3b8b1-4347-4641-b01b-877974565b45.png)

# SUM
Untuk menghitung jumlah angka di SQL, gunakan function **SUM**.
Dengan syntax **SUM (column_name)**, dengan pernyataan ini, penghitungan total semua nilai dalam kolom yang ditentukan bisa dilakukan.
![image](https://user-images.githubusercontent.com/36031213/192067259-9f65f970-09b7-4fb1-b9ad-cb441132bf06.png)

# Menggunakan SUM
Function SUM digunakan setelah SELECT untuk mendapatkan hasil agregat. Digambar kanan bawah ini adalah contoh hasilnya.
![image](https://user-images.githubusercontent.com/36031213/192067397-38e22fc1-e9a5-465e-a159-3eeafd359301.png)

# Menggabungkan WHERE & SUM
Penggunaan function **SUM **juga dapat dikombinasikan dengan **WHERE**. Pada contoh di bawah, keduanya dapat dikombinasikan untuk mendapatkan jumlah total uang yang digunakan oleh Ninja Ken.
![image](https://user-images.githubusercontent.com/36031213/192067477-4ddf3ee1-9681-4b4d-9e09-acfeffcfc1fd.png)

# Penerapan
![image](https://user-images.githubusercontent.com/36031213/192067681-c19a032d-8003-46d0-b61d-6cf75655e1b2.png)

![image](https://user-images.githubusercontent.com/36031213/192067717-7dfef187-38eb-4a88-b2a0-9fe9283af596.png)
![image](https://user-images.githubusercontent.com/36031213/192067742-958306ad-cb6a-4b06-8478-7fd17c9c53b4.png)

# Menghitung Rata-Rata
![image](https://user-images.githubusercontent.com/36031213/192067802-0d97b9fb-af00-4c5b-a034-7ade2d642700.png)

# AVG
Untuk menghitung rata-rata angka di SQL, Anda dapat menggunakan **AVG**. Menggunakan syntax **AVG (column_name)**, Anda dapat menghitung nilai rata-rata pada kolom yang dinginkan.
![image](https://user-images.githubusercontent.com/36031213/192067912-1b3df032-c436-4f6a-ab5a-bc50403d22af.png)

# Menggunakan AVG
Function **AVG** dapat digunakan setelah **SELECT** untuk menghitung rata-rata baris untuk kolom tertentu. Di kanan bawah ini adalah contoh keluaran hasilnya.
![image](https://user-images.githubusercontent.com/36031213/192067989-9aaaafc1-945c-49c7-acf1-3495a892b3c9.png)

# Menggabungkan WHERE & AVG
Penggunaan function **AVG** juga dapat dikombinasikan dengan klausa **WHERE**. Pada contoh dibawah, kita menggunakan **WHERE** untuk mendapatkan harga rata-rata pembelian yang khususnya dilakukan oleh Ninja Ken.
![image](https://user-images.githubusercontent.com/36031213/192068102-809bc26a-66dc-497c-b4de-db5a9a071bde.png)

# Penerapan
![image](https://user-images.githubusercontent.com/36031213/192068244-dacd2fa3-1760-4d15-b805-e0cb6826e025.png)
![image](https://user-images.githubusercontent.com/36031213/192068341-2a7a93f3-4e1e-4441-b621-d52bdd337fd1.png)
![image](https://user-images.githubusercontent.com/36031213/192068391-40fd8948-9b94-493d-81bb-78ededa0e3ae.png)
![image](https://user-images.githubusercontent.com/36031213/192068417-78232a64-df12-407b-b5df-9f99f5e6d561.png)

# Menghitung Jumlah Baris
![image](https://user-images.githubusercontent.com/36031213/192068471-4b39b68a-1d89-4d4e-b685-c5f8233ac6ab.png)

# COUNT
Function **COUNT** digunakan untuk menghitung jumlah total baris pada kolom yang ditargetkan. Ini dapat dilakukan dengan menggunakan syntax **COUNT(column_name)** sebagaimana ditampilkan pada contoh di bawah.
![image](https://user-images.githubusercontent.com/36031213/192068580-c837e3a2-ba4a-4eca-a29b-34fbc81ef3e6.png)

# COUNT dan NULL
Saat menggunakan **COUNT**, jumlah baris yang terhitung tidak mencakup baris dengan nilai NULL. Oleh karena itu, untuk kasus seperti gambar di sebelah kanan, hasil akhir hitungan **COUNT** adalah 4.
![image](https://user-images.githubusercontent.com/36031213/192068662-0ee4c140-0daf-4b88-910e-4b772f83bcd2.png)

# Menggunakan COUNT
Jika Anda ingin menghitung semua baris, termasuk baris dengan nilai NULL, Anda harus menggunakan * (tanda bintang) dengan function COUNT. Ketika digunakan, * akan menghitung jumlah total baris secara keseluruhan, termasuk yang nilainya NULL.

![image](https://user-images.githubusercontent.com/36031213/192068786-5635df4c-62b7-4187-a50b-98ef06f31f1c.png)

# WHERE & COUNT
Penggunaan function **COUNT** juga dapat dikombinasikan dengan **WHERE**. Pada contoh di bawah, kita menggunakan keduanya untuk melihat total pembelian yang dilakukan oleh Ninja Ken.
![image](https://user-images.githubusercontent.com/36031213/192068852-1a5ac9c9-ced5-4eb8-921c-70b640301762.png)

![image](https://user-images.githubusercontent.com/36031213/192068926-f01dad37-521d-4e09-9521-e14439ec9e4c.png)

![image](https://user-images.githubusercontent.com/36031213/192069121-2204bd08-5f0b-4ee9-981b-1bdb5798515a.png)
![image](https://user-images.githubusercontent.com/36031213/192069137-aec376fd-b3ca-490d-a668-8ae7e8ecc68b.png)
![image](https://user-images.githubusercontent.com/36031213/192069150-4411893a-0f23-4bfb-b8ea-036dfe411237.png)

# Menemukan Nilai Maksimum dan Minimum
![image](https://user-images.githubusercontent.com/36031213/192069202-bde17229-e828-414a-8663-a5ae0b54796b.png)

# MAX & MIN
Dengan function **MAX** di SQL, Anda bisa mendapatkan **nilai maksimum** dari baris milik kolom tertentu. Sebaliknya, dengan menggunakan function **MIN**, Anda bisa mendapatkan nilai minimum-nya.
![image](https://user-images.githubusercontent.com/36031213/192070528-2a32441b-29e9-4421-9e5a-46b7a7381d30.png)

# Menggunakan MAX dan MIN
Sama dengan function agregat lainnya, **MAX** dan **MIN** dapat digunakan setelah **SELECT**. Seperti contoh dibawah, dengan menetapkan kolom price di function MAX, Anda bisa mendapatkan _item dengan harga tertingg_i untuk semua baris dikolom price.

![image](https://user-images.githubusercontent.com/36031213/192070618-b3f4affd-ea4c-4a72-8e87-83c6ebc6bb1c.png)

# Menggabungkan WHERE dengan MAX・MIN
Penggunaan **MAX** dan **MIN** dapat dikombinasikan dengan **WHERE**, sama caranya dengan function agregat lainnya. Pada contoh dibawah ini, kita menggunakan **MAX** dan **WHERE** untuk mendapatkan pembelian paling mahal yang dilakukan oleh Ninja Ken.
![image](https://user-images.githubusercontent.com/36031213/192077148-1f4178d9-197a-416a-8d57-70b56e44e204.png)

# Penerapan
![image](https://user-images.githubusercontent.com/36031213/192077166-dba2305f-f438-4777-b967-d8be33e7a15e.png)
![image](https://user-images.githubusercontent.com/36031213/192077212-0c576e10-aafd-4a17-92e6-fcb92faf586d.png)
![image](https://user-images.githubusercontent.com/36031213/192077218-1f6b93f6-d102-4ccc-9b6c-9ad5af8619ba.png)
![image](https://user-images.githubusercontent.com/36031213/192077224-13190cff-f5ad-417e-8131-3f338632261d.png)

# Mengelompokkan Baris
![image](https://user-images.githubusercontent.com/36031213/192077236-0540c9b4-2024-4075-b14b-7eda148dacc6.png)
![image](https://user-images.githubusercontent.com/36031213/192077243-42418cae-66c5-42df-b338-0605d183c41a.png)

# GROUP BY
Dengan **GROUP BY**, Anda dapat mengelompokkan baris. Misalnya, menggunakan syntax **GROUP BY column_name**, sebagaimana ditampilkan di bawah ini, baris dengan nilai yang sama akan dikelompokkan untuk kolom yang Anda tentukan.

![image](https://user-images.githubusercontent.com/36031213/192077275-884e99fe-f866-4c9c-9d3a-1f18245b10b6.png)

# Mengelompokkan & Mengagregat
Untuk menggunakan pengelompokan dengan data agregat, Anda dapat menambahkan **GROUP BY column_name** pada akhir statement SQL seperti gambar disisi kiri. Dalam kasus seperti gambar dibawah, code ini akan menerapkan function agregat untuk menampilkan jumlah harga bagi setiap data tanggal unik dikolom "purchased_at".

![image](https://user-images.githubusercontent.com/36031213/192077333-28afadab-5cf0-4556-9b3f-e8db3f6ab012.png)

# Catatan Tentang GROUP BY
Saat menggunakan **GROUP BY**, kolom yang ditentukan untuk mengelompokkan item atau function agregat sering digunakan didalam **SELECT**. Seperti contoh di bawah ini, karena function agregat **SUM()** tidak diberikan nama kolom, tidak ada yang dapat dikelompokkan oleh **GROUP BY** dan pada akhirnya yang ditampilkan adalah instance untuk setiap nilai "purchased_at".

![image](https://user-images.githubusercontent.com/36031213/192077368-40b3eb21-488e-4c6c-a553-49070f35ac69.png)

# Penerapan
![image](https://user-images.githubusercontent.com/36031213/192077417-5ceaac8e-beeb-48be-9f46-787758323d26.png)
![image](https://user-images.githubusercontent.com/36031213/192077485-a92c0d4e-1463-4df2-bf6c-e272eb11abc0.png)
![image](https://user-images.githubusercontent.com/36031213/192077497-d6f55736-2c52-4cd6-b2b0-cd3a3f554997.png)

# Mengelompokkan Hasil dari Banyak Kolom
![image](https://user-images.githubusercontent.com/36031213/192077955-2a72b753-b37a-497d-9ca7-acbffe4c1162.png)

# Cara Menggunakan GROUP BY dengan banyak Kolom
Anda dapat menggunakan **GROUP BY** untuk banyak kolom dengan memasukkan nama kolom-kolom tersebut dan memisahkannya dengan koma (,). Kita akan lihat apa saja jenis pengelompokan dan agregat yang dapat dibuat dislide berikutnya.

![image](https://user-images.githubusercontent.com/36031213/192078223-1c2d93a4-60a9-40b4-a1aa-acd4af147734.png)

# GROUP BY dengan Banyak Kolom
Menggunakan **GROUP BY** dengan beberapa kolom dapat mengkombinasikan data untuk menghasilkan grup seperti di bawah ini.
![image](https://user-images.githubusercontent.com/36031213/192078288-1b7314e0-757a-4bb6-ae8c-ac0b3dada273.png)

# Hasil Penggunaan GROUP BY dengan banyak Kolom
Menggunakan function agregat pada grup tertentu akan lebih efektif daripada menggunakannya pada semua hasil. Dibawah ini adalah contoh penggunaan function **SUM** dan **COUNT** pada hasil yang telah dikelompokkan.
![image](https://user-images.githubusercontent.com/36031213/192078326-672e1d77-5388-4bf3-9a32-97a3dc5dc167.png)

![image](https://user-images.githubusercontent.com/36031213/192078358-d10a5e3a-72b9-4f5a-bb04-a06b072080d2.png)
![image](https://user-images.githubusercontent.com/36031213/192078466-904ccda8-6f5d-43cc-a65c-f2c2cf5ee95b.png)
![image](https://user-images.githubusercontent.com/36031213/192078474-378994a1-8ed6-4c7b-8614-50c2ba01b4dc.png)

# Mengelompokkan Menurut Kondisi Tepat
![image](https://user-images.githubusercontent.com/36031213/192078506-75106639-0965-4db8-8ba1-d49b634eddae.png)

# WHERE & GROUP BY
**GROUP BY** juga dapat digunakan dengan klausa **WHERE**. Untuk melakukan hal ini, letakkan **GROUP BY** setelah **WHERE** dalam statement SQL. Sebagaimana ditampilkan dibawah, function ini memiliki urutannya sendiri: **WHERE** diletakkan pertama, lalu **GROUP BY**, diikuti dengan function agregat.
![image](https://user-images.githubusercontent.com/36031213/192078574-28a02ddd-d0d6-4a79-a058-9f28600dffde.png)

# Urutan Penggunaan WHERE dan GROUP BY (1)
Untuk mendapatkan jumlah total uang makanan yang dibelanjakan setiap karakter pada hari tertentu, ikuti 3 langkah berikut:
① Cari baris dengan nilai category "makanan"
② Kelompokkan nilai menurut kolom character_name dan purchased_at. Untuk langkah ketiga akan dijelaskan pada slide berikutnya.

![image](https://user-images.githubusercontent.com/36031213/192078605-c1e057ec-a9d0-4378-a21e-6f68e127aad3.png)

# Urutan Penggunaan WHERE dan GROUP BY (2)
Terakhir, ③ Terapkan function agregat untuk mengelompokkan hasil
![image](https://user-images.githubusercontent.com/36031213/192078627-f5b9fb28-8b4c-4a47-9112-447f013c80ca.png)

# Menulis SQL dengan WHERE dan GROUP BY
![image](https://user-images.githubusercontent.com/36031213/192078646-7de1ee5a-0683-4b03-be86-d7f3f3c72103.png)

# Penerapan
![image](https://user-images.githubusercontent.com/36031213/192078667-e2f34086-c4b6-40dc-ad06-a669765f2a7b.png)
![image](https://user-images.githubusercontent.com/36031213/192078788-d9d44500-b968-4580-9b7f-2ea6c64254c0.png)
![image](https://user-images.githubusercontent.com/36031213/192078794-1c20523f-7bfa-4bc5-84a6-701abba67cb0.png)

# Mempersempit Data yang Dikelompokkan
![image](https://user-images.githubusercontent.com/36031213/192078837-bb71d186-ed7a-4c54-9aa4-e68e0dbf2eb9.png)
![image](https://user-images.githubusercontent.com/36031213/192078841-5db8daf9-4420-4bee-b73a-dc4ccacfe2e9.png)

# HAVING
Jika Anda ingin mempersempit penyaringan hasil data yang dikelompokkan menggunakan **GROUP BY**, Anda dapat menggunakan **HAVING**. Sebagaimana ditampilkan pada contoh dibawah, kita bisa mendapatkan grup dengan kondisi tertentu dengan menggunakan syntax: GROUP BY column_name HAVING kondisi.
![image](https://user-images.githubusercontent.com/36031213/192078888-975becca-8aed-4516-a101-48a61b56be4e.png)

# WHERE & HAVING
Untuk mempersempit data setelah pengelompokan, gunakanlah **HAVING**, bukan **WHERE**, karena SQL memiliki urutan specific dalam menjalankan kueri-nya. Sebagaimana ditampilkan pada gambar di bawah, **WHERE** dijalankan pertama, lalu **GROUP BY**, lalu function, dan **HAVING** dijalankan terakhir.

![image](https://user-images.githubusercontent.com/36031213/192078933-10993d7f-41c6-459d-91bf-258da8954dd1.png)

# Perbedaan Antara WHERE dan HAVING
Bergantung pada urutannya, **WHERE** dan **HAVING** mencari target yang berbeda. **WHERE** mencari seluruh tabel sebelum pengelompokan, sementara HAVING mencari grup yang dibuat dengan GROUP BY.

![image](https://user-images.githubusercontent.com/36031213/192080218-4d9c212c-3532-460f-a1af-d73d3a6b4300.png)

# Catatan Tentang HAVING
Karena **HAVING** mencari dari tabel setelah pengelompokan, kolom yang digunakan dalam pernyataan kondisional selalu menggunakan kolom dari tabel yang dikelompokkan.
![image](https://user-images.githubusercontent.com/36031213/192080236-9bc98ffd-faa8-41ed-9e1d-d843c6da1128.png)

# Penerapan
![image](https://user-images.githubusercontent.com/36031213/192081390-b982aeb3-c5c7-4a84-b1c0-3076bcb182ec.png)

# Mempraktikkan Semua Yang Sudah Anda Pelajari
- Sejauh ini, Anda sudah belajar dengan baik. Sekarang, Anda sudah dapat menganalisis pengeluaran dengan baik.
- Ya! Dan saya pasti bisa lebih berhemat mulai sekarang!
- Saya sudah menyiapkan serangkaian tantangan agar Anda bisa mempraktikkan semua  yang sudah dipelajari dalam pelajaran ini. Anda tidak perlu terburu-buru. Jika tidak yakin, sebaiknya baca halaman sebelumnya.
- Terima kasih banyak! Saya akan berusaha sebaik mungkin!

# Penerapan
![image](https://user-images.githubusercontent.com/36031213/192081809-d32530f4-9eab-4b65-bc2e-161e091f8c4a.png)

![image](https://user-images.githubusercontent.com/36031213/192082049-afa17bbe-07db-4716-9e8d-4a025a6ef7ff.png)
![image](https://user-images.githubusercontent.com/36031213/192082058-9320cabb-f180-420b-bda0-d9c955c1d74c.png)





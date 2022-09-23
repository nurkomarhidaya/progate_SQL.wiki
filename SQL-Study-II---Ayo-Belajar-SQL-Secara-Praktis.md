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

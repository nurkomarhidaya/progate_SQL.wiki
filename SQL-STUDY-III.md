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

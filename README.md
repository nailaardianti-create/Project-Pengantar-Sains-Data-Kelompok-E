# Project-Pengantar-Sains-Data-Kelompok-E
Deskripsi Singkat Proyek :

Alat detektor asap sering memicu alarm palsu dikarenakan benda tersebut sulit membedakan asap kebakaran dengan asap lainnya, sehingga membutuhkan sistem klasifikasi otomatis yang lebih objektif berbasis data sensor. Pada proyek ini digunakan dua algoritma berupa Logistic Regression dan Random Forest Classifier untuk melakukan perbandingan kualitas dalam mendeteksi kondisi alarm kebakaran dengan jumlah observasi sebesar 3.000 observasi berdasarkan hasil stratified random sampling dari Smoke Detection Dataset dengan 12 fitur pengukuran kualitas udara. Pembagian data pada penelitian adalah sebesar 80:20 dengan 80 sebagai data latih dan 20 sebagai data uji. Parameter praprosesan dihitung menggunakan data latih supaya mencegah terjadinya kebocoran data. Pemilihan model terbaik dipilih dengan melihat nilai metrik evaluasi utama yaitu recall, dan F1-score sebagai pendukung.

ANGGOTA KELOMPOK :

1. Naila Putri Ardianti (K1D025089)
2. M. Bagas Adilla Putra (K1D025092)
3. Ulfa Dwi Septiani (K1D025099)
4. Intan Malika Salsabilla (K1D025105)
5. Azmi Maulana Putra (K1D025111)

Struktur Repositori :

1. dataset/: berisi data mentah smoke detection iot
2. notebook python/ : berisi file program tahap pengolahan data
3. Slide Presentasi/ : berisi file powerpoint yang digunakan untuk menyampaikan hasil temuan
4. Laporan Akhir/ : berisi file laporan hasil penelitian
5. README.md/ : berisi deskripsi singkat proyek, nama anggota, struktur repositori, dan petunjuk menjalankan notebook

PETUNJUK MENJALANKAN NOTEBOOK :

1. membuka file notebook pada folder Notebook Python menggunakan google colab
2. melakukan instalasi package yang dibutuhkan
3. mengambil dataset secara otomatis menggunakan kaggle hub
4. menjalankan seluruh sel secara berurutan dari atas ke bawah

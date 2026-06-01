# Praktikum 9: Algoritma Genetika (Studi Kasus Knapsack Problem)

Repositori ini berisi implementasi dari Praktikum 9 mata kuliah Kecerdasan Buatan. Program ini mengimplementasikan **Algoritma Genetika (Genetic Algorithm / GA)** dari awal (*from scratch*) menggunakan Python untuk menyelesaikan masalah optimasi **Knapsack Problem**.

Tujuan dari program ini adalah mencari kombinasi barang terbaik untuk dimasukkan ke dalam tas (kapasitas maksimal 50) sehingga mendapatkan total nilai/harga (profit) yang paling maksimal tanpa melebihi batas kapasitas bobot.

---

## Struktur Proyek & Penjelasan Kode

Program ini dibangun secara modular agar mudah dipahami, mengikuti tahapan-tahapan evolusi pada Algoritma Genetika:

1. **`inisiasipopulasi.py`**
   - Bertugas membangkitkan populasi awal secara acak. 
   - Kromosom direpresentasikan dalam bentuk array biner (contoh: `[1, 0, 1, 0, 0]`), di mana angka `1` berarti barang dipilih dan `0` berarti barang tidak dipilih.

2. **`EvaluasiFitness.py`**
   - Menghitung nilai kebugaran (*fitness*) dari setiap individu (kromosom). 
   - Nilai fitness adalah total harga dari barang yang dipilih. Jika total bobot barang melebihi kapasitas tas (50), maka individu tersebut akan terkena penalti dan diberi nilai fitness `0`.

3. **`selection.py`**
   - Bertugas memilih individu terbaik untuk menjadi indukan (*parent*).
   - Menggunakan metode **Roulette Wheel Selection** (individu dengan fitness lebih tinggi memiliki peluang lebih besar untuk terpilih) dan menyediakan opsi **Tournament Selection**.

4. **`crossover.py`**
   - Melakukan perkawinan silang (*crossover*) antara dua parent untuk menghasilkan keturunan (anak).
   - Menggunakan metode **One-Point Crossover** (memotong kromosom di satu titik acak dan menukar ekornya), dan juga menyediakan opsi *Two-Point* serta *Uniform Crossover*.

5. **`mutation.py`**
   - Melakukan perubahan acak pada gen keturunan untuk mempertahankan keragaman populasi dan mencegah AI terjebak di solusi lokal.
   - Menggunakan **Swap Mutation** (menukar 2 posisi gen secara acak).

6. **`main.py`**
   - Ini adalah berkas utama yang menyatukan semua tahapan di atas.
   - Mengatur parameter GA (50 generasi, ukuran populasi 20, probabilitas crossover 0.5, mutasi 0.1).
   - Menampilkan grafik visualisasi evolusi nilai fitness menggunakan `matplotlib`.

---

## Prasyarat (Prerequisites)

Pastikan kamu sudah menginstal Python di komputermu. Kamu juga membutuhkan *library* `matplotlib` untuk memunculkan grafik evaluasi. 

Buka terminal/CMD dan jalankan perintah berikut:
```bash
pip install matplotlib
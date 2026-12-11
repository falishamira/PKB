# Kumpulan Praktikum Pengantar Kecerdasan Buatan (PKB)

Repositori ini berisi implementasi kode Python untuk berbagai konsep dasar dalam Pengantar Kecerdasan Buatan (PKB) dan pengolahan data, mulai dari sistem pakar berbasis aturan (*rule-based*), jaringan saraf tiruan (*Artificial Neural Network*), hingga pembersihan dan agregasi data.

## Daftar File

### 1. `PKB P13.py` — Sistem Pakar dengan *Forward Chaining*
Program ini mengimplementasikan mesin inferensi menggunakan metode **Forward Chaining** (penalaran maju) untuk menarik kesimpulan baru berdasarkan basis fakta awal dan kumpulan aturan logika (`IF - THEN`).
* **Konsep Utama:** *Knowledge Base*, *Working Memory* (Basis Fakta), dan *Inference Engine*.
* **Alur Kerja:**
  1. Mendefinisikan himpunan fakta awal (`fakta`).
  2. Mencocokkan syarat kondisi (`IF`) dari daftar `aturan` terhadap himpunan fakta yang ada menggunakan operasi `issubset()`.
  3. Jika seluruh kondisi terpenuhi dan kesimpulan belum ada di basis fakta, kesimpulan baru (`THEN`) akan ditambahkan ke dalam `fakta`.
  4. Proses berulang hingga tidak ada lagi fakta baru yang dapat diturunkan.
* **Dependensi:** Tidak memerlukan pustaka eksternal (hanya menggunakan *built-in* Python).

---

### 2. `PKB P16.py` — Klasifikasi Angka Tulisan Tangan dengan ANN (*MLPClassifier*)
Program ini melatih model **Artificial Neural Network (ANN)** menggunakan arsitektur *Multi-Layer Perceptron* untuk mengenali gambar angka tulisan tangan (0–9) berukuran 8×8 piksel, serta memvisualisasikan hasil prediksinya.
* **Konsep Utama:** *Supervised Learning*, *Multi-Layer Perceptron (MLP)*, Normalisasi Data, dan Visualisasi Prediksi.
* **Alur Kerja:**
  1. Memuat dataset `load_digits` (1.797 gambar) dan melakukan normalisasi nilai piksel dari rentang `0–16` menjadi `0–1`.
  2. Membagi dataset menjadi 80% data latih (*training*) dan 20% data uji (*testing*).
  3. Melatih model `MLPClassifier` dengan konfigurasi 64 *input*, 1 *hidden layer* berisi 32 neuron, dan 10 *output* (maksimal 500 iterasi).
  4. Mengevaluasi skor akurasi pada data latih maupun data uji.
  5. Menguji prediksi pada 20 gambar pertama dari data uji, menampilkan status ketepatan tebakan di terminal, serta menyimpannya dalam bentuk grid gambar ke file `hasil_tebakan_20.png`.
* **Dependensi:** `scikit-learn`, `matplotlib`.

---

### 3. `PKB P17.py` — *Data Cleansing* & Agregasi Penjualan
Program ini mendemonstrasikan tahap pra-pemrosesan data (*data preprocessing*) sederhana pada dataset penjualan cabang menggunakan `pandas` dan `numpy`.
* **Konsep Utama:** *Data Cleansing*, Penanganan *Missing Values*, dan Agregasi Data (`groupby`).
* **Alur Kerja:**
  1. Membuat `DataFrame` berisi data transaksi cabang, kategori produk, dan nilai penjualan.
  2. Membersihkan nilai kosong berupa spasi (`' '`) menggunakan ekspresi reguler (*regex*) dan mengubahnya menjadi `NaN`.
  3. Mengisi nilai `NaN` pada kolom `Cabang` dengan label `'unknow'` dan mengonversi tipe datanya menjadi `string`.
  4. Melakukan pengelompokan data berdasarkan `Cabang` untuk menghitung total omzet (`sum`), rata-rata omzet (`mean`), dan jumlah kategori transaksi unik (`nunique`).
* **Dependensi:** `pandas`, `numpy`.

---

## Cara Menjalankan Program

1. **Pastikan Python sudah terinstal** di perangkat Anda (disarankan Python 3.8 atau lebih baru).
2. **Instal pustaka yang dibutuhkan** melalui terminal atau Command Prompt:
   ```bash
   pip install pandas numpy scikit-learn matplotlib

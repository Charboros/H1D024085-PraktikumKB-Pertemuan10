# NIM-PraktikumKB-Pertemuan10

Repositori ini dibuat untuk memenuhi tugas **Praktikum Kecerdasan Buatan (KB) - Pertemuan 10 (Algoritma Genetika 2)**. Repositori ini berisi implementasi **Algoritma Genetika (Genetic Algorithm)** untuk memecahkan **Knapsack Problem** pada studi kasus toko yang memiliki gudang dengan kapasitas terbatas.

---

## 📌 Anggota & Identitas
- **NIM**: H1D024085
- **Praktikum**: Kecerdasan Buatan (KB)
- **Pertemuan**: 10 (Algoritma Genetika 2)
- **Shift**: A

---

## 🧬 Penentuan Metode Berdasarkan NIM (H1D024085)
Sesuai dengan ketentuan praktikum, metode seleksi, crossover, dan mutasi ditentukan dari dua digit terakhir NIM (`85`):

1. **Langkah Seleksi** (Digit Pertama = `8`):
   - **Metode**: **Roulette Wheel Selection (RWS)**
2. **Langkah Crossover** (Digit Kedua = `5`):
   - **Metode**: **Uniform Crossover**
3. **Langkah Mutasi** (Menjumlahkan dua digit NIM `8 + 5 = 13`, ambil digit terakhir `3`):
   - **Metode**: **Swap Mutation**

### Ringkasan Metode terpilih:
| Langkah | Metode |
| :--- | :--- |
| **Seleksi** | Roulette Wheel Selection (RWS) |
| **Crossover** | Uniform Crossover |
| **Mutasi** | Swap Mutation |

---

## 📦 Ketentuan Masalah Knapsack
- **Kapasitas Maksimal Gudang**: `15`
- **Daftar Barang yang Tersedia**:

| Nama Barang | Keuntungan | Ukuran (Bobot) |
| :--- | :---: | :---: |
| **Barang1** | 10 | 5 |
| **Barang2** | 40 | 4 |
| **Barang3** | 30 | 6 |
| **Barang4** | 50 | 3 |
| **Barang5** | 35 | 7 |

---

## 📂 Struktur Proyek
Proyek diorganisasikan ke dalam folder `Algoritma Genetika` dengan modul modular sebagai berikut:

```text
Algoritma Genetika/
├── InisiasiPopulasi.py    # Menginisialisasi populasi awal secara acak
├── EvaluasiFitness.py     # Menghitung fitness dengan penalti jika bobot > 15
├── selection.py           # Implementasi seleksi RWS (Roulette Wheel Selection)
├── crossover.py           # Implementasi Uniform Crossover
├── mutation.py            # Implementasi Swap Mutation
└── main.py                # Loop evolusi, visualisasi matplotlib & output terbaik
```

---

## 🛠️ Persyaratan System
1. **Python 3.x**
2. **matplotlib** dan **numpy** untuk plotting grafik.
   Jika belum terinstal:
   ```bash
   pip install matplotlib numpy
   ```

---

## 🚀 Cara Menjalankan Program
Jalankan file `main.py` untuk memulai proses evolusi genetika:
```bash
python "Algoritma Genetika/main.py"
```
Program akan memunculkan plot grafik perkembangan nilai fitness serta menampilkan barang-barang terbaik yang terpilih untuk memaksimalkan keuntungan tanpa melebihi ukuran maksimal gudang (`15`).

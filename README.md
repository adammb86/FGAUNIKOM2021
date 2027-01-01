# FGAUNIKOM2021

Belajar Python dari dasar sampai mengolah dan menampilkan data dalam grafik. Kumpulan notebook untuk program FGA UNIKOM x KOMINFO 2021.

## Daftar materi

| Topik | Isi |
| --- | --- |
| 1 | Pengantar Python |
| 2 | Tipe data, variabel, input-output, dan operator dasar |
| 3 | Boolean, percabangan, perulangan, list, dan operasi bitwise |
| 4 | Fungsi, tuple, dictionary, set, dan pengolahan data |
| 5 | Module, package, dan PIP |
| 6 | String, method list dan string, serta penanganan kesalahan |
| 7 | Pemrograman berorientasi objek |
| 8 | Generator, iterator, closure, file, dan waktu |
| 9 | NumPy dan SciPy |
| 10 | Pandas: Series dan DataFrame |
| 11 | Pandas: membaca CSV, Excel, halaman web, Kaggle, dan MySQL |
| 12 | Latihan Pandas |
| 13 | Matplotlib |
| 14 | Visualisasi data |
| 15 | Peta dengan Folium |

Latihan tambahan ada di `Latihan.ipynb`, `Latihan Pandas.ipynb`, dan `Latihan Pandas Analisis Data.zip`. File CSV, Excel, dan teks di repo ini dipakai oleh notebook.

## Kebutuhan

- Python 3. Notebook ini terakhir dijalankan dengan Python 3.8 dan 3.9.
- Library untuk topik 9 sampai 15: NumPy, SciPy, pandas, openpyxl, Matplotlib, seaborn, Folium, dan lxml

Topik 1 sampai 8 hampir seluruhnya memakai Python bawaan.

## Cara menjalankan

1. Unduh repo ini:

   ```bash
   git clone https://github.com/adammb86/FGAUNIKOM2021.git
   cd FGAUNIKOM2021
   ```

2. Siapkan lingkungan Python dan pasang library:

   ```bash
   python -m venv .venv
   source .venv/bin/activate      # Windows: .venv\Scripts\activate
   pip install jupyterlab numpy scipy pandas openpyxl matplotlib seaborn folium lxml
   ```

3. Buka Jupyter, lalu mulai dari Topic 1:

   ```bash
   jupyter lab
   ```

Notebook juga bisa dibuka di Google Colab. Unggah file datanya kalau notebook membacanya.

## Catatan

- Beberapa sel sengaja menampilkan kesalahan sebagai contoh.
- Topic 11 memuat contoh Kaggle dan MySQL. Keduanya memerlukan akun Kaggle dan server MySQL Anda sendiri.
- Hasil di versi pandas dan NumPy yang lebih baru bisa sedikit berbeda.

# Pengaruh Peningkatan Kontras terhadap Klasifikasi Gulma Menggunakan CNN

## Deskripsi Proyek

Proyek ini merupakan tugas akhir mata kuliah Visi Komputer yang membahas pengaruh peningkatan kontras terhadap performa Convolutional Neural Network (CNN) dalam mengklasifikasikan spesies gulma.

Penelitian menggunakan dataset DeepWeeds dengan subset sebanyak 900 citra dari tiga spesies gulma, yaitu Lantana, Rubber vine, dan Snake weed.

Eksperimen dilakukan dengan membandingkan citra RGB asli, citra yang telah diproses menggunakan Histogram Equalization (HE), dan citra yang diproses menggunakan Contrast Limited Adaptive Histogram Equalization (CLAHE).

## Tujuan

1. Menganalisis distribusi intensitas citra gulma pada kondisi lapangan.
2. Membandingkan perubahan distribusi intensitas setelah menggunakan HE dan CLAHE.
3. Mengetahui pengaruh peningkatan kontras terhadap performa klasifikasi CNN.
4. Menganalisis kesalahan klasifikasi dan efek samping peningkatan kontras.

## Dataset

Dataset yang digunakan berasal dari **DeepWeeds** dengan rincian:

| Kelas | Jumlah Citra |
|---|---:|
| Lantana | 300 |
| Rubber vine | 300 |
| Snake weed | 300 |
| **Total** | **900** |

Ukuran citra asli adalah 256 × 256 piksel dan diubah menjadi 128 × 128 piksel sebelum digunakan dalam pelatihan.

Pembagian dataset dilakukan berdasarkan sesi pengambilan gambar (*session*) dengan komposisi:

- Training: 630 citra (70%)
- Validation: 135 citra (15%)
- Testing: 135 citra (15%)

**Sumber dataset:**
- Nama: DeepWeeds
- Publikasi: Olsen et al. (2019)
- Repository: https://github.com/AlexOlsen/DeepWeeds

File gambar `images.zip` tidak disertakan dalam repository ini karena ukurannya cukup besar. Pengguna perlu menyiapkan dataset gambar secara terpisah sebelum menjalankan notebook.

## Metode Eksperimen

Penelitian menggunakan tiga skenario eksperimen:

| Skenario | Metode | Keterangan |
|---|---|---|
| E1 | RGB Asli | Citra tanpa peningkatan kontras |
| E2 | Histogram Equalization (HE) | Peningkatan kontras secara global |
| E3 | CLAHE | Peningkatan kontras secara lokal |

Transformasi kontras dilakukan pada kanal luminansi (Y) dalam ruang warna YCrCb. Setelah proses transformasi, citra dikonversi kembali ke RGB sebelum digunakan sebagai input CNN.

Ketiga skenario menggunakan pembagian data, arsitektur CNN, dan aturan pelatihan yang sama agar hasilnya dapat dibandingkan secara adil.

## Evaluasi

Evaluasi dilakukan menggunakan beberapa metrik dan visualisasi, yaitu:

- Accuracy
- Macro-F1
- Confusion Matrix
- Learning Curve
- Histogram intensitas
- Analisis recall setiap kelas
- Analisis kesalahan klasifikasi

Eksperimen menggunakan tiga random seed, yaitu 42, 43, dan 44.

## Hasil Eksperimen

Berdasarkan hasil pengujian, diperoleh rata-rata performa sebagai berikut:

| Skenario | Accuracy | Macro-F1 |
|---|---:|---:|
| E1 – RGB Asli | 0,388 | 0,270 |
| E2 – HE | **0,627** | **0,622** |
| E3 – CLAHE | 0,430 | 0,311 |

Histogram Equalization (HE) menghasilkan performa klasifikasi terbaik pada eksperimen ini, dengan rata-rata accuracy sebesar 62,7% dan macro-F1 sebesar 62,2%.

Hasil tersebut menunjukkan bahwa peningkatan kontras dapat memengaruhi performa CNN, tetapi tidak semua metode memberikan peningkatan yang sama.

## Teknologi yang Digunakan

- Python
- Google Colab
- TensorFlow / Keras
- OpenCV
- NumPy
- Pandas
- Matplotlib
- Seaborn
- Scikit-learn
- SciPy

## Struktur Repository

```text
proyek4-klasifikasi-gulma-cnn/
│
├── README.md
├── Proyek_Viskom_Kelompok_9_P2.ipynb
├── subset_900.csv
├── requirements.txt
├── .gitignore
│
└── outputs/
    ├── grafik_eda.png
    ├── histogram_intensitas.png
    ├── perbandingan_kontras.png
    ├── confusion_matrix.png
    ├── learning_curve.png
    ├── perbandingan_metrik.png
    └── hasil_per_run.csv
```

## Cara Menjalankan Notebook

1. Buka notebook `Proyek_Viskom_Kelompok_9_P2.ipynb` menggunakan Google Colab.
2. Siapkan file `subset_900.csv` dan dataset gambar `images.zip`.
3. Pastikan lokasi file sesuai dengan konfigurasi path pada notebook.
4. Aktifkan GPU pada Google Colab untuk membantu mempercepat proses pelatihan.
5. Jalankan seluruh sel notebook dari awal hingga akhir.

Pastikan seluruh kebutuhan dataset dan library sudah tersedia sebelum menjalankan eksperimen.

## Anggota Kelompok

1. Syalwa Syaidah (M0405241019)
2. Naila Fadilla Stevhany Lestari (M0405241025)
3. Arifah Talitha Zahra (M0405241026)
4. Ghafara Putri Fitrian (M0405241050)
5. Chelsea Mayren Natashya (M0405241058)

## Informasi Mata Kuliah

**Mata Kuliah:** KEB1412 – Visi Komputer  
**Institusi:** IPB University  
**Tahun Akademik:** 2026/2027

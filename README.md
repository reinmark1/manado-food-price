# ANALISIS PERGERAKAN HARGA PANGAN PASAR TRADISIONAL KOTA MANADO TAHUN 2018-2024

Studi peramalan (*time-series forecasting*) untuk memprediksi pergerakan harga harian 10 komoditas pangan utama di pasar tradisional Kota Manado menggunakan metode **ARIMA (AutoRegressive Integrated Moving Average)**.

## Struktur Repositori

- `code.ipynb` — Notebook analisis data eksploratif, visualisasi pergerakan harga, pengujian stasioneritas, dan pemodelan ARIMA.
- `dataset_harga_pangan_manado.xlsx` — Dataset historis harga harian komoditas pangan di Kota Manado.
- `paper.pdf` — Laporan/artikel penelitian lengkap mengenai metodologi, evaluasi model, dan hasil prediksi.

## Komoditas yang Dianalisis

1. Beras
2. Daging Ayam
3. Daging Sapi
4. Telur Ayam
5. Bawang Merah
6. Bawang Putih
7. Cabai Merah
8. Cabai Rawit
9. Minyak Goreng
10. Gula Pasir Kualitas Premium

## Tech Stack

- **Bahasa:** Python
- **Library:** Pandas, NumPy, Matplotlib, Statsmodels
- **Lingkungan:** Google Colab

## Cara Menjalankan

1. Buka `code.ipynb` menggunakan Google Colab atau Jupyter Notebook.
2. Sesuaikan *path* pembacaan file dataset (`dataset_harga_pangan_manado.xlsx`) jika dijalankan di lingkungan lokal atau direktori Google Drive yang berbeda.
3. Jalankan sel kode secara berurutan untuk melihat visualisasi tren harga dan hasil peramalan ARIMA.
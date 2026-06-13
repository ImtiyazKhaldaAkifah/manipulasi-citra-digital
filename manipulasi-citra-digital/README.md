# Manipulasi Citra Digital Menggunakan OpenCV
### Tugas Praktikum - Pengolahan Sinyal Digital (PSD)

<p align="center">
  <img src="https://img.shields.io/badge/Python-3.12%2B-blue?style=for-the-badge&logo=python&logoColor=white" alt="Python">
  <img src="https://img.shields.io/badge/OpenCV-4.13.0-green?style=for-the-badge&logo=opencv&logoColor=white" alt="OpenCV">
  <img src="https://img.shields.io/badge/Matplotlib-3.x-orange?style=for-the-badge&logo=python&logoColor=white" alt="Matplotlib">
  <img src="https://img.shields.io/badge/NumPy-1.26%2B-darkblue?style=for-the-badge&logo=numpy&logoColor=white" alt="NumPy">
</p>

---

## Nama Mahasiswa
* 🆔 **Nama** : Imtiyaz Khalda Akifah
* 🔢 **NIM** : 452024618088
* 📚 **Mata Kuliah** : Pengolahan Sinyal Digital

---

## Deskripsi Singkat Project
Project ini merupakan eksperimen berbasis Python yang mengimplementasikan pemrosesan titik (*point processing*) pada domain spasial citra 2D menggunakan pustaka OpenCV dan Matplotlib. Eksperimen ini berfokus pada teknik perbaikan kualitas citra (*image enhancement*) dan manipulasi piksel secara linear maupun non-linear untuk menyelesaikan studi kasus perbaikan citra pada kondisi minim cahaya (*low-light*).

---

## Citra yang Digunakan
Eksperimen ini menggunakan dua buah citra digital berformat RGB 8-bit sebagai data uji:
1. **Citra Utama (`images1.jpg`)**: Foto hamparan kebun bunga matahari pada sore hari ($1200 \times 738$ piksel) yang memiliki karakteristik perpaduan area terang (*skyline*) dan bayangan gelap pada kelopak bunga.
2. **Citra Pendukung (`images2.jpg`)**: Foto visualisasi interior toko bunga ($1200 \times 800$ piksel) yang digunakan sebagai komponen penggabungan gambar.

---

## Library yang Digunakan
* **OpenCV (cv2)**: Untuk pemrosesan utama citra digital (membaca berkas, konversi warna BGR ke RGB, penyesuaian ukuran, dan manipulasi piksel).
* **NumPy**: Untuk kalkulasi cepat matriks array piksel citra digital.
* **Matplotlib**: Untuk visualisasi plot perbandingan citra dan grafik histogram warna.

---

## Cara Menjalankan Notebook
1. **Instalasi Paket**: Buka terminal komputer Anda lalu instal pustaka inti dengan mengeksekusi perintah:
   ```bash
   python -m pip install numpy matplotlib opencv-python ipykernel

## Struktur Folder Project

Kondisi repositori lokal diatur dengan struktur direktori yang bersih dan modular sebagai berikut:

```text
manipulasi-citra-digital/
│
├── 📁 images/
│    ├── images1.jpg              # Citra Utama (Kebun Bunga Matahari)
│    └── images2.jpg              # Citra Pendukung (Toko Bunga)
│
├── 📁 notebook/
│    └── image_manipulation.ipynb # File Eksperimen Utama Jupyter Notebook (.ipynb)
│
├── 📁 report/
│    └── laporan.pdf              # Laporan Resmi Hasil Praktikum (Format PDF)
│
├── 📄 README.md                  # Dokumentasi Resmi Proyek (File ini)
└── 📄 requirements.txt           # Daftar Dependensi Ekstensi & Library
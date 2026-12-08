# Klasifikasi Pola Visual Rambu Lalu Lintas untuk Sistem Mobil Autopilot

Proyek Akhir (UAS) Mata Kuliah **Pengantar Kecerdasan Buatan (Artificial Intelligence)** – Program Studi Matematika.

## 👥 Anggota Kelompok 7 & Kontribusi

| Nama Anggota | Akun GitHub | File Kontribusi | Peran Utama |
| :--- | :--- | :--- | :--- |
| **Aisyah Bondan Ayu** | `@aisyahbondanayu` | `Aisyah.ipynb` | Simulasi demo prediksi model akhir & integrasi sistem |
| **Angela Rachel** | `@audrichel` | `Rachel.ipynb` | Eksplorasi visual, normalisasi matriks piksel, dan *train-test split* |
| **Caiefel Avel** | `@Caiefel-Avel` | `Avel.ipynb` | Manajemen repositori, pelatihan model SVM, dan penyimpanan model |
| **David** | '@davidalfiann 123-dotcom | `David.ipynb` | Pengujian akurasi model, *classification report*, dan *Confusion Matrix* |

---

## 📌 Latar Belakang & Tujuan Proyek
Salah satu komponen inti pada kendaraan otonom (*Autopilot*) adalah kemampuan sistem visi komputer (*Computer Vision*) dalam mengenali pola rambu dan simbol di jalan raya secara akurat. Proyek ini membangun model *Machine Learning* untuk mengklasifikasikan pola citra berbasis matriks piksel sebagai simulasi pengenalan rambu pada sistem mobil otonom.

## 📐 Landasan Matematis & Algoritma
1. **Representasi Citra sebagai Matriks & Vektor:** Setiap gambar berukuran $8 \times 8$ piksel direpresentasikan sebagai matriks intensitas skala abu-abu, dinormalisasi ke rentang $[0, 1]$, lalu ditransformasikan (*flattening*) menjadi vektor fitur berdimensi $\mathbb{R}^{64}$.
2. **Support Vector Machine (SVM) dengan Kernel RBF:** Model mencari *hyperplane* pemisah optimal antar kelas dengan memaksimalkan margin menggunakan fungsi kernel *Radial Basis Function* (RBF):
   $$K(x_i, x_j) = \exp\left(-\gamma \|x_i - x_j\|^2\right)$$

## 📂 Struktur Repositori
* `Rachel.ipynb` — Pemuatan dataset, visualisasi sampel matriks gambar, normalisasi, dan pembagian data latih/uji (80:20).
* `Avel.ipynb` — Pembangunan dan pelatihan model klasifikasi SVM serta ekspor model terlatih.
* `David.ipynb` — Evaluasi performa model menggunakan metrik akurasi, *precision*, *recall*, *F1-score*, dan visualisasi *Confusion Matrix*.
* `Aisyah.ipynb` — Simulasi pengujian interaktif pada data sampel baru beserta tingkat keyakinan (*probability score*) model.

## 📊 Hasil Pengujian Model
Model SVM yang dilatih mencapai tingkat akurasi pengujian sebesar **~98.6%** pada data uji, menunjukkan kemampuan klasifikasi pola visual yang sangat presisi dan siap digunakan pada tahap simulasi.

## 🚀 Cara Menjalankan Kode
1. Klik salah satu file notebook (`.ipynb`) di atas.
2. Klik tombol **"Open in Colab"** di bagian atas halaman untuk membuka dan menjalankan kode langsung melalui Google Colaboratory.
3.Jalankan seluruh sel kode secara berurutan dengan mengklik menu **Runtime > Run all**.

# Laporan Evaluasi & Rekomendasi UAS — SPK KIP-Kuliah (FDSS)
Mahasiswa: ISI_NAMA (ISI_NIM) • Mata Kuliah SPK (MPP215205) • Universitas Lembah Dempo

## 1. Audit Baseline (Bagian A)
- Konstanta `SKOR_MIN=115`, `SKOR_MAX=810` hardcoded: pada `no_kip=150` batas riil menjadi 140–890 sehingga skor 810 dan 860 sama-sama menjadi indeks 1,000 (saturasi).
- Rumus dinamis: SKOR_MIN = Σ m_k·a_k·min w_t ; SKOR_MAX = Σ m_k·a_k·max w_t (dibaca dari `rules_config.json`). Setelah kriteria ke-15 ditambahkan: 140–840.
- FDSS lebih tepat daripada SAW/TOPSIS karena batas penghasilan & kondisi hunian bersifat linguistik/ambigu; himpunan fuzzy yang tumpang-tindih menghasilkan perubahan indeks yang halus dan aturan Mamdani menahan kompensasi antar-dimensi.

## 2. Data Cleaning (Bagian B.1)
Baris: 150 • sel kosong awal: 49 • sel dirapikan: 44 • diisi "Tidak Diketahui": 42 • jarak diimputasi median (28.0): 7. Tidak ada baris yang dihapus.

## 3. Hasil FDSS
| Kategori_FDSS   |   count |
|:----------------|--------:|
| LAYAK           |      59 |
| DIPERTIMBANGKAN |      44 |
| SANGAT LAYAK    |      16 |
| KURANG LAYAK    |      10 |

Top-10 baseline:

| No_Pendaftaran   | Nama Siswa          |   Skor_Pakar |   Indeks_Fuzzy | Kategori_FDSS   |
|:-----------------|:--------------------|-------------:|---------------:|:----------------|
| KIP2026-0144     | Calon Mahasiswa 144 |          785 |         1      | SANGAT LAYAK    |
| KIP2026-0119     | Calon Mahasiswa 119 |          685 |         0.9641 | SANGAT LAYAK    |
| KIP2026-0135     | Calon Mahasiswa 135 |          660 |         0.8699 | SANGAT LAYAK    |
| KIP2026-0089     | Calon Mahasiswa 89  |          665 |         0.8503 | SANGAT LAYAK    |
| KIP2026-0019     | Calon Mahasiswa 19  |          705 |         0.8425 | SANGAT LAYAK    |
| KIP2026-0142     | Calon Mahasiswa 142 |          755 |         0.8404 | SANGAT LAYAK    |
| KIP2026-0094     | Calon Mahasiswa 94  |          595 |         0.8119 | SANGAT LAYAK    |
| KIP2026-0132     | Calon Mahasiswa 132 |          630 |         0.7993 | SANGAT LAYAK    |
| KIP2026-0035     | Calon Mahasiswa 35  |          650 |         0.7902 | SANGAT LAYAK    |
| KIP2026-0116     | Calon Mahasiswa 116 |          645 |         0.7857 | SANGAT LAYAK    |

## 4. Analisis Sensitivitas (Bagian D.1)
Korelasi Spearman antar-skenario:

|                             |   S1 Baseline |   S2 Afirmasi Ekonomi Ekstrem |   S3 Afirmasi Wilayah Pelosok |
|:----------------------------|--------------:|------------------------------:|------------------------------:|
| S1 Baseline                 |        1      |                        0.985  |                        0.9893 |
| S2 Afirmasi Ekonomi Ekstrem |        0.985  |                        1      |                        0.9738 |
| S3 Afirmasi Wilayah Pelosok |        0.9893 |                        0.9738 |                        1      |

## 5. FDSS vs SAW (Bagian D.2)
ρ(FDSS, SAW) = 0.8581; irisan Top-10 = 4/10. Kandidat rank reversal:

| No_Pendaftaran   |   Rank_FDSS |   Rank_SAW |   Selisih |
|:-----------------|------------:|-----------:|----------:|
| KIP2026-0050     |          48 |          7 |       -41 |
| KIP2026-0038     |          11 |         51 |        40 |
| KIP2026-0137     |          43 |          6 |       -37 |
| KIP2026-0094     |           7 |         34 |        27 |
| KIP2026-0109     |          31 |          4 |       -27 |

## 6. Executive Summary untuk Pimpinan

**Kepada Yth. Rektor dan Wakil Rektor Bidang Kemahasiswaan Universitas Lembah Dempo**

**1. Gambaran hasil.** Dari 150 pendaftar KIP-Kuliah (data simulasi), 21 orang (14%) gugur administratif karena berada pada Desil 5–10. Dari 129 kandidat yang lolos administrasi, FDSS mengelompokkan 16 SANGAT LAYAK, 59 LAYAK, 44 DIPERTIMBANGKAN, dan 10 KURANG LAYAK. Seluruh kandidat dinilai dengan 15 kriteria termasuk jarak tempat tinggal ke pusat kota Pagar Alam, dan dipetakan melalui fungsi keanggotaan fuzzy sehingga perbedaan kecil pada batas penghasilan atau kondisi hunian tidak menimbulkan lompatan keputusan.

**2. Rekomendasi kuota.** Berdasarkan distribusi skor FDSS kami merekomendasikan **kuota inti 15 penerima** (≈12% dari kandidat lolos administrasi), yaitu kandidat yang berkategori SANGAT LAYAK pada ketiga skenario pembobotan; daftar Top-15 konsisten 87% antar-skenario. Terdapat 57 kandidat LAYAK yang tetap berkategori Layak ke atas di ketiga skenario; mereka menjadi **daftar perluasan** sehingga kuota maksimum 72 hanya bila anggaran Universitas memungkinkan. Menambah kuota sebaiknya dilakukan dari daftar perluasan yang telah lolos visitasi, bukan dengan menurunkan ambang indeks.

**3. Kebijakan verifikasi faktual (visitasi rumah).** Kandidat DIPERTIMBANGKAN (44 orang) berada di zona abu-abu dan wajib melalui verifikasi lapangan. Prioritas visitasi: (a) 14 kandidat yang indeksnya hanya 0,05 atau kurang di bawah batas LAYAK (0.55); (b) 14 kandidat dengan data tidak lengkap; (c) 8 kandidat yang kategorinya berubah pada skenario sensitivitas. Visitasi difokuskan pada bukti fisik hunian, sumber listrik dan air, serta kebenaran penghasilan orang tua.

**4. Ketahanan model.** Korelasi peringkat Spearman antar-skenario berada pada ρ = 0.974–0.989, yang menunjukkan model sangat stabil. Perbedaan dengan metode SAW klasik (ρ = 0.858) terlihat dari irisan Top-10 yang hanya 4/10: SAW memberi bobot implisit lebih besar pada dimensi administrasi (kompensasi linear), sedangkan FDSS menyeimbangkannya dengan bobot dimensi dan aturan non-linier. Sebagai catatan, fungsi keanggotaan dan bobot dimensi ditetapkan pakar, sehingga perlu ditinjau berkala oleh Panitia.

**5. Tindak lanjut.** (i) Tetapkan hasil melalui SK Rektor setelah visitasi zona abu-abu selesai; (ii) gunakan Portal Operator untuk simulasi What-If sebelum menetapkan ambang akhir; (iii) setiap perubahan aturan hanya melalui Portal Administrator sehingga tercatat pada audit trail dan di-backup otomatis; (iv) ganti data simulasi dengan data pendaftar riil dan lakukan kalibrasi ulang sebelum dipakai untuk keputusan sebenarnya.


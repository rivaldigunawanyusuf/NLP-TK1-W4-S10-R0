# Implementasi Bigram Language Model Menggunakan Python

Tugas Kelompok 1 (Week 4), mata kuliah **Natural Language Processing**, Group 6.

| Nama | NIM |
|---|---|
| Nur Arya Wijaya | 2802514201 |
| Pricila Daniela Genoveva | 2802519985 |
| Adam Danish Nugroho | 2802534582 |
| Edson Suarmini Thompson | 2802522153 |
| Rivaldi Gunawan Yusuf | 2802520053 |

Bigram language model sederhana tanpa pustaka NLP eksternal, dilatih pada 500 kalimat Wikipedia Bahasa Indonesia (`wikimedia/wikipedia`, konfigurasi `20231101.id`). Proyek ini membandingkan perplexity model unigram, bigram tanpa smoothing, dan bigram dengan Add-1 (Laplace) smoothing.

## Isi folder

| Berkas | Keterangan |
|---|---|
| `TK1-W4-S10-R0.docx` | Laporan lengkap (versi Word) |
| `TK1-W4-S10-R0.pdf` | Laporan lengkap (versi PDF) |
| `TK1-W4-S10-R0.ipynb` | Notebook implementasi, sudah dijalankan beserta seluruh output |
| `Dataset/corpus_raw.txt` | 500 kalimat asli, satu kalimat per baris |
| `Dataset/corpus_processed.json` | Korpus setelah preprocessing dan diacak (seed 42) |
| `Dataset/train_data.json` | Data latih, 400 kalimat (80%) |
| `Dataset/test_data.json` | Data uji, 100 kalimat (20%) |
| `figures/` | Grafik yang dihasilkan notebook dan dipakai di laporan |
| `requirements.txt` | Dependensi Python |

## Cara menjalankan

**Google Colab:** unggah `TK1-W4-S10-R0.ipynb`, lalu pilih *Runtime > Run all*. Korpus diunduh otomatis dari Hugging Face. Jika folder `Dataset/` ikut diunggah, notebook memverifikasi bahwa data unduhan identik dengan salinan tersebut.

**Lokal:**

```bash
python -m venv .venv
source .venv/bin/activate        # Windows: .venv\Scripts\activate
pip install -r requirements.txt
jupyter notebook TK1-W4-S10-R0.ipynb
```

Tanpa koneksi internet, notebook otomatis memakai data di folder `Dataset/` dan menghasilkan angka yang sama persis. Semua pengacakan memakai `random.seed(42)`, jadi hasilnya dapat direproduksi.

## Ringkasan hasil

| Model (dievaluasi pada 100 kalimat uji) | Perplexity |
|---|---|
| Unigram (MLE) | 141,63 |
| Bigram tanpa smoothing | tak hingga (754 bigram uji berprobabilitas nol) |
| Bigram + Laplace (Add-1) smoothing | 291,37 |
| Bigram + Add-k (k = 0,01), eksperimen tambahan | 147,17 |
| Bigram interpolasi (lambda = 0,5), eksperimen tambahan | 86,32 |

- Ukuran kosakata V = 938. Ada 5.269 bigram unik, atau hanya 0,60% dari semua pasangan kata yang mungkin.
- Add-1 terlalu agresif untuk korpus sekecil ini, sehingga bigram Laplace kalah dari unigram. Jika smoothing ditala pada data development, bigram justru mengungguli unigram.
- Menambah data latih dari 100 ke 400 kalimat (kosakata tetap) menurunkan porsi bigram uji yang belum terlihat dari 57,6% menjadi 37,1%.

Analisis lengkap ada di laporan: Analisis Komparatif (Skenario A dan B), Evaluasi dan Diskusi, serta jawaban pertanyaan refleksi.

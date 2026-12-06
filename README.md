# Topic Modeling Ulasan Aplikasi dengan LDA dan BERTopic

Tugas mata kuliah Text Analytics.

**Penulis:** Muhammad Daffa Raihan (NIM 25917045)

## Isi repositori
| Berkas | Keterangan |
|---|---|
| `25917045_Muhammad_Daffa_Raihan_TopicModeling.ipynb` | Notebook utama dengan output tersimpan |
| `Laporan_TopicModeling.pdf` | Laporan pendamping: seluruh kode dengan penjelasan, output, dan rujukan |
| `data/reviews.csv` | Dataset |
| `requirements.txt` | Pustaka Python |

## Dataset
Ulasan Google Play berbahasa Indonesia untuk Gojek, Shopee, dan Tokopedia (23 Februari sampai 25 Maret 2026), dari Hugging Face [`RimuruChan67/indonesian-googleplay-sentiment`](https://huggingface.co/datasets/RimuruChan67/indonesian-googleplay-sentiment). Sebanyak 5.336 baris, 5.179 teks unik, dan 3.707 dokumen dipakai untuk pemodelan.

## Menjalankan
```bash
pip install -r requirements.txt
jupyter notebook 25917045_Muhammad_Daffa_Raihan_TopicModeling.ipynb
```
Jalankan dari folder ini. Eksekusi pertama mengunduh *stopword* NLTK dan model `paraphrase-multilingual-MiniLM-L12-v2`. Eksekusi penuh di CPU laptop dapat memakan 40 menit atau lebih, terutama pada pengujian nilai K.

## Ringkasan hasil
| Model | Jumlah topik | C_v | C_NPMI | Diversity | Outlier |
|---|---|---|---|---|---|
| LDA (K terbaik) | 4 | 0,575 | 0,063 | 0,87 | 0% |
| LDA (K setara, rata-rata 3 seed) | 16 | 0,487 | -0,014 | 0,72 | 0% |
| BERTopic | 16 | 0,556 | 0,023 | 0,62 | 27% |

BERTopic dinilai lebih sesuai untuk menemukan isu spesifik (misalnya OTP, refund, penipuan penjual), sedangkan LDA lebih beragam dan mencakup semua dokumen. Rincian dan keterbatasan ada di notebook.

# Klasifikasi Trafik Normal dan Serangan Jaringan — Random Forest Teroptimasi (CICIDS2017)

Proyek mata kuliah Pembelajaran Mesin, tahap *Data Modelling & Evaluation*.
Repositori ini berisi notebook pelatihan (Google Colab) dan dashboard Streamlit
untuk menjalankan inferensi model pada aliran flow.

## Isi repositori

```
KLASIFIKASI_RF_CICIDS2017.ipynb   Notebook Colab: audit dataset, EDA, preprocessing,
                                  Random Forest acuan, optimasi, seleksi fitur,
                                  evaluasi, pengukuran sumber daya, ekspor artefak
streamlit_app.py                  Dashboard: replay flow, unggah CSV, model & sumber daya
models/rf_cicids2017.joblib       Pipeline siap pakai (imputasi + VarianceThreshold + RF)
models/metadata.json              Fitur, urutan, threshold, hyperparameter, metrik, versi
models/sample_stream.csv          Cuplikan flow berlabel untuk simulasi dashboard
outputs/tables/*.csv              Tabel hasil eksperimen (bahan laporan)
outputs/figures/*.png             Grafik hasil eksperimen (bahan laporan)
requirements.txt                  Dependensi dashboard
.streamlit/config.toml            Konfigurasi server Streamlit
assets/                           Berkas sumber dari Drive (proposal, laporan progres,
                                  materi dosen, notebook EDA, arsip dataset)
data/MachineLearningCVE/          8 CSV CICIDS2017 hasil ekstraksi (tidak ikut di-commit)
```

## 1. Menjalankan notebook di Google Colab

1. Buka `KLASIFIKASI_RF_CICIDS2017.ipynb` di Colab.
2. Siapkan dataset dengan salah satu cara:
   - unggah folder `MachineLearningCVE` ke `/content/data/MachineLearningCVE`, atau
   - taruh `MachineLearningCSV.zip` di Google Drive (notebook mencari & mengekstrak otomatis
     setelah Drive di-mount).
3. `Runtime > Run all` (data penuh: sekitar 25–40 menit di CPU Colab).
4. Unduh `outputs/hasil_eksperimen.zip` serta `models/rf_cicids2017.joblib` dan
   `models/metadata.json` (sel terakhir menyediakan tautan unduhan).

Variabel lingkungan opsional (tanpa mengubah kode):

| Variabel | Arti |
|---|---|
| `MAX_ROWS_PER_LABEL` | batas baris per label (kosong/≤0 = seluruh data) |
| `TUNE_MAX_ROWS` | ukuran subset data latih untuk pencarian hyperparameter |
| `N_ITER_SEARCH` | jumlah kombinasi pada `RandomizedSearchCV` |
| `RANDOM_STATE` | seed (default 42) |
| `FAST_DEV=1` | mode uji cepat dengan data & pencarian parameter kecil |

## 2. Menjalankan dashboard secara lokal

```bash
python -m venv .venv
source .venv/bin/activate          # Windows: .venv\Scripts\activate
pip install -r requirements.txt
streamlit run streamlit_app.py
```

Buka `http://localhost:8501`.

> Model yang disertakan di repositori ini dilatih pada **sampel maksimum 120.000 flow per label**
> karena keterbatasan RAM perangkat pelatihan. Menjalankan notebook pada data penuh akan
> menghasilkan model final dengan performa yang lebih mewakili seluruh dataset — ganti
> `models/rf_cicids2017.joblib` dan `models/metadata.json` dengan hasil notebook Anda.
> Metrik yang ditampilkan dashboard selalu dibaca dari `metadata.json`, bukan ditulis manual.

## 3. Menaruh dashboard online (Streamlit Community Cloud)

1. Unggah repositori ini ke GitHub (pastikan `models/` ikut terunggah).
2. Buka <https://share.streamlit.io> → **New app** → pilih repo, branch, dan
   *Main file path* `streamlit_app.py`.
3. Deploy. Streamlit memasang dependensi dari `requirements.txt` secara otomatis.

Alternatif lain: Hugging Face Spaces (SDK Streamlit) atau server/VPS dengan
`streamlit run streamlit_app.py --server.port 8501 --server.address 0.0.0.0`.

## 4. Batasan yang harus dinyatakan

- Dashboard melakukan **inferensi offline pada flow** (replay/unggah CSV). Ini bukan sistem
  deteksi real-time dengan eBPF XDP; ekstraksi fitur di kernel belum diimplementasikan.
- Angka evaluasi berlaku pada data uji CICIDS2017 dan tidak otomatis mewakili trafik
  kampus/produksi.
- Fitur harus dihitung dengan definisi yang sama seperti CICFlowMeter (arah fwd/bwd, satuan
  waktu, cara flow dimulai/diakhiri). Nama fitur yang sama belum menjamin nilai yang setara.

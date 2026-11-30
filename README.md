# Tugas 11: Explainable AI (SHAP + LIME)

[![notebook](https://github.com/unixhat/ml-tugas11-explainable-ai/actions/workflows/notebook.yml/badge.svg)](https://github.com/unixhat/ml-tugas11-explainable-ai/actions/workflows/notebook.yml)

**Bahasa Indonesia** · [English](#english)

Audit penjelasan model pemenang UTS (XGBoost) dan MLP Tugas 10 dengan TreeSHAP, SHAP untuk MLP, dan LIME.

Tugas mata kuliah Pembelajaran Mesin, Universitas Nusa Mandiri, kelas 12.8A.12, Kelompok 01: Heriyanto (12250129) dan
Ahmad Faozi (12250156). Tenggat Kamis, 3 Desember 2026.

Masalah prediksi yang sama sejak Tugas 02: dari nilai rapor tahun ajaran *t*, apakah seorang siswa akan masuk 25% nilai
terendah angkatannya pada semester ganjil *t+1*? Klasifikasi biner, y = 1 berisiko, y = 0 aman.

### Data

Data asli adalah leger nilai rapor anonim dari sekolah mitra penelitian. Data itu menyangkut anak di bawah umur, jadi
**tidak dipublikasikan**, begitu pula model terlatih dan hasil olahannya. Tanpa file data, notebook berjalan dalam
**mode demo** dengan data sintetis. Mode demo sudah ada di dalam notebook (fungsi `data_sintetis`). Angka dari mode demo bukan hasil penelitian; hasil sebenarnya ada di
laporan yang dikumpulkan ke dosen.

Notebook di repo ini sama dengan yang dikumpulkan, kecuali nama sekolah yang diganti "sekolah mitra penelitian".

### Menjalankan

- **Colab:** buka `Kode_Tugas_11_Kelompok_01.ipynb`, unggah file data (kalau punya akses) lewat panel Files, lalu Runtime > Run all.
- **Lokal:**

```bash
pip install -r requirements.txt jupyter
jupyter nbconvert --to notebook --execute "Kode_Tugas_11_Kelompok_01.ipynb" --output executed.ipynb
```

### Pengujian

GitHub Actions menjalankan seluruh notebook dengan data demo di setiap push; notebook hasil eksekusi bisa diunduh dari
artifact `executed-notebook`.

---

## English

Explains the winning midterm model (XGBoost) and the Assignment 10 MLP with TreeSHAP, SHAP for the MLP and LIME.

Coursework for Machine Learning (Pembelajaran Mesin), Universitas Nusa Mandiri, class 12.8A.12, Group 01: Heriyanto
(12250129) and Ahmad Faozi (12250156). Due Thursday, 3 December 2026.

The prediction problem is the same since Assignment 02: from a student's report-card scores in school year *t*, will the
student fall into the bottom 25% of their cohort in the odd semester of *t+1*? Binary classification, y = 1 at risk,
y = 0 safe.

### Data

The real data is an anonymised report-card ledger from a partner school. It concerns minors, so it is **not published**,
and neither are trained models or derived outputs. Without the data file the notebook runs in **demo mode** on synthetic
data. Demo mode is built into the notebook (function `data_sintetis`). Numbers from demo mode are not research results; the real results are in the report submitted to the
lecturer.

The notebook here is the submitted one, except that the school's name is replaced with "partner school".

### Running

- **Colab:** open `Kode_Tugas_11_Kelompok_01.ipynb`, upload the data file (if you have access) through the Files panel, then Runtime > Run all.
- **Local:**

```bash
pip install -r requirements.txt jupyter
jupyter nbconvert --to notebook --execute "Kode_Tugas_11_Kelompok_01.ipynb" --output executed.ipynb
```

### Testing

GitHub Actions runs the whole notebook on demo data on every push; the executed notebook is available as the
`executed-notebook` artifact.

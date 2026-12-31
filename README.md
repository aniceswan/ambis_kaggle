# Kaggle Learn: semua course dalam satu repo

Repo ini berisi **materi asli** dari 17 course [Kaggle Learn](https://www.kaggle.com/learn), yaitu notebook tutorial dan notebook latihan (exercise) tiap lesson, disusun per course dan diurutkan jadi roadmap belajar. Isinya 15 course yang tampil di halaman Kaggle Learn, plus Intro to Deep Learning dan Computer Vision yang masih ada di Kaggle tapi sudah tidak tampil di halaman itu.

Sumber notebook-nya adalah repo resmi Kaggle, [Kaggle/learntools](https://github.com/Kaggle/learntools) (folder `notebooks/`, lisensi Apache 2.0). Macro template di notebook mentah sudah di-render jadi notebook siap pakai, sama seperti versi yang tayang di Kaggle. Output sel sengaja dikosongkan, jadi kamu jalankan sendiri.

## Roadmap belajar

Ikuti urutan nomor. Kolom "Disarankan sebelumnya" adalah saran urutan, bukan syarat wajib.

| No | Course | Lesson | Disarankan sebelumnya | Status di Kaggle |
|---|---|---|---|---|
| 1 | [Intro to Programming](courses/01-intro-to-programming/) | 5 | - | Aktif |
| 2 | [Python](courses/02-python/) | 7 | Intro to Programming | Aktif |
| 3 | [Pandas](courses/03-pandas/) | 6 | Python | Aktif |
| 4 | [Data Visualization](courses/04-data-visualization/) | 8 | Python (dasar) | Legacy |
| 5 | [Intro to Machine Learning](courses/05-intro-to-machine-learning/) | 7 + 2 bonus | Python, Pandas | Aktif |
| 6 | [Intermediate Machine Learning](courses/06-intermediate-machine-learning/) | 7 | Intro to Machine Learning | Legacy |
| 7 | [Data Cleaning](courses/07-data-cleaning/) | 5 | Pandas | Legacy |
| 8 | [Feature Engineering](courses/08-feature-engineering/) | 6 + 1 bonus | Intermediate Machine Learning | Legacy |
| 9 | [Intro to SQL](courses/09-intro-to-sql/) | 6 | Python (dasar) | Legacy |
| 10 | [Advanced SQL](courses/10-advanced-sql/) | 4 | Intro to SQL | Legacy |
| 11 | [Machine Learning Explainability](courses/11-machine-learning-explainability/) | 5 | Intro to Machine Learning | Legacy |
| 12 | [Time Series](courses/12-time-series/) | 6 | Intro to Machine Learning, Pandas | Legacy |
| 13 | [Geospatial Analysis](courses/13-geospatial-analysis/) | 5 | Pandas | Legacy |
| 14 | [Intro to AI Ethics](courses/14-intro-to-ai-ethics/) | 5 | - (Intro to ML membantu) | Legacy |
| 15 | [Intro to Game AI and Reinforcement Learning](courses/15-intro-to-game-ai-and-reinforcement-learning/) | 4 + 1 bonus | Python | Legacy |
| 16 | [Intro to Deep Learning](courses/16-intro-to-deep-learning/) | 6 + 1 bonus | Intermediate Machine Learning | Tidak tampil di halaman Learn |
| 17 | [Computer Vision](courses/17-computer-vision/) | 6 | Intro to Deep Learning | Tidak tampil di halaman Learn |

Jalur singkat kalau fokus ke machine learning: 1 → 2 → 3 → 5 → 6 → 8 → 11.
Jalur deep learning: 1 → 2 → 3 → 5 → 6 → 16 → 17.
Jalur analis data: 1 → 2 → 3 → 4 → 7 → 9 → 10.

## Struktur repo

```
courses/
  01-intro-to-programming/
    README.md                  daftar lesson, link Kaggle, dataset
    01-arithmetic-and-variables/
      tutorial.ipynb           materi lesson
      exercise.ipynb           latihan lesson
    ...
  02-python/
  ...
```

Folder `bonus-...` berisi lesson tambahan yang di Kaggle tidak wajib buat sertifikat.

## Cara belajar

### Opsi A: di Kaggle (paling gampang)

1. Baca `tutorial.ipynb` di repo ini, atau buka link **Kaggle** di README course.
2. Buat latihan, klik link **Kaggle** di kolom Latihan. Kaggle bikin salinan latihan di akun kamu, dataset dan pengecekan jawaban (`q1.check()`, dst) langsung jalan.
3. Login Kaggle perlu buat nyimpen progres dan dapet sertifikat.

### Opsi B: di laptop sendiri

1. Install Python 3 dan Jupyter, lalu library yang umum dipakai:
   ```bash
   pip install jupyter numpy pandas matplotlib seaborn scikit-learn xgboost
   pip install git+https://github.com/Kaggle/learntools.git
   ```
   `learntools` dipakai notebook latihan buat ngecek jawaban. Beberapa course butuh library tambahan, misalnya `geopandas folium` (Geospatial), `shap pdpbox eli5` (Explainability), `kaggle-environments` (Game AI), `google-cloud-bigquery` (SQL), `tensorflow` (Deep Learning, Computer Vision).
2. Dataset tidak ikut disimpan di repo (ukurannya besar dan lisensinya beda-beda). Sebagai gantinya, tiap notebook yang butuh data punya sel **Siapkan dataset** di bagian atas. Sel itu otomatis dilewati di Kaggle, dan di laptop atau Colab akan download dataset lewat `kagglehub` ke folder `input/` di dalam folder course, persis di path yang dibaca kode aslinya (`../input/<nama-dataset>/...`). Yang perlu kamu siapkan:
   - `pip install kagglehub`
   - Token API Kaggle: kaggle.com > Settings > API > **Create New Token**, simpan `kaggle.json` di `~/.kaggle/` (atau set `KAGGLE_USERNAME` dan `KAGGLE_KEY`).
   - Untuk data kompetisi (misalnya Titanic, House Prices, `home-data-for-ml-course`, Store Sales), klik **Join Competition** dan setuju aturannya di halaman kompetisinya dulu. Link-nya ada di sel tersebut.
   Daftar dataset tiap course juga ada di README course-nya. Folder `input/` sudah di-ignore git.
3. Course SQL dan Advanced SQL memakai BigQuery, jadi datanya tidak bisa didownload. Notebook-nya diberi catatan di bagian atas; paling enak dijalankan di Kaggle (Opsi A).

## Catatan

- Course berlabel *Legacy* sudah tidak di-maintain Kaggle, jadi ada kemungkinan versi library-nya lama dan perlu sedikit penyesuaian kalau dijalankan di laptop.
- Snapshot materi diambil dari Kaggle/learntools commit `e9ba66d` (28 Sep 2026), dicek dengan daftar course di Kaggle Learn per 31 Des 2026.
- Di luar 17 course ini, Kaggle Learn juga punya *Guides* (misalnya 5-Day AI Agents, 5-Day Generative AI, NLP, Model Evaluation) yang bukan course dan tidak dimasukkan di sini.

## Lisensi

Materi notebook © Kaggle dan para instruktur, dirilis di bawah [Apache License 2.0](LICENSE) lewat repo Kaggle/learntools. Repo ini hanya menyusun ulang untuk keperluan belajar.

# Prediksi Risiko Akademik Mahasiswa pada Mata Kuliah Berdasarkan Interaksi Pembelajaran Online Menggunakan Heterogeneous Graph Neural Network

### Deskripsi Proyek

Proyek ini bertujuan untuk memprediksi risiko akademik mahasiswa berdasarkan aktivitas dan interaksi pembelajaran online menggunakan Heterogeneous Graph Neural Network (HGNN). Model memanfaatkan hubungan antara mahasiswa, mata kuliah, asesmen, dan materi pembelajaran untuk mengidentifikasi risiko akademik mahasiswa pada suatu mata kuliah.

Permasalahan dirumuskan sebagai **Link Prediction**, yaitu memprediksi jenis hubungan antara mahasiswa dan mata kuliah ke dalam dua kategori, yaitu Risk dan No-Risk.

### Latar Belakang

Aktivitas dan hasil pembelajaran mahasiswa dapat memberikan gambaran mengenai kondisi akademik mereka. Mahasiswa yang jarang mengakses materi pembelajaran, kurang aktif dalam kegiatan online, atau memiliki hasil asesmen yang rendah berpotensi mengalami kesulitan dalam menyelesaikan studinya.

Informasi tersebut tidak hanya berasal dari data mahasiswa secara individu, tetapi juga dari hubungan mahasiswa dengan mata kuliah, asesmen, dan materi pembelajaran. Oleh karena itu, proyek ini menggunakan Heterogeneous Graph Neural Network untuk mempelajari hubungan antarentitas pembelajaran dan memanfaatkan informasi tersebut dalam memprediksi risiko akademik mahasiswa pada mata kuliah tertentu.

### Tujuan

1. Mengolah dan memahami dataset OULAD yang berisi informasi mahasiswa dan aktivitas pembelajaran online.
2. Membentuk graf heterogen berdasarkan hubungan antara mahasiswa, mata kuliah, asesmen, dan materi pembelajaran.
3. Mengembangkan model Heterogeneous Graph Neural Network untuk memprediksi risiko akademik berdasarkan hubungan Student–Course.
4. Menguji beberapa variasi desain model HGT untuk mengetahui konfigurasi yang menghasilkan performa terbaik.
5. Mengevaluasi hasil prediksi model menggunakan metrik evaluasi yang sesuai.

### Dataset

Dataset yang digunakan adalah **Open University Learning Analytics Dataset (OULAD)** yang diperoleh dari Kaggle.

**Sumber dataset:**  
https://www.kaggle.com/datasets/rocki37/open-university-learning-analytics-dataset

Dataset OULAD berisi informasi mengenai mahasiswa, mata kuliah, asesmen, registrasi mahasiswa, hasil asesmen, serta aktivitas mahasiswa pada Virtual Learning Environment (VLE).

File dataset yang digunakan:

- `assessments.csv`
- `courses.csv`
- `studentAssessments.csv`
- `studentInfo.csv`
- `studentRegistration.csv`
- `studentVle.csv`
- `vle.csv`

### Permasalahan Graf

Proyek ini menggunakan **Link Prediction**, yaitu memprediksi jenis hubungan antara dua node berdasarkan informasi dan hubungan yang terdapat pada graf.

Target prediksi adalah hubungan antara node **Student** dan **Course**, dengan dua kategori:

- **Risk (1):** mahasiswa memiliki hasil akhir Fail atau Withdrawn pada mata kuliah.
- **No-Risk (0):** mahasiswa memiliki hasil akhir Pass atau Distinction pada mata kuliah.

Dengan demikian, prediksi tidak diberikan pada node Student secara individu, tetapi pada pasangan Student–Course. Hubungan target Risk dan No-Risk dipisahkan dari graf encoder agar model dapat memprediksi jenis hubungan tersebut berdasarkan informasi pembelajaran yang tersedia.

### Struktur Graf

Graf yang dibangun merupakan graf heterogen dengan empat jenis node:

1. **Student:** merepresentasikan mahasiswa.
2. **Course:** merepresentasikan mata kuliah.
3. **Assessment:** merepresentasikan tugas atau ujian.
4. **Learning Material:** merepresentasikan materi dan aktivitas pembelajaran pada VLE.

Hubungan antar-node yang digunakan sebagai informasi pendukung dalam graf encoder meliputi:

- Student → Assessment: mahasiswa mengerjakan asesmen, dengan kategori `submits_pass` dan `submits_fail`.
- Student → Learning Material: mahasiswa mengakses materi, dengan kategori `accesses_high` dan `accesses_low`.
- Course → Assessment: asesmen merupakan bagian dari mata kuliah (`has_assessment`).
- Course → Learning Material: materi tersedia pada mata kuliah (`has_material`).

Sementara itu, hubungan Student–Course dengan kategori Risk dan No-Risk menjadi target prediksi model, bukan hubungan pendukung yang dimasukkan ke dalam graf encoder.

### Metode

Tahapan pengerjaan proyek meliputi:

1. Melakukan eksplorasi dan memahami isi dataset OULAD.
2. Melakukan preprocessing data, seperti pembersihan data, encoding fitur kategorikal, dan normalisasi fitur numerik.
3. Membentuk node dan edge berdasarkan hubungan mahasiswa, mata kuliah, asesmen, dan materi pembelajaran.
4. Membentuk fitur untuk setiap jenis node dan menyamakan dimensi fitur menggunakan Linear Layer menjadi 64 dimensi.
5. Membangun model Heterogeneous Graph Transformer (HGT) dengan dua lapisan message passing dan empat attention heads.
6. Menghasilkan representasi node Student dan Course melalui proses pembelajaran graf.
7. Menggunakan decoder berbasis MLP untuk memprediksi jenis hubungan pada pasangan Student–Course.
8. Melakukan eksperimen terhadap beberapa variasi desain model dan membandingkan hasilnya.
9. Mengevaluasi model menggunakan data pengujian dan pengujian temporal.

### Rancangan Model

Model yang digunakan adalah **Heterogeneous Graph Transformer (HGT)** dengan konfigurasi utama sebagai berikut:

- **Pre-process:** Linear Layer untuk mengubah fitur setiap jenis node menjadi 64 dimensi.
- **HGT Encoder:** dua lapisan HGTConv dengan empat attention heads.
- **Hidden Dimension:** 64.
- **Message Processing:** Batch Normalization, ReLU, Dropout (0,2), dan residual connection.
- **Decoder:** MLP yang menggabungkan embedding Student, embedding Course, dan fitur pasangan Student–Course.
- **Output Layer:** Linear Layer dengan dua output kelas, yaitu No-Risk (0) dan Risk (1).
- **Loss Function:** Cross Entropy Loss.
- **Optimizer:** Adam dengan early stopping berdasarkan ROC-AUC validasi.

### Evaluasi Model

Model dievaluasi menggunakan beberapa metrik, yaitu:

- Accuracy
- Precision
- Recall
- F1-Score
- ROC-AUC
- PR-AUC

Evaluasi dilakukan untuk mengetahui kemampuan model dalam memprediksi risiko akademik, terutama dalam mengenali pasangan Student–Course yang termasuk kategori Risk.

Selain pengujian utama, dilakukan juga pengujian temporal untuk melihat kemampuan model dalam memprediksi data pada periode pembelajaran yang berbeda.

### Hasil Sementara

Berdasarkan hasil eksperimen, variasi model HGT-3 menghasilkan performa terbaik dibandingkan variasi HGT lainnya.

**Hasil evaluasi utama HGT-3 (rata-rata tiga seed):**

| Metrik | Hasil |
|---|---:|
| Accuracy | 74,07% |
| Precision | 66,53% |
| Recall | 76,82% |
| F1-Score | 71,21% |
| ROC-AUC | 83,05% |
| PR-AUC | 80,80% |

Pada pengujian temporal periode 2014J, model HGT-3 memperoleh hasil sebagai berikut:

| Metrik | Hasil |
|---|---:|
| Accuracy | 72,59% |
| Precision | 66,28% |
| Recall | 57,19% |
| F1-Score | 61,40% |
| ROC-AUC | 76,60% |
| PR-AUC | 71,15% |

Hasil tersebut menunjukkan bahwa model mampu mempelajari hubungan antarentitas pembelajaran dan memprediksi risiko akademik. Namun, performa pada pengujian temporal masih lebih rendah dibandingkan pengujian utama. Hal ini menunjukkan bahwa kemampuan model dalam mengenali pola risiko pada periode pembelajaran yang berbeda masih perlu diperhatikan.

### Teknologi yang Digunakan

- Python
- Jupyter Notebook / Google Colab
- Pandas
- NumPy
- Scikit-learn
- PyTorch
- PyTorch Geometric
- Matplotlib
- Seaborn

### Status Proyek

**Tahap: Progress**

Proyek telah melewati tahap eksplorasi dan preprocessing dataset, pembentukan graf heterogen, pengembangan model HGT, serta eksperimen dan evaluasi model.

Saat ini, hasil eksperimen dan evaluasi telah diperoleh, termasuk pengujian utama dan pengujian temporal. Selanjutnya, dilakukan penyempurnaan analisis hasil, visualisasi graf, pembahasan temuan, serta penyusunan laporan akhir proyek.

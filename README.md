# Prediksi Risiko Akademik Mahasiswa Berdasarkan Interaksi Pembelajaran Online Menggunakan Heterogeneous Graph Neural Network

### Deskripsi Proyek

Proyek ini bertujuan untuk memprediksi risiko akademik mahasiswa berdasarkan aktivitas dan interaksi pembelajaran online menggunakan Heterogeneous Graph Neural Network (HGNN). Model akan memanfaatkan hubungan antara mahasiswa, mata kuliah, asesmen, dan aktivitas pembelajaran untuk membantu mengidentifikasi mahasiswa yang berisiko mengalami kegagalan akademik atau putus studi.

### Latar Belakang

Aktivitas dan hasil pembelajaran mahasiswa dapat memberikan gambaran mengenai kondisi akademik mereka. Mahasiswa yang jarang mengakses materi pembelajaran, kurang aktif dalam kegiatan online, atau memiliki hasil asesmen yang rendah berpotensi mengalami kesulitan dalam menyelesaikan studinya.

Informasi tersebut tidak hanya berasal dari data mahasiswa secara individu, tetapi juga dari hubungan mahasiswa dengan mata kuliah, asesmen, dan aktivitas pembelajaran. Oleh karena itu, proyek ini menggunakan Heterogeneous Graph Neural Network untuk mempelajari hubungan antarentitas pembelajaran dan memanfaatkan informasi tersebut dalam memprediksi risiko akademik mahasiswa.

### Tujuan

Mengolah dan memahami dataset OULAD yang berisi informasi mahasiswa dan aktivitas pembelajaran online.

Membentuk graf heterogen berdasarkan hubungan antara mahasiswa, mata kuliah, asesmen, dan aktivitas pembelajaran.

Mengembangkan model Heterogeneous Graph Neural Network untuk memprediksi risiko akademik mahasiswa.

Menguji beberapa desain model GNN untuk mengetahui konfigurasi yang menghasilkan performa terbaik.

Mengevaluasi hasil prediksi model menggunakan metrik klasifikasi.

### Dataset

Dataset yang digunakan adalah Open University Learning Analytics Dataset (OULAD) yang diperoleh dari Kaggle.

##### Sumber dataset:
https://www.kaggle.com/datasets/rocki37/open-university-learning-analytics-dataset

Dataset OULAD berisi informasi mengenai mahasiswa, mata kuliah, asesmen, registrasi mahasiswa, hasil asesmen, serta aktivitas mahasiswa pada Virtual Learning Environment (VLE).

File dataset yang digunakan:

assessments.csv

courses.csv

studentAssessments.csv

studentInfo.csv

studentRegistration.csv

studentVle.csv

vle.csv

### Permasalahan Graf

Proyek ini menggunakan Node Prediction (Node Classification), yaitu memprediksi kelas atau kategori dari suatu node.

Node yang menjadi target prediksi adalah Student, dengan dua kategori:

At-risk (1): mahasiswa dengan hasil akhir Fail atau Withdrawn.

Not-at-risk (0): mahasiswa dengan hasil akhir Pass atau Distinction.

### Rencana Metode

Tahapan pengerjaan proyek yang direncanakan:

1. Melakukan eksplorasi dan memahami isi dataset OULAD.

2. Melakukan preprocessing data, seperti cleaning, encoding, dan normalisasi fitur.

3. Membentuk node dan edge berdasarkan hubungan mahasiswa, mata kuliah, asesmen, dan aktivitas pembelajaran.

4. Membentuk fitur untuk setiap jenis node dan menyamakan dimensi fitur menggunakan Linear Layer.

5. Mengembangkan model Heterogeneous GraphSAGE dengan 2 message passing layers, Mean Aggregation, dan Skip-sum (Residual Connection).

6. Menggunakan MLP untuk menghasilkan prediksi risiko akademik mahasiswa.

7. Melakukan eksperimen terhadap variasi desain GNN dan mengevaluasi hasil model.

### Rancangan Model

Model awal yang direncanakan menggunakan Heterogeneous GraphSAGE dengan konfigurasi berikut:

Pre-process: Linear Layer untuk mengubah fitur setiap jenis node menjadi 64 dimensi.

Message: Linear Layer, Batch Normalization, ReLU, dan Dropout (0,2).

GNN Layer: 2 message passing layers.

Aggregation: Mean.

Layer Connectivity: Skip-sum (Residual Connection).

Post-process: MLP dengan Linear Layer (64 → 32), ReLU, Dropout (0,2), dan Linear Layer (32 → 2).

Rancangan tersebut merupakan konfigurasi awal yang nantinya akan diuji dan disesuaikan selama proses pengerjaan proyek.

### Evaluasi Model

Model akan dievaluasi menggunakan beberapa metrik klasifikasi, yaitu:

Accuracy

Precision

Recall

F1-Score

ROC-AUC

Evaluasi dilakukan untuk mengetahui kemampuan model dalam memprediksi risiko akademik mahasiswa, terutama dalam mengenali mahasiswa yang termasuk kategori At-risk.

### Teknologi yang Digunakan

Python

Jupyter Notebook

Pandas

NumPy

Scikit-learn

PyTorch

PyTorch Geometric

### Status Proyek

Tahap: Proposal

Saat ini proyek masih berada pada tahap perencanaan. Proses pengolahan dataset, pembentukan graf, implementasi model, eksperimen, dan evaluasi akan dilakukan pada tahap selanjutnya.

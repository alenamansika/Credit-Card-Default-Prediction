# 💳 Credit Card Default Prediction

## 📌 Project Overview

Proyek ini merupakan latihan penerapan **Machine Learning untuk memprediksi potensi gagal bayar kartu kredit** menggunakan **Python dan Google Colab**. Studi kasus yang digunakan berasal dari materi pembelajaran **MySkill**, dengan FinanKu sebagai perusahaan fintech imajiner.

Dalam proyek ini, saya mempelajari dan mempraktikkan proses pengembangan model prediksi menggunakan beberapa algoritma klasifikasi untuk mengidentifikasi nasabah yang berpotensi mengalami keterlambatan pembayaran atau gagal bayar kartu kredit.

Proses pengerjaan mengikuti tahapan **CRISP-DM (Cross-Industry Standard Process for Data Mining)**, mulai dari memahami permasalahan bisnis, memahami dan mempersiapkan data, membangun model, hingga mengevaluasi performa model.

Beberapa metode yang digunakan dalam proyek ini meliputi **Logistic Regression, Gradient Boosting, dan Random Forest**. Hasil dari masing-masing model kemudian dibandingkan menggunakan metrik **Accuracy dan Recall** untuk melihat kemampuan model dalam melakukan prediksi.

---

## 🗂️ Dataset

- **Dataset:** FinanKu Customer Data
- **Source:** MySkill
- **Format:** CSV
- **Files:** 2 CSV datasets

Dataset berisi informasi nasabah FinanKu yang digunakan untuk membangun dan mengevaluasi model prediksi gagal bayar kartu kredit.

Beberapa informasi yang tersedia dalam dataset meliputi:

- Customer ID
- Branch
- City
- Age
- Average Annual Income
- Balance (Q1–Q4)
- Number of Products (Q1–Q4)
- Credit Card Ownership (Q1–Q4)
- Active Member (Q1–Q4)
- Unpaid Tagging

Terdapat dua file dataset yang digunakan dalam proyek ini:

- **FinanKu Data All.csv:** Dataset utama yang digunakan dalam proses eksperimen dan pengembangan model.
- **FinanKu Data Validasi.csv:** Dataset terpisah yang digunakan untuk mengevaluasi performa model pada data validasi.

Target prediksi yang digunakan adalah **Unpaid Tagging**, yaitu status nasabah terkait gagal bayar.

- `1` = Nasabah mengalami gagal bayar.
- `0` = Nasabah tidak mengalami gagal bayar.

📎 **Dataset Files:**

- `FinanKu Data All.csv`
- `FinanKu Data Validasi.csv`

---

## 🛠️ Data Preparation & Modeling

Proses pengolahan data dan pembangunan model dilakukan menggunakan **Python di Google Colab**.

### 1️⃣ Data Understanding

Pada tahap ini, saya mempelajari struktur dataset dan memahami variabel yang tersedia, termasuk informasi mengenai profil nasabah, saldo, kepemilikan produk, aktivitas nasabah, serta status gagal bayar.

### 2️⃣ Data Preparation

Sebelum digunakan dalam proses pemodelan, data dipersiapkan melalui beberapa tahapan, yaitu:

- Memeriksa data duplikat dan missing values.
- Membuat fitur baru (*feature engineering*) berdasarkan informasi saldo, kepemilikan produk, dan aktivitas nasabah.
- Melakukan transformasi data kategorikal menggunakan **One-Hot Encoding**.
- Melakukan standardisasi data numerik menggunakan **StandardScaler**.
- Melakukan pengecekan korelasi antarvariabel.
- Membagi data untuk kebutuhan training dan testing model.

### 3️⃣ Modeling

Pada tahap modeling, saya menerapkan tiga algoritma klasifikasi untuk membangun model prediksi:

- **Logistic Regression**
- **Gradient Boosting**
- **Random Forest**

Selain membangun model, saya juga mempraktikkan pencarian kombinasi parameter terbaik menggunakan **GridSearchCV** untuk membantu memperoleh performa model yang lebih baik.

### 4️⃣ Model Evaluation

Evaluasi dilakukan menggunakan dua metrik utama:

- **Accuracy:** Mengukur persentase keseluruhan prediksi model yang benar.
- **Recall:** Mengukur kemampuan model dalam mengidentifikasi nasabah yang benar-benar mengalami gagal bayar.

Recall menjadi salah satu metrik penting dalam proyek ini karena model diharapkan mampu mengenali sebanyak mungkin nasabah yang berpotensi mengalami gagal bayar.

Evaluasi dilakukan pada data testing dan data validasi untuk melihat performa model pada data yang berbeda.

---

# 📊 Model Evaluation & Key Findings

Berdasarkan hasil eksperimen, terdapat beberapa temuan dari perbandingan ketiga algoritma yang digunakan.

### 🔍 Testing Result

Beberapa hasil pengujian model menunjukkan bahwa:

- **Random Forest** menghasilkan Accuracy tertinggi, yaitu sekitar **81,36%**.
- **Gradient Boosting** menghasilkan Recall tertinggi, yaitu sekitar **54,95%**.
- **Logistic Regression** juga menghasilkan performa Accuracy di atas 75% pada salah satu eksperimen.

### 🔍 Validation Result

Pada proses validasi, hasil yang diperoleh menunjukkan bahwa:

- **Random Forest** menghasilkan Accuracy sekitar **70%**.
- **Gradient Boosting** menghasilkan Recall tertinggi sekitar **39,24%**.
- Nilai Recall pada seluruh model masih belum mencapai target 60%.

### 📌 Project Conclusion

Berdasarkan hasil testing dan validasi, model yang dibangun belum sepenuhnya mencapai tujuan awal, yaitu memperoleh nilai Accuracy dan Recall di atas 60%.

Meskipun beberapa model telah menghasilkan Accuracy yang cukup baik, kemampuan model dalam mengidentifikasi nasabah yang benar-benar mengalami gagal bayar masih perlu ditingkatkan.

Beberapa hal yang dapat dikembangkan pada eksperimen selanjutnya antara lain:

- Menambah jumlah data yang digunakan.
- Menerapkan teknik oversampling untuk menangani ketidakseimbangan kelas.
- Mengembangkan fitur tambahan yang relevan.
- Mencoba kombinasi hyperparameter yang lebih beragam.
- Mengeksplorasi algoritma klasifikasi lainnya.

---

## 📁 Project Structure

Repository ini terdiri dari beberapa file berikut:

- **Usecase_1_Prediction_Model.ipynb:** Notebook Google Colab yang berisi proses data preparation, feature engineering, pembangunan model klasifikasi, hyperparameter tuning, dan evaluasi model.
- **FinanKu Data All.csv:** Dataset utama yang digunakan dalam proses eksperimen dan pengembangan model.
- **FinanKu Data Validasi.csv:** Dataset yang digunakan untuk proses evaluasi model menggunakan data validasi.
- **README.md:** Berisi dokumentasi proyek, penjelasan dataset, tahapan pengerjaan, hasil evaluasi, dan kesimpulan.

---

## 🧰 Tools & Skills Demonstrated

**Tools Used:**

- Python
- Google Colab
- Pandas
- NumPy
- Scikit-learn
- Matplotlib
- Seaborn

**Skills & Techniques:**

- Data Understanding
- Data Cleaning
- Feature Engineering
- Data Transformation
- One-Hot Encoding
- Data Standardization
- Correlation Analysis
- Classification Modeling
- Logistic Regression
- Gradient Boosting
- Random Forest
- Hyperparameter Tuning
- GridSearchCV
- Model Evaluation
- Accuracy & Recall Interpretation

---

## 🎯 Project Takeaways

Melalui proyek ini, saya belajar bahwa membangun model prediksi tidak hanya berfokus pada pemilihan algoritma, tetapi juga membutuhkan pemahaman terhadap data dan permasalahan yang ingin diselesaikan.

Saya juga mempelajari bahwa setiap metrik evaluasi memiliki fungsi yang berbeda. Model dengan Accuracy tinggi belum tentu memiliki kemampuan yang baik dalam mengidentifikasi seluruh nasabah yang berpotensi mengalami gagal bayar. Oleh karena itu, pemilihan metrik evaluasi perlu disesuaikan dengan tujuan analisis.

Proyek ini memberikan pengalaman praktik dalam menerapkan beberapa algoritma Machine Learning menggunakan Python, mulai dari persiapan data hingga membandingkan hasil performa model.

Secara keseluruhan, proses yang dilakukan dalam proyek ini adalah:

**Business Understanding → Data Understanding → Data Preparation → Modeling → Evaluation**

---

## 👤 Author

**Alena Mansika**

- 💻 **GitHub:** [@alenamansika](https://github.com/alenamansika)
- 💼 **LinkedIn:** [Alena Mansika](https://www.linkedin.com/in/alenamansika)

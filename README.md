# **Indonesia's Regional Development: Analysis of HDI and Labor Market (2017–2023)**

## **Project Overview**

Project ini melakukan analisis mendalam tentang Indeks Pembangunan Manusia dan tren pasar tenaga kerja di Indonesia di 34 provinsi selama periode 7 tahun (2017-2023). Studi ini memanfaatkan pemodelan statistik dan teknik pembelajaran machine learning untuk menangkap pola pembangunan regional, dinamika ketenagakerjaan, dan hubungan timbal balik antara pendidikan, pembangunan manusia, dan partisipasi ekonomi.

## **Key Research Objectives**
- **Analisis Tren**: Menguji evolusi indikator pembangunan manusia dan metrik pasar tenaga kerja di seluruh provinsi di Indonesia.
- **Disparitas Regional**: Mengidentifikasi dan mengukur kesenjangan pembangunan antara provinsi dan wilayah.
- **Pemodelan Prediktif**: Mengembangkan model yang akurat untuk memprakirakan tren pengangguran dan hasil pembangunan manusia.
- **Analisis Kluster**: Mengelompokkan provinsi ke dalam kluster berdasarkan karakteristik pembangunan.
- **Wawasan Kebijakan**: Menghasilkan rekomendasi berbasis data untuk strategi pembangunan regional yang terarah.

## **Methodology Framework**
**Sumber & Struktur Data (Data Sources & Structure)**
- Sumber Data: Badan Pusat Statistika
- Cakupan Temporal: Data longitudinal 7 tahun (2017-2023).
- Cakupan Geografis: 34 provinsi di seluruh Indonesia.
- Variabel Inti:
    - Tingkat Pengangguran Terbuka (TPT - Februari & Agustus)
    - Tingkat Partisipasi Angkatan Kerja (TPAK - Februari & Agustus)
    - Indeks Pembangunan Manusia (IPM)
    - Pencapaian Pendidikan (Rata-rata Lama Sekolah)

**Pendekatan Analitis (Analytical Approach)**
- Analisis Data Eksplorasi (EDA): Visualisasi komprehensif dan analisis statistik distribusi, tren, dan korelasi.
- Pemodelan Regresi: Analisis komparatif dari berbagai algoritma regresi untuk akurasi prediktif.
- Analisis Kluster: Penerapan unsupervised learning untuk segmentasi provinsi.
- Visualisasi Multidimensi: Plotting untuk menghasilkan wawasan intuitif.

## **Technical Implementation**
**Model Machine Learning**
- Regression Model
    - Linear Regression, Ridge Regression, Lasso Regression
    - Random Forest Regressor
    - Gradient Boost Regressor
    - XGBoost
    - LightGBM
    - MLP Regressor
    - Support Vector Regressor

- Algoritma Cluster
    - K-Means Clustering

**Key Technical Features**
- Cross-Validation: Evaluasi model yang kuat menggunakan 5-fold cross-validation
- Feature Engineering: Pembuatan metrik teragregasi
- Dimensionality Reduction: PCA untuk visualisasi dan interpretasi cluster
- Performance Metrics: RMSE, R² Score, Sillhoutte Score
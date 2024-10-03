
**PENGANTAR** 

Exploratory Data Analysis (EDA) adalah tahap awal dalam proses analisis data yang bertujuan untuk memahami karakteristik utama dari dataset melalui visualisasi dan statistik deskriptif. EDA membantu kita menemukan pola, anomali, hubungan, dan asumsi awal yang dapat digunakan untuk model lanjutan atau analisis lebih mendalam.


**Tujuan EDA**

1._Memahami Struktur Data_
Memahami tipe data, jumlah fitur, jumlah data (record), dan distribusi data.

2._Menemukan Pola dan Tren_
Mengidentifikasi pola atau tren awal di dalam data yang bisa membantu analisis lebih lanjut.

3._Mendeteksi Anomali (Outliers)_
Mencari anomali yang dapat mempengaruhi analisis atau model prediktif.

4._Menyusun Hipotesis_
Berdasarkan eksplorasi awal, menyusun hipotesis untuk diuji lebih lanjut dalam proses analisis.

**LANGKAH - LANGKAH dalam EDA**

1._Memahami Dataset_
a. Deskripsi Data: Pahami fitur-fitur (kolom) dalam dataset, seperti tipe data (numerik, kategorik, dll.).
Missing Values: Cek apakah ada nilai yang hilang (missing values) di dalam dataset dan strategi penanganannya.
b. Ukuran Dataset: Pahami ukuran dataset, jumlah baris dan kolom, serta distribusi data.
Contoh Kode:

 print(data.info())

 print(data.describe())

2._Visualisasi Data_

Visualisasi sangat penting dalam EDA karena memungkinkan kita untuk mengidentifikasi pola yang tidak terlihat hanya melalui angka.

Beberapa teknik visualisasi yang umum digunakan adalah:

Histogram: Menampilkan distribusi dari data numerik.

Boxplot: Berguna untuk mendeteksi outliers dan distribusi data.

Scatterplot: Memvisualisasikan hubungan antar variabel numerik.

Barplot: Cocok untuk data kategorik.

contoh kode :

plt.figure(figsize=(10, 6))

sns.boxplot(data=ini_data)

plt.title('Box Plot untuk Dataset')

plt.xticks(rotation=90)

plt.show()

3._Analisis Statistik Deskriptif_

Melakukan analisis statistik dasar untuk memahami karakteristik data:

Mean, Median, Mode: Ukuran pusat data.

Standard Deviation, Variance: Mengukur variasi atau penyebaran data.

Korelasi: Mengukur kekuatan hubungan antar variabel.

contoh kode : 

correlation_matrix = ini_data.corr()

plt.figure(figsize=(12, 8))

sns.heatmap(correlation_matrix, annot=True, fmt=".2f", cmap='coolwarm', square=True)

plt.title('Matriks Korelasi')

plt.show()

4._Handling Missing Values & Outliers_

Missing Values: Missing values dapat diisi dengan metode seperti mean, median, atau dihapus.

Outliers: Outliers dapat memengaruhi hasil analisis, maka dapat diputuskan untuk dihapus atau dianalisis lebih lanjut.

contoh kode:


5._Feature Engineering (Opsional)_ 

Transformasi Data: Log transform atau scaling pada data numerik.

Menggabungkan atau Memisahkan Fitur: Membuat fitur baru berdasarkan fitur yang ada.




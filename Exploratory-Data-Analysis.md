# Deskripsi Singkat # 
Exploratory Data Analysis atau (EDA) adalah proses awal dalam analisis data yang bertujuan untuk memahami struktur, pola, dan karakteristik data sebelum melakukan analisis lebih lanjut atau membangun model prediktif. Dalam tahap ini, analisis dilakukan untuk menilai kualitas data, seperti mendeteksi data yang hilang, outlier, atau ketidakkonsistenan dalam dataset. Selain itu, EDA melibatkan visualisasi data menggunakan berbagai jenis grafik, seperti histogram, scatter plot, dan box plot, guna memahami distribusi data serta hubungan antar variabel. 

**Teknik-teknik EDA**
* Statistik Deskriptif 
* Identifikasi Outlier 
* Pemeriksaan Missing Value
* Visualisasi Data 
* Transformasi Data 
* Visualisasi Data 

# Penerapan Exploratory Data Analysis (EDA) # 

### Deskripsi Dataset ### 

Dataset yang saya gunakan kali ini adalah dataset yang memuat informasi mengenai data kesehatan mahasiswa kedokteran pada suatu universitas.



![](https://github.com/asyzyni/IPSD-EDA/blob/main/Foto/Kaggle.png)



## Medical Students Dataset EDA ##

### Import Library & Load Dataset ### 
```
import pandas as pd 
import numpy as np
import matplotlib.pyplot as plt
import seaborn as sns
```

```
df = pd.read_csv("/Users/asyzyni/Documents/COLLEGE👩🏻‍🏫/Datasets/medical students data.csv")
df
```

**output** : 

![Medical Students Dataset](https://github.com/asyzyni/IPSD-EDA/blob/main/Foto/Dataset%20in%20Python.png)


### Basic Information About Dataset ### 
**1. Ukuran Data** 
```
df.shape
```

**Output :**
```
(200000, 13)
```

**2. Informasi Dataset**
```
df.info()
```

**Output :**
```
<class 'pandas.core.frame.DataFrame'>
RangeIndex: 200000 entries, 0 to 199999
Data columns (total 13 columns):
 #   Column          Non-Null Count   Dtype  
---  ------          --------------   -----  
 0   Student ID      180000 non-null  float64
 1   Age             180000 non-null  float64
 2   Gender          180000 non-null  object 
 3   Height          180000 non-null  float64
 4   Weight          180000 non-null  float64
 5   Blood Type      180000 non-null  object 
 6   BMI             180000 non-null  float64
 7   Temperature     180000 non-null  float64
 8   Heart Rate      180000 non-null  float64
 9   Blood Pressure  180000 non-null  float64
 10  Cholesterol     180000 non-null  float64
 11  Diabetes        180000 non-null  object 
 12  Smoking         180000 non-null  object 
dtypes: float64(9), object(4)
memory usage: 19.8+ MB
```

**3. Deskripsi Statistik**
```
df.describe()
```

**Output : **

![](https://github.com/asyzyni/IPSD-EDA/blob/main/Foto/Statistic%20Describe.png)

### Unique, Duplicate, and Missing Values ### 
* **Unique Values** 
```
#nilai unik
unique_counts = {} #buat dictionary kosong untuk menaruh hasil iterasi

for column in df.columns: #looping untuk mengecek semua kolom pada df
    unique_count = df[column].nunique() #digunakan untuk mengecek nilai unik di setiap kolom df
    unique_counts[column] = unique_count 

uniq_df = pd.DataFrame(list(unique_counts.items()), columns = ['Kolom', 'Nilai Unik']) #untuk mengubah dictionary unique_counts menjadi dataframe

print("persebaran nilai unik : ")
print(uniq_df)
```

**Output :**
```
persebaran nilai unik : 
             Kolom  Nilai Unik
0       Student ID       98976
1              Age          17
2           Gender           2
3           Height       98992
4           Weight       99026
5       Blood Type           4
6              BMI       98983
7      Temperature       99006
8       Heart Rate          40
9   Blood Pressure          50
10     Cholesterol         130
11        Diabetes           2
12         Smoking           2 
```

* **Duplicate Values**

```
duplicate_counts = {} #buat dictionary untuk menyimpang hasil iterasi loop 

for kolom in df.columns: #looping untuk mengecek semua nilai duplicate pada df 
    duplicate_count = df[kolom].nunique()
    duplicate_counts[kolom] = duplicate_count

duplicated_df = pd.DataFrame(list(duplicate_counts.items()), columns=['kolom', 'Nilai Duplikat']) 

print("Persebaran nilai duplikat : ")
print(duplicated_df)
```

**Output :**
```
Persebaran nilai duplikat : 
             kolom  Nilai Duplikat
0       Student ID           98976
1              Age              17
2           Gender               2
3           Height           98992
4           Weight           99026
5       Blood Type               4
6              BMI           98983
7      Temperature           99006
8       Heart Rate              40
9   Blood Pressure              50
10     Cholesterol             130
11        Diabetes               2
12         Smoking               2
``` 

* **Missing Values** 
```
df.isnull().sum() 
```

**Output :**
```
Student ID        20000
Age               20000
Gender            20000
Height            20000
Weight            20000
Blood Type        20000
BMI               20000
Temperature       20000
Heart Rate        20000
Blood Pressure    20000
Cholesterol       20000
Diabetes          20000
Smoking           20000
dtype: int64
``` 

Nah, setelah melihat persebaran missing values pada dataset ini dapat kita tentukan mana yang akan diisi menggunakan mean, median, modus, atau bahkan di drop (dihapus). Untuk step pertama pada proses handling missing values kali ini saya memilih menghapus(drop) NaN yang ada pada _Student ID_. Sebab, _Student ID_ bisa dikatakan sebagai NIM, sehingga tidak mungkin ada NIM yang kosong ataupun sama. 

```
df = df.dropna(subset=['Student ID']) #membuang nilai NaN yang ada pada student_id
df.isnull().sum()
``` 
**Output :**
```
Student ID            0
Age               18053
Gender            17999
Height            18028
Weight            18013
Blood Type        18037
BMI               17986
Temperature       17975
Heart Rate        18039
Blood Pressure    17984
Cholesterol       18014
Diabetes          17923
Smoking           18012
dtype: int64
```

Setelah itu lakukan proses pengisian missing values entah menggunakan mean, median atapun modus. Namun, karena ada beberapa data yang bertipe object akan saya isi menggunakan modus. 

```
df_new = df.copy() # buat salinan dari df agar tetap aman saat di modifikasi 


# Yang menggunakan Modus, karena tipe datanya object

## Gender
mode_gender = df['Gender'].mode()[0] # ambil nilai modus pada kolom gender
df_new['Gender'] = df['Gender'].fillna(mode_gender)

## Blood Type 
mode_blood = df['Blood Type'].mode()[0] 
df_new['Blood Type'] = df['Blood Type'].fillna(mode_blood)

## Smoking 
mode_smoke = df['Smoking'].mode()[0]
df_new['Smoking'] = df['Smoking'].fillna(mode_smoke)

## Cholesterol
mode_chol = df['Cholesterol'].mode()[0]
df_new['Cholesterol'] = df['Cholesterol'].fillna(mode_chol)

## diabetes 
mode_diabet = df['Diabetes'].mode()[0]
df_new['Diabetes']= df['Diabetes'].fillna(mode_diabet)
```


```df_new = df.copy()``` bertujuan untuk menyalin dataset agar tetap aman saat dimodifikasi kedepannya 


kemudian sekarang pengisian missing values menggunakan mean/median. namun, sebelum itu cek dulu pada dataset apakah mengandung nilai outliers atau tidak. Sehingga jika kalau ditemukan nilai outlier akan diisi menggunakan median, namun jika tidak akan diisi menggunakan mean (rata-rata). 

```
## outliers 
df_numerical = df_new[['Age', 'Height', 'Weight', 'BMI', 'Temperature', 'Heart Rate', 'Blood Pressure']]

# Flag untuk melacak apakah ada outliers
outliers_found = False

# Loop untuk memeriksa setiap kolom
for col in df_numerical:
    Q1 = df_new[col].quantile(0.25)  # Kuartil pertama
    Q3 = df_new[col].quantile(0.75)  # Kuartil ketiga
    IQR = Q3 - Q1  # Rentang Interkuartil
    
    # Tentukan batas bawah dan atas untuk outliers
    lower_bound = Q1 - 1.5 * IQR
    upper_bound = Q3 + 1.5 * IQR
    
    # Deteksi outliers
    outliers = df_new[(df_new[col] < lower_bound) | (df_new[col] > upper_bound)]
    
    if not outliers.empty:  # Jika ada outliers
        print(f"Outliers ditemukan di kolom {col}")
        outliers_found = True

# Jika tidak ada outliers di semua kolom
if not outliers_found:
    print("Tidak ada outliers yang ditemukan di kolom-kolom yang diperiksa.")
```

**Output :**
```
Outliers ditemukan di kolom BMI
Outliers ditemukan di kolom Temperature
```

Karena outliers ditemukan pada kolom _BMI_ dan _Temperature_ maka saya akan mengisinya dengan median. Dan sisanya akan menggunakan mean (rata-rata) karena aman dari outliers. 

```
not_outlier = df_new[['Age', 'Height', 'Weight', 'Heart Rate', 'Blood Pressure']]
df_outlier = df_new[['BMI', 'Temperature']]

## untuk not_outlier 
for col in not_outlier.select_dtypes(include=['float64', 'int64']).columns:
    mean_val = not_outlier[col].mean()  # Menghitung rata-rata (mean)
    
    # Mengisi missing values dengan mean ke df_new
    df_new[col] = df_new[col].fillna(mean_val)

## untuk outlier 
for column in df_outlier.select_dtypes(include=['float64', 'int64']).columns:
    median_val = df_outlier[column].median() # mencari median 
    df_new[column] = df_new[column].fillna(median_val) #mengisi missing values

df_new.isnull().sum()
```

**Output :**
```
Student ID        0
Age               0
Gender            0
Height            0
Weight            0
Blood Type        0
BMI               0
Temperature       0
Heart Rate        0
Blood Pressure    0
Cholesterol       0
Diabetes          0
Smoking           0
dtype: int64
``` 

### Transformasi Data ### 
```
df_new['Height'] = df_new['Height'].round(0).astype(float)
df_new['Weight'] = df_new['Weight'].round(0).astype(float)
df_new['Cholesterol'] = df_new['Cholesterol'].round(0).astype(float)
df_new['Heart Rate'] = df_new['Heart Rate'].round(0).astype(float)
```

### Visualisasi Data ### 

**1. Boxplot**
```
#hapus Student ID terlebih dahulu
df_graphics = df_new[['Age', 'Height', 'Weight', 'BMI', 'Temperature', 'Heart Rate', 'Blood Pressure', 'Cholesterol']]

plt.figure(figsize=(15, 8))

# Membuat boxplot untuk setiap kolom numerik
for i, col in enumerate(df_graphics.select_dtypes(include=['float64', 'int64']).columns):
    plt.subplot(1, len(df_graphics.select_dtypes(include=['float64', 'int64']).columns), i + 1)
    plt.boxplot(df_graphics[col])  # Mengabaikan nilai NaN
    plt.title(col)
    plt.xlabel("Nilai")
    
plt.suptitle("Boxplot untuk Semua Kolom Numerik", fontsize=16)
plt.tight_layout()
plt.show()
```

**Output :**

<img width="839" alt="boxplot" src="https://github.com/user-attachments/assets/2a3f6626-dfad-4e21-8e2c-457b55e3326a">

**2. Korelasi & Heatmap**

Cek korelasi terlebih dahulu

```
correlation = df_graphics.corr()
corrleation
```
Kemudian buat heatmapnya 

```
correlation = df_graphics.corr()
plt.figure(figsize=(16, 12))
sns.heatmap(correlation, annot = True, annot_kws ={'size' : 10}, cmap = 'coolwarm', cbar=True, fmt='.2f', square=False)
plt.show()
```

**Output :**

![](https://github.com/asyzyni/Medical-Student-EDA/blob/main/Foto/Screenshot%202024-10-03%20at%2013.12.14.png)


**3. Nilai Unik (Bar chart)**
```
for_uniqval = df_new.drop(columns=['Student ID', 'Weight', 'Height', 'Temperature', 'BMI', 'Cholesterol', 'Blood Pressure'])

for col in for_uniqval.columns:
    plt.figure(figsize=(10, 6))
    unique_counts = for_uniqval[col].value_counts(dropna=False)  # Counting NaN values as well
    sns.barplot(x=unique_counts.index.astype(str), y=unique_counts.values)
    plt.xticks(rotation=45)
    plt.title(f'Unique Values and Counts in {col}')
    plt.ylabel('Count')
    plt.xlabel(col)
    plt.savefig(f'{col}_unique_values_plot.png', bbox_inches='tight')
    plt.show()
```


**Output :**
* Age 

![](https://github.com/asyzyni/Medical-Student-EDA/blob/main/Foto/Age_unique_values_plot.png)

* Gender 

![](https://github.com/asyzyni/Medical-Student-EDA/blob/main/Foto/Gender_unique_values_plot.png)


* Blood Type 

![](https://github.com/asyzyni/Medical-Student-EDA/blob/main/Foto/Blood%20Type_unique_values_plot.png)

* Heart Rate 

![](https://github.com/asyzyni/Medical-Student-EDA/blob/main/Foto/Heart%20Rate_unique_values_plot.png)

* Diabetes

![](https://github.com/asyzyni/Medical-Student-EDA/blob/main/Foto/Diabetes_unique_values_plot.png)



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



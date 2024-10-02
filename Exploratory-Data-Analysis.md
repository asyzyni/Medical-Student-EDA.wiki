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

![Medical Students Dataset](https://github.com/asyzyni/IPSD-EDA/blob/main/Foto/Screenshot%202024-10-02%20at%2016.06.22.png)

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
![Medical Students Dataset](https://github.com/asyzyni/IPSD-EDA/blob/main/Foto/Screenshot%202024-10-02%20at%2016.06.22.png)


### Basic Information About Dataset ### 
**1. Ukuran Data** 
```
df.shape
```

**output :**
```
(200000, 13)
```

**2. Informasi Dataset**
```
df.info()
```




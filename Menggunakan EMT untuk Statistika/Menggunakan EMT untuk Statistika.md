# **Menggunakan EMT untuk Statistika**

**Fawwaz Dhiya'ulhaq**

NIM: 25030630077

Yogyakarta

4 Desember

---

## Daftar Isi

1. [Pendahuluan dan Petunjuk Kegiatan](#1-pendahuluan-dan-petunjuk-kegiatan)
2. [Statistika Deskriptif dan Ukuran Pemusatan serta Penyebaran](#2-statistika-deskriptif-dan-ukuran-pemusatan-serta-penyebaran)
   * [2.1 Ukuran Pemusatan Data (Mean, Median, Kuartil)](#21-ukuran-pemusatan-data-mean-median-kuartil)
   * [2.2 Pengurutan Data, Frekuensi, dan Tabel Kontingensi](#22-pengurutan-data-frekuensi-dan-tabel-kontingensi)
3. [Visualisasi Data Statistika](#3-visualisasi-data-statistika)
   * [3.1 Diagram Batang, Histogram, dan Poligon Frekuensi](#31-diagram-batang-histogram-dan-poligon-frekuensi)
   * [3.2 Diagram Kotak-Garis (Boxplot) dan Perbandingan Kelompok Data](#32-diagram-kotak-garis-boxplot-dan-perbandingan-kelompok-data)
4. [Distribusi Peluang Diskrit dan Kontinu](#4-distribusi-peluang-diskrit-dan-kontinu)
   * [4.1 Distribusi Binomial dan Distribusi Poisson](#41-distribusi-binomial-dan-distribusi-poisson)
   * [4.2 Distribusi Normal, Distribusi-t, Chi-Kuadrat, dan Distribusi-F](#42-distribusi-normal-distribusi-t-chi-kuadrat-dan-distribusi-f)
5. [Simulasi Monte Carlo dan Teorema Limit Pusat](#5-simulasi-monte-carlo-dan-teorema-limit-pusat)
6. [Statistika Inferensial: Selang Kepercayaan dan Uji Hipotesis](#6-statistika-inferensial-selang-kepercayaan-dan-uji-hipotesis)
   * [6.1 Estimasi Selang Kepercayaan Rata-Rata dan Proporsi](#61-estimasi-selang-kepercayaan-rata-rata-dan-proporsi)
   * [6.2 Uji-t Satu Sampel, Dua Sampel, dan Uji Chi-Kuadrat](#62-uji-t-satu-sampel-dua-sampel-dan-uji-chi-kuadrat)
7. [Analisis Korelasi dan Regresi Linear](#7-analisis-korelasi-dan-regresi-linear)
   * [7.1 Diagram Pencar, Koefisien Korelasi Pearson, dan Regresi Linear Sederhana](#71-diagram-pencar-koefisien-korelasi-pearson-dan-regresi-linear-sederhana)
   * [7.2 Regresi Polinomial dan Analisis Residu](#72-regresi-polinomial-dan-analisis-residu)
8. [Daftar Pustaka](#8-daftar-pustaka)

---

## 1. Pendahuluan dan Petunjuk Kegiatan

Pada notebook ini dipelajari penggunaan Euler Math Toolbox (EMT) untuk melakukan berbagai perhitungan dan visualisasi dalam bidang Statistika, meliputi statistika deskriptif, pengelompokan data dan distribusi frekuensi, visualisasi grafik statistik (diagram batang, histogram, diagram kotak-garis/*boxplot*, diagram pencar/*scatter plot*), distribusi peluang diskrit dan kontinu, uji hipotesis statistik, selang kepercayaan, serta analisis regresi dan korelasi.

Kegiatan yang dilakukan pada notebook ini mencakup:

1. Membaca secara cermat materi pengantar dan sintaks perintah EMT untuk komputasi statistika deskriptif maupun inferensial.
2. Mengeksekusi setiap baris perintah EMT serta mengamati hasil perhitungan numerik dan grafik statistik yang tersimpan pada folder `img/`.
3. Menyisipkan dan memodifikasi baris perintah untuk menyelesaikan latihan soal analisis data statistika.

## 2. Statistika Deskriptif dan Ukuran Pemusatan serta Penyebaran

### 2.1 Ukuran Pemusatan Data (Mean, Median, Kuartil)

Di EMT, sekumpulan data pengamatan disimpan dalam bentuk vektor baris. Ukuran pemusatan dan penyebaran dasar dihitung menggunakan fungsi `mean()`, `median()`, `dev()` (simpangan baku sampel), `sdev()` (simpangan baku populasi), `var()`, `min()`, `max()`, dan `quartiles()`.

```
>x=[12, 15, 14, 10, 18, 20, 15, 16, 14, 19, 22, 17];
>mean(x), median(x), dev(x)
```

![statistika_001](img/statistika_001.png)
![statistika_002](img/statistika_002.png)

```
>quartiles(x)
>iqr:=quartiles(x)[4]-quartiles(x)[2]
```

![statistika_003](img/statistika_003.png)
![statistika_004](img/statistika_004.png)

### 2.2 Pengurutan Data, Frekuensi, dan Tabel Kontingensi

Fungsi `sort(x)` mengurutkan data dari terkecil ke terbesar, sedangkan `getfrequencies(x, v)` menghitung frekuensi kemunculan data pada selang kelas yang ditentukan oleh vektor batas `v`:

```
>xs=sort(x)
>v=10:3:25;
>f=getfrequencies(x,v)
```

![statistika_005](img/statistika_005.png)
![statistika_006](img/statistika_006.png)

```
>n=cols(x);
>rf=f/n
>cf=cumsum(f)
```

![statistika_007](img/statistika_007.png)
![statistika_008](img/statistika_008.png)

## 3. Visualisasi Data Statistika

### 3.1 Diagram Batang, Histogram, dan Poligon Frekuensi

Visualisasi distribusi frekuensi di EMT dilakukan dengan fungsi `histogram()`, `columnsplot()`, dan `plot2d()`:

```
>x=normal(1,500)*15+100;
>plot2d(x,>histogram,bin=15,fillcolor=gray);
```

![statistika_009](img/statistika_009.png)
![statistika_010](img/statistika_010.png)
![statistika_011](img/statistika_011.png)

```
>y=[25, 40, 32, 55, 48, 30];
>columnsplot(y,["Jan","Feb","Mar","Apr","Mei","Jun"],fillcolor=gray);
```

![statistika_012](img/statistika_012.png)
![statistika_013](img/statistika_013.png)
![statistika_014](img/statistika_014.png)

### 3.2 Diagram Kotak-Garis (Boxplot) dan Perbandingan Kelompok Data

Diagram kotak-garis (`boxplot()`) menampilkan nilai minimum, kuartil bawah ($Q_1$), median ($Q_2$), kuartil atas ($Q_3$), nilai maksimum, serta pencilan (*outliers*) dari satu atau beberapa kelompok sampel secara berdampingan:

```
>A=normal(1,80)*10+70;
>B=normal(1,80)*14+75;
>C=normal(1,80)*8+68;
>boxplot([A;B;C],["Kelas A","Kelas B","Kelas C"]);
```

![statistika_015](img/statistika_015.png)
![statistika_016](img/statistika_016.png)
![statistika_017](img/statistika_017.png)
![statistika_018](img/statistika_018.png)

```
>D=exprand(1,100)*20+50;
>boxplot(D,"Distribusi Eksponensial");
```

![statistika_019](img/statistika_019.png)
![statistika_020](img/statistika_020.png)

## 4. Distribusi Peluang Diskrit dan Kontinu

### 4.1 Distribusi Binomial dan Distribusi Poisson

Di EMT, fungsi peluang dan kumulatif untuk distribusi diskrit tersedia melalui `bin(n,k)`, `bindis(k,n,p)`, `invbindis()`, serta distribusi Poisson:

```
>n=20; p=0.35; k=0:n;
>P=bin(n,k)*p^k*(1-p)^(n-k);
>columnsplot(P,string(k),fillcolor=gray);
```

![statistika_021](img/statistika_021.png)
![statistika_022](img/statistika_022.png)
![statistika_023](img/statistika_023.png)

```
>lambda=4.5; k=0:15;
>P_pois=exp(-lambda)*lambda^k/k!;
>columnsplot(P_pois,string(k),fillcolor=gray);
```

![statistika_024](img/statistika_024.png)
![statistika_025](img/statistika_025.png)

### 4.2 Distribusi Normal, Distribusi-t, Chi-Kuadrat, dan Distribusi-F

Untuk distribusi kontinu, fungsi kepadatan peluang (PDF) dan fungsi distribusi kumulatif (CDF) dihitung menggunakan `normaldis()`, `qnormal()`, `invnormaldis()`, `tdis()`, `invtdis()`, `chidis()`, `invchidis()`, `fdis()`, dan `invfdis()`:

```
>plot2d("qnormal(x,0,1)",-4,4,color=black,thickness=2);
>x=linspace(-1.96,1.96,200);
>plot2d(x,qnormal(x,0,1),>filled,fillcolor=gray,>add);
```

![statistika_026](img/statistika_026.png)
![statistika_027](img/statistika_027.png)
![statistika_028](img/statistika_028.png)

```
>normaldis(1.96,0,1) - normaldis(-1.96,0,1)
>invnormaldis(0.975,0,1)
```

![statistika_029](img/statistika_029.png)
![statistika_030](img/statistika_030.png)

```
>plot2d(["qnormal(x,0,1)","qtdis(x,3)","qtdis(x,10)"],-4,4,color=[black,gray,black]);
```

![statistika_031](img/statistika_031.png)
![statistika_032](img/statistika_032.png)
![statistika_033](img/statistika_033.png)

```
>plot2d(["qchidis(x,3)","qchidis(x,6)","qchidis(x,10)"],0,25,color=[black,gray,black]);
```

![statistika_034](img/statistika_034.png)
![statistika_035](img/statistika_035.png)

## 5. Simulasi Monte Carlo dan Teorema Limit Pusat

Teorema Limit Pusat menyatakan bahwa distribusi rata-rata sampel $\bar{X}$ dari $n$ peubah acak bebas berdistribusi identik akan mendekati distribusi normal seiring bertambahnya ukuran sampel $n$:

```
>M=mean(random(5000,30));
>plot2d(M,>histogram,bin=20,fillcolor=gray);
>m=mean(M); s=dev(M);
>plot2d("qnormal(x,m,s)",0.2,0.8,color=black,thickness=2,>add);
```

![statistika_036](img/statistika_036.png)
![statistika_037](img/statistika_037.png)
![statistika_038](img/statistika_038.png)
![statistika_039](img/statistika_039.png)

```
>N=10000; x=random(1,N); y=random(1,N);
>pi_est=4*sum(x^2+y^2<=1)/N
```

![statistika_040](img/statistika_040.png)
![statistika_041](img/statistika_041.png)

## 6. Statistika Inferensial: Selang Kepercayaan dan Uji Hipotesis

### 6.1 Estimasi Selang Kepercayaan Rata-Rata dan Proporsi

Perhitungan selang kepercayaan $(1-\alpha)100\%$ untuk rata-rata populasi menggunakan distribusi-$t$ maupun distribusi normal baku:

```
>data=[52.1, 49.8, 51.3, 53.0, 50.4, 48.9, 52.5, 51.8, 50.9, 51.2];
>n=cols(data); xbar=mean(data); s=dev(data);
>alpha=0.05; tcrit=invtdis(1-alpha/2, n-1);
>[xbar - tcrit*s/sqrt(n), xbar + tcrit*s/sqrt(n)]
```

![statistika_042](img/statistika_042.png)
![statistika_043](img/statistika_043.png)
![statistika_044](img/statistika_044.png)

### 6.2 Uji-t Satu Sampel, Dua Sampel, dan Uji Chi-Kuadrat

Pengujian hipotesis statistik di EMT dilakukan dengan `ttest()`, `ttest2()`, dan `chitest()`:

```
>ttest(data, 50)
```

![statistika_045](img/statistika_045.png)
![statistika_046](img/statistika_046.png)

```
>s1=[78, 82, 85, 79, 88, 91, 84, 80];
>s2=[72, 75, 70, 74, 77, 73, 76, 71];
>ttest2(s1, s2)
```

![statistika_047](img/statistika_047.png)
![statistika_048](img/statistika_048.png)

```
>obs=[48, 32, 20]; exp=[50, 30, 20];
>chi2=sum((obs-exp)^2/exp)
>1 - chidis(chi2, 2)
```

![statistika_049](img/statistika_049.png)
![statistika_050](img/statistika_050.png)

## 7. Analisis Korelasi dan Regresi Linear

### 7.1 Diagram Pencar, Koefisien Korelasi Pearson, dan Regresi Linear Sederhana

Pencocokan model regresi linear $y = a + bx$ menggunakan metode kuadrat terkecil di EMT dilakukan dengan fungsi `polyfit(x, y, 1)` dan evaluasi kurvanya menggunakan `polyval()`:

```
>x=[1, 2, 3, 4, 5, 6, 7, 8, 9, 10];
>y=[2.3, 4.1, 5.8, 8.2, 9.9, 12.1, 13.8, 16.2, 18.0, 20.1];
>p=polyfit(x,y,1)
>plot2d(x,y,>points,style="o",color=black);
>t=linspace(0,11,100);
>plot2d(t,polyval(p,t),color=gray,thickness=2,>add);
```

![statistika_051](img/statistika_051.png)
![statistika_052](img/statistika_052.png)
![statistika_053](img/statistika_053.png)
![statistika_054](img/statistika_054.png)

```
>r=((x-mean(x)).(y-mean(y))') / sqrt(sum((x-mean(x))^2)*sum((y-mean(y))^2))
>R2=r^2
```

![statistika_055](img/statistika_055.png)
![statistika_056](img/statistika_056.png)

### 7.2 Regresi Polinomial dan Analisis Residu

Pencocokan kurva regresi polinomial berderajat lebih tinggi dan pemeriksaan residu model:

```
>xq=linspace(0,10,25);
>yq=1.5*xq^2 - 4*xq + 3 + normal(1,25)*4;
>pq=polyfit(xq,yq,2)
>plot2d(xq,yq,>points,style="o",color=black);
>plot2d(t,polyval(pq,t),color=gray,thickness=2,>add);
```

![statistika_057](img/statistika_057.png)
![statistika_058](img/statistika_058.png)
![statistika_059](img/statistika_059.png)

```
>res=yq - polyval(pq,xq);
>plot2d(xq,res,>points,style="o",color=black);
>plot2d([0,10],[0,0],color=gray,style="--",>add);
```

![statistika_060](img/statistika_060.png)
![statistika_061](img/statistika_061.png)
![statistika_062](img/statistika_062.png)

## 8. Daftar Pustaka

* Grothmann, R. (2024). *Euler Math Toolbox (EMT) Documentation and Tutorials: Statistics and Probability with Euler*. Tersedia di: <https://euler.rene-grothmann.de/>
* Maxima Developers. (2023). *Maxima, a Computer Algebra System: distrib Package Reference*. Tersedia di: <https://maxima.sourceforge.io/>
* Walpole, R. E., Myers, R. H., Myers, S. L., & Ye, K. *Probability & Statistics for Engineers & Scientists*. Pearson.
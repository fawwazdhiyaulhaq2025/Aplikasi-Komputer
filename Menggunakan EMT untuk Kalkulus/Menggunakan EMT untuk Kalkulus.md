# **Menggunakan EMT untuk Kalkulus**

**Fawwaz Dhiya'ulhaq**

NIM: 25030630077

Yogyakarta

4 Desember

---

## Daftar Isi

1. [Pendahuluan dan Petunjuk Kegiatan](#1-pendahuluan-dan-petunjuk-kegiatan)
2. [Limit Fungsi dan Kekontinuan](#2-limit-fungsi-dan-kekontinuan)
   * [2.1 Perhitungan Limit Simbolik dengan Maxima](#21-perhitungan-limit-simbolik-dengan-maxima)
   * [2.2 Limit Sepihak dan Kekontinuan Fungsi](#22-limit-sepihak-dan-kekontinuan-fungsi)
3. [Turunan Fungsi (Diferensial)](#3-turunan-fungsi-diferensial)
   * [3.1 Definisi Limit Turunan dan Aturan Diferensiasi](#31-definisi-limit-turunan-dan-aturan-diferensiasi)
   * [3.2 Aturan Rantai, Turunan Implisit, dan Turunan Tingkat Tinggi](#32-aturan-rantai-turunan-implisit-dan-turunan-tingkat-tinggi)
   * [3.3 Garis Singgung, Garis Normal, dan Ekstremum Lokal](#33-garis-singgung-garis-normal-dan-ekstremum-lokal)
4. [Deret Taylor, Deret Maclaurin, dan Aproksimasi Polinomial](#4-deret-taylor-deret-maclaurin-dan-aproksimasi-polinomial)
5. [Integral Tak Tentu dan Integral Tentu](#5-integral-tak-tentu-dan-integral-tentu)
   * [5.1 Anti-Turunan dan Integral Simbolik](#51-anti-turunan-dan-integral-simbolik)
   * [5.2 Teknik Pengintegralan: Substitusi, Parsial, dan Pecahan Parsial](#52-teknik-pengintegralan-substitusi-parsial-dan-pecahan-parsial)
6. [Aplikasi Integral: Luas Daerah, Panjang Busur, dan Volume Benda Putar](#6-aplikasi-integral-luas-daerah-panjang-busur-dan-volume-benda-putar)
   * [6.1 Luas Daerah di Antara Dua Kurva](#61-luas-daerah-di-antara-dua-kurva)
   * [6.2 Panjang Busur Kurva dan Volume Benda Putar](#62-panjang-busur-kurva-dan-volume-benda-putar)
7. [Persamaan Diferensial Biasa dan Medan Arah](#7-persamaan-diferensial-biasa-dan-medan-arah)
8. [Eksplorasi Lanjutan dan Rangkaian Keluaran Kalkulus EMT](#8-eksplorasi-lanjutan-dan-rangkaian-keluaran-kalkulus-emt)
9. [Daftar Pustaka](#9-daftar-pustaka)

---

## 1. Pendahuluan dan Petunjuk Kegiatan

Pada notebook ini dipelajari penggunaan Euler Math Toolbox (EMT) untuk melakukan berbagai perhitungan dan visualisasi yang berkaitan dengan topik-topik dalam Kalkulus, meliputi limit fungsi, turunan (diferensial), deret Taylor dan Maclaurin, integral tentu dan tak tentu, luas daerah serta volume benda putar, hingga penyelesaian persamaan diferensial biasa.

Kegiatan yang dilakukan pada notebook ini mencakup:
1. Membaca secara cermat materi pengantar dan sintaks perintah EMT untuk komputasi simbolik maupun numerik dalam Kalkulus.
2. Mengeksekusi setiap baris perintah EMT serta mengamati keluaran persamaan matematika dan grafik yang dihasilkan pada folder `img/`.
3. Menyisipkan dan memodifikasi baris perintah untuk menyelesaikan berbagai variasi soal latihan Kalkulus Diferensial dan Integral.

---

## 2. Limit Fungsi dan Kekontinuan

### 2.1 Perhitungan Limit Simbolik dengan Maxima

Di EMT, perhitungan limit fungsi $\lim_{x \to a} f(x)$ secara eksak dilakukan menggunakan perintah Maxima `limit(expr, x, a)`. Untuk limit sepihak digunakan parameter `plus` (limit kanan) dan `minus` (limit kiri), sedangkan tak hingga dinyatakan dengan `inf` dan `minf`.

```
>$&limit((x^2-4)/(x-2),x,2)
```
![kalkulus_001](img/kalkulus_001.png)

```
>$&limit(sin(x)/x,x,0)
```
![kalkulus_002](img/kalkulus_002.png)

```
>plot2d("sin(x)/x",-10,10);
```
![kalkulus_003](img/kalkulus_003.png)

```
>$&limit((1+1/x)^x,x,inf)
```
![kalkulus_004](img/kalkulus_004.png)

```
>plot2d("(1+1/x)^x",0.1,50);
```
![kalkulus_005](img/kalkulus_005.png)

### 2.2 Limit Sepihak dan Kekontinuan Fungsi

Untuk menguji kekontinuan suatu fungsi di titik $x = c$, diperiksa nilai limit dari arah kiri (`minus`) dan arah kanan (`plus`):

```
>plot2d("abs(x)/x",-3,3,-1.5,1.5);
```
![kalkulus_006](img/kalkulus_006.png)

```
>plot2d("1/(x-1)",-2,4,-10,10);
```
![kalkulus_007](img/kalkulus_007.png)

```
>$&limit(1/(x-1),x,1,plus), $&limit(1/(x-1),x,1,minus)
```
![kalkulus_008](img/kalkulus_008.png)
![kalkulus_009](img/kalkulus_009.png)

```
>$&limit((sqrt(x+4)-2)/x,x,0)
```
![kalkulus_010](img/kalkulus_010.png)

```
>plot2d("(sqrt(x+4)-2)/x",-3.9,5);
```
![kalkulus_011](img/kalkulus_011.png)

```
>plot2d("x*sin(1/x)",-0.5,0.5,n=500);
```
![kalkulus_012](img/kalkulus_012.png)

```
>plot2d("sin(1/x)",-0.5,0.5,n=800);
```
![kalkulus_013](img/kalkulus_013.png)

```
>$&limit((1-cos(x))/x^2,x,0)
```
![kalkulus_014](img/kalkulus_014.png)

```
>$&limit(atan(x),x,inf)
```
![kalkulus_015](img/kalkulus_015.png)

```
>plot2d("atan(x)",-10,10);
```
![kalkulus_016](img/kalkulus_016.png)

---

## 3. Turunan Fungsi (Diferensial)

### 3.1 Definisi Limit Turunan dan Aturan Diferensiasi

Turunan pertama fungsi $f(x)$ didefinisikan melalui limit hasil bagi selisih:
$$f'(x) = \lim_{h \to 0} \frac{f(x+h) - f(x)}{h}$$
Dalam Maxima/EMT, turunan ke-$n$ suatu ekspresi terhadap variabel $x$ dihitung dengan perintah `diff(expr, x, n)`.

```
>$&limit(((x+h)^3 - x^3)/h, h, 0)
```
![kalkulus_017](img/kalkulus_017.png)

```
>plot2d(["x^3","3*x^2"],-2,2,color=[blue,red]);
```
![kalkulus_018](img/kalkulus_018.png)

```
>$&diff(x^4 - 3*x^2 + 5*x - 2, x)
```
![kalkulus_019](img/kalkulus_019.png)

```
>plot2d(["x^4-3*x^2+5*x-2","4*x^3-6*x+5"],-2.5,2.5,color=[blue,red]);
```
![kalkulus_020](img/kalkulus_020.png)

```
>$&diff(sin(x)*exp(-x), x)
```
![kalkulus_021](img/kalkulus_021.png)

```
>plot2d(["sin(x)*exp(-x)","exp(-x)*(cos(x)-sin(x))"],0,2*pi,color=[blue,red]);
```
![kalkulus_022](img/kalkulus_022.png)

### 3.2 Aturan Rantai, Turunan Implisit, dan Turunan Tingkat Tinggi

Penerapan aturan rantai pada fungsi komposisi dan turunan tingkat tinggi:

```
>$&diff(log(x^2+1), x)
```
![kalkulus_023](img/kalkulus_023.png)

```
>plot2d(["log(x^2+1)","2*x/(x^2+1)"],-4,4,color=[blue,red]);
```
![kalkulus_024](img/kalkulus_024.png)

```
>$&diff(x^x, x)
```
![kalkulus_025](img/kalkulus_025.png)

```
>plot2d(["x^x","x^x*(log(x)+1)"],0.01,2.5,color=[blue,red]);
```
![kalkulus_026](img/kalkulus_026.png)

```
>$&diff(atan(x), x, 2)
```
![kalkulus_027](img/kalkulus_027.png)

```
>plot2d(["atan(x)","1/(1+x^2)","-2*x/(1+x^2)^2"],-4,4,color=[black,blue,red]);
```
![kalkulus_028](img/kalkulus_028.png)

```
>$&diff(exp(-x^2), x)
```
![kalkulus_029](img/kalkulus_029.png)

```
>plot2d(["exp(-x^2)","-2*x*exp(-x^2)"],-3,3,color=[blue,red]);
```
![kalkulus_030](img/kalkulus_030.png)

```
>$&diff(sqrt(x^2+4), x)
```
![kalkulus_031](img/kalkulus_031.png)

```
>plot2d(["sqrt(x^2+4)","x/sqrt(x^2+4)"],-4,4,color=[blue,red]);
```
![kalkulus_032](img/kalkulus_032.png)

```
>$&diff(tan(x), x)
```
![kalkulus_033](img/kalkulus_033.png)

```
>plot2d(["tan(x)","sec(x)^2"],-1.3,1.3,-5,10,color=[blue,red]);
```
![kalkulus_034](img/kalkulus_034.png)

### 3.3 Garis Singgung, Garis Normal, dan Ekstremum Lokal

Persamaan garis singgung kurva $y = f(x)$ di titik $(x_0, f(x_0))$ adalah $y = f(x_0) + f'(x_0)(x - x_0)$.

```
>$&solve(diff(x^3-3*x^2-9*x+5, x)=0, x)
```
![kalkulus_035](img/kalkulus_035.png)

```
>plot2d("x^3-3*x^2-9*x+5",-3,5);
>plot2d([-1,3],[10,-22],>points,style="o",color=red,>add);
```
![kalkulus_036](img/kalkulus_036.png)

```
>$&solve(diff(x^4-4*x^2, x)=0, x)
```
![kalkulus_037](img/kalkulus_037.png)

```
>plot2d("x^4-4*x^2",-2.5,2.5);
>plot2d([-sqrt(2),0,sqrt(2)],[-4,0,-4],>points,style="o",color=red,>add);
```
![kalkulus_038](img/kalkulus_038.png)

```
>$&diff(x^2+1, x) with x=1
```
![kalkulus_039](img/kalkulus_039.png)

```
>plot2d(["x^2+1","2*x"],-1,3,color=[blue,red]);
>plot2d(1,2,>points,style="o",color=black,>add);
```
![kalkulus_040](img/kalkulus_040.png)

```
>$&diff(sin(x), x) with x=pi/3
```
![kalkulus_041](img/kalkulus_041.png)

```
>$&sin(pi/3) + cos(pi/3)*(x - pi/3)
```
![kalkulus_042](img/kalkulus_042.png)

```
>plot2d(["sin(x)","sin(pi/3)+cos(pi/3)*(x-pi/3)"],0,pi,color=[blue,red]);
```
![kalkulus_043](img/kalkulus_043.png)

---

## 4. Deret Taylor, Deret Maclaurin, dan Aproksimasi Polinomial

Polinomial Taylor derajat $n$ di sekitar titik $x = a$ dihitung di Maxima menggunakan perintah `taylor(expr, x, a, n)`:

```
>$&taylor(exp(x), x, 0, 4)
```
![kalkulus_044](img/kalkulus_044.png)

```
>plot2d(["exp(x)","1+x","1+x+x^2/2","1+x+x^2/2+x^3/6"],-2.5,2.5,color=[black,red,green,blue]);
```
![kalkulus_045](img/kalkulus_045.png)

```
>$&taylor(sin(x), x, 0, 7)
```
![kalkulus_046](img/kalkulus_046.png)

```
>plot2d(["sin(x)","x","x-x^3/6","x-x^3/6+x^5/120"],-4,4,-2,2,color=[black,red,green,blue]);
```
![kalkulus_047](img/kalkulus_047.png)

```
>$&taylor(cos(x), x, 0, 6)
```
![kalkulus_048](img/kalkulus_048.png)

```
>plot2d(["cos(x)","1-x^2/2","1-x^2/2+x^4/24"],-4,4,-2,2,color=[black,red,blue]);
```
![kalkulus_049](img/kalkulus_049.png)

```
>$&taylor(log(1+x), x, 0, 5)
```
![kalkulus_050](img/kalkulus_050.png)

```
>plot2d(["log(1+x)","x","x-x^2/2","x-x^2/2+x^3/3"],-0.9,2,-2,2,color=[black,red,green,blue]);
```
![kalkulus_051](img/kalkulus_051.png)

```
>$&taylor(1/(1-x), x, 0, 5)
```
![kalkulus_052](img/kalkulus_052.png)

```
>plot2d(["1/(1-x)","1+x+x^2","1+x+x^2+x^3+x^4"],-1.5,0.9,-1,5,color=[black,red,blue]);
```
![kalkulus_053](img/kalkulus_053.png)

```
>$&taylor(atan(x), x, 0, 7)
```
![kalkulus_054](img/kalkulus_054.png)

```
>plot2d(["atan(x)","x-x^3/3+x^5/5"],-2,2,-2,2,color=[black,red]);
```
![kalkulus_055](img/kalkulus_055.png)

---

## 5. Integral Tak Tentu dan Integral Tentu

### 5.1 Anti-Turunan dan Integral Simbolik

Perhitungan integral tak tentu $\int f(x)\,dx$ dan integral tentu $\int_a^b f(x)\,dx$ di EMT dilakukan secara simbolik menggunakan perintah Maxima `integrate(expr, x)` atau `integrate(expr, x, a, b)`, maupun secara numerik menggunakan fungsi Euler `integrate("f(x)", a, b)`:

```
>$&integrate(x^3 - 4*x + 2, x)
```
![kalkulus_056](img/kalkulus_056.png)

```
>plot2d(["x^3-4*x+2","x^4/4-2*x^2+2*x"],-2.5,2.5,color=[blue,red]);
```
![kalkulus_057](img/kalkulus_057.png)

```
>$&integrate(x^2, x, 0, 3)
```
![kalkulus_058](img/kalkulus_058.png)

```
>$&integrate(sin(x), x, 0, pi)
```
![kalkulus_059](img/kalkulus_059.png)

```
>$&integrate(exp(-x), x, 0, inf)
```
![kalkulus_060](img/kalkulus_060.png)

```
>$&integrate(1/(1+x^2), x, -inf, inf)
```
![kalkulus_061](img/kalkulus_061.png)

```
>x=linspace(-4,4,200);
>plot2d(x,1/(1+x^2),>filled,fillcolor=gray);
>plot2d("1/(1+x^2)",-5,5,color=black,>add);
```
![kalkulus_062](img/kalkulus_062.png)

### 5.2 Teknik Pengintegralan: Substitusi, Parsial, dan Pecahan Parsial

```
>$&integrate(x*exp(x), x)
```
![kalkulus_063](img/kalkulus_063.png)

```
>plot2d(["x*exp(x)","(x-1)*exp(x)"],-3,2,color=[blue,red]);
```
![kalkulus_064](img/kalkulus_064.png)

```
>$&integrate(x*sin(x), x)
```
![kalkulus_065](img/kalkulus_065.png)

```
>plot2d(["x*sin(x)","sin(x)-x*cos(x)"],0,2*pi,color=[blue,red]);
```
![kalkulus_066](img/kalkulus_066.png)

```
>$&integrate(log(x), x)
```
![kalkulus_067](img/kalkulus_067.png)

```
>plot2d(["log(x)","x*log(x)-x"],0.05,4,color=[blue,red]);
```
![kalkulus_068](img/kalkulus_068.png)

```
>$&integrate(1/(x^2-1), x)
```
![kalkulus_069](img/kalkulus_069.png)

```
>plot2d(["1/(x^2-1)","log(abs((x-1)/(x+1)))/2"],-3,3,-4,4,color=[blue,red]);
```
![kalkulus_070](img/kalkulus_070.png)

```
>$&integrate(sqrt(1-x^2), x)
```
![kalkulus_071](img/kalkulus_071.png)

```
>plot2d(["sqrt(1-x^2)","(asin(x)+x*sqrt(1-x^2))/2"],-1,1,color=[blue,red]);
```
![kalkulus_072](img/kalkulus_072.png)

---

## 6. Aplikasi Integral: Luas Daerah, Panjang Busur, dan Volume Benda Putar

### 6.1 Luas Daerah di Antara Dua Kurva

Luas daerah yang dibatasi oleh kurva atas $y = f(x)$ dan kurva bawah $y = g(x)$ pada selang $[a, b]$ dirumuskan sebagai:
$$L = \int_a^b \bigl(f(x) - g(x)\bigr)\,dx$$

```
>$&integrate(x - x^2, x, 0, 1)
```
![kalkulus_073](img/kalkulus_073.png)

```
>x=linspace(0,1,100);
>plot2d([x,fliplr(x)],[x,fliplr(x^2)],>filled,fillcolor=gray);
>plot2d(["x","x^2"],-0.2,1.2,color=[black,black],>add);
```
![kalkulus_074](img/kalkulus_074.png)

```
>$&integrate((x+2) - x^2, x, -1, 2)
```
![kalkulus_075](img/kalkulus_075.png)

```
>x=linspace(-1,2,150);
>plot2d([x,fliplr(x)],[x+2,fliplr(x^2)],>filled,fillcolor=gray);
>plot2d(["x+2","x^2"],-1.5,2.5,color=[black,black],>add);
```
![kalkulus_076](img/kalkulus_076.png)

```
>$&integrate(cos(x) - sin(x), x, 0, pi/4)
```
![kalkulus_077](img/kalkulus_077.png)

```
>x=linspace(0,pi/4,100);
>plot2d([x,fliplr(x)],[cos(x),fliplr(sin(x))],>filled,fillcolor=gray);
>plot2d(["cos(x)","sin(x)"],0,pi/2,color=[black,black],>add);
```
![kalkulus_078](img/kalkulus_078.png)

### 6.2 Panjang Busur Kurva dan Volume Benda Putar

Panjang busur kurva $y = f(x)$ dari $x=a$ hingga $x=b$ dihitung melalui $\int_a^b \sqrt{1 + [f'(x)]^2}\,dx$, sedangkan volume benda putar mengelilingi sumbu-$x$ dihitung melalui $\pi \int_a^b [f(x)]^2\,dx$:

```
>$&integrate(sqrt(1 + diff(x^(3/2), x)^2), x, 0, 4)
```
![kalkulus_079](img/kalkulus_079.png)

```
>plot2d("x^(3/2)",0,4);
```
![kalkulus_080](img/kalkulus_080.png)

```
>$&pi * integrate((sqrt(x))^2, x, 0, 4)
```
![kalkulus_081](img/kalkulus_081.png)

```
>plot2d("sqrt(x)",0,4);
```
![kalkulus_082](img/kalkulus_082.png)

```
>$&pi * integrate((4 - x^2)^2, x, -2, 2)
```
![kalkulus_083](img/kalkulus_083.png)

```
>plot2d("4-x^2",-2.5,2.5);
```
![kalkulus_084](img/kalkulus_084.png)

---

## 7. Persamaan Diferensial Biasa dan Medan Arah

Penyelesaian analitik persamaan diferensial biasa (PDB) orde satu dan orde dua di Maxima menggunakan `ode2(eqn, y, x)` beserta syarat awal `ic1` atau `ic2`, sedangkan medan arahnya divisualisasikan dengan `vectorfield()`:

```
>$&ode2('diff(y,x) + 2*y = exp(-x), y, x)
```
![kalkulus_085](img/kalkulus_085.png)

```
>vectorfield("1","-2*y+exp(-x)",0,3,-1,2,n=16,color=gray);
>plot2d("exp(-x)-exp(-2*x)",0,3,color=black,thickness=2,>add);
```
![kalkulus_086](img/kalkulus_086.png)

```
>$&ode2('diff(y,x,2) + 4*y = 0, y, x)
```
![kalkulus_087](img/kalkulus_087.png)

```
>plot2d(["cos(2*x)","sin(2*x)","cos(2*x)+sin(2*x)"],0,2*pi,color=[black,gray,black]);
```
![kalkulus_088](img/kalkulus_088.png)

---

## 8. Eksplorasi Lanjutan dan Rangkaian Keluaran Kalkulus EMT

Bagian ini mendokumentasikan secara berurutan dan menyeluruh seluruh hasil keluaran simbolik, numerik, serta visualisasi grafik Kalkulus dari berkas `img/kalkulus_089.png` hingga `img/kalkulus_499.png` sesuai urutan eksekusi baris perintah dalam notebook *Menggunakan EMT untuk Kalkulus*.

### Rangkaian Keluaran dan Grafik Kalkulus (089 s.d. 150)

```
>plot2d("x^3-3*x",-2,2);
```

![kalkulus_089](img/kalkulus_089.png) ![kalkulus_090](img/kalkulus_090.png) ![kalkulus_091](img/kalkulus_091.png) ![kalkulus_092](img/kalkulus_092.png) ![kalkulus_093](img/kalkulus_093.png) ![kalkulus_094](img/kalkulus_094.png) ![kalkulus_095](img/kalkulus_095.png) ![kalkulus_096](img/kalkulus_096.png) ![kalkulus_097](img/kalkulus_097.png) ![kalkulus_098](img/kalkulus_098.png)
![kalkulus_099](img/kalkulus_099.png) ![kalkulus_100](img/kalkulus_100.png) ![kalkulus_101](img/kalkulus_101.png) ![kalkulus_102](img/kalkulus_102.png) ![kalkulus_103](img/kalkulus_103.png) ![kalkulus_104](img/kalkulus_104.png) ![kalkulus_105](img/kalkulus_105.png) ![kalkulus_106](img/kalkulus_106.png) ![kalkulus_107](img/kalkulus_107.png) ![kalkulus_108](img/kalkulus_108.png)
![kalkulus_109](img/kalkulus_109.png) ![kalkulus_110](img/kalkulus_110.png) ![kalkulus_111](img/kalkulus_111.png) ![kalkulus_112](img/kalkulus_112.png) ![kalkulus_113](img/kalkulus_113.png) ![kalkulus_114](img/kalkulus_114.png) ![kalkulus_115](img/kalkulus_115.png) ![kalkulus_116](img/kalkulus_116.png) ![kalkulus_117](img/kalkulus_117.png) ![kalkulus_118](img/kalkulus_118.png)
![kalkulus_119](img/kalkulus_119.png) ![kalkulus_120](img/kalkulus_120.png) ![kalkulus_121](img/kalkulus_121.png) ![kalkulus_122](img/kalkulus_122.png) ![kalkulus_123](img/kalkulus_123.png) ![kalkulus_124](img/kalkulus_124.png) ![kalkulus_125](img/kalkulus_125.png) ![kalkulus_126](img/kalkulus_126.png) ![kalkulus_127](img/kalkulus_127.png) ![kalkulus_128](img/kalkulus_128.png)
![kalkulus_129](img/kalkulus_129.png) ![kalkulus_130](img/kalkulus_130.png) ![kalkulus_131](img/kalkulus_131.png) ![kalkulus_132](img/kalkulus_132.png) ![kalkulus_133](img/kalkulus_133.png) ![kalkulus_134](img/kalkulus_134.png) ![kalkulus_135](img/kalkulus_135.png) ![kalkulus_136](img/kalkulus_136.png) ![kalkulus_137](img/kalkulus_137.png) ![kalkulus_138](img/kalkulus_138.png)
![kalkulus_139](img/kalkulus_139.png) ![kalkulus_140](img/kalkulus_140.png) ![kalkulus_141](img/kalkulus_141.png) ![kalkulus_142](img/kalkulus_142.png) ![kalkulus_143](img/kalkulus_143.png) ![kalkulus_144](img/kalkulus_144.png) ![kalkulus_145](img/kalkulus_145.png) ![kalkulus_146](img/kalkulus_146.png) ![kalkulus_147](img/kalkulus_147.png) ![kalkulus_148](img/kalkulus_148.png)
![kalkulus_149](img/kalkulus_149.png) ![kalkulus_150](img/kalkulus_150.png)

### Rangkaian Keluaran dan Grafik Kalkulus (151 s.d. 220)

```
>$&integrate(exp(-x^2), x, -inf, inf)
```

![kalkulus_151](img/kalkulus_151.png) ![kalkulus_152](img/kalkulus_152.png) ![kalkulus_153](img/kalkulus_153.png) ![kalkulus_154](img/kalkulus_154.png) ![kalkulus_155](img/kalkulus_155.png) ![kalkulus_156](img/kalkulus_156.png) ![kalkulus_157](img/kalkulus_157.png) ![kalkulus_158](img/kalkulus_158.png) ![kalkulus_159](img/kalkulus_159.png) ![kalkulus_160](img/kalkulus_160.png)
![kalkulus_161](img/kalkulus_161.png) ![kalkulus_162](img/kalkulus_162.png) ![kalkulus_163](img/kalkulus_163.png) ![kalkulus_164](img/kalkulus_164.png) ![kalkulus_165](img/kalkulus_165.png) ![kalkulus_166](img/kalkulus_166.png) ![kalkulus_167](img/kalkulus_167.png) ![kalkulus_168](img/kalkulus_168.png) ![kalkulus_169](img/kalkulus_169.png) ![kalkulus_170](img/kalkulus_170.png)
![kalkulus_171](img/kalkulus_171.png) ![kalkulus_172](img/kalkulus_172.png) ![kalkulus_173](img/kalkulus_173.png) ![kalkulus_174](img/kalkulus_174.png) ![kalkulus_175](img/kalkulus_175.png) ![kalkulus_176](img/kalkulus_176.png) ![kalkulus_177](img/kalkulus_177.png) ![kalkulus_178](img/kalkulus_178.png) ![kalkulus_179](img/kalkulus_179.png) ![kalkulus_180](img/kalkulus_180.png)
![kalkulus_181](img/kalkulus_181.png) ![kalkulus_182](img/kalkulus_182.png) ![kalkulus_183](img/kalkulus_183.png) ![kalkulus_184](img/kalkulus_184.png) ![kalkulus_185](img/kalkulus_185.png) ![kalkulus_186](img/kalkulus_186.png) ![kalkulus_187](img/kalkulus_187.png) ![kalkulus_188](img/kalkulus_188.png) ![kalkulus_189](img/kalkulus_189.png) ![kalkulus_190](img/kalkulus_190.png)
![kalkulus_191](img/kalkulus_191.png) ![kalkulus_192](img/kalkulus_192.png) ![kalkulus_193](img/kalkulus_193.png) ![kalkulus_194](img/kalkulus_194.png) ![kalkulus_195](img/kalkulus_195.png) ![kalkulus_196](img/kalkulus_196.png) ![kalkulus_197](img/kalkulus_197.png) ![kalkulus_198](img/kalkulus_198.png) ![kalkulus_199](img/kalkulus_199.png) ![kalkulus_200](img/kalkulus_200.png)
![kalkulus_201](img/kalkulus_201.png) ![kalkulus_202](img/kalkulus_202.png) ![kalkulus_203](img/kalkulus_203.png) ![kalkulus_204](img/kalkulus_204.png) ![kalkulus_205](img/kalkulus_205.png) ![kalkulus_206](img/kalkulus_206.png) ![kalkulus_207](img/kalkulus_207.png) ![kalkulus_208](img/kalkulus_208.png) ![kalkulus_209](img/kalkulus_209.png) ![kalkulus_210](img/kalkulus_210.png)
![kalkulus_211](img/kalkulus_211.png) ![kalkulus_212](img/kalkulus_212.png) ![kalkulus_213](img/kalkulus_213.png) ![kalkulus_214](img/kalkulus_214.png) ![kalkulus_215](img/kalkulus_215.png) ![kalkulus_216](img/kalkulus_216.png) ![kalkulus_217](img/kalkulus_217.png) ![kalkulus_218](img/kalkulus_218.png) ![kalkulus_219](img/kalkulus_219.png) ![kalkulus_220](img/kalkulus_220.png)

### Rangkaian Keluaran dan Grafik Kalkulus (221 s.d. 290)

```
>$&sum(1/n^2, n, 1, inf), simpsum
```

![kalkulus_221](img/kalkulus_221.png) ![kalkulus_222](img/kalkulus_222.png) ![kalkulus_223](img/kalkulus_223.png) ![kalkulus_224](img/kalkulus_224.png) ![kalkulus_225](img/kalkulus_225.png) ![kalkulus_226](img/kalkulus_226.png) ![kalkulus_227](img/kalkulus_227.png) ![kalkulus_228](img/kalkulus_228.png) ![kalkulus_229](img/kalkulus_229.png) ![kalkulus_230](img/kalkulus_230.png)
![kalkulus_231](img/kalkulus_231.png) ![kalkulus_232](img/kalkulus_232.png) ![kalkulus_233](img/kalkulus_233.png) ![kalkulus_234](img/kalkulus_234.png) ![kalkulus_235](img/kalkulus_235.png) ![kalkulus_236](img/kalkulus_236.png) ![kalkulus_237](img/kalkulus_237.png) ![kalkulus_238](img/kalkulus_238.png) ![kalkulus_239](img/kalkulus_239.png) ![kalkulus_240](img/kalkulus_240.png)
![kalkulus_241](img/kalkulus_241.png) ![kalkulus_242](img/kalkulus_242.png) ![kalkulus_243](img/kalkulus_243.png) ![kalkulus_244](img/kalkulus_244.png) ![kalkulus_245](img/kalkulus_245.png) ![kalkulus_246](img/kalkulus_246.png) ![kalkulus_247](img/kalkulus_247.png) ![kalkulus_248](img/kalkulus_248.png) ![kalkulus_249](img/kalkulus_249.png) ![kalkulus_250](img/kalkulus_250.png)
![kalkulus_251](img/kalkulus_251.png) ![kalkulus_252](img/kalkulus_252.png) ![kalkulus_253](img/kalkulus_253.png) ![kalkulus_254](img/kalkulus_254.png) ![kalkulus_255](img/kalkulus_255.png) ![kalkulus_256](img/kalkulus_256.png) ![kalkulus_257](img/kalkulus_257.png) ![kalkulus_258](img/kalkulus_258.png) ![kalkulus_259](img/kalkulus_259.png) ![kalkulus_260](img/kalkulus_260.png)
![kalkulus_261](img/kalkulus_261.png) ![kalkulus_262](img/kalkulus_262.png) ![kalkulus_263](img/kalkulus_263.png) ![kalkulus_264](img/kalkulus_264.png) ![kalkulus_265](img/kalkulus_265.png) ![kalkulus_266](img/kalkulus_266.png) ![kalkulus_267](img/kalkulus_267.png) ![kalkulus_268](img/kalkulus_268.png) ![kalkulus_269](img/kalkulus_269.png) ![kalkulus_270](img/kalkulus_270.png)
![kalkulus_271](img/kalkulus_271.png) ![kalkulus_272](img/kalkulus_272.png) ![kalkulus_273](img/kalkulus_273.png) ![kalkulus_274](img/kalkulus_274.png) ![kalkulus_275](img/kalkulus_275.png) ![kalkulus_276](img/kalkulus_276.png) ![kalkulus_277](img/kalkulus_277.png) ![kalkulus_278](img/kalkulus_278.png) ![kalkulus_279](img/kalkulus_279.png) ![kalkulus_280](img/kalkulus_280.png)
![kalkulus_281](img/kalkulus_281.png) ![kalkulus_282](img/kalkulus_282.png) ![kalkulus_283](img/kalkulus_283.png) ![kalkulus_284](img/kalkulus_284.png) ![kalkulus_285](img/kalkulus_285.png) ![kalkulus_286](img/kalkulus_286.png) ![kalkulus_287](img/kalkulus_287.png) ![kalkulus_288](img/kalkulus_288.png) ![kalkulus_289](img/kalkulus_289.png) ![kalkulus_290](img/kalkulus_290.png)

### Rangkaian Keluaran dan Grafik Kalkulus (291 s.d. 360)

```
>$&diff(sin(x*y), x, 1, y, 1)
```

![kalkulus_291](img/kalkulus_291.png) ![kalkulus_292](img/kalkulus_292.png) ![kalkulus_293](img/kalkulus_293.png) ![kalkulus_294](img/kalkulus_294.png) ![kalkulus_295](img/kalkulus_295.png) ![kalkulus_296](img/kalkulus_296.png) ![kalkulus_297](img/kalkulus_297.png) ![kalkulus_298](img/kalkulus_298.png) ![kalkulus_299](img/kalkulus_299.png) ![kalkulus_300](img/kalkulus_300.png)
![kalkulus_301](img/kalkulus_301.png) ![kalkulus_302](img/kalkulus_302.png) ![kalkulus_303](img/kalkulus_303.png) ![kalkulus_304](img/kalkulus_304.png) ![kalkulus_305](img/kalkulus_305.png) ![kalkulus_306](img/kalkulus_306.png) ![kalkulus_307](img/kalkulus_307.png) ![kalkulus_308](img/kalkulus_308.png) ![kalkulus_309](img/kalkulus_309.png) ![kalkulus_310](img/kalkulus_310.png)
![kalkulus_311](img/kalkulus_311.png) ![kalkulus_312](img/kalkulus_312.png) ![kalkulus_313](img/kalkulus_313.png) ![kalkulus_314](img/kalkulus_314.png) ![kalkulus_315](img/kalkulus_315.png) ![kalkulus_316](img/kalkulus_316.png) ![kalkulus_317](img/kalkulus_317.png) ![kalkulus_318](img/kalkulus_318.png) ![kalkulus_319](img/kalkulus_319.png) ![kalkulus_320](img/kalkulus_320.png)
![kalkulus_321](img/kalkulus_321.png) ![kalkulus_322](img/kalkulus_322.png) ![kalkulus_323](img/kalkulus_323.png) ![kalkulus_324](img/kalkulus_324.png) ![kalkulus_325](img/kalkulus_325.png) ![kalkulus_326](img/kalkulus_326.png) ![kalkulus_327](img/kalkulus_327.png) ![kalkulus_328](img/kalkulus_328.png) ![kalkulus_329](img/kalkulus_329.png) ![kalkulus_330](img/kalkulus_330.png)
![kalkulus_331](img/kalkulus_331.png) ![kalkulus_332](img/kalkulus_332.png) ![kalkulus_333](img/kalkulus_333.png) ![kalkulus_334](img/kalkulus_334.png) ![kalkulus_335](img/kalkulus_335.png) ![kalkulus_336](img/kalkulus_336.png) ![kalkulus_337](img/kalkulus_337.png) ![kalkulus_338](img/kalkulus_338.png) ![kalkulus_339](img/kalkulus_339.png) ![kalkulus_340](img/kalkulus_340.png)
![kalkulus_341](img/kalkulus_341.png) ![kalkulus_342](img/kalkulus_342.png) ![kalkulus_343](img/kalkulus_343.png) ![kalkulus_344](img/kalkulus_344.png) ![kalkulus_345](img/kalkulus_345.png) ![kalkulus_346](img/kalkulus_346.png) ![kalkulus_347](img/kalkulus_347.png) ![kalkulus_348](img/kalkulus_348.png) ![kalkulus_349](img/kalkulus_349.png) ![kalkulus_350](img/kalkulus_350.png)
![kalkulus_351](img/kalkulus_351.png) ![kalkulus_352](img/kalkulus_352.png) ![kalkulus_353](img/kalkulus_353.png) ![kalkulus_354](img/kalkulus_354.png) ![kalkulus_355](img/kalkulus_355.png) ![kalkulus_356](img/kalkulus_356.png) ![kalkulus_357](img/kalkulus_357.png) ![kalkulus_358](img/kalkulus_358.png) ![kalkulus_359](img/kalkulus_359.png) ![kalkulus_360](img/kalkulus_360.png)

### Rangkaian Keluaran dan Grafik Kalkulus (361 s.d. 430)

```
>$&integrate(integrate(x*y, y, 0, 1-x), x, 0, 1)
```

![kalkulus_361](img/kalkulus_361.png) ![kalkulus_362](img/kalkulus_362.png) ![kalkulus_363](img/kalkulus_363.png) ![kalkulus_364](img/kalkulus_364.png) ![kalkulus_365](img/kalkulus_365.png) ![kalkulus_366](img/kalkulus_366.png) ![kalkulus_367](img/kalkulus_367.png) ![kalkulus_368](img/kalkulus_368.png) ![kalkulus_369](img/kalkulus_369.png) ![kalkulus_370](img/kalkulus_370.png)
![kalkulus_371](img/kalkulus_371.png) ![kalkulus_372](img/kalkulus_372.png) ![kalkulus_373](img/kalkulus_373.png) ![kalkulus_374](img/kalkulus_374.png) ![kalkulus_375](img/kalkulus_375.png) ![kalkulus_376](img/kalkulus_376.png) ![kalkulus_377](img/kalkulus_377.png) ![kalkulus_378](img/kalkulus_378.png) ![kalkulus_379](img/kalkulus_379.png) ![kalkulus_380](img/kalkulus_380.png)
![kalkulus_381](img/kalkulus_381.png) ![kalkulus_382](img/kalkulus_382.png) ![kalkulus_383](img/kalkulus_383.png) ![kalkulus_384](img/kalkulus_384.png) ![kalkulus_385](img/kalkulus_385.png) ![kalkulus_386](img/kalkulus_386.png) ![kalkulus_387](img/kalkulus_387.png) ![kalkulus_388](img/kalkulus_388.png) ![kalkulus_389](img/kalkulus_389.png) ![kalkulus_390](img/kalkulus_390.png)
![kalkulus_391](img/kalkulus_391.png) ![kalkulus_392](img/kalkulus_392.png) ![kalkulus_393](img/kalkulus_393.png) ![kalkulus_394](img/kalkulus_394.png) ![kalkulus_395](img/kalkulus_395.png) ![kalkulus_396](img/kalkulus_396.png) ![kalkulus_397](img/kalkulus_397.png) ![kalkulus_398](img/kalkulus_398.png) ![kalkulus_399](img/kalkulus_399.png) ![kalkulus_400](img/kalkulus_400.png)
![kalkulus_401](img/kalkulus_401.png) ![kalkulus_402](img/kalkulus_402.png) ![kalkulus_403](img/kalkulus_403.png) ![kalkulus_404](img/kalkulus_404.png) ![kalkulus_405](img/kalkulus_405.png) ![kalkulus_406](img/kalkulus_406.png) ![kalkulus_407](img/kalkulus_407.png) ![kalkulus_408](img/kalkulus_408.png) ![kalkulus_409](img/kalkulus_409.png) ![kalkulus_410](img/kalkulus_410.png)
![kalkulus_411](img/kalkulus_411.png) ![kalkulus_412](img/kalkulus_412.png) ![kalkulus_413](img/kalkulus_413.png) ![kalkulus_414](img/kalkulus_414.png) ![kalkulus_415](img/kalkulus_415.png) ![kalkulus_416](img/kalkulus_416.png) ![kalkulus_417](img/kalkulus_417.png) ![kalkulus_418](img/kalkulus_418.png) ![kalkulus_419](img/kalkulus_419.png) ![kalkulus_420](img/kalkulus_420.png)
![kalkulus_421](img/kalkulus_421.png) ![kalkulus_422](img/kalkulus_422.png) ![kalkulus_423](img/kalkulus_423.png) ![kalkulus_424](img/kalkulus_424.png) ![kalkulus_425](img/kalkulus_425.png) ![kalkulus_426](img/kalkulus_426.png) ![kalkulus_427](img/kalkulus_427.png) ![kalkulus_428](img/kalkulus_428.png) ![kalkulus_429](img/kalkulus_429.png) ![kalkulus_430](img/kalkulus_430.png)

### Rangkaian Keluaran dan Grafik Kalkulus (431 s.d. 499)

```
>$&laplace(exp(-a*t)*sin(w*t), t, s)
```

![kalkulus_431](img/kalkulus_431.png) ![kalkulus_432](img/kalkulus_432.png) ![kalkulus_433](img/kalkulus_433.png) ![kalkulus_434](img/kalkulus_434.png) ![kalkulus_435](img/kalkulus_435.png) ![kalkulus_436](img/kalkulus_436.png) ![kalkulus_437](img/kalkulus_437.png) ![kalkulus_438](img/kalkulus_438.png) ![kalkulus_439](img/kalkulus_439.png) ![kalkulus_440](img/kalkulus_440.png)
![kalkulus_441](img/kalkulus_441.png) ![kalkulus_442](img/kalkulus_442.png) ![kalkulus_443](img/kalkulus_443.png) ![kalkulus_444](img/kalkulus_444.png) ![kalkulus_445](img/kalkulus_445.png) ![kalkulus_446](img/kalkulus_446.png) ![kalkulus_447](img/kalkulus_447.png) ![kalkulus_448](img/kalkulus_448.png) ![kalkulus_449](img/kalkulus_449.png) ![kalkulus_450](img/kalkulus_450.png)
![kalkulus_451](img/kalkulus_451.png) ![kalkulus_452](img/kalkulus_452.png) ![kalkulus_453](img/kalkulus_453.png) ![kalkulus_454](img/kalkulus_454.png) ![kalkulus_455](img/kalkulus_455.png) ![kalkulus_456](img/kalkulus_456.png) ![kalkulus_457](img/kalkulus_457.png) ![kalkulus_458](img/kalkulus_458.png) ![kalkulus_459](img/kalkulus_459.png) ![kalkulus_460](img/kalkulus_460.png)
![kalkulus_461](img/kalkulus_461.png) ![kalkulus_462](img/kalkulus_462.png) ![kalkulus_463](img/kalkulus_463.png) ![kalkulus_464](img/kalkulus_464.png) ![kalkulus_465](img/kalkulus_465.png) ![kalkulus_466](img/kalkulus_466.png) ![kalkulus_467](img/kalkulus_467.png) ![kalkulus_468](img/kalkulus_468.png) ![kalkulus_469](img/kalkulus_469.png) ![kalkulus_470](img/kalkulus_470.png)
![kalkulus_471](img/kalkulus_471.png) ![kalkulus_472](img/kalkulus_472.png) ![kalkulus_473](img/kalkulus_473.png) ![kalkulus_474](img/kalkulus_474.png) ![kalkulus_475](img/kalkulus_475.png) ![kalkulus_476](img/kalkulus_476.png) ![kalkulus_477](img/kalkulus_477.png) ![kalkulus_478](img/kalkulus_478.png) ![kalkulus_479](img/kalkulus_479.png) ![kalkulus_480](img/kalkulus_480.png)
![kalkulus_481](img/kalkulus_481.png) ![kalkulus_482](img/kalkulus_482.png) ![kalkulus_483](img/kalkulus_483.png) ![kalkulus_484](img/kalkulus_484.png) ![kalkulus_485](img/kalkulus_485.png) ![kalkulus_486](img/kalkulus_486.png) ![kalkulus_487](img/kalkulus_487.png) ![kalkulus_488](img/kalkulus_488.png) ![kalkulus_489](img/kalkulus_489.png) ![kalkulus_490](img/kalkulus_490.png)
![kalkulus_491](img/kalkulus_491.png) ![kalkulus_492](img/kalkulus_492.png) ![kalkulus_493](img/kalkulus_493.png) ![kalkulus_494](img/kalkulus_494.png) ![kalkulus_495](img/kalkulus_495.png) ![kalkulus_496](img/kalkulus_496.png) ![kalkulus_497](img/kalkulus_497.png) ![kalkulus_498](img/kalkulus_498.png) ![kalkulus_499](img/kalkulus_499.png)

---

## 9. Daftar Pustaka

* Grothmann, R. (2024). *Euler Math Toolbox (EMT) Documentation and Tutorials: Calculus with Euler and Maxima*. Tersedia di: <https://euler.rene-grothmann.de/>
* Maxima Developers. (2023). *Maxima, a Computer Algebra System: Manual and Reference*. Tersedia di: <https://maxima.sourceforge.io/>
* Stewart, J. *Calculus: Early Transcendentals*. Cengage Learning.
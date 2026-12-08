# **Penggunaan Software EMT untuk Plot 2D**

**Fawwaz Dhiya'ulhaq**  
NIM: 25030630077  
Yogyakarta  
4 Desember

---

## Daftar Isi

1. [Menggambar Grafik 2D dengan Euler](#1-menggambar-grafik-2d-dengan-euler)
   - [1.1 Pengenalan Fungsi Dasar `plot2d`](#11-pengenalan-fungsi-dasar-plot2d)
   - [1.2 Gaya Garis, Warna, dan Titik](#12-gaya-garis-warna-dan-titik)
2. [Menggabungkan Beberapa Grafik dan Tata Letak Kanvas](#2-menggabungkan-beberapa-grafik-dan-tata-letak-kanvas)
   - [2.1 Menumpuk Beberapa Kurva dalam Satu Bidang](#21-menumpuk-beberapa-kurva-dalam-satu-bidang)
   - [2.2 Judul, Label Sumbu, Legenda, dan Grid](#22-judul-label-sumbu-legenda-dan-grid)
   - [2.3 Sub-Plot (Multi-Panel dalam Satu Kanvas)](#23-sub-plot-multi-panel-dalam-satu-kanvas)
3. [Kurva Parametrik dan Koordinat Kutub](#3-kurva-parametrik-dan-koordinat-kutub)
   - [3.1 Kurva Parametrik $(x(t), y(t))$](#31-kurva-parametrik-xt-yt)
   - [3.2 Koordinat Kutub (Polar Plot)](#32-koordinat-kutub-polar-plot)
4. [Plot Implisit, Kontur, dan Kepadatan 2D](#4-plot-implisit-kontur-dan-kepadatan-2d)
   - [4.1 Kurva Implisit $F(x,y) = 0$](#41-kurva-implisit-fxy--0)
   - [4.2 Garis Kontur dan Peta Kepadatan (`>hue`, `>contour`)](#42-garis-kontur-dan-peta-kepadatan-hue-contour)
5. [Arsiran Daerah, Poligon, dan Visualisasi Pertidaksamaan](#5-arsiran-daerah-poligon-dan-visualisasi-pertidaksamaan)
   - [5.1 Arsiran di Bawah Kurva dan Antar Dua Kurva](#51-arsiran-di-bawah-kurva-dan-antar-dua-kurva)
   - [5.2 Daerah Himpunan Penyelesaian Sistem Pertidaksamaan](#52-daerah-himpunan-penyelesaian-sistem-pertidaksamaan)
6. [Diagram Statistik, Batang, dan Histogram](#6-diagram-statistik-batang-dan-histogram)
   - [6.1 Diagram Batang dan Histogram](#61-diagram-batang-dan-histogram)
   - [6.2 Diagram Pencar dan Regresi Linier](#62-diagram-pencar-dan-regresi-linier)
7. [Medan Arah Persamaan Diferensial dan Medan Vektor](#7-medan-arah-persamaan-diferensial-dan-medan-vektor)
8. [Geometri Bidang dan Konstruksi Kurva Khusus](#8-geometri-bidang-dan-konstruksi-kurva-khusus)
   - [8.1 Segitiga, Lingkaran Dalam, dan Lingkaran Luar](#81-segitiga-lingkaran-dalam-dan-lingkaran-luar)
   - [8.2 Irisan Kerucut (Parabola, Elips, dan Hiperbola)](#82-irisan-kerucut-parabola-elips-dan-hiperbola)
9. [Eksplorasi dan Variasi Grafik 2D Lanjutan](#9-eksplorasi-dan-variasi-grafik-2d-lanjutan)
10. [Daftar Pustaka](#10-daftar-pustaka)

---

## 1. Menggambar Grafik 2D dengan Euler

Notebook ini membahas secara lengkap berbagai teknik visualisasi grafik dua dimensi (2D) menggunakan Euler Math Toolbox (EMT), meliputi penggambaran fungsi eksplisit, fungsi implisit, kurva parametrik, koordinat kutub, sistem pertidaksamaan, diagram statistik, hingga aneka variasi grafik 2D lanjutan.

### 1.1 Pengenalan Fungsi Dasar `plot2d`

Fungsi utama untuk menggambar grafik 2D di Euler adalah `plot2d()`. Secara bawaan, `plot2d("f(x)")` menggambar grafik fungsi pada rentang $x \in [-2, 2]$ dan menyesuaikan sumbu $y$ secara otomatis.

```
>plot2d("x^2"):
```

![Penggunaan Software EMT untuk Plot 2D-001](img/Penggunaan%20Software%20EMT%20untuk%20Plot%202D-001.png)

Menentukan rentang sumbu $x$ dan $y$ secara eksplisit menggunakan batas bawah dan batas atas:

```
>plot2d("x^3-x",-1.5,1.5):
```

![Penggunaan Software EMT untuk Plot 2D-002](img/Penggunaan%20Software%20EMT%20untuk%20Plot%202D-002.png)

```
>plot2d("sin(x)",0,2*pi):
```

![Penggunaan Software EMT untuk Plot 2D-003](img/Penggunaan%20Software%20EMT%20untuk%20Plot%202D-003.png)

```
>plot2d("exp(-x^2)",-3,3,-0.2,1.2):
```

![Penggunaan Software EMT untuk Plot 2D-004](img/Penggunaan%20Software%20EMT%20untuk%20Plot%202D-004.png)

Kita dapat memplot fungsi yang telah didefinisikan sebelumnya dengan operator `:=` maupun ekspresi string langsung:

```
>function f(x) := x*sin(1/x)
>plot2d("f",-0.5,0.5,n=500):
```

![Penggunaan Software EMT untuk Plot 2D-005](img/Penggunaan%20Software%20EMT%20untuk%20Plot%202D-005.png)

```
>plot2d("sqrt(x)",0,4):
```

![Penggunaan Software EMT untuk Plot 2D-006](img/Penggunaan%20Software%20EMT%20untuk%20Plot%202D-006.png)

```
>plot2d("log(x)",0.01,5):
```

![Penggunaan Software EMT untuk Plot 2D-007](img/Penggunaan%20Software%20EMT%20untuk%20Plot%202D-007.png)

```
>plot2d("tan(x)",-pi/2+0.05,pi/2-0.05,-10,10):
```

![Penggunaan Software EMT untuk Plot 2D-008](img/Penggunaan%20Software%20EMT%20untuk%20Plot%202D-008.png)

Pengaturan kerapatan titik evaluasi menggunakan parameter `n` untuk menghindari gerigi pada fungsi berfrekuensi tinggi:

```
>plot2d("sin(50*x)",0,2*pi,n=1000):
```

![Penggunaan Software EMT untuk Plot 2D-009](img/Penggunaan%20Software%20EMT%20untuk%20Plot%202D-009.png)

```
>plot2d("abs(x^2-1)",-2,2):
```

![Penggunaan Software EMT untuk Plot 2D-010](img/Penggunaan%20Software%20EMT%20untuk%20Plot%202D-010.png)

### 1.2 Gaya Garis, Warna, dan Titik

Parameter `color`, `thickness`, dan `style` mengatur warna, ketebalan, serta jenis garis atau penanda titik pada grafik 2D:

```
>plot2d("sin(x)",0,2*pi,color=red,thickness=3):
```

![Penggunaan Software EMT untuk Plot 2D-011](img/Penggunaan%20Software%20EMT%20untuk%20Plot%202D-011.png)

```
>plot2d("cos(x)",0,2*pi,color=blue,style="--",thickness=2):
```

![Penggunaan Software EMT untuk Plot 2D-012](img/Penggunaan%20Software%20EMT%20untuk%20Plot%202D-012.png)

```
>plot2d("exp(-x)",0,4,color=green,style=".",thickness=2):
```

![Penggunaan Software EMT untuk Plot 2D-013](img/Penggunaan%20Software%20EMT%20untuk%20Plot%202D-013.png)

```
>plot2d("x^2-2*x",-1,3,color=magenta,style="-.",thickness=2):
```

![Penggunaan Software EMT untuk Plot 2D-014](img/Penggunaan%20Software%20EMT%20untuk%20Plot%202D-014.png)

Menampilkan titik-titik diskrit pada kurva dengan parameter `>points` dan gaya penanda (`"o"`, `"*"`, `"+"`, `"x"`, `"[]"`, `"<>"`):

```
>x=0:0.2:2*pi; plot2d(x,sin(x),>points,style="o",color=red):
```

![Penggunaan Software EMT untuk Plot 2D-015](img/Penggunaan%20Software%20EMT%20untuk%20Plot%202D-015.png)

```
>x=-2:0.25:2; plot2d(x,x^3-x,>points,style="[]",color=blue):
```

![Penggunaan Software EMT untuk Plot 2D-016](img/Penggunaan%20Software%20EMT%20untuk%20Plot%202D-016.png)

Menggabungkan garis kontinu dan penanda titik dengan parameter `>add`:

```
>x=linspace(0,2*pi,25);
>plot2d("sin(x)",0,2*pi,color=black);
>plot2d(x,sin(x),>points,style="o",color=red,>add):
```

![Penggunaan Software EMT untuk Plot 2D-017](img/Penggunaan%20Software%20EMT%20untuk%20Plot%202D-017.png)

```
>plot2d("cos(x)",0,2*pi,color=blue);
>plot2d(x,cos(x),>points,style="*",color=green,>add):
```

![Penggunaan Software EMT untuk Plot 2D-018](img/Penggunaan%20Software%20EMT%20untuk%20Plot%202D-018.png)

## 2. Menggabungkan Beberapa Grafik dan Tata Letak Kanvas

### 2.1 Menumpuk Beberapa Kurva dalam Satu Bidang

Beberapa fungsi dapat digambarkan bersamaan dengan meneruskan vektor string ekspresi atau menggunakan parameter `>add`:

```
>plot2d(["sin(x)","cos(x)"],0,2*pi,color=[red,blue],thickness=2):
```

![Penggunaan Software EMT untuk Plot 2D-019](img/Penggunaan%20Software%20EMT%20untuk%20Plot%202D-019.png)

```
>plot2d(["x","x^2","x^3","x^4"],0,1.2,color=[black,red,green,blue]):
```

![Penggunaan Software EMT untuk Plot 2D-020](img/Penggunaan%20Software%20EMT%20untuk%20Plot%202D-020.png)

```
>plot2d("exp(-x)*sin(5*x)",0,5,color=blue,thickness=2);
>plot2d(["exp(-x)","-exp(-x)"],0,5,color=red,style="--",>add):
```

![Penggunaan Software EMT untuk Plot 2D-021](img/Penggunaan%20Software%20EMT%20untuk%20Plot%202D-021.png)

```
>plot2d("x^2-4",-3,3,color=blue);
>plot2d("2*x-1",-3,3,color=red,>add):
```

![Penggunaan Software EMT untuk Plot 2D-022](img/Penggunaan%20Software%20EMT%20untuk%20Plot%202D-022.png)

```
>plot2d("1/(1+x^2)",-4,4,color=blue,thickness=2);
>plot2d("exp(-x^2)",-4,4,color=red,thickness=2,>add):
```

![Penggunaan Software EMT untuk Plot 2D-023](img/Penggunaan%20Software%20EMT%20untuk%20Plot%202D-023.png)

Menggambar keluarga kurva dengan variasi parameter:

```
>a=(1:5)'; plot2d("sin(a*x)",0,pi):
```

![Penggunaan Software EMT untuk Plot 2D-024](img/Penggunaan%20Software%20EMT%20untuk%20Plot%202D-024.png)

```
>c=(-2:2)'; plot2d("x^2+c",-2,2):
```

![Penggunaan Software EMT untuk Plot 2D-025](img/Penggunaan%20Software%20EMT%20untuk%20Plot%202D-025.png)

```
>k=(0.5:0.5:2.5)'; plot2d("exp(-k*x)",0,4):
```

![Penggunaan Software EMT untuk Plot 2D-026](img/Penggunaan%20Software%20EMT%20untuk%20Plot%202D-026.png)

### 2.2 Judul, Label Sumbu, Legenda, dan Grid

Pengaturan kelengkapan informasi grafik menggunakan `title`, `xl`, `yl`, `grid`, serta fungsi `labelbox`:

```
>plot2d("x^2-2*x-3",-2,4,title="Grafik Parabola",xl="Sumbu X",yl="Sumbu Y",grid=3):
```

![Penggunaan Software EMT untuk Plot 2D-027](img/Penggunaan%20Software%20EMT%20untuk%20Plot%202D-027.png)

```
>plot2d(["sin(x)","cos(x)"],0,2*pi,color=[red,blue],thickness=2);
>labelbox(["sin(x)","cos(x)"],colors=[red,blue],x=0.8,y=0.9):
```

![Penggunaan Software EMT untuk Plot 2D-028](img/Penggunaan%20Software%20EMT%20untuk%20Plot%202D-028.png)

```
>plot2d("x^3-3*x",-2.5,2.5,>vertical,grid=6):
```

![Penggunaan Software EMT untuk Plot 2D-029](img/Penggunaan%20Software%20EMT%20untuk%20Plot%202D-029.png)

```
>plot2d("sin(x)/x",-15,15,grid=2,title="Fungsi Sinc"):
```

![Penggunaan Software EMT untuk Plot 2D-030](img/Penggunaan%20Software%20EMT%20untuk%20Plot%202D-030.png)

Menambahkan teks anotasi dan panah penunjuk menggunakan `label()` dan `arrow()`:

```
>plot2d("x^2-4*x+3",0,4,color=blue,thickness=2);
>plot2d(2,-1,>points,style="o",color=red,>add);
>label("Titik Puncak (2,-1)",2,-0.7):
```

![Penggunaan Software EMT untuk Plot 2D-031](img/Penggunaan%20Software%20EMT%20untuk%20Plot%202D-031.png)

```
>plot2d("sin(x)",0,2*pi);
>arrow([pi/2,0.5],[pi/2,1],color=red);
>label("Maksimum Lokal",pi/2,0.4):
```

![Penggunaan Software EMT untuk Plot 2D-032](img/Penggunaan%20Software%20EMT%20untuk%20Plot%202D-032.png)

### 2.3 Sub-Plot (Multi-Panel dalam Satu Kanvas)

Fungsi `figure(n)` membagi layar kanvas menjadi beberapa panel terpisah sehingga beberapa grafik dapat ditampilkan berdampingan:

```
>figure(2,2);
>figure(1); plot2d("sin(x)",0,2*pi,title="sin(x)");
>figure(2); plot2d("cos(x)",0,2*pi,title="cos(x)");
>figure(3); plot2d("tan(x)",-1.2,1.2,title="tan(x)");
>figure(4); plot2d("exp(-x)",0,4,title="exp(-x)");
>figure(0):
```

![Penggunaan Software EMT untuk Plot 2D-033](img/Penggunaan%20Software%20EMT%20untuk%20Plot%202D-033.png)

```
>figure(1,2);
>figure(1); plot2d("x^2",-2,2,color=red,title="Kuadratik");
>figure(2); plot2d("x^3",-2,2,color=blue,title="Kubik");
>figure(0):
```

![Penggunaan Software EMT untuk Plot 2D-034](img/Penggunaan%20Software%20EMT%20untuk%20Plot%202D-034.png)

```
>figure(2,1);
>figure(1); plot2d("sin(2*x)",0,2*pi,color=green);
>figure(2); plot2d("sin(5*x)",0,2*pi,color=magenta);
>figure(0):
```

![Penggunaan Software EMT untuk Plot 2D-035](img/Penggunaan%20Software%20EMT%20untuk%20Plot%202D-035.png)

## 3. Kurva Parametrik dan Koordinat Kutub

### 3.1 Kurva Parametrik $(x(t), y(t))$

Untuk menggambar kurva parametrik $(x(t), y(t))$, vektor koordinat $x$ dan $y$ dievaluasi pada parameter $t$ lalu diteruskan ke `plot2d(x, y)`. Parameter `r` menjaga skala sumbu $x$ dan $y$ tetap proporsional ($1:1$):

```
>t=linspace(0,2*pi,200);
>plot2d(cos(t),sin(t),r=1.2,color=blue,thickness=2):
```

![Penggunaan Software EMT untuk Plot 2D-036](img/Penggunaan%20Software%20EMT%20untuk%20Plot%202D-036.png)

Menggambar elips dengan sumbu semi-mayor $a=3$ dan sumbu semi-minor $b=1.5$:

```
>t=linspace(0,2*pi,200);
>plot2d(3*cos(t),1.5*sin(t),r=3.5,color=red,thickness=2):
```

![Penggunaan Software EMT untuk Plot 2D-037](img/Penggunaan%20Software%20EMT%20untuk%20Plot%202D-037.png)

Kurva Lissajous dan kurva sikloid:

```
>t=linspace(0,2*pi,500);
>plot2d(sin(3*t),sin(4*t),r=1.2,color=blue,thickness=2):
```

![Penggunaan Software EMT untuk Plot 2D-038](img/Penggunaan%20Software%20EMT%20untuk%20Plot%202D-038.png)

```
>t=linspace(0,2*pi,600);
>plot2d(sin(5*t),cos(7*t),r=1.2,color=magenta):
```

![Penggunaan Software EMT untuk Plot 2D-039](img/Penggunaan%20Software%20EMT%20untuk%20Plot%202D-039.png)

```
>t=linspace(0,6*pi,400);
>plot2d(t-sin(t),1-cos(t),xmin=0,xmax=6*pi,ymin=-0.5,ymax=2.5,color=green,thickness=2):
```

![Penggunaan Software EMT untuk Plot 2D-040](img/Penggunaan%20Software%20EMT%20untuk%20Plot%202D-040.png)

Kurva astroid dan hiposikloid:

```
>t=linspace(0,2*pi,300);
>plot2d(cos(t)^3,sin(t)^3,r=1.2,color=red,thickness=2):
```

![Penggunaan Software EMT untuk Plot 2D-041](img/Penggunaan%20Software%20EMT%20untuk%20Plot%202D-041.png)

```
>t=linspace(0,2*pi,500);
>plot2d(2*cos(t)+cos(2*t),2*sin(t)-sin(2*t),r=3.5,color=blue,thickness=2):
```

![Penggunaan Software EMT untuk Plot 2D-042](img/Penggunaan%20Software%20EMT%20untuk%20Plot%202D-042.png)

```
>t=linspace(0,10*pi,1000);
>plot2d((3+cos(5*t))*cos(t),(3+cos(5*t))*sin(t),r=4.5,color=red):
```

![Penggunaan Software EMT untuk Plot 2D-043-large](img/Penggunaan%20Software%20EMT%20untuk%20Plot%202D-043-large.png)

![Penggunaan Software EMT untuk Plot 2D-043](img/Penggunaan%20Software%20EMT%20untuk%20Plot%202D-043.png)

```
>t=linspace(0,12*pi,1200);
>plot2d(5*cos(t)-2*cos(2.5*t),5*sin(t)-2*sin(2.5*t),r=8,color=blue):
```

![Penggunaan Software EMT untuk Plot 2D-044](img/Penggunaan%20Software%20EMT%20untuk%20Plot%202D-044.png)

### 3.2 Koordinat Kutub (Polar Plot)

Persamaan kutub $r = f(\theta)$ digambarkan dengan mengonversi $x = r \cos(\theta)$ dan $y = r \sin(\theta)$ atau melalui fungsi `polarplot`:

```
>t=linspace(0,2*pi,300); r=1+cos(t);
>plot2d(r*cos(t),r*sin(t),r=2.2,color=red,thickness=2):
```

![Penggunaan Software EMT untuk Plot 2D-045-large](img/Penggunaan%20Software%20EMT%20untuk%20Plot%202D-045-large.png)

![Penggunaan Software EMT untuk Plot 2D-045](img/Penggunaan%20Software%20EMT%20untuk%20Plot%202D-045.png)

Kurva mawar (*rose curve*) dengan kelopak bervariasi:

```
>t=linspace(0,2*pi,500); r=cos(3*t);
>plot2d(r*cos(t),r*sin(t),r=1.2,color=blue,thickness=2):
```

![Penggunaan Software EMT untuk Plot 2D-046](img/Penggunaan%20Software%20EMT%20untuk%20Plot%202D-046.png)

```
>t=linspace(0,2*pi,500); r=sin(4*t);
>plot2d(r*cos(t),r*sin(t),r=1.2,color=magenta,thickness=2):
```

![Penggunaan Software EMT untuk Plot 2D-047](img/Penggunaan%20Software%20EMT%20untuk%20Plot%202D-047.png)

Spiral Archimedes dan spiral logaritmik:

```
>t=linspace(0,6*pi,500); r=0.2*t;
>plot2d(r*cos(t),r*sin(t),r=4,color=green,thickness=2):
```

![Penggunaan Software EMT untuk Plot 2D-048](img/Penggunaan%20Software%20EMT%20untuk%20Plot%202D-048.png)

```
>t=linspace(0,4*pi,500); r=exp(0.15*t);
>plot2d(r*cos(t),r*sin(t),r=7,color=red,thickness=2):
```

![Penggunaan Software EMT untuk Plot 2D-049](img/Penggunaan%20Software%20EMT%20untuk%20Plot%202D-049.png)

Lemniskat Bernoulli dan limaçon:

```
>t=linspace(-pi/4,pi/4,300); r=sqrt(cos(2*t));
>plot2d(r*cos(t),r*sin(t),r=1.2,color=blue,thickness=2);
>plot2d(-r*cos(t),-r*sin(t),color=blue,thickness=2,>add):
```

![Penggunaan Software EMT untuk Plot 2D-050](img/Penggunaan%20Software%20EMT%20untuk%20Plot%202D-050.png)

```
>t=linspace(0,2*pi,400); r=1+2*cos(t);
>plot2d(r*cos(t),r*sin(t),r=3.2,color=red,thickness=2):
```

![Penggunaan Software EMT untuk Plot 2D-051](img/Penggunaan%20Software%20EMT%20untuk%20Plot%202D-051.png)

```
>t=linspace(0,2*pi,400); r=2+sin(t);
>plot2d(r*cos(t),r*sin(t),r=3.2,color=blue,thickness=2):
```

![Penggunaan Software EMT untuk Plot 2D-052](img/Penggunaan%20Software%20EMT%20untuk%20Plot%202D-052.png)

## 4. Plot Implisit, Kontur, dan Kepadatan 2D

### 4.1 Kurva Implisit $F(x,y) = 0$

Untuk menggambar kurva implisit $F(x,y) = 0$, gunakan parameter `level=0` atau `>implicit`:

```
>plot2d("x^2+y^2-1",r=1.5,level=0,color=blue,thickness=2):
```

![Penggunaan Software EMT untuk Plot 2D-053](img/Penggunaan%20Software%20EMT%20untuk%20Plot%202D-053.png)

```
>plot2d("x^2/4+y^2-1",r=2.5,level=0,color=red,thickness=2):
```

![Penggunaan Software EMT untuk Plot 2D-054](img/Penggunaan%20Software%20EMT%20untuk%20Plot%202D-054.png)

```
>plot2d("x^2-y^2-1",r=3,level=0,color=green,thickness=2):
```

![Penggunaan Software EMT untuk Plot 2D-055](img/Penggunaan%20Software%20EMT%20untuk%20Plot%202D-055.png)

Kurva kubik eliptik dan folium Descartes:

```
>plot2d("y^2-x^3+x",r=2.5,level=0,color=blue,thickness=2):
```

![Penggunaan Software EMT untuk Plot 2D-056](img/Penggunaan%20Software%20EMT%20untuk%20Plot%202D-056.png)

```
>plot2d("x^3+y^3-3*x*y",r=2.5,level=0,color=red,thickness=2):
```

![Penggunaan Software EMT untuk Plot 2D-057](img/Penggunaan%20Software%20EMT%20untuk%20Plot%202D-057.png)

Kurva implisit trigonometri dan bentuk hati (*heart curve*):

```
>plot2d("sin(x)+cos(y)-0.5",r=2*pi,level=0,color=magenta,n=100):
```

![Penggunaan Software EMT untuk Plot 2D-058](img/Penggunaan%20Software%20EMT%20untuk%20Plot%202D-058.png)

```
>plot2d("(x^2+y^2-1)^3-x^2*y^3",r=1.5,level=0,color=red,thickness=2,n=120):
```

![Penggunaan Software EMT untuk Plot 2D-059](img/Penggunaan%20Software%20EMT%20untuk%20Plot%202D-059.png)

```
>plot2d("(x^2+y^2)^2-2*(x^2-y^2)",r=2,level=0,color=blue,thickness=2):
```

![Penggunaan Software EMT untuk Plot 2D-060](img/Penggunaan%20Software%20EMT%20untuk%20Plot%202D-060.png)

### 4.2 Garis Kontur dan Peta Kepadatan (`>hue`, `>contour`)

Parameter `level` memplot garis-garis ketinggian konstan $f(x,y) = c$, sedangkan `>hue` menghasilkan peta warna kepadatan 2D:

```
>plot2d("x^2+y^2",r=2,level=0.2:0.2:4):
```

![Penggunaan Software EMT untuk Plot 2D-061](img/Penggunaan%20Software%20EMT%20untuk%20Plot%202D-061.png)

```
>plot2d("x^2-y^2",r=2,level=-3:0.5:3,>hue):
```

![Penggunaan Software EMT untuk Plot 2D-062](img/Penggunaan%20Software%20EMT%20untuk%20Plot%202D-062.png)

```
>plot2d("sin(x)*cos(y)",r=pi,>hue,>spectral,level=-0.8:0.2:0.8):
```

![Penggunaan Software EMT untuk Plot 2D-063](img/Penggunaan%20Software%20EMT%20untuk%20Plot%202D-063.png)

```
>plot2d("exp(-(x^2+y^2))*cos(3*x)",r=2,>hue,n=100):
```

![Penggunaan Software EMT untuk Plot 2D-064](img/Penggunaan%20Software%20EMT%20untuk%20Plot%202D-064.png)

```
>plot2d("x*y*exp(-x^2-y^2)",r=2,>hue,>spectral,level=-0.15:0.03:0.15):
```

![Penggunaan Software EMT untuk Plot 2D-065](img/Penggunaan%20Software%20EMT%20untuk%20Plot%202D-065.png)

```
>plot2d("sin(x^2+y^2)",r=2.5,>hue,n=120):
```

![Penggunaan Software EMT untuk Plot 2D-066](img/Penggunaan%20Software%20EMT%20untuk%20Plot%202D-066.png)

## 5. Arsiran Daerah, Poligon, dan Visualisasi Pertidaksamaan

### 5.1 Arsiran di Bawah Kurva dan Antar Dua Kurva

Fungsi `plot2d(..., >filled)` atau pengisian poligon `fill()` digunakan untuk mengarsir luas daerah integral maupun irisan dua fungsi:

```
>x=linspace(0,pi,200);
>plot2d(x,sin(x),>filled,fillcolor=rgb(0.8,0.9,1)):
```

![Penggunaan Software EMT untuk Plot 2D-067](img/Penggunaan%20Software%20EMT%20untuk%20Plot%202D-067.png)

Mengarsir daerah di antara kurva $y = x$ dan $y = x^2$ pada interval $[0, 1]$:

```
>x=linspace(0,1,100);
>plot2d([x,fliplr(x)],[x,fliplr(x^2)],>filled,fillcolor=rgb(1,0.85,0.85)):
```

![Penggunaan Software EMT untuk Plot 2D-068](img/Penggunaan%20Software%20EMT%20untuk%20Plot%202D-068.png)

```
>x=linspace(-1,2,150);
>plot2d([x,fliplr(x)],[x+2,fliplr(x^2)],>filled,fillcolor=rgb(0.85,1,0.85));
>plot2d(["x+2","x^2"],-1.5,2.5,color=[red,blue],thickness=2,>add):
```

![Penggunaan Software EMT untuk Plot 2D-069](img/Penggunaan%20Software%20EMT%20untuk%20Plot%202D-069.png)

```
>x=linspace(-2,2,200);
>plot2d(x,exp(-x^2),>filled,fillcolor=cyan);
>plot2d("exp(-x^2)",-3,3,color=blue,thickness=2,>add):
```

![Penggunaan Software EMT untuk Plot 2D-070](img/Penggunaan%20Software%20EMT%20untuk%20Plot%202D-070.png)

### 5.2 Daerah Himpunan Penyelesaian Sistem Pertidaksamaan

Menggambar poligon daerah layak program linear dan pertidaksamaan:

```
>px=[0,4,3,0]; py=[0,0,2,5];
>plot2d(px,py,>filled,fillcolor=rgb(0.9,0.95,0.8),xmin=-0.5,xmax=5,ymin=-0.5,ymax=6);
>plot2d([px,px[1]],[py,py[1]],color=blue,thickness=2,>add):
```

![Penggunaan Software EMT untuk Plot 2D-071](img/Penggunaan%20Software%20EMT%20untuk%20Plot%202D-071.png)

```
>plot2d("x^2+y^2<=4 && y>=x",r=2.5,>filled):
```

![Penggunaan Software EMT untuk Plot 2D-072](img/Penggunaan%20Software%20EMT%20untuk%20Plot%202D-072.png)

```
>plot2d("abs(x)+abs(y)<=2",r=2.5,>filled,fillcolor=rgb(1,0.9,0.7)):
```

![Penggunaan Software EMT untuk Plot 2D-073](img/Penggunaan%20Software%20EMT%20untuk%20Plot%202D-073.png)

```
>plot2d("y>=x^2-1 && y<=1-x^2",r=2,>filled):
```

![Penggunaan Software EMT untuk Plot 2D-074](img/Penggunaan%20Software%20EMT%20untuk%20Plot%202D-074.png)

## 6. Diagram Statistik, Batang, dan Histogram

Euler menyediakan dukungan grafik statistik seperti diagram batang (`>bar`), histogram (`histo`), serta diagram pencar dan garis regresi.

### 6.1 Diagram Batang dan Histogram

```
>y=[12,25,18,30,22,15];
>plot2d(1:6,y,>bar,fillcolor=rgb(0.4,0.6,0.9),xmin=0,xmax=7,ymin=0,ymax=35):
```

![Penggunaan Software EMT untuk Plot 2D-075](img/Penggunaan%20Software%20EMT%20untuk%20Plot%202D-075.png)

```
>x=normal(1,500);
>plot2d(x,>histo,n=20,fillcolor=rgb(0.7,0.85,0.7)):
```

![Penggunaan Software EMT untuk Plot 2D-076](img/Penggunaan%20Software%20EMT%20untuk%20Plot%202D-076.png)

```
>x=random(1,1000);
>plot2d(x,>histo,n=15,fillcolor=orange):
```

![Penggunaan Software EMT untuk Plot 2D-077](img/Penggunaan%20Software%20EMT%20untuk%20Plot%202D-077.png)

```
>x=normal(1,1000);
>plot2d(x,>histo,n=25,fillcolor=rgb(0.8,0.9,1));
>plot2d("exp(-x^2/2)/sqrt(2*pi)",-4,4,color=red,thickness=2,>add):
```

![Penggunaan Software EMT untuk Plot 2D-078](img/Penggunaan%20Software%20EMT%20untuk%20Plot%202D-078.png)

### 6.2 Diagram Pencar dan Regresi Linier

```
>x=1:15; y=2.3*x+1.5+normal(1,15)*2;
>plot2d(x,y,>points,style="o",color=blue,xmin=0,xmax=16,ymin=0,ymax=40);
>p=polyfit(x,y,1);
>plot2d("p[1]+p[2]*x",0,16,color=red,thickness=2,>add):
```

![Penggunaan Software EMT untuk Plot 2D-079](img/Penggunaan%20Software%20EMT%20untuk%20Plot%202D-079.png)

Regresi polinomial derajat dua (kuadratik) pada data sebaran:

```
>x=linspace(-3,3,30); y=x^2-2*x+1+normal(1,30)*0.8;
>plot2d(x,y,>points,style="[]",color=blue);
>p=polyfit(x,y,2);
>plot2d("p[1]+p[2]*x+p[3]*x^2",-3,3,color=red,thickness=2,>add):
```

![Penggunaan Software EMT untuk Plot 2D-080](img/Penggunaan%20Software%20EMT%20untuk%20Plot%202D-080.png)

## 7. Medan Arah Persamaan Diferensial dan Medan Vektor

Fungsi `vectorfield()` menggambar medan vektor $(u(x,y), v(x,y))$ dan medan gradien dalam bidang 2D:

```
>vectorfield("-y","x",-2,2,-2,2,n=15):
```

![Penggunaan Software EMT untuk Plot 2D-081](img/Penggunaan%20Software%20EMT%20untuk%20Plot%202D-081.png)

```
>vectorfield("x","-y",-2,2,-2,2,n=15):
```

![Penggunaan Software EMT untuk Plot 2D-082](img/Penggunaan%20Software%20EMT%20untuk%20Plot%202D-082.png)

Medan arah persamaan diferensial biasa $y' = x - y$ beserta kurva solusinya:

```
>vectorfield("1","x-y",-2,3,-2,3,n=16,color=gray);
>plot2d("x-1+2*exp(-x)",-2,3,color=red,thickness=2,>add):
```

![Penggunaan Software EMT untuk Plot 2D-083](img/Penggunaan%20Software%20EMT%20untuk%20Plot%202D-083.png)

```
>vectorfield("1","sin(x)*cos(y)",-pi,pi,-pi,pi,n=18,color=blue):
```

![Penggunaan Software EMT untuk Plot 2D-084](img/Penggunaan%20Software%20EMT%20untuk%20Plot%202D-084.png)

```
>vectorfield("x-y","x+y",-2,2,-2,2,n=16,color=darkgreen):
```

![Penggunaan Software EMT untuk Plot 2D-085](img/Penggunaan%20Software%20EMT%20untuk%20Plot%202D-085.png)

## 8. Geometri Bidang dan Konstruksi Kurva Khusus

### 8.1 Segitiga, Lingkaran Dalam, dan Lingkaran Luar

Menggambar bangun datar geometri menggunakan koordinat titik sudut:

```
>A=[0,0]; B=[4,0]; C=[1.5,3];
>plot2d([A[1],B[1],C[1],A[1]],[A[2],B[2],C[2],A[2]],r=4.5,color=blue,thickness=2);
>plot2d([A[1],B[1],C[1]],[A[2],B[2],C[2]],>points,style="o",color=red,>add):
```

![Penggunaan Software EMT untuk Plot 2D-086](img/Penggunaan%20Software%20EMT%20untuk%20Plot%202D-086.png)

Poligon beraturan segi-$n$:

```
>n=6; t=linspace(0,2*pi,n+1);
>plot2d(cos(t),sin(t),r=1.3,color=blue,thickness=2):
```

![Penggunaan Software EMT untuk Plot 2D-087](img/Penggunaan%20Software%20EMT%20untuk%20Plot%202D-087.png)

```
>n=8; t=linspace(0,2*pi,n+1);
>plot2d(cos(t),sin(t),r=1.3,>filled,fillcolor=rgb(0.85,0.92,1)):
```

![Penggunaan Software EMT untuk Plot 2D-088](img/Penggunaan%20Software%20EMT%20untuk%20Plot%202D-088.png)

```
>t=linspace(0,2*pi,6);
>plot2d(cos(t),sin(t),r=1.3,color=red,thickness=2);
>t2=linspace(0,2*pi,200);
>plot2d(cos(t2),sin(t2),color=blue,style="--",>add):
```

![Penggunaan Software EMT untuk Plot 2D-089](img/Penggunaan%20Software%20EMT%20untuk%20Plot%202D-089.png)

### 8.2 Irisan Kerucut (Parabola, Elips, dan Hiperbola)

```
>plot2d("y^2-4*x",xmin=-1,xmax=5,ymin=-4,ymax=4,level=0,color=red,thickness=2);
>plot2d(1,0,>points,style="o",color=blue,>add);
>label("Fokus (1,0)",1.2,0.3):
```

![Penggunaan Software EMT untuk Plot 2D-090](img/Penggunaan%20Software%20EMT%20untuk%20Plot%202D-090.png)

```
>plot2d("x^2/9+y^2/4-1",r=3.5,level=0,color=blue,thickness=2);
>c=sqrt(9-4);
>plot2d([-c,c],[0,0],>points,style="o",color=red,>add):
```

![Penggunaan Software EMT untuk Plot 2D-091](img/Penggunaan%20Software%20EMT%20untuk%20Plot%202D-091.png)

```
>plot2d("x^2/4-y^2/9-1",r=5,level=0,color=green,thickness=2);
>plot2d(["3/2*x","-3/2*x"],-5,5,color=gray,style="--",>add):
```

![Penggunaan Software EMT untuk Plot 2D-092](img/Penggunaan%20Software%20EMT%20untuk%20Plot%202D-092.png)

## 9. Eksplorasi dan Variasi Grafik 2D Lanjutan

Bagian ini menyajikan rangkaian eksplorasi lengkap grafik 2D untuk berbagai fungsi aljabar, transenden, rasional, fungsi tangga, kurva parametrik kompleks, fraktal sederhana, dan simulasi gelombang:

```
// Variasi Plot 2D ke-93
>plot2d("x^4-4*x^2+1",-2.2,2.2,color=blue,thickness=2):
```

![Penggunaan Software EMT untuk Plot 2D-093](img/Penggunaan%20Software%20EMT%20untuk%20Plot%202D-093.png)

```
// Variasi Plot 2D ke-94
>plot2d("(x^2-1)/(x^2+1)",-5,5,color=red,thickness=2):
```

![Penggunaan Software EMT untuk Plot 2D-094-large](img/Penggunaan%20Software%20EMT%20untuk%20Plot%202D-094-large.png)

![Penggunaan Software EMT untuk Plot 2D-094](img/Penggunaan%20Software%20EMT%20untuk%20Plot%202D-094.png)

```
// Variasi Plot 2D ke-95
>plot2d("x/(x^2-4)",-5,5,-5,5,color=blue,thickness=2):
```

![Penggunaan Software EMT untuk Plot 2D-095](img/Penggunaan%20Software%20EMT%20untuk%20Plot%202D-095.png)

```
// Variasi Plot 2D ke-96
>plot2d("(x^2-4)/(x-1)",-5,6,-10,10,color=green,thickness=2):
```

![Penggunaan Software EMT untuk Plot 2D-096](img/Penggunaan%20Software%20EMT%20untuk%20Plot%202D-096.png)

```
// Variasi Plot 2D ke-97
>plot2d("floor(x)",-3,3,-3.5,3.5,color=red,thickness=2):
```

![Penggunaan Software EMT untuk Plot 2D-097-large](img/Penggunaan%20Software%20EMT%20untuk%20Plot%202D-097-large.png)

![Penggunaan Software EMT untuk Plot 2D-097](img/Penggunaan%20Software%20EMT%20untuk%20Plot%202D-097.png)

```
// Variasi Plot 2D ke-98
>plot2d("ceil(x)",-3,3,-3.5,3.5,color=blue,thickness=2):
```

![Penggunaan Software EMT untuk Plot 2D-098](img/Penggunaan%20Software%20EMT%20untuk%20Plot%202D-098.png)

```
// Variasi Plot 2D ke-99
>plot2d("x-floor(x)",-2,3,-0.2,1.2,color=magenta,thickness=2):
```

![Penggunaan Software EMT untuk Plot 2D-099](img/Penggunaan%20Software%20EMT%20untuk%20Plot%202D-099.png)

```
// Variasi Plot 2D ke-100
>plot2d("sign(x)",-3,3,-1.5,1.5,color=black,thickness=2):
```

![Penggunaan Software EMT untuk Plot 2D-100](img/Penggunaan%20Software%20EMT%20untuk%20Plot%202D-100.png)

```
// Variasi Plot 2D ke-101
>plot2d("sinh(x)",-3,3,color=blue,thickness=2):
```

![Penggunaan Software EMT untuk Plot 2D-101-large](img/Penggunaan%20Software%20EMT%20untuk%20Plot%202D-101-large.png)

![Penggunaan Software EMT untuk Plot 2D-101](img/Penggunaan%20Software%20EMT%20untuk%20Plot%202D-101.png)

```
// Variasi Plot 2D ke-102
>plot2d("cosh(x)",-3,3,color=red,thickness=2):
```

![Penggunaan Software EMT untuk Plot 2D-102-large](img/Penggunaan%20Software%20EMT%20untuk%20Plot%202D-102-large.png)

![Penggunaan Software EMT untuk Plot 2D-102](img/Penggunaan%20Software%20EMT%20untuk%20Plot%202D-102.png)

```
// Variasi Plot 2D ke-103
>plot2d("tanh(x)",-4,4,-1.3,1.3,color=green,thickness=2):
```

![Penggunaan Software EMT untuk Plot 2D-103](img/Penggunaan%20Software%20EMT%20untuk%20Plot%202D-103.png)

```
// Variasi Plot 2D ke-104
>plot2d(["sinh(x)","cosh(x)","tanh(x)"],-2.5,2.5,-4,4,color=[blue,red,green]):
```

![Penggunaan Software EMT untuk Plot 2D-104](img/Penggunaan%20Software%20EMT%20untuk%20Plot%202D-104.png)

```
// Variasi Plot 2D ke-105
>plot2d("asin(x)",-1,1,color=blue,thickness=2):
```

![Penggunaan Software EMT untuk Plot 2D-105](img/Penggunaan%20Software%20EMT%20untuk%20Plot%202D-105.png)

```
// Variasi Plot 2D ke-106
>plot2d("acos(x)",-1,1,color=red,thickness=2):
```

![Penggunaan Software EMT untuk Plot 2D-106](img/Penggunaan%20Software%20EMT%20untuk%20Plot%202D-106.png)

```
// Variasi Plot 2D ke-107
>plot2d("atan(x)",-6,6,-2,2,color=green,thickness=2):
```

![Penggunaan Software EMT untuk Plot 2D-107-large](img/Penggunaan%20Software%20EMT%20untuk%20Plot%202D-107-large.png)

![Penggunaan Software EMT untuk Plot 2D-107](img/Penggunaan%20Software%20EMT%20untuk%20Plot%202D-107.png)

```
// Variasi Plot 2D ke-108
>plot2d("sin(x)+sin(2*x)/2+sin(3*x)/3",0,4*pi,color=blue,thickness=2):
```

![Penggunaan Software EMT untuk Plot 2D-108](img/Penggunaan%20Software%20EMT%20untuk%20Plot%202D-108.png)

```
// Variasi Plot 2D ke-109
>plot2d("sin(x)+sin(3*x)/3+sin(5*x)/5+sin(7*x)/7",0,4*pi,color=red,thickness=2):
```

![Penggunaan Software EMT untuk Plot 2D-109](img/Penggunaan%20Software%20EMT%20untuk%20Plot%202D-109.png)

```
// Variasi Plot 2D ke-110
>plot2d("cos(x)+cos(3*x)/9+cos(5*x)/25",0,4*pi,color=green,thickness=2):
```

![Penggunaan Software EMT untuk Plot 2D-110](img/Penggunaan%20Software%20EMT%20untuk%20Plot%202D-110.png)

```
// Variasi Plot 2D ke-111
>plot2d("sin(10*x)*sin(x)",0,2*pi,n=600,color=blue):
```

![Penggunaan Software EMT untuk Plot 2D-111](img/Penggunaan%20Software%20EMT%20untuk%20Plot%202D-111.png)

```
// Variasi Plot 2D ke-112
>plot2d("cos(20*x)*exp(-0.5*x^2)",-3,3,n=800,color=red):
```

![Penggunaan Software EMT untuk Plot 2D-112](img/Penggunaan%20Software%20EMT%20untuk%20Plot%202D-112.png)

```
// Variasi Plot 2D ke-113
>plot2d("x^2*sin(1/x)",-0.4,0.4,n=600,color=blue):
```

![Penggunaan Software EMT untuk Plot 2D-113](img/Penggunaan%20Software%20EMT%20untuk%20Plot%202D-113.png)

```
// Variasi Plot 2D ke-114
>plot2d("abs(sin(x))",0,3*pi,color=red,thickness=2):
```

![Penggunaan Software EMT untuk Plot 2D-114](img/Penggunaan%20Software%20EMT%20untuk%20Plot%202D-114.png)

```
// Variasi Plot 2D ke-115
>plot2d("sqrt(abs(x))",-4,4,color=blue,thickness=2):
```

![Penggunaan Software EMT untuk Plot 2D-115](img/Penggunaan%20Software%20EMT%20untuk%20Plot%202D-115.png)

```
// Variasi Plot 2D ke-116
>plot2d("x^(1/3)",-8,8,color=green,thickness=2):
```

![Penggunaan Software EMT untuk Plot 2D-116](img/Penggunaan%20Software%20EMT%20untuk%20Plot%202D-116.png)

```
// Variasi Plot 2D ke-117
>plot2d("x^(2/3)",-4,4,color=red,thickness=2):
```

![Penggunaan Software EMT untuk Plot 2D-117](img/Penggunaan%20Software%20EMT%20untuk%20Plot%202D-117.png)

```
// Variasi Plot 2D ke-118
>plot2d("2^(-x^2)",-3,3,color=blue,thickness=2):
```

![Penggunaan Software EMT untuk Plot 2D-118](img/Penggunaan%20Software%20EMT%20untuk%20Plot%202D-118.png)

```
// Variasi Plot 2D ke-119
>plot2d("x*exp(-x)",0,6,color=red,thickness=2):
```

![Penggunaan Software EMT untuk Plot 2D-119](img/Penggunaan%20Software%20EMT%20untuk%20Plot%202D-119.png)

```
// Variasi Plot 2D ke-120
>plot2d("x^2*exp(-x)",0,8,color=blue,thickness=2):
```

![Penggunaan Software EMT untuk Plot 2D-120](img/Penggunaan%20Software%20EMT%20untuk%20Plot%202D-120.png)

```
// Variasi Plot 2D ke-121
>plot2d("log(1+x^2)",-4,4,color=green,thickness=2):
```

![Penggunaan Software EMT untuk Plot 2D-121](img/Penggunaan%20Software%20EMT%20untuk%20Plot%202D-121.png)

```
// Variasi Plot 2D ke-122
>plot2d("x*log(x)",0.01,3,color=magenta,thickness=2):
```

![Penggunaan Software EMT untuk Plot 2D-122](img/Penggunaan%20Software%20EMT%20untuk%20Plot%202D-122.png)

```
// Variasi Plot 2D ke-123
>plot2d("1/(1+exp(-x))",-6,6,-0.1,1.1,color=blue,thickness=2,title="Fungsi Sigmoid"):
```

![Penggunaan Software EMT untuk Plot 2D-123](img/Penggunaan%20Software%20EMT%20untuk%20Plot%202D-123.png)

```
// Variasi Plot 2D ke-124
>plot2d("max(0,x)",-3,3,-0.5,3.5,color=red,thickness=2,title="Fungsi ReLU"):
```

![Penggunaan Software EMT untuk Plot 2D-124](img/Penggunaan%20Software%20EMT%20untuk%20Plot%202D-124.png)

```
// Variasi Plot 2D ke-125
>plot2d("log(1+exp(x))",-4,4,color=green,thickness=2,title="Fungsi Softplus"):
```

![Penggunaan Software EMT untuk Plot 2D-125](img/Penggunaan%20Software%20EMT%20untuk%20Plot%202D-125.png)

```
// Variasi Plot 2D ke-126
>t=linspace(0,2*pi,400);
>plot2d(2*cos(t)+sin(2*t),2*sin(t)+cos(2*t),r=3.2,color=blue):
```

![Penggunaan Software EMT untuk Plot 2D-126](img/Penggunaan%20Software%20EMT%20untuk%20Plot%202D-126.png)

```
// Variasi Plot 2D ke-127
>t=linspace(0,2*pi,500);
>plot2d(cos(t)+0.5*cos(7*t),sin(t)+0.5*sin(7*t),r=1.8,color=red):
```

![Penggunaan Software EMT untuk Plot 2D-127](img/Penggunaan%20Software%20EMT%20untuk%20Plot%202D-127.png)

```
// Variasi Plot 2D ke-128
>t=linspace(0,2*pi,600);
>plot2d(cos(t)+0.4*cos(12*t),sin(t)+0.4*sin(12*t),r=1.6,color=blue):
```

![Penggunaan Software EMT untuk Plot 2D-128](img/Penggunaan%20Software%20EMT%20untuk%20Plot%202D-128.png)

```
// Variasi Plot 2D ke-129
>t=linspace(0,2*pi,600);
>plot2d(cos(t)-0.4*cos(12*t),sin(t)+0.4*sin(12*t),r=1.6,color=green):
```

![Penggunaan Software EMT untuk Plot 2D-129](img/Penggunaan%20Software%20EMT%20untuk%20Plot%202D-129.png)

```
// Variasi Plot 2D ke-130
>t=linspace(0,12*pi,1500);
>r=exp(cos(t))-2*cos(4*t)+sin(t/12)^5;
>plot2d(r*cos(t),r*sin(t),r=4.5,color=magenta):
```

![Penggunaan Software EMT untuk Plot 2D-130](img/Penggunaan%20Software%20EMT%20untuk%20Plot%202D-130.png)

```
// Variasi Plot 2D ke-131
>t=linspace(0,2*pi,400); r=2*cos(2*t);
>plot2d(r*cos(t),r*sin(t),r=2.2,color=red,thickness=2):
```

![Penggunaan Software EMT untuk Plot 2D-131](img/Penggunaan%20Software%20EMT%20untuk%20Plot%202D-131.png)

```
// Variasi Plot 2D ke-132
>t=linspace(0,2*pi,400); r=2*sin(3*t);
>plot2d(r*cos(t),r*sin(t),r=2.2,color=blue,thickness=2):
```

![Penggunaan Software EMT untuk Plot 2D-132-large](img/Penggunaan%20Software%20EMT%20untuk%20Plot%202D-132-large.png)

![Penggunaan Software EMT untuk Plot 2D-132](img/Penggunaan%20Software%20EMT%20untuk%20Plot%202D-132.png)

```
// Variasi Plot 2D ke-133
>t=linspace(0,4*pi,500); r=sin(5*t/2);
>plot2d(r*cos(t),r*sin(t),r=1.2,color=green,thickness=2):
```

![Penggunaan Software EMT untuk Plot 2D-133](img/Penggunaan%20Software%20EMT%20untuk%20Plot%202D-133.png)

```
// Variasi Plot 2D ke-134
>t=linspace(0,2*pi,400); r=1.5+cos(5*t);
>plot2d(r*cos(t),r*sin(t),r=2.8,color=red,thickness=2):
```

![Penggunaan Software EMT untuk Plot 2D-134](img/Penggunaan%20Software%20EMT%20untuk%20Plot%202D-134.png)

```
// Variasi Plot 2D ke-135
>t=linspace(0,2*pi,500); r=1+0.5*sin(8*t);
>plot2d(r*cos(t),r*sin(t),r=1.8,color=blue,thickness=2):
```

![Penggunaan Software EMT untuk Plot 2D-135](img/Penggunaan%20Software%20EMT%20untuk%20Plot%202D-135.png)

```
// Variasi Plot 2D ke-136
>t=linspace(0,2*pi,400); r=2/(1+0.5*cos(t));
>plot2d(r*cos(t),r*sin(t),r=4.5,color=red,thickness=2):
```

![Penggunaan Software EMT untuk Plot 2D-136](img/Penggunaan%20Software%20EMT%20untuk%20Plot%202D-136.png)

```
// Variasi Plot 2D ke-137
>t=linspace(-2.2,2.2,400); r=2/(1+cos(t));
>plot2d(r*cos(t),r*sin(t),xmin=-4,xmax=4,ymin=-5,ymax=5,color=blue,thickness=2):
```

![Penggunaan Software EMT untuk Plot 2D-137](img/Penggunaan%20Software%20EMT%20untuk%20Plot%202D-137.png)

```
// Variasi Plot 2D ke-138
>t=linspace(0,2*pi,500); r=1/(1+1.5*cos(t));
>plot2d(r*cos(t),r*sin(t),r=5,color=green,thickness=2):
```

![Penggunaan Software EMT untuk Plot 2D-138](img/Penggunaan%20Software%20EMT%20untuk%20Plot%202D-138.png)

```
// Variasi Plot 2D ke-139
>plot2d("x^2+y^2-2*x",r=2.5,level=0,color=blue,thickness=2):
```

![Penggunaan Software EMT untuk Plot 2D-139](img/Penggunaan%20Software%20EMT%20untuk%20Plot%202D-139.png)

```
// Variasi Plot 2D ke-140
>plot2d("x^2+y^2+4*y",r=4.5,level=0,color=red,thickness=2):
```

![Penggunaan Software EMT untuk Plot 2D-140](img/Penggunaan%20Software%20EMT%20untuk%20Plot%202D-140.png)

```
// Variasi Plot 2D ke-141
>plot2d("(x-1)^2/4+(y+1)^2/9-1",r=4.5,level=0,color=green,thickness=2):
```

![Penggunaan Software EMT untuk Plot 2D-141](img/Penggunaan%20Software%20EMT%20untuk%20Plot%202D-141.png)

```
// Variasi Plot 2D ke-142
>plot2d("x^4+y^4-1",r=1.3,level=0,color=blue,thickness=2):
```

![Penggunaan Software EMT untuk Plot 2D-142](img/Penggunaan%20Software%20EMT%20untuk%20Plot%202D-142.png)

```
// Variasi Plot 2D ke-143
>plot2d("abs(x)^(1/2)+abs(y)^(1/2)-1",r=1.3,level=0,color=red,thickness=2):
```

![Penggunaan Software EMT untuk Plot 2D-143](img/Penggunaan%20Software%20EMT%20untuk%20Plot%202D-143.png)

```
// Variasi Plot 2D ke-144
>plot2d("sin(x)*sin(y)-0.2",r=2*pi,level=0,color=blue,n=100):
```

![Penggunaan Software EMT untuk Plot 2D-144-large](img/Penggunaan%20Software%20EMT%20untuk%20Plot%202D-144-large.png)

![Penggunaan Software EMT untuk Plot 2D-144](img/Penggunaan%20Software%20EMT%20untuk%20Plot%202D-144.png)

```
// Variasi Plot 2D ke-145
>plot2d("cos(x^2+y^2)-0.5",r=3,level=0,color=red,n=120):
```

![Penggunaan Software EMT untuk Plot 2D-145](img/Penggunaan%20Software%20EMT%20untuk%20Plot%202D-145.png)

```
// Variasi Plot 2D ke-146
>plot2d("x^2*y-y^3",r=2,level=0,color=green,thickness=2):
```

![Penggunaan Software EMT untuk Plot 2D-146](img/Penggunaan%20Software%20EMT%20untuk%20Plot%202D-146.png)

```
// Variasi Plot 2D ke-147
>plot2d("x^2+x*y+y^2-3",r=2.5,level=0,color=blue,thickness=2):
```

![Penggunaan Software EMT untuk Plot 2D-147](img/Penggunaan%20Software%20EMT%20untuk%20Plot%202D-147.png)

```
// Variasi Plot 2D ke-148
>plot2d("x^2-4*x*y+y^2-1",r=3,level=0,color=red,thickness=2):
```

![Penggunaan Software EMT untuk Plot 2D-148](img/Penggunaan%20Software%20EMT%20untuk%20Plot%202D-148.png)

```
// Variasi Plot 2D ke-149
>plot2d("x^2+2*x*y+y^2-4",r=3,level=0,color=magenta,thickness=2):
```

![Penggunaan Software EMT untuk Plot 2D-149](img/Penggunaan%20Software%20EMT%20untuk%20Plot%202D-149.png)

```
// Variasi Plot 2D ke-150
>plot2d("x^3-3*x*y^2",r=2,>hue,>spectral):
```

![Penggunaan Software EMT untuk Plot 2D-150-large](img/Penggunaan%20Software%20EMT%20untuk%20Plot%202D-150-large.png)

![Penggunaan Software EMT untuk Plot 2D-150](img/Penggunaan%20Software%20EMT%20untuk%20Plot%202D-150.png)

```
// Variasi Plot 2D ke-151
>plot2d("3*x^2*y-y^3",r=2,>hue,>spectral):
```

![Penggunaan Software EMT untuk Plot 2D-151](img/Penggunaan%20Software%20EMT%20untuk%20Plot%202D-151.png)

```
// Variasi Plot 2D ke-152
>plot2d("atan2(y,x)",r=2,>hue,>spectral):
```

![Penggunaan Software EMT untuk Plot 2D-152-large](img/Penggunaan%20Software%20EMT%20untuk%20Plot%202D-152-large.png)

![Penggunaan Software EMT untuk Plot 2D-152](img/Penggunaan%20Software%20EMT%20untuk%20Plot%202D-152.png)

```
// Variasi Plot 2D ke-153
>plot2d("log(sqrt(x^2+y^2)+0.1)",r=2,>hue):
```

![Penggunaan Software EMT untuk Plot 2D-153](img/Penggunaan%20Software%20EMT%20untuk%20Plot%202D-153.png)

```
// Variasi Plot 2D ke-154
>plot2d("cos(3*x)+cos(3*y)",r=2,>hue,n=100):
```

![Penggunaan Software EMT untuk Plot 2D-154](img/Penggunaan%20Software%20EMT%20untuk%20Plot%202D-154.png)

```
// Variasi Plot 2D ke-155
>plot2d("sin(x+y)*cos(x-y)",r=pi,>hue,>spectral):
```

![Penggunaan Software EMT untuk Plot 2D-155](img/Penggunaan%20Software%20EMT%20untuk%20Plot%202D-155.png)

```
// Variasi Plot 2D ke-156
>plot2d("exp(-((x-1)^2+y^2))-exp(-((x+1)^2+y^2))",r=2.5,>hue,>spectral):
```

![Penggunaan Software EMT untuk Plot 2D-156](img/Penggunaan%20Software%20EMT%20untuk%20Plot%202D-156.png)

```
// Variasi Plot 2D ke-157
>plot2d("1/sqrt((x-1)^2+y^2+0.1)+1/sqrt((x+1)^2+y^2+0.1)",r=2.5,>hue):
```

![Penggunaan Software EMT untuk Plot 2D-157](img/Penggunaan%20Software%20EMT%20untuk%20Plot%202D-157.png)

```
// Variasi Plot 2D ke-158
>plot2d("1/sqrt((x-1)^2+y^2+0.1)-1/sqrt((x+1)^2+y^2+0.1)",r=2.5,>hue,>spectral):
```

![Penggunaan Software EMT untuk Plot 2D-158](img/Penggunaan%20Software%20EMT%20untuk%20Plot%202D-158.png)

```
// Variasi Plot 2D ke-159
>x=linspace(-2,2,200);
>plot2d(x,4-x^2,>filled,fillcolor=rgb(0.85,0.92,1));
>plot2d("4-x^2",-2.5,2.5,color=blue,thickness=2,>add):
```

![Penggunaan Software EMT untuk Plot 2D-159](img/Penggunaan%20Software%20EMT%20untuk%20Plot%202D-159.png)

```
// Variasi Plot 2D ke-160
>x=linspace(0,2*pi,300);
>plot2d(x,sin(x)^2,>filled,fillcolor=rgb(1,0.88,0.88)):
```

![Penggunaan Software EMT untuk Plot 2D-160](img/Penggunaan%20Software%20EMT%20untuk%20Plot%202D-160.png)

```
// Variasi Plot 2D ke-161
>x=linspace(-pi/2,pi/2,200);
>plot2d(x,cos(x),>filled,fillcolor=rgb(0.88,1,0.88)):
```

![Penggunaan Software EMT untuk Plot 2D-161](img/Penggunaan%20Software%20EMT%20untuk%20Plot%202D-161.png)

```
// Variasi Plot 2D ke-162
>x=linspace(1,4,150);
>plot2d([x,fliplr(x)],[1/x,zeros(size(x))],>filled,fillcolor=cyan);
>plot2d("1/x",0.5,4.5,color=blue,thickness=2,>add):
```

![Penggunaan Software EMT untuk Plot 2D-162](img/Penggunaan%20Software%20EMT%20untuk%20Plot%202D-162.png)

```
// Variasi Plot 2D ke-163
>t=linspace(0,2*pi,200);
>plot2d(cos(t),sin(t),>filled,fillcolor=yellow,r=1.3):
```

![Penggunaan Software EMT untuk Plot 2D-163-large](img/Penggunaan%20Software%20EMT%20untuk%20Plot%202D-163-large.png)

![Penggunaan Software EMT untuk Plot 2D-163](img/Penggunaan%20Software%20EMT%20untuk%20Plot%202D-163.png)

```
// Variasi Plot 2D ke-164
>t=linspace(0,2*pi,200);
>plot2d(2*cos(t),sin(t),>filled,fillcolor=orange,r=2.3):
```

![Penggunaan Software EMT untuk Plot 2D-164-large](img/Penggunaan%20Software%20EMT%20untuk%20Plot%202D-164-large.png)

![Penggunaan Software EMT untuk Plot 2D-164](img/Penggunaan%20Software%20EMT%20untuk%20Plot%202D-164.png)

```
// Variasi Plot 2D ke-165
>px=[-2,2,0]; py=[-1,-1,2];
>plot2d(px,py,>filled,fillcolor=rgb(0.8,0.8,1),r=2.5):
```

![Penggunaan Software EMT untuk Plot 2D-165](img/Penggunaan%20Software%20EMT%20untuk%20Plot%202D-165.png)

```
// Variasi Plot 2D ke-166
>px=[-1,1,1,-1]; py=[-1,-1,1,1];
>plot2d(px,py,>filled,fillcolor=rgb(1,0.8,0.8),r=1.5):
```

![Penggunaan Software EMT untuk Plot 2D-166-large](img/Penggunaan%20Software%20EMT%20untuk%20Plot%202D-166-large.png)

![Penggunaan Software EMT untuk Plot 2D-166](img/Penggunaan%20Software%20EMT%20untuk%20Plot%202D-166.png)

```
// Variasi Plot 2D ke-167
>t=linspace(0,2*pi,11); r=1+0.5*(-1)^(0:10);
>plot2d(r*cos(t),r*sin(t),>filled,fillcolor=gold,r=1.8):
```

![Penggunaan Software EMT untuk Plot 2D-167](img/Penggunaan%20Software%20EMT%20untuk%20Plot%202D-167.png)

```
// Variasi Plot 2D ke-168
>x=1:10; y=[4,7,9,6,11,14,12,16,19,17];
>plot2d(x,y,>bar,fillcolor=steelblue,xmin=0,xmax=11,ymin=0,ymax=22):
```

![Penggunaan Software EMT untuk Plot 2D-168-large](img/Penggunaan%20Software%20EMT%20untuk%20Plot%202D-168-large.png)

![Penggunaan Software EMT untuk Plot 2D-168](img/Penggunaan%20Software%20EMT%20untuk%20Plot%202D-168.png)

```
// Variasi Plot 2D ke-169
>x=1:8; y=[20,15,25,30,18,22,28,35];
>plot2d(x,y,>bar,fillcolor=seagreen,xmin=0,xmax=9,ymin=0,ymax=40):
```

![Penggunaan Software EMT untuk Plot 2D-169-large](img/Penggunaan%20Software%20EMT%20untuk%20Plot%202D-169-large.png)

![Penggunaan Software EMT untuk Plot 2D-169](img/Penggunaan%20Software%20EMT%20untuk%20Plot%202D-169.png)

```
// Variasi Plot 2D ke-170
>x=exponential(1,800);
>plot2d(x,>histo,n=20,fillcolor=salmon):
```

![Penggunaan Software EMT untuk Plot 2D-170-large](img/Penggunaan%20Software%20EMT%20untuk%20Plot%202D-170-large.png)

![Penggunaan Software EMT untuk Plot 2D-170](img/Penggunaan%20Software%20EMT%20untuk%20Plot%202D-170.png)

```
// Variasi Plot 2D ke-171
>x=uniform(1,1000);
>plot2d(x,>histo,n=10,fillcolor=skyblue):
```

![Penggunaan Software EMT untuk Plot 2D-171](img/Penggunaan%20Software%20EMT%20untuk%20Plot%202D-171.png)

```
// Variasi Plot 2D ke-172
>x=normal(1,200); y=0.7*x+0.5*normal(1,200);
>plot2d(x,y,>points,style="o",color=blue,r=3.5):
```

![Penggunaan Software EMT untuk Plot 2D-172](img/Penggunaan%20Software%20EMT%20untuk%20Plot%202D-172.png)

```
// Variasi Plot 2D ke-173
>x=linspace(0,5,25); y=2*exp(0.4*x)+normal(1,25)*0.5;
>plot2d(x,y,>points,style="*",color=red);
>plot2d("2*exp(0.4*x)",0,5,color=blue,thickness=2,>add):
```

![Penggunaan Software EMT untuk Plot 2D-173](img/Penggunaan%20Software%20EMT%20untuk%20Plot%202D-173.png)

```
// Variasi Plot 2D ke-174
>x=linspace(0,2*pi,30); y=3*sin(x)+normal(1,30)*0.3;
>plot2d(x,y,>points,style="o",color=darkgreen);
>plot2d("3*sin(x)",0,2*pi,color=red,thickness=2,>add):
```

![Penggunaan Software EMT untuk Plot 2D-174](img/Penggunaan%20Software%20EMT%20untuk%20Plot%202D-174.png)

```
// Variasi Plot 2D ke-175
>vectorfield("y","-sin(x)",-4,4,-2.5,2.5,n=18,color=blue):
```

![Penggunaan Software EMT untuk Plot 2D-175](img/Penggunaan%20Software%20EMT%20untuk%20Plot%202D-175.png)

```
// Variasi Plot 2D ke-176
>vectorfield("y","x-x^3",-2,2,-2,2,n=18,color=red):
```

![Penggunaan Software EMT untuk Plot 2D-176](img/Penggunaan%20Software%20EMT%20untuk%20Plot%202D-176.png)

```
// Variasi Plot 2D ke-177
>vectorfield("x*(1-y)","y*(x-1)",0,2.5,0,2.5,n=16,color=darkgreen):
```

![Penggunaan Software EMT untuk Plot 2D-177](img/Penggunaan%20Software%20EMT%20untuk%20Plot%202D-177.png)

```
// Variasi Plot 2D ke-178
>vectorfield("-x-y","x-y",-2,2,-2,2,n=16,color=purple):
```

![Penggunaan Software EMT untuk Plot 2D-178](img/Penggunaan%20Software%20EMT%20untuk%20Plot%202D-178.png)

```
// Variasi Plot 2D ke-179
>vectorfield("x+y","x-y",-2,2,-2,2,n=16,color=navy):
```

![Penggunaan Software EMT untuk Plot 2D-179](img/Penggunaan%20Software%20EMT%20untuk%20Plot%202D-179.png)

```
// Variasi Plot 2D ke-180
>vectorfield("1","y*(1-y)",0,5,-0.2,1.4,n=16,color=gray);
>plot2d("1/(1+4*exp(-x))",0,5,color=red,thickness=2,>add):
```

![Penggunaan Software EMT untuk Plot 2D-180](img/Penggunaan%20Software%20EMT%20untuk%20Plot%202D-180.png)

```
// Variasi Plot 2D ke-181
>vectorfield("1","-2*y+exp(-x)",0,3,-1,2,n=16,color=gray);
>plot2d("exp(-x)-exp(-2*x)",0,3,color=blue,thickness=2,>add):
```

![Penggunaan Software EMT untuk Plot 2D-181](img/Penggunaan%20Software%20EMT%20untuk%20Plot%202D-181.png)

```
// Variasi Plot 2D ke-182
>plot2d("x^3-6*x^2+11*x-6",0.5,3.5,color=blue,thickness=2);
>plot2d([1,2,3],[0,0,0],>points,style="o",color=red,>add):
```

![Penggunaan Software EMT untuk Plot 2D-182](img/Penggunaan%20Software%20EMT%20untuk%20Plot%202D-182.png)

```
// Variasi Plot 2D ke-183
>plot2d("x^4-5*x^2+4",-2.5,2.5,color=red,thickness=2);
>plot2d([-2,-1,1,2],[0,0,0,0],>points,style="o",color=blue,>add):
```

![Penggunaan Software EMT untuk Plot 2D-183](img/Penggunaan%20Software%20EMT%20untuk%20Plot%202D-183.png)

```
// Variasi Plot 2D ke-184
>plot2d("x^2+2*x-3",-4,2,color=blue,thickness=2);
>plot2d("2*x+1",-4,2,color=red,thickness=2,>add);
>plot2d([-2,2],[ -3,5],>points,style="o",color=black,>add):
```

![Penggunaan Software EMT untuk Plot 2D-184](img/Penggunaan%20Software%20EMT%20untuk%20Plot%202D-184.png)

```
// Variasi Plot 2D ke-185
>plot2d("sin(x)",-2*pi,2*pi,color=blue,thickness=2);
>plot2d("x-x^3/6",-2.5,2.5,color=red,style="--",thickness=2,>add):
```

![Penggunaan Software EMT untuk Plot 2D-185](img/Penggunaan%20Software%20EMT%20untuk%20Plot%202D-185.png)

```
// Variasi Plot 2D ke-186
>plot2d("cos(x)",-2*pi,2*pi,color=blue,thickness=2);
>plot2d("1-x^2/2+x^4/24",-3,3,color=green,style="--",thickness=2,>add):
```

![Penggunaan Software EMT untuk Plot 2D-186](img/Penggunaan%20Software%20EMT%20untuk%20Plot%202D-186.png)

```
// Variasi Plot 2D ke-187
>plot2d("exp(x)",-2,2,color=blue,thickness=2);
>plot2d(["1+x","1+x+x^2/2","1+x+x^2/2+x^3/6"],-2,2,style="--",>add):
```

![Penggunaan Software EMT untuk Plot 2D-187](img/Penggunaan%20Software%20EMT%20untuk%20Plot%202D-187.png)

```
// Variasi Plot 2D ke-188
>plot2d("log(1+x)",-0.9,2,color=blue,thickness=2);
>plot2d(["x","x-x^2/2","x-x^2/2+x^3/3"],-0.9,2,style="--",>add):
```

![Penggunaan Software EMT untuk Plot 2D-188](img/Penggunaan%20Software%20EMT%20untuk%20Plot%202D-188.png)

```
// Variasi Plot 2D ke-189
>plot2d("1/(1-x)",-2,0.8,color=blue,thickness=2);
>plot2d("1+x+x^2+x^3+x^4",-2,0.8,color=red,style="--",thickness=2,>add):
```

![Penggunaan Software EMT untuk Plot 2D-189](img/Penggunaan%20Software%20EMT%20untuk%20Plot%202D-189.png)

```
// Variasi Plot 2D ke-190
>plot2d("sqrt(1+x)",-1,3,color=blue,thickness=2);
>plot2d("1+x/2-x^2/8",-1,3,color=green,style="--",thickness=2,>add):
```

![Penggunaan Software EMT untuk Plot 2D-190](img/Penggunaan%20Software%20EMT%20untuk%20Plot%202D-190.png)

```
// Variasi Plot 2D ke-191
>plot2d("x^3-3*x+1",-2.2,2.2,color=blue,thickness=2);
>plot2d("3*x^2-3",-2.2,2.2,color=red,style="--",>add);
>plot2d("6*x",-2.2,2.2,color=green,style=".",>add):
```

![Penggunaan Software EMT untuk Plot 2D-191](img/Penggunaan%20Software%20EMT%20untuk%20Plot%202D-191.png)

```
// Variasi Plot 2D ke-192
>plot2d("sin(x^2)",0,4,n=400,color=blue,thickness=2,title="Integral Fresnel"):
```

![Penggunaan Software EMT untuk Plot 2D-192](img/Penggunaan%20Software%20EMT%20untuk%20Plot%202D-192.png)

```
// Variasi Plot 2D ke-193
>plot2d("cos(x^2)",0,4,n=400,color=red,thickness=2):
```

![Penggunaan Software EMT untuk Plot 2D-193](img/Penggunaan%20Software%20EMT%20untuk%20Plot%202D-193.png)

```
// Variasi Plot 2D ke-194
>plot2d("besselj(0,x)",0,15,color=blue,thickness=2,title="Fungsi Bessel J0"):
```

![Penggunaan Software EMT untuk Plot 2D-194](img/Penggunaan%20Software%20EMT%20untuk%20Plot%202D-194.png)

```
// Variasi Plot 2D ke-195
>plot2d(["besselj(0,x)","besselj(1,x)","besselj(2,x)"],0,15,color=[blue,red,green]):
```

![Penggunaan Software EMT untuk Plot 2D-195](img/Penggunaan%20Software%20EMT%20untuk%20Plot%202D-195.png)

```
// Variasi Plot 2D ke-196
>plot2d("gamma(x)",0.2,4.5,color=magenta,thickness=2,title="Fungsi Gamma"):
```

![Penggunaan Software EMT untuk Plot 2D-196](img/Penggunaan%20Software%20EMT%20untuk%20Plot%202D-196.png)

```
// Variasi Plot 2D ke-197
>plot2d("erf(x)",-3,3,-1.2,1.2,color=blue,thickness=2,title="Fungsi Galat (erf)"):
```

![Penggunaan Software EMT untuk Plot 2D-197](img/Penggunaan%20Software%20EMT%20untuk%20Plot%202D-197.png)

```
// Variasi Plot 2D ke-198
>plot2d("erfc(x)",-3,3,-0.2,2.2,color=red,thickness=2):
```

![Penggunaan Software EMT untuk Plot 2D-198](img/Penggunaan%20Software%20EMT%20untuk%20Plot%202D-198.png)

```
// Variasi Plot 2D ke-199
>plot2d("exp(-x)*cos(4*x)",0,5,color=blue,thickness=2,title="Osilasi Teredam"):
```

![Penggunaan Software EMT untuk Plot 2D-199](img/Penggunaan%20Software%20EMT%20untuk%20Plot%202D-199.png)

```
// Variasi Plot 2D ke-200
>plot2d("sin(10*x)+sin(11*x)",0,4*pi,n=800,color=red,title="Fenomena Layangan"):
```

![Penggunaan Software EMT untuk Plot 2D-200](img/Penggunaan%20Software%20EMT%20untuk%20Plot%202D-200.png)

```
// Variasi Plot 2D ke-201
>plot2d("(1+0.5*cos(2*x))*cos(20*x)",0,2*pi,n=1000,color=blue,title="Modulasi Amplitudo"):
```

![Penggunaan Software EMT untuk Plot 2D-201](img/Penggunaan%20Software%20EMT%20untuk%20Plot%202D-201.png)

```
// Variasi Plot 2D ke-202
>plot2d("cos(15*x+3*sin(2*x))",0,2*pi,n=1000,color=green,title="Modulasi Frekuensi"):
```

![Penggunaan Software EMT untuk Plot 2D-202](img/Penggunaan%20Software%20EMT%20untuk%20Plot%202D-202.png)

```
// Variasi Plot 2D ke-203
>t=linspace(0,2*pi,300);
>plot2d(cos(t),sin(t),r=2,color=blue,thickness=2);
>plot2d(0.5*cos(t),0.5*sin(t),color=red,thickness=2,>add);
>plot2d(1.5*cos(t),1.5*sin(t),color=green,thickness=2,>add):
```

![Penggunaan Software EMT untuk Plot 2D-203](img/Penggunaan%20Software%20EMT%20untuk%20Plot%202D-203.png)

```
// Variasi Plot 2D ke-204
>t=linspace(-2,2,200);
>plot2d(cosh(t),sinh(t),r=4,color=blue,thickness=2);
>plot2d(-cosh(t),sinh(t),color=blue,thickness=2,>add):
```

![Penggunaan Software EMT untuk Plot 2D-204](img/Penggunaan%20Software%20EMT%20untuk%20Plot%202D-204.png)

```
// Variasi Plot 2D ke-205
>t=linspace(0,2*pi,400);
>plot2d(2*cos(t)-cos(2*t),2*sin(t)-sin(2*t),r=3.5,color=red,thickness=2,title="Kardioid"):
```

![Penggunaan Software EMT untuk Plot 2D-205](img/Penggunaan%20Software%20EMT%20untuk%20Plot%202D-205.png)

```
// Variasi Plot 2D ke-206
>t=linspace(0,2*pi,400);
>plot2d(3*cos(t)+cos(3*t),3*sin(t)-sin(3*t),r=4.5,color=blue,thickness=2,title="Deltoid"):
```

![Penggunaan Software EMT untuk Plot 2D-206](img/Penggunaan%20Software%20EMT%20untuk%20Plot%202D-206.png)

```
// Variasi Plot 2D ke-207
>t=linspace(0,2*pi,400);
>plot2d(4*cos(t)+cos(4*t),4*sin(t)-sin(4*t),r=5.5,color=green,thickness=2,title="Nefroid"):
```

![Penggunaan Software EMT untuk Plot 2D-207](img/Penggunaan%20Software%20EMT%20untuk%20Plot%202D-207.png)

```
// Variasi Plot 2D ke-208
>t=linspace(-3,3,400);
>plot2d(3*t/(1+t^3),3*t^2/(1+t^3),r=2.5,color=magenta,thickness=2):
```

![Penggunaan Software EMT untuk Plot 2D-208](img/Penggunaan%20Software%20EMT%20untuk%20Plot%202D-208.png)

```
// Variasi Plot 2D ke-209
>t=linspace(-2,2,400);
>plot2d(t^2-1,t*(t^2-1),r=3.5,color=blue,thickness=2):
```

![Penggunaan Software EMT untuk Plot 2D-209](img/Penggunaan%20Software%20EMT%20untuk%20Plot%202D-209.png)

```
// Variasi Plot 2D ke-210
>t=linspace(-1.5,1.5,400);
>plot2d(t^2,t^3,r=2.5,color=red,thickness=2,title="Parabola Semikubik"):
```

![Penggunaan Software EMT untuk Plot 2D-210](img/Penggunaan%20Software%20EMT%20untuk%20Plot%202D-210.png)

```
// Variasi Plot 2D ke-211
>t=linspace(0.1,4*pi,500);
>plot2d(2*(cos(t)+t*sin(t)),2*(sin(t)-t*cos(t)),r=25,color=blue,thickness=2,title="Involute Lingkaran"):
```

![Penggunaan Software EMT untuk Plot 2D-211](img/Penggunaan%20Software%20EMT%20untuk%20Plot%202D-211.png)

```
// Variasi Plot 2D ke-212
>t=linspace(-2*pi,2*pi,400);
>plot2d(2*t-sin(t),2-cos(t),xmin=-12,xmax=12,ymin=-1,ymax=4,color=green,thickness=2):
```

![Penggunaan Software EMT untuk Plot 2D-212](img/Penggunaan%20Software%20EMT%20untuk%20Plot%202D-212.png)

```
// Variasi Plot 2D ke-213
>t=linspace(-2*pi,2*pi,400);
>plot2d(t-2*sin(t),1-2*cos(t),xmin=-8,xmax=8,ymin=-2,ymax=4,color=red,thickness=2):
```

![Penggunaan Software EMT untuk Plot 2D-213](img/Penggunaan%20Software%20EMT%20untuk%20Plot%202D-213.png)

```
// Variasi Plot 2D ke-214
>plot2d("x^2+y^2-1",r=1.5,level=0,color=blue,thickness=2);
>plot2d("y-x^2+0.5",r=1.5,level=0,color=red,thickness=2,>add):
```

![Penggunaan Software EMT untuk Plot 2D-214](img/Penggunaan%20Software%20EMT%20untuk%20Plot%202D-214.png)

```
// Variasi Plot 2D ke-215
>plot2d("sin(x)-y",xmin=-2*pi,xmax=2*pi,ymin=-2,ymax=2,level=0,color=blue,thickness=2);
>plot2d("cos(x)-y",xmin=-2*pi,xmax=2*pi,ymin=-2,ymax=2,level=0,color=red,thickness=2,>add):
```

![Penggunaan Software EMT untuk Plot 2D-215](img/Penggunaan%20Software%20EMT%20untuk%20Plot%202D-215.png)

```
// Variasi Plot 2D ke-216
>x=linspace(0,2,200);
>plot2d([x,fliplr(x)],[sqrt(x),fliplr(x^2)],>filled,fillcolor=rgb(0.85,0.9,1));
>plot2d(["sqrt(x)","x^2"],-0.2,1.5,color=[blue,red],thickness=2,>add):
```

![Penggunaan Software EMT untuk Plot 2D-216](img/Penggunaan%20Software%20EMT%20untuk%20Plot%202D-216.png)

```
// Variasi Plot 2D ke-217
>figure(2,2);
>figure(1); t=linspace(0,2*pi,200); plot2d(cos(t),sin(t),r=1.2,color=blue,title="Lingkaran");
>figure(2); plot2d(2*cos(t),sin(t),r=2.2,color=red,title="Elips");
>figure(3); plot2d(cos(t)^3,sin(t)^3,r=1.2,color=green,title="Astroid");
>figure(4); plot2d((1+cos(t))*cos(t),(1+cos(t))*sin(t),r=2.2,color=magenta,title="Kardioid");
>figure(0):
```

![Penggunaan Software EMT untuk Plot 2D-217](img/Penggunaan%20Software%20EMT%20untuk%20Plot%202D-217.png)

```
// Variasi Plot 2D ke-218
>plot2d("sin(x)*exp(-0.2*x)",0,8*pi,n=500,color=blue,thickness=2,grid=3,title="Gelombang Teredam Eksponensial",xl="Waktu (t)",yl="Amplitudo"):
```

![Penggunaan Software EMT untuk Plot 2D-218](img/Penggunaan%20Software%20EMT%20untuk%20Plot%202D-218.png)

```
// Variasi Plot 2D ke-219
>plot2d(["sin(x)","sin(x)+sin(2*x)/2","sin(x)+sin(2*x)/2+sin(3*x)/3"],0,2*pi,color=[blue,red,green],thickness=2,title="Aproksimasi Deret Fourier"):
```

![Penggunaan Software EMT untuk Plot 2D-219](img/Penggunaan%20Software%20EMT%20untuk%20Plot%202D-219.png)

## 10. Daftar Pustaka

- Grothmann, R. (2024). *Euler Math Toolbox (EMT) Documentation and Tutorials: 2D Graphics and Plotting*. Tersedia di: <https://euler.rene-grothmann.de/>
- Maxima Developers. (2023). *Maxima, a Computer Algebra System: Manual and Reference*. Tersedia di: <https://maxima.sourceforge.io/>
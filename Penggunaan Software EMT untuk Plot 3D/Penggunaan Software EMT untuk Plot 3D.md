# Penggunaan Software EMT untuk Plot 3D

**Penulis:** Fawwaz Dhiya'ulhaq  
**NIM:** 25030630077  
**Lokasi:** Yogyakarta  
**Tanggal:** 4 Desember  

---

## Daftar Isi

1. [Menggambar Plot 3D dengan Euler](#1-menggambar-plot-3d-dengan-euler)
2. [Fungsi Dua Variabel](#2-fungsi-dua-variabel)
3. [Plot Kontur dan Kepadatan](#3-plot-kontur-dan-kepadatan)
4. [Plot Implisit 3D](#4-plot-implisit-3d)
5. [Memplot Data Matriks 3D](#5-memplot-data-matriks-3d)
6. [Permukaan Parametrik](#6-permukaan-parametrik)
7. [Anaglyph 3D (Kacamata Merah-Cyan)](#7-anaglyph-3d-kacamata-merah-cyan)
8. [Menggambar Kurva dan Titik dalam Ruang 3D](#8-menggambar-kurva-dan-titik-dalam-ruang-3d)
9. [Warna, Pencahayaan, dan Bayangan](#9-warna-pencahayaan-dan-bayangan)
10. [Kotak Sumbu, Label, dan Judul](#10-kotak-sumbu-label-dan-judul)
11. [Menggambar Beberapa Permukaan Sekaligus](#11-menggambar-beberapa-permukaan-sekaligus)
12. [Rendering Fotorealistik dengan POV-Ray](#12-rendering-fotorealistik-dengan-pov-ray)
13. [Pemrograman Objek Kustom di POV-Ray](#13-pemrograman-objek-kustom-di-pov-ray)
14. [Eksplorasi dan Variasi Grafik 3D Lanjutan](#14-eksplorasi-dan-variasi-grafik-3d-lanjutan)
15. [Daftar Pustaka](#15-daftar-pustaka)

---

## 1. Menggambar Plot 3D dengan Euler

Ini adalah pengenalan plot 3D di Euler. Kita memerlukan fungsi plot 3D untuk menggambar suatu fungsi dengan dua variabel:
* `plot3d(f)`: menggambar grafik fungsi $f(x,y)$ dalam 3D.
* `plot3d(x,y,z)`: menggambar permukaan dari matriks koordinat $x, y, z$.

Secara bawaan, fungsi akan dipetakan pada grid persegi panjang dengan pembagian sumbu $x$ dan $y$ yang sama. Titik-titik grid dihubungkan menggunakan warna berbeda untuk sisi atas dan sisi bawah permukaan.

```euler
>plot3d("x^2+y^2"):
```

<p align="center">
  <img src="img/Penggunaan%20Software%20EMT%20untuk%20Plot%203D-001.png" alt="Plot 3D 001" width="72%">
</p>

Kita dapat mengubah rasio aspek (`aspect`), sudut pandang (`angle`), ketinggian pandang (`height`), dan perbesaran (`zoom`) pada fungsi `plot3d`:

```euler
>plot3d("x^2+y^2",distance=3,zoom=2,angle=pi/6,height=pi/6):
```

<p align="center">
  <img src="img/Penggunaan%20Software%20EMT%20untuk%20Plot%203D-002.png" alt="Plot 3D 002" width="72%">
</p>

Pengaturan batas sumbu koordinat menggunakan parameter `xmin`, `xmax`, `ymin`, `ymax`, `zmin`, dan `zmax`:

```euler
>plot3d("x^2+y^2",xmin=0,xmax=2,ymin=0,ymax=2,zmin=0,zmax=5):
```

<p align="center">
  <img src="img/Penggunaan%20Software%20EMT%20untuk%20Plot%203D-003.png" alt="Plot 3D 003" width="72%">
</p>

---

## 2. Fungsi Dua Variabel

Untuk menggambar grafik fungsi dua variabel $f(x,y)$, kita dapat langsung menuliskan ekspresi fungsinya sebagai string maupun nama fungsi yang telah didefinisikan sebelumnya.

```euler
>plot3d("sin(x)*cos(y)",-pi,pi,-pi,pi):
```

<p align="center">
  <img src="img/Penggunaan%20Software%20EMT%20untuk%20Plot%203D-004.png" alt="Plot 3D 004" width="72%">
</p>

Kita juga dapat menggunakan `f(x,y)` yang didefinisikan dengan operator `:=` serta mengatur kerapatan grid menggunakan parameter `n`:

```euler
>function f(x,y) := exp(-(x^2+y^2))*cos(2*x)*cos(2*y)
>plot3d("f",-2,2,-2,2,n=80):
```

<p align="center">
  <img src="img/Penggunaan%20Software%20EMT%20untuk%20Plot%203D-005.png" alt="Plot 3D 005" width="72%">
</p>

Penggunaan opsi `>hue` menghasilkan pewarnaan kontinu berdasarkan nilai ketinggian $z$ tanpa garis jaring (*mesh*), atau dipadukan dengan garis kontur:

```euler
>plot3d("f",-2,2,-2,2,n=80,>hue,>levels,light=[1,1,1]):
```

<p align="center">
  <img src="img/Penggunaan%20Software%20EMT%20untuk%20Plot%203D-006.png" alt="Plot 3D 006" width="72%">
</p>

```euler
>plot3d("x^2-y^2",-2,2,-2,2,>hue,>spectral):
```

<p align="center">
  <img src="img/Penggunaan%20Software%20EMT%20untuk%20Plot%203D-007.png" alt="Plot 3D 007" width="72%">
</p>

```euler
>plot3d("x*y*exp(-x^2-y^2)",-2,2,-2,2,>hue,n=60):
```

<p align="center">
  <img src="img/Penggunaan%20Software%20EMT%20untuk%20Plot%203D-008.png" alt="Plot 3D 008" width="72%">
</p>

---

## 3. Plot Kontur dan Kepadatan

Plot kontur (*contour plot*) dan plot kepadatan (*density plot*) memproyeksikan ketinggian permukaan 3D ke bidang datar $(x,y)$:

```euler
>plot3d("x^2+2*y^2",-2,2,-2,2,>contour,>hue):
```

<p align="center">
  <img src="img/Penggunaan%20Software%20EMT%20untuk%20Plot%203D-009.png" alt="Plot 3D 009" width="72%">
</p>

Kita dapat menentukan daftar nilai level kontur secara eksplisit dengan parameter `level`:

```euler
>plot3d("sin(x)*cos(y)",-pi,pi,-pi,pi,level=-0.8:0.2:0.8,>contour):
```

<p align="center">
  <img src="img/Penggunaan%20Software%20EMT%20untuk%20Plot%203D-010.png" alt="Plot 3D 010" width="72%">
</p>

```euler
>plot3d("x^3-3*x*y^2",-2,2,-2,2,>hue,>contour,n=80):
```

<p align="center">
  <img src="img/Penggunaan%20Software%20EMT%20untuk%20Plot%203D-011.png" alt="Plot 3D 011" width="72%">
</p>

```euler
>plot2d("x^2+y^2",r=2,level=0.5:0.5:4,>contour):
```

<p align="center">
  <img src="img/Penggunaan%20Software%20EMT%20untuk%20Plot%203D-012.png" alt="Plot 3D 012" width="72%">
</p>

---

## 4. Plot Implisit 3D

Untuk menggambar permukaan implisit $F(x,y,z) = 0$ dalam ruang 3D, gunakan parameter `>implicit` pada perintah `plot3d`:

```euler
>plot3d("x^2+y^2+z^2-1",r=1.2,>implicit):
```

<p align="center">
  <img src="img/Penggunaan%20Software%20EMT%20untuk%20Plot%203D-013.png" alt="Plot 3D 013" width="72%">
</p>

```euler
>plot3d("(x^2+y^2+z^2)^2-4*(x^2+y^2)",r=2.2,>implicit,n=40):
```

<p align="center">
  <img src="img/Penggunaan%20Software%20EMT%20untuk%20Plot%203D-014.png" alt="Plot 3D 014" width="72%">
</p>

```euler
>plot3d("x^2+y^2-z^2-0.2",r=2,>implicit,>hue):
```

<p align="center">
  <img src="img/Penggunaan%20Software%20EMT%20untuk%20Plot%203D-015.png" alt="Plot 3D 015" width="72%">
</p>

```euler
>plot3d("x^2+y^2-z^2+0.2",r=2,>implicit,>hue):
```

<p align="center">
  <img src="img/Penggunaan%20Software%20EMT%20untuk%20Plot%203D-016.png" alt="Plot 3D 016" width="72%">
</p>

```euler
>plot3d("x^3+y^3+z^3-3*x*y*z-1",r=2,>implicit,n=40):
```

<p align="center">
  <img src="img/Penggunaan%20Software%20EMT%20untuk%20Plot%203D-017.png" alt="Plot 3D 017" width="72%">
</p>

---

## 5. Memplot Data Matriks 3D

Permukaan 3D dapat dibentuk langsung dari matriks koordinat $X, Y, Z$ yang dibangkitkan melalui fungsi `field(x,y)`:

```euler
>x=-1:0.1:1; y=x';
>Z=x^2-y^2;
>plot3d(x,y,Z):
```

<p align="center">
  <img src="img/Penggunaan%20Software%20EMT%20untuk%20Plot%203D-018.png" alt="Plot 3D 018" width="72%">
</p>

Menggunakan `field` untuk membangun grid dua dimensi secara langsung:

```euler
>{X,Y}=field(-2:0.1:2,-2:0.1:2);
>Z=sin(X^2+Y^2);
>plot3d(X,Y,Z,>hue):
```

<p align="center">
  <img src="img/Penggunaan%20Software%20EMT%20untuk%20Plot%203D-019.png" alt="Plot 3D 019" width="72%">
</p>

---

## 6. Permukaan Parametrik

Suatu permukaan parametrik didefinisikan oleh tiga fungsi koordinat $x(u,v)$, $y(u,v)$, dan $z(u,v)$. Misalnya untuk menggambar bola, torus, atau pita Möbius:

```euler
>{u,v}=field(0:0.1:2*pi,0:0.1:pi);
>X=cos(u)*sin(v); Y=sin(u)*sin(v); Z=cos(v);
>plot3d(X,Y,Z,>hue,scale=1):
```

<p align="center">
  <img src="img/Penggunaan%20Software%20EMT%20untuk%20Plot%203D-020.png" alt="Plot 3D 020" width="72%">
</p>

Menggambar torus (donat 3D) dengan jari-jari utama $R=2$ dan jari-jari penampang $r=0.7$:

```euler
>{u,v}=field(0:0.1:2*pi,0:0.1:2*pi);
>R=2; r=0.7;
>X=(R+r*cos(v))*cos(u); Y=(R+r*cos(v))*sin(u); Z=r*sin(v);
>plot3d(X,Y,Z,>hue,scale=1):
```

<p align="center">
  <img src="img/Penggunaan%20Software%20EMT%20untuk%20Plot%203D-021.png" alt="Plot 3D 021" width="72%">
</p>

Menggambar pita Möbius:

```euler
>{u,v}=field(0:0.1:2*pi,-0.5:0.1:0.5);
>X=(1+v*cos(u/2))*cos(u); Y=(1+v*cos(u/2))*sin(u); Z=v*sin(u/2);
>plot3d(X,Y,Z,>hue,scale=1):
```

<p align="center">
  <img src="img/Penggunaan%20Software%20EMT%20untuk%20Plot%203D-022.png" alt="Plot 3D 022" width="72%">
</p>

```euler
>{u,v}=field(-2:0.1:2,-2:0.1:2);
>X=u; Y=v; Z=u*v;
>plot3d(X,Y,Z,>hue):
```

<p align="center">
  <img src="img/Penggunaan%20Software%20EMT%20untuk%20Plot%203D-023.png" alt="Plot 3D 023" width="72%">
</p>

```euler
>{u,v}=field(0:0.1:4*pi,0:0.1:2*pi);
>X=(2+cos(v))*cos(u); Y=(2+cos(v))*sin(u); Z=u/2+sin(v);
>plot3d(X,Y,Z,>hue,scale=1):
```

<p align="center">
  <img src="img/Penggunaan%20Software%20EMT%20untuk%20Plot%203D-024.png" alt="Plot 3D 024" width="72%">
</p>

---

## 7. Anaglyph 3D (Kacamata Merah-Cyan)

EMT mendukung tampilan stereoskopik *anaglyph* menggunakan parameter `>anaglyph` yang dapat dilihat dengan kacamata 3D merah-cyan:

```euler
>plot3d("x^2-y^2",-2,2,-2,2,>anaglyph):
```

<p align="center">
  <img src="img/Penggunaan%20Software%20EMT%20untuk%20Plot%203D-025.png" alt="Plot 3D 025" width="72%">
</p>

```euler
>plot3d("sin(x)*cos(y)",-pi,pi,-pi,pi,>anaglyph,>hue):
```

<p align="center">
  <img src="img/Penggunaan%20Software%20EMT%20untuk%20Plot%203D-026.png" alt="Plot 3D 026" width="72%">
</p>

```euler
>plot3d("exp(-(x^2+y^2))*cos(3*x)",-2,2,-2,2,>anaglyph,n=60):
```

<p align="center">
  <img src="img/Penggunaan%20Software%20EMT%20untuk%20Plot%203D-027.png" alt="Plot 3D 027" width="72%">
</p>

---

## 8. Menggambar Kurva dan Titik dalam Ruang 3D

Untuk menggambar kurva ruang $(x(t), y(t), z(t))$ maupun sekumpulan titik diskrit dalam koordinat 3D, gunakan parameter `>wire` atau `>points`:

```euler
>t=0:0.05:6*pi;
>x=cos(t); y=sin(t); z=t/(2*pi);
>plot3d(x,y,z,>wire,linewidth=2,color=blue):
```

<p align="center">
  <img src="img/Penggunaan%20Software%20EMT%20untuk%20Plot%203D-028.png" alt="Plot 3D 028" width="72%">
</p>

Menggambar kurva simpul *trefoil* dalam ruang 3D:

```euler
>t=0:0.02:2*pi;
>x=sin(t)+2*sin(2*t); y=cos(t)-2*cos(2*t); z=-sin(3*t);
>plot3d(x,y,z,>wire,linewidth=3,color=red):
```

<p align="center">
  <img src="img/Penggunaan%20Software%20EMT%20untuk%20Plot%203D-029.png" alt="Plot 3D 029" width="72%">
</p>

Menggambar sebaran titik acak 3D menggunakan `>points`:

```euler
>P=normal(3,200);
>plot3d(P[1],P[2],P[3],>points,style="o"):
```

<p align="center">
  <img src="img/Penggunaan%20Software%20EMT%20untuk%20Plot%203D-030.png" alt="Plot 3D 030" width="72%">
</p>

Menggabungkan permukaan dengan kurva 3D menggunakan opsi `>add`:

```euler
>plot3d("x^2+y^2",-1.5,1.5,-1.5,1.5,>hue); ...
 t=0:0.05:2*pi; ...
 plot3d(cos(t),sin(t),cos(t)^2+sin(t)^2,>wire,linewidth=3,color=red,>add):
```

<p align="center">
  <img src="img/Penggunaan%20Software%20EMT%20untuk%20Plot%203D-031.png" alt="Plot 3D 031" width="72%">
</p>

```euler
>plot3d("sin(x)*cos(y)",-pi,pi,-pi,pi,>hue); ...
 t=-pi:0.05:pi; ...
 plot3d(t,t,sin(t)*cos(t),>wire,linewidth=3,>add):
```

<p align="center">
  <img src="img/Penggunaan%20Software%20EMT%20untuk%20Plot%203D-032.png" alt="Plot 3D 032" width="72%">
</p>

---

## 9. Warna, Pencahayaan, dan Bayangan

Kita dapat mengatur arah sumber cahaya dengan vektor `light=[lx,ly,lz]`, warna permukaan, serta gaya jaring:

```euler
>plot3d("exp(-(x^2+y^2))",-2,2,-2,2,>hue,light=[1,0,1],color=green):
```

<p align="center">
  <img src="img/Penggunaan%20Software%20EMT%20untuk%20Plot%203D-033.png" alt="Plot 3D 033" width="72%">
</p>

```euler
>plot3d("exp(-(x^2+y^2))",-2,2,-2,2,>hue,light=[-1,1,0.5],color=yellow):
```

<p align="center">
  <img src="img/Penggunaan%20Software%20EMT%20untuk%20Plot%203D-034.png" alt="Plot 3D 034" width="72%">
</p>

```euler
>plot3d("sin(x^2+y^2)/(x^2+y^2+0.1)",-3,3,-3,3,>hue,>spectral,n=80):
```

<p align="center">
  <img src="img/Penggunaan%20Software%20EMT%20untuk%20Plot%203D-035.png" alt="Plot 3D 035" width="72%">
</p>

```euler
>plot3d("cos(x)*cos(y)",-pi,pi,-pi,pi,color=cyan,fcolor=orange):
```

<p align="center">
  <img src="img/Penggunaan%20Software%20EMT%20untuk%20Plot%203D-036.png" alt="Plot 3D 036" width="72%">
</p>

```euler
>plot3d("x^2-y^2",-2,2,-2,2,>hue,>transparent):
```

<p align="center">
  <img src="img/Penggunaan%20Software%20EMT%20untuk%20Plot%203D-037.png" alt="Plot 3D 037" width="72%">
</p>

---

## 10. Kotak Sumbu, Label, dan Judul

Menambahkan judul grafik (`title`), label sumbu (`xl`, `yl`, `zl`), serta mengatur tampilan kotak pembatas (`>frame`, `>axis`):

```euler
>plot3d("x^2+y^2",-2,2,-2,2,>hue,title="Paraboloid",xl="Sumbu X",yl="Sumbu Y",zl="Sumbu Z"):
```

<p align="center">
  <img src="img/Penggunaan%20Software%20EMT%20untuk%20Plot%203D-038.png" alt="Plot 3D 038" width="72%">
</p>

```euler
>plot3d("sin(x)+cos(y)",-pi,pi,-pi,pi,>hue,<frame,>axis):
```

<p align="center">
  <img src="img/Penggunaan%20Software%20EMT%20untuk%20Plot%203D-039.png" alt="Plot 3D 039" width="72%">
</p>

```euler
>plot3d("x*y",-2,2,-2,2,>hue,grid=5,>box):
```

<p align="center">
  <img src="img/Penggunaan%20Software%20EMT%20untuk%20Plot%203D-040.png" alt="Plot 3D 040" width="72%">
</p>

---

## 11. Menggambar Beberapa Permukaan Sekaligus

Dua atau lebih permukaan 3D dapat digabungkan dalam satu kanvas koordinat menggunakan parameter `>add`:

```euler
>plot3d("x^2+y^2",-1.5,1.5,-1.5,1.5,color=blue); ...
 plot3d("2-x^2-y^2",-1.5,1.5,-1.5,1.5,color=red,>add):
```

<p align="center">
  <img src="img/Penggunaan%20Software%20EMT%20untuk%20Plot%203D-041.png" alt="Plot 3D 041" width="72%">
</p>

```euler
>plot3d("x+y",-2,2,-2,2,color=green); ...
 plot3d("x^2-y^2",-2,2,-2,2,>hue,>add):
```

<p align="center">
  <img src="img/Penggunaan%20Software%20EMT%20untuk%20Plot%203D-042.png" alt="Plot 3D 042" width="72%">
</p>

```euler
>{u,v}=field(0:0.1:2*pi,0:0.1:pi); ...
 plot3d(cos(u)*sin(v),sin(u)*sin(v),cos(v),color=cyan,scale=1.5); ...
 plot3d(1.5+0.8*cos(u)*sin(v),0.8*sin(u)*sin(v),0.8*cos(v),color=yellow,>add):
```

<p align="center">
  <img src="img/Penggunaan%20Software%20EMT%20untuk%20Plot%203D-043.png" alt="Plot 3D 043" width="72%">
</p>

---

## 12. Rendering Fotorealistik dengan POV-Ray

Euler Math Toolbox terintegrasi dengan **POV-Ray** untuk menghasilkan visualisasi 3D fotorealistik dengan bayangan tajam, pantulan cahaya, dan tekstur permukaan. Fungsi tingkat tinggi `pov3d` memiliki sintaks yang mirip dengan `plot3d`:

```euler
>pov3d("x^2+y^2",xmin=-1,xmax=1,ymin=-1,ymax=1,zmin=0,zmax=2,zoom=3):
```

<p align="center">
  <img src="img/Penggunaan%20Software%20EMT%20untuk%20Plot%203D-044.png" alt="Plot 3D 044" width="72%">
</p>

```euler
>pov3d("sin(x)*cos(y)",-pi,pi,-pi,pi,zoom=3.5,angle=40°,height=30°):
```

<p align="center">
  <img src="img/Penggunaan%20Software%20EMT%20untuk%20Plot%203D-045.png" alt="Plot 3D 045" width="72%">
</p>

```euler
>pov3d("exp(-(x^2+y^2))*cos(2*x)*cos(2*y)",-2,2,-2,2,n=80,zoom=3.5):
```

<p align="center">
  <img src="img/Penggunaan%20Software%20EMT%20untuk%20Plot%203D-046.png" alt="Plot 3D 046" width="72%">
</p>

```euler
>pov3d("x^2-y^2",-1.5,1.5,-1.5,1.5,look=povlook(red,0.3),zoom=3.5):
```

<p align="center">
  <img src="img/Penggunaan%20Software%20EMT%20untuk%20Plot%203D-047.png" alt="Plot 3D 047" width="72%">
</p>

```euler
>pov3d("x*y*exp(-x^2-y^2)",-2,2,-2,2,>spectral,zoom=3.5):
```

<p align="center">
  <img src="img/Penggunaan%20Software%20EMT%20untuk%20Plot%203D-048.png" alt="Plot 3D 048" width="72%">
</p>

```euler
>{u,v}=field(0:0.1:2*pi,0:0.1:2*pi); ...
 X=(2+0.7*cos(v))*cos(u); Y=(2+0.7*cos(v))*sin(u); Z=0.7*sin(v); ...
 pov3d(X,Y,Z,look=povlook(gold,0.2),zoom=3.5):
```

<p align="center">
  <img src="img/Penggunaan%20Software%20EMT%20untuk%20Plot%203D-049.png" alt="Plot 3D 049" width="72%">
</p>

```euler
>pov3d("x^2+y^2+z^2-1",r=1.2,>implicit,look=povlook(blue,0.4),zoom=3.5):
```

<p align="center">
  <img src="img/Penggunaan%20Software%20EMT%20untuk%20Plot%203D-050.png" alt="Plot 3D 050" width="72%">
</p>

---

## 13. Pemrograman Objek Kustom di POV-Ray

Selain menggunakan `pov3d`, kita dapat menyusun adegan POV-Ray secara langsung dengan blok `povstart()` hingga `povend()`:

```euler
>povstart(angle=45°,height=30°,zoom=3.5); ...
 writeln(povsphere([0,0,0],1,povlook(red,0.2))); ...
 writeln(povcylinder([-1.5,0,0],[1.5,0,0],0.3,povlook(blue,0.2))); ...
 povend();
```

<p align="center">
  <img src="img/Penggunaan%20Software%20EMT%20untuk%20Plot%203D-051.png" alt="Plot 3D 051" width="72%">
</p>

Menggambar kotak, kerucut, dan bidang pantul di POV-Ray:

```euler
>povstart(angle=50°,height=25°,zoom=4); ...
 writeln(povbox([-1,-1,0],[1,1,1],povlook(green,0.3))); ...
 writeln(povcone([0,0,1],0.8,[0,0,2.2],0,povlook(yellow,0.2))); ...
 povend();
```

<p align="center">
  <img src="img/Penggunaan%20Software%20EMT%20untuk%20Plot%203D-052.png" alt="Plot 3D 052" width="72%">
</p>

Permukaan isosurface dan operasi himpunan (CSG) pada POV-Ray:

```euler
>povstart(angle=70°,height=50°,zoom=4); ...
 writeln(povsurface("(pow(x*x+y*y-0.01,2)+pow(z*z-1,2))*(pow(y*y+z*z-0.01,2)+pow(x*x-1,2))*(pow(z*z+x*x-0.01,2)+pow(y*y-1,2))-0.1",povlook(red))); ...
 povend();
```

<p align="center">
  <img src="img/Penggunaan%20Software%20EMT%20untuk%20Plot%203D-053.png" alt="Plot 3D 053" width="72%">
</p>

```euler
>povstart(angle=40°,height=35°,zoom=4); ...
 s1=povsphere([0,0,0],1.2); ...
 b1=povbox([-0.9,-0.9,-0.9],[0.9,0.9,0.9]); ...
 writeln(povintersection([s1,b1],povlook(cyan,0.3))); ...
 povend();
```

<p align="center">
  <img src="img/Penggunaan%20Software%20EMT%20untuk%20Plot%203D-054.png" alt="Plot 3D 054" width="72%">
</p>

```euler
>povstart(angle=40°,height=35°,zoom=4); ...
 s1=povsphere([0,0,0],1.2); ...
 c1=povcylinder([0,0,-1.5],[0,0,1.5],0.6); ...
 writeln(povdifference(s1,c1,povlook(orange,0.3))); ...
 povend();
```

<p align="center">
  <img src="img/Penggunaan%20Software%20EMT%20untuk%20Plot%203D-055.png" alt="Plot 3D 055" width="72%">
</p>

```euler
>povstart(angle=45°,height=30°,zoom=4); ...
 writeln(povtorus([0,0,0],[0,0,1],1.2,0.4,povlook(magenta,0.3))); ...
 povend();
```

<p align="center">
  <img src="img/Penggunaan%20Software%20EMT%20untuk%20Plot%203D-056.png" alt="Plot 3D 056" width="72%">
</p>

Membuat objek *mesh* segitiga dengan `povtriangles` dan irisan bidang untuk visualisasi optimasi berkendala $xy$ dengan syarat $x+y=1$:

```euler
>povstart(angle=-10°,center=[0.5,0.5,0.5],zoom=7);
>x=0:0.02:1; y=x'; z=x*y; vx=-y; vy=-x; vz=1;
>mesh=povtriangles(x,y,z,"",vx,vy,vz);
>cl=povdisc([0.5,0.5,0],[1,1,0],2); ...
 ll=povdisc([0,0,1/4],[0,0,1],2);
>writeln(povdifference(mesh,povunion([cl,ll]),povlook(green)));
>writeln(povintersection([mesh,cl],povlook(red))); ...
 writeln(povintersection([mesh,ll],povlook(gray)));
>writeln(povpoint([1/2,1/2,1/4],povlook(gray),size=2*defaultpointsize));
>writeAxes(0,1,0,1,0,1,d=0.015); ...
 povend();
```

<p align="center">
  <img src="img/Penggunaan%20Software%20EMT%20untuk%20Plot%203D-057.png" alt="Plot 3D 057" width="72%">
</p>

---

## 14. Eksplorasi dan Variasi Grafik 3D Lanjutan

Berikut adalah rangkaian visualisasi lanjutan untuk berbagai variasi fungsi permukaan, kontur, proyeksi, kurva parametrik ruang, bidang singgung, serta pemodelan objek 3D pada Euler Math Toolbox:

```euler
// Variasi Plot 3D ke-58
>plot3d("cos(sqrt(x^2+y^2))",-6,6,-6,6,>hue,n=80):
```

<p align="center">
  <img src="img/Penggunaan%20Software%20EMT%20untuk%20Plot%203D-058.png" alt="Plot 3D 058" width="72%">
</p>

```euler
// Variasi Plot 3D ke-59
>plot3d("sin(x)*sin(y)",-pi,pi,-pi,pi,>hue,>levels):
```

<p align="center">
  <img src="img/Penggunaan%20Software%20EMT%20untuk%20Plot%203D-059.png" alt="Plot 3D 059" width="72%">
</p>

```euler
// Variasi Plot 3D ke-60
>plot3d("x^4+y^4-4*x*y",-1.5,1.5,-1.5,1.5,>hue,n=60):
```

<p align="center">
  <img src="img/Penggunaan%20Software%20EMT%20untuk%20Plot%203D-060.png" alt="Plot 3D 060" width="72%">
</p>

```euler
// Variasi Plot 3D ke-61
>plot3d("(x^2+3*y^2)*exp(-x^2-y^2)",-2.5,2.5,-2.5,2.5,>hue,n=70):
```

<p align="center">
  <img src="img/Penggunaan%20Software%20EMT%20untuk%20Plot%203D-061.png" alt="Plot 3D 061" width="72%">
</p>

```euler
// Variasi Plot 3D ke-62
>plot3d("atan(x*y)",-3,3,-3,3,>hue,>spectral):
```

<p align="center">
  <img src="img/Penggunaan%20Software%20EMT%20untuk%20Plot%203D-062.png" alt="Plot 3D 062" width="72%">
</p>

```euler
// Variasi Plot 3D ke-63
>plot3d("x^2/(x^2+y^2+0.2)",-2,2,-2,2,>hue,n=60):
```

<p align="center">
  <img src="img/Penggunaan%20Software%20EMT%20untuk%20Plot%203D-063.png" alt="Plot 3D 063" width="72%">
</p>

```euler
// Variasi Plot 3D ke-64
>plot3d("log(x^2+y^2+0.5)",-2,2,-2,2,>hue,>contour):
```

<p align="center">
  <img src="img/Penggunaan%20Software%20EMT%20untuk%20Plot%203D-064.png" alt="Plot 3D 064" width="72%">
</p>

```euler
// Variasi Plot 3D ke-65
>plot3d("abs(x)+abs(y)",-2,2,-2,2,>hue):
```

<p align="center">
  <img src="img/Penggunaan%20Software%20EMT%20untuk%20Plot%203D-065.png" alt="Plot 3D 065" width="72%">
</p>

```euler
// Variasi Plot 3D ke-66
>plot3d("max(abs(x),abs(y))",-2,2,-2,2,>hue):
```

<p align="center">
  <img src="img/Penggunaan%20Software%20EMT%20untuk%20Plot%203D-066.png" alt="Plot 3D 066" width="72%">
</p>

```euler
// Variasi Plot 3D ke-67
>plot3d("sin(x+y)*cos(x-y)",-pi,pi,-pi,pi,>hue,n=70):
```

<p align="center">
  <img src="img/Penggunaan%20Software%20EMT%20untuk%20Plot%203D-067.png" alt="Plot 3D 067" width="72%">
</p>

```euler
// Variasi Plot 3D ke-68
>plot3d("exp(-0.5*(x^2+y^2))*sin(4*sqrt(x^2+y^2))",-3,3,-3,3,>hue,n=80):
```

<p align="center">
  <img src="img/Penggunaan%20Software%20EMT%20untuk%20Plot%203D-068.png" alt="Plot 3D 068" width="72%">
</p>

```euler
// Variasi Plot 3D ke-69
>plot3d("x*y*(x^2-y^2)/(x^2+y^2+0.01)",-2,2,-2,2,>hue,n=70):
```

<p align="center">
  <img src="img/Penggunaan%20Software%20EMT%20untuk%20Plot%203D-069.png" alt="Plot 3D 069" width="72%">
</p>

```euler
// Variasi Plot 3D ke-70
>plot3d("cos(x)+cos(y)+cos(x+y)",-pi,pi,-pi,pi,>hue,>spectral):
```

<p align="center">
  <img src="img/Penggunaan%20Software%20EMT%20untuk%20Plot%203D-070.png" alt="Plot 3D 070" width="72%">
</p>

```euler
// Variasi Plot 3D ke-71
>plot3d("sqrt(max(0,4-x^2-y^2))",-2.2,2.2,-2.2,2.2,>hue,n=70):
```

<p align="center">
  <img src="img/Penggunaan%20Software%20EMT%20untuk%20Plot%203D-071.png" alt="Plot 3D 071" width="72%">
</p>

```euler
// Variasi Plot 3D ke-72
>plot3d("sqrt(x^2+y^2)",-2,2,-2,2,>hue,>levels):
```

<p align="center">
  <img src="img/Penggunaan%20Software%20EMT%20untuk%20Plot%203D-072.png" alt="Plot 3D 072" width="72%">
</p>

```euler
// Variasi Plot 3D ke-73
>plot3d("1/(1+x^2+y^2)",-3,3,-3,3,>hue,>contour):
```

<p align="center">
  <img src="img/Penggunaan%20Software%20EMT%20untuk%20Plot%203D-073.png" alt="Plot 3D 073" width="72%">
</p>

```euler
// Variasi Plot 3D ke-74
>plot3d("x^3-3*x*y^2",-1.5,1.5,-1.5,1.5,>hue,n=60):
```

<p align="center">
  <img src="img/Penggunaan%20Software%20EMT%20untuk%20Plot%203D-074.png" alt="Plot 3D 074" width="72%">
</p>

```euler
// Variasi Plot 3D ke-75
>plot3d("x^4-6*x^2*y^2+y^4",-1.5,1.5,-1.5,1.5,>hue,n=60):
```

<p align="center">
  <img src="img/Penggunaan%20Software%20EMT%20untuk%20Plot%203D-075.png" alt="Plot 3D 075" width="72%">
</p>

```euler
// Variasi Plot 3D ke-76
>{u,v}=field(0:0.1:2*pi,-1:0.1:1);
>plot3d(cos(u),sin(u),v,>hue,scale=1.5):
```

<p align="center">
  <img src="img/Penggunaan%20Software%20EMT%20untuk%20Plot%203D-076.png" alt="Plot 3D 076" width="72%">
</p>

```euler
// Variasi Plot 3D ke-77
>{u,v}=field(0:0.1:2*pi,0:0.1:2);
>plot3d(v*cos(u),v*sin(u),v,>hue,scale=1.5):
```

<p align="center">
  <img src="img/Penggunaan%20Software%20EMT%20untuk%20Plot%203D-077.png" alt="Plot 3D 077" width="72%">
</p>

```euler
// Variasi Plot 3D ke-78
>{u,v}=field(-pi:0.15:pi,-pi:0.15:pi);
>plot3d(u-sin(u)*cosh(v),1-cos(u)*cosh(v),4*sin(u/2)*sinh(v/2),>hue):
```

<p align="center">
  <img src="img/Penggunaan%20Software%20EMT%20untuk%20Plot%203D-078.png" alt="Plot 3D 078" width="72%">
</p>

```euler
// Variasi Plot 3D ke-79
>{u,v}=field(0:0.1:2*pi,-1.5:0.1:1.5);
>plot3d(cosh(v)*cos(u),cosh(v)*sin(u),sinh(v),>hue,scale=2):
```

<p align="center">
  <img src="img/Penggunaan%20Software%20EMT%20untuk%20Plot%203D-079.png" alt="Plot 3D 079" width="72%">
</p>

```euler
// Variasi Plot 3D ke-80
>{u,v}=field(-2:0.1:2,-2:0.1:2);
>plot3d(u-u^3/3+u*v^2,v-v^3/3+v*u^2,u^2-v^2,>hue):
```

<p align="center">
  <img src="img/Penggunaan%20Software%20EMT%20untuk%20Plot%203D-080.png" alt="Plot 3D 080" width="72%">
</p>

```euler
// Variasi Plot 3D ke-81
>plot3d("x^2+y^2-z^2",r=2,>implicit,>hue):
```

<p align="center">
  <img src="img/Penggunaan%20Software%20EMT%20untuk%20Plot%203D-081.png" alt="Plot 3D 081" width="72%">
</p>

```euler
// Variasi Plot 3D ke-82
>plot3d("x^2/4+y^2/2+z^2-1",r=2.2,>implicit,>hue):
```

<p align="center">
  <img src="img/Penggunaan%20Software%20EMT%20untuk%20Plot%203D-082.png" alt="Plot 3D 082" width="72%">
</p>

```euler
// Variasi Plot 3D ke-83
>plot3d("cos(x)+cos(y)+cos(z)",r=pi,>implicit,n=35):
```

<p align="center">
  <img src="img/Penggunaan%20Software%20EMT%20untuk%20Plot%203D-083.png" alt="Plot 3D 083" width="72%">
</p>

```euler
// Variasi Plot 3D ke-84
>plot3d("sin(x)*cos(y)+sin(y)*cos(z)+sin(z)*cos(x)",r=pi,>implicit,n=35):
```

<p align="center">
  <img src="img/Penggunaan%20Software%20EMT%20untuk%20Plot%203D-084.png" alt="Plot 3D 084" width="72%">
</p>

```euler
// Variasi Plot 3D ke-85
>plot3d("(x^2+9/4*y^2+z^2-1)^3-x^2*z^3-9/80*y^2*z^3",r=1.5,>implicit,n=40):
```

<p align="center">
  <img src="img/Penggunaan%20Software%20EMT%20untuk%20Plot%203D-085.png" alt="Plot 3D 085" width="72%">
</p>

```euler
// Variasi Plot 3D ke-86
>t=0:0.02:4*pi;
>plot3d(t*cos(t),t*sin(t),t,>wire,linewidth=2):
```

<p align="center">
  <img src="img/Penggunaan%20Software%20EMT%20untuk%20Plot%203D-086.png" alt="Plot 3D 086" width="72%">
</p>

```euler
// Variasi Plot 3D ke-87
>t=0:0.01:2*pi;
>plot3d(cos(3*t),sin(4*t),sin(5*t),>wire,linewidth=2,color=blue):
```

<p align="center">
  <img src="img/Penggunaan%20Software%20EMT%20untuk%20Plot%203D-087.png" alt="Plot 3D 087" width="72%">
</p>

```euler
// Variasi Plot 3D ke-88
>t=0:0.02:10*pi;
>plot3d((2+cos(1.5*t))*cos(t),(2+cos(1.5*t))*sin(t),sin(1.5*t),>wire,linewidth=2):
```

<p align="center">
  <img src="img/Penggunaan%20Software%20EMT%20untuk%20Plot%203D-088.png" alt="Plot 3D 088" width="72%">
</p>

```euler
// Variasi Plot 3D ke-89
>plot3d("sin(2*x)*cos(2*y)",-pi/2,pi/2,-pi/2,pi/2,>hue,>contour):
```

<p align="center">
  <img src="img/Penggunaan%20Software%20EMT%20untuk%20Plot%203D-089.png" alt="Plot 3D 089" width="72%">
</p>

```euler
// Variasi Plot 3D ke-90
>plot3d("exp(-x^2-y^2)*(x^2-y^2)",-2,2,-2,2,>hue,>spectral):
```

<p align="center">
  <img src="img/Penggunaan%20Software%20EMT%20untuk%20Plot%203D-090.png" alt="Plot 3D 090" width="72%">
</p>

```euler
// Variasi Plot 3D ke-91
>plot3d("sin(x^2-y^2)",-2,2,-2,2,>hue,n=70):
```

<p align="center">
  <img src="img/Penggunaan%20Software%20EMT%20untuk%20Plot%203D-091.png" alt="Plot 3D 091" width="72%">
</p>

```euler
// Variasi Plot 3D ke-92
>plot3d("cos(x*y)",-2.5,2.5,-2.5,2.5,>hue,n=70):
```

<p align="center">
  <img src="img/Penggunaan%20Software%20EMT%20untuk%20Plot%203D-092.png" alt="Plot 3D 092" width="72%">
</p>

```euler
// Variasi Plot 3D ke-93
>plot3d("x*exp(-x^2-y^2)",-2.5,2.5,-2.5,2.5,>hue,>levels):
```

<p align="center">
  <img src="img/Penggunaan%20Software%20EMT%20untuk%20Plot%203D-093.png" alt="Plot 3D 093" width="72%">
</p>

```euler
// Variasi Plot 3D ke-94
>plot3d("y*exp(-x^2-y^2)",-2.5,2.5,-2.5,2.5,>hue,>levels):
```

<p align="center">
  <img src="img/Penggunaan%20Software%20EMT%20untuk%20Plot%203D-094.png" alt="Plot 3D 094" width="72%">
</p>

```euler
// Variasi Plot 3D ke-95
>plot3d("(x^2-y^2)/(x^2+y^2+0.1)",-2,2,-2,2,>hue,n=70):
```

<p align="center">
  <img src="img/Penggunaan%20Software%20EMT%20untuk%20Plot%203D-095.png" alt="Plot 3D 095" width="72%">
</p>

```euler
// Variasi Plot 3D ke-96
>plot3d("2*x*y/(x^2+y^2+0.1)",-2,2,-2,2,>hue,n=70):
```

<p align="center">
  <img src="img/Penggunaan%20Software%20EMT%20untuk%20Plot%203D-096.png" alt="Plot 3D 096" width="72%">
</p>

```euler
// Variasi Plot 3D ke-97
>plot3d("sin(x)+sin(y)",-2*pi,2*pi,-2*pi,2*pi,>hue,n=80):
```

<p align="center">
  <img src="img/Penggunaan%20Software%20EMT%20untuk%20Plot%203D-097.png" alt="Plot 3D 097" width="72%">
</p>

```euler
// Variasi Plot 3D ke-98
>plot3d("cos(x)-cos(y)",-2*pi,2*pi,-2*pi,2*pi,>hue,>spectral):
```

<p align="center">
  <img src="img/Penggunaan%20Software%20EMT%20untuk%20Plot%203D-098.png" alt="Plot 3D 098" width="72%">
</p>

```euler
// Variasi Plot 3D ke-99
>plot3d("x^2+2*x*y+y^2",-2,2,-2,2,>hue):
```

<p align="center">
  <img src="img/Penggunaan%20Software%20EMT%20untuk%20Plot%203D-099.png" alt="Plot 3D 099" width="72%">
</p>

```euler
// Variasi Plot 3D ke-100
>plot3d("x^2-2*x*y+y^2",-2,2,-2,2,>hue):
```

<p align="center">
  <img src="img/Penggunaan%20Software%20EMT%20untuk%20Plot%203D-100.png" alt="Plot 3D 100" width="72%">
</p>

```euler
// Variasi Plot 3D ke-101
>plot3d("x^3+y^3-3*x*y",-1.5,1.5,-1.5,1.5,>hue,n=60):
```

<p align="center">
  <img src="img/Penggunaan%20Software%20EMT%20untuk%20Plot%203D-101.png" alt="Plot 3D 101" width="72%">
</p>

```euler
// Variasi Plot 3D ke-102
>plot3d("exp(-0.2*(x^2+y^2))*cos(2*x+2*y)",-3,3,-3,3,>hue,n=70):
```

<p align="center">
  <img src="img/Penggunaan%20Software%20EMT%20untuk%20Plot%203D-102.png" alt="Plot 3D 102" width="72%">
</p>

```euler
// Variasi Plot 3D ke-103
>plot3d("sin(sqrt(x^2+y^2))/(sqrt(x^2+y^2)+0.01)",-8,8,-8,8,>hue,n=90):
```

<p align="center">
  <img src="img/Penggunaan%20Software%20EMT%20untuk%20Plot%203D-103.png" alt="Plot 3D 103" width="72%">
</p>

```euler
// Variasi Plot 3D ke-104
>plot3d("tanh(x*y)",-2.5,2.5,-2.5,2.5,>hue,>contour):
```

<p align="center">
  <img src="img/Penggunaan%20Software%20EMT%20untuk%20Plot%203D-104.png" alt="Plot 3D 104" width="72%">
</p>

```euler
// Variasi Plot 3D ke-105
>plot3d("sinh(x)*cos(y)",-1.5,1.5,-pi,pi,>hue):
```

<p align="center">
  <img src="img/Penggunaan%20Software%20EMT%20untuk%20Plot%203D-105.png" alt="Plot 3D 105" width="72%">
</p>

```euler
// Variasi Plot 3D ke-106
>plot3d("cosh(x)*cos(y)",-1.5,1.5,-pi,pi,>hue):
```

<p align="center">
  <img src="img/Penggunaan%20Software%20EMT%20untuk%20Plot%203D-106.png" alt="Plot 3D 106" width="72%">
</p>

```euler
// Variasi Plot 3D ke-107
>{u,v}=field(0:0.1:2*pi,0:0.1:2*pi);
>plot3d((3+cos(v))*cos(u),(3+cos(v))*sin(u),sin(v),>hue,scale=1):
```

<p align="center">
  <img src="img/Penggunaan%20Software%20EMT%20untuk%20Plot%203D-107.png" alt="Plot 3D 107" width="72%">
</p>

```euler
// Variasi Plot 3D ke-108
>{u,v}=field(0:0.1:2*pi,0:0.1:2*pi);
>plot3d((2+sin(2*u)*cos(v))*cos(u),(2+sin(2*u)*cos(v))*sin(u),sin(v),>hue,scale=1):
```

<p align="center">
  <img src="img/Penggunaan%20Software%20EMT%20untuk%20Plot%203D-108.png" alt="Plot 3D 108" width="72%">
</p>

```euler
// Variasi Plot 3D ke-109
>{u,v}=field(-pi:0.1:pi,-1:0.1:1);
>plot3d(cos(u)*(2+v*cos(u)),sin(u)*(2+v*cos(u)),v*sin(u),>hue,scale=1):
```

<p align="center">
  <img src="img/Penggunaan%20Software%20EMT%20untuk%20Plot%203D-109.png" alt="Plot 3D 109" width="72%">
</p>

```euler
// Variasi Plot 3D ke-110
>{u,v}=field(0:0.1:2*pi,0:0.1:pi);
>plot3d(2*cos(u)*sin(v),1.5*sin(u)*sin(v),cos(v),>hue,scale=1):
```

<p align="center">
  <img src="img/Penggunaan%20Software%20EMT%20untuk%20Plot%203D-110.png" alt="Plot 3D 110" width="72%">
</p>

```euler
// Variasi Plot 3D ke-111
>plot3d("x^2+y^2-z",r=2,>implicit,>hue):
```

<p align="center">
  <img src="img/Penggunaan%20Software%20EMT%20untuk%20Plot%203D-111.png" alt="Plot 3D 111" width="72%">
</p>

```euler
// Variasi Plot 3D ke-112
>plot3d("x^2-y^2-z",r=2,>implicit,>hue):
```

<p align="center">
  <img src="img/Penggunaan%20Software%20EMT%20untuk%20Plot%203D-112.png" alt="Plot 3D 112" width="72%">
</p>

```euler
// Variasi Plot 3D ke-113
>plot3d("x*y-z",r=2,>implicit,>hue):
```

<p align="center">
  <img src="img/Penggunaan%20Software%20EMT%20untuk%20Plot%203D-113.png" alt="Plot 3D 113" width="72%">
</p>

```euler
// Variasi Plot 3D ke-114
>plot3d("x^2+y^2+z^2-4",r=2.2,>implicit,>hue):
```

<p align="center">
  <img src="img/Penggunaan%20Software%20EMT%20untuk%20Plot%203D-114.png" alt="Plot 3D 114" width="72%">
</p>

```euler
// Variasi Plot 3D ke-115
>plot3d("x^4+y^4+z^4-1",r=1.3,>implicit,>hue):
```

<p align="center">
  <img src="img/Penggunaan%20Software%20EMT%20untuk%20Plot%203D-115.png" alt="Plot 3D 115" width="72%">
</p>

```euler
// Variasi Plot 3D ke-116
>t=0:0.02:6*pi;
>plot3d(exp(-0.1*t)*cos(t),exp(-0.1*t)*sin(t),0.2*t,>wire,linewidth=2):
```

<p align="center">
  <img src="img/Penggunaan%20Software%20EMT%20untuk%20Plot%203D-116.png" alt="Plot 3D 116" width="72%">
</p>

```euler
// Variasi Plot 3D ke-117
>t=0:0.02:4*pi;
>plot3d(sin(t),cos(t),sin(2*t),>wire,linewidth=2):
```

<p align="center">
  <img src="img/Penggunaan%20Software%20EMT%20untuk%20Plot%203D-117.png" alt="Plot 3D 117" width="72%">
</p>

```euler
// Variasi Plot 3D ke-118
>t=-2:0.02:2;
>plot3d(t,t^2,t^3,>wire,linewidth=2):
```

<p align="center">
  <img src="img/Penggunaan%20Software%20EMT%20untuk%20Plot%203D-118.png" alt="Plot 3D 118" width="72%">
</p>

```euler
// Variasi Plot 3D ke-119
>plot3d("x^2+y^2",-1,1,-1,1,>hue); ...
 plot3d("2*x+2*y-2",-1,1,-1,1,color=yellow,>add):
```

<p align="center">
  <img src="img/Penggunaan%20Software%20EMT%20untuk%20Plot%203D-119.png" alt="Plot 3D 119" width="72%">
</p>

```euler
// Variasi Plot 3D ke-120
>plot3d("sin(x)*cos(y)",-pi,pi,-pi,pi,>hue); ...
 plot3d("0.5",-pi,pi,-pi,pi,color=cyan,>add):
```

<p align="center">
  <img src="img/Penggunaan%20Software%20EMT%20untuk%20Plot%203D-120.png" alt="Plot 3D 120" width="72%">
</p>

```euler
// Variasi Plot 3D ke-121
>plot3d("exp(-(x^2+y^2))",-2,2,-2,2,>hue); ...
 plot3d("0.3*x+0.4",-2,2,-2,2,color=green,>add):
```

<p align="center">
  <img src="img/Penggunaan%20Software%20EMT%20untuk%20Plot%203D-121.png" alt="Plot 3D 121" width="72%">
</p>

```euler
// Variasi Plot 3D ke-122
>plot3d("x^2-y^2",-1.5,1.5,-1.5,1.5,>hue); ...
 plot3d("0",-1.5,1.5,-1.5,1.5,color=gray,>add):
```

<p align="center">
  <img src="img/Penggunaan%20Software%20EMT%20untuk%20Plot%203D-122.png" alt="Plot 3D 122" width="72%">
</p>

```euler
// Variasi Plot 3D ke-123
>pov3d("cos(sqrt(x^2+y^2))",-5,5,-5,5,n=80,zoom=3.5):
```

<p align="center">
  <img src="img/Penggunaan%20Software%20EMT%20untuk%20Plot%203D-123.png" alt="Plot 3D 123" width="72%">
</p>

```euler
// Variasi Plot 3D ke-124
>pov3d("x^2+y^2-z^2-0.2",r=2,>implicit,zoom=3.5):
```

<p align="center">
  <img src="img/Penggunaan%20Software%20EMT%20untuk%20Plot%203D-124.png" alt="Plot 3D 124" width="72%">
</p>

```euler
// Variasi Plot 3D ke-125
>pov3d("(x^2+y^2+z^2)^2-4*(x^2+y^2)",r=2.2,>implicit,n=40,zoom=3.5):
```

<p align="center">
  <img src="img/Penggunaan%20Software%20EMT%20untuk%20Plot%203D-125.png" alt="Plot 3D 125" width="72%">
</p>

```euler
// Variasi Plot 3D ke-126
>pov3d("sin(x)+cos(y)",-pi,pi,-pi,pi,>spectral,zoom=3.5):
```

<p align="center">
  <img src="img/Penggunaan%20Software%20EMT%20untuk%20Plot%203D-126.png" alt="Plot 3D 126" width="72%">
</p>

```euler
// Variasi Plot 3D ke-127
>pov3d("x^3-3*x*y^2",-1.5,1.5,-1.5,1.5,zoom=3.5):
```

<p align="center">
  <img src="img/Penggunaan%20Software%20EMT%20untuk%20Plot%203D-127.png" alt="Plot 3D 127" width="72%">
</p>

```euler
// Variasi Plot 3D ke-128
>pov3d("(x^2+3*y^2)*exp(-x^2-y^2)",-2.5,2.5,-2.5,2.5,n=70,zoom=3.5):
```

<p align="center">
  <img src="img/Penggunaan%20Software%20EMT%20untuk%20Plot%203D-128.png" alt="Plot 3D 128" width="72%">
</p>

```euler
// Variasi Plot 3D ke-129
>pov3d("x^3-3*x*y^2",-1.5,1.5,-1.5,1.5,angle=60°,zoom=3.5):
```

<p align="center">
  <img src="img/Penggunaan%20Software%20EMT%20untuk%20Plot%203D-129.png" alt="Plot 3D 129" width="72%">
</p>

```euler
// Variasi Plot 3D ke-130
>pov3d("exp(-(x^2+y^2))*cos(3*x)",-2,2,-2,2,n=70,zoom=3.5):
```

<p align="center">
  <img src="img/Penggunaan%20Software%20EMT%20untuk%20Plot%203D-130.png" alt="Plot 3D 130" width="72%">
</p>

```euler
// Variasi Plot 3D ke-131
>pov3d("x^3-3*x*y^2",-1.5,1.5,-1.5,1.5,height=45°,zoom=3.5):
```

<p align="center">
  <img src="img/Penggunaan%20Software%20EMT%20untuk%20Plot%203D-131.png" alt="Plot 3D 131" width="72%">
</p>

```euler
// Variasi Plot 3D ke-132
>pov3d("sin(x)*sin(y)",-pi,pi,-pi,pi,n=70,zoom=3.5):
```

<p align="center">
  <img src="img/Penggunaan%20Software%20EMT%20untuk%20Plot%203D-132.png" alt="Plot 3D 132" width="72%">
</p>

```euler
// Variasi Plot 3D ke-133
>pov3d("cos(x)*cos(y)",-pi,pi,-pi,pi,n=70,zoom=3.5):
```

<p align="center">
  <img src="img/Penggunaan%20Software%20EMT%20untuk%20Plot%203D-133.png" alt="Plot 3D 133" width="72%">
</p>

```euler
// Variasi Plot 3D ke-134
>pov3d("x*y",-1.5,1.5,-1.5,1.5,zoom=3.5):
```

<p align="center">
  <img src="img/Penggunaan%20Software%20EMT%20untuk%20Plot%203D-134.png" alt="Plot 3D 134" width="72%">
</p>

```euler
// Variasi Plot 3D ke-135
>pov3d("cos(x)*cos(y)",-pi,pi,-pi,pi,angle=30°,n=70,zoom=3.5):
```

<p align="center">
  <img src="img/Penggunaan%20Software%20EMT%20untuk%20Plot%203D-135.png" alt="Plot 3D 135" width="72%">
</p>

---

## 15. Daftar Pustaka

* Grothmann, R. (2024). *Euler Math Toolbox (EMT) Documentation and Tutorials: 3D Plots and POV-Ray Interface*. Tersedia di: [https://euler.rene-grothmann.de/](https://euler.rene-grothmann.de/)
* Persistence of Vision Pty. Ltd. (2023). *POV-Ray (Persistence of Vision Raytracer) User Documentation*. Tersedia di: [https://www.povray.org/](https://www.povray.org/)
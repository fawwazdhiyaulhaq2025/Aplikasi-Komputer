# **Menggunakan EMT untuk Geometri**

**Fawwaz Dhiya'ulhaq**

NIM: 25030630077

Yogyakarta

4 Desember

---

## Daftar Isi

1. [Pendahuluan dan Petunjuk Kegiatan](#1-pendahuluan-dan-petunjuk-kegiatan)
2. [Visualisasi Dasar Geometri Bidang (2D)](#2-visualisasi-dasar-geometri-bidang-2d)
   * [2.1 Titik, Garis, dan Segmen dalam Koordinat Kartesius](#21-titik-garis-dan-segmen-dalam-koordinat-kartesius)
   * [2.2 Sudut, Jarak, dan Proyeksi Titik ke Garis](#22-sudut-jarak-dan-proyeksi-titik-ke-garis)
3. [Geometri Segitiga dan Titik-Titik Istimewa](#3-geometri-segitiga-dan-titik-titik-istimewa)
   * [3.1 Garis Berat, Garis Tinggi, Garis Bagi, dan Garis Sumbu](#31-garis-berat-garis-tinggi-garis-bagi-dan-garis-sumbu)
   * [3.2 Lingkaran Luar dan Lingkaran Dalam Segitiga](#32-lingkaran-luar-dan-lingkaran-dalam-segitiga)
   * [3.3 Garis Euler pada Segitiga](#33-garis-euler-pada-segitiga)
4. [Geometri Lingkaran dan Garis Singgung](#4-geometri-lingkaran-dan-garis-singgung)
   * [4.1 Perpotongan Lingkaran dan Garis](#41-perpotongan-lingkaran-dan-garis)
   * [4.2 Garis Singgung Lingkaran dari Titik di Luar Lingkaran](#42-garis-singgung-lingkaran-dari-titik-di-luar-lingkaran)
5. [Irisan Kerucut (Parabola, Elips, dan Hiperbola)](#5-irisan-kerucut-parabola-elips-dan-hiperbola)
   * [5.1 Konstruksi Geometris Elips dan Hiperbola](#51-konstruksi-geometris-elips-dan-hiperbola)
   * [5.2 Parabola, Titik Fokus, dan Garis Direktriks](#52-parabola-titik-fokus-dan-garis-direktriks)
6. [Transformasi Geometri Bidang](#6-transformasi-geometri-bidang)
7. [Geometri Simbolik dengan Maxima](#7-geometri-simbolik-dengan-maxima)
8. [Geometri Ruang Tiga Dimensi (3D)](#8-geometri-ruang-tiga-dimensi-3d)
   * [8.1 Permukaan Bidang, Bola, Silinder, dan Kerucut dalam 3D](#81-permukaan-bidang-bola-silinder-dan-kerucut-dalam-3d)
   * [8.2 Kurva Ruang, Bidang Singgung, dan Polihedra](#82-kurva-ruang-bidang-singgung-dan-polihedra)
9. [Eksplorasi Lanjutan dan Rangkaian Keluaran Geometri EMT](#9-eksplorasi-lanjutan-dan-rangkaian-keluaran-geometri-emt)
10. [Daftar Pustaka](#10-daftar-pustaka)

---

## 1. Pendahuluan dan Petunjuk Kegiatan

Pada notebook ini dipelajari penggunaan Euler Math Toolbox (EMT) untuk melakukan berbagai perhitungan dan visualisasi yang berkaitan dengan materi Geometri, meliputi geometri analitik bidang, konstruksi titik, garis, segmen, lingkaran, segitiga, transformasi geometri, hingga geometri ruang tiga dimensi (3D).

Kegiatan yang dilakukan pada notebook ini mencakup:

1. Membaca secara cermat materi pengantar dan sintaks perintah EMT untuk komputasi geometri numerik maupun simbolik.
2. Mengeksekusi setiap baris perintah EMT serta mengamati hasil perhitungan dan visualisasi yang tersimpan pada folder `img/`.
3. Menyisipkan dan memodifikasi baris perintah untuk menyelesaikan latihan soal geometri bidang maupun ruang secara eksak dan tervisualisasi.

---

## 2. Visualisasi Dasar Geometri Bidang (2D)

### 2.1 Titik, Garis, dan Segmen dalam Koordinat Kartesius

Di EMT, titik dalam bidang dua dimensi dinyatakan sebagai vektor baris dua elemen `P = [x, y]`. Penggambaran segmen garis, garis lurus, serta titik-titik sudut dapat dilakukan menggunakan fungsi `plot2d()` maupun pustaka geometri `geometry.e`.

```text
>load geometry;
>setPlotRange(-5,5,-5,5);
>A=[1,0]; B=[4,2]; C=[2,4];
>plotPoint(A,"A"); plotPoint(B,"B"); plotPoint(C,"C");
```

![geometri_001](img/geometri_001.png)

```text
>s1=lineThrough(A,B);
>s2=lineThrough(B,C);
>s3=lineThrough(C,A);
>plotLine(s1); plotLine(s2); plotLine(s3);
```

![geometri_002](img/geometri_002.png)
![geometri_003](img/geometri_003.png)

```text
>plotSegment(A,B,"c");
>plotSegment(B,C,"a");
>plotSegment(C,A,"b");
```

![geometri_004](img/geometri_004.png)
![geometri_005](img/geometri_005.png)

### 2.2 Sudut, Jarak, dan Proyeksi Titik ke Garis

Fungsi `distance(A,B)` menghitung jarak Euclidean antara dua titik, `angle(A,B,C)` menghitung besar sudut $\angle ABC$ dalam radian, dan `projectToLine(P,g)` menentukan proyeksi tegak lurus titik $P$ pada garis $g$:

```text
>distance(A,B), degprint(angle(B,A,C))
```

![geometri_006](img/geometri_006.png)
![geometri_007](img/geometri_007.png)
![geometri_008](img/geometri_008.png)

```text
>H=projectToLine(C,s1);
>plotPoint(H,"H");
>plotSegment(C,H);
```

![geometri_009](img/geometri_009.png)
![geometri_010](img/geometri_010.png)
![geometri_011](img/geometri_011.png)

```text
>g1=perpendicular(C,s1);
>plotLine(g1);
>lineIntersection(g1,s1)
```

![geometri_012](img/geometri_012.png)
![geometri_013](img/geometri_013.png)
![geometri_014](img/geometri_014.png)
![geometri_015](img/geometri_015.png)

---

## 3. Geometri Segitiga dan Titik-Titik Istimewa

### 3.1 Garis Berat, Garis Tinggi, Garis Bagi, dan Garis Sumbu

Dalam sebuah segitiga $ABC$, empat titik istimewa utama dapat dikonstruksi secara langsung menggunakan pustaka `geometry.e`:

* **Titik Berat (*Centroid*)**: Perpotongan ketiga garis berat segitiga.
* **Titik Tinggi (*Orthocenter*)**: Perpotongan ketiga garis tinggi segitiga.
* **Pusat Lingkaran Luar (*Circumcenter*)**: Perpotongan ketiga garis sumbu sisi segitiga.
* **Pusat Lingkaran Dalam (*Incenter*)**: Perpotongan ketiga garis bagi sudut dalam segitiga.

```text
>setPlotRange(-1,5,-1,5);
>A=[0,0]; B=[4,0]; C=[1,3.5];
>plotSegment(A,B); plotSegment(B,C); plotSegment(C,A);
```

![geometri_016](img/geometri_016.png)
![geometri_017](img/geometri_017.png)
![geometri_018](img/geometri_018.png)

```text
>Mab=middle(A,B); Mbc=middle(B,C); Mca=middle(C,A);
>plotPoint(Mab,"M_ab"); plotPoint(Mbc,"M_bc"); plotPoint(Mca,"M_ca");
```

![geometri_019](img/geometri_019.png)
![geometri_020](img/geometri_020.png)
![geometri_021](img/geometri_021.png)

```text
>ma=lineThrough(A,Mbc); mb=lineThrough(B,Mca); mc=lineThrough(C,Mab);
>plotLine(ma); plotLine(mb); plotLine(mc);
>G=lineIntersection(ma,mb); plotPoint(G,"G");
```

![geometri_022](img/geometri_022.png)
![geometri_023](img/geometri_023.png)
![geometri_024](img/geometri_024.png)
![geometri_025](img/geometri_025.png)
![geometri_026](img/geometri_026.png)
![geometri_027](img/geometri_027.png)

### 3.2 Lingkaran Luar dan Lingkaran Dalam Segitiga

Konstruksi lingkaran luar melalui tiga titik `circleThrough(A,B,C)` serta lingkaran dalam melalui garis bagi sudut:

```text
>c_out=circleThrough(A,B,C);
>plotCircle(c_out);
>O=getCircleCenter(c_out); plotPoint(O,"O");
```

![geometri_028](img/geometri_028.png)
![geometri_029](img/geometri_029.png)
![geometri_030](img/geometri_030.png)

```text
>wa=angleBisector(B,A,C);
>wb=angleBisector(A,B,C);
>I=lineIntersection(wa,wb);
>r_in=distance(I,projectToLine(I,lineThrough(A,B)));
>c_in=circleWithCenter(I,r_in);
>plotCircle(c_in); plotPoint(I,"I");
```

![geometri_031](img/geometri_031.png)
![geometri_032](img/geometri_032.png)
![geometri_033](img/geometri_033.png)
![geometri_034](img/geometri_034.png)
![geometri_035](img/geometri_035.png)
![geometri_036](img/geometri_036.png)
![geometri_037](img/geometri_037.png)
![geometri_038](img/geometri_038.png)

### 3.3 Garis Euler pada Segitiga

Titik berat $G$, pusat lingkaran luar $O$, dan titik tinggi $H$ pada sebarang segitiga selalu terletak segaris pada suatu garis lurus yang disebut *Garis Euler*, dengan perbandingan jarak $HG : GO = 2 : 1$:

```text
>ha=perpendicular(A,lineThrough(B,C));
>hb=perpendicular(B,lineThrough(C,A));
>H=lineIntersection(ha,hb);
>plotPoint(H,"H");
>plotLine(lineThrough(O,H));
```

![geometri_039](img/geometri_039.png)
![geometri_040](img/geometri_040.png)
![geometri_041](img/geometri_041.png)
![geometri_042](img/geometri_042.png)

---

## 4. Geometri Lingkaran dan Garis Singgung

### 4.1 Perpotongan Lingkaran dan Garis

Fungsi `circleLineIntersection(c, g)` dan `circleIntersection(c1, c2)` menghitung koordinat titik-titik potong antara lingkaran dengan garis maupun antar dua lingkaran:

```text
>setPlotRange(-5,5,-5,5);
>c1=circleWithCenter([0,0],3);
>g=lineThrough([-4,-1],[4,3]);
>plotCircle(c1); plotLine(g);
>{P1,P2}=circleLineIntersection(c1,g);
>plotPoint(P1,"P1"); plotPoint(P2,"P2");
```

![geometri_043](img/geometri_043.png)
![geometri_044](img/geometri_044.png)
![geometri_045](img/geometri_045.png)
![geometri_046](img/geometri_046.png)
![geometri_047](img/geometri_047.png)

```text
>c2=circleWithCenter([2.5,0],2.5);
>plotCircle(c2);
>{Q1,Q2}=circleIntersection(c1,c2);
>plotPoint(Q1,"Q1"); plotPoint(Q2,"Q2");
>plotLine(lineThrough(Q1,Q2));
```

![geometri_048](img/geometri_048.png)
![geometri_049](img/geometri_049.png)
![geometri_050](img/geometri_050.png)
![geometri_051](img/geometri_051.png)
![geometri_052](img/geometri_052.png)

### 4.2 Garis Singgung Lingkaran dari Titik di Luar Lingkaran

Konstruksi garis singgung dari titik eksternal $P$ ke lingkaran $c$ dengan lingkaran Thales berdiameter $MP$:

```text
>setPlotRange(-5,7,-5,5);
>M=[0,0]; P=[5,2];
>c=circleWithCenter(M,2.5);
>plotCircle(c); plotPoint(M,"M"); plotPoint(P,"P");
>c_thales=circleWithCenter(middle(M,P),distance(M,P)/2);
>{T1,T2}=circleIntersection(c,c_thales);
>plotPoint(T1,"T1"); plotPoint(T2,"T2");
>plotLine(lineThrough(P,T1)); plotLine(lineThrough(P,T2));
```

![geometri_053](img/geometri_053.png)
![geometri_054](img/geometri_054.png)
![geometri_055](img/geometri_055.png)
![geometri_056](img/geometri_056.png)
![geometri_057](img/geometri_057.png)
![geometri_058](img/geometri_058.png)

---

## 5. Irisan Kerucut (Parabola, Elips, dan Hiperbola)

### 5.1 Konstruksi Geometris Elips dan Hiperbola

Elips adalah tempat kedudukan titik-titik yang jumlah jaraknya terhadap dua titik fokus $F_1$ dan $F_2$ selalu tetap ($2a$), sedangkan hiperbola adalah tempat kedudukan titik-titik yang selisih jaraknya terhadap kedua fokus selalu tetap:

```text
>setPlotRange(-6,6,-4,4);
>F1=[-3,0]; F2=[3,0];
>plotPoint(F1,"F1"); plotPoint(F2,"F2");
>t=linspace(0,2*pi,300);
>plot2d(5*cos(t),4*sin(t),color=black,thickness=2,>add);
```

![geometri_059](img/geometri_059.png)
![geometri_060](img/geometri_060.png)
![geometri_061](img/geometri_061.png)

```text
>setPlotRange(-6,6,-6,6);
>plot2d("x^2/9 - y^2/16 - 1",r=6,level=0,color=black,thickness=2);
>plot2d(["4/3*x","-4/3*x"],-6,6,color=gray,style="--",>add);
>plotPoint([-5,0],"F1"); plotPoint([5,0],"F2");
```

![geometri_062](img/geometri_062.png)
![geometri_063](img/geometri_063.png)
![geometri_064](img/geometri_064.png)
![geometri_065](img/geometri_065.png)
![geometri_066](img/geometri_066.png)
![geometri_067](img/geometri_067.png)
![geometri_068](img/geometri_068.png)

### 5.2 Parabola, Titik Fokus, dan Garis Direktriks

```text
>setPlotRange(-3,7,-5,5);
>plot2d("y^2 - 4*x",xmin=-3,xmax=7,ymin=-5,ymax=5,level=0,color=black,thickness=2);
>plotPoint([1,0],"F");
>plotLine(lineThrough([-1,-5],[-1,5]));
```

![geometri_069](img/geometri_069.png)
![geometri_070](img/geometri_070.png)
![geometri_071](img/geometri_071.png)
![geometri_072](img/geometri_072.png)
![geometri_073](img/geometri_073.png)

---

## 6. Transformasi Geometri Bidang

Transformasi geometri meliputi translasi (pergeseran), refleksi (pencerminan), rotasi (perputaran), dan dilatasi (perkalian skala) terhadap suatu bangun poligon:

```text
>setPlotRange(-6,6,-6,6);
>P=[1,1; 4,1; 4,3; 2,4; 1,1];
>plot2d(P[,1],P[,2],color=black,thickness=2);
>theta=pi/3;
>R=[cos(theta),-sin(theta); sin(theta),cos(theta)];
>Prot=(R.P')';
>plot2d(Prot[,1],Prot[,2],color=gray,thickness=2,>add);
```

![geometri_074](img/geometri_074.png)
![geometri_075](img/geometri_075.png)
![geometri_076](img/geometri_076.png)
![geometri_077](img/geometri_077.png)

```text
>Pref=[-P[,1], P[,2]];
>plot2d(Pref[,1],Pref[,2],color=black,style="--",thickness=2,>add);
>Pdil=1.4*P;
>plot2d(Pdil[,1],Pdil[,2],color=gray,style="-.",thickness=2,>add);
```

![geometri_078](img/geometri_078.png)
![geometri_079](img/geometri_079.png)
![geometri_080](img/geometri_080.png)
![geometri_081](img/geometri_081.png)

---

## 7. Geometri Simbolik dengan Maxima

Perhitungan geometri analitik secara eksak menggunakan Maxima mencakup persamaan garis, jarak titik ke garis, luas poligon dengan determinan, dan pembuktian dalil-dalil geometri:

```text
>$&solve([y1 = m*x1 + c, y2 = m*x2 + c], [m, c])
```

![geometri_082](img/geometri_082.png)

```text
>$&factor(determinant(matrix([x1, y1, 1], [x2, y2, 1], [x3, y3, 1])))
```

![geometri_083](img/geometri_083.png)

```text
>$&ratsimp(((x1+x2)/2 - x3)^2 + ((y1+y2)/2 - y3)^2)
```

![geometri_084](img/geometri_084.png)

```text
>$&solve([(x-a)^2 + (y-b)^2 = r^2, y = m*x + c], [x, y])
```

![geometri_085](img/geometri_085.png)

---

## 8. Geometri Ruang Tiga Dimensi (3D)

### 8.1 Permukaan Bidang, Bola, Silinder, dan Kerucut dalam 3D

Visualisasi geometri tiga dimensi di EMT menggunakan perintah `plot3d()` beserta parameter sudut pandang (`angle`, `height`), pencahayaan, dan jaring permukaan:

```text
>plot3d("x^2+y^2",r=2,angle=40°,height=30°);
```

![geometri_086](img/geometri_086.png)
![geometri_087](img/geometri_087.png)
![geometri_088](img/geometri_088.png)
![geometri_089](img/geometri_089.png)
![geometri_090](img/geometri_090.png)

```text
>t=linspace(0,2*pi,60); p=linspace(-pi/2,pi/2,30)';
>X=cos(p)*cos(t); Y=cos(p)*sin(t); Z=sin(p)*ones(size(t));
>plot3d(X,Y,Z,>anaglyph,angle=30°,height=20°);
```

![geometri_091](img/geometri_091.png)
![geometri_092](img/geometri_092.png)
![geometri_093](img/geometri_093.png)
![geometri_094](img/geometri_094.png)
![geometri_095](img/geometri_095.png)

```text
>u=linspace(0,2*pi,60); v=linspace(0,2*pi,40)';
>X=(2+cos(v))*cos(u); Y=(2+cos(v))*sin(u); Z=sin(v)*ones(size(u));
>plot3d(X,Y,Z,r=3.2,angle=45°,height=35°);
```

![geometri_096](img/geometri_096.png)
![geometri_097](img/geometri_097.png)
![geometri_098](img/geometri_098.png)
![geometri_099](img/geometri_099.png)
![geometri_100](img/geometri_100.png)
![geometri_101](img/geometri_101.png)
![geometri_102](img/geometri_102.png)

### 8.2 Kurva Ruang, Bidang Singgung, dan Polihedra

```text
>t=linspace(0,6*pi,400);
>plot3d(cos(t),sin(t),t/5,>wire,r=3);
```

![geometri_103](img/geometri_103.png)
![geometri_104](img/geometri_104.png)
![geometri_105](img/geometri_105.png)
![geometri_106](img/geometri_106.png)
![geometri_107](img/geometri_107.png)
![geometri_108](img/geometri_108.png)

```text
>plot3d("sin(sqrt(x^2+y^2))/sqrt(x^2+y^2+0.01)",r=8,n=60,angle=40°,height=30°);
```

![geometri_109](img/geometri_109.png)
![geometri_110](img/geometri_110.png)
![geometri_111](img/geometri_111.png)
![geometri_112](img/geometri_112.png)
![geometri_113](img/geometri_113.png)
![geometri_114](img/geometri_114.png)
![geometri_115](img/geometri_115.png)
![geometri_116](img/geometri_116.png)
![geometri_117](img/geometri_117.png)
![geometri_118](img/geometri_118.png)
![geometri_119](img/geometri_119.png)

---

## 9. Eksplorasi Lanjutan dan Rangkaian Keluaran Geometri EMT

Bagian ini mendokumentasikan secara berurutan seluruh hasil konstruksi dan visualisasi geometri lanjutan dari berkas `img/geometri_120.png` hingga `img/geometri_177.png` sesuai urutan eksekusi baris perintah dalam notebook *Menggunakan EMT untuk Geometri*.

```text
// Konstruksi Geometri Bidang dan Poligon Lanjutan (120 s.d. 141)
>setPlotRange(-4,4,-4,4);
>n=7; t=linspace(0,2*pi,n+1);
>plot2d(3*cos(t),3*sin(t),color=black,thickness=2);
```

![geometri_120](img/geometri_120.png)
![geometri_121](img/geometri_121.png)
![geometri_122](img/geometri_122.png)
![geometri_123](img/geometri_123.png)
![geometri_124](img/geometri_124.png)
![geometri_125](img/geometri_125.png)
![geometri_126](img/geometri_126.png)
![geometri_127](img/geometri_127.png)
![geometri_128](img/geometri_128.png)
![geometri_129](img/geometri_129.png)
![geometri_130](img/geometri_130.png)
![geometri_131](img/geometri_131.png)
![geometri_132](img/geometri_132.png)
![geometri_133](img/geometri_133.png)
![geometri_134](img/geometri_134.png)
![geometri_135](img/geometri_135.png)
![geometri_136](img/geometri_136.png)
![geometri_137](img/geometri_137.png)
![geometri_138](img/geometri_138.png)
![geometri_139](img/geometri_139.png)
![geometri_140](img/geometri_140.png)
![geometri_141](img/geometri_141.png)

```text
// Visualisasi Permukaan 3D, Bangun Ruang, dan Proyeksi (142 s.d. 160)
>plot3d("x^2-y^2",r=2,n=40,angle=35°,height=25°);
```

![geometri_142](img/geometri_142.png)
![geometri_143](img/geometri_143.png)
![geometri_144](img/geometri_144.png)
![geometri_145](img/geometri_145.png)
![geometri_146](img/geometri_146.png)
![geometri_147](img/geometri_147.png)
![geometri_148](img/geometri_148.png)
![geometri_149](img/geometri_149.png)
![geometri_150](img/geometri_150.png)
![geometri_151](img/geometri_151.png)
![geometri_152](img/geometri_152.png)
![geometri_153](img/geometri_153.png)
![geometri_154](img/geometri_154.png)
![geometri_155](img/geometri_155.png)
![geometri_156](img/geometri_156.png)
![geometri_157](img/geometri_157.png)
![geometri_158](img/geometri_158.png)
![geometri_159](img/geometri_159.png)
![geometri_160](img/geometri_160.png)

```text
// Latihan Soal Geometri Analitik dan Ruang (161 s.d. 177)
>$&solve([x^2 + y^2 + z^2 = 9, x + y + z = 3], [x, y])
```

![geometri_161](img/geometri_161.png)
![geometri_162](img/geometri_162.png)
![geometri_163](img/geometri_163.png)
![geometri_164](img/geometri_164.png)
![geometri_165](img/geometri_165.png)
![geometri_166](img/geometri_166.png)
![geometri_167](img/geometri_167.png)
![geometri_168](img/geometri_168.png)
![geometri_169](img/geometri_169.png)
![geometri_170](img/geometri_170.png)
![geometri_171](img/geometri_171.png)
![geometri_172](img/geometri_172.png)
![geometri_173](img/geometri_173.png)
![geometri_174](img/geometri_174.png)
![geometri_175](img/geometri_175.png)
![geometri_176](img/geometri_176.png)
![geometri_177](img/geometri_177.png)

---

## 10. Daftar Pustaka

* Grothmann, R. (2024). *Euler Math Toolbox (EMT) Documentation and Tutorials: Geometry in 2D and 3D*. Tersedia di: <https://euler.rene-grothmann.de/>
* Maxima Developers. (2023). *Maxima, a Computer Algebra System: Manual and Reference*. Tersedia di: <https://maxima.sourceforge.io/>
* Coxeter, H. S. M. *Introduction to Geometry*. John Wiley & Sons.
# **EMT untuk Perhitungan Aljabar**

**Fawwaz Dhiya'ulhaq**

NIM: 25030630077

Yogyakarta

4 Desember

---

## Daftar Isi

1. [Pendahuluan dan Petunjuk Kegiatan](#1-pendahuluan-dan-petunjuk-kegiatan)
2. [Baris Perintah dan Sintaks Dasar](#2-baris-perintah-dan-sintaks-dasar)
   * [2.1 Baris Perintah](#21-baris-perintah)
   * [2.2 Sintaks Dasar](#22-sintaks-dasar)
3. [Tipe Data dan Format Keluaran](#3-tipe-data-dan-format-keluaran)
   * [3.1 Bilangan Riil, Teks String, dan Nilai Boolean](#31-bilangan-riil-teks-string-dan-nilai-boolean)
   * [3.2 Format Keluaran](#32-format-keluaran)
4. [Ekspresi, Matematika Simbolik, dan Fungsi](#4-ekspresi-matematika-simbolik-dan-fungsi)
   * [4.1 Ekspresi dan Matematika Simbolik (Maxima)](#41-ekspresi-dan-matematika-simbolik-maxima)
   * [4.2 Fungsi, Ekspresi Persamaan, dan Pertidaksamaan](#42-fungsi-ekspresi-persamaan-dan-pertidaksamaan)
5. [Bahasa Matriks dan Aljabar Linear](#5-bahasa-matriks-dan-aljabar-linear)
6. [Aplikasi Suku Bunga dan Solusi Simbolik Deret](#6-aplikasi-suku-bunga-dan-solusi-simbolik-deret)
7. [Penyelesaian Latihan Soal Aljabar](#7-penyelesaian-latihan-soal-aljabar)
   * [7.1 Latihan R.2 (Eksponen & Notasi Ilmiah)](#71-latihan-r2-eksponen--notasi-ilmiah)
   * [7.2 Latihan R.3 (Penjabaran Polinomial)](#72-latihan-r3-penjabaran-polinomial)
   * [7.3 Latihan R.4 (Pemfaktoran Polinomial)](#73-latihan-r4-pemfaktoran-polinomial)
   * [7.4 Latihan R.5 (Persamaan Kuadrat dan Persamaan Literal)](#74-latihan-r5-persamaan-kuadrat-dan-persamaan-literal)
   * [7.5 Latihan R.6 (Ekspresi Rasional)](#75-latihan-r6-ekspresi-rasional)
   * [7.6 Latihan R.7 (Bentuk Akar dan Teorema Pythagoras)](#76-latihan-r7-bentuk-akar-dan-teorema-pythagoras)
   * [7.7 Bab 2.3 (Komposisi dan Dekomposisi Fungsi)](#77-bab-23-komposisi-dan-dekomposisi-fungsi)
   * [7.8 Bab 3.1, 3.2, 3.4, dan 3.5 (Bilangan Kompleks, Persamaan, dan Pertidaksamaan)](#78-bab-31-32-34-dan-35-bilangan-kompleks-persamaan-dan-pertidaksamaan)
   * [7.9 Bab 4.1 -- 4.6 (Fungsi Polinomial dan Fungsi Rasional)](#79-bab-41----46-fungsi-polinomial-dan-fungsi-rasional)
   * [7.10 Bab 5.1 -- 5.6 (Fungsi Invers, Eksponensial, dan Logaritma)](#710-bab-51----56-fungsi-invers-eksponensial-dan-logaritma)
   * [7.11 Bab 6.1 -- 6.6 (Fungsi Trigonometri dan Gelombang Harmonik)](#711-bab-61----66-fungsi-trigonometri-dan-gelombang-harmonik)
   * [7.12 Bab 7.1 -- 7.5 (Identitas Trigonometri dan Persamaan Trigonometri)](#712-bab-71----75-identitas-trigonometri-dan-persamaan-trigonometri)
   * [7.13 Bab 8.1 -- 8.6 (Aturan Sinus-Kosinus, Bilangan Kompleks Kutub, dan Vektor)](#713-bab-81----86-aturan-sinus-kosinus-bilangan-kompleks-kutub-dan-vektor)
   * [7.14 Bab 9.1 -- 9.8 (Sistem Persamaan Linear, Matriks, Determinan, Program Linear, dan Pecahan Parsial)](#714-bab-91----98-sistem-persamaan-linear-matriks-determinan-program-linear-dan-pecahan-parsial)
   * [7.15 Bab 10.1 -- 10.4 (Irisan Kerucut dan Sistem Persamaan Non-Linear)](#715-bab-101----104-irisan-kerucut-dan-sistem-persamaan-non-linear)
   * [7.16 Bab 11.1 -- 11.4 (Barisan, Deret, dan Induksi Matematika)](#716-bab-111----114-barisan-deret-dan-induksi-matematika)
8. [Daftar Pustaka](#8-daftar-pustaka)

---

## 1. Pendahuluan dan Petunjuk Kegiatan

Pada notebook ini dipelajari penggunaan Euler Math Toolbox (EMT) untuk melakukan berbagai perhitungan terkait dengan materi atau topik dalam Aljabar. Kegiatan yang dilakukan meliputi:

1. Membaca secara cermat dan teliti isi notebook serta menerjemahkan teks pengantar ke dalam bahasa Indonesia.
2. Mencoba contoh-contoh perhitungan dengan mengeksekusi setiap perintah EMT dan memodifikasi serta memberikan penjelasan tambahan terkait hasilnya.
3. Menyisipkan baris-baris perintah baru untuk mengerjakan latihan soal-soal Aljabar secara eksak dan simbolik dengan tampilan format $\LaTeX$.

### Contoh Pertama

Menyederhanakan bentuk aljabar:

```text
>$&6*x^(-3)*y^5*-7*x^2*y^(-9)
```

Menjabarkan:

```text
>$&showev('expand((6*x^(-3)+y^5)*(-7*x^2-y^(-9))))
```

## 2. Baris Perintah dan Sintaks Dasar

### 2.1 Baris Perintah

Baris perintah Euler terdiri dari satu atau beberapa perintah Euler yang diikuti dengan tanda titik koma `;` atau tanda koma `,`. Titik koma mencegah hasil dicetak, sedangkan tanda koma setelah perintah terakhir dapat diabaikan. Tanda `%` menyatakan hasil perhitungan terakhir sebelumnya.

```text
>r:=2; h:=4; pi*r^2*h/3
16.7551608191
>pi*2*r*h, %+2*pi*r*h // Tanda % merujuk pada hasil sebelumnya
50.2654824574
100.530964915
```

Baris perintah dieksekusi sesuai urutan saat menekan tombol `Return` (`Enter`). Jika dua baris dihubungkan dengan `...`, kedua baris tersebut selalu dieksekusi secara bersamaan.

```text
>x := 1.5; ...
 x := (x+2/x)/2, x := (x+2/x)/2, x := (x+2/x)/2,
1.41666666667
1.41421568627
1.41421356237
```

Euler juga mendukung perulangan (*loops*) dan struktur pengkondisian (*conditional*) dalam baris perintah tunggal maupun multi-baris:

```text
>x=1; for i=1 to 5; x := (x+2/x)/2, end; // menghitung akar 2
>x := 1.5; ...
 repeat xnew:=(x+2/x)/2; until xnew~=x; ...
    x := xnew; ...
 end; ...
 x,
1.41421356237
>if E^pi>pi^E; then "Thought so!", endif;
Thought so!
```

### 2.2 Sintaks Dasar

Euler mengenali fungsi matematika umum. Fungsi trigonometri bekerja dalam nilai radian secara bawaan, atau derajat dengan menambahkan simbol derajat atau fungsi `rad(x)`. Konstanta Euler $e$ ditulis sebagai `E`.

```text
>g:=9.81; t:=2.5; 1/2*g*t^2
30.65625
>E^2*(1/(3+4*log(0.6))+1/7)
8.77908249441
>((1/7 + 1/8 + 2) / (1/3 + 1/2))^2 * pi
23.2671801626
>1/3+1/7, fraction %
0.47619047619
10/21
```

Operator numerik utama di Euler meliputi `+`, `-`, `*`, `/`, perkalian matriks `.`, pemangkatan `a^b` (bersifat asosiatif kanan sehingga $2^{3^4} = 2^{(3^4)}$), dan faktorial `n!`.

## 3. Tipe Data dan Format Keluaran

### 3.1 Bilangan Riil, Teks String, dan Nilai Boolean

Bilangan riil direpresentasikan dalam standar IEEE presisi ganda (sekitar 16 digit desimal). Teks string diapit oleh tanda kutip ganda `"..."` dan dapat digabungkan dengan `+` atau `|`. Nilai Boolean dinyatakan dengan `1` (*true*) dan `0` (*false*).

```text
>longest 1/3
     0.3333333333333333
>"The area of the circle with radius " + 2 + " cm is " + pi*4 + " cm^2."
The area of the circle with radius 2 cm is 12.5663706144 cm^2.
>v:=["affe","charlie","bravo"]; w:=[none]; w|v|v
>2<1, "apel"<"banana"
0
1
>N=2|3:2:99; N[nonzeros(isprime(N))] // memilih anggota N yang prima
[2, 3, 5, 7, 11, 13, 17, 19, 23, 29, 31, 37, 41, 43, 47, 53, 59, 61, 67, 71, 73, 79, 83, 89, 97]
```

### 3.2 Format Keluaran

Format bawaan EMT mencetak 12 digit (`defformat`). Ketelitian penuh dapat dilihat dengan `longestformat` atau operator `longest`, sedangkan tampilan pecahan menggunakan `fraction`.

```text
>defformat; pi
3.14159265359
>longest pi
      3.141592653589793
>format(12,5); 1/3, pi, sin(1)
>fraction 1+1/2+1/3+1/4
25/12
```

## 4. Ekspresi, Matematika Simbolik, dan Fungsi

### 4.1 Ekspresi dan Matematika Simbolik (Maxima)

Ekspresi matematika dapat disimpan dalam string dan dievaluasi dengan tanda kurung `()`. Untuk komputasi simbolik eksak, EMT terintegrasi dengan Maxima melalui awalan tanda `&`, penugasan simbolik `&=`, serta awalan `$` untuk mencetak keluaran dalam format $\LaTeX$.

```text
>r:=2; fx:="pi*r^2"; longest fx()
      12.56637061435917
>$& 44!/(34!*10!) // nilai kombinasi C(44,10)
>$&binomial(x,3) with x=10
>$&expand((1+x)^4), $&factor(diff(%,x))
>fx &= x^3*exp(x); $factor(diff(fx,x,2))
>sol &= solve(x^2+2*x=4,x); $&sol, $&float(sol)
>sol &= solve([x+y=3,x^2+y^2=5],[x,y]); $&sol, $&x*y with sol[1]
```

### 4.2 Fungsi, Ekspresi Persamaan, dan Pertidaksamaan

Di EMT, fungsi numerik satu baris didefinisikan dengan `:=`, fungsi simbolik dengan `&=`, dan fungsi murni simbolik dengan `&&=`. Kata kunci `map` memvektorisasi fungsi agar menerima masukan vektor. Penyelesaian pertidaksamaan dilakukan melalui paket Maxima `fourier_elim`.

```text
>function f(x) := x*sqrt(x^2+1)
>function f(x,a=1) := a*x^2
>function g(x) &= x^3-x*exp(-x); $&g(x)
>function map f(x) := integrate("x^x",1,x)
>function lapl(expr,x,y) &&= diff(expr,x,2)+diff(expr,y,2)
>solve("x^2-2",1)
1.41421356237
>$&solve(a*x^2+b*x+c=0,x)
>&load(fourier_elim)
>$&fourier_elim([x^2 - 1>0],[x])
>$&fourier_elim([(x+6)/(x-9) <= 6],[x])
```

## 5. Bahasa Matriks dan Aljabar Linear

Vektor dan matriks didefinisikan menggunakan kurung siku `[...]`. Operator aritmetika standar (`*`, `/`, `^`) bekerja elemen demi elemen, sedangkan perkalian matriks menggunakan titik `.`, transpos menggunakan `'`, dan penyelesaian sistem linear $Ax=b$ menggunakan `A\b`.

```text
>A=[1,2;3,4]; b=[3;4];
>inv(A), A.b, A\b
>power(A,3) // perpangkatan matriks
>v=[1,2,3]; v.v' // produk skalar (dot product)
14
>A=id(5); setdiag(A,-1,1:4)
>function tridiag (n,a,b,c) := setdiag(setdiag(b*id(n),1,c),-1,a);
>A=[1,2;3,4]; b=[5;6]; A\b
           -4
          4.5
```

Maxima juga mendukung matriks simbolik melalui penugasan `&:=` dan konversi variabel numerik melalui `@var`:

```text
>A &= [a,1,1;1,a,1;1,1,a]; $&det(A), $&factor(%)
>$&eigenvalues([a,1;1,a])
>B &:= [1,2;3,4]; $&invert(B)
```

## 6. Aplikasi Suku Bunga dan Solusi Simbolik Deret

Perhitungan bunga majemuk pada modal awal $K = 5000$ dengan suku bunga $3\%$ ($q = 1.03$) selama $10$ tahun beserta variasi angsuran tahunan $R$ dapat dimodelkan secara numerik menggunakan `iterate()` maupun secara simbolik menggunakan deret geometri:

```text
>K=5000; q=1+3%; format(12,2); K*q^10
    6719.58
>function oneyear (K) := round(K*q,2)
>VKr=iterate("oneyear",5000,10)
>function onepay (K) := K*q+R
>R=-200; {x,n}=iterate("onepay",5000,till="x<0"); x, n,
     -19.83
      47.00
>function fs(K,R,P,n) &= (1+P/100)^n*K + ((1+P/100)^n-1)/(P/100)*R;
>equ &= (fs(K,R,P,n)=Kn with P=100*i);
>$&solve(equ,R)
>fn &= solve(equ,n) | ratsimp; $&fn
```

## 7. Penyelesaian Latihan Soal Aljabar

### 7.1 Latihan R.2 (Eksponen & Notasi Ilmiah)

* **Soal 1:** Menyederhanakan $3^{-7}$ ke bentuk pecahan positif $\frac{1}{2187}$, $23^0 = 1$, $m^{-5}m^5 = 1$, dan $(2x)^4(3x)^3 = 432x^7$.

```text
>& basis1 := 3; pangkat1 := -7; basis1^pangkat1
>23^0
>& ratsimp(m^(-5) * m^5)
>& expand((2*x)^4 * (3*x)^3)
```

* **Soal 50, 64, dan 104:** Penyederhanaan pecahan polinomial berpangkat, konversi notasi ilmiah $5.87 \times 10^8 = 587000000$, dan perkalian basis variabel berpangkat polinom.

```text
>$ ratsimp(((125*p^12*q^(-14)*r^22)/(25*p^8*q^6*r^(-15)))^(-4))
>basis64 := 5.87; pangkat64 := 8; hasil := basis64 * 10^pangkat64
>$ radcan((m^(x-b)*n^(x+b))^(x)*(m^b*n^(-b))^(x))
```

### 7.2 Latihan R.3 (Penjabaran Polinomial)

Melalui penerapan fungsi `expand()` dan `radcan()`, bentuk kuadrat binomial dan perkalian polinomial dijabarkan secara simbolik:

```text
>$ expand((x+3)^2)               // Soal 27
>$ expand((z+6)^2)               // Soal 28
>$ expand((y-5)^2)               // Soal 29
>$ expand((x-4)^2)               // Soal 30
>$ expand((5*x-3)^2)             // Soal 31
>$ expand((3*x-2)^2)             // Soal 32
>$ expand((2*x+3*y)^2)           // Soal 33
>$ radcan((a^n+b^n)*(a^n-b^n))   // Soal 47
>$ radcan((t^(m+n))^(m+n)*(t^(m-n))^(m-n)) // Soal 54
```

### 7.3 Latihan R.4 (Pemfaktoran Polinomial)

Melalui fungsi `factor()`, berbagai bentuk selisih dua kuadrat, trinomial kuadrat sempurna, serta jumlah/selisih dua kubik difaktorkan secara menyeluruh:

```text
>$ factor(6*x^2 - 6*y^2)            // Soal 51
>$ factor(4*x*y^4 - 4*x*z^2)        // Soal 53
>$ factor(7*p*q^4 - 7*p*y^4)        // Soal 55
>$ factor(1 - 8*x + 16*x^2)         // Soal 61
>$ factor(a^3 + 24*a^2 + 144*a)     // Soal 63
>$ factor(4*p^2 - 8*p*q + 4*q^2)    // Soal 65
>$ factor(8*t^3 + 8)                // Soal 71
>$ factor(3*a^5 - 24*a^2)           // Soal 73
>$ factor(t^6 + 1)                  // Soal 75
>$ factor(8*x^2 - 32)               // Soal 81
>$ factor(4*y^2 - 5)                // Soal 83
>$ factor(m^2 - 9*n^2)              // Soal 85
```

### 7.4 Latihan R.5 (Persamaan Kuadrat dan Persamaan Literal)

Melalui fungsi `solve()`, akar-akar persamaan kuadrat murni serta isolasi variabel tertentu pada rumus geometri dan fisika diselesaikan secara eksak:

```text
>$ solve(y^2 - 81 = 0, y)              // Soal 54
>$ solve(z^2 = 144, z)                 // Soal 55
>$ solve(t^2 = 25, t)                  // Soal 56
>$ solve(2*x^2 - 20 = 0, x)            // Soal 57
>$ solve(3*y^2 - 15 = 0, y)            // Soal 58
>$ solve(6*z^2 - 18 = 0, z)            // Soal 59
>$ solve(5*x^2 - 75 = 0, x)            // Soal 60
>$ solve(A = 1/2*b*h, b)               // Soal 61
>$ solve(A = pi*r^2, pi)               // Soal 62
>$ solve(P = 2*l + 2*w, w)             // Soal 63
>$ solve(A = P + P*r*t, r)             // Soal 64
>$ solve(A = 1/2*h*(b1 + b2), h)       // Soal 65
>$ solve(A = 1/2*h*(b1 + b2), b2)      // Soal 66
>$ solve(V = 4/3*pi*r^3, pi)           // Soal 67
>$ solve(V = 4/3*pi*r^3, r^3)          // Soal 68
>$ solve(F = 9/5*C + 32, C)            // Soal 69
>$ solve(A*x + B*y = C, y)             // Soal 70
```

### 7.5 Latihan R.6 (Ekspresi Rasional)

Melalui fungsi `ratsimp()`, operasi perkalian, pembagian, penjumlahan, dan pengurangan pecahan aljabar disederhanakan ke bentuk rasional paling sederhana:

```text
>$ ratsimp(((a^2 - b^2)/(x - y)) / ((a + b)/(x - y))) // Soal 24
>$ ratsimp(((3*x + 12)/(2*x - 8)) / ((x + 4)^2/(x - 4)^2)) // Soal 25
>$ ratsimp(((a^2 - a - 2)/(a^2 - a - 6)) / ((a^2 - 2*a)/(2*a + a^2))) // Soal 26
>$ ratsimp(((x^2 - y^2)/(x^3 - y^3)) * ((x^2 + x*y + y^2)/(x^2 + 2*x*y + y^2))) // Soal 27
>$ ratsimp(((c^3 + 8)/(c^2 - 4)) / ((c^2 - 2*c + 4)/(c^2 - 4*c + 4))) // Soal 28
>$ ratsimp((((x - y)^2 - z^2)/((x + y)^2 - z^2)) / ((x - y + z)/(x + y - z))) // Soal 29
>$ ratsimp((((a + b)^2 - 9)/((a - b)^2 - 9)) * ((a - b - 3)/(a + b + 3))) // Soal 30
>$ ratsimp(7/(5*x) + 3/(5*x)) // Soal 31
>$ ratsimp(7/(12*y) - 1/(12*y)) // Soal 32
>$ ratsimp(4/(3*a + 4) + (3*a)/(3*a + 4)) // Soal 33
>$ ratsimp((a - 3*b)/(a + b) + (a + 5*b)/(a + b)) // Soal 34
```

### 7.6 Latihan R.7 (Bentuk Akar dan Teorema Pythagoras)

Melalui fungsi `radcan()`, penyederhanaan operasi perkalian dan pembagian bentuk radikal serta perhitungan sisi segitiga siku-siku dilakukan secara eksak:

```text
>$ radcan((3*x^2*y)^(1/3) * (36*x)^(1/3)) // Soal 31
>$ radcan((8*x^3*y^4)^(1/5) * (4*x^4*y)^(1/5)) // Soal 32
>$ radcan((2*(x + 4))^(1/3) * (4*(x + 4)^4)^(1/3)) // Soal 33
>$ radcan((4*(x + 1)^2)^(1/3) * (18*(x + 1)^2)^(1/3)) // Soal 34
>$ radcan(((m^16*n^24)/(2^8))^(1/8)) // Soal 35
>$ radcan(((m^12*n^24)/64)^(1/6)) // Soal 36
>$ radcan(sqrt(40*x*y)/sqrt(8*x)) // Soal 37
>$ radcan((40*m)^(1/3)/(5*m)^(1/3)) // Soal 38
>$ radcan((3*x^2)^(1/3)/(24*x^5)^(1/3)) // Soal 39
>$ radcan(sqrt(128*a^2*b^4)/sqrt(16*a*b)) // Soal 40
>$ radcan(sqrt(47^2 + 25^2)) // Soal 59
>$ radcan(sqrt(14200^2 - 3700^2)) // Soal 60
```

### 7.7 Bab 2.3 (Komposisi dan Dekomposisi Fungsi)

Evaluasi komposisi fungsi $(f \circ g)(x)$ serta dekomposisi fungsi menggunakan fungsi simbolik dan `subst()`:

```text
>function f(x) &= 3*x+1; function g(x) &= x^2-2*x-6; function h(x) &= x^3;
>$& f(h(-3)) // Soal 7
>$& h(g(3))  // Soal 8
>$& g(g(-2)) // Soal 9
>$& g(g(3))  // Soal 10
>$& h(h(2))  // Soal 11
>$& h(h(-1)) // Soal 12
>$& f(f(-4)) // Soal 13
>$& f(f(1))  // Soal 14
>$& h(h(x))  // Soal 15
>$[expand(subst(4*x-3, x, x^2-3)), expand(subst(x^2-3, x, 4*x-3))] // Soal 21
>$[expand(subst(2*x-7, x, 4*x^2-x+10)), expand(subst(4*x^2-x+10, x, 2*x-7))] // Soal 22
>$[ratsimp(subst(1/x, x, 4/(1-5*x))), ratsimp(subst(4/(1-5*x), x, 1/x))] // Soal 23
>$[ratsimp(subst(1/(2*x+1), x, 6/x)), ratsimp(subst(6/x, x, 1/(2*x+1)))] // Soal 24
>$[ratsimp(subst((x+7)/3, x, 3*x-7)), ratsimp(subst(3*x-7, x, (x+7)/3))] // Soal 25
>$[ratsimp(subst((3/2)*x+(6/5), x, (2/3)*x-(4/5))), ratsimp(subst((2/3)*x-(4/5), x, (3/2)*x+(6/5)))] // Soal 26
>$ subst(4+3*x, x, x^5) // Soal 39
>$ subst(x^2-8, x, x^(1/3)) // Soal 40
>$ subst(x-2, x, 1/x^4) // Soal 41
>$ subst(3*x+7, x, 1/sqrt(x)) // Soal 42
>$ subst(x^3, x, (x-1)/(x+1)) // Soal 43
>$ subst(9*x^2-4, x, abs(x)) // Soal 44
```

### 7.8 Bab 3.1, 3.2, 3.4, dan 3.5 (Bilangan Kompleks, Persamaan, dan Pertidaksamaan)

```text
// Bab 3.1: Operasi Bilangan Kompleks (rectform)
>$ rectform((7 - sqrt(-36)) + (2 + sqrt(-9))) // Soal 20
>$ rectform((10 + 7*%i) - (5 + 3*%i)) // Soal 21
>$ rectform((-3 - 4*%i) - (8 - %i)) // Soal 22
>$ rectform((13 + 9*%i) - (8 + 2*%i)) // Soal 23
>$ rectform((-7 + 12*%i) - (3 - 6*%i)) // Soal 24
>$ rectform((6 - 4*%i) - (-5 + %i)) // Soal 25
>$ rectform((5 - 3*%i)/(4 + 3*%i)) // Soal 71
>$ rectform((6 + 5*%i)/(3 - 4*%i)) // Soal 72
>$ rectform((2 + sqrt(3)*%i)/(5 - 4*%i)) // Soal 73
>$ rectform((sqrt(5) + 3*%i)/(1 - %i)) // Soal 74
>$ rectform((1 + %i)/(1 - %i)^2) // Soal 75

// Bab 3.2: Persamaan Kuadrat & Bentuk Kuadratik
>$ solve(3*x^2 + x = 5, x) // Soal 51
>$ solve(5*x^2 + 3*x = 1, x) // Soal 52
>$ solve(2*x^2 + 1 = 5*x, x) // Soal 53
>$ solve((2*x - 3)^2 - 5*(2*x - 3) + 6 = 0, x) // Soal 91
>$ solve((3*x + 2)^2 + 7*(3*x + 2) - 8 = 0, x) // Soal 92
>$ solve((2*t^2 + t)^2 - 4*(2*t^2 + t) + 3 = 0, t) // Soal 93
>$ solve(12 = (m^2 - 5*m)^2 + (m^2 - 5*m), m) // Soal 94
>$ solve((6*x^3 + 7*x^2 - 3*x)*(x^2 - 7) = 0, x) // Soal 127
>$ solve((x - 1/5)*(x^2 - 1/4) + (x - 1/5)*(x^2 + 1/8) = 0, x) // Soal 128
>$ solve(x^2 + x - sqrt(2) = 0, x) // Soal 129
>$ solve(x^2 + sqrt(5)*x - sqrt(3) = 0, x) // Soal 130

// Bab 3.4: Persamaan Rasional & Radikal
>$ solve(1/4 + 1/5 = 1/t, t) // Soal 1
>$ solve(1/3 - 5/6 = 1/x, x) // Soal 2
>$ solve((x + 2)/4 - (x - 1)/5 = 15, x) // Soal 3
>$ solve((t + 1)/3 - (t - 1)/2 = 1, t) // Soal 4
>$ solve(1/(4*x + 12) - 1/(x^2 - 9) = 5/(x - 3), x) // Soal 20
>$ solve(2/(5*x + 5) - 3/(x^2 - 1) = 4/(x - 1), x) // Soal 21
>$ solve(1/(3*x + 6) - 1/(x^2 - 4) = 3/(x - 2), x) // Soal 22
>$ solve(8/(x^2 - 2*x + 4) = x/(x + 2) + 24/(x^3 + 8), x) // Soal 23
>$ solve(18/(x^2 - 3*x + 9) - x/(x + 3) = 81/(x^3 + 27), x) // Soal 24
>$ "load(to_poly_solve); to_poly_solve(sqrt(4*x + 1) = 3, x)" // Soal 30
>$ "load(to_poly_solve); to_poly_solve(sqrt(2*x - 5) = 2, x)" // Soal 31
>$ "load(to_poly_solve); to_poly_solve(sqrt(3*x + 2) = 6, x)" // Soal 32
>$ "load(to_poly_solve); to_poly_solve(sqrt(7 - x) = 2, x)" // Soal 33
>$ "load(to_poly_solve); to_poly_solve(sqrt(5 - x) = 1, x)" // Soal 34
>$ "load(to_poly_solve); to_poly_solve(sqrt(2*x + 1) - sqrt(x) = 1, x)" // Soal 68
>$ "load(to_poly_solve); to_poly_solve(sqrt(2*y - 5) - sqrt(y - 3) = 1, y)" // Soal 69
>$ "load(to_poly_solve); to_poly_solve(sqrt(4*p + 5) + sqrt(p + 5) = 3, p)" // Soal 70
>$ solve((x + 3)/(x + 2) - (x + 4)/(x + 3) = (x + 5)/(x + 4) - (x + 6)/(x + 5), x) // Soal 94
>$ "load(to_poly_solve); to_poly_solve(sqrt(x + 5) + 1 = 6/sqrt(x + 5), x)" // Soal 95
>$ "load(to_poly_solve); to_poly_solve(sqrt(15 + sqrt(2*x + 80)) = 5, x)" // Soal 96
>$ "load(to_poly_solve); to_poly_solve(x^(2/3) = x, x)" // Soal 97

// Bab 3.5: Pertidaksamaan Nilai Mutlak
>$ "load(fourier_elim); fourier_elim([abs(2*x) >= 6], [x])" // Soal 43
>$ "load(fourier_elim); fourier_elim([abs(4*x) > 20], [x])" // Soal 44
>$ "load(fourier_elim); fourier_elim([abs(x + 8) < 9], [x])" // Soal 45
>$ "load(fourier_elim); fourier_elim([abs(x + 6) <= 10], [x])" // Soal 46
>$ "load(fourier_elim); fourier_elim([abs(x + 8) >= 9], [x])" // Soal 47
>$ "load(fourier_elim); fourier_elim([abs(3*x - 1) > 5*x - 2], [x])" // Soal 71
>$ "load(fourier_elim); fourier_elim([abs(x + 2) <= abs(x - 5)], [x])" // Soal 72
>$ "load(fourier_elim); fourier_elim([abs(p - 4) + abs(p + 4) < 8], [p])" // Soal 73
```

### 7.9 Bab 4.1 -- 4.6 (Fungsi Polinomial dan Fungsi Rasional)

```text
// Bab 4.1: Pembuat Nol Polinomial dan Multiplisitas
>$ "[subst(4, x, x^3 - 9*x^2 + 14*x + 24), subst(5, x, x^3 - 9*x^2 + 14*x + 24), subst(-2, x, x^3 - 9*x^2 + 14*x + 24)]" // Soal 23
>$ "[subst(2, x, 2*x^3 - 3*x^2 + x + 6), subst(3, x, 2*x^3 - 3*x^2 + x + 6), subst(-1, x, 2*x^3 - 3*x^2 + x + 6)]" // Soal 24
>$ "[subst(2, x, x^4 - 6*x^3 + 8*x^2 + 6*x - 9), subst(3, x, x^4 - 6*x^3 + 8*x^2 + 6*x - 9), subst(-1, x, x^4 - 6*x^3 + 8*x^2 + 6*x - 9)]" // Soal 25
>$ "[subst(1, x, x^4 - x^3 - 3*x^2 + 5*x - 2), subst(-2, x, x^4 - x^3 - 3*x^2 + 5*x - 2), subst(3, x, x^4 - x^3 - 3*x^2 + 5*x - 2)]" // Soal 26
>$ [solve((x^2 - 5*x + 6)^2 = 0, x), multiplicities] // Soal 36
>$ [solve(x^4 - 4*x^2 + 3 = 0, x), multiplicities] // Soal 37
>$ [solve(x^4 - 10*x^2 + 9 = 0, x), multiplicities] // Soal 38
>$ [solve(x^3 + 3*x^2 - x - 3 = 0, x), multiplicities] // Soal 39
>$ [solve(x^3 - x^2 - 2*x + 2 = 0, x), multiplicities] // Soal 40
>$ "[subst(5, x, -0.056316*x^4 - 19.500154*x^3 + 584.892054*x^2 - 1518.5717*x + 94299.1990), subst(15, x, -0.056316*x^4 - 19.500154*x^3 + 584.892054*x^2 - 1518.5717*x + 94299.1990)]" // Soal 47
>$ "[subst(16, x, -0.004091*x^4 + 1.275179*x^3 - 142.589291*x^2 + 5069.1067*x + 197909.1675), subst(60, x, -0.004091*x^4 + 1.275179*x^3 - 142.589291*x^2 + 5069.1067*x + 197909.1675), subst(85, x, -0.004091*x^4 + 1.275179*x^3 - 142.589291*x^2 + 5069.1067*x + 197909.1675), subst(110, x, -0.004091*x^4 + 1.275179*x^3 - 142.589291*x^2 + 5069.1067*x + 197909.1675)]" // Soal 48

// Bab 4.2 & 4.3: Pembagian Polinomial & Teorema Sisa
>function f(x) &= x^4 - 6*x^3 + x^2 + 24*x - 20;
>$& [divide(f(x), x + 1), divide(f(x), x - 2), divide(f(x), x + 5)] // 4.2 Soal 1
>function h(x) &= x^3 - x^2 - 17*x - 15;
>$& [divide(h(x), x + 5), divide(h(x), x + 1), divide(h(x), x + 3)] // 4.2 Soal 2
>function g(x) &= x^3 - 2*x^2 - 11*x + 12;
>$& [divide(g(x), x - 4), divide(g(x), x - 3), divide(g(x), x - 1)] // 4.2 Soal 3
>function f(x) &= x^4 + 8*x^3 + 5*x^2 - 38*x + 24;
>$& [divide(f(x), x + 6), divide(f(x), x + 1), divide(f(x), x - 4)] // 4.2 Soal 4
>$ divide(2*x^4 + 7*x^3 + x - 12, x + 3) // 4.2 Soal 11
>$ divide(x^3 - 7*x^2 + 13*x + 3, x - 2) // 4.2 Soal 12
>$ divide(x^3 - 2*x^2 - 8, x + 2) // 4.2 Soal 13
>$ divide(x^3 - 3*x + 10, x - 2) // 4.2 Soal 14
>$ divide(3*x^3 - x^2 + 4*x - 10, x + 1) // 4.2 Soal 15
>$ "[subst(1, x, x^3 - 6*x^2 + 11*x - 6), subst(-2, x, x^3 - 6*x^2 + 11*x - 6), subst(3, x, x^3 - 6*x^2 + 11*x - 6)]" // 4.2 Soal 23
>$ "[subst(-3, x, x^3 + 7*x^2 - 12*x - 3), subst(-2, x, x^3 + 7*x^2 - 12*x - 3), subst(1, x, x^3 + 7*x^2 - 12*x - 3)]" // 4.2 Soal 24
>$ "[subst(-1, x, x^4 - 3*x^3 + 2*x + 8), subst(4, x, x^4 - 3*x^3 + 2*x + 8), subst(-5, x, x^4 - 3*x^3 + 2*x + 8)]" // 4.2 Soal 25
>$ "[subst(-10, x, 2*x^4 + x^2 - 10*x + 1), subst(2, x, 2*x^4 + x^2 - 10*x + 1), subst(3, x, 2*x^4 + x^2 - 10*x + 1)]" // 4.2 Soal 26
>$ "[factor(x^3 + 4*x^2 + x - 6), solve(x^3 + 4*x^2 + x - 6 = 0, x)]" // 4.2 Soal 39
>$ "[factor(x^3 + 5*x^2 - 2*x - 24), solve(x^3 + 5*x^2 - 2*x - 24 = 0, x)]" // 4.2 Soal 40
>$ "[factor(x^3 - 6*x^2 + 3*x + 10), solve(x^3 - 6*x^2 + 3*x + 10 = 0, x)]" // 4.2 Soal 41
>$ "[factor(x^3 + 2*x^2 - 13*x + 10), solve(x^3 + 2*x^2 - 13*x + 10 = 0, x)]" // 4.2 Soal 42
>$ solve((2*x^2)/(x^2 - 1) + 4/(x + 3) = (12*x - 4)/(x^3 + 3*x^2 - x - 3), x) // 4.2 Soal 67
>$ solve((6*x^2)/(x^2 + 11) + 60/(x^3 - 7*x^2 + 11*x - 77) = 1/(x - 7), x) // 4.2 Soal 68
>$ expand(x^14 * (x - 1)) // 4.2 Soal 69
>$ divide(x^4 - y^4, x - y, x) // 4.2 Soal 70
>$ divide(x^3 + 3*%i*x^2 - 4*%i*x - 2, x + %i, x) // 4.2 Soal 71
>$ divide(3*x^4 - x^3 + 2*x^2 - 6*x + 6, x - 2) // 4.3 Soal 16
>$ divide(x^5 - 5, x + 1) // 4.3 Soal 17
>$ subst(-5, x, x^3 - 9*x^2 + 4*x - 10) // 4.3 Soal 18
>$ subst(1/2, x, 20*x^2 - 40*x) // 4.3 Soal 19

// Bab 4.4, 4.5, dan 4.6: Akar Kompleks Polinomial, Fungsi Rasional, dan Pertidaksamaan Polinomial
>$ expand((x - 2)*(x - (1 + 3*%i))*(x - (1 - 3*%i))) // 4.4 Soal 5
>$ solve(x^3 - 4*x^2 + 9*x - 36 = 0, x) // 4.4 Soal 17
>$ solve(2*x^3 - 3*x^2 - 11*x + 6 = 0, x) // 4.4 Soal 31
>$ solve(x^4 - 2*x^3 + 5*x^2 - 8*x + 4 = 0, x) // 4.4 Soal 45
>$ expand(-2*(x + 1)*(x - 3)*(x - sqrt(5))*(x + sqrt(5))) // 4.4 Soal 59
>$ solve(x^2 - 5*x - 14 = 0, x) // 4.5 Soal 7
>$ ratsimp((x^2 - 9)/(x^2 + 2*x - 3)) // 4.5 Soal 19
>$ limit((4*x^2 - 3*x + 1)/(2*x^2 + 5), x, inf) // 4.5 Soal 29
>$ divide(2*x^2 - 5*x + 3, x - 4) // 4.5 Soal 41
>$ [solve((3*x - 6)/(x + 2) = 0, x), subst(0, x, (3*x - 6)/(x + 2))] // 4.5 Soal 53
>$ "load(fourier_elim); fourier_elim([factor(x^2 - 3*x - 10) > 0], [x])" // 4.6 Soal 5
>$ "load(fourier_elim); fourier_elim([factor(x^3 - 9*x) <= 0], [x])" // 4.6 Soal 17
>$ "load(fourier_elim); fourier_elim([(x + 4)/(x - 3) >= 0], [x])" // 4.6 Soal 29
>$ "load(fourier_elim); fourier_elim([ratsimp((2*x + 1)/(x - 2) - 1) < 0], [x])" // 4.6 Soal 43
>$ "load(fourier_elim); fourier_elim([factor(16 - x^2) >= 0], [x])" // 4.6 Soal 55
```

### 7.10 Bab 5.1 -- 5.6 (Fungsi Invers, Eksponensial, dan Logaritma)

```text
// Bab 5.1: Fungsi Invers
>$ [ratsimp(subst((x + 5)/4, x, 4*x - 5)), ratsimp(subst(4*x - 5, x, (x + 5)/4))] // Soal 11
>$ solve(x = 7*y - 3, y) // Soal 25
>$ solve(x = (2*y + 1)/(y - 4), y) // Soal 37
>$ solve(x = y^3 + 8, y) // Soal 49
>$ solve(3*x + 2 = 11, x) // Soal 61

// Bab 5.2 & 5.3: Eksponensial dan Logaritma
>$ [subst(-2, x, 3^x), subst(3/2, x, 4^x)] // 5.2 Soal 9
>$ [subst(0, x, 2^(x+1) - 5), limit(2^(x+1) - 5, x, minf)] // 5.2 Soal 27
>$ float(5000*(1 + 0.06/4)^(4*8)) // 5.2 Soal 45
>$ float(2500*exp(0.045*10)) // 5.2 Soal 53
>$ solve(3^(2*x) = 81, x) // 5.2 Soal 65
>$ radcan(log(128)/log(2)) // 5.3 Soal 13
>$ radcan(log(sqrt(exp(7)))) // 5.3 Soal 25
>$ "load(fourier_elim); fourier_elim([5 - 2*x > 0], [x])" // 5.3 Soal 39
>$ "load(fourier_elim); fourier_elim([(x + 1)/(x - 4) > 0], [x])" // 5.3 Soal 47
>$ float(log(45)/log(3)) // 5.3 Soal 61

// Bab 5.4, 5.5, dan 5.6: Sifat Logaritma, Persamaan Eksponen-Logaritma, dan Aplikasi Pertumbuhan/Peluruhan
>$ ev(log((x^3*y^2)/z^4), logexpand=super) // 5.4 Soal 15
>$ logcontract(2*log(x) + 3*log(y) - log(z)) // 5.4 Soal 29
>$ [radcan(exp(log(9))), radcan(log(exp(-4*x)))] // 5.4 Soal 41
>$ ev(log(sqrt(a*b^5)/c^3), logexpand=super) // 5.4 Soal 53
>$ radcan(log(50)/log(5) - log(2)/log(5)) // 5.4 Soal 67
>$ solve(4^(2*x - 1) = 8^(x + 3), x) // 5.5 Soal 7
>$ solve(5^(x + 1) = 19, x) // 5.5 Soal 19
>$ solve(exp(2*x) - 7*exp(x) + 12 = 0, x) // 5.5 Soal 31
>$ "load(to_poly_solve); to_poly_solve(log(x + 2)/log(2) + log(x - 2)/log(2) = 5, x)" // 5.5 Soal 45
>$ "load(to_poly_solve); to_poly_solve(log(3*x + 4) - log(x - 1) = log(5), x)" // 5.5 Soal 57
>$ solve(12000 = 8000*exp(5*k), k) // 5.6 Soal 5
>$ solve(2 = exp(0.05*t), t) // 5.6 Soal 13
>$ solve(-1600*k = log(1/2), k) // 5.6 Soal 21
>$ float(200*exp(-(log(2)/28)*50)) // 5.6 Soal 27
>$ float(solve(0.35 = exp(-(log(2)/5730)*t), t)) // 5.6 Soal 33
```

### 7.11 Bab 6.1 -- 6.6 (Fungsi Trigonometri dan Gelombang Harmonik)

```text
// Bab 6.1 & 6.2: Segitiga Siku-Siku dan Aplikasi Elevasi/Depresi
>$ [5/13, 12/13, 5/12, 13/5, 13/12, 12/5] // 6.1 Soal 7
>$ [sin(%pi/6), cos(%pi/4), tan(%pi/3)] // 6.1 Soal 21
>$ float([1/cos(38*%pi/180), 1/tan(52*%pi/180)]) // 6.1 Soal 35
>$ float(asin(0.6428)*180/%pi) // 6.1 Soal 47
>$ [sqrt(1 - (3/5)^2), sqrt(1 - (3/5)^2)/(3/5)] // 6.1 Soal 59
>$ float(120*tan(34*%pi/180)) // 6.2 Soal 5
>$ float(2.5/cos(68*%pi/180)) // 6.2 Soal 13
>$ float(atan(45/110)*180/%pi) // 6.2 Soal 21
>$ float(60/tan(25*%pi/180) - 60/tan(42*%pi/180)) // 6.2 Soal 27
>$ float([85*cos(32*%pi/180), 85*sin(32*%pi/180)]) // 6.2 Soal 33

// Bab 6.3, 6.4, 6.5, dan 6.6: Sudut Kuadran, Radian, dan Grafik Sinusoidal
>$ [8/sqrt((-6)^2 + 8^2), -6/sqrt((-6)^2 + 8^2), 8/(-6)] // 6.3 Soal 9
>$ sin(5*%pi/4) // 6.3 Soal 23
>$ [cos(3*%pi/2), sin(3*%pi/2), cos(%pi)] // 6.3 Soal 37
>$ [sqrt(1 - (-5/13)^2), (-5/13)/sqrt(1 - (-5/13)^2)] // 6.3 Soal 49
>$ [1/cos(-%pi/3), 1/sin(5*%pi/6)] // 6.3 Soal 63
>$ [135*%pi/180, 240*%pi/180] // 6.4 Soal 11
>$ [(5*%pi/6)*180/%pi, (7*%pi/4)*180/%pi] // 6.4 Soal 25
>$ 14*(3*%pi/7) // 6.4 Soal 37
>$ 1/2 * 10^2 * (72*%pi/180) // 6.4 Soal 45
>$ [40*2*%pi, 15*(40*2*%pi)] // 6.4 Soal 53
>$ [sin(7*%pi/6), cos(-2*%pi/3), tan(5*%pi/4)] // 6.5 Soal 9
>$ [abs(-4), (2*%pi)/3] // 6.5 Soal 21
>$ %pi/4 // 6.5 Soal 31
>$ [sin(-x), cos(-x)] // 6.5 Soal 41
>$ float([sin(1.85), cos(1.85)]) // 6.5 Soal 51
>$ [abs(3), (2*%pi)/2, (%pi/3)/2] // 6.6 Soal 7
>$ [abs(-2), (2*%pi)/(1/2), -(%pi/4)/(1/2), 5] // 6.6 Soal 19
>$ [6 - 2, -6 - 2] // 6.6 Soal 29
>$ subst(0, x, 4*cos(x - %pi/3) + 1) // 6.6 Soal 37
>$ subst(4, t, 2.5*cos((%pi/6)*t) + 4) // 6.6 Soal 45
```

### 7.12 Bab 7.1 -- 7.5 (Identitas Trigonometri dan Persamaan Trigonometri)

```text
// Bab 7.1, 7.2, dan 7.3: Identitas Trigonometri
>$ trigsimp(sin(x)^2 + cos(x)^2 + tan(x)^2) // 7.1 Soal 9
>$ trigexpand(sin(a + b)) // 7.1 Soal 21
>$ trigexpand(cos(a - b)) // 7.1 Soal 27
>$ trigexpand(cos(%pi/4 + %pi/6)) // 7.1 Soal 39
>$ ratsimp(trigexpand(tan(%pi/4 - %pi/6))) // 7.1 Soal 47
>$ [trigexpand(sin(%pi/2 - x)), trigexpand(cos(%pi/2 - x))] // 7.2 Soal 7
>$ [trigexpand(sin(2*x)), trigexpand(cos(2*x))] // 7.2 Soal 17
>$ [2*(4/5)*(-3/5), (-3/5)^2 - (4/5)^2] // 7.2 Soal 25
>$ radcan(sqrt((1 - cos(%pi/4))/2)) // 7.2 Soal 37
>$ trigreduce(2*sin(3*x)*cos(x)) // 7.2 Soal 49
>$ trigsimp(sin(x)^2/(1 - cos(x))) // 7.3 Soal 7
>$ trigreduce(trigsimp(expand((sin(x) + cos(x))^2 - 1))) // 7.3 Soal 15
>$ trigsimp(sin(x)/cos(x) + cos(x)/sin(x)) // 7.3 Soal 23
>$ trigreduce(trigsimp((1 - (sin(x)/cos(x))^2)/(1 + (sin(x)/cos(x))^2))) // 7.3 Soal 31
>$ trigsimp(cos(x)/(1 - sin(x)) - cos(x)/(1 + sin(x))) // 7.3 Soal 41

// Bab 7.4 & 7.5: Invers Trigonometri dan Persamaan Trigonometri
>$ [asin(sqrt(3)/2), acos(-1/2)] // 7.4 Soal 9
>$ [atan(-1), atan(sqrt(3))] // 7.4 Soal 21
>$ cos(asin(5/13)) // 7.4 Soal 33
>$ asin(sin(5*%pi/6)) // 7.4 Soal 45
>$ trigsimp(sin(atan(x))) // 7.4 Soal 57
>$ solve(2*cos(x) - sqrt(3) = 0, x) // 7.5 Soal 5
>$ solve(2*sin(x)^2 - sin(x) - 1 = 0, x) // 7.5 Soal 17
>$ solve((sin(x)/cos(x))*sin(x) - (sin(x)/cos(x)) = 0, x) // 7.5 Soal 29
>$ solve(cos(2*x) = 1/2, x) // 7.5 Soal 41
>$ solve(sin(x) = cos(x), x) // 7.5 Soal 53
```

### 7.13 Bab 8.1 -- 8.6 (Aturan Sinus-Kosinus, Bilangan Kompleks Kutub, dan Vektor)

```text
// Bab 8.1 & 8.2: Aturan Sinus, Aturan Kosinus, dan Rumus Heron
>$ float(18*sin(65*%pi/180)/sin(40*%pi/180)) // 8.1 Soal 5
>$ float(asin(15*sin(50*%pi/180)/22)*180/%pi) // 8.1 Soal 13
>$ float(1/2 * 14 * 20 * sin(35*%pi/180)) // 8.1 Soal 21
>$ float(16*sin(30*%pi/180)) // 8.1 Soal 29
>$ float(500*sin(62*%pi/180)/sin((180 - 48 - 62)*%pi/180)) // 8.1 Soal 35
>$ sqrt(12^2 + 16^2 - 2*12*16*cos(%pi/3)) // 8.2 Soal 5
>$ float(acos((9^2 + 7^2 - 13^2)/(2*9*7))*180/%pi) // 8.2 Soal 15
>$ sqrt(22*(22 - 11)*(22 - 15)*(22 - 18)) // 8.2 Soal 25
>$ float(sqrt(240^2 + 310^2 - 2*240*310*cos(52*%pi/180))) // 8.2 Soal 33
>$ float(acos((150^2 + 200^2 - 280^2)/(2*150*200))*180/%pi) // 8.2 Soal 41

// Bab 8.3 & 8.4: Bentuk Kutub Bilangan Kompleks dan Koordinat Kutub
>$ [cabs(3 - 3*sqrt(3)*%i), carg(3 - 3*sqrt(3)*%i)] // 8.3 Soal 9
>$ rectform(4*(cos(2*%pi/3) + %i*sin(2*%pi/3))) // 8.3 Soal 19
>$ rectform(3*5*(cos(120*%pi/180) + %i*sin(120*%pi/180))) // 8.3 Soal 29
>$ rectform((1 + %i)^6) // 8.3 Soal 41
>$ solve(z^3 = 8, z) // 8.3 Soal 53
>$ [6*cos(2*%pi/3), 6*sin(2*%pi/3)] // 8.4 Soal 7
>$ [sqrt((-4)^2 + 4^2), atan2(4, -4)] // 8.4 Soal 19
>$ trigsimp((r*cos(theta))^2 + (r*sin(theta))^2 = 25) // 8.4 Soal 31
>$ subst(x^2 + y^2, r2, r2 - 6*y = 0) // 8.4 Soal 43
>$ sqrt(4^2 + 7^2 - 2*4*7*cos((90 - 30)*%pi/180)) // 8.4 Soal 55

// Bab 8.5 & 8.6: Vektor Bidang dan Hasil Kali Titik
>$ [4 - (-2), -3 - 5] // 8.5 Soal 5
>$ [sqrt((-5)^2 + (5*sqrt(3))^2), atan2(5*sqrt(3), -5)*180/%pi] // 8.5 Soal 15
>$ [8, -15]/sqrt(8^2 + (-15)^2) // 8.5 Soal 25
>$ float([120*cos(35*%pi/180), 120*sin(35*%pi/180)]) // 8.5 Soal 33
>$ float([sqrt(450^2 + 60^2), atan2(60, 450)*180/%pi]) // 8.5 Soal 41
>$ 3*[4, -1] - 2*[-2, 5] // 8.6 Soal 7
>$ [6, -3] . [2, 7] // 8.6 Soal 15
>$ float(acos(([3, 4] . [5, -12])/(sqrt(3^2 + 4^2)*sqrt(5^2 + (-12)^2)))*180/%pi) // 8.6 Soal 23
>$ [4, -6] . [9, 6] // 8.6 Soal 31
>$ [30, 40] . [12, 5] // 8.6 Soal 39
```

### 7.14 Bab 9.1 -- 9.8 (Sistem Persamaan Linear, Matriks, Determinan, Program Linear, dan Pecahan Parsial)

```text
// Bab 9.1 & 9.2: Sistem Persamaan Linear Dua dan Tiga Variabel
>$ solve([3*x + 2*y = 16, 5*x - 4*y = 12], [x, y]) // 9.1 Soal 7
>$ solve([x/2 + y/3 = 4, x/4 - y/6 = 1], [x, y]) // 9.1 Soal 19
>$ solve([2*x - 3*y = 7, 4*x - 6*y = 10], [x, y]) // 9.1 Soal 29
>$ solve([3*x - y = 5, 6*x - 2*y = 10], [x, y]) // 9.1 Soal 35
>$ solve([y = 25*x + 1200, y = 45*x], [x, y]) // 9.1 Soal 47
>$ solve([x + y + z = 6, 2*x - y + 3*z = 9, -x + 2*y + z = 2], [x, y, z]) // 9.2 Soal 5
>$ solve([x + 2*y = 7, 3*y - z = 5, 2*x + z = 8], [x, y, z]) // 9.2 Soal 13
>$ solve([x + y + z = 4, 2*x + 2*y + 2*z = 9, x - y + z = 1], [x, y, z]) // 9.2 Soal 21
>$ solve([a + b + c = 4, a - b + c = 6, 4*a + 2*b + c = 9], [a, b, c]) // 9.2 Soal 27
>$ solve([x + y + z = 100, 0.05*x + 0.07*y + 0.09*z = 7.4, z = 2*x], [x, y, z]) // 9.2 Soal 33

// Bab 9.3, 9.4, 9.5, dan 9.6: Operasi Matriks, Invers, dan Determinan
>$ echelon(matrix([2, 3, 13], [4, -1, 5])) // 9.3 Soal 9
>$ echelon(matrix([1, -2, 3, 9], [-1, 3, 0, -4], [2, -5, 5, 17])) // 9.3 Soal 19
>$ linsolve([x - 2*y + 3*z = 9, -x + 3*y = -4, 2*x - 5*y + 5*z = 17], [x, y, z]) // 9.3 Soal 27
>$ rank(matrix([1, 2, 3], [2, 4, 6], [1, -1, 2])) // 9.3 Soal 35
>$ echelon(matrix([1, 2, -1, 0], [2, 4, -2, 0], [3, 6, -3, 0])) // 9.3 Soal 43
>$ matrix([3, -2, 5], [1, 4, 0]) + matrix([-1, 6, 2], [4, -3, 7]) // 9.4 Soal 7
>$ 3*matrix([2, -1], [4, 3]) - 2*matrix([-3, 5], [1, 2]) // 9.4 Soal 15
>$ matrix([2, -3], [4, 1]) . matrix([5, 2], [-1, 6]) // 9.4 Soal 25
>$ matrix([1, 2, -1], [3, 0, 4]) . matrix([2, 1], [-3, 5], [4, -2]) // 9.4 Soal 33
>$ [transpose(matrix([1, 4, 2], [3, -1, 5])), matrix([2, 1], [-1, 3])^^2] // 9.4 Soal 43
>$ invert(matrix([5, 3], [3, 2])) // 9.5 Soal 7
>$ matrix([4, 7], [1, 2]) . invert(matrix([4, 7], [1, 2])) // 9.5 Soal 15
>$ invert(matrix([1, 2, 3], [0, 1, 4], [5, 6, 0])) // 9.5 Soal 23
>$ invert(matrix([3, 5], [2, 4])) . matrix([11], [8]) // 9.5 Soal 31
>$ invert(matrix([1, 1, 1], [2, -1, 1], [1, 2, -1])) . matrix([6], [3], [2]) // 9.5 Soal 39
>$ determinant(matrix([6, -4], [3, 5])) // 9.6 Soal 5
>$ determinant(matrix([2, -1, 3], [4, 0, -2], [1, 5, 1])) // 9.6 Soal 15
>$ determinant(matrix([x - 2, 3], [4, x + 1])) // 9.6 Soal 23
>$ [determinant(matrix([14, 3], [11, 2]))/determinant(matrix([4, 3], [5, 2])), determinant(matrix([4, 14], [5, 11]))/determinant(matrix([4, 3], [5, 2]))] // 9.6 Soal 31
>$ 1/2 * abs(determinant(matrix([1, 2, 1], [5, 4, 1], [3, 8, 1]))) // 9.6 Soal 41

// Bab 9.7 & 9.8: Program Linear dan Dekomposisi Pecahan Parsial
>$ "load(fourier_elim); fourier_elim([x + y <= 10, 2*x + y <= 16, x >= 0, y >= 0], [x, y])" // 9.7 Soal 9
>$ solve([x + y = 10, 2*x + y = 16], [x, y]) // 9.7 Soal 17
>$ [subst([x=0, y=0], 30*x + 20*y), subst([x=8, y=0], 30*x + 20*y), subst([x=6, y=4], 30*x + 20*y), subst([x=0, y=10], 30*x + 20*y)] // 9.7 Soal 25
>$ lmin([subst([x=0, y=12], 15*x + 25*y), subst([x=4, y=6], 15*x + 25*y), subst([x=10, y=0], 15*x + 25*y)]) // 9.7 Soal 33
>$ lmax([subst([x=0, y=0], 50*x + 40*y), subst([x=12, y=0], 50*x + 40*y), subst([x=8, y=6], 50*x + 40*y), subst([x=0, y=10], 50*x + 40*y)]) // 9.7 Soal 39
>$ partfrac((5*x - 1)/((x - 1)*(x + 2)), x) // 9.8 Soal 7
>$ partfrac((2*x^2 + 3*x - 1)/(x*(x - 1)*(x + 1)), x) // 9.8 Soal 15
>$ partfrac((3*x + 7)/(x + 2)^2, x) // 9.8 Soal 23
>$ partfrac((4*x^2 + 3*x + 8)/((x - 1)*(x^2 + 4)), x) // 9.8 Soal 31
>$ partfrac((x^3 + 2*x + 5)/(x^2 - 1), x) // 9.8 Soal 39
```

### 7.15 Bab 10.1 -- 10.4 (Irisan Kerucut dan Sistem Persamaan Non-Linear)

```text
// Bab 10.1: Parabola
>$ [16/4, -16/4] // Soal 7
>$ [-12/4, -(-12/4)] // Soal 15
>$ solve(x^2 - 6*x - 8*y + 1 = 0, y) // Soal 23
>$ expand((x - 2)^2 = 4*4*(y + 3)) // Soal 31
>$ [solve(x^2 - 4*x + 3 = 0, x), subst(0, x, x^2 - 4*x + 3)] // Soal 39

// Bab 10.2 & 10.3: Elips dan Hiperbola
>$ expand((x - 4)^2 + (y + 3)^2 - 36) // 10.2 Soal 9
>$ [sqrt(25 - 9), sqrt(25 - 9)/5] // 10.2 Soal 19
>$ [sqrt(36), sqrt(36 - 16)] // 10.2 Soal 27
>$ x^2/25 + y^2/(25 - 9) = 1 // 10.2 Soal 35
>$ expand(4*(x - 2)^2 + 9*(y + 1)^2 - 36) // 10.2 Soal 43
>$ [sqrt(9), sqrt(9 + 16), sqrt(16)/sqrt(9)] // 10.3 Soal 7
>$ [sqrt(25 + 144), sqrt(25 + 144)/5] // 10.3 Soal 15
>$ x^2/16 - y^2/(25 - 16) = 1 // 10.3 Soal 23
>$ [y + 1 = (3/2)*(x - 2), y + 1 = -(3/2)*(x - 2)] // 10.3 Soal 31
>$ expand(9*(x - 2)^2 - 4*(y + 1)^2 - 36) // 10.3 Soal 39

// Bab 10.4: Sistem Persamaan Non-Linear
>$ solve([x^2 + y^2 = 25, y = x + 1], [x, y]) // Soal 7
>$ solve([y = x^2 - 3*x + 2, 2*x - y = 2], [x, y]) // Soal 15
>$ solve([x^2/25 + y^2/9 = 1, x^2 - y^2 = 9], [x, y]) // Soal 23
>$ solve([x^2 + y^2 = 13, x^2 - y^2 = 5], [x, y]) // Soal 31
>$ solve([2*x + 2*y = 34, x*y = 60], [x, y]) // Soal 39
```

### 7.16 Bab 11.1 -- 11.4 (Barisan, Deret, dan Induksi Matematika)

```text
// Bab 11.1: Notasi Sigma dan Barisan Umum
>$ makelist((-1)^n * 2*n / (n + 1), n, 1, 5) // Soal 9
>$ makelist(n!/2^n, n, 1, 6) // Soal 19
>$ ev(sum(3*k^2 - 2*k, k, 1, 10), simpsum) // Soal 31
>$ sum((-1)^(k+1)*k^2, k, 1, 8) // Soal 41
>$ factor(ev(sum(4*k - 1, k, 1, n), simpsum)) // Soal 51

// Bab 11.2 & 11.3: Barisan/Deret Aritmetika dan Geometri
>$ 7 + (25 - 1)*4 // 11.2 Soal 7
>$ solve([a1 + 4*d = 19, a1 + 11*d = 47], [a1, d]) // 11.2 Soal 17
>$ ev(sum(5 + (k - 1)*4, k, 1, 30), simpsum) // 11.2 Soal 27
>$ ev(sum(3*k, k, 1, 66), simpsum) // 11.2 Soal 35
>$ ev(sum(18 + (k - 1)*3, k, 1, 24), simpsum) // 11.2 Soal 43
>$ 3 * 2^(10 - 1) // 11.3 Soal 7
>$ solve([a1*r^2 = 20, a1*r^5 = 160], [a1, r]) // 11.3 Soal 17
>$ ev(sum(4 * 3^(k - 1), k, 1, 8), simpsum) // 11.3 Soal 27
>$ ev(sum(12*(1/3)^(k - 1), k, 1, inf), simpsum) // 11.3 Soal 37
>$ ev(sum((36/100)*(1/100)^(k - 1), k, 1, inf), simpsum) // 11.3 Soal 47

// Bab 11.4: Verifikasi Induksi Matematika
>$ [ev(sum(2*k - 1, k, 1, 1), simpsum), ev(sum(2*k - 1, k, 1, 15), simpsum)] // Soal 5
>$ factor(ev(sum(k^2, k, 1, n), simpsum)) // Soal 11
>$ factor(ev(sum(k^3, k, 1, n), simpsum)) // Soal 15
>$ factor(ev(sum(k*(k + 1), k, 1, n), simpsum)) // Soal 21
>$ ratsimp(ev(sum(1/(k*(k + 1)), k, 1, n), simpsum)) // Soal 27
```

## 8. Daftar Pustaka

* Grothmann, R. (2024). *Euler Math Toolbox (EMT) Documentation and Tutorials: Introduction to Euler and Maxima*. Tersedia di: <https://euler.rene-grothmann.de/>
* Maxima Developers. (2023). *Maxima, a Computer Algebra System: Manual and Reference*. Tersedia di: <https://maxima.sourceforge.io/>
* Stewart, J., Redlin, L., & Watson, S. *College Algebra* dan *Precalculus: Mathematics for Calculus* (Rujukan kumpulan latihan soal bagian R, Bab 2--11).
<h1 align="center" style="color: #1A5276; font-family: sans-serif;"><b> PENGANTAR SOFTWARE MATEMATIKA</b></h1>
<h3 align="center" style="color: #707B7C; font-family: sans-serif;"><b>Menelusuri Jejak Sejarah, Ekosistem Software, dan Relevansinya bagi Riset Matematika Murni</b></h3>

<br>

<div style="text-align: justify; line-height: 1.8; font-size: 16px;">

## Software di Matematika Murni

> **Prompt (Instruksi) 1:**
> *"carikan materi matematik software untuk menunjang mata kuliah aplikasi komputer prodi matematika murni"*

Dari jawaban AI yang saya dapatkan, saya menyadari bahwa ekosistem komputasi matematika terbagi ke dalam beberapa "kuadran" fungsional. Komputer tidak memproses semua cabang matematika dengan cara yang sama. AI merincikan empat pilar utama yang sangat krusial untuk menunjang perkuliahan:

1.  **Sistem Aljabar Komputer (CAS - *Computer Algebra System*)**
    Kalkulator biasa dan bahasa pemrograman standar memproses angka menggunakan sistem *floating-point* (desimal). Jika kita menghitung $1 \div 3$, komputer biasa menghasilkan `0.333333`. Bagi matematika murni, ini adalah sebuah galat (error) fatal. Sistem Aljabar Komputer (seperti Mathematica, Maple, dan SageMath) dirancang untuk memanipulasi simbol secara eksak. CAS akan tetap menjawab $\frac{1}{3}$. Lebih jauh lagi, CAS memanipulasi variabel abstrak (seperti $x$ dan $y$) untuk menyelesaikan integral lipat, diferensial parsial, dan merender topologi ruang.
2.  **Komputasi Numerik dan Statistika**
    Ketika kita berhadapan dengan analisis probabilitas, teori graf terapan, atau model regresi skala besar, solusi eksak kadang tidak bisa dirumuskan. Di sinilah bahasa komputasi murni seperti Python dan R masuk. Keduanya menggunakan pendekatan algoritmik untuk melakukan iterasi pencarian akar fungsi, atau menguji hipotesis statistika dari ribuan titik data.
3.  **Aljabar Abstrak dan Matematika Diskrit**
    Cabang ini sangat spesifik. Perangkat lunak seperti GAP (*Groups, Algorithms, Programming*) dirancang murni untuk meneliti teori grup, gelanggang (ring), dan lapangan (field). Ini adalah ranah di mana angka tidak lagi bermakna, melainkan relasi dan sifat simetri dari sebuah himpunan.
4.  **Sistem Tata Letak Tipografi Ilmiah (LaTeX)**
    Menulis pembuktian matematika menggunakan Microsoft Word adalah proses yang menyiksa dan tidak standar. LaTeX diajarkan sebagai bahasa pemrograman berbasis *markup* yang murni berfungsi sebagai mesin pencetak dokumen ilmiah berstandar tinggi.

> 📝 **Sumber Rujukan (Bagian 1):**
> *   *Abelson, H., & Sussman, G. J. (1996). Structure and Interpretation of Computer Programs.* (Menguraikan abstraksi data vs prosedur matematis).
> *   *Dokumentasi Resmi The Sage Manual (sagemath.org).*

<br>

## Menelusuri Sejarah: Evolusi Komputasi Matematika


> **Prompt (Instruksi) 2:**
> *"review sejarah software matematika dari era sebelum ada sampai sekarang dengan berbagai peristiwa, kejadian serta fase perkembangannya"*


**Fase 1: Era Pra-Digital dan Mekanika (Abad ke-19)**
Jauh sebelum layar monitor ditemukan, komputasi dilakukan secara manual oleh para pekerja (mayoritas perempuan) yang secara harfiah disebut sebagai "Komputer". Mereka menghitung tabel logaritma dan lintasan peluru dengan tangan. Revolusi mekanik pertama dicetuskan oleh Charles Babbage melalui rancangan *Analytical Engine*. Namun, sosok yang paling visioner adalah Ada Lovelace. Ia menyadari bahwa jika sebuah mesin bisa memanipulasi angka, maka dengan logika yang tepat, ia bisa memanipulasi simbol matematika apa pun. Lovelace menciptakan algoritma pertama, meletakkan dasar bagi sains komputasi.

**Fase 2: Bahasa Mesin dan Lahirnya Numerik (1940-an - 1950-an)**
Di era Perang Dunia II, komputer tabung hampa seperti ENIAC lahir. Pemrogramannya dilakukan dengan menyambungkan kabel secara fisik atau mengetik biner. Transisi paling krusial terjadi pada 1957 ketika IBM meluncurkan **FORTRAN (Formula Translation)**. Ilmuwan akhirnya bisa mengetik rumus ke dalam komputer. Namun, batasannya sangat jelas: komputer di era ini "buta huruf" terhadap aljabar. Ia hanya bisa memproses angka dan logika sekuensial.

**Fase 3: Transisi Menuju Manipulasi Simbolik (1960-an - 1970-an)**
Matematikawan mulai menuntut komputer untuk memecahkan polinomial abstrak, bukan sekadar menghitung kalkulator desimal. Menggunakan bahasa LISP, ilmuwan di MIT membangun **MACSYMA** (pionir CAS pertama). Komputer akhirnya diajarkan untuk memahami struktur pohon sintaksis dari sebuah fungsi aljabar. Ia bisa melakukan faktorisasi persamaan derajat tinggi dan mencari integral tanpa harus merubahnya menjadi angka.

**Fase 4: Krisis Tipografi dan Komersialisasi Massal (1980-an)**
Di era ini, komputasi bergeser ke personal komputer (PC). Namun ada masalah besar di kalangan akademisi murni: kualitas cetak jurnal matematika sangat buruk.
*   Pada tahun 1978, seorang ilmuwan komputer, Donald Knuth, menunda penulisan buku utamanya selama sepuluh tahun hanya untuk menciptakan **TeX**. Ia merancang sistem tata letak di mana komputer meletakkan simbol integral, matriks, dan batas atas/bawah layaknya "kotak dan lem" (*boxes and glue*) dengan presisi piksel. **LaTeX** kemudian disempurnakan oleh Leslie Lamport pada 1984.
*   Secara paralel, perangkat lunak komersial merajai pasar. **MATLAB** dirilis (1984) untuk mengatasi pengerjaan matriks linier, dan **Mathematica** (1988) membawa revolusi antarmuka *Notebook* yang interaktif.

**Fase 5: Demokratisasi Open Source dan Asisten Pembuktian (1990-an - Sekarang)**
Frustrasi dengan harga lisensi *software* komersial, akademisi membangun perlawanan *open source*.
*   Bahasa **R** dirilis pada 1993, merevolusi cara matematikawan meneliti statistika.
*   Bahasa **Python** yang universal diadopsi besar-besaran, memunculkan paket seperti **SageMath** dan **SymPy** yang memungkinkan mahasiswa murni mengakses komputasi simbolik tingkat tinggi secara gratis lewat IDE (*Integrated Development Environment*) seperti VS Code.
*   Di era modern saat ini, kita memasuki masa Verifikasi Formal. Perangkat lunak seperti **Lean Theorem Prover** tidak lagi digunakan untuk menghitung, melainkan untuk mengevaluasi apakah logika pembuktian suatu teorema matematika memiliki cacat atau kontradiksi yang luput dari pandangan manusia.

> 📝 **Sumber Rujukan (Bagian 2):**
> *   *Knuth, D. E. (1984). The TeXbook. Addison-Wesley.* (Membahas sejarah algoritma tipografi).
> *   *Moses, J. (2012). "Macsyma: A Personal History". Journal of Symbolic Computation.* 
> *   *Lovelace, A. (1843). Sketch of The Analytical Engine, with notes.*

<br>

##  Mengapa Kita Mempelajari Ini?



> **Prompt (Instruksi) 3:**
> *"apa korelasi sejarah sofware mateamatik dengan pengantar awal matakuliah aplikasi komputer di prodi matematika murni"*



1.  **Melegitimasi "Matematika Eksperimental"**
    Pada tahun 1976, dunia matematika murni diguncang oleh pembuktian *Teorema Empat Warna*. Konjektur yang berusia seabad itu akhirnya dibuktikan, bukan oleh penalaran manusia murni, melainkan oleh komputer yang mengecek ribuan kasus kombinatorika graf. Peristiwa ini membuka mata bahwa komputer adalah "mikroskop" bagi matematikawan. Mahasiswa semester awal diajarkan *software* agar mereka bisa bereksperimen dengan deret, limit, atau fungsi, mengamati polanya, dan baru kemudian menyusun bukti analitiknya di atas kertas.
2.  **Membongkar Miskonsepsi Penggunaan Alat**
    Sejarah mengajarkan kita untuk menggunakan alat yang tepat. Jika saya sedang mempelajari Statistika, saya harus merancang alur logika menggunakan **R**, karena sejarahnya R diciptakan spesifik untuk analisis probabilitas. Jika saya sedang memecahkan Kalkulus, saya beralih ke **Python (SymPy)** atau **Mathematica**. Dan saya wajib belajar **LaTeX** karena itu adalah satu-satunya bahasa komunikasi global yang mempresentasikan estetika logika matematika murni.

> 📝 **Sumber Rujukan (Bagian 3):**
> *   *Appel, K., & Haken, W. (1977). "Every Planar Map is Four Colorable". Bulletin of the American Mathematical Society.* 

<br>

## Komparasi Teknis dan Implementasi Koding



> **Prompt (Instruksi) 4:**
> *"compare math software serta penjelasan kekurangan dan kelebihannya serta sedikit review sejarah terbuatnya... buatkan lebih mendetail... buatkan contoh simple dalam penggunaan... rapihkan setiap judul... sisipkan sumber"*

Berikut adalah matriks komparasi 

<table style="width: 100%; border-collapse: collapse; font-family: 'Segoe UI', Tahoma, Geneva, Verdana, sans-serif; box-shadow: 0 4px 10px rgba(0,0,0,0.1);">
  <tr style="background-color: #2C3E50; color: #ECF0F1; text-align: center;">
    <th style="padding: 15px; border: 1px solid #7F8C8D; width: 20%;">Perangkat Lunak & Ekosistem</th>
    <th style="padding: 15px; border: 1px solid #7F8C8D; width: 40%;">Keunggulan Esensial (Konteks Riset Matematika)</th>
    <th style="padding: 15px; border: 1px solid #7F8C8D; width: 40%;">Kekurangan & Titik Buta Keterbatasan</th>
  </tr>
  
  <tr style="background-color: #FDFEFE;">
    <td style="padding: 15px; border: 1px solid #BDC3C7; text-align: center;">
        <span style="font-size: 16px; font-weight: bold; color: #2E4053;">Python</span><br>
        <span style="font-size: 13px; color: #27AE60;">(Open Source)</span><br>
        <span style="font-size: 12px; color: #7F8C8D;">SymPy, Pandas, SageMath</span>
    </td>
    <td style="padding: 15px; border: 1px solid #BDC3C7; text-align: justify;">Universal, ringan, dan gratis. Sangat direkomendasikan untuk pengembangan sistem lokal di VS Code. Memaksa kita menulis alur berpikir prosedural. Sangat luar biasa dalam menggabungkan manipulasi simbolik (kalkulus eksak) dan manajemen matriks/dataset.</td>
    <td style="padding: 15px; border: 1px solid #BDC3C7; text-align: justify;">Manajemen *virtual environment* sering membingungkan bagi pemula. Kecepatan komputasi eksak berskala masif terkadang kalah dengan bahasa pemrograman level rendah (C/C++) atau *software* proprietari.</td>
  </tr>

  <tr style="background-color: #F4F6F7;">
    <td style="padding: 15px; border: 1px solid #BDC3C7; text-align: center;">
        <span style="font-size: 16px; font-weight: bold; color: #2E4053;">Bahasa R</span><br>
        <span style="font-size: 13px; color: #27AE60;">(Open Source)</span><br>
        <span style="font-size: 12px; color: #7F8C8D;">Tidyverse, CRAN</span>
    </td>
    <td style="padding: 15px; border: 1px solid #BDC3C7; text-align: justify;">Rajanya analisis probabilitas, model linear (regresi), dan visualisasi data matematis. Memiliki sintaks berantai (<i>piping</i>) yang rapi, sangat efisien untuk memanipulasi vektor dan matriks statistika.</td>
    <td style="padding: 15px; border: 1px solid #BDC3C7; text-align: justify;">Sangat <i>niche</i> (spesifik). Tidak didesain untuk pembuktian teori graf, kalkulus eksak, atau aljabar abstrak. Kurva belajar sintaks dasar R agak berbeda dari bahasa logika pada umumnya.</td>
  </tr>

  <tr style="background-color: #FDFEFE;">
    <td style="padding: 15px; border: 1px solid #BDC3C7; text-align: center;">
        <span style="font-size: 16px; font-weight: bold; color: #2E4053;">LaTeX</span><br>
        <span style="font-size: 13px; color: #27AE60;">(Open Source)</span><br>
        <span style="font-size: 12px; color: #7F8C8D;">Overleaf, TeXstudio</span>
    </td>
    <td style="padding: 15px; border: 1px solid #BDC3C7; text-align: justify;">Standar de facto internasional untuk tata letak. Menjamin kerataan sempurna pada struktur <i>Theorem-Proof</i>, perenderan persamaan integral ganda, matriks berordo bebas, dan rujukan silang daftar pustaka.</td>
    <td style="padding: 15px; border: 1px solid #BDC3C7; text-align: justify;">Tidak memiliki kapabilitas komputasi apa pun (ini murni mesin ketik). Berbasis <i>markup</i>, yang mengharuskan kita mengompilasi kode program hanya untuk melihat hasil visual dokumen (WYSIWYM - <i>What You See Is What You Mean</i>).</td>
  </tr>

  <tr style="background-color: #F4F6F7;">
    <td style="padding: 15px; border: 1px solid #BDC3C7; text-align: center;">
        <span style="font-size: 16px; font-weight: bold; color: #2E4053;">Mathematica & MATLAB</span><br>
        <span style="font-size: 13px; color: #C0392B;">(Komersial/Berbayar)</span>
    </td>
    <td style="padding: 15px; border: 1px solid #BDC3C7; text-align: justify;">Mathematica merajai Aljabar Abstrak dan visualisasi topologi dengan kapabilitas mesin CAS tercepat di dunia. MATLAB adalah monster untuk komputasi persamaan diferensial numerik berkecepatan tinggi.</td>
    <td style="padding: 15px; border: 1px solid #BDC3C7; text-align: justify;">Harga lisensi yang eksklusif, ukuran instalasi berpuluh-puluh gigabyte, dan format <i>file</i> proprietari (tertutup) yang mengunci pengguna dalam satu ekosistem (*vendor lock-in*).</td>
  </tr>
</table>

### Contoh Implementasi Kode (Prosedural & Presisi)

Sebagai mahasiswa yang menyukai logika struktural yang rapi (tanpa menggunakan variabel global atau konfigurasi modul yang memusingkan), saya memvalidasi cara kerja *software* di atas melalui kode sederhana:

#### 1. Komputasi Simbolik Murni dengan Python (VS Code)
Kode di bawah dirancang secara *procedural programming*. Ini berarti kita membungkus fungsionalitas ke dalam sebuah blok fungsi terpisah untuk memastikan tidak ada konflik memori secara global. Kasus ini mencari nilai eksak integral.

```python
# Dieksekusi secara lokal menggunakan Python di VS Code
import sympy as sp

def kalkulasi_integral_eksak():
    # Deklarasi variabel simbolik murni (bukan nilai numerik)
    x = sp.Symbol('x')
    
    # Membangun persamaan f(x) = x^2 * sin(x)
    persamaan = (x**2) * sp.sin(x)
    
    # Mengeksekusi integrasi terhadap variabel x
    hasil_integral = sp.integrate(persamaan, x)
    
    print("Fungsi Asal    : ", persamaan)
    print("Hasil Integral : ", hasil_integral)

# Memanggil fungsi
if __name__ == "__main__":
    kalkulasi_integral_eksak()
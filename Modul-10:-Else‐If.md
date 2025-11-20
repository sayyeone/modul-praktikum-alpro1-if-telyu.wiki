# MODUL 10: ELSE-IF DALAM BAHASA GO

## 10.1 Paradigma Percabangan

Sebelumnya telah dipelajari bahwa setiap baris kode program akan dieksekusi satu persatu secara sekuensial. Artinya kode program dari baris ke-1 hingga baris terakhir akan dieksekusi satu persatu. 

Bagaimana jika kita ingin baris kode program yang dieksekusi itu berdasarkan syarat atau suatu ketentuan tertentu? 

Sebagai analogi, misalnya ketika kita berada di persimpangan jalan, kita harus memilih apakah akan belok ke kiri atau ke kanan berdasarkan tujuan kita. Maka di dalam pemrograman hal tersebut mungkin untuk dilakukan, struktur kontrol yang digunakan adalah **else-if**.

## 10.2 Karakteristik Else-If

Pada dasarnya else-if tidak jauh berbeda dengan struktur kontrol percabangan menggunakan if-then. Perbedaannya terletak pada adanya **aksi lain** yang akan dieksekusi apabila kondisi tidak terjadi atau bernilai false.

Penulisan struktur kontrol percabangan dengan menggunakan else-if terdiri dari tiga bagian, yaitu:

1. **Kondisi**, yaitu sesuatu syarat atau ketentuan dari suatu percabangan. Kondisi ini harus bernilai boolean, baik itu variabel ataupun hasil operasi yang menghasilkan tipe data boolean (true/false).

2. **Aksi**, yaitu kumpulan instruksi yang akan dilakukan apabila kondisi terpenuhi atau bernilai true.

3. **Aksi lain**, yaitu kumpulan instruksi yang akan dilakukan apabila kondisi tidak terpenuhi atau bernilai false. Artinya aksi dan aksi lain ini merupakan pilihan, yang mana hanya salah satu aksi saja yang akan dieksekusi sesuai dengan nilai dari kondisi.

### Penulisan Dasar

Sebagai contoh ilustrasi penulisannya adalah sebagai berikut:

| Notasi dalam Pseudocode | Notasi dalam Bahasa Go |
|-------------------------|------------------------|
| `if kondisi then`<br>&nbsp;&nbsp;&nbsp;&nbsp;`// aksi`<br>`else`<br>&nbsp;&nbsp;&nbsp;&nbsp;`// aksi lain`<br>`endif` | `if kondisi {`<br>&nbsp;&nbsp;&nbsp;&nbsp;`// aksi`<br>`} else {`<br>&nbsp;&nbsp;&nbsp;&nbsp;`// aksi lain`<br>`}` |

**Catatan:** Penulisan aksi diberi tab atau 4 spasi, untuk mempermudah pembacaan bagian baris kode mana yang merupakan aksi dan mana yang tidak.

### Penulisan dengan Banyak Kondisi

Untuk penulisan dengan kondisi yang lebih banyak, notasi dapat ditulis ke dalam bentuk seperti berikut ini:

| Notasi dalam Pseudocode | Notasi dalam Bahasa Go |
|-------------------------|------------------------|
| `if kondisi_1 then`<br>&nbsp;&nbsp;&nbsp;&nbsp;`// aksi 1`<br>`else`<br>&nbsp;&nbsp;&nbsp;&nbsp;`if kondisi_2 then`<br>&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;`// aksi 2`<br>&nbsp;&nbsp;&nbsp;&nbsp;`else`<br>&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;`if kondisi_3 then`<br>&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;`// aksi 3`<br>&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;`else`<br>&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;`// aksi lain`<br>&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;`endif`<br>&nbsp;&nbsp;&nbsp;&nbsp;`endif`<br>`endif` | `if kondisi_1 {`<br>&nbsp;&nbsp;&nbsp;&nbsp;`// aksi 1`<br>`} else {`<br>&nbsp;&nbsp;&nbsp;&nbsp;`if kondisi_2 {`<br>&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;`// aksi 2`<br>&nbsp;&nbsp;&nbsp;&nbsp;`} else {`<br>&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;`if kondisi_3 {`<br>&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;`// aksi 3`<br>&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;`} else {`<br>&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;`// aksi lain`<br>&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;`}`<br>&nbsp;&nbsp;&nbsp;&nbsp;`}`<br>`}` |

Setiap **aksi ke-i** hanya akan dieksekusi apabila **kondisi ke-i** bernilai true atau benar, sedangkan **aksi lain** hanya akan dieksekusi apabila semua kondisi dari i = 1 s.d n bernilai false.

### Bentuk Penulisan Sederhana

Bentuk penulisan lain yang lebih sederhana adalah sebagai berikut:

| Notasi dalam Pseudocode | Notasi dalam Bahasa Go |
|-------------------------|------------------------|
| `if kondisi_1 then`<br>&nbsp;&nbsp;&nbsp;&nbsp;`// aksi 1`<br>`else if kondisi_2 then`<br>&nbsp;&nbsp;&nbsp;&nbsp;`// aksi 2`<br>`else if kondisi_3 then`<br>&nbsp;&nbsp;&nbsp;&nbsp;`// aksi 3`<br>`else`<br>&nbsp;&nbsp;&nbsp;&nbsp;`// aksi lain`<br>`endif` | `if kondisi_1 {`<br>&nbsp;&nbsp;&nbsp;&nbsp;`// aksi 1`<br>`} else if kondisi_2 {`<br>&nbsp;&nbsp;&nbsp;&nbsp;`// aksi 2`<br>`} else if kondisi_3 {`<br>&nbsp;&nbsp;&nbsp;&nbsp;`// aksi 3`<br>`} else {`<br>&nbsp;&nbsp;&nbsp;&nbsp;`// aksi lain`<br>`}` |

## 10.3 Implementasi Menggunakan Go

### Contoh 1: Program Pembagian

Sebagai contoh, misalnya terdapat suatu program yang akan menampilkan hasil operasi pembagian (a/b). Hasil pembagian hanya akan ditampilkan apabila pembagi tidaklah bernilai 0. Apabila pembagi bernilai 0 maka akan ditampilkan suatu pesan "Variabel b bernilai nol".

```go
// filename: elseif1.go
package main

import "fmt"

func main() {
    var a, b, hasil float64
    
    fmt.Scan(&a, &b)
    
    if b != 0 {
        hasil = a / b
        fmt.Println("Hasil pembagian adalah", hasil)
    } else {
        fmt.Println("Variabel b bernilai nol")
    }
    
    fmt.Println("Program selesai")
}
```

**Output:**
```
C:\users\go\src\hello> go build elseif1.go
C:\users\go\src\hello> .\elseif1
5 2
Hasil pembagian adalah 2.5
Program selesai

C:\users\go\src\hello> .\elseif1
5 0
Variabel b bernilai nol
Program selesai
```

Pada contoh di atas terlihat bahwa, baris `fmt.Println("Variabel b bernilai nol")` hanya akan dieksekusi apabila kondisi `b != 0` bernilai false, artinya b bernilai 0.

### Contoh 2: Konversi Nilai ke Indeks

Contoh konversi (nilai, tubes, kehadiran) menjadi indeks nilai.

```go
if nilai > 75 && adaTubes {
    indeks = 'A'
} else if nilai > 65 {
    indeks = 'B'
} else if nilai > 50 && pctHadir > 0.7 {
    indeks = 'C'
} else {
    indeks = 'F'
}

fmt.Printf("Nilai %v dengan kehadiran %v%% dan buat tubes=%v, mendapat indeks %c\n", 
    nilai, pctHadir*100, adaTubes, indeks)
```

## 10.4 Contoh Soal dan Pembahasan

### Soal 1: Program Cek Bilangan Positif, Negatif, atau Nol

**Soal:**
Buatlah program sederhana yang menentukan apakah suatu bilangan adalah positif, negatif, atau nol.

Masukan terdiri dari satu bilangan bulat.

Keluaran berupa teks "positif", "negatif", atau "nol" sesuai dengan bilangan yang diinput.

**Contoh Masukan dan Keluaran:**

| No | Masukan | Keluaran |
|----|---------|----------|
| 1 | `5` | `positif` |
| 2 | `-3` | `negatif` |
| 3 | `0` | `nol` |

**Jawaban:**

```go
package main

import "fmt"

func main() {
    var angka int
    
    fmt.Print("Masukkan bilangan: ")
    fmt.Scan(&angka)
    
    if angka > 0 {
        fmt.Println("positif")
    } else if angka < 0 {
        fmt.Println("negatif")
    } else {
        fmt.Println("nol")
    }
}
```

**Output:**
```
Masukkan bilangan: 5
positif

Masukkan bilangan: -3
negatif

Masukkan bilangan: 0
nol
```

**Penjelasan:**
- Program membaca satu bilangan bulat
- Menggunakan `if` untuk mengecek apakah angka > 0 (positif)
- Menggunakan `else if` untuk mengecek apakah angka < 0 (negatif)
- Menggunakan `else` untuk kondisi selain itu (pasti nol)

---

### Soal 2: Program Konversi Nilai ke Huruf Mutu

**Soal:**
Buatlah program yang mengkonversi nilai ujian (0-100) menjadi huruf mutu dengan ketentuan:
- Nilai 80-100: A
- Nilai 70-79: B
- Nilai 60-69: C
- Nilai 50-59: D
- Nilai 0-49: E

Masukan berupa satu bilangan bulat yang merupakan nilai ujian.

Keluaran berupa huruf mutu.

**Contoh Masukan dan Keluaran:**

| No | Masukan | Keluaran |
|----|---------|----------|
| 1 | `85` | `A` |
| 2 | `72` | `B` |
| 3 | `55` | `D` |
| 4 | `40` | `E` |

**Jawaban:**

```go
package main

import "fmt"

func main() {
    var nilai int
    
    fmt.Print("Masukkan nilai: ")
    fmt.Scan(&nilai)
    
    if nilai >= 80 {
        fmt.Println("A")
    } else if nilai >= 70 {
        fmt.Println("B")
    } else if nilai >= 60 {
        fmt.Println("C")
    } else if nilai >= 50 {
        fmt.Println("D")
    } else {
        fmt.Println("E")
    }
}
```

**Output:**
```
Masukkan nilai: 85
A

Masukkan nilai: 72
B

Masukkan nilai: 55
D

Masukkan nilai: 40
E
```

**Penjelasan:**
- Program mengecek kondisi dari nilai tertinggi ke terendah
- Karena menggunakan `>=`, maka nilai 80-100 akan masuk ke grade A
- Jika tidak memenuhi kondisi A, baru dicek apakah memenuhi B, dan seterusnya
- Urutan pengecekan sangat penting! Harus dari nilai terbesar ke terkecil

---

### Soal 3: Program Menentukan Bilangan Terbesar dari Tiga Bilangan

**Soal:**
Buatlah program untuk menentukan bilangan terbesar dari tiga bilangan yang diinputkan.

Masukan terdiri dari tiga bilangan bulat.

Keluaran berupa bilangan terbesar dari ketiga bilangan tersebut.

**Contoh Masukan dan Keluaran:**

| No | Masukan | Keluaran |
|----|-----------------------------|----------|
| 1 | `5 8 3` | `Bilangan terbesar: 8` |
| 2 | `12 7 15` | `Bilangan terbesar: 15` |
| 3 | `20 20 10` | `Bilangan terbesar: 20` |

**Jawaban:**

```go
package main

import "fmt"

func main() {
    var a, b, c int
    
    fmt.Print("Masukkan tiga bilangan: ")
    fmt.Scan(&a, &b, &c)
    
    if a >= b && a >= c {
        fmt.Println("Bilangan terbesar:", a)
    } else if b >= a && b >= c {
        fmt.Println("Bilangan terbesar:", b)
    } else {
        fmt.Println("Bilangan terbesar:", c)
    }
}
```

**Output:**
```
Masukkan tiga bilangan: 5 8 3
Bilangan terbesar: 8

Masukkan tiga bilangan: 12 7 15
Bilangan terbesar: 15

Masukkan tiga bilangan: 20 20 10
Bilangan terbesar: 20
```

**Penjelasan:**
- Program membaca tiga bilangan: a, b, dan c
- Kondisi pertama: cek apakah a lebih besar atau sama dengan b DAN a lebih besar atau sama dengan c
- Jika ya, maka a adalah yang terbesar
- Jika tidak, cek apakah b yang terbesar
- Jika b juga bukan, maka pasti c yang terbesar (masuk ke `else`)

---

### Soal 4: Program Cek Tahun Kabisat (Sederhana)

**Soal:**
Buatlah program sederhana untuk mengecek apakah suatu tahun adalah tahun kabisat atau bukan.
Aturan sederhana: Tahun kabisat adalah tahun yang habis dibagi 4.

Masukan berupa satu bilangan bulat yang menyatakan tahun.

Keluaran berupa teks "Tahun Kabisat" atau "Bukan Tahun Kabisat".

**Contoh Masukan dan Keluaran:**

| No | Masukan | Keluaran |
|----|---------|----------|
| 1 | `2024` | `Tahun Kabisat` |
| 2 | `2023` | `Bukan Tahun Kabisat` |
| 3 | `2020` | `Tahun Kabisat` |

**Jawaban:**

```go
package main

import "fmt"

func main() {
    var tahun int
    
    fmt.Print("Masukkan tahun: ")
    fmt.Scan(&tahun)
    
    if tahun % 4 == 0 {
        fmt.Println("Tahun Kabisat")
    } else {
        fmt.Println("Bukan Tahun Kabisat")
    }
}
```

**Output:**
```
Masukkan tahun: 2024
Tahun Kabisat

Masukkan tahun: 2023
Bukan Tahun Kabisat

Masukkan tahun: 2020
Tahun Kabisat
```

**Penjelasan:**
- Program mengecek apakah tahun habis dibagi 4 menggunakan operator modulo `%`
- Jika `tahun % 4 == 0` artinya tahun habis dibagi 4 (sisa bagi = 0)
- Maka tahun tersebut adalah tahun kabisat
- Ini adalah aturan sederhana untuk tahun kabisat

---

## 10.6 Rangkuman

1. **Else-if** digunakan untuk membuat percabangan dengan lebih dari dua pilihan
2. Kondisi diperiksa secara **berurutan dari atas ke bawah**
3. Hanya **satu blok aksi** yang akan dieksekusi
4. Blok **else** bersifat opsional dan akan dieksekusi jika semua kondisi bernilai false
5. Gunakan operator logika **&&** (dan) atau **||** (atau) untuk kondisi yang lebih kompleks
6. Perhatikan urutan kondisi agar tidak ada kondisi yang tidak pernah tercapai

---

**Selamat Belajar!** 🚀
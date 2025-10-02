# MODUL 3: I/O, TIPE DATA & VARIABEL (LATIHAN 1)

---

## 3.1 Integer Division dan Modulo

### 🔢 Integer Division (Pembagian Bulat)
Pembagian pada tipe data integer (*integer division* atau `div`) berbeda dengan pembagian biasa. Hasil pembagian akan bertipe data integer, artinya kita akan **mengabaikan bilangan yang muncul setelah tanda koma** atau floating point. Hasil dari operasi div ini dikenal dengan istilah **quotient** (hasil pembagian bulat).

**Contoh:**
- `10 / 3` pada bilangan biasa = `3.333...`
- `10 / 3` pada integer division = `3` (bagian desimal diabaikan)

**Implementasi di Go:**
```go
var bil_1 int = 10
var bil_2 int = 3
var hasil = bil_1 / bil_2  // hasil = 3
fmt.Println(hasil)         // Output: 3
```

> **Catatan:** Operator `/` di Go akan melakukan integer division apabila **kedua operan bertipe integer**, dan pembagian biasa apabila operan bertipe float.

---

### ➗ Modulo (Sisa Bagi)
**Modulo** atau **modulus** (`mod`) adalah operasi untuk mencari nilai integer dari **sisa pembagian** pada integer division, dikenal juga dengan istilah **remainder**.

**Contoh:**
- `10 % 3 = 1`  
  Karena:  
  - 10 ÷ 3 = 3 (hasil bagi bulat)  
  - Sisa = 10 - (3 × 3) = 1  

- `15 % 4 = 3`  
  Karena:  
  - 15 ÷ 4 = 3 (hasil bagi bulat)  
  - Sisa = 15 - (4 × 3) = 3  

**Implementasi di Go:**
```go
var bil_1 int = 20
var bil_2 int = 3
var hasil = bil_1 % bil_2  
fmt.Println(hasil)         
```

---

### 📐 Hubungan antara DIV dan MOD
Hubungan matematis antara div dan mod dapat diilustrasikan sebagai berikut:

```
dividend = (quotient × divisor) + remainder
```

Dimana:
- **dividend** = bilangan yang dibagi
- **divisor** = pembagi
- **quotient** = hasil div (hasil bagi bulat)
- **remainder** = hasil mod (sisa bagi)

**Contoh verifikasi:**
```
10 = (3 × 3) + 1
10 = 9 + 1 ✓
```

---

### 💡 Aplikasi Praktis: Mencari Digit dalam Bilangan

#### Konsep Dasar
- Semua bilangan apabila di **modulus dengan 10** akan menghasilkan **digit terakhir**
- Semua bilangan apabila di **div dengan 10** akan **menghilangkan digit terakhir**

**Contoh:**
```
1234 % 10 = 4  (digit terakhir)
1234 / 10 = 123 (menghilangkan digit terakhir)

5677 % 10 = 7
5677 / 10 = 567
```

#### Pola Pengambilan Digit
Misalnya X adalah **2357**, maka untuk mendapatkan setiap digit:

| Digit ke- | Nilai | Operasi | Keterangan |
|-----------|-------|---------|------------|
| 1 (ribuan) | 2 | `(X / 1000) % 10` | X / 1000 = 2, tidak perlu mod 10 |
| 2 (ratusan) | 3 | `(X / 100) % 10` | X / 100 = 23, mod 10 = 3 |
| 3 (puluhan) | 5 | `(X / 10) % 10` | X / 10 = 235, mod 10 = 5 |
| 4 (satuan) | 7 | `X % 10` | X / 1 = X, langsung mod 10 |

#### Contoh Program Lengkap
```go
package main

import "fmt"

func main() {
    var bilangan int = 2357
    
    // Mengambil setiap digit
    ribuan := (bilangan / 1000) % 10
    ratusan := (bilangan / 100) % 10
    puluhan := (bilangan / 10) % 10
    satuan := bilangan % 10
    
    fmt.Println("Bilangan:", bilangan)
    fmt.Println("Digit ribuan:", ribuan)
    fmt.Println("Digit ratusan:", ratusan)
    fmt.Println("Digit puluhan:", puluhan)
    fmt.Println("Digit satuan:", satuan)
}
```

**Output:**
```
Bilangan: 2357
Digit ribuan: 2
Digit ratusan: 3
Digit puluhan: 5
Digit satuan: 7
```

---

## 3.2 Casting atau Konversi Tipe Data

### 📌 Konsep Dasar
Pada bahasa pemrograman Go, tipe data bersifat **statis**, artinya tipe data yang sudah didefinisikan **tidak dapat diganti** selama program berjalan. **Casting** merupakan salah satu teknik konversi antar tipe data di dalam bahasa pemrograman.

---

### 🔄 Casting Tipe Data Numerik

#### Syntax Dasar
```go
var var_name data_type = data_type(value)
```

#### Contoh: Float ke Integer
```go
var pi float64 = 3.14
var nilai int = int(pi)
fmt.Println(nilai)  // Output: 3 (bagian desimal hilang)
```

> ⚠️ **Perhatian:** Saat casting dari float ke int, bagian desimal akan **dibuang** (bukan dibulatkan)

#### Contoh: Integer ke Float
```go
var angka int = 5
var hasil float64 = float64(angka)
fmt.Println(hasil)  // Output: 5
```

#### Contoh: Pembagian dengan Hasil Float
```go
var a int = 7
var b int = 2

// Tanpa casting - integer division
hasil1 := a / b
fmt.Println(hasil1)  // Output: 3

// Dengan casting - pembagian biasa
hasil2 := float64(a) / float64(b)
fmt.Println(hasil2)  // Output: 3.5
```

---

### 🔤 Konversi String dan Integer (Package strconv)

Untuk konversi antara string dan integer, kita menggunakan package `strconv` (singkatan dari **string conversion**).

---

#### 📖 Penjelasan Nama Fungsi

##### `Atoi` = **A**SCII **to** **i**nteger
- Mengubah string (teks) menjadi integer (angka)
- Nama ini berasal dari fungsi klasik di bahasa C
- Pikirkan: **"A"** (huruf/karakter) → **"i"** (integer/angka)

**Contoh sederhana:**
```
"123"  →  123
(teks)    (angka)
```

##### `Itoa` = **i**nteger **to** **A**SCII
- Mengubah integer (angka) menjadi string (teks)
- Kebalikan dari Atoi
- Pikirkan: **"i"** (integer/angka) → **"A"** (huruf/karakter)

**Contoh sederhana:**
```
456  →  "456"
(angka)  (teks)
```

> 💡 **Tips Mengingat**: Bayangkan "A" sebagai huruf (string) dan "i" sebagai angka (integer). Arah **to** menunjukkan konversi dari kiri ke kanan!

---

#### String ke Integer - `strconv.Atoi()`

**Kapan digunakan?**
- Saat kita mendapat input dari user (input selalu berbentuk string)
- Saat perlu melakukan operasi matematika dengan data string
- Saat ingin mengubah teks angka menjadi angka sungguhan

**Contoh Program Sederhana:**
```go
package main

import (
    "fmt"
    "strconv"
)

func main() {
    // Input dari user biasanya berupa string
    var inputNilai string = "85"
    
    // Mengubah string menjadi integer
    nilai, _ := strconv.Atoi(inputNilai)
    
    // Sekarang bisa melakukan operasi matematika
    nilaiAkhir := nilai + 10
    
    fmt.Println("Nilai awal:", nilai)
    fmt.Println("Nilai setelah ditambah 10:", nilaiAkhir)
}
```

**Output:**
```
Nilai awal: 85
Nilai setelah ditambah 10: 95
```

**Penjelasan:**
- `inputNilai` adalah string `"85"` (teks)
- `strconv.Atoi(inputNilai)` mengubahnya menjadi integer `85` (angka)
- Sekarang kita bisa menambah, kurang, kali, bagi seperti angka biasa
- Tanda `_` digunakan untuk mengabaikan error (untuk sementara, di modul selanjutnya akan dibahas)

---

#### Integer ke String - `strconv.Itoa()`

**Kapan digunakan?**
- Saat ingin menggabungkan angka dengan teks
- Saat ingin menampilkan angka sebagai bagian dari kalimat
- Saat ingin menyimpan angka ke dalam file teks

**Contoh Program Sederhana:**
```go
package main

import (
    "fmt"
    "strconv"
)

func main() {
    var nim int = 113071049
    var nama string = "Budi"
    
    // Mengubah integer menjadi string
    nimString := strconv.Itoa(nim)
    
    // Sekarang bisa digabungkan dengan string lain
    identitas := nama + " - " + nimString
    
    fmt.Println(identitas)
}
```

**Output:**
```
Budi - 113071049
```

**Penjelasan:**
- `nim` adalah integer `113071049` (angka)
- `strconv.Itoa(nim)` mengubahnya menjadi string `"113071049"` (teks)
- Sekarang bisa digabungkan dengan string lain menggunakan operator `+`

---

#### Contoh Kasus: Hitung Umur dari String

```go
package main

import (
    "fmt"
    "strconv"
)

func main() {
    var tahunLahirString string = "2005"
    var tahunSekarang int = 2024
    
    // Konversi string ke integer
    tahunLahir, _ := strconv.Atoi(tahunLahirString)
    
    // Hitung umur
    umur := tahunSekarang - tahunLahir
    
    fmt.Println("Tahun lahir:", tahunLahir)
    fmt.Println("Umur:", umur, "tahun")
}
```

**Output:**
```
Tahun lahir: 2005
Umur: 19 tahun
```

---

### 🔤 Fungsi strconv Lainnya yang Berguna

#### 1. `strconv.ParseFloat()` - String ke Float

Mengubah string menjadi float (bilangan desimal).

```go
package main

import (
    "fmt"
    "strconv"
)

func main() {
    var ipkString string = "3.75"
    
    // Konversi string ke float64
    ipk, _ := strconv.ParseFloat(ipkString, 64)
    
    fmt.Println("IPK:", ipk)
    fmt.Printf("Tipe data: %T\n", ipk)
}
```

**Output:**
```
IPK: 3.75
Tipe data: float64
```

**Penjelasan:**
- Parameter `64` menunjukkan kita ingin hasilnya bertipe `float64`
- Bisa juga pakai `32` untuk `float32`

---

#### 2. `strconv.FormatFloat()` - Float ke String

Mengubah float menjadi string dengan format tertentu.

```go
package main

import (
    "fmt"
    "strconv"
)

func main() {
    var nilai float64 = 87.6789
    
    // Konversi float ke string dengan 2 angka di belakang koma
    nilaiString := strconv.FormatFloat(nilai, 'f', 2, 64)
    
    fmt.Println("Nilai dalam string:", nilaiString)
}
```

**Output:**
```
Nilai dalam string: 87.68
```

**Penjelasan parameter:**
- `'f'` = format fixed-point (desimal biasa)
- `2` = jumlah angka di belakang koma
- `64` = presisi (dari float64)

---

#### 3. `strconv.ParseBool()` - String ke Boolean

Mengubah string menjadi boolean (true/false).

```go
package main

import (
    "fmt"
    "strconv"
)

func main() {
    var statusString string = "true"
    
    // Konversi string ke boolean
    status, _ := strconv.ParseBool(statusString)
    
    fmt.Println("Status:", status)
    fmt.Printf("Tipe data: %T\n", status)
}
```

**Output:**
```
Status: true
Tipe data: bool
```

**String yang valid untuk ParseBool:**
- **true**: "true", "1", "t", "T", "TRUE", "True"
- **false**: "false", "0", "f", "F", "FALSE", "False"

---

#### 4. `strconv.FormatBool()` - Boolean ke String

Mengubah boolean menjadi string.

```go
package main

import (
    "fmt"
    "strconv"
)

func main() {
    var lulus bool = true
    
    // Konversi boolean ke string
    lulusString := strconv.FormatBool(lulus)
    
    pesan := "Status kelulusan: " + lulusString
    fmt.Println(pesan)
}
```

**Output:**
```
Status kelulusan: true
```

---

### 📊 Tabel Ringkasan Fungsi strconv

| Fungsi | Dari | Ke | Contoh Penggunaan |
|--------|------|-----|-------------------|
| `Atoi()` | String | Int | `nilai, _ := strconv.Atoi("123")` |
| `Itoa()` | Int | String | `teks := strconv.Itoa(456)` |
| `ParseFloat()` | String | Float | `angka, _ := strconv.ParseFloat("3.14", 64)` |
| `FormatFloat()` | Float | String | `teks := strconv.FormatFloat(3.14, 'f', 2, 64)` |
| `ParseBool()` | String | Bool | `status, _ := strconv.ParseBool("true")` |
| `FormatBool()` | Bool | String | `teks := strconv.FormatBool(true)` |

---

### ⚠️ Common Mistakes & Best Practices

#### ❌ Kesalahan Umum

1. **Lupa casting saat pembagian**
```go
var a int = 7
var b int = 2
var hasil float64 = a / b  // ❌ Hasil tetap 3, bukan 3.5!
// Yang benar:
var hasil float64 = float64(a) / float64(b)  // ✅ Hasil 3.5
```

2. **Tidak menggunakan strconv untuk konversi string-integer**
```go
var angkaString string = "123"
// var angka int = int(angkaString)  // ❌ SALAH! Tidak bisa!
var angka, _ = strconv.Atoi(angkaString)  // ✅ BENAR!
```

3. **Casting yang menyebabkan data loss**
```go
var nilai float64 = 99.9
var nilaiInt int = int(nilai)  // nilaiInt = 99 (hilang 0.9)
fmt.Println(nilaiInt)  // Output: 99
```

---

#### ✅ Best Practices

1. **Cast sebelum operasi pembagian untuk hasil float**
```go
hasil := float64(a) / float64(b)  // Benar
```

2. **Gunakan tipe data yang sesuai dengan kebutuhan**
```go
// Untuk bilangan besar
var populasi int64 = 7800000000

// Untuk desimal
var ipk float64 = 3.75

// Untuk teks
var nama string = "Budi"
```

3. **Perhatikan urutan operasi saat casting**
```go
// ❌ Salah
var hasil float64 = (a / b) * 100  // Pembagian integer dulu

// ✅ Benar
var hasil float64 = (float64(a) / float64(b)) * 100  // Cast dulu
```

---

## 3.3 Package Math - Operasi Matematika

Package `math` menyediakan berbagai fungsi matematika yang berguna untuk perhitungan. Package ini sudah built-in di Go, jadi kita tinggal import saja.

### 📐 Fungsi-fungsi Dasar Math

#### Import Package Math
```go
import "math"
```

---

#### 1. `math.Sqrt()` - Akar Kuadrat

Menghitung akar kuadrat dari sebuah bilangan.

```go
package main

import (
    "fmt"
    "math"
)

func main() {
    var angka float64 = 16
    
    hasil := math.Sqrt(angka)
    
    fmt.Println("Akar kuadrat dari", angka, "adalah", hasil)
}
```

**Output:**
```
Akar kuadrat dari 16 adalah 4
```

---

#### 2. `math.Pow()` - Pangkat

Menghitung hasil pemangkatan (basis dipangkatkan eksponen).

```go
package main

import (
    "fmt"
    "math"
)

func main() {
    var basis float64 = 2
    var eksponen float64 = 3
    
    hasil := math.Pow(basis, eksponen)
    
    fmt.Printf("%.0f pangkat %.0f = %.0f\n", basis, eksponen, hasil)
}
```

**Output:**
```
2 pangkat 3 = 8
```

---

#### 3. `math.Abs()` - Nilai Mutlak

Menghitung nilai absolut (nilai mutlak) dari sebuah bilangan.

```go
package main

import (
    "fmt"
    "math"
)

func main() {
    var negatif float64 = -15.5
    var positif float64 = 20.3
    
    hasilNegatif := math.Abs(negatif)
    hasilPositif := math.Abs(positif)
    
    fmt.Println("Nilai mutlak dari", negatif, "adalah", hasilNegatif)
    fmt.Println("Nilai mutlak dari", positif, "adalah", hasilPositif)
}
```

**Output:**
```
Nilai mutlak dari -15.5 adalah 15.5
Nilai mutlak dari 20.3 adalah 20.3
```

---

#### 4. `math.Round()` - Pembulatan

Membulatkan bilangan ke nilai integer terdekat.

```go
package main

import (
    "fmt"
    "math"
)

func main() {
    var angka1 float64 = 7.4
    var angka2 float64 = 7.6
    
    hasil1 := math.Round(angka1)
    hasil2 := math.Round(angka2)
    
    fmt.Println(angka1, "dibulatkan menjadi", hasil1)
    fmt.Println(angka2, "dibulatkan menjadi", hasil2)
}
```

**Output:**
```
7.4 dibulatkan menjadi 7
7.6 dibulatkan menjadi 8
```

---

#### 5. `math.Floor()` - Pembulatan ke Bawah

Membulatkan bilangan ke bawah (ke integer terkecil).

```go
package main

import (
    "fmt"
    "math"
)

func main() {
    var angka float64 = 7.9
    
    hasil := math.Floor(angka)
    
    fmt.Println(angka, "dibulatkan ke bawah menjadi", hasil)
}
```

**Output:**
```
7.9 dibulatkan ke bawah menjadi 7
```

---

#### 6. `math.Ceil()` - Pembulatan ke Atas

Membulatkan bilangan ke atas (ke integer terbesar).

```go
package main

import (
    "fmt"
    "math"
)

func main() {
    var angka float64 = 7.1
    
    hasil := math.Ceil(angka)
    
    fmt.Println(angka, "dibulatkan ke atas menjadi", hasil)
}
```

**Output:**
```
7.1 dibulatkan ke atas menjadi 8
```

---

#### 7. `math.Max()` dan `math.Min()` - Nilai Maksimum dan Minimum

Mencari nilai terbesar atau terkecil dari dua bilangan.

```go
package main

import (
    "fmt"
    "math"
)

func main() {
    var a float64 = 15.5
    var b float64 = 20.3
    
    maksimum := math.Max(a, b)
    minimum := math.Min(a, b)
    
    fmt.Println("Nilai maksimum:", maksimum)
    fmt.Println("Nilai minimum:", minimum)
}
```

**Output:**
```
Nilai maksimum: 20.3
Nilai minimum: 15.5
```

---


### 📊 Tabel Ringkasan Fungsi Math

| Fungsi | Kegunaan | Contoh | Hasil |
|--------|----------|--------|-------|
| `math.Sqrt(x)` | Akar kuadrat | `math.Sqrt(25)` | `5` |
| `math.Pow(x, y)` | x pangkat y | `math.Pow(2, 3)` | `8` |
| `math.Abs(x)` | Nilai mutlak | `math.Abs(-10)` | `10` |
| `math.Round(x)` | Pembulatan terdekat | `math.Round(7.6)` | `8` |
| `math.Floor(x)` | Pembulatan ke bawah | `math.Floor(7.9)` | `7` |
| `math.Ceil(x)` | Pembulatan ke atas | `math.Ceil(7.1)` | `8` |
| `math.Max(x, y)` | Nilai maksimum | `math.Max(10, 20)` | `20` |
| `math.Min(x, y)` | Nilai minimum | `math.Min(10, 20)` | `10` |

---

## 3.4 Package Time - Waktu dan Delay

Package `time` digunakan untuk bekerja dengan waktu, tanggal, dan membuat delay (jeda) dalam program.

### ⏰ Fungsi-fungsi Dasar Time

#### Import Package Time
```go
import "time"
```

---

### 1. `time.Sleep()` - Membuat Jeda/Delay

Fungsi `time.Sleep()` digunakan untuk membuat program **berhenti sejenak** (delay) sebelum melanjutkan ke instruksi berikutnya.

#### Syntax Dasar
```go
time.Sleep(durasi)
```

**Unit waktu yang tersedia:**
- `time.Second` - detik
- `time.Millisecond` - milidetik (1/1000 detik)
- `time.Minute` - menit
- `time.Hour` - jam

---

#### Contoh: Delay dalam Detik

```go
package main

import (
    "fmt"
    "time"
)

func main() {
    fmt.Println("Mulai program")
    
    // Jeda 2 detik
    time.Sleep(2 * time.Second)
    
    fmt.Println("Sudah lewat 2 detik")
}
```

**Output:**
```
Mulai program
(jeda 2 detik)
Sudah lewat 2 detik
```

---

#### Contoh: Delay dalam Milidetik

```go
package main

import (
    "fmt"
    "time"
)

func main() {
    fmt.Println("Detik ke-1")
    time.Sleep(500 * time.Millisecond)
    
    fmt.Println("Detik ke-1.5")
    time.Sleep(500 * time.Millisecond)
    
    fmt.Println("Detik ke-2")
}
```

**Output:**
```
Detik ke-1
(jeda 0.5 detik)
Detik ke-1.5
(jeda 0.5 detik)
Detik ke-2
```

---


### 2. `time.Now()` - Mendapatkan Waktu Sekarang

Fungsi `time.Now()` mengembalikan waktu saat ini.

```go
package main

import (
    "fmt"
    "time"
)

func main() {
    sekarang := time.Now()
    
    fmt.Println("Waktu sekarang:", sekarang)
}
```

**Output:**
```
Waktu sekarang: 2024-10-02 15:30:45.123456789 +0700 WIB
```

---

### 3. Mengambil Komponen Waktu

Kita bisa mengambil bagian-bagian tertentu dari waktu seperti tahun, bulan, hari, dll.

```go
package main

import (
    "fmt"
    "time"
)

func main() {
    sekarang := time.Now()
    
    tahun := sekarang.Year()
    bulan := sekarang.Month()
    tanggal := sekarang.Day()
    jam := sekarang.Hour()
    menit := sekarang.Minute()
    detik := sekarang.Second()
    
    fmt.Println("Tahun:", tahun)
    fmt.Println("Bulan:", bulan)
    fmt.Println("Tanggal:", tanggal)
    fmt.Println("Jam:", jam)
    fmt.Println("Menit:", menit)
    fmt.Println("Detik:", detik)
}
```

**Output:**
```
Tahun: 2024
Bulan: October
Tanggal: 2
Jam: 15
Menit: 30
Detik: 45
```

---

### 📊 Tabel Unit Waktu

| Unit | Penulisan | Nilai |
|------|-----------|-------|
| Nanosecond | `time.Nanosecond` | 1 ns |
| Microsecond | `time.Microsecond` | 1000 ns |
| Millisecond | `time.Millisecond` | 1000000 ns |
| Second | `time.Second` | 1 detik |
| Minute | `time.Minute` | 60 detik |
| Hour | `time.Hour` | 60 menit |

---

### 💡 Kapan Menggunakan time.Sleep()?

**Gunakan time.Sleep() untuk:**
1. **Simulasi proses** - Membuat program terlihat seperti sedang memproses sesuatu
2. **Animasi teks** - Membuat efek typing atau countdown
3. **Rate limiting** - Membatasi kecepatan eksekusi program
4. **Testing** - Menunggu proses eksternal selesai

---

## 3.5 Struct - Tipe Data Kompleks

### 📦 Apa itu Struct?

**Struct** adalah tipe data yang memungkinkan kita mengelompokkan beberapa data dengan tipe yang berbeda-beda menjadi satu kesatuan. Struct seperti "wadah" yang bisa menampung berbagai jenis data.

**Analogi sederhana:**
- Bayangkan struct seperti **formulir data mahasiswa**
- Formulir tersebut punya kolom: Nama (string), NIM (int), IPK (float64), dll
- Semua data ini berbeda tipe, tapi tergabung dalam satu formulir

---

### 🔨 Membuat Struct

#### Syntax Dasar
```go
type NamaStruct struct {
    field1 tipeData1
    field2 tipeData2
    field3 tipeData3
}
```

---

### 📝 Contoh 1: Struct Mahasiswa

#### Mendefinisikan Struct
```go
package main

import "fmt"

// Definisi struct Mahasiswa
type Mahasiswa struct {
    Nama  string
    NIM   int
    IPK   float64
    Aktif bool
}

func main() {
    // Membuat variabel dengan tipe Mahasiswa
    var mhs1 Mahasiswa
    
    // Mengisi data
    mhs1.Nama = "Budi Santoso"
    mhs1.NIM = 113071049
    mhs1.IPK = 3.75
    mhs1.Aktif = true
    
    // Menampilkan data
    fmt.Println("=== DATA MAHASISWA ===")
    fmt.Println("Nama:", mhs1.Nama)
    fmt.Println("NIM:", mhs1.NIM)
    fmt.Println("IPK:", mhs1.IPK)
    fmt.Println("Status Aktif:", mhs1.Aktif)
}
```

**Output:**
```
=== DATA MAHASISWA ===
Nama: Budi Santoso
NIM: 113071049
IPK: 3.75
Status Aktif: true
```

**Penjelasan:**
- `type Mahasiswa struct` = mendefinisikan struct baru bernama Mahasiswa
- `Nama string` = field Nama dengan tipe string
- `mhs1.Nama` = mengakses field Nama dari variabel mhs1
- Setiap field diakses dengan titik (`.`)

---

### 📝 Contoh 1: Inisialisasi Langsung

Kita bisa langsung mengisi nilai saat membuat struct:

```go
package main

import "fmt"

type Buku struct {
    Judul     string
    Penulis   string
    Halaman   int
    Harga     float64
}

func main() {
    // Cara 1: Inisialisasi dengan urutan field
    buku1 := Buku{"Pemrograman Go", "John Doe", 350, 125000}
    
    // Cara 2: Inisialisasi dengan nama field
    buku2 := Buku{
        Judul:   "Algoritma Dasar",
        Penulis: "Jane Smith",
        Halaman: 280,
        Harga:   95000,
    }
    
    fmt.Println("=== BUKU 1 ===")
    fmt.Println("Judul:", buku1.Judul)
    fmt.Println("Penulis:", buku1.Penulis)
    fmt.Println("Halaman:", buku1.Halaman)
    fmt.Println("Harga: Rp", buku1.Harga)
    
    fmt.Println("\n=== BUKU 2 ===")
    fmt.Println("Judul:", buku2.Judul)
    fmt.Println("Penulis:", buku2.Penulis)
    fmt.Println("Halaman:", buku2.Halaman)
    fmt.Println("Harga: Rp", buku2.Harga)
}
```

**Output:**
```
=== BUKU 1 ===
Judul: Pemrograman Go
Penulis: John Doe
Halaman: 350
Harga: Rp 125000

=== BUKU 2 ===
Judul: Algoritma Dasar
Penulis: Jane Smith
Halaman: 280
Harga: Rp 95000
```

---

---

### 🎯 Keuntungan Menggunakan Struct

1. **Organisasi Data Lebih Baik**
   - Data yang berkaitan dikumpulkan dalam satu tempat
   - Lebih mudah dikelola dan dipahami

2. **Kode Lebih Rapi**
   - Tidak perlu banyak variabel terpisah
   - Struktur data lebih jelas

3. **Mudah Diperluas**
   - Bisa menambah field baru tanpa mengubah kode lama
   - Fleksibel untuk pengembangan

---

### 📊 Perbandingan: Tanpa Struct vs Dengan Struct

**❌ Tanpa Struct (Ribet):**
```go
var nama1 string = "Budi"
var nim1 int = 12345
var ipk1 float64 = 3.75

var nama2 string = "Ani"
var nim2 int = 12346
var ipk2 float64 = 3.85

var nama3 string = "Citra"
var nim3 int = 12347
var ipk3 float64 = 3.90
```

**✅ Dengan Struct (Rapi):**
```go
type Mahasiswa struct {
    Nama string
    NIM  int
    IPK  float64
}

mhs1 := Mahasiswa{"Budi", 12345, 3.75}
mhs2 := Mahasiswa{"Ani", 12346, 3.85}
mhs3 := Mahasiswa{"Citra", 12347, 3.90}
```

---

### ⚠️ Hal Penting tentang Struct

1. **Nama Struct huruf besar pertama** - Agar bisa diakses dari package lain
2. **Nama Field huruf besar pertama** - Agar bisa diakses dari package lain
3. **Akses field dengan titik** - `namaStruct.namaField`
4. **Nilai default** - Field yang tidak diisi akan punya nilai default (0, "", false)

**Contoh nilai default:**
```go
var mhs Mahasiswa
fmt.Println(mhs.Nama)  // Output: "" (string kosong)
fmt.Println(mhs.NIM)   // Output: 0
fmt.Println(mhs.IPK)   // Output: 0
```
---

## 📚 Referensi
- [Go Documentation - Operators](https://go.dev/ref/spec#Operators)
- [Package strconv](https://pkg.go.dev/strconv)
- [Go Type Conversions](https://go.dev/ref/spec#Conversions)

---

**Happy Coding! 🚀**
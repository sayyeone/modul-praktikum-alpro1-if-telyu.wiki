# MODUL 2: INPUT/OUTPUT, TIPE DATA & VARIABEL
## Praktikum Algoritma dan Pemrograman 1 - Bahasa Go

---

## 2.1 Input dan Output (I/O) - Konsep dan Implementasi

### Apa itu Input dan Output?

Dalam dunia pemrograman, **Input** dan **Output** (atau sering disingkat I/O) adalah dua konsep fundamental yang memungkinkan program kita berinteraksi dengan pengguna. Bayangkan program seperti sebuah mesin: ia memerlukan bahan baku (input) untuk diproses dan menghasilkan produk jadi (output).

**Input** adalah proses dimana program kita "membaca" atau "menerima" data dari pengguna. Data ini bisa berupa angka, teks, atau informasi lainnya yang diketik melalui keyboard. Setelah data diterima, program akan menyimpannya dalam suatu wadah yang disebut **variabel**.

**Output** adalah kebalikannya - program "menampilkan" atau "mengeluarkan" hasil pengolahan data ke layar monitor sehingga pengguna dapat melihat hasilnya.

### 2.1.1 Input - Membaca Data dari Pengguna

Ketika kita ingin program meminta data dari pengguna, kita perlu menggunakan instruksi input. Di bahasa Go, ada beberapa cara untuk melakukan ini, namun yang paling mudah dipahami adalah menggunakan `fmt.Scan()`.

#### Mengapa Menggunakan & (Ampersand) pada Input?

Sebelum kita lihat contoh kode, penting untuk memahami mengapa kita selalu menulis `&` di depan nama variabel saat menggunakan input. 

Simbol `&` artinya "alamat dari". Ketika kita menulis `fmt.Scan(&nama)`, kita memberitahu program: "Masukkan data yang diketik pengguna ke alamat memori dimana variabel `nama` disimpan."

Ini seperti memberikan alamat rumah kepada tukang pos - tanpa alamat yang jelas, surat tidak akan sampai ke tempat yang benar.

#### Berbagai Cara Input di Go:

```go
package main

import "fmt"

func main() {
    var nama string
    var umur int
    
    // Cara 1: fmt.Scan() - Paling sederhana dan direkomendasikan
    fmt.Print("Siapa nama Anda? ")
    fmt.Scan(&nama)  // Membaca satu kata (berhenti di spasi)
    
    fmt.Print("Berapa umur Anda? ")
    fmt.Scan(&umur)
    
    fmt.Printf("Halo %s, umur Anda %d tahun\n", nama, umur)
}
```

**Penjelasan kode di atas:**
1. `var nama string` - Kita membuat variabel bernama `nama` yang dapat menyimpan teks
2. `var umur int` - Kita membuat variabel bernama `umur` yang dapat menyimpan bilangan bulat
3. `fmt.Print()` - Menampilkan pertanyaan ke layar tanpa pindah baris
4. `fmt.Scan(&nama)` - Membaca input dari keyboard dan menyimpannya di variabel `nama`
5. `fmt.Printf()` - Menampilkan hasil dengan format tertentu

#### Contoh Input dengan Multiple Data:

```go
package main

import "fmt"

func main() {
    var firstName, lastName string

    fmt.Print("Masukkan nama depan dan nama belakang (pisahkan dengan spasi): ")
    fmt.Scan(&firstName, &lastName) // Membaca dua input string sekaligus

    fullName := firstName + " " + lastName
    fmt.Println("Halo,", fullName)
}

```

### 2.1.2 Output - Menampilkan Data ke Layar

Output adalah cara program kita "berbicara" kepada pengguna. Ada beberapa cara untuk menampilkan data di Go, masing-masing dengan karakteristik yang berbeda.

#### fmt.Print() vs fmt.Println() vs fmt.Printf()

Mari kita pahami perbedaan ketiga fungsi ini dengan contoh:

```go
package main

import "fmt"

func main() {
    nama := "Disty"
    nilai := 87.5
    
    // 1. fmt.Print() - Tidak ada spasi otomatis, tidak ada enter
    fmt.Print("Nama:")
    fmt.Print(nama)
    fmt.Print("Nilai:")
    fmt.Print(nilai)
    // Output: Nama: Disty Nilai:87.5
    
    fmt.Println() // Untuk pindah baris
    
    // 2. fmt.Println() - Ada spasi otomatis, ada enter di akhir
    fmt.Println("Nama:", nama, "Nilai:", nilai)
    // Output: Nama: Disty Nilai: 87.5 (lalu enter)
    
    // 3. fmt.Printf() - Dengan format khusus
    fmt.Printf("Nama: %s, Nilai: %.1f\n", nama, nilai)
    // Output: Nama: Disty, Nilai: 87.5 (lalu enter)
}
```

#### Memahami Format Specifier di Printf

`Printf` menggunakan simbol-simbol khusus untuk menentukan bagaimana data ditampilkan:

- `%s` untuk string (teks)
- `%d` untuk integer (bilangan bulat)
- `%f` untuk float (bilangan desimal)
- `%.1f` untuk float dengan 1 angka di belakang koma
- `%.2f` untuk float dengan 2 angka di belakang koma
- `%c` untuk character (karakter tunggal)
- `%t` untuk boolean (true/false)
- `%v` untuk nilai apapun (otomatis mendeteksi tipe)

---

## 2.2 Tipe Data dan Variabel - Fondasi Penyimpanan Data

### Apa itu Variabel?

Variabel adalah seperti **kotak penyimpanan** di dalam memori komputer. Setiap kotak memiliki:
1. **Nama** - untuk mengidentifikasi kotak tersebut
2. **Tipe** - menentukan jenis data yang bisa disimpan
3. **Nilai** - data yang sebenarnya tersimpan di dalamnya
4. **Alamat** - lokasi kotak di dalam memori

### Aturan Penamaan Variabel

Sebelum membuat variabel, kita perlu memahami aturan penamaan yang berlaku:

**Yang BOLEH:**
- Dimulai dengan huruf (a-z, A-Z)
- Diikuti dengan huruf, angka, atau underscore (_)
- Menggunakan camelCase: `namaLengkap`, `nilaiMatkul`
- Menggunakan snake_case: `nama_lengkap`, `nilai_matkul`

**Yang TIDAK BOLEH:**
- Dimulai dengan angka: `1nama` ❌
- Menggunakan spasi: `nama siswa` ❌
- Menggunakan karakter khusus: `nama-siswa`, `nilai@mahasiswa` ❌
- Menggunakan keyword Go: `var`, `func`, `if` ❌

```go
// Contoh nama variabel yang BENAR
var namaMahasiswa string        // camelCase
var nama_mahasiswa string       // snake_case
var nilai1 int                  // dengan angka di akhir
var dataKe2 string             // kombinasi
var isValid bool               // boolean biasa diawali 'is'

// Contoh nama variabel yang SALAH
// var 1nama string            // ❌ dimulai angka
// var nama mahasiswa string   // ❌ ada spasi
// var if string               // ❌ menggunakan keyword
```

### 2.2.1 Tipe Data dalam Go

Go adalah bahasa pemrograman dengan **strong typing**, artinya setiap variabel harus memiliki tipe data yang jelas dan tidak bisa dicampur sembarangan.

#### Tipe Data Numerik - Untuk Angka

**Integer (Bilangan Bulat):**
Integer adalah bilangan bulat tanpa koma, baik positif, negatif, maupun nol.

```go
package main

import "fmt"

func main() {
    // Integer dengan ukuran berbeda
    var angkaKecil int8 = 100        // -128 sampai 127
    var angkaSedang int32 = 1000000  // sekitar -2 miliar sampai 2 miliar
    var angkaBesar int64 = 1000000000000  // sangat besar
    var angkaOtomatis int = 42       // ukuran menyesuaikan sistem (32/64 bit)
    
    fmt.Printf("int8: %d\n", angkaKecil)
    fmt.Printf("int32: %d\n", angkaSedang)
    fmt.Printf("int64: %d\n", angkaBesar)
    fmt.Printf("int: %d\n", angkaOtomatis)
    
    // Unsigned integer (hanya bilangan positif)
    var angkaPositif uint8 = 255     // 0 sampai 255
    fmt.Printf("uint8: %d\n", angkaPositif)
}
```

**Float (Bilangan Desimal):**
Float adalah bilangan yang memiliki koma atau pecahan.

```go
package main

import "fmt"

func main() {
    var tinggi float32 = 165.7      // Presisi rendah, hemat memori
    var berat float64 = 55.75       // Presisi tinggi, lebih akurat
    
    // Operasi matematika
    bmi := berat / ((tinggi/100) * (tinggi/100))
    
    fmt.Printf("Tinggi: %.1f cm\n", tinggi)
    fmt.Printf("Berat: %.2f kg\n", berat)
    fmt.Printf("BMI: %.2f\n", float64(bmi)) // perlu konversi tipe
}
```

#### Tipe Data Boolean - Untuk Logika

Boolean hanya memiliki dua nilai: `true` (benar) atau `false` (salah). Sangat berguna untuk kondisi dan keputusan.

```go
package main

import "fmt"

func main() {
    // Variabel boolean sederhana
    punyaKTP := true
    lulusSMA := true

    // Operasi logika sederhana
    bisaDaftar := punyaKTP && lulusSMA // AND: harus keduanya true

    // Output
    fmt.Printf("Punya KTP: %t\n", punyaKTP)
    fmt.Printf("Lulus SMA: %t\n", lulusSMA)
    fmt.Printf("Bisa daftar kuliah: %t\n", bisaDaftar)
}

```

#### Tipe Data String - Untuk Teks

String adalah kumpulan karakter yang membentuk teks. Di Go, string ditulis dengan tanda petik ganda.

```go
package main

import "fmt"

func main() {
    var namaDepan string = "Adisty"
    var namaBelakang string = "Fatika"
    var namaLengkap string = namaDepan + " " + namaBelakang  // Konkatenasi
    
    fmt.Printf("Nama lengkap: %s\n", namaLengkap)
}
```

#### Tipe Data Character - Untuk Karakter Tunggal

Character adalah satu karakter tunggal, seperti 'A', '1', atau '@'. Di Go ada dua jenis:
- `byte` untuk karakter ASCII (0-255)
- `rune` untuk karakter Unicode

### Tabel ASCII
![](https://github.com/sayyeone/modul-praktikum-alpro1-if-telyu/blob/main/wiki_images/ASCII-Table.png)

```go
package main

import "fmt"

func main() {
    var hurufA byte = 'A'           // Karakter ASCII
    var angka0 byte = '0'           // Karakter angka (bukan bilangan!)
    var simbol rune = '@'           // Karakter Unicode
    
    fmt.Printf("Huruf A: %c (ASCII: %d)\n", hurufA, hurufA)
    fmt.Printf("Angka 0: %c (ASCII: %d)\n", angka0, angka0)
    fmt.Printf("Simbol @: %c (Unicode: %d)\n", simbol, simbol)
    
    // Konversi ASCII ke angka
    angkaSebenarnya := angka0 - '0'  // '0' = 48, jadi '5' - '0' = 5
    fmt.Printf("Karakter '0' sebagai angka: %d\n", angkaSebenarnya)
}
```

### 2.2.2 Deklarasi dan Inisialisasi Variabel

Ada beberapa cara untuk membuat variabel di Go. Mari kita pelajari satu per satu:

#### Cara 1: Deklarasi dengan var (Nilai Default)

```go
package main

import "fmt"

func main() {
    // Deklarasi tanpa inisialisasi - mendapat nilai default
    var nama string      // default: "" (string kosong)
    var umur int         // default: 0
    
    fmt.Printf("Nama: '%s'\n", nama)        // '' (kosong)
    fmt.Printf("Umur: %d\n", umur)          // 0
    
    // Kemudian baru diisi nilai
    nama = "Disty"
    umur = 19
    
    fmt.Println("\nSetelah diisi:")
    fmt.Printf("Nama: '%s'\n", nama)
    fmt.Printf("Umur: %d\n", umur)
}
```

#### Cara 2: Deklarasi dengan Inisialisasi Langsung

```go
package main

import "fmt"

func main() {
    // Langsung diisi nilai saat deklarasi
    var nama string = "Disty"
    var umur int = 19
    
    fmt.Printf("Nama: %s\n", nama)
    fmt.Printf("Umur: %d\n", umur)
}
```

#### Cara 3: Short Declaration (:=)

```go
package main

import "fmt"

func main() {
    // Cara paling singkat - tipe data otomatis terdeteksi
    nama := "Disty"          // otomatis string
    
    fmt.Printf("Nama: %s (tipe: %T)\n", nama, nama)
}
```

#### Deklarasi Multiple Variabel

```go
package main

import "fmt"

func main() {
    // Satu blok variabel dengan tipe sama
    var panjang, lebar float64 = 10.0, 5.0

    // Blok variabel berbeda tipe
    var (
        toko   string  = "Toko ABC"
        jumlah int     = 50
        harga  float64 = 20000.0
    )

    // Short declaration
    warna, ukuran := "Merah", "L"

    // Operasi sederhana
    luas := panjang * lebar

    // Output
    fmt.Printf("Toko: %s\n", toko)
    fmt.Printf("Luas kotak: %.1f\n", luas)
    fmt.Printf("Produk: %s, ukuran %s, stok %d, harga %.2f\n", warna, ukuran, jumlah, harga)
}
```

---

## 2.3 Operasi Dasar - Manipulasi Data

### 2.3.1 Operator Aritmatika - Operasi Matematika

Operator aritmatika digunakan untuk melakukan perhitungan matematika pada angka.

```go
package main

import "fmt"

func main() {
    var a, b int = 15, 4
    
    fmt.Println("=== Operasi dengan INTEGER ===")
    fmt.Printf("a = %d, b = %d\n", a, b)
    fmt.Printf("a + b = %d\n", a + b)  // Penjumlahan: 19
    fmt.Printf("a - b = %d\n", a - b)  // Pengurangan: 11
    fmt.Printf("a * b = %d\n", a * b)  // Perkalian: 60
    fmt.Printf("a / b = %d\n", a / b)  // Pembagian integer: 3 (bukan 3.75!)
    fmt.Printf("a %% b = %d\n", a % b) // Modulo (sisa bagi): 3
}
```

**Penting untuk Diingat:**
- Pembagian integer akan menghasilkan integer (dibulatkan ke bawah)
- Modulo (%) hanya bisa digunakan untuk integer
- Untuk hasil pembagian yang akurat, gunakan float

### 2.3.2 Operator Assignment - Mengubah Nilai Variabel

Operator assignment digunakan untuk mengubah atau memberikan nilai baru ke variabel.

```go
package main

import "fmt"

func main() {
    var skor int = 50
    var uang float64 = 100000.0
    var nama string = "Budi"
    
    fmt.Printf("Skor awal: %d\n", skor)
    fmt.Printf("Uang awal: %.0f\n", uang)
    fmt.Printf("Nama awal: %s\n", nama)
    
    // Assignment biasa
    skor = 75
    fmt.Printf("Skor setelah diubah: %d\n", skor)
    
    // Compound assignment - cara singkat untuk operasi
    skor += 10      // sama dengan: skor = skor + 10
    fmt.Printf("Skor setelah +10: %d\n", skor)
    
    skor *= 2       // sama dengan: skor = skor * 2
    fmt.Printf("Skor setelah *2: %d\n", skor)
    
    // Increment dan Decrement
    skor++          // sama dengan: skor = skor + 1
    fmt.Printf("Skor setelah ++: %d\n", skor)
    
    skor--          // sama dengan: skor = skor - 1
    fmt.Printf("Skor setelah --: %d\n", skor)
}
```

### 2.3.3 Operator Perbandingan - Membandingkan Nilai

Operator perbandingan menghasilkan nilai boolean (true/false) dan sangat berguna untuk membuat keputusan.

![](https://github.com/sayyeone/modul-praktikum-alpro1-if-telyu/blob/main/wiki_images/operator.png)

```go
package main

import "fmt"

func main() {
    x := 15
    y := 20

    fmt.Println("x =", x, "y =", y)
    fmt.Println("x == y ?", x == y)  // Apakah x sama dengan y?
    fmt.Println("x != y ?", x != y)  // Apakah x tidak sama dengan y?
    fmt.Println("x < y ?", x < y)    // Apakah x lebih kecil dari y?
    fmt.Println("x > y ?", x > y)    // Apakah x lebih besar dari y?
}

```

### 2.3.4 Operator Logika - Menggabungkan Kondisi

Operator logika digunakan untuk menggabungkan beberapa kondisi boolean.

```go
package main

import "fmt"

func main() {
    umur := 16
    punyaTiket := true

    // Operasi logika sederhana
    bolehMasuk := umur >= 17 && punyaTiket // AND: harus cukup umur dan punya tiket
    belumBoleh := !bolehMasuk              // NOT: kebalikan
    bolehDenganPendamping := umur < 17 || punyaTiket // OR: salah satu cukup

    // Output
    fmt.Println("Boleh masuk:", bolehMasuk)
    fmt.Println("Belum boleh masuk:", belumBoleh)
    fmt.Println("Boleh dengan pendamping:", bolehDenganPendamping)
}
```

---

## 2.4 Konstanta - Nilai yang Tidak Berubah

### Apa itu Konstanta?

Konstanta adalah variabel khusus yang nilainya **tidak bisa diubah** setelah didefinisikan. Konstanta berguna untuk menyimpan nilai-nilai yang tetap sepanjang program berjalan, seperti nilai π (pi), tarif pajak, atau konfigurasi aplikasi.

### Mengapa Menggunakan Konstanta?

1. **Keamanan**: Nilai tidak bisa diubah secara tidak sengaja
2. **Keterbacaan**: Nama konstanta lebih mudah dipahami daripada angka langsung
3. **Maintainability**: Jika perlu mengubah nilai, cukup ubah di satu tempat
4. **Performance**: Kompiler bisa mengoptimalkan konstanta

```go
package main

import "fmt"

func main() {
    // Konstanta
    const PI = 3.14

    // Variabel
    var jariJari float64 = 5.0

    // Perhitungan sederhana
    luas := PI * jariJari * jariJari

    // Output
    fmt.Printf("Jari-jari: %.1f\n", jariJari)
    fmt.Printf("Luas lingkaran: %.2f\n", luas)
}

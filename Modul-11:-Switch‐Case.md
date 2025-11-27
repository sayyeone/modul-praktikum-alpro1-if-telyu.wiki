# MODUL 11: SWITCH-CASE

## 11.1 Apa itu Switch-Case?

Switch-case adalah struktur kontrol percabangan yang digunakan untuk memilih salah satu dari beberapa blok kode untuk dieksekusi. Berbeda dengan if-else yang mengevaluasi kondisi boolean (benar atau salah), switch-case bekerja dengan membandingkan nilai dari sebuah ekspresi dengan beberapa nilai konstanta yang telah ditentukan.


### Kapan Menggunakan Switch-Case?

Switch-case sangat cocok digunakan ketika kita memiliki satu variabel yang akan dibandingkan dengan banyak nilai konstan yang berbeda. Misalnya:
- Memilih menu berdasarkan pilihan angka (1, 2, 3, dst)
- Menentukan nama hari berdasarkan nomor hari (1-7)
- Mengkonversi kode huruf menjadi nilai tertentu (A, B, C, D, E, F)
- Menentukan aksi berdasarkan operator matematika (+, -, *, /)

### Perbedaan Switch-Case dengan If-Else

Meskipun keduanya digunakan untuk percabangan, ada perbedaan mendasar antara switch-case dan if-else yang perlu kalian pahami.

**If-Else** mengevaluasi kondisi boolean dan bisa melakukan perbandingan yang kompleks. Contohnya, kita bisa menulis `if (nilai > 80 && kehadiran >= 75)` untuk mengecek dua kondisi sekaligus. If-else lebih fleksibel karena bisa menangani range nilai, operasi logika kompleks, dan kondisi yang melibatkan banyak variabel.

**Switch-Case** bekerja dengan mencocokkan nilai eksak. Switch-case lebih efisien dan kode lebih rapi ketika kita perlu membandingkan satu variabel dengan banyak nilai spesifik. Bayangkan jika kalian harus menulis 12 if-else untuk mengecek setiap bulan dalam setahun - kode akan terlihat panjang dan repetitif. Dengan switch-case, kode menjadi lebih terstruktur dan mudah dibaca.

### Struktur Dasar Switch-Case

Dalam bahasa Go, struktur switch-case ditulis sebagai berikut:

```go
switch ekspresi {
case nilai_1:
    // kode yang dieksekusi jika ekspresi == nilai_1
case nilai_2:
    // kode yang dieksekusi jika ekspresi == nilai_2
case nilai_3:
    // kode yang dieksekusi jika ekspresi == nilai_3
default:
    // kode yang dieksekusi jika tidak ada case yang cocok
}
```

**Komponen-komponen penting:**
- **Ekspresi**: nilai atau variabel yang akan diperiksa
- **Case**: nilai-nilai yang akan dibandingkan dengan ekspresi
- **Default**: pilihan cadangan jika tidak ada case yang cocok (opsional)

Satu hal yang unik dari Go dibandingkan bahasa lain seperti C atau Java adalah Go tidak memerlukan keyword `break` di setiap case. Di Go, setelah satu case dieksekusi, program otomatis keluar dari switch. Ini membuat kode lebih bersih dan menghindari bug yang sering terjadi karena lupa menulis break.

### Switch Tanpa Ekspresi (Switch Kondisional)

Go memiliki fitur menarik yaitu switch tanpa ekspresi. Ini memungkinkan kita menggunakan switch-case sebagai alternatif yang lebih rapi dari if-else if-else:

```go
switch {
case kondisi_1:
    // kode untuk kondisi_1
case kondisi_2:
    // kode untuk kondisi_2
default:
    // kode default
}
```

Bentuk ini sangat berguna ketika setiap case memiliki kondisi yang berbeda-beda, misalnya mengecek range nilai atau kombinasi beberapa kondisi.

---

## 11.2 Implementasi dalam Bahasa Go

Mari kita lihat beberapa contoh implementasi switch-case dalam berbagai kasus penggunaan.

### Contoh 1: Konversi Angka ke Nama Hari

```go
package main
import "fmt"

func main() {
    var hari int
    fmt.Print("Masukkan nomor hari (1-7): ")
    fmt.Scan(&hari)
    
    switch hari {
    case 1:
        fmt.Println("Senin")
    case 2:
        fmt.Println("Selasa")
    case 3:
        fmt.Println("Rabu")
    case 4:
        fmt.Println("Kamis")
    case 5:
        fmt.Println("Jumat")
    case 6:
        fmt.Println("Sabtu")
    case 7:
        fmt.Println("Minggu")
    default:
        fmt.Println("Nomor hari tidak valid!")
    }
}
```

### Contoh 2: Multiple Values dalam Satu Case

Go memungkinkan kita menggabungkan beberapa nilai dalam satu case menggunakan koma:

```go
package main
import "fmt"

func main() {
    var bulan int
    fmt.Print("Masukkan nomor bulan (1-12): ")
    fmt.Scan(&bulan)
    
    switch bulan {
    case 1, 3, 5, 7, 8, 10, 12:
        fmt.Println("Bulan ini memiliki 31 hari")
    case 4, 6, 9, 11:
        fmt.Println("Bulan ini memiliki 30 hari")
    case 2:
        fmt.Println("Bulan ini memiliki 28/29 hari")
    default:
        fmt.Println("Nomor bulan tidak valid!")
    }
}
```

### Contoh 3: Switch dengan Kondisi (Tanpa Ekspresi)

```go
package main
import "fmt"

func main() {
    var nilai int
    fmt.Print("Masukkan nilai (0-100): ")
    fmt.Scan(&nilai)
    
    switch {
    case nilai >= 85:
        fmt.Println("Grade: A")
    case nilai >= 70:
        fmt.Println("Grade: B")
    case nilai >= 60:
        fmt.Println("Grade: C")
    case nilai >= 50:
        fmt.Println("Grade: D")
    default:
        fmt.Println("Grade: E")
    }
}
```

---

## Apa itu Default Case?

`default` adalah case khusus yang akan dieksekusi ketika **tidak ada satupun case yang cocok** dengan nilai ekspresi switch. Bayangkan seperti "rencana cadangan" atau "pilihan terakhir" ketika semua opsi lain tidak memenuhi syarat.

## PENTING: Default TIDAK Selalu Wajib!

Banyak yang mengira `default` harus selalu ada di setiap switch-case. **Ini SALAH!** Default bersifat opsional dan penggunaannya tergantung pada kebutuhan program kalian.

---

## Kapan Default DIPERLUKAN?

Default **sangat penting** dalam situasi berikut:

### 1. Input dari User yang Tidak Terprediksi

Ketika menerima input dari user, kita tidak pernah tahu apa yang akan mereka masukkan. User bisa saja input angka di luar jangkauan, huruf salah, atau karakter aneh.

**Contoh DENGAN Default:**
```go
var pilihan int
fmt.Print("Pilih menu (1-3): ")
fmt.Scan(&pilihan)

switch pilihan {
case 1:
    fmt.Println("Menu Tambah Data")
case 2:
    fmt.Println("Menu Edit Data")
case 3:
    fmt.Println("Menu Hapus Data")
default:
    fmt.Println("Pilihan tidak valid! Silakan pilih 1-3")
}
```

**Output jika input salah:**
```
Pilih menu (1-3): 99
Pilihan tidak valid! Silakan pilih 1-3
```

**Bandingkan TANPA Default:**
```go
switch pilihan {
case 1:
    fmt.Println("Menu Tambah Data")
case 2:
    fmt.Println("Menu Edit Data")
case 3:
    fmt.Println("Menu Hapus Data")
// Tidak ada default
}
```

**Output jika input salah:**
```
Pilih menu (1-3): 99

```

**Masalah:** Program tidak memberikan feedback! User bingung kenapa tidak terjadi apa-apa.

### 2. Validasi Nilai/Data

Ketika ada kemungkinan nilai yang tidak valid atau di luar ekspektasi masuk ke switch.

**Contoh:**
```go
switch daya {
case 900, 1300, 2200:
    // hitung tarif listrik
default:
    fmt.Println("Daya listrik tidak valid!")
    return
}
```

### 3. Menangani Operator/Command

Ketika program menerima perintah atau operator dari user.

**Contoh:**
```go
switch operator {
case "+", "-", "*", "/":
    // lakukan operasi
default:
    fmt.Println("Operator tidak dikenal!")
}
```

---

## Kapan Default TIDAK DIPERLUKAN?

Ada beberapa situasi di mana default justru tidak diperlukan:

### 1. Semua Kemungkinan Sudah Tercakup

Jika variabel hanya punya sejumlah nilai yang terbatas dan semua sudah ditangani oleh case.

**Contoh: Boolean (hanya true/false)**
```go
var status bool = true

switch status {
case true:
    fmt.Println("Status: Aktif")
case false:
    fmt.Println("Status: Nonaktif")
// Tidak perlu default karena boolean HANYA punya 2 nilai
}
```

**Output:**
```
Status: Aktif
```

**Penjelasan:** Boolean hanya bisa `true` atau `false`. Tidak ada kemungkinan nilai ketiga, jadi default tidak diperlukan.

### 2. Sudah Ada Validasi Sebelumnya

Jika input sudah divalidasi sebelum masuk ke switch, default menjadi tidak perlu.

**Contoh:**
```go
var nilai int
fmt.Scan(&nilai)

// Validasi dulu
if nilai < 0 || nilai > 100 {
    fmt.Println("Nilai harus 0-100!")
    return
}

// Karena sudah divalidasi, semua nilai pasti 0-100
switch {
case nilai >= 85:
    fmt.Println("Grade: A")
case nilai >= 70:
    fmt.Println("Grade: B")
case nilai >= 60:
    fmt.Println("Grade: C")
case nilai >= 50:
    fmt.Println("Grade: D")
default:
    fmt.Println("Grade: E") // Ini tetap ok untuk nilai 0-49
}
```

### 3. Hanya Ingin Handle Kasus Tertentu

Kadang kita memang hanya ingin menangani kasus-kasus spesifik dan mengabaikan yang lain.

**Contoh:**
```go
switch bulan {
case 12, 1, 2:
    fmt.Println("Musim dingin")
case 6, 7, 8:
    fmt.Println("Musim panas")
// Tidak perlu default jika memang tidak ingin handle bulan lain
}
```

## 11.3 Contoh Soal dan Pembahasan

#### Soal 1: Kalkulator Sederhana

Buatlah program untuk melakukan operasi matematika dasar berdasarkan operator yang dimasukkan.

**Masukan:**
- Baris pertama: dua bilangan bulat (a dan b)
- Baris kedua: operator (+, -, *, /)

**Keluaran:**
- Hasil operasi matematika

**Contoh:**
```
Input:  10 5
        +
Output: Hasil: 15

Input:  20 4
        /
Output: Hasil: 5

Input:  7 0
        /
Output: Error: Pembagian dengan nol!
```

**Jawaban:**

```go
package main
import "fmt"

func main() {
    var a, b int
    var operator string
    
    fmt.Scan(&a, &b)
    fmt.Scan(&operator)
    
    switch operator {
    case "+":
        fmt.Println("Hasil:", a+b)
    case "-":
        fmt.Println("Hasil:", a-b)
    case "*":
        fmt.Println("Hasil:", a*b)
    case "/":
        if b != 0 {
            fmt.Println("Hasil:", a/b)
        } else {
            fmt.Println("Error: Pembagian dengan nol!")
        }
    default:
        fmt.Println("Operator tidak valid!")
    }
}
```

#### Soal 2: Cek Tipe Segitiga

Buatlah program untuk menentukan jenis segitiga berdasarkan panjang sisi-sisinya.

**Masukan:** Tiga bilangan bulat positif (sisi1, sisi2, sisi3)

**Keluaran:** Jenis segitiga (Sama Sisi, Sama Kaki, Sembarang, atau Bukan Segitiga)

**Contoh:**
```
Input:  5 5 5
Output: Segitiga Sama Sisi

Input:  5 5 3
Output: Segitiga Sama Kaki

Input:  3 4 5
Output: Segitiga Sembarang

Input:  1 2 5
Output: Bukan Segitiga
```

**Jawaban:**

```go
package main
import "fmt"

func main() {
    var s1, s2, s3 int
    fmt.Scan(&s1, &s2, &s3)
    
    // Cek apakah membentuk segitiga
    if s1+s2 <= s3 || s1+s3 <= s2 || s2+s3 <= s1 {
        fmt.Println("Bukan Segitiga")
        return
    }
    
    // Tentukan jenis segitiga
    switch {
    case s1 == s2 && s2 == s3:
        fmt.Println("Segitiga Sama Sisi")
    case s1 == s2 || s2 == s3 || s1 == s3:
        fmt.Println("Segitiga Sama Kaki")
    default:
        fmt.Println("Segitiga Sembarang")
    }
}
```


#### Soal 3: Konversi Nilai Angka ke Huruf dengan Predikat

Buatlah program untuk mengkonversi nilai numerik menjadi nilai huruf dan predikat kelulusan.

**Ketentuan:**
- 85-100: A (Sangat Memuaskan)
- 70-84: B (Memuaskan)
- 60-69: C (Cukup)
- 50-59: D (Kurang)
- 0-49: E (Sangat Kurang)

Jika nilai < 60, tambahkan keterangan "Tidak Lulus"

**Masukan:** Satu bilangan bulat (0-100)

**Keluaran:**
- Nilai huruf
- Predikat
- Status kelulusan (jika tidak lulus)

**Jawaban:**

```go
package main
import "fmt"

func main() {
    var nilai int
    fmt.Scan(&nilai)
    
    if nilai < 0 || nilai > 100 {
        fmt.Println("Nilai tidak valid! Harus 0-100")
        return
    }
    
    var huruf string
    var predikat string
    
    switch {
    case nilai >= 85:
        huruf = "A"
        predikat = "Sangat Memuaskan"
    case nilai >= 70:
        huruf = "B"
        predikat = "Memuaskan"
    case nilai >= 60:
        huruf = "C"
        predikat = "Cukup"
    case nilai >= 50:
        huruf = "D"
        predikat = "Kurang"
    default:
        huruf = "E"
        predikat = "Sangat Kurang"
    }
    
    fmt.Printf("Nilai: %s\n", huruf)
    fmt.Printf("Predikat: %s\n", predikat)
    
    if nilai < 60 {
        fmt.Println("Status: Tidak Lulus")
    } else {
        fmt.Println("Status: Lulus")
    }
}
```

## 11.4 Mini Quiz

### Soal: Sistem Perhitungan Ongkos Kirim Paket

Sebuah jasa ekspedisi menghitung ongkos kirim berdasarkan berat paket dan tujuan pengiriman. Buatlah program untuk menghitung total ongkos kirim yang harus dibayar oleh pengirim. Setiap tujuan memiliki tarif per kilogram yang berbeda dan ada biaya tambahan untuk paket yang beratnya melebihi batas tertentu.

Untuk tujuan Jakarta (kode JKT) tarif per kilogram adalah Rp 10.000. Untuk tujuan Bandung (kode BDG) tarif per kilogram adalah Rp 15.000. Untuk tujuan Surabaya (kode SBY) tarif per kilogram adalah Rp 20.000. Jika berat paket lebih dari 10 kg, maka untuk setiap kelebihan kilogram dikenakan biaya tambahan sebesar 50% dari tarif normal per kilogram untuk tujuan tersebut.

**Masukan** terdiri dari kode tujuan pengiriman dan berat paket dalam kilogram.

**Keluaran** berupa total ongkos kirim yang harus dibayar.

**Contoh masukan dan keluaran:**

| No | Masukan | Keluaran |
|----|---------|----------|
| 1  | JKT<br>8 | Ongkos Kirim: Rp 80000 |
| 2  | BDG<br>12 | Ongkos Kirim: Rp 195000 |
| 3  | SBY<br>15 | Ongkos Kirim: Rp 350000 |
| 4  | MLG<br>5 | Kode tujuan tidak valid |

# 📚 Modul 9: Struktur Kontrol Percabangan (If Statement)

## 9.1 Apa itu Percabangan?

Bayangkan kamu sedang berjalan di jalan dan menemukan persimpangan:
- **Jika** jalan kanan macet, **maka** ambil jalan kiri
- **Jika** hujan, **maka** bawa payung
- **Jika** nilai >= 75, **maka** kamu lulus

Dalam pemrograman, kita juga sering perlu membuat keputusan seperti ini. Inilah yang disebut **percabangan** atau **branching**.

### Program Tanpa Percabangan
Sebelumnya, kita belajar program yang berjalan **sekuensial** (berurutan):

```go
package main
import "fmt"

func main() {
    fmt.Println("Baris 1")  // Pasti dijalankan
    fmt.Println("Baris 2")  // Pasti dijalankan
    fmt.Println("Baris 3")  // Pasti dijalankan
}
```

Semua baris **pasti dijalankan** dari atas ke bawah.

### Program Dengan Percabangan
Dengan percabangan, kita bisa membuat beberapa baris kode **dijalankan atau tidak** tergantung kondisi:

```go
package main
import "fmt"

func main() {
    var nilai int
    fmt.Scan(&nilai)
    
    fmt.Println("Baris 1")           // Pasti dijalankan
    
    if nilai >= 75 {
        fmt.Println("Anda LULUS")    // Mungkin dijalankan, mungkin tidak
    }
    
    fmt.Println("Program selesai")   // Pasti dijalankan
}
```

---

## 9.2 Bagian-Bagian dari If Statement

Setiap if statement terdiri dari **2 bagian penting**:

### 1️⃣ Kondisi (Condition)
Kondisi adalah **pertanyaan** yang jawabannya hanya ada 2: **benar** (true) atau **salah** (false).

**Contoh kondisi yang BENAR:**
```go
nilai >= 75          // Apakah nilai lebih besar atau sama dengan 75?
umur < 17            // Apakah umur kurang dari 17?
nama == "Budi"       // Apakah nama sama dengan "Budi"?
b != 0               // Apakah b tidak sama dengan 0?
```

**Contoh kondisi yang SALAH:**
```go
nilai + 10           // ❌ Ini operasi matematika, bukan pertanyaan
fmt.Println("Hai")   // ❌ Ini perintah, bukan pertanyaan
```

> 💡 **Ingat:** Kondisi harus menghasilkan nilai **boolean** (true/false)!

### 2️⃣ Aksi (Action)
Aksi adalah **kumpulan perintah** yang akan dijalankan **HANYA JIKA** kondisi bernilai true.

```go
if kondisi {
    // Aksi 1
    // Aksi 2
    // ... dan seterusnya
}
```

> 💡 **Penting:** Gunakan **kurung kurawal** `{ }` untuk menandai awal dan akhir aksi!

---

## 9.3 If Statement (If-Then)

### Pengertian
If statement digunakan ketika kita ingin **menjalankan aksi tertentu HANYA jika kondisi terpenuhi**. Jika kondisi tidak terpenuhi, aksi akan dilewati.


### Diagram Alur

```
        MULAI
           ↓
    ┌──────────────┐
    │   Kondisi?   │
    └──────────────┘
           ↓
     ┌─────┴─────┐
     │           │
   TRUE        FALSE
     │           │
     ↓           │
  ┌─────┐        │
  │AKSI │        │
  └─────┘        │
     │           │
     └─────┬─────┘
           ↓
        SELESAI
```

**Penjelasan:**
- Program akan **mengecek kondisi** terlebih dahulu
- Jika kondisi **TRUE** → jalankan aksi, lalu lanjut
- Jika kondisi **FALSE** → lewati aksi, langsung lanjut

---

## 9.4 Contoh Penggunaan If Statement

### 📝 Contoh 1: Pembagian Aman

**Masalah:** Kita ingin membagi dua bilangan (a/b), tetapi pembagian dengan 0 akan menyebabkan error!

**Solusi:** Gunakan if untuk cek apakah b tidak sama dengan 0.

```go
// filename: pembagian.go
package main
import "fmt"

func main() {
    var a, b, hasil float64
    
    fmt.Print("Masukkan a dan b: ")
    fmt.Scan(&a, &b)
    
    if b != 0 {
        hasil = a / b
        fmt.Println("Hasil pembagian adalah", hasil)
    }
    
    fmt.Println("Program selesai")
}
```

**Percobaan:**

```
Test 1:
Masukkan a dan b: 10 2
Hasil pembagian adalah 5
Program selesai

Test 2:
Masukkan a dan b: 10 0
Program selesai
```

**Penjelasan:**
- Pada Test 1: `b != 0` adalah **TRUE** (2 tidak sama dengan 0) → aksi dijalankan
- Pada Test 2: `b != 0` adalah **FALSE** (0 sama dengan 0) → aksi dilewati

---

### 📝 Contoh 2: Nilai Absolut

**Masalah:** Ubah bilangan negatif menjadi positif (nilai absolut).

**Solusi:** Jika bilangan < 0, maka kalikan dengan -1.

```go
// filename: absolut.go
package main
import "fmt"

func main() {
    var bilangan int
    
    fmt.Print("Masukkan bilangan: ")
    fmt.Scan(&bilangan)
    
    if bilangan < 0 {
        bilangan = -bilangan
    }
    
    fmt.Println("Nilai absolut:", bilangan)
}
```

**Percobaan:**

```
Test 1:
Masukkan bilangan: -5
Nilai absolut: 5

Test 2:
Masukkan bilangan: 8
Nilai absolut: 8
```

**Penjelasan:**
- Jika input -5: kondisi `-5 < 0` adalah **TRUE** → bilangan diubah jadi 5
- Jika input 8: kondisi `8 < 0` adalah **FALSE** → bilangan tetap 8

---

## 9.5 If-Else Statement

### Pengertian
Bagaimana jika kita ingin melakukan **aksi yang berbeda** ketika kondisi TRUE dan ketika kondisi FALSE?

**Contoh kasus:**
- Jika nilai >= 75 → cetak "LULUS", jika tidak → cetak "TIDAK LULUS"
- Jika umur >= 17 → cetak "Dewasa", jika tidak → cetak "Anak-anak"

Untuk kasus seperti ini, gunakan **if-else**!

### Sintaks

```go
if kondisi {
    // Aksi A (dijalankan jika kondisi TRUE)
} else {
    // Aksi B (dijalankan jika kondisi FALSE)
}
```

> 💡 **Penting:** Salah satu aksi **PASTI akan dijalankan**. Tidak ada kemungkinan kedua aksi dilewati!

### Diagram Alur

```
        MULAI
           ↓
    ┌──────────────┐
    │   Kondisi?   │
    └──────────────┘
           ↓
     ┌─────┴─────┐
     │           │
   TRUE        FALSE
     │           │
     ↓           ↓
  ┌──────┐    ┌──────┐
  │AKSI A│    │AKSI B│
  └──────┘    └──────┘
     │           │
     └─────┬─────┘
           ↓
        SELESAI
```

**Penjelasan:**
- Jika kondisi **TRUE** → jalankan Aksi A
- Jika kondisi **FALSE** → jalankan Aksi B
- **Tidak mungkin** kedua aksi dijalankan sekaligus
- **Tidak mungkin** kedua aksi dilewati

---

## 9.6 Contoh Penggunaan If-Else

### 📝 Contoh 3: Cek Kelulusan

```go
// filename: kelulusan.go
package main
import "fmt"

func main() {
    var nilai int
    
    fmt.Print("Masukkan nilai: ")
    fmt.Scan(&nilai)
    
    if nilai >= 75 {
        fmt.Println("Selamat! Anda LULUS")
    } else {
        fmt.Println("Maaf, Anda TIDAK LULUS")
    }
    
    fmt.Println("Terima kasih")
}
```

**Percobaan:**

```
Test 1:
Masukkan nilai: 80
Selamat! Anda LULUS
Terima kasih

Test 2:
Masukkan nilai: 60
Maaf, Anda TIDAK LULUS
Terima kasih
```

**Penjelasan:**
- Jika nilai >= 75: cetak "LULUS" (**else tidak dijalankan**)
- Jika nilai < 75: cetak "TIDAK LULUS" (**if tidak dijalankan**)

---

### 📝 Contoh 4: Bilangan Genap atau Ganjil

```go
// filename: genap_ganjil.go
package main
import "fmt"

func main() {
    var bilangan int
    
    fmt.Print("Masukkan bilangan: ")
    fmt.Scan(&bilangan)
    
    if bilangan % 2 == 0 {
        fmt.Println(bilangan, "adalah bilangan GENAP")
    } else {
        fmt.Println(bilangan, "adalah bilangan GANJIL")
    }
}
```

**Percobaan:**

```
Test 1:
Masukkan bilangan: 8
8 adalah bilangan GENAP

Test 2:
Masukkan bilangan: 7
7 adalah bilangan GANJIL
```

**Penjelasan:**
- `bilangan % 2` adalah operasi **modulo** (sisa bagi)
- Jika sisa bagi 2 adalah 0 → bilangan genap
- Jika sisa bagi 2 bukan 0 → bilangan ganjil

---

## 9.7 Kapan Menggunakan If atau If-Else?

### Gunakan **IF** ketika:
✅ Aksi hanya perlu dilakukan dalam kondisi tertentu  
✅ Tidak ada aksi alternatif yang perlu dilakukan  
✅ Program boleh "tidak melakukan apa-apa" jika kondisi false

**Contoh:**
- Validasi input (cek pembagi tidak 0)
- Memberikan bonus (hanya jika kriteria terpenuhi)
- Mengubah nilai tertentu (nilai absolut)

### Gunakan **IF-ELSE** ketika:
✅ Ada dua kemungkinan aksi yang berbeda  
✅ Setiap kondisi harus ditangani (TRUE dan FALSE)  
✅ Tidak boleh ada kasus "tidak melakukan apa-apa"

**Contoh:**
- Lulus/Tidak Lulus
- Genap/Ganjil
- Dewasa/Anak-anak
- Menentukan nilai maksimum/minimum

---

## 9.8 ⚠️ Kesalahan Umum (Common Mistakes)

### 1. Lupa Kurung Kurawal

```go
// ❌ SALAH
if nilai >= 75
    fmt.Println("Lulus")

// ✅ BENAR
if nilai >= 75 {
    fmt.Println("Lulus")
}
```

### 2. Menggunakan = Bukan ==

```go
// ❌ SALAH (ini assignment, bukan perbandingan)
if nilai = 75 {
    fmt.Println("Nilai 75")
}

// ✅ BENAR
if nilai == 75 {
    fmt.Println("Nilai 75")
}
```

### 3. Kondisi Bukan Boolean

```go
var nilai int = 75

// ❌ SALAH (nilai adalah angka, bukan boolean)
if nilai {
    fmt.Println("Ada nilai")
}

// ✅ BENAR
if nilai > 0 {
    fmt.Println("Ada nilai")
}
```

### 4. Tidak Perlu If untuk Assign Boolean

```go
// ❌ Tidak efisien
var lulus bool
if nilai >= 75 {
    lulus = true
} else {
    lulus = false
}

// ✅ Lebih baik
lulus := nilai >= 75
```

---

## 9.10 📊 Rangkuman

| Aspek | Simple If | If-Else |
|-------|-----------|---------|
| **Kondisi** | 1 kondisi | 1 kondisi |
| **Kemungkinan Aksi** | 1 atau tidak ada | 2 (pasti salah satu) |
| **Kapan Digunakan** | Aksi opsional | Dua kemungkinan berbeda |
| **Contoh** | Validasi input | Lulus/Tidak Lulus |

### 🎯 Poin Penting:
1. ✅ Kondisi **harus boolean** (true/false)
2. ✅ Gunakan **kurung kurawal** untuk aksi
3. ✅ Gunakan **==** untuk perbandingan, bukan **=**
4. ✅ Tidak semua masalah butuh if (gunakan ekspresi boolean langsung)

---

## 🔗 Referensi
- [Go Documentation - Control Structures](https://go.dev/doc/effective_go#control-structures)
- [Go by Example - If/Else](https://gobyexample.com/if-else)

---

**Selamat belajar! 🚀**
# MODUL 5. FOR-LOOP 

## 5.1 Paradigma Perulangan

Perulangan merupakan salah satu struktur kontrol yang memungkinkan suatu instruksi yang sama dilakukan berulang kali tanpa perlu menulisnya berkali-kali.

### Contoh Masalah Nyata

Bayangkan kamu diminta untuk menampilkan tulisan "CAK1BAB3 Algoritma Pemrograman 1" sebanyak 1000 baris. Apa yang akan kamu lakukan?

**Tanpa Perulangan (Sangat Tidak Efisien):**
```go
fmt.Println("CAK1BAB3 Algoritma Pemrograman 1")
fmt.Println("CAK1BAB3 Algoritma Pemrograman 1")
fmt.Println("CAK1BAB3 Algoritma Pemrograman 1")
// ... (copy-paste 997 kali lagi)
fmt.Println("CAK1BAB3 Algoritma Pemrograman 1")
```

**Dengan Perulangan (Sangat Efisien):**
```go
for i := 1; i <= 1000; i++ {
    fmt.Println("CAK1BAB3 Algoritma Pemrograman 1")
}
```

Hanya 3 baris! Itulah kekuatan perulangan.

> **⚠️ PERINGATAN PENTING:** Program perulangan HARUS bisa berhenti. Jika tidak, program akan terus berjalan selamanya (infinite loop) dan komputer kamu akan hang!

---

## 5.2 Apa itu For-Loop?

For-loop adalah instruksi perulangan yang menjalankan blok kode sebanyak **n kali** (iterasi) dengan jumlah yang **sudah kita tentukan di awal**.

### Struktur Dasar For-Loop

```go
for inisialisasi; kondisi; update {
    // Blok kode yang akan diulangi
}
```

**Tiga Bagian Utama:**

1. **Inisialisasi** - Persiapan sebelum loop dimulai
2. **Kondisi** - Apakah loop boleh terus berjalan?
3. **Update** - Perubahan yang terjadi setelah setiap iterasi

---

## 5.3 Penjelasan Komponen For-Loop Secara Detail

### Bagian 1: INISIALISASI

Inisialisasi adalah **tahap persiapan** sebelum loop dimulai. Di sini kita membuat variabel iterasi dan memberinya nilai awal.

**Format:**
```go
i := 1        // Variabel bernama 'i' dimulai dari 1
i := 0        // Variabel bernama 'i' dimulai dari 0
x := 10       // Variabel bernama 'x' dimulai dari 10
```

**Penjelasan Variabel Iterasi:**
- Nama paling umum: `i`, `j`, `k` (dari bahasa Inggris "iteration")
- Tipe data: selalu **integer** (bilangan bulat)
- Nilai awal: bisa dimulai dari angka berapa saja

**Contoh:**
```go
for i := 1; ... {          // Mulai dari 1
for i := 0; ... {          // Mulai dari 0
for i := 100; ... {        // Mulai dari 100
for i := -5; ... {         // Mulai dari -5
```

**Inisialisasi hanya dijalankan SATU KALI** di awal loop!

---

### Bagian 2: KONDISI

Kondisi adalah **pertanyaan** yang dijawab dengan TRUE atau FALSE. Loop akan **terus berjalan selama kondisi TRUE**. Ketika kondisi menjadi FALSE, loop akan **berhenti**.

**Format Kondisi yang Umum:**
```go
i < 10        // i lebih kecil dari 10
i <= 10       // i lebih kecil atau sama dengan 10
i > 5         // i lebih besar dari 5
i >= 5        // i lebih besar atau sama dengan 5
i == 10       // i sama dengan 10
i != 10       // i tidak sama dengan 10
```

**Contoh Praktis:**

```go
for i := 1; i <= 5; ... {
    fmt.Println(i)
}
```

Mari kita trace:
- Iterasi 1: i = 1, Cek: 1 <= 5? **TRUE** → Jalankan, lanjut ke update
- Iterasi 2: i = 2, Cek: 2 <= 5? **TRUE** → Jalankan, lanjut ke update
- Iterasi 3: i = 3, Cek: 3 <= 5? **TRUE** → Jalankan, lanjut ke update
- Iterasi 4: i = 4, Cek: 4 <= 5? **TRUE** → Jalankan, lanjut ke update
- Iterasi 5: i = 5, Cek: 5 <= 5? **TRUE** → Jalankan, lanjut ke update
- Iterasi 6: i = 6, Cek: 6 <= 5? **FALSE** → **BERHENTI**

**Output:**
```
1
2
3
4
5
```

---

### Bagian 3: UPDATE

Update adalah **perubahan** yang dilakukan pada variabel iterasi setelah setiap blok kode selesai dijalankan. Tanpa update, loop akan infinite!

**Format Update yang Umum:**
```go
i++         // i = i + 1 (increment 1)
i--         // i = i - 1 (decrement 1)
i += 2      // i = i + 2 (increment 2)
i += 5      // i = i + 5 (increment 5)
i -= 1      // i = i - 1 (decrement 1)
i *= 2      // i = i * 2 (kalikan 2)
```

**Contoh Praktis:**

```go
for i := 1; i <= 5; i++ {
    fmt.Println(i)
}
```

Mari kita trace:
- Iterasi 1: Jalankan i=1, kemudian i++ → i menjadi 2
- Iterasi 2: Jalankan i=2, kemudian i++ → i menjadi 3
- Iterasi 3: Jalankan i=3, kemudian i++ → i menjadi 4
- Iterasi 4: Jalankan i=4, kemudian i++ → i menjadi 5
- Iterasi 5: Jalankan i=5, kemudian i++ → i menjadi 6
- Cek: 6 <= 5? FALSE → BERHENTI

**Output:**
```
1
2
3
4
5
```

---

---

## 5.4 Visualisasi dengan Contoh Konkret

Mari kita lihat kode sederhana:

```go
for i := 1; i <= 3; i++ {
    fmt.Println("Nilai i:", i)
}
```

**Eksekusi Langkah demi Langkah:**

| Tahap | i | Kondisi | Output | Update |
|-------|---|---------|--------|--------|
| **Inisialisasi** | 1 | - | - | - |
| **Iterasi 1** | 1 | 1 <= 3? TRUE | Nilai i: 1 | i = 2 |
| **Iterasi 2** | 2 | 2 <= 3? TRUE | Nilai i: 2 | i = 3 |
| **Iterasi 3** | 3 | 3 <= 3? TRUE | Nilai i: 3 | i = 4 |
| **Cek Kondisi** | 4 | 4 <= 3? FALSE | - | BERHENTI |

**Output Akhir:**
```
Nilai i: 1
Nilai i: 2
Nilai i: 3
```

---

## 5.5 Contoh Program Dasar

### Contoh 1: Menampilkan Angka 1 sampai 5

```go
package main
import "fmt"

func main() {
    for i := 1; i <= 5; i++ {
        fmt.Println(i)
    }
}
```

**Output:**
```
1
2
3
4
5
```

**Analisis:**
- **Inisialisasi:** i = 1
- **Kondisi:** i <= 5 (loop berjalan selama i tidak lebih dari 5)
- **Update:** i++ (i bertambah 1 setiap iterasi)

---

### Contoh 2: Menampilkan Angka Genap (0, 2, 4, 6, 8)

```go
package main
import "fmt"

func main() {
    for i := 0; i <= 8; i += 2 {
        fmt.Println(i)
    }
}
```

**Output:**
```
0
2
4
6
8
```

**Analisis:**
- **Inisialisasi:** i = 0
- **Kondisi:** i <= 8
- **Update:** i += 2 (i bertambah 2 setiap iterasi)

---

### Contoh 3: Menghitung Mundur (5, 4, 3, 2, 1)

```go
package main
import "fmt"

func main() {
    for i := 5; i >= 1; i-- {
        fmt.Println(i)
    }
}
```

**Output:**
```
5
4
3
2
1
```

**Analisis:**
- **Inisialisasi:** i = 5 (mulai dari angka besar)
- **Kondisi:** i >= 1 (loop selama i paling tidak 1)
- **Update:** i-- (i berkurang 1 setiap iterasi)

---

### Contoh 4: Menjumlahkan Angka 1 sampai n

```go
package main
import "fmt"

func main() {
    n := 5
    jumlah := 0
    
    for i := 1; i <= n; i++ {
        jumlah = jumlah + i
    }
    
    fmt.Println("Jumlah 1 sampai", n, "adalah", jumlah)
}
```

**Trace Eksekusi:**
- i = 1: jumlah = 0 + 1 = 1
- i = 2: jumlah = 1 + 2 = 3
- i = 3: jumlah = 3 + 3 = 6
- i = 4: jumlah = 6 + 4 = 10
- i = 5: jumlah = 10 + 5 = 15
- i = 6: 6 <= 5? FALSE → BERHENTI

**Output:**
```
Jumlah 1 sampai 5 adalah 15
```

---

## 5.6 Soal-Soal Dasar

### Soal 1: Bilangan dari a sampai b

**Deskripsi:**
Buatlah program untuk menampilkan baris bilangan dari a sampai dengan b. Masukan terdiri dari dua bilangan bulat a dan b, yang mana a ≤ b. Keluaran berupa baris bilangan dari a sampai dengan b.

**Contoh:**

| Input | Output |
|-------|--------|
| 2 5 | 2 3 4 5 |
| 6 6 | 6 |
| -5 7 | -5 -4 -3 -2 -1 0 1 2 3 4 5 6 7 |

**Jawaban:**
```go
package main
import "fmt"

func main() {
    var a, b int
    fmt.Scan(&a, &b)
    
    for i := a; i <= b; i++ {
        fmt.Print(i, " ")
    }
}
```

**Analisis:**
- Loop dimulai dari `a` (batas awal)
- Loop berjalan selama `i <= b` (sampai mencapai batas akhir)
- Setiap iterasi, `i` bertambah 1

---

### Soal 2: Membuat Pola Segitiga Angka (Nested Loop)

**⚠️ SOAL INI LEBIH KOMPLEKS - BACA DENGAN SEKSAMA!**

**Deskripsi:**
Buatlah program untuk menampilkan pola segitiga dengan angka. Jika n = 4, hasilnya seperti ini:

```
1 
1 2 
1 2 3 
1 2 3 4 
```

**Input:** 4  
**Output:**
```
1 
1 2 
1 2 3 
1 2 3 4 
```

---

## 5.7.1 Memahami Pola Sebelum Kode

Sebelum membuat kode, kita harus **memahami polanya terlebih dahulu**.

Mari kita lihat pola dengan n = 4:

```
Baris 1: 1 
Baris 2: 1 2 
Baris 3: 1 2 3 
Baris 4: 1 2 3 4 
```

**Perhatikan pattern:**
- **Baris 1:** Tampilkan angka dari 1 sampai 1
- **Baris 2:** Tampilkan angka dari 1 sampai 2
- **Baris 3:** Tampilkan angka dari 1 sampai 3
- **Baris 4:** Tampilkan angka dari 1 sampai 4

**Jadi polanya:**
- **Baris ke-i:** Tampilkan angka dari 1 sampai i

---

## 5.7.2 Breakdown: Bagaimana Cara Membuat Setiap Baris?

Untuk membuat baris ke-1 (tampilkan 1):
```go
for j := 1; j <= 1; j++ {
    fmt.Print(j, " ")
}
fmt.Println()  // Pindah ke baris baru
```

Output:
```
1 
```

Untuk membuat baris ke-2 (tampilkan 1 2):
```go
for j := 1; j <= 2; j++ {
    fmt.Print(j, " ")
}
fmt.Println()  // Pindah ke baris baru
```

Output:
```
1 2 
```

Untuk membuat baris ke-3 (tampilkan 1 2 3):
```go
for j := 1; j <= 3; j++ {
    fmt.Print(j, " ")
}
fmt.Println()  // Pindah ke baris baru
```

Output:
```
1 2 3 
```

**Lihat pola?** Batas atas kondisi (angka setelah `<=`) adalah **nomor baris yang sedang dibuat**!

---

## 5.7.3 Menggunakan Loop Luar untuk Mengotomasi Baris

Daripada menulis kode 4 kali, kita bisa gunakan loop pertama (kita sebut **loop luar**) untuk membuat setiap baris:

```go
for i := 1; i <= 4; i++ {
    // Buat satu baris
    for j := 1; j <= i; j++ {
        fmt.Print(j, " ")
    }
    fmt.Println()  // Pindah ke baris baru
}
```

**Analisis:**

| i (Baris ke-) | j (Kondisi j <= i) | Output Baris Ini | Hasil Akhir |
|-------|-----------|------------------|------------|
| 1 | 1 <= 1: j = 1 | 1 | 1 ` ` |
| 2 | 1 <= 2: j = 1,2 | 1 2 | 1 ` ` 2 ` ` |
| 3 | 1 <= 3: j = 1,2,3 | 1 2 3 | 1 ` ` 2 ` ` 3 ` ` |
| 4 | 1 <= 4: j = 1,2,3,4 | 1 2 3 4 | 1 ` ` 2 ` ` 3 ` ` 4 ` ` |

**Output:**
```
1 
1 2 
1 2 3 
1 2 3 4 
```

**INI NAMANYA NESTED LOOP** (loop dalam loop)!

---

## 5.7.4 Trace Eksekusi Secara Detail

Mari kita trace kode di atas langkah demi langkah:

```go
for i := 1; i <= 4; i++ {           // Loop Luar (Loop Baris)
    for j := 1; j <= i; j++ {       // Loop Dalam (Loop Angka)
        fmt.Print(j, " ")
    }
    fmt.Println()  // Pindah ke baris baru
}
```

**ITERASI 1 (i = 1):**
- Cek i <= 4? TRUE
- Masuk ke loop dalam dengan j
  - j = 1, Cek j <= 1? TRUE → Output: "1 " → j++ menjadi 2
  - j = 2, Cek j <= 1? FALSE → Keluar dari loop dalam
- `fmt.Println()` → Pindah ke baris baru
- i++ menjadi 2

**Output setelah iterasi 1:**
```
1 
```

---

**ITERASI 2 (i = 2):**
- Cek i <= 4? TRUE
- Masuk ke loop dalam dengan j
  - j = 1, Cek j <= 2? TRUE → Output: "1 " → j++ menjadi 2
  - j = 2, Cek j <= 2? TRUE → Output: "2 " → j++ menjadi 3
  - j = 3, Cek j <= 2? FALSE → Keluar dari loop dalam
- `fmt.Println()` → Pindah ke baris baru
- i++ menjadi 3

**Output setelah iterasi 2:**
```
1 
1 2 
```

---

**ITERASI 3 (i = 3):**
- Cek i <= 4? TRUE
- Masuk ke loop dalam dengan j
  - j = 1, Cek j <= 3? TRUE → Output: "1 " → j++ menjadi 2
  - j = 2, Cek j <= 3? TRUE → Output: "2 " → j++ menjadi 3
  - j = 3, Cek j <= 3? TRUE → Output: "3 " → j++ menjadi 4
  - j = 4, Cek j <= 3? FALSE → Keluar dari loop dalam
- `fmt.Println()` → Pindah ke baris baru
- i++ menjadi 4

**Output setelah iterasi 3:**
```
1 
1 2 
1 2 3 
```

---

**ITERASI 4 (i = 4):**
- Cek i <= 4? TRUE
- Masuk ke loop dalam dengan j
  - j = 1, Cek j <= 4? TRUE → Output: "1 " → j++ menjadi 2
  - j = 2, Cek j <= 4? TRUE → Output: "2 " → j++ menjadi 3
  - j = 3, Cek j <= 4? TRUE → Output: "3 " → j++ menjadi 4
  - j = 4, Cek j <= 4? TRUE → Output: "4 " → j++ menjadi 5
  - j = 5, Cek j <= 4? FALSE → Keluar dari loop dalam
- `fmt.Println()` → Pindah ke baris baru
- i++ menjadi 5

**Output setelah iterasi 4:**
```
1 
1 2 
1 2 3 
1 2 3 4 
```

---

**ITERASI 5 (i = 5):**
- Cek i <= 4? FALSE → Keluar dari loop luar
- **SELESAI**

---

## 5.7.5 Jawaban Lengkap

```go
package main
import "fmt"

func main() {
    var n int
    fmt.Print("Masukkan n: ")
    fmt.Scan(&n)
    
    for i := 1; i <= n; i++ {           // Loop Luar: Buat setiap baris
        for j := 1; j <= i; j++ {       // Loop Dalam: Tampilkan angka di baris ini
            fmt.Print(j, " ")
        }
        fmt.Println()  // Pindah ke baris baru
    }
}
```

---

## 5.7.6 Visualisasi Nested Loop dengan Diagram

```
┌─ Loop Luar (i) ────────────────────────────────────┐
│                                                     │
│  i = 1 ┌─ Loop Dalam (j) ──────┐                   │
│        │ j = 1: Output "1 "     │                   │
│        └────────────────────────┘                   │
│        Output: "1 " + Newline                       │
│                                                     │
│  i = 2 ┌─ Loop Dalam (j) ──────┐                   │
│        │ j = 1: Output "1 "     │                   │
│        │ j = 2: Output "2 "     │                   │
│        └────────────────────────┘                   │
│        Output: "1 2 " + Newline                     │
│                                                     │
│  i = 3 ┌─ Loop Dalam (j) ──────┐                   │
│        │ j = 1: Output "1 "     │                   │
│        │ j = 2: Output "2 "     │                   │
│        │ j = 3: Output "3 "     │                   │
│        └────────────────────────┘                   │
│        Output: "1 2 3 " + Newline                   │
│                                                     │
│  i = 4 ┌─ Loop Dalam (j) ──────┐                   │
│        │ j = 1: Output "1 "     │                   │
│        │ j = 2: Output "2 "     │                   │
│        │ j = 3: Output "3 "     │                   │
│        │ j = 4: Output "4 "     │                   │
│        └────────────────────────┘                   │
│        Output: "1 2 3 4 " + Newline                 │
│                                                     │
└─────────────────────────────────────────────────────┘
```

---

---

## 5.9 Kesalahan Umum dan Cara Menghindarinya

### ❌ Kesalahan 1: Infinite Loop (Tidak Ada Update)

**Kode Salah:**
```go
for i := 1; i <= 5; {  // TIDAK ADA UPDATE!
    fmt.Println(i)
}
```

**Masalah:** Loop akan berjalan selamanya karena `i` tidak pernah berubah. Program akan hang.

**Kode Benar:**
```go
for i := 1; i <= 5; i++ {  // ADA UPDATE
    fmt.Println(i)
}
```

---

### ❌ Kesalahan 2: Kondisi Salah

**Kode Salah:**
```go
for i := 1; i < 5; i++ {
    fmt.Println(i)
}
```

**Output:**
```
1
2
3
4
```

**Masalah:** Angka 5 tidak ditampilkan karena kondisinya `i < 5` (bukan `i <= 5`).

**Kode Benar (jika ingin sampai 5):**
```go
for i := 1; i <= 5; i++ {
    fmt.Println(i)
}
```

---

### ❌ Kesalahan 3: Update Salah Arah

**Kode Salah:**
```go
for i := 1; i <= 5; i-- {  // UPDATE SALAH ARAH
    fmt.Println(i)
}
```

**Masalah:** Ini infinite loop! `i` dimulai dari 1, kondisi `i <= 5` selalu TRUE, tapi `i--` membuat `i` semakin kecil. Loop tidak akan berhenti.

**Kode Benar:**
```go
for i := 5; i >= 1; i-- {
    fmt.Println(i)
}
```

---

### ❌ Kesalahan 4: Lupa Kurung Kurawal

**Kode Salah:**
```go
for i := 1; i <= 5; i++
    fmt.Println(i)
    fmt.Println("Selesai")  // Ini SELALU dijalankan, bukan bagian loop!
```

**Kode Benar:**
```go
for i := 1; i <= 5; i++ {
    fmt.Println(i)
    fmt.Println("Selesai")
}
```

---

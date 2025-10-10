# Modul 4: Pengenalan Struct di Go 📦

## Review Singkat: Variabel yang Sudah Kita Kenal

Kalian sudah belajar variabel kan? Misalnya:

```go
var umur int = 19
var nama string = "Budi"
var ipk float64 = 3.75
```

Tapi coba bayangkan, kalau kita mau simpan data **satu mahasiswa** yang lengkap:
- Nama
- NIM
- Umur
- IPK
- Jurusan

Kalau pakai variabel biasa, kita harus bikin **satu-satu**:

```go
var nama string = "Budi"
var nim string = "2301010001"
var umur int = 19
var ipk float64 = 3.75
var jurusan string = "Informatika"
```

Ribet kan? Belum lagi kalau ada 10 mahasiswa, jadi 50 variabel! 😵

**Masalahnya:**
- Susah dikelola
- Tidak terorganisir
- Kalau mau kirim data mahasiswa ke fungsi lain? Harus kirim 5 parameter!

---

## Kenalan dengan Struct! 🎯

**Struct** adalah cara untuk **menggabungkan beberapa variabel** menjadi **satu paket**. Bayangkan struct seperti **formulir** atau **KTP** yang isinya ada banyak data, tapi semuanya **milik satu orang/objek**.

### Analogi Sederhana:

Kamu punya **kotak sepatu** (ini struct-nya). Di dalam kotak ada:
- Sepatu kiri
- Sepatu kanan  
- Kotak kecil berisi tali cadangan
- Kartu garansi

Semua item ini **berbeda-beda jenisnya**, tapi mereka **satu paket** dalam kotak yang sama!

---

## Cara Membuat Struct di Go

### Format Dasar:

```go
type NamaStruct struct {
    NamaField1 TipeData1
    NamaField2 TipeData2
    NamaField3 TipeData3
}
```

**Penjelasan:**
- `type` → kata kunci untuk bikin tipe data baru
- `NamaStruct` → nama struct yang kita buat (pakai PascalCase)
- `struct` → kata kunci yang menandakan ini adalah struct
- Di dalam `{ }` → kita tulis semua field (anggota) yang mau digabung

### Contoh 1: Data Mahasiswa

```go
type Mahasiswa struct {
    Nama    string
    NIM     string
    Umur    int
    IPK     float64
    Jurusan string
}
```

**Catatan Penting:**
- Nama field pakai huruf **kapital di awal** (Nama, NIM, bukan nama, nim)
- Kenapa? Supaya bisa diakses dari package lain (ini penting di Go!)
- Kalau field cuma dipakai di package sendiri, bisa pakai huruf kecil

---

## Cara Menggunakan Struct

### 1. Deklarasi dan Inisialisasi Variabel Struct

Ada beberapa cara bikin variabel dari struct:

#### Cara 1: Deklarasi Kosong (Zero Value)

```go
var mhs1 Mahasiswa
```

Ini akan bikin variabel `mhs1` dengan nilai default:
- `Nama` → `""` (string kosong)
- `NIM` → `""` (string kosong)
- `Umur` → `0`
- `IPK` → `0.0`
- `Jurusan` → `""` (string kosong)

#### Cara 2: Inisialisasi Langsung dengan Nilai

```go
mhs2 := Mahasiswa{
    Nama:    "Budi Santoso",
    NIM:     "2301010001",
    Umur:    19,
    IPK:     3.75,
    Jurusan: "Informatika",
}
```

**Penjelasan:**
- Kita pakai `:=` untuk deklarasi singkat
- Setiap field diisi dengan `NamaField: nilai`
- Jangan lupa koma (`,`) di akhir setiap baris!

#### Cara 3: Inisialisasi Tanpa Nama Field (Urutan Harus Tepat!)

```go
mhs3 := Mahasiswa{"Ani Wijaya", "2301010002", 18, 3.85, "Sistem Informasi"}
```

**Hati-hati:** Urutan harus sama persis dengan urutan field di struct!

#### Cara 4: Inisialisasi Sebagian

```go
mhs4 := Mahasiswa{
    Nama: "Citra",
    NIM:  "2301010003",
}
// Field lain akan bernilai default (0, "", dll)
```

---

### 2. Mengakses dan Mengubah Field Struct

Gunakan **titik (.)** untuk akses field:

```go
package main

import "fmt"

type Mahasiswa struct {
    Nama    string
    NIM     string
    Umur    int
    IPK     float64
    Jurusan string
}

func main() {
    // Buat variabel mahasiswa
    mhs := Mahasiswa{
        Nama:    "Budi",
        NIM:     "2301010001",
        Umur:    19,
        IPK:     3.75,
        Jurusan: "Informatika",
    }
    
    // Akses field (baca data)
    fmt.Println("Nama:", mhs.Nama)
    fmt.Println("NIM:", mhs.NIM)
    fmt.Println("IPK:", mhs.IPK)
    
    // Ubah field (tulis data)
    mhs.IPK = 3.85
    mhs.Umur = 20
    
    fmt.Println("\nSetelah diupdate:")
    fmt.Println("IPK baru:", mhs.IPK)
    fmt.Println("Umur baru:", mhs.Umur)
}
```

---

## Contoh Program Lengkap: Input Output dengan Struct

```go
package main

import "fmt"

type Mahasiswa struct {
    Nama    string
    NIM     string
    Umur    int
    IPK     float64
}

func main() {
    var mhs Mahasiswa
    
    // Input data mahasiswa
    fmt.Println("=== Input Data Mahasiswa ===")
    fmt.Print("Masukkan Nama: ")
    fmt.Scanln(&mhs.Nama)
    
    fmt.Print("Masukkan NIM: ")
    fmt.Scanln(&mhs.NIM)
    
    fmt.Print("Masukkan Umur: ")
    fmt.Scanln(&mhs.Umur)
    
    fmt.Print("Masukkan IPK: ")
    fmt.Scanln(&mhs.IPK)
    
    // Output data mahasiswa
    fmt.Println("\n=== Data Mahasiswa ===")
    fmt.Println("Nama  :", mhs.Nama)
    fmt.Println("NIM   :", mhs.NIM)
    fmt.Println("Umur  :", mhs.Umur, "tahun")
    fmt.Println("IPK   :", mhs.IPK)
}
```

**Output contoh:**
```
=== Input Data Mahasiswa ===
Masukkan Nama: Budi
Masukkan NIM: 2301010001
Masukkan Umur: 19
Masukkan IPK: 3.75

=== Data Mahasiswa ===
Nama  : Budi
NIM   : 2301010001
Umur  : 19 tahun
IPK   : 3.75
```
---

---

## Kenapa Pakai Struct? 🤔

### ✅ Keuntungan Struct:

1. **Terorganisir**: Data yang berhubungan jadi satu grup
2. **Mudah Dibaca**: Jelas mana data yang mana
3. **Mudah Dikelola**: Gampang nambah field baru
4. **Efisien**: Kirim satu variabel struct = kirim semua datanya sekaligus

### Contoh Perbandingan:

**Tanpa Struct:**
```go
func tampilkanMahasiswa(nama string, nim string, umur int, ipk float64) {
    fmt.Println(nama, nim, umur, ipk)
}

// Manggil fungsi
tampilkanMahasiswa("Budi", "2301010001", 19, 3.75)
```

**Dengan Struct:**
```go
func tampilkanMahasiswa(mhs Mahasiswa) {
    fmt.Println(mhs.Nama, mhs.NIM, mhs.Umur, mhs.IPK)
}

// Manggil fungsi
tampilkanMahasiswa(mhs1)  // Cukup kirim 1 parameter!
```

Lebih simpel kan? 😊

---

## Tips untuk Pemula 💡

1. **Nama Struct**: Gunakan kata benda yang jelas (Mahasiswa, Buku, Mobil)
2. **Nama Field**: Gunakan PascalCase (huruf besar di awal)
3. **Jangan Lupa Koma**: Di akhir setiap baris saat inisialisasi
4. **Urutan Field**: Usahakan logis (data penting di atas)
5. **Testing**: Coba print struct pakai `fmt.Println(namaStruct)` untuk lihat semua isinya

---

## Kesimpulan

- **Struct** = tipe data yang menggabungkan beberapa field jadi satu
- Format: `type NamaStruct struct { Field TipeData }`
- Akses field pakai **titik**: `namaVariabel.NamaField`
- Struct bikin kode lebih **rapi, terorganisir, dan mudah dipahami**

---

Happy coding! 💻
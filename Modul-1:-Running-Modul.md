# MODUL 1: RUNNING MODUL
## Setup Environment untuk Praktikum Algoritma dan Pemrograman 1

---

### 1.1 Pengantar Praktikum

Praktikum Algoritma dan Pemrograman 1 merupakan salah satu aktivitas dalam rangkaian perkuliahan pada mata kuliah Algoritma dan Pemrograman 1 (kode mata kuliah **CAK1BAB3**).

Modul ini disusun sedemikian rupa sehingga inline dengan materi yang diajarkan di kelas teori. Penilaian pada praktikum Algoritma Pemrograman ini menjadi salah satu komponen penilaian pada:
- **CLO-03-4**: Mampu menerapkan prinsip-prinsip algoritma dalam menyelesaikan masalah di bidang informatika
- **Sub-CLO-03-4-3**: Mahasiswa mampu mengimplementasikan proses sekuensial dasar ke dalam suatu bahasa pemrograman

### 1.2 Sistem Penilaian dan Jenis Penugasan

Terdapat **tiga jenis penugasan** pada kegiatan praktikum ini:

#### 1) Tugas Pendahuluan (TP)
- **Waktu**: Diberikan sebelum praktikum dimulai
- **Estimasi pengerjaan**: 60 menit di luar perkuliahan/praktikum
- **Jadwal**: Diumumkan di akhir pekan, dikumpulkan hari Jumat pagi
- **Tujuan**: Persiapan materi sebelum praktikum

#### 2) Tugas Jurnal
- **Waktu**: Selama praktikum berlangsung
- **Estimasi pengerjaan**: 100 menit
- **Bimbingan**: Asisten praktikum memberikan tutorial dan membimbing
- **Bantuan yang diizinkan**: Pertanyaan terkait materi, ide solusi, dan notasi pemrograman

#### 3) Asesmen Praktikum
- **Sifat**: Mandiri tanpa bantuan asisten
- **Estimasi pengerjaan**: 100 menit
- **Bantuan yang diizinkan**: Hanya pertanyaan teknis, kejelasan soal, dan notasi pemrograman

### 1.3 Rencana Agenda Praktikum Semester

| No | Modul Praktikum | TP | Jurnal | Asesmen |
|----|----------------|----|----|--------|
| 1 | Running Modul | - | - | - |
| 2 | I/O, Tipe Data & Variabel | ✓ | ✓ | - |
| 3 | I/O, Tipe Data & Variabel (Latihan 1) | ✓ | ✓ | - |
| 4 | I/O, Tipe Data & Variabel (Latihan 2) | ✓ | ✓ | - |
| 5 | Struktur Kontrol: For-Loop 1 | ✓ | ✓ | - |
| 6 | Struktur Kontrol: For-Loop 2 | ✓ | ✓ | - |
| 7 | **Asesmen Praktikum 1** | ✓ | - | ✓ |
| 8 | Asistensi Praktikum | - | - | - |
| 9 | Struktur Kontrol: If-Then | ✓ | ✓ | - |
| 10 | Struktur Kontrol: Else-If | ✓ | ✓ | - |
| 11 | Struktur Kontrol: Switch-Case | ✓ | ✓ | - |
| 12 | Struktur Kontrol: While-Loop | ✓ | ✓ | - |
| 13 | Struktur Kontrol: Repeat-Until | ✓ | ✓ | - |
| 14 | Struktur Kontrol: Komposisi | ✓ | ✓ | - |
| 15 | **Asesmen Praktikum 2** | ✓ | - | ✓ |
| 16 | Praktikum Susulan | - | - | - |

*Catatan: Susunan materi dan penugasan bisa berubah sesuai dengan kondisi pelaksanaan praktikum*

---

## 1.4 Tujuan Pembelajaran Modul 1

Setelah menyelesaikan modul ini, mahasiswa diharapkan mampu:
1. **Memahami** konsep dasar pemrograman dan peran compiler
2. **Menginstal** Go compiler dengan benar di sistem operasi masing-masing
3. **Menginstal dan mengkonfigurasi** IDE untuk pemrograman Go
4. **Menjalankan** program Go sederhana untuk verifikasi instalasi
5. **Memahami** struktur dan alur praktikum selama satu semester

---

## 1.5 Konsep Dasar Pemrograman

### Apa itu Compiler?
Kode program dengan bahasa pemrograman Go tidak bisa langsung dijalankan oleh komputer. Kode tersebut perlu **diterjemahkan** terlebih dahulu menjadi program yang dimengerti oleh komputer.

**Proses kompilasi** meliputi:
1. **Pengecekan** struktur dan tata bahasa kode program
2. **Penerjemahan** kode ke bahasa mesin yang dimengerti komputer
3. **Menghasilkan** file executable yang dapat dijalankan

### Apa itu IDE?
**Integrated Development Environment (IDE)** adalah program text editor khusus untuk pemrograman yang dilengkapi fitur-fitur untuk membantu programmer, seperti:
- Syntax highlighting
- Auto-completion
- Debugging tools
- Terminal terintegrasi

---

## 1.6 Instalasi Program Penunjang Praktikum

### Step 1: Instalasi Go Language (GoLang)

#### Langkah-langkah Instalasi:
1. **Download compiler Go**
   - Kunjungi: https://go.dev/dl/
   - Pilih versi sesuai sistem operasi (Windows, macOS, Linux)

2. **Ikuti panduan instalasi**
   - Panduan lengkap: https://go.dev/doc/install
   - Ikuti instruksi sesuai OS yang digunakan

3. **Verifikasi instalasi**
   ```bash
   go version
   ```
   Jika muncul informasi versi Go, instalasi berhasil.


### Step 2: Instalasi Integrated Development Environment (IDE)

Pilih salah satu IDE berikut untuk pemula:

#### Option A: Visual Studio Code (Recommended)
- **Download**: https://code.visualstudio.com/
- **Kelebihan**: Ringan, banyak extension, gratis
- **Extension Go**: Install "Go" extension by Google

#### Option B: Notepad++
- **Download**: https://notepad-plus-plus.org/downloads/
- **Kelebihan**: Sangat ringan, sederhana
- **Cocok untuk**: Pemula yang ingin fokus pada syntax

#### Option C: GoLand
- **Download**: https://www.jetbrains.com/go/
- **Kelebihan**: Full-featured IDE khusus Go
- **Catatan**: Berbayar (ada trial version)

---

## 1.7 Struktur Program Go Sederhana

### Program "Hello World" Pertama

Buat file baru dengan nama `hello.go`:

```go
package main

import "fmt"

func main() {
    fmt.Println("Hello, World!")
    fmt.Println("Praktikum Algoritma dan Pemrograman 1")
}
```

### Penjelasan Struktur:
- **`package main`**: Deklarasi paket utama
- **`import "fmt"`**: Mengimpor paket untuk input/output
- **`func main()`**: Fungsi utama yang akan dieksekusi
- **`fmt.Println()`**: Fungsi untuk mencetak ke layar

### Cara Menjalankan Program:
1. **Simpan** file dengan ekstensi `.go`
2. **Buka terminal/command prompt**
3. **Navigate** ke folder file tersebut
4. **Jalankan** command:
   ```bash
   go run hello.go
   ```

---


---

**Selamat! Setup environment Anda sudah siap untuk praktikum Algoritma dan Pemrograman 1!**
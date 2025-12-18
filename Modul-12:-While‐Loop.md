## Pengantar Perulangan dengan Kondisi

Perulangan merupakan bagian fundamental dalam pemrograman yang memungkinkan kita menjalankan instruksi yang sama secara berulang-ulang. Sebelumnya kita telah mempelajari `for-loop` yang cocok digunakan ketika jumlah iterasi sudah diketahui di awal. Namun dalam praktiknya, tidak semua permasalahan memiliki jumlah iterasi yang pasti sejak awal program dijalankan.

Bayangkan situasi seperti ini: Anda sedang menulis dengan pena, dan akan terus menulis selama tinta pena masih tersedia. Atau ketika Anda makan, Anda akan terus makan suap demi suap selama masih merasa lapar. Dalam kedua contoh tersebut, tidak ada angka pasti berapa kali aktivitas akan dilakukan. Yang ada hanyalah sebuah **kondisi** yang menentukan apakah aktivitas tersebut harus terus berlanjut atau berhenti.

Inilah konsep dari **perulangan dengan kondisi**, dan `while-loop` adalah salah satu bentuk implementasinya dalam pemrograman.

---

## Memahami While Loop

While loop bekerja dengan prinsip sederhana: **selama kondisi tertentu bernilai benar (true), maka instruksi di dalamnya akan terus dijalankan**. Struktur while loop terdiri dari dua komponen utama:

### 1. Kondisi
Kondisi adalah ekspresi boolean yang menentukan apakah perulangan akan terus berjalan atau tidak. Selama kondisi ini bernilai `true`, maka aksi di dalam loop akan terus dieksekusi. Begitu kondisi berubah menjadi `false`, perulangan akan berhenti.

### 2. Aksi
Aksi adalah kumpulan instruksi yang akan dieksekusi secara berulang-ulang. Sangat penting bahwa di dalam aksi ini terdapat instruksi yang pada akhirnya dapat mengubah kondisi menjadi `false`, sehingga perulangan tidak berjalan selamanya.

---

## Sintaks While Loop

Dalam pseudocode, penulisan while loop umumnya menggunakan kata kunci `while`:

```
while kondisi do
    // aksi yang akan diulang
endwhile
```

Namun dalam bahasa Go, while loop ditulis menggunakan kata kunci `for` dengan struktur yang sedikit berbeda:

```go
for kondisi {
    // aksi yang akan diulang
}
```

Meskipun menggunakan kata kunci `for`, struktur ini tetap merupakan while loop karena hanya memiliki kondisi tanpa inisialisasi dan increment/decrement seperti pada for loop biasa.

---

## Contoh Implementasi Sederhana

Mari kita lihat contoh program yang menjumlahkan dua bilangan secara terus-menerus selama hasilnya genap:

```go
package main
import "fmt"

func main() {
    var a, b int
    
    fmt.Scan(&a, &b)
    
    for (a + b) % 2 == 0 {
        fmt.Println("Hasil penjumlahan", a+b)
        fmt.Scan(&a, &b)
    }
    
    fmt.Println("Program selesai")
}
```

**Cara kerja program:**
- Program membaca dua bilangan `a` dan `b`
- Selama jumlah `a + b` menghasilkan bilangan genap (sisa bagi 2 sama dengan 0), program akan:
  - Menampilkan hasil penjumlahan
  - Meminta input baru dari pengguna
- Ketika pengguna memasukkan bilangan yang jumlahnya ganjil, kondisi menjadi `false` dan loop berhenti

**Contoh eksekusi:**
```
Input: 10 6
Output: Hasil penjumlahan 16

Input: 5 5
Output: Hasil penjumlahan 10

Input: 3 9
Output: Hasil penjumlahan 12

Input: 9 2
Output: Program selesai
```

Pada input terakhir (9 dan 2), hasilnya adalah 11 yang merupakan bilangan ganjil, sehingga kondisi loop menjadi `false` dan program berhenti.

---

## Contoh Perhitungan Akar Kuadrat

While loop juga sering digunakan dalam perhitungan numerik yang memerlukan iterasi hingga mencapai tingkat presisi tertentu. Berikut adalah contoh perhitungan akar kuadrat menggunakan metode iteratif:

```go
package main
import "fmt"

func main() {
    e := 0.0000001  // toleransi error
    x := 2.0        // bilangan yang akan dicari akar kuadratnya
    y := 0.0
    y1 := x
    
    for y1-y > e || y1-y < -e {
        y = y1
        y1 = 0.5*y + 0.5*(x/y)
    }
    
    fmt.Printf("sqrt(%v) = %v\n", x, y)
}
```

Program ini menggunakan metode Newton-Raphson untuk menghitung akar kuadrat dengan iterasi hingga selisih antara nilai lama dan baru lebih kecil dari toleransi yang ditentukan.

---

## Hal Penting yang Perlu Diperhatikan

### Infinite Loop (Perulangan Tak Terbatas)
Kesalahan yang sering terjadi dalam while loop adalah **infinite loop**, yaitu kondisi perulangan yang tidak pernah berubah menjadi `false`. Hal ini menyebabkan program terus berjalan tanpa henti.

**Contoh infinite loop:**
```go
x := 10
for x > 0 {
    fmt.Println(x)
    // Tidak ada instruksi yang mengubah nilai x
}
```

Program di atas akan terus mencetak nilai 10 tanpa henti karena nilai `x` tidak pernah berubah.

**Solusinya:**
```go
x := 10
for x > 0 {
    fmt.Println(x)
    x = x - 1  // mengubah nilai x
}
```

### Validasi Kondisi
Pastikan kondisi yang Anda gunakan logis dan dapat dicapai. Kondisi yang terlalu ketat atau mustahil untuk menjadi `false` akan menyebabkan program tidak berjalan dengan baik.

---

## Kapan Menggunakan While Loop?

While loop sangat cocok digunakan dalam situasi berikut:

1. **Validasi Input**: Meminta input dari pengguna hingga input yang diberikan valid
2. **Pencarian**: Mencari elemen tertentu dalam struktur data hingga ditemukan
3. **Perhitungan Iteratif**: Melakukan perhitungan hingga mencapai tingkat akurasi tertentu
4. **Game Loop**: Menjalankan game selama pemain masih hidup atau belum menang
5. **Menu Program**: Menampilkan menu hingga pengguna memilih untuk keluar

---

## Perbandingan For Loop dan While Loop

| Aspek | For Loop | While Loop |
|-------|----------|------------|
| Jumlah Iterasi | Sudah diketahui di awal | Tidak diketahui, bergantung kondisi |
| Struktur | `for i := 0; i < n; i++` | `for kondisi` |
| Kasus Penggunaan | Iterasi array, deret bilangan | Validasi, pencarian, perhitungan iteratif |

---

## Contoh Soal dan Pembahasan

### Soal 1: Deret Faktorial

**Deskripsi:**
Buatlah program yang menampilkan deret bilangan faktorial dari suatu bilangan.

**Input:** Sebuah bilangan bulat non-negatif `n`

**Output:** Deret bilangan faktorial dalam format perkalian

**Contoh:**

| Input | Output |
|-------|--------|
| 0 | 1 |
| 5 | 5 x 4 x 3 x 2 x 1 |
| 10 | 10 x 9 x 8 x 7 x 6 x 5 x 4 x 3 x 2 x 1 |

**Kode Program:**
```go
package main
import "fmt"

func main() {
    var n, j int
    fmt.Scan(&n)
    
    j = n
    for j > 1 {
        fmt.Print(j, " x ")
        j = j - 1
    }
    fmt.Println(1)
}
```

**Penjelasan:**
- Simpan nilai `n` ke variabel `j` sebagai counter
- Loop berjalan selama `j > 1`
- Cetak nilai `j` diikuti tanda " x "
- Kurangi `j` setiap iterasi
- Setelah loop selesai, cetak angka 1 (karena faktorial selalu diakhiri dengan x 1)
- Untuk `n = 0` atau `n = 1`, loop tidak dijalankan dan langsung mencetak 1

---

### Soal 2: Sistem Login Sederhana

**Deskripsi:**
Buatlah program untuk login ke dalam aplikasi dengan token valid "12345abcde". Program akan terus meminta token hingga token yang benar dimasukkan.

**Input:** String token (berulang hingga benar)

**Output:** "Selamat Anda berhasil login" ketika token benar

**Contoh:**

| Input | Output |
|-------|--------|
| Qwe12312<br>231234<br>13213<br>123lijwe<br>12345abcde | Selamat Anda berhasil login |
| 12345abcde | Selamat Anda berhasil login |

**Kode Program:**
```go
package main
import "fmt"

func main() {
    var token string
    
    fmt.Scan(&token)
    for token != "12345abcde" {
        fmt.Scan(&token)
    }
    
    fmt.Println("Selamat Anda berhasil login")
}
```

**Penjelasan:**
- Baca input token pertama kali
- Loop berjalan selama token tidak sama dengan "12345abcde"
- Di dalam loop, terus minta input token baru
- Ketika token benar, kondisi menjadi `false` dan loop berhenti
- Tampilkan pesan sukses setelah keluar dari loop

---

### Soal 3: Deret Fibonacci

**Deskripsi:**
Buatlah program yang mencetak N bilangan pertama dalam deret Fibonacci.

**Input:** Bilangan bulat positif `N` (N ≥ 2)

**Output:** N bilangan pertama dari deret Fibonacci

**Contoh:**

| Input | Output |
|-------|--------|
| 5 | 0 1 1 2 3 |
| 2 | 0 1 |
| 10 | 0 1 1 2 3 5 8 13 21 34 |

**Kode Program:**
```go
package main
import "fmt"

func main() {
    var N, s1, s2, j, temp int
    fmt.Scan(&N)
    
    s1 = 0
    s2 = 1
    j = 0
    
    for j < N {
        fmt.Print(s1, " ")
        temp = s1 + s2
        s1 = s2
        s2 = temp
        j = j + 1
    }
}
```

**Penjelasan:**
- `s1` dan `s2` menyimpan dua bilangan Fibonacci sebelumnya (dimulai dari 0 dan 1)
- `j` sebagai counter untuk menghitung berapa bilangan yang sudah dicetak
- Loop berjalan selama `j < N`
- Setiap iterasi:
  - Cetak nilai `s1` (bilangan Fibonacci saat ini)
  - Hitung bilangan Fibonacci berikutnya: `temp = s1 + s2`
  - Geser nilai: `s1` menjadi `s2`, `s2` menjadi `temp`
  - Increment counter `j`
- Proses berlanjut hingga N bilangan tercetak

---

## Penutup

While loop adalah alat yang sangat powerful dalam pemrograman, terutama ketika jumlah iterasi tidak diketahui sejak awal. Kunci dari penggunaan while loop yang efektif adalah memastikan bahwa kondisi perulangan pada akhirnya akan menjadi `false`, sehingga program dapat berjalan dengan baik tanpa terjebak dalam infinite loop.

Dengan memahami konsep dan implementasi while loop melalui contoh-contoh di atas, Anda akan memiliki fleksibilitas lebih dalam menyelesaikan berbagai permasalahan pemrograman yang kompleks.
## Pengantar Perulangan Repeat-Until

Pada modul sebelumnya, kita telah mempelajari while loop sebagai salah satu bentuk perulangan dengan kondisi. Kali ini kita akan mempelajari bentuk perulangan lainnya yang sangat mirip, yaitu **repeat-until**. Kedua jenis perulangan ini sama-sama berbasis kondisi, namun memiliki perbedaan mendasar dalam cara kerja dan penggunaannya.

Perbedaan utama terletak pada **jenis kondisi yang digunakan**:
- **While loop** menggunakan **kondisi perulangan** (kapan loop harus terus berjalan)
- **Repeat-until** menggunakan **kondisi berhenti** (kapan loop harus dihentikan)

Kedua kondisi ini memiliki hubungan komplemen. Jika kita tahu kondisi perulangannya, maka kondisi berhentinya adalah negasi atau kebalikannya, dan begitu pula sebaliknya.

Mari kita lihat beberapa contoh untuk memahami konsep ini:

**Contoh 1: Menulis dengan Pena**
- While loop: "Menulis teks tertentu **selama** tinta pena masih ada"
- Repeat-until: "Menulis teks tertentu **sampai** tinta pena habis"

Kondisi "tinta pena masih ada" adalah komplemen dari "tinta pena habis".

**Contoh 2: Makan**
- While loop: "Saya makan suap demi suap **selama** saya masih lapar"
- Repeat-until: "Saya makan suap demi suap **sampai** saya merasa kenyang"

Kondisi "masih lapar" adalah komplemen dari "merasa kenyang".

---

## Karakteristik Repeat-Until

Repeat-until memiliki struktur yang berbeda dengan while loop dalam urutan eksekusi:

### Komponen Repeat-Until

1. **Aksi**
   - Merupakan kumpulan instruksi yang akan diulang
   - **Penting:** Aksi minimal dijalankan **satu kali** sebelum kondisi diperiksa
   - Inilah perbedaan utama dengan while loop yang mungkin tidak mengeksekusi aksi sama sekali jika kondisi awal sudah false

2. **Kondisi Berhenti**
   - Kondisi yang menentukan kapan perulangan harus dihentikan
   - Perulangan berlanjut selama kondisi bernilai `false`
   - Perulangan berhenti ketika kondisi bernilai `true`

### Perbedaan dengan While Loop

| Aspek | While Loop | Repeat-Until |
|-------|------------|--------------|
| Pengecekan kondisi | Di awal (sebelum aksi) | Di akhir (setelah aksi) |
| Jenis kondisi | Kondisi perulangan | Kondisi berhenti |
| Eksekusi minimal | 0 kali (mungkin tidak dijalankan) | 1 kali (pasti dijalankan minimal sekali) |
| Kata kunci | `while` (kondisi perulangan) | `until` (kondisi berhenti) |

---

## Sintaks Repeat-Until

Dalam pseudocode, penulisan repeat-until menggunakan kata kunci `repeat` dan `until`:

```
repeat
    // aksi yang akan diulang
until kondisi_berhenti
```

Namun dalam bahasa Go, tidak ada implementasi eksplisit untuk repeat-until. Kita perlu menggunakan pendekatan khusus dengan for loop:

```go
for kondisi := false; !kondisi; {
    // aksi yang akan diulang
    kondisi = // update nilai kondisi
}
```

Perhatikan bahwa:
- Kondisi diinisialisasi dengan `false` di awal
- Loop berjalan selama `!kondisi` (not kondisi) bernilai true
- Kondisi di-update di dalam body loop

---

## Contoh Implementasi Sederhana

### Contoh 1: Sistem Login

Program untuk mengecek username dan password. Program akan terus meminta input hingga username "admin" dan password "admin12345" dimasukkan dengan benar.

```go
package main
import "fmt"

func main() {
    var usr, pwd string
    var kondisi bool
    
    for kondisi = false; !kondisi; {
        fmt.Scan(&usr, &pwd)
        kondisi = usr == "admin" && pwd == "admin12345"
    }
    
    fmt.Println("Selamat, Anda berhasil login")
}
```

**Cara kerja:**
- Loop dimulai dengan `kondisi = false`
- Program membaca input username dan password
- Kondisi berhenti dicek: apakah username = "admin" DAN password = "admin12345"?
- Jika belum benar, loop akan berulang dan meminta input lagi
- Jika sudah benar, kondisi menjadi `true` dan loop berhenti

**Contoh eksekusi:**
```
Input: user admin
Input: admin admin
Input: admin123 admin123
Input: admin admin12345
Output: Selamat, Anda berhasil login
```

---

## Contoh Implementasi Lanjutan

### Deret Fibonacci dengan Batas Maksimal

Program untuk mencetak deret Fibonacci hingga nilai melebihi batas maksimal tertentu:

```go
package main
import "fmt"

func main() {
    maxF := 100
    f0 := 0
    f1 := 1
    f2 := 1
    
    fmt.Println("Bilangan pertama:", f1)
    
    for selesai := false; !selesai; {
        f0 = f1
        f1 = f2
        f2 = f1 + f0
        fmt.Println("Bilangan berikutnya:", f1)
        selesai = f2 > maxF
    }
}
```

**Cara kerja:**
- Inisialisasi nilai awal Fibonacci: `f0=0`, `f1=1`, `f2=1`
- Cetak bilangan pertama
- Loop dimulai dan pasti dijalankan minimal sekali
- Hitung bilangan Fibonacci berikutnya dengan menjumlahkan dua bilangan sebelumnya
- Cek kondisi berhenti: apakah `f2 > maxF`?
- Loop berhenti ketika bilangan berikutnya melebihi nilai maksimal

---

## Hal Penting: Perbedaan Eksekusi Minimal

Perhatikan contoh penting ini yang menunjukkan perbedaan mendasar antara while loop dan repeat-until:

### Menggunakan Repeat-Until
```go
maxF := 0  // nilai maksimal 0
f1 := 1
fmt.Println("Bilangan pertama:", f1)

for selesai := false; !selesai; {
    // kode fibonacci...
    selesai = f2 > maxF
}
```
**Hasil:** Program tetap mencetak minimal satu bilangan, meskipun `maxF = 0`

### Menggunakan While Loop
```go
maxF := 0  // nilai maksimal 0
f1 := 1
fmt.Println("Bilangan pertama:", f1)

for f2 <= maxF {
    // kode fibonacci...
}
```
**Hasil:** Loop tidak dijalankan sama sekali karena kondisi awal sudah false

Ini adalah perbedaan krusial: **repeat-until selalu mengeksekusi body minimal satu kali**, sedangkan **while loop mungkin tidak mengeksekusi body sama sekali**.

---

## Kapan Menggunakan Repeat-Until?

Repeat-until sangat cocok digunakan dalam situasi berikut:

1. **Validasi Input yang Pasti Perlu Dijalankan**
   - Meminta input dari pengguna yang pasti harus dilakukan minimal sekali
   - Contoh: form login, menu pilihan

2. **Proses yang Harus Dilakukan Dulu Baru Dicek**
   - Situasi di mana kita perlu melakukan aksi terlebih dahulu, baru kemudian mengecek apakah perlu diulang
   - Contoh: game loop (jalankan satu turn, cek apakah game selesai)

3. **Menu Program**
   - Menampilkan menu dan memproses pilihan, baru kemudian cek apakah user ingin keluar

---

## Contoh Soal dan Pembahasan

### Soal 1: Mencetak Kata Berulang

**Deskripsi:**
Buatlah program yang menerima input kata dan jumlah pengulangan, kemudian mencetak kata tersebut sesuai jumlah yang diminta.

**Input:** Kata (string) dan jumlah pengulangan (integer)

**Output:** Kata yang dicetak sebanyak jumlah pengulangan

**Contoh:**

| Input | Output |
|-------|--------|
| pagi 3 | pagi<br>pagi<br>pagi |
| kursi 5 | kursi<br>kursi<br>kursi<br>kursi<br>kursi |

**Kode Program:**
```go
package main
import "fmt"

func main() {
    var word string
    var repetitions int
    fmt.Scan(&word, &repetitions)
    
    counter := 0
    for done := false; !done; {
        fmt.Println(word)
        counter++
        done = (counter >= repetitions)
    }
}
```

**Penjelasan:**
- Baca kata dan jumlah pengulangan dari input
- Inisialisasi `counter = 0` untuk menghitung sudah berapa kali kata dicetak
- Loop dimulai dengan `done = false`
- Cetak kata, tambah counter
- Cek kondisi berhenti: apakah `counter >= repetitions`?
- Loop berhenti ketika jumlah pencetakan sudah mencapai target

---

### Soal 2: Validasi Bilangan Bulat Positif

**Deskripsi:**
Buatlah program yang meminta pengguna memasukkan bilangan bulat positif. Program akan terus meminta input hingga bilangan yang dimasukkan adalah bilangan bulat positif.

**Input:** Bilangan integer (berulang hingga positif)

**Output:** Konfirmasi bahwa bilangan yang dimasukkan adalah bilangan bulat positif

**Contoh:**

| Input | Output |
|-------|--------|
| -5<br>-2<br>-1<br>0<br>5 | 5 adalah bilangan bulat positif |
| 17 | 17 adalah bilangan bulat positif |

**Kode Program:**
```go
package main
import "fmt"

func main() {
    var number int
    var continueLoop bool
    
    for continueLoop = true; continueLoop; {
        fmt.Scan(&number)
        continueLoop = number <= 0
    }
    
    fmt.Printf("%d adalah bilangan bulat positif\n", number)
}
```

**Penjelasan:**
- Inisialisasi `continueLoop = true` agar loop pasti dijalankan minimal sekali
- Baca input bilangan
- Update kondisi: `continueLoop = number <= 0`
- Jika bilangan masih <= 0, loop berlanjut
- Jika bilangan > 0, `continueLoop = false` dan loop berhenti
- Tampilkan konfirmasi

---

### Soal 3: Cek Kelipatan dengan Pengurangan

**Deskripsi:**
Buatlah program untuk mengecek apakah suatu bilangan X merupakan kelipatan dari bilangan Y dengan cara mengurangi X dengan Y secara berulang hingga X <= 0.

**Input:** Dua bilangan bulat positif X dan Y

**Output:** 
- Hasil pengurangan setiap iterasi
- `true` jika X adalah kelipatan Y (hasil akhir = 0)
- `false` jika X bukan kelipatan Y (hasil akhir < 0)

**Contoh:**

| Input | Output |
|-------|--------|
| 5 2 | 3<br>1<br>-1<br>false |
| 15 3 | 12<br>9<br>6<br>3<br>0<br>true |
| 25 5 | 20<br>15<br>10<br>5<br>0<br>true |

**Kode Program:**
```go
package main
import "fmt"

func main() {
    var x, y int
    var selesai bool
    
    fmt.Scan(&x, &y)
    
    for selesai = false; !selesai; {
        x = x - y
        fmt.Println(x)
        selesai = x <= 0
    }
    
    fmt.Println(x == 0)
}
```

**Penjelasan:**
- Baca nilai X dan Y
- Loop dimulai dengan `selesai = false`
- Kurangi X dengan Y
- Cetak hasil pengurangan
- Cek kondisi berhenti: apakah `x <= 0`?
- Setelah loop selesai, cek apakah `x == 0`:
  - Jika `x == 0`, berarti X adalah kelipatan Y → cetak `true`
  - Jika `x < 0`, berarti X bukan kelipatan Y → cetak `false`

---

## Penutup

Repeat-until adalah bentuk perulangan yang sangat berguna ketika kita perlu memastikan bahwa suatu aksi dijalankan minimal satu kali sebelum kondisi diperiksa. Perbedaan mendasar dengan while loop terletak pada waktu pengecekan kondisi dan jenis kondisi yang digunakan.

Memahami kapan menggunakan while loop dan kapan menggunakan repeat-until akan membantu Anda menulis kode yang lebih efisien dan mudah dipahami. Ingat: gunakan repeat-until ketika Anda yakin bahwa aksi harus dilakukan minimal satu kali tanpa pengecekan kondisi terlebih dahulu.
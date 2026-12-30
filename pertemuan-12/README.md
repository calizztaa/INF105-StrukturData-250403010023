# INF105-StrukturData-250403010023

### A. Identitas Mahasiswa
- Nama:ZAHRA ANINDYA CALISTA
- NIM: 250403010023
- Kelas:A

## Screenshot Hasil Praktikum

### Hasil Eksekusi Program
![Screenshot Program](hasil_eksekusi_program.png)

### Hasil Pengujian Unittest
![Screenshot Unittest](hasil_unittest.png)
    
### JAWABAN ANALISIS

1. Mengapa Binary Heap sangat ideal diimplementasikan menggunakan Array 1 Dimensi dibandingkan menggunakan Linked List atau Node seperti pada BST?**

Binary Heap lebih cocok menggunakan Array 1 Dimensi karena memiliki struktur Complete Binary Tree, yaitu pohon yang setiap levelnya terisi penuh kecuali mungkin level terakhir. Posisi parent dan child dapat diketahui melalui indeks array, sehingga tidak membutuhkan pointer seperti pada Linked List atau BST.

Selain itu, penggunaan array lebih sederhana, hemat memori, dan memudahkan proses pengaksesan elemen.

2. Analisis Proses Insert dan Extract pada Max-Heap**

Diketahui Max-Heap awal:

`[90, 80, 70, 30, 10, 60, 50]`

Proses insert(95):

- Nilai 95 dimasukkan ke posisi terakhir.
- Array menjadi `[90, 80, 70, 30, 10, 60, 50, 95]`.
- Nilai 95 ditukar dengan parent 30.
- Array menjadi `[90, 80, 70, 95, 10, 60, 50, 30]`.
- Nilai 95 ditukar dengan parent 80.
- Array menjadi `[90, 95, 70, 80, 10, 60, 50, 30]`.
- Nilai 95 ditukar dengan parent 90.
- Hasil akhir: `[95, 90, 70, 80, 10, 60, 50, 30]`.

Proses extract_max():

- Nilai terbesar yaitu 95 diambil dari root.
- Elemen terakhir yaitu 30 dipindahkan ke root.
- Array menjadi `[30, 90, 70, 80, 10, 60, 50]`.
- Nilai 30 ditukar dengan 90.
- Array menjadi `[90, 30, 70, 80, 10, 60, 50]`.
- Nilai 30 ditukar dengan 80.
- Hasil akhir: `[90, 80, 70, 30, 10, 60, 50]`.

3. Mengapa atribut _counter diperlukan dalam TaskPriorityQueue?**

Atribut _counter digunakan untuk menjaga urutan masuk tugas ketika terdapat dua atau lebih tugas dengan prioritas yang sama.

Dengan menggunakan tuple `(priority, counter, task_name)`, tugas yang masuk lebih dahulu akan dieksekusi lebih dahulu jika memiliki nilai prioritas yang sama.

Jika tidak menggunakan `_counter`, urutan tugas dengan prioritas sama bisa ditentukan berdasarkan nama tugas, bukan berdasarkan urutan kedatangannya. Hal ini membuat sistem antrean tidak berjalan sesuai prinsip FIFO (First In First Out).

## G. Studi Kasus: Sistem Antrean Triage IGD

### Tahap 1: Unplugged Heap Tracing

Pada studi kasus ini digunakan Min-Heap untuk mengatur antrean pasien berdasarkan tingkat keparahan. Semakin kecil angka prioritas, semakin tinggi tingkat prioritas pasien. Jika terdapat pasien dengan prioritas sama, pasien yang datang lebih dahulu akan dilayani terlebih dahulu menggunakan atribut counter.

**1. Proses memasukkan pasien 1 sampai 5**

Data pasien yang dimasukkan:

1. (3, "Andi - Demam Tinggi")
2. (5, "Budi - Flu Ringan")
3. (1, "Citra - Serangan Jantung")
4. (2, "Deni - Patah Tulang")
5. (4, "Eka - Luka Ringan")

Hasil perubahan array setiap proses insert:

- Insert Andi: `[Andi]`
- Insert Budi: `[Andi, Budi]`
- Insert Citra: `[Citra, Budi, Andi]`
- Insert Deni: `[Citra, Deni, Andi, Budi]`
- Insert Eka: `[Citra, Deni, Andi, Budi, Eka]`

Array akhir setelah lima pasien dimasukkan:

`[Citra, Deni, Andi, Budi, Eka]`

**2. Memasukkan pasien keenam**

Pasien keenam adalah Fajar dengan prioritas 1 (Sesak Napas Berat).

Setelah Fajar dimasukkan, array menjadi:

`[Citra, Deni, Fajar, Budi, Eka, Andi]`

Fajar berada pada indeks 2 karena memiliki prioritas yang sama dengan Citra, tetapi counter Fajar lebih besar. Oleh karena itu, Fajar tidak menggeser Citra dari root karena Citra datang lebih dahulu.

**3. Proses extract_min() sebanyak dua kali**

Extract pertama:
- Pasien yang keluar adalah Citra.
- Elemen terakhir, yaitu Andi, dipindahkan ke root.
- Andi dibandingkan dengan Deni dan Fajar.
- Fajar memiliki prioritas lebih tinggi sehingga ditukar dengan Andi.

Array setelah heapify down:

`[Fajar, Deni, Andi, Budi, Eka]`

Extract kedua:
- Pasien yang keluar adalah Fajar.
- Elemen terakhir, yaitu Eka, dipindahkan ke root.
- Eka dibandingkan dengan Deni dan Andi.
- Deni memiliki prioritas lebih tinggi sehingga ditukar dengan Eka.

Array setelah heapify down:

`[Deni, Eka, Andi, Budi]`

Jadi, dua pasien yang dilayani terlebih dahulu adalah Citra dan Fajar.

### Tahap 2: Diskusi dan Audit Bug Logika

**1. Jika indeks Fajar berada di indeks ke-4, tentukan indeks Parent, Left Child, dan Right Child menggunakan rumus 0-based index.**

Diketahui indeks Fajar adalah 4.

Rumus:
- Parent = (i - 1) // 2
- Left Child = 2 × i + 1
- Right Child = 2 × i + 2

Perhitungan:
- Parent = (4 - 1) // 2 = 1
- Left Child = 2 × 4 + 1 = 9
- Right Child = 2 × 4 + 2 = 10

Jadi, indeks Parent adalah 1, Left Child adalah 9, dan Right Child adalah 10.

**2. Mengapa saat extract_min() elemen terakhir dipindahkan ke indeks 0 lalu dilakukan sift-down?**

Karena Binary Heap harus tetap memiliki bentuk Complete Binary Tree. Dengan memindahkan elemen terakhir ke indeks 0, bentuk pohon tetap terjaga tanpa ada celah pada array.

Setelah itu dilakukan sift-down untuk mengembalikan aturan Min-Heap, yaitu nilai prioritas terkecil harus berada di root.

Jika indeks 0 langsung dihapus dan semua elemen digeser ke kiri, proses penghapusan akan membutuhkan banyak pergeseran elemen dan membuat proses menjadi kurang efisien.

### Tahap 3: Simulasi Python dan Live Pitching

Pada tahap ini, program menggunakan kelas TaskPriorityQueue dari praktikum dengan tambahan fitur `peek_next_patient()`.

Fitur tersebut digunakan untuk melihat pasien dengan prioritas tertinggi tanpa menghapusnya dari antrean.

Hasil simulasi berdasarkan data keenam pasien:

1. Citra - Serangan Jantung (Prioritas 1)
2. Fajar - Sesak Napas Berat (Prioritas 1)
3. Deni - Patah Tulang (Prioritas 2)
4. Andi - Demam Tinggi (Prioritas 3)
5. Eka - Luka Ringan (Prioritas 4)
6. Budi - Flu Ringan (Prioritas 5)

Urutan tersebut menunjukkan bahwa pasien dengan tingkat keparahan lebih tinggi akan diprioritaskan terlebih dahulu. Jika prioritasnya sama, pasien yang datang lebih awal akan dilayani terlebih dahulu.

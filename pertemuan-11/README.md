# INF105-StrukturData-250403010023

## Identitas Mahasiswa

- Nama:ZAHRA ANINDYA CALISTA
- NIM:250403010023
- Kelas:A

## Screenshot Hasil Praktikum

### Hasil Eksekusi Program
![Screenshot Program](hasil_program.png)

### Hasil Pengujian Unittest
![Screenshot Unittest](hasil_unittest.png)

### Jawaban Analisis

## Analisis 1

Perhatikan matriks hasil cetakan Anda untuk graf tak berarah (undirected). Pola simetri apa yang terlihat terhadap diagonal utama matriks? Mengapa pola tersebut berubah jika parameter directed=True diaktifkan?

Pada graf tak berarah (undirected graph), matriks memiliki pola simetri terhadap diagonal utama. Artinya, nilai pada posisi baris ke-i dan kolom ke-j akan sama dengan nilai pada posisi baris ke-j dan kolom ke-i. Hal ini terjadi karena hubungan antarsimpul berlaku dua arah. Jika simpul A terhubung dengan simpul B, maka simpul B juga terhubung dengan simpul A.

Namun, ketika parameter directed=True diaktifkan, pola simetri tersebut tidak berlaku lagi. Hal ini karena graf berarah (directed graph) memiliki hubungan satu arah. Jika terdapat sisi dari simpul A menuju B, belum tentu terdapat sisi dari B menuju A. Oleh karena itu, nilai matriks pada kedua posisi tersebut dapat berbeda.

## Analisis 2

Perintah visited.add(neighbor) harus dijalankan saat simpul dimasukkan ke dalam antrean (enqueue) agar simpul tersebut tidak dimasukkan berulang kali oleh simpul lain yang memiliki hubungan dengannya. Jika penandaan baru dilakukan saat simpul dikeluarkan (dequeue), simpul yang sama dapat masuk ke dalam antrean beberapa kali sebelum sempat diproses. Hal tersebut dapat menyebabkan proses penelusuran menjadi tidak efisien dan menambah penggunaan memori. Dengan menandai simpul sejak dimasukkan ke dalam antrean, setiap simpul cukup dikunjungi dan diproses satu kali sehingga proses BFS lebih teratur.

## Analisis 3

BFS menjamin ditemukannya jalur terpendek karena proses penelusurannya dilakukan secara bertingkat, mulai dari simpul yang paling dekat dengan simpul awal. BFS akan memeriksa semua simpul yang memiliki jarak satu sisi terlebih dahulu, kemudian dilanjutkan ke jarak dua sisi, dan seterusnya. Dengan cara tersebut, jalur yang memiliki jumlah sisi paling sedikit akan ditemukan terlebih dahulu.

Sementara itu, DFS melakukan penelusuran dengan cara mengikuti satu jalur sedalam mungkin sebelum kembali untuk mencoba jalur lainnya. Oleh karena itu, DFS bisa menemukan jalur yang lebih panjang terlebih dahulu meskipun terdapat jalur lain dengan jumlah sisi yang lebih sedikit. Jadi, DFS tidak menjamin hasil jalur terpendek, sedangkan BFS dapat menjaminnya pada graf tanpa bobot.



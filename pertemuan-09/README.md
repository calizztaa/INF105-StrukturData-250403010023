# INF105-StrukturData-250403010023

## Identitas Mahasiswa

- Nama:ZAHRA ANINDYA CALISTA
- NIM:250403010023
- Kelas:A

## Deskripsi Praktikum

Praktikum ini membahas implementasi Binary Tree, 
DFS (Depth First Search), BFS (Breadth First Search), 
rekonstruksi Binary Tree, dan pengujian program menggunakan Unit Testing.

## Hasil Pengujian

### Tugas 1 – Implementasi Binary Tree

Hasil pengujian menunjukkan:
- Tinggi Pohon: 2
- Jumlah Node: 6
- Jumlah Leaf: 3

### Tugas 2 – DFS dan Perhitungan Ukuran Direktori

Hasil traversal:
- Pre-Order: A, B, D, E, C, F
- In-Order: D, B, E, A, C, F
- Post-Order: D, E, B, F, C, A

Total Ukuran Direktori: 18000 KB

### Tugas 3 – BFS dan Rekonstruksi Binary Tree

Hasil pengujian:
- Level-Order: A, B, C, D, E, F
- Reconstructed Post-Order: D, E, B, F, C, A

### Tugas 4 – Unit Testing

Pengujian menggunakan unittest menghasilkan:
- test_bfs_traversal: OK
- test_dfs_traversals: OK
- test_structural_properties: OK
- test_tree_reconstruction: OK

Total pengujian: 4 tests
Status: OK

## Dokumentasi Hasil Program

![Hasil Eksekusi Program](./hasil_eksekusi_program.png)

![Hasil Unit Testing](./hasil_unittest.png)

## Jawaban Analisis

### Analisis 1 – Klasifikasi Binary Tree

Berdasarkan struktur pohon pada praktikum, pohon tersebut bukan termasuk Full Binary Tree karena terdapat node C yang hanya memiliki satu anak. Pohon tersebut juga bukan Complete Binary Tree karena susunan node pada level terakhir tidak terisi secara berurutan dari kiri ke kanan. Selain itu, pohon tersebut bukan Perfect Binary Tree karena tidak semua node internal memiliki dua anak. Pohon ini juga bukan Skewed Binary Tree karena terdapat node yang memiliki dua anak.

Jadi, pohon tersebut tidak termasuk ke dalam keempat jenis Binary Tree tersebut.

### Analisis 2 – Penggunaan Post-Order Traversal

Post-Order Traversal lebih tepat digunakan untuk proses penghapusan direktori maupun perhitungan ukuran direktori karena traversal ini mengunjungi anak terlebih dahulu sebelum mengunjungi induknya.

Dalam penghapusan direktori, file dan subdirektori harus diproses terlebih dahulu sebelum direktori induknya dihapus. Sementara itu, dalam perhitungan ukuran direktori, ukuran seluruh file dan subdirektori perlu dihitung terlebih dahulu agar total ukuran direktori induk dapat diperoleh dengan benar.

Jika menggunakan Pre-Order, node induk dikunjungi terlebih dahulu sebelum anak-anaknya sehingga kurang sesuai untuk proses tersebut.

### Analisis 3 – Rekonstruksi Binary Tree

Pre-Order dan Post-Order saja tidak selalu dapat digunakan untuk membangun Binary Tree secara unik. Hal ini karena posisi anak pada suatu node dapat menjadi ambigu, terutama jika node hanya memiliki satu anak.

Contohnya, terdapat dua pohon berbeda:

- Pohon pertama: A memiliki anak kiri B.
- Pohon kedua: A memiliki anak kanan B.

Kedua pohon tersebut memiliki hasil Pre-Order yang sama, yaitu A, B, dan hasil Post-Order yang sama, yaitu B, A.

Dengan demikian, diperlukan informasi tambahan, seperti In-Order Traversal, agar struktur Binary Tree dapat direkonstruksi dengan lebih tepat.


# INF105-StrukturData-250403010023

## Identitas Mahasiswa

- Nama:ZAHRA ANINDYA CALISTA
- NIM:250403010023
- Kelas:A

## Screenshot Hasil Praktikum

### Hasil Eksekusi Program
![Screenshot Program](hasil_eksekusi_program.png)

### Hasil Pengujian Unittest
![Screenshot Unittest](hasil_test_program.png)

## Jawaban Analisis

## Analisis 1

Operasi `inorder_traversal()` menghasilkan urutan data dari kecil ke besar karena Binary Search Tree memiliki aturan bahwa nilai pada subtree kiri lebih kecil daripada root, sedangkan nilai pada subtree kanan lebih besar daripada root. Proses inorder dilakukan dengan mengunjungi subtree kiri terlebih dahulu, kemudian root, dan terakhir subtree kanan (Left-Node-Right). Dengan cara tersebut, semua nilai akan ditampilkan secara berurutan dari yang terkecil hingga terbesar, meskipun urutan penyisipan datanya berbeda-beda.

## Analisis 2

In-Order Predecessor merupakan simpul dengan nilai terbesar pada subtree kiri dari simpul yang akan dihapus. Penggunaan In-Order Predecessor dapat menjaga aturan Binary Search Tree karena nilainya lebih besar dari semua nilai di subtree kiri lainnya dan lebih kecil dari nilai-nilai pada subtree kanan.
Oleh karena itu, simpul tersebut dapat menggantikan posisi simpul yang memiliki dua anak tanpa merusak aturan pengurutan pada BST.

## Analisis 3

Red-Black Tree lebih sering digunakan pada pustaka standar seperti `std::map` di C++ dan `TreeMap` di Java karena proses penyeimbangannya tidak terlalu sering melakukan rotasi dibandingkan AVL Tree.
AVL Tree memang memiliki pencarian yang sedikit lebih cepat karena bentuk pohonnya lebih seimbang. Namun, Red-Black Tree lebih efisien untuk operasi penyisipan dan penghapusan data yang sering dilakukan. Oleh karena itu, Red-Black Tree dianggap lebih cocok untuk penyimpanan key-value secara umum.

# Implementasi Compiler Sederhana Menggunakan Regex pada Struktur Switch-Case

## 1. Pendahuluan

Implementasi ini merupakan simulasi sederhana dari proses kerja sebuah compiler yang menerjemahkan struktur **switch-case** menjadi **Three Address Code (TAC)** sebagai bentuk *intermediate representation*. Tujuan utama implementasi ini adalah memberikan gambaran mengenai tahapan dasar dalam proses kompilasi tanpa membangun parser yang kompleks.

Berbeda dengan compiler sesungguhnya yang umumnya menggunakan *lexer* dan *parser* berbasis Context Free Grammar (CFG), implementasi ini memanfaatkan **Regular Expression (Regex)** untuk mengenali pola-pola tertentu pada source code sehingga proses parsing menjadi lebih sederhana.

---

# 2. Alur Kerja Compiler

Proses kompilasi pada implementasi ini terdiri dari tiga tahapan utama.

```
Source Code
      │
      ▼
Lexical Analysis
      │
      ▼
Syntax Analysis
      │
      ▼
Three Address Code (TAC)
```

Setiap tahapan memiliki fungsi yang berbeda dalam mengubah kode sumber menjadi representasi intermediate.

---

# 3. Lexical Analysis

Tahap pertama adalah **Lexical Analysis** atau proses tokenisasi.

Pada tahap ini, compiler membaca seluruh source code kemudian memecahnya menjadi sekumpulan token. Token merupakan unit terkecil yang memiliki makna dalam bahasa pemrograman, seperti keyword, identifier, angka, operator, maupun simbol.

Regex digunakan untuk mengenali berbagai jenis token, antara lain:

| Jenis Token | Contoh |
|--------------|---------|
| Keyword | switch, case, default, break |
| Identifier | nilai, grade |
| Number | 15, 30, 45 |
| Operator | =, == |
| Symbol | { } ( ) : ; |

Hasil dari proses ini berupa daftar token yang selanjutnya digunakan pada tahap analisis sintaks.

---

# 4. Syntax Analysis

Tahap berikutnya adalah **Syntax Analysis**, yaitu proses mengenali struktur program berdasarkan token yang telah diperoleh.

Pada implementasi ini, Regex digunakan untuk mengekstrak beberapa informasi penting, yaitu:

- Variabel yang digunakan pada pernyataan `switch`.
- Seluruh pasangan `case` beserta isi bloknya.
- Blok `default` apabila tersedia.

Setelah proses ini selesai, compiler telah mengetahui seluruh percabangan yang terdapat pada struktur `switch-case`.

---

# 5. Intermediate Code Generation

Tahap terakhir adalah **Intermediate Code Generation**.

Pada tahap ini, struktur `switch-case` diterjemahkan menjadi bentuk **Three Address Code (TAC)**.

Alih-alih menggunakan struktur `switch`, compiler menghasilkan serangkaian instruksi perbandingan yang diikuti oleh operasi lompatan (*jump instruction*) menuju label tertentu.

Setiap `case` akan memiliki label tersendiri, sedangkan seluruh percabangan akan berakhir pada satu label akhir (*end label*). Jika tidak ada kondisi yang sesuai, alur program akan diarahkan menuju blok `default`.

Pendekatan ini menyerupai cara compiler menerjemahkan struktur percabangan tingkat tinggi menjadi representasi yang lebih sederhana sebelum menghasilkan kode mesin.

---

# 6. Konsep Label pada TAC

Dalam Three Address Code, label digunakan sebagai penanda lokasi tujuan lompatan (*jump target*).

Secara umum terdapat dua jenis label:

- **Label Case**, yaitu label yang mewakili setiap blok `case`.
- **Label End**, yaitu label yang menandai akhir dari seluruh proses percabangan.

Dengan adanya label, alur eksekusi dapat berpindah langsung ke blok program yang sesuai berdasarkan hasil evaluasi kondisi.

---

# 7. Alur Eksekusi TAC

Secara konseptual, proses eksekusi TAC dapat digambarkan sebagai berikut.

```
          switch(variable)
                 │
      ┌──────────┼──────────┐
      │          │          │
   Case 1     Case 2     Case 3
      │          │          │
      ▼          ▼          ▼
 Instruksi   Instruksi   Instruksi
      │          │          │
      └──────────┼──────────┘
                 │
             End Label
```

Apabila nilai variabel tidak sesuai dengan seluruh `case`, maka alur akan berpindah menuju blok `default` sebelum akhirnya mencapai label akhir.

---

# 8. Pengujian

Pengujian dilakukan dengan menggunakan beberapa nilai `case` yang berbeda untuk memastikan bahwa proses parsing menggunakan Regex tetap dapat mengenali seluruh struktur program.

Selain itu, perubahan jumlah `case` tidak memerlukan perubahan pada algoritma utama karena seluruh blok `case` dikenali secara dinamis melalui pola Regex.

Hasil pengujian menunjukkan bahwa compiler mampu:

- Mengenali variabel pada `switch`.
- Mengenali seluruh blok `case`.
- Mengenali blok `default`.
- Menghasilkan Three Address Code sesuai struktur program.

---

# 9. Kelebihan Implementasi

Beberapa kelebihan dari implementasi ini antara lain:

- Struktur program sederhana dan mudah dipahami.
- Regex mampu mempercepat proses parsing untuk kasus sederhana.
- Jumlah `case` dapat bertambah tanpa mengubah algoritma utama.
- Berhasil menghasilkan Intermediate Representation berupa Three Address Code.
- Cocok digunakan sebagai media pembelajaran konsep dasar compiler.

---

# 10. Keterbatasan Implementasi

Karena bersifat simulasi, implementasi ini masih memiliki beberapa keterbatasan, di antaranya:

- Hanya mendukung satu struktur `switch`.
- Nilai pada `case` dibatasi pada bentuk numerik sederhana.
- Belum mendukung nested switch.
- Belum mendukung ekspresi kompleks di dalam `case`.
- Belum melakukan optimisasi kode.
- Belum menghasilkan kode mesin (Machine Code).
- Three Address Code yang dihasilkan masih berupa representasi teks dan belum dieksekusi oleh interpreter.

---

# 11. Kesimpulan

Implementasi compiler sederhana ini berhasil mensimulasikan tiga tahapan dasar proses kompilasi, yaitu **Lexical Analysis**, **Syntax Analysis**, dan **Intermediate Code Generation**.

Penggunaan **Regular Expression (Regex)** memungkinkan proses identifikasi struktur `switch-case` dilakukan dengan lebih sederhana tanpa membangun parser berbasis grammar. Selanjutnya, hasil analisis diterjemahkan ke dalam bentuk **Three Address Code (TAC)** menggunakan mekanisme label dan instruksi lompatan (*goto*), sehingga alur percabangan dapat direpresentasikan dalam bentuk yang lebih dekat dengan proses yang dilakukan oleh compiler pada tahap representasi intermediate.

Meskipun masih memiliki keterbatasan dibandingkan compiler sebenarnya, implementasi ini telah mampu menggambarkan konsep dasar translasi kode sumber ke bentuk intermediate representation dan dapat dijadikan sebagai media pembelajaran mengenai prinsip kerja compiler.
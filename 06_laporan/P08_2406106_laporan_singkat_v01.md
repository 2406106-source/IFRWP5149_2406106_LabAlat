Institut Teknologi Garut
S1 Teknik Informatika

# **PERTEMUAN 8**

## **CLASS DIAGRAM DESAIN: DARI KEBUTUHAN DAN SKENARIO KE MODEL DESAIN**

Nama : Yusrina Fauziyyah
NIM  : 2406106

### **A. TUJUAN PEMBELAJARAN**

Setelah mengikuti praktikum, mahasiswa mampu:

1. Menentukan *class*, atribut, *method*, dan *visibility* dari kebutuhan, tabel skenario (Pertemuan 3-5), serta *sequence diagram* Pertemuan 7, dengan atribut ditulis *private* (`-`) dan *method* ditulis *public* (`+`) (Indikator 8.1).
2. Menentukan relasi *association* dan *composition* beserta multiplisitasnya, dengan alasan tertulis untuk setiap keputusan relasi dan multiplisitas (Indikator 8.2).
3. Membedakan *association*, *aggregation*, dan *composition* dengan uji ketergantungan daur hidup, dan menjelaskan mengapa tidak ada contoh *aggregation* pada kasus LAB (Indikator 8.2).
4. Menjelaskan mengapa tidak ada *generalization class* pada kasus LAB, dan mengapa *generalization* aktor serta *generalization use case* Pertemuan 4 tidak disalin menjadi *generalization class* (Indikator 8.1).
5. Mengelompokkan *class* ke dalam *package* dan menulis satu baris *responsibility* untuk setiap *class* (Indikator 8.1).
6. Merevisi *class diagram* LAB sendiri berdasarkan *checklist* Bagian C.4 dan *review*, lalu mencatat perubahan pada *logbook* (Indikator 8.1 dan 8.2).

---

### **B. RINGKASAN HASIL PRAKTIKUM**

Pada pertemuan ini dihasilkan dua *class diagram* desain dan satu *logbook*:

| No | Produk | Berkas | Lokasi |
|----|--------|--------|--------|
| 1 | *Class diagram* desain LAB (package `LabAlat`) | `P08_2406106_LAB_class_v01.drawio` dan `.png` | `04_model_analisis/P08/LAB` |
| 2 | *Class diagram* desain SIA (package `Akademik`) | `P08_2406106_SIA_class_v01.drawio` dan `.png` | `04_model_analisis/P08/SIA` |
| 3 | *Logbook* revisi dan alasan multiplisitas | `P08_2406106_laporan_singkat_v01.md` | `06_laporan` |

Berkas pertemuan sebelumnya (P04, P07, dan `01_skenario`) tidak diubah dan tidak ditimpa.

---

### **C. HASIL PRAKTIKUM: CLASS DIAGRAM LAB**

#### **C.1 Class, atribut, dan method**

Tiga *class* diambil dari Tabel 7.2 dan Tabel 7.3 Pertemuan 7. Tidak ada *class* keempat. Bukti Pengajuan dan Laporan Peminjaman tidak digambar sebagai *class*.

| Class | Atribut (`-`) | Method (`+`) |
|-------|---------------|--------------|
| `Peralatan` | `ketersediaan: boolean`, `kondisi: KondisiPeralatan`, `keadaan: boolean` | `tambah(): void`, `ubah(): void`, `hapus(): void`, `periksaKetersediaan(): boolean`, `periksaKondisi(): KondisiPeralatan` |
| `Peminjaman` | `nomorPengajuan: String`, `status: StatusPeminjaman` | `ajukan(): void`, `prosesKeputusan(): void` |
| `Pengembalian` | `tanggalKembali: Date`, `kondisiSaatKembali: KondisiPeralatan` | `catatPengembalian(): void` |

Catatan:

- `nomorPengajuan` adalah satu-satunya atribut tambahan tahap desain, diambil dari Tabel 5.1 langkah 6.
- `Peminjaman` memuat baris aturan: pengembalian hanya bila status `Dipinjam`, dan berakhir `Selesai`.
- `StatusPeminjaman` (*enumeration*): Menunggu Keputusan, Ditolak, Dipinjam, Selesai.
- `KondisiPeralatan` (*enumeration*): Baik, Rusak Ringan, Rusak Berat.

#### **C.2 Relasi dan alasannya**

| Relasi | Jenis | Alasan |
|--------|-------|--------|
| `Peminjaman` ke `Peralatan` | *Association* (label: merujuk peralatan yang dipinjam) | Peralatan tetap bermakna tanpa peminjaman: ketersediaannya dilihat pada LAB-UC01 dan dikelola pada LAB-UC02 tanpa pengajuan apa pun. |
| `Peminjaman` ke `Pengembalian` | *Composition* (label: mencatat pengembalian dari) | Pengembalian tidak bermakna tanpa peminjaman yang dikembalikannya (uji daur hidup): pengembalian adalah kejadian atas satu peminjaman yang mengubah statusnya menjadi `Selesai`. |
| *Aggregation* | Tidak ada | Tidak ada pasangan *class* LAB yang memenuhi hubungan keseluruhan dan bagian yang longgar; *aggregation* tidak dipaksakan. |
| *Generalization* | Tidak ada | Tidak ada *class* khusus yang mewarisi *class* umum. *Generalization* aktor (Mahasiswa dan Dosen ke Peminjam) dan *generalization use case* (UC08, UC09, UC10 ke UC02) pada Pertemuan 4 tidak disalin menjadi *generalization class*. |

#### **C.3 Multiplisitas dan alasannya**

| Ujung relasi | Multiplisitas | Alasan |
|--------------|---------------|--------|
| `Peminjaman` ke `Peralatan` | 1 | Tabel 5.1 langkah 1, 2, dan 6 hanya menyebut satu peralatan yang dipilih untuk satu pengajuan. |
| `Peralatan` ke `Peminjaman` | 0..* | Satu peralatan dapat dipinjam pada banyak pengajuan sepanjang waktu; setelah pengembalian tercatat (LAB-UC11), peralatan tersedia lagi. |
| `Peminjaman` ke `Pengembalian` | 1 | Setiap pengembalian adalah kejadian atas tepat satu peminjaman. |
| `Pengembalian` ke `Peminjaman` | 0..1 | Satu peminjaman punya paling banyak satu pengembalian, dan hanya dicatat bila status `Dipinjam`. |

#### **C.4 Package dan responsibility**

Ketiga *class* berada dalam *package* `LabAlat`.

| Class | Responsibility |
|-------|----------------|
| `Peralatan` | Menyimpan data peralatan serta memeriksa ketersediaan dan kondisinya. |
| `Peminjaman` | Menyimpan pengajuan peminjaman beserta statusnya dan memproses keputusan pengajuan. |
| `Pengembalian` | Mencatat kejadian pengembalian beserta tanggal kembali dan kondisi peralatan. |

---

### **D. HASIL TUGAS: CLASS DIAGRAM SIA**

#### **D.1 Class, atribut, dan method**

Sumber: skenario SIA-UC08, SIA-UC09, dan SIA-UC10 sampai SIA-UC13 dari Tugas Pertemuan 5.

| Class | Atribut (`-`) | Method (`+`) |
|-------|---------------|--------------|
| `Mahasiswa` | `nim: String`, `nama: String` | `tambah(): void`, `ubah(): void`, `hapus(): void` |
| `Nilai Mata Kuliah` | `nilai: int`, `statusPublikasi: StatusPublikasi` | `inputNilai(nilai: int): void`, `publikasikan(): void` |

`StatusPublikasi` (*enumeration*): Belum Terpublikasi, Terpublikasi (dari *state machine* Pertemuan 10).

#### **D.2 Relasi dan multiplisitas**

| Relasi | Jenis | Multiplisitas | Alasan |
|--------|-------|---------------|--------|
| `Nilai Mata Kuliah` ke `Mahasiswa` (label: nilai milik mahasiswa) | *Association* | 1 di ujung `Mahasiswa`, 0..* di ujung `Nilai Mata Kuliah` | Satu nilai adalah nilai satu mahasiswa, dan satu mahasiswa mempunyai banyak nilai dari mata kuliah yang diambilnya. |

#### **D.3 Package dan responsibility**

Kedua *class* berada dalam *package* `Akademik`.

| Class | Responsibility |
|-------|----------------|
| `Mahasiswa` | Menyimpan data mahasiswa serta menambah, mengubah, dan menghapusnya. |
| `Nilai Mata Kuliah` | Menyimpan nilai mahasiswa beserta status publikasinya, menerima input nilai, dan mempublikasikannya. |

#### **D.4 Catatan keputusan**

- KHS tidak digambar sebagai *class*, karena KHS adalah dokumen keluaran hasil baca atas data `Mahasiswa` dan `Nilai Mata Kuliah`.
- Kalender Akademik tetap ditandai sebagai keputusan terbuka seperti pada Pertemuan 7.

---

### **E. HASIL PEMERIKSAAN CHECKLIST (BAGIAN C.4)**

| No | Butir checklist | LAB | SIA |
|----|-----------------|-----|-----|
| 1 | Setiap *class* tertelusur ke tabel skenario dan *sequence diagram* dengan nama yang sama persis | Sesuai | Sesuai |
| 2 | Atribut hanya berasal dari data dokumen; status Peminjaman persis empat nilai dan kondisi Peralatan persis tiga nilai | Sesuai | Sesuai |
| 3 | *Method* sama dengan label pesan *sequence diagram* Pertemuan 7 | Sesuai | Sesuai |
| 4 | Atribut *private* (`-`) dan *method* *public* (`+`) | Sesuai | Sesuai |
| 5 | *Association* dan *composition* benar jenis dan arahnya, dengan alasan tertulis | Sesuai | Sesuai |
| 6 | Multiplisitas pada setiap ujung relasi terisi beserta alasan, dan konsisten dengan keputusan Pertemuan 7 | Sesuai | Sesuai |
| 7 | Tidak ada *generalization class* dari *generalization* aktor atau *use case* | Sesuai | Tidak berlaku |
| 8 | Bukti Pengajuan, Laporan Peminjaman, dan KHS tidak digambar sebagai *class* | Sesuai | Sesuai |
| 9 | Setiap *class* berada dalam *package* yang benar dan punya satu baris *responsibility* | Sesuai | Sesuai |
| 10 | Nama berkas dan folder sesuai pola P08, ekspor PNG menyertai setiap `.drawio` | Sesuai | Sesuai |

---

### **F. LOGBOOK REVISI**

| No | Yang diubah | Alasan | Butir checklist |
|----|-------------|--------|-----------------|
| 1 | *(isi sesuai revisi yang benar-benar kamu lakukan)* | | |
| 2 | *(isi sesuai revisi yang benar-benar kamu lakukan)* | | |

---

### **G. KESIMPULAN**

Class diagram desain LAB memuat tiga *class* (`Peralatan`, `Peminjaman`, `Pengembalian`) dengan satu *association* dan satu *composition* yang masing-masing beralasan, tanpa *aggregation* dan tanpa *generalization*. Class diagram desain SIA memuat dua *class* (`Mahasiswa` dan `Nilai Mata Kuliah`) dengan satu *association*. Seluruh keputusan relasi dan multiplisitas dapat ditelusuri ke dokumen Pertemuan 4, 5, 7, dan 10, dan kedua diagram sudah diperiksa dengan *checklist* Bagian C.4.
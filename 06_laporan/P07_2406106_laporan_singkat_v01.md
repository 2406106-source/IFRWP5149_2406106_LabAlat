Institut Teknologi Garut  
S1 Teknik Informatika  

# **PERTEMUAN 7**

## **SEQUENCE DIAGRAM: INTERAKSI OBJEK BERDASARKAN SKENARIO DAN KANDIDAT CLASS**

### **A. TUJUAN PEMBELAJARAN**

Setelah mengikuti praktikum, mahasiswa mampu:

1. Menentukan aktor, objek, dan *lifeline sequence diagram* dari baris Aktor tabel skenario dan dari kandidat *class* Pertemuan 7, dengan nama objek ditulis persis sama dengan nama *class*, misalnya `:Peralatan`, `:Peminjaman`, dan `:Pengembalian` (Indikator 6.1).
2. Menyusun pesan secara berurutan dari atas ke bawah mengikuti urutan langkah pada tabel skenario, dengan satu langkah Kegiatan menjadi pesan dari pengirimnya dan satu langkah Respon sistem menjadi pesan ke objek yang bertanggung jawab atau pesan balasan (Indikator 6.2).
3. Menggambarkan relasi *include* sebagai fragmen `ref` yang merujuk *sequence use case* yang disertakan, relasi *alternative* sebagai fragmen `alt` dengan dua *operand* ber-*guard*, dan relasi *extend* sebagai fragmen `opt` yang memuat *condition* dan *extension point* (Indikator 6.2).
4. Menggambarkan *activation bar* yang menempel pada *lifeline* dan pesan balasan berpanah terbuka dengan garis putus-putus pada titik pengembalian hasil yang tepat (Indikator 6.1).
5. Memeriksa konsistensi setiap pesan dengan kandidat *class*, yaitu *method* yang dipanggil pada label pesan benar-benar ada pada kompartemen *method class* tujuannya, misalnya `periksaKetersediaan()` dan `periksaKondisi()` pada `Peralatan`, `ajukan()` dan `prosesKeputusan()` pada `Peminjaman`, serta `catatPengembalian()` pada `Pengembalian` (Indikator 6.3).
6. Menggambar *sequence diagram* `LAB-UC06` secara mandiri, membandingkannya dengan berkas pembanding, dan mencatat perbedaan serta perbaikannya pada *logbook* (Indikator 6.2 dan 6.3).

---

### **B. RINGKASAN HASIL PRAKTIKUM**

#### **1. Studi Kasus Laboratorium (`04_model_analisis/P07/LAB/`)**
* **`P07_2406106_LAB_sequence_peminjaman_v01.drawio` & `.png` (`LAB-UC03 Ajukan Peminjaman`):**
  * **Peserta:** `Peminjam` (Aktor), `:Sistem Peminjaman`, `:Peminjaman`, dan `:Peralatan`.
  * **Interaksi & Fragmen:** Memanggil `periksaKetersediaan()` di dalam fragmen `ref` `Periksa Ketersediaan (LAB-UC04)`, menangani cabang tidak tersedia dan isian tidak lengkap melalui fragmen `alt`, memanggil `ajukan()` untuk menyimpan status `Menunggu Keputusan`, serta menyertakan fragmen `opt` `[mahasiswa memilih cetak]` dengan *extension point* `Bukti pengajuan tersedia` untuk *extend* `LAB-UC05`.
* **`P07_2406106_LAB_sequence_pengembalian_v01.drawio` & `.png` (`LAB-UC11 Catat Pengembalian Peralatan`):**
  * **Peserta:** `Petugas Laboratorium` (Aktor), `:Sistem Peminjaman`, `:Pengembalian`, `:Peminjaman`, dan `:Peralatan`.
  * **Interaksi & Fragmen:** Memvalidasi status peminjaman (`alt` status bukan `Dipinjam`), memanggil `periksaKondisi()` di dalam fragmen `ref` `Periksa Kondisi Peralatan (LAB-UC12)`, menangani kondisi `Rusak Ringan`/`Rusak Berat` tanpa denda melalui fragmen `alt`, memanggil `catatPengembalian()` pada `:Pengembalian`, dan memperbarui status peminjaman menjadi `Selesai`.
* **`P07_2406106_LAB_sequence_keputusan_v01.drawio` & `.png` (`LAB-UC06 Proses Keputusan Peminjaman`):**
  * **Peserta:** `Petugas Laboratorium` (Aktor), `:Sistem Peminjaman`, dan `:Peminjaman`.
  * **Interaksi & Fragmen:** Mengambil daftar pengajuan berstatus `Menunggu Keputusan`, menangani pengajuan yang tidak ditemukan/status sudah berubah melalui fragmen `alt`, serta fragmen `alt` keputusan dengan *operand* `[petugas menyetujui]` (memanggil `prosesKeputusan()` -> status `Disetujui`) dan `[petugas menolak]` (status `Ditolak`).

#### **2. Tugas Sistem Informasi Akademik (`04_model_analisis/P07/SIA/`)**
* **`P07_2406106_SIA_sequence_v01.drawio` & `.png` (`SIA-UC08 Input Nilai` sampai `SIA-UC09 Lihat KHS`):**
  * **Peserta:** `Dosen` (Aktor), `:Sistem Hasil Studi`, `:Nilai Mata Kuliah`, `Admin Akademik` (Aktor), dan `Mahasiswa` (Aktor). *(Dokumen KHS tidak digambar sebagai lifeline, melainkan sebagai pesan hasil kepada Mahasiswa).*
  * **Interaksi & Fragmen:** Dosen menginput nilai mata kuliah yang diampu, sistem memvalidasi rentang nilai (`alt` nilai di luar rentang sah) dan menyimpannya melalui `inputNilai()` dengan status `belum terpublikasi`. Admin Akademik mengesahkan nilai, sistem memanggil `publikasikan()` pada `:Nilai Mata Kuliah`, lalu mengirim pemberitahuan hasil studi ke Mahasiswa. Mahasiswa mengakses Lihat KHS dengan validasi `alt` untuk semester yang belum dipublikasikan sebelum menampilkan KHS (daftar mata kuliah, nilai, dan IPS).

---

### **C. LOGBOOK PERBAIKAN DAN PEMERIKSAAN**

#### **1. Logbook Perbandingan Tugas Mandiri (`LAB-UC06`)**

| No | Aspek yang Diperiksa | Kondisi Awal (Mandiri) | Hasil Perbandingan Berkas Acuan | Perbaikan yang Dilakukan |
| :--- | :--- | :--- | :--- | :--- |
| 1 | Penamaan Objek & Lifeline | Sudah memakai tanda titik dua (`:Peminjaman`), aktor tanpa titik dua. | Sesuai standar OMG UML 2.5.1 pada lembar notasi. | Tidak ada perubahan. |
| 2 | Fragmen `alt` Validasi Status | Kondisi pengajuan tidak ditemukan digabung dalam pesan teks biasa. | Dipisahkan menjadi fragmen `alt` dengan dua *operand* ber-*guard*. | Menambahkan fragmen `alt` `[pengajuan ditemukan & Menunggu Keputusan]` dan `[tidak ditemukan / status sudah berubah]`. |
| 3 | Pemanggilan *Method* & Status | Label pesan hanya menulis "simpan keputusan". | Wajib menyebut *method* kandidat *class* dan status secara eksplisit. | Mengubah label pesan menjadi `prosesKeputusan(Disetujui)` dan `prosesKeputusan(Ditolak)`. |
| 4 | Pesan Balasan & *Activation Bar* | Panah balasan memakai garis utuh. | Pesan balasan harus putus-putus berpanah terbuka pada titik hasil tersedia. | Mengubah garis panah balasan menjadi putus-putus berpanah terbuka dan merapikan panjang *activation bar*. |

#### **2. Rekapitulasi Checklist Penilaian (Bagian C.4)**

* [x] Satu diagram digambar untuk satu *use case* (atau rangkaian alur tugas SIA) lengkap dengan judul ID dan nama *use case*.
* [x] Urutan pesan dari atas ke bawah konsisten dengan urutan nomor langkah pada tabel skenario Pertemuan 5.
* [x] Setiap *lifeline* objek tertelusur ke kandidat *class* dengan penulisan titik dua yang sesuai (`:Peminjaman`, `:Peralatan`, `:Pengembalian`, `:Nilai Mata Kuliah`).
* [x] Aktor pada diagram sesuai dengan baris Aktor pada tabel skenario dan tidak menggunakan titik dua.
* [x] Seluruh *method* yang dipanggil pada label pesan tersedia di kompartemen *method class* tujuan (Indikator 6.3).
* [x] Relasi *include* menggunakan fragmen `ref`, cabang alternatif menggunakan `alt` dengan dua *operand* ber-*guard*, dan *extend* menggunakan `opt` beserta *extension point*.
* [x] Pesan balasan menggunakan garis putus-putus berpanah terbuka dan *activation bar* menempel sesuai rentang kerja objek.
* [x] Keluaran dokumen (Bukti Pengajuan dan KHS) ditampilkan sebagai pesan hasil kepada aktor, bukan sebagai *lifeline*.
* [x] Seluruh berkas `.drawio` dan `.png` disimpan pada folder `04_model_analisis/P07/LAB` dan `04_model_analisis/P07/SIA` dengan penamaan resmi `P07_2406106_...`.
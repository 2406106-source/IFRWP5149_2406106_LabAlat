Institut Teknologi Garut
S1 Teknik Informatika

# **PERTEMUAN 9**

## **COMPONENT DIAGRAM: DARI CLASS DAN PACKAGE KE KOMPONEN PERANGKAT LUNAK**

Nama : Yusrina Fauziyyah
NIM  : 2406106

### **A. TUJUAN**
1. Menentukan komponen dari package, class diagram, dan objek antarmuka tanpa menambah fungsi baru.
2. Menentukan provided interface dan required interface.
3. Menggambar assembly connector, port, dan dependency beserta alasannya.

### **B. DASAR TEORI**
*Component diagram* menunjukkan bagian perangkat lunak sebagai komponen, layanan yang disediakan dan dibutuhkan melalui *interface*, serta dependensi antar komponen. *Provided interface* digambar sebagai bola, *required interface* sebagai soket, keduanya dihubungkan dengan *assembly connector*. *Dependency* mengarah dari pemakai ke penyedia.

### **C. LANGKAH KERJA**
1. Menentukan komponen dari dokumen Pertemuan 7 dan 8.
2. Menggambar kotak komponen beserta isinya.
3. Menambahkan interface dan operasinya.
4. Menambahkan assembly connector, port, dan dependency.
5. Memeriksa diagram dengan checklist Bagian C.4.

### **D. HASIL**

**1. Studi kasus LAB**

![Component Diagram LAB](../04_model_analisis/P09/LAB/P09_2406106_LAB_component_v01.png)

Terdiri atas Antarmuka Peminjaman, Pengelola Peminjaman, dan Pengelola Peralatan. Interface-nya Layanan Peminjaman dan Layanan Peralatan, dengan port pada Pengelola Peminjaman.

**2. Tugas SIA**

![Component Diagram SIA](../04_model_analisis/P09/SIA/P09_2406106_SIA_component_v01.png)

Terdiri atas Antarmuka Hasil Studi, Pengelola Nilai, dan Pengelola Mahasiswa. Interface-nya Layanan Nilai dan Layanan Mahasiswa, dengan port pada Pengelola Nilai. KHS dan Kalender Akademik tidak digambar sebagai komponen.

### **E. KESIMPULAN**
Component diagram mengelompokkan class berdasarkan tanggung jawabnya dan memperlihatkan hubungan antar bagian melalui interface. Operasi interface harus sama dengan method pada class diagram, dan arah dependency selalu dari komponen pemakai ke komponen penyedia.
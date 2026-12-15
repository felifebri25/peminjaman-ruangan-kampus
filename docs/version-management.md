# PENGELOLAAN VERSI PROYEK
## Sistem Informasi Peminjaman Ruangan Kampus

### 1. Tujuan
Pengelolaan versi dilakukan untuk mengatur perubahan kode program, dokumen, dan diagram agar seluruh perkembangan proyek dapat dipantau dan dikelola dengan baik.

### 2. Tools yang Digunakan
Git dan GitHub digunakan sebagai alat utama untuk mengelola versi proyek, menyimpan perubahan, dan melakukan kolaborasi antaranggota tim.

### 3. Strategi Branch
Branch digunakan untuk memisahkan pekerjaan agar perubahan tidak langsung memengaruhi kode utama.

- main: menyimpan versi utama proyek.
- project-planning: mengelola dokumentasi perencanaan.
- work-allocation: mengelola pembagian tugas.
- risk-management: mengelola dokumentasi risiko.
- change-management: mengelola perubahan proyek.
- collaboration-plan: mengelola rencana kolaborasi.
- integrated-project-plan: mengelola dokumentasi rencana proyek terintegrasi yang baru.

### 4. Strategi Commit
Setiap perubahan disimpan menggunakan commit dengan pesan yang menjelaskan pekerjaan yang dilakukan.

Contoh:
- Add project charter document.
- Add integrated project plan.
- Add notification impact analysis.
- Add version management document.
- Add project manager decision.

### 5. Pengelolaan Dokumen dan Diagram
Seluruh dokumentasi proyek disimpan dalam folder docs pada repository GitHub. Setiap perubahan dokumen atau diagram perlu diperbarui dan disimpan menggunakan commit agar riwayat perubahan dapat diketahui.

### 6. Pull Request dan Penggabungan
Setelah pekerjaan selesai pada branch masing-masing, anggota tim dapat membuat Pull Request untuk mengajukan penggabungan ke branch main. Perubahan diperiksa terlebih dahulu agar tidak terjadi konflik atau kesalahan.

### 7. Pengendalian Versi
Pengendalian versi dilakukan dengan:
- Melakukan pull sebelum memulai pekerjaan.
- Menggunakan branch sesuai kebutuhan.
- Menyimpan perubahan melalui commit.
- Memeriksa hasil perubahan sebelum merge.
- Menjaga branch main tetap stabil.

### 8. Kesimpulan
Pengelolaan versi menggunakan GitHub membantu tim menjaga keteraturan kode dan dokumentasi, memantau perubahan, serta mempermudah kolaborasi selama pengembangan proyek.
# Panduan Persiapan Praktik UAS DMJK — Pembagian 4 Peran

## Tujuan

Dokumen ini membagi persiapan praktik UAS DMJK menjadi empat wilayah sesuai pembagian peran proyek/tubes:

1. Perancang Addressing
2. Insinyur Routing
3. Insinyur Layanan
4. Insinyur Keamanan

Setiap anggota menjadi penanggung jawab latihan pada wilayahnya, menyiapkan langkah pemeriksaan, dan mengajarkan hasilnya kepada anggota lain.

> **Penting: pembagian peran ini hanya untuk persiapan kelompok. Praktik UAS pada bagian 16.2 tetap INDIVIDUAL.** Setiap peserta menerima file awal dan parameter W masing-masing serta harus mampu mengerjakan seluruh tugas sendiri, termasuk tugas di luar peran tubes-nya.

## Bentuk praktik yang harus disiapkan

| Tugas ujian | Waktu | Poin | Penanggung jawab latihan utama |
|---|---:|---:|---|
| Memperbaiki 4 fault pada file awal | 25 menit | 40 | Keempat peran, sesuai jenis fault |
| Menerapkan satu kebijakan akses baru | 15 menit | 25 | Insinyur Keamanan |
| Menambahkan satu segmen dari blok sisa: subnet, VLAN, DHCP | 15 menit | 25 | Addressing memimpin; Layanan membantu DHCP; Routing/Keamanan memeriksa dampaknya |
| Mengisi lembar verifikasi: perintah dan output | 5 menit | 10 | Semua peran |

Satu fault tidak menimbulkan keluhan pengguna. Artinya, jaringan tampak normal dari sisi pengguna, tetapi ada konfigurasi yang salah atau kebijakan yang tidak sesuai. Jangan hanya menguji ping umum.

## Cara kelompok berlatih

1. Siapkan satu salinan file latihan. Jangan mengubah file asli.
2. Latih setiap fault secara terpisah: catat gejala, hipotesis, perintah pembeda, penyebab, perbaikan, dan bukti sesudah perbaikan.
3. Setiap anggota menjelaskan wilayahnya kepada tiga anggota lain.
4. Tukar peran saat simulasi kedua. Anggota tidak boleh hanya menghafal konfigurasi miliknya.
5. Lakukan simulasi praktik 60 menit dengan parameter latihan yang berbeda dari konfigurasi proyek tim.
6. Setelah simulasi, setiap orang harus bisa menjelaskan alasan setiap perintah dan membaca output verifikasi.

## Aturan parameter W

- Parameter **W** pada praktik individual berbeda dari X dan Y sebelumnya.
- Nilai W dan blok alamat yang dipakai harus diambil dari lembar soal/file awal masing-masing.
- Jangan menyalin alamat IP Tim 01 atau parameter X/Y ke file ujian.
- Sebelum mengubah konfigurasi, identifikasi subnet, VLAN, gateway, interface, dan alamat server yang benar-benar tercantum pada file awal.
- Jika soal tidak memberikan nilai yang diperlukan, jangan mengarangnya. Tandai bagian yang perlu dibaca dari lembar parameter.

## Urutan kerja saat praktik

1. Simpan salinan file awal dengan nama sendiri.
2. Periksa topologi fisik, kabel, port, dan status interface.
3. Periksa VLAN, trunk, access port, dan gateway.
4. Periksa routing antarjaringan.
5. Periksa DHCP/DHCP relay dan layanan yang diperlukan.
6. Periksa ACL/kebijakan akses.
7. Tambahkan segmen baru setelah blok sisa dihitung.
8. Jalankan uji positif dan negatif.
9. Salin perintah serta output ke lembar verifikasi.
10. Simpan file Packet Tracer dan pastikan perubahan tersimpan.

## Format catatan setiap fault

| Kolom | Isi |
|---|---|
| Gejala | Hasil pengujian yang terlihat |
| Hipotesis | Dugaan lapisan/konfigurasi penyebab |
| Uji pembeda | Perintah atau pengujian untuk membedakan penyebab |
| Temuan | Baris konfigurasi/port/alamat yang salah |
| Perbaikan | Perubahan spesifik yang dilakukan |
| Verifikasi | Perintah dan hasil setelah perbaikan |

## Target akhir kelompok

Sebelum ujian, setiap anggota harus mampu:
- Mengidentifikasi fault Layer 1/2, addressing, routing, layanan, dan ACL.
- Menghitung subnet baru dari blok sisa tanpa overlap.
- Membuat VLAN dan menghubungkan port access/trunk.
- Menyiapkan DHCP pool dan DHCP relay untuk segmen baru.
- Menulis ACL berurutan sesuai kebijakan.
- Membuktikan akses yang diizinkan berhasil dan akses yang dilarang gagal.
- Menuliskan perintah verifikasi beserta output yang relevan.

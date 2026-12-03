# Dokumentasi Konfigurasi Jaringan Ritel Multi-Cabang

**Proyek:** Skenario D – Tim 01  
**Platform simulasi:** Cisco Packet Tracer  
**Jenis dokumentasi:** Tutorial konfigurasi berdasarkan pembagian empat peran

## 1. Gambaran Umum

Repositori ini berisi empat panduan Markdown untuk membangun dan menguji jaringan ritel yang terdiri dari kantor pusat (HQ), jaringan WAN/ISP, dan empat gerai. Setiap dokumen membahas tanggung jawab yang berbeda, tetapi seluruhnya merupakan satu rangkaian pekerjaan.

Dokumentasi disusun agar setiap anggota tim dapat mengerjakan bagiannya, melakukan verifikasi, lalu menyerahkan hasil konfigurasi kepada peran berikutnya.

## 2. Daftar Dokumen

| Urutan | Dokumen | Tanggung jawab utama | Hasil yang diserahkan |
|---|---|---|---|
| 1 | [`01_Perancang_Addressing.md`](01_Perancang_Addressing.md) | Menyusun perangkat, VLAN, subnet, alamat IP, gateway, dan pemetaan port | Tabel addressing, VLAN, port switch, serta hasil pemeriksaan IP |
| 2 | [`02_Insinyur_Routing.md`](02_Insinyur_Routing.md) | Menghubungkan router ISP, HQ, WAN, dan empat gerai; mengatur interface dan routing | Interface aktif, tabel routing, serta hasil ping/traceroute |
| 3 | [`03_Insinyur_Layanan.md`](03_Insinyur_Layanan.md) | Mengatur server, DHCP, DHCP relay, DNS, dan NAT | Layanan jaringan berjalan dan hasil pengujian klien/server |
| 4 | [`04_Insinyur_Keamanan.md`](04_Insinyur_Keamanan.md) | Mengatur ACL, SSH, hardening switch, keamanan WiFi, dan pengujian akses | Kebijakan akses diterapkan dan dibuktikan melalui pengujian |

## 3. Urutan Pengerjaan

Ikuti urutan dokumen dari nomor 1 sampai 4. Jangan mengerjakan konfigurasi secara acak karena setiap tahap bergantung pada hasil tahap sebelumnya.

```text
Perancang Addressing
        ↓
Insinyur Routing
        ↓
Insinyur Layanan
        ↓
Insinyur Keamanan
        ↓
Pengujian dan dokumentasi akhir
```

### Ketentuan serah terima

1. **Addressing → Routing:** serahkan tabel VLAN, subnet, IP interface, gateway, dan pemetaan port yang sudah diperiksa.
2. **Routing → Layanan:** serahkan router yang interface dan rutenya sudah aktif, beserta hasil uji konektivitas.
3. **Layanan → Keamanan:** serahkan server, DHCP, DNS, dan NAT yang sudah diuji sebelum ACL diterapkan.
4. **Keamanan → Tim:** serahkan daftar ACL, aturan akses, hasil uji izin/penolakan, dan catatan batasan keamanan.

Simpan file Packet Tracer setelah setiap tahap. Sebaiknya gunakan satu file proyek bersama dan buat salinan cadangan sebelum perubahan besar.

## 4. Persiapan

Sebelum mulai:

- [ ] Cisco Packet Tracer sudah terpasang.
- [ ] Folder kerja proyek sudah dibuat.
- [ ] File topologi awal tersedia, atau topologi akan dibuat mengikuti dokumen Addressing.
- [ ] Nama perangkat mengikuti penamaan di panduan.
- [ ] Anggota tim memahami pembagian peran dan urutan pengerjaan.
- [ ] Perubahan konfigurasi dicatat agar anggota berikutnya menggunakan kondisi jaringan yang sama.

Nama file proyek yang disarankan dalam panduan: `proyek-tim-01.pkt`.

## 5. Cara Menggunakan Panduan

1. Buka dokumen sesuai peran yang menjadi tanggung jawab anggota.
2. Ikuti langkah konfigurasi secara berurutan, termasuk tabel, perintah CLI, dan pengaturan melalui tab perangkat.
3. Periksa hasil menggunakan perintah atau pengujian yang dicantumkan pada dokumen.
4. Jika hasil tidak sesuai, periksa kembali IP, subnet mask, gateway, VLAN, interface, kabel, dan konfigurasi terkait sebelum melanjutkan.
5. Simpan bukti konfigurasi dan hasil pengujian.
6. Setelah seluruh pemeriksaan tahap berhasil, serahkan hasilnya kepada peran berikutnya.

**Penting:** jangan menganggap konfigurasi berhasil hanya karena perintah diterima oleh CLI. Keberhasilan harus dibuktikan dengan status interface, tabel VLAN/routing, alamat yang diterima klien, serta pengujian konektivitas dan akses.

## 6. Pengujian Akhir Tim

Setelah keempat tahap selesai, lakukan pengujian menyeluruh berdasarkan matriks pengujian di setiap dokumen. Minimal pastikan hal-hal berikut:

- Perangkat memperoleh alamat IP dan gateway sesuai segmennya.
- VLAN dan trunk switch sesuai rancangan.
- Router dapat mencapai jaringan yang memang harus terhubung.
- DHCP membagikan alamat sesuai pool yang ditentukan.
- DNS menerjemahkan nama layanan ke alamat server yang benar.
- NAT bekerja untuk segmen yang diizinkan.
- Akses yang diizinkan berhasil dan akses yang dilarang benar-benar ditolak.
- SSH hanya dapat digunakan dari perangkat manajemen yang diizinkan.
- WiFi pelanggan tidak dapat mengakses jaringan internal yang dilindungi.

Catat hasil aktual, bukan hanya hasil yang diharapkan. Jika ada pengujian gagal, tulis perangkat sumber, tujuan, hasil, dugaan penyebab, dan tindakan perbaikannya.

## 7. Batasan Rancangan yang Perlu Diperhatikan

Dokumentasi keamanan dan routing mencatat beberapa hal yang **belum diterapkan** pada rancangan ini:

- Topologi belum memiliki redundansi atau jalur failover.
- ACL yang digunakan bersifat stateless; `established` bukan pengganti firewall stateful.
- Port forwarding tidak diterapkan.
- Isolasi IoT belum diterapkan karena rancangan tidak mendefinisikan VLAN maupun perangkat IoT.
- VLAN Manajemen gerai belum memiliki ACL pembatasan khusus pada rancangan ini.

Jangan menyatakan fitur-fitur tersebut sudah tersedia. Jika tim mengembangkan rancangan, dokumentasikan perubahan dan lakukan pengujian ulang.

## 8. Struktur Folder yang Disarankan

```text
proyek-jaringan-ritel/
├── README.md
├── 01_Perancang_Addressing.md
├── 02_Insinyur_Routing.md
├── 03_Insinyur_Layanan.md
├── 04_Insinyur_Keamanan.md
├── proyek-tim-01.pkt
└── bukti-pengujian/
    ├── addressing/
    ├── routing/
    ├── layanan/
    └── keamanan/
```

Folder `bukti-pengujian` dapat digunakan untuk menyimpan screenshot CLI, hasil ping, konfigurasi server, dan bukti pengujian kebijakan akses.

## 9. Catatan Versi dan Perubahan

Jika ada perubahan pada topologi, alamat IP, VLAN, port, atau kebijakan akses:

1. Perbarui dokumen peran yang terdampak.
2. Beri catatan alasan perubahan.
3. Pastikan dokumen lain yang bergantung pada perubahan tersebut ikut diperiksa.
4. Ulangi pengujian yang relevan.
5. Simpan file Packet Tracer versi terbaru.

---

**Mulai pengerjaan dari [`01_Perancang_Addressing.md`](01_Perancang_Addressing.md), lalu lanjutkan sesuai urutan dokumen.**

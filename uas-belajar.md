# SCRIPT PRESENTASI DAN DEMO UAS DMJK — KELOMPOK 1

**Proyek:** Jaringan Ritel Multi-Cabang  
**Mata Kuliah:** Desain dan Manajemen Jaringan Komputer (DMJK)  
**Durasi Presentasi:** 15 Menit  
**Bagian Dokumen:** Konteks dan Keputusan Desain (4 Menit) serta Demo Langsung (7 Menit)

---

## DAFTAR ISI

1. [Pembagian Tugas Anggota](#1-pembagian-tugas-anggota)
2. [Bagian 1 — Konteks dan Keputusan Desain](#2-bagian-1--konteks-dan-keputusan-desain)
   - 2.1 Pembukaan dan Konteks Skenario
   - 2.2 Keputusan Desain Pertama: VLSM dan Route Summarization
   - 2.3 Keputusan Desain Kedua: Routing Hub-and-Spoke
   - 2.4 Keputusan Desain Ketiga: VLAN dan ACL
   - 2.5 Penutup Konteks dan Keputusan Desain
3. [Bagian 2 — Demo Langsung](#3-bagian-2--demo-langsung)
   - 3.1 Persiapan Demo
   - 3.2 Demo Konektivitas Antar-Lokasi
   - 3.3 Demo Kebijakan Keamanan ACL
   - 3.4 Demo DHCP Relay
   - 3.5 Demo Simulasi Kegagalan WAN
   - 3.6 Pemulihan Koneksi
4. [Checklist Persiapan Demo](#4-checklist-persiapan-demo)
5. [Kumpulan Perintah CLI](#5-kumpulan-perintah-cli)
6. [Prediksi Pertanyaan dan Jawaban Dosen](#6-prediksi-pertanyaan-dan-jawaban-dosen)
7. [Hal yang Harus Diperiksa Sebelum Presentasi](#7-hal-yang-harus-diperiksa-sebelum-presentasi)
8. [Kesimpulan Presentasi](#8-kesimpulan-presentasi)

---

# 1. PEMBAGIAN TUGAS ANGGOTA

| Anggota | Tanggung Jawab | Bagian Presentasi |
|---|---|---|
| Enjelin Hartini | Addressing dan VLSM | Keputusan desain 1 |
| Rifat Adly Juliandra | Routing dan konektivitas WAN | Pembukaan, keputusan desain 2, demo konektivitas dan WAN |
| Fransiskus Ezekiel Rama Apriliano | DHCP, DNS, dan server | Demo DHCP Relay |
| Nadya Az-Zahra | Keamanan dan ACL | Keputusan desain 3 dan demo ACL |

### Ketentuan

- Semua anggota wajib berbicara.
- Semua anggota harus memahami keseluruhan jaringan.
- Setiap anggota harus mampu menjelaskan keputusan desain anggota lain.
- Jangan hanya menghafalkan bagian masing-masing.

---

# 2. BAGIAN 1 — KONTEKS DAN KEPUTUSAN DESAIN

**Durasi: 4 menit**

Tujuan bagian ini adalah menjelaskan skenario jaringan, batasan yang diberikan, tiga keputusan desain penting, serta alternatif yang tidak dipilih.

## 2.1 Pembukaan dan Konteks Skenario

**Durasi:** 00:00–01:00  
**Pembicara:** Rifat Adly Juliandra

### Script Presentasi

Assalamualaikum warahmatullahi wabarakatuh.

Selamat pagi/siang, Bapak/Ibu dosen dan teman-teman.

Kami dari Kelompok 1 akan mempresentasikan hasil perancangan dan implementasi jaringan komputer untuk skenario jaringan ritel multi-cabang.

Pada proyek ini, kami mendapatkan skenario yang terdiri dari satu kantor pusat atau Headquarter, yang selanjutnya kami sebut HQ, dan empat gerai yang terhubung melalui jaringan WAN.

Kebutuhan jaringan kantor pusat terdiri dari tiga segmen, yaitu Administrasi dengan kebutuhan 30 host, Server dengan kebutuhan 12 host, dan Manajemen dengan kebutuhan 8 host.

Sementara itu, setiap gerai memiliki tiga segmen operasional utama, yaitu Kasir dengan kebutuhan 8 host, Gudang dengan kebutuhan 6 host, dan WiFi Pelanggan dengan kebutuhan 40 host.

Berdasarkan hasil klarifikasi kepada dosen, terdapat beberapa batasan penting yang menjadi dasar perancangan kami.

Pertama, seluruh gerai harus mengakses internet melalui kantor pusat, bukan melalui koneksi internet masing-masing gerai.

Kedua, jaringan Kasir hanya diperbolehkan mengakses server transaksi POS di kantor pusat dan tidak diperbolehkan mengakses internet.

Ketiga, jaringan Gudang hanya diperbolehkan mengakses server Inventaris.

Keempat, WiFi Pelanggan hanya diperbolehkan mengakses internet dan tidak boleh mengakses jaringan internal.

Selain itu, layanan DHCP dan DNS dipusatkan di kantor pusat.

Dengan batasan tersebut, tujuan kami bukan hanya membuat seluruh perangkat saling terhubung, tetapi juga memastikan setiap segmen memiliki hak akses sesuai fungsi masing-masing.

## 2.2 Keputusan Desain Pertama — VLSM dan Route Summarization

**Durasi:** 01:00–01:50  
**Pembicara:** Enjelin Hartini

### Keputusan yang Diambil

- Menggunakan VLSM untuk pembagian alamat IP.
- Menggunakan blok alamat utama `10.101.0.0/16`.
- Mengalokasikan empat gerai pada blok yang berurutan.
- Menggunakan route summarization untuk menyederhanakan routing.

### Alokasi Jaringan Gerai

| Gerai | Network Address | Prefix |
|---|---|---|
| Gerai 1 | 10.101.8.0 | /24 |
| Gerai 2 | 10.101.9.0 | /24 |
| Gerai 3 | 10.101.10.0 | /24 |
| Gerai 4 | 10.101.11.0 | /24 |
| Ringkasan | 10.101.8.0 | /21 |

### Script Presentasi

Keputusan desain pertama adalah penggunaan VLSM untuk pembagian alamat IP dan peringkasan rute untuk jaringan seluruh gerai.

Kami menggunakan blok alamat privat `10.101.0.0/16` sebagai alamat utama jaringan internal.

Pembagian subnet dilakukan berdasarkan kebutuhan host masing-masing segmen. Contohnya, jaringan Administrasi HQ menggunakan prefix `/26`, sedangkan jaringan Kasir dan Gudang menggunakan `/28`.

Untuk empat gerai, kami mengalokasikan masing-masing satu blok `/24` yang berurutan, mulai dari `10.101.8.0/24` sampai `10.101.11.0/24`.

Keputusan pentingnya adalah seluruh jaringan gerai ditempatkan dalam satu blok kontigu `10.101.8.0/21`.

Alternatif yang tidak kami pilih adalah menggunakan empat blok `/24` yang terpisah dan mengiklankan empat rute berbeda dari kantor pusat.

Alasannya, skenario mengharuskan seluruh gerai diringkas menjadi satu rute di HQ. Dengan blok `/21`, R-HQ cukup memiliki satu rute menuju seluruh jaringan gerai melalui R-WAN.

Selain itu, blok tersebut masih menyediakan ruang untuk empat gerai tambahan tanpa mengubah rute ringkasan yang sudah ada.

## 2.3 Keputusan Desain Kedua — Routing Hub-and-Spoke

**Durasi:** 01:50–02:45  
**Pembicara:** Rifat Adly Juliandra

### Keputusan yang Diambil

Menggunakan:

- Static routing.
- Arsitektur hub-and-spoke.
- R-WAN sebagai router agregasi.
- Default route pada router gerai.
- Route summarization pada R-HQ.

### Pembagian Routing

| Perangkat | Tugas Routing |
|---|---|
| R-HQ | Satu rute ringkasan menuju seluruh jaringan gerai |
| R-WAN | Empat rute spesifik menuju masing-masing gerai |
| R-G1 | Default route menuju R-WAN |
| R-G2 | Default route menuju R-WAN |
| R-G3 | Default route menuju R-WAN |
| R-G4 | Default route menuju R-WAN |

### Script Presentasi

Keputusan desain kedua adalah penggunaan static routing dengan arsitektur hub-and-spoke.

Dalam rancangan kami, R-HQ tidak terhubung langsung ke setiap router gerai. R-HQ terhubung ke R-WAN sebagai router agregasi, kemudian R-WAN meneruskan koneksi ke empat gerai.

Pembagian tugas routing dibuat seperti berikut.

R-HQ hanya memiliki satu rute ringkasan menuju `10.101.8.0/21` dengan next hop `10.101.255.2`, yaitu alamat R-WAN.

Selanjutnya, R-WAN memiliki empat rute spesifik menuju masing-masing jaringan gerai, yaitu Gerai 1 sampai Gerai 4.

Sementara itu, setiap router gerai menggunakan default route menuju R-WAN.

Alternatif yang tidak kami pilih adalah menghubungkan R-HQ langsung ke seluruh gerai dengan empat rute berbeda atau menggunakan routing dinamis seperti OSPF.

Kami memilih static routing karena jumlah gerai pada skenario ini hanya empat dan topologinya relatif tetap, sehingga konfigurasi lebih sederhana dan mudah diperiksa.

Kami juga tidak menerapkan jalur WAN cadangan karena skenario tidak mewajibkan redundansi.

Konsekuensinya, apabila salah satu tautan WAN gerai terputus, gerai tersebut kehilangan komunikasi dengan kantor pusat sampai koneksi dipulihkan. Namun, gerai lainnya tetap beroperasi.

## 2.4 Keputusan Desain Ketiga — Segmentasi VLAN dan ACL

**Durasi:** 02:45–03:40  
**Pembicara:** Nadya Az-Zahra

### Keputusan yang Diambil

Menggunakan segmentasi jaringan berdasarkan fungsi:

| VLAN | Nama | Fungsi |
|---|---|---|
| 210 | Kasir | Operasional transaksi |
| 220 | Gudang | Operasional inventaris |
| 230 | WiFi Pelanggan | Akses internet pelanggan |
| 299 | Manajemen | Pengelolaan perangkat jaringan |

### Kebijakan ACL

| Sumber | Tujuan | Kebijakan |
|---|---|---|
| Kasir | Server POS `10.101.0.67` | Diizinkan TCP 443 |
| Kasir | Server Inventaris `10.101.0.68` | Ditolak |
| Gudang | Server Inventaris `10.101.0.68` | Diizinkan TCP 443 |
| WiFi Pelanggan | DNS `10.101.0.66` | Diizinkan |
| WiFi Pelanggan | Jaringan internal | Ditolak |
| WiFi Pelanggan | Internet | Diizinkan |

### Script Presentasi

Keputusan desain ketiga adalah pemisahan jaringan berdasarkan fungsi menggunakan VLAN dan penerapan Access Control List atau ACL.

Pada setiap gerai, kami memisahkan jaringan menjadi VLAN 210 untuk Kasir, VLAN 220 untuk Gudang, VLAN 230 untuk WiFi Pelanggan, dan VLAN 299 untuk Manajemen.

Pemisahan ini dilakukan agar setiap kelompok perangkat memiliki jaringan dan kebijakan akses masing-masing.

Untuk jaringan Kasir, kami menerapkan extended ACL bernama `KASIR-IN` pada router gerai, tepatnya secara inbound pada subinterface VLAN 210.

Kasir hanya diperbolehkan mengakses server POS dengan alamat `10.101.0.67` menggunakan TCP port 443 serta layanan DNS dan DHCP yang diperlukan.

Untuk Gudang, akses hanya diperbolehkan menuju server Inventaris dengan alamat `10.101.0.68` menggunakan TCP port 443, selain layanan DNS dan DHCP.

Sementara itu, WiFi Pelanggan diperbolehkan mengakses DNS dan internet, tetapi ditolak ketika mencoba mengakses jaringan internal.

Alternatif yang tidak kami pilih adalah membiarkan seluruh perangkat berada dalam satu jaringan tanpa segmentasi atau menempatkan seluruh pembatasan hanya di kantor pusat.

Kami memilih ACL pada router gerai karena penyaringan dilakukan sedekat mungkin dengan sumber lalu lintas. Dengan demikian, paket yang tidak diizinkan dapat dihentikan sebelum melewati jaringan WAN.

Hal ini juga membantu mengurangi lalu lintas yang tidak diperlukan menuju kantor pusat.

## 2.5 Penutup Konteks dan Keputusan Desain

**Durasi:** 03:40–04:00  
**Pembicara:** Rifat

### Script Presentasi

Jadi, tiga keputusan utama kami adalah penggunaan VLSM dan route summarization, static routing hub-and-spoke, serta segmentasi VLAN dengan ACL.

Ketiga keputusan tersebut saling mendukung agar jaringan dapat berkembang, komunikasi antar-lokasi berjalan, dan setiap segmen tetap memiliki batasan akses sesuai kebutuhan bisnis.

Selanjutnya, kami akan membuktikan implementasi tersebut secara langsung melalui Cisco Packet Tracer.

---

# 3. BAGIAN 2 — DEMO LANGSUNG

**Durasi: 7 menit**

Demo wajib membuktikan empat hal:

1. Konektivitas antar-lokasi berfungsi.
2. Kebijakan keamanan berhasil menolak akses yang seharusnya ditolak.
3. Klien mendapatkan alamat melalui DHCP relay dari lokasi jauh.
4. Satu skenario kegagalan disimulasikan langsung beserta layanan yang tetap berjalan.

## 3.1 Persiapan Demo

Sebelum presentasi, pastikan file Cisco Packet Tracer sudah dibuka.

### Perangkat yang Digunakan

| Perangkat | Fungsi |
|---|---|
| R-HQ | Membuktikan routing kantor pusat |
| R-WAN | Membuktikan agregasi routing dan simulasi kegagalan |
| R-G1 | Membuktikan DHCP relay dan ACL gerai |
| R-G2 | Pembanding konektivitas ketika G1 terputus |
| PC-Kasir-G1 | Pengujian DHCP dan kebijakan Kasir |
| Server-DHCP-DNS | Membuktikan layanan DHCP terpusat |
| Server-POS | Membuktikan akses yang diizinkan |
| Server-Inventaris | Membuktikan akses yang ditolak untuk Kasir |
| HP-Pelanggan-G1 | Pengujian akses internet pelanggan |

### Pembagian Demo

| Anggota | Tugas |
|---|---|
| Rifat | Routing, konektivitas, dan simulasi WAN |
| Rama | DHCP relay dan server |
| Nadya | Pembuktian ACL |
| Enjelin | Penjelasan subnet dan addressing |

## 3.2 DEMO 1 — Membuktikan Konektivitas Antar-Lokasi

**Durasi:** 00:00–01:30  
**Pembicara:** Rifat

### Tujuan

Membuktikan bahwa jaringan kantor pusat dapat menjangkau jaringan gerai melalui R-WAN.

### Langkah 1 — Tampilkan Topologi

1. Buka Cisco Packet Tracer.
2. Tampilkan keseluruhan topologi.

### Script

Pada demo pertama, kami akan membuktikan konektivitas antara kantor pusat dan jaringan gerai.

Seperti yang terlihat pada topologi, R-HQ terhubung ke R-WAN. Selanjutnya, R-WAN menghubungkan kantor pusat dengan empat router gerai.

Arsitektur ini menggunakan konsep hub-and-spoke, dengan R-WAN sebagai titik agregasi koneksi WAN.

Untuk membuktikan konektivitas, kami akan melakukan pengujian langsung menggunakan perintah ping dan memeriksa tabel routing pada router.

### Langkah 2 — Periksa Routing R-HQ

1. Klik router R-HQ.
2. Pilih tab CLI.
3. Masuk ke privileged EXEC mode.
4. Jalankan:

```bash
enable
show ip route
```

Cari baris:

```text
S 10.101.8.0/21 [1/0] via 10.101.255.2
```

### Penjelasan

- `S` berarti static route.
- `10.101.8.0/21` merupakan jaringan ringkasan seluruh gerai.
- `10.101.255.2` merupakan next hop menuju R-WAN.

### Script

Pada tabel routing R-HQ, terlihat bahwa seluruh jaringan gerai diringkas menjadi satu jaringan, yaitu `10.101.8.0/21`.

Next hop yang digunakan adalah `10.101.255.2`, yaitu alamat antarmuka R-WAN yang terhubung langsung dengan R-HQ.

Artinya, R-HQ tidak perlu menyimpan empat rute terpisah untuk masing-masing gerai. Seluruh lalu lintas menuju jaringan gerai diteruskan terlebih dahulu ke R-WAN.

### Langkah 3 — Buktikan Konektivitas

Masih pada CLI R-HQ, jalankan:

```bash
ping 10.101.8.254
```

Target: Loopback R-G1.

Kemudian:

```bash
ping 10.101.9.254
```

Target: Loopback R-G2.

### Hasil yang Diharapkan

```text
Success rate is 100 percent (5/5)
```

### Script

Sekarang kami melakukan pengujian ping dari R-HQ menuju Loopback R-G1 dan R-G2.

Hasil pengujian menunjukkan bahwa kedua tujuan dapat dijangkau dengan tingkat keberhasilan 100 persen.

Ini membuktikan bahwa routing dari kantor pusat menuju gerai sudah berjalan melalui R-WAN.

Dengan demikian, komunikasi antar-lokasi berhasil dilakukan.

### Bukti yang Ditampilkan

- Tabel routing R-HQ.
- Ping menuju R-G1.
- Ping menuju R-G2.

## 3.3 DEMO 2 — Membuktikan Kebijakan Keamanan ACL

**Durasi:** 01:30–03:00  
**Pembicara:** Nadya

### Tujuan

Membuktikan bahwa Kasir dapat mengakses server POS, tetapi tidak dapat mengakses server Inventaris.

### Informasi Server

| Server | IP Address | Kebijakan |
|---|---|---|
| Server POS | 10.101.0.67 | Diizinkan TCP 443 |
| Server Inventaris | 10.101.0.68 | Ditolak dari Kasir |

### Langkah 1 — Buktikan Akses yang Diizinkan

1. Klik PC-Kasir-G1.
2. Pilih Desktop.
3. Buka Web Browser.
4. Masukkan:

```text
https://10.101.0.67
```

5. Tekan Enter.

### Hasil yang Diharapkan

Halaman Server POS berhasil dibuka.

### Script

Sekarang kami menguji kebijakan akses pada jaringan Kasir.

Berdasarkan kebutuhan skenario, jaringan Kasir hanya diperbolehkan mengakses server transaksi POS di kantor pusat.

Kami mencoba membuka alamat server POS, yaitu `10.101.0.67` menggunakan HTTPS pada TCP port 443.

Hasilnya, halaman server POS berhasil dibuka. Ini membuktikan bahwa akses yang memang diperbolehkan oleh kebijakan ACL dapat berjalan.

### Langkah 2 — Buktikan Akses yang Ditolak

Masih menggunakan PC-Kasir-G1.

1. Buka Desktop.
2. Pilih Command Prompt.
3. Jalankan:

```bash
ping 10.101.0.68
```

### Hasil yang Diharapkan

```text
Request timed out.
```

Atau seluruh paket mengalami kegagalan.

### Script

Selanjutnya, kami mencoba mengakses server Inventaris dengan alamat `10.101.0.68`.

Hasilnya, koneksi ditolak.

Hal ini sesuai dengan kebijakan yang telah kami tetapkan, karena jaringan Kasir tidak memiliki kebutuhan untuk mengakses server Inventaris.

Dengan demikian, ACL tidak hanya memberikan izin kepada layanan yang diperlukan, tetapi juga membatasi komunikasi yang tidak sesuai dengan kebutuhan operasional.

### Langkah 3 — Tunjukkan ACL yang Bekerja

1. Klik R-G1.
2. Masuk ke CLI.
3. Jalankan:

```bash
enable
show access-lists KASIR-IN
```

Tunjukkan aturan:

```text
permit tcp 10.101.8.0 0.0.0.15 host 10.101.0.67 eq 443
deny ip any any
```

### Penjelasan

- Aturan `permit TCP 443` memperbolehkan Kasir mengakses POS.
- Aturan `deny ip any any` membatasi tujuan lainnya.
- ACL dipasang pada subinterface VLAN 210 secara inbound.

### Script

Jika kita melihat konfigurasi KASIR-IN pada R-G1, terdapat aturan yang mengizinkan jaringan Kasir menuju server POS pada TCP port 443.

Setelah aturan izin tersebut, terdapat aturan `deny ip any any` yang menolak lalu lintas lainnya.

ACL ini diterapkan secara inbound pada subinterface VLAN 210 di R-G1.

Artinya, penyaringan dilakukan ketika lalu lintas dari Kasir memasuki router, sebelum diteruskan menuju jaringan lain.

Pengujian tadi membuktikan bahwa kebijakan akses Kasir sudah sesuai dengan rancangan.

### Bukti yang Ditampilkan

- Browser PC-Kasir-G1 berhasil membuka POS.
- Ping menuju Inventaris gagal.
- ACL KASIR-IN.

## 3.4 DEMO 3 — Membuktikan DHCP Relay dari Lokasi Jauh

**Durasi:** 03:00–04:15  
**Pembicara:** Fransiskus Ezekiel Rama Apriliano

### Tujuan

Membuktikan bahwa PC di gerai mendapatkan alamat IP dari DHCP server yang berada di kantor pusat.

### Informasi DHCP

| Parameter | Nilai |
|---|---|
| DHCP Server | 10.101.0.66 |
| Network | 10.101.8.0 |
| Subnet Mask | 255.255.255.240 |
| Default Gateway | 10.101.8.1 |
| Start IP | 10.101.8.2 |
| DNS Server | 10.101.0.66 |

### Langkah 1 — Tampilkan Server DHCP

1. Klik Server-DHCP-DNS.
2. Pilih tab Services.
3. Pilih DHCP.
4. Pastikan layanan DHCP dalam kondisi On.
5. Tunjukkan pool G1-Kasir.

### Script

Pada bagian ini, kami akan menunjukkan layanan DHCP yang dipusatkan di kantor pusat.

Server DHCP dan DNS menggunakan alamat `10.101.0.66`.

Server ini menyediakan beberapa pool alamat untuk jaringan HQ dan seluruh gerai.

Sebagai contoh, pool G1-Kasir menggunakan jaringan `10.101.8.0/28`, dengan gateway `10.101.8.1`.

Dengan DHCP terpusat, pengelolaan alamat IP dapat dilakukan dari satu server tanpa harus menyediakan server DHCP tersendiri di setiap gerai.

### Langkah 2 — Tunjukkan DHCP Relay pada R-G1

1. Klik R-G1.
2. Masuk ke CLI.
3. Jalankan:

```bash
enable
show running-config
```

Cari konfigurasi:

```text
interface GigabitEthernet0/0.210
 encapsulation dot1Q 210
 ip address 10.101.8.1 255.255.255.240
 ip helper-address 10.101.0.66
```

### Penjelasan

1. Klien DHCP mengirimkan permintaan broadcast.
2. Router menerima permintaan tersebut pada VLAN 210.
3. DHCP relay meneruskan permintaan ke server `10.101.0.66`.
4. Server memberikan alamat IP yang sesuai dengan pool G1-Kasir.

### Script

Agar klien di gerai dapat menggunakan DHCP server yang berada di kantor pusat, kami memasang DHCP relay menggunakan perintah `ip helper-address`.

Pada subinterface GigabitEthernet0/0.210 di R-G1, permintaan DHCP dari jaringan Kasir diteruskan menuju alamat `10.101.0.66`.

Dengan mekanisme ini, permintaan broadcast dari jaringan lokal dapat diteruskan sebagai komunikasi menuju server DHCP di jaringan berbeda.

Inilah yang memungkinkan klien di gerai memperoleh alamat IP dari server pusat.

### Langkah 3 — Buktikan PC Mendapatkan IP

1. Klik PC-Kasir-G1.
2. Pilih Desktop.
3. Buka Command Prompt.
4. Jalankan:

```bash
ipconfig /release
```

Kemudian:

```bash
ipconfig /renew
```

Terakhir:

```bash
ipconfig /all
```

### Hasil yang Diharapkan

```text
IPv4 Address      : 10.101.8.2
Subnet Mask       : 255.255.255.240
Default Gateway   : 10.101.8.1
DHCP Server       : 10.101.0.66
DNS Server        : 10.101.0.66
```

Alamat host dapat berbeda selama masih berada dalam rentang pool.

### Script

Sekarang kami melakukan pembaruan alamat IP pada PC-Kasir-G1 menggunakan DHCP.

Dari hasil ipconfig, terlihat bahwa PC mendapatkan alamat IP dari jaringan `10.101.8.0/28`.

Gateway yang diperoleh adalah `10.101.8.1`, sedangkan DHCP server yang tercatat adalah `10.101.0.66`.

Karena DHCP server berada di kantor pusat dan klien berada di Gerai 1, hasil ini membuktikan bahwa DHCP relay sudah bekerja dengan benar.

### Bukti yang Ditampilkan

- DHCP Server dalam kondisi On.
- Pool G1-Kasir.
- Konfigurasi `ip helper-address`.
- Hasil `ipconfig /all`.

## 3.5 DEMO 4 — Simulasi Kegagalan Jaringan WAN

**Durasi:** 04:15–06:30  
**Pembicara:** Rifat Adly Juliandra

### Tujuan

Membuktikan dampak ketika salah satu koneksi WAN gerai terputus dan menunjukkan layanan mana yang tetap berjalan.

### Skenario Kegagalan

Memutus koneksi antara:

- R-WAN.
- R-G1.

Link yang digunakan berdasarkan laporan failover:

```text
R-WAN Serial0/0/0
        |
        |
R-G1 Serial0/0/0
```

Alamat jaringan WAN:

```text
10.101.255.4/30
```

**Catatan:** Laporan `failover-tim-01.txt` menyebut pemutusan link G1, sedangkan dokumen as-built menyebut G3. Pastikan file Packet Tracer, laporan failover, dan penjelasan lisan menggunakan skenario yang sama.

### Langkah 1 — Buktikan Kondisi Normal

Pada R-HQ jalankan:

```bash
ping 10.101.8.254
```

Kemudian:

```bash
ping 10.101.9.254
```

Pastikan keduanya berhasil.

Lanjutkan pada R-WAN:

```bash
show ip interface brief
```

Pastikan interface:

```text
Serial0/0/0   10.101.255.5   up   up
```

### Script

Selanjutnya, kami akan melakukan simulasi kegagalan koneksi WAN.

Sebelum memutus koneksi, kami memastikan terlebih dahulu bahwa Gerai 1 dan Gerai 2 masih dapat dijangkau dari kantor pusat.

Hasil pengujian menunjukkan bahwa kedua gerai dapat berkomunikasi dengan normal.

Kami juga memeriksa status antarmuka Serial0/0/0 pada R-WAN, yang saat ini berada dalam kondisi up/up.

Setelah kondisi awal dipastikan normal, kami akan memutus salah satu koneksi WAN untuk melihat dampaknya terhadap jaringan.

### Langkah 2 — Putuskan Koneksi WAN Gerai 1

Klik R-WAN, masuk ke CLI, kemudian jalankan:

```bash
enable
configure terminal
interface Serial0/0/0
shutdown
end
```

### Script

Sekarang kami melakukan simulasi kegagalan dengan menonaktifkan antarmuka Serial0/0/0 pada R-WAN.

Antarmuka tersebut merupakan jalur komunikasi antara R-WAN dan Gerai 1.

Dengan memutus koneksi ini, kami ingin membuktikan bahwa sistem tidak memiliki jalur cadangan otomatis, sesuai keputusan desain yang telah kami jelaskan sebelumnya.

### Langkah 3 — Buktikan Jaringan yang Terdampak

Kembali ke R-HQ.

Jalankan:

```bash
ping 10.101.8.254
```

Hasil yang diharapkan:

```text
UUUUU
Success rate is 0 percent (0/5)
```

Huruf U menunjukkan Destination Unreachable.

Sekarang uji Gerai 2:

```bash
ping 10.101.9.254
```

Hasil yang diharapkan:

```text
!!!!!
Success rate is 100 percent (5/5)
```

### Script

Setelah link diputus, kami mengulangi pengujian dari R-HQ menuju Gerai 1.

Hasilnya, koneksi menuju Gerai 1 gagal. Hal ini menunjukkan bahwa jaringan Gerai 1 kehilangan jalur komunikasi menuju kantor pusat.

Namun, ketika kami melakukan ping menuju Gerai 2, hasilnya tetap berhasil 100 persen.

Artinya, gangguan pada satu koneksi WAN tidak langsung menyebabkan seluruh jaringan gerai mengalami gangguan.

Gerai lain yang masih memiliki koneksi aktif tetap dapat berkomunikasi dengan kantor pusat.

### Langkah 4 — Jelaskan Layanan yang Tetap Berjalan dan Terhenti

#### Layanan yang Tetap Berjalan

- Koneksi kantor pusat dengan Gerai 2, 3, dan 4.
- Komunikasi lokal pada VLAN Gerai 1.
- Alamat IP DHCP yang sudah diperoleh klien Gerai 1 tetap tersimpan selama lease berlaku.

#### Layanan yang Tidak Berjalan

- Akses Kasir Gerai 1 ke server POS.
- Akses Gudang Gerai 1 ke server Inventaris.
- Permintaan DHCP/DNS baru yang membutuhkan server pusat.
- Akses internet WiFi Pelanggan Gerai 1.
- Akses SSH dari HQ ke R-G1 melalui WAN.

### Script

Dari hasil simulasi, terdapat beberapa layanan yang masih berjalan dan beberapa layanan yang terhenti.

Yang tetap berjalan adalah komunikasi antara kantor pusat dengan gerai lain yang koneksi WAN-nya masih aktif.

Selain itu, klien di Gerai 1 yang sebelumnya sudah memperoleh alamat IP tetap menyimpan alamat tersebut, dan komunikasi lokal dalam VLAN yang sama tetap dapat berjalan.

Sementara itu, layanan yang membutuhkan komunikasi melalui WAN menuju kantor pusat akan terganggu.

Contohnya, Kasir tidak dapat mengakses server POS, Gudang tidak dapat mengakses server Inventaris, dan WiFi Pelanggan kehilangan akses internet.

Klien Gerai 1 juga tidak dapat menghubungi DHCP dan DNS pusat selama koneksi terputus.

Hal ini membuktikan bahwa desain kami tidak menyediakan redundansi otomatis. Gangguan pada link WAN akan menghentikan komunikasi lintas lokasi untuk gerai yang terdampak, tetapi tidak otomatis mematikan seluruh jaringan.

### Langkah 5 — Jelaskan Fungsi Null0

Jika masih tersedia waktu, tampilkan R-WAN:

```bash
show ip route
```

Jelaskan keberadaan rute:

```text
S 10.101.8.0/21 is directly connected, Null0
```

### Script

Ada satu hal teknis yang juga kami perhatikan ketika melakukan simulasi ini, yaitu penggunaan rute Null0 pada R-WAN.

Rute tersebut berfungsi sebagai blackhole route untuk jaringan ringkasan `10.101.8.0/21`.

Ketika rute spesifik menuju Gerai 1 menghilang akibat link terputus, paket yang menuju jaringan Gerai 1 akan ditangkap oleh rute Null0.

Dengan demikian, paket tidak dikirim kembali melalui default route menuju R-HQ sehingga mencegah terjadinya routing loop.

Jadi, meskipun koneksi Gerai 1 terputus, mekanisme routing tetap dapat menangani kondisi tersebut dengan benar.

## 3.6 DEMO 5 — Memulihkan Koneksi dan Penutup

**Durasi:** 06:30–07:00  
**Pembicara:** Rifat

### Langkah 1 — Pulihkan Koneksi WAN

Di R-WAN:

```bash
enable
configure terminal
interface Serial0/0/0
no shutdown
end
```

Periksa:

```bash
show ip interface brief
```

Pastikan:

```text
Serial0/0/0   10.101.255.5   up   up
```

### Langkah 2 — Buktikan Koneksi Kembali

Dari R-HQ:

```bash
ping 10.101.8.254
```

Hasil yang diharapkan:

```text
!!!!!
Success rate is 100 percent (5/5)
```

### Script Penutup

Setelah simulasi selesai, kami memulihkan koneksi dengan mengaktifkan kembali antarmuka Serial0/0/0 menggunakan perintah `no shutdown`.

Kami kemudian memeriksa status antarmuka dan mengulangi ping dari R-HQ menuju Gerai 1.

Hasilnya, koneksi kembali berhasil dengan tingkat keberhasilan 100 persen.

Dengan demikian, simulasi ini membuktikan bahwa ketika link WAN mengalami gangguan, jaringan gerai yang terdampak kehilangan komunikasi lintas lokasi, sedangkan gerai lainnya tetap berjalan.

Setelah koneksi dipulihkan, komunikasi kembali normal.

Demikian demo implementasi jaringan dari Kelompok 1.

Terima kasih.

---

# 4. CHECKLIST PERSIAPAN DEMO

Gunakan checklist berikut sebelum hari presentasi.

- [ ] File Packet Tracer sudah dibuka.
- [ ] Seluruh router dan switch dalam kondisi normal.
- [ ] Seluruh interface WAN dalam kondisi up/up.
- [ ] Routing R-HQ sudah benar.
- [ ] R-WAN memiliki rute spesifik menuju empat gerai.
- [ ] Seluruh gerai dapat dijangkau.
- [ ] Server POS aktif.
- [ ] Server Inventaris aktif.
- [ ] Layanan HTTPS tersedia.
- [ ] DHCP server dalam kondisi On.
- [ ] Pool DHCP G1-Kasir tersedia.
- [ ] DHCP relay pada R-G1 sudah benar.
- [ ] PC-Kasir-G1 berhasil mendapatkan IP.
- [ ] ACL KASIR-IN terpasang.
- [ ] Kasir dapat mengakses POS.
- [ ] Kasir tidak dapat mengakses Inventaris.
- [ ] Simulasi WAN G1 berhasil diuji.
- [ ] Gerai 2 tetap dapat diakses saat WAN G1 diputus.
- [ ] Koneksi WAN dapat dipulihkan menggunakan `no shutdown`.
- [ ] Semua anggota memahami seluruh bagian demo.

---

# 5. KUMPULAN PERINTAH CLI

## 5.1 Pemeriksaan Interface

```bash
show ip interface brief
```

**Fungsi:** Memeriksa alamat IP dan status interface.

## 5.2 Pemeriksaan Routing

```bash
show ip route
```

**Fungsi:** Melihat tabel routing.

## 5.3 Pemeriksaan ACL

```bash
show access-lists
```

Atau:

```bash
show access-lists KASIR-IN
```

**Fungsi:** Memeriksa aturan ACL.

## 5.4 Pemeriksaan Konfigurasi

```bash
show running-config
```

**Fungsi:** Melihat konfigurasi perangkat.

## 5.5 Pemeriksaan NAT

```bash
show ip nat translations
show ip nat statistics
```

**Fungsi:** Memeriksa translasi dan statistik NAT.

## 5.6 Pengujian Konektivitas

```bash
ping 10.101.8.254
```

**Fungsi:** Menguji konektivitas menuju R-G1.

## 5.7 Pemeriksaan DHCP Klien

```bash
ipconfig /all
```

**Fungsi:** Melihat alamat IP, subnet mask, gateway, DHCP server, dan DNS server.

## 5.8 Memperbarui DHCP

```bash
ipconfig /release
ipconfig /renew
```

**Fungsi:** Melepas dan meminta kembali alamat IP.

## 5.9 Memutus Interface

```bash
configure terminal
interface Serial0/0/0
shutdown
end
```

**Fungsi:** Mensimulasikan kegagalan koneksi.

## 5.10 Memulihkan Interface

```bash
configure terminal
interface Serial0/0/0
no shutdown
end
```

**Fungsi:** Mengaktifkan kembali koneksi.

---

# 6. PREDIKSI PERTANYAAN DAN JAWABAN DOSEN

## 6.1 Mengapa menggunakan R-WAN?

**Jawaban:**

Karena seluruh jaringan gerai harus diringkas menjadi satu rute dari R-HQ. R-WAN menjadi router agregasi yang menerima satu rute ringkasan dari HQ dan meneruskan paket ke masing-masing gerai berdasarkan rute spesifik.

## 6.2 Mengapa menggunakan static routing daripada OSPF?

**Jawaban:**

Karena jumlah gerai hanya empat dan topologinya relatif tetap. Static routing lebih sederhana, mudah dikontrol, dan mudah diverifikasi untuk kebutuhan skenario ini.

## 6.3 Mengapa menggunakan /21 untuk seluruh gerai?

**Jawaban:**

Karena empat blok /24 gerai berada dalam satu rentang alamat yang kontigu dan dapat diringkas menjadi satu jaringan `10.101.8.0/21`. Blok tersebut juga menyediakan ruang untuk empat gerai tambahan.

## 6.4 Mengapa ACL Kasir dipasang pada R-G1, bukan R-HQ?

**Jawaban:**

Karena penyaringan dilakukan sedekat mungkin dengan sumber lalu lintas. Dengan memasang ACL inbound pada subinterface VLAN 210, paket yang tidak diizinkan dapat dihentikan sebelum melewati WAN.

## 6.5 Mengapa Kasir bisa mengakses POS tetapi tidak Inventaris?

**Jawaban:**

Karena KASIR-IN memiliki aturan permit khusus menuju `10.101.0.67` TCP 443, sedangkan lalu lintas lainnya ditolak oleh aturan `deny ip any any`.

## 6.6 Mengapa DHCP membutuhkan relay?

**Jawaban:**

Karena DHCP menggunakan broadcast pada proses permintaan awal, sedangkan server DHCP berada di jaringan yang berbeda. Perintah `ip helper-address` memungkinkan router meneruskan permintaan tersebut menuju DHCP server pusat.

## 6.7 Apakah ketika WAN putus seluruh jaringan mati?

**Jawaban:**

Tidak. Hanya komunikasi lintas lokasi yang melewati link tersebut yang terganggu. Jaringan lokal dan gerai lain yang masih terhubung tetap berjalan.

## 6.8 Mengapa menggunakan Null0?

**Jawaban:**

Untuk membuang paket yang menuju jaringan gerai ketika rute spesifiknya tidak tersedia. Hal ini mencegah paket kembali ke default route dan membentuk routing loop.

## 6.9 Mengapa tidak menyediakan jalur cadangan?

**Jawaban:**

Karena berdasarkan klarifikasi skenario, jalur WAN cadangan tidak diwajibkan. Konsekuensi desain tersebut adalah gerai berhenti melakukan transaksi yang membutuhkan server pusat ketika koneksi WAN terputus.

## 6.10 Apakah setelah no shutdown semua layanan langsung normal?

**Jawaban:**

Setelah interface kembali up/up dan routing kembali tersedia, komunikasi dapat berjalan kembali. Namun, layanan klien tetap perlu diverifikasi, terutama koneksi server, DNS, dan akses internet.

---

# 7. HAL YANG HARUS DIPERIKSA SEBELUM PRESENTASI

## 7.1 Sinkronisasi Skenario Kegagalan WAN

Terdapat perbedaan dokumentasi:

- Laporan `failover-tim-01.txt` menyebut pemutusan link G1.
- Dokumen as-built menyebut skenario pemutusan link G3.

Pastikan file Packet Tracer, laporan failover, dan penjelasan presentasi menggunakan skenario yang sama.

## 7.2 Pastikan Server Aktif

Periksa:

- Server POS menggunakan IP `10.101.0.67`.
- Server Inventaris menggunakan IP `10.101.0.68`.
- Layanan HTTPS tersedia.
- Server dapat dijangkau ketika koneksi normal.

## 7.3 Pastikan DHCP dan ACL Tidak Bermasalah

Uji DHCP relay dan ACL sebelum presentasi.

Pastikan:

- DHCP server aktif.
- Pool G1-Kasir benar.
- `ip helper-address` mengarah ke `10.101.0.66`.
- ACL mengizinkan DHCP yang diperlukan.
- Klien berhasil mendapatkan IP.

## 7.4 Strategi Penyampaian

1. Jangan membaca seluruh naskah seperti membaca laporan. Gunakan naskah sebagai panduan berbicara.
2. Saat menunjukkan perintah CLI, jelaskan apa yang sedang dibuktikan.
3. Jangan mengklaim koneksi berhasil sebelum hasil pengujian benar-benar terlihat.
4. Saat simulasi kegagalan, jangan terburu-buru memulihkan koneksi sebelum dosen melihat hasil kegagalannya.
5. Setiap anggota harus memahami routing, DHCP, ACL, dan failover, bukan hanya bagian tugasnya.

---

# 8. KESIMPULAN PRESENTASI

Hal terpenting dalam presentasi UAS ini bukan hanya menunjukkan bahwa konfigurasi jaringan berhasil dibuat, tetapi juga membuktikan bahwa setiap keputusan desain memiliki alasan teknis.

### Tiga Keputusan Desain Utama

1. **VLSM dan Route Summarization:** Mengoptimalkan pembagian alamat IP dan menyederhanakan tabel routing.
2. **Static Routing Hub-and-Spoke:** Mengatur komunikasi antara kantor pusat dan seluruh gerai melalui R-WAN.
3. **VLAN dan ACL:** Memisahkan jaringan berdasarkan fungsi dan membatasi akses sesuai kebutuhan bisnis.

### Empat Bukti Utama yang Wajib Ditampilkan dalam Demo

1. Konektivitas antar-lokasi berhasil.
2. Kebijakan ACL menolak akses yang tidak diizinkan.
3. DHCP relay berhasil memberikan alamat IP kepada klien gerai dari server pusat.
4. Simulasi kegagalan WAN menunjukkan jaringan mana yang terdampak dan jaringan mana yang tetap berjalan.

### Pesan Utama yang Harus Disampaikan kepada Dosen

Kelompok kami tidak hanya membangun jaringan yang dapat berkomunikasi, tetapi juga memahami alasan di balik setiap keputusan desain, batasan keamanan yang diterapkan, serta konsekuensi ketika salah satu komponen jaringan mengalami kegagalan.

Dengan demikian, implementasi jaringan tidak hanya berfungsi dalam kondisi normal, tetapi juga telah diuji berdasarkan skenario operasional dan kegagalan yang relevan.
:::

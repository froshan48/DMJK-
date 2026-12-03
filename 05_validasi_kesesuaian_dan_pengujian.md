# **05 — VALIDASI KESESUAIAN, PENGUJIAN KEBERHASILAN, DAN AUDIT KONFIGURASI**

**Proyek:** Jaringan Ritel Multi-Cabang — Skenario D, Tim 01\
**Platform:** Cisco Packet Tracer\
**Acuan utama:** Tutorial Implementasi Jaringan Ritel Multi-Cabang (Skenario D - Tim 01)\
**Dokumen pendamping:**

1. Perancang Addressing
2. Insinyur Routing
3. Insinyur Layanan
4. Insinyur Keamanan

## **1. Tujuan Validasi**

Dokumen ini dibuat sebagai pedoman untuk memeriksa dan memastikan bahwa seluruh implementasi jaringan telah sesuai dengan tutorial dan rancangan yang ditetapkan.

Validasi dilakukan untuk memastikan bahwa konfigurasi yang diterapkan bukan hanya berhasil dimasukkan ke perangkat, tetapi juga menghasilkan fungsi dan perilaku jaringan yang benar.

Proses validasi dibagi menjadi tiga tahap utama:

1. **Pemeriksaan konfigurasi (Configuration Audit)**

   Memastikan seluruh konfigurasi perangkat, alamat IP, VLAN, routing, layanan jaringan, dan keamanan telah sesuai dengan rancangan.
2. **Pengujian fungsi (Functional Testing)**

   Memastikan setiap perangkat dan layanan jaringan dapat bekerja sesuai kebutuhan dan kebijakan yang ditentukan.
3. **Pemeriksaan bukti (Evidence Review)**

   Memastikan setiap hasil pengujian memiliki bukti yang dapat diperiksa, seperti output CLI, hasil ping, tampilan layanan, tabel routing, dan screenshot Cisco Packet Tracer.

### **1.1 Status Hasil Pengujian**

Setiap pengujian harus diberikan status berdasarkan hasil aktual.

| Status        | Keterangan                                                                            |
| ------------- | ------------------------------------------------------------------------------------- |
| LULUS         | Konfigurasi sesuai rancangan dan hasil pengujian sesuai dengan hasil yang diharapkan. |
| GAGAL         | Hasil pengujian tidak sesuai dengan hasil yang diharapkan.                            |
| TIDAK SESUAI  | Konfigurasi berbeda dari rancangan, meskipun jaringan masih dapat berjalan.           |
| BELUM DIUJI   | Belum terdapat bukti pengujian yang cukup untuk memastikan keberhasilan.              |
| TIDAK BERLAKU | Fitur memang tidak diterapkan dalam skenario tutorial.                                |

### **1.2 Aturan Pengujian**

Dalam proses validasi, seluruh anggota tim wajib mengikuti ketentuan berikut:

- Setiap pengujian harus mencantumkan perangkat sumber dan perangkat tujuan.
- Hasil aktual harus dibandingkan dengan hasil yang diharapkan.
- Jangan menyatakan konfigurasi berhasil hanya karena perintah konfigurasi diterima oleh perangkat.
- Pengujian yang gagal harus diperiksa penyebabnya sebelum dinyatakan sebagai kesalahan konfigurasi.
- Pengujian yang memang diharapkan gagal karena kebijakan ACL tetap harus dibuktikan melalui pemeriksaan ACL dan counternya.
- Setiap perubahan konfigurasi harus dicatat dan pengujian yang terdampak harus diulang.
- Pengujian pada satu gerai tidak otomatis membuktikan bahwa seluruh gerai sudah benar.
- Seluruh hasil pengujian harus memiliki bukti yang dapat diperiksa kembali.

## **2. Master Acuan Konfigurasi**

Bagian ini digunakan sebagai acuan utama untuk memeriksa kesesuaian seluruh konfigurasi yang dikerjakan oleh empat peran.

Seluruh anggota tim harus menggunakan nilai konfigurasi yang konsisten agar tidak terjadi perbedaan antara dokumen addressing, routing, layanan, dan keamanan.

### **2.1 Addressing Headquarters (HQ)**

| VLAN | Nama VLAN | Network        | Subnet Mask     | Gateway     |
| ---- | --------- | -------------- | --------------- | ----------- |
| 110  | ADMIN     | 10.101.0.0/26  | 255.255.255.192 | 10.101.0.1  |
| 120  | SERVER    | 10.101.0.64/28 | 255.255.255.240 | 10.101.0.65 |
| 199  | MGMT      | 10.101.0.80/28 | 255.255.255.240 | 10.101.0.81 |

Alamat perangkat utama:

| Perangkat         | IP Address     | Gateway     |
| ----------------- | -------------- | ----------- |
| Server-DHCP-DNS   | 10.101.0.66/28 | 10.101.0.65 |
| Server-POS        | 10.101.0.67/28 | 10.101.0.65 |
| Server-Inventaris | 10.101.0.68/28 | 10.101.0.65 |
| SW-HQ             | 10.101.0.82/28 | 10.101.0.81 |
| PC-Mgmt-HQ        | 10.101.0.83/28 | 10.101.0.81 |

### **2.2 Addressing Gerai**

Pola addressing berikut digunakan untuk empat gerai. Nilai `N` merupakan oktet ketiga yang disesuaikan dengan nomor gerai.

| VLAN | Nama VLAN      | Network        | Gateway     |
| ---- | -------------- | -------------- | ----------- |
| 210  | KASIR          | 10.101.N.0/28  | 10.101.N.1  |
| 220  | GUDANG         | 10.101.N.16/28 | 10.101.N.17 |
| 299  | MGMT           | 10.101.N.32/28 | 10.101.N.33 |
| 230  | WIFI-PELANGGAN | 10.101.N.64/26 | 10.101.N.65 |

Pembagian nilai `N`:

| Gerai | Nilai N |
| ----- | ------- |
| G1    | 8       |
| G2    | 9       |
| G3    | 10      |
| G4    | 11      |

Loopback router gerai:

| Router | IP Loopback   |
| ------ | ------------- |
| R-G1   | 10.101.8.254  |
| R-G2   | 10.101.9.254  |
| R-G3   | 10.101.10.254 |
| R-G4   | 10.101.11.254 |

### **2.3 Addressing WAN**

| Link         | Network          | IP Sisi Pertama | IP Sisi Kedua |
| ------------ | ---------------- | --------------- | ------------- |
| R-HQ — R-WAN | 10.101.255.0/30  | 10.101.255.1    | 10.101.255.2  |
| R-WAN — R-G1 | 10.101.255.4/30  | 10.101.255.5    | 10.101.255.6  |
| R-WAN — R-G2 | 10.101.255.8/30  | 10.101.255.9    | 10.101.255.10 |
| R-WAN — R-G3 | 10.101.255.12/30 | 10.101.255.13   | 10.101.255.14 |
| R-WAN — R-G4 | 10.101.255.16/30 | 10.101.255.17   | 10.101.255.18 |

Alamat tambahan:

| Keterangan               | IP Address      |
| ------------------------ | --------------- |
| R-HQ Loopback0           | 10.101.0.254/32 |
| R-WAN Loopback0          | 10.101.0.253/32 |
| R-ISP G0/1               | 203.0.115.1/29  |
| R-HQ G0/0                | 203.0.115.2/29  |
| R-ISP G0/0               | 198.51.100.1/29 |
| Server-Internet          | 198.51.100.2/29 |
| Ringkasan jaringan gerai | 10.101.8.0/21   |
| Blok cadangan gerai 5–8  | 10.101.12.0/22  |

## **3. Validasi Perancang Addressing**

Validasi addressing dilakukan untuk memastikan seluruh pembagian alamat IP, subnet, VLAN, dan gateway sudah sesuai dengan rancangan.

Kesalahan pada tahap addressing dapat menyebabkan perangkat tidak dapat berkomunikasi meskipun konfigurasi routing dan layanan sudah diterapkan.

### **3.1 Pemeriksaan VLAN**

Pada switch HQ dan seluruh switch gerai, jalankan perintah berikut:

```
show vlan brief
show interfaces trunk
show interfaces status
show ip interface brief
```

Kriteria pemeriksaan:

- SW-HQ memiliki VLAN 110 ADMIN.
- SW-HQ memiliki VLAN 120 SERVER.
- SW-HQ memiliki VLAN 199 MGMT.
- Switch gerai memiliki VLAN 210 KASIR.
- Switch gerai memiliki VLAN 220 GUDANG.
- Switch gerai memiliki VLAN 230 WIFI-PELANGGAN.
- Switch gerai memiliki VLAN 299 MGMT.
- Port access sudah ditempatkan pada VLAN yang benar.
- Port trunk menuju router sudah aktif.
- VLAN yang diperlukan sudah diizinkan pada trunk.
- SVI manajemen menggunakan alamat IP yang benar.
- Default gateway switch sesuai dengan gateway VLAN manajemen.

**Hasil dinyatakan GAGAL apabila:**

1. VLAN yang dibutuhkan tidak tersedia.
2. Port perangkat berada pada VLAN yang salah.
3. Trunk tidak aktif.
4. VLAN yang diperlukan tidak diizinkan pada trunk.
5. Alamat IP manajemen tidak sesuai dengan subnet.

### **3.2 Pemeriksaan IP Address Perangkat**

Pada setiap PC, laptop, dan server, buka:

**Desktop > IP Configuration**

Kemudian jalankan:

```
ipconfig /all
```

Periksa hal berikut:

- IP address sesuai dengan subnet perangkat.
- Subnet mask sesuai dengan rancangan.
- Default gateway sesuai dengan VLAN.
- Tidak terdapat alamat IP duplikat.
- Server menggunakan IP statis sesuai tabel.
- Klien DHCP mendapatkan alamat IP dari pool yang benar.
- Tidak ada perangkat DHCP yang mendapatkan alamat APIPA `169.254.x.x`.

### **3.3 Pemeriksaan Perhitungan Subnet**

| Prefix | Subnet Mask     | Jumlah Host Usable |
| ------ | --------------- | ------------------ |
| /30    | 255.255.255.252 | 2                  |
| /28    | 255.255.255.240 | 14                 |
| /26    | 255.255.255.192 | 62                 |
| /21    | 255.255.248.0   | 2046               |

Pemeriksaan harus memastikan bahwa:

- Network ID sesuai dengan rancangan.
- Subnet mask tidak tertukar.
- Gateway berada dalam subnet yang benar.
- Alamat broadcast tidak digunakan sebagai alamat host.
- Tidak terdapat subnet yang saling bertabrakan.
- Jumlah alamat host mencukupi kebutuhan perangkat.

Jangan menganggap konfigurasi benar hanya karena perangkat masih dapat melakukan ping. Kesesuaian subnet tetap harus diperiksa berdasarkan tabel addressing.

## **4. Validasi Insinyur Routing**

Validasi routing dilakukan untuk memastikan seluruh router memiliki jalur komunikasi yang benar menuju HQ, WAN, dan seluruh gerai.

### **4.1 Pemeriksaan Status Interface**

Jalankan pada seluruh router:

```
show ip interface brief
```

Kriteria pemeriksaan:

- Interface yang digunakan memiliki status `up/up`.
- Subinterface VLAN yang digunakan berstatus `up/up`.
- Tidak ada interface aktif yang menggunakan IP address salah.
- Interface yang tidak digunakan boleh berada pada kondisi administratively down.
- Seluruh interface WAN yang digunakan telah aktif.
- Tidak terdapat kesalahan alamat IP pada interface yang saling terhubung.

Apabila interface menunjukkan `down/down` atau `up/down`, lakukan pemeriksaan koneksi fisik, konfigurasi interface, dan konfigurasi pada sisi router lawan.

### **4.2 Pengujian Koneksi WAN**

Lakukan pengujian berikut:

| Sumber | Tujuan | Perintah             | Hasil yang Diharapkan |
| ------ | ------ | -------------------- | --------------------- |
| R-HQ   | R-WAN  | `ping 10.101.255.2`  | Berhasil              |
| R-WAN  | R-HQ   | `ping 10.101.255.1`  | Berhasil              |
| R-WAN  | R-G1   | `ping 10.101.255.6`  | Berhasil              |
| R-WAN  | R-G2   | `ping 10.101.255.10` | Berhasil              |
| R-WAN  | R-G3   | `ping 10.101.255.14` | Berhasil              |
| R-WAN  | R-G4   | `ping 10.101.255.18` | Berhasil              |

Pengujian tambahan:

| Sumber | Tujuan | Perintah             | Hasil yang Diharapkan |
| ------ | ------ | -------------------- | --------------------- |
| R-G1   | R-WAN  | `ping 10.101.255.5`  | Berhasil              |
| R-G2   | R-WAN  | `ping 10.101.255.9`  | Berhasil              |
| R-G3   | R-WAN  | `ping 10.101.255.13` | Berhasil              |
| R-G4   | R-WAN  | `ping 10.101.255.17` | Berhasil              |

Apabila pengujian gagal, periksa:

1. Status interface kedua router.
2. IP address dan subnet mask.
3. Koneksi kabel atau serial.
4. Konfigurasi clock rate jika diperlukan pada sisi DCE.
5. Konfigurasi routing menuju jaringan tujuan.

### **4.3 Pengujian Routing Antar-Lokasi**

Pada R-HQ, lakukan:

```
ping 10.101.8.254
ping 10.101.9.254
ping 10.101.10.254
ping 10.101.11.254
ping 10.101.0.253
```

Hasil yang diharapkan adalah seluruh alamat tujuan tersebut dapat dijangkau.

Pada R-G1, lakukan pengujian menggunakan source Loopback0:

```
ping 10.101.255.1 source Loopback0
ping 10.101.0.65 source Loopback0
```

Hasil yang diharapkan adalah berhasil.

**Catatan:** Ping dari R-G1 menuju `10.101.255.1` tanpa menentukan source dapat gagal karena alamat sumber otomatis berasal dari interface serial. Desain rute balik yang digunakan tidak selalu menyediakan jalur untuk alamat sumber tersebut. Gunakan pengujian dengan `source Loopback0` untuk memeriksa jalur sesuai rancangan.

### **4.4 Pemeriksaan Routing Table**

Jalankan pada router:

```
show ip route
```

Kriteria pada R-HQ:

- Terdapat rute ringkasan `10.101.8.0/21` melalui `10.101.255.2`.
- Rute menuju jaringan gerai sesuai rancangan.
- Terdapat host route menuju Loopback0 R-WAN.
- Default route menuju ISP sesuai konfigurasi tutorial.

Kriteria pada R-WAN:

- Terdapat rute menuju jaringan HQ.
- Terdapat rute menuju seluruh jaringan gerai.
- Terdapat rute Null0 untuk `10.101.12.0/22`.

Pengujian rute Null0:

```
ping 10.101.12.1
```

Hasil yang diharapkan adalah paket tidak diteruskan ke jaringan lain karena blok tersebut diarahkan ke Null0.

Pemeriksaan tambahan:

```
show running-config
```

Pastikan konfigurasi static route dan next-hop sesuai dengan tutorial.

### **4.5 Pemeriksaan Redundansi**

Dalam tutorial dasar, topologi menggunakan satu R-WAN dan satu jalur utama untuk setiap gerai.

Oleh karena itu:

- Status redundansi: **TIDAK DIIMPLEMENTASIKAN**.
- Jangan menyatakan failover otomatis sudah berhasil.
- Catat R-WAN dan jalur tunggal sebagai *single point of failure*.
- Apabila tim menambahkan router atau link cadangan, pengujian failover harus dibuat secara terpisah.

## **5. Validasi Insinyur Layanan**

Validasi layanan dilakukan untuk memastikan DHCP, DNS, NAT, dan layanan server berjalan sesuai dengan kebutuhan jaringan.

### **5.1 Pengujian DHCP**

Pada Server-DHCP-DNS:

1. Buka menu **Services**.
2. Pilih **DHCP**.
3. Pastikan layanan DHCP dalam kondisi On.
4. Periksa setiap pool.
5. Cocokkan default gateway, DNS server, start IP, subnet mask, dan jumlah maksimum pengguna dengan rancangan.

Pada router gerai, periksa konfigurasi:

```
show running-config
```

Pastikan `ip helper-address` pada subinterface yang memerlukan DHCP mengarah ke:

```
10.101.0.66
```

Pada PC klien, jalankan:

```
ipconfig /release
ipconfig /renew
ipconfig /all
```

Kriteria lulus:

- Klien memperoleh alamat IP secara otomatis.
- IP berasal dari pool VLAN yang benar.
- Gateway sesuai dengan VLAN.
- DNS server mengarah ke `10.101.0.66`.
- Klien tidak memperoleh alamat APIPA.
- Klien tidak mendapatkan alamat dari pool gerai lain.

Jika klien memperoleh alamat IP tetapi gateway atau DNS salah, konfigurasi DHCP belum dapat dinyatakan lulus.

### **5.2 Pengujian DNS**

Pada Server-DHCP-DNS:

1. Buka **Services > DNS**.
2. Pastikan DNS dalam kondisi On.
3. Periksa seluruh DNS record.
4. Cocokkan nama domain dan alamat IP dengan rancangan.

Dari PC klien, jalankan:

```
nslookup web.internet.test
```

Kemudian:

```
ping web.internet.test
```

Hasil yang diharapkan:

- Nama domain berhasil diterjemahkan.
- Alamat hasil resolusi adalah `198.51.100.2`.
- Klien dapat mengakses nama domain apabila akses jaringan dan kebijakan keamanan mengizinkan.

Jika ping menggunakan IP berhasil tetapi nama domain gagal, periksa konfigurasi DNS.

### **5.3 Pemeriksaan IP Server**

Periksa konfigurasi IP masing-masing server.

| Server            | IP Address      | Gateway      |
| ----------------- | --------------- | ------------ |
| Server-DHCP-DNS   | 10.101.0.66/28  | 10.101.0.65  |
| Server-POS        | 10.101.0.67/28  | 10.101.0.65  |
| Server-Inventaris | 10.101.0.68/28  | 10.101.0.65  |
| Server-Internet   | 198.51.100.2/29 | 198.51.100.1 |

Kriteria lulus:

- IP address benar.
- Subnet mask benar.
- Default gateway benar.
- Tidak ada alamat IP duplikat.
- Layanan yang diwajibkan tutorial telah aktif.

### **5.4 Pengujian NAT Overload**

Setelah PC yang diizinkan menghasilkan trafik menuju Server-Internet, jalankan pada R-HQ:

```
show ip nat translations
show ip nat statistics
```

Kriteria lulus:

- Trafik dari sumber yang diizinkan menghasilkan translasi NAT.
- Translasi menggunakan alamat publik simulasi yang sesuai.
- Counter NAT bertambah setelah trafik dibuat.
- Trafik dari jaringan yang tidak diizinkan tidak diklaim berhasil melalui NAT.

Pengujian dari PC-Admin-HQ:

```
ping 198.51.100.2
```

Kemudian buka browser:

```
http://web.internet.test
```

Hasil yang diharapkan adalah koneksi menuju Server-Internet berhasil dan halaman web dapat ditampilkan.

### **5.5 Pemeriksaan Port Forwarding**

Status pada tutorial: **TIDAK DIIMPLEMENTASIKAN**.

Tidak terdapat konfigurasi port forwarding untuk mempublikasikan layanan internal ke internet.

Oleh karena itu:

- Jangan menyatakan port forwarding sudah berhasil.
- Jangan menyatakan server internal dapat diakses dari internet.
- Jika fitur ditambahkan, dokumentasikan pemetaan port, layanan, aturan keamanan, dan hasil pengujian secara terpisah.

## **6. Validasi Insinyur Keamanan**

Validasi keamanan dilakukan untuk memastikan bahwa setiap kebijakan akses diterapkan dengan benar. Pengujian harus membuktikan bahwa akses yang diizinkan dapat berjalan dan akses yang dilarang benar-benar dibatasi.

### **6.1 Pemeriksaan ACL**

Pada router, jalankan:

```
show access-lists
```

Kemudian periksa interface:

```
show ip interface
```

Kriteria lulus:

- ACL KASIR-IN terpasang inbound pada subinterface VLAN 210.
- ACL GUDANG-IN terpasang inbound pada subinterface VLAN 220.
- ACL WIFI-IN terpasang inbound pada subinterface VLAN 230.
- ACL OUTSIDE-IN terpasang sesuai tutorial pada interface sisi ISP R-HQ.
- Urutan aturan ACL sesuai rancangan.
- Aturan permit tidak tertutup oleh deny sebelumnya.
- Counter permit bertambah ketika akses yang diizinkan diuji.
- Counter deny bertambah ketika akses yang dilarang diuji.

**Catatan:** ACL dalam rancangan ini bersifat stateless. Jangan menyebutnya sebagai firewall stateful.

### **6.2 Matriks Pengujian Akses**

Lakukan pengujian dari perangkat sumber yang sesuai.

| No. | Sumber          | Tujuan            | Pengujian  | Hasil yang Diharapkan     |
| --- | --------------- | ----------------- | ---------- | ------------------------- |
| 1   | PC-Kasir-G1     | Server-POS        | HTTPS/Ping | Berhasil sesuai kebijakan |
| 2   | PC-Kasir-G1     | Server-Inventaris | HTTPS/Ping | Gagal                     |
| 3   | PC-Kasir-G1     | PC-Gudang-G1      | Ping       | Gagal                     |
| 4   | PC-Kasir-G1     | Gateway KASIR     | Ping       | Gagal sesuai ACL          |
| 5   | PC-Gudang-G1    | Server-Inventaris | HTTPS/Ping | Berhasil sesuai kebijakan |
| 6   | PC-Gudang-G1    | Server-POS        | HTTPS/Ping | Gagal                     |
| 7   | PC-Gudang-G1    | PC-Kasir-G1       | Ping       | Gagal                     |
| 8   | HP-Pelanggan-G1 | Server-POS        | HTTPS/Ping | Gagal                     |
| 9   | HP-Pelanggan-G1 | Server-Inventaris | HTTPS/Ping | Gagal                     |
| 10  | HP-Pelanggan-G1 | Server-Internet   | Web/Ping   | Berhasil                  |
| 11  | HP-Pelanggan-G1 | PC Internal       | Ping       | Gagal                     |
| 12  | PC-Admin-HQ     | Server-Internet   | Web/Ping   | Berhasil                  |

Setelah setiap pengujian, jalankan kembali:

```
show access-lists
```

Periksa apakah counter ACL berubah sesuai dengan jenis pengujian.

Jika pengujian yang seharusnya ditolak tidak meningkatkan counter deny, periksa kembali interface dan arah pemasangan ACL.

**Penting:** hasil ping yang gagal tidak selalu membuktikan ACL bekerja. Pastikan perangkat tujuan aktif, alamat tujuan benar, dan jalur jaringan tersedia. Periksa counter ACL untuk memastikan paket benar-benar ditolak oleh aturan yang dimaksud.

### **6.3 Pemeriksaan SSH**

Pada router, jalankan:

```
show ip ssh
show running-config
```

Kriteria lulus:

- SSH aktif.
- SSH menggunakan versi 2.
- Domain name sesuai konfigurasi tutorial.
- User lokal tersedia.
- RSA key telah dibuat.
- Konfigurasi VTY menggunakan SSH.
- Telnet tidak digunakan jika memang dibatasi oleh rancangan.
- Akses manajemen dibatasi sesuai ACL MGMT-VTY.

Pengujian:

1. Lakukan koneksi SSH dari PC-Mgmt-HQ.
2. Lakukan pengujian dari perangkat non-manajemen.
3. Pastikan akses dari perangkat yang tidak diizinkan ditolak.

Jangan menampilkan password pada screenshot atau laporan.

### **6.4 Pemeriksaan Hardening Switch**

Jalankan:

```
show running-config
show port-security
show interfaces status
```

Kriteria lulus:

- Port yang tidak digunakan berada dalam kondisi shutdown sesuai rancangan.
- Port end-device menggunakan mode access.
- PortFast diterapkan pada port end-device sesuai konfigurasi.
- Port-security aktif pada port yang ditetapkan.
- Status pelanggaran port-security diperiksa.
- Tidak terdapat port yang berubah menjadi trunk tanpa kebutuhan.

### **6.5 Pemeriksaan Isolasi WiFi dan IoT**

**WiFi pelanggan:**

- Klien WiFi memperoleh alamat IP dari subnet yang benar.
- Klien dapat mengakses internet.
- Klien tidak dapat mengakses server internal yang dibatasi.
- Klien tidak dapat mengakses PC internal yang dibatasi.
- Counter ACL menunjukkan aturan yang sesuai telah digunakan.

**IoT:**

Status isolasi IoT adalah **TIDAK DIIMPLEMENTASIKAN / TIDAK BERLAKU** karena tutorial dasar tidak mendefinisikan VLAN dan perangkat IoT.

Jangan menyatakan isolasi IoT sudah berhasil tanpa implementasi dan pengujian tambahan.

## **7. Validasi Wireless**

Validasi wireless dilakukan untuk memastikan bahwa perangkat pelanggan dapat terhubung ke Access Point, mendapatkan alamat IP yang benar, dan mengakses internet tanpa dapat menjangkau jaringan internal yang dibatasi.

Lakukan pemeriksaan pada setiap Access Point dan perangkat klien.

Kriteria pemeriksaan:

- SSID sesuai dengan rancangan.
- Pengaturan keamanan WiFi sesuai tutorial.
- Klien terhubung ke AP yang benar.
- Klien memperoleh alamat IP dari subnet WiFi gerai yang sesuai.
- Gateway klien adalah `10.101.N.65`.
- DNS klien mengarah ke `10.101.0.66`.
- Klien dapat membuka `http://web.internet.test`.
- Klien tidak dapat menjangkau server internal yang dibatasi ACL.
- Klien tidak dapat menjangkau perangkat internal yang dibatasi ACL.

Jangan menyatakan wireless berhasil hanya karena perangkat menunjukkan status connected.

Koneksi WiFi, pemberian alamat IP, DNS, NAT, dan pembatasan akses merupakan bagian pengujian yang berbeda dan harus diperiksa secara terpisah.

## **8. Validasi IPv6**

Tutorial mengaktifkan IPv6 pada VLAN 110 ADMIN dan VLAN 120 SERVER di HQ.

Pada R-HQ, jalankan:

```
show ipv6 interface brief
show running-config
```

Kriteria lulus:

- Subinterface VLAN 110 memiliki alamat IPv6 sesuai tutorial.
- Subinterface VLAN 120 memiliki alamat IPv6 sesuai tutorial.
- PC-Admin-HQ memiliki konfigurasi IPv6 yang benar.
- Server-POS memiliki konfigurasi IPv6 yang benar.
- Prefix IPv6 sesuai rancangan.
- Default gateway IPv6 sesuai rancangan.

Contoh pengujian dari PC-Admin-HQ:

```
ping 2001:db8:101:120::67
```

Hasil yang diharapkan adalah berhasil.

**Catatan:** jangan menyatakan seluruh jaringan gerai telah menggunakan IPv6 karena cakupan IPv6 pada tutorial dasar hanya VLAN 110 dan VLAN 120 di HQ.

## **9. Formulir Hasil Pengujian**

Bagian ini wajib diisi berdasarkan hasil pengujian aktual. Jangan mengisi hasil berdasarkan perkiraan atau hanya berdasarkan konfigurasi yang sudah dimasukkan.

| ID      | Area       | Sumber          | Tujuan            | Perintah/Aksi                | Hasil yang Diharapkan          | Hasil Aktual | Status | Bukti |
| ------- | ---------- | --------------- | ----------------- | ---------------------------- | ------------------------------ | ------------ | ------ | ----- |
| ADD-01  | Addressing | PC-Admin-HQ     | IP Configuration  | `ipconfig /all`              | IP, mask, gateway sesuai       |              |        |       |
| VLAN-01 | VLAN       | SW-HQ           | VLAN Database     | `show vlan brief`            | VLAN 110/120/199 tersedia      |              |        |       |
| VLAN-02 | Trunk      | SW-G1           | Trunk             | `show interfaces trunk`      | VLAN yang dibutuhkan diizinkan |              |        |       |
| WAN-01  | Routing    | R-HQ            | R-WAN             | `ping 10.101.255.2`          | Berhasil                       |              |        |       |
| WAN-02  | Routing    | R-WAN           | R-G4              | `ping 10.101.255.18`         | Berhasil                       |              |        |       |
| RT-01   | Routing    | R-HQ            | Loopback R-G1     | `ping 10.101.8.254`          | Berhasil                       |              |        |       |
| DHCP-01 | Layanan    | PC-Kasir-G1     | DHCP Server       | `ipconfig /renew`            | IP dan gateway benar           |              |        |       |
| DNS-01  | Layanan    | PC-Admin-HQ     | DNS Server        | `nslookup web.internet.test` | 198.51.100.2                   |              |        |       |
| NAT-01  | Layanan    | PC-Admin-HQ     | Server-Internet   | Ping/Browser                 | Berhasil melalui NAT           |              |        |       |
| ACL-01  | Keamanan   | PC-Kasir-G1     | Server-Inventaris | HTTPS/Ping                   | Gagal sesuai ACL               |              |        |       |
| ACL-02  | Keamanan   | HP-Pelanggan-G1 | Server-Internet   | Browser                      | Berhasil                       |              |        |       |
| ACL-03  | Keamanan   | HP-Pelanggan-G1 | Server Internal   | HTTPS/Ping                   | Gagal sesuai ACL               |              |        |       |
| SSH-01  | Keamanan   | PC-Mgmt-HQ      | Router            | SSH                          | Berhasil                       |              |        |       |
| WIFI-01 | Wireless   | HP-Pelanggan-G1 | DHCP              | IP Configuration             | IP WiFi G1 benar               |              |        |       |
| IPV6-01 | IPv6       | PC-Admin-HQ     | Server-POS        | Ping IPv6                    | Berhasil                       |              |        |       |

Tambahkan baris untuk seluruh gerai dan setiap pengujian tambahan.

**Ketentuan:** satu pengujian pada G1 tidak otomatis membuktikan G2, G3, dan G4 telah sesuai. Pengujian harus dilakukan pada setiap gerai untuk memastikan konfigurasi tidak hanya benar pada satu lokasi.

## **10. Pemeriksaan Silang Empat Dokumen Peran**

Bagian ini digunakan untuk memastikan seluruh dokumen peran memiliki konfigurasi yang konsisten dan tidak saling bertentangan.

| Dokumen Peran        | Hal yang Diperiksa                                                          | Bukti Minimum                                                   |
| -------------------- | --------------------------------------------------------------------------- | --------------------------------------------------------------- |
| Perancang Addressing | Network, prefix, subnet mask, gateway, VLAN, IP statis, DHCP range, WAN /30 | Tabel addressing, `show vlan brief`, `ipconfig /all`            |
| Insinyur Routing     | Interface WAN, next-hop, static route, ringkasan /21, host route, Null0     | `show ip interface brief`, `show ip route`, ping                |
| Insinyur Layanan     | DHCP pool, helper-address, DNS record, IP server, NAT overload              | Tampilan layanan, `ipconfig /all`, `nslookup`, NAT translations |
| Insinyur Keamanan    | ACL, interface dan arah pemasangan, SSH, hardening, akses WiFi              | `show access-lists`, `show ip interface`, hasil uji permit/deny |

### **10.1 Daftar Temuan**

Setiap ketidaksesuaian wajib dicatat agar dapat ditelusuri dan diperbaiki.

| ID Temuan | Dokumen/Perangkat | Konfigurasi Acuan | Kondisi Aktual | Dampak | Tindakan Perbaikan | Status Ulang |
| --------- | ----------------- | ----------------- | -------------- | ------ | ------------------ | ------------ |
| FIND-01   |                   |                   |                |        |                    |              |
| FIND-02   |                   |                   |                |        |                    |              |
| FIND-03   |                   |                   |                |        |                    |              |
| FIND-04   |                   |                   |                |        |                    |              |
| FIND-05   |                   |                   |                |        |                    |              |

Contoh temuan:

1. Gateway klien salah meskipun klien mendapatkan alamat IP.
2. Trunk aktif, tetapi VLAN yang diperlukan tidak diizinkan.
3. Rute ringkasan berubah menjadi beberapa rute /24 tanpa persetujuan.
4. NAT translation tidak muncul setelah klien yang diizinkan mengakses internet.
5. Counter ACL deny tidak bertambah ketika akses yang dilarang diuji.
6. Klien WiFi mendapatkan IP dari pool gerai lain.
7. DHCP tidak memberikan DNS server yang sesuai.
8. Interface WAN aktif tetapi routing antar-lokasi gagal.
9. SSH dapat diakses dari perangkat yang seharusnya tidak diizinkan.

### **10.2 Klasifikasi Perubahan**

Setiap perbedaan dari tutorial harus dikategorikan sebagai berikut:

1. **Kesalahan implementasi**

   Konfigurasi tidak sesuai dengan tutorial dan harus diperbaiki.
2. **Penyesuaian teknis**

   Perubahan dilakukan karena kebutuhan teknis dan wajib disertai alasan, dampak, serta bukti pengujian.
3. **Pengembangan tambahan**

   Fitur di luar skenario dasar yang harus didokumentasikan secara terpisah.

Jangan mengubah nilai acuan secara diam-diam hanya agar hasil pengujian terlihat berhasil.

## **11. Kriteria Kelulusan Akhir**

Implementasi jaringan hanya dapat dinyatakan **LULUS VALIDASI** apabila seluruh kondisi berikut terpenuhi:

### **11.1 Addressing dan VLAN**

- Topologi sesuai dengan tutorial.
- Seluruh VLAN tersedia dan sesuai.
- Access port dan trunk dikonfigurasi dengan benar.
- Seluruh alamat IP sesuai dengan rancangan.
- Subnet mask sesuai dengan prefix.
- Default gateway sesuai dengan VLAN.
- Tidak terdapat alamat IP duplikat.

### **11.2 Routing dan WAN**

- Interface yang digunakan berstatus `up/up`.
- Seluruh link WAN berhasil diuji.
- Routing antar-lokasi sesuai rancangan.
- Rute ringkasan `/21` sesuai.
- Rute Null0 sesuai.
- Jalur menuju HQ dan seluruh gerai dapat dijangkau sesuai skenario pengujian.

### **11.3 Layanan Jaringan**

- DHCP berjalan pada VLAN klien yang dirancang.
- DNS dapat menerjemahkan nama domain dengan benar.
- IP server sesuai dengan rancangan.
- NAT overload berjalan untuk sumber yang diizinkan.
- Klien yang diizinkan dapat mengakses Server-Internet.

### **11.4 Keamanan**

- ACL berhasil membatasi dan mengizinkan akses sesuai kebijakan.
- SSH berjalan sesuai ketentuan keamanan.
- Hardening switch sesuai rancangan.
- Akses manajemen dibatasi.
- WiFi pelanggan terisolasi dari jaringan internal sesuai ACL.

### **11.5 Wireless dan IPv6**

- WiFi pelanggan mendapatkan alamat IP yang benar.
- WiFi pelanggan dapat mengakses internet.
- WiFi pelanggan tidak dapat mengakses jaringan internal yang dibatasi.
- IPv6 pada VLAN 110 dan VLAN 120 HQ berhasil diuji.

### **11.6 Dokumentasi dan Bukti**

- Seluruh temuan kritis telah diperbaiki.
- Semua hasil pengujian memiliki bukti.
- Hasil aktual sudah dicatat.
- Seluruh dokumen peran telah diperiksa silang.
- Tidak terdapat klaim keberhasilan pada fitur yang belum diterapkan.

### **11.7 Aturan Keputusan**

Apabila terdapat satu pengujian kritis dengan status:

- GAGAL
- TIDAK SESUAI
- BELUM DIUJI

maka validasi keseluruhan belum boleh dinyatakan lulus.

Fitur yang memang tidak diterapkan dalam tutorial harus diberi status **TIDAK BERLAKU**, bukan dianggap sebagai keberhasilan implementasi.

## **12. Paket Bukti Pengujian**

Seluruh bukti pengujian harus disimpan dengan nama yang konsisten agar mudah diperiksa oleh anggota tim maupun penguji.

Contoh penamaan:

| Nama File                 | Isi Bukti                       |
| ------------------------- | ------------------------------- |
| EV-01-topologi.png        | Screenshot topologi keseluruhan |
| EV-02-vlan-hq.png         | Pemeriksaan VLAN HQ             |
| EV-03-vlan-gerai-1.png    | Pemeriksaan VLAN Gerai 1        |
| EV-04-routing-rhq.png     | Routing table R-HQ              |
| EV-05-routing-rwan.png    | Routing table R-WAN             |
| EV-06-dhcp-client.png     | Hasil DHCP klien                |
| EV-07-dns-test.png        | Hasil pengujian DNS             |
| EV-08-nat-translation.png | Hasil translasi NAT             |
| EV-09-acl-test.png        | Hasil pengujian ACL             |
| EV-10-ssh-test.png        | Hasil pengujian SSH             |
| EV-11-wifi-test.png       | Hasil pengujian WiFi            |
| EV-12-ipv6-test.png       | Hasil pengujian IPv6            |

Bukti yang wajib dikumpulkan:

1. Screenshot topologi keseluruhan.
2. Output `show ip interface brief` dari seluruh router.
3. Output `show vlan brief` dari switch HQ dan gerai.
4. Output `show interfaces trunk`.
5. Output `show ip route` dari R-HQ dan R-WAN.
6. Output `ipconfig /all` dari perangkat klien.
7. Tampilan konfigurasi DHCP pool.
8. Tampilan DNS record.
9. Output `nslookup web.internet.test`.
10. Output `show ip nat translations`.
11. Output `show ip nat statistics`.
12. Output `show access-lists`.
13. Bukti SSH berhasil dari perangkat manajemen.
14. Bukti akses yang ditolak dari perangkat non-manajemen.
15. Bukti browser klien WiFi membuka halaman internet.
16. Bukti akses internal yang ditolak sesuai ACL.
17. Bukti ping IPv6.
18. Tabel hasil pengujian yang telah diisi.

**Ketentuan bukti:**

- Nama perangkat harus terlihat pada bukti CLI.
- Perintah yang dijalankan harus terlihat.
- Hasil pengujian tidak boleh dipotong sehingga kehilangan konteks.
- Screenshot harus berasal dari pengujian aktual.
- Jangan membuat screenshot simulasi atau mengubah hasil pengujian.
- Setiap bukti harus dapat dihubungkan dengan ID pengujian pada tabel hasil.

## **13. Berita Acara Validasi**

Bagian ini digunakan untuk mencatat hasil akhir proses pemeriksaan jaringan.

| Informasi                      | Keterangan                                       |
| ------------------------------ | ------------------------------------------------ |
| Nama Proyek                    | Jaringan Ritel Multi-Cabang — Skenario D, Tim 01 |
| File Packet Tracer             |                                                  |
| Tanggal Pengujian              |                                                  |
| Nama Penguji                   |                                                  |
| Versi Tutorial                 |                                                  |
| Jumlah Test Case               |                                                  |
| Jumlah Lulus                   |                                                  |
| Jumlah Gagal                   |                                                  |
| Jumlah Tidak Sesuai            |                                                  |
| Jumlah Belum Diuji             |                                                  |
| Jumlah Tidak Berlaku           |                                                  |
| Temuan yang Belum Diselesaikan |                                                  |
| Keputusan Akhir                | LULUS / BELUM LULUS                              |

### **Pernyataan Penguji**

Saya menyatakan bahwa seluruh hasil validasi telah diisi berdasarkan pengujian aktual pada file Cisco Packet Tracer yang digunakan.

Setiap hasil pengujian didasarkan pada bukti konfigurasi dan pengamatan, bukan asumsi atau sekadar keberadaan perintah konfigurasi.

Nama Penguji: \_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_

Tanda Tangan: \_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_

Tanggal: \_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_

## **14. Catatan Batas Cakupan**

Dokumen ini digunakan untuk memvalidasi implementasi dasar sesuai Tutorial Jaringan Ritel Multi-Cabang Skenario D Tim 01.

Beberapa fitur berikut tidak boleh diklaim telah berhasil apabila belum benar-benar diimplementasikan.

| Fitur           | Status pada Tutorial Dasar |
| --------------- | -------------------------- |
| Redundansi WAN  | Tidak diimplementasikan    |
| Port Forwarding | Tidak diimplementasikan    |
| Isolasi IoT     | Tidak diimplementasikan    |

Fitur tersebut hanya dapat dinyatakan berhasil apabila tim telah:

1. Membuat desain tambahan.
2. Menerapkan konfigurasi pada perangkat.
3. Melakukan pengujian sesuai kebutuhan.
4. Memastikan hasil pengujian sesuai dengan tujuan.
5. Menyertakan bukti konfigurasi dan pengujian.

## **15. Kesimpulan**

Validasi merupakan tahap penting untuk memastikan bahwa seluruh implementasi jaringan telah sesuai dengan rancangan dan dapat berfungsi sebagaimana mestinya.

Keberhasilan implementasi tidak hanya ditentukan dari banyaknya konfigurasi yang dimasukkan ke perangkat, tetapi juga dari ketepatan konfigurasi, hasil pengujian, serta bukti yang dapat dipertanggungjawabkan.

Melalui dokumen ini, setiap peran dapat memeriksa kembali hasil pekerjaannya dan memastikan bahwa konfigurasi addressing, routing, layanan, serta keamanan saling mendukung dan tidak bertentangan.

**Implementasi jaringan dinyatakan sesuai apabila konfigurasi, hasil pengujian, dan bukti yang dikumpulkan menunjukkan perilaku yang konsisten dengan tutorial.**

**Catatan akhir:** Sebelum dokumen ini digunakan sebagai acuan final, cocokkan kembali detail alamat IPv6, nama DNS, nama ACL, dan nama interface dengan tutorial utama serta file Packet Tracer yang benar-benar digunakan. Jangan menganggap nilai yang belum diverifikasi sebagai konfigurasi aktual.
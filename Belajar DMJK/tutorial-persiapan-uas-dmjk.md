# Tutorial Persiapan UAS DMJK Pekan 16 — Apa yang Harus Kalian Lakukan?

Saya susun panduan ini sebagai **urutan pekerjaan yang harus kalian lakukan sebelum UAS, saat presentasi dan demo, saat praktik individual, serta saat mengerjakan teori**.

Kita akan menggunakan pendekatan sederhana: bukan hanya menghafal perintah Cisco, tetapi memahami apa yang harus diperiksa, bagaimana cara mengujinya, bagaimana memperbaikinya, dan bagaimana membuktikan hasilnya.

Ada tiga hal besar yang harus kalian persiapkan:

1. **Persiapan kelompok:** memastikan jaringan NusantaraNet berjalan dan siap didemonstrasikan.
2. **Persiapan individual:** setiap anggota mampu memperbaiki konfigurasi sendiri, menerapkan kebijakan akses, dan menambahkan segmen baru.
3. **Persiapan teori:** mampu menganalisis hasil pengujian, menghitung subnet, dan merancang aturan akses.

> **Prioritas belajar kalian: 45% — Praktik individual**
>
> Ini komponen terbesar UAS. Jangan sampai seluruh waktu habis untuk mempersiapkan demo kelompok, tetapi setiap anggota belum mampu mengerjakan konfigurasi sendiri.

---

# BAGIAN 1 — Persiapan sebelum hari UAS

## Langkah 1. Pastikan file jaringan kelompok sudah benar

Sebelum berlatih presentasi, buka file Cisco Packet Tracer proyek kelompok kalian.

Lakukan pemeriksaan secara berurutan.

```mermaid
flowchart TD
    A["Buka File Packet Tracer"] --> B["Periksa Topologi Fisik"]
    B --> C["Periksa IP Address dan Subnet"]
    C --> D["Periksa VLAN dan Port Switch"]
    D --> E["Periksa Routing"]
    E --> F["Periksa DHCP dan DHCP Relay"]
    F --> G["Periksa ACL dan Keamanan"]
    G --> H["Lakukan Pengujian"]
    H --> I{"Semua Pengujian Berhasil?"}
    I -->|Tidak| J["Cari Penyebab dan Perbaiki"]
    J --> H
    I -->|Ya| K["Simpan File Final"]
```

### 1.1 Periksa topologi fisik

**Apa yang harus dilakukan:**

1. Buka Cisco Packet Tracer.
2. Buka file proyek kelompok.
3. Perhatikan semua router, switch, server, PC, access point, dan perangkat lainnya.
4. Pastikan kabel terhubung ke port yang benar.
5. Perhatikan indikator koneksi perangkat.
6. Pastikan tidak ada perangkat penting yang belum terhubung.

**Yang harus kalian pastikan:**

- Router terhubung ke router sesuai rancangan.
- Router terhubung ke switch.
- Switch terhubung ke perangkat pengguna.
- Server terhubung ke segmen yang benar.
- Access point terhubung ke jaringan yang benar.
- Tidak ada sambungan yang salah port.

### 1.2 Periksa IP Address dan subnet

Klik PC atau laptop:

1. Pilih perangkat.
2. Masuk ke tab **Desktop**.
3. Pilih **IP Configuration**.
4. Periksa IP Address.
5. Periksa Subnet Mask.
6. Periksa Default Gateway.
7. Periksa DNS Server jika digunakan.

Pastikan alamat IP sesuai dengan alokasi jaringan kelompok.

Pada router, buka CLI dan jalankan:

```
enable
show ip interface brief
```

Perhatikan:

- Interface yang digunakan.
- IP address setiap interface.
- Status `up`.
- Status `up/up` pada interface yang seharusnya aktif.

Jika interface yang seharusnya digunakan belum aktif, periksa kabel, konfigurasi, dan status interface.

### 1.3 Periksa VLAN pada switch

Masuk ke CLI switch:

```
enable
show vlan brief
```

Perintah ini digunakan untuk melihat:

- VLAN yang sudah dibuat.
- Nama VLAN.
- Port yang menjadi anggota VLAN.
- Status VLAN.

Kemudian periksa trunk:

```
show interfaces trunk
```

Pastikan port trunk yang diperlukan benar-benar membawa VLAN yang digunakan.

### 1.4 Periksa routing

Pada setiap router, jalankan:

```
show ip route
```

Tujuannya untuk melihat apakah router sudah mengetahui jalur menuju jaringan lain.

Periksa juga:

```
show ip protocols
```

Jika menggunakan routing dinamis, perintah ini membantu memeriksa protokol routing yang aktif.

Jika menggunakan routing statis, periksa konfigurasi:

```
show running-config
```

Pastikan jalur menuju jaringan tujuan sudah sesuai rancangan.

### 1.5 Periksa DHCP dan DHCP relay

Pada perangkat server DHCP atau router yang menjadi DHCP server:

```
show ip dhcp pool
show ip dhcp binding
```

Pada router yang menjadi DHCP relay, periksa konfigurasi:

```
show running-config
```

Cari konfigurasi `ip helper-address` pada interface yang menghadap klien.

Contoh bentuk konfigurasi:

```
interface gigabitEthernet 0/0
 ip helper-address 10.1.0.180
```

Alamat di atas hanya contoh. Gunakan alamat DHCP server yang benar-benar tercantum dalam rancangan atau soal kalian.

### 1.6 Periksa ACL atau kebijakan keamanan

Jalankan:

```
show access-lists
```

Kemudian:

```
show running-config
```

Periksa:

- Apakah ACL sudah dibuat?
- Apakah aturan mengizinkan akses yang seharusnya diizinkan?
- Apakah aturan menolak akses yang seharusnya dilarang?
- Apakah ACL dipasang pada interface yang benar?
- Apakah arah penerapannya benar, `in` atau `out`?

Jangan hanya melihat bahwa ACL sudah ada. Kalian harus menguji apakah ACL benar-benar bekerja.

---

## Langkah 2. Lakukan pengujian jaringan

Setelah pemeriksaan konfigurasi, lakukan pengujian dari perangkat klien.

Buka PC → Desktop → Command Prompt.

### Pengujian pertama: koneksi ke gateway

```
ping ALAMAT_GATEWAY
```

Contoh:

```
ping 10.1.0.129
```

Tujuan: memastikan PC bisa berkomunikasi dengan gateway-nya.

### Pengujian kedua: koneksi satu segmen

```
ping IP_PERANGKAT_SESEGMEN
```

Tujuan: memastikan perangkat dalam jaringan yang sama dapat saling berkomunikasi.

### Pengujian ketiga: koneksi antar-lokasi

```
ping IP_TUJUAN_LOKASI_LAIN
```

Tujuan: membuktikan komunikasi antar-lokasi berjalan.

### Pengujian keempat: koneksi server

```
ping IP_SERVER
```

Tujuan: memastikan klien bisa mencapai server jika kebijakan keamanan mengizinkan.

### Pengujian kelima: pemeriksaan jalur

Pada PC:

```
tracert IP_TUJUAN
```

Tujuan: melihat jalur yang dilewati paket menuju tujuan.

> **Catatan penting untuk semua pengujian**
>
> Jangan hanya mencatat `berhasil` atau `gagal`. Catat perangkat sumber, alamat tujuan, protokol, hasil, dan kesimpulannya. Format inilah yang akan membantu kalian menjawab soal diagnosis dan menjelaskan bukti demo.

---

# BAGIAN 2 — Persiapan presentasi dan demo kelompok (15 menit)

## Langkah 3. Siapkan presentasi konteks dan keputusan desain (4 menit)

Bagian ini bukan menjelaskan seluruh konfigurasi dari awal sampai akhir. Kalian harus menjelaskan mengapa jaringan dibuat seperti itu.

Siapkan tiga keputusan desain utama.

Contoh struktur:

| Keputusan               | Hal yang dijelaskan                                     | Alternatif yang ditolak                        |
| ----------------------- | ------------------------------------------------------- | ---------------------------------------------- |
| 1. Addressing dan VLAN  | Pembagian jaringan berdasarkan kebutuhan dan fungsi     | Satu jaringan besar tanpa segmentasi           |
| 2. Routing              | Cara menghubungkan kantor pusat, cabang, dan gudang     | Setiap lokasi berdiri sendiri tanpa komunikasi |
| 3. Keamanan dan layanan | Pembatasan akses serta pemberian alamat IP melalui DHCP | Semua pengguna diberi akses tanpa pembatasan   |

Sesuaikan contoh tersebut dengan konfigurasi nyata kelompok kalian. Jangan menyatakan suatu fitur sudah diterapkan jika belum.

### Pembagian empat anggota

| No. | Anggota                                  | Waktu       | Isi                                                                   |
| --- | ---------------------------------------- | ----------- | --------------------------------------------------------------------- |
| 1   | Anggota 1 — Skenario dan kebutuhan jaringan | 00:00–01:00 | Jelaskan masalah, kebutuhan pengguna, dan lokasi yang harus terhubung. |
| 2   | Anggota 2 — Addressing dan VLAN          | 01:00–02:00 | Jelaskan pembagian IP, subnet, VLAN, dan alternatif yang ditolak.     |
| 3   | Anggota 3 — Routing                      | 02:00–03:00 | Jelaskan konektivitas antar-lokasi dan keputusan routing.             |
| 4   | Anggota 4 — Layanan dan keamanan         | 03:00–04:00 | Jelaskan DHCP, DHCP relay, ACL, dan keputusan keamanan.               |

## Langkah 4. Siapkan demo langsung (7 menit)

Ada empat pengujian wajib. Saya sarankan kalian menyiapkan empat skenario berikut.

### Demo 1 — Konektivitas antar-lokasi

**Tujuan:** membuktikan bahwa jaringan kantor pusat, cabang, dan gudang dapat berkomunikasi sesuai kebijakan jaringan.

Langkah:

1. Buka PC dari lokasi pertama.
2. Buka Desktop → Command Prompt.
3. Jalankan `ipconfig`.
4. Pastikan IP dan gateway benar.
5. Jalankan `ping` menuju perangkat atau server di lokasi lain.
6. Tunjukkan hasil ping.

Contoh:

```
ipconfig
ping 10.1.16.10
```

Alamat tujuan harus disesuaikan dengan perangkat sebenarnya.

**Bukti yang harus terlihat:** IP sumber, IP tujuan, dan hasil ping yang berhasil.

### Demo 2 — Kebijakan keamanan menolak akses

**Tujuan:** membuktikan bahwa jaringan tidak hanya bisa berkomunikasi, tetapi juga mampu membatasi akses.

Misalnya, pengguna jaringan tamu tidak boleh mengakses jaringan internal.

Langkah:

1. Pilih PC pengguna tamu.
2. Buka Command Prompt.
3. Jalankan ping ke gateway tamu.
4. Pastikan koneksi yang memang diizinkan berhasil.
5. Jalankan ping ke alamat jaringan internal yang dilarang.
6. Tunjukkan bahwa akses tersebut ditolak.
7. Periksa ACL pada router.

Perintah:

```
ping IP_GATEWAY_TAMU
ping IP_SERVER_INTERNAL
```

Pada router:

```
show access-lists
```

**Bukti yang harus terlihat:** akses yang diizinkan berhasil, akses yang dilarang gagal karena kebijakan ACL.

Ingat: ping yang gagal saja belum membuktikan ACL bekerja. Pastikan penyebabnya memang aturan keamanan, bukan karena server mati atau jalur routing rusak.

### Demo 3 — DHCP relay dari lokasi jauh

**Tujuan:** membuktikan klien di lokasi berbeda bisa memperoleh IP dari DHCP server yang berada di lokasi lain.

Langkah:

1. Pilih PC di lokasi cabang atau gudang.
2. Buka Desktop.
3. Pilih IP Configuration.
4. Pilih DHCP.
5. Tunggu proses permintaan alamat IP.
6. Periksa IP Address.
7. Periksa Subnet Mask.
8. Periksa Default Gateway.
9. Periksa DHCP Server jika ditampilkan.

Pada PC, jalankan:

```
ipconfig
```

Pada router relay:

```
show running-config
```

Pastikan konfigurasi `ip helper-address` berada pada interface yang sesuai.

**Bukti yang harus terlihat:** klien mendapatkan IP yang benar dari pool yang sesuai, meskipun DHCP server berada di lokasi jauh.

### Demo 4 — Simulasi kegagalan (paling penting)

**Tujuan:** menunjukkan bahwa kalian memahami dampak kegagalan salah satu komponen jaringan dan mengetahui layanan apa yang masih berjalan.

Contoh skenario latihan:

- Putuskan salah satu jalur koneksi WAN.
- Lakukan pengujian ulang.
- Periksa apakah jalur alternatif tersedia.
- Uji kembali komunikasi antar-lokasi.
- Periksa layanan yang tetap dapat digunakan.

Flow pengujian:

```mermaid
flowchart TD
    A["Sebelum Kegagalan"] --> B["Uji Konektivitas Normal"]
    B --> C["Catat Hasil Awal"]
    C --> D["Putuskan Satu Komponen"]
    D --> E["Uji Koneksi yang Terdampak"]
    E --> F["Uji Layanan Lain"]
    F --> G{"Ada Layanan yang Tetap Berjalan?"}
    G -->|Ya| H["Tunjukkan Layanan yang Bertahan"]
    G -->|Tidak| I["Jelaskan Dampak Kegagalan"]
    H --> J["Pulihkan Komponen"]
    I --> J
    J --> K["Verifikasi Jaringan Kembali Normal"]
```

> **Penting:** Jangan asal memutus kabel ketika demo. Latih dahulu skenario yang aman dan dapat dipulihkan. Jika rancangan kalian tidak memiliki jalur alternatif, jangan mengklaim koneksi tetap berjalan. Jelaskan dampak kegagalan berdasarkan hasil pengujian sebenarnya.

---

# BAGIAN 3 — Persiapan pengujian silang (2 menit)

## Langkah 5. Siapkan hasil audit tim lain

Pada bagian ini, kalian harus menjelaskan hasil pengujian terhadap jaringan tim lain.

Jangan hanya mengatakan, "Jaringan tim tersebut bermasalah." Kalian harus menunjukkan pengujian yang bisa diulang oleh orang lain.

Gunakan format berikut:

| Informasi        | Yang harus ditulis                  |
| ---------------- | ----------------------------------- |
| Tim yang diuji   | Nama atau nomor tim                 |
| Perangkat sumber | Contoh: PC-HQ                       |
| Alamat tujuan    | IP yang diuji                       |
| Protokol         | ICMP, DNS, DHCP, dan sebagainya     |
| Perintah         | Perintah yang digunakan             |
| Hasil aktual     | Berhasil, gagal, atau hasil lainnya |
| Temuan           | Masalah yang ditemukan              |
| Perbaikan        | Tindakan yang dilakukan jika ada    |
| Verifikasi ulang | Hasil setelah perbaikan             |

Contoh format laporan:

```
Tim yang diuji : Tim 08
Perangkat sumber : PC-HQ
Alamat tujuan : 10.1.16.10
Protokol : ICMP
Perintah : ping 10.1.16.10
Hasil awal : Request timed out
Temuan : Komunikasi menuju alamat tujuan gagal
Perbaikan : Dilakukan pemeriksaan konfigurasi jalur komunikasi
Hasil akhir : Dicatat berdasarkan pengujian ulang
```

Contoh di atas hanya menunjukkan format penulisan. Isi temuan harus mengikuti hasil pengujian yang benar-benar kalian lakukan.

### Apa yang harus disiapkan?

- File jaringan tim yang diuji.
- Daftar pengujian yang sudah dilakukan.
- Bukti hasil pengujian.
- Kesalahan yang ditemukan.
- Perbaikan yang dilakukan berdasarkan hasil pengujian silang.

---

# BAGIAN 4 — Persiapan tanya jawab (2 menit)

## Langkah 6. Semua anggota harus bisa menjelaskan jaringan

Dosen dapat memilih anggota mana pun untuk menjawab. Jadi, jangan hanya menguasai bagian masing-masing.

Berikut pertanyaan yang harus bisa dijawab seluruh anggota:

| Materi          | Contoh pertanyaan                                      |
| --------------- | ------------------------------------------------------ |
| Addressing      | Mengapa jaringan menggunakan subnet tersebut?          |
| VLAN            | Apa fungsi VLAN 210 dan VLAN 220?                      |
| Routing         | Bagaimana router mengetahui jalur ke jaringan lain?    |
| DHCP            | Bagaimana klien mendapatkan alamat IP?                 |
| DHCP relay      | Mengapa membutuhkan `ip helper-address`?               |
| ACL             | Mengapa akses tertentu ditolak?                        |
| Troubleshooting | Bagaimana mengetahui sumber kegagalan koneksi?         |
| WAN             | Apa yang terjadi jika salah satu koneksi WAN terputus? |

### Cara menjawab pertanyaan teknis

Gunakan pola empat langkah:

1. **Pengertian:** jelaskan fungsi teknologi tersebut.
2. **Penerapan:** tunjukkan bagaimana teknologi tersebut digunakan dalam jaringan kalian.
3. **Pembuktian:** sebutkan perintah atau hasil pengujian.
4. **Alasan:** jelaskan mengapa konfigurasi tersebut dipilih.

Contoh pertanyaan:

**Dosen:** Mengapa kalian menggunakan DHCP relay?

**Jawaban:**

> "DHCP relay digunakan agar klien pada jaringan yang berbeda dari DHCP server tetap dapat memperoleh alamat IP secara otomatis. Dalam jaringan kami, router meneruskan permintaan DHCP melalui konfigurasi `ip helper-address`. Kami memeriksa penerapannya melalui konfigurasi router dan membuktikan hasilnya dengan melihat IP yang diperoleh klien."

---

# BAGIAN 5 — Tutorial praktik individual (60 menit)

**(45% dari nilai UAS)**

Ini bagian yang paling perlu kalian latih secara mandiri. Pada saat ujian, setiap orang mendapat file sendiri dan parameter W masing-masing.

**Jangan mengandalkan file kelompok yang sudah selesai.** Kalian harus mampu mengerjakan perubahan konfigurasi sendiri.

## Langkah 7. Ketika menerima file praktik

Begitu ujian dimulai:

1. Terima file Packet Tracer dari pengawas.
2. Baca parameter W milik kalian.
3. Baca seluruh lembar soal.
4. Perhatikan blok alamat yang disediakan.
5. Simpan file menggunakan nama sesuai instruksi pengawas.
6. Jangan menggunakan blok alamat milik peserta lain.

Setelah itu, lakukan pemeriksaan awal.

Pada router:

```
enable
show ip interface brief
show ip route
show running-config
```

Pada switch:

```
enable
show vlan brief
show interfaces trunk
show running-config
```

Jangan langsung mengubah konfigurasi sebelum memahami kondisi awal.

## Langkah 8. Tugas 1 — Memperbaiki empat fault (25 menit, 40 poin)

Kalian diberikan empat kesalahan konfigurasi. Tugas kalian adalah menemukan penyebabnya dan memperbaikinya.

### A. Urutan troubleshooting

```mermaid
flowchart TD
    A["Pilih Satu Fault"] --> B["Jalankan Pengujian"]
    B --> C["Catat Hasil"]
    C --> D["Periksa Interface"]
    D --> E["Periksa IP dan Subnet"]
    E --> F["Periksa VLAN dan Trunk"]
    F --> G["Periksa Routing"]
    G --> H["Periksa ACL dan Layanan"]
    H --> I["Tentukan Penyebab"]
    I --> J["Perbaiki Konfigurasi"]
    J --> K["Uji Ulang"]
    K --> L{"Sudah Berhasil?"}
    L -->|Belum| B
    L -->|Ya| M["Catat Hasil Perbaikan"]
```

### B. Perintah yang perlu kalian kuasai

| Tujuan pemeriksaan       | Perintah                    |
| ------------------------ | --------------------------- |
| Melihat status interface | `show ip interface brief`   |
| Melihat routing          | `show ip route`             |
| Melihat konfigurasi      | `show running-config`       |
| Melihat VLAN             | `show vlan brief`           |
| Melihat trunk            | `show interfaces trunk`     |
| Melihat ACL              | `show access-lists`         |
| Melihat DHCP pool        | `show ip dhcp pool`         |
| Melihat DHCP binding     | `show ip dhcp binding`      |
| Menguji koneksi          | `ping IP_TUJUAN`            |
| Melihat jalur komunikasi | `tracert IP_TUJUAN` pada PC |

### C. Contoh kesalahan dan cara memperbaikinya

Berikut contoh untuk latihan. Ini bukan daftar empat fault yang pasti muncul saat UAS.

**Contoh 1: Interface router mati**

Pemeriksaan:

```
show ip interface brief
```

Jika interface yang seharusnya aktif berstatus `administratively down`, masuk ke interface tersebut:

```
configure terminal
interface gigabitEthernet 0/0
no shutdown
end
```

Verifikasi:

```
show ip interface brief
```

**Contoh 2: IP address interface salah**

Pemeriksaan:

```
show running-config
```

Jika alamat interface salah, sesuaikan dengan parameter dan rancangan pada lembar soal.

Contoh:

```
configure terminal
interface gigabitEthernet 0/0
ip address 10.1.0.129 255.255.255.224
no shutdown
end
```

Alamat di atas hanya contoh, bukan alamat yang harus digunakan saat ujian.

**Contoh 3: VLAN belum dibuat**

Pemeriksaan:

```
show vlan brief
```

Jika VLAN yang diminta belum tersedia:

```
configure terminal
vlan 210
name HRD
end
```

Verifikasi:

```
show vlan brief
```

**Contoh 4: DHCP relay belum dikonfigurasi**

Periksa interface router yang menghadap jaringan klien:

```
show running-config
```

Jika memang belum terdapat konfigurasi relay dan soal meminta relay:

```
configure terminal
interface gigabitEthernet 0/0
ip helper-address IP_DHCP_SERVER
end
```

Ganti `IP_DHCP_SERVER` dengan alamat server yang diberikan.

### D. Jangan lupa fault yang tidak menimbulkan keluhan

Ini bagian yang berbahaya.

Kalian tidak boleh hanya mencari kesalahan dari perangkat yang terlihat tidak bisa digunakan.

Contohnya, pengguna mungkin masih bisa mengakses server, tetapi ada kesalahan pada konfigurasi lain yang membuat jaringan tidak sesuai dengan ketentuan.

Jadi, lakukan pemeriksaan konfigurasi dan uji persyaratan jaringan, bukan hanya menunggu keluhan.

---

## Langkah 9. Tugas 2 — Menerapkan kebijakan akses baru (15 menit, 25 poin)

Kalian akan diminta menerapkan satu kebijakan akses berdasarkan lembar soal.

Contohnya:

- VLAN tamu tidak boleh mengakses server internal.
- VLAN HRD boleh mengakses server tertentu.
- VLAN keuangan hanya boleh mengakses layanan yang diizinkan.
- Jaringan tertentu boleh mengakses internet tetapi tidak boleh mengakses jaringan internal.

### A. Pahami dulu aturan yang diminta

Sebelum konfigurasi, tulis:

| Pertanyaan                 | Contoh                          |
| -------------------------- | ------------------------------- |
| Siapa sumber akses?        | VLAN tamu                       |
| Siapa tujuan akses?        | Server internal                 |
| Akses apa yang dilarang?   | Akses ke jaringan internal      |
| Akses apa yang diizinkan?  | Akses internet sesuai kebijakan |
| Di mana aturan diterapkan? | Interface router yang sesuai    |

### B. Contoh konfigurasi ACL

Misalnya, jaringan tamu `10.1.0.64/26` tidak boleh mengakses jaringan internal `10.1.0.176/28`.

Contoh:

```
configure terminal

ip access-list extended BLOKIR-TAMU
deny ip 10.1.0.64 0.0.0.63 10.1.0.176 0.0.0.15
permit ip any any

interface gigabitEthernet 0/0
ip access-group BLOKIR-TAMU in

end
```

> **Perhatian:** ini contoh pembelajaran, bukan konfigurasi siap pakai untuk soal UAS. Pastikan arah interface, sumber, tujuan, dan aturan lainnya sesuai lembar soal. `permit ip any any` juga berarti mengizinkan trafik lain yang cocok dengan kebijakan tersebut, sehingga tidak boleh dipasang sembarangan.

### C. Verifikasi ACL

Jalankan:

```
show access-lists
```

Kemudian uji dari PC sumber:

```
ping IP_TUJUAN_YANG_DILARANG
```

Uji juga tujuan yang memang diizinkan.

Kalian harus membuktikan kedua kondisi:

- Akses yang dilarang benar-benar ditolak.
- Akses yang diizinkan tetap berjalan.

---

## Langkah 10. Tugas 3 — Menambahkan segmen baru (15 menit, 25 poin)

Tugas ini menguji kemampuan menghitung subnet, membuat VLAN, dan menghubungkan segmen baru dengan DHCP.

Urutan pengerjaannya:

```mermaid
flowchart TD
    A["Baca Kebutuhan Segmen Baru"] --> B["Hitung Kebutuhan Host"]
    B --> C["Pilih Prefix Subnet"]
    C --> D["Periksa Blok Alamat Sisa"]
    D --> E["Tentukan Network dan Broadcast"]
    E --> F["Tentukan Gateway dan Rentang Host"]
    F --> G["Buat VLAN"]
    G --> H["Konfigurasi Port Switch"]
    H --> I["Konfigurasi Gateway"]
    I --> J["Konfigurasi DHCP"]
    J --> K["Uji Klien"]
    K --> L["Verifikasi"]
```

### A. Hitung subnet terlebih dahulu

Misalnya soal meminta jaringan baru dengan kebutuhan 20 host.

Rumus dasar:

$$2^h-2 \geq \text{kebutuhan host}$$

Coba:

- $2^4-2=14$, tidak cukup.
- $2^5-2=30$, cukup.

Berarti dibutuhkan 5 bit untuk host.

Prefix:

$$32-5=/27$$

Subnet mask:

```
255.255.255.224
```

Subnet `/27` memiliki 32 alamat dan 30 alamat host yang dapat digunakan.

**Catatan:** angka tersebut hanya contoh latihan. Saat UAS, gunakan blok alamat sisa dan kebutuhan host yang diberikan pada lembar soal.

### B. Tentukan alokasi jaringan

Catat hasil perhitungan dalam tabel:

| Informasi       | Nilai                       |
| --------------- | --------------------------- |
| Network address | Hasil perhitungan           |
| Prefix          | /27 pada contoh             |
| Subnet mask     | 255.255.255.224             |
| First usable    | Hasil perhitungan           |
| Last usable     | Hasil perhitungan           |
| Broadcast       | Hasil perhitungan           |
| Gateway         | Pilih sesuai ketentuan soal |

Jangan menggunakan alamat yang sudah dialokasikan ke segmen lain.

### C. Buat VLAN pada switch

Contoh:

```
enable
configure terminal

vlan 300
name SEGMENT-BARU

end
```

Verifikasi:

```
show vlan brief
```

### D. Masukkan port ke VLAN

Misalnya port yang digunakan adalah FastEthernet 0/5:

```
configure terminal

interface fastEthernet 0/5
switchport mode access
switchport access vlan 300

end
```

Verifikasi:

```
show vlan brief
```

### E. Konfigurasi gateway

Jika menggunakan router-on-a-stick, contoh bentuk konfigurasi:

```
configure terminal

interface gigabitEthernet 0/0.300
encapsulation dot1Q 300
ip address ALAMAT_GATEWAY SUBNET_MASK

end
```

Pastikan port switch menuju router sudah menggunakan trunk dan VLAN baru diizinkan melewatinya.

Jika topologi menggunakan Layer 3 switch atau metode lain, ikuti desain yang diberikan, bukan memaksakan router-on-a-stick.

### F. Konfigurasi DHCP

Jika DHCP disediakan oleh router:

```
configure terminal

ip dhcp excluded-address ALAMAT_GATEWAY

ip dhcp pool SEGMENT-BARU
network NETWORK_ADDRESS SUBNET_MASK
default-router ALAMAT_GATEWAY
dns-server ALAMAT_DNS

end
```

Ganti seluruh alamat contoh dengan hasil perhitungan dan informasi soal.

### G. Uji klien

1. Klik PC.
2. Pilih Desktop.
3. Pilih IP Configuration.
4. Pilih DHCP.
5. Periksa IP Address.
6. Periksa Subnet Mask.
7. Periksa Default Gateway.
8. Lakukan ping ke gateway.

```
ipconfig
ping ALAMAT_GATEWAY
```

Jika klien tidak mendapat IP, periksa VLAN, trunk, gateway, DHCP pool, dan DHCP relay apabila server berada di jaringan berbeda.

---

## Langkah 11. Tugas 4 — Mengisi lembar verifikasi (5 menit, 10 poin)

Jangan menganggap bagian ini sekadar administrasi. Lembar verifikasi merupakan bukti bahwa kalian benar-benar melakukan konfigurasi dan pengujian.

Contoh format:

| No. | Tujuan               | Perintah                  | Hasil                    |
| --- | -------------------- | ------------------------- | ------------------------ |
| 1   | Memeriksa interface  | `show ip interface brief` | Catat status aktual      |
| 2   | Memeriksa routing    | `show ip route`           | Catat rute yang tersedia |
| 3   | Memeriksa VLAN       | `show vlan brief`         | Catat VLAN yang dibuat   |
| 4   | Memeriksa ACL        | `show access-lists`       | Catat aturan dan counter |
| 5   | Menguji konektivitas | `ping IP_TUJUAN`          | Catat berhasil/gagal     |
| 6   | Memeriksa IP klien   | `ipconfig`                | Catat IP, mask, gateway  |

Gunakan format berikut ketika menulis hasil:

```
Nama:
Parameter: W

1. Pemeriksaan interface
Perintah:
show ip interface brief

Hasil:
[Tuliskan output aktual]

2. Pemeriksaan routing
Perintah:
show ip route

Hasil:
[Tuliskan output aktual]

3. Pemeriksaan VLAN
Perintah:
show vlan brief

Hasil:
[Tuliskan output aktual]

4. Pemeriksaan ACL
Perintah:
show access-lists

Hasil:
[Tuliskan output aktual]

5. Pengujian konektivitas
Perintah:
ping IP_TUJUAN

Hasil:
[Tuliskan hasil aktual]
```

### Pembagian waktu praktik

Saya sarankan kalian menggunakan pengatur waktu agar tidak terlalu lama mengerjakan satu masalah.

## Simulasi waktu praktik 60 menit

| Tugas                         | Waktu    |
| ----------------------------- | -------- |
| Tugas 1 — 4 fault             | 25 menit |
| Tugas 2 — Kebijakan akses     | 15 menit |
| Tugas 3 — Segmen baru         | 15 menit |
| Tugas 4 — Verifikasi          | 5 menit  |

> **Saran:** jangan menghabiskan 15 menit hanya untuk satu fault. Kalau sudah melakukan beberapa pengujian dan belum menemukan penyebab, catat kondisi terakhir, lanjut ke tugas berikutnya jika memungkinkan, kemudian kembali lagi.

---

# BAGIAN 6 — Tutorial ujian teori (60 menit)

Teori tidak menguji hafalan definisi. Kalian harus bisa membaca hasil pengujian, melakukan perhitungan, dan mengambil keputusan.

## Langkah 12. Bagian A — Diagnosis jaringan (40 poin)

Kalian akan mendapatkan empat soal yang berisi hasil pengujian.

Tugas kalian:

1. Menentukan masalah yang terjadi.
2. Menjelaskan kemungkinan penyebab.
3. Menentukan pengujian pembeda untuk memastikan penyebabnya.

### Contoh soal latihan

Diberikan hasil pengujian:

```
PC-HQ:
IP Address : 10.1.0.130
Subnet Mask: 255.255.255.224
Gateway    : 10.1.0.129

Pengujian 1:
ping 10.1.0.129
Reply from 10.1.0.129

Pengujian 2:
ping 10.1.0.180
Request timed out

Pengujian 3:
show ip route
Tidak ditemukan rute menuju jaringan server.
```

**Cara menjawab:**

- Gejala: PC dapat menghubungi gateway, tetapi tidak dapat mencapai server.
- Penyebab yang didukung hasil: router tidak memiliki rute menuju jaringan server.
- Uji pembeda: periksa tabel routing pada router berikutnya dan router tujuan.
- Tindakan: perbaiki konfigurasi routing sesuai topologi.

Ingat, penyebab harus sesuai bukti. Jangan langsung menyimpulkan ACL bermasalah jika hasil pemeriksaan menunjukkan rute belum tersedia.

### Pola jawaban yang harus kalian hafalkan

```
Gejala:
[Masalah yang ditemukan]

Penyebab:
[Kesimpulan berdasarkan hasil pengujian]

Uji pembeda:
[Pengujian tambahan untuk memastikan penyebab]

Perbaikan:
[Tindakan yang harus dilakukan]
```

## Langkah 13. Bagian B — VLSM dan analisis subnet (25 poin)

Kalian harus bisa menghitung kebutuhan host dan menentukan alamat jaringan.

### Contoh latihan VLSM

Misalnya terdapat kebutuhan:

| Segmen | Kebutuhan host |
| ------ | -------------- |
| A      | 50             |
| B      | 25             |
| C      | 10             |
| D      | 5              |

Langkah pengerjaan:

1. Urutkan kebutuhan host dari terbesar ke terkecil.
2. Hitung jumlah bit host yang dibutuhkan.
3. Tentukan prefix.
4. Tentukan subnet mask.
5. Alokasikan alamat secara berurutan dari blok yang tersedia.
6. Pastikan tidak ada subnet yang bertabrakan.

Contoh kebutuhan host:

| Kebutuhan | Perhitungan | Prefix |
| --------- | ----------- | ------ |
| 50        | $2^6-2=62$  | /26    |
| 25        | $2^5-2=30$  | /27    |
| 10        | $2^4-2=14$  | /28    |
| 5         | $2^3-2=6$   | /29    |

Ingat: ini baru menentukan ukuran subnet. Kalian masih harus menghitung network address, rentang host, dan broadcast address berdasarkan blok IP yang diberikan.

### Contoh analisis IP terhadap subnet mask

Diberikan:

```
IP Address : 192.168.10.70
Subnet Mask: 255.255.255.192
```

Subnet mask tersebut adalah `/26`.

Ukuran blok:

$$256-192=64$$

Maka pembagian subnet pada oktet terakhir adalah:

- 0–63
- 64–127
- 128–191
- 192–255

Alamat `192.168.10.70` berada dalam rentang 64–127.

Hasilnya:

| Informasi  | Jawaban        |
| ---------- | -------------- |
| Network    | 192.168.10.64  |
| First host | 192.168.10.65  |
| Last host  | 192.168.10.126 |
| Broadcast  | 192.168.10.127 |

## Langkah 14. Bagian C — Perancangan kebijakan akses (20 poin)

Kalian harus mampu menulis kebijakan akses sebagai aturan yang berurutan.

Contoh kebutuhan:

- Jaringan tamu tidak boleh mengakses jaringan internal.
- Jaringan tamu boleh mengakses internet.
- Jaringan HRD boleh mengakses server internal.

Contoh daftar kebijakan:

| Urutan | Sumber        | Tujuan            | Aksi             |
| ------ | ------------- | ----------------- | ---------------- |
| 1      | Jaringan tamu | Jaringan internal | Deny             |
| 2      | Jaringan tamu | Internet          | Permit           |
| 3      | Jaringan HRD  | Server internal   | Permit           |
| 4      | Jaringan lain | Sesuai kebijakan  | Sesuai ketentuan |

**Mengapa urutan aturan penting?**

ACL diperiksa dari atas ke bawah. Ketika paket cocok dengan suatu aturan, tindakan pada aturan tersebut diterapkan.

Misalnya, apabila aturan `permit` yang terlalu luas diletakkan sebelum aturan `deny`, paket bisa diizinkan lebih dahulu dan tidak pernah diperiksa oleh aturan penolakan di bawahnya.

Karena itu, kalian harus memahami:

- Sumber trafik.
- Tujuan trafik.
- Protokol.
- Aksi permit atau deny.
- Urutan aturan.

## Langkah 15. Bagian D — Menilai klaim vendor (15 poin)

Kalian akan diberi pernyataan dari vendor. Tugas kalian bukan langsung percaya atau menolak.

Gunakan tiga pertanyaan:

1. Apa yang benar dari klaim tersebut?
2. Apa yang menyesatkan atau belum dibuktikan?
3. Apa yang perlu ditanyakan atau diuji lebih lanjut?

### Contoh latihan

Klaim vendor:

> "Perangkat router ini mampu menjamin seluruh jaringan selalu aktif meskipun salah satu jalur komunikasi terputus."

Cara menganalisis:

| Aspek                | Jawaban                                                                                         |
| -------------------- | ----------------------------------------------------------------------------------------------- |
| Hal yang benar       | Router dapat mendukung mekanisme jalur alternatif jika dirancang dan dikonfigurasi dengan benar |
| Hal yang menyesatkan | Tidak semua router otomatis menjamin koneksi tetap berjalan                                     |
| Pertanyaan lanjutan  | Apakah tersedia jalur alternatif? Bagaimana mekanisme failover? Berapa waktu pemulihannya?      |
| Pengujian            | Putuskan salah satu jalur dan uji konektivitas kembali                                          |

---

# BAGIAN 7 — Hal yang menyebabkan nilai nol atau pengurangan

## Langkah 16. Hindari ketentuan gugur

Ini harus diperhatikan sejak persiapan.

| Ketentuan                                             | Akibat                                      |
| ----------------------------------------------------- | ------------------------------------------- |
| Menggunakan blok alamat milik tim atau mahasiswa lain | Nol pada komponen terkait                   |
| Praktik menggunakan parameter selain W milik sendiri  | Nol pada praktik individual                 |
| Tidak hadir presentasi tanpa surat sah                | Nol pada presentasi                         |
| Tidak mengumpulkan catatan kontribusi                 | Nol pada praktik individual                 |
| Tidak bisa menjelaskan bagian di luar wilayah sendiri | Nilai presentasi individu dipotong setengah |
| Terbukti tidak berkontribusi dalam kelompok           | Maksimal setengah nilai kelompok            |

### Siapkan catatan kontribusi

Setiap anggota sebaiknya mempunyai catatan seperti berikut:

```
CATATAN KONTRIBUSI INDIVIDUAL

Nama:
NIM:
Tim:
Peran:

1. Tugas yang dikerjakan:
2. Perangkat yang dikonfigurasi:
3. Konfigurasi yang dibuat:
4. Pengujian yang dilakukan:
5. Masalah yang ditemukan:
6. Perbaikan yang dilakukan:
7. Bukti pekerjaan:
8. Pemahaman yang diperoleh:
```

Jangan mengisi catatan dengan pekerjaan yang tidak benar-benar kalian lakukan.

---

# BAGIAN 8 — Jadwal latihan kelompok sebelum UAS

Berikut urutan latihan yang saya sarankan. Kalian bisa membaginya menjadi enam sesi.

## Rencana latihan enam sesi

1. **Sesi 1 — Audit seluruh jaringan**
   Periksa topologi, IP, subnet, VLAN, routing, DHCP, dan ACL. Catat semua masalah.
2. **Sesi 2 — Pengujian empat demo wajib**
   Latih konektivitas antar-lokasi, ACL, DHCP relay, dan simulasi kegagalan.
3. **Sesi 3 — Presentasi dan tanya jawab**
   Latih presentasi empat menit, demo tujuh menit, dan pertanyaan lintas peran.
4. **Sesi 4 — Troubleshooting individual**
   Berikan empat fault latihan kepada setiap anggota. Masing-masing harus menemukan dan memperbaiki sendiri.
5. **Sesi 5 — VLSM, VLAN, DHCP, dan ACL**
   Latihan menghitung subnet dari blok sisa, membuat VLAN, mengatur DHCP, dan menerapkan ACL.
6. **Sesi 6 — Simulasi UAS lengkap**
   Lakukan simulasi presentasi 15 menit, praktik 60 menit, dan teori 60 menit.

## Pembagian latihan berdasarkan peran

| Peran                | Latihan utama                          | Latihan tambahan      |
| -------------------- | -------------------------------------- | --------------------- |
| Perancang Addressing | VLSM, subnet, IP, VLAN                 | Routing, ACL, DHCP    |
| Insinyur Routing     | Routing, WAN, troubleshooting          | VLSM, DHCP relay, ACL |
| Insinyur Layanan     | DHCP, DHCP relay, server               | VLAN, routing, ACL    |
| Insinyur Keamanan    | ACL, aturan akses, pengujian penolakan | VLSM, routing, DHCP   |

Setiap anggota tetap wajib mencoba seluruh jenis tugas praktik.

---

# BAGIAN 9 — Checklist yang harus dikuasai setiap anggota

Gunakan checklist ini untuk mengukur kesiapan masing-masing anggota. Jangan mencentang hanya karena sudah pernah melihat orang lain melakukannya. Centang setelah berhasil mengerjakan sendiri.

**Progres kesiapan UAS:** hitung jumlah item yang dicentang dibagi total item.

- [ ] Memeriksa status interface dengan `show ip interface brief`
- [ ] Memeriksa dan membaca tabel routing dengan `show ip route`
- [ ] Memeriksa VLAN dan trunk (`show vlan brief`, `show interfaces trunk`)
- [ ] Memeriksa DHCP pool dan binding
- [ ] Memeriksa dan memasang `ip helper-address` untuk DHCP relay
- [ ] Menemukan dan memperbaiki interface yang `administratively down`
- [ ] Menemukan dan memperbaiki IP address interface yang salah
- [ ] Membuat VLAN dan memasukkan port ke VLAN
- [ ] Menemukan fault yang tidak menimbulkan keluhan pengguna
- [ ] Menulis ACL extended dengan urutan aturan yang benar
- [ ] Memasang ACL pada interface dan arah (`in`/`out`) yang tepat
- [ ] Membuktikan ACL: akses terlarang ditolak dan akses yang diizinkan tetap berjalan
- [ ] Menghitung subnet dari kebutuhan host (network, first/last host, broadcast)
- [ ] Mengerjakan VLSM dari beberapa kebutuhan segmen tanpa tabrakan
- [ ] Menambahkan segmen baru lengkap (VLAN, gateway, DHCP, uji klien)
- [ ] Mengisi lembar verifikasi dengan output aktual
- [ ] Menjawab soal diagnosis dengan pola Gejala → Penyebab → Uji pembeda → Perbaikan
- [ ] Menilai klaim vendor dengan tiga pertanyaan
- [ ] Menjelaskan seluruh jaringan kelompok, bukan hanya bagian sendiri
- [ ] Menyiapkan catatan kontribusi individual

---

# BAGIAN 10 — Ringkasan apa yang harus dilakukan pada hari UAS

| Urutan | Kegiatan                 | Yang harus kalian lakukan                                   |
| ------ | ------------------------ | ----------------------------------------------------------- |
| 1      | Presentasi 4 menit       | Jelaskan skenario dan tiga keputusan desain                 |
| 2      | Demo 7 menit             | Buktikan empat fungsi jaringan secara langsung              |
| 3      | Pengujian silang 2 menit | Sampaikan temuan dan perbaikan                              |
| 4      | Tanya jawab 2 menit      | Jawab pertanyaan dari bagian mana pun                       |
| 5      | Praktik 60 menit         | Perbaiki 4 fault, ACL, segmen baru, dan verifikasi          |
| 6      | Teori 60 menit           | Kerjakan diagnosis, VLSM, kebijakan akses, dan klaim vendor |

**Satu hal yang paling penting:** jangan hanya mempersiapkan jaringan kelompok agar terlihat bagus ketika presentasi. Setiap anggota harus bisa membuka Packet Tracer, membaca konfigurasi, menemukan kesalahan, memperbaikinya, dan membuktikan hasilnya sendiri.

Itulah kemampuan yang paling menentukan pada UAS ini.

---

## Langkah berikutnya yang saya sarankan

Kita sebaiknya tidak langsung menghafalkan semua perintah. Lebih efektif jika kalian melakukan **simulasi praktik individual seperti ujian sungguhan**: saya berikan file atau skenario jaringan, empat fault, satu kebijakan ACL, dan satu kebutuhan segmen baru. Kalian mencoba menyelesaikannya sendiri dengan batas waktu 60 menit, kemudian kita periksa hasilnya seperti pemeriksa UAS.

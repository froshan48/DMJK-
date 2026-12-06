# PANDUAN PENANAMAN FAULT DAN PENYUSUNAN FAULT REPORT DMJK

**Objek konfigurasi:** Tim 01 – Skenario D – Ritel Multi-Cabang  
**File acuan:** `proyek-tim-01.pkt`, `konfigurasi-tim-01.txt`, `asbuilt-tim-01.docx`, `uji-matriks-tim-01.md`, dan `verifikasi-tim-01.txt`  
**Tujuan dokumen:** panduan teknis menanam lima kesalahan terkontrol pada salinan proyek, melakukan pengujian, serta menyusun laporan audit dan Fault Report.

> **PENTING — BATAS PENGGUNAAN**  
> Lima perubahan di bawah adalah **contoh fault latihan yang dibuat pada salinan file Tim 01**, bukan klaim bahwa fault tersebut benar-benar ditanam oleh tim lain. Pada saat pertukaran file, Fault Report final harus mengikuti lima fault yang benar-benar diterima dan ditemukan. Jangan menyalin hasil atau waktu simulasi sebagai hasil nyata.

---

## DAFTAR ISI

1. Tujuan dan ruang lingkup
2. Ringkasan topologi dan alamat penting
3. Persiapan sebelum menanam fault
4. Prosedur menanam lima fault
   - Fault 1: Layer 1–2 — port switch shutdown
   - Fault 2: Routing — next-hop static route salah
   - Fault 3: Layanan — DHCP relay salah
   - Fault 4: Kontrol akses — izin WiFi yang melanggar kebijakan
   - Fault 5: Bebas — record DNS salah
5. Pengujian setelah penanaman
6. Cara mengembalikan konfigurasi
7. Panduan audit tim lain (Bagian A)
8. Template Fault Report (Bagian B / Lampiran D)
9. Contoh pengisian Fault Report untuk lima fault latihan
10. Checklist penyerahan
11. Catatan teknis dan batasan simulasi

---

# 1. TUJUAN DAN RUANG LINGKUP

Praktik ini memiliki dua pekerjaan utama:

1. **Menanam fault:** mengubah konfigurasi pada salinan proyek dengan sengaja agar terdapat gangguan yang dapat ditemukan oleh tim penguji.
2. **Menyusun Fault Report:** mendokumentasikan fault yang benar-benar ditanam tim lain pada file yang diterima, meliputi gejala, cakupan, hipotesis, pengujian, akar masalah, perbaikan, verifikasi, dan waktu.

Lima kategori fault latihan yang digunakan dalam dokumen ini:

| No. | Kategori | Perangkat | Gangguan yang dibuat |
|---|---|---|---|
| 1 | Layer 1–2 | SW-G1 | Port PC Kasir G1 dinonaktifkan |
| 2 | Routing | R-WAN | Next-hop rute G2 diarahkan ke router yang salah |
| 3 | Layanan | R-G1 | DHCP relay VLAN Kasir G1 diarahkan ke alamat yang salah |
| 4 | Kontrol akses | R-G1 | WiFi pelanggan diberi izin HTTPS ke server internal yang seharusnya dilarang |
| 5 | Bebas | Server-DHCP-DNS | Record DNS POS diarahkan ke alamat server yang salah |

**Prinsip utama troubleshooting:** jangan langsung mengubah konfigurasi ketika baru melihat gejala. Catat gejala, tentukan perangkat dan segmen terdampak, susun hipotesis, lakukan pengujian pembeda, temukan baris konfigurasi penyebab, baru perbaiki dan verifikasi.

# 2. RINGKASAN TOPOLOGI DAN ALAMAT PENTING

Alamat di bawah diambil dari konfigurasi dan dokumen as-built Tim 01. Gunakan sebagai referensi untuk file Tim 01; jika mengaudit tim lain, ganti dengan alamat dari dokumentasi tim tersebut.

## 2.1 Router dan alamat WAN

| Perangkat | Interface / fungsi | Alamat |
|---|---|---|
| R-ISP | G0/0 ke R-HQ | 203.0.115.1/29 |
| R-HQ | G0/1 ke R-ISP | 203.0.115.2/29 |
| R-HQ | G0/2 ke R-WAN | 10.101.255.1/30 |
| R-WAN | G0/0 ke R-HQ | 10.101.255.2/30 |
| R-WAN | S0/0/0 ke R-G1 | 10.101.255.5/30 |
| R-G1 | S0/0/0 ke R-WAN | 10.101.255.6/30 |
| R-WAN | S0/0/1 ke R-G2 | 10.101.255.9/30 |
| R-G2 | S0/0/0 ke R-WAN | 10.101.255.10/30 |
| R-WAN | S0/1/0 ke R-G3 | 10.101.255.13/30 |
| R-G3 | S0/0/0 ke R-WAN | 10.101.255.14/30 |
| R-WAN | S0/1/1 ke R-G4 | 10.101.255.17/30 |
| R-G4 | S0/0/0 ke R-WAN | 10.101.255.18/30 |

## 2.2 Jaringan gerai G1

| Segmen | VLAN | Network | Gateway | Pool klien yang tercatat |
|---|---:|---|---|---|
| Kasir G1 | 210 | 10.101.8.0/28 | 10.101.8.1 | 10.101.8.2–10.101.8.14 |
| Gudang G1 | 220 | 10.101.8.16/28 | 10.101.8.17 | 10.101.8.18–10.101.8.30 |
| Manajemen G1 | 299 | 10.101.8.32/28 | 10.101.8.33 | IP statis |
| WiFi pelanggan G1 | 230 | 10.101.8.64/26 | 10.101.8.65 | 10.101.8.66–10.101.8.126 |

## 2.3 Server dan nama DNS

| Perangkat / layanan | Alamat / nama |
|---|---|
| Server-DHCP-DNS | 10.101.0.66 |
| Server-POS | 10.101.0.67 |
| Server-Inventaris | 10.101.0.68 |
| Server-Internet | 198.51.100.2 |
| `pos.ritel.local` | 10.101.0.67 |
| `inventaris.ritel.local` | 10.101.0.68 |
| `web.internet.test` | 198.51.100.2 |

## 2.4 Switch G1

Port akses yang tercatat pada SW-G1:

| Interface | VLAN | Peruntukan |
|---|---:|---|
| Fa0/1 | 210 | Kasir |
| Fa0/2 | 220 | Gudang |
| Fa0/3 | 230 | Access point / WiFi pelanggan |
| Fa0/4 | 299 | Manajemen |
| Fa0/5–Fa0/24 | 999 dan shutdown | Port tidak terpakai menurut as-built |
| Gi0/1 | Trunk | Uplink ke router |
| Gi0/2 | 999 dan shutdown | Port tidak terpakai menurut as-built |

> Sebelum menanam fault pada interface, cocokkan kembali kabel dan perangkat yang terhubung di tab **Physical** atau **Logical** Packet Tracer. Jika susunan kabel pada file aktual berbeda, jangan berasumsi Fa0/1 selalu terhubung ke PC Kasir.

# 3. PERSIAPAN SEBELUM MENANAM FAULT

## 3.1 Buat salinan file

1. Buka `proyek-tim-01.pkt` di Cisco Packet Tracer.
2. Pilih **File → Save As**.
3. Simpan sebagai `proyek-tim-01-fault.pkt`.
4. Jangan menimpa file asli.
5. Simpan `konfigurasi-tim-01.txt` di folder terpisah sebagai acuan pemulihan.
6. Buat catatan privat berisi nama fault, perangkat, interface, baris konfigurasi yang diubah, dan cara mengembalikannya.

## 3.2 Catat kondisi awal

Sebelum penanaman, pastikan kondisi dasar jaringan sesuai dokumentasi. Minimal jalankan:

Pada router:

```cisco
enable
terminal length 0
show ip interface brief
show ip route
show running-config
show access-lists
```

Pada switch:

```cisco
enable
show interfaces status
show vlan brief
show interfaces trunk
```

Pada PC:

```text
ipconfig /all
```

Pada PC yang mempunyai akses DNS:

```text
nslookup pos.ritel.local
nslookup inventaris.ritel.local
nslookup web.internet.test
```

Catat hasil awal agar dapat dibedakan dari hasil setelah fault ditanam.

## 3.3 Aturan penanaman

- Tanam **satu fault setiap kali**.
- Simpan file setelah tiap perubahan.
- Uji gejala fault yang baru ditanam sebelum berpindah ke fault berikutnya.
- Jangan mengubah alamat atau interface lain yang tidak terkait.
- Jangan menanam fault tambahan di luar lima kategori tanpa persetujuan instruksi tugas.
- Jangan menyerahkan catatan jawaban/akar masalah kepada tim penguji jika mekanisme tugas mengharuskan mereka menemukan fault secara mandiri.

# 4. PROSEDUR MENANAM LIMA FAULT

# FAULT 1 — LAYER 1–2: PORT SWITCH PC KASIR G1 DINONAKTIFKAN

## 4.1 Tujuan

Membuat satu PC pada VLAN Kasir G1 kehilangan koneksi jaringan karena port switch yang menghubungkannya dinonaktifkan secara administratif.

## 4.2 Konfigurasi awal

Pada konfigurasi Tim 01, SW-G1 Fa0/1 adalah port akses VLAN 210 untuk Kasir. Gateway VLAN Kasir G1 adalah 10.101.8.1.

## 4.3 Langkah menanam fault

1. Buka file salinan `proyek-tim-01-fault.pkt`.
2. Klik **SW-G1**.
3. Pilih tab **CLI**.
4. Tekan Enter jika diminta.
5. Masukkan perintah berikut:

```cisco
enable
configure terminal
interface FastEthernet0/1
shutdown
end
copy running-config startup-config
```

6. Jika muncul konfirmasi nama file, tekan Enter.
7. Simpan file Packet Tracer.

## 4.4 Gejala yang diharapkan

- PC yang terhubung ke SW-G1 Fa0/1 kehilangan koneksi melalui port tersebut.
- PC tersebut tidak dapat melakukan ping ke gateway 10.101.8.1.
- PC lain yang menggunakan port berbeda tidak seharusnya ikut terputus hanya karena fault ini.
- Status interface menunjukkan `administratively down` atau `disabled`.

## 4.5 Cara tim penguji menemukan

Pada SW-G1:

```cisco
show interfaces status
show interfaces FastEthernet0/1
show running-config interface FastEthernet0/1
```

Pada PC yang terhubung ke port itu:

```text
ipconfig /all
ping 10.101.8.1
```

Bukti yang perlu disimpan:

- Screenshot topologi yang menunjukkan perangkat terkait.
- Screenshot `show interfaces status` atau `show interfaces FastEthernet0/1`.
- Screenshot ping ke gateway yang gagal.

## 4.6 Cara memperbaiki

Pada SW-G1:

```cisco
enable
configure terminal
interface FastEthernet0/1
no shutdown
end
copy running-config startup-config
```

## 4.7 Verifikasi setelah perbaikan

```cisco
show interfaces status
show interfaces FastEthernet0/1
```

Pada PC:

```text
ping 10.101.8.1
```

Status port harus kembali aktif setelah link fisik terhubung. Ping gateway harus berhasil jika konfigurasi IP PC dan gateway juga benar.

## 4.8 Catatan

Jika Fa0/1 pada file aktual bukan port PC Kasir, identifikasi port yang benar dahulu. Jangan menonaktifkan port uplink trunk Gi0/1 karena dampaknya dapat memutus banyak segmen sekaligus dan tidak lagi menjadi fault lokal satu klien.

---

# FAULT 2 — ROUTING: NEXT-HOP STATIC ROUTE G2 SALAH

## 4.9 Tujuan

Membuat jalur dari R-WAN menuju jaringan Gerai 2 menggunakan next-hop yang bukan router tujuan sebenarnya.

## 4.10 Konfigurasi awal

Pada R-WAN, rute jaringan G2 yang tercatat adalah:

```cisco
ip route 10.101.9.0 255.255.255.0 10.101.255.10
```

Alamat 10.101.255.10 adalah alamat sisi R-G2 pada link serial R-WAN–R-G2. Alamat 10.101.255.14 adalah alamat sisi R-G3 pada link serial R-WAN–R-G3.

## 4.11 Langkah menanam fault

1. Klik **R-WAN**.
2. Buka tab **CLI**.
3. Masukkan:

```cisco
enable
configure terminal
no ip route 10.101.9.0 255.255.255.0 10.101.255.10
ip route 10.101.9.0 255.255.255.0 10.101.255.14
end
copy running-config startup-config
```

4. Simpan file.

## 4.12 Gejala yang diharapkan

- Jalur menuju jaringan 10.101.9.0/24 tidak lagi diarahkan langsung ke R-G2.
- Pengujian dari HQ atau gerai lain menuju alamat di jaringan G2 dapat gagal atau mengalami jalur yang salah.
- Rute pada R-WAN menunjukkan next-hop 10.101.255.14 untuk tujuan 10.101.9.0/24.
- Rute salah dapat menimbulkan paket berputar karena R-G3 menggunakan default route kembali ke R-WAN. Periksa jalur aktual dengan traceroute/tracert; jangan mengasumsikan seluruh simulasi selalu memperlihatkan pola yang sama.

## 4.13 Cara tim penguji menemukan

Pada R-WAN:

```cisco
show ip route 10.101.9.0
show running-config | include ^ip route
show ip interface brief
ping 10.101.255.10
ping 10.101.255.14
```

Dari PC atau router yang mempunyai jalur menuju G2:

```text
ping 10.101.9.1
tracert 10.101.9.1
```

Pada beberapa perangkat Cisco, perintah traceroute yang digunakan adalah:

```cisco
traceroute 10.101.9.1
```

Bukti yang perlu disimpan:

- Baris static route yang menunjukkan next-hop keliru.
- Hasil ping atau traceroute menuju jaringan G2.
- Hasil ping ke alamat link R-G2 untuk membedakan gangguan routing dari gangguan fisik.

## 4.14 Cara memperbaiki

Pada R-WAN:

```cisco
enable
configure terminal
no ip route 10.101.9.0 255.255.255.0 10.101.255.14
ip route 10.101.9.0 255.255.255.0 10.101.255.10
end
copy running-config startup-config
```

## 4.15 Verifikasi setelah perbaikan

```cisco
show ip route 10.101.9.0
ping 10.101.255.10
```

Kemudian uji dari sumber yang sesuai menuju alamat G2, misalnya gateway G2 `10.101.9.1` atau alamat loopback R-G2 `10.101.9.254`. Pilih sumber yang memang memiliki rute balik.

## 4.16 Catatan

R-WAN juga memiliki rute Null0 untuk blok gerai `10.101.8.0/21`. Rute Null0 tersebut merupakan bagian rancangan untuk mencegah routing loop ketika rute spesifik gerai tidak tersedia. Jangan menghapus rute Null0 saat menanam atau memperbaiki fault next-hop ini.

---

# FAULT 3 — LAYANAN: DHCP RELAY VLAN KASIR G1 SALAH

## 4.17 Tujuan

Membuat permintaan DHCP dari VLAN Kasir G1 diteruskan ke alamat yang bukan Server-DHCP-DNS.

## 4.18 Konfigurasi awal

Pada R-G1, subinterface VLAN 210 menggunakan:

```cisco
interface GigabitEthernet0/0.210
 encapsulation dot1Q 210
 ip address 10.101.8.1 255.255.255.240
 ip helper-address 10.101.0.66
 ip access-group KASIR-IN in
```

Server-DHCP-DNS adalah `10.101.0.66`. Server-POS adalah `10.101.0.67` dan bukan alamat DHCP relay yang benar.

## 4.19 Langkah menanam fault

1. Klik **R-G1**.
2. Pilih tab **CLI**.
3. Masukkan:

```cisco
enable
configure terminal
interface GigabitEthernet0/0.210
no ip helper-address 10.101.0.66
ip helper-address 10.101.0.67
end
copy running-config startup-config
```

4. Simpan file.

## 4.20 Gejala yang diharapkan

- Klien Kasir G1 yang meminta alamat baru melalui DHCP tidak menerima lease dari server DHCP yang benar.
- Klien dapat menampilkan alamat APIPA `169.254.x.x` jika tidak ada DHCP Offer yang diterima.
- Klien yang masih memiliki lease lama mungkin tetap memakai alamat lama untuk sementara. Karena itu, lakukan release/renew ketika menguji.
- DHCP pada segmen lain tidak sengaja diubah oleh perubahan subinterface VLAN 210 ini.

## 4.21 Cara tim penguji menemukan

Pada PC Kasir G1:

```text
ipconfig /all
ipconfig /release
ipconfig /renew
```

Pada R-G1:

```cisco
show running-config interface GigabitEthernet0/0.210
show running-config | include helper-address
ping 10.101.0.66
```

Pada Server-DHCP-DNS:

- Klik server.
- Buka **Services → DHCP**.
- Pastikan layanan DHCP dalam kondisi **On**.
- Pastikan pool G1-Kasir tersedia dan gateway pool adalah `10.101.8.1`.

Bukti yang perlu disimpan:

- IP PC setelah renew.
- Baris `ip helper-address` pada R-G1.
- Status layanan DHCP dan pool G1-Kasir.

## 4.22 Cara memperbaiki

Pada R-G1:

```cisco
enable
configure terminal
interface GigabitEthernet0/0.210
no ip helper-address 10.101.0.67
ip helper-address 10.101.0.66
end
copy running-config startup-config
```

## 4.23 Verifikasi setelah perbaikan

Pada PC Kasir G1:

```text
ipconfig /release
ipconfig /renew
ipconfig /all
```

Alamat yang diharapkan berada dalam rentang `10.101.8.2–10.101.8.14`, subnet mask `255.255.255.240`, gateway `10.101.8.1`, dan DNS `10.101.0.66`.

## 4.24 Catatan

Jika PC tetap tidak memperoleh alamat setelah helper-address diperbaiki, periksa juga VLAN port switch, trunk, status interface router, DHCP On, pool, dan ACL. Jangan menyimpulkan helper-address sebagai satu-satunya penyebab sebelum pengujian pembeda dilakukan.

---

# FAULT 4 — KONTROL AKSES: WIFI PELANGGAN DIBERI AKSES HTTPS KE SERVER INTERNAL

## 4.25 Tujuan

Membuat satu pelanggaran kebijakan yang tidak selalu menimbulkan keluhan pengguna: klien WiFi pelanggan tetap dapat mengakses internet, tetapi juga memperoleh akses HTTPS ke Server-Inventaris yang seharusnya diblokir.

## 4.26 Kebijakan awal

Menurut as-built Tim 01, WiFi pelanggan G1 berada pada VLAN 230, jaringan `10.101.8.64/26`, gateway `10.101.8.65`. WiFi pelanggan hanya diperbolehkan menggunakan DHCP, DNS, dan internet. Akses ke jaringan internal `10.101.0.0/16` harus ditolak oleh ACL `WIFI-IN`.

Server-Inventaris adalah `10.101.0.68`.

ACL WIFI-IN yang relevan secara konsep:

```cisco
permit udp any eq bootpc any eq bootps
permit udp 10.101.8.64 0.0.0.63 host 10.101.0.66 eq domain
permit tcp 10.101.8.64 0.0.0.63 host 10.101.0.66 eq domain
deny ip 10.101.8.64 0.0.0.63 10.101.0.0 0.0.255.255
permit ip 10.101.8.64 0.0.0.63 any
```

As-built mencatat baris deny WiFi sebagai sequence 40 dan izin umum ke luar sebagai sequence 50. Aturan izin tambahan harus berada **sebelum** baris deny agar dapat dievaluasi terlebih dahulu.

## 4.27 Langkah menanam fault

1. Klik **R-G1**.
2. Buka tab **CLI**.
3. Masukkan perintah berikut untuk menambahkan izin HTTPS dengan sequence 35, yaitu sebelum deny sequence 40:

```cisco
enable
configure terminal
ip access-list extended WIFI-IN
35 permit tcp 10.101.8.64 0.0.0.63 host 10.101.0.68 eq 443
end
copy running-config startup-config
```

4. Simpan file.

> Jika IOS Packet Tracer pada file tersebut menolak sequence 35 atau urutan ACL berbeda, tampilkan dahulu `show access-lists WIFI-IN`. Gunakan nomor sequence yang benar-benar berada setelah izin DNS dan sebelum deny internal. Jangan menambahkan aturan tanpa memeriksa urutannya.

## 4.28 Gejala yang diharapkan

- HP/klien WiFi G1 tetap memperoleh alamat dari pool WiFi G1, yaitu `10.101.8.66–10.101.8.126`.
- DNS tetap berjalan.
- Internet tetap berjalan.
- Koneksi HTTPS dari WiFi pelanggan menuju Server-Inventaris `10.101.0.68` dapat diizinkan oleh aturan tambahan, sehingga melanggar kebijakan isolasi.
- Akses ke server internal lain tetap ditolak oleh aturan deny, jika tidak ada izin lain.

## 4.29 Cara tim penguji menemukan

Dari klien WiFi G1:

1. Hubungkan perangkat ke SSID `RITEL-G1-GUEST`.
2. Pastikan memperoleh alamat `10.101.8.x` pada rentang WiFi G1.
3. Coba buka `https://10.101.0.68` jika layanan HTTPS server aktif.
4. Bandingkan dengan kebijakan WiFi yang melarang akses ke seluruh jaringan internal.

Pada R-G1:

```cisco
show access-lists WIFI-IN
show running-config | section ip access-list extended WIFI-IN
```

Perhatikan adanya baris izin menuju host `10.101.0.68` sebelum deny jaringan internal dan counter hit pada baris tersebut setelah pengujian.

Bukti yang perlu disimpan:

- Alamat IP klien WiFi.
- Hasil percobaan akses ke server internal.
- Urutan ACL WIFI-IN.
- Counter ACL sebelum dan sesudah pengujian, jika Packet Tracer menampilkannya.

## 4.30 Cara memperbaiki

Hapus hanya aturan tambahan sequence 35:

```cisco
enable
configure terminal
ip access-list extended WIFI-IN
no 35
end
copy running-config startup-config
```

## 4.31 Verifikasi setelah perbaikan

Ulangi pengujian dari klien WiFi:

- HTTPS ke `10.101.0.68` harus ditolak sesuai kebijakan.
- DNS ke `10.101.0.66` harus tetap diizinkan.
- Akses internet ke `198.51.100.2` harus tetap berjalan.

Pada R-G1:

```cisco
show access-lists WIFI-IN
```

Pastikan aturan izin tambahan sudah tidak ada dan deny internal tetap berada sebelum izin akses ke luar.

## 4.32 Catatan

Ini merupakan fault kontrol akses yang dapat luput dari pengujian konektivitas umum. Internet pengguna tetap berjalan, sehingga penguji harus menguji **tujuan yang secara kebijakan dilarang**, bukan hanya memeriksa apakah WiFi bisa terhubung ke internet.

---

# FAULT 5 — BEBAS: RECORD DNS POS MENGARAH KE IP YANG SALAH

## 4.33 Tujuan

Membuat nama domain `pos.ritel.local` diterjemahkan ke alamat Server-Inventaris, bukan Server-POS. Gangguan ini membedakan pengujian akses berbasis nama domain dan akses langsung menggunakan IP.

## 4.34 Konfigurasi awal

Record DNS yang tercatat pada as-built:

| Name | Type | Address yang benar |
|---|---|---|
| `pos.ritel.local` | A | 10.101.0.67 |
| `inventaris.ritel.local` | A | 10.101.0.68 |
| `web.internet.test` | A | 198.51.100.2 |

Server DNS adalah `10.101.0.66`.

## 4.35 Langkah menanam fault

1. Klik **Server-DHCP-DNS**.
2. Buka tab **Services**.
3. Pilih **DNS**.
4. Pastikan layanan DNS dalam kondisi **On**.
5. Cari record `pos.ritel.local`.
6. Ubah alamat dari `10.101.0.67` menjadi `10.101.0.68`.
7. Klik **Save** atau **Add/Update** sesuai tampilan Packet Tracer.
8. Pastikan record lain tidak ikut berubah.
9. Simpan file Packet Tracer.

## 4.36 Gejala yang diharapkan

- `nslookup pos.ritel.local` mengembalikan `10.101.0.68`, bukan `10.101.0.67`.
- Akses ke Server-POS dengan IP langsung `10.101.0.67` dapat tetap berhasil jika layanan dan ACL mengizinkan.
- Akses berbasis nama domain dapat menuju server yang salah.
- Record `inventaris.ritel.local` dan `web.internet.test` tetap sesuai.

## 4.37 Cara tim penguji menemukan

Dari PC yang menggunakan DNS `10.101.0.66`:

```text
ipconfig /all
nslookup pos.ritel.local
nslookup inventaris.ritel.local
nslookup web.internet.test
```

Bandingkan hasil dengan tabel DNS pada dokumen as-built. Lakukan juga perbandingan:

- Akses berdasarkan nama: `pos.ritel.local`.
- Akses berdasarkan IP: `10.101.0.67`.

Bukti yang perlu disimpan:

- Output `nslookup`.
- Screenshot record DNS pada Server-DHCP-DNS.
- Hasil perbandingan akses menggunakan nama dan IP.

## 4.38 Cara memperbaiki

Pada Server-DHCP-DNS:

1. Buka **Services → DNS**.
2. Pilih record `pos.ritel.local`.
3. Ubah kembali Address menjadi `10.101.0.67`.
4. Simpan perubahan.

## 4.39 Verifikasi setelah perbaikan

Dari PC:

```text
nslookup pos.ritel.local
```

Hasil yang benar adalah `10.101.0.67`. Ulangi pengujian dua record lain untuk memastikan tidak berubah:

```text
nslookup inventaris.ritel.local
nslookup web.internet.test
```

## 4.40 Catatan

Jika hasil DNS lama masih terlihat, periksa kembali DNS Server yang digunakan klien dan ulangi query. Jangan langsung menyimpulkan record belum berubah tanpa memastikan klien bertanya ke server DNS `10.101.0.66`.

---

# 5. PENGUJIAN SETELAH PENANAMAN

Setelah kelima fault ditanam, lakukan uji satu per satu. Hasil aktual bisa berbeda jika file Packet Tracer memiliki perbedaan kondisi, layanan belum aktif, atau perangkat belum memperoleh alamat.

| Fault | Uji utama | Gejala yang dicari | Perangkat pemeriksaan |
|---|---|---|---|
| 1. Layer 1–2 | Ping PC Kasir G1 ke 10.101.8.1; periksa status Fa0/1 | Port administratively down dan PC kehilangan koneksi | PC Kasir G1, SW-G1 |
| 2. Routing | Ping/traceroute menuju jaringan G2; periksa rute 10.101.9.0/24 | Next-hop rute G2 menunjuk ke 10.101.255.14 | PC sumber, R-WAN |
| 3. DHCP | Release/renew PC Kasir G1; periksa helper-address | PC tidak mendapat lease yang benar; helper mengarah ke .67 | PC Kasir G1, R-G1, Server-DHCP-DNS |
| 4. ACL | Dari WiFi G1 coba HTTPS ke 10.101.0.68; periksa ACL | Akses internal yang seharusnya dilarang justru diizinkan | HP/klien WiFi G1, R-G1 |
| 5. DNS | `nslookup pos.ritel.local` | Nama POS diterjemahkan ke 10.101.0.68 | PC klien, Server-DHCP-DNS |

## 5.1 Pemeriksaan cakupan awal (Lampiran D)

Sebelum mengubah konfigurasi, isi tabel ini. Lakukan uji dari perangkat yang disebutkan dan catat hasil yang benar-benar terlihat.

| No. | Uji cakupan | Sumber | Tujuan | Protokol / metode | Hasil aktual |
|---|---|---|---|---|---|
| 1 | Klien ke gateway sendiri | PC Kasir G1 | 10.101.8.1 | ICMP / ping | Isi hasil |
| 2 | Klien ke klien satu segmen | PC Kasir G1 | PC Kasir G1 lain pada VLAN 210 | ICMP / ping | Isi hasil |
| 3 | Klien ke segmen lain | PC Kasir G1 | Host Gudang G1 / WiFi G1 | ICMP / ping | Isi hasil |
| 4 | Klien ke server menggunakan IP | PC Kasir G1 | 10.101.0.67 atau 10.101.0.68 | TCP/443 atau ICMP sesuai kebijakan | Isi hasil |
| 5 | Klien ke server menggunakan nama | PC Kasir G1 | `pos.ritel.local` | DNS UDP/53 lalu TCP/443 | Isi hasil |
| 6 | Klien ke internet | PC/HP yang diizinkan | 198.51.100.2 | ICMP atau HTTP/TCP sesuai layanan | Isi hasil |
| 7 | Klien kedua ke tujuan yang sama | Klien kedua | Tujuan uji yang sama | Protokol yang sama | Isi hasil |

**Penting:** jangan mengharapkan semua pasangan sumber-tujuan berhasil. ACL memang membatasi beberapa komunikasi. Nilai hasil berdasarkan matriks kebijakan, bukan berdasarkan anggapan bahwa semua ping harus berhasil.

# 6. CARA MENGEMBALIKAN KONFIGURASI

Jika ingin mengembalikan salinan latihan ke kondisi awal, gunakan cara berikut.

## 6.1 Pemulihan per fault

| Fault | Perangkat | Pemulihan |
|---|---|---|
| Layer 1–2 | SW-G1 | `interface Fa0/1` lalu `no shutdown` |
| Routing | R-WAN | Hapus static route next-hop `.14`, pasang kembali next-hop `.10` |
| DHCP relay | R-G1 | Hapus helper `.67`, pasang helper `.66` pada G0/0.210 |
| ACL | R-G1 | Hapus sequence 35 dari ACL WIFI-IN |
| DNS | Server-DHCP-DNS | Ubah record POS kembali ke 10.101.0.67 |

## 6.2 Pemulihan menyeluruh

Jika konfigurasi sudah terlalu banyak berubah:

1. Tutup salinan yang rusak tanpa menimpa file asli.
2. Buka kembali `proyek-tim-01.pkt` asli atau titik pemulihan yang disediakan tim.
3. Bandingkan konfigurasi perangkat dengan `konfigurasi-tim-01.txt`.
4. Pulihkan layanan DHCP/DNS, routing, NAT, ACL, dan wireless sesuai urutan dokumentasi tim.
5. Jalankan kembali matriks verifikasi.
6. Simpan sebagai file baru, misalnya `proyek-tim-01-recovery.pkt`.

Jangan menempel seluruh konfigurasi global secara sembarangan ke perangkat yang sedang berjalan. Pulihkan bagian yang salah dan periksa hasil setiap tahap.

# 7. PANDUAN AUDIT TIM LAIN — BAGIAN A

Bagian A bukan daftar fault yang ditanam pada file sendiri. Bagian A adalah catatan pengujian terhadap **jaringan tim yang kalian audit**. Setiap temuan harus dapat diulang oleh orang lain.

## 7.1 Format wajib satu pengujian

Setiap uji minimal memuat:

- ID pengujian.
- Perangkat sumber.
- Alamat IP sumber.
- Alamat IP atau nama tujuan.
- Protokol dan port jika relevan.
- Perintah atau langkah pengujian.
- Hasil yang diharapkan berdasarkan kebijakan/desain.
- Hasil aktual yang terlihat.
- Status (sesuai/tidak sesuai).
- Bukti (screenshot atau output CLI).

## 7.2 Contoh format audit yang dapat diulang

> Contoh di bawah memakai alamat Tim 01 sebagai **contoh format**. Jika mengaudit tim lain, ganti perangkat, alamat, VLAN, dan kebijakannya dengan data tim yang sedang diuji. Kolom hasil aktual harus diisi setelah pengujian dilakukan.

| ID | Dari perangkat / IP | Ke alamat / nama | Protokol | Cara uji | Harapan | Hasil aktual |
|---|---|---|---|---|---|---|
| AUD-01 | PC Kasir G1 / IP aktual klien | Gateway 10.101.8.1 | ICMP | `ping 10.101.8.1` | Berhasil | Isi hasil langsung |
| AUD-02 | PC Kasir G1 / IP aktual klien | Server-POS 10.101.0.67 | TCP/443 | Buka `https://10.101.0.67` | Diizinkan oleh kebijakan Kasir | Isi hasil langsung |
| AUD-03 | PC Kasir G1 / IP aktual klien | Server-Inventaris 10.101.0.68 | TCP/443 | Buka `https://10.101.0.68` | Ditolak oleh kebijakan Kasir | Isi hasil langsung |
| AUD-04 | PC Gudang G1 / IP aktual klien | Server-Inventaris 10.101.0.68 | TCP/443 | Buka `https://10.101.0.68` | Diizinkan oleh kebijakan Gudang | Isi hasil langsung |
| AUD-05 | HP WiFi G1 / IP aktual klien | Server-POS 10.101.0.67 | TCP/443 | Buka `https://10.101.0.67` | Ditolak oleh kebijakan WiFi | Isi hasil langsung |
| AUD-06 | HP WiFi G1 / IP aktual klien | Server-Internet 198.51.100.2 | HTTP/TCP atau ICMP | Buka `http://web.internet.test` atau ping IP | Diizinkan sesuai layanan | Isi hasil langsung |
| AUD-07 | PC klien / IP aktual | `pos.ritel.local` | DNS UDP/53 | `nslookup pos.ritel.local` | 10.101.0.67 | Isi hasil langsung |
| AUD-08 | PC-Mgmt-HQ / 10.101.0.82 (jika alamat aktual sesuai) | Loopback router yang diuji | SSH/TCP 22 | `ssh -l admin <alamat-loopback>` | Diizinkan dari sumber manajemen yang sah | Isi hasil langsung |

## 7.3 Contoh pencatatan temuan audit konfigurasi

Pemeriksaan konfigurasi dapat melengkapi uji trafik. Contohnya:

| No. | Perangkat | Perintah | Hal yang diperiksa | Temuan aktual |
|---|---|---|---|---|
| 1 | Switch | `show interfaces trunk` | VLAN yang diizinkan pada trunk | Isi berdasarkan output |
| 2 | Switch | `show interfaces status` | Port tidak terpakai dan statusnya | Isi berdasarkan output |
| 3 | Router | `show ip route` | Rute tujuan dan next-hop | Isi berdasarkan output |
| 4 | Router | `show access-lists` | Urutan ACL, izin, deny, dan counter | Isi berdasarkan output |
| 5 | Router | `show running-config` | DHCP relay, interface, NAT, SSH | Isi berdasarkan output |
| 6 | Server | Services → DHCP/DNS | Status layanan, pool, record | Isi berdasarkan tampilan |

## 7.4 Template satu temuan audit

Salin bagian berikut untuk setiap temuan:

```text
ID Temuan:
Nama temuan:
Perangkat sumber:
IP sumber:
Alamat/nama tujuan:
Protokol/port:
Perintah/langkah uji:
Hasil yang diharapkan:
Hasil aktual:
Status: SESUAI / TIDAK SESUAI
Bukti:
Dampak:
Rekomendasi:
```

**Jangan menulis “berhasil” atau “gagal” tanpa menyebut apa yang diuji.** Contoh yang benar: “Dari PC-Kasir-G1 dengan IP 10.101.8.2 dilakukan ping ICMP ke gateway 10.101.8.1; empat echo request mendapat reply.” Sesuaikan jumlah paket dengan output aktual.

# 8. TEMPLATE FAULT REPORT — BAGIAN B / LAMPIRAN D

Gunakan template ini untuk **lima fault yang benar-benar ditanam tim lain pada file yang kalian terima**. Nama kategori dapat disesuaikan jika fault yang diterima berbeda, tetapi kategori yang diwajibkan tugas harus tetap terpenuhi.

## 8.1 Data umum

```text
Nama tim yang diperiksa:
Nama tim penanam fault:
Nama file Packet Tracer yang diterima:
Nama pemeriksa:
Tanggal pemeriksaan:
Waktu mulai:
Waktu selesai:
Versi Cisco Packet Tracer:
```

## 8.2 Cakupan pengujian awal

| Uji | Dari perangkat | Ke tujuan | Protokol/metode | Hasil aktual | Keterangan |
|---|---|---|---|---|---|
| Gateway sendiri | | | ICMP | | |
| Klien satu segmen | | | ICMP | | |
| Segmen lain | | | ICMP/TCP | | |
| Server via IP | | | ICMP/TCP | | |
| Server via nama | | | DNS + TCP | | |
| Internet | | | ICMP/HTTP | | |
| Klien kedua | | | Sama dengan uji pembanding | | |

## 8.3 Template lengkap untuk satu fault

```text
FAULT KE-:
Kategori:
Waktu ditemukan:
Waktu mulai troubleshooting:
Waktu perbaikan selesai:
Durasi:

A. GEJALA
Apa yang terlihat?
Pesan error/output:
Perangkat/segmen terdampak:
Perangkat/segmen yang tetap normal:

B. HIPOTESIS
Dugaan penyebab 1:
Akibat yang diperkirakan jika dugaan benar:
Pengujian pembeda:
Hasil pengujian pembeda:

Dugaan penyebab 2 (jika diperlukan):
Akibat yang diperkirakan:
Pengujian pembeda:
Hasil pengujian pembeda:

C. CARA MENEMUKAN / UJI YANG DIJALANKAN
Perangkat sumber:
Alamat sumber:
Alamat/nama tujuan:
Protokol/port:
Perintah atau langkah:
Output aktual:
Kesimpulan uji:

D. AKAR MASALAH
Perangkat penyebab:
Interface/layanan/ACL/rute/record terkait:
Konfigurasi yang ditemukan:
Konfigurasi yang seharusnya:
Mengapa konfigurasi tersebut menimbulkan gejala:

E. PERBAIKAN
Perintah/langkah perbaikan:
Konfigurasi setelah diperbaiki:
Waktu perbaikan:

F. VERIFIKASI
Uji ulang yang dilakukan:
Perangkat sumber dan alamat:
Alamat/nama tujuan:
Protokol/port:
Hasil setelah perbaikan:
Uji layanan lain yang dipastikan tetap berjalan:
Bukti screenshot/output:
Status akhir: SELESAI / BELUM SELESAI
```

## 8.4 Mengisi waktu dengan benar

Catat waktu ketika kegiatan benar-benar berlangsung, bukan waktu perkiraan yang dibuat setelah laporan selesai.

| Aktivitas | Waktu |
|---|---|
| Fault pertama kali terlihat | HH:MM |
| Pengujian awal dimulai | HH:MM |
| Akar masalah ditemukan | HH:MM |
| Perbaikan dilakukan | HH:MM |
| Verifikasi selesai | HH:MM |
| Total durasi | Selisih waktu aktual |

Jika tidak ada pencatatan waktu real-time, tulis “waktu tidak tercatat” dan jangan membuat angka seolah-olah merupakan catatan aktual.

# 9. CONTOH PENGISIAN FAULT REPORT UNTUK LIMA FAULT LATIHAN

> Bagian ini adalah **contoh simulasi berdasarkan lima fault pada Bab 4**. Gunakan struktur dan alur penalarannya, tetapi ganti waktu, output, IP klien, serta hasil dengan bukti dari file yang benar-benar diuji.

## CONTOH FAULT 1 — LAYER 1–2: PORT SW-G1 FA0/1 SHUTDOWN

**Kategori:** Layer 1–2  
**Waktu ditemukan:** isi waktu aktual  
**Durasi:** isi berdasarkan catatan aktual

### A. Gejala

PC yang terhubung ke SW-G1 Fa0/1 tidak dapat mengakses gateway jaringan Kasir G1. Perangkat lain pada segmen yang menggunakan port berbeda masih dapat berkomunikasi. Gejala ini menunjukkan gangguan kemungkinan bersifat lokal pada jalur PC tersebut, bukan gangguan seluruh router atau seluruh gerai.

### B. Hipotesis

- Hipotesis 1: kabel atau konektor antara PC dan switch terputus.
- Hipotesis 2: interface switch dinonaktifkan secara administratif.
- Hipotesis 3: port ditempatkan pada VLAN yang salah.

Pengujian pembeda dilakukan dengan memeriksa status interface, VLAN port, dan konfigurasi interface.

### C. Cara menemukan

Dari PC terkait:

```text
ipconfig /all
ping 10.101.8.1
```

Pada SW-G1:

```cisco
show interfaces status
show interfaces FastEthernet0/1
show vlan brief
show running-config interface FastEthernet0/1
```

**Temuan yang diharapkan pada fault latihan:** Fa0/1 menunjukkan administratively down dan konfigurasi memuat `shutdown`.

### D. Akar masalah

Interface SW-G1 Fa0/1 yang terhubung ke PC Kasir G1 dinonaktifkan. Akibatnya, frame Ethernet dari PC tidak dapat diteruskan melalui port tersebut.

### E. Perbaikan

```cisco
enable
configure terminal
interface FastEthernet0/1
no shutdown
end
copy running-config startup-config
```

### F. Verifikasi

Jalankan kembali `show interfaces status`, lalu ping `10.101.8.1` dari PC. Catat output aktual. Pastikan hanya interface yang relevan yang diaktifkan dan port lain tidak berubah.

---

## CONTOH FAULT 2 — ROUTING: NEXT-HOP RUTE G2 SALAH

**Kategori:** Routing  
**Waktu ditemukan:** isi waktu aktual  
**Durasi:** isi berdasarkan catatan aktual

### A. Gejala

Akses dari jaringan lain menuju jaringan Gerai 2 mengalami kegagalan, sedangkan tujuan ke gerai lain dapat tetap berjalan. Pemeriksaan awal perlu membedakan apakah masalah berasal dari link serial, interface router, atau rute menuju G2.

### B. Hipotesis

- Hipotesis 1: link serial R-WAN–R-G2 down.
- Hipotesis 2: static route jaringan G2 memakai next-hop yang salah.
- Hipotesis 3: rute balik dari R-G2 tidak tersedia.

### C. Cara menemukan

Pada R-WAN:

```cisco
show ip interface brief
show ip route 10.101.9.0
show running-config | include ^ip route
ping 10.101.255.10
```

Dari sumber yang memiliki rute:

```text
tracert 10.101.9.1
```

Bandingkan next-hop aktual dengan alamat link R-WAN–R-G2. Pada konfigurasi acuan, next-hop R-G2 adalah `10.101.255.10`, sedangkan `10.101.255.14` adalah sisi R-G3.

### D. Akar masalah

Static route `10.101.9.0/24` pada R-WAN diarahkan ke `10.101.255.14`, bukan ke `10.101.255.10`. Dengan demikian, paket menuju G2 diteruskan ke router yang bukan tujuan link G2.

### E. Perbaikan

```cisco
enable
configure terminal
no ip route 10.101.9.0 255.255.255.0 10.101.255.14
ip route 10.101.9.0 255.255.255.0 10.101.255.10
end
copy running-config startup-config
```

### F. Verifikasi

```cisco
show ip route 10.101.9.0
ping 10.101.255.10
```

Uji ulang akses ke alamat tujuan G2 dari sumber yang sama. Catat apakah ping/traceroute pulih. Pastikan rute gerai lain tetap ada.

---

## CONTOH FAULT 3 — LAYANAN: DHCP RELAY R-G1 SALAH

**Kategori:** Layanan  
**Waktu ditemukan:** isi waktu aktual  
**Durasi:** isi berdasarkan catatan aktual

### A. Gejala

PC Kasir G1 tidak mendapatkan alamat dari pool DHCP yang semestinya. Jika DHCP tidak memberikan lease, PC dapat menampilkan alamat APIPA. Klien yang masih memegang lease lama mungkin belum langsung menunjukkan gangguan, sehingga pengujian release/renew diperlukan.

### B. Hipotesis

- Hipotesis 1: layanan DHCP server mati.
- Hipotesis 2: pool G1-Kasir tidak tersedia atau salah.
- Hipotesis 3: `ip helper-address` pada subinterface VLAN 210 mengarah ke alamat yang salah.
- Hipotesis 4: ACL atau VLAN menghalangi DHCP.

### C. Cara menemukan

Pada PC:

```text
ipconfig /release
ipconfig /renew
ipconfig /all
```

Pada R-G1:

```cisco
show running-config interface GigabitEthernet0/0.210
show running-config | include helper-address
```

Pada Server-DHCP-DNS, periksa Services → DHCP, status On, dan pool G1-Kasir. Server yang benar adalah `10.101.0.66`.

### D. Akar masalah

Subinterface `GigabitEthernet0/0.210` menggunakan helper-address `10.101.0.67`, yaitu alamat Server-POS. DHCP relay seharusnya mengarah ke Server-DHCP-DNS `10.101.0.66`.

### E. Perbaikan

```cisco
enable
configure terminal
interface GigabitEthernet0/0.210
no ip helper-address 10.101.0.67
ip helper-address 10.101.0.66
end
copy running-config startup-config
```

### F. Verifikasi

Pada PC:

```text
ipconfig /release
ipconfig /renew
ipconfig /all
```

Pastikan alamat berada pada rentang `10.101.8.2–10.101.8.14`, gateway `10.101.8.1`, dan DNS `10.101.0.66`. Uji klien DHCP lain untuk memastikan perubahan tidak merusak pool lain.

---

## CONTOH FAULT 4 — KONTROL AKSES: WIFI DAPAT MENGAKSES SERVER INTERNAL

**Kategori:** Kontrol akses  
**Waktu ditemukan:** isi waktu aktual  
**Durasi:** isi berdasarkan catatan aktual

### A. Gejala

Klien WiFi pelanggan tetap dapat menggunakan internet seperti biasa. Namun, ketika diuji terhadap server internal yang seharusnya diblokir, akses HTTPS ke Server-Inventaris `10.101.0.68` justru berhasil. Ini merupakan pelanggaran kebijakan keamanan walaupun tidak menimbulkan keluhan konektivitas umum.

### B. Hipotesis

- Hipotesis 1: ACL WIFI-IN tidak dipasang pada interface/subinterface sumber.
- Hipotesis 2: terdapat aturan permit yang mendahului aturan deny internal.
- Hipotesis 3: alamat sumber klien tidak termasuk subnet WiFi yang diuji.

### C. Cara menemukan

Dari klien WiFi G1, catat alamat IP dengan `ipconfig` atau tampilan konfigurasi IP perangkat. Uji akses HTTPS ke `10.101.0.68`. Pada R-G1 jalankan:

```cisco
show access-lists WIFI-IN
show running-config | section ip access-list extended WIFI-IN
```

Periksa urutan sequence dan counter ACL.

### D. Akar masalah

ACL WIFI-IN memiliki izin TCP dari jaringan `10.101.8.64/26` menuju host `10.101.0.68` pada port 443 sebelum aturan deny menuju jaringan internal `10.101.0.0/16`. Karena ACL dievaluasi dari atas ke bawah, paket cocok dengan permit terlebih dahulu.

### E. Perbaikan

Hapus aturan izin tambahan sequence 35:

```cisco
enable
configure terminal
ip access-list extended WIFI-IN
no 35
end
copy running-config startup-config
```

### F. Verifikasi

- HTTPS dari WiFi ke `10.101.0.68` harus ditolak.
- DNS ke `10.101.0.66` tetap diizinkan.
- Internet ke `198.51.100.2` tetap dapat digunakan.
- `show access-lists WIFI-IN` harus menunjukkan urutan izin DNS, deny jaringan internal, lalu izin tujuan luar.

Catat hasil aktual dan bukti counter ACL.

---

## CONTOH FAULT 5 — BEBAS: RECORD DNS POS SALAH

**Kategori:** Bebas (DNS)  
**Waktu ditemukan:** isi waktu aktual  
**Durasi:** isi berdasarkan catatan aktual

### A. Gejala

Pengguna tidak mendapatkan server POS yang benar ketika menggunakan nama `pos.ritel.local`. Akses menggunakan IP langsung dapat tetap mengarah ke Server-POS, sehingga gangguan hanya terlihat ketika nama domain digunakan.

### B. Hipotesis

- Hipotesis 1: klien menggunakan alamat DNS yang salah.
- Hipotesis 2: layanan DNS pada server mati.
- Hipotesis 3: record A `pos.ritel.local` mengarah ke IP yang salah.

### C. Cara menemukan

Pada klien:

```text
ipconfig /all
nslookup pos.ritel.local
nslookup inventaris.ritel.local
```

Pada Server-DHCP-DNS, buka Services → DNS dan periksa record A. Alamat benar untuk `pos.ritel.local` adalah `10.101.0.67`.

### D. Akar masalah

Record A `pos.ritel.local` diarahkan ke `10.101.0.68`, yaitu alamat Server-Inventaris, bukan Server-POS.

### E. Perbaikan

Pada Server-DHCP-DNS → Services → DNS, ubah record `pos.ritel.local` menjadi `10.101.0.67`, lalu simpan.

### F. Verifikasi

Jalankan kembali:

```text
nslookup pos.ritel.local
```

Pastikan hasilnya `10.101.0.67`. Uji record inventaris dan internet agar tetap mengarah ke alamat yang benar.

---

# 10. REKAPITULASI FAULT REPORT

Isi berdasarkan fault yang benar-benar ditemukan, bukan hanya daftar contoh latihan.

| No. | Kategori | Gejala utama | Perangkat penyebab | Waktu ditemukan | Durasi | Status |
|---|---|---|---|---|---|---|
| 1 | Layer 1–2 | | | | | |
| 2 | Routing | | | | | |
| 3 | Layanan | | | | | |
| 4 | Kontrol akses | | | | | |
| 5 | Bebas | | | | | |

## 10.1 Kesimpulan Fault Report

Tuliskan ringkasan berdasarkan bukti:

- Jumlah fault yang ditemukan: ___ dari 5.
- Fault yang membutuhkan waktu paling lama: ___, karena ___ .
- Pengujian pembeda yang paling membantu: ___ .
- Layanan yang berhasil dipulihkan: ___ .
- Pengujian akhir yang dilakukan: ___ .
- Apakah seluruh jaringan kembali sesuai matriks kebijakan: ___ .

# 11. CHECKLIST PENYERAHAN

## Sebelum menyerahkan file fault buatan

- [ ] File asli tidak ditimpa.
- [ ] Salinan file sudah dibuat.
- [ ] Lima fault ditanam pada perangkat yang tepat.
- [ ] Setiap fault sudah diuji dan menghasilkan gejala.
- [ ] Tidak ada fault tambahan yang tidak disengaja.
- [ ] Catatan pemulihan disimpan oleh tim.
- [ ] File Packet Tracer sudah disimpan.

## Saat menerima file dari tim lain

- [ ] Nama file dan tim penanam dicatat.
- [ ] Kondisi awal jaringan diperiksa.
- [ ] Uji cakupan awal dilakukan sebelum perubahan konfigurasi.
- [ ] Setiap gejala dicatat dengan perangkat sumber dan tujuan.
- [ ] Hipotesis ditulis sebelum pengujian pembeda.
- [ ] Output perintah dan screenshot disimpan.
- [ ] Akar masalah ditunjukkan dengan baris konfigurasi atau pengaturan yang tepat.
- [ ] Perbaikan dilakukan satu per satu.
- [ ] Setiap perbaikan diverifikasi.
- [ ] Waktu aktual dicatat.
- [ ] Lima fault final sesuai dengan fault yang benar-benar ditemukan.

# 12. CATATAN TEKNIS DAN BATASAN SIMULASI

1. **Ping bukan satu-satunya bukti layanan.** ACL dapat memblokir ICMP tetapi mengizinkan HTTPS, atau sebaliknya. Uji protokol dan port yang sesuai dengan kebijakan.
2. **DHCP dapat terlihat normal karena lease lama.** Lakukan release/renew untuk menguji proses memperoleh alamat baru.
3. **DNS dan akses IP adalah dua pengujian berbeda.** Jika akses IP berhasil tetapi nama gagal, periksa resolusi DNS.
4. **ACL diproses berurutan.** Aturan permit yang berada sebelum deny dapat membuat akses terlarang menjadi terbuka. Selalu periksa sequence dan counter.
5. **Routing memerlukan jalur pergi dan jalur balik.** Kegagalan ping belum tentu berarti rute pergi salah; periksa rute balik, interface, dan sumber paket.
6. **Status interface perlu dibaca dengan benar.** `administratively down` mengarah pada shutdown konfigurasi; `down/down` dapat berkaitan dengan link fisik atau sisi lawan; `up/down` dapat berkaitan dengan protokol/link.
7. **Waktu laporan harus aktual.** Jangan membuat waktu seolah-olah berasal dari pengukuran jika tidak dicatat saat praktikum.
8. **Audit tim lain harus memakai konfigurasi tim tersebut.** Alamat dan kebijakan Tim 01 hanya contoh jika objek auditnya berbeda.
9. **Contoh fault tidak otomatis sama dengan lima fault yang ditanam tim lain.** Bagian contoh pada dokumen ini digunakan untuk memahami struktur dan metode, bukan menggantikan hasil pemeriksaan file yang diterima.

---

**Akhir dokumen — Panduan Penanaman Fault dan Fault Report DMJK Tim 01.**

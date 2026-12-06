# Panduan Audit dan Perbaikan Konfigurasi DMJK
## Tim 01 – Jaringan Ritel Multi-Cabang

**Tujuan dokumen:** menjadi panduan pemeriksaan silang antarkelompok. Dokumen ini menjelaskan masalah yang perlu diperiksa pada file Packet Tracer (PKT), cara membuktikannya, rekomendasi perbaikan, serta pertanyaan dan jawaban yang mungkin diajukan kelompok lain.

> **Penting:** pemeriksaan ini bukan kegiatan menanam atau membuat kesalahan. Kelompok pemeriksa hanya memeriksa kondisi konfigurasi yang sudah ada. Jangan langsung mengubah konfigurasi sebelum membuktikan bahwa port, VLAN, atau aturan ACL memang bermasalah.

---

## 1. Ringkasan temuan

| No. | Prioritas | Temuan | Perangkat/bagian | Inti pemeriksaan |
|---|---|---|---|---|
| 1 | Tinggi | Trunk belum membatasi VLAN yang boleh lewat | SW-HQ dan SW-G1, SW-G2, SW-G3 | Periksa `switchport trunk allowed vlan` |
| 2 | Tinggi | Port kosong belum diamankan dengan VLAN 999 dan `shutdown` | SW-HQ dan SW-G1 | Pastikan port benar-benar tidak digunakan, lalu amankan |
| 3 | Menengah | Izin UDP dengan source port 53 pada OUTSIDE-IN terlalu luas | R-HQ | Pastikan kebutuhan DNS dan batasi sumber/tujuan bila memungkinkan |
| 4 | Menengah | ACL KASIR-IN dan GUDANG-IN pada R-G4 tidak memiliki explicit deny/log | R-G4 | Periksa akhir ACL dan samakan dengan kebijakan |
| 5 | Menengah | Standar deny/log ACL berbeda antar-gerai | R-G1 sampai R-G4 | Bandingkan ACL dan tetapkan standar yang sama |

### Cara membaca status temuan

- **Terlihat pada konfigurasi ekspor:** baris konfigurasi yang tidak sesuai dapat ditemukan pada `konfigurasi-tim-01.txt`.
- **Perlu validasi di PKT:** harus diperiksa lagi pada perangkat aktif di Packet Tracer. Bisa saja file PKT sudah diperbaiki setelah konfigurasi diekspor.
- **Terbukti bermasalah:** hasil pemeriksaan di PKT menunjukkan kondisi yang tidak sesuai rancangan atau kebijakan.
- **Tidak terbukti:** konfigurasi PKT sudah sesuai; jangan lakukan perubahan hanya karena temuan lama.

---

# 2. Temuan 1 – Trunk belum membatasi VLAN yang boleh lewat

**Prioritas: Tinggi**

## 2.1 Permasalahan

Port trunk digunakan untuk membawa lalu lintas beberapa VLAN melalui satu sambungan ant perangkat. Pada rancangan jaringan ini, setiap trunk seharusnya hanya membawa VLAN yang memang dibutuhkan di lokasi tersebut.

Berdasarkan dokumen As-Built, daftar VLAN yang diharapkan adalah:

| Perangkat | Port trunk | VLAN yang seharusnya diizinkan |
|---|---|---|
| SW-HQ | Gi0/1 | 110, 120, 199 |
| SW-G1 | Gi0/1 | 210, 220, 230, 299 |
| SW-G2 | Gi0/1 | 210, 220, 230, 299 |
| SW-G3 | Gi0/1 | 210, 220, 230, 299 |
| SW-G4 | Gi0/1 | 210, 220, 230, 299 |

Pada konfigurasi ekspor yang diperiksa, SW-G4 sudah memiliki pembatasan:

```cisco
interface GigabitEthernet0/1
 switchport trunk allowed vlan 210,220,230,299
 switchport mode trunk
```

Sementara SW-HQ dan SW-G1 sampai SW-G3 terlihat hanya memiliki:

```cisco
interface GigabitEthernet0/1
 switchport mode trunk
```

Artinya, konfigurasi tersebut belum menuliskan pembatasan VLAN yang diizinkan. Pada switch Cisco, jika daftar allowed VLAN tidak diatur, trunk umumnya mengizinkan seluruh VLAN secara default. Ini memperluas VLAN yang dapat melintas dibanding kebutuhan rancangan.

**Catatan:** ini merupakan ketidaksesuaian konfigurasi terhadap rancangan dan prinsip pembatasan akses. Belum tentu menyebabkan koneksi gagal. Justru risikonya adalah VLAN yang tidak diperlukan berpotensi ikut melintas.

## 2.2 Cara mengecek di Packet Tracer

Lakukan pada SW-HQ, SW-G1, SW-G2, dan SW-G3.

```cisco
enable
show interfaces trunk
show running-config
```

Untuk memeriksa port tertentu:

```cisco
show interfaces GigabitEthernet0/1 switchport
```

Periksa bagian:
- Operational Mode: trunk.
- Trunking VLANs Enabled.
- Konfigurasi `switchport trunk allowed vlan`.

### Hasil yang diharapkan

- SW-HQ: VLAN 110,120,199.
- SW-G1, SW-G2, SW-G3: VLAN 210,220,230,299.
- SW-G4: VLAN 210,220,230,299.

Jika `Trunking VLANs Enabled` menampilkan seluruh VLAN atau konfigurasi tidak memiliki `switchport trunk allowed vlan`, maka pembatasan belum diterapkan.

## 2.3 Rekomendasi perbaikan

**SW-HQ**

```cisco
enable
configure terminal
interface GigabitEthernet0/1
 switchport mode trunk
 switchport trunk allowed vlan 110,120,199
end
write memory
```

**SW-G1**

```cisco
enable
configure terminal
interface GigabitEthernet0/1
 switchport mode trunk
 switchport trunk allowed vlan 210,220,230,299
end
write memory
```

**SW-G2**

```cisco
enable
configure terminal
interface GigabitEthernet0/1
 switchport mode trunk
 switchport trunk allowed vlan 210,220,230,299
end
write memory
```

**SW-G3**

```cisco
enable
configure terminal
interface GigabitEthernet0/1
 switchport mode trunk
 switchport trunk allowed vlan 210,220,230,299
end
write memory
```

Tidak perlu mengubah SW-G4 jika hasil pemeriksaan menunjukkan konfigurasi tersebut sudah benar.

## 2.4 Pengujian setelah perbaikan

Jalankan:

```cisco
show interfaces trunk
show interfaces GigabitEthernet0/1 switchport
```

Kemudian lakukan uji layanan:
1. Perangkat pada VLAN yang memang digunakan tetap memperoleh DHCP.
2. Perangkat tetap dapat mencapai gateway VLAN masing-masing.
3. Komunikasi ke server yang memang diizinkan tetap berjalan.
4. VLAN yang tidak termasuk daftar allowed tidak melintas melalui trunk tersebut.

Jangan menghapus VLAN dari daftar allowed tanpa memastikan VLAN itu memang tidak diperlukan oleh perangkat di ujung trunk.

## 2.5 Pertanyaan kelompok lain dan jawaban

**Q1. Apa fungsi trunk?**  
A: Trunk membawa lalu lintas dari beberapa VLAN melalui satu link fisik. Biasanya digunakan untuk menghubungkan switch dengan router atau switch lain.

**Q2. Mengapa VLAN pada trunk perlu dibatasi?**  
A: Agar hanya VLAN yang dibutuhkan yang dapat melintas. Ini mengurangi penyebaran lalu lintas VLAN yang tidak relevan dan membuat konfigurasi lebih sesuai dengan rancangan.

**Q3. Apakah trunk tanpa allowed VLAN pasti membuat jaringan mati?**  
A: Tidak. Trunk biasanya tetap dapat bekerja karena secara default mengizinkan semua VLAN. Masalah utamanya adalah pembatasan VLAN belum sesuai rancangan.

**Q4. Mengapa SW-G4 tidak perlu diperbaiki?**  
A: Konfigurasi ekspor SW-G4 sudah mencantumkan `switchport trunk allowed vlan 210,220,230,299`. Tetap verifikasi kondisi PKT sebelum menyatakan selesai.

**Q5. Bagaimana membuktikan perbaikan berhasil?**  
A: Periksa `show interfaces trunk`, pastikan daftar VLAN sesuai lokasi, lalu uji DHCP, gateway, dan layanan yang diperlukan.

---

# 3. Temuan 2 – Port kosong belum diamankan dengan VLAN 999 dan shutdown

**Prioritas: Tinggi**

## 3.1 Permasalahan

Port switch yang tidak digunakan sebaiknya tidak dibiarkan aktif pada VLAN default. Rancangan As-Built menetapkan port yang tidak digunakan untuk dipindahkan ke VLAN 999 dan dinonaktifkan dengan perintah `shutdown`.

Pada konfigurasi ekspor yang diperiksa, port kosong yang perlu diperiksa adalah:

| Switch | Port yang perlu diperiksa |
|---|---|
| SW-HQ | Fa0/6–Fa0/24 dan Gi0/2 |
| SW-G1 | Fa0/5–Fa0/24 dan Gi0/2 |

Port kosong pada SW-G2, SW-G3, dan SW-G4 sudah terlihat dikonfigurasi ke VLAN 999 dan `shutdown` dalam ekspor yang diperiksa. Tetap verifikasi di PKT, tetapi tidak perlu mengubahnya jika sudah sesuai.

**Mengapa perlu diamankan?**
- Port aktif yang tidak digunakan dapat menjadi titik sambungan perangkat tidak dikenal.
- Port yang masih berada pada VLAN default dapat memperluas risiko akses ke jaringan.
- `shutdown` menonaktifkan port secara administratif sehingga tidak dapat digunakan sampai diaktifkan kembali oleh administrator.

**Peringatan:** jangan langsung menonaktifkan port hanya berdasarkan nomor port. Pastikan port tersebut benar-benar kosong dan bukan sambungan ke perangkat, access point, server, router, atau switch lain.

## 3.2 Cara mengecek di Packet Tracer

Pada SW-HQ dan SW-G1, jalankan:

```cisco
enable
show interfaces status
show vlan brief
show running-config
```

Periksa port satu per satu.

Indikator port yang benar-benar tidak digunakan:
- Status menunjukkan `notconnect` atau tidak ada perangkat aktif yang terhubung.
- Tidak ada MAC address perangkat aktif yang dipelajari pada port tersebut.
- Diagram/topologi PKT tidak menunjukkan kabel aktif yang membutuhkan port tersebut.

Untuk memeriksa MAC address:

```cisco
show mac address-table
```

Jika tersedia, periksa port tertentu:

```cisco
show interfaces FastEthernet0/6 switchport
```

### Kondisi yang diharapkan

Setiap port yang benar-benar kosong harus:
1. Berada dalam mode access.
2. Masuk VLAN 999.
3. Berstatus administratively down karena `shutdown`.

## 3.3 Rekomendasi perbaikan

**SW-HQ**

Lakukan hanya setelah memastikan Fa0/6–Fa0/24 dan Gi0/2 tidak digunakan.

```cisco
enable
configure terminal
interface range FastEthernet0/6-24
 switchport mode access
 switchport access vlan 999
 shutdown
exit
interface GigabitEthernet0/2
 switchport mode access
 switchport access vlan 999
 shutdown
end
write memory
```

**SW-G1**

Lakukan hanya setelah memastikan Fa0/5–Fa0/24 dan Gi0/2 tidak digunakan.

```cisco
enable
configure terminal
interface range FastEthernet0/5-24
 switchport mode access
 switchport access vlan 999
 shutdown
exit
interface GigabitEthernet0/2
 switchport mode access
 switchport access vlan 999
 shutdown
end
write memory
```

Jika VLAN 999 belum tersedia pada switch, buat terlebih dahulu:

```cisco
configure terminal
vlan 999
 name UNUSED-PORTS
end
```

Jangan membuat ulang VLAN jika sudah ada.

## 3.4 Pengujian setelah perbaikan

```cisco
show vlan brief
show interfaces status
show running-config
```

Hasil yang diharapkan:
- Port kosong tercatat pada VLAN 999.
- Status port menunjukkan `disabled` atau `administratively down`.
- Port yang digunakan untuk koneksi perangkat tetap aktif.
- Koneksi PC, server, access point, dan trunk tidak terganggu.

## 3.5 Pertanyaan kelompok lain dan jawaban

**Q1. Mengapa port kosong dimasukkan ke VLAN 999?**  
A: VLAN 999 digunakan sebagai VLAN khusus untuk port yang tidak dipakai. Tujuannya memisahkan port kosong dari VLAN operasional.

**Q2. Mengapa tidak cukup hanya memindahkan port ke VLAN 999?**  
A: Port masih dapat aktif secara fisik. Karena itu, port yang tidak digunakan juga dinonaktifkan dengan `shutdown`.

**Q3. Apakah semua port yang statusnya `notconnect` boleh langsung di-shutdown?**  
A: Tidak selalu. Periksa topologi dan fungsi port terlebih dahulu. Ada port yang memang disiapkan untuk perangkat yang sedang tidak menyala atau belum terhubung.

**Q4. Apa akibatnya jika salah men-shutdown port?**  
A: Perangkat yang menggunakan port tersebut akan kehilangan koneksi jaringan.

**Q5. Mengapa port kosong SW-G2 sampai SW-G4 tidak dimasukkan ke daftar perbaikan utama?**  
A: Pada konfigurasi ekspor yang diperiksa, port kosongnya sudah diarahkan ke VLAN 999 dan di-shutdown. Pemeriksaan ulang tetap diperlukan untuk memastikan PKT terbaru sama dengan ekspor.

---

# 4. Temuan 3 – UDP source port 53 pada OUTSIDE-IN terlalu luas

**Prioritas: Menengah**

## 4.1 Permasalahan

Pada R-HQ terdapat ACL `OUTSIDE-IN` yang dipasang pada interface luar. Salah satu baris pada konfigurasi ekspor adalah:

```cisco
ip access-list extended OUTSIDE-IN
 deny ip 10.0.0.0 0.255.255.255 any
 permit icmp host 203.0.115.1 host 203.0.115.2 echo
 permit tcp any any established
 permit udp any eq domain any
 permit icmp any any echo-reply
 deny ip any any
```

Baris yang perlu ditinjau:

```cisco
permit udp any eq domain any
```

`eq domain` berarti port 53. Karena ditempatkan sebagai **source port**, aturan tersebut mengizinkan paket UDP dari alamat sumber mana pun yang menggunakan port sumber 53 menuju tujuan mana pun.

Aturan ini lebih luas daripada izin yang hanya diperlukan untuk menerima balasan DNS dari server DNS yang memang digunakan.

**Mengapa perlu ditinjau?**
- Sumber paket tidak dibatasi ke server DNS tertentu.
- Alamat tujuan tidak dibatasi.
- Source port 53 saja tidak membuktikan bahwa paket merupakan balasan DNS yang sah.
- ACL extended bersifat stateless; aturan ini tidak otomatis memeriksa apakah sebelumnya ada permintaan DNS dari jaringan internal.

Ini adalah masalah cakupan izin keamanan. Jangan langsung menghapusnya sebelum memastikan apakah jaringan memang memerlukan balasan DNS dari internet.

## 4.2 Cara mengecek di Packet Tracer

Pada R-HQ:

```cisco
enable
show access-lists OUTSIDE-IN
show running-config
show ip interface GigabitEthernet0/1
```

Pastikan:
- ACL `OUTSIDE-IN` benar-benar terpasang inbound pada interface WAN.
- Baris `permit udp any eq domain any` masih ada.
- Counter baris tersebut bertambah ketika lalu lintas DNS diuji, jika Packet Tracer menampilkan counter.

Kemudian periksa rancangan layanan:
1. DNS mana yang digunakan klien?
2. Apakah klien hanya menggunakan DNS internal `10.101.0.66`?
3. Apakah R-HQ melakukan DNS forwarding ke DNS eksternal?
4. Jika memakai DNS eksternal, alamat server DNS mana yang benar-benar digunakan?

Jangan menebak alamat DNS eksternal. Ambil dari konfigurasi DNS/forwarder yang benar-benar dipakai.

## 4.3 Rekomendasi perbaikan

Ada dua kemungkinan kebijakan.

### Pilihan A – DNS eksternal tidak diperlukan

Jika seluruh klien menggunakan DNS internal dan R-HQ tidak perlu menerima balasan DNS dari internet, hapus izin UDP tersebut:

```cisco
configure terminal
ip access-list extended OUTSIDE-IN
 no permit udp any eq domain any
end
write memory
```

Lakukan hanya setelah memastikan tidak ada layanan DNS eksternal yang bergantung pada aturan itu.

### Pilihan B – DNS eksternal memang diperlukan

Jika R-HQ perlu menerima balasan DNS dari resolver eksternal, jangan membiarkan aturan terbuka untuk semua sumber dan tujuan.

Rancang izin berdasarkan:
- alamat IP resolver DNS yang benar-benar digunakan;
- alamat tujuan publik/NAT yang sesuai;
- port tujuan yang diperlukan oleh alur DNS dan implementasi NAT;
- urutan ACL agar izin yang lebih spesifik diproses sebelum deny umum.

**Jangan menyalin perintah pembatasan berdasarkan contoh alamat yang belum diverifikasi.** Catat dulu IP DNS eksternal dan alur NAT yang sebenarnya, lalu susun ACL yang sesuai dengan platform Packet Tracer yang digunakan.

## 4.4 Pengujian setelah perbaikan

1. Dari PC yang diizinkan, lakukan pengujian resolusi nama domain.
2. Pastikan DNS internal `10.101.0.66` tetap dapat diakses.
3. Jika menggunakan DNS eksternal, pastikan resolusi melalui resolver tersebut tetap berhasil.
4. Periksa counter ACL.
5. Pastikan trafik lain yang tidak diizinkan tetap ditolak.

Contoh pengujian dari PC:

```text
ipconfig /all
nslookup nama-domain-yang-digunakan
```

Jika `nslookup` tidak tersedia pada perangkat Packet Tracer yang digunakan, lakukan pengujian DNS melalui aplikasi/layanan yang tersedia dan periksa counter ACL.

## 4.5 Pertanyaan kelompok lain dan jawaban

**Q1. Apa arti `eq domain`?**  
A: `domain` adalah nama layanan untuk port 53, yang digunakan DNS.

**Q2. Apa perbedaan source port dan destination port?**  
A: Source port adalah port asal paket. Destination port adalah port tujuan paket. Keduanya tidak boleh tertukar ketika membaca ACL.

**Q3. Mengapa `permit udp any eq domain any` dianggap terlalu luas?**  
A: Karena alamat sumber dan tujuan tidak dibatasi. Paket UDP dari sumber mana pun dengan source port 53 dapat cocok dengan aturan tersebut.

**Q4. Apakah semua paket dari source port 53 pasti merupakan balasan DNS yang sah?**  
A: Tidak. Nomor port saja tidak membuktikan bahwa paket tersebut merupakan balasan dari permintaan yang benar-benar dibuat sebelumnya.

**Q5. Apakah baris tersebut harus selalu dihapus?**  
A: Tidak. Keputusan bergantung pada kebutuhan DNS eksternal. Jika diperlukan, izin harus dibuat lebih spesifik berdasarkan resolver dan alur trafik yang benar-benar digunakan.

**Q6. Mengapa tidak langsung mengganti dengan satu perintah ACL baru?**  
A: Karena alamat resolver dan alur NAT belum boleh diasumsikan. Aturan yang salah justru dapat memutus DNS yang masih dibutuhkan.

---

# 5. Temuan 4 – ACL KASIR-IN dan GUDANG-IN pada R-G4 tidak memiliki explicit deny/log

**Prioritas: Menengah**

## 5.1 Permasalahan

Pada R-G4, ACL `KASIR-IN` dan `GUDANG-IN` pada konfigurasi ekspor berakhir setelah aturan ICMP:

```cisco
ip access-list extended KASIR-IN
 permit udp any eq bootpc any eq bootps
 permit udp 10.101.11.0 0.0.0.15 host 10.101.0.66 eq domain
 permit tcp 10.101.11.0 0.0.0.15 host 10.101.0.66 eq domain
 permit tcp 10.101.11.0 0.0.0.15 host 10.101.0.67 eq 443
 permit tcp 10.101.11.0 0.0.0.15 10.101.0.0 0.0.0.63 established
 permit icmp 10.101.11.0 0.0.0.15 10.101.0.0 0.0.0.63 echo-reply
```

ACL `GUDANG-IN` juga berakhir tanpa baris explicit deny/log.

Pada ACL extended Cisco, terdapat **implicit deny** di akhir ACL. Jadi, paket yang tidak cocok dengan aturan permit tetap ditolak meskipun baris `deny ip any any` tidak ditulis.

Artinya:
- Tidak adanya explicit deny bukan berarti semua trafik otomatis diizinkan.
- Masalah utamanya adalah tidak ada baris penolakan eksplisit dan pencatatan log sesuai standar dokumentasi.
- Perilaku pencatatan log di Packet Tracer dapat terbatas; jangan mengklaim log sudah masuk ke server jika belum diuji.

## 5.2 Cara mengecek di Packet Tracer

Pada R-G4:

```cisco
enable
show access-lists
show running-config
```

Cari ACL:
- `KASIR-IN`
- `GUDANG-IN`

Periksa apakah masing-masing ACL memiliki baris penutup:

```cisco
deny ip any any log
```

Bandingkan dengan R-G1, R-G2, dan R-G3. Pada konfigurasi ekspor, ACL KASIR-IN/GUDANG-IN di gerai lain memiliki explicit deny, sedangkan R-G4 tidak.

## 5.3 Rekomendasi perbaikan

Jika kebijakan tim menetapkan explicit deny/log, tambahkan baris tersebut pada bagian paling akhir masing-masing ACL R-G4:

```cisco
enable
configure terminal
ip access-list extended KASIR-IN
 deny ip any any log
exit
ip access-list extended GUDANG-IN
 deny ip any any log
end
write memory
```

Pastikan baris deny diletakkan setelah semua aturan permit. Jika diletakkan lebih awal, trafik yang seharusnya diizinkan dapat langsung ditolak.

## 5.4 Pengujian setelah perbaikan

```cisco
show access-lists
```

Pastikan:
- `KASIR-IN` memiliki deny/log pada akhir ACL.
- `GUDANG-IN` memiliki deny/log pada akhir ACL.
- Trafik yang memang diizinkan tetap berjalan.
- Trafik yang tidak diizinkan tetap ditolak.
- Counter deny bertambah ketika ada paket yang cocok dengan aturan penolakan, jika counter didukung.

Uji layanan yang memang dibutuhkan:
- DHCP.
- DNS ke server internal.
- HTTPS POS untuk Kasir.
- HTTPS Inventaris untuk Gudang.
- Akses lain yang memang ditetapkan dalam matriks kebijakan.

Jangan menguji dengan mengubah kebijakan menjadi permit luas. Tujuannya membuktikan bahwa izin yang sah tetap berfungsi dan trafik lain ditolak.

## 5.5 Pertanyaan kelompok lain dan jawaban

**Q1. Apa yang dimaksud implicit deny?**  
A: Penolakan bawaan pada akhir ACL. Paket yang tidak cocok dengan aturan permit akan ditolak meskipun baris deny tidak ditulis secara eksplisit.

**Q2. Kalau sudah ada implicit deny, mengapa perlu explicit deny?**  
A: Agar kebijakan terlihat jelas pada konfigurasi, lebih mudah diaudit, dan dapat menyediakan counter/log jika fitur tersebut didukung.

**Q3. Apakah tidak adanya `deny ip any any log` membuat R-G4 terbuka?**  
A: Tidak otomatis. Implicit deny tetap berlaku. Temuannya adalah ketidakkonsistenan standar dan hilangnya pencatatan eksplisit.

**Q4. Mengapa baris deny harus berada paling akhir?**  
A: ACL diproses dari atas ke bawah. Jika deny umum ditempatkan sebelum permit yang dibutuhkan, paket akan ditolak sebelum mencapai aturan permit.

**Q5. Apa fungsi kata `log`?**  
A: Meminta perangkat mencatat kecocokan pada aturan tersebut jika platform mendukungnya. Kemampuan logging di Packet Tracer bisa berbeda dari perangkat nyata.

---

# 6. Temuan 5 – Standar deny/log ACL berbeda antar-gerai

**Prioritas: Menengah**

## 6.1 Permasalahan

Temuan ini berkaitan dengan konsistensi konfigurasi keamanan pada empat gerai.

Pada konfigurasi ekspor yang diperiksa:
- R-G1, R-G2, dan R-G3 memiliki explicit deny pada ACL KASIR-IN dan GUDANG-IN.
- R-G4 tidak menampilkan explicit deny/log pada akhir kedua ACL tersebut.
- Dengan demikian, standar penulisan dan pencatatan penolakan belum seragam.

Perlu dibedakan: ACL yang berbeda tidak selalu salah. Perbedaan dapat dibenarkan jika kebutuhan jaringan berbeda. Namun, untuk empat gerai yang memiliki pola layanan dan segmentasi sama, standar ACL sebaiknya konsisten kecuali ada alasan desain yang terdokumentasi.

## 6.2 Cara mengecek di Packet Tracer

Lakukan pada R-G1, R-G2, R-G3, dan R-G4:

```cisco
show access-lists
show running-config
```

Bandingkan ACL:
- `KASIR-IN`
- `GUDANG-IN`
- `WIFI-IN`

Gunakan tabel pembanding:

| Pemeriksaan | R-G1 | R-G2 | R-G3 | R-G4 |
|---|---|---|---|---|
| KASIR-IN memiliki explicit deny | Periksa | Periksa | Periksa | Periksa |
| GUDANG-IN memiliki explicit deny | Periksa | Periksa | Periksa | Periksa |
| Urutan permit sebelum deny | Periksa | Periksa | Periksa | Periksa |
| Aturan DHCP/DNS sesuai subnet gerai | Periksa | Periksa | Periksa | Periksa |
| Aturan HTTPS sesuai server layanan | Periksa | Periksa | Periksa | Periksa |
| ACL terpasang pada subinterface yang tepat | Periksa | Periksa | Periksa | Periksa |

Jangan hanya membandingkan nomor baris. Bandingkan isi aturan dan alamat subnetnya karena setiap gerai menggunakan subnet berbeda.

## 6.3 Rekomendasi perbaikan

Buat satu standar ACL untuk semua gerai:

1. Izin DHCP sesuai kebutuhan klien.
2. Izin DNS menuju server DNS internal.
3. Izin HTTPS menuju server layanan yang sesuai.
4. Izin trafik balasan yang memang diperlukan sesuai rancangan.
5. Explicit deny/log pada akhir ACL jika kebijakan tim mengharuskannya.

Contoh pola umum:

```cisco
ip access-list extended KASIR-IN
 ! permit DHCP sesuai subnet gerai
 ! permit DNS ke server DNS internal
 ! permit HTTPS ke server POS
 ! permit trafik balasan yang dibutuhkan
 deny ip any any log
```

```cisco
ip access-list extended GUDANG-IN
 ! permit DHCP sesuai subnet gerai
 ! permit DNS ke server DNS internal
 ! permit HTTPS ke server Inventaris
 ! permit trafik balasan yang dibutuhkan
 deny ip any any log
```

Komentar di atas adalah pola penjelasan, bukan konfigurasi siap tempel. Isi alamat jaringan dan server harus disesuaikan dengan subnet gerai masing-masing.

**Penting:** jangan menyalin ACL G1 mentah-mentah ke G2, G3, dan G4. Ganti alamat subnet sumber sesuai gerai:
- G1: jaringan `10.101.8.x`
- G2: jaringan `10.101.9.x`
- G3: jaringan `10.101.10.x`
- G4: jaringan `10.101.11.x`

Pastikan juga layanan yang diizinkan sama dengan matriks kontrol akses.

## 6.4 Pengujian setelah perbaikan

Untuk setiap gerai:
1. Periksa ACL dengan `show access-lists`.
2. Pastikan ACL dipasang inbound pada subinterface VLAN sumber yang benar.
3. Uji DHCP dan DNS.
4. Uji akses HTTPS ke server yang memang diizinkan.
5. Uji bahwa akses ke jaringan internal lain yang dilarang tetap gagal.
6. Bandingkan hasil antargerai.

Catat hasil dalam matriks uji. Jangan menyatakan seluruh gerai berhasil hanya karena satu gerai berhasil.

## 6.5 Pertanyaan kelompok lain dan jawaban

**Q1. Mengapa standar ACL harus konsisten?**  
A: Agar kebijakan keamanan mudah dipahami, diuji, dipelihara, dan dibandingkan antar-gerai.

**Q2. Apakah ACL semua gerai harus sama persis?**  
A: Struktur dan kebijakannya dapat sama, tetapi alamat subnet sumber dan gateway harus menyesuaikan masing-masing gerai.

**Q3. Apa risiko jika satu gerai memiliki aturan berbeda tanpa dokumentasi?**  
A: Perilaku akses dapat berbeda, audit menjadi sulit, dan kesalahan konfigurasi lebih mudah terlewat.

**Q4. Apakah explicit deny/log wajib ada pada semua ACL?**  
A: Ikuti kebijakan dan standar yang ditetapkan tim. Dalam proyek ini, As-Built menyebut penolakan eksplisit/log pada KASIR-IN dan GUDANG-IN, sehingga konfigurasi sebaiknya mengikuti standar tersebut.

**Q5. Bagaimana memastikan ACL tidak salah menolak layanan?**  
A: Uji setiap layanan yang diizinkan, lalu uji trafik yang seharusnya ditolak. Periksa counter ACL untuk melihat aturan yang cocok.

---

# 7. Urutan pelaksanaan pemeriksaan dan perbaikan

Gunakan urutan berikut agar pemeriksaan tidak mengganggu layanan yang masih berjalan.

| Urutan | Kegiatan | Perangkat |
|---|---|---|
| 1 | Simpan salinan file PKT sebelum perubahan | Seluruh proyek |
| 2 | Periksa trunk dan daftar VLAN yang diizinkan | SW-HQ, SW-G1–G4 |
| 3 | Periksa port kosong dan pastikan tidak digunakan | SW-HQ, SW-G1 |
| 4 | Periksa ACL OUTSIDE-IN dan kebutuhan DNS | R-HQ |
| 5 | Periksa ACL KASIR-IN/GUDANG-IN | R-G1–R-G4 |
| 6 | Samakan standar ACL berdasarkan kebijakan | R-G1–R-G4 |
| 7 | Uji layanan yang diizinkan dan ditolak | Seluruh gerai dan HQ |
| 8 | Simpan konfigurasi dan perbarui As-Built/matriks uji | Seluruh proyek |

## 7.1 Bukti yang sebaiknya disiapkan

Ambil tangkapan layar atau salin output berikut:

| Temuan | Bukti sebelum | Bukti sesudah |
|---|---|---|
| Trunk | `show interfaces trunk` | Daftar allowed VLAN sudah sesuai |
| Port kosong | `show interfaces status`, `show vlan brief` | Port kosong VLAN 999 dan disabled |
| DNS OUTSIDE-IN | `show access-lists OUTSIDE-IN` | Aturan DNS sudah sesuai kebijakan dan uji DNS berhasil |
| ACL R-G4 | `show access-lists` | Explicit deny/log tampil di akhir ACL |
| Konsistensi gerai | `show access-lists` dari G1–G4 | Struktur dan kebijakan ACL konsisten |

## 7.2 Format pencatatan hasil pemeriksaan

Salin format ini untuk setiap temuan:

```text
NAMA TEMUAN:
PERANGKAT:
PORT / ACL:
KONDISI SEBELUM:
PERINTAH PEMERIKSAAN:
HASIL PEMERIKSAAN:
STATUS: TERBUKTI / TIDAK TERBUKTI / PERLU VALIDASI
TINDAKAN:
HASIL SETELAH PERBAIKAN:
BUKTI:
PETUGAS PEMERIKSA:
```

---

# 8. Catatan penting untuk kelompok pemeriksa

1. Pemeriksaan harus dilakukan pada file PKT yang benar-benar akan diuji, bukan hanya berdasarkan konfigurasi lama.
2. Simpan salinan file sebelum melakukan perubahan.
3. Jangan shutdown port sebelum memastikan port tersebut tidak dipakai.
4. Jangan menghapus izin DNS sebelum memastikan alur DNS yang digunakan.
5. Jangan menyalin ACL satu gerai ke gerai lain tanpa mengganti subnet sumber.
6. Jangan menganggap implicit deny sebagai izin terbuka. Implicit deny tetap menolak paket yang tidak cocok dengan permit.
7. Setelah perubahan, uji layanan yang diizinkan dan yang dilarang.
8. Perbarui dokumen As-Built agar menggambarkan konfigurasi akhir yang benar-benar ada di PKT.

**Kesimpulan:** fokus perbaikan adalah pembatasan VLAN pada trunk, pengamanan port kosong, peninjauan izin DNS dari sisi WAN, dan konsistensi ACL antar-gerai. Tujuannya bukan sekadar membuat konfigurasi terlihat rapi, tetapi memastikan kebijakan jaringan dapat dibuktikan melalui pemeriksaan dan pengujian.

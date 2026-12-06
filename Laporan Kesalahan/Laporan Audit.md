# LAPORAN AUDIT KESALAHAN KONFIGURASI DAN PKT

**Proyek:** DMJK Tugas Besar Tim 01 – Skenario D (Jaringan Ritel Multi-Cabang)  
**Berkas yang diperiksa:** `proyek-tim-01.pkt`, `konfigurasi-tim-01.txt`, `verifikasi-tim-01.txt`, `uji-matriks-tim-01.md`, `failover-tim-01.txt`, dan `asbuilt-tim-01.docx`  
**Tujuan:** Mengidentifikasi kesalahan yang sudah ada, memvalidasi apakah benar bermasalah, dan memberikan langkah perbaikan. Audit ini **tidak menanam atau menyuntikkan kesalahan** ke jaringan.

---

## 1. Ruang Lingkup dan Cara Membaca Temuan

Pemeriksaan dilakukan dengan membandingkan konfigurasi hasil ekspor perangkat dengan rancangan dan dokumen As-Built. Berkas `.pkt` merupakan berkas biner Packet Tracer, sehingga audit ini tidak mengklaim telah menjalankan simulasi interaktif di Packet Tracer. Karena itu:

- **Terlihat pada konfigurasi:** baris konfigurasi yang tidak sesuai dapat ditunjukkan secara langsung dari `konfigurasi-tim-01.txt`.
- **Perlu validasi langsung di PKT:** kondisi port, kabel, status interface, dan hasil layanan harus diperiksa melalui Packet Tracer/CLI.
- **Ketidaksesuaian dokumentasi:** konfigurasi tidak selalu harus diubah; bisa jadi dokumennya yang perlu diperbaiki.

### Temuan yang tidak diulang

Nomor 1 pada audit sebelumnya, yaitu pemetaan port AP-G1 pada SW-G1, tidak dimasukkan sebagai pekerjaan perbaikan karena dinyatakan sudah diperbaiki. Akan tetapi, konfigurasi ekspor dalam ZIP yang diperiksa masih menampilkan `Fa0/3` VLAN 230 dan `Fa0/4` VLAN 299, sedangkan tabel As-Built menyebut AP-G1 terhubung ke `Fa0/4` VLAN 230. Ekspor konfigurasi perlu diperbarui agar bukti audit sesuai dengan kondisi PKT terbaru.

---

# BAGIAN A — TEMUAN KONFIGURASI YANG PERLU DIPERBAIKI

## Masalah 1 — Trunk switch belum membatasi VLAN yang diizinkan

**Perangkat:** SW-HQ, SW-G1, SW-G2, SW-G3  
**Kategori:** Konfigurasi Layer 2 / pembatasan VLAN  
**Status awal:** Terlihat pada konfigurasi ekspor; validasi kondisi operasional tetap dilakukan di PKT.

### Permasalahan

Dokumen As-Built bagian 4.2 menyatakan trunk hanya membawa VLAN yang diperlukan:

- SW-HQ: VLAN 110, 120, 199.
- SW-G1 sampai SW-G4: VLAN 210, 220, 230, 299.

Namun konfigurasi ekspor menunjukkan:

- SW-HQ `GigabitEthernet0/1`: hanya `switchport mode trunk`, belum ada `switchport trunk allowed vlan`.
- SW-G1 `GigabitEthernet0/1`: hanya `switchport mode trunk`.
- SW-G2 `GigabitEthernet0/1`: hanya `switchport mode trunk`.
- SW-G3 `GigabitEthernet0/1`: hanya `switchport mode trunk`.
- SW-G4 sudah memiliki `switchport trunk allowed vlan 210,220,230,299`.

Pada switch Cisco, jika daftar VLAN trunk tidak dibatasi, trunk secara default dapat membawa semua VLAN yang aktif/diizinkan pada switch. Jadi, konfigurasi SW-HQ dan SW-G1–G3 belum menerapkan pembatasan sesuai rancangan.

### Bagaimana memastikan benar bermasalah?

Jalankan pada masing-masing switch:

```text
show interfaces trunk
show interfaces GigabitEthernet0/1 switchport
show vlan brief
```

**Hasil yang diharapkan:**

| Switch | VLAN yang diizinkan pada trunk |
|---|---|
| SW-HQ | 110,120,199 |
| SW-G1 | 210,220,230,299 |
| SW-G2 | 210,220,230,299 |
| SW-G3 | 210,220,230,299 |
| SW-G4 | 210,220,230,299 |

Jika kolom *Vlans allowed on trunk* pada SW-HQ atau SW-G1–G3 masih menunjukkan seluruh VLAN, temuan ini terkonfirmasi.

### Rekomendasi perbaikan

Lakukan hanya setelah memastikan port `Gi0/1` memang trunk menuju router dan VLAN yang disebutkan benar-benar digunakan.

**SW-HQ:**

```text
enable
configure terminal
interface GigabitEthernet0/1
 switchport mode trunk
 switchport trunk allowed vlan 110,120,199
end
write memory
```

**SW-G1, SW-G2, dan SW-G3:**

```text
enable
configure terminal
interface GigabitEthernet0/1
 switchport mode trunk
 switchport trunk allowed vlan 210,220,230,299
end
write memory
```

SW-G4 tidak perlu diubah untuk bagian ini karena daftar VLAN trunk sudah tercantum pada konfigurasi ekspor.

### Pengujian setelah perbaikan

1. Jalankan `show interfaces trunk`.
2. Pastikan daftar VLAN allowed sesuai tabel.
3. Pastikan VLAN tetap aktif dan terdaftar dengan `show vlan brief`.
4. Uji DHCP, gateway, DNS, dan layanan yang memang diperlukan pada setiap VLAN.
5. Pastikan tidak ada VLAN yang dibutuhkan tetapi tidak sengaja terhapus dari daftar trunk.

### Pertanyaan dan jawaban

**T: Apa fungsi `switchport trunk allowed vlan`?**  
J: Membatasi VLAN mana yang boleh melewati sebuah trunk. Ini mengurangi penyebaran VLAN yang tidak diperlukan.

**T: Apakah trunk tanpa perintah tersebut otomatis mati?**  
J: Tidak. Trunk dapat tetap berjalan, tetapi secara default tidak dibatasi hanya ke VLAN yang dibutuhkan.

**T: Mengapa SW-G4 tidak perlu diperbaiki pada bagian ini?**  
J: Karena konfigurasi ekspornya sudah mencantumkan VLAN 210,220,230,299 sebagai VLAN yang diizinkan.

**T: Apakah setelah membatasi VLAN, semua koneksi pasti berhasil?**  
J: Tidak otomatis. VLAN yang diperlukan harus benar-benar ada dan diizinkan pada trunk. Karena itu, layanan setiap VLAN harus diuji kembali.

---

## Masalah 2 — Port yang tidak digunakan di SW-HQ belum dipindahkan ke VLAN 999 dan belum shutdown

**Perangkat:** SW-HQ  
**Kategori:** Hardening switch / keamanan Layer 2  
**Status awal:** Terlihat pada konfigurasi ekspor dan bertentangan dengan As-Built.

### Permasalahan

As-Built bagian 6.3 menyatakan port yang tidak digunakan pada SW-HQ, yaitu `Fa0/6–Fa0/24` dan `Gi0/2`, harus dipindahkan ke VLAN 999 dan dimatikan.

Namun konfigurasi ekspor hanya menampilkan interface kosong:

```text
interface FastEthernet0/6
!
interface FastEthernet0/7
!
...
interface FastEthernet0/24
!
interface GigabitEthernet0/2
!
```

Tidak terlihat perintah `switchport access vlan 999` maupun `shutdown` pada port-port tersebut. Dengan demikian, konfigurasi ekspor belum memenuhi standar yang ditulis dalam As-Built.

### Bagaimana memastikan benar bermasalah?

Pada SW-HQ jalankan:

```text
show interfaces status
show vlan brief
show running-config
```

**Hasil yang diharapkan:**

- `Fa0/6–Fa0/24` berada di VLAN 999 dan berstatus disabled.
- `Gi0/2` berada di VLAN 999 dan berstatus disabled.
- Port yang sedang dipakai untuk perangkat aktif tidak ikut dimatikan.

### Rekomendasi perbaikan

Sebelum menjalankan perintah, pastikan port tersebut benar-benar tidak terhubung ke perangkat yang masih dibutuhkan.

```text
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

Jika VLAN 999 belum tersedia, buat terlebih dahulu:

```text
configure terminal
vlan 999
 name UNUSED-PORTS
end
```

### Pengujian setelah perbaikan

```text
show vlan brief
show interfaces status
show running-config
```

Pastikan semua port yang dimaksud berada di VLAN 999 dan berstatus `disabled`.

### Pertanyaan dan jawaban

**T: Mengapa port kosong perlu di-shutdown?**  
J: Agar perangkat yang tidak direncanakan tidak dapat langsung menggunakan port tersebut untuk masuk ke jaringan.

**T: Mengapa dipindahkan ke VLAN 999?**  
J: VLAN 999 dipakai sebagai VLAN khusus port tidak terpakai, sehingga port kosong tidak dibiarkan berada di VLAN pengguna/default.

**T: Bolehkah semua port switch langsung di-shutdown?**  
J: Tidak. Port trunk dan port yang terhubung ke perangkat aktif harus tetap berfungsi. Identifikasi port terlebih dahulu.

---

## Masalah 3 — Port yang tidak digunakan di SW-G1 belum diamankan

**Perangkat:** SW-G1  
**Kategori:** Hardening switch / keamanan Layer 2  
**Status awal:** Terlihat pada konfigurasi ekspor dan bertentangan dengan As-Built.

### Permasalahan

As-Built bagian 6.3 menyatakan port tidak terpakai pada SW-G1 sampai SW-G4, yaitu `Fa0/5–Fa0/24` dan `Gi0/2`, harus berada di VLAN 999 dan shutdown.

Pada konfigurasi ekspor SW-G1, interface berikut masih kosong:

```text
interface FastEthernet0/5
!
interface FastEthernet0/6
!
...
interface FastEthernet0/24
!
interface GigabitEthernet0/2
!
```

Berbeda dengan SW-G2, SW-G3, dan SW-G4 yang konfigurasi ekspornya sudah menunjukkan VLAN 999 dan `shutdown` pada port-port tidak terpakai.

### Bagaimana memastikan benar bermasalah?

Pada SW-G1 jalankan:

```text
show interfaces status
show vlan brief
show running-config
```

Pastikan `Fa0/5–Fa0/24` dan `Gi0/2` benar-benar tidak digunakan. Jangan menyimpulkan hanya dari nomor port; periksa kabel dan perangkat yang terhubung.

### Rekomendasi perbaikan

Jika seluruh port tersebut memang tidak digunakan:

```text
enable
configure terminal
vlan 999
 name UNUSED-PORTS
exit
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

### Pengujian setelah perbaikan

```text
show vlan brief
show interfaces status
```

Bandingkan dengan SW-G2, SW-G3, dan SW-G4 sebagai contoh konfigurasi yang sudah menerapkan VLAN 999 dan shutdown.

### Pertanyaan dan jawaban

**T: Mengapa masalah ini hanya dicatat pada SW-G1, bukan SW-G2–SW-G4?**  
J: Karena konfigurasi ekspor SW-G2–SW-G4 sudah memperlihatkan port tidak terpakai dipindahkan ke VLAN 999 dan dimatikan, sedangkan SW-G1 belum.

**T: Apa risiko jika port kosong tetap aktif?**  
J: Perangkat yang tidak berwenang dapat tersambung secara fisik dan berpotensi memperoleh akses ke jaringan sesuai konfigurasi port tersebut.

**T: Apakah port yang terhubung ke AP termasuk port kosong?**  
J: Tidak. Port AP merupakan port aktif dan tidak boleh dimatikan.

---

## Masalah 4 — ACL OUTSIDE-IN mengizinkan UDP dengan source port DNS secara terlalu luas

**Perangkat:** R-HQ  
**Interface:** GigabitEthernet0/1 (interface publik)  
**Kategori:** Keamanan ACL / pembatasan trafik dari luar  
**Status awal:** Terlihat pada konfigurasi; perlu dikonfirmasi terhadap kebutuhan DNS dan pengujian aktual.

### Permasalahan

ACL `OUTSIDE-IN` pada R-HQ berisi:

```text
ip access-list extended OUTSIDE-IN
 deny ip 10.0.0.0 0.255.255.255 any
 permit icmp host 203.0.115.1 host 203.0.115.2 echo
 permit tcp any any established
 permit udp any eq domain any
 permit icmp any any echo-reply
 deny ip any any
```

Baris berikut perlu ditinjau:

```text
permit udp any eq domain any
```

Baris tersebut mengizinkan paket UDP dari alamat mana pun selama source port-nya 53, menuju tujuan mana pun. Ini lebih luas daripada izin DNS yang dibatasi ke server/tujuan tertentu. Source port 53 saja tidak membuktikan bahwa paket tersebut merupakan balasan DNS yang sah.

Dokumen As-Built bagian 6.2 menyatakan trafik internet luar dibatasi selain balasan. Aturan UDP ini perlu dipastikan memang diperlukan dan cakupannya sesuai kebijakan.

### Bagaimana memastikan benar bermasalah?

Periksa ACL dan interface:

```text
show access-lists OUTSIDE-IN
show ip interface GigabitEthernet0/1
show running-config
```

Kemudian uji layanan yang memang harus berjalan dari jaringan internal ke DNS eksternal (jika ada). Catat apakah ada kebutuhan DNS eksternal yang benar-benar melewati interface publik tersebut.

**Catatan:** Pada rancangan ini klien menggunakan DNS internal `10.101.0.66`. Jangan menghapus izin UDP DNS sebelum memastikan tidak ada layanan yang bergantung pada balasan DNS dari luar.

### Rekomendasi perbaikan

Jika tidak ada kebutuhan DNS eksternal masuk melalui interface publik, baris tersebut dapat dihapus:

```text
enable
configure terminal
ip access-list extended OUTSIDE-IN
 no permit udp any eq domain any
end
write memory
```

Jika memang diperlukan, jangan membiarkannya terbuka luas. Susun aturan yang lebih spesifik berdasarkan alamat server DNS yang benar-benar digunakan, arah trafik, dan tujuan yang sah. Jangan menebak alamat DNS atau menambah aturan tanpa menguji kebutuhan sebenarnya.

### Pengujian setelah perbaikan

1. Uji resolusi nama yang digunakan oleh klien.
2. Periksa `show access-lists OUTSIDE-IN` untuk melihat counter.
3. Pastikan koneksi internal yang diizinkan tetap berjalan.
4. Pastikan trafik masuk yang tidak diizinkan tetap ditolak.

### Pertanyaan dan jawaban

**T: Apakah source port 53 menjamin paket itu balasan DNS yang sah?**  
J: Tidak. Source port dapat dipalsukan. ACL stateless hanya mencocokkan karakteristik paket, bukan memverifikasi sesi seperti firewall stateful.

**T: Apakah baris tersebut pasti menyebabkan jaringan gagal?**  
J: Tidak. Masalah utamanya adalah cakupan izin yang terlalu luas terhadap kebijakan keamanan. Dampak fungsional perlu diuji berdasarkan layanan DNS yang digunakan.

**T: Mengapa tidak langsung menghapusnya?**  
J: Karena penghapusan aturan yang masih dibutuhkan dapat mengganggu DNS eksternal. Pastikan dulu jalur dan kebutuhan DNS aktual.

---

# BAGIAN B — TEMUAN ACL DAN KETIDAKSESUAIAN IMPLEMENTASI

## Masalah 5 — ACL pada R-G4 tidak memiliki explicit deny di akhir

**Perangkat:** R-G4  
**ACL:** KASIR-IN dan GUDANG-IN  
**Kategori:** Konsistensi ACL / pencatatan penolakan  
**Status awal:** Terlihat pada konfigurasi ekspor; bukan bypass keamanan.

### Permasalahan

Pada R-G4, ACL `KASIR-IN` dan `GUDANG-IN` berakhir setelah baris ICMP `echo-reply`. Tidak terlihat baris penutup seperti:

```text
deny ip any any log
```

Sementara As-Built bagian 6.1 menyatakan penolakan KASIR-IN/GUDANG-IN berasal dari `deny ip any any log` pada baris 60. Konfigurasi G1–G3 juga memiliki `deny ip any any`, tetapi tidak memakai kata kunci `log`.

Perlu dipahami: Cisco memiliki **implicit deny** di akhir ACL. Jadi, paket yang tidak cocok dengan aturan permit tetap ditolak meskipun baris `deny ip any any` tidak ditulis. Ketiadaan explicit deny bukan berarti semua trafik otomatis lolos. Masalah yang terbukti adalah ketidaksesuaian dengan dokumen dan tidak adanya pencatatan log eksplisit pada ACL R-G4.

### Bagaimana memastikan benar bermasalah?

Pada R-G4:

```text
show access-lists
show running-config
```

Periksa bagian akhir `KASIR-IN` dan `GUDANG-IN`. Jika tidak ada explicit deny, temuan dokumentasi/monitoring terkonfirmasi.

### Rekomendasi perbaikan

Jika standar tim memang mengharuskan explicit deny dengan log, tambahkan setelah seluruh permit:

```text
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

Perlu dicatat bahwa dukungan dan tampilan logging di Packet Tracer dapat terbatas. Jangan mengklaim log berhasil terkirim ke Syslog sebelum membuktikannya.

### Pengujian setelah perbaikan

1. Jalankan `show access-lists`.
2. Uji satu trafik yang memang harus ditolak oleh kebijakan.
3. Periksa counter ACL dan, jika didukung, pesan log.
4. Pastikan trafik DHCP, DNS, HTTPS POS/Inventaris yang diizinkan tetap berjalan sesuai kebijakan.

### Pertanyaan dan jawaban

**T: Apakah ACL tanpa `deny ip any any` berarti semua trafik diizinkan?**  
J: Tidak. Ada implicit deny di akhir ACL. Trafik yang tidak cocok dengan permit tetap ditolak.

**T: Apa keuntungan explicit deny?**  
J: Konfigurasi menjadi lebih mudah dibaca, didokumentasikan, dan dihitung. Kata kunci `log` dapat membantu pencatatan penolakan jika fitur tersebut didukung.

**T: Apakah ini kerentanan yang membuat R-G4 terbuka?**  
J: Tidak berdasarkan konfigurasi yang diperiksa. Implicit deny tetap berlaku. Temuannya adalah konsistensi konfigurasi dan logging.

---

## Masalah 6 — Kebijakan deny ACL tidak konsisten antara dokumen dan konfigurasi G1–G4

**Perangkat:** R-G1, R-G2, R-G3, R-G4  
**Kategori:** Konsistensi implementasi dan dokumentasi  
**Status awal:** Terlihat pada konfigurasi ekspor.

### Permasalahan

As-Built menyebut KASIR-IN/GUDANG-IN menggunakan `deny ip any any log` pada baris 60. Namun konfigurasi ekspor menunjukkan:

- R-G1, R-G2, R-G3: `deny ip any any` tanpa `log`.
- R-G4: tidak ada explicit deny di akhir dua ACL tersebut.

Secara fungsi penyaringan, implicit deny tetap menolak paket yang tidak cocok. Akan tetapi, implementasi tidak sama dengan standar yang ditulis dalam As-Built.

### Bagaimana memastikan benar bermasalah?

Pada setiap router gerai:

```text
show access-lists KASIR-IN
show access-lists GUDANG-IN
```

Bandingkan baris terakhir kedua ACL dengan standar yang dipilih tim.

### Rekomendasi perbaikan

Pilih satu standar dan terapkan secara konsisten:

- Jika tim hanya membutuhkan pemblokiran, explicit `deny ip any any` sudah menunjukkan kebijakan dengan jelas.
- Jika tim membutuhkan pencatatan, gunakan `deny ip any any log` jika didukung Packet Tracer.

Setelah dipilih, samakan konfigurasi seluruh R-G1 sampai R-G4 dan revisi As-Built agar nomor baris ACL sesuai kondisi aktual.

### Pertanyaan dan jawaban

**T: Apakah semua gerai wajib memiliki ACL identik?**  
J: Struktur kebijakannya sebaiknya konsisten, tetapi alamat sumber dan tujuan harus disesuaikan dengan subnet masing-masing gerai.

**T: Apakah nomor baris ACL harus ditulis manual?**  
J: Tidak. Nomor baris pada dokumen harus mengikuti urutan ACE yang benar-benar ada pada konfigurasi. Jangan menulis nomor baris yang tidak sesuai.

---

# BAGIAN C — KETIDAKSESUAIAN DOKUMENTASI YANG TIDAK BOLEH SALAH DIPERBAIKI

## Masalah 7 — Deskripsi interface NAT pada As-Built salah, konfigurasi R-HQ justru konsisten

**Perangkat:** R-HQ  
**Kategori:** Kesalahan dokumentasi, bukan kesalahan konfigurasi yang terbukti.

### Permasalahan

Konfigurasi aktual menunjukkan:

- `GigabitEthernet0/1` memakai IP publik `203.0.115.2` dan `ip nat outside`.
- `GigabitEthernet0/2` memakai IP internal `10.101.255.1` dan `ip nat inside`.
- `GigabitEthernet0/0.110` juga memakai `ip nat inside`.
- Perintah PAT menggunakan `interface GigabitEthernet0/1 overload`.

Namun As-Built bagian 5.3 menyebut G0/0 sebagai interface outside, lalu menuliskan perintah overload memakai G0/1. Deskripsi tersebut tidak konsisten.

### Bagaimana memastikan benar bermasalah?

Pada R-HQ:

```text
show running-config
show ip nat statistics
show ip nat translations
show ip interface brief
```

Pastikan interface publik yang benar adalah G0/1 dan interface inside yang digunakan sesuai konfigurasi.

### Rekomendasi perbaikan

**Jangan mengubah konfigurasi NAT yang sudah konsisten hanya untuk menyesuaikan dokumen yang salah.** Revisi As-Built bagian 5.3 menjadi:

- Outside: `GigabitEthernet0/1`.
- Inside: `GigabitEthernet0/0.110` dan `GigabitEthernet0/2`.
- PAT: `ip nat inside source list NAT-ALLOW interface GigabitEthernet0/1 overload`.

### Pertanyaan dan jawaban

**T: Apakah NAT harus diperbaiki di router?**  
J: Tidak berdasarkan konfigurasi yang diperiksa. Yang perlu diperbaiki adalah penjelasan As-Built.

**T: Bagaimana membuktikan PAT bekerja?**  
J: Hasilkan trafik dari subnet yang diizinkan, lalu periksa `show ip nat translations` dan `show ip nat statistics`.

---

## Masalah 8 — Tabel rute Null0 pada As-Built tidak konsisten dengan konfigurasi R-WAN

**Perangkat:** R-WAN  
**Kategori:** Kesalahan dokumentasi.

### Permasalahan

Konfigurasi R-WAN menunjukkan:

```text
ip route 10.101.8.0 255.255.248.0 Null0
```

Artinya rute Null0 adalah `10.101.8.0/21`. Namun tabel rute As-Built menuliskan `10.101.12.0/22` untuk cadangan G5–G8, sementara bagian lain menjelaskan Null0 `10.101.8.0/21`.

Kedua informasi tersebut tidak sama. Prefix `/21` mencakup rentang 10.101.8.0 sampai 10.101.15.255, sedangkan `10.101.12.0/22` hanya mencakup rentang 10.101.12.0 sampai 10.101.15.255.

### Bagaimana memastikan benar bermasalah?

Pada R-WAN:

```text
show running-config | include ip route
show ip route
```

Pastikan rute Null0 yang aktif adalah `10.101.8.0/21` sesuai konfigurasi ekspor.

### Rekomendasi perbaikan

Jika rancangan final memang menggunakan Null0 `/21`, perbaiki tabel As-Built agar mencantumkan `10.101.8.0/21 Null0`. Jangan mengubah konfigurasi menjadi `/22` hanya karena satu tabel dokumentasi menuliskan prefix tersebut.

### Pertanyaan dan jawaban

**T: Mengapa R-WAN menggunakan Null0?**  
J: Untuk membuang paket menuju bagian blok ringkasan yang tidak memiliki rute spesifik aktif, sehingga paket tidak berputar antara router.

**T: Apakah rute Null0 `/21` menggantikan rute spesifik setiap gerai?**  
J: Tidak. Rute `/24` yang lebih spesifik akan dipilih ketika tersedia. Null0 `/21` menjadi rute ringkasan penangkap untuk alamat yang tidak memiliki rute spesifik.

---

## Masalah 9 — Tabel As-Built menyatakan R-ISP tidak memiliki rute internal, padahal konfigurasi memilikinya

**Perangkat:** R-ISP  
**Kategori:** Kesalahan dokumentasi.

### Permasalahan

Konfigurasi R-ISP menunjukkan:

```text
ip route 10.101.0.0 255.255.0.0 203.0.115.2
```

Namun tabel routing As-Built menuliskan R-ISP tidak memiliki rute ke `10.101.0.0/16`. Pernyataan tabel tidak sesuai dengan konfigurasi.

### Bagaimana memastikan benar bermasalah?

Pada R-ISP:

```text
show running-config | include ip route
show ip route
```

Jika rute `10.101.0.0/16 via 203.0.115.2` muncul, maka dokumen yang salah.

### Rekomendasi perbaikan

Perbaiki tabel As-Built. Jelaskan bahwa R-ISP memiliki rute balik menuju blok internal melalui alamat publik R-HQ `203.0.115.2`, sedangkan jaringan internal tetap menggunakan PAT pada R-HQ.

### Pertanyaan dan jawaban

**T: Mengapa R-ISP perlu rute balik ke jaringan internal?**  
J: Agar paket balasan yang ditujukan ke jaringan internal dapat dikirim kembali ke R-HQ. R-HQ kemudian menangani translasi NAT sesuai tabel translasi.

**T: Apakah adanya rute ini berarti seluruh jaringan internal terbuka dari internet?**  
J: Tidak. Rute menentukan jalur Layer 3, sedangkan ACL dan NAT tetap menentukan trafik yang diizinkan.

---

# BAGIAN D — HAL YANG SUDAH DIPERIKSA TETAPI TIDAK BOLEH LANGSUNG DIANGGAP ERROR

## 1. Ping dari Kasir ke gateway

Konfigurasi `KASIR-IN` tidak memiliki izin ICMP `echo` dari subnet Kasir ke gateway. Namun matriks pengujian As-Built secara eksplisit menuliskan akses Kasir ke gateway sebagai **ditolak**. Jadi, kegagalan ping Kasir ke gateway tidak otomatis merupakan kesalahan konfigurasi. Jangan menambahkan izin ping sebelum kebijakan tim diubah.

## 2. Tidak adanya explicit deny pada R-G4

Implicit deny tetap berlaku. Ini masalah konsistensi dan logging, bukan bukti bahwa trafik yang tidak diizinkan lolos.

## 3. Tidak adanya redundansi WAN

As-Built menyatakan skenario D tidak menerapkan jalur cadangan dan R-WAN/link serial menjadi titik tunggal kegagalan. Ini merupakan batasan rancangan yang sudah dinyatakan, bukan kesalahan konfigurasi jika sesuai kebutuhan skenario.

## 4. `no ip cef` pada beberapa router

Baris ini terlihat pada konfigurasi beberapa router, tetapi dari bukti yang diperiksa belum cukup untuk menyimpulkan sebagai penyebab kegagalan layanan. Jangan mengubahnya tanpa kebutuhan dan pengujian yang jelas.

---

# BAGIAN E — URUTAN PEMERIKSAAN LANGSUNG DI PACKET TRACER

Lakukan berurutan. Simpan salinan file PKT sebelum mengubah konfigurasi.

| Urutan | Perangkat | Pemeriksaan | Kriteria lulus |
|---:|---|---|---|
| 1 | SW-HQ | `show interfaces trunk` | Trunk hanya mengizinkan VLAN 110,120,199 |
| 2 | SW-G1 | `show interfaces trunk` | Trunk hanya mengizinkan VLAN 210,220,230,299 |
| 3 | SW-G2 | `show interfaces trunk` | Trunk hanya mengizinkan VLAN 210,220,230,299 |
| 4 | SW-G3 | `show interfaces trunk` | Trunk hanya mengizinkan VLAN 210,220,230,299 |
| 5 | SW-G4 | `show interfaces trunk` | Trunk hanya mengizinkan VLAN 210,220,230,299 |
| 6 | SW-HQ | `show interfaces status` dan `show vlan brief` | Fa0/6–24 dan Gi0/2 VLAN 999, disabled |
| 7 | SW-G1 | `show interfaces status` dan `show vlan brief` | Fa0/5–24 dan Gi0/2 VLAN 999, disabled |
| 8 | R-HQ | `show access-lists OUTSIDE-IN` | Aturan UDP DNS sesuai kebutuhan yang sudah dikonfirmasi |
| 9 | R-G4 | `show access-lists` | ACL sesuai standar deny/log yang dipilih tim |
| 10 | R-HQ | `show ip nat statistics` dan `show ip nat translations` | PAT muncul saat klien yang diizinkan mengakses internet simulasi |
| 11 | R-WAN | `show ip route` | Rute /24 gerai dan Null0 sesuai rancangan |
| 12 | R-ISP | `show ip route` | Rute balik 10.101.0.0/16 melalui 203.0.115.2 muncul |

### Pengujian layanan setelah perubahan

- DHCP: uji PC Kasir, PC Gudang, HP WiFi, dan Admin HQ.
- DNS: uji nama `pos.ritel.local`, `inventaris.ritel.local`, dan `web.internet.test`.
- POS: Kasir boleh mengakses Server-POS melalui HTTPS.
- Inventaris: Gudang boleh mengakses Server-Inventaris melalui HTTPS.
- WiFi: klien memperoleh DHCP dan DNS, dapat mengakses internet simulasi, tetapi tidak dapat mengakses jaringan internal `10.101.0.0/16`.
- SSH: hanya sumber dari VLAN Manajemen HQ yang diizinkan.
- Routing: uji konektivitas antar lokasi sesuai matriks, bukan sekadar ping dari semua perangkat ke semua tujuan.

---

# BAGIAN F — RINGKASAN PRIORITAS PERBAIKAN

| Prioritas | Masalah | Tindakan |
|---|---|---|
| Tinggi | Trunk SW-HQ dan SW-G1–G3 belum membatasi VLAN | Validasi trunk, lalu batasi allowed VLAN |
| Tinggi | Port kosong SW-HQ belum VLAN 999 dan shutdown | Pastikan port tidak dipakai, lalu amankan |
| Tinggi | Port kosong SW-G1 belum VLAN 999 dan shutdown | Pastikan port tidak dipakai, lalu amankan |
| Menengah | UDP source port 53 pada OUTSIDE-IN terlalu luas | Pastikan kebutuhan DNS, lalu batasi/hapus bila tidak diperlukan |
| Menengah | ACL R-G4 tidak memiliki explicit deny/log | Samakan standar ACL dan dokumentasi |
| Menengah | Standar deny/log ACL berbeda antar-gerai | Terapkan standar yang konsisten |
| Dokumentasi | Interface NAT salah dijelaskan | Perbaiki As-Built, jangan ubah NAT yang benar |
| Dokumentasi | Prefix Null0 tidak konsisten | Samakan tabel dengan konfigurasi final |
| Dokumentasi | Rute balik R-ISP tidak dicatat dengan benar | Perbaiki tabel routing As-Built |

## Kesimpulan

Dari konfigurasi ekspor yang diperiksa, temuan utama yang perlu divalidasi dan ditangani di Packet Tracer adalah pembatasan VLAN trunk pada SW-HQ dan SW-G1–SW-G3, pengamanan port kosong pada SW-HQ dan SW-G1, serta cakupan aturan UDP DNS pada ACL OUTSIDE-IN. Temuan ACL R-G4 terutama menyangkut explicit deny dan logging, bukan bukti bahwa implicit deny tidak bekerja.

Beberapa temuan lain merupakan kesalahan dokumentasi, sehingga perbaikannya dilakukan pada As-Built, bukan dengan mengubah konfigurasi yang sudah benar. Setelah perubahan, ekspor ulang `show running-config` dari seluruh perangkat dan perbarui matriks pengujian berdasarkan hasil uji Packet Tracer yang benar-benar dilakukan.

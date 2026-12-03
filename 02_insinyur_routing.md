# Peran 2 — Insinyur Routing

**Proyek:** Implementasi Jaringan Ritel Multi-Cabang  
**Skenario:** D, Tim 01  
**Perangkat utama:** R-ISP, R-HQ, R-WAN, R-G1, R-G2, R-G3, R-G4

## 1. Tujuan dan ruang lingkup

Insinyur Routing bertanggung jawab menghubungkan HQ, router WAN, dan empat gerai. Fokus pekerjaan adalah konfigurasi link antar-router, rute menuju jaringan lain, rute ringkasan, serta pemeriksaan jalur komunikasi.

Tanggung jawab:
1. Mengaktifkan koneksi Ethernet dan serial antar-router.
2. Mengonfigurasi alamat IP link WAN `/30`.
3. Mengonfigurasi loopback router.
4. Mengatur static route dan default route.
5. Memastikan rute pergi dan rute balik tersedia.
6. Menguji konektivitas serta mendokumentasikan keterbatasan redundansi.

## 2. Topologi routing

- R-HQ terhubung ke R-ISP melalui G0/0.
- R-HQ terhubung ke R-WAN melalui G0/2.
- R-WAN menjadi pusat koneksi serial menuju R-G1 sampai R-G4.
- Setiap router gerai memiliki default route menuju R-WAN.
- R-HQ menggunakan satu rute ringkasan untuk blok gerai.

## 3. Pengalamatan link WAN

| Link | Interface | IP | Subnet mask |
|---|---|---|---|
| R-HQ ke R-WAN | R-HQ G0/2 | `10.101.255.1` | `255.255.255.252` |
| R-HQ ke R-WAN | R-WAN G0/0 | `10.101.255.2` | `255.255.255.252` |
| R-WAN ke G1 | R-WAN S0/0/0 | `10.101.255.5` | `255.255.255.252` |
| R-WAN ke G1 | R-G1 S0/0/0 | `10.101.255.6` | `255.255.255.252` |
| R-WAN ke G2 | R-WAN S0/0/1 | `10.101.255.9` | `255.255.255.252` |
| R-WAN ke G2 | R-G2 S0/0/0 | `10.101.255.10` | `255.255.255.252` |
| R-WAN ke G3 | R-WAN S0/1/0 | `10.101.255.13` | `255.255.255.252` |
| R-WAN ke G3 | R-G3 S0/0/0 | `10.101.255.14` | `255.255.255.252` |
| R-WAN ke G4 | R-WAN S0/1/1 | `10.101.255.17` | `255.255.255.252` |
| R-WAN ke G4 | R-G4 S0/0/0 | `10.101.255.18` | `255.255.255.252` |

Loopback:
- R-HQ: `10.101.0.254/32`
- R-WAN: `10.101.0.253/32`
- R-G1: `10.101.8.254/32`
- R-G2: `10.101.9.254/32`
- R-G3: `10.101.10.254/32`
- R-G4: `10.101.11.254/32`

## 4. Konfigurasi routing

### 4.1 R-HQ

Konfigurasi link ke WAN dan rute:
```text
configure terminal
interface GigabitEthernet0/2
 description Ke R-WAN
 ip address 10.101.255.1 255.255.255.252
 no shutdown
exit
ip route 10.101.8.0 255.255.248.0 10.101.255.2
ip route 10.101.0.253 255.255.255.255 10.101.255.2
ip route 0.0.0.0 0.0.0.0 203.0.115.1
end
copy running-config startup-config
```

Penjelasan:
- `10.101.8.0/21` merangkum blok Gerai 1 sampai Gerai 4 dan ruang alamat gerai yang direncanakan dalam rentang tersebut.
- Rute host menuju `10.101.0.253/32` diperlukan karena loopback R-WAN berada pada blok alamat yang juga digunakan HQ.
- Default route mengarahkan trafik yang tidak dikenal ke R-ISP.

### 4.2 R-WAN

```text
configure terminal
interface GigabitEthernet0/0
 description Ke R-HQ
 ip address 10.101.255.2 255.255.255.252
 no shutdown
interface Serial0/0/0
 description Ke R-G1
 ip address 10.101.255.5 255.255.255.252
 clock rate 64000
 no shutdown
interface Serial0/0/1
 description Ke R-G2
 ip address 10.101.255.9 255.255.255.252
 clock rate 64000
 no shutdown
interface Serial0/1/0
 description Ke R-G3
 ip address 10.101.255.13 255.255.255.252
 clock rate 64000
 no shutdown
interface Serial0/1/1
 description Ke R-G4
 ip address 10.101.255.17 255.255.255.252
 clock rate 64000
 no shutdown
exit
ip route 10.101.8.0 255.255.255.0 10.101.255.6
ip route 10.101.9.0 255.255.255.0 10.101.255.10
ip route 10.101.10.0 255.255.255.0 10.101.255.14
ip route 10.101.11.0 255.255.255.0 10.101.255.18
ip route 10.101.12.0 255.255.252.0 Null0
ip route 0.0.0.0 0.0.0.0 10.101.255.1
end
copy running-config startup-config
```

`clock rate 64000` hanya dipasang pada sisi DCE. Tutorial mengharuskan kabel serial dipasang dengan memilih R-WAN terlebih dahulu agar sisi DCE berada di R-WAN.

Rute Null0 untuk `10.101.12.0/22` menampung blok cadangan Gerai 5–8 agar paket menuju jaringan yang belum dibangun tidak berputar antara R-HQ dan R-WAN. Saat gerai baru diaktifkan, tambahkan rute yang lebih spesifik menuju router gerai.

### 4.3 Router gerai

Template R-G1:
```text
configure terminal
interface Loopback0
 description Identitas router
 ip address 10.101.8.254 255.255.255.255
interface Serial0/0/0
 description Ke R-WAN
 ip address 10.101.255.6 255.255.255.252
 no shutdown
exit
ip route 0.0.0.0 0.0.0.0 10.101.255.5
end
copy running-config startup-config
```

Sesuaikan alamat untuk gerai lain:

| Router | Loopback0 | IP serial | Next-hop default |
|---|---|---|---|
| R-G1 | `10.101.8.254/32` | `10.101.255.6/30` | `10.101.255.5` |
| R-G2 | `10.101.9.254/32` | `10.101.255.10/30` | `10.101.255.9` |
| R-G3 | `10.101.10.254/32` | `10.101.255.14/30` | `10.101.255.13` |
| R-G4 | `10.101.11.254/32` | `10.101.255.18/30` | `10.101.255.17` |

Subinterface VLAN pada router gerai mengikuti rancangan addressing. Pastikan interface fisik trunk G0/0 aktif dan setiap subinterface memakai VLAN ID yang benar.

## 5. Rute ringkasan dan pertumbuhan jaringan

R-HQ hanya memiliki satu rute statis ke blok gerai:
```text
ip route 10.101.8.0 255.255.248.0 10.101.255.2
```

R-WAN memiliki rute spesifik `/24` untuk masing-masing gerai aktif. Desain ini membuat konfigurasi R-HQ lebih ringkas.

Untuk Gerai 5:
- Tambahkan link WAN `10.101.255.20/30` (R-WAN `.21`, R-G5 `.22`).
- Tambahkan rute `10.101.12.0/24` melalui `10.101.255.22` pada R-WAN.
- Rute Null0 `/22` dapat tetap ada karena rute `/24` lebih spesifik akan dipilih.

## 6. Redundansi dan batas desain

**Kondisi pada tutorial:** topologi menggunakan satu R-HQ, satu R-WAN, dan satu link WAN untuk setiap gerai. Tidak ada jalur WAN cadangan, router cadangan, atau protokol routing dinamis yang dikonfigurasi.

Implikasinya:
- R-WAN merupakan titik pusat koneksi gerai.
- Kegagalan R-WAN dapat memutus koneksi seluruh gerai ke HQ.
- Kegagalan satu link serial dapat memutus koneksi gerai terkait.
- R-HQ dan link R-HQ–R-WAN juga merupakan titik kegagalan tunggal.

Karena itu, dokumentasikan redundansi sebagai **belum diterapkan**, bukan mengklaim jaringan sudah memiliki failover. Pengembangan redundansi dapat direncanakan terpisah setelah kebutuhan perangkat dan jalur alternatif ditentukan.

## 7. Verifikasi routing

Perintah:
```text
show ip interface brief
show ip route
show running-config
```

Pengujian:
| Dari | Perintah | Hasil yang diharapkan |
|---|---|---|
| R-HQ | `ping 10.101.255.2` | Berhasil |
| R-HQ | `ping 10.101.255.6` | Melalui rute gerai sesuai kondisi routing |
| R-WAN | `ping 10.101.255.6` | Berhasil |
| R-WAN | `ping 10.101.255.10` | Berhasil |
| R-WAN | `ping 10.101.255.14` | Berhasil |
| R-WAN | `ping 10.101.255.18` | Berhasil |
| R-HQ | `ping 10.101.0.253` | Berhasil |
| R-G1 | `ping 10.101.255.1 source Loopback0` | Berhasil |

Catatan: ping R-G1 ke alamat R-HQ `10.101.255.1` tanpa source dapat gagal karena alamat sumber serial gerai tidak tercakup rute balik yang disediakan R-HQ. Gunakan `source Loopback0` sesuai tutorial.

Pastikan `show ip route` di R-HQ menampilkan satu rute `10.101.8.0/21` melalui `10.101.255.2`, bukan empat rute `/24`.

## 8. Dokumentasi as-built routing

Catat:
1. Interface, alamat IP, dan status setiap link router.
2. Tabel routing R-HQ, R-WAN, dan router gerai.
3. Hasil ping dan traceroute antarlokasi.
4. Rute ringkasan dan rute Null0.
5. Perubahan routing dari rancangan.
6. Titik kegagalan tunggal dan status redundansi.

Simpan bukti `show ip interface brief`, `show ip route`, dan hasil `tracert` dari host.

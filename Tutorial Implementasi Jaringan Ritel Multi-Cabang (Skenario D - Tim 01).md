# Tutorial Implementasi Jaringan Ritel Multi-Cabang

*Skenario D, Tim 01 · Cisco Packet Tracer · Blok 10.101.0.0/16 · Panduan dari nol sampai jadi · Desember 2026*

## 0. Cara memakai tutorial ini

Tutorial ini dibagi menjadi 10 tahap yang harus dikerjakan **berurutan**. Setiap tahap punya hasil yang harus dicapai dan perintah verifikasi. Jangan lanjut sebelum verifikasi lulus, dan simpan file di akhir tiap tahap (`File > Save As`, misalnya `proyek-tim-01-tahap3.pkt`).

| Tahap | Isi |
| --- | --- |
| 1 | Topologi fisik: perangkat, modul HWIC-2T, kabel |
| 2 | VLAN, trunk, dan IP manajemen switch |
| 3 | Layer 3: subinterface, WAN /30, loopback, static route, Null0 |
| 4 | DHCP, DNS, dan IP statis server |
| 5 | NAT overload |
| 6 | ACL (KASIR-IN, GUDANG-IN, WIFI-IN, OUTSIDE-IN) |
| 7 | SSH, MGMT-VTY, hardening |
| 8 | Wireless (AP dan HP pelanggan) |
| 9 | IPv6 pada VLAN 110 dan 120 |
| 10 | Pengujian akhir, troubleshooting, dokumentasi |

**Aturan umum konfigurasi CLI.** Klik perangkat, buka tab **CLI**, tekan Enter, lalu ketik `enable` dan `configure terminal`. Di akhir setiap tahap untuk setiap perangkat jalankan `end` lalu `copy running-config startup-config` (tekan Enter pada konfirmasi).

**Penyesuaian dari modul asli** (semuanya sudah ada di Bab 15 modul, dipakai di sini sebagai keputusan kerja):

- Interface ke ISP di R-HQ adalah **G0/0** (bukan G0/1). NAT outside dan ACL OUTSIDE-IN dipasang di G0/0.
- Alamat link R-ISP ke Server-Internet memakai usulan **198.51.100.0/29** (R-ISP .1, Server-Internet .2).
- Alamat manajemen switch memakai usulan modul (SW-HQ .82, PC-Mgmt-HQ .83, SW-Gn .34, Laptop-Mgmt-Gn .35).
- R-HQ diberi **rute host** ke loopback R-WAN (10.101.0.253/32).
- R-WAN diberi **rute Null0** untuk blok cadangan gerai 5 sampai 8 (10.101.12.0/22) agar tidak terjadi routing loop.
- Ping router ke router yang bersumber alamat serial gerai gagal secara normal. Uji dengan `source Loopback0`.
- Ping dari Kasir ke gateway sendiri ditolak oleh KASIR-IN. Ini perilaku yang benar, bukan kerusakan.

---

## 1. Tahap 0: Rencana master (tabel acuan)

Simpan bagian ini sebagai acuan. Semua konfigurasi berikutnya diturunkan dari tabel ini.

### 1.1 Daftar perangkat (38 perangkat + modul)

| Jenis | Model | Jumlah | Nama |
| --- | --- | --- | --- |
| Router | Cisco 2911 | 7 | R-ISP, R-HQ, R-WAN, R-G1, R-G2, R-G3, R-G4 |
| Switch | Cisco 2960 | 5 | SW-HQ, SW-G1, SW-G2, SW-G3, SW-G4 |
| Server | Server-PT | 4 | Server-DHCP-DNS, Server-POS, Server-Inventaris, Server-Internet |
| Access Point | AccessPoint-PT | 4 | AP-G1 sampai AP-G4 |
| PC | PC-PT | 10 | PC-Admin-HQ, PC-Mgmt-HQ, PC-Kasir-G1..G4, PC-Gudang-G1..G4 |
| Laptop | Laptop-PT | 4 | Laptop-Mgmt-G1 sampai G4 |
| Smartphone | Smartphone-PT | 4 | HP-Pelanggan-G1 sampai G4 |

### 1.2 VLAN

| VLAN | Nama | Lokasi | Keterangan |
| --- | --- | --- | --- |
| 110 | ADMIN | HQ | Administrasi, DHCP |
| 120 | SERVER | HQ | Server, statis |
| 199 | MGMT | HQ | Manajemen, statis |
| 210 | KASIR | Gerai | DHCP |
| 220 | GUDANG | Gerai | DHCP |
| 230 | WIFI-PELANGGAN | Gerai | DHCP |
| 299 | MGMT | Gerai | Statis |

### 1.3 Alamat HQ

| VLAN | Network | Mask | Gateway (R-HQ) | Range host |
| --- | --- | --- | --- | --- |
| 110 Admin | 10.101.0.0/26 | 255.255.255.192 | 10.101.0.1 | .2 sampai .62 |
| 120 Server | 10.101.0.64/28 | 255.255.255.240 | 10.101.0.65 | .66 sampai .78 |
| 199 Manajemen | 10.101.0.80/28 | 255.255.255.240 | 10.101.0.81 | .82 sampai .94 |

Server statis: DHCP/DNS **10.101.0.66**, POS **10.101.0.67**, Inventaris **10.101.0.68**. Switch SW-HQ **10.101.0.82**, PC-Mgmt-HQ **10.101.0.83**.

### 1.4 Alamat gerai

Gerai ke-n memakai blok 10.101.(7+n).0/24 dengan pola: Kasir `.0/28`, Gudang `.16/28`, Manajemen `.32/28`, WiFi `.64/26`.

| Gerai | Kasir (gw) | Gudang (gw) | Manajemen (gw) | WiFi (gw) | Loopback |
| --- | --- | --- | --- | --- | --- |
| 1 | 10.101.8.0/28 (.1) | 10.101.8.16/28 (.17) | 10.101.8.32/28 (.33) | 10.101.8.64/26 (.65) | 10.101.8.254 |
| 2 | 10.101.9.0/28 (.1) | 10.101.9.16/28 (.17) | 10.101.9.32/28 (.33) | 10.101.9.64/26 (.65) | 10.101.9.254 |
| 3 | 10.101.10.0/28 (.1) | 10.101.10.16/28 (.17) | 10.101.10.32/28 (.33) | 10.101.10.64/26 (.65) | 10.101.10.254 |
| 4 | 10.101.11.0/28 (.1) | 10.101.11.16/28 (.17) | 10.101.11.32/28 (.33) | 10.101.11.64/26 (.65) | 10.101.11.254 |

Mask: /28 = 255.255.255.240, /26 = 255.255.255.192.

### 1.5 WAN, loopback, dan publik

| Link | Network | Sisi pusat | Sisi ujung | Interface |
| --- | --- | --- | --- | --- |
| R-HQ ke R-WAN | 10.101.255.0/30 | .1 (R-HQ) | .2 (R-WAN) | G0/2 ke G0/0 |
| R-WAN ke G1 | 10.101.255.4/30 | .5 | .6 | S0/0/0 ke S0/0/0 |
| R-WAN ke G2 | 10.101.255.8/30 | .9 | .10 | S0/0/1 ke S0/0/0 |
| R-WAN ke G3 | 10.101.255.12/30 | .13 | .14 | S0/1/0 ke S0/0/0 |
| R-WAN ke G4 | 10.101.255.16/30 | .17 | .18 | S0/1/1 ke S0/0/0 |

| Keterangan | Alamat |
| --- | --- |
| R-HQ Loopback0 | 10.101.0.254/32 |
| R-WAN Loopback0 | 10.101.0.253/32 |
| Blok publik simulasi | 203.0.115.0/29 (R-ISP G0/1 = .1, R-HQ G0/0 = .2) |
| Link Server-Internet (usulan) | 198.51.100.0/29 (R-ISP G0/0 = .1, Server-Internet = .2) |

### 1.6 Kredensial yang dipakai

| Item | Nilai |
| --- | --- |
| Domain | ritel.local |
| User SSH | admin / `Ritel#2026` |
| Enable secret | `Ritel#Enable` |
| Passphrase WiFi | G1Guest2026, G2Guest2026, G3Guest2026, G4Guest2026 |

Catatan: ini hanya untuk latihan. Di jaringan nyata gunakan kredensial unik.

---

## 2. Tahap 1: Topologi fisik

### 2.1 Tempatkan perangkat dan beri nama

1. Buka Packet Tracer, mulai proyek baru, dan simpan sebagai `proyek-tim-01.pkt`.
2. Tarik perangkat sesuai tabel 1.1. Router: seri **2911**. Switch: seri **2960**.
3. Ganti nama tiap perangkat: klik perangkat, tab **Config**, isi **Display Name** (atau klik nama di workspace). Gunakan nama persis seperti tabel agar sama dengan dokumen.
4. Atur tata letak seperti diagram: Server-Internet, R-ISP, R-HQ di baris atas. R-WAN di tengah. Empat gerai di bawah. SW-HQ dan end device HQ di samping R-HQ.

### 2.2 Pasang modul HWIC-2T

Router 2911 hanya punya tiga port GigabitEthernet. R-WAN butuh empat link serial dan setiap router gerai butuh satu link serial.

| Router | Jumlah HWIC-2T | Slot | Interface serial |
| --- | --- | --- | --- |
| R-WAN | 2 | Slot 0 dan 1 | S0/0/0, S0/0/1, S0/1/0, S0/1/1 |
| R-G1 sampai R-G4 | 1 per router | Slot 0 | S0/0/0 |
| R-ISP, R-HQ | 0 | - | - |

Langkah untuk setiap router yang butuh modul (total 6 modul):

1. Klik router, buka tab **Physical**.
2. **Matikan router**: klik tombol power di sisi kanan modul hingga lampu hijau mati. Modul tidak bisa dipasang saat router menyala.
3. Dari daftar modul di kiri, pilih **HWIC-2T**, lalu seret ke slot yang kosong (slot 0 untuk router gerai, slot 0 lalu slot 1 untuk R-WAN).
4. Nyalakan router kembali dengan tombol power.
5. Verifikasi di CLI: `show ip interface brief` harus menampilkan Serial0/0/0 (dan seterusnya).

### 2.3 Pasang kabel

Jenis kabel: **Straight-Through** untuk router ke switch dan switch ke end device. **Cross-Over** untuk router ke router lewat Ethernet dan Server-Internet ke R-ISP. **Serial DCE** untuk R-WAN ke router gerai.

**Penting untuk serial:** klik ikon kabel Serial DCE, lalu klik **R-WAN lebih dulu**, baru router gerai. Sisi yang diklik pertama menjadi DCE (ikon jam), sehingga clock rate dipasang di R-WAN.

**Internet dan HQ**

| Perangkat A | Port A | Perangkat B | Port B | Kabel |
| --- | --- | --- | --- | --- |
| Server-Internet | Fa0 | R-ISP | G0/0 | Cross-Over |
| R-ISP | G0/1 | R-HQ | G0/0 | Cross-Over |
| R-HQ | G0/1 | SW-HQ | G0/1 | Straight-Through |
| R-HQ | G0/2 | R-WAN | G0/0 | Cross-Over |
| PC-Admin-HQ | Fa0 | SW-HQ | Fa0/1 | Straight-Through |
| Server-DHCP-DNS | Fa0 | SW-HQ | Fa0/2 | Straight-Through |
| Server-POS | Fa0 | SW-HQ | Fa0/3 | Straight-Through |
| Server-Inventaris | Fa0 | SW-HQ | Fa0/4 | Straight-Through |
| PC-Mgmt-HQ | Fa0 | SW-HQ | Fa0/5 | Straight-Through |

**WAN (Serial DCE, klik R-WAN dulu)**

| R-WAN | Router gerai |
| --- | --- |
| S0/0/0 | R-G1 S0/0/0 |
| S0/0/1 | R-G2 S0/0/0 |
| S0/1/0 | R-G3 S0/0/0 |
| S0/1/1 | R-G4 S0/0/0 |

**Setiap gerai (n = 1 sampai 4, susunan identik)**

| Perangkat | Port | Switch SW-Gn | VLAN | Kabel |
| --- | --- | --- | --- | --- |
| R-Gn | G0/0 | Gi0/1 | Trunk | Straight-Through |
| PC-Kasir-Gn | Fa0 | Fa0/1 | 210 | Straight-Through |
| PC-Gudang-Gn | Fa0 | Fa0/2 | 220 | Straight-Through |
| Laptop-Mgmt-Gn | Fa0 | Fa0/3 | 299 | Straight-Through |
| AP-Gn | Port 0 | Fa0/4 | 230 | Straight-Through |
| HP-Pelanggan-Gn | Wireless | AP-Gn | - | Tanpa kabel |

### 2.4 Verifikasi Tahap 1

- Semua router menampilkan interface serial dan Gigabit di `show ip interface brief`.
- Semua kabel terpasang sesuai tabel. Lampu link masih bisa oranye atau merah karena interface router belum di-`no shutdown`. Itu normal.
- Simpan `proyek-tim-01-tahap1.pkt`.

---

## 3. Tahap 2: VLAN, trunk, dan switch

Tujuan: setiap port berada di VLAN yang benar dan trunk ke router aktif. Router belum dikonfigurasi, jadi ping antar-VLAN belum diuji di sini.

### 3.1 SW-HQ

```
enable
configure terminal
hostname SW-HQ
no ip domain-lookup
vlan 110
 name ADMIN
vlan 120
 name SERVER
vlan 199
 name MGMT
exit
interface GigabitEthernet0/1
 description Trunk ke R-HQ
 switchport mode trunk
 switchport trunk allowed vlan 110,120,199
interface FastEthernet0/1
 description PC-Admin-HQ
 switchport mode access
 switchport access vlan 110
 spanning-tree portfast
interface range FastEthernet0/2 - 4
 description Server DHCP-DNS, POS, Inventaris
 switchport mode access
 switchport access vlan 120
 spanning-tree portfast
interface FastEthernet0/5
 description PC-Mgmt-HQ
 switchport mode access
 switchport access vlan 199
 spanning-tree portfast
exit
interface Vlan199
 ip address 10.101.0.82 255.255.255.240
 no shutdown
exit
ip default-gateway 10.101.0.81
end
copy running-config startup-config
```

Jika muncul peringatan portfast, abaikan karena itu hanya informasi.

### 3.2 SW-G1 (template untuk SW-G2 sampai SW-G4)

```
enable
configure terminal
hostname SW-G1
no ip domain-lookup
vlan 210
 name KASIR
vlan 220
 name GUDANG
vlan 230
 name WIFI-PELANGGAN
vlan 299
 name MGMT
exit
interface GigabitEthernet0/1
 description Trunk ke R-G1
 switchport mode trunk
 switchport trunk allowed vlan 210,220,230,299
interface FastEthernet0/1
 description PC-Kasir-G1
 switchport mode access
 switchport access vlan 210
interface FastEthernet0/2
 description PC-Gudang-G1
 switchport mode access
 switchport access vlan 220
interface FastEthernet0/3
 description Laptop-Mgmt-G1
 switchport mode access
 switchport access vlan 299
interface FastEthernet0/4
 description AP-G1
 switchport mode access
 switchport access vlan 230
exit
interface Vlan299
 ip address 10.101.8.34 255.255.255.240
 no shutdown
exit
ip default-gateway 10.101.8.33
end
copy running-config startup-config
```

### 3.3 SW-G2, SW-G3, SW-G4

Gunakan blok SW-G1 persis sama. Hanya **tiga hal** yang berubah:

| Switch | hostname | description trunk | IP Vlan299 | default-gateway |
| --- | --- | --- | --- | --- |
| SW-G2 | SW-G2 | Trunk ke R-G2 | 10.101.9.34 255.255.255.240 | 10.101.9.33 |
| SW-G3 | SW-G3 | Trunk ke R-G3 | 10.101.10.34 255.255.255.240 | 10.101.10.33 |
| SW-G4 | SW-G4 | Trunk ke R-G4 | 10.101.11.34 255.255.255.240 | 10.101.11.33 |

Deskripsi port (misalnya `PC-Kasir-G1`) juga disesuaikan dengan nomor gerai bila ingin rapi.

### 3.4 Verifikasi Tahap 2

Pada setiap switch:

```
show vlan brief
show interfaces trunk
show interfaces status
```

Hasil yang benar: port Fa0/x berada di VLAN sesuai tabel. Trunk Gi0/1 tampil dengan allowed VLAN yang tepat. Trunk baru berstatus *trunking* penuh setelah router di Tahap 3 menyala (`no shutdown`). Simpan `proyek-tim-01-tahap2.pkt`.

---

## 4. Tahap 3: Layer 3 (subinterface, WAN /30, loopback, static route)

Urutan pengerjaan: R-ISP, R-HQ, R-WAN, lalu R-G1 sampai R-G4. Pada tahap ini **belum** ada DHCP relay, NAT, ACL, dan SSH. Itu sengaja agar kesalahan routing mudah dilacak.

### 4.1 R-ISP

```
enable
configure terminal
hostname R-ISP
no ip domain-lookup
interface GigabitEthernet0/0
 description Ke Server-Internet
 ip address 198.51.100.1 255.255.255.248
 no shutdown
interface GigabitEthernet0/1
 description Ke R-HQ
 ip address 203.0.115.1 255.255.255.248
 no shutdown
end
copy running-config startup-config
```

R-ISP **tidak** diberi rute ke 10.101.0.0/16. Semua lalu lintas keluar sudah di-NAT menjadi 203.0.115.2, dan jaringan privat memang tidak boleh bocor ke sisi ISP.

### 4.2 R-HQ

```
enable
configure terminal
hostname R-HQ
no ip domain-lookup
interface Loopback0
 description Identitas router
 ip address 10.101.0.254 255.255.255.255
interface GigabitEthernet0/0
 description Ke R-ISP
 ip address 203.0.115.2 255.255.255.248
 no shutdown
interface GigabitEthernet0/1
 description Trunk ke SW-HQ
 no ip address
 no shutdown
interface GigabitEthernet0/1.110
 description Administrasi
 encapsulation dot1Q 110
 ip address 10.101.0.1 255.255.255.192
interface GigabitEthernet0/1.120
 description Server
 encapsulation dot1Q 120
 ip address 10.101.0.65 255.255.255.240
interface GigabitEthernet0/1.199
 description Manajemen
 encapsulation dot1Q 199
 ip address 10.101.0.81 255.255.255.240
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

Penjelasan tiga rute: (1) satu rute ringkasan ke seluruh gerai 1 sampai 8 lewat R-WAN, (2) rute host ke loopback R-WAN karena 10.101.0.253 berada di blok HQ tetapi routernya di sisi WAN, (3) default route ke ISP.

### 4.3 R-WAN

```
enable
configure terminal
hostname R-WAN
no ip domain-lookup
interface Loopback0
 description Identitas router
 ip address 10.101.0.253 255.255.255.255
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

Jika perintah `clock rate` ditolak ("This command applies only to DCE interface"), berarti sisi DCE ada di router gerai. Perbaiki kabelnya: hapus kabel serial itu dan pasang ulang dengan mengklik R-WAN lebih dulu.

Rute `10.101.12.0/22 Null0` menampung blok cadangan gerai 5 sampai 8. Tanpa rute ini, paket ke gerai yang belum ada akan berputar R-HQ, R-WAN, R-HQ hingga TTL habis. **Hapus rute ini dan ganti dengan rute /24 yang benar saat gerai baru dibangun.**

### 4.4 R-G1

```
enable
configure terminal
hostname R-G1
no ip domain-lookup
interface Loopback0
 description Identitas router
 ip address 10.101.8.254 255.255.255.255
interface GigabitEthernet0/0
 description Trunk ke SW-G1
 no ip address
 no shutdown
interface GigabitEthernet0/0.210
 description Kasir
 encapsulation dot1Q 210
 ip address 10.101.8.1 255.255.255.240
interface GigabitEthernet0/0.220
 description Gudang
 encapsulation dot1Q 220
 ip address 10.101.8.17 255.255.255.240
interface GigabitEthernet0/0.230
 description WiFi-Pelanggan
 encapsulation dot1Q 230
 ip address 10.101.8.65 255.255.255.192
interface GigabitEthernet0/0.299
 description Manajemen
 encapsulation dot1Q 299
 ip address 10.101.8.33 255.255.255.240
interface Serial0/0/0
 description Ke R-WAN
 ip address 10.101.255.6 255.255.255.252
 no shutdown
exit
ip route 0.0.0.0 0.0.0.0 10.101.255.5
end
copy running-config startup-config
```

### 4.5 R-G2

```
enable
configure terminal
hostname R-G2
no ip domain-lookup
interface Loopback0
 description Identitas router
 ip address 10.101.9.254 255.255.255.255
interface GigabitEthernet0/0
 description Trunk ke SW-G2
 no ip address
 no shutdown
interface GigabitEthernet0/0.210
 description Kasir
 encapsulation dot1Q 210
 ip address 10.101.9.1 255.255.255.240
interface GigabitEthernet0/0.220
 description Gudang
 encapsulation dot1Q 220
 ip address 10.101.9.17 255.255.255.240
interface GigabitEthernet0/0.230
 description WiFi-Pelanggan
 encapsulation dot1Q 230
 ip address 10.101.9.65 255.255.255.192
interface GigabitEthernet0/0.299
 description Manajemen
 encapsulation dot1Q 299
 ip address 10.101.9.33 255.255.255.240
interface Serial0/0/0
 description Ke R-WAN
 ip address 10.101.255.10 255.255.255.252
 no shutdown
exit
ip route 0.0.0.0 0.0.0.0 10.101.255.9
end
copy running-config startup-config
```

### 4.6 R-G3

```
enable
configure terminal
hostname R-G3
no ip domain-lookup
interface Loopback0
 description Identitas router
 ip address 10.101.10.254 255.255.255.255
interface GigabitEthernet0/0
 description Trunk ke SW-G3
 no ip address
 no shutdown
interface GigabitEthernet0/0.210
 description Kasir
 encapsulation dot1Q 210
 ip address 10.101.10.1 255.255.255.240
interface GigabitEthernet0/0.220
 description Gudang
 encapsulation dot1Q 220
 ip address 10.101.10.17 255.255.255.240
interface GigabitEthernet0/0.230
 description WiFi-Pelanggan
 encapsulation dot1Q 230
 ip address 10.101.10.65 255.255.255.192
interface GigabitEthernet0/0.299
 description Manajemen
 encapsulation dot1Q 299
 ip address 10.101.10.33 255.255.255.240
interface Serial0/0/0
 description Ke R-WAN
 ip address 10.101.255.14 255.255.255.252
 no shutdown
exit
ip route 0.0.0.0 0.0.0.0 10.101.255.13
end
copy running-config startup-config
```

### 4.7 R-G4

```
enable
configure terminal
hostname R-G4
no ip domain-lookup
interface Loopback0
 description Identitas router
 ip address 10.101.11.254 255.255.255.255
interface GigabitEthernet0/0
 description Trunk ke SW-G4
 no ip address
 no shutdown
interface GigabitEthernet0/0.210
 description Kasir
 encapsulation dot1Q 210
 ip address 10.101.11.1 255.255.255.240
interface GigabitEthernet0/0.220
 description Gudang
 encapsulation dot1Q 220
 ip address 10.101.11.17 255.255.255.240
interface GigabitEthernet0/0.230
 description WiFi-Pelanggan
 encapsulation dot1Q 230
 ip address 10.101.11.65 255.255.255.192
interface GigabitEthernet0/0.299
 description Manajemen
 encapsulation dot1Q 299
 ip address 10.101.11.33 255.255.255.240
interface Serial0/0/0
 description Ke R-WAN
 ip address 10.101.255.18 255.255.255.252
 no shutdown
exit
ip route 0.0.0.0 0.0.0.0 10.101.255.17
end
copy running-config startup-config
```

*Opsional (anti-loop kecil di dalam /24 gerai):* pada tiap router gerai tambahkan `ip route 10.101.8.0 255.255.255.0 Null0` (ganti oktet ketiga sesuai gerai). Subnet connected /28 dan /26 tetap lebih spesifik sehingga tidak terpengaruh.

### 4.8 Verifikasi Tahap 3

Pada semua router: `show ip interface brief`. Semua interface yang dipakai harus **up/up**, termasuk serial dan subinterface (subinterface up bila trunk di switch aktif).

Uji ping dari CLI router:

| Dari | Perintah | Hasil |
| --- | --- | --- |
| R-HQ | `ping 10.101.255.2` | Berhasil |
| R-HQ | `ping 203.0.115.1` | Berhasil |
| R-WAN | `ping 10.101.255.6`, `.10`, `.14`, `.18` | Berhasil |
| R-WAN | `ping 10.101.255.1` | Berhasil |
| R-HQ | `ping 10.101.8.254` (dan .9.254, .10.254, .11.254) | Berhasil (rute ringkasan /21) |
| R-HQ | `ping 10.101.0.253` | Berhasil (rute host) |
| R-G1 | `ping 10.101.255.5` | Berhasil |
| R-G1 | `ping 10.101.255.1` | **Gagal** (normal, lihat catatan) |
| R-G1 | `ping 10.101.255.1 source Loopback0` | Berhasil |
| R-G1 | `ping 10.101.0.65 source Loopback0` | Berhasil |
| R-HQ | `ping 10.101.12.1` | Destination unreachable (dari Null0), bukan berputar |

**Mengapa ping R-G1 ke 10.101.255.1 tanpa source gagal:** sumbernya adalah 10.101.255.6 (serial gerai), dan R-HQ hanya punya rute ringkasan 10.101.8.0/21 sehingga balasan ke 10.101.255.6 dibuang ke ISP. Lalu lintas host tidak terdampak. Jangan menambah rute baru di R-HQ agar desain satu-rute tetap utuh.

Cek juga tabel rute: `show ip route` di R-HQ harus memuat satu entri `S 10.101.8.0/21 via 10.101.255.2` dan tidak ada empat rute /24 gerai. Simpan `proyek-tim-01-tahap3.pkt`.

---

## 5. Tahap 4: DHCP, DNS, IP statis, dan DHCP relay

### 5.1 IP statis perangkat

Set melalui **Desktop > IP Configuration** (pilih Static) atau **Config > FastEthernet0**.

| Perangkat | IP | Mask | Gateway | DNS |
| --- | --- | --- | --- | --- |
| Server-DHCP-DNS | 10.101.0.66 | 255.255.255.240 | 10.101.0.65 | 10.101.0.66 |
| Server-POS | 10.101.0.67 | 255.255.255.240 | 10.101.0.65 | 10.101.0.66 |
| Server-Inventaris | 10.101.0.68 | 255.255.255.240 | 10.101.0.65 | 10.101.0.66 |
| PC-Mgmt-HQ | 10.101.0.83 | 255.255.255.240 | 10.101.0.81 | 10.101.0.66 |
| Server-Internet | 198.51.100.2 | 255.255.255.248 | 198.51.100.1 | (kosongkan) |
| Laptop-Mgmt-G1 | 10.101.8.35 | 255.255.255.240 | 10.101.8.33 | 10.101.0.66 |
| Laptop-Mgmt-G2 | 10.101.9.35 | 255.255.255.240 | 10.101.9.33 | 10.101.0.66 |
| Laptop-Mgmt-G3 | 10.101.10.35 | 255.255.255.240 | 10.101.10.33 | 10.101.0.66 |
| Laptop-Mgmt-G4 | 10.101.11.35 | 255.255.255.240 | 10.101.11.33 | 10.101.0.66 |

### 5.2 Aktifkan layanan web (HTTP dan HTTPS)

Pada Server-POS, Server-Inventaris, dan Server-Internet: tab **Services > HTTP**, pastikan **HTTP dan HTTPS On**. Agar mudah dibedakan saat uji, edit `index.html` (tombol *edit*) dan beri teks "Server POS", "Server Inventaris", dan "Server Internet".

### 5.3 DHCP di Server-DHCP-DNS

1. Buka **Server-DHCP-DNS > Services > DHCP**, set **Service = On**.
2. Hapus pool bawaan `serverPool` (atau ubah menjadi pool pertama).
3. Untuk setiap baris tabel di bawah isi: **Pool Name**, **Default Gateway**, **DNS Server = 10.101.0.66**, **Start IP Address**, **Subnet Mask**, **Maximum Number of Users**, lalu klik **Add**.

Alamat gateway dikecualikan dengan cara menaruh Start IP **tepat setelah gateway**. Network, broadcast, dan loopback otomatis berada di luar rentang.

| Pool Name | Default Gateway | Start IP | Subnet Mask | Max Users | Rentang yang dibagikan |
| --- | --- | --- | --- | --- | --- |
| HQ-Administrasi | 10.101.0.1 | 10.101.0.2 | 255.255.255.192 | 61 | .2 sampai .62 |
| G1-Kasir | 10.101.8.1 | 10.101.8.2 | 255.255.255.240 | 13 | .2 sampai .14 |
| G1-Gudang | 10.101.8.17 | 10.101.8.18 | 255.255.255.240 | 13 | .18 sampai .30 |
| G1-WiFi | 10.101.8.65 | 10.101.8.66 | 255.255.255.192 | 61 | .66 sampai .126 |
| G2-Kasir | 10.101.9.1 | 10.101.9.2 | 255.255.255.240 | 13 | .2 sampai .14 |
| G2-Gudang | 10.101.9.17 | 10.101.9.18 | 255.255.255.240 | 13 | .18 sampai .30 |
| G2-WiFi | 10.101.9.65 | 10.101.9.66 | 255.255.255.192 | 61 | .66 sampai .126 |
| G3-Kasir | 10.101.10.1 | 10.101.10.2 | 255.255.255.240 | 13 | .2 sampai .14 |
| G3-Gudang | 10.101.10.17 | 10.101.10.18 | 255.255.255.240 | 13 | .18 sampai .30 |
| G3-WiFi | 10.101.10.65 | 10.101.10.66 | 255.255.255.192 | 61 | .66 sampai .126 |
| G4-Kasir | 10.101.11.1 | 10.101.11.2 | 255.255.255.240 | 13 | .2 sampai .14 |
| G4-Gudang | 10.101.11.17 | 10.101.11.18 | 255.255.255.240 | 13 | .18 sampai .30 |
| G4-WiFi | 10.101.11.65 | 10.101.11.66 | 255.255.255.192 | 61 | .66 sampai .126 |

VLAN Server dan VLAN Manajemen memakai alamat statis, jadi tidak ada pool untuknya.

### 5.4 DNS di Server-DHCP-DNS

Buka **Services > DNS**, set **DNS Service = On**, lalu tambahkan record **A**:

| Name | Address |
| --- | --- |
| pos.ritel.local | 10.101.0.67 |
| inventaris.ritel.local | 10.101.0.68 |
| web.internet.test | 198.51.100.2 |

Klik **Add** untuk setiap baris dan pastikan DNS Service tetap On. DNS di Packet Tracer tidak melakukan resolusi rekursif ke internet, sehingga nama situs di Server-Internet harus dimasukkan manual seperti di atas.

### 5.5 DHCP relay di router

Broadcast DHCP tidak melewati router, jadi setiap subinterface yang memakai DHCP perlu `ip helper-address 10.101.0.66`. Subinterface VLAN Server (120) dan Manajemen (199/299) memakai alamat statis sehingga tidak diberi helper.

**R-HQ**

```
configure terminal
interface GigabitEthernet0/1.110
 ip helper-address 10.101.0.66
end
copy running-config startup-config
```

**R-G1, R-G2, R-G3, R-G4 (perintah sama persis di keempat router)**

```
configure terminal
interface GigabitEthernet0/0.210
 ip helper-address 10.101.0.66
interface GigabitEthernet0/0.220
 ip helper-address 10.101.0.66
interface GigabitEthernet0/0.230
 ip helper-address 10.101.0.66
end
copy running-config startup-config
```

### 5.6 Atur klien ke DHCP

Pada PC-Admin-HQ, PC-Kasir-G1..G4, dan PC-Gudang-G1..G4: **Desktop > IP Configuration > DHCP**. HP-Pelanggan diatur ke DHCP pada Tahap 8 setelah AP siap.

### 5.7 Verifikasi Tahap 4

| Klien | Hasil yang benar |
| --- | --- |
| PC-Admin-HQ | IP 10.101.0.2 sampai .62, gateway 10.101.0.1, DNS 10.101.0.66 |
| PC-Kasir-Gn | IP .2 sampai .14 di subnet Kasir gerai n, gateway .1, DNS 10.101.0.66 |
| PC-Gudang-Gn | IP .18 sampai .30, gateway .17, DNS 10.101.0.66 |

Periksa dengan `ipconfig /all` di Command Prompt PC. Jika memperoleh 169.254.x.x (APIPA), lihat tabel troubleshooting di akhir. Karena ACL belum dipasang, pada tahap ini semua host masih bisa saling ping. Itu normal dan akan dibatasi di Tahap 6. Simpan `proyek-tim-01-tahap4.pkt`.

---

## 6. Tahap 5: NAT overload di R-HQ

Hanya Administrasi HQ dan WiFi Pelanggan keempat gerai yang boleh keluar ke internet (ACL standard `NAT-ALLOW`). Kasir dan Gudang sengaja tidak masuk daftar ini (prinsip *defense in depth*: ACL gerai dan NAT sama-sama mencegah akses internet).

```
enable
configure terminal
ip access-list standard NAT-ALLOW
 10 permit 10.101.0.0 0.0.0.63
 20 permit 10.101.8.64 0.0.0.63
 30 permit 10.101.9.64 0.0.0.63
 40 permit 10.101.10.64 0.0.0.63
 50 permit 10.101.11.64 0.0.0.63
exit
interface GigabitEthernet0/1.110
 ip nat inside
interface GigabitEthernet0/2
 ip nat inside
interface GigabitEthernet0/0
 ip nat outside
exit
ip nat inside source list NAT-ALLOW interface GigabitEthernet0/0 overload
end
copy running-config startup-config
```

**Mengapa Gi0/2 juga `inside`:** lalu lintas WiFi gerai datang ke R-HQ lewat R-WAN di Gi0/2. Jika hanya Gi0/1.110 yang ditandai, WiFi gerai tidak akan di-NAT.

### Verifikasi Tahap 5

1. Dari PC-Admin-HQ: `ping 198.51.100.2` harus berhasil. Buka Web Browser ke `http://web.internet.test` atau `http://198.51.100.2`, halaman "Server Internet" harus tampil.
2. Di R-HQ: `show ip nat translations` harus menampilkan terjemahan dari 10.101.0.x ke 203.0.115.2. Juga `show ip nat statistics`.
3. Pengujian WiFi gerai dilakukan di Tahap 8.

Simpan `proyek-tim-01-tahap5.pkt`.

---

## 7. Tahap 6: ACL

Semua ACL gerai dipasang **inbound pada subinterface** (titik terdekat sumber lalu lintas). Pasang satu per satu, uji, lalu lanjut. ACL bersifat stateless sehingga balasan harus diizinkan eksplisit (`established` untuk TCP, `echo-reply` untuk ICMP). Urutan baris menentukan hasil: kecocokan pertama menang, dan ada implicit deny di akhir.

### 7.1 R-G1 (10.101.8.x)

```
enable
configure terminal
ip access-list extended KASIR-IN
 10 permit udp any eq 68 any eq 67
 20 permit udp 10.101.8.0 0.0.0.15 host 10.101.0.66 eq 53
 30 permit tcp 10.101.8.0 0.0.0.15 host 10.101.0.66 eq 53
 40 permit tcp 10.101.8.0 0.0.0.15 host 10.101.0.67 eq 443
 50 permit tcp 10.101.8.0 0.0.0.15 10.101.0.0 0.0.0.63 established
 55 permit icmp 10.101.8.0 0.0.0.15 10.101.0.0 0.0.0.63 echo-reply
 60 deny ip any any log
exit
ip access-list extended GUDANG-IN
 10 permit udp any eq 68 any eq 67
 20 permit udp 10.101.8.16 0.0.0.15 host 10.101.0.66 eq 53
 30 permit tcp 10.101.8.16 0.0.0.15 host 10.101.0.66 eq 53
 40 permit tcp 10.101.8.16 0.0.0.15 host 10.101.0.68 eq 443
 50 permit tcp 10.101.8.16 0.0.0.15 10.101.0.0 0.0.0.63 established
 55 permit icmp 10.101.8.16 0.0.0.15 10.101.0.0 0.0.0.63 echo-reply
 60 deny ip any any log
exit
ip access-list extended WIFI-IN
 10 permit udp any eq 68 any eq 67
 20 permit udp 10.101.8.64 0.0.0.63 host 10.101.0.66 eq 53
 30 permit tcp 10.101.8.64 0.0.0.63 host 10.101.0.66 eq 53
 40 deny ip 10.101.8.64 0.0.0.63 10.101.0.0 0.0.255.255 log
 50 permit ip 10.101.8.64 0.0.0.63 any
exit
interface GigabitEthernet0/0.210
 ip access-group KASIR-IN in
interface GigabitEthernet0/0.220
 ip access-group GUDANG-IN in
interface GigabitEthernet0/0.230
 ip access-group WIFI-IN in
end
copy running-config startup-config
```

### 7.2 R-G2 (10.101.9.x)

```
enable
configure terminal
ip access-list extended KASIR-IN
 10 permit udp any eq 68 any eq 67
 20 permit udp 10.101.9.0 0.0.0.15 host 10.101.0.66 eq 53
 30 permit tcp 10.101.9.0 0.0.0.15 host 10.101.0.66 eq 53
 40 permit tcp 10.101.9.0 0.0.0.15 host 10.101.0.67 eq 443
 50 permit tcp 10.101.9.0 0.0.0.15 10.101.0.0 0.0.0.63 established
 55 permit icmp 10.101.9.0 0.0.0.15 10.101.0.0 0.0.0.63 echo-reply
 60 deny ip any any log
exit
ip access-list extended GUDANG-IN
 10 permit udp any eq 68 any eq 67
 20 permit udp 10.101.9.16 0.0.0.15 host 10.101.0.66 eq 53
 30 permit tcp 10.101.9.16 0.0.0.15 host 10.101.0.66 eq 53
 40 permit tcp 10.101.9.16 0.0.0.15 host 10.101.0.68 eq 443
 50 permit tcp 10.101.9.16 0.0.0.15 10.101.0.0 0.0.0.63 established
 55 permit icmp 10.101.9.16 0.0.0.15 10.101.0.0 0.0.0.63 echo-reply
 60 deny ip any any log
exit
ip access-list extended WIFI-IN
 10 permit udp any eq 68 any eq 67
 20 permit udp 10.101.9.64 0.0.0.63 host 10.101.0.66 eq 53
 30 permit tcp 10.101.9.64 0.0.0.63 host 10.101.0.66 eq 53
 40 deny ip 10.101.9.64 0.0.0.63 10.101.0.0 0.0.255.255 log
 50 permit ip 10.101.9.64 0.0.0.63 any
exit
interface GigabitEthernet0/0.210
 ip access-group KASIR-IN in
interface GigabitEthernet0/0.220
 ip access-group GUDANG-IN in
interface GigabitEthernet0/0.230
 ip access-group WIFI-IN in
end
copy running-config startup-config
```

### 7.3 R-G3 (10.101.10.x)

```
enable
configure terminal
ip access-list extended KASIR-IN
 10 permit udp any eq 68 any eq 67
 20 permit udp 10.101.10.0 0.0.0.15 host 10.101.0.66 eq 53
 30 permit tcp 10.101.10.0 0.0.0.15 host 10.101.0.66 eq 53
 40 permit tcp 10.101.10.0 0.0.0.15 host 10.101.0.67 eq 443
 50 permit tcp 10.101.10.0 0.0.0.15 10.101.0.0 0.0.0.63 established
 55 permit icmp 10.101.10.0 0.0.0.15 10.101.0.0 0.0.0.63 echo-reply
 60 deny ip any any log
exit
ip access-list extended GUDANG-IN
 10 permit udp any eq 68 any eq 67
 20 permit udp 10.101.10.16 0.0.0.15 host 10.101.0.66 eq 53
 30 permit tcp 10.101.10.16 0.0.0.15 host 10.101.0.66 eq 53
 40 permit tcp 10.101.10.16 0.0.0.15 host 10.101.0.68 eq 443
 50 permit tcp 10.101.10.16 0.0.0.15 10.101.0.0 0.0.0.63 established
 55 permit icmp 10.101.10.16 0.0.0.15 10.101.0.0 0.0.0.63 echo-reply
 60 deny ip any any log
exit
ip access-list extended WIFI-IN
 10 permit udp any eq 68 any eq 67
 20 permit udp 10.101.10.64 0.0.0.63 host 10.101.0.66 eq 53
 30 permit tcp 10.101.10.64 0.0.0.63 host 10.101.0.66 eq 53
 40 deny ip 10.101.10.64 0.0.0.63 10.101.0.0 0.0.255.255 log
 50 permit ip 10.101.10.64 0.0.0.63 any
exit
interface GigabitEthernet0/0.210
 ip access-group KASIR-IN in
interface GigabitEthernet0/0.220
 ip access-group GUDANG-IN in
interface GigabitEthernet0/0.230
 ip access-group WIFI-IN in
end
copy running-config startup-config
```

### 7.4 R-G4 (10.101.11.x)

```
enable
configure terminal
ip access-list extended KASIR-IN
 10 permit udp any eq 68 any eq 67
 20 permit udp 10.101.11.0 0.0.0.15 host 10.101.0.66 eq 53
 30 permit tcp 10.101.11.0 0.0.0.15 host 10.101.0.66 eq 53
 40 permit tcp 10.101.11.0 0.0.0.15 host 10.101.0.67 eq 443
 50 permit tcp 10.101.11.0 0.0.0.15 10.101.0.0 0.0.0.63 established
 55 permit icmp 10.101.11.0 0.0.0.15 10.101.0.0 0.0.0.63 echo-reply
 60 deny ip any any log
exit
ip access-list extended GUDANG-IN
 10 permit udp any eq 68 any eq 67
 20 permit udp 10.101.11.16 0.0.0.15 host 10.101.0.66 eq 53
 30 permit tcp 10.101.11.16 0.0.0.15 host 10.101.0.66 eq 53
 40 permit tcp 10.101.11.16 0.0.0.15 host 10.101.0.68 eq 443
 50 permit tcp 10.101.11.16 0.0.0.15 10.101.0.0 0.0.0.63 established
 55 permit icmp 10.101.11.16 0.0.0.15 10.101.0.0 0.0.0.63 echo-reply
 60 deny ip any any log
exit
ip access-list extended WIFI-IN
 10 permit udp any eq 68 any eq 67
 20 permit udp 10.101.11.64 0.0.0.63 host 10.101.0.66 eq 53
 30 permit tcp 10.101.11.64 0.0.0.63 host 10.101.0.66 eq 53
 40 deny ip 10.101.11.64 0.0.0.63 10.101.0.0 0.0.255.255 log
 50 permit ip 10.101.11.64 0.0.0.63 any
exit
interface GigabitEthernet0/0.210
 ip access-group KASIR-IN in
interface GigabitEthernet0/0.220
 ip access-group GUDANG-IN in
interface GigabitEthernet0/0.230
 ip access-group WIFI-IN in
end
copy running-config startup-config
```

**Mengapa baris 20 dan 30 WIFI-IN harus sebelum baris 40:** DNS 10.101.0.66 berada di dalam 10.101.0.0/16 yang ditolak baris 40. Jika baris 40 lebih dulu, paket DNS cocok dengan `deny` dan tidak pernah mencapai izin.

**Mengubah ACL yang sudah ada:** jangan ketik ulang dari atas. Masuk ke `ip access-list extended NAMA`, hapus baris dengan `no <nomor>`, lalu tambah dengan nomor urut yang sama. Contoh bila POS memakai TCP 8443: `no 40` lalu `40 permit tcp 10.101.8.0 0.0.0.15 host 10.101.0.67 eq 8443`.

### 7.5 ACL OUTSIDE-IN di R-HQ (sisi ISP)

```
enable
configure terminal
ip access-list extended OUTSIDE-IN
 10 deny ip 10.0.0.0 0.255.255.255 any
 20 permit tcp any any established
 30 permit udp any eq 53 any
 40 permit icmp any any echo-reply
 50 deny ip any any log
exit
interface GigabitEthernet0/0
 ip access-group OUTSIDE-IN in
end
copy running-config startup-config
```

Fungsi: baris 10 anti-spoofing (sumber privat dari luar), baris 20 sampai 40 hanya mengizinkan balasan atas permintaan dari dalam, baris 50 menolak sisanya. Tidak ada layanan internal yang dibuka ke internet dan tidak ada port forwarding.

### 7.6 Verifikasi Tahap 6

Di tiap router jalankan `show access-lists` lalu `show ip interface g0/0.210` (cek baris *Inbound access list is KASIR-IN*). Uji kebijakan penuh dilakukan di Tahap 10, tetapi lakukan uji cepat ini sekarang:

| Uji | Hasil |
| --- | --- |
| PC-Kasir-G1 buka `https://10.101.0.67` | Berhasil |
| PC-Kasir-G1 ping `10.101.0.68` | Gagal (counter baris 60 bertambah) |
| PC-Gudang-G1 buka `https://10.101.0.68` | Berhasil |
| PC-Admin-HQ ping ke PC-Kasir-G1 | Berhasil |

Jika Kasir atau Gudang kehilangan IP setelah ACL dipasang, periksa baris 10 (DHCP) pada ACL tersebut. Simpan `proyek-tim-01-tahap6.pkt`.

---

## 8. Tahap 7: SSH, MGMT-VTY, dan hardening

Akses pengelolaan hanya lewat **SSH** dan hanya dari VLAN Manajemen HQ (10.101.0.80/28). Telnet dimatikan.

### 8.1 SSH di seluruh router kecuali R-ISP

Jalankan blok yang sama di **R-HQ, R-WAN, R-G1, R-G2, R-G3, R-G4**. Hostname sudah diatur di Tahap 3, jadi tidak diulang. Urutan penting: domain name harus ada sebelum membuat RSA key.

```
enable
configure terminal
ip domain-name ritel.local
username admin secret Ritel#2026
enable secret Ritel#Enable
crypto key generate rsa modulus 1024
ip ssh version 2
ip access-list standard MGMT-VTY
 10 permit 10.101.0.80 0.0.0.15
 20 deny any log
exit
line vty 0 4
 transport input ssh
 login local
 access-class MGMT-VTY in
exit
service password-encryption
banner motd #Akses terbatas. Hanya personel berwenang.#
end
copy running-config startup-config
```

Jika `crypto key generate rsa` meminta jumlah bit, ketik `1024`. R-ISP berada di luar domain pengelolaan dan tidak dijangkau dari HQ (tidak ada rute ke 10.101.0.0/16), jadi cukup diamankan lokal dengan `enable secret Ritel#Enable`, `service password-encryption`, dan `banner motd`.

### 8.2 Hardening switch

Matikan port yang tidak dipakai agar tidak bisa dipakai untuk colokan liar.

**SW-HQ**

```
enable
configure terminal
enable secret Ritel#Enable
service password-encryption
vlan 999
 name UNUSED
exit
interface range FastEthernet0/6 - 24 , GigabitEthernet0/2
 switchport mode access
 switchport access vlan 999
 shutdown
banner motd #Akses terbatas. Hanya personel berwenang.#
end
copy running-config startup-config
```

**SW-G1 sampai SW-G4 (blok sama di keempatnya)**

```
enable
configure terminal
enable secret Ritel#Enable
service password-encryption
vlan 999
 name UNUSED
exit
interface range FastEthernet0/5 - 24 , GigabitEthernet0/2
 switchport mode access
 switchport access vlan 999
 shutdown
banner motd #Akses terbatas. Hanya personel berwenang.#
end
copy running-config startup-config
```

### 8.3 Verifikasi Tahap 7

1. Di router: `show ip ssh` harus menampilkan *SSH Enabled - version 2.0*.
2. Dari **PC-Mgmt-HQ** (Desktop > Command Prompt): `ssh -l admin 10.101.8.254`. Masukkan password `Ritel#2026`, prompt `R-G1>` harus muncul. Ulangi untuk loopback 10.101.9.254, 10.101.10.254, 10.101.11.254, 10.101.0.254 (R-HQ), dan 10.101.0.253 (R-WAN).
3. Dari **PC-Admin-HQ** atau **Laptop-Mgmt-G1**: perintah SSH yang sama harus **gagal** (ditolak MGMT-VTY). Dari PC-Mgmt-HQ, `telnet 10.101.8.254` juga harus gagal.

Simpan `proyek-tim-01-tahap7.pkt`.

---

## 9. Tahap 8: Wireless

### 9.1 Access Point

Buka tiap AP, tab **Config > Port 1** (radio), lalu isi:

| AP | SSID | Channel | Authentication | Passphrase | Encryption |
| --- | --- | --- | --- | --- | --- |
| AP-G1 | RITEL-G1-GUEST | 1 | WPA2-PSK | G1Guest2026 | AES |
| AP-G2 | RITEL-G2-GUEST | 6 | WPA2-PSK | G2Guest2026 | AES |
| AP-G3 | RITEL-G3-GUEST | 11 | WPA2-PSK | G3Guest2026 | AES |
| AP-G4 | RITEL-G4-GUEST | 1 | WPA2-PSK | G4Guest2026 | AES |

Channel 1, 6, dan 11 adalah tiga channel 2,4 GHz yang tidak saling tumpang tindih. Channel 1 dipakai ulang di Gerai 4 karena lokasi gerai terpisah secara geografis. AP tersambung ke port VLAN 230 (Fa0/4) di SW-Gn, sudah diatur di Tahap 2.

### 9.2 HP pelanggan

Pada tiap HP-Pelanggan-Gn:

1. Tab **Config > Wireless0**: SSID sesuai gerai, Authentication **WPA2-PSK**, isi passphrase, Encryption AES.
2. Tab **Desktop > IP Configuration**: pilih **DHCP**.
3. Tempatkan HP di dekat AP gerainya agar asosiasi berhasil.

### 9.3 Verifikasi Tahap 8

- HP mendapat IP dari pool Gn-WiFi (10.101.(7+n).66 sampai .126), gateway 10.101.(7+n).65, DNS 10.101.0.66.
- Dari HP: ping `198.51.100.2` berhasil, dan browser ke `http://web.internet.test` menampilkan Server Internet.
- Dari HP: ping atau buka `https://10.101.0.67`, `https://10.101.0.68`, dan ping PC internal harus **gagal** (WIFI-IN baris 40).
- Di R-HQ: `show ip nat translations` menampilkan sumber WiFi (10.101.x.66 dan seterusnya) diterjemahkan ke 203.0.115.2.

Simpan `proyek-tim-01-tahap8.pkt`.

---

## 10. Tahap 9: IPv6 pada VLAN 110 dan 120

IPv6 hanya untuk dua segmen HQ. Pola: `2001:db8:101:<VLAN>::/64`, gateway `::1`.

**R-HQ**

```
enable
configure terminal
ipv6 unicast-routing
interface GigabitEthernet0/1.110
 ipv6 address 2001:db8:101:110::1/64
interface GigabitEthernet0/1.120
 ipv6 address 2001:db8:101:120::1/64
end
copy running-config startup-config
```

**Host (tambahan di samping IPv4)**

| Perangkat | Menu | IPv6 | Gateway |
| --- | --- | --- | --- |
| PC-Admin-HQ | Desktop > IP Configuration > IPv6 Configuration > Static | 2001:db8:101:110::10/64 | 2001:db8:101:110::1 |
| Server-POS | Config > FastEthernet0 > IPv6 Address (atau Desktop > IP Configuration) | 2001:db8:101:120::67/64 | 2001:db8:101:120::1 |

**Verifikasi:** di R-HQ `show ipv6 interface brief` harus memuat kedua alamat `::1`. Dari PC-Admin-HQ: `ping 2001:db8:101:120::67` harus berhasil. Simpan `proyek-tim-01-tahap9.pkt`.

---

## 11. Tahap 10: Pengujian akhir dan dokumentasi

Setiap baris matriks kebijakan harus **terbukti** lewat uji nyata. Gunakan Command Prompt PC (`ping`, `tracert`, `ipconfig`) dan Web Browser. Setelah uji gagal yang diharapkan, cek `show access-lists` di router terkait dan pastikan counter baris `deny` bertambah.

### 11.1 Konektivitas dasar

| No | Dari | Ke | Hasil |
| --- | --- | --- | --- |
| 1 | R-HQ | 10.101.255.2 | Berhasil |
| 2 | R-WAN | 10.101.255.6, .10, .14, .18 | Berhasil |
| 3 | R-G1 | 10.101.255.1 dengan `source Loopback0` | Berhasil (tanpa source: gagal, normal) |
| 4 | R-HQ | 203.0.115.1 | Berhasil |
| 5 | PC-Kasir-G1 | `ipconfig` | IP 10.101.8.2 sampai .14, gateway 10.101.8.1, DNS 10.101.0.66 |
| 6 | PC-Admin-HQ | `ipconfig` | IP 10.101.0.2 sampai .62, gateway 10.101.0.1 |

### 11.2 Uji kebijakan

| No | Dari | Ke | Protokol | Hasil | Matriks |
| --- | --- | --- | --- | --- | --- |
| 1 | PC-Kasir-G1 | Server-POS | HTTPS (https://pos.ritel.local) | Berhasil | 1 |
| 2 | PC-Kasir-G1 | Server-Inventaris | HTTPS / ping | Gagal | 3 |
| 3 | PC-Kasir-G1 | Server-Internet | Ping / web | Gagal | 3 |
| 4 | PC-Kasir-G1 | PC-Gudang-G1 | Ping | Gagal | 3 |
| 5 | PC-Kasir-G1 | `nslookup pos.ritel.local` | DNS UDP 53 | Berhasil (resolve) | 2 |
| 6 | PC-Gudang-G1 | Server-Inventaris | HTTPS | Berhasil | 4 |
| 7 | PC-Gudang-G1 | Server-POS | HTTPS / ping | Gagal | 6 |
| 8 | PC-Admin-HQ | PC-Kasir-G1 / PC-Gudang-G1 | Ping | Berhasil (echo-reply diizinkan) | 10, 11 |
| 9 | PC-Kasir-G1 | PC-Admin-HQ | Ping (dimulai Kasir) | Gagal | 3 |
| 10 | HP-Pelanggan-G1 | Server-Internet | Web / ping | Berhasil | 9 |
| 11 | HP-Pelanggan-G1 | Server-POS / Inventaris / PC internal | Ping / web | Gagal | 8 |
| 12 | HP-Pelanggan-G1 | DNS 10.101.0.66 | DNS | Berhasil | 7 |
| 13 | PC-Admin-HQ | Server-Internet | Web / ping | Berhasil (NAT) | 16 |
| 14 | Server-Internet | Alamat 10.101.x.x | Ping | Gagal | 15 |
| 15 | PC-Mgmt-HQ | Loopback seluruh router | SSH | Berhasil | 12 |
| 16 | PC-Admin-HQ | Loopback router mana pun | SSH | Gagal | 13 |
| 17 | PC-Mgmt-HQ | Router mana pun | Telnet | Gagal | 14 |
| 18 | Laptop-Mgmt-G1 | Loopback router | SSH | Gagal (bukan Manajemen HQ) | 13 |

Ulangi uji 1 sampai 13 untuk Gerai 2, 3, dan 4 (ganti PC dan HP sesuai gerai).

### 11.3 Uji routing, NAT, dan pertumbuhan

- `show ip route` di R-HQ: satu entri `S 10.101.8.0/21 [1/0] via 10.101.255.2` dan tidak ada empat rute /24 gerai.
- `show ip nat translations` setelah HP atau PC-Admin mengakses Server-Internet: terjemahan ke 203.0.115.2 muncul.
- `show access-lists` di R-G1: counter baris `deny` KASIR-IN bertambah setelah uji 2, 3, dan 4.
- `tracert 10.101.0.67` dari PC-Kasir-G1: urutan hop R-G1, R-WAN, R-HQ, server.
- Ping `10.101.12.1` dari PC-Admin-HQ harus berakhir *Destination unreachable*, bukan berputar sampai TTL habis (bukti rute Null0 bekerja).
- Uji #3 dan #9 dll. yang melibatkan Kasir ke gateway sendiri (`ping 10.101.8.1`) akan ditolak. Itu perilaku yang diharapkan karena KASIR-IN tidak mengizinkan ICMP request.

### 11.4 Dokumentasi as-built

1. Simpan `proyek-tim-01.pkt` (hasil akhir) dan salinan per tahap.
2. Simpan konfigurasi setiap perangkat (`show running-config`) ke berkas teks.
3. Tangkap layar: topologi, `show ip route` R-HQ, `show ip nat translations`, `show access-lists` setiap router gerai, dan hasil uji pada tabel 11.2.
4. Catat keterbatasan yang diterima: ACL stateless (baris `established` bisa dimanfaatkan paket ACK buatan), titik kegagalan tunggal di R-HQ, R-WAN, dan tiap link WAN, serta VLAN Manajemen gerai tanpa ACL (sesuai jawaban dosen "bebas").

---

## 12. Troubleshooting

Urutan diagnosis: (1) Layer 1: kabel, lampu link, modul, status interface. (2) Layer 2: VLAN, access/trunk, `show mac address-table`. (3) Layer 3 lokal: IP, mask, gateway. (4) Layer 3 jarak jauh: tabel rute dua arah, ping router ke router, traceroute. (5) Layanan dan kebijakan: DHCP/DNS, NAT, ACL, SSH.

| Gejala | Kemungkinan penyebab | Perbaikan |
| --- | --- | --- |
| Interface serial tidak muncul | HWIC-2T belum terpasang atau dipasang saat router menyala | Matikan router, pasang modul, hidupkan; cek `show ip interface brief` |
| Serial up/down atau down/down | Sisi DCE belum diberi clock rate, atau kabel DCE terbalik | Pastikan R-WAN sisi DCE, tambahkan `clock rate 64000` dan `no shutdown` di kedua ujung |
| Interface administratively down | Belum `no shutdown` | Masuk interface, jalankan `no shutdown` |
| Klien tidak dapat IP / APIPA 169.254.x.x | Helper-address salah, nama atau network pool tidak cocok, ACL memblokir DHCP, service DHCP Off | `show run \| include helper`, cek pool, baris 10 ACL, status service DHCP, ping 10.101.0.66 dari router gerai |
| Subinterface tidak aktif | G0/0 shutdown atau trunk switch belum aktif | `no shutdown` di G0/0; `show interfaces trunk` |
| Host satu VLAN tidak bisa ke gateway | Port di VLAN salah, VLAN belum dibuat, ID dot1Q tidak cocok | `show vlan brief`; cocokkan ID `encapsulation dot1Q` |
| Ping lintas WAN berhasil sepihak | Rute balik tidak ada | Periksa rute ringkasan di R-HQ dan rute /24 di R-WAN |
| WiFi tidak bisa ke internet | NAT inside/outside tertukar, NAT-ALLOW kurang subnet, Gi0/2 belum `ip nat inside`, OUTSIDE-IN memblokir balasan | `show ip nat statistics`, `show access-lists` |
| Kasir tetap bisa ke Inventaris | ACL belum dipasang atau salah arah/subinterface | `show ip interface g0/0.210` lihat *Inbound access list* |
| Semua lalu lintas Kasir terblokir | Baris 10 sampai 40 salah ketik atau salah wildcard | Lihat counter `show access-lists KASIR-IN` |
| SSH ditolak dari PC-Mgmt-HQ | Tidak ada RSA key, domain belum diatur, rute ke loopback belum ada | `show ip ssh`; ping loopback dari PC-Mgmt-HQ lebih dulu |
| Nama domain tidak ter-resolve | DNS Off atau record A belum dibuat | Cek Services > DNS; uji dengan IP langsung |
| Paket ke blok cadangan berputar | Rute Null0 belum ada | `ip route 10.101.12.0 255.255.252.0 Null0` di R-WAN |

---

## 13. Bonus: menambah Gerai 5 (bukti desain bisa tumbuh)

Gerai 5 memakai 10.101.12.0/24 (Kasir .0/28, Gudang .16/28, Manajemen .32/28, WiFi .64/26) dan link WAN 10.101.255.20/30 (R-WAN .21, R-G5 .22). Yang perlu diubah:

- **R-HQ: tidak ada perubahan routing**, karena rute ringkasan 10.101.8.0/21 sudah mencakupnya. Cukup tambah baris WiFi G5 (`50`-lanjutan, misalnya `60 permit 10.101.12.64 0.0.0.63`) pada ACL standard `NAT-ALLOW`.
- **R-WAN:** tambah interface serial baru dan `ip route 10.101.12.0 255.255.255.0 10.101.255.22`. Rute Null0 /22 boleh dibiarkan karena rute /24 lebih spesifik dan menang (longest prefix match).
- **Router dan switch gerai 5:** salin template Gerai 1 dengan oktet ketiga 12, tambahkan pool `G5-*` di server DHCP, dan SSID baru.

---

## 14. Checklist akhir

- Topologi 38 perangkat + 6 modul HWIC-2T, semua kabel sesuai tabel.
- Semua VLAN, trunk, dan IP manajemen switch benar.
- Semua router saling terhubung; R-HQ hanya punya **satu** rute ke gerai (/21).
- DHCP/DNS terpusat bekerja untuk Admin, Kasir, Gudang, dan WiFi.
- NAT overload hanya untuk Admin HQ dan WiFi.
- 18 uji kebijakan lulus pada keempat gerai, counter ACL terbukti.
- SSH hanya dari VLAN Manajemen HQ; Telnet mati.
- IPv6 VLAN 110 dan 120 saling ping.
- File `proyek-tim-01.pkt`, konfigurasi, dan screenshot terarsip.

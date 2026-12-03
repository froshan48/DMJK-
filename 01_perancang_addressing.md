# Peran 1 — Perancang Addressing

**Proyek:** Implementasi Jaringan Ritel Multi-Cabang  
**Skenario:** D, Tim 01  
**Platform:** Cisco Packet Tracer  
**Blok alamat utama:** `10.101.0.0/16`

## 1. Tujuan dan ruang lingkup

Perancang Addressing bertanggung jawab merancang pembagian alamat IP untuk seluruh lokasi, menentukan VLAN dan subnet, serta menjaga agar skema alamat konsisten dan mudah dikembangkan. Peran ini juga menyusun dokumentasi *as-built* yang mencatat konfigurasi alamat aktual setelah implementasi.

Tanggung jawab:
1. Menyusun VLSM untuk HQ, empat gerai, dan link WAN.
2. Menentukan VLAN, nama, lokasi, dan fungsi setiap segmen.
3. Menentukan alamat network, subnet mask, gateway, rentang host, dan alamat statis.
4. Menyediakan tabel referensi alamat bagi anggota tim lain.
5. Memeriksa kesesuaian konfigurasi aktual dengan rancangan.

## 2. Prinsip perancangan

- Seluruh alamat privat internal menggunakan blok `10.101.0.0/16`.
- Subnet dibuat sesuai kebutuhan perangkat dan fungsi jaringan.
- Setiap VLAN memiliki subnet dan gateway tersendiri.
- Link point-to-point WAN menggunakan `/30`.
- Loopback router menggunakan `/32`.
- Server dan perangkat manajemen menggunakan alamat statis.
- Klien Admin, Kasir, Gudang, dan WiFi menggunakan DHCP sesuai pool masing-masing.

## 3. Rencana VLSM

### 3.1 HQ

| VLAN | Nama | Network | Prefix | Subnet mask | Gateway | Rentang host |
|---:|---|---|---:|---|---|---|
| 110 | ADMIN | `10.101.0.0` | /26 | `255.255.255.192` | `10.101.0.1` | `10.101.0.2–10.101.0.62` |
| 120 | SERVER | `10.101.0.64` | /28 | `255.255.255.240` | `10.101.0.65` | `10.101.0.66–10.101.0.78` |
| 199 | MGMT | `10.101.0.80` | /28 | `255.255.255.240` | `10.101.0.81` | `10.101.0.82–10.101.0.94` |

Alamat statis HQ:

| Perangkat | Alamat IP | Fungsi |
|---|---|---|
| Server-DHCP-DNS | `10.101.0.66/28` | DHCP dan DNS |
| Server-POS | `10.101.0.67/28` | Layanan POS |
| Server-Inventaris | `10.101.0.68/28` | Layanan inventaris |
| SW-HQ | `10.101.0.82/28` | Manajemen switch |
| PC-Mgmt-HQ | `10.101.0.83/28` | Komputer manajemen |
| R-HQ Loopback0 | `10.101.0.254/32` | Identitas router |
| R-WAN Loopback0 | `10.101.0.253/32` | Identitas router WAN |

### 3.2 Pola subnet setiap gerai

Setiap gerai menggunakan blok `/24` dengan pola subnet yang sama:

| VLAN | Nama | Network relatif | Prefix | Subnet mask | Gateway relatif |
|---:|---|---|---:|---|---|
| 210 | KASIR | `10.101.X.0` | /28 | `255.255.255.240` | `10.101.X.1` |
| 220 | GUDANG | `10.101.X.16` | /28 | `255.255.255.240` | `10.101.X.17` |
| 299 | MGMT | `10.101.X.32` | /28 | `255.255.255.240` | `10.101.X.33` |
| 230 | WIFI-PELANGGAN | `10.101.X.64` | /26 | `255.255.255.192` | `10.101.X.65` |

`X` adalah oktet ketiga sesuai nomor gerai: Gerai 1 = 8, Gerai 2 = 9, Gerai 3 = 10, Gerai 4 = 11.

| Gerai | Kasir | Gudang | Manajemen | WiFi pelanggan | Loopback router |
|---|---|---|---|---|---|
| 1 | `10.101.8.0/28` | `10.101.8.16/28` | `10.101.8.32/28` | `10.101.8.64/26` | `10.101.8.254/32` |
| 2 | `10.101.9.0/28` | `10.101.9.16/28` | `10.101.9.32/28` | `10.101.9.64/26` | `10.101.9.254/32` |
| 3 | `10.101.10.0/28` | `10.101.10.16/28` | `10.101.10.32/28` | `10.101.10.64/26` | `10.101.10.254/32` |
| 4 | `10.101.11.0/28` | `10.101.11.16/28` | `10.101.11.32/28` | `10.101.11.64/26` | `10.101.11.254/32` |

Alamat statis manajemen gerai:

| Perangkat | IP | Gateway |
|---|---|---|
| SW-G1 | `10.101.8.34/28` | `10.101.8.33` |
| Laptop-Mgmt-G1 | `10.101.8.35/28` | `10.101.8.33` |
| SW-G2 | `10.101.9.34/28` | `10.101.9.33` |
| Laptop-Mgmt-G2 | `10.101.9.35/28` | `10.101.9.33` |
| SW-G3 | `10.101.10.34/28` | `10.101.10.33` |
| Laptop-Mgmt-G3 | `10.101.10.35/28` | `10.101.10.33` |
| SW-G4 | `10.101.11.34/28` | `10.101.11.33` |
| Laptop-Mgmt-G4 | `10.101.11.35/28` | `10.101.11.33` |

### 3.3 WAN dan alamat publik simulasi

| Link | Network | Alamat sisi pertama | Alamat sisi kedua | Prefix |
|---|---|---|---|---:|
| R-HQ — R-WAN | `10.101.255.0` | R-HQ `10.101.255.1` | R-WAN `10.101.255.2` | /30 |
| R-WAN — R-G1 | `10.101.255.4` | R-WAN `.5` | R-G1 `.6` | /30 |
| R-WAN — R-G2 | `10.101.255.8` | R-WAN `.9` | R-G2 `.10` | /30 |
| R-WAN — R-G3 | `10.101.255.12` | R-WAN `.13` | R-G3 `.14` | /30 |
| R-WAN — R-G4 | `10.101.255.16` | R-WAN `.17` | R-G4 `.18` | /30 |

| Segmen publik simulasi | Alamat |
|---|---|
| R-ISP G0/1 | `203.0.115.1/29` |
| R-HQ G0/0 | `203.0.115.2/29` |
| R-ISP G0/0 | `198.51.100.1/29` |
| Server-Internet | `198.51.100.2/29` |

### 3.4 IPv6

IPv6 hanya diterapkan pada dua VLAN HQ:

| VLAN | Prefix | Gateway | Host yang dicontohkan |
|---:|---|---|---|
| 110 ADMIN | `2001:db8:101:110::/64` | `2001:db8:101:110::1` | PC-Admin-HQ `2001:db8:101:110::10/64` |
| 120 SERVER | `2001:db8:101:120::/64` | `2001:db8:101:120::1` | Server-POS `2001:db8:101:120::67/64` |

## 4. Rencana VLAN

| VLAN | Nama | Lokasi | Penggunaan | Metode alamat |
|---:|---|---|---|---|
| 110 | ADMIN | HQ | Administrasi | DHCP |
| 120 | SERVER | HQ | Server DHCP/DNS, POS, Inventaris | Statis |
| 199 | MGMT | HQ | Manajemen jaringan | Statis |
| 210 | KASIR | Gerai 1–4 | Komputer kasir | DHCP |
| 220 | GUDANG | Gerai 1–4 | Komputer gudang | DHCP |
| 230 | WIFI-PELANGGAN | Gerai 1–4 | HP pelanggan | DHCP |
| 299 | MGMT | Gerai 1–4 | Switch dan laptop manajemen | Statis |
| 999 | UNUSED | Switch | Port yang tidak digunakan | Tidak digunakan |

## 5. Rencana DHCP

Semua pool menggunakan DNS `10.101.0.66`. Gateway tidak dimasukkan ke rentang alamat klien.

| Pool | Gateway | Start IP | Mask | Maksimum klien |
|---|---|---|---|---:|
| HQ-Administrasi | `10.101.0.1` | `10.101.0.2` | `255.255.255.192` | 61 |
| G1-Kasir | `10.101.8.1` | `10.101.8.2` | `255.255.255.240` | 13 |
| G1-Gudang | `10.101.8.17` | `10.101.8.18` | `255.255.255.240` | 13 |
| G1-WiFi | `10.101.8.65` | `10.101.8.66` | `255.255.255.192` | 61 |
| G2-Kasir | `10.101.9.1` | `10.101.9.2` | `255.255.255.240` | 13 |
| G2-Gudang | `10.101.9.17` | `10.101.9.18` | `255.255.255.240` | 13 |
| G2-WiFi | `10.101.9.65` | `10.101.9.66` | `255.255.255.192` | 61 |
| G3-Kasir | `10.101.10.1` | `10.101.10.2` | `255.255.255.240` | 13 |
| G3-Gudang | `10.101.10.17` | `10.101.10.18` | `255.255.255.240` | 13 |
| G3-WiFi | `10.101.10.65` | `10.101.10.66` | `255.255.255.192` | 61 |
| G4-Kasir | `10.101.11.1` | `10.101.11.2` | `255.255.255.240` | 13 |
| G4-Gudang | `10.101.11.17` | `10.101.11.18` | `255.255.255.240` | 13 |
| G4-WiFi | `10.101.11.65` | `10.101.11.66` | `255.255.255.192` | 61 |

## 6. Pemeriksaan dan verifikasi addressing

Pada switch:
```text
show vlan brief
show interfaces trunk
show ip interface brief
```

Pada router:
```text
show ip interface brief
show running-config
show ip route
```

Pada PC:
```text
ipconfig /all
```

Kriteria pemeriksaan:
- Setiap port access masuk VLAN yang benar.
- Gateway pada host sesuai subnet.
- Host DHCP memperoleh alamat dari pool lokasi dan VLAN yang benar.
- Alamat statis tidak bertabrakan dengan pool DHCP.
- Subinterface router menggunakan `encapsulation dot1Q` dengan VLAN ID yang sesuai.

## 7. Dokumentasi as-built

Setelah konfigurasi selesai, perancang addressing mengumpulkan:
1. Tabel IP aktual seluruh router, server, switch, PC manajemen, dan klien.
2. Tabel VLAN dan pemetaan port switch.
3. Perubahan dari rancangan awal beserta alasan.
4. Bukti `show vlan brief`, `show interfaces trunk`, dan `show ip interface brief`.
5. Diagram topologi final yang menampilkan subnet dan gateway.

**Catatan pengembangan:** tutorial menyediakan pola Gerai 5 pada blok `10.101.12.0/24`. Sebelum mengaktifkan Gerai 5, perbarui tabel alamat dan dokumentasi perangkat. Jangan mengubah subnet Gerai 1–4 tanpa koordinasi dengan peran routing, layanan, dan keamanan.

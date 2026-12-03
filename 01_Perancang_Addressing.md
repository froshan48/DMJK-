# Perancang Addressing

> **Fokus peran:** Menetapkan rancangan perangkat, VLAN, subnet, alamat IP, gateway, dan pemetaan port.

**Dokumen:** `01_Perancang_Addressing.md`  
**Urutan pengerjaan:** 1 dari 4

---

**Nama file yang disarankan:** `01_Perancang_Addressing.md`

## **1. Tujuan dokumen**

Perancang Addressing bertanggung jawab memastikan semua perangkat menggunakan alamat IP, subnet mask, gateway, dan VLAN yang benar. Dokumen ini menjadi acuan bagi tiga peran berikutnya.

Jangan mulai mengatur routing, DHCP, NAT, atau ACL sebelum tabel alamat pada dokumen ini dipahami. Kesalahan satu angka pada alamat IP dapat menyebabkan perangkat tidak bisa berkomunikasi meskipun kabel dan konfigurasi lainnya sudah benar.

## **2. Persiapan proyek di Cisco Packet Tracer**

### **2.1 Membuka proyek**

1. Jalankan Cisco Packet Tracer.
2. Pilih **File → New** jika akan membuat topologi dari awal.
3. Pilih **File → Save As**.
4. Simpan proyek dengan nama `proyek-tim-01.pkt`.
5. Pastikan file tersimpan di folder yang mudah ditemukan.
6. Setiap selesai satu tahap, simpan kembali proyek agar perubahan tidak hilang.

Jika topologi sudah dibuat, buka file topologi tersebut dan gunakan **Save As** untuk membuat salinan kerja.

### **2.2 Daftar seluruh perangkat**

Topologi menggunakan 38 perangkat utama dan 6 modul serial.

| Jenis        | Model          | Jumlah | Nama perangkat                                                  |
| ------------ | -------------- | ------ | --------------------------------------------------------------- |
| Router       | Cisco 2911     | 7      | R-ISP, R-HQ, R-WAN, R-G1, R-G2, R-G3, R-G4                      |
| Switch       | Cisco 2960     | 5      | SW-HQ, SW-G1, SW-G2, SW-G3, SW-G4                               |
| Server       | Server-PT      | 4      | Server-DHCP-DNS, Server-POS, Server-Inventaris, Server-Internet |
| Access Point | AccessPoint-PT | 4      | AP-G1, AP-G2, AP-G3, AP-G4                                      |
| PC           | PC-PT          | 10     | PC-Admin-HQ, PC-Mgmt-HQ, PC-Kasir-G1–G4, PC-Gudang-G1–G4        |
| Laptop       | Laptop-PT      | 4      | Laptop-Mgmt-G1–G4                                               |
| Smartphone   | Smartphone-PT  | 4      | HP-Pelanggan-G1–G4                                              |

### **2.3 Cara menambahkan perangkat**

Untuk menambahkan router, switch, server, PC, laptop, atau smartphone:

1. Lihat panel perangkat di bagian kiri bawah Packet Tracer.
2. Pilih kategori perangkat yang dibutuhkan.
3. Pilih model perangkat.
4. Klik area kerja untuk meletakkan perangkat.
5. Ulangi sampai jumlahnya sesuai tabel.

Contoh menambahkan router:

1. Pilih kategori **Network Devices**.
2. Pilih **Routers**.
3. Pilih **2911**.
4. Klik area kerja.
5. Ulangi sampai terdapat tujuh router.

Lakukan cara serupa untuk switch 2960, server, access point, PC, laptop, dan smartphone.

### **2.4 Memberi nama perangkat**

Nama perangkat harus sama dengan rancangan supaya tidak membingungkan ketika konfigurasi dan pengujian.

1. Klik perangkat.
2. Buka tab **Config**.
3. Cari bagian **Display Name**.
4. Isi nama perangkat sesuai tabel.
5. Tutup jendela perangkat.

Contoh:

- Router kantor pusat: `R-HQ`.
- Router pusat WAN: `R-WAN`.
- Router Gerai 1: `R-G1`.
- Switch Gerai 1: `SW-G1`.
- Server DHCP dan DNS: `Server-DHCP-DNS`.

Jangan hanya mengganti nama perangkat di tulisan topologi jika nama perangkat sebenarnya belum diubah.

## **3. Rancangan VLAN**

VLAN digunakan untuk membagi jaringan berdasarkan fungsi perangkat.

| VLAN | Nama           | Lokasi       | Fungsi                           | Pengalamatan    |
| ---- | -------------- | ------------ | -------------------------------- | --------------- |
| 110  | ADMIN          | HQ           | Komputer administrasi            | DHCP            |
| 120  | SERVER         | HQ           | Server DHCP/DNS, POS, Inventaris | Statis          |
| 199  | MGMT           | HQ           | Manajemen jaringan               | Statis          |
| 210  | KASIR          | Gerai 1–4    | Komputer kasir                   | DHCP            |
| 220  | GUDANG         | Gerai 1–4    | Komputer gudang                  | DHCP            |
| 230  | WIFI-PELANGGAN | Gerai 1–4    | HP pelanggan                     | DHCP            |
| 299  | MGMT           | Gerai 1–4    | Switch dan laptop manajemen      | Statis          |
| 999  | UNUSED         | Semua switch | Port yang tidak digunakan        | Tidak digunakan |

**Contoh sederhana:** PC kasir tidak boleh dimasukkan ke VLAN Gudang. Walaupun keduanya terhubung pada switch yang sama, VLAN membedakan jaringan logisnya.

## **4. Rancangan alamat IP HQ**

Blok alamat privat utama adalah `10.101.0.0/16`.

| VLAN       | Network       | Prefix | Subnet mask       | Gateway       | Rentang host              |
| ---------- | ------------- | ------ | ----------------- | ------------- | ------------------------- |
| 110 ADMIN  | `10.101.0.0`  | /26    | `255.255.255.192` | `10.101.0.1`  | `10.101.0.2–10.101.0.62`  |
| 120 SERVER | `10.101.0.64` | /28    | `255.255.255.240` | `10.101.0.65` | `10.101.0.66–10.101.0.78` |
| 199 MGMT   | `10.101.0.80` | /28    | `255.255.255.240` | `10.101.0.81` | `10.101.0.82–10.101.0.94` |

### **4.1 Alamat statis HQ**

| Perangkat         | Alamat IP      | Subnet mask       | Gateway       | Fungsi             |
| ----------------- | -------------- | ----------------- | ------------- | ------------------ |
| Server-DHCP-DNS   | `10.101.0.66`  | `255.255.255.240` | `10.101.0.65` | DHCP dan DNS       |
| Server-POS        | `10.101.0.67`  | `255.255.255.240` | `10.101.0.65` | Layanan POS        |
| Server-Inventaris | `10.101.0.68`  | `255.255.255.240` | `10.101.0.65` | Layanan inventaris |
| SW-HQ             | `10.101.0.82`  | `255.255.255.240` | `10.101.0.81` | Manajemen switch   |
| PC-Mgmt-HQ        | `10.101.0.83`  | `255.255.255.240` | `10.101.0.81` | Komputer manajemen |
| R-HQ Loopback0    | `10.101.0.254` | `/32`             | —             | Identitas router   |
| R-WAN Loopback0   | `10.101.0.253` | `/32`             | —             | Identitas router   |

## **5. Rancangan alamat IP empat gerai**

Setiap gerai menggunakan blok `/24`. Pola subnetnya sama, tetapi angka oktet ketiga berbeda.

| VLAN | Nama           | Network       | Prefix | Subnet mask       | Gateway       |
| ---- | -------------- | ------------- | ------ | ----------------- | ------------- |
| 210  | KASIR          | `10.101.X.0`  | /28    | `255.255.255.240` | `10.101.X.1`  |
| 220  | GUDANG         | `10.101.X.16` | /28    | `255.255.255.240` | `10.101.X.17` |
| 299  | MGMT           | `10.101.X.32` | /28    | `255.255.255.240` | `10.101.X.33` |
| 230  | WIFI-PELANGGAN | `10.101.X.64` | /26    | `255.255.255.192` | `10.101.X.65` |

Nilai `X`:

- Gerai 1: `8`.
- Gerai 2: `9`.
- Gerai 3: `10`.
- Gerai 4: `11`.

### **5.1 Tabel lengkap subnet setiap gerai**

| Gerai | Kasir            | Gudang            | Manajemen         | WiFi pelanggan    | Loopback router    |
| ----- | ---------------- | ----------------- | ----------------- | ----------------- | ------------------ |
| G1    | `10.101.8.0/28`  | `10.101.8.16/28`  | `10.101.8.32/28`  | `10.101.8.64/26`  | `10.101.8.254/32`  |
| G2    | `10.101.9.0/28`  | `10.101.9.16/28`  | `10.101.9.32/28`  | `10.101.9.64/26`  | `10.101.9.254/32`  |
| G3    | `10.101.10.0/28` | `10.101.10.16/28` | `10.101.10.32/28` | `10.101.10.64/26` | `10.101.10.254/32` |
| G4    | `10.101.11.0/28` | `10.101.11.16/28` | `10.101.11.32/28` | `10.101.11.64/26` | `10.101.11.254/32` |

### **5.2 Alamat manajemen perangkat gerai**

| Perangkat      | IP             | Subnet mask       | Gateway        |
| -------------- | -------------- | ----------------- | -------------- |
| SW-G1          | `10.101.8.34`  | `255.255.255.240` | `10.101.8.33`  |
| Laptop-Mgmt-G1 | `10.101.8.35`  | `255.255.255.240` | `10.101.8.33`  |
| SW-G2          | `10.101.9.34`  | `255.255.255.240` | `10.101.9.33`  |
| Laptop-Mgmt-G2 | `10.101.9.35`  | `255.255.255.240` | `10.101.9.33`  |
| SW-G3          | `10.101.10.34` | `255.255.255.240` | `10.101.10.33` |
| Laptop-Mgmt-G3 | `10.101.10.35` | `255.255.255.240` | `10.101.10.33` |
| SW-G4          | `10.101.11.34` | `255.255.255.240` | `10.101.11.33` |
| Laptop-Mgmt-G4 | `10.101.11.35` | `255.255.255.240` | `10.101.11.33` |

## **6. Pemetaan kabel dan port**

Pemetaan port berikut harus dipakai oleh anggota tim saat memasang kabel.

### **6.1 HQ dan koneksi internet**

| Perangkat A       | Port A | Perangkat B | Port B | Kabel            |
| ----------------- | ------ | ----------- | ------ | ---------------- |
| Server-Internet   | Fa0    | R-ISP       | G0/0   | Cross-Over       |
| R-ISP             | G0/1   | R-HQ        | G0/0   | Cross-Over       |
| R-HQ              | G0/1   | SW-HQ       | G0/1   | Straight-Through |
| R-HQ              | G0/2   | R-WAN       | G0/0   | Cross-Over       |
| PC-Admin-HQ       | Fa0    | SW-HQ       | Fa0/1  | Straight-Through |
| Server-DHCP-DNS   | Fa0    | SW-HQ       | Fa0/2  | Straight-Through |
| Server-POS        | Fa0    | SW-HQ       | Fa0/3  | Straight-Through |
| Server-Inventaris | Fa0    | SW-HQ       | Fa0/4  | Straight-Through |
| PC-Mgmt-HQ        | Fa0    | SW-HQ       | Fa0/5  | Straight-Through |

### **6.2 Koneksi serial WAN**

| R-WAN  | Router gerai | Kabel      |
| ------ | ------------ | ---------- |
| S0/0/0 | R-G1 S0/0/0  | Serial DCE |
| S0/0/1 | R-G2 S0/0/0  | Serial DCE |
| S0/1/0 | R-G3 S0/0/0  | Serial DCE |
| S0/1/1 | R-G4 S0/0/0  | Serial DCE |

Pilih R-WAN lebih dahulu saat memasang kabel Serial DCE supaya sisi DCE berada di R-WAN.

### **6.3 Koneksi perangkat setiap gerai**

| Perangkat       | Port perangkat | Switch gerai | Port switch | VLAN     |
| --------------- | -------------- | ------------ | ----------- | -------- |
| Router R-Gn     | G0/0           | SW-Gn        | Gi0/1       | Trunk    |
| PC-Kasir-Gn     | Fa0            | SW-Gn        | Fa0/1       | 210      |
| PC-Gudang-Gn    | Fa0            | SW-Gn        | Fa0/2       | 220      |
| Laptop-Mgmt-Gn  | Fa0            | SW-Gn        | Fa0/3       | 299      |
| AP-Gn           | Port 0         | SW-Gn        | Fa0/4       | 230      |
| HP-Pelanggan-Gn | Wireless       | AP-Gn        | —           | Nirkabel |

`Gn` berarti nomor gerai, misalnya G1, G2, G3, atau G4.

## **7. IP link WAN dan alamat publik**

| Link   | Perangkat | Interface | IP              | Subnet mask       |
| ------ | --------- | --------- | --------------- | ----------------- |
| HQ–WAN | R-HQ      | G0/2      | `10.101.255.1`  | `255.255.255.252` |
| HQ–WAN | R-WAN     | G0/0      | `10.101.255.2`  | `255.255.255.252` |
| WAN–G1 | R-WAN     | S0/0/0    | `10.101.255.5`  | `255.255.255.252` |
| WAN–G1 | R-G1      | S0/0/0    | `10.101.255.6`  | `255.255.255.252` |
| WAN–G2 | R-WAN     | S0/0/1    | `10.101.255.9`  | `255.255.255.252` |
| WAN–G2 | R-G2      | S0/0/0    | `10.101.255.10` | `255.255.255.252` |
| WAN–G3 | R-WAN     | S0/1/0    | `10.101.255.13` | `255.255.255.252` |
| WAN–G3 | R-G3      | S0/0/0    | `10.101.255.14` | `255.255.255.252` |
| WAN–G4 | R-WAN     | S0/1/1    | `10.101.255.17` | `255.255.255.252` |
| WAN–G4 | R-G4      | S0/0/0    | `10.101.255.18` | `255.255.255.252` |

Jaringan publik simulasi:

| Perangkat       | Interface | IP             | Subnet mask       |
| --------------- | --------- | -------------- | ----------------- |
| R-ISP           | G0/1      | `203.0.115.1`  | `255.255.255.248` |
| R-HQ            | G0/0      | `203.0.115.2`  | `255.255.255.248` |
| R-ISP           | G0/0      | `198.51.100.1` | `255.255.255.248` |
| Server-Internet | Fa0       | `198.51.100.2` | `255.255.255.248` |

## **8. Pengaturan VLAN dan IP manajemen switch**

Bagian ini dikerjakan setelah perangkat dan kabel dipasang. Tujuannya memastikan setiap port switch masuk ke VLAN yang tepat.

### **8.1 SW-HQ**

Klik **SW-HQ → CLI**, tekan Enter, kemudian masukkan:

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
 description Server DHCP-DNS POS Inventaris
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

**Penjelasan:**

- `hostname SW-HQ`: memberi nama switch.
- `vlan 110`: membuat VLAN Administrasi.
- `switchport mode trunk`: membuat port membawa beberapa VLAN.
- `switchport mode access`: menetapkan port untuk satu VLAN.
- `interface Vlan199`: membuat interface virtual untuk pengelolaan switch.
- `ip default-gateway`: menentukan gateway switch.

### **8.2 SW-G1**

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

### **8.3 SW-G2**

Gunakan konfigurasi berikut:

```
enable
configure terminal
hostname SW-G2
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
 description Trunk ke R-G2
 switchport mode trunk
 switchport trunk allowed vlan 210,220,230,299

interface FastEthernet0/1
 description PC-Kasir-G2
 switchport mode access
 switchport access vlan 210

interface FastEthernet0/2
 description PC-Gudang-G2
 switchport mode access
 switchport access vlan 220

interface FastEthernet0/3
 description Laptop-Mgmt-G2
 switchport mode access
 switchport access vlan 299

interface FastEthernet0/4
 description AP-G2
 switchport mode access
 switchport access vlan 230
exit

interface Vlan299
 ip address 10.101.9.34 255.255.255.240
 no shutdown
exit

ip default-gateway 10.101.9.33

end
copy running-config startup-config
```

### **8.4 SW-G3**

```
enable
configure terminal
hostname SW-G3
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
 description Trunk ke R-G3
 switchport mode trunk
 switchport trunk allowed vlan 210,220,230,299

interface FastEthernet0/1
 description PC-Kasir-G3
 switchport mode access
 switchport access vlan 210

interface FastEthernet0/2
 description PC-Gudang-G3
 switchport mode access
 switchport access vlan 220

interface FastEthernet0/3
 description Laptop-Mgmt-G3
 switchport mode access
 switchport access vlan 299

interface FastEthernet0/4
 description AP-G3
 switchport mode access
 switchport access vlan 230
exit

interface Vlan299
 ip address 10.101.10.34 255.255.255.240
 no shutdown
exit

ip default-gateway 10.101.10.33

end
copy running-config startup-config
```

### **8.5 SW-G4**

```
enable
configure terminal
hostname SW-G4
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
 description Trunk ke R-G4
 switchport mode trunk
 switchport trunk allowed vlan 210,220,230,299

interface FastEthernet0/1
 description PC-Kasir-G4
 switchport mode access
 switchport access vlan 210

interface FastEthernet0/2
 description PC-Gudang-G4
 switchport mode access
 switchport access vlan 220

interface FastEthernet0/3
 description Laptop-Mgmt-G4
 switchport mode access
 switchport access vlan 299

interface FastEthernet0/4
 description AP-G4
 switchport mode access
 switchport access vlan 230
exit

interface Vlan299
 ip address 10.101.11.34 255.255.255.240
 no shutdown
exit

ip default-gateway 10.101.11.33

end
copy running-config startup-config
```

### **8.6 Verifikasi seluruh switch**

Pada masing-masing switch, jalankan:

```
show vlan brief
show interfaces trunk
show interfaces status
show ip interface brief
```

Hasil yang harus diperiksa:

- VLAN sesuai rancangan sudah muncul.
- Fa0/1 berada di VLAN yang tepat.
- Fa0/2 berada di VLAN yang tepat.
- Fa0/3 berada di VLAN manajemen.
- Fa0/4 berada di VLAN WiFi.
- Gi0/1 menjadi trunk.
- IP manajemen sesuai tabel.

Jangan lanjut jika PC kasir berada di VLAN 220 atau access point berada di VLAN selain 230.

## **9. Konfigurasi IP statis perangkat manajemen**

### **9.1 PC-Mgmt-HQ**

1. Klik **PC-Mgmt-HQ**.
2. Buka **Desktop**.
3. Pilih **IP Configuration**.
4. Klik **Static**.
5. Isi:

| Kolom           | Nilai             |
| --------------- | ----------------- |
| IPv4 Address    | `10.101.0.83`     |
| Subnet Mask     | `255.255.255.240` |
| Default Gateway | `10.101.0.81`     |
| DNS Server      | `10.101.0.66`     |

### **9.2 Laptop-Mgmt-G1**

Isi pada **Desktop → IP Configuration → Static**:

- IP: `10.101.8.35`
- Mask: `255.255.255.240`
- Gateway: `10.101.8.33`
- DNS: `10.101.0.66`

### **9.3 Laptop-Mgmt-G2**

- IP: `10.101.9.35`
- Mask: `255.255.255.240`
- Gateway: `10.101.9.33`
- DNS: `10.101.0.66`

### **9.4 Laptop-Mgmt-G3**

- IP: `10.101.10.35`
- Mask: `255.255.255.240`
- Gateway: `10.101.10.33`
- DNS: `10.101.0.66`

### **9.5 Laptop-Mgmt-G4**

- IP: `10.101.11.35`
- Mask: `255.255.255.240`
- Gateway: `10.101.11.33`
- DNS: `10.101.0.66`

## **10. Verifikasi dan dokumentasi addressing**

### **10.1 Pemeriksaan dari PC**

Buka **Desktop → Command Prompt**, lalu jalankan:

```
ipconfig /all
```

Periksa apakah IP, subnet mask, gateway, dan DNS sesuai dengan tabel.

### **10.2 Pemeriksaan dari switch**

```
show vlan brief
show interfaces trunk
show ip interface brief
```

### **10.3 Pemeriksaan dari router**

```
show ip interface brief
show running-config
show ip route
```

### **10.4 Dokumen as-built**

Setelah semua konfigurasi selesai, perancang addressing harus mengumpulkan:

1. Tabel alamat IP aktual seluruh perangkat.
2. Tabel VLAN dan port switch.
3. Daftar alamat statis.
4. Daftar perangkat yang memakai DHCP.
5. Perubahan alamat dari rancangan awal beserta alasannya.
6. Screenshot `show vlan brief`.
7. Screenshot `show interfaces trunk`.
8. Screenshot `show ip interface brief`.
9. Diagram topologi final dengan subnet dan gateway.

**Hasil akhir Peran 1:** semua perangkat memiliki identitas dan pemetaan alamat yang jelas. Dokumen ini kemudian digunakan oleh Insinyur Routing, Insinyur Layanan, dan Insinyur Keamanan.

01_perancang_addressing(1).md

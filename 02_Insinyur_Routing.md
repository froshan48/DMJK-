# Insinyur Routing

> **Fokus peran:** Membangun konektivitas fisik dan logis antar-router, WAN, HQ, ISP, serta empat gerai.

**Dokumen:** `02_Insinyur_Routing.md`  
**Urutan pengerjaan:** 2 dari 4

---

**Nama file yang disarankan:** `02_Insinyur_Routing.md`

## **1. Tujuan dokumen**

Insinyur Routing bertanggung jawab menghubungkan kantor pusat, router WAN, dan empat gerai. Pekerjaan meliputi:

1. Memastikan semua router tersedia dan memiliki interface yang dibutuhkan.
2. Memasang modul serial.
3. Memasang kabel antarrouter.
4. Mengatur IP interface Ethernet dan serial.
5. Membuat loopback.
6. Membuat static route dan default route.
7. Menguji jalur komunikasi antarrouter.

**Urutan pengerjaan:** R-ISP → R-HQ → R-WAN → R-G1 → R-G2 → R-G3 → R-G4.

Jangan memasang ACL terlebih dahulu. Pada tahap routing, koneksi harus diuji dalam keadaan belum dibatasi ACL agar kesalahan lebih mudah ditemukan.

## **2. Persiapan router**

### **2.1 Model router**

Gunakan Cisco 2911 untuk:

- R-ISP.
- R-HQ.
- R-WAN.
- R-G1.
- R-G2.
- R-G3.
- R-G4.

### **2.2 Memasang modul HWIC-2T**

Router 2911 hanya memiliki tiga interface GigabitEthernet. R-WAN memerlukan empat interface serial, sedangkan setiap router gerai memerlukan satu interface serial.

| Router | Jumlah HWIC-2T | Slot         | Interface serial               |
| ------ | -------------- | ------------ | ------------------------------ |
| R-WAN  | 2              | Slot 0 dan 1 | S0/0/0, S0/0/1, S0/1/0, S0/1/1 |
| R-G1   | 1              | Slot 0       | S0/0/0                         |
| R-G2   | 1              | Slot 0       | S0/0/0                         |
| R-G3   | 1              | Slot 0       | S0/0/0                         |
| R-G4   | 1              | Slot 0       | S0/0/0                         |
| R-ISP  | 0              | —            | —                              |
| R-HQ   | 0              | —            | —                              |

Langkah pemasangan:

1. Klik router yang akan dipasangi modul.
2. Buka tab **Physical**.
3. Cari tombol power router.
4. Matikan router sampai lampu indikator mati.
5. Cari modul **HWIC-2T** pada daftar modul.
6. Seret modul ke slot yang kosong.
7. Untuk R-WAN, pasang satu modul pada slot 0 dan satu modul lagi pada slot 1.
8. Untuk R-G1 sampai R-G4, pasang satu modul pada slot 0.
9. Hidupkan kembali router.
10. Buka **CLI**.
11. Masukkan:

```
enable
show ip interface brief
```

Pastikan interface serial muncul.

Jika interface serial tidak muncul, periksa kembali pemasangan modul. Jangan melanjutkan konfigurasi serial sebelum interface tersebut tersedia.

## **3. Memasang kabel antarrouter**

### **3.1 R-ISP ke R-HQ**

| Perangkat | Interface          |
| --------- | ------------------ |
| R-ISP     | GigabitEthernet0/1 |
| R-HQ      | GigabitEthernet0/0 |

Gunakan kabel Cross-Over.

### **3.2 R-HQ ke R-WAN**

| Perangkat | Interface          |
| --------- | ------------------ |
| R-HQ      | GigabitEthernet0/2 |
| R-WAN     | GigabitEthernet0/0 |

Gunakan kabel Cross-Over.

### **3.3 R-WAN ke empat gerai**

Gunakan kabel Serial DCE.

| R-WAN  | Router tujuan |
| ------ | ------------- |
| S0/0/0 | R-G1 S0/0/0   |
| S0/0/1 | R-G2 S0/0/0   |
| S0/1/0 | R-G3 S0/0/0   |
| S0/1/1 | R-G4 S0/0/0   |

Cara memasang kabel serial:

1. Pilih ikon **Connections**.
2. Pilih kabel **Serial DCE**.
3. Klik R-WAN terlebih dahulu.
4. Pilih interface serial sesuai tabel.
5. Klik router gerai.
6. Pilih S0/0/0.
7. Ulangi untuk semua gerai.

Sisi yang dipilih pertama menjadi sisi DCE. Dengan cara ini, R-WAN menjadi sisi DCE dan menjadi tempat konfigurasi `clock rate 64000`.

## **4. Konfigurasi R-ISP**

R-ISP menghubungkan R-HQ ke Server-Internet simulasi.

### **4.1 Membuka CLI**

1. Klik R-ISP.
2. Buka tab **CLI**.
3. Tekan Enter.
4. Masukkan konfigurasi berikut.

```
enable
configure terminal
hostname R-ISP
no ip domain-lookup

interface GigabitEthernet0/0
 description Ke Server-Internet
 ip address 198.51.100.1 255.255.255.248
 no shutdown
exit

interface GigabitEthernet0/1
 description Ke R-HQ
 ip address 203.0.115.1 255.255.255.248
 no shutdown
exit

end
copy running-config startup-config
```

### **4.2 Penjelasan konfigurasi**

- `hostname R-ISP`: memberi nama router.
- `no ip domain-lookup`: mencegah router mencoba mencari DNS ketika terjadi kesalahan pengetikan perintah.
- G0/0: jalur menuju Server-Internet.
- G0/1: jalur menuju R-HQ.
- `ip address`: memberi alamat IP interface.
- `no shutdown`: mengaktifkan interface.

R-ISP tidak diberi rute ke `10.101.0.0/16`. Jaringan internal akan diterjemahkan oleh NAT di R-HQ sebelum menuju ISP.

### **4.3 Verifikasi R-ISP**

```
show ip interface brief
```

Hasil yang diharapkan:

| Interface | IP             | Status yang diharapkan |
| --------- | -------------- | ---------------------- |
| G0/0      | `198.51.100.1` | up/up                  |
| G0/1      | `203.0.115.1`  | up/up                  |

Jika status `administratively down`, masuk ke interface lalu jalankan `no shutdown`.

Jika status `down`, periksa kabel dan interface pada perangkat tujuan.

## **5. Konfigurasi R-HQ**

R-HQ memiliki empat tugas routing:

1. Menghubungkan ke ISP.
2. Menghubungkan ke SW-HQ.
3. Menghubungkan ke R-WAN.
4. Mengarahkan paket menuju seluruh gerai.

### **5.1 Konfigurasi dasar dan loopback**

Klik **R-HQ → CLI**, lalu masukkan:

```
enable
configure terminal
hostname R-HQ
no ip domain-lookup

interface Loopback0
 description Identitas router
 ip address 10.101.0.254 255.255.255.255
exit
```

Loopback merupakan interface virtual. Interface ini tidak membutuhkan kabel fisik dan dapat digunakan sebagai identitas router yang stabil.

### **5.2 Interface menuju R-ISP**

```
interface GigabitEthernet0/0
 description Ke R-ISP
 ip address 203.0.115.2 255.255.255.248
 no shutdown
exit
```

### **5.3 Interface menuju SW-HQ**

```
interface GigabitEthernet0/1
 description Trunk ke SW-HQ
 no ip address
 no shutdown
exit
```

G0/1 tidak diberi IP langsung karena digunakan sebagai trunk untuk beberapa VLAN. Gateway setiap VLAN dibuat menggunakan subinterface.

### **5.4 Subinterface VLAN HQ**

```
interface GigabitEthernet0/1.110
 description Administrasi
 encapsulation dot1Q 110
 ip address 10.101.0.1 255.255.255.192
exit

interface GigabitEthernet0/1.120
 description Server
 encapsulation dot1Q 120
 ip address 10.101.0.65 255.255.255.240
exit

interface GigabitEthernet0/1.199
 description Manajemen
 encapsulation dot1Q 199
 ip address 10.101.0.81 255.255.255.240
exit
```

Penjelasan:

- `.110` merupakan subinterface VLAN 110.
- `encapsulation dot1Q 110` menandai bahwa subinterface tersebut menerima trafik VLAN 110.
- `ip address` menjadi gateway perangkat pada VLAN tersebut.

Lakukan prinsip yang sama untuk VLAN 120 dan VLAN 199.

### **5.5 Interface menuju R-WAN**

```
interface GigabitEthernet0/2
 description Ke R-WAN
 ip address 10.101.255.1 255.255.255.252
 no shutdown
exit
```

### **5.6 Routing R-HQ**

```
ip route 10.101.8.0 255.255.248.0 10.101.255.2
ip route 10.101.0.253 255.255.255.255 10.101.255.2
ip route 0.0.0.0 0.0.0.0 203.0.115.1

end
copy running-config startup-config
```

Penjelasan:

| Perintah                                             | Fungsi                                     |
| ---------------------------------------------------- | ------------------------------------------ |
| `ip route 10.101.8.0 255.255.248.0 10.101.255.2`     | Rute ringkasan ke blok gerai melalui R-WAN |
| `ip route 10.101.0.253 255.255.255.255 10.101.255.2` | Rute khusus ke loopback R-WAN              |
| `ip route 0.0.0.0 0.0.0.0 203.0.115.1`               | Default route ke R-ISP                     |

R-HQ menggunakan satu rute ringkasan ke gerai, bukan empat rute `/24` terpisah. Ini merupakan bagian dari rancangan routing.

### **5.7 Verifikasi R-HQ**

```
show ip interface brief
show ip route
```

Periksa:

- G0/0 menuju R-ISP memiliki IP `203.0.115.2`.
- G0/1 aktif.
- Subinterface VLAN 110, 120, dan 199 muncul.
- G0/2 menuju R-WAN memiliki IP `10.101.255.1`.
- Rute `/21` menuju gerai muncul.
- Rute host menuju `10.101.0.253/32` muncul.
- Default route menuju `203.0.115.1` muncul.

## **6. Konfigurasi R-WAN**

R-WAN menjadi pusat koneksi empat gerai.

### **6.1 Konfigurasi dasar dan loopback**

```
enable
configure terminal
hostname R-WAN
no ip domain-lookup

interface Loopback0
 description Identitas router
 ip address 10.101.0.253 255.255.255.255
exit
```

### **6.2 Interface menuju R-HQ**

```
interface GigabitEthernet0/0
 description Ke R-HQ
 ip address 10.101.255.2 255.255.255.252
 no shutdown
exit
```

### **6.3 Serial menuju R-G1**

```
interface Serial0/0/0
 description Ke R-G1
 ip address 10.101.255.5 255.255.255.252
 clock rate 64000
 no shutdown
exit
```

### **6.4 Serial menuju R-G2**

```
interface Serial0/0/1
 description Ke R-G2
 ip address 10.101.255.9 255.255.255.252
 clock rate 64000
 no shutdown
exit
```

### **6.5 Serial menuju R-G3**

```
interface Serial0/1/0
 description Ke R-G3
 ip address 10.101.255.13 255.255.255.252
 clock rate 64000
 no shutdown
exit
```

### **6.6 Serial menuju R-G4**

```
interface Serial0/1/1
 description Ke R-G4
 ip address 10.101.255.17 255.255.255.252
 clock rate 64000
 no shutdown
exit
```

`clock rate 64000` hanya berlaku pada sisi DCE. Jika perintah ditolak, periksa apakah kabel DCE benar-benar terpasang dengan R-WAN sebagai perangkat pertama.

### **6.7 Static route pada R-WAN**

```
ip route 10.101.8.0 255.255.255.0 10.101.255.6
ip route 10.101.9.0 255.255.255.0 10.101.255.10
ip route 10.101.10.0 255.255.255.0 10.101.255.14
ip route 10.101.11.0 255.255.255.0 10.101.255.18

ip route 10.101.12.0 255.255.252.0 Null0
ip route 0.0.0.0 0.0.0.0 10.101.255.1

end
copy running-config startup-config
```

Penjelasan:

- Empat rute `/24` mengarahkan trafik ke masing-masing gerai.
- Rute Null0 menampung blok cadangan gerai 5 sampai 8.
- Default route mengarahkan tujuan lain ke R-HQ.

Rute Null0 mencegah paket menuju jaringan cadangan berputar antara R-HQ dan R-WAN. Jika gerai baru dibangun, tambahkan rute yang lebih spesifik ke router gerai baru.

### **6.8 Verifikasi R-WAN**

```
show ip interface brief
show ip route
```

Pastikan:

- G0/0 aktif.
- Keempat serial muncul dan aktif.
- Rute `/24` untuk G1 sampai G4 tersedia.
- Rute Null0 tersedia.
- Default route menuju `10.101.255.1` tersedia.

## **7. Konfigurasi router Gerai 1–4**

Setiap router gerai memiliki:

- Satu loopback.
- Satu interface serial menuju R-WAN.
- Satu interface trunk menuju switch.
- Empat subinterface VLAN.
- Satu default route menuju R-WAN.

### **7.1 R-G1**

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

### **7.2 R-G2**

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

### **7.3 R-G3**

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

### **7.4 R-G4**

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

### **7.5 Penjelasan konfigurasi subinterface**

Contoh:

```
interface GigabitEthernet0/0.210
 encapsulation dot1Q 210
 ip address 10.101.8.1 255.255.255.240
```

Artinya:

1. Router memilih subinterface `.210`.
2. Router menerima trafik bertag VLAN 210.
3. Router memberi gateway `10.101.8.1` kepada jaringan Kasir G1.

Nomor subinterface dan VLAN harus sama. Jika subinterface `.210` memakai `encapsulation dot1Q 220`, konfigurasi tersebut salah.

### **7.6 Verifikasi router gerai**

Jalankan pada R-G1, R-G2, R-G3, dan R-G4:

```
show ip interface brief
show ip route
show running-config
```

Periksa:

- Loopback sesuai gerai.
- Serial sesuai alamat WAN.
- Subinterface 210, 220, 230, dan 299 tersedia.
- G0/0 aktif.
- Default route menuju R-WAN yang benar.

## **8. Verifikasi konektivitas routing**

Lakukan pengujian sebelum konfigurasi ACL.

| Dari  | Perintah                             | Hasil yang diharapkan         |
| ----- | ------------------------------------ | ----------------------------- |
| R-HQ  | `ping 10.101.255.2`                  | Berhasil                      |
| R-HQ  | `ping 203.0.115.1`                   | Berhasil                      |
| R-WAN | `ping 10.101.255.6`                  | Berhasil                      |
| R-WAN | `ping 10.101.255.10`                 | Berhasil                      |
| R-WAN | `ping 10.101.255.14`                 | Berhasil                      |
| R-WAN | `ping 10.101.255.18`                 | Berhasil                      |
| R-WAN | `ping 10.101.255.1`                  | Berhasil                      |
| R-HQ  | `ping 10.101.8.254`                  | Berhasil                      |
| R-HQ  | `ping 10.101.9.254`                  | Berhasil                      |
| R-HQ  | `ping 10.101.10.254`                 | Berhasil                      |
| R-HQ  | `ping 10.101.11.254`                 | Berhasil                      |
| R-HQ  | `ping 10.101.0.253`                  | Berhasil                      |
| R-G1  | `ping 10.101.255.5`                  | Berhasil                      |
| R-G1  | `ping 10.101.255.1`                  | Dapat gagal jika tanpa source |
| R-G1  | `ping 10.101.255.1 source Loopback0` | Berhasil                      |

### **8.1 Mengapa ping tanpa source dapat gagal?**

Ketika R-G1 melakukan ping ke R-HQ tanpa menentukan sumber, alamat sumbernya adalah alamat serial R-G1, yaitu `10.101.255.6`.

R-HQ hanya memiliki rute ringkasan ke blok gerai `10.101.8.0/21`. Alamat serial `10.101.255.6` tidak termasuk ke dalam blok tersebut. Karena itu, paket balasan dapat tidak menemukan rute yang sesuai.

Gunakan:

```
ping 10.101.255.1 source Loopback0
```

Dengan source Loopback0, sumber paket adalah `10.101.8.254`, yang termasuk blok gerai dan dapat dijangkau melalui rute ringkasan.

### **8.2 Memeriksa rute ringkasan R-HQ**

Jalankan:

```
show ip route
```

R-HQ harus memiliki satu rute ke gerai:

```
S 10.101.8.0/21 via 10.101.255.2
```

Jangan menggantinya dengan empat rute `/24` jika ingin mempertahankan desain yang ditentukan.

## **9. Status redundansi**

Topologi ini belum mempunyai jalur cadangan.

- R-WAN menjadi pusat koneksi semua gerai.
- R-HQ hanya satu perangkat.
- Setiap gerai hanya mempunyai satu link WAN.
- Belum ada protokol routing dinamis atau mekanisme failover.

Jika R-WAN mati, koneksi semua gerai ke HQ terputus. Jika satu link serial mati, gerai terkait kehilangan jalur menuju pusat.

Catat status redundansi sebagai **belum diterapkan**. Jangan menyatakan jaringan sudah memiliki failover.

## **10. Dokumentasi as-built routing**

Insinyur Routing harus mengumpulkan:

1. Daftar interface setiap router.
2. Alamat IP setiap interface.
3. Status interface.
4. Tabel routing R-HQ.
5. Tabel routing R-WAN.
6. Tabel routing R-G1 sampai R-G4.
7. Hasil ping dan traceroute.
8. Rute ringkasan dan Null0.
9. Bukti keterbatasan redundansi.

**Hasil akhir Peran 2:** seluruh router terhubung, jalur antarjaringan sudah tersedia, dan jalur ke HQ maupun ISP dapat diuji. Setelah routing berhasil, pekerjaan diteruskan kepada Insinyur Layanan.

02_insinyur_routing.md

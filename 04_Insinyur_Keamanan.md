# Insinyur Keamanan

> **Fokus peran:** Menerapkan kebijakan akses, ACL, SSH, hardening, keamanan WiFi, IPv6, dan pengujian akhir.

**Dokumen:** `04_Insinyur_Keamanan.md`  
**Urutan pengerjaan:** 4 dari 4

---

**Nama file yang disarankan:** `04_Insinyur_Keamanan.md`

## **1. Tujuan dokumen**

Insinyur Keamanan bertanggung jawab mengatur siapa yang boleh dan tidak boleh mengakses jaringan maupun layanan.

Pekerjaan meliputi:

1. ACL pada router gerai.
2. ACL sisi luar R-HQ.
3. SSH dan pembatasan akses manajemen.
4. Hardening switch.
5. Isolasi WiFi pelanggan.
6. Konfigurasi keamanan access point.
7. Pengujian kebijakan akses.

**Prasyarat:** routing, IP server, DHCP, DNS, dan NAT harus sudah diuji. ACL dapat membuat koneksi yang sebelumnya berhasil menjadi gagal. Karena itu, keamanan dipasang setelah layanan dasar berfungsi.

## **2. Memahami ACL dengan sederhana**

ACL (*Access Control List*) adalah kumpulan aturan yang menentukan apakah paket jaringan boleh lewat atau harus ditolak.

Contoh kebijakan:

- Kasir boleh mengakses Server-POS.
- Kasir tidak boleh mengakses Server-Inventaris.
- Gudang boleh mengakses Server-Inventaris.
- Gudang tidak boleh mengakses Server-POS.
- WiFi pelanggan boleh menggunakan DNS dan internet, tetapi tidak boleh mengakses jaringan internal.

### **2.1 Urutan ACL**

ACL dibaca dari atas ke bawah.

Misalnya:

```
10 permit udp any eq 68 any eq 67
20 deny ip any any
```

Artinya:

1. Baris 10 mengizinkan trafik DHCP.
2. Baris 20 menolak trafik lainnya.

Jika aturan `deny ip any any` diletakkan di atas aturan izin, aturan izin di bawahnya tidak akan pernah digunakan untuk paket yang sudah cocok dengan aturan penolakan.

ACL juga memiliki *implicit deny* pada akhir daftar. Artinya, paket yang tidak cocok dengan aturan izin akan ditolak.

### **2.2 Penjelasan beberapa istilah**

| Istilah       | Arti                                                 |
| ------------- | ---------------------------------------------------- |
| `permit`      | Mengizinkan paket                                    |
| `deny`        | Menolak paket                                        |
| `udp`         | Protokol UDP                                         |
| `tcp`         | Protokol TCP                                         |
| `icmp`        | Protokol untuk ping dan pesan kontrol                |
| `eq 53`       | Port 53, digunakan DNS                               |
| `eq 443`      | Port 443, digunakan HTTPS                            |
| `eq 68`       | Port sumber DHCP klien                               |
| `eq 67`       | Port tujuan DHCP server                              |
| `established` | Mencocokkan paket TCP yang membawa flag ACK atau RST |
| `echo-reply`  | Paket balasan ping                                   |
| `any`         | Semua alamat                                         |
| `host`        | Satu alamat IP tertentu                              |
| `log`         | Mencatat paket yang cocok dengan aturan              |

**Catatan:** `established` bukan firewall stateful. ACL pada proyek ini bersifat stateless.

## **3. Matriks kebijakan akses**

| Sumber                 | Tujuan                            | Layanan                    | Kebijakan         |
| ---------------------- | --------------------------------- | -------------------------- | ----------------- |
| Kasir                  | Server-DHCP-DNS                   | DHCP, DNS                  | Diizinkan         |
| Kasir                  | Server-POS                        | HTTPS                      | Diizinkan         |
| Kasir                  | Server-Inventaris                 | HTTPS/ping                 | Ditolak           |
| Kasir                  | Admin HQ                          | Balasan TCP/ICMP tertentu  | Balasan diizinkan |
| Kasir                  | Gudang dan segmen lain            | IP lainnya                 | Ditolak           |
| Gudang                 | Server-DHCP-DNS                   | DHCP, DNS                  | Diizinkan         |
| Gudang                 | Server-Inventaris                 | HTTPS                      | Diizinkan         |
| Gudang                 | Server-POS                        | HTTPS/ping                 | Ditolak           |
| Gudang                 | Tujuan lain                       | IP lainnya                 | Ditolak           |
| WiFi pelanggan         | Server-DHCP-DNS                   | DHCP, DNS                  | Diizinkan         |
| WiFi pelanggan         | Jaringan internal `10.101.0.0/16` | IP lainnya                 | Ditolak           |
| WiFi pelanggan         | Internet simulasi                 | IP                         | Diizinkan         |
| Admin HQ               | Kasir/Gudang                      | Ping/echo-reply sesuai ACL | Diizinkan         |
| Internet luar          | Jaringan privat internal          | IP                         | Ditolak           |
| Manajemen HQ           | Loopback router                   | SSH                        | Diizinkan         |
| Admin HQ               | Loopback router                   | SSH                        | Ditolak           |
| Laptop Manajemen gerai | Loopback router                   | SSH                        | Ditolak           |
| Manajemen HQ           | Router                            | Telnet                     | Ditolak           |

## **4. Konfigurasi ACL pada router gerai**

ACL dipasang secara **inbound** pada subinterface sumber trafik.

Artinya:

- ACL Kasir dipasang di subinterface VLAN 210.
- ACL Gudang dipasang di subinterface VLAN 220.
- ACL WiFi dipasang di subinterface VLAN 230.

Dengan cara ini, paket diperiksa sejak masuk ke router dari segmen asalnya.

### **4.1 Memahami pola konfigurasi**

Setiap gerai mempunyai tiga ACL:

- `KASIR-IN`.
- `GUDANG-IN`.
- `WIFI-IN`.

Isi aturan sama, tetapi alamat sumber menyesuaikan subnet gerai.

### **4.2 ACL R-G1**

Klik **R-G1 → CLI**, kemudian masukkan:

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
exit

interface GigabitEthernet0/0.220
 ip access-group GUDANG-IN in
exit

interface GigabitEthernet0/0.230
 ip access-group WIFI-IN in
exit

end
copy running-config startup-config
```

### **4.3 ACL R-G2**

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
exit

interface GigabitEthernet0/0.220
 ip access-group GUDANG-IN in
exit

interface GigabitEthernet0/0.230
 ip access-group WIFI-IN in
exit

end
copy running-config startup-config
```

### **4.4 ACL R-G3**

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
exit

interface GigabitEthernet0/0.220
 ip access-group GUDANG-IN in
exit

interface GigabitEthernet0/0.230
 ip access-group WIFI-IN in
exit

end
copy running-config startup-config
```

### **4.5 ACL R-G4**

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
exit

interface GigabitEthernet0/0.220
 ip access-group GUDANG-IN in
exit

interface GigabitEthernet0/0.230
 ip access-group WIFI-IN in
exit

end
copy running-config startup-config
```

### **4.6 Memahami isi ACL**

Pada ACL Kasir:

- Baris 10 mengizinkan DHCP.
- Baris 20 dan 30 mengizinkan DNS.
- Baris 40 mengizinkan HTTPS menuju Server-POS.
- Baris 50 dan 55 mengizinkan jenis paket balasan tertentu dari Admin HQ.
- Baris 60 menolak tujuan lain.

Pada ACL Gudang:

- Baris 10 mengizinkan DHCP.
- Baris 20 dan 30 mengizinkan DNS.
- Baris 40 mengizinkan HTTPS menuju Server-Inventaris.
- Baris 50 dan 55 mengizinkan jenis paket balasan tertentu dari Admin HQ.
- Baris 60 menolak tujuan lain.

Pada ACL WiFi:

- Baris 10 mengizinkan DHCP.
- Baris 20 dan 30 mengizinkan DNS.
- Baris 40 menolak akses ke blok internal `10.101.0.0/16`.
- Baris 50 mengizinkan trafik ke tujuan lain, termasuk Server-Internet simulasi.

**Mengapa DNS harus diletakkan sebelum baris 40?**

Server DNS berada pada `10.101.0.66`, yang termasuk blok `10.101.0.0/16`. Jika aturan deny diletakkan lebih dahulu, DNS akan ikut tertolak. Karena itu, izin DNS harus berada sebelum larangan akses ke jaringan internal.

### **4.7 Mengubah ACL yang sudah dibuat**

Jika ACL sudah ada dan perlu diperbaiki, jangan mengetik ulang seluruh ACL dari awal.

Contoh mengubah nomor aturan 40:

```
configure terminal
ip access-list extended KASIR-IN
no 40
40 permit tcp 10.101.8.0 0.0.0.15 host 10.101.0.67 eq 8443
end
copy running-config startup-config
```

Contoh tersebut hanya dipakai jika port layanan POS memang diubah menjadi 8443. Dalam rancangan utama, port yang diizinkan adalah HTTPS 443.

## **5. ACL OUTSIDE-IN pada R-HQ**

### **5.1 Fungsi**

ACL ini melindungi interface R-HQ yang menghadap R-ISP, yaitu G0/0.

Tujuannya:

- Menolak paket dari luar yang menggunakan alamat sumber privat.
- Mengizinkan jenis trafik balasan yang ditentukan.
- Menolak trafik lain yang tidak diizinkan.

### **5.2 Konfigurasi**

Klik **R-HQ → CLI**, lalu masukkan:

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
exit

end
copy running-config startup-config
```

### **5.3 Penjelasan**

| Baris | Fungsi                                                           |
| ----- | ---------------------------------------------------------------- |
| 10    | Menolak paket dari luar dengan alamat sumber privat `10.0.0.0/8` |
| 20    | Mengizinkan paket TCP yang cocok dengan kondisi `established`    |
| 30    | Mengizinkan paket UDP dari port sumber 53 sesuai aturan          |
| 40    | Mengizinkan ICMP echo-reply                                      |
| 50    | Menolak paket lain yang tidak cocok                              |

Tutorial tidak membuka layanan internal ke internet dan tidak menerapkan port forwarding.

## **6. Konfigurasi SSH dan MGMT-VTY**

### **6.1 Tujuan**

Akses administrasi router hanya diperbolehkan dari VLAN Manajemen HQ, yaitu:

```
10.101.0.80/28
```

PC-Mgmt-HQ memiliki IP `10.101.0.83`, sehingga termasuk dalam subnet yang diizinkan.

PC-Admin-HQ dan Laptop-Mgmt-G1 sampai G4 tidak diizinkan melakukan SSH ke router.

Telnet juga dimatikan.

### **6.2 Router yang dikonfigurasi**

Konfigurasi SSH dilakukan pada:

- R-HQ.
- R-WAN.
- R-G1.
- R-G2.
- R-G3.
- R-G4.

R-ISP berada di luar domain pengelolaan dan tidak dijangkau dari HQ menurut rancangan.

### **6.3 Konfigurasi SSH**

Jalankan blok berikut pada masing-masing dari enam router tersebut:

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

### **6.4 Penjelasan perintah SSH**

| Perintah                               | Fungsi                                               |
| -------------------------------------- | ---------------------------------------------------- |
| `ip domain-name ritel.local`           | Menentukan domain router                             |
| `username admin secret ...`            | Membuat akun lokal                                   |
| `enable secret ...`                    | Mengatur password mode administrator                 |
| `crypto key generate rsa modulus 1024` | Membuat kunci RSA                                    |
| `ip ssh version 2`                     | Mengaktifkan SSH versi 2                             |
| `MGMT-VTY`                             | ACL pembatas akses VTY                               |
| `transport input ssh`                  | Mengizinkan SSH dan menonaktifkan Telnet             |
| `login local`                          | Memakai akun lokal router                            |
| `access-class MGMT-VTY in`             | Membatasi sumber koneksi VTY                         |
| `service password-encryption`          | Mengenkripsi password yang didukung pada konfigurasi |
| `banner motd`                          | Menampilkan peringatan akses                         |

Jika perintah RSA meminta jumlah bit, masukkan `1024`.

### **6.5 Mengamankan R-ISP**

R-ISP tidak menggunakan konfigurasi SSH pengelolaan internal. Amankan secara lokal:

```
enable
configure terminal
enable secret Ritel#Enable
service password-encryption
banner motd #Akses terbatas. Hanya personel berwenang.#
end
copy running-config startup-config
```

Kredensial pada tutorial hanya untuk latihan Packet Tracer. Jangan menggunakan password contoh tersebut pada jaringan produksi.

### **6.6 Menguji SSH**

Dari PC-Mgmt-HQ:

1. Klik PC-Mgmt-HQ.
2. Buka **Desktop → Command Prompt**.
3. Masukkan:

```
ssh -l admin 10.101.8.254
```

4. Masukkan password:

```
Ritel#2026
```

5. Jika berhasil, prompt router akan muncul.

Ulangi untuk seluruh loopback router:

| Router | Alamat tujuan   |
| ------ | --------------- |
| R-G1   | `10.101.8.254`  |
| R-G2   | `10.101.9.254`  |
| R-G3   | `10.101.10.254` |
| R-G4   | `10.101.11.254` |
| R-HQ   | `10.101.0.254`  |
| R-WAN  | `10.101.0.253`  |

Pengujian yang harus gagal:

- Dari PC-Admin-HQ ke loopback router.
- Dari Laptop-Mgmt-G1 ke loopback router.
- Telnet dari PC-Mgmt-HQ ke loopback router.

Kegagalan tersebut merupakan hasil yang benar karena akses hanya diizinkan dari VLAN Manajemen HQ melalui SSH.

## **7. Hardening switch**

Hardening adalah pengaturan dasar untuk mengurangi risiko penyalahgunaan perangkat.

Dalam proyek ini, port yang tidak digunakan dipindahkan ke VLAN 999 dan dimatikan.

### **7.1 Hardening SW-HQ**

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
exit

banner motd #Akses terbatas. Hanya personel berwenang.#

end
copy running-config startup-config
```

Port Fa0/1 sampai Fa0/5 digunakan oleh perangkat HQ. Gi0/1 digunakan untuk trunk ke R-HQ. Karena itu, port tersebut tidak boleh dimatikan.

### **7.2 Hardening SW-G1**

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
exit

banner motd #Akses terbatas. Hanya personel berwenang.#

end
copy running-config startup-config
```

### **7.3 Hardening SW-G2**

Jalankan blok yang sama pada SW-G2:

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
exit

banner motd #Akses terbatas. Hanya personel berwenang.#

end
copy running-config startup-config
```

### **7.4 Hardening SW-G3**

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
exit

banner motd #Akses terbatas. Hanya personel berwenang.#

end
copy running-config startup-config
```

### **7.5 Hardening SW-G4**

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
exit

banner motd #Akses terbatas. Hanya personel berwenang.#

end
copy running-config startup-config
```

**Penting:** jangan mematikan port yang masih digunakan. Pada switch gerai, Fa0/1 sampai Fa0/4 digunakan untuk PC Kasir, PC Gudang, Laptop Manajemen, dan Access Point. Gi0/1 adalah trunk ke router.

## **8. Konfigurasi keamanan Wireless**

### **8.1 Fungsi wireless**

Wireless digunakan agar HP pelanggan dapat terhubung ke jaringan WiFi di setiap gerai.

Setiap access point tersambung ke port Fa0/4 switch gerai, yang berada di VLAN 230.

### **8.2 Tabel konfigurasi access point**

| Access Point | SSID             | Channel | Authentication | Passphrase    | Encryption |
| ------------ | ---------------- | ------- | -------------- | ------------- | ---------- |
| AP-G1        | `RITEL-G1-GUEST` | 1       | WPA2-PSK       | `G1Guest2026` | AES        |
| AP-G2        | `RITEL-G2-GUEST` | 6       | WPA2-PSK       | `G2Guest2026` | AES        |
| AP-G3        | `RITEL-G3-GUEST` | 11      | WPA2-PSK       | `G3Guest2026` | AES        |
| AP-G4        | `RITEL-G4-GUEST` | 1       | WPA2-PSK       | `G4Guest2026` | AES        |

### **8.3 Mengatur AP-G1**

1. Klik **AP-G1**.
2. Buka tab **Config**.
3. Pilih **Port 1** atau bagian radio wireless.
4. Isi SSID:

```
RITEL-G1-GUEST
```

5. Atur channel menjadi `1`.
6. Atur Authentication menjadi `WPA2-PSK`.
7. Masukkan passphrase:

```
G1Guest2026
```

8. Atur Encryption menjadi `AES`.
9. Pastikan perubahan tersimpan.

### **8.4 Mengatur AP-G2**

Lakukan langkah yang sama pada AP-G2:

- SSID: `RITEL-G2-GUEST`
- Channel: `6`
- Authentication: `WPA2-PSK`
- Passphrase: `G2Guest2026`
- Encryption: `AES`

### **8.5 Mengatur AP-G3**

Pada AP-G3:

- SSID: `RITEL-G3-GUEST`
- Channel: `11`
- Authentication: `WPA2-PSK`
- Passphrase: `G3Guest2026`
- Encryption: `AES`

### **8.6 Mengatur AP-G4**

Pada AP-G4:

- SSID: `RITEL-G4-GUEST`
- Channel: `1`
- Authentication: `WPA2-PSK`
- Passphrase: `G4Guest2026`
- Encryption: `AES`

Channel 1, 6, dan 11 merupakan tiga channel 2,4 GHz yang tidak saling tumpang tindih. Channel 1 digunakan kembali di Gerai 4 karena gerai tersebut berada pada lokasi geografis berbeda.

### **8.7 Menghubungkan HP pelanggan**

Lakukan pada HP-Pelanggan-G1 sampai G4.

1. Klik HP pelanggan.
2. Buka tab **Config**.
3. Pilih **Wireless0**.
4. Masukkan SSID sesuai gerainya.
5. Pilih Authentication **WPA2-PSK**.
6. Masukkan passphrase yang sesuai.
7. Pilih Encryption **AES**.
8. Buka **Desktop → IP Configuration**.
9. Pilih **DHCP**.
10. Tempatkan HP di dekat access point gerainya.

### **8.8 Tabel SSID dan HP**

| HP              | SSID yang harus dipilih | Passphrase    |
| --------------- | ----------------------- | ------------- |
| HP-Pelanggan-G1 | `RITEL-G1-GUEST`        | `G1Guest2026` |
| HP-Pelanggan-G2 | `RITEL-G2-GUEST`        | `G2Guest2026` |
| HP-Pelanggan-G3 | `RITEL-G3-GUEST`        | `G3Guest2026` |
| HP-Pelanggan-G4 | `RITEL-G4-GUEST`        | `G4Guest2026` |

### **8.9 Memeriksa alamat IP HP**

Contoh HP-Pelanggan-G1:

- IP: `10.101.8.66–10.101.8.126`.
- Subnet mask: `255.255.255.192`.
- Gateway: `10.101.8.65`.
- DNS: `10.101.0.66`.

Untuk gerai lain, gunakan blok alamat gerainya masing-masing.

Jika HP tidak memperoleh alamat IP:

1. Periksa SSID.
2. Periksa passphrase.
3. Periksa authentication dan encryption.
4. Pastikan HP berada dalam jangkauan AP.
5. Pastikan AP terhubung ke SW-Gn Fa0/4.
6. Pastikan Fa0/4 berada pada VLAN 230.
7. Pastikan pool DHCP WiFi tersedia.
8. Pastikan helper-address VLAN 230 sudah dikonfigurasi.

## **9. Isolasi WiFi pelanggan**

WiFi pelanggan boleh menggunakan DHCP, DNS, dan internet simulasi, tetapi tidak boleh masuk ke jaringan internal.

Pengaturan tersebut dilakukan melalui ACL `WIFI-IN` yang sudah dipasang pada subinterface VLAN 230 setiap router gerai.

Hasil yang diharapkan:

| Pengujian dari HP pelanggan              | Hasil    |
| ---------------------------------------- | -------- |
| Memperoleh IP DHCP                       | Berhasil |
| Mengakses DNS `10.101.0.66`              | Berhasil |
| Mengakses Server-Internet `198.51.100.2` | Berhasil |
| Membuka `https://10.101.0.67`            | Gagal    |
| Membuka `https://10.101.0.68`            | Gagal    |
| Ping PC internal                         | Gagal    |

Jika HP dapat membuka Server-POS atau Server-Inventaris, periksa ACL `WIFI-IN` pada router gerai tersebut.

## **10. Konfigurasi IPv6 pada HQ**

Tutorial menerapkan IPv6 hanya pada VLAN 110 dan VLAN 120 di HQ.

### **10.1 Mengaktifkan IPv6 routing pada R-HQ**

1. Klik R-HQ.
2. Buka CLI.
3. Masukkan:

```
enable
configure terminal
ipv6 unicast-routing
```

Perintah ini mengaktifkan penerusan paket IPv6 pada router.

### **10.2 IPv6 VLAN 110**

```
interface GigabitEthernet0/1.110
 ipv6 address 2001:db8:101:110::1/64
exit
```

### **10.3 IPv6 VLAN 120**

```
interface GigabitEthernet0/1.120
 ipv6 address 2001:db8:101:120::1/64
exit

end
copy running-config startup-config
```

### **10.4 Mengatur IPv6 PC-Admin-HQ**

1. Klik PC-Admin-HQ.
2. Buka **Desktop → IP Configuration**.
3. Cari bagian IPv6 Configuration.
4. Pilih **Static**.
5. Isi:

| Kolom           | Nilai                     |
| --------------- | ------------------------- |
| IPv6 Address    | `2001:db8:101:110::10/64` |
| Default Gateway | `2001:db8:101:110::1`     |

### **10.5 Mengatur IPv6 Server-POS**

1. Klik Server-POS.
2. Buka **Config → FastEthernet0** atau **Desktop → IP Configuration**.
3. Cari pengaturan IPv6.
4. Pilih Static.
5. Isi:

| Kolom           | Nilai                     |
| --------------- | ------------------------- |
| IPv6 Address    | `2001:db8:101:120::67/64` |
| Default Gateway | `2001:db8:101:120::1`     |

IPv4 yang telah diatur sebelumnya tetap dipertahankan. IPv6 ditambahkan sebagai konfigurasi tambahan.

### **10.6 Verifikasi IPv6**

Pada R-HQ:

```
show ipv6 interface brief
```

Pastikan kedua alamat gateway muncul.

Dari PC-Admin-HQ:

```
ping 2001:db8:101:120::67
```

Hasil yang diharapkan adalah ping berhasil.

## **11. Verifikasi keamanan**

### **11.1 Pemeriksaan ACL**

Pada masing-masing router gerai:

```
show access-lists
```

Periksa apakah ACL `KASIR-IN`, `GUDANG-IN`, dan `WIFI-IN` muncul.

### **11.2 Memeriksa ACL pada interface**

Pada R-G1:

```
show ip interface GigabitEthernet0/0.210
show ip interface GigabitEthernet0/0.220
show ip interface GigabitEthernet0/0.230
```

Pastikan:

- G0/0.210 menggunakan `KASIR-IN`.
- G0/0.220 menggunakan `GUDANG-IN`.
- G0/0.230 menggunakan `WIFI-IN`.

Ulangi pemeriksaan pada R-G2, R-G3, dan R-G4.

### **11.3 Memeriksa SSH**

```
show ip ssh
```

Hasil yang diharapkan menunjukkan SSH aktif dengan versi 2.

## **12. Pengujian akhir seluruh kebijakan**

Gunakan PC dan HP yang sesuai. Jangan hanya mengandalkan status interface atau tabel routing. Setiap kebijakan harus diuji dengan komunikasi nyata.

| No. | Dari            | Ke                    | Protokol   | Hasil yang diharapkan |
| --- | --------------- | --------------------- | ---------- | --------------------- |
| 1   | PC-Kasir-G1     | Server-POS            | HTTPS      | Berhasil              |
| 2   | PC-Kasir-G1     | Server-Inventaris     | HTTPS/ping | Gagal                 |
| 3   | PC-Kasir-G1     | Server-Internet       | Ping/web   | Gagal                 |
| 4   | PC-Kasir-G1     | PC-Gudang-G1          | Ping       | Gagal                 |
| 5   | PC-Kasir-G1     | `pos.ritel.local`     | DNS        | Berhasil              |
| 6   | PC-Gudang-G1    | Server-Inventaris     | HTTPS      | Berhasil              |
| 7   | PC-Gudang-G1    | Server-POS            | HTTPS/ping | Gagal                 |
| 8   | PC-Admin-HQ     | PC-Kasir-G1           | Ping       | Berhasil              |
| 9   | PC-Kasir-G1     | PC-Admin-HQ           | Ping       | Gagal                 |
| 10  | HP-Pelanggan-G1 | Server-Internet       | Web/ping   | Berhasil              |
| 11  | HP-Pelanggan-G1 | Server-POS/Inventaris | Ping/web   | Gagal                 |
| 12  | HP-Pelanggan-G1 | DNS `10.101.0.66`     | DNS        | Berhasil              |
| 13  | PC-Admin-HQ     | Server-Internet       | Web/ping   | Berhasil melalui NAT  |
| 14  | Server-Internet | Alamat `10.101.x.x`   | Ping       | Gagal                 |
| 15  | PC-Mgmt-HQ      | Loopback semua router | SSH        | Berhasil              |
| 16  | PC-Admin-HQ     | Loopback router       | SSH        | Gagal                 |
| 17  | PC-Mgmt-HQ      | Router                | Telnet     | Gagal                 |
| 18  | Laptop-Mgmt-G1  | Loopback router       | SSH        | Gagal                 |

Ulangi pengujian yang relevan untuk Gerai 2, 3, dan 4 dengan mengganti perangkat sumber sesuai gerai.

### **12.1 Memeriksa counter ACL**

Setelah pengujian yang seharusnya gagal, jalankan:

```
show access-lists
```

Perhatikan jumlah paket pada aturan `deny`. Counter seharusnya bertambah setelah paket yang dilarang diuji.

Jika counter tidak bertambah:

- Pastikan paket melewati router yang benar.
- Pastikan ACL dipasang pada interface yang benar.
- Pastikan arah ACL adalah `in`.
- Pastikan sumber IP sesuai subnet.
- Pastikan pengujian benar-benar menghasilkan trafik.

### **12.2 Traceroute**

Dari PC-Kasir-G1:

```
tracert 10.101.0.67
```

Jalur yang diharapkan:

1. R-G1.
2. R-WAN.
3. R-HQ.
4. Server-POS.

Jika jalur berhenti di salah satu router, periksa routing dan ACL pada perangkat tersebut.

### **12.3 Pengujian Null0**

Dari PC-Admin-HQ, uji alamat pada blok cadangan:

```
ping 10.101.12.1
```

Hasil yang diharapkan adalah *Destination unreachable*, bukan paket berputar sampai TTL habis. Ini menunjukkan rute Null0 pada R-WAN bekerja.

## **13. Troubleshooting keamanan dan layanan**

| Gejala                                  | Kemungkinan penyebab                          | Langkah pemeriksaan                                 |
| --------------------------------------- | --------------------------------------------- | --------------------------------------------------- |
| Kasir tidak bisa membuka POS            | ACL salah, HTTPS server mati, DNS salah       | Periksa `KASIR-IN`, Services > HTTP, dan `nslookup` |
| Kasir bisa mengakses Inventaris         | ACL belum dipasang atau salah interface       | Periksa `show ip interface g0/0.210`                |
| Gudang tidak bisa membuka Inventaris    | Aturan izin salah atau HTTPS mati             | Periksa `GUDANG-IN` dan HTTPS                       |
| WiFi bisa mengakses jaringan internal   | ACL WiFi salah urutan atau belum dipasang     | Periksa `WIFI-IN` dan counter deny                  |
| WiFi tidak bisa memakai DNS             | Aturan DNS diletakkan setelah deny            | Pindahkan izin DNS ke atas baris deny               |
| DHCP gagal setelah ACL                  | Baris izin DHCP salah atau hilang             | Periksa baris 10 ACL                                |
| SSH ditolak dari PC-Mgmt-HQ             | RSA key, domain, routing, atau MGMT-VTY salah | Periksa `show ip ssh`, ping loopback, dan ACL VTY   |
| SSH berhasil dari PC Admin              | MGMT-VTY salah atau tidak diterapkan          | Periksa `access-class` pada line VTY                |
| Telnet masih bisa digunakan             | `transport input ssh` belum diterapkan        | Periksa konfigurasi line VTY                        |
| Port switch aktif padahal tidak dipakai | Hardening belum dilakukan                     | Periksa VLAN 999 dan status interface               |

## **14. Batasan keamanan yang harus didokumentasikan**

1. ACL yang digunakan bersifat stateless.
2. `established` bukan pengganti firewall stateful.
3. Topologi belum memiliki redundansi.
4. Port forwarding tidak diterapkan.
5. VLAN Manajemen gerai tidak memiliki ACL pembatasan khusus pada rancangan ini.
6. Tutorial tidak mendefinisikan VLAN atau perangkat IoT, sehingga isolasi IoT belum diterapkan.
7. WiFi pelanggan dipisahkan melalui VLAN 230 dan ACL `WIFI-IN`.

Jangan menuliskan bahwa IoT telah terisolasi jika tidak ada VLAN, perangkat, dan aturan ACL IoT yang benar-benar dibuat.

## **15. Dokumentasi as-built keamanan**

Kumpulkan:

1. Daftar ACL pada R-G1 sampai R-G4.
2. Daftar ACL OUTSIDE-IN pada R-HQ.
3. Daftar interface tempat ACL diterapkan.
4. Matriks akses final berdasarkan hasil pengujian.
5. Screenshot `show access-lists`.
6. Screenshot `show ip ssh`.
7. Bukti SSH berhasil dari PC-Mgmt-HQ.
8. Bukti SSH gagal dari PC-Admin-HQ dan Laptop-Mgmt-G1.
9. Bukti Telnet gagal.
10. Bukti isolasi WiFi pelanggan.
11. Bukti port yang tidak digunakan berada di VLAN 999 dan shutdown.
12. Catatan keterbatasan keamanan dan IoT.

**Hasil akhir Peran 4:** akses jaringan sudah dibatasi sesuai matriks. Semua hasil izin dan penolakan harus dibuktikan dengan pengujian, bukan hanya dengan melihat konfigurasi.



04_insinyur_keamanan(1).md

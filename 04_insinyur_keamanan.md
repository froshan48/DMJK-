# Peran 4 — Insinyur Keamanan

**Proyek:** Implementasi Jaringan Ritel Multi-Cabang  
**Skenario:** D, Tim 01  
**Fokus:** ACL, matriks akses, hardening, isolasi WiFi pelanggan

## 1. Tujuan dan ruang lingkup

Insinyur Keamanan bertanggung jawab membatasi komunikasi antarsegmen, melindungi perangkat jaringan, dan memastikan hanya sumber yang berwenang dapat mengakses layanan tertentu.

Tanggung jawab:
1. Menyusun matriks akses antarsegmen.
2. Mengonfigurasi ACL pada router gerai dan sisi luar R-HQ.
3. Membatasi akses Kasir, Gudang, dan WiFi pelanggan sesuai kebutuhan.
4. Mengatur SSH dan pembatasan akses manajemen.
5. Melakukan hardening router dan switch.
6. Memverifikasi isolasi WiFi pelanggan dan mendokumentasikan batas cakupan IoT.

## 2. Prinsip keamanan

- Terapkan prinsip *least privilege*: hanya izinkan komunikasi yang dibutuhkan.
- Terapkan ACL sedekat mungkin dengan sumber trafik.
- Perhatikan urutan ACL karena aturan pertama yang cocok akan digunakan.
- Ingat bahwa ACL memiliki implicit deny pada akhir daftar.
- Akses administrasi router hanya melalui SSH dari VLAN Manajemen HQ.
- Matikan port switch yang tidak digunakan.
- Pisahkan WiFi pelanggan dari jaringan internal.

## 3. Matriks akses

Matriks berikut merangkum kebijakan yang dijelaskan dalam tutorial. Pengujian dilakukan dari segmen sumber ke tujuan.

| Sumber | Tujuan | Layanan/protokol | Kebijakan |
|---|---|---|---|
| Kasir | Server DHCP-DNS | DHCP, DNS | Diizinkan |
| Kasir | Server-POS | HTTPS | Diizinkan |
| Kasir | Server-Inventaris | HTTPS/ping | Ditolak |
| Kasir | Jaringan Admin HQ | Balasan koneksi TCP/ICMP tertentu | Balasan diizinkan sesuai ACL |
| Kasir | Gudang dan segmen lain | IP lainnya | Ditolak |
| Gudang | Server DHCP-DNS | DHCP, DNS | Diizinkan |
| Gudang | Server-Inventaris | HTTPS | Diizinkan |
| Gudang | Server-POS | HTTPS/ping | Ditolak |
| Gudang | Tujuan lain | IP lainnya | Ditolak |
| WiFi pelanggan | Server DHCP-DNS | DHCP, DNS | Diizinkan |
| WiFi pelanggan | Jaringan internal `10.101.0.0/16` | IP lainnya | Ditolak |
| WiFi pelanggan | Internet simulasi | IP | Diizinkan |
| VLAN Admin HQ | Kasir/Gudang | Ping/echo-reply sesuai ACL | Diizinkan |
| Internet luar | Jaringan privat internal | IP | Ditolak |
| VLAN Manajemen HQ | Loopback router | SSH | Diizinkan |
| Admin HQ/Laptop Manajemen gerai | Loopback router | SSH | Ditolak |
| VLAN Manajemen HQ | Router | Telnet | Ditolak |

## 4. ACL pada router gerai

Pola ACL yang sama digunakan pada R-G1 sampai R-G4. Sesuaikan alamat sumber untuk setiap gerai.

### 4.1 Contoh R-G1

```text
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

### 4.2 Penyesuaian untuk gerai lain

| Router | Subnet Kasir | Subnet Gudang | Subnet WiFi |
|---|---|---|---|
| R-G1 | `10.101.8.0/28` | `10.101.8.16/28` | `10.101.8.64/26` |
| R-G2 | `10.101.9.0/28` | `10.101.9.16/28` | `10.101.9.64/26` |
| R-G3 | `10.101.10.0/28` | `10.101.10.16/28` | `10.101.10.64/26` |
| R-G4 | `10.101.11.0/28` | `10.101.11.16/28` | `10.101.11.64/26` |

Ganti alamat sumber pada ACL sesuai subnet gerai. Pertahankan urutan izin DHCP/DNS sebelum aturan penolakan WiFi ke jaringan internal.

**Penting:** baris DNS pada `WIFI-IN` harus berada sebelum baris deny menuju `10.101.0.0/16`. Jika aturan deny diletakkan lebih dahulu, permintaan DNS ke `10.101.0.66` ikut tertolak.

## 5. ACL OUTSIDE-IN di R-HQ

ACL ini diterapkan inbound pada interface G0/0 yang mengarah ke R-ISP.

```text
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

Fungsi aturan:
- Baris 10 menolak paket dari luar yang menggunakan alamat sumber privat.
- Baris 20–40 mengizinkan jenis trafik balasan yang ditentukan.
- Baris 50 menolak trafik lain yang tidak diizinkan.

Tutorial tidak membuka layanan internal untuk akses langsung dari internet dan tidak menerapkan port forwarding.

## 6. SSH dan pembatasan akses manajemen

Akses administrasi router dibatasi hanya dari VLAN Manajemen HQ `10.101.0.80/28`.

Jalankan pada R-HQ, R-WAN, R-G1, R-G2, R-G3, dan R-G4:
```text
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

R-ISP berada di luar domain pengelolaan dan tidak dijangkau dari HQ menurut desain tutorial. Amankan secara lokal dengan `enable secret`, `service password-encryption`, dan `banner motd`.

Catatan: kredensial dalam tutorial hanya untuk latihan Packet Tracer. Jangan menggunakan kredensial contoh tersebut pada jaringan produksi.

## 7. Hardening switch

### 7.1 SW-HQ

```text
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

### 7.2 SW-G1 sampai SW-G4

```text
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

Port yang tidak digunakan dipindahkan ke VLAN 999 dan dimatikan dengan `shutdown`.

## 8. Isolasi WiFi pelanggan dan cakupan IoT

WiFi pelanggan ditempatkan pada VLAN 230 di setiap gerai. ACL `WIFI-IN` mengizinkan DHCP dan DNS, menolak akses ke blok internal `10.101.0.0/16`, lalu mengizinkan trafik lainnya menuju luar jaringan internal.

Pengujian yang diharapkan:
- HP pelanggan mendapat alamat dari pool WiFi gerainya.
- HP dapat mengakses Server-Internet simulasi.
- HP tidak dapat mengakses Server-POS, Server-Inventaris, atau PC internal.
- HP dapat menggunakan DNS `10.101.0.66`.

**Cakupan IoT:** tutorial Skenario D ini tidak mendefinisikan VLAN IoT, perangkat IoT, atau ACL khusus IoT. Karena itu, jangan menyatakan isolasi IoT telah diterapkan. Jika kebutuhan IoT ditambahkan, perlu dirancang VLAN/subnet, daftar perangkat, server tujuan yang diizinkan, dan aturan ACL terpisah.

## 9. Verifikasi keamanan

Perintah pada router:
```text
show access-lists
show ip interface GigabitEthernet0/0.210
show ip interface GigabitEthernet0/0.220
show ip interface GigabitEthernet0/0.230
show ip ssh
show running-config
```

Pengujian:
| Pengujian | Hasil yang diharapkan |
|---|---|
| Kasir G1 membuka `https://10.101.0.67` | Berhasil |
| Kasir G1 membuka `https://10.101.0.68` | Gagal |
| Gudang G1 membuka `https://10.101.0.68` | Berhasil |
| Gudang G1 membuka `https://10.101.0.67` | Gagal |
| HP pelanggan membuka Server-Internet | Berhasil |
| HP pelanggan membuka Server-POS | Gagal |
| HP pelanggan mengakses PC internal | Gagal |
| PC-Mgmt-HQ melakukan SSH ke loopback router | Berhasil |
| PC-Admin-HQ melakukan SSH ke loopback router | Gagal |
| Laptop-Mgmt-G1 melakukan SSH ke router | Gagal |
| PC-Mgmt-HQ melakukan Telnet ke router | Gagal |

Untuk pengujian yang ditolak, periksa counter ACL dengan `show access-lists` dan pastikan counter aturan deny bertambah.

## 10. Dokumentasi as-built keamanan

Catat:
1. Daftar ACL, nomor aturan, dan interface tempat ACL diterapkan.
2. Matriks akses final berdasarkan hasil pengujian.
3. Hasil SSH dari sumber yang diizinkan dan ditolak.
4. Status Telnet dan port switch yang dimatikan.
5. Bukti isolasi WiFi pelanggan.
6. Keterbatasan ACL stateless yang digunakan tutorial.
7. Status IoT: belum termasuk cakupan implementasi.
8. Screenshot `show access-lists`, `show ip ssh`, dan hasil uji akses.

**Catatan teknis:** ACL yang menggunakan `established` dan `echo-reply` bukan firewall stateful. Dokumentasikan keterbatasan tersebut dan jangan menyamakan mekanismenya dengan inspeksi sesi stateful.

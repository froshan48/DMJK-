# Peran 3 — Insinyur Layanan

**Proyek:** Implementasi Jaringan Ritel Multi-Cabang  
**Skenario:** D, Tim 01  
**Server utama:** Server-DHCP-DNS `10.101.0.66`

## 1. Tujuan dan ruang lingkup

Insinyur Layanan bertanggung jawab menyediakan layanan jaringan yang digunakan host, yaitu DHCP, DNS, NAT, serta menilai kebutuhan port forwarding.

Tanggung jawab:
1. Mengonfigurasi IP statis server.
2. Mengaktifkan dan membuat pool DHCP untuk seluruh VLAN yang menggunakan DHCP.
3. Mengonfigurasi DHCP relay pada subinterface router.
4. Mengaktifkan DNS dan membuat record A.
5. Mengonfigurasi NAT overload untuk segmen yang diizinkan.
6. Mendokumentasikan status port forwarding berdasarkan kebutuhan dan desain.

## 2. Alamat server

| Server | IP | Mask | Gateway | DNS |
|---|---|---|---|---|
| Server-DHCP-DNS | `10.101.0.66` | `255.255.255.240` | `10.101.0.65` | `10.101.0.66` |
| Server-POS | `10.101.0.67` | `255.255.255.240` | `10.101.0.65` | `10.101.0.66` |
| Server-Inventaris | `10.101.0.68` | `255.255.255.240` | `10.101.0.65` | `10.101.0.66` |
| Server-Internet | `198.51.100.2` | `255.255.255.248` | `198.51.100.1` | Kosong |

Atur alamat melalui **Desktop > IP Configuration** atau **Config > FastEthernet0**.

Aktifkan HTTP dan HTTPS pada Server-POS, Server-Inventaris, dan Server-Internet melalui **Services > HTTP**. Pastikan HTTP dan HTTPS dalam kondisi On. Sesuaikan halaman `index.html` agar tiap server mudah dikenali saat pengujian.

## 3. DHCP

### 3.1 Pengaturan DHCP server

Pada Server-DHCP-DNS:
1. Buka **Services > DHCP**.
2. Atur **Service = On**.
3. Hapus atau ubah pool bawaan `serverPool`.
4. Buat setiap pool dengan nama, gateway, DNS, start IP, subnet mask, dan jumlah pengguna sesuai tabel.
5. Klik **Add** untuk menyimpan setiap pool.

Semua pool menggunakan DNS `10.101.0.66`.

| Pool | Gateway | Start IP | Subnet mask | Maksimum pengguna |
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

VLAN Server dan VLAN Manajemen menggunakan IP statis sehingga tidak dibuatkan pool DHCP.

### 3.2 DHCP relay

Karena broadcast DHCP tidak melewati router, tambahkan `ip helper-address` pada setiap subinterface yang melayani klien DHCP.

R-HQ:
```text
configure terminal
interface GigabitEthernet0/1.110
 ip helper-address 10.101.0.66
end
copy running-config startup-config
```

R-G1, R-G2, R-G3, dan R-G4:
```text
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

Jangan memasang helper pada VLAN Server dan Manajemen karena perangkat di kedua VLAN tersebut menggunakan alamat statis.

### 3.3 Pengaturan klien

Atur PC-Admin-HQ, seluruh PC-Kasir, dan seluruh PC-Gudang melalui **Desktop > IP Configuration > DHCP**. HP pelanggan diatur ke DHCP setelah terhubung ke access point.

Verifikasi dengan:
```text
ipconfig /all
```

Jika host mendapat alamat `169.254.x.x`, periksa status DHCP, kecocokan pool, helper-address, koneksi ke server, dan ACL yang mungkin memblokir DHCP.

## 4. DNS

Pada Server-DHCP-DNS:
1. Buka **Services > DNS**.
2. Atur **DNS Service = On**.
3. Tambahkan record A berikut.

| Name | Address |
|---|---|
| `pos.ritel.local` | `10.101.0.67` |
| `inventaris.ritel.local` | `10.101.0.68` |
| `web.internet.test` | `198.51.100.2` |

Klik **Add** pada setiap record dan pastikan DNS Service tetap On.

Catatan: DNS pada Packet Tracer tidak melakukan resolusi rekursif ke internet. Nama situs Server-Internet perlu ditambahkan secara manual seperti record di atas.

Pengujian dari PC:
```text
nslookup pos.ritel.local
```

Lanjutkan dengan membuka `https://pos.ritel.local` melalui Web Browser jika kebijakan ACL mengizinkan.

## 5. NAT overload

Kebijakan tutorial hanya mengizinkan:
- Administrasi HQ (`10.101.0.0/26`).
- WiFi pelanggan Gerai 1–4 (`10.101.8.64/26` sampai `10.101.11.64/26`).

Kasir dan Gudang tidak dimasukkan ke daftar NAT-ALLOW.

Konfigurasi pada R-HQ:
```text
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

G0/2 harus ditandai sebagai `ip nat inside` karena trafik WiFi gerai masuk ke R-HQ melalui R-WAN pada interface tersebut.

Verifikasi:
```text
show ip nat translations
show ip nat statistics
```

Uji dari PC-Admin-HQ dan HP pelanggan:
- Ping `198.51.100.2`.
- Buka `http://web.internet.test`.
- Pastikan terjemahan alamat muncul pada R-HQ.

Uji dari Kasir dan Gudang ke internet seharusnya gagal sesuai kebijakan jaringan.

## 6. Port forwarding

**Status pada tutorial: tidak dikonfigurasi.**

ACL OUTSIDE-IN di R-HQ hanya mengizinkan trafik balasan yang sesuai dan menolak trafik masuk lainnya. Tutorial juga menyatakan tidak ada layanan internal yang dibuka ke internet dan tidak ada port forwarding.

Dengan demikian:
- Jangan membuat aturan port forwarding yang tidak diminta.
- Jangan menyatakan server POS atau Inventaris dapat diakses langsung dari internet.
- Jika port forwarding diminta pada pengembangan berikutnya, kebutuhan layanan, alamat server tujuan, port internal/eksternal, dan perubahan kebijakan keamanan harus disepakati terlebih dahulu.

## 7. Verifikasi layanan

| Pengujian | Hasil yang diharapkan |
|---|---|
| PC-Admin-HQ meminta DHCP | Mendapat alamat `10.101.0.2–10.101.0.62` |
| PC-Kasir-G1 meminta DHCP | Mendapat alamat `10.101.8.2–10.101.8.14` |
| PC-Gudang-G1 meminta DHCP | Mendapat alamat `10.101.8.18–10.101.8.30` |
| HP-Pelanggan-G1 meminta DHCP | Mendapat alamat `10.101.8.66–10.101.8.126` |
| `nslookup pos.ritel.local` | Mengarah ke `10.101.0.67` |
| PC-Admin-HQ membuka server internet | Berhasil melalui NAT |
| HP pelanggan membuka server internet | Berhasil melalui NAT |
| Kasir/Gudang mengakses internet | Gagal sesuai kebijakan |
| `show ip nat translations` | Menampilkan translasi saat trafik keluar dibuat |

## 8. Dokumentasi as-built layanan

Catat:
1. IP statis dan gateway seluruh server.
2. Daftar pool DHCP beserta rentang aktual.
3. Subinterface yang menggunakan helper-address.
4. Daftar record DNS.
5. Konfigurasi NAT-ALLOW dan interface inside/outside.
6. Status port forwarding: tidak diterapkan.
7. Bukti `ipconfig /all`, `nslookup`, `show ip nat translations`, dan `show ip nat statistics`.
8. Kendala layanan dan tindakan perbaikannya.

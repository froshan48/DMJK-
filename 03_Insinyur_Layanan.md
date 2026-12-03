# Insinyur Layanan

> **Fokus peran:** Mengonfigurasi server, DHCP, DHCP relay, DNS, NAT, dan menguji layanan jaringan.

**Dokumen:** `03_Insinyur_Layanan.md`  
**Urutan pengerjaan:** 3 dari 4

---

**Nama file yang disarankan:** `03_Insinyur_Layanan.md`

## **1. Tujuan dokumen**

Insinyur Layanan bertanggung jawab memastikan perangkat pengguna memperoleh konfigurasi jaringan dan dapat menggunakan layanan yang dibutuhkan.

Layanan yang dikerjakan:

1. IP statis pada server.
2. DHCP untuk PC dan HP pelanggan.
3. DHCP relay pada router.
4. DNS untuk penerjemahan nama domain.
5. NAT overload agar segmen yang diizinkan dapat mengakses Server-Internet.
6. Pemeriksaan kebutuhan port forwarding.

**Prasyarat:** Dokumen Addressing dan Routing sudah selesai. Router, VLAN, trunk, subinterface, dan rute harus berfungsi terlebih dahulu. Jika DHCP dibuat sebelum jalur ke server tersedia, klien dapat gagal memperoleh alamat IP.

## **2. Konfigurasi alamat IP server**

Seluruh server terhubung ke SW-HQ pada VLAN 120, kecuali Server-Internet yang terhubung ke R-ISP.

### **2.1 Server-DHCP-DNS**

1. Klik **Server-DHCP-DNS**.
2. Buka tab **Desktop**.
3. Pilih **IP Configuration**.
4. Pilih **Static**.
5. Isi:

| Kolom           | Nilai             |
| --------------- | ----------------- |
| IPv4 Address    | `10.101.0.66`     |
| Subnet Mask     | `255.255.255.240` |
| Default Gateway | `10.101.0.65`     |
| DNS Server      | `10.101.0.66`     |

6. Tutup jendela setelah selesai.

Server ini harus memakai IP statis karena perangkat lain akan mengandalkan alamat `10.101.0.66` untuk meminta DHCP dan DNS.

### **2.2 Server-POS**

1. Klik **Server-POS**.
2. Buka **Desktop → IP Configuration**.
3. Pilih **Static**.
4. Isi:

| Kolom           | Nilai             |
| --------------- | ----------------- |
| IPv4 Address    | `10.101.0.67`     |
| Subnet Mask     | `255.255.255.240` |
| Default Gateway | `10.101.0.65`     |
| DNS Server      | `10.101.0.66`     |

### **2.3 Server-Inventaris**

1. Klik **Server-Inventaris**.
2. Buka **Desktop → IP Configuration**.
3. Pilih **Static**.
4. Isi:

| Kolom           | Nilai             |
| --------------- | ----------------- |
| IPv4 Address    | `10.101.0.68`     |
| Subnet Mask     | `255.255.255.240` |
| Default Gateway | `10.101.0.65`     |
| DNS Server      | `10.101.0.66`     |

### **2.4 Server-Internet**

1. Klik **Server-Internet**.
2. Buka **Desktop → IP Configuration**.
3. Pilih **Static**.
4. Isi:

| Kolom           | Nilai             |
| --------------- | ----------------- |
| IPv4 Address    | `198.51.100.2`    |
| Subnet Mask     | `255.255.255.248` |
| Default Gateway | `198.51.100.1`    |
| DNS Server      | Kosongkan         |

Server-Internet berada di jaringan simulasi luar, bukan di jaringan privat HQ.

## **3. Mengaktifkan HTTP dan HTTPS**

Server-POS, Server-Inventaris, dan Server-Internet menyediakan halaman web untuk pengujian.

Lakukan langkah berikut pada ketiga server:

1. Klik server.
2. Buka tab **Services**.
3. Pilih **HTTP**.
4. Pastikan layanan **HTTP** berada pada posisi **On**.
5. Pastikan layanan **HTTPS** juga **On**.
6. Cari bagian halaman `index.html`.
7. Klik tombol **Edit** jika ingin mengubah isi halaman.
8. Masukkan teks identitas server.
9. Simpan perubahan.

Contoh isi halaman Server-POS:

```
<html>
<head>
    <title>Server POS</title>
</head>
<body>
    <h1>SERVER POS RITEL</h1>
    <p>Layanan Point of Sale kantor pusat.</p>
</body>
</html>
```

Contoh isi halaman Server-Inventaris:

```
<html>
<head>
    <title>Server Inventaris</title>
</head>
<body>
    <h1>SERVER INVENTARIS RITEL</h1>
    <p>Layanan pengelolaan inventaris kantor pusat.</p>
</body>
</html>
```

Contoh isi halaman Server-Internet:

```
<html>
<head>
    <title>Server Internet</title>
</head>
<body>
    <h1>SERVER INTERNET SIMULASI</h1>
    <p>Halaman untuk pengujian koneksi internet proyek.</p>
</body>
</html>
```

**Tujuannya:** ketika browser berhasil membuka server, kita dapat mengetahui server mana yang sedang diakses.

## **4. Konfigurasi DHCP**

### **4.1 Memahami fungsi DHCP**

DHCP memberikan alamat IP secara otomatis kepada perangkat pengguna.

Tanpa DHCP, setiap PC harus diatur satu per satu secara manual. Dengan DHCP, PC cukup memilih DHCP dan server akan memberikan alamat IP, subnet mask, gateway, serta DNS.

Pada proyek ini DHCP digunakan untuk:

- PC-Admin-HQ.
- PC-Kasir-G1 sampai G4.
- PC-Gudang-G1 sampai G4.
- HP-Pelanggan-G1 sampai G4.

Server, switch manajemen, dan laptop manajemen menggunakan IP statis.

### **4.2 Membuka layanan DHCP**

1. Klik **Server-DHCP-DNS**.
2. Buka tab **Services**.
3. Pilih **DHCP**.
4. Ubah **Service** menjadi **On**.
5. Periksa pool bawaan bernama `serverPool`.
6. Hapus pool tersebut atau ubah menjadi pool pertama.
7. Masukkan pool sesuai tabel.
8. Klik **Add** setiap selesai membuat satu pool.

Semua pool menggunakan DNS:

```
10.101.0.66
```

### **4.3 Pool DHCP HQ**

Buat pool berikut:

| Kolom                   | Nilai             |
| ----------------------- | ----------------- |
| Pool Name               | `HQ-Administrasi` |
| Default Gateway         | `10.101.0.1`      |
| DNS Server              | `10.101.0.66`     |
| Start IP Address        | `10.101.0.2`      |
| Subnet Mask             | `255.255.255.192` |
| Maximum Number of Users | `61`              |

Klik **Add**.

Rentang alamat yang dibagikan adalah `10.101.0.2` sampai `10.101.0.62`.

### **4.4 Pool DHCP Gerai 1**

**G1-Kasir**

| Kolom                   | Nilai             |
| ----------------------- | ----------------- |
| Pool Name               | `G1-Kasir`        |
| Default Gateway         | `10.101.8.1`      |
| DNS Server              | `10.101.0.66`     |
| Start IP Address        | `10.101.8.2`      |
| Subnet Mask             | `255.255.255.240` |
| Maximum Number of Users | `13`              |

**G1-Gudang**

| Kolom                   | Nilai             |
| ----------------------- | ----------------- |
| Pool Name               | `G1-Gudang`       |
| Default Gateway         | `10.101.8.17`     |
| DNS Server              | `10.101.0.66`     |
| Start IP Address        | `10.101.8.18`     |
| Subnet Mask             | `255.255.255.240` |
| Maximum Number of Users | `13`              |

**G1-WiFi**

| Kolom                   | Nilai             |
| ----------------------- | ----------------- |
| Pool Name               | `G1-WiFi`         |
| Default Gateway         | `10.101.8.65`     |
| DNS Server              | `10.101.0.66`     |
| Start IP Address        | `10.101.8.66`     |
| Subnet Mask             | `255.255.255.192` |
| Maximum Number of Users | `61`              |

### **4.5 Pool DHCP Gerai 2**

**G2-Kasir**

| Kolom                   | Nilai             |
| ----------------------- | ----------------- |
| Pool Name               | `G2-Kasir`        |
| Default Gateway         | `10.101.9.1`      |
| DNS Server              | `10.101.0.66`     |
| Start IP Address        | `10.101.9.2`      |
| Subnet Mask             | `255.255.255.240` |
| Maximum Number of Users | `13`              |

**G2-Gudang**

| Kolom                   | Nilai             |
| ----------------------- | ----------------- |
| Pool Name               | `G2-Gudang`       |
| Default Gateway         | `10.101.9.17`     |
| DNS Server              | `10.101.0.66`     |
| Start IP Address        | `10.101.9.18`     |
| Subnet Mask             | `255.255.255.240` |
| Maximum Number of Users | `13`              |

**G2-WiFi**

| Kolom                   | Nilai             |
| ----------------------- | ----------------- |
| Pool Name               | `G2-WiFi`         |
| Default Gateway         | `10.101.9.65`     |
| DNS Server              | `10.101.0.66`     |
| Start IP Address        | `10.101.9.66`     |
| Subnet Mask             | `255.255.255.192` |
| Maximum Number of Users | `61`              |

### **4.6 Pool DHCP Gerai 3**

**G3-Kasir**

| Kolom                   | Nilai             |
| ----------------------- | ----------------- |
| Pool Name               | `G3-Kasir`        |
| Default Gateway         | `10.101.10.1`     |
| DNS Server              | `10.101.0.66`     |
| Start IP Address        | `10.101.10.2`     |
| Subnet Mask             | `255.255.255.240` |
| Maximum Number of Users | `13`              |

**G3-Gudang**

| Kolom                   | Nilai             |
| ----------------------- | ----------------- |
| Pool Name               | `G3-Gudang`       |
| Default Gateway         | `10.101.10.17`    |
| DNS Server              | `10.101.0.66`     |
| Start IP Address        | `10.101.10.18`    |
| Subnet Mask             | `255.255.255.240` |
| Maximum Number of Users | `13`              |

**G3-WiFi**

| Kolom                   | Nilai             |
| ----------------------- | ----------------- |
| Pool Name               | `G3-WiFi`         |
| Default Gateway         | `10.101.10.65`    |
| DNS Server              | `10.101.0.66`     |
| Start IP Address        | `10.101.10.66`    |
| Subnet Mask             | `255.255.255.192` |
| Maximum Number of Users | `61`              |

### **4.7 Pool DHCP Gerai 4**

**G4-Kasir**

| Kolom                   | Nilai             |
| ----------------------- | ----------------- |
| Pool Name               | `G4-Kasir`        |
| Default Gateway         | `10.101.11.1`     |
| DNS Server              | `10.101.0.66`     |
| Start IP Address        | `10.101.11.2`     |
| Subnet Mask             | `255.255.255.240` |
| Maximum Number of Users | `13`              |

**G4-Gudang**

| Kolom                   | Nilai             |
| ----------------------- | ----------------- |
| Pool Name               | `G4-Gudang`       |
| Default Gateway         | `10.101.11.17`    |
| DNS Server              | `10.101.0.66`     |
| Start IP Address        | `10.101.11.18`    |
| Subnet Mask             | `255.255.255.240` |
| Maximum Number of Users | `13`              |

**G4-WiFi**

| Kolom                   | Nilai             |
| ----------------------- | ----------------- |
| Pool Name               | `G4-WiFi`         |
| Default Gateway         | `10.101.11.65`    |
| DNS Server              | `10.101.0.66`     |
| Start IP Address        | `10.101.11.66`    |
| Subnet Mask             | `255.255.255.192` |
| Maximum Number of Users | `61`              |

### **4.8 Memeriksa daftar DHCP**

Total pool yang harus tersedia adalah 13:

- 1 pool HQ.
- 3 pool G1.
- 3 pool G2.
- 3 pool G3.
- 3 pool G4.

Tidak perlu membuat pool DHCP untuk VLAN SERVER, VLAN MGMT HQ, atau VLAN MGMT gerai karena perangkat di VLAN tersebut menggunakan IP statis.

**Periksa setiap pool:** nama, gateway, DNS, Start IP, subnet mask, dan jumlah pengguna. Kesalahan pada satu pool dapat membuat perangkat di gerai tersebut mendapatkan IP yang salah.

## **5. Konfigurasi DHCP relay**

### **5.1 Mengapa DHCP relay diperlukan?**

Server DHCP berada di HQ, sedangkan sebagian besar klien berada di gerai.

Permintaan DHCP awal menggunakan broadcast. Router tidak meneruskan broadcast DHCP secara otomatis ke jaringan lain.

Karena itu, router perlu diberi perintah `ip helper-address` untuk meneruskan permintaan ke Server-DHCP-DNS.

### **5.2 DHCP relay pada R-HQ**

Klik **R-HQ → CLI**, lalu masukkan:

```
enable
configure terminal

interface GigabitEthernet0/1.110
 ip helper-address 10.101.0.66
exit

end
copy running-config startup-config
```

Perintah ini diperlukan agar PC Admin HQ dapat menghubungi server DHCP.

### **5.3 DHCP relay pada R-G1**

```
enable
configure terminal

interface GigabitEthernet0/0.210
 ip helper-address 10.101.0.66
exit

interface GigabitEthernet0/0.220
 ip helper-address 10.101.0.66
exit

interface GigabitEthernet0/0.230
 ip helper-address 10.101.0.66
exit

end
copy running-config startup-config
```

### **5.4 DHCP relay pada R-G2**

Perintah sama, tetapi tetap dijalankan pada perangkat R-G2:

```
enable
configure terminal

interface GigabitEthernet0/0.210
 ip helper-address 10.101.0.66
exit

interface GigabitEthernet0/0.220
 ip helper-address 10.101.0.66
exit

interface GigabitEthernet0/0.230
 ip helper-address 10.101.0.66
exit

end
copy running-config startup-config
```

### **5.5 DHCP relay pada R-G3**

```
enable
configure terminal

interface GigabitEthernet0/0.210
 ip helper-address 10.101.0.66
exit

interface GigabitEthernet0/0.220
 ip helper-address 10.101.0.66
exit

interface GigabitEthernet0/0.230
 ip helper-address 10.101.0.66
exit

end
copy running-config startup-config
```

### **5.6 DHCP relay pada R-G4**

```
enable
configure terminal

interface GigabitEthernet0/0.210
 ip helper-address 10.101.0.66
exit

interface GigabitEthernet0/0.220
 ip helper-address 10.101.0.66
exit

interface GigabitEthernet0/0.230
 ip helper-address 10.101.0.66
exit

end
copy running-config startup-config
```

Jangan memasang helper-address pada VLAN SERVER dan VLAN MGMT karena perangkat pada VLAN tersebut menggunakan IP statis.

## **6. Mengatur PC pengguna ke DHCP**

### **6.1 PC-Admin-HQ**

1. Klik PC-Admin-HQ.
2. Buka **Desktop**.
3. Pilih **IP Configuration**.
4. Klik **DHCP**.
5. Tunggu sampai informasi IP muncul.

Hasil yang diharapkan:

- IP: `10.101.0.2–10.101.0.62`.
- Mask: `255.255.255.192`.
- Gateway: `10.101.0.1`.
- DNS: `10.101.0.66`.

### **6.2 PC-Kasir seluruh gerai**

Lakukan pada PC-Kasir-G1, G2, G3, dan G4:

1. Klik PC.
2. Buka **Desktop**.
3. Pilih **IP Configuration**.
4. Klik **DHCP**.
5. Tunggu sampai alamat muncul.

| PC          | Rentang IP yang benar      | Gateway       |
| ----------- | -------------------------- | ------------- |
| PC-Kasir-G1 | `10.101.8.2–10.101.8.14`   | `10.101.8.1`  |
| PC-Kasir-G2 | `10.101.9.2–10.101.9.14`   | `10.101.9.1`  |
| PC-Kasir-G3 | `10.101.10.2–10.101.10.14` | `10.101.10.1` |
| PC-Kasir-G4 | `10.101.11.2–10.101.11.14` | `10.101.11.1` |

### **6.3 PC-Gudang seluruh gerai**

Lakukan pada PC-Gudang-G1, G2, G3, dan G4:

1. Klik PC.
2. Buka **Desktop**.
3. Pilih **IP Configuration**.
4. Klik **DHCP**.
5. Tunggu sampai alamat muncul.

| PC           | Rentang IP yang benar       | Gateway        |
| ------------ | --------------------------- | -------------- |
| PC-Gudang-G1 | `10.101.8.18–10.101.8.30`   | `10.101.8.17`  |
| PC-Gudang-G2 | `10.101.9.18–10.101.9.30`   | `10.101.9.17`  |
| PC-Gudang-G3 | `10.101.10.18–10.101.10.30` | `10.101.10.17` |
| PC-Gudang-G4 | `10.101.11.18–10.101.11.30` | `10.101.11.17` |

### **6.4 Memeriksa alamat klien**

Pada setiap PC, buka:

**Desktop → Command Prompt**

Masukkan:

```
ipconfig /all
```

Periksa IP, subnet mask, gateway, dan DNS.

Jika alamat yang muncul adalah `169.254.x.x`, PC belum memperoleh alamat DHCP. Jangan langsung mengubahnya menjadi statis. Periksa:

1. Apakah DHCP Service sudah On?
2. Apakah pool untuk VLAN tersebut sudah dibuat?
3. Apakah Start IP dan gateway benar?
4. Apakah port switch masuk VLAN yang benar?
5. Apakah trunk ke router sudah aktif?
6. Apakah helper-address benar?
7. Apakah jalur routing menuju Server-DHCP-DNS tersedia?
8. Apakah ACL memblokir DHCP?

## **7. Konfigurasi DNS**

### **7.1 Fungsi DNS**

DNS mengubah nama domain menjadi alamat IP.

Contoh:

```
pos.ritel.local
```

akan diterjemahkan menjadi:

```
10.101.0.67
```

Dengan DNS, pengguna tidak harus mengingat alamat IP server.

### **7.2 Mengaktifkan DNS**

1. Klik Server-DHCP-DNS.
2. Buka **Services**.
3. Pilih **DNS**.
4. Ubah **DNS Service** menjadi **On**.
5. Tambahkan record berikut.

| Name                     | Type     | Address        |
| ------------------------ | -------- | -------------- |
| `pos.ritel.local`        | A Record | `10.101.0.67`  |
| `inventaris.ritel.local` | A Record | `10.101.0.68`  |
| `web.internet.test`      | A Record | `198.51.100.2` |

Setiap selesai menambahkan satu record, klik **Add**.

### **7.3 Menguji DNS**

Dari PC yang telah memperoleh alamat DHCP:

```
nslookup pos.ritel.local
```

Hasil yang diharapkan:

```
10.101.0.67
```

Kemudian:

```
nslookup inventaris.ritel.local
```

Hasil yang diharapkan:

```
10.101.0.68
```

Untuk server internet:

```
nslookup web.internet.test
```

Hasil yang diharapkan:

```
198.51.100.2
```

DNS Packet Tracer tidak melakukan resolusi rekursif ke internet. Nama Server-Internet harus dimasukkan secara manual seperti pada tabel.

## **8. Konfigurasi NAT overload di R-HQ**

### **8.1 Fungsi NAT**

NAT mengubah alamat IP privat internal menjadi alamat IP publik simulasi saat perangkat mengakses jaringan luar.

Pada proyek ini, hanya segmen berikut yang boleh menggunakan NAT:

- ADMIN HQ: `10.101.0.0/26`.
- WiFi G1: `10.101.8.64/26`.
- WiFi G2: `10.101.9.64/26`.
- WiFi G3: `10.101.10.64/26`.
- WiFi G4: `10.101.11.64/26`.

Kasir dan Gudang tidak dimasukkan ke daftar NAT-ALLOW.

### **8.2 Membuat ACL standard NAT-ALLOW**

Klik **R-HQ → CLI**, lalu masukkan:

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
```

ACL standard ini memilih alamat sumber yang boleh diterjemahkan NAT.

### **8.3 Menentukan interface inside dan outside**

Masukkan:

```
interface GigabitEthernet0/1.110
 ip nat inside
exit

interface GigabitEthernet0/2
 ip nat inside
exit

interface GigabitEthernet0/0
 ip nat outside
exit
```

Penjelasan:

- G0/1.110 adalah sumber trafik dari ADMIN HQ.
- G0/2 adalah jalur masuk trafik dari R-WAN, termasuk WiFi gerai.
- G0/0 adalah jalur keluar menuju ISP.

G0/2 wajib ditandai sebagai `ip nat inside` karena trafik WiFi gerai masuk ke R-HQ melalui R-WAN pada interface tersebut.

### **8.4 Mengaktifkan NAT overload**

```
ip nat inside source list NAT-ALLOW interface GigabitEthernet0/0 overload

end
copy running-config startup-config
```

`overload` memungkinkan banyak perangkat internal menggunakan satu alamat IP publik dengan membedakan sesi melalui nomor port.

### **8.5 Verifikasi NAT**

Pada R-HQ:

```
show ip nat translations
show ip nat statistics
```

Setelah PC-Admin-HQ atau HP pelanggan melakukan akses ke Server-Internet, tabel translasi harus menunjukkan alamat sumber privat yang diterjemahkan ke alamat publik R-HQ, yaitu `203.0.115.2`.

## **9. Port forwarding**

**Status port forwarding: tidak diterapkan.**

Tutorial tidak membuka layanan internal agar dapat diakses langsung dari internet. Tidak ada aturan port forwarding yang dibuat.

Karena itu:

- Jangan membuat konfigurasi port forwarding sendiri.
- Jangan menyatakan Server-POS bisa diakses langsung dari internet.
- Jangan menyatakan Server-Inventaris bisa diakses langsung dari internet.
- Jika kebutuhan port forwarding muncul pada pengembangan berikutnya, tentukan server tujuan, alamat IP, port layanan, dan aturan keamanan terlebih dahulu.

## **10. Pengujian layanan**

| Pengujian                            | Hasil yang diharapkan                  |
| ------------------------------------ | -------------------------------------- |
| PC-Admin-HQ meminta DHCP             | Mendapat IP `10.101.0.2–10.101.0.62`   |
| PC-Kasir-G1 meminta DHCP             | Mendapat IP `10.101.8.2–10.101.8.14`   |
| PC-Gudang-G1 meminta DHCP            | Mendapat IP `10.101.8.18–10.101.8.30`  |
| HP-Pelanggan-G1 meminta DHCP         | Mendapat IP `10.101.8.66–10.101.8.126` |
| `nslookup pos.ritel.local`           | Mengarah ke `10.101.0.67`              |
| `nslookup inventaris.ritel.local`    | Mengarah ke `10.101.0.68`              |
| PC-Admin-HQ membuka Server-Internet  | Berhasil melalui NAT                   |
| HP pelanggan membuka Server-Internet | Berhasil melalui NAT                   |
| Kasir mengakses internet             | Gagal sesuai kebijakan                 |
| Gudang mengakses internet            | Gagal sesuai kebijakan                 |

Ulangi pengujian DHCP dan DNS pada semua gerai. Jangan hanya menguji Gerai 1.

## **11. Dokumentasi as-built layanan**

Catat:

1. IP statis seluruh server.
2. Status HTTP dan HTTPS.
3. Daftar 13 pool DHCP.
4. Rentang IP yang dibagikan setiap pool.
5. Daftar subinterface yang menggunakan helper-address.
6. Daftar record DNS.
7. Konfigurasi NAT-ALLOW.
8. Interface inside dan outside.
9. Hasil `show ip nat translations`.
10. Hasil `show ip nat statistics`.
11. Status port forwarding: tidak diterapkan.
12. Kendala dan tindakan perbaikan.

**Hasil akhir Peran 3:** DHCP, DNS, dan NAT sudah berfungsi sesuai kebijakan. Pekerjaan diteruskan ke Insinyur Keamanan untuk membatasi akses antarsegmen.

03_insinyur_layanan(1).md

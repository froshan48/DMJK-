# Peran 2 — Insinyur Routing

**Fokus:** konektivitas antar-lokasi, interface router, static route, default route, route summary, dan pemulihan jalur.

## 1. Tanggung jawab untuk persiapan UAS

Insinyur Routing memimpin latihan pada:
- Menemukan fault interface atau WAN.
- Memeriksa status interface dan kecocokan alamat link.
- Memeriksa rute menuju jaringan lain.
- Menentukan next-hop yang benar.
- Memperbaiki static route/default route yang salah.
- Menguji konektivitas antar-lokasi.
- Menjelaskan apa yang tetap berjalan saat satu link diputus.

Pada praktik individual, tugas memperbaiki fault dapat berisi masalah routing. Walaupun demikian, semua peserta tetap harus memahami cara membaca tabel routing.

## 2. Pemeriksaan awal router

Jalankan pada router yang relevan:
```text
show ip interface brief
show ip route
show running-config
```

Bila interface down:
1. Periksa apakah kabel terpasang pada port yang benar.
2. Periksa apakah interface `administratively down`.
3. Periksa apakah interface di sisi lawan aktif.
4. Periksa jenis kabel dan modul serial bila digunakan.
5. Periksa alamat IP dan subnet mask kedua ujung link.

Perintah untuk mengaktifkan interface:
```text
configure terminal
interface <INTERFACE>
 no shutdown
exit
```

Jangan menjalankan `no shutdown` sebelum memastikan interface dan kabel yang dimaksud benar.

## 3. Memahami status interface

| Status | Arti umum | Pemeriksaan |
|---|---|---|
| `up/up` | Link dan protokol aktif | Lanjut uji IP |
| `administratively down/down` | Interface dimatikan lewat konfigurasi | `no shutdown` |
| `down/down` | Tidak ada link fisik atau sisi lawan bermasalah | Kabel, port, perangkat lawan |
| `up/down` | Fisik aktif, protokol line bermasalah | Encapsulation, clocking serial, sisi lawan |

Pada link serial, `clock rate` hanya dipasang pada sisi DCE. Periksa sisi DCE sebelum mengaturnya.

## 4. Membaca tabel routing

Perintah:
```text
show ip route
```

Hal penting:
- `C` = connected, jaringan terhubung langsung.
- `L` = local, alamat interface router.
- `S` = static route.
- `S*` = kandidat default route.
- Next-hop = alamat router berikutnya yang harus menerima paket.

Jika jaringan tujuan tidak ada di tabel routing, router tidak mengetahui jalur menuju jaringan itu.

## 5. Pola static route

Format:
```text
ip route <NETWORK-TUJUAN> <SUBNET-MASK> <NEXT-HOP>
```

Contoh latihan:
```text
ip route 192.0.2.0 255.255.255.0 172.16.0.2
```

Artinya, untuk mencapai `192.0.2.0/24`, router meneruskan paket ke next-hop `172.16.0.2`.

Default route:
```text
ip route 0.0.0.0 0.0.0.0 <NEXT-HOP>
```

Default route digunakan untuk tujuan yang tidak memiliki rute lebih spesifik.

Hapus rute yang salah dengan menuliskan ulang perintah yang sama diawali `no`:
```text
no ip route <NETWORK-TUJUAN> <SUBNET-MASK> <NEXT-HOP-LAMA>
```

Kemudian masukkan rute yang benar dari tabel addressing/topologi. Jangan menebak next-hop.

## 6. Uji konektivitas secara bertahap

Lakukan dari dekat ke jauh:
1. Ping alamat interface router lokal/gateway.
2. Ping next-hop WAN.
3. Ping loopback router lokasi lain jika digunakan.
4. Ping alamat server tujuan.
5. Uji layanan aplikasi setelah jalur IP terbukti.

Contoh:
```text
ping <GATEWAY-LOKAL>
ping <NEXT-HOP-WAN>
traceroute <IP-TUJUAN>
show ip route
```

Pada PC:
```text
ipconfig /all
ping <GATEWAY>
ping <IP-TUJUAN>
tracert <IP-TUJUAN>
```

Jika gateway lokal gagal, jangan langsung menyalahkan routing WAN. Periksa VLAN, port, alamat klien, dan gateway terlebih dahulu.

## 7. Diagnosis fault routing

| Gejala | Kemungkinan lapisan | Uji pembeda |
|---|---|---|
| Gateway lokal berhasil, jaringan cabang gagal | Routing/WAN | `show ip route`, ping next-hop |
| Router tidak dapat ping next-hop | Link WAN/interface | `show ip interface brief`, ping peer |
| Satu cabang gagal, cabang lain berhasil | Rute spesifik atau link cabang | Cek interface dan route cabang itu |
| Jalur pergi ada tetapi balasan tidak kembali | Rute balik | Periksa tabel routing di kedua arah |
| Hanya alamat tertentu gagal | Prefix/mask atau rute lebih spesifik | `show ip route <IP>` bila didukung; cek mask dan route |

Perintah pembeda lebih penting daripada menebak penyebab dari satu hasil ping.

## 8. Latihan skenario kegagalan

Sebelum simulasi:
- Tentukan link yang akan diputus sesuai rancangan dan file latihan.
- Catat pengujian yang berhasil sebelum link diputus.
- Tentukan jaringan/layanan yang seharusnya terdampak.
- Tentukan jaringan/layanan yang seharusnya tetap berjalan.

Saat simulasi:
1. Putuskan satu link yang ditentukan.
2. Tunggu konvergensi atau perubahan status sesuai teknologi yang dipakai.
3. Jalankan kembali pengujian yang sama.
4. Catat jalur/layanan yang gagal.
5. Catat layanan yang tetap berjalan.
6. Pulihkan link dan pastikan jaringan kembali normal.

Jika topologi tidak memiliki redundansi untuk link tersebut, jangan mengklaim layanan tetap berjalan. Jelaskan secara tepat bahwa jalur yang bergantung pada link itu terputus.

Perintah bukti:
```text
show ip interface brief
show ip route
ping <TUJUAN>
traceroute <TUJUAN>
```

## 9. Koordinasi dengan tiga peran lain

- Addressing: menerima network, mask, gateway, dan alamat WAN yang benar.
- Layanan: memastikan rute menuju server DHCP/DNS tersedia dari lokasi klien.
- Keamanan: memastikan kegagalan koneksi bukan akibat ACL yang menolak paket.

## 10. Bukti lembar verifikasi

Minimal catat:
```text
show ip interface brief
show ip route
ping <NEXT-HOP>
ping <IP-TUJUAN>
traceroute <IP-TUJUAN>
```

Tulis hostname perangkat sebelum output agar pemeriksa tahu perintah dijalankan di router mana.

## 11. Checklist sebelum selesai

- [ ] Semua interface yang diperlukan aktif.
- [ ] Alamat kedua ujung link berada pada subnet yang sama.
- [ ] Next-hop dapat dijangkau.
- [ ] Rute tujuan tersedia.
- [ ] Rute balik tersedia.
- [ ] Konektivitas antar-lokasi diuji.
- [ ] Uji kegagalan dilakukan sebelum/sesudah link diputus.
- [ ] Dampak dan layanan yang tetap berjalan dicatat.
- [ ] Konfigurasi disimpan.

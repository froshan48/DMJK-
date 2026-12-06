# Peran 1 — Perancang Addressing

**Fokus:** subnet/VLSM, VLAN, gateway, port switch, dokumentasi addressing, dan penambahan segmen baru.

## 1. Tanggung jawab untuk persiapan UAS

Perancang Addressing memimpin latihan pada:
- Memeriksa apakah alamat IP, subnet mask, gateway, dan VLAN cocok.
- Menemukan fault addressing atau VLAN.
- Memeriksa access port dan trunk pada switch.
- Menghitung subnet baru dari blok alamat yang masih tersedia.
- Menyusun tabel subnet, VLAN, gateway, rentang host, dan broadcast.
- Memastikan segmen baru tidak bertabrakan dengan subnet yang sudah ada.

Pada tugas 16.2 nomor 3, Perancang Addressing menjadi penanggung jawab perhitungan subnet dan konfigurasi VLAN. Insinyur Layanan membantu membuat DHCP pool.

## 2. Langkah awal ketika menerima file

1. Buka file awal Packet Tracer.
2. Simpan sebagai file kerja pribadi.
3. Baca lembar parameter W.
4. Catat seluruh subnet yang sudah digunakan.
5. Catat VLAN ID, nama VLAN, gateway, dan interface yang terhubung.
6. Jangan mengubah alamat sebelum memahami blok yang tersedia.

Periksa perangkat:
```text
show ip interface brief
show vlan brief
show interfaces trunk
show running-config
```

Pada switch, periksa juga port yang digunakan:
```text
show interfaces status
show running-config
```

## 3. Cara menghitung subnet dari blok sisa

### Langkah A — Tentukan kebutuhan host

Catat jumlah host yang diminta soal. Tambahkan kebutuhan alamat jaringan, broadcast, dan gateway ke perhitungan kapasitas subnet.

### Langkah B — Cari prefix

Gunakan rumus:

`2^h - 2 >= jumlah host`

`h` adalah jumlah bit host. Prefix adalah `32 - h`.

Contoh latihan: kebutuhan 25 host.
- 2^4 − 2 = 14, belum cukup.
- 2^5 − 2 = 30, cukup.
- Berarti butuh 5 bit host atau prefix `/27`.
- Mask `/27` adalah `255.255.255.224`.

Contoh tersebut hanya latihan hitung, bukan alamat untuk parameter W.

### Langkah C — Tentukan network boundary

Ukuran blok subnet adalah `256 - nilai mask pada oktet yang berubah`.

Contoh `/27`: mask `255.255.255.224`, ukuran blok 32. Network dimulai pada kelipatan 32 di oktet terakhir: `.0`, `.32`, `.64`, `.96`, dan seterusnya.

### Langkah D — Pilih ruang yang benar-benar kosong

- Cocokkan dengan tabel subnet file awal.
- Pastikan network baru tidak overlap dengan subnet lama.
- Pastikan subnet berada di blok sisa yang diizinkan soal.
- Catat network ID, host pertama, host terakhir, broadcast, mask, dan gateway.
- Sisakan alamat untuk perangkat jaringan sesuai ketentuan soal.

## 4. Tabel kerja subnet baru

| Parameter | Nilai dari soal/perhitungan |
|---|---|
| Nama segmen | ... |
| Kebutuhan host | ... |
| Network/prefix | ... |
| Subnet mask | ... |
| Gateway | ... |
| Rentang host | ... |
| Broadcast | ... |
| VLAN ID | ... |
| Switch dan port | ... |
| Router/interface gateway | ... |

Jangan mengisi tabel dengan alamat dari proyek Tim 01 jika lembar soal memberikan parameter W yang berbeda.

## 5. Membuat VLAN pada switch

Contoh pola perintah. Ganti `<ID>` dan `<NAMA>` sesuai hasil rancangan:

```text
enable
configure terminal
vlan <ID>
 name <NAMA>
exit
```

Mengatur port access:
```text
interface <PORT-KLIEN>
 switchport mode access
 switchport access vlan <ID>
 spanning-tree portfast
exit
```

Mengatur trunk ke router atau switch lain:
```text
interface <PORT-TRUNK>
 switchport mode trunk
 switchport trunk allowed vlan add <ID>
 no shutdown
exit
```

Catatan:
- Jangan mengubah trunk yang sudah benar secara sembarangan.
- Jika trunk sudah memiliki daftar VLAN, gunakan `add` agar VLAN lama tidak terhapus.
- Pastikan interface yang dipilih sesuai kabel/topologi.

Verifikasi:
```text
show vlan brief
show interfaces trunk
show running-config
```

## 6. Gateway segmen baru

Jika jaringan menggunakan router-on-a-stick, gateway dibuat pada subinterface router. Contoh pola:

```text
interface <INTERFACE-FISIK>.<ID>
 encapsulation dot1Q <ID>
 ip address <GATEWAY> <MASK>
 no shutdown
exit
```

Perancang Addressing menyiapkan nilai VLAN, gateway, dan mask. Insinyur Routing memeriksa jalur routing yang dibutuhkan.

## 7. Jenis fault yang harus bisa dikenali

| Gejala | Hal yang diperiksa | Perintah pembeda |
|---|---|---|
| Klien mendapat IP tetapi tidak bisa mencapai gateway | IP/mask/gateway klien, VLAN port | `ipconfig`, `show vlan brief` |
| Hanya satu kelompok port yang gagal | Access VLAN salah | `show vlan brief`, `show running-config` |
| VLAN ada di switch tetapi tidak lewat trunk | Allowed VLAN/trunk | `show interfaces trunk` |
| Dua perangkat satu segmen tidak saling terhubung | Mask, alamat, VLAN, kabel | `ipconfig`, `show interfaces status` |
| Gateway tidak sesuai subnet klien | DHCP pool atau konfigurasi statis | `ipconfig /all`, cek pool DHCP |

Jangan langsung mengganti IP. Tentukan dahulu apakah masalah berasal dari alamat, mask, gateway, VLAN, trunk, atau interface.

## 8. Menambahkan segmen baru: urutan koordinasi

1. Hitung subnet dari blok sisa.
2. Tentukan VLAN ID yang belum digunakan.
3. Tentukan gateway dan interface router.
4. Buat VLAN pada switch.
5. Masukkan port klien ke VLAN baru.
6. Tambahkan VLAN pada trunk.
7. Serahkan nilai pool kepada Insinyur Layanan.
8. Minta Insinyur Routing memeriksa apakah segmen dapat mencapai tujuan yang memang diizinkan.
9. Minta Insinyur Keamanan memeriksa apakah segmen perlu dibatasi ACL.

## 9. Bukti yang dicatat di lembar verifikasi

```text
show ip interface brief
show vlan brief
show interfaces trunk
show running-config
```

Tambahkan hasil `ipconfig /all` dari satu klien segmen baru dan bukti bahwa alamatnya sesuai subnet.

## 10. Checklist sebelum selesai

- [ ] Subnet berasal dari blok sisa yang ditentukan soal.
- [ ] Tidak ada overlap dengan subnet lama.
- [ ] Network, broadcast, dan rentang host benar.
- [ ] VLAN ID belum dipakai segmen lain.
- [ ] VLAN dibuat pada switch yang tepat.
- [ ] Port klien menjadi access port VLAN yang tepat.
- [ ] VLAN baru diizinkan pada trunk yang dilewati.
- [ ] Gateway memakai alamat dan mask yang benar.
- [ ] Nilai addressing diserahkan kepada Insinyur Layanan untuk DHCP.
- [ ] Output verifikasi disalin ke lembar jawaban.

## 11. Hal yang wajib dipahami anggota lain

Jelaskan mengapa prefix dipilih, bagaimana menemukan network boundary, cara memastikan subnet tidak overlap, perbedaan access dan trunk, serta bagaimana VLAN baru sampai ke gateway.

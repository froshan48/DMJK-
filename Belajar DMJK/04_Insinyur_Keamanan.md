# Peran 4 — Insinyur Keamanan

**Fokus:** matriks akses, ACL, urutan aturan, isolasi segmen, SSH, hardening, dan pembuktian akses yang diizinkan/ditolak.

## 1. Tanggung jawab untuk persiapan UAS

Insinyur Keamanan memimpin latihan pada:
- Mengubah kebijakan tertulis menjadi aturan ACL.
- Memilih lokasi pemasangan ACL dan arah inbound/outbound.
- Menyusun urutan permit/deny dengan benar.
- Menemukan fault ACL, termasuk fault yang tidak menimbulkan keluhan pengguna.
- Menguji akses yang harus berhasil dan akses yang harus gagal.
- Memeriksa SSH, pembatasan VTY, dan hardening perangkat.

Tugas 16.2 nomor 2 secara langsung menguji kemampuan menerapkan kebijakan akses baru. Namun semua anggota wajib dapat menjelaskan aturan yang dibuat.

## 2. Mulai dari matriks kebijakan, bukan langsung mengetik ACL

Sebelum konfigurasi, tulis:
- Sumber trafik.
- Tujuan.
- Protokol/layanan.
- Diizinkan atau ditolak.
- Lokasi pemeriksaan trafik.
- Bukti pengujian.

Contoh format:
| Sumber | Tujuan | Protokol/layanan | Kebijakan | Bukti |
|---|---|---|---|---|
| Segmen A | Server aplikasi | TCP port layanan | Permit | Koneksi aplikasi berhasil |
| Segmen A | Segmen B | IP lainnya | Deny | Ping/koneksi gagal |
| Segmen tamu | DNS | UDP/TCP 53 | Permit | Resolusi nama berhasil |
| Segmen tamu | Jaringan internal | IP | Deny | Akses internal gagal |

Isi berdasarkan lembar soal. Contoh ini bukan kebijakan otomatis untuk semua skenario.

## 3. Prinsip urutan ACL

ACL diperiksa dari atas ke bawah. Aturan pertama yang cocok akan diterapkan. Di akhir ACL terdapat implicit deny.

Contoh:
```text
ip access-list extended CONTOH
 10 permit udp any any eq 53
 20 deny ip any any
```

Jika `deny ip any any` diletakkan pada nomor 10, izin DNS di bawahnya tidak akan pernah dipakai untuk paket yang sudah cocok dengan penolakan tersebut.

Prinsip:
1. Letakkan izin layanan khusus yang memang dibutuhkan lebih dahulu.
2. Letakkan larangan ke tujuan/segmen yang harus diisolasi setelah pengecualian yang sah.
3. Letakkan aturan penolakan umum di bagian akhir bila diperlukan.
4. Periksa implicit deny agar trafik sah tidak terblokir tanpa sengaja.

Jangan menyalin contoh ACL tanpa mengganti alamat, wildcard mask, protokol, port, dan interface sesuai soal.

## 4. Memahami jenis ACL

- **Standard ACL:** terutama memeriksa alamat sumber.
- **Extended ACL:** dapat memeriksa sumber, tujuan, protokol, dan port.
- `permit`: mengizinkan paket yang cocok.
- `deny`: menolak paket yang cocok.
- `any`: alamat apa pun.
- `host`: satu alamat IP.
- `eq 53`: port 53.
- `established`: mencocokkan paket TCP dengan flag ACK atau RST; bukan firewall stateful.
- `log`: meminta pencatatan paket yang cocok, jika didukung perangkat.

## 5. Menentukan tempat dan arah pemasangan

ACL extended umumnya ditempatkan dekat sumber trafik agar paket yang tidak diizinkan dihentikan sedini mungkin.

Contoh pola:
```text
interface <INTERFACE-SUMBER>
 ip access-group <NAMA-ACL> in
```

`in` berarti paket diperiksa ketika masuk ke interface router tersebut.

Sebelum memasang ACL:
1. Tentukan asal paket.
2. Lihat interface tempat paket masuk router.
3. Pastikan interface tersebut benar-benar interface sumber.
4. Pastikan ACL tidak memblokir DHCP, DNS, routing, atau layanan lain yang dibutuhkan.
5. Catat konfigurasi awal agar mudah dipulihkan.

## 6. Membuat ACL kebijakan baru

Pola extended ACL:
```text
configure terminal
ip access-list extended <NAMA-ACL>
 10 permit <PROTOKOL> <SUMBER> <WILDCARD-SUMBER> <TUJUAN> <WILDCARD-TUJUAN> eq <PORT>
 20 deny ip <SUMBER> <WILDCARD-SUMBER> <TUJUAN> <WILDCARD-TUJUAN>
 30 permit ip <SUMBER> <WILDCARD-SUMBER> any
exit
```

Pola di atas hanya kerangka. Aturan sebenarnya harus mengikuti lembar kebijakan. Jangan menambahkan `permit ip ... any` jika kebijakan meminta sumber dibatasi ketat.

Pasang pada interface dan arah yang tepat:
```text
interface <INTERFACE>
 ip access-group <NAMA-ACL> in
exit
end
```

## 7. Memperbaiki ACL yang sudah ada

Periksa dahulu:
```text
show access-lists
show running-config
```

Untuk menghapus satu sequence:
```text
configure terminal
ip access-list extended <NAMA-ACL>
 no <NOMOR-SEQUENCE>
exit
```

Kemudian masukkan aturan pengganti dengan sequence yang tepat. Hindari menghapus seluruh ACL jika hanya satu baris yang salah.

Verifikasi:
```text
show access-lists
```

Perhatikan hitungan match bila tersedia. Hitungan match membantu membuktikan aturan yang benar-benar dilewati paket.

## 8. Fault keamanan yang tidak menimbulkan keluhan pengguna

Fault seperti ini bisa tidak terlihat dari pengujian konektivitas biasa. Contoh pola pemeriksaan:
- Segmen yang seharusnya ditolak ternyata masih dapat mengakses tujuan tertentu.
- Aturan deny terlalu luas atau terlalu sempit.
- ACL dipasang pada interface yang salah.
- ACL dipasang pada arah yang salah.
- Aturan permit berada setelah deny yang lebih umum.
- Port layanan yang dibuka tidak sesuai matriks.
- Akses manajemen diizinkan dari subnet yang tidak semestinya.

Cara menemukannya:
1. Ambil satu sel matriks yang seharusnya ditolak.
2. Jalankan uji dari perangkat sumber ke tujuan yang ditentukan.
3. Jika berhasil, periksa ACL pada jalur sumber.
4. Jalankan `show access-lists`.
5. Periksa sequence, wildcard, protokol, port, interface, dan arah.
6. Perbaiki satu kesalahan spesifik.
7. Ulangi pengujian negatif.

## 9. Uji positif dan negatif

Setiap kebijakan minimal memiliki dua bukti:
- **Uji positif:** akses yang diizinkan berhasil.
- **Uji negatif:** akses yang dilarang gagal.

Contoh format:
| Uji | Sumber | Tujuan | Hasil yang diharapkan | Hasil aktual |
|---|---|---|---|---|
| Positif | Klien segmen A | Server layanan yang diizinkan | Berhasil | ... |
| Negatif | Klien segmen A | Segmen yang dilarang | Gagal | ... |

Jangan menyimpulkan ACL benar hanya karena ping gagal. Pastikan kegagalan bukan disebabkan kabel, routing, server mati, atau alamat tujuan salah.

## 10. SSH dan hardening

Untuk memeriksa akses administrasi:
```text
show running-config
show access-lists
```

Periksa:
- SSH version 2 digunakan jika diminta.
- Telnet tidak diizinkan bila kebijakan meminta SSH saja.
- Akun lokal tersedia.
- VTY memakai `login local`.
- `access-class` membatasi sumber administrasi.
- Password/secret dan banner dikonfigurasi sesuai instruksi.
- Akses dari sumber yang tidak diizinkan gagal.

Jangan menyalin password latihan ke jaringan nyata. Gunakan kredensial yang tercantum pada lembar soal/lab.

## 11. Bukti lembar verifikasi

Minimal:
```text
show access-lists
show running-config
```

Tambahkan hasil pengujian dari perangkat sumber:
```text
ping <TUJUAN-YANG-DIIZINKAN>
ping <TUJUAN-YANG-DILARANG>
```

Jika kebijakan berbasis TCP/UDP port, gunakan aplikasi/layanan yang sesuai untuk menguji port tersebut; ping saja tidak membuktikan port aplikasi.

## 12. Checklist sebelum selesai

- [ ] Kebijakan ditulis dalam matriks sebelum ACL dibuat.
- [ ] Sumber, tujuan, protokol, dan port sesuai lembar soal.
- [ ] ACL ditempatkan pada interface yang benar.
- [ ] Arah inbound/outbound benar.
- [ ] Urutan permit/deny benar.
- [ ] Tidak ada layanan wajib yang ikut terblokir.
- [ ] Uji positif berhasil.
- [ ] Uji negatif gagal.
- [ ] `show access-lists` menunjukkan aturan yang relevan.
- [ ] Akses manajemen sesuai kebijakan.
- [ ] Output verifikasi disalin.

## 13. Hal yang wajib dipahami anggota lain

Jelaskan mengapa ACL dipasang pada interface tersebut, arti arah `in`/`out`, cara kerja first-match, implicit deny, perbedaan standard dan extended ACL, serta cara membuktikan bahwa kegagalan akses memang disebabkan kebijakan keamanan.

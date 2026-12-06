# Peran 3 — Insinyur Layanan

**Fokus:** server, DHCP, DHCP relay, DNS, NAT, dan pengujian layanan jaringan.

## 1. Tanggung jawab untuk persiapan UAS

Insinyur Layanan memimpin latihan pada:
- Memeriksa konfigurasi IP server.
- Memeriksa DHCP pool: network, mask, gateway, DNS, start IP, dan jumlah klien.
- Memeriksa DHCP relay pada interface VLAN klien.
- Menemukan fault layanan yang menyebabkan klien gagal memperoleh IP.
- Menguji DNS dan HTTP/HTTPS.
- Memeriksa NAT bila akses ke jaringan luar termasuk kebutuhan soal.
- Membuat DHCP pool untuk segmen baru bersama Perancang Addressing.

## 2. Urutan diagnosis ketika klien gagal mendapat IP

Pada PC:
1. Buka **Desktop → Command Prompt**.
2. Jalankan:
```text
ipconfig /all
```
3. Jika belum mendapat alamat yang sesuai, buka **Desktop → IP Configuration**.
4. Pilih DHCP untuk meminta alamat kembali.
5. Catat alamat IP, mask, gateway, dan DNS yang diterima.

Periksa secara berurutan:
1. Port switch klien berada di VLAN yang benar.
2. Trunk membawa VLAN tersebut.
3. Gateway/subinterface VLAN aktif.
4. `ip helper-address` mengarah ke server DHCP yang benar.
5. Server DHCP memiliki pool untuk subnet itu.
6. Pool memiliki network/mask, gateway, start IP, dan kapasitas yang benar.
7. Jalur routing menuju server dan jalur balasan tersedia.
8. ACL tidak menolak paket DHCP.

## 3. Konfigurasi IP server

Untuk setiap server Packet Tracer:
1. Klik server.
2. Buka **Desktop → IP Configuration**.
3. Pilih **Static**.
4. Isi IPv4 address, subnet mask, default gateway, dan DNS sesuai tabel addressing.
5. Jangan menggunakan alamat yang sama dengan gateway atau perangkat lain.

Server biasanya memakai IP statis agar alamat layanan tetap diketahui perangkat lain.

## 4. Membuat DHCP pool di Server-PT

1. Klik server DHCP.
2. Buka **Services → DHCP**.
3. Ubah layanan menjadi **On**.
4. Isi kolom pool sesuai subnet segmen.
5. Klik **Add** atau **Save** sesuai tampilan Packet Tracer.
6. Periksa kembali pool yang sudah muncul.

Template nilai:
| Kolom | Isi |
|---|---|
| Pool Name | Nama segmen |
| Default Gateway | Gateway subnet |
| DNS Server | IP server DNS |
| Start IP Address | IP awal yang boleh dibagikan |
| Subnet Mask | Mask subnet |
| Maximum Number of Users | Jumlah alamat klien yang disediakan |

Perhatian:
- Jangan membagikan alamat network, broadcast, gateway, atau IP statis.
- Pastikan rentang DHCP tidak bertabrakan dengan alamat statis.
- Pastikan jumlah klien tidak melewati kapasitas host yang tersedia.
- Gunakan nilai hasil parameter W dan perhitungan segmen baru, bukan angka dari proyek tim.

## 5. DHCP relay

Permintaan DHCP klien awalnya berupa broadcast. Broadcast tidak otomatis diteruskan router ke jaringan server yang berbeda. DHCP relay meneruskan permintaan tersebut.

Pada router, pasang `ip helper-address` di interface/subinterface gateway milik VLAN klien:

```text
configure terminal
interface <SUBINTERFACE-VLAN-KLIEN>
 ip helper-address <IP-SERVER-DHCP>
exit
end
```

Lakukan pada setiap interface VLAN yang memang membutuhkan DHCP terpusat.

Verifikasi:
```text
show running-config
show ip interface brief
```

Kemudian dari klien:
```text
ipconfig /all
```

Pastikan IP, mask, gateway, dan DNS sesuai pool yang dimaksud.

## 6. DNS

DNS menerjemahkan nama host menjadi alamat IP.

Pada Server-PT:
1. Klik server DNS.
2. Buka **Services → DNS**.
3. Pastikan DNS **On**.
4. Tambahkan record sesuai kebutuhan:
   - Name/hostname
   - Address/IP server tujuan
5. Simpan record.

Pengujian dari PC:
```text
ping <NAMA-HOST>
```
atau buka **Desktop → Web Browser** dan akses nama host sesuai record.

Jika akses melalui IP berhasil tetapi nama gagal, periksa:
- DNS server pada konfigurasi klien.
- DNS service On.
- Record nama dan alamat benar.
- Konektivitas menuju server DNS.
- ACL mengizinkan DNS.

## 7. HTTP/HTTPS

Pada server yang menyediakan web:
1. Buka **Services → HTTP**.
2. Pastikan HTTP/HTTPS aktif sesuai kebutuhan.
3. Dari klien, buka **Desktop → Web Browser**.
4. Uji alamat IP server.
5. Uji nama host jika DNS sudah dikonfigurasi.

Pisahkan diagnosis jaringan IP, DNS, dan aplikasi web. Ping yang berhasil tidak otomatis membuktikan HTTP/HTTPS berjalan.

## 8. NAT/PAT

NAT/PAT digunakan jika rancangan meminta segmen internal tertentu mengakses jaringan luar melalui alamat interface publik.

Sebelum memperbaiki NAT, periksa:
- Interface inside dan outside.
- ACL yang menentukan sumber yang boleh diterjemahkan.
- Default route menuju ISP.
- Apakah sumber yang diuji memang termasuk segmen yang diizinkan.

Perintah pemeriksaan pada router:
```text
show ip nat translations
show ip nat statistics
show access-lists
show ip route
```

Jangan menambahkan seluruh subnet ke NAT tanpa melihat kebijakan rancangan. Segmen yang tidak diizinkan tidak boleh otomatis diberi akses internet.

## 9. Fault layanan yang perlu dilatih

| Gejala | Pemeriksaan utama | Uji pembeda |
|---|---|---|
| Klien mendapat APIPA/alamat tidak sesuai | DHCP pool, relay, VLAN | `ipconfig /all`, cek DHCP service |
| Klien mendapat IP tetapi gateway salah | Default gateway di pool | Bandingkan `ipconfig /all` dengan tabel subnet |
| IP server bisa diping, nama tidak bisa | DNS client/record | Ping IP lalu nama host |
| DNS server tidak dapat dijangkau | Gateway, routing, ACL | Ping DNS server dari klien |
| Web tidak terbuka tetapi ping berhasil | HTTP/HTTPS service/port/ACL | Akses browser via IP dan nama |
| Internet tidak berfungsi untuk segmen tertentu | Default route/NAT-ACL/inside-outside | `show ip route`, `show ip nat translations` |

## 10. Segmen baru: pekerjaan layanan

Setelah Perancang Addressing memberikan network, mask, gateway, VLAN, dan rentang host:
1. Buat pool DHCP untuk subnet baru.
2. Gunakan gateway yang sudah disepakati.
3. Gunakan DNS server yang benar dari rancangan.
4. Tentukan start IP setelah alamat statis/reservasi.
5. Tentukan jumlah pengguna sesuai kapasitas dan kebutuhan soal.
6. Pastikan DHCP relay pada gateway VLAN menunjuk ke server DHCP.
7. Minta klien uji mengambil alamat secara DHCP.
8. Catat seluruh parameter yang diterima.

## 11. Bukti lembar verifikasi

Perintah yang relevan:
```text
show running-config
show ip interface brief
show ip route
show ip nat translations
show ip nat statistics
```

Dari PC:
```text
ipconfig /all
ping <GATEWAY>
ping <IP-SERVER>
ping <NAMA-HOST>
```

Layanan DHCP dan DNS pada Server-PT tidak seluruhnya terlihat pada `show running-config`. Karena itu, catat juga pengaturan layanan di Server-PT dan bukti konfigurasi klien.

## 12. Checklist sebelum selesai

- [ ] Server menggunakan IP statis yang benar.
- [ ] DHCP service On.
- [ ] Pool sesuai subnet dan tidak overlap dengan IP statis.
- [ ] Gateway dan DNS pada pool benar.
- [ ] DHCP relay berada pada interface VLAN klien yang tepat.
- [ ] Klien menerima IP melalui DHCP.
- [ ] DNS record dan DNS client benar.
- [ ] HTTP/HTTPS aktif bila diminta.
- [ ] NAT hanya mencakup sumber yang diizinkan.
- [ ] Output dan pengaturan layanan dicatat.

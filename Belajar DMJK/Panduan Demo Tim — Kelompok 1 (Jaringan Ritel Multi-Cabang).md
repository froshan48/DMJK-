# Panduan Demo Tim — Kelompok 1

Jaringan Ritel Multi-Cabang · Presentasi dan Demo Tim (35%) · 15 menit · semua anggota berbicara

Panduan ini disusun dari dokumen Pekan 14 (revisi) kalian: alamat, nama ACL, dan keputusan desain diambil langsung dari sana. Nama interface fisik (Gi0/x) tidak tertulis di dokumen, jadi sesuaikan dengan file Packet Tracer kalian.

## 1. Pesan inti yang harus dihafal semua anggota

Bobot terbesar (30%) ada pada rancangan yang menjawab batasan khusus skenario, bukan rancangan generik. Ada tiga batasan skenario D, dan setiap anggota harus bisa mengucapkannya dalam satu napas:

> HQ hanya punya **satu rute** ke seluruh gerai (10.101.8.0/21), setiap gerai hanya punya **satu tautan WAN tanpa jalur cadangan**, dan **Kasir diisolasi di router gerai** (ACL KASIR-IN), bukan di pusat.

| Kriteria | Bobot | Cara memenuhinya |
| --- | --- | --- |
| Rancangan menjawab batasan skenario | 30% | Sebut tiga batasan di atas pada menit pertama, lalu tunjukkan buktinya di demo |
| Demo berjalan dan membuktikan klaim | 30% | Setiap klaim punya satu perintah atau hasil yang terlihat di layar |
| Keputusan desain + alternatif ditolak | 20% | Tiga keputusan pada bagian 3, masing-masing dengan alternatif dan alasannya |
| Semua anggota bisa menjawab di luar wilayahnya | 20% | Latih bagian 7 secara silang |

## 2. Peta waktu dan pembagian bicara

| Waktu | Bagian | Pembicara | Isi |
| --- | --- | --- | --- |
| 0:00–1:00 | Konteks | Enjelin | Skenario (HQ + 4 gerai), tiga batasan, Keputusan 1 |
| 1:00–2:00 | Konteks | Rifat | Keputusan 2 |
| 2:00–3:00 | Konteks | Nadya | Keputusan 3 |
| 3:00–4:00 | Konteks | Rama | Tiga server di HQ, DHCP/DNS terpusat, ringkasan urutan demo |
| 4:00–5:30 | Demo 1: konektivitas | Enjelin | HQ ke gerai, tracert, Gudang ke server |
| 5:30–7:00 | Demo 3: DHCP relay | Rama | Klien gerai jauh mendapat IP dari 10.101.0.66 |
| 7:00–8:45 | Demo 2: keamanan | Nadya | Kasir ditolak, dengan bukti ACL |
| 8:45–11:00 | Demo 4: kegagalan | Rifat | Putuskan tautan Gerai 1, jelaskan yang tetap berjalan, pulihkan |
| 11:00–13:00 | Pengujian silang | Rama (temuan), Enjelin (perbaikan) | Lihat bagian 6 |
| 13:00–15:00 | Tanya jawab | Semua | Dosen memilih penjawab |

Urutan demo bebas, tapi disarankan Demo 4 paling akhir karena mengubah kondisi jaringan. Pasang timer: jika pukul 8:45 Demo 4 belum mulai, langsung mulai. Demo 4 berbobot paling tinggi, jangan sampai terpotong.

## 3. Konteks dan keputusan desain (4 menit)

| # | Keputusan | Alternatif yang ditolak | Alasan yang diucapkan |
| --- | --- | --- | --- |
| 1 | Seluruh gerai dari satu blok kontigu 10.101.8.0/21 (Gerai 1–4 memakai /24 masing-masing) | Empat blok /24 terpisah dengan empat rute di HQ (rancangan lama) | Skenario mewajibkan peringkasan: HQ cukup satu rute. Blok /21 memuat 8 gerai, jadi Gerai 5–8 (10.101.12.0–15.0) bisa ditambah tanpa mengubah rute di HQ |
| 2 | R-WAN sebagai router agregasi; R-HQ punya satu rute 10.101.8.0/21 dengan next hop 10.101.255.2 | R-HQ terhubung langsung ke empat gerai | Rute ringkasan hanya bisa punya satu next hop. Konsekuensinya ada satu perangkat tambahan dan satu titik kegagalan tunggal di sisi HQ; ini diterima karena dosen menyatakan jalur cadangan tidak perlu |
| 3 | Isolasi Kasir dengan ACL extended KASIR-IN di R-G1 sampai R-G4, inbound pada subinterface VLAN 210 | ACL terpusat di R-HQ | Lalu lintas terlarang dihentikan di dekat sumber, sebelum melewati WAN, dan isolasi tetap berlaku walau WAN terganggu |

Jika waktu masih tersisa, tambahkan satu kalimat: setiap gerai hanya satu tautan WAN tanpa cadangan (dua tautan atau jalur seluler ditolak) sesuai jawaban dosen no. 6. Risikonya, gerai berhenti bertransaksi saat tautan putus. Jangan pernah mengklaim ada failover.

Alamat yang perlu diingat: server DHCP/DNS 10.101.0.66, POS 10.101.0.67, Inventaris 10.101.0.68; link R-HQ–R-WAN 10.101.255.0/30; Gerai 1 = 10.101.8.0/24 dan seterusnya sampai Gerai 4 = 10.101.11.0/24.

## 4. Persiapan sebelum maju

- [ ] File final disimpan dan dibuka dalam mode Realtime, bukan Simulation.
- [ ] Jendela CLI sudah terbuka untuk R-HQ, R-WAN, R-G1. Pada tiap router jalankan `enable` lebih dulu.
- [ ] Jalankan `clear access-list counters` di R-G1 agar counter ACL mulai dari nol.
- [ ] PC demo DHCP (Demo 3) disetel Static terlebih dahulu, supaya perpindahan ke DHCP terlihat langsung.
- [ ] Lakukan satu ping pemanasan antar-lokasi sebelum maju agar ARP tidak membuat ping pertama gagal di depan kelas.
- [ ] Tabel 4.3 di dokumen masih menulis tautan R-HQ–R-WAN sebagai "Belum diperiksa". Tugaskan satu anggota memeriksa tautan ini (`show ip interface brief` di R-HQ dan R-WAN) dan perbarui kolom pemeriksa.
- [ ] Cek kemungkinan routing loop (lihat catatan di Demo 4) sebelum hari H, bukan saat presentasi.

## 5. Empat demo langsung

### Demo 1 — Konektivitas antar-lokasi (Enjelin, 1,5 menit)

**Klaim:** HQ terhubung ke gerai lewat satu rute ringkasan, dan gerai dapat mencapai server di HQ sesuai kebijakan.

| Langkah | Perangkat | Perintah/aksi | Bukti yang ditunjukkan |
| --- | --- | --- | --- |
| 1 | R-HQ | `show ip route` | Hanya ada satu rute statis ke gerai: 10.101.8.0/21 via 10.101.255.2. Tunjuk baris ini sambil menyebut "satu rute untuk empat gerai" |
| 2 | PC Administrasi HQ | `ipconfig`, lalu `ping 10.101.10.35` (laptop manajemen Gerai 3) | IP sumber 10.101.0.x, balasan sukses |
| 3 | PC Administrasi HQ | `tracert 10.101.10.35` | Jalur lewat R-HQ, R-WAN (10.101.255.2), lalu R-G3 (10.101.255.14). Ini membuktikan hub-and-spoke lewat R-WAN |
| 4 | PC Gudang Gerai 3 | Web Browser ke `https://10.101.0.68` | Server Inventaris terjangkau dari gerai |

Catatan: layanan POS dan Inventaris diasumsikan TCP 443 (asumsi 11), jadi buktikan lewat browser, bukan ping. Pastikan layanan HTTPS pada server Packet Tracer aktif.

### Demo 3 — DHCP relay dari lokasi jauh (Rama, 1,5 menit)

**Klaim:** klien di gerai memperoleh alamat dari server DHCP di HQ lewat `ip helper-address`.

| Langkah | Perangkat | Perintah/aksi | Bukti yang ditunjukkan |
| --- | --- | --- | --- |
| 1 | PC Kasir Gerai 4 (atau Gudang) | IP Configuration, ubah dari Static ke DHCP | Alamat muncul dari pool, misalnya Kasir G4 di rentang 10.101.11.2–10.101.11.14 |
| 2 | PC yang sama | `ipconfig /all` | Gateway 10.101.11.1, DNS 10.101.0.66, DHCP server 10.101.0.66 (berada di HQ, bukan di gerai) |
| 3 | R-G4 | `show running-config`, tunjuk subinterface VLAN 210 | Baris `ip helper-address 10.101.0.66` |
| 4 | Server DHCP/DNS | Services > DHCP | Pool G4-Kasir ada di server pusat |

Untuk Kasir, DHCP bisa lewat karena baris 10 KASIR-IN mengizinkan UDP 68 ke 67. Sebutkan ini: demo ini sekaligus membuktikan isolasi Kasir tidak memblokir DHCP.

### Demo 2 — Kebijakan keamanan menolak akses (Nadya, 1,75 menit)

**Klaim:** Kasir hanya boleh ke POS (TCP 443) plus DNS/DHCP, dan tidak boleh ke tujuan lain termasuk internet.

Buktikan dengan **pasangan** uji: satu yang diizinkan, satu yang ditolak, dan pembeda bahwa penyebabnya ACL, bukan routing atau server mati.

| Langkah | Perangkat | Perintah/aksi | Hasil dan arti |
| --- | --- | --- | --- |
| 1 | PC Kasir Gerai 1 | Browser ke `https://10.101.0.67` (POS) | **Berhasil.** Jalur routing ke HQ sehat; baris 40 KASIR-IN (matriks 1) bekerja |
| 2 | PC Kasir Gerai 1 | `ping 10.101.0.68` (Inventaris) | **Ditolak.** Biasanya muncul balasan Destination host unreachable dari gateway 10.101.8.1, bukan timeout |
| 3 | PC Kasir Gerai 1 | `ping 203.0.115.1` atau tujuan internet simulasi | **Ditolak.** Kasir tidak punya akses internet (jawaban dosen no. 2) |
| 4 | R-G1 | `show access-lists` | Counter baris `deny ip any any log` (baris 60) bertambah, dan counter baris 40 juga ada isinya |
| 5 | PC WiFi Gerai 1 | Ping/akses tujuan internet simulasi | **Berhasil**, sebagai kontras: WiFi boleh internet lewat NAT di R-HQ |

Pembeda yang diucapkan: tujuan yang sama (Inventaris) berhasil dari Gudang pada Demo 1, jadi server hidup dan rute ada. Yang berbeda hanya sumbernya, sehingga penyebab penolakan adalah ACL.

Hati-hati dengan dua jebakan:

- Ping dari Kasir ke POS (10.101.0.67) **akan gagal**, karena yang diizinkan hanya TCP 443, bukan ICMP. Gunakan browser untuk bukti "diizinkan".
- Ping Kasir ke gateway sendiri (10.101.8.1) juga ditolak oleh baris 60, karena ACL inbound berlaku untuk lalu lintas ke router. Jangan jadikan gateway sebagai tes "diizinkan".

Jika ada sisa waktu, bukti kedua: dari PC Manajemen HQ, SSH ke loopback R-G1 (10.101.8.254) berhasil, sedangkan dari PC Administrasi HQ ditolak oleh MGMT-VTY.

### Demo 4 — Simulasi kegagalan (Rifat, 2 menit 15 detik)

**Skenario:** tautan R-WAN – R-G1 (10.101.255.4/30) putus. Ini sesuai jawaban dosen no. 6: tanpa jalur cadangan, Gerai 1 berhenti bertransaksi sampai pulih.

| Fase | Perangkat | Perintah/aksi | Yang diharapkan |
| --- | --- | --- | --- |
| Sebelum | PC Kasir Gerai 1 | Browser ke `https://10.101.0.67` | Berhasil (catat sebagai kondisi awal) |
| Putus | R-WAN | `configure terminal`, masuk ke interface yang menuju R-G1, `shutdown` | Tautan merah. Gunakan `shutdown`, bukan mencabut kabel, supaya pemulihan cepat dan pasti |
| Dampak | PC Kasir Gerai 1 | Ulangi browser ke POS | **Gagal.** Gerai 1 berhenti transaksi |
| Dampak | R-WAN | `show ip route` | Rute 10.101.8.0/24 untuk Gerai 1 hilang |
| Bertahan | PC Kasir Gerai 2 | Browser ke POS | **Berhasil.** Gerai 2–4 tidak terpengaruh |
| Bertahan | PC Administrasi HQ | Ping laptop manajemen Gerai 2 (10.101.9.35) | **Berhasil.** HQ tetap terhubung ke gerai lain |
| Bertahan | PC WiFi Gerai 3 | Akses internet simulasi | **Berhasil.** Internet lewat HQ tetap jalan untuk gerai lain |
| Bertahan | R-G1 | `show access-lists` | KASIR-IN tetap terpasang, isolasi Kasir tidak bergantung pada WAN |
| Pulih | R-WAN | `no shutdown` pada interface yang sama | Tautan hijau |
| Verifikasi | PC Kasir Gerai 1 | Browser ke POS lagi | Berhasil, jaringan kembali normal |

Kalimat penutup: yang berhenti adalah transaksi, DHCP baru, dan akses HQ ke Gerai 1; yang tetap berjalan adalah HQ, Gerai 2–4, dan internet gerai lain. Tidak ada failover otomatis, dan itu keputusan sadar yang sesuai jawaban dosen.

**Cek sebelum hari H: potensi routing loop.** R-HQ meringkas 10.101.8.0/21 ke R-WAN, sementara R-WAN punya default route kembali ke R-HQ. Saat rute /24 sebuah gerai hilang (tautan putus) atau untuk alamat Gerai 5–8 yang belum ada, paket bisa memantul antara R-HQ dan R-WAN sampai TTL habis. Uji dengan `tracert 10.101.8.35` dari PC Administrasi saat tautan Gerai 1 putus. Jika hop berulang antara dua router itu, pertimbangkan menambah satu rute buang di R-WAN: `ip route 10.101.8.0 255.255.248.0 Null0`. Rute /24 yang lebih spesifik tetap dipakai saat tautan normal. Jika kalian menambahkannya, perbarui tabel 5.1B dan jelaskan alasannya di Q&A. Jika tidak, siapkan jawaban jujur bahwa hal ini belum ditangani.

## 6. Pengujian silang (2 menit)

Isi dengan hasil yang benar-benar kalian lakukan. Jangan mengarang temuan; jika tidak ada masalah, katakan apa yang diuji dan hasilnya.

**Rama — temuan terhadap tim lain (1 menit):**

| Informasi | Isi |
| --- | --- |
| Tim yang diuji | Tim \_\_\_ |
| Perangkat sumber dan tujuan | \_\_\_ → \_\_\_ |
| Protokol dan perintah | ICMP / TCP 443 / DHCP; `___` |
| Hasil aktual | \_\_\_ |
| Temuan dan dugaan penyebab | \_\_\_ |
| Pengujian pembeda | \_\_\_ |

**Enjelin — yang kami perbaiki dari temuan tim lain (1 menit):** sebutkan temuan, perbaikan di perangkat mana, dan hasil verifikasi ulangnya (misalnya "temuan: ***, perbaikan: \_\_\_ di R-***, ping/browser ulang: \_\_\_").

## 7. Bahan tanya jawab: semua anggota harus bisa menjawab

Dosen memilih penjawab. Pakai pola: pengertian, penerapan di jaringan kita, bukti (perintah), alasan.

| Pertanyaan | Jawaban singkat berdasarkan rancangan |
| --- | --- |
| Mengapa perlu R-WAN? | Rute ringkasan hanya bisa punya satu next hop. R-HQ → R-WAN (satu rute /21), R-WAN → tiap gerai lewat /30. Biayanya satu perangkat tambahan dan titik kegagalan tunggal |
| Apa yang terjadi jika Gerai 5 ditambah? | Tambah satu rute /24 di R-WAN dan satu tautan /30. R-HQ tidak berubah karena 10.101.12.0/24 sudah tercakup /21 |
| Mengapa tidak ada jalur cadangan? | Jawaban dosen no. 6: tidak perlu; jika putus gerai berhenti transaksi sampai pulih. Menghemat biaya, risikonya diterima |
| Mengapa ACL Kasir di router gerai, bukan di HQ? | Menghentikan lalu lintas terlarang di sumber, sebelum WAN, dan tetap berlaku saat WAN putus. Dipasang inbound pada Gi0/0.210 di R-G1 sampai R-G4 |
| Mengapa ping Kasir ke POS gagal tapi browser berhasil? | ACL hanya mengizinkan TCP 443 ke 10.101.0.67; ICMP jatuh ke baris 60 deny |
| Mengapa server dipisah menjadi tiga alamat? | Agar ACL membedakan Kasir (hanya POS .67) dan Gudang (hanya Inventaris .68) berdasarkan IP tujuan |
| Mengapa ACL stateless butuh baris established dan echo-reply? | Agar balasan atas koneksi/ping yang dimulai Administrasi HQ bisa kembali ke Kasir/Gudang (matriks 11) |
| Mengapa DHCP relay dan di router mana? | Server di VLAN 120 HQ, klien beda jaringan. Router gerai meneruskan broadcast DHCP lewat `ip helper-address 10.101.0.66` di subinterface VLAN 210, 220, 230 (dan VLAN 110 di HQ) |
| Bagaimana internet gerai bekerja? | Gerai → R-WAN → R-HQ → ISP 203.0.115.1 dengan NAT overload. NAT-ALLOW hanya memuat Administrasi HQ dan WiFi gerai, sehingga Kasir dan Gudang tidak bisa ke internet walau ACL gerai terlewati |
| Mengapa WiFi tidak bisa ping gateway-nya sendiri? | Baris 40 WIFI-IN menolak seluruh 10.101.0.0/16, termasuk gateway; hanya DNS (baris 20, 30) yang dikecualikan |
| Bagaimana pengelolaan perangkat diamankan? | SSH saja (`transport input ssh`) dan `access-class MGMT-VTY` yang hanya mengizinkan VLAN Manajemen HQ 10.101.0.80/28; Telnet ditolak |
| Bagaimana mendiagnosis jika gerai tidak dapat ke POS? | Urut: `show ip interface brief` (tautan), `show ip route` (R-G1, R-WAN, R-HQ), `show access-lists` (counter deny), lalu uji pembeda dari segmen lain |

## 8. Latihan

1. **Run 1:** jalankan seluruh 15 menit dengan timer, perbaiki hal yang macet.
2. **Run 2:** tukar pembicara Demo 1–4 secara acak untuk melatih pemahaman silang.
3. **Run 3:** Q&A: tiap anggota menjawab pertanyaan dari wilayah anggota lain.

Jika sesuatu gagal saat demo, jangan panik: katakan apa yang terlihat, jalankan `show ip interface brief` dan `show ip route`, dan perlakukan sebagai demonstrasi troubleshooting. Menjelaskan penyebab dengan bukti lebih bernilai daripada diam atau menebak.

# JadwalKu
Aplikasi desktop untuk melihat dan mengingat jadwal pelajaran sekolah agar siswa tidak lupa membawa buku dan perlengkapan.

## Fitur
- Menampilkan jam real-time dan jadwal pelajaran sesuai hari ini
- Baris pelajaran yang sedang berlangsung diberi warna hijau
- Menampilkan pelajaran yang sedang berlangsung dan pelajaran berikutnya beserta sisa waktunya
- Tombol untuk mengirim jadwal hari ini ke Telegram
- Pengingat otomatis ke Telegram beberapa menit sebelum pelajaran dimulai
- Pesan jadwal otomatis tiap pagi pada jam yang bisa diatur
- Log pengiriman pesan di `riwayat_kirim.log`

## Struktur proyek
| File | Fungsi |
|---|---|
| `app.py` | Program utama |
| `jadwal.json` | Data jadwal pelajaran |
| `config.example.json` | Contoh pengaturan Telegram |
| `config.json` | Pengaturan asli (tidak di-upload ke GitHub) |
| `riwayat_kirim.log` | Catatan pesan yang dikirim (tidak di-upload) |

## Cara menjalankan
1. Pastikan Python 3 sudah terpasang.
2. Isi jadwal di `jadwal.json` (format: nama hari, lalu daftar `mulai`, `selesai`, dan `mapel`).
3. Siapkan pengaturan Telegram (lihat bagian di bawah).
4. Jalankan `python app.py`.

## Pengaturan Notifikasi Telegram

Aplikasi mengirim pengingat lewat bot Telegram. Data rahasia disimpan di
`config.json`, yang **sengaja tidak di-upload ke GitHub** (tercantum di
`.gitignore`) agar token bot tidak bocor. Sebagai gantinya tersedia
`config.example.json` yang berisi contoh bentuk file dengan isi palsu.

### Cara menyiapkan
1. Buat bot lewat @BotFather di Telegram, lalu salin token yang diberikan.
2. Dapatkan chat ID akunmu lewat bot @userinfobot.
3. Salin `config.example.json` menjadi `config.json`.
4. Isi `token` dan `chat_id`.
5. Kirim satu pesan (tekan Start) ke botmu agar bot boleh mengirim pesan kepadamu.

### Arti isi `config.json`
| Kunci | Fungsi |
|---|---|
| `token` | Identitas bot Telegram yang mengirim pesan |
| `chat_id` | Tujuan pesan, yaitu akun Telegram penerima |
| `menit_sebelum` | Berapa menit sebelum pelajaran pengingat dikirim |
| `jam_pagi` | Jam pesan jadwal otomatis tiap pagi (format 24 jam, misalnya `06:30`) |

## Keterbatasan
- Pengingat dan pesan pagi hanya berjalan selama aplikasi terbuka dan komputer menyala.
- Tabel jadwal diisi saat aplikasi dibuka. Kalau aplikasi dibiarkan terbuka sampai
  hari berikutnya, tutup dan buka kembali supaya tabel menampilkan jadwal hari yang
  baru. Pengingat Telegram tetap memakai hari yang benar.
- Jadwal hanya mencakup Senin sampai Jumat (kelas 11 TKJ-2).
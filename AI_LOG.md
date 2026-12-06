# AI_LOG: Catatan Penggunaan AI pada Projek JadwalKu

Pembuat: Muhamad Rafif Alvis Maulana P. (XI TKJ 2, absen 22)

## Tool yang dipakai
Claude (dari Anthropic), lewat aplikasi chat. Tidak memakai AI lain.

## Tujuan penggunaan
1. Membimbing langkah demi langkah menambah fitur notifikasi Telegram ke aplikasi.
2. Menjelaskan konsep yang belum kupahami (bot Telegram, token, chat ID, threading, JSON).
3. Mencari penyebab error dan masalah saat pengujian.

## Pembagian pekerjaan

| Bagian | Dibantu AI | Kukerjakan sendiri |
|---|---|---|
| Dasar aplikasi (jendela, jam, tabel) | Tidak | Ya, di pertemuan pertama |
| Format dan isi `jadwal.json` | Mengusulkan struktur per hari | Mengetik jadwal, mencocokkannya dengan foto jadwal sekolah, dan memperbaiki salah ketik |
| Membuat bot Telegram dan mengambil chat ID | Memberi langkah-langkah | Mengerjakan sendiri di HP, termasuk mencari jalan lain saat muncul error 404 |
| Kode kirim pesan dan tombol | Menulis contoh kode | Menempel, menjalankan, dan menguji sampai pesan masuk ke Telegram |
| Pengingat otomatis dan pesan jadwal pagi | Menulis contoh kode | Menguji dengan jadwal sementara dan membaca `riwayat_kirim.log` |
| Sorotan pelajaran dan info "Sedang berlangsung" / "Berikutnya" | Menulis contoh kode | Menguji tampilan dan memastikan hasilnya sesuai |
| Keamanan token (`config.json`, `.gitignore`, `config.example.json`) | Menjelaskan alasannya | Mengatur, lalu memeriksa daftar Changes sebelum setiap commit |
| Flowchart | Memberi sketsa alur | Menggambar ulang di draw.io, memperbaiki salah tulis, dan mencocokkannya dengan kode |

Kode untuk Telegram, pengingat, dan tampilan ditulis dengan bimbingan AI. Aku menempelnya sedikit demi sedikit, menjalankannya, lalu menguji hasilnya. Semua kode itu bisa kujelaskan, dan penjelasannya ada di video presentasi.

## Contoh prompt yang kutulis
- "saya masih bingung di bagian telegram tolong jelaskan"
- "jelaskan kenapa mengirim notif di tele butuh bot?"
- "untuk yang userinfobot itu chat id nya akun user atau akun bot"
- "kalau tidak ganti token bagaimana?"
- "saya masih tidak mengerti kenapa kata selamt pagi tidak muncul?"
- Aku juga meminta AI membimbing secara perlahan, satu langkah per satu pesan, supaya aku bisa memahaminya.

## Yang kuubah, kuperiksa, atau kutolak
- Aku memilih **tidak mengerjakan** penanganan error untuk `jadwal.json` yang rusak dan perbaikan tabel agar ikut berganti saat hari berganti. Keduanya kutulis sebagai keterbatasan di `README.md`.
- Aku menolak meng-commit `config.json` karena berisi token. Sebagai gantinya kubuat `config.example.json` berisi contoh palsu.
- Aku mengatur urutan pengerjaan sendiri, misalnya baris "Sedang berlangsung" kukerjakan di bagian akhir.
- Aku memeriksa jadwal hasil susunan dengan foto jadwal sekolah, lalu memperbaiki salah ketik koma di `jadwal.json`.
- Pada flowchart, aku memperbaiki beberapa salah tulis (misalnya nama fungsi dan label) supaya sama dengan kode di `app.py`.

## Cara memastikan jawaban AI benar
- Menjalankan setiap perubahan kode dan melihat hasilnya di jendela dan terminal.
- Menguji dengan jadwal sementara di `jadwal.json`, lalu menghapusnya setelah tes.
- Membaca `riwayat_kirim.log` untuk mengetahui pesan mana yang dikirim oleh bagian kode yang mana.
- Memeriksa daftar Changes di Source Control sebelum setiap commit agar file rahasia tidak ikut ter-upload.

## Yang kupelajari dari AI
- Telegram memakai bot dengan token (identitas) dan chat ID (tujuan pesan).
- Token harus dipisah dari kode (`config.json`) dan tidak boleh di-upload ke GitHub.
- `threading` membuat jendela tidak macet saat menunggu internet.
- Fungsi yang sudah ditulis tidak berjalan kalau tidak dipanggil, dan aplikasi harus dijalankan ulang setelah kode diubah.
- Log berguna untuk melacak sumber masalah.
<p align="center">
  <img src="gambar/ikon.svg" alt="Ikon Freelight" width="112">
</p>

<h1 align="center">Freelight</h1>

<p align="center">
  Launcher untuk Mac yang dikendalikan dari keyboard. Satu hotkey untuk membuka aplikasi, menghitung,
  mencari berkas, membuka riwayat papan klip, menata jendela, melihat kilas balik tahunan, dan
  menjalankan perintah Anda sendiri.
</p>

<p align="center">
  <a href="https://github.com/rlyno/freelight/releases/latest"><b>Unduh v0.3.1</b></a>
  &nbsp;·&nbsp; macOS 11 atau lebih baru &nbsp;·&nbsp; Apple Silicon &nbsp;·&nbsp; Gratis
</p>

**Semuanya berjalan di Mac Anda.** Tanpa akun, tanpa telemetri, tanpa iklan. Freelight hanya
menyentuh jaringan untuk mengambil kurs mata uang publik (bisa dimatikan di Pengaturan).

<p align="center">
  <img src="gambar/01-launcher.png" alt="Jendela Freelight dengan perintah terbaru dan saran" width="90%">
</p>

## Unduh

1. Unduh berkas `.dmg` dari [halaman rilis terbaru](https://github.com/rlyno/freelight/releases/latest).
2. Buka `.dmg`, lalu seret **Freelight** ke folder **Applications**.
3. Buka **Terminal**, salin-tempel baris ini, lalu tekan Enter:

   ```bash
   xattr -rd com.apple.quarantine /Applications/Freelight.app
   ```

4. Buka Freelight — layar **Welcome** akan memandu izin satu kali di awal (*Accessibility*,
   *Input Monitoring* opsional, dan opsi *File Search*).
5. Tekan `⌥ Space` untuk membuka launcher. Bila hotkey itu sudah dipakai aplikasi lain, Freelight
   membuka Pengaturan supaya Anda bisa memilih yang lain (misalnya `⌘ Space`).

> **Catatan macOS:** Karena Freelight didistribusikan gratis tanpa sertifikat Apple Developer
> berbayar, langkah 3 menghapus tanda *quarantine* pada unduhan baru (atau lewat **System Settings →
> Privacy & Security → Open Anyway**). Setelah memperbarui ke versi baru, bila Accessibility masih
> terbaca belum aktif di Pengaturan, hapus Freelight dengan tombol `–` lalu tambahkan lagi.

## Yang bisa dilakukan

| | |
| --- | --- |
| **Spotlight Liquid Glass** | Di macOS 26+, tampil sebagai bar pencarian melayang dengan 4 tombol pintas ruang lingkup (`⌘1`–`⌘4`) yang melebur mulus saat mengetik. Mendukung gaya **Frosted** & **Clear** serta pilihan **Glass Tint** |
| **Aplikasi & berkas** | Pencarian fuzzy dengan singkatan (`vsc` → Visual Studio Code), diurutkan menurut frekuensi & kebaruan. Indeks folder dan berkas di folder rumah bisa diaktifkan/matikan di Pengaturan |
| **Freelight Wrapped** | Kilas balik tahunan lokal langsung di Mac: statistik pemakaian, aplikasi teratas dengan ikon macOS asli, integrasi **Calendar**, **10 wallpaper 3D kaca optik dinamis** (2560×1600) yang menyesuaikan stats Anda, **Privacy mode** (`P`), dan simpan gambar (`⌘S`) |
| **Kalkulator** | `12*(3+4)`, persen, satuan, mata uang, plus waktu dan tanggal: `3pm jakarta in tokyo`, `today + 45 days`, `days until dec 25`. Jawaban yang disalin tersimpan di **Calculator History** |
| **Papan klip** | Riwayat teks, gambar, tautan, dan warna yang bisa dicari, disematkan, diatur masa simpan, serta daftar aplikasi yang diabaikan (mis. password manager) |
| **Snippets** | Teks yang sering diketik, dengan kata kunci seperti `;alamat` yang langsung mengembang di aplikasi apa pun |
| **Jendela** | Setengah, sepertiga, seperempat, maksimal, tengah, pindah layar, dan **Switch Windows** untuk melompat ke jendela mana pun |
| **Menu aplikasi** | Jalankan perintah menu aplikasi yang sedang dipakai dengan mengetik namanya |
| **Apple Shortcuts** | Shortcuts Anda muncul di pencarian dan bisa dijalankan langsung |
| **Kamus** | Ketik `define kata` untuk membaca artinya dari kamus macOS |
| **Quicklinks & skrip** | `g tauri`, `yt lofi`, atau tautan buatan sendiri. Skrip Bash, Python, atau Node di folder skrip jadi perintah |
| **Clean Keyboard & sistem** | Kunci keyboard dengan pilihan durasi (15 detik – 24 jam / *Forever*, buka dengan `⌃U`) untuk mengelap keyboard, pemilih emoji, volume, media, kunci layar, dan lainnya |
| **Pembaruan otomatis** | Deteksi rilis baru di latar belakang + notifikasi macOS, unduh `.dmg` tanpa mengganggu aktivitas, dan **Install & Restart** langsung dari launcher atau Pengaturan |

Tiap perintah bisa diberi **alias**, **hotkey**, atau dijadikan **favorit** lewat `⌘K`.

## Pintasan

| Pintasan | Fungsi |
| --- | --- |
| `⌥ Space` | Buka / tutup Freelight (bisa diubah) |
| `⌘ 1` – `⌘ 4` | Langsung masuk ke Applications, Files, Commands, atau Clipboard History |
| `↑` `↓` | Pindah pilihan; `↑` di kolom kosong memanggil pencarian sebelumnya |
| `↵` | Jalankan aksi utama |
| `⌘ K` | Semua aksi untuk item terpilih |
| `⌘ ,` | Pengaturan |
| `⌃ U` | Buka kunci Clean Keyboard |
| `esc` | Kosongkan pencarian, kembali, atau tutup |

## Lisensi

Freelight gratis dipakai, tetapi bukan perangkat lunak open source. Lihat [LICENSE](LICENSE).
Repo ini hanya berisi halaman unduhan dan berkas rilis.

Ikon dari [withicons Suite](https://github.com/withevergrow/withicons) oleh Evergrow (MIT).
Freelight adalah proyek independen dan tidak berafiliasi dengan Raycast.

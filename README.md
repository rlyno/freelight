<p align="center">
  <img src="gambar/ikon.svg" alt="Ikon Freelight" width="112">
</p>

<h1 align="center">Freelight</h1>

<p align="center">
  Launcher untuk Mac yang dikendalikan dari keyboard. Satu hotkey untuk membuka aplikasi, menghitung,
  mencari berkas, membuka riwayat papan klip, menata jendela, dan menjalankan perintah Anda sendiri.
</p>

<p align="center">
  <a href="https://github.com/rlyno/freelight/releases/latest"><b>Unduh versi terbaru</b></a>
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

4. Buka Freelight, lalu tekan `⌥ Space`. Bila hotkey itu sudah dipakai aplikasi lain, Freelight
   membuka Pengaturan supaya Anda bisa memilih yang lain (misalnya `⌘ Space`).

Langkah 3 sifatnya **sementara**: ia menghapus tanda *quarantine* yang dipasang macOS pada aplikasi
unduhan. Tidak mau menyentuh Terminal? Lewati langkah itu, buka Freelight, lalu saat macOS
menolaknya buka **System Settings → Privacy & Security** dan tekan **Open Anyway**.

## Yang bisa dilakukan

| | |
| --- | --- |
| **Aplikasi & berkas** | Pencarian fuzzy dengan singkatan (`vsc` → Visual Studio Code), diurutkan menurut seberapa sering dan baru Anda memakainya. Folder dan berkas di folder rumah ikut muncul |
| **Kalkulator** | `12*(3+4)`, persen, satuan, mata uang, plus waktu dan tanggal: `3pm jakarta in tokyo`, `today + 45 days`, `days until dec 25`. Jawaban yang disalin tersimpan di **Calculator History** |
| **Papan klip** | Riwayat teks, gambar, tautan, dan warna yang bisa dicari dan disematkan. Isian yang ditandai rahasia oleh pengelola kata sandi tidak pernah disimpan |
| **Snippets** | Teks yang sering diketik, dengan kata kunci seperti `;alamat` yang langsung mengembang di aplikasi apa pun |
| **Jendela** | Setengah, sepertiga, seperempat, maksimal, tengah, pindah layar, dan **Switch Windows** untuk melompat ke jendela mana pun |
| **Menu aplikasi** | Jalankan perintah menu aplikasi yang sedang dipakai dengan mengetik namanya |
| **Apple Shortcuts** | Shortcuts Anda muncul di pencarian dan bisa dijalankan langsung |
| **Kamus** | Ketik `define kata` untuk membaca artinya dari kamus macOS |
| **Quicklinks & skrip** | `g tauri`, `yt lofi`, atau tautan buatan sendiri. Skrip Bash, Python, atau Node di folder skrip jadi perintah |
| **Emoji & perintah sistem** | Pemilih emoji, volume, media, kunci layar, Clean Keyboard untuk mengelap keyboard, dan lainnya |

Tiap perintah bisa diberi **alias**, **hotkey**, atau dijadikan **favorit** lewat `⌘K`.

## Pintasan

| Pintasan | Fungsi |
| --- | --- |
| `⌥ Space` | Buka / tutup Freelight (bisa diubah) |
| `↑` `↓` | Pindah pilihan; `↑` di kolom kosong memanggil pencarian sebelumnya |
| `↵` | Jalankan aksi utama |
| `⌘ K` | Semua aksi untuk item terpilih |
| `⌘ ,` | Pengaturan |
| `esc` | Kosongkan pencarian, kembali, atau tutup |

## Lisensi

Freelight gratis dipakai, tetapi bukan perangkat lunak open source. Lihat [LICENSE](LICENSE).
Repo ini hanya berisi halaman unduhan dan berkas rilis.

Ikon dari [withicons Suite](https://github.com/withevergrow/withicons) oleh Evergrow (MIT).
Freelight adalah proyek independen dan tidak berafiliasi dengan Raycast.

# Auto Keybind untuk MoonLoader PC

[AutoKeybind-1.0.2.lua](../AutoKeybind-1.0.2.lua) merupakan file distribusi obfuscated untuk pengulangan satu tombol yang dipilih melalui panel `/autokey`. File ini dibuat dari source lokal `autoKeybind.lua` terbaru, termasuk penjadwalan tekanan awal pada frame game pertama. Perubahan source berikutnya perlu diobfuscate ulang sebelum dirilis.
Target runtime adalah GTA San Andreas PC dengan SA-MP, bukan MonetLoader Android.
Versi script saat ini adalah **1.0.2**.

## Pemasangan

Lihat [README setupSamp](../../README.md) untuk daftar bahan yang sudah tersedia, pilihan varian SAMPFUNCS, prasyarat CLEO/ASI Loader, dan link unduhan bahan yang belum disertakan dalam repository.

1. Siapkan GTA San Andreas, SA-MP, MoonLoader 0.26 atau versi yang kompatibel, dan SAMPFUNCS yang cocok dengan versi SA-MP.
2. Tutup game, lalu unduh **`mimgui-v1.7.1.zip`** dari [rilis resmi mimgui](https://github.com/THE-FYP/mimgui/releases/tag/v1.7.1). Ekstrak folder `mimgui` dari paket tersebut ke `moonloader/lib/`. Gunakan paket binary ini agar `cimguidx9.dll` ikut terpasang. Library `vkeys` tersedia dalam paket MoonLoader, sedangkan `bit` merupakan modul LuaJIT.
3. Salin [AutoKeybind-1.0.2.lua](https://github.com/Arvin-Inc/sampSetupIndonesia/releases/tag/version1.0.2) ke folder `moonloader/` di direktori game. Pasang satu versi Auto Keybind agar perintah tidak didaftarkan oleh beberapa salinan sekaligus.
4. Jalankan game dan masuk ke server. Pesan `[AutoKey] Siap` menandakan perintah telah didaftarkan.

Jika panel tidak terbuka, periksa `moonloader/moonloader.log`, khususnya pesan tentang modul yang hilang atau SAMPFUNCS yang tidak kompatibel.

Pada instalasi game di `C:\samp`, susunan file yang diperlukan adalah:

```text
C:\samp\
  SAMPFUNCS.asi
  moonloader\
    AutoKeybind-1.0.2.lua
    lib\
      mimgui\
        init.lua
        cdefs.lua
        imgui.lua
        dx9.lua
        win32.lua
        cimguidx9.dll
```

SAMPFUNCS dan mimgui merupakan dua dependensi terpisah. File `moonloader/lib/sampfuncs.lua` tidak menggantikan plugin `SAMPFUNCS.asi`.

Error `module 'mimgui' not found` berarti script berhenti sebelum perintah `/autokey` didaftarkan. Nama file dan nomor baris pada log mengikuti file distribusi yang dipasang. Pastikan `moonloader/lib/mimgui/init.lua` tersedia, bukan berada di folder tambahan seperti `moonloader/lib/mimgui-v1.7.1/mimgui/init.lua`. Setelah library dipasang, tutup dan jalankan ulang game agar script dimuat lagi. Bila error berubah, periksa log dari sesi terbaru untuk mengetahui dependensi atau masalah berikutnya.

## Penggunaan

1. Ketik `/autokey` untuk membuka panel.
2. Pilih **Y**, **ALT**, **F**, **H**, **SPC (Spasi)**, atau **N**. Pilihan awal adalah Y; hanya satu tombol diulang dalam satu waktu.
3. Atur delay melalui slider atau kolom angka. Nilai awal **500 ms**, dengan rentang **50 sampai 60000 ms**. Nilai di luar rentang dibatasi otomatis.
4. Klik **Mulai** setelah karakter spawn. Tombol yang dipilih ditekan pada frame game berikutnya tanpa menunggu delay, dan panel tetap terbuka. Jika kondisi jeda masih aktif, tekanan awal dikirim pada frame pertama setelah kondisi tersebut berakhir.
5. Klik **Berhenti** pada panel atau tekan **F10** untuk menghentikan pengulangan. Jika panel ditutup, buka kembali melalui `/autokey` untuk mengakses tombol Berhenti.

Klik **Mulai** menandai tekanan awal sebagai siap dikirim oleh loop game. Tekanan pertama tidak menunggu nilai delay: bahkan dengan delay 60000 ms, input dikirim pada frame game berikutnya. Setiap tekanan berlangsung sedikitnya **50 ms**, lalu tombol dilepas. Delay adalah jeda **setelah pelepasan** hingga tekanan berikutnya, bukan durasi menahan tombol. Contoh: pada delay 500 ms, jarak antartekanan sekitar 550 ms. Pemrosesan mengikuti frame game sehingga waktu nyata dapat lebih panjang pada FPS rendah.
# Pindai SPJ

Scan dokumen dengan kamera HP — kertas, kuitansi, nota, daftar hadir — langsung jadi PDF rapi.
Satu keluarga dengan [Kamera SPJ](https://kameraspj.github.io/).

**Buka:** https://kameraspj.github.io/pindai/

## Cara pakai
1. Arahkan ke kertas — alas yang lebih gelap paling mudah. Garis hijau muncul saat tepi kertas terdeteksi.
2. Tahan HP diam: **jepret otomatis** memotret sendiri saat cincin di tombol penuh (bisa dimatikan lewat tombol *Otomatis*).
   Atau tekan tombol putih. Halaman langsung tersimpan; ketuk **Atur sudut** atau **Urungkan** bila perlu.
3. Ganti halaman, ulangi. Setelah selesai, ketuk **Selesai**.
4. Beri nama dengan sekali ketuk (Kuitansi, Nota, Daftar hadir, KTP, …), pilih tampilan
   (Dokumen / Warna asli / Abu-abu / Hitam-putih — bisa berbeda per halaman), kertas A4 / F4, dan mutu.
5. **Bagikan PDF** (WhatsApp, Drive, email) atau **Simpan PDF / JPG**.

Fitur lain:
- **KTP / nota kecil:** tata letak *2 per lembar*; kartu dicetak ukuran asli 85,6 × 54 mm.
- **Maks 2 MB:** PDF otomatis dikecilkan agar lolos batas unggah.
- **Urutan halaman:** tekan lama lalu seret; atau di tampilan halaman ◀ Pindah / Pindah ▶.
- **Foto ulang** satu halaman tanpa mengubah urutan; hapus halaman bisa diurungkan.
- Foto dari galeri juga bisa dipindai (ikon gambar); foto yang tepinya tidak terdeteksi diberi tanda *Periksa sudut*.

## Privasi
Semua pemrosesan terjadi di HP. Tidak ada unggahan, akun, iklan, atau pelacak.
Halaman yang sedang dikerjakan disimpan di HP sampai Anda memulai dokumen baru.

## Teknis
Satu berkas HTML tanpa pustaka luar: deteksi tepi (Otsu bertingkat untuk alas terang + komponen terbesar + segi empat terluas),
rasio sisi kertas sebenarnya (Zhang–He),
pelurusan perspektif (homografi), perataan cahaya latar, dan penyusun PDF sendiri (JPEG/DCTDecode).
Aplikasi independen; bukan aplikasi resmi instansi pemerintah mana pun.

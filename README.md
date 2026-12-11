# Pindai SPJ

Scan dokumen dengan kamera HP — kertas, kuitansi, nota, daftar hadir — langsung jadi PDF rapi.
Satu keluarga dengan [Kamera SPJ](https://kameraspj.github.io/).

**Buka:** https://kameraspj.github.io/pindai/

## Cara pakai
1. Letakkan kertas di permukaan yang lebih gelap. Garis hijau muncul saat tepi kertas terdeteksi.
2. Tekan tombol putih. Geser titik hijau bila sudutnya kurang pas, lalu **Simpan halaman**.
3. Ulangi untuk halaman berikutnya. Setelah selesai, ketuk **Selesai**.
4. Pilih tampilan (Dokumen / Warna asli / Abu-abu / Hitam-putih) dan ukuran kertas (A4 / F4).
5. **Bagikan PDF** (WhatsApp, Drive, email) atau **Simpan PDF / JPG**.

Foto dari galeri juga bisa dipindai (ikon gambar di kanan atas).

## Privasi
Semua pemrosesan terjadi di HP. Tidak ada unggahan, akun, iklan, atau pelacak.
Halaman yang sedang dikerjakan disimpan di HP sampai Anda memulai dokumen baru.

## Teknis
Satu berkas HTML tanpa pustaka luar: deteksi tepi (Otsu + komponen terbesar + segi empat terluas),
pelurusan perspektif (homografi), perataan cahaya latar, dan penyusun PDF sendiri (JPEG/DCTDecode).
Aplikasi independen; bukan aplikasi resmi instansi pemerintah mana pun.

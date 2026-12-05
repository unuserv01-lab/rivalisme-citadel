# Rivalisme Citadel

Kode Space "Rivalisme Citadel" (Muse) — dunia web kastil first-person untuk RivalismeUniverse.
Satu gapura melayani 7 ruangan: Grand Hall, Observatory, Grand Library, Inventor's Wing,
Art Gallery, Archive Tower, The Bazaar (Marketplace).

## File

- `citadel-home-3-ruang.html` — kode lengkap (HTML/CSS/JS) dalam satu file, VERSI KODE SAJA.
  51 aset gambar dicopot dan diganti placeholder `[ASSET:...:stripped-for-reference]`
  supaya file ringan (205 KB; versi lengkap dengan gambar 103 MB). Gambar aslinya
  tinggal di Space Muse, bukan di repo ini. Salinan deployable lengkap
  (index.html + 51 aset WebP, ~19 MB) ada di `citadel-deploy/` lokal.

## Status (6 Des 2026, 02:43 WIB)

- Intro lampu gantung antik (no-transition): satu track 530vh, lampu naik + gelap menipis,
  lalu pintu berayun terbuka langsung ke ruangan. Kalimat Tuan di layar lampu:
  "Each of us is the protagonist of our own story. / So write yours before someone
  else writes it for you." —R
- Patung: tiap pintu punya patung Dewi marmer putih di air mancur emas (Grand Hall Dewi
  Kunti, Observatory Dewi Ratih, Grand Library Dewi Drupadi, Inventor's Wing Dewi
  Subhadra, Art Gallery Sri Buana Tungga Dewi, Archive Tower Nyi Roro Kidul, The Bazaar
  Dewi Sri; Pintu Utama Srikandi). Patung utuh dari atas, terkunci diam saat dibaca.
- Manifesto (About) mengambang DI DALAM gerbang Pintu Utama: tiap baris naik dan
  hilang per baris saat menyentuh kaki patung; setelah blok Penulis, muncul tombol
  kembali. Kontak + footer RIVALISME © 2026 kini jadi footer bawah di semua ruangan.
- Mode Siang/Malam di header (crossfade); tiap gerbang + interior punya versi siang
  dan malam. Navigasi antar ruangan hanya lewat tombol header; tiap ruangan mentok
  (scroll tidak bocor ke ruangan lain).

Work in progress — isi ruangan (terutama Grand Library) masih diisi dari blog.

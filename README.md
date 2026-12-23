# Kartu Ucapan Selamat Tahun Baru 2027

Hasil modifikasi dari dua repo:

- Basis tampilan: https://github.com/Michael-octova-kambey/Tahun_baru
  (angka 2027 dan kembang api meriah). Teks "Happy New Year" diganti
  "Selamat Tahun Baru", dan dua gelas sampanye diganti dua terompet tahun baru.
- Fitur & lagu: https://github.com/robmanihuruk-srgh/UcapanTahunBaru
  (input nama pengirim, kata mutiara acak, bagikan kartu, dan lagu
  `Music_NewYear.mp4` — trek audionya disematkan langsung di
  `index.html` agar tetap bunyi walau dibuka sebagai berkas tunggal).

## Cara pakai

1. Buka `index.html` di browser.
2. Isi nama pengirim (tampil apa adanya, tanpa tanda dash).
3. Tekan **Ganti kata mutiara** untuk acak (12 pilihan), atau
   **Tulis sendiri** untuk kata mutiara buatanmu.
4. Tekan **Bagikan kartu** atau **Kirim via WhatsApp**. Tautan yang
   dibagikan berbentuk:
   mengikuti alamat hosting tempat halaman dibuka, contoh:
   - Vercel: `https://ucapan-tahun-baru.vercel.app/?name=Tiyoy&v=1`
   - GitHub Pages: `https://tiyoy.github.io/ucapan-tahun-baru/?name=Tiyoy&v=1`

   (`v` = nomor kata mutiara; kata mutiara sendiri memakai `q=...`.)
5. Penerima membuka tautan itu: editor tersembunyi, yang tampil
   hanya ucapan, nama pengirim, dan tombol musik.

Penting: agar penerima melihat versi terompet 2027 ini, `index.html`
terbaru harus di-deploy ke hosting yang dipakai — proyek Vercel
`ucapan-tahun-baru` (menggantikan versi lama 2026 yang masih tayang
di domain itu) atau repo GitHub Pages baru.

## Berkas

- `index.html` — seluruh halaman + lagu tersemat (satu berkas, ±360 KB)
- `lagu-tahun-baru.m4a` — salinan lagu terpisah (tidak wajib diunggah)

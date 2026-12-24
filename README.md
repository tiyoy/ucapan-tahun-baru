# Kartu Ucapan Selamat Tahun Baru 2027

Kartu ucapan digital interaktif untuk menyambut Tahun Baru 2027.
Halaman ini menampilkan animasi angka 3D "2027", kembang api, dan
terompet tahun baru di atas latar malam berbintang, lengkap dengan
kata mutiara, nama pengirim, musik, serta tombol untuk membagikan
kartu melalui WhatsApp. Tautan yang dibagikan berisi nama dan ucapan,
sehingga penerima langsung melihat kartu khusus untuknya saat dibuka.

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
  (dipakai juga sebagai alamat cadangan saat berkas dibuka lokal)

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
- `og-image-2027.jpg` — gambar pratinjau/thumbnail WhatsApp (1200×630)

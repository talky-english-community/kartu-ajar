# Kartu Ajar Talky — cara pasang

Halaman ini berisi kartu ajar satu pertemuan: petunjuk, materi, dan game dalam satu layar HP.

Isi: 3 level (Basic, Upper-Basic, Intermediate) × 96 pertemuan = 288 kartu, 1.440 sesi.
Pilih level dan pertemuan dari daftar di bagian atas.

## Cara pakai harian

1. Ketuk tombol level: **Basic**, **Upper**, atau **Inter**. Daftar pertemuan langsung menyempit ke level itu.
2. Tombol **Grup** (kanan atas): buat grup kelas, mis. "Senin 16.00". Pilih levelnya.
3. Setelah grup aktif, tutup halaman. Saat dibuka lagi, kartu langsung menampilkan pertemuan grup itu.
4. Setelah Sesi 5, tombol bawah berubah jadi **Pertemuan berikutnya ›**. Satu ketukan, grup pindah ke pertemuan berikutnya.

Pilihan dan grup disimpan di HP (localStorage). Tidak perlu internet.
Hapus grup lewat tombol **×** di panel Grup. Data hilang kalau data situs dihapus di pengaturan Chrome.

## Langkah pasang ke GitHub Pages (sekali saja, ±3 menit)

1. Buat repo baru di GitHub. Nama bebas, contoh: `kartu-ajar`. Pilih **Public**.
2. Klik **Add file → Upload files**. Unggah semua file di folder ini, termasuk foldernya ikon:
   - `index.html`
   - `manifest.webmanifest`
   - `sw.js`
   - `icon-192.png`
   - `icon-512.png`
   - `README.md` (boleh dilewati)
3. Klik **Commit changes**.
4. Buka **Settings → Pages**. Di bagian **Branch**, pilih `main` dan folder `/ (root)`. Klik **Save**.
5. Tunggu 1–2 menit. Alamatnya muncul di halaman itu:
   `https://NAMA-AKUN.github.io/kartu-ajar/`
6. Buka alamat itu di Chrome di HP. Tunggu sampai halaman terbuka penuh.
7. Chrome → menu titik tiga → **Tambahkan ke layar utama** (Add to Home screen).
   Di iPhone: Safari → ikon Bagikan → **Add to Home Screen**.

Setelah langkah 6, halaman tersimpan di HP. Bisa dibuka tanpa internet.

## Kalau alamat dibuka tapi yang muncul teks kode

Folder yang diunggah salah. File `index.html` harus ada di halaman paling atas repo, bukan di dalam subfolder.

## Kalau ikon tidak muncul saat ditanam

Hapus pintasan lama, buka alamatnya lagi di Chrome, lalu ulangi langkah 7.

## Mengubah isi

Semua materi ada di `index.html`, di bagian `const MEETINGS = [...]` di dalam tag `<script>`.
Setelah diganti, naikkan versi cache di `sw.js`: `kartu-ajar-v4` menjadi `kartu-ajar-v5` (dan seterusnya).
Kalau tidak, HP masih memakai versi lama.

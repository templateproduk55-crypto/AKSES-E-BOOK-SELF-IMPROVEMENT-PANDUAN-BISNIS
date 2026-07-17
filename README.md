# Kumpulan E-Book Self Improvement & Panduan Bisnis

Halaman statis (HTML/CSS/JS murni, tanpa build tool) berisi 215 e-book self improvement & bisnis, tampil dalam kartu bergaya emas-hijau lengkap dengan fitur pencarian judul.

## Isi folder ini

- `index.html` → halaman utamanya (satu file saja, semua CSS & JS sudah menyatu di dalamnya).
- `.nojekyll` → file kosong wajib ada, supaya GitHub Pages **tidak** memproses situs lewat Jekyll (ini penyebab utama kalau tampilan yang muncul cuma judul + garis polos seperti di screenshot kamu).

## Kenapa sebelumnya gagal?

Tampilan "judul besar + garis horizontal, tanpa isi" itu adalah **tema default Jekyll bawaan GitHub Pages**, bukan hasil dari `index.html` kamu. Ini biasanya terjadi karena:

1. File `index.html` tidak berada tepat di **root** repository (misalnya malah masuk ke dalam subfolder), atau
2. GitHub Pages memproses repo sebagai situs Jekyll dan entah kenapa mengambil nama repo sebagai judul otomatis (terjadi kalau `index.html` tidak terbaca / dianggap tidak valid sebagai entry point).

Menambahkan file `.nojekyll` kosong di root repo akan mematikan pemrosesan Jekyll sepenuhnya, sehingga `index.html` kamu ditampilkan apa adanya.

## Cara upload yang benar (step by step)

1. Buka repository GitHub kamu (yang namanya jadi bagian dari URL, contoh: `AKSES-E-BOOK-SELF-IMPROVEMENT-PANDUAN-BISNIS`).
2. Klik **Add file → Upload files**.
3. Upload **kedua file ini sekaligus**: `index.html` dan `.nojekyll`.
   - Pastikan keduanya masuk ke **root** repo (bukan di dalam folder apa pun). Kalau di halaman upload terlihat path seperti `folder/index.html`, hapus bagian foldernya dulu sebelum commit.
4. Klik **Commit changes**.
5. Buka **Settings → Pages** (menu di sisi kiri).
6. Di bagian **Build and deployment → Source**, pilih **Deploy from a branch**.
7. Di bagian **Branch**, pilih `main` (atau `master`) dan folder `/ (root)`, lalu klik **Save**.
8. Tunggu 1-2 menit, lalu buka lagi URL situsnya (contoh: `https://username.github.io/nama-repo/`). Jangan lupa **hard refresh** (Ctrl+Shift+R di desktop, atau tutup-buka tab di HP) karena browser sering menyimpan cache tampilan lama.

## Catatan tambahan

- Nama file **harus** persis `index.html` (huruf kecil semua) supaya otomatis terbuka saat orang mengakses alamat root situs.
- Kalau nanti mau update daftar e-book (tambah/ubah link), tinggal edit ulang `index.html` dan upload lagi menimpa file lama dengan cara yang sama.
- Situs ini murni statis — tidak butuh Node.js, npm, atau proses build apa pun.

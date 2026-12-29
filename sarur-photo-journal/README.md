# SARUR / PHOTO JOURNAL

Website photo journal statis, dibuat dengan HTML, CSS, dan JavaScript biasa agar mudah dipublikasikan melalui **GitHub Pages**. Tidak perlu Node.js, build, database, atau framework.

## Menjalankan di laptop
1. Ekstrak ZIP.
2. Buka folder `sarur-photo-journal` di VS Code.
3. Buka `index.html` dengan browser (atau gunakan ekstensi Live Server di VS Code).

## Personalisasi sebelum publikasi
- Ubah nama dan teks perkenalan di `index.html`. Halaman galeri ada di `gallery.html`; nama di header/footer diganti di kedua file.
- Ganti `@yourusername` dan `youremail@example.com` dengan akun milikmu.
- Ganti foto di `assets/images/` dengan foto sendiri. Pertahankan nama file agar tidak perlu mengubah HTML:
  - `hero.svg`
  - `about.svg`
  - `photo-01.svg` sampai `photo-06.svg`
- Foto contoh di folder tersebut adalah placeholder. Jangan lupa menggantinya sebelum website dibagikan.

## Publikasi gratis lewat GitHub Pages
1. Buat repository baru di GitHub, misalnya `photo-journal`.
2. Upload seluruh isi folder ini ke repository (pastikan `index.html` berada di root repository, bukan di dalam folder bertingkat).
3. Buka **Settings → Pages**.
4. Pada **Build and deployment**, pilih **Deploy from a branch**.
5. Pilih branch `main` dan folder `/(root)`, lalu klik **Save**.
6. Tunggu proses publikasi. Alamat biasanya berbentuk `https://USERNAME.github.io/photo-journal/`.

Jika ingin alamat tanpa `/photo-journal/`, buat repository dengan nama persis `USERNAME.github.io`.

## Catatan
- Website ini tidak memiliki panel admin. Untuk mengganti atau menambah foto, edit file foto/HTML lalu upload perubahan ke GitHub.
- Google Fonts membutuhkan koneksi internet; jika offline, website memakai font cadangan.
- Jangan masukkan password, token, atau data rahasia ke file website publik.

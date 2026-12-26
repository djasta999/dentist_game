# GigiGo! — Petualangan Senyum Sehat

Game edukasi kesehatan gigi dan mulut berbasis web untuk anak usia 7–10 tahun
(5–6 tahun dengan pendamping), bersama Gosy si maskot gigi dan Mika.

## Cara bermain

Buka `index.html` di browser, atau aktifkan GitHub Pages
(Settings → Pages → Deploy from a branch → `main` / root) lalu buka
`https://djasta999.github.io/dentist_game/`.

Alur: Home → Intro → 4 misi kuis → Result (Smile Hero) → Main Lagi.
Jawaban benar pertama per misi: +10 poin, +1 bintang (maksimum 40 poin / 4 bintang).
Jawaban salah tidak mengurangi skor; urutan opsi diacak setiap sesi.

## Teknologi

Phaser 4.3.0 + TypeScript + Vite. `index.html` di repo ini adalah build
satu file (semua aset ter-inline) sehingga bisa dimainkan tanpa server,
tanpa akun, dan tanpa pengumpulan data anak.

> Materi ini adalah edukasi umum dan bukan pengganti saran dokter gigi.
> Peninjauan tenaga kesehatan gigi disarankan sebelum publikasi luas.

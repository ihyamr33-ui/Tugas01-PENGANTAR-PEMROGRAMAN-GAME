# Space Shooter — Tugas 1 Pengantar Pemrograman Game

Game tembak luar angkasa sederhana yang dibuat dengan **Python** dan **Pygame**
untuk Tugas 1 mata kuliah Pengantar Pemrograman Game.

**Nama:** Ihya Miftahurrohman
**NIM:** 301250017
**Kelas:** 3B Teknik Informatika — Universitas Bale Bandung (UNIBBA)

## Tentang Game

Pemain mengendalikan pesawat luar angkasa yang menembak musuh UFO
yang turun dari atas layar. Skor bertambah setiap musuh tertembak,
dan nyawa berkurang jika pesawat bertabrakan dengan musuh.
Game berakhir jika nyawa habis.

## Fitur

- Pesawat bergerak dengan tombol panah
- Menembak dengan tombol spasi
- Musuh UFO muncul dan turun dari atas
- Sistem skor dan nyawa (3 nyawa)
- Layar intro dan game over
- Efek suara tembakan dan ledakan
- Musik latar
- Aset gambar dan suara dibuat sendiri dari kode

## Cara Bermain

| Tombol | Fungsi |
|--------|--------|
| Panah kiri/kanan/atas/bawah | Menggerakkan pesawat |
| Spasi | Menembak |

## Cara Menjalankan

```bash
pip install pygame
python make_assets.py
python main.py
```

## Struktur Proyek

```
.
├── main.py            # Kode utama game
├── make_assets.py     # Membuat aset gambar dan suara
├── test_headless.py   # Uji otomatis 600 frame
├── assets/            # Gambar dan suara game
├── screenshots/       # Screenshot intro, gameplay, game over
└── requirements.txt   # Daftar library yang dibutuhkan
```

## Screenshot

![Gameplay](screenshots/02-gameplay.png)

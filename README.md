# 📱 Flappy Phone: Kabur dari Deadline!

> *Sebuah HP kecil bersayap nekat terbang menembus hutan beton kota — sementara para karyawan di balik jendela masih lembur dikejar deadline...*

**Flappy Phone** adalah game 2D bergaya *Flappy Bird* yang dibuat **100% dalam 1 file HTML** — tanpa library, tanpa framework, tanpa build step. Buka, klik, terbang! 🚀

🎮 **[▶ MAINKAN SEKARANG](https://USERNAME.github.io/REPO-NAME/)** *(ganti dengan URL GitHub Pages-mu)*

---

## 🕹️ Cara Bermain

| Aksi | Kontrol |
|------|---------|
| Terbang / Lompat | `SPASI` ⌨️ |
| Terbang / Lompat | `Klik Kiri` 🖱️ |
| Terbang / Lompat | `Tap` layar 📱 (mobile friendly!) |

Misimu sederhana: **terbangkan si HP melewati celah antar gedung perkantoran sebanyak mungkin.** Satu gedung terlewati = +1 skor. Menabrak gedung atau jatuh ke jalan = game over (dan deadline menang lagi 😵).

## ✨ Fitur

- 📱 **Hero unik** — bukan burung, tapi HP bersayap dengan mata yang melirik mengikuti arah terbang
- 🏢 **Gedung prosedural** — setiap gedung punya lebar, warna, dan bentuk acak, lengkap dengan antena berkedip, tangki air, dan unit AC di atap
- 👨‍💻 **Karyawan di jendela** — lihat lebih dekat: ada yang kerja santai di depan monitor, dan ada yang **panik dikejar deadline** (jendela berkedip merah + tangan ke atas!)
- 🌗 **Siklus siang → senja → malam** yang berubah mulus seiring skor naik
- 🌧️ **Hujan dinamis** mulai turun saat skor ~10
- ⛈️ **Badai petir** menyambar (lengkap dengan kilat & suara gemuruh) saat skor 20+
- ⭐ Bintang berkelip, bulan, awan paralaks, dan siluet kota berlapis
- 🔊 Efek suara 8-bit retro (Web Audio API — tanpa file audio!)
- 🏆 **High score** tersimpan otomatis di `localStorage`
- 🥇 Sistem **pangkat karyawan**: dari *"Masih Onboarding..."* sampai *"CEO of Flying!"*

## 🌦️ Sistem Cuaca

| Skor | Suasana |
|------|---------|
| 0 – 9 | ☀️ Siang cerah, kerja masih santai |
| ~10 | 🌆 Senja + 🌧️ gerimis mulai turun |
| ~15 | 🌃 Langit menggelap, hujan deras |
| 20+ | 🌙⛈️ Malam badai petir — *crunch time!* |

## 🚀 Deploy ke GitHub Pages (1 Menit)

1. Buat repository baru di GitHub
2. Upload `index.html` (dan `README.md` ini)
3. Buka **Settings → Pages**
4. Pada **Source**, pilih branch `main` dan folder `/ (root)` lalu **Save**
5. Tunggu ±1 menit, game-mu live di `https://USERNAME.github.io/REPO-NAME/` 🎉

Atau lewat terminal:

```bash
git init
git add index.html README.md
git commit -m "🎮 Flappy Phone: Kabur dari Deadline!"
git branch -M main
git remote add origin https://github.com/USERNAME/REPO-NAME.git
git push -u origin main
# lalu aktifkan Pages di Settings → Pages → branch main
```

## 📁 Struktur Proyek

```
.
├── index.html   ← Seluruh game ada di sini (HTML + CSS + JS + audio)
└── README.md    ← Kamu sedang membacanya 👋
```

## 🛠️ Teknologi

- **HTML5 Canvas** — rendering game 60 FPS
- **Vanilla JavaScript** — nol dependency
- **Web Audio API** — efek suara dibangkitkan secara prosedural
- **localStorage** — penyimpanan high score

---

*Dibuat dengan ☕ dan sedikit trauma deadline. Selamat terbang — semoga sinyalmu kuat dan deadline-mu jauh!* 📱💨

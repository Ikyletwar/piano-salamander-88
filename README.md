# 🎹 Piano Salamander 88

Piano grand **88 tuts** yang berjalan langsung di browser, memakai sampel rekaman akustik asli dari **Salamander Grand Piano V3** (Yamaha C5). Tanpa instalasi, tanpa build step — cukup buka halamannya dan mainkan.

**Demo online:** https://ikyletwar.github.io/piano-salamander-88/

![HTML](https://img.shields.io/badge/HTML-single--file-e34f26?logo=html5&logoColor=white)
![Tanpa build](https://img.shields.io/badge/build-none-34d399)
![Lisensi sampel](https://img.shields.io/badge/samples-CC%20BY%203.0-e5a93c)

## ✨ Fitur

- **88 tuts lengkap** (A0–C8) dengan tata letak tuts putih & hitam yang presisi.
- **Sampel akustik HD** — 30 sampel Salamander Grand Piano V3 dimuat dari Tone.js Audio CDN, dengan *fallback* sintesis bila sampel gagal dimuat.
- **Kontrol keyboard QWERTY** — tombol **Q–M** untuk tuts putih, **Shift + Q–M** untuk tuts hitam.
- **Geser posisi & lompat oktaf** — tombol ◀ ▶, Oktaf ±1, serta tombol lompat oktaf cepat.
- **Sustain pedal** dengan tombol **Spasi**, plus slider **Reverb** dan **Volume**.
- **Detektor akord real-time** — mengenali nama akord dari nada yang sedang ditekan.
- **Visualizer spektrum audio** dan tampilan nada/frekuensi aktif.
- **Rekam & putar ulang** permainan langsung di browser.
- **5 lagu demo** — Canon in D, Für Elise, Moonlight Sonata, Ode to Joy, Twinkle Twinkle Little Star.
- **Dukungan Web MIDI** — deteksi perangkat MIDI yang terhubung.
- Responsif dan bisa dimainkan lewat layar sentuh (mobile/tablet).

## 🎮 Kontrol

| Aksi | Tombol |
| --- | --- |
| Tuts putih | `Q W E R T Y U I O P` |
| Tuts hitam | `Shift` + `Q W E R T Y U I O P` |
| Sustain pedal | `Spasi` |
| Geser posisi Q | Tombol ◀ / ▶ |
| Naik/turun oktaf | Tombol `Oktaf +1` / `Oktaf -1` |
| Putar lagu demo | Pilih lagu → `▶ Putar Demo` |
| Rekam / putar rekaman | `● Rekam` / `▶ Putar Rekaman` |

> Klik atau sentuh halaman sekali terlebih dahulu agar browser mengizinkan pemutaran audio (kebijakan autoplay).

## 🚀 Menjalankan secara lokal

Tidak perlu server atau dependensi. Cukup buka `index.html` di browser modern:

```bash
git clone https://github.com/Ikyletwar/piano-salamander-88.git
cd piano-salamander-88
xdg-open index.html   # Linux
# open index.html     # macOS
# start index.html    # Windows
```

Atau jalankan server statis sederhana:

```bash
python3 -m http.server 8000
# lalu buka http://localhost:8000
```

## 🛠️ Teknologi

- HTML, CSS, dan JavaScript murni dalam satu file.
- **Web Audio API** untuk pemutaran sampel, reverb (ConvolverNode), kompresor, dan analisis spektrum.
- **Tone.js Audio CDN** sebagai sumber sampel Salamander.
- **Web MIDI API** untuk input perangkat MIDI.

## 🙏 Kredit & Lisensi

- **Sampel audio:** [Salamander Grand Piano V3](https://archive.org/details/SalamanderGrandPianoV3) oleh **Alexander Holm**, dilisensikan di bawah [Creative Commons Attribution 3.0 (CC BY 3.0)](https://creativecommons.org/licenses/by/3.0/).
- **Kode aplikasi:** © 2026 Ikyletwar — dirilis di bawah [MIT License](LICENSE).

Proyek ini tidak berafiliasi dengan Yamaha, Tone.js, atau pembuat sampel Salamander.

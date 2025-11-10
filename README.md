# 🎵 Lyrics Visualizer — Terminal Music Player with Live Lyrics

## 📘 Introduction
**Lyrics Visualizer** adalah aplikasi Python yang memutar file musik (`.mp3`) sambil menampilkan **lirik tersinkronisasi** dan **visualisasi audio berwarna** langsung di terminal Anda.  
Proyek ini menggabungkan kekuatan *audio streaming*, *lyric fetching*, dan *ANSI color rendering* untuk menciptakan pengalaman mendengarkan musik interaktif di CLI.

Aplikasi ini secara otomatis mengambil lirik lagu dari **LRCLib API** berdasarkan nama file lagu, atau menggunakan file `.lrc` lokal jika tersedia.

---

## 🗂️ Table of Contents
1. [Features](#-features)  
2. [Requirements](#-requirements)  
3. [Installation](#-installation)  
4. [Usage](#-usage)  
5. [Configuration](#-configuration)  
6. [How It Works](#-how-it-works)  
7. [Example Output](#-example-output)  
8. [Troubleshooting](#-troubleshooting)  
9. [Contributors](#-contributors)  
10. [License](#-license)

---

## ✨ Features
- 🎧 Memutar file audio `.mp3` langsung di terminal.  
- 🪄 Menampilkan **lirik lagu tersinkronisasi** (real-time).  
- 🌈 Visualisasi audio berwarna dengan **ANSI color rendering**.  
- 🔍 Otomatis mencari dan mengunduh lirik tersinkronisasi dari **LRCLib API**.  
- 💾 Mendukung pencarian file `.lrc` lokal untuk penggunaan offline.  
- ⚙️ Dapat mengatur *offset waktu lirik* secara manual.  
- 🖥️ Antarmuka terminal yang dinamis dan berwarna.

---

## 🧰 Requirements

Pastikan Anda memiliki **Python 3.8+** dan pustaka berikut terpasang:

```bash
pip install numpy sounddevice soundfile pyfiglet requests
```

### Dependensi Python
| Library | Kegunaan |
|----------|-----------|
| `numpy` | Pengolahan data audio |
| `sounddevice` | Streaming output audio ke speaker |
| `soundfile` | Membaca file `.mp3` |
| `requests` | Mengambil lirik dari API LRCLib |
| `pyfiglet` | (Opsional) Tampilan teks artistik di terminal |
| `difflib`, `re`, `tempfile`, `shutil`, `os` | Fungsi pendukung sistem |

---

## ⚙️ Installation

1. Clone atau unduh repositori proyek ini.  
2. Pastikan file lagu (misalnya `Halo - Prezioso x Harris Ford feat. Shibui.mp3`) berada dalam folder proyek.  
3. Pastikan nama file mengikuti format:
   ```
   Artist - Title.mp3
   ```
   agar sistem bisa mendeteksi judul dan artis dengan benar.
4. Jalankan skrip utama:

   ```bash
   python3 lyrics.py
   ```

---

## ▶️ Usage

Program akan:
1. Membaca file `.mp3` yang telah Anda tentukan di variabel `AUDIO_FILE`.
2. Mencoba mengambil lirik dari **LRCLib**.
3. Jika gagal, mencoba mencocokkan file `.lrc` di folder `~/lyrics`.
4. Memutar lagu dan menampilkan **visualisasi suara** serta **lirik tersinkronisasi** secara langsung di terminal.

---

## 🔧 Configuration

Anda dapat menyesuaikan beberapa parameter di awal file `lyrics.py`:

```python
AUDIO_FILE = "Halo - Prezioso x Harris Ford feat. Shibui.mp3"  # Ganti dengan lagu Anda
START_TIME = 72   # Mulai pemutaran dari detik ke-72
LYRIC_OFFSET = 0  # Atur sinkronisasi lirik (+ untuk mundur, - untuk maju)
LRC_FOLDER = os.path.expanduser("~/lyrics")  # Folder penyimpanan lirik lokal
BLOCKSIZE = 2048  # Ukuran blok audio untuk streaming
```

💡 **Tips:**  
Jika lirik tidak sinkron, ubah `LYRIC_OFFSET` dengan nilai positif atau negatif kecil (misal `0.5` atau `-0.5`).

---

## 🧠 How It Works

1. **Fetching Lyrics:**  
   - Skrip memanggil endpoint `https://lrclib.net/api/search` dengan judul & artis.
   - Jika ditemukan lirik tersinkronisasi (`syncedLyrics`), hasil disimpan sementara sebagai file `.lrc`.

2. **Audio Processing:**  
   - File `.mp3` dibaca dengan `soundfile`.
   - Audio dinormalisasi (`np.max(np.abs(data))`).

3. **Visualization:**  
   - Nilai amplitudo diubah menjadi blok warna menggunakan ANSI escape code.
   - Warna berganti secara halus menggunakan konversi HSV → RGB.

4. **Lyrics Rendering:**  
   - Lirik ditampilkan secara real-time berdasarkan waktu pemutaran audio.

---

## 🖼️ Example Output

```
███████      ████
█████████████████
███████────██████
        🎵 Playing: Halo - Prezioso x Harris Ford feat. Shibui 🎶

          You are my halo
          You make me feel alive...
```

*(Tampilan warna dapat berbeda tergantung terminal Anda.)*

---

## 🪲 Troubleshooting

| Masalah | Solusi |
|----------|--------|
| ❌ Lirik tidak muncul | Pastikan file `.mp3` dinamai dengan format yang benar (`Artist - Title.mp3`) |
| 🌐 Gagal mengambil lirik online | Periksa koneksi internet atau coba lagi nanti |
| ⚡ Visualisasi lag | Kurangi `BLOCKSIZE` atau gunakan terminal lebih ringan |
| 🕓 Lirik tidak sinkron | Sesuaikan nilai `LYRIC_OFFSET` |

---

## 👥 Contributors
- **Developer Utama:** Anda 🎧  
- **Sumber Lirik:** LRCLib.net  
- **Inspirasi Visualisasi:** berbagai CLI audio visualizer open-source

---

## 📜 License
Proyek ini bersifat **open source**. Anda dapat memodifikasi, menggunakan, dan mendistribusikannya untuk keperluan pribadi atau pembelajaran.

---

## 💬 Notes
Jika Anda ingin menambahkan fitur seperti:
- Tampilan GUI sederhana,
- Sinkronisasi otomatis antar lirik dan visualisasi,
- Integrasi Spotify API,

Anda dapat memperluas proyek ini dengan mudah karena strukturnya modular dan berbasis Python murni.

# BiCARA (Arvi)

Asisten latihan pelafalan bahasa Inggris untuk anak TK dan SD yang tetap bisa dipakai tanpa internet.

![Next.js](https://img.shields.io/badge/Next.js-14-black?style=flat-square&logo=next.js)
![FastAPI](https://img.shields.io/badge/FastAPI-Python_3.11-009688?style=flat-square&logo=fastapi)
![faster-whisper](https://img.shields.io/badge/STT-faster--whisper-blue?style=flat-square)
![License](https://img.shields.io/badge/License-MIT-green?style=flat-square)

BiCARA (Bimbingan Cerdas Anak Berbahasa) kami buat untuk APHACTON 2026, kategori Smart Village Technology. Asistennya kami beri nama Arvi. Arvi mendengarkan ucapan anak, mengubahnya jadi teks, menilai pelafalannya, lalu membacakan contoh pengucapan yang benar. Semua proses inti berjalan di laptop sekolah, jadi kelas tetap bisa latihan walaupun sinyal hilang.

## Kenapa kami membuat ini

Kami berangkat dari dua masalah yang sering muncul di sekolah dasar pinggiran kota dan desa:

1. Banyak guru bahasa Inggris di TK dan SD bukan lulusan pendidikan bahasa Inggris. Mereka sering ragu soal pelafalan baku dan notasi IPA. Padahal salah ucap yang terbawa sejak kecil susah diperbaiki di kemudian hari.
2. Internet di sekolah sering putus, dan kuota data menambah biaya operasional. Aplikasi belajar berbasis cloud jadi tidak bisa diandalkan untuk dipakai setiap hari di kelas.

## Mitra: EGIS Kartasura

Kebutuhan BiCARA kami susun bersama Essentials Global Islamic School (EGIS) di Jl. Veteran, Dusun I, Singopuran, Kartasura, Sukoharjo, Jawa Tengah. Sekolah ini berada di bawah Yayasan Pilar Peradaban dengan visi _"Global Mindset, Rooted in Islamic Values"_, dan mengajar jenjang Early Years (PAUD/TK) sampai Primary School (SD kelas 1-6).

Guru di EGIS butuh alat bantu di kelas untuk mengecek cara ucap sebuah kata dan memandu siswa berlatih, tanpa bergantung pada koneksi internet.

## Fitur

Aplikasi punya dua mode dalam satu halaman:

| Mode Guru (Co-Teacher)           | Mode Siswa                             |
| -------------------------------- | -------------------------------------- |
| Notasi fonetik (IPA) setiap kata | Flashcard kosakata bergambar           |
| Pemenggalan suku kata            | Rekam suara langsung dari browser      |
| Audio contoh pengucapan          | Skor muncul begitu selesai merekam     |
| Contoh kalimat sesuai konteks    | Bintang dan pujian sebagai penyemangat |

Selain itu:

- **Avatar Arvi.** Visualizer HTML5 Canvas yang bergerak mengikuti suara.
- **Flashcard.** Berisi kata, gambar emoji, arti dalam bahasa Indonesia, ejaan, dan tips posisi lidah.
- **Pilihan jenjang.** PAUD (4-6 tahun), SD kelas rendah (6-9 tahun), dan SD kelas tinggi (9-12 tahun).
- **Wake word "Hi Arvi".** Guru atau siswa bisa langsung bicara tanpa klik tombol dulu.
- **Halaman `/test-mic`.** Untuk mengecek mikrofon sebelum kelas mulai.

## Arsitektur

Frontend dan backend sama-sama berjalan di laptop sekolah. Internet hanya dipakai untuk satu fitur opsional, yaitu obrolan bebas di luar materi lewat GPT-4o-mini (Omniroute API). Saat offline, Arvi menjawab dengan respons berbasis aturan.

```
Laptop sekolah
│
├── Frontend: Next.js 14 (port 3000)
│     UI, perekam audio, visualizer, pilihan topik dan jenjang
│            │
│            │ REST API
│            ▼
└── Backend: FastAPI (port 8000)
      ├── STT     : faster-whisper tiny.en, INT8, CPU
      ├── Scoring : Levenshtein, Jaro-Winkler, Double Metaphone, Soundex
      ├── TTS     : Edge TTS / Kokoro ONNX (offline)
      └── Materi  : 8 topik, sekitar 70 kata
             │
             │ opsional, hanya saat online
             ▼
      Omniroute API (GPT-4o-mini)
```

## Cara menilai pelafalan

Whisper mengubah ucapan anak menjadi teks, lalu backend membandingkan teks itu dengan kata target memakai empat algoritma. Kami tidak memakai satu algoritma saja karena anak Indonesia sering mengucapkan kata dengan logat lokal, misalnya "apel" untuk _apple_. Ucapan seperti itu masih bisa dipahami dan tidak sepantasnya dapat nilai nol.

```
Skor = 0,40 × Levenshtein + 0,30 × Jaro-Winkler + 0,30 × Double Metaphone + bonus Soundex
```

| Algoritma        | Bobot | Yang diukur                                                             |
| ---------------- | :---: | ----------------------------------------------------------------------- |
| Levenshtein      |  40%  | Berapa huruf yang harus diubah agar sama dengan kata target             |
| Jaro-Winkler     |  30%  | Kecocokan awal kata, dengan toleransi huruf yang tertukar               |
| Double Metaphone |  30%  | Kemiripan bunyi menurut aturan pelafalan bahasa Inggris                 |
| Soundex          | Bonus | Kesamaan kelompok bunyi konsonan, untuk memberi ruang pada logat daerah |

| Skor        | Hasil            | Respons Arvi                          |
| ----------- | ---------------- | ------------------------------------- |
| 85 ke atas  | 5 bintang        | _Excellent_                           |
| 65-84       | 2 bintang, lulus | _Good, clear pronunciation_           |
| di bawah 65 | belum lulus      | _Keep trying_, siswa diajak mengulang |

## Materi

Saat ini BiCARA memuat 8 topik dengan sekitar 70 kata:

1. **Fruits:** apple, banana, orange, mango, watermelon, papaya, grape, pineapple, strawberry, melon
2. **Animals:** cat, dog, bird, fish, elephant, lion, monkey, duck, cow, rabbit
3. **Colors:** red, blue, green, yellow, orange, purple, pink, black, white, brown
4. **Numbers:** one sampai ten
5. **Family:** father, mother, brother, sister, baby, grandfather, grandmother
6. **School Objects:** book, pencil, eraser, bag, ruler, chair, table, classroom
7. **Actions:** walk, run, jump, read, write, eat, drink, sleep, wash, play
8. **Greetings:** hello, good morning, good afternoon, good night, goodbye, thank you, how are you, nice to meet you

Materi bahasa Arab untuk melengkapi kurikulum EGIS masuk dalam rencana pengembangan.

## Tech stack

| Bagian                   | Teknologi                                  |
| ------------------------ | ------------------------------------------ |
| Frontend                 | Next.js 14 (App Router), React, TypeScript |
| Styling                  | Tailwind CSS, Lucide Icons                 |
| Audio di browser         | Web Audio API, MediaRecorder               |
| Backend                  | FastAPI, Python 3.11+                      |
| Speech-to-text           | faster-whisper `tiny.en` (INT8, CPU)       |
| Text-to-speech           | Edge TTS, Kokoro ONNX                      |
| Penilaian                | Jellyfish + aturan buatan sendiri          |
| Obrolan bebas (opsional) | Omniroute API (GPT-4o-mini)                |

## Struktur folder

```text
.
├── setup.ps1                  # instalasi otomatis (PowerShell)
├── run.bat                    # menjalankan frontend + backend sekaligus
├── README.md
├── backend/
│   ├── main.py                # entry point FastAPI
│   ├── requirements.txt
│   ├── .env.example
│   ├── data/
│   │   └── curriculum.json    # 8 topik dan kosakatanya
│   └── services/
│       ├── stt_service.py     # speech-to-text (faster-whisper)
│       ├── scoring_service.py # penilaian pelafalan
│       ├── tts_service.py     # text-to-speech (Edge / Kokoro)
│       ├── chat_service.py    # respons berbasis aturan + LLM
│       └── conversation.py    # state percakapan
└── frontend/
    ├── package.json
    ├── .env.example
    ├── app/
    │   ├── layout.tsx
    │   ├── page.tsx           # halaman utama
    │   └── test-mic/          # cek mikrofon
    └── components/
        ├── ArviAvatar.tsx     # visualizer audio
        ├── CenterCard.tsx     # flashcard + IPA
        └── TopicSelector.tsx  # pilihan topik
```

## Instalasi

Yang dibutuhkan:

- Windows 10/11 64-bit
- Python 3.11 atau 3.12
- Node.js 18 ke atas (kami pakai versi LTS 20/24)
- RAM minimal 4 GB, mikrofon, dan speaker

### Cara cepat

Buka PowerShell di folder proyek:

```powershell
Set-ExecutionPolicy -Scope Process Bypass
.\setup.ps1
.\run.bat
```

Setelah itu buka:

- Aplikasi: http://localhost:3000
- Cek mikrofon: http://localhost:3000/test-mic
- Dokumentasi API (Swagger): http://localhost:8000/docs

### Manual

Backend:

```bash
cd backend
python -m venv venv
.\venv\Scripts\activate
pip install -r requirements.txt
cp .env.example .env
uvicorn main:app --host 0.0.0.0 --port 8000 --reload
```

Frontend (di terminal lain):

```bash
cd frontend
npm install
cp .env.example .env.local
npm run dev
```

## API

Dokumentasi lengkap bisa dilihat di `http://localhost:8000/docs`. Tiga endpoint utama:

### `POST /api/transcribe`

Mengirim rekaman suara (WAV/WebM) sebagai `multipart/form-data` dengan field `file`.

```json
{
  "text": "apple",
  "language": "en",
  "duration": 1.25
}
```

### `POST /api/score`

Request:

```json
{
  "target_word": "apple",
  "spoken_text": "apel"
}
```

Response:

```json
{
  "score": 78.5,
  "stars": 2,
  "feedback": "Great try! Clear pronunciation.",
  "is_pass": true,
  "details": {
    "levenshtein": 80.0,
    "jaro_winkler": 88.0,
    "metaphone_match": true,
    "soundex_match": true
  }
}
```

### `POST /api/tts`

Request `{"text": "Apple", "voice": "en-US-AnaNeural"}`, response berupa stream audio MP3/WAV.

## Hasil uji

Uji unit pada modul penilaian:

| Kasus       | Input                  | Skor              | Status |
| ----------- | ---------------------- | ----------------- | ------ |
| Sama persis | `Apple` vs `Apple`     | 100.0 (5 bintang) | lulus  |
| Logat lokal | `apel` vs `Apple`      | 78.5 (2 bintang)  | lulus  |
| Mirip bunyi | `elefan` vs `Elephant` | 72.0 (2 bintang)  | lulus  |
| Beda total  | `watermelon` vs `Cat`  | 21.0 (0 bintang)  | lulus  |

Di laptop Intel i5 gen 8 atau AMD Ryzen 3 tanpa GPU, transkripsi lokal butuh sekitar 600-800 ms per rekaman. Kami juga memakai halaman `/test-mic` untuk memastikan audio dari browser sampai ke backend tanpa rusak.

## Rencana pengembangan

1. **Bahasa Arab.** Menambah kosakata dasar bahasa Arab beserta panduan makhraj huruf, sesuai kurikulum EGIS.
2. **Peredam bising dan VAD.** Menyaring gema dan suara ramai kelas langsung di browser lewat Web Audio API.
3. **Dasbor guru.** Rekap bintang per siswa dan daftar kata yang paling sering salah diucapkan.

## Tim

Universitas Pignatelli Triputra Surakarta

| Nama               |    NIM    | Peran                          |
| ------------------ | :-------: | ------------------------------ |
| M Ernest Javier    | 243016022 | AI engineering, backend        |
| Bening Radiktya    | 243016024 | UI/UX, persiapan dataset suara |
| Armandhito Surya N | 243016020 | Integrasi sistem dan kurikulum |

## Lisensi

MIT. © 2026 Tim BiCARA, Universitas Pignatelli Triputra Surakarta.

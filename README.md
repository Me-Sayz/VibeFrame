# VibeFrame

Studio motion graphics di browser. Pilih tema atau tulis idemu, lalu VibeFrame menyusun animasi Canvas yang langsung diputar, dan bisa diekspor menjadi video MP4 atau MOV. Ada juga studio **vector** untuk membuat gambar SVG dan mengubah warnanya per bagian.

Dibangun dengan Next.js, TypeScript, dan Google Gemini.

## Fitur

**Animasi**
- Pilih tema, template, gaya visual, palet warna, dan jumlah scene. Template punya arahan seni sendiri yang ikut dikirim ke AI.
- **Buat Animasi (AI)**: animasi dibuat dari deskripsi teks, bisa ikut melihat gambar referensi.
- **Perbaiki dengan AI**: kode animasi yang error diperbaiki otomatis.
- **Cari ide**: saran konsep video dari AI.
- **Loop mulus**: cek dan bantu membuat animasi yang berulang tanpa patahan.
- **Assets**: tambah gambar sebagai layer atau sebagai referensi saja, termasuk hapus latar.
- Ekspor video MP4 atau MOV (resolusi, frame rate, dan detik cover bisa diatur), dibuat di browser dengan [Mediabunny](https://mediabunny.dev).
- Riwayat proyek yang dikelompokkan, tersimpan di browser.

**Vector** (`/vector`)
- Buat gambar SVG dari deskripsi, dengan pilihan tingkat detail dan jumlah warna utama.
- Pilih bagian langsung dari pratinjau, ubah warnanya (bisa sekaligus bentuk lain yang warnanya sama), lengkap dengan undo/redo.
- Latar pratinjau dan latar unduhan: transparan, hijau, atau warna pilihan.

**Microstock**
- Membuat judul, deskripsi, dan keyword untuk diunggah ke situs microstock.

## Teknologi
- Next.js 15 (App Router), React 19, TypeScript, Tailwind CSS
- Google Gemini lewat route API di server (beberapa API key dan model cadangan, dengan pembatas permintaan)
- Mediabunny untuk menyusun video di browser

## Menjalankan di laptop

```bash
npm install
npm run dev
```

Buat file `.env.local`:

| Variabel | Isi |
|---|---|
| `GEMINI_API_KEY` atau `GEMINI_API_KEYS` | Satu API key, atau beberapa dipisah koma |
| `GEMINI_MODELS`, `GEMINI_LITE_MODELS` | Opsional: daftar model yang dipakai |
| `LICENSE_SECRET` | Rahasia untuk memeriksa kode lisensi fitur AI |
| `LICENSE_BLOCKLIST` | Opsional: kode lisensi yang dicabut |

Kode lisensi dibuat dengan `scripts/make-license.ts`.

Buka http://localhost:3000.

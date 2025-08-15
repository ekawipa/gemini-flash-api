<p align="center">
<img src="https://placehold.co/1200x300/1a1a1a/ffffff?text=Gemini+Flash+API&font=raleway" alt="Gemini Flash API Banner">
</p>

<h1 align="center">Gemini Flash API Server</h1>

<p align="center">
Sebuah server Express.js yang menyediakan REST API untuk berinteraksi dengan model AI Google Gemini. API ini mampu menangani input berupa teks, gambar, audio, dan dokumen untuk menghasilkan konten secara dinamis.
</p>

<p align="center">
<img src="https://img.shields.io/badge/Node.js-18.x-green.svg" alt="Node.js version">
<img src="https://img.shields.io/badge/Express.js-4.x-blue.svg" alt="Express.js version">
<img src="https://img.shields.io/badge/License-MIT-yellow.svg" alt="License MIT">
</p>
🚀 Fitur Utama

    📝 Generate dari Teks: Dapatkan respons berbasis teks dari sebuah prompt.

    🖼️ Generate dari Gambar: Analisis dan deskripsikan konten dari sebuah gambar.

    🔊 Generate dari Audio: Transkripsikan atau analisis file audio.

    📄 Generate dari Dokumen: Ringkas atau analisis konten dari sebuah dokumen.

    ⚡ Cepat & Ringan: Dibangun di atas Express.js untuk performa optimal.

    📁 Penanganan File: Menggunakan multer untuk mengelola unggahan file dengan mudah.

🛠️ Prasyarat

Sebelum memulai, pastikan Anda telah menginstal perangkat lunak berikut:

    Node.js (disarankan v18.x atau lebih tinggi)

    npm atau yarn

    Google Gemini API Key: Anda bisa mendapatkannya dari Google AI Studio.

⚙️ Instalasi & Konfigurasi

Ikuti langkah-langkah berikut untuk menjalankan server secara lokal:

    Clone repositori ini:

    git clone https://github.com/ekawipa/gemini-flash-api.git

    Masuk ke direktori proyek:

    cd gemini-flash-api

    Install semua dependensi:

    npm install

    Buat file .env di direktori utama proyek dan tambahkan API key Anda:

    GEMINI_API_KEY=MASUKKAN_API_KEY_ANDA_DI_SINI

    Jalankan server:

    npm start

Server akan berjalan di http://localhost:3000.
📚 Dokumentasi API

Berikut adalah detail untuk setiap endpoint yang tersedia.
1. Generate dari Teks

    Endpoint: /generate-text

    Metode: POST

    Headers: Content-Type: application/json

    Body:

    {
      "prompt": "Tulis sebuah cerita pendek tentang robot yang menemukan musik."
    }

    Contoh cURL:

    curl -X POST http://localhost:3000/generate-text \
    -H "Content-Type: application/json" \
    -d '{"prompt": "Tulis sebuah cerita pendek tentang robot yang menemukan musik."}'

2. Generate dari Gambar

    Endpoint: /generate-from-image

    Metode: POST

    Headers: Content-Type: multipart/form-data

    Body:

        image: File gambar (misal: image.jpg)

        prompt (opsional): Teks prompt (misal: "Deskripsikan gambar ini")

    Contoh cURL:

    curl -X POST http://localhost:3000/generate-from-image \
    -F "image=@/path/to/your/image.jpg" \
    -F "prompt=Apa yang ada di dalam gambar ini?"

3. Generate dari Audio

    Endpoint: /generate-from-audio

    Metode: POST

    Headers: Content-Type: multipart/form-data

    Body:

        audio: File audio (misal: audio.mp3)

    Contoh cURL:

    curl -X POST http://localhost:3000/generate-from-audio \
    -F "audio=@/path/to/your/audio.mp3"

4. Generate dari Dokumen

    Endpoint: /generate-from-document

    Metode: POST

    Headers: Content-Type: multipart/form-data

    Body:

        document: File dokumen (misal: laporan.pdf)

    Contoh cURL:

    curl -X POST http://localhost:3000/generate-from-document \
    -F "document=@/path/to/your/document.pdf"

📄 Lisensi

Proyek ini dilisensikan di bawah Lisensi MIT. Lihat file LICENSE untuk detail lebih lanjut.

<p align="center">
Dibuat dengan ❤️ dan penuh sayang oleh <a href="https://github.com/ekawipa">Eka W. Prasetya</a>
</p>

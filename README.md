# Ryo Yamada AI Chat (Bahasa Indonesia)

Web chat ringan tanpa framework dan tanpa library eksternal. Tampilan dibuat dengan HTML, CSS, dan JavaScript biasa. Endpoint AI berjalan sebagai Vercel Serverless Function sehingga API key tidak dikirim ke browser.

## Isi folder

- `index.html` — tampilan chat responsif.
- `api/chat.js` — backend yang menghubungkan chat ke OpenRouter.
- `vercel.json` — konfigurasi function Vercel.

## Cara memasang

1. Buat akun di OpenRouter dan buat API key di halaman Keys: https://openrouter.ai/keys
2. Masukkan file/folder proyek ini ke repository GitHub.
3. Import repository tersebut ke Vercel, lalu deploy.
4. Di Vercel buka **Project Settings → Environment Variables**, tambahkan:
   - `OPENROUTER_API_KEY` = API key dari OpenRouter
   - `OPENROUTER_MODEL` = `google/gemma-4-26b-a4b-it:free` (opsional; ini nilai bawaan)
   - `SITE_URL` = alamat website kamu, misalnya `https://namasitus.vercel.app` (opsional)
5. Redeploy project setelah Environment Variables disimpan.

## Mengganti model

Model bawaan adalah `google/gemma-4-26b-a4b-it:free`. Untuk mencoba model kecil LFM3-1.7B, ubah `OPENROUTER_MODEL` menjadi:

`liquid/lfm-3-1.7b:free`

Model gratis dapat memiliki batas pemakaian, antrean, atau perubahan ketersediaan dari penyedia. Periksa halaman model OpenRouter untuk status dan batas terbaru.

## Catatan keamanan dan biaya

- Jangan pernah menaruh `OPENROUTER_API_KEY` di `index.html`, JavaScript browser, atau repository publik.
- Endpoint ini membatasi isi pesan, jumlah riwayat yang dikirim, dan panjang jawaban agar penggunaan lebih hemat.
- Model gratis tetap dapat menerapkan rate limit. Jika trafik web ramai, gunakan model berbayar atau tambahkan autentikasi/rate limiting di backend.
- Riwayat percakapan disimpan di `localStorage` browser pengunjung. Tombol ↻ menghapus riwayat di browser tersebut.
- Ini fan-made roleplay, bukan produk resmi pemegang hak karakter.

## Jika website sudah ada

Kamu bisa menjadikan folder ini sebagai project Vercel terpisah di subdomain/subpath, atau memindahkan `api/chat.js` ke project Vercel yang sudah ada dan mengintegrasikan markup serta CSS dari `index.html` ke halaman websitemu. Pastikan route `/api/chat` tetap tersedia.

---
layout: latihan_web
title: "JS Action: Tombol Alert"
sub_kategori: html
difficulty: Easy
workspace_type: web
language: html
level: "02"

# --- VIRTUAL FILESYSTEM ---
files:
  - name: "index.html"
    content: |
      <!DOCTYPE html>
      <html>
      <head>
          <title>Launch Control</title>
      </head>
      <body>
          <div class="panel">
              <h1>🚀 MISSILE CONTROL</h1>
              <p>Status: READY TO FIRE</p>

              <button>TEMBAK ROKET</button>
          </div>
      </body>
      </html>

  - name: "style.css"
    content: |
      body {
          background-color: #1a1a1a;
          color: white;
          font-family: sans-serif;
          display: flex;
          justify-content: center;
          align-items: center;
          height: 100vh;
      }
      .panel {
          background: #333;
          padding: 30px;
          border-radius: 10px;
          text-align: center;
          border: 2px solid #555;
      }
      button {
          padding: 15px 30px;
          font-size: 16px;
          font-weight: bold;
          cursor: pointer;
          border: none;
          border-radius: 5px;

          /* TUGAS 2: Ubah warna background tombol menjadi merah (red) */
          background-color: gray;
          color: white;
      }
      button:hover { opacity: 0.8; }

  - name: "script.js"
    content: |
      // TUGAS 3: Buat event listener agar tombol berfungsi

      // Langkah A: Pilih tombol berdasarkan ID 'tombol-api'
      const tombol = document.getElementById('tombol-api');

      // Langkah B: Tambahkan event onclick
      if (tombol) {
          tombol.onclick = function() {
              // Langkah C: Panggil fungsi alert dengan pesan "ROKET DILUNCURKAN!"

              // Ketik kodemu di bawah ini:

          };
      }

checklist:
  - "HTML: Beri id='tombol-api' ke button"
  - "CSS: Ubah warna tombol jadi merah"
  - "JS: Panggil alert('ROKET DILUNCURKAN!')"

validation_code: |
  let r = [false, false, false];

  const html = files.find(f => f.name === 'index.html').content;
  const css = files.find(f => f.name === 'style.css').content;
  const js = files.find(f => f.name === 'script.js').content;

  // 1. Cek HTML ID
  if (html.includes('id="tombol-api"') || html.includes("id='tombol-api'")) r[0] = true;

  // 2. Cek CSS Warna
  if (css.includes('background-color: red') || css.includes('#ff0000')) r[1] = true;

  // 3. Cek JS Logic
  // Harus ada 'alert' DAN pesan 'ROKET DILUNCURKAN!'
  if (js.includes('alert') && js.includes('ROKET DILUNCURKAN!')) r[2] = true;

  return r;
---

Sistem peluncuran roket macet! Kita perlu menghubungkan tombol merah ke sistem komputer.

1.  **HTML**: Berikan identitas `id="tombol-api"` pada elemen `<button>`.
2.  **CSS**: Ubah warna tombol agar terlihat berbahaya (Ganti `gray` menjadi `red`).
3.  **JS**: Lengkapi kode di dalam fungsi `onclick`. Ketik `alert("ROKET DILUNCURKAN!");`.

Setelah selesai, klik tombol **▶ RUN PREVIEW**, lalu coba klik tombol merah di layar kanan. Jika benar, notifikasi akan muncul!

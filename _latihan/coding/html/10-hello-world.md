---
layout: latihan_web
title: "Web Repair: Broken Login"
sub_kategori: html
difficulty: Easy
workspace_type: web
language: html
level: "01"

# --- VIRTUAL FILESYSTEM ---
single_file: false
files:
  - name: "index.html"
    content: |
      <!DOCTYPE html>
      <html>
      <head>
          <title>Secure Login</title>
          <link rel="stylesheet" href="style.css" type="text/css" media="all" />

      </head>
      <body>
          <div class="login-box">
              <h2>ADMIN PANEL</h2>
              <input type="text" placeholder="Username" id="user-input">
              <input type="password" placeholder="Password">

              <button>LOGIN</button>

              <p id="message"></p>
          </div>
          </body>
      </html>

  - name: "style.css"
    content: |
      body {
          background-color: #f0f0f0;
          font-family: monospace;
          display: flex;
          justify-content: center;
          align-items: center;
          height: 100vh;
      }
      .login-box {
          background: white;
          padding: 20px;
          border: 1px solid green;
          text-align: center;
      }
      input { display: block; margin: 10px auto; padding: 5px; }

  - name: "script.js"
    content: |
      // Logic Login Sederhana
      // TUGAS 3: Pastikan ID tombol sesuai dengan di HTML

      document.getElementById('btn-login').onclick = function() {
          let user = document.getElementById('user-input').value;

          if(user === "admin") {
              document.getElementById('message').innerText = "ACCESS GRANTED";
              document.getElementById('message').style.color = "green";
          } else {
              document.getElementById('message').innerText = "ACCESS DENIED";
          }
      };

checklist:
  - "HTML: Beri id='btn-login' pada tombol"
  - "CSS: Ubah border .login-box jadi abu abu"
  - "JS: Tombol berfungsi (Tidak error null)"

validation_code: |
  let r = [false, false, false];

  // Akses konten file dari virtualFiles
  const html = files.find(f => f.name === 'index.html').content;
  const css = files.find(f => f.name === 'style.css').content;

  // 1. Cek HTML ID
  if (html.includes('id="btn-login"') || html.includes("id='btn-login'")) r[0] = true;

  // 2. Cek CSS Border
  if (css.includes('border:') && (css.includes('#EAEAEA'))) r[1] = true;

  // 3. Cek JS (Logic Button)
  // Kita cek apakah user TIDAK mengubah ID di JS (biarkan tetap btn-login)
  // Dan HTML sudah benar (Task 1 selesai)
  const js = files.find(f => f.name === 'script.js').content;
  if (r[0] === true && js.includes("getElementById('btn-login')")) r[2] = true;

  return r;
---

Halaman login ini rusak! Developer sebelumnya lupa memberikan ID pada tombol dan stylenya kurang "mengancam".

1. Buka `index.html`, tambahkan `id="btn-login"` pada tag `<button>`.
2. Buka `style.css`, ubah warna border menjadi `red`.
3. Cek `script.js` untuk memahami logikanya, lalu coba jalankan.

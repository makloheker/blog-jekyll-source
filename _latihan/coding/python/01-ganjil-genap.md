---
layout: latihan_coding
title: "Python: Module Import"
sub_kategori: python
difficulty: Medium
workspace_type: code
language: python
level: "02"

# --- VIRTUAL FILESYSTEM ---
single_file: false
files:
  - name: "main.py"
    content: |
      import hacking_tools

      print("--- STARTING ATTACK ---")

      # Password target
      target = "1234"

      # Panggil fungsi dari file sebelah
      hasil = hacking_tools.crack_password(target)

      if hasil:
          print("PASSWORD FOUND:", hasil)
      else:
          print("FAILED")

  - name: "hacking_tools.py"
    content: |
      def crack_password(real_pass):
          # TUGAS: Buat loop dari 0000 sampai 9999
          # Jika angka sama dengan real_pass, return angka tersebut

          # Kode saat ini masih salah
          return None

checklist:
  - "Edit hacking_tools.py: Implementasi Loop"
  - "Output berhasil menemukan '1234'"

validation_code: |
  let r = [false, false];

  const tools = files.find(f => f.name === 'hacking_tools.py').content;

  // 1. Cek Kode: Harus ada for loop atau while
  if (tools.includes('for ') || tools.includes('while ')) r[0] = true;

  // 2. Cek Output: Harus berhasil print PASSWORD FOUND: 1234
  if (data.includes('PASSWORD FOUND: 1234')) r[1] = true;

  return r;
---

File `main.py` memanggil fungsi `crack_password` yang ada di `hacking_tools.py`.
Sayangnya, fungsi tersebut belum selesai.
Buka `hacking_tools.py` dan buat logika untuk menebak password (looping/mencocokkan).

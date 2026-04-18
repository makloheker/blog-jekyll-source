---
layout: latihan_coding
title: "Python: Import Modules"
sub_kategori: python
difficulty: Medium
workspace_type: code
language: python

# --- VIRTUAL FILESYSTEM ---
files:
  - name: "main.py"
    content: |
      # Import fungsi sapa dari module.py
      import module

      # Panggil fungsi sapa
      module.sapa("Hacker")

  - name: "module.py"
    content: |
      def sapa(nama):
          print("Halo...", nama) # Ubah ini agar lebih sopan

checklist:
  - "File module.py: print format 'Selamat Pagi, [nama]'"
  - "File main.py: panggil module.sapa"

validation_code: |
  let r = [false, false];

  // files[0] = main.py, files[1] = module.py
  // Kita bisa akses kode file lain lewat parameter 'files'

  const mainCode = files.find(f => f.name === 'main.py').content;
  const moduleCode = files.find(f => f.name === 'module.py').content;

  // Cek output data
  if (data.includes('Selamat Pagi, Hacker')) r[0] = true;

  // Cek apakah main.py melakukan import
  if (mainCode.includes('import module') && mainCode.includes('module.sapa')) r[1] = true;

  return r;
---

Perbaiki fungsi `sapa` di dalam file `module.py` agar outputnya menjadi **Selamat Pagi, Hacker**.
Gunakan sidebar kiri untuk berpindah file.

---
layout: latihan_coding
title: "Misi Code: Modular Python"
sub_kategori: python
workspace_type: code # <--- MODE CODE
language: python
difficulty: Medium

files:
  - name: "main.py"
    content: |
      import tools
      print("Menghitung...")
      hasil = tools.tambah(10, 5)
      print("Hasil:", hasil)

  - name: "tools.py"
    content: |
      def tambah(a, b):
          return 0 # Masih salah, perbaiki ini

checklist:
  - "Perbaiki fungsi tambah di tools.py"
  - "Pastikan output 'Hasil: 15'"

validation_code: |
  let r = [false, false];
  const tools = files.find(f => f.name === 'tools.py').content;
  if (tools.includes('return a + b')) r[0] = true;
  if (data.includes('Hasil: 15')) r[1] = true;
  return r;
---

Perbaiki logika matematika di file `tools.py` agar `main.py` berjalan benar.

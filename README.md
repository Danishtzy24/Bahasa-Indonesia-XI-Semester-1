# Pendidikan Agama Islam — Kelas XI · Semester 1

Website materi Pendidikan Agama Islam untuk kelas XI dengan tampilan baru: setiap bab punya peta bab (alur + istilah kunci), materi lengkap dengan peta konsep dan contoh sehari-hari, serta latihan berpembahasan.

## Isi
- 10 bab, 51 topik, 60 soal (pilihan ganda + PGK).
- Latihan campuran: 10 soal acak, satu dari setiap bab.
- Jawaban latihan dan nilai tersimpan otomatis di perangkat (localStorage).
- Pencarian topik/istilah (Ctrl+K), tema terang/gelap, ukuran teks kecil/sedang/besar.

## Struktur halaman
- `#/` — beranda: daftar 10 bab + alat belajar.
- `#/bab/N` — peta bab: inti tiap topik + istilah kunci.
- `#/bab/N/materi[/id-topik]` — materi lengkap per topik, daftar isi di kiri (desktop) atau lembar bawah (ponsel).
- `#/bab/N/latihan` — latihan bab.
- `#/latihan` — latihan campuran.

## Menjalankan
```
npm install
npm run dev      # http://localhost:5173
npm run build    # hasil di dist/
```

## Catatan soal
- Soal dan pilihan diacak setiap percobaan baru.
- Soal PGK (pilih semua jawaban yang benar) diperiksa setelah tombol "Periksa jawaban" ditekan.
- Pesan konfirmasi memakai dialog bawaan browser.

Materi mengikuti buku teks PAI XI (Kementerian Agama RI). by Danishtzy24

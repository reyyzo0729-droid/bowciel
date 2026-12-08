KADO DIGITAL - CARA MENJALANKAN

1. Ekstrak folder/ZIP ini.
2. Buka file index.html di browser (Chrome, Edge, Firefox, dan lainnya).
3. Masukkan PIN demo: 1430

CARA MENGGANTI PIN
1. Buka index.html menggunakan VS Code atau editor teks.
2. Cari baris: const SECRET_PIN = '1430';
3. Ganti 1430 dengan PIN rahasia 4 angka pilihan kalian.

CARA MENGGANTI PESAN
- Teks pada layar pesan ada di bagian HTML dengan komentar:
  LAYAR 3: PESAN DAN PUJIAN
- Pantun dan pesan akhir ada di bagian:
  LAYAR 4: LOVE LETTER
- Ubah kalimat di antara tag HTML sesuai cerita kalian.

CATATAN
- Website dibuat dalam satu file HTML agar mudah diedit dan dibagikan.
- Tailwind CSS dan font menggunakan CDN, jadi koneksi internet dibutuhkan saat membuka website.
- PIN ini adalah bagian dari kejutan, bukan proteksi keamanan sungguhan. PIN dapat dilihat oleh orang yang memeriksa source code.

EFEK TEKS OTOMATIS (TYPEWRITER)
- Setelah PIN benar, judul, pesan, dan lima pujian akan muncul seperti sedang diketik.
- Setelah tombol "Masih ada satu lagi..." ditekan, judul I Love You dan pantun juga diketik otomatis.
- Saat tombol "Buka pesan kecilku" ditekan, surat pribadi muncul huruf demi huruf.
- Kecepatan animasi dapat diubah di index.html pada pemanggilan typeSequence(...), nilai angka terakhir adalah jeda per karakter dalam milidetik.

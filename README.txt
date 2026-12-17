BekalMate — Tahap 1.1: Detail Resep & Pilihan Porsi

CARA MENCOBA
1. Ekstrak ZIP.
2. Buka index.html di Chrome atau Edge.
3. Login demo: demo@bekalmate.test / bekal123.
4. Buka Inspirasi Bekal, pilih salah satu dari 10 resep pertama.
5. Ubah porsi dengan tombol minus/plus (2–4 porsi anak) dan lihat takaran bahan menyesuaikan.

PEMBARUAN
- 10 resep pertama kini memiliki takaran bahan awal untuk 2 porsi anak, langkah lebih rinci, dan pilihan porsi 2–4.
- Foto 1–10 disertakan.
- Menu 11–50 masih berupa daftar ide/demo dengan bahan dan langkah awal; takaran resepnya belum final dan perlu dilengkapi serta diuji sebelum digunakan sebagai panduan memasak.
- Planner, favorit, pencarian, dan shopping list tetap tersedia.

PENTING — DEMO ONLY · INSECURE
Data disimpan di localStorage pada browser/perangkat ini. Belum ada Supabase,
login pembeli, verifikasi Lynk.id, dashboard admin, sinkronisasi, atau keamanan
server. Jangan gunakan data pribadi dan jangan jual sebagai aplikasi siap produksi.

Catatan memasak: takaran adalah titik awal untuk porsi anak. Periksa kematangan
protein, sesuaikan ukuran potongan dan bumbu dengan usia/kebutuhan anak, serta
jaga makanan mudah rusak tetap dingin sampai waktu makan.

PEMBARUAN CETAK MENU A4
- Di halaman Planner tersedia tombol Cetak Menu Mingguan A4.
- Tombol Buat & Cetak Menu 30 Hari membuat rotasi 30 hari dari menu yang tersedia. Menu yang sudah dipilih di planner digunakan lebih dahulu, lalu dilanjutkan dengan resep lain.
- Hasil cetak hanya menampilkan nama menu dan foto makanan, sesuai rancangan. Gunakan dialog cetak browser untuk memilih Simpan sebagai PDF atau printer.
- Untuk menu mingguan yang belum dipilih, kotaknya akan menampilkan keterangan Belum ada menu.

PEMBARUAN TAHAP 1.5 — RESEP 11–20
- Resep nomor 11–20 kini memiliki takaran awal untuk 2 porsi anak, langkah memasak lebih rinci, waktu persiapan/memasak, tips bekal, dan catatan alergi.
- Pilihan porsi 2–4 tetap menghitung takaran secara proporsional.
- Resep 21–50 masih perlu dilengkapi. Takaran ini merupakan resep rumahan awal dan perlu diuji di dapur sebelum dipublikasikan sebagai panduan final.


TAHAP 1.6 - PEMBARUAN RESEP 21-30
Resep 21-30 kini memiliki takaran bahan, langkah rinci, waktu persiapan/memasak, tips bekal, dan catatan alergi. Takaran dasar untuk 2 porsi anak; kontrol porsi 2-4 menggandakan/mengurangi secara proporsional. Foto khusus resep 21-30 belum disertakan dan dapat ditambahkan oleh admin pada tahap pengelolaan katalog. Resep perlu diuji di dapur sebelum dipublikasikan sebagai panduan final.

Pembaruan Tahap 1.7: resep 31–40 kini memiliki takaran dasar 2 porsi, langkah rinci, waktu persiapan/memasak, tips bekal, dan catatan alergen. Takaran perlu ditinjau dan diuji sebelum publikasi.


TAHAP 1.11 - LOGIN SUPABASE (PENGUJIAN)
- Login demo lokal telah diganti dengan Supabase Auth email/password.
- File supabase-config.js berisi Project URL dan Publishable Key publik.
- Jangan pernah menaruh secret key atau service_role key di file frontend.
- Akun Admin/Peserta membaca role dari public.profiles.
- Katalog 50 resep, planner, favorit, riwayat, checklist, dan daftar belanja masih berjalan dari app.js/localStorage pada tahap ini. Belum disinkronkan ke cloud.
- Uji aplikasi melalui server lokal/hosting (misalnya Live Server), bukan dengan mengirim kredensial ke siapa pun.
- Pastikan akun yang digunakan sudah terdaftar di Authentication > Users dan mempunyai baris profil di public.profiles.
- Jika profil tidak ditemukan, periksa trigger on_auth_user_created dan tabel profiles di Supabase.
- Ini tahap integrasi login saja; halaman admin CRUD resep belum dibuat.


PEMBARUAN v1.14 - 50 FOTO RESEP
- Foto resep 1-10 dipertahankan.
- Foto resep 11-50 ditambahkan ke folder assets dan sudah dihubungkan berdasarkan ID resep.
- Gambar resep 16 menggunakan foto Bola Kentang Ayam yang telah diperbaiki.
- Buka index.html seperti biasa; tidak perlu mengunggah gambar satu per satu ke Supabase.

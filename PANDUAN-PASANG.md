# Panduan memasang Jejak Matematika

Tujuannya: murid membuka satu alamat web, dan nilainya masuk otomatis ke Google Sheets Bapak.
Seluruh permainan (24 misi dan ujian akhir) ada di **satu berkas**: `index.html`. Di sampingnya ada satu folder `suara` berisi rekaman suara pembaca. Penerima nilainya juga satu berkas: `Kode.gs`. Semuanya dipasang satu kali.

Kerjakan di laptop. Ada tiga bagian: Google Sheets, isi alamat, lalu GitHub Pages.

**Sudah pernah memasang versi sebelumnya?** Langsung ke bagian [Mengganti versi lama](#mengganti-versi-lama). Nilai di Sheets dan kemajuan murid tidak hilang.

## Bagian 1. Google Sheets penerima nilai

1. Buka https://script.google.com lalu pilih **Proyek baru**.
2. Hapus isi yang ada, tempel seluruh isi berkas `Kode.gs`, lalu simpan.
3. Di pilihan fungsi, pilih `setupAppEnvironment`, lalu klik **Jalankan**. Izinkan akses saat diminta.
4. Buka **Log eksekusi**. Di sana ada alamat Google Sheets bernama "Nilai Jejak Matematika".
5. Klik **Terapkan > Penerapan baru > Aplikasi web**:
   - Jalankan sebagai: **Saya**
   - Yang memiliki akses: **Siapa saja**
6. Klik **Terapkan**, lalu salin alamat yang berakhiran `/exec`.
7. Coba buka alamat itu di browser. Jika muncul tulisan "siap menerima laporan", bagian ini berhasil.

Aman bila langkah 3 dijalankan lagi: Sheets dan nilai yang sudah ada tidak ditimpa.

## Bagian 2. Isi alamat di game

1. Ekstrak `jejak-matematika.zip`. Hasilnya folder `jejak-matematika` yang langsung berisi `index.html` dan folder `suara`. Jangan pisahkan keduanya.
2. Klik kanan `index.html`, pilih **Buka dengan > Notepad**. Berkasnya besar, jadi tunggu beberapa detik.
3. Di bagian paling atas ada baris `GAS_URL`. Ganti alamat contoh di antara tanda kutip dengan alamat `/exec` tadi. Jangan ubah yang lain.
4. Simpan dengan Ctrl+S, lalu tutup.

## Bagian 3. GitHub Pages

1. Pasang Git dari https://git-scm.com dan buat akun di https://github.com.
2. Di GitHub, buat repository baru bernama `jejak-matematika`, pilih **Public**, dan jangan centang README.
3. Buka folder `jejak-matematika` hasil ekstrak di File Explorer. Klik kolom alamat, ketik `powershell`, tekan Enter.
4. Ketik `dir`. **Harus terlihat `index.html` dan `suara`.** Bila tidak, folder yang dibuka salah. Jangan lanjut dulu.
5. Bila baru pertama memakai Git di laptop ini, isi nama dan email:

```
git config --global user.name "Nama Bapak"
git config --global user.email "email-akun-github"
git config --global http.postBuffer 157286400
```

   Baris terakhir membantu supaya kiriman yang besar tidak terputus.

6. Jalankan satu per satu. Ganti `USERNAME` dengan nama akun GitHub Bapak:

```
git init
git add .
git commit -m "Upload pertama"
git branch -M main
git remote add origin https://github.com/USERNAME/jejak-matematika.git
git push -u origin main
```

   Kiriman pertama besarnya sekitar 50 MB karena ada rekaman suara. Pakai Wi-Fi, dan tunggu sampai muncul tulisan `main -> main`.

7. Bila diminta password, yang dipakai adalah *Personal Access Token*, bukan password akun. Buat di https://github.com/settings/tokens (classic, centang **repo**). Saat ditempel, layar memang tidak menampilkan apa pun. Jangan kirim token itu ke siapa pun.
8. Di repository, buka **Settings > Pages**. Pilih **Deploy from a branch**, branch **main**, folder **/ (root)**, lalu **Save**.
9. Tunggu 1 sampai 2 menit. Alamatnya: `https://USERNAME.github.io/jejak-matematika/`

## Mencoba

Mainkan misi 1 sampai laporan ke Pa Lukman. Harus muncul "Laporan sudah sampai ke Pa Lukman", dan satu baris baru ada di Sheets.

## Isi Google Sheets

Untuk dibaca sehari-hari:

- **Rekap Kelas**: satu baris per murid, 24 kolom misi. Angkanya persen soal yang langsung benar, dengan warna merah sampai hijau. Di bawah setiap kelas ada rata-ratanya, dan di ujung kanan ada daftar misi yang perlu didampingi.
- **Rekap Soal**: satu baris per soal di setiap kelas, yang paling sulit di atas. Ada inti soalnya, berapa persen yang langsung benar, dan nama murid yang perlu dibantu. Lembar ini cocok dibuka sebelum mengajar, untuk memilih soal yang dibahas di papan tulis.

Kedua lembar ini ditulis ulang otomatis setiap ada laporan masuk, paling sering tiap 20 detik. Jangan menulis catatan di sana. Kalau isinya belum berubah, buka alamat `/exec` sekali di browser.

Catatan lengkap, hanya bertambah dan tidak pernah dihapus:

- **Hasil**: satu baris setiap kali murid mengirim laporan. Tiga kolom terakhir berisi versi soal, berapa kali pelajaran singkat dibuka, dan seragam yang dipilih.
- **Ujian Akhir**: terisi setelah murid menyelesaikan ujian 30 soal. Isinya nilai, hasil per materi dan per tingkat, serta misi yang perlu diulang.
- **Peta Kesiapan**: satu baris per murid per misi, dengan status Siap (85% ke atas benar di percobaan pertama), Hampir siap (55% sampai 84%), atau Perlu pendampingan. Batas 85% dan 55% ini usulan awal, bukan batas resmi TKA.
- **Latihan Cepat**: hasil latihan tujuh soal tanpa cerita.
- **Umpan Balik**: pendapat murid tentang cerita dan panjang misi, juga kelancaran permainan di perangkatnya.

Kelas yang ditulis 9a, 9 A, atau 9A dianggap satu kelas. Nama yang ejaannya berbeda dihitung sebagai murid yang berbeda, jadi minta murid menulis nama yang sama setiap kali.

## Mencoba dulu dengan 3 sampai 5 murid

Permainan ini belum pernah dicoba murid sungguhan. Sebelum dipakai satu kelas, coba dulu begini:

1. Pilih 3 sampai 5 murid yang kemampuannya berbeda. Sertakan satu yang HP-nya paling lama.
2. Minta mereka memainkan misi 1 dan misi 3 tanpa dijelaskan apa-apa. Bapak cukup melihat.
3. Catat tiga hal: di bagian mana mereka bingung mau ke mana, bagian cerita mana yang mereka lewati, dan soal mana yang membuat mereka berhenti lama.
4. Setelah selesai, tanyakan: “Bagian mana yang paling kamu ingat?”
5. Buka lembar **Umpan Balik** dan **Rekap Soal**, lalu bandingkan dengan catatan Bapak.

## Kemajuan murid

- Kemajuan tersimpan otomatis di HP atau laptop yang dipakai. Saat halaman dibuka lagi, nama murid muncul di bagian "Lanjutkan petualangan".
- Beberapa murid boleh memakai satu perangkat. Setiap nama dan kelas punya kemajuan sendiri.
- Untuk pindah perangkat: buka **Buku misi > Kode lanjut**, salin kodenya. Di perangkat baru, tulis nama dan kelas yang sama, pilih **Punya kode lanjut?**, lalu tempel. Kode yang dibuat sebelum misi baru ditambahkan tetap bisa dipakai.
- Simpanan ikut hilang bila data browser dihapus atau memakai mode penyamaran. Minta murid menyalin kode lanjut lebih dulu.
- Laporan yang belum terkirim karena internet putus disimpan di perangkat, lalu dikirim sendiri saat internet tersambung dan permainan dibuka lagi. Murid tidak perlu mengulang apa pun.
- Simpanan terikat pada alamat web. Bila alamat game berubah, murid melanjutkan dengan kode lanjut.

## Mengganti versi lama

Pakai cara ini kalau game versi sebelumnya sudah terpasang.

**Di Apps Script**

1. Buka proyek lama, hapus seluruh isi `Kode.gs`, tempel isi `Kode.gs` yang baru, lalu simpan.
2. Klik **Terapkan > Kelola penerapan > ikon pensil > Versi: Versi baru > Terapkan**. Alamat `/exec` tetap sama.
3. Pilih `setupAppEnvironment`, lalu klik **Jalankan** satu kali. Nilai lama tidak disentuh, dan lembar **Rekap Kelas** serta **Rekap Soal** langsung terisi dari nilai yang sudah ada.

**Di folder game**

1. Salin dulu alamat `/exec` yang lama. Letaknya di baris `GAS_URL` pada `index.html`, atau di `js/config.js` pada versi yang lebih lama.
2. Kalau masih ada folder `css` dan `js`, hapus keduanya. Folder itu tidak dipakai lagi.
3. Timpa `index.html` lama dengan yang baru, salin juga folder `suara` ke folder yang sama, lalu tempel alamat tadi di baris `GAS_URL` (lihat Bagian 2).
4. Buka PowerShell di folder itu, lalu jalankan satu per satu:

```
git config --global http.postBuffer 157286400
git add .
git commit -m "Versi baru: logo sekolah dan perbaikan"
git push
```

5. Tunggu 1 sampai 2 menit, buka alamat gamenya, lalu tekan Ctrl+Shift+R.

Pakai alamat web yang sama seperti sebelumnya, supaya kemajuan murid tetap terbaca.

## Yang perlu diketahui

- **Seragam**: sebelum masuk, murid memilih jas biru, biru toska, batik, Pramuka, atau hijau. Teman-temannya ikut memakai seragam yang sama. Seragam bisa diganti dari Buku misi. Di luar waktu sekolah, bajunya tetap baju bebas atau baju salat.
- **Angka soal berbeda**: setiap soal punya tiga versi. Versi yang didapat bergantung pada nama dan kelas, jadi dua murid yang duduk bersebelahan biasanya mendapat angka atau pertanyaan yang berbeda. Saat misi diulang, versinya berganti. Misi yang sudah dimulai sebelum versi ini tetap memakai soal lamanya.
- **Pelajaran singkat**: empat kartu untuk setiap materi, dibawakan guru di misi itu. Muncul setelah dua kali salah atau setelah kedua petunjuk habis, dan selalu bisa dibuka dari **Buku misi > Belajar tanpa cerita**.
- **Latihan cepat**: tujuh soal misi itu tanpa cerita, dengan versi yang lain. Terbuka setelah misinya selesai. Cocok untuk remedial.
- **Suara pembaca**: tombol **Bacakan** ada di percakapan, soal, hasil jawaban, dan kartu pelajaran. Suaranya rekaman bawaan permainan, jadi terdengar di semua HP selama ada internet, tanpa memasang apa pun. Kecepatannya, dan pilihan membacakan otomatis, ada di **Buku misi > Suara pembaca dan tampilan**. Ayat dan doa berbahasa Arab sengaja tidak dibacakan mesin. Ujian akhir juga sengaja tanpa suara pembaca, supaya suasananya seperti TKA.
- **Tampilan ringan**: kalau HP tersendat, permainan menurunkan ketajaman gambar sesuai kemampuan HP, lalu mengurangi bayangan dan rumput. Pilihan yang cocok diingat untuk permainan berikutnya. Bisa juga dipilih dari **Buku misi > Suara pembaca dan tampilan**.
- Di HP, permainan selalu tampil mendatar. Bila HP mengunci layar tegak, gambarnya ikut diputar, jadi HP tinggal dimiringkan ke kiri.
- Untuk memeriksa, isi nama yang diawali Pa atau Bu, misalnya "Pa Lukman". Semua misi langsung bisa dibuka dari Buku misi. Murid membuka misi berikutnya setelah menyelesaikan misi sebelumnya.
- Dengan nama yang diawali Pa atau Bu, Buku misi juga memuat **Khusus guru: lompat ke bagian cerita**. Tekan misalnya **Malam hari**, **Pawai obor**, atau **Naik perahu** untuk langsung melihat bagian itu. Bagian ini tidak muncul untuk murid.
- Setiap kali semua misi dalam satu materi selesai (misi 6, 13, 20, dan 24), murid melihat rangkuman bintang dan materi yang perlu diulang. Kebaikan kepada teman tercatat di Buku misi, dan jumlahnya ikut terkirim di kolom adab.
- **Ujian akhir** (misi 25) terbuka setelah misi 24 selesai: 30 soal baru, 75 menit, tanpa petunjuk. Murid boleh berpindah soal dan menandai yang ragu. Waktu berhenti saat permainan ditutup, dan sisanya tersimpan. Jumlah soal, lama waktu, dan batas kesiapannya adalah usulan, bukan ketentuan resmi TKA.
- **Jelajah alam** di Buku misi membawa murid ke danau, bukit bunga, hutan pinus, curug, pantai, atau kaki gunung kapan saja. Ada 12 temuan untuk Jurnal Alam.
- Setelah sebuah misi selesai, Buku misi memuat **Pilih suasana** (Pagi, Siang, Sore, Malam) untuk jalan-jalan bebas.
- Repository Public bisa dilihat siapa saja, termasuk nama guru di dalam game. Nilai murid tidak ada di sana.
- Alamat `/exec` hanya menerima laporan dan tidak bisa dipakai membaca nilai. Kiriman yang bertubi-tubi dan terlalu panjang ditolak, dan laporan yang sama hanya dicatat sekali. Namun orang yang tahu alamatnya tetap bisa mengirim laporan palsu, jadi pakai nilainya untuk latihan, bukan rapor.
- Jangan bagikan Google Sheets atau proyek Apps Script kepada murid.

## Bila bermasalah

| Yang terlihat | Penyebab | Perbaikan |
|---|---|---|
| Halaman 404 | Folder yang dikirim salah | Pastikan `index.html` terlihat langsung di halaman depan repository |
| Layar kosong setelah mengisi alamat | Tanda kutip di baris `GAS_URL` ikut terhapus | Ambil lagi `index.html` dari ZIP, isi ulang alamatnya |
| Murid diminta menyalin laporan | `GAS_URL` di `index.html` belum diisi | Isi alamat `/exec`, lalu kirim ulang |
| "Laporan belum terkirim" | Internet putus, atau akses bukan "Siapa saja" | Biarkan saja kalau internetnya putus, nanti terkirim sendiri. Kalau internet lancar tetapi tetap muncul, periksa Bagian 1 langkah 5 |
| Rekap Kelas belum berubah | Rekap ditulis bergantian supaya murid tidak menunggu | Buka alamat `/exec` sekali di browser, tunggu sebentar, lalu lihat lagi |
| Latihan Cepat atau Umpan Balik kosong | `Kode.gs` masih versi lama, atau belum diterapkan sebagai versi baru | Ulangi langkah Apps Script di Mengganti versi lama |
| Tombol Bacakan ditekan tetapi muncul “Suara belum bisa dimuat” | Internet terputus, atau folder `suara` belum ikut terkirim | Buka `https://USERNAME.github.io/jejak-matematika/suara/daftar.json`. Kalau 404, salin folder `suara` ke folder game, lalu kirim ulang |
| Tidak ada tombol Bacakan | Suara pembaca dimatikan | Buka Buku misi > Suara pembaca dan tampilan, pilih **Kalau ditekan** |
| Kiriman ke GitHub terputus di tengah | Berkas suara cukup besar | Jalankan `git config --global http.postBuffer 157286400`, lalu ulangi `git push` |
| Nilai ujian tidak masuk ke lembar Ujian Akhir | `Kode.gs` masih versi lama, atau belum diterapkan sebagai versi baru | Ulangi langkah Apps Script di Mengganti versi lama |
| Tampilan masih lama | Simpanan browser | Tekan Ctrl+Shift+R |

## Demo untuk dibagikan

Di dalam paket ada `demo.html`, contoh singkat yang bisa dicoba siapa saja tanpa menulis nama: masuk ke soal, membuka atap sekolah, menjelajahi peta 24 misi, menggeser waktu dari pagi ke malam, dan menjawab satu soal.

- Alamatnya: `https://USERNAME.github.io/jejak-matematika/demo.html`
- Berkas ini harus berada di folder yang sama dengan `index.html`, supaya tombol **Main game lengkap** langsung membuka gamenya.
- Demo tidak mengirim apa pun ke Google Sheets dan tidak menyentuh simpanan murid.
- Kalau game sudah terpasang, cukup salin `demo.html` ke folder game, lalu jalankan `git add .`, `git commit -m "Tambah demo"`, dan `git push`.

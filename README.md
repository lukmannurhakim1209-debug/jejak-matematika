# Jejak Matematika

Game petualangan 3D untuk latihan TKA Matematika SMP, dibuat untuk SMPIT IGS Karawang.
Isinya 24 misi, masing-masing tujuh soal, dan satu ujian akhir 30 soal. Setiap soal punya tiga versi.

| Materi | Misi |
|---|---|
| Bilangan | 1 Jeruk Pak Udin, 2 Air untuk sawah, 3 Cat untuk taman baca, 4 Malam MABIT, 5 Peta rute hijrah, 6 Tim bersih sekolah |
| Aljabar | 7 Berburu harta karun dengan sepeda, 8 Batas aman di pantai, 9 Bazar literasi, 10 Liburan di kebun Kakek, 11 Ramadan di sekolah, 12 Lebaran di kampung, 13 Celengan qurban |
| Geometri dan pengukuran | 14 Kemah di tepi danau, 15 Festival layang-layang, 16 Hari gerhana, 17 Rahasia Hari Guru, 18 Tujuh belasan di kampung, 19 Taman wakaf, 20 Menjemput mata air |
| Data dan peluang | 21 Perahu pustaka, 22 Lari lintas alam, 23 Tamu dari jauh, 24 Malam Khotmil Qur’an |
| Gabungan | 25 Ujian akhir |

Fitur belajar: pelajaran singkat untuk setiap materi, latihan cepat tanpa cerita, suara pembaca, lima pilihan seragam, tampilan ringan untuk HP lama, serta rekap kelas dan rekap soal untuk guru di Google Sheets.

- `suara/` berisi rekaman suara pembaca, satu berkas untuk setiap misi. Folder ini harus berada di samping `index.html`.
- `demo.html` berisi demo singkat untuk dibagikan. Tombol di dalamnya membuka `index.html`.
- `index.html` berisi seluruh permainan. Satu-satunya yang perlu diisi adalah baris `GAS_URL` di bagian paling atas.
- `PANDUAN-PASANG.md` berisi cara memasang.

Kemajuan murid tersimpan di perangkatnya sendiri, dan bisa dipindahkan dengan kode lanjut. Laporan yang gagal terkirim disimpan dulu, lalu dikirim sendiri saat internet tersambung.

Logo SMPIT IGS di dalam game dan demo adalah milik Al-Istiqomah Global School.

Karya pihak lain yang dipakai: three.js r128 (MIT, threejs.org) dan rekaman adzan Asim Javed (CC0 1.0, archive.org). Hurufnya Lexend, Lalezar, dan Amiri dari Google Fonts.

Rekaman di folder `suara` dibuat dengan Piper, memakai suara `id_ID-news_tts-medium` (data latih INDspeech News TTS, lisensi CC BY-NC-SA 4.0) dan `en_US-ljspeech-medium` (domain publik). Karena lisensi itu, folder `suara` hanya untuk pemakaian nonkomersial seperti pembelajaran di sekolah.

# Take Home Test DS Junior HR Technology - PT Agrinas Pangan Nusantara - Febianne Diva Prinita

Penempatan manajer koperasi desa: cleansing data kandidat, batas jarak berbasis data, dan algoritma penempatan.

## Isi Repository
| File | Keterangan |
|---|---|
| [take_home_hr_tech.ipynb](febianne%20diva%20prinita%20_take_home_hr_tech.ipynb) | Notebook Python (Google Colab) berisi seluruh proses dari data mentah sampai Excel |
| [hasil_penempatan_HR.xlsx](hasil_penempatan_HR.xlsx) | **File untuk tim HR**: hasil penempatan, kandidat yang tidak ditempatkan beserta alasannya, dan ringkasan per provinsi |
| [kandidat_bersih.csv](kandidat_bersih.csv) | Tabel kandidat bersih hasil cleansing (soal 1a) |
| [1a_ringkasan_cleansing.xlsx](1a_ringkasan_cleansing.xlsx) | Ringkasan masalah data, jumlah baris terdampak, dan tindakan yang dilakukan (soal 1a) |
| [PPT_Febianne_TakeHomeTest.pdf](PPT_Febianne_TakeHomeTest.pdf) | Slide presentasi: temuan, rekomendasi, rancangan solusi (2a), dan jawaban soal 4 |

## Data Input
Notebook menggunakan empat file sumber data yang disimpan dalam [dataset_takehome_hr_tech.zip](dataset_takehome_hr_tech.zip):
1. kandidat_manajer_batch_nov2026.xlsx — data kandidat dengan 3 sheet.
2. koperasi.csv — data koperasi.
3. referensi_wilayah.csv — referensi wilayah dan koordinat.
4. riwayat_penempatan.csv — data riwayat penempatan dan resign.
   
## Cara menjalankan
1. Buka notebook di Google Colab.
2. Jalankan Langkah awal dan menghubungkan dengan google drive `dataset_takehome_hr_tech.zip`.
3. Jalankan semua sel (Runtime > Run all). Hasil ada di `/content/hasil`.
Untuk batch berikutnya: ganti path di `proses_batch('...xlsx')` (Langkah 3). Header sheet dicari otomatis dan nama kolom dipetakan lewat kamus `SINONIM`.

## Hasil utama
- 24.260 baris (3 sheet) -> **24.000 kandidat unik**; tidak ada kandidat unik yang dihapus. 260 baris duplikat antar sheet identik setelah di standarisasi.
- Batas jarak penempatan: **40 km**. Resign dalam 330 hari ~18-20% pada jarak <=30 km, naik ke 26% di 30-40 km, 54-61% di atas 100 km. Alasan resign terkait jarak/lokasi baru muncul mulai 40 km.
- **20.015 kandidat ditempatkan, 3.985 tidak**; jarak median 1,5 km, P90 18.4 km, maks 40 km.
- Waktu eksekusi algoritma 19.6 detik (24.000 kandidat x 27.792 koperasi) di Colab/laptop umum.
- Hasil identik dengan brute force pada uji satu provinsi (2.891 dari 2.891 penempatan).

## Asumsi
1. Skor kognitif >100 dianggap skala 0-1000 -> dibagi 10 (31 baris). Skor kosong (505 baris) tidak ditebak: diurutkan terakhir di kelompoknya.
2. "Cerai Mati" (402 baris) tidak ada di aturan prioritas -> dihitung "Belum Menikah" (parameter `CERAI_MATI_SEBAGAI`).
3. Kode wilayah yang tidak ada di referensi (80 baris) dinaikkan ke level induk yang valid.
4. Lokasi kandidat: koordinat > titik tengah desa > kecamatan > kabupaten (dari kode atau alamat teks). 69 kandidat hanya punya nama kabupaten yang ada di >1 provinsi -> tidak ditempatkan, perlu verifikasi HR.
5. Jarak = garis lurus (haversine) dari titik lokasi kandidat ke koordinat koperasi, bukan jarak tempuh jalan.
6. Riwayat: 120 baris kembar persis dan 40 baris tanggal keluar < tanggal mulai dibuang dari analisis jarak.
7. Hubungan jarak dan resign adalah asosiasi, bukan bukti sebab-akibat. Karena keputusan seseorang untuk resign tidak hanya dipengaruhi oleh jarak penempatan. Ada faktor lain seperti gaji, kondisi keluarga, akses transportasi, dan lingkungan kerja.

## Algoritma singkat
Kandidat diurutkan (prioritas, skor tertinggi, ID). Tiap provinsi punya satu KD-Tree koperasi `butuh_manajer = ya`. Tiap kandidat mencari tetangga terdekat yang masih kosong dalam radius 40 km; kalau semua tetangga terisi, pencarian diperluas. Kompleksitas ~ O(N log M) dibanding O(N x M) = 670 juta pasangan pada brute force.

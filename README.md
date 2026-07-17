# Aplikasi Kalkulator Nilai Siswa - Program KKN Les Mandiri

Sistem aplikasi berbasis web sederhana yang dirancang secara mandiri untuk membantu penginputan, perhitungan, dan evaluasi nilai akhir siswa pada kegiatan les mandiri program Kuliah Kerja Nyata (KKN). Aplikasi ini dibuat menggunakan teknologi murni (Native HTML, CSS, dan JavaScript) tanpa ketergantungan pada pustaka (library) pihak ketiga, sehingga ringan, cepat, dan mudah diintegrasikan.

## Fitur Utama

1. **Perhitungan Otomatis Berbobot**: Menghitung nilai akhir secara presisi berdasarkan standar pembobotan akademis.
2. **Penentuan Predikat Otomatis**: Mengonversi nilai akhir numerik ke dalam bentuk huruf (A, B, C, D, E).
3. **Indikator Status Kelulusan**: Menampilkan status kelulusan (LULUS/TIDAK LULUS) dengan representasi warna standar profesional (hijau/merah) berdasarkan batas kelulusan minimal.
4. **Desain Responsif**: Antarmuka yang optimal saat diakses melalui perangkat komputer, tablet, maupun ponsel pintar.
5. **Fitur Reset Instan**: Mengosongkan seluruh form input dan menyembunyikan panel hasil evaluasi dalam satu klik untuk efisiensi input data berulang.

## Komponen dan Skema Pembobotan Nilai

Aplikasi ini menerapkan akumulasi nilai akhir dengan formula sebagai berikut:

| Komponen Penilaian | Bobot Persentase |
| --- | --- |
| Nilai Kehadiran | 15% |
| Nilai Tugas / Kuis | 25% |
| Ujian Tengah Semester (UTS) | 30% |
| Ujian Akhir Semester (UAS) | 30% |

### Konversi Predikat Huruf
* **A**: Nilai Akhir >= 85
* **B**: Nilai Akhir >= 75
* **C**: Nilai Akhir >= 60
* **D**: Nilai Akhir >= 45
* **E**: Nilai Akhir < 45

### Standar Kelulusan
Siswa dinyatakan **LULUS** apabila memperoleh Nilai Akhir minimal **60.00** (Predikat C).

## Struktur File

Aplikasi ini bersifat *single-file architecture*, di mana seluruh logika, desain, dan struktur diletakkan dalam satu file eksekusi:
* `kalkulator.html` (Berisi struktur HTML5, enkapsulasi gaya CSS, dan logika kalkulasi JavaScript).

## Petunjuk Penggunaan

1. Salin seluruh kode program yang telah disediakan ke dalam aplikasi penyunting teks (seperti VS Code, Notepad++, atau sejenisnya).
2. Simpan file dengan nama `kalkulator.html`.
3. Buka file tersebut menggunakan peramban web (Google Chrome, Mozilla Firefox, Microsoft Edge, atau Safari).
4. Masukkan nama siswa dan lengkapi seluruh kolom nilai dengan angka berskala 0 sampai 100.
5. Klik tombol **Hitung Nilai** untuk melihat hasil evaluasi di bagian bawah form.
6. Klik tombol **Reset** untuk memulai penginputan data siswa baru.

## Persyaratan Sistem

* Peramban web modern yang mendukung HTML5, CSS3, dan JavaScript standar (ECMAScript 6).
* Tidak memerlukan koneksi internet (Dapat dijalankan secara luring/offline sepenuhnya).

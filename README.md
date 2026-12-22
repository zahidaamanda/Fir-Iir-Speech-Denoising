# Tugas Proyek PSD: Analisis Perbandingan Kinerja Filter FIR dan IIR pada Rekaman Suara

Repositori ini berisi implementasi **Tugas Proyek Pengolahan Sinyal Digital (PSD)** pada notebook [`Main_Code.ipynb`](Main_Code.ipynb). Proyek membandingkan satu filter **FIR** (window Hamming, 129 koefisien) dan satu filter **IIR** (Butterworth, orde 6) dengan *cutoff* yang sama (4 kHz) untuk mengurangi *white noise* pada **10 rekaman suara** (`Raw_Voice_1` sampai `Raw_Voice_10`). Setiap rekaman dapat dilihat grafiknya dan **didengarkan** pada tiap tahap proses: *clean → noisy → hasil FIR → hasil IIR*.

## Identitas Kelompok

- **Kelompok:** 3
- **Anggota:**
  1. **Zahida Amanda Rahma** — 25031554033
  2. **Thessalonica Alexandra Dominique** — 25031554084

---

## Pertanyaan Penelitian

> Jika filter FIR dan IIR dirancang dengan spesifikasi frekuensi yang sama, filter mana yang lebih baik dalam mengurangi *noise* pada rekaman suara, dan apa harganya dalam **fase, delay, serta komputasi**?

---

## Ringkasan Alur Eksperimen

| Tahap | Keterangan |
|---|---|
| **Data** | 10 rekaman: 5 berkas MP3 stereo (44,1 kHz, `Raw_Voice_1`–`5`) dan 5 berkas WAV mono (48 kHz, `Raw_Voice_6`–`10`), durasi 3,77–6,74 detik. *Sample rate* asli dipertahankan, stereo dirata-ratakan menjadi mono |
| **Noise** | *White noise* Gaussian pada SNR **0, 5, dan 10 dB**. *Seed* diturunkan dari `RANDOM_SEED = 42`, nomor rekaman, dan level SNR sehingga hasil dapat direproduksi, dan realisasi *noise* yang sama dipakai oleh semua filter |
| **Filter** | FIR Hamming 129 koefisien (`firwin`) dan IIR Butterworth orde 6 format SOS (`butter`), *cutoff* nominal 4.000 Hz, didesain per *sample rate* |
| **Mode** | **zero-phase** (`filtfilt` / `sosfiltfilt`, offline) dan **kausal** (`lfilter` / `sosfilt`, real-time) dengan *delay* diselaraskan terhadap rekaman bersih |
| **Metrik** | SNR, peningkatan SNR (ΔSNR), MSE, RMSE, waktu komputasi (median 30 pengulangan), *latency*, *group delay*, perkalian per sampel, lebar *transition band* |
| **Statistik** | Wilcoxon signed-rank berpasangan (unit = rekaman, *n* = 10), selang kepercayaan 95%, dan ambang kesetaraan praktis ±0,25 dB |

---

## Ringkasan Isi Notebook

| Bagian | Topik | Ringkasan Implementasi |
|---|---|---|
| **CELL 1** | Instalasi, import, parameter | Memasang pustaka, mengatur semua parameter eksperimen (`FIR_NUMTAPS`, `IIR_ORDER`, `CUTOFF_HZ_REQUESTED`, `SNR_LEVELS_DB`, dll.) |
| **CELL 2** | Upload dan membaca rekaman | Di Colab membuka tombol *upload*; di lokal mencari `Raw_Voice*` pada folder `rekaman/`. Pembaca audio mencoba `librosa` / `soundfile` (MP3 lebih dulu lewat `librosa`), lalu `ffmpeg`, lalu `scipy`, sampai salah satu berhasil |
| **CELL 3** | Desain filter | Membuat FIR dan IIR per *sample rate*; menampilkan tabel penurunan daya *noise*, tabel karakteristik filter, serta gambar respons magnitudo, fase, dan *group delay* |
| **CELL 4** | Fungsi inti | Pembangkit *noise* terkontrol, filter *zero-phase* dan kausal (dengan kompensasi *delay*), metrik, pengukuran waktu, dan pemutar audio HTML |
| **CELL 5** | Evaluasi semua rekaman | Menghitung metrik untuk 10 rekaman × 3 level SNR × 2 mode × 2 filter, dan menyimpan `hasil_evaluasi.csv` |
| **CELL 6** | Per rekaman | `tampilkan_rekaman(1)` sampai `(10)`: grafik 2×3, tabel metrik, dan **pemutar audio ▶** untuk tiap proses |
| **CELL 7** | Perbandingan kualitas | Batang ΔSNR per rekaman, selisih FIR−IIR terhadap zona setara praktis, dan uji statistik |
| **CELL 8** | Efisiensi | Waktu komputasi, rasio waktu, perkalian per sampel, *latency*, dan dispersi *group delay* |
| **CELL 9** | Biaya vs selektivitas | Memvariasikan panjang FIR dan orde IIR untuk membandingkan biaya pada ketajaman filter yang sama |
| **CELL 10** | Rekap (*scorecard*) | Tabel berwarna kriteria FIR vs IIR dan kesimpulan otomatis dari data |
| **CELL 11** | Simpan hasil | Menyimpan audio WAV, CSV, gambar, dan mengemas semuanya ke ZIP |
| **CELL 12** | Rumus dan panduan | Rumus SNR/MSE/RMSE dan panduan membaca gambar |

---

## Hasil Utama

### Peningkatan SNR (ΔSNR, rata-rata seluruh rekaman dan level SNR)

| Mode | FIR (Hamming) | IIR (Butterworth) | Selisih FIR − IIR | *p* (Wilcoxon) | Kesimpulan |
|---|---:|---:|---:|---:|---|
| **zero-phase** | 5,70 dB | 5,83 dB | −0,137 dB | 0,002 | Setara praktis (IIR unggul tipis) |
| **kausal** | 5,65 dB | 5,53 dB | +0,123 dB | 0,006 | Setara praktis (FIR unggul tipis) |

Kedua selisih signifikan secara statistik, tetapi seluruh selang kepercayaan 95% berada di dalam ambang ±0,25 dB sehingga **setara secara praktis**, dan arahnya berbalik menurut mode.

### Efisiensi dan sifat fase

| Ukuran | FIR | IIR | Keterangan |
|---|---:|---:|---|
| Waktu komputasi *zero-phase* | 7,64 ms | 2,56 ms | IIR lebih cepat 3,0× (10/10 rekaman) |
| Waktu komputasi kausal | 3,64 ms | 1,30 ms | IIR lebih cepat 2,9× (10/10 rekaman) |
| Perkalian per sampel | 129 | 15 | FIR 8,6× lebih banyak |
| *Latency* kausal | 1,39 ms | 0,16 ms | |
| Dispersi *group delay* | 0,000 ms | 0,098 ms | FIR fase linear; IIR nonlinear |
| Lebar *transition band* (−3 → −40 dB) | 683 Hz | 3.953 Hz | FIR jauh lebih tajam |

### Rekap perbandingan (*scorecard*)

| Kriteria | FIR | IIR | Unggul |
|---|---|---|:---:|
| Kualitas penurunan noise, offline (*zero-phase*) | ΔSNR 5,70 dB | ΔSNR 5,83 dB | Setara |
| Kualitas penurunan noise, real-time (kausal) | ΔSNR 5,65 dB | ΔSNR 5,53 dB | Setara |
| Kecepatan komputasi (*zero-phase*) | 7,6 ms | 2,6 ms | IIR |
| Kecepatan komputasi (kausal) | 3,6 ms | 1,3 ms | IIR |
| Perkalian per sampel | 129 | 15 | IIR |
| Biaya untuk ketajaman ±3.953 Hz | 33 perkalian | 15 perkalian | IIR |
| Biaya untuk ketajaman ±683 Hz | 129 perkalian | 75 perkalian | IIR |
| *Latency real-time* | 1,39 ms | 0,16 ms | IIR |
| Linearitas fase | 0,000 ms | 0,098 ms | FIR |
| Jaminan stabilitas (teori) | Selalu stabil | Stabil (\|pole\| maks 0,878); perlu diperiksa | FIR |

**Kesimpulan singkat:** kualitas pengurangan *white noise* FIR dan IIR **setara secara praktis**. Perbedaan tegas ada pada harga filter: IIR unggul dalam kecepatan, jumlah operasi, dan *latency*; FIR unggul dalam fase linear dan jaminan stabilitas. Pilihan filter bergantung pada kebutuhan aplikasi.

> Angka waktu komputasi diukur pada perangkat penulis dan bersifat relatif; hasil pada komputer lain dapat berbeda, sedangkan hasil SNR/ΔSNR bersifat deterministik karena memakai *seed* tetap.


## Struktur Folder

```text
.
├── .gitignore
├── README.md
├── Main_Code.ipynb
├── rekaman/                              # 10 rekaman input (Raw_Voice_1 ... Raw_Voice_10)
└── hasil_fir_iir/                        # dibuat otomatis oleh notebook
    ├── hasil_evaluasi.csv                # metrik semua rekaman, level SNR, mode, filter
    ├── uji_statistik_kualitas.csv
    ├── efisiensi.csv
    ├── biaya_vs_selektivitas.csv
    ├── rekap_scorecard.csv
    ├── 03_respons_filter_44100Hz.png
    ├── 03_respons_filter_48000Hz.png
    ├── 06_rekaman_01_Raw_Voice_1.png     # ... sampai rekaman 10
    ├── 07a_delta_snr_per_rekaman.png
    ├── 07b_selisih_fir_iir_dan_skala.png
    ├── 08_efisiensi_dan_fase.png
    ├── 09_biaya_vs_selektivitas.png
    ├── 10_scorecard.png
    └── audio/                            # 120 file WAV (12 per rekaman)
        ├── Raw_Voice_1_clean.wav
        ├── Raw_Voice_1_noisy_{0,5,10}dB.wav
        ├── Raw_Voice_1_{fir,iir}_zerophase_{0,5,10}dB.wav
        └── Raw_Voice_1_{fir,iir}_kausal_5dB.wav
```

Notebook juga membuat arsip `hasil_proyek_fir_iir.zip` di folder kerja.

> **Catatan:** arsip `hasil_proyek_fir_iir.zip` berukuran puluhan MB (sekitar 57 MB pada uji coba) dan folder `hasil_fir_iir/audio/` cukup besar. Untuk menjaga repositori GitHub tetap ringan, pertimbangkan menambahkan `hasil_proyek_fir_iir.zip` dan `hasil_fir_iir/audio/` ke `.gitignore`. Sertakan folder `rekaman/` hanya jika lisensi atau privasi rekaman mengizinkan.

---

## Cara Menjalankan

### Prasyarat
- Python 3.10+ (atau Google Colab)
- Pustaka Python yang digunakan di notebook:
  - `numpy`, `scipy`, `pandas`, `matplotlib`
  - `soundfile` dan `librosa` (membaca MP3/WAV; bila tidak ada, notebook mencoba `ffmpeg` lalu `scipy`)
- Untuk membaca MP3 tanpa `librosa`, `ffmpeg` perlu terpasang di sistem.

### Menjalankan di Lokal
1. Letakkan 10 rekaman `Raw_Voice_*` (`.mp3` atau `.wav`) di folder `rekaman/` atau di folder yang sama dengan notebook.
2. Buka `Main_Code.ipynb` di Jupyter / VS Code. Sel pertama akan memasang pustaka melalui `%pip install -q numpy scipy matplotlib soundfile pandas librosa`.
3. Jalankan seluruh sel berurutan dari atas ke bawah. Setelah CELL 5 selesai, jalankan `tampilkan_rekaman(n)` untuk mendengarkan hasil tiap rekaman.

### Menjalankan di Google Colab
1. Unggah atau buka `Main_Code.ipynb` di Google Colab.
2. Jalankan sel dari atas ke bawah. Pada CELL 2, pilih **ke-10 file `Raw_Voice_*` sekaligus** pada tombol *upload*.
3. Pada akhir CELL 11, arsip ZIP hasil akan terunduh otomatis.

### Parameter yang dapat diubah (CELL 1)

| Parameter | Nilai bawaan | Fungsi |
|---|---|---|
| `SNR_LEVELS_DB` | `[0, 5, 10]` | Level SNR masukan yang diuji |
| `FIR_NUMTAPS` | `129` | Jumlah koefisien FIR (harus ganjil) |
| `IIR_ORDER` | `6` | Orde Butterworth |
| `CUTOFF_HZ_REQUESTED` | `4000.0` | Frekuensi *cutoff* (otomatis dibatasi di bawah 0,9 × Nyquist) |
| `RANDOM_SEED` | `42` | *Seed* pembangkit *noise* |
| `N_ULANG_WAKTU` | `30` | Jumlah pengulangan pengukuran waktu |
| `AMBANG_SETARA_DB` | `0.25` | Ambang kesetaraan praktis ΔSNR (pilihan kelompok) |
| `PUTAR_FS` | `16000` | *Sample rate* untuk **pemutaran** saja (menjaga ukuran notebook); `None` = asli |
| `TAMPIL_KAUSAL_AUDIO` | `True` | Tampilkan juga pemutar hasil mode kausal |
| `SIMPAN_AUDIO` | `True` | Simpan WAV hasil semua rekaman |

---

## Keterbatasan

- Hanya *white noise* yang diuji; *noise* lain (misalnya hum 50 Hz atau *noise* lingkungan) dapat memberi hasil berbeda, terutama pada fase dan *latency* IIR dengan transisi sempit.
- Hanya satu respons *low-pass* 4 kHz dan satu konfigurasi orde per keluarga filter, sehingga hasil tidak dapat digeneralisasi ke semua desain FIR dan IIR.
- Rekaman dianggap bersih; hanya 10 rekaman dengan satu realisasi *noise* per level yang digunakan.
- Penilaian berbasis SNR tidak sepenuhnya mewakili kejelasan ucapan; metrik persepsi (PESQ, STOI) dan uji dengar formal belum dilakukan.
- Pada mode kausal, *delay* diselaraskan dengan pergeseran bulat; distorsi fase sisa pada IIR tetap tercermin pada hasil.

---

## Referensi

- Liu, S. H., Sabrina, N. H., & Hardson, H. (2023). Comparison of FIR and IIR filters for audio signal noise reduction. *Ultima Computing: Jurnal Sistem Komputer, 15*(1), 19–24. https://doi.org/10.31937/sk.v15i1.3171
- Tim Pengajar Pengolahan Sinyal Digital. (2026). *Materi kuliah Pengolahan Sinyal Digital* (Filter Digital serta Filter FIR dan IIR). Program Studi S1 Sains Data, Universitas Negeri Surabaya.

# Triase Rujukan Lesi Kulit Berbasis Foto yang Adil pada Berbagai Warna Kulit

Prototype sistem triase rujukan lesi kulit dari foto, dengan perbandingan kinerja pada tiga kelompok warna kulit Fitzpatrick (I–II, III–IV, V–VI). Tugas akhir mata kuliah **Pembelajaran Mesin untuk Data Medis**, Institut Teknologi Sepuluh Nopember (ITS).

> \\\*\\\*Peringatan:\\\*\\\* ini prototype untuk tugas kuliah. Bukan alat diagnosis dan belum divalidasi secara klinis. Keputusan tetap ada pada tenaga kesehatan.

## 1\. Ringkasan

Di daerah terpencil, tenaga kesehatan sering harus memutuskan apakah pasien dengan lesi kulit perlu dirujuk ke dokter spesialis. Banyak model kecerdasan buatan untuk kulit dilatih dari foto berkulit terang, sehingga kinerjanya pada kulit gelap dikhawatirkan lebih rendah.

Project ini membangun model yang menerima satu foto lesi dan menghasilkan:

* **Keluaran utama:** saran *rujuk* atau *tidak rujuk*, berdasarkan skor rujuk yang dibandingkan dengan ambang tetap (target sensitivitas 90%).
* **Keluaran tambahan:** tiga dugaan penyakit teratas dan peta panas Grad-CAM (bagian foto yang mendorong keputusan rujuk). Keputusan rujuk **tidak** diturunkan dari klasifikasi penyakit.

Dua arsitektur dibandingkan: EfficientNet-B0 dan ResNet50 (transfer learning, dua kepala keluaran). Evaluasi memakai validasi silang 5 lipatan, lalu kinerja dihitung terpisah untuk tiap kelompok warna kulit dengan selang kepercayaan 95% (bootstrap).

## 2\. Data

Data **tidak** disertakan di repositori ini. Lihat [`data/README.md`](data/README.md) untuk sumber, syarat penggunaan, dan cara memperolehnya.

|Dataset|Dipakai untuk|Jumlah foto|
|-|-|-|
|Fitzpatrick17k|Pelatihan dan evaluasi utama|16.577 (15.221 setelah pembersihan duplikat)|
|PAD-UFES-20|Uji eksternal (foto ponsel)|2.298|

## 3\. Instalasi

Kode dijalankan di **Google Colab** dengan GPU (Runtime > Change runtime type > T4 GPU), bukan di komputer lokal.

1. Siapkan data di Google Drive sesuai petunjuk di `data/README.md`.
2. Buka notebook di Colab (File > Upload notebook).
3. Pustaka yang dipakai tercantum di [`requirements.txt`](requirements.txt). Colab sudah menyertakan hampir semuanya, hanya `gradio` yang dipasang oleh notebook itu sendiri.

Untuk menjalankan di komputer lokal: `pip install -r requirements.txt`. Jalur folder di notebook (`/content/drive/MyDrive/...`) harus disesuaikan.

## 4\. Cara menjalankan

Jalankan sel dari atas ke bawah.

1. **Training dan evaluasi:** buka `notebooks/03\\\_training\\\_V2.ipynb`. Di Langkah 1 ada dua pengaturan penting:

   * `MODE = "penuh"`: 2 arsitektur × 5 lipatan (beberapa jam di Colab T4). Hasil disimpan di `hasil\\\_ml/v2/` di Drive.
   * `MODE = "cepat"`: 1 arsitektur × 1 lipatan, untuk uji coba. Hasil di `hasil\\\_ml/v2\\\_cepat/`.
   * `UJI\\\_COBA = True` menjalankan 1 epoch saja untuk mengecek bahwa kode berjalan.
2. **Demo:** buka `app/04\\\_demo\\\_V2.ipynb`. Notebook ini hanya memuat model hasil langkah 1 (tanpa training) dan membuka aplikasi Gradio dengan link publik. Gunakan foto contoh dari PAD-UFES-20, bukan Fitzpatrick17k.

## 5\. Hasil utama

Data Fitzpatrick17k, validasi silang 5 lipatan, ambang untuk target sensitivitas 90% (15.221 foto). Selang kepercayaan lengkap ada di `results/`.

**Kinerja keseluruhan**

|Model|AUC|Sensitivitas|Spesifisitas|
|-|-|-|-|
|EfficientNet-B0|0,927|0,891|0,785|
|ResNet50|0,929|0,905|0,785|

**Per kelompok warna kulit (sensitivitas / spesifisitas / AUC)**

|Kelompok|EfficientNet-B0|ResNet50|
|-|-|-|
|Fitzpatrick I–II|0,902 / 0,734 / 0,915|0,916 / 0,719 / 0,916|
|Fitzpatrick III–IV|0,887 / 0,820 / 0,941|0,911 / 0,835 / 0,946|
|Fitzpatrick V–VI|0,843 / 0,856 / 0,915|0,824 / 0,866 / 0,919|

**Temuan utama:** sensitivitas pada kulit V–VI lebih rendah daripada I–II (selisih sekitar 0,06 sampai 0,09, selisih nyata secara statistik), meskipun AUC-nya setara. Artinya kemampuan model memisahkan kasus tidak berbeda, tetapi dengan satu ambang yang sama lebih banyak kasus yang perlu dirujuk pada kulit V–VI terlewat.

**Uji eksternal (PAD-UFES-20, foto ponsel):** model merujuk hampir semua foto (sensitivitas 0,96, spesifisitas 0,15). Model belum layak dipakai pada foto ponsel tanpa penyesuaian lebih lanjut.

**Dugaan penyakit:** akurasi top-1 sekitar 0,41–0,45 dan top-3 sekitar 0,65–0,69 (55 kelas). Ini keluaran tambahan, bukan dasar keputusan rujuk.

## 6\. Struktur folder

```
KLASIFIKASI-LESI-KULIT/
├── README.md
├── LICENSE
├── requirements.txt
├── .gitignore
├── data/
│   └── README.md          # sumber data dan syarat penggunaan (data tidak diunggah)
├── notebooks/
│   └── 03\\\_training\\\_V2.ipynb   # preprocessing, training, evaluasi, Grad-CAM, ringkasan
├── app/
│   └── 04\\\_demo\\\_V2.ipynb       # demo aplikasi Gradio
├── results/                   # tabel metrik dan gambar hasil (tanpa foto dataset)
└── docs/
    └── laporan.pdf            # laporan akhir
```

## 7\. Lisensi dan sitasi

Kode dilisensikan MIT (lihat `LICENSE`). Lisensi ini hanya berlaku untuk kode. Data memiliki syarat penggunaan sendiri (lihat `data/README.md`).

Jika memakai repositori ini, mohon sitasi:

* Groh, M., et al. (2021). *Evaluating Deep Neural Networks Trained on Clinical Images in Dermatology with the Fitzpatrick 17k Dataset.* CVPR Workshops 2021. (dataset Fitzpatrick17k)
* Pacheco, A. G. C., et al. (2020). *PAD-UFES-20: A skin lesion dataset composed of patient data and clinical images collected from smartphones.* Data in Brief. (dataset PAD-UFES-20)

## 8\. Peringatan dan keterbatasan

* Prototype tugas kuliah, **bukan alat diagnosis**.
* Foto dataset tidak boleh dipublikasikan. Gambar di folder `results/` sengaja tidak memuat foto Fitzpatrick17k.
* Kinerja pada kulit V–VI lebih rendah (sensitivitas) dan pada foto ponsel jauh lebih rendah daripada pada data Fitzpatrick17k.
* Data tidak memiliki identitas pasien, sehingga tidak ada jaminan foto dari pasien yang sama berada di lipatan yang sama. Duplikat mirip dibersihkan dengan hash gambar, tetapi pemisahan per pasien tidak dapat dilakukan.
* Kelompok warna kulit memakai label Fitzpatrick dari dataset, bukan pengukuran warna kulit objektif.

## Tim

Karenina Cendana Ayu (5049241092)
Adinda Putri Dwi Arimami (5049241075)
Lidya Angel A.N. (5049241082)
Kusumastuti Windria (5049241086)

.

Departemen Teknologi Kedokteran,
Fakultas Kedokteran dan Kesehatan,

Institut Teknologi Sepuluh Nopember.


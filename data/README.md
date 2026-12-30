# Data

**Foto dan data mentah tidak diunggah ke repositori ini.** Folder ini hanya berisi penjelasan sumber dan cara memperolehnya.

## Dataset yang dipakai

### Fitzpatrick17k (pelatihan dan evaluasi utama)
- Isi: 16.577 foto klinis dari atlas dermatologi daring, dengan label penyakit (114 kondisi) dan label skala Fitzpatrick (1–6).
- Pembuat: Groh et al. (2021).
- Cara memperoleh: ikuti petunjuk resmi dari pembuat dataset (repositori Fitzpatrick17k di GitHub). Foto diunduh dari sumber aslinya, lalu disimpan di Google Drive pada folder bernama `finalfitz17k` (dicari otomatis oleh Langkah 2 di `notebooks/03_training_V2.ipynb`).
- **Syarat penggunaan (dari pembuat dataset):** hanya untuk tujuan ilmiah dan medis, tidak boleh ditampilkan di depan umum, dan harus dihapus dari perangkat setelah penelitian selesai. Karena itu repositori ini tidak memuat foto Fitzpatrick17k, dan gambar hasil di `results/` dipilih agar tidak menampilkannya.

### PAD-UFES-20 (uji eksternal foto ponsel)
- Isi: 2.298 foto lesi kulit yang diambil dengan ponsel, beserta data klinis.
- Pembuat: Pacheco et al. (2020), Universidade Federal do Espírito Santo.
- Cara memperoleh: unduh dari halaman resmi dataset (Mendeley Data). Cek lisensi dan syarat sitasi di halaman tersebut sebelum menampilkan fotonya.
- Foto PAD dipakai untuk contoh pada demo karena syaratnya lebih longgar daripada Fitzpatrick17k.

## Struktur di Google Drive yang diharapkan notebook

Notebook mencari folder-folder ini secara otomatis di Google Drive (Langkah 2 di `notebooks/03_training_V2.ipynb`). Nama folder dan file harus sama:

```
MyDrive/
├── (di mana saja)/fitzpatrick/fitzpatrick17k.csv   # label Fitzpatrick17k
├── (di mana saja)/finalfitz17k/                    # foto Fitzpatrick17k lengkap
├── (di mana saja)/PAD-UFES-20/
│   ├── metadata.csv
│   └── images/                                     # 2.298 foto PAD (.png)
└── hasil_ml/                                       # dibuat otomatis oleh notebook
    ├── v2/                                         # hasil mode penuh
    ├── v2_cepat/                                   # hasil mode cepat
    └── contoh_demo/                                # (opsional) 3-5 foto PAD untuk tombol contoh di demo
```

Jika notebook tidak menemukan folder, tulis alamat lengkapnya di Langkah 1 (`FOLDER_FOTO`).

## Catatan

- Data tidak memuat identitas pasien.
- Setelah project selesai, hapus data Fitzpatrick17k dari semua perangkat sesuai syarat pembuat dataset.

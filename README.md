# Kalerose Catalog Extraction

Pipeline untuk mengekstrak empat katalog PDF Kalerose 2026 (Fresh Flower, Artificial Flower, Special Arrangements, Money Bouquet) menjadi **Product Master** yang bisa dipakai tiga kebutuhan: tim transaksi, chatbot AI/RAG, dan website/API.

Targetnya bukan sekadar hasil ekstraksi PDF, tetapi dataset produk yang **terstruktur, konsisten, bisa ditelusuri ke sumber, dan siap dipakai tim lain**. Seluruh 342 produk masih berstatus kandidat dan perlu disetujui pemilik bisnis.

## Ringkasan
- Produk di Product Master: **342** (Fresh 164, Artificial 100, Special 78)
- Produk dengan harga tetap di katalog: **339**
- Produk tanpa harga tetap: **3**, sudah dijelaskan admin toko (`price_adjusted`: 2, `by_request`: 1). Lihat bagian [Status harga dan tampilan harga](#status-harga-dan-tampilan-harga).
- Status RAG produk: `ready` 293, `needs_confirmation` 49, `no_price` 0
- Pertanyaan terbuka untuk owner/FE/tim: **22** (lihat `exception_report.csv`, kolom `ask_who`)
- Status approval: semua `pending`

> Angka di atas berasal dari run notebook sebelumnya. Setelah notebook 04 sampai 08 dijalankan ulang, cocokkan lagi dengan `outputs/reports/exception_report.csv`, `qa_checks.csv`, dan `manifest.csv`.

Katalog Money Bouquet berbeda dari tiga katalog lain: isinya **tarif jasa per jumlah lembar** dan foto galeri, bukan produk bernama. Karena itu Money Bouquet tidak masuk Product Master, tetapi disimpan di `service_rates_money.csv`.

## Jalankan pipeline katalog
Buka folder `Kalerose_Catalog_Extraction` di VS Code. Gunakan Python 3.11 atau lebih baru dan terminal dari folder tersebut.

macOS/Linux:
```bash
python -m venv .venv
source .venv/bin/activate
python -m pip install -r requirements.txt
```

Windows PowerShell:
```powershell
python -m venv .venv
.\.venv\Scripts\Activate.ps1
python -m pip install -r requirements.txt
```

Pilih kernel `.venv` di VS Code, lalu jalankan notebook di folder `notebooks/` **berurutan dari 01 sampai 08**. Setiap notebook membaca hasil notebook sebelumnya dan bisa dijalankan dari root proyek maupun dari folder `notebooks/`. Di dalam satu notebook, jalankan sel dari atas ke bawah.

PDF katalog, foto produk, dan hasil olahan data sudah ada di folder `data/` pada repo ini, jadi pipeline bisa langsung dijalankan setelah repo di-clone. Hash SHA-256 PDF bisa dicocokkan dengan `outputs/reports/source_audit.csv`.

## Isi proyek
```text
Kalerose_Catalog_Extraction/
├── notebooks/            delapan notebook pipeline, urutan 01 sampai 08
├── data/
│   ├── raw/              empat PDF katalog sumber (tidak diubah)
│   ├── reference/        Database_Calerose.pdf, acuan schema dari tim FE
│   ├── interim/          hasil ekstraksi mentah dan foto produk (images/)
│   └── processed/        hasil cleaning dan Product Master
├── outputs/
│   ├── handover/         paket hasil akhir yang diserahkan ke tim lain
│   └── reports/          laporan pemeriksaan (audit sumber, exception report, QA)
└── requirements.txt      daftar library Python
```

## Alur notebook
| No | Notebook | Fungsi |
|---|---|---|
| 1 | `01_source_audit` | Memeriksa struktur, halaman, dan kendala ekstraksi tiap PDF. Mencatat hash SHA-256 file sumber. |
| 2 | `02_product_extraction` | Mengekstrak nama, harga, foto, dan referensi halaman. Data asli tidak diubah. |
| 3 | `03_cleaning_standardization` | Menstandarkan nama, kategori, dan harga. Memberi status harga berdasarkan konfirmasi admin toko. Memisahkan produk, add-on, dan tarif jasa. |
| 4 | `04_product_master` | Membuat `product_id` yang stabil, kolom `price_display`, dan Product Master. |
| 5 | `05_price_validation_business_rules` | Memvalidasi harga dan mencatat aturan bisnis dengan kutipan sumber. |
| 6 | `06_product_attributes_knowledge` | Memisahkan atribut terstruktur dari teks pengetahuan untuk chatbot. Memetakan cakupan ke tabel `products` FE. |
| 7 | `07_quality_assurance` | Memeriksa duplikasi, nilai kosong, ID, harga, foto, dan provenance. Membuat exception report. |
| 8 | `08_handover` | Mengemas semua file serah terima beserta data dictionary dan manifest. |

## Memahami status di data
Ada beberapa kolom status dengan arti yang berbeda. Jangan dicampur.

| Kolom | File | Nilai | Arti |
|---|---|---|---|
| `price_status` | `product_master.csv` | `ok`, `price_adjusted`, `by_request`, `zero_in_source`, `missing_in_source`, `unparseable` | Kondisi harga produk. Lihat bagian berikutnya. |
| `validation_status` | `product_master.csv` | `candidate`, `needs_confirmation` | `candidate`: tidak ada masalah terdeteksi. `needs_confirmation`: ada hal yang perlu dikonfirmasi (nama kembar, dugaan typo, label footer tidak cocok, dll.). **Bukan persetujuan bisnis.** |
| `approval_status` | `product_master.csv` | `pending` | Persetujuan pemilik bisnis. Selalu `pending` sampai ada persetujuan nyata. Notebook tidak menyetujui apa pun. |
| `rag_status` | `product_knowledge.csv` | `ready`, `needs_confirmation`, `no_price` | Boleh tidaknya produk dipakai chatbot. |
| `validation_result` | `price_validation.csv` | `official_catalog_price`, `price_adjusted`, `by_request`, `no_catalog_price` | Hasil validasi harga terhadap sumber. Nilai `match` / `mismatch` / `not_in_pricelist` hanya muncul bila suatu saat ada pricelist terpisah. |
| `status` | `business_rules.csv`, `policy_knowledge.csv` | `candidate`, `needs_confirmation`, `unverified` | Status aturan. Hanya `candidate` yang boleh dipakai chatbot. |

## Status harga dan tampilan harga
Sumber harga adalah **katalog PDF resmi Kalerose 2026**. Tidak ada pricelist terpisah.

Kolom `price_status` di `product_master.csv`:

| Nilai | Arti | `price_idr` | `price_display` |
|---|---|---|---|
| `ok` | Harga tetap tertulis di katalog | terisi | `Rp650.000` (contoh) |
| `price_adjusted` | Harga di katalog 0 atau `-`; menurut admin toko harga menyesuaikan karena produk bersifat custom (perintilan dari customer). Produk: True Pink (`KR-SPC-0019`), Beauty Peach (`KR-ART-0058`) | kosong | `Harga menyesuaikan` |
| `by_request` | Harga di katalog 0; menurut admin toko produk occasional yang biasanya dipesan lebih dari 5, jadi hanya by request. Produk: Royal Basket (`KR-SPC-0073`) | kosong | `By request` |
| `zero_in_source` / `missing_in_source` / `unparseable` | Harga 0, `-`, atau tidak terbaca di katalog dan **belum dijelaskan**. Tetap `needs_confirmation`. Saat ini tidak ada | kosong | kosong |

Hal penting:
- **`price_idr` kosong bukan berarti gratis.** Jangan diisi 0 dan jangan dipakai untuk perhitungan bila kosong.
- Untuk menampilkan harga di dashboard atau website, **gunakan `price_display`**, bukan `price_idr`.
- Penjelasan `price_adjusted` dan `by_request` **berasal dari konfirmasi admin toko, bukan dari katalog**. Penjelasan itu dicatat sebagai aturan **BR25** dan **BR26** di `business_rules.csv` (status `needs_confirmation` sampai ada konfirmasi tertulis pemilik).
- Aturan status harga ada di notebook 03 (`PRICE_STATUS_OVERRIDE`). Harga asli di katalog tetap tersimpan di data mentah (`data/interim/products_raw.csv`, kolom `price_raw`).
- Bila admin toko menjelaskan produk lain, tambahkan satu baris di `PRICE_STATUS_OVERRIDE`, lalu jalankan ulang notebook 03 sampai 08.

## File handover
Semua file ada di `outputs/handover/`.
**Produk dan atribut**
- `product_master.csv`: satu baris per kandidat produk, ID stabil. Dipakai Transaksi, RAG, Website/API.
- `product_attributes.csv`: atribut terstruktur (resmi dan petunjuk dari nama). Dipakai Website/API dan Transaksi.
- `product_id_registry.csv`: registri ID. Jangan dihapus, menjaga ID tetap stabil.

**Pengetahuan untuk chatbot**
- `product_knowledge.csv`: kalimat pengetahuan per produk dan status kesiapan RAG.
- `collection_knowledge.csv`: narasi koleksi, disalin dari katalog.
- `policy_knowledge.csv`: aturan, add-on, dan tarif dalam potongan teks, dengan kolom `include_in_rag`.

**Harga, aturan, dan layanan**
- `price_validation.csv`: hasil validasi harga dan penanda. Dipakai semua tim.
- `business_rules.csv`: aturan bisnis dengan kutipan sumber. Dipakai semua tim.
- `addons_clean.csv`: add-on (bukan produk).
- `service_rates_money.csv`: tarif jasa Money Bouquet per rentang lembar (bukan produk).

**Untuk tim FE**
- `fe_field_coverage.csv`: kolom tabel `products` FE yang bisa diisi dari katalog.

**Dokumentasi dan kontrol kualitas**
- `data_dictionary.csv` dan `data_dictionary.md`: deskripsi semua kolom.
- `exception_report.csv`: temuan dan pertanyaan yang belum terjawab.
- `qa_checks.csv`: hasil pemeriksaan kualitas.
- `cleaning_log.csv`: log aturan cleaning.
- `source_audit.csv`: audit sumber PDF (hash SHA-256).
- `manifest.csv`: jumlah baris dan SHA-256 tiap file.

## Cara pakai per tim
**Transaksi**
- Cocokkan nama ke `name_std` atau `name_raw` di `product_master.csv`, lalu simpan `product_id` sebagai penghubung ke data transaksi.
- Ada 18 nama kembar (37 baris) antar katalog (contoh: *Pink Lily*). Gunakan nama bersama `product_type` dan `collection` atau harga, bukan nama saja.
- Produk `price_adjusted` dan `by_request` tidak punya `price_idr`. Harganya perlu ditanyakan ke admin toko.
- Add-on dan tarif jasa Money Bouquet bukan produk. Cari di `addons_clean.csv` dan `service_rates_money.csv`.

**Chatbot (Gen AI)**
- Pakai `product_knowledge.csv` dan `collection_knowledge.csv`.
- Dari `policy_knowledge.csv`, hanya potongan dengan `include_in_rag = True` yang boleh dipakai.
- Perhatikan kolom `rag_status`.
- Untuk produk `price_adjusted` dan `by_request`, teks produk sudah menyuruh pengguna menghubungi admin. Jangan menyebut angka harga.
- Narasi koleksi disalin dari katalog dalam bahasa Inggris. Cek kolom `intro_check` dan `persona_check` untuk teks yang perlu diperiksa.
- Atribut berawalan `hint_` (warna, bunga, momen, bahan) hanya **petunjuk dari nama produk** dan belum dikonfirmasi. Jangan disajikan sebagai fakta resmi.

**Website/API (FE)**
- Lihat `fe_field_coverage.csv` untuk kolom tabel `products` yang bisa diisi, dan `product_attributes.csv` untuk atribut.
- Untuk tampilan harga gunakan `price_display`. Untuk produk `price_adjusted` dan `by_request`, `price_idr` sengaja kosong.
- Kolom `price` di schema FE bertipe INTEGER NOT NULL. Perlu disepakati dengan FE: kolom dibuat nullable, atau FE membaca `price_status` / `price_display`. **Jangan diisi 0.**
- Foto ada di `data/interim/images/` sebagai file, belum berupa URL. FE perlu mengunggahnya ke penyimpanan mereka.

## Batas tahap ini
Semua data berasal dari empat katalog PDF dan belum diverifikasi pemilik bisnis. Hal yang masih terbuka:
- **Harga:** 3 produk tanpa harga tetap (`KR-ART-0058`, `KR-SPC-0019`, `KR-SPC-0073`) berstatus `price_adjusted` / `by_request` berdasarkan penjelasan admin toko, bukan dari katalog (dicatat di BR25 dan BR26). Belum ada persetujuan resmi pemilik. Tidak ada pricelist terpisah; harga valid di katalog dipakai sebagai sumber harga (`official_catalog_price`).
- **Ukuran bouquet:** halaman Bouquet Size hanya berisi gambar ukuran, tanpa harga atau dimensi. Belum jelas ukuran mana yang berlaku untuk harga tiap produk (dicatat sebagai GAP01).
- **Koleksi Basket:** produk Basket di halaman 24 sampai 27 katalog Special dikelompokkan ke Bag & Cake berdasarkan urutan halaman, padahal footer halamannya "Bloombox". Karena itu Royal Basket (`KR-SPC-0073`) dan produk Basket lain masih `needs_confirmation`.
- **Schema FE:** `fe_field_coverage.csv` mengacu pada schema di `Database_Calerose.pdf`. Belum disamakan dengan backend terbaru, jadi format `product_id`, `category`, `price`, dan `image_url` masih perlu dikonfirmasi bersama tim backend.
- **Kategori momen, stok, dan URL foto:** tidak ada di katalog. Kategori di tabel FE berupa momen (Wisuda, Ulang Tahun, Anniversary), sedangkan koleksi di katalog berupa warna, jenis bunga, atau jenis rangkaian. Hanya produk bernama "Grad" yang bisa dipetakan ke Wisuda sebagai petunjuk.
- **Money Bouquet:** hanya punya tarif per jumlah lembar dan foto galeri, bukan produk bernama. Aturan bunga pemanis, tukar uang, dan paperbag masih menunggu konfirmasi.
- **Approval:** semua produk berstatus `pending`.

## Aturan data
- `product_id` (format `KR-<FRE|ART|SPC>-0000`) tidak boleh diubah atau dipakai ulang. Jangan hapus `product_id_registry.csv`.
- Data mentah (`data/raw/`, `data/interim/`) tidak diubah. Semua perubahan tercatat di `cleaning_log.csv`.
- Produk, add-on, tarif jasa, dan aturan bisnis disimpan di file terpisah dan tidak digabung.
- Jangan menggabungkan produk hanya karena namanya sama. Setiap kemunculan di katalog punya `product_id` sendiri.
- Informasi yang tidak ada di katalog tidak diisi berdasarkan asumsi. Yang berasal dari konfirmasi tim ditandai jelas (lihat BR25 dan BR26).

## Memperbarui data
**Katalog PDF berubah.** Ganti file di `data/raw/`, lalu jalankan notebook 01 sampai 08 berurutan. Produk lama tetap memakai ID lama lewat registri. Produk baru mendapat nomor berikutnya. Produk yang hilang dari katalog **tidak dihapus** dari registri dan ditampilkan di notebook 04 untuk ditandai secara sadar.

**Admin toko menjelaskan harga produk lain.** Tambahkan satu baris di `PRICE_STATUS_OVERRIDE` (notebook 03), isi sumber konfirmasi (`PRICE_STATUS_SOURCE`) di notebook 05, lalu jalankan ulang notebook 03 sampai 08.

**Kolom baru di dataset.** Tambahkan deskripsinya di `COMMON` atau `DESC` (notebook 08). Notebook 08 sengaja berhenti dengan pesan error bila ada kolom tanpa deskripsi.

## Pemecahan masalah
| Masalah | Penyebab dan solusi |
|---|---|
| `Folder proyek tidak ditemukan` | Notebook dijalankan dari luar folder proyek. Buka folder `Kalerose_Catalog_Extraction` di VS Code. |
| `Kernel ... DISPOSED` atau notebook tidak mau jalan | Koneksi ke kernel terputus. Pilih ulang kernel `.venv` (Select Kernel), atau `Developer: Reload Window`, lalu jalankan ulang sel dari atas. |
| `Kolom tanpa deskripsi` di notebook 08 | Ada kolom baru di salah satu file. Tambahkan deskripsinya di `COMMON` atau `DESC`. |
| `Kata kunci ... cocok dengan N file` di notebook 01 | Nama file PDF di `data/raw/` ambigu atau tidak ada. Pastikan tiap katalog hanya punya satu file dengan kata kunci `fresh`, `artificial`, `special`, `money`. |
| Pemeriksaan di notebook 04 gagal (`assert`) | Product Master tidak konsisten. Baca tabel pemeriksaan untuk melihat yang gagal, jangan mengabaikannya. |
| Hasil berubah setelah dijalankan ulang | Jalankan notebook berurutan dari 01. Melewatkan satu notebook membuat file hasil tidak sinkron. |
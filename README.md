# Kalerose Catalog Extraction
Pipeline untuk mengekstrak empat katalog PDF Kalerose 2026 menjadi Product Master yang bisa dipakai tim transaksi, chatbot RAG, dan website/API. Seluruh 342 produk masih berstatus kandidat dan belum disetujui pemilik bisnis.

## Ringkasan
- Produk di Product Master: **342** (Fresh 164, Artificial 100, Special 78)
- Produk dengan harga tetap di katalog: **339**
- Produk tanpa harga tetap: **3**, sudah dijelaskan admin toko (`price_adjusted`: 2, `by_request`: 1). Lihat bagian **Status harga**.
- Status RAG produk: `ready` 293, `needs_confirmation` 49, `no_price` 0
- Pertanyaan terbuka untuk owner/FE/tim: **22** (lihat `exception_report.csv`, kolom `ask_who`)
- Status approval: semua `pending`

> Angka status RAG dan pertanyaan terbuka di atas dihitung dari perubahan status harga. Cocokkan lagi dengan `outputs/handover/README.md` dan `exception_report.csv` setelah notebook 06 sampai 08 dijalankan ulang.

## Jalankan pipeline katalog
Buka folder `Kalerose_Catalog_Extraction` di VS Code. Gunakan Python 3.12 dan terminal dari folder tersebut.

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

Pilih kernel `.venv` di VS Code, lalu jalankan notebook di folder `notebooks/` berurutan dari 01 sampai 08. Setiap notebook membaca hasil notebook sebelumnya dan bisa dijalankan dari root proyek maupun dari folder `notebooks/`.

PDF katalog, foto produk, dan hasil olahan data sudah ada di folder `data/` pada repo ini, jadi pipeline bisa langsung dijalankan setelah repo di-clone. Hash SHA-256 PDF bisa dicocokkan dengan `outputs/reports/source_audit.csv`.

## Isi proyek
- `notebooks/`: delapan notebook pipeline, urutan 01 sampai 08.
- `outputs/handover/`: paket hasil akhir yang diserahkan ke tim lain.
- `outputs/reports/`: laporan pemeriksaan, seperti audit sumber dan exception report.
- `data/raw/`: empat PDF katalog sumber.
- `data/reference/`: `Database_Calerose.pdf`, acuan schema dari tim FE.
- `data/interim/`: hasil ekstraksi mentah dan foto produk (`images/`).
- `data/processed/`: hasil cleaning dan Product Master.
- `requirements.txt`: daftar library Python.

## Alur notebook
1. `01_source_audit`: memeriksa struktur, halaman, dan kendala ekstraksi tiap PDF.
2. `02_product_extraction`: mengekstrak nama, harga, foto, dan referensi halaman.
3. `03_cleaning_standardization`: menstandarkan nama, kategori, dan harga, memberi status harga berdasarkan konfirmasi admin toko, serta memisahkan produk, add-on, dan tarif jasa.
4. `04_product_master`: membuat `product_id` stabil dan Product Master.
5. `05_price_validation_business_rules`: memvalidasi harga dan mencatat aturan bisnis.
6. `06_product_attributes_knowledge`: memisahkan atribut terstruktur dari teks pengetahuan untuk chatbot.
7. `07_quality_assurance`: memeriksa duplikasi, nilai kosong, ID, harga, dan foto.
8. `08_handover`: mengemas semua file serah terima beserta data dictionary.

## Status harga
Kolom `price_status` di `product_master.csv` berisi:

| Nilai | Arti |
|---|---|
| `ok` | Harga tetap tertulis di katalog (`price_idr` terisi) |
| `price_adjusted` | Harga di katalog 0 atau `-`; menurut admin toko harga menyesuaikan karena produk bersifat custom (perintilan dari customer). Produk: True Pink (`KR-SPC-0019`), Beauty Peach (`KR-ART-0058`) |
| `by_request` | Harga di katalog 0; menurut admin toko produk occasional yang biasanya dipesan lebih dari 5, jadi hanya by request. Produk: Royal Basket (`KR-SPC-0073`) |
| `zero_in_source` / `missing_in_source` / `unparseable` | Harga 0, `-`, atau tidak terbaca di katalog dan **belum dijelaskan**. Tetap `needs_confirmation`. Saat ini tidak ada |

Aturan status harga ada di notebook 03 (`PRICE_STATUS_OVERRIDE`). Harga asli di katalog tetap tersimpan di data mentah (`data/interim/products_raw.csv`, kolom `price_raw`). Bila admin toko menjelaskan produk lain, tambahkan satu baris di `PRICE_STATUS_OVERRIDE`.

## File handover
Produk dan atribut:
- `product_master.csv`: satu baris per kandidat produk, ID stabil. Dipakai Transaksi, RAG, Website/API.
- `product_attributes.csv`: atribut terstruktur (resmi dan petunjuk dari nama). Dipakai Website/API dan Transaksi.
- `product_id_registry.csv`: registri ID. Jangan dihapus, menjaga ID tetap stabil.

Pengetahuan untuk chatbot:
- `product_knowledge.csv`: kalimat pengetahuan per produk dan status kesiapan RAG.
- `collection_knowledge.csv`: narasi koleksi, disalin dari katalog.
- `policy_knowledge.csv`: aturan, add-on, dan tarif dalam potongan teks, dengan kolom `include_in_rag`.

Harga, aturan, dan layanan:
- `price_validation.csv`: hasil validasi harga dan penanda. Dipakai semua tim.
- `business_rules.csv`: aturan bisnis dengan kutipan sumber. Dipakai semua tim.
- `addons_clean.csv`: add-on (bukan produk).
- `service_rates_money.csv`: tarif jasa Money Bouquet per rentang lembar (bukan produk).

Untuk tim FE:
- `fe_field_coverage.csv`: kolom tabel `products` FE yang bisa diisi dari katalog.

Dokumentasi dan kontrol kualitas:
- `data_dictionary.csv` dan `data_dictionary.md`: deskripsi semua kolom.
- `exception_report.csv`: temuan dan pertanyaan yang belum terjawab.
- `qa_checks.csv`: hasil pemeriksaan kualitas.
- `cleaning_log.csv`: log aturan cleaning.
- `source_audit.csv`: audit sumber PDF (hash SHA-256).
- `manifest.csv`: jumlah baris dan SHA-256 tiap file.

## Cara pakai per tim
**Transaksi**
- Cocokkan nama ke `name_std` atau `name_raw` di `product_master.csv`, lalu simpan `product_id`.
- Ada 18 nama kembar (37 baris) antar katalog. Gunakan nama bersama `product_type` dan `collection` atau harga, bukan nama saja.
- Produk `price_adjusted` dan `by_request` tidak punya `price_idr`. Harga transaksinya ditentukan saat order.

**Chatbot (Gen AI)**
- Pakai `product_knowledge.csv` dan `collection_knowledge.csv`.
- Dari `policy_knowledge.csv`, hanya potongan dengan `include_in_rag = True` yang boleh dipakai.
- Perhatikan kolom `rag_status`.
- Untuk produk `price_adjusted` dan `by_request`, teks produk sudah menyuruh pengguna menghubungi admin. Jangan menyebut angka harga.

**Website/API (FE)**
- Lihat `fe_field_coverage.csv` untuk kolom tabel `products` yang bisa diisi, dan `product_attributes.csv` untuk atribut.
- Kolom `price` di schema FE bertipe INTEGER NOT NULL, sedangkan produk `price_adjusted` dan `by_request` tidak punya angka harga. Cara menampilkannya perlu disepakati dengan FE.

## Batas tahap ini
Semua data berasal dari empat katalog PDF dan belum diverifikasi pemilik bisnis. Hal yang masih terbuka:
- **Harga:** 3 produk tanpa harga tetap (`KR-ART-0058`, `KR-SPC-0019`, `KR-SPC-0073`) sudah dijelaskan admin toko (`price_adjusted` / `by_request`), tetapi belum ada persetujuan resmi pemilik. Harga berstatus `pending_pricelist` belum divalidasi pricelist terpisah.
- **Koleksi Basket:** produk Basket di halaman 24 sampai 27 katalog Special dikelompokkan ke Bag & Cake berdasarkan urutan halaman, padahal footer halamannya "Bloombox". Karena itu Royal Basket (`KR-SPC-0073`) dan produk Basket lain masih `needs_confirmation`.
- **Schema FE:** `fe_field_coverage.csv` mengacu pada schema di `Database_Calerose.pdf`. Belum disamakan dengan backend terbaru, jadi format `product_id`, `category`, `price`, dan `image_url` masih perlu dikonfirmasi bersama tim backend.
- **Kategori momen, stok, dan URL foto:** tidak ada di katalog. Foto ada di `data/interim/images/` sebagai file, belum berupa URL.
- **Money Bouquet:** hanya punya tarif per jumlah lembar dan foto galeri, bukan produk bernama. Aturan bunga pemanis, tukar uang, dan paperbag masih menunggu konfirmasi.
- **Approval:** semua produk berstatus `pending`.

## Aturan data
- `product_id` tidak boleh diubah atau dipakai ulang. Jangan hapus `product_id_registry.csv`.
- Data mentah (`data/raw/`, `data/interim/`) tidak diubah. Semua perubahan tercatat di `cleaning_log.csv`.
- Produk, add-on, tarif jasa, dan aturan bisnis disimpan di file terpisah dan tidak digabung.
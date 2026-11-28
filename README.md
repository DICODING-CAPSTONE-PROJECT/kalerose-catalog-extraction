# Kalerose Catalog Data — Paket Handover
Dibuat dari empat katalog PDF (Fresh Flower, Artificial Flower, Special Arrangements, Money Bouquet) 2026.

## Ringkasan
- Produk di Product Master: **342** (Fresh 164, Artificial 100, Special 78)
- Produk dengan harga valid di katalog: **339**; tanpa harga: 3
- Status RAG produk: {"draft_pending_price_validation": 291, "needs_confirmation": 48, "no_price": 3}
- Pertanyaan terbuka untuk owner/FE/tim: **25** (lihat `exception_report.csv`, kolom `ask_who`)
- Semua produk berstatus approval `pending`: belum ada persetujuan pemilik bisnis.

## Jalankan pipeline katalog
Buka folder `Kalerose_Catalog_Extraction` di VS Code. Gunakan Python 3.12 dan terminal dari folder tersebut.

```bash
python -m venv .venv
source .venv/bin/activate
python -m pip install -r requirements-catalog.txt
```

Untuk Windows PowerShell, gunakan `.\.venv\Scripts\Activate.ps1` untuk aktivasi. Pilih kernel `.venv` di VS Code, lalu jalankan notebook di folder `notebooks/` berurutan dari 01 sampai 08. Setiap notebook membaca hasil notebook sebelumnya dan bisa dijalankan dari root proyek maupun dari folder `notebooks/`.

PDF sumber tidak dibundel. Letakkan salinan kerja yang berizin di `data/raw/` (empat katalog) dan `data/reference/` (`Database_Calerose.pdf`), lalu cocokkan hash SHA-256 dengan `outputs/reports/source_audit.csv`.

## File
- `product_master.csv`: Product Master: satu baris per kandidat produk, ID stabil (dipakai: Transaksi, RAG, Website/API)
- `product_attributes.csv`: Atribut terstruktur produk (resmi dan petunjuk dari nama) (dipakai: Website/API, Transaksi)
- `product_knowledge.csv`: Kalimat pengetahuan per produk + status kesiapan RAG (dipakai: Chatbot RAG)
- `price_validation.csv`: Hasil validasi harga dan penanda (dipakai: Semua)
- `collection_knowledge.csv`: Narasi koleksi (disalin dari katalog) (dipakai: Chatbot RAG)
- `policy_knowledge.csv`: Aturan, add-on, tarif dalam potongan teks + include_in_rag (dipakai: Chatbot RAG)
- `business_rules.csv`: Aturan bisnis dengan kutipan sumber (dipakai: Semua)
- `addons_clean.csv`: Add-on (bukan produk) (dipakai: Website/API, RAG)
- `service_rates_money.csv`: Tarif jasa Money Bouquet per rentang lembar (bukan produk) (dipakai: Website/API, RAG)
- `fe_field_coverage.csv`: Kolom tabel products FE mana yang bisa diisi dari katalog (dipakai: FE (Website/API))
- `product_id_registry.csv`: Registri ID: jangan dihapus, menjaga ID tetap stabil (dipakai: Tim data)
- `exception_report.csv`: Temuan dan pertanyaan yang belum terjawab (dipakai: Semua)
- `qa_checks.csv`: Hasil pemeriksaan kualitas (dipakai: Tim data)
- `cleaning_log.csv`: Log aturan cleaning (dipakai: Tim data)
- `source_audit.csv`: Audit sumber PDF (hash SHA-256) (dipakai: Tim data)
- `data_dictionary.csv` / `data_dictionary.md`: deskripsi semua kolom
- `manifest.csv`: jumlah baris dan SHA-256 tiap file

## Cara pakai per tim
- **Transaksi:** cocokkan nama ke `name_std`/`name_raw` di `product_master.csv`, simpan `product_id`. Ada nama kembar antar katalog; gunakan nama + katalog/harga, bukan nama saja.
- **Chatbot (Gen AI):** pakai `product_knowledge.csv` dan `collection_knowledge.csv`. Hanya potongan `include_in_rag = True` di `policy_knowledge.csv` yang boleh dipakai. Perhatikan `rag_status`.
- **Website/API (FE):** lihat `fe_field_coverage.csv` untuk kolom tabel `products` yang bisa diisi, dan `product_attributes.csv` untuk atribut. Kolom `hint_*` belum dikonfirmasi, jangan dipakai sebagai fakta.

## Yang belum final
- Harga belum divalidasi pricelist terpisah bila statusnya `pending_pricelist`.
- Kategori momen, stok, URL foto, dan beberapa aturan butuh konfirmasi (lihat exception report).
- Money Bouquet hanya punya tarif per jumlah lembar dan foto galeri, bukan produk bernama.
- Foto masih berupa file lokal di `data/interim/images/`, belum berupa URL.

## Aturan
- ID tidak boleh diubah atau dipakai ulang. Jangan hapus `product_id_registry.csv`.
- Data mentah (`data/interim/`, `data/raw/`) tidak diubah; semua perubahan tercatat di `cleaning_log.csv`.
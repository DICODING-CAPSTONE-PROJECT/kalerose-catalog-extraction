# Data Dictionary — Kalerose Catalog


## product_master.csv

Product Master: satu baris per kandidat produk, ID stabil. Dipakai oleh: Transaksi, RAG, Website/API. Baris: 342.

| Kolom | Tipe | Deskripsi | Contoh | Kosong |
|---|---|---|---|---|
| `product_id` | text | ID unik dan stabil untuk produk, format KR-<FRE\|ART\|SPC>-0000. Dipakai sebagai penghubung ke data transaksi dan knowledge. Tidak berubah walau dijalankan ulang. | KR-ART-0001 | 0 |
| `name_std` | text | Nama produk yang sudah distandarkan (Title Case, tanpa underscore). Tidak dikoreksi bila diduga typo. | Pink Bloom | 0 |
| `name_raw` | text | Nama produk persis seperti di katalog PDF. | PINK BLOOM | 0 |
| `product_type` | text | Jenis produk dari katalog sumber: fresh_flower, artificial_flower, special_arrangement. | artificial_flower | 0 |
| `collection` | text | Koleksi/edisi tempat produk muncul di katalog (mis. Pink, Bloombox, Vas). | Pink | 0 |
| `collection_type` | text | Jenis pengelompokan koleksi: color_theme, flower_type, arrangement_type, product_line. | color_theme | 0 |
| `price_idr` | integer | Harga produk dalam rupiah (integer). Kosong bila harga di katalog 0 atau '-' (jangan dianggap gratis; lihat price_status). Jangan dipakai untuk perhitungan bila kosong. | 450000 | 3 |
| `price_status` | text | Status harga: ok (harga angka dari katalog), price_adjusted (harga menyesuaikan/custom, hubungi admin toko untuk harga), by_request (produk by request, hubungi admin toko untuk harga dan ketersediaan), zero_in_source, missing_in_source, unparseable. price_adjusted dan by_request berasal dari konfirmasi tim/admin toko, bukan katalog (lihat BR25 dan BR26 di business_rules.csv). | ok | 0 |
| `price_display` | text | Teks harga siap tampil untuk dashboard/website: 'Rp650.000' bila price_status = ok, 'Harga menyesuaikan' bila price_adjusted, 'By request' bila by_request. Diturunkan dari price_status dan price_idr, bukan data sumber. | Rp450.000 | 0 |
| `image_file` | text | Path relatif ke file foto produk (JPEG). Belum berupa URL. | data/interim/images/artificial/artificial_p008_1.jpg | 0 |
| `source_catalog` | text | Katalog sumber: FRESH, ARTIFICIAL, SPECIAL, MONEY. | ARTIFICIAL | 0 |
| `source_file` | text | Nama file PDF sumber. | Catalogue Artificial Flower Kalerose 2026.pdf | 0 |
| `source_page` | integer | Nomor halaman di PDF sumber (mulai 1). | 8 | 0 |
| `position_on_page` | integer | Posisi produk pada halaman (1-4, kiri ke kanan). | 1 | 0 |
| `raw_id` | text | ID baris di data mentah hasil ekstraksi (data/interim/products_raw.csv). Untuk menelusuri ke sumber. | RAW-ART-0001 | 0 |
| `validation_status` | text | candidate = tidak ada masalah terdeteksi; needs_confirmation = ada hal yang harus dikonfirmasi. Bukan persetujuan bisnis. | candidate | 0 |
| `approval_status` | text | Persetujuan pemilik bisnis. Selalu 'pending' sampai ada persetujuan nyata. | pending | 0 |
| `review_reasons` | text | Alasan produk perlu ditinjau (price:..., flag:..., dup_name_in_catalog), dipisah ';'. | dup_name_in_catalog | 293 |

## product_attributes.csv

Atribut terstruktur produk (resmi dan petunjuk dari nama). Dipakai oleh: Website/API, Transaksi. Baris: 342.

| Kolom | Tipe | Deskripsi | Contoh | Kosong |
|---|---|---|---|---|
| `product_id` | text | ID unik dan stabil untuk produk, format KR-<FRE\|ART\|SPC>-0000. Dipakai sebagai penghubung ke data transaksi dan knowledge. Tidak berubah walau dijalankan ulang. | KR-ART-0001 | 0 |
| `name_std` | text | Nama produk yang sudah distandarkan (Title Case, tanpa underscore). Tidak dikoreksi bila diduga typo. | Pink Bloom | 0 |
| `product_type` | text | Jenis produk dari katalog sumber: fresh_flower, artificial_flower, special_arrangement. | artificial_flower | 0 |
| `material` | text | Bahan: fresh (katalog Fresh), artificial (katalog Artificial), unknown (Special tidak menyebut bahan). | artificial | 0 |
| `material_status` | text | stated_in_catalog atau not_in_catalog. | stated_in_catalog | 0 |
| `collection` | text | Koleksi/edisi tempat produk muncul di katalog (mis. Pink, Bloombox, Vas). | Pink | 0 |
| `collection_type` | text | Jenis pengelompokan koleksi: color_theme, flower_type, arrangement_type, product_line. | color_theme | 0 |
| `color_theme` | text | Tema warna koleksi (resmi), kosong jika koleksi bukan berbasis warna. | Pink | 118 |
| `flower_type_collection` | text | Jenis bunga koleksi (resmi), kosong jika koleksi bukan berbasis jenis bunga. | Lily | 310 |
| `arrangement_type` | text | Jenis rangkaian koleksi (resmi): Bloombox, Vas, Bag & Cake, Standing. | Bloombox | 264 |
| `product_line` | text | Lini produk koleksi (resmi), mis. Pelite. | Pelite | 334 |
| `price_idr` | integer | Harga produk dalam rupiah (integer). Kosong bila harga di katalog 0 atau '-' (jangan dianggap gratis; lihat price_status). Jangan dipakai untuk perhitungan bila kosong. | 450000 | 3 |
| `price_status` | text | Status harga: ok (harga angka dari katalog), price_adjusted (harga menyesuaikan/custom, hubungi admin toko untuk harga), by_request (produk by request, hubungi admin toko untuk harga dan ketersediaan), zero_in_source, missing_in_source, unparseable. price_adjusted dan by_request berasal dari konfirmasi tim/admin toko, bukan katalog (lihat BR25 dan BR26 di business_rules.csv). | ok | 0 |
| `price_display` | text | Teks harga siap tampil untuk dashboard/website: 'Rp650.000' bila price_status = ok, 'Harga menyesuaikan' bila price_adjusted, 'By request' bila by_request. Diturunkan dari price_status dan price_idr, bukan data sumber. | Rp450.000 | 0 |
| `image_file` | text | Path relatif ke file foto produk (JPEG). Belum berupa URL. | data/interim/images/artificial/artificial_p008_1.jpg | 0 |
| `hint_color` | text | PETUNJUK dari kata warna di nama produk. Belum dikonfirmasi. | pink | 201 |
| `hint_flower` | text | PETUNJUK dari kata jenis bunga di nama produk. Belum dikonfirmasi. | tulip | 291 |
| `hint_occasion` | text | PETUNJUK momen (mis. graduation dari kata 'Grad'). Belum dikonfirmasi; bukan atribut resmi. | graduation (wisuda) | 336 |
| `hint_material` | text | PETUNJUK bahan dari awalan 'AR' (dugaan artificial). Belum dikonfirmasi. | artificial | 330 |
| `hint_status` | text | Penanda bahwa baris punya petunjuk yang belum dikonfirmasi (derived_from_name_unconfirmed). | derived_from_name_unconfirmed | 155 |
| `hint_note` | text | Peringatan terkait petunjuk, mis. warna di nama berbeda dari warna koleksi. | warna di nama (white) berbeda dari koleksi (Pink) | 325 |
| `collection_note` | text | Catatan pengelompokan koleksi yang berupa asumsi atau diduga typo. | nama koleksi 'Pelite' kemungkinan typo 'Petite' | 314 |
| `source_catalog` | text | Katalog sumber: FRESH, ARTIFICIAL, SPECIAL, MONEY. | ARTIFICIAL | 0 |
| `source_page` | integer | Nomor halaman di PDF sumber (mulai 1). | 8 | 0 |
| `position_on_page` | integer | Posisi produk pada halaman (1-4, kiri ke kanan). | 1 | 0 |
| `validation_status` | text | candidate = tidak ada masalah terdeteksi; needs_confirmation = ada hal yang harus dikonfirmasi. Bukan persetujuan bisnis. | candidate | 0 |

## product_knowledge.csv

Kalimat pengetahuan per produk + status kesiapan RAG. Dipakai oleh: Chatbot RAG. Baris: 342.

| Kolom | Tipe | Deskripsi | Contoh | Kosong |
|---|---|---|---|---|
| `product_id` | text | ID unik dan stabil untuk produk, format KR-<FRE\|ART\|SPC>-0000. Dipakai sebagai penghubung ke data transaksi dan knowledge. Tidak berubah walau dijalankan ulang. | KR-ART-0001 | 0 |
| `name_std` | text | Nama produk yang sudah distandarkan (Title Case, tanpa underscore). Tidak dikoreksi bila diduga typo. | Pink Bloom | 0 |
| `knowledge_text` | text | Satu kalimat per produk, dari fakta terstruktur (nama, jenis, koleksi, harga). Untuk produk price_adjusted dan by_request ditambah keterangan dari konfirmasi tim/admin toko (bukan dari katalog; lihat BR25 dan BR26). Bahasa Indonesia. | Pink Bloom adalah bunga artifisial dari koleksi Pink (tema warna) di katalog Kal | 0 |
| `collection_key` | text | Kunci ke collection_knowledge.csv, format KATALOG\|Koleksi. | ARTIFICIAL\|Pink | 0 |
| `rag_status` | text | ready, needs_confirmation, atau no_price. Menentukan boleh tidaknya dipakai chatbot. | ready | 0 |
| `price_validation_result` | text | Hasil validasi harga dari price_validation.csv. | official_catalog_price | 0 |
| `validation_status` | text | candidate = tidak ada masalah terdeteksi; needs_confirmation = ada hal yang harus dikonfirmasi. Bukan persetujuan bisnis. | candidate | 0 |

## price_validation.csv

Hasil validasi harga dan penanda. Dipakai oleh: Semua. Baris: 342.

| Kolom | Tipe | Deskripsi | Contoh | Kosong |
|---|---|---|---|---|
| `product_id` | text | ID unik dan stabil untuk produk, format KR-<FRE\|ART\|SPC>-0000. Dipakai sebagai penghubung ke data transaksi dan knowledge. Tidak berubah walau dijalankan ulang. | KR-ART-0001 | 0 |
| `name_std` | text | Nama produk yang sudah distandarkan (Title Case, tanpa underscore). Tidak dikoreksi bila diduga typo. | Pink Bloom | 0 |
| `source_catalog` | text | Katalog sumber: FRESH, ARTIFICIAL, SPECIAL, MONEY. | ARTIFICIAL | 0 |
| `price_idr` | integer | Harga produk dalam rupiah (integer). Kosong bila harga di katalog 0 atau '-' (jangan dianggap gratis; lihat price_status). Jangan dipakai untuk perhitungan bila kosong. | 450000 | 3 |
| `pricelist_price_idr` | text | Harga dari file pricelist terpisah. Kosong karena saat ini tidak ada pricelist terpisah. |  | 342 |
| `price_diff` | text | Selisih harga katalog dikurangi harga pricelist terpisah. Kosong karena tidak ada pricelist terpisah (sumber harga = katalog resmi Kalerose). |  | 342 |
| `validation_result` | text | official_catalog_price (harga valid dari katalog resmi Kalerose, dipakai sebagai sumber harga), price_adjusted (harga di katalog 0 atau '-', harga menyesuaikan dan perlu konfirmasi admin toko), by_request (harga di katalog 0, produk dipesan by request, hubungi admin), atau no_catalog_price (harga 0 atau kosong di katalog tanpa penjelasan status). Saat ini no_catalog_price seharusnya tidak muncul. Nilai match, mismatch, not_in_pricelist, dst. hanya muncul bila ada pricelist terpisah. | official_catalog_price | 0 |
| `internal_flags` | text | Penanda validasi internal (harga ganjil, pencilan, nama kembar harga beda), dipisah ';'. | price_outlier_for_type | 327 |
| `action_needed` | text | Tindakan yang disarankan untuk baris ini. |  | 342 |

## collection_knowledge.csv

Narasi koleksi (disalin dari katalog). Dipakai oleh: Chatbot RAG. Baris: 27.

| Kolom | Tipe | Deskripsi | Contoh | Kosong |
|---|---|---|---|---|
| `collection_key` | text | Kunci koleksi, format KATALOG\|Koleksi. | ARTIFICIAL\|Blue | 0 |
| `source_catalog` | text | Katalog sumber: FRESH, ARTIFICIAL, SPECIAL, MONEY. | ARTIFICIAL | 0 |
| `collection` | text | Koleksi/edisi tempat produk muncul di katalog (mis. Pink, Bloombox, Vas). | Blue | 0 |
| `n_products` | integer | Jumlah produk di koleksi ini. | 16 | 0 |
| `intro_text` | text | Narasi pembuka koleksi, disalin dari katalog (Inggris). | A blue flower bouquet embodies calm, serenity, and wisdom. The color blue symbol | 1 |
| `intro_check` | text | ok, check_end (periksa akhir kalimat), atau missing. | ok | 0 |
| `persona_text` | text | Narasi 'suited for' (cocok untuk siapa) koleksi, disalin dari katalog (Inggris). | suited for people who are calm, thoughtful, and introspective. It matches those  | 6 |
| `persona_check` | text | ok, check_end, atau missing. | ok | 0 |
| `language` | text | Bahasa teks (en). | en | 0 |
| `source_pages` | text | Halaman sumber, format KATALOG:halaman dipisah ';'. | intro:29; persona:30 | 0 |

## policy_knowledge.csv

Aturan, add-on, tarif dalam potongan teks + include_in_rag. Dipakai oleh: Chatbot RAG. Baris: 44.

| Kolom | Tipe | Deskripsi | Contoh | Kosong |
|---|---|---|---|---|
| `chunk_id` | text | ID potongan teks (RULE-..., ADDON-..., RATE-...). | RULE-BR01 | 0 |
| `chunk_type` | text | rule, add_on, atau service_rate. | rule | 0 |
| `text` | text | Isi potongan teks yang boleh dibaca chatbot. | Pembayaran penuh (lunas) via transfer setelah invoice diberikan | 0 |
| `status` | text | candidate, needs_confirmation, atau unverified. | candidate | 0 |
| `source_ref` | text | Referensi sumber (katalog:halaman). | FRESH:2; ARTIFICIAL:2; SPECIAL:2; MONEY:2 | 0 |
| `note` | text | Catatan konfirmasi bila status bukan candidate. | Kemungkinan: paperbag Rp10.000, gratis untuk pembelian minimal Rp250.000. Tafsir | 39 |
| `include_in_rag` | boolean | True hanya jika status candidate. Yang False belum boleh dipakai chatbot. | True | 0 |
| `exclusion_reason` | text | Alasan tidak masuk RAG. | status=needs_confirmation | 38 |

## business_rules.csv

Aturan bisnis dengan kutipan sumber. Dipakai oleh: Semua. Baris: 27.

| Kolom | Tipe | Deskripsi | Contoh | Kosong |
|---|---|---|---|---|
| `rule_id` | text | ID aturan: BRxx (kutipan katalog; BR25 dan BR26 berasal dari konfirmasi tim, bukan katalog) atau GAPxx (informasi yang tidak tertulis). | BR01 | 0 |
| `rule_type` | text | Jenis aturan: payment, deposit, delivery, lead_time, inclusion, cash_value, dll. | payment | 0 |
| `rule_summary` | text | Ringkasan satu aturan. | Pembayaran penuh (lunas) via transfer setelah invoice diberikan | 0 |
| `source_quote` | text | Kutipan asli (huruf kecil) yang diperiksa keberadaannya di teks katalog. | pembayaran secara penuh (lunas) | 3 |
| `found_in` | text | Halaman tempat kutipan ditemukan (katalog:halaman). | FRESH:2; ARTIFICIAL:2; SPECIAL:2; MONEY:2 | 0 |
| `verified` | boolean | True bila kutipan ada di teks katalog (bukan jaminan ringkasan benar). | True | 0 |
| `status` | text | candidate, needs_confirmation, unverified. | candidate | 0 |
| `confirmation_note` | text | Hal yang harus dikonfirmasi. | Kemungkinan: paperbag Rp10.000, gratis untuk pembelian minimal Rp250.000. Tafsir | 23 |

## addons_clean.csv

Add-on (bukan produk). Dipakai oleh: Website/API, RAG. Baris: 10.

| Kolom | Tipe | Deskripsi | Contoh | Kosong |
|---|---|---|---|---|
| `addon_id` | text | ID add-on (AO-xx). | AO-01 | 0 |
| `item_class` | text | Selalu 'add_on' (bukan produk). | add_on | 0 |
| `name_std` | text | Nama produk yang sudah distandarkan (Title Case, tanpa underscore). Tidak dikoreksi bila diduga typo. | Premium Gold Stick | 0 |
| `price_raw` | text | Harga di katalog apa adanya (mis. 15K, Free). | 15K | 0 |
| `price_idr` | integer | Harga produk dalam rupiah (integer). Kosong bila harga di katalog 0 atau '-' (jangan dianggap gratis; lihat price_status). Jangan dipakai untuk perhitungan bila kosong. | 15000 | 0 |
| `price_type` | text | free atau paid. | paid | 0 |
| `condition_note` | text | Catatan ketentuan (mis. Paperbag). | Teks sumber: 'Paperbag free min purchase 250.000' dengan harga 10k. Kemungkinan: | 9 |
| `source_pages` | text | Halaman sumber, format KATALOG:halaman dipisah ';'. | FRESH:5; ARTIFICIAL:5; SPECIAL:5; MONEY:6 | 0 |
| `validation_status` | text | candidate atau needs_confirmation. | candidate | 0 |

## service_rates_money.csv

Tarif jasa Money Bouquet per rentang lembar (bukan produk). Dipakai oleh: Website/API, RAG. Baris: 7.

| Kolom | Tipe | Deskripsi | Contoh | Kosong |
|---|---|---|---|---|
| `rate_id` | text | ID tarif (MB-xx). | MB-01 | 0 |
| `item_class` | text | Selalu 'service_rate' (bukan produk). | service_rate | 0 |
| `unit` | text | Satuan tarif: lembar. | lembar | 0 |
| `min_units` | integer | Jumlah lembar minimum rentang. | 1 | 0 |
| `max_units` | text | Jumlah lembar maksimum rentang. Kosong untuk '>100'. | 20.0 | 1 |
| `price_idr` | text | Harga produk dalam rupiah (integer). Kosong bila harga di katalog 0 atau '-' (jangan dianggap gratis; lihat price_status). Jangan dipakai untuk perhitungan bila kosong. | 280000.0 | 1 |
| `price_type` | text | fixed atau contact_us. | fixed | 0 |
| `price_raw` | text | Harga di katalog apa adanya (mis. 280K). | 280K | 0 |
| `tier_raw` | text | Rentang lembar di katalog apa adanya. | 1 – 20 | 0 |
| `source_page` | integer | Halaman sumber. | 4 | 0 |
| `source_catalog` | text | Selalu MONEY. | MONEY | 0 |
| `validation_status` | text | candidate atau needs_confirmation. | candidate | 0 |

## fe_field_coverage.csv

Kolom tabel products FE mana yang bisa diisi dari katalog. Dipakai oleh: FE (Website/API). Baris: 9.

| Kolom | Tipe | Deskripsi | Contoh | Kosong |
|---|---|---|---|---|
| `fe_table` | text | Nama tabel FE (products). | products | 0 |
| `fe_column` | text | Nama kolom di tabel FE. | id | 0 |
| `fe_type` | text | Tipe/keterangan kolom menurut Database_Calerose.pdf. | VARCHAR(50), format prod-xxx (nanoid) | 0 |
| `our_source` | text | Kolom/dataset kita yang bisa mengisinya. | product_id (format KR-XXX-0000) | 0 |
| `status` | text | ready, needs_review, needs_mapping, needs_upload, derived_unconfirmed, partial, not_in_catalog, system. | needs_mapping | 0 |
| `note` | text | Penjelasan dan tindak lanjut. | 342 produk punya product_id stabil. Format berbeda dari FE; sepakati apakah KR-. | 0 |

## product_id_registry.csv

Registri ID: jangan dihapus, menjaga ID tetap stabil. Dipakai oleh: Tim data. Baris: 342.

| Kolom | Tipe | Deskripsi | Contoh | Kosong |
|---|---|---|---|---|
| `source_key` | text | Kunci sumber: katalog\|halaman\|posisi\|nama asli. | ARTIFICIAL\|8\|1\|PINK BLOOM | 0 |
| `product_id` | text | ID yang pernah diberikan. Tidak pernah dipakai ulang. | KR-ART-0001 | 0 |
| `assigned_on` | text | Tanggal ID diberikan (UTC). | 2026-11-29 | 0 |

## exception_report.csv

Temuan dan pertanyaan yang belum terjawab. Dipakai oleh: Semua. Baris: 33.

| Kolom | Tipe | Deskripsi | Contoh | Kosong |
|---|---|---|---|---|
| `exception_id` | text | Nomor temuan dalam satu run (EX-001, ...). | EX-001 | 0 |
| `severity` | text | critical, high, medium, info. | high | 0 |
| `category` | text | Kategori temuan (id, price, name, duplicate, image, category, knowledge, business_rule, schema, source). | schema | 0 |
| `item_ref` | text | product_id atau rule_id yang terdampak (kosong bila banyak baris). | AO-10 | 15 |
| `description` | text | Isi temuan. | Kolom 'category' tabel products FE berupa momen (Wisuda, Ulang Tahun, Anniversar | 0 |
| `evidence` | text | Bukti singkat. | hanya 6 produk bernama 'Grad' yang bisa dipetakan sebagai petunjuk | 2 |
| `question` | text | Pertanyaan yang perlu dijawab. | Bagaimana kategori momen akan diisi? Apakah FE/pemilik menyediakan pemetaan prod | 12 |
| `ask_who` | text | owner, FE, team, atau none. | FE | 0 |
| `status` | text | open sampai dijawab (diubah manual). | open | 0 |

## qa_checks.csv

Hasil pemeriksaan kualitas. Dipakai oleh: Tim data. Baris: 39.

| Kolom | Tipe | Deskripsi | Contoh | Kosong |
|---|---|---|---|---|
| `check_id` | text | ID pemeriksaan QAxx. | QA01 | 0 |
| `area` | text | Area pemeriksaan (id, missing, price, image, ...). | id | 0 |
| `description` | text | Apa yang diperiksa. | product_id unik di Product Master | 0 |
| `rows_with_issue` | integer | Jumlah baris bermasalah. | 0 | 0 |
| `passed` | boolean | True bila lulus. | True | 0 |

## cleaning_log.csv

Log aturan cleaning. Dipakai oleh: Tim data. Baris: 8.

| Kolom | Tipe | Deskripsi | Contoh | Kosong |
|---|---|---|---|---|
| `rule_id` | text | ID aturan cleaning (Cxx). | C01 | 0 |
| `description` | text | Isi aturan. | Standarkan nama: Title Case + hapus underscore/spasi ganda (rows_affected = bari | 0 |
| `rows_before` | integer | Jumlah baris sebelum. | 342 | 0 |
| `rows_after` | integer | Jumlah baris sesudah. | 342 | 0 |
| `rows_affected` | integer | Jumlah baris terdampak. | 20 | 0 |

## source_audit.csv

Audit sumber PDF (hash SHA-256). Dipakai oleh: Tim data. Baris: 4.

| Kolom | Tipe | Deskripsi | Contoh | Kosong |
|---|---|---|---|---|
| `catalog` | text | Kode katalog. | FRESH | 0 |
| `filename` | text | Nama file PDF. | Catalogue Fresh Flower Kalerose 2026.pdf | 0 |
| `sha256` | text | Hash SHA-256 file PDF (identitas versi). | e5829fc0303ac49c21fc15c2e594a96250e4ecee3b5be27a58f373242ccb90ee | 0 |
| `size_mb` | text | Ukuran file (MB). | 13.05 | 0 |
| `pages` | integer | Jumlah halaman. | 74 | 0 |
| `pages_with_text` | integer | Jumlah halaman dengan text layer. | 74 | 0 |
| `page_width` | integer | Lebar halaman (pt). | 1440 | 0 |
| `page_height` | integer | Tinggi halaman (pt). | 810 | 0 |
| `creator` | text | Metadata pembuat PDF. | Canva | 0 |
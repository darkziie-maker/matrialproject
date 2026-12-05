# Implementation Plan — POS Material Building

Status: **Approved and MVP-1 implemented.**

## Scope
Membangun aplikasi web POS/ERP mini multi-cabang dan multi-gudang berdasarkan `docs/`. Plan telah disetujui pengguna; MVP-1 UI, schema database, migration, dan API foundation sudah diimplementasikan. Workflow transactional backend penuh tetap menjadi tahap hardening berikutnya.

## Stack yang direncanakan
React + TypeScript untuk UI; backend modular pada project WebDev; relational database managed dengan migration/ORM. Engine database ditentukan setelah konfirmasi PostgreSQL versus MySQL-compatible managed database.

## Struktur project yang direncanakan
- `src/modules/dashboard` — KPI dan chart queries.
- `src/modules/master-data` — product, unit, pricing, customer, supplier, branch.
- `src/modules/pos` — cart, pricing, payment, sales posting.
- `src/modules/inventory` — ledger, reservation, transfer, opname.
- `src/modules/purchasing` — PO, receipts, returns, AP source.
- `src/modules/delivery` — picking, packing, dispatch, surat jalan.
- `src/modules/finance` — AR/AP, allocation, cash/bank, expense.
- `src/modules/reports` — report queries/export.
- `src/modules/system` — auth, permissions, approvals, audit.
- `server/` — API/application services/domain transaction boundaries.
- `db/migrations/` — schema and indexes.
- `tests/` — unit, integration, API, and UAT fixtures.

## Design
**Movement:** operational command center, terinspirasi control-room SaaS modern.
**Core principles:** cepat dipindai, kontras status yang terukur, hierarchy data jelas, dan aman secara default.
**Color philosophy:** navy untuk struktur dan trust; canvas terang untuk keterbacaan; cyan/blue untuk action; amber/red/green hanya untuk status dan exception.
**Layout paradigm:** sidebar operasi tetap + top context bar + content workspace yang padat, bukan landing-page grid.
**Signature elements:** branch context pill, KPI cards dengan accent rail, status chips, dan ledger-style tables.
**Interaction:** keyboard-first pada POS; aksi posting selalu eksplisit; destructive action membutuhkan reason/approval.
**Animation:** micro-transition 120–180ms; hindari motion pada tabel besar; hormati reduced motion.
**Typography:** sans-serif UI yang readable, angka tabular untuk KPI dan nominal.
**Brand essence:** operational accuracy for material retailers; tegas, praktis, terpercaya.
**Brand voice:** singkat dan instruktif. Contoh: “Posting penjualan” dan “Stok tujuan belum menerima transfer.”
**Wordmark:** monogram berbentuk blok material + garis ledger, bukan teks polos.

## Urutan implementasi
1. Finalisasi decisions dan schema.
2. Init project WebDev dan konfigurasi server/database.
3. Buat migration foundation + seed demo.
4. Implement security/branch scoping.
5. Implement master data dan ledger.
6. Implement POS/purchasing/finance/delivery secara bertahap.
7. Tambahkan report/dashboard.
8. Jalankan diagnostics, tests, build, preview, dan checkpoint.

## Persetujuan yang telah diberikan
Pengguna menyetujui baseline dengan default: managed MySQL-compatible database, Manus OAuth, HPP weighted average, dan QRIS/payment manual pada tahap awal. Implementasi tetap mengikuti aturan posted transaction, stock ledger, branch scope, payment allocation, dan audit log.

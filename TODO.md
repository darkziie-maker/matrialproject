# TODO — POS Material Building

Status: **MVP-1 sampai MVP-5 selesai; context operasional, promo checkout, dan laporan inti sudah tersedia.**

## Selesai pada MVP-1
- [x] Dashboard operational shell dengan dark navy sidebar, selector cabang, KPI cards, sales trend, branch performance, recent sales, dan low-stock alert.
- [x] Route `/pos`, `/inventory`, `/products`, `/purchasing`, `/delivery`, `/finance`, `/reports`, dan `/settings` tersedia sebagai operational workspaces.
- [x] Schema Drizzle core dan migration awal untuk company, branch, warehouse, produk, pricing, customer, supplier, sales, payments, stock ledger, dan audit log.
- [x] tRPC foundation untuk dashboard summary dan catalog products dengan protected procedures.

## Selesai pada MVP-2
- [x] Schema dan migration tambahan untuk AR, AP, payments, payment allocations, purchase orders, purchase items, dan delivery orders.
- [x] Protected API `sales.createDraft` untuk membuat draft sale dan sale items secara database-backed.
- [x] Protected API `sales.post` dengan status transition draft → posted/partial/credit, sale payment, stock ledger entry, AR creation, payment allocation, dan audit log dalam satu transaction boundary.
- [x] Error contract sales menggunakan TRPC error codes untuk kondisi sale not found, posted document, customer credit, dan payment exceed total.
- [x] Login page split-screen desktop dengan foto gudang material, login Manus OAuth, branch-scoped trust cues, dan responsive mobile hero.
- [x] Aset hero gudang material tersimpan melalui Managed Storage dan direferensikan dari login page.

## Selesai pada hardening transactional MVP-2
- [x] `sales.post` memeriksa saldo `stockLedger` per warehouse/product sebelum membuat stock-out dan menolak saldo negatif.
- [x] Branch access guard berbasis `userBranchAccess` diterapkan pada mutasi sales, purchasing, goods receipt, dan delivery; admin tetap dapat mengakses seluruh cabang.
- [x] API `purchasing.createOrder` membuat PO dan item dalam transaction boundary serta menulis audit log.
- [x] API `purchasing.receive` mendukung partial goods receipt, stock-in ledger, status PO partial/closed, AP per penerimaan, dan audit log.
- [x] API `delivery.create` dan `delivery.transition` menerapkan state machine delivery serta audit log.
- [x] Migration `0003_peaceful_firebrand.sql` menambahkan goods receipts, receipt items, dan user branch access.
- [x] Unit tests untuk stock availability, partial receipt completion, dan delivery transition ditambahkan.

## Selesai pada MVP-3 — Inventory Core
- [x] Migration `0004_oval_stark_industries.sql` menambahkan stock transfer, transfer items, reservation, stock opname, dan opname items.
- [x] Seed command idempotent `pnpm db:seed` membuat company demo, cabang, gudang, master produk, pricing, customer, supplier, dan opening stock.
- [x] `inventory.createTransfer`, `dispatchTransfer`, dan `receiveTransfer` menerapkan alur draft → in-transit → received dengan stock ledger out/in dan branch authorization.
- [x] `inventory.reserve` dan `releaseReservation` mengunci saldo tersedia; `sales.post` serta transfer menggunakan saldo setelah reservation aktif.
- [x] `inventory.createOpname` dan `postOpname` menyimpan snapshot sistem, menghitung selisih, dan menulis adjustment ledger secara atomic.
- [x] Dashboard summary mulai menggunakan aggregate database-backed dengan fallback demo saat database tidak tersedia.
- [x] Unit tests transaction rules mencakup stock availability, partial receipt, delivery transition, dan transfer in-transit.

## Selesai pada MVP-4 — Database-backed POS & Inventory UI
- [x] Migration `0005_silent_valeria_richards.sql` menambahkan `products.minStock`.
- [x] `catalog.products` mengembalikan kategori, unit, price list, saldo ledger per warehouse, HPP snapshot, dan minimum stock.
- [x] POS product browser memakai katalog database, pencarian server-side, kategori dinamis, stock guard, dan fallback demo.
- [x] POS checkout menjalankan `sales.createDraft` lalu `sales.post` dengan context company/branch/warehouse dan menampilkan error posting.
- [x] `inventory.stockCard` mengagregasi saldo dan nilai stok dari stock ledger.
- [x] Inventory workspace memakai stock card database, pencarian, KPI SKU sehat, nilai stok, dan indikator restock.
- [x] `pnpm db:seed` memperbarui minimum stock demo secara idempotent.

## Selesai pada MVP-5 — Context, Promo & Reports
- [x] Migration `0006_parched_black_widow.sql` menambahkan tabel `promotions` dan relasi `sales.promotionId`.
- [x] `catalog.contexts` menyediakan daftar company, branch, dan warehouse aktif dengan filter `userBranchAccess` untuk user non-admin.
- [x] Operational context provider menyimpan pilihan aktif di local storage dan dipakai oleh sidebar, POS, Inventory, dan Reports.
- [x] POS mendukung pemilihan promo aktif, diskon percentage/fixed, minimum subtotal, dan validasi promo server-side sebelum draft sale dibuat.
- [x] `promotions.list` dan `promotions.create` tersedia untuk membaca dan mengelola promo; promo demo `DEMO5` tersedia melalui seed idempotent.
- [x] `reports.dailySales` menyediakan rekap transaksi, penjualan, diskon, dan gross profit per hari.
- [x] `reports.stockMovements` menyediakan mutasi stock ledger per branch/warehouse dengan produk, tipe movement, quantity, dan nilai.

## Selesai pada MVP-6 — RBAC Role & Permission
- [x] Migration `0007_tricky_luke_cage.sql` menambahkan permission catalog, company-scoped roles, role-permission mapping, dan user-role assignment.
- [x] Seed idempotent memastikan permission `dashboard`, `pos`, `inventory`, `purchasing`, `delivery`, `finance`, `reports`, dan `users` tersedia beserta role owner, manager, cashier, dan warehouse.
- [x] `access.permissions`, `access.roles`, `access.users`, `access.createRole`, `access.setRolePermissions`, dan `access.assignRole` tersedia dengan permission check `users.manage` untuk mutasi.
- [x] Role API menghitung jumlah user, assignment mencegah role/branch lintas company, dan daftar user dideduplikasi.
- [x] Settings workspace menyediakan daftar role, pembuatan role, checkbox permission, serta assignment user ke branch aktif.
- [x] Promo management mulai dilindungi oleh permission `sales.discount.manage`; admin tetap memiliki bypass permission.

## Selesai pada MVP-7 — Login IAM & Role Matrix
- [x] `auth.iam` mengembalikan role aktif, company/branch scope, dan permission efektif untuk user login; admin memiliki wildcard permission.
- [x] Seed mengikuti role matrix awal: Owner, Admin, Manager Cabang, Kasir, Gudang, Finance, dan Sales/Delivery.
- [x] Permission memakai action-based code seperti `sale.create`, `sale.post`, `inventory.adjust`, `finance.allocate_payment`, `delivery.picking`, dan `reports.branch`.
- [x] Operational context mengikuti company/branch scope dari role assignment IAM, dengan fallback ke `userBranchAccess` untuk user legacy.
- [x] Branch authorization menerima role assignment scoped sebagai sumber akses yang valid, tanpa menghapus guard warehouse yang sudah ada.
- [x] Sidebar menyaring modul berdasarkan permission user login dan menampilkan role aktif pada user menu.
- [x] Route Settings dibatasi oleh `users.manage`; mutasi sales, purchasing, inventory, delivery, promo, role, dan permission memvalidasi action serta company/branch scope IAM.
- [x] Assignment user mendukung scope global company atau branch tertentu.

## Selesai pada MVP-8 — Approval Workflow & Audit Explorer
- [x] Migration `0008_stormy_miracleman.sql` menambahkan `approvalRequests` dengan status pending/approved/rejected/cancelled, reviewer, alasan, dan catatan keputusan.
- [x] `approvals.create`, `approvals.list`, dan `approvals.decide` menerapkan company/branch scope, permission reviewer, self-review prevention, dan audit trail.
- [x] Request sensitif mendukung price override, sale reversal, inventory adjustment, purchase approval, dan discount override.
- [x] `audit.list` menyediakan audit explorer yang terfilter company, branch, entity type, dan limit.
- [x] Approval & Audit workspace tersedia pada route `/approvals` dan hanya muncul untuk role dengan `approval.review`.

## Terbuka untuk hardening lanjutan
- [x] MVP-9: Tambahkan supplier invoice, AP settlement, dan supplier payment di atas alur goods receipt; termasuk AP outstanding, partial settlement, payment allocation, payment history, audit log, dan UI Finance settlement.
- [x] MVP-10: Buat API dan UI delivery order, picking, packing, surat jalan, driver, vehicle, partial delivery, dan delivery history dengan branch authorization serta audit event.
- [x] MVP-11: Terapkan permission action-based dan branch isolation pada endpoint mutasi; reservation dan approval request memiliki action permission khusus, serta validasi company–branch dan warehouse–branch terpusat.
- [ ] Implementasikan reports dari database, export CSV/PDF, dan rekonsiliasi stok/AR/AP.
- [ ] Tambahkan unit/integration/API tests untuk domain invariants dari `docs/TESTING_STRATEGY.md`.
- [ ] Konfirmasi provider QRIS/payment, pajak/invoice, dan HPP sebelum production hardening.

# Hasil Praktikum Modul 12 — Testing & Optimisasi Performa

Dokumentasi hasil pengerjaan dan pengujian praktikum Pemrograman Web **Modul 12** pada project **Inventaris Toko** (`inventaris-be`).

- **NIM**: 103122400047
- **Mata Kuliah**: Pemrograman Web
- **Modul**: Modul 12 (Testing + Optimisasi Performa)

---

### Bab 1 — Persiapan & Baseline

Menjalankan `npm test` pada kondisi awal sebelum menambahkan mock `PrismaService`. Hasilnya 4 file spec gagal (`4 failed`) karena NestJS belum dapat me-resolve dependency `PrismaService`.

![Hasil Run Bab 1](./hasil-run-bab1.png)

---

### Bab 2 — Unit Test Service (Mock PrismaService)

Membuat unit test untuk `CategoriesService` (11 test) dan `ProductsService` (13 test) dengan memalsukan `PrismaService` menggunakan `vi.fn()`.
- `npm test -- service`: **24 passed**
- `npm test`: **24 passed, 2 failed** (2 spec controller belum diperbaiki)

![Hasil Run Bab 2](./hasil-run-bab2.png)

---

### Bab 3 — Unit Test AuthService & Controller

Menambahkan unit test `AuthService` (5 test dengan `bcrypt` asli) serta memperbaiki spec `CategoriesController` dan `ProductsController` (masing-masing 4 test termasuk pengecekan `JwtAuthGuard`).
- `npm test`: **5 file, 37 passed**
- `npx tsc --noEmit` & `npm run lint`: **0 error**

![Hasil Run Bab 3](./hasil-run-bab3.png)

---

### Bab 4 — E2E Test dengan Supertest

Menjalankan `npm run test:e2e` untuk menguji alur endpoint HTTP secara menyeluruh (`401`, register, login, validasi `400`, duplikat `409`, CRUD, dan `404`) langsung terhadap PostgreSQL lokal.
- Hasil: **2 file, 26 passed**

![Hasil Run Bab 4](./hasil-run-bab4.png)

---

### Bab 5 — Coverage

Menambahkan konfigurasi coverage `v8` pada `vitest.config.ts` lalu menjalankan `npm run test:cov`.
- Hasil: **37 passed**, coverage keseluruhan **55.4% Stmts**, dengan service utama (`auth.service.ts`, `categories.service.ts`, `products.service.ts`) mencapai **100% Stmts**.

![Hasil Run Bab 5](./hasil-run-bab5.png)

---

### Bab 6 — Optimisasi Query (Filter Database & Pagination)

Memindahkan filter `lowStock` ke level database (`prisma.product.fields.minStock`) dan menambahkan pagination `skip`/`take` (`DEFAULT_TAKE = 20`, maksimal `100`).
- `npm test`: **37 passed**
- `npm run test:e2e`: **32 passed** (+6 test pagination)

![Hasil Run Bab 6](./hasil-run-bab6.png)

---

### Bab 7 — Index Database lewat Migrasi Prisma

Menambahkan `@@index([categoryId])` dan `@@index([createdAt])` pada model `Product` melalui `npx prisma migrate dev --name add_product_indexes`, lalu memverifikasi daftar index di pgAdmin 4 serta menjalankan ulang seluruh test.

**1. Migrasi, `migration.sql`, dan uji ulang di terminal (`37 unit` & `32 E2E passed`):**

![Hasil Run Bab 7 Terminal](./hasil-run-bab7-terminal.png)

**2. Daftar index tabel `products` di pgAdmin 4 (`pg_indexes`):**

![Hasil Run Bab 7 pgAdmin](./hasil-run-bab7-pgAdmin.png)

---

### Bab 8 — Pembuktian Dampak Index (`EXPLAIN ANALYZE`)

Menguji performa query `SELECT count(*) FROM bench.products WHERE "categoryId" = 'cat-3';` pada 200.000 data contoh sebelum dan sesudah index dibuat.

**1. Sebelum Index** — menggunakan `Parallel Seq Scan` dengan waktu eksekusi **46.981 ms**:

![Hasil Run Bab 8 Sebelum Index](./hasil-run-bab9-sebelumIndex.png)

**2. Sesudah Index** — beralih ke `Index Only Scan using "products_categoryId_idx"` dengan waktu eksekusi **1.432 ms** (~33x lebih cepat):

![Hasil Run Bab 8 Sesudah Index](./hasil-run-bab8-sesudahIndex.png)

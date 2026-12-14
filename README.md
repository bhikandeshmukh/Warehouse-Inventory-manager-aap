<div align="center">

# 🏭 Warehouse Inventory Manager

**A native Android warehouse-inventory app — barcode scanning, offline-first storage and Supabase sync for inward, transfer and outward stock movements.**

<br/>

<img src="https://img.shields.io/badge/Android-1e293b?style=for-the-badge&logo=android&logoColor=38bdf8" alt="Android" />
<img src="https://img.shields.io/badge/Kotlin-1e293b?style=for-the-badge&logo=kotlin&logoColor=38bdf8" alt="Kotlin" />
<img src="https://img.shields.io/badge/Compose-1e293b?style=for-the-badge&logo=jetpackcompose&logoColor=38bdf8" alt="Jetpack Compose" />
<img src="https://img.shields.io/badge/Supabase-1e293b?style=for-the-badge&logo=supabase&logoColor=38bdf8" alt="Supabase" />

</div>

---

## ✨ Overview

A runnable Phase-1 foundation that compiles and launches into a login → dashboard flow, scans barcodes with ML Kit, and persists inventory in Room. The core business screens (Inward / Transfer / Outward / Reports) are scaffolded with clear TODOs that wire into a fully implemented repository.

### ✅ Done
- Gradle build with Compose, Room, Hilt, CameraX, ML Kit, WorkManager, Ktor, Apache POI and DataStore
- Data layer: Room entities (`bins`, `skus`, `inventory`, `stock_movements`) with FKs/indices, DAOs and `AppDatabase`
- `InventoryRepository` — transactional `stockIn` / `stockOut` / `transfer` with audit logging (`@Transaction` blocks)
- Barcode scanner (ML Kit + CameraX, debounced) with permission flow
- Login + session (`SessionManager` via DataStore, `AuthRepository` with a demo mode)
- Dashboard with operation tiles and a one-shot "pending sync" trigger
- Working search screen (scan or type a SKU/BIN for per-bin totals)
- Sync layer: `SyncWorker` (batched upload) and `SyncManager` (periodic + one-shot with back-off)

### 🚧 Stubs to flesh out
- `ui/inward/StockInwardScreen.kt`, `ui/transfer/StockTransferScreen.kt`, `ui/outward/StockOutwardScreen.kt`
- `ui/reports/ReportsScreen.kt` — wire Apache POI Excel export / import

The repository methods these screens call are already implemented as single transactional calls.

---

## 🛠️ Tech stack

<p align="center">
  <img src="https://skillicons.dev/icons?i=kotlin,androidstudio,supabase&theme=dark" alt="Stack" />
</p>
---

<div align="center">

<sub>Built by <b>Bhikan Deshmukh</b> — AI agents · e-commerce automation · dashboards · apps</sub>

<br/><br/>

<a href="mailto:thebhikandeshmukh@gmail.com"><img src="https://img.shields.io/badge/Email-1e293b?style=for-the-badge&logo=gmail&logoColor=38bdf8" alt="Email" /></a>
<a href="https://www.linkedin.com/in/bhikanbeshmukh/"><img src="https://img.shields.io/badge/LinkedIn-1e293b?style=for-the-badge&logo=linkedin&logoColor=38bdf8" alt="LinkedIn" /></a>
<a href="https://t.me/bhikan_deshmukh"><img src="https://img.shields.io/badge/Telegram-1e293b?style=for-the-badge&logo=telegram&logoColor=38bdf8" alt="Telegram" /></a>
<a href="https://github.com/bhikandeshmukh"><img src="https://img.shields.io/badge/GitHub-1e293b?style=for-the-badge&logo=github&logoColor=38bdf8" alt="GitHub" /></a>

</div>

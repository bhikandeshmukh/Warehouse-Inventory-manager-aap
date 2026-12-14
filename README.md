<p align="center"><img src="assets/header.svg" width="100%" alt="Warehouse Inventory Manager — A native Android warehouse-inventory app — barcode scanning, offline-first storage and Supabase sync for inward, transfer and outward stock movements." /></p>

<div align="center">

**A native Android warehouse-inventory app — barcode scanning, offline-first storage and Supabase sync for inward, transfer and outward stock movements.**

<br/>

<img src="https://img.shields.io/badge/Android-ea580c?style=for-the-badge&logo=android&logoColor=fff7ed" alt="Android" />
<img src="https://img.shields.io/badge/Kotlin-ea580c?style=for-the-badge&logo=kotlin&logoColor=fff7ed" alt="Kotlin" />
<img src="https://img.shields.io/badge/Compose-ea580c?style=for-the-badge&logo=jetpackcompose&logoColor=fff7ed" alt="Jetpack Compose" />
<img src="https://img.shields.io/badge/Supabase-ea580c?style=for-the-badge&logo=supabase&logoColor=fff7ed" alt="Supabase" />

</div>

<img src="assets/divider.svg" width="100%" alt="" />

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

<img src="assets/divider.svg" width="100%" alt="" />

## 🛠️ Tech stack

<p align="center">
  <img src="https://skillicons.dev/icons?i=kotlin,androidstudio,supabase&theme=light" alt="Stack" />
</p>

<p align="center"><img src="assets/footer.svg" width="100%" alt="" /></p>

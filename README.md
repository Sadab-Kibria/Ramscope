# RAMScope — Linux Physical RAM Visualization & Reservation System

RAMScope is a **three-layer Linux physical-memory inspection, visualization, and allocation system** that exposes the hardware physical-memory layer (4 KB Page Frame Numbers / PFNs) normally hidden behind virtual memory — and allows locking real physical RAM blocks for target applications directly through a custom Linux Kernel Module (`/dev/ramscope`).

> **Detailed Project Docs:**
> - [**System Architecture & Data Flows (`Architecture.md`)**](./Architecture.md)
> - [**Complete Setup & Run Guide — Native Linux, VirtualBox VM & WSL2 (`Runguide_for_allocation_branch.md`)**](./Runguide_for_allocation_branch.md)

---

## Architecture Overview

```text
                        Linux Physical RAM (4 KB PFNs)
                                      │
                                      ▼
       ┌──────────────────────────────┴──────────────────────────────┐
       ▼                                                             ▼
RAMScope Kernel Module (C)                               Linux /proc Subsystems
(/dev/ramscope — ioctl + read)            (/proc/meminfo, /proc/iomem, /proc/kpageflags,
 • struct page / folio inspection          /proc/kpagecount, /proc/<pid>/pagemap, smaps)
 • OS-wide physical RAM locking
       │                                                             │
       └──────────────────────────────┬──────────────────────────────┘
                                      ▼
                            Python FastAPI Backend
          (RAM Service, Page Service, Process Service, Reservation Service)
                                      │
                            REST API + WebSocket (/ws/live)
                                      │
                                      ▼
                       Next.js 16 + React 19 Frontend
       (2D HTML5 Canvas Map, Go-to-PFN & Pan/Zoom, Process & PFN Modals,
                      Physical RAM Reservation Controls)
```

---

## Key Features

### 1. Custom Linux Kernel Module (`kernel/ramscope.ko` → `/dev/ramscope`)
- **Direct Hardware PFN Inspection:** Validates online RAM frames safely with `pfn_to_online_page()`, extracts kernel `refcount`, `mapcount`, and `struct folio` page flags (`KPF_*`), and classifies every 4 KB frame (`FREE`, `USED`, `KERNEL`, `RESERVED`, `ALLOCATED`, `INVALID`).
- **True OS-Wide Physical Memory Reservation:** Locks real physical pages via `alloc_pages_exact()` (merging adjacent 4 MB blocks into contiguous physical ranges when available) so **no other Linux process or kernel subsystem can use them** until released.
- **Built-In OS Safety Guards:** Enforces a `512 MB` per-request cap, a `50%` total RAM cap, and always keeps at least `20%` of system RAM available (`__GFP_NORETRY`) so reservations never starve Linux or trigger the OOM killer. Automatically frees all locked pages on `RAMSCOPE_IOC_RELEASE` or `rmmod`.
- **CLI Self-Test & Device Report:** Includes `test_ioctl` (`self-test`, `info`, `inspect`, `reserve`, `release`, `list`) and human-readable `cat /dev/ramscope`.

### 2. Interactive 2D Physical Memory Dashboard
- **Real-Time Telemetry Overview:** Live WebSocket updates every `1.5s` for Total, Used, Available, Free, Slab, Page Cache, Project-Reserved RAM, Page Size, Total Pages, and Max PFN.
- **Scalable HTML5 2D Canvas Grid:** Color-coded physical address map (**Blue** Used, **Green** Free, **Amber** Kernel, **Cyan** Project-Allocated, **Purple** Mixed, **Slate** Reserved/Hole, **Rose** Process Highlight) with `128 / 256 / 512 / 1024` block resolutions.
- **Navigation & Inspection Controls:** **Go to PFN** jump box (decimal or `0x` hex), **Left / Right (`◀` / `▶`) Pan** buttons, **Zoom (`1x` – `1024x`)**, state filters, hover tooltips, and click-to-inspect **Page Detail Modal** (`Ref Count`, `Map Count`, raw & decoded kernel flags, owner processes).
- **Process Virtual → Physical Mapping:** Tracks live processes (`RSS`, `PSS`, `VSZ`), translates virtual addresses to physical PFNs via `/proc/<pid>/pagemap`, and highlights any process's exact physical frames on the 2D canvas.
- **Physical RAM Allocation & Release Panel:** Reserve `4 MB – 512 MB` for any application label, jump directly to the locked PFN range on the map, and release memory back to Linux in one click.

### 3. Three-Tier Fault-Tolerant Operating Modes
1. **Tier 1 (Full Hardware Mode — Recommended):** Linux + `ramscope.ko` loaded + Backend with `sudo` → full hardware PFN inspection, kernel `refCount`, Virtual→Physical mapping, and real OS-wide RAM locking.
2. **Tier 2 (Privileged `/proc` Fallback):** Linux + Backend with `sudo` (without `ramscope.ko`) → real physical map & process mapping via `/proc/kpageflags` and `pagemap`.
3. **Tier 3 (Unprivileged Mode):** Standard user or Windows dev preview → live global RAM metrics and process table via `/proc/meminfo` / `psutil`.

---

## Quick Start (Linux)

> For full step-by-step instructions across **Native/Dual-Boot Linux**, **Windows + VirtualBox VM (`sf_Ramscope`)**, and **Windows + WSL2** (including BIOS Secure Boot & permissions), see **[`Runguide_for_allocation_branch.md`](./Runguide_for_allocation_branch.md)**.

### 1. Build, Load & Verify the Kernel Module
*(On native/dual-boot Linux, ensure **UEFI Secure Boot** is disabled in BIOS first so `insmod` is permitted).*
```bash
cd kernel
make clean && make && make test
sudo insmod ramscope.ko

# Verify /dev/ramscope and run the 32 MB physical lock/release self-test
ls -l /dev/ramscope
sudo ./test_ioctl
cat /dev/ramscope
```

### 2. Start the FastAPI Backend (Terminal 1)
```bash
cd backend
python3 -m venv venv
source venv/bin/activate
pip install -r requirements.txt
deactivate

# Run with sudo for full /dev/ramscope + /proc/kpageflags + pagemap access
sudo ./venv/bin/python -m uvicorn app.main:app --host 0.0.0.0 --port 8000 --reload
```
Interactive Swagger API docs: `http://localhost:8000/docs`

### 3. Start the Next.js Frontend (Terminal 2 — Requires Node.js >= 20.9)
```bash
npm install
npm run dev
```
Open **`http://localhost:3000`** in your browser.

*(Optional: customize the backend URL in `.env.local` via `NEXT_PUBLIC_API_URL=http://127.0.0.1:8000`).*

### 4. Clean Shutdown
Press `Ctrl + C` in both terminals, then unload the kernel module (frees any remaining reservations):
```bash
sudo rmmod ramscope
```

---

## API Endpoints Reference

| Method | Endpoint | Description |
|---|---|---|
| `GET` | `/` | Root health status and privilege summary. |
| `GET` | `/docs` | OpenAPI / Swagger interactive API documentation. |
| `GET` | `/api/status` | Reports Linux platform status, root privileges, and `/dev/ramscope` driver status. |
| `GET` | `/api/ram` | Global physical RAM metrics (`totalBytes`, `usedBytes`, `availableBytes`, `allocatedBytes`, `pageSize`, `totalPages`, `maxPfn`). |
| `GET` | `/api/pages` | Aggregated physical RAM page map (`start_pfn`, `count`, `resolution=128..4096`). |
| `GET` | `/api/page/{pfn}` | Detailed metadata for a single PFN (`refCount`, `mapCount`, `KPF_*` flags, owner processes). |
| `GET` | `/api/processes` | Active OS processes (`RSS`, `PSS`, `VSZ`) plus tracked RAMScope allocations. |
| `GET` | `/api/process/{pid}` | Memory summary for a specific PID. |
| `GET` | `/api/process/{pid}/pages` | Virtual-to-physical PFN mappings for a PID (or locked PFNs for a reservation). |
| `POST` | `/api/reserve` | Lock physical RAM via `/dev/ramscope` for an application label and size (`sizeMb` / `sizeBytes`). |
| `POST` | `/api/release` | Release a locked reservation back to Linux by `regionId`. |
| `GET` | `/api/reservations` | List all active physical memory reservations and their locked PFN ranges. |
| `WS` | `/ws/live` | Real-time WebSocket stream pushing RAM and privilege updates every 1.5 seconds. |

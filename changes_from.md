# Changes from `main` to `allocation` Branch (`changes_from.md`)

This document summarizes everything that is different in the current **`allocation`** branch compared to the **`main`** branch:
1. **High-Level Overview & Commit History**
2. **New Features & Key Differences from `main`**
3. **Newly Added Files & Their Responsibilities**
4. **Modified Files Summary (Layer by Layer)**
5. **Uncommitted & Untracked Local Files (Working Tree Status)**

---

## 1. High-Level Overview (`main` → `allocation`)

- **Base branch:** `main`
- **Current branch:** `allocation`
- **Commits ahead of `main`:** `3` commits
- **Committed Diff Stats (`main...HEAD`):** `29` files changed (`8` newly added files, `21` modified files), `+3,684` insertions / `-340` deletions.

### Commit History on `allocation`
| Commit | Summary |
|---|---|
| `a3fc50a` | **Add physical RAM allocation & reservation system across kernel, backend, and frontend** — Introduced the end-to-end physical memory reservation/deallocation feature (`ReservationService`, `ReservationPanel`, new kernel ioctls, REST API endpoints, and cyan `allocated` visualization). |
| `c70db75` | **Fixed Linux 6.8/7.0 kernel module build, true OS memory locking, Python ioctl ABI, and PFN map controls** — Upgraded the kernel module to truly lock real OS pages via `alloc_pages_exact()`, fixed Linux 6.8/7.0 `struct folio` compatibility, fixed Python's `_IOC()` bit-shift bug, added `RAMSCOPE_IOC_GET_REGION_RANGES`, added Go-to-PFN & Pan controls in `RamCanvas`, and added `RunguideN.md` & `kernel/.gitattributes`. |
| `ebc60eb` | **Added architecture** — Added `Architecture.md` with Mermaid architecture diagram, folder layout, end-to-end data flows, and binary ABI reference. |

---

## 2. What Is Different & What New Features Were Added?

On `main`, RAMScope was a **read-only** physical RAM viewer and process page inspector.  
The `allocation` branch turns it into a **read-write physical memory inspection & real OS-level RAM reservation system**, plus major kernel/ABI fixes and map navigation upgrades:

### A. Real OS-Level Physical RAM Allocation & Reservation (Kernel Space)
- **True Physical Memory Locking (`kernel/ramscope.c`):** Added a real reservation engine using Linux's `alloc_pages_exact()` / `free_pages_exact()` (with `GFP_KERNEL | __GFP_NORETRY | __GFP_NOWARN | __GFP_ZERO`). Reserved pages are genuinely removed from Linux's free memory pool (immediately visible in `free -m` and `/proc/meminfo`) so no other process or kernel subsystem can use them until released or `rmmod`.
- **Contiguous Block Merging:** Allocates in up to 4 MB chunks (`BIG_CHUNK_PAGES = 1024`) into a PFN-sorted pool, merges adjacent physical chunks into a single unbroken range whenever possible, and returns unused pool blocks.
- **Built-in OS Safety Guards:**
  - Maximum `32` simultaneous reservations (`RAMSCOPE_MAX_RESERVATIONS`).
  - Maximum `512 MB` per single request (`MAX_RESERVATION_BYTES`).
  - Maximum `50%` of total RAM across all reservations (`MAX_TOTAL_PERCENT`).
  - Always preserves at least `20%` of system RAM available (`KEEP_AVAILABLE_PERCENT`) to prevent OOM-killer / OS starvation.
- **4 New Kernel IOCTL Commands (`kernel/ramscope.h`):**
  - `RAMSCOPE_IOC_RESERVE` — Reserve and lock physical pages for an application label.
  - `RAMSCOPE_IOC_RELEASE` — Free a locked region back to Linux by `region_id`.
  - `RAMSCOPE_IOC_LIST_RESERVATIONS` — List all active reservations (up to 32).
  - `RAMSCOPE_IOC_GET_REGION_RANGES` — Retrieve exact physical `(start_pfn, page_count)` spans of a reservation.
- **New Page Status (`RAMSCOPE_PAGE_STATUS_ALLOCATED = 5`):** Pages locked by RAMScope are explicitly tagged as `allocated`.
- **Linux 6.8 / 7.0 Kernel Compatibility:** Updated `kernel/ramscope.c` to safely inspect `struct folio` (`folio_test_*`), validate hardware holes via `pfn_to_online_page()`, add human-readable `cat /dev/ramscope` (`read()`), serialize access with `DEFINE_MUTEX`, and avoid soft-lockups via `cond_resched()`.

### B. Backend Reservation API, Kernel ABI Fixes & Exact Map Overlay
- **3 New REST Endpoints (`backend/app/api/router.py`):**
  - `POST /api/reserve` — Validates label & size (`1 B – 512 MB`) and reserves physical RAM.
  - `POST /api/release` — Deallocates a reserved region by `regionId`.
  - `GET /api/reservations` — Returns all active reservations with their exact `ranges`.
- **Singleton Reservation Coordinator (`backend/app/services/reservation_service.py`):** Routes requests to `/dev/ramscope` whenever the kernel module is loaded (raising `KernelReservationError` → HTTP 400 on kernel refusal, never faking success). Falls back to safe in-memory simulation only when `/dev/ramscope` is not loaded.
- **Critical Python IOCTL ABI Fix (`backend/app/linux/kernel_module.py`):**
  - Fixed `_IOC()` bit-shift order to match standard Linux `<uapi/asm-generic/ioctl.h>` (`nr` bits 0–7, `type` bits 8–15, `size` bits 16–29, `dir` bits 30–31). On `main`, the shifted positions were swapped.
  - Opened `/dev/ramscope` with `buffering=0` (unbuffered I/O) and added `ctypes` structures & methods for reserve, release, list, and region ranges.
- **Exact Allocation Overlay & Kernel-Driven Map Sampling (`backend/app/services/page_service.py`):**
  - Uses `/dev/ramscope` (`_summarize_block_via_kmod`) for exact/sampled PFN blocks even without `/proc/kpageflags`.
  - Overlays exact locked `PfnRangeSpan` ranges onto 2D map buckets so project-allocated blocks are never missed by wide-range sampling.
  - Supports single-PFN lookup of reserved pages (tagged `isAllocated`, `allocatedBy`, linked to `pid = -region_id`).
- **Reservations Tracked in Process Table & RAM Telemetry:**
  - `backend/app/services/process_service.py` exposes active reservations as tracked pseudo-processes (`pid = -region_id`, e.g., `MyApp [Allocated #1]`), allowing them to be inspected and highlighted on the 2D RAM map just like OS processes.
  - `backend/app/services/ram_service.py` adds `allocatedBytes` to global RAM telemetry.

### C. Frontend Reservation UI, Map Navigation & Visual Indicators
- **New Reservation Panel (`components/ReservationPanel.tsx`):** Full interactive dashboard widget with application name input, MB input (`1–512 MB`), quick size presets (`4 MB` to `256 MB`), running-process quick-pickers, active reservations table (Region ID, App, Size/Pages, PFN Range & block count, Physical Hex Address), **Locate on Map**, and **Release** buttons.
- **Enhanced 2D RAM Canvas (`components/RamCanvas.tsx`):**
  - New **Cyan (`#0891b2`)** color & legend entry for `Allocated (Project)` blocks, plus updated `Mixed` (Purple) and `Reserved / Hole` (Slate) legend badges.
  - **Pan Left (`◀`) / Pan Right (`▶`)** controls for scrolling across physical PFN space while zoomed in.
  - **Go to PFN** direct jump input box.
  - Improved zoom calculation based on `maxPfnSpan` and hover tooltip showing `Allocated` page counts.
- **Updated Dashboard Components:**
  - `components/FilterBar.tsx` — Added **Allocated**, **Mixed**, and **Reserved** filter buttons (replacing `Unknown / Other`).
  - `components/SummaryCards.tsx` — Displays project-reserved RAM (`+X reserved`) in the Used RAM card and adds a dedicated Cyan segment to the stacked RAM bar.
  - `components/PageDetailModal.tsx` — Shows `Ref Count`, cyan `ALLOCATED` badge, and an allocation owner banner when inspecting a reserved PFN.
  - `components/ProcessTable.tsx` — Highlights allocated reservation rows with a cyan indicator and `Region #N` badge.
  - `components/Header.tsx` & `components/PrivilegeBanner.tsx` — Fixed camelCase/snake_case property handling and displays `Kernel Driver Access` when `/dev/ramscope` is loaded without root.

### D. Expanded C CLI Self-Test Tool (`kernel/test_ioctl.c`)
- Rewritten into a full multi-command CLI utility supporting:
  - `sudo ./test_ioctl` (full automated 32 MB reserve → verify locked → release self-test)
  - `info`, `inspect <pfn> [count]`, `reserve <MB> <label>`, `release <id>`, and `list`
  - Human-readable `errno` explanations (`ENOMEM`, `ENOSPC`, `EINVAL`, `ENOENT`, `EACCES`).

---

## 3. Newly Added Files & What Each File Does

### A. Committed New Files (Part of `allocation` Branch)

| File | Category | Role / Purpose |
|---|---|---|
| `backend/app/services/reservation_service.py` | Backend Service | Singleton coordinator (`ReservationService`) managing physical memory reservations (`reserve`, `release`, `list_reservations`, `get_reservation_for_pfn`). Uses `/dev/ramscope` when loaded (propagating real kernel errors) and provides a safe software simulation fallback with a 20% OS RAM margin only when the kernel module is absent. |
| `components/ReservationPanel.tsx` | Frontend Component | Interactive React UI panel ("Physical RAM Allocation & Reservation") allowing users to enter an app name, pick quick MB presets (`4–256 MB`) or running processes, submit `POST /api/reserve`, view all active reservations with PFN ranges & physical addresses, jump directly to any region on the 2D map (**Locate**), and release regions (`POST /api/release`). |
| `Architecture.md` | Documentation | Complete system architecture guide featuring a 3-layer Mermaid diagram (Next.js → FastAPI → Linux Kernel), full repository layout, entry points, 5 end-to-end data flows, Kernel↔Backend binary ABI table, 3-tier operating modes, and kernel safety guarantees. |
| `RunguideN.md` | Documentation | Step-by-step Linux execution guide covering: (1) first-time Ubuntu VirtualBox VM setup from `/media/sf_Ramscope`, (2) a fast `rsync` workflow (`~/sync.sh`) to sync Windows edits without reinstalling packages, and (3) running on native / dual-boot bare-metal Linux (including Secure Boot guidance). |
| `kernel/.gitattributes` | Git / Build Config | Enforces Unix LF (`eol=lf`) line endings for `Makefile`, `*.c`, and `*.h` inside `kernel/` so editing on Windows never breaks Linux Kbuild or GCC compilation. |
| `RAMScope_Project_Report.pdf` | Project Deliverable | Formal project report PDF document (`~609 KB`) added to the repository. |
| `RAMScope_Project_Specification.docx` | Project Deliverable | Formal project specification Word document (`~45 KB`) added to the repository. |
| `backend/app/linux/__pycache__/kernel_module.cpython-312.pyc` | Build Artifact *(accidental)* | Compiled Python 3.12 bytecode cache file accidentally committed in `c70db75` (can be safely removed from git tracking and ignored via `.gitignore`). |

---

## 4. Modified Files Summary (`main` → `allocation`)

| Layer | File | Key Changes from `main` |
|---|---|---|
| **Kernel** | `kernel/ramscope.h` | Added `RAMSCOPE_PAGE_STATUS_ALLOCATED`, `RAMSCOPE_MAX_RESERVATIONS`, `RAMSCOPE_LABEL_LEN`, 6 reservation/range structs, 4 new `ioctl` macros, and `__user` user-space guard. |
| **Kernel** | `kernel/ramscope.c` | Major rewrite (`+1000+` lines): real `alloc_pages_exact()`/`free_pages_exact()` reservation engine, contiguous chunk pooling & merging, safety limits (`512 MB` / `50%` / `20%`), Linux 6.8/7.0 `struct folio` inspection, `read()` text report, mutex locking, and `cond_resched()`. |
| **Kernel** | `kernel/test_ioctl.c` | Upgraded from a minimal probe into a full CLI tester (`self-test`, `info`, `inspect`, `reserve`, `release`, `list`) with `MemAvailable` verification and friendly `errno` hints. |
| **Kernel** | `kernel/Makefile` | Fixed `test` target dependency (`test_ioctl.c ramscope.h`) and switched to `$(CC) -O2 -Wall -Wextra`. |
| **Backend** | `backend/app/api/router.py` | Added `POST /api/reserve`, `POST /api/release`, `GET /api/reservations`; updated `/api/process/{pid}/pages` to allow negative pseudo-PIDs (for inspecting reserved regions). |
| **Backend** | `backend/app/linux/kernel_module.py` | Fixed `_IOC()` bit-shift ABI bug; added `buffering=0`, `KernelReservationError`, 6 `ctypes` reservation/range structs, and `reserve_memory()`, `release_memory()`, `list_reservations()`, `get_region_ranges()` methods. |
| **Backend** | `backend/app/models/ram.py` | Added `allocatedBytes`, `allocatedCount`, `isAllocated`, `allocatedBy`, `refCount`, and 6 Pydantic models (`PfnRangeSpan`, `ReserveRequest`, `ReserveResponse`, `ReleaseRequest`, `ReleaseResponse`, `ReservationItem`). |
| **Backend** | `backend/app/services/ram_service.py` | Queries `ReservationService` to include total `allocated_bytes` in global RAM info. |
| **Backend** | `backend/app/services/page_service.py` | Added `_summarize_block_via_kmod()`, `_overlap_allocated_pages()`, hardware `max_pfn` detection from `/dev/ramscope`, exact allocation overlays on map buckets, and reserved PFN inspection in `get_page_detail()`. |
| **Backend** | `backend/app/services/process_service.py` | Appends active reservations as tracked pseudo-processes (`pid = -region_id`) and expands their locked `ranges` in `get_process_pages()`. |
| **Frontend** | `types/ram.ts` | Added `allocated` status, `allocatedBytes`/`allocatedCount`/`isAllocated`/`allocatedBy`, and TypeScript interfaces for `ReserveRequest`, `PfnRangeSpan`, `ReserveResponse`, `ReleaseRequest`, `ReleaseResponse`, `ReservationInfo`. |
| **Frontend** | `lib/api.ts` | Added `reserveMemory()`, `releaseMemory()`, and `fetchReservations()` REST helpers. |
| **Frontend** | `app/page.tsx` | Integrated `reservations` state, `handleReservationChanged()`, `handleLocateRange()` (auto-zooms map to reserved PFN), and mounted `<ReservationPanel />`. |
| **Frontend** | `components/RamCanvas.tsx` | Added Cyan `allocated` color & updated legend, Left/Right Pan buttons, Go-to-PFN jump input, `maxPfnSpan`-aware zoom math, and tooltip allocation counts. |
| **Frontend** | `components/FilterBar.tsx` | Added `Allocated`, `Mixed`, and `Reserved` filter tabs. |
| **Frontend** | `components/SummaryCards.tsx` | Added project-reserved RAM subtitle and Cyan bar segment in the RAM utilization bar. |
| **Frontend** | `components/PageDetailModal.tsx` | Added `Ref Count` display, cyan `allocated` badge, and allocation owner banner. |
| **Frontend** | `components/ProcessTable.tsx` | Styled reserved regions (`pid < 0`) with cyan badges and `Region #N` labels. |
| **Frontend** | `components/Header.tsx` & `components/PrivilegeBanner.tsx` | Fixed camelCase/snake_case privilege flags and recognized `/dev/ramscope` driver access. |
| **Docs** | `RUN_COMMANDS.md` | Updated paths to the current workspace (`D:\1_3_2_projects\3200\Ramscope`), expanded quick-start steps, and added Backend API docs/status URLs. |

---

## 5. Local Working Tree Notes (Uncommitted / Untracked Files)

In addition to the committed changes above, the following local changes currently exist in the working directory (not yet committed to `allocation`):

### Untracked New Files
| File | Purpose |
|---|---|
| `Code_explainer_guide.md` | Hands-on code-level study companion with a 5-day study plan and line-by-line walkthroughs of the C, Python, and TypeScript source files. |
| `RAMScope_Study_Guide.md` | Step-by-step OS concepts and RAMScope architecture study guide for viva/presentation preparation. |
| `Viva_Live_Tweaks_Guide.md` | Quick reference of safe 1–3 line live defense tweaks across Frontend, Backend, and Kernel with exact file paths, line numbers, and reload commands. |

### Uncommitted Edits
- `kernel/ramscope.c` — Added explanatory inline comments documenting `GFP` flags, `KPF_*` bit meanings, and `kvmalloc_array()`.
- `types/ram.ts` — Added a section separator comment before the reservation TypeScript interfaces.

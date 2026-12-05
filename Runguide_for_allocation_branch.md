# RAMScope (`allocation` Branch) — Complete Setup & Run Guide

This guide explains **step-by-step from A to Z** how to build, load, and run the **full RAMScope system — including the mandatory custom Linux kernel module (`ramscope.ko`)** — across every major setup:

- **Section 0:** Mandatory System Modes, BIOS Settings & Linux Permissions (What to turn **ON** and what to turn **OFF** first).
- **Scenario 1:** **Native / Dual-Boot Linux** (Running directly on real hardware — *First-Time Setup* + *Everyday Run*).
- **Scenario 2:** **Windows + VirtualBox Ubuntu VM** (Using Shared Folder or Git — *First-Time Setup* + *1-Second Update & Everyday Run*).
- **Scenario 3:** **Windows + WSL2 (Ubuntu)** (Building matching WSL2 kernel & headers so `ramscope.ko` loads cleanly — *First-Time Setup* + *Everyday Run*).
- **Section 4:** Stopping Everything Safely & Common Troubleshooting Fixes.

---

## 0. Mandatory Modes, BIOS Settings & Permissions Checklist

Because RAMScope loads a custom **Linux Kernel Module (`ramscope.ko`)** into Kernel Space and inspects/locks real physical page frames (PFNs), check these settings **before** starting:

### A. What Must Be Turned **OFF**
1. **UEFI Secure Boot → MUST BE `DISABLED` (Scenario 1: Native / Dual-Boot Linux)**
   - **Why:** When Secure Boot is ON, Linux enables *Kernel Lockdown*, which blocks loading unsigned custom kernel modules (`sudo insmod ramscope.ko` fails with `Operation not permitted` or `Key was rejected by service`).
   - **How to check inside Linux:**
     ```bash
     mokutil --sb-state
     ```
     If it prints `SecureBoot disabled` (or `EFI variables are not supported`), you are ready.
   - **How to turn it OFF:**
     1. *(Dual-boot Windows users only)*: If Windows **BitLocker** is enabled, pause/suspend BitLocker in Windows first so Windows does not ask for a recovery key.
     2. Restart your PC and press your BIOS/UEFI key (`F2`, `F10`, `F12`, `Del`, or `Esc`).
     3. Open the **Security** or **Boot** tab → set **Secure Boot = Disabled** → **Save & Exit**.
   - *(Note for VirtualBox users: Secure Boot is already OFF by default unless you manually checked "Enable Secure Boot" under VM → Settings → System → Motherboard).*

2. **Windows Fast Startup → Recommended `OFF` (Dual-Boot Users Only)**
   - In Windows: *Control Panel → Power Options → Choose what the power buttons do → Uncheck "Turn on fast startup"*. This prevents Windows from locking shared disk partitions.

---

### B. What Must Be Turned **ON** / Granted
1. **CPU Hardware Virtualization (`Intel VT-x` / `AMD-V` / `SVM`) → `ENABLED` in BIOS**
   - Required only for **Scenario 2 (VirtualBox)** and **Scenario 3 (WSL2)**. Check in Windows *Task Manager → Performance → CPU → Virtualization: Enabled*.
2. **Linux `sudo` (Root / `CAP_SYS_ADMIN`) Permission → Required at Runtime**
   - **Why:** Linux restricts hardware memory interfaces to `root`:
     - `sudo insmod` / `sudo rmmod` is required to load/unload `ramscope.ko` into the kernel.
     - Running the Python backend with `sudo` allows reading `/proc/kpageflags`, `/proc/kpagecount`, and `/proc/<pid>/pagemap` alongside `/dev/ramscope`.
3. **Character Device Permission (`/dev/ramscope` = `0666`) → Automatic**
   - When `ramscope.ko` loads, it automatically creates `/dev/ramscope` with read+write permissions (`crw-rw-rw-`) so `ioctl()` reserve/release commands work cleanly.
4. **VirtualBox Shared Folder Permission (`vboxsf` group) → Scenario 2 Only**
   - If you share your Windows folder into VirtualBox (`/media/sf_Ramscope`), VirtualBox Guest Additions must be installed and your Ubuntu user must be added to the `vboxsf` group once:
     ```bash
     sudo apt update && sudo apt install -y virtualbox-guest-utils
     sudo usermod -aG vboxsf $USER
     ```
     *(Log out and log back into Ubuntu — or reboot the VM once — after running this command).*

---

## Scenario 1: Native or Dual-Boot Linux (Original Linux PC/Laptop)

Running on native or dual-boot Ubuntu (22.04 / 24.04+) inspects and locks **100% real bare-metal physical RAM**.

### Part 1A — First-Time Setup (Do This Only Once)

#### Step 1: Verify Secure Boot Is Off & Install System Tools
```bash
# 1. Install build tools, matching kernel headers, Python venv, and check Secure Boot
sudo apt update
sudo apt install -y mokutil git build-essential linux-headers-$(uname -r) python3-venv python3-pip curl
mokutil --sb-state || true

# 2. Ensure Node.js >= 20.9 is installed (required by Next.js 16)
if ! command -v node >/dev/null || [ "$(node -v | cut -d. -f1 | tr -d 'v')" -lt 20 ]; then
  curl -fsSL https://deb.nodesource.com/setup_20.x | sudo -E bash -
  sudo apt install -y nodejs
fi
node -v && npm -v
```

#### Step 2: Clone the Repository & Switch to `allocation` Branch
```bash
git clone https://github.com/Sadab-Kibria/Ramscope.git ~/Ramscope
cd ~/Ramscope
git checkout allocation
```

#### Step 3: Compile, Load & Test the Custom Kernel Module (`ramscope.ko`)
```bash
cd ~/Ramscope/kernel
make clean
make
make test

# Load the kernel module into the Linux kernel
sudo rmmod ramscope 2>/dev/null || true
sudo insmod ramscope.ko

# Verify /dev/ramscope exists and passes the 32 MB physical lock self-test
ls -l /dev/ramscope
sudo ./test_ioctl
cat /dev/ramscope
```
*(You should see `crw-rw-rw- ... /dev/ramscope` and `SELF-TEST PASSED`).*

#### Step 4: Install Backend & Frontend Dependencies (One-Time)
```bash
# Backend Python virtual environment
cd ~/Ramscope/backend
python3 -m venv venv
source venv/bin/activate
pip install -r requirements.txt
deactivate

# Frontend Node packages
cd ~/Ramscope
npm install
```

#### Step 5: Start the Full Project (Open 2 Terminals)
- **Terminal 1 (Backend — must use `sudo`):**
  ```bash
  cd ~/Ramscope/backend
  sudo "$HOME/Ramscope/backend/venv/bin/python" -m uvicorn app.main:app --host 0.0.0.0 --port 8000 --reload
  ```
- **Terminal 2 (Frontend):**
  ```bash
  cd ~/Ramscope
  npm run dev
  ```
- Open **`http://localhost:3000`** in your browser. Verify the top-right badges say **`/dev/ramscope Active`** and **`Elevated Access (Root)`**.

---

### Part 1B — Running Again Next Time (After Reboot or `git pull`)

You **do NOT** need to re-download or reinstall anything!

#### Everyday Start (After Turning On Your PC)
Because `insmod` resets on reboot, just load `ramscope.ko` and start the two servers:
```bash
# 1. Load kernel module
sudo insmod ~/Ramscope/kernel/ramscope.ko
ls -l /dev/ramscope

# 2. Terminal 1 — Backend
cd ~/Ramscope/backend
sudo "$HOME/Ramscope/backend/venv/bin/python" -m uvicorn app.main:app --host 0.0.0.0 --port 8000 --reload

# 3. Terminal 2 — Frontend
cd ~/Ramscope
npm run dev
```

#### After Pulling New Code (`cd ~/Ramscope && git pull origin allocation`)
- **If only Python/Frontend files changed:** Nothing extra needed — just start as above.
- **If `kernel/` files changed (or Ubuntu updated its Linux kernel version after `apt upgrade`):**
  ```bash
  cd ~/Ramscope/kernel
  sudo apt install -y linux-headers-$(uname -r)   # ensures headers match if Ubuntu upgraded kernel
  make clean && make && make test
  sudo rmmod ramscope 2>/dev/null || true
  sudo insmod ramscope.ko
  ```

---

## Scenario 2: Windows + VirtualBox Linux VM (Recommended for Windows PCs)

In this setup, Ubuntu (22.04 / 24.04+) runs inside **Oracle VirtualBox** on Windows (give the VM at least **4 GB RAM**, **2+ CPU cores**, and **35 GB+ disk**).
Suppose you shared your Windows `Ramscope` project folder in VirtualBox Settings → Shared Folders as **`sf_Ramscope`** (with **Auto-mount** checked → mounts at `/media/sf_Ramscope`), and you have **not** created `~/Ramscope` inside Ubuntu yet.

### Part 2A — First-Time Setup (Do This Only Once)

#### Step 1: Enable Shared Folder Access (One-Time)
```bash
ls /media/sf_Ramscope
```
- If `/media/sf_Ramscope` does not exist yet or says **`Permission denied`**, install Guest Additions support, add your user to `vboxsf`, and **reboot the VM once**:
  ```bash
  sudo apt update
  sudo apt install -y virtualbox-guest-utils
  sudo usermod -aG vboxsf $USER
  sudo reboot
  ```

#### Step 2: Install Required Ubuntu Packages & Node.js 20+ (One-Time)
```bash
sudo apt update
sudo apt install -y git build-essential linux-headers-$(uname -r) python3-venv python3-pip rsync curl

# Ensure Node.js >= 20.9 is installed (required by Next.js 16)
if ! command -v node >/dev/null || [ "$(node -v | cut -d. -f1 | tr -d 'v')" -lt 20 ]; then
  curl -fsSL https://deb.nodesource.com/setup_20.x | sudo -E bash -
  sudo apt install -y nodejs
fi
node -v && npm -v
```

#### Step 3: Copy `/media/sf_Ramscope` into `~/Ramscope` Cleanly
> **Important:** Never run `make` or `npm` directly inside `/media/sf_Ramscope` — VirtualBox shared folders block Linux symlinks and break kernel builds. Always keep a local copy at `~/Ramscope`, excluding Windows `venv` and `node_modules`:

```bash
mkdir -p ~/Ramscope

rsync -av \
  --exclude 'venv' \
  --exclude '.venv' \
  --exclude 'node_modules' \
  --exclude '.next' \
  --exclude '__pycache__' \
  /media/sf_Ramscope/ ~/Ramscope/
```
*(Alternative without Shared Folder: you can also clone directly inside the VM via `git clone -b allocation https://github.com/Sadab-Kibria/Ramscope.git ~/Ramscope`).*

#### Step 4: Create a 1-Second Sync Helper Script (One-Time)
Create `~/sync.sh` once so future edits on Windows copy over in under 1 second without touching `venv` or `node_modules`:
```bash
cat << 'EOF' > ~/sync.sh
#!/usr/bin/env bash
set -e
echo "Syncing changed source files from /media/sf_Ramscope -> ~/Ramscope ..."
rsync -av \
  --exclude 'venv' \
  --exclude '.venv' \
  --exclude 'node_modules' \
  --exclude '.next' \
  --exclude '__pycache__' \
  --exclude 'kernel/*.o' \
  --exclude 'kernel/*.ko' \
  --exclude 'kernel/*.mod*' \
  --exclude 'kernel/.*.cmd' \
  --exclude 'kernel/Module.symvers' \
  --exclude 'kernel/modules.order' \
  --exclude 'kernel/test_ioctl' \
  /media/sf_Ramscope/ ~/Ramscope/
echo "Sync complete!"
EOF
chmod +x ~/sync.sh
```

#### Step 5: Build, Load & Verify `ramscope.ko`
```bash
cd ~/Ramscope/kernel
make clean
make
make test

sudo rmmod ramscope 2>/dev/null || true
sudo insmod ramscope.ko

ls -l /dev/ramscope
sudo ./test_ioctl
cat /dev/ramscope
```

#### Step 6: Install Backend & Frontend Dependencies Inside `~/Ramscope` (One-Time)
```bash
# 1. Backend venv
cd ~/Ramscope/backend
python3 -m venv venv
source venv/bin/activate
pip install -r requirements.txt
deactivate

# 2. Frontend node_modules
cd ~/Ramscope
npm install
```

#### Step 7: Launch Backend & Frontend (2 Terminals in Ubuntu VM)
- **Terminal 1 (Backend):**
  ```bash
  cd ~/Ramscope/backend
  sudo "$HOME/Ramscope/backend/venv/bin/python" -m uvicorn app.main:app --host 0.0.0.0 --port 8000 --reload
  ```
- **Terminal 2 (Frontend):**
  ```bash
  cd ~/Ramscope
  npm run dev
  ```
- Open **`http://localhost:3000`** inside the VM browser.

---

### Part 2B — Running Again Next Time & Updating Code Without Re-Downloading

**Never delete `~/Ramscope`!** Your Linux `venv`, `node_modules`, and `ramscope.ko` stay saved inside `~/Ramscope`.

#### 1. Starting the Project on a New Day (After Rebooting the VM)
Just run these 3 things — zero downloads, zero rebuilds:
```bash
# Load kernel driver
sudo insmod ~/Ramscope/kernel/ramscope.ko
ls -l /dev/ramscope

# Terminal 1 — Backend
cd ~/Ramscope/backend
sudo "$HOME/Ramscope/backend/venv/bin/python" -m uvicorn app.main:app --host 0.0.0.0 --port 8000 --reload

# Terminal 2 — Frontend
cd ~/Ramscope
npm run dev
```

#### 2. If You Edited Frontend (`.tsx`/`.ts`) or Backend (`.py`) Files on Windows
```bash
~/sync.sh
```
*(Done in < 1 second! `uvicorn --reload` and `npm run dev` pick up the changes automatically without reinstalling anything).*

#### 3. If You Edited `kernel/` Files (`.c` / `.h` / `Makefile`) on Windows
```bash
~/sync.sh
cd ~/Ramscope/kernel
make && make test
sudo rmmod ramscope 2>/dev/null || true
sudo insmod ramscope.ko
```

---

## Scenario 3: Windows + WSL2 (Ubuntu) — With Custom Kernel Module (`ramscope.ko`)

> **Why WSL2 Needs One Extra First-Time Step:**
> By default, Microsoft ships WSL2 with a prebuilt Linux kernel (`*-microsoft-standard-WSL2`) that does **not** include the full `/lib/modules/$(uname -r)/build` kernel build tree needed to compile `.ko` modules (`CONFIG_MODVERSIONS=y` requires matching kernel build symbols).
> To make our mandatory **`ramscope.ko` kernel module** compile and load inside WSL2, you build Microsoft's matching WSL2 kernel once and point `.wslconfig` to it. After that one-time setup, WSL2 loads `ramscope.ko` cleanly — and you can open `http://localhost:3000` directly in your Windows browser!

### Part 3A — First-Time Setup (Do This Only Once)

#### Step 1: Install WSL2 Ubuntu on Windows (If Not Already Installed)
In **Windows PowerShell (Run as Administrator)**:
```powershell
wsl --install -d Ubuntu-24.04
```
Restart Windows if prompted, then open the **Ubuntu** terminal and create your Linux username/password.

#### Step 2: Install Build Tools, Kernel Build Dependencies & Node.js 20+ in WSL2
Inside your **WSL2 Ubuntu** terminal:
```bash
sudo apt update
sudo apt install -y git build-essential flex bison libssl-dev libelf-dev bc dwarves \
  zstd xz-utils python3-venv python3-pip rsync curl

# Ensure Node.js >= 20.9 is installed (required by Next.js 16)
if ! command -v node >/dev/null || [ "$(node -v | cut -d. -f1 | tr -d 'v')" -lt 20 ]; then
  curl -fsSL https://deb.nodesource.com/setup_20.x | sudo -E bash -
  sudo apt install -y nodejs
fi
node -v && npm -v
```

#### Step 3: Build Matching WSL2 Kernel & Headers (One-Time, Takes ~5–10 Minutes)
This prepares the exact kernel + `Module.symvers` so `ramscope.ko` compiles and loads with `insmod` inside WSL2:

```bash
# 1. Detect your running WSL2 kernel base version
KVER=$(uname -r | cut -d- -f1)
echo "WSL2 kernel base version: $KVER"

# 2. Clone the matching Microsoft WSL2 kernel source
git clone --depth 1 --branch "linux-msft-wsl-${KVER}" \
  https://github.com/microsoft/WSL2-Linux-Kernel.git ~/WSL2-Linux-Kernel || \
git clone --depth 1 https://github.com/microsoft/WSL2-Linux-Kernel.git ~/WSL2-Linux-Kernel

# 3. Copy WSL2's active kernel config and build the kernel + module build tree
cd ~/WSL2-Linux-Kernel
zcat /proc/config.gz > .config
make olddefconfig
make -j$(nproc)
sudo make modules_install

# 4. Copy the built kernel image to C:\Users\<WindowsUser>\wsl-kernel\bzImage
WIN_USER=$(cmd.exe /c "echo %USERNAME%" 2>/dev/null | tr -d '\r')
mkdir -p "/mnt/c/Users/$WIN_USER/wsl-kernel"
cp arch/x86/boot/bzImage "/mnt/c/Users/$WIN_USER/wsl-kernel/bzImage"
```

Now configure Windows WSL2 to boot that exact kernel — run this in **Windows PowerShell** *(uses `-Encoding Ascii` so no UTF-8 BOM breaks `.wslconfig`)*:
```powershell
@"
[wsl2]
kernel=C:\\Users\\$env:USERNAME\\wsl-kernel\\bzImage
"@ | Set-Content -Path "$env:USERPROFILE\.wslconfig" -Encoding Ascii

wsl --shutdown
```
Re-open your **WSL2 Ubuntu** terminal and link the build directory once:
```bash
sudo mkdir -p "/lib/modules/$(uname -r)"
sudo ln -sfn "$HOME/WSL2-Linux-Kernel" "/lib/modules/$(uname -r)/build"
```

#### Step 4: Get the Project Inside WSL2 (`~/Ramscope`)
Choose **Option A (GitHub clone — works on any PC)** or **Option B (Copy from local Windows folder)**:

- **Option A — Clone from GitHub (Recommended):**
  ```bash
  git clone -b allocation https://github.com/Sadab-Kibria/Ramscope.git ~/Ramscope
  ```
- **Option B — Copy from a local Windows drive (replace `/mnt/d/...` with your folder path):**
  ```bash
  mkdir -p ~/Ramscope
  rsync -av \
    --exclude 'venv' --exclude '.venv' --exclude 'node_modules' --exclude '.next' --exclude '__pycache__' \
    /mnt/d/1_3_2_projects/3200/Ramscope/ ~/Ramscope/
  ```

#### Step 5: Compile & Load `ramscope.ko` Inside WSL2
```bash
cd ~/Ramscope/kernel
make clean
make
make test

sudo rmmod ramscope 2>/dev/null || true
sudo insmod ramscope.ko

ls -l /dev/ramscope
sudo ./test_ioctl
cat /dev/ramscope
```

#### Step 6: Install Backend & Frontend Packages in WSL2 (One-Time)
```bash
# Backend venv
cd ~/Ramscope/backend
python3 -m venv venv
source venv/bin/activate
pip install -r requirements.txt
deactivate

# Frontend node_modules
cd ~/Ramscope
npm install
```

#### Step 7: Start Backend & Frontend (2 WSL2 Ubuntu Terminals)
- **WSL2 Ubuntu Terminal 1 (Backend — must use `sudo`):**
  ```bash
  cd ~/Ramscope/backend
  sudo "$HOME/Ramscope/backend/venv/bin/python" -m uvicorn app.main:app --host 0.0.0.0 --port 8000 --reload
  ```
- **WSL2 Ubuntu Terminal 2 (Frontend):**
  ```bash
  cd ~/Ramscope
  npm run dev
  ```
- Open **`http://localhost:3000`** right in your **Windows browser** (Chrome / Edge) — WSL2 automatically forwards ports `8000` and `3000` to Windows!

---

### Part 3B — Running Again Next Time in WSL2 & Fast Code Updates

Your custom WSL2 kernel, `~/Ramscope/backend/venv`, `~/Ramscope/node_modules`, and `ramscope.ko` remain ready permanently.

#### 1. Everyday Start (After Restarting Windows or `wsl --shutdown`)
Open **WSL2 Ubuntu**:
```bash
# 1. Load kernel module
sudo insmod ~/Ramscope/kernel/ramscope.ko
ls -l /dev/ramscope

# 2. WSL2 Ubuntu Terminal 1 — Backend
cd ~/Ramscope/backend
sudo "$HOME/Ramscope/backend/venv/bin/python" -m uvicorn app.main:app --host 0.0.0.0 --port 8000 --reload

# 3. WSL2 Ubuntu Terminal 2 — Frontend
cd ~/Ramscope
npm run dev
```

#### 2. Fast Update Without Re-Downloading Packages
- **If cloned via Git:** `cd ~/Ramscope && git pull origin allocation`
- **If syncing from a Windows folder (`/mnt/d/...`):**
  ```bash
  rsync -av \
    --exclude 'venv' --exclude '.venv' --exclude 'node_modules' --exclude '.next' --exclude '__pycache__' \
    --exclude 'kernel/*.o' --exclude 'kernel/*.ko' --exclude 'kernel/*.mod*' --exclude 'kernel/test_ioctl' \
    /mnt/d/1_3_2_projects/3200/Ramscope/ ~/Ramscope/
  ```
*(If `kernel/` files changed, also run `cd ~/Ramscope/kernel && make && sudo rmmod ramscope 2>/dev/null; sudo insmod ramscope.ko`).*

---

## 4. Stopping Safely & Troubleshooting Quick Reference

### Clean Shutdown (All Scenarios)
1. Press `Ctrl + C` in the Frontend terminal and Backend terminal.
2. Unload the kernel module (automatically returns 100% of any reserved RAM back to Linux):
   ```bash
   sudo rmmod ramscope
   ```

### Common Errors & Instant Fixes

| Error Message | Cause | Fix |
|---|---|---|
| `insmod: ERROR: could not insert module ramscope.ko: Key was rejected by service` or `Operation not permitted` | **UEFI Secure Boot is ON** | Disable **Secure Boot** in BIOS/UEFI (Section 0-A). |
| `insmod: ERROR: could not insert module ramscope.ko: File exists` | `ramscope.ko` is already loaded | Either leave it running, or reload with `sudo rmmod ramscope && sudo insmod ramscope.ko`. |
| `insmod: ERROR: Invalid module format` | Linux updated its kernel version since you last compiled `ramscope.ko` | Run `sudo apt install -y linux-headers-$(uname -r)` then `cd ~/Ramscope/kernel && make clean && make && sudo insmod ramscope.ko`. |
| `ls: cannot open directory '/media/sf_Ramscope': Permission denied` | User not in `vboxsf` group or Guest Additions missing (VirtualBox) | Run `sudo apt install -y virtualbox-guest-utils && sudo usermod -aG vboxsf $USER`, then **reboot the VM**. |
| `Node.js version >=20.9.0 is required` | Default Ubuntu `apt` installed Node 18 | Install Node 20 LTS: `curl -fsSL https://deb.nodesource.com/setup_20.x \| sudo -E bash - && sudo apt install -y nodejs`. |
| UI badge shows `Standard User Access` instead of `Elevated Access (Root)` | Backend was started without `sudo` | Stop backend and start with `sudo "$HOME/Ramscope/backend/venv/bin/python" -m uvicorn app.main:app --host 0.0.0.0 --port 8000 --reload`. |
| First click on large reservation (e.g., `256 MB`) says not enough free RAM, second click succeeds | Linux's `kswapd` woke up on Click #1 to reclaim Page Cache | Normal Linux behavior — Click #1 wakes `kswapd` + `kcompactd` to free/compact Page Cache, and Click #2 locks the freed blocks immediately. |

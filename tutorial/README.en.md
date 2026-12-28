# English Setup Guide: PS2 NBD → WSL2 → iSCSI Bridge (Windows 11)

> 🇧🇷 **[Prefere ler em Português? Clique aqui para o Guia em Português (`README.pt-BR.md`)](README.pt-BR.md)**  
> 📊 **[View Technical Notes & DVD9 Benchmarks (`docs/TECHNICAL_NOTES.md`)](../docs/TECHNICAL_NOTES.md)**

This guide shows how to mount your PlayStation 2 internal HDD over the network on **Windows 11** with **Secure Boot enabled** and **zero unsigned drivers**, allowing **PFS2 HDD Manager** (and other Windows PS2 tools) to read and write games, cover art, and saves directly over Ethernet.

---

## Why This Architecture?

Native Windows NBD clients rely on unsigned kernel drivers that require disabling Secure Boot or enabling Test Signing. By routing the PS2's NBD export through a lightweight **WSL2 Linux kernel** and exposing it back to Windows via the native signed **Microsoft iSCSI Initiator**, you get:

* **Full Secure Boot & Windows 11 compatibility** (100% signed Microsoft drivers).
* **True hardware-synced progress reporting** (`--bsoflags="sync"`), preventing Linux Dirty Page Cache from reporting false transfer speeds.
* **64 KB PS2 IOP buffer alignment** across all 4 network/storage layers (`TCP` → `NBD` → `Block Queue` → `iSCSI`), preventing IOP buffer saturation and timeouts even on full **DVD9 (`7.94 GiB`)** images.

---

## Prerequisites

1. **PlayStation 2 (Fat)** with an internal HDD/SSD and an official Network Adapter (or compatible NBD-capable setup) running **OPL** or **RiptOPL** with the **NBD Server** started.
2. **Windows 11** with **WSL2** installed (Ubuntu recommended).
3. **Ethernet connection** (direct PC-to-PS2 crossover/straight cable or wired router/switch; Wi-Fi is not recommended for sustained writes).
4. **PFS2 HDD Manager** (`v2.0.0` or newer).

---

## Step 1: Compile a Custom WSL2 Kernel with NBD Support

By default, Microsoft's standard WSL2 kernel does not include the `nbd` kernel module (`CONFIG_BLK_DEV_NBD`). You only need to compile it once:

1. Open your **Ubuntu (WSL2)** terminal and install the build dependencies:
   ```bash
   sudo apt update
   sudo apt install -y build-essential flex bison libssl-dev libelf-dev bc dwarves cpio python3 git tgt nbd-client
   ```
2. Clone the official Microsoft WSL2 Linux Kernel source matching your current kernel version (`uname -r`):
   ```bash
   cd ~
   git clone --depth=1 -b linux-msft-wsl-6.6.y https://github.com/microsoft/WSL2-Linux-Kernel.git ~/wsl-kernel
   cd ~/wsl-kernel
   cp Microsoft/config-wsl .config

   ```
3. Enable `CONFIG_BLK_DEV_NBD=m` in `.config`:
   ```bash
   scripts/config --module BLK_DEV_NBD
   make olddefconfig
   ```
4. Compile the kernel and install the `nbd.ko` module:
   ```bash
   make -j\$(nproc)
   sudo make modules_install
   ```
5. Copy the compiled `bzImage` to your Windows user folder (replace `<YourWindowsUser>` with your Windows username):
   ```bash
   cp arch/x86/boot/bzImage /mnt/c/Users/<YourWindowsUser>/bzImage-wsl2-nbd
   ```
6. Create or edit `C:\Users\<YourWindowsUser>\.wslconfig` on Windows to point WSL2 to your custom kernel:
   ```ini
   [wsl2]
   kernel=C:\\Users\\<YourWindowsUser>\\bzImage-wsl2-nbd
   ```
7. Restart WSL2 from Windows PowerShell/CMD (`wsl --shutdown`) and verify that `sudo modprobe nbd` loads cleanly with no errors.

---

## Step 2: Enable the Windows iSCSI Initiator Service

Open **PowerShell as Administrator** on Windows 11 and run:

```powershell
Set-Service -Name MSiSCSI -StartupType Automatic
Start-Service -Name MSiSCSI
```

---

## Step 3: Install the Automated Linux Bridge Script (`~/ps2.sh`)

Inside your **Ubuntu (WSL2)** terminal, create `~/ps2.sh`:

```bash
nano ~/ps2.sh
```

Paste the following script (configured with **64 KB PS2 IOP alignment**, **synchronous writes**, and **clean session teardown**):

```bash
#!/bin/bash

CONFIG_FILE="\$HOME/.ps2_nbd_config"
TARGET_IQN="iqn.2026-12.local.ps2:hdd"

# Load saved PS2 IP or prompt on first run
if [ -f "\$CONFIG_FILE" ]; then
    PS2_IP=$(cat "$CONFIG_FILE")
else
    read -p "Enter your PS2 IP address (e.g., 192.168.100.6): " PS2_IP
    echo "$PS2_IP" > "$CONFIG_FILE"
fi

disconnect_session() {
    echo ""
    echo "[1/3] Disconnecting Windows iSCSI session..."
    powershell.exe -NoProfile -Command "Get-IscsiTarget | Where-Object { \$_.NodeAddress -eq '\$TARGET_IQN' } | Disconnect-IscsiTarget -Confirm:\$false" 2>/dev/null

    echo "[2/3] Stopping Linux iSCSI target and detaching NBD..."
    sudo tgtadm --lld iscsi --op delete --mode target --tid 1 2>/dev/null
    sudo nbd-client -d /dev/nbd0 2>/dev/null

    echo "[3/3] Restoring default WSL2 TCP buffer settings..."
    sudo sysctl -w net.ipv4.tcp_wmem="4096 16384 4194304" >/dev/null 2>&1
    sudo sysctl -w net.ipv4.tcp_rmem="4096 131072 6291456" >/dev/null 2>&1

    echo "Session cleanly disconnected!"
}

connect_ps2() {
    echo ""
    echo "[1/4] Loading NBD module and connecting to \$PS2_IP (4 KB aligned)..."
    sudo modprobe nbd max_part=8
    sudo sysctl -w net.ipv4.tcp_wmem="4096 65536 131072" >/dev/null
    sudo sysctl -w net.ipv4.tcp_rmem="4096 65536 131072" >/dev/null
    sudo nbd-client -b 4096 "\$PS2_IP" 10809 /dev/nbd0 || { echo "Failed to connect to PS2 NBD server."; return 1; }

    # Lock block queue to 64 KB to match PS2 IOP hardware DMA buffer
    echo 64 | sudo tee /sys/block/nbd0/queue/max_sectors_kb >/dev/null
    echo none | sudo tee /sys/block/nbd0/queue/scheduler >/dev/null

    echo "[2/4] Exporting block device via Linux iSCSI (sync + 64 KB cap)..."
    sudo service tgt start >/dev/null 2>&1
    sudo tgtadm --lld iscsi --op delete --mode target --tid 1 2>/dev/null
    sudo tgtadm --lld iscsi --op new --mode target --tid 1 -T "\$TARGET_IQN"
    sudo tgtadm --lld iscsi --op new --mode logicalunit --tid 1 --lun 1 -b /dev/nbd0 --bsoflags="sync"
    sudo tgtadm --lld iscsi --op update --mode target --tid 1 --name MaxRecvDataSegmentLength --value 65536
    sudo tgtadm --lld iscsi --op update --mode target --tid 1 --name MaxXmitDataSegmentLength --value 65536
    sudo tgtadm --lld iscsi --op update --mode target --tid 1 --name MaxBurstLength --value 65536
    sudo tgtadm --lld iscsi --op update --mode target --tid 1 --name FirstBurstLength --value 65536
    sudo tgtadm --lld iscsi --op bind --mode target --tid 1 -I ALL

    echo "[3/4] Connecting automatically to Windows iSCSI Initiator..."
    WSL_IP=\$(hostname -I | awk '{print \$1}')
    powershell.exe -NoProfile -Command "
        New-IscsiTargetPortal -TargetPortalAddress '\$WSL_IP' -ErrorAction SilentlyContinue | Out-Null
        Update-IscsiTargetPortal -TargetPortalAddress '\$WSL_IP' -ErrorAction SilentlyContinue | Out-Null
        Connect-IscsiTarget -NodeAddress '$TARGET_IQN' -TargetPortalAddress '$WSL_IP' -IsPersistent \$false | Out-Null
    "

    echo ""
    echo ">>> CONNECTED! You can now open PFS2 HDD Manager."
    echo ">>> REMINDER: Close PFS2 HDD Manager before disconnecting."
    echo ""
    read -p "Press [ENTER] here when you are ready to DISCONNECT..."
    disconnect_session
}

while true; do
    clear
    echo "=========================================="
    echo "   PS2 NBD -> iSCSI MANAGER (AUTO)"
    echo "=========================================="
    echo "1) Connect PS2 (\$PS2_IP)"
    echo "2) Change saved PS2 IP & Connect"
    echo "3) Disconnect / clean up session"
    echo "0) Exit"
    echo "------------------------------------------"
    read -p "Select an option: " OPTION

    case \$OPTION in
        1) connect_ps2 ;;
        2)
            read -p "Enter new PS2 IP address: " PS2_IP
            echo "$PS2_IP" > "$CONFIG_FILE"
            connect_ps2
            ;;
        3) disconnect_session; read -p "Press [ENTER] to continue..." ;;
        0) disconnect_session; exit 0 ;;
        *) echo "Invalid option." ; sleep 1 ;;
    esac
done
```

Save (`Ctrl+O`, `Enter`, `Ctrl+X`) and make it executable:

```bash
chmod +x ~/ps2.sh
```

---

## Step 4: Create the One-Click Windows Launcher (`PS2_HDD.bat`)

Create a shortcut batch file on your Windows Desktop named **`PS2_HDD.bat`** with the following content:

```bat
@echo off
title PS2 NBD -> iSCSI Manager
:: Auto-elevate to Administrator (required for Windows iSCSI Initiator)
net session >nul 2>&1
if %errorlevel% neq 0 (
    powershell -Command "Start-Process '%~f0' -Verb RunAs"
    exit /b
)

wsl -e bash -c "~/ps2.sh"
```

---

## Daily Usage Workflow

1. **On your PS2:** Launch **OPL** or **RiptOPL** and start the **NBD Server** (note the IP shown on screen).
2. **On Windows 11:** Double-click **`PS2_HDD.bat`** and press **`1`** to connect.
3. **Open PFS2 HDD Manager** as Administrator — your PS2 internal HDD will appear automatically.
4. **When finished:** Close **PFS2 HDD Manager** first, then press **`Enter`** in the `PS2_HDD.bat` window to cleanly unmount the iSCSI target and detach NBD before turning off your PS2.

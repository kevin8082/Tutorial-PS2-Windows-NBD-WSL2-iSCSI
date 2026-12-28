# English Setup Guide: PS2 NBD → WSL2 → iSCSI Bridge (Windows 11)

> 🇧🇷 **[Prefere ler em Português? Clique aqui para o Guia em Português (`README.pt-BR.md`)](README.pt-BR.md)**  
> 📊 **[View Technical Notes & DVD9 Benchmarks (`docs/TECHNICAL_NOTES.md`)](../docs/TECHNICAL_NOTES.md)**

This guide shows how to mount your PlayStation 2 internal HDD over the network on **Windows 11** with **Secure Boot enabled** and **zero unsigned drivers**, allowing **PFS2 HDD Manager** (and other Windows PS2 tools) to read and write games, cover art, and saves directly over Ethernet.

---

## Why This Architecture?

Native Windows NBD clients rely on unsigned kernel drivers that require disabling Secure Boot or enabling Test Signing. By routing the PS2's NBD export through a lightweight **WSL2 Linux kernel** and exposing it back to Windows via the native signed **Microsoft iSCSI Initiator**, you get:

* **Full Secure Boot & Windows 11 compatibility** (100% signed Microsoft drivers).
* **True hardware-synced progress reporting** (`--bsoflags="sync"`), preventing Linux Dirty Page Cache from reporting false transfer speeds.
* - **PS2 IOP half-buffer tuning (`32 KB` / `X/2`):** Caps NBD block requests (`max_sectors_kb=32`) to half of the PS2 IOP's `64 KB` DMA buffer alongside `64 KB` TCP/iSCSI segments, maximizing stability for HDD management, cover art, saves, and small-to-medium game transfers *(note: for large `DVD5`/`DVD9` ISOs over ~2.5 GB, **HDL Game Installer** is recommended due to PS2 IOP hardware limits — see [docs/TECHNICAL_NOTES.md](../docs/TECHNICAL_NOTES.md))*.

---

## Prerequisites

1. **Hardware Virtualization** (`Intel VT-x` / `AMD-V` / `SVM Mode`) must be enabled in your motherboard BIOS for WSL2 to work.
2. **PlayStation 2 (Fat)** with an internal HDD/SSD and an official Network Adapter (or compatible NBD-capable setup) running **OPL** or **RiptOPL** with the **NBD Server** started.
3. **Ethernet connection** (direct PC-to-PS2 crossover/straight cable or wired router/switch).
4. **PFS2 HDD Manager** (`v2.0.0` or newer).

---

### Part 1 — One-Time Setup (Install WSL2 + Compile Custom Kernel with NBD Support)

**1. In Windows PowerShell (as Administrator):**
Install Ubuntu on WSL2 (skip if already installed):
```powershell
wsl --install -d Ubuntu
```
*(Create your Linux username and password when the Ubuntu window opens).*

**2. Inside the Ubuntu (WSL2) terminal:**
Install all required build and iSCSI packages (including `cpio`, `nbd-client`, and `tgt`):
```bash
sudo apt update && sudo apt install -y build-essential flex bison libssl-dev libelf-dev bc dwarves python3 git cpio nbd-client tgt
```

Clone Microsoft's official WSL2 kernel source:
```bash
git clone --depth=1 -b linux-msft-wsl-6.6.y https://github.com/microsoft/WSL2-Linux-Kernel.git ~/wsl-kernel
cd ~/wsl-kernel
```

Enable **NBD (`CONFIG_BLK_DEV_NBD=y`)** and disable `DEBUG_INFO_BTF` (prevents GCC 14+ build errors):
```bash
cp Microsoft/config-wsl .config
./scripts/config --set-val CONFIG_BLK_DEV_NBD y
./scripts/config --disable CONFIG_DEBUG_INFO_BTF
make olddefconfig
```

Compile the kernel and copy `bzImage` to Windows `C:\wsl-kernel\`:
```bash
make -j$(nproc) HOSTCFLAGS="-Wno-error" KCFLAGS="-Wno-error"
mkdir -p /mnt/c/wsl-kernel
cp arch/x86/boot/bzImage /mnt/c/wsl-kernel/bzImage-nbd
```

**3. Back in Windows PowerShell (outside Ubuntu):**
Point WSL2 to your custom kernel and restart WSL:
```powershell
@"
[wsl2]
kernel=C:\\wsl-kernel\\bzImage-nbd
"@ | Out-File -FilePath "$env:USERPROFILE\.wslconfig" -Encoding ascii
wsl --shutdown
```
*(Wait 5 seconds and reopen Ubuntu from the Start Menu).*

---

### Part 2 — Create the Fully Automated Interactive Script (`~/ps2.sh`)

Run this block once inside **Ubuntu (WSL2)** to create `~/ps2.sh`. It features:
* **First-time IP setup:** Prompts for your PS2 IP on the first run and saves it to `~/.ps2_ip` for future 1-key connections.
* **`--bsoflags="sync"`:** Enforces write-through synchronization so **PFS2 HDD Manager 2.0.0** displays accurate transfer speeds/progress and prevents APA partition corruption.
* **PS2 IOP half-buffer tuning (`32 KB` / `X/2`):** Caps TCP (`128 KB`), NBD block requests (`-b 4096` / `max_sectors_kb=32`), and iSCSI segments (`65536`) to half of the PS2 IOP's native `64 KB` buffer, preventing immediate saturation during HDD management and smaller transfers.
* **Language-independent Windows iSCSI automation:** Automatically connects and disconnects via native Windows PowerShell cmdlets (`Connect-IscsiTarget -IsPersistent:$false` / `Disconnect-IscsiTarget`), avoiding persistent favorite targets stuck in *"Reconnecting..."*.

```bash
cat << 'EOF' > ~/ps2.sh
#!/bin/bash
CONFIG_FILE="$HOME/.ps2_ip"
TARGET="iqn.2026-12.ps2:hdd"

if [ ! -f "$CONFIG_FILE" ]; then
    clear
    echo "=========================================="
    echo "       FIRST-TIME SETUP - PS2 IP          "
    echo "=========================================="
    read -p "Enter your PS2 IP address (e.g. 192.168.100.6): " SAVED_IP
    echo "$SAVED_IP" > "$CONFIG_FILE"
fi

DEFAULT_IP=$(cat "$CONFIG_FILE")

disconnect_session() {
    echo "Disconnecting iSCSI target on Windows and Restoring default WSL2 TCP buffer settings..."
    /mnt/c/Windows/System32/WindowsPowerShell/v1.0/powershell.exe -NoProfile -Command "Disconnect-IscsiTarget -NodeAddress '$TARGET' -Confirm:\$false -ErrorAction SilentlyContinue; Remove-IscsiTargetPortal -TargetPortalAddress 127.0.0.1 -Confirm:\$false -ErrorAction SilentlyContinue"
    sudo sysctl -w net.ipv4.tcp_wmem="4096 16384 4194304" >/dev/null 2>&1
    sudo sysctl -w net.ipv4.tcp_rmem="4096 131072 6291456" >/dev/null 2>&1
}

while true; do
    clear
    echo "=========================================="
    echo "     PS2 NBD -> iSCSI MANAGER (AUTO)      "
    echo "=========================================="
    echo "1) Connect PS2 ($DEFAULT_IP)"
    echo "2) Change saved PS2 IP & Connect"
    echo "3) Disconnect / clean up session"
    echo "0) Exit"
    echo "------------------------------------------"
    read -p "Select an option: " OPTION

    case "$OPTION" in
        1|2)
            if [ "$OPTION" == "2" ]; then
                read -p "Enter new PS2 IP address: " IP
                echo "$IP" > "$CONFIG_FILE"
                DEFAULT_IP="$IP"
            else
                IP="$DEFAULT_IP"
            fi

            echo ""
            echo "[1/4] Loading NBD module and connecting to $IP..."
            sudo modprobe nbd max_part=8 2>/dev/null
            sudo sysctl -w net.ipv4.tcp_wmem="4096 65536 131072" >/dev/null
            sudo sysctl -w net.ipv4.tcp_rmem="4096 65536 131072" >/dev/null
            sudo nbd-client -b 4096 "$IP" 10809 /dev/nbd0
            echo 32 | sudo tee /sys/block/nbd0/queue/max_sectors_kb >/dev/null
            echo none | sudo tee /sys/block/nbd0/queue/scheduler >/dev/null 2>&1

            echo "[2/4] Exporting block device via Linux iSCSI (sync mode)..."
            sudo service tgt start
            sudo tgtadm --lld iscsi --op new --mode target --tid 1 -T "$TARGET"
            sudo tgtadm --lld iscsi --op new --mode logicalunit --tid 1 --lun 1 -b /dev/nbd0 --bsoflags="sync"
            sudo tgtadm --lld iscsi --op update --mode target --tid 1 --name MaxRecvDataSegmentLength --value 65536
            sudo tgtadm --lld iscsi --op update --mode target --tid 1 --name MaxXmitDataSegmentLength --value 65536
            sudo tgtadm --lld iscsi --op update --mode target --tid 1 --name FirstBurstLength --value 65536
            sudo tgtadm --lld iscsi --op update --mode target --tid 1 --name MaxBurstLength --value 65536
            sudo tgtadm --lld iscsi --op bind --mode target --tid 1 -I ALL

            echo "[3/4] Connecting automatically to Windows iSCSI Initiator..."
            /mnt/c/Windows/System32/WindowsPowerShell/v1.0/powershell.exe -NoProfile -Command "New-IscsiTargetPortal -TargetPortalAddress 127.0.0.1 -ErrorAction SilentlyContinue | Out-Null; Connect-IscsiTarget -NodeAddress '$TARGET' -IsPersistent:\$false -ErrorAction SilentlyContinue | Out-Null"

            echo ""
            echo ">>> CONNECTED! You can now open PFS2 HDD Manager 2.0.0."
            echo ">>> REMINDER: Close PFS2 HDD Manager before disconnecting."
            echo ""
            read -p "Press [ENTER] here when you are ready to DISCONNECT..."

            echo ""
            echo "[4/4] Safely disconnecting Windows, iSCSI, and NBD..."
            disconnect_session
            sudo tgtadm --lld iscsi --op delete --force --mode target --tid 1
            sudo nbd-client -d /dev/nbd0
            echo ">>> SAFELY DISCONNECTED! You can now close the NBD Server on PS2."
            read -p "Press [ENTER] to return to menu..."
            ;;
        3)
            echo ""
            echo "Cleaning up Windows, iSCSI, and NBD sessions..."
            disconnect_session
            sudo tgtadm --lld iscsi --op delete --force --mode target --tid 1 2>/dev/null
            sudo nbd-client -d /dev/nbd0 2>/dev/null
            echo ">>> Cleanup complete!"
            read -p "Press [ENTER] to return to menu..."
            ;;
        0)
            echo "Exiting..."
            exit 0
            ;;
        *)
            echo "Invalid option!"
            sleep 1
            ;;
    esac
done
EOF

chmod +x ~/ps2.sh
```

---

### Part 3 — One-Click Windows Desktop Shortcut (`PS2_HDD.bat`)

*(Prerequisite: Open **iSCSI Initiator** (`iscsicpl.exe`) once on Windows and click **Yes** if prompted to start the Microsoft iSCSI service).*

Create a file named **`PS2_HDD.bat`** on your Windows Desktop with the following content (auto-elevates to Administrator for Windows iSCSI):
```bat
@echo off
net session >nul 2>&1
if %errorLevel% neq 0 (
    powershell -Command "Start-Process '%~f0' -Verb RunAs"
    exit /b
)
title PS2 NBD - iSCSI Manager
wsl.exe -d Ubuntu bash -c "~/ps2.sh"
```

---

### Daily Workflow
1. On PS2 (**OPL / RiptOPL**): Enable **HDD Write Operations = On**, then start **NBD Server**.
2. Double-click **`PS2_HDD.bat`** on your Windows Desktop and press **`1`** + **`Enter`**.
3. Open **PFS2 HDD Manager 2.0.0** (if Windows Disk Management asks to initialize the disk, click **Cancel**).
4. When finished, close **PFS2 HDD Manager 2.0.0**, press **`Enter`** inside the terminal window to safely flush and disconnect everything, and exit the NBD Server on PS2.

---

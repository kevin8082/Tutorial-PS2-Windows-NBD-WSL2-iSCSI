# Tutorial PS2 Windows NBD (WSL2 + iSCSI + Secure Boot)

**Language / Idioma:** [English](#english) | [Português (PT-BR)](#português-pt-br)

---

## English

Mount your PlayStation 2 internal HDD over the local network on **Windows 11 with Secure Boot enabled** using **NBD -> WSL2 -> iSCSI**, allowing full block-level access in **PFS2 HDD Manager 2.0.0** without installing unsigned Windows drivers (`wnbd`) or enabling Test Signing Mode.

### Part 1 — One-Time Setup (Install WSL2 + Compile Custom Kernel with NBD)

#### 1. In Windows PowerShell (as Administrator)
Install Ubuntu on WSL2 (if not already installed):
```powershell
wsl --install -d Ubuntu
```
*(Create your Linux username and password when the Ubuntu window opens).*

#### 2. Inside the Ubuntu (WSL2) Terminal
Install all required build tools and packages (`cpio`, `nbd-client`, and `tgt` for iSCSI):
```bash
sudo apt update && sudo apt install -y build-essential flex bison libssl-dev libelf-dev bc dwarves python3 git cpio nbd-client tgt
```

Clone the official Microsoft WSL2 kernel source:
```bash
git clone --depth=1 -b linux-msft-wsl-6.6.y https://github.com/microsoft/WSL2-Linux-Kernel.git ~/wsl-kernel
cd ~/wsl-kernel
```

Enable **NBD (`CONFIG_BLK_DEV_NBD=y`)** and disable `DEBUG_INFO_BTF` (prevents GCC 14+ compilation errors):
```bash
cp Microsoft/config-wsl .config
./scripts/config --enable CONFIG_BLK_DEV_NBD
./scripts/config --disable CONFIG_DEBUG_INFO_BTF
make olddefconfig
```

Compile the kernel and copy `bzImage` to `C:\wsl-kernel`:
```bash
make -j$(nproc) HOSTCFLAGS="-Wno-error" KCFLAGS="-Wno-error"
mkdir -p /mnt/c/wsl-kernel
cp arch/x86/boot/bzImage /mnt/c/wsl-kernel/bzImage-nbd
```

#### 3. Back in Windows PowerShell (outside Ubuntu)
Point WSL2 to your custom kernel and restart WSL2:
```powershell
@"
[wsl2]
kernel=C:\\wsl-kernel\\bzImage-nbd
"@ | Out-File -FilePath "$env:USERPROFILE\.wslconfig" -Encoding ascii

wsl --shutdown
```
*(Wait 5 seconds and open Ubuntu again from the Start Menu).*

---

### Part 2 — Create the Automated Manager Script (`~/ps2.sh`)

Paste this entire block once inside the **Ubuntu (WSL2)** terminal. It automatically asks for your PS2 IP on first run (saving it to `~/.ps2_ip`), connects NBD, exports the drive via iSCSI with `--bsoflags="sync"` (ensuring APA filesystem integrity and real transfer progress), and automatically connects/disconnects the Windows iSCSI Initiator regardless of Windows display language:

```bash
cat << 'EOF' > ~/ps2.sh
#!/bin/bash
CONFIG_FILE="$HOME/.ps2_ip"
TARGET="iqn.2026-12.ps2:hdd"
ISCSICLI="/mnt/c/Windows/System32/iscsicli.exe"

if [ ! -f "$CONFIG_FILE" ]; then
    clear
    echo "=========================================="
    echo "       FIRST-TIME SETUP - PS2 IP          "
    echo "=========================================="
    read -p "Enter your PS2 IP address (e.g. 192.168.100.6): " SAVED_IP
    echo "$SAVED_IP" > "$CONFIG_FILE"
fi

DEFAULT_IP=$(cat "$CONFIG_FILE")

disconnect_windows() {
    echo "Disconnecting iSCSI target on Windows..."
    SESSION_ID=$("$ISCSICLI" SessionList 2>/dev/null | tr -d '\r' | grep -oE '0x[0-9a-fA-F]+-0x[0-9a-fA-F]+' | head -n 1)
    if [ -n "$SESSION_ID" ]; then
        "$ISCSICLI" LogoutTarget "$SESSION_ID" | tr -d '\r'
    fi
    "$ISCSICLI" RemoveTargetPortal 127.0.0.1 3260 >/dev/null 2>&1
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
            sudo modprobe nbd max_part=8
            sudo nbd-client "$IP" 10809 /dev/nbd0

            echo "[2/4] Exporting block device via Linux iSCSI (sync mode)..."
            sudo service tgt start
            sudo tgtadm --lld iscsi --op new --mode target --tid 1 -T "$TARGET"
            sudo tgtadm --lld iscsi --op new --mode logicalunit --tid 1 --lun 1 -b /dev/nbd0 --bsoflags="sync"
            sudo tgtadm --lld iscsi --op bind --mode target --tid 1 -I ALL

            echo "[3/4] Connecting automatically to Windows iSCSI Initiator..."
            "$ISCSICLI" AddTargetPortal 127.0.0.1 3260 | tr -d '\r'
            "$ISCSICLI" QLoginTarget "$TARGET" | tr -d '\r'

            echo ""
            echo ">>> CONNECTED! You can now open PFS2 HDD Manager 2.0.0."
            echo ">>> REMINDER: Close PFS2 HDD Manager before disconnecting."
            echo ""
            read -p "Press [ENTER] here when you are ready to DISCONNECT..."

            echo ""
            echo "[4/4] Safely disconnecting Windows, iSCSI, and NBD..."
            disconnect_windows
            sudo tgtadm --lld iscsi --op delete --force --mode target --tid 1
            sudo nbd-client -d /dev/nbd0
            echo ">>> SAFELY DISCONNECTED! You can now close the NBD Server on PS2."
            read -p "Press [ENTER] to return to menu..."
            ;;
        3)
            echo ""
            echo "Cleaning up Windows, iSCSI, and NBD sessions..."
            disconnect_windows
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

*(Note: Open **iSCSI Initiator** (`iscsicpl.exe`) once on Windows and click **Yes** if prompted to start the Microsoft iSCSI service).*

---

### Part 3 — Create a One-Click Desktop Shortcut (`PS2_HDD.bat`)

1. Right-click your Windows Desktop -> **New** -> **Text Document**.
2. Paste the following code (auto-elevates as Administrator so `iscsicli.exe` works seamlessly):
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
3. Save as **`PS2_HDD.bat`** (`Save as type: All Files (*.*)`).

### Daily Workflow
1. On PS2 (**OPL / RiptOPL**): Start **NBD Server**.
2. On Windows: Double-click **`PS2_HDD.bat`** and press **`1`** + **`Enter`**.
3. If Windows Disk Management asks to initialize the disk, click **Cancel** (never initialize MBR/GPT).
4. Open **PFS2 HDD Manager 2.0.0** to install/manage games and files.
5. When done: Close **PFS2 HDD Manager 2.0.0**, press **`Enter`** in the `PS2_HDD.bat` window to safely unmount everything, then close the NBD Server on PS2.

> *Note: This guide and automation scripts were created with AI assistance and tested/verified on real hardware (PS2 Fat + RiptOPL + Windows 11 with Secure Boot enabled + PFS2 HDD Manager 2.0.0).*

---

## Português (PT-BR)

Monte o HD interno do seu PlayStation 2 pela rede local no **Windows 11 com Secure Boot ativado** usando **NBD -> WSL2 -> iSCSI**, permitindo acesso completo em nível de bloco no **PFS2 HDD Manager 2.0.0** sem precisar instalar drivers não assinados no Windows (`wnbd`) nem ativar o Modo de Teste.

### Parte 1 — Preparação Única (Instalar WSL2 + Compilar Kernel Customizado com NBD)

#### 1. No PowerShell do Windows (como Administrador)
Instale o Ubuntu no WSL2 (caso ainda não esteja instalado):
```powershell
wsl --install -d Ubuntu
```
*(Crie seu usuário e senha Linux quando a janela do Ubuntu abrir).*

#### 2. Dentro do Terminal do Ubuntu (WSL2)
Instale todas as ferramentas e pacotes necessários (`cpio`, `nbd-client` e `tgt` para iSCSI):
```bash
sudo apt update && sudo apt install -y build-essential flex bison libssl-dev libelf-dev bc dwarves python3 git cpio nbd-client tgt
```

Baixe o código-fonte oficial do kernel WSL2 da Microsoft:
```bash
git clone --depth=1 -b linux-msft-wsl-6.6.y https://github.com/microsoft/WSL2-Linux-Kernel.git ~/wsl-kernel
cd ~/wsl-kernel
```

Habilite o **NBD (`CONFIG_BLK_DEV_NBD=y`)** e desative `DEBUG_INFO_BTF` (evita erro de compilação no GCC 14+):
```bash
cp Microsoft/config-wsl .config
./scripts/config --enable CONFIG_BLK_DEV_NBD
./scripts/config --disable CONFIG_DEBUG_INFO_BTF
make olddefconfig
```

Compile o kernel e copie o `bzImage` para `C:\wsl-kernel`:
```bash
make -j$(nproc) HOSTCFLAGS="-Wno-error" KCFLAGS="-Wno-error"
mkdir -p /mnt/c/wsl-kernel
cp arch/x86/boot/bzImage /mnt/c/wsl-kernel/bzImage-nbd
```

#### 3. De volta ao PowerShell do Windows (fora do Ubuntu)
Aponte o WSL2 para o kernel customizado e reinicie o WSL2:
```powershell
@"
[wsl2]
kernel=C:\\wsl-kernel\\bzImage-nbd
"@ | Out-File -FilePath "$env:USERPROFILE\.wslconfig" -Encoding ascii

wsl --shutdown
```
*(Aguarde 5 segundos e abra o Ubuntu novamente pelo Menu Iniciar).*

---

### Parte 2 — Criar o Script Gerenciador Automatizado (`~/ps2.sh`)

Cole este bloco inteiro uma única vez dentro do terminal do **Ubuntu (WSL2)**. Ele pede o IP do PS2 na primeira execução (salvando em `~/.ps2_ip`), conecta o NBD, exporta o disco via iSCSI com `--bsoflags="sync"` (garantindo consistência do sistema APA e progresso real de transferência) e conecta/desconecta automaticamente no Iniciador iSCSI do Windows independentemente do idioma do sistema:

```bash
cat << 'EOF' > ~/ps2.sh
#!/bin/bash
CONFIG_FILE="$HOME/.ps2_ip"
TARGET="iqn.2026-12.ps2:hdd"
ISCSICLI="/mnt/c/Windows/System32/iscsicli.exe"

if [ ! -f "$CONFIG_FILE" ]; then
    clear
    echo "=========================================="
    echo "       FIRST-TIME SETUP - PS2 IP          "
    echo "=========================================="
    read -p "Enter your PS2 IP address (e.g. 192.168.100.6): " SAVED_IP
    echo "$SAVED_IP" > "$CONFIG_FILE"
fi

DEFAULT_IP=$(cat "$CONFIG_FILE")

disconnect_windows() {
    echo "Disconnecting iSCSI target on Windows..."
    SESSION_ID=$("$ISCSICLI" SessionList 2>/dev/null | tr -d '\r' | grep -oE '0x[0-9a-fA-F]+-0x[0-9a-fA-F]+' | head -n 1)
    if [ -n "$SESSION_ID" ]; then
        "$ISCSICLI" LogoutTarget "$SESSION_ID" | tr -d '\r'
    fi
    "$ISCSICLI" RemoveTargetPortal 127.0.0.1 3260 >/dev/null 2>&1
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
            sudo modprobe nbd max_part=8
            sudo nbd-client "$IP" 10809 /dev/nbd0

            echo "[2/4] Exporting block device via Linux iSCSI (sync mode)..."
            sudo service tgt start
            sudo tgtadm --lld iscsi --op new --mode target --tid 1 -T "$TARGET"
            sudo tgtadm --lld iscsi --op new --mode logicalunit --tid 1 --lun 1 -b /dev/nbd0 --bsoflags="sync"
            sudo tgtadm --lld iscsi --op bind --mode target --tid 1 -I ALL

            echo "[3/4] Connecting automatically to Windows iSCSI Initiator..."
            "$ISCSICLI" AddTargetPortal 127.0.0.1 3260 | tr -d '\r'
            "$ISCSICLI" QLoginTarget "$TARGET" | tr -d '\r'

            echo ""
            echo ">>> CONNECTED! You can now open PFS2 HDD Manager 2.0.0."
            echo ">>> REMINDER: Close PFS2 HDD Manager before disconnecting."
            echo ""
            read -p "Press [ENTER] here when you are ready to DISCONNECT..."

            echo ""
            echo "[4/4] Safely disconnecting Windows, iSCSI, and NBD..."
            disconnect_windows
            sudo tgtadm --lld iscsi --op delete --force --mode target --tid 1
            sudo nbd-client -d /dev/nbd0
            echo ">>> SAFELY DISCONNECTED! You can now close the NBD Server on PS2."
            read -p "Press [ENTER] to return to menu..."
            ;;
        3)
            echo ""
            echo "Cleaning up Windows, iSCSI, and NBD sessions..."
            disconnect_windows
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

*(Nota: Abra o **Iniciador iSCSI** (`iscsicpl.exe`) uma única vez no Windows e clique em **Sim** caso pergunte se deseja iniciar o serviço Microsoft iSCSI).*

---

### Parte 3 — Criar Atalho de Duplo Clique na Área de Trabalho (`PS2_HDD.bat`)

1. Clique com o botão direito na Área de Trabalho do Windows -> **Novo** -> **Documento de Texto**.
2. Cole o código abaixo (se auto-eleva como Administrador para que o `iscsicli.exe` funcione sem bloqueios):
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
3. Salve como **`PS2_HDD.bat`** (`Tipo: Todos os arquivos (*.*)`).

### Uso no Dia a Dia
1. No PS2 (**OPL / RiptOPL**): Inicie o **NBD Server**.
2. No Windows: Dê duplo clique no **`PS2_HDD.bat`** e aperte **`1`** + **`Enter`**.
3. Se o Gerenciamento de Disco do Windows pedir para inicializar o disco, clique em **Cancelar** (nunca inicialize em MBR/GPT).
4. Abra o **PFS2 HDD Manager 2.0.0** para instalar/gerenciar jogos e arquivos.
5. Ao terminar: Feche o **PFS2 HDD Manager 2.0.0**, aperte **`Enter`** na janela do `PS2_HDD.bat` para desconectar tudo com segurança e feche o NBD Server no PS2.

> *Nota: Este guia e os scripts de automação foram desenvolvidos com assistência de IA e testados/validados em hardware real (PS2 Fat + RiptOPL + Windows 11 com Secure Boot ativado + PFS2 HDD Manager 2.0.0).*

# Tutorial PS2 Windows NBD (WSL2 + iSCSI + Secure Boot)

**Language / Idioma:** [English](#english) | [Português (PT-BR)](#português-pt-br)

---

## English

Mount a PlayStation 2 internal HDD over the local network on **Windows 11** as a native block device (`\\.\PhysicalDriveX`) using **NBD + WSL2 (Custom Kernel) + iSCSI**, keeping **Secure Boot 100% enabled** (no unsigned drivers or Test Mode required).

### Prerequisites
* **PlayStation 2** with an internal HDD and **OPL / RiptOPL** (with NBD Server support).
* **Windows 11** with **WSL2** enabled.
* **PFS2 HDD Manager 2.0.0** (or PFS BatchKit / HDL Dump).

---

### Part 1 — One-Time Setup (Compile WSL2 Kernel with NBD Support)

#### 1. Windows PowerShell (Run as Administrator)
Install Ubuntu on WSL2 (skip if already installed):
```powershell
wsl --install -d Ubuntu
```
*(Create your Linux username and password when the Ubuntu window opens).*

#### 2. Ubuntu Terminal (WSL2)
Install build dependencies, `cpio`, `nbd-client`, and `tgt` (Linux iSCSI target):
```bash
sudo apt update && sudo apt install -y build-essential flex bison libssl-dev libelf-dev bc dwarves python3 git cpio nbd-client tgt
```

Clone the official Microsoft WSL2 kernel source:
```bash
git clone --depth=1 -b linux-msft-wsl-6.6.y https://github.com/microsoft/WSL2-Linux-Kernel.git ~/wsl-kernel
cd ~/wsl-kernel
```

Enable **NBD (`CONFIG_BLK_DEV_NBD=y`)** and disable `DEBUG_INFO_BTF` (prevents build errors on GCC 14+):
```bash
cp Microsoft/config-wsl .config
./scripts/config --enable CONFIG_BLK_DEV_NBD
./scripts/config --disable CONFIG_DEBUG_INFO_BTF
make olddefconfig
```

Compile the kernel (`-Wno-error` ensures compatibility with newer GCC versions) and copy `bzImage` to `C:\`:
```bash
make -j$(nproc) HOSTCFLAGS="-Wno-error" KCFLAGS="-Wno-error"
mkdir -p /mnt/c/wsl-kernel
cp arch/x86/boot/bzImage /mnt/c/wsl-kernel/bzImage-nbd
```

#### 3. Windows PowerShell (Outside Ubuntu)
Point WSL2 to your custom kernel and shut down the VM:
```powershell
@"
[wsl2]
kernel=C:\wsl-kernel\bzImage-nbd
"@ | Out-File -FilePath "$env:USERPROFILE\.wslconfig" -Encoding ascii

wsl --shutdown
```
*(Wait 5 seconds and reopen **Ubuntu** from the Start Menu).*

---

### Part 2 — Automated All-in-One Script (`~/ps2.sh`)

Run this block once inside **Ubuntu (WSL2)** to create an interactive script that:
* Prompts for your PS2 IP on first launch and saves it to `~/.ps2_ip`.
* Connects NBD and exports the block device via iSCSI using `--bsoflags="sync"` (prevents fake RAM cache progress bars and ensures strict APA partition consistency).
* Automatically logs in and logs out of the **Windows iSCSI Initiator** (`iscsicli.exe`) regardless of Windows display language.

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

*(Note: Open **iSCSI Initiator** (`iscsicpl.exe`) once on Windows and click **Yes** if prompted to start the Microsoft iSCSI service automatically).*

---

### Part 3 — One-Click Windows Desktop Shortcut (`PS2_HDD.bat`)

Create a file named `PS2_HDD.bat` on your Windows Desktop with the following content (it automatically requests Administrator privileges required by `iscsicli.exe` and launches `~/ps2.sh`):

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

### Part 4 — Daily Workflow

1. **On PS2 (OPL / RiptOPL):** Ensure **HDD Device Start Mode** is set to `Auto` and **HDD Write Operations** is set to `On`, then go to Network settings and select **Start NBD Server**.
2. **On Windows 11:** Double-click `PS2_HDD.bat`, accept the UAC prompt, press **`1`** + **`Enter`**, and enter your Ubuntu `sudo` password.
3. **Important:** If Windows Disk Management asks to "Initialize Disk" (MBR/GPT), click **Cancel**. Open **PFS2 HDD Manager 2.0.0** to manage games, artwork (`ART`), cheats (`CHT`), or files via **PFS Explorer**.
4. **Disconnecting Safely:** Close **PFS2 HDD Manager 2.0.0** (and Task Manager if viewing the iSCSI disk), press **`ENTER`** in the `PS2_HDD.bat` window, and wait for `>>> SAFELY DISCONNECTED!` before closing the NBD Server on the PS2.

---

## Português (PT-BR)

Monte o HD interno do **PlayStation 2** pela rede local no **Windows 11** como um disco físico real (`\\.\PhysicalDriveX`) usando **NBD + WSL2 (Kernel Customizado) + iSCSI**, mantendo o **Secure Boot 100% ativado** (sem precisar instalar drivers não assinados ou ativar o Modo de Teste do Windows).

### Pré-requisitos
* **PlayStation 2** com HD interno e **OPL / RiptOPL** (com suporte a NBD Server).
* **Windows 11** com **WSL2** ativado.
* **PFS2 HDD Manager 2.0.0** (ou PFS BatchKit / HDL Dump).

---

### Parte 1 — Configuração Única (Compilar Kernel WSL2 com Suporte a NBD)

#### 1. PowerShell do Windows (como Administrador)
Instale o Ubuntu no WSL2 (pule se já estiver instalado):
```powershell
wsl --install -d Ubuntu
```
*(Crie seu usuário e senha Linux quando a janela do Ubuntu abrir).*

#### 2. Terminal do Ubuntu (WSL2)
Instale as dependências de compilação, `cpio`, `nbd-client` e `tgt` (servidor iSCSI do Linux):
```bash
sudo apt update && sudo apt install -y build-essential flex bison libssl-dev libelf-dev bc dwarves python3 git cpio nbd-client tgt
```

Baixe o código-fonte oficial do kernel WSL2 da Microsoft:
```bash
git clone --depth=1 -b linux-msft-wsl-6.6.y https://github.com/microsoft/WSL2-Linux-Kernel.git ~/wsl-kernel
cd ~/wsl-kernel
```

Ative o módulo **NBD (`CONFIG_BLK_DEV_NBD=y`)** e desative o `DEBUG_INFO_BTF` (evita erro de compilação no GCC 14+):
```bash
cp Microsoft/config-wsl .config
./scripts/config --enable CONFIG_BLK_DEV_NBD
./scripts/config --disable CONFIG_DEBUG_INFO_BTF
make olddefconfig
```

Compile o kernel (`-Wno-error` garante compatibilidade com versões recentes do GCC) e copie o `bzImage` para o `C:\`:
```bash
make -j$(nproc) HOSTCFLAGS="-Wno-error" KCFLAGS="-Wno-error"
mkdir -p /mnt/c/wsl-kernel
cp arch/x86/boot/bzImage /mnt/c/wsl-kernel/bzImage-nbd
```

#### 3. PowerShell do Windows (Fora do Ubuntu)
Aponte o WSL2 para o kernel customizado e reinicie a VM:
```powershell
@"
[wsl2]
kernel=C:\wsl-kernel\bzImage-nbd
"@ | Out-File -FilePath "$env:USERPROFILE\.wslconfig" -Encoding ascii

wsl --shutdown
```
*(Aguarde 5 segundos e abra o **Ubuntu** novamente pelo menu Iniciar).*

---

### Parte 2 — Script Único Automatizado (`~/ps2.sh`)

Cole este bloco uma única vez dentro do **Ubuntu (WSL2)** para criar um script interativo que:
* Pede o IP do seu PS2 na primeira abertura e salva em `~/.ps2_ip`.
* Conecta o NBD e exporta o disco via iSCSI com `--bsoflags="sync"` (evita barras de progresso falsas pelo cache da RAM e garante consistência total da tabela APA).
* Conecta e desconecta automaticamente o **Iniciador iSCSI do Windows** (`iscsicli.exe`) em qualquer idioma (PT-BR ou EN-US).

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

*(Nota: Abra o **Iniciador iSCSI** (`iscsicpl.exe`) no Windows uma única vez e clique em **Sim** caso pergunte se deseja iniciar o serviço iSCSI da Microsoft).*

---

### Parte 3 — Atalho de Duplo Clique na Área de Trabalho (`PS2_HDD.bat`)

Crie um arquivo chamado `PS2_HDD.bat` na sua Área de Trabalho do Windows com o conteúdo abaixo (ele solicita permissão de Administrador automaticamente para o `iscsicli.exe` e abre o `~/ps2.sh`):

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

### Parte 4 — Uso no Dia a Dia

1. **No PS2 (OPL / RiptOPL):** Deixe **HDD Device Start Mode** em `Auto` e **HDD Write Operations** em `On`, entre nas configurações de rede e inicie o **Start NBD Server**.
2. **No Windows 11:** Dê duplo clique no `PS2_HDD.bat`, aceite o prompt de Administrador, aperte **`1`** + **`Enter`** e digite sua senha `sudo` do Ubuntu.
3. **Importante:** Se o Windows pedir para "Inicializar Disco" (MBR/GPT) no Gerenciamento de Disco, clique em **Cancelar**. Abra o **PFS2 HDD Manager 2.0.0** para gerenciar jogos, capas (`ART`), cheats (`CHT`) ou arquivos pelo **PFS Explorer**.
4. **Desconectar com Segurança:** Feche o **PFS2 HDD Manager 2.0.0** (e o Gerenciador de Tarefas se estiver visualizando o disco iSCSI), aperte **`ENTER`** na janela do `PS2_HDD.bat` e aguarde a mensagem `>>> SAFELY DISCONNECTED!` antes de sair do NBD Server no PS2.

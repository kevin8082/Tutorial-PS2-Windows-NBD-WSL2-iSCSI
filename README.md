# Tutorial PS2 Windows NBD (WSL2 + iSCSI + Secure Boot)

**Language / Idioma:** [English](#english) | [Português (PT-BR)](#português-pt-br)

---

## English

> *Note: This guide and automation scripts were created with AI assistance and thoroughly tested/verified step-by-step on real hardware (PS2 Fat + RiptOPL + Windows 11 with Secure Boot enabled + PFS2 HDD Manager 2.0.0).*

Mount your PlayStation 2 internal HDD over the network on Windows 11 (`NBD -> WSL2 -> iSCSI`) **without disabling Secure Boot** or enabling Test Signing, allowing full block-level access in **PFS2 HDD Manager 2.0.0**.

> **Prerequisite:** Hardware Virtualization (`Intel VT-x` / `AMD-V` / `SVM Mode`) must be enabled in your motherboard BIOS for WSL2 to work.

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
* **Language-independent Windows iSCSI automation:** Automatically connects and disconnects via native Windows PowerShell cmdlets (`Connect-IscsiTarget -IsPersistent:$false` / `Disconnect-IscsiTarget`), avoiding persistent favorite targets stuck in *"Reconnecting..."*.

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
    /mnt/c/Windows/System32/WindowsPowerShell/v1.0/powershell.exe -NoProfile -Command "Disconnect-IscsiTarget -NodeAddress '$TARGET' -Confirm:\$false -ErrorAction SilentlyContinue; Remove-IscsiTargetPortal -TargetPortalAddress 127.0.0.1 -Confirm:\$false -ErrorAction SilentlyContinue"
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
            sudo nbd-client "$IP" 10809 /dev/nbd0

            echo "[2/4] Exporting block device via Linux iSCSI (sync mode)..."
            sudo service tgt start
            sudo tgtadm --lld iscsi --op new --mode target --tid 1 -T "$TARGET"
            sudo tgtadm --lld iscsi --op new --mode logicalunit --tid 1 --lun 1 -b /dev/nbd0 --bsoflags="sync"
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

### Daily Workflow
1. On PS2 (**OPL / RiptOPL**): Enable **HDD Write Operations = On**, then start **NBD Server**.
2. Double-click **`PS2_HDD.bat`** on your Windows Desktop and press **`1`** + **`Enter`**.
3. Open **PFS2 HDD Manager 2.0.0** (if Windows Disk Management asks to initialize the disk, click **Cancel**).
4. When finished, close **PFS2 HDD Manager 2.0.0**, press **`Enter`** inside the terminal window to safely flush and disconnect everything, and exit the NBD Server on PS2.

---

## Português (PT-BR)

> *Nota: Este guia e os scripts de automação foram desenvolvidos com assistência de IA e testados/validados passo a passo em hardware real (PS2 Fat + RiptOPL + Windows 11 com Secure Boot ativado + PFS2 HDD Manager 2.0.0).*

Monte o HD interno do PlayStation 2 pela rede no Windows 11 (`NBD -> WSL2 -> iSCSI`) **sem desligar o Secure Boot** nem ativar o Modo de Teste, garantindo acesso completo em nível de bloco no **PFS2 HDD Manager 2.0.0**.

> **Pré-requisito:** A virtualização por hardware (`Intel VT-x` / `AMD-V` / `SVM Mode`) precisa estar ativada na BIOS da sua placa-mãe para o WSL2 funcionar.

### Parte 1 — Preparação Única (Instalar WSL2 + Compilar Kernel Customizado com Suporte a NBD)

**1. No PowerShell do Windows (como Administrador):**
Instale o Ubuntu no WSL2 (pule se já estiver instalado):
```powershell
wsl --install -d Ubuntu
```
*(Crie seu usuário e senha Linux quando a janela do Ubuntu abrir).*

**2. Dentro do terminal do Ubuntu (WSL2):**
Instale todas as ferramentas necessárias (incluindo `cpio`, `nbd-client` e `tgt`):
```bash
sudo apt update && sudo apt install -y build-essential flex bison libssl-dev libelf-dev bc dwarves python3 git cpio nbd-client tgt
```

Baixe o código-fonte oficial do kernel WSL2 da Microsoft:
```bash
git clone --depth=1 -b linux-msft-wsl-6.6.y https://github.com/microsoft/WSL2-Linux-Kernel.git ~/wsl-kernel
cd ~/wsl-kernel
```

Habilite o módulo **NBD (`CONFIG_BLK_DEV_NBD=y`)** e desative o `DEBUG_INFO_BTF` (evita erro de compilação no GCC 14+):
```bash
cp Microsoft/config-wsl .config
./scripts/config --set-val CONFIG_BLK_DEV_NBD y
./scripts/config --disable CONFIG_DEBUG_INFO_BTF
make olddefconfig
```

Compile o kernel e copie o `bzImage` para `C:\wsl-kernel\` no Windows:
```bash
make -j$(nproc) HOSTCFLAGS="-Wno-error" KCFLAGS="-Wno-error"
mkdir -p /mnt/c/wsl-kernel
cp arch/x86/boot/bzImage /mnt/c/wsl-kernel/bzImage-nbd
```

**3. De volta ao PowerShell do Windows (fora do Ubuntu):**
Aponte o WSL2 para o kernel customizado e reinicie o WSL:
```powershell
@"
[wsl2]
kernel=C:\\wsl-kernel\\bzImage-nbd
"@ | Out-File -FilePath "$env:USERPROFILE\.wslconfig" -Encoding ascii
wsl --shutdown
```
*(Aguarde 5 segundos e abra o Ubuntu novamente pelo menu Iniciar).*

---

### Parte 2 — Criar o Script Interativo Totalmente Automatizado (`~/ps2.sh`)

Cole este bloco uma única vez dentro do **Ubuntu (WSL2)** para criar o `~/ps2.sh`. Ele inclui:
* **Configuração inicial de IP:** Pergunta o IP do seu PS2 na primeira execução e salva em `~/.ps2_ip` para conectar com 1 tecla nas próximas vezes.
* **`--bsoflags="sync"`:** Força gravação síncrona (*write-through*) para o **PFS2 HDD Manager 2.0.0** exibir progresso/velocidade reais e evitar corrupção na tabela APA.
* **Automação iSCSI independente de idioma:** Conecta e desconecta automaticamente no Windows via cmdlets nativos do PowerShell (`Connect-IscsiTarget -IsPersistent:$false` / `Disconnect-IscsiTarget`), evitando destinos favoritos presos em *"Reconectando-se..."*.

```bash
cat << 'EOF' > ~/ps2.sh
#!/bin/bash
CONFIG_FILE="$HOME/.ps2_ip"
TARGET="iqn.2026-12.ps2:hdd"
ISCSICLI="/mnt/c/Windows/System32/iscsicli.exe"

if [ ! -f "$CONFIG_FILE" ]; then
    clear
    echo "=========================================="
    echo "     CONFIGURACAO INICIAL - IP DO PS2     "
    echo "=========================================="
    read -p "Digite o endereco IP do seu PS2 (ex: 192.168.100.6): " SAVED_IP
    echo "$SAVED_IP" > "$CONFIG_FILE"
fi

DEFAULT_IP=$(cat "$CONFIG_FILE")

disconnect_windows() {
    echo "Desconectando destino iSCSI no Windows..."
    /mnt/c/Windows/System32/WindowsPowerShell/v1.0/powershell.exe -NoProfile -Command "Disconnect-IscsiTarget -NodeAddress '$TARGET' -Confirm:\$false -ErrorAction SilentlyContinue; Remove-IscsiTargetPortal -TargetPortalAddress 127.0.0.1 -Confirm:\$false -ErrorAction SilentlyContinue"
}

while true; do
    clear
    echo "=========================================="
    echo "    GERENCIADOR PS2 NBD -> iSCSI (AUTO)   "
    echo "=========================================="
    echo "1) Conectar PS2 ($DEFAULT_IP)"
    echo "2) Alterar IP salvo do PS2 e Conectar"
    echo "3) Desconectar / limpar sessao"
    echo "0) Sair"
    echo "------------------------------------------"
    read -p "Selecione uma opcao: " OPTION

    case "$OPTION" in
        1|2)
            if [ "$OPTION" == "2" ]; then
                read -p "Digite o novo endereco IP do PS2: " IP
                echo "$IP" > "$CONFIG_FILE"
                DEFAULT_IP="$IP"
            else
                IP="$DEFAULT_IP"
            fi

            echo ""
            echo "[1/4] Carregando modulo NBD e conectando em $IP..."
            sudo modprobe nbd max_part=8 2>/dev/null
            sudo nbd-client "$IP" 10809 /dev/nbd0

            echo "[2/4] Exportando dispositivo de bloco via iSCSI do Linux (modo sync)..."
            sudo service tgt start
            sudo tgtadm --lld iscsi --op new --mode target --tid 1 -T "$TARGET"
            sudo tgtadm --lld iscsi --op new --mode logicalunit --tid 1 --lun 1 -b /dev/nbd0 --bsoflags="sync"
            sudo tgtadm --lld iscsi --op bind --mode target --tid 1 -I ALL

            echo "[3/4] Conectando automaticamente ao Iniciador iSCSI do Windows..."
            /mnt/c/Windows/System32/WindowsPowerShell/v1.0/powershell.exe -NoProfile -Command "New-IscsiTargetPortal -TargetPortalAddress 127.0.0.1 -ErrorAction SilentlyContinue | Out-Null; Connect-IscsiTarget -NodeAddress '$TARGET' -IsPersistent:\$false -ErrorAction SilentlyContinue | Out-Null"

            echo ""
            echo ">>> CONECTADO! Voce ja pode abrir o PFS2 HDD Manager 2.0.0."
            echo ">>> LEMBRETE: Feche o PFS2 HDD Manager antes de desconectar."
            echo ""
            read -p "Pressione [ENTER] aqui quando estiver pronto para DESCONECTAR..."

            echo ""
            echo "[4/4] Desconectando Windows, iSCSI e NBD com seguranca..."
            disconnect_windows
            sudo tgtadm --lld iscsi --op delete --force --mode target --tid 1
            sudo nbd-client -d /dev/nbd0
            echo ">>> DESCONECTADO COM SEGURANCA! Voce ja pode fechar o NBD Server no PS2."
            read -p "Pressione [ENTER] para voltar ao menu..."
            ;;
        3)
            echo ""
            echo "Limpando sessoes do Windows, iSCSI e NBD..."
            disconnect_windows
            sudo tgtadm --lld iscsi --op delete --force --mode target --tid 1 2>/dev/null
            sudo nbd-client -d /dev/nbd0 2>/dev/null
            echo ">>> Limpeza concluida!"
            read -p "Pressione [ENTER] para voltar ao menu..."
            ;;
        0)
            echo "Saindo..."
            exit 0
            ;;
        *)
            echo "Opcao invalida!"
            sleep 1
            ;;
    esac
done
EOF

chmod +x ~/ps2.sh
```

---

### Parte 3 — Atalho de Duplo Clique na Área de Trabalho do Windows (`PS2_HDD.bat`)

*(Pré-requisito: Abra o **Iniciador iSCSI** (`iscsicpl.exe`) uma única vez no Windows e clique em **Sim** caso peça para iniciar o serviço Microsoft iSCSI).*

Crie um arquivo chamado **`PS2_HDD.bat`** na Área de Trabalho do Windows com o conteúdo abaixo (já se auto-eleva como Administrador para o iSCSI do Windows):
```bat
@echo off
net session >nul 2>&1
if %errorLevel% neq 0 (
    powershell -Command "Start-Process '%~f0' -Verb RunAs"
    exit /b
)
title Gerenciador PS2 NBD - iSCSI
wsl.exe -d Ubuntu bash -c "~/ps2.sh"
```

### Uso no Dia a Dia
1. No PS2 (**OPL / RiptOPL**): Deixe **HDD Write Operations = On** e inicie o **NBD Server**.
2. Dê duplo clique no **`PS2_HDD.bat`** na Área de Trabalho do Windows e aperte **`1`** + **`Enter`**.
3. Abra o **PFS2 HDD Manager 2.0.0** (se o Gerenciamento de Disco do Windows pedir para inicializar o disco, clique em **Cancelar**).
4. Ao terminar, feche o **PFS2 HDD Manager 2.0.0**, aperte **`Enter`** na janela do terminal para desconectar tudo com segurança e feche o NBD Server no PS2.

# Guia de Configuração em Português: Ponte PS2 NBD → WSL2 → iSCSI (Windows 11)

> 🇺🇸 **[Prefer reading in English? Click here for the English Guide (`README.en.md`)](README.en.md)**  
> 📊 **[Ver Notas Técnicas e Benchmarks de DVD9 (`docs/TECHNICAL_NOTES.md`)](../docs/TECHNICAL_NOTES.md)**

Este guia mostra como montar o HD interno do seu PlayStation 2 pela rede no **Windows 11** com o **Secure Boot ativado** e **zero drivers não assinados**, permitindo que o **PFS2 HDD Manager** (e outras ferramentas de PS2 para Windows) leia e grave jogos, capas e saves diretamente via cabo de rede (Ethernet).

---

## Por Que Essa Arquitetura?

Clientes NBD nativos do Windows dependem de drivers de kernel não assinados que exigem desativar o Secure Boot ou ativar o Modo de Teste (Test Signing). Ao rotear a exportação NBD do PS2 através de um **kernel Linux leve no WSL2** e expô-la de volta para o Windows usando o **Iniciador iSCSI da Microsoft** (nativo e assinado), você obtém:

* **Compatibilidade total com Secure Boot e Windows 11** (drivers 100% assinados pela Microsoft).
* **Relatório real de progresso sincronizado em hardware** (`--bsoflags="sync"`), impedindo que o cache de memória do Linux (Dirty Page Cache) informe velocidades falsas de transferência.
* **Ajuste de meio-buffer do IOP do PS2 (`32 KB` / `X/2`):** Limita as requisições de bloco NBD (`max_sectors_kb=32`) à metade do buffer DMA de `64 KB` do IOP do PS2 junto com segmentos TCP/iSCSI de `64 KB`, maximizando a estabilidade para gerenciar o HD, capas, saves e jogos pequenos/médios *(nota: para ISOs grandes de `DVD5`/`DVD9` acima de ~2,5 GB, recomenda-se o **HDL Game Installer** devido às limitações físicas do IOP do PS2 — veja [docs/TECHNICAL_NOTES.md](../docs/TECHNICAL_NOTES.md))*.

---

## Pré-requisitos

1. **Virtualização de Hardware** (`Intel VT-x` / `AMD-V` / `SVM Mode`) ativada na BIOS da placa-mãe para que o WSL2 funcione.
2. **PlayStation 2 (Fat)** com HD/SSD interno e Network Adapter oficial (ou setup compatível com NBD) rodando **OPL** ou **RiptOPL** com o **NBD Server** iniciado.
3. **Conexão Ethernet** (cabo de rede direto entre PC e PS2 ou conectado via roteador/switch).
4. **PFS2 HDD Manager** (`v2.0.0` ou superior).

---

### Parte 1 — Configuração Única (Instalar WSL2 + Compilar Kernel Personalizado com Suporte NBD)

**1. No Windows PowerShell (como Administrador):**
Instale o Ubuntu no WSL2 (pule esta etapa se já estiver instalado):
```powershell
wsl --install -d Ubuntu
```
*(Crie seu nome de usuário e senha do Linux quando a janela do Ubuntu abrir).*

**2. Dentro do terminal do Ubuntu (WSL2):**
Instale todos os pacotes necessários de compilação e iSCSI (incluindo `cpio`, `nbd-client` e `tgt`):
```bash
sudo apt update && sudo apt install -y build-essential flex bison libssl-dev libelf-dev bc dwarves python3 git cpio nbd-client tgt
```

Clone o código-fonte oficial do kernel WSL2 da Microsoft:
```bash
git clone --depth=1 -b linux-msft-wsl-6.6.y https://github.com/microsoft/WSL2-Linux-Kernel.git ~/wsl-kernel
cd ~/wsl-kernel
```

Ative o **NBD (`CONFIG_BLK_DEV_NBD=y`)** e desative `DEBUG_INFO_BTF` (evita erros de compilação no GCC 14+):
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

**3. De volta ao Windows PowerShell (fora do Ubuntu):**
Aponte o WSL2 para o seu kernel personalizado e reinicie o WSL:
```powershell
@"
[wsl2]
kernel=C:\\wsl-kernel\\bzImage-nbd
"@ | Out-File -FilePath "$env:USERPROFILE\.wslconfig" -Encoding ascii
wsl --shutdown
```
*(Aguarde 5 segundos e abra o Ubuntu novamente pelo Menu Iniciar).*

---

### Parte 2 — Criar o Script Interativo Totalmente Automatizado (`~/ps2.sh`)

Execute este bloco uma única vez dentro do **Ubuntu (WSL2)** para criar o arquivo `~/ps2.sh`. Ele conta com:
* **Configuração inicial de IP:** Solicita o IP do seu PS2 na primeira execução e salva em `~/.ps2_ip` para conexões futuras com apenas uma tecla.
* **`--bsoflags="sync"`:** Força a sincronização direta (write-through) para que o **PFS2 HDD Manager 2.0.0** exiba velocidades e progresso reais, além de evitar corrupção na partição APA.
* **Ajuste de meio-buffer do IOP do PS2 (`32 KB` / `X/2`):** Limita o TCP (`128 KB`), requisições de bloco NBD (`-b 4096` / `max_sectors_kb=32`) e segmentos iSCSI (`65536`) à metade do buffer nativo de `64 KB` do IOP do PS2, evitando saturação imediata durante o gerenciamento do HD e transferências menores.
* **Automação iSCSI no Windows independente de idioma:** Conecta e desconecta automaticamente via cmdlets nativos do PowerShell (`Connect-IscsiTarget -IsPersistent:$false` / `Disconnect-IscsiTarget`), evitando destinos favoritos persistentes presos em *"Reconectando..."*.

```bash
cat << 'EOF' > ~/ps2.sh
#!/bin/bash
CONFIG_FILE="$HOME/.ps2_ip"
TARGET="iqn.2026-12.ps2:hdd"

if [ ! -f "$CONFIG_FILE" ]; then
    clear
    echo "=========================================="
    echo "     CONFIGURACAO INICIAL - IP DO PS2     "
    echo "=========================================="
    read -p "Digite o endereco IP do seu PS2 (ex: 192.168.100.6): " SAVED_IP
    echo "$SAVED_IP" > "$CONFIG_FILE"
fi

DEFAULT_IP=$(cat "$CONFIG_FILE")

disconnect_session() {
    echo "Desconectando destino iSCSI no Windows e restaurando configuracoes padrao do buffer TCP do WSL2..."
    /mnt/c/Windows/System32/WindowsPowerShell/v1.0/powershell.exe -NoProfile -Command "Disconnect-IscsiTarget -NodeAddress '$TARGET' -Confirm:\$false -ErrorAction SilentlyContinue; Remove-IscsiTargetPortal -TargetPortalAddress 127.0.0.1 -Confirm:\$false -ErrorAction SilentlyContinue"
    sudo sysctl -w net.ipv4.tcp_wmem="4096 16384 4194304" >/dev/null 2>&1
    sudo sysctl -w net.ipv4.tcp_rmem="4096 131072 6291456" >/dev/null 2>&1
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
            sudo sysctl -w net.ipv4.tcp_wmem="4096 65536 131072" >/dev/null
            sudo sysctl -w net.ipv4.tcp_rmem="4096 65536 131072" >/dev/null
            sudo nbd-client -b 4096 "$IP" 10809 /dev/nbd0
            echo 32 | sudo tee /sys/block/nbd0/queue/max_sectors_kb >/dev/null
            echo none | sudo tee /sys/block/nbd0/queue/scheduler >/dev/null 2>&1

            echo "[2/4] Exportando dispositivo de bloco via iSCSI do Linux (modo sync)..."
            sudo service tgt start
            sudo tgtadm --lld iscsi --op new --mode target --tid 1 -T "$TARGET"
            sudo tgtadm --lld iscsi --op new --mode logicalunit --tid 1 --lun 1 -b /dev/nbd0 --bsoflags="sync"
            sudo tgtadm --lld iscsi --op update --mode target --tid 1 --name MaxRecvDataSegmentLength --value 65536
            sudo tgtadm --lld iscsi --op update --mode target --tid 1 --name MaxXmitDataSegmentLength --value 65536
            sudo tgtadm --lld iscsi --op update --mode target --tid 1 --name FirstBurstLength --value 65536
            sudo tgtadm --lld iscsi --op update --mode target --tid 1 --name MaxBurstLength --value 65536   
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
            disconnect_session
            sudo tgtadm --lld iscsi --op delete --force --mode target --tid 1
            sudo nbd-client -d /dev/nbd0
            echo ">>> DESCONECTADO COM SEGURANCA! Voce ja pode fechar o NBD Server no PS2."
            read -p "Pressione [ENTER] para voltar ao menu..."
            ;;
        3)
            echo ""
            echo "Limpando sessoes do Windows, iSCSI e NBD..."
            disconnect_session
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

### Parte 3 — Atalho de Um Clique na Área de Trabalho do Windows (`PS2_HDD.bat`)

*(Pré-requisito: Abra o **Iniciador iSCSI** (`iscsicpl.exe`) uma vez no Windows e clique em **Sim** caso seja solicitado a iniciar o serviço iSCSI da Microsoft).*

Crie um arquivo chamado **`PS2_HDD.bat`** na Área de Trabalho do Windows com o conteúdo abaixo (solicita permissão de Administrador automaticamente para o iSCSI do Windows):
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

---

### Uso no Dia a Dia
1. No PS2 (**OPL / RiptOPL**): Deixe **HDD Write Operations = On** e inicie o **NBD Server**.
2. Dê duplo clique no **`PS2_HDD.bat`** na Área de Trabalho do Windows e aperte **`1`** + **`Enter`**.
3. Abra o **PFS2 HDD Manager 2.0.0** (se o Gerenciamento de Disco do Windows pedir para inicializar o disco, clique em **Cancelar**).
4. Ao terminar, feche o **PFS2 HDD Manager 2.0.0**, aperte **`Enter`** na janela do terminal para desconectar tudo com segurança e feche o NBD Server no PS2.

---

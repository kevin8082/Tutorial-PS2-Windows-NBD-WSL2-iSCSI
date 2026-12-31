# PS2 NBD to iSCSI Bridge for Windows 11 (Secure Boot Enabled)

A clean, automated **WSL2 + NBD + iSCSI** bridge that allows **PFS2 HDD Manager** (and other Windows PS2 tools) to access your PlayStation 2 internal HDD over the network on **Windows 11** — **without disabling Secure Boot, enabling Test Signing, or installing unsigned drivers**.

Validated on real hardware (**PS2 Fat SCPH-50011 + Official Network Adapter + SATA HDD**) across **CD-ROM**, **DVD5**, and **DVD9 (7.93 GiB / 8.52 GB)** stress tests using standard NBD/iSCSI block alignment alongside `--bsoflags="sync"` (which preserves full 3D Browser 2.0 partition icon editing in **PFS2 HDD Manager**) — mapping both the maximum sustained throughput (`~0.50 MB/s`) and the `~90-minute` (`~2.5 GiB`) continuous session ceiling of the PS2 IOP's `nbdsvr` implementation.

---

## Choose Your Language / Escolha seu Idioma

* 🇺🇸 **[English Setup Guide (`tutorial/README.en.md`)](tutorial/README.en.md)** — Complete step-by-step installation, automated scripts, and usage instructions.
* 🇧🇷 **[Guia de Instalação em Português (`tutorial/README.pt-BR.md`)](tutorial/README.pt-BR.md)** — Passo a passo completo, scripts automatizados e instruções de uso.

---

## Technical Findings & Benchmarks

* 📊 **[Technical Notes & DVD9 Benchmarks (docs/TECHNICAL_NOTES.md)](docs/TECHNICAL_NOTES.md)** — Engineering analysis of the PS2 IOP 64 KB buffer bottleneck, 32 KB (`X/2`) half-buffer tuning, full **God of War 1 (DVD9)** benchmark, and **IOP Part 2: Electric Boogaloo — Buffer Issues** (**God of War II** `64 KB` vs. `32 KB` failure telemetry & annotated scripts).

---

## Companion Tool

- 🛠️ **[PS2-Game-Bench](https://github.com/kevin8082/PS2-Game-Bench)** — Standalone Windows PowerShell CLI (shared *as-is*) that unifies batch **HDL Server** installs (`CD` BIN/CUE auto-conversion + `DVD5`/`DVD9` via `hdl_dump` at ~5 MB/s) and one-key **WSL2 NBD-to-iSCSI** (`~/ps2.sh`) launching in a single menu.

---

## When Should I Use This?

| Use Case | Recommended Method |
| :--- | :--- |
| **Initial bulk setup** (copying an entire library of 50+ games at once) | Connect the SATA HDD directly to your PC via SATA/USB adapter |
| **Large PS2 games** (`DVD5` / `DVD9` ISOs, such as *God of War I & II*) | Use **HDL Server** (`HDLD_SVR` / **[PS2-Game-Bench](https://github.com)**) at **~5.0–5.45 MB/s** (`~43.7 Mbps`) over UDP, then customize 3D icons/art via NBD |
| **Everyday maintenance & PS1 titles** (OPL cover art, 3D Browser 2.0 partition icons, `.cfg` files, saves, `+OPL` management, or PS1 `POPS` games) | **Use this NBD → iSCSI network bridge** (zero disassembly, one-click connection, Secure Boot enabled) |

---

## Credits & Transparency

* **[PFS2 HDD Manager](https://github.com/GDX-X/PFS2-HDD-Manager/)** by GDX-X
* **[OPL](https://github.com/ps2homebrew/open-ps2-loader) / [RiptOPL](https://github.com/NathanNeurotic/RiptOPL) NBD Server** by the PS2 Homebrew Community
* *Full Disclosure:* AI assistance was used during the technical research, packet-alignment diagnosis, script automation, and bilingual documentation of this project, with all findings empirically tested and validated on physical PlayStation 2 hardware.

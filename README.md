# PS2 NBD to iSCSI Bridge for Windows 11 (Secure Boot Enabled)

A clean, automated **WSL2 + NBD + iSCSI** bridge that allows **PFS2 HDD Manager** (and other Windows PS2 tools) to access your PlayStation 2 internal HDD over the network on **Windows 11** — **without disabling Secure Boot, enabling Test Signing, or installing unsigned drivers**.

Validated on real hardware (**PS2 Fat SCPH-50011 + Official Network Adapter + SATA HDD**) across **CD-ROM**, **DVD5**, and **DVD9 (7.93 GiB / 8.52 GB)** stress tests using a **32 KB (`X/2`) IOP half-buffer tuning** — mapping both the maximum sustained throughput (`~0.50 MB/s`) and the ~90-minute (`~2.5 GiB`) continuous session ceiling of the PS2 IOP's `nbdsvr` implementation.

---

## Choose Your Language / Escolha seu Idioma

* 🇺🇸 **[English Setup Guide (`tutorial/README.en.md`)](tutorial/README.en.md)** — Complete step-by-step installation, automated scripts, and usage instructions.
* 🇧🇷 **[Guia de Instalação em Português (`tutorial/README.pt-BR.md`)](tutorial/README.pt-BR.md)** — Passo a passo completo, scripts automatizados e instruções de uso.

---

## Technical Findings & Benchmarks

* 📊 **Technical Notes & DVD9 Benchmarks (`docs/TECHNICAL_NOTES.md`)** — Engineering analysis of the PS2 IOP 64 KB buffer bottleneck, 32 KB (`X/2`) half-buffer tuning, full **God of War 1 (DVD9)** benchmark, and **IOP Part 2: Electric Boogaloo — Buffer Issues** (**God of War II** `64 KB` vs. `32 KB` failure telemetry & annotated scripts).

---

## When Should I Use This?

## When Should I Use This?

| Use Case | Recommended Method |
| :--- | :--- |
| **Initial bulk setup** (copying an entire library of 50+ games at once) | Connect the SATA HDD directly to your PC via SATA/USB adapter |
| **Large individual games** (`DVD5` / `DVD9` ISOs over ~2.5 GB, such as *God of War II*) | Use **HDL Game Installer** (`~2.0–2.4 MB/s` over UDP), then manage art/configs via NBD |
| **Everyday maintenance** (OPL cover art, 3D Browser 2.0 icons, `.cfg` files, saves, `+OPL` management, or small games) | **Use this NBD → iSCSI network bridge** (zero disassembly, one-click connection, Secure Boot enabled) |

---

## Credits & Transparency

* **[PFS2 HDD Manager](https://github.com/GDX-X/PFS2-HDD-Manager/)** by GDX-X
* **[OPL](https://github.com/ps2homebrew/open-ps2-loader) / [RiptOPL](https://github.com/NathanNeurotic/RiptOPL) NBD Server** by the PS2 Homebrew Community
* *Full Disclosure:* AI assistance was used during the technical research, packet-alignment diagnosis, script automation, and bilingual documentation of this project, with all findings empirically tested and validated on physical PlayStation 2 hardware.

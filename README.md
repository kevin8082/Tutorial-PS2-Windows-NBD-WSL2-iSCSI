# PS2 NBD to iSCSI Bridge for Windows 11 (Secure Boot Enabled)

A clean, automated **WSL2 + NBD + iSCSI** bridge that allows **PFS2 HDD Manager** (and other Windows PS2 tools) to access your PlayStation 2 internal HDD over the network on **Windows 11** — **without disabling Secure Boot, enabling Test Signing, or installing unsigned drivers**.

Validated on real hardware (**PS2 Fat SCPH-50011 + Official Network Adapter + SATA HDD**) across full **CD-ROM**, **DVD5**, and **DVD9 (7.93 GiB / 8.52 GB)** transfers using a **64 KB IOP-aligned buffer architecture** to prevent network timeouts and buffer overflows.

---

## Choose Your Language / Escolha seu Idioma

* 🇺🇸 **[English Setup Guide (`tutorial/README.en.md`)](tutorial/README.en.md)** — Complete step-by-step installation, automated scripts, and usage instructions.
* 🇧🇷 **[Guia de Instalação em Português (`tutorial/README.pt-BR.md`)](tutorial/README.pt-BR.md)** — Passo a passo completo, scripts automatizados e instruções de uso.

---

## Technical Findings & Benchmarks

* 📊 **[Technical Notes & DVD9 Benchmarks (`docs/TECHNICAL_NOTES.md`)](docs/TECHNICAL_NOTES.md)** — Engineering analysis of the PS2 IOP 64 KB buffer bottleneck, 4-layer packet alignment (`TCP / NBD / iSCSI`), and full **God of War 1 (DVD9)** stress-test results.

---

## When Should I Use This?

| Use Case | Recommended Method |
| :--- | :--- |
| **Initial bulk setup** (copying an entire library of 50+ games at once) | Connect the SATA HDD directly to your PC via SATA/USB adapter |
| **Everyday maintenance** (adding 1–2 new games, PS1 games, OPL cover art, configs, or saves) | **Use this NBD → iSCSI network bridge** (zero disassembly, one-click connection) |

---

## Credits & Transparency

* **[PFS2 HDD Manager](https://github.com/GDX-X/PFS2-HDD-Manager/)** by GDX-X
* **[OPL](https://github.com/ps2homebrew/open-ps2-loader) / [RiptOPL](https://github.com/NathanNeurotic/RiptOPL) NBD Server** by the PS2 Homebrew Community
* *Full Disclosure:* AI assistance was used during the technical research, packet-alignment diagnosis, script automation, and bilingual documentation of this project, with all findings empirically tested and validated on physical PlayStation 2 hardware.

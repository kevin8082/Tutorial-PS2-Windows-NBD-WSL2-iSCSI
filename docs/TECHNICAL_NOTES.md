# Technical Notes & DVD9 Benchmarks

## Hardware & Environment Tested
* **Console:** PlayStation 2 Fat (`SCPH-50011`, NTSC-U/C)
* **Storage Adapter:** Official Sony Network Adapter + BitFunx Internal SATA Upgrade Board (`V2.0`, JMicron `JM20330`) + `7200 RPM` SATA HDD
* **PS2 Server:** RiptOPL NBD Server over `100BASE-TX` Fast Ethernet
* **Host:** Windows 11 (Secure Boot Enabled) + WSL2 Custom Kernel (`CONFIG_BLK_DEV_NBD=y`) + `tgt` iSCSI (`--bsoflags="sync"`)
* **Client Software:** PFS2 HDD Manager `v2.0.0`
* **Validated Media & Titles:** **CD-ROM** (*Oni*, `SLUS_200.64`), **DVD5** (*Rygar: The Legendary Adventure*, `SLUS_204.71`), and **DVD9** (*God of War*, `SCUS_973.99` — `7.93 GiB`) — all transferred over NBD/iSCSI and booted directly on real PS2 hardware.


---

## Architectural Concept: Why iSCSI as a Bridge?

Connecting a PS2 NBD server directly to Windows 11 hits a fundamental platform gap: Windows has no built-in NBD client, and third-party Windows NBD drivers (`wnbd` / Dokan) require unsigned kernel drivers that force users to disable Secure Boot or enable Test Signing.

Using **WSL2 + iSCSI** solves this cleanly by acting as a local, kernel-level protocol translator:

* **Linux Side (WSL2):** Natively supports NBD at the kernel level (`nbd.ko`), mounting the PS2's network export as a standard Linux block device (`/dev/nbd0`) with zero driver signing restrictions.
* **Translation Layer (`tgt`):** Exposes `/dev/nbd0` over the local loopback network as an **iSCSI** block target (`--bsoflags="sync"`).
* **Windows Side (`MSiSCSI`):** Windows 11 natively includes a Microsoft-signed, block-level iSCSI Initiator that mounts the target as a standard physical drive — giving **PFS2 HDD Manager** full raw APA/PFS access while keeping Secure Boot enabled and leaving the Windows Registry untouched.

---

## Root Cause Analysis: The PS2 IOP 64 KB Buffer Bottleneck

During initial stress tests with full-sized **DVD9 (`7.94 GiB` / `8.52 GB`)** images, unthrottled Linux TCP windows (`4–6 MB`) and default `1 KB` NBD block sizes caused severe buffer saturation on the PS2's `33.8 MHz` I/O Processor (`IOP`), leading to TCP retransmissions and Windows `0000045d` (`ERROR_IO_DEVICE`) timeouts around `28%–36%` progress (~2.2–2.9 GiB written).

### The 4-Layer 64 KB Alignment Solution
Aligning all four layers of the Linux/iSCSI tunnel to match the PS2 IOP's native `64 KB` (`128 × 512-byte` sectors) DMA buffer eliminated timeouts completely and increased sustained throughput by **~18.8%**:

1. **Linux TCP Buffers (`sysctl`):** Capped `tcp_wmem` and `tcp_rmem` at `128 KB` (`4096 65536 131072`) — allowing one `64 KB` packet in flight and one `64 KB` packet queued without flooding the PS2's limited RAM.
2. **NBD Block Size (`nbd-client -b 4096`):** Upgraded from `1024`-byte to `4096`-byte physical block alignment to reduce protocol overhead.
3. **Linux Block Queue (`max_sectors_kb=64` & `scheduler=none`):** Locked maximum I/O request size at `64 KB` with zero queuing delay.
4. **iSCSI Target Segments (`tgtadm`):** Capped `MaxRecvDataSegmentLength`, `MaxXmitDataSegmentLength`, `FirstBurstLength`, and `MaxBurstLength` at `65536` bytes before binding the target.

---

## Benchmark Results: *God of War* (`SCUS_973.99` — Full DVD9, `7.94 GiB`)

| Test Run | Tunnel Configuration | Result | Elapsed Time | Real Avg Throughput |
| :--- | :--- | :--- | :--- | :--- |
| **Run #1** | Default TCP (`4–6 MB`) + `1 KB` NBD + Default iSCSI | Failed at **~36%** (`0000045d`) | `6,890.8 s` (`1h 54m`) | `0.425 MiB/s` (`~3.40 Mbps`) |
| **Run #2** | Default TCP (`4–6 MB`) + `1 KB` NBD + Default iSCSI | Failed at **~28%** (`0000045d`) | `~5,400 s` (`~1h 30m`) | `~0.42 MiB/s` (`~3.36 Mbps`) |
| **Run #3** | **64 KB IOP-Aligned (4-Layer Fix)** | **100% Success (`8,126.95 MiB`)** | **`16,222.67 s` (`4h 30m 22s`)** | **`0.501 MiB/s` (`4.20 Mbps`)** |

*Methodology Note: **Run #2** was deliberately executed as an isolated control test (with the host PC left completely idle) to rule out user activity or disk contention before confirming that the `0000045d` timeout was caused by the unthrottled 64 KB PS2 IOP buffer.*

![God of War DVD9 Transfer Benchmark](benchmark-gow1-dvd9.jpg)

*Note: PFS2 HDD Manager's CSV log displays `0.25 Mio/s` for full DVD9 images because its ISO size parser reads only Layer 0 (`3.97 GiB` instead of `7.94 GiB`); dividing the actual transferred file size (`8,126.95 MiB`) by the logged transfer duration (`16,222.67 s`) yields the true sustained speed of **`0.501 MiB/s` (`4.20 Mbps`)**.*

---

## Practical Recommendation

* **Initial Bulk Setup (Many Games):** Connect the SATA HDD directly to your PC via a SATA/USB adapter (`50–100+ MB/s`).
* **Everyday Use (Adding 1–2 Games, PS1 Titles, Cover Art, Configs, or Saves):** Use this **NBD → WSL2 → iSCSI** bridge for zero hardware disassembly and 100% reliability across both DVD5 and DVD9 titles.

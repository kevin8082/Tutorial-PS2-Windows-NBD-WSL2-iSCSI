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

## Root Cause Analysis: The PS2 IOP Buffer Bottleneck (Initial Analysis)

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

## IOP Part 2: Electric Boogaloo — Buffer Issues (*God of War II* Stress Test)

While the 4-layer `64 KB` alignment carried ***God of War* (`SCUS_973.99`)** to 100% completion, stress-testing ***God of War II* (`SCUS_974.81` — 7.93 GiB DVD9)** exposed two deeper physical ceilings inside the PS2's 33.8 MHz IOP and 2 MB RAM (`nbdsvr` + `lwIP`):

1. **Sequential Burst Overshoot at `max_sectors_kb=64`:** Unlike *God of War 1* (whose varying file layout naturally self-regulated around `~0.50 MiB/s`), *God of War II*'s dense sequential opening blocks allowed the host to push `0.72–0.79 MB/s` — exceeding the PS2 IOP's sustained disk-write ceiling (`~0.50–0.55 MB/s`) and saturating `nbdsvr`'s static `64 KB` (`128 × 512` bytes) buffer until Windows aborted with `0000045d` at just **10%** (`~810 MB` written).
2. **Half-Buffer Double Buffering (`max_sectors_kb=32` / `X/2`):** Reducing `max_sectors_kb` from `64` to **`32` (`X/2`)** split each 64 KB iSCSI transaction into two sequential 32 KB block requests — keeping one half of the PS2 IOP's 64 KB buffer free to receive incoming TCP packets while the other half flushed to disk. This immediately stabilized throughput at **`~0.48–0.50 MiB/s`** and pushed the transfer **3.2× further** to **32%** (`~2.54 GiB` written over ~90 minutes).
3. **The ~90-Minute (`~2.5 GiB`) Continuous Session Ceiling:** Even with steady `32 KB` pacing and a freshly rebooted console, sustained continuous writes past ~90 minutes (`~2.54 GiB`) gradually degraded (`0.50 MB/s` → `0.38 MB/s` → `0.34 MB/s`) due to cumulative `lwIP` `pbuf` fragmentation / DEV9 bus contention inside the IOP's 2 MB RAM, eventually hitting `0000045d`.

### Benchmark Results: *God of War II* (`SCUS_974.81` — Full DVD9, 7.93 GiB)

| Test Run | Block Queue Setting | Real Progress Reached | Volume Written | Logged Time (incl. timeout wait) | Observed Behavior |
| :--- | :--- | :--- | :--- | :--- | :--- |
| **Run #1** | `max_sectors_kb=64` (100% of IOP buffer) | Failed at **10%** (`0000045d`) | `~0.81 GiB` | `1,301.1 s` (~7.5 min active) | Overshot IOP write limit (`0.72–0.79 MB/s`) and flooded the 64 KB buffer |
| **Run #2** | **`max_sectors_kb=32` (`X/2` Half-Buffer)** | Failed at **32%** (`0000045d`) | **`~2.54 GiB`** (**3.2× further**) | `6,165.0 s` (~90 min active) | Held steady at `~0.48 MiB/s` until cumulative IOP/`lwIP` session exhaustion |

![God of War II DVD9 Transfer Benchmark](benchmark-gow2-dvd9.jpg)

---

## Practical Recommendation

- **Initial Bulk Setup (Many Games):** Connect the SATA HDD directly to your PC via a SATA/USB adapter (`50–100+ MB/s`).
- **Large Individual Games (`DVD5` / `DVD9` ISOs over ~2.5 GB):** Use **HDL Game Installer** (`~2.0–2.4 MB/s` over lightweight UDP), then connect via NBD for quick post-install management.
- **Everyday Maintenance (Cover Art, 3D Browser 2.0 Icons, `.cfg` Files, Saves, `+OPL`, or Small Games):** Use this **NBD → WSL2 → iSCSI** bridge (`32 KB` half-buffer) for zero disassembly, Secure Boot compatibility, and one-click access.

---

## Final Conclusion

While NBD is undeniably convenient for accessing the PS2's internal HDD over the network, its default implementation behaves terribly for general-purpose or sustained large transfers. I am genuinely grateful to the homebrew developers and community members—none of this would exist without their work, and I take zero credit away from what they built—but the lack of rigorous real-world stress testing and proper documentation around the hardware's actual limits is frankly ridiculous.

Equally frustrating is how often the standard community advice boils down to *"just switch to Linux"* or *"disable Secure Boot and run unsigned drivers"* instead of addressing the underlying bottleneck. Telling end users to compromise their host OS security or abandon their daily environment to work around an undocumented 64 KB buffer ceiling is not a real solution—it is just avoiding the engineering work.

These kinds of recommendations and architectural shifts are not something you just push out of the blue. While I understand that older solutions had become stuck in time, you must first verify that the new standard you expect people to adopt is actually reliable in practice—performing just as well, if not better, alongside its new features. Replacing a solid tool capable of transferring any game with one that cannot sustain large transfers due to hardware limitations—**AND NOT DOCUMENTING THAT ANYWHERE**—is a massive failure. Rushing into half-baked replacements without real-world testing creates more problems than it solves, and that is simply not the right path.

From my perspective, there are actual software professionals contributing to these projects—people who write code for a living in their day jobs, which naturally sets high expectations for what gets released, especially when looking at other console scenes whose tools remain rock-solid to this day even if development stopped years ago. Looking at this NBD implementation as an Electrical Engineer with foundational training in C/C++, embedded systems, and years of hands-on hardware experience, the lack of flow control and validation here feels subpar and amateurish. How can anyone justify replacing a proven solution with one that cannot reliably perform the core job of its predecessor—**WITH A COMPLETE LACK OF DOCUMENTATION AND STRESS TESTING ON REAL HARDWARE**? Even though the vast majority of the community has moved on to PS2 Slim models (which made up most of the console's retail sales), that is still no excuse to leave Fat/HDD users in the dark due to a lack of basic engineering rigor and support.

As I said, I will never take credit away from what this community has accomplished:
- **Want to run homebrew on the console?** You can.
- **Want to play backups of your own games?** You can.
- **Want to manage internal partitions and upload artwork/assets for your game loaders?** You can.
- **Want to transfer your full game library over the network to your reliable Fat PS2?** That is where it falls apart.

The problem isn't the older tools—for the sole purpose of installing games over the network, those legacy solutions are actually excellent. The problem lies with the modern "all-in-one" network management approach (`NBD`), where zero thought was given to the console's actual hardware limitations, user accessibility, or real-world stress testing.

And here I am, frustrated after spending hours trying to engineer a workaround to make it viable—only to reach the honest conclusion that, for large games, it simply cannot be done reliably. Smaller games and loader assets work fine up until a certain point over NBD (though I haven't tested bulk-transferring 1,000+ art files at once since that isn't my use case), and frankly I don't want to sink any more time into this project than I already have.

To close this off, I just want to say: **be better.** Build better solutions, validate those solutions, stress-test them to the absolute limit, and stop relying on the same old "cookie-cutter recipe" without verifying whether things actually work properly under real loads. Tell the community to stop telling users to switch operating systems or install unsigned drivers just to prop up a broken workaround. Build tools that work reliably across use cases, across operating systems, and for everyday end users—and stop spewing the same garbage as if it were the actual fucking solution.

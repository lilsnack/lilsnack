# lilsnack

IT student focused on low-level Linux, firmware reverse engineering, and bringing discontinued consumer hardware up to mainline. Outside of systems work, I make music.

## Focus

- **Hardware bring-up**: Taking abandoned devices from stock firmware through custom recovery, mainline Linux, and upstreamable drivers.
- **Reverse engineering**: Ghidra analysis of proprietary bootloaders, stock kernels, and undocumented vendor protocols.
- **Systems tooling**: Refactoring internal utilities and incrementally porting components to Rust ahead of public release.

## Hardware Bring-Up

`Backup` → `Recovery` → `Mainline Kernel` → `Driver RE` → `Upstream`

| Device | Stage | Status |
| --- | --- | --- |
| **Alcatel Joy Tab 2** | Mainline & GPU RE | TWRP 14.1 and OrangeFox complete; stock 4.9 verified and mainline MT6761 booted (read-only), with its battery readings matching stock. Reverse-engineering PowerVR (`rgx`) for upstream work. |
| **TCL Pop 7** | Recovery & GPU RE | TWRP backup and restore validated. OrangeFox flashed and booting; its full test pass is underway. Stock 3.10 kernel decompiled; mapping Adreno 304. |
| **Samsung Galaxy Light** | Recovery & backup | Exynos 3470 (`universal3470`) identified. Heimdall stalls at `BeginSession` on two hosts, so flashing moved to Odin3 in a networkless Windows VM over USB passthrough. TWRP 2.8.2.0 verified and staged for a recovery-only flash, then a file and raw `userdata` backup. |
| **Valve Steam Link** | NAND & bootloader RE | Custom mainline Linux / postmarketOS port replacing Valve's 3.8 kernel (non-Android). NAND dump started; bootloader and Valve runtime decompiles in progress. |

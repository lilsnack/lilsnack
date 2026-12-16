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
| **TCL Pop 7** | Mainline & driver tests | TWRP backup and restore validated; OrangeFox installed as the standing recovery. Mainline Linux 7.4 (MSM8909) boots from RAM; backlight, touchscreen and accelerometer pass against stock. Wi-Fi firmware starts but never finishes RF calibration, so Wi-Fi is back to desk research; charging is under test. Stock 3.10 kernel decompiled; mapping Adreno 304. |
| **Samsung Galaxy Light** | Recovery & backup (parked) | Exynos 3470 (`universal3470`) identified. Download mode stalls at the start of every flash session: Heimdall on two hosts, then Odin3 in a networkless Windows VM and on bare-metal Windows. Stock recovery hangs at the logo, so the phone is parked with nothing written. |
| **Valve Steam Link** | NAND & bootloader RE | Custom mainline Linux / postmarketOS port replacing Valve's 3.8 kernel (non-Android). NAND dump started; bootloader and Valve runtime decompiles in progress. |

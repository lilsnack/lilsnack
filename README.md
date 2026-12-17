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
| **TCL Pop 7** | Nura installed & upstream prep | Android removed; Nura (mainline 7.4, MSM8909) boots from eMMC, with OrangeFox kept as recovery. 24 of 25 hardware test rows pass, among them Wi-Fi (fixed by holding the radio's power rails until the firmware's handover signal, as the vendor kernel does), Adreno 304 rendering through Mesa freedreno, Venus hardware video decode, charging and the fuel gauge. The modem still crashes about 40 seconds after it starts on most boots. Working toward an upstreamable Nura port. |
| **Samsung Galaxy Light** | Recovery & backup (parked) | Exynos 3470 (`universal3470`) identified. Download mode stalls at the start of every flash session: Heimdall on two hosts, then Odin3 in a networkless Windows VM and on bare-metal Windows. Stock recovery hangs at the logo, so the phone is parked with nothing written. |
| **Valve Steam Link** | NAND & bootloader RE | Custom mainline Linux / Nura port replacing Valve's 3.8 kernel (non-Android). NAND dump started; bootloader and Valve runtime decompiles in progress. |

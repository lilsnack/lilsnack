# hey, i'm lilsnack

Open-source tinkerer, Android recovery wrangler, musician, and IT student. I take cheap, forgotten hardware and teach it new tricks — custom recoveries, mainline Linux ports, and the firmware archaeology that gets you there.

## what i'm working on

- **Recovery matrix** — five forgotten devices, one ladder: back it up, get in, modern kernel, upstream. Every device climbs the same five milestones (M0–M4); status per device below.
- **Reverse engineering** — Ghidra decompiles of kernels and bootloaders, documented as I go.
- **Private tooling** — in the middle of a major refactor before I publish it.
- **Rust rewrites** — porting my tooling to Rust, one project at a time, as each one comes up for changes.

## recovery matrix — device status

### Alcatel Joy Tab 2 — `██████░░░░` 60%

- ✅ **M0 safety floor** — full backups, hash-verified against the device
- ✅ **M1 recovery entry** — TWRP 14.1 and OrangeFox final, full no-bugs pass
- 🚧 **M2 first modern kernel** — stock 4.9 verified byte-for-byte; mainline MT6761 booted (read-only test)
- 🚧 **M3 map the hard driver** — PowerVR rgx map done; full-depth decompiles still running
- ⬜ **M4 upstream-shaped driver** — the PowerVR driver, written the way upstream would take it

### iPad 7th gen — `████████░░` 80%

- ✅ Read-only fingerprint (ECID, board, chip, signing status)
- ✅ SHSH blob for iPadOS 13.3 dumped and stored
- ✅ checkra1n jailbreak, Odysseyra1n + OpenSSH (semi-tethered: a full reboot drops it)
- ⬜ Upstream polish

### TCL Pop 7 — `███░░░░░░░` 30%

- 🚧 **M0 safety floor** — backup/restore tests still to run
- 🚧 **M1 recovery entry** — TWRP in place and parked in recovery; the full no-bugs pass and OrangeFox still to go
- ⬜ **M2 first modern kernel** — lk2nd unbuilt; postmarketOS parked behind recovery
- 🚧 **M3 map the hard driver** — stock 3.10 kernel fully decompiled; Adreno 304 driver map in progress
- ⬜ **M4 upstream-shaped driver**

### Samsung Galaxy Light — `███░░░░░░░` 30%

- ✅ **M0 read-only fingerprint** — Exynos confirmed over Download mode
- 🚧 **M1 stock backup + full decompile** — Odin protocol decompile in progress; Heimdall route picked
- ⬜ **M2 TWRP** on the recovery partition
- ⬜ **M3 recovery test pass**
- ⬜ **M4 upstream-shaped**

### Steam Link — `██░░░░░░░░` 15%

Nine steps instead of five (1j1–1j9), because this one never ran Android: the goal is our own kernel replacing Valve's 3.8 altogether, then postmarketOS and upstream.

- 🚧 **1j1 NAND image** of unit A — started; on-box work waits on an Ethernet cable
- 🚧 **1j6 bootloader + Valve app decompiles** — desk work running off the finished decompiles
- ⬜ **1j2–1j5** recovery entry, first modern kernel, display map, upstream-shaped DRM driver
- ⬜ **1j7** every remaining block in our kernel (NAND, audio, video decode, Wi-Fi/Bluetooth)
- ⬜ **1j9** postmarketOS port and upstream submissions

## elsewhere

- Site: [lilsnack.github.io](https://lilsnack.github.io)

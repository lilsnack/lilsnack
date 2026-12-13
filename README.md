# hey, i'm lilsnack

Open-source tinkerer, Android recovery wrangler, musician, and IT student. I take cheap, forgotten hardware and teach it new tricks — custom recoveries, mainline Linux ports, and the firmware archaeology that gets you there.

## what i'm working on

- **Recovery matrix** — forgotten hardware, one ladder: back it up, get in, modern kernel, upstream. Every device climbs the same five milestones (M0–M4); status per device below.
- **Reverse engineering** — Ghidra decompiles of kernels and bootloaders, documented as I go.
- **Private tooling** — in the middle of a major refactor before I publish it.
- **Rust rewrites** — porting my tooling to Rust, one project at a time, as each one comes up for changes.

## recovery matrix — device status

| device | progress | milestones | where it stands |
| --- | --- | --- | --- |
| Alcatel Joy Tab 2 | `██████░░░░` 60% | M0 ✅ · M1 ✅ · M2 🚧 · M3 🚧 · M4 ⬜ | TWRP 14.1 and OrangeFox final, full no-bugs pass done. Mainline kernel next; the PowerVR GPU is the hard part. |
| TCL Pop 7 | `███░░░░░░░` 30% | M0 🚧 · M1 🚧 · M2 ⬜ · M3 🚧 · M4 ⬜ | TWRP in place, parked in recovery; backup/restore tests and the OrangeFox pass still to go. Stock kernel fully decompiled. |
| Samsung Galaxy Light | `███░░░░░░░` 30% | M0 ✅ · M1 🚧 · M2 ⬜ · M3 ⬜ · M4 ⬜ | Fingerprinted (Exynos, Download mode). Odin decompile in progress; stock backup next, then TWRP. |
| Steam Link | `██░░░░░░░░` 15% | 1j1 🚧 · 1j6 🚧 · the rest ⬜ | Nine steps (1j1–1j9) instead of five: no Android here, the goal is our own kernel replacing Valve's. NAND image started; on-box work waits on an Ethernet cable. |

## elsewhere

- Site: [lilsnack.github.io](https://lilsnack.github.io)

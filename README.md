# hey, i'm lilsnack

Open-source tinkerer, Android recovery wrangler, musician, and IT student. I take cheap, forgotten hardware and teach it new tricks — custom recoveries, mainline Linux ports, and the firmware archaeology that gets you there.

## what i'm working on

- **Recovery matrix** — five forgotten devices, one ladder: back it up, get in, modern kernel, upstream. Status per device below.
- **Reverse engineering** — Ghidra decompiles of kernels and bootloaders, documented as I go.
- **Private tooling** — in the middle of a major refactor before I publish it.
- **Rust rewrites** — porting my tooling to Rust, one project at a time, as each one comes up for changes.

### recovery matrix — device status

| device | status | progress |
| --- | --- | --- |
| Alcatel Joy Tab 2 | TWRP 14.1 and OrangeFox final, full no-bugs pass done. Mainline kernel next; the PowerVR GPU is the hard part. | `████████░░` 80% |
| iPad 7th gen | checkra1n jailbreak done, SHSH blob dumped. Semi-tethered: a full reboot drops the jailbreak. | `████████░░` 80% |
| TCL Pop 7 | TWRP in place; final backup/restore tests and the full OrangeFox pass still to go. Parked in recovery. | `████░░░░░░` 40% |
| Samsung Galaxy Light | Fingerprinted (Exynos, Download mode). Stock backup and full decompile next, then TWRP. | `██░░░░░░░░` 20% |
| Steam Link | Lane open, desk work running off finished decompiles. On-box work waits on an Ethernet cable. No Android here: the goal is our own kernel replacing Valve's. | `█░░░░░░░░░` 10% |

## elsewhere

- Site: [lilsnack.github.io](https://lilsnack.github.io)

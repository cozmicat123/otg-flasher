# STATE.md — otg-flasher
Active Phase: Phase 0 — Research & Feasibility Gate (keep architecture/tools undecided; stop before Phase 1)
Next: Inspect OnePlus 12 Termux environment (including Neon's `wadb` script) and run a read-only hardware/OS/kernel/USB/OTG sysfs and tooling inventory on the rooted Lava Blaze 2 5G, then capture live kernel/logcat failure evidence from a controlled non-destructive OTG attach test.
Stop When: Root cause of OTG disconnect / OnePlus 12 power-off / Lava reboot is proven from live logs and primary sources, feasibility on stock Android 13 + Magisk with existing passive OTG adapters is decided (Go/No-Go), and the owner approves the researched architecture/language/tooling plan; then update `STATE.md`, commit/push, run `./pack.sh`, and hand off.

## Workspace, Target & Pins
- **Workspace:** `~/otg-flasher` (`https://github.com/cozmicat123/otg-flasher`, public, `main`)
- **Target:** Host: Lava Blaze 2 5G (stock Android 13, Magisk root, Termux + root shell; exact model/SoC/kernel `UNKNOWN` until probed). Target: OnePlus 12 (`CPH2573`, `waffle`, unrooted YAAP Android 17). Adapters: 2x Portronics A-to-C OTG, 1x Ambrane A-to-C OTG, 1-2 data cables.
- **External Pins / Backups:** `UNKNOWN` (record Lava build/kernel/Magisk version and any upstream tool pins in Phase 0)
- **Cold Docs Index (read on demand; excluded from pack):** none yet

## Locked Plan & Invariants
- (Pending Phase 0 Go verdict)

## Active Working Set
- `AGENTS.md`, `STATE.md`, `pack.sh`, `run.sh`, `.gitignore`: Workspace governance and session harness.

## Decisions & Dead Ends (do not retry failed paths)
| Decision | Evidence (`VERIFIED (pin: ...)`) | Dead Ends Ruled Out |
| --- | --- | --- |
| Lava stays stock Android 13 + Magisk | Owner constraint (no custom ROM or kernel source available) | Custom Lava kernel/ROM; OnePlus 12R as host (OOS power drop) |
| Replace Bugjaeger | Owner report: drops fastboot after seconds, switches off OnePlus 12 / reboots Lava | Relying on Bugjaeger without fixing/bypassing USB/power failure |

## Open Items (`HYPOTHESIS` / Unverified)
- `HYPOTHESIS`: OTG VBUS OCP/brownout, Type-C DRP/PD role swap, MTK OTG auto-suspend/timeout, or userspace USB claim/ZLP bug triggers the disconnect, target power-off, and host reboot.
- `UNKNOWN`: Exact Lava variant (`ro.product.*`), SoC, kernel version, USB/OTG/VBUS sysfs knobs, and available Termux/Magisk binaries.
- `UNKNOWN`: Exact behavior of `wadb` on OnePlus 12 and optimal architecture/language/stack (Termux CLI/native tools vs standalone Android app) for `fastboot`, `fastbootd`, and `adb sideload`/recovery.

## Milestones & Log
- [ ] Phase 0: Research & Feasibility Gate (Go/No-Go + architecture selection)
- [ ] Phase 1: USB/OTG Stability Fix & Non-Destructive Read-Only Verification
- [ ] Phase 2: Implementation (`fastboot`, `fastbootd`, `adb sideload`/recovery)
- [ ] Final Phase: End-to-End Verification & Wrap-up
- 2026-12-27: Workspace initialized.

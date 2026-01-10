# boot-stat

boot-stat is a read-only systemd boot analysis tool for Debian/Ubuntu systems.

**Status:** VERY ALPHA and WIP  
**Audience:** admins who want to understand *what actually slowed boot*, not just raw timestamps.

## What it does
- Analyses OS boot only (kernel + userspace)
- Ignores firmware/BIOS/EFI timings
- Filters out units that did not run during boot
- Distinguishes:
  - *Slow to start* vs *halts boot*
- Reports:
  - Time to default target (prompt)
  - Time to graphical target (if relevant)
- Interactive TUI for investigating slow units
- Safe under `set -e`

## What it deliberately does not do
- No firmware/BIOS analysis
- No system changes
- No service enable/disable
- No historical comparisons (yet, may come in the future)

## Requirements
- systemd
- whiptail
- bash

## Usage
```bash
./boot-stat
```
or (if installed to path)
```bash
boot-stat
```

## Notes
This tool can be run any time after boot. All timings are scoped to the actual boot window.

## License

GPLv3 or later.

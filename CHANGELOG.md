# Changelog

## Unreleased

### Added

- Add CONTRIBUTING.md (2026-12-02, `cd462115`)
- Add SECURITY.md (2026-12-02, `12f0226f`)
- Add docs directory (2026-12-02, `444bc78a`)
- Add CHANGELOG.md (2026-12-02, `0c6d6f41`)
- Add Wiki documentation link to README (2026-11-24, `bf1d8dc9`)
- Add AGENTS.md and COMPONENT.tomL for SigmaOS standards (2026-11-23, `a7bbdbaf`)

### Changed

- standardize to GPL-3.0-or-later (2026-11-30, `02ff577e`)
- tools-sigmaos v2.1: dual manifest dep parsing + check command (2026-11-24, `30bcaa74`)
- Upgrade tools-sigmaos.sh to v2 with interconnect commands (2026-11-24, `3187b125`)
- SigmaOS fork branding (2026-11-23, `f11d8230`)
- cover allocation failures on every J613 default switch (2026-11-09, `ed022bdb`)
- give the J613 its external display only with an aurora15 or newer kernel (2026-11-09, `6bb647a4`)
- give the 13-inch M3 Air its external display by default (2026-11-05, `6da3ff23`)
- give J514M the T6031 handoff allowance too (2026-11-08, `e0c1c6ac`)
- cover the J516M device-tree handoff allowance (2026-11-08, `e5683d77`)
- default J516M native display and graphics, as on J514M (2026-11-08, `ef4fa5f8`)
- reserve handoff buffer space for J516M (2026-11-07, `b7986a5b`)
- suppress J516M display handoff after config loss (2026-11-07, `a5f04df8`)
- include J516M in the opt-in T6034 GPU handoff (2026-11-06, `e883587e`)
- add explicit J516M native display and PMP handoff (2026-11-06, `c27347a4`)
- align the opt-out harness heap by address, as heapblock does (2026-11-08, `5863ad6b`)

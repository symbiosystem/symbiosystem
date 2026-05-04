# Repository Migration

This project should be able to survive independently from Orb-Weaver. Older
repositories can be mined, forked, or copied from, but active SymbioSystem PCBs
and software should not depend on live Orb-Weaver paths, package names, KiCad
library names, or environment variables.

## Policy

- Treat older repositories as sources, not dependencies, unless a deliberate
  migration decision says otherwise.
- Prefer one clean fork or copy over a long-running synchronization burden.
- Preserve useful Git history when forking a repository that will continue to be
  edited, especially KiCad libraries.
- Preserve license and attribution files when copying third-party or historical
  material.
- Keep Orb-Weaver references only in historical notes, migration records, and
  attribution. Remove them from active PCB metadata, KiCad library tables,
  generated templates, Guix package names, and runtime environment variables.
- Bring forward only the pieces that serve the first `TMC51x0` vertical slice.

## Source Repositories

| Source | Disposition | Notes |
| --- | --- | --- |
| `orb-weaver/code-to-copper` | historical reference | Mine for decisions only. Do not carry the broad platform shape forward. |
| `orb-weaver/ctc-spec` | historical reference | Translate useful connector lessons into `InstrumentPort-40` and `DebugPort-10`; do not revive `CTC-50`. |
| `orb-weaver/ctc-adapter-m2k` | historical reference | Useful for M2K adapter constraints, protection, and connector orientation. Rename concepts around `InstrumentPort-40`. |
| `orb-weaver/ctc-benchctl` | harvest later | Pull only concrete control or capture scripts that the first board needs. |
| `orb-weaver/kicad-libs` | fork early | Create `symbiosystem-kicad-libs` before new PCB work so generated board files do not embed Orb-Weaver names. |
| `orb-weaver/guix-agent-tools` | harvest selectively | Copy or fork only KiCad/Guix helper tooling that is needed by active SymbioSystem repos. |
| `~/Repositories/kicad` | mine selectively | Start with TMC and stepper-related projects such as `tmc5160-usb`, `trinamic-wiring`, `stepper_controller_*`, and `ethoscope_stepper_controller_3x3`. |
| `~/Repositories/arduino/TMC51X0` | active dependency or fork | This driver is central to the first board. Decide separately whether it remains under `~/Repositories/arduino` or becomes a SymbioSystem-maintained fork. |

## KiCad Library Fork

Recommended target: `symbiosystem-kicad-libs`.

Rename the active surface area before using it in a new board:

- repository and package names: `orb-weaver-kicad-libs` to
  `symbiosystem-kicad-libs`
- environment variables: `ORB_WEAVER_KICAD_LIBS` to
  `SYMBIOSYSTEM_KICAD_LIBS`
- KiCad DB library names and generated config entries:
  `orb_weaver_*` to `symbiosystem_*`
- design block library names:
  `orb_weaver_private`, `orb_weaver_staging`, and `orb_weaver_public` to
  SymbioSystem equivalents
- documentation and examples that mention `CTC` or `Orb-Weaver`, unless kept
  under a clearly marked historical migration section

The fork should not need to stay synchronized with the Orb-Weaver library. If a
useful footprint, symbol, or design block improves in one project later, copy it
across intentionally with attribution.

## Tooling Migration

Do not fork all of `guix-agent-tools` immediately. For the first board, the
useful parts appear to be:

- KiCad repo templates
- local KiCad launch targets
- Guix manifests and channel scaffolding
- `kicad-agent` database-library validation helpers

Start by copying or adapting those into the first SymbioSystem KiCad repos. If
the copied tooling grows into shared maintenance burden, create
`symbiosystem-agent-tools` later.

## First Migration Pass

1. Fork `orb-weaver/kicad-libs` to `symbiosystem-kicad-libs`.
2. Rename the KiCad library/package/config surface before any SymbioSystem PCB
   is created.
3. Add only the symbols, footprints, models, and design blocks needed for the
   `TMC51x0` Node and `SymbioBridge M2K40`.
4. Inspect old TMC and stepper KiCad projects for circuit ideas, but redraw or
   copy only the parts that directly support the first board.
5. Decide whether `TMC51X0` stays as an Arduino-side repository or becomes a
   SymbioSystem fork once the board requirements stabilize.

# Repository Plan

Start with this repository as the single source of naming, architecture, and
decision context. Create implementation repositories only when a concrete board
or software component is ready.

## Current Repository

| Repository | Purpose |
| --- | --- |
| `symbiosystem` | Umbrella docs, glossary, connector profiles, first-board requirements, manifest sketches, and agent handoff notes. |

## Near-Term Future Repositories

| Repository | Create when | Purpose |
| --- | --- | --- |
| `symbiosystem-bridge-m2k40` | `InstrumentPort-40` pinout is reviewed | KiCad project for the external M2K 30-pin to `InstrumentPort-40` adapter. |
| `symbiosystem-tmc51x0-node` | STM32/TMC board requirements stabilize | KiCad project for the first TMC driver validation board. |
| `symbiosystemctl` | first board can be controlled manually | CLI/Python tooling for manifests, captures, flashing, and logs. |

## Later Repositories

Only create these if the first boards prove the need:

| Repository | Purpose |
| --- | --- |
| `symbiosystem-spec` | Formal specs and schemas if they outgrow this repository. |
| `symbiosystem-fpga` | Future FPGA instrumentation experiments. |
| `symbiosystem-provenance` | Rig truth log packaging if it becomes substantial. |
| `symbiosystem-mcp` | Agent tool server if the CLI/API is stable. |

## Historical Repositories

The old `code-to-copper` repositories remain useful context:

- `code-to-copper`
- `ctc-spec`
- `ctc-adapter-m2k`
- `ctc-benchctl`

Treat them as historical design records unless deliberately migrated.

Do not copy the whole old structure forward. Bring over only the decisions that
serve the first TMC board.


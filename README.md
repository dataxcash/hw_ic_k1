![K1EP EC-9 fab-ready release — 3D top render](doc/images/k1ep-ec9-3d-top.png)
*K1EP EC-9 fab-ready release (2026-12-03) — 3D top render. K1EP is the power-sequencing
derivative of K1 for the IOCONVERT V2.0 master chain: AUTH_OK ∧ ORIN_OK triple-gate
power-on (Orin EP ready → auth → host 24-pin main rail), fail-closed with the
maintenance jumper bypassing ORIN_OK only. Full EC-9 closure: 4× M3 NPTH mounting
holes H1–H4 (70 × 45 mm pattern), corner components relocated (J13/J23/J25/SW1/U34)
with keepout-aware reroute, silkscreen closure (all references 0.65 mm, J24
maintenance warning + per-connector function labels), netlist zero-change
(137 components / 150 nets), DRC gate 0 new hard errors / 0 unconnected. Fab
package (Gerbers, drills incl. NPTH, BOM, POS, assembly, stackup, renders) under
`k1ep/`; release note and as-built disclosures in `k1ep/RELEASE_NOTE.md` and
`k1ep/AS_BUILT_NOTES.md`.*

Open-source hardware — KiCad design files for the **K1 Master Gate Card**,
the master-side converter card in the IOCONVERT V2.0 1-Master-to-4-Worker
chained NTB cluster.

## Overview

K1 sits at the **master side** of a PCIe NTB chain. It provides USB Type-C
management access, pre-authentication gating (SE050 via I2C), and a PCIe
2.1 x2 data path injected into the master host through an OCuLink connector.

```
KEY (secure vault) ──Type-C──► K1 Master Gate Card ──SlimSAS──► Master Host
                                  │
                                  ├─ USB management (SBU I2C ↔ SE050 pre-auth)
                                  ├─ PCIe 2.1 x2 lane injection
                                  └─ 5V pre-auth power rail (TLV61046 boost)
```

## Key Features

- **Form factor**: 70 × 48 mm, 4-layer PCB (#K1-REV-17 缩板)
- **Interface**: USB Type-C (KEY), SlimSAS SFF-8654 4i (host, #W4 换件), 12V DC-in
- **Security**: STM32G0B1 MCU gatekeeper + SE050 pre-authentication via SBU I2C
- **Data path**: PCIe 2.1 x2 with PI3DBS16412 lane-swap MUX
- **Power**: 3.3V_AUX → 5V boost (TLV61046), LDO 5V→3V3, 12V→3V3 DC-DC
- **Management**: OOB UART passthrough, opto-isolated power button (LTV-356T)

## K1EP — Power-Sequencing Derivative (fab-ready, 2026-12-03)

K1EP repurposes the K1 gate as a **HOST-side power-sequencing controller** in the
1-Master-to-4-Worker chain: the Orin (EP-mode) endpoint starts first, reports ready
over a dedicated wire (ORIN_OK), and K1EP releases the host 24-pin main rail only
after **button intent ∧ AUTH_OK ∧ ORIN_OK** (fail-closed; opto-isolated power-button
drive; maintenance jumper can bypass ORIN_OK, never AUTH). The KEY SSD data path
from K1 (USB-C → lane-swap MUX → SlimSAS to host) is retained unchanged.

Board: 80 × 55 mm, 4-layer HDI (0.1 mm laser microvia + blind/buried), 1.6 mm,
137 components / 150 nets, dual-input power (12V / 5VSB), management UART over
USB (CP2102N), red/green status LED. Manufacturing change record: `k1ep/`
ECN-K1EP-EC9-001 (mounting holes + relocation + silk closure, electrical topology
unchanged).

| Path | Contents |
|---|---|
| `k1ep/board/` | KiCad 10 PCB + project (fab-ready EC-9 board) |
| `k1ep/gerbers/`, `k1ep/drill/` | Gerbers (F/B + In1/In2), PTH/NPTH drills (NPTH incl. 4× M3) |
| `k1ep/bom/`, `k1ep/pos/` | BOM (per-ref) and pick-and-place |
| `k1ep/assembly/`, `k1ep/stackup/`, `k1ep/stencil/` | Assembly drawings, stackup/impedance, stencil notes |
| `k1ep/test/` | IPC-356 netlist + test points |
| `k1ep/renders/` | 3D (iso/top/bottom) + 2D assembly/layer renders |
| `k1ep/*.md` | As-built notes, outline/bracket, fab engineering confirmation, release note |

## Repository Contents

| Path | Description |
|---|---|
| `k1_v1.kicad_pro` / `.kicad_pcb` | KiCad 10 project + PCB (self-contained) |
| `sch/` | Schematics: top `k1_sch`, connectors, MCU & sideband, power (12V/5V/3V3), input mux & standby, decoupling/redriver VCC + `K1_SCH.kicad_sym` symbol library |
| `lib/ForgeOS.pretty/` | Footprint library (19 footprints) |
| `boards/` | Board/nets configuration (YAML) |
| `fab/` | R2.3 tapeout candidate — KiCad project, PCB, design rules |

## Getting Started

1. Install [KiCad](https://www.kicad.org/) 10.x
2. Clone this repository
3. Open `fab/k1_tapeout_candidate_r2_3_20261122.kicad_pro` (current R2.3
   tapeout candidate) or `k1_v1.kicad_pro` (historical v1 baseline)
4. If symbols/footprints show as missing, add `sch/K1_SCH.kicad_sym`
   to the symbol library table and `lib/ForgeOS.pretty/` to the footprint
   library table (global or project-level)

## Status — 2026-11-22 (K1) · 2026-12-03 (K1EP)

Tapeout chain: **v1 → R2 → R2.1 → R2.2 → R2.3** (current candidate,
2026-11-22). K1EP derivative reached fab-ready EC-9 on 2026-12-03 (see section
above); fabricator engineering confirmation sheet ships in `k1ep/FAB_ENGINEERING_CONFIRMATION.md`.

- R2.3 board sha256 `553c63bf8573dcd1…`: U1 five-pad schematic-parity ECO
  (pads 2/3/16/23/29 → POWER_LOST_N / AUTH_OK_PULSE / KEY_DET_SENSE /
  MCU_USB_D_N / KEY_PRESENT), restoring the authentication latch clock,
  key-detect sense and USB D-N that were previously grounded or swapped.
  True electrical change: electrical sha `6619987cc47ae7b7…`, track
  segments `0325e382…`, nets 60 → 64 (five nets leave GND and reconnect
  for real); DRC 0 new hard errors, 0 unrouted nets; silkscreen held
  60/60; renders carry full provenance.
- R2.2 board sha256 `a8526b57989c6a89…` (electrical zero-drift vs R2.1,
  geometry sha byte-identical; silkscreen designators re-placed and Value
  fields fixed from truth source); R2.1 sha `74920945c1583fa7…`; DRC at candidate gate: 51 violations =
  0 new hard errors + 3 pre-existing J1 baseline waivers (all soft) + 48 warnings,
  0 unrouted nets; H5 M2.5 NPTH mounting hole added; four connector-family
  orientations solved.
- The R2.3 tapeout candidate (PCB/project/rules) is tracked under `fab/`;
  gerber exports still ship from the working tree at fab hand-off.
- Toolchain migration to the Rust `rcore` engine is underway: milestones
  **M1** (routing: raster/astar/planner/plan_io + model orientation, exact-parity
  vs Python incl. pixel-level Pillow Draw.c reimplementation) and **M2**
  (exam/QA engine, 14-subject exam suite, 479 tests green) are landed;
  **M3** (schematic generation + board tooling) landed.

## License

AGPL-3.0 (see `LICENSE`)

---

*Part of the IOCONVERT V2.0 family: [hw_ic_k2](https://github.com/dataxcash/hw_ic_k2) (worker data-plane card) · [hw_ic_key](https://github.com/dataxcash/hw_ic_key) (secure key vault)*

# Vade Manent (`manent-band`): hardware

> **2026-12-28 product direction update (Vade ecosystem):** the neck pendant variant (`manent-pendant`) has been retired. `Vade Manent` is now a wrist-only minimalist **dead-front watch/band** (`43 × 22 × 8.8 mm` smooth pebble-pill Grade-5 titanium case, 2.5D smoked mineral glass with hidden monochrome micro-PMOLED waking 2–3 s for time/notification triage, silent LRA haptics, **24/7 wrist health sensors** — `MAX86176` PPG/HRV/SpO₂ at `Y = +7.5 mm`, `TMP117`/`AS6221` skin temperature at `Y = -7.5 mm`, 6-axis IMU — so users can opt for the sensor-free `Vade Ring`, hard-wired vermilion privacy LED, **detachable two-piece push-button quick-release straps** snapping flush into both ends with rear release latches at `Y = ±18.2 mm` leaving the back 100% open, `150–180 mAh` cell for 4–5 days with 24/7 health or 5–7 days without, and `3×` IP67 rear contacts + `±14 mm` magnets for strap-on charging on Vade Hub's left flank). The PCB/CAD revision below reflects the earlier screenless Bee-style draft and will be updated to the `43 × 22 × 8.8 mm` dead-front watch envelope in the next hardware iteration.

Public page: [vade.rinascimento-digitale.org/en/manent/](https://vade.rinascimento-digitale.org/en/manent/) (English), [vade.rinascimento-digitale.org/manent/](https://vade.rinascimento-digitale.org/manent/) (Italian).

Nothing here has been built or measured. This is a first design on paper, checked by
scripts, and several of its choices still wait for the project owner.

| What | Where |
| --- | --- |
| Design document: requirements, architecture, decisions | [docs/design.md](docs/design.md) |
| Does it fit? Pod, layers, cell, board area | [docs/space-budget.md](docs/space-budget.md) |
| How long does it last? | [docs/power-budget.md](docs/power-budget.md) |
| What is undecided or unknown, and what would settle it | [docs/open-questions.md](docs/open-questions.md) |
| Parts with sizes and how far each is verified | [parts/parts.yaml](parts/parts.yaml) |
| Circuit, as data | [electrical/gen/design.py](electrical/gen/design.py) |
| Schematic (KiCad 10), PDF, bill of materials | `electrical/kicad/`, `electrical/out/` |
| Board: placed and routed by scripts, not reviewed | `electrical/kicad/band.kicad_pcb`, `electrical/out/board-*.svg` |
| Fit model, drawings, STEP | `mechanical/`, `mechanical/out/` |

## Build

Needs `uv`, and either KiCad 10 or Docker (`docker pull kicad/kicad:10.0`).

```
make all        # schematic, board, checks, tests, fit report, drawings, budgets, STEP
make test       # tests only
make route      # draw the tracks again with Freerouting (needs Java and its jar; see tools/route.sh)
```

The schematic and the board are generated: edit `electrical/gen/design.py` and the fit
model, never the `.kicad_sch` or `.kicad_pcb` files.
Every pin carries a label with its net name instead of drawn wires. `make schematic` runs
KiCad's rule check and compares the netlist KiCad reads with the one in `design.py`.

The board is placed and routed by scripts and passes KiCad's checks, but nobody has reviewed
it: see "Board" in the design document before taking it for more than it is. The tracks
are kept in `electrical/kicad/band.ses`; when the placement changes, `make route` draws
them again.

## Licences

As for the ring: hardware under CERN-OHL-S v2 (`LICENSE`), documents under CC BY-SA 4.0
(`LICENSE-docs`). The licence of the scripts is not decided.

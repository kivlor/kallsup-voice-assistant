# Mic board cable conversion — analysis & findings

Investigation of how the mic board is currently mated to the main board, why
it's painful to assemble, and what it takes to replace the board-to-board
mating with a simple short cable. Everything below was verified against
`kicad/kallsup_pcb.kicad_pcb`, the schematics, and the production files in
`jlcpcb/` (including the shipped gerbers).

---

## 1. How the mic board is mated today

**The panel.** The single board you order from JLCPCB is a customer panel with
**two designs**: `MAIN + MIC` (silkscreen on the panel: *"PANEL BY CUSTOMER -
2 PCS: MAIN + MIC - BREAK TABS, NO V-CUT"*). The mic board is a thin strip
(~32 × 10 mm) along the top of the panel, separated from the main board by a
2 mm routed slot with mouse-bite tabs (BT1/BT3/BT3M + MT1–MT3 footprints).

**The mic board** carries:

| Ref | Part | Function |
|---|---|---|
| MK1 | ICS-43434 MEMS mic | the actual microphone |
| C22 | 100 nF | VDD decoupling at the mic |
| R18 | 100 k | L/R select pulldown |
| J4 | 2×3 SMD pin header, PZ254-2-03-S-8.5 (LCSC **C3294461**), pins 8.5 mm long | mating plug — JLC-assembled, top side |

**The main board** carries **J5 — Samtec HLE-103-02-L-DV-PE-BE**, a 2×3
machined double-ended socket, through-hole. It is **not in the JLC BOM/CPL**:
you must buy and hand-solder it yourself (called out in the README).

**Signals across the 6 pins** (identical order on J4 and J5, verified from the
netlist):

| Pin | Net | Note |
|---|---|---|
| 1 | `MIC_SCK` (GPIO1) | via 33 Ω series resistor (R26) |
| 2 | `GND` | |
| 3 | `GND` | |
| 4 | `MIC_WS` (GPIO2) | via 33 Ω series resistor (R27) |
| 5 | `MIC_SD` (GPIO3) | direct |
| 6 | `+3V3` | direct from the In2 PWR plane (THT pad touches the plane) |

**Assembly.** You snap the mic board off the panel, flip it (pin 1 of J4 must
land on pin 1 of J5), and press the six 8.5 mm pins straight down into the
Samtec socket. The mic board then stands parallel to the main board, ~8–9 mm
above it, held **only by pin friction** — no screws, no clips. In the mated
orientation MK1 ends up 18.2 mm to the left of J5, over the
battery-management section, with the far end of the mic board at the board
edge.

**Why it's a pain** (as the creator mentions in the build video):

- you hand-solder a ~$3 fine-pitch machined socket that JLC won't place;
- aligning six friction-fit pins blind, inside the cramped enclosure;
- insertion force stresses the SMD header pads on a tiny 1.6 mm board;
- the mic position is rigidly fixed by J5 — no adjustment for the mic hole.

---

## 2. Latent bug found: MIC_SCK never actually touches J5 pin 1

In **both** the committed `kicad/kallsup_pcb.kicad_pcb` **and** the shipped
`jlcpcb/kallsup_gerbers.zip`, the `MIC_SCK` route on B.Cu ends at
**(177.1, 107.5)** — about **0.19 mm short** of the J5 pin-1 pad annulus
(center (177.64, 108.09), Ø1.218). There is no copper on any layer completing
that connection; every other J5 pin is properly connected (pins 2/3 via the
GND planes, pin 4/5 by traces, pin 6 via the In2 +3V3 plane).

The boards almost certainly only work because the hand-soldered socket tail's
fillet bridges the ~0.1–0.2 mm air gap. If the socket is ever replaced by
something that doesn't bridge (e.g. any of the cable options below), this gap
**must** be closed.

**Fix:** add one B.Cu segment (177.1, 107.5) → (177.64, 108.09), or land the
rerouted net on the new connector pad as part of the cable conversion.

---

## 3. Cable conversion options

The goal: replace the rigid J4↔J5 pin-and-socket stack with two cheap
board-mount connectors joined by a short cable, so the mic board can be placed
freely (foam-taped at the Kallsup's mic hole) and nothing needs blind
alignment.

### 3a. Recommended: 2×3 pin header + standard 2×3 jumper cable

Replace the Samtec socket **J5** with the *identical* 2×3 SMD pin header
already used as **J4** (`PZ254-2-03-S-8.5`, LCSC C3294461 — a JLC basic part),
at J5's exact position (175.1, 111.9), and connect the two boards with an
off-the-shelf **2×3 female–female jumper cable** (dupont or IDC ribbon style,
like the Raspberry Pi GPIO jumpers, ~$1).

Why this is the clean option:

- same footprint class the board was designed around → **the mic board and J4
  stay completely unchanged**;
- the BOOT button trace (a 0.2 mm-wide copper wall at x=173.7–173.9,
  y=106–116) threads exactly through the gap between the header's pad columns,
  as in the original design (0.63 mm clearance verified on both sides);
- the expensive socket and the hand-soldering step disappear — JLC assembles
  everything;
- verified trace-level implementation plan below.

Caveats: no latch (same as the original), and like the original, a 2×3 can be
plugged rotated 180° — mark pin 1 in silkscreen on both boards.

**Implementation plan (all coordinates verified against the existing copper
map at KiCad's default 0.2 mm clearance):**

1. *Schematic* (`Main_Components.kicad_sch`): change J5's footprint to
   `kallsup:PinHeader_2x03_P2.54mm_Vertical_SMD_PZ254-2-03-S-8.5`
   (same as J4). Pin nets unchanged.
2. *PCB*: replace the J5 footprint block (at 175.1, 111.9, rot 0, F.Cu) with
   the PZ254 footprint. New pad centers: x 172.56 / 175.1 / 177.64,
   y 108.78 / 115.02. Pads 2/3 (GND) connect via the existing F.Cu GND pour
   after a zone refill — no traces needed.
3. *Trace edits*:
   - **MIC_SCK** (fixes the bug in §2): truncate B.Cu (168.2,107)→(176.6,107)
     at (172.2,107); delete (176.6,107)→(177.1,107.5); add via (172.2,107);
     add F.Cu (172.2,107)→(172.56,108.78) ending inside pad 1.
   - **MIC_WS**: delete (174.6,115.4)→(173.5,114.3); add B.Cu
     (173.5,114.3)→(175.9,111.9); add via (175.9,111.9); add F.Cu
     (175.9,111.9)→(175.1,114.8) passing through pad 4.
   - **MIC_SD**: delete F.Cu (172.2,107.6)→(172.2,105.2); add B.Cu
     (172.2,105.2)→(174.5,105.4) and (174.5,105.4)→(178.0,105.8); add via
     (178.0,105.8); add F.Cu (178.0,105.8)→(178.0,108.0) ending inside pad 5.
   - **+3V3** (pad 6 loses its THT plane connection): add via (177.9,117.3)
     to the In2 +3V3 plane; add F.Cu (177.9,117.3)→(177.9,115.5) ending
     inside pad 6.
4. *Production files*: add to `kallsup_bom.csv`
   (`Conn_01x06_Pin,J5,PinHeader_2x03_P2.54mm_Vertical_SMD_PZ254-2-03-S-8.5,C3294461`)
   and to `kallsup_cpl.csv` (`J5,175.100000mm,-111.900000mm,Top,0.000000`).
   Re-export gerbers/drills and re-zip.
5. *README*: drop the "buy Samtec HLE-103-02-L-DV-PE-BE and solder J5"
   instruction; instead "buy a 2×3 female–female jumper cable, 10–15 cm
   (dupont or IDC ribbon style)".

**After editing:** open in KiCad → *Refill all zones* (the pours are stored
stale) → DRC → re-export gerbers. The `jlcpcb/` files in the repo are the old
revision and must be regenerated.

### 3b. JST ZH 1.5 mm (the battery/speaker connector family) — infeasible as-is

An exhaustive placement search (all four rotations × both outer layers ×
0.25 mm grid, 0.2 mm copper clearance, antenna/tab keepouts enforced) for the
ZH 1×6 (`B6B-ZR-SM4-TF`) found **no legal placement anywhere**:

- **F.Cu (top): zero spots.** The board is fully congested on top.
- **B.Cu (bottom): one copper-legal spot** — directly underneath the ESP32-S3
  module, i.e. physically unusable.

The old J5 neighborhood specifically is boxed in by:

- the BOOT trace wall (x 173.7–173.9, y 106–116) which deliberately threads
  *between* the original 2×3 pad columns — any wider connector crosses it;
- Q2 + R28/R29 + CELL-/G_DSG battery routing immediately to the left;
- C21/SYS/USB-shield routing immediately above;
- U5-EN and SW3 immediately below.

~20 hand-routed corridors were attempted around the old J5 spot; every one
fails clearance by less than 0.2 mm. The 2×3 envelope is essentially the
largest thing that fits there — which is why the creator chose it.

**ZH 3-pin (B3B-ZR-SM4-TF, the same part as battery connector J3):** a search
finds exactly **one cluster of legal spots** near the old J5 position
(F.Cu, rot 270, center ≈ (175.55, 111.8)). That's room for only one connector;
a second 3-pin ZH has no physically usable home (the remaining copper-legal
spots are under the USB connector body or under the ESP32 module). So a
"two 3-pin ZH + two short cables" split is theoretically possible but needs a
home for the second connector and is not recommended.

**ZH dual-row (B2B-ZR 2×3):** the board-side receptacle exists, but the
cable-side dual-row ZH crimp housing is not a commonly stocked item — not
recommended for a "simple short cable" goal.

### 3c. Signal integrity over the cable

The I²S clock (≤ ~1 MHz for 16 kHz/32-bit frames), word select and data lines
are happy over a 10–15 cm jumper, especially with the existing pinout where
pins 2–3 (GND) sit adjacent to the clock lines. Keep the cable away from the
USB-C charge path and it's a non-issue.

### 3d. Mic board mounting

With a cable, nothing locates the mic board anymore. Suggestion: double-sided
foam tape at the Kallsup's original mic hole — it also gives the mic an
acoustic seal, and lets you position the mic optimally. If screw mounting is
preferred, two M2 holes fit in the free area of the mic strip (roughly
x 163–169 mm, y 76–82 mm in panel coordinates) — but holes would need the mic
strip's traces nudged, so tape is the zero-change option.

---

## 4. Summary

| Option | Fits? | Cost/effort | Notes |
|---|---|---|---|
| 2×3 header + 2×3 jumper cable | ✅ verified | minimal | recommended; JLC-assembles J5; fixes the SCK bug |
| JST ZH 1×6 | ❌ no legal placement | major redesign | would require moving R28/R29/SW3 and rerouting the battery sense network |
| Two JST ZH 3-pin | ⚠️ half-fits | moderate | only one connector has a verified home |
| JST ZH dual-row | ⚠️ part availability | — | cable-side housing unclear |

Regardless of option, **close the MIC_SCK gap at J5 pin 1 (§2)** — it is a
live defect in the current gerbers.

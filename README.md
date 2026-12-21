# Battery PCB v2: AV bay recovery cells + 3S Pigeon Vision pack

The battery board for the SSI IREC AV bay. It holds:

- one 1S cell for each recovery flight computer (COTS TeleMetrum and SRAD Aerolotl), each with its own pin-switch arming plug;
- a 3S pack that powers the Pigeon Vision carrier.

Open `battery_pcb_30pin.kicad_pro` in KiCad 10. The board is a 5.72 in (145.3 mm) round, 2-layer disc for the AV bay.

> **Forked from [`Aerolotl_KiCAD/BatteryPCB_30pin`](https://github.com/stanford-ssi/Aerolotl_KiCAD/tree/main/BatteryPCB_30pin)** (11 Oct 2026 version) in December 2026.
> **Removed:** the 2S camera pack, the ESP32 DevKit sockets, the LMR51430 5 V buck, the RunCam Split 4 harness and its standoffs. Pigeon Vision now records the flight.
> **Added:** the 3S pack block and reverse-polarity protection on the COTS line.
> The old Gerbers, BOMs, layout scripts, renders and STEP exports describe the ESP32 board. They stay in the original repo and were deliberately not copied here.

**Status (Dec 2026):** schematic in progress, PCB parts placed but **not routed**. **Not ready to order.** There are no fabrication files in this repo yet; generate them from the current design when layout is finished.

---

## What's on it

| Block | Parts | Path |
|---|---|---|
| COTS supply (TeleMetrum) | BT1 18650, SW2, Q1 + R1, J5 | BT1 → SW2 (COTS ARM pin switch) → Q1 reverse-polarity PMOS → J5 XT30 |
| SRAD supply (Aerolotl) | BT2 18650, SW3, J6 | BT2 → SW3 (SRAD ARM pin switch) → J6 XT30 |
| 3S pack (Pigeon Vision) | BT3–BT5 21700, F1, J2 | BT3–BT5 in series → F1 7 A fuse → J2 XT60 |
| 3S balance tap | J1 | JST-XH 4-pin to every cell junction |
| Test points | TP1–TP3 (3S), TP5–TP8 (1S) | TP1 `3S_P` (before fuse), TP2 `3S_OUT` (after fuse), TP3 `3S_GND`; TP5/TP6 COTS +/−, TP7/TP8 SRAD +/− |

3S pack voltages: 9.0 V empty, 10.8–11.1 V nominal, 12.6 V full. Load: about 27 W average and 45 W peak, so about 2.5 A average and under 5 A peak.

---

## Design decisions worth knowing

### 1. The Pigeon Vision carrier already protects its own input, so the 3S block here is minimal

From the carrier design ([`stanford-ssi/PigeonVision`](https://github.com/stanford-ssi/PigeonVision), `hardware/carrier/`):

| Function | Where it lives |
|---|---|
| On/off pull-pin switch | Carrier, on its own XT30 (J6) to the LM74502 EN/UVLO pin. Pin in = off, pin pulled = on. |
| Undervoltage lockout | Carrier: off at 9.69 V (3.23 V/cell), restart at 10.54 V |
| Reverse polarity, reverse current, overvoltage | Carrier: LM74502 + two back-to-back MOSFETs |
| TVS clamp | Carrier: SMBJ18CA |
| **Fuse** | **This board (F1).** The carrier input is unfused. |

So this board does not duplicate the switch, UVLO, reverse-polarity protection or TVS. F1 is the only short-circuit protection between three unprotected cells and the harness, so it sits right at the pack.

**F1: Bourns SF-2410FPA700W-2** (LCSC C3166783), 7 A fast-acting, 2410:

- Interrupting rating 300 A @ 32 VDC. A shorted 3S pack can source a few hundred amps, so this rating matters more than the current rating.
- 9.7 mΩ typical, about 0.08 W at 2.8 A.
- Carries 100 % of rating for at least 4 hours. At 60 °C the derating curve gives about 92 %, roughly 6.4 A. That is well above the ~2.8 A worst-case continuous load.
- A one-time fuse was chosen over a PTC because a PTC sized for this load runs close to its hold current in a hot bay and could trip in flight.
- The footprint `battery_pcb:Fuse_Bourns_SF-2410FPA_6125Metric` follows the datasheet's recommended pad layout: 2.8 × 3.15 mm pads, 3.0 mm gap.

### 2. The COTS line has reverse-polarity protection; the SRAD line does not need it

A cell put in its holder backwards is the realistic failure. The TeleMetrum's own series diode only protects its logic. Its charger and pyro outputs sit on the battery terminals, so a reversed cell can damage it or drive current through a connected e-match.

- **Q1 DMP2022LSS-13** (LCSC C154919), P-channel, SOIC-8. Drain is on the switch side (`COTS_SW`) and source on J5 (`COTS_OUT`). The body diode points battery → load and blocks a reversed cell.
- **R1 100 k** pulls the gate to `COTS_BAT−`, so V<sub>GS</sub> ≈ −V<sub>cell</sub> and Q1 is fully on.
- The DMP2022 is specified at −2.5 V gate drive (22 mΩ), so it stays fully on with a nearly empty cell. This is the same part and circuit as Aerolotl's battery input.
- The drop at a ~4 A e-match pulse is about 0.09 V.
- The channel conducts both ways, so the TeleMetrum can still charge the cell over its own USB.
- **SRAD:** Aerolotl already has this exact circuit on its battery input.
- **3S:** the carrier's LM74502 covers it.

### 3. The three packs' grounds are deliberately isolated

`COTS_BAT−`, `SRAD_BAT−` and `3S_GND` are separate nets. DTEG §6.9.1 requires completely independent recovery systems, power supplies included. **Do not merge the grounds.**

Any shared charging input (for example, one USB-C port feeding several chargers) would tie them together permanently. That has to be decided explicitly; see *Open items*.

---

## Connectors

| Ref | Part | Pinout | Notes |
|---|---|---|---|
| J5, J6 | AMASS XT30UPB-M (male), C428721 | pin 1 = −, pin 2 = + | Footprint keeps the legacy `XT30UPB-F` name. The cable takes an XT30U-F. XT30 holds by friction, so tie the plugs for flight. |
| J2 | AMASS XT60, vertical | pin 1 = −, pin 2 = + | Matches the Pigeon Vision carrier's J1, so the cable is straight-through. **Gender TBD.** |
| J1 | JST B4B-XH-A, vertical | 1 `3S_GND` (0 V), 2 `3S_C1` (4.2 V), 3 `3S_C2` (8.4 V), 4 `3S_P` (12.6 V) | Balance tap. Confirm the order matches the balance charger before making cables. |
| SW2, SW3 | Molex Micro-Fit 3.0 2-pin, 0436500215 | contact closed = armed | Leads to the pin switches |

---

## Net classes

| Class | Track | Clearance | Nets |
|---|---|---|---|
| Power_3S | 2.8 mm | 0.3 mm | `3S_P`, `3S_OUT`, `3S_GND` (5 A on 1 oz copper) |
| Pyro | 1.0 mm | 0.4 mm | `COTS_BAT±`, `COTS_SW`, `COTS_OUT`, `SRAD_BAT±`, `SRAD_SW` |
| Power | 1.0 mm | 0.3 mm | `3S_C1`, `3S_C2` (balance taps, low current) |

---

## Assembly

- **JLC assembles the bottom side only.** All SMD parts go on the bottom: Q1, R1, F1.
- The front is hand-soldered: XT30s, Micro-Fits, and the 18650 holders.
- The battery holders are not stocked at LCSC. Hand-solder them with a big chisel tip.
- Passives are 0603 (or 0805), to match the original board.

**Bench checks, before connecting anything:**

1. **3S:** TP1 → TP3 reads 11–12.6 V on a charged pack. About 7–8 V or 3.7–4.2 V means a cell is in backwards. TP1 ≠ TP2 means F1 is open.
2. **Each 3S cell, through J1:** all three within a few tens of mV of each other.
3. **1S cells:** measure across their own pairs (TP5/TP6, TP7/TP8). Never measure to `3S_GND`, because the grounds are isolated.
4. **COTS reverse-polarity check:** with the cell reversed and SW2 closed, J5 pin 2 should read about 0 V.

**Operations:**

- Charge the 3S before every flight. The carrier won't restart below 10.54 V.
- With its pull-pin in, the carrier still draws about 1.9 mA, so unplug J2 for storage.
- Use **unprotected** cells. Protection boards can cut power during a pyro event, per the Altus Metrum manual. Pick cylindrical, metal-cased Li-ion (DTEG §6.17).

---

## Open items

1. **Charging.** The team wants a charging circuit for each pack. Not designed yet. To decide:
   - onboard charger ICs vs. charge ports for external chargers;
   - one shared input (merges the grounds) vs. one per pack;
   - whether the TeleMetrum's built-in charger covers the COTS cell.

   A 3S charger needs cell balancing and a step-up from USB 5 V. J1 already supports an external balance charger.
2. **21700 holders.** Choose the holder part and footprint for BT3–BT5. Check width and height against the AV-bay stack, the rod washers and the TeleMetrum sled.
3. **J2 gender:** male (matches J5/J6 and the carrier) or female (shrouded live side).
4. **Fuses on the 1S lines.** The same 7 A Bourns part would pass the TeleMetrum's ~4 A, ≤ 1 s fire pulse and blow on a short.
5. **Layout:**
   - route the PCB;
   - delete the old `COTS_SW`–J5 track segment where Q1 now sits (it currently shorts `COTS_SW` to `COTS_OUT` in DRC);
   - refill zones;
   - DRC clean.
6. **Fabrication:** generate the Gerbers, BOM, CPL (bottom side) and a board STEP for the Onshape AV-bay model.

---

## Mechanical dimensions (unchanged from the original board)

Front view (battery side), origin at the board centre, x right, y up toward the pin-switch stack (the Onshape frame). All dimensions in mm.

| Feature | Size | Position |
|---|---|---|
| Board | Ø 145.29 (5.720 in), 1.6 mm FR-4 | centred |
| Rod holes H1/H2 (3/8 in threaded rod) | Ø 10.32 | (−60, 0), (60, 0) |
| Rod washer keep-out (no copper, both faces) | Ø 21.2 | around H1/H2 |
| TeleMetrum sled screw holes H3/H4 (M4) | Ø 4.5 | (−8.7, −50), (8.7, −50) |
| Sled screw keep-out | Ø 9.6 | around H3/H4 |
| Pin-switch stack bolt holes H5/H6 (M3) | Ø 3.2 | (18.5, 41.88), (−18.5, 48.88) |
| Pin-switch stack footprint | 45 wide, y 36.88 … 68.88 | x −22.5 … 22.5 |
| Edge cut-outs (W × D, centre angle CCW from +x) | 40 × 14 at 270° (COTS mount); 10 × 6 at 230° and 327°; 12 × 7 at 30°, 120°, 150°, 200° | on the rim |

The connectors and test points kept from the original board (J5, J6, SW2, SW3, TP5–TP8) are in their original positions. Positions for the new parts will be added after layout.

## Design rules

| Rule | Value |
|---|---|
| Copper clearance | 0.25 mm signals; 0.3 mm power and ground; 0.4 mm for the isolated COTS/SRAD nets |
| Track width (min) | 0.25 mm; pyro paths ≥ 1.0 mm; 3S power ≥ 2.8 mm |
| Copper to board edge | 0.5 mm |
| Hole clearance / hole to hole | 0.3 mm / 0.5 mm |
| Via | ≥ 0.6 mm pad, 0.3 mm drill; power vias 0.8 / 0.4 mm |
| Silkscreen | 0.15 mm to other silk and to the edge; text ≥ 0.8 mm |

The layout is now edited by hand in KiCad. The original repo's layout-generation scripts were not carried over: they rebuild the old ESP32 board.

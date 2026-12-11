# High-Fidelity Garmin Avionics Simulation for FlightGear Flight Simulator

This repository is dedicated to building the deepest, most authentic Garmin
avionics simulations ever created for any commercial or non-commercial flight
simulator.

---

## Engineering Philosophy

Every unit in this repository is built to the same quality standard:

* **Ground-Truth Display Reconstruction:** Character ROMs, sub-cell micro-fonts, firmware-specific text truncations, flash timings, and exact pixel/dot matrices are extracted directly from Garmin's manuals, photos and frame-buffer dumps  and regression-tested cell by cell.
* **Appearance & Display Shaders:** Custom GLSL shaders model the physical display medium itself (phosphor dots, inter-cell ribs, filament wires, grid meshes, smoked front glass, sunlight washout, and distance anti-shimmering) rather than slapping flat textures onto a panel.
* **Real GPS Satellite & Receiver Modeling:** Ephemeris/almanac propagation using IS-GPS-200 orbital mechanics, fuselage masking during steep banks, multi-channel acquisition states, historical Selective Availability modeling, and realistic cold/warm/Search-Sky timings.
* **Full Nav, Terrain & Airspace Math:** Authentic turn anticipation, sliding-dot CDI scaling, VNAV alerting, terrain-derived Grid MORAs, real-time airspace sector boundary bisection, Molodensky map datums.
* **Hardware, Power & Failure Fidelity:** Aircraft power buses, internal battery discharge/recharge curves, serial I/O channels (altitude serializers, fuel/air data computers), persistent cross-session memory, and factory test modes alongside realistic component and signal failures.
* **Native FlightGear Cockpit Integration:** Real electrical rack outputs (mV CDI deflection, NAV/super flags, OBI, annunciators) drive existing cockpit instruments natively alongside detent-accurate animated knobs and tactile keys.

---

## Instruments

| Instrument | Code | 3D model | Status |
|---|---|---|---|
| GNS 430W | `Nasal/` (namespace `gns430`) | yes | finished: `ASSETS/gns430/` |
| GNS 530W | `Nasal/` (shares the 430 code) | no | canvas |
| G5 (attitude / HSI) | `Nasal/g5/` | yes | finished: `ASSETS/g5/`|
| GPS 100 AVD | `Nasal/gps100/` | yes | LCD shader in progress |
| GPS 150 | `Nasal/gps150/` | placeholder | VFD shader in progress |
| GPS 155 TSO | `Nasal/gps150/` (`config/variant` `gps155`) | placeholder | approaches, SIDs and STARs from FlightGear's procedures in progress |
| GI 275 | `Nasal/gi275/` | placeholder | canvas |
| GTN 650Xi / 750Xi | `Nasal/gtn650/` | no | canvas |
| GNC 255 / GTR 225 | `Nasal/gnc255/` | no | canvas |
| GTX 330 / 335 / 345 | `Nasal/gtx330/`, `Nasal/gtx3x5/` | no | canvas |

Reference for every instrument (pages, features, configuration, properties):
[`docs/INSTRUMENTS.md`](docs/INSTRUMENTS.md). Per-unit notes:
[`docs/GPS100.md`](docs/GPS100.md), [`docs/GPS150.md`](docs/GPS150.md),
[`docs/GPS150-FEATURES.md`](docs/GPS150-FEATURES.md).

**Navigation data:** every unit reads FlightGear's own navdata (airports,
navaids, fixes, procedures) through one shared layer, `Nasal/navdata.nas`,
so it works worldwide ([`docs/NAVDATA.md`](docs/NAVDATA.md)). The FAA-based
database (`Terrain/gpsdb`) is still available as the "faa" source.

---

## Trademark & Brand Usage Authorization

* **Logo Authorization:** Permission to use the **current Garmin logo** on instrument textures and displays within this open-source FlightGear project has been granted by **Garmin International, Inc.** (Creative Department — Brand).
* **Brand Guidelines Compliance:** Per Garmin's brand usage requirements, only the **current official Garmin logo** is used across 3D bezels, textures, and display boot screens (legacy Garmin logos are intentionally excluded).
* **Copyright:** Garmin® and the Garmin logo are registered trademarks and the exclusive property of **Garmin Ltd.** or its subsidiaries.

This project is not affiliated with or endorsed by Garmin. It is a simulation
for flight simulator use only and must never be used for real-world navigation.

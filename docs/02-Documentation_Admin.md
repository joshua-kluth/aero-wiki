---
icon: lucide/user-round-pen
title: Documentation/Admin
---
## File Naming

All design files (CAD, simulations, drawings, moulds) use one naming format so any file can be identified, sorted and traced to an aero kit iteration.

```
SS-AKNN-SYS-VMM.NN-Concept-TYP-Part
```

Example: `26-AK03-RW-V02.01-HighDF-PRT-MainElement`

| Field | Meaning | Example |
|---|---|---|
| `SS` | Season (year) | `26` |
| `AKNN` | Aero kit number: which whole-kit iteration the file belongs to | `AK03` |
| `SYS` | System code (see below) | `RW` |
| `VMM.NN` | Design version, then sub-version | `V02.01` |
| `Concept` | The design idea or experiment this version tests (see below) | `HighDF` |
| `TYP` | File type code (see below) | `PRT` |
| `Part` | What the file is, in CamelCase (No Spaces) | `MainElement` |

### System codes

| Code | System |
|---|---|
| `FW` | Front wing |
| `RW` | Rear wing |
| `SP` | Sidepods |
| `NC` | Nosecone |
| `FL` | Floor |
| `AER` | Full aero package |

### File type codes

| Code | Type |
|---|---|
| `PRT` | Part |
| `ASM` | Assembly |
| `MLD` | Mould |
| `DWG` | Drawing |
| `CFD` | Simulation |
| `SKT` | Sketch or boundary template |
| `DOC` | Document |

### Concept names

The concept names the idea being tested, so a file can be identified without opening it. Use a short name from this list, and add new ones here so the same idea is always spelled the same way.

| Concept | Meaning |
|---|---|
| `Baseline` | Starting point or reference design |
| `HighDF` | Designed to maximise downforce |
| `LowDrag` | Designed to minimise drag |

Rules for the concept:

- **Every file in a version has the same concept.** The assembly, parts, simulations and moulds of `V02.00` all carry the same concept name.
- **It changes only when the major version changes**, never between sub-versions.
- **One concept per major version**, per system, per season. `V02` is always the same concept.
- **Parallel experiments get their own major version.** `V02-HighDF` and `V03-LowDrag` can be built and tested side by side, and major numbers don't have to be used in time order.

### Version rules

**Aero kit number (`AKNN`)**
We build the aero kit one iteration at a time. Everyone designs for the same aero kit iteration, we see how it works together, then move on to the next. Increase `AKNN` only when the whole team starts a new aero kit iteration.

**Design version (`VMM`)**
Increase when the **concept** changes, for example a new element stack, a different number of elements, or a new floor layout. Change the concept name to match, and reset the sub-version to `00`.

**Sub-version (`NN`)**
Increase for **refinements** within the same concept, for example changing straight extrusions to curved ones, or adjusting angles and fillets. The concept name stays the same.

| Change | Version | Concept |
|---|---|---|
| Rear airfoils as straight extrusions | `V01.00` | `Baseline` |
| Same stack, now curved | `V01.01` | `Baseline` |
| Same stack, angles adjusted | `V01.02` | `Baseline` |
| New element stack for more downforce | `V02.00` | `HighDF` |

!!! warning "A new aero kit number does not reset versions"
    Versions belong to the design, not the aero kit. Moving from `AK03` to `AK04` does **not** send versions back to zero. Versions keep counting up through the whole season and only reset when the **year** resets (see below).

### Versions across aero kits and seasons

The version belongs to the whole system design (e.g. the rear wing), not to a single file. Every file that makes up that design (assembly, parts, simulations, moulds) carries the same version number and concept. Versions carry on from one aero kit to the next, and restart at `V01.00` only at the start of a new season:

| File | Meaning |
|---|---|
| `26-AK03-RW-V02.01-HighDF-ASM-RearWing` | Rear wing assembly in aero kit 3 |
| `26-AK04-RW-V02.01-HighDF-ASM-RearWing` | Unchanged in aero kit 4: same version, new `AKNN` |
| `26-AK04-RW-V02.02-HighDF-ASM-RearWing` | Refined for aero kit 4: sub-version goes up |
| `26-AK05-RW-V03.00-LowDrag-ASM-RearWing` | New concept for aero kit 5: major version goes up |
| `27-AK01-RW-V01.00-Baseline-ASM-RearWing` | New season: aero kit number and versions restart |

### Example set (rear wing)

A complete set of files for one rear wing design:

```
26-AK04-RW-V02.00-HighDF-ASM-RearWing
26-AK04-RW-V02.00-HighDF-PRT-MainElement
26-AK04-RW-V02.00-HighDF-PRT-Flap1
26-AK04-RW-V02.00-HighDF-PRT-Flap2
26-AK04-RW-V02.00-HighDF-PRT-Endplate
26-AK04-RW-V02.00-HighDF-SKT-AirfoilProfile
26-AK04-RW-V02.00-HighDF-CFD-FullCarRun01
26-AK04-RW-V02.00-HighDF-MLD-MainElementTop
26-AK04-RW-V02.00-HighDF-MLD-MainElementBottom
26-AK04-RW-V02.00-HighDF-DWG-MountingPlate
```

When the design is refined (for example the airfoils are curved), the whole set moves to the next sub-version, with the same concept:

```
26-AK04-RW-V02.01-HighDF-ASM-RearWing
26-AK04-RW-V02.01-HighDF-PRT-MainElement
26-AK04-RW-V02.01-HighDF-PRT-Flap1
26-AK04-RW-V02.01-HighDF-CFD-FullCarRun01
```

### Version register

Each design version is logged in one table, so anyone can look up what a version number means and how it performed. Add a row when a new **major** version is created, and add a row for each sub-version when it is released.

| Version | Aero kit | Concept | Key change | Result |
|---|---|---|---|---|
| `RW-V01.00` | `AK03` | `Baseline` | Straight extruded airfoils, 2 elements | |
| `RW-V01.01` | `AK03` | `Baseline` | Curved airfoils | |
| `RW-V02.00` | `AK04` | `HighDF` | New 3-element stack | |
| `RW-V03.00` | `AK05` | `LowDrag` | Reduced angle of attack, 2 elements | |

!!! note
    The rows above are examples. Replace them with your own and fill in the Result column (downforce, drag, test findings) as data comes in.

### Rules

- **Never overwrite or reuse a name.** Every change is a new version, and old versions stay in the archive folder.
- **Copy the whole set to a new version.** When a design moves to the next sub-version, copy every file in the set (including unchanged ones) to the new version number, so each version is a complete, self-contained set.
- **Unchanged designs between aero kits:** if a design doesn't change, copy it, change only `AKNN` and keep the version and concept.
- Use hyphens only between fields, with no spaces or other special characters. Write `Concept` and `Part` in CamelCase (meaning without spaces).
- Always zero-pad numbers (`V02.01`, not `V2.1`), so files sort correctly.
- Keep the original file extension (`.step`, `.sldprt`, `.pdf`, etc.).

!!! note
    Use the same name for related files. A part, its mould and its drawing should differ only in the `TYP` code (and `Part`, if they describe different pieces).
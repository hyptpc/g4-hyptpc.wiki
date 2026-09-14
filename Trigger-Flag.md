`trig_flag` is an integer bit mask written to both `g4hyptpc` and
`g4hyptpc_light`. Multiple satisfied conditions are represented by the sum
of their bit values. The flag is evaluated for every event independently of
`AcceptanceStudy`.

## Bit definition

| Bit | Value | Name | Condition |
| --- | ---: | --- | --- |
| 4 | 16 | Beam | Beam condition is satisfied. |
| 3 | 8 | KVC | At least one KVC hit has $\beta > 1/1.46$. |
| 2 | 4 | HTOF Mp | The HTOF multiplicity reaches `TrigHtofMulti`. |
| 1 | 2 | HTOF Forward | A configured forward HTOF segment has Edep above `TrigHtofFwdEdep`. |
| 0 | 1 | TPC | Every PDG species in the generator's TPC checklist passes the layer-multiplicity requirement. |

The bit values are independent. For example, `31` means that all five
conditions are satisfied; `17` means Beam and TPC only.

## Beam bit (bit 4)

The beam condition requires all of the following:

1. At least one unique BH2 segment in `TrigBh2Seg` has deposited energy of at
   least `0.2 MeV/cm × BH2 thickness [cm]`.
2. The BAC veto passes: no BAC hit may have $\beta > 1/1.115$.
3. For a non-`Combine` run, the event must also contain at least one TGT hit.
   In `Combine` mode, the TGT-hit requirement is not part of this bit.

The default BH2 segment list is `3 4 5 6 7 8 9`.

## Reaction bits (bits 0–3)

Bits 0–3 are evaluated for the reaction generator in `Combine` mode when it
has a TPC checklist. They retain the Beam bit from the preceding beam event.

### TPC bit (bit 0)

For each checklist PDG, distinct TPC layer IDs in `[0, 31]` are counted.
Each species must have at least `TrigTpcLayerMulti` layers (default: `5`).
For channels marked as requiring the focus parent, only hits whose
`Mother(0)` equals the recorded focus-parent ID are counted.

| Generator | Reaction/channel | Required TPC PDG(s) | Focus-parent requirement |
| ---: | --- | --- | --- |
| 7202 | eta Lambda | `2212, -211` | Lambda |
| 7203 | pi0 Lambda | `2212, -211` | Lambda |
| 7204 | pi+ Sigma- | `+211, -211` | none |
| 7205 | pi0 Sigma0 | `2212, -211` | Lambda |
| 7206 | pi- Sigma+ | `-211, +211, 2212` | none |
| 7207 | K p | `-321, 2212` | none |
| 7208 | K0 n | `+211, -211` | K0S |
| 7212 | pi- pi+ Lambda | `2212, -211, +211` | none |
| 7213 | pi+ pi- Sigma0 | `2212, -211, +211` | none |
| 7214 | pi- pi0 Sigma+ | `2212, -211` | none |
| 7215 | pi+ pi0 Sigma- | `-211, +211` | none |
| 10402 | Phi Phi | `+321, -321, +321, -321` | focus parent |

Repeated PDGs in a checklist (currently 10402) are checked independently by
the implementation, but have identical hit-selection criteria.

### KVC bit (bit 3)

Set when any KVC hit is above the Cherenkov threshold, $\beta > 1/1.46$. 

### HTOF Mp bit (bit 2)

HTOF segments are counted if their deposited energy is greater than
`0.2 MeV/cm × HTOF thickness [cm]`. The segments in `TrigHtofMpOffSeg`
(default: `0 5`) are ignored. Before counting, pairs `(1, 2)` and `(3, 4)`
are each merged into one multiplicity channel. These pairs are the two HTOF
channels physically split into left/right segments by the beam window: hits in
both members of either pair count as one Mp channel, not two. No other
adjacent-segment pair is merged. The default required multiplicity is
`TrigHtofMulti = 2`.

All HTOF segment numbers on this page (`TrigHtofMpOffSeg`, the merge pairs,
and `TrigHtofFwdSeg`) are Geant4 `Mother(1)` copy numbers and are **0-origin**.
They may therefore differ by one from a 1-origin detector segment label used
elsewhere.

### HTOF Forward bit (bit 1)

Set when any segment in `TrigHtofFwdSeg` has Edep greater than
`TrigHtofFwdEdep`. Defaults are segments `9` through `29` (0-origin HTOF
copy numbers) and `3.0 MeV`. Despite the historic variable name, no proton
PID is applied by this condition.

## Configuration

These optional keys are read from the run configuration. Omitting a key uses
the listed default.

| Key | Default | Meaning |
| --- | --- | --- |
| `TrigTpcLayerMulti` | `5` | Minimum distinct TPC layers per checklist species. |
| `TrigHtofFwdEdep` | `3.0` MeV | Forward HTOF Edep threshold. |
| `TrigHtofMulti` | `2` | Required HTOF multiplicity for bit 2. |
| `TrigBh2Seg` | `3 4 5 6 7 8 9` | BH2 segments accepted for the Beam bit. |
| `TrigHtofMpOffSeg` | `0 5` | 0-origin HTOF segments excluded from bit-2 multiplicity. |
| `TrigHtofFwdSeg` | `9 ... 29` | 0-origin HTOF segments accepted for the Forward bit. |

The fixed BH2/HTOF dE threshold is `0.2 MeV/cm`. It is not currently a
configuration key.

## Provenance in ROOT output

At the beginning of a run, the ROOT output writes a `TNamed` object named
`trig_param`. Its title is JSON containing the effective run settings, cuts,
segment lists, fixed HTOF merge pairs, and trigger channels. Use it when
reproducing an analysis rather than assuming the defaults above.

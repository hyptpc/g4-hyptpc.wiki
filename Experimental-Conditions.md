# Experimental conditions in the simulation

The run configuration (`param/conf/*.conf`) controls both physical transport
conditions and selected detector-response effects. This page separates effects
that change Geant4 transport from effects applied only to saved analysis data.

## Overview

| Condition | Main configuration key(s) | Applied to |
| --- | --- | --- |
| Event-by-event beam phase space | `BEAM` | Primary beam position and momentum / reaction kinematics |
| Target material and shape | `TargetMaterial`, `TargetVP`, `DSIZE` | Geant4 geometry and interactions |
| Detector geometry | `DCGEO`, `DSIZE` | Geant4 geometry, placement, and acceptance |
| SHS magnetic field | `SHSFLDMAP`, `ShsFieldMap`, `SHSFLDCALC`, `SHSFLDNMR`, `ShsField` | Charged-particle transport |
| Physics processes | `EM`, `HADRON`, `DECAY` | Geant4 process construction |
| HypTPC position resolution | `ResType` | Saved TPC hit coordinates, not transport |
| HypTPC pad response | `TPCPadOn` | Pad-level sensitive detector / digitization output |
| Optional forward detectors | `IncludeFTOF` | Constructed detector geometry |
| Iron-step killing | `KillStepInIron` | Track transport; can change acceptance |

## Beam profile

`BEAM` points to a ROOT file containing a tree named `tr` with the branches:

```text
pointInx, pointIny, pointInz  # mm
pInx, pIny, pInz             # GeV/c
```

At every new beam event, `BeamMan` picks one entry uniformly at random. The
sampled position and three-momentum are used directly by E72 generator `7201`
and by reaction-only generation. In Combine mode, a new profile entry is read
for each transported beam event, but not for the following reaction event; the
reaction instead uses the accepted beam particle's momentum at TGT.

`BeamMom` is the nominal momentum parameter used by some generators. For the
current `BeamMan` ROOT-profile path, it does **not** rescale the stored
event-by-event momentum: the code calculates a scale but deliberately stores
the original profile vector. Select a `BEAM` profile appropriate to the desired
run momentum rather than expecting `BeamMom` to retune that profile.

See [Beam and Reaction Generation](Beam-and-Reaction-Generation) for the
beam/reaction/Combine event flow.

## Geometry and target

`DCGEO` and `DSIZE` are parameter files used to place and size detector
components. They therefore determine material budgets, active areas, and
geometrical acceptance in Geant4 transport.

`TargetMaterial` selects the Geant4 material assigned to the target volume
(for example `LH2`). It changes energy loss, scattering, secondary production,
and beam survival in the target. For E72/E104, the usual target is cylindrical
and includes modeled target-container materials. `TargetVP: 1` replaces the
normal target solid with a very thin box (`0.001 mm` half-thickness in one
dimension), for a virtual-target study; it is not equivalent to the normal
physical LH2 target.

## Magnetic field

The SHS field is constructed for this geometry. Choose its model with
`ShsFieldMap`:

| Setting | Applied field |
| --- | --- |
| `ShsFieldMap: 0` | Uniform `By = ShsField` inside the configured SHS field volume. |
| `ShsFieldMap: 1` | Interpolated field from `SHSFLDMAP`. |

For a map, every field value is multiplied by

```text
SHSFLDNMR / SHSFLDCALC
```

before use. In practice, `SHSFLDCALC` is the calculation/reference value and
`SHSFLDNMR` is the NMR normalization. An optional configured field offset is
also applied when `ShsFieldOffset: 1`. These settings affect charged-particle
trajectories during Geant4 transport, not merely reconstructed output.

## Physics processes and tracking options

The physics list registers electromagnetic, decay, hadronic elastic/inelastic,
stopping, ion, and neutron-cut components, then enables groups using the run
configuration:

| Key | Effect |
| --- | --- |
| `EM` | Enables the electromagnetic physics group. |
| `DECAY` | Enables Geant4 particle decays. |
| `HADRON` | Enables the remaining hadronic/stopping/ion/neutron physics groups. |

`KillStepInIron: 1` forcibly stops tracks whose pre-step material is Iron. It
is useful for a speed or background-control study, but it is an approximation:
particles that would otherwise emerge from iron will not be transported. Use
it consistently when comparing simulation with a reference sample.

`IncludeFTOF: 1` constructs the optional CVC, SAC3, and SFV detector systems.
It changes geometry and can therefore change material effects and recorded
hits, not just output branches.

## HypTPC position resolution (`ResType`)

`ResType` is applied in `EventAction` when TPC hits are converted to
`counterData` / TPC branches. It does **not** change the Geant4 step, energy
loss, or particle trajectory. The original Geant4 hit position is retained in
`x0tpc`, `y0tpc`, and `z0tpc`; the smeared position is written to `xtpc`,
`ytpc`, and `ztpc`.

| `ResType` | Model |
| ---: | --- |
| `0` | Simple HypTPC model: transverse Gaussian smearing based on the HIMAC diffusion parameterization (`Dt = 0.18 mm/sqrt(cm)`, with drift-distance dependence), plus `sigma_y = 1.0 mm`. |
| `1` | E42-data-based model: Gaussian vertical and transverse resolution depends on drift coordinate, pad orientation, and track angle. Inner (`layer < 10`) and outer layers use separate fixed parameter sets. |
| Other | Falls back to the `ResType: 0` simple model and prints a warning. |

For `ResType: 1`, the component resolution estimates are saved as `resxtpc`,
`resytpc`, and `resztpc`; `resoX` stores the magnitude of that resolution
vector. For `ResType: 0`, `resoX` stores the transverse smearing sigma.

Truth-level detector hits and smeared TPC analysis coordinates coexist in the
ROOT output, so analyses should select branches deliberately.

## HypTPC pad response and dead channels

With `TPCPadOn: 0`, the standard TPC sensitive detector is used. With
`TPCPadOn: 1`, the pad-level TPC sensitive detector is additionally enabled
and TPC pad branches are written. The pad-response implementation includes
electron-statistics fluctuations, transverse diffusion, GEM avalanche
spreading, and pad-threshold selection.

During TPC hit conversion, pads listed as dead by `TPCPadHelper::GetDeadCon()`
are skipped. Thus the TPC output already includes the configured dead-channel
mask; a hit on a masked pad is not merely flagged for later removal.

## Example: typical E72 Combine conditions

```text
BEAM:           param/BEAM/beam_simul/beam_profile_run02270_-735.root
DCGEO:          param/DCGEO/DCGeomParam_E72_0
DSIZE:          param/DSIZE/DetSize_E72_0
SHSFLDMAP:      param/FLDMAP/fieldmap/ShsFieldMap_E42_20190903_1T

TargetMaterial: LH2
TargetVP:       0
ShsFieldMap:    1
SHSFLDCALC:     1.0
SHSFLDNMR:      -1.0
EM:             1
HADRON:         1
DECAY:          1
ResType:        1
TPCPadOn:       1
IncludeFTOF:    0
KillStepInIron: 1
```

The example uses the E42 field map, E42-data-based TPC coordinate smearing,
and the configured real beam profile. It is a reproducible starting point, not
a universal setting for every run.

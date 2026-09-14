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

### E42-data-based model in detail (`ResType: 1`)

This model is implemented in `AnaManager::SetCounterDataExp()`. The E42
resolution parameters are currently **hard-coded in the source code**; they
are not read from a `.conf` file or a separate calibration file. The model is
applied only after the dead-pad check, so it acts on TPC hits that survive the
configured dead-channel mask.

For a hit at position `(x, y, z)` and momentum `(px, py, pz)`, the code
defines:

$$
\begin{aligned}
dL &= y + 300, \\
\mathrm{padAngle} &= \mathrm{atan2}(-x, z), \\
\mathrm{trackAngle} &= \mathrm{padAngle} - \mathrm{atan2}(-p_x, p_z).
\end{aligned}
$$

It first calculates a vertical resolution and a transverse resolution in the
pad-normal direction:

$$
\sigma_y = \sqrt{q_0^2 + \frac{q_2^2\,dL}{q_3\exp(-q_1 dL)}}
$$

$$
\sigma_t = 1.2\sqrt{p_0^2 + \frac{p_2^2\,dL}{p_3\exp(-p_1 dL)}+ \frac{p_4^2\tan^2(\mathrm{trackAngle})}{12p_5}}
$$

The parameter sets used by the current code are:

| TPC layer | `p0` | `p1` | `p2` | `p3` | `p4` | `p5` | `q0` | `q1` | `q2` | `q3` |
| --- | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: |
| Inner: `layer < 10` | 0.7503 | 0 | 0.0953 | 100 | 9.0 | 1.6908 | 1.0 | 0 | 0 | 1.0 |
| Outer: `layer >= 10` | 0.3871 | 0 | 0.0953 | 100 | 12.5 | 3.6502 | 1.0 | 0 | 0 | 1.0 |

The supplied vertical parameters reduce to `sigma_y = 1.0 mm` in the current
implementation. In particular, `q1 = 0`, `q2 = 0`, and `q3 = 1.0` mean that
the second term in the vertical-resolution formula is exactly zero: **`q1`,
`q2`, and `q3` currently have no effect on the E42 y-resolution.** They remain
only as inactive parameters of the general formula. The transverse resolution
has both a drift-coordinate term and a track-angle term; this is why a single
fixed spatial resolution is not an accurate description of `ResType: 1`.

The random displacement is generated as two independent Gaussian quantities:

$$
\begin{aligned}
\delta_y &\sim \mathcal{N}(0, \sigma_y), &
\delta_t &\sim \mathcal{N}(0, \sigma_t), \\
\delta_x &= \cos(\mathrm{atan2}(x,z))\,\delta_t, &
\delta_z &= -\sin(\mathrm{atan2}(x,z))\,\delta_t.
\end{aligned}
$$

Thus x and z are projections of the **same** transverse random displacement,
not separately smeared coordinates. The resolution components saved in the
ROOT tree are:

$$
\begin{aligned}
\texttt{resxtpc} &= |\cos(\mathrm{padAngle})|\,\sigma_t, &
\texttt{resytpc} &= \sigma_y, \\
\texttt{resztpc} &= |\sin(\mathrm{padAngle})|\,\sigma_t, &
\texttt{resoX} &= \sqrt{\texttt{resxtpc}^2 + \texttt{resytpc}^2 + \texttt{resztpc}^2}.
\end{aligned}
$$

`xtpc`, `ytpc`, and `ztpc` contain the resulting smeared coordinates, while
`x0tpc`, `y0tpc`, and `z0tpc` retain the original Geant4 hit coordinates.

### What `ResType: 1` does not smear

The E42 position-resolution model does not alter Geant4 transport. It also
does not apply a separate `ResType`-dependent smearing to the TPC hit momentum
(`pxtpc`, `pytpc`, `pztpc`), time (`timetpc`), particle ID, track ID, or the
energy-loss quantities written at this stage. Those values originate from the
simulated hit; only the stored hit position is modified by this model.

## HypTPC pad response and dead channels

With `TPCPadOn: 0`, the standard TPC sensitive detector is used. With
`TPCPadOn: 1`, the pad-level TPC sensitive detector is additionally enabled
and TPC pad branches are written. The pad-response implementation includes
electron-statistics fluctuations, transverse diffusion, GEM avalanche
spreading, and pad-threshold selection.

During TPC hit conversion, pads listed as dead by `TPCPadHelper::GetDeadCon()`
are skipped. Thus the TPC output already includes the configured dead-channel
mask; a hit on a masked pad is not merely flagged for later removal.

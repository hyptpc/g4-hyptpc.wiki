# Beam and Reaction Generation

This page describes the E72 generator modes controlled by
`FirstGenerator`, `SecondGenerator`, and `Combine`. The run always starts
with `FirstGenerator`; `SecondGenerator` is used only when `Combine: 1`.

The `BEAM` configuration entry supplies the sampled beam position and momentum
(`BeamInfo`). For the usual E72 setup, generator `7201` transports a sampled
K- through the detector, while generators `7202`–`7208` and `7212`–`7215`
create a specified K- p reaction at a vertex.

## Mode summary

| Mode | Essential configuration | What Geant4 generates | Main tree entries |
| --- | --- | --- | --- |
| Beam only | `FirstGenerator: 7201`, `Combine: 0` | K- from the beam profile, transported through the apparatus | Events above the output threshold; the Beam trigger additionally requires a TGT hit. |
| Reaction only | `FirstGenerator: <reaction ID>`, `Combine: 0` | Reaction daughters directly at the nominal target center | Above-threshold reaction events. The sampled beam momentum is used for reaction kinematics, but the incoming beam is not transported. |
| Combine | `FirstGenerator: 7201`, `SecondGenerator: <reaction ID>`, `Combine: 1` | Alternating transported beam event and reaction event | Accepted reaction events; optional preceding beam events when `BeamEventSave: 1`. |

`g4hyptpc_light` is filled only when `AcceptanceStudy: 1`; the main
`g4hyptpc` tree is the normal output in all modes.

## Beam only

Use generator `7201` with `Combine: 0`.

```text
FirstGenerator:  7201
SecondGenerator: -1
Combine:         0
BeamEventSave:   0   # ignored outside Combine mode
```

For every Geant4 event, a new beam phase-space entry is read from `BEAM` and a
K- primary is generated at that entry's position and momentum. It is then
transported through the full geometry. The `BEAM` branch records this incident
K- information.

The event is written to `g4hyptpc` when the generator threshold condition is
true. For generator `7201`, this condition is normally left true. The Beam
trigger bit (`trig_flag & 16`) is set only when the BH2/BAC beam condition and
at least one TGT hit are present; see [Trigger Flag](Trigger-Flag) for the
detailed trigger definition. An event can therefore be written even if its
Beam trigger bit is not set.

Example configuration: `param/conf/e72_beam.conf`.

## Reaction only

Set the desired reaction generator as `FirstGenerator` and leave
`Combine: 0`.

```text
FirstGenerator:  7202 # K- p -> Lambda eta
SecondGenerator: -1
Combine:         0
```

The code still samples `BEAM` once per event. Its momentum is used as the
incident K- momentum in the reaction kinematics, and the resulting incident
four-vector is saved as beam information. Unlike beam-only mode, no incoming
K- primary is created and transported from the beam-profile position.

The reaction daughters are generated at `SHSTarget`'s nominal global position
(the default `m_vertex_pos`). For E72 phase-space generators, events below the
reaction mass threshold generate no daughters and are not written. Above
threshold, the angular distribution is sampled from the configured differential
cross section unless `CSFlat: 1` requests flat generation.

The production vertex is thus not correlated with an individual beam track's
actual target interception. Use Combine when that correlation is required.

### Common E72 reaction IDs

| ID | Generated reaction |
| ---: | --- |
| 7202 | K- p -> Lambda eta |
| 7203 | K- p -> Lambda pi0 |
| 7204 | K- p -> Sigma- pi+ |
| 7205 | K- p -> Sigma0 pi0 |
| 7206 | K- p -> Sigma+ pi- |
| 7207 | K- p -> K- p |
| 7208 | K- p -> K0S n |
| 7212 | K- p -> Lambda pi- pi+ |
| 7213 | K- p -> Sigma0 pi+ pi- |
| 7214 | K- p -> Sigma+ pi- pi0 |
| 7215 | K- p -> Sigma- pi+ pi0 |

## Combine: transported beam followed by reaction

Combine links a real transported beam track to one reaction event. It is not a
single Geant4 event containing both the upstream beam and reaction daughters;
they are consecutive Geant4 events, with state passed from the accepted beam
event to the following reaction event.

```text
FirstGenerator:  7201 # transported beam
SecondGenerator: 7202 # desired reaction
Combine:         1
BeamEventSave:   1   # optional: also write accepted beam events
```

The state transition is:

```text
beam event (FirstGenerator = 7201)
  ├─ sample BEAM, generate and transport K-
  ├─ require a TGT hit from the expected beam particle
  ├─ retain its TGT position and momentum
  ├─ accept its traversed target thickness probabilistically
  └─ generate the next event with SecondGenerator
          ↓
reaction event (SecondGenerator)
  ├─ do not resample BEAM
  ├─ create a random reaction vertex along the accepted beam path in the target
  ├─ use the retained TGT momentum for reaction kinematics
  ├─ write the event only when above the reaction threshold
  └─ return to FirstGenerator for the next beam event
```

### Beam-event handoff and vertex

At the end of the beam event, Combine considers the first TGT hit. The hit is
accepted only if its PDG matches the experiment:

| `Experiment` | Accepted TGT particle |
| ---: | --- |
| 72 | K- (`PDG -321`) |
| 104 | anti-proton (`PDG -2212`) |

For an accepted hit, its position and momentum become the input beam state for
the reaction generator. The beam path length accumulated in `TargetPV` is the
effective thickness. A random thickness in `[0, Target Y size + 5 mm]` is
drawn; it must be positive and no larger than the accumulated thickness. If it
fails, no reaction event is scheduled and the next event is another beam
event. If it passes, `Kinematics::RandomVertex` selects the reaction vertex
from that accepted beam state and the target geometry.

During the following reaction event `m_do_generate_beam` is false, so the
beam profile is not sampled again. Each E72 reaction generator replaces its
usual beam-profile momentum with the stored target-hit momentum.

### Output behavior in Combine

| Event type | Written to `g4hyptpc` | `generator` branch | `effective_evnum` |
| --- | --- | ---: | --- |
| Beam event accepted for handoff | Only if `BeamEventSave: 1` | `FirstGenerator` | Current value |
| Reaction event | Only if above reaction threshold | `SecondGenerator` | Current value |
| Failed beam handoff / failed thickness draw | No | — | Unchanged |

After every reaction attempt, including one below threshold, Combine returns to
the beam generator and increments `effective_evnum`. A saved beam event and
its following reaction event therefore have the same `effective_evnum`.

The Beam trigger bit in Combine is evaluated without requiring a TGT hit. The
reaction trigger bits are evaluated on the subsequent reaction event and
include the retained Beam bit. See [Trigger Flag](Trigger-Flag).

Example configuration: `param/conf/e72_combine_example.conf`.

## Relevant configuration keys

| Key | Purpose |
| --- | --- |
| `BEAM` | ROOT beam-profile input sampled for beam-only and for reaction kinematics. |
| `FirstGenerator` | The only generator in non-Combine modes; the transported beam generator in the usual Combine setup. |
| `SecondGenerator` | Reaction generator used after an accepted beam handoff in Combine. |
| `Combine` | `0`: use `FirstGenerator` only. `1`: alternate accepted first-generator beam events and second-generator reaction events. |
| `BeamMom` | Nominal beam momentum parameter (GeV/c); the sampled `BEAM` entry supplies the event-by-event beam vector for the E72 modes above. |
| `BeamEventSave` | In Combine only, writes an accepted beam event before its reaction event. |
| `CSFlat` | Use flat reaction-angle generation instead of the differential-cross-section acceptance. |
| `AcceptanceStudy` | Also writes accepted output events to `g4hyptpc_light`. |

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

Combine alternates a transported beam event and a reaction event. Target
handoff, path gate, vertex sampling, and IncludeTargetFrame behavior are
documented in [Target Reaction](Target-Reaction).

    FirstGenerator beam event
      -> target/reaction handoff
      -> SecondGenerator reaction event
      -> return to FirstGenerator

Use BeamEventSave: 1 to also write the accepted beam event.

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

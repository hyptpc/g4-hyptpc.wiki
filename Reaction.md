# Reaction event saving

Whether an event is written is controlled in `AnaManager::EndOfEventAction()`.
The conditions differ substantially between reaction-only and `Combine` runs.
For the generator and vertex-generation flow itself, see
[Beam and Reaction Generation](Beam-and-Reaction-Generation).

## Important distinction: generation, trigger, and saving

These are separate concepts.

| Item | Role in a reaction event |
| --- | --- |
| Reaction mass threshold | Determines whether the reaction generator creates daughter primaries, and is the direct save condition for a reaction event. |
| `trig_flag` | Stored event information. It does **not** veto the main-tree save. |
| Differential cross section (`CSFlat: 0`) | Used to resample the generated angular distribution; it is not an additional event-save rejection after a reaction is generated. |
| `AcceptanceStudy` | Causes already accepted events to be additionally written to `g4hyptpc_light`; it does not decide whether `g4hyptpc` is filled. |

All E72 reaction generators set `threshold_con` using either
`WThresholdTwoBody` or `WThresholdThreeBody`, with the event's incident beam
momentum and a proton target at rest. If the center-of-mass energy is below the
sum of the final-state masses, the generator returns without creating reaction
daughters and sets `threshold_con = false`.

## Reaction-only (`Combine: 0`)

When a reaction ID is used as `FirstGenerator`, the reaction event is saved
exactly when `threshold_con` is true:

```text
sample BEAM momentum
  → test reaction mass threshold
      ├─ below threshold: no daughters, no g4hyptpc entry
      └─ above threshold: generate daughters and fill g4hyptpc
```

There is no requirement in this mode for a transported beam particle to reach
the target, no TGT-hit requirement, and no effective-thickness acceptance
gate. The reaction is generated at the nominal target position. When
`AcceptanceStudy: 1`, the same above-threshold event is also filled into
`g4hyptpc_light`.

## Combine (`Combine: 1`)

Combine saves a reaction event only after the preceding transported beam event
passes the target/reaction handoff. The handoff conditions and vertex algorithm
are documented in [Target Reaction](Target-Reaction).

The reaction event is then subject to the normal mass-threshold condition.
`BeamEventSave: 1` additionally writes the accepted beam event. Trigger flags
describe the event; they do not veto an above-threshold main-tree entry.

## What does not veto the main save

An above-threshold reaction is written even when its trigger flag is zero or
does not satisfy a desired bit combination. Apply trigger selections offline,
for example with `trig_flag`, rather than expecting the simulation to suppress
those events. The bit meanings are documented in [Trigger Flag](Trigger-Flag).

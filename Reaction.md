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

Combine consists of a beam event followed, only when accepted, by a separate
reaction event. A reaction event can be generated and saved only after all of
the following beam-side conditions pass.

| Step | Requirement | If it fails |
| --- | --- | --- |
| 1. Target arrival | The beam event has at least one TGT hit. | No reaction is scheduled; no beam/reaction tree entry. |
| 2. Beam identity | The **first** TGT hit has the expected PDG: K- (`-321`) for `Experiment: 72`, or anti-proton (`-2212`) for `Experiment: 104`. | No reaction is scheduled; no tree entry. |
| 3. Target path | The accumulated path length of that beam particle in `TargetPV` (`effective_thickness`) is positive. | No reaction is scheduled; no tree entry. |
| 4. Thickness acceptance | A random value in `[0, Target Y size + 5 mm]` must be no greater than `effective_thickness`. | No reaction is scheduled; no tree entry. |

After these four conditions pass, the target-hit position and momentum are
passed to `SecondGenerator`, and `Kinematics::RandomVertex` chooses the
reaction vertex in the target. The reaction generator then applies its own
mass-threshold condition.

```text
transported beam reaches TGT with expected particle
  → effective-thickness acceptance
      → generate reaction from retained target momentum
          ├─ below mass threshold: no reaction entry
          └─ above mass threshold: fill g4hyptpc reaction entry
```

Therefore, a K- that decays before reaching TGT, misses TGT, produces the
wrong first TGT particle, or fails the thickness draw produces neither a
reaction event nor a normal beam-tree entry. A reaction below mass threshold
also produces no reaction entry.

### Optional saved beam event

`BeamEventSave: 1` changes only the output of a beam event that has already
passed the four beam-side handoff conditions. It writes that beam event to
`g4hyptpc` before the reaction event is generated. It does **not** require the
following reaction to be above threshold.

Consequently, when the handoff succeeds but the reaction is below threshold:

| `BeamEventSave` | Output |
| --- | --- |
| `0` | No tree entry. |
| `1` | The accepted beam event only; no reaction entry. |

For an above-threshold reaction, `BeamEventSave: 1` yields two main-tree
entries (beam then reaction), while `BeamEventSave: 0` yields only the
reaction entry. The pair has the same `effective_evnum`; the counter is
incremented after the reaction attempt, including an attempt below threshold.

## What does not veto the main save

An above-threshold reaction is written even when its trigger flag is zero or
does not satisfy a desired bit combination. Apply trigger selections offline,
for example with `trig_flag`, rather than expecting the simulation to suppress
those events. The bit meanings are documented in [Trigger Flag](Trigger-Flag).

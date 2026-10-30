# Target reaction

Target-path reaction generation in Combine mode.
See [Beam and Reaction Generation](Beam-and-Reaction-Generation) for the general event flow.

## Conditions

| Condition | IncludeTargetFrame: 0 or absent | IncludeTargetFrame: 1 |
| --- | --- | --- |
| Beam identity | Expected particle in TGT | Expected particle and target/frame path segment |
| Path | LH2 effective_thickness | sum(proton-equivalent density * path_length) |
| Gate | random_thickness <= effective_thickness | P = min(total_weight / reference_weight, 1) |
| Vertex | Kinematics::RandomVertex in LH2 | Weight-selected step, then interpolation |
| LH2 max step | Default | 1 mm |
| Path branches | Not filled | Filled |

| Experiment | Particle |
| ---: | --- |
| 72 | K- (-321) |
| 104 | anti-proton (-2212) |

## Target/frame volumes

| Copy number | Physical volume |
| ---: | --- |
| 1000 | TargetPV (LH2) |
| 1001 | TargetKaptonPV |
| 1002 | TargetAlPV |
| 1003 | TargetMylarPV |
| 1004 | TargetGFRPPV |
| 1005 | TargetG10TopPV |
| 1006 | TargetG10BottomPV |

Air gaps are not recorded and cannot receive a vertex.

## Proton-equivalent density

The path weight counts protons, not nucleons (`ProtonEquivalentDensity` in SteppingAction.cc):

    rho_p = sum_elements n_atoms * Z * A^(alpha - 1) * (1.008 g/mol / N_A)

H counts as 1. With `kFrameNuclearAlpha = 1` this is the plain proton count, i.e. rho_p = rho * (Z/A) * 1.008.
K- n cannot make a neutral final state such as Lambda eta, so only the protons are counted.

| Material | Volumes | rho [g/cm3] | rho_p [g/cm3] |
| --- | --- | ---: | ---: |
| LH2 | 1000 | 0.071 | 0.071 |
| Kapton | 1001 | 1.42 | 0.734 |
| Mylar | 1003 | 1.39 | 0.729 |
| G10 | 1004-1006 | 1.70 | 0.882 |

Values checked from reaction_path_weight / reaction_path_length in the 735 MeV/c beam simulation.

Not modelled: the bound protons of the frame are treated as free protons at rest (no Fermi motion, Pauli blocking or final-state absorption).

## Gate

    W_total     = sum(rho_p_i * path_length_i)
    W_reference = rho_LH2 * (Target Y size + 5 mm)
    P_accept    = min(W_total / W_reference, 1)

Hadronic cross sections are not used.

## Vertex

    P(step i) = weight_i / W_total
    vertex    = start_i + f * (end_i - start_i), 0 <= f < 1

The selected copy number is stored in vtx_volume_id when TPCPadOn: 1.

## Output branches

| Branch | Meaning |
| --- | --- |
| reaction_path_volume_id | Copy number per Geant4 step |
| reaction_path_x/y/z_start | Global pre-step position [mm] |
| reaction_path_x/y/z_end | Global post-step position [mm] |
| reaction_path_length | Step length [mm] |
| reaction_path_weight | Proton-equivalent density x path length [g/cm2] |
| vtx_volume_id | Generated vertex volume copy number |

BeamEventSave controls saving of the accepted beam event. Reaction threshold and trigger behavior are documented in Reaction and Trigger Flag.

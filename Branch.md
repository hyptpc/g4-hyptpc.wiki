# TPCPadOn Output Branches

## Hit-level branches (`nhittpc`)

The following vectors have the same length as `nhittpc`. Each element corresponds to one TPC pad hit.

| Branch | Description |
| --- | --- |
| `nhittpc` | Number of TPC pad hits stored in the event |
| `ntrk` | Track index associated with each pad hit |
| `trackidtpc`, `pidtpc` | Geant4 track ID and PDG code |
| `parentidtpc`, `parentpidtpc` | Parent Geant4 track ID and PDG code |
| `xtpc`, `ytpc`, `ztpc` | Smeared hit position |
| `x0tpc`, `y0tpc`, `z0tpc` | True Geant4 hit position before smearing |
| `resx`, `resxtpc`, `resytpc`, `resztpc` | Position resolution / smearing values |
| `pxtpc`, `pytpc`, `pztpc`, `pptpc` | True momentum components and magnitude at the hit |
| `timetpc`, `betatpc` | Hit time and β |
| `edeptpc`, `dedxtpc` | Energy deposit and dE/dx |
| `slengthtpc`, `tlengthtpc` | Step length and accumulated track length |
| `padtpc`, `layertpc`, `rowtpc` | Global pad ID, layer ID, and row ID |
| `xtpc_pad`, `ytpc_pad`, `ztpc_pad` | Center position of the corresponding pad |
| `dxtpc_pad`, `dytpc_pad`, `dztpc_pad` | Difference between the true hit position and the pad center |

## Track-level branches (`ntrack`)

The following vectors have the same length as `ntrack`. Each element corresponds to one Geant4 track.

| Branch | Description |
| --- | --- |
| `ntrack` | Number of unique Geant4 TPC tracks |
| `trackid`, `trackpid`, `trackparentid` | Geant4 track ID, PDG code, and parent track ID |
| `charge_track` | Track charge (`-1` or `+1`) |
| `mom0_track` | Initial (true) momentum of the track |
| `dedx_track` | Truncated-mean dE/dx (lowest 80% of hit dE/dx values) |

## Vertex branches

| Branch | Description |
| --- | --- |
| `nvtx` | Number of vertices |
| `vtx_type`, `vtx_motherpid` | Vertex type and mother particle PDG |
| `vtx_x`, `vtx_y`, `vtx_z` | Vertex position |
| `vtx_volume_id` | Generated target/frame vertex volume copy number; available when `TPCPadOn: 1` |
| `vtx_trackid`, `vtx_trackpid` | Daughter track IDs and PDG codes connected to the vertex |
## Target-reaction path branches

Enabled by IncludeTargetFrame: 1.

| Branch | Meaning |
| --- | --- |
| reaction_path_volume_id | Copy number per Geant4 step |
| reaction_path_x/y/z_start | Global pre-step position [mm] |
| reaction_path_x/y/z_end | Global post-step position [mm] |
| reaction_path_length | Step length [mm] |
| reaction_path_weight | Density x path length [g/cm2] |

See Target Reaction.

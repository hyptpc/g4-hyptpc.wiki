## Trigger Flag

The trigger information is stored as a bit mask. Each bit corresponds to one trigger condition.

| Bit | Value | Trigger | Condition |
| --- | --- | --- | --- |
| 4 | 16  | Beam | BH2 segments 3–9 contain at least one hit above threshold. If BAC is hit, the particle must satisfy β < 1/1.115. No BAC hit is also accepted. |
| 3 | 8 | KVC | KVC has at least one hit with β > 1/1.46. |
| 2 | 4  | HTOF Multiplicity | At least two HTOF hits above threshold (excluding segments 0 and 5). |
| 1 | 2  | HTOF Forward | At least one HTOF forward hit (segments 10–30) with Edep > 3 MeV. (Current variable name: `is_proton_forward_htof`, although no proton PID is required.) |
| 0 | 1  | TPC | At least two reconstructed tracks, each passing more than five TPC layers. For reaction 7202 (Λη), the proton (2212) and pion (-211) are checked as Λ daughters. |

## Trigger Combination

| Combination | Flag |
| --- | ---: |
| Beam | 16 |
| Beam + KVC | 24 |
| Beam + TPC | 17 |
| Beam + KVC + TPC | 25 |
| Beam + KVC + HTOF Multiplicity + HTOF Forward + TPC | 31 |
# rh-consequences

Prime-counting consequences of the Riemann hypothesis, proven in Lean 4 **inside the environment of the community proof of RH** ([leanprover-community/riemann-hypothesis](https://github.com/leanprover-community/riemann-hypothesis), proof by Levent Alpöge with Claude). Every result below is derived from that repository's `riemannHypothesis : RiemannHypothesis` and uses only the standard axioms (`propext`, `Classical.choice`, `Quot.sound`); no `sorry`, no `admit`, no `native_decide`.

## Results

From `riemannHypothesis` (file `WallsMeetRHSharp_v1.0_11-27-2026.lean`, namespace `WallsMeetRHSharp`; `Li` is `TauCeti.Real.logIntegral`):

| Theorem | Statement |
|---|---|
| `logDeriv_bound_of_RH_gap` | ‖ζ′/ζ(s) + 1/(s−1)‖ ≤ (C/a)·log(\|Im s\|+2) for 1/2 + a ≤ Re s ≤ 2, one C for every gap 0 < a ≤ 1 |
| `psi_sub_le_of_RH` | for every δ > 0: \|ψ(x) − x\| ≤ C·x^(1/2+δ) |
| `psi_sub_le_sqrt_log_cube_of_RH` | \|ψ(x) − x\| ≤ C·√x·(log x)³ |
| `theta_sub_le_sqrt_log_cube_of_RH` | \|θ(x) − x\| ≤ C·√x·(log x)³ |
| `primeCounting_sub_logIntegral_le_of_RH` | for every δ > 0: \|π(x) − Li(x)\| ≤ C·x^(1/2+δ) |
| `primeCounting_sub_logIntegral_le_sqrt_log_sq_of_RH` | \|π(x) − Li(x)\| ≤ C·√x·(log x)² |

The route: a bound on ζ′/ζ to the right of the critical line, uniform in the distance to it (every zero in Tau Ceti's window has real part 1/2 by RH), then Tau Ceti's smoothed Perron contour estimate, the smoothed-to-sharp ψ comparison, and a θ-to-π transfer. Not formalized here: von Koch's exact ψ(x) − x = O(√x·(log x)²), π(x) − Li(x) = O(√x·log x), and Schoenfeld's explicit constants.

An earlier, weaker file (`WallsMeetRH_v1.0_11-27-2026.lean`) gets a power saving x^(1−δ) through Tau Ceti's Ingham transfer.

## One application: the wall count

Both files also carry an application to Turaq Rayn-McLean's wall count W(N) = 2 + #{n ≤ N passing the wall test}, proven equal to π(N) (`prime_count_walls`; the wall test reads every block 6j ± 1 by its own wall index, see [mirror-numbers](https://github.com/HaveMindHive/mirror-numbers)): `walls_meet_rh_half` (|W(N) − Li(N)| ≤ C·N^(1/2+δ)) and `walls_meet_rh_sqrt` (≤ C·√N·(log N)², N ≥ 55).

## Check it

You need a built clone of `leanprover-community/riemann-hypothesis` (tested at commit `8c828ed`, Lean v4.37.0-rc1), with the Tau Ceti modules these files import available in its `.lake`:

```
./check_v1.0_11-27-2026.sh /path/to/riemann-hypothesis
```

Each file ends with `#print axioms` lines; the expected output is `[propext, Classical.choice, Quot.sound]` for every theorem.

## Credits and licence

Riemann hypothesis: Levent Alpöge with Claude, condensed by the Lean community. Tau Ceti: the Tau Ceti contributors (two lemmas copied, see `NOTICE`). Formalization here by Turaq Rayn-McLean with Anthropic's Claude. Apache-2.0 (`LICENSE`, `NOTICE`).

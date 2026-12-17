# Disproof of Erdős Problem 62 (Large-Girth Variant, Erdős 1987): Aleph-1 chromatic graphs omitting large-girth 4-chromatic subgraphs

A complete, self-contained Lean 4 disproof of Erdős's 1987 large-girth prediction in Erdős Problem 62 (FormalConjectures/ErdosProblems/62.lean, erdos_62.variants.large_girth). The proof constructs an aleph-1-chromatic tagged arc host graph and, for every prescribed girth bound g, an explicit finite 4-chromatic graph H of girth at least g admitting no subgraph copy into the host graph via a bounded-degree empty-rectangle counting and finite thinning argument.

## Verification Details

- **Main declaration:** `Erdos62.erdos_62.variants.large_girth_false`
- **Challenge module:** `ChallengeErdos62LargeGirth.lean`
- **Solution module:** `SolutionErdos62LargeGirth.lean` (implementation in `PresencisProofs/Erdos62LargeGirth.lean`)
- **Comparator config:** `comparator.json`
- **Lean / Mathlib toolchain:** `leanprover/lean4:v4.36.0` / Mathlib `v4.36.0`
- **Axioms:** `propext`, `Classical.choice`, `Quot.sound` only (`0` `sorry`, `0` `native_decide`)
- **License:** Apache-2.0 — Scott Brown (Presencis Ltd)

## Building Locally

```bash
lake exe cache get
lake build
```

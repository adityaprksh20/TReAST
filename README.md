```
# Stress-Testing Reasoning Models on PhD-Level Physics Authoring &amp; Blind Solving

A standalone technical research analysis evaluating how frontier and mid-tier reasoning models behave when authoring and blind-solving original, hand-solvable, graduate/PhD-level theoretical physics problems.

## Scope &amp; Physics Domains
Rather than testing textbook recall or numerical brute-forcing, the problems analyzed here are designed around physical-regime crossovers, non-commuting limits, and multi-sector synthesis across:
- **Open Quantum Systems &amp; Non-Hermitian Dynamics:** Slow-time dark-space accumulation ($\mathcal{O}(1/(\gamma T)^2) \to \mathcal{O}(1/\gamma T)$), noise-destabilized non-Hermitian evolution, and Lindblad vs. effective-Hamiltonian validity breaks.
- **Condensed Matter &amp; Topological Photonics:** Quasi-adiabatic pumping, edge-mode unitarity, and non-equilibrium Fokker–Planck / Langevin turbulence ($\gamma \to 0$ vs. $t_0 \to -\infty$).
- **Nanophotonics &amp; Metamaterials:** Hyperbolic metamaterial Green's-function response, high-$k$ resonance-cone regularization, and nonlocal breakdown of local effective-medium theory.
- **Astrophysics:** Non-LTE statistical equilibrium, optical-depth crossovers, and path-dependent radiative-transfer trajectories.

## What the Report Covers
1. **Frontier Baseline &amp; Consistency Gap:** Why raw pass@1 accuracy on research-level physics plateaus near 10–35% and drops sharply under multi-attempt consistency checks.
2. **Four-Stage Adversarial Verification Ladder:** How symbolic verification (`SymPy`), blind shortcut red-teaming, fast prescreening, and sequential frontier probes filter out false difficulty before expensive evaluation.
3. **Failure Mode Taxonomy:** Why algebraic slips account for under 6% of failures while most collapses stem from modeling drift, regime-crossover blindness, endpoint shortcuts, and output-token truncation.
4. **Coordinate Frames vs. Abstract Algebras:** How explicit coordinate-frame formulations expose world-model errors that abstract operator algebras tend to conceal.
5. **Explicit Audit Ledger:** A strict separation between verified outcomes, prescreen/blind-probe failures, and mechanisms that remain unevaluated or unknown—avoiding extrapolated claims where gates were not run.

## Viewing Locally or via GitHub Pages
The report is a self-contained static HTML document with native inline charts and diagrams (no external charting script dependencies required). Open `index.html` directly in any browser or enable **Settings → Pages** to serve it from the repository root.

```

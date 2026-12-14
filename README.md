# Erdős Problem #208(i): squarefree gaps from the openai/math joint radical bound

Lean-checked proof of part (i) of Erdős Problem #208 (formal-conjectures `Erdos208.erdos_208.parts.i`) with no hypothesis, published 12 Dec 2026. The arithmetic input is OpenAI's: openai/math (commit `0a7d702`, `lean/OAI/NumberTheory/Vojta/Unbounded/LinearForms/`) proves `OAI.NumberTheory.Vojta.Unbounded.LinearForms.jointRadicalBound`. The argument from that bound to short gaps follows Granville (1998).

**Statement.** Let s₁ < s₂ < … be the squarefree numbers. For every ε > 0, s_{n+1} − s_n = O(s_n^ε). `Challenge.lean` copies it verbatim from formal-conjectures (commit `599cfdf`, `ErdosProblems/208.lean`), without its attributes. Part (ii) and the variant `log_bound` are not addressed.

**Proof** (`Solution.lean`).
1. `Erdos145.sparse_large_squares`: by the joint radical bound, at most a fixed number of u+1, …, u+W have a square factor p² with p ≥ u^δ.
2. `Erdos145.granville_short_intervals`: with a small-prime sieve, every interval (y, y + y^δ] contains a squarefree number for all large y (Granville, Theorem 3).
3. `Erdos208.erdos_208.parts.i`: the next squarefree number after s_n is at most s_n + s_n^ε.

**Axioms.** `Erdos208.erdos_208.parts.i` depends on propext, Classical.choice and Quot.sound.

**Credit.** Granville (1998) proved the gap bound under the abc conjecture; the route through squares with large prime factors is his. The joint radical bound is OpenAI's openai/math result. The Lean here connects it to the formal-conjectures statement. An earlier written proof, public before this Lean proof: peilinliu66-dev, *Subpower gaps between consecutive squarefree integers* ([number-theory-notes `d52aa97`](https://github.com/peilinliu66-dev/number-theory-notes/blob/d52aa9784c68d714f0ca12767ef20f835cdc7aac/Erdos-208-part-i.md), 12 December 2026); not used here.

**Build.** Lean v4.35.0-rc2, Mathlib `065356127b1d`: `lake exe cache get && lake build`. The 646 files under `OAI/` are the import closure of the six `OAI` modules that `Solution.lean` imports, from openai/math. `OAI/PATCHES.md` lists four changes for Mathlib renames; `OAI/SHA256SUMS` lists the files.

**License.** Apache-2.0. The files under `OAI/` are from openai/math, Apache-2.0 (`OAI/LICENSE`). The definitions in `Challenge.lean` and the `Erdos145` definitions in `Solution.lean` are adapted from formal-conjectures, Apache-2.0.

AI systems (Codex, OpenAI; Claude, Anthropic) wrote the Lean argument in a research process run by CRX. No human mathematician has yet checked it. Max Guillabert (CRX), 12 December 2026.

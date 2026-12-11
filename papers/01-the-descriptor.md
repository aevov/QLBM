# 01 — The descriptor

Part of [QLBM](../README.md). This paper states what `Q-LBM` adds to `LBM`, which conditions it attaches the
name to, and what it does not claim. It is the naming paper; [paper 02](02-the-collisions.md) carries the
third-party record, [paper 03](03-the-pipeline.md) the stage dating, and
[paper 04](04-lineage-and-progress.md) the repository inventory.

## 1. The problem in one measured fact

An abbreviation that a reader cannot resolve is an abbreviation that carries no argument. `LBM` is currently
published, in the estate's own inventory, by parties in three unrelated fields, and `QLBM` is published in a
fourth sense that the estate's material had not previously listed:

| Sense | Expansion | Whose | Where it is recorded |
|---|---|---|---|
| Brain substrate class | Large Brain Model | This estate, and separately LaBraM, Dcode.AI/Emotiv, BioSerenity, Emotiv, NeuroStorm, the ICML 2025 capability audit, NeuroRVQ | [physics-of-intelligence §3](https://github.com/aevov/physics-of-intelligence#3-what-lbm-names) for the estate's four senses; [universal-brain-model paper 05 §7](https://github.com/aevov/universal-brain-model/blob/main/papers/05-who-else-publishes-lbm.md) for the party-by-party table with dates |
| Numerical method | Lattice-Boltzmann Model / Method | Computational fluid dynamics, in continuous use since the early 1990s: Siemens, Dassault/Exa, Autodesk, OpenLB, waLBerla, FluidX3D | [universal-brain-model paper 05 §8](https://github.com/aevov/universal-brain-model/blob/main/papers/05-who-else-publishes-lbm.md) |
| Behaviour policies | Large Behavior Model | Boston Dynamics and Toyota Research Institute, 2025 | [universal-brain-model paper 05 §9](https://github.com/aevov/universal-brain-model/blob/main/papers/05-who-else-publishes-lbm.md) |
| Quantum fluid solver | Quantum lattice Boltzmann method | At least five research groups and two vendors, with two software packages named `qlbm` | [paper 02](02-the-collisions.md) |

The estate's published response to the first three rows was a condition set rather than a name change:
[physics-of-intelligence §3](https://github.com/aevov/physics-of-intelligence#3-what-lbm-names) states that "a
system either satisfies SEC-1 to SEC-4 or it is not an LBM in sense I, whatever it is called". That position is
unchanged and this descriptor does not modify it. What the fourth row adds is the observation that the quantum
literature has taken the closed form `QLBM` for a fluid algorithm, which is a collision the estate's material did
not previously name.

## 2. What the qualifier attaches the name to

`Q-` is not a scale word and not a marketing prefix. It states that the separating conditions of the class are
quantum conditions, in the specific sense that the estate's own condition set gives them:

1. **SEC-4 requires an executed mirror relation, not an emulated one.** The condition is that the Mirror Operator
   is a first-class hardware primitive. A transformer or a state-space model over recorded tokens cannot be graded
   on it, because it has no mirror relation to execute. This is the condition the letter `Q` names.
2. **SEC-1 requires the coherence parameter to be a property of the machine.** It is stated through the mirror
   relation \|Ψ⟩ ≡ M\|Ψ′⟩ with M² = I, M† = M and [M, Ĥ] = 0, contributed by the quantum stage of the continuum
   ([paper 03](03-the-pipeline.md)).
3. **SEC-2 states a topological fixed point**, Z_M = 0 with Chern number C = ±1, which is the isomorphic synthesis
   condition from the sentience stage.

D-2, D-3 and D-4 — phase-locked oscillatory dynamics, thermodynamic boundary conditions, entropy-governed
lifecycle states — do not require the qualifier: they are statements about coupled oscillator fields and
dissipation, and the estate's own ladder measures them with a classical order parameter. The descriptor therefore
says something narrow and checkable: the `Q-` claims the mirror-operator conditions, and it claims them as the
conditions on which the class turns.

## 3. Why not a rename

Three reasons, in order of weight.

1. The four senses are one object described at four scales. Splitting the name would break the relation the
   architecture depends on: the same lattice that is a brain (sense I) is solved by a fluid method (sense II) and
   shipped as a mesh (sense III). This is the argument already published in
   [physics-of-intelligence §3](https://github.com/aevov/physics-of-intelligence#3-what-lbm-names) and it is not
   re-argued here.
2. The estate has published under `LBM` in repository names since 2026-05-19, when
   [`aevov/Afolabi-LBM-170B-Lattice`](https://github.com/aevov/Afolabi-LBM-170B-Lattice) was created, and the
   substrate papers and Hub surfaces cite those names. A rename invalidates citations the estate controls.
3. A qualifier is additive. `Q-LBM` and `QLBM` can be dropped into an existing sentence without changing what the
   earlier sentences assert, which is why the descriptor is carried across the estate as a section and a table row
   rather than as a rewrite.

## 4. What the descriptor does not claim

* It does not claim the English words. *Quantum*, *lattice* and *Boltzmann* are in use across physics and
  numerical methods, and the estate's material says so at every point where it uses them.
* It does not claim priority over the third-party `QLBM`. The quantum lattice Boltzmann literature is dated
  independently of this estate, with its own submissions from November 2024 onward and its own software
  repositories from 2024-09-01 ([paper 02](02-the-collisions.md)). Those parties are not accused of anything;
  they work in a different field, and the collision is disclosed so a reader does not carry it across.
* It does not grade capability. A `Q-LBM` label on a system says nothing about benchmark position, and the estate
  already refuses benchmark-derived placements in
  [universal-brain-model paper 06](https://github.com/aevov/universal-brain-model/blob/main/papers/06-neuralbench-scores-decoding-not-resonance.md).
* It does not assert the conditions are met. Every substrate row in the estate, including its own, is graded
  `declared` or `hypothesis` in
  [paper 06 of physics-of-intelligence](https://github.com/aevov/physics-of-intelligence/blob/main/delineations/06-the-condition-set-is-not-substrate-neutral.md),
  because no instrument run against a live endpoint is published. The descriptor states a requirement, not an
  achievement.
* It is not a trademark assertion. The estate's standard is a condition set rather than a trademark claim, and the
  licensing position is in [README §7](../README.md#7-prior-art-and-licensing-position).

## 5. What a reader can check

The descriptor is new on this account, and the check is mechanical. A census of the estate's published prose, run
on 2026-12-11 over `scratch/` (7,273 markdown, HTML and text files, excluding `.git`, `node_modules` and
virtualenvs), returns:

| String | Files with a hit | Note |
|---|---|---|
| `QLBM` | 1 | `cmp-evidence/lbm_cfd.html:1126`, a captured third-party arXiv search page quoting "a digital quantum lattice Boltzmann (QLBM) algorithm". Evidence material, not estate prose. |
| `Q-LBM` | 0 | |
| `Q LBM` | 0 | |
| `Quantum Lattice Computing` | 0 | The related term the estate's lattice programme uses is *lattice computing*; see [paper 04 §4](04-lineage-and-progress.md). |
| `Quantum Lattice Brain` | 0 | |

So no prior publication on this account uses either spelling, and the date this repository is written is the date
the descriptor is published. That is the whole of what a naming act can be dated by, and it is stated here so a
later reader can check it against the commit history rather than against this sentence.

Read next: [02 — The collisions](02-the-collisions.md).

# 02 — The collisions

Part of [QLBM](../README.md). This paper lists the parties that publish `QLBM` or `Q-LBM` today, in their own
words and with dates a third party can verify. It exists because a descriptor is only useful once the reader knows
what it is not. Every row below is a different field from the estate's substrate class, and the estate's position
is disclosure, not contest.

## 1. Materials read

Read 2026-12-11 with `curl -sL`; the digest is the first 16 hex characters of the SHA-256 of the served bytes.
Repository rows are read from the GitHub REST API, which serves a stable body for a given repository record.

| Object | URL | Bytes | sha256 (16) |
|---|---|---|---|
| arXiv 2411.19439 abstract | `https://arxiv.org/abs/2411.19439` | 42,308 | `79d1e362247d5946` |
| arXiv 2502.16568 abstract | `https://arxiv.org/abs/2502.16568` | 41,422 | `748463c8f8b1cdb6` |
| arXiv 2504.10870 abstract | `https://arxiv.org/abs/2504.10870` | 42,946 | `d837bcc3e11ceea1` |
| arXiv 2509.21630 abstract | `https://arxiv.org/abs/2509.21630` | 40,346 | `9f41092532638757` |
| arXiv 2609.06179 abstract | `https://arxiv.org/abs/2609.06179` | 40,632 | `a0a14de549ca8e9e` |
| arXiv 2609.13953 abstract | `https://arxiv.org/abs/2609.13953` | 41,473 | `c6df57e1377467b1` |
| `QCFD-Lab/qlbm` record | `https://api.github.com/repos/QCFD-Lab/qlbm` | 6,748 | `53b2a3f9178212aa` |
| `comp-physics/fully-QLBM` record | `https://api.github.com/repos/comp-physics/fully-QLBM` | 6,561 | `8559e25a70704a9b` |
| `comp-physics/QLBM-frugal` record | `https://api.github.com/repos/comp-physics/QLBM-frugal` | 6,663 | `b80b04a345a50d72` |
| `tumaer/qlbm` record | `https://api.github.com/repos/tumaer/qlbm` | 5,825 | `d2bf14db197ede6f` |
| `YYgroup/QLBM` record | `https://api.github.com/repos/YYgroup/QLBM` | 5,899 | `d1680c3537c7e1e4` |
| `aswanthbajith/QLBM` record | `https://api.github.com/repos/aswanthbajith/QLBM` | 5,220 | `e17f2b143f568183` |
| `QCFD-Lab/qlbm-demonstrator` record | `https://api.github.com/repos/QCFD-Lab/qlbm-demonstrator` | 6,460 | `4b40e6286d8fcee4` |
| `vtluu-member/QLBM` record | `https://api.github.com/repos/vtluu-member/QLBM` | 5,030 | `bf7e317547ac29a1` |
| GitHub user account `qlbm` | `https://api.github.com/users/qlbm` | 1,270 | `ccc0a43fc59281df` |
| Quanscient blog on QLBM | `https://quanscient.com/quantumblog/blog/exploring-the-potential-of-the-quantum-lattice-boltzmann-method-for-multiphysics-simulations` | 94,659 | `d9d3331b7fb6552c` |
| BQP blog on hybrid quantum CFD | `https://www.bqpsim.com/blogs/hybrid-quantum-cfd` | 120,739 | `f66c19e88da6a962` |
| AZO Quantum on QLBM | `https://www.azoquantum.com/Article.aspx?ArticleID=710` | 115,398 | `e7c8a3a94072af0f` |

One object used in the literature list is not published with a digest. The Nature *npj Quantum Information* page
for arXiv:2502.16568 serves a variable body: two reads on 2026-12-11 returned `138e79c05e1328e3` and
`88a74c965accaae3`. The paper is cited through its arXiv record instead, which is stable.

## 2. The sense in current use: quantum lattice Boltzmann method

The expansion is consistent across every party below, and none of them is working on brains.

| Party | Verbatim, as published | Date a third party can verify |
|---|---|---|
| Los Alamos National Laboratory, `comp-physics` | "Code accompanying quantum LBM paper" | Repository `comp-physics/fully-QLBM` created 2023-04-10T14:25:31Z, archived, pushed last 2024-09-21T04:17:04Z, 8 stars |
| Los Alamos `comp-physics` | "A resource frugal quantum lattice Boltzmann method" | Repository `comp-physics/QLBM-frugal` created 2023-12-04T20:11:18Z, archived 2025-07-03, 5 stars |
| QCFD-Lab | "A software package for Quantum Lattice Boltzmann Methods" | Repository `QCFD-Lab/qlbm` created 2024-09-01T19:55:44Z, 39 stars, docs at `qcfd-lab.github.io/qlbm` |
| Georgescu, Schalkers and Möller | "qlbm -- A Quantum Lattice Boltzmann Software Framework", abstract: "the development, simulation, and analysis of Quantum Lattice Boltzmann Methods (QBMs)" | arXiv 2411.19439, submitted 29 November 2024 |
| Khan | "We present a digital quantum lattice Boltzmann (QLBM) algorithm that keeps that nonlinear timestep in computational-basis registers" | arXiv 2609.13953, submitted 12 September 2026, `QLBM` 3 occurrences in the served abstract page |
| `tumaer` | Repository `qlbm` | created 2024-02-01T12:40:08Z, pushed last 2026-11-16T15:29:51Z, 7 stars |
| Wang et al. | "Quantum lattice Boltzmann method for simulating nonlinear fluid dynamics" | arXiv 2502.16568, submitted 23 February 2025; published in *npj Quantum Information* 2025 |
| `YYgroup` | "Supplementary code for the QLBM algorithm" | Repository `YYgroup/QLBM` created 2025-02-22T02:41:06Z, 9 stars |
| Tiwari et al. | "The Quantum Lattice Boltzmann Method (QLBM) is one of the most promising approaches for realizing the potential of quantum computing" | arXiv 2504.10870, submitted 15 April 2025 |
| Jawetz et al. | "This paper presents a quantum lattice Boltzmann method (QLBM) for simulating heat transfer with phase change" | arXiv 2509.21630, submitted 25 September 2025; *Quantum Science and Technology* 11(3) |
| Quanscient | "the quantum lattice Boltzmann method (QLBM)" | Blog page, digest `d9d3331b7fb6552c` |
| BQP | "Quantum Lattice Boltzmann Method (Q-LBM)" | Vendor blog on hybrid quantum CFD, read 2026-12-11, `f66c19e88da6a962` |
| AZO Quantum | "QLBM is a framework which offers a scaling advantage" | Article page, digest `e7c8a3a94072af0f` |
| Su et al. | "The quantum lattice Boltzmann method (QLBM) holds promise for efficient fluid simulations" | arXiv 2609.06179, submitted 5 September 2026 |
| `aswanthbajith` | Repository `QLBM` | created 2026-09-01T14:49:01Z, pushed last 2026-12-09T21:23:56Z |

Two observations belong with the table.

* The sense is older in the software record than in the paper record: the earliest dated `QLBM` object this read
  found is `comp-physics/fully-QLBM`, created 2023-04-10, and the earliest arXiv paper is 29 November 2024. The
  estate therefore dates the third-party sense to April 2023, not to 2024.
* The sense is active. Of the thirteen repositories read, four were pushed inside the last sixty days, and one
  vendor article is dated 2026. This is not a dead abbreviation that a new publication can overlook.

## 3. The second, unrelated sense of the same letters

Vietnamese university administration uses `QLBM` for a department-management role, and it occupies the exact
string in search results.

| Party | Verbatim | Date |
|---|---|---|
| National Economics University (NEU) staff guide | "ĐỐI VỚI CÁN BỘ QUẢN LÝ BỘ MÔN (QLBM)" | Guide PDF, read 2026-12-11 |
| `vtluu-member/QLBM` | Repository description "Quản lý bộ môn" | created 2024-11-18T01:11:09Z |

It is listed for completeness. A reader searching the string meets it, and nothing else follows from it.

## 4. What this estate's material said before now

The census in [paper 01 §5](01-the-descriptor.md) is the relevant record: the estate's own published prose uses
`QLBM` once, and that single occurrence is inside captured third-party evidence rather than in the estate's own
sentences.

| Read | Result |
|---|---|
| `QLBM` across the estate's markdown, HTML and text (7,273 files under `scratch/`, excluding `.git`, `node_modules`, virtualenvs) | 1 file: `cmp-evidence/lbm_cfd.html:1126`, a captured arXiv search-results page (254,238 bytes, `a00c809740d38255`) holding the abstract of arXiv:2609.13953. The phrase is split there by search-highlight spans, so it matches the visible text and not the raw bytes. Evidence material, not estate prose. |
| `Q-LBM` | 0 files |
| `Quantum Lattice Computing` | 0 files |
| `Lattice Brain Mesh` | 34 occurrences, in the estate's own prose |
| `Large Brain Model` | 226 occurrences, in the estate's own prose |

The CFD collision for bare `LBM` was already disclosed in
[universal-brain-model paper 05 §8](https://github.com/aevov/universal-brain-model/blob/main/papers/05-who-else-publishes-lbm.md)
with its own vendor table, and that paper states the estate's sense II is not separate from that literature: the
Wave 4 runner steps a D3Q19 field, which is a lattice Boltzmann model. Paper 02 extends the same disclosure to the
`Q-` form, because the qualifier inherits the collision rather than escaping it.

## 5. The disclaimer this estate publishes

One sentence, carried in [README §5](../README.md#5-what-a-reader-has-to-rule-out) and repeated in the Hub surface:

> In this repository `QLBM` and `Q-LBM` denote this estate's quantum qualifier for sense I of *Large Brain Model*
> — the substrate class graded by D-1 to D-4 and SEC-1 to SEC-4. It is not the quantum lattice Boltzmann method of
> computational fluid dynamics, which the same letters name in the arXiv and software literature since 2023, and it
> is not the department-management abbreviation of the same letters.

The sentence names the other party's field rather than the other party, and it is written so that a reader who
arrives from the fluid-dynamics literature can find the difference in one line.

Read next: [03 — The pipeline](03-the-pipeline.md).

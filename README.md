<picture>
  <source media="(prefers-color-scheme: dark)" srcset="assets/header-dark.svg">
  <source media="(prefers-color-scheme: light)" srcset="assets/header-light.svg">
  <img alt="matthew eucaristo — ai agents, rl for games, playable things" src="assets/header-dark.svg" width="100%">
</picture>

i build **agents** that act, **rl** that plays games, and **games** people actually play.
day job: cto at [geniusgrowthai](https://geniusgrowth.ai), running the infra and ai agents behind an education platform.
rule of thumb: keep it simple, measure it, ship it.

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="assets/spotlight-dark.svg">
  <source media="(prefers-color-scheme: light)" srcset="assets/spotlight-light.svg">
  <img alt="project spotlight, one at a time: agents-core, seven engineering principles every ai coding agent reads from one file; wings of steel, odm-gear titan action in the browser; quoridor-zero, an alphazero-style quoridor ai you can play in the browser; s1, a voice-first macos agent; fotoin, a camera app that coaches you to match a reference pose; tunewell, a free instrument tuner in the browser; mouse maze mayhem, an rl mouse escaping cats in the browser; mob-run, a 3d crowd-runner; lately, a cross-platform timeline of what just happened on your machine" src="assets/spotlight-dark.svg" width="100%">
</picture>

[**agents-core**](https://github.com/Matthew-Eucaristo/agents-core) · [**wings of steel**](https://matthew-eucaristo.github.io/wings-of-steel/) · [**quoridor-zero**](https://matthew-eucaristo.github.io/quoridor-zero/) · [**s1**](https://github.com/Matthew-Eucaristo/s1) · [**fotoin**](https://matthew-eucaristo.github.io/fotoin/) · [**tunewell**](https://matthew-eucaristo.github.io/tunewell/) · [**mouse maze mayhem**](https://mouse-maze-mayhem-skripsi.web.app) · [**mob-run**](https://mob-run.pages.dev) · [**lately**](https://github.com/Matthew-Eucaristo/lately)

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="assets/shipped-dark.svg">
  <source media="(prefers-color-scheme: light)" srcset="assets/shipped-light.svg">
  <img alt="latest releases of my public repos, newest first, refreshed weekly from the github api" src="assets/shipped-dark.svg" width="100%">
</picture>

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="assets/graph-dark.svg">
  <source media="(prefers-color-scheme: light)" srcset="assets/graph-light.svg">
  <img alt="graph of public projects: agents-core and s1 are ai agents; quoridor-zero, rl-2048 and solitaire-rl are rl, beside the games wings of steel, mob-run and flip10; fotoin, plain gallery and tunewell run on the device; s1 is for macos; decruft and lately run on macos, linux and windows; thirty-three math proof repos are one dot" src="assets/graph-dark.svg" width="100%">
</picture>

<sub>drawn by <a href="graph/build.py"><code>graph/build.py</code></a> on every change and once a week. it only draws repos the github api reports as public. <a href="https://matthew-eucaristo.github.io/Matthew-Eucaristo/">interactive version →</a></sub>

### `$ ls ~/math-proofs`

38 open problems from recent arxiv papers in graph theory and combinatorics, each settled with a latex proof and an independent verifier or a lean 4 formalization. one is fully kernel-checked: [**bruhat-intervals-polytopal-lean4**](https://github.com/Matthew-Eucaristo/bruhat-intervals-polytopal-lean4) formalizes in lean 4, with `0 sorry`, that every lattice bruhat interval is the face lattice of a convex polytope.

<details>
<summary>all 38 results</summary>
<br>

| repo | problem settled | source |
| :-- | :-- | :-- |
| [**kneser-graph-tameness-classification**](https://github.com/Matthew-Eucaristo/kneser-graph-tameness-classification) | complete classification of tame and strongly tame kneser graphs `K(n, k)` for `2k+1 ≤ n ≤ 3k−2` (`n = 2k+1` or `n = 2k+2` with `k ≢ 3 mod 4`) plus exact closed-form lin–lu–yau curvature of all odd graphs `O_{k+1}` (question `q:kneser`) | [arxiv:2612.06772](https://arxiv.org/abs/2612.06772) |
| [**k4-six-goods-efx-menu-number**](https://github.com/Matthew-Eucaristo/k4-six-goods-efx-menu-number) | analytic proof via 6 explicit positive-borda profiles that no two picking words guarantee an efx allocation on `K_4` with `6` goods, establishing `μ_{K_4}(6) = 3` (problem 4) | [arxiv:2612.02800](https://arxiv.org/abs/2612.02800) |
| [**weighted-spinal-tree-fiedler-extrema**](https://github.com/Matthew-Eucaristo/weighted-spinal-tree-fiedler-extrema) | negative resolution for weighted spinal trees via caterpillars `S(k, k, 1, 1)` with extrema distance `2` vs diameter `2k → ∞`, plus sharp threshold `w_* = (3 − √5)/2` on `S(2, 2, 1)` (question `q:weights`) | [arxiv:2612.02764](https://arxiv.org/abs/2612.02764) |
| [**subtraction-game-minimum-set-disproof**](https://github.com/Matthew-Eucaristo/subtraction-game-minimum-set-disproof) | disproof of conjecture 1 and its three conditional corollaries via `W = 5N_0 + {0, 1}` and infinite family `W_k = (3k+2)N_0 + {0, …, k}`, plus exact essential-moves criterion `min S(W) = E(W) ⇔ P(E(W)) = W` | [arxiv:2612.03786](https://arxiv.org/abs/2612.03786) |
| [**threshold-distance-two-level-inertia**](https://github.com/Matthew-Eucaristo/threshold-distance-two-level-inertia) | analytic proof of the exact `15` minimal signatures for two-level threshold graphs with `i_+(D) ≥ 2` via alexander duality (`11` maximal avoiding boxes, `6` up to reversal) and psd monotonicity of the `4×4` reduced pencil `T(0)` (conjecture 5.2) | [arxiv:2612.02794](https://arxiv.org/abs/2612.02794) |
| [**permutohedron-nmp-failure-thresholds**](https://github.com/Matthew-Eucaristo/permutohedron-nmp-failure-thresholds) | analytic normalized matching property failure thresholds `N_0(j) = ⌈j ln(4j) / (j ln(1+1/j) − ln 2)⌉` for every fixed `j ≥ 2` on the permutohedron face lattice, plus exact thresholds for `j = 2` (`n ≥ 12`), `j = 3` (`n ≥ 20`), and `j = 4` (`n ≥ 28`) (open question 2) | [arxiv:2611.34537](https://arxiv.org/abs/2611.34537) |
| [**biconnected-rooted-connected-subgraphs**](https://github.com/Matthew-Eucaristo/biconnected-rooted-connected-subgraphs) | full analytic proof of `N(B)_S ≥ 1 + μ_ℓ(k − ℓ)` for rooted connected induced subgraphs in every `2`-connected graph `B` via the all-separating set lemma and ear-decomposition induction (conjecture 8.1) | [arxiv:2612.00029](https://arxiv.org/abs/2612.00029) |
| [**bifix-free-shift-invariant-cycles**](https://github.com/Matthew-Eucaristo/bifix-free-shift-invariant-cycles) | analytic proof that every bifix-free binary string `a` of length `m` yields a shift-invariant map `f_a = id + *a` over `F_2` with the same cycle structure as `χ^{(m)}` whenever `m ∤ n` (bifix-free conjecture) | [arxiv:2611.41513](https://arxiv.org/abs/2611.41513) |
| [**dow-pattern-recurrence-index-two**](https://github.com/Matthew-Eucaristo/dow-pattern-recurrence-index-two) | exact cubic formula `a_{n,2} = (7/3)n^3 − 6n^2 − (7/3)n + 10` for double occurrence words of pattern-recurrence index `2` via inclusion-exclusion `N_1(n) − N_2(n)` (conjecture 1) | [arxiv:2612.00880](https://arxiv.org/abs/2612.00880) |
| [**line-graph-randic-two-ninths-bound**](https://github.com/Matthew-Eucaristo/line-graph-randic-two-ninths-bound) | simple connected bipartite counterexample family `F(k, s, 3k)` disproving `R(L(F)) > |E(F)|/4` (`k ≥ 585`) and cascade family `F_{L,M}` improving the claw-free randić infimum upper bound to `2/9 < √3 − 3/2` (problem 1) | [arxiv:2612.04870](https://arxiv.org/abs/2612.04870) |
| [**inherent-two-rooted-leaf-deletion-disproof**](https://github.com/Matthew-Eucaristo/inherent-two-rooted-leaf-deletion-disproof) | infinite windmill counterexample family `W_4(K_{m+1})` disproving the leaf-root edge deletion conjecture for `(P_{2m+2}, v_0, v_{m+1})` (`m ≥ 2`, smallest `9`-vertex friendship graph `F_4`, section 5 conjecture 2) | [arxiv:2611.06636](https://arxiv.org/abs/2611.06636) |
| [**constant-sum-gap-partitions-union**](https://github.com/Matthew-Eucaristo/constant-sum-gap-partitions-union) | exact bivariate generating function for constant-sum gap partitions, exact union over all `C`, and relaxed-center generating function for odd `C` | [arxiv:2611.06417](https://arxiv.org/abs/2611.06417) |
| [**almost-symmetric-symmetrization-image**](https://github.com/Matthew-Eucaristo/almost-symmetric-symmetrization-image) | non-surjectivity of the symmetrization map `Φ` (`1 ∉ Φ(S)` always), full classification when `2 ∈ Φ(S)` (`Φ(S) = ⟨2, F'+2⟩`), and exact fibers for `F' = 1, 3` and odd `F' ≥ 5` | [arxiv:2611.14268](https://arxiv.org/abs/2611.14268) |
| [**pyranim-isomorphism-collision-limit**](https://github.com/Matthew-Eucaristo/pyranim-isomorphism-collision-limit) | asymptotic bounds proving `lim_{n→∞} Pr(X ≃ Y)^{1/n} = 1` for random pyranim positions via primitive dyck component class-size estimates | [arxiv:2611.16153](https://arxiv.org/abs/2611.16153) |
| [**esi-set-interval-graphs-poly**](https://github.com/Matthew-Eucaristo/esi-set-interval-graphs-poly) | exact `O(n^4)`-time, `O(n^3)`-space dynamic programming algorithm for maximum externally supported independent set on arbitrary interval graphs | [arxiv:2611.28073](https://arxiv.org/abs/2611.28073) |
| [**oriented-weak-coloring-gap**](https://github.com/Matthew-Eucaristo/oriented-weak-coloring-gap) | counterexample `P_4` at `k = 2` and unbounded gap `wcol_{2^m-1}(P_{2^m}) = m+1` vs `wcol^+ = 1`, plus full positive resolution at `k = 1` via balanced `d`-core orientations (problems 1 & 2) | [arxiv:2611.33681](https://arxiv.org/abs/2611.33681) |
| [**chromatic-real-logconcavity-classes**](https://github.com/Matthew-Eucaristo/chromatic-real-logconcavity-classes) | exact cycle dichotomy for real log-concavity of chromatic polynomials (`C_4` holds for all `x ≥ 2`, all even cycles `C_{2m}` with `m ≥ 3` fail at `x = 7/3`) and sign-parity obstructions (problem 1) | [arxiv:2611.32465](https://arxiv.org/abs/2611.32465) |
| [**connected-cayley-density-abelian**](https://github.com/Matthew-Eucaristo/connected-cayley-density-abelian) | closed formula for connected cayley intersection density of `(C_{p^u} × C_{p^v}) × C_{q^a}` via inverse-orbit decomposition (section 7 open problem) | [arxiv:2611.26732](https://arxiv.org/abs/2611.26732) |
| [**one-joined-path-trees-classification**](https://github.com/Matthew-Eucaristo/one-joined-path-trees-classification) | complete structural classification of all trees formed by `1`-joining labeled paths and unique smallest forbidden subcubic tree `Y_{10}` (future work) | [arxiv:2611.34794](https://arxiv.org/abs/2611.34794) |
| [**ornamentation-lattice-min-chains**](https://github.com/Matthew-Eucaristo/ornamentation-lattice-min-chains) | analytic resolution of the minimum number of maximum-length chains in ornamentation lattices of rooted trees via planted-tree growth lemma (question 3) | [arxiv:2611.39188](https://arxiv.org/abs/2611.39188) |
| [**unicyclic-sqrt-spectral-radius-degrees**](https://github.com/Matthew-Eucaristo/unicyclic-sqrt-spectral-radius-degrees) | sharp universal unicyclic bound `ρ(G) < 2√(r−1)` tightening `r` to `⌊k/4⌋+2 ≤ r ≤ k−1`, explicit realizations for all `⌈(k+1)/2⌉ ≤ r ≤ k−1` and complete classification for `k ∈ {5,6,7,8}` (problem 2) | [arxiv:2611.28588](https://arxiv.org/abs/2611.28588) |
| [**degree-forcing-abelian-cayley-hosts**](https://github.com/Matthew-Eucaristo/degree-forcing-abelian-cayley-hosts) | `K_{d+1}−e` vertex-transitivity obstruction for all `d ≥ 3`, unbounded gap `d − Δ(F) → ∞` via `k`-regular `C_4`-free graphs, and strong degree-forcing families `K_1+(K_d−M)` and `K_1+comp(P_d)` for all `d ≥ 4` (problem 3) | [arxiv:2611.38617](https://arxiv.org/abs/2611.38617) |
| [**universal-efx-draft-classification**](https://github.com/Matthew-Eucaristo/universal-efx-draft-classification) | complete classification of all universal efx picking words of lengths `2n` (`n!·2^{n−1}` words) and `2n−1` (`n!` words) on `K_n` for all `n ≥ 3` (conjecture 1 / problem 2) | [arxiv:2611.41596](https://arxiv.org/abs/2611.41596) |
| [**good-vertex-edge-ideal-regularity**](https://github.com/Matthew-Eucaristo/good-vertex-edge-ideal-regularity) | exact bad-vertex reduction `reg(I(G)) = max(2, reg(I(G[B])))` with full connected spectrum `{2, …, ⌊t/2⌋+1}` for `t ≥ 4`, and `0`-bad-vertex ideals `I_d` with `reg(I_d) = d+1 > d` for every degree `d ≥ 3` (question 3) | [arxiv:2611.40114](https://arxiv.org/abs/2611.40114) |
| [**double-star-abelian-cayley-hosts**](https://github.com/Matthew-Eucaristo/double-star-abelian-cayley-hosts) | 5-line proof of `L_*(a,b) = η(D_{a,b}) = U(a,b)` for all `a,b ≥ 1`, `O(√(a+b))` evaluation algorithm, and unbounded envelope gap `f(a,b) − η(D_{a,b}) → ∞` (problem 1) | [arxiv:2611.38607](https://arxiv.org/abs/2611.38607) |
| [**perfect-code-edge-repair-bounds**](https://github.com/Matthew-Eucaristo/perfect-code-edge-repair-bounds) | universal repair bound `r(Γ, C; e) ≤ ⌈(2n−1)/3⌉` giving exact `M(n) = ⌈(2n−1)/3⌉` for all `n ≥ 2` + equality tree rigidity (problem 1), linear unbounded spread `σ_R(Γ_t) = 2t` with `R_min = 2` (problem 2), and non-repairable `d`-regular graphs for all `d ≥ 3` (problem 4) | [arxiv:2611.41121](https://arxiv.org/abs/2611.41121) |
| [**reversible-threshold-conversion-bounds**](https://github.com/Matthew-Eucaristo/reversible-threshold-conversion-bounds) | universal lyapunov lower bound `∑_{v ∈ S} min(f(v), deg(v)+1) ≥ n` for all graphs (`r_f(G) ≥ max(⌈n/2⌉, |f^{-1}(1)|)` for `f ∈ {1,2}`), exact `r_f(T) = n` tree characterization + `O(n)` 5-state tree dp, and star obstruction `min r_f(S_n) = n − 2` (section 6 open question) | [arxiv:2611.37577](https://arxiv.org/abs/2611.37577) |
| [**alon-tarsi-ohba-extremal-and-multigraph-gap**](https://github.com/Matthew-Eucaristo/alon-tarsi-ohba-extremal-and-multigraph-gap) | exact extremal function `F(n) = f(K_{⌈n/2⌉, ⌊n/2⌋})` with full classification of all extremal graphs for `n ≥ 5` (question 9.3), and disproof of bounded multigraph gap via `t·K_{2,3}` and `(t·K_{2,3}) ∨ K_{χ-2}` (question 9.2) | [arxiv:2611.37757](https://arxiv.org/abs/2611.37757) |
| [**bruhat-intervals-polytopal-lean4**](https://github.com/Matthew-Eucaristo/bruhat-intervals-polytopal-lean4) | complete kernel-verified lean 4 formalization of theorem 1.1: every lattice bruhat interval in a coxeter system is isomorphic to the face lattice of a convex polytope (`0 sorry`, standard axioms) | [arxiv:2610.17798](https://arxiv.org/abs/2610.17798) |
| [**unipolar-cover-complexity**](https://github.com/Matthew-Eucaristo/unipolar-cover-complexity) | np-completeness of `c_UNIP(G) ≤ 2` and bipartite `c_UNIP`, improved `χ` bounds (`2ω` at `t = 2`, `⌈t/2⌉ω + t(ω − 1)`), and sharp asymptotic lower bound `w·2^{t-1} − w/2 + 1` for `g(w, t)` (questions 2 & 3) | [arxiv:2611.35722](https://arxiv.org/abs/2611.35722) |
| [**carousel-tournament-cyclic-hamilton**](https://github.com/Matthew-Eucaristo/carousel-tournament-cyclic-hamilton) | prime-power obstruction (`T_{p^k}` has no cyclic hamilton decomposition for `k ≥ 2`) and complete odd semiprime classification (`T_{pq}` has one iff `p < q` and `pq ∉ {15, 21}`) | [arxiv:2610.07102](https://arxiv.org/abs/2610.07102) |
| [**distance-hereditary-odd-chromatic**](https://github.com/Matthew-Eucaristo/distance-hereditary-odd-chromatic) | exact sharp bound `χ_o(G) ≤ 3ω(G)` for all distance-hereditary graphs (attained on `7ω`-vertex family `D_ω`, `ω ≥ 2`, and `χ_o = 6` on bipartite) | [arxiv:2611.29332](https://arxiv.org/abs/2611.29332) |
| [**non-overlapping-unidomination-thresholds**](https://github.com/Matthew-Eucaristo/non-overlapping-unidomination-thresholds) | sharp np-completeness thresholds for non-overlapping uni-domination (`c > 1` on connected graphs, `c > 2` on connected split graphs, sharp `2√n − 1` split lower bound) | [arxiv:2611.21210](https://arxiv.org/abs/2611.21210) |
| [**av-3421-4312-cycle-type**](https://github.com/Matthew-Eucaristo/av-3421-4312-cycle-type) | cycle type, cycle count and reflection length are inversion-graph invariants on `Av(3421, 4312)` (conjectures 8.3 & 8.5) | [arxiv:2611.33575](https://arxiv.org/abs/2611.33575) |
| [**directed-weak-coloring-numbers**](https://github.com/Matthew-Eucaristo/directed-weak-coloring-numbers) | disproof of the weak coloring-number bounds in problems 3.5 & 3.6 and full `k = 1` resolution | [arxiv:2611.33681](https://arxiv.org/abs/2611.33681) |
| [**bipartite-even-q-kernels**](https://github.com/Matthew-Eucaristo/bipartite-even-q-kernels) | linear-excess counterexample family for even `q`-kernels in strongly connected bipartite digraphs (spiro's question 7.7 parity dichotomy) | [arxiv:2608.00825](https://arxiv.org/abs/2608.00825) |
| [**flow-reconfiguration-zk-to-k**](https://github.com/Matthew-Eucaristo/flow-reconfiguration-zk-to-k) | modular-to-integer flow reconfiguration equivalence for `k ≤ 5` (problem 2.6) and sharpness of single-step lifting at `k ≥ 6` | [arxiv:2512.17342](https://arxiv.org/abs/2512.17342) |
| [**strong-2kernel-split-digraphs**](https://github.com/Matthew-Eucaristo/strong-2kernel-split-digraphs) | counterexample family to the `|V|/2` strong `2`-kernel bound on source-free split digraphs (`43`-vertex minimum in family) | [arxiv:2409.05039](https://arxiv.org/abs/2409.05039) |

</details>

<details>
<summary><code>$ ls -l ~/projects</code> — every project, with its stack</summary>
<br>

| project | what it is | built with |
| :-- | :-- | :-- |
| [**agents-core**](https://github.com/Matthew-Eucaristo/agents-core) | seven engineering principles every ai coding agent reads from one file, with your own layer on top. one installer links claude code, codex, gemini cli, opencode and more; measured with a benchmark of trap tasks. [intro video →](https://matthew-eucaristo.github.io/Matthew-Eucaristo/agents-core-intro.mp4) | markdown · posix sh · python |
| [**wings of steel**](https://github.com/Matthew-Eucaristo/wings-of-steel) | odm-gear titan action: swing on dual cables, lead a three-person ai squadron and garrison cannons, and cover the engineers sealing the south gate against five titan types that telegraph every swipe, slam and thrown boulder. hitstop that freezes the simulation, never the frame. first person, gamepad, procedural audio. [play →](https://matthew-eucaristo.github.io/wings-of-steel/) | three.js · vite · web audio |
| [**quoridor-zero**](https://github.com/Matthew-Eucaristo/quoridor-zero) | alphazero-style quoridor, trained from scratch in 90 minutes on one laptop: c engine and exact solver, batched mcts, mlx network. graded against perfect play on solved boards and benchmarked on 9×9 against greedy and alpha-beta bots. the network and search run in your browser via webassembly. [play →](https://matthew-eucaristo.github.io/quoridor-zero/) | c · webassembly · mlx · mcts |
| [**s1**](https://github.com/Matthew-Eucaristo/s1) | voice-first macos agent. a fast local *system 1* acts; an llm *system 2* is asked only when unsure. every step gated and logged. [site →](https://s1-mac.pages.dev) `brew install --cask matthew-eucaristo/tap/s1` | swift 6 · ax api · screencapturekit |
| [**fotoin**](https://github.com/Matthew-Eucaristo/fotoin) | photograph someone exactly like a reference pose (pinterest, ig, or an example shot): a ghost overlay and pose skeleton over the live camera, a match meter, one hint at a time, auto-capture. bodies, faces and groups; on-device, free, no ads. [site →](https://matthew-eucaristo.github.io/fotoin/) | expo · react native · visioncamera · mediapipe · apple vision |
| [**tunewell**](https://github.com/Matthew-Eucaristo/tunewell) | a free instrument tuner in the browser: guitar and its alternate tunings, bass, violin, viola, cello, folk strings and piano. it fits each note's stretched overtones to read the true fundamental; on its synthetic benchmark the popular open-source js detectors read guitar, bass and piano 5–12 cents sharp and it reads within 0.1. no ads, no install, audio stays on the device. [tune →](https://matthew-eucaristo.github.io/tunewell/) | javascript · web audio · mpm + partial fit |
| [**mouse maze mayhem**](https://mouse-maze-mayhem-skripsi.web.app) | my thesis, playable. four cats vs. one rl mouse in 3d mazes — a solver-distilled policy running in your browser via onnx. | pytorch · onnx · react three fiber |
| [**mob-run**](https://github.com/Matthew-Eucaristo/mob-run) | the game from those fake mobile ads, for real: a 3d crowd-runner where you pick multiplier gates and outgun mobs, walls and bosses across 5 zones. [play →](https://mob-run.pages.dev) | three.js |
| [**rl-2048**](https://github.com/Matthew-Eucaristo/rl-2048) | a 2048 agent that learns by self-play on one laptop in 20 minutes: an n-tuple network, no gpu, no human games. with a 3-move lookahead it reaches 16384 in 68% of games. | go · td learning |
| [**solitaire-rl**](https://github.com/Matthew-Eucaristo/solitaire-rl) | masked dqn and maskableppo learning klondike, judged on a fixed 1000-deal benchmark. honest result: the heuristic still wins. | python · sb3 · gymnasium |
| [**flip10**](https://github.com/Matthew-Eucaristo/Flip10) | shut the box, polished: hand-drawn svg tiles, procedural audio, fully offline. [play →](https://flip10.pages.dev) | next.js · typescript |
| [**plain gallery**](https://github.com/Matthew-Eucaristo/plain-gallery) | a photo gallery for android that just works: no ads, no backup nagging, no internet permission. faces and text in photos are recognised on the phone, so search finds people and receipts. [apk →](https://github.com/Matthew-Eucaristo/plain-gallery/releases) | kotlin · jetpack compose · litert |
| [**decruft**](https://github.com/Matthew-Eucaristo/decruft) | a better "storage" screen for programmers, in one cross-platform binary (macos, linux, windows): one unified scan of go, js/ts, python & ml, rust, flutter, android/jvm, xcode, docker, git worktrees, local llms, ides and os package caches — with live-process protection, project-graph used-vs-unused intelligence, and a measured receipt. `brew install matthew-eucaristo/tap/decruft` | go · bubble tea |
| [**lately**](https://github.com/Matthew-Eucaristo/lately) | what just happened on my machine? a cross-platform (macos, linux, windows) classified timeline from os logs, crash reports, boot records and persistence items, with a card per event and `lately status`. no root, no daemon, no ai. `brew install matthew-eucaristo/tap/lately` | go · bubble tea |
| [**spoor.nvim**](https://github.com/Matthew-Eucaristo/spoor.nvim) | follow the trail through a codebase in neovim: a call bow-tie on `K`, trace mode with notes, and what your agent changed. lsp first, tree-sitter where there is none. | lua · neovim |
| [**blockies**](https://github.com/Matthew-Eucaristo/blockies) | organic living blocks: a whiteboard where every drawing is alive, with few enough pieces that humans and ai agents both draw valid boards. v0.1 engine; the web runtime is next. | rust · wasm |
| [**crypto-cycle-signals**](https://github.com/Matthew-Eucaristo/crypto-cycle-signals) | futures indicator anchored to btc's 4-year cycle; every parameter earned by backtest on 68 perps × 6 years. | pine script v6 |

</details>

<details>
<summary><code>$ ls ~/archive</code> — game jam + university game lab</summary>
<br>

| build | stack |
| :-- | :-- |
| [poppp: rocket balloon](https://github.com/Matthew-Eucaristo/GMTKGameJam2024) · [play](https://mammamiaaaaa.itch.io/pop-rocket-balloon) | unreal engine · gmtk game jam 2024 |
| [focus tower defense](https://github.com/Matthew-Eucaristo/FOCUS-Game) · [play](https://syntax-gamedev.itch.io/focus-td) | unreal engine 5 |
| [sliding puzzle](https://github.com/Matthew-Eucaristo/Sliding-Puzzle-UnrealEngine) | unreal engine 5 |
| [shoot the ghost ar](https://github.com/Matthew-Eucaristo/Shoot-The-Ghost-AR-KelasARVR) · [play](https://syntax-gamedev.itch.io/shoot-the-ghost-ar) | unreal engine · ar |
| [computer graphics final](https://github.com/Matthew-Eucaristo/GrafKom-Final-Project) · [vr sim](https://syntax-gamedev.itch.io/compgraphsimvr) | java · lwjgl / opengl |
| [solar system](https://github.com/Matthew-Eucaristo/SolarSystemProject-Grafkom) | java · lwjgl |
| [guess the path](https://github.com/Matthew-Eucaristo/Guess-the-Path) | java · graphs |

</details>

### `$ ping matthew`

[linkedin](https://www.linkedin.com/in/matthew-eucaristo-265127184/) · [x](https://x.com/0xZexy) · [itch.io](https://syntax-gamedev.itch.io/)

<sub>pytorch · stable-baselines3 · onnx · swift · typescript · react · three.js · go · bubble tea · lua · unreal engine · docker · cloudflare</sub>

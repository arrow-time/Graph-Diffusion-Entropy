# Graph Diffusion Entropy

Graph Diffusion Entropy on a Fixed-Topology Graph Driven by Energy Gradient Rule

This analytical entropy definition was proposed by Zou (2025).

Zou, Z. K. (2025). Non-Statistical Analytic Entropy-Multiplicative Entropy Formula Answers Planck’s Question. Preprints. https://doi.org/10.20944/preprints202506.2536.v2

Zou, Z. K. (2025). The Thermodynamic Arrow of Time in a Double-Layer Topology-Invariant Chiral Space with Geometric (GR) and Gauge (QFT) Degrees of Freedom :Time-Entropy Mapping; Mass-Gravity Duality; Metric-Frequency Mirroring. Preprints. https://doi.org/10.20944/preprints202505.0270.v12

Preamble：

We consider a graph G = (V, E) with a fixed, immutable topology — the set of vertices V and the set of edges E never change throughout the entire evolution. No vertices are added or removed. No edges are created or broken. The adjacency relations are permanent.

All dynamics consist solely of energy redistributions across this invariant graph structure.

1. System Definition
Let:

N = |V| = fixed number of nodes

Each node i carries a positive integer energy value:

mᵢ ∈ ℕ⁺ (in units of a basic quantum)

Total energy is conserved:

E_total = Σᵢ mᵢ = constant

2. Multiplicative Entropy (Graph Diffusion Entropy)
At any given configuration {mᵢ}, the entropy is defined as:

S = ∏ᵢ mᵢ = m₁ · m₂ · … · m_N

This quantity is:

Computable exactly at each step

Determined solely by the current energy distribution

Independent of any statistical assumptions

3. Energy Transfer Rule (Gradient-Driven)
Energy flows only along existing edges.
For an edge (i, j) ∈ E, a transfer occurs if and only if:

mᵢ > mⱼ + 1

The transfer is one quantum unit:

mᵢ → mᵢ − 1
mⱼ → mⱼ + 1

Among all available edges, the system preferentially selects the one with the steepest gradient:

maximize (mᵢ − mⱼ)

4. Exact Entropy Increase per Transfer
Let a transfer occur from node a to node b, with:

mₐ = a , m_b = b , and a > b + 1

After transfer:

mₐ = a − 1 , m_b = b + 1

Entropy ratio:

S_after / S_before = (a − 1)(b + 1) / (a · b)

Expanding:

S_after / S_before = 1 + (a − b − 1) / (a · b)

Since a − b − 1 > 0, we have:

S_after / S_before > 1

Thus:

ΔS = S_after − S_before > 0

Every valid transfer strictly increases entropy.

5. Step-by-Step Evolution
Let S(t) denote the entropy at discrete time step t:

S(t) = ∏ᵢ mᵢ(t)

After one allowed transfer:

S(t+1) = ∏ᵢ mᵢ(t+1)

The entropy increase at each step is:

ΔS(t) = S(t+1) − S(t) > 0

Because the graph topology is fixed, the set of possible transfers at each step is determined entirely by the current energy configuration and the invariant edge set E.

6. Maximum Entropy State (Thermal Equilibrium)
Evolution continues until no further transfer is possible.
This occurs when for every edge (i, j) ∈ E:

| mᵢ − mⱼ | ≤ 1

At this point, the entropy reaches its maximum:

S_max = (E_total / N)ᴺ (when all mᵢ are equal or differ by at most 1)

This is the unique terminal state for the given fixed graph topology and total energy.

7. Action (Number of Transfer Steps)
The action A of a diffusion trajectory is defined as:

A = total number of energy-transfer steps from initial state to terminal state

For a fixed initial configuration and fixed graph topology, different paths may lead to different terminal configurations. The least-action principle selects the path that reaches a maximum-entropy state with the minimum number of transfers.

8. Applicability Conditions (from §3.11)
This entropy formulation applies to any graph system satisfying:

Fixed vertex set — N is constant.

Fixed edge set — adjacency relations never change.

Quantifiable node values — each node carries a numerical value mᵢ.

Global sum conservation — Σᵢ mᵢ is invariant.

Gradient-driven flow — values transfer only from higher-valued to lower-valued neighbors.

Integrality (optional) — all mᵢ are positive integers, ensuring S ∈ ℕ.

9. Unified Statement
For a topologically fixed graph G = (V, E), with conserved total energy and gradient-driven discrete transfers, the multiplicative entropy:

S = ∏_{v ∈ V} m_v

provides a deterministic, step-resolved, monotonically increasing measure of diffusion progress.
At each step, the entropy increase is exactly computable from the local energy transfer, and the process terminates at the unique uniform-energy configuration determined by the graph structure.

10. Summary in One Line
On a fixed graph, energy flows down gradients, and the product of all node energies increases strictly at every transfer until uniformity is reached.

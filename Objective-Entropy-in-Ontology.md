# Objective Entropy in Ontology
> Alternative name: Multiplicative entropy / Non‑statistical entropy
Entry category: Science‑Physics‑Thermodynamics｜Abstract diagram: Schematic comparison between traditional statistical entropy vs Objective Entropy in Ontology

## Abstract 
This paper introduces the formulation of multiplicative entropy proposed by Zou (2025) from the perspective of objective ontological entropy[1].

Traditional Boltzmann‑Gibbs statistical entropy bears an epistemological background: entropy depends on artificial coarse‑graining and the selection of macrostates, and entropy increase is merely a statistically probabilistic conclusion rather than an inevitable outcome of underlying dynamics. Based on the discrete Space‑Elementary‑Quantum (SEQ) network model, this paper introduces objective ontological entropy, defined as the product of node energies. It constructs an underlying thermodynamic picture free from observer‑dependence and coarse‑graining assumptions, featuring strictly monotonic entropy increase constrained by energy conservation. In this model, the Planck time serves as the minimal update cycle, and energy transfer constitutes fundamental events. Time itself is defined as the count of irreversible energy‑redistribution events within the network. By comparing entropy‑production growth rates (instead of absolute entropy values), the logarithmic entropy‑production rate of this ontological entropy approximates the Clausius entropy‑production rate of heat conduction under small‑gradient energy‑(temperature) distributions. It offers a new alternative perspective bridging underlying discrete dynamics and macroscopic thermodynamics.

Keywords: ontological entropy; objective entropy; SEQ; Space Elementary Quantum; entropy‑production rate; non‑statistical thermodynamics; ontological thermodynamics; irreversible processes

## Basic Information Table

| Item | Content |
|---|---|
| English name | Objective Entropy in Ontology |
| Aliases | Multiplicative entropy, Non‑statistical entropy |
| Alternative name | Multiplicative entropy |
| Proposer | Zou Zhikai |
| Year proposed | 2025 |
| Disciplines | Theoretical Physics, Thermodynamics |
| Core formula | S=∏ᵢmᵢ, constraint ∑ᵢmᵢ=E (total energy conservation) |
| Core mechanism | Gradient‑driven energy transfer; entropy upper bound constrained by arithmetic‑geometric mean inequality |

## 1. Background
In traditional statistical mechanics, Boltzmann entropy S=k_B⋅lnΩ and Gibbs entropy are built upon probability, ensembles and coarse‑graining operations. Numerical values of statistical entropy are affected by the coarse‑graining scale chosen by observers and carry epistemological features. While statistical entropy can identify the uniform distribution as the maximum‑entropy state, it cannot finely characterize every energy‑transport path or gradient magnitude, nor can it provide a rigorous mathematical derivation relation directly between the first law and the second law of thermodynamics.

Real‑world physical processes in nature such as heat conduction, diffusion and electric‑current flow are all driven by energy gradients. In 2025, Zou Zhikai put forward the Objective‑Entropy‑in‑Ontology framework driven by energy gradients. Its goal is to construct an ontological mathematical representation of entropy free of probability and ensemble assumptions, unifying the two major laws of thermodynamics within a system of conservation constraints plus gradient dynamics.

## 2. Mathematical Definition and Dynamical Rules
System setup: A closed discrete‑node system with N nodes. Each node carries quantized energy mᵢ. Total energy is strictly conserved: E=∑ᵢmᵢ.

Definition of Objective Entropy in Ontology:

S=∏ᵢ₌₁ⁿmᵢ

mᵢ denotes the energy of the i‑th node (in units of Planck constant h). Entropy is the product of energies over all nodes, determined purely by the system’s own energy distribution and independent of observer choices.

Gradient‑driven transfer rule: Energy can only transfer from high‑energy nodes to low‑energy nodes. Transfer condition: mᵢ>mⱼ+1. Transfer operation: mᵢ → mᵢ−1, mⱼ → mⱼ+1; only one energy quantum is transferred per operation.

Derivation of entropy change: Entropy ratio before and after transfer:

S'/S = (a−1)(b+1)/(a⋅b) = 1+(a−b−1)/(a⋅b)

When the transfer condition a>b+1 holds, S'>S is guaranteed. Every valid energy transfer strictly increases entropy monotonically. Larger gradient differences produce larger entropy increments. The maximum‑entropy path is equivalent to the evolution path following maximum gradients.

## 3. Core Features
1. Non‑statistical, no probability assumptions: No ensemble, ergodicity or equal‑a‑priori‑probability assumptions are required. Entropy increase is an inevitable dynamical outcome driven by energy gradients rather than a statistical tendency that "probably happens". It establishes the strict monotonic entropy increase of the second law of thermodynamics.

2. Ontological property: Entropy is fully determined by the internal energy distribution of the system, independent of coarse‑graining partitions. It does not reflect observer information deficiency and describes the physical state of the system itself.

3. High‑resolution and step‑computable: Entropy change can be calculated for every single energy‑quantum transfer. Evolution paths are fully recorded, facilitating computer‑simulation and complex‑system analysis.

4. Reveals mathematical relations between the two laws of thermodynamics

Taking the first law of thermodynamics (energy conservation) as a precondition for constraints, the arithmetic‑geometric mean inequality yields a rigorous upper bound for entropy: S ≤ (E/N)ᴺ. Entropy reaches its maximum Sₘₐₓ=(E/N)ᴺ when all nodes possess identical energy, corresponding to the thermal‑equilibrium state.

The second law of thermodynamics (entropy increase) is a dynamical output jointly derived from conservation constraints plus gradient‑driven dynamics, instead of an independent postulate. The first law defines the accessible state space of the system, and gradient‑driven rules determine the evolution direction within state space.

5. Compatibility with classical thermodynamics: Taking logarithm lnS=∑ᵢlnmᵢ, correspondence with Boltzmann statistical entropy can be established in the macroscopic limit, retaining original physical conclusions on entropy increase.

## 4. Conditions of Applicability
A system is eligible for description using Objective Entropy in Ontology if it satisfies:
- The number of units (nodes) bearing numerical values remains fixed;
- Each unit possesses quantifiable physical quantities (energy, resources, etc.);
- The sum of quantities over all units is conserved;
- Evolution dynamics follows flows from high‑value units to adjacent low‑value units;
- (Optional) Physical quantities can be discretized into integer multiples of elementary units for numerical computation.

This framework can also be applied to discrete models such as cellular automata as a coarse‑grain‑free thermodynamic coordinate.

## 5. Comparison with Traditional Statistical Entropy

| Dimension | Traditional Statistical Entropy (Boltzmann / Gibbs Entropy) | Objective Entropy in Ontology |
|---|---|---|
| Nature of entropy increase | Probabilistic; system tends toward high‑entropy states | Inevitable; any valid gradient yields mandatory entropy increase upon transfer |
| Prerequisites | Probability, ensembles, coarse‑graining | Energy conservation, gradient‑driven dynamics; no probability assumptions |
| Origin of entropy maximum | Statistical assumptions (equal a‑priori probability) | Arithmetic‑geometric mean inequality, derived directly from energy conservation |
| Observer dependence | Depends on coarse‑graining scale; epistemological attribute | Determined solely by system state; ontological attribute |
| Evolution paths | Cannot track energy‑transport paths step‑by‑step | High resolution; entropy change computable at every transfer step |

## 6. Scientific Significance
The Objective‑Entropy‑in‑Ontology framework reformulates thermodynamics from a statistical‑probability formulation toward a geometric‑dynamical formulation:
- Resolves the epistemological puzzle of statistical entropy: whether entropy measures system state or observer ignorance;
- Transforms the first and second laws of thermodynamics from two independent postulates into a unified process of "constraint conditions‑dynamical output";
- Irreversibility is directly encoded in dynamical rules: energy can only flow down gradients; reverse‑direction flows are prohibited by rules. Irreversibility is not a by‑product of statistical fluctuations;
- Provides a directly‑simulatable entropy‑computation scheme applicable for discrete‑system and cellular‑automaton research.

## 7. Related Entries
[[Entropy]], [[First law of thermodynamics]], [[Second law of thermodynamics]], [[Boltzmann entropy]]

## References
1. Zou, Z. K. (2025). Time‑Entropy Mirroring via Space Transformation and Mass‑Gravity Duality via QCD‑Higgs Synergy. Preprints. https://doi.org/10.20944/preprints202505.0270.v1

2. Zou, Z. K. (2025). Non‑Statistical Analytic Entropy‑Multiplicative Entropy Formula Answers Planck’s Question. Preprints. https://doi.org/10.20944/preprints202506.2536.v2

3. Zou, Z. K. (2026). Energy Conservation, Entropy Increase, the AM–GM Inequality: An Algebraic Entropy Form with Monotonic Increase and an Entropy Ceiling (Version V3). Zenodo. https://doi.org/10.5281/zenodo.21895971


















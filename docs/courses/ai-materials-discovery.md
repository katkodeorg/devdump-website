# AI for materials discovery: stability, GNoME and MatterGen

How ML finds new inorganic crystals: crystal data structures, formation energy and the convex hull, DFT as the oracle, GNN and interatomic-potential filters, GNoME active learning, and diffusion generators (MatterGen).

Applied AI · Advanced · 5 lessons · about 85 minutes · https://devdump.katkode.com/courses/ai-materials-discovery

Why it matters: Generators like MatterGen are diffusion models over crystals.

Prerequisites: [Flow matching and rectified flow](https://devdump.katkode.com/courses/flow-matching-rectified-flow.md)

## What you will learn

- Convert fractional to Cartesian coordinates for cubic and hexagonal lattices and apply the minimum image rule
- Compute formation energy and energy above the convex hull for a candidate in a binary system
- Explain how GNN surrogates and interatomic potentials filter candidates, and evaluate them with precision and DAF
- Trace GNoME's active-learning loop and explain why its stability counts and novelty claims differ
- Explain how MatterGen diffuses atom types, coordinates and lattice, and what its SUN metric does and does not show

## Lesson 1: A crystal as data: lattice, fractional coordinates, periodicity

Batteries, solar cells and chips are built from **inorganic crystals**: solids whose atoms repeat in a regular 3D pattern. Finding a new crystal that is stable enough to exist, and has a useful property, has traditionally taken years of synthesis or large amounts of quantum-mechanical simulation. AI for materials discovery tries to shrink that search with two kinds of model: **predictors** that score a proposed crystal, and **generators** that propose crystals directly.

Before any model, you need the data structure. Every model in this course represents a crystal the same way, so we start there: GNoME (Graph Networks for Materials Exploration, from Google DeepMind), CDVAE (Crystal Diffusion Variational Autoencoder) and MatterGen (a diffusion generator from Microsoft).

A crystal is described by its **unit cell**, a small box that tiles all of space when copied. The CDVAE paper writes a material as $M = (A, X, L)$:

- $A$: the element of each of the $N$ atoms in the cell (like token ids).
- $L$: a $3 \times 3$ **lattice** matrix whose rows are the cell edge vectors $\mathbf{a}_1, \mathbf{a}_2, \mathbf{a}_3$, in angstrom (1 angstrom = $10^{-10}$ m).
- $X$: the position of each atom, usually stored as **fractional coordinates** $f \in [0,1)^3$, meaning "how far along each lattice vector".

The infinite crystal is every atom shifted by every integer combination of the lattice vectors. That repetition is called **periodicity**, and the usual file for sharing a crystal, the CIF (Crystallographic Information File), stores the cell's edge lengths and angles plus each atom's element and fractional coordinates, which pymatgen's `Structure` and ASE's `Atoms` read directly.

$$
\mathbf{r} = f_1\,\mathbf{a}_1 + f_2\,\mathbf{a}_2 + f_3\,\mathbf{a}_3 = L^{\top} f, \qquad V = |\det L|
$$
*Fractional to Cartesian: a weighted sum of the lattice vectors. With the vectors stacked as the rows of L, that sum is L transpose times f. The cell volume is the absolute determinant of L, the volume of the box the three edge vectors span.*

Two lattices cover our toy cases. A **cubic** cell has three equal, perpendicular edges, so $L = \mathrm{diag}(a, a, a)$ and the conversion is just scaling. A **hexagonal** cell has $|\mathbf{a}_1| = |\mathbf{a}_2| = a$ with a 120 degree angle between them, and a perpendicular $\mathbf{a}_3$ of length $c$. Writing $\mathbf{a}_2 = (-a/2, \, a\sqrt{3}/2, \, 0)$ makes the conversion mix coordinates, which is exactly where hand calculations go wrong. Its volume is the area of the base parallelogram, $a$ times $a$ times the sine of 120 degrees, which is $a^2\sqrt{3}/2$, times the perpendicular height $c$.

**Animation: Fractional to Cartesian for a cubic and a hexagonal cell**
1. The lattice is a matrix whose rows are the cell edges. Cubic: 4 angstrom on each axis. Hexagonal: a = 3, c = 5, with a2 tilted 120 degrees from a1.
2. In a cubic cell, fractional (0.5, 0.5, 0.5) is the body center. Each coordinate is simply multiplied by 4 angstrom.
3. Hexagonal: x = (1/3)(3) + (2/3)(-1.5) = 0, y = (2/3)(2.598) = 1.732, z = 0.5 x 5 = 2.5. The tilted a2 cancels the x component.
4. Volume = |det L| = a^2 (sqrt 3 / 2) c = 38.97 cubic angstrom for the hexagonal cell (the cubic one is 64).
5. Periodic boundary: a fractional coordinate outside [0, 1) names the same atom in a neighboring cell. Taking it mod 1 wraps it back.

**Predict:** Same hexagonal cell (a = 3, c = 5 angstrom). An atom sits at Cartesian (0, 1.732, 2.5). What are its fractional coordinates?

*Answer:* Solve $L^{\top} f = \mathbf{r}$, which gives $f = (1/3, 2/3, 1/2)$, the point we started from. In code this is `np.linalg.solve(L.T, r)`. Fractional coordinates are what generative models diffuse, and Cartesian positions are what physics (distances, forces) needs, so pipelines convert back and forth constantly.

Periodicity matters most for **distances**. Put two atoms in the 4 angstrom cubic cell at fractional $x = 0.05$ and $x = 0.95$. Subtracting naively gives $0.9 \times 4 = 3.6$ angstrom. But the copy of the second atom in the neighboring cell sits at $x = -0.05$, only $0.1 \times 4 = 0.4$ angstrom away. The **minimum image convention** subtracts the rounded difference, $\Delta f - \mathrm{round}(\Delta f)$, before converting to Cartesian (exact for cubic cells; strongly skewed cells also need a check of neighboring images). This matters because crystal graph networks (lesson 3) join two atoms by an edge only when they are closer than a cutoff distance, so a wrong distance means a missing bond, and when the cutoff is longer than half the cell, every image within the cutoff must be counted, not only the nearest one (pymatgen's `get_all_neighbors` and ASE's `neighbor_list` do this).

**Animation: Two atoms, one periodic boundary (cubic, a = 4 angstrom)**
1. Fractional positions along a1, binned in tenths; the left half is the neighboring cell. Atom P is at 0.05 and atom Q at 0.95, at opposite ends of the unit cell.
2. Naive subtraction: 0.95 minus 0.05 = 0.9 of the cell, 3.6 angstrom. A graph network with a 3 angstrom cutoff would draw no bond between them.
3. The copy of Q in the left neighbor cell sits at -0.05, just next to P: 0.1 of the cell, 0.4 angstrom. Minimum image finds this, and the bond appears.

Four terms the next warning uses. A model's output is **invariant** to a change of the input if it stays the same (the energy does not change when you rotate the crystal), and **equivariant** if it changes in the matching way (rotate the crystal and the predicted forces rotate with it). **SE(3)**, the special Euclidean group in 3D, is the set of all rotations and translations, so an SE(3)-equivariant network respects both. The **Niggli reduced cell** is a fixed rule for picking one cell out of the many equivalent ones: the cell with the shortest edge vectors, as close to perpendicular as possible, with ties broken by set conditions so every lattice gets exactly one. A **score** is the direction in which a sample would become more probable; a score network predicts it, and lesson 5 builds it up properly.

> **warn:** One crystal has many encodings: shift the origin, permute the atoms, rotate the frame, or pick a different (but equal-volume) cell, and $(A, X, L)$ changes while the material does not. Models must be invariant or equivariant to all of these. CDVAE fixes the cell choice with the Niggli reduced lattice and uses periodic SE(3)-equivariant graph networks; MatterGen's score network (lesson 5) outputs invariant atom-type scores and equivariant coordinate and lattice scores.

> **key:** A crystal is a set of atom types, fractional coordinates in [0, 1), and a 3x3 lattice. Cartesian position is $f$ times $L$ (with $f$ as a row vector, the same as $L^{\top} f$), coordinates wrap mod 1, and every distance must account for periodic images: the minimum image for a single nearest distance, and all images within the cutoff when building a graph.

**Quiz:** A teammate builds neighbor lists for a crystal GNN by computing Euclidean distances between Cartesian positions inside one unit cell only. What goes wrong?
A. Nothing, since the unit cell already contains every atom of the crystal
B. Atoms near opposite faces of the cell look far apart, so real short bonds across the boundary are missing from the graph
C. Distances come out in fractional units instead of angstrom
D. The hexagonal lattice cannot be represented, only cubic ones

*Answer:* B. Atoms near opposite faces of the cell look far apart, so real short bonds across the boundary are missing from the graph. The cell contains one copy of each atom, but its neighbors include periodic images in adjacent cells. Without minimum image (or explicit image enumeration), P and Q at 0.05 and 0.95 look 3.6 angstrom apart instead of 0.4 angstrom. CDVAE notes its networks explicitly encode interactions across periodic boundaries for this reason.

**Quiz:** In the hexagonal cell with a = 3 angstrom, what is the Cartesian position of fractional (0, 1, 0), that is, the tip of a2?
A. (0, 3, 0)
B. (3, 0, 0)
C. (-1.5, 2.598, 0)
D. (1.5, 2.598, 0)

*Answer:* C. (-1.5, 2.598, 0). It is a2 itself: $(-a/2, a\sqrt{3}/2, 0) = (-1.5, 2.598, 0)$. Its length is 3 angstrom and its angle to a1 = (3, 0, 0) is 120 degrees. Answer (1.5, 2.598, 0) would give a 60 degree cell, which describes the same lattice with a different convention, a reminder that conventions must be fixed before converting.

## Lesson 2: Stability: formation energy and energy above the convex hull

Most arrangements of atoms you could write down would not survive: they would fall apart into other compounds. The standard computational test for "could this exist" is thermodynamic: at zero temperature (0 kelvin, written 0 K), a compound is stable if no combination of other phases with the same overall composition has lower energy. Here a **phase** is one compound in one crystal structure, so the same formula in two structures counts as two phases. The energies come from **density functional theory (DFT)**. This lesson builds that test from the energies up.

**DFT in brief.** The exact quantum mechanics of a crystal's electrons is a wavefunction with 3 coordinates per electron, far too large to compute. Hohenberg and Kohn proved in 1964 that the ground-state energy is fixed by the electron density instead, a function of only 3 coordinates; the energy is a *functional* (a function of a whole function) of that density, hence the name. One piece of it, the exchange-correlation energy, has no known exact form, so every DFT code approximates it, and that approximation is itself called the functional. Energies come out in **electronvolts (eV)**: 1 eV is the energy one electron gains crossing 1 volt, about $1.6 \times 10^{-19}$ J, and 1 meV is a thousandth of that.

The **formation energy** is the energy released (negative) or absorbed (positive) when a compound forms from its elements. The **Materials Project (MP)** is an open database, run from Lawrence Berkeley National Laboratory, of energies and properties computed with DFT for well over 100,000 inorganic compounds. Its documentation defines formation energy as the total energy minus the energies of the constituent elements, normalized per atom. For the barium titanate example in those docs, $\Delta E_f(\mathrm{BaTiO_3}) = E(\mathrm{BaTiO_3}) - \mu_{Ba} - \mu_{Ti} - 3\mu_{O}$, divided by 5 atoms. Dividing by the number of atoms puts compounds of every size on one per-atom scale, which the composition plot below needs.

$$
\Delta E_f = \frac{E - \sum_i n_i \mu_i}{\sum_i n_i}
$$
*E is the total energy of the compound, n_i the count of element i, and mu_i the energy per atom of element i in its reference phase (the pure element in its most stable form, such as metallic barium). Units: eV per atom.*

Toy system: two elements A and B with reference energies $\mu_A = -3.00$ and $\mu_B = -5.00$ eV per atom (illustrative numbers). We have DFT total energies for five compositions, written by the fraction of B atoms $x$: A ($x=0$), A3B ($0.25$), AB ($0.5$), AB3 ($0.75$) and B ($1$). For AB, the element reference is $0.5(-3) + 0.5(-5) = -4.00$ and the total energy is $-4.45$, so $\Delta E_f = -0.45$ eV per atom.

**Animation: Total energy vs formation energy (toy A-B system)**
1. Raw DFT total energies per atom. They mostly track how much B is present (B atoms are lower in energy), so they say little about bonding.
2. Subtract the element mixture at the same composition. Elements are 0 by definition; AB is most favorable at -0.45 eV/atom, AB3 is -0.20.

Negative formation energy is not enough. AB3 forms from the elements with energy $-0.20$ eV per atom, but it could also split into AB and B. Splitting it so that half of its atoms end up in AB and half in B keeps the composition at $x = 0.75$, with an energy of $0.5(-0.45) + 0.5(0) = -0.225$, which is lower. So AB3 would decompose.

The general tool is the **convex hull**: draw formation energy against composition, and take the lower convex envelope of all known phases. Phases on the hull are stable. Every point above it can lower its energy by splitting into the hull phases at its ends.

**Animation: Lower convex hull of the A-B system**
1. AB3 at -0.20 sits 0.025 eV/atom above the AB to B segment (-0.225 at x = 0.75), so it is not on the hull. The hull runs A, A3B, AB, B.
2. Candidate C (x = 0.6, -0.30) lies above the hull, which is -0.36 there. Its energy above hull is 0.06 eV/atom.
3. A new AB3 structure is found at -0.26, 0.035 below the old hull. The hull bends down to include it, and C is now 0.074 above the hull.
4. Drag the slider: above -0.225 AB3 is off the hull and the hull does not move; below it, AB3 joins the hull and pushes everything near x = 0.75 further above it.

$$
E_{\text{hull}}(C) = \Delta E_f(C) - E_{\text{hull}}^{\text{line}}(x_C) = -0.30 - \left(-0.45 + 0.9 \times 0.1\right) = 0.06 \ \text{eV/atom}
$$
*The hull at x = 0.6 lies on the AB to B segment, whose slope is 0.45 / 0.5 = 0.9, so the hull there is -0.45 + 0.9 x 0.1 = -0.36 and C sits -0.30 minus -0.36 = 0.06 above it. C would decompose into AB and B, with 80% of its atoms in AB and 20% in B.*

The 80% is the lever rule: a mix of AB at $x = 0.5$ and B at $x = 1$ averages to $x = 0.6$ only if the AB share is $(1 - 0.6)/(1 - 0.5) = 0.8$. C's 0.06 eV/atom gap to the hull is its **energy above the hull** (the Materials Project docs call it the decomposition energy $\Delta E_d$ for phases above the hull). Zero means on the hull, so stable at 0 K; positive values say how much energy is released by decomposing, though many real materials sit slightly above the hull and can still be made as metastable phases. Many papers use a tolerance: MatterGen counts a structure as stable if it is within 0.1 eV per atom of its reference hull, because DFT errors and finite-temperature effects blur the exact line.

**Predict:** In one batch, a GNoME-style search computes candidate C (0.06 eV/atom above the hull) and the new AB3 structure at -0.26 eV/atom. Then the hull is recomputed with all new results together. What happens to C's energy above the hull?

*Answer:* C gets *less* stable: its distance grows from 0.06 to 0.074 eV/atom, because the new AB3 pulled the hull down. Discoveries compete with each other. This is why GNoME reports 2.2 million structures that are stable relative to earlier databases, but only 381,000 that remain on the updated convex hull once the new phases are compared with each other.

**Where the energies come from.** DFT approximates the quantum-mechanical ground-state energy of the electrons for a fixed set of nuclei, then moves atoms and cell along the forces until the structure relaxes to a local minimum. It is the oracle in every pipeline here, and it is expensive: the Matbench Discovery paper (a benchmark for machine-learned stability prediction, lesson 3) cites DFT using up to 45% of core hours on the UK's ARCHER2 supercomputer and over 70% of materials-science allocation time at NERSC, the US National Energy Research Scientific Computing Center. GNoME ran its checks in VASP (the Vienna Ab initio Simulation Package, a widely used DFT code) with the PBE functional (the 1996 approximation of Perdew, Burke and Ernzerhof, the usual choice for large databases, known to underestimate band gaps) and Materials Project-compatible settings (the same functional, Hubbard U values and energy corrections), so its energies can be compared to that database.

Why temperature matters. At a temperature $T$, what a material minimizes is its free energy: energy minus $T$ times entropy. **Configurational entropy** counts the ways atoms can be arranged on the sites: mixing two kinds of atom 50:50 at random adds $k_B \ln 2$ per mixed site, where $k_B = 8.617 \times 10^{-5}$ eV per kelvin is Boltzmann's constant. The $\ln 2$ comes from Boltzmann's formula $S = k_B \ln W$, where $W$ is the number of arrangements: if each of $N$ mixed sites can hold either kind of atom, $W$ is 2 to the power $N$ (for large $N$ almost all of these arrangements are close to 50:50), so $S = N k_B \ln 2$, which is $k_B \ln 2$ per site. At a synthesis temperature of 1000 K that lowers the free energy by $1000 \times 8.617 \times 10^{-5} \times 0.693 \approx 0.06$ eV per mixed site, as large as many energy differences on the hull. A 0 K calculation leaves this term out.

> **warn:** The hull test is a 0 K, zero-pressure, ordered-crystal calculation (the Materials Project docs state the 0 K, 0 atm assumption). It ignores entropy, so it can favor artificially ordered arrangements of similar atoms that would be disordered at real synthesis temperatures. "On the hull" means "thermodynamically plausible in DFT", not "can be made in a lab". It also leaves out atomic vibrations and does not check that the structure is dynamically stable (free of unstable phonon modes).

> **key:** Stability is relative: energy above the hull compares a compound with the best mixture of every other known phase at the same composition. It changes whenever a new phase is added. In practice, pymatgen's `PhaseDiagram` builds the hull for any number of elements (from triangles and tetrahedra instead of line segments once there are three or four), and its `get_e_above_hull` returns a candidate's distance to it.

**Quiz:** Using the original hull (A, A3B, AB, B), a candidate at x = 0.25 has formation energy -0.25 eV/atom. What is its energy above the hull?
A. -0.25 eV/atom, so it is very stable
B. 0.05 eV/atom
C. 0.25 eV/atom
D. -0.05 eV/atom, a new hull phase

*Answer:* B. 0.05 eV/atom. A3B already sits on the hull at x = 0.25 with -0.30. The candidate is a higher-energy polymorph (different structure, same composition): -0.25 minus -0.30 = 0.05 eV/atom above the hull. A negative formation energy alone says nothing about competing phases.

**Quiz:** Compound P has formation energy -1.20 eV/atom and lies 0.15 eV/atom above the hull. Compound Q has formation energy -0.10 eV/atom and lies on the hull. Which is thermodynamically stable at 0 K?
A. P, because its formation energy is far more negative
B. Both, since both formation energies are negative
C. Neither, since stability needs a positive formation energy
D. Q, because only the distance to the hull decides stability

*Answer:* D. Q, because only the distance to the hull decides stability. P could release 0.15 eV/atom by splitting into hull phases of its chemical system; Q cannot lower its energy by decomposing. Matbench Discovery was built around this point: formation energy and thermodynamic stability are different targets.

## Lesson 3: Cheap surrogates for DFT: graph networks and interatomic potentials

If each stability check needs a DFT relaxation, you can afford thousands or perhaps millions of them, but not the billions of candidates a substitution search (swapping elements in known crystals, lesson 4) can produce. The fix is a **surrogate**: a neural network trained on past DFT results that predicts the energy of a new structure in a fraction of the time, so DFT only runs on the most promising candidates. The Matbench Discovery paper describes ML models as less accurate but orders of magnitude faster than ab initio simulation (Latin for "from the beginning": computed from quantum mechanics with no fitted data), which makes them suitable as pre-filters.

The standard architecture is a **graph neural network (GNN)**. GNoME's methods section describes it plainly:

- Each atom is a node, embedded from a one-hot vector of its element.
- An edge joins two atoms closer than a cutoff (4.0 angstrom for GNoME's structural models, 5.0 angstrom for its interatomic potentials), counting periodic images.
- Several rounds of **message passing** (3 by default, 3 to 6 in general) let each node collect normalized sums of its neighbors' features and update them with small MLPs.
- A readout maps the pooled graph state to an energy.

**Animation: From a periodic cell to a predicted energy**
1. Nodes are atoms, embedded by element. Simplified: a real cell has more atoms and each has many neighbors.
2. Edges join atoms within the cutoff radius, including periodic images in neighboring cells (dashed). Edge features encode the distance.
3. Message passing round 1: every atom aggregates its neighbors' features. Fe now knows it is surrounded by oxygen.
4. Round 2: information has traveled two hops, so Li's state now reflects Fe through the shared oxygens. Each round widens the receptive field.
5. A readout pools node states and predicts the energy. Compare it to the hull of known phases to estimate stability without DFT.

There are two flavors of surrogate.

1. **Energy predictors** take a structure and return its energy, as GNoME's main models do. The catch: the true stability depends on the *relaxed* structure, which you only get from DFT.
2. **Machine-learned interatomic potentials (MLIPs)** predict the energy as a smooth function of atom positions and the cell. Differentiating gives forces and stress, so the potential itself can relax a structure, then report the energy at the relaxed geometry (some newer models predict forces directly instead of differentiating the energy, which is faster but no longer guarantees that energy is conserved).

$$
\mathbf{F}_i = -\frac{\partial E}{\partial \mathbf{r}_i}, \qquad \boldsymbol{\sigma} = \frac{1}{V}\frac{\partial E}{\partial \boldsymbol{\varepsilon}}
$$
*Forces are the negative gradient of the predicted energy with respect to each atom position; stress is the derivative with respect to cell strain. Strain is the fractional stretch of the cell along each direction, and stress is the force per unit area that resists it. Autograd gives both for free.*

Two well-known universal MLIPs (universal means trained to cover most of the periodic table, not fitted to one material):

- **M3GNet** (Chen and Ong; the name stands for materials graph network with three-body interactions) is a graph network whose three-body terms depend on the angle between two bonds of the same atom, not only on pairwise distances. It was trained on the Materials Project's database of structural relaxations. Screening 31 million hypothetical structures flagged about 1.8 million as potentially stable; of the top 2,000 by energy above hull, 1,578 were confirmed stable by DFT.

- **MACE** (Batatia et al.; the name joins message passing to ACE) is an equivariant message-passing network. ACE, the atomic cluster expansion, is an earlier method that writes an atom's energy as a sum of terms over clusters of its neighbors, and MACE builds messages of higher body order, where body order is how many atoms one term couples at once: two for a distance, three for an angle. With four-body messages it needs only two message-passing layers, which makes it fast and parallel. MACE-MP-0, trained on public Materials Project data, is presented as a general-purpose "foundation" force field (a model that returns energies and forces for any arrangement of atoms) that can be fine-tuned.

> **tip:** As in lesson 1, equivariant means that if you rotate the input, the predicted forces rotate the same way, and the energy stays fixed. Building this into the architecture (as MACE does) means the network does not have to learn rotation symmetry from data.

How do you know if a surrogate is good *for discovery*? **Matbench Discovery** (Riebesell et al.) frames it as a classification task on a prospective test set (built separately from the training data, the way new candidates arrive in a real search): the WBM dataset, named for its authors Wang, Botti and Marques, of 257,487 structures generated by elemental substitution and then relaxed with DFT. Models see the *unrelaxed* structure (otherwise the pipeline is circular, since relaxed structures need DFT) and must predict whether it ends up on or below the hull. Headline metrics are F1, precision, and the **discovery acceleration factor (DAF)**: precision divided by the prevalence of stable materials, that is, how many times better than picking at random.

**Animation: Toy screen: 1,000 candidates, 150 truly stable**
1. Illustrative counts. The model flags 200 candidates as stable; 120 really are (true positives), 80 are not (false positives).
2. Precision = 120 / 200 = 0.60: the fraction of DFT calls that find something. This is the hit rate GNoME reports.
3. Recall = 120 / 150 = 0.80 of the stable materials are found. F1 = 2(0.6)(0.8)/(0.6 + 0.8) = 0.686.
4. Accuracy is 0.89 but mostly comes from the 770 easy negatives. Random picking would hit 15%, so DAF = 0.60 / 0.15 = 4.0.

$$
\text{DAF} = \frac{\text{precision}}{\text{prevalence}} = \frac{0.60}{0.15} = 4.0, \qquad \text{DAF}_{\max} = \frac{1}{\text{prevalence}}
$$
*A perfect model has precision 1, so DAF can never exceed 1/prevalence. On the full WBM set the prevalence is 16.7%, a ceiling of about 6.*

**Predict:** Five candidates have true energies above hull of -0.02, 0.01, 0.015, 0.03 and 0.12 eV/atom. A model predicts 0.01, -0.01, -0.015, -0.01 and 0.15 (mean absolute error 0.03 eV/atom). Using 0 as the stability threshold, how many are classified correctly?

*Answer:* Only one, the clearly unstable 0.12 one. The truly stable -0.02 is predicted at +0.01 (missed), and the three slightly unstable ones (0.01, 0.015, 0.03) are pushed just below zero (false positives). Matbench Discovery reports exactly this: accurate regressors can still produce high false-positive rates near the 0 eV/atom decision boundary, because so many real candidates sit close to it.

**Animation: Small errors, wrong side of the threshold**
1. True energies above hull from DFT. Only candidate 1 is stable (at or below 0).
2. Predictions with MAE 0.03 eV/atom. Candidate 1 is now missed and candidates 2 to 4 become false positives. Only candidate 5 is right.

> **key:** Judge a discovery surrogate by what it does to DFT spending: precision (hit rate), recall, and DAF on unrelaxed inputs. A low regression error does not guarantee good decisions near the hull. In practice, the Matbench Discovery website keeps a live leaderboard, where newer universal potentials such as CHGNet, MatterSim, SevenNet and ORB are ranked on these metrics.

**Quiz:** A paper reports DAF = 9 on a test set where 15% of candidates are stable. What should you conclude?
A. The model is excellent, since 9x random is a large gain
B. Something is off: with 15% prevalence the maximum possible DAF is about 6.7
C. DAF of 9 means 90% precision
D. Prevalence does not affect DAF, so nothing can be concluded

*Answer:* B. Something is off: with 15% prevalence the maximum possible DAF is about 6.7. DAF = precision / prevalence and precision is at most 1, so the ceiling is 1/0.15 = 6.67. A reported value above it means the prevalence or precision was computed on different subsets, a common bookkeeping bug.

**Quiz:** Why does Matbench Discovery feed models unrelaxed structures instead of the ones relaxed with DFT?
A. Relaxed structures are not available in the Materials Project
B. Unrelaxed structures make the graph smaller
C. In a real search, the relaxed structure only exists after running the DFT you are trying to avoid
D. Interatomic potentials cannot read relaxed structures

*Answer:* C. In a real search, the relaxed structure only exists after running the DFT you are trying to avoid. The benchmark authors call relaxed-input pipelines circular: the expensive step you want to skip is the one that produces the relaxed geometry. MLIPs do well here because they can relax the structure themselves.

## Lesson 4: GNoME: active learning with DFT, and what counts as new

GNoME (Graph Networks for Materials Exploration, Merchant et al., Nature 2023, Google DeepMind) combined the two pieces so far: a GNN energy model and DFT as the oracle, run in a loop. The paper's framing is that the bottleneck is not a single model but the cycle of **generate, filter, verify, retrain**, which it calls a data flywheel. **Active learning** means the model chooses which expensive labels (DFT runs) to collect next, and those labels then improve the model.

Candidates came from two pipelines:

- **Structural**: modify known crystals from the Materials Project and the Open Quantum Materials Database (OQMD, another open database of compounds computed with DFT, run from Northwestern University) by swapping ions, including new **symmetry-aware partial substitutions (SAPS)** that replace only some sites of an element (some of the positions it occupies). This produced more than $10^9$ candidates over the course of active learning; 232,477 of the final 381,000 stable discoveries trace back to SAPS.
- **Compositional**: a composition-only model proposes formulas without structures; for each promising one, ab initio random structure searching (AIRSS) initializes 100 random structures for DFT to relax.

Candidates are filtered with ensembles of GNoME models, clustered, and the best-ranked go to DFT (VASP, Materials Project-compatible settings). The relaxed DFT energies, stable or not, become training data for the next round.

**Animation: The GNoME data flywheel**
1. Start from known stable crystals and enumerate modifications. Most are unstable, so verifying them all with DFT would be hopeless.
2. The GNN ensemble scores every candidate and passes only those predicted near or below the hull (a 50 meV/atom threshold was used to keep recall high).
3. DFT relaxes the survivors and gives trusted energies. The fraction found stable is the hit rate.
4. Two loops close: new stable crystals seed further substitutions, and all DFT results retrain the model. This repeated for six rounds.

Here is the funnel with illustrative numbers (not from the paper) so the arithmetic is visible. Generate 1,000,000 candidates. The filter keeps the top 2%, so 20,000 go to DFT. If the filter's hit rate is 30%, DFT confirms 6,000 stable crystals. Sending the same 20,000 random candidates to DFT, with a 1% base rate, would confirm 200. Same DFT budget, 30 times more discoveries.

**Animation: Stable crystals per round, fixed DFT budget (illustrative)**
1. Illustrative: 10,000 DFT calls per round. In round 1 the model is trained only on existing data, and a 5% hit rate yields 500 stable crystals.
2. Retraining on round 1's labels, including the failures, sharpens the filter. Hit rates of 12% then 25% give 1,200 and 2,500 from the same budget.
3. By round 6 a 70% hit rate yields 7,000 per round, 20,700 in total. The budget never changed; the model did.

The real numbers reported in the paper:

- Hit rates started below 6% (structural) and 3% (compositional) and rose over six rounds to above 80% and 33% (the compositional rate counted per 100 AIRSS structures).
- The energy error fell from 21 meV/atom (initial model on a 2018 Materials Project snapshot of about 69,000 materials) to 11 meV/atom, with test loss improving as a power law in data (the loss falls in proportion to a fixed power of the amount of training data, so it plots as a straight line on log-log axes).
- 2.2 million structures were stable relative to previous databases, and 381,000 remained on the updated hull, for 421,000 stable crystals in total against 48,000 known before.
- 736 of the stable structures had been independently realized in experiments; 84% of tested binary and ternary discoveries (compounds of two and of three elements) stayed stable under the more accurate r2SCAN functional (a regularized and restored version of SCAN, the "strongly constrained and appropriately normed" functional, which costs more to run than PBE).

**Predict:** Why are only 381,000 of the 2.2 million "stable" structures counted as new hull entries?

*Answer:* Each of the 2.2 million was below the hull of the *older* databases. Once all GNoME results go into one hull, many compete at the same or nearby compositions, and the lower ones push the others above the new hull, exactly as the new AB3 pushed candidate C up in lesson 2. The paper notes GNoME materials could in turn be bumped off by future discoveries.

**The critique.** In Chemistry of Materials (2024), Anthony Cheetham and Ram Seshadri, both experimental solid-state chemists, examined samples of the GNoME listings. They argued that impactful predictions should be *credible* (experimentally realizable), *novel* (not a trivial extension of known compounds) and show some *utility*, and they found "scant evidence" of compounds meeting all three.

Some terms their points rely on. A crystal's **space group** is its full set of symmetry operations (rotations, mirrors, inversion, and translations combined with them); there are exactly 230 in 3D, and an artificial ordering of atoms can drop a structure into a lower-symmetry group. **Non-centrosymmetric** means the structure has no inversion center, no point through which every atom at $\mathbf{r}$ has a twin at $-\mathbf{r}$. The **ICSD** (Inorganic Crystal Structure Database) is the main collection of experimentally determined crystal structures. A **structure type** is an arrangement of sites that many compounds share with different elements, the way BaTiO3 and SrTiO3 are both perovskites.

Their main points:

- Many entries order chemically near-identical atoms (for example two rare earths, or zirconium and hafnium) on separate sites. 0 K DFT ignores configurational entropy, which favors disorder at synthesis temperatures.
- That artificial ordering lowers symmetry: the top four space groups in the 384,870-entry database are non-centrosymmetric and cover about 34% of entries, unlike the experimental ICSD.
- All 10 randomly chosen entries matched a structure type already in the ICSD.
- Over 18,000 entries contain promethium, actinium or protactinium (Pm, Ac, Pa), radioactive elements they judged unlikely to have any utility.

> **warn:** "Below the DFT hull" is a necessary condition for a useful new material, not a definition of one. Count claims carefully: stable relative to old data (2.2 million), on the new hull (381,000), structurally novel, synthesizable, and useful are five different numbers. The companion A-Lab paper (Szymanski et al., Nature 2023) reported a robotic lab making 41 new compounds from 58 targets, and a 2024 analysis in PRX Energy by Leeman, Schoop and colleagues argued that most were not convincingly new, citing disorder and weak diffraction fits.

Both readings can be true at once. The method clearly made stability prediction far more efficient, and Cheetham and Seshadri themselves say the overall compositions are credible and the approach sound. The disagreement is about what a "discovery" is. The practical lessons for anyone building such a pipeline: deduplicate against experimental databases with a matcher that treats disordered structures properly (for example pymatgen's `StructureMatcher`, with care for disordered entries), add chemistry-aware filters (similar ions, radioactive elements), and report how many results survive each filter (the GNoME stable structures are public in DeepMind's materials_discovery repository, so anyone can run these checks).

> **key:** Active learning turns DFT from a verifier into a teacher: each round's results, including failures, retrain the filter, so the hit rate per DFT call keeps rising.

**Quiz:** A GNoME-style loop is in round 3. To save compute, a teammate proposes retraining only on candidates that DFT confirmed as stable. What is the main problem?
A. The model would never see its false positives, so it cannot learn to stop recommending them
B. Stable structures have no energy label
C. DFT results cannot be used as training data
D. It would make the hull computation slower

*Answer:* A. The model would never see its false positives, so it cannot learn to stop recommending them. The filter's job is to separate stable from unstable near the decision boundary. The failures that DFT confirmed are exactly the examples where it was wrong; throwing them away removes the signal that raises precision round after round.

**Quiz:** Which issue did Cheetham and Seshadri identify as a systematic source of questionable "new" compounds in the GNoME listings?
A. DFT energies were computed with too small a plane-wave cutoff
B. The GNN used the wrong distance cutoff
C. Ordered arrangements of chemically similar atoms that would be disordered at real synthesis temperatures, an artifact of 0 K calculations without entropy
D. The convex hull was computed per atom instead of per formula unit

*Answer:* C. Ordered arrangements of chemically similar atoms that would be disordered at real synthesis temperatures, an artifact of 0 K calculations without entropy. Placing, say, the rare earths terbium (Tb) and samarium (Sm) on distinct sites can lower the DFT energy slightly and lowers the symmetry, creating an apparently new structure. At synthesis temperatures configurational entropy favors mixing, so the real compound would likely be a disordered version of a known structure type.

## Lesson 5: Generating crystals with diffusion: CDVAE to MatterGen

Substitution and random search can only propose what their rules allow. A **generative model** learns the distribution of stable crystals and samples new ones directly, ideally steered toward a target property (**inverse design**: start from the property you want and search for a structure that has it, the reverse of the usual direction of computing a property from a known structure). From the flow matching course, recall the recipe: corrupt data into a simple noise distribution, train a network to undo the corruption, then run the learned reverse process from pure noise.

Crystals make this harder than images. A sample has three parts of different types: discrete atom types $A$, periodic fractional coordinates $X$, and a continuous lattice $L$. All of them must come out consistent, and the result must respect the symmetries from lesson 1.

Three ideas CDVAE combines. A **variational autoencoder (VAE)** has an encoder that maps an input to a short latent vector $z$ and a decoder that rebuilds the input from $z$; training also pulls the latent codes toward a standard Gaussian, so a random Gaussian $z$ decodes to a plausible new sample. The **score** of a distribution $p$ at a point $x$ is the gradient of $\log p(x)$ with respect to $x$, the direction in which $x$ becomes more probable, and a **score network** is trained to predict it for noisy inputs. **Langevin dynamics** samples by repeatedly stepping along the score and adding a little fresh noise: each step moves $x$ by half a step size $\eta$ times the score, plus $\sqrt{\eta}$ times a standard Gaussian sample $\xi$. *Annealed* means starting at a large noise level, where the score is easy to estimate, and lowering it step by step.

**CDVAE** (Xie et al., ICLR 2022) was an influential early design. A VAE encoder maps a crystal to a latent $z$. To generate, sample $z$ and predict three aggregate properties: the composition, the lattice (six parameters: three edge lengths and three angles, from the Niggli reduced cell) and the number of atoms. Then initialize random coordinates and types and run **annealed Langevin dynamics** with a score network (a periodic, SE(3)-equivariant GNN) that moves atoms toward low-energy positions and updates types to match bonding preferences, wrapping coordinates back into the cell at each step. The lattice predicted from $z$ stays fixed during these steps.

**MatterGen** (Zeni et al., Nature 2025, Microsoft) diffuses all three parts jointly:

- **Coordinates**: a wrapped Normal distribution that respects the periodic boundary and approaches the uniform distribution on the cell at high noise, with the noise scaled for cell size.
- **Lattice**: a diffusion over symmetric lattice matrices (writing $L$ as a symmetric matrix removes its arbitrary rotation, leaving 6 numbers) that approaches a distribution whose mean is a cubic lattice with the training set's average atomic density.
- **Atom types**: categorical diffusion in which atoms are corrupted into a masked state, a special "unknown element" token like the mask token in masked language models. At full noise every atom is masked, and the network learns to fill in elements.

The score network outputs invariant scores for types and equivariant scores for coordinates and lattice.

$$
p_{\sigma}(f \mid \mu) = \sum_{k \in \mathbb{Z}} \mathcal{N}\!\left(f + k;\ \mu,\ \sigma^2\right), \qquad f \in [0, 1)
$$
*Wrapped Normal on one fractional coordinate: a Gaussian folded onto the unit interval. It adds the Gaussian centered at mu at f plus every integer k, so probability leaving one side of the cell comes back on the other. As sigma grows it flattens to uniform: 'atom anywhere in the cell'.*

**Animation: Reverse diffusion on a 5-atom cell (illustrative)**
1. Illustrative values. At t = 1 every type is masked, x coordinates are uniform in [0, 1), and the lattice is near the cubic prior mean.
2. Partway through, the network has committed two types and moved coordinates. Atom 3's x went from 0.95 to 0.02 by wrapping across the boundary.
3. At t = 0 all types are set (cubic perovskite BaTiO3) and the lattice has shrunk from 4.6 to 4.0 angstrom. Coordinates, types and cell are refined together, not one after another.

**Steering toward properties.** MatterGen is pretrained on Alex-MP-20, 607,683 stable structures with up to 20 atoms from the Materials Project and Alexandria (an open DFT database from the group of Miguel Marques). To condition on a property, small **adapter modules** are injected into each layer and fine-tuned on a labeled dataset, which can be much smaller than the unlabeled one. Sampling then uses **classifier-free guidance**, mixing conditional and unconditional scores to push samples toward the target. The name contrasts it with earlier classifier guidance, which steered samples with the gradient of a separately trained property classifier; here one network, trained with the property sometimes left out, supplies both scores, so no classifier is needed. In formulas, the guided score is $\gamma$ times $s(x \mid c)$, plus $(1-\gamma)$ times $s(x)$: $s(x \mid c)$ is the score given the property $c$, $s(x)$ is the same network's score with the property left blank, and MatterGen's released examples (the code and weights are public under the MIT license) use $\gamma = 2$, which pushes past the conditional direction and away from the unconditional one; a larger $\gamma$ follows the target more closely but gives less varied samples.

The paper shows control over chemical system (which elements appear), space group, magnetic density (magnetic moment per unit volume), band gap (the energy an electron needs to jump into a conducting state, zero for metals) and bulk modulus (resistance to uniform compression: the pressure needed per fractional drop in volume, measured in gigapascals, GPa), and combinations such as high magnetic density with low supply-chain risk.

**Animation: MatterGen: pretrain, adapt, guide**
1. Unconditional generation: the pretrained score network iteratively denoises types, coordinates and lattice together.
2. Fine-tuning: adapters inside each layer read an encoded property, and classifier-free guidance strengthens its effect at sampling time.
3. Generation is still followed by screening: an MLIP (MatterSim, Microsoft's universal potential) pre-relaxes and filters by predicted stability, and DFT verifies. The generator replaces the candidate source, not the oracle.

**How generators are scored.** MatterGen reports the fraction of samples that are **SUN**: *stable* (after DFT relaxation, within 0.1 eV/atom of the hull built from Alex-MP-ICSD, 850,384 structures that combine Alexandria, Materials Project and ICSD entries), *unique* (not a duplicate of another sample) and *new* (no match in that reference set plus 117,652 disordered ICSD structures, using an ordered-disordered structure matcher). A second metric is the RMSD (root mean square deviation: the square root of the average squared distance by which each atom moves) between the generated structure and its version relaxed with DFT: small means the model already placed atoms near a local energy minimum.

**Animation: MatterGen base model: stability of 1,024 samples checked with DFT**
1. Against the Materials Project hull, 78% of samples are within 0.1 eV/atom and 13% are below the hull.
2. Against the larger Alex-MP-ICSD reference the bars drop to 75% and 3%. The same samples look less stable when the reference hull knows more phases.

Other reported numbers: 95% of samples are within 0.076 angstrom RMSD of their relaxed structures; uniqueness is 100% at 1,000 samples and 52% at 10 million; 61% of samples are new. Compared with CDVAE and DiffCSP (a 2023 diffusion model for crystal structure prediction, which means finding the stable atomic arrangement for a given composition), MatterGen samples are more than twice as likely to be new and stable and more than ten times closer to the local energy minimum (the Nature version; the arXiv abstract says 15 times). Trained on the same small MP-20 data as the baselines (about 45,000 Materials Project crystals with at most 20 atoms per cell), it still gives 60% more SUN structures.

As a proof of concept the team generated candidates for four bulk modulus targets (50, 100, 150 and 200 GPa), filtered them down to 75, and attempted to synthesize four. One succeeded: TaCr2O6, generated for the 200 GPa target (DFT value 222 GPa for the ordered structure). The product was a *compositionally disordered* version of the predicted ordered structure. Its bulk modulus, estimated from nanoindentation with a DFT Poisson ratio, was up to 169 GPa, within 20% of the target. Nanoindentation presses a tiny tip into the sample and reads its stiffness, the Young's modulus $E$, from force against depth; turning that into a bulk modulus needs the Poisson ratio $\nu$ (how much a material narrows when stretched), through $K = E / (3 - 6\nu)$.

> **warn:** A generator's novelty number is only as good as its reference set and structure matcher. Note that the same disorder issue from the GNoME critique appears here: the synthesized TaCr2O6 was disordered, and MatterGen's ordered-disordered matcher exists so that an ordered variant of a known disordered compound is not counted as new.

> **key:** Materials generators are diffusion models over a mixed object (types, periodic coordinates, lattice). They change where candidates come from; MLIPs and DFT still decide which are stable, and novelty must be checked against experimental databases. Diffusion is not the only family: language models that write crystal files as text (CrystaLLM) and flow matching models (FlowMM) are also active.

**Quiz:** Why does MatterGen diffuse fractional coordinates with a wrapped Normal instead of an ordinary Gaussian?
A. Because wrapped Normals are cheaper to sample
B. Because fractional coordinates are periodic: x = 0.98 and x = 0.02 are close, and the noise must reach the uniform distribution on the cell
C. Because the lattice is always cubic during generation
D. Because atom types are discrete

*Answer:* B. Because fractional coordinates are periodic: x = 0.98 and x = 0.02 are close, and the noise must reach the uniform distribution on the cell. An ordinary Gaussian ignores that the cell wraps around: it pushes atoms outside [0, 1) and treats 0.98 and 0.02 as far apart. Wrapping folds probability mass back in, matches the minimum-image geometry from lesson 1, and gives a clean 'anywhere in the cell' noise limit.

**Quiz:** You fine-tune MatterGen for a bulk modulus target and 40% of 1,000 samples pass the MLIP filter. What is still missing before claiming new materials?
A. Nothing, since MLIP-filtered samples are stable by definition
B. Only a check that the bulk modulus is near the target
C. Running more diffusion steps
D. DFT verification of stability and property, deduplication against experimental databases including disordered entries, and ideally synthesis

*Answer:* D. DFT verification of stability and property, deduplication against experimental databases including disordered entries, and ideally synthesis. The MLIP is a filter, not the oracle. MatterGen's own bulk modulus pipeline filtered for novelty and MatterSim-predicted stability, then used DFT, and finally synthesis, which revealed that the real compound was disordered.

**Quiz:** A new generator reports a higher SUN rate than MatterGen, but its 'new' check compares only against Materials Project ordered structures. What is the most likely effect?
A. Its SUN rate is inflated, since samples matching ICSD, Alexandria or disordered known compounds count as new
B. Its SUN rate is deflated, since MP is the largest database
C. No effect, since novelty does not affect SUN
D. Its RMSD will be wrong

*Answer:* A. Its SUN rate is inflated, since samples matching ICSD, Alexandria or disordered known compounds count as new. A smaller reference set means more samples look new, and a smaller hull means more look stable. MatterGen's own bars dropped from 13% to 3% below hull when the reference grew from MP to Alex-MP-ICSD.

## Sources

- [Merchant et al., Scaling deep learning for materials discovery (Nature 2023, GNoME)](https://www.nature.com/articles/s41586-023-06735-9)
- [Cheetham and Seshadri, Artificial Intelligence Driving Materials Discovery? (Chem. Mater. 2024)](https://pmc.ncbi.nlm.nih.gov/articles/PMC11044265/)
- [Zeni et al., A generative model for inorganic materials design (Nature 2025, MatterGen)](https://www.nature.com/articles/s41586-025-08628-5)
- [MatterGen: a generative model for inorganic materials design (arXiv)](https://arxiv.org/abs/2312.03687)
- [Xie et al., Crystal Diffusion Variational Autoencoder for Periodic Material Generation](https://arxiv.org/abs/2110.06197)
- [Materials Project docs: Phase Diagrams (formation energy, convex hull)](https://docs.materialsproject.org/methodology/materials-methodology/thermodynamic-stability/phase-diagrams-pds)
- [Batatia et al., MACE: Higher Order Equivariant Message Passing Neural Networks](https://arxiv.org/abs/2206.07697)
- [Batatia et al., A foundation model for atomistic materials chemistry (MACE-MP-0)](https://arxiv.org/abs/2401.00096)
- [Chen and Ong, A Universal Graph Deep Learning Interatomic Potential (M3GNet)](https://arxiv.org/abs/2202.02450)
- [Riebesell et al., Matbench Discovery](https://arxiv.org/abs/2308.14920)

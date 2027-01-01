# Protein design with diffusion over residue frames

How RFdiffusion and related models generate protein backbones by diffusing rigid residue frames. ProteinMPNN then designs sequences, and AlphaFold2 self-consistency checks them.

Applied AI · Advanced · 5 lessons · about 114 minutes · https://devdump.katkode.com/courses/protein-design-diffusion

Why it matters: Protein generators are diffusion or flow models.

Prerequisites: [Flow matching and rectified flow](https://devdump.katkode.com/courses/flow-matching-rectified-flow.md)

## What you will learn

- Explain what a residue frame is, and compute one from N, CA and C with Gram-Schmidt
- Explain why translations get Gaussian noise but rotations need IGSO(3) on SO(3)
- Compute an scRMSD with Kabsch alignment, and apply the 2 Angstrom designability criterion
- Trace the funnel from generation to sequence design to validation, and predict where the funnel loses designs
- State what RFdiffusion achieved in experiments and where the approach still fails

## Lesson 1: Twenty letters, one backbone: the design problem

A **protein** is a chain. Each link in the chain is a **residue**. Every residue contributes the same three main-chain atoms in the same order:

- a nitrogen (**N**)
- a central carbon called **CA** (alpha carbon)
- a second carbon (**C**) that carries a double-bonded oxygen (**O**)

Those four atoms per residue form the **backbone**. A **peptide bond** joins residue i to residue i+1. The bond links the C of one residue to the N of the next.

Distances in this course are in Angstrom, often written A. One Angstrom is a tenth of a nanometre, or 10 to the power minus 10 metres. That is about the length of a single chemical bond. So the Angstrom is the natural ruler for atoms.

The **side chain** is the part that varies between residues. It is the group that hangs off CA. Nature uses 20 standard amino acids. So a protein of length 100 is one choice out of 20 options at each of 100 positions. The Nobel press release for the 2024 Chemistry prize says it plainly. Proteins generally consist of 20 different amino acids, described as life's building blocks.

> **key:** You must keep two separate objects apart:
> 
> - **sequence**: which of the 20 amino acids sits at each position (discrete, one symbol per residue)
> - **backbone**: where the N, CA, C and O atoms of every residue sit in 3D space (continuous coordinates)
> 
> The chain folds into one preferred backbone shape. That shape gives the protein its function.

**Animation: Three residues of backbone, atom by atom**
1. Residue 1 contributes N, CA, C and O. Every residue in every protein contributes exactly these four main-chain atoms, in this order.
2. The C of residue 1 is bonded to the N of residue 2: the peptide bond. The chain is covalently continuous, so the residues cannot move independently.
3. Each residue's side chain (R1, R2, R3) is one of 20 chemical groups attached at CA. Choosing the side chains is choosing the sequence.
4. The three CA atoms are the positions a generator will place first. In a real protein consecutive CA atoms sit about 3.8 Angstrom apart.

**Structure prediction** goes from sequence to shape. AlphaFold2 (Jumper et al., Nature 2021) solved that direction well enough to matter. At CASP14, its median backbone accuracy over 87 domains was 0.96 Angstrom CA r.m.s.d.95. The next best method reached 2.8 Angstrom.

The rest of the course reuses three terms from that paragraph. Here is what they mean.

- **CASP14** is the fourteenth round of the Critical Assessment of Structure Prediction. It is a blind contest held every two years. The organisers hand out sequences of structures that experiments have solved but nobody has published. So no method can have memorised the answer.
- A **domain** is a stretch of chain that folds into a stable unit on its own. A predictor gets a score for each domain.
- An **r.m.s.d.** is a root mean square deviation. Line the two structures up. Take the distance between each predicted CA and the true CA. Square those distances, average them over residues and take the square root. The 95 means that you drop the worst 5 percent of residues before averaging. So one flapping loop cannot dominate the number.

**Design** is the opposite direction. You want a shape (or only a function). You must find a chain that folds into it.

Modern design splits that inverse problem in two:

1. **Generate a backbone.** Place the N, CA, C of every residue in 3D, with no sequence at all. This step is a continuous geometry problem. Diffusion and flow models are strong at exactly that kind of problem.
2. **Design a sequence for it.** Take fixed backbone coordinates and pick amino acids that would really fold that way. This step is a discrete 20-way choice per position. A separate network does it: ProteinMPNN. MPNN stands for message passing neural network, the architecture of lesson 4.

The split works because the map from sequence to structure is many-to-one. Many different sequences fold to nearly the same backbone. So step 2 has room to search. You can sample many candidate sequences per backbone and keep the best.

**Animation: Prediction and design run in opposite directions**
1. Prediction, the direction AlphaFold2 made routine: a known sequence goes in, a structure comes out.
2. Design starts from a goal, not a sequence. A generative model places a backbone with no amino acids assigned at all.
3. A second network reads the fixed backbone and writes a sequence for it. The sequence is then fed back to AlphaFold2 to check that it really folds to the requested shape.

**Predict:** Why not run diffusion directly on the sequence of 20 amino acids and skip backbones entirely?

*Answer:* Because the thing you want to control is geometry. Take a design goal like "present these three side chains in this exact arrangement to grip a target". That goal is a statement about 3D coordinates. Coordinates are continuous, so Gaussian noise and a learned denoiser apply directly.

A sequence is discrete. And the quantity you care about (the fold) only appears after an expensive folding step. Geometry first also has one more benefit. You can hand the same backbone to a sequence designer many times and keep whichever attempt validates.

The 2024 Nobel Prize in Chemistry recognised both halves of this picture. One half went to David Baker for computational protein design. The other half went jointly to Demis Hassabis and John Jumper for protein structure prediction. The two halves are not independent. Design pipelines use a structure predictor as their in silico referee.

In silico means in a computer. The phrase was coined by analogy with in vitro (in glass) and in vivo (in a living body). A prediction judges the design long before anyone makes it in a lab. This referee role is why the rest of the course keeps coming back to AlphaFold2.

**Quiz:** You have a backbone with 120 residues and no sequence. How many continuous coordinates and how many discrete choices does the two-stage pipeline handle?
A. 120 discrete choices only; the backbone is discrete too
B. About 1440 coordinates for the backbone (4 atoms x 3 numbers x 120) and 120 choices out of 20 for the sequence
C. 120 coordinates and 120 choices, one of each per residue
D. 20 coordinates per residue and 4 choices per residue

*Answer:* B. About 1440 coordinates for the backbone (4 atoms x 3 numbers x 120) and 120 choices out of 20 for the sequence. Each of the 120 residues contributes four backbone atoms (N, CA, C, O). Each atom has 3 coordinates, which gives roughly 1440 continuous numbers. The sequence is a separate object: one choice among 20 amino acids at each of the 120 positions.

**Quiz:** Why does the many-to-one map from sequence to structure help a design pipeline?
A. It means each backbone has exactly one correct sequence, so the search is easy
B. It means structure prediction is impossible, so designs must be tested in the lab
C. It means many sequences fold to nearly the same backbone, so you can sample several per backbone and keep the ones that validate
D. It means the backbone can be ignored once the sequence is chosen

*Answer:* C. It means many sequences fold to nearly the same backbone, so you can sample several per backbone and keep the ones that validate. Many sequences map to nearly the same fold. That redundancy makes a sensible strategy possible: sample 8 (or 100) sequences per backbone and filter them. You do not need to find the one true sequence.

## Lesson 2: A residue is a rigid frame: rotation plus translation

Raw atom coordinates waste most of the structure of a backbone. Bond lengths and bond angles inside one residue barely change. The N to CA distance is about 1.46 Angstrom, and the CA to C distance is about 1.52 Angstrom. These values hold in every residue of every protein. So the N, CA, C triangle of a residue is effectively **rigid**. Only two things differ between residues: where that rigid triangle sits and which way it points.

So we represent each residue by a **frame**: a translation and a rotation.

- The translation $x \in \mathbb{R}^3$ is the CA position.
- The rotation $R \in SO(3)$ is a 3 by 3 matrix with orthonormal columns and determinant +1. It gives the orientation of the residue's local axes in the global coordinate system.

$SO(3)$ is the standard name for that set of matrices: the special orthogonal group in three dimensions. Orthogonal is the condition that the columns are unit length and mutually perpendicular. That condition is exactly what makes the matrix preserve lengths and angles. Special picks out determinant +1 rather than -1, which rules out mirror images.

Mirror images matter here. The mirror image of a protein is a different molecule, so a frame must never reflect. A frame maps the residue's fixed local atom positions to real-world positions.

$$
T \cdot a = R\,a + x, \qquad R \in SO(3), \; x \in \mathbb{R}^3
$$
*A frame T is an element of SE(3), the special Euclidean group: every rotation paired with every translation. These are all the motions that neither stretch nor reflect. A backbone of N residues is N frames, a point in SE(3) to the power N. RFdiffusion and FrameDiff diffuse that object.*

How do you get $R$ from the three atoms? Use **Gram-Schmidt**, the standard recipe for turning two independent vectors into an orthonormal basis:

1. Take the two bond vectors out of CA.
2. Make the first one a unit vector.
3. Remove the component along the first vector from the second vector.
4. Normalise what is left.
5. Get the third axis as a cross product.

Below is the computation on one real set of coordinates. We use residue 2 of a toy 3-residue backbone. Its CA atoms are at (0.00, 0.00, 0.00), (3.80, 0.00, 0.00) and (5.70, 3.29, 0.00).

**Animation: Building one residue frame by Gram-Schmidt**
1. The two bond vectors out of CA. Their lengths are 1.523 and 1.463 Angstrom and the angle between them is 111.3 degrees, so they are independent but not orthogonal.
2. Normalise v1 to get the first axis e1. This fixes one direction of the local coordinate system.
3. Project v2 onto e1 and subtract. The leftover u is perpendicular to e1 by construction, which is the whole trick of Gram-Schmidt.
4. Normalise u to get e2, then take the cross product for e3. Three mutually orthogonal unit vectors.
5. Stack the axes as columns: R is orthonormal with det(R) = 1.0, a genuine rotation. Together with x = CA the residue's pose is 6 numbers of freedom, not 12 coordinates.

**Animation: The rotation matrix of residue 2, column by column**
1. Column e1 is the CA to C direction expressed in global coordinates. Reading a column tells you where a local axis points.
2. Column e2 is the in-plane direction towards N, after the e1 component was removed.
3. Column e3 is the normal of the N, CA, C plane. Its sign is fixed by the cross product order, which is why every model must agree on one convention.
4. All three columns together: each has unit length and any two are orthogonal, so R preserves distances and angles. Nine stored numbers, three degrees of freedom.

Why use frames? There are three reasons.

- **Correct degrees of freedom.** A frame uses six numbers per residue instead of twelve. Bond lengths can never come out wrong, because they live in the fixed local geometry.
- **A place to put noise.** Translations live in $\mathbb{R}^3$, where Gaussian noise is natural. Rotations live on the curved manifold $SO(3)$, which needs its own noise process (next lesson).

  A manifold is a set that looks flat if you zoom in close enough but curves globally, like the surface of the earth. The nine entries of $R$ are not free. They obey six equations: three unit lengths and three orthogonality conditions. So the rotations form a curved three-dimensional surface inside nine-dimensional space, and noise must stay on that surface.

- **Equivariance.** Suppose you rotate and translate the whole protein. Then every frame transforms the same way. So a network built on frames can respect that symmetry by design, instead of learning it from data. Equivariant means that transforming the input transforms the output the same way. Invariant would mean that the output does not move at all.

FrameDiff (Yim et al., 2023) makes the frame view explicit. It builds a diffusion on SE(3) to the power N. The metric of that diffusion is the sum of the $SO(3)$ and the $\mathbb{R}^3$ metrics. A metric is the rule that says how far apart two points are. When you add the two rules, orientation distance and position distance sit on separate axes and never mix. That separation lets the model noise, and denoise, the two halves of a frame independently.

> **warn:** A frame is not a whole residue. The side chain is missing entirely. Even the backbone O comes afterwards: a torsion angle places it. A torsion angle is the amount of twist about one bond. You read it as the angle between the two planes through four consecutive atoms. Once N, CA and C have their positions, one such number is enough to place the O.
> 
> A generated backbone is a scaffold, not a protein. It has no chemistry until someone designs a sequence for it.

**Quiz:** You rotate an entire generated protein by 90 degrees about the z axis. What happens to the frames?
A. Every frame's rotation is left-multiplied by the same rotation and every translation is rotated; the protein is unchanged in substance
B. Only the translations change; the rotations are stored in local coordinates and are unaffected
C. Only the rotations change; CA positions are absolute and never move
D. The frames become invalid because the columns of R are no longer orthonormal

*Answer:* A. Every frame's rotation is left-multiplied by the same rotation and every translation is rotated; the protein is unchanged in substance. A global rigid motion acts on every frame in the same way. Each R becomes (global R) times R. Each x becomes (global R) x plus the translation. The protein itself is the same object. An SE(3) model respects exactly this symmetry by design.

**Quiz:** Gram-Schmidt subtracts the e1 component from the CA to N vector before normalising. What goes wrong if you skip the subtraction and only normalise both bond vectors?
A. The matrix would still be a rotation, since both vectors have unit length
B. The determinant would be negative instead of positive
C. The third axis would be undefined because the cross product of unit vectors is zero
D. The two columns would not be orthogonal (the bond angle is 111.3 degrees, not 90), so R would not be in SO(3) and would distort distances

*Answer:* D. The two columns would not be orthogonal (the bond angle is 111.3 degrees, not 90), so R would not be in SO(3) and would distort distances. Unit length is not enough: a rotation matrix needs orthogonal columns. The N-CA-C angle is about 111 degrees, so the two normalised bond vectors are not perpendicular. A matrix made from them would stretch and shear instead of rotate.

## Lesson 3: Noising frames: Gaussians on positions, IGSO(3) on orientations

Recall the one idea from the prerequisite course. A forward process destroys data into a simple distribution. A network learns to run time backwards, either as a score or as a velocity field. The score is the gradient of the log density of the noised data. It is a vector at every point that says which way to move to make clean-looking data more likely.

Here the data point is not an image. It is a list of N frames. So the forward process has to corrupt translations and rotations at the same time, and each needs its own kind of noise.

**Translations are easy.** They live in $\mathbb{R}^3$, so we use the usual variance-preserving process $dx = -\tfrac{1}{2} x \, dt + dB$. Its marginal at time t is a scaled sample plus Gaussian noise.

There is one subtlety. No probability measure on $\mathbb{R}^3$ is invariant to global translation. So FrameDiff removes the centre of mass of the translations and diffuses the centred coordinates. Without that step, the model would have to learn that a protein shifted by 100 Angstrom is the same protein.

Two terms in that line need explaining. $dB$ is the increment of Brownian motion. Over a time step $dt$, the point takes a random Gaussian kick of variance $dt$. So the process is a steady pull towards the origin plus a constant drizzle of noise.

Solving the process gives the formula below. The formula shrinks the clean position by $e^{-t/2}$ and adds Gaussian noise of standard deviation $\sqrt{1 - e^{-t}}$. At t = 0.1, that is a scale of 0.951 and a noise std of 0.308. The name variance preserving comes straight from those two numbers, since $(e^{-t/2})^2 + (1 - e^{-t}) = 1$. If the data starts with unit variance, the noised data has unit variance at every t. So the network always sees inputs on the same scale.

$$
x^{(t)} = e^{-t/2} x^{(0)} + \sqrt{1 - e^{-t}}\; z, \qquad z \sim \mathcal{N}(0, I_3)
$$
*At t = 0.1 the scale is 0.951 and the noise std is 0.308. At t = 1.0 the scale is 0.607 and the noise std is 0.795. Translations are in Angstrom, so by t = 1 the noise is comparable to a bond length.*

Below are the three CA atoms of the toy backbone. We noise them with one fixed draw of standard normals at two noise scales. Watch the CA to CA distances. In any real protein, they should stay near 3.80 Angstrom.

**Animation: The same Gaussian draw at two noise scales**
1. The clean backbone: three CA atoms, consecutive ones 3.80 Angstrom apart, which is what a trans peptide bond enforces.
2. One fixed draw of three standard normal vectors, one per residue. These same numbers are reused at both noise scales so the comparison is apples to apples.
3. Noise scale 1.0 Angstrom. The chain is still recognisable but residue 3 has drifted: the second CA-CA distance is 5.79 Angstrom, chemically impossible. Local geometry breaks first.
4. Noise scale 5.0 Angstrom. Distances of 4.41 and 14.35 Angstrom: the chain is gone and only a cloud of points is left. This is the regime the reverse process starts from.

**Rotations are the interesting half.** You cannot add a Gaussian to a rotation matrix, because the result is not orthonormal. Instead, run Brownian motion on the manifold $SO(3)$ itself. This walk uses the same tiny-random-step limit as on a line. The difference is that every step is a small rotation about a randomly chosen axis. So the walk can never leave the set of rotations.

The transition density of this walk has a name: **IGSO(3)** (isotropic Gaussian on SO(3)). It depends only on the rotation angle $\omega$ between the start and the end rotation. One angle is enough because of Euler's theorem: any rotation is a turn by some angle about some axis. Compose the inverse of the start rotation with the end rotation, and you get one axis and one angle. Isotropic means the axis is uniform, so only the angle carries information.

FrameDiff gives that density as a heat-kernel series and truncates the sum numerically. The name heat kernel comes from the forward process, which obeys the heat equation on $SO(3)$. Probability spreads out in the same way as heat spreads through a solid.

The solution splits into modes indexed by $\ell$. Their amplitudes decay as $e^{-\ell(\ell+1)t/2}$. So high modes die away very fast, and a few thousand terms are exact for any practical purpose.

Here $\ell$ is a whole number that labels a mode, the way the order of a Fourier term labels how many wiggles it has. The value $\ell = 0$ is the flat, uniform mode. Larger $\ell$ carries finer angular detail.

The exponential says how much of a mode survives to time t. The exponent grows like $\ell^2$, so the finest detail disappears first. That loss of fine detail first is what smoothing by diffusion means.

$$
f(\omega, t) = \sum_{\ell = 0}^{\infty} (2\ell + 1)\, e^{-\ell(\ell+1)t/2}\; \frac{\sin\!\left(\left(\ell + \tfrac{1}{2}\right)\omega\right)}{\sin(\omega/2)}
$$
*The density of the angle itself is this f times the uniform (Haar) angle density $(1 - \cos\omega)/\pi$. We sum 3000 terms. The mean rotation angle is then 20.4 degrees at t = 0.05 and 40.5 at t = 0.2. The mean is 87.2 at t = 1.0 and 124.5 at t = 4.0.*

Two limits make IGSO(3) intuitive, and the figure below shows both.

- **Small t**: the rotation barely moves, so the manifold looks flat near the start. IGSO(3) is then close to an isotropic Gaussian in the axis-angle tangent space. The angle follows a Maxwell density with scale about $\sqrt{t}$. Numerically, the two densities differ by an L1 distance of only 0.015 at t = 0.2.
- **Large t**: all orientation information is gone. IGSO(3) approaches the uniform distribution on $SO(3)$. The angle density of that distribution is $(1 - \cos\omega)/\pi$, with mean angle 126.5 degrees. At t = 4.0, the L1 distance to uniform is already 0.045.

Here are three phrases from those bullets, and where the numbers come from.

- **Axis-angle tangent space.** Write a small rotation as one 3-vector: its axis times its angle. Near the identity, that description is almost exact. So flat $\mathbb{R}^3$ replaces the curved manifold, and the noise is an ordinary Gaussian there.
- **Maxwell density.** The length of an isotropic 3D Gaussian vector follows $\sqrt{2/\pi}\,\omega^2 e^{-\omega^2/(2s^2)}/s^3$. The $\omega^2$ factor is pure geometry. A thin shell at radius $\omega$ has area proportional to $\omega^2$. So big angles have more room, even though each single direction is less likely.
- **L1 distance.** The integral of the absolute difference of two densities. It is 0 for identical densities and at most 2 for densities that never overlap. So 0.015 means the two curves are nearly the same function.

The uniform mean angle of 126.5 degrees is not a measured value either. To get it, integrate the angle against the Haar angle density: $\int_0^{\pi} \omega (1 - \cos\omega)/\pi \, d\omega = \pi/2 + 2/\pi = 2.207$ radians, which is 126.5 degrees. Haar is the one measure on $SO(3)$ that does not change when you rotate everything. That property is what uniform has to mean on a group of rotations.

**Animation: How the rotation angle spreads out as noise grows**
1. s = 0.45, about t = 0.2. Orientations have drifted by a mean of 40.5 degrees: the structure is perturbed but its fold is still readable.
2. s = 1.0, about t = 1.0. Mean angle 87.2 degrees. The Maxwell approximation is starting to leave the valid angle range, which is why the exact series is needed here.
3. s = 2.0, about t = 4.0. The exact IGSO(3) density has flattened onto the uniform curve, mean angle 124.5 against the uniform limit of 126.5, but the plotted Maxwell stand-in has broken down: only 52 percent of its mass is still below pi.

**Predict:** The reverse process has to undo both noises. At low noise, which do you think is harder for the network to get right: the translations or the rotations?

*Answer:* Rotations, and the figure above shows why. At small t, translations have moved by a fraction of an Angstrom. But a mean orientation drift of 40 degrees already scrambles which way each residue's side chain would point. Side-chain packing is what makes a fold real.

This is also why the loss matters. RFdiffusion trains with a plain mean squared error between predicted and true frames, with no alignment. It does not use FAPE (frame aligned point error), the structure prediction loss. FAPE measures deviations inside every residue's own local frame, so it ignores the global pose. RFdiffusion uses the plain loss so that the predicted global frame stays consistent from one timestep to the next.

**The denoiser.** RFdiffusion (Watson et al., Nature 2023) does not train a network from scratch. It starts from the pretrained RoseTTAFold structure prediction network. RoseTTAFold is a predictor from the Baker lab that reasons over sequence, residue-pair and 3D coordinate information at once. RFdiffusion changes it minimally, so that its main input is the noised frames rather than a sequence.

Then RFdiffusion fine-tunes the network to predict the denoised structure. Fine-tuning from pretrained weights worked far better than training the same architecture from scratch for the same time.

Training noises real structures from the Protein Data Bank (PDB) for up to 200 steps. The PDB is the public archive of experimentally solved structures. Generation typically runs 200 steps. The paper reports that far fewer, around 15, can be enough for 100-residue designs.

The figure below uses one more term. Recycling in AlphaFold2 means running the whole network a few times and feeding its own output back in as an extra input. Self-conditioning is that same trick applied across diffusion steps.

**Animation: One reverse step, plus self-conditioning**
1. Sampling starts from random frames: translations from a Gaussian, rotations uniform on SO(3).
2. The network predicts the fully denoised structure in one shot. The sampler does not keep that prediction; it takes a partial step towards it and re-noises to the next lower timestep.
3. Self-conditioning: the previous x0 prediction is fed back as a template input, an idea taken from AlphaFold2 recycling. RFdiffusion reports that it substantially improved in silico benchmark performance.
4. After the last step the x0 prediction is the backbone. It still has no sequence: that is the next lesson.

Three closely related models are worth knowing, because they isolate what is doing the work.

- **FrameDiff** (Yim et al., 2023) learns the SE(3) score from scratch, with no pretrained structure predictor. It still generates designable backbones of up to 500 amino acids. Designable means that a predictor expects a sequence designed for the backbone to fold back to it. The next lesson covers that test. So the frame diffusion formulation itself does much of the work.
- **FrameFlow** (Yim et al., 2023) replaces the diffusion with flow matching on SE(3). It uses the same frames, but learns a vector field instead of a score. It reports about five times fewer sampling steps and roughly twofold better designability than FrameDiff.

- **Chroma** (Ingraham et al., Nature 2023) chooses a different forward process. Its noise is correlated and respects polymer statistics. So its noised structures look like collapsed random polymers with chain and radius-of-gyration constraints, not independent point clouds. The radius of gyration is the root mean square distance of the atoms from the centre of the chain. It measures compactness.

**Quiz:** Why does the rotation part of the forward process use IGSO(3) instead of adding Gaussian noise to the nine entries of R?
A. IGSO(3) is faster to sample than a Gaussian
B. Because a Gaussian perturbation of the nine entries leaves a matrix that is not orthonormal, so it is not a rotation at all
C. Because rotations have nine degrees of freedom and Gaussians only model three
D. Because the loss must be invariant to global rotation

*Answer:* B. Because a Gaussian perturbation of the nine entries leaves a matrix that is not orthonormal, so it is not a rotation at all. SO(3) is a curved manifold inside 9-dimensional space. Independent Gaussian noise on the entries leaves the manifold. The columns stop being orthonormal, and the determinant stops being 1. IGSO(3) is the transition density of a Brownian motion that stays on the manifold.

**Quiz:** At the start of sampling, what is the distribution of a residue's orientation?
A. The orientation of the nearest residue in the training set
B. Close to uniform on SO(3): all orientations equally likely, mean pairwise angle about 126.5 degrees
C. Identity, because the noise schedule starts from the identity rotation
D. A Maxwell density with scale 0.45 radians

*Answer:* B. Close to uniform on SO(3): all orientations equally likely, mean pairwise angle about 126.5 degrees. The large-t limit of IGSO(3) is the uniform (Haar) measure on SO(3). The computed mean angle at t = 4.0 is 124.5 degrees. That value is already within 2 degrees of the uniform limit of 126.5. The L1 distance between the two densities is 0.045.

## Lesson 4: Sequence design, then the self-consistency check

A backbone is a hypothesis. To test it, you need a sequence. The standard tool for that job is **ProteinMPNN** (Dauparas et al., Science 2022).

MPNN stands for message passing neural network. The residues are the nodes of a graph, and each node holds a vector. On every layer, a node collects messages computed from its neighbours and from the geometry between them. Then the node updates itself. After a few rounds, each node vector summarises its local backbone neighbourhood. That summary is what you need to pick an amino acid for that position.

ProteinMPNN is such a network over the residues, with 3 encoder and 3 decoder layers and 128 hidden dimensions. Its input features are distances between the backbone N, CA, C, O atoms and a virtual CB. CB is the first side-chain carbon, placed from the backbone atoms.

ProteinMPNN writes the sequence autoregressively: one position at a time, with each choice conditioned on the positions already written. But it samples the decoding order randomly from all permutations, instead of a fixed left to right order. So you can fix any subset of positions and let the network fill the rest.

You need two terms before the numbers. The native sequence is the natural sequence of the protein that a test backbone came from. So recovery is the fraction of positions where a design happens to agree with nature. Rosetta is the Baker lab's older, physics-based design software. It scores a candidate sequence on a fixed backbone with an energy function. Then it searches for a low-energy sequence.

The headline number: on a test set of 402 monomer backbones, ProteinMPNN recovered 52.4 percent of the native sequence. The physics-based Rosetta protocol recovered 32.9 percent. Median recovery was 52 percent for monomers, 55 percent for homomers and 51 percent for heteromers.

- A monomer is a single chain working alone.
- A homomer is an assembly of several copies of the same chain.
- A heteromer is an assembly of different chains.
- Oligomer is the general word for such an assembly.

Experimentally, ProteinMPNN redesigned 96 previously insoluble designs made by hallucination, and 73 became soluble proteins. Hallucination here is an older design method:

1. Give a structure predictor a random sequence.
2. Nudge the sequence until the predicted structure looks like a confident, well-folded protein.

The redesigns came out with a median yield of 247 mg per litre, against 9 mg per litre for the originals.

> **warn:** Sequence recovery is a proxy, not a goal. A design that recovers 100 percent of a natural sequence has designed nothing new. A design that recovers 30 percent may fold perfectly well. Recovery is useful only because it correlates with getting the physics right. The real test is whether the designed sequence folds back to the backbone you asked for.

That test is **self-consistency**. Take the designed sequence and predict its structure with AlphaFold2 (AF2). Then measure how far the prediction is from the backbone you generated.

AF2 normally gets a multiple sequence alignment, or MSA. An MSA is a stack of evolutionarily related natural sequences, lined up column by column. It helps because two columns that mutate together usually sit close together in 3D. RFdiffusion runs AF2 on the single sequence with no MSA. So the prediction cannot lean on homologues, the natural relatives of a protein.

The distance measure is **RMSD** over CA atoms: root mean square deviation. Pair the matched CA atoms and square the distance in each pair. Average over residues and take the square root. So the answer is in Angstrom, and one badly placed residue counts quadratically.

Two structures can sit anywhere in space, so the comparison must first minimise over rigid motions. The version we use here has its own name: **scRMSD**, or self-consistency RMSD. It measures the design against the prediction of its own designed sequence.

$$
\mathrm{scRMSD} = \min_{R \in SO(3),\, x \in \mathbb{R}^3} \sqrt{\frac{1}{n} \sum_{i=1}^{n} \lVert R p_i + x - q_i \rVert^2}
$$
*In words: slide and turn the prediction until it sits on the design as well as it can. Then take the square root of the mean squared distance between matched CA atoms. p are the designed coordinates and q the predicted ones. The best R and x have a closed form.*

That closed form is the **Kabsch procedure**, and the trace below runs it.

1. Centre both sets on their centroids. This step handles the translation exactly.
2. Build the 3 by 3 cross-covariance $H = X^{\top} Y$. It is the sum over residues of the outer product of the two centred coordinate vectors. It records how strongly each axis of one structure aligns with each axis of the other.
3. Take the singular value decomposition (SVD) of $H$. The SVD factors $H$ into a rotation, a scaling and a rotation. The two rotations combine into the single rotation that maximises the overlap.
4. Do a last determinant check. If the answer came out as a mirror image instead of a rotation, flip the smallest singular direction.

**Animation: Kabsch alignment and scRMSD, step by step**
1. Compare the raw coordinate lists and you get 9.431 Angstrom, which says nothing: the prediction is simply sitting somewhere else in space.
2. Subtract the centroids. This removes the translation exactly: the optimal x is always the one that matches the two centres of mass.
3. Build the 3 by 3 cross-covariance H and take its SVD. The designed backbone is exactly flat (every z is 0), which is why the third singular value is exactly 0, and the first singular value dominates the other two.
4. The determinant sign guards against a reflection. Here d = +1, so no correction is needed; if it were negative, the last singular direction is flipped to keep R a rotation rather than a mirror.
5. Rotate and measure. Per-atom deviations of 0.258, 0.156, 0.266 and 0.417 Angstrom give a squared-deviation sum of 0.336 and scRMSD = 0.29 Angstrom. The same two structures that looked 9.4 apart agree to a third of an Angstrom.

> **key:** In this field, every structural comparison happens after optimal superposition. A reported RMSD of 1.4 Angstrom always means 1.4 after Kabsch alignment. The unaligned number is meaningless, because it depends on where someone happened to write down the coordinates.

Now do the scRMSD computation for every sequence of a backbone. The figure below takes one toy 8-residue backbone. It generates 8 perturbed stand-ins for AF2 predictions, with growing error. Then it computes scRMSD for each one with the procedure above.

This figure is a simplified model of the real spread. Real predictions are not random perturbations. But the shape of the outcome is what the real pipeline sees: a few good sequences and several bad ones.

**Animation: scRMSD of 8 designed sequences for one backbone**
1. Eight sequences, eight structure predictions, eight scRMSD values computed by Kabsch alignment: 0.33, 0.48, 0.93, 1.32, 2.25, 3.65, 4.01 and 4.78 Angstrom.
2. Apply the designability cutoff of 2 Angstrom. Four of the eight sequences pass and four do not, which is normal; this is why a single sequence per backbone is a weak test.
3. The backbone is scored by its best sequence, 0.33 Angstrom here, so this backbone counts as designable. The other seven results are discarded.

The thresholds below use two abbreviations. TM in TM-score is short for template modelling. Zhang and Skolnick introduced TM-score to score how well one structure serves as a template for another.

ESM in ESM-2 is short for Evolutionary Scale Modeling. ESM-2 is a protein language model. It trains the way a text language model does: it hides tokens in a sequence and learns to predict them. The difference is that the vocabulary is the 20 amino acids, and the corpus is millions of natural protein sequences. The model learns which residues co-vary at which positions. A multiple sequence alignment carries the same signal, so ESMFold can fold a single sequence with no alignment at all.

Here are the actual thresholds used in the literature.

**FrameDiff** and most follow-up work call a backbone designable if $\mathrm{scRMSD} < 2$ Angstrom. They say explicitly that this filter is stricter than the scTM > 0.5 criterion that Chroma used. The scTM score is the same self-consistency comparison, scored by TM-score instead of RMSD.

TM-score runs from 0 to 1. It weights each residue pair so that far-apart outliers cannot dominate. It also divides by a length term, so unlike RMSD it is comparable across proteins of different size. Above about 0.5, two structures generally count as sharing a fold.

FrameDiff measures designability with ESMFold. ESMFold is a predictor that folds a single sequence with no alignment, using the ESM-2 protein language model. It is fast enough to screen hundreds of designs.

RFdiffusion typically designs **eight ProteinMPNN sequences per backbone**. It scores the backbone by the best of them.

First, one phrase. A functional site is the handful of residues that do the actual chemistry or binding. Designers usually copy it from a natural protein. To scaffold a functional site means to build a new backbone around it. The new backbone must hold those residues in exactly the requested arrangement.

**RFdiffusion** counts a design as an in silico success when AF2, run from a single sequence, meets three conditions:

- its mean predicted aligned error is below 5
- it lies within 2 Angstrom backbone RMSD of the design
- it lies within 1 Angstrom on any scaffolded functional site

For oligomers, the extended data uses mean **pLDDT** above 80. Both of those measures are AF2 grading itself.

Predicted aligned error, or pAE, is the error in Angstrom that AF2 expects in the position of one residue. That error assumes you superimpose the prediction and the true structure on another residue. A mean below 5 says AF2 believes the parts of the design sit correctly relative to each other, not merely tidy locally.

**pLDDT** is AF2's predicted local distance difference test. It is a per-residue self-estimate of accuracy on the lDDT scale.

lDDT scores a structure with no superposition at all. For each atom, it looks at the distances to nearby atoms in the reference. It counts the fraction of those distances that stay within set tolerances. So lDDT does not punish a wrongly hinged domain twice over. pLDDT tracks true accuracy closely: the AlphaFold2 paper fits lDDT-CA = 0.997 pLDDT minus 1.17.

> **warn:** Self-consistency grades a generator with a predictor trained on natural proteins. Both can be wrong in the same direction. If AF2 loves a design, that does not prove the design folds. The design has passed one cheap filter. Everything after this point costs money and weeks.

**Quiz:** A design has scRMSD of 0.29 Angstrom and mean pLDDT of 42. What is the sensible reading?
A. Designable and high confidence: low RMSD plus any pLDDT is enough
B. The pLDDT is irrelevant once scRMSD is below 2 Angstrom
C. Contradictory: the prediction matches the target shape, but the predictor does not trust its own answer, so you should not trust the design either
D. The scRMSD must have been computed without alignment

*Answer:* C. Contradictory: the prediction matches the target shape, but the predictor does not trust its own answer, so you should not trust the design either. The two numbers measure different things. scRMSD says the predicted shape matches the requested shape. pLDDT says how much AF2 trusts that prediction. A low-confidence prediction that happens to match is weak evidence. So pipelines filter on confidence as well as on RMSD: mean pLDDT above 80 for oligomers, and mean pAE below 5.

**Quiz:** Why does RFdiffusion run AlphaFold2 on the single designed sequence, with no multiple sequence alignment?
A. A designed sequence has no natural homologues, so an MSA would either be empty or misleading; single-sequence prediction is also the harder, more honest test
B. Because AF2 is faster without an MSA and the pipeline needs throughput
C. Because MSAs are only used for membrane proteins
D. Because the sequence is already known to be correct, so extra evidence would bias the result

*Answer:* A. A designed sequence has no natural homologues, so an MSA would either be empty or misleading; single-sequence prediction is also the harder, more honest test. A de novo design is not a member of any natural protein family. De novo means from new: not built from any natural protein. So there is nothing meaningful to align it to. With single-sequence prediction, the model must also fold the design from its own learned physics. That test is stricter than letting the model copy a homologue.

## Lesson 5: The funnel: from 100 backbones to a binder that works

Put the pieces together, and a protein design campaign is a funnel. Each stage is cheap relative to the next. So the point of each filter is to avoid paying for the stage after it. The counts below are illustrative. We chose them to match published rates, and they are not measurements from a single run.

The last stages use lab vocabulary, so here it is once.

- A **binder** is a designed protein whose job is to stick to a chosen target molecule. **Hotspot residues** are the few positions on the target that the designer tells the generator to build against. They turn a shape goal into a binding goal.
- To **express** a design is to put its gene into cells and let the cells make the protein. An **assay** is the measurement that follows. It asks whether the purified protein binds the target. A **positive control** is a known binder measured alongside. With it, you can report a design as a fraction of a response that is known to be real.
- **Affinity** is how tightly a binder binds. You quote it as a dissociation constant: the target concentration at which half the target is occupied. Lower is tighter. 30 nM means 30 nanomolar, 30 billionths of a mole per litre, which is a respectable binder.

**Animation: The design funnel with illustrative counts**
1. Stage 1: 200 steps of frame diffusion per backbone, repeated 100 times. Pure GPU time, no lab cost.
2. Stage 2: eight ProteinMPNN sequences per backbone. Sequence design is cheap, so you take many shots per scaffold.
3. Stage 3: one AlphaFold2 prediction per sequence, 800 in total. This is the expensive in silico step and it is still far cheaper than ordering genes.
4. Stage 4: score each backbone by its best sequence and keep those under 2 Angstrom scRMSD. At FrameDiff's 28 percent designability, which it measured with ESMFold rather than AF2, that leaves 28 of 100 backbones.
5. Stage 5: only the survivors become DNA, protein and assays. RFdiffusion tested on the order of 95 designs per target across five targets and found binders for all five.

Why eight sequences and not one? Suppose a single sequence passes the 2 Angstrom filter with probability p, independently of the others. Then:

- one sequence fails with probability $1-p$
- all M fail with probability $(1-p)^M$
- the backbone passes if any one of them succeeds, with probability $1 - (1-p)^M$

Now run the formula backwards from the measurement. FrameDiff reports 28 percent of backbones designable at M = 8. So $(1-p)^8 = 0.72$, which gives $1-p = 0.72^{1/8} = 0.960$ and p = 0.040. A single sequence would pass only 4 percent of the time. So best-of-8 is a sevenfold improvement (0.28 divided by 0.040), for eight times the cheap prediction cost.

**Animation: Best-of-M, if sequences were independent**
1. With p = 0.040 the independent model reproduces the measured 28 percent at M = 8 by construction, and predicts 15 percent at M = 4 and 48 percent at M = 16.
2. The model then predicts 98 percent at M = 100. FrameDiff measured 40 percent. The gap is the whole lesson: the eight sequences for one backbone are highly correlated, so a backbone that is geometrically bad stays bad no matter how many sequences you try.
3. Raising p to 0.10 (a better generator, not more sampling) lifts the M = 8 curve to 57 percent. Improving the backbone generator beats increasing M once M is past a handful.

> **key:** More sampling buys you less than independence suggests. Sequence sampling cannot rescue an undesignable backbone. So the backbone papers compete on the designability of the generator, measured at a fixed small M.

What came out of the lab, from the RFdiffusion paper:

- **Binder design.** RFdiffusion conditioned on hotspot residues of a target. Overall, 19 percent of designs bound at or above half the maximal response of the positive control. The team tested on the order of 95 designs per target and found binders for all five targets. The best anti-HA and anti-IL-7Ra binders had affinities around 30 nM. The authors describe this result as roughly two orders of magnitude better than their previous Rosetta-based pipeline.
- **Motif scaffolding.** Given functional site coordinates to build around, RFdiffusion solved 23 of 25 benchmark problems. Hallucination solved 15, and RFjoint inpainting solved 19.
- **Fold conditioning.** In silico success rates were 42.5 percent for TIM barrels and 54.1 percent for NTF2 folds.
- **Metal-binding assemblies.** Of 36 designs tested by calorimetry, 18 bound nickel. Their dissociation constants ranged from low nanomolar to low micromolar.

That list uses three names.

- HA is hemagglutinin, the protein that studs the surface of an influenza virus. It lets the virus latch onto a cell. The target here is the H1 version. An anti-HA binder is a designed protein that sticks to HA.
- IL-7Ra is the alpha chain of the receptor for interleukin-7. Interleukin-7 is a signalling protein involved in the development and survival of T cells. That role is why its receptor is of interest as a drug target.
- RFjoint inpainting is the previous method from the same lab. It is a RoseTTAFold network, fine-tuned so that you can hand it a partial structure and sequence. The network then fills in the rest in one forward pass, the way image inpainting fills a hole. RFjoint inpainting is the baseline for RFdiffusion here.

There is one unit as well. A micromolar dissociation constant is a millionth of a mole per litre. That is a thousand times weaker than the nanomolar figures above.

The fold names in that list come from two shapes that a stretch of backbone can settle into. Hydrogen bonds between main-chain N-H and C=O groups hold each shape in place. Together, the two shapes form the secondary structure: the layer between the sequence and the overall shape.

- An **alpha helix** is the chain coiled into a rod, with about 3.6 residues per turn. Each residue forms a hydrogen bond with the one four positions further along. The side chains point outwards.
- A **beta strand** is a nearly straight, extended stretch. Strands work in groups. Several lie side by side and hydrogen bond across to their neighbours. The flat or curved surface they make is a **beta sheet**.

A fold is which helices and strands a protein has, and how they sit in space. Its topology is the order they come in along the chain, and which one packs against which. Packing means that their side chains interlock with almost no empty space left between them.

Two of those names are folds, not methods. A TIM barrel takes its name from triose-phosphate isomerase. It is eight parallel beta strands alternating with eight helices. An NTF2-like fold takes its name from nuclear transport factor 2. It is a curved beta sheet that a few helices close into a cone with a pocket inside.

Both are common natural shapes. They serve as hard targets here, because the generator must hit a fixed topology, not only produce something foldable. Calorimetry, the metal-binding test, measures the heat released or absorbed as the metal binds. So it detects binding with no label or tag attached to either side.

**Animation: Motif scaffolding benchmark: problems solved out of 25**
1. The 25-problem motif scaffolding benchmark from the RFdiffusion paper: 23 solved, against 15 for hallucination and 19 for inpainting. Scaffolding matters most in practice, since a functional site usually exists already and only needs a protein built around it.

Where the approach still breaks, honestly:

- **The representation omits things.** Frames carry no side chains, no ligands, no water and no dynamics. A ligand is any small molecule or ion that binds to a protein, like the nickel above or a drug. A backbone can be designable and still bind nothing. Function lives in chemistry that the generator never saw.
- **In silico success is not lab success.** The filters are a predictor grading a generator. A 19 percent binder success rate means that roughly four in five designs that passed every computational filter still failed.
- **Designs are idealised.** Generated structures favour clean, well-packed, mostly idealised topologies, similar to what designers already trusted. This bias is partly why they express and fold well, and partly a limit on novelty.
- **Sampling costs real compute.** Each backbone needs two hundred passes of a network the size of a structure predictor. Multiply that by hundreds of backbones. That cost is why the roughly fivefold reduction in sampling steps in FrameFlow matters.

**Quiz:** Your generator produces 100 backbones with 8 sequences each, and 0 backbones pass the 2 Angstrom filter. Which change is most likely to help?
A. Raise the scRMSD threshold to 5 Angstrom so some designs pass
B. Fix the backbone generator: a correlated-failure pattern across all 8 sequences points at the geometry, not the sequence design
C. Sample 100 sequences per backbone instead of 8
D. Switch AF2 from single-sequence to full MSA mode so predictions improve

*Answer:* B. Fix the backbone generator: a correlated-failure pattern across all 8 sequences points at the geometry, not the sequence design. Sequences for one backbone are strongly correlated. So a uniform failure across all 8 is evidence about the backbones. The measured rise from 28 percent at M = 8 to only 40 percent at M = 100 shows how little extra sampling buys. A relaxed threshold or an MSA for AF2 hides the problem instead of fixing it.

**Quiz:** RFdiffusion starts from pretrained RoseTTAFold weights, not a fresh network. What does the paper report about that choice?
A. It made no difference once self-conditioning was added
B. It was needed only for the symmetric oligomer task
C. Fine-tuning from the pretrained structure prediction weights worked far better than training the same architecture from scratch for the same time
D. It was done to avoid licensing the PDB training data

*Answer:* C. Fine-tuning from the pretrained structure prediction weights worked far better than training the same architecture from scratch for the same time. The paper reports that fine-tuning the pretrained RoseTTAFold network substantially outperformed training from untrained weights for an equivalent period. The denoiser maps a corrupted structure to a plausible one. That job overlaps heavily with what a structure predictor already knows. FrameDiff then showed that a from-scratch SE(3) model can also work. So pretraining is helpful rather than strictly necessary.

**Quiz:** Which statement about the two-stage pipeline is correct?
A. The backbone generator and the sequence designer are trained jointly, end to end, on experimental binding data
B. ProteinMPNN generates the backbone and RFdiffusion assigns the sequence
C. AlphaFold2 is used to generate candidate backbones, and RFdiffusion filters them
D. The backbone generator never sees a sequence, the sequence designer never changes the backbone, and a structure predictor is the referee between them

*Answer:* D. The backbone generator never sees a sequence, the sequence designer never changes the backbone, and a structure predictor is the referee between them. The three models are trained separately and composed at inference. RFdiffusion places frames with no sequence. ProteinMPNN writes a sequence for fixed backbone coordinates. AF2 or ESMFold judges whether the sequence folds back to the backbone. Nothing in the loop trains on the assay results.

## Sources

- [Watson et al., De novo design of protein structure and function with RFdiffusion, Nature 2023](https://www.nature.com/articles/s41586-023-06415-8)
- [RFdiffusion, full text (PMC)](https://pmc.ncbi.nlm.nih.gov/articles/PMC10468394/)
- [RFdiffusion source code](https://github.com/RosettaCommons/RFdiffusion)
- [Yim et al., SE(3) diffusion model with application to protein backbone generation (FrameDiff)](https://arxiv.org/abs/2302.02277)
- [Yim et al., Fast protein backbone generation with SE(3) flow matching (FrameFlow)](https://arxiv.org/abs/2310.05297)
- [Dauparas et al., Robust deep learning based protein sequence design using ProteinMPNN, Science 2022 (PMC)](https://pmc.ncbi.nlm.nih.gov/articles/PMC9997061/)
- [ProteinMPNN source code](https://github.com/dauparas/ProteinMPNN)
- [Jumper et al., Highly accurate protein structure prediction with AlphaFold, Nature 2021 (PMC)](https://pmc.ncbi.nlm.nih.gov/articles/PMC8371605/)
- [Ingraham et al., Illuminating protein space with a programmable generative model (Chroma), Nature 2023 (PMC)](https://pmc.ncbi.nlm.nih.gov/articles/PMC10686827/)
- [Press release: The Nobel Prize in Chemistry 2024](https://www.nobelprize.org/prizes/chemistry/2024/press-release/)

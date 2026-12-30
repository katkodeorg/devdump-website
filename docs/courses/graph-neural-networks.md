# Graph neural networks: message passing, GCN, GraphSAGE, GAT, limits

How neural networks learn on graphs: message passing, the GCN, GraphSAGE and GAT layers, what message passing cannot see (WL), over-smoothing, over-squashing, heterophily, and graph, link and recommender tasks.

ML foundations · Core · 17 lessons · about 200 minutes · https://devdump.katkode.com/courses/graph-neural-networks

Why it matters: Molecules, social graphs, recommendations and fraud detection are graph problems; message passing is the shared model.

Prerequisites: [Neural networks and backpropagation](https://devdump.katkode.com/courses/study-neural-networks-and-backpropagation.md), [Linear algebra intuition: vectors, dot products and matrices](https://devdump.katkode.com/courses/study-linear-algebra-intuition-vectors-matrices-dot-products.md)

## What you will learn

- Explain why graph layers must be permutation equivariant and how message passing achieves it
- Compute one GCN layer by hand, including self-loops and symmetric degree normalization
- Explain GCN as a low-pass filter on the graph Laplacian's spectrum and why deep stacks over-smooth
- Compare GCN, GraphSAGE, GAT and GATv2 and compute GraphSAGE sampling costs and GAT attention weights
- Use the Weisfeiler-Lehman test to explain which graphs message passing cannot tell apart, and why GIN sums
- Diagnose over-squashing and heterophily, and pick remedies such as master nodes or ego-neighbour separation
- Build graph-level, link prediction and recommender models with correct batching and leak-free evaluation

## Lesson 1: Why graph data needs its own kind of layer

Some data is a set of things plus the relationships between them. A molecule is atoms joined by bonds. A social network is people joined by friendships. A citation network is papers joined by citations. A **graph** stores exactly this: **nodes** (the things) and **edges** (the relationships). Two nodes joined by an edge are **neighbours**, and a node's **degree** is how many neighbours it has.

Take five people. A, B and C are all friends with each other, C also knows D, and D knows E. We want to guess something about E, say whether E will like a product. E's own profile helps, but so does what D likes, and, more weakly, what C likes.

**Animation: Three kinds of question you can ask about a graph**
1. The toy graph used throughout this course: a triangle A, B, C and a tail C, D, E. C has degree 3, E has degree 1.
2. Node-level task: predict a label for each node, such as the topic of a paper in a citation network or whether an account is fraudulent.
3. Edge-level task: predict whether an edge exists or will appear, such as "will B and D become friends" or "will this user click this item".
4. Graph-level task: predict one value for the whole graph, such as whether a molecule is toxic. Every node and edge can matter.

Why not just feed the graph to the networks you already know? A multilayer perceptron (MLP) needs a fixed-length input vector. The obvious encoding is the **adjacency matrix** $A$: entry $A_{ij} = 1$ if nodes $i$ and $j$ are joined, else 0. Flatten its 25 entries and feed them in.

The trouble is that node numbering is arbitrary. Nothing says A must be node 0. Five nodes can be numbered in 120 ways, and Cora, a standard citation graph with 2,708 papers, in about $10^{8122}$ ways. Each numbering gives a different matrix for the same graph.

**Animation: The same graph, two numberings, two different matrices**
1. Adjacency matrix with the order A, B, C, D, E. Row C has three ones: C's neighbours A, B and D.
2. Renumber the nodes in reverse (E becomes node 0, D node 1, and so on). The graph has not changed, but the matrix has: the ones moved.

We can measure the damage. Give an MLP's first unit a fixed random weight for each of the 25 entries. On the first numbering it outputs 2.1; on the reversed numbering it outputs 0.2. Same graph, different answer, and the network would have to see every numbering during training to learn they are equal.

Now try an operation that ignores numbering: give each node the value 1 to 5 in the order A to E, let every node add up its neighbours' values, then add over all nodes. Both numberings give 28, because sums do not care about order. That is the idea this course builds on.

A convolutional network (see the *Convolutional neural networks* course if you took it) solved a similar problem for images by sharing one small kernel across every position. But a pixel always has the same neighbours in the same places: one to the left, one above, and so on. A graph node can have 1 neighbour or 10,000, and they come in no particular order, so there is no "left neighbour" for a kernel weight to attach to.

$$
f(PAP^{\top},\,PX) = f(A,X) \qquad F(PAP^{\top},\,PX) = P\,F(A,X)
$$
*P is a permutation matrix that renumbers nodes, X holds one feature row per node. A graph-level function f should be invariant (same output). A node-level function F should be equivariant: renumber the input and the output rows are renumbered the same way.*

> **key:** A graph layer applies the same function at every node, and combines a node's neighbours with an operation that ignores their order, such as sum, mean or max. Then renumbering the nodes only renumbers the outputs. Every architecture in this course, GCN, GraphSAGE, GAT and GIN, follows this rule.

The first graph neural networks (Gori et al., 2005; Scarselli et al., 2009) were recurrent: they applied one update to every node over and over until the states stopped changing. Modern graph neural networks (GNNs) instead stack a few layers, each with its own weights, trained by ordinary backpropagation.

The plan: how graphs are stored, message passing by hand, the general recipe, then the three classic layers (GCN, GraphSAGE, GAT). Then the limits: what message passing cannot distinguish, why deep GNNs smooth everything out, why distant information gets squeezed, and what happens when neighbours disagree. Last come whole-graph tasks, link prediction and recommenders, and practice.

**Quiz:** Which neighbour-combining rule gives the same result no matter how the neighbours are numbered?
A. Take the feature vector of the neighbour with the smallest index
B. Concatenate the neighbours' feature vectors in index order
C. Add up the neighbours' feature vectors
D. Run an LSTM over the neighbours in index order

*Answer:* C. Add up the neighbours' feature vectors. Addition is commutative, so any order gives the same sum. The other three all depend on which neighbour got which number: renumber the graph and the output changes even though the graph did not.

**Quiz:** You want to predict whether a molecule will dissolve in water. What kind of graph task is this?
A. Node-level: one label per atom
B. Edge-level: one label per bond
C. Graph-level: one value for the whole molecule

*Answer:* C. Graph-level: one value for the whole molecule. Solubility is a property of the whole molecule, so the model needs to combine information from all atoms and bonds into one prediction. Lesson 15 covers how a GNN does that with a readout.

## Lesson 2: Storing a graph: adjacency matrices, edge lists and CSR

Before any learning, a graph has to live in memory. The adjacency matrix from lesson 1 is the simplest form. For an **undirected** graph (friendship goes both ways) it is symmetric: $A_{ij} = A_{ji}$. A node's degree is its row sum.

Nodes usually also carry **features**: a vector per node, stacked into a matrix $X$ with one row per node. In Cora each node is a paper, its 1,433 features are a bag-of-words vector (which words from a fixed vocabulary appear in it), and each paper has one of 7 topic labels.

**Animation: Adjacency matrix of the toy graph**
1. Rows and columns are A to E. A one at row i, column j means i and j are neighbours. The matrix is symmetric because edges are undirected.
2. Each row sum is a degree: A 2, B 2, C 3, D 2, E 1. Row C is highlighted.
3. Most entries are zero even here: 10 ones out of 25 (the highlighted cells are the off-diagonal zeros). In real graphs almost every entry is zero, which is why nobody stores the full matrix.

Real graphs are **sparse**: almost all pairs are not connected. Cora's dense matrix has 7,333,264 entries (29.3 MB as 32-bit floats), but it has only about 5,400 citation links (5,429 in the paper's count, 5,278 after removing duplicates), each filling two symmetric entries, so about 0.15% of entries are nonzero. The Open Graph Benchmark (OGB) graph ogbn-products has 2,449,029 nodes and 61,859,140 undirected edges. Its dense matrix would take 24 TB; a list of its edges, stored once each as two 64-bit integers, takes 0.99 GB (twice that with both directions).

Two sparse formats cover almost all GNN code:

- **Edge list**, also called **COO** (coordinate format): two integer arrays, `src` and `dst`, one entry per directed edge. An undirected edge is stored twice, once in each direction. PyTorch Geometric (PyG), a widely used GNN library, calls this array of shape `[2, num_edges]` the `edge_index`.
- **CSR** (compressed sparse row): sort the edges by source, keep the `dst` array (called `indices`), and replace `src` with a short array `indptr` of length $N+1$. Node $v$'s neighbours are `indices[indptr[v]:indptr[v+1]]`, so finding them takes one lookup instead of a scan.

**Animation: The toy graph as COO and CSR**
1. COO: 5 undirected edges become 10 directed entries. Column k says "an edge from src[k] to dst[k]" (A=0, B=1, C=2, D=3, E=4).
2. Sorted by source, C's three outgoing edges sit together at positions 4 to 6: C to A, C to B, C to D.
3. CSR keeps dst and replaces src with indptr. C is node 2, so its neighbours are dst[indptr[2] : indptr[3]] = dst[4:7] = A, B, D.
4. D (node 3) runs from indptr[3] = 7 to indptr[4] = 9: neighbours C and E. Degrees are just differences of neighbouring indptr values.

```
import numpy as np
# toy graph: A=0, B=1, C=2, D=3, E=4
edges = [(0, 1), (0, 2), (1, 2), (2, 3), (3, 4)]
src = np.array([i for i, j in edges] + [j for i, j in edges])
dst = np.array([j for i, j in edges] + [i for i, j in edges])
order = np.lexsort((dst, src))          # sort by source, then target
src, dst = src[order], dst[order]
edge_index = np.stack([src, dst])       # COO: shape [2, num_directed_edges]
deg = np.bincount(src, minlength=5)
indptr = np.concatenate([[0], np.cumsum(deg)])   # CSR row pointers
print(edge_index)
print("degree:", deg)
print("indptr:", indptr)
print("neighbours of C:", dst[indptr[2]:indptr[3]])
```
*Building COO and CSR with NumPy.*

```
[[0 0 1 1 2 2 2 3 3 4]
 [1 2 0 2 0 1 3 2 4 3]]
degree: [2 2 3 2 1]
indptr: [ 0  2  4  7  9 10]
neighbours of C: [0 1 3]
```
*Output of the code above, copied from a real run.*

> **warn:** Always check whether an edge list holds each undirected edge once or twice. A GNN reads `edge_index` as directed: if only A to B is stored, messages flow from A to B and never back.

**Quiz:** With indptr = [0, 2, 4, 7, 9, 10] and indices = [1, 2, 0, 2, 0, 1, 3, 2, 4, 3], which nodes are neighbours of node 1 (B)?
A. 0 and 2 (A and C)
B. 2 and 3 (C and D)
C. 1 and 2
D. 0, 1 and 3

*Answer:* A. 0 and 2 (A and C). B's neighbours are indices[indptr[1] : indptr[2]] = indices[2:4] = [0, 2], which are A and C. The other options misread indptr as the neighbours themselves or use the wrong slice.

**Quiz:** A graph has 10 million nodes and an average degree of 20. Roughly how many entries does its COO edge list hold if each undirected edge is stored in both directions?
A. 10 million
B. 100 million
C. 200 million
D. 100 trillion

*Answer:* C. 200 million. Average degree 20 means each node appears as a source about 20 times in the directed list, so 10 million x 20 = 200 million entries (100 million undirected edges, each stored twice). 100 trillion is the dense matrix size.

## Lesson 3: One round of message passing, by hand

The core operation of every GNN fits in one sentence: each node collects the current vectors of its neighbours, combines them, and uses the result to update its own vector. This is called **message passing**, because you can picture each node sending its vector along its edges as a message.

Give the toy nodes one number each: A = 1, B = 2, C = 3, D = 4, E = 5. In one round, every node adds up the numbers its neighbours send.

**Animation: One round of sum aggregation**
1. Start: every node holds its feature. A=1, B=2, C=3, D=4, E=5.
2. C receives messages from its three neighbours A, B and D: 1 + 2 + 4 = 7. C's own value 3 is not included in plain sum aggregation.
3. Every node does the same thing at the same time. New values: A 5, B 4, C 7, D 8, E 4.
4. Mean aggregation divides by the degree instead: A 2.5, B 2, C 2.33, D 4, E 4. Now a node with many neighbours does not get a bigger number just for being popular.

Written with the adjacency matrix, one round of sum aggregation is a matrix-vector product. Recall from the linear algebra prerequisite that entry $i$ of $Ax$ is the dot product of row $i$ of $A$ with $x$. Row C of $A$ has ones exactly in the columns of C's neighbours, so the dot product picks out and adds their values. With a feature matrix $H$ instead of one number per node, the same product aggregates every feature column at once.

$$
h_v' = \sum_{u \in \mathcal{N}(v)} h_u \quad\Longleftrightarrow\quad H' = AH, \qquad \text{mean: } H' = D^{-1}AH
$$
*N(v) is the set of v's neighbours. D is the diagonal degree matrix, so multiplying by D inverse divides each row by that node's degree.*

Real libraries never build $A$ as a dense matrix. They use the edge list directly in two steps: **gather** (look up the sender's vector for every edge) and **scatter** (add each message into its receiver's slot). The code below does both and checks the result against $Ax$.

```
import numpy as np
src = np.array([0, 0, 1, 1, 2, 2, 2, 3, 3, 4])   # message comes from src
dst = np.array([1, 2, 0, 2, 0, 1, 3, 2, 4, 3])   # and is delivered to dst
x = np.array([1., 2., 3., 4., 5.])               # one feature per node A..E

msg = x[src]                       # gather: one message per directed edge
agg = np.zeros(5)
np.add.at(agg, dst, msg)           # scatter-add messages into receivers
deg = np.bincount(dst, minlength=5)
print("sum :", agg)
print("mean:", np.round(agg / deg, 2))

A = np.zeros((5, 5)); A[dst, src] = 1
print("A @ x:", A @ x)             # the same sum, as a matrix product
```
*Gather then scatter-add over the edge list, and the same result as a matrix product.*

```
sum : [5. 4. 7. 8. 4.]
mean: [2.5  2.   2.33 4.   4.  ]
A @ x: [5. 4. 7. 8. 4.]
```
*Output of the code above, copied from a real run.*

Now stack rounds. After one round a node's value depends on its neighbours; after two rounds, on its neighbours' neighbours. Entry $(i,j)$ of $A^2$ counts the walks of length 2 from $i$ to $j$: $(A^2)_{AD} = 1$ (the walk A, C, D) and $(A^2)_{AA} = 2$ (out and back along each of A's two edges).

To watch information spread, put a 1 on A and 0 elsewhere, and repeat $h \leftarrow (A + I)h$, where adding the identity $I$ lets each node keep its own value.

**Animation: How far A's signal reaches after k rounds**
1. Round 0: only A holds a nonzero value.
2. Round 1: A's neighbours B and C now depend on A.
3. Round 2: D, two hops from A, is reached. The numbers count walks, with self-loops allowed.
4. Round 3: E, three hops from A, is finally reached. A node can only be influenced by nodes within k hops after k rounds.

> **key:** k rounds of message passing give each node a **receptive field** of exactly its k-hop neighbourhood. A k-layer GNN cannot use anything farther away. Lessons 12 and 13 show why simply adding layers is not a free fix.

**Predict:** Plain sum aggregation (no self-loop) replaced C's value 3 with 7, the sum of its neighbours. What is lost, and what are two ways a layer could keep it?

*Answer:* C's own feature is gone: after one round, C's new value says nothing about C itself. Two nodes with very different features but the same neighbours would end up identical. The fixes you will meet: add a **self-loop** so the node is its own neighbour (GCN, lesson 5), or keep a **separate term** for the node's own vector, for example by concatenating it with the aggregated neighbours (GraphSAGE, lesson 8).

**Quiz:** In a social graph one account has 50,000 followers and a typical account has 50. With plain sum aggregation and features of similar size, what happens to the popular account's aggregated vector?
A. It is about 1,000 times larger in magnitude than a typical account's
B. It is the same size, because sums are permutation invariant
C. It becomes zero, because the messages cancel
D. It is about 1,000 times smaller

*Answer:* A. It is about 1,000 times larger in magnitude than a typical account's. A sum of 50,000 similar vectors is roughly 1,000 times bigger than a sum of 50. Large, degree-dependent scales make training unstable, which is why GCN normalizes by degree (lesson 5) and mean aggregation divides by it. Permutation invariance is about order, not scale.

## Lesson 4: The general recipe: message, aggregate, update, readout

Many GNN papers before 2017 looked different on the surface. Gilmer et al. (ICML 2017) showed most of them are one recipe with different parts swapped in, and called it the **message passing neural network** (MPNN). Each layer, or time step $t$, has three parts:

1. A **message function** $M_t$ computes what node $w$ sends to node $v$. It may look at both nodes' current vectors and at the edge's features $e_{vw}$, such as the bond type in a molecule.
2. An **aggregation** combines all incoming messages. Gilmer et al. use a sum; any permutation-invariant operation works.
3. An **update function** $U_t$ computes the node's new vector from its old vector and the aggregated message.

$$
m_v^{t+1} = \sum_{w \in \mathcal{N}(v)} M_t\!\left(h_v^t, h_w^t, e_{vw}\right), \qquad h_v^{t+1} = U_t\!\left(h_v^t, m_v^{t+1}\right), \qquad \hat{y} = R\!\left(\{h_v^T \mid v \in G\}\right)
$$
*After T steps, a readout R turns the set of final node vectors into one prediction for the whole graph. R must also be permutation invariant.*

**Animation: One MPNN layer, part by part**
1. Inputs for one edge: the sender's vector, the receiver's vector and the edge's own features.
2. The message function turns them into a message. The same function, with the same weights, runs on every edge.
3. Messages from all of v's neighbours are summed. The sum does not care about order or count, so any degree works.
4. The update function combines the old vector with the summed message to give v's next vector. Then the next layer starts.
5. For a graph-level answer, a readout such as a sum over all final node vectors produces one vector for the whole graph.

Some instances, as Gilmer et al. describe them:

- **Gated graph neural networks** (Li et al., 2016): the message is $A_{e_{vw}} h_w$, with one learned matrix per discrete edge type, and the update is a GRU, the gated recurrent unit from sequence models.
- **Interaction networks** (Battaglia et al., 2016): the message is a neural network applied to the concatenation $(h_v, h_w, e_{vw})$.
- **Edge network** (Gilmer et al.'s own choice): a neural network maps the edge's feature vector to a $d \times d$ matrix, and the message is that matrix times $h_w$. This lets continuous edge features such as distances shape the message.

With an edge network message and a set2set readout (an attention-based, order-free way to pool a set of vectors, from Vinyals et al.), their MPNN predicted 13 quantum-chemical properties of the QM9 dataset (about 130,000 small molecules) and reached chemical accuracy, the error target chemists consider useful, on 11 of the 13.

Libraries use the same split. PyG's `MessagePassing` base class documents a layer as $x_i' = \gamma\big(x_i, \bigoplus_{j \in \mathcal{N}(i)} \phi(x_i, x_j, e_{j,i})\big)$: $\phi$ is the message function, $\bigoplus$ the aggregation ("add", "mean" or "max") and $\gamma$ the update. The rest of this course reads each architecture as a choice of these three pieces.

> **warn:** The aggregation must not depend on neighbour order. GraphSAGE's LSTM aggregator (lesson 8) breaks this rule, because an LSTM (long short-term memory, a recurrent network that reads items one at a time) reads a sequence; its authors work around it by feeding the neighbours in a random order each time. The model then only approximately ignores order.

> **tip:** Gilmer et al. also tried a **master node**: one extra node connected to every other node, acting as a global scratch space that every node reads from and writes to on every step. It lets information cross the whole graph in two steps. Lesson 13 comes back to why that matters.

**Quiz:** You are building a model for molecules where single, double and aromatic bonds should affect predictions differently. Which part of the MPNN recipe is the natural place to use the bond type?
A. The readout function
B. The node ordering
C. The aggregation, by using max instead of sum
D. The message function, through the edge features

*Answer:* D. The message function, through the edge features. Bond type is a property of an edge, and the message function is the only part that sees edge features e_vw. Gated graph networks use one matrix per edge type; the edge network maps the edge vector to a matrix. The readout only sees final node vectors.

**Quiz:** Which readout is a valid choice for a graph-level prediction?
A. Concatenate the final node vectors in node-index order
B. Take the final vector of node 0
C. Sum the final node vectors
D. Feed the node vectors to an LSTM in node-index order

*Answer:* C. Sum the final node vectors. The readout must give the same answer for every numbering of the same graph. A sum does; the other three change when nodes are renumbered.

## Lesson 5: GCN: the normalized propagation rule

The **graph convolutional network** (GCN) of Kipf and Welling (ICLR 2017) is the layer most people mean by "a GNN". In the recipe of lesson 4: the message is the neighbour's vector times a shared weight matrix, scaled by a number fixed by the two nodes' degrees; the aggregation is a sum; the update is a nonlinearity. Its two key moves fix the problems from lesson 3.

1. **Add self-loops**, $\tilde{A} = A + I$, so each node counts itself as a neighbour and keeps its own features.
2. **Normalize symmetrically**: weight the message from $j$ to $i$ by $1/\sqrt{\tilde{d}_i \tilde{d}_j}$, where $\tilde{d}$ is the degree counting the self-loop. Popular nodes neither shout nor get drowned out.

$$
H^{(l+1)} = \sigma\!\left(\tilde{D}^{-1/2}\tilde{A}\tilde{D}^{-1/2} H^{(l)} W^{(l)}\right), \qquad \tilde{A} = A + I_N,\quad \tilde{D}_{ii} = \textstyle\sum_j \tilde{A}_{ij}
$$
*H is the matrix of node vectors at layer l (H at layer 0 is X), W is a weight matrix shared by all nodes, and sigma is a nonlinearity such as ReLU.*

$$
h_i' = \sigma\!\Big(\sum_{j \in \mathcal{N}(i)\cup\{i\}} \frac{1}{\sqrt{\tilde{d}_i\,\tilde{d}_j}}\; W^{\top} h_j\Big)
$$
*The same rule for one node. PyG's GCNConv documents the part inside sigma, writing the weight matrix as Theta.*

**Animation: Building the GCN propagation matrix for the toy graph**
1. Start from the adjacency matrix A.
2. Add self-loops: A + I. Degrees with self-loops are now 3, 3, 4, 3, 2 for A to E.
3. Divide entry (i, j) by the square root of degree i times degree j. Row C: 1/sqrt(4 x 3) = 0.289 for A, B and D, and 1/4 = 0.25 for itself.
4. E has only one neighbour, so its row keeps more of itself: 0.5 for E and 0.408 for D. Low-degree nodes lean on their own features.

Applied to the values $x = (1, 2, 3, 4, 5)$, one multiplication by $\hat{A} = \tilde{D}^{-1/2}\tilde{A}\tilde{D}^{-1/2}$ gives (1.866, 1.866, 2.771, 4.241, 4.133). Each result is a weighted mix of the node and its neighbours: E moved from 5 toward D's 4, and A and B, which have identical neighbourhoods, now hold identical values.

Kipf and Welling compute $\hat{A}$ once, store it as a sparse matrix, and evaluate $\hat{A}XW$ as a sparse-dense product. The cost of a layer is linear in the number of edges: $O(|E|\,C\,F)$ for $C$ input and $F$ output features.

Why this particular normalization? The paper first derives the operator $I + D^{-1/2}AD^{-1/2}$ (lesson 6 shows where it comes from), then notes its eigenvalues lie in $[0, 2]$, so applying it layer after layer can make values explode, causing exploding or vanishing gradients. Their **renormalization trick** swaps it for $\hat{A}$, whose largest eigenvalue is exactly 1. The table below repeats each operator on the toy graph and tracks the size (Euclidean norm) of the result.

**Animation: Size of the signal after k repeated multiplications**
1. Raw A + I: the norm grows by about 3 times per step. After 10 steps it is 641,164 from a start of 7.4.
2. I + norm(A), meaning I + D^-1/2 A D^-1/2: eigenvalues up to 2 on this graph, so the norm doubles every step, reaching 6,530.
3. The renormalized A hat: largest eigenvalue 1, so the norm stays bounded, settling near 6.51. Deep stacks stay numerically sane.

The paper's ablation on Cora (Table 3) backs the choice: the renormalized rule scored 81.5% accuracy, the unrenormalized single-parameter version 79.2%, using only the normalized neighbour term without self-loops 80.5%, and an MLP on the features alone 55.1%. The full model was two layers with 16 hidden units, dropout 0.5 (half the hidden units zeroed at random each step), L2 regularization $5\cdot10^{-4}$ (a penalty on large weights), trained with Adam (a standard adaptive form of gradient descent) at learning rate 0.01 for up to 200 epochs on 20 labelled papers per class.

> **warn:** GCN's weight for each edge is fixed by degrees, not learned. Two neighbours with the same degree always count equally, however different their features. Graph attention (lesson 9) makes these weights depend on the features.

**Quiz:** In the toy graph with self-loops, E has degree 2 (its self-loop plus D). What weight does E give to its own vector in the propagation matrix?
A. 1
B. 0.5
C. 0.408
D. 0.25

*Answer:* B. 0.5. The self weight is 1/sqrt(d_E x d_E) = 1/d_E = 1/2. The value 0.408 is the weight E gives to D, 1/sqrt(2 x 3), and 0.25 is C's self weight with degree 4.

**Quiz:** Why does GCN add the identity to the adjacency matrix before normalizing?
A. So each node's new vector includes its own previous vector, not only its neighbours'
B. To make the matrix invertible
C. To make the graph directed
D. To remove isolated nodes from the graph

*Answer:* A. So each node's new vector includes its own previous vector, not only its neighbours'. Without self-loops a node's new vector is built only from its neighbours, so its own features vanish after one layer (lesson 3). The self-loop makes the node one of its own neighbours. Invertibility and direction have nothing to do with it.

## Lesson 6: Why GCN smooths: the graph Laplacian and its frequencies

Lesson 5 said GCN's operator came from somewhere. It came from signal processing on graphs, and the detour explains what a GCN layer actually does to features.

Treat one feature as a **signal** on the graph: one number per node. Is a signal smooth (neighbours have similar values) or rough? The **graph Laplacian** $L = D - A$ measures exactly this. For any signal $x$, the quadratic form $x^{\top}Lx$ adds up the squared differences across every edge.

$$
x^{\top} L x = \sum_{(i,j) \in E} (x_i - x_j)^2
$$
*Zero for a constant signal, large when neighbours disagree.*

On the toy graph: the constant signal (1, 1, 1, 1, 1) scores 0; the ramp (1, 2, 3, 4, 5) scores 8; the alternating signal (1, -1, 1, -1, 1) scores 16.

Recall eigenvectors from the linear algebra prerequisite. The eigenvectors of $L$ are signals ordered by smoothness: an eigenvector with eigenvalue $\lambda$ has $x^{\top}Lx = \lambda$ when it has unit length. The toy graph's Laplacian has eigenvalues 0, 0.519, 2.311, 3, 4.17. The eigenvalue 0 belongs to the constant signal. These eigenvectors play the role of sine waves of increasing frequency, so writing a signal in this basis, $U^{\top}x$, is called the **graph Fourier transform**. The papers below use the same idea with the *normalized* Laplacian $I - D^{-1/2}AD^{-1/2}$, whose eigenvalues lie between 0 and 2.

$$
g_\theta \star x = U\, g_\theta(\Lambda)\, U^{\top} x
$$
*A spectral graph convolution: transform to frequencies, scale each frequency by a filter g, transform back. U holds the eigenvectors of the normalized Laplacian, Lambda its eigenvalues.*

The spectral networks of Bruna et al. (2014) learn filters in this basis, in the simplest form one free number per frequency. That is expensive: multiplying by $U$ costs $O(N^2)$, the eigendecomposition is worse, and the filters are not local. Defferrard et al. (2016) instead made the filter a polynomial of degree $K$ in the Laplacian, evaluated with Chebyshev polynomials, a family computed by a three-term recursion, so only repeated sparse products are needed. A $K$-th power of the Laplacian only connects nodes at most $K$ hops apart, so the filter is $K$-**localized**, and it costs time linear in the number of edges, with no eigendecomposition.

You can check the locality on the toy graph: in the square of the normalized Laplacian, the entry linking A and E (3 hops apart) is exactly 0; in the cube it is nonzero.

Kipf and Welling then simplified hard: degree $K = 1$, largest eigenvalue approximated as 2, a single parameter per filter, then the renormalization trick. What remains is $\hat{A} = I - \tilde{L}$, where $\tilde{L}$ is the normalized Laplacian of the graph with self-loops. In the frequency basis of $\tilde{L}$, multiplying by $\hat{A}$ scales the component at eigenvalue $\lambda$ by $1 - \lambda$, and $k$ layers scale it by $(1-\lambda)^k$, ignoring the weights and nonlinearities in between.

**Animation: A GCN layer is a low-pass filter**
1. One layer: response 1 minus lambda. The toy graph's frequencies 0, 0.207, 0.833, 1, 1.21 get multiplied by 1, 0.793, 0.167, 0, -0.21. Smooth components pass, rough ones shrink.
2. Two layers: the response is squared. Mid frequencies fade faster and the sign flip near lambda 1.2 becomes positive but tiny.
3. Four layers: only the lowest frequencies survive in any strength.
4. Eight layers: almost everything except the lambda = 0 component is gone. Lesson 12 shows that this is over-smoothing.

Here is the filter acting on an actual signal, $s = (2, 1, 4, 3, 6)$ on the toy graph. The bars show how much of $s$ sits at each frequency of $\tilde{L}$, before and after $k$ multiplications by $\hat{A}$.

**Animation: The toy signal's frequency content, layer by layer**
1. Before filtering: the signal has a large smooth part (lambda = 0) and noticeable rough parts.
2. After one layer: each component is scaled by |1 minus lambda|. The lambda = 1 component vanishes completely.
3. After two layers: the two roughest components are nearly gone.
4. After four layers: only the smooth component and a shrinking second one remain.

> **key:** A GCN layer averages each node with its neighbours, which in frequency terms keeps smooth signals and suppresses rough ones. That is exactly right when connected nodes tend to share labels, and exactly wrong when they do not (lesson 14). Li et al. (2018) describe the GCN layer as a form of **Laplacian smoothing**.

**Quiz:** On a graph, which signal has the larger value of x-transpose L x?
A. A signal equal to 7 on every node
B. A signal that is +1 on one community and -1 on another, with few edges between them
C. A signal that alternates +1 and -1 between neighbours on almost every edge

*Answer:* C. A signal that alternates +1 and -1 between neighbours on almost every edge. x-transpose L x adds squared differences across edges. A constant signal gives 0. A community signal only pays on the few edges between communities. An alternating signal pays 4 on nearly every edge, so it is the roughest.

**Quiz:** After many GCN layers with no weights in between, which part of the signal is left?
A. The highest-frequency component
B. The component at eigenvalue 0 of the normalized Laplacian
C. The component at eigenvalue 1
D. All components equally, since the operator has norm 1

*Answer:* B. The component at eigenvalue 0 of the normalized Laplacian. The gain at eigenvalue 0 is 1 for any number of layers, while every other gain has magnitude below 1 and shrinks with each power. The eigenvalue 1 component is removed after a single layer. Lesson 12 shows what that surviving component looks like.

## Lesson 7: Training a GCN to label nodes from a few examples

The task GCN was built for is **semi-supervised node classification**: a graph where only a handful of nodes have labels, and we want labels for the rest. Kipf and Welling's Cora setup gives the model the whole graph and every paper's features, but labels for only 20 papers per class, 140 in total. They tune on 500 more and report accuracy on 1,000 test papers.

This is called **transductive** learning: the test nodes are present, unlabelled, during training. The model sees their features and edges but never their labels.

$$
Z = \mathrm{softmax}\!\Big(\hat{A}\,\mathrm{ReLU}\big(\hat{A} X W^{(0)}\big)\, W^{(1)}\Big), \qquad \mathcal{L} = -\sum_{l \in \mathcal{Y}_L} \sum_{f=1}^{F} Y_{lf} \ln Z_{lf}
$$
*The two-layer GCN from the paper. The cross-entropy loss sums only over the labelled set Y_L, but every node's output is computed, and labelled nodes' outputs depend on their unlabelled neighbours.*

Why can 140 labels be enough? A labelled node's prediction is built from its 2-hop neighbourhood, so its gradient reaches the weights through its neighbours' features too. The weights are shared by every node, so whatever they learn from the labelled nodes applies everywhere.

The code below builds a small version from scratch. It generates a graph with three communities of 60 nodes, where edges are 12 times likelier inside a community, gives every node a weak, noisy feature hint about its class, and labels only 5 nodes per class.

```
import numpy as np
rng = np.random.default_rng(0)
# 3 communities of 60 nodes; edges are 12x likelier inside a community
n, c, f = 180, 3, 16
y = np.repeat(np.arange(c), n // c)
p = np.where(y[:, None] == y[None, :], 0.12, 0.01)
A = np.triu(rng.random((n, n)) < p, 1).astype(float)
A = A + A.T
# weak features: a small class signal buried in noise
X = rng.normal(size=(n, f))
X[np.arange(n), y] += 0.8
# 5 labelled nodes per class, the rest are the test set
train = np.concatenate([np.where(y == k)[0][:5] for k in range(c)])
test = np.setdiff1d(np.arange(n), train)
At = A + np.eye(n)
d = At.sum(1)
Ahat = At / np.sqrt(d[:, None] * d[None, :])
print("edges:", int(A.sum() / 2),
      " homophily:", round((A * (y[:, None] == y)).sum() / A.sum(), 2))
```
*Part 1: the data.*

```
edges: 762  homophily: 0.87
```
*Output of the code above, copied from a real run.*

The training loop is backpropagation from the prerequisite course, written out by hand. The only new piece is the propagation matrix $P$: because aggregation is a linear map, its backward pass multiplies by $P^{\top}$. Passing $P = I$ turns the same code into an MLP that ignores the graph, which gives a fair comparison.

```
def fit(P, hidden=16, lr=0.2, steps=200, wd=5e-4, seed=1):
    """Two-layer model softmax(P relu(P X W1) W2); P = Ahat is a GCN,
    P = identity is an MLP that ignores the graph."""
    r = np.random.default_rng(seed)
    W1 = r.normal(size=(f, hidden)) * np.sqrt(2 / (f + hidden))
    W2 = r.normal(size=(hidden, c)) * np.sqrt(2 / (hidden + c))
    Y = np.eye(c)[y]
    for _ in range(steps):
        Z1 = P @ X @ W1; H = np.maximum(Z1, 0)
        S = P @ H @ W2
        S = np.exp(S - S.max(1, keepdims=True)); S /= S.sum(1, keepdims=True)
        G = np.zeros_like(S)                  # loss only on labelled rows
        G[train] = (S[train] - Y[train]) / len(train)
        gW2 = (P @ H).T @ G + wd * W2
        gZ1 = (P.T @ G @ W2.T) * (Z1 > 0)
        gW1 = (P @ X).T @ gZ1 + wd * W1
        W1 -= lr * gW1; W2 -= lr * gW2
    return (S.argmax(1)[test] == y[test]).mean()

print("MLP test accuracy:", round(fit(np.eye(n)), 3))
print("GCN test accuracy:", round(fit(Ahat), 3))
```
*Part 2: full-batch gradient descent on a two-layer model, run right after part 1.*

```
MLP test accuracy: 0.436
GCN test accuracy: 0.97
```
*Output of the code above, copied from a real run.*

**Animation: Inside one training step**
1. Layer 1: aggregate the raw features over the graph, then apply W1. Every one of the 180 nodes gets a 16-number hidden vector.
2. Layer 2: aggregate the hidden vectors again and map to 3 class scores, then softmax per row. Each node now sees 2 hops.
3. The loss gradient is nonzero only on the 15 labelled rows. The other 165 rows of G are zero.
4. Backward through layer 2. P transposed carries the gradient from labelled nodes back to their neighbours, so unlabelled nodes' features shape the update.
5. Backward into W1, then a plain gradient step. Weight decay plays the role of the paper's L2 penalty.

The graph more than doubles accuracy here: the MLP must classify each node from its own noisy features, while the GCN averages each node with its neighbours, most of which (87% of edges) share its class, so the noise averages out. Rerunning part 1 with seeds 1 to 4 gives GCN 0.964 to 0.988 against MLP 0.406 to 0.455.

The same gap shows up on real data. On Cora, Kipf and Welling report 81.5% for the GCN and 55.1% for an MLP on the same split.

**Animation: Test accuracy with and without the graph**
1. Our synthetic three-community graph (seed 0): the MLP sees only features, the GCN also averages over neighbours.
2. Cora, as reported by Kipf and Welling (Table 3): same direction, smaller gap.

> **warn:** Transductive results do not tell you how a model does on nodes that arrive after training. The test nodes' features and edges were used during training, and the propagation matrix was built for exactly this graph. If your production graph grows every day, evaluate inductively: train on one graph, test on new nodes or a new graph (lesson 8).

> **tip:** Full-batch training like this keeps the whole graph and every node's activations in memory at once; the paper notes the sparse matrix alone needs memory linear in the number of edges. It works while everything fits, and larger graphs need the sampling of lesson 8.

**Predict:** Suppose we regenerate the graph with the same number of edges but put them between random pairs, ignoring communities (homophily about 0.33 with 3 classes). Will the GCN still beat the MLP?

*Answer:* No. Over five seeds the GCN scored 0.345 to 0.406 and the MLP 0.406 to 0.455; the GCN was worse on every seed. Averaging a node with random neighbours mixes in the features of other classes, which adds noise instead of removing it. The graph only helps if its edges carry information about the labels. Lesson 14 looks at graphs where neighbours tend to disagree.

**Quiz:** In the training code, why does the gradient step change predictions for unlabelled nodes too?
A. Because their labels are guessed and added to the loss
B. Because softmax normalizes over all nodes at once
C. It does not: only labelled nodes' predictions change
D. Because the weights W1 and W2 are shared by all nodes, and labelled nodes' outputs depend on their unlabelled neighbours' features

*Answer:* D. Because the weights W1 and W2 are shared by all nodes, and labelled nodes' outputs depend on their unlabelled neighbours' features. The loss uses only labelled rows, but the weights it updates are the same for every node, and the aggregation pulls unlabelled neighbours' features into labelled nodes' outputs. No pseudo-labels are used, and softmax here is per node (per row).

## Lesson 8: GraphSAGE: inductive learning and neighbour sampling

Two problems stop the lesson 7 setup from working at Pinterest or Reddit scale. First, new nodes arrive all the time, and a model should embed them without retraining. Methods that learn one free vector per node, such as DeepWalk (which trains one vector per node so that nodes met together on random walks get similar vectors), cannot: their table has no row for a new node. The GraphSAGE paper measured DeepWalk at 100 to 500 times slower than GraphSAGE at test time, because embedding unseen nodes required new random walks and new rounds of gradient descent. Second, full-batch training needs the whole graph in memory.

**GraphSAGE** (Hamilton, Ying and Leskovec, NeurIPS 2017; the name is short for SAmple and aggreGatE) addresses both. It learns aggregation functions, not per-node vectors, so a new node's embedding is computed from its features and its neighbours'. That makes it **inductive**. And it samples a fixed number of neighbours per node, so each mini-batch has bounded cost.

$$
h_{\mathcal{N}(v)}^{k} = \mathrm{AGG}_k\big(\{h_u^{k-1} : u \in \mathcal{N}(v)\}\big), \quad h_v^{k} = \sigma\!\big(W^k \cdot \mathrm{CONCAT}(h_v^{k-1},\, h_{\mathcal{N}(v)}^{k})\big), \quad h_v^k \leftarrow \frac{h_v^k}{\lVert h_v^k\rVert_2}
$$
*Algorithm 1 of the paper. The node's own vector is concatenated with the aggregated neighbours, not mixed into them, then each output is scaled to unit length.*

The concatenation is the difference from GCN. Multiplying a stacked vector by a matrix is the same as giving each half its own matrix, $W[a; b] = W_1 a + W_2 b$ (block matrix multiplication from the linear algebra prerequisite). So GraphSAGE learns separate weights for "me" and "my neighbours". This is exactly how PyG documents its `SAGEConv` layer: $x_i' = W_1 x_i + W_2 \cdot \mathrm{mean}_{j \in \mathcal{N}(i)} x_j$. The paper calls this a skip connection and reports that it gave significant gains over a GCN-style variant that averages the node in with its neighbours.

The paper tries three aggregators. **Mean**: the element-wise average. **LSTM**: more expressive, but order-dependent, so it is run on a random permutation of the neighbours. **Pooling**: pass each neighbour through a one-layer network, then take the element-wise max, $\max(\{\sigma(W_{pool} h_u + b)\})$.

**Animation: Sampling a computation tree for one target node**
1. We want the embedding of target node v after K = 2 layers. Full neighbourhoods can be huge, so GraphSAGE samples.
2. Sample a fixed number of v's neighbours, uniformly. Two are drawn here to keep the picture small; the paper's setting draws 10.
3. For each sampled neighbour, sample its neighbours in turn (the paper's setting draws 25 per node). The tree's size is fixed in advance, whatever the real degrees are.
4. Layer 1 runs bottom-up: u1 and u2 aggregate their sampled children and combine with their own features.
5. Layer 2: v aggregates u1 and u2's layer-1 vectors and combines with its own. Only nodes in the tree were ever touched.

The paper uses $K = 2$ with sample sizes $S_1 = 25$ and $S_2 = 10$, and notes that $S_1 \cdot S_2 \le 500$ worked well. Per-batch cost is $O(\prod_i S_i)$, independent of the graph's size.

The indexing is easy to get backwards. $S_k$ belongs to layer $k$, and the sampling runs from the top layer down, so each target draws $S_2 = 10$ immediate neighbours and $S_1 \cdot S_2 = 250$ two-hop nodes: at most 261 nodes per target, or 133,632 for a batch of 512 before removing duplicates. The paper's Reddit graph (232,965 posts, average degree 492) would need up to $1 + 492 + 492^2 =$ 242,557 nodes per target for an exact 2-layer computation.

**Animation: Nodes touched to embed one target node**
1. Exact 2-layer neighbourhood at Reddit's average degree of 492: up to 242,557 nodes, ignoring overlap.
2. GraphSAGE with S2 = 10 and S1 = 25: at most 261, almost 1,000 times fewer, at a fixed cost per target.
3. A third layer multiplies the count again: with 25 more samples per node it is 6,511 (our illustration). The paper found K beyond 2 gained 0 to 5% for 10 to 100 times the runtime.

> **warn:** In the paper's notation, S1 is the sample size for layer 1, the layer farthest from the target. With S1 = 25 and S2 = 10, each target draws only 10 direct neighbours. Libraries list sample sizes in their own orders, so check the documentation of the one you use. PyG's NeighborLoader takes the direct-neighbour count first: num_neighbors=[10, 25] matches this setting.

Results on Reddit (predicting a post's community, supervised; micro-F1, which with one label per post equals accuracy): raw features alone 0.585, GraphSAGE-GCN 0.930, GraphSAGE-mean 0.950, GraphSAGE-LSTM 0.954, GraphSAGE-pool 0.948. Going from $K = 1$ to $K = 2$ added about 10 to 15% accuracy on average.

GraphSAGE can also train without labels. Its unsupervised loss pulls together the embeddings of nodes that co-occur on short random walks and pushes apart randomly sampled "negative" nodes, the same idea used for link prediction in lesson 16.

**Quiz:** With the paper's convention and sample sizes S1 = 20 and S2 = 5, at most how many nodes are in one target's computation tree, counting the target?
A. 26
B. 106
C. 121
D. 401

*Answer:* B. 106. The target samples S2 = 5 neighbours, and each of those samples S1 = 20, giving 1 + 5 + 5 x 20 = 106. Swapping the order would give 1 + 20 + 100 = 121, a common mistake; 26 forgets the second hop.

**Quiz:** Why can a trained GraphSAGE model embed a brand-new node, while a DeepWalk embedding table cannot?
A. GraphSAGE learns functions of features and neighbourhoods, so it can run them on any node; DeepWalk learns one free vector per training node
B. GraphSAGE stores a larger table
C. GraphSAGE uses an LSTM, which handles sequences of any length
D. DeepWalk only works on directed graphs

*Answer:* A. GraphSAGE learns functions of features and neighbourhoods, so it can run them on any node; DeepWalk learns one free vector per training node. Inductive means the learned parameters are functions that apply to nodes never seen in training. DeepWalk's parameters are the per-node vectors themselves, so a new node has no vector until training runs again.

## Lesson 9: Graph attention: learning how much each neighbour counts

In GCN, how much node $j$ contributes to node $i$ is fixed by their degrees. In a citation graph, a paper that cites one paper on its own topic and one unrelated survey weights them only by how many links each has, not by what they say. **Graph attention networks** (GAT), from Veličković et al. (ICLR 2018), let the features decide.

**Attention** here means: compute a score for each neighbour, turn the scores into positive weights that sum to 1 with a softmax, and output the weighted average. If you took *Attention and the Transformer*, this is the same mechanism, but each node attends only to its graph neighbours (and itself), not to every node. The paper calls this **masked attention**.

$$
e_{ij} = \mathrm{LeakyReLU}\!\big(\mathbf{a}^{\top}[W h_i \,\Vert\, W h_j]\big), \qquad \alpha_{ij} = \frac{\exp(e_{ij})}{\sum_{k \in \mathcal{N}(i)\cup\{i\}} \exp(e_{ik})}, \qquad h_i' = \sigma\Big(\sum_{j} \alpha_{ij} W h_j\Big)
$$
*W is shared by all nodes, the double bar means concatenation, a is a learned vector, and LeakyReLU(z) is z for positive z and 0.2z otherwise: a ReLU that lets a little negative signal through. The softmax runs over i's neighbours including i.*

Work it through on the toy graph with one feature per node. Let $W = 0.5$, so $Wh = (0.5, 1, 1.5, 2, 2.5)$ for A to E, and let $\mathbf{a} = (0.6, -0.4)$: the first entry multiplies the receiver, the second the sender. For receiver C, $e_{Cj} = \mathrm{LeakyReLU}(0.6 \cdot 1.5 - 0.4 \cdot Wh_j)$ over $j$ in {A, B, C, D}:

- scores $e$ = 0.7, 0.5, 0.3, 0.1
- softmax weights $\alpha$ = 0.329, 0.27, 0.221, 0.181
- output $\sum_j \alpha_{Cj} Wh_j$ = 1.126

GCN's weights for C are 0.289, 0.289, 0.25, 0.289, giving 1.385. With this $\mathbf{a}$, attention favours senders with small values, so C's output is lower.

**Animation: How much C listens to each neighbour**
1. GCN: weights fixed by degree. A, B and D all have degree 3 with self-loops, so they get the same 0.289, and C gets 0.25. These do not sum to 1.
2. GAT: weights computed from the features by the learned vector a, then normalized to sum to 1. A, the sender with the smallest value, gets the most (0.329).

**Animation: Who listens to whom: fixed versus learned weights**
1. GCN's propagation matrix for the toy graph. Row i shows how much node i takes from each node. It is symmetric and set entirely by degrees.
2. GAT's attention matrix with the example parameters. Rows sum to 1 and it is not symmetric: C weights A at 0.33, but A weights C at 0.31.

**Multi-head attention** runs $K$ independent attention mechanisms with their own $W^k$ and $\mathbf{a}^k$, then concatenates the $K$ outputs, so the layer produces $K F'$ features. On the final layer, concatenation makes no sense for class scores, so the heads are averaged instead.

The paper's Cora model: a first layer of 8 heads with 8 features each (64 in total) and an ELU nonlinearity (exponential linear unit, a smooth variant of ReLU), then a single-head output layer. Because the training set is tiny, it applies dropout (randomly zeroing entries during training) with $p = 0.6$ to inputs and to the attention weights themselves, so each node sees a randomly thinned neighbourhood at every step, plus L2 regularization of 0.0005.

$$
h_i' = \big\Vert_{k=1}^{K}\, \sigma\Big(\sum_{j} \alpha_{ij}^{k} W^{k} h_j\Big) \qquad\text{(hidden layers)}, \qquad h_i' = \sigma\Big(\frac{1}{K}\sum_{k=1}^{K}\sum_j \alpha_{ij}^k W^k h_j\Big) \qquad \text{(output layer)}
$$
*Hidden layers concatenate the outputs of the K heads; the output layer averages them instead.*

Results: 83.0% on Cora against GCN's 81.5%, and 72.5% against 70.3% on Citeseer. The clearest test is the inductive protein-protein interaction (PPI) task, where test graphs are never seen in training: GAT reached micro-F1 0.973 (F1, the harmonic mean of precision and recall, pooled over all 121 labels of every node), the same architecture with constant attention (every neighbour weighted equally) 0.934, and the best GraphSAGE the authors could get 0.768.

The cost of one head is $O(|V|FF' + |E|F')$, in line with GCN. No eigendecomposition is needed, attention is computed independently per edge, and directed graphs work by simply not computing $\alpha_{ij}$ when there is no edge from $j$ to $i$.

> **warn:** Attention weights are tempting to read as explanations ("the model trusted this neighbour"). The GAT paper itself leaves interpreting them to future work. A weight says how much a vector was mixed in, not whether that neighbour caused the prediction.

**Quiz:** If all attention scores e_ij for node i happen to be equal, what weights does GAT give i's neighbours?
A. The GCN weights 1/sqrt(d_i d_j)
B. Equal weights 1/(deg(i) + 1) for each neighbour and i itself
C. All weight on node i itself
D. Zero for every neighbour

*Answer:* B. Equal weights 1/(deg(i) + 1) for each neighbour and i itself. A softmax of equal scores is uniform over the entries it normalizes, which are i's neighbours plus i. That is mean aggregation with a self-loop, not GCN's symmetric degree weights.

**Quiz:** A GAT hidden layer has K = 8 heads, each producing F' = 8 features, combined by concatenation. How many features does each node have after the layer?
A. 8
B. 16
C. 64
D. 512

*Answer:* C. 64. Concatenation stacks the 8 head outputs of 8 features each, giving 64. That is the Cora configuration from the paper. Averaging, used in the output layer, would keep 8.

## Lesson 10: Static versus dynamic attention: the GATv2 fix

Look again at the GAT score. The vector $\mathbf{a}$ splits into two halves, one applied to the receiver and one to the sender, so the inside of the LeakyReLU is a sum of two separate terms. Brody, Alon and Yahav (ICLR 2022) noticed what this implies: LeakyReLU only ever increases, so the neighbour with the largest sender term wins **for every receiver**. They call this **static attention**: the ranking of neighbours is the same no matter who is asking.

$$
\mathbf{a}^{\top}[W h_i \,\Vert\, W h_j] = \underbrace{\mathbf{a}_1^{\top} W h_i}_{\text{receiver only}} + \underbrace{\mathbf{a}_2^{\top} W h_j}_{\text{sender only}}
$$
*The receiver term shifts all of node i's scores by the same amount before the LeakyReLU. LeakyReLU and softmax both preserve order, so only the sender term decides the ranking.*

**Animation: Scores of every key for every query**
1. GAT with the example parameters from lesson 9, scored over all five nodes as keys. Every row is largest in column A: whoever is asking, A wins.
2. GATv2 with a two-unit hidden layer (described below). Now each query ranks itself highest: the preferred key depends on the query.

**Dynamic attention**, by contrast, lets the best key depend on the query. Many natural rules need it, such as "attend to the neighbour whose features are most like mine". The paper proves (Theorem 1) that a GAT layer can only compute static attention, and builds a controlled problem where GAT cannot even fit the training data.

The fix is to swap two operations. **GATv2** applies the weight matrix to the concatenated pair, then the nonlinearity, then $\mathbf{a}$. The score is now a small neural network of the pair $(h_i, h_j)$, which cannot be split into a receiver part plus a sender part.

$$
\text{GAT: } e(h_i,h_j) = \mathrm{LeakyReLU}\big(\mathbf{a}^{\top}[W h_i \Vert W h_j]\big) \qquad \text{GATv2: } e(h_i,h_j) = \mathbf{a}^{\top}\,\mathrm{LeakyReLU}\big(W [h_i \Vert h_j]\big)
$$
*The original layer applies the vector a first and the LeakyReLU last, so the score splits into a receiver half and a sender half. GATv2 applies W to the pair, then the LeakyReLU, then a, so the two nodes mix before the nonlinearity.*

In the matrix above, the GATv2 example uses two hidden units computing $Wh_i - Wh_j$ and $Wh_j - Wh_i$, with $\mathbf{a} = (-1, -1)$. For a difference $\delta$, $\mathrm{LeakyReLU}(\delta) + \mathrm{LeakyReLU}(-\delta) = 0.8\lvert\delta\rvert$, so the score is $-0.8\lvert Wh_i - Wh_j\rvert$: the closer a key is to the query, the higher it scores. No choice of GAT parameters can produce this pattern.

The paper reports that GATv2 outperforms GAT on every OGB and other benchmark it examined, with the same number of parameters. GATv2 ships in PyTorch Geometric, the Deep Graph Library and TensorFlow GNN.

**Predict:** A GAT layer has 4 heads. Can it implement "attend most to the neighbour most similar to me" if each head is allowed a different favourite?

*Answer:* No. Theorem 1 applies to each head separately: each head has one fixed key it ranks highest among any set of candidates. Four heads give four fixed favourites, concatenated, which is still not a rule that changes with the query's own features. Similarity to the query needs a score that mixes h_i and h_j before the nonlinearity, as GATv2 does.

> **key:** Where the nonlinearity sits decides what attention can express. A score that is a monotonic function of (query term + key term) ranks keys the same for every query. Put a nonlinearity between the projection of the pair and the final dot product, and the ranking can depend on the query.

**Quiz:** In GAT, why does adding the receiver term a1-transpose W h_i to every score not change which neighbour gets the most attention?
A. Because a1 is always zero after training
B. Because the receiver is excluded from its own neighbourhood
C. Because multi-head averaging cancels it
D. Because the same amount is added to every score of node i, and LeakyReLU and softmax preserve the order

*Answer:* D. Because the same amount is added to every score of node i, and LeakyReLU and softmax preserve the order. For a fixed receiver i, the term is a constant shift. LeakyReLU is monotonic, so it keeps the order of the shifted scores, and softmax keeps the order too. The top neighbour is therefore set by the sender term alone.

## Lesson 11: How much can message passing tell apart? The WL test

Can a GNN tell any two different graphs apart? Deciding whether two graphs are the same up to renumbering is the **graph isomorphism** problem, and no fast general algorithm is known. A cheap heuristic from 1968, the **Weisfeiler-Lehman (WL) test**, also called colour refinement, turns out to be the exact yardstick for message passing.

WL works like this. Give every node the same colour. In each round, a node's new colour is a fresh label for the pair (its own colour, the multiset of its neighbours' colours). A **multiset** is a set that counts repeats: {red, red, blue} differs from {red, blue}. Repeat until colours stop changing. If two graphs end with different colour counts, they are definitely different.

**Animation: Colour refinement on the toy graph**
1. Round 0: every node has colour 0. Nothing is known yet.
2. Round 1: colours now encode degree. E has one neighbour (colour 0), A, B and D have two (colour 1), C has three (colour 2).
3. Round 2: A and B see neighbours with colours {1, 2}; D sees {0, 2}. D splits off from A and B and gets a new colour, 3.
4. Round 3: no node's signature changes, so the colouring is stable. A and B stay identical, as they should: swapping them is a symmetry of the graph.

```
def wl(edges, n, rounds=3):
    nbrs = [[] for _ in range(n)]
    for i, j in edges:
        nbrs[i].append(j); nbrs[j].append(i)
    col = [0] * n                                # every node starts the same
    for _ in range(rounds):
        sig = [(col[v], tuple(sorted(col[u] for u in nbrs[v])))
               for v in range(n)]                # own colour + neighbour multiset
        palette = {s: k for k, s in enumerate(sorted(set(sig)))}
        col = [palette[s] for s in sig]          # relabel: the "hash"
    return col

def same_histogram(e1, e2, n):
    # run on the disjoint union so both graphs share one palette
    both = e1 + [(i + n, j + n) for i, j in e2]
    col = wl(both, 2 * n)
    return sorted(col[:n]) == sorted(col[n:])

hexagon = [(i, (i + 1) % 6) for i in range(6)]
two_triangles = [(0, 1), (1, 2), (2, 0), (3, 4), (4, 5), (5, 3)]
path4, star4 = [(0, 1), (1, 2), (2, 3)], [(0, 1), (0, 2), (0, 3)]
print("hexagon vs two triangles, WL says same:", same_histogram(hexagon, two_triangles, 6))
print("path vs star, WL says same:", same_histogram(path4, star4, 4))
```
*Colour refinement in about 20 lines, run on the disjoint union of two graphs so both share one palette.*

```
hexagon vs two triangles, WL says same: True
path vs star, WL says same: False
```
*Output of the code above, copied from a real run.*

**Animation: A pair that WL cannot tell apart**
1. Left: a hexagon (one 6-cycle). Right: two separate triangles. Different graphs: one is connected and has no triangles, the other has two triangles.
2. Every node in both graphs has exactly two neighbours. After round 1 all twelve nodes get the same colour, and nothing ever splits them. WL reports "possibly isomorphic".

Xu, Hu, Leskovec and Jegelka (ICLR 2019) proved that WL bounds every message-passing GNN. If such a GNN maps two graphs to different embeddings, WL also tells them apart (their Lemma 2). Conversely, a GNN matches WL exactly if its neighbour aggregation and its readout are **injective**: different multisets always produce different outputs (Theorem 3). Morris et al. (AAAI 2019) proved the same equivalence independently.

So with identical starting features, no message-passing GNN can separate the hexagon from the two triangles. In particular it cannot tell whether a graph contains a triangle in this case, which matters for molecules, where rings are chemistry.

Which aggregators are injective? Take neighbour features as one-hot colours, green $g = (0, 1)$ and red $r = (1, 0)$, and compare three neighbourhoods.

**Animation: What sum, mean and max remember about a multiset**
1. Rows are three different neighbour multisets. Columns are the outputs of sum, mean and max, two numbers each.
2. Sum: all three rows differ. A sum of one-hot vectors is a count of each colour, so it remembers the whole multiset.
3. Mean: rows 1 and 3 match, (0.5, 0.5). Mean remembers proportions, not counts, so {g, r} and {g, g, r, r} collide.
4. Max: all three rows are (1, 1). Max only remembers which colours appear at all, the underlying set.

Xu et al. rank them: sum captures the full multiset, mean its distribution, max only its set. Their **Graph Isomorphism Network** (GIN) therefore sums, and passes the result through a multilayer perceptron, because a single linear layer plus ReLU provably cannot separate some multisets (their Lemma 7). The $(1 + \epsilon)$ factor keeps the node's own vector distinguishable from its neighbours' sum.

$$
h_v^{(k)} = \mathrm{MLP}^{(k)}\Big( (1 + \epsilon^{(k)})\, h_v^{(k-1)} + \sum_{u \in \mathcal{N}(v)} h_u^{(k-1)} \Big)
$$
*GIN's update. Epsilon can be learned or fixed. For graph-level tasks GIN concatenates the summed node vectors from every layer.*

> **warn:** Expressive power is not the same as accuracy. Mean aggregation loses information in theory, yet GCN-style models do well on node classification, where node features are rich and rarely repeat exactly; Xu et al. point out that mean is then as powerful as sum. WL-power matters most when structure itself is the signal, as in molecules and other graph-level tasks.

Ways past the WL limit include higher-order GNNs that pass messages between tuples of nodes (the $k$-GNNs of Morris et al.) and giving nodes extra features that break symmetry, such as the positional and structural encodings that graph transformers add (for example Laplacian eigenvectors or random-walk return probabilities) (lesson 13).

**Quiz:** A node's neighbours have features {r} in one graph and {r, r} in another, where r is the same vector. Which aggregators give the node different results in the two graphs?
A. Only sum
B. Sum, mean and max
C. Only mean
D. None of them

*Answer:* A. Only sum. Sum gives r versus 2r. Mean gives r both times, and max gives r both times. This is exactly the counting information that only sum keeps, which is why GIN uses it.

**Quiz:** Is a GIN more powerful than the WL test at telling graphs apart?
A. Yes, because it learns with an MLP
B. No: at best it is exactly as powerful, and no message-passing GNN exceeds WL
C. Yes, but only with more than 5 layers
D. No, it is strictly weaker than GCN

*Answer:* B. No: at best it is exactly as powerful, and no message-passing GNN exceeds WL. Lemma 2 of Xu et al. caps every message-passing GNN at WL's power. GIN's injective sum plus MLP reaches that cap (Theorem 3). Going beyond needs a different model, such as higher-order GNNs or symmetry-breaking input features.

## Lesson 12: Why deeper is not better: over-smoothing

Image networks go 100 layers deep. GCNs usually stop at 2 or 3. Kipf and Welling's own depth study (their Appendix B) found the best results on Cora, Citeseer and Pubmed with 2 or 3 layers, and that beyond about 7 layers training became difficult without residual connections.

Lesson 6 gives one reason. Each layer is a low-pass filter; stack enough and only the lowest frequency survives. Li, Han and Wu (AAAI 2018) made this precise. A GCN layer is a form of Laplacian smoothing, and repeating it makes nodes' features **converge**: within each connected component, every feature column becomes proportional to the square root of each node's degree, counting its self-loop. All other information is gone. They call this **over-smoothing**.

$$
\lim_{m\to\infty} \hat{A}^{m} w \;\propto\; \tilde{D}^{1/2}\,\mathbf{1} \quad \text{(for a connected graph)}
$$
*Their Theorem 1, specialized to GCN's operator. The self-loops guarantee the graph has no bipartite component, which the proof needs. With several components, each converges to its own multiple of the square-rooted degrees (counting self-loops).*

Watch it happen on the toy graph. Give the nodes two arbitrary features, apply $\hat{A}$ repeatedly with no weights, and rescale each feature column to unit length so only its shape is compared.

**Animation: Feature 1 on the toy graph after k smoothing steps**
1. k = 0: the raw feature (1, 0, 1, 0, 2), scaled to unit length. Very different from the bottom row.
2. k = 1: neighbours mix. A and B already match because they have identical neighbourhoods.
3. k = 2: this is typically where a GCN does its useful work, smoothing within communities.
4. k = 4: the shape is drifting toward the bottom row.
5. k = 8: close to the limit.
6. k = 32: identical to the square root of degree plus 1 (the self-loop), normalized. The second feature column converges to exactly the same vector, so the two features now carry the same information: degree only.

```
import numpy as np
A = np.zeros((5, 5))
for i, j in [(0, 1), (0, 2), (1, 2), (2, 3), (3, 4)]:
    A[i, j] = A[j, i] = 1
At = A + np.eye(5); d = At.sum(1)
Ahat = At / np.sqrt(np.outer(d, d))
H = np.array([[1., 0.], [0., 1.], [1., 1.], [0., 0.], [2., 1.]])
for k in range(33):
    if k in (0, 1, 2, 4, 8, 16, 32):
        cols = H / np.linalg.norm(H, axis=0)     # unit-length columns
        print(k, np.round(cols[:, 0], 3), np.round(cols[:, 1], 3))
    H = Ahat @ H                                 # one GCN layer, no weights
print("sqrt(d~) direction:", np.round(np.sqrt(d) / np.linalg.norm(np.sqrt(d)), 3))
```
*Repeated smoothing on the toy graph. The output below shows k, then feature 1, then feature 2; rows for k = 1, 4 and 16 are left out to save space.*

```
0 [0.408 0.    0.408 0.    0.816] [0.    0.577 0.577 0.    0.577]
2 [0.325 0.325 0.463 0.531 0.542] [0.429 0.429 0.522 0.445 0.402]
8 [0.419 0.419 0.503 0.478 0.409] [0.444 0.444 0.515 0.452 0.371]
32 [0.447 0.447 0.516 0.447 0.365] [0.447 0.447 0.516 0.447 0.365]
sqrt(d~) direction: [0.447 0.447 0.516 0.447 0.365]
```
*Output of the code above, copied from a real run.*

How fast? The gap shrinks roughly by the second-largest eigenvalue magnitude of $\hat{A}$ per step, 0.793 on the toy graph. Measuring the worst distance of either unit-length feature column from the limit line (the sine of the angle between them) gives 0.722, 0.356, 0.264, 0.169, 0.068, 0.011, 0.0 at k = 0, 1, 2, 4, 8, 16, 32. Li et al. note that the mixing is fast on small graphs with many edges between classes.

Li et al. show this on Zachary's karate club graph (34 nodes, two groups): with untrained GCNs of 1 to 5 layers, two layers separate the groups well, and more layers mix them again.

**Animation: Distance from the over-smoothed limit**
1. Worst-case distance of a normalized feature column from the square-root-degree direction (degrees counting self-loops), after k layers with no weights. It decays roughly like 0.793 to the power k.

Real GCN layers interleave weight matrices and ReLUs, so this linear analysis is the mechanism, not a full description. The fixes that work all give each node a way to keep information from shallow layers:

- **Residual connections**: $H^{(l+1)} = \sigma(\hat{A}H^{(l)}W^{(l)}) + H^{(l)}$, tested in Kipf and Welling's Appendix B.
- **Jumping knowledge** networks (Xu et al., 2018) combine every layer's representation of a node at the end, so each node can use whichever range suits it.
- **Separate self and neighbour weights**, as in GraphSAGE's concatenation.
- **DropEdge** (Rong et al., 2020) removes a random set of edges at each training epoch, which slows smoothing and acts as data augmentation.
- **PairNorm** (Zhao and Akoglu, 2020), a normalization layer that keeps node embeddings from all becoming similar.
- **Layer combination** in LightGCN (lesson 16), which averages the embeddings from every layer.

> **warn:** Over-smoothing is not the only reason deep GNNs disappoint. Kipf and Welling also point to harder optimization and overfitting from extra parameters, and most benchmark tasks simply do not need information from far away. The next lesson covers tasks that do.

**Quiz:** A connected graph's features are smoothed by GCN's operator many times. What information survives in each feature column?
A. Only the node degrees, as a vector proportional to the square roots of the degrees counting self-loops
B. Each node's original value, slightly blurred
C. The community labels
D. Nothing at all: every entry becomes 0

*Answer:* A. Only the node degrees, as a vector proportional to the square roots of the degrees counting self-loops. Theorem 1 of Li et al.: the limit lies along the square-root-of-degree vector (each degree counting its self-loop), with only an overall scale left from the original column. The vector is not zero, because A hat has eigenvalue 1, but its shape is set by degrees alone.

**Quiz:** A graph has two connected components, and features are smoothed many times. Can a classifier still tell nodes in different components apart?
A. No: all nodes in the whole graph converge to the same vector
B. Only if the components have the same size
C. Yes: each component converges to its own multiple of the square-rooted degrees, so the scale can differ between components
D. Only with a GAT layer

*Answer:* C. Yes: each component converges to its own multiple of the square-rooted degrees, so the scale can differ between components. The eigenvalue-1 eigenspace of A hat has one direction per connected component, so the limit is a separate multiple on each component. Information never crosses between components, so the components keep whatever separate scales their features had.

## Lesson 13: Long-range tasks: under-reaching and over-squashing

Some predictions depend on nodes far away: whether two ends of a long molecule interact, or whether a variable used at the bottom of a program was defined at the top. Alon and Yahav (ICLR 2021) call the distance a task needs the **problem radius**.

A GNN with fewer layers than the radius suffers **under-reaching**: the distant node is simply outside the receptive field (lesson 3). The obvious fix, more layers, hits a second wall. A node's receptive field grows exponentially with depth in many graphs, but its vector stays the same fixed size. Information from exponentially many nodes is squeezed into a few hundred numbers. They named this **over-squashing**.

**Animation: Nodes a binary tree's root must summarize, by radius**
1. In a binary tree, the root's receptive field at radius r contains 2 to the power r leaves. At r = 3 that is 8.
2. At r = 8 it is 256 leaves, each possibly carrying a distinct label the root needs, all through one fixed-length vector.

They compare it to the bottleneck in sequence-to-sequence RNNs before attention, where a whole sentence had to fit in one vector. In an RNN the history grows linearly; in a GNN it can grow exponentially, so the bottleneck is worse.

Their controlled test, **NeighborsMatch**, uses trees of increasing depth where the answer requires information from the leaves. The models failed to fit even the *training* data once the radius grew: at radius 4, GCN's training accuracy was 70%, and at radius 5 no GNN type fit the training set perfectly. GCN and GIN, which add up all incoming messages before combining them with the receiver, broke one radius earlier than GAT and gated graph networks, which can weight incoming messages using the receiver's own state.

**Animation: A bottleneck: two dense clusters, one bridge**
1. Two well-connected clusters joined by a single edge between L4 and R1. Everything the left side knows about the right must cross that one edge.
2. Messages from R1 to R4 all funnel through R1 into L4. L4's single vector must carry the whole right cluster's information, plus its own.
3. A master node connected to every node (dashed lines, only some drawn) adds a two-step path between any pair, bypassing the bridge.

To show that real benchmark models suffer from this, Alon and Yahav took published, extensively tuned GNNs and changed only the last layer into a **fully-adjacent** layer, where every node is connected to every other node in that layer only. With no other tuning, this cut the error rate by 42% on QM9, 12% on ENZYMES and 4.8% on NCI1.

Other remedies people use:

- **Virtual or master nodes** (Gilmer et al., lesson 4): one node linked to all others.
- **Graph rewiring**: add or move edges where the graph is bottlenecked. Topping et al. (ICLR 2022) define an edge curvature and prove that negatively curved edges cause over-squashing, then rewire based on it.
- **Graph transformers**: all nodes attend to all. The GPS recipe (Rampášek et al., NeurIPS 2022) mixes local message passing, global attention and positional or structural encodings; linear in nodes plus edges only with a linear attention such as Performer.
- **Multi-scale meshes**: GraphCast adds long-range edges from coarse meshes to its message-passing graph (see *Weather and climate foundation models: GraphCast to Aurora*).

> **key:** Over-smoothing and over-squashing are different failures. Over-smoothing: with many layers, all node vectors become alike (lesson 12), usually seen on short-range tasks. Over-squashing: information from far away cannot fit through a small number of paths and a fixed vector size, seen on long-range tasks. Adding layers can make both worse.

**Predict:** A task has problem radius 6, and your 3-layer GNN underfits. A colleague proposes going to 6 layers and changing nothing else. What do you expect?

*Answer:* It fixes under-reaching, since distant nodes are now in range, but it can still fail. Each node must now summarize a 6-hop neighbourhood, possibly thousands of nodes, in the same vector size, so long-range signal gets squashed; Alon and Yahav saw training accuracy itself drop as depth grew. Deeper stacks also smooth more. Adding paths that skip the bottleneck (a fully-adjacent last layer, a master node, rewiring, global attention) attacks the cause directly.

**Quiz:** Which change gives every pair of nodes a path of length 2 without adding a layer?
A. Doubling the hidden vector size
B. Adding a master node connected to every node
C. Switching from sum to mean aggregation
D. Applying dropout to the edges

*Answer:* B. Adding a master node connected to every node. A master node is one hop from everyone, so any two nodes are two hops apart through it. A bigger vector helps carry more information over the same long paths but does not shorten them; mean aggregation and edge dropout change neither path lengths nor bottlenecks.

## Lesson 14: When neighbours disagree: homophily and heterophily

GCN's averaging (lesson 6) quietly assumes that connected nodes are alike. Papers cite papers on the same topic; friends share interests. This tendency is **homophily**. Its opposite, **heterophily**, is common too. Zhu et al. (NeurIPS 2020) list examples: in dating networks most people connect with people of the opposite gender, different amino acid types tend to bond in proteins, and fraudsters connect to accomplices more than to other fraudsters.

Their measure is the **edge homophily ratio** $h$: the fraction of edges whose two endpoints share a label. $h$ near 1 is strong homophily, near 0 strong heterophily.

$$
h = \frac{\lvert\{(u,v) \in E : y_u = y_v\}\rvert}{\lvert E\rvert}
$$
*h is the number of edges whose two endpoints share a label, divided by the total number of edges.*

**Animation: The same graph under two labellings**
1. Labels A, B, C in one class (blue) and D, E in another (orange). Four of the five edges join same-class nodes: h = 0.8.
2. Labels alternate instead: A, C, E in one class, B, D in the other. Only the edge A-C joins same-class nodes: h = 0.2. Averaging neighbours now mixes in the wrong class.

On real benchmarks the effect is large. Zhu et al. report, on the splits used in their paper (random 48%/32%/20% train/validation/test splits, with far more labels than Kipf's 20 per class, so every score is higher than in lesson 5):

- **Texas** (web pages of a university, $h = 0.11$): an MLP that ignores edges scores 81.89%, GCN 59.46%, GAT 58.38%.
- **Cora** ($h = 0.81$): GCN 87.28%, MLP 74.75%.

The graph helps a lot when neighbours agree and hurts a lot when they do not. Treat this as a tendency, not a law: Texas has only 183 nodes, so its test set is a few dozen pages and scores swing by several points between splits, and later work (Platonov et al., ICLR 2023) found well-tuned standard GNNs often do fine on larger heterophilous graphs. Lesson 7's synthetic experiment agrees: with random edges ($h$ about 0.33), our GCN fell below the MLP on all five seeds.

**Animation: Accuracy under heterophily and homophily (Zhu et al., 2020)**
1. Texas, h = 0.11. GCN and GAT fall far below an MLP. GraphSAGE, which keeps the node's own features separate from its neighbours', does about as well as the MLP.
2. Cora, h = 0.81. Every graph model beats the MLP, by 8 to 13 points.

Zhu et al. identify three designs that help under heterophily without hurting under homophily, and combine them in a model called H2GCN:

1. **Separate ego and neighbour embeddings**: keep the node's own vector apart from the aggregated neighbours instead of averaging them together. GraphSAGE's concatenation does this, and it beat GCN under heterophily by up to 23% in their experiments.
2. **Higher-order neighbourhoods**: aggregate 2-hop neighbours directly as well. Under heterophily, the 2-hop neighbourhood can be dominated by same-class nodes even when direct neighbours are not.
3. **Combine intermediate representations** from all layers, as jumping knowledge networks do. With all three, H2GCN-1 scored 84.86% on Texas, above the MLP, and 86.92% on Cora, within half a point of GCN.

> **warn:** Heterophily does not make the graph useless. If fraudsters connect to accomplices, the pattern of a node's neighbours still carries signal; it is just not "my neighbours look like me". Mixing self and neighbours into one average throws that pattern away, which is why separating them matters.

> **tip:** Before training any GNN on a new graph, measure h on the labelled nodes and train a feature-only MLP as a baseline. If the MLP wins, the edges are not helping in the way your layer assumes.

**Quiz:** A graph has 200 edges. 150 of them join nodes with the same label. What is its edge homophily ratio, and should plain GCN averaging help?
A. 0.75; probably yes, most neighbours share the node's label
B. 0.25; no, it is heterophilous
C. 0.75; no, GCN needs h of exactly 1
D. 150; yes

*Answer:* A. 0.75; probably yes, most neighbours share the node's label. h = 150 / 200 = 0.75, closer to Cora (0.81) than to Texas (0.11), so averaging neighbours mostly mixes in same-class information. GCN does not need perfect homophily, just enough that neighbours are informative in the way averaging assumes.

**Quiz:** Which design change from Zhu et al. is the most direct way to stop a node's own features from being washed out by dissimilar neighbours?
A. Add more GCN layers
B. Replace ReLU with ELU
C. Keep separate weights for the node's own vector and for the aggregated neighbours
D. Use a larger learning rate

*Answer:* C. Keep separate weights for the node's own vector and for the aggregated neighbours. Separating ego and neighbour embeddings (design D1, as in GraphSAGE) lets the model weight the node's own features independently of what its neighbours say. More layers would smooth further and make the problem worse.

## Lesson 15: Whole-graph predictions: readout and batching

Graph-level tasks give one answer per graph: is this molecule toxic, what is its energy. The standard benchmark of the early work is **QM9**, about 130,000 small organic molecules, each with 13 properties computed by density functional theory (DFT), an expensive quantum-mechanical simulation. Gilmer et al. note that DFT takes around an hour for one molecule with 9 heavy atoms, and that their trained network is about 300,000 times faster.

The atoms are nodes and the bonds are edges. Gilmer et al.'s node features include the atom type (H, C, N, O or F, one-hot), atomic number, whether the atom accepts or donates electrons, whether it is aromatic, its hybridization and its number of hydrogens. Bond type and distance go on the edges.

After a few message-passing layers, a **readout** turns the set of node vectors into one graph vector. It must be permutation invariant, so the usual choices are sum, mean and max over nodes, possibly after a small network applied to each node. GIN (lesson 11) sums the node vectors from every layer and concatenates the results, because later layers capture larger, more global structure while earlier layers' features sometimes generalize better.

The choice matters. A property that grows with molecule size, such as molecular weight (the sum of atomic masses), is a sum over atoms. A mean readout would report the same value for a molecule and a copy twice its size.

How do you train on a mini-batch of graphs with different sizes? Images are padded or resized to one shape; graphs do not need that. PyG's documentation describes the trick: stack the adjacency matrices along the diagonal into one big graph made of disconnected pieces, and concatenate the node features. Message passing cannot cross between pieces because there are no edges between them, so every layer works unchanged and nothing is padded. A **batch vector** records which graph each node came from, for the readout.

**Animation: Two graphs batched as one block-diagonal adjacency matrix**
1. Graph 0 is a 3-node path (nodes 0, 1, 2); graph 1 is a single edge (nodes 3, 4). Together they form one 5-node graph.
2. Graph 0's adjacency occupies the top-left block.
3. Graph 1's adjacency sits in the bottom-right block, with its node numbers offset by 3.
4. The off-diagonal blocks are all zero: no edge, so no message, ever crosses between the two graphs. Stored sparsely, the zeros cost nothing.

**Animation: Readout with the batch vector**
1. Node features stacked in order, and the batch vector: nodes 0 to 2 belong to graph 0, nodes 3 and 4 to graph 1.
2. A sum readout scatter-adds each node's vector into the row of its graph, exactly like neighbour aggregation in lesson 3, but with the batch vector as the destination.

```
import numpy as np
# two molecules in one batch: a 3-node graph and a 2-node graph
x = np.array([[1., 0.], [0., 1.], [1., 1.],     # graph 0: nodes 0-2
              [2., 0.], [0., 2.]])              # graph 1: nodes 3-4
edge_index = np.array([[0, 1, 1, 2, 3, 4],      # graph 1 edges are offset by 3
                       [1, 0, 2, 1, 4, 3]])
batch = np.array([0, 0, 0, 1, 1])               # which graph each node is in

# sum readout: scatter-add each node row into its graph's row
h_sum = np.zeros((2, 2)); np.add.at(h_sum, batch, x)
h_mean = h_sum / np.bincount(batch)[:, None]
print("sum readout:\n", h_sum)
print("mean readout:\n", np.round(h_mean, 3))
```
*Sum and mean readouts for a batch of two graphs.*

**Predict:** Before reading the output: graph 0's node features are (1,0), (0,1), (1,1); graph 1's are (2,0), (0,2). What are the two sum readouts, and what does that tell you about summing raw features?

*Answer:* Both sums are (2, 2). Two different graphs collide. Raw sums are injective for one-hot features, as Xu et al. note, but not for arbitrary vectors. In general a learned function must transform each node before the sum (their Lemma 5), which is why GIN puts an MLP in every layer. The mean readouts, (0.667, 0.667) and (1, 1), happen to differ here, but mean loses size information in other cases.

```
sum readout:
 [[2. 2.]
 [2. 2.]]
mean readout:
 [[0.667 0.667]
 [1.    1.   ]]
```
*Output of the code above, copied from a real run.*

> **key:** A batch of graphs is just one larger graph with no edges between its parts, plus a vector saying which node belongs to which graph. Message passing needs no change; only the readout uses the batch vector.

**Quiz:** Why does block-diagonal batching need no padding, unlike batching sequences of different lengths into one tensor?
A. Because all graphs in a batch are resized to the same number of nodes first
B. Because node features are concatenated along the node dimension and edges are stored sparsely, so different sizes simply add up
C. Because PyG truncates large graphs
D. Because each graph is processed on a separate GPU

*Answer:* B. Because node features are concatenated along the node dimension and edges are stored sparsely, so different sizes simply add up. Graphs of 3 and 2 nodes become one graph of 5 nodes; the edge lists are concatenated with offsets. Nothing is resized or truncated, and the zero blocks are never stored, as PyG's batching documentation points out.

**Quiz:** You are predicting the total energy of molecules, which grows with the number of atoms. Which readout fits best?
A. Mean over atoms
B. Max over atoms
C. Sum over atoms
D. The vector of the first atom

*Answer:* C. Sum over atoms. A size-dependent (extensive) quantity is naturally a sum of per-atom contributions. Mean would give a molecule and its double the same output, and max ignores how many atoms there are. The first atom depends on numbering.

## Lesson 16: Predicting edges: link prediction and graph recommenders

Edge-level tasks ask whether an edge should exist: will these two people connect, will this user click this item, does this drug affect this protein. The simplest GNN recipe, from Kipf and Welling's 2016 graph auto-encoder (GAE), is to compute node embeddings $Z$ with a GCN, then score a pair by the dot product of their embeddings passed through a sigmoid.

$$
Z = \mathrm{GCN}(X, A), \qquad p(A_{ij} = 1 \mid z_i, z_j) = \sigma\!\left(z_i^{\top} z_j\right)
$$
*The inner-product decoder. Training pushes scores up on observed edges and down on sampled pairs that are not edges.*

Evaluation needs care. Kipf and Welling remove 5% of the citation links for validation and 10% for testing, train on the graph without them, and test whether the model scores the held-out links above an equal number of random non-linked pairs, measured by the area under the ROC (receiver operating characteristic) curve, AUC: the chance that a random held-out link scores above a random non-link, 0.5 for guessing and 1 for perfect. On Cora the GAE reached 91.0 AUC and the variational version 91.4. Random non-links are easy to reject, so AUC against them looks high; the Open Graph Benchmark's link tasks report Hits@K or mean reciprocal rank instead, and simple heuristics such as counting common neighbours are strong baselines that plain GAE can lose to.

The training graph used for message passing must not contain the test edges. If it does, a target edge's two endpoints exchange messages directly and the model learns to recognize the edge it is supposed to predict.

> **warn:** In link prediction, the edges you score must be hidden from the message-passing graph during training. Libraries provide edge-splitting utilities for this; a split that only hides the labels but leaves the edges in `edge_index` leaks the answer.

Recommendation is link prediction on a **bipartite** graph: users on one side, items on the other, an edge for each interaction. *Recommender systems and cold start* covers matrix factorization and the BPR ranking loss; GNNs add the neighbourhood.

**PinSage** (Ying et al., KDD 2018) brought GraphSAGE-style models to Pinterest: a graph of 3 billion nodes (pins and boards) and 18 billion edges, trained on 7.5 billion examples. Instead of uniform sampling it picks each node's neighbourhood with short random walks and weights neighbours by visit counts (**importance pooling**). A producer-consumer pipeline builds mini-batches on CPUs while GPUs train, a curriculum feeds harder negative examples over time, and a MapReduce job computes embeddings for all nodes after training.

**LightGCN** (He et al., SIGIR 2020) went the other way. Ablating an earlier model, Neural Graph Collaborative Filtering (NGCF), on user-item data, they found the feature transformation matrices and nonlinear activations did not help collaborative filtering, and removing both together improved accuracy. Nodes there have only ID embeddings, no rich features to transform. LightGCN keeps only normalized neighbour averaging, then averages the embeddings from every layer, which they also motivate as a defence against over-smoothing (lesson 12). The only trainable parameters are the layer-0 embeddings.

$$
E^{(k+1)} = D^{-1/2} A D^{-1/2} E^{(k)}, \qquad E = \sum_{k=0}^{K} \alpha_k E^{(k)}, \quad \alpha_k = \frac{1}{K+1}, \qquad \hat{y}_{ui} = e_u^{\top} e_i
$$
*A is the user-item bipartite adjacency, with no self-loops. The paper found uniform layer weights 1/(K+1) work well.*

**Animation: A tiny user-item graph**
1. Three users and four items. u1 interacted with i1 and i2, u2 with i2 and i3, u3 with i3 and i4.
2. Should u1 be shown i3 or i4 next? u1 shares i2 with u2, who also took i3. That 3-hop path is the collaborative signal.
3. With K = 2 layers, u1's final embedding mixes in i2 and u2, and i3's mixes in u2 and i2. Their dot product picks up the shared neighbourhood.

Run LightGCN by hand with 2-dimensional starting embeddings u1 = u2 = (-1, 1), u3 = (-0.5, -1), i1 = (1, 0.5), i2 = (-1, 1), i3 = (1, 0), i4 = (-1, -1). Before any propagation, u1's dot-product scores for i1 to i4 are -0.5, 2, -1, 0: among items u1 has not seen, i4 beats i3. After two LightGCN layers and layer averaging they are 0.487, 1.226, -0.062, -0.401: i3 now beats i4, because the graph says u1's taste overlaps with u2's.

**Animation: User-item scores before and after propagation**
1. Raw dot products of the starting embeddings. For u1, unseen i4 (0) scores above unseen i3 (-1).
2. After K = 2 LightGCN layers with uniform layer weights. For u1, i3 (-0.062) now scores above i4 (-0.401). Training would adjust the layer-0 embeddings so these scores fit observed interactions.

**Quiz:** A team trains a link predictor and reports 0.99 AUC. Their training `edge_index` contains every edge, and they evaluate on a random 10% of those edges plus random non-edges. What is the most likely problem?
A. The test edges were visible to message passing during training, so the model can detect them directly
B. The model is underfitting
C. AUC cannot be used for link prediction
D. They should have used a mean readout

*Answer:* A. The test edges were visible to message passing during training, so the model can detect them directly. If test edges are in the message-passing graph, each test pair already exchanged messages, which makes it easy to score high. The held-out edges must be removed from the training graph, as the GAE evaluation does.

**Quiz:** Why could removing feature transformations and nonlinearities improve a GNN recommender like LightGCN?
A. Because sparse matrix products cannot be combined with ReLU
B. Because bipartite graphs cannot use weight matrices
C. Because it makes the model inductive
D. Because the nodes only carry learned ID embeddings, so extra transformations add parameters and training difficulty without adding information

*Answer:* D. Because the nodes only carry learned ID embeddings, so extra transformations add parameters and training difficulty without adding information. He et al.'s ablation found that on ID-only collaborative filtering data these components did not help and made training harder. With rich node features the trade-off can differ. LightGCN still learns one embedding per node, so it is transductive.

## Lesson 17: GNNs in practice: libraries, scale and where they are used

Under the hood, every layer in this course reduces to the two primitives from lesson 3: **gather** sender vectors along edges, then **scatter** (sum, mean or max) them into receivers, or equivalently a sparse matrix times a dense matrix. Libraries such as PyTorch Geometric and the Deep Graph Library implement these efficiently on GPUs and wrap them in ready-made layers.

The model below is Kipf and Welling's two-layer GCN in PyG. It uses the `GCNConv` layer, whose documented defaults add self-loops and apply the symmetric normalization from lesson 5.

```
import torch
from torch_geometric.nn import GCNConv

class GCN(torch.nn.Module):
    def __init__(self, in_dim, hidden, num_classes):
        super().__init__()
        self.conv1 = GCNConv(in_dim, hidden)       # adds self-loops, normalizes
        self.conv2 = GCNConv(hidden, num_classes)

    def forward(self, x, edge_index):
        x = self.conv1(x, edge_index).relu()
        x = torch.nn.functional.dropout(x, p=0.5, training=self.training)
        return self.conv2(x, edge_index)           # class scores per node
```
*A two-layer GCN in PyTorch Geometric, matching the paper's architecture (16 hidden units and dropout 0.5 in the paper's Cora setup). Not run here: no output is shown.*

Defaults worth knowing, from the PyG documentation:

- `GCNConv`: `normalize=True` and self-loops added; `cached=True` (off by default) reuses the normalized matrix across calls, which suits transductive training on one fixed graph.
- `SAGEConv`: `aggr="mean"` and `root_weight=True`, giving $W_1 x_i + W_2\,\mathrm{mean}_j x_j$. The paper's L2 normalization of outputs is off unless you pass `normalize=True`.
- `GATConv`: `heads=1`, `concat=True`, `negative_slope=0.2`, self-loops added. Set `heads` yourself to get the paper's multi-head setup.
- `GINConv` takes the MLP as an argument and implements the $(1+\epsilon)$ update from lesson 11.

Scale decides much of the design. Full-batch training (lesson 7) is simplest and exact, but memory grows with the graph: in Kipf and Welling's timing test on random graphs, the GPU version ran out of memory at their largest size, 10 million edges, while the CPU version still ran. Beyond that you sample, as GraphSAGE and PinSage do, or partition the graph: [Cluster-GCN](https://arxiv.org/abs/1905.07953) (Chiang et al., KDD 2019) splits it into dense clusters and trains on a few clusters at a time. OGB's node benchmarks span this range: ogbn-arxiv has 169,343 nodes and 1,166,243 edges, ogbn-products 2,449,029 nodes and 61,859,140 undirected edges, and ogbn-papers100M 111,059,956 nodes and 1,615,685,872 edges.

**Animation: Choosing a starting point**
1. Start from the task: one answer per node, per edge, or per graph.
2. Node tasks on a graph that fits in memory: a 2-layer GCN or GAT, full batch. Check homophily first; if it is low, separate self and neighbour weights as GraphSAGE does.
3. Huge or growing graphs where new nodes arrive: an inductive, sampled model in the GraphSAGE or PinSage style.
4. Edge tasks: node embeddings plus a pair scorer, with test edges removed from the training graph. LightGCN is a strong baseline for user-item data.
5. Graph tasks such as molecules: an MPNN or GIN with edge features and a sum readout; add a master node or global attention if long-range effects matter.

Message passing appears in many other courses in this catalog:

- *Weather and climate foundation models: GraphCast to Aurora*: GraphCast runs 16 message-passing layers on a multi-resolution mesh of the globe.
- *AI for materials discovery: stability, GNoME and MatterGen*: GNN energy models over atoms and bonds in crystals.
- *Protein design with diffusion over residue frames*: ProteinMPNN, a message passing network over a protein's residues.
- *Local feature matching: Harris, SIFT, ORB and RANSAC*: SuperGlue matches keypoints with an attention-based GNN.
- *ML for systems: learned indexes, caching and scheduling*: Decima embeds job graphs with a GNN to schedule them.

> **tip:** A practical checklist: train a feature-only MLP baseline; measure homophily; start with 2 layers; add residual or jumping-knowledge connections before going deeper; evaluate inductively if production will see new nodes; and for link prediction, hide test edges from message passing.

**Quiz:** A payments company has a transaction graph with 500 million accounts and thousands of new accounts per hour, and wants a fraud score for each new account within seconds. Which approach fits best?
A. A full-batch GCN retrained every time an account is added
B. A sampled, inductive model in the GraphSAGE style that computes an embedding from the new account's features and sampled neighbours
C. DeepWalk embeddings looked up from a table
D. A graph-level GIN over the whole transaction graph

*Answer:* B. A sampled, inductive model in the GraphSAGE style that computes an embedding from the new account's features and sampled neighbours. The graph is too large for full-batch training, new nodes arrive constantly, and answers are needed quickly: that is exactly the inductive, sampled setting. A DeepWalk table has no rows for new accounts, and one graph-level prediction would not score individual accounts.

**Quiz:** Which of these is a documented default of PyG's GCNConv?
A. It does not add self-loops unless asked
B. It uses 8 attention heads
C. It applies the symmetric degree normalization of the GCN paper
D. It concatenates the node's own vector with the neighbour mean

*Answer:* C. It applies the symmetric degree normalization of the GCN paper. GCNConv normalizes by default (normalize=True) and adds self-loops, matching lesson 5. Attention heads belong to GATConv, and concatenating self with neighbours is SAGEConv's root_weight behaviour.

## Sources

- [Kipf and Welling (2017), Semi-Supervised Classification with Graph Convolutional Networks](https://arxiv.org/abs/1609.02907)
- [Hamilton, Ying and Leskovec (2017), Inductive Representation Learning on Large Graphs (GraphSAGE)](https://arxiv.org/abs/1706.02216)
- [Velickovic et al. (2018), Graph Attention Networks](https://arxiv.org/abs/1710.10903)
- [Brody, Alon and Yahav (2022), How Attentive are Graph Attention Networks? (GATv2)](https://arxiv.org/abs/2105.14491)
- [Gilmer et al. (2017), Neural Message Passing for Quantum Chemistry](https://arxiv.org/abs/1704.01212)
- [Xu, Hu, Leskovec and Jegelka (2019), How Powerful are Graph Neural Networks? (GIN)](https://arxiv.org/abs/1810.00826)
- [Morris et al. (2019), Weisfeiler and Leman Go Neural: Higher-order Graph Neural Networks](https://arxiv.org/abs/1810.02244)
- [Bruna et al. (2014), Spectral Networks and Locally Connected Networks on Graphs](https://arxiv.org/abs/1312.6203)
- [Defferrard, Bresson and Vandergheynst (2016), Convolutional Neural Networks on Graphs with Fast Localized Spectral Filtering](https://arxiv.org/abs/1606.09375)
- [Li, Han and Wu (2018), Deeper Insights into Graph Convolutional Networks for Semi-Supervised Learning](https://arxiv.org/abs/1801.07606)
- [Alon and Yahav (2021), On the Bottleneck of Graph Neural Networks and its Practical Implications](https://arxiv.org/abs/2006.05205)
- [Topping et al. (2022), Understanding over-squashing and bottlenecks on graphs via curvature](https://arxiv.org/abs/2111.14522)
- [Zhu et al. (2020), Beyond Homophily in Graph Neural Networks: Current Limitations and Effective Designs](https://arxiv.org/abs/2006.11468)
- [Xu et al. (2018), Representation Learning on Graphs with Jumping Knowledge Networks](https://arxiv.org/abs/1806.03536)
- [Rong et al. (2020), DropEdge: Towards Deep Graph Convolutional Networks on Node Classification](https://arxiv.org/abs/1907.10903)
- [Zhao and Akoglu (2020), PairNorm: Tackling Oversmoothing in GNNs](https://arxiv.org/abs/1909.12223)
- [Rampasek et al. (2022), Recipe for a General, Powerful, Scalable Graph Transformer (GPS)](https://arxiv.org/abs/2205.12454)
- [Kipf and Welling (2016), Variational Graph Auto-Encoders](https://arxiv.org/abs/1611.07308)
- [Ying et al. (2018), Graph Convolutional Neural Networks for Web-Scale Recommender Systems (PinSage)](https://arxiv.org/abs/1806.01973)
- [He et al. (2020), LightGCN: Simplifying and Powering Graph Convolution Network for Recommendation](https://arxiv.org/abs/2002.02126)
- [PyTorch Geometric docs: Creating Message Passing Networks](https://pytorch-geometric.readthedocs.io/en/latest/notes/create_gnn.html)
- [PyTorch Geometric docs: Advanced Mini-Batching](https://pytorch-geometric.readthedocs.io/en/latest/advanced/batching.html)
- [PyTorch Geometric docs: GATConv (the GCNConv, SAGEConv and GINConv pages sit alongside it)](https://pytorch-geometric.readthedocs.io/en/latest/generated/torch_geometric.nn.conv.GATConv.html)
- [Open Graph Benchmark: node property prediction datasets](https://ogb.stanford.edu/docs/nodeprop/)

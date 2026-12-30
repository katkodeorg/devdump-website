# Self-play and self-improvement: how models learn from their own output

How AlphaZero, STaR, ReST-EM, SPIN, Self-Rewarding, V-STaR, Absolute Zero, R-Zero and AlphaProof turn a model's own samples into training data, and what each loop's judge limits.

LLMs and training · Advanced · 9 lessons · about 135 minutes · https://devdump.katkode.com/courses/self-play-self-improvement

Why it matters: Self-improvement loops combine RL with self-generated data.

Prerequisites: [GRPO and RLVR: RL with verifiable rewards](https://devdump.katkode.com/courses/grpo-rlvr.md), [Synthetic data and model collapse](https://devdump.katkode.com/courses/synthetic-data-model-collapse.md)

## What you will learn

- Explain why self-generated data improves a model only when search, a verifier or a judge adds information
- Run an AlphaZero-style MCTS by hand, including backup with the two-player sign flip, and explain why visit counts are the target
- Compute how samples per problem and success rate decide what a STaR or ReST-EM loop can learn
- Build a small STaR loop with rationalization and measure what its final-answer filter lets through
- Estimate the share of lucky false-positive rationales a final-answer filter keeps
- Compute the generation-verification gap and explain why iterative self-improvement saturates
- Compare SPIN, Self-Rewarding, Meta-Rewarding and Absolute Zero by signal source and ceiling
- Place SPAG, SPIRAL, R-Zero and AlphaProof by the judge each relies on

## Lesson 1: Why a model can teach itself: improve, then distill

From the prerequisite courses you know two facts that seem to clash. RLVR with GRPO improves a model using rewards from an automatic checker. Model collapse shows that a model trained again and again on its own samples loses information, starting with rare cases. This course is about loops where a model does generate its own training data and still gets better. The central question for every method: **where does the new information come from?**

Every working loop has the same two steps. An **improvement operator** turns the current model into a stronger but slower or more expensive policy: a tree search, many samples filtered by a checker, or a judge that ranks answers. Then **distillation** trains the fast model to imitate that stronger policy. The improved model makes the operator stronger next round.

Anthony et al. (2017) named this **Expert Iteration** (ExIt): an *apprentice* (a neural network) imitates an *expert* (a Monte Carlo tree search, or MCTS, that uses the apprentice to guide it). Monte Carlo means the search judges each move by averaging the results of many simulated continuations instead of solving the game exactly. AlphaGo Zero and AlphaZero (Silver et al., 2017) run the same loop, starting from random weights and knowing only the game rules.

**Animation: Expert iteration as AlphaZero runs it**
1. The apprentice is one neural network. For a position s it outputs move probabilities p (an instant guess) and a value v (expected outcome). It starts from random weights.
2. The expert is a tree search that calls the network many times (800 simulations per move in AlphaZero). Looking ahead makes it stronger than the network alone, but far slower.
3. Both players pick moves with the search. At the end the game rules score the result: z is +1, 0 or -1. This outcome is the only ground truth in the loop.
4. Every position becomes a training example with two targets: the search's move distribution and the final outcome z.
5. Training pulls p toward the search policy and v toward z. The better network makes the next search stronger, which produces better targets: the loop closes.

$$
l = (z - v)^2 - \pi^{\top} \log \mathbf{p} + c\,\lVert \theta \rVert^2
$$
*AlphaZero's loss for one position. (p, v) are the network's outputs, pi is the search's move distribution (visit counts), z the game outcome, c the weight-decay strength.*

The cross-entropy term, $-\pi^{\top}\log \mathbf{p}$, is minus the sum over moves of $\pi_a \log p_a$. It is smallest when $\mathbf{p}$ equals $\pi$, so it pulls the network's instant guess $\mathbf{p}$ toward $\pi$, the distribution of moves the search actually explored. The squared term pulls the value $v$ toward the real outcome $z$. The last term is weight decay: it adds the squared size of all the weights $\theta$, so training prefers small weights, a standard guard against overfitting. Why is $\pi$ better than $\mathbf{p}$? Because the search combines the **prior** (the network's move probabilities $\mathbf{p}$ before any search, written $P$ below) with look-ahead: it spends simulations on moves, measures how good they turn out, and shifts visits toward the ones that score well. One **simulation** is one trip from the current position down the search tree to a position not yet evaluated; the network scores that position, and its value is credited to every move on the path.

To see that shift with numbers, take one position with 4 legal moves. The network's prior is $P = (0.50, 0.30, 0.15, 0.05)$ for moves a, b, c, d. In this simplified toy each move leads to a position whose value is fixed: 0.45, 0.70, 0.40, 0.30 (a real search expands a deep tree and gets values from the value head, the part of the network that outputs $v$; the part that outputs $p$ is the policy head; lesson 2 runs that full search).

Each simulation picks the move with the highest score under the **pUCT** rule used by the AlphaZero family (ties go to the higher prior). The name stands for predictor plus UCT, Upper Confidence bounds applied to Trees. Classic UCT (Kocsis and Szepesvari, 2006) scores each move by its average value plus an optimism bonus that shrinks as the move is tried more; the predictor version scales that bonus by the network's prior. In words: the score is the measured value $Q(a)$, plus $P(a)$ times the square root of all visits so far, divided by 1 plus this move's own visits, times a factor that grows very slowly. A move the network likes but has rarely tried gets a large bonus, and every visit to it shrinks the bonus. The constants come from MuZero (Schrittwieser et al., 2020), DeepMind's successor to AlphaZero that also learns its own model of the game rules, so the rule is written here in MuZero's form:

$$
a^{*} = \arg\max_a \Big[ Q(a) + P(a)\,\frac{\sqrt{\sum_b N(b)}}{1 + N(a)} \Big( c_1 + \log \frac{\sum_b N(b) + c_2 + 1}{c_2} \Big) \Big]
$$
*N(a) counts visits, Q(a) is the mean value seen (0 while unvisited). With c1 = 1.25 and c2 = 19652, the log term stays below 0.04 for 800 simulations, so the bonus is about 1.25 P(a) sqrt(total) / (1 + N(a)).*

**Predict:** The prior favors move a (0.50) but move b is actually better (0.70 versus 0.45). After 800 simulations, roughly what share of the visits goes to b?

*Answer:* **711 of 800, or 0.889.** Move a gets only 68 (0.085). The prior decides where the first simulations go, but the bonus term decays like $1/(1+N)$ while $Q$ is a measured average, so after a few dozen visits the values dominate. The script that runs this rule exactly gives visits 68, 711, 17, 4.

**Animation: Prior versus search visits at one position (toy)**
1. The network's prior p: it likes move a (0.50). Simplified toy: each move's result has a fixed value (a 0.45, b 0.70, c 0.40, d 0.30) instead of a deep search tree.
2. After 10 simulations: visits 4, 6, 0, 0. The prior sent the first simulation to a, but b's higher value already wins most visits.
3. After 50 simulations: 13, 34, 3, 0. The exploration bonus shrinks like 1/(1+N), so the measured value Q matters more with every visit.
4. After 200 simulations: 31, 160, 7, 2.
5. After 800 simulations: 68, 711, 17, 4. The visit distribution, 0.085 / 0.889 / 0.021 / 0.005, is the training target for p. It is a better policy than the prior.
6. Round 2, assuming training fits the target exactly: the new prior is the old visit share, and a fresh 800-simulation search gives 10, 788, 2, 0. Simplified: the toy keeps move values fixed; in real training the value head is retrained too.
7. Round 3: 0, 800, 0, 0. The policy has sharpened onto b. Move d now has prior 0 and gets no visits at all, so if its value estimate were wrong the loop could never discover it.

> **key:** The search policy is a better policy than the network that guided it. Training the network to imitate it is **policy improvement by imitation**. No human labels are used, but new information does enter the loop: from look-ahead, and from the game rules that score every finished game.

The last two scenes show the double edge. If the values are right, iterating sharpens the policy onto the best move. If an estimate is wrong, the loop can lock in the mistake, because a move with prior 0 gets no exploration bonus. AlphaZero counters this by adding **Dirichlet noise** to the root prior, the prior at the position where each search starts. A Dirichlet distribution produces random probability vectors. AlphaZero draws one, $\eta$, and searches with $0.75\,P + 0.25\,\eta$, so every legal move keeps some prior and therefore some exploration bonus. Its parameter $\alpha$ sets how spiky the noise is: a small $\alpha$ puts most of the noise on a few random moves. AlphaZero scaled $\alpha$ inversely to the typical number of legal moves, giving 0.3, 0.15 and 0.03 for chess, shogi and Go. It also samples training moves in proportion to visit counts instead of always playing the most visited move, so lower-ranked moves still get played and scored.

AlphaGo Zero also *gated* each new network: it replaced the best player only if it won by a 55% margin. AlphaZero dropped the gate and keeps updating one network. Trained for 700,000 steps, each on a batch of 4,096 positions, it passed Stockfish, the 2016 world computer chess champion built on hand-tuned evaluation rules, in chess after about 4 hours (300,000 steps).

> **warn:** A common misconception: self-play means no external signal. Games have a perfect, free judge: the rules decide who won. Take that away and a model playing against itself only amplifies its own beliefs, which is the collapse setting from the prerequisite course.

**Quiz:** Why does training the policy head on MCTS visit counts improve the network instead of just copying it?
A. Visit counts are smoother than the prior, so the cross-entropy loss is lower
B. The search samples at a higher temperature, so the targets are more diverse
C. The search mixes the prior with measured look-ahead values, so the visit counts differ from the prior where look-ahead finds better moves
D. The visit counts include moves from human expert games

*Answer:* C. The search mixes the prior with measured look-ahead values, so the visit counts differ from the prior where look-ahead finds better moves. The search is an improvement operator: it starts from the prior and moves visits toward moves whose measured values are higher. In the toy, the prior said 0.30 for b and the search said 0.889. Imitating that difference is the improvement. AlphaZero uses no human games.

**Quiz:** After three rounds in the toy, move d has prior 0. Suppose d was actually the best move and its value estimate was wrong. What happens in later rounds without exploration noise?
A. d is never visited, because its exploration bonus is P(d) times something, which is 0, and its Q stays 0
B. 800 simulations are enough that the search reaches d eventually
C. The value loss on z will raise P(d) automatically
D. The gate at 55% will reject the network and restore d

*Answer:* A. d is never visited, because its exploration bonus is P(d) times something, which is 0, and its Q stays 0. The pUCT bonus is proportional to the prior. With P(d) = 0 and an unvisited Q of 0, d never has the highest score, so the search never looks at it and the outcome z never reflects it. This is exactly why AlphaZero adds Dirichlet noise to the root prior during self-play.

## Lesson 2: Inside the search tree: selection, expansion, evaluation and backup

Lesson 1's toy searched one level with fixed values. A real AlphaZero search grows a tree several moves deep, asks the network about each new position, and passes what it learns back up to the root. To watch every number, take the smallest game with real depth, **Nim with 5 stones**: players alternate taking 1 or 2 stones, and whoever takes the last stone wins. You move first. The right move is take 2: it leaves 3, and whatever the opponent takes, you take the rest. A pile that is a multiple of 3 is lost for the player to move.

The tree stores positions as **nodes** and moves as **edges**. In AlphaGo Zero each edge keeps four numbers: the visit count $N$, the total value $W$ of all evaluations passed through it, the mean value $Q = W/N$, and the prior $P$ from the policy head. Classic MCTS finishes each simulation with a random playout to the end of the game and selects moves by value and visit counts alone. AlphaGo Zero changes two things: there are no random playouts to the end of the game, because the value head scores the new position instead, and selection uses the prior through pUCT.

Our toy network, by pile size, for the player to move:

- Priors: at 5 stones take 1 gets 0.6 and take 2 gets 0.4 (it prefers the losing move); at 4 and 3, 0.5 each; at 2, take 1 gets 0.4 and take 2 gets 0.6; at 1 only take 1 is legal.
- Values: 5 stones +0.2, 4 stones +0.1, 3 stones -0.1, 2 stones +0.4, 1 stone +0.6. They all have the right sign (5, 4, 2 and 1 stones are wins for the player to move, 3 is a loss), but all are far from the true +1 or -1.

A position with 0 stones is a finished game: the player to move has lost, so its value is exactly -1 and no network is needed.

One **simulation** runs four phases, following AlphaGo Zero's Methods section (which merges expansion and evaluation into one step):

1. **Selection**: from the root, while the current node has children, move to the child with the highest $Q + U$, where $U = c\,P\sqrt{\sum_b N_b}/(1+N)$ is the pUCT bonus (here $c = 1.25$; lesson 1's MuZero form is the same at these small counts). At a node whose children are all unvisited every score is 0; we break the tie by the higher prior, an implementation choice.
2. **Expansion**: the leaf gets one child per legal move, with priors from the policy head.
3. **Evaluation**: the value head gives $v$ for the player to move at the leaf (or the exact -1 at a finished game).
4. **Backup**: walk back to the root, adding 1 to $N$ and the value to $W$ on every edge of the path.

$$
N(s_k,a_k) \mathrel{+}= 1, \qquad W(s_k,a_k) \mathrel{+}= (-1)^{L-k}\, v, \qquad Q(s_k,a_k) = \frac{W(s_k,a_k)}{N(s_k,a_k)}, \quad k = L-1, \dots, 0
$$
*The path is s_0 (root), a_0, s_1, ..., s_L (leaf). v is for the player to move at s_L, so the last move (made by the other player) gets -v, the move before it +v, and so on: the sign flips at every ply.*

The sign flip is the two-player part. Each $Q$ is stored from the point of view of the player who chose that edge, so at every node the selection rule simply maximizes, whoever is to move. AlphaGo Zero's value $v$ estimates the probability that the current player wins, and MuZero's published pseudocode makes the flip explicit: a node adds the value if its player matches the leaf's player, and its negative otherwise.

**Animation: Twelve simulations of AlphaZero-style MCTS on 5-stone Nim**
1. Simulation 1: the root has no children yet, so it is the leaf. Expand it (priors 0.6 for take 1, 0.4 for take 2) and evaluate it: v = 0.2. Badges show visits N and mean value Q for the player who moved into a node.
2. Simulation 2: no child is visited, so every bonus is 0 and the tie goes to the higher prior, take 1. The value head says 4 stones is worth +0.1 for the opponent, so your Q for take 1 is -0.10.
3. Simulation 3: take 1 scores -0.10 + 1.25 x 0.6 x 1/2 = 0.275, take 2 scores 0 + 1.25 x 0.4 x 1/1 = 0.5. Take 2 wins; 3 stones is worth -0.1 to the opponent, so your Q for take 2 is +0.10.
4. Simulation 4 goes one ply deeper and expands 2 stones, where you are to move: v = +0.4 for you. Backup flips the sign each ply: the opponent's edge gets -0.4, yours gets +0.4, so Q for take 2 is (0.1 + 0.4) / 2 = 0.25.
5. Simulations 5 and 6: one visit deepens take 1 (3 stones under it, worth -0.1 to you, so +0.1 for the opponent's move), one reaches 1 stone (v = +0.6 for you). Q for take 2 is now (0.1 + 0.4 + 0.6) / 3 = 0.367.
6. Simulation 7 reaches a finished game: you took the last stone. No network call: the rules give -1 to the player to move (the opponent), so +1 is backed up for your move, -1 for theirs, +1 at the root edge.
7. After 12 simulations: take 2 has 9 visits and Q +0.79, take 1 has 2 and Q -0.10. Under take 2 both opponent replies now look lost (Q -0.85, -0.90), which the value head (-0.1 at 3 stones) barely knew.

**Predict:** Just after simulation 3, take 1 has N = 1, Q = -0.10 and take 2 has N = 1, Q = +0.10, so the root's children hold 2 visits in total. Which root move does simulation 4 select, and why?

*Answer:* **Take 2.** Its score is $0.10 + 1.25 \times 0.4 \times \sqrt{2}/2 = 0.454$; take 1 scores $-0.10 + 1.25 \times 0.6 \times \sqrt{2}/2 = 0.430$. The prior still favors take 1, but take 2's measured value now outweighs the difference. From here the gap widens: each backup from below take 2 brings values of +0.4, +0.6 and then +1.

```
import math
PRIOR = {5: {1: .6, 2: .4}, 4: {1: .5, 2: .5}, 3: {1: .5, 2: .5},
         2: {1: .4, 2: .6}, 1: {1: 1.0}}           # toy policy head
VALUE = {5: .2, 4: .1, 3: -.1, 2: .4, 1: .6}       # toy value head, player to move

class Node:
    def __init__(s, pile, prior):
        s.pile, s.P, s.N, s.W, s.kids = pile, prior, 0, 0.0, {}
    def Q(s):                     # mean value for the player who moved INTO s
        return s.W / s.N if s.N else 0.0

def pick(node, c=1.25):           # pUCT; ties go to the higher prior
    tot = sum(k.N for k in node.kids.values())
    return max(node.kids.values(),
               key=lambda k: (k.Q() + c * k.P * math.sqrt(tot) / (1 + k.N), k.P))

def simulate(root):
    path = [root]
    while path[-1].kids:          # 1. selection
        path.append(pick(path[-1]))
    leaf = path[-1]
    if leaf.pile == 0:            # game over: the player to move has lost
        v = -1.0
    else:                         # 2. expansion, 3. evaluation by the value head
        leaf.kids = {a: Node(leaf.pile - a, p) for a, p in PRIOR[leaf.pile].items()}
        v = VALUE[leaf.pile]
    for n in reversed(path):      # 4. backup, sign flips every ply
        n.N += 1
        n.W -= v                  # credit the player who moved into n
        v = -v

root = Node(5, 1.0)
for _ in range(12):
    simulate(root)
for a, k in root.kids.items():
    print(f"take {a}: N={k.N} Q={k.Q():+.3f} pi(tau=1)={k.N / (root.N - 1):.3f}")
```
*The whole search in about 40 lines (Python, standard library only). Real output:
take 1: N=2 Q=-0.100 pi(tau=1)=0.182
take 2: N=9 Q=+0.789 pi(tau=1)=0.818
The first simulation expands the root itself, so the children hold 11 of the 12 visits.*

The search turned a prior of (0.6, 0.4) into visit counts (2, 9). That is the policy target $\pi$ from lesson 1. Why train on visits and not on $Q$? A move's $Q$ is an average over however many evaluations reached it: take 1's -0.10 rests on two shallow guesses from the value head. Visits combine prior and value and pile up only where the search kept confirming a move, so they measure how much the search trusts it. The AlphaGo Zero paper reports that these search probabilities usually select much stronger moves than the network's raw policy, which is why imitating them improves the network.

Turning visits into a move uses a **temperature** $\tau$: $\pi(a) \propto N(a)^{1/\tau}$. With $\tau = 1$, moves are played in proportion to visits; as $\tau \to 0$, the most visited move is always played. In AlphaGo Zero's self-play the first 30 moves of each game use $\tau = 1$, so the games reach a diverse set of positions, and the rest use $\tau \to 0$; evaluation games always pick the most visited move. MuZero's pseudocode for board games uses the same 30-move switch. The policy target stays the visit distribution at the root.

**Animation: From prior to move choice at the 5-stone root**
1. The network's prior: 0.6 on take 1, the losing move.
2. Visit shares after 12 simulations, tau = 1: 2/11 = 0.182 and 9/11 = 0.818. This is the training target and, early in a game, the move distribution.
3. tau = 0.5 squares the counts before normalizing: 4/85 = 0.047 and 81/85 = 0.953.
4. tau near 0, used after move 30 and in evaluation games: always the most visited move.

Search work is not thrown away between moves. After you play take 2, the node for 3 stones becomes the new root, and AlphaGo Zero keeps its subtree with all its statistics (here 9 visits, and both opponent replies already explored) while the rest of the tree is discarded. The next search starts from that knowledge instead of from zero. Simplified: the real search also adds Dirichlet noise at the root (lesson 1), runs 800 or 1,600 simulations in parallel threads, and AlphaGo Zero evaluates leaves under a random board rotation or reflection.

> **key:** Backup is where look-ahead becomes knowledge: exact outcomes and value estimates deep in the tree are averaged into the root's $Q$ values, with the sign flipped at every ply so each player maximizes their own result. The visit counts that result are the improved policy the network imitates.

> **warn:** A common bug: backing up $v$ with the same sign at every level. Then the edge into a leaf is credited with the value for the player who did not choose it, and each player's search prefers moves that are good for the opponent. Store each $Q$ from the point of view of the player who made the move, and flip the sign once per ply.

**Quiz:** In a two-player search, the backup adds +v to every edge on the path, where v is the value for the player to move at the leaf. What goes wrong?
A. Nothing; Q is symmetric between players
B. The search spends too many visits on the prior
C. Every second level is credited from the wrong player's view, so selection there favors moves that help the opponent
D. Visit counts stop growing

*Answer:* C. Every second level is credited from the wrong player's view, so selection there favors moves that help the opponent. The player to move at the leaf did not choose the last edge; the opponent did. Crediting that edge with +v rewards the opponent's move for being good for you. Flipping the sign at each ply keeps every Q in the chooser's point of view.

**Quiz:** After the 12 simulations you play take 2. What does the next search start with at its root (3 stones, opponent to move)?
A. An empty tree, because each move needs a fresh search
B. The retained subtree: the 3-stone node keeps its visits and both explored replies with their N and Q
C. Only the prior from the network, since Q values are reset after each move
D. The whole old tree including the take 1 branch

*Answer:* B. The retained subtree: the 3-stone node keeps its visits and both explored replies with their N and Q. AlphaGo Zero reuses the tree: the child for the played move becomes the new root, its subtree is kept with all statistics, and the rest of the tree is discarded. The 9 visits already spent under take 2 count toward the next decision.

## Lesson 3: STaR and ReST-EM: sample, keep what is correct, fine-tune

Language reasoning has no game tree, but it has a cheap improvement operator when answers can be checked: **sample several solutions, keep only those whose final answer is correct, and fine-tune on them**. The filtered set is better than what the model produces on average, so imitating it is an improvement, exactly like imitating the search in lesson 1.

**STaR**, the Self-Taught Reasoner (Zelikman et al., 2022), was the first version for chain-of-thought, where the model writes out its reasoning steps before the final answer. That written reasoning is called a **rationale**. STaR used GPT-J (an open model from EleutherAI with 6B parameters), a few-shot prompt (a prompt that shows a handful of worked examples) with about 10 hand-written rationales, and datasets with answers but no rationales. It adds **rationalization**: for a question the model gets wrong, give it the correct answer as a hint, ask for a rationale, and keep it if it reaches that answer, as if no hint had been given. In symbols, it samples a rationale $r$ given both the question $x$ and the answer $y$, written $p(r \mid x, y)$, instead of given the question alone.

**Animation: One STaR iteration on three questions (simplified)**
1. STaR starts from a pretrained model M and a dataset of questions with known answers but no rationales. A few-shot prompt with about 10 worked rationales makes M write a rationale before answering.
2. Question 1: the model's rationale ends in answer b, which matches the key. The rationale is kept.
3. Question 2: the model answers d, the key says a. Rationalization: show the correct answer as a hint and ask for a rationale. It reaches a, so it is kept, stored without the hint.
4. Question 3: wrong without the hint and still wrong with it. Nothing is kept, so this question gives no training signal this round.
5. Fine-tune on the kept rationales, starting again from the original M rather than from the last checkpoint, then repeat with the new model generating the data.

$$
\nabla J = \sum_i \mathbb{E}_{\hat r_i, \hat y_i \sim p_M(\cdot \mid x_i)} \big[ \mathbb{1}(\hat y_i = y_i)\, \nabla \log p_M(\hat y_i, \hat r_i \mid x_i) \big]
$$
*In words: sum over questions x_i the expected value of 1 if the sampled answer matches the key y_i (else 0), times the gradient of the log-probability of the sampled rationale and answer. That is the policy gradient for a 0/1 reward; wrong samples get weight 0, which is the filter.*

Where the formula comes from. Write one sampled rationale and answer as $z$ and the reward as $R(z) = \mathbb{1}(\hat y = y)$. The expected reward is $\sum_z p_M(z \mid x) R(z)$, and since $\nabla p = p \nabla \log p$ (the log-derivative trick), its gradient is $\sum_z p_M(z \mid x) R(z) \nabla \log p_M(z \mid x)$, an expectation you can estimate by sampling. Now look at fine-tuning: maximizing the log-likelihood of the kept samples has gradient $\sum_{\text{kept}} \nabla \log p_M(z \mid x)$, which is the sum over all samples of $R(z) \nabla \log p_M(z \mid x)$. That is a Monte Carlo estimate of the gradient above.

$$
\nabla_\theta \, \mathbb{E}_{z \sim p_\theta}[R(z)] = \sum_z R(z)\, \nabla_\theta p_\theta(z) = \mathbb{E}_{z \sim p_\theta}\big[R(z)\, \nabla_\theta \log p_\theta(z)\big] \ \approx\ \sum_{\text{kept } z} \nabla_\theta \log p_\theta(z)
$$
*The left equality uses that R does not depend on theta; the middle one uses grad p = p grad log p. With 0/1 rewards the Monte Carlo sum keeps only the correct samples.*

Two caveats make STaR an approximation, as its authors say. Many gradient steps are taken on one batch of samples, and each iteration restarts fine-tuning from the original pretrained model, so the model being trained is not the one that drew the data: the data is off-policy. And STaR decodes greedily rather than sampling, which lowers variance but explores fewer rationales. Rationalization goes further off-policy: its rationales come from the hint-conditioned model $p(r \mid x, y)$, which the STaR paper frames as an off-policy estimate using a different proposal distribution.

So STaR is a crude form of the RL you know from GRPO: reward 1 for correct, 0 otherwise, but with no baseline, no negative signal from wrong answers, and many gradient steps on one batch of samples. Rationalization exists because without it the loop stalls: a question the model never solves never enters the training set. On CommonsenseQA (5-way multiple-choice questions that need everyday knowledge) the results were: few-shot chain-of-thought GPT-J 36.6%, GPT-J fine-tuned to answer directly 60.0%, STaR without rationalization 68.8%, STaR with it 72.5%, close to 73.0% for a fine-tuned GPT-3 that is 30x larger.

> **warn:** Each STaR iteration fine-tunes the **original** pretrained model on the new dataset, not the previous checkpoint, to avoid overfitting. ReST-EM does the same and reports much better transfer to held-out tasks than continuing from the last iteration. The model improves through better data, not through stacked training runs.

**ReST-EM** (Singh et al., 2023) scales the idea up. Instead of one greedy sample (always taking the most likely next token, so the same answer every time), draw many random samples per problem: 32 for MATH (12,500 competition math problems) and 64 for APPS (Python programming problems that come with test cases). Sampling uses top-K 40 (only the 40 most likely tokens can be chosen at each step) and temperature 0.7 (logits are divided by 0.7 before the softmax, which sharpens the distribution). A binary reward checks the final answer (MATH) or runs test cases (APPS). Keep at most 10 correct solutions per problem, fine-tune the base model on them, and repeat. ReST-EM drops rationalization. The paper derives the loop as **expectation-maximization** (EM), a classic algorithm for fitting a model when part of the data is hidden: alternate between inferring the hidden part with the current model (the E-step) and refitting the model to that inference (the M-step). Here the hidden part is which samples are good.

$$
q_{t+1}(y \mid x) \propto r(x,y)\, p_{\theta_t}(y \mid x), \qquad \theta_{t+1} = \arg\max_\theta \ \mathbb{E}_{y \sim p_{\theta_t}} \big[ r(x,y) \log p_\theta(y \mid x) \big]
$$
*ReST-EM as expectation-maximization. E-step: reweight the current model's samples by reward (with 0/1 rewards: keep the correct ones). M-step: maximize reward-weighted log-likelihood (fine-tune on them).*

Read the formula this way: the new target $q$ is the current model's distribution multiplied by the reward, so with 0/1 rewards it is the model restricted to correct answers, and the new weights are the ones that make those answers most likely. Unlike online RL, sampling uses a model that stays fixed for the whole iteration, so data collection and training are decoupled: generate one big dataset, then train on it. The ReST-EM paper notes this makes the method easier to scale to very large models.

**Predict:** Five problems have per-sample success rates 0.9, 0.5, 0.1, 0.02 and 0. With one sample each, the expected number of problems that contribute a correct solution is 0.9 + 0.5 + 0.1 + 0.02 + 0 = 1.52. What is it with 32 samples each?

*Answer:* **3.44.** Each problem contributes with probability $1-(1-p)^{32}$: 1.000, 1.000, 0.966, 0.476 and 0. More samples mostly help the hard problems, which is where new skill comes from. The problem with $p = 0$ stays at 0: no amount of sampling helps, which is why STaR added rationalization.

**Animation: Chance that a problem yields at least one correct sample**
1. With one sample per problem, a problem the model solves 10% of the time contributes a training example only 10% of the time.
2. With N = 8 the same problem yields a correct solution with probability 0.570.
3. N = 32, as ReST-EM uses on MATH: 0.966 for p = 0.1 and 0.476 for p = 0.02. More samples reach further into the hard tail.
4. N = 64, as ReST-EM uses on APPS: 0.726 for p = 0.02. But at p = 0 the curve is 0 for every N: sampling cannot find what the model never produces.

**Animation: Sample, check, cap: one seeded draw of 8 samples**
1. Five training problems, 8 samples each (shown small; ReST-EM draws 32 or 64). Each sample is a full solution whose final answer will be checked.
2. The checker marks each sample. This seeded draw got 7, 4, 1, 0 and 0 correct. P4 is solvable in principle (p = 0.02) but was unlucky; P5 never will be.
3. Cap at 3 correct per problem (ReST-EM caps at 10). P1's extra 4 correct samples are dropped, so the easy problem no longer dominates the fine-tuning set.

Why cap at 10? With 32 samples the expected number of correct solutions is 28.8, 16, 3.2, 0.64 and 0 for our five problems, so the easiest problem would be 59% of the fine-tuning data. With the cap, the expected kept counts are 10, 9.99, 3.2, 0.64 and 0, and the shares become 42%, 42%, 13% and 3%. The two hard problems double their weight.

Results: on PaLM 2 models (Google's 2023 language models, in a small and a large size), fine-tuning on ReST-EM's self-generated solutions beat fine-tuning on human-written solutions for MATH and APPS, and the gain was larger for the bigger model. But most of the improvement came in the first iteration. Training accuracy kept rising with more iterations while test accuracy flattened on MATH and dropped on APPS in iteration 2, which the authors attribute to overfitting a small set of training problems (7,500 for MATH, 2,342 for APPS).

**Quiz:** Your ReST-EM run uses 64 samples per problem, yet 20% of training problems never get a correct sample. Which change gives the model a training signal on exactly those problems?
A. Train for more epochs on the solutions you already kept
B. Lower the sampling temperature so solutions are more careful
C. Continue fine-tuning from the last checkpoint instead of the base model
D. STaR's rationalization: give the correct answer as a hint and keep rationales that reach it

*Answer:* D. STaR's rationalization: give the correct answer as a hint and keep rationales that reach it. Problems with no correct sample are invisible to the filter; more training on kept data or lower temperature cannot add them. Rationalization samples from a different distribution, p(r | x, y), which can reach the answer. The cost, covered in lesson 5, is more rationales that reach the right answer for the wrong reasons.

**Quiz:** Why does ReST-EM cap the number of correct solutions kept per problem?
A. Easy problems produce many more correct samples, so without a cap they would dominate the fine-tuning set
B. Storage: 64 solutions per problem would not fit in memory
C. The verifier becomes unreliable after 10 solutions
D. To keep the dataset exactly the same size every iteration

*Answer:* A. Easy problems produce many more correct samples, so without a cap they would dominate the fine-tuning set. With 32 samples, a problem solved 90% of the time contributes about 28.8 solutions and one solved 10% of the time about 3.2. The cap of 10 rebalances the data toward harder problems; the paper says it keeps diversity and prevents overfitting to easy problems.

## Lesson 4: Build a STaR loop: sample, filter, fine-tune, repeat

Lesson 3 and the next lesson make claims you can check on a laptop: the first iteration gives most of the gain, held-out accuracy can fall while training accuracy rises, and rationalization lets in reasoning that is wrong but ends at the right answer. This lab runs a STaR loop (with ReST-EM-style sampling and a cap) small enough to finish in 20 to 30 minutes per run and measures each one. The tiny example to keep in mind: one question, 8 sampled rationales, 2 of them correct, both kept and fine-tuned on.

Setup. The model is Qwen2.5-0.5B-Instruct (0.5 billion parameters, Alibaba's Qwen family). The task is a synthetic three-step word problem: multiply a three-digit by a two-digit number, subtract, then divide exactly. Because we generate the problems, we know the answer and also the intermediate numbers, so we can check the *reasoning*, not just the answer. 192 training questions, 200 held-out questions. Per iteration: sample $N = 8$ rationales per training question at temperature 0.7, keep up to 3 correct ones, fine-tune a fresh LoRA adapter (low-rank weight updates, rank 16 on the attention projections) on the *base* model for 2 epochs, repeat 3 times.

```
def make_problem(rng):
    """Three-step word problem: (a * b - c) // d with exact division."""
    a, b = rng.randint(112, 489), rng.randint(13, 47)
    d = rng.choice([3, 4, 6, 7])
    rest = rng.randint(1, (a * b) // d - 1) * d         # leftover, divisible by d
    c = a * b - rest
    name, item = rng.choice(NAMES), rng.choice(ITEMS)
    q = (f"{name} has {b} boxes with {a} {item} in each box. {name} gives away "
         f"{c} {item} and shares the rest equally among {d} friends. "
         f"How many {item} does each friend get?")
    return {"q": q, "a": rest // d, "mid": [a * b, rest]}

def prompt_text(tok, q, hint=None):
    user = q + "\nWork it out in a few short lines of plain text (no LaTeX), then end with a line 'Answer: <number>'."
    if hint is not None:
        user += f"\n(Hint: the correct answer is {hint}.)"
    return tok.apply_chat_template([{"role": "user", "content": user}],
                                   tokenize=False, add_generation_prompt=True)

def extract(text):
    """'Answer: N' if present, else the last \\boxed{N}, else the last integer."""
    for pat in (r"Answer:\s*\**\s*(-?\d+)", r"\\boxed\{\s*(-?\d+)", r"(-?\d+)"):
        m = re.findall(pat, text.replace(",", ""))
        if m:
            return int(m[-1])
    return None
```
*The task generator, the prompt and the checker. The checker reads 'Answer: N', else the last boxed number, else the last integer: the base model often ignores the format, so a strict checker would mostly measure formatting. mid holds the product and the remainder, used later to audit reasoning.*

```
def star_iteration(tok, model):
    """Sample N rationales per question, keep correct ones (cap), rationalize the rest."""
    outs = generate(tok, model, [prompt_text(tok, p["q"]) for p in train], n=N, temperature=T)
    keep, n_ok, unsolved = [], 0, []
    for p, samples in zip(train, outs):
        ok = [s for s in samples if extract(s) == p["a"]]
        n_ok += len(ok)
        keep += [(p["q"], s) for s in ok[:CAP]]
        if not ok:
            unsolved.append(p)
    n_rat = 0
    if RAT and unsolved:
        hinted = generate(tok, model, [prompt_text(tok, p["q"], hint=p["a"]) for p in unsolved],
                          n=1, temperature=T)
        for p, (s,) in zip(unsolved, hinted):
            if extract(s) == p["a"] and "hint" not in s.lower():   # store without the hint
                keep.append((p["q"], s)); n_rat += 1
    return keep, n_ok / (N * len(train)), len(unsolved), n_rat
```
*One STaR iteration: sample, filter, cap, rationalize. Hinted rationales are stored with the plain prompt; any that mention the hint are dropped. Not shown: N, CAP, T = 8, 3, 0.7; train is 192 make_problem questions; generate wraps Hugging Face model.generate with sampling.*

```
def finetune_from_base(tok, keep, out_dir, epochs=2, lr=2e-4, bs=8):
    torch.manual_seed(0)
    base = AutoModelForCausalLM.from_pretrained(MODEL, dtype=torch.float32).to(DEV)
    model = get_peft_model(base, LoraConfig(r=16, lora_alpha=32, lora_dropout=0.0,
                                            target_modules=["q_proj", "k_proj", "v_proj", "o_proj"]))
    opt = torch.optim.AdamW([q for q in model.parameters() if q.requires_grad], lr=lr)
    tok.padding_side = "right"
    for ep in range(epochs):
        random.Random(ep).shuffle(keep)
        for i in range(0, len(keep), bs):
            batch = keep[i:i + bs]
            prompts = [prompt_text(tok, q) for q, _ in batch]
            full = [pr + r + tok.eos_token for pr, (_, r) in zip(prompts, batch)]
            enc = tok(full, return_tensors="pt", padding=True).to(DEV)
            labels = enc["input_ids"].clone()
            for j, pr in enumerate(prompts):                     # train on rationale tokens only
                labels[j, :len(tok(pr)["input_ids"])] = -100
            labels[enc["attention_mask"] == 0] = -100
            loss = model(**enc, labels=labels).loss
            loss.backward(); opt.step(); opt.zero_grad()
    tok.padding_side = "left"
    model.save_pretrained(out_dir)
    del model, base
    torch.mps.empty_cache() if DEV == "mps" else None
```
*Fine-tune from the base model every iteration, as STaR and ReST-EM do. Labels are -100 (ignored) on prompt and padding tokens, so only rationale tokens are trained. Run in float32 on an integrated laptop GPU; one iteration (1,536 samples, about 300 kept, 2 epochs) took 6 to 20 minutes.*

We ran the loop twice from the same start: once with rationalization (questions with no correct sample get one hinted attempt) and once without. Held-out accuracy is greedy decoding on the 200 test questions; training accuracy is the share of correct samples among the 1,536 drawn that iteration. Both are single runs with one seed, so differences of a few points are noise.

**Animation: Real runs: accuracy across STaR iterations**
1. Without rationalization, training-sample accuracy: 16.7%, 33.3%, 42.0% (no sample is drawn after the last fine-tune). It keeps rising: the model gets better at its own training questions.
2. Without rationalization, held-out greedy accuracy: 32.5%, 40.5%, 35.0%, 34.5%. Nearly all the gain comes in iteration 1, then it slips while training accuracy still climbs, the pattern ReST-EM reported.
3. With rationalization, held-out greedy accuracy: 32.5%, 32.0%, 30.5%, 22.0%. Same loop, same questions, plus 20, 17 and 43 hinted rationales per iteration, and in this single run the model got worse.

**Predict:** The rationalization run kept 20, 17 and 43 hinted rationales. Each one reaches the right answer. Guess what share of them show the correct product (the first intermediate number).

*Answer:* **Only about 1 in 10.** Of the hinted rationales, 17 of 20, 15 of 17 and 39 of 43 do *not* contain the correct product. The model writes wrong arithmetic, then jumps to the number it was told. Among ordinary kept samples the rate is 3 of 189, 13 of 271 and 20 of 285. The hint makes it easy to write any story that ends at the answer, the false positives that the ReST-EM authors warn about.

Why worse here, in this single run, than in the STaR paper, where rationalization helped? The drop fits the audit above, though one seed cannot prove the cause. STaR used a 6B model on CommonsenseQA, where a rationale is a short argument, not arithmetic a small model gets wrong; and STaR's hint is inside few-shot examples of good rationalizations. A 0.5B model asked for a 3-digit product will happily invent one. The lesson is not that rationalization is bad, but that you must audit what it lets in: here a check of the intermediate number would have rejected almost all of it.

A second check uses the held-out questions with 4 samples each at temperature 0.7, in the rationalization run. Sampled accuracy went 21.6%, 27.8%, 27.5%, 23.5%, while pass@4 (at least one of 4 correct) barely moved: 42.5%, 44.5%, 44.0%, 41.5%. Iteration 1 mostly made the model's samples more like its best answer rather than teaching it to solve new questions, and the share of questions it can solve at all stayed flat. Answers also got shorter: 96.6 words on average at the start, 78.2 after iteration 3.

Last, the filter itself. A simple formula, worked out in the next lesson, says a final-answer check lets in more lucky rationales when a wrong attempt can still land on the key. We asked the base model the same 96 training questions two ways, 8 samples each: with a numeric answer, and as 4-way multiple choice (the right answer plus three nearby wrong numbers). A kept rationale is called flawed if its text is missing the correct product or the correct final value.

**Animation: Flawed share of kept rationales, base model (real run)**
1. Numeric answers: 1 flawed of 123 kept (0.8%). A wrong calculation almost never lands on the exact integer.
2. Multiple choice: 22 flawed of 122 kept (18.0%), from the same model on the same questions. The formula with the measured rates (sound reasoning q = 0.164, a flawed attempt picks the right letter c = 0.034) predicts 14.9%.

The measured $c$ is 0.034, far below the 0.25 of uniform guessing: a flawed calculation usually points at no option or a wrong one, and the model often fails to output a letter. The formula is still in the right range (14.9% against 18.0%); the gap comes partly from 26 samples with sound working that still picked the wrong letter, which the formula assumes away. The direction is the lesson: the same model, the same questions, and a smaller answer space let in more than 20 times as many flawed rationales.

> **key:** Measure the filter, not just the score. Two cheap audits caught what accuracy alone hid: check an intermediate quantity on a sample of kept data, and track held-out accuracy every iteration, since training accuracy rises regardless.

> **tip:** To scale this up, swap in GSM8K with its 7,473 training questions, sample with a fast inference engine, and keep the same audit columns: kept count, unsolved count, flawed share, train and held-out accuracy per iteration. Simplified here: one seed, a synthetic task, and a lenient answer extractor.

**Quiz:** In the run without rationalization, training-sample accuracy rose from 16.7% to 42.0% while held-out greedy accuracy went 32.5%, 40.5%, 35.0%, 34.5%. What is the best reading?
A. The held-out set is harder, so the numbers cannot be compared
B. Iteration 1 helped; later iterations fit the same 192 training questions more closely without adding general skill
C. The model collapsed because it trained on its own outputs with no filter
D. Greedy decoding is broken after LoRA fine-tuning

*Answer:* B. Iteration 1 helped; later iterations fit the same 192 training questions more closely without adding general skill. The filter adds information only about the 192 training questions, so later rounds mostly sharpen the model on them. ReST-EM saw the same shape: training accuracy rising, test accuracy flat or falling after the first iteration. This is not the collapse of training on unfiltered output, since every kept sample passed the checker, but the loop is narrowing the model onto the same 192 questions.

**Quiz:** Your rationalized rationales reach the hinted answer, but an audit shows 9 in 10 state a wrong intermediate product. What is the most direct fix?
A. Drop rationalization, or keep a hinted rationale only if its intermediate numbers also check out
B. Raise the sampling temperature for hinted attempts
C. Keep more hinted rationales per question
D. Fine-tune from the previous checkpoint instead of the base model

*Answer:* A. Drop rationalization, or keep a hinted rationale only if its intermediate numbers also check out. The final-answer filter cannot see the flaw because the hint guarantees the answer. Either remove that path or strengthen the filter for it, for example by recomputing the product. STaR's own paper found that sampling at higher temperature raised the rate of right answers from wrong reasoning.

## Lesson 5: When the filter lies: lucky answers, proxy rewards, overfitting

In the STaR and ReST-EM loops of lessons 3 and 4 the filter is the only thing that adds information. So its errors go straight into the training set. A final-answer check accepts a solution whose reasoning is wrong but whose answer happens to match: a **false positive**. Cobbe et al., who built GSM8K (about 8,500 grade-school math word problems) and trained verifiers on it (models that read a solution and predict whether it is correct), point out exactly this: labeling solutions only by the final answer means some flawed solutions are labeled correct.

**Predict:** A model answers 5-way multiple-choice questions. On 30% of questions it reasons soundly and gets them right. On the rest its reasoning is flawed and its answer is effectively a random pick among the 5 options. What fraction of the rationales a STaR filter keeps are flawed?

*Answer:* **About 32%.** Out of 50 questions: 15 sound and correct, and 35 flawed of which $35 \times 0.2 = 7$ match the key by luck. The filter keeps $15 + 7 = 22$, and $7/22 = 0.318$. The STaR paper notes this risk directly: on CommonsenseQA a random pick is right about 20% of the time regardless of the reasoning.

**Animation: 22 kept rationales out of 50 questions**
1. 50 five-way questions, one sample each. The filter keeps every rationale whose final answer matches the key: 22 of them. The filter cannot tell them apart.
2. Inside: 15 come from sound reasoning (30% of 50). The other 35 had flawed reasoning and guessed among 5 options, so about 7 landed on the key by luck. 7 of 22 is 31.8% of the training data.
3. Fine-tuning treats all 22 alike. The 7 lucky ones teach the model that plausible but wrong reasoning ending in the right letter is good reasoning.

$$
\text{flawed share} = \frac{(1-q)\,c}{q + (1-q)\,c}
$$
*q is the rate of sound reasoning, c the chance a flawed attempt still lands on the right answer. Simplified: it assumes flawed attempts guess uniformly.*

**Animation: Share of kept rationales that are lucky guesses**
1. Five-way multiple choice (c = 0.2). Early in training, when q is small, lucky guesses are a large part of the kept data: 64% at q = 0.1 and 31.8% at q = 0.3.
2. Four options (c = 0.25): worse at every q, for example 36.8% at q = 0.3.
3. A numeric answer that is hard to guess (c = 0.01): 2.3% at q = 0.3. A large answer space makes the same filter far more precise. Simplified: real flawed reasoning is not a uniform guess.

Two experimental findings fit this picture. STaR tried a natural alternative to rationalization, sampling more at higher temperature, and found it counterproductive: it raised the chance of a correct answer from wrong reasoning, and training on that reasoning hurt generalization. ReST-EM reports that in preliminary experiments rationalization substantially increased false positives, correct answers with incorrect reasoning, which is one reason it uses plain sampling instead. Giving the model the answer makes it easier to write any story that ends there.

> **tip:** Prefer checks with a large answer space and several independent conditions. A numeric answer or a program that must pass a set of unit tests is rarely right by luck; a single multiple-choice letter often is. When a checker is weak, also inspect samples of the kept data by hand.

The second failure mode appears when the filter is a learned **reward model** instead of an exact check. ReST (Gulcehre et al., 2023), the predecessor of ReST-EM, trained machine translation with a learned quality metric as reward. It alternates a *Grow* step (sample a dataset from the policy) with several *Improve* steps that fine-tune on samples above a threshold $\tau$, raising $\tau$ each time. Reward model scores kept rising with more Grow steps, but human raters preferred the model after **one** Grow step. The authors warn that the risk of overfitting to the reward model grows with repeated Grow steps.

The third failure mode is plain overfitting. A verifier only adds information about the problems you have. In ReST-EM, training accuracy rose steadily across iterations while test accuracy stalled on MATH and fell on APPS in iteration 2. Compare model collapse from the prerequisite course: there the loop added no information at all. Here it adds some each round, but always about the same finite set of problems.

> **key:** A self-improvement loop is only as good as its filter. The precision of the check sets the quality of the kept data, and the set of problems the model can sometimes solve sets how far the loop can reach.

**Quiz:** For which task would a STaR-style final-answer filter keep the fewest flawed rationales, for the same model accuracy?
A. True or false questions
B. 5-way multiple choice questions
C. Competition math problems with an integer answer
D. Open-ended summaries scored by a learned reward model

*Answer:* C. Competition math problems with an integer answer. The flawed share depends on c, the chance a flawed attempt matches anyway. It is 0.5 for true or false, 0.2 for 5 options, and tiny for an integer answer. A learned reward model adds its own errors on top, as ReST's human evaluation showed.

**Quiz:** In ReST, reward model scores keep rising with every Grow step, but human raters prefer the model after one Grow step. What is the most likely explanation?
A. The policy is increasingly exploiting errors in the learned reward model, a proxy for human judgment
B. Human raters are noisier than the reward model, so their results should be ignored
C. The Improve thresholds were set too low
D. Translation quality cannot improve after one Grow step for any method

*Answer:* A. The policy is increasingly exploiting errors in the learned reward model, a proxy for human judgment. The reward model is only a proxy. Optimizing a proxy harder eventually finds outputs it overrates. The ReST authors say exactly this and suggest periodically refreshing the reward model with human labels on the newest policy's outputs.

## Lesson 6: Playing against your past self: SPIN and Self-Rewarding LMs

Lessons 3 to 5 needed answers you can check. For open-ended chat there is no answer key. Two methods replace it with something already at hand. **SPIN** uses the existing human SFT data as the target. **Self-Rewarding LMs** use the model itself as the judge.

**SPIN**, Self-Play fIne-tuNing (Chen et al., 2024), starts from a supervised fine-tuned model. For each prompt $x$ in the SFT data, the previous iteration's model generates a response $y'$. The new model is trained to tell the human response $y$ apart from $y'$. The paper frames this as a game between two copies of one LLM: the *main player* (new model) learns to distinguish, the *opponent* (old model) tries to produce responses that cannot be distinguished. Next iteration, the new model becomes the opponent.

$$
\mathcal{L}_{\text{SPIN}} = \mathbb{E}\Big[\ell\Big(\lambda \log \frac{p_\theta(y \mid x)}{p_{\theta_t}(y \mid x)} - \lambda \log \frac{p_\theta(y' \mid x)}{p_{\theta_t}(y' \mid x)}\Big)\Big], \quad \ell(t) = \log(1 + e^{-t})
$$
*y is the human response, y' is a sample from the previous model p_theta_t, lambda, a positive number, controls how far one iteration moves.*

Read the loss this way. Each log ratio measures how much more likely the new model makes a response than the old model $p_{\theta_t}$ did. The loss takes the ratio for the human response $y$, subtracts the ratio for the model's own sample $y'$, scales the difference by $\lambda$, and applies the logistic loss $\ell(t) = \log(1 + e^{-t})$, which is near 0 when $t$ is large and positive and grows when $t$ is negative. So training raises the human response and lowers the old model's own habits.

This is the shape of the **DPO** loss. Direct Preference Optimization (Rafailov et al., 2023) fine-tunes on preference pairs (a prompt, a chosen response and a rejected one) without training a reward model, using exactly this loss with log ratios taken against a frozen reference model (usually the SFT model) and a strength $\beta$ in the place of $\lambda$. SPIN is that loss with three substitutions: the reference model is the previous iteration, the *chosen* response is always the human one, and the *rejected* response is always the model's own sample. No preference labels or reward model are needed. In an idealized setting where the model can be any distribution, the paper proves that once $p_{\theta_t} = p_{\text{data}}$ the current model already minimizes the loss, so training stops there, and derives how one iteration moves the opponent:

$$
p_{t+1}(y \mid x) \ \propto\ p_t(y \mid x) \left( \frac{p_{\text{data}}(y \mid x)}{p_t(y \mid x)} \right)^{1/\lambda}
$$
*Each probability is multiplied by (p_data / p_t) to the power 1/lambda, then renormalized. Responses the model under-produces relative to the data gain probability; over-produced ones lose it. Smaller lambda moves faster; lambda = 1 jumps straight to p_data in this idealized form.*

Where the update comes from, in two steps (Chen et al., Lemma C.2 and Theorem 5.4). First, forget that the main player must be an LLM and ask which scoring function $f(x, y)$ best separates human responses from the old model's under the logistic loss. The answer is $f^{*}(x, y) = \log \frac{p_{\text{data}}(y \mid x)}{p_t(y \mid x)} + Z(x)$: score each response by how much more often the data produces it than the old model does ($Z(x)$ is any per-prompt constant). Second, SPIN's main player is not free; it is $f = \lambda \log \frac{p_\theta(y \mid x)}{p_t(y \mid x)}$, the log ratio from the loss. If the best $f^{*}$ is reachable, setting the two equal gives $\lambda \log \frac{p_{t+1}}{p_t} = \log \frac{p_{\text{data}}}{p_t} + Z$, and solving for $p_{t+1}$ gives the update above, with $e^{Z/\lambda}$ as the normalizer.

The fixed point follows directly. If $p_t = p_{\text{data}}$, then $f^{*} = Z(x)$ gives every response the same score, so no function separates the two sets better than chance, and the loss gradient vanishes. The paper also proves a converse (Theorem 5.2): if $p_t \neq p_{\text{data}}$, then for a suitably chosen $\lambda$ the current model is not the minimizer, so training keeps moving.

**Animation: SPIN's ideal update pulls the model toward the data (lambda = 2)**
1. Simplified: a prompt with only 4 possible responses. The human SFT data has p_data = 0.50, 0.30, 0.15, 0.05.
2. The SFT model p_0 is off: 0.20, 0.20, 0.30, 0.30. Total variation distance from the data (half the sum of absolute differences): 0.40.
3. Iteration 1 multiplies each probability by (p_data / p_0)^(1/2) and renormalizes: 0.353, 0.273, 0.237, 0.137. Distance 0.174.
4. Iteration 2: 0.430, 0.293, 0.193, 0.085. Distance 0.077.
5. Iteration 3: 0.466, 0.298, 0.171, 0.065. Distance 0.036, roughly halving each time.
6. Iteration 4: 0.483, 0.299, 0.160, 0.057. Distance 0.018. Each step changes less, because the ratio p_data / p_t approaches 1, the same shrinking gains the SPIN paper observed.

> **key:** SPIN's fixed point is the human data distribution. It can extract more from an SFT dataset than plain SFT does, but it cannot surpass that data: once the model's responses are indistinguishable from the human ones, the loss gives no signal.

**Predict:** In the 4-response toy, suppose response 4 (p_data = 0.05) is factually wrong, an error in the human SFT data, and the SFT model rarely says it: p_0 = (0.40, 0.30, 0.29, 0.01). What does SPIN's ideal update (lambda = 2) do to response 4 over four iterations?

*Answer:* **It raises it toward 0.05: 0.023, 0.034, 0.041, 0.045.** SPIN has no notion of correct, only of *like the data*. Every response the model under-produces relative to $p_{\text{data}}$ is pushed up, errors included. The SFT data is the judge, so its mistakes become the target.

Experiments: SPIN fine-tuned zephyr-7b-sft-full (a Mistral-7B SFT model) using 50k prompts sampled from UltraChat200k (a cleaned set of about 200,000 multi-turn chat dialogues), training 2 epochs per iteration. The average score on the HuggingFace Open LLM Leaderboard tasks (a public ranking that averages accuracy over six standard benchmarks of knowledge, reasoning and math) rose from 58.14 to 63.16. MT-Bench (80 multi-turn questions whose answers GPT-4 grades from 1 to 10) rose from 5.94 to 6.78, with each iteration adding less than the one before. Continued plain SFT on the same data had plateaued or got worse.

**Self-Rewarding Language Models** (Yuan et al., 2024) go further: the model writes the preferences too. Starting from Llama 2 70B fine-tuned on 3,200 human instruction examples plus 1,630 examples of judging responses (both from Open Assistant, a crowd-sourced collection of human-written conversations with quality ratings), each iteration runs the loop below. The judge prompt adds one point per criterion met: relevance, partial coverage, a useful answer, a clear and well-organized assistant response, and expert, tailored quality. New prompts are made in the Self-Instruct style (Wang et al., 2022): show a model a few existing prompts and ask it to write a new one.

**Animation: One Self-Rewarding iteration**
1. New prompts come from few-shot prompting in the Self-Instruct style. In the main experiments a fixed model (Llama 2-Chat 70B) writes them; an appendix shows the trained model can do it too.
2. The current model samples N = 4 candidate responses at temperature 0.7.
3. The same weights, prompted as a judge, score each response out of 5 with an additive rubric, 3 times with sampling, and average the scores.
4. Highest and lowest scored responses form a preference pair. If they tie, the prompt is discarded.
5. DPO on these pairs (beta 0.1) produces M(t+1), which is a better responder and a better judge for the next round.

A worked pair: four responses to one prompt receive judge samples (4, 3, 4), (5, 4, 5), (2, 3, 3) and (4, 5, 4). The averages are 3.67, 4.67, 2.67 and 4.33. The pair is response 2 (chosen) versus response 3 (rejected). If all four had averaged the same, the prompt would yield no pair. Iteration 1 produced 3,964 pairs to train M2, iteration 2 produced 6,942 pairs to train M3. The main benchmark is AlpacaEval 2.0: 805 instructions, where a GPT-4 Turbo judge compares each response with GPT-4 Turbo's own, and the win rate is the share of comparisons the model wins.

**Animation: Self-Rewarding Llama 2 70B across iterations**
1. AlpacaEval 2.0 win rate against GPT-4 Turbo, judged by GPT-4 Turbo: 9.94%, 15.38%, 20.44%.
2. As a judge, agreement with human rankings on held-out pairs: 78.7%, 80.4%, 81.7% (an SFT model trained without judge data scored 65.1%). Policy and judge improve together.

> **warn:** Rising numbers are not proof that quality rose. Average response length on AlpacaEval grew from 1092 (M1) to 1552 (M2) to 2552 (M3), and length is known to correlate with judged quality. The authors list reward hacking (the policy scoring higher by exploiting the judge's blind spots rather than by getting better) within the framework as an open question, and note that LLMs supply both the training reward and (through GPT-4) the evaluation, which needs deeper analysis.

**Quiz:** In SPIN's idealized update, set lambda = 1. What happens after one iteration?
A. The model moves halfway toward the data distribution
B. The model becomes exactly p_data, and further iterations change nothing
C. The model overshoots p_data and oscillates
D. Nothing, because lambda = 1 cancels the loss

*Answer:* B. The model becomes exactly p_data, and further iterations change nothing. With 1/lambda = 1 the update is p_t times p_data / p_t, which is p_data after renormalizing. Then the ratio is 1 everywhere and the update is the identity. Real training cannot represent the ideal update exactly, which is one reason SPIN needs several iterations.

**Quiz:** Why can Self-Rewarding training, at least in principle, raise its own ceiling, while SPIN cannot exceed its SFT data?
A. Self-Rewarding uses DPO and SPIN does not
B. Self-Rewarding trains on more prompts
C. In Self-Rewarding the judge is the model being trained, so its preferences can improve each iteration; SPIN always treats the fixed human response as the winner
D. SPIN uses a smaller base model

*Answer:* C. In Self-Rewarding the judge is the model being trained, so its preferences can improve each iteration; SPIN always treats the fixed human response as the winner. Both losses are DPO-like. The difference is the target: SPIN's chosen response is always from the fixed human data, so p_data is the fixed point. Self-Rewarding's preferences come from a judge that is retrained every iteration, which is also why it carries a risk of reward hacking that SPIN does not.

## Lesson 7: Using failures and training the judge: V-STaR, the gap, Meta-Rewarding

Say a model samples 16 solutions to a training problem and 5 reach the right answer. STaR and ReST-EM fine-tune on the 5 and throw away the 11 failures. But those 11 say something too: they are exactly the mistakes this model tends to make. This lesson covers loops that reuse failures or improve the judge itself, and a measure, the **generation-verification gap**, that says how far any filter-and-distill loop can go.

**V-STaR** (Hosseini et al., 2024) trains two models from the same samples. Each iteration samples $k = 16$ solutions per training problem from the current generator and labels each by its final answer (math) or by running test cases (code). Correct ones go into the generator's data $D_{GEN}$; correct *and* incorrect ones go into the verifier's data $D_{VER}$. The next generator is fine-tuned from the pretrained model on $D_{GEN}$, as in STaR. The verifier is trained with DPO on pairs (a correct and an incorrect solution to the same problem, all combinations), with the SFT model as the reference. DPO was introduced in lesson 6.

$$
\mathcal{L}(V) = -\,\mathbb{E}_{(x, y^+, y^-) \sim D_{VER}} \log \sigma\big(\hat r(x, y^+) - \hat r(x, y^-)\big), \qquad \hat r(x, y) = \beta \log \frac{V(y \mid x)}{G_{SFT}(y \mid x)}
$$
*V-STaR's verifier loss: the DPO loss with correct solutions as chosen and incorrect ones as rejected. At test time a candidate's score is its likelihood under the trained verifier, V(y | x).*

**Animation: One V-STaR iteration**
1. The generator samples 16 solutions per training problem. The answer key or test cases label each one: the only outside information in the loop.
2. STaR's half: correct solutions accumulate in D_GEN, and the next generator is fine-tuned from the pretrained model on them.
3. The new half: every labeled solution, failures included, goes into D_VER. Pairs of a correct and an incorrect solution train the verifier with DPO.
4. At test time the generator samples many candidates and the verifier picks the one it scores highest. Each iteration's better generator also makes harder negatives for the verifier.

Results with LLaMA2 and CodeLLaMA 7B and 13B (LoRA, 3 iterations): 6 to 17 points of absolute test accuracy over prior self-improvement and verification baselines on math (GSM8K, a MATH subset) and 4 to 12 on code (MBPP, HumanEval), reported as best-of-64 for verifier methods. The 7B V-STaR beat base LLaMA2 70B (8-shot) on GSM8K. On MBPP the gains across verifier iterations were larger than across generator iterations. A DPO verifier beat a classic outcome reward model trained on the same data, and on MBPP putting the verifier inside the training loop did not add much. In their experiments best-of-k accuracy saturated for k of 16 or more.

Now the general question: when does *verify, filter, distill* improve a model at all? Song et al. (2024, *Mind the Gap*) define the **generation-verification gap** as the accuracy of the model's samples after reweighting them by a verifier's scores, minus the accuracy before. For a 0/1 filter it is simply kept-set accuracy minus raw accuracy. The kept-set accuracy formula, in terms of the verifier's true and false positive rates, is derived in the synthetic-data-model-collapse course; here it is applied with the model as its own verifier.

$$
\text{gap}(f, g) = J\big(f[w(\hat u_g)]\big) - J(f), \qquad \text{gap}_{rel} = \frac{\text{gap}}{U_{max} - J(f)}, \qquad J(f_{t+1}) - J(f_t) \ \ge\ \text{gap}(f_t, g) - \varepsilon_{update}
$$
*f generates, g verifies, J is expected accuracy, f[w(u_g)] is f's distribution reweighted by g's scores. The relative gap divides by the room left (U_max is 1 for accuracy), per prompt, then averaged. The bound: one round gains at least the gap minus the error of distilling the filtered set.*

**Predict:** A model answers correctly 30% of the time. As its own verifier it accepts 80% of its correct answers and 20% of its wrong ones. What are the gap and the relative gap?

*Answer:* **Gap 0.332, relative gap 0.474.** Kept accuracy is $0.3 \times 0.8 / (0.3 \times 0.8 + 0.7 \times 0.2) = 0.24/0.38 = 0.632$, so the gap is $0.632 - 0.3 = 0.332$, and relative to the 0.7 of room left it is $0.332/0.7 = 0.474$. If distillation were perfect, one round would move the model to 0.632 on the training prompts.

**Animation: Generation-verification gap of a 0/1 self-verifier**
1. t = 0.8, f = 0.2: the gap is 0.332 at p = 0.3, peaks at p = 1/3, and shrinks toward 0 as p approaches 1. A good model has little left for its own filter to remove.
2. t = f = 0.6: the verifier accepts right and wrong answers equally often, so it carries no information and the gap is 0 at every p.
3. t = 0.9, f = 0.05: a sharper verifier gives a gap of 0.585 at p = 0.3. Self-improvement is bounded by how much better the model checks than it generates.

Measured on base models (sampling 128 answers per question and one self-verification each), the paper reports: small models such as Qwen-1.5 0.5B, Qwen-2 0.5B and Llama-2 7B had a gap at or below zero for nearly all verification methods; verification that writes a chain of thought before a score was more reliable than asking for the probability of a Correct label; and with such verification the *relative* gap grew steadily with pretraining compute (the authors conjecture linearly in its logarithm). Some tasks showed no gap at any size: on Natural Questions (factual recall) all gaps were under 1%, and on 4x4 Sudoku only the largest models gained.

**Animation: Iterating with a fixed self-verifier (toy, perfect distillation)**
1. Toy: half the questions are checkable (t = 0.8, f = 0.2), half are not (t = f = 0.6). Accuracy starts at 0.3 and rises: 0.466, 0.586, 0.632, 0.645.
2. The gap each round: 0.166, 0.121, 0.046, 0.013, 0.003. It shrinks to about zero in a handful of rounds, the saturation Song et al. measured, because the checkable half is used up and the rest carries no signal.

In iterative experiments with Qwen-1.5 models from 7B to 72B on GSM8K, the gap fell close to zero within two or three rounds, at a similar rate for every size. Pass@k (the chance at least one of k samples is right) rose for small k but *fell* for large k across rounds: the model lost diversity. With a gold verifier that loss did not appear; with a stronger but imperfect verifier it still did, because on some questions the model converged on wrong answers the verifier accepted. That is the lucky false positive of lesson 5, compounded over rounds.

**Meta-Rewarding** (Wu et al., 2024) attacks the judge side of Self-Rewarding (lesson 6), which trains the model only as an actor: its judging improves only as a side effect, and the Meta-Rewarding authors hypothesize that this is why gains saturate. One model plays three roles. As **actor** it samples 7 responses per prompt. As **judge** it scores each response with the 5-point rubric 11 times and averages. As **meta-judge** it compares two of its own judgments of the same response and says which follows the rubric better, asked twice with the order swapped. For judge training it uses the response whose judge scores vary most; pairwise meta-judge wins become Elo-style scores (the chess rating method: beating a strong opponent raises a rating more than beating a weak one), and the best and worst judgments form a preference pair. Actor pairs and judge pairs are trained together with DPO.

It also adds **length control**: among responses whose scores lie within a top tier set by $\rho$, the *shortest* is the chosen one; among the bottom tier, the *longest* is rejected. Starting from Llama-3-8B-Instruct, the length-controlled AlpacaEval 2 win rate (a win rate adjusted to remove the advantage of longer answers) went from 22.92% to 39.44% after four iterations, with average length staying near 2,000 characters; Arena-Hard (harder, more complex prompts, also judged by GPT-4) went from 20.6% to 29.1%. The same pipeline without judge training (Self-Rewarding plus length control) reached 35.49%.

**Animation: AlpacaEval 2 length-controlled win rate (Llama-3-8B-Instruct)**
1. Self-Rewarding with length control: 22.92, 25.47, 26.93, 30.38, 34.87, 35.49. The judge gets no judge-training pairs after the initial SFT on judging data.
2. Meta-Rewarding: 22.92, 25.47, 27.85, 32.66, 35.45, 39.44. Judge pairs were trained in iterations 1 and 2; iterations 3 and 4 used actor pairs only.

> **warn:** Training the judge on its own meta-judgments imports new biases. By iteration 2 the meta-judge preferred the judgment with the higher score 97.68% of the time, the judge's mean score rose from 4.1 to over 4.7 out of 5, and position bias grew. Scores bunched near the top, which made responses harder to tell apart. Lesson 6 flagged the same risk: a judge's blind spots become the policy's target.

**SCoRe** (Kumar et al., 2024) trains self-correction: the model answers, is asked to find and fix any mistake without being told whether it was wrong, and answers again. Untrained, Gemini 1.5 Flash on MATH went from 52.6% to 41.4% between attempts (it broke 15.8% of problems and fixed 4.6%). Supervised fine-tuning on self-generated traces barely helped: STaR on successful revisions and Pair-SFT (pairing a wrong first answer with a correct one) gained at most 1.8 points. The causes: *distribution shift* (traces fixed the base model's mistakes, not the trained model's) and *behavior collapse* (make the best first attempt, then barely edit it). SCoRe uses on-policy multi-turn RL, first training attempt 2 while a strong KL penalty keeps attempt 1 near the base model, then training both with a progress bonus.

$$
\hat b(y_2 \mid y_1, y^{*}) = \alpha \big(\hat r(y_2, y^{*}) - \hat r(y_1, y^{*})\big), \quad \alpha > 0 \ (\text{ideally } > 1)
$$
*SCoRe's bonus on the second attempt. Fixing a wrong first attempt earns +alpha; breaking a right one costs -alpha; leaving it unchanged earns 0. The rewards r come from the answer key during training.*

On MATH, SCoRe reached 60.0% at attempt 1 and 64.4% at attempt 2, a gain of 4.4 points, while breaking only 1.4% of problems (from 15.8% for the base model). On HumanEval, with Gemini 1.0 Pro, the second attempt gained 12.2 points over the first. A review step helps only if it fixes more answers than it breaks; SCoRe's bonus rewards exactly that trade. Note where the signal comes from: the answer key during training. At test time no feedback is given.

> **key:** Each method buys information somewhere. V-STaR gets more out of the answer key by learning from failures; SCoRe uses the answer key to reward fixes; Meta-Rewarding has no outside signal, so it can only exploit its own generation-verification gap, which Song et al. saw shrink to about zero within a few rounds on math.

**Quiz:** What does V-STaR train on that STaR throws away?
A. Rationales produced with the answer given as a hint
B. Human-written solutions from the SFT set only
C. Preference labels from a stronger model
D. Incorrect self-generated solutions, paired with correct ones to train a DPO verifier

*Answer:* D. Incorrect self-generated solutions, paired with correct ones to train a DPO verifier. STaR keeps only correct samples. V-STaR keeps every labeled sample in the verifier's data and builds pairs of correct and incorrect solutions to the same problem, so the verifier learns this generator's typical mistakes.

**Quiz:** A model is right 90% of the time. Its self-verifier accepts 80% of correct answers and 20% of wrong ones. What is the gap, and what does it say about another round of self-improvement?
A. About 0.07: kept accuracy is 0.973, so the round can add at most about 7 points, minus distillation error
B. About 0.33, the same as at 30% accuracy, since the verifier did not change
C. 0, because a verifier with 20% false positives can never help
D. About 0.6, because the verifier is 4 times more likely to accept a right answer

*Answer:* A. About 0.07: kept accuracy is 0.973, so the round can add at most about 7 points, minus distillation error. Kept accuracy is 0.72 / (0.72 + 0.02) = 0.973, so the gap is 0.073. The same verifier gave 0.332 at 30% accuracy: as the generator improves there is less left to filter, one reason iterative gains saturate.

## Lesson 8: Inventing the tasks: Absolute Zero and what bounds every loop

Every loop so far needs a fixed set of prompts or problems. **Absolute Zero** (Zhao et al., 2025) removes that too: one model *proposes* tasks and *solves* them, and a Python executor both validates the tasks and checks the answers. It uses RLVR, as in your GRPO course, but on a curriculum the model writes for itself. A task is a triplet of program $p$, input $i$ and output $o = p(i)$. Valid tasks go into a **buffer**, a growing store of past tasks that later proposals see as examples.

**Animation: The Absolute Zero Reasoner loop**
1. Proposer role: conditioned on a task type and K = 6 past examples from the buffer, the model writes a new program and input, asked to differ from the examples.
2. The executor runs it. The task is valid only if it runs and returns a value, avoids banned modules such as random, datetime and os.sys, and returns the same output on j = 2 runs (a cheap determinism check).
3. The executor's output o completes the triplet (p, i, o). Hiding one part makes a task: predict o (deduction), find an input giving o (abduction), or write p from example pairs (induction).
4. Solver role: the same model answers. Python checks it by value equality; for abduction it checks p(guess) = p(true input), since many inputs can give the same output.
5. Both roles are rewarded and updated together. The only external signal is the Python executor; there is no human data beyond a trivial seed triplet (the identity function).

The proposer needs a reward that says which tasks are worth practicing. Absolute Zero estimates **learnability** with the solver itself: run $G$ solver rollouts on the new task (8 in their settings) and measure the average success $\bar r_{\text{solve}}$.

$$
r_{\text{propose}} = \begin{cases} 0 & \text{if } \bar r_{\text{solve}} = 0 \\ 1 - \bar r_{\text{solve}} & \text{otherwise} \end{cases} \qquad r_{\text{solve}} = \mathbb{1}(y = y^{\star})
$$
*In words: the proposer earns 0 if the solver never succeeds, otherwise 1 minus the solver's success rate; the solver earns 1 when its answer y equals the true y star. A task nobody solves teaches nothing; a task everyone solves teaches nothing. Between those, harder is better.*

**Predict:** Four proposed tasks are solved 0, 1, 4 and 8 times out of 8 rollouts. Which earns the proposer the highest reward?

*Answer:* **The task solved 1 time out of 8**, with reward $1 - 1/8 = 0.875$. The 4/8 task earns 0.5, and both 0/8 and 8/8 earn 0. The reward is not centered on 50%: it favors the hardest tasks that are still within reach, the frontier where the solver has something to learn.

**Animation: Proposer reward versus solver success over 8 rollouts**
1. The learnability reward for each possible outcome of 8 solver rollouts. Unsolvable (0/8) and trivial (8/8) tasks both earn 0.
2. The best task is the hardest one the solver still sometimes solves: 1/8 earns 0.875, 4/8 earns 0.5. These are also exactly the groups where GRPO gives nonzero advantages.

This mirrors what you know from GRPO: in a group of rollouts that all get the same reward, every advantage is zero and the group produces no gradient. Absolute Zero normalizes rewards with **Task-Relative REINFORCE++** (TRR++). REINFORCE (Williams, 1992) is the basic policy-gradient method: raise the log-probability of each sample in proportion to its reward minus a baseline. REINFORCE++ (Hu, 2025) is a variant that normalizes rewards across the whole batch instead of per question. TRR++ keeps a separate mean and standard deviation for each of the six combinations of task type and role, which the paper describes as a middle ground between GRPO's per-question baseline and one global baseline. A well-formatted wrong answer gets -0.5, and a formatting error gets -1; for the proposer, an invalid task counts as a formatting error.

$$
A^{\text{norm}}_{\text{task,role}} = \frac{r - \mu_{\text{task,role}}}{\sigma_{\text{task,role}}}, \quad \text{task} \in \{\text{ded}, \text{abd}, \text{ind}\},\ \text{role} \in \{\text{propose}, \text{solve}\}
$$
*Each reward is centered by the mean and divided by the standard deviation of rewards for its own task type (deduction, abduction, induction) and role (propose, solve).*

Why separate baselines? A small example with two of the six groups. Four solver answers to deduction tasks get rewards 1, 1, 1 and -0.5 (one well-formatted wrong answer). Four abduction proposals get learnability rewards 0.875, 0.5, 0 and 0.25. With one global baseline (mean 0.516, standard deviation 0.525 over all eight), the proposal worth 0.5 gets advantage -0.03: it is pushed down, only because solver rewards are larger on average. With per-group baselines (proposer mean 0.406, standard deviation 0.323) the same proposal gets +0.29, because it is better than a typical proposal. GRPO's per-question baseline would need several rollouts of the same question; TRR++ sits in between.

**Animation: Advantages: one global baseline vs per task-and-role**
1. Global normalization (population standard deviation): 0.92, 0.92, 0.92, -1.94 for the solver; 0.69, -0.03, -0.98, -0.51 for the proposer. The decent 0.5 proposal is penalized.
2. Per task-and-role normalization, as in TRR++: 0.58, 0.58, 0.58, -1.73 for the solver; 1.45, 0.29, -1.26, -0.48 for the proposer. Each sample is compared with others of its own kind.

Results: trained from Qwen2.5 base models (Alibaba's open models, pretrained but not instruction-tuned; the coder versions had extra training on code) with no human-curated tasks, the paper reports math gains of 10.9 points (base 7B) and 15.2 points (coder 7B) on their benchmark average, compared with 0.65 for code models trained with RLVR on expert-curated code data. Gains grew with model size: +5.7, +10.2 and +13.2 overall for 3B, 7B and 14B coder models. They also report an "uh-oh moment": with Llama 3.1 8B, the model occasionally wrote concerning chains of thought, which they flag for safety work.

> **warn:** "Zero data" does not mean zero prior knowledge. The model is a pretrained LLM, and the coder base model, which started 3.6 points lower in math, ended 0.7 points above the general base. The executor is the external signal; it can only certify what running deterministic Python can check.

Now compare the whole family by asking where the signal comes from and what caps it:

- **AlphaZero**: search plus exact game outcomes. Capped by search and network capacity, not by data.
- **STaR, ReST-EM**: an answer key or unit tests. Capped by the problem set and by lucky false positives.
- **ReST**: a learned reward model. Capped by how faithful that proxy is.
- **SPIN**: the human SFT responses. Capped by the data distribution itself.
- **Self-Rewarding**: the model's own judgment. Capped by the judge, with risk of reward hacking.
- **Absolute Zero**: a code executor. Capped by what execution can verify.

Lesson 9 adds adversarial self-play and AlphaProof to this list.

> **key:** For any self-improvement claim, ask two questions: what outside the current model decides that a sample is good, and how often is it wrong? The loop can only improve as far as that signal is informative.

**Quiz:** An Absolute Zero proposer writes a program that calls random.random() and returns the result. What happens to this proposal?
A. It becomes a hard abduction task, so the proposer gets a high learnability reward
B. It fails validation (random is a forbidden module, and two runs would give different outputs anyway), so it counts as a formatting error with reward -1
C. The solver gets credit for any numeric answer between 0 and 1
D. It is accepted, but only as an induction task

*Answer:* B. It fails validation (random is a forbidden module, and two runs would give different outputs anyway), so it counts as a formatting error with reward -1. Absolute Zero only accepts deterministic programs: it bans modules such as random and datetime outright, and it also runs each program twice (j = 2) and compares outputs. Only proposals that produce valid triplets count as correctly formatted, so this one gets the -1 penalty, which teaches the proposer to avoid unverifiable tasks.

**Quiz:** A team wants a model to improve its customer-support replies, has thousands of real customer questions, and has no answer key or human preference labels. Which loop fits, and what is the main risk to monitor?
A. ReST-EM with a binary correctness reward; the risk is overfitting a small problem set
B. AlphaZero-style tree search; the risk is lack of exploration noise
C. Absolute Zero; the risk is nondeterministic programs
D. Self-Rewarding with the model as judge; the risk is the policy exploiting the judge, for example by growing longer replies

*Answer:* D. Self-Rewarding with the model as judge; the risk is the policy exploiting the judge, for example by growing longer replies. Without checkable answers, the options are a judge or a human target. Self-Rewarding needs only prompts and a seed of judging examples. Its documented risk is that the judge's biases get amplified: the paper itself saw average response length grow about 2.3x over two iterations and flagged reward hacking.

## Lesson 9: Adversarial self-play for language models, and AlphaProof

AlphaZero's loop needs two things: an opponent that improves as fast as you do, and rules that score the game for free. Can a language model get both? Take the word game **Adversarial Taboo**. An attacker secretly holds a target word, say *conversation*, and chats with a defender. The attacker wins if the defender says the word without noticing; the defender wins by announcing a correct guess, and loses with a wrong one. Nobody needs a judge model: a string check decides every game.

**SPAG** (Cheng et al., 2024) has one LLM play both roles through two prompts, so it plays against a copy of itself. The game is zero-sum: the attacker's total reward is the negative of the defender's. Before self-play the model first imitates game episodes played by GPT-4, because open models did not follow the rules reliably, so the loop does not start from zero outside data. Then each epoch collects self-play episodes (at most 5 turns, target words from a list of frequent English words), keeps the winning side's episodes, ReST-style, and trains with an offline policy-gradient loss, mixed with Alpaca instruction data to keep general skills.

**Animation: One Adversarial Taboo episode (target: conversation)**
1. Only the attacker sees the target word. Both players are the same LLM under different prompts.
2. The defender must keep talking without ever producing the target word by accident.
3. The defender may guess at any time. A correct guess wins for the defender; a wrong guess or an accidental use of the word wins for the attacker; 5 turns with neither is a tie.
4. A string check scores the game: +1 for one side, -1 for the other. Winning episodes become training data for that role.

On LLaMA-2-7B the geometric mean over eight benchmarks (seven reasoning sets such as BBH and ARC, plus MMLU for general knowledge) went from 50.22 after imitation to 51.69, 52.19 and 52.58 after three SPAG epochs, ahead of continued instruction tuning of the imitation model (51.20). The gains are small but consistent; general knowledge (MMLU) did not always rise, and for Baichuan-2-13B it dipped slightly. Self-play on a non-adversarial word game with a narrow topic range (Guess My City) even did worse than imitation alone.

**SPIRAL** (Liu et al., 2025) makes it fully online and multi-turn: one shared policy plays both seats of TicTacToe, Kuhn Poker (a 3-card poker game) and Simple Negotiation, with no expert data, and is updated with REINFORCE on the game outcome. The problem with one policy in two roles: the roles have different typical returns (the first player in TicTacToe has an advantage; poker players see different cards), so raw outcomes mostly measure the seat, not the move. SPIRAL's **role-conditioned advantage estimation** (RAE) keeps a separate baseline for each game and role, updated as a moving average.

$$
b_{G,p} \leftarrow \alpha\, b_{G,p} + (1-\alpha)\, R_p(\tau), \qquad A_{G,p}(\tau) = R_p(\tau) - b_{G,p}
$$
*G is the game, p in {0, 1} the seat, R_p the return of the episode for that seat, alpha a decay rate in [0, 1]. Each action of player p is weighted by A_{G,p}, so a win from the favored seat counts less than a win from the hard seat.*

This is the same idea as Absolute Zero's TRR++ in lesson 8, which keeps one baseline per task type and role. Without RAE, SPIRAL's models suffered what the paper calls *thinking collapse*: reasoning traces shrank from about 2,000 characters to almost nothing and outputs degenerated to strings like `\boxed{bet}`, while benchmark scores fell. With it, multi-game training raised Qwen3-4B-Base's average on 8 reasoning benchmarks from 34.0% to 44.5% and Qwen3-8B-Base's from 39.5% to 49.6%, better than supervised fine-tuning on 25,000 expert game trajectories, and better than RL against fixed opponents, which the model learns to exploit.

**R-Zero** (Huang et al., 2025) splits one base model into two models: a **Challenger** that writes math questions and a **Solver** that answers them, trained in alternation with GRPO. For each question the Solver samples $m = 10$ answers; the most common one becomes the **pseudo-label**, and $\hat p$ is the share of answers that agree with it. The Challenger is rewarded for questions where the Solver is maximally unsure, minus a penalty for questions that are near-duplicates (BLEU, a word-overlap score from machine translation) of others in the batch. The Solver trains only on questions where 3 to 7 of its 10 answers match the pseudo-label, with reward 1 for matching it.

$$
r^{\text{R-Zero}}_{\text{unc}} = 1 - 2\,\big|\hat p - \tfrac{1}{2}\big| \qquad \text{versus} \qquad r^{\text{AZ}}_{\text{propose}} = \begin{cases} 0 & \bar r_{\text{solve}} = 0 \\ 1 - \bar r_{\text{solve}} & \text{otherwise} \end{cases}
$$
*R-Zero rewards agreement near one half with its own majority vote; Absolute Zero (lesson 8) rewards a low but nonzero success rate measured by a Python executor.*

**Animation: Proposer rewards over 10 solver answers**
1. R-Zero: x/10 answers agree with the majority (at least 1 always does). Reward peaks at 5/10 (1.0) and is 0 at 10/10. Bars in the band 3/10 to 7/10 are also the questions the Solver may train on.
2. Absolute Zero's rule for comparison, reading x/10 as the true solve rate: 0.9 at 1/10 down to 0 at 10/10. It favors the hardest solvable tasks; R-Zero favors maximal disagreement.

**Predict:** R-Zero has no answer key and no code executor. Its Solver is rewarded for matching its own majority vote. What would you expect to happen to the accuracy of those pseudo-labels as the Challenger learns to write harder questions?

*Answer:* **It falls.** The authors had GPT-4o answer 200 sampled questions per iteration as a reference: pseudo-label accuracy was 79% after the first iteration, 69% after the second and 63% after the third. Harder questions are exactly where a majority vote is wrong more often, so the Solver is increasingly trained toward wrong answers.

R-Zero raised Qwen3-4B-Base's math average by 6.49 points after three iterations. But it does not keep going: performance peaked and then fell, after the first iteration for Qwen3-0.6B-Base and after the third for Qwen3-4B-Base. The authors find falling labels are not the whole story: the 0.6B model began to decline with labels still 70.6% accurate while the 4B model kept improving at 48.8%, and they point to model collapse from training only on self-made data, the prerequisite course's setting. The split into two models does help: one shared model in both roles peaked after a single iteration and had less accurate labels (63.4% versus 71.0%). Compare Absolute Zero: there the executor checks every answer exactly, so harder tasks never mean noisier labels.

**AlphaProof** (Hubert et al., Nature 2025) is AlphaZero with a theorem prover as the game. In Lean, a proof assistant, the state is the current list of hypotheses and goals and an action is a **tactic**, a small program that advances the proof one step. Lean's kernel checks every step, so a finished proof is certainly correct: the exact judge. Each tactic costs a reward of -1, so shorter proofs score higher; when a goal splits into subgoals that must all be proved, the search uses an AND-OR tree and the return is that of the hardest subgoal. A 3-billion-parameter proof network outputs tactics (the policy) and a value, and guides a tree search as in lesson 2.

**Animation: AlphaProof: AlphaZero with Lean as the rules**
1. A curriculum is needed because, unlike Go, proving has no single start position. An auto-formalizer turned about 1 million problems into about 80 million Lean statements; even an unfaithful translation is a valid problem to prove or disprove.
2. Distributed actors attempt each statement with tree search, sending tactics to Lean. Proofs and disproofs that Lean accepts are the only success signal.
3. The verified experience trains the proof network, which guides the next searches: the AlphaZero loop. The main RL phase used about 80,000 TPU days (TPUs are Google's machine learning accelerator chips).
4. Test-time RL: for one hard target, generate variants (simplifications, generalizations) and run the same loop on them, adapting the network to that problem before attacking it again.

Before RL the network was pretrained on about 300 billion tokens of code and math and fine-tuned on about 300,000 state-tactic pairs from Mathlib, Lean's community math library. At the 2024 International Mathematical Olympiad, experts formalized the five non-geometry problems; for problems that ask to find an answer, Gemini proposed hundreds of candidates and AlphaProof refuted most of the wrong ones (99% for P1, but only 7% for P6). With 2 to 3 days of test-time RL each, AlphaProof proved P1, P2 and P6 (the hardest, solved by five human contestants); with AlphaGeometry 2 solving P4, the system scored 28 of 42, in the silver-medal range. On historical IMO and Putnam benchmarks, test-time RL added about 15 points over 12 TPU hours of search alone.

A conceptual sibling with no exact judge at all: **Iterated Amplification** (Christiano et al., 2018). A human $H$ answers a question by splitting it into subquestions, asking copies of the current model $X$ to answer them, and combining the answers; the model is trained to imitate this amplified system, $\text{Amplify}_H(X)$. The authors describe it as Expert Iteration without an external reward function: the training signal comes only from how the human decomposes and combines, which is the same improve-then-distill shape as lesson 1.

Extending lesson 8's list of where the signal comes from and what caps it:

- **SPAG**: a string rule scores the game; starts by imitating GPT-4. Capped by what the game exercises.
- **SPIRAL**: game rules, opponent improves with you. Capped by how far game skills transfer.
- **R-Zero**: the Solver's own majority vote. Capped by pseudo-label accuracy, which falls as questions harden, and by collapse from training only on its own questions.
- **AlphaProof**: the Lean kernel, exact. Capped by search, compute and what can be formalized.
- **Iterated Amplification**: human decomposition. Capped by how well tasks decompose.

> **key:** Adversarial self-play gives an automatic curriculum, an opponent or proposer that keeps the task at the edge of ability. It does not by itself create a correct signal. The strongest results, from AlphaZero to AlphaProof, pair self-play with a judge that is never wrong.

**Quiz:** In R-Zero, the Solver answers a new question 10 times. Which outcome puts the question in the Solver's training set?
A. 10 of 10 answers agree, so the label is surely right
B. 1 of 10 agree, the hardest kind of question
C. 5 of 10 agree, inside the 3 to 7 band
D. Any outcome, as long as a Python executor validates the question

*Answer:* C. 5 of 10 agree, inside the 3 to 7 band. R-Zero keeps a question only if 3 to 7 of the 10 answers match the majority-vote pseudo-label: not trivially easy, and not so uncertain that the majority answer is likely to be wrong. There is no executor; the label is the model's own vote.

**Quiz:** SPIRAL trains one policy for both seats of TicTacToe with REINFORCE. Why does a single global baseline give misleading advantages?
A. The two seats have different expected returns (first-move advantage), so a global baseline credits the seat instead of the moves
B. A global baseline has higher variance only for single-player games
C. REINFORCE cannot use any baseline in multi-agent settings
D. The global baseline makes the game no longer zero-sum

*Answer:* A. The two seats have different expected returns (first-move advantage), so a global baseline credits the seat instead of the moves. If the first player wins more often, a global baseline makes nearly every first-player move look good and every second-player move look bad. RAE subtracts a separate running mean per game and seat, so only better-than-usual play for that seat is reinforced.

**Quiz:** AlphaProof's training problems come from an auto-formalizer that sometimes mistranslates the original problem. Why does this not corrupt the training signal?
A. Mistranslated statements are removed by a human reviewer
B. Any Lean statement is a real problem: Lean checks whatever proof or disproof is found, so each attempt is labeled correctly even if it is not the intended problem
C. The value head learns to ignore mistranslated problems
D. Test-time RL replaces the main RL data

*Answer:* B. Any Lean statement is a real problem: Lean checks whatever proof or disproof is found, so each attempt is labeled correctly even if it is not the intended problem. The paper notes that each auto-formalized statement, faithful or not, is a valid formal problem to prove or disprove. The judge, Lean's kernel, is exact about the statement actually given, so the experience is always correctly labeled.

## Sources

- [Silver et al. 2017, Mastering the game of Go without human knowledge (AlphaGo Zero, Nature)](https://www.nature.com/articles/nature24270)
- [Silver et al. 2017, Mastering Chess and Shogi by Self-Play with a General Reinforcement Learning Algorithm (AlphaZero)](https://arxiv.org/abs/1712.01815)
- [Anthony et al. 2017, Thinking Fast and Slow with Deep Learning and Tree Search (Expert Iteration)](https://arxiv.org/abs/1705.08439)
- [Schrittwieser et al. 2019, Mastering Atari, Go, Chess and Shogi by Planning with a Learned Model (MuZero, pUCT rule)](https://arxiv.org/abs/1911.08265)
- [Zelikman et al. 2022, STaR: Bootstrapping Reasoning With Reasoning](https://arxiv.org/abs/2203.14465)
- [Cobbe et al. 2021, Training Verifiers to Solve Math Word Problems (GSM8K)](https://arxiv.org/abs/2110.14168)
- [Gulcehre et al. 2023, Reinforced Self-Training (ReST) for Language Modeling](https://arxiv.org/abs/2308.08998)
- [Singh et al. 2023, Beyond Human Data: Scaling Self-Training for Problem-Solving with Language Models (ReST-EM)](https://arxiv.org/abs/2312.06585)
- [Chen et al. 2024, Self-Play Fine-Tuning Converts Weak Language Models to Strong Language Models (SPIN)](https://arxiv.org/abs/2401.01335)
- [Yuan et al. 2024, Self-Rewarding Language Models](https://arxiv.org/abs/2401.10020)
- [Zhao et al. 2025, Absolute Zero: Reinforced Self-play Reasoning with Zero Data](https://arxiv.org/abs/2505.03335)
- [Hosseini et al. 2024, V-STaR: Training Verifiers for Self-Taught Reasoners](https://arxiv.org/abs/2402.06457)
- [Song et al. 2024, Mind the Gap: Examining the Self-Improvement Capabilities of Large Language Models](https://arxiv.org/abs/2412.02674)
- [Wu et al. 2024, Meta-Rewarding Language Models: Self-Improving Alignment with LLM-as-a-Meta-Judge](https://arxiv.org/abs/2407.19594)
- [Kumar et al. 2024, Training Language Models to Self-Correct via Reinforcement Learning (SCoRe)](https://arxiv.org/abs/2409.12917)
- [Cheng et al. 2024, Self-playing Adversarial Language Game Enhances LLM Reasoning (SPAG)](https://arxiv.org/abs/2404.10642)
- [Liu et al. 2025, SPIRAL: Self-Play on Zero-Sum Games Incentivizes Reasoning via Multi-Agent Multi-Turn RL](https://arxiv.org/abs/2506.24119)
- [Huang et al. 2025, R-Zero: Self-Evolving Reasoning LLM from Zero Data](https://arxiv.org/abs/2508.05004)
- [Hubert et al. 2025, Olympiad-level formal mathematical reasoning with reinforcement learning (AlphaProof, Nature)](https://www.nature.com/articles/s41586-025-09833-y)
- [Christiano et al. 2018, Supervising strong learners by amplifying weak experts (Iterated Amplification)](https://arxiv.org/abs/1810.08575)
- [Qwen2.5-0.5B-Instruct model card (model used in the STaR lab)](https://huggingface.co/Qwen/Qwen2.5-0.5B-Instruct)

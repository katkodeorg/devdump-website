# Reinforcement learning fundamentals: from MDPs to PPO

MDPs, returns and Bellman equations; dynamic programming, Monte Carlo, TD, SARSA and Q-learning; DQN and Double DQN; policy gradients, REINFORCE, actor-critic, GAE and PPO. Real runs on gridworlds and CartPole.

ML foundations · Foundation · 18 lessons · about 230 minutes · https://devdump.katkode.com/courses/reinforcement-learning-fundamentals

Why it matters: RLHF, GRPO, game agents and robotics all build on the same core ideas; this is the base the LLM RL courses assume.

Prerequisites: [Neural networks and backpropagation](https://devdump.katkode.com/courses/study-neural-networks-and-backpropagation.md), [Probability and statistics basics for machine learning](https://devdump.katkode.com/courses/study-probability-and-statistics-basics.md)

## What you will learn

- Explain MDPs, returns and discounting, and compute returns and Bellman backups by hand
- Run policy evaluation, value iteration and policy iteration on a small gridworld, and find the optimal policy from the results
- Compare Monte Carlo, TD(0) and n-step targets by their bias and variance
- Explain why SARSA and Q-learning learn different paths on Cliff Walking, and why off-policy learning makes replay possible
- Explain the deadly triad, and how DQN's replay buffer, target network and Double DQN target address it
- Derive the policy gradient estimator, and show why a state-value baseline reduces variance without adding bias
- Compute GAE advantages for a trajectory, and explain how lambda trades bias for variance
- Work through PPO's clipped objective for each sample, and choose its hyperparameters and diagnostics

## Lesson 1: Learning from rewards: the agent, the environment and the loop

A robot stands in cell 0 of a corridor with four cells, 0 to 3. Each step, the robot can move left or right. When the robot reaches cell 3, it gets a reward of +1 and the episode ends. Every other step gives 0. Nobody tells the robot "move right". The robot must try moves, see what happens, and find from the rewards which moves were good.

That is **reinforcement learning** (RL): learning what to do from the results of your own actions. A number called the **reward** measures those results. In the Neural networks and backpropagation course, every training example came with the right answer (the label). In RL there is no label. There is only a score, and the score may arrive many steps after the choice that earned it.

**Animation: One episode in the 4-cell corridor**
1. The environment tells the agent where it is: state 0. The agent picks an action, here right.
2. The environment applies the action and answers with a reward and the next state. Moving right from 0 earns nothing yet.
3. A bad move costs time but gives no immediate penalty here. The agent only learns it was bad because reaching the goal took longer.
4. Two more rights and the episode ends with reward +1. Which of the five actions deserve the credit? Working that out is the central problem of RL.

The vocabulary, all from this corridor:

- The **agent** is the learner and decision maker (the robot). The **environment** is everything the agent interacts with (the corridor and its rules).
- A **state** is what the agent knows about the situation at a step (which cell it is in). An **action** is a choice the agent can make (left or right).
- A **reward** is a number the environment sends after each action. The goal is to collect as much total reward as possible, not to win each step.
- An **episode** is one run from a start state to an end (reaching cell 3).
- A **policy** is the agent's way of choosing actions. A policy is a rule that maps each state to an action, or to probabilities over actions. Learning in RL means improving the policy.

Three things make RL harder than supervised learning:

1. **Delayed credit.** The +1 arrives at the end, but earlier moves earned it. The **credit assignment** problem is the task of deciding which earlier actions caused a reward.
2. **Exploration.** The agent only sees results for the actions that it tries. If it never tries "right" in some state, it never learns that "right" was better. **Exploration** means trying uncertain actions to gather information. **Exploitation** means using what you already know.
3. **The data depends on the policy.** A better policy visits different states, so the training data shifts as the agent learns.

The **multi-armed bandit** problem is exploration with only one step and no states. The Recommender retrieval course treats bandits in depth, but this course does not assume that course. This course adds states and delayed rewards.

> **key:** RL is learning a policy from rewards that the agent's own actions produce. There is no correct answer per step, only a score, and the score is often delayed. So the agent must explore, and it must assign credit across time.

**The map of this course.** There are two families of methods. The course builds both families from the same foundations:

- **Value-based methods** learn how good each state or action is. Then they act greedily on those estimates: they pick the action with the best estimate. These methods are dynamic programming, Monte Carlo, temporal-difference learning, Q-learning and DQN (lessons 3 to 11).
- **Policy-based methods** adjust the policy's parameters directly, in the direction that raises expected reward. This family covers the policy gradient theorem, REINFORCE, actor-critic, GAE and PPO (lessons 12 to 17).

PPO, the last algorithm, is the optimizer of the classic RLHF recipe for language models (InstructGPT). The GRPO and RLVR course covers the critic-free variant that is now widely used to train reasoning models. The final lesson collects the practical lessons and points to those courses.

**Animation: Two families of RL methods built on one foundation**
1. Everything starts from the MDP: states, actions, rewards and transitions, plus the return the agent tries to maximize.
2. Value functions say how much future reward to expect. Value-based methods learn them and act greedily.
3. Policy-based methods learn the policy directly, and borrow a learned value function to cut noise. PPO sits where the two meet.

> **warn:** Misconception: reward is the same as the goal of each step. The agent maximizes total reward over the episode. A move that earns nothing now (or even costs something) can be the best move, if the move leads to more reward later.

**Quiz:** In the corridor, the robot's episode went right, left, right, right, right. Then the robot received +1. Why is it hard to learn from this episode which moves were good?
A. The reward arrives only at the end, so the episode alone does not say which of the five actions earned it
B. The reward is too small to produce a gradient
C. The environment did not tell the robot the correct action at each step, so the episode carries no information at all
D. The agent treats rewards of 0 as errors, and they cancel the final +1

*Answer:* A. The reward arrives only at the end, so the episode alone does not say which of the five actions earned it. This is the credit assignment problem. The +1 depends on the whole sequence. The episode does carry information: the robot reached the goal in 5 steps. But to spread that credit over earlier actions, you need many episodes. Or you need a way to estimate how good each intermediate state is, and value functions give exactly that estimate.

**Quiz:** An agent always picks the action it currently believes is best and never tries anything else. What can go wrong?
A. Nothing, as long as its learning rate is small
B. Its rewards become negative
C. It can stay with a mediocre action forever, because it never sees what the untried actions would have earned
D. It forgets the states it visited earlier

*Answer:* C. It can stay with a mediocre action forever, because it never sees what the untried actions would have earned. Pure exploitation only gathers data about the actions that the agent already prefers. If an early estimate is wrong, nothing corrects the estimate. Every method in this course has some form of exploration: epsilon-greedy actions, stochastic policies, or entropy bonuses.

## Lesson 2: MDPs: states, actions, transitions and the discounted return

To reason about RL precisely, we need a model of the agent's world. The standard model is the **Markov decision process** (MDP). Time moves in steps $t = 0, 1, 2, \dots$. At each step, the agent sees a state $S_t$ and picks an action $A_t$. The environment then answers with a reward $R_{t+1}$ and a next state $S_{t+1}$.

The reward has the index $t+1$ because it arrives together with the next state. This index is the convention of Sutton and Barto's textbook *Reinforcement Learning: An Introduction*, and this course follows it.

Three things fully describe an MDP: its states, its actions, and one function, the **dynamics**:

$$
p(s', r \mid s, a) = \Pr\{S_{t+1}=s',\ R_{t+1}=r \mid S_t=s,\ A_t=a\}
$$
*The probability of landing in state s' with reward r after taking action a in state s. For each (s, a), the probabilities over all (s', r) sum to 1.*

The word **Markov** names the key assumption. The next state and reward depend only on the current state and action, not on how the agent got there. In the corridor, the cell number is enough; knowing the path to the cell adds nothing. Sometimes something that matters is missing from the state (a velocity, a hidden card). Then the process is not Markov in that state, and the fix is to put more into the state. DQN, for example, stacks the last 4 Atari frames so that the state shows motion.

Transitions can be random. On an icy floor, "right" might move right with probability 0.8 and slip sideways otherwise. The agent does not need to know $p$; most of this course learns without $p$. But $p$ defines what "best" means.

**What does the agent maximize?** The agent maximizes the **return** $G_t$, the total of future rewards, not the next reward. Tasks that end (a game, a corridor run) are **episodic**. Tasks that go on forever (a thermostat) are **continuing**. The return discounts each future reward by a factor $\gamma$ (gamma) between 0 and 1 per step. The discount keeps the sum finite, and it makes the agent prefer sooner rewards:

$$
G_t = R_{t+1} + \gamma R_{t+2} + \gamma^2 R_{t+3} + \cdots = \sum_{k=0}^{\infty} \gamma^k R_{t+k+1} = R_{t+1} + \gamma\, G_{t+1}
$$
*The last form says that the return is the next reward plus gamma times the next return. Every algorithm in this course builds on this recursion.*

A worked example. An episode gives rewards $-1, -1, -1, +10$: three costly steps, then a prize. With $\gamma = 1$, the returns from each step are 7, 8, 9 and 10. With $\gamma = 0.9$, compute backwards with the recursion: $G_3 = 10$, $G_2 = -1 + 0.9 \times 10 = 8$, $G_1 = -1 + 0.9 \times 8 = 6.2$, $G_0 = -1 + 0.9 \times 6.2 = 4.58$. The prize is worth less the further away it is.

**Animation: Returns computed backwards with the recursion (gamma = 0.9)**
1. Four rewards from one episode. The return at each step will be the discounted sum of the rewards from that step on.
2. Start at the end: after the last step nothing follows, so G3 = 10.
3. G2 = -1 + 0.9 x 10 = 8. Each step back adds that step's reward and shrinks the rest by gamma.
4. G1 = -1 + 0.9 x 8 = 6.2 and G0 = -1 + 0.9 x 6.2 = 4.58. One backward pass computes every return.

How far ahead does an agent with discount $\gamma$ look? The agent gives a reward $k$ steps away the weight $\gamma^k$. The weights sum to $1/(1-\gamma)$. So $\gamma = 0.9$ behaves roughly like a 10-step horizon, and $\gamma = 0.99$ like a 100-step horizon. The weight drops below 1% after 44 steps for $\gamma = 0.9$, and after 459 steps for $\gamma = 0.99$. Move the slider to see the weights.

**Animation: How much a reward k steps ahead counts: gamma to the power k**
1. With gamma = 0.9 a reward 10 steps away counts 0.35 and one 44 steps away less than 0.01.
2. With gamma = 0.99 the agent still cares about rewards 100 steps away (weight 0.37). Long-horizon tasks need gamma close to 1.
3. With gamma = 0.5 the agent is short-sighted: a reward 5 steps away counts 0.03. Try the slider.

**Predict:** In the corridor (reward +1 only at the goal, 0 otherwise), compare $\gamma = 1$ and $\gamma = 0.9$. With $\gamma = 1$, is a 3-step path to the goal better than a 30-step path?

*Answer:* With $\gamma = 1$, both paths have a return of exactly 1, so the agent has **no reason to hurry**. With $\gamma = 0.9$, the 3-step path is worth $0.9^2 = 0.81$ from the start, because the +1 arrives with the third reward. The 30-step path is worth $0.9^{29} \approx 0.047$. There are two common fixes for "no reason to hurry": a discount below 1, or a small negative reward per step. The gridworlds in the next lessons use a small negative reward per step.

> **key:** An MDP is states, actions and dynamics $p(s', r \mid s, a)$, with the Markov property. The agent maximizes the expected return $G_t = R_{t+1} + \gamma G_{t+1}$. The discount $\gamma$ sets how far ahead the agent looks: about $1/(1-\gamma)$ steps.

**Quiz:** A robot's state includes its position but not its velocity. The outcome of 'brake' depends on how fast the robot is moving. What is the problem?
A. You must set the discount factor to 1
B. The state is not Markov: the same state can lead to different outcomes depending on hidden history, so the state should include velocity (or recent positions)
C. The reward is not Markov, so you must clip it
D. Nothing; MDPs allow random transitions

*Answer:* B. The state is not Markov: the same state can lead to different outcomes depending on hidden history, so the state should include velocity (or recent positions). MDPs allow random transitions, but the probabilities must depend only on the current state and action. Here the probabilities depend on velocity, which the state hides. So the history carries information that the state does not. Adding velocity restores the Markov property. Stacking recent observations, as DQN does with 4 frames, also restores it.

**Quiz:** An episode's rewards are 0, 0, 5 and gamma = 0.8. What is the return G0?
A. 5
B. 4
C. 0
D. 3.2

*Answer:* D. 3.2. $G_0 = 0 + 0.8 \times 0 + 0.8^2 \times 5 = 0.64 \times 5 = 3.2$. Equivalently backwards: $G_2 = 5$, $G_1 = 0 + 0.8 \times 5 = 4$, $G_0 = 0 + 0.8 \times 4 = 3.2$.

## Lesson 3: Value functions and the Bellman expectation equation

Here is a 4 x 4 grid, Example 4.1 in Sutton and Barto. The top-left and bottom-right corners are the exit (one terminal state drawn twice). A **terminal state** is a state where the episode ends. In the other 14 cells, the agent can move up, down, left or right. A move into a wall leaves the agent where it is. Every move costs a reward of $-1$, so the return from a cell is minus the number of steps taken to get out.

Suppose the agent wanders at random, and picks each of the four moves with probability 1/4. How many steps should the agent expect to take from each cell? That number, with a minus sign, is the cell's **value** under this policy.

Formally, a **policy** $\pi(a \mid s)$ gives the probability of each action in each state. The **state-value function** $v_\pi(s)$ is the expected return when you start in $s$ and follow $\pi$. The **action-value function** $q_\pi(s, a)$ is the expected return when you start in $s$, take action $a$ first, and follow $\pi$ after that.

$$
v_\pi(s) = \mathbb{E}_\pi\left[G_t \mid S_t = s\right], \qquad q_\pi(s,a) = \mathbb{E}_\pi\left[G_t \mid S_t = s, A_t = a\right]
$$

Apply the recursion $G_t = R_{t+1} + \gamma G_{t+1}$ inside the expectation. The result is the **Bellman expectation equation**, named after Richard Bellman, who developed dynamic programming in the 1950s. In words, the value of a state is an average of the immediate reward plus the discounted value of the next state. The average is over the actions that the policy might take, then over where each action might lead.

$$
v_\pi(s) = \sum_a \pi(a \mid s) \sum_{s', r} p(s', r \mid s, a)\,\big[\, r + \gamma\, v_\pi(s') \,\big]
$$
*One equation per state. Together the equations form a linear system. The unique solution of the system is v_pi (for gamma < 1, or for episodic tasks where every policy eventually terminates).*

**Iterative policy evaluation** solves the system by turning the equation into an update. Start with all values 0. In each **sweep**, replace every state's value by the right-hand side, computed from the previous sweep's values. Each sweep pushes information one step further from the exits. **Bootstrapping** means updating an estimate from other estimates, as this update does. Bootstrapping reappears in every value-based method in this course.

**Animation: Iterative policy evaluation of the random policy, sweep by sweep**
1. Sweep 0: every estimate is 0. The two corners are the terminal state, whose value is always 0.
2. Sweep 1: every non-terminal cell becomes -1, the cost of one move. The estimate only sees one step ahead.
3. Sweep 2: cells next to an exit become -1.75. From cell 1, moving left (1 in 4) exits after one step; the other three moves cost -1 and land on cells currently worth -1, so the update is 0.25 x (-1) + 0.75 x (-2) = -1.75.
4. Sweep 3: values keep falling as longer paths are counted. No cell is below -3 yet, because three sweeps can only count three moves.
5. Sweep 10: the far corners have reached -8.97 and are still falling. Information from the exits needs many sweeps to settle.
6. Converged: v_pi. From cell 3, the corner farthest from both exits along the walls, the random walker needs 22 steps on average; next to an exit, 14.

```
import numpy as np
MOVES = [(-1, 0), (1, 0), (0, 1), (0, -1)]        # up, down, right, left

def step(s, a):                                    # 4x4 grid, states 0..15
    r, c = divmod(s, 4)
    nr, nc = r + MOVES[a][0], c + MOVES[a][1]
    if not (0 <= nr < 4 and 0 <= nc < 4):          # bumping a wall: stay put
        nr, nc = r, c
    return nr * 4 + nc

TERMINAL = {0, 15}
V = np.zeros(16)
for sweep in range(1, 1001):
    V_new = np.zeros(16)
    for s in range(16):
        if s in TERMINAL:
            continue
        # Bellman expectation: average over the 4 equally likely actions
        V_new[s] = sum(0.25 * (-1 + V[step(s, a)]) for a in range(4))
    delta, V = np.abs(V_new - V).max(), V_new
    if delta < 1e-4:
        break
print(sweep, "sweeps")
print(V.reshape(4, 4).round(1))
```
*Iterative policy evaluation for the random policy (gamma = 1). Output: 173 sweeps, then the grid of values shown in the last scene of the figure.*

The numbers show two consequences.

First, **values let you compare actions without looking far ahead**. The action value $q_\pi(s,a) = \sum_{s',r} p(s',r \mid s,a)[r + \gamma v_\pi(s')]$ is one step of lookahead on top of $v_\pi$. From cell 11 (row 2, column 3), moving down exits at once: $q_\pi(11, \text{down}) = -1 + 0 = -1$. From cell 7 (row 1, column 3), moving down lands on cell 11, worth $-14$: $q_\pi(7, \text{down}) = -1 + (-14) = -15$.

Second, **values describe one particular policy**. These numbers are for random wandering. A sensible agent exits in at most 3 moves from anywhere. The next lesson turns values into better policies.

**Predict:** Cell 5 (row 1, column 1) has value $-18$ under the random policy. Its neighbours are cells 1 and 4 (each $-14$) and cells 6 and 9 (each $-20$). Check the Bellman equation for cell 5 before you read on.

*Answer:* $v_\pi(5) = \tfrac14[(-1-14) + (-1-14) + (-1-20) + (-1-20)] = \tfrac14(-72) = -18$. The equation holds exactly, as it must at convergence. $v_\pi$ is the fixed point of the update: the one set of values that the update leaves unchanged.

> **key:** $v_\pi(s)$ is the expected return from $s$ under policy $\pi$. The Bellman expectation equation says that a state's value equals the expected immediate reward plus the discounted value of where you land. Policy evaluation iterates the equation as an update, and converges to $v_\pi$.

> **warn:** Misconception: the value of a state is the reward you get there. Value is the expected sum of all future (discounted) rewards from that state, under a given policy. Every cell here has the same reward, $-1$, but the values go from $-14$ to $-22$.

**Quiz:** In the 4 x 4 grid under the random policy, moving left from cell 1 reaches the terminal corner. What is the action value q_pi(1, left)?
A. -14
B. 0
C. -1
D. -15

*Answer:* C. -1. Moving left from cell 1 lands on the terminal state with reward $-1$. The terminal state's value is 0, so $q_\pi(1, \text{left}) = -1 + 0 = -1$. The state value $v_\pi(1) = -14$ is lower, because the random policy usually does not pick that move.

**Quiz:** Why does each sweep of policy evaluation change cells far from the exits more slowly at first?
A. The update uses the previous sweep's values, so information from the exits travels about one cell per sweep
B. Far cells have smaller rewards
C. The policy is less random far from the exits
D. Gamma applies twice for far cells

*Answer:* A. The update uses the previous sweep's values, so information from the exits travels about one cell per sweep. Each update looks one step ahead at the current estimates. The exits are the only source of exact information (value 0). So the effect of the exits spreads outward one step per sweep. This is bootstrapping: estimates built from estimates.

## Lesson 4: Optimal values, policy iteration and value iteration

A new world comes from Russell and Norvig's *Artificial Intelligence: A Modern Approach*. The world is a 3 x 4 grid with one wall cell. It has an exit worth +1 in the top-right corner and an exit worth $-1$ right below that corner. Each move costs $-0.04$.

The floor is slippery: a move goes the intended way with probability 0.8, and slips to each side with probability 0.1. A move into a wall leaves the agent where it is. The agent starts in the bottom-left corner. What is the best way to play?

The previous lesson computed the value of one fixed policy. Now we want the best policy, and its values.

A policy is **optimal** if its value is at least as high as every other policy's value, in every state. We write its values as $v_*(s)$ and $q_*(s,a)$. Once you know $q_*$, acting optimally is easy: in each state, pick the action with the highest $q_*$. Acting **greedily** means picking the best action according to some value estimate.

The optimal values satisfy their own Bellman equation. This equation has a max over actions instead of an average under a policy:

$$
v_*(s) = \max_a \sum_{s', r} p(s', r \mid s, a)\,\big[\, r + \gamma\, v_*(s') \,\big], \qquad q_*(s,a) = \sum_{s',r} p(s',r \mid s,a)\big[\, r + \gamma \max_{a'} q_*(s',a') \,\big]
$$
*The Bellman optimality equations. The max makes them nonlinear, so we solve them by iteration, not as one linear system.*

**Value iteration** turns the optimality equation into an update, exactly as policy evaluation did with the expectation equation. Start from zeros. Then repeatedly set each state's value to the best one-step lookahead. Here $\gamma = 1$, and the exits keep their values $+1$ and $-1$.

**Animation: Value iteration on the slippery 3 x 4 world**
1. Sweep 0: only the two exits have values. The wall cell (row 1, col 1) is masked.
2. Sweep 1: the cell left of +1 jumps to 0.76 = -0.04 + 0.8 x 1. Everything else just pays the move cost.
3. Sweep 2: good news spreads one cell further. The cell below that, (1,2), reaches 0.464 by moving up, despite a 0.1 chance of slipping into the -1 exit.
4. Sweep 3: the top row is filling in; the bottom row is still negative except (2,2).
5. Sweep 5: the start cell (2,0) is now positive, 0.162.
6. Sweep 10: changes are now small (the largest is 0.044).
7. Converged after 28 sweeps (no change above 0.000001): v*. From the start, the best expected return is 0.705.

**Animation: The greedy policy read off v***
1. Greedy actions with respect to the converged values. From the start the agent goes up and along the top, away from the -1 exit.
2. Cell (2,3) moves LEFT, away from the goal. Going up would reach (1,3), the -1 exit, with probability 0.8: q(up) = -0.74 versus q(left) = 0.388. A long safe route beats a short risky one.
3. Cell (1,2) moves up, a close call: q(up) = 0.660 versus q(left) = 0.641. Up reaches 0.918 with probability 0.8, but slips into -1 with probability 0.1.

```
import numpy as np
ROWS, COLS, WALL = 3, 4, (1, 1)
EXIT = {(0, 3): 1.0, (1, 3): -1.0}
MOVE = {"U": (-1, 0), "D": (1, 0), "L": (0, -1), "R": (0, 1)}
SIDE = {"U": "LR", "D": "LR", "L": "UD", "R": "UD"}
STATES = [(r, c) for r in range(ROWS) for c in range(COLS) if (r, c) != WALL]

def go(s, a):
    r, c = s[0] + MOVE[a][0], s[1] + MOVE[a][1]
    ok = 0 <= r < ROWS and 0 <= c < COLS and (r, c) != WALL
    return (r, c) if ok else s

def q(V, s, a):          # intended move 0.8, slip to each side 0.1
    nxt = [(0.8, go(s, a))] + [(0.1, go(s, b)) for b in SIDE[a]]
    return -0.04 + sum(p * V[s2] for p, s2 in nxt)

V = {s: EXIT.get(s, 0.0) for s in STATES}
for sweep in range(1, 1000):
    new = {s: V[s] if s in EXIT else max(q(V, s, a) for a in MOVE)
           for s in STATES}
    delta = max(abs(new[s] - V[s]) for s in STATES)
    V = new
    if delta < 1e-6:
        break
policy = {s: max(MOVE, key=lambda a: q(V, s, a))
          for s in STATES if s not in EXIT}
print("converged after", sweep, "sweeps")
print("V(start) =", round(V[(2, 0)], 3), " policy row 2:",
      [policy[(2, c)] for c in range(4)])
```
*Value iteration on the slippery world. Output: converged after 28 sweeps; V(start) = 0.705; policy row 2: ['U', 'L', 'L', 'L']. These are the gamma = 1 values that Russell and Norvig give for this world. The tests in aima-python, the book's companion code, use gamma = 0.9, so they show lower values.*

**Policy iteration** is the other classic method. It alternates two steps:

1. **Evaluate** the current policy fully (the previous lesson).
2. **Improve** the policy by acting greedily with respect to those values.

The **policy improvement theorem** guarantees that the greedy policy is at least as good in every state. If nothing changes, the policy is optimal. Starting from "always up", policy iteration needs 5 rounds here. The start cell's value goes $-1.466$, $0.508$, $0.691$, $0.705$, and the fifth round changes nothing.

Notice that the *policy* often settles long before the *values*. In value iteration, the greedy policy here stops changing after sweep 12. The values need 28 sweeps to settle within 0.000001. In the 4 x 4 grid of the previous lesson, one improvement step on the random policy's values already gives an optimal policy.

> **tip:** Sutton and Barto call the general pattern **generalized policy iteration**. One process makes the values match the current policy. The other process makes the policy greedy with respect to the values. Nearly every RL algorithm in this course is a version of this pattern, with sampled experience in place of the known dynamics.

Both methods need the dynamics $p(s', r \mid s, a)$ and a sweep over every state. This approach is **dynamic programming** (DP), Bellman's term from the 1950s. DP has two limits. Most real problems do not give you $p$. And most have far too many states to sweep: Backgammon has about $10^{20}$ states.

The rest of the course removes both limits. First it learns from sampled experience, then it approximates values with functions.

> **key:** $v_*$ and $q_*$ satisfy the Bellman optimality equation, which has a max over actions. Value iteration iterates that equation. Policy iteration alternates full evaluation and greedy improvement. Both are dynamic programming: they need a model and a sweep over all states.

**Quiz:** In the slippery world, why does the optimal action at (2,3), right below the -1 exit, point left rather than up toward the +1 corner?
A. The rules do not allow moving up next to an exit
B. Value iteration had not converged at that cell
C. The discount factor makes long paths better
D. Up lands on the -1 exit with probability 0.8, so its value (-0.74) is far below going around (0.388)

*Answer:* D. Up lands on the -1 exit with probability 0.8, so its value (-0.74) is far below going around (0.388). The cell above (2,3) is (1,3), the $-1$ exit. Going up ends the episode there 80% of the time. The longer route goes left and around the wall. That route costs a few $-0.04$ steps but almost never touches $-1$. Here $\gamma = 1$, so discounting plays no role.

**Quiz:** You run value iteration and stop after 12 sweeps, long before the values converge. Is the greedy policy from those values useful?
A. No, a greedy policy is only valid after the values converge exactly
B. Yes; here it is already the optimal policy, because the greedy action only needs the right ranking of actions, not exact values
C. Only if gamma is less than 1
D. No, value iteration has no policy until you run policy iteration

*Answer:* B. Yes; here it is already the optimal policy, because the greedy action only needs the right ranking of actions, not exact values. Greedy action selection depends only on which action has the largest lookahead value. The ranking usually becomes correct before the values settle. In this world, the greedy policy stops changing at sweep 12, while the values need 28 sweeps to converge.

## Lesson 5: Learning without a model: Monte Carlo estimates from episodes

Five squares are in a row, labelled A to E. A token starts on C. Each step, the token moves one square left or right with equal probability. Falling off the right end pays +1. Falling off the left end pays 0. Nothing else pays anything.

This is the **random walk** of Sutton and Barto's Example 6.2. With $\gamma = 1$, the value of a square is the probability of finishing on the right from that square. The values work out to $1/6, 2/6, 3/6, 4/6, 5/6$ for A to E.

Now pretend you do not know the rules. You can only watch episodes. How do you estimate the values?

The most direct answer: a state's value is an expected return, so **average the returns you observed** after visits to the state. That is the **Monte Carlo** (MC) method, named after the casino because it relies on random sampling. **First-visit MC** averages, for each episode, the return after the first visit to the state. **Every-visit MC** uses every visit. Both converge to $v_\pi$ as the number of visits grows, by the law of large numbers from the probability course.

MC needs no model: no $p(s', r \mid s, a)$, only complete episodes. MC also does no bootstrapping. Each estimate comes from real returns, never from other estimates.

**Animation: First-visit Monte Carlo estimates on the random walk (one run)**
1. True values: the probability of exiting on the right, 1/6 to 5/6.
2. After 1 episode, which happened to exit on the right after visiting every square: every estimate is 1. One sample says little.
3. After 10 episodes: 0.143, 0.25, 0.4, 0.5, 0.667. The ordering is right; the numbers are still rough (A was visited in only 7 episodes).
4. After 100 episodes: 0.207, 0.378, 0.54, 0.711, 0.9. Closer, but each is still off by a few hundredths.
5. After 1,000 episodes: 0.139, 0.293, 0.48, 0.65, 0.809. Errors shrink only like 1 over the square root of the visits, so on average 10 times more data gives only about 3 times less error; one run is noisier than that.

```
import numpy as np
TRUE = np.arange(1, 6) / 6                    # A..E: 1/6 .. 5/6

def episode(rng):                             # start at C, step left or right
    s, steps = 2, []
    while True:
        s2 = s + (1 if rng.random() < 0.5 else -1)
        steps.append((s, 1.0 if s2 == 5 else 0.0, s2))
        s = s2
        if s2 < 0 or s2 > 4:
            return steps

rng = np.random.default_rng(1)
sums, visits = np.zeros(5), np.zeros(5)
for e in range(1, 1001):
    steps = episode(rng)
    G = steps[-1][1]                          # undiscounted: return = final reward
    for s in set(x[0] for x in steps):        # first visit of each state
        sums[s] += G
        visits[s] += 1
    if e in (1, 10, 100, 1000):
        print(e, (sums / np.maximum(visits, 1)).round(3))
```
*First-visit Monte Carlo prediction. Output: 1 [1. 1. 1. 1. 1.], 10 [0.143 0.25 0.4 0.5 0.667], 100 [0.207 0.378 0.54 0.711 0.9], 1000 [0.139 0.293 0.48 0.65 0.809].*

Keeping a running sum per state works. But most RL methods use the **incremental form** of an average. After you see a new return $G$ for state $s$, move the estimate a fraction $\alpha$ of the way toward $G$:

$$
V(S_t) \leftarrow V(S_t) + \alpha\,\big[\, G_t - V(S_t) \,\big]
$$
*With alpha = 1/n for the n-th visit, this update is exactly the sample average. A constant alpha gives recent returns more weight, which helps when the policy (and so the true value) keeps changing.*

The bracket, target minus estimate, is an error signal, like the residual in regression. Every learning rule in the rest of the course has this shape: estimate plus step size times (target minus estimate). The rules differ only in the target.

**MC for control.** To improve a policy without a model, estimate action values $Q(s, a)$ instead of $V(s)$. The reason: choosing an action from $V$ would need the model to look one step ahead.

Also keep exploring. If the policy never tries an action, MC never estimates that action's $Q$. A common fix is an **epsilon-greedy** policy, which takes the greedy action most of the time and a random action with probability $\varepsilon$. MC then follows the generalized policy iteration pattern from the previous lesson, with averages in place of sweeps.

> **warn:** Monte Carlo has two costs. First, it must wait until an episode ends before it learns anything. The wait makes MC impossible in continuing tasks and slow in long ones. Second, its targets are noisy: a return sums every random reward and transition until the end. The next lesson's temporal-difference learning attacks both costs.

> **key:** Monte Carlo estimates a value by averaging observed returns. It needs no model, does no bootstrapping, and is unbiased. But it waits for episodes to end, and its targets have high variance. The incremental update $V \leftarrow V + \alpha(G - V)$ is the template for every later method.

**Quiz:** Why does model-free control learn Q(s, a) rather than V(s)?
A. Choosing an action from V needs a one-step lookahead through the dynamics p(s', r | s, a), which a model-free agent does not have; with Q the best action is the argmax
B. Q has fewer entries than V
C. You cannot estimate V from episodes
D. Q does not need exploration

*Answer:* A. Choosing an action from V needs a one-step lookahead through the dynamics p(s', r | s, a), which a model-free agent does not have; with Q the best action is the argmax. With $v_*$ alone, the best action is $\arg\max_a \sum_{s',r} p(s',r \mid s,a)[r + \gamma v_*(s')]$, which needs $p$. With $q_*$ it is $\arg\max_a q_*(s,a)$, no model required.

**Quiz:** A first-visit MC estimate for state A uses 7 episodes after 10 episodes, and 604 episodes after 1,000. Roughly how much smaller should its standard error be at 1,000 episodes?
A. About 86 times smaller
B. About 2 times smaller
C. About 9 times smaller
D. The same

*Answer:* C. About 9 times smaller. Standard error scales like $1/\sqrt{n}$. $\sqrt{604/7} \approx 9.3$, so about 9 times smaller. That slow $1/\sqrt{n}$ improvement is why the variance of the target matters so much in RL.

## Lesson 6: Temporal-difference learning: updating a guess from a guess

We use the same random walk, with every estimate starting at 0.5. The first episode goes C, D, E, D, C, D, E and exits on the right with +1. Monte Carlo would wait until the end. Then it would move every visited state toward the return 1.

**Temporal-difference** (TD) learning updates after every single step. It moves the estimate toward the reward of that step plus the current estimate of the next state. The move from C to D gives the target $0 + V(D) = 0.5$. That target equals $V(C)$, so nothing changes. The same holds for every step until the last one, from E to the right exit. There the target is $1 + 0 = 1$, because the terminal state is worth 0.

With step size $\alpha = 0.1$, $V(E)$ rises from 0.5 to 0.55. After the first episode, only E has changed.

$$
V(S_t) \leftarrow V(S_t) + \alpha\,\big[\, \underbrace{R_{t+1} + \gamma V(S_{t+1})}_{\text{TD target}} - V(S_t) \,\big], \qquad \delta_t = R_{t+1} + \gamma V(S_{t+1}) - V(S_t)
$$
*TD(0), from Richard Sutton's 1988 paper. delta is the TD error. It measures how much better or worse things look one step later than they did before.*

TD combines the two previous ideas. Like Monte Carlo, TD learns from raw experience without a model. Like dynamic programming, TD **bootstraps**: its target contains an estimate, $V(S_{t+1})$, instead of the full return. So TD can learn during an episode. It can also learn in continuing tasks that never end, and from incomplete episodes.

This trade has a precise shape. Here, *bias* means that the average target differs from the true value. *Variance* means how much the target changes from one sample to the next.

- **The MC target $G_t$ is unbiased but noisy.** It is a sample of the true expected return, but it sums every random step until the end.
- **The TD target $R_{t+1} + \gamma V(S_{t+1})$ has low variance but is biased** while $V$ is wrong. It depends on one random step. Everything after that step is the current guess.

**Predict:** On the random walk, give TD(0) and constant-step Monte Carlo each their best step size. Which method do you expect to reach lower error within 100 episodes?

*Answer:* **TD**, as in Sutton and Barto's Example 6.2 (the right-hand graph). We measured the RMS error (root mean square error: the square root of the average squared gap between estimates and true values).

In our runs (100 runs each, estimates starting at 0.5), TD with $\alpha = 0.05$ reached an RMS error of 0.035 after 100 episodes. The best Monte Carlo setting that we tried ($\alpha = 0.02$) was at 0.082. TD reuses what it has already learned about D when it updates C. Monte Carlo treats the return of every episode as an independent fact about each state.

**Animation: RMS error of the value estimates on the random walk (mean of 100 runs)**
1. After 10 episodes: TD with the larger step size (0.1) is already well ahead; Monte Carlo moves slowly because each return is noisy.
2. After 25 episodes: TD at alpha = 0.1 is at 0.054; Monte Carlo is around 0.14 to 0.16.
3. After 50 episodes: TD with alpha = 0.1 has stopped improving (0.051): a large constant step keeps it jumping around the true values.
4. After 100 episodes: TD alpha = 0.05 at 0.035, TD 0.1 at 0.056, Monte Carlo 0.082 and 0.095. Smaller steps are slower but settle closer.

```
import numpy as np
TRUE = np.arange(1, 6) / 6                   # states A..E = 0..4

def episode(rng):                            # start at C, step left or right
    s, steps = 2, []
    while 0 <= s <= 4:
        s2 = s + rng.choice([-1, 1])
        steps.append((s, 1.0 if s2 == 5 else 0.0, s2))
        s = s2
    return steps

def learn(method, alpha, episodes=100, runs=100):
    rng, rms = np.random.default_rng(0), np.zeros(episodes)
    for _ in range(runs):
        V = np.full(5, 0.5)
        for e in range(episodes):
            steps = episode(rng)
            G = steps[-1][1]                 # undiscounted: return = final reward
            for s, r, s2 in steps:
                if method == "TD":           # bootstrap from the next estimate
                    v2 = V[s2] if 0 <= s2 <= 4 else 0.0
                    V[s] += alpha * (r + v2 - V[s])
                else:                        # Monte Carlo: wait for the return
                    V[s] += alpha * (G - V[s])
            rms[e] += np.sqrt(np.mean((V - TRUE) ** 2)) / runs
    return rms

for method, alpha in [("TD", 0.05), ("TD", 0.1), ("MC", 0.02), ("MC", 0.03)]:
    r = learn(method, alpha)
    print(method, alpha, "RMS after 10/25/50/100 episodes:", r[[9, 24, 49, 99]].round(3))
```
*TD(0) versus constant-step Monte Carlo on the 5-state random walk. Output: TD 0.05 [0.174 0.109 0.054 0.035], TD 0.1 [0.127 0.054 0.051 0.056], MC 0.02 [0.194 0.155 0.11 0.082], MC 0.03 [0.182 0.141 0.101 0.095].*

Tabular TD(0) keeps one stored value per state, in a table. For a fixed policy, tabular TD(0) converges to $v_\pi$ in the mean for a small enough constant step size (Sutton, 1988). It converges with probability 1 if the step size decreases appropriately (Dayan, 1992). Sutton and Barto add that no one has proved in general which of TD and MC converges faster. But in practice, TD has usually been faster on stochastic tasks.

Remember the TD error $\delta_t$ by name. It drives Q-learning in the next lesson. It also drives the critic in actor-critic methods, and the advantage estimates of GAE and PPO at the end of the course.

> **key:** TD(0) updates $V(S_t)$ toward $R_{t+1} + \gamma V(S_{t+1})$ after every step. It bootstraps like DP, but it learns from samples like MC. Its target has lower variance, but the target is biased while the estimates are wrong. In practice, TD usually learns faster than Monte Carlo.

**Quiz:** In the first random-walk episode (C, D, E, D, C, D, E, exit right), why did TD(0) change only V(E)?
A. TD only updates the last state of each episode
B. All estimates started at 0.5 and every non-final step had reward 0. So each TD error was 0 + 0.5 - 0.5 = 0, except on the final step into the +1 exit
C. The step size was too small for the other states
D. C and D were visited twice, which cancels their updates

*Answer:* B. All estimates started at 0.5 and every non-final step had reward 0. So each TD error was 0 + 0.5 - 0.5 = 0, except on the final step into the +1 exit. Every transition between non-terminal states had the target $0 + V(\text{next}) = 0.5$ and the estimate 0.5. Only the last step, from E to the exit, had a nonzero TD error: $1 + 0 - 0.5 = 0.5$. That error times $\alpha = 0.1$ gives the change to 0.55.

**Quiz:** A robot runs a continuing task that never resets. Which method can learn the values for this task?
A. Monte Carlo, with a large enough number of episodes
B. Neither, because values are undefined without episodes
C. Only dynamic programming
D. TD, because it updates from one step of experience and never needs the episode to end

*Answer:* D. TD, because it updates from one step of experience and never needs the episode to end. Monte Carlo needs complete returns, and a never-ending task never gives them. The TD target needs only the next reward and the estimate for the next state. (With $\gamma < 1$, values in a continuing task are well defined.)

## Lesson 7: SARSA and Q-learning: on-policy versus off-policy control

The last two lessons learned values $V(s)$ from experience. But $V$ is not enough to pick actions without a model. To choose the best action from $V$, you need a one-step lookahead through $p(s', r \mid s, a)$, and we do not have $p$. So model-free **control** learns **action values** $Q(s, a)$ and acts greedily on them. Control means finding a good policy, not only evaluating one.

Control also needs exploration. The simplest rule is **epsilon-greedy**: with probability $\varepsilon$, take a random action; otherwise, take the action with the highest $Q$. In one-step bandit problems, the cost of epsilon-greedy is easy to measure. Here, epsilon-greedy is part of a multi-step task. In a multi-step task, a random move can also change every state that follows.

Two TD control algorithms differ in one term: the value of the next state that the target uses.

- **SARSA** (Rummery and Niranjan, 1994) bootstraps from the action the agent **will actually take** next, chosen epsilon-greedily. The name comes from the quintuple $S_t, A_t, R_{t+1}, S_{t+1}, A_{t+1}$ that SARSA uses. SARSA learns the value of the policy it follows, exploration included. That makes SARSA **on-policy**.
- **Q-learning** (Watkins, 1989) bootstraps from the **best** next action, whatever action the agent takes. Q-learning learns $q_*$, the values of the greedy policy, while it follows an exploratory policy.

Q-learning is **off-policy**. Off-policy learning means learning about one policy (the **target policy**) from data that another policy (the **behavior policy**) generates.

$$
\text{SARSA: } Q(S_t,A_t) \leftarrow Q(S_t,A_t) + \alpha\big[R_{t+1} + \gamma Q(S_{t+1},A_{t+1}) - Q(S_t,A_t)\big]
$$

$$
\text{Q-learning: } Q(S_t,A_t) \leftarrow Q(S_t,A_t) + \alpha\big[R_{t+1} + \gamma \max_a Q(S_{t+1},a) - Q(S_t,A_t)\big]
$$
*Q-learning converges to q* with probability 1 if every state-action pair keeps getting updates and the step sizes shrink appropriately (Watkins and Dayan, 1992).*

The classic test of the difference is **Cliff Walking** (Sutton and Barto, Example 6.6; also in Gymnasium as CliffWalking). The world is a 4 x 12 grid. The start is bottom-left and the goal is bottom-right. The ten cells between them along the bottom are a cliff.

Each move costs $-1$. A step into the cliff costs $-100$ and sends the agent back to the start. We train both methods with $\varepsilon = 0.1$, step size $\alpha = 0.5$ and $\gamma = 1$. Each method gets 500 episodes in each of 50 independent runs.

**Predict:** Q-learning learns the values of the optimal policy, the shortest path. Which method do you expect to collect more reward per episode *while training* with $\varepsilon = 0.1$?

*Answer:* **SARSA.** Over episodes 100 to 499, SARSA averaged $-28.1$ per episode and Q-learning averaged $-48.9$. The greedy path of Q-learning runs right along the cliff edge. With 10% random moves, Q-learning regularly falls off. The values of SARSA include the cost of its own random moves. So cells next to the cliff look bad to SARSA, and SARSA learns a path one row further up or along the top.

**Animation: Cliff Walking: the greedy paths each method learned (run 0)**
1. The grid. S is the start, G the goal, C the cliff (-100 and back to start). Every move costs -1.
2. Q-learning's greedy path: up one row, along the cliff edge, down to G. 13 moves, the optimal route. All 50 runs learned this 13-move path.
3. SARSA's greedy path in run 0: up to the top row, across, and down: 17 moves. Being next to the cliff is costly for a policy that moves randomly 10% of the time, and SARSA's values account for that.

**Animation: Sum of rewards per episode during training (mean of 50 runs)**
1. Episodes 1 to 50: both methods are still finding the goal and falling often.
2. Episodes 51 to 100: SARSA is already near its final level; Q-learning has settled about 15 points lower.
3. Episodes 101 to 500: SARSA -28.1, Q-learning -48.9. Q-learning knows the better path but pays for walking it while exploring.

```
def run(method, episodes=500, alpha=0.5, eps=0.1, seed=0):
    rng, Q = np.random.default_rng(seed), np.zeros((4, 12, 4))
    sums = []
    for _ in range(episodes):
        s = START
        a = eps_greedy(Q, s, eps, rng)
        total = 0
        while True:
            s2, r, done = step(s, a)     # -1 per move, -100 and back to start on the cliff
            total += r
            a2 = eps_greedy(Q, s2, eps, rng)
            if method == "sarsa":        # the action we will actually take
                nxt = Q[s2][a2]
            else:                        # Q-learning: the best action
                nxt = Q[s2].max()
            target = r + (0 if done else nxt)
            Q[s][a] += alpha * (target - Q[s][a])
            s, a = s2, a2
            if done:
                break
        sums.append(total)
    return np.array(sums), Q
```
*The core of the experiment (gamma = 1). The step function holds the grid rules. The eps_greedy function makes the epsilon-greedy choice, with random tie-breaking. The two figures show the results from 50 seeds.*

Which method is "right"? Both are, for different questions. Q-learning answers "what is the best path if I stop exploring?". Its learned greedy policy is the optimal one. SARSA answers "what is the best path given that I will keep exploring like this?". If you reduce $\varepsilon$ toward 0 over time, both methods converge to the optimal policy.

A third variant, **Expected SARSA**, bootstraps from the average next value under the policy, $\sum_a \pi(a \mid S_{t+1}) Q(S_{t+1}, a)$. Expected SARSA removes the noise that comes from sampling $A_{t+1}$. On a real robot, a fall off the cliff breaks something. In that case, the caution of SARSA is often what you want.

The SARSA result has one more lesson. In 40 of 50 runs, the greedy path of SARSA was the 17-move top route. In 3 runs, the greedy path was a 19-move route. In the other 7 runs, the purely greedy policy was stuck in a loop in cells that SARSA rarely visited. The values of SARSA are accurate along the paths that SARSA follows, not everywhere.

> **key:** SARSA bootstraps from the action it will take. SARSA is on-policy: it learns the value of its exploring policy. Q-learning bootstraps from the best action. Q-learning is off-policy: it learns $q_*$ while it explores. Off-policy learning is what lets DQN learn from old data in a replay buffer.

**Quiz:** A Q-learning agent and a SARSA agent both explore with epsilon = 0.3. After long training, which statement is true?
A. Both have learned q*
B. SARSA's Q approximates q*; Q-learning's Q approximates the epsilon-greedy policy's value
C. Q-learning's Q approximates q*; SARSA's Q approximates the value of the epsilon-greedy policy it follows
D. Neither converges while epsilon is above 0

*Answer:* C. Q-learning's Q approximates q*; SARSA's Q approximates the value of the epsilon-greedy policy it follows. The Q-learning target uses $\max_a Q(S_{t+1}, a)$, the next value under the greedy policy, whatever the agent does. The SARSA target uses the action that the agent took. So SARSA estimates $q_\pi$ for the epsilon-greedy policy. With a fixed epsilon, both methods converge to their own targets.

**Quiz:** Why can Q-learning reuse transitions that an older, different policy collected long ago, while SARSA cannot do so directly?
A. The Q-learning target does not depend on which action the behavior policy takes next, only on the max over actions
B. Q-learning uses a smaller step size
C. SARSA does not store transitions
D. Old transitions have zero reward

*Answer:* A. The Q-learning target does not depend on which action the behavior policy takes next, only on the max over actions. A stored transition $(s, a, r, s')$ is all that Q-learning needs. Q-learning computes the target $r + \gamma \max_a Q(s', a)$ with the current Q. The SARSA target needs the next action as the current policy would choose it, and the old data does not contain that action. This is why DQN, which is built on Q-learning, can use a replay buffer.

## Lesson 8: n-step returns and lambda-returns: the dial between TD and Monte Carlo

TD(0) looks one reward ahead and then trusts its estimate. Monte Carlo looks all the way to the end. Nothing forces either extreme. You can take 2 real rewards and then bootstrap, or 4, or 8. With the corridor's rewards $R_1, R_2, R_3, \dots$, the 2-step target from the start is $R_1 + \gamma R_2 + \gamma^2 V(S_2)$.

$$
G_{t:t+n} = R_{t+1} + \gamma R_{t+2} + \cdots + \gamma^{n-1} R_{t+n} + \gamma^n V(S_{t+n})
$$
*The n-step return: n real rewards, then the current estimate of the state n steps later. With n = 1, it is the TD(0) target. If the episode ends before t + n, it is the full Monte Carlo return.*

A larger $n$ relies less on the current estimates, which can be wrong, so it has less bias. But a larger $n$ puts more random rewards in the sum, so it has more variance.

We tested this trade on the 19-state version of the random walk (Sutton and Barto, Example 7.1). The left exit gives reward $-1$ and the right exit gives $+1$. Each episode starts in the middle, and the estimates start at 0. We measured the RMS error averaged over the first 10 episodes and 100 runs. For each $n$, we used the best step size among 0.1, 0.2, up to 1.0:

**Animation: 19-state walk: RMS error over first 10 episodes, best step size per n**
1. n = 1 is TD(0): 0.347. Information crawls back one state per visit.
2. Intermediate n does best: n = 4 reaches 0.267, about 23% lower error than one-step TD.
3. Large n behaves like Monte Carlo and gets worse: 0.326 at n = 16 and 0.449 at n = 64, where nearly every update uses the full noisy return.

The best $n$ depends on the task, and no single $n$ is right everywhere. The **lambda-return** avoids the choice. It averages *all* the n-step returns, and it gives the n-step return the weight $(1-\lambda)\lambda^{n-1}$. The weights sum to 1.

With $\lambda = 0.9$, the weights are 0.1, 0.09, 0.081, 0.073, and so on. The 1-step return counts most, and each longer return counts 10% less than the one before. When the episode ends, the full return gets all the weight that is left.

$$
G_t^{\lambda} = (1-\lambda) \sum_{n=1}^{\infty} \lambda^{n-1}\, G_{t:t+n}, \qquad \lambda = 0:\ G_t^{\lambda} = G_{t:t+1}\ (\text{TD}), \qquad \lambda = 1:\ G_t^{\lambda} = G_t\ (\text{MC})
$$

**Animation: Weight on the n-step return in the lambda-return**
1. lambda = 0.9: weights fall by a factor 0.9 per extra step. Half the total weight lies on n = 1 to 7.
2. lambda = 0.5: almost all weight on the first few steps, close to TD(0). Half the weight is on n = 1 alone.
3. lambda = 0.95, the value PPO uses in its advantage estimates: half the weight lies on n = 1 to 14, the rest on longer returns. Try the slider.

A lambda-return seems to need the whole future. But an equivalent backward form exists: **TD(lambda)**. TD(lambda) keeps a decaying memory of recently visited states, called an *eligibility trace*, and credits each TD error back to those states. Sutton and Barto cover TD(lambda) in full in chapter 12. This course does not need the details.

This course does need the idea itself. Lesson 15's **generalized advantage estimation** applies exactly this weighting to advantages. There, $\lambda$ is the setting that moves between low-variance one-step estimates and unbiased Monte Carlo estimates. In PPO, $\lambda = 0.95$ is the usual setting.

> **key:** n-step returns use n real rewards, then bootstrap. A small n gives low variance but more bias from the current estimates. A large n gives the reverse. The lambda-return averages all n with weights $(1-\lambda)\lambda^{n-1}$. So one parameter slides from TD ($\lambda = 0$) to Monte Carlo ($\lambda = 1$).

**Quiz:** Early in training, the value estimates on a task are still very inaccurate. Which target do those inaccuracies affect least?
A. The 1-step TD target
B. The 2-step return
C. They are equally affected
D. A large-n return or lambda close to 1

*Answer:* D. A large-n return or lambda close to 1. The bootstrapped part of an n-step return is discounted by $\gamma^n$ and lies further in the future. So a large $n$ (or $\lambda$ near 1) relies mostly on real rewards. The price is variance, because the sum contains more random rewards.

**Quiz:** With lambda = 0.9, what weight does the lambda-return put on the 3-step return?
A. 0.9
B. 0.081
C. 0.729
D. 0.1

*Answer:* B. 0.081. $(1-\lambda)\lambda^{n-1} = 0.1 \times 0.9^2 = 0.081$.

## Lesson 9: Function approximation, and why bootstrapping can diverge

Every method so far kept one number per state (or per state-action pair) in a table. CartPole is the pole-balancing task that this course uses later. Its state is four real numbers: cart position, cart velocity, pole angle and pole angular velocity. There are infinitely many states, and the agent will almost never see the exact same state twice.

An Atari screen is 210 x 160 pixels. A table cannot learn anything about a state it has never visited.

The fix is **function approximation**. We represent the value function as $\hat v(s, \mathbf{w})$, a function with a weight vector $\mathbf{w}$. Examples are a linear model of features or a neural network. An update to $\mathbf{w}$ after a visit to one state also changes the estimates for similar states. This **generalization** is the whole point. Generalization is also the source of new trouble.

How do we train $\hat v$? If we knew the true values, we would do regression: minimize the squared error by gradient descent, as in the Neural networks and backpropagation course. In RL, the target is a sampled return (Monte Carlo) or a bootstrapped TD target $R_{t+1} + \gamma \hat v(S_{t+1}, \mathbf{w})$. With the TD target, the update treats the target as a fixed number. The update differentiates only the prediction:

$$
\mathbf{w} \leftarrow \mathbf{w} + \alpha\,\big[R_{t+1} + \gamma\,\hat v(S_{t+1},\mathbf{w}) - \hat v(S_t,\mathbf{w})\big]\,\nabla_{\mathbf{w}}\, \hat v(S_t,\mathbf{w})
$$
*Semi-gradient TD(0). The name semi-gradient comes from one shortcut: the target also depends on w, but the update ignores that dependence.*

TD is fast and simple because it ignores how the target depends on $\mathbf{w}$. But as a result, the update is not the gradient of any fixed loss. Usually the update works. Sometimes it does not. The smallest example, from Sutton and Barto section 11.2, shows why.

Two states share one weight $w$. The first state has the estimate $w$, and the second has $2w$ (their features are 1 and 2). The transition from the first state to the second has reward 0. Start with $w = 10$, and take $\gamma = 0.99$ and $\alpha = 0.1$.

The TD error is $0 + 0.99 \times 20 - 10 = 9.8$, so $w$ rises to 10.98. But the higher $w$ also raises the estimate of the second state to 21.96. So the next TD error on the same transition is bigger, not smaller.

$$
\delta = 0 + \gamma (2w) - w = (2\gamma - 1)\,w, \qquad w \leftarrow w + \alpha\,\delta \cdot 1 = \big(1 + \alpha(2\gamma - 1)\big)\, w
$$
*Each update multiplies w by 1 + alpha (2 gamma - 1). This factor exceeds 1 whenever gamma > 0.5. The step size changes how fast w blows up, not whether w blows up.*

**Animation: w-to-2w: off-policy updates diverge, on-policy updates converge**
1. Updating only the first transition (off-policy: the data never shows what happens after the second state): w grows by a factor 1.098 per update, from 10 to 165 after 30 updates (and 1,072 after 50).
2. On-policy, the agent also experiences the second state's own transition (to an end with reward 0), which pulls 2w down. Per episode w is multiplied by 0.659 and goes to 0, the correct value.
3. Lower gamma to 0.5 or below and even the off-policy updates stop growing: the bootstrapped target 2 gamma w is no longer larger than w. Try the sliders.

Why does the on-policy case survive? Each time the agent moves from the $w$ state to the $2w$ state, the agent must then also leave the $2w$ state. That second transition corrects the overestimate. Off-policy, the data can keep showing the first transition and never show the second, because the behavior policy goes elsewhere. The first transition promises future value, but no update ever checks that promise.

Sutton and Barto give a name to the three ingredients that together risk this kind of divergence: the **deadly triad**.

1. **Function approximation**: generalization across states with shared weights.
2. **Bootstrapping**: targets built from current estimates (DP and TD).
3. **Off-policy training**: learning from a distribution of transitions that differs from the one the target policy would produce.

With linear features, any two of the three are safe (neural networks carry no such guarantee). All three together can diverge. Q-learning with a neural network has all three. That is why the DQN method of the next lesson needed extra machinery to work.

> **warn:** Misconception: divergence comes from noise or from not knowing the environment. The w-to-2w updates above use exact expected values with no sampling at all, and they still diverge. Sutton and Barto note that the same instability appears in dynamic programming with function approximation.

> **key:** Function approximation lets values generalize to unseen states. Add bootstrapping and off-policy data (the deadly triad), and semi-gradient updates can diverge. With linear features, on-policy data or full Monte Carlo targets remove the risk. DQN reduces the risk with a replay buffer and a frozen target network.

**Quiz:** In the w-to-2w example with gamma = 0.99, which change stops w from diverging?
A. Training on-policy, so the transition out of the 2w state is also experienced and updated
B. Halving the step size alpha
C. Initializing w at 1 instead of 10
D. Using a larger neural network

*Answer:* A. Training on-policy, so the transition out of the 2w state is also experienced and updated. The growth factor $1 + \alpha(2\gamma - 1)$ is above 1 for any $\alpha > 0$ when $\gamma > 0.5$. So a smaller step only slows the blow-up, and any nonzero starting $w$ grows. On-policy data adds the corrective update from the $2w$ state. Here, that update gives a factor of 0.659 per episode.

**Quiz:** Which combination is the 'deadly triad'?
A. Exploration, discounting and large action spaces
B. Monte Carlo returns, tabular values and on-policy training
C. Function approximation, bootstrapping and off-policy training
D. Replay buffers, target networks and Huber loss

*Answer:* C. Function approximation, bootstrapping and off-policy training. Divergence risk appears when all three ingredients are present. Tabular methods, Monte Carlo targets or on-policy training each remove one ingredient. Replay buffers and target networks are the ways DQN reduces the risk, not causes of it.

## Lesson 10: DQN: Q-learning with a neural network, replay and a target network

Q-learning on CartPole needs $Q(s, a)$ for continuous states. So we replace the table with a neural network. The input is the 4 state numbers. The output is one Q value per action (2 here, up to 18 for Atari). We train the network by regression toward the Q-learning target.

A naive version has every ingredient of the deadly triad: function approximation, bootstrapping and off-policy data. It also has two more problems:

- Consecutive transitions are highly correlated, unlike the shuffled minibatches that supervised learning depends on.
- The target moves every time we update the network.

**DQN** (deep Q-network) made this approach work with two additions. The sources are Mnih et al., *Playing Atari with Deep Reinforcement Learning* (2013), and the 2015 Nature paper *Human-level control through deep reinforcement learning*. The 2013 paper added experience replay, and the 2015 Nature paper added a target network.

$$
\mathcal{L}(\theta) = \mathbb{E}_{(s,a,r,s') \sim \mathcal{D}}\Big[\big(\underbrace{r + \gamma \max_{a'} Q(s', a'; \theta^-)}_{\text{target } y} - Q(s, a; \theta)\big)^2\Big]
$$
*D is the replay buffer. The target network has the weights theta-minus: a frozen copy of theta that we refresh periodically. If s' is terminal, the target is only r.*

1. **Experience replay** (Lin, 1992). Store every transition $(s, a, r, s')$ in a large buffer, and train on random minibatches from the buffer. Random sampling breaks the correlation between consecutive steps. The agent also reuses each transition many times. Replay is only valid because Q-learning is off-policy: its target does not care which policy produced the transition.
2. **A target network.** The network that we train is the online network. Compute targets with a copy of the online network whose weights $\theta^-$ stay frozen. Refresh the copy only every $\tau$ steps. Between refreshes, the regression target holds still. The frozen copy reduces the feedback loop from the w-to-2w example, where a rise in one estimate raised its own target.

**Animation: The DQN training loop**
1. Act: the online network picks the greedy action, or a random one with probability epsilon. The transition goes into the replay buffer.
2. Learn: sample a random minibatch of old transitions from the buffer, not the latest consecutive steps.
3. The frozen target network supplies max Q(s', a'); the online network supplies Q(s, a). Gradient descent updates only the online network.
4. Every tau steps (10,000 in the Atari setup; 500 in our CartPole runs) copy the online weights into the target network.

**The Atari setup.** The 2013 paper trained one architecture with one set of hyperparameters on 7 Atari 2600 games, from raw pixels. The main choices were:

- Input: frames in grayscale, down-sampled and cropped to 84 x 84, with the last 4 frames stacked so the state shows motion.
- Exploration: epsilon-greedy, with $\varepsilon$ annealed (lowered step by step) from 1 to 0.1 over the first million frames.
- Replay memory: the most recent million frames.
- Rewards: all positive rewards clipped to +1 and negative ones to $-1$, so one learning rate fits every game.

The method beat previous RL methods on 6 of the 7 games, and beat an expert human on 3.

The 2015 version used this setup, as the Double DQN paper summarizes it:

- 3 convolutional layers and a 512-unit hidden layer
- RMSProp with step size 0.00025
- $\gamma = 0.99$
- minibatches of 32 every 4 steps
- a target network refreshed every $\tau = 10{,}000$ steps
- 50 million steps (200 million frames) per game, across 49 games

```
# one DQN training step, every environment step after 1,000 warm-up steps
b = rng.integers(0, min(n, BUF), 64)              # uniform sample from replay
net = Q_target if use_target else Q               # who computes the target?
y = R[b] + gamma * (1 - TERM[b]) * net.forward(S2[b]).max(1)
q = Q.forward(S[b])                               # Q(s, .) for all actions
err = q[np.arange(64), A[b]] - y                  # only the taken action
grad = np.zeros_like(q)
grad[np.arange(64), A[b]] = np.clip(err, -1, 1) / 64   # Huber loss: its gradient is the error clipped to [-1, 1]
Q.adam(Q.backward(grad), 5e-4, clip=10)
if use_target and t % 500 == 0:
    Q_target.copy_from(Q)                         # refresh the frozen copy
```
*The learning step of our NumPy DQN for CartPole. Settings: buffer 50,000, minibatch 64, Adam (an adaptive optimizer) at 5e-4, a 64-64 tanh network, epsilon from 1 to 0.05 over 10,000 steps. TERM marks only real terminations (pole fell or cart left the track), not the 500-step time limit.*

**Predict:** We trained this DQN for 100,000 steps, 5 seeds, with and without the target network. Every step gives +1 and $\gamma = 0.99$, so no state can be worth more than $1/(1 - 0.99) = 100$. What Q value do you expect at the upright, centered start state in each case?

*Answer:* With the target network, Q at the start state ended between 87.0 and 88.1 in all 5 seeds. That is below the ceiling of 100, as it should be.

**Without the target network, every seed ended above the ceiling**: 101.8 to 109.6. During training, the estimates peaked at 118 to 146. The target moved with every update, so bootstrapping from that target let overestimates feed their own growth. This is the deadly-triad loop in action. The next lesson shows a second source of upward bias that even the target network does not remove.

**Animation: CartPole DQN: mean return over the last 20 training episodes**
1. With a target network (refreshed every 500 steps): mean 371 over 5 seeds, and 3 of 5 seeds reached a 20-episode average of 475 at some point.
2. Without a target network: mean 208, only 1 of 5 seeds ever reached 475, and seed 0 ended at 19. Returns oscillate in both settings, but the moving target makes it much worse.

> **warn:** Misconception: the replay buffer is only a way to save compute. Its main job is statistical. The buffer turns a stream of highly correlated consecutive transitions into roughly independent minibatches. It also lets the agent learn from each transition many times. And it means DQN learns from data that old policies generated, which only works because Q-learning is off-policy.

> **key:** DQN = Q-learning + a neural network + experience replay + a periodically copied target network. DQN also uses practical choices like reward clipping and frame stacking. Replay decorrelates and reuses data. The frozen target stops the regression target from chasing itself.

**Quiz:** Why can DQN train on transitions collected by a much older, more random version of its policy?
A. Because the replay buffer re-weights them by importance ratios
B. Because its Q-learning target uses the max over next actions with the current network, so it does not depend on which policy chose the stored action
C. Because the buffer deletes old transitions before it samples them
D. Because epsilon-greedy makes all policies identical

*Answer:* B. Because its Q-learning target uses the max over next actions with the current network, so it does not depend on which policy chose the stored action. The target $r + \gamma \max_{a'} Q(s', a'; \theta^-)$ only needs the stored $(s, a, r, s')$. The policy that produced the action does not appear in the target. An on-policy method like SARSA or REINFORCE would need corrections (or fresh data) instead.

**Quiz:** A DQN implementation copies the online weights into the target network after every single gradient step. What has it effectively done?
A. Nothing; this is the standard setting
B. Turned DQN into SARSA
C. Disabled the replay buffer
D. Removed the target network, so targets move with every update, which our runs showed inflates Q values and destabilizes learning

*Answer:* D. Removed the target network, so targets move with every update, which our runs showed inflates Q values and destabilizes learning. With $\tau = 1$, the target network equals the online network at every step. That is DQN without a target network. Our CartPole runs without a target network ended with start-state values of 102 to 110, above the maximum possible 100. They also had much lower final returns.

## Lesson 11: Maximization bias and Double DQN

A state has 4 actions. All of them are truly worth exactly 0. Our estimates have no bias, but they are noisy: 0.3, $-0.5$, 1.1 and $-0.2$. The Q-learning target uses the max, so it reports 1.1 for this state.

Each estimate alone is as likely to be too high as too low. But the max picks whichever error happened to be most positive. Over many such states, the max is systematically too high. We call this upward error **maximization bias**. Q-learning puts a max into every target.

How big is the bias? Take $m$ actions that all have true value 0. Give each estimate independent standard normal noise (standard deviation 1). Then the expected max is 0.56 for 2 actions, 1.03 for 4, 1.54 for 10 and 1.82 for 18. In the DQN paper, 18 actions is the most that any game had.

Thrun and Schwartz (1993) first analysed this upward bias in Q-learning. Van Hasselt, Guez and Silver (2015) proved a lower bound for the bias. Their bound covers estimates that are correct on average, with any kind of error. When all actions are truly worth the same, such estimates still push the max above the true value. The bias then spreads: every state's target includes the inflated max of the next state.

**Animation: Expected max of m unbiased noisy estimates (true value 0, noise sd 1)**
1. Taking the max of noisy estimates: the more actions, the larger the upward bias, from 0.56 with 2 actions to 1.82 with 18.
2. The double estimator: pick the argmax with one set of estimates, read its value from an independent second set. Simulated over 200,000 states, its average is 0.00 for every m: the bias is gone.

The fix is to **separate the choice of the action from its evaluation**. Let one set of estimates pick the action. Let an independent set give its value. Nothing picked the second set's error at that action for being high, so on average that error is zero.

In the example, take a second independent set of estimates: $-0.4$, 0.6, $-0.1$ and 0.2. The first set chose the third action (the 1.1). The second set evaluates that action at $-0.1$. The value is still noisy, but it has no upward bias.

This method is **Double Q-learning** (van Hasselt, 2010). It keeps two tables. Each experience goes at random to update one table, and the other table does the evaluation.

DQN already has a second network. **Double DQN** (van Hasselt, Guez and Silver, 2015) uses the online network to choose the next action. The target network then evaluates that action. The change to the target is one line:

$$
y^{DQN} = r + \gamma \max_{a'} Q(s', a'; \theta^-) \qquad\qquad y^{Double} = r + \gamma\, Q\big(s', \arg\max_{a'} Q(s', a'; \theta);\ \theta^-\big)
$$
*The two networks are not fully independent, because the target network is an older copy of the online network. But they are different enough to remove much of the bias.*

The Double DQN paper tested this idea on Atari. The authors compared the value estimates against the real discounted returns of the learned policies. DQN overestimated in all 49 games tested, in varying amounts. In some games, the overestimates coincided with unstable, falling scores. With the same hyperparameters, Double DQN's estimates were much closer.

Double DQN's median human-normalized score rose from 93.5% to 114.7%. Its mean rose from 241.1% to 330.3%. On this scale, 0% is a random policy and 100% is a human tester. The scores cover 49 games, and each evaluation episode starts with up to 30 no-op actions (actions that do nothing).

We also tested the Double DQN target on our small CartPole runs (5 seeds, 100,000 steps). It reached a 20-episode average of 475 in 4 of 5 seeds. Standard DQN reached that average in 3 of 5 seeds. The Double DQN start-state values ended slightly lower: 86.5 to 87.2, versus 87.0 to 88.1.

With only two actions, the bias is small. Also, 5 seeds are too few to tell if the difference is real. The Atari results above, over 49 games, are the real evidence. Later DQN variants added prioritized replay, dueling networks, multi-step targets and distributional values. Rainbow (Hessel et al., 2018) combined them.

**Predict:** Why is maximization bias impossible in SARSA's target, or in a policy gradient method such as PPO?

*Answer:* SARSA bootstraps from $Q(S_{t+1}, A_{t+1})$, the value of the action that the policy sampled, not the max. So nothing selects an estimate for being high. PPO's critic learns $v_\pi$ by regression on returns or GAE targets (GAE comes in lesson 15). The critic never maximizes over actions. Both methods still have ordinary estimation error, but not this systematic upward push. The push is specific to targets that take a max (or argmax) over noisy estimates.

> **key:** The max over noisy estimates has an upward bias, and Q-learning's target takes that max at every step. Double Q-learning and Double DQN choose the next action with one estimator and evaluate it with another. The change removes most of the bias, and it costs one line of code.

**Quiz:** A state has 10 actions, all truly worth 5. A Q-network's estimates there have no bias and independent noise with standard deviation 1. Roughly what max Q will a standard DQN target see at that state?
A. About 5
B. About 15
C. About 6.5
D. About 3.5

*Answer:* C. About 6.5. The expected max of 10 independent standard normals is about 1.54. So the max estimate is about $5 + 1.54 \approx 6.5$. A Double-style target evaluates the chosen action with an independent estimate, so it would average about 5.

**Quiz:** In Double DQN, which network chooses the next action and which evaluates it?
A. The online network chooses, the target network evaluates
B. The target network chooses and evaluates
C. The target network chooses, the online network evaluates
D. A third network learns to evaluate

*Answer:* A. The online network chooses, the target network evaluates. $y = r + \gamma Q(s', \arg\max_{a'} Q(s', a'; \theta); \theta^-)$: the argmax uses the online weights $\theta$, and the value comes from the target weights $\theta^-$. Double DQN needs no extra network.

## Lesson 12: Learning the policy directly: the policy gradient theorem

Take a corridor with three cells and an exit on the right. Every step costs $-1$. In cells 1 and 3, "right" moves right and "left" moves left. In cell 2, the actions work in **reverse**: "right" moves left and "left" moves right.

The problem: the agent cannot tell the cells apart, because all three look identical to it. So whatever it does, it does the same in all of them. This corridor is Example 13.1 in Sutton and Barto.

A value-based agent with epsilon-greedy actions ($\varepsilon = 0.1$) has only two choices: "right with probability 0.95" or "left with probability 0.95". The first has value $-44.2$ from the start, and the second has $-82.1$.

But a policy that goes right with probability $p = 2 - \sqrt{2} \approx 0.586$ does far better: $-11.66$. The best policy here is **stochastic** (it picks actions at random with fixed probabilities). Only a method that learns the probability itself can find it.

**Animation: Short corridor: start-state value versus probability of right**
1. The exact value from the start is 2(p - 2) / (p (1 - p)). Both epsilon-greedy policies sit far down the curve.
2. The maximum is at p = 2 - sqrt(2) = 0.586 with value -11.66, almost 4 times better than the best epsilon-greedy choice. A policy gradient method climbs this curve directly.

**Policy gradient methods** parameterize the policy itself as $\pi_\theta(a \mid s)$. They adjust $\theta$ by gradient ascent on the expected return $J(\theta)$. Sutton and Barto (chapter 13) give three reasons to do this:

1. The best policy may be stochastic, as above.
2. **Continuous actions** (a torque, a steering angle) are natural. The policy outputs the mean and standard deviation of a Gaussian and samples from it. Q-learning would need a max over infinitely many actions.
3. Probabilities change smoothly with $\theta$. Under epsilon-greedy, a tiny change in Q can flip the greedy action and change the policy abruptly.

For discrete actions, the usual parameterization is a softmax over preferences $h(s, a, \theta)$, for example the logits of a neural network: $\pi_\theta(a \mid s) = e^{h(s,a,\theta)} / \sum_b e^{h(s,b,\theta)}$.

The difficulty: $J(\theta)$ depends on $\theta$ in two ways. It depends on the actions that the policy chooses. It *also* depends on which states the agent visits, and that second effect runs through the unknown environment. The **policy gradient theorem** (Marbach and Tsitsiklis; Sutton, McAllester, Singh and Mansour, 2000) shows that the gradient does not involve the derivative of the state distribution at all:

$$
\nabla_\theta J(\theta) \propto \sum_s \mu(s) \sum_a q_\pi(s,a)\, \nabla_\theta \pi_\theta(a \mid s) = \mathbb{E}_\pi\big[\, q_\pi(S_t, A_t)\, \nabla_\theta \log \pi_\theta(A_t \mid S_t) \,\big]
$$
*mu(s) is how often the policy visits s. The second form uses grad pi = pi grad log pi, the log-derivative trick. The trick turns the sum into an expectation that we can sample.*

The log-derivative trick also appears elsewhere in the catalog:

- The lesson *Policy gradients: how a score becomes a gradient* in How LLMs are trained used it for one-step choices.
- The lesson *Reinforcement learning from zero* in ML for systems derived it for whole episodes.

For an episode, the probability of a trajectory is a product of policy terms and environment terms. The log of that product is a sum. The environment terms do not depend on $\theta$, so they vanish from the gradient. Now replace $q_\pi(S_t, A_t)$ by the sampled **return** $G_t$ from step $t$ on, which is an unbiased sample of $q_\pi(S_t, A_t)$. The result is a gradient that we can estimate from episodes alone:

$$
\nabla_\theta J(\theta) \approx \frac{1}{N} \sum_{i=1}^{N} \sum_{t} G_t^{(i)}\, \nabla_\theta \log \pi_\theta\big(A_t^{(i)} \mid S_t^{(i)}\big)
$$
*The REINFORCE estimator: for every step, take the return from that step times the gradient of the log-probability of the action taken. Average over N episodes. Sutton and Barto's discounted version also multiplies each term by gamma to the power t. Practical code drops that factor, as we do here.*

The term $\nabla_\theta \log \pi_\theta(a \mid s)$ has a name: the **eligibility vector**. It is the direction in parameter space that makes action $a$ more likely in state $s$. Two forms cover almost every case:

- Softmax with linear preferences $h = \theta^\top x(s,a)$: $\nabla \log \pi(a \mid s) = x(s,a) - \sum_b \pi(b \mid s)\, x(s,b)$. This vector is the chosen action's features minus the policy's average.
- Gaussian with mean $\mu(s) = \theta_\mu^\top x(s)$ and standard deviation $\sigma$: $\nabla_{\theta_\mu} \log \pi(a \mid s) = \frac{a - \mu(s)}{\sigma^2}\, x(s)$. Take $\mu = 0.5$, $\sigma = 0.2$ and sampled action $a = 0.8$. Then the factor is $0.3 / 0.04 = 7.5$. A positive return pulls the mean toward 0.8, and a negative return pushes the mean away.

**Predict:** Every reward in CartPole is +1, so every return $G_t$ is positive. With the estimator above, does every sampled action become *more* likely? If so, how can the policy ever learn which actions are bad?

*Answer:* Yes: with all-positive returns, the update pushes up each sampled action. But actions before long survival get a much bigger push (their $G_t$ is large) than actions shortly before the pole falls (small $G_t$). Probabilities sum to 1, so the big pushes win and the other actions shrink relative to them. The method works on average, but the estimate is very noisy. The next lesson subtracts a **baseline** from the return, and that fixes most of the noise.

> **key:** Policy gradient methods do gradient ascent on expected return. The policy gradient theorem says $\nabla J \propto \mathbb{E}[q_\pi(s,a) \nabla \log \pi_\theta(a \mid s)]$, with no derivative of the environment needed. Sampling returns gives an unbiased but noisy estimate.

**Quiz:** Why can policy gradient methods train on environments that are not differentiable, such as a physics simulator or a game?
A. They approximate the environment with a neural network first
B. They use finite differences on the reward
C. They require the reward function to be differentiable, but not the transitions
D. The gradient only needs grad log pi of the chosen actions, which depends on the policy alone; the environment's probabilities drop out

*Answer:* D. The gradient only needs grad log pi of the chosen actions, which depends on the policy alone; the environment's probabilities drop out. The log of a trajectory's probability is a sum of policy terms and environment terms. Only the policy terms depend on $\theta$. The environment only has to produce rewards. Neither its transitions nor its rewards need to be differentiable.

**Quiz:** A Gaussian policy has mean 1.0 and standard deviation 0.5. It samples action 0.6, and a return of -2 follows. In which direction does the REINFORCE update move the mean (feature x(s) = 1)?
A. Down, toward the sampled action
B. Up, toward larger actions, because the sampled action was below the mean and its return was negative
C. It does not move; only sigma changes
D. Up or down at random

*Answer:* B. Up, toward larger actions, because the sampled action was below the mean and its return was negative. The eligibility factor is $(a - \mu)/\sigma^2 = (0.6 - 1.0)/0.25 = -1.6$. Multiplied by the return $-2$ it gives $+3.2$, so the mean moves up, away from the action that led to a bad outcome.

## Lesson 13: REINFORCE with a baseline: balancing a pole

Time for a real control task. **CartPole** is the cart-pole problem of Barto, Sutton and Anderson (1983), as Gymnasium implements it. Gymnasium is the maintained fork of OpenAI Gym. A pole sits on a hinge on a cart, and the cart moves along a frictionless track. The state is four numbers: cart position, cart velocity, pole angle and pole angular velocity.

Each step lasts 0.02 simulated seconds. In each step, the agent pushes the cart left or right with a fixed force (magnitude 10 in the source code). The reward is +1 for every step. The episode ends when the pole tilts more than 12 degrees or the cart leaves the range $\pm 2.4$. CartPole-v1 also cuts off any episode that reaches 500 steps. Gymnasium counts an average return of 475 as solved.

All CartPole results in this course come from a NumPy re-implementation of Gymnasium's equations. Our code uses small neural networks and hand-written backprop, as in the prereq course's autograd lesson.

The algorithm is **REINFORCE** (Williams, 1992): the estimator from the previous lesson, used as-is.

1. Run complete episodes with the current policy.
2. Compute each step's return-to-go $G_t = \sum_{k \ge 0} \gamma^k R_{t+k+1}$ (here $\gamma = 0.99$).
3. Take a gradient step on $\sum_t G_t \log \pi_\theta(A_t \mid S_t)$.

The policy is a network with one hidden layer of 32 units and two outputs (logits for left and right). We call REINFORCE a **Monte Carlo** policy gradient method because it waits for whole episodes, like the Monte Carlo value methods earlier in the course.

A **baseline** $b(s)$ is a value that we subtract from the return. Subtracting a baseline keeps the estimate unbiased. The reason: the expected value of $\nabla \log \pi$ under the policy is zero, because $\sum_a \pi(a \mid s) \nabla \log \pi(a \mid s) = \sum_a \nabla \pi(a \mid s) = \nabla 1 = 0$. So if we subtract anything that does not depend on the action, nothing changes on average.

A good baseline, though, makes each sample much less noisy. The natural choice is a learned **state-value function** $\hat v(s)$, which we train by regression toward the observed returns. Then $G_t - \hat v(S_t)$ says whether the action was better or worse than expected from that state.

$$
\theta \leftarrow \theta + \alpha \sum_t \big(G_t - \hat v(S_t)\big)\, \nabla_\theta \log \pi_\theta(A_t \mid S_t)
$$

```
# one update from a batch of 10 complete episodes
S, A, G = np.array(S), np.array(A), np.array(G)   # states, actions, returns-to-go
if baseline:
    v = V.forward(S)[:, 0]                  # value net: predicted return from each state
    adv = G - v                             # better or worse than expected?
    V.forward(S)
    V.adam(V.backward(((v - G) / len(G))[:, None]), 1e-2)   # regress V toward G
else:
    adv = G
P = softmax(pi.forward(S))                  # action probabilities, shape (T, 2)
onehot = np.eye(2)[A]
d_logits = -(adv[:, None] * (onehot - P)) / 10   # grad of -sum_t adv_t log pi(a_t|s_t)
pi.adam(pi.backward(d_logits), 3e-3, clip=None)   # no gradient clipping for the policy
```
*The update step from the training script (NumPy). V and pi are two small MLPs with tanh hidden layers and Adam. V.backward and pi.backward return gradients for a given output gradient.*

How much does the baseline help? We froze a partly trained policy (mean episode length 149 steps) and its value network. Then we sampled 300 episodes. From each single episode, we computed the gradient estimate with and without the baseline.

Without the baseline, the total variance (summed over all weights) was $7.89 \times 10^5$. With the learned $\hat v$, it was $4.62 \times 10^5$, **41% lower**. The average direction barely moved: the cosine between the two mean gradients was 0.998. So the gradient is the same on average, with less noise per sample.

**Animation: Steps until the 20-episode average reaches 475 (5 seeds each)**
1. REINFORCE without a baseline: 193,000 to 260,000 steps across 5 seeds, mean 218,700.
2. With a learned value baseline: 144,000 to 217,000 steps, mean 186,100, about 15% fewer. The seed-to-seed spread is as large as the gain, a theme of the last lesson.

Both versions solve CartPole, but slowly: about 1,000 to 1,250 episodes, nearly 200,000 steps. The reason is that REINFORCE is **on-policy and Monte Carlo**:

- On-policy: each batch of episodes gives exactly one gradient step, and then we discard the batch. After the step, the data came from a different policy.
- Monte Carlo: each $G_t$ depends on how long the rest of the episode happens to last (up to 500 steps). So even with a baseline, $G_t$ is noisy.

The next three lessons attack both problems. Bootstrapped advantages cut the noise (actor-critic, GAE). PPO gives a safe way to take several steps on the same data.

> **warn:** Misconception: the baseline is part of the reward and changes what the agent optimizes. It does not. Any baseline that depends only on the state leaves the expected gradient unchanged. A baseline that depends on the action at that step (or on the episode's own outcome) would bias the gradient.

> **key:** REINFORCE: sample episodes, weight $\nabla \log \pi$ of each action by its return-to-go, step once, discard the data. A learned state-value baseline cuts the variance (41% in our measurement) without changing the expected gradient.

**Quiz:** A teammate proposes using each episode's own average return as the baseline for that episode's steps. What is wrong with that?
A. It depends on the actions in that episode, so it correlates with the sampled actions and biases the gradient
B. Nothing, it is the standard choice
C. It makes the variance infinite
D. It only works with gamma = 1

*Answer:* A. It depends on the actions in that episode, so it correlates with the sampled actions and biases the gradient. A baseline must not depend on the action that it scores. Every action in an episode influences that episode's own average return, including the action that gets the weight. In our frozen-policy measurement, that choice shifted the mean gradient's direction (cosine 0.923 to the unbiased mean). The learned $\hat v(s)$ kept the cosine at 0.998.

**Quiz:** REINFORCE needed about 1,100 CartPole episodes. Which change attacks the main cause of its sample inefficiency?
A. A larger policy network
B. A smaller discount factor gamma = 0.5
C. Reusing each batch for several gradient steps while keeping the new policy close to the one that collected it
D. Removing the value network

*Answer:* C. Reusing each batch for several gradient steps while keeping the new policy close to the one that collected it. REINFORCE uses each batch once. Several steps on the same data need two things. The first is a correction because the policy has changed (importance ratios). The second is a limit on how far the policy changes. PPO adds exactly these two things. A much smaller gamma would cut variance, but it would also change the objective and make the agent short-sighted.

## Lesson 14: Actor-critic: judging each action by the TD error

Picture CartPole halfway through an episode. The value network predicts 40 more steps of survival from here: $\hat v(s) = 40$. The agent pushes right, collects reward 1, and lands in a state that the network rates at 42. The episode is not over, but we can already say that the push looked good: $1 + 0.99 \times 42 - 40 = 2.58$ more than expected.

Suppose instead that the push led to a state rated 3 (the pole about to fall). Then the same arithmetic gives $1 + 0.99 \times 3 - 40 = -36.03$: clearly a bad push.

That number is the TD error from the temporal-difference lesson. Here we use the TD error to score actions instead of to update values.

The ideal quantity for a policy gradient is the **advantage**: how much better action $a$ is than the policy's average in state $s$.

$$
A_\pi(s,a) = q_\pi(s,a) - v_\pi(s), \qquad \mathbb{E}\big[\,\delta_t \mid S_t = s, A_t = a\,\big] = \mathbb{E}\big[R_{t+1} + \gamma v_\pi(S_{t+1}) \mid s, a\big] - v_\pi(s) = A_\pi(s,a)
$$
*With the true value function, the one-step TD error is an unbiased sample of the advantage. With an approximate value function, the TD error has a bias, and the size of the bias depends on how wrong the value estimate is.*

REINFORCE with a baseline uses $G_t - \hat v(S_t)$. That estimate needs the whole episode and adds together up to hundreds of random rewards. **Actor-critic** methods use $\delta_t = R_{t+1} + \gamma \hat v(S_{t+1}) - \hat v(S_t)$ instead: one real reward plus the critic's estimate of everything after it.

The **actor** is the policy $\pi_\theta$, which chooses actions. The **critic** is the value function $\hat v_{\mathbf{w}}$, which judges the actions. Sutton and Barto count actor-critic among the earliest RL methods studied. Their list includes the 1983 cart-pole paper by Barto, Sutton and Anderson.

$$
\delta_t = R_{t+1} + \gamma \hat v_{\mathbf{w}}(S_{t+1}) - \hat v_{\mathbf{w}}(S_t), \qquad \mathbf{w} \leftarrow \mathbf{w} + \alpha_w\, \delta_t\, \nabla_{\mathbf{w}} \hat v_{\mathbf{w}}(S_t), \qquad \theta \leftarrow \theta + \alpha_\theta\, \delta_t\, \nabla_\theta \log \pi_\theta(A_t \mid S_t)
$$
*One-step actor-critic (Sutton and Barto, section 13.5). The same TD error trains the critic (semi-gradient TD(0)) and scores the actor's action. If the next state is terminal, its value is 0.*

**Animation: One step of actor-critic**
1. The actor samples an action from the policy in the current state.
2. The environment returns a reward and the next state.
3. The critic supplies v(s) and v(s'); together with the reward they give the TD error delta, the action's estimated advantage.
4. The same delta updates both: the critic moves v(s) toward the TD target, and the actor makes the action more likely if delta > 0, less likely if delta < 0. No need to wait for the episode to end.

The trade-off is the one from the TD lesson, now for advantages. The one-step TD error has **low variance** (one random reward). But it has a **bias** whenever the critic is wrong. Early in training, the critic is very wrong.

The Monte Carlo advantage $G_t - \hat v(S_t)$ has no bias but high variance. In between are **n-step** advantages: $n$ real rewards, then the critic.

A3C, the asynchronous advantage actor-critic of Mnih et al. (2016), did three things:

- It used up to 5 real rewards per update ($t_{max} = 5$).
- It ran many actors in parallel on 16 CPU cores.
- It added an **entropy bonus** (weight 0.01 in their Atari runs). The bonus rewards the policy for staying random enough to keep exploring.

A3C's synchronous variant waits for all actors and updates once. People usually call this variant **A2C**.

The next lesson gives a single knob that slides smoothly between the one-step and Monte Carlo extremes.

> **key:** Actor-critic is policy gradient with the advantage estimated by a learned critic. The TD error $\delta_t$ is a one-step advantage estimate: low variance, with a bias from critic error. More real rewards before bootstrapping mean less bias and more variance.

**Quiz:** In actor-critic, the critic overestimates every state's value by exactly the same constant c. What happens to the one-step TD error used to score actions?
A. Nothing at all
B. Every TD error shifts by (gamma - 1) times c, a small constant bias when gamma is close to 1
C. The TD error becomes c times larger
D. The actor stops learning

*Answer:* B. Every TD error shifts by (gamma - 1) times c, a small constant bias when gamma is close to 1. $\delta = r + \gamma(\hat v(s') + c) - (\hat v(s) + c) = \delta_{true} + (\gamma - 1)c$ for non-terminal next states. With $\gamma = 0.99$, that shift is $-0.01c$. At a terminal next state, the value is 0 with no offset, so there the error shifts by $-c$. Errors that vary from state to state cause the real trouble.

**Quiz:** Why does one-step actor-critic have lower variance than REINFORCE with a baseline?
A. It uses a larger learning rate
B. It uses deterministic policies
C. It discards half of the episodes
D. Its advantage estimate contains one random reward plus a learned estimate, instead of the sum of all remaining random rewards

*Answer:* D. Its advantage estimate contains one random reward plus a learned estimate, instead of the sum of all remaining random rewards. Each random reward and transition adds noise to a Monte Carlo return. The TD error replaces everything after the first step with the critic's estimate, which does not fluctuate from episode to episode. The cost is bias whenever the critic is wrong.

## Lesson 15: Generalized advantage estimation: one knob between TD and Monte Carlo

Take a 4-step episode that ends after the last step. Each step gives reward 1, and $\gamma = 0.9$. The critic predicts values 2.5, 2.0, 1.6 and 0.8 for the four states. The one-step TD errors are $\delta_0 = 1 + 0.9 \times 2.0 - 2.5 = 0.3$, then 0.44, 0.12 and $\delta_3 = 1 + 0 - 0.8 = 0.2$. The Monte Carlo returns are 3.439, 2.71, 1.9 and 1. So the Monte Carlo advantages $G_t - \hat v(S_t)$ are 0.939, 0.71, 0.3 and 0.2.

At step 0, the two estimates disagree a lot: 0.3 versus 0.939. Which estimate should the actor use? **Generalized advantage estimation** (GAE; Schulman, Moritz, Levine, Jordan and Abbeel, 2015) gives the answer: a weighted mix, controlled by one number $\lambda$.

$$
\hat A_t^{GAE(\gamma,\lambda)} = \sum_{l=0}^{\infty} (\gamma\lambda)^l\, \delta_{t+l} = \delta_t + \gamma\lambda\, \hat A_{t+1}
$$
*A discounted sum of future TD errors, decaying by gamma times lambda per step. The recursion on the right computes all advantages in one backward pass.*

Two special cases make the knob clear:

- $\lambda = 0$: $\hat A_t = \delta_t$, the one-step actor-critic estimate. Low variance, but with a bias whenever $\hat v$ is wrong.
- $\lambda = 1$: the sum of TD errors telescopes. Each $\gamma \hat v(S_{t+1})$ cancels against the next $-\hat v$. What remains is $\sum_l \gamma^l R_{t+l+1} - \hat v(S_t) = G_t - \hat v(S_t)$, the Monte Carlo advantage. No bias from the critic, high variance.

GAE uses the same idea as the $\lambda$-return from the n-step lesson, applied to advantages. GAE with parameter $\lambda$ equals the $\lambda$-return minus $\hat v(S_t)$. The GAE paper summarizes the trade-off: $\lambda = 1$ is unbiased "regardless of the accuracy of V" but has high variance. $\lambda = 0$ has much lower variance but has a bias unless $V$ is exact.

**Animation: GAE on the 4-step example (gamma = 0.9)**
1. Rewards, critic values, and the one-step TD errors delta. Step 3 is the last, so its next value is 0.
2. lambda = 0: the advantage is just delta. Step 0 gets 0.3, judged almost entirely by the critic's guesses.
3. lambda = 0.95, the usual PPO setting: computed backwards, A3 = 0.2, A2 = 0.12 + 0.855 x 0.2 = 0.291, then 0.689 and 0.889. Later surprises flow back to earlier steps.
4. lambda = 1: 0.939, 0.71, 0.3, 0.2, exactly the Monte Carlo advantages G minus v. The critic's errors no longer matter, but every random reward ahead adds noise.

```
import numpy as np

def gae(rewards, values, next_values, done, gamma, lam):
    """Advantages for one trajectory segment, computed backwards."""
    adv, running = np.zeros(len(rewards)), 0.0
    for t in reversed(range(len(rewards))):
        delta = rewards[t] + gamma * next_values[t] - values[t]
        running = delta + gamma * lam * (1 - done[t]) * running
        adv[t] = running
    return adv

r = np.array([1.0, 1.0, 1.0, 1.0])
v = np.array([2.5, 2.0, 1.6, 0.8])          # critic's predictions
v_next = np.array([2.0, 1.6, 0.8, 0.0])     # last step ends the episode
done = np.array([0, 0, 0, 1])
for lam in [0.0, 0.95, 1.0]:
    print(lam, gae(r, v, v_next, done, gamma=0.9, lam=lam).round(3))
```
*GAE in a few lines, run on the example. Output: 0.0 [0.3 0.44 0.12 0.2], 0.95 [0.889 0.689 0.291 0.2], 1.0 [0.939 0.71 0.3 0.2]. The done flag stops advantages from flowing across episode boundaries.*

**What the paper found.** The authors tested GAE on cart-pole and simulated locomotion tasks. The best results came at intermediate values. On cart-pole, the best $\gamma$ was between 0.96 and 0.99, and the best $\lambda$ was between 0.92 and 0.99. Overall, the authors found that $\lambda$ between 0.9 and 0.99 usually works best.

The authors note that the best $\lambda$ is usually lower than the best $\gamma$. The likely reason: $\lambda$ adds bias only through critic error, which is small when the critic is reasonably accurate. But $\gamma < 1$ changes the objective itself. In practice, $\gamma = 0.99$ and $\lambda = 0.95$ became the default. The PPO paper used exactly those values in all three of its benchmark settings.

We checked the two extremes on CartPole with the PPO setup of the next lessons, 5 seeds each.

**Animation: PPO on CartPole: steps to a 475 average, by GAE lambda**
1. lambda = 0.95: all 5 seeds solve it, mean 27,200 steps.
2. lambda = 1 (Monte Carlo advantages): all 5 solve it, but slower, mean 31,700 steps. More variance per advantage.
3. lambda = 0 (one-step TD errors): no seed reaches 475 within 100,000 steps; their last-20-episode averages were 117 to 138. The critic is too wrong early on, and pure bootstrapping trusts it completely. Bar shown at the 100,000-step budget.

**Predict:** In RLHF for language models, the reward comes only at the final token. The critic is a large network that starts from the reward model's weights. The How LLMs are trained course used $\gamma = 1$, $\lambda = 0.95$. What would $\lambda = 0$ mean there?

*Answer:* Each token's advantage would be only $r_t + \hat v(s_{t+1}) - \hat v(s_t)$. That value is the change in the critic's opinion that the token caused (plus the small per-token KL penalty). The final score would affect only the last token directly. Every earlier token would get its score from how the critic's predictions moved. With an imperfect critic, that score has a large bias. This bias is one reason why DeepSeekMath argued that per-token critics are hard to train for LLMs, and why GRPO drops the critic altogether, as the GRPO and RLVR course explains.

> **key:** GAE: $\hat A_t = \sum_l (\gamma\lambda)^l \delta_{t+l}$. $\lambda = 0$ is the one-step TD advantage (low variance, critic bias); $\lambda = 1$ is the Monte Carlo advantage (no critic bias, high variance). $\gamma = 0.99$, $\lambda = 0.95$ is the common default.

**Quiz:** With lambda = 1, how does GAE depend on the critic's accuracy?
A. It does not use the critic at all
B. It has no bias only if the critic is exact
C. The critic only enters as the baseline v(S_t), so a wrong critic adds no bias, only affects variance
D. It doubles the critic's error

*Answer:* C. The critic only enters as the baseline v(S_t), so a wrong critic adds no bias, only affects variance. At $\lambda = 1$ the TD errors telescope to $G_t - \hat v(S_t)$. The critic appears only as a state-dependent baseline, which does not bias the policy gradient. At $\lambda < 1$, critic values of later states enter the estimate and their errors do bias it.

**Quiz:** A PPO run has a badly undertrained critic in its first iterations. Which lambda is most robust to this problem?
A. lambda close to 1, such as 0.95 to 1
B. lambda = 0
C. lambda = 0.5
D. lambda does not interact with critic quality

*Answer:* A. lambda close to 1, such as 0.95 to 1. The bias of GAE comes from critic error, and that error gets more weight as $\lambda$ falls. With $\lambda$ near 1, most of the signal comes from real rewards. Our CartPole runs show the extreme: $\lambda = 0$ never solved the task in 100,000 steps, while 0.95 and 1 always did.

## Lesson 16: From trust regions to PPO's clipped objective

Collecting experience is the expensive part of RL. REINFORCE threw each batch away after one gradient step, so why not take 10 steps on the same batch? After the first step, the data comes from an older policy, not the current one. **Importance sampling** fixes the mismatch: it reweights each sample by how much more or less likely the new policy makes it. For one action, the **probability ratio** is

$$
r_t(\theta) = \frac{\pi_\theta(A_t \mid S_t)}{\pi_{\theta_{old}}(A_t \mid S_t)}, \qquad L^{CPI}(\theta) = \hat{\mathbb{E}}_t\big[\, r_t(\theta)\, \hat A_t \,\big]
$$
*theta_old is the policy that collected the batch. It stays frozen during the update. At theta = theta_old every ratio is 1, and the gradient of L^CPI equals the ordinary policy gradient.*

This **surrogate objective** estimates how the new policy would do. CPI stands for conservative policy iteration (Kakade and Langford, 2002). The estimate holds only while the new policy stays close to the old one. The reason is that we computed the advantages $\hat A_t$ for the old policy, and the old policy visited the states.

If you maximize $L^{CPI}$ freely, the optimizer happily drives ratios to 10 or 0.01 wherever advantages are positive or negative. Those ratios are far beyond where the estimate means anything. The PPO paper reports that repeated steps on the plain policy gradient objective "often leads to destructively large policy updates".

**TRPO** (trust region policy optimization; Schulman et al., 2015) maximizes $L^{CPI}$ under a hard limit. The limit is on the average KL divergence between the old and new policies: $\hat{\mathbb{E}}_t[\mathrm{KL}(\pi_{\theta_{old}}(\cdot \mid s_t) \,\|\, \pi_\theta(\cdot \mid s_t))] \le \delta$. KL divergence, from the probability course, measures how different two distributions are. TRPO finds an approximate solution to the constrained problem with conjugate gradient and a line search. The approach is effective but complicated, and awkward with architectures that share parameters between the policy and value function.

**PPO** (proximal policy optimization; Schulman, Wolski, Dhariwal, Radford and Klimov, 2017) gets a similar effect with a plain first-order optimizer. PPO changes the objective:

$$
L^{CLIP}(\theta) = \hat{\mathbb{E}}_t\Big[\min\big(r_t(\theta)\,\hat A_t,\ \operatorname{clip}(r_t(\theta), 1-\epsilon, 1+\epsilon)\,\hat A_t\big)\Big], \qquad \epsilon = 0.2
$$
*The clip removes any incentive to push the ratio outside [1 - epsilon, 1 + epsilon]. The min keeps the objective a pessimistic (lower) bound on the unclipped surrogate.*

Work through the objective one sample at a time, with $\epsilon = 0.2$.

**Positive advantage, $\hat A = 2$.** The action was better than expected, so we want it more likely. At $r = 1.1$ both terms are 2.2, and the gradient pushes $r$ up. At $r = 1.3$ the unclipped term is 2.6, but the clipped term is $1.2 \times 2 = 2.4$. The min picks 2.4, which no longer depends on $\theta$, so this sample contributes **zero gradient**. The action is already 30% more likely, past the 20% that the clip allows, so this sample adds nothing more.

**Negative advantage, $\hat A = -1$.** We want the action less likely. At $r = 0.7$ the unclipped term is $-0.7$, and the clipped term is $0.8 \times (-1) = -0.8$. The min is $-0.8$, a constant, so the gradient is zero. The action is already 30% less likely, past the 20% that the clip lets this batch claim.

Now take $r = 1.3$, where an update accidentally made the bad action *more* likely. Here the unclipped $-1.3$ is the min, and the gradient still pushes the ratio back down. Clipping only ignores changes that would make the objective look better. Clipping never ignores changes that make the objective worse.

**Animation: One sample's clipped objective versus the probability ratio r**
1. Positive advantage (A = 2). The objective rises with r until 1 + epsilon = 1.2, then goes flat: no reward for making the action more than 20% more likely in this update.
2. Negative advantage (A = -1). Flat below 1 - epsilon = 0.8, so no incentive to shrink the action further; above 1 it still slopes down, so mistakes in the wrong direction are corrected.
3. A larger epsilon (0.4) widens the trust region: bigger steps per batch, less protection. The PPO paper found 0.2 best of 0.1, 0.2 and 0.3.

The PPO paper compared objectives on 7 locomotion tasks in the MuJoCo physics simulator. Each task ran for one million steps, with 3 seeds. The paper scored each run so that a random policy is 0 and the best result is 1. Repeated updates with no clipping or penalty scored $-0.39$ on average, which is worse than random. The cause was one task (HalfCheetah) that collapsed. Clipping with $\epsilon = 0.2$ scored 0.82, the best of all variants, including KL penalties with fixed or adaptive coefficients.

**Animation: PPO paper, Table 1: average normalized score (7 tasks x 3 seeds)**
1. Multiple epochs on the unclipped surrogate are worse than a random policy on average. Every form of limiting the step helps.

We saw the same result on CartPole. We ran 10 epochs of minibatch updates per batch, with and without the clip, 5 seeds each. We measured the KL divergence between the policy before and after each update. We approximated the KL by the mean of $\log \pi_{old} - \log \pi_{new}$ over the batch. With clipping at learning rate $3 \times 10^{-4}$, the KL averaged **0.0049**. Without clipping it averaged **0.97**, about 200 times larger.

The unclipped policies still learned at first: all 5 reached a 475 average. But most of them then degraded. After 100,000 steps, their last-20-episode averages were 177, 478, 500, 448 and 282. At learning rate $10^{-3}$, unclipped runs ended at 9, 187, 288, 9 and 471, with KL averaging 2.4 per update. Clipped runs at the same rate all held 500 (KL 0.0063).

> **warn:** Misconception: the clip bounds the ratio. The clip does not bound the ratio. It removes the gradient that would push the ratio further. Several epochs of minibatch updates can still move some ratios outside $[0.8, 1.2]$ through shared weights. So implementations track the fraction of clipped samples and the approximate KL. Some implementations stop the epochs early if the KL exceeds a target.

> **key:** PPO reuses each batch for several epochs. It maximizes $\min(r\hat A, \operatorname{clip}(r, 1 \pm \epsilon)\hat A)$. Once a sample's ratio has moved $\epsilon$ in the helpful direction, the sample stops contributing gradient. PPO is a cheap first-order stand-in for TRPO's KL trust region.

**Quiz:** A sample has advantage -0.5, and its ratio has fallen to 0.7 during the update. Epsilon is 0.2. What does the sample contribute to the gradient?
A. A push to lower the ratio further
B. A push to raise the ratio back to 1
C. It is removed from the batch
D. Nothing: the clipped term -0.4 is the min and does not depend on theta

*Answer:* D. Nothing: the clipped term -0.4 is the min and does not depend on theta. Unclipped: $0.7 \times (-0.5) = -0.35$, and clipped: $0.8 \times (-0.5) = -0.4$. The min is $-0.4$, a constant, so the gradient is zero. The action is already 30% less likely, past the 20% that the clip allows. This batch gives no reason to go further.

**Quiz:** Why does PPO take the min of the clipped and unclipped terms instead of using only the clipped term?
A. To make the objective differentiable
B. So that changes that make the objective worse (the ratio moves the wrong way) still get a penalty, which makes L_CLIP a pessimistic lower bound
C. To speed up the computation
D. Because the clipped term alone is always larger

*Answer:* B. So that changes that make the objective worse (the ratio moves the wrong way) still get a penalty, which makes L_CLIP a pessimistic lower bound. Suppose PPO used only the clipped term. A bad action whose ratio drifted up to 1.5 would see a flat objective beyond 1.2, and no gradient would correct the ratio. The min keeps the unclipped term in exactly those cases. So the objective never looks better than the unclipped surrogate.

## Lesson 17: PPO end to end: the loop, the losses and the defaults

All the parts are now ready: a policy network (the actor), a value network (the critic), GAE advantages and the clipped objective. PPO's loop is short, and the paper calls it Algorithm 1. Each iteration has four steps:

1. Run the current policy on $N$ parallel actors, for $T$ steps each.
2. Compute advantages with GAE.
3. Optimize the surrogate for $K$ epochs, with minibatches of size $M$.
4. Make the updated policy the new $\pi_{\theta_{old}}$.

A rollout can stop in the middle of an episode. In that case the rollout bootstraps from the critic's value of the state reached after the last step.

**Animation: One PPO iteration on CartPole (T = 2048, K = 10, M = 64)**
1. Collect: run the current policy for 2,048 steps, storing states, actions, rewards, log-probabilities and critic values. Episodes that end are reset and continue.
2. Compute GAE advantages and value targets in one backward pass over the batch.
3. Update: 10 epochs, each a shuffled pass of 32 minibatches of 64. That is 320 gradient steps on data that REINFORCE would have used once.
4. Then theta_old becomes theta and the next iteration collects fresh data. About 13 iterations (27,000 steps) solved CartPole on average.

When the policy and value function share a network, PPO combines the losses into one objective. The goal is to maximize this objective:

$$
L_t^{CLIP+VF+S}(\theta) = \hat{\mathbb{E}}_t\big[\, L_t^{CLIP}(\theta) - c_1 \big(V_\theta(s_t) - V_t^{targ}\big)^2 + c_2\, S[\pi_\theta](s_t) \,\big]
$$
*c1 weighs the value regression toward the targets (GAE advantage plus old value). The weight c2 scales an entropy bonus S, which keeps the policy from becoming deterministic too early.*

Most libraries still use the paper's settings as defaults:

- **MuJoCo locomotion:** $T = 2048$ steps per batch, Adam step size $3 \times 10^{-4}$, 10 epochs, minibatch 64, $\gamma = 0.99$, $\lambda = 0.95$, $\epsilon = 0.2$. The policy and value networks are separate (two hidden layers of 64 tanh units, Gaussian actions), so $c_1$ is irrelevant. There is no entropy bonus.
- **Atari:** 8 actors with $T = 128$ each, 3 epochs, minibatch $32 \times 8$, $c_1 = 1$, $c_2 = 0.01$. Training multiplies both the step size ($2.5 \times 10^{-4}$) and $\epsilon$ (0.1) by an annealing factor. The factor falls linearly from 1 to 0 over training.

The ICLR 2022 blog post *The 37 Implementation Details of PPO* is by Huang et al. The post lists what the reference implementation in OpenAI Baselines does beyond the paper. Several details matter even on small tasks:

- The code normalizes advantages (mean 0, standard deviation 1) per minibatch.
- The code rescales gradients so that their global norm is at most 0.5.
- A rollout segment that stops mid-episode bootstraps from the critic's value of the next state. The post notes that the reference code does not bootstrap for episodes that a time limit cuts off, although it should.
- The code logs two debug numbers, `approxkl` and `clipfrac` (the fraction of samples where the clip was active). These numbers help you spot updates that move too far.

```
for epoch in range(10):                          # K = 10 passes over the batch
    idx = rng.permutation(T)                      # T = 2048 steps, shuffled
    for k in range(0, T, 64):                     # minibatches of 64
        b = idx[k:k + 64]
        P = softmax(pi.forward(S[b]))
        logp = np.log(P[np.arange(len(b)), A[b]])
        ratio = np.exp(logp - LOGP_OLD[b])        # pi_new / pi_old
        adv = (ADV[b] - ADV[b].mean()) / (ADV[b].std() + 1e-8)
        # gradient flows only where the clip is not active
        live = ((adv > 0) & (ratio < 1.2)) | ((adv < 0) & (ratio > 0.8))
        d_logp = -(ratio * adv * live) / len(b)   # d(-L_CLIP)/d log pi
        onehot = np.eye(2)[A[b]]
        pi.adam(pi.backward(d_logp[:, None] * (onehot - P)), 3e-4)
        v = V.forward(S[b])[:, 0]                 # critic: regress to GAE returns
        V.adam(V.backward(((v - RET[b]) / len(b))[:, None]), 3e-4)
```
*The update phase of our NumPy PPO for CartPole. It uses the MuJoCo settings above, with separate 64-64 tanh networks and per-minibatch advantage normalization. Global gradient clipping at 0.5 happens inside adam. There is no entropy bonus.*

**Animation: CartPole: steps to a 475 average (mean of seeds that got there)**
1. REINFORCE with a value baseline: 186,100 steps on average (5 of 5 seeds), one gradient step per batch of 10 episodes.
2. DQN with replay and a target network: 3 of 5 seeds reached 475 within 100,000 steps, at 61,600, 79,100 and 87,200 (mean 76,000). The other two peaked lower and oscillated. Value-based deep RL can reuse old data, but here PPO was both faster and more stable.
3. PPO: 27,200 steps on average, all 5 seeds, range 23,000 to 34,400. Same networks and the same simulator; the difference is reusing each batch safely and GAE advantages.

Why did PPO become the default policy-gradient algorithm, including for RLHF? PPO is first-order (plain Adam, no conjugate gradients). It works with shared networks and any architecture. It reuses data for several epochs. Finally, it is forgiving of hyperparameters.

PPO has the weaknesses of any on-policy method. PPO still discards data after each iteration. So off-policy methods like DQN and its successors can be more sample-efficient when environment steps are costly. Also, PPO has many implementation details, so two "PPO" implementations can behave quite differently.

> **key:** One PPO iteration:
> 
> 1. Collect $N \times T$ steps.
> 2. Compute GAE.
> 3. Run $K$ epochs of minibatch Adam on the clipped surrogate plus the value loss (plus an optional entropy bonus).
> 4. Repeat.
> 
> Defaults: $\epsilon = 0.2$, $\gamma = 0.99$, $\lambda = 0.95$, 3 to 10 epochs. Watch approxkl and clipfrac.

**Quiz:** During PPO training, approxkl jumps from about 0.005 to 0.5 per update, and clipfrac reaches 0.6. What is the most likely problem and fix?
A. Updates move the policy far beyond the trust region; lower the learning rate or the number of epochs, or stop epochs early when KL exceeds a target
B. The critic is too small; double its width
C. Gamma is too low; raise it to 0.999
D. The entropy bonus is too small; raise c2 to 1

*Answer:* A. Updates move the policy far beyond the trust region; lower the learning rate or the number of epochs, or stop epochs early when KL exceeds a target. A clip fraction of 0.6 means that most samples have ratios outside $[1 - \epsilon, 1 + \epsilon]$. A KL of 0.5 per update is about 100 times the healthy level in our runs. Clipping removes gradient, but clipping cannot undo steps already taken through shared weights. Smaller or fewer steps (or KL-based early stopping) restore control.

**Quiz:** A CartPole episode hits the 500-step time limit while the pole is still upright. How should you compute the last step's TD error?
A. As if the episode truly ended: next value 0
B. Drop the whole episode from the batch
C. Bootstrap from the critic's value of the next state, because the time limit is not part of the task's dynamics
D. Set the advantage of every step in that episode to 0

*Answer:* C. Bootstrap from the critic's value of the next state, because the time limit is not part of the task's dynamics. If you treat a time-out as a real end, you tell the critic that this healthy state is worth almost nothing. That message is false, because the pole would have kept going. The time-limits paper of Pardo et al. (2018) recommends bootstrapping from $\hat v(s')$ and stopping GAE from flowing into the next episode. The 37 implementation details post notes that the reference PPO code treats such cut-offs as real ends, a known flaw.

## Lesson 18: RL in practice: rewards, time limits, seeds, and where it goes next

Here are three of our own CartPole results, side by side. PPO solved the task in 23,000 to 34,000 steps across five seeds. REINFORCE with a baseline needed 144,000 to 217,000 steps. DQN with a target network reached the 475 average in three seeds and not in the other two. The code and settings were identical; only the random seed differed.

None of these results is unusual. This lesson collects the practical knowledge that the equations omit.

**1. The agent optimizes the reward you wrote, not the task you meant.** RL is an optimizer aimed at a number. Suppose a racing game gives points for hitting targets along the track. An agent may learn to circle the targets forever instead of finishing the race. Sparse rewards (given only at success) are faithful but hard to explore, while dense, hand-shaped rewards are easy to learn from but easy to exploit. The Reward hacking course covers how reward exploitation appears in RLHF and coding agents, and how to detect it.

**2. Time limits are part of the design.** Pardo et al. (2018, *Time Limits in Reinforcement Learning*) separate two cases:

- Sometimes the task really is "do as well as possible in 500 steps". Then the time limit belongs to the environment, and the remaining time should be part of the state. Otherwise the process is not Markov.
- Sometimes the limit only exists to reset training (CartPole, most locomotion tasks). Then a cut-off is not a real ending, and the learner should bootstrap from the value of the last state.

A mistake here teaches the critic that healthy states near step 500 are worthless.

**3. Seeds matter far more than in supervised learning.** Henderson et al. (2018, *Deep Reinforcement Learning that Matters*) ran TRPO on HalfCheetah 10 times with identical hyperparameters. They split the runs into two groups of 5 and averaged each group. The two average learning curves were statistically different ($t = -9.09$, $p = 0.0016$), purely from random seeds. They also found that results depended strongly on network architecture, reward scale, the choice of environment and the code base. Finally, they found that published results often came from fewer than 5 runs, or from the best of several.

Our DQN runs show the same effect within one setup. The best 20-episode average of each seed was 500, 318, 452, 500 and 493.

**Animation: DQN on CartPole, same settings, five seeds: best 20-episode average**
1. Same code, same hyperparameters, 100,000 steps each. Two seeds peaked well below 475. Reporting only seed 0 or seed 3 would overstate the method; reporting only seed 1 would understate it.

> **tip:** Habits that make RL results trustworthy:
> 
> - Run at least 5 seeds (more for claims). Show every run or a confidence band, not only the best.
> - Report the evaluation protocol (episodes, exploration off or on).
> - Log returns, episode lengths, value loss, entropy, approxkl and clipfrac.
> - Before you scale up, sanity-check an implementation on a task with a known answer (CartPole, a gridworld where you can compute $v_*$).

**4. Choosing a method.** Here is a rough map of what this course built:

- Small, known model: dynamic programming (value or policy iteration).
- Discrete actions, expensive environment steps, you can store data: off-policy value methods (Q-learning, DQN and its successors). These methods reuse old experience from a replay buffer.
- Continuous actions, cheap simulators, or a need for stochastic policies: policy gradient with a critic. PPO is the robust default. When samples are costly, off-policy actor-critics such as SAC and TD3 (not covered here) reuse a replay buffer.
- Language models: the action is a token, the episode is a response, and the reward comes from a reward model or a checker. This setup is PPO in RLHF, and its critic-free variants.

Chapter 16 of Sutton and Barto describes classic case studies, from TD-Gammon to AlphaGo and AlphaGo Zero. These systems combine the ideas above with search and self-play.

**Animation: Where this course leads in the catalog**
1. This course is the base. The LLM courses assume the policy gradient, advantage, GAE and PPO material from lessons 12 to 17.
2. How LLMs are trained applies PPO to text with a KL penalty to the SFT model. GRPO and RLVR drops the critic and uses group-relative baselines with verifiable rewards.
3. DPO and its variants skip RL entirely for preference data; Reward hacking explains what goes wrong when the optimizer wins against the reward.
4. Systems side: RL post-training infrastructure at scale and Agentic RL environments cover rollouts, staleness and multi-turn credit assignment; ML for systems applies REINFORCE to schedulers.

> **key:** In practice:
> 
> - Design rewards knowing that the agent will exploit them.
> - Treat time-limit cut-offs as non-terminal when the limit is not part of the task.
> - Run many seeds and report all of them.
> - Pick off-policy value methods when samples are expensive, and PPO when robustness matters most.

**Quiz:** A paper reports that its new RL method beats PPO. The paper uses the best of 3 seeds for each method. What is the main concern?
A. 3 seeds is enough if the curves look smooth
B. Best-of-few seeds can make identical methods look different; in Henderson et al., seed variance alone gave statistically different curves, so you need more runs and full distributions
C. Seeds only matter for value-based methods
D. PPO results do not depend on seeds because of clipping

*Answer:* B. Best-of-few seeds can make identical methods look different; in Henderson et al., seed variance alone gave statistically different curves, so you need more runs and full distributions. Henderson et al. split 10 identical TRPO runs into two groups of 5 and got statistically different averages. The best of 3 per method compares the luckiest runs, not the methods. Report many seeds with confidence intervals, or report all curves.

**Quiz:** We score a trading agent on how much it earns by the end of each fixed 1-day session. Its state does not include the minutes left in the current day. According to Pardo et al., what is wrong?
A. Nothing; time limits never matter
B. The agent should bootstrap through the end of the day as if the session continued
C. The discount factor must be 1
D. Here the time limit is part of the task, so without the remaining time in the state the process is not Markov (the same state needs different actions near the end of the day)

*Answer:* D. Here the time limit is part of the task, so without the remaining time in the state the process is not Markov (the same state needs different actions near the end of the day). When the objective really is performance within a fixed period, the deadline is part of the environment. The same market state at 9:30 and at 15:59 calls for different actions. So the agent must observe the remaining time. Bootstrapping through the cut-off is the right fix only when the limit is not part of the task.

## Sources

- [Sutton and Barto (2018), Reinforcement Learning: An Introduction, 2nd edition (book page)](http://incompleteideas.net/book/the-book-2nd.html)
- [Sutton and Barto (2018), full text PDF](http://incompleteideas.net/book/RLbook2020.pdf)
- [Russell and Norvig, Artificial Intelligence: A Modern Approach (book site; the 4 x 3 world)](https://aima.cs.berkeley.edu/)
- [aima-python (companion code to Russell and Norvig): MDP tests for the 4 x 3 world (gamma = 0.9)](https://github.com/aimacode/aima-python/blob/master/tests/test_mdp.py)
- [Mnih et al. (2013), Playing Atari with Deep Reinforcement Learning](https://arxiv.org/abs/1312.5602)
- [van Hasselt, Guez and Silver (2015), Deep Reinforcement Learning with Double Q-learning](https://arxiv.org/abs/1509.06461)
- [Sutton, McAllester, Singh and Mansour (2000), Policy Gradient Methods for Reinforcement Learning with Function Approximation](https://proceedings.neurips.cc/paper/1999/hash/464d828b85b0bed98e80ade0a5c43b0f-Abstract.html)
- [Mnih et al. (2016), Asynchronous Methods for Deep Reinforcement Learning (A3C)](https://arxiv.org/abs/1602.01783)
- [Schulman et al. (2015), High-Dimensional Continuous Control Using Generalized Advantage Estimation](https://arxiv.org/abs/1506.02438)
- [Schulman et al. (2015), Trust Region Policy Optimization](https://arxiv.org/abs/1502.05477)
- [Schulman et al. (2017), Proximal Policy Optimization Algorithms](https://arxiv.org/abs/1707.06347)
- [Huang et al. (2022), The 37 Implementation Details of Proximal Policy Optimization (ICLR Blog Track)](https://iclr-blog-track.github.io/2022/03/25/ppo-implementation-details/)
- [Henderson et al. (2018), Deep Reinforcement Learning that Matters](https://arxiv.org/abs/1709.06560)
- [Pardo et al. (2018), Time Limits in Reinforcement Learning](https://arxiv.org/abs/1712.00378)
- [Gymnasium documentation: CartPole](https://gymnasium.farama.org/environments/classic_control/cart_pole/)
- [Gymnasium source: cartpole.py (dynamics and limits)](https://github.com/Farama-Foundation/Gymnasium/blob/main/gymnasium/envs/classic_control/cartpole.py)
- [Gymnasium documentation: Cliff Walking](https://gymnasium.farama.org/environments/toy_text/cliff_walking/)
- [OpenAI Spinning Up: Key Concepts in RL](https://spinningup.openai.com/en/latest/spinningup/rl_intro.html)
- [OpenAI Spinning Up: Proximal Policy Optimization](https://spinningup.openai.com/en/latest/algorithms/ppo.html)

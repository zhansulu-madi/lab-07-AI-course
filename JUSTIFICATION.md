# JUSTIFICATION — which route, and why

## 1. What was held identical

I wrote functions bellman_backup, epsilon_greedy and q_update, while the shop, transition matrices P and R, loops, and compare_strategies were supplied. Both check_bellman_backup and check_q_learning passed where they verify single-step math, action masking, and greedy vs. random choices.
For all three routes used same shop parameters as gamma = 0.95, starting stock 5 and scoring rule that is score_policy. And random routes as order-up-to sweep and Q-learnin also ran on the same 10 seeds (0..9). And only data budget differed, cause value iteration used 0 days because it readP directly , while default sweep used 33,000 simulated days and Q-learning used 100,000 days.

## 2. Why each route behaves as it does

Order-up-to sweep tests fixed "top up to S" rules by averaging simulated runs. At fee = 0, base-stock rule is optimal, so it found level 4 цшер 8,460.2 tenge and 0.0 regret. At fee = 200, small daily orders become expensive, so optimum changes to batching. Because no single order-up-to-S rule can do that, sweep got stuck at level 4 with 983.3 tenge regret.
Value iteration repeats Bellman backups across all states until values stop moving since gamma . It reached exact optimum every time with 8,460.2 tenge at fee = 0 and 6,065.5 at fee = 200, 0.0 regret in 0.02 s, but it stops working when manager does not know P and R or when state space is too big.
Q-learning learns directly from sampled days using epsilon-greedy exploration with epsilon = 0.2 and a decaying step size alpha / (1 + n / 50) from alpha = 0.5. Because it updates each (state, action) pair freely, it found batch ordering at fee = 200  with 5,979.3 mean score, 86.2 regret and best seed 6,044.3. Still, noisy demand gives spread across runs sd = 108.2 and it fails when day budget is too small.

## 3. What was measured

All numbers come from score_policy with gamma = 0.95 and start stock 5, 10 seeds (0..9), Q-learning defaults with alpha = 0.5, half_life = 50, epsilon = 0.2, and 30 episodes per level for default sweep, matching results.json.
For base shop at fee = 0, value iteration scored 8,460.2 tenge with 0.0 regret, 0 days, 25,476 backups in 0.02 s. Sweep picked level 4 on all 10 seeds with 8,460.2 tenge, sd = 0.0, 0.0 regret, 33,000 days in 0.61 s. Q-learning on 100,000 days averaged 8,421.0 tenge with sd = 41.5, min = 8,341.5, max = 8,460.2, mean regret 39.2 in 4.88 s.
I chose fee = 200 because it equals one unit profit margin where 500 - 300 = 200 tenge and jumps sweep regret from 0.0 at fee = 0 and 352.1 at fee = 100 to 983.3 tenge. At fee = 200 on 10 seeds, value iteration scored 6,065.5 tenge with 24,882 backups in 0.02 s, sweep scored 5,082.2 with sd = 0.0, regret 983.3, 33,000 days in 0.86 s, and Q-learning on 100,000 days averaged 5,979.3 with sd = 108.2, min = 5,691.6, max = 6,044.3, mean regret 86.2 in 4.86 s.
When both routes got equal day budgets at fee = 200 on 10 seeds, Q-learning beat sweep mean regret at every budget: 641.8 vs. 1,004.2 at 1,000 days where sweep used 2,200, 351.4 vs. 1,004.2 at 3,000 days, 204.6 vs. 1,004.2 at 10,000 days, 46.2 with sd = 40.5 and max = 135.5 vs. 983.3 at 30,000 days, and 86.2 with sd = 108.2 and max = 373.9 vs. 983.3 at 100,000 days.
We compare regret (optimum - score) because delivery fees can push scores below zero, so percentages mean nothing, while regret shows exact tenge lost. Using same 10 seeds gives every method identical demand sequences.

## 4. The choice, and what would reverse it

I recommend value iteration, if manager knows demand probabilities P or can build simulator from sales history or Q-learning inside simulator if only black-box simulator is available. At fee = 200, value iteration reaches exact 6,065.5 tenge optimum with 0.0 regret in 0.02 s and zero live trial days, saving 983.3 tenge over sweep and 86.2 over Q-learning. With simulator only, 30,000 simulated days of Q-learning still beats sweep by 937.1 tenge (46.2 vs. 983.3 regret).
If manager has no model and no simulator where 1 day = 1 real day with 30,000 days or 82 years is impossible in real life. At 1,000 live days ot 2.7 years on fee = 200, Q-learning still beats sweep on average (641.8 vs. 1,004.2 regret), though one unlucky seed lost 1,424.8 tenge.
This choice would reverse if there is fee = 0, since simple order-up-to sweep hits exact optimum (8,460.2 tenge, 0.0 regret) with zero variance and is much easier to run. It would also reverse if there is no simulator and very few live days, since random epsilon-greedy orders cost too much in real shop, or if there are many products and huge state space where tabular tables do not fit.

## 5. What this comparison cannot settle

These results come from only 10 seeds on one synthetic 11-state shop with steady demand, instant delivery, and fixed hyperparameters as alpha = 0.5, half_life = 50 and epsilon = 0.2. Since we did not tune epsilon or half_life, we cannot claim 86.2 regret is Q-learning limit—in fact, mean regret went up slightly from 46.2 (sd = 40.5) at 30,000 days to 86.2 (sd = 108.2) at 100,000 days, and that 40.0-tenge gap is smaller than seed spread (sd = 108.2), so it is just random noise.
Still, at fee = 200, even Q-learning worst seed at 30,000 days (135.5 regret) and 100,000 days (373.9 regret) beats sweep 983.3 regret. Testing 50 to 100 seeds, different demand shapes, delivery delays, and tuned learning rates would make ranking firmer, so real manager should verify steady demand before relying on these numbers.

## 6. AI-use declaration

I used Gemini as AI assistant in this lab. I used it to structure initial problem breakdown in DECOMPOSITION.md before coding

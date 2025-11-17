Algorithm Comparison: PPO vs A2C

This page provides a structured comparison between Proximal Policy Optimization (PPO) and Advantage Actor-Critic (A2C) across all metrics used in this hyperparameter study.

The comparison focuses on:

Maximum reward

Convergence behavior

Inter-run and intra-run variance

Stability of the final policy

Collapse modes

Hyperparameter sensitivity

Performance across environments

🧭 Overview
<br>
<img width="790" height="352" alt="image" src="https://github.com/user-attachments/assets/51f9e348-a478-4f78-9e36-eea149a60a5c" />

🏆 1. Maximum Reward
------------------------------------------------------------
PPO

Often achieves higher peak performance overall

Performs well in continuous environments (Hopper, LLContinuous)

Clip mechanism prevents extreme policy updates → stable learning

Sometimes achieves excellent reward early but drops later (collapse)

A2C

Can achieve competitive max reward in simple/discrete environments

In MuJoCo and continuous tasks, often reaches a lower peak

High gradient variance limits max achievable reward

Summary

PPO > A2C in max reward on most environments

A2C can match PPO only in low-dimensional tasks (CartPole)

------------------------------------------------------------
📈 2. Convergence Behavior
------------------------------------------------------------
PPO Convergence

Smooth, monotonic improvement is common

Convergence is slower but more reliable

Clip helps avoid sudden policy degradation

Many PPO runs exhibit “plateau + small oscillation” patterns

A2C Convergence

Fast early learning

High variance in curves

Frequent oscillations

Convergence is often incomplete or noisy

Summary

A2C converges faster but is less reliable

PPO converges more slowly but ends more stable

------------------------------------------------------------
📉 3. Inter-Run Variance (Different Seeds)
------------------------------------------------------------
PPO

Moderate inter-seed variance

Continuous environments may still show seed-sensitive collapse

Clip and large batches reduce noise

A2C

High variance across seeds

Gradient noise makes each run behave differently

Very sensitive to initialization

Summary

PPO is more reproducible

A2C is a good stress test for seed variance

------------------------------------------------------------
📊 4. Intra-Run Variance (Within a Single Curve)
------------------------------------------------------------
PPO

Reward curve variance moderate

Gradual updates → less noisy

Still experiences plateau wobbling

A2C

High fluctuation within each run

Sensitive to entropy coefficient

Curves may oscillate even late in training

Summary

A2C has higher intra-run variance

PPO more smooth and predictable

------------------------------------------------------------
🧨 5. Collapse Behavior
------------------------------------------------------------

Collapse = training reward suddenly drops after reaching a reasonable level.

PPO

Common collapse modes:

Learning rate too high

Clip too high

Large advantage variance

Hopper and LLContinuous especially prone

Behavior:

“Peak → sudden fall → partial recovery / no recovery”

A2C

Collapse patterns:

Sudden divergence

Oscillation causing loss of stability

Bad entropy balancing

Behavior:

“Oscillate → diverge → never recover”

Summary

PPO collapses less often, but still does under wrong hyperparameters

A2C collapses more violently and recovery is unlikely

------------------------------------------------------------
🧪 6. Final Policy Stability
------------------------------------------------------------

Evaluated using repeated evaluation episodes (variance of final reward distribution).

PPO

Consistent final performance

Low final-policy variance

Good reproducibility

A2C

Final policies exhibit large reward variance

Policy may be brittle to initial conditions

Lower stability across environments

Summary

PPO has much more stable final policies

A2C shows high evaluation variance

------------------------------------------------------------
⚙️ 7. Hyperparameter Sensitivity
------------------------------------------------------------
PPO

Most sensitive hyperparameters:

learning rate

clip range

entropy coef

batch size

number of epochs

Characteristics:

Changes often interact

Clip improves robustness but can limit performance

A2C

Highly sensitive to:

learning rate

entropy coef

value loss coef

number of parallel workers

Characteristics:

More hyperparameters cause instability

Tuning is harder than PPO

Summary

PPO hyperparameter space is smoother

A2C hyperparameter space is chaotic

------------------------------------------------------------
🌍 8. Environment-Specific Comparison
------------------------------------------------------------
🟩 CartPole-v1

PPO: smooth and stable

A2C: fast but noisy
Winner: PPO, but A2C acceptable

🟧 LunarLander-v3 (Discrete)

PPO: robust

A2C: occasionally oscillatory
Winner: PPO

🟦 LunarLanderContinuous-v3

PPO: stable but sensitive

A2C: unstable
Winner: PPO by large margin

🟪 Hopper-v4 (MuJoCo)

PPO: strong but collapse-prone

A2C: barely stable
Winner: PPO (only viable algorithm)

------------------------------------------------------------
🧠 Overall Conclusion
------------------------------------------------------------
PPO

Best overall

Best for max reward

Best stability

Moderate variance

Good for continuous environments

Sensitive but manageable

A2C

Good baseline for evaluating instability

Fast learning but noisy

High variance

Hyperparameter tuning difficult

Often unstable in continuous tasks

🎯 Recommended Use in Your Thesis

Use PPO as the primary algorithm for identifying “good” hyperparameters.

Use A2C as a variance amplifier to study:

instability

sensitivity

failure modes

run-to-run variability

Comparing them provides:

a reliable baseline (PPO)

an unstable contrast (A2C)

This contrast strengthens your conclusions about hyperparameters and stability.
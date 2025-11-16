Impact of Individual Hyperparameters

For each hyperparameter (LR, γ, λ, batch size, entropy coef, clipping range...):

We analyze:

1. Effect on Max Reward

Typical behaviors:

Too low → insufficient learning

Too high → divergence

2. Effect on Convergence

Examples:

Higher γ → smoother but slower learning

Larger batch size → more stable updates

3. Effect on Variance

Which hyperparameters increase:

Inter-run variance?

Intra-run variance?

Final policy variance?

📈 Recommended Plot

Heatmap:
Hyperparameter value → metric value
Hopper-v4 (MuJoCo)

A biomechanical single-legged robot that must learn to hop forward without falling.

🧩 Physics Engine

Uses MuJoCo v4 (accurate continuous physics simulation).

🎯 Task Description

The robot must move forward by applying torques to the joints while maintaining balance.

📊 State Space (Continuous)

Typical state components include:

qpos: body positions

qvel: body velocities

Root position & orientation

Total dimension: ~11 to 15 depending on gym version.

🎮 Action Space (Continuous)

3-dimensional continuous vector controlling:

Hip joint torque

Knee joint torque

Ankle joint torque

🏆 Reward Structure

forward velocity

energy penalty

alive bonus

dropping/crashing penalty

🔍 Why It Matters for Hyperparameter Analysis

Hopper is notoriously sensitive:

High learning rates → immediate divergence

Value loss & entropy coef have strong effects

Policies often collapse after early improvement

High inter-run variance

This environment is the best for studying:

stability

collapse detection

hyperparameter interactions

long-horizon variance
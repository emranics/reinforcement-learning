# Multi-Armed Bandits in Reinforcement Learning — Experiments in Jupyter

## Overview
This repository contains a Jupyter notebook where I implement and evaluate classic **multi-armed bandit** algorithms (a core topic in Reinforcement Learning).  
The notebook focuses on how different exploration strategies and value-update rules affect:

- learning speed and stability  
- average reward
- fraction of optimal actions
- cumulative regret (and how it evolves over time)

## What’s inside
- A Bernoulli bandit simulator (reward ∈ {0,1})
- Action-value estimation:
  - incremental sample-average updates
  - constant step-size updates (α)
- Exploration strategies:
  - ε-greedy (fixed ε and decaying ε)
  - Gradient bandit (softmax policy / temperature)
  - Thompson sampling (Beta priors)
- Non-stationary setting (best arm changes over time) and how methods adapt

## Notebook
- `RL-Bandits-Theory-And-Analysis.ipynb`  
  Main notebook with implementations, plots, and explanations.

## How to run
1. Clone the repo:
   ```bash
   git clone <YOUR_REPO_URL>
   cd <YOUR_REPO_NAME>

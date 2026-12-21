# Machine Learning and Stochastic Control

[Master 2 Probabilités et Finance](https://finance.math.upmc.fr) · Sorbonne Université & École polytechnique

[Course materials on Moodle](https://moodle-sciences-26.sorbonne-universite.fr/my/courses.php) · [Lab sessions](https://samymekk.github.io/Labs-Stochastic-Control-and-Machine-Learning/)

## Planning 2026–2027

| Date | Séance | Horaire | Salle · Tour |
| --- | --- | --- | --- |
| Mardi 12 janvier 2027 | Cours | 9h-12h | 104 · 15/25 |
| Mardi 19 janvier 2027 | Cours | 9h-12h | 104 · 15/25 |
| Mardi 26 janvier 2027 | TP | 14h-17h | 101 · 15/25 |
| Mardi 2 février 2027 | Cours | 14h-17h | 101 · 15/25 |
| Jeudi 4 février 2027 | TP | 9h-12h | 113 · 16/26 |
| Mardi 9 février 2027 | Cours | 14h-17h | 101 · 15/25 |
| Mardi 23 février 2027 | Cours | 13h30-16h30 | 113 · 16/26 |
| Mercredi 3 mars 2027 | TP | 9h-12h | 101 · 15/25 |

**TP** · Samy Mekkaoui et Davide Zanni

**Examen écrit** · Vendredi 26 mars 2027, 14h–17h

## Syllabus

How can we control a high-dimensional system when its dynamics are known? What changes when we must learn those dynamics from data? How can control methods generate new paths with a prescribed distribution? We study these questions in continuous time, with applications to finance.

## Part I: Foundations

### Stochastic control and machine learning
- Overview of stochastic control
- Learning algorithms for stochastic control
- Applications: finance, energy systems, robotics

### Reinforcement learning fundamentals
- Fundamental concepts: MDP, value functions, Bellman equation
- Value-based and policy-based algorithms
- Transition to continuous-time RL: limitations of discrete-time models

### Randomized control in continuous time
- Control with randomized policies
- HJB with entropy regularizer
- Gibbs measure for the optimal randomized policy

### References
- **Reinforcement Learning: An Introduction** — Sutton, Barto · 2nd edition, MIT Press, 2018
- **Reinforcement learning in continuous time and space: a stochastic control approach** — Wang, Zariphopoulou, Zhou · JMLR, 2020, 21, 1-34
- **Recent advances in reinforcement learning in finance** — Hambly, Xu, Yang · 2021, [arXiv:2112.04553](https://arxiv.org/abs/2112.04553)

## Part II: Machine learning techniques for control

### Neural methods for PDEs and HJB equations
- Deep Galerkin and physics-informed neural networks
- Deep BSDE methods
- Deep backward dynamic programming scheme

### Policy gradients in continuous time
- Policy gradient representation
- Actor–critic algorithms

### Continuous-time Q-learning
- q-learning and Hamiltonian function
- q-learning actor–critic algorithms

### References
- **Solving high-dimensional partial differential equations using deep learning** — Han, Jentzen, E · PNAS, 2018
- **Deep backward schemes for high-dimensional nonlinear PDEs** — Huré, Pham, Warin · Math. Comp., 2020
- **Neural networks-based algorithms for stochastic control and PDEs** — Germain, Pham, Warin · 2023, Machine learning and data sciences for financial markets: a guide to contemporary practices, CUP, eds. A. Capponi and C-A. Lehalle
- **q-Learning in continuous time** — Jia, Zhou · 2023, JMLR

## Part III: Generative modeling and stochastic control

### Schrödinger bridges and optimal transport
- The Schrödinger bridge (SB) problem
- Solution to SB, Schrödinger system and Sinkhorn algorithm

### Generative models for time series
- Deep generative learning
- Optimal interpolation for time series

### McKean–Vlasov control and generative modeling
- From hard to soft constraints on laws
- Calculus on Wasserstein space: flat and Lions derivatives, maximum mean discrepancy (MMD)
- Pontryagin maximum principle for McKean–Vlasov control
- Generation with soft MMD constraints on path laws: adjoint equation with jumps, sample-based solver; financial time series (Deep-MKV-TS)

### References
- **Stochastic control liaisons: Richard Sinkhorn meets Gaspard Monge on a Schrödinger bridge** — Chen, Georgiou, Pavon · 2021, SIAM Review, 63(2)
- **Deep generative learning via Schrödinger bridge** — Wang, Jiao, Xu, Wang, Yang · ICML, 2021
- **Diffusion Schrödinger bridge with applications to score-based generative modeling** — De Bortoli, Thornton, Heng, Doucet · 2021, NeurIPS
- **Nonparametric Generative modeling for time series via Schrödinger bridge** — Hamdouche, Henry-Labordère, Pham · 2026, Journal of Machine Learning Research (JMLR)
- **Learning generative dynamics with soft path-law constraints: a McKean–Vlasov FBSDE approach** — El Boustany, Mekkaoui, Hafsi, Alouadi, Pham · 2026, [arXiv:2605.08928](https://arxiv.org/abs/2605.08928)

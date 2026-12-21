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

This course presents recent developments at the interface between stochastic control and machine learning. The emphasis is on continuous time and on financial applications. It follows three threads:

- learning to control when the model is known but high-dimensional;
- learning to control when the model is unknown (reinforcement learning);
- generative modeling seen as a stochastic control problem on probability laws.

## Part I: Foundations

### Introduction to stochastic control and machine learning
- Overview of stochastic control
- ML meets stochastic control
- Applications: finance, energy systems, robotics

### Basics of Reinforcement learning (RL)
- Fundamental concepts: MDP, value functions, Bellman equation
- Value-based and policy-based algorithms
- Transition to continuous-time RL: limitations of discrete time framework

### Continuous time stochastic control RL
- Control with randomized policies
- HJB with entropy regularizer
- Gibbs measure for the optimal randomized policy

## Part II: Machine learning techniques for control

### Neural networks algorithms for PDEs and HJB equations
- Deep Galerkin and physics-informed NN
- Deep BSDE
- Deep backward dynamic programming scheme

### Policy gradient methods in continuous time
- Policy gradient representation
- Actor/critic algorithms

### Q-learning and approximations in continuous time
- q-learning and Hamiltonian function
- q-learning actor/critic algorithms

## Part III: Generative modeling and stochastic control

### Fundamentals of Schrödinger bridge (SB) and connection to optimal transport/control
- Introduction to SB
- Solution to SB, Schrödinger system and Sinkhorn algorithm

### SB as generative model
- Deep generative learning
- Optimal interpolation for time series

### Generative modeling by McKean–Vlasov control
- From hard to soft constraints on laws
- Calculus on Wasserstein space: flat and Lions derivatives, maximum mean discrepancy (MMD)
- Pontryagin maximum principle for McKean–Vlasov control
- Generation with soft MMD constraints on path laws: adjoint equation with jumps, sample-based solver; financial time series (Deep-MKV-TS)

## References
- Chen, Georgiou, Pavon, Stochastic control liaisons: Richard Sinkhorn meets Gaspard Monge on a Schrödinger bridge, 2021, SIAM Review, 63(2).
- De Bortoli, Thornton, Hen, Doucet: Diffusion Schrödinger bridge with applications to score-based generative modeling, 2021, NeurIPS
- El Boustany, Mekkaoui, Hafsi, Alouadi, Pham: Learning generative dynamics with soft path-law constraints: a McKean–Vlasov FBSDE approach, arXiv:2605.08928.
- Germain, Pham, Warin: Neural networks-based algorithms for stochastic control and PDEs, 2023, Machine learning and data sciences for financial markets: a guide to contemporary practices, CUP, eds. A. Capponi and C-A. Lehalle.
- Hambly, Xu, Yang: Recent advances in Reinforcement learning in finance, 2021, arXiv:2112.04553
- Hamdouche, Henry-Labordère, Pham: Generative modeling for time series via Schrödinger bridge, 2026, Journal of Machine Learning Research (JMLR)
- Han, Jentzen, E: Solving high-dimensional partial differential equations using deep learning, PNAS, 2018.
- Huré, Pham, Warin: Deep backward schemes for high-dimensional nonlinear PDEs, Math. Comp., 2020.
- Jia, Zhou: q-Learning in continuous time, 2023, JMLR
- Sutton, Barto: Introduction to reinforcement learning, 2nd edition, 2016.
- Wang, Jiao, Xu, Wang, Yang: Deep generative learning via Schrödinger bridge, ICML, 2021.
- Wang, Zariphopoulou, Zhou: Reinforcement learning in continuous time and space: a stochastic control approach, JMLR, 2020, 21, 1-34

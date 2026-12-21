#probability #statistics 

* **Linearity** (always, no independence needed): $\mathbb{E}[aX + bY + c] = a\mathbb{E}X + b\mathbb{E}Y + c$.
* $\operatorname{Var}(aX + b) = a^2 \operatorname{Var}(X)$.
* Independent $X, Y$: $\mathbb{E}[XY] = \mathbb{E}X\,\mathbb{E}Y$ and $\operatorname{Var}(X + Y) = \operatorname{Var} X + \operatorname{Var} Y$.
* Variance is the average *squared* distance from the mean, i.e. how spread out the data are: $\operatorname{Var} X = \mathbb{E}[(X - \mathbb{E}X)^2]$.
* $\mathbb{E}[c] = c$, $\operatorname{Var}(c) = 0$; $\operatorname{Var}(X + Y) = \operatorname{Var} X + \operatorname{Var} Y + 2\operatorname{Cov}(X, Y)$.
* $\operatorname{Var}(X) \ge 0$, and $= 0$ iff $X$ is constant (almost surely).
* **Markov**: $X \ge 0 \Rightarrow \mathbb{P}(X \ge a) \le \mathbb{E}X/a$. **Chebyshev**: $\mathbb{P}(|X - \mu| \ge k\sigma) \le 1/k^2$.

## Law of Total Expectation
$$
\mathbb{E}[X] = \mathbb{E}[X|A]\cdot\mathbb{P}(A) + \mathbb{E}[X|A^C]\cdot\mathbb{P}(A^C)
$$

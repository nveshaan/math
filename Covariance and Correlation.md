#probability #statistics

$$\operatorname{Cov}(X, Y) = \mathbb{E}[(X - \mu_X)(Y - \mu_Y)] = \mathbb{E}[XY] - \mathbb{E}[X]\mathbb{E}[Y], \qquad \rho_{XY} = \frac{\operatorname{Cov}(X, Y)}{\sigma_X \sigma_Y} \in [-1, 1].$$

* $\operatorname{Cov}(X, X) = \operatorname{Var}(X)$; $\operatorname{Cov}(aX + b, cY + d) = ac\,\operatorname{Cov}(X, Y)$; $\rho$ is unchanged by positive linear rescaling (sign flips if $ac < 0$).
* $\rho = \pm 1$ iff $Y = aX + b$ exactly (with sign of $a$). $\rho = 0$ means *uncorrelated*.
* **Independent** $\Rightarrow$ **uncorrelated**, but *not conversely* (e.g. $X \sim U(-1, 1), Y = X^2$ has $\operatorname{Cov} = 0$ but is dependent). Exception: jointly normal variables, where uncorrelated $\Leftrightarrow$ independent.
* $\operatorname{Var}(X \pm Y) = \operatorname{Var}(X) + \operatorname{Var}(Y) \pm 2\operatorname{Cov}(X, Y)$.
* Sample covariance uses $n - 1$ in the denominator.
* **Sign**: positive $\Rightarrow$ move together; negative $\Rightarrow$ move in opposite directions; zero $\Rightarrow$ no *linear* tendency to move together.
* **Algebra**: $\operatorname{Cov}(X, Y) = \operatorname{Cov}(Y, X)$; $\operatorname{Cov}(cX, Y) = c\,\operatorname{Cov}(X, Y)$; $\operatorname{Cov}(X, c) = 0$; $\operatorname{Cov}(X, Y + Z) = \operatorname{Cov}(X, Y) + \operatorname{Cov}(X, Z)$.
* **Centred data** ($\mathbb{E}X = \mathbb{E}Y = 0$): $\operatorname{Cov}(X, Y) = \mathbb{E}[XY]$.
* **Scale dependence**: $\operatorname{Cov}\!\left(\frac{X}{10}, \frac{Y}{10}\right) = \frac{1}{100}\operatorname{Cov}(X, Y)$, so the magnitude of a covariance alone says little about strength. Correlation fixes this; a larger $|\rho|$ means a stronger linear relation.

# Covariance Matrix

It holds the covariance between every pair of variables. For two variables:

$$\Sigma = \begin{pmatrix} \operatorname{Cov}(X, X) & \operatorname{Cov}(X, Y) \\ \operatorname{Cov}(Y, X) & \operatorname{Cov}(Y, Y) \end{pmatrix}.$$

It is symmetric, has the [[Expectation and Variance|variances]] on the diagonal and is [[Positive Definite Matrix|positive semi-definite]], so $|\operatorname{Cov}(X, Y)| \le \sigma_X \sigma_Y$.

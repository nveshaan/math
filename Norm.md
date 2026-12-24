#linear-algebra 

A **norm** is a function $\|\cdot\|:V \rightarrow \mathbb{R}$ that measures the "size" or "length" of a [[Vector Spaces|vector]]. For a vector $\mathbf{u}$, its norm is denoted by $\|\mathbf{u}\|$.

For all vectors $\mathbf{u}, \mathbf{v} \in V$ and scalars $\alpha$, it satisfies:
- **Non-negativity:** $\|\mathbf{u}\| \ge 0$, and $\|\mathbf{u}\| = 0$ iff $\mathbf{u}=\mathbf{0}$.
- **Absolute homogeneity:** $\|\alpha\mathbf{u}\| = |\alpha|\|\mathbf{u}\|$.
- **Triangle inequality:** $\|\mathbf{u}+\mathbf{v}\| \le \|\mathbf{u}\| + \|\mathbf{v}\|$.

If $\langle\cdot,\cdot\rangle$ is an [[Inner Product|inner product]], then
$$
\|\mathbf{u}\|_{\langle\cdot,\cdot\rangle} = \sqrt{\langle\mathbf{u},\mathbf{u}\rangle}
$$

## Cauchy-Schwarz inequality
$$
\|\langle\mathbf{u},\mathbf{v}\rangle\| \le \|\mathbf{u}\| \ \|\mathbf{v}\|
$$
Hence, for nonzero vectors,
$$
-1\le\frac{\langle\mathbf{u},\mathbf{v}\rangle}{\|\mathbf{u}\| \ \|\mathbf{v}\|} \le 1
$$
so we define
$$
\cos{\theta} =\frac{\langle\mathbf{u},\mathbf{v}\rangle}{\|\mathbf{u}\| \ \|\mathbf{v}\|}
$$

> Two vectors are **orthogonal** if their inner product if zero.

# p-Norm

For $p \ge 1$, the p-norm is
$$
\|\mathbf{x}\|_{p} = (|x_1|^p+|x_2|^p+\ ...\ +|x_n|^p)^{1/p}
$$

The **unit ball** of a norm is the set of points whose length is at most 1:

```tikz
\usepackage{amsmath}
\begin{document}
\begin{tikzpicture}[scale=1.2, every node/.style={font=\small}]

  % --- l_1 norm (Diamond) ---
  \begin{scope}[xshift=0cm]
    \fill[cyan!70!blue, opacity=0.75] (0,1) -- (1,0) -- (0,-1) -- (-1,0) -- cycle;
    \draw[thick, cyan!50!blue] (0,1) -- (1,0) -- (0,-1) -- (-1,0) -- cycle;
    \draw[->, gray!70] (-1.5,0) -- (1.5,0) node[right] {$x$};
    \draw[->, gray!70] (0,-1.5) -- (0,1.5) node[above] {$y$};
    \node[below] at (0,-1.7) {$\ell_1\text{ norm}$};
    \node[below] at (0,-2.2) {$|x| + |y| \le 1$};
  \end{scope}

  % --- l_2 norm (Circle) ---
  \begin{scope}[xshift=4.5cm]
    \fill[purple!60!gray, opacity=0.75] (0,0) circle (1);
    \draw[thick, purple!80!black] (0,0) circle (1);
    \draw[->, gray!70] (-1.5,0) -- (1.5,0) node[right] {$x$};
    \draw[->, gray!70] (0,-1.5) -- (0,1.5) node[above] {$y$};
    \node[below] at (0,-1.7) {$\ell_2\text{ norm}$};
    \node[below] at (0,-2.2) {$x^2 + y^2 \le 1$};
  \end{scope}

  % --- l_infinity norm (Square) ---
  \begin{scope}[xshift=9cm]
    \fill[green!50!black, opacity=0.7] (-1,-1) rectangle (1,1);
    \draw[thick, green!60!black] (-1,-1) rectangle (1,1);
    \draw[->, gray!70] (-1.5,0) -- (1.5,0) node[right] {$x$};
    \draw[->, gray!70] (0,-1.5) -- (0,1.5) node[above] {$y$};
    \node[below] at (0,-1.7) {$\ell_\infty\text{ norm}$};
    \node[below] at (0,-2.2) {$\max(|x|, |y|) \le 1$};
  \end{scope}

\end{tikzpicture}
\end{document}
```

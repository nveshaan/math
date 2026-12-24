## Projection onto a vector

Let $\mathbf{p}=x\mathbf{u}$ be the projection of $\mathbf{v}$ onto $\mathbf{u}$, and $\mathbf{t}=\mathbf{v}-\mathbf{p}$. We know that $\mathbf{u}\perp\mathbf{t}$. Then,
$$
\mathbf{u}\cdot\mathbf{t}=0 \\
\mathbf{u}\cdot(\mathbf{v}-\mathbf{p}) = 0 \\
\mathbf{u}^T(\mathbf{v}-\mathbf{p}) = 0 \\
\mathbf{u}^T\mathbf{v} - \mathbf{u}^T\mathbf{p} = 0 \\
\mathbf{u}^T\mathbf{v} - \mathbf{u}^Tx\mathbf{u} = 0 \\
\\
x = \frac{\mathbf{u}^T\mathbf{v}}{\mathbf{u}^T\mathbf{u}}
$$
Therefore,
$$
\mathbf{p} = \frac{\mathbf{u}^T\mathbf{v}}{\mathbf{u}^T\mathbf{u}}\ \mathbf{u}
$$
Here, $x$ is the **projection matrix** $P$ and $\text{proj}_\mathbf{u}\mathbf{v}=P\mathbf{u}$.

```tikz
\usepackage{amsmath}
\begin{document}
\begin{tikzpicture}[scale=1.25, >=stealth, every node/.style={font=\small}]

  % Subtle axes
  \draw[->, gray!60] (-0.5,0) -- (5.4,0) node[right] {$x$};
  \draw[->, gray!60] (0,-0.4) -- (0,4.5) node[above] {$y$};

  % Line spanned by u
  \draw[dashed, gray!60] (-0.6,-0.2) -- (5.4,1.8);

  % Angle arc theta (between 18.43° and 63.43°)
  \draw[thick, gray!50] (0.95, 0.316) arc[start angle=18.43, end angle=63.43, radius=1.0];
  \node[white] at (0.98, 0.85) {$\theta$};

  % Target vector u
  \draw[->, ultra thick, cyan!65!white] (0,0) -- (4.5,1.5) node[below right] {$\mathbf{u}$};

  % Projected vector p = proj_u(v)
  \draw[->, ultra thick, green!65!white] (0,0) -- (3,1);
  \node[green!70!white, below] at (1.85, 0.5) {$\mathrm{proj}_{\mathbf{u}}\mathbf{v} = \dfrac{\mathbf{v}\cdot\mathbf{u}}{\mathbf{u}\cdot\mathbf{u}}\,\mathbf{u}$};

  % Original vector v
  \draw[->, ultra thick, orange!80!yellow] (0,0) -- (2,4) node[above left] {$\mathbf{v}$};

  % Orthogonal residual vector v - proj_u(v)
  \draw[->, thick, dashed, red!70!white] (3,1) -- (2,4);
  \node[red!70!white, right] at (2.55, 2.65) {$\mathbf{v} - \mathrm{proj}_{\mathbf{u}}\mathbf{v}$};

  % Right-angle marker at (3,1)
  \draw[thick, gray!60] (2.668, 0.889) -- (2.557, 1.221) -- (2.889, 1.332);

  % Key points
  \fill[white] (0,0) circle (1.5pt);
  \fill[green!70!white] (3,1) circle (2pt);
  \fill[orange!80!yellow] (2,4) circle (1.5pt);

\end{tikzpicture}
\end{document}
```

> Any vector $\mathbf{x}$ can be written as a sum of two orthogonal vectors. $\mathbf{x}=\mathbf{p}+\mathbf{z}$, ($\mathbf{p}\parallel\mathbf{u}$ and $\mathbf{z}\perp\mathbf{u}$).

## Projection onto a subspace



```tikz
\usepackage{amsmath}
\begin{document}
\begin{tikzpicture}[scale=1.25, >=stealth, every node/.style={font=\small}]

  % Subspace W (tilted plane in perspective)
  \fill[cyan!50!blue, opacity=0.22] (-2.4,-1.6) -- (2.8,-1.6) -- (4.0,0.8) -- (-1.2,0.8) -- cycle;
  \draw[thick, cyan!60!white, opacity=0.8] (-2.4,-1.6) -- (2.8,-1.6) -- (4.0,0.8) -- (-1.2,0.8) -- cycle;
  \node[cyan!70!white, anchor=north west] at (-2.25, -1.05) {$W = \mathrm{span}\{\mathbf{b}_1, \mathbf{b}_2\}$};

  % Subtle basis vectors spanning W
  \draw[->, thick, cyan!55!white, opacity=0.85] (0.4,-0.4) -- (2.4,-0.4) node[right] {$\mathbf{b}_1$};
  \draw[->, thick, cyan!55!white, opacity=0.85] (0.4,-0.4) -- (0.85,0.5) node[above] {$\mathbf{b}_2$};

  % Projected vector v_hat = proj_W(v)
  \draw[->, ultra thick, green!65!white] (0.4,-0.4) -- (2.1,-0.9);
  \node[green!70!white, below left] at (1.65, -0.78) {$\hat{\mathbf{v}} = \mathrm{proj}_W(\mathbf{v})$};

  % Original vector v
  \draw[->, ultra thick, orange!80!yellow] (0.4,-0.4) -- (2.1,2.3) node[above left] {$\mathbf{v}$};

  % Orthogonal residual vector v - v_hat
  \draw[->, thick, dashed, red!70!white] (2.1,-0.9) -- (2.1,2.3);
  \node[red!70!white, right] at (2.2, 0.95) {$\mathbf{v} - \hat{\mathbf{v}} \perp W$};

  % Right-angle marker at (2.1, -0.9)
  \draw[thick, gray!50] (1.83,-0.82) -- (1.83,-0.54) -- (2.1,-0.62);

  % Key points
  \fill[white] (0.4,-0.4) circle (1.5pt) node[left, yshift=-2pt] {$\mathbf{0}$};
  \fill[green!70!white] (2.1,-0.9) circle (2pt);
  \fill[orange!80!yellow] (2.1,2.3) circle (1.5pt);

\end{tikzpicture}
\end{document}
```

#linear-algebra 

The projection of $\mathbf{v}$ onto $W$, written $\text{proj}_W(\mathbf{b})$, is the vector in $W$ that is **closest** to $\mathbf{v}$.
## Projection onto a vector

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
\mathbf{p} = \frac{\mathbf{u}^T\mathbf{v}}{\mathbf{u}^T\mathbf{u}}\ \mathbf{u} \\ \\
\mathbf{p} = \mathbf{u}\ \frac{\mathbf{u}^T\mathbf{v}}{\mathbf{u}^T\mathbf{u}} \\ \\
\mathbf{p} = \frac{\mathbf{u}\mathbf{u}^T}{\mathbf{u}^T\mathbf{u}}\ \mathbf{v} \\ \\
\text{proj}_\mathbf{u}\mathbf{v} = P\mathbf{v}
$$
where $P = \frac{\mathbf{u}\mathbf{u}^T}{\mathbf{u}^T\mathbf{u}}$ is the projection matrix onto $\mathbf{u}$.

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

Let $W$ be a subspace with basis $\{\mathbf{b}_1,\mathbf{b}_2,\ldots,\mathbf{b}_k\}$, and $B =\begin{bmatrix}\mathbf{b}_1 & \mathbf{b}_2 & \cdots & \mathbf{b}_k\end{bmatrix}$.

To project $\mathbf{v}$ onto $W$, let $\mathbf{p}=B\mathbf{c}$ and the residual $\mathbf{v}-\mathbf{p}$ is orthogonal to every basis vector. Then,
$$
B^T(\mathbf{v}-B\mathbf{c}) = \mathbf{0} \\
B^TB\mathbf{c} = B^T\mathbf{v} \\
\mathbf{c} = (B^TB)^{-1}B^T\mathbf{v}
$$
Since the basis vectors are linearly independent, $B^TB$ is invertible. Therefore,
$$
\mathbf{p} = B\mathbf{c} = B(B^TB)^{-1}B^T\mathbf{v} \\ \\
\text{proj}_W\mathbf{v} = P\mathbf{v}
$$
where $P=B(B^TB)^{-1}B^T$ is the projection matrix onto $W$.

We can simplify the formula by turning the basis into an orthonormal basis $Q$ using the [[Gram-Schmidt Orthogonalization|Gram-Schmidt]] process. 

Then $Q^TQ=I$, so the projection formula becomes
$$
\mathbf{p} = Q(Q^TQ)^{-1}Q^T\mathbf{v} = QQ^T\mathbf{v} \\ \\
\text{proj}_W\mathbf{v} = QQ^T\mathbf{v}
$$
Equivalently, the projection is the sum of the projections onto each orthonormal basis vector:
$$
\text{proj}_W\mathbf{v} =
\sum_{i=1}^{k}(\mathbf{q}_i^T\mathbf{v})\mathbf{q}_i
$$
For an orthonormal basis, the projection matrix is $P=QQ^T$.

### Orthogonal decomposition

Let $\mathbf{b}$ be any vector, and let $P$ be the projection matrix onto $W$. Its projection and error are
$$
\mathbf{b}_{\parallel}=P\mathbf{b}, \qquad
\mathbf{b}_{\perp}=(I-P)\mathbf{b}
$$
Therefore,
$$
\mathbf{b}=\mathbf{b}_{\parallel}+\mathbf{b}_{\perp}
=P\mathbf{b}+(I-P)\mathbf{b}
$$
The projected vector is in $W$, while the error is orthogonal to $W$. If $W$ is the column space of a matrix $A$, then
$$
\mathbf{b}_{\perp}\in W^\perp=\operatorname{null}(A^T)
$$
Thus $I-P$ is the projection matrix onto the error space $W^\perp$. The projections onto these two complementary [[Vector Spaces#Subspace|subspaces]] add to the identity:
$$
P_W+P_{W^\perp}=I
$$
The orthogonal decomposition is **unique**, so the projection matrix is **unique** for a given subspace.

# Projection Matrix

For a projection matrix $P$ onto $W$, the key properties are:

- **[[Idempotent Matrix|Idempotence]]:** $P^2=P$. Projecting a vector already in $W$ does not change it.
- **[[Symmetric Matrix|Symmetry]]:** $P^T=P$. Idempotence alone describes a projection that need not be orthogonal; symmetry makes the projection orthogonal. Conversely, any real matrix satisfying both $P^2=P$ and $P^T=P$ is the orthogonal projection matrix onto its column space.
- **[[Eigenvalues & Eigenvectors|Eigenvalues]], [[Rank and Nullity|rank]], and trace:** The eigenvalues can only be $0$ or $1$: the eigenspace for $1$ is $W$, and the eigenspace for $0$ is $W^\perp$. Either eigenvalue may be absent when $W=\{\mathbf{0}\}$ or $W=\mathbb{R}^n$. Also, $\operatorname{rank}(P)=\operatorname{tr}(P)=\dim W$.
- **Complementary projection:** $I-P$ projects onto $W^\perp$, and $(I-P)^2=I-P$, $(I-P)^T=I-P$, and $P(I-P)=0$.
- **[[Positive Definite Matrix|Positive semidefinite]]:** $\mathbf{x}^TP\mathbf{x}=(P\mathbf{x})^T(P\mathbf{x})=\|P\mathbf{x}\|^2\ge 0$.
- **[[Norm]] and fixed vectors:** The orthogonal decomposition gives $\|\mathbf{b}\|^2=\|P\mathbf{b}\|^2+\|(I-P)\mathbf{b}\|^2$, so $\|P\mathbf{b}\|\le\|\mathbf{b}\|$. Also, $P\mathbf{b}=\mathbf{b}$ exactly when $\mathbf{b}\in W$.
- **Singularity:** If $W\ne\mathbb{R}^n$, then $P$ is singular; if $W=\mathbb{R}^n$, then $P=I$.

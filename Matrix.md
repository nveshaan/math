#linear-algebra 

## Four Fundamental [[Vector Spaces#Subspace|Subspaces]]
### Column Space
$Col(A)$ is the span of all column vectors in $A$

**For any arbitrary matrix $A$ and $B$,**
1. $Col(AB) \subseteq Col(A)$ and $Col(AB) = Col(A)$ if $B$ is invertible
2. $Col(A^TA)=Col(A^T)$, $A^TA$ is a [[Symmetric Matrix|real symmetric matrix]]
*Proof:*

> Elementary row operations change the column space (and the left null space). Linear dependency between the columns is preserved).

> The columns of an echelon form and the original columns obey the same relations, but they have different column spaces.

### Null Space
$Null(A)$ is the space of vectors that map to a zero output in $Ax=0$

**For any arbitrary matrix $A$ and $B$,**
1. $Null(B) \subseteq Null(AB)$ and $Null(B) = Null(AB)$ if $A$ is invertible
2. $Null(A^TA)=Null(A)$, $A^TA$ is a [[Symmetric Matrix|real symmetric matrix]]
*Proof:*

> If columns of $A$ are linearly independent, then $Null(A)=\{0\}$, the null space is a subspace of dimension 1 or more otherwise.

> If $b$ is in $Col(A)$, then $Ax=b$ has a solution.
> If $Null(A)$ is just the zero vector, then a unique solution exists. Infinite solutions exist otherwise.

### Row Space
$Row(A)=Col(A^T)$ is the span of all row vectors in $A$

> Elementary row operations do not alter the span of rows (and of null space).

### Left null Space
$Leftnull(A) = Null(A^T)$ is the space of vectors that map to a zero output in $A^Ty = 0$

> All vectors in basis of the **null space** are orthogonal to all vectors in the basis of **row space**.
> $Row(A) \perp Null(A)$
> $Col(A) \perp Leftnull(A)$

#### $A\mathbf{x}=b$
Every $\mathbf{x} = \mathbf{x}_r + \mathbf{x}_n$ with $\mathbf{x}_r \in$ row space, $\mathbf{x}_n \in \text{null}(A)$. The two parts are orthogonal. $A\mathbf{x}_r=\mathbf{b}, A\mathbf{x}_n=0$. If nullity = 0, then $\mathbf{x} = \mathbf{x}_r$.

```tikz
\usepackage{amsmath}
\usepackage{amssymb}
\begin{document}
\begin{tikzpicture}[scale=1.0, >=stealth, every node/.style={font=\small}]

  % ==========================================
  % HEADER: R^n --A--> R^m
  % ==========================================
  \node[white, font=\large] (dom) at (-1.1, 4.7) {$\mathbb{R}^n$};
  \node[white, font=\large] (cod) at (1.1, 4.7) {$\mathbb{R}^m$};
  \draw[->, thick, white] (dom) -- node[above] {$A$} (cod);

  % ==========================================
  % LEFT SIDE: DOMAIN R^n (origin at -2.5, 0)
  % ==========================================
  % Row space (top-left, exact 45° rectangle)
  \fill[cyan!50!blue, opacity=0.30] (-2.5,0) -- (-0.7,1.8) -- (-3.3,4.4) -- (-5.1,2.6) -- cycle;
  \draw[thick, cyan!65!white] (-2.5,0) -- (-0.7,1.8) -- (-3.3,4.4) -- (-5.1,2.6) -- cycle;
  \node[cyan!75!white, font=\bfseries] at (-3.2, 3.15) {Row space};
  \node[white, left] at (-4.3, 3.2) {$\dim = r$};

  % Nullspace (bottom-left, exact 45° rectangle)
  \fill[orange!60!red, opacity=0.25] (-2.5,0) -- (-0.7,-1.8) -- (-3.3,-4.4) -- (-5.1,-2.6) -- cycle;
  \draw[thick, orange!75!white] (-2.5,0) -- (-0.7,-1.8) -- (-3.3,-4.4) -- (-5.1,-2.6) -- cycle;
  \node[orange!80!white, font=\bfseries] at (-3.2, -3.15) {Null space};
  \node[white, left] at (-4.3, -3.2) {$\dim = n - r$};

  % Right-angle marker & 0 label at left origin
  \draw[thick, gray!55] (-2.15, 0.35) -- (-1.80, 0) -- (-2.15, -0.35);
  \node[white, font=\footnotesize] at (-2.15, 0) {$0$};

  % ==========================================
  % RIGHT SIDE: CODOMAIN R^m (origin at 2.5, 0)
  % ==========================================
  % Column space (top-right)
  \fill[green!50!teal, opacity=0.30] (2.5,0) -- (0.7,1.8) -- (3.3,4.4) -- (5.1,2.6) -- cycle;
  \draw[thick, green!65!white] (2.5,0) -- (0.7,1.8) -- (3.3,4.4) -- (5.1,2.6) -- cycle;
  \node[green!75!white, font=\bfseries, align=center] at (3.25, 3.15) {Column\\space};
  \node[white, right] at (4.3, 3.2) {$\dim = r$};

  % Left nullspace (bottom-right)
  \fill[purple!60!magenta, opacity=0.25] (2.5,0) -- (0.7,-1.8) -- (3.3,-4.4) -- (5.1,-2.6) -- cycle;
  \draw[thick, purple!65!white] (2.5,0) -- (0.7,-1.8) -- (3.3,-4.4) -- (5.1,-2.6) -- cycle;
  \node[purple!75!white, font=\bfseries, align=center] at (3.25, -3.15) {Left null\\space};
  \node[white, right] at (4.3, -3.2) {$\dim = m - r$};

  % Right-angle marker & 0 label at right origin
  \draw[thick, gray!55] (2.15, 0.35) -- (1.80, 0) -- (2.15, -0.35);
  \node[white, font=\footnotesize] at (2.15, 0) {$0$};

  % ==========================================
  % VECTORS & DECOMPOSITION: x = x_r + x_n
  % ==========================================
  \coordinate (xr) at (-1.7, 1.8);
  \coordinate (xn) at (-2.3, -2.0);
  \coordinate (x)  at (-1.5, -0.2);
  \coordinate (b)  at (3.3, 1.8);
  \coordinate (oR) at (2.5, 0);

  % Dashed parallelogram lines from x_r and x_n to x
  \draw[dashed, thick, gray!60] (xr) -- (x);
  \draw[dashed, thick, gray!60] (xn) -- (x);

  % Points
  \fill[cyan!80!white] (xr) circle (2.2pt) node[above left] {$\mathbf{x}_r$};
  \fill[orange!85!white] (xn) circle (2.2pt) node[below right] {$\mathbf{x}_n$};
  \fill[yellow!85!white] (x) circle (2.2pt) node[right, xshift=3pt, yshift=-4pt] {$\mathbf{x} = \mathbf{x}_r + \mathbf{x}_n$};
  \fill[green!80!white] (b) circle (2.2pt) node[below right] {$\mathbf{b}$};

  % Mapping arrows (left -> right)
  \draw[->, very thick, cyan!75!white] (xr) -- node[above] {$A\mathbf{x}_r = \mathbf{b}$} (b);
  \draw[->, very thick, yellow!85!white] (x) -- node[above left, xshift=4pt] {$A\mathbf{x} = \mathbf{b}$} (b);
  \draw[->, very thick, orange!80!white] (xn) -- node[below, yshift=-2pt] {$A\mathbf{x}_n = \mathbf{0}$} (oR);

  % ==========================================
  % BOTTOM SUMMARY BOX
  % ==========================================
  \node[draw=red!70!white, thick, rounded corners=2pt, inner sep=6pt, white]
    at (0, -4.8) {$A\mathbf{x} = A(\mathbf{x}_r + \mathbf{x}_n) = A\mathbf{x}_r + A\mathbf{x}_n = A\mathbf{x}_r$};

\end{tikzpicture}
\end{document}
```

**For a $m$ x $n$ matrix A,**
1. $dim(\text{col}(A)) = r$
2. $dim(\text{null}(A)) = n-r$
3. $dim(\text{row}(A)) = r$
4. $dim(\text{leftnull}(A)) = m-r$

# Special Matrices

1. [[Symmetric Matrix]]
2. [[Orthogonal Matrix]]
3. [[Positive Definite Matrix]]
4. [[Projections#Projection Matrix|Projection Matrix]]
5. [[Idempotent Matrix]]
6. [[Nilpotent Matrix]]
7. [[Involuntary Matrix]]
8. [[Diagonal Matrix]]
9. [[Hermitian Matrix]]
10. [[Partition Matrix]]
11. [[Eigenvalues & Eigenvectors#Similar Matrices|Similar Matrices]]

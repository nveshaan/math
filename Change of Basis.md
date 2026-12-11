#linear-algebra 

Let $M$ be the change of [[Vector Spaces#Basis|basis]] [[Matrix|matrix]].

$M$ changes the coordinates from basis $B$ to standard basis.
$$
\overrightarrow{a} = M[\overrightarrow{a}]_B
$$
$M^{-1}$ changes the coordinates from standard basis to basis $B$.
$$
[\overrightarrow{a}]_B = M^{-1}\overrightarrow{a}
$$

From any arbitrary basis $B_1$ to $B_2$,
$$
a = B_1[a]_{B_1} = B_2[a]_{B_2}
\\
\\
[a]_{B_2} = B^{-1}_2B_1[a]_{B_1}
$$
$M = B_2^{-1}B_1$ changes bases from $B_1$ to $B_2$.

*Ex:*
Standard basis, $B = \{[1 \ 0]^T, [0 \ 1]^T\}$
Alternate basis, $D = \{[2 \ 1]^T, [5 \ 3]^T\}$

$$
v = \begin{bmatrix}
  8 \\
  3
\end{bmatrix}
= c_1\begin{bmatrix}
  2 \\
  1
\end{bmatrix}
+c_2\begin{bmatrix}
  5 \\
  3
\end{bmatrix}
= \begin{bmatrix}
  2 & 5 \\
  1 & 3
\end{bmatrix}
\begin{bmatrix}
  c_1 \\
  c_2
\end{bmatrix}
$$
$$
[v]_D = \begin{bmatrix}
  c_1 \\
  c_2
\end{bmatrix}
= \begin{bmatrix}
  2 & 5 \\
  1 & 3
\end{bmatrix}^{-1}
\begin{bmatrix}
  8 \\
  3
\end{bmatrix}
=\begin{bmatrix}
  9 \\
  -2
\end{bmatrix}

$$

#linear-algebra 

**Linear function:** $c_1x_1 + ... + c_nx_n = c^Tx$, ($c_ix_i$)
**Quadratic function:** $a_{11}x_1^2+a_{12}x_1x_2+...+a_{nn}x_n^2$, ($a_{ij}x_ix_j$)

A function $f(x_1, x_2, ..., x_n)$ is quadratic iff it can be written as $f=x^TAx$, where $x=[x_1\ ... \ x_n]^T$ for a symmetric $n$ x $n$ matrix $A$. The [[Symmetric Matrix|symmetric matrix]] $A$ is uniquely determined by the quadratic form.

We can eliminate cross-product terms (making the matrix diagonal), by a suitable change of variable.
$$
Q(x) = x^TAx
$$
Let $A = PDP^T$, then
$$
Q(x) = x^TPDP^Tx
$$
Let $y=P^Tx$, then
$$
\begin{aligned}
Q(x) &= (P^Tx)^TD(P^Tx) \\
&= y^TDy
\end{aligned}
$$

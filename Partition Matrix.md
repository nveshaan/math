#linear-algebra 

A partition matrix, also called a block matrix, is a matrix whose elements have been divided into blocks (submatrices).

- **Addition:** If two $m\times n$ matrices are partitioned in the same way, add corresponding blocks.
- **Scalar Multiplication:** Multiply each block by the scalar.
- **Matrix Multiplication:** To multiply two partitioned matrices $A$ and $B$, the *column* partition of $A$ must match the *row* partition of $B$.
- **Transpose:**
$$
M = \begin{pmatrix}A & B \\C & D\end{pmatrix},\ M^T = \begin{pmatrix}A^T & C^T \\B^T & D^T\end{pmatrix}
$$
- **[[Determinant]]:** $A$, $D$ are square matrices
$$
\det(M) = \begin{cases}
  \det(A)\det(D - C A^{-1} B), & \text{if } |A| \neq 0 \\
  \det(D)\det(A - B D^{-1} C), & \text{if } |D| \neq 0 \\
  \det(A)\det(D), & \text{if } B = 0 \text{ or } C = 0
\end{cases}
$$
#probability

* **Sample space** $\Omega$: set of all outcomes. **Event**: a subset of $\Omega$.
* **Axioms (Kolmogorov)**: (1) $\mathbb{P}(A) \ge 0$; (2) $\mathbb{P}(\Omega) = 1$; (3) for pairwise disjoint $A_1, A_2, \dots$, $\mathbb{P}(\bigcup A_i) = \sum \mathbb{P}(A_i)$.
* **Equally likely outcomes**: $\mathbb{P}(A) = |A|/|\Omega|$.

**Consequences:**

* $\mathbb{P}(A^c) = 1 - \mathbb{P}(A)$; $\mathbb{P}(\emptyset) = 0$; $A \subseteq B \Rightarrow \mathbb{P}(A) \le \mathbb{P}(B)$.
* $\mathbb{P}(A \cup B) = \mathbb{P}(A) + \mathbb{P}(B) - \mathbb{P}(A \cap B)$.
* Union bound: $\mathbb{P}(\bigcup A_i) \le \sum \mathbb{P}(A_i)$.
* De Morgan: $(A \cup B)^c = A^c \cap B^c$.

* Three events: $\mathbb{P}(A \cup B \cup C) = \mathbb{P}(A) + \mathbb{P}(B) + \mathbb{P}(C) - \mathbb{P}(A \cap B) - \mathbb{P}(B \cap C) - \mathbb{P}(A \cap C) + \mathbb{P}(A \cap B \cap C)$.
* Intersection bound: $\mathbb{P}(E \cap F \cap G) \le \min\{\mathbb{P}E, \mathbb{P}F, \mathbb{P}G\}$.
* Splitting on $G$: $\mathbb{P}(E \mid F) = \mathbb{P}(E \cap G \mid F) + \mathbb{P}(E \cap G^c \mid F)$.
* If $\mathbb{P}(B) = x$ and $A$ is $k$ times *as* likely as $B$, then $\mathbb{P}(A) = kx$ (“$k$ times *more* than”, read additively, gives $kx + x$).

# Mutually Exclusive vs. Independent

| | Mutually exclusive | Independent |
| :--- | :--- | :--- |
| Definition | $A \cap B = \emptyset$, i.e. $\mathbb{P}(A \cap B) = 0$ | $\mathbb{P}(A \cap B) = \mathbb{P}(A)\mathbb{P}(B)$ |
| Meaning | cannot both occur | occurrence of one does not change the other’s probability |
| Union | $\mathbb{P}(A) + \mathbb{P}(B)$ | $\mathbb{P}(A) + \mathbb{P}(B) - \mathbb{P}(A)\mathbb{P}(B)$ |

> * Two events with positive probabilities that are mutually exclusive are **never** independent (since $\mathbb{P}(A \cap B) = 0 \ne \mathbb{P}(A)\mathbb{P}(B)$).
> * If $A \perp\!\!\!\perp B$ then $A \perp\!\!\!\perp B^c$, $A^c \perp\!\!\!\perp B$, $A^c \perp\!\!\!\perp B^c$.
> * **Pairwise** independence does not imply **mutual** independence; mutual independence requires the product rule for every sub-collection.
> * $\mathbb{P}(\text{at least one}) = 1 - \prod (1 - p_i)$ for independent events.

**Exhaustive events:** $E_1 \cup E_2 \cup \cdots \cup E_n = \Omega$ (for example, $A \cup A^c = \Omega$). Events that are both mutually exclusive and exhaustive form a **partition**.

**Three independent events:** $A, B, C$ are mutually independent only if all four hold:

$$\mathbb{P}(AB) = \mathbb{P}A\,\mathbb{P}B, \quad \mathbb{P}(BC) = \mathbb{P}B\,\mathbb{P}C, \quad \mathbb{P}(AC) = \mathbb{P}A\,\mathbb{P}C, \quad \mathbb{P}(ABC) = \mathbb{P}A\,\mathbb{P}B\,\mathbb{P}C.$$

If $A \perp\!\!\!\perp B$ with $\mathbb{P}(A) > 0$, then $\mathbb{P}(B \mid A) = \mathbb{P}(B)$.

---
title: Aflevering 4
publish: true
authors: Iros, Josefine & Mohammed
tags:
  - aflevering
  - diskret-matematik
---

# Aflevering 4

By Iros, Josefine & Mohammed. Textbook: Rosen, Discrete Mathematics and Its Applications, 8th edition.

## Opgave A: union of four sets

> Do Exercise 18 in Section 8.5.
>
> Exercise 18 in the book: How many elements are in the union of four sets if each of the sets has 100 elements, each pair of the sets shares 50 elements, each three of the sets share 25 elements, and there are 5 elements in all four sets?

Inclusion and exclusion for four sets:

$$|A_1 \cup A_2 \cup A_3 \cup A_4| = \sum |A_i| - \sum |A_i \cap A_j| + \sum |A_i \cap A_j \cap A_k| - |A_1 \cap A_2 \cap A_3 \cap A_4|.$$

There are 4 single sets, $\binom{4}{2}=6$ pairs, $\binom{4}{3}=4$ triples and 1 quadruple, each of equal size within its group:

$$= 4(100) - 6(50) + 4(25) - 1(5) = 400 - 300 + 100 - 5 = 195.$$

**Answer: 195.**

---

## Opgave B: probability of a union of four events, no three at once

> Do Exercise 28 in Section 8.5.
>
> Exercise 28 in the book: Find a formula for the probability of the union of four events in a sample space if no three of them can occur at the same time.

"No three at once" means every intersection of three (and so of four) events has probability 0. In the inclusion-exclusion formula for probabilities,

$$p(A_1 \cup A_2 \cup A_3 \cup A_4) = \sum p(A_i) - \sum p(A_i \cap A_j) + \sum p(A_i \cap A_j \cap A_k) - p(A_1 \cap A_2 \cap A_3 \cap A_4),$$

the last two sums vanish, leaving

$$p(A_1 \cup A_2 \cup A_3 \cup A_4) = \sum_{i} p(A_i) - \sum_{i<j} p(A_i \cap A_j),$$

that is

$$p(A_1)+p(A_2)+p(A_3)+p(A_4) - p(A_1\cap A_2) - p(A_1\cap A_3) - p(A_1\cap A_4) - p(A_2\cap A_3) - p(A_2\cap A_4) - p(A_3\cap A_4).$$

Four single terms and six pairwise terms, which is $\binom{4}{1}$ and $\binom{4}{2}$.

---

## Opgave C: derangements of {1,...,6} ending with 1, 2, 3

> Do Exercise 26 in Section 8.6.
>
> Exercise 26 in the book: How many derangements of $\{1,2,3,4,5,6\}$ end with the integers 1, 2, and 3, in some order?

"Ends with 1, 2, 3 in some order" means positions 4, 5, 6 hold the values $\{1,2,3\}$, so positions 1, 2, 3 must hold the remaining values $\{4,5,6\}$.

Check the derangement condition (no value in its own position):

- Values 1, 2, 3 sit in positions 4, 5, 6, so none lands in its own position (positions 1, 2, 3).
- Values 4, 5, 6 sit in positions 1, 2, 3, so none lands in its own position (positions 4, 5, 6).

So every arrangement of this shape is automatically a derangement, with no extra restriction. The count is the independent orderings of the two halves:

$$3! \times 3! = 6 \times 6 = 36.$$

Compare with Exercise 25 (begins with 1, 2, 3): there those values sit in positions 1, 2, 3, so that block must itself be deranged, giving $D_3 \cdot D_3 = 2 \cdot 2 = 4$. Ending with them removes that restriction.

**Answer: 36.**

---

## Opgave D: every equivalence relation comes from a function

> Do Exercise 10 in Section 9.5.
>
> Exercise 10 in the book: Suppose that $A$ is a nonempty set and $R$ is an equivalence relation on $A$. Show that there is a function $f$ with $A$ as its domain such that $(x,y) \in R$ if and only if $f(x) = f(y)$.

Define $f(x) = [x]$, the equivalence class of $x$ under $R$, so $f$ maps $A$ into the set of equivalence classes $A/R$.

- If $(x,y) \in R$, then $x$ and $y$ lie in the same class, so $[x] = [y]$, that is $f(x) = f(y)$.
- If $f(x) = f(y)$, then $[x] = [y]$. Since $R$ is reflexive, $x \in [x] = [y]$, so $x$ is related to $y$, that is $(x,y) \in R$.

Both directions hold, so $(x,y) \in R$ if and only if $f(x) = f(y)$. $\blacksquare$

This is the converse of Exercise 9, which starts from a function and builds a relation. Here we start from the relation and recover a function.

---

## Opgave E: strings equal up to case

> Do Exercise 14 in Section 9.5.
>
> Exercise 14 in the book: Let $R$ be the relation consisting of all pairs $(x,y)$ such that $x$ and $y$ are strings of uppercase and lowercase English letters with the property that for every positive integer $n$, the $n$th characters in $x$ and $y$ are the same letter, either uppercase or lowercase. Show that $R$ is an equivalence relation.

The condition forces $x$ and $y$ to have the same length, since otherwise some position would have a character on one side only and no letter to match on the other.

Make the relation concrete: for a string $s$, let $g(s)$ be the same string with every letter written in lowercase. Then

$$x \mathrel{R} y \iff g(x) = g(y),$$

because matching letter by letter while ignoring case is the same as matching after lowercasing both strings.

Equality of strings is an equivalence relation, and this carries straight over:

- **Reflexive:** $g(x) = g(x)$, so $x \mathrel{R} x$.
- **Symmetric:** if $g(x) = g(y)$ then $g(y) = g(x)$, so $y \mathrel{R} x$.
- **Transitive:** if $g(x) = g(y)$ and $g(y) = g(z)$ then $g(x) = g(z)$, so $x \mathrel{R} z$.

Therefore $R$ is an equivalence relation. $\blacksquare$

---

## Opgave F: which relations on people are posets

> Do Exercise 4 in Section 9.6.
>
> Exercise 4 in the book: Is $(S, R)$ a poset if $S$ is the set of all people in the world and $(a,b) \in R$, where $a$ and $b$ are people, if a) $a$ is no shorter than $b$? b) $a$ weighs more than $b$? c) $a = b$ or $a$ is a descendant of $b$? d) $a$ and $b$ do not have a common friend?

A poset needs three properties: reflexive, antisymmetric and transitive.

**a) $a$ is no shorter than $b$** (height of $a$ is at least height of $b$). Reflexive (equal height) and transitive (a chain of "at least" stays "at least"), but **not antisymmetric**: two different people of the same height give $a \mathrel{R} b$ and $b \mathrel{R} a$ while $a \neq b$. **Not a poset.**

**b) $a$ weighs more than $b$** (strict). **Not reflexive**, since nobody weighs more than themselves. **Not a poset.**

**c) $a = b$ or $a$ is a descendant of $b$.** Reflexive by the $a = b$ case. Antisymmetric: if $a \neq b$, then $a \mathrel{R} b$ and $b \mathrel{R} a$ would make each a descendant of the other, which is impossible, so both hold only when $a = b$. Transitive: a descendant of a descendant is still a descendant. **This is a poset.**

**d) $a$ and $b$ do not have a common friend.** **Not reflexive**, since anyone with at least one friend shares that friend with themselves, so $a \mathrel{R} a$ fails for them. (It is also symmetric, so antisymmetry fails for distinct people with no friend in common.) **Not a poset.**

**Only (c) is a poset.**

---

## Opgave G: a distinct winning player each day

> Do Exercise 32 in Section 10.2.
>
> Exercise 32 in the book: Suppose that $2n$ tennis players compete in a round-robin tournament. Every player has exactly one match with every other player during $2n - 1$ consecutive days. Every match has a winner and a loser. Show that it is possible to select a winning player each day without selecting the same player twice.

Model this as a bipartite graph. One side is the set of days $X$ with $|X| = 2n - 1$, the other side is the set of players $Y$ with $|Y| = 2n$. Join a day $x$ to a player $y$ when $y$ won a match on day $x$. Selecting a distinct winner for each day is a matching that covers all of $X$, so by Hall's theorem it exists exactly when

$$|N(W)| \geq |W| \quad \text{for every } W \subseteq X,$$

where $N(W)$ is the set of players that won on at least one day in $W$.

**Claim.** Hall's condition holds for every set of days $W$.

**Proof.** Let $W \subseteq X$ with $|W| = k$. Let $L = Y \setminus N(W)$ be the players that never won on any day in $W$. Since $N(W) \subseteq Y$ and $|Y| = 2n$,

$$|N(W)| = 2n - |L|,$$

so proving $|N(W)| \geq k$ is the same as proving $|L| \leq 2n - k$.

Count the matches played between two members of $L$. Every pair of players meets exactly once, so each player in $L$ plays every other player in $L$, that is $|L| - 1$ matches against opponents inside $L$.

None of those matches is on a day in $W$. If two players of $L$ met on a day in $W$, the winner of that match won on a day in $W$, so that winner would be in $N(W)$, contradicting both players being in $L$. So every match between two $L$ players falls on a day outside $W$.

There are $2n - 1$ days in total and $k$ of them lie in $W$, which leaves $2n - 1 - k$ days outside $W$. A player plays at most one match per day, so a player in $L$ plays at most $2n - 1 - k$ matches outside $W$, and so meets at most $2n - 1 - k$ opponents from $L$. Each $L$ player meets all $|L| - 1$ of the others, so

$$|L| - 1 \leq 2n - 1 - k \implies |L| \leq 2n - k.$$

Hence

$$|N(W)| = 2n - |L| \geq 2n - (2n - k) = k.$$

Hall's condition holds for every $W \subseteq X$, so by Hall's theorem a distinct daily winner can be selected. $\blacksquare$

---

## Opgave H: paths between adjacent vertices in K(3,3)

> Do Exercise 24 in Section 10.4. (Only for groups of size 3.)
>
> Exercise 24 in the book: Find the number of paths of length $n$ between any two adjacent vertices in $K_{3,3}$ for the values of $n$ in Exercise 19 (that is $n = 2, 3, 4, 5$).

By the theorem on adjacency matrices, the number of paths of length $n$ from $v_i$ to $v_j$ (paths that may reuse edges and vertices, that is walks) equals the $(i,j)$ entry of $A^n$, where $A$ is the adjacency matrix.

$K_{3,3}$ is bipartite with two parts of size 3. In block form

$$A = \begin{pmatrix} 0 & J \\ J & 0 \end{pmatrix},$$

where $J$ is the $3 \times 3$ all-ones matrix and $J^2 = 3J$. Then

$$A^2 = \begin{pmatrix} 3J & 0 \\ 0 & 3J \end{pmatrix}, \quad A^3 = \begin{pmatrix} 0 & 9J \\ 9J & 0 \end{pmatrix}, \quad A^4 = \begin{pmatrix} 27J & 0 \\ 0 & 27J \end{pmatrix}, \quad A^5 = \begin{pmatrix} 0 & 81J \\ 81J & 0 \end{pmatrix}.$$

Two adjacent vertices lie in different parts, so the entry we want is in an off-diagonal block:

| $n$ | number of paths |
|---|---|
| 2 | 0 |
| 3 | 9 |
| 4 | 0 |
| 5 | 81 |

A walk between vertices in different parts of a bipartite graph must have odd length, so even $n$ gives 0. Direct count for $n = 3$: a walk from $a_1$ to $b_1$ has the form $a_1, b, a, b_1$ with 3 choices for the middle $b$ vertex and 3 for the middle $a$ vertex, so $3 \cdot 3 = 9$. For $n = 5$ the same reasoning gives $3^4 = 81$.

**Answer: 0, 9, 0, 81 for $n = 2, 3, 4, 5$.**

# Lean4Human publication

**Status: preparing**

The portal freezes the statement below and registers the exact [Lean target](../../targets/proposition/Target.lean). The [Mathesis worksheet](../../PROPOSITION.md) describes source review and admission.

## Title

    Does the progression-free guarantee approach the interval maximum at every fixed length?

## Original statement

    Let $N$ be a positive integer and $k\ge 3$ an integer. A nontrivial $k$-term arithmetic progression has the form $a,a+d,\ldots,a+(k-1)d$ with integers $a$ and $d>0$. Let $R_k(N)$ be the maximum size of a subset of $\{1,\ldots,N\}$ containing no such progression. Let $G_k(N)$ be the largest integer $m$ such that every set of $N$ distinct integers contains a subset of size at least $m$ with no such progression.
    
    Erdős uses the least cardinality forcing a progression in the interval, which equals $R_k(N)+1$. Is the following limit equal to one for every fixed integer $k\ge 3$?
    
    $$\lim_{N\to\infty}\frac{G_k(N)}{R_k(N)+1}=1$$

## Source or original work

    Paul Erdős, Problems and results in combinatorial number theory, 1975, Section IV(ii), printed page 307.

## Definitions and assumptions

    Take the ratio in the real numbers. The size $N$ tends to infinity through the positive integers for each fixed $k\ge 3$.

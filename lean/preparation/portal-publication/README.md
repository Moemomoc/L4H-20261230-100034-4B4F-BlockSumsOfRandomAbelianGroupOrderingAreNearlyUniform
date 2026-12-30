# Lean4Human publication

**Status: preparing**

The portal freezes the statement below and registers the exact [Lean target](../../targets/proposition/Target.lean). The [Mathesis worksheet](../../PROPOSITION.md) describes source review and admission.

## Title

    Near uniformity of prescribed block sums in a random ordering of a finite abelian group

## Original statement

    Let $G$ be a finite abelian group of order $n$ and let $x_1,\dots,x_n$ be a uniformly random ordering of its elements. Split the positions $1,\dots,n$ into $r+1$ nonempty blocks $B_0,\dots,B_r$ of sizes $b_0,\dots,b_r$, put $U_i=\sum_{j\in B_i}x_j$ and let $R$ be a block of largest size. Suppose $n\ge 8$ and let $m=\min\left(\min_i b_i,\lfloor n/8\rfloor\right)$. Then for all targets $u_i\in G$, $$\left|\mathbb{P}\left(U_i=u_i\text{ for all }i\ne R\right)-n^{-r}\right|\le\left(\frac34\right)^{m}.$$

## Source or original work

    Weiming Kong states this as the second inequality of Lemma 1 in a 2026 arXiv preprint on Lev's conjecture and proves it by Fourier inversion, pairing positions of a block with positions of the largest block.

## Definitions and assumptions

    The blocks are arbitrary nonempty sets of positions that together contain every position exactly once. They need not be intervals. No condition is imposed on the targets and no restriction is placed on the orders of the elements of the group.

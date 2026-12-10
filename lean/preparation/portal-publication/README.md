# Lean4Human publication

**Status: preparing**

The portal freezes the statement below and registers the exact [Lean target](../../targets/proposition/Target.lean). The [Mathesis worksheet](../../PROPOSITION.md) describes source review and admission.

## Title

    Hanna’s modulo 3 conjecture for OEIS A395833

## Original statement

    Let $A(x)=\sum_{j\ge 0}a(j)x^j\in\mathbb{Z}[[x]]$ satisfy $a(0)=a(1)=1$ and the following coefficient identity for every integer $n>1$.
    
    $$[x^n]A\!\left(\frac{x}{A(x)^{2n-1}}\right)=0.$$
    
    Prove that $a(n)\equiv 0\pmod{3}$ for every integer $n\ge 2$.

## Source or original work

    Paul D. Hanna, The On-Line Encyclopedia of Integer Sequences, entry A395833 (7 May 2026). A395833, COMMENTS, second entry, “Conjecture: a(n) == 0 (mod 3) for n >= 2.” The NAME gives the generating equation. OFFSET and EXAMPLE give the starting index and normalization.

## Definitions and assumptions

    The normalization $a(0)=1$ makes $A(x)$ invertible in $\mathbb{Z}[[x]]$. The inner series $x/A(x)^{2n-1}$ has zero constant term, so the formal substitution is defined.

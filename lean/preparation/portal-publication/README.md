# Lean4Human publication

**Status: preparing**

The portal freezes the statement below and registers the exact [Lean target](../../targets/proposition/Target.lean). The [Mathesis worksheet](../../PROPOSITION.md) describes source review and admission.

## Title

    Uniform estimates for square packing vacancies

## Original statement

    Uniformly for $0\le t\le c$, let $p_t\in(0,1]$ solve $p_t+tp_t^4=1$. For $|U|\le3$ and $v\notin U$, $P_{t,U}(v)=p_t+O(\log d/d)$. For $1\le|S|\le4$, $I_S(t)/I_\varnothing(t)=p_t^{|S|}+O(\log d/d)$.

## Source or original work

    Guo, Kuang and Wang give the proof in the cited edition.

## Definitions and assumptions

    A subcube of the binary cube fixes some coordinates. Its dimension counts the free coordinates. Put $n=2^{d-1}$. Write $f_D(d)$ for the number of partitions with dimensions in $D$, a single index for one allowed dimension and no index for unrestricted dimensions. $p=\sqrt3-1$, $\alpha=(1-p)/2$, $\gamma=-\log p-\alpha$, $a=n(\log d-1+\gamma)$. For $d\ge2$, put $D=\binom d2$ and $0\le t\le c=(1-p)/p^4$. Sample disjoint square families $B$ proportionally to weight $(t/D)^{|B|}$. Write $I_U(t)$ for the total weight avoiding $U$ and $P_{t,U}(v)=I_{U\cup\{v\}}(t)/I_U(t)$.

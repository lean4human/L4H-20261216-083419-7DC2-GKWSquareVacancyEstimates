# Uniform estimates for square packing vacancies

## Original statement

Uniformly for $0\le t\le c$, let $p_t\in(0,1]$ solve $p_t+tp_t^4=1$. For $|U|\le3$ and $v\notin U$, $P_{t,U}(v)=p_t+O(\log d/d)$. For $1\le|S|\le4$, $I_S(t)/I_\varnothing(t)=p_t^{|S|}+O(\log d/d)$.

## Source or original work

Guo, Kuang and Wang give the proof in the cited edition.

## Definitions and assumptions

A subcube of the binary cube fixes some coordinates. Its dimension counts the free coordinates. Put $n=2^{d-1}$. Write $f_D(d)$ for the number of partitions with dimensions in $D$, a single index for one allowed dimension and no index for unrestricted dimensions. $p=\sqrt3-1$, $\alpha=(1-p)/2$, $\gamma=-\log p-\alpha$, $a=n(\log d-1+\gamma)$. For $d\ge2$, put $D=\binom d2$ and $0\le t\le c=(1-p)/p^4$. Sample disjoint square families $B$ proportionally to weight $(t/D)^{|B|}$. Write $I_U(t)$ for the total weight avoiding $U$ and $P_{t,U}(v)=I_{U\cup\{v\}}(t)/I_U(t)$.

[Portal preparation and Lean input](lean/preparation/portal-publication/README.md)

## Original paper

On some problems of subcube partitions

https://arxiv.org/pdf/2612.06977v1

File SHA-256: 7910b2d62731cc1805027b4c153c29045c5f75af0f08e5a6210fd5f400b5b1cb

p. 12, Lemma 4.2

Lemma 4.2 . Uniformly for all t\in[0,c] , all sets U with |U|\leq 3 , and all vertices v\notin U , we have P_{t,U}(v)=p(t)+O(\log d/d). (4.2) Thus for every subset S\subseteq V(Q_{d}) with 1\leq|S|\leq 4 , \mathbb{P}_{t}(\text{all vertices in }S\text{ are uncovered})=p(t)^{|S|}+O(\log d/d). (4.3)

# Exact two-point sharpness calculation

Let the importance weight equal \(a\) with probability \(p\) and \(b\) with
probability \(q=1-p\), where \(0<a<b\). Let

\[
m_a=E[f(X)\mid W=a],\qquad m_b=E[f(X)\mid W=b].
\]

For one candidate,

\[
A_1=E[\widehat\Pi_1(f)]=p m_a+q m_b.
\]

For two candidates, the equal-weight pools contribute \(p^2m_a\) and
\(q^2m_b\). A mixed pool occurs with probability \(2pq\) and contributes

\[
\frac{a m_a+b m_b}{a+b}.
\]

Therefore

\[
\begin{aligned}
A_2-A_1
&=p^2m_a+q^2m_b
+2pq\frac{am_a+bm_b}{a+b}
-pm_a-qm_b\\
&=\frac{pq(b-a)(m_b-m_a)}{a+b}.
\end{aligned}
\]

Thus increasing conditional mean produces upward movement, decreasing
conditional mean produces downward movement, and a distribution-free
directional claim for arbitrary integrands is impossible.

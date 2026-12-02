# Lecture 4 · Hermitian 矩阵与特征值界

本讲有 4 条 DEF。另有 4 条只标 RESULT 的条目和 19 条附英文证明的条目。讲义的 Lemma 4.13 分为四小项。

## 定义 {#definitions}

<details class="contents"><summary>定义目录（4）</summary><div class="topic-links"><a href="#def-1">Definition 4.1 · 实对称矩阵与 Hermitian 矩阵</a> <a href="#def-2">Definition 4.2 · 半正定与正定</a> <a href="#def-3">Definition 4.3 · Loewner 偏序</a> <a href="#def-4">Definition 4.4 · Rayleigh 商</a></div></details>

### Definition 4.1 · 实对称矩阵与 Hermitian 矩阵 {#def-1}

**DEF** · 讲义 45 页 / PDF 1

实方阵 $A$ 满足 $A^T=A$。复对称也指 $A^T=A$，但与 Hermitian 有区别。

**Symmetric matrix.** A real square matrix $A\in M_n(\mathbb R)$ is symmetric if $A^T=A$. The term complex symmetric refers to the same transpose identity for a complex matrix and does not mean Hermitian.

$A\in M_n(\mathbb C)$ 且 $A^*=A$；$H_n=\{A:A^*=A\}$。$A^*$ 是共轭转置。实矩阵时 Hermitian 与对称一致。

**Hermitian matrix.** A complex square matrix $A\in M_n(\mathbb C)$ is Hermitian if $A^*=A$, where $A^*$ denotes the conjugate transpose.

**Space of Hermitian matrices.** We write $H_n=\{A\in M_n(\mathbb C):A^*=A\}$.

### Definition 4.2 · 半正定与正定 {#def-2}

**DEF** · 讲义 46 页 / PDF 2

$A\in H_n$ 且 $x^*Ax\ge0$ 对所有 $x\in\mathbb C^n$ 成立，写作 $A\succeq0$；实对称时可只测试实向量。

**Positive semidefinite matrix.** A Hermitian matrix $A\in H_n$ is positive semidefinite, abbreviated PSD and written $A\succeq0$, if $x^*Ax\ge0$ for every $x\in\mathbb C^n$. For a real symmetric matrix, it is enough to test all $x\in\mathbb R^n$.

$A\in H_n$ 且 $x^*Ax>0$ 对所有非零 $x\in\mathbb C^n$ 成立，写作 $A\succ0$。

**Positive definite matrix.** A Hermitian matrix $A\in H_n$ is positive definite, abbreviated PD and written $A\succ0$, if $x^*Ax>0$ for every nonzero $x\in\mathbb C^n$. For a real symmetric matrix, it is enough to test nonzero real vectors.

### Definition 4.3 · Loewner 偏序 {#def-3}

**DEF** · 讲义 49 页 / PDF 5

对 $A,B\in H_n$，$A\succeq B\iff A-B\succeq0\iff\forall x:x^*Ax\ge x^*Bx$；$A\succ B\iff A-B\succ0$。相反方向写 $\preceq,\prec$，并非逐元素序。

**Loewner order.** For $A,B\in H_n$, write $A\succeq B$ if $A-B\succeq0$, equivalently if $x^*Ax\ge x^*Bx$ for every $x\in\mathbb C^n$. Write $A\succ B$ if $A-B\succ0$, equivalently if $x^*Ax>x^*Bx$ for every nonzero $x$. The reverse relations are denoted by $\preceq$ and $\prec$.

### Definition 4.4 · Rayleigh 商 {#def-4}

**DEF** · 讲义 49 页 / PDF 5

$A\in H_n,x\ne0$，$R_A(x)=x^*Ax/(x^*x)$，为实数；非零标量缩放不改变值。

**Rayleigh quotient.** For $A\in H_n$ and $x\in\mathbb C^n\setminus\{0\}$, the Rayleigh quotient is $R_A(x)=\frac{x^*Ax}{x^*x}$. It is real-valued and satisfies $R_A(cx)=R_A(x)$ for every nonzero scalar $c$.

## 结论 {#results}

<details class="contents"><summary>结论目录（4）</summary><div class="topic-links"><a href="#r4-29">Corollary 4.20 · Hermitian 特征值绝对扰动界</a> <a href="#r4-31">Proposition 4.22 · 正负秩一交错</a> <a href="#r4-32">Corollary 4.23 · 秩至多 r 的位置界</a> <a href="#ky-fan">Theorem 4.27 · Ky Fan 最大值原理</a></div></details>

### Corollary 4.20 · Hermitian 特征值绝对扰动界 {#r4-29}

**RESULT** · 讲义 51 页 / PDF 7

对任意 $A,E\in H_n$ 和每个 $k\in[n]$，$|\lambda_k(A+E)-\lambda_k(A)|\le\|E\|_2$。此处按升序、含重数编号，不要求特征值互异。

### Proposition 4.22 · 正负秩一交错 {#r4-31}

**RESULT** · 讲义 51 页 / PDF 7

设 $A\in H_n$，$z\in\mathbb C^n$。则

$$
\forall k\in\{1,\ldots,n-1\}:\lambda_k(A)\le\lambda_k(A+zz^*)\le\lambda_{k+1}(A)
$$

$$
\forall k\in\{2,\ldots,n\}:\lambda_{k-1}(A)\le\lambda_k(A-zz^*)\le\lambda_k(A)
$$

另外，$\lambda_n(A)\le\lambda_n(A+zz^*)$，$\lambda_1(A-zz^*)\le\lambda_1(A)$。

### Corollary 4.23 · 秩至多 r 的位置界 {#r4-32}

**RESULT** · 讲义 51 页 / PDF 7

设 $A,B\in H_n$，$r\in\{0,\ldots,n-1\}$，$\operatorname{rank}B\le r$。则

$$
\forall k\in\{r+1,\ldots,n\}:\lambda_{k-r}(A)\le\lambda_k(A+B)
$$

$$
\forall k\in\{1,\ldots,n-r\}:\lambda_k(A+B)\le\lambda_{k+r}(A)
$$

### Theorem 4.27 · Ky Fan 最大值原理 {#ky-fan}

**RESULT** · 讲义 52–53 页 / PDF 8–9

设 $A=A^*$，特征值按升序排列，$1\le \ell\le n$。在所有具有 $\ell$ 个标准正交列的矩阵中，

$$
\max_{W^*W=I_\ell}\operatorname{tr}(W^*AW)
=\sum_{i=n-\ell+1}^n\lambda_i(A).
$$

取 $W$ 的列为对应最大 $\ell$ 个特征值的标准正交特征向量即可达到最大值。

## 结论与英文证明 {#proofs}

<details class="contents"><summary>结论与英文证明目录（19）</summary><div class="topic-links"><a href="#r4-02">Proposition 4.1 · 特征值为实</a> <a href="#r4-03">Proposition 4.2 · 不同特征空间正交</a> <a href="#r4-04">Theorem 4.3 · 谱定理</a> <a href="#r4-09">Proposition 4.6 · 正定性四项谱刻画</a> <a href="#r4-10">Proposition 4.7 · Gram 矩阵</a> <a href="#r4-11">Proposition 4.8 · 主子矩阵继承正定性</a> <a href="#r4-13">Proposition 4.10 · 交换当且仅当同时对角化</a> <a href="#r4-14">Theorem 4.11 · PSD 根存在唯一</a> <a href="#r4-16">Lemma 4.13(1) · Loewner 是偏序</a> <a href="#r4-17">Lemma 4.13(2) · 缩放与加法保序</a> <a href="#r4-18">Lemma 4.13(3) · 合同保序</a> <a href="#r4-19">Lemma 4.13(4) · 取逆反序</a> <a href="#r4-21">Theorem 4.14 · Rayleigh–Ritz 与等号</a> <a href="#r4-23">Proposition 4.15 · 范数、序界与条件数</a> <a href="#r4-24">Lemma 4.16 · 交集维数下界</a> <a href="#r4-25">Theorem 4.17 · Courant–Fischer</a> <a href="#r4-27">Theorem 4.18 · Weyl 简单上下界</a> <a href="#r4-28">Corollary 4.19 · Loewner 推出特征值单调</a> <a href="#r4-33">Lemma 4.24 · 正交投影所有性质</a></div></details>

### Proposition 4.1 · 特征值为实 {#r4-02}

**RESULT + PROOF** · 讲义 45 页 / PDF 1

对任意 $A\in H_n$，$\operatorname{Sp}(A)\subseteq\mathbb R$；即

$$
Av=\lambda v,\ v\in\mathbb C^n\setminus\{0\}\Rightarrow\lambda\in\mathbb R
$$

**Proof.** Let $Av=\lambda v$ with $v\ne0$. Since $A=A^*$, the scalar $v^*Av$ equals its conjugate. Thus $\lambda=v^*Av/(v^*v)$ is real. ∎

### Proposition 4.2 · 不同特征空间正交 {#r4-03}

**RESULT + PROOF** · 讲义 45 页 / PDF 1

设 $A\in H_n$，$\lambda,\mu\in\operatorname{Sp}(A)$ 且 $\lambda\ne\mu$。则 $E_\lambda\perp E_\mu$；即

$$
\forall u\in\ker(A-\lambda I)\ \forall v\in\ker(A-\mu I):u^*v=0
$$

**Proof.** Let $Au=\lambda u$ and $Av=\mu v$. By Hermitian symmetry and reality of the eigenvalues, $\mu u^*v=u^*Av=(Au)^*v=\lambda u^*v$. Since $\mu\ne\lambda$, $u^*v=0$. ∎

### Theorem 4.3 · 谱定理 {#r4-04}

**RESULT + PROOF** · 讲义 45 页 / PDF 1

对每个 $A\in H_n$，存在 $U\in M_n(\mathbb C)$ 和 $\lambda_1,\ldots,\lambda_n\in\mathbb R$，使 $U^*U=UU^*=I_n$，$A=U\operatorname{Diag}(\lambda_1,\ldots,\lambda_n)U^*$。若 $A\in M_n(\mathbb R)$ 且 $A^T=A$，可取 $U\in M_n(\mathbb R)$、$U^TU=I_n$。

**Proof.** In a Schur form $T=U^*AU$, the triangular matrix $T$ is also Hermitian. Thus its strictly upper triangular entries are conjugates of zeros below the diagonal, so it is real diagonal. For a real symmetric matrix all eigenvalues are real by Proposition 4.1, hence the characteristic polynomial splits over the reals. Real orthogonal Schur triangularization then gives a real orthogonal diagonalization. ∎

### Proposition 4.6 · 正定性四项谱刻画 {#r4-09}

**RESULT + PROOF** · 讲义 46 页 / PDF 2

设 $A\in H_n$，特征值为 $\lambda_i(A)$。则 $A\succeq0\iff\forall i:\lambda_i(A)\ge0$，$A\succ0\iff\forall i:\lambda_i(A)>0$。若 $A\succeq0$，则 $\forall x:x^*Ax=0\iff Ax=0$；若 $A\succ0$，则 $\det A\ne0$ 且 $A^{-1}\succ0$。

**Proof.** Write $A=U\operatorname{diag}(\lambda_i)U^*$ and $y=U^*x$. Then $x^*Ax=\sum_i\lambda_i|y_i|^2$. Testing each eigenvector proves necessity of the sign conditions, and the sum proves sufficiency. When all $\lambda_i\ge0$, this sum vanishes exactly when $\lambda_i y_i=0$ for every $i$, equivalently $Ax=0$. If all $\lambda_i>0$, $A$ is invertible and the eigenvalues of its Hermitian inverse are $1/\lambda_i>0$. ∎

### Proposition 4.7 · Gram 矩阵 {#r4-10}

**RESULT + PROOF** · 讲义 46 页 / PDF 2

对任意 $B\in\mathbb C^{m\times n}$，$B^*B\succeq0$，$\ker(B^*B)=\ker B$，$B^*B\succ0\iff\operatorname{rank}B=n$；并且 $BB^*\succeq0$，$\ker(BB^*)=\ker B^*$。

**Proof.** For any $x$, $x^*B^*Bx=\|Bx\|_2^2\ge0$. Thus $B^*B$ is Hermitian positive semidefinite. If $B^*Bx=0$, this equality gives $Bx=0$. The reverse inclusion is immediate. Hence $B^*B$ is positive definite exactly when $B$ has trivial kernel, equivalently full column rank. Apply the same reasoning to $B^*$ for $BB^*$. ∎

### Proposition 4.8 · 主子矩阵继承正定性 {#r4-11}

**RESULT + PROOF** · 讲义 47 页 / PDF 3

设 $A\in H_n$，$\varnothing\ne I\subseteq[n]$，$A_I=(A_{ij})_{i,j\in I}$。则 $A\succeq0\Rightarrow A_I\succeq0$，$A\succ0\Rightarrow A_I\succ0$。

**Proof.** Extend a vector $y$ indexed by $I$ to $x\in\mathbb C^n$ by zeros off $I$. Then $y^*A_Iy=x^*Ax$. This is nonnegative when $A\succeq0$, and is strictly positive for $y\ne0$ when $A\succ0$, since then $x\ne0$. ∎

### Proposition 4.10 · 交换当且仅当同时对角化 {#r4-13}

**RESULT + PROOF** · 讲义 47–48 页 / PDF 3–4

设 $A,B\in H_n$。则

$$
AB=BA\iff\exists U\in M_n(\mathbb C):U^*U=I_n,\ U^*AU\text{ 与 }U^*BU\text{ 均为对角矩阵}
$$

若 $A,B$ 为实对称矩阵，可取 $U$ 为实正交矩阵。

**Proof.** Simultaneous diagonalization implies commutation because diagonal matrices commute. Conversely, if $AB=BA$ and $Av=\lambda v$, then $A(Bv)=\lambda Bv$. Thus each eigenspace of $A$ is invariant under $B$. The restriction of $B$ to each such space is Hermitian and has an orthonormal eigenbasis. Combining these bases gives a common orthonormal eigenbasis. The real symmetric case uses real orthonormal bases throughout. ∎

### Theorem 4.11 · PSD 根存在唯一 {#r4-14}

**RESULT + PROOF** · 讲义 48 页 / PDF 4

设 $A\in H_n$、$A\succeq0$，$k\ge1$ 为整数。则 $\exists! B\in H_n:B\succeq0,\ B^k=A$。若 $A=U\operatorname{Diag}(\lambda_i)U^*$，则该矩阵为 $A^{1/k}=U\operatorname{Diag}(\lambda_i^{1/k})U^*$。若 $A$ 实对称，则 $A^{1/k}$ 实对称；若 $A\succ0$，则 $A^{1/k}\succ0$。唯一性仅在 $B\succeq0$ 类中断言。

**Proof.** Spectrally decompose $A=U\operatorname{diag}(\lambda_i)U^*$ and replace each $\lambda_i$ by its nonnegative $k$th root. The resulting matrix is PSD and has $k$th power $A$. If another PSD matrix $C$ satisfies $C^k=A$, then $CA=AC$. On each eigenspace of $A$ the restriction of $C$ is Hermitian with nonnegative eigenvalues $\mu$ satisfying $\mu^k=\lambda$. Hence it acts there as $\lambda^{1/k}I$, which determines $C$ uniquely. A real orthogonal decomposition gives a real root in the real case, and strictly positive eigenvalues give a positive definite root. ∎

### Lemma 4.13(1) · Loewner 是偏序 {#r4-16}

**RESULT + PROOF** · 讲义 49 页 / PDF 5

对任意 $A,B,C\in H_n$，$A\succeq A$；$(A\succeq B\ \land\ B\succeq A)\Rightarrow A=B$；$(A\succeq B\ \land\ B\succeq C)\Rightarrow A\succeq C$。即 $\succeq$ 是 $H_n$ 上的偏序。

**Proof.** Since $A-A=0$ is PSD, the order is reflexive. If both $A-B$ and $B-A$ are PSD, all eigenvalues of $A-B$ are both nonnegative and nonpositive, so $A=B$. If $A-B$ and $B-C$ are PSD, their sum $A-C$ is PSD by addition of nonnegative quadratic forms. ∎

### Lemma 4.13(2) · 缩放与加法保序 {#r4-17}

**RESULT + PROOF** · 讲义 49 页 / PDF 5

设 $A,B,C,D\in H_n$，$\alpha\ge0$。则 $A\succeq B\Rightarrow\alpha A\succeq\alpha B$；

$$
(A\succeq B\ \land\ C\succeq D)\Rightarrow A+C\succeq B+D
$$

**Proof.** For any $x$, $x^*\alpha(A-B)x=\alpha x^*(A-B)x\ge0$ for $\alpha\ge0$. Also $x^*[(A+C)-(B+D)]x=x^*(A-B)x+x^*(C-D)x\ge0$. These are precisely the required comparisons. ∎

### Lemma 4.13(3) · 合同保序 {#r4-18}

**RESULT + PROOF** · 讲义 49 页 / PDF 5

设 $A,B\in H_n$，$P\in\mathbb C^{n\times m}$。则 $A\succeq B\Rightarrow P^*AP\succeq P^*BP$。若 $m=n$ 且 $P$ 可逆，则 $A\succeq B\iff P^*AP\succeq P^*BP$，且 $A\succ B\iff P^*AP\succ P^*BP$。

**Proof.** For any $y$, $y^*P^*(A-B)Py=(Py)^*(A-B)(Py)\ge0$. When $P$ is invertible every $x$ is $Py$, so the converse follows as well. Also $y\ne0$ exactly when $Py\ne0$, giving both directions for strict positivity. ∎

### Lemma 4.13(4) · 取逆反序 {#r4-19}

**RESULT + PROOF** · 讲义 49 页 / PDF 5

对任意 $A,B\in H_n$ 且 $A\succ0,B\succ0$，$A\succeq B\iff B^{-1}\succeq A^{-1}$。

**Proof.** Suppose $A\succeq B\succ0$. Then $C=B^{-1/2}AB^{-1/2}\succeq I$. Its eigenvalues are at least one, so $C^{-1}\preceq I$. As $C^{-1}=B^{1/2}A^{-1}B^{1/2}$, congruence by $B^{-1/2}$ gives $A^{-1}\preceq B^{-1}$. Applying the same implication to $B^{-1},A^{-1}$ proves the converse. ∎

### Theorem 4.14 · Rayleigh–Ritz 与等号 {#r4-21}

**RESULT + PROOF** · 讲义 49 页 / PDF 5

设 $A\in H_n$，$\lambda_1(A)\le\cdots\le\lambda_n(A)$。则 $\lambda_1(A)=\min_{\|x\|_2=1}x^*Ax$，$\lambda_n(A)=\max_{\|x\|_2=1}x^*Ax$。对单位 $x$，$x^*Ax=\lambda_1(A)\iff x\in\ker(A-\lambda_1(A)I)$；$x^*Ax=\lambda_n(A)\iff x\in\ker(A-\lambda_n(A)I)$。

**Proof.** In an orthonormal eigenbasis a unit vector has coordinates $c_i$ with $\sum_i|c_i|^2=1$. Its quadratic form is $\sum_i\lambda_i|c_i|^2$, between the smallest and largest eigenvalues. Eigenvectors attain both bounds. Equality at either endpoint holds exactly when every coefficient belonging to a different eigenvalue vanishes, equivalently when the vector lies in the corresponding eigenspace. ∎

### Proposition 4.15 · 范数、序界与条件数 {#r4-23}

**RESULT + PROOF** · 讲义 50 页 / PDF 6

对任意 $A\in H_n$，

$$
\|A\|_2=\max_{i\in[n]}|\lambda_i(A)|=\max_{\|x\|_2=1}|x^*Ax|
$$

$-\|A\|_2I_n\preceq A\preceq\|A\|_2I_n$。若 $A\succ0$，则 $\kappa_2(A)=\|A\|_2\|A^{-1}\|_2=\lambda_n(A)/\lambda_1(A)$。

**Proof.** In an orthonormal eigenbasis, $\|Ax\|_2^2=\sum_i|\lambda_i|^2|c_i|^2$. On the unit sphere its maximum is $\max_i|\lambda_i|^2$, attained at an eigenvector. Rayleigh–Ritz gives the same maximum modulus for $x^*Ax$, and the quadratic-form bounds give the two Loewner comparisons. For $A\succ0$ the largest eigenvalue of $A^{-1}$ is $1/\lambda_1(A)$. Multiplying the two norms gives the condition number. ∎

### Lemma 4.16 · 交集维数下界 {#r4-24}

**RESULT + PROOF** · 讲义 50 页 / PDF 6

设 $\dim V=n$，$S_1,\ldots,S_r\le V$，$r\ge1$。则 $\dim(\bigcap_{j=1}^rS_j)\ge\sum_{j=1}^r\dim S_j-(r-1)n$。

**Proof.** For two spaces, $\dim(S\cap T)=\dim S+\dim T-\dim(S+T)\ge\dim S+\dim T-n$. Apply this inequality successively with $S$ the intersection of the preceding spaces and $T$ the next space. Starting with one space gives the asserted sum minus $(r-1)n$. ∎

### Theorem 4.17 · Courant–Fischer {#r4-25}

**RESULT + PROOF** · 讲义 50 页 / PDF 6

设 $A\in H_n$，$\lambda_1(A)\le\cdots\le\lambda_n(A)$。对每个 $k\in[n]$，

$$
\lambda_k(A)=\min_{S\le\mathbb C^n,\dim S=k}\ \max_{x\in S,\|x\|_2=1}x^*Ax
$$

且

$$
\lambda_k(A)=\max_{S\le\mathbb C^n,\dim S=n-k+1}\ \min_{x\in S,\|x\|_2=1}x^*Ax
$$

若 $A$ 实对称，可将子空间和向量均限于实数域。

**Proof.** Take an orthonormal eigenbasis $u_1,\ldots,u_n$ ordered by increasing eigenvalue. Every $k$-dimensional $S$ meets $\operatorname{span}(u_k,\ldots,u_n)$ nontrivially, by the dimension bound. A unit vector in the intersection has Rayleigh quotient at least $\lambda_k$. Thus every such maximum is at least $\lambda_k$, with equality for $S=\operatorname{span}(u_1,\ldots,u_k)$. Likewise any $(n-k+1)$-dimensional space meets $\operatorname{span}(u_1,\ldots,u_k)$ and has minimum at most $\lambda_k$. Equality holds on $\operatorname{span}(u_k,\ldots,u_n)$. The same subspaces work over the reals for a real symmetric matrix. ∎

### Theorem 4.18 · Weyl 简单上下界 {#r4-27}

**RESULT + PROOF** · 讲义 51 页 / PDF 7

对任意 $A,B\in H_n$ 和 $k\in[n]$，$\lambda_k(A)+\lambda_1(B)\le\lambda_k(A+B)\le\lambda_k(A)+\lambda_n(B)$；特征值均按升序、含重数编号。

**Proof.** For unit $x$, $\lambda_1(B)\le x^*Bx\le\lambda_n(B)$. Add $x^*Ax$ and take the maximum on each $k$-dimensional subspace. Taking the minimum over these subspaces preserves both inequalities. Courant–Fischer turns the middle expression into $\lambda_k(A+B)$ and the two outside expressions into the asserted bounds. ∎

### Corollary 4.19 · Loewner 推出特征值单调 {#r4-28}

**RESULT + PROOF** · 讲义 51 页 / PDF 7

对 $A,B\in H_n$，

$$
A\succeq B\Rightarrow\forall k\in[n]:\lambda_k(A)\ge\lambda_k(B)
$$

逆命题不成立：存在 $A,B\in H_n$ 使 $\forall k:\lambda_k(A)\ge\lambda_k(B)$ 但 $A-B\not\succeq0$。

**Proof.** If $A\succeq B$, then $x^*Ax\ge x^*Bx$ on the unit sphere. Maximizing on each $k$-dimensional space and then minimizing over those spaces gives $\lambda_k(A)\ge\lambda_k(B)$. For the converse take $A=\operatorname{diag}(1,0)$ and $B=\operatorname{diag}(0,1)$. They have identical ordered eigenvalues, yet $A-B$ has eigenvalue $-1$. ∎

### Lemma 4.24 · 正交投影所有性质 {#r4-33}

**RESULT + PROOF** · 讲义 52 页 / PDF 8

设 $V\le\mathbb C^n$，$Q\in\mathbb C^{n\times m}$ 的列为 $V$ 的正交归一基，$P_V=QQ^*$。则 $P_V^*=P_V$，$P_V^2=P_V$，$\forall x:P_Vx\in V,\ x-P_Vx\in V^\perp$，且 $P_V$ 与所选正交基无关。对所有 $x\in\mathbb C^n,v\in V$，$\|x-v\|_2^2=\|x-P_Vx\|_2^2+\|P_Vx-v\|_2^2$，因此 $\operatorname*{argmin}_{v\in V}\|x-v\|_2=\{P_Vx\}$，$\|P_Vx\|_2\le\|x\|_2$。若 $V=\{0\}$，令 $P_V=0$，结论仍成立。

**Proof.** Since $Q^*Q=I$, $P=QQ^*$ satisfies $P^*=P$ and $P^2=P$. We have $Px\in V$ and $Q^*(x-Px)=0$, so $x-Px\in V^\perp$. Uniqueness of the orthogonal decomposition shows independence from the chosen basis. For $v\in V$ the two summands of $x-v=(x-Px)+(Px-v)$ are orthogonal, giving the stated squared-distance identity. Its unique minimizer is $v=Px$. Taking $v=0$ gives $\|Px\|_2\le\|x\|_2$. The zero subspace satisfies all identities with $P=0$. ∎

## 闭卷自测 {#quiz}

若 $A=\operatorname{diag}(-1,2,5)$，单位向量的 Rayleigh 商范围是什么？在二维子空间上，Ky Fan 原理给出的最大迹是多少？

**答案**　Rayleigh 商的范围是 $[-1,5]$，两个端点分别由 $e_1,e_3$ 达到。最大的两个特征值之和为 $2+5=7$，取 $W=(e_2,e_3)$ 即可达到。

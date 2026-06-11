Computational and Applied Mathematics (2026) 45:189
https://doi.org/10.1007/s40314-025-03582-4

Check for updates

# A Schur complement based multicoloring low-rank correction preconditioner for linear systems

QingQing Zheng¹

Received: 23 August 2025 / Revised: 18 October 2025 / Accepted: 6 December 2025
© The Author(s) under exclusive licence to Sociedade Brasileira de Matemática Aplicada e Computacional 2026

## Abstract

This paper proposes an effective Schur complement based parallel preconditioner for solving general large sparse linear systems. The basic idea of this new preconditioning procedure is to transform a given original problem into several smaller systems that can be solved in parallel. The preconditioner is based on the domain multicoloring ordering and combines the Schur complement technique with low-rank corrections, and is different from the available existing Schur complement based preconditioners. Each smaller system corresponds to a color and a "local" solution. Numerical examples illustrate that the proposed preconditioner accelerates Krylov subspace iterative methods for large sparse linear systems considerably.

**Keywords** Low-rank approximation · Schur complement · Multicoloring · Parallel preconditioner · Krylov subspace method

## 1 Introduction

Consider the solution of the following linear system

$$
A _ {0} x _ {0} = b _ {0}, \tag {1.1}
$$

where $A_0 \in \mathbb{R}^{n \times n}$ is large and sparse, and $b_0 \in \mathbb{R}^n$. Krylov subspace iterative methods can be quite efficient for solving the above linear system, especially when combined with a good preconditioner (Saad 2003). A basic requirement on a preconditioner is that a preconditioned linear system is easier and less costly to solve than the original problem using Krylov subspace methods. This means that Krylov subspace methods use considerably fewer iterations to converge and meanwhile it is as efficient as possible to construct and apply the preconditioner. There are numerous kinds of preconditioners. For instance, ILU preconditioners (Haws et al. 2000; Saad 1994) can be quite effective for solving certain kinds of linear systems. However, this kind of preconditioners cannot handle problems well when the coefficient matrices

¹ College of Science, China University of Petroleum, Beijing 102249, China

Published online: 05 January 2026

Springer

---

are highly indefinite or nonsymmetric, and because of ILUs' sequential nature they work poorly on distributed parallel computers. The algebraic multigrid (AMG) is another popular technique to solve problems coming from discretized PDEs, but it is generally ineffective for indefinite problems. Sparse approximate inverse preconditioners (Benzi and Tuma 1998; Chow and Saad 1998; Grote and Huckle 1997; Jia and Zhu 2009, 2013) can be effective in these situations. However, it is generally costly to construct them.

In recent years, a new class of approximate inverse preconditioners that rely on low-rank approximations has been presented. For example, the divide-conquer based multilevel low-rank (MLR) preconditioner and the multicoloring low-rank (MCLR) preconditioner have been proposed in Li and Saad (2013) and Zheng et al. (2020), respectively. The basic idea of these two preconditioners is that a low-rank approximation is recursively applied after the problem is divided into two smaller ones. Another class of preconditioners is to exploit Schur complements: the Schur complement low-rank (SLR) preconditioner (Li et al. 2016), the multilevel Schur complement low-rank (MSLR) preconditioner (Xi et al. 2016) based on a multilevel hierarchical interface decomposition (HID) ordering (Dillon et al. 2018; Hénon and Saad 2006), the generalized multilevel Schur complement low-rank (GMSLR) preconditioner (Dillon et al. 2018) that generalizes the MSLR preconditioner to nonsymmetric linear systems.

In this paper, we present an effective Schur complement based preconditioner by combining the domain multicoloring reordering with a low-rank correction approximation. It is necessary to point out that this new preconditioner is not a multilevel scheme and is thus different from the multilevel schemes in Xi et al. (2016), Zheng et al. (2020) and the other Schur complement based preconditioner mentioned above. Specifically, we propose an approximate inverse with low-rank correction for each color. The resulting preconditioner is called Schur complement based multicoloring low-rank (SMLR) correction preconditioner. The SMLR preconditioner transforms the multicoloring reordered system into an equivalent block diagonal linear system, which couples the solutions corresponding to different colors, in which each “local" solution is computed by solving a smaller linear system with the coefficient matrix being the corresponding “local" Schur complement associated with the color. We give details on how to construct and apply preconditioners. Afterwards, we establish a favorable spectral property of the preconditioned matrix with the SMLR preconditioner, so that the preconditioner can accelerate a Krylov subspace solver considerably. Moreover, we propose an efficient iterative correction approach to improve the current approximate solution obtained by solving certain auxiliary linear system with the coefficient matrix being the SMLR preconditioner, which further enhances the effectiveness of the SMLR preconditioner. We prove that the iterative correction scheme is convergent for the symmetric positive definite (SPD) matrices. Numerical experiments illustrate the effectiveness of our SMLR preconditioner and its superiority to some other common preconditioners.

The paper is organized as follows: in Section 2, we present the SMLR preconditioner. Section 3 is devoted to establishing the spectral property of the preconditioned matrix with the SMLR preconditioner. Section 4 proposes the iterative correction approach to enhance the SMLR preconditioner. In Section 5, we report numerical experiments to illustrate the effectiveness and efficiency of the SMLR preconditioners. Finally, we conclude the paper in Section 6 with some further remarks.

---

A Schur complement based multicoloring low-rank...

![img-0.jpeg](img-0.jpeg)
Fig.1 A four-color reordering with 12 subdomains for a general matrix by using the domain multicoloring ordering. Here  $A$  is the reordered matrix and there are 3 submatrices in each color

# 2 Schur complement based multicoloring low-rank preconditioner

We present the construction and application of the SMLR preconditioner in this section. We briefly review the domain multicoloring ordering (Zheng et al. 2020), which aims to balance the convergence and parallel efficiency. One first uses some domain decomposition methods to partition the graph, then exploits the standard greedy multicoloring algorithm to color the partition. Therefore, such domain multicoloring is different from the classical multicoloring, where the standard greedy algorithm is applied to the adjacency graph of subdomains rather than vertices. The resulting reordered matrix has a block structure, and the submatrices in the block diagonal part of the reordered matrix are block diagonal. Figure 1 is an illustration of this domain multicoloring ordering for a general sparse matrix, where the number of colors is  $c = 4$  and there are 3 subdomains in each color.

Equation (1.1) can be rewritten as the permuted system

$$
P A _ {0} P ^ {T} P x _ {0} = P b _ {0}, \tag {2.1}
$$

where the matrix  $P$  is a permutation matrix obtained by applying the domain multicoloring algorithm introduced above. Denote  $PA_0P^T = A$ ,  $Px_0 = x$  and  $Pb_0 = b$ . Then the linear system (2.1) reduces to

$$
A x = b, \tag {2.2}
$$

where

$$
x = \left[ x _ {1}; x _ {2}; \dots ; x _ {c} \right], \tag {2.3}
$$

$$
b = \left[ b _ {1}; b _ {2}; \dots ; b _ {c} \right]
$$

and

$$
A = \left( \begin{array}{c c c c} A _ {1, 1} &amp; A _ {1, 2} &amp; \ldots &amp; A _ {1, c} \\ A _ {2, 1} &amp; A _ {2, 2} &amp; \ldots &amp; A _ {2, c} \\ \vdots &amp; \vdots &amp; \ddots &amp; \vdots \\ A _ {c, 1} &amp; A _ {c, 2} &amp; \ldots &amp; A _ {c, c} \end{array} \right).
$$

Springer

A

---

Page 4 of 21

Q. Zheng

In the above we use the Matlab semi-colon notation for the vectors $x$ and $b$, and

$$
A_{1,1}, A_{2,2}, \dots, A_{c,c}
$$

are block diagonal matrices with $c$ being the number of colors.

## 2.1 Equivalent solution

In this subsection, we consider the solution of (2.2), which will be shown to be equivalent to the $c$ linear systems according to the colors and can be solved for "local" solutions $x_{i}$, $i = 1,2,\ldots ,c$ based on the respective "local" Schur complements. Concretely, for $i = 1,2,\dots ,c$, the system $Ax = b$ can be rewritten as the following block two-by-two linear system:

$$
\left( \begin{array}{cc} B_{i} &amp; F_{i} \\ E_{i} &amp; C_{i} \end{array} \right) \left( \begin{array}{c} x_{i}^{o} \\ x_{i} \end{array} \right) = \left( \begin{array}{c} b_{i}^{o} \\ b_{i} \end{array} \right), \tag{2.4}
$$

where

$$
B_{i} = \left( \begin{array}{cccccc}
A_{1,1} &amp; \dots &amp; A_{1,i-1} &amp; A_{1,i+1} &amp; \dots &amp; A_{1,c} \\
\vdots &amp; &amp; \vdots &amp; \vdots &amp; &amp; \vdots \\
A_{i-1,1} &amp; \dots &amp; A_{i-1,i-1} &amp; A_{i-1,i+1} &amp; \dots &amp; A_{i-1,c} \\
A_{i+1,1} &amp; \dots &amp; A_{i+1,i-1} &amp; A_{i+1,i+1} &amp; \dots &amp; A_{i+1,c} \\
\vdots &amp; &amp; \vdots &amp; \vdots &amp; &amp; \vdots \\
A_{c,1} &amp; \dots &amp; A_{c,i-1} &amp; A_{c,i+1} &amp; \dots &amp; A_{c,c}
\end{array} \right) \in \mathbb{R}^{n_{i} \times n_{i}},
$$

$$
E_{i} = \left(A_{i,1} \dots A_{i,i-1} \quad A_{i,i+1} \dots A_{i,c}\right), \quad C_{i} = A_{i,i}
$$

and

$$
F_{i} = \left( \begin{array}{c} A_{1,i} \\ \vdots \\ A_{i-1,i} \\ A_{i+1,i} \\ \vdots \\ A_{c,i} \end{array} \right), \quad x_{i}^{o} = \left( \begin{array}{c} x_{1} \\ \vdots \\ x_{i-1} \\ x_{i+1} \\ \vdots \\ x_{c} \end{array} \right), \quad b_{i}^{o} = \left( \begin{array}{c} b_{1} \\ \vdots \\ b_{i-1} \\ b_{i+1} \\ \vdots \\ b_{c} \end{array} \right).
$$

Notice that the above matrix $B_{i}$ is just the submatrix of $A$ obtained by deleting the elements in the $i$th block row and $i$th column. Moreover, the coefficient matrix of the linear system (2.4) is obtained by moving the $i$th block row and column of $A$ to the last block row and column. Suppose that $B_{i}$ is nonsingular. Since

$$
\left( \begin{array}{cc} B_{i} &amp; F_{i} \\ E_{i} &amp; C_{i} \end{array} \right) = \left( \begin{array}{cc} I &amp; 0 \\ E_{i} B_{i}^{-1} &amp; I \end{array} \right) \left( \begin{array}{cc} B_{i} &amp; F_{i} \\ 0 &amp; S_{i} \end{array} \right), \tag{2.5}
$$

where

$$
S_{i} = C_{i} - E_{i} B_{i}^{-1} F_{i} \tag{2.6}
$$

is the "local" Schur complement associated with color $i$, we obtain the block upper triangular linear system

$$
\left( \begin{array}{cc} B_{i} &amp; F_{i} \\ 0 &amp; S_{i} \end{array} \right) \left( \begin{array}{c} x_{i}^{o} \\ x_{i} \end{array} \right) = \left( \begin{array}{c} b_{i}^{o} \\ b_{i} - E_{i} B_{i}^{-1} b_{i}^{o} \end{array} \right), \tag{2.7}
$$

Springer

JBMC

---

A Schur complement based multicoloring low-rank...

Page 5 of 21

which is equivalent to the two smaller linear systems

$$
\left\{ \begin{array}{l} S _ {i} x _ {i} = b _ {i} - E _ {i} B _ {i} ^ {- 1} b _ {i} ^ {o}, \\ B _ {i} x _ {i} ^ {o} = b _ {i} ^ {o} - F _ {i} x _ {i}. \end{array} \right. \tag {2.8}
$$

When accurately solving the problems of form (2.7) for  $i = 1,2,\ldots ,c$ , we will get the exact solution of the linear system (2.1). If taking the coefficient matrix in (2.7) as a preconditioner for the system, a Krylov subspace method will find the exact solution in one iteration. However, such a preconditioner is impractical to apply, and its application amounts to solving the linear system (2.7) exactly because it needs to solve the linear system with the coefficient matrix  $S_{i}$  and involves the inversion of the large  $B_{i}$ .

In what follows, we propose a practical preconditioner by partitioning the whole solution into  $c$  "local" solutions according to the colors, which can be solved in parallel based on "local" Schur complements. Note from the first equation of (2.8) that we can obtain  $x_{i}$  by solving a linear system with the coefficient matrix being the "local" Schur complement  $S_{i}$  associated with color  $i$ . Denote

$$
f _ {i} = b _ {i} - E _ {i} B _ {i} ^ {- 1} b _ {i} ^ {o}, i = 1, 2, \dots , c.
$$

Then it is seen from the above that the linear system (2.2) has the same solution as the following linear system:

$$
S x = \left( \begin{array}{cccc} S _ {1} &amp; 0 &amp; \dots &amp; 0 \\ 0 &amp; S _ {2} &amp; \dots &amp; 0 \\ \vdots &amp; \vdots &amp; \ddots &amp; \vdots \\ 0 &amp; 0 &amp; \dots &amp; S _ {c} \end{array} \right) \left( \begin{array}{c} x _ {1} \\ x _ {2} \\ \vdots \\ x _ {c} \end{array} \right) = \left( \begin{array}{c} f _ {1} \\ f _ {2} \\ \vdots \\ f _ {c} \end{array} \right), \tag {2.9}
$$

where the coefficient matrix in (2.9) is block diagonal. As a result, we need to solve the  $c$  specific smaller linear systems

$$
S _ {i} x _ {i} = f _ {i}, i = 1, 2, \dots , c \tag {2.10}
$$

in parallel. Because  $S_{i}$  is a dense matrix and its inversion is prohibitive, in the next section we construct a certain low-rank correction to approximate  $S_{i}$  and obtain an effective preconditioner. Specifically, we will use a low-rank correction matrix  $\overline{B}_i^{-1}$  to approximate  $B_{i}^{-1}$ , and require that the linear system with the coefficient matrix  $\overline{B}_i$  is much easier to solve than that with  $B_{i}$ .

Figure 2 shows the above procedure to compute the solution of the system presented in Figure 1.

## 2.2 Low-rank approximation

In this subsection, we consider the problem of approximating  $B_{i}^{-1}$  by some low-rank corrections. Our low-rank corrections to be presented have two different schemes for the symmetric matrices and nonsymmetric matrices, respectively. The low-rank decay property of  $A^{-1} - A_{d}^{-1}$  holds for matrices arising from a wide range of applications in scientific computing and engineering, where  $A_{d}$  is the block diagonal part of  $A$ . For instance, for the matrix  $A$  obtained from the 2D elliptic PDE and the 2D/3D Helmholtz-type equation, it has been proved in Li and Saad (2013) that the difference  $A^{-1} - A_{d}^{-1}$  possesses low-rank decay property. As a result, the matrix  $B_{i}^{-1} - B_{i0}^{-1}$  naturally has low-rank property, where  $B_{i0}$  is

Springer

JB/AC

---

Page 6 of 21

Q. Zheng

![img-1.jpeg](img-1.jpeg)
Fig.2 Solving 4 "local" solutions according to the colors to get the whole solution of the reordered system with the coefficient matrix given in Figure 1

the block diagonal part of  $B_{i}$ :

$$
B _ {i 0} = \left( \begin{array}{c c c c c c} A _ {1, 1} &amp; &amp; &amp; &amp; &amp; \\ &amp; \ddots &amp; &amp; &amp; &amp; \\ &amp; &amp; A _ {i - 1, i - 1} &amp; &amp; &amp; \\ &amp; &amp; &amp; A _ {i + 1, i + 1} &amp; &amp; \\ &amp; &amp; &amp; &amp; \ddots &amp; \\ &amp; &amp; &amp; &amp; &amp; A _ {c, c} \end{array} \right). \tag {2.11}
$$

Note that the matrix  $I - B_{i}B_{i0}^{-1} = B_{i}(B_{i}^{-1} - B_{i0}^{-1})$  inherits the low-rank decay property of  $B_{i}^{-1} - B_{i0}^{-1}$ , but it is much easier to approximate.

There are numerous ways of constructing approximations to it. In the current paper, Our construction approach is as follows. We first compute a rank- $r_k$  approximation with a small integer  $r_k \ll n_i$ :

$$
I - B _ {i} B _ {i 0} ^ {- 1} \approx V _ {i k} H _ {i k} V _ {i k} ^ {T}.
$$

Therefore, applying the Sherman-Morrison-Woodbury formula, we obtain

$$
\begin{array}{l} B _ {i} ^ {- 1} \approx B _ {i 0} ^ {- 1} (I - V _ {i k} H _ {i k} V _ {i k} ^ {T}) ^ {- 1} \\ = B _ {i 0} ^ {- 1} \left(I + V _ {i k} G _ {i k} V _ {i k} ^ {T}\right) =: \overline {{B _ {i}}} ^ {- 1}, \tag {2.12} \\ \end{array}
$$

Springer

JBMC

---

A Schur complement based multicoloring low-rank...

Page 7 of 21

where $V_{ik} \in \mathbb{R}^{n_i \times r_k}$ is the orthonormal basis matrix and $H_{ik} \in \mathbb{R}^{r_k \times r_k}$ is the upper Hessenberg matrix constructed by the $r_k$-step Arnoldi process applied to $B_i$, and $G_{ik} = (I - H_{ik})^{-1} - I \in \mathbb{R}^{r_k \times r_k}$.

With $\overline{B}_i^{-1}$ at hand, we construct

$$
\bar {S} _ {i} = C _ {i} - E _ {i} \bar {B} _ {i} ^ {- 1} F _ {i} \tag {2.13}
$$

as approximations of the Schur complements $S_{i}$, $i = 1,2,\ldots ,c$, and take them as preconditioners for the linear systems in (2.10). Then we use some Krylov subspace method to solve the preconditioned linear systems. For a given Krylov subspace method, at each iteration we need to solve an auxiliary system $\overline{S}_iv_i = y_i$ for some given right-hand side $y_{i}$. As a consequence, we need to solve the linear systems with the coefficient matrices $\overline{B}_{i0}$ for $c$ colors, which can be solved in parallel by using ILU or IC factorizations (SPD case) for $i = 1,2,\dots ,c$.

## 2.3 The SMLR preconditioner

Based on Section 2.1 and Section 2.2, we now present the SMLR preconditioner.

When iteratively solving the linear system (2.2) by some preconditioned Krylov subspace method, at each iteration we solve the auxiliary system of form

$$
\bar {S} \mathbf {z} = \left( \begin{array}{c c c c} \bar {S} _ {1} &amp; 0 &amp; \dots &amp; 0 \\ 0 &amp; \bar {S} _ {2} &amp; \dots &amp; 0 \\ \vdots &amp; \vdots &amp; \ddots &amp; 0 \\ 0 &amp; \dots &amp; \dots &amp; \bar {S} _ {c} \end{array} \right) \left( \begin{array}{c} \mathbf {z} _ {1} \\ \mathbf {z} _ {2} \\ \vdots \\ \mathbf {z} _ {c} \end{array} \right) = \left( \begin{array}{c} \mathbf {a} _ {1} - E _ {1} \overline {{B}} _ {1} ^ {- 1} \mathbf {a} _ {1} ^ {o} \\ \mathbf {a} _ {2} - E _ {2} \overline {{B}} _ {2} ^ {- 1} \mathbf {a} _ {2} ^ {o} \\ \vdots \\ \mathbf {a} _ {c} - E _ {c} \overline {{B}} _ {c} ^ {- 1} \mathbf {a} _ {c} ^ {o} \end{array} \right), \tag {2.14}
$$

where

$$
\mathbf {a} _ {i} ^ {o} = \left[ \mathbf {a} _ {1}; \dots ; \mathbf {a} _ {i - 1}; \mathbf {a} _ {i + 1}; \dots ; \mathbf {a} _ {c} \right] \tag {2.15}
$$

for a given vector $\mathbf{a} = [\mathbf{a}_1; \mathbf{a}_2; \ldots; \mathbf{a}_c]$. We notice that the matrix $\overline{S}_i$ defined in (2.13) is the Schur complement of the block two-by-two matrix

$$
\left( \begin{array}{l l} \bar {B} _ {i} &amp; F _ {i} \\ E _ {i} &amp; C _ {i} \end{array} \right), i = 1, 2, \dots , c. \tag {2.16}
$$

For an arbitrary vector $v_{i}$, based on (2.12), we compute $y = \overline{B}_i^{-1}v_i$ as follows:

$$
\begin{array}{l} y _ {i} = B _ {i 0} ^ {- 1} \left(v _ {i} + V _ {i k} G _ {i k} V _ {i k} ^ {T} v _ {i}\right) \\ = B _ {i 0} ^ {- 1} \left(v _ {i} + V _ {i k} \left(G _ {i k} \left(V _ {i k} ^ {T} v _ {i}\right)\right)\right) \\ =: B _ {i 0} ^ {- 1} \widehat {v _ {i}}. \tag {2.17} \\ \end{array}
$$

Since $B_{i0}$ is a block diagonal matrix, $y_{i}$, $i = 1,\dots ,c$ can be computed in parallel.

From (2.14), we can see that our SMLR preconditioner is a function that can approximately solve the linear system (2.2) when the vector $\mathbf{a}$ is taken as the right-hand vector $b$ in (2.2). Denote this function by $\mathcal{F}$. Then the action of $\mathcal{F}^{-1}$ on a vector $\mathbf{a}$ amounts to solving the equation $\mathcal{F}(z) = \mathbf{a}$. By the specific form of (2.14), we obtain

$$
\mathbf {z} = \bar {S} ^ {- 1} \left(\mathbf {a} - E \bar {B} ^ {- 1} \mathbf {a} ^ {o}\right) = \mathcal {F} ^ {- 1} (\mathbf {a}), \tag {2.18}
$$

Springer

JB/AC

---

Page 8 of 21

Q. Zheng

where

$$
E = \left( \begin{array}{c c c} E _ {1} &amp; &amp; \\ &amp; E _ {2} &amp; \\ &amp; &amp; \ddots \\ &amp; &amp; &amp; E _ {c} \end{array} \right), \overline {{B}} = \left( \begin{array}{c c c} \bar {B} _ {1} &amp; &amp; \\ &amp; \bar {B} _ {2} &amp; \\ &amp; &amp; \ddots \\ &amp; &amp; &amp; \bar {B} _ {c} \end{array} \right), \mathbf {a} ^ {o} = \left( \begin{array}{c} \mathbf {a} _ {1} ^ {o} \\ \mathbf {a} _ {2} ^ {o} \\ \vdots \\ \mathbf {a} _ {c} ^ {o} \end{array} \right). \tag {2.19}
$$

Since the matrices  $E$  and  $\overline{B}$  are block diagonal, the above procedure is fully parallelizable. Algorithm 1 sketches this procedure.

# Algorithm 1 Computing  $\mathbf{z} = \mathcal{F}^{-1}(\mathbf{a})$

1: For  $i = 1 : c$
2: Construct  $\overline{B}_i$  based on the  $k_{i}$  -step Arnoldi process, and solve  $\overline{B}_i\mathbf{v}_i = \mathbf{a}_i^o$  for  $\mathbf{v}_i$
3: Compute  $\mathbf{y}_i = \mathbf{a}_i - E_i\mathbf{v}_i$
4: Solve  $\overline{S}_i\mathbf{z}_i = \mathbf{y}_i$  for  $\mathbf{z}_i$
5: EndFor
6: Obtain the solution  $\mathbf{z} = (\mathbf{z}_1^T, \mathbf{z}_2^T, \dots, \mathbf{z}_c^T)^T$

Now we consider the computational flops of Algorithm 1 under mild assumptions. In the algorithm, we need to construct  $\overline{B}_i$ ,  $i = 1, \dots, c$  and some prescribed ILU or IC factorizations of  $A_{i,i}$ ,  $i = 1, \dots, c$ . Let trisol(ILU( $A_{i,i}$ )) denote the computational cost of constructing the ILU or IC factorization of  $A_{i,i}$  plus the triangular solve with the resulting factorization matrix. For each  $i$  of Algorithm 1, one needs to solve two linear systems with the coefficient matrices  $\overline{B}_i$  and  $\overline{S}_i$ , respectively. Assume that  $A$  is sparse and has  $O(n)$  nonzero elements, and suppose that we perform  $r := r_i$ -step Arnoldi process to construct  $\overline{B}_i$ ,  $i = 1, \dots, c$ . For brevity, let the flops of trisol(ILU( $A_{i,i}$ )) be the same for  $i = 1, \dots, c$ , and denote it by  $\gamma$ . Notice that the orders of  $A_{i,i}$ ,  $i = 1, \dots, c$  are typically very comparable in applications. Therefore, to get insight into the size of  $\gamma$ , we suppose that the order of each  $A_{i,i}$  is  $n/c$ , which is rounded to an integer, and that the number of nonzero elements in the ILU or IC factorization of  $A_{i,i}$  is  $O(n/c)$ . Then computing the factorization costs  $O((n/c)^2)$  flops and one triangular solve consumes only  $O(n/c)$  flops. Therefore,  $\gamma = O((n/c)^2)$ . Remember that the  $r$ -step Arnoldi process on  $B_i$  costs  $O(n_i r)$  flops for  $r$  small. Therefore, based on these results and (2.12), (2.13) and (2.17), we can count the flops of Algorithm 1 by summing  $i = 1, 2, \dots, c$ :

$$
\begin{array}{l} \sum_ {i = 1} ^ {c} O \left(n _ {i} r\right) + c (c - 1) \gamma + \sum_ {i = 1} ^ {c} O (n) \\ = O (n r) + O \left(n ^ {2}\right) + c O (n) = O \left(n ^ {2}\right). \\ \end{array}
$$

In the above derivation, we have exploited the fact that the flops of running trisol(ILU  $(B_{i0})$  are  $(c - 1)\gamma$ . Table 1 summarizes the computational cost of Algorithm 1.

The above flops clearly indicate that Algorithm 1 is very efficient. It is important that those ILU or IC factorizations in the algorithm are computed only once and are repeatedly used in a Krylov subspace method at each step and each triangular solve costs  $O(n)$  flops.

Springer

JBMC

---

A Schur complement based multicoloring low-rank...

Page 9 of 21

Table 1 Computational flops of Algorithm 1

|  Steps  |   |
| --- | --- |
|  2 | O(nr) + O(n2)  |
|  3 | O(n)  |
|  4 | O(n)  |

# 3 Spectral property of the preconditioned matrix

In this section, we investigate the eigenvalue distribution of the preconditioned matrix associated with the SMLR preconditioner to get insight into the convergence of a Krylov subspace method. For the matrix  $A$  in (2.2), it is easy to see that the preconditioned matrix is  $Y = \mathcal{F}^{-1}(A)$ . For ease of presentation, it is only necessary to consider the case  $c = 2$ , i.e., the number of colors used to reorder the original coefficient matrix is 2 and

$$
A = \left( \begin{array}{c c} A _ {1, 1} &amp; A _ {1, 2} \\ A _ {2, 1} &amp; A _ {2, 2} \end{array} \right).
$$

From the matrices  $B_{i}, C_{i}, E_{i}, F_{i}$  with  $i = 1,2$  described in (2.4), we have

$$
B _ {1} = A _ {2, 2}, C _ {1} = A _ {1, 1}, E _ {1} = A _ {1, 2}, F _ {1} = A _ {2, 1}
$$

and

$$
B _ {2} = A _ {1, 1}, C _ {2} = A _ {2, 2}, E _ {2} = A _ {2, 1}, F _ {2} = A _ {1, 2}.
$$

Hence, the matrix  $A$  can be rewritten as

$$
A = \left( \begin{array}{c c} C _ {1} &amp; E _ {1} \\ F _ {1} &amp; B _ {1} \end{array} \right) \text { and } A = \left( \begin{array}{c c} B _ {2} &amp; F _ {2} \\ E _ {2} &amp; C _ {2} \end{array} \right),
$$

which indicate that

$$
F _ {1} = E _ {2} \text { and } B _ {1} = C _ {2}.
$$

Therefore,

$$
A = \left( \begin{array}{c c} C _ {1} &amp; E _ {1} \\ E _ {2} &amp; C _ {2} \end{array} \right).
$$

From the construction of (2.15) and the vector  $\mathbf{a}^o$  in (2.19), we have

$$
A ^ {o} = \left( \begin{array}{c c} E _ {2} &amp; C _ {2} \\ C _ {1} &amp; E _ {1} \end{array} \right) = \left( \begin{array}{c c} F _ {1} &amp; B _ {1} \\ B _ {2} &amp; F _ {2} \end{array} \right).
$$

Then from (2.18) we obtain

$$
\begin{array}{l} Y = \overline {{S}} ^ {- 1} (A - E \overline {{B}} ^ {- 1} A ^ {o}) \\ = \overline {{S}} ^ {- 1} \left[ \left( \begin{array}{c c} C _ {1} &amp; E _ {1} \\ E _ {2} &amp; C _ {2} \end{array} \right) - \left( \begin{array}{c c} E _ {1} \overline {{B}} _ {1} ^ {- 1} &amp; 0 \\ 0 &amp; E _ {2} \overline {{B}} _ {2} ^ {- 1} \end{array} \right) \left( \begin{array}{c c} F _ {1} &amp; B _ {1} \\ B _ {2} &amp; F _ {2} \end{array} \right) \right] \\ = \left( \begin{array}{c c} \overline {{S}} _ {1} ^ {- 1} &amp; 0 \\ 0 &amp; \overline {{S}} _ {2} ^ {- 1} \end{array} \right) \left( \begin{array}{c c} C _ {1} - E _ {1} \overline {{B}} _ {1} ^ {- 1} F _ {1} &amp; E _ {1} - E _ {1} \overline {{B}} _ {1} ^ {- 1} B _ {1} \\ E _ {2} - E _ {2} \overline {{B}} _ {2} ^ {- 1} B _ {2} &amp; C _ {2} - E _ {2} \overline {{B}} _ {2} ^ {- 1} F _ {2} \end{array} \right) \\ \end{array}
$$

Springer

JB/AC

---

Page 10 of 21

Q. Zheng

$$
\begin{array}{l}
= \left( \begin{array}{cc}
I &amp; \overline{S}_1^{-1} E_1 (I - \overline{B}_1^{-1} B_1) \\
\overline{S}_2^{-1} E_2 (I - \overline{B}_2^{-1} B_2) &amp; I
\end{array} \right) \\
= I + \left( \begin{array}{cc}
0 &amp; Z_1 \\
Z_2 &amp; 0
\end{array} \right),
\end{array}
$$

where $Z_1 = \overline{S}_1^{-1} E_1 (I - \overline{B}_1^{-1} B_1)$ and $Z_2 = \overline{S}_2^{-1} E_2 (I - \overline{B}_2^{-1} B_2)$.

Let

$$
Z = \left( \begin{array}{cc}
0 &amp; Z_1 \\
Z_2 &amp; 0
\end{array} \right),
$$

then the eigenvalues of $Y$ satisfy

$$
\lambda(Y) = 1 + \lambda(Z). \tag{3.1}
$$

Furthermore, if $\overline{B}_i$, $i = 1,2$ are taken as full rank matrices, then $\overline{B}_i = B_i$, $i = 1,2$, which means that $Z_1 = Z_2 = 0$. So $Y$ is an identity matrix in this case, and the eigenvalues of $Y$ are 1 with multiplicity $n$, causing that a Krylov subspace method finds the exact solution in one iteration. If $\overline{B}_i$, $i = 1,2$ are good low-rank approximations to $B_i$, $i = 1,2$, then $Z \approx 0$ and the eigenvalues of $Y$ are clustered at one, so that Krylov subspace methods converge fast and may consume only small number of iterations to achieve the prescribed convergence.

# 4 An iterative correction approach to enhancing the SMLR preconditioner

In this section, we further enhance the SMLR preconditioner by some efficient iterative correction approach, which is used to improve an approximate solution $\tilde{\mathbf{z}} = [\tilde{\mathbf{z}}_1; \tilde{\mathbf{z}}_2; \ldots; \tilde{\mathbf{z}}_c]$ of $S^{-1}(\mathbf{a} - E B^{-1} \mathbf{a}^o)$. We will investigate the convergence of the iterative correction approach, and establish a sufficient condition for its convergence. Specifically, for color $i$, suppose

$$
\left(E_i C_i\right) \left( \begin{array}{c}
\tilde{\mathbf{z}}_i^o \\
\tilde{\mathbf{z}}_i
\end{array} \right) \approx \mathbf{a}_i
$$

with $\tilde{\mathbf{z}}_i^o = [\tilde{\mathbf{z}}_1; \ldots; \tilde{\mathbf{z}}_{i-1}; \tilde{\mathbf{z}}_{i+1}; \ldots; \tilde{\mathbf{z}}_c]$, where $\tilde{\mathbf{z}}_i$, $i = 1, 2, \ldots, c$ are the sub-solutions obtained after solving (2.14). Let $\tilde{\mathbf{z}}_i + \delta_i$ be a correction of $\tilde{\mathbf{z}}_i$ that exactly satisfies

$$
\left(E_i C_i\right) \left( \begin{array}{c}
\tilde{\mathbf{z}}_i^o \\
\tilde{\mathbf{z}}_i + \delta_i
\end{array} \right) = \mathbf{a}_i
$$

for $i = 1,2,\ldots, c$. Then

$$
\begin{array}{l}
C_i \delta_i = \mathbf{a}_i - E_i \tilde{\mathbf{z}}_i^o - C_i \tilde{\mathbf{z}}_i \\
= \mathbf{a}_i - A_i \tilde{\mathbf{z}} \tag{4.1}
\end{array}
$$

with $A_i = (A_{i,1} A_{i,2} \ldots A_{i,c})$. Therefore, for colors $i = 1, 2, \ldots, c$, to obtain the corrected solution corresponding to color $i$, we just need to solve a linear system with the coefficient matrix being the block diagonal matrix $C_i = A_{i,i}$.

The above correction scheme can be applied iteratively; that is, we can repeatedly exploit it until the right-hand side of (4.1) is small enough. Combining this correction scheme with the SMLR preconditioner, we obtain the SMLR preconditioner with iterative correction, which is described in Algorithm 2, where $m$ is the number of iterations used within the iterative correction scheme.

Springer

---

A Schur complement based multicoloring low-rank...

# Algorithm 2 The SMLR preconditioner with iterative correction

1: Applying Algorithm 1 to get an approximate solution  $\tilde{\mathbf{z}} = [\tilde{\mathbf{z}}_1;\tilde{\mathbf{z}}_2;\dots ;\tilde{\mathbf{z}}_c]$  of  $S^{-1}(\mathbf{a} - EB^{-1}\mathbf{a}^n)$ .
2: For  $j = 1:m$  Do
3: For  $i = 1:c$
4: Compute the local residual:  $r_i = \mathbf{a}_i - A_i\tilde{\mathbf{z}}$
5: Solve  $C_i \delta_i = r_i$
6: Get the corrected solution  $\tilde{\mathbf{z}}_i = \tilde{\mathbf{z}}_i + \delta_i$
7: EndFor
8: EndDo

Next we consider the convergence of the iterative correction scheme. Note from (2.4) that  $C_i = A_{i,i}$ . For  $i = 1, \dots, c$ , the correction scheme (4.1) can be written as

$$
\left\{ \begin{array}{l} A _ {i, i} \delta_ {i} = \mathbf {a} _ {i} - A _ {i} \tilde {\mathbf {z}} =: r _ {i}, \\ \tilde {\mathbf {z}} _ {i} = \tilde {\mathbf {z}} _ {i} + \delta_ {i}, \end{array} \right. \tag {4.2}
$$

where  $A_{i} = \left(A_{i,1}A_{i,2}\dots A_{i,c}\right)$ . Therefore, unifying them gives rise to

$$
\left\{\begin{array}{l}\left(\begin{array}{cccc}A _ {1, 1}&amp;0&amp;\dots&amp;0\\0&amp;A _ {2, 2}&amp;\dots&amp;0\\\vdots&amp;\vdots&amp;\ddots&amp;0\\0&amp;0&amp;\dots&amp;A _ {c, c}\end{array}\right)\left(\begin{array}{c}\delta_ {1}\\\delta_ {2}\\\vdots\\\delta_ {c}\end{array}\right) = \left(\begin{array}{c}\mathbf {a} _ {1}\\\mathbf {a} _ {2}\\\vdots\\\mathbf {a} _ {c}\end{array}\right) - \left(\begin{array}{cccc}A _ {1, 1}&amp;A _ {1, 2}&amp;\dots &amp;A _ {1, c}\\A _ {2, 1}&amp;A _ {2, 2}&amp;\dots &amp;A _ {2, c}\\\vdots&amp;\vdots&amp;\ddots&amp;\vdots\\A _ {c, 1}&amp;A _ {c, 1}&amp;\dots &amp;A _ {c, c}\end{array}\right)\left(\begin{array}{c}\tilde {\mathbf {z}} _ {1}\\\tilde {\mathbf {z}} _ {2}\\\vdots\\\tilde {\mathbf {z}} _ {c}\end{array}\right)=: r,\end{array}\right. \tag {4.3}
$$

where  $\tilde{\mathbf{z}} = [\tilde{\mathbf{z}}_1;\tilde{\mathbf{z}}_2;\ldots ;\tilde{\mathbf{z}}_c],\delta = [\delta_1;\delta_2;\ldots ;\delta_c]$ , and  $r = [r_1;r_2;\dots ;r_c]$ . Then form (4.3) suggests an iterative correction scheme

$$
\tilde {\mathbf {z}} ^ {l + 1} = \tilde {\mathbf {z}} ^ {l} + A _ {d} ^ {- 1} r ^ {l} = (I - A _ {d} ^ {- 1} A) \tilde {\mathbf {z}} ^ {l} + A _ {d} ^ {- 1} b, \tag {4.4}
$$

where  $\tilde{\mathbf{z}}^l$  and  $r^l$  are defined as

$$
\tilde {\mathbf {z}} ^ {l} = \left( \begin{array}{c} \tilde {\mathbf {z}} _ {1} ^ {l} \\ \tilde {\mathbf {z}} _ {2} ^ {l} \\ \vdots \\ \tilde {\mathbf {z}} _ {c} ^ {l} \end{array} \right) \text { and } r ^ {l} = \left( \begin{array}{c} r _ {1} ^ {l} \\ r _ {2} ^ {l} \\ \vdots \\ r _ {c} ^ {l} \end{array} \right)
$$

with  $r^0 = r$ . Notice that the iteration matrix of scheme (4.4) is  $T = I - A_d^{-1}A$ . Therefore, the necessary and sufficient conditions for the convergence of (4.4) is that the spectral radius  $\rho(T) &lt; 1$ . The following theorem establishes a sufficient condition for the convergence of (4.4).

Theorem 4.1 Suppose that  $A$  is SPD. Then  $\rho(T) &lt; 1$ .

Proof It suffices to prove the result for  $c = 2$ , i.e.,

$$
A = \left( \begin{array}{c c} A _ {1, 1} &amp; A _ {1, 2} \\ A _ {2, 1} &amp; A _ {2, 2} \end{array} \right)
$$

and  $A_{d} = \left( \begin{array}{cc}A_{1,1} &amp; 0\\ 0 &amp; A_{2,2} \end{array} \right).$

Springer

---

Page 12 of 21

Q. Zheng

Notice that the eigenvalues of  $T$  are equal to that of  $J = I - A_{d}^{-\frac{1}{2}}AA_{d}^{-\frac{1}{2}}$  because  $T$  is similar to  $J$ . Since

$$
\begin{array}{l} J = I - \left( \begin{array}{cc} A _ {1, 1} ^ {- \frac {1}{2}} &amp; 0 \\ 0 &amp; A _ {2, 2} ^ {- \frac {1}{2}} \end{array} \right) \left( \begin{array}{cc} A _ {1, 1} &amp; A _ {1, 2} \\ A _ {2, 1} &amp; A _ {2, 2} \end{array} \right) \left( \begin{array}{cc} A _ {1, 1} ^ {- \frac {1}{2}} &amp; 0 \\ 0 &amp; A _ {2, 2} ^ {- \frac {1}{2}} \end{array} \right) \\ = \left( \begin{array}{cc} 0 &amp; A _ {1, 1} ^ {- \frac {1}{2}} A _ {1, 2} A _ {2, 2} ^ {- \frac {1}{2}} \\ A _ {2, 2} ^ {- \frac {1}{2}} A _ {2, 1} A _ {1, 1} ^ {- \frac {1}{2}} &amp; 0 \end{array} \right) \\ =: \left( \begin{array}{cc} 0 &amp; G \\ G ^ {T} &amp; 0 \end{array} \right). \\ \end{array}
$$

So the eigenvalues of  $T$  are the  $t$  pairs  $\pm \sigma_{i}$ , with  $n - 2t$  additional zero eigenvalues if  $n &gt; 2t$ , where  $\sigma_{i}, i = 1, \dots, t$  are the non-zero singular values of  $G$ ; see (Golub and Loan 2013). It is known from Theorem 1 in Zheng et al. (2020) that  $\sigma_{i} \in [0,1)$  for  $i = 1, 2, \dots, t$ , proving that

$$
\rho (T) = \max  | \lambda (T) | \leq \max  _ {1 \leq i \leq t} \sigma_ {i} &lt;   1.
$$

□

# 5 Numerical experiments

In this section, we report numerical experiments to illustrate the efficiency of the SMLR preconditioner with iterative correction for solving large sparse linear systems arising from 2D and 3D PDEs. The code was written in C/C++ and compiled by the Intel C++ compiler with -O3 optimization. All the experiments were run on the Mesabi Linux cluster with a single node that has 24 cores at the Minnesota Supercomputing Institute. In our tests, the PartGraphKway from METIS (Karypis and Kumar 1998) package was used to partition the original coefficient matrix  $A_0$  in (1.1). In the numerical results, the time to build up the preconditioner reported comes from the factorizations of block diagonal submatrices of the reordered coefficient matrix and the computation of the low-rank correction terms. The reordering time for the original matrix was regarded as preprocessing and was not reported in the numerical results.

In actual computations, the right-hand-side vector  $b$  was chosen such that  $Ae = b$  with  $e$  being a random vector generated in standard normal distribution. The initial iteration vectors used were zero vectors for all the tests. The following notations are used in the remaining part of this section:

- sparsity:  $\frac{nnz(prec)}{nnz(A)}$ ; the sparsity of preconditioners relative to  $A$ ,
- Iter: the number of iterations of the preconditioned GMRES or the preconditioned CG required for relative residual smaller than  $10^{-6}$ . In addition, we use “-” to indicate that the preconditioned GMRES method or the preconditioned CG method did not converge after 300 iterations were used;
- p-t: the CPU time to build the preconditioner, i.e., the reordering time and the time of computing the low-rank correction terms.
- i-t: the CPU time of iteration procedure. We denote it by “-” if the preconditioned GMRES or preconditioned CG did not converge after 300 iterations.
- t-t: the CPU time to build and apply SMLR preconditioner with iterative correction.

Springer

---

A Schur complement based multicoloring low-rank...

Table 2 The iterations and CPU time for solving (5.1) with shift  $s = 0.16$  and  $\alpha = [0.1, 0.1, 0.1]$  on a  $32^3$  grid using the GMRES method with the SMLR preconditioner with iterative correction by taking  $m = 5$ . We take  $n_d = 20$ , the threshold  $10^{-2}$  used in the ILU factorization, and the rank  $r_k = 5$  for the low-rank correction

|  tol0 | Iter | sparsity (ILU) | sparsity (Low-rank) | p-t | i-t | t-t  |
| --- | --- | --- | --- | --- | --- | --- |
|  0.2 | 67 | 2.64 | 1.76 | 0.09 | 4.10 | 4.19  |
|  0.1 | 62 | 2.64 | 1.76 | 0.09 | 3.83 | 3.92  |
|  0.05 | 58 | 2.64 | 1.76 | 0.10 | 3.65 | 3.75  |
|  0.01 | 54 | 2.64 | 1.76 | 0.15 | 3.50 | 3.65  |
|  0.005 | 52 | 2.64 | 1.76 | 0.11 | 3.55 | 3.66  |
|  0.001 | 49 | 2.64 | 1.76 | 0.10 | 3.67 | 3.77  |
|  0.0005 | 47 | 2.64 | 1.76 | 0.09 | 3.80 | 3.89  |
|  0.0001 | 46 | 2.64 | 1.76 | 0.10 | 3.87 | 3.97  |

-  $r_k$ : the prescribed rank in the low-rank correction terms.
-  $n_d$ : the number of subdomains used in the partition.
-  $\mathrm{tol}_0$ : the threshold used to solve the linear systems with the coefficient matrices being the Schur complement  $\overline{S_i}$ ,  $i = 1, 2, \ldots, c$  in (2.14).
- its0: the number of iterations for solving the linear systems with the coefficient matrices being the Schur complement  $\overline{S}_i$ ,  $i = 1,2,\ldots ,c$  in (2.14).
-  $m$ : the iteration number of the iterative correction scheme.

For the SPD matrices, we compare the SMLR preconditioner with iterative correction with the IC factorization with the threshold dropping, i.e., ICT, and the MSLR preconditioner (Xi et al. 2016). We used the CG method (Hestenes and Stiefel 1952) for solving the preconditioned linear systems. For other general sparse linear systems, we compare the SMLR preconditioner with iterative correction with the ILU factorization with the threshold dropping, i.e., ILUT, and the GMSLR preconditioner (Dillon et al. 2018). We used the GMRES (Saad and Schultz 1986) method for the preconditioned linear systems. In the experiments, we used OpenMP (Board 2011) to realize parallelizations of SMLR, MSLR and GMSLR preconditioners.

# 5.1 Experiment 1

Consider the nonself-adjoint PDE problem

$$
- \triangle u - \alpha \cdot \nabla u - \beta u = f \text {i n} \Omega ,
$$

$$
u = 0 \text {o n} \partial \Omega , \tag {5.1}
$$

where  $\Omega = (0,1)^3$  and  $\alpha \in R^3$ . This is a shifted convection-diffusion equation. Discretization using finite differences with the standard 7-point stencil in 3 dimensions leads to a nonsymmetric sparse linear system.

# 5.1.1 Effect of  $\mathsf{tol}_0$  and its0

One important effect we need to consider is the threshold used for solving the linear systems with the coefficient matrix being the Schur complement in (2.14). We study this factor on

Springer

A

---

Page 14 of 21

Q. Zheng

Table 3 The iterations and CPU time for solving (5.1) with  $s = 0.16$  and  $\alpha = [0.1, 0.1, 0.1]$  on a  $32^3$  grid with the GMRES method with the SMLR preconditioner with iterative correction by taking  $m = 5$ . We take  $n_d = 20$  and the threshold  $10^{-2}$  used in the ILU factorizations

|  its0 | Iter | p-t | i-t | t-t  |
| --- | --- | --- | --- | --- |
|  0 | 53 | 0.17 | 4.83 | 5.00  |
|  1 | 42 | 0.15 | 3.80 | 3.95  |
|  2 | 39 | 0.15 | 3.55 | 3.70  |
|  3 | 35 | 0.15 | 3.58 | 3.73  |
|  4 | 30 | 0.16 | 3.62 | 3.78  |

the SMLR preconditioner with iterative correction by solving problem (5.1) with  $s = 0.16$  and  $\alpha = 0.1^3$  on a  $32^3$  grid, where we shifted the discretized convection-diffusion operator by  $sI$  with  $s = \beta^2 h$  and  $h$  being the mesh size. We set the iteration number  $m = 5$  of iterative correction scheme. The numerical results are shown in Table 2. From it, we see a steady improvement in iteration numbers as  $\mathrm{tol}_0$  reduces from 0.2 to 0.0001. This is because a smaller threshold results in a better approximation to the solution of equation (2.14) and thus makes GMRES consume fewer iterations. In the meantime, we observe that the time to compute the solution of (2.14) increases after  $\mathrm{tol}_0 &lt; 0.01$ , indicating that the threshold used for (2.14) should not be taken to be too small in computations. For this example, an optimal choice for  $\mathrm{tol}_0$  is 0.01, and for it the total CPU time is the least.

Besides, we found that the effect of iteration steps  $\mathrm{its}_0$  used to solve (2.14) in the SMLR preconditioner with iterative correction is similar to that of  $\mathrm{tol}_0$ . This is verified with the results in Table 3, where we take  $\mathrm{tol}_0 = 10^{-2}$ , and the sparsity factors for the ILU factorizations and low-rank correction terms were omitted since they are the same as those in Table 2. An optimal choice for  $\mathrm{its}_0$  is 2 for this test, where the iteration time and the total CPU time is minimal.

# 5.1.2 Effect of  $m$

We now investigate the performance of the SMLR preconditioner with iterative correction when its iteration number  $m$  varies. As is seen from Table 4, the iteration number Iter used by GMRES decreases from 109 to 33 considerably as  $m$  increases from 0 to 13. This illustrates that the iterative correction can improve the effectiveness of the SMLR preconditioner substantially. On the other hand, the cost of applying the iterative correction increases with  $m$  increasing, as indicated by Figure 3. From the figure, we see that the total CPU time first decreases as  $m$  increases from 0 to 5, and then increases as  $m$  increases from 5 to 13. For this test problem, the optimal number of correction steps is  $m = 5$ , which results in the least iteration time i-t and total CPU time t-t. In the remaining tests, we set  $m = 5$ , if not specially specified.

# 5.2 Experiment 2

Consider the self-adjoint PDE problem

$$
- \triangle u - \beta u = f \text {i n} \Omega ,
$$

$$
u = 0 \text {o n} \partial \Omega . \tag {5.2}
$$

Springer

---

A Schur complement based multicoloring low-rank...

Table 4 The iterations and CPU time for solving (5.1) with  $s = 0.16$  and  $\alpha = [0.1, 0.1, 0.1]$  on a  $32^3$  grid using the GMRES method with the SMLR preconditioner with iterative correction. We take  $n_d = 20$  and  $\mathrm{its}_0 = 2$ , and both the thresholds in the ILU factorizations and  $\mathrm{tol}_0$  are fixed to  $10^{-2}$

|  m | Iter | p-t | i-t | t-t  |
| --- | --- | --- | --- | --- |
|  0 | 109 | 0.18 | 6.62 | 6.80  |
|  1 | 85 | 0.18 | 4.83 | 5.02  |
|  3 | 59 | 0.17 | 3.35 | 3.52  |
|  5 | 49 | 0.18 | 2.84 | 3.02  |
|  7 | 42 | 0.18 | 2.98 | 3.16  |
|  9 | 36 | 0.16 | 3.01 | 3.17  |
|  11 | 34 | 0.18 | 3.29 | 3.37  |
|  13 | 33 | 0.17 | 3.88 | 3.64  |

![img-2.jpeg](img-2.jpeg)
Fig. 3 The time to build the preconditioner and the iteration time with respect to different  $m$

# 5.2.1 Effect of  $n_d$

The number  $n_d$  of subdomains used in the partition is also an important factor we need to consider. To show the effect of this factor, we solve (5.2) with  $\beta = 0$  on a  $50^3$  grid. As  $n_d$  increases from 10 to 60, it is seen from Table 5 that the iteration number Iter has slight fluctuations. Meanwhile, the sparsity factor from the low-rank terms increases monotonically while the sparsity factor from the IC factorizations decreases. This is because a bigger  $n_d$  leads to a larger number of colors, which will cause more low-rank correction terms. On the other hand, a larger  $n_d$  results in a smaller size of each block diagonal matrix, which reduces the storage of the IC factorizations. We find that  $n_d = 30$  is optimal for this problem. Therefore, we set  $n_d = 30$  in the rest of experiments.

Springer

JBMC

---

Page 16 of 21

Q. Zheng

Table 5 The sparsity factor, iterations and CPU time for solving (5.2) with  $s = 0$  on a  $50^3$  grid using the CG method with the SMLR preconditioner with iterative correction by taking  $m = 5$ . We take  $r_k = 5$  and both the thresholds used in the IC factorization and  $tol_0$  as  $10^{-2}$

|  nd | sparsity (ILU) | sparsity (Low-rank) | sparsity (total) | Iter | p-t | i-t  |
| --- | --- | --- | --- | --- | --- | --- |
|  10 | 2.81 | 1.16 | 3.97 | 10 | 0.47 | 2.21  |
|  20 | 2.75 | 1.43 | 4.18 | 10 | 0.70 | 2.37  |
|  30 | 2.70 | 1.74 | 4.44 | 10 | 0.70 | 2.19  |
|  40 | 2.66 | 2.03 | 4.69 | 10 | 0.71 | 2.39  |
|  50 | 2.63 | 2.12 | 4.75 | 11 | 0.80 | 3.06  |
|  60 | 2.61 | 2.18 | 4.79 | 10 | 0.75 | 2.75  |

# 5.2.2 Effect of  $r_k$

Now we study the effect of the rank  $r_k$  used in the low-rank correction on the performance of the SMLR preconditioner with iterative correction. To illustrate this, we solve the same test problem as in Section 5.2.1 with different values for the rank  $r_k$ . In the experiments, we took  $m = 5$ . The test problem (5.2) becomes more difficult to solve with a larger shift  $s$  since the indefiniteness of the matrix becomes higher. Consequently, we anticipate that the iterations Iter and computing time increase. This is verified with the numerical results in Table 6 when  $s = \beta^2 h$  increases from 0 to 0.15. As Table 6 indicates, if the rank  $r_k$  increases from 0 to 10, the iteration number Iter and the iteration time i-t will decrease. This is because larger ranks result in more accurate approximations to the coefficient matrix of the linear system (2.9). On the other hand, we observe from Table 6 that the CPU time p-t of constructing preconditioners increases when the rank becomes larger, this is because more time is needed to compute the low-rank correction terms for a higher rank. Meanwhile, a higher rank also needs more storage for the low-rank correction terms. The results in the table suggest us to take  $r_k$  between 2 and 5 in computations.

# 5.2.3 A general comparison of the SMLR preconditioner and some other preconditioners

The previous numerical results have suggested us to take  $\mathrm{tol}_0 = 0.01$ ,  $\mathrm{its}_0 = 2m = 5$ ,  $n_d = 30$  and  $r_k$  between 2 and 5, which are experimentally optimal. In this subsection, we use these choices in the SMLR preconditioner with iterative correction, and compare its preconditioning effect with some other commonly used preconditioners on the linear systems obtained by discretizing (5.2) with different meshes and  $\beta$ . We will take  $\beta = 0$  and some  $\beta &gt; 0$  for (5.2), respectively, which lead to the SPD and indefinite matrices, respectively. We set  $r_k = 2$  and 5 for the matrices with  $\beta = 0$  and  $\beta &gt; 0$ , respectively.

The numerical results for 2D problems and 3D problems are reported in Tables 7 and 8, respectively. Table 7 indicates that the SMLR preconditioner with iterative correction outperforms ICT, MSLR, ILUT and GMSLR preconditioners when they have almost the same sparsity factors since the iteration number Iter and the CPU time for the former are fewer than the counterparts of the latter four preconditioners. Table 8 illustrates that the SMLR preconditioner with iterative correction is superior to the other four preconditioners. Particularly, the GMRES method preconditioned by ILUT and GMSLR failed to converge for the linear systems with grid  $1024 \times 1024$  ( $s = 0.005$ ) and grid  $128 \times 128 \times 128$  ( $s = 0.04$ ),

Springer

---

A Schur complement based multicoloring low-rank...

Table 6 The sparsity factor, iterations and CPU time for solving (5.2) on a  $50^{3}$  grid using the GMRES method with the SMLR preconditioner with iterative correction by taking  $m = 5$ . We take the thresholds used in the ILU factorization and  $tol_0$  as  $10^{-2}$

|  s | r_k=0 |   |   |   | r_k=2 |   |   |   | r_k=5 |   |   |   | r_k=10  |   |   |   |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
|   |  sparsity | Iter | p-t | i-t | sparsity | Iter | p-t | i-t | sparsity | Iter | p-t | i-t | sparsity | Iter | p-t | i-t  |
|  0.00 | 2.68 | 105 | 0.40 | 1.15 | 4.44 | 9 | 0.65 | 0.98 | 7.06 | 8 | 0.78 | 0.85 | 11.43 | 7 | 0.90 | 0.69  |
|  0.05 | 2.70 | 42 | 0.68 | 6.50 | 4.78 | 38 | 0.76 | 5.87 | 7.81 | 27 | 0.99 | 5.44 | 12.90 | 23 | 1.12 | 4.80  |
|  0.15 | 2.75 | 116 | 0.91 | 12.03 | 4.80 | 107 | 1.11 | 11.68 | 7.83 | 95 | 1.25 | 10.48 | 12.93 | 93 | 1.32 | 9.47  |

Springer

---

Page 18 of 21

Q. Zheng

Table 7 Comparison of SMLR, ICT/ILUT and MSLR/GMSLR preconditioners for solving symmetric positive definite/indefinite linear systems from the 2D PDEs using the CG/GMRES method, where “-” indicates that the method did not converge after 300 iterations were used and “lev” denotes the level number of multilevel

|  Mesh | s | SMLR |   |   |   | ICT |   |   |   | MSLR  |   |   |   |   |   |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
|   |   |  sparsity | Iter | p-t | i-t | sparsity | Iter | p-t | i-t | lev | rk | sparsity | Iter | p-t | i-t  |
|  2562 | 0 | 3.09 | 20 | 0.05 | 0.12 | 3.37 | 55 | 0.03 | 0.43 | 5 | 8 | 3.11 | 35 | 0.05 | 0.21  |
|  5122 | 0 | 3.19 | 32 | 0.50 | 2.67 | 3.38 | 55 | 0.26 | 3.81 | 7 | 8 | 3.15 | 72 | 0.13 | 3.20  |
|  10242 | 0 | 3.37 | 52 | 1.92 | 10.23 | 3.39 | 122 | 0.64 | 19.97 | 9 | 8 | 3.18 | 117 | 0.59 | 15.99  |
|  Mesh | s | SMLR |   |   |   | ILUT |   |   |   | GMSLR  |   |   |   |   |   |
|   |   |  sparsity | Iter | p-t | i-t | sparsity | Iter | p-t | i-t | lev | rk | sparsity | Iter | p-t | i-t  |
|  2562 | 0.02 | 3.09 | 171 | 0.19 | 0.81 | 3.37 | 181 | 0.05 | 1.63 | 5 | 16 | 3.18 | 270 | 0.06 | 1.25  |
|  5122 | 0.01 | 3.14 | 208 | 0.53 | 11.65 | 3.08 | 298 | 0.20 | 17.90 | 10 | 16 | 3.30 | 279 | 0.22 | 15.88  |
|  10242 | 0.005 | 3.37 | 167 | 1.52 | 24.01 | 3.30 | - | 2.24 | - | 13 | 16 | 3.38 | - | 2.30 | -  |

Springer

---

A Schur complement based multicoloring low-rank...

Table 8 Comparison of SMLR, ICT/ILUT and MSLR/GMSLR preconditioners for solving symmetric positive definite/indefinite linear systems from the 3D PDEs using the CG/GMRES method

|  Mesh | s | SMLR |   |   |   | ICT |   |   |   | MSLR  |   |   |   |   |   |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
|   |   |  sparsity | Iter | p-t | i-t | sparsity | Iter | p-t | i-t | lev | rk | sparsity | Iter | p-t | i-t  |
|  323 | 0 | 3.08 | 8 | 0.09 | 0.12 | 3.06 | 23 | 0.29 | 0.30 | 7 | 8 | 3.10 | 15 | 0.10 | 0.20  |
|  643 | 0 | 2.80 | 12 | 0.12 | 0.98 | 2.96 | 26 | 0.26 | 2.03 | 10 | 8 | 3.09 | 24 | 0.30 | 1.53  |
|  1283 | 0 | 2.87 | 18 | 1.46 | 7.09 | 2.98 | 41 | 2.16 | 20.02 | 13 | 8 | 3.03 | 27 | 2.08 | 11.08  |
|  Mesh | s | SMLR |   |   |   | ILUT |   |   |   | GMSLR  |   |   |   |   |   |
|   |   |  sparsity | Iter | p-t | i-t | sparsity | Iter | p-t | i-t | lev | rk | sparsity | Iter | p-t | i-t  |
|  323 | 0.16 | 3.51 | 47 | 0.18 | 0.24 | 3.06 | 85 | 0.03 | 0.51 | 7 | 16 | 3.57 | 75 | 0.11 | 0.35  |
|  643 | 0.08 | 2.80 | 127 | 0.39 | 10.09 | 3.00 | 208 | 0.45 | 19.89 | 10 | 16 | 3.19 | 153 | 1.04 | 15.63  |
|  1283 | 0.04 | 3.33 | 233 | 3.50 | 20.06 | 2.98 | - | 10.23 | - | 13 | 16 | 3.43 | - | 5.32 | -  |

Springer

---

Page 20 of 21

Q. Zheng

after 300 iterations were used up. We notice that these two matrices have 394 and 217 negative eigenvalues, respectively.

# 6 Conclusion

A general large sparse linear system can be transformed into several smaller linear systems, so that they can be solved in parallel by a suitable Krylov subspace iterative method. To accelerate the iterative method, we have proposed an efficient and effective low-rank correction parallel preconditioner, i.e., SMLR, for this purpose. The preconditioner is based on the Schur complement combined with multicoloring ordering, and the inverse of the "local" Schur complement corresponding to each color is approximated via a low-rank correction term. To enhance the effectiveness of SMLR, we have introduced an iterative correction into it. The numerical experiments have shown the effectiveness of the SMLR with iterative correction and its superiority to some popularly used preconditioners including ILU and IC.

Acknowledgements I thank the referees for their helpful comments, which inspired me to improve the presentation considerably.

# Declarations

Conflict of interest The author declares that she has no conflict of interest.

# References

Benzi M, Tuma M (1998) A sparse approximate inverse preconditioner for nonsymmetric linear systems. SIAM J Sci Comput 19:968-994
Board OAR (2011) OpenMP application program interface. Version 3.1
Chow E, Saad Y (1998) Approximate inverse preconditioners via sparse-sparse iterations. SIAM J Sci Comput 19:995-1023
Dillon G, Kalantzis V, Xi Y, Saad Y (2018) A hierarchical low-rank schur complement preconditioner for indefinite linear systems. SIAM J Sci Comput 40:A2234-A2252
Golub GH, Loan CFV (2013) Matrix computations, 4th edn. Johns Hopkins University Press, Baltimore, MD
Grote M, Huckle T (1997) Parallel preconditioning with sparse approximate inverses. SIAM J Sci Comput 18:838-853
Hénon P, Saad Y (2006) A parallel multistage ILU factorization based on a hierarchical graph decomposition. SIAM J Sci Comput 28:2266-2293
Haws JC, Benzi M, Tuma M (2000) Preconditioning highly indefinite and nonsymmetric matrices. SIAM J Sci Comput 22:1333-1353
Hestenes MR, Stiefel EL (1952) Methods of conjugate gradients for solving linear systems. J Res Nat Bur Stands 49:409-436
Jia Z, Zhu B (2009) A power sparse approximate inverse preconditioning procedure for large linear systems. Numer Linear Algebra Appl 16:259-299
Jia Z, Zhu B (2013) Robust dropping criteria for  $F$ -norm minimization based sparse approximate inverse preconditioning. BIT Numer Math 53:959-985
Karypis G, Kumar V (1998) A fast and high quality multilevel scheme for partitioning irregular graphs. SIAM J Sci Comput 20:359-392
Li R, Saad Y (2013) Divide and conquer low-rank preconditioners for symmetric matrices. SIAM J Sci Comput 35:A2069-A2095
Li R, Xi Y, Saad Y (2016) Schur complement-based domain decomposition preconditioners with low-rank corrections. Numer Linear Algebra Appl 23:706-729
Saad Y (1994) ILUT: a dual threshold incomplete ILU factorization. Numer Linear Algebra Appl 1:387-402
Saad Y (2003) Iterative methods for sparse linear systems, 2nd edn. SIAM, Philadelphia, PA

Springer

---

A Schur complement based multicoloring low-rank...

Page 21 of 21

Saad Y, Schultz MH (1986) GMRES: a generalized minimal residual algorithm for solving nonsymmetric linear systems. SIAM J Sci Statist Comput 7:856-869
Xi Y, Li R, Saad Y (2016) An algebraic multilevel preconditioner with low-rank corrections for sparse symmetric matrices. SIAM J Matrix Anal Appl 37:235-259
Zheng Q, Xi Y, Saad Y (2020) Multicoloring low-rank correction preconditioner for general sparse linear systems. Numer Linear Algebra Appl 27:e2316

Publisher's Note Springer Nature remains neutral with regard to jurisdictional claims in published maps and institutional affiliations.

Springer Nature or its licensor (e.g. a society or other partner) holds exclusive rights to this article under a publishing agreement with the author(s) or other rightsholder(s); author self-archiving of the accepted manuscript version of this article is solely governed by the terms of such publishing agreement and applicable law.

Springer

JB/AC
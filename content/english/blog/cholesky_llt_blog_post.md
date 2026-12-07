---
title: "Cholesky Decomposition: The Math Behind Eigen's LLT"
meta_title: "Cholesky Decomposition in Eigen: LLT Explained"
description: "A practical derivation of Cholesky factorization, with Eigen examples for linear systems, Kalman filters, Mahalanobis distance, and Gaussian likelihoods."
date: 2026-06-10T05:00:00Z
author: "Navid Mousavi"
tags: ["mathematics", "Cholesky", "linear algebra", "matrix manipulation", "Kalman filter", "Eigen", "CPP"]
draft: false
---

When working with covariance matrices in a Kalman filter, the same calculations appear again and again: solve a system such as \(Sx=b\), evaluate a quadratic form such as \(\nu^T S^{-1}\nu\), or calculate a Gaussian likelihood.

The equations often contain \(S^{-1}\), so it is tempting to write `S.inverse()` in the code. But most of the time, we do not need the inverse itself. We need to solve a system that contains the matrix.

I find it helpful to separate the notation in the equation from the operation the code actually needs to perform.

Cholesky factorization gives us a practical way to do that when the matrix is symmetric and positive definite. Before getting into the math, it helps to know the practical problem behind Cholesky's name.

#### The surveying problem behind the name

[André-Louis Cholesky](https://en.wikipedia.org/wiki/Andr%C3%A9-Louis_Cholesky) was a French army officer and mathematician who worked in the Geodetic Section of the Army Geographic Service. At the start of the twentieth century, France was revising its triangulation network. Surveyors used connected triangles to map the land, and the measurements did not fit together perfectly. Each angle and distance had some error, so the measurements had to be adjusted together to produce a consistent map. Cholesky worked on making those calculations faster and more precise. The [École Polytechnique archive](https://www.polytechnique.edu/bibliotheque/actualites/cholesky-andre-x1895) describes his work in geodesy and the new calculation method he developed for the triangulation effort.

Those adjustments led to least-squares equations. If the measured data are represented by an overdetermined system \(Mx\approx y\), the least-squares solution minimizes \(\lVert Mx-y\rVert_2^2\) and satisfies the normal equations

\[
M^T Mx = M^T y.
\]

The matrix \(M^T M\) is symmetric. If the columns of \(M\) are independent, it is also positive definite, because for any nonzero vector \(v\),

\[
v^T M^T Mv = \lVert Mv\rVert_2^2 > 0.
\]

That is the connection to the factorization: the normal equations produced exactly the kind of matrix that Cholesky's method could handle. I like this part of the story because it makes the method feel less like a formula invented for a textbook. It came from a practical problem: reconciling many imperfect measurements.

Cholesky never published the method during his lifetime. He died in 1918, and his colleague Ernest Benoit published the procedure in 1924. The original account described the calculations step by step; the compact matrix notation \(A=LL^T\) that we use today makes the structure easier to see. [MacTutor's biography](https://mathshistory.st-andrews.ac.uk/Biographies/Cholesky/) and a [historical study of the method](https://journals.openedition.org/sabix/pdf/521#page=13) discuss its development and posthumous publication.

There is one thing to keep in mind when connecting this history to modern least squares: forming \(M^T M\) squares the condition number, so an ill-conditioned problem can lose accuracy. I mention the normal equations to explain Cholesky's original setting; Eigen recommends methods such as `CompleteOrthogonalDecomposition` for solving least-squares problems directly ([Eigen documentation](https://libeigen.gitlab.io/eigen/docs-master/group__LeastSquares.html)).

Today, this same matrix structure appears in estimation. In a Kalman filter, a valid state covariance P and positive definite measurement-noise covariance R give an innovation covariance \(S=HPH^T+R\) that is symmetric positive definite. That is the thread of the rest of the article: first, why formulas containing \(S^{-1}\) do not require us to form the inverse; then, how the Cholesky factor turns one system into two triangular solves; finally, how Eigen reuses it for the gain, Mahalanobis distance, and likelihood.

#### Why avoid an explicit inverse?

Suppose a Kalman filter gives us the innovation covariance

\[
S = HPH^T + R
\]

and the gain

\[
K = PH^T S^{-1}.
\]

A Gaussian likelihood also contains the quadratic form

\[
\nu^T S^{-1}\nu.
\]

Both expressions are mathematically correct. In code, however, computing the entire inverse is usually unnecessary. For the quadratic form, we only need the result of solving \(Sx=\nu\). For the gain, we need to solve a system with a matrix right-hand side.

With a Cholesky factorization, we factor \(S\) once and reuse that factor for each calculation. For a dense \(n \times n\) matrix, the factorization takes about \(n^3/3\) operations; each triangular solve then takes about \(n^2\) operations per right-hand side. This is especially useful when several calculations use the same \(S\). The [LAPACK Cholesky algorithm](https://netlib.org/lapack/lawnspdf/lawn161.pdf#page=4) gives the same operation count.

#### What Cholesky factorization means

For a real symmetric positive definite matrix \(A\), Cholesky factorization writes

\[
A = LL^T,
\]

where \(L\) is lower triangular and its diagonal entries are positive.

A matrix is **positive definite** when

\[
x^T A x > 0
\]

for every nonzero vector \(x\). Substituting \(A=LL^T\) gives

\[
x^T A x = x^TLL^Tx = \lVert L^Tx\rVert_2^2.
\]

So the quadratic form is the squared length of \(L^Tx\). This is one way to see why the factorization is tied to positive definiteness.

For a real symmetric positive definite matrix, the lower triangular factor with positive diagonal is unique. This article uses real matrices, so the transpose is \(L^T\). For complex matrices, the corresponding factorization uses the conjugate transpose.

#### Derive the factor for a \(2 \times 2\) matrix

Start with a general symmetric matrix and a lower triangular factor:

\[
A =
\begin{bmatrix}
a & b \\
b & c
\end{bmatrix},
\qquad
L =
\begin{bmatrix}
\ell_{11} & 0 \\
\ell_{21} & \ell_{22}
\end{bmatrix}.
\]

Multiplying \(L\) by its transpose gives

$$
\begin{aligned}
LL^T
&=
\begin{bmatrix}
\ell_{11} & 0 \\
\ell_{21} & \ell_{22}
\end{bmatrix}
\begin{bmatrix}
\ell_{11} & \ell_{21} \\
0 & \ell_{22}
\end{bmatrix} \\
&=
\begin{bmatrix}
\ell_{11}^2 & \ell_{11}\ell_{21} \\
\ell_{11}\ell_{21} & \ell_{21}^2+\ell_{22}^2
\end{bmatrix}.
\end{aligned}
$$

Matching the corresponding entries in \(A\) gives

$$
\begin{aligned}
\ell_{11}^2 &= a, \\
\ell_{11}\ell_{21} &= b, \\
\ell_{21}^2+\ell_{22}^2 &= c.
\end{aligned}
$$

Because the diagonal entries of \(L\) are positive, we choose the positive square roots:

$$
\begin{aligned}
\ell_{11} &= \sqrt{a}, \\
\ell_{21} &= \frac{b}{\sqrt{a}}, \\
\ell_{22} &= \sqrt{c-\frac{b^2}{a}}.
\end{aligned}
$$

For this factor to exist, both square roots must be real and positive. For a \(2 \times 2\) symmetric matrix, that is equivalent to

\[
a>0
\qquad\text{and}\qquad
ac-b^2>0.
\]

The second condition is the positive determinant condition. It also makes the last radicand positive because

\[
c-\frac{b^2}{a} = \frac{ac-b^2}{a}.
\]

##### Work through a numerical example

Take

\[
A =
\begin{bmatrix}
4 & 2 \\
2 & 3
\end{bmatrix}.
\]

It is symmetric. Its leading entry is \(4>0\), and its determinant is \(4\cdot3-2\cdot2=8>0\), so it is positive definite.

Using the formulas above,

$$
\begin{aligned}
\ell_{11} &= \sqrt{4}=2, \\
\ell_{21} &= \frac{2}{2}=1, \\
\ell_{22} &= \sqrt{3-\frac{2^2}{4}}=\sqrt{2}.
\end{aligned}
$$

Therefore,

\[
L =
\begin{bmatrix}
2 & 0 \\
1 & \sqrt{2}
\end{bmatrix}.
\]

Multiplying it out confirms the result:

$$
\begin{aligned}
LL^T &=
\begin{bmatrix}
2 & 0 \\
1 & \sqrt{2}
\end{bmatrix}
\begin{bmatrix}
2 & 1 \\
0 & \sqrt{2}
\end{bmatrix} \\
&=
\begin{bmatrix}
4 & 2 \\
2 & 3
\end{bmatrix}
=A.
\end{aligned}
$$

This small example contains the same steps used for larger matrices: compute one diagonal entry, use it to find the entries below it, and continue through the matrix.

##### The same equations work for larger matrices

For a larger matrix, each entry of \(A=LL^T\) is a sum of products:

\[
a_{ij} = \sum_{k=1}^{\min(i,j)} \ell_{ik}\ell_{jk}.
\]

We can use this relation one column at a time. Once the earlier columns of \(L\) are known, the next diagonal entry is

\[
\ell_{jj} = \sqrt{a_{jj}-\sum_{k=1}^{j-1}\ell_{jk}^2},
\]

and the entries below it are

\[
\ell_{ij} = \frac{a_{ij}-\sum_{k=1}^{j-1}\ell_{ik}\ell_{jk}}{\ell_{jj}},
\qquad i>j.
\]

The quantity under each square root is the part of the diagonal that remains after accounting for the previous columns. For a positive definite matrix it is positive in exact arithmetic. In floating-point arithmetic, a zero or negative value is one reason the factorization can fail. Eigen handles these calculations for us; the formulas help explain what `LLT` is doing.

#### Solve a system with two triangular solves

Now suppose we want to solve

\[
Ax=b.
\]

Since \(A=LL^T\), we have

\[
LL^Tx=b.
\]

Define \(y=L^Tx\). We can then solve the system in two steps:

\[
Ly=b,
\qquad
L^Tx=y.
\]

The first is solved by **forward substitution** because \(L\) is lower triangular. The second uses **backward substitution** because \(L^T\) is upper triangular.

For the matrix above, let \(b=[1,1]^T\). The first solve is

$$
\begin{aligned}
2y_1 &= 1
&\Rightarrow y_1 &= \frac{1}{2}, \\
y_1+\sqrt{2}y_2 &= 1
&\Rightarrow y_2 &= \frac{\sqrt{2}}{4}.
\end{aligned}
$$

Then solve \(L^Tx=y\):

$$
\begin{aligned}
\sqrt{2}x_2 &= \frac{\sqrt{2}}{4}
&\Rightarrow x_2 &= \frac{1}{4}, \\
2x_1+x_2 &= \frac{1}{2}
&\Rightarrow x_1 &= \frac{1}{8}.
\end{aligned}
$$

So \(x=[1/8,1/4]^T\). Checking the original system gives \(Ax=[1,1]^T=b\).

Eigen performs these triangular solves when we call `llt.solve(b)`:

```cpp
#include <Eigen/Dense>
#include <iostream>

int main()
{
    Eigen::Matrix2f A;
    A << 4.0f, 2.0f,
         2.0f, 3.0f;

    Eigen::Vector2f b;
    b << 1.0f, 1.0f;

    Eigen::LLT<Eigen::Matrix2f> llt(A);
    if (llt.info() != Eigen::Success)
    {
        std::cerr << "Cholesky factorization failed\n";
        return 1;
    }

    Eigen::Vector2f x = llt.solve(b);
    std::cout << "x =\n" << x << '\n';
}
```

#### Use Eigen's `LLT` factorization

The general pattern is the same when the matrix size is not known at compile time:

```cpp
Eigen::LLT<Eigen::MatrixXf> llt(S);
if (llt.info() != Eigen::Success)
{
    // S was not successfully factorized
}

Eigen::VectorXf x = llt.solve(b);
```

`llt.solve(b)` solves \(Sx=b\) without forming \(S^{-1}\). If there are multiple right-hand sides, put them in the columns of a matrix and solve them together:

```cpp
Eigen::MatrixXf X = llt.solve(B);
```

To inspect the factor, use `matrixL()`:

```cpp
Eigen::MatrixXf L = llt.matrixL();
```

Then \(S\) is approximately \(LL^T\). Numerical rounding means the reconstruction may not match the original matrix bit for bit.

Eigen's default `LLT` uses the lower triangle of the input matrix. The matrix should still be symmetric; Eigen does not compare the two triangles or repair a mismatch. If a matrix is supposed to be symmetric but has a small rounding asymmetry, one option is to form a separate symmetric copy:

```cpp
Eigen::MatrixXf S_symmetric = 0.5f * (S + S.transpose());
Eigen::LLT<Eigen::MatrixXf> llt(S_symmetric);
```

I would only do this for small rounding differences. If the two triangles differ substantially, it is better to find out why before factorizing the matrix.

#### Reuse the factor in a Kalman filter

In a Kalman filter, the innovation is

\[
\nu = z-H\hat{x},
\]

and its covariance is

\[
S = HPH^T+R.
\]

Here \(P\) is the state covariance and \(R\) is the measurement-noise covariance. If \(P\) is positive semidefinite and \(R\) is positive definite, then \(S\) is positive definite. For any nonzero vector \(u\),

\[
u^TSu = (H^Tu)^TP(H^Tu)+u^TRu > 0,
\]

because the first term is nonnegative and the second is positive. That is why `LLT` is a natural choice for a well-formed innovation covariance.

##### Compute the Kalman gain without an inverse

The gain is usually written

\[
K = PH^T S^{-1}.
\]

We want to get \(K\) from a solve. Solve for a matrix \(X\) in \(SX=HP\). Then

$$
\begin{aligned}
X &= S^{-1}HP, \\
X^T &= P^T H^T S^{-T}, \\
&= PH^T S^{-1},
\end{aligned}
$$

where the last equality uses the symmetry of \(P\) and \(S\). So \(K=X^T\).

```cpp
Eigen::LLT<Eigen::MatrixXf> llt(S);
if (llt.info() != Eigen::Success)
{
    // handle a covariance matrix that is not positive definite
}

Eigen::MatrixXf X = llt.solve(H * P);
Eigen::MatrixXf K = X.transpose();
```

The dimensions matter here: if \(S\) is \(m\times m\), then \(H\) is \(m\times n\), and \(P\) is \(n\times n\). Therefore \(HP\) is a valid \(m\times n\) right-hand side for the solve.

##### Compute the Mahalanobis distance

A Gaussian likelihood uses the quadratic form

\[
q=\nu^T S^{-1}\nu.
\]

Instead of building the inverse, solve \(Sw=\nu\). Then \(q=\nu^Tw\). The same quantity can be understood from the Cholesky factor:

$$
\begin{aligned}
q
&= \nu^T L^{-T}L^{-1}\nu \\
&= (L^{-1}\nu)^T(L^{-1}\nu) \\
&= \lVert L^{-1}\nu\rVert_2^2.
\end{aligned}
$$

This also shows why \(q\) is nonnegative when \(S\) is positive definite.

```cpp
Eigen::VectorXf w = llt.solve(nu);
float mahalanobis_squared = nu.dot(w);
```

##### Compute the log-determinant

The Gaussian normalization also uses \(\det(S)\). From \(S=LL^T\),

$$
\begin{aligned}
\det(S)
&= \det(L)\det(L^T) \\
&= \det(L)^2.
\end{aligned}
$$

Because \(L\) is triangular, its determinant is the product of its diagonal entries. It is more useful to compute the log-determinant directly:

\[
\log\det(S)=2\sum_i \log L_{ii}.
\]

This avoids multiplying many diagonal values together, which can overflow or underflow.

```cpp
const auto L = llt.matrixL();
double log_det_S = 0.0;
for (Eigen::Index i = 0; i < L.rows(); ++i)
{
    log_det_S += 2.0 * std::log(L(i, i));
}
```

##### Put the pieces together for a Gaussian likelihood

For a \(d\)-dimensional innovation with zero mean and covariance \(S\), the log-likelihood is

$$
\begin{aligned}
\log p(\nu)
&= -\frac{1}{2}
\left(
\nu^T S^{-1}\nu
+d\log(2\pi)
+\log\det(S)
\right).
\end{aligned}
$$

The dimension \(d\) is the length of the innovation vector. It is easy to use the wrong dimension when measurements are stacked, so I make it explicit in the code.

For example, consider

\[
S =
\begin{bmatrix}
2 & 0.3 \\
0.3 & 1
\end{bmatrix},
\qquad
\nu =
\begin{bmatrix}
0.5 \\
-0.2
\end{bmatrix}.
\]

Its Cholesky factor is

\[
L =
\begin{bmatrix}
\sqrt{2} & 0 \\
0.3/\sqrt{2} & \sqrt{1-0.3^2/2}
\end{bmatrix}.
\]

Solving \(Sw=\nu\) gives approximately \(w=[0.29319,-0.28796]^T\). Therefore,

\[
\nu^T w \approx 0.20419,
\qquad
\log\det(S)\approx 0.64710,
\]

and the log-likelihood is approximately \(-2.26352\).

Here is a helper that computes the same quantity:

```cpp
#include <Eigen/Dense>
#include <cmath>
#include <limits>

bool gaussian_log_likelihood(
    const Eigen::VectorXd& nu,
    const Eigen::MatrixXd& S,
    double& log_likelihood)
{
    log_likelihood = -std::numeric_limits<double>::infinity();

    if (S.rows() != S.cols() || S.rows() != nu.size())
    {
        return false;
    }

    Eigen::LLT<Eigen::MatrixXd> llt(S);
    if (llt.info() != Eigen::Success)
    {
        return false;
    }

    const Eigen::VectorXd solved_nu = llt.solve(nu);
    const double mahalanobis_squared = nu.dot(solved_nu);

    const auto L = llt.matrixL();
    double log_det_S = 0.0;
    for (Eigen::Index i = 0; i < L.rows(); ++i)
    {
        log_det_S += 2.0 * std::log(L(i, i));
    }

    constexpr double log_two_pi = 1.8378770664093453;
    const double dimension = static_cast<double>(nu.size());

    log_likelihood = -0.5 * (
        mahalanobis_squared
        + dimension * log_two_pi
        + log_det_S);

    return true;
}
```

The function returns the log-likelihood rather than the likelihood itself. Log-likelihoods are more useful in practice because multiplying several small probabilities can underflow to zero.

#### When `LLT` fails

`LLT` needs a symmetric positive definite matrix. If factorization fails, I would check these things first:

1. **Is the matrix actually symmetric?** A covariance matrix should be symmetric, but an indexing error or a bad update can break that.
2. **Is it positive definite rather than just positive semidefinite?** A covariance matrix can be singular. In a Kalman update, a positive definite measurement-noise matrix \(R\) usually makes \(S=HPH^T+R\) positive definite.
3. **Is the matrix poorly scaled or nearly singular?** A matrix can be mathematically positive definite but still be difficult to factor accurately in floating-point arithmetic.

Adding a small diagonal value, often called *jitter*, can help with round-off problems, but it changes the matrix and therefore the model. I would not add it automatically to hide a failure.

Eigen also provides `LDLT`, a pivoted factorization that is useful for positive or negative semidefinite matrices, including cases with zero or tiny pivots. It is not a general solution for every symmetric indefinite matrix. The [Eigen linear algebra guide](https://libeigen.gitlab.io/eigen/docs-master/group__TutorialLinearAlgebra.html) recommends `LLT` for positive definite matrices and `LDLT` for semidefinite ones.

#### The pattern to remember

For a symmetric positive definite matrix:

- Factor once: \(S=LL^T\).
- Solve systems with `llt.solve(...)`; avoid explicitly forming \(S^{-1}\).
- Reuse the factor to compute the Kalman gain, Mahalanobis distance, and log-determinant.
- Check `llt.info()` and investigate failures instead of silently changing the matrix.

Once the factorization is clear, the code follows the math directly.

# Summenzerlegung

## Allgemein

$$
\begin{pmatrix} a_1 & a_2 & a_3 \end{pmatrix} \cdot \begin{pmatrix} b_1 & b_2 & b_3 \end{pmatrix} = a_1 b_1 + a_2 b_2 + a_3 b_3 = \sum_{i = 1}^{n} a_i b_i
$$

$$
\begin{gather}
\begin{pmatrix}a_{11} & a_{12} & a_{13} \\ a_{21} & a_{22} & a_{23}\end{pmatrix} \begin{pmatrix}b_{11} & b_{12} \\ b_{21} & b_{22} \\ b_{31} & b_{32} \end{pmatrix}
\\[5pt]=
\begin{pmatrix}
a_{11} b_{11} + a_{12} b_{21} + a_{13} b_{31} & a_{11} b_{12} + a_{12} b_{22} + a_{13} b_{32} \\
a_{21} b_{11} + a_{22} b_{21} + a_{23} b_{31} & a_{21} b_{12} + a_{22} b_{22} + a_{23} b_{32}
\end{pmatrix}
\\[5pt]=
\begin{pmatrix}
a_{11} b_{11} & a_{11} b_{12}\\
a_{21} b_{11} & a_{21} b_{12}
\end{pmatrix} +
\begin{pmatrix}
a_{12} b_{21} & a_{12} b_{22} \\
a_{22} b_{21} & a_{22} b_{22}
\end{pmatrix} +
\begin{pmatrix}
a_{13} b_{31} & a_{13} b_{32} \\
a_{23} b_{31} & a_{23} b_{32}
\end{pmatrix}
\\[5pt]=
\begin{pmatrix}
a_{11} \\
a_{21}
\end{pmatrix}
\begin{pmatrix}
b_{11} & b_{12}
\end{pmatrix} +
\begin{pmatrix}
a_{12} \\
a_{22}
\end{pmatrix}
\begin{pmatrix}
b_{21} & b_{22}
\end{pmatrix} +
\begin{pmatrix}
a_{13} \\
a_{23}
\end{pmatrix}
\begin{pmatrix}
b_{31} & b_{32}
\end{pmatrix}
\end{gather}
$$

$$
\begin{pmatrix}
| & & | \\
a_1 & \cdots & a_n \\
| & & | \\
\end{pmatrix}
\begin{pmatrix}
— b_1 — \\
\vdots \\
— b_n — \\
\end{pmatrix}
=
\sum_{i=1}^{n}a_i b_i
$$

## In Bezug auf Singulärwertzerlegung
$$
\begin{align*}
A &= U \Sigma V^T \in R^{m \times n}
\\[5pt]
U &= \begin{pmatrix}
| & & | \\
u_1 & \cdots & u_n \\
| & & | \\
\end{pmatrix} \in R^{m \times m}
\\[5pt]
\Sigma &= \begin{pmatrix}
\sigma_1 & \cdots & 0 \\
\vdots & \ddots & \vdots \\
0 & \cdots & \sigma_n \\
\end{pmatrix} \in R^{m \times n}
\\[5pt]
V^T &= \begin{pmatrix}
— v_1^T — \\
\vdots \\
— v_n^T — \\
\end{pmatrix} \in R^{n \times n}
\\[5pt]
\Sigma V^T &= \begin{pmatrix}
— \sigma_1 v_1^T — \\
\vdots \\
— \sigma_n v_n^T — \\
\end{pmatrix}
\in R^{m \times n}
\\[5pt]
U \Sigma V^T &=
\begin{pmatrix}
| & & | \\
u_1 & \cdots & u_n \\
| & & | \\
\end{pmatrix}
\begin{pmatrix}
— \sigma_1 v_1^T — \\
\vdots \\
— \sigma_n v_n^T — \\
\end{pmatrix}
\\[5pt]
U \Sigma V^T &= \sum_{i=0}^{\min\{m, n\}} \sigma_i u_i v_i^T
\in R^{m \times n}
\end{align*}
$$
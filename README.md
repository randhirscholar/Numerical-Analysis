# Numerical-Analysis
Numerical Analysis by Randhir Kumar
---
layout: default
title: "Mathematics: Numerical Analysis"
permalink: /mathematics/numerical-analysis/
---

# Mathematics: Numerical Analysis

Numerical analysis focuses on algorithms that approximate solutions to continuous mathematical problems—root finding, interpolation, numerical differentiation/integration, linear systems, and differential equations—when closed-form analytical solutions are impractical.

## Core Topics & Methods

| Domain | Key Algorithms | Primary Use Case | Convergence / Notes |
| :--- | :--- | :--- | :--- |
| **Root Finding** | Bisection, Newton-Raphson, Secant | Solving $f(x) = 0$ | Newton is quadratic near simple roots; Bisection is guaranteed to bracket |
| **Linear Systems** | Gaussian Elimination (PA=LU), Jacobi, Gauss-Seidel | Solving $Ax = b$ | Direct methods for dense/moderate $n$; iterative for large sparse systems |
| **Interpolation** | Lagrange, Newton Divided Differences, Cubic Splines | Constructing $P(x)$ through data | Splines avoid Runge's phenomenon on high-degree uniform grids |
| **Numerical Calculus** | Trapezoidal, Simpson's $1/3$, Runge-Kutta (RK4) | Definite integrals & ODEs | RK4 balances accuracy ($\mathcal{O}(h^4)$) and stability without Jacobians |

## Essential Reference Formulas

- **Newton-Raphson Iteration**
  $$x_{n+1} = x_n - \frac{f(x_n)}{f'(x_n)}$$

- **Composite Trapezoidal Rule**
  $$\int_a^b f(x)\,dx \approx \frac{h}{2}\left[f(x_0) + 2\sum_{i=1}^{n-1} f(x_i) + f(x_n)\right], \quad h = \frac{b-a}{n}$$

- **Classic 4th-Order Runge-Kutta (RK4)** for $y' = f(t, y)$
  $$k_1 = f(t_n, y_n)$$
  $$k_2 = f\left(t_n + \frac{h}{2},\, y_n + \frac{h}{2}k_1\right)$$
  $$k_3 = f\left(t_n + \frac{h}{2},\, y_n + \frac{h}{2}k_2\right)$$
  $$k_4 = f(t_n + h,\, y_n + h k_3)$$
  $$y_{n+1} = y_n + \frac{h}{6}(k_1 + 2k_2 + 2k_3 + k_4)$$

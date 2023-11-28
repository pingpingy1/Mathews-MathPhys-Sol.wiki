# Conventions for the solution manual
For future reference and to maintain the coherency of the solution manual, I hereby list the set of arbitrary decisions made in creating the manual.

* The only steps allowed to be skipped are purely algebraic steps; for any step involving derivatives or integrals, either it should be carried out or the derivative/integral formula being used must be explicitly stated.
* All steps within a problem are denoted using the $\Rightarrow$ symbol (`\Rightarrow`), except for the final answer which is to be denoted with the $\therefore$ symbol (`\therefore`).
* Always use $\ln$ in lieu of $\log$ to denote the natural logarithm. For any other bases, explicitly write them. eg) $\log_b x$
* Always have the differential come directly after the integral sign. eg) $\int dx f(x)$ or $\int \frac{dx}{1 + x^2}$
* When solving differential equations, all intermediate integration constants are denoted with any other capital alphabet than $C$ in order of appearance; those appearing in the final answer are denoted with $C$, numbered with subscripts as $C_1, C_2, \dots$ if there are multiple constants.
* Use the following Fourier transform conventions:
   * Use $k$ as the conjugate variable for $x$, and $\omega$ as that for $t$.
   * The $2\pi$ factor is equally distributed: $\hat{f}(k) = \int_{-\infty}^\infty \frac{dx}{\sqrt{2\pi}} f(x) e^{-ikx}$, $f(x) = \int_{-\infty}^\infty \frac{dk}{\sqrt{2\pi}} \hat{f}(k) e^{ikx}$
* First-order quantifiers ($\forall$, $\exists$) should appear inside parentheses, along with their binding variables and any conditions imposed on the variables. eg) $(\forall n \in \mathbb{N})$ $a_n \geq 0$
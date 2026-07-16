# Demo 03 · Solución resumida  
## Cálculo I · Parcial 1

---

## Problema 1

\[
\frac{x^2-4}{x-2}=\frac{(x-2)(x+2)}{x-2}.
\]

Para \(x\neq 2\),

\[
\frac{x^2-4}{x-2}=x+2.
\]

Entonces,

\[
\lim_{x\to 2}\frac{x^2-4}{x-2}
=
\lim_{x\to 2}(x+2)=4.
\]

La expresión original no está definida en \(x=2\) porque el denominador se hace cero. Sin embargo, el límite existe porque el comportamiento de la función cerca de \(x=2\) se aproxima a 4.

**Resultado:** \(4\).

---

## Problema 2

Para continuidad en \(x=1\), debe cumplirse:

\[
\lim_{x\to 1^-} f(x)=f(1).
\]

Por la izquierda:

\[
\lim_{x\to 1^-}(ax+1)=a+1.
\]

Como \(x\geq 1\) usa la segunda rama,

\[
f(1)=1^2+b=1+b.
\]

Condición de continuidad:

\[
a+1=1+b.
\]

Por tanto:

\[
a=b.
\]

Un ejemplo de valores: \(a=2\), \(b=2\).

---

## Problema 3

\[
g(x)=(x^2+1)^3 x^{1/2}.
\]

Use regla del producto:

\[
g'(x)=\left[(x^2+1)^3\right]'x^{1/2}+(x^2+1)^3\left[x^{1/2}\right]'.
\]

Por regla de la cadena:

\[
\left[(x^2+1)^3\right]'=3(x^2+1)^2(2x)=6x(x^2+1)^2.
\]

Además,

\[
\left[x^{1/2}\right]'=\frac{1}{2}x^{-1/2}.
\]

Entonces:

\[
g'(x)=6x(x^2+1)^2\sqrt{x}+\frac{(x^2+1)^3}{2\sqrt{x}}.
\]

---

## Problema 4

\[
i(t)=5(1-e^{-2t})=5-5e^{-2t}.
\]

Entonces:

\[
i'(t)=10e^{-2t}.
\]

En \(t=0\):

\[
i'(0)=10e^0=10.
\]

**Interpretación:** \(i'(t)\) representa la razón de cambio instantánea de la corriente respecto al tiempo. Sus unidades son amperes por segundo. En \(t=0\), la corriente está aumentando inicialmente a razón de \(10\ \text{A/s}\).

---

## Problema 5

1. No necesariamente existe \(h'(3)\). Una función puede ser continua en un punto y no ser derivable ahí.
2. La continuidad exige que la función no tenga salto o ruptura en el punto. La derivabilidad exige además que exista una pendiente tangente bien definida. Una esquina puede tener límites laterales de pendiente diferentes.
3. Ejemplo:

\[
h(x)=|x-3|.
\]

Esta función es continua en \(x=3\), pero no es derivable ahí porque la pendiente lateral izquierda es \(-1\) y la derecha es \(1\).

---

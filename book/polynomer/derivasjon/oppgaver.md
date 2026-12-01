# Oppgaver: Derivasjon og vekstfart


:::::::::::::::{exercise} Oppgave 1
:::::::::::::{part} a
Funksjonen $f$ er gitt ved 

$$
f(x) = x^3 - 2x + 1
$$

Bestem den gjennomsnittlige vekstfarten til $f$ i intervallet $[0, 2]$.

:::::::::::::



:::::::::::::{part} b
Funksjonen $g$ er gitt ved 

$$
g(x) = x^4 + x^2 - 3
$$

Bestem den gjennomsnittlige vekstfarten til $g$ i intervallet $[-1, 1]$.
:::::::::::::


:::::::::::::{part} c
Funksjonen $h$ er gitt ved 

$$
h(x) = x^2 - 4x + 3
$$

Bestem stigningstallet til linja gjennom punktene $(1, h(1))$ og $(3, h(3))$.

:::::::::::::


:::::::::::::::



---



:::::::::::::::{exercise} Oppgave 2
:::::::::::::{part} a
Funksjonen $f$ er gitt ved 

$$
f(x) = x^2 - 4x + 2
$$

Bestem $f'(x)$.

:::::::::::::



:::::::::::::{part} b
Funksjonen $g$ er gitt ved 

$$
g(x) = x^3 + 4x^2 + 1
$$

Bestem $g'(x)$.
:::::::::::::


:::::::::::::{part} c
Funksjonen $h$ er gitt ved 

$$
h(x) = 3x^4 - 3x^2 + 5x - 6
$$

Bestem $h'(x)$.
:::::::::::::


:::::::::::::{part} d
Funksjonen $p$ er gitt ved 

$$
p(x) = 2x^{50} - 4x^{25} + 100
$$

Bestem $p'(x)$.
:::::::::::::


:::::::::::::::



---



:::::::::::::::{exercise} Oppgave 3
:::::::::::::{part} a
Funksjonen $f$ er gitt ved 

$$
f(x) = x^3 - 4x + 5
$$

Bestem stigningstallet til tangenten til grafen til $f$ i punktet $(2, f(2))$.

:::::::::::::



:::::::::::::{part} b
Funksjonen $g$ er gitt ved 

$$
g(x) = x^4 + 2x^2 - 1
$$

Bestem den momentane vekstfarten til $g$ i punktet $(1, g(1))$.
:::::::::::::


:::::::::::::::



---



:::::::::::::::{exercise} Oppgave 4

:::::::::::::{part} a

:::{plot}
width: 100%
align: right
function: 1/3 * x**3 - 1/2 * x**2 - 6*x + 1, f
yticks: off
ymin: -16
ymax: 16
fontsize: 24
grid: off
:::


Grafen til en polynomfunksjon $f$ er vist til høyre.

Hvilken graf nedenfor viser grafen til $f'$? 


::::{multi-plot2}
---
rows: 2
cols: 2
fontsize: 24
grid: off
ymax: 8
ymin: -8
---
:::{plot}
width: 100%
function: -(x + 2) * (x - 3)
yticks: off
text: 5, 5, "A", center-center, bbox
:::


:::{plot}
width: 100%
function: (x + 2) * (x - 3)
yticks: off
text: 5, 5, "B", center-center, bbox
:::


:::{plot}
width: 100%
function: (x - 3) * (x + 2)
yticks: off
text: 5, 5, "C", center-center, bbox
:::

:::{plot}
width: 100%
function: -(x - 3) * (x + 2)
yticks: off
text: 5, 5, "D", center-center, bbox
:::

::::

:::::::::::::


:::::::::::::::
# Oppgaver: Funksjonsdrøfting





:::::::::::::::{exercise} Oppgave 1


:::::::::::::{part} a
:::{signchart-2}
width: 100%
align: right
fontsize: 35
function: -(x + 2) * (x - 1)**2, f'(x) 
factors: false
:::


Fortegnslinja til $f'(x)$ er vist til høyre.

Hvilken figur nedenfor viser grafen til $f$?



::::{multi-plot2}
---
rows: 1
cols: 3
fontsize: 32
ymax: 10
ymin: -10
---
:::{plot}
width: 100%
function: -(-1/4 * x**4 + 3/2 * x**2 - 2*x + 3)
text: 5, 5, "A", center-center, bbox
yticks: off
grid: off
:::

:::{plot}
width: 100%
function: (-1/4 * x**4 + 3/2 * x**2 - 2*x + 3)
text: 5, 5, "B", center-center, bbox
yticks: off
grid: off
:::

:::{plot}
width: 100%
function: -1/4 * x**4 - x**3 + 4*x
text: 5, 5, "C", center-center, bbox
yticks: off
grid: off
:::

::::


:::::::::::::



:::::::::::::{part} b

:::{signchart-2}
width: 100%
align: right
fontsize: 35
function: (x + 1)**2 * (x - 1) * (x - 3), g'(x)
factors: false
:::

Fortegnslinja til $g'(x)$ er vist til høyre.

Hvilken figur nedenfor viser grafen til $g$?


::::{multi-plot2}
---
rows: 1
cols: 3
fontsize: 32
---

:::{plot}
width: 100%
function: 5 * (1/5 * x**5 - 1/2 * x**4 - 4/3 * x**3 + x**2 + 3*x)
text: 5, 10, "A", center-center, bbox
yticks: off
grid: off
ymax: 15
ymin: -60
:::


:::{plot}
width: 100%
function: 5 * (1/5 * x**5 - x**4 + 2/3 * x**3 + 2 * x**2 - 3*x)
text: 5, 25, "B", center-center, bbox
yticks: off
grid: off
ymax: 30
ymin: -30
:::


:::{plot}
width: 100%
function: 5 * (1/5 * x**5 - 3/2 * x**4 + 8/3 * x**3 + 3* x**2 - 9*x)
text: 5, 35, "C", center-center, bbox
yticks: off
grid: off
ymax: 40
ymin: -30
:::




::::


:::::::::::::



:::::::::::::{part} c

:::{signchart-2}
width: 100%
align: right
fontsize: 35
function: (x + 3) * (x + 2)**2 * (x + 1) * (x - 1)**2 * (x - 2), h'(x)
factors: false
:::



Fortegnslinja til $h'(x)$ er vist til høyre.

Hvilken figur nedenfor viser grafen til $h$?


::::{multi-plot2}
---
rows: 1
cols: 3
fontsize: 32
xmax: 4
xmin: -5
---
:::{plot}
width: 100%
function: integrate((x + 3) * (x + 2)**2 * (x + 1) * (x - 1)**2 * (x - 2))
yticks: off
grid: off
ymax: 30
ymin: -30
text: 5, 25, "A", center-center, bbox
:::

:::{plot}
width: 100%
function: integrate((x + 3) * (x + 2) * (x + 1)**2 * (x - 1)**2 * (x - 2))
yticks: off
grid: off
ymax: 30
ymin: -30
text: 5, 25, "B", center-center, bbox
:::


:::{plot}
width: 100%
function: integrate((x + 3) * (x + 2) * (x + 1)**2 * (x - 1) * (x - 2)**2)
yticks: off
grid: off
ymax: 30
ymin: -30
text: 5, 25, "C", center-center, bbox
:::

::::

:::::::::::::



:::::::::::::::




---



:::::::::::::::{exercise} Oppgave 2


:::::::::::::{part} a
:::{plot}
width: 350px
align: right
function: -(x + 2)**2 * (x - 4), f
yticks: off
grid: off
ymax: 36
ymin: -8
fontsize: 24
xmin: -5
:::


Grafen til en funksjon $f$ er vist i figuren til høyre.

Hvilken figur nedenfor viser grafen til $f'$?



::::{multi-plot2}
---
rows: 1
cols: 3
fontsize: 35
xmin: -5
---
:::{plot}
width: 100%
function: diff((x + 2)**2 * (x - 4))
yticks: off
grid: off
ymax: 16
ymin: -16
text: 5, 10, "A", center-center, bbox
:::

:::{plot}
width: 100%
function: diff(-(x + 2) * (x - 4)**2)
yticks: off
grid: off
ymax: 16
ymin: -16
text: 5, 10, "B", center-center, bbox
:::


:::{plot}
width: 100%
function: diff(-(x + 2)**2 * (x - 4))
yticks: off
grid: off
ymax: 16
ymin: -16
text: 5, 10, "C", center-center, bbox
:::

::::

:::::::::::::



:::::::::::::{part} b
:::{plot}
width: 350px
align: right
function: integrate((x + 2) * (x - 1)**2), g
yticks: off
grid: off
fontsize: 24
ymin: -9
xmax: 4
xmin: -5
:::


Grafen til en funksjon $g$ er vist i figuren til høyre.

Hvilken figur nedenfor viser grafen til $g'$?


::::{multi-plot2}
---
rows: 1
cols: 3
fontsize: 35
---
:::{plot}
width: 100%
function: (x + 2) * (x - 1)**2
yticks: off
grid: off
ymax: 10
ymin: -10
text: 5, 8, "A", center-center, bbox
:::

:::{plot}
width: 100%
function: (x + 2)**2 * (x - 1)
yticks: off
grid: off
ymax: 10
ymin: -10
text: 5, 8, "B", center-center, bbox
:::


:::{plot}
width: 100%
function: -(x + 2) * (x - 1)**2
yticks: off
grid: off
ymax: 10
ymin: -10
text: 5, 8, "C", center-center, bbox
:::

::::




:::::::::::::




:::::::::::::{part} c

:::{plot}
width: 350px
align: right
function: -integrate((x + 1) * x**2 * (x - 1) * (x - 2) ** 2 * (x - 3)) - 2, h
yticks: off
grid: off
ymax: 5
ymin: -5
fontsize: 24 
xmin: -3
xmax: 5
:::


Grafen til funksjonen $h$ er vist til høyre.


Hvilken figur nedenfor viser grafen til $h'$? 


::::{multi-plot2}
---
rows: 1
cols: 3
fontsize: 32
xmin: -3
xmax: 5
lw: 3.5
---
:::{plot}
width: 100%
function: (x + 1) * x**2 * (x - 1) * (x - 2) ** 2 * (x - 3)
yticks: off
grid: off
ymax: 12
ymin: -12
text: 4, 10, "A", center-center, bbox
:::

:::{plot}
width: 100%
function: -(x + 1) * x * (x - 1) ** 2 * (x - 2) ** 2 * (x - 3)
yticks: off
grid: off
ymax: 12
ymin: -20
text: 4, 10, "B", center-center, bbox
:::

:::{plot}
width: 100%
function: -(x + 1) * x**2 * (x - 1) * (x - 2) ** 2 * (x - 3)
yticks: off
grid: off
text: 4, 10, "C", center-center, bbox
ymax: 12
ymin: -12
:::


::::

:::::{answer}
Graf C.
:::::


:::::::::::::

:::::::::::::::




---


:::::::::::::::{exercise} Oppgave 3
:::::::::::::{part} a

:::{plot}
width: 350px
align: right
function: -(x + 2) * (x - 1) * (x - 2), f'
yticks: off
grid: off
ymax: 12
ymin: -12
fontsize: 24
xmin: -4
xmax: 4
:::


Grafen til $f'$ er vist til høyre.

Hvilken figur nedenfor viser grafen til $f$? 


::::{multi-plot2}
---
rows: 1
cols: 3
xmin: -4
xmax: 4
fontsize: 35
---
:::{plot}
width: 100%
function: integrate(-(x + 2) * (x - 1) * (x - 2)) - 2
yticks: off
grid: off
ymax: 12
ymin: -12
text: 3.5, 10, "A", center-center, bbox
:::

:::{plot}
width: 100%
function: integrate((x + 2) * (x - 1) * (x - 2)) - 2
yticks: off
grid: off
ymax: 12
ymin: -12
text: 3.5, 10, "B", center-center, bbox
:::

:::{plot}
width: 100%
function: -1/4 * (x + 2)**2 * (x - 1) * (x - 2)
yticks: off
grid: off
ymax: 12
ymin: -12
text: 3.5, 10, "C", center-center, bbox
:::

::::


:::::{answer}
Graf A.
:::::
:::::::::::::



:::::::::::::{part} b
:::{plot}
width: 350px
align: right
fontsize: 24
function: ((x + 2)**2 + 2) * (x + 3) * (x + 1)**2 * (x - 1) * (x - 2)**2, g'
yticks: off
grid: off
ymax: 150
ymin: -200
xmin: -4
xmax: 4
:::


Grafen til $g'$ er vist til høyre.

Hvilken figur nedenfor viser grafen til $g$?


::::{multi-plot2}
---
rows: 1
cols: 3
xmin: -4
xmax: 4
ymax: 150
ymin: -200
fontsize: 35
---
:::{plot}
width: 100%
function: integrate(((x + 2)**2 + 2) * (x + 3) * (x + 1)**2 * (x - 1)**2 * (x - 2)) - 40
yticks: off
grid: off
text: 3.5, 120, "A", center-center, bbox
:::


:::{plot}
width: 100%
function: integrate(((x + 2)**2 + 2) * (x + 3) * (x + 1)**2 * (x - 1) * (x - 2)**2) - 80
yticks: off
grid: off
text: 3.5, 120, "B", center-center, bbox
:::

:::{plot}
width: 100%
function: integrate(((x + 2)**2 + 2) * (x + 3)**2 * (x + 1) * (x - 1) * (x - 2)**2) + 20
yticks: off
grid: off
text: 3.5, 120, "C", center-center, bbox
:::


::::


:::::{answer}
Graf B.
:::::

:::::::::::::


:::::::::::::::



---





:::::::::::::::{exercise} Oppgave 4


:::::::::::::{part} a
Funksjonen $f$ er gitt ved 

$$
f(x) = x^3 + 3x^2 - 9x + 12
$$


Bestem de stasjonære punktene til $f$ og redegjør for hva slags type punkter de er.


:::::::::::::


:::::::::::::{part} b
Funksjonen $g$ er gitt ved 

$$
g(x) = -2x^3 + 6x^2 + 18x - 4
$$

Bestem de stasjonære punktene til $g$ og redegjør for hva slags type punkter de er. 



:::::::::::::




:::::::::::::{part} c
Funksjonen $h$ er gitt ved 

$$
h(x) = x^4 - 8x^2 + 3.
$$

Bestem de stasjonære punktene til $h$ og redegjør for hva slags type punkter de er.



:::::::::::::



:::::::::::::{part} d
Funksjonen $p$ er gitt ved 

$$
p(x) = x^4 - 4x^3 + 5
$$

Bestem de stasjonære punktene til $p$ og redegjør for hva slags type punkter de er.

:::::::::::::



:::::::::::::{part} e
Funksjonen $q$ er gitt ved 

$$
q(x) = -x^4 + 8x^3 - 18x^2 + 10
$$

Bestem de stasjonære punktene til $q$ og redegjør for hva slags type punkter de er.
:::::::::::::




:::::::::::::::



---



:::::::::::::::{exercise} Oppgave 5


:::::::::::::{part} a
Funksjonen $f$ er gitt ved 


$$
f(x) = 2x^3 - 3x^2 - 36x + 12
$$

Hvilken figur nedenfor viser grafen til $f$? 

::::{multi-plot2}
---
rows: 1
cols: 3
ymax: 16
ymin: -16
fontsize: 35
lw: 3.5
---
:::{plot}
width: 100%
function: -integrate((x + 2) * (x - 3)) + 2
ticks: off
text: 5, 10, "A", center-center, bbox
:::

:::{plot}
width: 100%
function: integrate((x - 1) * (x - 3)) + 4
ticks: off
text: 5, 10, "B", center-center, bbox
:::

:::{plot}
width: 100%
function: integrate((x + 2) * (x - 3)) + 2
ticks: off
text: 5, 10, "C", center-center, bbox
:::

::::


:::::{answer}
Graf C.
:::::

:::::::::::::


:::::::::::::{part} b
Funksjonen $g$ er gitt ved 

$$
g(x) = x^4 + 4x^3 - 16x + 20
$$


Hvilken figur nedenfor viser grafen til $g$?

::::{multi-plot2}
---
rows: 1 
cols: 3
lw: 3.5
fontsize: 35
ymin: -4
ymax: 16
---

:::{plot}
width: 100%
function: integrate((x + 2) * (x - 1)**2) + 5
ticks: off
text: 5, 10, "A", center-center, bbox
:::


:::{plot}
width: 100%
function: integrate((x + 2)**2 * (x - 1)) + 5
ticks: off
text: 5, 10, "B", center-center, bbox
:::


:::{plot}
width: 100%
function: integrate((x + 2) * (x + 1) * (x - 1)) + 5
ticks: off
text: 5, 10, "C", center-center, bbox
:::


::::


:::::{answer}
Graf B.
:::::


:::::::::::::



:::::::::::::{part} c
Funksjonen $h$ er gitt ved 

$$
h(x) = 3x^5 - 10x^3 + 15x + 10
$$

Hvilken figur nedenfor viser grafen til $h$? 



::::{multi-plot2}
---
rows: 1
cols: 3
ymax: 30
ymin: -40
xmax: 3
xmin: -3
fontsize: 35
lw: 3.5
---
:::{plot}
width: 100%
function: 3 * x**5 - 10 * x**3 + 15 * x + 10
ticks: off
text: 2, 20, "A", center-center, bbox
:::


:::{plot}
width: 100%
def: g(x) = 3 * x**5 - 10 * x**3 - 12 * x**2 + 10
function: g(x - 0.5)
ticks: off
text: 2, 20, "B", center-center, bbox
:::


:::{plot}
width: 100%
function: 3 * x**5 + 10 * x**3 - 15 * x + 10
ticks: off
text: 2, 20, "C", center-center, bbox
:::

::::


:::::{answer}
Graf A.
:::::

:::::::::::::



:::::::::::::{part} d
Funksjonen $p$ er gitt ved 

$$
p(x) = -3x^5 - 5x^3 + 30x + 4.
$$


Hvilken figur nedenfor viser grafen til $p$?



::::{multi-plot2}
---
rows: 1
cols: 3
ymax: 50
ymin: -50
xmax: 6
xmin: -6
fontsize: 35
lw: 3.5
---

:::{plot}
width: 100%
function: -integrate(15/8 * (x + 4)**2 * (x + 1) * (x - 1)) + 4
ticks: off
text: 5, 40, "A", center-center, bbox
:::


:::{plot}
width: 100%
function: -(3 * x**5 + 5*x**3 - 30*x) + 4
ticks: off
text: 5, 40, "B", center-center, bbox
:::


:::{plot}
width: 100%
function: -integrate(15/8 * (x - 4)**2 * (x + 1) * (x - 1)) + 4
ticks: off
text: 5, 40, "C", center-center, bbox
:::


::::


:::::::::::::


:::::::::::::::



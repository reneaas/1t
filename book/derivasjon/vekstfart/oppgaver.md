# Oppgaver: Vekstfart


:::::::::::::::{exercise} Oppgave 1
:::::::::::::{part} a
Funksjonen $f$ er gitt ved 

$$
f(x) = x^3 - 2x + 1
$$

Bestem den gjennomsnittlige vekstfarten til $f$ i intervallet $[0, 2]$.


:::::{answer}
$$
\dfrac{f(2) - f(0)}{2 - 0} = 2
$$
:::::


:::::::::::::



:::::::::::::{part} b
Funksjonen $g$ er gitt ved 

$$
g(x) = x^4 + x^2 - 3
$$

Bestem den gjennomsnittlige vekstfarten til $g$ i intervallet $[-1, 2]$.


:::::{answer}
$$
\dfrac{g(2) - g(-1)}{2 - (-1)} = 6
$$
:::::
:::::::::::::


:::::::::::::{part} c
Funksjonen $h$ er gitt ved 

$$
h(x) = x^2 - 4x + 3
$$

Bestem stigningstallet til linja gjennom punktene $(1, h(1))$ og $(3, h(3))$.


:::::{answer}
$$
\dfrac{h(3) - h(1)}{3 - 1} = 0
$$
:::::


:::::::::::::


:::::::::::::::





---



:::::::::::::::{exercise} Oppgave 2


:::::::::::::{part} a
:::{plot}
width: 350px
align: right
function: (x - 2)**2 - 4, f
tangent: 3, f, solid, red
point: (3, f(3))
xmin: -1
fontsize: 24
:::

Grafen til en funksjon $f$ er vist til høyre. En tangent til grafen til $f$ i punktet $(3, f(3))$ er tegnet inn.

Bestem $f'(3)$.


:::::{answer}
$$
f'(3) = 2
$$
:::::

:::::::::::::



:::::::::::::{part} b
:::{plot}
width: 350px
align: right
function: (x + 1) * (x - 2)**2 - 4*x + 2, g
tangent: 2, g, solid, red
point: (2, g(2))
ymax: 8
ymin: -8
ystep: 1
fontsize: 24
:::

Til høyre vises grafen til en funksjon $g$ og en tangent til grafen til $g$ i punktet $(2, g(2))$.

Bestem $g'(2)$.



:::::{answer}
$$
g'(2) = -4
$$
:::::

:::::::::::::


:::::::::::::{part} c
:::{plot}
width: 350px
align: right
function: (x + 1)**3 * (x - 2) + x + 2, h
tangent: 1, h, solid, red
point: (1, h(1))
ymax: 8
ymin: -8
ystep: 1
fontsize: 24
:::

Grafen til en funksjon $h$ er vist til høyre. En tangent til grafen til $h$ i punktet $(1, h(1))$ er tegnet inn.

Bestem $h'(1)$.


:::::{answer}
$$
h'(1) = -3
$$
:::::

:::::::::::::







:::::::::::::::



---



:::::::::::::::{exercise} Oppgave 3
:::::::::::::{part} a

:::{plot}
width: 350px
align: right
function: 1/3 * x**3 - 1/2 * x**2 - 6*x + 3, f
fontsize: 24
ymax: 12
ymin: -12
ystep: 2
:::


Grafen til en funksjon $f$ er vist til høyre. 

Avgjør hvilken figur nedenfor som viser fortegnslinja til $f'(x)$.


::::{multi-plot2}
---
rows: 2
cols: 2
---
:::{signchart-2}
width: 100%
function: -(x + 2) * (x - 3), A
factors: false
fontsize: 32
:::

:::{signchart-2}
width: 100%
function: (x + 2) * (x - 3), B
factors: false
fontsize: 32
:::

:::{signchart-2}
width: 100%
function: (x - 2) * (x + 3), C
factors: false
fontsize: 32
:::

:::{signchart-2}
width: 100%
function: -(x - 2) * (x + 3), D
factors: false
fontsize: 32
:::

::::


:::::{answer}
Fortegnslinje B.
:::::



:::::::::::::




:::::::::::::{part} b

:::{plot}
width: 350px
align: right
function: 2 * (x - 1) / (x + 2), g
fontsize: 24
yticks: off
ymax: 20
ymin: -20
vline: -2, dashed, red
hline: 2, dashed, red
point: (1, g(1))
grid: off
xmin: -8
xmax: 5
:::



Grafen til en funksjon $g$ er vist til høyre.

Avgjør hvilken figur nedenfor som viser fortegnslinja til $g'(x)$.



::::{multi-plot2}
---
rows: 2
cols: 2
---
:::{signchart-2}
width: 100%
fontsize: 32
function: 4 / (x + 2)**2, A
factors: false
:::


:::{signchart-2}
width: 100%
fontsize: 32
function: -4 / (x + 2)**2, B
factors: false
:::

:::{signchart-2}
width: 100%
fontsize: 32
function: -4 * (x - 1) / (x + 2)**2, C
factors: false
:::


:::{signchart-2}
width: 100%
fontsize: 32
function: 4 * (x - 1) / (x + 2)**2, D
factors: false
:::


::::


:::::{answer}
Fortegnslinje A. 
:::::


:::::::::::::



:::::::::::::{part} c
:::{plot}
width: 350px
align: right
function: (x**2 - 4) / (x**2 - 1), h
fontsize: 24
yticks: off
grid: off
hline: 1, dashed, red
vline: -1, dashed, red
vline: 1, dashed, red
point: (2, 0)
point: (-2, 0)
:::


Grafen til en funksjon $h$ er vist til høyre.

Avgjør hvilken figur nedenfor som viser fortegnslinja til $h'(x)$.


::::{multi-plot2}
---
rows: 2
cols: 2
---
:::{signchart-2}
width: 100%
function: -6*x / (x**2 - 1)**2, A
factors: false
fontsize: 32
:::


:::{signchart-2}
width: 100%
function: -6/ (x**2 - 4)**2, B
factors: false
fontsize: 32
:::


:::{signchart-2}
width: 100%
function: (x**2 - 4)**2, C
factors: false
fontsize: 32
:::



:::{signchart-2}
width: 100%
function: 6*x / (x**2 - 1)**2, D
factors: false
fontsize: 32
:::

::::


:::::{answer}
Fortegnslinje D.
:::::

:::::::::::::




:::::::::::::::


---



:::::::::::::::{exercise} Oppgave 4
:::::::::::::{part} a

:::{plot}
align: right
width: 350px
function: (x + 1)**2 - 9, f
fontsize: 24
ymin: -10
ymax: 5
:::



Grafen til en funksjon $f$ er vist til høyre.

Tegn fortegnslinja til $f'(x)$.


:::::{answer}
:::{signchart-2}
width: 70%
function: 2 * (x + 1), f'(x)
factors: false
:::

:::::


:::::::::::::


:::::::::::::{part} b

:::{plot}
width: 350px
align: right
function: -1/3 * x**3 + 1/2 * x**2 + 2*x + 4, g
grid: off
yticks: off
fontsize: 24
ymax: 12
point: (-1, g(-1))
point: (2, g(2))
text: -1, g(-1), "$(-1, g(-1))$", bottom-left
text: 2, g(2), "$(2, g(2))$", top-center
:::


Grafen til en funksjon $g$ er vist til høyre.


Tegn fortegnslinja til $g'(x)$.


:::::{answer}
:::{signchart-2}
width: 70%
function: -(x + 1) * (x - 2), g'(x)
factors: false
:::

:::::
:::::::::::::



:::::::::::::{part} c
:::{plot}
width: 350px
align: right
function: (-(x - 1)**2 + 9) / ((x - 1)**2 - 4), h
fontsize: 24
hline: -1, dashed, red
vline: -1, dashed, red
vline: 3, dashed, red
xmax: 8
xmin: -6
:::

Grafen til en funksjon $h$ vises til høyre.

Tegn fortegnslinja til $h'(x)$.


:::::{answer}
:::{signchart-2}
width: 70%
function: (-10*x + 10) / ((x - 1)**2 - 4)**2, h'(x)
factors: false
:::

:::::


:::::::::::::



:::::::::::::::



---



:::::::::::::::{exercise} Oppgave 5

:::::::::::::{part} a

:::{plot}
width: 100%
align: right
function: 1/3 * x**3 - 1/2 * x**2 - 2*x + 1, f
yticks: off
ymin: -16
ymax: 16
fontsize: 24
grid: off
:::


Grafen til en funksjon $f$ er vist til høyre.

Avgjør hvilken figur nedenfor som viser grafen til $f'$.


::::{multi-plot2}
---
rows: 1
cols: 3
fontsize: 32
grid: off
ymax: 8
ymin: -8
---
:::{plot}
width: 100%
function: -(x + 1) * (x - 2)
yticks: off
text: 5, 5, "A", center-center, bbox
:::


:::{plot}
width: 100%
function: (x + 1) * (x - 2)
yticks: off
text: 5, 5, "B", center-center, bbox
:::


:::{plot}
width: 100%
function: (x + 2) * (x - 1)
yticks: off
text: 5, 5, "C", center-center, bbox
:::

::::


:::::{answer}
Figur B.
:::::



:::::::::::::



:::::::::::::{part} b

:::{plot}
width: 100%
align: right
function: 2 * (x - 1) / (x + 1), g
hline: 2, dashed, red
vline: -1, dashed, red
yticks: off
grid: off
xmin: -6
xmax: 6
ymax: 10
fontsize: 24
:::


Grafen til en funksjon $g$ er vist til høyre.

Avgjør hvilken figur nedenfor som viser grafen til $g'$.


::::{multi-plot2}
---
rows: 1
cols: 3
fontsize: 32
grid: off
ymax: 8
ymin: -8
xmin: -7
xmax: 7
---
:::{plot}
width: 100%
function: 4 / (x + 1)**2 + 1
yticks: off
text: 5, 5, "A", center-center, bbox
vline: -1, dashed, red
hline: 1, dashed, red
:::


:::{plot}
width: 100%
function: -4 / (x - 1)**2
yticks: off
text: 5, 5, "B", center-center, bbox
vline: 1, dashed, red
hline: 0, dashed, red
:::


:::{plot}
width: 100%
function: 4 / (x + 1)**2
yticks: off
text: 5, 5, "C", center-center, bbox
vline: -1, dashed, red
hline: 0, dashed, red
:::


::::


:::::{answer}
Figur C.
:::::


:::::::::::::


:::::::::::::{part} c
:::{plot}
width: 100%
align: right
function: x - 3 + 1 / (x - 2), h
line: 1, -3, dashed, red
vline: 2, dashed, red
xmin: -4
xmax: 7
fontsize: 24
:::


Grafen til en funksjon $h$ er vist til høyre.

Avgjør hvilken figur nedenfor som viser grafen til $h'$.

::::{multi-plot2}
---
rows: 1
cols: 3
fontsize: 32
grid: off
ymax: 8
ymin: -8
xmin: -4
xmax: 7
---
:::{plot}
width: 100%
function: 1 - 1 / (x - 2)**2
yticks: off
text: 5, 5, "A", center-center, bbox
vline: 2, dashed, red
hline: 1, dashed, red
:::


:::{plot}
width: 100%
function: -(1 - 1 / (x - 2)**2)
yticks: off
text: 5, 5, "B", center-center, bbox
vline: 2, dashed, red
hline: -1, dashed, red
:::


:::{plot}
width: 100%
function: (x - 2)**2 / ((x - 1) * (x - 3))
yticks: off
text: 5, 5, "C", center-center, bbox
vline: 1, dashed, red
vline: 3, dashed, red
hline: 1, dashed, red
:::


::::



:::::{answer}
Figur A.
:::::




:::::::::::::


:::::::::::::::



---




---



:::::::::::::::{exercise} Oppgave 6



:::::::::::::{part} a
:::{plot}
width: 100%
align: right
function: -2*(x - 2), f'
fontsize: 24
grid: off
yticks: off
xmin: -5
xmax: 5
:::

Grafen til $f'$ er vist til høyre.

Avgjør hvilken figur nedenfor som viser grafen til $f$.


::::{multi-plot2}
---
rows: 1
cols: 3
fontsize: 32
xmin: -5
xmax: 5
lw: 3.5
---

:::{plot}
width: 100%
function: (x - 2)**2 + 1
yticks: off
grid: off
text: 4, 5, "A", center-center, bbox
:::


:::{plot}
width: 100%
function: -(x + 2)**2 + 4
yticks: off
grid: off
text: 4, 5, "B", center-center, bbox
:::


:::{plot}
width: 100%
function: -(x - 2)**2 + 4
yticks: off
grid: off
text: 4, 5, "C", center-center, bbox
:::


::::


:::::{answer}
Figur C.
:::::


:::::::::::::



:::::::::::::{part} b

:::{plot}
width: 100%
align: right
function: 3 * (x**2 - 1), g'
fontsize: 24
grid: off
yticks: off
xmin: -5
xmax: 5
:::



Grafen til $g'$ er vist til høyre.

Avgjør hvilken figur nedenfor som viser grafen til $g$.



::::{multi-plot2}
---
rows: 1
cols: 3
fontsize: 32
xmin: -5
xmax: 5
lw: 3.5
---

:::{plot}
width: 100%
function: (x + 1)**2 * (x - 2)
yticks: off
grid: off
text: 4, 5, "A", center-center, bbox
:::


:::{plot}
width: 100%
function: (x + 1) * (x - 2)**2
yticks: off
grid: off
text: 4, 5, "B", center-center, bbox
:::


:::{plot}
width: 100%
function: -(x + 1)**2 * (x - 2)
yticks: off
grid: off
text: 4, 5, "C", center-center, bbox
:::


::::


:::::{answer}
Figur A.
:::::



:::::::::::::



:::::::::::::{part} c


:::{plot}
width: 100%
align: right
function: -3 / (x - 1)**2, h'
fontsize: 24
grid: off
yticks: off
vline: 1, dashed, red
:::

Grafen til $h'$ er vist til høyre.

Avgjør hvilken figur nedenfor som viser grafen til $h$.


::::{multi-plot2}
---
rows: 1
cols: 3
fontsize: 32
xmin: -5
xmax: 5
lw: 3.5
---

:::{plot}
width: 100%
function: (x - 2) / (x - 1)
yticks: off
grid: off
text: 4, 5, "A", center-center, bbox
vline: 1, dashed, red
hline: 1, dashed, red
:::


:::{plot}
width: 100%
function: (x + 2) / (x - 1)
yticks: off
grid: off
text: 4, 5, "B", center-center, bbox
vline: 1, dashed, red
hline: 1, dashed, red
:::


:::{plot}
width: 100%
function: 3 / (x - 1)**2 - 1
yticks: off
grid: off
text: 4, 5, "C", center-center, bbox
vline: 1, dashed, red
hline: -1, dashed, red
:::


::::



:::::{answer}
Figur B.
:::::


:::::::::::::



:::::::::::::{part} d

:::{plot}
width: 100%
align: right
function: 2 - 8 / (x - 1)**2, p'
fontsize: 24
vline: 1, dashed, red
hline: 2, dashed, red
yticks: off
grid: off
:::


Grafen til $p'$ er vist til høyre.

Avgjør hvilken figur nedenfor som viser grafen til $p$.



::::{multi-plot2}
---
rows: 1
cols: 3
fontsize: 32
lw: 3.5
grid: off
---


:::{plot}
width: 100%
function: 2*x + 1 + 8 / (x - 1)
yticks: off
line: 2, 1, dashed, red
vline: 1, dashed, red
text: -5, 18, "A", center-center, bbox
ymax: 20
ymin: -20
:::


:::{plot}
width: 100%
function: -(2*x + 1 + 8 / (x - 1))
yticks: off
line: -2, -1, dashed, red
vline: 1, dashed, red
text: -5, 18, "B", center-center, bbox
ymax: 20
ymin: -20
:::


:::{plot}
width: 100%
function: 2*(x + 1) * (x - 3) / (x - 1)
yticks: off
line: 2, -2, dashed, red
vline: 1, dashed, red
text: -5, 18, "C", center-center, bbox
ymax: 20
ymin: -20
:::



::::



:::::{answer}
Figur A.
:::::



:::::::::::::

:::::::::::::::


---


:::::::::::::::{exercise} Oppgave 7

:::::::::::::{part} a


:::{plot}
width: 350px
align: right
function: (x + 2)**2 * (x + 1) * (x - 1), f
let: a = -2
let: b = -1
let: c = 0
let: d = 1
point: (a, f(a))
point: (b, f(b))
point: (c, f(c))
point: (d, f(d))
text: a, f(a), "$(a, f(a))$", bottom-left
text: b, f(b), "$(b, f(b))$", top-right
text: c, f(c), "$(c, f(c))$", bottom-left
text: d, f(d), "$(d, f(d))$", top-right
fontsize: 24
ticks: off
xmin: -4
xmax: 4
:::



Grafen til en funksjon $f$ er vist til høyre.

Noen punkter er markert på grafen.

Sorter $f'(a)$, $f'(b)$, $f'(c)$ og $f'(d)$ i stigende rekkefølge.


:::::{answer}
$$
f'(c) \lt f'(b) \lt f'(a) \lt f'(d)
$$
:::::


:::::::::::::



:::::::::::::{part} b

:::{plot}
width: 350px
align: right
function: (x + 2)**3 * (x - 1) * (x - 2), g
let: a = -3 
let: b =  -1
let: c = 0
let: d = 1
point: (a, g(a))
point: (b, g(b))
point: (c, g(c))
point: (d, g(d))
text: a, g(a), "$(a, g(a))$", center-left
text: b, g(b), "$(b, g(b))$", center-left
text: c, g(c), "$(c, g(c))$", top-left
text: d, g(d), "$(d, g(d))$", bottom-left
fontsize: 24 
ymin: -25
ymax: 25
grid: off
ticks: off
:::


Grafen til en funksjon $g$ er vist til høyre.

Sorter $g'(a)$, $g'(b)$, $g'(c)$ og $g'(d)$ i stigende rekkefølge.


:::::{answer}
$$
g'(d) \lt g'(c) \lt g'(b) \lt g'(a)
$$
:::::

:::::::::::::

:::::::::::::::


---



:::::::::::::::{exercise} Oppgave 8

:::::::::::::{part} a
:::{plot}
width: 350px
function: 1/4 * x**4 - 2/3 * x**3 - 1/2 * x**2 + 2*x, f
fontsize: 24
align: right
yticks: off
grid: off
:::


Grafen til en funksjon $f$ er vist til høyre.

Tegn en skisse av grafen til $f'$.



:::::{answer}
:::{plot}
width: 60%
function: x**3 - 2*x**2 - x + 2, f'
fontsize: 24
yticks: off
grid: off
:::

:::::


:::::::::::::



:::::::::::::{part} b
:::{plot}
width: 350px
align: right
function: -(x - 1) / (x + 1), g
vline: -1, dashed, red
hline: -1, dashed, red
fontsize: 24
grid: off
yticks: off
:::


Grafen til en funksjon $g$ er vist til høyre.

Tegn en skisse av grafen til $g'$. 


:::::{answer}
:::{plot}
width: 60%
function: -2 / (x + 1)**2, g'
fontsize: 24
vline: -1, dashed, red
hline: 0, dashed, red
yticks: off
grid: off
:::

:::::

:::::::::::::



:::::::::::::{part} c
:::{plot}
width: 350px
function: -x + 2 - 9 / (x + 1), h
fontsize: 24
align: right
line: -1, 2, dashed, red
vline: -1, dashed, red
yticks: off
grid: off
ymax: 20
ymin: -20
:::


Grafen til en funksjon $h$ er vist til høyre.

Tegn en skisse av grafen til $h'$.


:::::{answer}
:::{plot}
width: 60%
function: -1 + 9 / (x + 1)**2, h'
fontsize: 24
hline: -1, dashed, red
vline: -1, dashed, red
yticks: off
grid: off
ymax: 15
:::

:::::



:::::::::::::


:::::::::::::::



---



:::::::::::::::{exercise} Oppgave 9

:::::::::::::{part} a
Nedenfor vises flere grafer av funksjoner.

Avgjør hvilke funksjoner som har samme derivert.


::::{multi-plot2}
---
rows: 2
cols: 2
fontsize: 24
---
:::{plot}
width: 100%
function: (x - 2)**2 - 4
yticks: off
grid: off
text: 5, 5, "A", center-center, bbox
:::


:::{plot}
width: 100%
function: (x - 2)**2 + 2
yticks: off
grid: off
text: 5, 5, "B", center-center, bbox
:::


:::{plot}
width: 100%
function: -(x - 2)**2 + 4
yticks: off
grid: off
text: 5, 5, "C", center-center, bbox
:::


:::{plot}
width: 100%
function: 1/2 * (x + 1)**2 - 4
yticks: off
grid: off
text: 5, 5, "D", center-center, bbox
:::

::::



:::::{answer}
Graf A og B.
:::::

:::::::::::::



:::::::::::::{part} b
Nedenfor viser grafene til ulike funksjoner.

Avgjør hvilke funksjoner som har samme derivert.


::::{multi-plot2}
---
rows: 2
cols: 2
fontsize: 24
---

:::{plot}
width: 100%
function: (x + 2) / (x - 1) 
yticks: off
grid: off
text: 5, 5, "A", center-center, bbox
vline: 1, dashed, red
hline: 1, dashed, red
:::


:::{plot}
width: 100%
function: (x - 2) / (x + 1)
yticks: off
grid: off
text: 5, 5, "B", center-center, bbox
vline: -1, dashed, red
hline: 1, dashed, red
:::


:::{plot}
width: 100%
function: (x - 2) / (x + 1) + 2
yticks: off
grid: off
text: 5, 9, "C", center-center, bbox
vline: -1, dashed, red
hline: 3, dashed, red
ymin: -4
ymax: 10
:::


:::{plot}
width: 100%
function: (x - 2) / (x + 1) - 3
yticks: off
grid: off
text: 5, 5, "D", center-center, bbox
vline: -1, dashed, red
hline: -2, dashed, red
:::


::::


:::::{answer}
Graf B, C og D.
:::::


:::::::::::::


:::::::::::::::


---



:::::::::::::::{exercise} Oppgave 10

:::::::::::::{part} a
:::{plot}
width: 350px
function: -(x + 1) * (x - 2), f'
fontsize: 24
align: right
yticks: off
grid: off
:::

Grafen til $f'$ er vist til høyre.

Tegn en mulig skisse av grafen til $f$.



:::::{answer}
:::{plot}
width: 60%
function: -1/3 * x**3 + 1/2 * x**2 + 2*x - 1, f
fontsize: 24
yticks: off
grid: off
point: (-1, f(-1))
point: (2, f(2))
text: -1, f(-1), "$(-1, f(-1))$", bottom-left
text: 2, f(2), "$(2, f(2))$", top-right
:::

:::::




:::::::::::::



:::::::::::::{part} b
:::{plot}
width: 350px
align: right
function: -4 / (x - 2)**2, g'
vline: 2, dashed, red
hline: 0, dashed, red
fontsize: 24
grid: off
yticks: off
xmin: -5
xmax: 9
:::


Grafen til $g'$ er vist til høyre.

Tegn en mulig skisse av grafen til $g$.


:::::{answer}
:::{plot}
width: 60%
function: (x + 2) / (x - 2), g
fontsize: 24
vline: 2, dashed, red
hline: 1, dashed, red
yticks: off
grid: off
xmin: -5
xmax: 9
:::

:::::


:::::::::::::



:::::::::::::{part} c
:::{plot}
width: 350px
align: right
function: 3 * x * (x - 4) / (x - 2)**2, h'
vline: 2, dashed, red
hline: 3, dashed, red
fontsize: 24
grid: off
yticks: off
xmin: -5
xmax: 9
:::



Grafen til $h'$ er vist til høyre.

Tegn en mulig skisse av grafen til $h$.


:::::{answer}
:::{plot}
width: 50%
function: 3*x - 6 + 12 / (x - 2), h
line: 3, -6, dashed, red
vline: 2, dashed, red
fontsize: 24
yticks: off
grid: off
ymax: 20
ymin: -20
xmin: -5
xmax: 9
point: (0, h(0))
text: 0, h(0), "$(0, h(0))$", top-center
point: (4, h(4))
text: 4, h(4), "$(4, h(4))$", bottom-center
:::

:::::


:::::::::::::





:::::::::::::::



---


:::::::::::::::{exercise} Oppgave 11

:::{plot}
width: 100%
align: right
ticks: off
fontsize: 28
function: 1/3 * (x + 1) * (x - 1) * (x - 3) + 3, f
let: a = -1
let: b = 3.5
point: (a, f(a))
point: (b, f(b))
line: (a, f(a)), (b, f(b)), red
text: a, f(a), "$(a, f(a))$", top-left
text: b, f(b), "$(b, f(b))$", top-left
xmin: -3
ymin: -1
let: c = (sqrt(7) + 2) / 2
point: (c, f(c))
text: c, f(c), "$(c, f(c))$", bottom-right
tangent: c, f, dashed, red
:::


**Middelverdisetningen** sier at hvis grafen til en funksjon $f$ er sammenhengende og glatt i et intervall $[a, b]$, så finnes det minst én verdi $c \in \langle a, b\rangle$ slik at

$$
f'(c) = \dfrac{f(b) - f(a)}{b - a}
$$

Altså finnes det alltid en tangent i punktet $(c, f(c))$ i intervallet $[a, b]$ som er parallell med sekanten gjennom punktene $(a, f(a))$ og $(b, f(b))$.



Nedenfor vises noen påstander. Avgjør om påstandene er sanne eller usanne.


:::::::::::::{part} a
**Påstand**: 

Det finnes alltid bare én tangent i et intervall $[a, b]$ som er parallell med sekanten gjennom punktene $(a, f(a))$ og $(b, f(b))$.


:::::{answer}
Usann, det kan finnes mer enn én slik tangent. Se for eksempel figuren ovenfor.
:::::


:::::::::::::


:::::::::::::{part} b
**Påstand**: 

Dersom $f(a) = 0$ og $f(b) = 0$, så finnes det minst ett punkt der $f'(c) = 0$.


:::::{answer}
Sann. Dette følger fra at $f(a) = 0$ og $f(b) = 0$ som gir at 

$$
f'(c) = \dfrac{f(b) - f(a)}{b - a} = \dfrac{0 - 0}{b - a} = 0
$$
:::::

:::::::::::::



:::::::::::::{part} c
**Påstand:** 

Dersom $f(a) = 0$ og $f(b) = 0$, så må grafen til $f$ ha et toppunkt i intervallet $[a, b]$. 


:::::{answer}
Usann. Grafen til $f$ kan godt ha et bunnpunkt i intervallet, eller verken eller.
:::::
:::::::::::::



:::::::::::::{part} d
**Påstand:** 

Funksjonen $f(x) = \dfrac{x + 2}{x - 1}$ har en tangent i intervallet $[0, 2]$ som er parallell med sekanten gjennom punktene $(0, f(0))$ og $(2, f(2))$.


:::::{answer}
:::{plot}
width: 100%
align: right
function: (x + 2) / (x - 1), f
vline: 1, dashed, gray
hline: 1, dashed, gray
point: (0, f(0))
point: (2, f(2))
line: (0, f(0)), (2, f(2)), red, solid
fontsize: 24
yticks: off
grid: off
:::



Usann. Hvis vi skisserer grafen til $f$ får vi grafen til høyre. Vi kan se fra grafen at $f'(x) \lt 0$ for alle $x$ der funksjonen er definert, mens sekanten har et positivt stigningstall. Dermed finnes det ingen tangent som er parallell med sekanten.
:::::
:::::::::::::





:::::::::::::::




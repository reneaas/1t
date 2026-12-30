# Optimering



:::{goals} Vis læringsmål
* Lage modeller for optimeringsproblemer
* Bruke derivasjon til å løse optimeringsproblemer
:::


Optimering handler om å gjøre noe størst eller minst mulig. Det har derfor en sterkt tilkytning til å finne ekstremalpunkter til funksjoner. 




:::::::::::::::{example} Eksempel 1

:::{plot}
width: 350px
align: right
function: -x**2 + 12, (0, sqrt(12)), f, blue
xmin: -1
xmax: 4
ymin: -1
ymax: 14
ticks: off
polygon: (0, 0), (2, 0), (2, f(2)), (0, f(2)), 0.4, pink
point: (0, 0)
point: (2, 0)
point: (2, f(2))
point: (0, f(2))
text: 2, 0, "$(a, 0)$", bottom-center
text: 2, f(2), "$(a, f(a))$", top-right
text: 0, f(2), "$(0, f(a))$", top-left
text: 0, 0, "$(0, 0)$", bottom-left
fontsize: 26
:::


En andregradsfunksjon $f$ er gitt ved 

$$
f(x) = -x^2 + 12 \qder x \in \left[0, 2\sqrt{3}\right].
$$

Et rektangel har hjørnene $(0, 0)$, $(a, 0)$, $(a, f(a))$ og $(0, f(a))$. 

Bestem det største mulige arealet et slikt rektangel kan ha.


::::{solution}
---
open:
---
Vi finner først et uttrykk for arealet $A(a)$. Rektangelet har et areal gitt ved 

$$
A(a) = a \cdot f(a) = a(-a^2 + 12) = -a^3 + 12a
$$

Deretter løser vi likningen $A'(a) = 0$ for å finne mulige kanditater som gir størst mulig areal:

$$
A'(a) = -3a^2 + 12 = 0 \liff 3a^2 = 12 \liff a^2 = 4
$$

Siden $a \in \left[0, 2\sqrt{3}\right]$, er den eneste løsningen 

$$
a = 2
$$

Arealet til rektangelet når $a = 2$ er

$$
A(2) = 2(-2^2 + 12) = 2(8) = 16
$$

Dermed er det største mulige arealet til et slikt rektangel 


$$
\boxed{A_\mathrm{maks} = 16}
$$
::::


:::::::::::::::



:::::::::::::::{example} Eksempel 2

Et område skal gjerdes inn og skal ha form som et rektangel. Vi har 64 m med gjerde til rådighet som vi skal bruke til å gjerde inn området. Målet er å få størst mulig areal. 

Se figuren nedenfor.


:::{plot}
width: 60%
axis: off
polygon: (0, 0), (44, 0), (44, 20), (0, 20)
xmin: -5
xmax: 45
ymax: 22
ymin: -2
text: 22, 0, "$x$", bottom-center
text: 44, 10, "$y$", center-right
figsize: (4, 2)
:::

Bestem det største mulige arealet området kan ha.


::::{solution}
---
open:
---
Fra omkretsen til området med $64$ m gjerde til rådighet får vi at 

$$
2x + 2y = 64 \liff x + y = 32
$$

Samtidig må arealet være 

$$
A = x \cdot y
$$

Vi løser likningen for omkretsen for $y$ slik at vi får 

$$
y = 32 - x
$$

Dermed kan vi beskrive arealet av det inngjerdede området som 

$$
A(x) = x \cdot (32 - x) = -x^2 + 32x
$$

Arealet kan være størst når $A'(x) = 0$ som gir oss 

$$
A'(x) = -2x + 32 = 0 \liff x = 16
$$

Da er arealet 

$$
A(16) = 16 \cdot (32 - 16) = 16 \cdot 16 = 256
$$

Dermed er det største mulige arealet til området som kan gjerdes inn

$$
\boxed{A_\mathrm{maks} = 256}
$$
::::



:::::::::::::::
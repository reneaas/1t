# Oppgaver: Optimering



:::::::::::::::{exercise} Oppgave 1
:::{plot}
align: right
width: 350px
let: k = 3
let: b = 9
function: -x**2 + b*x, (0, b), f
xmin: -1
xmax: 10
ymin: -1
ymax: 24
polygon: (0, 0), (k, 0), (k, f(k)), (0, f(k)), blue, 0.2
fontsize: 28
ticks: off
point: (0, 0)
point: (k, 0)
point: (k, f(k))
point: (0, f(k))
text: k, f(k), "$(k, f(k))$", bottom-right
text: k, 0, "$(k, 0)$", bottom-center
:::

Funksjonen $f$ er gitt ved 

$$
f(x) = -x^2 + 9x \qder x \in [0, 9]
$$

Et rektangel har hjørnene $(0, 0)$, $(k, 0)$, $(k, f(k))$ og $(0, f(k))$. 


:::::::::::::{part} a
Bestem arealet av rektangelet når $k = 2$.


:::::::::::::



:::::::::::::{part} b
Bestem det største mulige arealet et slikt rektangel kan ha.


:::::::::::::



:::::::::::::::



---



:::::::::::::::{exercise} Oppgave 2

:::{plot}
align: right
width: 350px
function: -x**2 + 9, (0, 3), f
xmin: -1
xmax: 4
ymax: 10
ymin: -1
ticks: off
polygon: (0, 0), (2, 0), (2, 5), blue, 0.2
point: (0, 0)
point: (2, 0)
point: (2, 5)
text: 0, 0, "$(0, 0)$", bottom-left
text: 2, 0, "$(k, 0)$", bottom-center
text: 2, 5, "$(k, f(k))$", top-right
fontsize: 28
:::

Funksjonen $f$ er gitt ved 

$$
f(x) = -x^2 + 9 \qder x \in [0, 3]
$$

En trekant har hjørnene $(0, 0)$, $(k, 0)$ og $(k, f(k))$.



:::::::::::::{part} a
Bestem arealet av trekanten når $k = 1$.

:::::::::::::


:::::::::::::{part} b
Bestem det største mulige arealet en slik trekant kan ha.


:::::::::::::


:::::::::::::::



---



:::::::::::::::{exercise} Oppgave 3


:::{plot}
width: 350px
align: right
fontsize: 24
function: -x**3 + 4*x**2, (0, 4), f
xmin: 0
xmax: 4.5
ymax: 10
ymin: -0.5
ticks: off
grid: off
polygon: (1, 0), (4, 0), (1, 3), blue, 0.2
point: (1, 0)
point: (4, 0)
point: (1, 3)
text: 1, 3, "$(k, f(k))$", top-left
:::


Funksjonen $f$ er gitt ved 

$$
f(x) = -x^3 + 4x^2 \qder x \in [0, 4]
$$

En trekant har hjørner i punktene $(k, 0)$, $(4, 0)$ og $(k, f(k))$.


:::::::::::::{part} a
Bestem arealet av trekanten når $k = 1$.


:::::::::::::


:::::::::::::{part} b
Bestem det største mulige arealet en slik trekant kan ha.


:::::::::::::

:::::::::::::::



---



:::::::::::::::{exercise} Oppgave 4


:::{plot}
width: 350px 
align: right
fontsize: 24
function: 6*x - x**2, (0, 6), f
polygon: (1, 0), (1, f(1)), (5, f(5)), (5, 0), blue, 0.2
xmin: -1
ymin: -1
ymax: 10
xmax: 7
ticks: off
point: (1, 0)
point: (1, f(1))
point: (5, f(5))
point: (5, 0)
text: 1, 0, "$A$", bottom-left
text: 1, f(1), "$D$", top-left
text: 5, f(5), "$C$", top-right
text: 5, 0, "$B$", bottom-right
:::


En funksjon $f$ er gitt ved

$$
f(x) = -x^2 + 6x \qfor x \in [0, 6]
$$

Til høyre vises grafen til $f$ sammen med et rektangel $ABCD$.

I rektangelet er $A(a, 0)$ og $D(a, f(a))$ der $a \in \langle 0, 3\rangle$. Punktet $C$ ligger på grafen til $f$.


:::::::::::::{part} a
Bestem en eksakt verdi for arealet av rektangelet når $a = 1$.

:::::::::::::


:::::::::::::{part} b
Bestem en eksakt verdi for $a$ som gjør at arealet av rektangelet $ABCD$ er størst mulig.

:::::::::::::

:::::::::::::::




---



:::::::::::::::{exercise} Oppgave 5

:::{plot}
width: 350px
align: right
axis: off
figsize: (5, 2)
hline: 0, -10, 10, solid, blue
line-segment: (0, 0), (8, 0), black, solid
line-segment: (-4, 0), (-4, 5), black, solid
line-segment: (-4, 5), (4, 5), black, solid
line-segment: (4, 5), (4, 0), black, solid
text: 0, 0, "Akerselva", bottom-center
annotate: (7, 6), (4, 5), "Gjerde", 0.5
text: -4, 0.5 * 5, "$y$", center-left
text: 0, 5, "$x$", top-center
axis: equal
:::


Alma og Synne har hørt at elevene på Elvebakken er en snodig gjeng, så de har bestemt seg for å sette opp et gjerde rundt skolen. 

De tenker seg at de kan sette opp gjerdet slik at det danner et rektangel der den ene siden er langs Akerselva, slik at de fanger elevene på skolen. 

Elevene på Elvebakken kan verken svømme eller klatre, så dette er en stålsikker løsning – eller så har Alma og Synne hørt.

De har $120$ meter med stålnetting for å lage gjerdet. Se figuren ovenfor til høyre.
 

Bestem det største mulige arealet Alma og Synne kan gi elevene på Elvebakken i deres evige fangenskap.

:::::::::::::::



---




:::::::::::::::{exercise} Oppgave 6


:::{plot}
width: 350px
align: right
axis: off
axis: equal
let: x = 4
let: y = 1
figsize: (2, 2)
polygon: (0, 0), (x, 0), (x, x), (0, x), blue, 0.2
polygon: (x, x), (x + y, x), (x + y, x + y), (x, x + y), red, 0.2
text: 0.5 * x, 0, "$x$", bottom-center
text: 0, 0.5 * x, "$x$", center-left
text: x + 0.5 * y, x, "$y$", bottom-center
text: x, x + 0.5 * y, "$y$", center-left
fontsize: 10
:::


Figuren til høyre består av to kvadrater. Det ene kvadratet har sidelengde $x$ og det andre kvadratet har sidelengde $y$.

Til sammen har de to kvadratene en omkrets på $120$ meter. 

Bestem det **minste** mulige arealet figuren kan ha til sammen.


:::::{answer}
$$
A_\mathrm{minst} = 450
$$
:::::


:::::::::::::::



---


:::::::::::::::{exercise} Oppgave 7
:::{plot}
width: 350px
align: right
ticks: off
let: x = 3
point: (0, 8)
point: (16, 0)
point: (0, x)
point: (x, 0)
point: (8, 4)
let: dx = 0.15
let: dy = 0.15
line-segment: (0, 8), (16, 0), solid, black
polygon: (x, 0), (0, x), (8, 4), blue, 0.2
text: 0 - dx, x, "$P(0, a)$", center-left
text: x, -dy, "$Q(a, 0)$", bottom-center
text: -dx, -dy, "$O$", bottom-left
text: 16, dy, "$B(16, 0)$", top-right
text: 0 - dx, 8, "$A(0, 8)$", center-left
text: 8 + dx, 4 + dy, "$M(8, 4)$", top-right
xmin: -1.5
xmax: 17
ymin: -1
ymax: 9
axis: equal
fontsize: 26
:::

En trekant $\triangle PQM$ er innskrevet i en trekant $\triangle OBA.$

* Trekanten $\triangle OBA$ har hjørnene $O(0, 0)$, $B(16, 0)$ og $A(0, 8)$.

* Trekanten $\triangle PQM$ har hjørnene $P(0, a)$, $Q(a, 0)$ og $M(8, 4)$ der $a \in \langle 0, 8\rangle$.



:::::::::::::{part} a
Bestem arealet av $\triangle PQM$ når $a = 2$.


:::::::::::::


:::::::::::::{part} b
Bestem det største mulige arealet $\triangle PQM$ kan ha.


:::::::::::::

:::::::::::::::


---





:::::::::::::::{exercise} Oppgave 8

:::{plot}
width: 350px
align: right
function: -2 * x**3 + 16 * x**2, (0, 8), f
xmin: -1
xmax: 9.5
ymin: -10
ymax: 200
let: a = 6.5
polygon: (0, 0), (a, 0), (a, f(a)), (0, f(a)), blue, 0.2
ticks: off
point: (0, 0)
point: (a, 0)
point: (a, f(a))
point: (0, f(a))
text: 0, f(a), "$D(0, f(x))$", center-left
text: 0, 0, "$A(0, 0)$", bottom-left
text: a, 0, "$B(x, 0)$", bottom-center
text: a, f(a), "$C(x, f(x))$", center-right
fontsize: 26
:::


Funksjonen $f$ er gitt ved 

$$
f(x) = ax^3 + bx^2 \qfor x \in [0, 8]
$$

Et rektangel $ABCD$ er dannet slik figuren til høyre viser.


Om rektangelet får du vite at 
* Arealet av rektangelet er $14$ når koordinatene til $B$ er $(1, 0)$.
* Arealet av rektangelet er størst når koordinatene til $B$ er $(6, 0)$.

Bestem $a$ og $b$.

:::::::::::::::




---



:::::::::::::::{exercise} Oppgave 9

:::{plot}
width: 350px
align: right
let: Ax = -2
let: Ay = 0
let: Bx = 2
let: By = 0
let: Cx = 0
let: Cy = 2
function: -x + 2, red
function: x + 2, red
def: f(x) = -x + 2
def: g(x) = x + 2
ticks: off
let: k = 0.8
point: (k, 0)
point: (k, f(k))
point: (-k, 0)
point: (-k, g(-k))
polygon: (k, 0), (k, f(k)), (-k, g(-k)), (-k, 0), blue, 0.2
text: k, 0, "$(x, 0)$", bottom-center
text: -k, 0, "$(-x, 0)$", bottom-center
fontsize: 26
point: (Ax, Ay)
text: Ax, Ay, "$A$", top-left
point: (Bx, By)
text: Bx, By, "$B$", top-right
point: (Cx, Cy)
text: Cx, Cy, "$C$", center-right
xmax: 3
xmin: -3
ymax: 3
ymin: -1
:::

I figuren til høyre vises en likebeint trekant $ABC$ der $AB = 4$ og $\angle C = 90^\circ$.

Et rektangel er innskrevet i trekanten $ABC$.

Bestem det største mulige arealet et slikt rektangel kan ha.




:::::::::::::::




---




:::::::::::::::{exercise} Oppgave 10


:::{plot}
width: 350px
align: right
function: x**2, f
point: (5, 3)
text: 5, 3, "$P(6, 3)$", top-right
ymin: -1 
ymax: 8
xmin: -3
hline: 3, 2.5, 5, dashed, gray
vline: 2.5, 3, f(2.5), dashed, gray
point: (2.5, f(2.5))
text: 2.5, f(2.5), "$(x, f(x))$", top-right
line-segment: (5, 3), (2.5, f(2.5)), red, solid
text: 3.7, 4.5, "$\ell$", top-right
ticks: off
polygon: (2.5, 3), (2.8, 3), (2.8, 3.4), (2.5, 3.4)
fontsize: 24
:::


Funksjonen $f$ er gitt ved 

$$
f(x) = x^2
$$

Et linjestykke $\ell$ går fra et punkt $P(6, 3)$ til et punkt $(x, f(x))$ på grafen til $f$.

Bestem koordinatene til punktet $(x, f(x))$ slik at linjestykket $\ell$ er kortest mulig.



:::{hint} Hint
For å gjøre et uttrykk $\sqrt{L(x)}$ minst mulig, holder det å gjøre $L(x)$ minst mulig.
:::




:::::::::::::::
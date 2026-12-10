# Vekstfart

:::{goals} Vis læringsmål
* Kunne regne ut gjennomsnittlig vekstfart
* Kunne beregne momentan vekstfart med den deriverte
* Kunne forklare sammenhengen mellom den deriverte og stigningstallet til tangenter
* Kunne finne den deriverte $f'$ til en polynomfunksjon $f$ og redegjøre for sammenhengen mellom grafen til $f$ og grafen til $f'$
* Kunne finne stasjonære punkter og bestemme om de er toppunkter, bunnpunkter eller terrassepunkter.
:::


For de fleste funksjoner $f$ vil stigningen til grafen variere fra punkt til punkt. Noen steder er den bratt, mens andre steder er den slak. For slike funksjoner er én ting sikkert: Funksjonsverdiene $f(x)$ endrer seg når vi endrer på $x$. Her skal vi se på hvordan vi kan på en meningsfull måte beskrive denne "stigningen". 


## Gjennomsnittlig vekstfart

Mellom to punkter $(a, f(a))$ og $(b, f(b))$ på grafen til $f$, kan vi regne ut den *gjennomsnittlige stigningen* til grafen. Dette kaller vi for **gjennomsnittlig vekstfart**.

:::::::::::::::{summary} Definisjon: Gjennomsnittlig vekstfart

:::{plot}
width: 100%
align: right
ticks: off
fontsize: 28
function: 1/3 * (x + 1) * (x - 1) * (x - 3) + 1, f
let: a = -1
let: b = 3.5
point: (a, f(a))
point: (b, f(b))
line: (a, f(a)), (b, f(b)), red
text: a, f(a), "$(a, f(a))$", top-left
text: b, f(b), "$(b, f(b))$", top-left
:::

Den gjennomsnittlige vekstfarten til grafen til $f$ i intervallet $[a, b]$ er definert som

$$
\dfrac{\Delta f}{\Delta x} = \dfrac{f(b) - f(a)}{b - a}
$$


* Svaret forteller oss i gjennomsnitt hvor mye grafen til $f$ stiger eller synker fra $x = a$ til $x = b$. 
* Linja gjennom $(a, f(a))$ og $(b, f(b))$ kaller vi for en **sekant**. Stigningstallet til denne linja er lik den gjennomsnittlige vekstfarten til grafen til $f$ mellom de to punktene.

:::::::::::::::



:::::::::::::::{example} Eksempel 1
En tredjegradsfunksjon $f$ er gitt ved 

$$
f(x) = x^3 - 2x + 1
$$

Bestem den gjennomsnittlige vekstfarten til $f$ i intervallet $[0, 2]$.


::::{solution}
---
open:
---

$$
\begin{align*}
\dfrac{\Delta f}{\Delta x} &= \dfrac{f(2) - f(0)}{2 - 0} \\
\\
&= \dfrac{2^3 - 2\cdot 2 + 1 - (0^3 - 2\cdot 0 + 1)}{2} \\
\\
&= \dfrac{8 - 4 + 1 - (0 - 0 + 1)}{2} \\
\\
&= 2
\end{align*}
$$

Tolkningen av svaret er at grafen til $f$ vokser i gjennomsnitt med $2$ enheter per $x$-enhet i intervallet $[0, 2]$.
::::

:::::::::::::::



---




## Momentan vekstfart

:::{plot}
width: 100%
align: right
ticks: off
fontsize: 28
function: 1/8 * (x + 1) * (x - 1) * (x - 3) + 1, f
let: a = 4
point: (a, f(a))
tangent: a, f, solid, gray
line-segment: (a, f(a)), (a + 1, f(a)), gray, dashed
def: g(x) = 1/8 * (x + 1) * (x - 1) * (x - 3) + 1
def: T(x) = g(a) + (g(a + 0.0001) - g(a)) / 0.0001 * (x - a)
line-segment: (a + 1, f(a)), (a + 1, T(a + 1)), red, dashed
xmin: -1
ymin: -1
ymax: 8
text: 0.5 * (a + a + 1), f(a), "$1$", bottom-center
text: a + 1, 0.5 * (f(a) + T(a + 1)), "$f'(a)$", center-right
text: a, f(a), "$(a, f(a))$", top-left
lw: 3.5
:::

Vi kunne tenkt oss en måte å si hva stigningen er *akkurat* i et bestemt punkt på grafen. Det gir jo mening å lure på hvor bratt en hoppbakke i et bestemt punkt i hoppbakken. 

For å definere denne stigningen i et bestemt punkt $(a, f(a))$ på grafen til en funksjon $f$, så tenker vi oss at vi tegner en linje gjennom punktet som så vidt berører grafen i dette punktet, men ikke i noe annet punkt i nabolaget til punktet, som vist i figuren til høyre.



Linja kaller vi for en **tangent**. Stigningstallet til tangenten kaller vi for den **momentane vekstfarten** til grafen til $f$ i punktet. Vi skriver dette stigningstallet som $f'(a)$. 



:::::::::::::::{summary} Definisjon: Momentan vekstfart

:::{plot}
width: 100%
align: right
ticks: off
fontsize: 28
function: 1/8 * (x + 1) * (x - 1) * (x - 3) + 1, f
let: a = 4
point: (a, f(a))
tangent: a, f, solid, gray
line-segment: (a, f(a)), (a + 1, f(a)), gray, dashed
def: g(x) = 1/8 * (x + 1) * (x - 1) * (x - 3) + 1
def: T(x) = g(a) + (g(a + 0.0001) - g(a)) / 0.0001 * (x - a)
line-segment: (a + 1, f(a)), (a + 1, T(a + 1)), red, dashed
xmin: -1
ymin: -1
ymax: 8
text: 0.5 * (a + a + 1), f(a), "$1$", bottom-center
text: a + 1, 0.5 * (f(a) + T(a + 1)), "$f'(a)$", center-right
text: a, f(a), "$(a, f(a))$", top-left
lw: 3.5
:::


Den momentane vekstfarten til en funksjon $f$ i et punkt $(a, f(a))$ er stigningstallet til en tangent til grafen i dette punktet. 

Vi skriver dette som 

$$
\boxed{f'(a) = \mathrm{momentan \, vekstfart \, i \,} a}
$$

:::::::::::::::




Selv om vi vet i prinsippet hva momentan vekstfart skal være, så er det foreløpig ganske uklart hvordan vi kan beregne den i praksis. For nå skal vi begrense oss til å fokusere på tolkning og grafiske sammenhenger mellom funksjonen $f$ og dens deriverte. 



## Grafen til $f'$

Når grafen til en funksjon $f$ stiger, så vil $f'(x)$ være positiv. Når grafen til $f$ synker, så vil $f'(x)$ være negativ. I punkter der hvor grafen til $f$ 
har et topp- eller bunnpunkt, så vil $f'(x) = 0$ siden grafen til $f$ ikke har noen stigning i de punktene. Se figurene nedenfor. 


::::{multi-plot2}
---
rows: 1
cols: 2
fontsize: 24
---
:::{plot} 
width: 100%
function: (1/3 * (x - 1)**3 - 4*x + 15), f
xmin: -5
xmax: 7
grid: off
ymin: -5
ymax: 30
ystep: 2
ticks: off
point: (-3, f(-3))
tangent: -3, f, teal, dashed
annotate: (-6, f(-3) + 8), (-3, f(-3)), "$f'(x) > 0$", 0.2
point: (1, f(1))
tangent: 1, f, red, dashed
annotate: (1, f(1) + 10), (1, f(1)), "$f'(x) < 0$", -0.2
:::

:::{plot} 
width: 100%
function: (1/3 * (x - 1)**3 - 4*x + 15), f
xmin: -5
xmax: 7
grid: off
ymin: -5
ymax: 30
ystep: 2
ticks: off
point: (-1, f(-1))
tangent: -1, f, red, dashed
annotate: (2, f(3) + 20), (-1, f(-1)), "$f'(x) = 0$", 0.2
point: (3, f(3))
tangent: 3, f, red, dashed
annotate: (2, f(3) + 20), (3, f(3)), "$f'(x) = 0$", -0.2
:::
::::



Dersom vi kontinuerlig varierer punkter på grafen til $f$ vi tegner inn tangenter til, så vil vi få tangenter som har forskjellige stigningstall. Da kan vi får en helt egen graf for $f'$ som viser stigningstallene til tangentene som $y$-verdi for hver $x$-verdi vi tegner inn tangenten på grafen til $f$. 



::::{multi-interactive-graph}
---
rows: 1
cols: 2
interactive-var: a, -3, 5, 17
interactive-var-start: 4
---

:::{interactive-graph} 
function: (1/3 * (x - 1)**3 - 4*x + 15), f
xmin: -4
xmax: 8
grid: off
ymin: -5
ymax: 30
ystep: 2
yticks: off
tangent: a, f, gray, solid
line-segment: (a, f(a)), (a + 1, f(a)), gray, dashed
def: g(x) = (1/3 * (x - 1)**3 - 4*x + 15)
def: T(x) = g(a) + (g(a + 0.0001) - g(a)) / 0.0001 * (x - a)
line-segment: (a + 1, f(a)), (a + 1, T(a + 1)), red, dashed
point: (a, f(a))
text: 0.5 * (a + a + 1), f(a), "$1$", bottom-center
def: h(x) = x**2 - 2*x - 3
text: a + 1, 0.5 * (f(a) + T(a + 1)), "${h(a):.2f}$", center-right
fontsize: 26
:::


:::{interactive-graph} 
function: x**2 - 2*x - 3, f'
xmin: -4
xmax: 8
grid: off
ymin: -8
ymax: 16
ystep: 2
def: g(x) = x**2 - 2*x - 3
point: (a, g(a))
line-segment: (a, g(a)), (0, g(a)), dashed, red
fontsize: 26
:::

::::






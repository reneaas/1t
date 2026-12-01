# Derivasjon og vekstfart

:::{goals} Vis læringsmål
* Kunne regne ut gjennomsnittlig vekstfart
* Kunne beregne momentan vekstfart med den deriverte
* Kunne forklare sammenhengen mellom den deriverte og stigningstallet til tangenter
* Kunne finne den deriverte $f'$ til en polynomfunksjon $f$ og redegjøre for sammenhengen mellom grafen til $f$ og grafen til $f'$
* Kunne finne stasjonære punkter og bestemme om de er toppunkter, bunnpunkter eller terrassepunkter.
:::



## Gjennomsnittlig vekstfart

For en polynomfunksjon $f$, så vil stigningen til grafen variere fra punkt til punkt. Noen steder er den bratt, mens andre steder er den slak. Mellom to punkter $(a, f(a))$ og $(b, f(b))$ på grafen til $f$, kan vi regne ut den *gjennomsnittlige stigningen* til grafen. Dette kaller vi for **gjennomsnittlig vekstfart**.

:::::::::::::::{summary} Gjennomsnittlig vekstfart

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
&= \dfrac{2^3 - 2\cdot 3 + 1 - (0^3 - 2\cdot 0 + 1)}{2} \\
\\
&= \dfrac{8 - 6 + 1 - (0 - 0 + 1)}{2} \\
\\
&= \dfrac{3}{2}
\end{align*}
$$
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


Vi tenker oss at vi har en polynomfunksjon $f$, og så lurer vi på hva stigningen til grafen er **akkurat i** punktet $(a, f(a))$. Vi tenker oss at denne stigningen er lik stigningstallet til en spesiell linje som *sneier* grafen i $(a, f(a))$ og har samme stigning som grafen i dette punktet. Vi kaller denne linja for en **tangent** til grafen i punktet.

Stigningstallet til tangenten kaller vi for den **momentane vekstfarten** til grafen til $f$ i punktet. Vi skriver dette som

$$
\boxed{f'(a) = \mathrm{momentan \, vekstfart \, i \,} a}
$$

Nå dersom vi varierer punktet $(a, f(a))$ på grafen til $f$, så vil vi få forskjellige tangenter som har forskjellige stigningstall siden stigningen til grafen varierer fra punkt til punkt. Da kan vi tegne et egen graf som viser hvilket stigningstall tangentene har på $y$-aksen for hver verdi av $x = a$. Grafen til denne funksjonen skal vi kalle for $f'$. Nedenfor ser du grafen til en funksjon $f$ til venstre, og grafen til en funksjon $f'$ som viser stigningstallet til tangentene på høyre side. Figuren er interaktiv, så du kan variere verdien til $a$ og se på nærmere på sammenhengen mellom de to grafene.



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
xmax: 7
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
:::


:::{interactive-graph} 
function: x**2 - 2*x - 3, f'
xmin: -4
xmax: 7
grid: off
ymin: -8
ymax: 16
ystep: 2
def: g(x) = x**2 - 2*x - 3
point: (a, g(a))
line-segment: (a, g(a)), (0, g(a)), dashed, red
:::

::::


Selv om vi vet i prinsippet hva momentan vekstfart skal være, så er det foreløpig ganske uklart hvordan vi kan beregne den i praksis. Dette problemet skal vi angripe nå.




## Den deriverte
Det at vi kan variere punkter på grafen til $f$ for å finne tangenter med ulike stigningstall gir oss grafen til en ny funksjon. Denne funksjonen kaller vi for $f'$ som vi leser som "$f$-derivert". Fra den interaktive figuren ovenfor kan vi se at når $f$ var en tredjegradsfunksjon, så var $f'$ en andregradsfunksjon. Dette er ikke en tilfeldighet:


:::::::::::::::{summary} Den deriverte til en polynomfunksjon
Hvis $f$ er en polynomfunksjon av grad $n$, så $f'$ en polynomfunksjon av grad $n - 1$.


:::::::::::::::


Hvis vi kjenner $f(x)$ for en polynomfunksjon, kan vi finne uttrykket for dens deriverte ved å følge noen regneregler vi kaller for **derivasjonsregler**. Vi sier at vi **deriverer** $f(x)$ når vi finner $f'(x)$ fra $f(x)$.



:::::::::::::::{summary} Derivasjonsregler for polynomer

:::{table}
labels: Regel, Formel
$1$, $(x^n)' = n \cdot x^{n-1}$
$2$, $(a x^n)' = a (x^n)'$
$3$, $(ax^n + bx^m)' = (ax^n)' + (bx^m)'$
$4$, $C' = 0$ der $C$ er en konstant
$5$, $(ax)' = a$
:::
:::::::::::::::



---

La oss se på hvordan vi deriverer en polynomfunksjon i praksis:


:::::::::::::::{example} Eksempel 2
En polynomfunksjon $f$ er gitt ved 

$$
f(x) = 2x^3 - 4x^2 + 2x - 5
$$

Bestem $f'(x)$.


::::{solution}
---
open:
---
$$
\begin{align*}
f'(x) &= (2x^3 - 4x^2 + 2x - 5)' \\
\\
&= (2x^3)' - (4x^2)' + (2x)' - 5' \\
\\
&= 2(x^3)' - 4(x^2)' + 2 - 0 \\
\\
&= 2 \cdot 3 x^{3 - 1} - 4 \cdot 2 x^{2 - 1} + 2 - 0 \\
\\
&= 6x^2 - 8x + 2
\end{align*}
$$
::::


:::::::::::::::



---


Så et eksempel der vi beregner den momentane vekstfarten i et punkt (som er stigningstallet til tangenten i punktet):

:::::::::::::::{example} Eksempel 3
Funksjonen $f$ er gitt ved

$$
f(x) = 2x^3 - 4x^2 + 2x - 5
$$

Bestem stigningstallet til tangenten til grafen til $f$ i punktet $(2, f(2))$.


::::{solution}
---
open:
---
Fra eksempel 2 har vi at 

$$
f'(x) = 6x^2 - 8x + 2
$$

Stigningstallet til tangenten er da 

$$
f'(2) = 6 \cdot 2^2 - 8 \cdot 2 + 2 = 24 - 16 + 2 = 10
$$

::::

:::::::::::::::



## Sammenheng mellom grafen til $f$ og grafen til $f'$

Når grafen til en funksjon $f$ stiger, så vil $f'(x)$ være positiv. Når grafen til $f$ synker, så vil $f'(x)$ være negativ. I punkter der hvor grafen til $f$ har et topp- eller bunnpunkt, så vil $f'(x) = 0$ siden grafen til $f$ ikke har noen stigning der. 

Men vi kan også ha punkter der hvor grafen ikke har noen stigning, men grafen stiger rett før og rett etter, eller synker rett før og rett etter. Slike punkter kalles for **terrassepunkter**. 

Altså vil nullpunktene til $f'$ være punkter der grafen til $f$ har null stigning. Fellesbetegnelsen for toppunkter, bunnpunkter og terrassepunkter er **stasjonære punkter**.



:::::::::::::::{example} Eksempel 4

Nedenfor ser du grafen til en polynomfunksjon $f$ på venstre side og grafen til den deriverte $f'$ på høyre side.


::::{multi-plot2}
---
rows: 1
cols: 2
fontsize: 24
---
:::{plot}
function: 1/5 * x**5 - 3/4 * x**4 - x**3 + 11/2 * x**2 - 6*x - 5, f
ymax: 25
ymin: -25
xmax: 5
xmin: -4
ystep: 5
point: (-2, f(-2))
point: (1, f(1))
point: (3, f(3))
:::

:::{plot}
function: x**4 - 3*x**3 - 3 * x**2 + 11*x - 6, f', red
ymax: 25
ymin: -25
xmax: 5
xmin: -4
ystep: 5
point: (-2, 0)
point: (1, 0)
point: (3, 0)
:::

::::

Vi kan legge merke til følgende sammenhenger mellom de to grafene:

* Grafen til $f$ har et toppunkt når $x = -2$. Dette tilsvarer et nullpunkt på grafen til $f'$. Rett før $x = -2$ så stiger grafen til $f$, og da er $f'(x)$ positiv. Rett etter $x = -2$ så synker grafen til $f$ og da er $f'(x)$ negativ.
* Grafen til $f$ har et terrassepunkt når $x = 1$ siden grafen synker rett før og rett etter punktet. Samtidig ser vi at grafen til $f'$ har et nullpunkt i $x = 1$, men $f'(x)$ har samme fortegn på hver side av punktet.
* Grafen til $f$ har et bunnpunkt når $x = 3$. Dette tilsvarer et nullpunkt på grafen til $f'$. Rett før $x = 3$ så synker grafen til $f$, og da er $f'(x)$ negativ. Rett etter $x = 3$ så stiger grafen til $f$ og da er $f'(x)$ positiv.


:::::::::::::::






:::::::::::::::{summary} Grafisk sammenheng mellom $f$ og $f'$


::::{multi-plot2}
---
rows: 1
cols: 2
fontsize: 24
---
:::{plot}
function: 1/5 * x**5 - 3/4 * x**4 - x**3 + 11/2 * x**2 - 6*x - 5, f
ymax: 25
ymin: -25
xmax: 5
xmin: -4
ticks: off
point: (-2, f(-2))
point: (1, f(1))
point: (3, f(3))
text: -2, f(-2), "Toppunkt", top-center
text: 1, f(1), "Terrassepunkt", top-right
text: 3, f(3), "Bunnpunkt", bottom-right
:::

:::{plot}
function: x**4 - 3*x**3 - 3 * x**2 + 11*x - 6, f', red
ymax: 25
ymin: -25
xmax: 5
xmin: -4
ticks: off
point: (-2, 0)
point: (1, 0)
point: (3, 0)
:::

::::


* Når grafen til $f$ stiger, så er $f'(x) \gt 0$
* Når grafen til $f$ synker, så er $f'(x) \lt 0$
* Der grafen til $f$ har null stigning, så er $f'(x) = 0$. Da vil grafen til $f'$ skjære $x$-aksen. Grafen til $f$ vil da 
    1) Et toppunkt hvis $f'(x)$ er positiv før og negativ etter punktet
    2) Et bunnpunkt hvis $f'(x)$ er negativ før og positiv etter punktet
    3) Et terrassepunkt hvis $f'(x)$ har samme fortegn på begge sider av punktet




:::::::::::::::















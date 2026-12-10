# Den deriverte


:::{goals} Vis læringsmål
* Kunne derivere polynomfunksjoner
* Kunne bestemme uttrykk for $f(x)$ og $f'(x)$ fra opplysninger om $f$ og $f'$
* Kunne bestemme likningen til en tangent til grafen til en funksjon
:::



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





:::::::::::::::{summary} Stasjonære punkter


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


---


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















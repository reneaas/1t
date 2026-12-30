# Den deriverte


:::{goals} Vis læringsmål
* Kunne derivere polynomfunksjoner
* Kunne bestemme uttrykk for $f(x)$ og $f'(x)$ fra opplysninger om $f$ og $f'$
* Kunne bestemme likningen til en tangent til grafen til en funksjon
:::


Å finne et uttrykk for den deriverte $f'(x)$ til en funksjon $f(x)$, vil i 1T avgrenses til polynomfunksjoner. Vi skal først bemerke oss en viktig sammenheng mellom $f$ og $f'$ når vi begrenser oss til polynomfunksjoner:

:::::::::::::::{summary} Den deriverte til en polynomfunksjon
Hvis $f$ er en polynomfunksjon av grad $n$, så er $f'$ en polynomfunksjon av grad $n - 1$.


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


---


## Tangenter
Stigningstallet til tangenter er i utgangspunktet det vi har definert som den momentane vekstfarten til en funksjon $f$, og den deriverte $f'(x)$ er funksjonen som gir oss disse stigningstallene. Dette lar oss blant annet bestemme likningen til en tangent med ettpunktsformelen.


:::::::::::::::{summary} Likningen til en tangent

:::{plot}
width: 100%
align: right
ticks: off
fontsize: 28
function: 1/8 * (x + 1) * (x - 1) * (x - 3) + 1, f
let: a = 4
point: (a, f(a))
tangent: a, f, solid, red
line-segment: (a, f(a)), (a + 1, f(a)), gray, dashed
def: g(x) = 1/8 * (x + 1) * (x - 1) * (x - 3) + 1
def: T(x) = g(a) + (g(a + 0.0001) - g(a)) / 0.0001 * (x - a)
line-segment: (a + 1, f(a)), (a + 1, T(a + 1)), gray, dashed
xmin: -1
ymin: -1
ymax: 8
text: 0.5 * (a + a + 1), f(a), "$1$", bottom-center
text: a + 1, 0.5 * (f(a) + T(a + 1)), "$f'(a)$", center-right
text: a, f(a), "$(a, f(a))$", top-left
lw: 3.5
:::


Likningen til en tangent til grafen til $f$ i et punkt $(a, f(a))$ er gitt ved 

$$
\boxed{y = f(a) + f'(a) \cdot (x - a)}
$$



::::{proof} Vis forklaring
Ettpunktsformelen til en linje kan skrives på formen 

$$
y - y_0 = A(x - x_0)
$$

der $A$ er stigningstallet til linja. Dersom en linje tangerer en funksjon $f$ i et punkt $(a, f(a))$, må 

$$
x_0 = a \qog y_0 = f(a)
$$

Stigningstallet til tangenten må være lik den deriverte i punktet, så $A = f'(a)$. Dermed får vi 

$$
y - f(a) = f'(a) \cdot (x - a)
$$

$$
\boxed{y = f(a) + f'(a) \cdot (x - a)}
$$
::::


:::::::::::::::



---



:::::::::::::::{example} Eksempel 4
Funksjonen $f$ er gitt ved 

$$
f(x) = 2x^3 - 4x^2 + 2x - 5
$$

Bestem likningen til tangenten til grafen til $f$ i punktet $(2, f(2))$.


::::{solution}
---
open:
---
Fra Eksempel 3 har vi at 

$$
f'(2) = 10
$$

Videre har vi at 

$$
f(2) = 2 \cdot 2^3 - 4 \cdot 2^2 + 2 - 5 = 16 - 16 + 4 - 5 = -1
$$

Dermed er likningen til tangenten 

$$
y = f(2) + f'(2) \cdot (x - 2) = -1 + 10 \cdot (x - 2) = 10x - 21
$$


::::



:::::::::::::::


---




:::::::::::::::{example} Eksempel 5

:::{plot}
width: 350px
align: right
function: -x**2 + 4*x - 2, f
ticks: off
tangent: 1, f, solid, red
point: (1, f(1))
text: 1, f(1), "$(1, f(1))$", top-left
tangent: 3, f, solid, red
point: (3, f(3))
text: 3, f(3), "$(3, f(3))$", top-right
xmin: -1
xmax: 5
fontsize: 24
:::



Grafen til en andregradsfunksjon $f$ er vist til høyre. På grafen er det tegnet inn to tangenter.

* Tangenten i punktet $(1, f(1))$ har likningen $y = 2x - 1$.
* Tangenten i punktet $(3, f(3))$ har likningen $y = -2x + 11$.


Bestem $f'(x)$ og $f(x)$.


::::{solution}
---
open:
---
* Tangenten i $(1, f(1))$ har stigningstall $2$ som betyr at $f'(1) = 2$. 
* Tangenten i $(3, f(3))$ har stigningstall $-2$ som betyr at $f'(3) = -2$. 

Siden $f$ er en andregradsfunksjon, må $f'(x)$ være en lineær funksjon. Stigningstallet til $f'(x)$ får vi ved å bruke de to punktene:

$$
a = \dfrac{f'(3) - f'(1)}{3 - 1} = \dfrac{-2 - 2}{2} = -2
$$

Med ettpunktsformelen kan vi derfor finne et uttrykk for $f'(x)$:

$$
y = -2(x - 1) + 2 = -2x + 4 \limplies \boxed{f'(x) = -2x + 4}
$$


For å finne $f(x)$, må vi derivere baklengs: 

$$
f'(x) = -2x + 4 \limplies f(x) = -x^2 + 4x + c
$$

Nå trenger vi ett punkt på grafen til $f$ for å bestemme konstantleddet $c$. Siden tangenten $y = 2x - 1$ går gjennom grafen til $f$ i punktet $(1, f(1))$, kan vi finne $y$-koordinaten ved å sette inn $x = 1$ i uttrykket:

$$
y = 2 \cdot 1 - 1 = 1 \limplies f(1) = 1
$$

Dermed har vi at 

$$
f(1) = -1^2 + 4 \cdot 1 + c = 1 \limplies c = -2
$$

Dermed er 

$$
\boxed{f(x) = -x^2 + 4x - 2}
$$


::::


:::::::::::::::





# Funksjonsdrøfting


:::{goals} Vis læringsmål
* Kunne bruke den deriverte til å finne stasjonære punkter.
* Kunne avgjøre om et stasjonært punkt er et toppunkt, bunnpunkt eller terrassepunkt.
:::


Å **drøfte** en funksjon handler om å bestemme egenskapene til funksjonen. Vi har allerede jobbet ganske mye med å finne nullpunkter funksjoner, men vi har i stor grad unngått det å bestemme topp- og bunnpunkter. Punkter der den deriverte $f'(x) = 0$ *kan* være punkter der grafen til $f$ har et toppunkt eller bunnpunkt. Men det finnes også punkter der grafen har verken eller, som er et type punkt vi kaller for et **terrassepunkt**. En fellesbetegnelse for de tre punktene er **stasjonære punkter**: Punkter der $f'(x) = 0$. 

Her skal vi se på hvordan vi finner stasjonære punkter og hvordan vi avgjør hva slags type punkt det er. Vi skal her også begrense oss til polynomfunksjoner siden dette er den eneste funksjonstypen vi vet hvordan vi deriverer i 1T. 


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

Et **stasjonært punkt** er et punkt der $f'(x) = 0$, altså et nullpunkt for grafen til $f'$. Et stasjonært punkt kommer i tre varianter:

1. **Topppunkt:** Grafen til $f$ stiger før punktet og synker etter punkter.
2. **Bunnpunkt:** Grafen til $f$ synker før punktet og stiger etter punktet.
3. **Terrassepunkt:** Grafen til $f$ vil enten stige eller synke både før og etter punktet. Altså har $f'(x)$ samme fortegn på hver side av punktet.


:::::::::::::::


---


:::::::::::::::{example} Eksempel 1

Nedenfor ser du grafen til en polynomfunksjon $f$ på venstre side og fortegnslinja til $f'(x)$ på høyre side.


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

:::{signchart-2}
width: 100%
function: x**4 - 3*x**3 - 3 * x**2 + 11*x - 6, f'(x)
factors: false
fontsize: 32
:::


::::

* I $x = -2$ har grafen et toppunkt. I fortegnslinja til $f'(x)$ ser vi at $f'(x)$ skifter fra positiv til negativ, altså at grafen til $f$ først stiger og så synker.

* I $x = 1$ har grafen et terrassepunkt. I fortegnslinja til $f'(x)$ ser vi at fortegnet er likt på hver side av punktet. Her er det negativt som svarer til at grafen til $f$ synker både før og etter punktet.

* I $x = 3$ har grafen et bunnpunkt. I fortegnslinja til $f'(x)$ ser vi at fortegnet skifter fra negativt til positivt, altså at grafen til $f$ først synker og så stiger.


:::::::::::::::



---



:::::::::::::::{example} Eksempel 2
Funksjonen $f$ er gitt ved 

$$
f(x) = x^3 - 6x^2 + 9x + 6.
$$

Bestem de stasjonære punktene til $f$ og avgjør hva slags type punkt det er.


::::{solution}
---
open:
---
De stasjonære punktene til $f$ er gitt ved løsningene til $f'(x) = 0$. Vi har at 

$$
f'(x) = 3x^2 - 12x + 9 = 3(x^2 - 4x + 3) = 0
$$

Vi bruker $abc$-formelen:

$$
x = \dfrac{4 \pm \sqrt{16 - 12}}{2} = \dfrac{4 \pm 2}{2} = 2 \pm 1 = \begin{cases} 3 \\ \\ 1 \end{cases}
$$

Altså har grafen til $f$ stasjonære punkter i $x = 1$ og $x = 3$. Vi kan nå faktorisere den deriverte som

$$
f'(x) = 3(x - 1)(x - 3)
$$

Så tegner vi en fortegnslinje for å avgjøre hva slags type punkter de er:


:::{signchart-2}
width: 60%
function: 3*(x - 1)*(x - 3), f'(x)
:::


Vi ser at grafen til $f$ stiger før $x = 1$ og synker etter som betyr at grafen har et toppunkt når $x = 1$. Grafen synker før $x = 3$ og stiger etter som betyr at grafen har et bunnpunkt når $x = 3$.

$y$-koordinatene til de to punktene er

$$
f(1) = 1 - 6 + 9 + 6 = 10
$$

$$
f(3) = 27 - 54 + 27 + 6 = 6
$$

Altså har grafen til $f$ et toppunkt i $(1, 10)$ og et bunnpunkt i $(3, 6)$.



::::

:::::::::::::::














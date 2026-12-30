# Generelle rasjonale funksjoner

:::::{goals} Læringsmål
* Kunne bestemme horisontale eller skrå asymptoter til en rasjonal funksjon. 
* Kunne bestemme nullpunktene til en rasjonal funksjon. 
* Kunne bestemme vertikale asymptoter til en rasjonal funksjon.
* Kunne anvende kunnskap om egenskapene til rasjonale funksjoner til å tegne fortegnslinjer, skissere grafer og bestemme mulige funksjonsuttrykk fra graf.
:::::


Generelt sett er en rasjonal funksjon $f(x) = \dfrac{P(x)}{Q(x)}$ en brøk der både telleren $P(x)$ og nevneren $Q(x)$ er polynomer. Mangfoldet til rasjonale funksjoner er stort, og nedenfor ser du noen eksempler. Fra grafene kan vi spesielt merke oss at 

1. Nullpunktene til $f$ er felles med nullpunktene til telleren $P(x)$.
2. Vertikale asymptoter til $f$ er felles med nullpunktene til $Q(x)$.



::::{multi-plot2}
---
rows: 2
cols: 2
---

:::{plot}
width: 100%
fontsize: 22
function: ((x - 2) * (x + 3)) / (x**2 - 1), f
point: (-3, 0)
point: (2, 0)
hline: 1, dashed
vline: -1, dashed
vline: 1, dashed
yticks: off
grid: off
ymax: 10
text: -5, 7, "$f(x) = \displaystyle \frac{(x + 3)(x - 2)}{(x + 1)(x - 1)}$", center-center
xmin: -6
:::

:::{plot}
width: 100%
fontsize: 22
function: (x**2 - 4) / (x - 1), g
point: (-2, 0)
point: (2, 0)
vline: 1, dashed
yticks: off
grid: off
implicit-curve: y = x + 1, dashed, red
ymax: 10
ymin: -10
text: -5, 7, "$g(x) = \displaystyle \frac{(x + 2)(x - 2)}{x - 1}$", center-center
:::

:::{plot}
width: 100%
fontsize: 22
function: 1 / (x - 2), h
vline: 2, dashed
yticks: off
grid: off
hline: 0, dashed
text: -5, 5, "$h(x) = \displaystyle \frac{1}{x - 2}$", center-center
:::

:::{plot}
width: 100%
fontsize: 22
function: (x - 1) / (x**2 + 1), p
yticks: off
grid: off
hline: 0, dashed
ymax: 3
ymin: -3
point: (1, 0)
text: -5, 2, "$p(x) = \displaystyle \frac{x - 1}{x^2 + 1}$", center-center
:::
::::









## Horisontale og skrå asymptoter
For å forstå hvordan en rasjonal funksjon får horisontale eller skrå asymptoter, må vi gjenopplive kunnskapen vår om polynomdivisjon.


:::::::::::::::{summary} Polynomdivisjon: Dekomposisjon
La $P(x)$ og $Q(x)$ være polynomer. Da kan vi alltid dekomponere brøken $\dfrac{P(x)}{Q(x)}$ i to deler:

$$
\dfrac{P(x)}{Q(x)} = \underbrace{K(x)}_{\mathrm{kvotient}} + \underbrace{\dfrac{R(x)}{Q(x)}}_{\mathrm{restledd}}
$$

der $K(x)$ er et polynom vi kaller for **kvotienten** og $R(x)$ er et polynom vi kaller for **resten**. 

* Graden til $R(x)$ vil være minst én grad mindre enn graden til $Q(x)$. 
* Graden til $K(x)$ vil være lik graden til $P(x)$ minus graden til $Q(x)$.


Dersom graden til $Q(x)$ er større enn graden til $P(x)$, så er $K(x) = 0$.

:::::::::::::::


Det som er spesielt med denne dekomposisjonen, er at når $|x|$ blir stor, så vil restleddet nærme seg null, Samtidig vil brøken være omtrent lik kvotienten $K(x)$ når $|x|$ blir stor siden restleddet da er forsvinnende lite. Kanskje er du ikke helt overbevist om dette. La oss illustrere dette med et eksempel. 


:::::::::::::::{example} Eksempel 1 
Vi lar funksjonen $f$ være gitt ved 

$$
f(x) = \dfrac{4x^2 - 8}{2x^2 - 6x + 1}
$$

Med polynomdivisjon kan vi da dekomponere $f(x)$ i to ledd:

:::{polydiv}
---
p: 4x^{2} - 8
q: 2x^{2} - 6x + 1
width: 70%
---
:::

Altså er 

$$
f(x) = 2 + \dfrac{12x - 10}{2x^2 - 6x + 1}
$$

La oss nå si at $x = 1~000~000$. Da er $x^2 = 1~000~000~000~000$, altså *vesentlig* større enn $x$. Mer generelt, vil $x^2$ være mye større enn $x$ når $x$ er stor. Dermed kan vi si at når $x$ er stor, så vil 

$$
f(x) = 2 + \dfrac{12x - 10}{2x^2 - 6x + 1} \approx 2 + \dfrac{12x}{2x^2} = 2 + \dfrac{6}{x} \approx 2
$$


Dermed vil verdien til $f(x)$ være omtrent lik $2$ når $x$ er stor, som er det samme som kvotienten $K(x) = 2$ i divisjonen. Dette betyr at grafen til $f$ har en horisontal asymptote med likningen

$$
\boxed{y = 2}
$$


Du kan kjøre programmet nedenfor for å se at dette faktisk er tilfellet.


:::{interactive-code}
def f(x):
    return (4 * x**2 - 8) / (2 * x**2 - 6*x + 1)

for x in [100, 1_000, 10_000, 100_000, 1_000_000]:
    kvotient = 2
    restledd = (12 * x - 10) / (2*x**2 - 6*x + 1)

    print(f"{x = } \\t {f(x) = :.6f} \\t {kvotient = :.6f} \\t {restledd = :.6f}")


:::


Det samme vil være tilfellet om vi lar $x$ bli stor og negativ:


:::{interactive-code}
def f(x):
    return (4 * x**2 - 8) / (2 * x**2 - 6*x + 1)

for x in [-100, -1_000, -10_000, -100_000, -1_000_000]:
    kvotient = 2
    restledd = (12 * x - 10) / (2*x**2 - 6*x + 1)

    print(f"{x = } \\t {f(x) = :.6f} \\t {kvotient = :.6f} \\t {restledd = :.6f}")


:::


:::::::::::::::

Konsekvensen av observasjonen vi gjør her er som følger:


:::::::::::::::{summary} Horisontale og skrå asymptoter
Gitt en rasjonal funksjon $f(x) = \dfrac{P(x)}{Q(x)}$, kan vi alltid dekomponere $f(x)$ i to ledd med en kvotient $K(x)$ og et restledd $\dfrac{R(x)}{Q(x)}$ slik at

$$
f(x) = K(x) + \dfrac{R(x)}{Q(x)}
$$

Dersom grafen til $f$ har en horisontal eller skrå asymptote, er likningen til denne asymptoten gitt ved 

$$
\boxed{y = K(x)}
$$


:::::::::::::::

Setningen ovenfor er generell, men det vil være nyttig å dele den opp i tre spesialtilfeller som vi kan bruke i praksis:

1. Horisontale asymptoter $y = k$ der $k \neq 0$
2. Horisontale asymptoter $y = 0$
3. Skrå asymptoter



:::::::::::::::{summary} Spesialtilfelle: Horisontale asymptoter $y = k$

En rasjonal funksjon $f(x) = \dfrac{P(x)}{Q(x)}$ der $P(x)$ og $Q(x)$ har samme grad, har en horisontal asymptote gitt ved likningen

$$
\boxed{y = \dfrac{a_P}{a_Q}}
$$

der $a_P$ og $a_Q$ er de ledende koeffisientene til $P(x)$ og $Q(x)$.



:::::::::::::::



:::::::::::::::{example} Eksempel 2 (horisontal asymptote $y = k$)
En rasjonal funksjon $f$ er gitt ved 

$$
f(x) = \dfrac{6x^2 - 8}{2x^2 - 6x + 1}
$$

Bestem likningen til $f$ sin skrå eller horisontale asymptote.


::::{solution}
---
open: 
---
Vi utfører polynomdivisjon for å dekomponere $f(x)$: 

:::{polydiv}
---
p: 6x^{2} - 8
q: 2x^{2} - 6x + 1
width: 75%
---
:::

Her ser vi at kvotienten er $K(x) = 3$ som betyr at grafen til $f$ har en horisontal asymptote med likningen 

$$
\boxed{y = 3}
$$

Siden 

$$
P(x) = 6x^2 - 8 \and Q(x) = 2x^2 - 6x + 1
$$

har vi at $a_P = 6$ og $a_Q = 2$ som vi kan se gir oss samme resultat som vi fikk ved polynomdivisjon:

$$
y = \dfrac{a_P}{a_Q} = \dfrac{6}{2} = 3
$$

Vi kan forstå dette som at når $\abs{x}$ blir stor, så vil

$$
f(x) = \dfrac{6x^2 - 8}{2x^2 - 6x + 1} \approx \dfrac{6x^2}{2x^2} = 3
$$

::::



:::::::::::::::



:::::::::::::::{summary} Spesialtilfelle: Horisontale asymptoter $y = 0$

En rasjonal funksjon $f(x) = \dfrac{P(x)}{Q(x)}$ vil ha en horisontal asymptote med likningen

$$
\boxed{y = 0}
$$

dersom graden til $Q(x)$ er større enn graden til $P(x)$.


:::::::::::::::



---


:::::::::::::::{example} Eksempel 3 (horisontal asymptote $y = 0$)
En rasjonal funksjon $f$ er gitt ved 

$$
f(x) = \dfrac{x^2 - 4}{x^3 - 6x + 1}
$$

Bestem likningen til $f$ sin skrå eller horisontale asymptote.

::::{solution}
---
open:
---
Siden graden til nevneren er større enn graden til telleren, så har grafen til $f$ en horisontal asymptote med likningen

$$
\boxed{y = 0}
$$

Vi kan forstå dette som at når $\abs{x}$ blir stor, så vil

$$
f(x) = \dfrac{x^2 - 4}{x^3 - 6x + 1} \approx \dfrac{x^2}{x^3} = \dfrac{1}{x} \approx 0
$$


::::


:::::::::::::::


---


:::::::::::::::{summary} Spesialtilfelle: Skrå asymptoter

Gitt en rasjonal funksjon $f(x) = \dfrac{P(x)}{Q(x)}$ der graden til $P(x)$ er én større enn graden til $Q(x)$, så vil grafen til $f$ ha en skrå asymptote.

:::::::::::::::



:::::::::::::::{example} Eksempel 4 (skrå asymptote)
Funksjonen $f$ er gitt ved 

$$
f(x) = \dfrac{x^2 - 4}{x - 1}
$$

Bestem likningen til den skrå asymptoten til grafen til $f$.

::::{solution}
---
open:
---
Vi utfører polynomdivisjon for å lese av uttrykket til kvotienten:

:::{polydiv}
---
p: x^{2}-4
q: x - 1
width: 60%
---
:::

Vi ser at kvotienten er $K(x) = x + 1$. Dermed har grafen til $f$ en skrå asymptote med likningen

$$
\boxed{y = x + 1}
$$


Hvis vi hadde brukt samme strategi som i de to foregående eksemplene når $\abs{x}$ blir stor, så får vi:

$$
f(x) = \dfrac{x^2 - 4}{x - 1} \approx \dfrac{x^2}{x} = x
$$

Så vi ser at grafen til $f$ oppfører seg som en lineær funksjon når $\abs{x}$ er stor, men vi mister informasjon om konstantleddet siden når $\abs{x}$ er stor så er $y = x + 1 \approx x$. Derfor må vi bruke polynomdivisjon for å få den fullstendige likningen til den skrå asymptoten.


::::


:::::::::::::::




## Nullpunkter

Å finne nullpunktene til en rasjonal funksjon $f(x) = \dfrac{P(x)}{Q(x)}$ handler om å lete etter nullpunktene til $P(x)$, og ekskludere eventuelle nullpunkter $P(x)$ og $Q(x)$ har til felles.


:::::::::::::::{summary} Nullpunktene til en rasjonal funksjon
For en rasjonal funksjon $f(x) = \dfrac{P(x)}{Q(x)}$, er nullpunktene til $f$ gitt ved nullpunktene til tellerpolynomet $P(x)$ bortsett fra punkter der nevneren $Q(x)$ også har nullpunkter.

Matematisk kan vi skrive dette som

$$
\boxed{f(x) = 0 \liff P(x) = 0 \and Q(x) \neq 0}
$$


:::::::::::::::



---



:::::::::::::::{example} Eksempel 5
En rasjonal funksjon $f$ er gitt ved 

$$
f(x) = \dfrac{x^2 - x - 6}{x^2 - 2x - 3}
$$


Bestem nullpunktene til $f$.

::::{solution}
---
open:
---
Vi har at 

$$
P(x) = x^2 - x - 6 \and Q(x) = x^2 - 2x - 3
$$


Nullpunktene til $P$ er gitt ved 

$$
P(x) = 0 \liff x^2 - x - 6 = 0
$$

$$
x = \dfrac{1 \pm \sqrt{1 + 24}}{2} = \dfrac{1 \pm 5}{2} = \begin{cases} 3 \\ \\ -2 \end{cases}
$$

Det betyr at $x = 3$ og $x = -2$ er kandidater for nullpunktene til $f$. 

Vi må sjekke at $Q(x) \neq 0$ i disse punktene, altså at det ikke også er nullpunkter for nevneren. Vi har at 

$$
\begin{align*}
Q(3) &= 3^2 - 2 \cdot 3 - 3 = 9 - 6 - 3 = 0 \\
\\
Q(-2) &= (-2)^2 - 2 \cdot (-2) - 3 = 4 + 4 - 3 = 5
\end{align*}
$$

Altså er det bare $\boxed{x = -2}$ som er et nullpunkt for $f$. 

::::


:::::::::::::::




## Vertikale asymptoter

Kandidater til vertikale asymptoter finner vi ved å se på nullpunktene til **nevneren** $Q(x)$. Men det er noen ekstra detaljer vi må ta hensyn til: 



:::::::::::::::{summary} Vertikale asymptoter

En rasjonal funksjon $f(x) = \dfrac{P(x)}{Q(x)}$ har en vertikal asymptote med likningen $x = x_1$ hvis og bare hvis faktoren $(x - x_1)$ forekommer flere ganger i $Q(x)$ enn i $P(x)$. 

Dette betyr at $x = x_1$ må være et nullpunkt for $Q(x)$ og må ha høyere {popup}`multiplisitet<Multiplisiteten til et nullpunkt $x = x_1$ er lik hvor mange faktorer av $(x - x_1)$ polynomet vil ha når det er faktorisert. For eksempel vil $x = 2$ ha multiplisitet lik $3$ i uttrykket $(x - 2)^3(x + 5)$, mens $x = -5$ har multiplisitet lik $1$.>` i $Q(x)$ enn i $P(x)$.

I praksis kan vi forkorte brøken så mye som mulig slik at vi får to polynomer $P_1(x)$ og $Q_1(x)$ som ikke har noen felles nullpunkter:

$$
f(x) = \dfrac{P(x)}{Q(x)} = \dfrac{P_1(x)}{Q_1(x)}
$$

Da vil $Q_1(x)$ sine nullpunkter gi alle de vertikale asymptotene til grafen til $f$.


:::::::::::::::


Strategien vår her vil være å nullpunktsfaktorisere $P(x)$ og $Q(x)$ og forkorte så mye som mulig. Alle lineære faktorer som gjenstår i nevneren vil gi vertikale asymptoter. 

:::::::::::::::{example} Eksempel 6
Funksjonen $f$ er gitt ved 

$$
f(x) = \dfrac{x^2 - 4}{x^2 - 4x - 12}
$$

Bestem eventuelle vertikale asymptoter til grafen til $f$.


::::{solution}
---
open:
---
Vi faktoriserer både telleren og nevneren:

$$
x^2 - 4 = (x + 2)(x - 2)
$$

og 

$$
x^2 - 4x - 12 = (x + 2)(x - 6)
$$

som gir at 

$$
f(x) = \dfrac{(x + 2)(x - 2)}{(x + 2)(x - 6)} = \dfrac{x - 2}{x - 6} \qfor x \neq -2
$$

Vi ser at vi sitter igjen med én faktor i nevneren som gir at grafen til $f$ har en vertikal asymptote med likningen

$$
x - 6 = 0 \liff \boxed{x = 6}
$$


Hva skjer i punktet $x = -2$ da? Grafen til $f$ får et **hull** der som har y-koordinaten:

$$
y = \dfrac{(-2) - 2}{(-2) - 6} = \dfrac{-4}{-8} = \dfrac{1}{2}
$$

Her er ikke den opprinnelige funksjonen definert. Grafen bare "hopper" over punktet $\left(-2, \dfrac{1}{2}\right)$ og etterlater et lite hull. 



::::


:::::::::::::::




---



## Sammensatte eksempler

Nå har vi sett på hvordan vi kan bestemme de ulike egenskapene til en rasjonal funksjon i isolasjon. La oss ta et fullstendig eksempel der vi finner alle egenskapene.



:::::::::::::::{example} Eksempel 7
Funksjonen $f$ er gitt ved 

$$
f(x) = \dfrac{x^2 - 4}{x + 1}
$$


Lag en skisse av grafen til $f$.


::::{solution}
---
open:
---
For å lage en skisse av grafen må vi finne de sentrale egenskapene til funksjonen. Vi starter med asymptoter:



**Skrå eller horisontale asymptote**

Vi kan se at tellergraden til $f$ er én større enn nevnergraden som sikrer at vi får en skrå asymptote. Vi bruker polynomdivisjon for å finne likningen:


:::{polydiv}
---
p: x^{2} - 4
q: x + 1
width: 60%
---
:::

Uttrykket til kvotienten er $x - 1$ som betyr at den skrå asymptoten til $f$ har likningen

$$
\boxed{y = x - 1}
$$



**Vertikale asymptoter**

Vi må nullpunktsfaktorisere telleren og nevneren og forkorte så mye som mulig. Vi har at

$$
f(x) = \dfrac{x^2 - 4}{x + 1} = \dfrac{(x - 2)(x + 2)}{x + 1}
$$

Altså hadde ikke telleren og nevneren noen felles faktorer. Dermed vil nullpunktet til nevneren gi oss likningen til den vertikale asymptoten:

$$
x + 1 = 0 \liff \boxed{x = -1}
$$


**Nullpunkter**

Siden vi allerede har faktorisert telleren og nevneren, og de ikke hadde noen felles faktorer, så vil nullpunktene til telleren gi oss nullpunktene til $f$. Dermed er nullpunktene

$$
\boxed{x = \pm 2}
$$



**Skisse av grafen**

:::{signchart-2}
width: 100%
align: right
function: (x**2 - 4) / (x + 1), f(x)
fontsize: 36
:::



Vi starter med å tegne en fortegnslinje for å ha kontroll på fortegnet til $f(x)$ i de ulike intervallene. I fortegnslinja tar vi med nullpunkter og vertikale asymptoter:


:::{plot}
width: 100%
align: right
function: (x**2 - 4) / (x + 1), f
line: 1, -1, dashed, red
vline: -1, dashed
point: (-2, 0)
point: (2, 0)
ticks: off
fontsize: 32
text: 2, 0, "$(2, 0)$", bottom-right
text: -2, 0, "$(-2, 0)$", top-left
annotate: (-5.5, 4), (-1, 4), "$x = -1$", 0.3
annotate: (1, 5), (3, 2), "$y = x - 1$", 0.3
:::



I skissa tar vi med:
* Asymptotene
* Nullpunktene
* En grov skisse av grafen til $f$. Vi husker på at rundt vertikale asymptoter vil $f(x)$ gå mot $\pm \infty$, mens grafen vil nærme seg horisontale eller skrå asymptoter når $\abs{x} \to \infty$ 






::::




:::::::::::::::



---



:::::::::::::::{example} Eksempel 8

:::{plot}
width: 350px
align: right
function: (2 * x**2 - 8) / (x**2 - 1), f
vline: -1, dashed
vline: 1, dashed
hline: 2, dashed
point: (-2, 0)
point: (2, 0)
fontsize: 24
:::


Grafen til en rasjonal funksjon $f$ er vist til høyre.

Bestem et mulig uttrykk for $f(x)$.



::::{solution}
---
open:
---
Grafen til $f$ har
* To nullpunkter $x = -2$ og $x = 2$
* To vertikale asymptoter $x = -1$ og $x = 1$
* En horisontal asymptote $y = 2$

Uttrykket til $f(x)$ vil være på formen 

$$
f(x) = \dfrac{P(x)}{Q(x)}
$$

Fra nullpunktene kan vi velge et andregradspolynom:

$$
P(x) = a(x + 2)(x - 2)
$$

Fra de vertikale asymptotene kan vi velge andregradspolynomet

$$
Q(x) = (x + 1)(x - 1)
$$

Siden grafen til $f$ har en horisontal asymptote $y = 2$, så kan vi sette den ledende koeffisienten til $P(x)$ til $a = 2$. Da får vi:

$$
\boxed{f(x) = \dfrac{2(x + 2)(x - 2)}{(x + 1)(x - 1)}}
$$

::::


:::::::::::::::



---



:::::::::::::::{example} Eksempel 9

:::{plot}
width: 350px
align: right
function: (-x**2 + 1) / (x + 2), f
vline: -2, dashed
line: -1, 2, dashed, red
point: (-1, 0)
point: (1, 0)
ymax: 12
ystep: 2
fontsize: 24
:::


Grafen til en rasjonal funksjon $f$ er vist til høyre.

Bestem et mulig uttrykk for $f(x)$.



::::{solution}
---
open:
---
Grafen til $f$ har
* To nullpunkter $x = -1$ og $x = 1$
* Én vertikal asymptote $x = -2$
* En skrå asymptote

Siden grafen til $f$ har én vertikal asymptote, er det enkleste å velge et førstegradspolynom $Q(x) = x + 2$ som nevneren. Siden grafen har en skrå asymptote, kan vi dekomponere funksjonsuttrykket som et lineært ledd for en skrå asymptote og et restledd som gir den vertikale asymptoten:

$$
f(x) = \underbrace{ax + b}_{\text{skrå asymptote}} + \underbrace{\dfrac{c}{x + 2}}_{\text{restledd}}
$$

Her vil restleddet sikre at vi får en vertikal asymptote i $x = -2$. Fra grafen kan vi lese av at stigningstallet til den skrå asymptoten er $a = -1$ og at skjæringspunktet med $y$-aksen er $b = 2$. Dermed har vi at

$$
f(x) = -x + 2 + \dfrac{c}{x + 2}
$$

Nå må vi bare sikre at vi får korrekte nullpunkter. Vi bruker nullpunktet $x = 1$ for å bestemme $c$:

$$
f(1) = 0
$$

$$
-1 + 2 + \dfrac{c}{1 + 2} = 0
$$

$$
1 + \dfrac{c}{3} = 0 \liff c = -3
$$


Dermed har vi at

$$
\boxed{f(x) = -x + 2 + \dfrac{-3}{x + 2}}
$$


Vi må bare kontrollere at $x = -1$ også er et nullpunkt: 

$$
f(-1) = -(-1) + 2 + \dfrac{-3}{-1 + 2} = 1 + 2 - 3 = 0
$$

Altså har vi sikret at uttrykket er et mulig uttrykk for $f(x)$. 



::::


:::::::::::::::

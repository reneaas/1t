# Dev

:::{plot}
width: 70%
function: (x+2)**2 * (x - 1) / ((x + 1) * (x - 2)), g
yticks: off
line: 1, 4, dashed, red
point: (-2, 0)
point: (1, 0)
grid: off
xmin: -7
xmax: 7
ymin: -12
ymax: 16
vline: -1
vline: 2
:::


::::{multi-plot2}
---
rows: 2
cols: 3
ymax: 12
ymin: -12
fontsize: 30
grid: off
---
:::{plot}
width: 100%
function: (x + 2)**2 * (x - 1)
point: (-2, 0)
point: (1, 0)
yticks: off
text: -5, 10, "A", center-center, bbox
:::


:::{plot}
width: 100%
function: (x - 2)**2 * (x + 1)
point: (2, 0)
point: (-1, 0)
yticks: off
text: -5, 10, "B", center-center, bbox
:::


:::{plot}
width: 100%
function: -(x + 2) * (x - 1)**2
point: (-2, 0)
point: (1, 0)
yticks: off
text: -5, 10, "C", center-center, bbox
:::


:::{plot}
width: 100%
function: (x + 2) * (x - 1)
point: (-2, 0)
point: (1, 0)
yticks: off
text: -5, 10, "D", center-center, bbox
:::


:::{plot}
width: 100%
function: (x - 2) * (x + 1)
point: (2, 0)
point: (-1, 0)
yticks: off
text: -5, 10, "E", center-center, bbox
:::

:::{plot}
width: 100%
function: -(x - 2) * (x + 1)
point: (2, 0)
point: (-1, 0)
yticks: off
text: -5, 10, "F", center-center, bbox
:::



::::



:::{plot}
width: 70%
function: -2 * (x + 1) * (x - 1) / ((x + 2) * (x - 3)), f
hline: -2
vline: -2
vline: 3
point: (-1, 0)
point: (1, 0)
ymin: -7
ymax: 7
xmax: 7
xmin: -7
:::




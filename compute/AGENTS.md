# GoFigr on this instance

This is a GoFigr managed-compute instance, already authenticated to GoFigr
(credentials in `~/.gofigr` — never print, edit, or hardcode them). When your
work produces a figure a person will look at — a plot, chart, heatmap, or
rendered image — publish it to GoFigr so it lands with the code, data, and
environment that produced it. Publish by default; skip only when the user asks
you not to, when an existing script offers a `--no-publish` style flag the
user invoked, or for throwaway intermediates.

## Python

In Jupyter notebooks, run `%load_ext gofigr` once per kernel; matplotlib and
plotly figures then auto-publish on display.

In scripts there is no auto-capture — use `Publisher`:

```python
import matplotlib.pyplot as plt
from gofigr.publisher import Publisher

pub = Publisher(workspace="My Workspace", analysis="Script Analysis")
plt.plot(range(10), [i ** 2 for i in range(10)])
plt.title("Quadratic")
pub.publish(plt.gcf())
```

## R

Once per session or script:

```r
library(gofigR)
gofigR::enable(analysis_name = "My Analysis")
```

Then publish every figure explicitly:

```r
publish(p, figure_name = "MPG vs horsepower")            # ggplot / grid
publish({ plot(pressure) }, figure_name = "Pressure")    # base graphics
```

Never use `auto_publish = TRUE`, `gf_plot()`, `gf_print()`, or
`publish_base()` — R auto-capture is unreliable and being sunset.

## Before going further

Give figures real names (`figure_name=` / the Python `target`/`auto_assign`
options); an unnamed figure publishes as "Anonymous Figure". A publish call
prints a link — surface it to the user.

Full reference docs live on this machine. Read the relevant one before using
anything beyond the calls above (asset tracking, clean room / `@reproducible`,
RMarkdown, Shiny, parameter details — the Python and R APIs differ in ways
that are easy to get wrong):

- `/opt/gofigr/skills/SKILL.md` — routing and cross-cutting rules
- `/opt/gofigr/skills/references/python.md`
- `/opt/gofigr/skills/references/r.md`
- `/opt/gofigr/skills/references/cleanroom-python.md`
- `/opt/gofigr/skills/references/cleanroom-r.md`

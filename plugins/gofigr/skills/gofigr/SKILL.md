---
name: gofigr
description: Publish figures and data assets to GoFigr (gofigr.io) from Python or R, including Clean Room reproducible functions. Use when GoFigr, gofigR, or clean room comes up, when versioning a plot, or when building on a figure that came from GoFigr (porting, extending, or turning it into a report or Shiny app).
when_to_use: Also triggers on `%load_ext gofigr`, `@reproducible`, "track this CSV as an asset", "why isn't my figure showing up in GoFigr", "turn this GoFigr figure into a Shiny app", any work that starts from a figure or code read through GoFigr's MCP tools (`get_revision`, `get_code`), and any edit to a file that already imports gofigr or gofigR.
---

# GoFigr

GoFigr versions figures with the code, data, and environment that produced them. Two client libraries: `gofigr` (Python, ≥2.3.5) and `gofigR` (R, ≥2.0.2).

## Route first

| Situation | Read |
|---|---|
| Python — Jupyter, scripts, asset tracking | [references/python.md](references/python.md) |
| R — RMarkdown, scripts, RStudio, Shiny, asset tracking | [references/r.md](references/r.md) |
| Python `@reproducible` / clean room | [references/cleanroom-python.md](references/cleanroom-python.md) |
| R `reproducible()` / clean room | [references/cleanroom-r.md](references/cleanroom-r.md) |

Read only the file(s) you need. Don't guess at API shapes — the two clients differ in ways that are easy to get wrong (R has no `publisher=` argument; Python has no `packages=` character vector).

**Check the Python client version first.** These instructions need `gofigr` 2.3.5 or later. If `pip show gofigr` reports an older version, upgrade with `pip install -U gofigr` (ask first if the environment is shared or pinned).

## Rules that apply everywhere

**GoFigr is a destination, not only a source.** When you read a figure or its code from GoFigr (through the MCP tools or the web app) and write new code from it, that code publishes its figures back. Keep the `publish()` call of code you port; never strip it. Publish a variant of an existing figure as a new revision of that same figure, so it sits next to its source: target the figure's API ID in Python, or use the same `figure_name` in the same analysis in R. The MCP tools `get_revision` and `get_code` return a `build_on` block with these calls filled in.

**Know where you are publishing.** The client's server and workspace come from `~/.gofigr` or `GF_URL` / `GF_WORKSPACE`, which can differ from the server an MCP connection reads from (its `whoami` reports `api_url`). If they differ, or you cannot tell, ask the user before running code that publishes. Do not print `~/.gofigr`: it holds credentials.

**Never hardcode credentials.** Auth comes from `~/.gofigr` (written by the `gfconfig` wizard) or from `GF_API_KEY` / `GF_USERNAME` + `GF_PASSWORD` in the environment. If a user has not configured GoFigr, tell them to run `gfconfig` (Python) or `gofigR::gfconfig()` (R) rather than writing a key into a file.

**R requires an explicit `publish()` call for every figure.** Automatic capture in R is being sunset — it is not reliable. See the R rule below.

**Clean room degrades silently.** Both clients respond to unsupported parameter types, oversized data, or a missing dependency by emitting a *warning* and running the function normally, with no capture. A run that produced no error did not necessarily publish anything. After writing clean room code, tell the user to check for warnings, or verify the revision appeared in the web app.

**Setup is per-session, not per-figure.** In an environment with a persistent kernel — Jupyter, or a workbench that keeps Python and R kernels alive across turns — `%load_ext gofigr` / `gofigR::enable()` runs once. Re-running `enable()` before every figure is wrong and re-reserves session state. But Python auto-capture only sees figures produced *after* the extension loads, so if plots already ran in a live kernel, they need an explicit `publish()` rather than a reload.

**Don't invent figure names.** In both clients an unnamed figure is a problem: R publishes it as `"Anonymous Figure"` with a warning. Pass a real name, or use `auto_assign=TRUE`/`auto_assign=True` to let the server assign it by image content.

## The R rule: explicit publish only

Automatic capture in R works by reassigning `plot()` and `print()` in the global environment. It misses figures, double-publishes others, and interacts badly with knitr and with packages that print via their own methods. It is being sunset.

When writing R code, **do not use**:

- `gofigR::enable(auto_publish = TRUE)` — leave it at the default `FALSE`
- `gf_plot()` / `gf_print()` — the same interception machinery under another name
- `publish_base()` — already deprecated in the package; use `publish()`

**Do** call `publish()` once per figure:

```r
p <- ggplot(mtcars, aes(mpg, hp)) + geom_point()
publish(p, figure_name = "MPG vs horsepower")
```

Base graphics go through `publish()` as an expression block:

```r
publish({
  plot(pressure, main = "Pressure vs temperature")
  text(200, 50, "Note the non-linear relationship")
}, data = pressure, figure_name = "Pressure vs temperature")
```

If you are editing R code that already relies on auto-capture, convert it: drop `auto_publish = TRUE`, then add an explicit `publish()` for each figure the code produces. Say what you changed and why — the user may not know the feature is going away.

Python is different: `auto_publish=True` is the default in Jupyter, works well, and should stay on unless the user wants manual control.

# gpolish

`gpolish` edits a Stata graph after it is drawn. It makes the title bold, removes the y-axis line and tick marks, labels each line at its end, and places notes and point labels where they fit. Use it with the `pypolish` scheme when you want a Stata graph to look like a chart made in Python or R. The package also has `gr2mpl`, which redraws a supported Stata graph in matplotlib when you want an effect that Stata cannot draw, such as a soft halo behind text.

<img width="1000" alt="A Stata line chart before and after gpolish" src="images/before_after.png" />

*Left: Stata's default look. Right: the same graph with `scheme(pypolish)`, a few graph options (line colours, subtitle, note, axis labels) and `gpolish` commands for the title edit, end labels and two callouts. Both are Stata graphs, and both use the series labels set with `label var`. The code is [gallery example 04](gallery/README.md#multi-series-lines).*

## What is in the package

| Piece | What it does | Output |
|---|---|---|
| `scheme(pypolish)` | Sets the defaults: white background, left-aligned titles, light horizontal grid, horizontal axis labels and its own colour palette. | Stata graph |
| `gpolish` | Reads the drawn graph and adds direct labels, callouts, point labels and brackets. A layout step places them clear of markers, lines, bars, shaded areas, range plots, `xline()` and `yline()` reference lines, marker labels drawn by `mlabel()` (their size is estimated from the text), labels added earlier and the edges of the plot. It does not avoid text drawn with `text()`, spike, dropline, rconnected, rscatter or paired-coordinate plots (`pcspike`, `pcarrow` and the like), or the second line of an `rline` plot. Bracket and brace labels are also an exception: `gpolish bracket` and `gpolish brace` set their labels at a fixed position (beside the spine, or beyond the brace tip) and do not check them against the data. | Stata graph |
| `gr2mpl` | Redraws the graph held in memory with matplotlib, including every `gpolish` edit. Handles `graph bar`, box, dot, `graph matrix`, `by()` and combined graphs too. | PNG, PDF, SVG or JPG image |

`gpolish` needs only Stata. `gr2mpl` needs Python with matplotlib 3.6 or later and numpy.

## Install

```stata
net install gpolish, from("https://raw.githubusercontent.com/ericabooth/gpolish-stata-public/main/") replace
help gpolish
```

Requires Stata 16 or later. The install line adds both commands, the scheme and the help files.

For `gr2mpl`, check the Python setup once:

```stata
gr2mpl doctor
```

It reports which interpreter it will use and whether its matplotlib is 3.6 or later, and prints the `pip install` line if matplotlib is missing. With an older matplotlib, `gr2mpl` stops with error 601 and prints the `pip install --upgrade` line. To choose an interpreter, put `global GR2MPL_PYTHON "/path/to/python"` in your `profile.do`.

## Quick start

The `graph set` line sets the font of the Graph window. Stata saves every `graph set` setting, so the new font stays in force in later sessions, and Stata has no form of the command that lasts for one session only. To keep your current font, leave the line out; to see it first, type `graph set window`.

```stata
sysuse uslifeexp, clear
label var le_wfemale "White women"        // short end labels
label var le_wmale   "White men"
label var le_bfemale "Black women"
label var le_bmale   "Black men"
graph set window fontface "Open Sans"      // saved for later sessions; any installed font
line le_wfemale le_wmale le_bfemale le_bmale year, scheme(pypolish) legend(off) ///
    xsize(7) ysize(4.6) title("Life expectancy rose for every group", size(13.5pt))

gpolish                                    // bold title, drop the y-axis line and ticks
gpolish endlabel, values dots              // direct labels, pushed apart where they collide
gpolish callout "1918 influenza" "pandemic", to(1918.6 30.6)   // placed automatically

graph export life.png, width(2400) replace // still a Stata graph
gpolish render, saving(life_mpl.png) replace    // optional matplotlib version
```

In batch mode (`stata -b`) and console Stata there is no Graph window, so `graph set window fontface` is not available. Stata then exports PNG files with the font set by `graph set svg fontface`, and `gpolish` reads that setting instead; to use Open Sans there, run `graph set svg fontface "Open Sans"`. To name the font yourself, for example for PDF export, set `global GPOLISH_FONT "Open Sans"`, which overrides both settings. Like the window font, the svg font is saved for later sessions; a global macro lasts for the current session only.

| Command | Use |
|---|---|
| `gpolish` | Bold title; remove the y-axis line and tick marks. |
| `gpolish endlabel` | Label each line at its end in the line's colour; `values`, `dots`, `wrap()`, `side(left)`, `color()`. Lines on a second y axis are labelled at their own scale. Running it again replaces the earlier labels, also after `graph save` and `graph use`. |
| `gpolish callout` | A note with a curved arrow. If you leave out `at()`, the layout step chooses the position. |
| `gpolish note` | A shaded box for a finding or call-out, with an optional arrow. |
| `gpolish brace` | A curly brace with a label, to mark a confidence interval, a gap or a range. |
| `gpolish arrow` | A straight or curved arrow; with `note` it builds simple flow charts. |
| `gpolish ptlabel` | Label chosen scatter points, each in the least crowded of eight positions; crowded labels move out on a leader line. |
| `gpolish bracket` | A square bracket between two y values, or across two x values, with an optional label. |
| `gpolish legend` | Colour legend text to match its keys. |
| `gpolish clear` | Remove everything the layout commands added, and undo `endlabel`'s margin and legend changes. |
| `gpolish render` | Redraw the finished graph with `gr2mpl`. |
| `gpolish limits` | List what `gpolish` can and cannot draw inside Stata. |
| `gpolish geom` | Report the drawn geometry (size, plot box, data-to-device transform) in `r()`, for programmers. |

Positions in `at()`, `to()` and `from()`, and bracket's `x()`, `y0()`, `y1()`, `y()`, `x0()` and `x1()`, may be expressions, so a note on a date axis can be written `to(td(21sep2001) 966)`. An expression may use the results of the previous command, such as `to(1999 r(max))` after `summarize`; `gpolish` leaves `r()` as it found it, except after `gpolish geom` and `gpolish render`. Positions are read on the first x and y axes. On a graph with a second axis, the options `xaxis(#)` and `yaxis(#)` of `callout`, `note`, `arrow`, `brace`, `bracket` and `ptlabel` say which axis a position belongs to.

Because `gpolish` reads the drawn graph and not your command, it also works on graphs made by other commands that produce twoway graphs, such as `marginsplot`.

## Gallery

Each strip shows one graph in Stata's default look, then with `pypolish` and `gpolish`, then redrawn by `gr2mpl`.

- [Browse the gallery](https://ericabooth.github.io/gpolish-stata-public/gallery/) (page with full-size images and code)
- [Gallery on GitHub](gallery/README.md)

<img width="1000" alt="Added-variable plot: Stata default, gpolish and gr2mpl" src="gallery/sheets/01_avplot.png" />
<img width="1000" alt="Correlation heatmap: Stata default, gpolish and gr2mpl" src="gallery/sheets/02_heatmap.png" />
<img width="1000" alt="coefplot with shaded confidence bands: Stata default, gpolish and gr2mpl" src="gallery/sheets/03_coefplot.png" />
<img width="1000" alt="Labelled scatter: Stata default, gpolish and gr2mpl" src="gallery/sheets/05_scatter.png" />
<img width="1000" alt="marginsplot: Stata default, gpolish and gr2mpl" src="gallery/sheets/06_margins.png" />
<img width="1000" alt="One highlighted series: Stata default, gpolish and gr2mpl" src="gallery/sheets/07_highlight.png" />
<img width="1000" alt="Finding box, brace and callout: Stata default, gpolish and gr2mpl" src="gallery/sheets/08_overlays.png" />
<img width="1000" alt="Flow chart: Stata default, gpolish and gr2mpl" src="gallery/sheets/10_flow.png" />
<img width="1000" alt="Small multiples: Stata default, gpolish and gr2mpl" src="gallery/sheets/17_by.png" />

The gallery covers lines, scatters, `marginsplot`, coefficient and added-variable plots, histograms, bars, box plots, `by()` panels, combined graphs, a flow chart, a heatmap, a scatterplot matrix, a dendrogram, and output from the community commands `coefplot`, `statplot` and `heatplot`.

The gallery images come from [gallery/gallery.do](gallery/gallery.do); [gallery/make_sheets.py](gallery/make_sheets.py) joins them into the three-panel strips.

## Choosing between gpolish and gr2mpl

| | `pypolish` + `gpolish` | `gr2mpl` |
|---|---|---|
| Result | A Stata graph: editable, combinable, exports to any format | An image file: PNG, PDF, SVG or JPG, set by the `saving()` extension |
| Needs | Stata 16+ | Stata 16+, Python, matplotlib 3.6+, numpy |
| Graph families | twoway (title edit on any family) | twoway, bar, box, dot, matrix, `by()`, combine |
| Can draw | What Stata's renderer draws | What `gr2mpl` translates (see [Limits](#limits)) |

Start with the scheme and `gpolish`. Use `gr2mpl` when a chart needs a soft halo behind text or a text box at an angle other than 0, 90 or 270 degrees, or when the graph is not a twoway graph.

## Limits

Stata's graph renderer cannot draw the first three items below; the others are limits of `gpolish` itself. `gpolish` prints a note for a text box at an unsupported angle, for inline colour tags in the graph title, and when `ptlabel` or an automatically placed callout cannot place every label without overlap; it names `gpolish render` where that can help.

- A text box at an angle other than 0, 90 or 270 degrees, whether it comes from `text()` or is a `gpolish` note or callout. The angle is stored in the graph and applied by `gr2mpl`. Stata itself can draw marker labels and axis labels at any angle.
- A soft halo behind text. In Stata, `halo` draws a white box, which can cover a nearby marker. `gr2mpl` draws a thin outline instead.
- Different colours inside one line of text. `gr2mpl` does not draw these either.
- Filled heads on `gpolish` arrows. The arrows are drawn from line segments, so their heads are open in `gr2mpl` too. For a filled head, use `twoway pcarrow` with `barbsize()`.
- Layout commands on graphs that are not twoway graphs. `endlabel`, `callout`, `note`, `arrow`, `brace`, `bracket`, `ptlabel`, `legend`, `geom` and `clear` stop with an error on them. Plain `gpolish` (or `gpolish style`) still makes the title bold, and `gpolish render` (gr2mpl) can redraw bar, box, dot, matrix, `by()` and combined graphs.
- End labels beside a y axis on an `aspectratio()` graph. `endlabel` stops with an error before any edit when the graph has `aspectratio()` and a y axis is drawn on the labelled side (`yaxis(2)`, `yscale(alt)`, or `side(left)` with the usual left axis). It cannot make room for the labels there without changing the axis scale.

`gr2mpl` does not draw contour plots or pie charts. It skips a layer on a second x axis or a third y axis, reference lines and `text()` on those axes, and a `by()`, matrix, or combined graph inside `graph combine`. Each skipped item is named in a note, and skipped layers are also listed in `r(unsupported)`. With two y axes, `gr2mpl` draws each axis on the side Stata used, and `yscale(alt)` puts the y axis on the right. It does not follow `xscale(alt)`: the x axis stays at the bottom. When Stata draws both y axes on one side, as it does with a third y axis, `gr2mpl` draws the second on the other side. It follows `aspectratio()` in a single graph but not in `by()` panels or `graph combine` members, and it does not draw minor ticks without labels (`xmtick()`, `ymtick()`).

Other cautions:

- Both commands rely on undocumented parts of Stata's graph objects and on `gr_edit`. A future Stata release could change them. [docs/OBJECT_MODEL.md](docs/OBJECT_MODEL.md) records what is used.
- Label spacing depends on the font. `gpolish` has width tables for 16 common fonts and uses Arial's widths, with a note, for any other. It reads the font from `graph set window fontface`, or from `graph set svg fontface` in batch mode; `global GPOLISH_FONT` names it directly (see the [quick start](#quick-start)).
- A graph edited and saved by `gpolish` 0.6.1 or earlier has no record of its end labels. On such a graph, `gpolish endlabel` and `gpolish clear` find those labels in the edit log that Stata saves with every graph: `endlabel` hides them and gives back their margin before it adds new labels, and `clear` gives back the margin and shows the legend again only if that run switched it off (a run with `keeplegend`, or a graph drawn with `legend(off)`, keeps the legend as it was). Changes made to those labels in the Graph Editor are not followed; if the result looks wrong, redraw the graph.

## Tests

Run from the repository root.

| Script | What it checks |
|---|---|
| `tests/gpolish_battery.do` | Assertions on counts, positions, repel spacing, colours, log axes, refusals. |
| `tests/gr2mpl_tests.do` | 165 graphs across plot families, each exported by Stata and by `gr2mpl`, and 299 checks on the record of what `gr2mpl` drew. |
| `gallery/gallery.do` | The gallery examples. |
| `tests/reference/` | Two hand-written matplotlib charts used as targets during development. |

Tested on StataNow 19.5 on macOS. Older releases and Windows are untested.

## Repository layout

| Path | Contents |
|---|---|
| `src/` | The installed files: both commands, help files, the renderer script, the scheme. |
| `build/` | `gpolish.ado` is generated from `gpolish_template.ado` and the font-width tables by `make_ado.py`. Edit the template, not `src/gpolish.ado`. |
| `gallery/` | Gallery script, images, page. |
| `benchmark/` | Label-placement benchmark: scripts, results and its own README. |
| `docs/` | Technical notes on Stata's graph object model, and the placement search in pseudocode. |
| `tests/` | Test scripts and reference charts. |

## Placement benchmark

The [benchmark](benchmark/README.md) scores `gpolish ptlabel` against Stata's own `mlabel()`, `labrepel`, adjustText (Python) and ggrepel (R) on four real-data scenarios and three synthetic designs (20 test seeds each), with every label measured by the same rule. A label is clean when it overlaps no other label, touches no marker, crosses no fit line and stays inside the plot. Other columns show ggrepel given every data point and the marker size ("informed ggrepel"), and the current `gpolish` code with the hand-set settings of release 0.6.0.

When a subset of points is labelled (12 of 63 countries, 19 of 74 cars, or 20 of 60 synthetic points), 0.84 to 1.00 of `gpolish`'s labels are clean, against 0.16 to 0.40 for ggrepel at its defaults and 0.63 to 0.86 for informed ggrepel. When every point is labelled, `gpolish` has the highest clean share of the five methods at their defaults with every country labelled (0.75, against 0.57 for ggrepel and 0.67 for informed ggrepel) and in both all-labelled synthetic designs (0.99 and 0.92, against 0.59 and 0.60 for ggrepel and 0.96 and 0.86 for informed ggrepel).

With every car labelled it is ahead of ggrepel at its defaults and close to informed ggrepel at ggrepel's default limit of 10,000 iterations: 0.59 of its labels are clean, against 0.51 and 0.58, and 0.35 are clean and within 3 ems of their point, against 0.31 and 0.34. With a tenfold iteration limit, which ggrepel still reached on most graphs, both ggrepel columns pass it with every car labelled (clean shares 0.64 and 0.74), though not with every country labelled (0.62 and 0.70 against 0.75); adjustText with its limit raised from 100 to 1,000 iterations reaches 0.46 with every car labelled and 0.41 with every country.

The benchmark's metric counts fit-line crossings, and only `gpolish` avoids the line by default: given the line as an obstacle, informed ggrepel places one more of the 19 car labels cleanly (0.89 against 0.84), inside the range row order alone gives `gpolish` (0.74 to 0.89). With release 0.6.0's settings, the all-labelled synthetic clean shares are 0.96 and 0.83, close to informed ggrepel's, so the tuning accounts for most of `gpolish`'s lead over informed ggrepel there. With every country labelled, the 0.6.0 settings lead instead: 0.83 of labels are clean, against 0.75 with the tuned settings. With 19 of 74 cars labelled they also place one more of the 19 car labels cleanly (0.89 against 0.84), inside the range row order alone gives `gpolish` (0.74 to 0.89).

Those comparisons hold ggrepel and adjustText at their defaults, while `gpolish`'s settings were tuned. In a later run, informed ggrepel and adjustText were tuned on the same tuning graphs with the same objective. `gpolish` still leads on every labelled subset (clean shares 1.00, 0.84 and 0.96 for 12 countries, 19 cars and 20 of 60 synthetic points, against 0.75, 0.74 and 0.89 for tuned informed ggrepel). In the all-labelled synthetic designs the two are close (0.99 and 0.92, against 0.98 and 0.89). Over the 20 test seeds the mean paired difference in clean share is 0.008 with 30 of 30 (95 percent interval −0.008 to 0.025; `gpolish` higher on 9 seeds, equal on 6, lower on 5), 0.070 with 20 of 60 (0.033 to 0.107) and 0.032 with 60 of 60 (0.002 to 0.062); in clean and near share it is 0.014 with 60 of 60 (−0.019 to 0.048). So the two are level within seed noise with 30 of 30, and `gpolish` is slightly ahead with 60 of 60 on clean share but not on clean and near.

With every car labelled, tuned informed ggrepel scores higher: 0.68 against 0.59 in the original row order, and medians of 0.69 against 0.54 over 10 row orders. With every country labelled the two are about level: 0.76 against 0.75 in the original row order, a gap of one label of 63 (48 against 47), while over 10 row orders the medians are 0.74 for tuned informed ggrepel and 0.79 for `gpolish`.

Four held-out graphs show the 50 US states, from Stata example datasets. With every state labelled, tuned informed ggrepel scores higher than `gpolish` on `census` (0.78 against 0.68 in the original row order; medians over 10 row orders 0.74 against 0.68) and on `states` (0.88 against 0.56; medians 0.82 against 0.67). On `hsng`, `gpolish` scores higher in the original row order (0.74 against 0.66) but lower in the median (0.66 against 0.71). With 13 of 50 states labelled, `gpolish` scores higher (1.00 against 0.62).

The search budgets were not equal: 256 settings for ggrepel, against 566 for `gpolish`, and all five of adjustText's chosen values are at an edge of its 512-setting grid (four if a tie for first place is counted), so a wider grid might score higher. The [benchmark](benchmark/README.md#tuning-ggrepel-and-adjusttext) gives the full tables, and [docs/PLACEMENT.md](docs/PLACEMENT.md) describes `ptlabel`'s placement search in pseudocode.

By other measures `gpolish` does worse than ggrepel. Its labels are farther from their points in all seven scenarios (mean 0.7 to 2.4 ems, against 0.3 to 2.3), and in four of the seven a larger share of its labels are nearer another point than their own (with every country labelled, 0.52 against 0.41). Leader lines cross other labels for every method that draws them: with every car labelled, 39 of `gpolish`'s 56 leaders cross another label's box, against 31 of ggrepel's 41 and 40 of adjustText's 56. Much of ggrepel's and adjustText's deficit comes from labels on their own markers: when a label's own marker is not counted, ggrepel's clean share with 30 synthetic points rises from 0.59 to 0.97 and adjustText's from 0.60 to 0.89, against 0.99 for `gpolish`.

Label boxes were checked against the drawn text at 600 dpi for a sample of isolated labels (about 845 across 10 scenarios; see the measurement audit in [benchmark/README.md](benchmark/README.md#measurement-audit)). Earlier runs measured text at 72 dpi, which made every method's boxes 1 to 2 points too wide and 0.4 points too tall. With the corrected boxes no clean share fell, and adjustText's rose most (by 0.03 to 0.19). [benchmark/README.md](benchmark/README.md) gives every result, including the measurement audit and the row-order, scaling, font-size and marker-distance tests.

Each real-data cell is one graph, in the original row order. With every car labelled, the original order's clean share (0.59) equals the highest of 10 separate random row orders (median 0.54).

`gpolish`'s search measures each label with a box unlike the drawn text the benchmark scores. Its core is 0.4 font sizes tall, shorter than the text, and it is padded by 3 points on every side, so the padded box is about 9.4 points tall at 8.6-point type, taller than the 8.65-point text box. The search ranks positions by an overlap cost and does not require the padded box to be clear. A check made after the results were seen rescored its labels with both boxes: with the core box the clean shares rose or stayed at 1.00, and with the padded box they fell or stayed at 1.00. The largest fall was 0.27 (0.59 to 0.32 with every car labelled). No setting was changed ([benchmark/results/box_sensitivity.md](benchmark/results/box_sensitivity.md)).

`gpolish`'s placement settings were chosen on separate tuning seeds, not on the scenarios reported. The test data still influenced them: the 0.6.0 starting point was set by hand while looking at test seeds 1 to 6 and three of the real-data scenarios, the tuning objective was revised once after viewing test images, and the leader-line search was added after the first benchmark run. [benchmark/README.md](benchmark/README.md#tuning) describes the process.

<img width="1000" alt="Benchmark: share of clean labels, share of clean labels near their point, and seconds per graph, by method and scenario" src="benchmark/results/benchmark.png" />

## Works with other graph commands

`gpolish` and `gr2mpl` read the finished graph, so they work with commands that build on Stata's own graph families. Checked in the gallery or the tests: `marginsplot`, `avplot`, `rvfplot`, `lvr2plot`, `cluster dendrogram`, `histogram`, `coefplot`, `heatplot` and `statplot`. For `statplot` and other commands based on `graph bar`, the scheme and the title edit apply inside Stata, and `gr2mpl` restyles the whole graph.

## Author and license

Eric A. Booth, Sr Researcher, Texas 2036 (eric.a.booth@gmail.com).

Issues and suggestions: [github.com/ericabooth/gpolish-stata-public/issues](https://github.com/ericabooth/gpolish-stata-public/issues)

MIT. See [LICENSE](LICENSE). Copyright (c) 2026 Eric A. Booth.

## Acknowledgments

Asjad Naqvi ([@asjadnaqvi](https://github.com/asjadnaqvi)) and his open-source Stata graphics packages (`schemepack`, `graphfunctions` and others) informed the approach to labels and schemes.

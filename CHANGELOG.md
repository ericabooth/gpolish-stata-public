# Changelog

## 0.7.1 (2026-12-26)

This release contains gpolish 0.7.1 and gr2mpl 0.6.1.

- `gpolish endlabel` and `gr2mpl` accept variable labels that contain a backtick.
- `gr2mpl, specdir()` stops with error 602 when the folder holds a file, such as
  `notes.txt`, that has one of its file names and that it did not write.

## 0.7.0 (2026-12-23)

This release contains gpolish 0.7.0 and gr2mpl 0.6.0, and the placement settings
listed under 0.6.1.

### gpolish

- `endlabel` takes each label from the legend text when that differs from the
  variable label (for example "Fitted values" for `lfit`). `labels()` overrides
  it, and its entries may contain quotes, apostrophes, and `$`.
- `endlabel` stores its settings in the graph. A second `endlabel` replaces the
  first set of labels, and `gpolish clear` restores the margin and the legend, also
  after `graph save` and `graph use`.
- `endlabel` labels lines on a second y axis, makes room when an axis is on the
  labelled side, and keeps the labels within the plot height. `values` prints
  every value in one column, and a legend kept beside the plot moves out past the
  labels.
- `ptlabel` labels the points that the graph draws; `undrawn` includes the others.
  It finds `x()` and `y()` from the graph when one pair of variables is plotted,
  accepts numeric label variables, and replaces its labels when you run it again.
  `maxlabels(#)` (default 1000) sets the largest number of labels.
- Automatic placement also avoids bars, areas, range plots, reference lines, and
  marker labels.
- `callout`, `note`, `arrow`, `brace`, `bracket`, and `ptlabel` take `xaxis(#)` and
  `yaxis(#)`. Positions may be expressions, including `r()` results and dates such
  as `tm(2020m8)`. A position off the plot, or at or below zero on a log axis, is
  reported by the name of its option.
- `bracket` takes a label, `gap()`, `size()`, and `color()`, and draws horizontal
  brackets with `y()`, `x0()`, `x1()`, and `below`.
- `legend` colours each label to match its key under `legend(order())`, and `plots()`
  names plot numbers.
- `callout` and `note`: `align()` takes `left`, `right`, `center`, and shorter forms.
- In batch mode the font is read from `graph set svg fontface`. The global
  `GPOLISH_FONT` sets it, and Chinese, Japanese, and Korean text is measured.
- `gpolish` leaves your `r()` results as they were, except after `geom` and
  `render`.
- Label positions and legend colours can differ from 0.6.1 on graphs with second
  axes, reordered legends, bars, or areas.

### gr2mpl 0.6.0

- Second y axes, `yscale(alt)`, and reference lines and text on the second axis are
  drawn. A second x axis or a third y axis is named in a note and in
  `r(unsupported)`.
- `by()` panels of `graph bar`, `hbar`, `box`, and `dot` share Stata's scale, and
  `by(, yrescale)` gives each panel its own.
- Legends follow `legend(order())` and `colfirst`, keep text-only entries and
  `subtitle()`, and wrap onto more rows.
- Text sizes and panel sizes follow the sizes Stata stored, and `graph combine`
  members show their subtitle, note, and caption.
- Newly drawn: horizontal `spike`, `dropline`, `dot`, `area`, `rline`, and
  `rconnected`; `connect(stairstep)` and `connect(stepstair)`; `cmissing(y)`;
  `mlabformat()`, `mlabvposition()`, and `mlabangle()`; `xlabel(, angle())`; minor
  tick labels; hollow markers and `none` colours; `aspectratio()` in a single
  graph; graphs made with `nodraw`; graphs without data, as empty axes.
- SMCL superscripts, subscripts, symbols, and the bold toggles are drawn.
- Colours set by options on the graph command are kept.
- `saving(filename, replace)` works as in Stata's `graph`, and `saving()` may name a
  folder.
- Needs matplotlib 3.6 or later. The global `GR2MPL_SEARCH` sets the interpreters
  tried, and `gr2mpl doctor` returns `r(mplversion)` and `r(mplok)`.
- `keepspec` also keeps `render_info.txt`, a record of what was drawn.

### Benchmark and documentation

- The benchmark compares `gpolish` with ggrepel, adjustText, `labrepel`, and
  `mlabel()` on real and synthetic graphs, with tuned settings, 10 row orders, and
  held-out data. `benchmark/README.md` has the results and their limits.
- `docs/PLACEMENT.md` gives the placement search in pseudocode.
- Every gallery code block runs in a fresh Stata session, and `gallery/fidelity.md`
  compares text positions in the `gr2mpl` images with Stata's export.

## 0.6.1 (2026-11-17)

Released as part of 0.7.0.

- `ptlabel`'s placement settings were chosen on tuning scenarios kept apart from the
  test scenarios (`benchmark/README.md`, Tuning).
- `gpolish geom` returns `r(name)`.

## 0.6.0 (2026-11-17)

- `ptlabel` moves a label out on a thin leader line when all eight spots next to its
  point are taken. New options `noleader`, `lcolor()`, and `lwidth()`.
- `ptlabel` sizes label boxes to the font's full line height.

## 0.5.1 (2026-11-17)

- New `benchmark/` folder with a comparison of point-label placement by `gpolish`,
  Stata's `mlabel()`, `labrepel`, adjustText (Python), and ggrepel (R).

## 0.5.0 (2026-11-17)

- `gpolish clear` removes added objects and restores `endlabel`'s margin and legend.
- `endlabel` options `side(left)`, `color()`, and `keeplegend`; `endlabel` turns the
  legend off by default, and `wrap(#)` counts characters.
- `at()`, `to()`, and `from()` accept expressions, such as `td(21sep2001)`.
- `$` and backticks in label, note, and point-label text are kept as typed.
- `gr2mpl, saving()` accepts `.pdf`, `.svg`, and `.jpg` as well as `.png`, and needs
  `replace` for an existing file.

## 0.4.0 (2026-11-14)

- `gpolish note` (shaded box), `gpolish brace` (curly brace with a label), and
  `gpolish arrow`.
- Plain `gpolish` makes the title bold on every graph family.
- `gr2mpl` draws `graph matrix`, `heatplot`, dendrograms, boxed text with `roundbox`,
  `blabel()`, second-level `over()` labels, and diagrams without axes.
- Scheme `pypolish`: colours for bars, boxes, and histograms, and plain `by()` panel
  labels and scatterplot-matrix cells.
- The gallery has 22 examples, including a flow chart, a heatmap, and a `coefplot`
  with shaded confidence bands.

## 0.3.0 (2026-11-14)

First public version.

- `gpolish`: `style`, `endlabel`, `callout`, `ptlabel`, `bracket`, `legend`, `render`,
  and `limits`. Automatic placement for callouts and point labels, width tables for
  16 fonts, log axes, label wrapping, and notes that point to `gpolish render` when a
  request meets a limit of Stata's graph renderer.
- `gr2mpl`: `twoway`, `graph bar`, `hbar`, `box`, `hbox`, and `dot`, `by()`, and
  `graph combine`; `gr2mpl doctor` finds Python; `gpolish` edits are kept in the
  matplotlib version.
- Scheme `pypolish`.

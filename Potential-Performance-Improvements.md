# Overview
The paneled-outlier-explorer renders multiple plots of results over time in a grid.  Each plot is entirely self-contained with its own container, x- and y-axes, plotting area, marks, and filtered data array.  Consequently a large data file requires significant computation and rendering time which inhibits the usefulness of the tool.

## Ideas
Below is a list of potential performance improvements to help mitigate the limitations of the browser, ordered roughly from simplest to most difficult:

### Reasonable
* Limit input data to only those variables required: measure, ID, visit, visit order, visit day, and results, and optionally measure units and limits of normal.
  * Drop extraneous variables before drawing charts.
  * Warn user of rendering limitations due to large data files.
* Replace plot brushing with line click event listeners.
* [Hide _normal_ participants](https://github.com/RhoInc/paneled-outlier-explorer/issues/45).
  * Opaque-ify normal range.
  * Only works with normal ranges.
  * Add checkbox to display all participants.
  * Consider data-driven outliers (extrapolate normal range).

### In between
* Render plots, marks, and highlights synchronously (or asynchronously, I'm a little confused with the terminology), e.g. one chart/line/highlight begins rendering only after the previous chart/line/highlight finishes.
  * as in the [progressive rendering](http://bl.ocks.org/syntagmatic/raw/3341641/) of [parallel coordinates plots](https://syntagmatic.github.io/parallel-coordinates/) with [Smart Animating](https://www.paulirish.com/2011/requestanimationframe-for-smart-animating/)
* Limit the number of plots visible initially.
* Try out one-dimensional brushing.
* Improve brush-line intersection algorithm.

### Extra
* Refactor data flow in both paneled-outlier-explorer and webcharts by eliminating unnecessary data variables and transformations.
* Evaluate performance differences between SVG and Canvas.
* Rather than tabular files of rows and columns, require nested JSON files with, for example, a measure level, an ID level, and an array consisting of visit and result data.  This structure avoids the repeated text that balloons file size.
* Draw data summary (box plots or some sort) rather than individual points for _normal_ results.
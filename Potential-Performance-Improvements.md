# Potential Performance Improvements
The paneled-outlier-explorer renders multiple plots of results over time in a grid.  Each plot is entirely self-contained with its own container, x- and y-axes, plotting area, marks, and filtered data array.  Consequently a large data file requires significant computation and rendering time which inhibits the usefulness of the tool.

Below is a list of potential performance improvements to help mitigate the limitations of the browser:

* Reduce the number of plots visible at any time.
* Render plots, marks, and highlights synchronously (or asynchronously, I'm a little confused with the terminology).
  * Render plots synchronously so that one chart begins rendering after the previous chart finishes.
  * Render lines synchronously.
  * Highlight lines synchronously within plots and across plots.
* Reduce the size of the input data.
  * Limit input data to only those variables required: measure, ID, visit, visit day, and results, and optionally measure units and limits of normal.
  * Transform the data from tabular files of rows and columns into nested JSON data files with, for example, a measure level, an ID level, and an array consisting of visit and result data.
  * Refactor webcharts data flow to eliminate unnecessary data variables and transformations.
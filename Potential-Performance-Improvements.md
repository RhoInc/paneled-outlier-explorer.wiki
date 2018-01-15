# Potential Performance Improvements
The paneled-outlier-explorer renders multiple plots of results over time in a grid.  Each plot is entirely self-contained with its own container, x- and y-axes, plotting area, marks, and filtered data array.  Consequently a large data file requires significant computation and rendering time which inhibits the usefulness of the tool.

Below is a list of potential performance improvements to help mitigate the limitations of the browser:

* Reduce the size of the data.
  * Transform the data from tabular files of rows and columns into nested JSON data files with, for example, a hierarchy of:
    * measure
    * ID
    * visit
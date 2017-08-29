# Data Guidelines

The Paneled Outlier Explorer is initialized with JSON data files that match the format created by [d3.csv()](https://github.com/d3/d3-3.x-api-reference/blob/master/CSV.md).
The chart expects an [ADaM-esque](https://www.cdisc.org/system/files/members/standard/foundational/adam/analysis_data_model_v2.1.pdf) data structure by default but can be customized to work with any dataset that contains one row per participant per time point per measure and includes the required columns specified below.

# Default Chart

The following columns are expected in a data file used to create an instance of the paneled outlier explorer. A sample chart using this configuration is found [here](https://rhoinc.github.io/viz-library/examples/0019-paneled-outlier-explorer/example.html).

## Data Specification

| Settings Variable      | Description               | Default | Required? |
|:-----------------------|:--------------------------|:--------|:----------|
| measure_col            | Name of Measure or Test   | TEST    | Y         |
| time_cols[0].value_col | Study Day of Visit        | DY      | Y         |
| time_cols[1].value_col | Visit Number              | VISITN  | Y         |
| time_cols[2].value_col | Visit Name                | VISIT   | Y         |
| value_col              | Result or Finding         | STRESN  | Y         |
| id_col                 | Unique Subject Identifier | USUBJID | Y         |
| unit_col               | Units                     | STRESU  | Y         |
| lln_low                | Lower Limit of Normal     | STRNLO  |           |
| uln_high               | Upper Limit of Normal     | STRNHI  |           |

## Settings
No customization is needed to initialize a chart when the `data` object contains all default variables above.
Just pass an empty object (`{}`) for `settings` and initialize the chart like so: `paneledOutlierExplorer('body', {}).init(data)`.

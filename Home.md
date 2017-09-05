# Overview

The Paneled Outlier Explorer is a javascript library that provides paneled line charts of data points over time with point and line brushing. The Paneled Outlier Explorer includes interactive features such as real-time brushing and requires minimal user configuration.
 [Click here for a live demo](https://rhoinc.github.io/viz-library/examples/0019-paneled-outlier-explorer/example.html). When the page loads, the user sees multiple paneled charts providing a lab data summary for each measure over time:

![Paneled Outlier Explorer](https://user-images.githubusercontent.com/5428548/29187466-de7f4202-7ddd-11e7-8c32-8116427533b7.png)

For more information on what you can do with the chart as a user, check out our [technical documentation](https://github.com/RhoInc/paneled-outlier-explorer/wiki/Technical-Documentation).

## Background

The paneled outlier explorer is closely related to the (non-paneled) [safety outlier explorer](https://github.com/RhoInc/safety-outlier-explorer) library, and can be used to monitor key safety signals in clinical trials in conjunction with other charts in the [safety explorer suite](https://github.com/RhoInc/safety-explorer-suite).

## Typical Usage
Generally speaking, minimal configuration is needed to create a Paneled Outlier Explorer. Just [load a json data set](https://github.com/RhoInc/paneled-outlier-explorer/wiki/Data-Guidelines) and the tool will automatically create a user interface (measures, etc.) based on the data set loaded. Initialize the chart like so: 

```javascript
paneledOutlierExplorer('body', {}).init(data)
```

See the [API](https://github.com/RhoInc/paneled-outlier-explorer/wiki/API) and [configuration](https://github.com/RhoInc/paneled-outlier-explorer/wiki/Configuration) pages for more details about custom configurations. 

## Example
- [Paneled Outlier Explorer](https://rhoinc.github.io/viz-library/examples/0019-paneled-outlier-explorer/example.html)
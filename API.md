# paneledOutlierExplorer(element, settings)

a factory to create a custom [Webcharts chart](https://github.com/RhoInc/Webcharts/wiki/Chart) object

**returns:** [`chart`](https://github.com/RhoInc/Webcharts/wiki/Chart)

| Param | Type | Description |
| --- | --- | --- |
| element | `string` | CSS selector identifying the element in which to create the chart |
| settings| `object` | settings object specifying chart appearance and behavior; options defined here overwrite defaults; see [Configuration](Configuration) |

# Events

## participantsSelected

The custom `participantsSelected` event is dispatched to the overall chart wrapper (`chart.wrap`) whenever participants are selected (or cleared) by brushing the chart. The event has a custom `data` property holding an array with the selected IDs when a new participant is selected (`["123-456-7"]`) or an empty array when participant details are cleared. 

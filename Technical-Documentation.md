# User Requirements

* View multiple subject measures for an individual over time
* View normal ranges for a measure
* View all measures
* Hide all measures
* View an individual measure
* Hide an individual measure 
* View a large version of a chart
* View normal ranges for a measure
* Click and drag on an area to view multiple data points
* View a listing of the underlying data
	
# Functional Specifications
## X-Axis Filter
The controls contain a filter that lets users choose the display of the x-axis. Users can view the x-axis data by study day, visit number , or visit. The x-axis displays the point in time in which the data is collected and manipulating it changes the scale at which the data is plotted. Study day, visit, or visit number can be chosen for the given data, but the chart default is to show the x-axis by study day
	
## Filter by Measure
This menu is used to filter the lab variable that is displayed in the chart. The default measure is set to display all variables in the data set, but users can uncheck the box to remove all measures and their associated charts from view. Users can also use the check boxes to select or unselect any individual pre-defined measure in this filter.  Checking a measure's box will display a chart associated with that measure. Unchecking a measure's box will remove its associated chart from view.

## Chart Title
A title will appear at the top of each chart for all measures in view. The title contains the name of the measure, it's short name (if applicable), and the units it is measured in.

## Resize Chart Buttons
To the right of the chart's title is the "+" button, which allows users to enlarge the chart when it is selected. Charts are automatically rendered in a smaller uniform size, but users may opt to make them larger to see the chart in more detail. Once a chart has been enlarged, users can select the "-" button to return the chart to it original size.
	
## Hide Button
When users hover over a chart, an "x" button appears, but the option will disappear once users move the mouse off of a chart. Clicking the button will hide  the chart from view and unselect its box from the controls menu. Users much reselect it in the controls menu to view it again.

## Normal Ranges
This feature highlights the normal ranges for a measure by displaying a green rectangle behind the data. This rectangle represents the normal range for each measure and data that falls within the upper and lower limits of the range contains records of participants who are associated with results that are considered normal.

## Brushing to Highlight Data	

Clicking an area and dragging the mouse to encompass a data point will highlight the selected point using an orange line. The selected data point will be highlighted in all of the measure charts in view. When a user clicks outside of the selected data point, the orange line disappears along with the detailed listing.


## Data Listing
The data listing tab takes the user to another screen to view the underlying data records in the paneled outlier explorer. 
	
## Pagination
On the bottom of the page in the data listing, there is pagination and links to other pages of records. Each page defaults to show 25 records, so the pagination allows users to explore more data records than what is presented on the default page.
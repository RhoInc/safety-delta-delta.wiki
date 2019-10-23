# Functional Specs

## Baseline and Comparison Visit(s) Controls
These multi-select controls are used to select the visits that are displayed in the chart. The default visits are set to the first/last visit in the data set, but the default value can be adjusted to any visit upon the project team's request. Users can interactively select any single visit, or shift-click to select multiple visits.  Selecting a visit will update the delta-delta chart accordingly. When multiple visits are selected, all participant measures from those visits are averaged. 
	
## X and Y Measure Controls
These controls are used to select the measures that are displayed in the chart. The default measures are set to the first and second measure found in the data set, but the default value can be adjusted to any measure upon the project team's request. Users can interactively select any measure, which updates the delta-delta chart accordingly. 

## Filter by Pre-selected Characteristics
The chart can be configured to have any number of data filters. Each specified filter has a drop-down menu that is used to filter the visit data that is displayed in the chart.

## Total Participants Shown
Displayed under the controls, this statement provides the total number of participants in the data set in integers as well as the percentage of participants shown to one decimal place. When filters are used, the data shown in the histogram is manipulated and the number of participant records shown at the top of the page may increase or decrease, depending on the variable selected. 
	
## Hover
By moving a mouse cursor over a point in the chart, users can display exact x- and y-values for the chosen point along with the ID for the selected participant.  
		
## Linked Table
Clicking on a point in the chart will open a table beside the chart that contains a detailed listing of all participant lab data. Each row of the table has summary data for a single measure for the selected participant, and includes, the measure name, a sparkline showing the measure's value over time, and an annotated numeric value summarizing the change in the measure between the selected time points. This linked table contains a standard set of default columns that appear consistently across all filters. When a point is clicked it is highlighted and the table header shows the participant ID and any other specified participant details. 

## Regression Tests

Controls
- Confirm that if the Measure filter is changed, the distribution of observations change
- Confirm that different measures reflect different precisions, appropriate to their values
- View x of x participants note at the top of the page: check that it updates when filters are applied
- Confirm the ability to apply normal ranges by checking the Normal Range box: a range rectangle should appear for each participant
- Confirm that applying normal ranges does not change the axes in the chart.
- Confirm that when normal ranges are applied, there is a tooltip displayed beside "Normal Range".
- Confirm that typing in a number into either the lower limit or upper limit control updates the x-axis domain accordingly and the chart is redrawn to match the new limits.
- Confirm that the lower limit cannot be equal to or greater than the upper limit and the upper limit cannot be equal to or less than the lower limit. Entering this condition should cause the limits to flip automatically and always have the larger limit as the Upper Limit.
- Confirm that the Reset Limits button resets the x-axis to the minimum and maximum values in the data.
- Confirm that the y-axis changes when the x-axis controls are modified
- Confirm that other controls (filtering, changing measures, etc.) work logically when using a custom x-axis. Example of an added filter: {"filters":[{"value_col":"SITE","label":"Site"}]}
- Confirm that with a filter added, such as SITE, the x-axis does not change when changing the Site filter but leaving the same Measure selected. The x-axis domain should only change when the measure changes.
- Confirm that if a filter is added for a variable that is not in the data, then a browser console warning is thrown. Add a made up filter such as {"filters":[{"value_col":"SOTE","label":"Sote"}]} and render the chart. Open the browser's developer tools to the Console view and look for the "The [ Sote ] filter has been removed because the variable does not exist." message.
- Confirm that missing or non-numeric values in the dataset are handled and removed, and that the number of missing and non-numeric records appears opposite the number of participants annotation, beneath the controls. View the same Console in the developer tools and look for the "xxxx missing or non-numeric results have been removed." warning message. Download the dataset, remove some numeric values, save the datset, and then upload the new version, and render the chart. The number of missing or non-numeric values shown in the warning message should increment accordingly.
- Confirm that a warning is thrown to the console when the user specifies an invalid starting measure, and that the chart then defaults to the first measure in the data, when sorted alphabetically. (To check: set Initial Medical Sign to an invalid value, render the chart, and view the console).
- Confirm that if you set Initial Medical Sign to an existent value (like IgE) and render, then the chart defaults to the specified measure, but with units attached.
- Confirm that if you set Unit to a non-existent value, then the chart will render, but the units no longer appear beside the Measure names in the filter, or along the x-axis.
- Confirm that specifying a non-existent value for a required field (such as Measure/Medical Sign or Result) and rendering the charts results in a "variable does not exist error" printed to both the console and the container element, and the chart is then destroyed.
- Verify a control labeled Quantity appears in the Bins group of controls.
- Confirm changing the Quantity sets the Algorithm control to Custom and sets the Width input to the range of the data divided by the number of bins
- Confirm that changing the input to a value less than 1 is not valid and get's rounded to 1 when you tab out
- Confirm that when you enter a non-integer and tab out, the input rounds to the nearest integer
- Verify a new control labeled Algorithm appears in the Bins group of controls with these options: Square-root choice, Sturges formula, Rice Rule, Scotts normal reference rule, Freedman-Diaconis choice, Shimazaki and Shinomotos choice, Custom
- Confirm that if you select an algorithm other than "Custom", the following occurs: The algorithm returns the number of bins and the width of each bin, the Quantity and Width inputs update accordingly, the info icon updates with a link to an description of the algorithm
- Confirm the number of bins in the Quantity input matches the number of bars in the chart
- Confirm the width of each bin in the Width input matches the width of the bars in the chart
- Verify that a control labeled X-axis Ticks appears with two radio buttons: linear and bin boundaries
- Confirm that when set to linear, the x-axis ticks should be spaced evenly along the x-axis but not necessarily at the boundaries between the bars/bins
- Confirm that when set to bin boundaries, the x-axis ticks should appear at the boundaries between each bar/bin

Chart

- Confirm a description of the range and # of records appears below the chart when the user mouses over a bar
- Confirm that you can view a detailed listing of measure records by clicking on a bar in the chart: the number of records for the measure and selected range should appear underneath the chart
- Confirm that the bars are not cut off on either end of the chart
- Confirm that a value representing the lower and upper limit of each bar should appear to the left and right at the bottom of each bar on the x-axis when the bin boundaries radio button is selected.
- Confirm that when using a filter, the number of bins/columns displayed updates depending on the number of records displayed. (To check this: 1. Add a filter for VISIT. 2. Render the chart. 3. Flip through the VISIT dropdown and view the columns in the chart).
- Confirm that when data is filtered by something other than Measure, the Zoom button can be used to set the x-domain to the range of the filtered data.
- Confirm that hovering/clicking anywhere in the chart highlights the bar underneath the mouse vertically, regardless of whether the mouse is over the bar itself.
- Confirm that the custom mark for x domain when drawing the bars with the range of 0 is fixed via the Zoom button. (to test: 1. Add a USUBJID filter. 2. Select 01-021 in the filter dropdown. 3. Hit the zoom button - the bar should be centered on the underlying value (~47) and have a "normal" width, e.g. not too thin, not too thick, but just right.)
- Confirm that when 2 empty bins are next to each, tick labels still appear (Settings you can try to test: Alkaline phosphatase, X-Axis limits 1.62/2.87 Bins: 14/.09, can use linear or bin boundaries)
- Confirm that setting the x-axis limits wider than the defaults still has the bin boundaries extend to the edge of the charting canvas rather than to the edge of the histogram
- Confirm that the linear radio button is checked on default and that the x-axis displays evenly spaced ticks, both in distance and in range
- Confirm that the footnote that appears when hovering over a bar or after clicking a bar should detail the number of records as well as the range of values that bar encompasses (Ex: Click a bar: Table displays 34 records with Alkaline phosphatase (ALP) (μkat/L) values greater than or equal to 1.53 and less than 1.72
- Confirm that when you add a huge outlier to the data, the x-axis tick labels do not overlap (Ex. like 10,000 for Albumin)

Data Listing

- Confirm # of records is visible in data listing header
- Confirm the bottom of the data listing tab has pagination links
- Confirm each default page displays 10 records
- Confirm “>” pagination arrows link data records to the next page
- Confirm “<” pagination arrows link data records to the previous page
- Confirm pagination “>>” double arrows link data to the last pages of the data record
- Confirm pagination “<<” double arrows link data to the first pages of the data record
- Confirm that Search works to filter the data displayed in the listing
- Confirm that Sort works in the listing by clicking on column headers
- Confirm that you can export the displayed data to a csv via via the Export: CSV button
- Confirm data listing resets when a new filter is applied
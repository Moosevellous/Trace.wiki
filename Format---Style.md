| Go to... |
|:---- |
|[Style](https://github.com/Moosevellous/Trace/wiki/Format---Style#style) <br> [Markers](https://github.com/Moosevellous/Trace/wiki/Format---Style#markers) <br> [Units](https://github.com/Moosevellous/Trace/wiki/Format---Style#units) <br> [Target](https://github.com/Moosevellous/Trace/wiki/Format---Style#target) <br> [Format Borders](https://github.com/Moosevellous/Trace/wiki/Format---Style#format-borders) <br> [Plot](https://github.com/Moosevellous/Trace/wiki/Sheet-Functions#plot) <br> [Heat Map](https://github.com/Moosevellous/Trace/wiki/Sheet-Functions#heat-map) |

# Style

Styles are currently implemented for the following types:
* Title
* Unmitigated
* Mitigated
* Source
* Reference
* Silencer
* User Input
* Comment
* Subtotal
* Total
* Normal

Styles can be selected through the Trace Ribbon (applies to whole row) or through the regular Excel interface (applies to selected cells). The function [Clear](https://github.com/Moosevellous/Trace/wiki/Row-Functions#clear) applies the Trace Normal style.

<a href="#">[Back to top]</a>

# Markers
TBC

<a href="#">[Back to top]</a>

# Units

Formatting to cells is applied through the NumberFormat attribute in VBA. Formatting of units can be applied with this button for the following unit types:

* metres (m)
* metres squared (m<sup>2</sup>)
* metres squared per second (m<sup>2</sup>/s)
* metres cubed per second (m<sup>2</sup>/s)
* decibels (dB)
* A-weighted decibels (dBA)
* kilowatts (kW)
* Pascals (Pa)
* Directivity (Q)

<a href="#">[Back to top]</a>

# Target

Applies colouring to the cells using a 'traffic light' system. Conditional formatting will be applied to the correct columns to indicate when the target it met, marginal or exceeds in a 'traffic light' format.

![frmTarget.JPG](https://github.com/Moosevellous/Trace/blob/master/img/frmTarget.JPG)

Formatting may be applied to whole numbers or to the maximum allowable level, accounting for rounding of values up to 0.4dB above the target.

<a href="#">[Back to top]</a>

# Format Borders

Makes borders of cells look consistent. The default format looks like this:

![Borders.jpg](https://github.com/Moosevellous/Trace/blob/master/img/Borders.JPG)

<a href="#">[Back to top]</a>

# Plot

Generates a plot of the rows selected and applies formatting based on the user input form.

![frmPlotTool.JPG](https://github.com/Moosevellous/Trace/blob/master/img/frmPlotTool.JPG)

Formatting is applied to all series in the chart for consistency. Edits to an individual series can still be made the regular way through Excel's interface. The plot tool can also be applied to existing chart objects, by having the chart selected first, then clicking the Plot button in the Trace Ribbon.

<a href="#">[Back to top]</a>

# Heat Map
Uses conditional formatting to generate a heat map of values. 
- Green = Less
- Red = More

<a href="#">[Back to top]</a>
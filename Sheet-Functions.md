| Go to... |
|:---- |
|[Fill in Header Block](https://github.com/Moosevellous/Trace/wiki/Sheet-Functions#fill-in-header-block) <br> [Clear Header Block](https://github.com/Moosevellous/Trace/wiki/Sheet-Functions#clear-header-block) <br> [Options Analysis](https://github.com/Moosevellous/Trace/wiki/Sheet-Functions#options-analysis) <br> [Format Borders](https://github.com/Moosevellous/Trace/wiki/Sheet-Functions#format-borders) <br> [Plot](https://github.com/Moosevellous/Trace/wiki/Sheet-Functions#plot) <br> [Heat Map](https://github.com/Moosevellous/Trace/wiki/Sheet-Functions#heat-map) <br>[Fix References](https://github.com/Moosevellous/Trace/wiki/Sheet-Functions#fix-references)|

The Header Block looks like this:
![HeaderBlock.jpg](https://github.com/Moosevellous/Trace/blob/master/img/HeaderBlock.JPG)
It's on the top of every blank sheet.

<a href="#">[Back to top]</a>

# Fill in header block
Fills in Date and Engineer initials using the user name of the computer and internal PC clock.

<a href="#">[Back to top]</a>

## Clear header block
Clears the cells in the header block of their values.

<a href="#">[Back to top]</a>

# Options Analysis
Compares all the options from two sets of variables and saves the result to a destination range. 

![frmOptionsAnalysis.jpg](https://github.com/Moosevellous/Trace/blob/master/img/frmOptionsAnalysis.JPG)

- Variable 1: The first line to be varied e.g. dropdown list of fan SWLs
- Variable 2: The second line to be varied e.g. dropdown list of attenuators
- Result: The line of the calculation for the final result e.g. the SPL in the room
- Destination Range: The first line for the results to be printed. Make sure you have enough lines to fit all the options.

Hint: Use the [Row Reference](https://github.com/Moosevellous/Trace/wiki/Row-Functions#row-reference) function to set up the data validation, then select these ranges as your variables.  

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

# Fix References
Excel formulas sometimes point to places they shouldn't. In case they do this, select a cell with the formula error and click the Fix References button. The part of the formula bounded by apostrophes and exclamation marks (this is the reference bit) is replaced with an empty string (""). This usually fixes things.

<a href="#">[Back to top]</a>

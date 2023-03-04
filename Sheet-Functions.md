| Go to... |
|:---- |
|[Fill in Header Block](https://github.com/Moosevellous/Trace/wiki/Sheet-Functions#fill-in-header-block) <br> [Clear Header Block](https://github.com/Moosevellous/Trace/wiki/Sheet-Functions#clear-header-block) <br> [Options Analysis](https://github.com/Moosevellous/Trace/wiki/Sheet-Functions#options-analysis) <br> [Schedule Builder](https://github.com/Moosevellous/Trace/wiki/Sheet-Functions#schedule-builder) <br> [Fix References](https://github.com/Moosevellous/Trace/wiki/Sheet-Functions#fix-references)|

# Header Block

The Header Block looks like this:
![HeaderBlock.jpg](https://github.com/Moosevellous/Trace/blob/master/img/HeaderBlock.JPG)
It's on the top of every blank sheet, for consistency.

<a href="#">[Back to top]</a>

## Fill in header block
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

# Schedule Builder

![frmScheduleBuilder.jpg](https://github.com/Moosevellous/Trace/blob/master/img/frmScheduleBuilder.JPG)

<a href="#">[Back to top]</a>

# Fix References
Excel formulas sometimes point to places they shouldn't. In case they do this, select a cell with the formula error and click the Fix References button. The part of the formula bounded by apostrophes and exclamation marks (this is the reference bit) is replaced with an empty string (""). This usually fixes things.

<a href="#">[Back to top]</a>

|Go to...| 
|:--- |
| Arithmetic <br> Sum <br> Average <br> Logarithmics <br> [SPLSUM](https://github.com/Moosevellous/Trace/wiki/Basics#splsum) <br> [SPLAV](https://github.com/Moosevellous/Trace/wiki/Basics#splav)  <br> [SPLMINUS](https://github.com/Moosevellous/Trace/wiki/Basics#splminus)   <br> Conditionals <br> [SPLSUMIF](https://github.com/Moosevellous/Trace/wiki/Basics#splsumif)  <br> [SPLAVIF](https://github.com/Moosevellous/Trace/wiki/Basics#splavif) | 
| Building Acoustics <br> Composite TL <br> [Mass-Air-Mass](https://github.com/Moosevellous/Trace/wiki/Basics#mass-air-mass-calculator) <br> Mass law <br> Room to room TL <br> Inside to Outside <br> Diffusivity Correction, Cd |
| Misc. <br> Fan Speed Correction <br> [Frequency Band Cutoff](https://github.com/Moosevellous/Trace/wiki/Basics#frequency-band-cutoff) <br> [Speed of Sound](https://github.com/Moosevellous/Trace/wiki/Basics#speed-of-sound) <br> [Wavelength](https://github.com/Moosevellous/Trace/wiki/Basics#wavelength) 

Many buttons in the Basics group call the same form, which looks like this:

![Basics Form](https://github.com/Moosevellous/Trace/blob/master/img/frmBasics.JPG)

The form applies the formulas to the correct ranges of cells, depending on sheet type and applies styles if checkbox is selected.

# Arithmetic

## SUM

Linear sum of input ranges, very useful for adding losses and gains.

## AVERAGE

Linear average of input ranges. It's a valid assumption when the distribution of the values isn't logarithmic.

# Logarithmics

## SPLSUM

Inserts formulas for logarithmic addition of values using the formula:

`SPLSUM=10*LOG(10^(SPL1/10) + 10^(SPL2/10) + 10(SPL3/10) ....)`

`Public Function SPLSUM(ParamArray rng1() As Variant) As Variant`

<a href="#">[Back to top]</a>

## SPLAV

Inserts formulas for logarithmic average of values using the formula:

`SPLAV=10*LOG(10^(SPL1/10) + 10^(SPL2/10) + 10(SPL3/10) ....)-10*LOG(n)`

`where n=number of samples`

`Public Function SPLAV(ParamArray rng1() As Variant) As Variant`

<a href="#">[Back to top]</a>

## SPLMINUS

Inserts formulas for logarithmic subtraction of values using the formula:

`SPLMINUS=10*LOG(10^(SPL1/10) - 10^(SPL2/10))`

`Public Function SPLMINUS(SPLtotal As Double, SPL2 As Double) As Variant`

Note that only two values are accepted for `SPLMINUS`, as opposed to `SPLSUM` and `SPLAV`, which accept Range inputs.

<a href="#">[Back to top]</a>

# Conditionals

The funcitons `SPLSUMIF` and `SPLAVIF` use conditional operators contained in a string to determine if the numbers should be included in the set of values. 

| Symbol | Operator |
| --- | --- |
| "=" | Equals |
| ">=" | Greater Than or Equal To | 
| "<=" | Less Than or Equal To | 
| ">" | Greater Than | 
| "<" | Less Than | 
| "\*[wildcard]\*" | Wildcard matching |

Note that Wildcard uses the VBA function [InStr](https://trumpexcel.com/excel-vba-instr/) to find [wildcard] in the cell. 

### SPLSUMIF

Logarithmically adds the cells from SumRange if the Condition is met (see [Conditionals](#Conditionals)). Uses SumRange unless ConditionRange is provided.

`Function SPLSUMIF(SumRange As Range, Condition As String, Optional ConditionRange As Variant)`

<a href="#">[Back to top]</a>

### SPLAVIF

Logarithmically averages the cells from SumRange if the Condition is met (see [Conditionals](#Conditionals)). Uses SumRange unless ConditionRange is provided.

`Function SPLAVIF(SumRange As Range, ConditionStr As String, Optional ConditionRange As Variant)`

<a href="#">[Back to top]</a>

# Misc. 

## Wavelength

Calculates the wavelength of the centre frequencies, based on the speed of sound and frequency in Hz.

`Function GetWavelength(fstr As String, SoundSpeed As Long)`

<a href="#">[Back to top]</a>

## Speed of Sound

Calculates the speed of sound in air, based on the temperature (temp) in Celcius or Kelvin.

`Function GetSpeedOfSound(temp As Long, Optional IsKelvin As Boolean)`

Included as a part of the Wavelength function, not for each octave band. Function assumes the following values:

|Parameter | Value |
| --- | --- |
| Gamma | 1.4 |
| R | 287.1848 |

<a href="#">[Back to top]</a>

## Frequency Band Cutoff

Calculates the frequency band cutoff values for octave and third octave filters according to [ANSI S1.11](https://law.resource.org/pub/us/cfr/ibr/002/ansi.s1.11.2004.pdf)

`Function FrequencyBandCutoff(freq As String, Mode As String, Optional bandwidth As Double, Optional baseTen As Boolean)`

This is the frequency where the filter crosses over the filter in the adjacent band. Sound energy measured at this frequency will be evenly distributed between the two filters.

| Symbol | Operator | Formula |
| --- | --- | --- |
| "upper" | upper cutoff frequency | `fm * G ^ (1 / (2 * bandwidth))` |
| "lower" | Greater Than or Equal To | `fm * G ^ (-1 / (2 * bandwidth))` |

<a href="#">[Back to top]</a>

## Mass-air-mass Calculator

Calculates the mass-air-mass resonance of a two leaf system, based on the surface density of the leaves and the cavity spacing.

`Function MassAirMass(m1 As Double, m2 As Double, CavitySpace As Double, Optional vAirTemp As Variant)`

![Mass-Air-Mass Form](https://github.com/Moosevellous/Trace/blob/master/img/frmMAM.JPG)

<a href="#">[Back to top]</a>
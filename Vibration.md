# Convert Units

## dB to Linear

Converts logarithmic (dB) units to linear units (mm/s) according to the equation:

`v = "=" & v0*10^(dB/20)`

Set to convert the row above the selected row by default.

## Linear to dB

Converts linear units (mm/s) to logarithmic (dB) units according to the equation:

`dB=20*log(v/vref)`

Set to convert the row above the selected row by default.

## Accel/Vel/Disp Convert

TBD

# Rating Curves
## ASHRAE 

TBD

## AS2670

TBD

# Building Vibration

## Coupling Loss

Inserts the dB of Coupling Loss for the following building types:

- Large Masonry On Piles
- Large Masonry on Spread Footings
- 2-4 Storey Masonry on Spread Footings
- 1-2 Storey Commercial
- Single Residential

![frmCouplingLoss.JPG](https://github.com/Moosevellous/Trace/blob/master/img/frmCouplingLoss.JPG)

Coupling loss values have been obtained from Nelson and have been extrapolated to include frequency bands below 16Hz.

Values are taken from: [Transportation Noise Reference Book](https://www.worldcat.org/title/transportation-noise-reference-book/oclc/571433368), Nelson, P (1987)

## Building Amplification

Inserts the dB of Amplification due to:
- Ground-borne Noise
- Floor Vibration

![frmBuildingAmplification.JPG](https://github.com/Moosevellous/Trace/blob/master/img/frmBuildingAmplification.JPG)

Values are taken from: [ANC Guidelines](https://www.association-of-noise-consultants.co.uk/publications-guidelines/) - Measurement and Assessment of Ground-borne Noise & Vibration, Association of Noise Consultants (2001)


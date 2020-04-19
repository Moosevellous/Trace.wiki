|Go to... |
|:--- |
|[Air Absorption](https://github.com/Moosevellous/Trace/wiki/Noise-Functions#air-absorption) <br> |
|[ISO 9613](https://github.com/Moosevellous/Trace/wiki/Noise-Functions#iso9613-2) <br> |
|Distance Attenuation <br> [Point (spherical)](https://github.com/Moosevellous/Trace/wiki/Noise-Functions#point-spherical) <br> [Line (cylindrical)](https://github.com/Moosevellous/Trace/wiki/Noise-Functions#line-cylindrical) <br> [Plane](https://github.com/Moosevellous/Trace/wiki/Noise-Functions#plane-source) <br> [Ratio](https://github.com/Moosevellous/Trace/wiki/Noise-Functions#ratio)|
|[Area correction](https://github.com/Moosevellous/Trace/wiki/Noise-Functions#area-correction)| 
|[10log(n)](https://github.com/Moosevellous/Trace/wiki/Noise-Functions#10logn) <br> |
|[10log(1/t)](https://github.com/Moosevellous/Trace/wiki/Noise-Functions#10log1t) <br> | 
|Mechanical Elements <br>[Solid Duct](https://github.com/Moosevellous/Trace/wiki/Noise-Functions#solid-duct) <br> [Flex Duct](https://github.com/Moosevellous/Trace/wiki/Noise-Functions#flex-duct) <br> [End Reflection Loss](https://github.com/Moosevellous/Trace/wiki/Noise-Functions#end-reflection-loss-erl) <br> [Regenerated Noise](https://github.com/Moosevellous/Trace/wiki/Noise-Functions#regenerated-noise) <br>[Elbow/Bend](https://github.com/Moosevellous/Trace/wiki/Noise-Functions#elbow--bend) <br>[Duct Split](https://github.com/Moosevellous/Trace/wiki/Noise-Functions#duct-split) <br>[Silencer](https://github.com/Moosevellous/Trace/wiki/Noise-Functions#silencer) <br>[Louvres](https://github.com/Moosevellous/Trace/wiki/Noise-Functions#acoustic-louvres)  <br> [Plenum](https://github.com/Moosevellous/Trace/wiki/Noise-Functions#plenum) <br> [Duct Breakout](https://github.com/Moosevellous/Trace/wiki/Noise-Functions#duct-breakout) <br> [Duct Break-in](https://github.com/Moosevellous/Trace/wiki/Noise-Functions#duct-break-in) <br> [Duct Directivity](https://github.com/Moosevellous/Trace/wiki/Noise-Functions#duct-directivity) |
| Room Loss <br> [Classic](https://github.com/Moosevellous/Trace/wiki/Noise-Functions#classic) <br> [RT Method](https://github.com/Moosevellous/Trace/wiki/Noise-Functions#rt-method) <br> [Room Constant](https://github.com/Moosevellous/Trace/wiki/Noise-Functions#room-constant) |
|[Direct Reverberant Sum](https://github.com/Moosevellous/Trace/wiki/Noise-Functions#direct--reverberant-sum)|

# Air Absorption

`Private Function AirAbsorb(freq As String, Distance As Integer, temp As Integer)`

Air absorption varies over frequency with the following values (from 63Hz octave band)

|  - | 63Hz | 125Hz | 250Hz | 500Hz | 1kHz | 2kHz | 4kHz | 8kHz |
| --- | - | - | - | - | - | - | - | - |
| Insertion loss per km, dB |0.1 | 0.3 | 1.1 | 2.8 | 5 | 9 | 22.9 | 76.6 |  

Absorption is assumed to be a loss and is therefore input as a negative value.

<a href="#">[Back to top]</a>

# ISO 9613-2

The ISO 9613-2 is an engineering method that predicts the propagation of sound outdoors. The factors taken into account while calculating the attenuation of sound are:
* Geometrical divergence (A<sub>div</sub>)
* Atmospheric Absorption (A<sub>atm</sub>)
* Ground Effect (A<sub>gr</sub>)
* Screening by Obstacles (Barrier effect) (A<sub>bar</sub>)

These tools are written to be in accordance with the ISO 9613-2 standard, which provides a full detailed explanation of all the variables and calculations. 

Also, as attenuations are all losses, the values are presented as negative values. The form that is used for ISO 9613-2 calculations can be seen below:

**image of the form**

## Geometric divergence(A<sub>div</sub>)

`Function ISO9613_Adiv(Distance As Single, D_ref As Single)`

This function calculates the attenuation of sound due to geometric divergence.

The attenuation due to geometric divergence is calculated using the formula

`ISO9613_Adiv = -20 *Log(Distance / D_ref) + 11`

Where `Distance` is the distance between the source and the reciever and `D_ref` is the reference distance which is defined as 1 m. 

![Distance Spreading Diagram](https://i.imgur.com/F3QgUeb.jpg)

<a href="#">[Back to top]</a>

## Atmospheric absorption(A<sub>atm</sub>)

`Function ISO9613_Aatm(fstr As String, Distance As Double, Temperature As Integer, RelHumidity As Integer)`

This function calculates the attenuation of sound due to atmospheric absorption. The attenuation is calculated using the following formula :

A<sub>atm</sub>=($\alpha$*d)/1000

where `Distance` is the distance of propagation of the sound in metres and $\alpha$ is the atmospheric attenuation coefficient in decibels per kilometre which is obtained from the table below:

| Temperature ( <sup>$\circ$</sup> C ) | Relative Humidity % |$\alpha$ at 63Hz (dB/m)    |$\alpha$ at 125Hz (dB/m)    |$\alpha$ at 250Hz (dB/m)    |$\alpha$ at 500Hz (dB/m)    |$\alpha$ at 1000Hz (dB/m)    |$\alpha$ at 2000Hz (dB/m) |$\alpha$ at 4000Hz (dB/m) |$\alpha$ at 8000Hz (dB/m) |
| ----------- | ----------------- | --- | --- | --- | --- | --- | -------- | -------- | -------- |
|   10          | 70                  |0.1     |0.4     |1.0     |1.9     |3.7     |9.7          | 32.8         |117          |
| 20            | 70                  |  0.1   |0.3     |1.1     | 2.8    |5.0     |9.0          |22.9          |76.6          |
|  30           | 70                  |0.1     |0.3     |1.0     |3.1     |7.4     |12.7          |23.1          |59.3          |
|  15           | 20                  |0.3     |0.6     |1.2     |2.7     |8.2     |28.2          |88.8          |202          |
|  15           | 50                  |0.1     |0.5     |1.2     |2.2     |4.2     |10.8          |36.2          |129          |
| 15          | 80                | 0.1 |0.3     |1.1     |2.4     |4.1     | 8.3     | 23.7     | 82.8     |


<a href="#">[Back to top]</a>

## Ground effect(A<sub>gr</sub>)

`Function ISO9613_Agr(fstr As String, SourceHeight As Double, ReceiverHeight As Double, dp As Double, Gsrc As Double, Grec As Double, Optional Gmid As Double)`

This function calculates the attenuation of sound due to reflections from the ground surface interfering with the direct propagation of sound from the source to the reciever.
 
* `SourceHeight` and `RecieverHeight` are the heights of the source and the reciever from the ground respectively.
* `dp` is the distance between the source and the reciever.
* `Gsrc`,`Grec`,`Gmid` are the ground factors at the source, reciever and the region as shown below 

![Ground Absorption Diagram](https://i.imgur.com/IMs3TSA.jpg)

The Ground factor **G** varies according to the acoustical properties of the ground region near the source, reciever and the region between them.

* G=0 for hard ground
* G=1 for porous ground
* 0<G<1 for ground having a mixed composition

The Ground attenuation A<sub>gr</sub> is calulated as:

A<sub>gr</sub>=A<sub>s</sub>+A<sub>r</sub>+A<sub>m</sub>

Where A<sub>s</sub>,A<sub>r</sub>,A<sub>m</sub> are the attenuation at the source,reciever and the the region between them respectively. Please refer to the *ISO 9613-2* standard to understand how A<sub>s</sub>,A<sub>r</sub> and A<sub>m</sub> are calculated.

<a href="#">[Back to top]</a>

## Attenuation due to screening / Barrier Effect(A<sub>bar</sub>)
`Function ISO9613_Abar(fstr As String, SrcDistanceEdge As Double, SourceHeight As Double, RecDistanceEdge As Double, ReceiverHeight As Double, SourceReceiverDistance As Double, ThicknessBarrier As Double, HeightBarrierSource As Double, DistanceSrcBarrierPerp As Double, _
 HeightBarrierReciever As Double, GroundEffect As Double, multisource As Boolean, Optional DoubleDiffraction As Boolean)`
 

This function calculates the attenuation of sound due to screening of objects such as barriers or buildings. An object can be considered as a screening barrier if:

*  The surface density is at least 10kg/m<sup>2</sup>
*  The object has a closed surface withot large cracks or gaps
*  The difference in distance between the source and the reciever from an edge of the barrier is greater than the wavelength under consideration

The input needed from the user are depicted in the diagrams below:
 ![](https://i.imgur.com/AuDLAnj.jpg)
 ![](https://i.imgur.com/d0Slu4q.jpg)
 
 The attenuation of sound due to diffraction around the top edge can be calculated as:

A<sub>bar</sub>=D<sub>z</sub>-A<sub>gr</sub> 

where D<sub>z</sub> is the barrier attenuation for each octave band and A<sub>gr</sub> is the ground attenuation in the abscence of the barrier

The barrier attenuation D<sub>z</sub> in dB can be calculated using the following equation:

D<sub>z</sub>=10 x Log[3+(C<sub>2</sub>/$\lambda$) C<sub>3</sub> z K<sub>met</sub>] dB

where:

* C<sub>2</sub>=40 if ground reflections ar taken into account otherwise it is considered as 20
* C<sub>3</sub> =1 for single diffraction and 
C<sub>3</sub>= [1+(5$\lambda$/e)<sup>2</sup>]/[(1/3)+(5$\lambda$/e)<sup>2</sup>] for the case of double diffraction
* $\lambda$ is the wavelength of sound at the nominal midband frequency of the octave band in metres
* K<sub>met</sub> is the meteorological correction factor (Refer to standard for calculation)
* e is the barrier thickness
* z is the distance between two diffraction edges in the case of double diffraction (Refer to standard for calculation)

<a href="#">[Back to top]</a>

# Distance Attenuation
## Point (spherical)

When the source is sufficiently small, we assume that the origin  of the sound is a single point in space that spreads out spherically, such that the sound pressure per area is reduced by the area of a sphere, `4*PI(R^2)`. The Q term to be either 1, 2, 4, or 8 to represent a fraction of a sphere, either pure spherical spreading (Q = 1), half spherical spreading (Q=2) and so on, up to a source in the corner of a room, 1/8th spherical spreading (Q = 8).

![QFactorDiagram.gif](https://github.com/Moosevellous/Trace/blob/master/img/QFactorDiagram.gif)

We can then convert this reduction in sound pressure level by taking 10*log of the previous equation.

The formula is therefore: `10*log(Q/4*PI(R^2))`

As one would expect, a doubling of the Q factor  results in a 3dB  reduction in distance attenuation.

<a href="#">[Back to top]</a>

## Line (cylindrical)
Consider a line source as spreading out as the surface area of a cylinder 2*PI(R^2). The Q term to be either 1, 2, 4, or 8 to represent a fraction of a cylinder, either pure cylindrical spreading (Q = 1), half cylindrical spreading (Q=2) and so on.

The formula is therefore: `10*log(Q/2*PI*R)`

![QFactorDiagramCyl.gif](https://github.com/Moosevellous/Trace/blob/master/img/QFactorDiagramCyl.gif)

<a href="#">[Back to top]</a>

## Plane 
`-10*LOG(H*L)+10*LOG(ATAN((H*L)/(L*R*SQRT((H^2)+(L^2)+(4*R^2)))))-2`

For a plane source, the attenuation depends on 3 variables. The height of the plane, the width of the plane, and the distance from the plane (H, L, and R respectively).

It should be noted that while the above equation looks intimidating, at large distances, the equation converges to spreading as a point source. The criteria for this is approximately for distances of R = SQRT(H*L). This is because as you move further away from a plane source, eventually, the distance term R becomes vastly more important in the spreading that the size of the plane itself.

![DistanceAttenuation](https://github.com/Moosevellous/Trace/blob/master/img/distanceAtten.png)

<a href="#">[Back to top]</a>

## Ratio

Inserts the difference in distance attenuation from the ratio of distances.

`=20*LOG($N10/$O10)`

<a href="#">[Back to top]</a>

# Area correction
The correction for area is:
`10*log(A)`

The button `Area Correction` applies the formula to all octave bands or one-third octave bands.

<a href="#">[Back to top]</a>

# 10Log(n)

Number of sources correction using the formula `10*log(n)`  with `n` input as a value in the parameter column

<a href="#">[Back to top]</a>


# 10Log(1/t)

Time correction using the formula `10*log(1/t)` with `t` input as a value in the parameter column.

<a href="#">[Back to top]</a>

# Mech Elements

## Solid Duct

Predicts the down-duct attenuation from solid ducts (lined or unlined) according to 2 methods. Reynolds method uses empirically derived formula to estimate the attenuation given the input parameters. The ASHRAE method selects the closest dimensions from the tables of data provided in their documentation.

![frmSolidDuct.JPG](https://github.com/Moosevellous/Trace/blob/master/img/frmDuctAtten.JPG)

### Reynolds Method

`Function GetReynoldsDuct(freq As String, H As Double, w As Double, thickness As Double, L As Double)`

Note that all parameters are input as millimetres, except for Length, which is input as metres. 

The insertion loss is calculated using the formula:

`IL = (3.281 * b(i)) * ((0.305 * PonA) ^ c(i)) * ((0.039 * thickness) ^ d(i)) * L`

where the `PonA` is the ratio of perimeter to area of the duct and values of `b` , `c` and `d` are defined as:

| constant | 63 | 125 | 250 | 500 | 1k | 2k | 4k | 8k |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | 
| b  | 0.0133 | 0.0574 |  0.271 |  1.0147 |  1.77 |  1.392 |  1.518 |  1.581 | 
| c | 1.959 |  1.41 |  0.824 |  0.5 |  0.695 |  0.802 |  0.451 |  0.219 | 
| d  | 0.917 |  0.941 |  1.079 |  1.087 |  0 |  0 |  0 |  0 | 

For 250Hz octave band and below, additional attenuation is calculated using:

`Attn = 0.066 * ((0.305 * PonA) ^ 0.8) * L`

for 500Hz octave band and above, if `PonA>=10`

`Attn = 55.8 * ((0.305 * PonA) ^ -0.25) * (f ^ -0.85) * L`

for 500Hz octave band and above, if `PonA<10`

`Attn = 5.38 * ((0.305 * PonA) ^ 0.73) * (f ^ -0.58) * L`

The value returned is then the sum of the insertion loss and additional attenuation. The maximum allowable value returned is -40dB.

### ASHRAE Table

`Function GetASHRAEDuct(freq As String, H As Long, w As Long, DuctType As String, Length As Double)`

Sound attenuation of sheet metal ducts are outlined in ASHRAE handbook, Chapter 48 _”Noise and Vibration Control”_. The handbook provides the insertion loss values of a given duct size at each frequency and is given by:

- Dimensions of duct – width and height (in mm)
- Length of duct (in m)

The insertion loss values are provided in the following tables:
<details>
<summary>
1. Unlined rectangular sheet metal ducts
</summary>

| Duct size, mm | 63Hz | 125Hz | 250Hz | >250Hz |
| - | - | - | - | - |
| 150 x 150 | 0.98 | 0.66 | 0.33 | 0.33 |
| 305 x 305 | 1.15 | 0.66 | 0.33 | 0.20 |	
| 305 x 610 | 1.31 | 0.66 | 0.33 | 0.16 |		
| 610 x 610 | 0.82 | 0.66 | 0.33 | 0.10	|
| 1220 x 1220 | 0.49 | 0.33 | 0.23 | 0.07 |	
| 1830 x 1830 | 0.33 | 0.33 | 0.16 | 0.07 |	
</details>

<details>
<summary>
2. Rectangular sheet metal ducts with 25mm fibreglass lining
</summary>

| Duct size, mm	|  	| 125Hz	| 250Hz	| 500Hz	| 1000Hz | 2000Hz | 4000Hz|
|-------|------	|------	|-------|------	|------	|-------|------	|
| 150 	| 150 	| 2.0 	| 4.9 	| 8.9 	| 19.0 	| 24.3 	| 14.1 	|
| 150 	| 250 	| 1.6 	| 3.9 	| 7.9 	| 16.7 	| 20.0 	| 12.1 	|
| 200 	| 200 	| 1.6 	| 3.9 	| 7.5 	| 16.4 	| 19.0 	| 11.8 	|
| 150 	| 300 	| 1.6 	| 3.9 	| 7.5 	| 16.4 	| 19.0 	| 11.8 	|
| 200 	| 300 	| 1.3 	| 3.3 	| 6.9 	| 14.8 	| 16.1 	| 10.5 	|
| 250 	| 250 	| 1.3 	| 3.3 	| 6.9 	| 14.4 	| 15.4 	| 10.2 	|
| 150 	| 460 	| 1.6 	| 3.3 	| 7.2 	| 15.4 	| 17.1 	| 10.8 	|
| 300 	| 300 	| 1.3 	| 2.6 	| 6.2 	| 13.1 	| 13.5 	| 9.2 	|
| 200 	| 460 	| 1.3 	| 3.0 	| 6.6 	| 14.1 	| 14.8 	| 9.8 	|
| 250 	| 410 	| 1.3 	| 2.6 	| 6.2 	| 13.1 	| 13.1 	| 8.9 	|
| 200 	| 610 	| 1.3 	| 2.6 	| 6.2 	| 13.1 	| 13.5 	| 9.2 	|
| 250 	| 510 	| 1.0 	| 2.6 	| 5.9 	| 12.5 	| 12.1 	| 8.5 	|
| 300 	| 460 	| 1.0 	| 2.3 	| 5.6 	| 12.1 	| 11.5 	| 8.2 	|
| 380 	| 380 	| 1.0 	| 2.3 	| 5.6 	| 11.8 	| 10.8 	| 7.9 	|
| 300 	| 610 	| 1.0 	| 2.0 	| 5.6 	| 11.5 	| 10.5 	| 7.5 	|
| 250 	| 760 	| 1.0 	| 2.3 	| 5.6 	| 11.8 	| 10.8 	| 7.9 	|
| 460 	| 460 	| 1.0 	| 2.0 	| 5.2 	| 10.8 	| 9.5 	| 7.2 	|
| 380 	| 560 	| 1.0 	| 2.0 	| 5.2 	| 10.8 	| 9.5 	| 7.2 	|
| 300 	| 910 	| 1.0 	| 2.0 	| 5.2 	| 10.8 	| 9.5 	| 7.2 	|
| 380 	| 760 	| 1.0 	| 1.6 	| 4.9 	| 10.2 	| 8.5 	| 6.6 	|
| 460 	| 710 	| 0.7 	| 1.6 	| 4.6 	| 9.8 	| 7.9 	| 6.2 	|
| 610 	| 610 	| 0.7 	| 1.6 	| 4.6 	| 9.2 	| 7.2 	| 5.9 	|
| 460 	| 910 	| 0.7 	| 1.6 	| 4.6 	| 9.2 	| 7.2 	| 5.9 	|
| 380 	| 1140 	| 0.7 	| 1.6 	| 4.6 	| 9.5 	| 7.9 	| 6.2 	|
| 610 	| 910 	| 0.7 	| 1.3 	| 3.9 	| 8.5 	| 6.2 	| 5.2 	|
| 760 	| 760 	| 0.7 	| 1.3 	| 3.9 	| 8.2 	| 5.9 	| 5.2 	|
| 460 	| 1370 	| 0.7 	| 1.3 	| 4.3 	| 8.9 	| 6.6 	| 5.6 	|
| 610 	| 1220 	| 0.7 	| 1.3 	| 3.9 	| 7.9 	| 5.6 	| 4.9 	|
| 910 	| 910 	| 0.7 	| 1.0 	| 3.6 	| 7.5 	| 5.2 	| 4.6 	|
| 760 	| 1140 	| 0.7 	| 1.0 	| 3.6 	| 7.5 	| 5.2 	| 4.6 	|
| 610 	| 1830 	| 0.7 	| 1.0 	| 3.6 	| 7.5 	| 5.2 	| 4.6 	|
| 1070 	| 1070 	| 0.7 	| 1.0 	| 3.3 	| 6.9 	| 4.6 	| 4.3 	|
| 760 	| 1520 	| 0.7 	| 1.0 	| 3.6 	| 7.2 	| 4.6 	| 4.3 	|
| 910 	| 1370 	| 0.3 	| 1.0 	| 3.3 	| 6.9 	| 4.3 	| 3.9 	|
| 1220 	| 1220 	| 0.3 	| 1.0 	| 3.3 	| 6.6 	| 3.9 	| 3.9 	|
| 910 	| 1830 	| 0.3 	| 1.0 	| 3.3 	| 6.6 	| 3.9 	| 3.9 	|
| 910 	| 1830 	| 0.3 	| 0.7 	| 3.0 	| 6.2 	| 3.6 	| 3.6 	|
| 760 	| 2290 	| 0.3 	| 1.0 	| 3.3 	| 6.9 	| 4.3 	| 3.9 	|
| 1070 	| 1630 	| 0.3 	| 1.0 	| 3.0 	| 6.2 	| 3.9 	| 3.6 	|
| 1220 	| 1830 	| 0.3 	| 0.7 	| 3.0 	| 5.9 	| 3.3 	| 3.3 	|
| 1070 	| 2130 	| 0.3 	| 0.7 	| 3.0 	| 5.9 	| 3.6 	| 3.6 	|
| 1020 	| 2440 	| 0.3 	| 0.7 	| 2.6 	| 5.6 	| 3.3 	| 3.3 	|
| 1070 	| 3200 	| 0.3 	| 0.7 	| 3.0 	| 5.6 	| 3.3 	| 3.3 	|
| 1020 	| 3660 	| 0.3 	| 0.7 	| 2.6 	| 5.2 	| 3.0 	| 3.0 	|
</details>


<details>
<summary>
3. Rectangular sheet metal ducts with 50mm fibreglass lining
</summary>

| Duct size, mm 	|  	| 125 	| 250 	| 500 	| 1000 	| 2000 	| 4000 	|
|-------|------	|------	|-------|------	|------	|-------|------	|
| 150 	| 150 	| 2.6 	| 9.5 	| 16.1 	| 23.6 	| 24.3 	| 14.1 	|
| 150 	| 250 	| 2.3 	| 7.9 	| 14.4 	| 21.0 	| 20.0 	| 12.1 	|
| 200 	| 200 	| 2.0 	| 7.5 	| 13.8 	| 20.3 	| 19.0 	| 11.8 	|
| 150 	| 300 	| 2.0 	| 7.5 	| 13.8 	| 20.3 	| 19.0 	| 11.8 	|
| 200 	| 300 	| 2.0 	| 6.2 	| 12.8 	| 18.4 	| 16.1 	| 10.5 	|
| 250 	| 250 	| 2.0 	| 6.2 	| 12.5 	| 18.0 	| 15.4 	| 10.2 	|
| 150 	| 460 	| 2.0 	| 6.9 	| 13.1 	| 19.0 	| 17.1 	| 10.8 	|
| 300 	| 300 	| 1.6 	| 5.2 	| 11.5 	| 16.4 	| 13.5 	| 9.2 	|
| 200 	| 460 	| 1.6 	| 5.9 	| 12.1 	| 17.7 	| 14.8 	| 9.8 	|
| 250 	| 410 	| 1.6 	| 5.2 	| 11.2 	| 16.4 	| 13.1 	| 8.9 	|
| 200 	| 610 	| 1.6 	| 5.2 	| 11.5 	| 16.4 	| 13.5 	| 9.2 	|
| 250 	| 510 	| 1.3 	| 4.9 	| 10.8 	| 15.7 	| 12.1 	| 8.5 	|
| 300 	| 460 	| 1.3 	| 4.6 	| 10.5 	| 15.1 	| 11.5 	| 8.2 	|
| 380 	| 380 	| 1.3 	| 4.3 	| 10.2 	| 14.8 	| 10.8 	| 7.9 	|
| 300 	| 610 	| 1.3 	| 4.3 	| 9.8 	| 14.1 	| 10.5 	| 7.5 	|
| 250 	| 760 	| 1.3 	| 4.3 	| 10.2 	| 14.8 	| 10.8 	| 7.9 	|
| 460 	| 460 	| 1.3 	| 3.9 	| 9.5 	| 13.5 	| 9.5 	| 7.2 	|
| 380 	| 560 	| 1.3 	| 3.9 	| 9.5 	| 13.5 	| 9.5 	| 7.2 	|
| 300 	| 910 	| 1.3 	| 3.9 	| 9.5 	| 13.5 	| 9.5 	| 7.2 	|
| 380 	| 760 	| 1.0 	| 3.6 	| 8.9 	| 12.8 	| 8.5 	| 6.6 	|
| 460 	| 710 	| 1.0 	| 3.3 	| 8.5 	| 12.1 	| 7.9 	| 6.2 	|
| 610 	| 610 	| 1.0 	| 3.0 	| 8.2 	| 11.5 	| 7.2 	| 5.9 	|
| 460 	| 910 	| 1.0 	| 3.0 	| 8.2 	| 11.5 	| 7.2 	| 5.9 	|
| 380 	| 1140 	| 1.0 	| 3.3 	| 8.5 	| 11.8 	| 7.9 	| 6.2 	|
| 610 	| 910 	| 1.0 	| 2.6 	| 7.5 	| 10.5 	| 6.2 	| 5.2 	|
| 760 	| 760 	| 0.7 	| 2.6 	| 7.2 	| 10.2 	| 5.9 	| 5.2 	|
| 460 	| 1370 	| 1.0 	| 2.6 	| 7.5 	| 10.8 	| 6.6 	| 5.6 	|
| 610 	| 1220 	| 0.7 	| 2.3 	| 7.2 	| 9.8 	| 5.6 	| 4.9 	|
| 910 	| 910 	| 0.7 	| 2.3 	| 6.6 	| 9.5 	| 5.2 	| 4.6 	|
| 760 	| 1140 	| 0.7 	| 2.3 	| 6.6 	| 9.5 	| 5.2 	| 4.6 	|
| 610 	| 1830 	| 0.7 	| 2.3 	| 6.6 	| 9.5 	| 5.2 	| 4.6 	|
| 1070 	| 1070 	| 0.7 	| 2.0 	| 6.2 	| 8.5 	| 4.6 	| 4.3 	|
| 760 	| 1520 	| 0.7 	| 2.0 	| 6.2 	| 8.9 	| 4.6 	| 4.3 	|
| 910 	| 1370 	| 0.7 	| 2.0 	| 6.2 	| 8.5 	| 4.3 	| 3.9 	|
| 1220 	| 1220 	| 0.7 	| 1.6 	| 5.9 	| 8.2 	| 3.9 	| 3.9 	|
| 910 	| 1830 	| 0.7 	| 1.6 	| 5.9 	| 8.2 	| 3.9 	| 3.9 	|
| 910 	| 1830 	| 0.7 	| 1.6 	| 5.6 	| 7.5 	| 3.6 	| 3.6 	|
| 760 	| 2290 	| 0.7 	| 1.6 	| 5.9 	| 8.5 	| 4.3 	| 3.9 	|
| 1070 	| 1630 	| 0.7 	| 1.6 	| 5.6 	| 7.9 	| 3.9 	| 3.6 	|
| 1220 	| 1830 	| 0.7 	| 1.3 	| 5.2 	| 7.5 	| 3.3 	| 3.3 	|
| 1070 	| 2130 	| 0.7 	| 1.6 	| 5.2 	| 7.5 	| 3.6 	| 3.6 	|
| 1020 	| 2440 	| 0.3 	| 1.3 	| 4.9 	| 6.9 	| 3.3 	| 3.3 	|
| 1070 	| 3200 	| 0.3 	| 1.3 	| 5.2 	| 7.2 	| 3.3 	| 3.3 	|
| 1020 	| 3660 	| 0.1 	| 1.3 	| 4.9 	| 6.6 	| 3.0 	| 3.0 	|
</details>

<details>
<summary>
4. Unlined straight round ducts
</summary>

| Diameter, mm | 63 | 125 | 250 | 500 | 1000 | 2000 | 4000 |
| - | - | - | - | - | - | - | - |		
| 180 | 0.1 | 0.1 | 0.16 | 0.16 | 0.33 | 0.33 |	0.33 |		
| 380 | 0.1 | 0.1 | 0.1 | 0.16 | 0.23 | 0.23 | 0.23 |	
| 760 | 0.07 | 0.07 | 0.07 | 0.1 | 0.16 | 0.16 | 0.16|		
| 1520 | 0.03 | 0.03 | 0.03 | 0.07 | 0.07 | 0.07 | 0.07 |	
</details>

<details>
<summary>
5. Acoustically lined round ducts with 25mm lining
</summary>

| Diameter, mm 	| 63 	| 125 	| 250 	| 500 	| 1000 	| 2000 	| 4000 	| 8000 	|
| - | - | - | - | - | - | - | - | - |
| 150 	| 1.25 	| 1.94 	| 3.05 	| 5.02 	| 7.12 	| 7.58 	| 6.69 	| 4.13 	|
| 205 	| 1.05 	| 1.77 	| 2.92 	| 4.92 	| 7.19 	| 7.12 	| 6.00 	| 3.87 	|
| 255 	| 0.89 	| 1.64 	| 2.79 	| 4.86 	| 7.22 	| 6.69 	| 5.38 	| 3.67 	|
| 305 	| 0.75 	| 1.51 	| 2.66 	| 4.76 	| 7.15 	| 6.27 	| 4.86 	| 3.44 	|
| 355 	| 0.62 	| 1.38 	| 2.53 	| 4.69 	| 7.02 	| 5.87 	| 4.40 	| 3.28 	|
| 405 	| 0.52 	| 1.25 	| 2.4 	| 4.59 	| 6.82 	| 5.48 	| 3.97 	| 3.12 	|
| 460 	| 0.43 	| 1.15 	| 2.26 	| 4.49 	| 6.59 	| 5.12 	| 3.61 	| 2.95 	|
| 510 	| 0.36 	| 1.02 	| 2.13 	| 4.4 	| 6.30 	| 4.00 	| 3.28 	| 2.85 	|
| 560 	| 0.26 	| 0.92 	| 2 	| 4.3 	| 5.97 	| 4.40 	| 3.02 	| 2.72 	|
| 610 	| 0.23 	| 0.82 	| 1.87 	| 4.2 	| 5.61 	| 4.07 	| 2.79 	| 2.62 	|
| 660 	| 0.16 	| 0.72 	| 1.74 	| 4.07 	| 5.22 	| 3.74 	| 2.59 	| 2.53 	|
| 710 	| 0.1 	| 0.62 	| 1.61 	| 3.94 	| 4.79 	| 3.41 	| 2.43 	| 2.43 	|
| 760 	| 0.07 	| 0.52 	| 1.47 	| 3.81 	| 4.36 	| 3.12 	| 2.26 	| 2.33 	|
| 815 	| 0.03 	| 0.46 	| 1.338 | 3.67 	| 3.94 	| 2.85 	| 2.17 	| 2.26 	|
| 865 	| 0 	| 0.36 	| 1.25 	| 3.51 	| 3.51 	| 2.59 	| 2.07 	| 2.17 	|
| 915 	| 0 	| 0.26 	| 1.15 	| 3.35 	| 3.05 	| 2.33 	| 1.97 	| 2.10 	|
| 965 	| 0 	| 0.2 	| 1.02 	| 3.15 	| 2.62 	| 2.10 	| 1.90 	| 2.00 	|
| 1015 	| 0 	| 0.1 	| 0.92 	| 2.99 	| 2.23 	| 1.87 	| 1.80 	| 1.90 	|
| 1070 	| 0 	| 0.03 	| 0.82 	| 2.76 	| 1.84 	| 1.64 	| 1.74 	| 1.80 	|
| 1120 	| 0 	| 0 	| 0.75 	| 2.56 	| 1.48 	| 1.44 	| 1.67 	| 1.71 	|
| 1170 	| 0 	| 0 	| 0.66 	| 2.33 	| 1.15 	| 1.28 	| 1.57 	| 1.57 	|
| 1220 	| 0 	| 0 	| 0.59 	| 2.07 	| 0.85 	| 1.12 	| 1.48 	| 1.44 	|
| 1270 	| 0 	| 0 	| 0.49 	| 1.8 	| 0.62 	| 0.95 	| 1.35 	| 1.31 	|
| 1320 	| 0 	| 0 	| 0.46 	| 1.51 	| 0.43 	| 0.82 	| 1.21 	| 1.12 	|
| 1370 	| 0 	| 0 	| 0.39 	| 1.21 	| 0.30 	| 0.72 	| 1.02 	| 0.95 	|
| 1420 	| 0 	| 0 	| 0.33 	| 0.9 	| 0.26 	| 0.59 	| 0.82 	| 0.72 	|
| 1475 	| 0 	| 0 	| 0.3 	| 0.56 	| 0.26 	| 0.42 	| 0.59 	| 0.49 	|
| 1525 	| 0 	| 0 	| 0.26 	| 0.52 	| 0.33 	| 0.46 	| 0.30 	| 0.23 	|
</details>

<details>
<summary>
6. Acoustically lined round ducts with 50mm lining
</summary>

| Diameter, mm 	| 63 	| 125 	| 250 	| 500 	| 1000 	| 2000 	| 4000 	| 8000 |
| - | - | - | - | - | - | - | - | - |
| 150 	| 1.84 	| 2.62 	| 4.49 	| 7.38 	| 7.12 	| 7.58 	| 6.69 	| 4.13 	|
| 205 	| 1.67 	| 2.46 	| 4.36 	| 7.32 	| 7.19 	| 7.12 	| 6.00 	| 3.87 	|
| 255 	| 1.51 	| 2.33 	| 4.23 	| 7.22 	| 7.22 	| 6.69 	| 5.38 	| 3.67 	|
| 305 	| 1.38 	| 2.2 	| 4.1 	| 7.15 	| 7.15 	| 6.27 	| 4.86 	| 3.44 	|
| 355 	| 1.25 	| 2.07 	| 3.9 	| 7.05 	| 7.02 	| 5.87 	| 4.40 	| 3.28 	|
| 405 	| 1.15 	| 1.94 	| 3.84 	| 6.96 	| 6.82 	| 5.48 	| 3.97 	| 3.12 	|
| 460 	| 1.05 	| 1.84 	| 3.71 	| 6.89 	| 6.59 	| 5.12 	| 3.61 	| 2.95 	|
| 510 	| 0.95 	| 1.71 	| 3.58 	| 6.79 	| 6.30 	| 4.76 	| 3.28 	| 2.85 	|
| 560 	| 0.89 	| 1.61 	| 3.44 	| 6.66 	| 5.97 	| 4.40 	| 3.02 	| 2.72 	|
| 610 	| 0.82 	| 1.51 	| 3.31 	| 6.56 	| 5.61 	| 4.07 	| 2.79 	| 2.62 	|
| 660 	| 0.79 	| 1.41 	| 3.18 	| 6.43 	| 5.22 	| 3.74 	| 2.59 	| 2.53 	|
| 710 	| 0.72 	| 1.31 	| 3.05 	| 6.33 	| 4.79 	| 3.41 	| 2.43 	| 2.43 	|
| 760 	| 0.69 	| 1.21 	| 2.95 	| 6.17 	| 4.36 	| 3.12 	| 2.26 	| 2.33 	|
| 815 	| 0.66 	| 1.12 	| 2.82 	| 6.04 	| 3.94 	| 2.85 	| 2.17 	| 2.26 	|
| 865 	| 0.62 	| 1.05 	| 2.69 	| 5.87 	| 3.51 	| 2.59 	| 2.07 	| 2.17 	|
| 915 	| 0.59 	| 0.95 	| 2.59 	| 5.71 	| 3.05 	| 2.33 	| 1.97 	| 2.10 	|
| 965 	| 0.56 	| 0.89 	| 2.49 	| 5.54 	| 2.62 	| 2.10 	| 1.90 	| 2.00 	|
| 1015 	| 0.52 	| 0.79 	| 2.4 	| 5.35 	| 2.23 	| 1.87 	| 1.80 	| 1.90 	|
| 1070 	| 0.49 	| 0.72 	| 2.3 	| 5.15 	| 1.84 	| 1.64 	| 1.74 	| 1.80 	|
| 1120 	| 0.43 	| 0.66 	| 2.2 	| 4.92 	| 1.48 	| 1.44 	| 1.67 	| 1.71 	|
| 1170 	| 0.39 	| 0.56 	| 2.1 	| 4.69 	| 1.15 	| 1.28 	| 1.57 	| 1.57 	|
| 1220 	| 0.36 	| 0.49 	| 2.03 	| 4.46 	| 0.85 	| 1.12 	| 1.48 	| 1.44 	|
| 1270 	| 0.3 	| 0.9 	| 1.97 	| 4.2 	| 0.62 	| 0.95 	| 1.35 	| 1.31 	|
| 1320 	| 0.23 	| 0.33 	| 1.9 	| 3.9 	| 0.43 	| 0.82 	| 1.21 	| 1.12 	|
| 1370 	| 0.16 	| 0.26 	| 1.84 	| 3.61 	| 0.30 	| 0.72 	| 1.02 	| 0.95 	|
| 1420 	| 0.07 	| 0.16 	| 1.8 	| 3.28 	| 0.26 	| 0.59 	| 0.82 	| 0.72 	|
| 1475 	| 0 	| 0.1 	| 1.74 	| 2.95 	| 0.26 	| 0.52 	| 0.59 	| 0.49 	|
| 1525 	| 0 	| 0 	| 1.74 	| 2.59 	| 0.33 	| 0.46 	| 0.30 	| 0.23 	|
</details>

<a href="#">[Back to top]</a>

## Flex Duct

Looks up the values from the ASHRAE tables for flexible ducts, see below. No interpolation is made, prefixed lengths can be selected from a dropdown list. 

<details>
<summary>
Flexible Duct Insertion Loss
</summary>

| *Diameter | Length | 63 | 125 | 250 | 500 | 1000 | 2000 | 4000 |
|-----------|--------|----|-----|-----|-----|------|------|------|
| 100       | 0.9    | 2  | 3   | 3   | 8   | 9    | 11   | 7    |
| 100       | 1.8    | 3  | 6   | 6   | 16  | 19   | 21   | 14   |
| 100       | 2.7    | 5  | 8   | 9   | 23  | 28   | 32   | 20   |
| 100       | 3.7    | 6  | 11  | 12  | 31  | 37   | 42   | 27   |
| 125       | 0.9    | 2  | 3   | 4   | 8   | 10   | 10   | 7    |
| 125       | 1.8    | 4  | 6   | 7   | 16  | 19   | 21   | 13   |
| 125       | 2.7    | 5  | 9   | 11  | 24  | 29   | 31   | 20   |
| 125       | 3.7    | 7  | 12  | 14  | 32  | 38   | 41   | 26   |
| 150       | 0.9    | 2  | 3   | 4   | 8   | 10   | 10   | 7    |
| 150       | 1.8    | 4  | 6   | 9   | 17  | 19   | 20   | 13   |
| 150       | 2.7    | 6  | 9   | 13  | 25  | 29   | 30   | 20   |
| 150       | 3.7    | 8  | 12  | 17  | 33  | 38   | 40   | 26   |
| 175       | 0.9    | 2  | 3   | 5   | 8   | 9    | 10   | 6    |
| 175       | 1.8    | 4  | 6   | 10  | 17  | 19   | 19   | 13   |
| 175       | 2.7    | 6  | 9   | 14  | 5   | 28   | 29   | 19   |
| 175       | 3.7    | 9  | 12  | 19  | 33  | 37   | 38   | 25   |
| 200       | 0.9    | 2  | 3   | 5   | 8   | 9    | 9    | 6    |
| 200       | 1.8    | 4  | 6   | 11  | 17  | 19   | 19   | 12   |
| 200       | 2.7    | 6  | 8   | 16  | 25  | 28   | 28   | 18   |
| 200       | 3.7    | 8  | 11  | 21  | 33  | 37   | 37   | 24   |
| 225       | 0.9    | 2  | 3   | 6   | 8   | 9    | 9    | 6    |
| 225       | 1.8    | 4  | 6   | 11  | 17  | 19   | 19   | 12   |
| 225       | 2.7    | 6  | 8   | 17  | 25  | 28   | 27   | 17   |
| 225       | 3.7    | 8  | 11  | 22  | 33  | 37   | 36   | 22   |
| 250       | 0.9    | 2  | 3   | 6   | 8   | 9    | 9    | 5    |
| 250       | 1.8    | 4  | 5   | 11  | 16  | 18   | 17   | 11   |
| 250       | 2.7    | 6  | 8   | 17  | 24  | 27   | 26   | 16   |
| 250       | 3.7    | 8  | 10  | 22  | 32  | 36   | 34   | 21   |
| 300       | 0.9    | 2  | 2   | 5   | 8   | 9    | 8    | 5    |
| 300       | 1.8    | 3  | 5   | 10  | 15  | 17   | 16   | 9    |
| 300       | 2.7    | 5  | 7   | 15  | 23  | 26   | 23   | 14   |
| 300       | 3.7    | 7  | 9   | 20  | 30  | 34   | 31   | 18   |
| 350       | 0.9    | 1  | 2   | 4   | 7   | 8    | 7    | 4    |
| 350       | 1.8    | 3  | 4   | 8   | 14  | 16   | 14   | 7    |
| 350       | 2.7    | 4  | 5   | 12  | 20  | 23   | 20   | 11   |
| 350       | 3.7    | 5  | 7   | 16  | 27  | 31   | 27   | 14   |
| 400       | 0.9    | 1  | 1   | 2   | 6   | 7    | 6    | 2    |
| 400       | 1.8    | 1  | 2   | 5   | 12  | 14   | 12   | 5    |
| 400       | 2.7    | 2  | 3   | 7   | 17  | 21   | 17   | 7    |
| 400       | 3.7    | 2  | 4   | 9   | 23  | 28   | 23   | 9    |

</details>

<a href="#">[Back to top]</a>

## End Reflection Loss (ERL)

`Function GetERL(TerminationType As String, freq As String, DuctArea As Double)`

End Reflection Loss (ERL) happens as sound waves in the low end of the frequency spectrum exit a duct into a room, some of that sound energy gets reflected back into the duct.

![frmERL.JPG](https://github.com/Moosevellous/Trace/blob/master/img/frmERL.JPG)

The formula for End Reflection Loss is given in the ASHRAE handbook, Chapter 48 _”Noise and Vibration Control”_:

`GetERL = -10*log10(1 + ((A1 * c0) / (f * dia * Pi)) ^ A2)`

There are two types of duct terminations defined in the handbook:

- Flush
- Free Space

The duct termination changes the coefficients A1 and A2, as follows:

|   | Flush | Free |
|---|---|---|
|A1 | 0.7 | 1 |
|A2 | 2 | 2 |

Note that the variable `freq` is converted to a value using the Trace function `freqStr2Num(freq)`

<a href="#">[Back to top]</a>

## Regenerated noise

TBC

<a href="#">[Back to top]</a>

## Elbow / Bend

`Function GetElbowLoss(fstr As String, W As Double, elbowShape As String, DuctLining As String, VaneType As String)`

![ElbowsDiagram.JPG](https://github.com/Moosevellous/Trace/blob/master/img/ElbowsDiagram.JPG)

<a href="#">[Back to top]</a>

## Duct Split

![frmDuctSplit.JPG](https://github.com/Moosevellous/Trace/blob/master/img/frmDuctSplit.JPG)

When sound traveling in a duct encounters a junction, the sound power contained in the main duct is distributed between the branches associated with the junction. The dominant component of this distribution is associated with the energy division between ducts which is determined by the ratio of cross-sectional areas. The following table lists some example values.

|  S<sub>Bi</sub>/∑S<sub>Bi</sub> | Attenuation, dB|     |  S<sub>Bi</sub>/∑S<sub>Bi</sub> | Attenuation, dB| 
|---|---|---|---|---|
| 1 | 0 | | 0.1 | 10 |
| 0.8 | 1 | | 0.08 | 11 |
| 0.63 | 2 | | 0.063 | 12 |
| 0.5 | 3 | | 0.05 | 13 |
| 0.4 | 4 | | 0.04 | 14 |
| 0.32 | 5 | | 0.032 | 15 |
| 0.25 | 6 | | 0.025 | 16 |
| 0.2 | 7 | | 0.02 | 17 |
| 0.16 | 8 | | 0.016 | 18 |
| 0.12 | 9 | | 0.012 | 19 |



<a href="#">[Back to top]</a>

## Silencer

Silencers are special ducts with perforated sound absorptive linings, containing elements to channel the air. These elements are known as 'splitters' or 'pods'. Silencers are designed to reduce noise travelling down ducts, but may also be used to reduce sound transmitted between spaces, also known as *crosstalk*.

![RectSilencer.png](https://github.com/Moosevellous/Trace/blob/master/img/RectSilencer.png) ![CircSilencer.png](https://github.com/Moosevellous/Trace/blob/master/img/CircSilencer.png) 


The splitters or pods reduce the cross-sectional area (open area) of the duct, thereby inducing a static pressure on the system. Silencers typically come in both rectangular and circular cross sections, varying lengths, and varying open face areas. A smaller open area results in a larger static pressure on the system, and vice versa. 

![SilencerCrossSection.png](https://github.com/Moosevellous/Trace/blob/master/img/SilencerCrossSection.png)

The `Silencer` function in **Trace** can either provide the insertion loss for a silencer given a known model code, or can test all silencer models to find those which meet a given noise target. All silencer data is taken from the Fantech silencer database. This data is stored in

- ...*Trace_directory*\DATA\Silencers.txt

This file contains a list of octave band insertion losses for a number of silencers, as well as the model number, length, and free area (percentage).
Refer to [https://www.fantech.com.au/attenuator.aspx](https://www.fantech.com.au/attenuator.aspx) for the default data set. Additional rows of data may be added to the text file from any source, provided it follows the same layout.

![frmSilencer.JPG](https://github.com/Moosevellous/Trace/blob/master/img/frmSilencer.JPG)

### Search by model number

In order to search for a known silencer model:
- Type the part of the model number which is  known (RS, RT, 15C etc...)
- Hit enter or click the 'Search' button. The list will then be searched for matching text strings.
- Select a model within the search results. The insertion loss, free area %, and the length are shown.
- Click 'Insert' to add the silencer to the spreadsheet.

### Solver

The solver function takes the following inputs:

`Function SolveForSilencer(SilRng As String, targetRng As String, NRGoal As Boolean, NoiseGoal As Double)`

In order to use the ‘find suitable silencer’ function:

- Define the 'silencer range' as any cell in the calculation row where the silencer is to be inserted.
- Set the 'target range' to any cell in the row where noise criteria has been calculated (usually the final line in the calculation).
- Select either the 'Overall dBA' or 'NR' to define the Noise Goal.
- Click 'Search'. The function will then search for a suitable silencer by testing the list of options against the Noise Goal.
- Select a model within the search results. The insertion loss, free area %, and the length are shown.
- Click 'Insert' to add the silencer to the spreadsheet.

## Acoustic Louvres
Inserts the transmission loss from louvres in text file:
- ...*Trace_directory*\Louvres.txt

![frmLouvres.JPG](https://github.com/Moosevellous/Trace/blob/master/img/frmLouvres.JPG)

The values are into the sheet, including a comment containing the length and open area of the louvre.

<a href="#">[Back to top]</a>

## Plenum

TBC

## Duct Breakout

`Function GetDuctBreakout(freq As String, H As Single, w As Single, L As Single, MaterialDensity As Single, DuctWallThickness As Single)`

This function uses the NEBB method to calculate sound breakout from a duct, based on the duct dimensions and duct wall properties.

![BreakoutDiagram.JPG](https://github.com/Moosevellous/Trace/blob/master/img/BreakoutDiagram.JPG)

For rectangular ducts, the transmission loss for breakout is divided into regions by frequency: a region where plane mode transmission within the duct is dominant; and a region where multimode transmission is dominant as shown here:

![BreakoutGraph.JPG](https://github.com/Moosevellous/Trace/blob/master/img/BreakoutGraph.JPG)

If plane mode predominates, TLout is:

`TLout = 10 * Application.WorksheetFunction.Log10((f * (SurfaceMass ^ 2)) / (w + H)) + 17`

While in multi-mode, TLout is:

`TLout = 20 * Application.WorksheetFunction.Log10(f * SurfaceMass) – 45`

However, TLout must be no greater than 45 dB:

`If TLout > 45 Then TLout = 45`

In addition, when the fundamental wall resonance is below the frequency range of interest or the minimum transmission loss is dependent on duct dimensions, minimum TLout is:

`TLoutMin = 10 * Application.WorksheetFunction.Log10(2 * L * 1000 * ((1 / w) + (1 / H)))`

## Duct Break-in

`Function GetDuctBreakIn(freq As String, H As Single, w As Single, L As Single, MaterialDensity As Single, DuctWallThickness As Single)`

Break-in is a phenomenon that covers the transmission of sound energy into a duct through the duct walls from the space outside the duct.

<img src="https://github.com/ianmichaelvillanueva/WikiHelp/blob/master/Breakin%20concept.png" width = 600>

The break-in transmission loss is divided in two regions separated by the frequency for the lowest acoustic cross-mode in the duct or the cutoff frequency.

If the frequency ≤ cutoff frequency, TLin is the larger value of the following equation:

`TLin_a = TLout - 4 - (10 * Application.WorksheetFunction.Log(a / b)) + (20 * Application.WorksheetFunction.Log(f / f1))`

`TLin_b = 10 * Application.WorksheetFunction.Log((L * 1000) * ((1 / a) + (1 / b)))`

In case, the frequency > cutoff frequency, TLin is:

`TLin1 = TLout - 3`

The sound power being transmitted from the exterior of the duct will depend on the type of sound field present in the space.

## Duct Directivity

`Function DuctDirLoss2(freq As String, angle As Double, diameter As Double)`

This function is based on [Directivity Loss  at Duct Termination](https://www.acoustics.asn.au/conference_proceedings/AASNZ2006/papers/p103.pdf) which used empirically measured data to determine directivity from cylindrical ducts of various sizes.

Sound emanating from a duct will vary according to frequency, duct diameter, and angle. Generally speaking as the angle from the normal line of the duct increases, the sound level decreases. The following figure shows how the angles are defined:

![DuctDirectivity](https://i.imgur.com/90hsAOG.jpg)

The values used in the function are shown in the following table:

<details>
<summary>
Directivity loss vs angle and frequency for various duct diameters
</summary>

| Diameter | Angle | 63  | 125 | 250 | 500 | 1000 | 2000 | 4000 | 8000 |
| -------- | ----- | --- | --- | --- | --- | ---- | ---- | ---- | ---- |
| 305      | 0     | 0   | 0   | 0   | 0   | 0    | 0    | 0    | 0    |
| 305      | 15    | 0   | 0   | 0   | 0   | 0    | 0    | -4   | -1   |
| 305      | 30    | 0   | 0   | 0   | -1  | -2   | 0    | -6   | -3   |
| 305      | 45    | -1  | -1  | -1  | -2  | -4   | -4   | -10  | -8   |
| 305      | 50    | -1  | -2  | -2  | -3  | -7   | -8   | -13  | -12  |
| 305      | 75    | 0   | -1  | -2  | -4  | -9   | -11  | -15  | -15  |
| 305      | 90    | -2  | -3  | -4  | -6  | -12  | -16  | -22  | -23  |
| 305      | 105   | -1  | -2  | -4  | -6  | -13  | -19  | -26  | -28  |
| 305      | 120   | -3  | -4  | -6  | -9  | -16  | -22  | -30  | -31  |
| 305      | 135   | -2  | -3  | -5  | -8  | -15  | -22  | -30  | -32  |
| 305      | 150   | -3  | -4  | -6  | -8  | -17  | -22  | -31  | -31  |
| 305      | 165   | -5  | -5  | -7  | -10 | -18  | -24  | -33  | -34  |
| 610      | 0     | 0   | 0   | 0   | 0   | 0    | 0    | 0    | 0    |
| 610      | -15   | -1  | 0   | -1  | -1  | -2   | -5   | -6   | -6   |
| 610      | 30    | -1  | 0   | -1  | -3  | -5   | -5   | -8   | -9   |
| 610      | 45    | -2  | -1  | -2  | -6  | -8   | -10  | -11  | -12  |
| 610      | 50    | -2  | -1  | -4  | -8  | -10  | -13  | -15  | -18  |
| 610      | 75    | -2  | -2  | -6  | -10 | -14  | -19  | -22  | -25  |
| 610      | 90    | -2  | -3  | -7  | -12 | -16  | -22  | -27  | -31  |
| 610      | 105   | -2  | -3  | -7  | -13 | -18  | -24  | -29  | -33  |
| 610      | 120   | -3  | -3  | -9  | -14 | -19  | -24  | -31  | -36  |
| 610      | 135   | -5  | -3  | -10 | -14 | -19  | -26  | -32  | -36  |
| 610      | 150   | -5  | -4  | -10 | -14 | -20  | -27  | -34  | -38  |
| 610      | 165   | -5  | -4  | -10 | -15 | -20  | -28  | -34  | -39  |
| 914      |   0    |0     |0     |0     |0     |0      |0      |0      |0      |
| 914      |    15   |0     |-1     |-1     |-1     |-3      |-1      |-1      |-3      |
| 914      |     30  |0     |-2    |-2     |-3     |-6      |-7      |-2      |-7      |
| 914      |    45   |0     |-2     |-4     |-4     |-8      |-12      |-7      |-13      |
| 914        |  50     |0     |-3     |-7     |-8     |-11      |-14      |-11      |      -19|
| 914         |  75     |-1     |-3     |-9     |-11     |-14      |-18      |-15      |-24      |
| 914         |90       |-2     |-5     |-12     |-14     |-18      | -22     |-22      |  -31    |
| 914         |105       |-4     |-6     |-14     |-16     |-20      |-23      |-25      |-34      |
| 914         |120       |-4     |-6     |-14     |-16     |-20      |-23      |-25      |-34      |
| 914         |135       |-5     |-9     |-17     |-19     |-20      |-25      |-27      |-36      |
| 914         |150       |-5     |-10     |-20     |-20     |-20      |-26      |-28      |-37      |
| 914         |165       |-6     |-11     |-20     |-20     |-22      |-27      |-29      |-38      |

</details>

<a href="#">[Back to top]</a>

# Room Loss
## Classic
`Function GetRoomLoss(fstr As String, L As Double, W As Double, H As Double, roomType As String)`

**Values for alpha**

| Room Type | 63Hz | 125Hz | 250Hz | 500Hz | 1kHz | 2kHz | 4kHz |
|---|---|---|---|---|---|---|---|
| Live | 0.2 |  0.18 |  0.14 |  0.11 |  0.1 |  0.1 |  0.1 |  0.1 |  0.1 | 
| Av. Live   | 0.19 |  0.18 |  0.17 |  0.14 |  0.15 |  0.15 |  0.14 |  0.13 |  0.12 | 
| Average | 0.2 |  0.18 |  0.19 |  0.19 |  0.2 |  0.23 |  0.22 |  0.21 |  0.2 | 
| Av. Dead | 0.21 |  0.2 |  0.23 |  0.24 |  0.25 |  0.28 |  0.27 |  0.26 |  0.25 | 
| Dead | 0.22 |  0.2 |  0.28 |  0.3 |  0.4 |  0.47 |  0.45 |  0.44 |  0.45 | 

`alpha_av = ((L * W * alpha(bandIndex) * 2) + (L * H * alpha(bandIndex) * 2) + (W * H * alpha(bandIndex) * 2)) / S_total`

`Rc = (S_total * alpha(bandIndex)) / (1 - alpha_av)`

`GetRoomLoss = 10 * Application.WorksheetFunction.Log10(4 / Rc)`

<a href="#">[Back to top]</a>

## RT method

`Function GetRoomLossRT(fstr As String, L As Double, W As Double, H As Double, RT_Type As String)`

**Values for alpha**

| Room Type | 31.5Hz | 63Hz | 125Hz | 250Hz | 500Hz | 1kHz | 2kHz | 4kHz | 8Khz |
|---|---|---|---|---|---|---|---|---|---|
| <0.2sec | 0 |  0 |  0.21 |  0.277 |  0.331 |  0.385 |  0.435 |  0.446 |  0 | 
| 0.2 to 0.5sec | 0 |  0 |  0.125 |  0.138 |  0.183 |  0.233 |  0.288 |  0.296 |  0 | 
| 0.5 to 1sec | 0 |  0 |  0.109 |  0.112 |  0.137 |  0.18 |  0.214 |  0.225 |  0 | 
| 1 to 1.5sec | 0 |  0 |  0.057 |  0.056 |  0.058 |  0.069 |  0.08 |  0.082 |  0 | 
| 1.5 to 2sec | 0 |  0 |  0.053 |  0.053 |  0.06 |  0.08 |  0.095 |  0.1 |  0 | 
| >2sec | 0 |  0 |  0.063 |  0.052 |  0.036 |  0.041 |  0.035 |  0.04 |  0 | 

`alpha_av = ((L * W * alpha(bandIndex) * 2) + (L * H * alpha(bandIndex) * 2) + (W * H * alpha(bandIndex) * 2)) / S_total`

`Rc = (S_total * alpha(bandIndex)) / (1 - alpha_av)`

`GetRoomLoss = 10 * Application.WorksheetFunction.Log10(4 / Rc)`

<a href="#">[Back to top]</a>

## Room constant


`GetRoomLoss = 10 * Application.WorksheetFunction.Log10(4 / {Row Reference})`

<a href="#">[Back to top]</a>

## Direct / Reverberant Sum

* Scans rows above until it finds a blank line
* Sums all rows to that point and applies a distance attenuation (point source, 1m) for the Direct Field
* Sums the same rows and applies a Room Loss (Classic method) for the Reverberant Field
* Logarithmically sums the paths to that point (SPLSUM)
* Applies Styles


<a href="#">[Back to top]</a>


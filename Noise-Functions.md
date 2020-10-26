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


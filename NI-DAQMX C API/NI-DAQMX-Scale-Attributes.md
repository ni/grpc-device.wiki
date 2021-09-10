# Scale Attributes

See [how to get and set attributes](https://github.com/ni/grpc-device/wiki/NI-DAQMX-Getting-And-Setting-Attributes).

  - [**DAQmx\_Scale\_Descr**](#DAQmx_Scale_Descr)
  - [**DAQmx\_Scale\_ScaledUnits**](#DAQmx_Scale_ScaledUnits)
  - [**DAQmx\_Scale\_PreScaledUnits**](#DAQmx_Scale_PreScaledUnits)
  - [**DAQmx\_Scale\_Type**](#DAQmx_Scale_Type)
  - [**Linear**](#linear)
    - [**DAQmx\_Scale\_Lin\_Slope**](#DAQmx_Scale_Lin_Slope)
    - [**DAQmx\_Scale\_Lin\_YIntercept**](#DAQmx_Scale_Lin_YIntercept)
  - [**Map**](#map)
    - [**DAQmx\_Scale\_Map\_ScaledMax**](#DAQmx_Scale_Map_ScaledMax)
    - [**DAQmx\_Scale\_Map\_PreScaledMax**](#DAQmx_Scale_Map_PreScaledMax)
    - [**DAQmx\_Scale\_Map\_ScaledMin**](#DAQmx_Scale_Map_ScaledMin)
    - [**DAQmx\_Scale\_Map\_PreScaledMin**](#DAQmx_Scale_Map_PreScaledMin)
  - [**Polynomial**](#polynomial)
    - [**DAQmx\_Scale\_Poly\_ForwardCoeff**](#DAQmx_Scale_Poly_ForwardCoeff)
    - [**DAQmx\_Scale\_Poly\_ReverseCoeff**](#DAQmx_Scale_Poly_ReverseCoeff)
  - [**Table**](#table)
    - [**DAQmx\_Scale\_Table\_ScaledVals**](#DAQmx_Scale_Table_ScaledVals)
    - [**DAQmx\_Scale\_Table\_PreScaledVals**](#DAQmx_Scale_Table_PreScaledVals)
# **DAQmx\_Scale\_Descr**

|**Data Type**:|char\*|
| :- | :- |
|**Description**:|Specifies a description for the scale.|

You can get/set this attribute using: 
`  `DAQmxGetScaleAttribute
`  `DAQmxSetScaleAttribute
# **DAQmx\_Scale\_ScaledUnits**

|**Data Type**:|char\*|
| :- | :- |
|**Description**:|Specifies the units to use for scaled values. You can use an arbitrary string.|

You can get/set this attribute using: 
`  `DAQmxGetScaleAttribute
`  `DAQmxSetScaleAttribute
# **DAQmx\_Scale\_PreScaledUnits**

|**Data Type**:|int32|
| :- | :- |
|**Description**:|Specifies the units of the values that you want to scale.|

**Valid values**

|DAQmx\_Val\_Volts|10348|Volts.|
| :- | :- | :- |
|DAQmx\_Val\_Amps|10342|Amperes.|
|DAQmx\_Val\_DegF|10144|Degrees Fahrenheit.|
|DAQmx\_Val\_DegC|10143|Degrees Celsius.|
|DAQmx\_Val\_DegR|10145|Degrees Rankine.|
|DAQmx\_Val\_Kelvins|10325|Kelvins.|
|DAQmx\_Val\_Strain|10299|Strain.|
|DAQmx\_Val\_Ohms|10384|Ohms.|
|DAQmx\_Val\_Hz|10373|Hertz.|
|DAQmx\_Val\_Seconds|10364|Seconds.|
|DAQmx\_Val\_Meters|10219|Meters.|
|DAQmx\_Val\_Inches|10379|Inches.|
|DAQmx\_Val\_Degrees|10146|Degrees.|
|DAQmx\_Val\_Radians|10273|Radians.|
|DAQmx\_Val\_Ticks|10304|Ticks.|
|DAQmx\_Val\_RPM|16080|Revolutions per minute.|
|DAQmx\_Val\_RadiansPerSecond|16081|Radians per second.|
|DAQmx\_Val\_DegreesPerSecond|16082|Degrees per second.|
|DAQmx\_Val\_g|10186|1 g is approximately equal to 9.81 m/s/s.|
|DAQmx\_Val\_MetersPerSecondSquared|12470|Meters per second per second.|
|DAQmx\_Val\_InchesPerSecondSquared|12471|Inches per second per second.|
|DAQmx\_Val\_MetersPerSecond|15959|Meters per second.|
|DAQmx\_Val\_InchesPerSecond|15960|Inches per second.|
|DAQmx\_Val\_Pascals|10081|Pascals.|
|DAQmx\_Val\_Newtons|15875|Newtons.|
|DAQmx\_Val\_Pounds|15876|Pounds.|
|DAQmx\_Val\_KilogramForce|15877|Kilograms-force.|
|DAQmx\_Val\_PoundsPerSquareInch|15879|Pounds per square inch.|
|DAQmx\_Val\_Bar|15880|Bar.|
|DAQmx\_Val\_NewtonMeters|15881|Newton meters.|
|DAQmx\_Val\_InchOunces|15882|Ounce-inches.|
|DAQmx\_Val\_InchPounds|15883|Pound-inches.|
|DAQmx\_Val\_FootPounds|15884|Pound-feet.|
|DAQmx\_Val\_VoltsPerVolt|15896|Volts per volt.|
|DAQmx\_Val\_mVoltsPerVolt|15897|Millivolts per volt.|
|DAQmx\_Val\_Coulombs|16102|Coulombs.|
|DAQmx\_Val\_PicoCoulombs|16103|PicoCoulombs.|
|DAQmx\_Val\_FromTEDS|12516|Units defined by TEDS information associated with the channel.|

You can get/set this attribute using: 
`  `DAQmxGetScaleAttribute
`  `DAQmxSetScaleAttribute
# **DAQmx\_Scale\_Type**

|**Data Type**:|int32|
| :- | :- |
|**Description**:|Indicates the method or equation form that the custom scale uses.|
|**Restrictions**:|Not Settable|

**Valid values**

|DAQmx\_Val\_Linear|10447|Scale values by using the equation y=mx+b, where x is a prescaled value and y is a scaled value.|
| :- | :- | :- |
|DAQmx\_Val\_MapRanges|10448|Scale values proportionally from a range of pre-scaled values to a range of scaled values.|
|DAQmx\_Val\_Polynomial|10449|Scale values by using an Nth order polynomial equation.|
|DAQmx\_Val\_Table|10450|Map an array of pre-scaled values to an array of corresponding scaled values, with all other values scaled proportionally.|

You can get this attribute using: 
`  `DAQmxGetScaleAttribute
# Linear

# **DAQmx\_Scale\_Lin\_Slope**

|**Data Type**:|float64|
| :- | :- |
|**Description**:|Specifies the slope, m, in the equation y=mx+b.|

You can get/set this attribute using: 
`  `DAQmxGetScaleAttribute
`  `DAQmxSetScaleAttribute
# **DAQmx\_Scale\_Lin\_YIntercept**

|**Data Type**:|float64|
| :- | :- |
|**Description**:|Specifies the y-intercept, b, in the equation y=mx+b.|

You can get/set this attribute using: 
`  `DAQmxGetScaleAttribute
`  `DAQmxSetScaleAttribute
# Map

# **DAQmx\_Scale\_Map\_ScaledMax**

|**Data Type**:|float64|
| :- | :- |
|**Description**:|Specifies the largest value in the range of scaled values. NI-DAQmx maps this value to [DAQmx_Scale_Map_PreScaledMax](#chmtopic850). Reads coerce samples that are larger than this value to match this value. Writes generate errors for samples that are larger than this value.|

You can get/set this attribute using: 
`  `DAQmxGetScaleAttribute
`  `DAQmxSetScaleAttribute
# **DAQmx\_Scale\_Map\_PreScaledMax**

|**Data Type**:|float64|
| :- | :- |
|**Description**:|Specifies the largest value in the range of pre-scaled values. NI-DAQmx maps this value to [DAQmx_Scale_Map_ScaledMax](#chmtopic849).|

You can get/set this attribute using: 
`  `DAQmxGetScaleAttribute
`  `DAQmxSetScaleAttribute
# **DAQmx\_Scale\_Map\_ScaledMin**

|**Data Type**:|float64|
| :- | :- |
|**Description**:|Specifies the smallest value in the range of scaled values. NI-DAQmx maps this value to [DAQmx_Scale_Map_PreScaledMin](#chmtopic852). Reads coerce samples that are smaller than this value to match this value. Writes generate errors for samples that are smaller than this value.|

You can get/set this attribute using: 
`  `DAQmxGetScaleAttribute
`  `DAQmxSetScaleAttribute
# **DAQmx\_Scale\_Map\_PreScaledMin**

|**Data Type**:|float64|
| :- | :- |
|**Description**:|Specifies the smallest value in the range of pre-scaled values. NI-DAQmx maps this value to [DAQmx_Scale_Map_ScaledMin](#chmtopic851).|

You can get/set this attribute using: 
`  `DAQmxGetScaleAttribute
`  `DAQmxSetScaleAttribute
# Polynomial

# **DAQmx\_Scale\_Poly\_ForwardCoeff**

|**Data Type**:|float64\*|
| :- | :- |
|**Description**:|Specifies an array of coefficients for the polynomial that converts pre-scaled values to scaled values. Each element of the array corresponds to a term of the equation. For example, if index three of the array is 9, the fourth term of the equation is 9x^3.|

You can get/set this attribute using: 
`  `DAQmxGetScaleAttribute
`  `DAQmxSetScaleAttribute
# **DAQmx\_Scale\_Poly\_ReverseCoeff**

|**Data Type**:|float64\*|
| :- | :- |
|**Description**:|Specifies an array of coefficients for the polynomial that converts scaled values to pre-scaled values. Each element of the array corresponds to a term of the equation. For example, if index three of the array is 9, the fourth term of the equation is 9y^3.|

You can get/set this attribute using: 
`  `DAQmxGetScaleAttribute
`  `DAQmxSetScaleAttribute
# Table

# **DAQmx\_Scale\_Table\_ScaledVals**

|**Data Type**:|float64\*|
| :- | :- |
|**Description**:|Specifies an array of scaled values. These values map directly to the values in [DAQmx_Scale_Table_PreScaledVals](#chmtopic856).|

You can get/set this attribute using: 
`  `DAQmxGetScaleAttribute
`  `DAQmxSetScaleAttribute
# **DAQmx\_Scale\_Table\_PreScaledVals**

|**Data Type**:|float64\*|
| :- | :- |
|**Description**:|Specifies an array of pre-scaled values. These values map directly to the values in [DAQmx_Scale_Table_ScaledVals](#chmtopic855).|

You can get/set this attribute using: 
`  `DAQmxGetScaleAttribute
`  `DAQmxSetScaleAttribute

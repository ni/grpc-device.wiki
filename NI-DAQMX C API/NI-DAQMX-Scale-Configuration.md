# Scale Configuration
  - [**DAQmxCalculateReversePolyCoeff**](#DAQmxCalculateReversePolyCoeff)
  - [**DAQmxCreateLinScale**](#DAQmxCreateLinScale)
  - [**DAQmxCreateMapScale**](#DAQmxCreateMapScale)
  - [**DAQmxCreatePolynomialScale**](#DAQmxCreatePolynomialScale)
  - [**DAQmxCreateTableScale**](#DAQmxCreateTableScale)
# **DAQmxCalculateReversePolyCoeff**
int32 DAQmxCalculateReversePolyCoeff (float64 forwardCoeffs[], uInt32 numForwardCoeffsIn, float64 minValX, float64 maxValX, int32 numPointsToCompute, int32 reversePolyOrder, float64 reverseCoeffs[]);
## **Purpose**
Computes a set of coefficients for a polynomial that approximates the inverse of the polynomial with the coefficients you specify with **forwardCoeffs**. The function generates a table of *x* versus *y* values over the range of *x*. The function then finds a polynomial fit, using the least squares method to compute a polynomial that computes an *x* given a *y*.
## **Parameters**

|*Input*|||
| :- | :- | :- |
|**Name**|**Type**|**Description**|
|**forwardCoeffs**|float64 []|The array of the forward coefficients for the polynomial that computes *y* given a value of *x*. Each element of the array corresponds to a term of the equation. For example, if index 3 of the array is 9, the fourth term of the equation is 9x3.|
|**numForwardCoeffsIn**|uInt32|The number of elements in **forwardCoeff**.|
|**minValX**|float64|The minimum value of *x* for which you use the polynomial. This is the smallest value of *x* for which the function generates a *y* value in the table. |
|**maxValX**|float64|The maximum value of *x* for which you use the polynomial. This is the largest value of *x* for which the function generates a *y* value in the table. |
|**numPointsToCompute**|int32|The number of points in the table of *x* versus *y* values. The function spaces the values evenly between **minValX** and **maxValX**.|
|**reversePolyOrder**|int32|The order of the reverse polynomial to compute. For example, an input of 3 indicates a 3rd order polynomial. An input of -1 indicates to compute a reverse polynomial of the same order as the forward polynomial.|
|*Output*|||
|**reverseCoeffs**|float64 []|The array of the reverse coefficients of the polynomial. Each element of the array corresponds to a term of the equation. For example, if index 3 of the array is 9, the fourth term of the equation is 9y3.<br>**reverseCoeffs** will be one greater than what you passed for **reversePolyOrder**. If you pass -1 for **reversePolyOrder**, the array must be the size of **forwardCoeffs**. Otherwise, the behavior is undefined.|
## **Return Value**

|**Name**|**Type**|**Description**|
| :- | :- | :- |
|**status**|int32|The error code returned by the function in the event of an error or warning. A value of 0 indicates success. A positive value indicates a warning. A negative value indicates an error.|

# **DAQmxCreateLinScale**
int32 DAQmxCreateLinScale (const char name[], float64 slope, float64 yIntercept, int32 preScaledUnits, const char scaledUnits[]);
## **Purpose**
Creates and configures a scale that uses the equation *y=mx+b*, where *x* is the prescaled value and *y* is the scaled value. The equation is identical for input and output. If your equation is in the form *x=my+b*, you must first solve for *y* in terms of *x*.
## **Parameters**

|*Input*|||
| :- | :- | :- |
|**Name**|**Type**|**Description**|
|**name**|const char []|Identifies the custom scale for later use, such as when you create channels.|
|**slope**|float64|The slope, *m*, in the equation.|
|**yIntercept**|float64|The y-intercept, *b*, in the equation.|
|**preScaledUnits**|int32|The units of the values to scale. |

|**Value**||**Description**|
| :- | :-: | :- |
|DAQmx\_Val\_Volts||volts|
|DAQmx\_Val\_Amps||amperes|
|DAQmx\_Val\_DegF||degrees Fahrenheit|
|DAQmx\_Val\_DegC||degrees Celsius|
|DAQmx\_Val\_DegR||degrees Rankine|
|DAQmx\_Val\_Kelvins||kelvins|
|DAQmx\_Val\_Strain||strain|
|DAQmx\_Val\_Ohms||ohms|
|DAQmx\_Val\_Hz||hertz|
|DAQmx\_Val\_Seconds||seconds|
|DAQmx\_Val\_Meters||meters|
|DAQmx\_Val\_Inches||inches|
|DAQmx\_Val\_Degrees||degrees|
|DAQmx\_Val\_Radians||radians|
|DAQmx\_Val\_g||G. 1 g is approximately equal to 9.81 m/s2.|
|DAQmx\_Val\_MetersPerSecondSquared||meters per second per second|
|DAQmx\_Val\_Newtons||newtons|
|DAQmx\_Val\_Pounds||pounds|
|DAQmx\_Val\_KilogramForce||kilograms-force|
|DAQmx\_Val\_Newtons||newtons|
|DAQmx\_Val\_Pounds||pounds|
|DAQmx\_Val\_PoundsPerSquareInch||pounds per square inch|
|DAQmx\_Val\_Bar||bar|
|DAQmx\_Val\_Pascals||pascals|
|DAQmx\_Val\_VoltsPerVolt||volts per volt|
|DAQmx\_Val\_mVoltsPerVolt||millivolts per volt|
|DAQmx\_Val\_NewtonMeters||newton meters|
|DAQmx\_Val\_InchOunces||ounce-inches|
|DAQmx\_Val\_InchPounds||pound-inches|
|DAQmx\_Val\_FootPounds||pound-feet|
|DAQmx\_Val\_Strain||strain|
|DAQmx\_Val\_FromTEDS||Units defined by TEDS information associated with the channel.|

||||
| :- | :- | :- |
|**scaledUnits**|const char []|The units you want to use for the scaled value. You can use an arbitrary value.|
## **Return Value**

|**Name**|**Type**|**Description**|
| :- | :- | :- |
|**status**|int32|The error code returned by the function in the event of an error or warning. A value of 0 indicates success. A positive value indicates a warning. A negative value indicates an error.|

# **DAQmxCreateMapScale**
int32 DAQmxCreateMapScale (const char name[], float64 prescaledMin, float64 prescaledMax, float64 scaledMin, float64 scaledMax, int32 preScaledUnits, const char scaledUnits[]);
## **Purpose**
Creates and configures a scale that scales values proportionally from a range of prescaled values to a range of scaled values.
## **Parameters**

|*Input*|||
| :- | :- | :- |
|**Name**|**Type**|**Description**|
|**name**|const char []|Identifies the custom scale for later use, such as when you create channels.|
|**prescaledMin**|float64|The smallest value in the range of prescaled values. NI-DAQmx maps this value to **scaledMin**.|
|**prescaledMax**|float64|The largest value in the range of prescaled values. NI-DAQmx maps this value to **scaledMax**.|
|**scaledMin**|float64|The smallest value in the range of scaled values. NI-DAQmx maps this value to **prescaledMin**. Read operations clip samples that are smaller than this value. Write operations generate errors for samples that are smaller than this value.|
|**scaledMax**|float64|The largest value in the range of scaled values. NI-DAQmx maps this value to **prescaledMax**. Read operations clip samples that are larger than this value. Write operations generate errors for samples that are larger than this value. |
|**preScaledUnits**|int32|The units of the values to scale. |

|**Value**||**Description**|
| :- | :-: | :- |
|DAQmx\_Val\_Volts||volts|
|DAQmx\_Val\_Amps||amperes|
|DAQmx\_Val\_DegF||degrees Fahrenheit|
|DAQmx\_Val\_DegC||degrees Celsius|
|DAQmx\_Val\_DegR||degrees Rankine|
|DAQmx\_Val\_Kelvins||kelvins|
|DAQmx\_Val\_Strain||strain|
|DAQmx\_Val\_Ohms||ohms|
|DAQmx\_Val\_Hz||hertz|
|DAQmx\_Val\_Seconds||seconds|
|DAQmx\_Val\_Meters||meters|
|DAQmx\_Val\_Inches||inches|
|DAQmx\_Val\_Degrees||degrees|
|DAQmx\_Val\_Radians||radians|
|DAQmx\_Val\_g||G. 1 g is approximately equal to 9.81 m/s2.|
|DAQmx\_Val\_MetersPerSecondSquared||meters per second per second|
|DAQmx\_Val\_Newtons||newtons|
|DAQmx\_Val\_Pounds||pounds|
|DAQmx\_Val\_KilogramForce||kilograms-force|
|DAQmx\_Val\_Newtons||newtons|
|DAQmx\_Val\_Pounds||pounds|
|DAQmx\_Val\_PoundsPerSquareInch||pounds per square inch|
|DAQmx\_Val\_Bar||bar|
|DAQmx\_Val\_Pascals||pascals|
|DAQmx\_Val\_VoltsPerVolt||volts per volt|
|DAQmx\_Val\_mVoltsPerVolt||millivolts per volt|
|DAQmx\_Val\_NewtonMeters||newton meters|
|DAQmx\_Val\_InchOunces||ounce-inches|
|DAQmx\_Val\_InchPounds||pound-inches|
|DAQmx\_Val\_FootPounds||pound-feet|
|DAQmx\_Val\_Strain||strain|
|DAQmx\_Val\_FromTEDS||Units defined by TEDS information associated with the channel.|

||||
| :- | :- | :- |
|**scaledUnits**|const char []|The units you want to use for the scaled value. You can use an arbitrary value.|
## **Return Value**

|**Name**|**Type**|**Description**|
| :- | :- | :- |
|**status**|int32|The error code returned by the function in the event of an error or warning. A value of 0 indicates success. A positive value indicates a warning. A negative value indicates an error.|

# **DAQmxCreatePolynomialScale**
int32 DAQmxCreatePolynomialScale (const char name[], float64 forwardCoeffs[], uInt32 numForwardCoeffsIn, float64 reverseCoeffs[], uInt32 numReverseCoeffsIn, int32 preScaledUnits, const char scaledUnits[]);
## **Purpose**
Creates and configures a scale that uses an *n*th order polynomial equation. NI-DAQmx requires both a polynomial to convert prescaled values to scaled values (forward) and a polynomial to convert scaled values to prescaled values (reverse). If you know only one set of coefficients, use [DAQmxCalculateReversePolyCoeff](#chmtopic159) to generate the other set.
## **Parameters**

|*Input*|||
| :- | :- | :- |
|**Name**|**Type**|**Description**|
|**name**|const char []|Identifies the custom scale for later use, such as when you create channels.|
|**forwardCoeffs**|float64 []|An array of coefficients for the polynomial that converts prescaled values to scaled values. Each element of the array corresponds to a term of the equation. For example, if index 3 of the array is 9, the fourth term of the equation is 9x3.|
|**numForwardCoeffsIn**|uInt32|The number of elements in **forwardCoeff**.|
|**reverseCoeffs**|float64 []|An array of coefficients for the polynomial that converts scaled values to prescaled values. Each element of the array corresponds to a term of the equation. For example, if index 3 of the array is 9, the fourth term of the equation is 9y3.|
|**numReverseCoeffsIn**|uInt32|The number of elements in **reverseCoeff**.|
|**preScaledUnits**|int32|The units of the values to scale. |

|**Value**||**Description**|
| :- | :-: | :- |
|DAQmx\_Val\_Volts||volts|
|DAQmx\_Val\_Amps||amperes|
|DAQmx\_Val\_DegF||degrees Fahrenheit|
|DAQmx\_Val\_DegC||degrees Celsius|
|DAQmx\_Val\_DegR||degrees Rankine|
|DAQmx\_Val\_Kelvins||kelvins|
|DAQmx\_Val\_Strain||strain|
|DAQmx\_Val\_Ohms||ohms|
|DAQmx\_Val\_Hz||hertz|
|DAQmx\_Val\_Seconds||seconds|
|DAQmx\_Val\_Meters||meters|
|DAQmx\_Val\_Inches||inches|
|DAQmx\_Val\_Degrees||degrees|
|DAQmx\_Val\_Radians||radians|
|DAQmx\_Val\_g||G. 1 g is approximately equal to 9.81 m/s2.|
|DAQmx\_Val\_MetersPerSecondSquared||meters per second per second|
|DAQmx\_Val\_Newtons||newtons|
|DAQmx\_Val\_Pounds||pounds|
|DAQmx\_Val\_KilogramForce||kilograms-force|
|DAQmx\_Val\_Newtons||newtons|
|DAQmx\_Val\_Pounds||pounds|
|DAQmx\_Val\_PoundsPerSquareInch||pounds per square inch|
|DAQmx\_Val\_Bar||bar|
|DAQmx\_Val\_Pascals||pascals|
|DAQmx\_Val\_VoltsPerVolt||volts per volt|
|DAQmx\_Val\_mVoltsPerVolt||millivolts per volt|
|DAQmx\_Val\_NewtonMeters||newton meters|
|DAQmx\_Val\_InchOunces||ounce-inches|
|DAQmx\_Val\_InchPounds||pound-inches|
|DAQmx\_Val\_FootPounds||pound-feet|
|DAQmx\_Val\_Strain||strain|
|DAQmx\_Val\_FromTEDS||Units defined by TEDS information associated with the channel.|

||||
| :- | :- | :- |
|**scaledUnits**|const char []|The units you want to use for the scaled value. You can use an arbitrary value.|
## **Return Value**

|**Name**|**Type**|**Description**|
| :- | :- | :- |
|**status**|int32|The error code returned by the function in the event of an error or warning. A value of 0 indicates success. A positive value indicates a warning. A negative value indicates an error.|

# **DAQmxCreateTableScale**
int32 DAQmxCreateTableScale (const char name[], float64 prescaledVals[], uInt32 numPrescaledValsIn, float64 scaledVals[], uInt32 numScaledValsIn, int32 preScaledUnits, const char scaledUnits[]);
## **Purpose**
Creates and configures a scale that maps an array of prescaled values to an array of corresponding scaled values. NI-DAQmx applies linear interpolation to values that fall between the values in the table. Read operations clip scaled samples that are outside the maximum and minimum scaled values found in the table. Write operations generate errors for samples that are outside the minimum and maximum scaled values found in the table.
## **Parameters**

|*Input*|||
| :- | :- | :- |
|**Name**|**Type**|**Description**|
|**name**|const char []|Identifies the custom scale for later use, such as when you create channels.|
|**prescaledVals**|float64 []|An array of prescaled values. These values map directly to the values in **scaledVals**.|
|**numPrescaledValsIn**|uInt32|The number of elements in **prescaledVals**.|
|**scaledVals**|float64 []|An array of scaled values. These values map directly to the values in **prescaledVals**.|
|**numScaledValsIn**|uInt32|The number of elements in **scaledVals**.|
|**preScaledUnits**|int32|The units of the values to scale. |

|**Value**||**Description**|
| :- | :-: | :- |
|DAQmx\_Val\_Volts||volts|
|DAQmx\_Val\_Amps||amperes|
|DAQmx\_Val\_DegF||degrees Fahrenheit|
|DAQmx\_Val\_DegC||degrees Celsius|
|DAQmx\_Val\_DegR||degrees Rankine|
|DAQmx\_Val\_Kelvins||kelvins|
|DAQmx\_Val\_Strain||strain|
|DAQmx\_Val\_Ohms||ohms|
|DAQmx\_Val\_Hz||hertz|
|DAQmx\_Val\_Seconds||seconds|
|DAQmx\_Val\_Meters||meters|
|DAQmx\_Val\_Inches||inches|
|DAQmx\_Val\_Degrees||degrees|
|DAQmx\_Val\_Radians||radians|
|DAQmx\_Val\_g||G. 1 g is approximately equal to 9.81 m/s2.|
|DAQmx\_Val\_MetersPerSecondSquared||meters per second per second|
|DAQmx\_Val\_Newtons||newtons|
|DAQmx\_Val\_Pounds||pounds|
|DAQmx\_Val\_KilogramForce||kilograms-force|
|DAQmx\_Val\_Newtons||newtons|
|DAQmx\_Val\_Pounds||pounds|
|DAQmx\_Val\_PoundsPerSquareInch||pounds per square inch|
|DAQmx\_Val\_Bar||bar|
|DAQmx\_Val\_Pascals||pascals|
|DAQmx\_Val\_VoltsPerVolt||volts per volt|
|DAQmx\_Val\_mVoltsPerVolt||millivolts per volt|
|DAQmx\_Val\_NewtonMeters||newton meters|
|DAQmx\_Val\_InchOunces||ounce-inches|
|DAQmx\_Val\_InchPounds||pound-inches|
|DAQmx\_Val\_FootPounds||pound-feet|
|DAQmx\_Val\_Strain||strain|
|DAQmx\_Val\_FromTEDS||Units defined by TEDS information associated with the channel.|

||||
| :- | :- | :- |
|**scaledUnits**|const char []|The units you want to use for the scaled value. You can use an arbitrary value.|
## **Return Value**

|**Name**|**Type**|**Description**|
| :- | :- | :- |
|**status**|int32|The error code returned by the function in the event of an error or warning. A value of 0 indicates success. A positive value indicates a warning. A negative value indicates an error.|


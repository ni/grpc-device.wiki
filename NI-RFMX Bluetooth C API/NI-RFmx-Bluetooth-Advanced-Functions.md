# Advanced Functions
  - [**RFmxBT\_AbortMeasurements**](#RFmxBT_AbortMeasurements)
  - [**RFmxBT\_AnalyzeIQ1Waveform**](#RFmxBT_AnalyzeIQ1Waveform)
  - [**RFmxBT\_AnalyzeIQ1WaveformSplit**](#RFmxBT_AnalyzeIQ1WaveformSplit)
  - [**RFmxBT\_CreateSignalConfiguration**](#RFmxBT_CreateSignalConfiguration)
  - [**RFmxBT\_CloneSignalConfiguration**](#RFmxBT_CloneSignalConfiguration)
  - [**RFmxBT\_DeleteSignalConfiguration**](#RFmxBT_DeleteSignalConfiguration)
  - [**RFmxBT\_GetAllNamedResultNames**](#RFmxBT_GetAllNamedResultNames)
  - [**RFmxBT\_ClearNamedResult**](#RFmxBT_ClearNamedResult)
  - [**RFmxBT\_ClearAllNamedResults**](#RFmxBT_ClearAllNamedResults)
# **RFmxBT\_AbortMeasurements**
int32 \_\_stdcall RFmxBT\_AbortMeasurements (niRFmxInstrHandle instrumentHandle, char selectorString[]);
## **Purpose**
Stops acquisition and measurements associated with signal instance that you specify in the **selectorString** parameter, which were previously initiated by the [RFmxBT_Initiate](javascript:LaunchMergedHelp\('rfmxbt.chm', 'rfmxbtcvi.chm', 'cviRFmxBT_Initiate.html'\)) or measurement read functions. Calling this function is optional, unless you want to stop a measurement before it is complete. This function executes even if there is an incoming error.
## **Parameters**

|*Input*|||
| :- | :- | :- |
|Name|Type|Description|
|instrumentHandle|niRFmxInstrHandle|Specifies the instrument session. The RFmx driver obtains this parameter from the RFmxBT_Initialize function.|
|selectorString|char[]|Specifies a selector string comprising of the signal name. If you do not specify the signal name, the default signal instance is used. <br>Examples:<br>""<br>"signal::sig1"<br>You can use the [RFmxBT_BuildSignalString](javascript:LaunchMergedHelp\('rfmxbt.chm', 'rfmxbtcvi.chm', 'cviRFmxBT_BuildSignalString.html'\)) function to build the selector string.|
## **Return Value**

|Name|Type|Description|
| :- | :- | :- |
|status|int32|Returns the status code of this operation. The status code either indicates success or describes an error or warning condition. Examine the status code from each call to an RFmx function to determine if an error has occurred.<br><br>To obtain a text description of the status code and additional information about the error condition, call the [RFmxBT_GetError](javascript:LaunchMergedHelp\('rfmxbt.chm', 'rfmxbtcvi.chm', 'cviRFmxBT_GetError.html'\)) function.<br><br>The general meaning of the status code is as follows:|

|**Value**|**Meaning**|
| :-: | :-: |
|0|Success|
|Positive Values|Warnings|
|Negative Values|Errors|

| :- | :- | :- |

# **RFmxBT\_AnalyzeIQ1Waveform**
int32 \_\_stdcall RFmxBT\_AnalyzeIQ1Waveform (niRFmxInstrHandle instrumentHandle, char selectorString[], char resultName[], float64 x0, float64 dx, NIComplexSingle IQ[], int32 arraySize, int32 reset, int64 reserved);
## **Purpose**
Performs the enabled measurements on the I/Q complex waveform that you specify in the **IQ** parameter. Call this function after you configure the signal and measurement attributes. You can fetch measurement results using the Fetch functions or result attributes in the attribute node. Use this function only if the Recommended Acquisition Type attribute value is either **IQ** or **IQorSpectral**.
## **Parameters**

|*Input*|||
| :- | :- | :- |
|Name|Type|Description|
|instrumentHandle|niRFmxInstrHandle|Specifies the instrument session. The RFmx driver obtains this parameter from the RFmxBT_Initialize function.|
|selectorString|char[]|Specifies the signal name and result name. The result name can either be specified through this input or the **resultName** parameter. If you do not specify the signal name, the default signal instance is used. If you do not specify the result name in this parameter, either the result name specified by the **resultName** parameter or the default result instance is used. <br>Example:<br>""<br>"signal::sig1"<br>"result::r1"<br>"signal::sig1/result::r1"<br>You can use the RFmxBT_BuildSignalString.|
|resultName|char[]|Specifies the name to be associated with measurement results. Provide a unique name, such as "r1" to enable fetching of multiple measurement results and traces. This input accepts the result name with or without the "result::" prefix. <br>Example:<br>""<br>"result::r1"<br>"r1"|
|x0|float64|Specifies the start time of the input **y** array. This value is expressed in seconds. |
|dx|float64|Specifies the time interval between the samples in the input **y** array. This value is expressed in seconds. The reciprocal of **dx** indicates the I/Q rate of the input signal.|
|IQ|NIComplexSingle[]|Specifies an array of complex-valued time domain data. The real and imaginary parts of this complex data array correspond to the in-phase (I) and quadrature-phase (Q) data, respectively. |
|arraySize|int32|Specifies the size of the array. Set the **arraySize** parameter to 0 to get the size of all the arrays in the **actualArraySize** parameter.|
|reset|int32|Resets measurement averaging. If you enable averaging, set this parameter to TRUE for the first record and FALSE for the subsequent records. |
|reserved|int64|Reserved for future use. Any value passed to this parameter will be ignored.|
## **Return Value**

|Name|Type|Description|
| :- | :- | :- |
|status|int32|Returns the status code of this operation. The status code either indicates success or describes an error or warning condition. Examine the status code from each call to an RFmx function to determine if an error has occurred.<br><br>To obtain a text description of the status code and additional information about the error condition, call the [RFmxBT_GetError](javascript:LaunchMergedHelp\('rfmxbt.chm', 'rfmxbtcvi.chm', 'cviRFmxBT_GetError.html'\)) function.<br><br>The general meaning of the status code is as follows:|

|**Value**|**Meaning**|
| :-: | :-: |
|0|Success|
|Positive Values|Warnings|
|Negative Values|Errors|

| :- | :- | :- |

# **RFmxBT\_AnalyzeIQ1WaveformSplit**
int32 \_\_stdcall RFmxBT\_AnalyzeIQ1WaveformSplit (niRFmxInstrHandle instrumentHandle, char selectorString[], char resultName[], float64 x0, float64 dx, float32 I[], float32 Q[], int32 arraySize, int32 reset, int64 reserved);
## **Purpose**
Performs the enabled measurements on the I/Q complex waveform that you specify in I and Q parameter. Call this function after you configure the signal and measurement attributes. You can fetch measurement results using the Fetch functions or result attributes. Use this function only if the Recommended Acquisition Type attribute value is either IQ or IQorSpectral.
When using the Analysis-Only mode in RFmxBT, the RFmx driver ignores the RFmx hardware settings such as reference level and attenuation. The only RF hardware settings that are not ignored are the center frequency and trigger type, since it is needed for spectral measurement traces as well as some measurements such as ModAcc, ACP, and SEM. 
## **Parameters**

|*Input*|||
| :- | :- | :- |
|Name|Type|Description|
|instrumentHandle|niRFmxInstrHandle|Specifies the instrument session. The RFmx driver obtains this parameter from the RFmxBT_Initialize function.|
|selectorString|char[]|>Specifies a selector string comprising of the signal name and result name. The result name can either be specified through this input or the **resultName** parameter. If you do not specify the signal name, the default signal instance is used. If you do not specify the result name in this input, either the result name specified by **resultName** parameter or the default result instance is used. <br>Example:<br>"signal::sig1"<br>"result::r1"<br>"signal::sig1/result::r1"<br>You can use the [RFmxBT_BuildSignalString](javascript:LaunchMergedHelp\('RFmxBT.chm', 'RFmxBTcvi.chm', 'cviRFmxBT_BuildSignalString.html'\)) function to build the selector string.|
|resultName|char[]|Specifies the name to be associated with measurement results. Provide a unique name, such as "r1" to enable fetching of multiple measurement results and traces. This input accepts the result name with or without the "result::" prefix. <br>Example:<br>"result::r1"<br>"r1"|
|x0|float64|Specifies the start time of the input Y array. This value is expressed in seconds. |
|dx|float64|Specifies the time interval between the samples in the input Y array. This value is expressed in seconds. The reciprocal of dx indicates the I/Q rate of the input signal. |
|I|float32[]|Specifies an array of the real part of complex-valued time domain data. This array corresponds to the in-phase (I) data.|
|Q|float32[]|Specifies an array of the imaginary part of complex-valued time domain data. This array corresponds to the quadrature-phase (Q) data.|
|arraySize|int32|Specifies the size of the array.|
|reset|int32|Resets measurement averaging. If you enable averaging, set this parameter to TRUE for first record and FALSE for subsequent records. |
|reserved|int64|Reserved for future use. Any value passed to this parameter will be ignored. |
## **Return Value**

|Name|Type|Description|
| :- | :- | :- |
|status|int32|Returns the status code of this operation. The status code either indicates success or describes an error or warning condition. Examine the status code from each call to an RFmx function to determine if an error has occurred.<br><br>To obtain a text description of the status code and additional information about the error condition, call the [RFmxBT_GetError](javascript:LaunchMergedHelp\('rfmxbt.chm', 'rfmxbtcvi.chm', 'cviRFmxBT_GetError.html'\)) function.<br><br>The general meaning of the status code is as follows:|

|**Value**|**Meaning**|
| :-: | :-: |
|0|Success|
|Positive Values|Warnings|
|Negative Values|Errors|

| :- | :- | :- |

# **RFmxBT\_CreateSignalConfiguration**
int32 \_\_stdcall RFmxBT\_CreateSignalConfiguration (niRFmxInstrHandle instrumentHandle, char signalName[]);
## **Purpose**
Creates a new instance of a signal.
## **Parameters**

|*Input*|||
| :- | :- | :- |
|Name|Type|Description|
|instrumentHandle|niRFmxInstrHandle|Specifies the instrument session. The RFmx driver obtains this parameter from the RFmxBT_Initialize function.|
|signalName|char[]|Specifies the name of the signal. This parameter accepts the signal name with or without the "signal::" prefix. <br>Example:<br>"signal::s1"<br>"sig1"|
## **Return Value**

|Name|Type|Description|
| :- | :- | :- |
|status|int32|Returns the status code of this operation. The status code either indicates success or describes an error or warning condition. Examine the status code from each call to an RFmx function to determine if an error has occurred.<br><br>To obtain a text description of the status code and additional information about the error condition, call the [RFmxBT_GetError](javascript:LaunchMergedHelp\('rfmxbt.chm', 'rfmxbtcvi.chm', 'cviRFmxBT_GetError.html'\)) function.<br><br>The general meaning of the status code is as follows:|

|**Value**|**Meaning**|
| :-: | :-: |
|0|Success|
|Positive Values|Warnings|
|Negative Values|Errors|

| :- | :- | :- |

# **RFmxBT\_CloneSignalConfiguration**
int32 \_\_stdcall RFmxBT\_CloneSignalConfiguration (niRFmxInstrHandle instrumentHandle, char oldSignalName[], char newSignalName[]);
## **Purpose**
Creates a new instance of a signal by copying all the attribute values from an existing signal instance.
## **Parameters**

|*Input*|||
| :- | :- | :- |
|Name|Type|Description|
|instrumentHandle|niRFmxInstrHandle|Specifies the instrument session. The RFmx driver obtains this parameter from the RFmxBT_Initialize function.|
|oldSignalName|char[]|Specifies the name of an existing signal. This parameter accepts the signal name with or without the "signal::" prefix. <br>Example:<br>"signal::OldSigName"<br>"OldSigName"|
|newSignalName|char[]|Specifies the name of the new signal. This parameter accepts the signal name with or without the "signal::" prefix. <br>Example:<br>"signal::NewSigName"<br>"NewSigName"|
## **Return Value**

|Name|Type|Description|
| :- | :- | :- |
|status|int32|Returns the status code of this operation. The status code either indicates success or describes an error or warning condition. Examine the status code from each call to an RFmx function to determine if an error has occurred.<br><br>To obtain a text description of the status code and additional information about the error condition, call the [RFmxBT_GetError](javascript:LaunchMergedHelp\('rfmxbt.chm', 'rfmxbtcvi.chm', 'cviRFmxBT_GetError.html'\)) function.<br><br>The general meaning of the status code is as follows:|

|**Value**|**Meaning**|
| :-: | :-: |
|0|Success|
|Positive Values|Warnings|
|Negative Values|Errors|

| :- | :- | :- |

# **RFmxBT\_DeleteSignalConfiguration**
int32 \_\_stdcall RFmxBT\_DeleteSignalConfiguration (niRFmxInstrHandle instrumentHandle, char signalName[]);
## **Purpose**
Deletes an instance of a signal that you specify in the **signalName** parameter.
## **Parameters**

|*Input*|||
| :- | :- | :- |
|Name|Type|Description|
|instrumentHandle|niRFmxInstrHandle|Specifies the instrument session. The RFmx driver obtains this parameter from the RFmxBT_Initialize function.|
|signalName|char[]|Specifies the name of the signal. This parameter accepts the signal name with or without the "signal::" prefix. <br>Example:<br>"signal::s1"<br>"sig1"|
## **Return Value**

|Name|Type|Description|
| :- | :- | :- |
|status|int32|Returns the status code of this operation. The status code either indicates success or describes an error or warning condition. Examine the status code from each call to an RFmx function to determine if an error has occurred.<br><br>To obtain a text description of the status code and additional information about the error condition, call the [RFmxBT_GetError](javascript:LaunchMergedHelp\('rfmxbt.chm', 'rfmxbtcvi.chm', 'cviRFmxBT_GetError.html'\)) function.<br><br>The general meaning of the status code is as follows:|

|**Value**|**Meaning**|
| :-: | :-: |
|0|Success|
|Positive Values|Warnings|
|Negative Values|Errors|

| :- | :- | :- |

# **RFmxBT\_GetAllNamedResultNames**
int32 \_\_stdcall RFmxBT\_GetAllNamedResultNames (niRFmxInstrHandle instrumentHandle, char selectorString[], char resultNames[], int32 resultNamesBufferSize, int32\* actualResultNamesSize, int32\* defaultResultExists);
## **Purpose**
Returns all the named result names of the signal that you specify in the **selectorString** parameter.
## **Parameters**

|*Input*|||
| :- | :- | :- |
|Name|Type|Description|
|instrumentHandle|niRFmxInstrHandle|Specifies the instrument session. The RFmx driver obtains this parameter from the RFmxBT_Initialize function.|
|selectorString|char[]|Specifies a selector string comprising of the signal name. If you do not specify the signal name, the default signal instance is used. <br>Examples:<br>""<br>"signal::sig1"<br>You can use the [RFmxBT_BuildSignalString](javascript:LaunchMergedHelp\('rfmxbt.chm', 'rfmxbtcvi.chm', 'cviRFmxBT_BuildSignalString.html'\)) function to build the selector string.|
|resultNamesBufferSize|int32|Specifies the size of the **resultNames** array. Set the **resultNamesBufferSize** parameter to 0 to get the size of the **resultNames** array in the return value.|
|*Output*|||
|Name|Type|Description|
|resultNames|char[]|Returns an array of result names.|
|actualResultNamesSize|int32\*|Returns the actual size of the **resultNames** array if you pass NULL to **resultNames** array parameter and set the **resultNamesBufferSize** parameter to 0.|
|defaultResultExists|int32\*|Indicates whether the default result exists.|
## **Return Value**

|Name|Type|Description|
| :- | :- | :- |
|status|int32|Returns the status code of this operation. The status code either indicates success or describes an error or warning condition. Examine the status code from each call to an RFmx function to determine if an error has occurred.<br><br>To obtain a text description of the status code and additional information about the error condition, call the [RFmxBT_GetError](javascript:LaunchMergedHelp\('rfmxbt.chm', 'rfmxbtcvi.chm', 'cviRFmxBT_GetError.html'\)) function.<br><br>The general meaning of the status code is as follows:|

|**Value**|**Meaning**|
| :-: | :-: |
|0|Success|
|Positive Values|Warnings|
|Negative Values|Errors|

| :- | :- | :- |

# **RFmxBT\_ClearNamedResult**
int32 \_\_stdcall RFmxBT\_ClearNamedResult (niRFmxInstrHandle instrumentHandle, char selectorString[]);
## **Purpose**
Clears a result instance specified by the result name in the **selectorString** parameter.
## **Parameters**

|*Input*|||
| :- | :- | :- |
|Name|Type|Description|
|instrumentHandle|niRFmxInstrHandle|Specifies the instrument session. The RFmx driver obtains this parameter from the RFmxBT_Initialize function.|
|selectorString|char[]|Specifies a selector string comprising of the signal name and the result name. If you do not specify the signal name, the default signal instance is used. If you do not specify the result name, the default result instance is used. <br>Example:<br>"signal::sig1"<br>"result::r1"<br>"signal::sig1/result::r1"<br>You can use the [RFmxBT_BuildSignalString](javascript:LaunchMergedHelp\('rfmxbt.chm', 'rfmxbtcvi.chm', 'cviRFmxBT_BuildSignalString.html'\)) function to build the selector string.|
## **Return Value**

|Name|Type|Description|
| :- | :- | :- |
|status|int32|Returns the status code of this operation. The status code either indicates success or describes an error or warning condition. Examine the status code from each call to an RFmx function to determine if an error has occurred.<br><br>To obtain a text description of the status code and additional information about the error condition, call the [RFmxBT_GetError](javascript:LaunchMergedHelp\('rfmxbt.chm', 'rfmxbtcvi.chm', 'cviRFmxBT_GetError.html'\)) function.<br><br>The general meaning of the status code is as follows:|

|**Value**|**Meaning**|
| :-: | :-: |
|0|Success|
|Positive Values|Warnings|
|Negative Values|Errors|

| :- | :- | :- |

# **RFmxBT\_ClearAllNamedResults**
int32 \_\_stdcall RFmxBT\_ClearAllNamedResults (niRFmxInstrHandle instrumentHandle, char selectorString[]);
## **Purpose**
Clears all results for the signal that you specify in the **selectorString** parameter.
## **Parameters**

|*Input*|||
| :- | :- | :- |
|Name|Type|Description|
|instrumentHandle|niRFmxInstrHandle|Specifies the instrument session. The RFmx driver obtains this parameter from the RFmxBT_Initialize function.|
|selectorString|char[]|Specifies a selector string comprising of the signal name. If you do not specify the signal name, the default signal instance is used. <br>Examples:<br>""<br>"signal::sig1"<br>You can use the [RFmxBT_BuildSignalString](javascript:LaunchMergedHelp\('rfmxbt.chm', 'rfmxbtcvi.chm', 'cviRFmxBT_BuildSignalString.html'\)) function to build the selector string.|
## **Return Value**

|Name|Type|Description|
| :- | :- | :- |
|status|int32|Returns the status code of this operation. The status code either indicates success or describes an error or warning condition. Examine the status code from each call to an RFmx function to determine if an error has occurred.<br><br>To obtain a text description of the status code and additional information about the error condition, call the [RFmxBT_GetError](javascript:LaunchMergedHelp\('rfmxbt.chm', 'rfmxbtcvi.chm', 'cviRFmxBT_GetError.html'\)) function.<br><br>The general meaning of the status code is as follows:|

|**Value**|**Meaning**|
| :-: | :-: |
|0|Success|
|Positive Values|Warnings|
|Negative Values|Errors|

| :- | :- | :- |


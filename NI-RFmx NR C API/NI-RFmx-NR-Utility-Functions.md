# Utility Functions
  - [**RFmxNR\_Commit**](#RFmxNR_Commit)
  - [**RFmxNR\_ResetToDefault**](#RFmxNR_ResetToDefault)
  - [**RFmxNR\_WaitForAcquisitionComplete**](#RFmxNR_WaitForAcquisitionComplete)
  - [**RFmxNR\_WaitForMeasurementComplete**](#RFmxNR_WaitForMeasurementComplete)
  - [**RFmxNR\_CheckMeasurementStatus**](#RFmxNR_CheckMeasurementStatus)
  - [**RFmxNR\_ResetAttribute**](#RFmxNR_ResetAttribute)
# **RFmxNR\_Commit**
int32 \_\_stdcall RFmxNR\_Commit (niRFmxInstrHandle instrumentHandle, char selectorString[]);
## **Purpose**
Commits settings to the hardware. Calling this function is optional. RFmxNR commits settings to the hardware when you call the [RFmxNR_Initiate](javascript:LaunchMergedHelp\('rfmxnr.chm', 'rfmxnrcvi.chm', 'cviRFmxNR_Initiate.html'\)) function. 
## **Parameters**

|*Input*|||
| :- | :- | :- |
|Name|Type|Description|
|instrumentHandle|niRFmxInstrHandle|Specifies the instrument session. The RFmx driver obtains this parameter from the RFmxNR_Initialize function.|
|selectorString|char[]|Specifies a selector string comprising of the signal name. If you do not specify the signal name, the default signal instance is used. <br>Example:<br>"signal::sig1"<br>You can use the [RFmxNR_BuildSignalString](javascript:LaunchMergedHelp\('rfmxnr.chm', 'rfmxnrcvi.chm', 'cviRFmxNR_BuildSignalString.html'\)) function to build the selector string.|
## **Return Value**

|Name|Type|Description|
| :- | :- | :- |
|status|int32|Returns the status code of this operation. The status code either indicates success or describes an error or warning condition. Examine the status code from each call to an RFmx function to determine if an error has occurred.<br><br>To obtain a text description of the status code and additional information about the error condition, call the [RFmxNR_GetError](javascript:LaunchMergedHelp\('rfmxnr.chm', 'rfmxnrcvi.chm', 'cviRFmxNR_GetError.html'\)) function.<br><br>The general meaning of the status code is as follows:|

|**Value**|**Meaning**|
| :-: | :-: |
|0|Success|
|Positive Values|Warnings|
|Negative Values|Errors|

| :- | :- | :- |

# **RFmxNR\_ResetToDefault**
int32 \_\_stdcall RFmxNR\_ResetToDefault (niRFmxInstrHandle instrumentHandle, char selectorString[]);
## **Purpose**
Resets a signal to the default values.
## **Parameters**

|*Input*|||
| :- | :- | :- |
|Name|Type|Description|
|instrumentHandle|niRFmxInstrHandle|Specifies the instrument session. The RFmx driver obtains this parameter from the RFmxNR_Initialize function.|
|selectorString|char[]|Specifies a selector string comprising of the signal name. If you do not specify the signal name, the default signal instance is used. <br>Example:<br>"signal::sig1"<br>You can use the [RFmxNR_BuildSignalString](javascript:LaunchMergedHelp\('rfmxnr.chm', 'rfmxnrcvi.chm', 'cviRFmxNR_BuildSignalString.html'\)) function to build the selector string.|
## **Return Value**

|Name|Type|Description|
| :- | :- | :- |
|status|int32|Returns the status code of this operation. The status code either indicates success or describes an error or warning condition. Examine the status code from each call to an RFmx function to determine if an error has occurred.<br><br>To obtain a text description of the status code and additional information about the error condition, call the [RFmxNR_GetError](javascript:LaunchMergedHelp\('rfmxnr.chm', 'rfmxnrcvi.chm', 'cviRFmxNR_GetError.html'\)) function.<br><br>The general meaning of the status code is as follows:|

|**Value**|**Meaning**|
| :-: | :-: |
|0|Success|
|Positive Values|Warnings|
|Negative Values|Errors|

| :- | :- | :- |

# **RFmxNR\_WaitForAcquisitionComplete**
int32 \_\_stdcall RFmxNR\_WaitForAcquisitionComplete (niRFmxInstrHandle instrumentHandle, float64 timeout); 
## **Purpose**
Waits and blocks the data flow until the acquisition is complete. This function is typically called after a specific initiate function.

This function is a wrapper over the RFmx Instruments API, and calls the RFmxInstr_WaitForAcquisitionComplete function. 
## **Parameters**

|*Input*|||
| :- | :- | :- |
|Name|Type|Description|
|instrumentHandle|niRFmxInstrHandle|Specifies the instrument session. The RFmx driver obtains this parameter from the RFmxNR_Initialize function.|
|timeout|float64|Specifies the timeout, in seconds, for fetching the specified measurement. Set this value to an appropriate time, longer than expected for fetching the measurement. A value of -1 specifies that the function waits until the measurement is complete.|
## **Return Value**

|Name|Type|Description|
| :- | :- | :- |
|status|int32|Returns the status code of this operation. The status code either indicates success or describes an error or warning condition. Examine the status code from each call to an RFmx function to determine if an error has occurred.<br><br>To obtain a text description of the status code and additional information about the error condition, call the [RFmxNR_GetError](javascript:LaunchMergedHelp\('rfmxnr.chm', 'rfmxnrcvi.chm', 'cviRFmxNR_GetError.html'\)) function.<br><br>The general meaning of the status code is as follows:|

|**Value**|**Meaning**|
| :-: | :-: |
|0|Success|
|Positive Values|Warnings|
|Negative Values|Errors|

| :- | :- | :- |

# **RFmxNR\_WaitForMeasurementComplete**
int32 \_\_stdcall RFmxNR\_WaitForMeasurementComplete (niRFmxInstrHandle instrumentHandle, char selectorString[], float64 timeout);
## **Purpose**
Waits for the specified number for seconds for all the measurements to complete.
## **Parameters**

|*Input*|||
| :- | :- | :- |
|Name|Type|Description|
|instrumentHandle|niRFmxInstrHandle|Specifies the instrument session. The RFmx driver obtains this parameter from the RFmxNR_Initialize function.|
|selectorString|char[]|Specifies a selector string comprising of the signal name and the result name. If you do not specify the signal name, the default signal instance is used. If you do not specify the result name, the default result instance is used. <br>Example:<br>"signal::sig1"<br>"result::r1"<br>"signal::sig1/result::r1"<br>You can use the [RFmxNR_BuildSignalString](javascript:LaunchMergedHelp\('rfmxnr.chm', 'rfmxnrcvi.chm', 'cviRFmxNR_BuildSignalString.html'\)) function to build the selector string.|
|timeout|float64|Specifies the timeout, in seconds, for fetching the specified measurement. Set this value to an appropriate time, longer than expected for fetching the measurement. A value of -1 specifies that the function waits until the measurement is complete.|
## **Return Value**

|Name|Type|Description|
| :- | :- | :- |
|status|int32|Returns the status code of this operation. The status code either indicates success or describes an error or warning condition. Examine the status code from each call to an RFmx function to determine if an error has occurred.<br><br>To obtain a text description of the status code and additional information about the error condition, call the [RFmxNR_GetError](javascript:LaunchMergedHelp\('rfmxnr.chm', 'rfmxnrcvi.chm', 'cviRFmxNR_GetError.html'\)) function.<br><br>The general meaning of the status code is as follows:|

|**Value**|**Meaning**|
| :-: | :-: |
|0|Success|
|Positive Values|Warnings|
|Negative Values|Errors|

| :- | :- | :- |

# **RFmxNR\_CheckMeasurementStatus**
int32 \_\_stdcall RFmxNR\_CheckMeasurementStatus (niRFmxInstrHandle instrumentHandle, char selectorString[], int32\* isDone);
## **Purpose**
Checks the status of the measurement. Use this function to check for any errors that may occur during measurement or to check whether the measurement is complete and results are available.
## **Parameters**

|*Input*|||
| :- | :- | :- |
|Name|Type|Description|
|instrumentHandle|niRFmxInstrHandle|Specifies the instrument session. The RFmx driver obtains this parameter from the RFmxNR_Initialize function.|
|selectorString|char[]|Specifies a selector string comprising of the signal name and the result name. If you do not specify the signal name, the default signal instance is used. If you do not specify the result name, the default result instance is used. <br>Example:<br>"signal::sig1"<br>"result::r1"<br>"signal::sig1/result::r1"<br>You can use the [RFmxNR_BuildSignalString](javascript:LaunchMergedHelp\('rfmxnr.chm', 'rfmxnrcvi.chm', 'cviRFmxNR_BuildSignalString.html'\)) function to build the selector string.|
|*Output*|||
|Name|Type|Description|
|isDone|int32\*|Indicates whether the measurement is complete. |
## **Return Value**

|Name|Type|Description|
| :- | :- | :- |
|status|int32|Returns the status code of this operation. The status code either indicates success or describes an error or warning condition. Examine the status code from each call to an RFmx function to determine if an error has occurred.<br><br>To obtain a text description of the status code and additional information about the error condition, call the [RFmxNR_GetError](javascript:LaunchMergedHelp\('rfmxnr.chm', 'rfmxnrcvi.chm', 'cviRFmxNR_GetError.html'\)) function.<br><br>The general meaning of the status code is as follows:|

|**Value**|**Meaning**|
| :-: | :-: |
|0|Success|
|Positive Values|Warnings|
|Negative Values|Errors|

| :- | :- | :- |

# **RFmxNR\_ResetAttribute**
int32 \_\_stdcall RFmxNR\_ResetAttribute (niRFmxInstrHandle instrumentHandle, char selectorString[], int32 attributeID);
## **Purpose**
Resets an attribute that you specify in the **attributeID** parameter to default values.
## **Parameters**

|*Input*|||
| :- | :- | :- |
|Name|Type|Description|
|instrumentHandle|niRFmxInstrHandle|Specifies the instrument session. The RFmx driver obtains this parameter from the RFmxNR_Initialize function.|
|selectorString|char[]|Specifies the selector string for the attribute being reset. Refer to the selector string topic for more information about configuring the selector string. |
|attributeID|int32|Pass the ID of an attribute.|
## **Return Value**

|Name|Type|Description|
| :- | :- | :- |
|status|int32|Returns the status code of this operation. The status code either indicates success or describes an error or warning condition. Examine the status code from each call to an RFmx function to determine if an error has occurred.<br><br>To obtain a text description of the status code and additional information about the error condition, call the [RFmxNR_GetError](javascript:LaunchMergedHelp\('rfmxnr.chm', 'rfmxnrcvi.chm', 'cviRFmxNR_GetError.html'\)) function.<br><br>The general meaning of the status code is as follows:|

|**Value**|**Meaning**|
| :-: | :-: |
|0|Success|
|Positive Values|Warnings|
|Negative Values|Errors|

| :- | :- | :- |


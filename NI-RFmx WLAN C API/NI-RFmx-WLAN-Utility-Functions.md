# Utility Functions
  - [**RFmxWLAN\_Commit**](#RFmxWLAN_Commit)
  - [**RFmxWLAN\_ResetToDefault**](#RFmxWLAN_ResetToDefault)
  - [**RFmxWLAN\_WaitForAcquisitionComplete**](#RFmxWLAN_WaitForAcquisitionComplete)
  - [**RFmxWLAN\_WaitForMeasurementComplete**](#RFmxWLAN_WaitForMeasurementComplete)
  - [**RFmxWLAN\_CheckMeasurementStatus**](#RFmxWLAN_CheckMeasurementStatus)
# **RFmxWLAN\_Commit**
int32 \_\_stdcall RFmxWLAN\_Commit (niRFmxInstrHandle instrumentHandle, char selectorString[]);
## **Purpose**
Commits settings to the hardware. Calling this function is optional. RFmxWLAN commits settings to the hardware when you call the RFmxWLAN_Initiate function. 
## **Parameters**

|*Input*|||
| :- | :- | :- |
|Name|Type|Description|
|instrumentHandle|niRFmxInstrHandle|Specifies the instrument session. The RFmx driver obtains this parameter from the RFmxWLAN_Initialize function.|
|selectorString|char[]|Specifies a selector string comprising of the signal name. If you do not specify the signal name, the default signal instance is used. <br>Example:<br>""<br>"signal::sig1"<br>You can use the RFmxWLAN_BuildSignalString function to build the selector string.|
## **Return Value**

|Name|Type|Description|
| :- | :- | :- |
|status|int32|Returns the status code of this operation. The status code either indicates success or describes an error or warning condition. Examine the status code from each call to an RFmx function to determine if an error has occurred.<br><br>To obtain a text description of the status code and additional information about the error condition, call the RFmxWLAN_GetError function.<br><br>The general meaning of the status code is as follows:|

|**Value**|**Meaning**|
| :-: | :-: |
|0|Success|
|Positive Values|Warnings|
|Negative Values|Errors|



# **RFmxWLAN\_ResetToDefault**
int32 \_\_stdcall RFmxWLAN\_ResetToDefault (niRFmxInstrHandle instrumentHandle, char selectorString[]);
## **Purpose**
Resets a signal to the default values.
## **Parameters**

|*Input*|||
| :- | :- | :- |
|Name|Type|Description|
|instrumentHandle|niRFmxInstrHandle|Specifies the instrument session. The RFmx driver obtains this parameter from the RFmxWLAN_Initialize function.|
|selectorString|char[]|Specifies a selector string comprising of the signal name. If you do not specify the signal name, the default signal instance is used. <br>Example:<br>""<br>"signal::sig1"<br>You can use the RFmxWLAN_BuildSignalString function to build the selector string.|
## **Return Value**

|Name|Type|Description|
| :- | :- | :- |
|status|int32|Returns the status code of this operation. The status code either indicates success or describes an error or warning condition. Examine the status code from each call to an RFmx function to determine if an error has occurred.<br><br>To obtain a text description of the status code and additional information about the error condition, call the RFmxWLAN_GetError function.<br><br>The general meaning of the status code is as follows:|

|**Value**|**Meaning**|
| :-: | :-: |
|0|Success|
|Positive Values|Warnings|
|Negative Values|Errors|



# **RFmxWLAN\_WaitForAcquisitionComplete**
int32 \_\_stdcall RFmxWLAN\_WaitForAcquisitionComplete (niRFmxInstrHandle instrumentHandle, float64 timeout);
## **Purpose**
Waits and blocks the data flow until the acquisition is complete. This function is typically called after a specific initiate function.

This function is a wrapper over the RFmx Instruments API, and calls the RFmxInstr_WaitForAcquisitionComplete function. 
## **Parameters**

|*Input*|||
| :- | :- | :- |
|Name|Type|Description|
|instrumentHandle|niRFmxInstrHandle|Specifies the instrument session. The RFmx driver obtains this parameter from the RFmxWLAN_Initialize function.|
|timeout|float64|Specifies the timeout, in seconds, for fetching the specified measurement. Set this value to an appropriate time, longer than expected for fetching the measurement. A value of -1 specifies that the function waits until the measurement is complete.|
## **Return Value**

|Name|Type|Description|
| :- | :- | :- |
|status|int32|Returns the status code of this operation. The status code either indicates success or describes an error or warning condition. Examine the status code from each call to an RFmx function to determine if an error has occurred.<br><br>To obtain a text description of the status code and additional information about the error condition, call the RFmxWLAN_GetError function.<br><br>The general meaning of the status code is as follows:|

|**Value**|**Meaning**|
| :-: | :-: |
|0|Success|
|Positive Values|Warnings|
|Negative Values|Errors|



# **RFmxWLAN\_WaitForMeasurementComplete**
int32 \_\_stdcall RFmxWLAN\_WaitForMeasurementComplete (niRFmxInstrHandle instrumentHandle, char selectorString[], float64 timeout);
## **Purpose**
Waits for the specified number for seconds for all the measurements to complete.
## **Parameters**

|*Input*|||
| :- | :- | :- |
|Name|Type|Description|
|instrumentHandle|niRFmxInstrHandle|Specifies the instrument session. The RFmx driver obtains this parameter from the RFmxWLAN_Initialize function.|
|selectorString|char[]|Specifies a selector string comprising of the signal name and result name. If you do not specify the signal name, the default signal instance is used. If you do not specify the result name, the default result instance is used. <br>Example:<br>""<br>"signal::sig1"<br>"result::r1"<br>"signal::sig1/result::r1"<br>You can use the RFmxWLAN_BuildSignalString function to build the selector string.|
|timeout|float64|Specifies the timeout, in seconds, for fetching the specified measurement. Set this value to an appropriate time, longer than expected for fetching the measurement. A value of -1 specifies that the function waits until the measurement is complete.|
## **Return Value**

|Name|Type|Description|
| :- | :- | :- |
|status|int32|Returns the status code of this operation. The status code either indicates success or describes an error or warning condition. Examine the status code from each call to an RFmx function to determine if an error has occurred.<br><br>To obtain a text description of the status code and additional information about the error condition, call the RFmxWLAN_GetError function.<br><br>The general meaning of the status code is as follows:|

|**Value**|**Meaning**|
| :-: | :-: |
|0|Success|
|Positive Values|Warnings|
|Negative Values|Errors|



# **RFmxWLAN\_CheckMeasurementStatus**
int32 \_\_stdcall RFmxWLAN\_CheckMeasurementStatus (niRFmxInstrHandle instrumentHandle, char selectorString[], int32\* isDone);
## **Purpose**
Checks the status of the measurement. Use this function to check for any errors that may occur during measurement or to check whether the measurement is complete and results are available.
## **Parameters**

|*Input*|||
| :- | :- | :- |
|Name|Type|Description|
|instrumentHandle|niRFmxInstrHandle|Specifies the instrument session. The RFmx driver obtains this parameter from the RFmxWLAN_Initialize function.|
|selectorString|char[]|Specifies a selector string comprising of the signal name and result name. If you do not specify the signal name, the default signal instance is used. If you do not specify the result name, the default result instance is used. <br>Example:<br>""<br>"signal::sig1"<br>"result::r1"<br>"signal::sig1/result::r1"<br>You can use the RFmxWLAN_BuildSignalString function to build the selector string.|
|*Output*|||
|Name|Type|Description|
|isDone|int32\*|Indicates whether the measurement is complete. |
## **Return Value**

|Name|Type|Description|
| :- | :- | :- |
|status|int32|Returns the status code of this operation. The status code either indicates success or describes an error or warning condition. Examine the status code from each call to an RFmx function to determine if an error has occurred.<br><br>To obtain a text description of the status code and additional information about the error condition, call the RFmxWLAN_GetError function.<br><br>The general meaning of the status code is as follows:|

|**Value**|**Meaning**|
| :-: | :-: |
|0|Success|
|Positive Values|Warnings|
|Negative Values|Errors|




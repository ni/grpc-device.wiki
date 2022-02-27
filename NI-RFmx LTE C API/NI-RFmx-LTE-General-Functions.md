# General Functions
  - [**RFmxLTE\_Initialize**](#RFmxLTE_Initialize)
  - [**RFmxLTE\_SelectMeasurements**](#RFmxLTE_SelectMeasurements)
  - [**RFmxLTE\_Initiate**](#RFmxLTE_Initiate)
  - [**RFmxLTE\_Close**](#RFmxLTE_Close)
  - [**RFmxLTE\_GetError**](#RFmxLTE_GetError)
  - [**RFmxLTE\_GetErrorString**](#RFmxLTE_GetErrorString)
# **RFmxLTE\_Initialize**
int32 \_\_stdcall RFmxLTE\_Initialize (char resourceName[], char optionString[], niRFmxInstrHandle \*handleOut, int32 \*isNewSession); 
## **Purpose**
Creates an RFmx session to the device you specify through the **resourceName** parameter, and returns a **handleOut** that identifies this device in all subsequent RFmx functions.

This function is a wrapper over the RFmx Instruments API, and calls the RFmxInstr_Initialize) function.

![](x23kt2a1.001.png) Enabling the SFP (Soft Front Panel) debug has a performance impact. For best performance, NI recommends disabling SFP debug.

- On a 64-bit Windows, SFP debug can be enabled/disabled from either the RFmx Soft Front Panel, the RFSA Soft Front Panel, or the RFmx Debug Configuration Utility. 
- On a 32-bit Windows, SFP debug can be enabled/disabled from the RFSA Soft Front Panel or the RFmx Debug Configuration Utility.
## **Parameters**

|*Input*|||
| :- | :- | :- |
|Name|Type|Description|
|resourceName|char[]|Specifies the resource name of the device to initialize.<br><br>The following table shows examples of how to specify the resource name.|

|**Example #**|**Device Type**|**Syntax**|
| :-: | :-: | :-: |
|1|myRFmxDevice|RFmx device, device name is "myRFmxDevice"|
|2|myLogicalName|IVI logical name or virtual instrument, name is "myLogicalName"|

|||<br><br>For NI-DAQmx devices, the syntax is the device name specified in MAX, as shown in Example 1. Typical default names for NI-DAQmx devices in MAX are Dev1 or PXI1Slot2. You can rename an NI-DAQmx device by right-clicking the name in MAX, selecting **Rename** from the pull-down menu, and entering a new name. You can also pass the name of an IVI logical name configured with the IVI Configuration utility. For additional information about IVI, refer to the IVI section of the *Measurement & Automation Explorer Help*. |
| :- | :- | :- |
|optionString|char[]|<p>Sets the initial value of certain attributes for the session.<br><br>The following attributes are used in this parameter:</p><p>- RFmxSetup</p><p>- Simulate</p><p>- AnalysisOnly</p><p><br><br>For more information about attributes used in this parameter, refer to the *NI RF Vector Signal Analyzers Help*.<br><br>The format of this string is "*AttributeName=Value*", where *AttributeName* is the name of the attribute and *Value* is the value to which the attribute is set. For example, you can simulate an PXIe-5663E using either of the following strings:<br><br>"Simulate=1, RFmxSetup=Model:5663E"<br><br>"Simulate=1, RFmxSetup=Model:5601; Digitizer:5622; LO:5652; LOBoardType:PXIe"<br><br>To set multiple attributes, separate their assignments with a comma.</p><p>To use FPGA extensions, specify the custom LabVIEW FPGA bitfile to use with the bitfile specifier within the RFmxSetup string. For example, "RFmxSetup=bitfile:yourbitfile.lvbitx" specifies that RFmx uses yourbitfile.lvbitx as the LabVIEW FPGA bitfile for the session.</p><p>To use AnalysisOnly mode, specify the string as "AnalysisOnly=1". In this mode, user is responsible for waveform acquisition and RFmx will perform analysis on user specified IQ waveform or Spectrum. Use personality specific Analyze functions to perform measurements. </p>|

|![](x23kt2a1.001.png)|**Note** To simulate a device using the PXIe-5622 (25 MHz) digitizer, set the *Digitizer* field to 5622\_25MHz\_DDC and the *Simulate* field to 1. You can set the *Digitizer* field to 5622\_25MHz\_DDC only when using the PXIe-5665. |
| :- | :- |

||||
| :- | :- | :- |
|isNewSession|int32\*|Returns RFMXLTE\_VAL\_TRUE if the function created a new session, or RFMXLTE\_VAL\_FALSE if the function returned a reference to an existing session.|
|*Output*|||
|Name|Type|Description|
|handleOut|niRFmxInstrHandle\*|Identifies your instrument session.|
## **Return Value**

|Name|Type|Description|
| :- | :- | :- |
|status|int32|Returns the status code of this operation. The status code either indicates success or describes an error or warning condition. Examine the status code from each call to an RFmx function to determine if an error has occurred.<br><br>To obtain a text description of the status code and additional information about the error condition, call the RFmxLTE_GetError) function.<br><br>The general meaning of the status code is as follows:|

|**Value**|**Meaning**|
| :-: | :-: |
|0|Success|
|Positive Values|Warnings|
|Negative Values|Errors|

||||
| :- | :- | :- |
||||

# **RFmxLTE\_SelectMeasurements**
int32 \_\_stdcall RFmxLTE\_SelectMeasurements (niRFmxInstrHandle instrumentHandle, char selectorString[], uInt32 measurements, int32 enableAllTraces);
## **Purpose**
Enables all the measurements that you specify in the **measurements** parameter and disables all other measurements. 
## **Parameters**

|*Input*|||
| :- | :- | :- |
|Name|Type|Description|
|instrumentHandle|niRFmxInstrHandle|Specifies the instrument session. The RFmx obtains this parameter from the RFmxLTE_Initialize) function.|
|selectorString|char[]|Specifies a selector string) comprising of the signal name. If you do not specify the signal name, the default signal instance is used. <br>Example:<br>"signal::sig1"<br>You can use the RFmxLTE_BuildSignalString) function to build the selector string.|
|measurements|uInt32|Specifies the measurements to perform. You can specify one or more of the following measurements. |
|enableAllTraces|int32|Specifies whether to enable all traces for the selected measurement. |
## **Return Value**

|Name|Type|Description|
| :- | :- | :- |
|status|int32|Returns the status code of this operation. The status code either indicates success or describes an error or warning condition. Examine the status code from each call to an RFmx function to determine if an error has occurred.<br><br>To obtain a text description of the status code and additional information about the error condition, call the RFmxLTE_GetError) function.<br><br>The general meaning of the status code is as follows:|

|**Value**|**Meaning**|
| :-: | :-: |
|0|Success|
|Positive Values|Warnings|
|Negative Values|Errors|

||||
| :- | :- | :- |
||||

# **RFmxLTE\_Initiate**
int32 \_\_stdcall RFmxLTE\_Initiate (niRFmxInstrHandle instrumentHandle, char selectorString[], char resultName[]);
## **Purpose**
Initiates all enabled measurements. Call this function after configuring the signal and measurement. This function asynchronously launches measurements in the background and immediately returns to the caller program. You can fetch measurement results using the Fetch functions or result attributes. To get the status of measurements, use the RFmxLTE_WaitforMeasurementComplete) function or RFmxLTE_CheckMeasurementStatus) function. 
## **Parameters**

|*Input*|||
| :- | :- | :- |
|Name|Type|Description|
|instrumentHandle|niRFmxInstrHandle|Specifies the instrument session. The RFmx obtains this parameter from the RFmxLTE_Initialize) function.|
|selectorString|char[]|Specifies a selector string) comprising of the signal name and result name. The result name can either be specified through this input or the **resultName** parameter. If you do not specify the signal name, the default signal instance is used. If you do not specify the result name in this input, either the result name specified by **resultName** parameter or the default result instance is used. <br>Example:<br>"signal::sig1"<br>"result::r1"<br>"signal::sig1/result::r1"<br>You can use the RFmxLTE_BuildSignalString) function to build the selector string.|
|resultName|char[]|Specifies the name to be associated with measurement results. Provide a unique name, such as "r1" to enable fetching of multiple measurement results and traces. This input accepts the result name with or without the "result::" prefix. <br>Example:<br>"result::r1"<br>"r1"|
## **Return Value**

|Name|Type|Description|
| :- | :- | :- |
|status|int32|Returns the status code of this operation. The status code either indicates success or describes an error or warning condition. Examine the status code from each call to an RFmx function to determine if an error has occurred.<br><br>To obtain a text description of the status code and additional information about the error condition, call the RFmxLTE_GetError) function.<br><br>The general meaning of the status code is as follows:|

|**Value**|**Meaning**|
| :-: | :-: |
|0|Success|
|Positive Values|Warnings|
|Negative Values|Errors|

||||
| :- | :- | :- |
||||

# **RFmxLTE\_Close**
int32 \_\_stdcall RFmxLTE\_Close (niRFmxInstrHandle instrumentHandle, int32 forceDestroy);
## **Purpose**
Closes the RFmx session.

This function is a wrapper over the RFmx Instruments API, and calls the RFmxInstr_Close) function.
## **Parameters**

|*Input*|||
| :- | :- | :- |
|Name|Type|Description|
|instrumentHandle|niRFmxInstrHandle|Specifies the instrument session. The RFmx obtains this parameter from the RFmxLTE_Initialize) function.|
|forceDestroy|int32|Specifies whether to destroy the RFmx session.|

|RFMXLTE\_VAL\_FALSE (0)|Destroys the RFmx session. Call the RFmxLTE\_Close function a number of times equal to the number of times you obtained a reference to the RFmx session.|
| :- | :- |
|RFMXLTE\_VAL\_TRUE (1)|Destroys the RFmx session. You do not have to call the RFmxLTE\_Close function multiple times. Destroying the RFmx session invalidates all references to the session.|

||||
| :- | :- | :- |
## **Return Value**

|Name|Type|Description|
| :- | :- | :- |
|status|int32|Returns the status code of this operation. The status code either indicates success or describes an error or warning condition. Examine the status code from each call to an RFmx function to determine if an error has occurred.<br><br>To obtain a text description of the status code and additional information about the error condition, call the RFmxLTE_GetError) function.<br><br>The general meaning of the status code is as follows:|

|**Value**|**Meaning**|
| :-: | :-: |
|0|Success|
|Positive Values|Warnings|
|Negative Values|Errors|

||||
| :- | :- | :- |
||||

# **RFmxLTE\_GetError**
int32 \_\_stdcall RFmxLTE\_GetError (niRFmxInstrHandle instrumentHandle, int32\* errorCode, int32 errorDescriptionBufferSize, char errorDescription[]); 
## **Purpose**
Retrieves and then clears the error information for the session or the current execution thread. You must provide a char array to serve as a buffer for the value. Pass the number of bytes in the buffer as the **errorDescriptionBufferSize** parameter. 

If the error description, including the terminating NULL byte, is larger than the size you indicate in the **errorDescriptionBufferSize** parameter, the function copies buffer size - 1 bytes into the buffer, places an ASCII NULL byte at the end of the buffer, and returns the buffer size you must pass to get the entire value. For 
**Example**, if the value is "123456" and the buffer size is 4, the function places "123" into the buffer and returns 7.

If you want to call this function just to get the required buffer size, you must pass 0 for **errorDescriptionBufferSize** and NULL for the **errorDescription** buffer.

|![](x23kt2a1.001.png)|**Note**  Use the RFmxLTE_GetErrorString) function if the RFmxLTE\_GetError function does not return an error message.|
| :- | :- |
## **Parameters**

|*Input*|||
| :- | :- | :- |
|Name|Type|Description|
|instrumentHandle|niRFmxInstrHandle|Specifies the instrument session. The RFmx obtains this parameter from the RFmxLTE_Initialize) function.|
|errorCode|int32\*|Returns the error code for the session or execution thread. If you pass 0 for the **errorDescriptionBufferSize** parameter, you can pass NULL for the **errorCode** parameter.|
|errorDescriptionBufferSize|int32|Passes the number of bytes in the char array you specify in the **errorDescription** parameter.<br><br>If the error description, including the terminating NULL byte, contains more bytes than you indicate in this parameter, the function copies **errorDescriptionBufferSize** ? 1 bytes into the buffer, places an ASCII NULL byte at the end of the buffer, and returns the size of the buffer that you must pass to get the entire value. For example, if the value is "123456" and the buffer size is 4, the function places "123" into the buffer and returns 7.|
|errorDescription|char[]|Returns the error description for the session or execution thread. If there is no description, this function returns an empty string.<br><br>The buffer must contain at least as many elements as the value you specify with the **errorDescriptionBufferSize** parameter. |
## **Return Value**

|Name|Type|Description|
| :- | :- | :- |
|statusOrRequiredSize|int32|Returns the status code of this operation. The status code either indicates success or describes an error or warning condition. Examine the status code from each call to an RFmx function to determine if an error has occurred.<br><br>When the **statusOrRequiredSize** return value returns the buffer size, the status code is not returned. <br><br>To obtain a text description of the status code and additional information about the error condition, call the RFmxLTE_GetError) function.<br><br>The general meaning of the status code is as follows:|

|**Value**|**Meaning**|
| :-: | :-: |
|0|Success|
|Positive Values|Warnings|
|Negative Values|Errors|

||||
| :- | :- | :- |
||||

# **RFmxLTE\_GetErrorString**
int32 \_\_stdcall RFmxLTE\_GetErrorString (niRFmxInstrHandle instrumentHandle, int32 errorCode, int32 errorDescriptionBufferSize, char errorDescription[]); 
## **Purpose**
Converts a status code returned by an RFmxLTE function into a user-readable string. You must provide a char array to serve as a buffer for the value. Pass the number of bytes in the buffer as the **errorDescriptionBufferSize** parameter. 

If the error description, including the terminating NULL byte, is larger than the size you indicate in the **errorDescriptionBufferSize** parameter, the function copies buffer size - 1 bytes into the buffer, places an ASCII NULL byte at the end of the buffer, and returns the buffer size you must pass to get the entire value. For 
**Example**, if the value is "123456" and the buffer size is 4, the function places "123" into the buffer and returns 7.

If you want to call this function just to get the required buffer size, you must pass 0 for **errorDescriptionBufferSize** and NULL for the **errorDescription** buffer.
## **Parameters**

|*Input*|||
| :- | :- | :- |
|Name|Type|Description|
|instrumentHandle|niRFmxInstrHandle|Specifies the instrument session. The RFmx obtains this parameter from the RFmxLTE_Initialize) function.|
|errorCode|int32\*|Returns the error code for the session or execution thread. If you pass 0 for the **errorDescriptionBufferSize** parameter, you can pass NULL for the **errorCode** parameter.|
|errorDescriptionBufferSize|int32|Passes the number of bytes in the char array you specify in the **errorDescription** parameter.<br><br>If the error description, including the terminating NULL byte, contains more bytes than you indicate in this parameter, the function copies **errorDescriptionBufferSize** – 1 bytes into the buffer, places an ASCII NULL byte at the end of the buffer, and returns the size of the buffer that you must pass to get the entire value. For example, if the value is "123456" and the buffer size is 4, the function places "123" into the buffer and returns 7.|
|errorDescription|char[]|Returns the error description for the session or execution thread. If there is no description, this function returns an empty string.<br><br>The buffer must contain at least as many elements as the value you specify with the **errorDescriptionBufferSize** parameter. |
## **Return Value**

|Name|Type|Description|
| :- | :- | :- |
|statusOrRequiredSize|int32|Returns the status code of this operation. The status code either indicates success or describes an error or warning condition. Examine the status code from each call to an RFmx function to determine if an error has occurred.<br><br>When the **statusOrRequiredSize** return value returns the buffer size, the status code is not returned. <br><br>To obtain a text description of the status code and additional information about the error condition, call the RFmxLTE_GetError) function.<br><br>The general meaning of the status code is as follows:|

|**Value**|**Meaning**|
| :-: | :-: |
|0|Success|
|Positive Values|Warnings|
|Negative Values|Errors|

||||
| :- | :- | :- |
||||


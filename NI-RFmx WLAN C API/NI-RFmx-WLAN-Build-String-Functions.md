# Build String Functions
  - [**RFmxWLAN\_BuildSignalString**](#RFmxWLAN_BuildSignalString)
  - [**RFmxWLAN\_BuildGateString**](#RFmxWLAN_BuildGateString)
  - [**RFmxWLAN\_BuildOffsetString**](#RFmxWLAN_BuildOffsetString)
  - [**RFmxWLAN\_BuildUserString**](#RFmxWLAN_BuildUserString)
  - [**RFmxWLAN\_BuildSegmentString**](#RFmxWLAN_BuildSegmentString)
  - [**RFmxWLAN\_BuildStreamString**](#RFmxWLAN_BuildStreamString)
  - [**RFmxWLAN\_BuildChainString**](#RFmxWLAN_BuildChainString)
# **RFmxWLAN\_BuildSignalString**
int32 \_\_stdcall RFmxWLAN\_BuildSignalString (char signalName[], char resultName[], int32 selectorStringLength, char selectorString[]);
## **Purpose**
Creates a selector string.
## **Parameters**

|*Input*|||
| :- | :- | :- |
|Name|Type|Description|
|signalName|char[]|Specifies the signal name for building the selector string. This input accepts the signal name with or without the "signal::" prefix. <br>Example:<br>""<br>"signal::sig1"<br>"sig1"|
|resultName|char[]|Specifies the result name for building the selector string. This input accepts the result name with or without the "result::" prefix. <br>Example:<br>""<br>"result::r1"<br>"r1"|
|selectorStringLength|int32|Specifies the length of the selector string. Set this parameter to 0 to get the minimum buffer size required to build the selector string.|
|selectorString|char[]|Returns the selector string created by this function. |
## **Return Value**

|Name|Type|Description|
| :- | :- | :- |
|statusOrRequiredSize|int32|Returns the status code of this operation. The status code either indicates success or describes an error or warning condition. Examine the status code from each call to an RFmx function to determine if an error has occurred.<br><br>When the **statusOrRequiredSize** return value returns the buffer size, the status code is not returned. <br><br>To obtain a text description of the status code and additional information about the error condition, call the RFmxWLAN_GetError function.<br><br>The general meaning of the status code is as follows:|

|**Value**|**Meaning**|
| :-: | :-: |
|0|Success|
|Positive Values|Warnings|
|Negative Values|Errors|



# **RFmxWLAN\_BuildGateString**
int32 \_\_stdcall RFmxWLAN\_BuildGateString (char selectorString[], int32 gateNumber, int32 selectorStringOutLength, char selectorStringOut[]);
## **Purpose**
Creates the gate string to use as the selector string.
## **Parameters**

|*Input*|||
| :- | :- | :- |
|Name|Type|Description|
|selectorString|char[]|Specifies a selector string comprising of the signal name and result name. If you do not specify the signal name, the default signal instance is used. If you do not specify the result name, the default result instance is used. <br>Example:<br>""<br>"signal::sig1"<br>"result::r1"<br>"signal::sig1/result::r1"<br>You can use the RFmxWLAN_BuildSignalString function to build the selector string.|
|gateNumber|int32|Specifies the gate number for building the selector string. |
|selectorStringOutLength|int32|Specifies the length of the string that is returned by the **selectorStringOut** parameter. To get the minimum buffer size required to build the selector string, set the **selectorStringOutLength** parameter to 0. |
|*Output*|||
|Name|Type|Description|
|selectorStringOut|char[]|ADD\_PARAM\_DESCRIPTION|
## **Return Value**

|Name|Type|Description|
| :- | :- | :- |
|statusOrRequiredSize|int32|Returns the status code of this operation. The status code either indicates success or describes an error or warning condition. Examine the status code from each call to an RFmx function to determine if an error has occurred.<br><br>When the **statusOrRequiredSize** return value returns the buffer size, the status code is not returned. <br><br>To obtain a text description of the status code and additional information about the error condition, call the RFmxWLAN_GetError function.<br><br>The general meaning of the status code is as follows:|

|**Value**|**Meaning**|
| :-: | :-: |
|0|Success|
|Positive Values|Warnings|
|Negative Values|Errors|



# **RFmxWLAN\_BuildOffsetString**
int32 \_\_stdcall RFmxWLAN\_BuildOffsetString (char selectorString[], int32 offsetNumber, int32 selectorStringOutLength, char selectorStringOut[]);
## **Purpose**
Creates the offset string to use as the selector string.
## **Parameters**

|*Input*|||
| :- | :- | :- |
|Name|Type|Description|
|selectorString|char[]|Specifies a selector string comprising of the signal name and result name. If you do not specify the signal name, the default signal instance is used. If you do not specify the result name, the default result instance is used. <br>Example:<br>""<br>"signal::sig1"<br>"result::r1"<br>"signal::sig1/result::r1"<br>You can use the RFmxWLAN_BuildSignalString function to build the selector string.|
|offsetNumber|int32|Specifies the offset number for building the selector string. |
|selectorStringOutLength|int32|Specifies the length of the string that is returned by the **selectorStringOut** parameter. To get the minimum buffer size required to build the selector string, set the **selectorStringOutLength** parameter to 0. |
|*Output*|||
|Name|Type|Description|
|selectorStringOut|char[]|ADD\_PARAM\_DESCRIPTION|
## **Return Value**

|Name|Type|Description|
| :- | :- | :- |
|statusOrRequiredSize|int32|Returns the status code of this operation. The status code either indicates success or describes an error or warning condition. Examine the status code from each call to an RFmx function to determine if an error has occurred.<br><br>When the **statusOrRequiredSize** return value returns the buffer size, the status code is not returned. <br><br>To obtain a text description of the status code and additional information about the error condition, call the RFmxWLAN_GetError function.<br><br>The general meaning of the status code is as follows:|

|**Value**|**Meaning**|
| :-: | :-: |
|0|Success|
|Positive Values|Warnings|
|Negative Values|Errors|



# **RFmxWLAN\_BuildUserString**
int32 \_\_stdcall RFmxWLAN\_BuildUserString (char selectorString[], int32 userNumber, int32 selectorStringOutLength, char selectorStringOut[]);
## **Purpose**
Creates the user string to use as the selector string. 
## **Parameters**

|*Input*|||
| :- | :- | :- |
|Name|Type|Description|
|selectorString|char[]|Specifies a selector string comprising of the signal name and result name. If you do not specify the signal name, the default signal instance is used. If you do not specify the result name, the default result instance is used. <br>Example:<br>""<br>"signal::sig1"<br>"result::r1"<br>"signal::sig1/result::r1"<br>You can use the RFmxWLAN_BuildSignalString function to build the selector string.|
|userNumber|int32|Specifies the user number for building the selector string. |
|selectorStringOutLength|int32|Specifies the length of the string that is returned by the **selectorStringOut** parameter. To get the minimum buffer size required to build the selector string, set the **selectorStringOutLength** parameter to 0. |
|*Output*|||
|Name|Type|Description|
|selectorStringOut|char[]|ADD\_PARAM\_DESCRIPTION|
## **Return Value**

|Name|Type|Description|
| :- | :- | :- |
|statusOrRequiredSize|int32|Returns the status code of this operation. The status code either indicates success or describes an error or warning condition. Examine the status code from each call to an RFmx function to determine if an error has occurred.<br><br>When the **statusOrRequiredSize** return value returns the buffer size, the status code is not returned. <br><br>To obtain a text description of the status code and additional information about the error condition, call the RFmxWLAN_GetError function.<br><br>The general meaning of the status code is as follows:|

|**Value**|**Meaning**|
| :-: | :-: |
|0|Success|
|Positive Values|Warnings|
|Negative Values|Errors|



# **RFmxWLAN\_BuildSegmentString**
int32 \_\_stdcall RFmxWLAN\_BuildSegmentString (char selectorString[], int32 segmentNumber, int32 selectorStringOutLength, char selectorStringOut[]);
## **Purpose**
Creates a segment string.
## **Parameters**

|*Input*|||
| :- | :- | :- |
|Name|Type|Description|
|selectorString|char[]|Specifies a selector string comprising of the signal name and result name. If you do not specify the signal name, the default signal instance is used. If you do not specify the result name, the default result instance is used. <br>Example:<br>""<br>"signal::sig1"<br>"result::r1"<br>"signal::sig1/result::r1"<br>You can use the RFmxWLAN_BuildSignalString function to build the selector string.|
|segmentNumber|int32|Specifies the segment number for building the selector string. |
|selectorStringOutLength|int32|Specifies the length of the string that is returned by the **selectorStringOut** parameter. To get the minimum buffer size required to build the selector string, set the **selectorStringOutLength** parameter to 0. |
|*Output*|||
|Name|Type|Description|
|selectorStringOut|char[]|ADD\_PARAM\_DESCRIPTION|
## **Return Value**

|Name|Type|Description|
| :- | :- | :- |
|statusOrRequiredSize|int32|Returns the status code of this operation. The status code either indicates success or describes an error or warning condition. Examine the status code from each call to an RFmx function to determine if an error has occurred.<br><br>When the **statusOrRequiredSize** return value returns the buffer size, the status code is not returned. <br><br>To obtain a text description of the status code and additional information about the error condition, call the RFmxWLAN_GetError function.<br><br>The general meaning of the status code is as follows:|

|**Value**|**Meaning**|
| :-: | :-: |
|0|Success|
|Positive Values|Warnings|
|Negative Values|Errors|



# **RFmxWLAN\_BuildStreamString**
int32 \_\_stdcall RFmxWLAN\_BuildStreamString (char selectorString[], int32 streamNumber, int32 selectorStringOutLength, char selectorStringOut[]);
## **Purpose**
Creates the stream string.
## **Parameters**

|*Input*|||
| :- | :- | :- |
|Name|Type|Description|
|selectorString|char[]|Specifies a selector string comprising of the signal name and result name. If you do not specify the signal name, the default signal instance is used. If you do not specify the result name, the default result instance is used. <br>Example:<br>""<br>"signal::sig1"<br>"result::r1"<br>"signal::sig1/result::r1"<br>You can use the RFmxWLAN_BuildSignalString function to build the selector string.|
|streamNumber|int32|Specifies the stream number for building the selector string. |
|selectorStringOutLength|int32|Specifies the length of the string that is returned by the **selectorStringOut** parameter. To get the minimum buffer size required to build the selector string, set the **selectorStringOutLength** parameter to 0. |
|*Output*|||
|Name|Type|Description|
|selectorStringOut|char[]|ADD\_PARAM\_DESCRIPTION|
## **Return Value**

|Name|Type|Description|
| :- | :- | :- |
|statusOrRequiredSize|int32|Returns the status code of this operation. The status code either indicates success or describes an error or warning condition. Examine the status code from each call to an RFmx function to determine if an error has occurred.<br><br>When the **statusOrRequiredSize** return value returns the buffer size, the status code is not returned. <br><br>To obtain a text description of the status code and additional information about the error condition, call the RFmxWLAN_GetError function.<br><br>The general meaning of the status code is as follows:|

|**Value**|**Meaning**|
| :-: | :-: |
|0|Success|
|Positive Values|Warnings|
|Negative Values|Errors|



# **RFmxWLAN\_BuildChainString**
int32 \_\_stdcall RFmxWLAN\_BuildChainString (char selectorString[], int32 chainNumber, int32 selectorStringOutLength, char selectorStringOut[]);
## **Purpose**
Creates a chain string.
Use "segment<*n*>" as the selector string to read results from this function.
## **Parameters**

|*Input*|||
| :- | :- | :- |
|Name|Type|Description|
|selectorString|char[]|Specifies a selector string comprising of the signal name, result name, and segment number. If you do not specify the signal name, the default signal instance is used. You can also pass **selectorString** from the RFmxWLAN_BuildSegmentString function as an input to this function. <br>Example:<br>"segment0"<br>"signal::sig1/segment0"<br>"result::r1/segment0"<br>"signal::sig1/result::r1/segment0"<br>You can use the RFmxWLAN Build Segment String function to build the selector string.|
|chainNumber|int32|Specifies the chain number for building the selector string. |
|selectorStringOutLength|int32|Specifies the length of the string that is returned by the **selectorStringOut** parameter. To get the minimum buffer size required to build the selector string, set the **selectorStringOutLength** parameter to 0. |
|*Output*|||
|Name|Type|Description|
|selectorStringOut|char[]|ADD\_PARAM\_DESCRIPTION|
## **Return Value**

|Name|Type|Description|
| :- | :- | :- |
|statusOrRequiredSize|int32|Returns the status code of this operation. The status code either indicates success or describes an error or warning condition. Examine the status code from each call to an RFmx function to determine if an error has occurred.<br><br>When the **statusOrRequiredSize** return value returns the buffer size, the status code is not returned. <br><br>To obtain a text description of the status code and additional information about the error condition, call the RFmxWLAN_GetError function.<br><br>The general meaning of the status code is as follows:|

|**Value**|**Meaning**|
| :-: | :-: |
|0|Success|
|Positive Values|Warnings|
|Negative Values|Errors|




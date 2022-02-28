# ModAcc Configuration Functions
  - [**RFmxLTE\_ModAccCfgAveraging**](#RFmxLTE_ModAccCfgAveraging)
  - [**RFmxLTE\_ModAccCfgSynchronizationModeAndInterval**](#RFmxLTE_ModAccCfgSynchronizationModeAndInterval)
  - [**RFmxLTE\_ModAccCfgEVMUnit**](#RFmxLTE_ModAccCfgEVMUnit)
  - [**RFmxLTE\_ModAccCfgFFTWindowOffset**](#RFmxLTE_ModAccCfgFFTWindowOffset)
  - [**RFmxLTE\_ModAccCfgCommonClockSourceEnabled**](#RFmxLTE_ModAccCfgCommonClockSourceEnabled)
  - [**RFmxLTE\_ModAccCfgFFTWindowPosition**](#RFmxLTE_ModAccCfgFFTWindowPosition)
  - [**RFmxLTE\_ModAccCfgInBandEmissionMaskType**](#RFmxLTE_ModAccCfgInBandEmissionMaskType)
# **RFmxLTE\_ModAccCfgAveraging**
int32 \_\_stdcall RFmxLTE\_ModAccCfgAveraging (niRFmxInstrHandle instrumentHandle, char selectorString[], int32 averagingEnabled, int32 averagingCount);
## **Purpose**
Configures averaging for the ModAcc measurement.
## **Parameters**

|*Input*|||
| :- | :- | :- |
|Name|Type|Description|
|instrumentHandle|niRFmxInstrHandle|Specifies the instrument session. The RFmx obtains this parameter from the RFmxLTE_Initialize) function.|
|selectorString|char[]|Specifies a selector string) comprising of the signal name. If you do not specify the signal name, the default signal instance is used. <br>Example:<br>"signal::sig1"<br>You can use the RFmxLTE_BuildSignalString) function to build the selector string.|
|averagingEnabled|int32|Specifies whether to enable averaging for the measurement. |

|RFMXLTE\_VAL\_MODACC\_AVERAGING\_ENABLED\_FALSE (0) |The measurement is performed on a single acquisition.|
| :- | :- |
|RFMXLTE\_VAL\_MODACC\_AVERAGING\_ENABLED\_TRUE (1) |The measurement is averaged over multiple acquisitions. The number of acquisitions is obtained by the **averagingCount** parameter.|

||||
| :- | :- | :- |
|averagingCount|int32|Specifies the number of acquisitions used for averaging when you set the **averagingEnabled** parameter to RFMXLTE\_VAL\_MODACC\_AVERAGING\_ENABLED\_TRUE. |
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

# **RFmxLTE\_ModAccCfgSynchronizationModeAndInterval**
int32 \_\_stdcall RFmxLTE\_ModAccCfgSynchronizationModeAndInterval (niRFmxInstrHandle instrumentHandle, char selectorString[], int32 synchronizationMode, int32 measurementOffset, int32 measurementLength);
## **Purpose**
Configures the **synchronizationMode**, the **measurementOffset**, and the **measurementLength** parameters of the ModAcc measurement.
Refer to the LTE Modulation Accuracy (ModAcc)) topic for more information about ModAcc measurements.
## **Parameters**

|*Input*|||
| :- | :- | :- |
|Name|Type|Description|
|instrumentHandle|niRFmxInstrHandle|Specifies the instrument session. The RFmx obtains this parameter from the RFmxLTE_Initialize) function.|
|selectorString|char[]|Specifies a selector string) comprising of the signal name. If you do not specify the signal name, the default signal instance is used. <br>Example:<br>"signal::sig1"<br>You can use the RFmxLTE_BuildSignalString) function to build the selector string.|
|synchronizationMode|int32|Specifies whether the measurement is performed from the frame or the slot boundary. <br>When you set the RFMXLTE_ATTR_LINK_DIRECTION) attribute to RFMXLTE\_VAL\_LINK\_DIRECTION\_DOWNLINK, the measurement supports only **frame** synchronization mode.|

|RFMXLTE\_VAL\_MODACC\_SYNCHRONIZATION\_MODE\_FRAME (0) |The frame boundary is detected, and the measurement is performed over the **measurementLength** parameter, starting at the **measurementOffset** parameter from the frame boundary. When you set the RFMXLTE_ATTR_TRIGGER_TYPE) attribute to RFMXLTE\_VAL\_TRIGGER\_TYPE\_DIGITAL\_EDGE, the measurement expects a trigger at the frame boundary.|
| :- | :- |
|RFMXLTE\_VAL\_MODACC\_SYNCHRONIZATION\_MODE\_SLOT (1) |The slot boundary is detected, and the measurement is performed over the **measurementLength** parameter starting at the **measurementOffset** parameter from the slot boundary. When you set the RFMXLTE\_ATTR\_TRIGGER\_TYPE attribute to RFMXLTE\_VAL\_TRIGGER\_TYPE\_DIGITAL\_EDGE, the measurement expects a trigger at any slot boundary.|
|RFMXLTE\_VAL\_MODACC\_SYNCHRONIZATION\_MODE\_MARKER (2) |The measurement expects a marker (trigger) at the frame boundary from the user. The measurement takes advantage of triggered acquisitions to reduce processing resulting in faster measurement time. Measurement is performed over the **measurementLength** parameter starting at the **measurementOffset** parameter from the frame boundary. |

||||
| :- | :- | :- |
|measurementOffset|int32|Specifies the measurement offset, in slots, to skip from the synchronization boundary. The synchronization boundary is specified by the **synchronizationMode** parameter. |
|measurementLength|int32|Specifies the number of slots to be measured. |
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

# **RFmxLTE\_ModAccCfgEVMUnit**
int32 \_\_stdcall RFmxLTE\_ModAccCfgEVMUnit (niRFmxInstrHandle instrumentHandle, char selectorString[], int32 EVMUnit);
## **Purpose**
Configures the units of the EVM results.
## **Parameters**

|*Input*|||
| :- | :- | :- |
|Name|Type|Description|
|instrumentHandle|niRFmxInstrHandle|Specifies the instrument session. The RFmx obtains this parameter from the RFmxLTE_Initialize) function.|
|selectorString|char[]|Specifies a selector string) comprising of the signal name. If you do not specify the signal name, the default signal instance is used. <br>Example:<br>"signal::sig1"<br>You can use the RFmxLTE_BuildSignalString) function to build the selector string.|
|EVMUnit|int32|Specifies the units of the EVM results. |

|RFMXLTE\_VAL\_MODACC\_EVM\_UNIT\_PERCENTAGE (0) |The EVM is reported in percentage.|
| :- | :- |
|RFMXLTE\_VAL\_MODACC\_EVM\_UNIT\_DB (1) |The EVM is reported in dB. |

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

# **RFmxLTE\_ModAccCfgFFTWindowOffset**
int32 \_\_stdcall RFmxLTE\_ModAccCfgFFTWindowOffset (niRFmxInstrHandle instrumentHandle, char selectorString[], float64 FFTWindowOffset);
## **Purpose**
Configures the position of the FFT window that is used to calculate the EVM.
## **Parameters**

|*Input*|||
| :- | :- | :- |
|Name|Type|Description|
|instrumentHandle|niRFmxInstrHandle|Specifies the instrument session. The RFmx obtains this parameter from the RFmxLTE_Initialize) function.|
|selectorString|char[]|Specifies a selector string) comprising of the signal name. If you do not specify the signal name, the default signal instance is used. <br>Example:<br>"signal::sig1"<br>You can use the RFmxLTE_BuildSignalString) function to build the selector string.|
|FFTWindowOffset|float64|Specifies the position of the FFT window that is used to calculate the EVM. The offset is expressed as a percentage of the cyclic prefix length. If you set this parameter to 0, the EVM window starts from the end of cyclic prefix. If you set this parameter to 100, the EVM window starts from the beginning of cyclic prefix. |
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

# **RFmxLTE\_ModAccCfgCommonClockSourceEnabled**
int32 \_\_stdcall RFmxLTE\_ModAccCfgCommonClockSourceEnabled (niRFmxInstrHandle instrumentHandle, char selectorString[], int32 commonClockSourceEnabled);
## **Purpose**
Configures the Reference Clock and specifies whether same Reference Clock is used for local oscillator and D/A converter.
The modacc measurement ignores this function, when you set the RFMXLTE_ATTR_LINK_DIRECTION) attribute to RFMXLTE\_VAL\_LINK\_DIRECTION\_DOWNLINK.
## **Parameters**

|*Input*|||
| :- | :- | :- |
|Name|Type|Description|
|instrumentHandle|niRFmxInstrHandle|Specifies the instrument session. The RFmx obtains this parameter from the RFmxLTE_Initialize) function.|
|selectorString|char[]|Specifies a selector string) comprising of the signal name. If you do not specify the signal name, the default signal instance is used. <br>Example:<br>"signal::sig1"<br>You can use the RFmxLTE_BuildSignalString) function to build the selector string.|
|commonClockSourceEnabled|int32|Specifies whether the same Reference Clock is used for the local oscillator and the D/A converter. When the same Reference Clock is used, the carrier frequency offset is proportional to the Sample Clock error. |

|RFMXLTE\_VAL\_MODACC\_COMMON\_CLOCK\_SOURCE\_ENABLED\_FALSE (0) |The Sample Clock error is estimated independently.|
| :- | :- |
|RFMXLTE\_VAL\_MODACC\_COMMON\_CLOCK\_SOURCE\_ENABLED\_TRUE (1) |The Sample Clock error is estimated from carrier frequency offset. |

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

# **RFmxLTE\_ModAccCfgFFTWindowPosition**
int32 \_\_stdcall RFmxLTE\_ModAccCfgFFTWindowPosition (niRFmxInstrHandle instrumentHandle, char selectorString[], int32 FFTWindowType, float64 FFTWindowOffset, float64 FFTWindowLength);
## **Purpose**
Configures the FFT window position used for an EVM calculation.
Refer to the LTE Modulation Accuracy (ModAcc)) topic for more information about FFT window position.
## **Parameters**

|*Input*|||
| :- | :- | :- |
|Name|Type|Description|
|instrumentHandle|niRFmxInstrHandle|Specifies the instrument session. The RFmx obtains this parameter from the RFmxLTE_Initialize) function.|
|selectorString|char[]|Specifies a selector string) comprising of the signal name. If you do not specify the signal name, the default signal instance is used. <br>Example:<br>"signal::sig1"<br>You can use the RFmxLTE_BuildSignalString) function to build the selector string.|
|FFTWindowType|int32|Specifies the FFT window type used for an EVM calculation. |

|RFMXLTE\_VAL\_MODACC\_FFT\_WINDOW\_TYPE\_3GPP (0) |The maximum EVM between the start window position and the end window position is returned according to the 3GPP specification. The window positions are specified by the **FFTWindowLength** parameter. For more information about the FFT window specification, refer to the *3GPP TS 36.521* specification, Annexe E.3.2. |
| :- | :- |
|RFMXLTE\_VAL\_MODACC\_FFT\_WINDOW\_TYPE\_CUSTOM (1) |Only one FFT window position is used for the EVM calculation. The FFT window position is specified by the **FFTWindowOffset** parameter. |

||||
| :- | :- | :- |
|FFTWindowOffset|float64|Specifies the position of the FFT window used to calculate the EVM. The offset is expressed as a percentage of the cyclic prefix length. If you set this parameter to 0, the EVM window starts from the end of cyclic prefix. If you set this parameter to 100, the EVM window starts from the beginning of cyclic prefix. |
|FFTWindowLength|float64|Specifies the FFT window length. This value is expressed in a percentage of the cyclic prefix length. This parameter is used when you set the **FFTWindowType** parameter to RFMXLTE\_VAL\_MODACC\_FFT\_WINDOW\_TYPE\_3GPP, where you need to calculate the EVM using two different FFT window positions, Delta\_C-W/2, and Delta\_C+W/2. |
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

# **RFmxLTE\_ModAccCfgInBandEmissionMaskType**
int32 \_\_stdcall RFmxLTE\_ModAccCfgInBandEmissionMaskType (niRFmxInstrHandle instrumentHandle, char selectorString[], int32 inBandEmissionMaskType);
## **Purpose**
Configures the **inBandEmissionMaskType** parameter to be used. 
## **Parameters**

|*Input*|||
| :- | :- | :- |
|Name|Type|Description|
|instrumentHandle|niRFmxInstrHandle|Specifies the instrument session. The RFmx obtains this parameter from the RFmxLTE_Initialize) function.|
|selectorString|char[]|Specifies a selector string) comprising of the signal name. If you do not specify the signal name, the default signal instance is used. <br>Example:<br>"signal::sig1"<br>You can use the RFmxLTE_BuildSignalString) function to build the selector string.|
|inBandEmissionMaskType|int32|Specifies the in-band emissions mask type to be used for measuring in-band emission margin (dB) and subblock in-Band emission margin (dB) results. <br>Refer to section 6.5.2.3.5 of the *3GPP 36.521-1* specification for more information.|

|RFMXLTE\_VAL\_MODACC\_IN\_BAND\_EMISSION\_MASK\_TYPE\_RELEASE\_8\_10 (0) |Specifies the mask type to be used for UE, supporting 3GPP Release 8 to 3GPP Release 10 specification.|
| :- | :- |
|RFMXLTE\_VAL\_MODACC\_IN\_BAND\_EMISSION\_MASK\_TYPE\_RELEASE\_11\_ONWARDS (1) |Specifies the mask type to be used for UE, supporting 3GPP Release 11 and higher specification.|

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


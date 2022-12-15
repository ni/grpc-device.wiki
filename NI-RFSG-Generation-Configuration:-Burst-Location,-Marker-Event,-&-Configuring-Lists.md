# Burst Location

# **niRFSG\_SetWaveformBurstStartLocations**
## **C Function Prototype**
ViStatus niRFSG\_SetWaveformBurstStartLocations ComplexI16 (ViSession vi, ViConstString channelName, ViInt32 numberOfLocations, ViReal64\* locations);
## **Purpose**
Configures the burst start locations of waveform that you specify in the **locations** parameter.

**Supported Devices**: PXIe-5820/5830/5831/5832/5840/5841
## **Parameters**

|*Input*||||
| :- | :- | :- | :- |
|Name|Type|Description||
|vi|ViSession|Identifies your instrument session. The ViSession handle is obtained from the [niRFSG_init](javascript:LaunchMergedHelp\('RFSG.chm','CVIRFSG.chm','cviniRFSG_init.html'\)) function or the [niRFSG_InitWithOptions](javascript:LaunchMergedHelp\('RFSG.chm','CVIRFSG.chm','cviniRFSG_InitWithOptions.html'\)) function and identifies a particular instrument session.||
|channelName|ViConstString|<p>Specifies the waveform name and the marker name. </p><p>Example:</p><p>"waveform::waveform0/marker0"</p>||
|numberOfLocations|NIComplexI16[]||Specifies the size of the burst start locations array.|
|locations|ViReal64|Specifies the burst start locations to store in the NI-RFSG session.||
## **Return Value**

|Name|Type|Description|
| :- | :- | :- |
|status|ViStatus|<p>Returns the status code of this operation. The status code either indicates success or describes an error or warning condition. Examine the status code from each call to an instrument driver function to determine if an error occurred. </p><p>To obtain a text description of the error code, call the [niRFSG_GetError](javascript:LaunchMergedHelp\('RFSG.chm','CVIRFSG.chm','cviniRFSG_GetError.html'\)) function.</p><p>The general meaning of the status code is as follows:</p>|

|**Value**|**Meaning**|
| :- | :- |
|0|Success|
|Positive Values|Warnings|
|Negative Values|Errors|



# **niRFSG\_SetWaveformBurstStopLocations**
## **C Function Prototype**
ViStatus niRFSG\_SetWaveformBurstStopLocations (ViSession vi, ViConstString channelName, ViInt32 numberOfLocations, ViReal64\* locations);
## **Purpose**
Configures the burst stop locations of waveform that you specify in the **locations** parameter.

**Supported Devices**: PXIe-5820/5830/5831/5832/5840/5841
## **Parameters**

|*Input*|||
| :- | :- | :- |
|Name|Type|Description|
|vi|ViSession|Identifies your instrument session. The ViSession handle is obtained from the [niRFSG_init](javascript:LaunchMergedHelp\('RFSG.chm','CVIRFSG.chm','cviniRFSG_init.html'\)) function or the [niRFSG_InitWithOptions](javascript:LaunchMergedHelp\('RFSG.chm','CVIRFSG.chm','cviniRFSG_InitWithOptions.html'\)) function and identifies a particular instrument session.|
|channelName|ViConstString|<p>Specifies the waveform name and the marker name. </p><p>Example:</p><p>"waveform::waveform0/marker0"</p>|
|numberOfLocations|ViInt32|Specifies the size of the burst stop locations array.|
|locations|ViReal64|Specifies the burst stop locations to store in the NI-RFSG session.|
## **Return Value**

|Name|Type|Description|
| :- | :- | :- |
|status|ViStatus|<p>Returns the status code of this operation. The status code either indicates success or describes an error or warning condition. Examine the status code from each call to an instrument driver function to determine if an error occurred. </p><p>To obtain a text description of the error code, call the [niRFSG_GetError](javascript:LaunchMergedHelp\('RFSG.chm','CVIRFSG.chm','cviniRFSG_GetError.html'\)) function.</p><p>The general meaning of the status code is as follows:</p>|

|**Value**|**Meaning**|
| :- | :- |
|0|Success|
|Positive Values|Warnings|
|Negative Values|Errors|



# **niRFSG\_GetWaveformBurstStartLocations**
## **C Function Prototype**
ViStatus niRFSG\_GetWaveformBurstStartLocations (ViSession vi, ViConstString channelName, ViInt32 numberOfLocations, ViReal64\* locations, ViInt32\*  requiredSize);
## **Purpose**
Returns the burst start locations of the waveform stored in the NI-RFSG session.

**Supported Devices**: PXIe-5820/5830/5831/5832/5840/5841
## **Parameters**

|*Input*||||
| :- | :- | :- | :- |
|Name|Type|Description||
|vi|ViSession|Identifies your instrument session. The ViSession handle is obtained from the [niRFSG_init](javascript:LaunchMergedHelp\('RFSG.chm','CVIRFSG.chm','cviniRFSG_init.html'\)) function or the [niRFSG_InitWithOptions](javascript:LaunchMergedHelp\('RFSG.chm','CVIRFSG.chm','cviniRFSG_InitWithOptions.html'\)) function and identifies a particular instrument session.||
|channelName|ViConstString|<p>Specifies the waveform name and the marker name. </p><p>Example:</p><p>"waveform::waveform0/marker0"</p>||
|data|NIComplexI16[]||Specifies the size of the burst start locations array.|
|*Output*||||
|Name|Type|Description||
|locations|ViReal64|Returns the burst start locations stored in the NI-RFSG session for the waveform that you specified in the **channelName** parameter..||
|requiredSize|ViInt32\*|Returns the required size for the output array if you pass NULL to **Locations** parameter. ||
## **Return Value**

|Name|Type|Description|
| :- | :- | :- |
|status|ViStatus|<p>Returns the status code of this operation. The status code either indicates success or describes an error or warning condition. Examine the status code from each call to an instrument driver function to determine if an error occurred. </p><p>To obtain a text description of the error code, call the [niRFSG_GetError](javascript:LaunchMergedHelp\('RFSG.chm','CVIRFSG.chm','cviniRFSG_GetError.html'\)) function.</p><p>The general meaning of the status code is as follows:</p>|

|**Value**|**Meaning**|
| :- | :- |
|0|Success|
|Positive Values|Warnings|
|Negative Values|Errors|



# **niRFSG\_GetWaveformBurstStopLocations**
## **C Function Prototype**
ViStatus niRFSG\_GetWaveformBurstStopLocations (ViSession vi, ViConstString channelName, ViInt32 numberOfLocations, ViReal64\* locations, ViInt32\*  requiredSize);
## **Purpose**
Returns the burst stop locations of the waveform stored in the NI-RFSG session.

**Supported Devices**: PXIe-5820/5830/5831/5832/5840/5841
## **Parameters**

|*Input*||||
| :- | :- | :- | :- |
|Name|Type|Description||
|vi|ViSession|Identifies your instrument session. The ViSession handle is obtained from the [niRFSG_init](javascript:LaunchMergedHelp\('RFSG.chm','CVIRFSG.chm','cviniRFSG_init.html'\)) function or the [niRFSG_InitWithOptions](javascript:LaunchMergedHelp\('RFSG.chm','CVIRFSG.chm','cviniRFSG_InitWithOptions.html'\)) function and identifies a particular instrument session.||
|channelName|ViConstString|<p>Specifies the waveform name and the marker name. </p><p>Example:</p><p>"waveform::waveform0/marker0"</p>||
|numberOfLocations|NIComplexI16[]||Specifies the size of the burst stop locations array.|
|*Output*||||
|Name|Type|Description||
|locations|ViReal64|Returns the burst stop locations stored in the NI-RFSG session for the waveform that you specified in the **channelName** parameter.||
|requiredSize|ViInt32\*|Returns the required size for the output array if you pass NULL to **Locations** parameter. ||
## **Return Value**

|Name|Type|Description|
| :- | :- | :- |
|status|ViStatus|<p>Returns the status code of this operation. The status code either indicates success or describes an error or warning condition. Examine the status code from each call to an instrument driver function to determine if an error occurred. </p><p>To obtain a text description of the error code, call the [niRFSG_GetError](javascript:LaunchMergedHelp\('RFSG.chm','CVIRFSG.chm','cviniRFSG_GetError.html'\)) function.</p><p>The general meaning of the status code is as follows:</p>|

|**Value**|**Meaning**|
| :- | :- |
|0|Success|
|Positive Values|Warnings|
|Negative Values|Errors|



# Marker Event

# **niRFSG\_SetWaveformMarkerEventLocations**
## **C Function Prototype**
ViStatus niRFSG\_SetWaveformMarkerEventLocations (ViSession vi, ViConstString channelName, ViInt32 numberOfLocations, ViReal64\* locations);
## **Purpose**
Configures the marker locations associated with waveform and marker in the NI-RFSG session.

**Supported Devices**: PXIe-5820/5830/5831/5832/5840/5841
## **Parameters**

|*Input*|||
| :- | :- | :- |
|Name|Type|Description|
|vi|ViSession|Identifies your instrument session. The ViSession handle is obtained from the [niRFSG_init](javascript:LaunchMergedHelp\('RFSG.chm','CVIRFSG.chm','cviniRFSG_init.html'\)) function or the [niRFSG_InitWithOptions](javascript:LaunchMergedHelp\('RFSG.chm','CVIRFSG.chm','cviniRFSG_InitWithOptions.html'\)) function and identifies a particular instrument session.|
|channelName|ViConstString|<p>Specifies the waveform name and the marker name. </p><p>Example:</p><p>"waveform::waveform0/marker0"</p>|
|numberOfLocations|NIComplexI16[]|Specifies the size of the locations array.|
|locations|ViReal64|Specifies the marker location to store in the NI-RFSG database.|
## **Return Value**

|Name|Type|Description|
| :- | :- | :- |
|status|ViStatus|<p>Returns the status code of this operation. The status code either indicates success or describes an error or warning condition. Examine the status code from each call to an instrument driver function to determine if an error occurred. </p><p>To obtain a text description of the error code, call the [niRFSG_GetError](javascript:LaunchMergedHelp\('RFSG.chm','CVIRFSG.chm','cviniRFSG_GetError.html'\)) function.</p><p>The general meaning of the status code is as follows:</p>|

|**Value**|**Meaning**|
| :- | :- |
|0|Success|
|Positive Values|Warnings|
|Negative Values|Errors|



# **niRFSG\_GetWaveformMarkerEventLocations**
## **C Function Prototype**
ViStatus niRFSG\_GetWaveformMarkerEventLocations (ViSession vi, ViConstString channelName, ViInt32 numberOfLocations, ViReal64\* locations, ViInt32\*  requiredSize);

Purpose

Returns the marker locations associated with the waveform and the marker stored in the NI-RFSG session.

**Supported Devices**: PXIe-5820/5830/5831/5832/5840/5841
## **Parameters**

|*Input*|||
| :- | :- | :- |
|Name|Type|Description|
|vi|ViSession|Identifies your instrument session. The ViSession handle is obtained from the [niRFSG_init](javascript:LaunchMergedHelp\('RFSG.chm','CVIRFSG.chm','cviniRFSG_init.html'\)) function or the [niRFSG_InitWithOptions](javascript:LaunchMergedHelp\('RFSG.chm','CVIRFSG.chm','cviniRFSG_InitWithOptions.html'\)) function and identifies a particular instrument session.|
|channelName|ViConstString|<p>Specifies the waveform name and the marker name. </p><p>Example:</p><p>"waveform::waveform0/marker0"</p>|
|numberOfLocations|NIComplexI16[]|Specifies the size of the locations array.|
|*Output*|||
|Name|Type|Description|
|locations|ViReal64|Returns the marker locations stored in the NI-RFSG database for the channel you specified in the **channelName** parameter.|
|requiredSize|ViInt32\*|Returns the required size for the output array if you pass NULL to **Locations** parameter. |
## **Return Value**

|Name|Type|Description|
| :- | :- | :- |
|status|ViStatus|<p>Returns the status code of this operation. The status code either indicates success or describes an error or warning condition. Examine the status code from each call to an instrument driver function to determine if an error occurred. </p><p>To obtain a text description of the error code, call the [niRFSG_GetError](javascript:LaunchMergedHelp\('RFSG.chm','CVIRFSG.chm','cviniRFSG_GetError.html'\)) function.</p><p>The general meaning of the status code is as follows:</p>|

|**Value**|**Meaning**|
| :- | :- |
|0|Success|
|Positive Values|Warnings|
|Negative Values|Errors|



# Configure List

# **niRFSG\_CreateConfigurationList**
## **C Function Prototype**
ViStatus niRFSG\_CreateConfigurationList (ViSession vi, ViConstString listName, ViInt32 numberOfAttributes, const ViAttr configurationListAttributes[], ViBoolean setAsActiveList);
## **Purpose**
Creates an empty configuration list. Use the [NIRFSG_ATTR_ACTIVE_CONFIGURATION_LIST](javascript:LaunchMergedHelp\('RFSG.chm','CVIRFSG.chm','NIRFSG_ATTR_ACTIVE_CONFIGURATION_LIST.html'\)) attribute to enable a configuration list created by this function. Call the [niRFSG_CreateConfigurationListStep](javascript:LaunchMergedHelp\('RFSG.chm','CVIRFSG.chm','cviniRFSG_CreateConfigurationListStep.html'\)) function to add steps to the configuration list.

**Supported Devices**: PXIe-5644/5645/5646, PXIe-5650/5651/5652, PXIe-5653/5654/5654 with PXIe-5696, PXIe-5673E, PXIe-5820/5830/5831/5832/5840/5841

**Related Topics**

RF List Mode

Using RF List Mode
## **Parameters**

|*Input*|||
| :- | :- | :- |
|Name|Type|Description|
|vi|ViSession|Identifies your instrument session. The ViSession handle is obtained from the [niRFSG_init](javascript:LaunchMergedHelp\('RFSG.chm','CVIRFSG.chm','cviniRFSG_init.html'\)) function or the [niRFSG_InitWithOptions](javascript:LaunchMergedHelp\('RFSG.chm','CVIRFSG.chm','cviniRFSG_InitWithOptions.html'\)) function and identifies a particular instrument session.|
|listName|ViConstString|Specifies the name of the configuration list. This string is case-insensitive and alphanumeric, and it cannot contain spaces or use reserved words.|
|numberOfAttributes|const ViInt32|Specifies size of the **configurationListAttributes** parameter. |
|configurationListAttributes|const ViAttr[]|Specifies the attributes that you intend to change between configuration list steps. Calling the niRFSG\_CreateConfigurationList function allocates space for each of the configuration list attributes. When you use an NI-RFSG Set attribute function to set one of the attributes in the configuration list, that attribute is set for one of the configuration list steps. Use the NIRFSG_ATTR_ACTIVE_CONFIGURATION_LIST_STEP attribute to specify which configuration list step to configure.<br><br>You can include the following attributes in your configuration list based on your device:|

|**Attribute**|**PXIe5644/5646**|**PXIe5645**|**PXIe5650/5651/5652**|**PXIe5653**|**PXIe5654**|**PXIe5654/5654 with PXIe5696**|**PXIe5673E**|**PXIe5820**|**PXIe5830/5831/5832**|**PXIe5840/5841**|
| :-: | :-: | :-: | :-: | :-: | :-: | :-: | :-: | :-: | :-: | :-: |
|NIRFSG_ATTR_ALC_CONTROL||||||✓|||||
|NIRFSG_ATTR_AMP_PATH||||||✓|||||
|NIRFSG_ATTR_AMPLITUDE_SETTLING|||||✓|✓||✓|✓|✓|
|NIRFSG_ATTR_ATTENUATOR_SETTING||||||✓|||||
|NIRFSG_ATTR_AUTO_POWER_SEARCH||||||✓|||||
|NIRFSG_ATTR_ARB_DIGITAL_GAIN|✓|✓||||||✓|✓|✓|
|NIRFSG_ATTR_EXTERNAL_GAIN||||||||✓|✓|✓|
|NIRFSG_ATTR_FREQUENCY|✓|✓|✓|✓|✓|✓|✓|✓||✓|
|NIRFSG_ATTR_FREQUENCY_SETTLING|||✓|✓|✓|✓|✓|||✓|
|NIRFSG_ATTR_IQ_OUT_PORT_CARRIER_FREQUENCY||✓||||||✓|||
|NIRFSG_ATTR_IQ_OUT_PORT_COMMON_MODE_OFFSET||✓||||||✓|||
|NIRFSG_ATTR_IQ_OUT_PORT_LEVEL||✓||||||✓|||
|NIRFSG_ATTR_IQ_OUT_PORT_OFFSET||✓||||||✓|||
|NIRFSG_ATTR_OUTPUT_ENABLED|||||✓|✓|||||
|NIRFSG_ATTR_PHASE_OFFSET|✓|✓|✓|✓|||✓|✓|✓|✓|
|NIRFSG_ATTR_POWER_LEVEL|✓|✓|✓||✓|✓|✓||✓|✓|
|NIRFSG_ATTR_ARB_PRE_FILTER_GAIN|||||||✓|✓|✓|✓|
|NIRFSG_ATTR_PULSE_MODULATION_ENABLED|||||✓|✓|✓||||
|NIRFSG_ATTR_SELECTED_PORTS|||||||||✓||
|NIRFSG_ATTR_SIGNAL_BANDWIDTH||||||||✓||✓|
|NIRFSG_ATTR_TIMER_EVENT_INTERVAL|✓|✓|✓||✓|✓|✓|✓|✓|✓|
|NIRFSG_ATTR_UPCONVERTER_CENTER_FREQUENCY|✓|✓|||||✓|||✓|
|NIRFSG_ATTR_UPCONVERTER_CENTER_FREQUENCY_OFFSET||||||||||✓|

|Name|Type|Description|
| :- | :- | :- |
setAsActiveList|ViBoolean|Sets this list as the NIRFSG\_ATTR\_ACTIVE\_CONFIGURATION\_LIST attribute when this parameter is enabled. NI recommends that you set this parameter to VI\_TRUE when creating the list.|
## **Return Value**

|Name|Type|Description|
| :- | :- | :- |
|status|ViStatus|<p>Returns the status code of this operation. The status code either indicates success or describes an error or warning condition. Examine the status code from each call to an instrument driver function to determine if an error occurred. </p><p>To obtain a text description of the error code, call the [niRFSG_GetError](javascript:LaunchMergedHelp\('RFSG.chm','CVIRFSG.chm','cviniRFSG_GetError.html'\)) function.</p><p>The general meaning of the status code is as follows:</p>|

|**Value**|**Meaning**|
| :- | :- |
|0|Success|
|Positive Values|Warnings|
|Negative Values|Errors|


# **niRFSG\_CreateConfigurationListStep**
## **C Function Prototype**
ViStatus niRFSG\_CreateConfigurationListStep (ViSession vi, ViBoolean setAsActiveStep);
## **Purpose**
Creates a new configuration list step in the configuration list specified by the [NIRFSG_ATTR_ACTIVE_CONFIGURATION_LIST](javascript:LaunchMergedHelp\('RFSG.chm','CVIRFSG.chm','NIRFSG_ATTR_ACTIVE_CONFIGURATION_LIST.html'\)) attribute. When you create a configuration list step, a new instance of each attribute specified by the configuration list attributes is created. Configuration list attributes are specified when a configuration list is created. The new instance of an attribute can be accessed with any Set attribute function using the NIRFSG\_ATTR\_ACTIVE\_CONFIGURATION\_LIST and [NIRFSG_ATTR_ACTIVE_CONFIGURATION_LIST_STEP](javascript:LaunchMergedHelp\('RFSG.chm','CVIRFSG.chm','NIRFSG_ATTR_ACTIVE_CONFIGURATION_LIST_STEP.html'\)) attributes.

**Supported Devices**: PXIe-5644/5645/5646, PXIe-5650/5651/5652, PXIe-5653/5654/5654 with PXIe-5696, PXIe-5673E, PXIe-5820/5830/5831/5832/5840/5841

**Related Topics**

RF List Mode

Using RF List Mode
## **Parameters**

|*Input*|||
| :- | :- | :- |
|Name|Type|Description|
|vi|ViSession|Identifies your instrument session. The ViSession handle is obtained from the [niRFSG_init](javascript:LaunchMergedHelp\('RFSG.chm','CVIRFSG.chm','cviniRFSG_init.html'\)) function or the [niRFSG_InitWithOptions](javascript:LaunchMergedHelp\('RFSG.chm','CVIRFSG.chm','cviniRFSG_InitWithOptions.html'\)) function and identifies a particular instrument session.|
|setAsActiveStep|ViBoolean|Sets this step as the [NIRFSG_ATTR_ACTIVE_CONFIGURATION_LIST_STEP](javascript:LaunchMergedHelp\('rfsg.chm','cvirfsg.chm','NIRFSG_ATTR_ACTIVE_CONFIGURATION_LIST_STEP.html'\)) attribute list specified by the [NIRFSG_ATTR_ACTIVE_CONFIGURATION_LIST](javascript:LaunchMergedHelp\('rfsg.chm','cvirfsg.chm','NIRFSG_ATTR_ACTIVE_CONFIGURATION_LIST.html'\)) attribute. NI recommends that you set this parameter to VI\_TRUE when creating the list steps.|
## **Return Value**

|Name|Type|Description|
| :- | :- | :- |
|status|ViStatus|<p>Returns the status code of this operation. The status code either indicates success or describes an error or warning condition. Examine the status code from each call to an instrument driver function to determine if an error occurred. </p><p>To obtain a text description of the error code, call the [niRFSG_GetError](javascript:LaunchMergedHelp\('RFSG.chm','CVIRFSG.chm','cviniRFSG_GetError.html'\)) function.</p><p>The general meaning of the status code is as follows:</p>|

|**Value**|**Meaning**|
| :- | :- |
|0|Success|
|Positive Values|Warnings|
|Negative Values|Errors|



# **niRFSG\_CheckIfConfigurationListExists**
## **C Function Prototype**
ViStatus niRFSG\_CheckIfConfigurationListExists (ViSession vi, ViConstString listName, ViBoolean\* listExists);
## **Purpose**
Returns whether the configuration list that you specify as **listName** exists.

**Supported Devices**: PXIe-5650/5651/5652, PXIe-5654/5654 with PXIe-5696, PXIe-5673E, PXIe-5820/5830/5831/5832/5840/5841
## **Parameters**

|*Input*|||
| :- | :- | :- |
|Name|Type|Description|
|vi|ViSession|Identifies your instrument session. The ViSession handle is obtained from the [niRFSG_init](javascript:LaunchMergedHelp\('RFSG.chm','CVIRFSG.chm','cviniRFSG_init.html'\)) function or the [niRFSG_InitWithOptions](javascript:LaunchMergedHelp\('RFSG.chm','CVIRFSG.chm','cviniRFSG_InitWithOptions.html'\)) function and identifies a particular instrument session.|
|listName|ViConstString|Specifies the name of the configuration list. This string is case-insensitive.|
|*Output*|||
|Name|Type|Description|
|listExists|ViBoolean\*|Returns VI\_TRUE if the configuration list exists. <br><br>**Defined Values**: |

|VI\_TRUE|The configuration list exists.|
| :- | :- |
|VI\_FALSE|The configuration list does not exist.|


## **Return Value**

|Name|Type|Description|
| :- | :- | :- |
|status|ViStatus|<p>Returns the status code of this operation. The status code either indicates success or describes an error or warning condition. Examine the status code from each call to an instrument driver function to determine if an error occurred. </p><p>To obtain a text description of the error code, call the [niRFSG_GetError](javascript:LaunchMergedHelp\('RFSG.chm','CVIRFSG.chm','cviniRFSG_GetError.html'\)) function.</p><p>The general meaning of the status code is as follows:</p>|

|**Value**|**Meaning**|
| :- | :- |
|0|Success|
|Positive Values|Warnings|
|Negative Values|Errors|



# **niRFSG\_DeleteConfigurationList**
## **C Function Prototype**
ViStatus niRFSG\_DeleteConfigurationList (ViSession vi, ViConstString listName);
## **Purpose**
Deletes a previously created configuration list and all the configuration list steps in the specified configuration list. When a configuration list step is deleted, all the instances of the attributes associated with the configuration list step are also removed. When you delete the active configuration list, NI-RFSG automatically resets the [NIRFSG_ATTR_ACTIVE_CONFIGURATION_LIST](javascript:LaunchMergedHelp\('RFSG.chm','CVIRFSG.chm','NIRFSG_ATTR_ACTIVE_CONFIGURATION_LIST.html'\)) attribute to "" (empty string), which indicates no list is active, and the [NIRFSG_ATTR_ACTIVE_CONFIGURATION_LIST_STEP](javascript:LaunchMergedHelp\('RFSG.chm','CVIRFSG.chm','NIRFSG_ATTR_ACTIVE_CONFIGURATION_LIST_STEP.html'\)) attribute to 0.

**Supported Devices**: PXIe-5644/5645/5646, PXIe-5650/5651/5652, PXIe-5653/5654/5654 with PXIe-5696, PXIe-5673E, PXIe-5820/5830/5831/5832/5840/5841

**Related Topics**

RF List Mode
## **Parameters**

|*Input*|||
| :- | :- | :- |
|Name|Type|Description|
|vi|ViSession|Identifies your instrument session. The ViSession handle is obtained from the [niRFSG_init](javascript:LaunchMergedHelp\('RFSG.chm','CVIRFSG.chm','cviniRFSG_init.html'\)) function or the [niRFSG_InitWithOptions](javascript:LaunchMergedHelp\('RFSG.chm','CVIRFSG.chm','cviniRFSG_InitWithOptions.html'\)) function and identifies a particular instrument session.|
|listName|ViConstString|Specifies the name of the configuration list. This string is case-insensitive and alphanumeric, and it cannot contain spaces or use reserved words.|
## **Return Value**

|Name|Type|Description|
| :- | :- | :- |
|status|ViStatus|<p>Returns the status code of this operation. The status code either indicates success or describes an error or warning condition. Examine the status code from each call to an instrument driver function to determine if an error occurred. </p><p>To obtain a text description of the error code, call the [niRFSG_GetError](javascript:LaunchMergedHelp\('RFSG.chm','CVIRFSG.chm','cviniRFSG_GetError.html'\)) function.</p><p>The general meaning of the status code is as follows:</p>|

|**Value**|**Meaning**|
| :- | :- |
|0|Success|
|Positive Values|Warnings|
|Negative Values|Errors|


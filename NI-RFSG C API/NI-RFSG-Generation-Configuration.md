# Generation Configuration
  - [**Configure Waveform**](#configure-waveform)
    - [**niRFSG\_ConfigureGenerationMode**](#niRFSG_ConfigureGenerationMode)
    - [**niRFSG\_WriteArbWaveform**](#niRFSG_WriteArbWaveform)
    - [**niRFSG\_WriteArbWaveformF32**](#niRFSG_WriteArbWaveformF32)
    - [**niRFSG\_WriteArbWaveformComplexF64**](#niRFSG_WriteArbWaveformComplexF64)
    - [**niRFSG\_WriteArbWaveformComplexF32**](#niRFSG_WriteArbWaveformComplexF32)
    - [**niRFSG\_WriteArbWaveformComplexI16**](#niRFSG_WriteArbWaveformComplexI16)
    - [**niRFSG\_CheckIfWaveformExists**](#niRFSG_CheckIfWaveformExists)
    - [**niRFSG\_ReadAndDownloadWaveformFromFileTDMS**](#niRFSG_ReadAndDownloadWaveformFromFileTDMS)
    - [**niRFSG\_SelectArbWaveform**](#niRFSG_SelectArbWaveform)
    - [**niRFSG\_ClearArbWaveform**](#niRFSG_ClearArbWaveform)
    - [**niRFSG\_ClearAllArbWaveforms**](#niRFSG_ClearAllArbWaveforms)
    - [**niRFSG\_ConfigureDigitalModulationUserDefinedWaveform**](#niRFSG_ConfigureDigitalModulationUserDefinedWaveform)
    - [**niRFSG\_AllocateArbWaveform**](#niRFSG_AllocateArbWaveform)
    - [**niRFSG\_ConfigureSignalBandwidth**](#niRFSG_ConfigureSignalBandwidth)
    - [**niRFSG\_SetArbWaveformNextWritePosition**](#niRFSG_SetArbWaveformNextWritePosition)
    - [**niRFSG\_ConfigurePowerLevelType**](#niRFSG_ConfigurePowerLevelType)
    - [**Burst Location**](#burst-location)
      - [**niRFSG\_SetWaveformBurstStartLocations**](#niRFSG_SetWaveformBurstStartLocations)
      - [**niRFSG\_SetWaveformBurstStopLocations**](#niRFSG_SetWaveformBurstStopLocations)
      - [**niRFSG\_GetWaveformBurstStartLocations**](#niRFSG_GetWaveformBurstStartLocations)
      - [**niRFSG\_GetWaveformBurstStopLocations**](#niRFSG_GetWaveformBurstStopLocations)
    - [**Marker Event**](#marker-event)
      - [**niRFSG\_SetWaveformMarkerEventLocations**](#niRFSG_SetWaveformMarkerEventLocations)
      - [**niRFSG\_GetWaveformMarkerEventLocations**](#niRFSG_GetWaveformMarkerEventLocations)
  - [**Configure List**](#configure-list)
    - [**niRFSG\_CreateConfigurationList**](#niRFSG_CreateConfigurationList)
    - [**niRFSG\_CreateConfigurationListStep**](#niRFSG_CreateConfigurationListStep)
    - [**niRFSG\_CheckIfConfigurationListExists**](#niRFSG_CheckIfConfigurationListExists)
    - [**niRFSG\_DeleteConfigurationList**](#niRFSG_DeleteConfigurationList)
  - [**Configure Trigger**](#configure-trigger)
    - [**Start Trigger**](#start-trigger)
      - [**niRFSG\_ConfigureSoftwareStartTrigger**](#niRFSG_ConfigureSoftwareStartTrigger)
      - [**niRFSG\_ConfigureDigitalEdgeStartTrigger**](#niRFSG_ConfigureDigitalEdgeStartTrigger)
      - [**niRFSG\_ConfigureP2PEndpointFullnessStartTrigger**](#niRFSG_ConfigureP2PEndpointFullnessStartTrigger)
      - [**niRFSG\_DisableStartTrigger**](#niRFSG_DisableStartTrigger)
    - [**Script Trigger**](#script-trigger)
      - [**niRFSG\_ConfigureSoftwareScriptTrigger**](#niRFSG_ConfigureSoftwareScriptTrigger)
      - [**niRFSG\_ConfigureDigitalEdgeScriptTrigger**](#niRFSG_ConfigureDigitalEdgeScriptTrigger)
      - [**niRFSG\_ConfigureDigitalLevelScriptTrigger**](#niRFSG_ConfigureDigitalLevelScriptTrigger)
      - [**niRFSG\_DisableScriptTrigger**](#niRFSG_DisableScriptTrigger)
    - [**niRFSG\_SendSoftwareEdgeTrigger**](#niRFSG_SendSoftwareEdgeTrigger)
    - [**niRFSG\_ConfigureDigitalEdgeConfigurationListStepTrigger**](#niRFSG_ConfigureDigitalEdgeConfigurationListStepTrigger)
    - [**niRFSG\_DisableConfigurationListStepTrigger**](#niRFSG_DisableConfigurationListStepTrigger)
    - [**niRFSG\_GetTerminalName**](#niRFSG_GetTerminalName)
  - [**Configure Clock**](#configure-clock)
    - [**niRFSG\_ConfigureRefClock**](#niRFSG_ConfigureRefClock)
    - [**niRFSG\_ConfigurePXIChassisClk10**](#niRFSG_ConfigurePXIChassisClk10)
    - [**niRFSG\_ExportSignal**](#niRFSG_ExportSignal)
  - [**De-embedding**](#de-embedding)
    - [**niRFSG\_CreateDeembeddingSparameterTableS2PFile**](#niRFSG_CreateDeembeddingSparameterTableS2PFile)
    - [**niRFSG\_CreateDeembeddingSparameterTableArray**](#niRFSG_CreateDeembeddingSparameterTableArray)
    - [**niRFSG\_DeleteDeembeddingTable**](#niRFSG_DeleteDeembeddingTable)
    - [**niRFSG\_DeleteAllDeembeddingTables**](#niRFSG_DeleteAllDeembeddingTables)
    - [**niRFSG\_ConfigureDeembeddingTableInterpolationNearest**](#niRFSG_ConfigureDeembeddingTableInterpolationNearest)
    - [**niRFSG\_ConfigureDeembeddingTableInterpolationLinear**](#niRFSG_ConfigureDeembeddingTableInterpolationLinear)
    - [**niRFSG\_ConfigureDeembeddingTableInterpolationSpline**](#niRFSG_ConfigureDeembeddingTableInterpolationSpline)
    - [**niRFSG\_GetDeembeddingSparameters**](#niRFSG_GetDeembeddingSparameters)
  - [**Peer To Peer (P2P)**](#peer-to-peer-(P2P))
    - [**niRFSG\_GetStreamEndpointHandle**](#niRFSG_GetStreamEndpointHandle)
    - [**niRFSG\_WriteP2PEndpointI16**](#niRFSG_WriteP2PEndpointI16)
  - [**Scripting**](#scripting)
    - [**niRFSG\_CheckIfScriptExists**](#niRFSG_CheckIfScriptExists)
    - [**niRFSG\_WriteScript**](#niRFSG_WriteScript)
  - [**niRFSG\_ConfigureOutputEnabled**](#niRFSG_ConfigureOutputEnabled)
  - [**niRFSG\_ConfigureIQEnabled**](#niRFSG_ConfigureIQEnabled)
  - [**Set/Get/Check Attribute**](#set/get/check-attribute)
    - [**Set Attribute**](#set-attribute)
      - [**niRFSG\_SetAttributeViInt32**](#niRFSG_SetAttributeViInt32)
      - [**niRFSG\_SetAttributeViInt64**](#niRFSG_SetAttributeViInt64)
      - [**niRFSG\_SetAttributeViReal64**](#niRFSG_SetAttributeViReal64)
      - [**niRFSG\_SetAttributeViString**](#niRFSG_SetAttributeViString)
      - [**niRFSG\_SetAttributeViBoolean**](#niRFSG_SetAttributeViBoolean)
      - [**niRFSG\_SetAttributeViSession**](#niRFSG_SetAttributeViSession)
    - [**Get Attribute**](#get-attribute)
      - [**niRFSG\_GetAttributeViInt32**](#niRFSG_GetAttributeViInt32)
      - [**niRFSG\_GetAttributeViInt64**](#niRFSG_GetAttributeViInt64)
      - [**niRFSG\_GetAttributeViReal64**](#niRFSG_GetAttributeViReal64)
      - [**niRFSG\_GetAttributeViString**](#niRFSG_GetAttributeViString)
      - [**niRFSG\_GetAttributeViBoolean**](#niRFSG_GetAttributeViBoolean)
      - [**niRFSG\_GetAttributeViSession**](#niRFSG_GetAttributeViSession)
    - [**Check Attribute**](#check-attribute)
      - [**niRFSG\_CheckAttributeViInt32**](#niRFSG_CheckAttributeViInt32)
      - [**niRFSG\_CheckAttributeViInt64**](#niRFSG_CheckAttributeViInt64)
      - [**niRFSG\_CheckAttributeViReal64**](#niRFSG_CheckAttributeViReal64)
      - [**niRFSG\_CheckAttributeViString**](#niRFSG_CheckAttributeViString)
      - [**niRFSG\_CheckAttributeViBoolean**](#niRFSG_CheckAttributeViBoolean)
      - [**niRFSG\_CheckAttributeViSession**](#niRFSG_CheckAttributeViSession)
    - [**niRFSG\_ResetAttribute**](#niRFSG_ResetAttribute)
# Configure Waveform

# **niRFSG\_ConfigureGenerationMode**
## **C Function Prototype**
ViStatus niRFSG\_ConfigureGenerationMode (ViSession vi, ViInt32 generationMode);
## **Purpose**
Configures the NI-RFSG device to generate a continuous sine tone (CW), apply I/Q (vector) modulation to the RF output signal, or generate arbitrary waveforms according to scripts. The NI-RFSG device must be in the Configuration state before you call this function.

**Supported Devices**: PXIe-5644/5645/5646, PXI/PXIe-5650/5651/5652, PXIe-5653/5654/5654 with PXIe-5696, PXI-5670/5671, PXIe-5672/5673/5673E, PXIe-5820/5830/5831/5832/5840/5841 

**Related Topics**

Assigning Properties or Attributes to a Waveform

Scripting Instructions—Refer to this topic for more information about VST restrictions on scripts.
## **Parameters**

|*Input*|||
| :- | :- | :- |
|Name|Type|Description|
|vi|ViSession|Identifies your instrument session. The ViSession handle is obtained from the [niRFSG_init](javascript:LaunchMergedHelp\('RFSG.chm','CVIRFSG.chm','cviniRFSG_init.html'\)) function or the [niRFSG_InitWithOptions](javascript:LaunchMergedHelp\('RFSG.chm','CVIRFSG.chm','cviniRFSG_InitWithOptions.html'\)) function and identifies a particular instrument session.|
|generationMode|ViInt32|<p>Specifies the mode used by NI-RFSG for generating an RF output signal.</p><p>**Defined Values:**</p>|

|NIRFSG\_VAL\_CW|Configures the RF signal generator to generate a CW signal.|
| :- | :- |
|NIRFSG\_VAL\_ARB\_WAVEFORM|Configures the RF signal generator to generate arbitrary waveforms.|
|NIRFSG\_VAL\_SCRIPT|Configures the RF signal generator to generate arbitrary waveforms as directed by scripts.|

|||<p></p><p>**Default Value**: NIRFSG\_VAL\_CW</p><p><br></p>|
| :- | :- | :- |

|![ ](Aspose.Words.f64c409b-e43e-449e-924e-6094cc6b89d4.001.png)|**Note**  For the PXI/PXIe-5650/5651/5652, PXIe-5653/5654/5654 with PXIe-5696, only NIRFSG\_VAL\_CW is supported.|
| :- | :- |

| :- | :- | :- |

|![ ](Aspose.Words.f64c409b-e43e-449e-924e-6094cc6b89d4.001.png)|**Note**  If you are using an RF vector signal transceiver (VST) device, some script instructions may not be supported.|
| :- | :- |

| :- | :- | :- |
## **Return Value**

|Name|Type|Description|
| :- | :- | :- |
|status|ViStatus|<p>Returns the status code of this operation. The status code either indicates success or describes an error or warning condition. Examine the status code from each call to an instrument driver function to determine if an error occurred. </p><p>To obtain a text description of the error code, call the [niRFSG_GetError](javascript:LaunchMergedHelp\('RFSG.chm','CVIRFSG.chm','cviniRFSG_GetError.html'\)) function.</p><p>The general meaning of the status code is as follows:</p>|

|**Value**|**Meaning**|
| :- | :- |
|0|Success|
|Positive Values|Warnings|
|Negative Values|Errors|

| :- | :- | :- |

# **niRFSG\_WriteArbWaveform**
## **C Function Prototype**
ViStatus niRFSG\_WriteArbWaveform (ViSession vi, ViConstString waveformName, ViInt32 numberOfSamples, ViReal64[] iData, ViReal64[] qData, ViBoolean moreDataPending);
## **Purpose**
Writes an arbitrary waveform to the NI-RFSG device. This function configures the I and Q vectors of a complex baseband signal. If the waveform to write is already allocated using the [niRFSG_AllocateArbWaveform](javascript:LaunchMergedHelp\('RFSG.chm','CVIRFSG.chm','cviniRFSG_allocateArbWaveform.html'\)) function, the **moreDataPending** parameter is ignored. The PXI-5670/5671 must be in the Configuration state before you call this function. When streaming is enabled, you can call this function when the PXIe-5672/5673/5673E and PXIe-5820/5830/5831/5832/5840/5841 is in the Generation state.

|![Note](Aspose.Words.f64c409b-e43e-449e-924e-6094cc6b89d4.001.png)|**Note**  On the PXIe-5644/5645/5646, PXIe-5672/5673/5673E, and PXIe-5820/5830/5831/5832/5840/5841, the **moreDataPending** parameter is always ignored. To write data in blocks on these devices, you must allocate the waveform before writing it.|
| :- | :- |
**Supported Devices**: PXIe-5644/5645/5646, PXI-5670/5671, PXIe-5672/5673/5673E, PXIe-5820/5830/5831/5832/5840/5841 

**Related Topics**

Streaming

Assigning Properties or Attributes to a Waveform
## **Parameters**

|*Input*|||
| :- | :- | :- |
|Name|Type|Description|
|vi|ViSession|Identifies your instrument session. The ViSession handle is obtained from the [niRFSG_init](javascript:LaunchMergedHelp\('RFSG.chm','CVIRFSG.chm','cviniRFSG_init.html'\)) function or the [niRFSG_InitWithOptions](javascript:LaunchMergedHelp\('RFSG.chm','CVIRFSG.chm','cviniRFSG_InitWithOptions.html'\)) function and identifies a particular instrument session.|
|name|ViConstString|Specifies the name used to identify the waveform. This string is case-insensitive and alphanumeric, and it does not use reserved words.|
|numberOfSamples|ViInt32|Specifies the number of samples in both the **iData** and **qData** arrays. The **iData** and **qData** arrays must have the same length. If the [NIRFSG_ATTR_ARB_WAVEFORM_QUANTUM](javascript:LaunchMergedHelp\('RFSG.chm','CVIRFSG.chm','NIRFSG_ATTR_ARB_WAVEFORM_QUANTUM.html'\)) attribute value is *q*, then the number of samples should be a multiple of *q*. The specified number of samples cannot be 0.|
|iData|ViReal64[]|Specifies the in-phase (I) component of the complex baseband signal.|
|qData|ViReal64[]|Specifies the quadrature (Q) component of the complex baseband signal.|
|moreDataPending|ViBoolean|Specifies whether or not the data block contains the end of the waveform. Set this parameter to VI\_TRUE to allow data to be appended later to the waveform. Splitting the waveform into multiple data blocks can reduce the memory requirements of the write operation. Append data to a previously written waveform by using the same waveform in the **name** parameter. Set **moreDataPending** to VI\_FALSE to indicate that this data block contains the end of the waveform. If the waveform is already allocated, this parameter is ignored.|
## **Return Value**

|Name|Type|Description|
| :- | :- | :- |
|status|ViStatus|<p>Returns the status code of this operation. The status code either indicates success or describes an error or warning condition. Examine the status code from each call to an instrument driver function to determine if an error occurred. </p><p>To obtain a text description of the error code, call the [niRFSG_GetError](javascript:LaunchMergedHelp\('RFSG.chm','CVIRFSG.chm','cviniRFSG_GetError.html'\)) function.</p><p>The general meaning of the status code is as follows:</p>|

|**Value**|**Meaning**|
| :- | :- |
|0|Success|
|Positive Values|Warnings|
|Negative Values|Errors|

| :- | :- | :- |

# **niRFSG\_WriteArbWaveformF32**
## **C Function Prototype**
ViStatus niRFSG\_WriteArbWaveformF32 (ViSession vi, ViConstString waveformName, ViInt32 numberOfSamples, ViReal32[] iData, ViReal32[] qData, ViBoolean moreDataPending);
## **Purpose**
Writes an arbitrary waveform to the NI-RFSG device. This function configures the I and Q vectors of a complex single baseband signal. If the waveform to write is already allocated using the [niRFSG_AllocateArbWaveform](javascript:LaunchMergedHelp\('RFSG.chm','CVIRFSG.chm','cviniRFSG_allocateArbWaveform.html'\)) function, the **moreDataPending** parameter is ignored. The PXI-5670/5671 must be in the Configuration state before you call this function. When streaming is enabled, you can call this function when the PXIe-5672/5673/5673E or PXIe-5820/5830/5831/5832/5840/5841 is in the Generation state.

|![Note](Aspose.Words.f64c409b-e43e-449e-924e-6094cc6b89d4.001.png)|**Note**  On the PXIe-5644/5645/5646, PXIe-5672/5673/5673E, and PXIe-5820/5830/5831/5832/5840/5841, the **moreDataPending** parameter is always ignored. To write data in blocks on these devices, you must allocate the waveform before writing it.|
| :- | :- |
**Supported Devices**: PXIe-5644/5645/5646, PXI-5670/5671, PXIe-5672/5673/5673E, PXIe-5820/5830/5831/5832/5840/5841

**Related Topics**

Streaming

Assigning Properties or Attributes to a Waveform
## **Parameters**

|*Input*|||
| :- | :- | :- |
|Name|Type|Description|
|vi|ViSession|Identifies your instrument session. The ViSession handle is obtained from the [niRFSG_init](javascript:LaunchMergedHelp\('RFSG.chm','CVIRFSG.chm','cviniRFSG_init.html'\)) function or the [niRFSG_InitWithOptions](javascript:LaunchMergedHelp\('RFSG.chm','CVIRFSG.chm','cviniRFSG_InitWithOptions.html'\)) function and identifies a particular instrument session.|
|name|ViConstString|Specifies the name used to identify the waveform. This string is case-insensitive and alphanumeric, and it does not use reserved words.|
|numberOfSamples|ViInt32|Specifies the number of samples in both the **iData** and **qData** arrays. The **iData** and **qData** arrays must have the same length. If the [NIRFSG_ATTR_ARB_WAVEFORM_QUANTUM](javascript:LaunchMergedHelp\('RFSG.chm','CVIRFSG.chm','NIRFSG_ATTR_ARB_WAVEFORM_QUANTUM.html'\)) attribute value is *q*, then the number of samples should be a multiple of *q*. The specified number of samples cannot be 0.|
|iData|ViReal32[]|Specifies the in-phase (I) component of the complex baseband signal.|
|qData|ViReal32[]|Specifies the quadrature (Q) component of the complex baseband signal.|
|moreDataPending|ViBoolean|Specifies whether or not the data block contains the end of the waveform. Set this parameter to VI\_TRUE to allow data to be appended later to the waveform. Splitting the waveform into multiple data blocks can reduce the memory requirements of the write operation. Append data to a previously written waveform by using the same waveform in the **name** parameter. Set **moreDataPending** to VI\_FALSE to indicate that this data block contains the end of the waveform. If the waveform is already allocated, this parameter is ignored.|
## **Return Value**

|Name|Type|Description|
| :- | :- | :- |
|status|ViStatus|<p>Returns the status code of this operation. The status code either indicates success or describes an error or warning condition. Examine the status code from each call to an instrument driver function to determine if an error occurred. </p><p>To obtain a text description of the error code, call the [niRFSG_GetError](javascript:LaunchMergedHelp\('RFSG.chm','CVIRFSG.chm','cviniRFSG_GetError.html'\)) function.</p><p>The general meaning of the status code is as follows:</p>|

|**Value**|**Meaning**|
| :- | :- |
|0|Success|
|Positive Values|Warnings|
|Negative Values|Errors|

| :- | :- | :- |

# **niRFSG\_WriteArbWaveformComplexF64**
## **C Function Prototype**
ViStatus niRFSG\_WriteArbWaveformComplexF64 (ViSession vi, ViConstString waveformName, ViInt32 numberOfSamples, NIComplexNumber wfmData[], ViBoolean moreDataPending);
## **Purpose**
Writes an arbitrary waveform to the NI-RFSG device starting at the position of the last data written in onboard memory. This function accepts the complex baseband data in the form of complex doubles. If the waveform to write is already allocated using the [niRFSG_AllocateArbWaveform](javascript:LaunchMergedHelp\('RFSG.chm','CVIRFSG.chm','cviniRFSG_allocateArbWaveform.html'\)) function, the **moreDataPending** parameter is ignored. The PXI-5670/5671 must be in the Configuration state before you call this function. When streaming is enabled, you can call this function when the PXIe-5672/5673/5673E or PXIe-5820/5830/5831/5832/5840/5841 is in the Generation state.

|![Note](Aspose.Words.f64c409b-e43e-449e-924e-6094cc6b89d4.001.png)|**Note**  On the PXIe-5644/5645/5646, PXIe-5672/5673/5673E, and PXIe-5820/5830/5831/5832/5840/5841, the **moreDataPending** parameter is always ignored. To write data in blocks on these devices, you must allocate the waveform before writing it.|
| :- | :- |
**Supported Devices**: PXIe-5644/5645/5646, PXI-5670/5671, PXIe-5672/5673/5673E, PXIe-5820/5830/5831/5832/5840/5841 

**Related Topics**

Streaming

Assigning Properties or Attributes to a Waveform
## **Parameters**

|*Input*|||
| :- | :- | :- |
|Name|Type|Description|
|vi|ViSession|Identifies your instrument session. The ViSession handle is obtained from the [niRFSG_init](javascript:LaunchMergedHelp\('RFSG.chm','CVIRFSG.chm','cviniRFSG_init.html'\)) function or the [niRFSG_InitWithOptions](javascript:LaunchMergedHelp\('RFSG.chm','CVIRFSG.chm','cviniRFSG_InitWithOptions.html'\)) function and identifies a particular instrument session.|
|name|ViConstString|Specifies the name used to identify the waveform. This string is case-insensitive and alphanumeric, and it does not use reserved words.|
|numberOfSamples|ViInt32|Specifies the number of samples in both of the data arrays.|
|data|NIComplexNumber[]|Specifies the array of data to load into the waveform. The array must have at least as many elements as the value in the **size\_in\_samples** parameter in the niRFSG_AllocateArbWaveform function.|
|moreDataPending|ViBoolean|Specifies whether or not the data block contains the end of the waveform. Set this parameter to VI\_TRUE to allow data to be appended later to the waveform. Splitting the waveform into multiple data blocks can reduce the memory requirements of the write operation. Append data to a previously written waveform by using the same waveform in the **name** parameter. Set **moreDataPending** to VI\_FALSE to indicate that this data block contains the end of the waveform. If the waveform is already allocated, this parameter is ignored.|
## **Return Value**

|Name|Type|Description|
| :- | :- | :- |
|status|ViStatus|<p>Returns the status code of this operation. The status code either indicates success or describes an error or warning condition. Examine the status code from each call to an instrument driver function to determine if an error occurred. </p><p>To obtain a text description of the error code, call the [niRFSG_GetError](javascript:LaunchMergedHelp\('RFSG.chm','CVIRFSG.chm','cviniRFSG_GetError.html'\)) function.</p><p>The general meaning of the status code is as follows:</p>|

|**Value**|**Meaning**|
| :- | :- |
|0|Success|
|Positive Values|Warnings|
|Negative Values|Errors|

| :- | :- | :- |

# **niRFSG\_WriteArbWaveformComplexF32**
## **C Function Prototype**
ViStatus niRFSG\_WriteArbWaveformComplexF32 (ViSession vi, ViConstString waveformName, ViInt32 numberOfSamples, NIComplexNumberF32 wfmData[], ViBoolean moreDataPending);
## **Purpose**
Writes an arbitrary waveform to the NI-RFSG device starting at the position of the last data written in onboard memory. This function accepts the complex baseband data in the form of complex singles. If the waveform to write is already allocated using the [niRFSG_AllocateArbWaveform](javascript:LaunchMergedHelp\('RFSG.chm','CVIRFSG.chm','cviniRFSG_allocateArbWaveform.html'\)) function, the **moreDataPending** parameter is ignored. The PXI-5670/5671 must be in the Configuration state before you call this function. When streaming is enabled, you can call this function when the PXIe-5672/5673/5673E or PXIe-5820/5830/5831/5832/5840/5841 is in the Generation state.

|![Note](Aspose.Words.f64c409b-e43e-449e-924e-6094cc6b89d4.001.png)|**Note**  On the PXIe-5644/5645/5646, PXIe-5672/5673/5673E, and PXIe-5820/5830/5831/5832/5840/5841, the **moreDataPending** parameter is always ignored. To write data in blocks on these devices, you must allocate the waveform before writing it.|
| :- | :- |
**Supported Devices**: PXIe-5644/5645/5646, PXI-5670/5671, PXIe-5672/5673/5673E, PXIe-5820/5830/5831/5832/5840/5841 

**Related Topics**

Streaming

Assigning Properties or Attributes to a Waveform
## **Parameters**

|*Input*|||
| :- | :- | :- |
|Name|Type|Description|
|vi|ViSession|Identifies your instrument session. The ViSession handle is obtained from the [niRFSG_init](javascript:LaunchMergedHelp\('RFSG.chm','CVIRFSG.chm','cviniRFSG_init.html'\)) function or the [niRFSG_InitWithOptions](javascript:LaunchMergedHelp\('RFSG.chm','CVIRFSG.chm','cviniRFSG_InitWithOptions.html'\)) function and identifies a particular instrument session.|
|name|ViConstString|Specifies the name used to identify the waveform. This string is case-insensitive and alphanumeric, and it does not use reserved words.|
|numberOfSamples|ViInt32|Specifies the number of samples in both of the data arrays.|
|data|NIComplexNumberF32[]|Specifies the array of data to load into the waveform. The array must have at least as many elements as the value in the **size\_in\_samples** parameter in the niRFSG_AllocateArbWaveform function.|
|moreDataPending|ViBoolean|Specifies whether or not the data block contains the end of the waveform. Set this parameter to VI\_TRUE to allow data to be appended later to the waveform. Splitting the waveform into multiple data blocks can reduce the memory requirements of the write operation. Append data to a previously written waveform by using the same waveform in the **name** parameter. Set **moreDataPending** to VI\_FALSE to indicate that this data block contains the end of the waveform. If the waveform is already allocated, this parameter is ignored.|
## **Return Value**

|Name|Type|Description|
| :- | :- | :- |
|status|ViStatus|<p>Returns the status code of this operation. The status code either indicates success or describes an error or warning condition. Examine the status code from each call to an instrument driver function to determine if an error occurred. </p><p>To obtain a text description of the error code, call the [niRFSG_GetError](javascript:LaunchMergedHelp\('RFSG.chm','CVIRFSG.chm','cviniRFSG_GetError.html'\)) function.</p><p>The general meaning of the status code is as follows:</p>|

|**Value**|**Meaning**|
| :- | :- |
|0|Success|
|Positive Values|Warnings|
|Negative Values|Errors|

| :- | :- | :- |

# **niRFSG\_WriteArbWaveformComplexI16**
## **C Function Prototype**
ViStatus niRFSG\_WriteArbWaveformComplexI16 (ViSession vi, ViConstString waveformName, ViInt32 numberOfSamples, NIComplexI16 wfmData[]);
## **Purpose**
Writes an arbitrary waveform to the NI-RFSG device starting at the position of the last data written in onboard memory. This function accepts the interleaved I/Q data of a complex baseband signal. The PXI-5670/5671 must be in the Configuration state before you call this function. When streaming is enabled, this function can be called when the PXIe-5672/5673/5673E or PXIe-5820/5830/5831/5832/5840/5841 is in the Generation state.

|![Note](Aspose.Words.f64c409b-e43e-449e-924e-6094cc6b89d4.001.png)|**Note**  This function only supports NIRFSG\_VAL\_PEAK\_POWER mode as specified in the [NIRFSG_ATTR_POWER_LEVEL_TYPE](javascript:LaunchMergedHelp\('RFSG.chm','CVIRFSG.chm','NIRFSG_ATTR_POWER_LEVEL_TYPE.html'\)) attribute. If you download a waveform when using this function, you cannot set the NIRFSG\_ATTR\_POWER\_LEVEL\_TYPE to NIRFSG\_VAL\_AVERAGE\_POWER without causing error in the output.|
| :- | :- |
**Supported Devices**: PXIe-5644/5645/5646, PXIe-5672/5673/5673E, PXIe-5820/5830/5831/5832/5840/5841 

**Related Topics**

Streaming

Assigning Properties or Attributes to a Waveform
## **Parameters**

|*Input*|||
| :- | :- | :- |
|Name|Type|Description|
|vi|ViSession|Identifies your instrument session. The ViSession handle is obtained from the [niRFSG_init](javascript:LaunchMergedHelp\('RFSG.chm','CVIRFSG.chm','cviniRFSG_init.html'\)) function or the [niRFSG_InitWithOptions](javascript:LaunchMergedHelp\('RFSG.chm','CVIRFSG.chm','cviniRFSG_InitWithOptions.html'\)) function and identifies a particular instrument session.|
|name|ViConstString|Specifies the name used to identify the waveform. This string is case-insensitive and alphanumeric, and it does not use reserved words.|
|numberOfSamples|ViInt32|Specifies the number of samples in the data array.|
|data|NIComplexI16[]|Specifies the array of data to load into the waveform. The array must have at least as many elements as the value in the **size\_in\_samples** parameter in the niRFSG_AllocateArbWaveform function.|
## **Return Value**

|Name|Type|Description|
| :- | :- | :- |
|status|ViStatus|<p>Returns the status code of this operation. The status code either indicates success or describes an error or warning condition. Examine the status code from each call to an instrument driver function to determine if an error occurred. </p><p>To obtain a text description of the error code, call the [niRFSG_GetError](javascript:LaunchMergedHelp\('RFSG.chm','CVIRFSG.chm','cviniRFSG_GetError.html'\)) function.</p><p>The general meaning of the status code is as follows:</p>|

|**Value**|**Meaning**|
| :- | :- |
|0|Success|
|Positive Values|Warnings|
|Negative Values|Errors|

| :- | :- | :- |

# **niRFSG\_CheckIfWaveformExists**
## **C Function Prototype**
ViStatus niRFSG\_CheckIfWaveformExists (ViSession vi, ViConstString waveformName, ViBoolean\* waveformExists);
## **Purpose**
Returns whether the waveform that you specify as **waveformName** exists. 

**Supported Devices**: PXIe-5673/5673E
## **Parameters**

|*Input*|||
| :- | :- | :- |
|Name|Type|Description|
|vi|ViSession|Identifies your instrument session. The ViSession handle is obtained from the [niRFSG_init](javascript:LaunchMergedHelp\('RFSG.chm','CVIRFSG.chm','cviniRFSG_init.html'\)) function or the [niRFSG_InitWithOptions](javascript:LaunchMergedHelp\('RFSG.chm','CVIRFSG.chm','cviniRFSG_InitWithOptions.html'\)) function and identifies a particular instrument session.|
|waveformName|ViConstString|Specifies the name used to store the waveform. This string is case-insensitive.|
|*Output*|||
|Name|Type|Description|
|waveformExists|ViBoolean\*|Returns VI\_TRUE if the waveform exists. <br><br>**Defined Values**: |

|VI\_TRUE|The waveform exists.|
| :- | :- |
|VI\_FALSE|The waveform does not exist.|

| :- | :- | :- |
## **Return Value**

|Name|Type|Description|
| :- | :- | :- |
|status|ViStatus|<p>Returns the status code of this operation. The status code either indicates success or describes an error or warning condition. Examine the status code from each call to an instrument driver function to determine if an error occurred. </p><p>To obtain a text description of the error code, call the [niRFSG_GetError](javascript:LaunchMergedHelp\('RFSG.chm','CVIRFSG.chm','cviniRFSG_GetError.html'\)) function.</p><p>The general meaning of the status code is as follows:</p>|

|**Value**|**Meaning**|
| :- | :- |
|0|Success|
|Positive Values|Warnings|
|Negative Values|Errors|

| :- | :- | :- |

# **niRFSG\_ReadAndDownloadWaveformFromFileTDMS**
## **C Function Prototype**
ViStatus niRFSG\_ReadAndDownloadWaveformFromFileTDMSComplexI16 (ViSession vi, ViConstString waveformName, ViConstString filePath, ViUInt32 waveformIndex);
## **Purpose**
Reads the waveforms from a TDMS file and downloads one waveform into each of the NI RF vector signal generators.

This function reads the following information from the TDMS file and writes it into the NI-RFSG session: 

- Sample Rate
- PAPR
- Runtime Scaling
- RF Blanking Marker Locations
- RF Blanking Enabled
- Burst Start Locations
- Burst Stop Locations
- RF Blanking Marker Source
- Signal Bandwidth
- Waveform Size

If RF blanking marker locations are present in the file but burst locations are not present, burst locations are calculated from RF blanking marker locations and stored in the NI-RFSG session. 

**Supported Devices**: PXIe-5820/5830/5831/5832/5840/5841
## **Parameters**

|*Input*|||
| :- | :- | :- |
|Name|Type|Description|
|vi|ViSession|Identifies your instrument session. The ViSession handle is obtained from the [niRFSG_init](javascript:LaunchMergedHelp\('RFSG.chm','CVIRFSG.chm','cviniRFSG_init.html'\)) function or the [niRFSG_InitWithOptions](javascript:LaunchMergedHelp\('RFSG.chm','CVIRFSG.chm','cviniRFSG_InitWithOptions.html'\)) function and identifies a particular instrument session.|
|waveformName|ViConstString|<p>Specifies the name used to store the waveform. This string is case-insensitive. </p><p>Example:</p><p>"waveform::waveform0"</p>|
|filePath|ViInt32|Specifies the absolute path to the TDMS file from which the NI-RFSG reads the waveforms.|
|waveformIndex|NIComplexI16[]|Specifies the index of the waveform to be read from the TDMS file.|
## **Return Value**

|Name|Type|Description|
| :- | :- | :- |
|status|ViStatus|<p>Returns the status code of this operation. The status code either indicates success or describes an error or warning condition. Examine the status code from each call to an instrument driver function to determine if an error occurred. </p><p>To obtain a text description of the error code, call the [niRFSG_GetError](javascript:LaunchMergedHelp\('RFSG.chm','CVIRFSG.chm','cviniRFSG_GetError.html'\)) function.</p><p>The general meaning of the status code is as follows:</p>|

|**Value**|**Meaning**|
| :- | :- |
|0|Success|
|Positive Values|Warnings|
|Negative Values|Errors|

| :- | :- | :- |

# **niRFSG\_SelectArbWaveform**
## **C Function Prototype**
ViStatus niRFSG\_SelectArbWaveform (ViSession vi, ViConstString name);
## **Purpose**
Specifies the waveform that is generated upon a call to the [niRFSG_Initiate](javascript:LaunchMergedHelp\('RFSG.chm','CVIRFSG.chm','cviniRFSG_Initiate.html'\)) function when the **generationMode** parameter of the [niRFSG_ConfigureGenerationMode](javascript:LaunchMergedHelp\('RFSG.chm','CVIRFSG.chm','cviniRFSG_ConfigureGenerationMode.html'\)) function is set to NIRFSG\_VAL\_ARB\_WAVEFORM. You must specify a waveform using the **name** parameter if you have written multiple waveforms. The NI-RFSG device must be in the Configuration state before you call this function. 

**Supported Devices**: PXIe-5644/5645/5646, PXI-5670/5671, PXIe-5672/5673/5673E, PXIe-5820/5830/5831/5832/5840/5841 

**Related Topics**

Assigning Properties or Attributes to a Waveform
## **Parameters**

|*Input*|||
| :- | :- | :- |
|Name|Type|Description|
|vi|ViSession|Identifies your instrument session. The ViSession handle is obtained from the [niRFSG_init](javascript:LaunchMergedHelp\('RFSG.chm','CVIRFSG.chm','cviniRFSG_init.html'\)) function or the [niRFSG_InitWithOptions](javascript:LaunchMergedHelp\('RFSG.chm','CVIRFSG.chm','cviniRFSG_InitWithOptions.html'\)) function and identifies a particular instrument session.|
|name|ViConstString|Specifies the name of the stored waveform to generate. This is a case-insensitive alphanumeric string that does not use reserved words. NI-RFSG sets the [NIRFSG_ATTR_ARB_SELECTED_WAVEFORM](javascript:LaunchMergedHelp\('RFSG.chm','CVIRFSG.chm','NIRFSG_ATTR_ARB_SELECTED_WAVEFORM.html'\)) attribute to this value.|
## **Return Value**

|Name|Type|Description|
| :- | :- | :- |
|status|ViStatus|<p>Returns the status code of this operation. The status code either indicates success or describes an error or warning condition. Examine the status code from each call to an instrument driver function to determine if an error occurred. </p><p>To obtain a text description of the error code, call the [niRFSG_GetError](javascript:LaunchMergedHelp\('RFSG.chm','CVIRFSG.chm','cviniRFSG_GetError.html'\)) function.</p><p>The general meaning of the status code is as follows:</p>|

|**Value**|**Meaning**|
| :- | :- |
|0|Success|
|Positive Values|Warnings|
|Negative Values|Errors|

| :- | :- | :- |

# **niRFSG\_ClearArbWaveform**
## **C Function Prototype**
ViStatus niRFSG\_ClearArbWaveform (ViSession vi, ViConstString name);
## **Purpose**
Deletes a specified waveform from the pool of currently defined waveforms. The NI-RFSG device must be in the Configuration state before you call this function.

**Supported Devices**: PXIe-5644/5645/5646, PXI-5670/5671, PXIe-5672/5673/5673E, PXIe-5820/5830/5831/5832/5840/5841 
## **Parameters**

|*Input*|||
| :- | :- | :- |
|Name|Type|Description|
|vi|ViSession|Identifies your instrument session. The ViSession handle is obtained from the [niRFSG_init](javascript:LaunchMergedHelp\('RFSG.chm','CVIRFSG.chm','cviniRFSG_init.html'\)) function or the [niRFSG_InitWithOptions](javascript:LaunchMergedHelp\('RFSG.chm','CVIRFSG.chm','cviniRFSG_InitWithOptions.html'\)) function and identifies a particular instrument session.|
|name|ViConstString|Name of the stored waveform to delete.|
## **Return Value**

|Name|Type|Description|
| :- | :- | :- |
|status|ViStatus|<p>Returns the status code of this operation. The status code either indicates success or describes an error or warning condition. Examine the status code from each call to an instrument driver function to determine if an error occurred. </p><p>To obtain a text description of the error code, call the [niRFSG_GetError](javascript:LaunchMergedHelp\('RFSG.chm','CVIRFSG.chm','cviniRFSG_GetError.html'\)) function.</p><p>The general meaning of the status code is as follows:</p>|

|**Value**|**Meaning**|
| :- | :- |
|0|Success|
|Positive Values|Warnings|
|Negative Values|Errors|

| :- | :- | :- |

# **niRFSG\_ClearAllArbWaveforms**
## **C Function Prototype**
ViStatus niRFSG\_ClearAllArbWaveforms (ViSession vi);
## **Purpose**
Deletes all currently defined waveforms and scripts. The NI-RFSG device must be in the Configuration state before you call this function.

**Supported Devices**: PXIe-5644/5645/5646, PXI-5670/5671, PXIe-5672/5673/5673E, PXIe-5820/5830/5831/5832/5840/5841 
## **Parameters**

|*Input*|||
| :- | :- | :- |
|Name|Type|Description|
|vi|ViSession|Identifies your instrument session. The ViSession handle is obtained from the [niRFSG_init](javascript:LaunchMergedHelp\('RFSG.chm','CVIRFSG.chm','cviniRFSG_init.html'\)) function or the [niRFSG_InitWithOptions](javascript:LaunchMergedHelp\('RFSG.chm','CVIRFSG.chm','cviniRFSG_InitWithOptions.html'\)) function and identifies a particular instrument session.|
## **Return Value**

|Name|Type|Description|
| :- | :- | :- |
|status|ViStatus|<p>Returns the status code of this operation. The status code either indicates success or describes an error or warning condition. Examine the status code from each call to an instrument driver function to determine if an error occurred. </p><p>To obtain a text description of the error code, call the [niRFSG_GetError](javascript:LaunchMergedHelp\('RFSG.chm','CVIRFSG.chm','cviniRFSG_GetError.html'\)) function.</p><p>The general meaning of the status code is as follows:</p>|

|**Value**|**Meaning**|
| :- | :- |
|0|Success|
|Positive Values|Warnings|
|Negative Values|Errors|

| :- | :- | :- |

# **niRFSG\_ConfigureDigitalModulationUserDefinedWaveform**
## **C Function Prototype**
ViStatus niRFSG\_ConfigureDigitalModulationUserDefinedWaveform (ViSession vi, ViInt32 numberOfSamples, ViInt8 userDefinedWaveform[]);
## **Purpose**
Specifies the message signal used for digital modulation when the [NIRFSG_ATTR_DIGITAL_MODULATION_WAVEFORM_TYPE](javascript:LaunchMergedHelp\('RFSG.chm','CVIRFSG.chm','NIRFSG_ATTR_DIGITAL_MODULATION_WAVEFORM_TYPE.html'\)) attribute is set to NIRFSG\_VAL\_USER\_DEFINED.

**Supported Devices**: PXI/PXIe-5650/5651/5652
## **Parameters**

|*Input*|||
| :- | :- | :- |
|Name|Type|Description|
|vi|ViSession|Identifies your instrument session. The ViSession handle is obtained from the [niRFSG_init](javascript:LaunchMergedHelp\('RFSG.chm','CVIRFSG.chm','cviniRFSG_init.html'\)) function or the [niRFSG_InitWithOptions](javascript:LaunchMergedHelp\('RFSG.chm','CVIRFSG.chm','cviniRFSG_InitWithOptions.html'\)) function and identifies a particular instrument session.|
|numberOfSamples|ViInt32|Specifies the number of samples in the message signal.|
|userDefinedWaveform|ViInt8[]|Specifies the user-defined message signal used for digital modulation.|
## **Return Value**

|Name|Type|Description|
| :- | :- | :- |
|status|ViStatus|<p>Returns the status code of this operation. The status code either indicates success or describes an error or warning condition. Examine the status code from each call to an instrument driver function to determine if an error occurred. </p><p>To obtain a text description of the error code, call the [niRFSG_GetError](javascript:LaunchMergedHelp\('RFSG.chm','CVIRFSG.chm','cviniRFSG_GetError.html'\)) function.</p><p>The general meaning of the status code is as follows:</p>|

|**Value**|**Meaning**|
| :- | :- |
|0|Success|
|Positive Values|Warnings|
|Negative Values|Errors|

| :- | :- | :- |

# **niRFSG\_AllocateArbWaveform**
## **C Function Prototype**
ViStatus niRFSG\_AllocateArbWaveform (ViSession vi, ViConstString name, ViInt32 size\_in\_samples);
## **Purpose**
Allocates onboard memory space for the arbitrary waveform. Use this function to specify the total size of a waveform before writing the data. Use this function only if you are calling the [niRFSG_WriteArbWaveform](javascript:LaunchMergedHelp\('RFSG.chm','CVIRFSG.chm','cviniRFSG_WriteArbWaveform.html'\)) function multiple times to write a large waveform in smaller blocks.

The NI-RFSG device must be in the Configuration state before you call this function.

**Supported Devices**: PXIe-5644/5645/5646, PXI-5670/5671, PXIe-5672/5673/5673E, PXIe-5820/5830/5831/5832/5840/5841

**Related Topics**

Streaming Waveform Data
## **Parameters**

|*Input*|||
| :- | :- | :- |
|Name|Type|Description|
|vi|ViSession|Identifies your instrument session. The ViSession handle is obtained from the [niRFSG_init](javascript:LaunchMergedHelp\('RFSG.chm','CVIRFSG.chm','cviniRFSG_init.html'\)) function or the [niRFSG_InitWithOptions](javascript:LaunchMergedHelp\('RFSG.chm','CVIRFSG.chm','cviniRFSG_InitWithOptions.html'\)) function and identifies a particular instrument session.|
|name|ViConstString|Specifies the name used to identify the waveform. This string is case-insensitive and alphanumeric, and it does not use reserved words.|
|size\_in\_samples|ViInt32|Specifies the number of samples to reserve in the onboard memory for the specified waveform. Each I/Q pair is considered one sample.|
## **Return Value**

|Name|Type|Description|
| :- | :- | :- |
|status|ViStatus|<p>Returns the status code of this operation. The status code either indicates success or describes an error or warning condition. Examine the status code from each call to an instrument driver function to determine if an error occurred. </p><p>To obtain a text description of the error code, call the [niRFSG_GetError](javascript:LaunchMergedHelp\('RFSG.chm','CVIRFSG.chm','cviniRFSG_GetError.html'\)) function.</p><p>The general meaning of the status code is as follows:</p>|

|**Value**|**Meaning**|
| :- | :- |
|0|Success|
|Positive Values|Warnings|
|Negative Values|Errors|

| :- | :- | :- |

# **niRFSG\_ConfigureSignalBandwidth**
## **C Function Prototype**
ViStatus niRFSG\_ConfigureSignalBandwidth (ViSession vi, ViReal64 signalBandwidth);
## **Purpose**
Configures the signal bandwidth of the arbitrary waveform. The NI-RFSG device must be in the Configuration state before you call this function. 

NI-RFSG defines *signal bandwidth* as twice the maximum baseband signal deviation from 0 Hz. Usually, the baseband signal center frequency is 0 Hz. In such cases, the signal bandwidth is simply the baseband signal minimum frequency subtracted from its maximum frequency, or *f*max minus *f*min. NI-RFSG uses this value to optimally configure the center frequency of the upconverter to help minimize phase noise. The generated signal is not filtered to achieve the set bandwidth. However, specifying a bandwidth smaller than the actual bandwidth of the signal could potentially result in spectral distortion.

|![Note](Aspose.Words.f64c409b-e43e-449e-924e-6094cc6b89d4.001.png)|**Note**  Based on your signal bandwidth, NI-RFSG decides whether to configure the upconverter center frequency on the PXI-5670/5671 or PXIe-5672 in increments of 1 MHz or 5 MHz. Failure to configure signal bandwidth may result in the signal being placed outside the upconverter passband.|
| :- | :- |
**Supported Devices**: PXIe-5644/5645/5646, PXI-5670/5671, PXIe-5672/5673/5673E, PXIe-5820/5830/5831/5832/5840/5841 
## **Parameters**

|*Input*|||
| :- | :- | :- |
|Name|Type|Description|
|vi|ViSession|Identifies your instrument session. The ViSession handle is obtained from the [niRFSG_init](javascript:LaunchMergedHelp\('RFSG.chm','CVIRFSG.chm','cviniRFSG_init.html'\)) function or the [niRFSG_InitWithOptions](javascript:LaunchMergedHelp\('RFSG.chm','CVIRFSG.chm','cviniRFSG_InitWithOptions.html'\)) function and identifies a particular instrument session.|
|signalBandwidth|ViReal64|Specifies the signal bandwidth used by NI-RFSG to generate an RF output signal. NI-RFSG sets the [NIRFSG_ATTR_SIGNAL_BANDWIDTH](javascript:LaunchMergedHelp\('RFSG.chm','CVIRFSG.chm','NIRFSG_ATTR_SIGNAL_BANDWIDTH.html'\)) attribute to this value.|
## **Return Value**

|Name|Type|Description|
| :- | :- | :- |
|status|ViStatus|<p>Returns the status code of this operation. The status code either indicates success or describes an error or warning condition. Examine the status code from each call to an instrument driver function to determine if an error occurred. </p><p>To obtain a text description of the error code, call the [niRFSG_GetError](javascript:LaunchMergedHelp\('RFSG.chm','CVIRFSG.chm','cviniRFSG_GetError.html'\)) function.</p><p>The general meaning of the status code is as follows:</p>|

|**Value**|**Meaning**|
| :- | :- |
|0|Success|
|Positive Values|Warnings|
|Negative Values|Errors|

| :- | :- | :- |

# **niRFSG\_SetArbWaveformNextWritePosition**
## **C Function Prototype**
ViStatus niRFSG\_SetArbWaveformNextWritePosition (ViSession vi, ViConstString name, ViInt32 Relative\_To, ViInt32 Offset);
## **Purpose**
Configures the start position to use for writing a waveform before calling the [niRFSG_WriteArbWaveform](javascript:LaunchMergedHelp\('RFSG.chm','CVIRFSG.chm','cviniRFSG_WriteArbWaveform.html'\)) function. This function allows you to write to arbitrary locations within the waveform. These settings apply only to the next write to the waveform specified by the **name** input of the [niRFSG_AllocateArbWaveform](javascript:LaunchMergedHelp\('RFSG.chm','CVIRFSG.chm','cviniRFSG_AllocateArbWaveform.html'\)) function or the niRFSG\_WriteArbWaveform function. Subsequent writes to that waveform begin where the last write ended, unless this function is called again. 

|![Note](Aspose.Words.f64c409b-e43e-449e-924e-6094cc6b89d4.001.png)|**Note**  If you use this function to write the waveform that is currently generating, an undefined output may result.|
| :- | :- |
**Supported Devices**: PXIe-5644/5645/5646, PXIe-5820/5830/5831/5832/5840/5841
## **Parameters**

|*Input*|||
| :- | :- | :- |
|Name|Type|Description|
|vi|ViSession|Identifies your instrument session. The ViSession handle is obtained from the [niRFSG_init](javascript:LaunchMergedHelp\('RFSG.chm','CVIRFSG.chm','cviniRFSG_init.html'\)) function or the [niRFSG_InitWithOptions](javascript:LaunchMergedHelp\('RFSG.chm','CVIRFSG.chm','cviniRFSG_InitWithOptions.html'\)) function and identifies a particular instrument session.|
|name|ViConstString|Specifies the name of the waveform. This string is case-insensitive and alphanumeric, and it cannot use reserved words.|
|relativeTo|ViInt32|Specifies the reference position in the waveform. The position and **offset** together determine where to start loading data into the waveform. <br><br>**Defined Values:** |

|NIRFSG\_VAL\_START\_OF\_WAVEFORM|The reference position is relative to the start of the waveform.|
| :- | :- |
|NIRFSG\_VAL\_CURRENT\_POSITION|The reference position is relative to the current position.|

| :- | :- | :- |
|offset|ViInt32|Specifies the offset from the **relative to** parameter at which to start loading the data into the waveform.|
## **Return Value**

|Name|Type|Description|
| :- | :- | :- |
|status|ViStatus|<p>Returns the status code of this operation. The status code either indicates success or describes an error or warning condition. Examine the status code from each call to an instrument driver function to determine if an error occurred. </p><p>To obtain a text description of the error code, call the [niRFSG_GetError](javascript:LaunchMergedHelp\('RFSG.chm','CVIRFSG.chm','cviniRFSG_GetError.html'\)) function.</p><p>The general meaning of the status code is as follows:</p>|

|**Value**|**Meaning**|
| :- | :- |
|0|Success|
|Positive Values|Warnings|
|Negative Values|Errors|

| :- | :- | :- |

# **niRFSG\_ConfigurePowerLevelType**
## **C Function Prototype**
ViStatus niRFSG\_ConfigurePowerLevelType (ViSession vi, ViInt32 power\_level\_type);
## **Purpose**
Specifies the way the driver interprets the [NIRFSG_ATTR_POWER_LEVEL](javascript:LaunchMergedHelp\('RFSG.chm','CVIRFSG.chm','NIRFSG_ATTR_POWER_LEVEL.html'\)) attribute. In average power mode, NI-RFSG automatically scales waveform data to use the maximum dynamic range. In peak power mode, waveforms are scaled according to the [NIRFSG_ATTR_ARB_WAVEFORM_SOFTWARE_SCALING_FACTOR](javascript:LaunchMergedHelp\('RFSG.chm','CVIRFSG.chm','NIRFSG_ATTR_ARB_WAVEFORM_SOFTWARE_SCALING_FACTOR.html'\)) attribute.

**Supported Devices**: PXIe-5644/5645/5646, PXI-5670/5671, PXIe-5672/5673/5673E, PXIe-5820/5830/5831/5832/5840/5841

**Related Topics**

Spurious Performance

Optimizing for Low Power Generation
## **Parameters**

|*Input*|||
| :- | :- | :- |
|Name|Type|Description|
|vi|ViSession|Identifies your instrument session. The ViSession handle is obtained from the [niRFSG_init](javascript:LaunchMergedHelp\('RFSG.chm','CVIRFSG.chm','cviniRFSG_init.html'\)) function or the [niRFSG_InitWithOptions](javascript:LaunchMergedHelp\('RFSG.chm','CVIRFSG.chm','cviniRFSG_InitWithOptions.html'\)) function and identifies a particular instrument session.|
|power\_level\_type|ViInt32|Specifies the way the driver interprets the value of the NIRFSG_ATTR_POWER_LEVEL attribute. NI-RFSG sets the NIRFSG_ATTR_POWER_LEVEL_TYPE attribute to this value.|

|**Average Power** (default)|Indicates the desired power averaged in time. The driver maximizes the dynamic range by scaling the I/Q waveform so that its peak magnitude is equal to one. If you write more than one waveform, NI-RFSG scales each waveform without preserving the power level ratio between the waveforms. This value is not valid for the PXIe-5820. |
| :- | :- |
|**Peak Power**|Indicates the maximum power level of the RF signal averaged over one period of the RF carrier frequency (the peak envelope power). This setting requires the magnitude of the I/Q waveform to be less than or equal to one. When using peak power, the power level of the RF signal matches the specified power level at moments when the magnitude of the I/Q waveform equals one. If you write more than one waveform, the relative scaling between waveforms is preserved. In peak power mode, waveforms are scaled according to the [NIRFSG_ATTR_ARB_WAVEFORM_SOFTWARE_SCALING_FACTOR ](javascript:LaunchMergedHelp\('RFSG.chm','CVIRFSG.chm','NIRFSG_ATTR_ARB_WAVEFORM_SOFTWARE_SCALING_FACTOR.html'\))attribute. |

| :- | :- | :- |
## **Return Value**

|Name|Type|Description|
| :- | :- | :- |
|status|ViStatus|<p>Returns the status code of this operation. The status code either indicates success or describes an error or warning condition. Examine the status code from each call to an instrument driver function to determine if an error occurred. </p><p>To obtain a text description of the error code, call the [niRFSG_GetError](javascript:LaunchMergedHelp\('RFSG.chm','CVIRFSG.chm','cviniRFSG_GetError.html'\)) function.</p><p>The general meaning of the status code is as follows:</p>|

|**Value**|**Meaning**|
| :- | :- |
|0|Success|
|Positive Values|Warnings|
|Negative Values|Errors|

| :- | :- | :- |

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

| :- | :- | :- |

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

| :- | :- | :- |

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

| :- | :- | :- |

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

| :- | :- | :- |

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

| :- | :- | :- |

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

| :- | :- | :- |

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

| :- | :- | :- |
|setAsActiveList|ViBoolean|Sets this list as the NIRFSG\_ATTR\_ACTIVE\_CONFIGURATION\_LIST attribute when this parameter is enabled. NI recommends that you set this parameter to VI\_TRUE when creating the list.|
## **Return Value**

|Name|Type|Description|
| :- | :- | :- |
|status|ViStatus|<p>Returns the status code of this operation. The status code either indicates success or describes an error or warning condition. Examine the status code from each call to an instrument driver function to determine if an error occurred. </p><p>To obtain a text description of the error code, call the [niRFSG_GetError](javascript:LaunchMergedHelp\('RFSG.chm','CVIRFSG.chm','cviniRFSG_GetError.html'\)) function.</p><p>The general meaning of the status code is as follows:</p>|

|**Value**|**Meaning**|
| :- | :- |
|0|Success|
|Positive Values|Warnings|
|Negative Values|Errors|

| :- | :- | :- |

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

| :- | :- | :- |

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

| :- | :- | :- |
## **Return Value**

|Name|Type|Description|
| :- | :- | :- |
|status|ViStatus|<p>Returns the status code of this operation. The status code either indicates success or describes an error or warning condition. Examine the status code from each call to an instrument driver function to determine if an error occurred. </p><p>To obtain a text description of the error code, call the [niRFSG_GetError](javascript:LaunchMergedHelp\('RFSG.chm','CVIRFSG.chm','cviniRFSG_GetError.html'\)) function.</p><p>The general meaning of the status code is as follows:</p>|

|**Value**|**Meaning**|
| :- | :- |
|0|Success|
|Positive Values|Warnings|
|Negative Values|Errors|

| :- | :- | :- |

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

| :- | :- | :- |

# Configure Trigger

# Start Trigger

# **niRFSG\_ConfigureSoftwareStartTrigger**
## **C Function Prototype**
ViStatus niRFSG\_ConfigureSoftwareStartTrigger (ViSession vi);
## **Purpose**
Configures the Start Trigger for software triggering. Refer to the [niRFSG_SendSoftwareEdgeTrigger](javascript:LaunchMergedHelp\('RFSG.chm','CVIRFSG.chm','cviniRFSG_SendSoftwareEdgeTrigger.html'\)) function for more information about using a software trigger. The NI-RFSG device must be in the Configuration state before calling this function.

**Supported Devices**: PXIe-5644/5645/5646, PXI-5670/5671, PXIe-5672/5673/5673E, PXIe-5820/5830/5831/5832/5840/5841 

**Related Topics**

Start Trigger

Trigger Types
## **Parameters**

|*Input*|||
| :- | :- | :- |
|Name|Type|Description|
|vi|ViSession|Identifies your instrument session. The ViSession handle is obtained from the [niRFSG_init](javascript:LaunchMergedHelp\('RFSG.chm','CVIRFSG.chm','cviniRFSG_init.html'\)) function or the [niRFSG_InitWithOptions](javascript:LaunchMergedHelp\('RFSG.chm','CVIRFSG.chm','cviniRFSG_InitWithOptions.html'\)) function and identifies a particular instrument session.|
## **Return Value**

|Name|Type|Description|
| :- | :- | :- |
|status|ViStatus|<p>Returns the status code of this operation. The status code either indicates success or describes an error or warning condition. Examine the status code from each call to an instrument driver function to determine if an error occurred. </p><p>To obtain a text description of the error code, call the [niRFSG_GetError](javascript:LaunchMergedHelp\('RFSG.chm','CVIRFSG.chm','cviniRFSG_GetError.html'\)) function.</p><p>The general meaning of the status code is as follows:</p>|

|**Value**|**Meaning**|
| :- | :- |
|0|Success|
|Positive Values|Warnings|
|Negative Values|Errors|

| :- | :- | :- |

# **niRFSG\_ConfigureDigitalEdgeStartTrigger**
## **C Function Prototype**
ViStatus niRFSG\_ConfigureDigitalEdgeStartTrigger (ViSession vi, ViConstString source, ViInt32 edge);
## **Purpose**
Configures the Start Trigger for digital edge triggering. The NI-RFSG device must be in the Configuration state before calling this function.

|![Note](Aspose.Words.f64c409b-e43e-449e-924e-6094cc6b89d4.001.png)|**Note**  For the PXIe-5654/5654 with PXIe-5696, the Start Trigger is valid only with a timer-based list when RF list mode is enabled.|
| :- | :- |
**Supported Devices**: PXIe-5644/5645/5646, PXIe-5654/5654 with PXIe-5696, PXI-5670/5671, PXIe-5672/5673/5673E, PXIe-5820/5830/5831/5832/5840/5841 

**Related Topics**

Start Trigger

Digital Edge Trigger
## **Parameters**

|*Input*|||
| :- | :- | :- |
|Name|Type|Description|
|vi|ViSession|Identifies your instrument session. The ViSession handle is obtained from the [niRFSG_init](javascript:LaunchMergedHelp\('RFSG.chm','CVIRFSG.chm','cviniRFSG_init.html'\)) function or the [niRFSG_InitWithOptions](javascript:LaunchMergedHelp\('RFSG.chm','CVIRFSG.chm','cviniRFSG_InitWithOptions.html'\)) function and identifies a particular instrument session.|
|source|ViConstString|Specifies the source terminal for the digital edge trigger. NI-RFSG sets the [NIRFSG_ATTR_DIGITAL_EDGE_START_TRIGGER_SOURCE](javascript:LaunchMergedHelp\('RFSG.chm','CVIRFSG.chm','NIRFSG_ATTR_DIGITAL_EDGE_START_TRIGGER_SOURCE.html'\)) attribute to this value. |
|edge|ViInt32|Specifies the active edge for the Start Trigger. NI-RFSG sets the [NIRFSG_ATTR_DIGITAL_EDGE_START_TRIGGER_EDGE](javascript:LaunchMergedHelp\('RFSG.chm','CVIRFSG.chm','NIRFSG_ATTR_DIGITAL_EDGE_START_TRIGGER_EDGE.html'\)) attribute to this value.|
## **Return Value**

|Name|Type|Description|
| :- | :- | :- |
|status|ViStatus|<p>Returns the status code of this operation. The status code either indicates success or describes an error or warning condition. Examine the status code from each call to an instrument driver function to determine if an error occurred. </p><p>To obtain a text description of the error code, call the [niRFSG_GetError](javascript:LaunchMergedHelp\('RFSG.chm','CVIRFSG.chm','cviniRFSG_GetError.html'\)) function.</p><p>The general meaning of the status code is as follows:</p>|

|**Value**|**Meaning**|
| :- | :- |
|0|Success|
|Positive Values|Warnings|
|Negative Values|Errors|

| :- | :- | :- |

# **niRFSG\_ConfigureP2PEndpointFullnessStartTrigger**
## **C Function Prototype**
ViStatus niRFSG\_ConfigureP2PEndpointFullnessStartTrigger (ViSession vi, ViInt64 p2pEndpointFullnessLevel);
## **Purpose**
Configures the Start Trigger to detect peer-to-peer endpoint fullness. Generation begins when the number of samples in the peer-to-peer endpoint reaches the threshold specified by the **p2pEndpointFullnessLevel** parameter. The NI-RFSG device must be in the Configuration state before calling this function.

|![Note](Aspose.Words.f64c409b-e43e-449e-924e-6094cc6b89d4.001.png)|**Note**  Due to an additional internal FIFO in the RF signal generator, the writer peer actually writes 2,304 bytes more than the quantity of data specified by this function to satisfy the trigger level.|
| :- | :- |
**Supported Devices**: PXIe-5673E, PXIe-5820/5830/5831/5832/5840/5841 

**Related Topics**

Start Trigger
## **Parameters**

|*Input*|||
| :- | :- | :- |
|Name|Type|Description|
|vi|ViSession|Identifies your instrument session. The ViSession handle is obtained from the [niRFSG_init](javascript:LaunchMergedHelp\('RFSG.chm','CVIRFSG.chm','cviniRFSG_init.html'\)) function or the [niRFSG_InitWithOptions](javascript:LaunchMergedHelp\('RFSG.chm','CVIRFSG.chm','cviniRFSG_InitWithOptions.html'\)) function and identifies a particular instrument session.|
|p2pEndpointFullnessLevel|ViInt64|Specifies the quantity of data in the FIFO endpoint that asserts the trigger. Units are samples per channel. The default value is -1, which allows NI-RFSG to select the appropriate fullness value.|
## **Return Value**

|Name|Type|Description|
| :- | :- | :- |
|status|ViStatus|<p>Returns the status code of this operation. The status code either indicates success or describes an error or warning condition. Examine the status code from each call to an instrument driver function to determine if an error occurred. </p><p>To obtain a text description of the error code, call the [niRFSG_GetError](javascript:LaunchMergedHelp\('RFSG.chm','CVIRFSG.chm','cviniRFSG_GetError.html'\)) function.</p><p>The general meaning of the status code is as follows:</p>|

|**Value**|**Meaning**|
| :- | :- |
|0|Success|
|Positive Values|Warnings|
|Negative Values|Errors|

| :- | :- | :- |

# **niRFSG\_DisableStartTrigger**
## **C Function Prototype**
ViStatus niRFSG\_DisableStartTrigger (ViSession vi);
## **Purpose**
Configures the device not to wait for a Start Trigger. This function is necessary only if you previously configured a Start Trigger and now want it disabled. The NI-RFSG device must be in the Configuration state before calling this function.

**Supported Devices**: PXIe-5644/5645/5646, PXIe-5654/5654 with PXIe-5696, PXI-5670/5671, PXIe-5672/5673/5673E, PXIe-5820/5830/5831/5832/5840/5841 

**Related Topics**

Start Trigger
## **Parameters**

|*Input*|||
| :- | :- | :- |
|Name|Type|Description|
|vi|ViSession|Identifies your instrument session. The ViSession handle is obtained from the [niRFSG_init](javascript:LaunchMergedHelp\('RFSG.chm','CVIRFSG.chm','cviniRFSG_init.html'\)) function or the [niRFSG_InitWithOptions](javascript:LaunchMergedHelp\('RFSG.chm','CVIRFSG.chm','cviniRFSG_InitWithOptions.html'\)) function and identifies a particular instrument session.|
## **Return Value**

|Name|Type|Description|
| :- | :- | :- |
|status|ViStatus|<p>Returns the status code of this operation. The status code either indicates success or describes an error or warning condition. Examine the status code from each call to an instrument driver function to determine if an error occurred. </p><p>To obtain a text description of the error code, call the [niRFSG_GetError](javascript:LaunchMergedHelp\('RFSG.chm','CVIRFSG.chm','cviniRFSG_GetError.html'\)) function.</p><p>The general meaning of the status code is as follows:</p>|

|**Value**|**Meaning**|
| :- | :- |
|0|Success|
|Positive Values|Warnings|
|Negative Values|Errors|

| :- | :- | :- |

# Script Trigger

# **niRFSG\_ConfigureSoftwareScriptTrigger**
## **C Function Prototype**
ViStatus niRFSG\_ConfigureSoftwareScriptTrigger (ViSession vi, ViConstString triggerIdentifier);
## **Purpose**
Configures the Script Trigger for software triggering. Refer to the [niRFSG_SendSoftwareEdgeTrigger](javascript:LaunchMergedHelp\('RFSG.chm','CVIRFSG.chm','cviniRFSG_SendSoftwareEdgeTrigger.html'\)) function for more information about using the software Script Trigger. The NI-RFSG device must be in the Configuration state before calling this function.

**Supported Devices**: PXIe-5644/5645/5646, PXI-5670/5671, PXIe-5672/5673/5673E, PXIe-5820/5830/5831/5832/5840/5841

**Related Topics**

Script Trigger

Trigger Types
## **Parameters**

|*Input*|||
| :- | :- | :- |
|Name|Type|Description|
|vi|ViSession|Identifies your instrument session. The ViSession handle is obtained from the [niRFSG_init](javascript:LaunchMergedHelp\('RFSG.chm','CVIRFSG.chm','cviniRFSG_init.html'\)) function or the [niRFSG_InitWithOptions](javascript:LaunchMergedHelp\('RFSG.chm','CVIRFSG.chm','cviniRFSG_InitWithOptions.html'\)) function and identifies a particular instrument session.|
|triggerIdentifier|ViConstString|Specifies the Script Trigger to configure.|
## **Return Value**

|Name|Type|Description|
| :- | :- | :- |
|status|ViStatus|<p>Returns the status code of this operation. The status code either indicates success or describes an error or warning condition. Examine the status code from each call to an instrument driver function to determine if an error occurred. </p><p>To obtain a text description of the error code, call the [niRFSG_GetError](javascript:LaunchMergedHelp\('RFSG.chm','CVIRFSG.chm','cviniRFSG_GetError.html'\)) function.</p><p>The general meaning of the status code is as follows:</p>|

|**Value**|**Meaning**|
| :- | :- |
|0|Success|
|Positive Values|Warnings|
|Negative Values|Errors|

| :- | :- | :- |

# **niRFSG\_ConfigureDigitalEdgeScriptTrigger**
## **Specific Function**
## **C Function Prototype**
ViStatus niRFSG\_ConfigureDigitalEdgeScriptTrigger (ViSession vi, ViConstString triggerIdentifier, ViConstString source, ViInt32 edge);
## **Purpose**
Configures the specified Script Trigger for digital edge triggering. The NI-RFSG device must be in the Configuration state before calling this function.

**Supported Devices**: PXIe-5644/5645/5646, PXI-5670/5671, PXIe-5672/5673/5673E, PXIe-5820/5830/5831/5832/5840/5841 

**Related Topics**

Script Trigger

Digital Edge Trigger
## **Parameters**

|*Input*|||
| :- | :- | :- |
|Name|Type|Description|
|vi|ViSession|Identifies your instrument session. The ViSession handle is obtained from the [niRFSG_init](javascript:LaunchMergedHelp\('RFSG.chm','CVIRFSG.chm','cviniRFSG_init.html'\)) function or the [niRFSG_InitWithOptions](javascript:LaunchMergedHelp\('RFSG.chm','CVIRFSG.chm','cviniRFSG_InitWithOptions.html'\)) function and identifies a particular instrument session.|
|triggerIdentifier|ViConstString|Specifies the Script Trigger to configure.|
|source|ViConstString|Specifies the source terminal for the digital edge Script Trigger. NI-RFSG sets the [NIRFSG_ATTR_DIGITAL_EDGE_SCRIPT_TRIGGER_SOURCE](javascript:LaunchMergedHelp\('RFSG.chm','CVIRFSG.chm','NIRFSG_ATTR_DIGITAL_EDGE_SCRIPT_TRIGGER_SOURCE.html'\)) attribute to this value.|
|edge|ViInt32|Specifies the active edge for the digital edge Script Trigger. NI-RFSG sets the NIRFSG_ATTR_DIGITAL_EDGE_SCRIPT_TRIGGER_EDGE attribute to this value.|
## **Return Value**

|Name|Type|Description|
| :- | :- | :- |
|status|ViStatus|<p>Returns the status code of this operation. The status code either indicates success or describes an error or warning condition. Examine the status code from each call to an instrument driver function to determine if an error occurred. </p><p>To obtain a text description of the error code, call the [niRFSG_GetError](javascript:LaunchMergedHelp\('RFSG.chm','CVIRFSG.chm','cviniRFSG_GetError.html'\)) function.</p><p>The general meaning of the status code is as follows:</p>|

|**Value**|**Meaning**|
| :- | :- |
|0|Success|
|Positive Values|Warnings|
|Negative Values|Errors|

| :- | :- | :- |

# **niRFSG\_ConfigureDigitalLevelScriptTrigger**
## **C Function Prototype**
ViStatus niRFSG\_ConfigureDigitalLevelScriptTrigger (ViSession vi, ViConstString Trigger\_Identifier, ViConstString Source, ViInt32 Level);
## **Purpose**
Configures a specified Script Trigger for digital level triggering. The NI-RFSG device must be in the Configuration state before calling this function.

**Supported Devices**: PXIe-5644/5645/5646, PXI-5670/5671, PXIe-5672/5673/5673E, PXIe-5820/5830/5831/5832/5840/5841

**Related Topics**

Script Trigger

Digital Level Trigger
## **Parameters**

|*Input*|||
| :- | :- | :- |
|Name|Type|Description|
|vi|ViSession|Identifies your instrument session. The ViSession handle is obtained from the [niRFSG_init](javascript:LaunchMergedHelp\('RFSG.chm','CVIRFSG.chm','cviniRFSG_init.html'\)) function or the [niRFSG_InitWithOptions](javascript:LaunchMergedHelp\('RFSG.chm','CVIRFSG.chm','cviniRFSG_InitWithOptions.html'\)) function and identifies a particular instrument session.|
|triggerIdentifier|ViConstString|Specifies the Script Trigger to configure.|
|source|ViConstString|Specifies the trigger source terminal for the digital level Script Trigger. NI-RFSG sets the [NIRFSG_ATTR_DIGITAL_LEVEL_SCRIPT_TRIGGER_SOURCE](javascript:LaunchMergedHelp\('RFSG.chm','CVIRFSG.chm','NIRFSG_ATTR_DIGITAL_LEVEL_SCRIPT_TRIGGER_SOURCE.html'\)) attribute to this value. |
|Level|ViInt32|Specifies the active level for the digital level Script Trigger. NI-RFSG sets the [NIRFSG_ATTR_DIGITAL_LEVEL_SCRIPT_TRIGGER_ACTIVE_LEVEL](javascript:LaunchMergedHelp\('RFSG.chm','CVIRFSG.chm','NIRFSG_ATTR_DIGITAL_LEVEL_SCRIPT_TRIGGER_ACTIVE_LEVEL.html'\)) attribute to this value. |
## **Return Value**

|Name|Type|Description|
| :- | :- | :- |
|status|ViStatus|<p>Returns the status code of this operation. The status code either indicates success or describes an error or warning condition. Examine the status code from each call to an instrument driver function to determine if an error occurred. </p><p>To obtain a text description of the error code, call the [niRFSG_GetError](javascript:LaunchMergedHelp\('RFSG.chm','CVIRFSG.chm','cviniRFSG_GetError.html'\)) function.</p><p>The general meaning of the status code is as follows:</p>|

|**Value**|**Meaning**|
| :- | :- |
|0|Success|
|Positive Values|Warnings|
|Negative Values|Errors|

| :- | :- | :- |

# **niRFSG\_DisableScriptTrigger**
## **Specific Function**
## **C Function Prototype**
ViStatus niRFSG\_DisableScriptTrigger (ViSession vi, ViConstString Trigger\_Identifier);
## **Purpose**
Configures the device not to wait for the specified Script Trigger. Call this function only if you previously configured a Script Trigger and now want it disabled. The NI-RFSG device must be in the Configuration state before you call this function.

**Supported Devices**: PXIe-5644/5645/5646, PXI-5670/5671, PXIe-5672/5673/5673E, PXIe-5820/5830/5831/5832/5840/5841 

**Related Topics**

Script Trigger
## **Parameters**

|*Input*|||
| :- | :- | :- |
|Name|Type|Description|
|vi|ViSession|Identifies your instrument session. The ViSession handle is obtained from the [niRFSG_init](javascript:LaunchMergedHelp\('RFSG.chm','CVIRFSG.chm','cviniRFSG_init.html'\)) function or the [niRFSG_InitWithOptions](javascript:LaunchMergedHelp\('RFSG.chm','CVIRFSG.chm','cviniRFSG_InitWithOptions.html'\)) function and identifies a particular instrument session.|
|triggerIdentifier|ViConstString|Specifies the Script trigger to configure.|
## **Return Value**

|Name|Type|Description|
| :- | :- | :- |
|status|ViStatus|<p>Returns the status code of this operation. The status code either indicates success or describes an error or warning condition. Examine the status code from each call to an instrument driver function to determine if an error occurred. </p><p>To obtain a text description of the error code, call the [niRFSG_GetError](javascript:LaunchMergedHelp\('RFSG.chm','CVIRFSG.chm','cviniRFSG_GetError.html'\)) function.</p><p>The general meaning of the status code is as follows:</p>|

|**Value**|**Meaning**|
| :- | :- |
|0|Success|
|Positive Values|Warnings|
|Negative Values|Errors|

| :- | :- | :- |

# **niRFSG\_SendSoftwareEdgeTrigger**
## **C Function Prototype**
ViStatus niRFSG\_SendSoftwareEdgeTrigger (ViSession vi, ViInt32 trigger, ViConstString triggerIdentifier);
## **Purpose**
Forces a trigger to occur. The specified trigger generates regardless of whether the trigger has been configured as a software trigger.

**Supported Devices**: PXIe-5644/5645/5646, PXI-5670/5671, PXIe-5672/5673/5673E, PXIe-5820/5830/5831/5832/5840/5841

**Related Topics**

Triggers
## **Parameters**

|*Input*|||
| :- | :- | :- |
|Name|Type|Description|
|vi|ViSession|Identifies your instrument session. The ViSession handle is obtained from the [niRFSG_init](javascript:LaunchMergedHelp\('RFSG.chm','CVIRFSG.chm','cviniRFSG_init.html'\)) function or the [niRFSG_InitWithOptions](javascript:LaunchMergedHelp\('RFSG.chm','CVIRFSG.chm','cviniRFSG_InitWithOptions.html'\)) function and identifies a particular instrument session.|
|trigger|ViInt32|<p>Specifies the trigger to send.</p><p>**Defined Values:**</p>|

|NIRFSG\_VAL\_START\_TRIGGER|Specifies the Start Trigger.|
| :- | :- |
|NIRFSG\_VAL\_SCRIPT\_TRIGGER|Specifies the Script Trigger.|

|||**Default Value:** NIRFSG\_VAL\_START\_TRIGGER|
| :- | :- | :- |
|triggerIdentifier|ViConstString|<p>Specifies the Script Trigger to configure. This parameter is valid only when you set the **trigger** parameter to NIRFSG\_VAL\_SCRIPT\_TRIGGER. Otherwise, set the **triggerIdentifier** parameter to "" (empty string).</p><p>**Defined Values:**</p>|

|NIRFSG\_VAL\_SCRIPT\_TRIGGER0|Specifies Script Trigger 0.|
| :- | :- |
|NIRFSG\_VAL\_SCRIPT\_TRIGGER1|Specifies Script Trigger 1.|
|NIRFSG\_VAL\_SCRIPT\_TRIGGER2|Specifies Script Trigger 2.|
|NIRFSG\_VAL\_SCRIPT\_TRIGGER3|Specifies Script Trigger 3.|
|"" (empty string)|Does not specify a script trigger.|

|||**Default Value:** "" (empty string)|
| :- | :- | :- |
## **Return Value**

|Name|Type|Description|
| :- | :- | :- |
|status|ViStatus|<p>Returns the status code of this operation. The status code either indicates success or describes an error or warning condition. Examine the status code from each call to an instrument driver function to determine if an error occurred. </p><p>To obtain a text description of the error code, call the [niRFSG_GetError](javascript:LaunchMergedHelp\('RFSG.chm','CVIRFSG.chm','cviniRFSG_GetError.html'\)) function.</p><p>The general meaning of the status code is as follows:</p>|

|**Value**|**Meaning**|
| :- | :- |
|0|Success|
|Positive Values|Warnings|
|Negative Values|Errors|

| :- | :- | :- |

# **niRFSG\_ConfigureDigitalEdgeConfigurationListStepTrigger**
## **C Function Prototype**
ViStatus niRFSG\_ConfigureDigitalEdgeConfigurationListStepTrigger (ViSession vi, ViConstString source, ViInt32 edge);
## **Purpose**
Configures the Configuration List Step trigger for digital edge triggering. The NI-RFSG device must be in the Configuration state before you call this function.

**Supported Devices**: PXIe-5644/5645/5646, PXIe-5650/5651/5652, PXIe-5653/5654/5654 with PXIe-5696, PXIe-5673, PXIe-5820/5830/5831/5832/5840/5841

**Related Topics**

RF List Mode

Using RF List Mode
## **Parameters**

|*Input*|||
| :- | :- | :- |
|Name|Type|Description|
|vi|ViSession|Identifies your instrument session. The ViSession handle is obtained from the [niRFSG_init](javascript:LaunchMergedHelp\('RFSG.chm','CVIRFSG.chm','cviniRFSG_init.html'\)) function or the [niRFSG_InitWithOptions](javascript:LaunchMergedHelp\('RFSG.chm','CVIRFSG.chm','cviniRFSG_InitWithOptions.html'\)) function and identifies a particular instrument session.|
|source|ViConstString|Specifies the trigger source terminal for the digital edge Configuration List Step trigger. NI-RFSG sets the NIRFSG_ATTR_DIGITAL_EDGE_CONFIGURATION_LIST_STEP_TRIGGER_SOURCE attribute to this value. Refer to this attribute for possible values.|
|edge|ViInt32|Specifies the active edge for the digital edge Configuration List Step trigger. NI-RFSG sets the [NIRFSG_ATTR_DIGITAL_EDGE_CONFIGURATION_LIST_STEP_TRIGGER_EDGE](javascript:LaunchMergedHelp\('RFSG.chm','CVIRFSG.chm','NIRFSG_ATTR_DIGITAL_EDGE_CONFIGURATION_LIST_STEP_TRIGGER_EDGE.html'\)) attribute to this value.|
## **Return Value**

|Name|Type|Description|
| :- | :- | :- |
|status|ViStatus|<p>Returns the status code of this operation. The status code either indicates success or describes an error or warning condition. Examine the status code from each call to an instrument driver function to determine if an error occurred. </p><p>To obtain a text description of the error code, call the [niRFSG_GetError](javascript:LaunchMergedHelp\('RFSG.chm','CVIRFSG.chm','cviniRFSG_GetError.html'\)) function.</p><p>The general meaning of the status code is as follows:</p>|

|**Value**|**Meaning**|
| :- | :- |
|0|Success|
|Positive Values|Warnings|
|Negative Values|Errors|

| :- | :- | :- |

# **niRFSG\_DisableConfigurationListStepTrigger**
## **C Function Prototype**
ViStatus niRFSG\_DisableConfigurationListStepTrigger (ViSession vi)
## **Purpose**
Configures the device not to receive triggers for the configuration list. The configuration list does not advance steps if this trigger is disabled. Call this function only if a previously configured trigger needs to be disabled. The NI-RFSG device must be in the Configuration state before you call this function.

**Supported Devices**: PXIe-5644/5645/5646, PXIe-5650/5651/5652, PXIe-5653/5654/5654 with PXIe-5696, PXIe-5673, PXIe-5820/5830/5831/5832/5840/5841

**Related Topics**

RF List Mode

Using RF List Mode
## **Parameters**

|*Input*|||
| :- | :- | :- |
|Name|Type|Description|
|vi|ViSession|Identifies your instrument session. The ViSession handle is obtained from the [niRFSG_init](javascript:LaunchMergedHelp\('RFSG.chm','CVIRFSG.chm','cviniRFSG_init.html'\)) function or the [niRFSG_InitWithOptions](javascript:LaunchMergedHelp\('RFSG.chm','CVIRFSG.chm','cviniRFSG_InitWithOptions.html'\)) function and identifies a particular instrument session.|
## **Return Value**

|Name|Type|Description|
| :- | :- | :- |
|status|ViStatus|<p>Returns the status code of this operation. The status code either indicates success or describes an error or warning condition. Examine the status code from each call to an instrument driver function to determine if an error occurred. </p><p>To obtain a text description of the error code, call the [niRFSG_GetError](javascript:LaunchMergedHelp\('RFSG.chm','CVIRFSG.chm','cviniRFSG_GetError.html'\)) function.</p><p>The general meaning of the status code is as follows:</p>|

|**Value**|**Meaning**|
| :- | :- |
|0|Success|
|Positive Values|Warnings|
|Negative Values|Errors|

| :- | :- | :- |

# **niRFSG\_GetTerminalName**
## **C Function Prototype**
ViStatus niRFSG\_GetTerminalName (ViSession vi, ViInt32 signal, ViConstString signalIdentifier, ViInt32 bufferSize, ViChar terminalName[]);
## **Purpose**
Returns the fully-qualified name of the specified signal. The fully-qualified name is helpful to automatically route signals in a multisegment chassis.

**Supported Devices**: PXI/PXIe-5650/5651/5652, PXIe-5653/5654/5654 with PXIe-5696, PXI-5670/5671, PXIe-5672/5673/5673E, PXIe-5820/5830/5831/5832/5840/5841

**Related Topics**

Triggers

Events

Syntax for Terminal Names
## **Parameters**

|*Input*|||
| :- | :- | :- |
|Name|Type|Description|
|vi|ViSession|Identifies your instrument session. The ViSession handle is obtained from the [niRFSG_init](javascript:LaunchMergedHelp\('RFSG.chm','CVIRFSG.chm','cviniRFSG_init.html'\)) function or the [niRFSG_InitWithOptions](javascript:LaunchMergedHelp\('RFSG.chm','CVIRFSG.chm','cviniRFSG_InitWithOptions.html'\)) function and identifies a particular instrument session.|
|signal|ViInt32|Specifies the signal to query.<br><br>**Defined Values:** |

|NIRFSG\_VAL\_START\_TRIGGER|Queries the Start Trigger.|
| :- | :- |
|NIRFSG\_VAL\_SCRIPT\_TRIGGER|Queries a Script Trigger.|
|NIRFSG\_VAL\_MARKER\_EVENT|Queries a Marker Event.|
|NIRFSG\_VAL\_REF\_CLOCK|Queries the Reference Clock.|
|NIRFSG\_VAL\_STARTED\_EVENT|Queries the Started Event.|
|NIRFSG\_VAL\_DONE\_EVENT|Queries the Done Event.|
|NIRFSG\_VAL\_CONFIGURATION\_LIST\_STEP\_TRIGGER|Queries the Configuration List Step Trigger.|
|NIRFSG\_VAL\_CONFIGURATION\_SETTLED\_EVENT|Queries the Configuration Settled Event.|

| :- | :- | :- |
|signalIdentifier|ViConstString|Specifies which instance of the selected signal to query. This parameter is necessary when you set the **signal** parameter to NIRFSG\_VAL\_SCRIPT\_TRIGGER or NIRFSG\_VAL\_MARKER\_EVENT. Otherwise, set the **signalIdentifier** parameter to "" (empty string).<br><br>**Defined Values**: |

|NIRFSG\_VAL\_SCRIPT\_TRIGGER0|Specifies Script Trigger 0.|
| :- | :- |
|NIRFSG\_VAL\_SCRIPT\_TRIGGER1|Specifies Script Trigger 1.|
|NIRFSG\_VAL\_SCRIPT\_TRIGGER2|Specifies Script Trigger 2.|
|NIRFSG\_VAL\_SCRIPT\_TRIGGER3|Specifies Script Trigger 3.|
|NIRFSG\_VAL\_MARKER\_EVENT0|Specifies Marker 0.|
|NIRFSG\_VAL\_MARKER\_EVENT1|Specifies Marker 1.|
|NIRFSG\_VAL\_MARKER\_EVENT2|Specifies Marker 2.|
|NIRFSG\_VAL\_MARKER\_EVENT3|Specifies Marker 3.|
|"" (empty string)|Does not specify a signal identifier.|

| :- | :- | :- |
|bufferSize|ViInt32|Pass the number of bytes in the ViChar buffer you specify for the **terminalName** parameter. <br><br>If you pass 0, you can pass VI\_NULL for the **terminalName** parameter.|
|*Output*|||
|Name|Type|Description|
|terminalName|ViChar[]|Returns the string to use as the source for other devices. |
## **Return Value**

|Name|Type|Description|
| :- | :- | :- |
|status|ViStatus|<p>Returns the status code of this operation. The status code either indicates success or describes an error or warning condition. Examine the status code from each call to an instrument driver function to determine if an error occurred. </p><p>To obtain a text description of the status code, call the [niRFSG_error_message](javascript:LaunchMergedHelp\('RFSG.chm','CVIRFSG.chm','cviniRFSG_error_message.html'\)) function. To obtain additional information about the error condition, call the [niRFSG_GetError](javascript:LaunchMergedHelp\('RFSG.chm','CVIRFSG.chm','cviniRFSG_GetError.html'\)) function. To clear the error information from the driver, call the [niRFSG_ClearError](javascript:LaunchMergedHelp\('RFSG.chm','CVIRFSG.chm','cviniRFSG_ClearError.html'\)) function.</p><p>The general meaning of the status code is as follows:</p>|

|**Value**|**Meaning**|
| :- | :- |
|0|Success|
|Positive Values|Warnings|
|Negative Values|Errors|

| :- | :- | :- |

# Configure Clock

# **niRFSG\_ConfigureRefClock**
## **C Function Prototype**
ViStatus niRFSG\_ConfigureRefClock (ViSession vi, ViConstString clockSource, ViReal64 refClockRate);
## **Purpose**
Configures the NI-RFSG device Reference Clock. The Reference Clock ensures that the NI-RFSG devices are operating from a common timebase. The NI-RFSG device must be in the Configuration state before calling this function.

**Supported Devices**: PXI-5610, PXIe-5644/5645/5646, PXIe-5644/5645/5646, PXI/PXIe-5650/5651/5652, PXIe-5653/5654/5654 with PXIe-5696, PXI-5670/5671, PXIe-5672/5673/5673E, PXIe-5820/5830/5831/5832/5840/5841 

**Related Topics**

PXIe-5672 Timing Configurations

PXIe-5673 Timing Configurations

PXIe-5673E Timing Configurations

[PXIe-5830 Timing Configurations](javascript:LaunchMergedHelp\('RFSG.chm', 'PXIe-5830.chm', 'timing-configurations.html'\))

[PXIe-5831 Timing Configurations](javascript:LaunchMergedHelp\('RFSG.chm', 'PXIe-5831.chm', 'timing-configurations.html'\))
## **Parameters**

|*Input*|||
| :- | :- | :- |
|Name|Type|Description|
|vi|ViSession|Identifies your instrument session. The ViSession handle is obtained from the [niRFSG_init](javascript:LaunchMergedHelp\('RFSG.chm','CVIRFSG.chm','cviniRFSG_init.html'\)) function or the [niRFSG_InitWithOptions](javascript:LaunchMergedHelp\('RFSG.chm','CVIRFSG.chm','cviniRFSG_InitWithOptions.html'\)) function and identifies a particular instrument session.|
|refClockSource|ViConstString|Specifies the source of Reference Clock signal. <br><br>**PXIe-5841 with PXIe-5655**—Lock to the PXIe-5655 onboard clock. Connect the REF OUT connector on the PXIe-5655 to the PXIe-5841 REF IN connector. |

|NIRFSG\_VAL\_ONBOARD\_CLOCK\_STR (default)|Uses the onboard Reference Clock as the clock source.<br><br>**PXIe-5830/5831/5832**—For the PXIe-5830, connect the PXIe-5820 REF IN connector to the PXIe-3621 REF OUT connector. For the PXIe-5831, connect the PXIe-5820 REF IN connector to the PXIe-3622 REF OUT connector. For the PXIe-5832, connect the PXIe-5820 REF IN connector to the PXIe-3623 REF OUT connector. <br><br>**PXIe-5831 with PXIe-5653**—Connect the PXIe-5820 REF IN connector to the PXIe-3622 REF OUT connector. Connect the PXIe-5653 REF OUT (10 MHz) connector to the PXIe-3622 REF IN connector. <br><br>**PXIe-5832 with PXIe-5653**—Connect the PXIe-5820 REF IN connector to the PXIe-3623 REF OUT connector. Connect the PXIe-5653 REF OUT (10 MHz) connector to the PXIe-3623 REF IN connector. |
| :- | :- |
|NIRFSG\_VAL\_REF\_IN\_STR|Uses the clock signal present at the front panel REF IN connector as the clock source.<br><br>**PXIe-5830/5831/5832**—For the PXIe-5830, connect the PXIe-5820 REF IN connector to the PXIe- 3621 REF OUT connector. For the PXIe-5831, connect the PXIe-5820 REF IN connector to the PXIe-3622 REF OUT connector. For the PXIe-5832, connect the PXIe-5820 REF IN connector to the PXIe-3623 REF OUT connector. For the PXIe-5830, lock the external signal to the PXIe-3621 REF IN connector. For the PXIe-5831, lock the external signal to the PXIe-3622 REF IN connector. For the PXIe-5832, lock the external signal to the PXIe-3623 REF IN connector. <br><br>**PXIe-5831 with PXIe-5653**—Connect the PXIe-5820 REF IN connector to the PXIe-3622 REF OUT connector. Connect the PXIe-5653 REF OUT (10 MHz) connector to the PXIe-3622 REF IN connector. Lock the external signal to the PXIe-5653 REF IN connector. <br><br>**PXIe-5832 with PXIe-5653**—Connect the PXIe-5820 REF IN connector to the PXIe-3623 REF OUT connector. Connect the PXIe-5653 REF OUT (10 MHz) connector to the PXIe-3623 REF IN connector. Lock the external signal to the PXIe-5653 REF IN connector. <br><br>**PXIe-5841 with PXIe-5655**—Lock to the signal at the REF IN connector on the associated PXIe-5655. Connect the PXIe-5655 REF OUT connector to the PXIe-5841 REF IN connector.|
|NIRFSG\_VAL\_PXI\_CLK\_STR|Uses the PXI\_CLK signal, which is present on the PXI backplane, as the clock source.|
|NIRFSG\_VAL\_CLK\_IN\_STR|Uses the clock signal present at the front panel CLK IN connector as the clock source. This value is not valid for the PXIe-5644/5645/5646 or PXIe-5820/5830/5831/5831 with PXIe-5653/5832/5832 with PXIe-5653/5840/5841/5841 with PXIe-5655.|
|NIRFSG\_VAL\_REF\_IN\_2\_STR||
|NIRFSG\_VAL\_PXI\_CLK\_MASTER\_STR|This value is valid on only the PXIe-5831 with PXIe-5653 and PXIe-5832 with PXIe-5653. <br><br>**PXIe-5831 with PXIe-5653—**NI-RFSG configures the PXIe-5653 to export the Reference clock and configures the PXIe-5820 and PXIe-3622 to use PXI\_Clk as the Reference Clock source. Connect the PXIe-5653 REF OUT (10 MHz) connector to the PXI chassis REF IN connector. <br><br>**PXIe-5832 with PXIe-5653—**NI-RFSG configures the PXIe-5653 to export the Reference clock and configures the PXIe-5820 and PXIe-3623 to use PXI\_Clk as the Reference Clock source. Connect the PXIe-5653 REF OUT (10 MHz) connector to the PXI chassis REF IN connector. |

| :- | :- | :- |
|refClockRate|ViReal64|Specifies the Reference Clock rate, in hertz (Hz), of the signal present at the REF IN or CLK IN connector. The default value is NIRFSG\_VAL\_AUTO, which allows NI-RFSG to use the default Reference Clock rate for the device or automatically detect the Reference Clock rate, if supported. This parameter is only valid when the **refClockSource** parameter is set to NIRFSG\_VAL\_CLK\_IN\_STR, NIRFSG\_VAL\_REF\_IN\_STR, or NIRFSG\_VAL\_REF\_IN\_2\_STR. Refer to the [NIRFSG_ATTR_REF_CLOCK_RATE](javascript:LaunchMergedHelp\('RFSG.chm', 'CVIrfsg.chm', 'NIRFSG_ATTR_REF_CLOCK_RATE.html'\)) attribute for possible values.|
## **Return Value**

|Name|Type|Description|
| :- | :- | :- |
|status|ViStatus|<p>Returns the status code of this operation. The status code either indicates success or describes an error or warning condition. Examine the status code from each call to an instrument driver function to determine if an error occurred. </p><p>To obtain a text description of the error code, call the [niRFSG_GetError](javascript:LaunchMergedHelp\('RFSG.chm','CVIRFSG.chm','cviniRFSG_GetError.html'\)) function.</p><p>The general meaning of the status code is as follows:</p>|

|**Value**|**Meaning**|
| :- | :- |
|0|Success|
|Positive Values|Warnings|
|Negative Values|Errors|

| :- | :- | :- |

# **niRFSG\_ConfigurePXIChassisClk10**
## **C Function Prototype**
ViStatus niRFSG\_ConfigurePXIChassisClk10 (ViSession vi, ViConstString pxiClk10Source);
## **Purpose**
Specifies the signal to drive the 10 MHz Reference Clock on the PXI backplane. This option can only be configured when the PXI-5610 is in Slot 2 of the PXI chassis. The NI-RFSG device must be in the Configuration state before you call this function.

**Supported Devices**: PXI-5610, PXI-5670/5671

**Related Topics**

Timing Configurations

System Reference Clock
## **Parameters**

|*Input*|||
| :- | :- | :- |
|Name|Type|Description|
|vi|ViSession|Identifies your instrument session. The ViSession handle is obtained from the [niRFSG_init](javascript:LaunchMergedHelp\('RFSG.chm','CVIRFSG.chm','cviniRFSG_init.html'\)) function or the [niRFSG_InitWithOptions](javascript:LaunchMergedHelp\('RFSG.chm','CVIRFSG.chm','cviniRFSG_InitWithOptions.html'\)) function and identifies a particular instrument session.|
|pxiClk10Source|ViConstString|Specifies the source of the Reference Clock signal. |
## **Return Value**

|Name|Type|Description|
| :- | :- | :- |
|status|ViStatus|<p>Returns the status code of this operation. The status code either indicates success or describes an error or warning condition. Examine the status code from each call to an instrument driver function to determine if an error occurred. </p><p>To obtain a text description of the error code, call the [niRFSG_GetError](javascript:LaunchMergedHelp\('RFSG.chm','CVIRFSG.chm','cviniRFSG_GetError.html'\)) function.</p><p>The general meaning of the status code is as follows:</p>|

|**Value**|**Meaning**|
| :- | :- |
|0|Success|
|Positive Values|Warnings|
|Negative Values|Errors|

| :- | :- | :- |

# **niRFSG\_ExportSignal**
## **C Function Prototype**
ViStatus niRFSG\_ExportSignal (ViSession vi, ViInt32 signal, ViConstString signalIdentifier, ViConstString outputTerminal);
## **Purpose**
Routes signals (triggers, clocks, and events) to a specified output terminal. The NI-RFSG device must be in the Configuration state before you call this function.

You can clear a previously routed signal by exporting the signal to "" (empty string). 

**Supported Devices**:PXIe-5644/5645/5646, PXI/PXIe-5650/5651/5652, PXIe-5653/5654/5654 with PXIe-5696, PXI-5670/5671, PXIe-5672/5673/5673E, PXIe-5820/5830/5831/5832/5840/5841

**Related Topics**

Triggers

Events

PFI Lines

PXI Trigger Lines
## **Parameters**

|*Input*|||
| :- | :- | :- |
|Name|Type|Description|
|vi|ViSession|Identifies your instrument session. The ViSession handle is obtained from the [niRFSG_init](javascript:LaunchMergedHelp\('RFSG.chm','CVIRFSG.chm','cviniRFSG_init.html'\)) function or the [niRFSG_InitWithOptions](javascript:LaunchMergedHelp\('RFSG.chm','CVIRFSG.chm','cviniRFSG_InitWithOptions.html'\)) function and identifies a particular instrument session.|
|signal|ViInt32|Specifies the type of signal to route.<br><br>**Defined Values:** |

|NIRFSG\_VAL\_START\_TRIGGER|Exports a Start Trigger.|
| :- | :- |
|NIRFSG\_VAL\_SCRIPT\_TRIGGER|Exports a Script Trigger.|
|NIRFSG\_VAL\_MARKER\_EVENT|Exports a Marker Event.|
|NIRFSG\_VAL\_REF\_CLOCK|Exports the Reference Clock.|
|NIRFSG\_VAL\_STARTED\_EVENT|Exports a Started Event.|
|NIRFSG\_VAL\_DONE\_EVENT|Exports a Done Event.|
|NIRFSG\_VAL\_CONFIGURATION\_LIST\_STEP\_TRIGGER|Exports a Configuration List Step Trigger.|
|NIRFSG\_VAL\_CONFIGURATION\_SETTLED\_EVENT|Exports a Configuration Settled Event.|

| :- | :- | :- |
|signalIdentifier|ViConstString|Specifies which instance of the selected signal to export. This parameter is useful when you set the **signal** parameter to NIRFSG\_VAL\_SCRIPT\_TRIGGER or NIRFSG\_VAL\_MARKER\_EVENT. Otherwise, set the **signalIdentifier** parameter to "" (empty string).<br><br>**Defined Values**: |

|NIRFSG\_VAL\_SCRIPT\_TRIGGER0|Specifies Script Trigger 0.|
| :- | :- |
|NIRFSG\_VAL\_SCRIPT\_TRIGGER1|Specifies Script Trigger 1.|
|NIRFSG\_VAL\_SCRIPT\_TRIGGER2|Specifies Script Trigger 2.|
|NIRFSG\_VAL\_SCRIPT\_TRIGGER3|Specifies Script Trigger 3.|
|NIRFSG\_VAL\_MARKER\_EVENT0|Specifies Marker 0.|
|NIRFSG\_VAL\_MARKER\_EVENT1|Specifies Marker 1.|
|NIRFSG\_VAL\_MARKER\_EVENT2|Specifies Marker 2.|
|NIRFSG\_VAL\_MARKER\_EVENT3|Specifies Marker 3.|
|"" (empty string)|None (no signal to export)|

| :- | :- | :- |
|outputTerminal|ViConstString|Specifies the terminal where the signal is exported. You can choose not to export any signal. For the PXIe-5841 with PXIe-5655, the signal is exported to the terminal on the PXIe-5841. <br><br>**Defined Values**: |

|NIRFSG\_VAL\_DO\_NOT\_EXPORT\_STR|Does not export a signal.|
| :- | :- |
|NIRFSG\_VAL\_REF\_OUT\_STR|Exports a signal to the REF OUT connector.|
|NIRFSG\_VAL\_REF\_OUT2\_STR|Exports a signal to the REF OUT2 connector, if applicable.|
|NIRFSG\_VAL\_CLK\_OUT\_STR|Exports a signal to the CLK OUT connector.|
|NIRFSG\_VAL\_PFI0\_STR|Exports a signal to the PFI 0 terminal.|
|NIRFSG\_VAL\_PFI1\_STR|Exports a signal to the PFI 1 terminal.|
|NIRFSG\_VAL\_PFI4\_STR|Exports a signal to the PFI 4 terminal.|
|NIRFSG\_VAL\_PFI5\_STR|Exports a signal to the PFI 5 terminal.|
|NIRFSG\_VAL\_PXI\_TRIG0\_STR|Exports a signal to the PXI trigger line 0 terminal.|
|NIRFSG\_VAL\_PXI\_TRIG1\_STR|Exports a signal to the PXI trigger line 1 terminal.|
|NIRFSG\_VAL\_PXI\_TRIG2\_STR|Exports a signal to the PXI trigger line 2 terminal.|
|NIRFSG\_VAL\_PXI\_TRIG3\_STR|Exports a signal to the PXI trigger line 3 terminal.|
|NIRFSG\_VAL\_PXI\_TRIG4\_STR|Exports a signal to the PXI trigger line 4 terminal.|
|NIRFSG\_VAL\_PXI\_TRIG5\_STR|Exports a signal to the PXI trigger line 5 terminal.|
|NIRFSG\_VAL\_PXI\_TRIG6\_STR|Exports a signal to the PXI trigger line 6 terminal.|
|NIRFSG\_VAL\_PXI\_STAR\_STR|Exports a signal to the PXI star trigger line terminal. This value is not valid for the PXIe-5644/5645/5646.|
|NIRFSG\_VAL\_PXIE\_DSTARC\_STR|Exports a signal to the PXIe DStar C trigger line terminal. This value is valid on only the PXIe-5820/5830/5831/5832/5840/5841.|
|NIRFSG\_VAL\_TRIG\_OUT\_STR|Exports a signal to the TRIG IN/OUT terminal.|

| :- | :- | :- |
## **Return Value**

|Name|Type|Description|
| :- | :- | :- |
|status|ViStatus|<p>Returns the status code of this operation. The status code either indicates success or describes an error or warning condition. Examine the status code from each call to an instrument driver function to determine if an error occurred. </p><p>To obtain a text description of the error code, call the [niRFSG_GetError](javascript:LaunchMergedHelp\('RFSG.chm','CVIRFSG.chm','cviniRFSG_GetError.html'\)) function.</p><p>The general meaning of the status code is as follows:</p>|

|**Value**|**Meaning**|
| :- | :- |
|0|Success|
|Positive Values|Warnings|
|Negative Values|Errors|

| :- | :- | :- |

# De-embedding

# **niRFSG\_CreateDeembeddingSparameterTableS2PFile**
ViStatus niRFSG\_CreateDeembeddingSparameterTableS2PFile (ViSession vi, ViConstString port, ViConstString tableName, ViConstString s2pFilePath, ViInt32 sparameterOrientation);
## **Purpose**
Creates an S-parameter de-embedding table for the port based on the specified S2P file.

If you only create one table for a port, NI-RFSG automatically selects that table to de-embed the measurement.

**Supported Devices**: PXIe-5830/5831/5832/5840/5841

**Related Topics**

De-embedding Overview

S-parameters
## **Parameters**

|*Input*|||
| :- | :- | :- |
|Name|Type|Description|
|vi|ViSession|Identifies your instrument session. The ViSession handle is obtained from the [niRFSG_init](javascript:LaunchMergedHelp\('RFSG.chm','CVIRFSG.chm','cviniRFSG_init.html'\)) function or the [niRFSG_InitWithOptions](javascript:LaunchMergedHelp\('RFSG.chm','CVIRFSG.chm','cviniRFSG_InitWithOptions.html'\)) function and identifies a particular instrument session.|
|port|ViConstString|Specifies the name of the port. The only valid value for the PXIe-5840/5841 is "" (empty string).|
|tableName|ViConstString|Specifies the name of the table. The name must be unique for a given port, but not across ports. If you use the same name as an existing table, the table is replaced. |
|s2pFilePath|ViConstString|Specifies the path to the S2P file that contains de-embedding information for the specified port.|
|sparameterOrientation|ViInt32|Specifies the orientation of the data in the S2P file relative to the port on the DUT port.|

|NIRFSG\_VAL\_PORT1\_TOWARDS\_DUT (3800)|Port 1 of the S2P is oriented towards the DUT port.|
| :- | :- |
|NIRFSG\_VAL\_PORT2\_TOWARDS\_DUT (3801)|Port 2 of the S2P is oriented towards the DUT port.|

| :- | :- | :- |
## **Return Value**

|Name|Type|Description|
| :- | :- | :- |
|status|ViStatus|<p>Returns the status code of this operation. The status code either indicates success or describes an error or warning condition. Examine the status code from each call to an instrument driver function to determine if an error occurred. </p><p>To obtain a text description of the error code, call the [niRFSG_GetError](javascript:LaunchMergedHelp\('RFSG.chm','CVIRFSG.chm','cviniRFSG_GetError.html'\)) function.</p><p>The general meaning of the status code is as follows:</p>|

|**Value**|**Meaning**|
| :- | :- |
|0|Success|
|Positive Values|Warnings|
|Negative Values|Errors|

| :- | :- | :- |

# **niRFSG\_CreateDeembeddingSparameterTableArray**
ViStatus niRFSG\_CreateDeembeddingSparameterTableArray (ViSession vi, ViConstString port, ViConstString tableName, const ViReal64 frequencies[], ViInt32 frequenciesSize, const NIComplexNumber sparameterTable[], ViInt32 sparameterTableSize, ViInt32 numberOfPorts, ViInt32 sparameterOrientation);
## **Purpose**
Creates an s-parameter de-embedding table for the port from the input data.

If you only create one table for a port, NI-RFSG automatically selects that table to de-embed the measurement.

**Supported Devices**: PXIe-5830/5831/5832/5840/5841

**Related Topics**

De-embedding Overview

S-parameters
## **Parameters**

|*Input*|||
| :- | :- | :- |
|Name|Type|Description|
|vi|ViSession|Identifies your instrument session. The ViSession handle is obtained from the [niRFSG_init](javascript:LaunchMergedHelp\('RFSG.chm','CVIRFSG.chm','cviniRFSG_init.html'\)) function or the [niRFSG_InitWithOptions](javascript:LaunchMergedHelp\('RFSG.chm','CVIRFSG.chm','cviniRFSG_InitWithOptions.html'\)) function and identifies a particular instrument session.|
|port|ViConstString|Specifies the name of the port. The only valid value for the PXIe-5840/5841 is "" (empty string).|
|tableName|ViConstString|Specifies the name of the table. The name must be unique for a given port, but not across ports. If you use the same name as an existing table, the table is replaced. |
|frequencies|const ViReal64[]|Specifies the frequencies for the **sparameterTable** rows. Frequencies must be unique and in ascending order.|
|frequenciesSize|ViInt32|Specifies the size of the frequency.|
|sparameterTable|const NIComplexNumber[]|Specifies the S-parameters for each frequency. S-parameters for each frequency are placed in the array in the following order: s11, s12, s21, s22. |
|sparameterTableSize|ViInt32|Specifies the size of the S-parameter table.|
|numberOfPorts|ViInt32|Specifies the number of DUT ports.|
|sparameterOrientation|ViInt32|Specifies the orientation of the data in the S2P file relative to the port on the DUT port.|

|NIRFSG\_VAL\_PORT1\_TOWARDS\_DUT (3800)|Port 1 of the S2P is oriented towards the DUT port.|
| :- | :- |
|NIRFSG\_VAL\_PORT2\_TOWARDS\_DUT (3801)|Port 2 of the S2P is oriented towards the DUT port.|

| :- | :- | :- |
## **Return Value**

|Name|Type|Description|
| :- | :- | :- |
|status|ViStatus|<p>Returns the status code of this operation. The status code either indicates success or describes an error or warning condition. Examine the status code from each call to an instrument driver function to determine if an error occurred. </p><p>To obtain a text description of the error code, call the [niRFSG_GetError](javascript:LaunchMergedHelp\('RFSG.chm','CVIRFSG.chm','cviniRFSG_GetError.html'\)) function.</p><p>The general meaning of the status code is as follows:</p>|

|**Value**|**Meaning**|
| :- | :- |
|0|Success|
|Positive Values|Warnings|
|Negative Values|Errors|

| :- | :- | :- |

# **niRFSG\_DeleteDeembeddingTable**
ViStatus niRFSG\_DeleteDeembeddingTable (ViSession vi, ViConstString port, ViInt32 numberOfListAttributes, ViConstString tableName);
## **Purpose**
Deletes the selected de-embedding table for a given port.

**Supported Devices**: PXIe-5830/5831/5832/5840/5841
## **Parameters**

|*Input*|||
| :- | :- | :- |
|Name|Type|Description|
|vi|ViSession|Identifies your instrument session. The ViSession handle is obtained from the [niRFSG_init](javascript:LaunchMergedHelp\('RFSG.chm','CVIRFSG.chm','cviniRFSG_init.html'\)) function or the [niRFSG_InitWithOptions](javascript:LaunchMergedHelp\('RFSG.chm','CVIRFSG.chm','cviniRFSG_InitWithOptions.html'\)) function and identifies a particular instrument session.|
|port|ViConstString|Specifies the name of the port. The only valid value for the PXIe-5840/5841 is "" (empty string).|
|tableName|ViConstString|Specifies the name of the table.|
## **Return Value**

|Name|Type|Description|
| :- | :- | :- |
|status|ViStatus|<p>Returns the status code of this operation. The status code either indicates success or describes an error or warning condition. Examine the status code from each call to an instrument driver function to determine if an error occurred. </p><p>To obtain a text description of the error code, call the [niRFSG_GetError](javascript:LaunchMergedHelp\('RFSG.chm','CVIRFSG.chm','cviniRFSG_GetError.html'\)) function.</p><p>The general meaning of the status code is as follows:</p>|

|**Value**|**Meaning**|
| :- | :- |
|0|Success|
|Positive Values|Warnings|
|Negative Values|Errors|

| :- | :- | :- |

# **niRFSG\_DeleteAllDeembeddingTables**
ViStatus niRFSG\_DeleteAllDeembeddingTables (ViSession vi);
## **Purpose**
Deletes all configured de-embedding tables for the session.

**Supported Devices**: PXIe-5830/5831/5832/5840/5841
## **Parameters**

|*Input*|||
| :- | :- | :- |
|Name|Type|Description|
|vi|ViSession|Identifies your instrument session. The ViSession handle is obtained from the [niRFSG_init](javascript:LaunchMergedHelp\('RFSG.chm','CVIRFSG.chm','cviniRFSG_init.html'\)) function or the [niRFSG_InitWithOptions](javascript:LaunchMergedHelp\('RFSG.chm','CVIRFSG.chm','cviniRFSG_InitWithOptions.html'\)) function and identifies a particular instrument session.|
## **Return Value**

|Name|Type|Description|
| :- | :- | :- |
|status|ViStatus|<p>Returns the status code of this operation. The status code either indicates success or describes an error or warning condition. Examine the status code from each call to an instrument driver function to determine if an error occurred. </p><p>To obtain a text description of the error code, call the [niRFSG_GetError](javascript:LaunchMergedHelp\('RFSG.chm','CVIRFSG.chm','cviniRFSG_GetError.html'\)) function.</p><p>The general meaning of the status code is as follows:</p>|

|**Value**|**Meaning**|
| :- | :- |
|0|Success|
|Positive Values|Warnings|
|Negative Values|Errors|

| :- | :- | :- |

# **niRFSG\_ConfigureDeembeddingTableInterpolationNearest**
ViStatus niRFSG\_ConfigureDeembeddingTableInterpolationNearest (ViSession vi, ViConstString port, ViConstString tableName);
## **Purpose**
Selects the nearest interpolation method. NI-RFSG uses the parameters of the table nearest to the carrier frequency for de-embedding.

**Supported Devices**: PXIe-5830/5831/5832/5840/5841
## **Parameters**

|*Input*|||
| :- | :- | :- |
|Name|Type|Description|
|vi|ViSession|Identifies your instrument session. The ViSession handle is obtained from the [niRFSG_init](javascript:LaunchMergedHelp\('RFSG.chm','CVIRFSG.chm','cviniRFSG_init.html'\)) function or the [niRFSG_InitWithOptions](javascript:LaunchMergedHelp\('RFSG.chm','CVIRFSG.chm','cviniRFSG_InitWithOptions.html'\)) function and identifies a particular instrument session.|
|port|ViConstString|Specifies the name of the port. The only valid value for the PXIe-5840/5841 is "" (empty string).|
|tableName|ViConstString|Specifies the name of the table.|
## **Return Value**

|Name|Type|Description|
| :- | :- | :- |
|status|ViStatus|<p>Returns the status code of this operation. The status code either indicates success or describes an error or warning condition. Examine the status code from each call to an instrument driver function to determine if an error occurred. </p><p>To obtain a text description of the error code, call the [niRFSG_GetError](javascript:LaunchMergedHelp\('RFSG.chm','CVIRFSG.chm','cviniRFSG_GetError.html'\)) function.</p><p>The general meaning of the status code is as follows:</p>|

|**Value**|**Meaning**|
| :- | :- |
|0|Success|
|Positive Values|Warnings|
|Negative Values|Errors|

| :- | :- | :- |

# **niRFSG\_ConfigureDeembeddingTableInterpolationLinear**
ViStatus niRFSG\_ConfigureDeembeddingTableInterpolationLinear (ViSession vi, ViConstString port, ViConstString tableName, ViInt32 format);
## **Purpose**
Selects the linear interpolation method. If the carrier frequency does not match a row in the de-embedding table, NI-RFSG performs a linear interpolation based on the entries in the de-embedding table to determine the parameters to use for de-embedding.

**Supported Devices**: PXIe-5830/5831/5832/5840/5841
## **Parameters**

|*Input*|||
| :- | :- | :- |
|Name|Type|Description|
|vi|ViSession|Identifies your instrument session. The ViSession handle is obtained from the [niRFSG_init](javascript:LaunchMergedHelp\('RFSG.chm','CVIRFSG.chm','cviniRFSG_init.html'\)) function or the [niRFSG_InitWithOptions](javascript:LaunchMergedHelp\('RFSG.chm','CVIRFSG.chm','cviniRFSG_InitWithOptions.html'\)) function and identifies a particular instrument session.|
|port|ViConstString|Specifies the name of the port. The only valid value for the PXIe-5840/5841 is "" (empty string).|
|tableName|ViConstString|Specifies the name of the table.|
|format|ViInt32|Specifies the format of parameters to interpolate.|

|NIRFSG\_VAL\_LINEAR\_INTERPOLATION\_FORMAT\_REAL\_AND\_IMAGINARY (4000)|Results in a linear interpolation of the real portion of the complex number and a separate linear interpolation of the complex portion.|
| :- | :- |
|NIRFSG\_VAL\_LINEAR\_INTERPOLATION\_FORMAT\_MAGNITUDE\_AND\_PHASE (4001)|Results in a linear interpolation of the magnitude and a separate linear interpolation of the phase.|
|NIRFSG\_VAL\_LINEAR\_INTERPOLATION\_FORMAT\_MAGNITUDE\_DB\_AND\_PHASE (4002)|Results in a linear interpolation of the magnitude, in decibels, and a separate linear interpolation of the phase.|

| :- | :- | :- |
## **Return Value**

|Name|Type|Description|
| :- | :- | :- |
|status|ViStatus|<p>Returns the status code of this operation. The status code either indicates success or describes an error or warning condition. Examine the status code from each call to an instrument driver function to determine if an error occurred. </p><p>To obtain a text description of the error code, call the [niRFSG_GetError](javascript:LaunchMergedHelp\('RFSG.chm','CVIRFSG.chm','cviniRFSG_GetError.html'\)) function.</p><p>The general meaning of the status code is as follows:</p>|

|**Value**|**Meaning**|
| :- | :- |
|0|Success|
|Positive Values|Warnings|
|Negative Values|Errors|

| :- | :- | :- |

# **niRFSG\_ConfigureDeembeddingTableInterpolationSpline**
ViStatus niRFSG\_ConfigureDeembeddingTableInterpolationSpline (ViSession vi, ViConstString port, ViConstString tableName);
## **Purpose**
Selects the spline interpolation method. If the carrier frequency does not match a row in the de-embedding table, NI-RFSG performs a spline interpolation based on the entries in the de-embedding table to determine the parameters to use for de-embedding.

**Supported Devices**: PXIe-5830/5831/5832/5840/5841
## **Parameters**

|*Input*|||
| :- | :- | :- |
|Name|Type|Description|
|vi|ViSession|Identifies your instrument session. The ViSession handle is obtained from the [niRFSG_init](javascript:LaunchMergedHelp\('RFSG.chm','CVIRFSG.chm','cviniRFSG_init.html'\)) function or the [niRFSG_InitWithOptions](javascript:LaunchMergedHelp\('RFSG.chm','CVIRFSG.chm','cviniRFSG_InitWithOptions.html'\)) function and identifies a particular instrument session.|
|port|ViConstString|Specifies the name of the port. The only valid value for the PXIe-5840/5841 is "" (empty string).|
|tableName|ViConstString|Specifies the name of the table.|
## **Return Value**

|Name|Type|Description|
| :- | :- | :- |
|status|ViStatus|<p>Returns the status code of this operation. The status code either indicates success or describes an error or warning condition. Examine the status code from each call to an instrument driver function to determine if an error occurred. </p><p>To obtain a text description of the error code, call the [niRFSG_GetError](javascript:LaunchMergedHelp\('RFSG.chm','CVIRFSG.chm','cviniRFSG_GetError.html'\)) function.</p><p>The general meaning of the status code is as follows:</p>|

|**Value**|**Meaning**|
| :- | :- |
|0|Success|
|Positive Values|Warnings|
|Negative Values|Errors|

| :- | :- | :- |

# **niRFSG\_GetDeembeddingSparameters**
ViStatus niRFSG\_GetDeembeddingSparameters (ViSession vi, NIComplexNumber \*sparameters, ViInt32 sparametersArraySize, ViInt32 \*numberOfSparametersReturned, ViInt32 \*numberOfPorts);
## **Purpose**
Returns the S-parameters used for de-embedding a measurement on the selected port. This includes interpolation of the parameters based on the configured carrier frequency. This function returns an empty array if no de-embedding is completed.

If you want to call this function just to get the required buffer size, you can pass 0 for **S-parameter Size** and VI\_NULL for the **S-parameters** buffer.

**Supported Devices**: PXIe-5830/5831/5832/5840/5841
## **Parameters**

|*Input*|||
| :- | :- | :- |
|Name|Type|Description|
|vi|ViSession|Identifies your instrument session. The ViSession handle is obtained from the [niRFSG_init](javascript:LaunchMergedHelp\('RFSG.chm','CVIRFSG.chm','cviniRFSG_init.html'\)) function or the [niRFSG_InitWithOptions](javascript:LaunchMergedHelp\('RFSG.chm','CVIRFSG.chm','cviniRFSG_InitWithOptions.html'\)) function and identifies a particular instrument session.|
|sparametersArraySize|ViInt32|Specifies the size of the array that is returned by the **sparameters** output.|
|*Output*|||
|Name|Type|Description|
|sparameters|NIComplexNumber\*|Returns an array of S-parameters. The S-parameters are returned in the following order: s11, s12, s21, s22. |
|numberOfSparametersReturned|ViInt32\*|Returns the number of S-parameters.|
|numberOfPorts|ViInt32\*|Returns the number of S-parameter ports. The **sparameter** array is always *n* x *n*, where span *n* is the number of ports.|
## **Return Value**

|Name|Type|Description|
| :- | :- | :- |
|status|ViStatus|<p>Returns the status code of this operation. The status code either indicates success or describes an error or warning condition. Examine the status code from each call to an instrument driver function to determine if an error occurred. </p><p>To obtain a text description of the error code, call the [niRFSG_GetError](javascript:LaunchMergedHelp\('RFSG.chm','CVIRFSG.chm','cviniRFSG_GetError.html'\)) function.</p><p>The general meaning of the status code is as follows:</p>|

|**Value**|**Meaning**|
| :- | :- |
|0|Success|
|Positive Values|Warnings|
|Negative Values|Errors|

| :- | :- | :- |

# Peer To Peer (P2P)

# **niRFSG\_GetStreamEndpointHandle**
## **C Function Prototype**
ViStatus niRFSG\_GetStreamEndpointHandle (ViSession vi, ViConstString streamEndpoint, ViUInt32\* readerHandle);
## **Purpose**
Returns a reader endpoint handle that can be used with NI-P2P to configure a peer-to-peer stream with an RF signal generator endpoint.

**Supported Devices**: PXIe-5673E, PXIe-5820/5830/5831/5832/5840/5841

**Related Topics**

Configuring a Peer-to-Peer Endpoint

Configuring Flow Control
## **Parameters**

|*Input*|||
| :- | :- | :- |
|Name|Type|Description|
|vi|ViSession|Identifies your instrument session. The ViSession handle is obtained from the [niRFSG_init](javascript:LaunchMergedHelp\('RFSG.chm','CVIRFSG.chm','cviniRFSG_init.html'\)) function or the [niRFSG_InitWithOptions](javascript:LaunchMergedHelp\('RFSG.chm','CVIRFSG.chm','cviniRFSG_InitWithOptions.html'\)) function and identifies a particular instrument session.|
|streamEndpoint|ViConstString|Specifies the stream endpoint FIFO to configure.|
|*Output*|||
|Name|Type|Description|
|readerHandle|ViUInt32\*|Returns the reader endpoint handle that is used with NI-P2P to create a stream with the NI-RFSG device as an endpoint.|
## **Return Value**

|Name|Type|Description|
| :- | :- | :- |
|status|ViStatus|<p>Returns the status code of this operation. The status code either indicates success or describes an error or warning condition. Examine the status code from each call to an instrument driver function to determine if an error occurred. </p><p>To obtain a text description of the error code, call the [niRFSG_GetError](javascript:LaunchMergedHelp\('RFSG.chm','CVIRFSG.chm','cviniRFSG_GetError.html'\)) function.</p><p>The general meaning of the status code is as follows:</p>|

|**Value**|**Meaning**|
| :- | :- |
|0|Success|
|Positive Values|Warnings|
|Negative Values|Errors|

| :- | :- | :- |

# **niRFSG\_WriteP2PEndpointI16**
## **C Function Prototype**
ViStatus niRFSG\_WriteP2PEndpointI16 (ViSession vi, ViConstString streamEndpoint, ViInt32 numberOfSamples, ViInt16 endpointData[])
## **Purpose**
Writes an array of 16-bit integer data to the peer-to-peer endpoint. Use this function to write initial data from the host to the endpoint before starting generation to avoid an underflow when you start the generation.

**Supported Devices**: PXIe-5673E

**Related Topics**

Peer-to-Peer Data Streaming—Refer to this topic for more information about configuring a stream.

Configuring Flow Control

Starting Peer-to-Peer Generation

Reconfiguring a Stream
## **Parameters**

|*Input*|||
| :- | :- | :- |
|Name|Type|Description|
|vi|ViSession|Identifies your instrument session. The ViSession handle is obtained from the [niRFSG_init](javascript:LaunchMergedHelp\('RFSG.chm','CVIRFSG.chm','cviniRFSG_init.html'\)) function or the [niRFSG_InitWithOptions](javascript:LaunchMergedHelp\('RFSG.chm','CVIRFSG.chm','cviniRFSG_InitWithOptions.html'\)) function and identifies a particular instrument session.|
|streamEndpoint|ViConstString|Specifies the stream endpoint FIFO to configure.|
|numberOfSamples|ViInt32|Specifies the number of samples to write into the endpoint FIFO.|
|endpointData|ViInt16 []|Specifies the array of data to write into the endpoint FIFO. The binary data is left-justified.|
## **Return Value**

|Name|Type|Description|
| :- | :- | :- |
|status|ViStatus|<p>Returns the status code of this operation. The status code either indicates success or describes an error or warning condition. Examine the status code from each call to an instrument driver function to determine if an error occurred. </p><p>To obtain a text description of the error code, call the [niRFSG_GetError](javascript:LaunchMergedHelp\('RFSG.chm','CVIRFSG.chm','cviniRFSG_GetError.html'\)) function.</p><p>The general meaning of the status code is as follows:</p>|

|**Value**|**Meaning**|
| :- | :- |
|0|Success|
|Positive Values|Warnings|
|Negative Values|Errors|

| :- | :- | :- |

# Scripting

# **niRFSG\_CheckIfScriptExists**
## **C Function Prototype**
ViStatus niRFSG\_CheckIfScriptExists (ViSession vi, ViConstString scriptName, ViBoolean\* scriptExists);
## **Purpose**
Returns whether the script that you specify as **scriptName** exists. 

**Supported Devices**: PXIe-5673/5673E
## **Parameters**

|*Input*|||
| :- | :- | :- |
|Name|Type|Description|
|vi|ViSession|Identifies your instrument session. The ViSession handle is obtained from the [niRFSG_init](javascript:LaunchMergedHelp\('RFSG.chm','CVIRFSG.chm','cviniRFSG_init.html'\)) function or the [niRFSG_InitWithOptions](javascript:LaunchMergedHelp\('RFSG.chm','CVIRFSG.chm','cviniRFSG_InitWithOptions.html'\)) function and identifies a particular instrument session.|
|scriptName|ViConstString|Specifies the name of the script. This string is case-insensitive.|
|*Output*|||
|Name|Type|Description|
|scriptExists|ViBoolean\*|Returns VI\_TRUE if the script exists. <br><br>**Defined Values**: |

|VI\_TRUE|The script exists.|
| :- | :- |
|VI\_FALSE|The script does not exist.|

| :- | :- | :- |
## **Return Value**

|Name|Type|Description|
| :- | :- | :- |
|status|ViStatus|<p>Returns the status code of this operation. The status code either indicates success or describes an error or warning condition. Examine the status code from each call to an instrument driver function to determine if an error occurred. </p><p>To obtain a text description of the error code, call the [niRFSG_GetError](javascript:LaunchMergedHelp\('RFSG.chm','CVIRFSG.chm','cviniRFSG_GetError.html'\)) function.</p><p>The general meaning of the status code is as follows:</p>|

|**Value**|**Meaning**|
| :- | :- |
|0|Success|
|Positive Values|Warnings|
|Negative Values|Errors|

| :- | :- | :- |

# **niRFSG\_WriteScript**
## **C Function Prototype**
ViStatus niRFSG\_WriteScript (ViSession vi, ViConstString script);
## **Purpose**
Writes a script to the device to control waveform generation in Script mode. First, configure your device for Script mode by calling the [niRFSG_ConfigureGenerationMode](javascript:LaunchMergedHelp\('RFSG.chm','CVIRFSG.chm','cviniRFSG_ConfigureGenerationMode.html'\)) function. The NI-RFSG device must be in the Configuration state before calling the niRFSG\_WriteScript function.

|![Note](Aspose.Words.f64c409b-e43e-449e-924e-6094cc6b89d4.001.png)|**Note**  If you are using an RF vector signal transceiver (VST) device, some script instructions may not be supported.|
| :- | :- |
**Supported Devices**: PXIe-5644/5645/5646, PXI-5670/5671, PXIe-5672/5673/5673E, PXIe-5820/5830/5831/5832/5840/5841 

**Related Topics**

Scripting Instructions—Refer to this topic for more information about VST restrictions on scripts.

Common Scripting Use Cases
## **Parameters**

|*Input*|||
| :- | :- | :- |
|Name|Type|Description|
|vi|ViSession|Identifies your instrument session. The ViSession handle is obtained from the [niRFSG_init](javascript:LaunchMergedHelp\('RFSG.chm','CVIRFSG.chm','cviniRFSG_init.html'\)) function or the [niRFSG_InitWithOptions](javascript:LaunchMergedHelp\('RFSG.chm','CVIRFSG.chm','cviniRFSG_InitWithOptions.html'\)) function and identifies a particular instrument session.|
|script|ViConstString|Specifies a string containing a syntactically correct script. NI-RFSG supports multiple scripts that are selected with the NIRFSG_ATTR_SELECTED_SCRIPT for more information about using scripts. |
## **Return Value**

|Name|Type|Description|
| :- | :- | :- |
|status|ViStatus|<p>Returns the status code of this operation. The status code either indicates success or describes an error or warning condition. Examine the status code from each call to an instrument driver function to determine if an error occurred. </p><p>To obtain a text description of the error code, call the [niRFSG_GetError](javascript:LaunchMergedHelp\('RFSG.chm','CVIRFSG.chm','cviniRFSG_GetError.html'\)) function.</p><p>The general meaning of the status code is as follows:</p>|

|**Value**|**Meaning**|
| :- | :- |
|0|Success|
|Positive Values|Warnings|
|Negative Values|Errors|

| :- | :- | :- |

# **niRFSG\_ConfigureOutputEnabled**
## **C Function Prototype**
ViStatus niRFSG\_ConfigureOutputEnabled (ViSession vi, ViBoolean output\_enabled);
## **Purpose**
Enables or disables signal output. Setting **output\_enabled** to VI\_FALSE while in the Generation state attenuates the generated signal so that no signal is output.

**Supported Devices**: PXI-5610, PXIe-5611, PXIe-5644/5645/5646, PXI/PXIe-5650/5651/5652, PXIe-5653/5654/5654 with PXIe-5696, PXI-5670/5671, PXIe-5672/5673/5673E, PXIe-5820/5830/5831/5832/5840/5841

**Related Topics**

Output Enabled

NI-RFSG Instrument Driver Programming Flow

RF List Mode
## **Parameters**

|*Input*|||
| :- | :- | :- |
|Name|Type|Description|
|vi|ViSession|Identifies your instrument session. The ViSession handle is obtained from the [niRFSG_init](javascript:LaunchMergedHelp\('RFSG.chm','CVIRFSG.chm','cviniRFSG_init.html'\)) function or the [niRFSG_InitWithOptions](javascript:LaunchMergedHelp\('RFSG.chm','CVIRFSG.chm','cviniRFSG_InitWithOptions.html'\)) function and identifies a particular instrument session.|
|output\_enabled|ViBoolean|Specifies whether you want to enable or disable the output.|
## **Return Value**

|Name|Type|Description|
| :- | :- | :- |
|status|ViStatus|<p>Returns the status code of this operation. The status code either indicates success or describes an error or warning condition. Examine the status code from each call to an instrument driver function to determine if an error occurred. </p><p>To obtain a text description of the error code, call the [niRFSG_GetError](javascript:LaunchMergedHelp\('RFSG.chm','CVIRFSG.chm','cviniRFSG_GetError.html'\)) function.</p><p>The general meaning of the status code is as follows:</p>|

|**Value**|**Meaning**|
| :- | :- |
|0|Success|
|Positive Values|Warnings|
|Negative Values|Errors|

| :- | :- | :- |

# **niRFSG\_ConfigureIQEnabled**
## **C Function Prototype**
ViStatus niRFSG\_ConfigureIQEnabled (ViSession vi, ViBoolean enabled);
## **Purpose**
Configures the NI-RFSG device to apply I/Q (vector) modulation to the RF output signal. I/Q modulation must be enabled in order to generate any arbitrary (non-sine) waveform; if I/Q modulation is disabled, a sine tone is always generated, regardless if an arbitrary waveform is written. The NI-RFSG device must be in the Configuration state before calling this function.

|![ ](Aspose.Words.f64c409b-e43e-449e-924e-6094cc6b89d4.001.png)|**Note**  This function is obsolete. Use the [NIRFSG_ATTR_GENERATION_MODE](javascript:LaunchMergedHelp\('RFSG.chm','CVIRFSG.chm','NIRFSG_ATTR_GENERATION_MODE.html'\)) attribute to enable I/Q modulation instead.|
| :- | :- |
Upon device initialization, or calling the [niRFSG_reset](javascript:LaunchMergedHelp\('RFSG.chm','CVIRFSG.chm','cviniRFSG_reset.html'\)) function or the [niRFSG_ResetDevice](javascript:LaunchMergedHelp\('RFSG.chm','CVIRFSG.chm','cviniRFSG_ResetDevice.html'\)) function, I/Q modulation is disabled.
## **Parameters**

|*Input*|||
| :- | :- | :- |
|Name|Type|Description|
|vi|ViSession|Identifies your instrument session. The ViSession handle is obtained from the [niRFSG_init](javascript:LaunchMergedHelp\('RFSG.chm','CVIRFSG.chm','cviniRFSG_init.html'\)) function or the [niRFSG_InitWithOptions](javascript:LaunchMergedHelp\('RFSG.chm','CVIRFSG.chm','cviniRFSG_InitWithOptions.html'\)) function and identifies a particular instrument session.|
|enabled|ViBoolean|NI-RFSG sets the [NIRFSG_ATTR_IQ_ENABLED](javascript:LaunchMergedHelp\('RFSG.chm','CVIRFSG.chm','NIRFSG_ATTR_IQ_ENABLED.html'\)) attribute to this value.<br><br>**Defined Values**: |

|VI\_TRUE|Enables IQ (vector) modulation (arbitrary waveform generation)|
| :- | :- |
|VI\_FALSE|Disables IQ (vector) modulation (sine wave generation)|

| :- | :- | :- |
## **Return Value**

|Name|Type|Description|
| :- | :- | :- |
|status|ViStatus|<p>Returns the status code of this operation. The status code either indicates success or describes an error or warning condition. Examine the status code from each call to an instrument driver function to determine if an error occurred. </p><p>To obtain a text description of the error code, call the [niRFSG_GetError](javascript:LaunchMergedHelp\('RFSG.chm','CVIRFSG.chm','cviniRFSG_GetError.html'\)) function.</p><p>The general meaning of the status code is as follows:</p>|

|**Value**|**Meaning**|
| :- | :- |
|0|Success|
|Positive Values|Warnings|
|Negative Values|Errors|

| :- | :- | :- |

# Set/get/check Attribute

# Set Attribute

# **niRFSG\_SetAttributeViInt32**
## **C Function Prototype**
ViStatus niRFSG\_SetAttributeViInt32 (ViSession vi, ViConstString channelName, ViAttr attributeID, ViInt32 attributeValue);
## **Purpose**
Sets the value of a ViInt32 attribute.

Use this low-level function to set the values of inherent IVI attributes, class-defined attributes, and instrument-specific attributes. If the attribute represents an instrument state, this function performs instrument I/O in the following cases:

- State caching is disabled for the entire session or for the particular attribute.
- State caching is enabled, and the currently cached value is invalid or is different than the value you specify. 

NI-RFSG contains high-level functions that set most of the instrument attributes. Use the high-level driver functions as much as possible, as they handle order dependencies and multithread locking. The high-level functions also perform status checking only after setting all of the attributes. In contrast, when you set multiple attributes using the SetAttribute functions, the functions check the instrument status after each call.

Also, when state caching is enabled, the high-level functions that configure multiple attributes perform instrument I/O only for the attributes whose value you change. Thus, you can safely call the high-level functions without the penalty of redundant instrument I/O.
## **Parameters**

|*Input*|||
| :- | :- | :- |
|Name|Type|Description|
|vi|ViSession|Identifies your instrument session. The ViSession handle is obtained from the [niRFSG_init](javascript:LaunchMergedHelp\('RFSG.chm','CVIRFSG.chm','cviniRFSG_init.html'\)) function or the [niRFSG_InitWithOptions](javascript:LaunchMergedHelp\('RFSG.chm','CVIRFSG.chm','cviniRFSG_InitWithOptions.html'\)) function and identifies a particular instrument session.|
|channelName|ViConstString|<p>Specifies the waveform name and the marker name. </p><p>Example:</p><p>"waveform::waveform0/marker0"</p>|
|attributeID|ViAttr|Pass the ID of an attribute. |
|attributeValue|ViInt32|Specifies the value to which you want to set the attribute.|

|![ ](Aspose.Words.f64c409b-e43e-449e-924e-6094cc6b89d4.001.png)|**Note**  Some values may not be valid. The allowed values depend on the current settings of the instrument session.|
| :- | :- |

| :- | :- | :- |
## **Return Value**

|Name|Type|Description|
| :- | :- | :- |
|status|ViStatus|<p>Returns the status code of this operation. The status code either indicates success or describes an error or warning condition. Examine the status code from each call to an instrument driver function to determine if an error occurred. </p><p>To obtain a text description of the error code, call the [niRFSG_GetError](javascript:LaunchMergedHelp\('RFSG.chm','CVIRFSG.chm','cviniRFSG_GetError.html'\)) function.</p><p>The general meaning of the status code is as follows:</p>|

|**Value**|**Meaning**|
| :- | :- |
|0|Success|
|Positive Values|Warnings|
|Negative Values|Errors|

| :- | :- | :- |

# **niRFSG\_SetAttributeViInt64**
## **C Function Prototype**
ViStatus niRFSG\_SetAttributeViInt64 (ViSession vi, ViConstString channelName, ViAttr attributeID, ViInt64 Attribute\_Value);
## **Purpose**
Sets the value of a ViInt64 attribute.

Use this low-level function to set the values of inherent IVI attributes, class-defined attributes, and instrument-specific attributes. If the attribute represents an instrument state, this function performs instrument I/O in the following cases:

- State caching is disabled for the entire session or for the particular attribute.
- State caching is enabled, and the currently cached value is invalid or is different than the value you specify. 

NI-RFSG contains high-level functions that set most of the instrument attributes. Use the high-level driver functions as much as possible, as they handle order dependencies and multithread locking. The high-level functions also perform status checking only after setting all of the attributes. In contrast, when you set multiple attributes using the SetAttribute functions, the functions check the instrument status after each call.

Also, when state caching is enabled, the high-level functions that configure multiple attributes perform instrument I/O only for the attributes whose value you change. Thus, you can safely call the high-level functions without the penalty of redundant instrument I/O.
## **Parameters**

|*Input*|||
| :- | :- | :- |
|Name|Type|Description|
|vi|ViSession|Identifies your instrument session. The ViSession handle is obtained from the [niRFSG_init](javascript:LaunchMergedHelp\('RFSG.chm','CVIRFSG.chm','cviniRFSG_init.html'\)) function or the [niRFSG_InitWithOptions](javascript:LaunchMergedHelp\('RFSG.chm','CVIRFSG.chm','cviniRFSG_InitWithOptions.html'\)) function and identifies a particular instrument session.|
|channelName|ViConstString|<p>Specifies the waveform name and the marker name. </p><p>Example:</p><p>"waveform::waveform0/marker0"</p>|
|attributeID|ViAttr|Pass the ID of an attribute. |
|Attribute\_Value|ViInt64|Pass the value to which you want to set the attribute. |

|![ ](Aspose.Words.f64c409b-e43e-449e-924e-6094cc6b89d4.001.png)|**Note**  Some values may not be valid. The allowed values depend on the current settings of the instrument session.|
| :- | :- |

| :- | :- | :- |
## **Return Value**

|Name|Type|Description|
| :- | :- | :- |
|status|ViStatus|<p>Returns the status code of this operation. The status code either indicates success or describes an error or warning condition. Examine the status code from each call to an instrument driver function to determine if an error occurred. </p><p>To obtain a text description of the error code, call the [niRFSG_GetError](javascript:LaunchMergedHelp\('RFSG.chm','CVIRFSG.chm','cviniRFSG_GetError.html'\)) function.</p><p>The general meaning of the status code is as follows:</p>|

|**Value**|**Meaning**|
| :- | :- |
|0|Success|
|Positive Values|Warnings|
|Negative Values|Errors|

| :- | :- | :- |

# **niRFSG\_SetAttributeViReal64**
## **C Function Prototype**
ViStatus niRFSG\_SetAttributeViReal64 (ViSession vi, ViConstString channelName, ViAttr attributeID, ViReal64 attributeValue);
## **Purpose**
Sets the value of a ViReal64 attribute.

Use this low-level function to set the values of inherent IVI attributes, class-defined attributes, and instrument-specific attributes. If the attribute represents an instrument state, this function performs instrument I/O in the following cases:

- State caching is disabled for the entire session or for the particular attribute.
- State caching is enabled, and the currently cached value is invalid or is different than the value you specify. 

NI-RFSG contains high-level functions that set most of the instrument attributes. Use the high-level driver functions as much as possible, as they handle order dependencies and multithread locking. The high-level functions also perform status checking only after setting all of the attributes. In contrast, when you set multiple attributes using the SetAttribute functions, the functions check the instrument status after each call.

Also, when state caching is enabled, the high-level functions that configure multiple attributes perform instrument I/O only for the attributes whose value you change. Thus, you can safely call the high-level functions without the penalty of redundant instrument I/O.
## **Parameters**

|*Input*|||
| :- | :- | :- |
|Name|Type|Description|
|vi|ViSession|Identifies your instrument session. The ViSession handle is obtained from the [niRFSG_init](javascript:LaunchMergedHelp\('RFSG.chm','CVIRFSG.chm','cviniRFSG_init.html'\)) function or the [niRFSG_InitWithOptions](javascript:LaunchMergedHelp\('RFSG.chm','CVIRFSG.chm','cviniRFSG_InitWithOptions.html'\)) function and identifies a particular instrument session.|
|channelName|ViConstString|<p>Specifies the waveform name and the marker name. </p><p>Example:</p><p>"waveform::waveform0/marker0"</p>|
|attributeID|ViAttr|Pass the ID of an attribute. |
|attributeValue|ViReal64|Pass the value to which you want to set the attribute.|

|![ ](Aspose.Words.f64c409b-e43e-449e-924e-6094cc6b89d4.001.png)|**Note**  Some values may not be valid. The allowed values depend on the current settings of the instrument session.|
| :- | :- |

| :- | :- | :- |
## **Return Value**

|Name|Type|Description|
| :- | :- | :- |
|status|ViStatus|<p>Returns the status code of this operation. The status code either indicates success or describes an error or warning condition. Examine the status code from each call to an instrument driver function to determine if an error occurred. </p><p>To obtain a text description of the error code, call the [niRFSG_GetError](javascript:LaunchMergedHelp\('RFSG.chm','CVIRFSG.chm','cviniRFSG_GetError.html'\)) function.</p><p>The general meaning of the status code is as follows:</p>|

|**Value**|**Meaning**|
| :- | :- |
|0|Success|
|Positive Values|Warnings|
|Negative Values|Errors|

| :- | :- | :- |

# **niRFSG\_SetAttributeViString**
## **C Function Prototype**
ViStatus niRFSG\_SetAttributeViString (ViSession vi, ViConstString channelName, ViAttr attributeID, ViConstString attributeValue);
## **Purpose**
Sets the value of a ViString attribute.

Use this low-level function to set the values of inherent IVI attributes, class-defined attributes, and instrument-specific attributes. If the attribute represents an instrument state, this function performs instrument I/O in the following cases:

- State caching is disabled for the entire session or for the particular attribute.
- State caching is enabled, and the currently cached value is invalid or is different than the value you specify. 

NI-RFSG contains high-level functions that set most of the instrument attributes. Use the high-level driver functions as much as possible, as they handle order dependencies and multithread locking. The high-level functions also perform status checking only after setting all of the attributes. In contrast, when you set multiple attributes using the SetAttribute functions, the functions check the instrument status after each call.

Also, when state caching is enabled, the high-level functions that configure multiple attributes perform instrument I/O only for the attributes whose value you change. Thus, you can safely call the high-level functions without the penalty of redundant instrument I/O.
## **Parameters**

|*Input*|||
| :- | :- | :- |
|Name|Type|Description|
|vi|ViSession|Identifies your instrument session. The ViSession handle is obtained from the [niRFSG_init](javascript:LaunchMergedHelp\('RFSG.chm','CVIRFSG.chm','cviniRFSG_init.html'\)) function or the [niRFSG_InitWithOptions](javascript:LaunchMergedHelp\('RFSG.chm','CVIRFSG.chm','cviniRFSG_InitWithOptions.html'\)) function and identifies a particular instrument session.|
|channelName|ViConstString|<p>Specifies the waveform name and the marker name. </p><p>Example:</p><p>"waveform::waveform0/marker0"</p>|
|attributeID|ViAttr|Pass the ID of an attribute. |
|attributeValue|ViConstString|Pass the value to which you want to set the attribute.|

|![ ](Aspose.Words.f64c409b-e43e-449e-924e-6094cc6b89d4.001.png)|**Note**  Some values may not be valid. The allowed values depend on the current settings of the instrument session.|
| :- | :- |

| :- | :- | :- |
## **Return Value**

|Name|Type|Description|
| :- | :- | :- |
|status|ViStatus|<p>Returns the status code of this operation. The status code either indicates success or describes an error or warning condition. Examine the status code from each call to an instrument driver function to determine if an error occurred. </p><p>To obtain a text description of the error code, call the [niRFSG_GetError](javascript:LaunchMergedHelp\('RFSG.chm','CVIRFSG.chm','cviniRFSG_GetError.html'\)) function.</p><p>The general meaning of the status code is as follows:</p>|

|**Value**|**Meaning**|
| :- | :- |
|0|Success|
|Positive Values|Warnings|
|Negative Values|Errors|

| :- | :- | :- |

# **niRFSG\_SetAttributeViBoolean**
## **C Function Prototype**
ViStatus niRFSG\_SetAttributeViBoolean (ViSession vi, ViConstString channelName, ViAttr attributeID, ViBoolean attributeValue);
## **Purpose**
Sets the value of a ViBoolean attribute.

Use this low-level function to set the values of inherent IVI attributes, class-defined attributes, and instrument-specific attributes. If the attribute represents an instrument state, this function performs instrument I/O in the following cases:

- State caching is disabled for the entire session or for the particular attribute.
- State caching is enabled, and the currently cached value is invalid or is different than the value you specify. 

NI-RFSG contains high-level functions that set most of the instrument attributes. Use the high-level driver functions as much as possible, as they handle order dependencies and multithread locking. The high-level functions also perform status checking only after setting all of the attributes. In contrast, when you set multiple attributes using the SetAttribute functions, the functions check the instrument status after each call.

Also, when state caching is enabled, the high-level functions that configure multiple attributes perform instrument I/O only for the attributes whose value you change. Thus, you can safely call the high-level functions without the penalty of redundant instrument I/O.
## **Parameters**

|*Input*|||
| :- | :- | :- |
|Name|Type|Description|
|vi|ViSession|Identifies your instrument session. The ViSession handle is obtained from the [niRFSG_init](javascript:LaunchMergedHelp\('RFSG.chm','CVIRFSG.chm','cviniRFSG_init.html'\)) function or the [niRFSG_InitWithOptions](javascript:LaunchMergedHelp\('RFSG.chm','CVIRFSG.chm','cviniRFSG_InitWithOptions.html'\)) function and identifies a particular instrument session.|
|channelName|ViConstString|<p>Specifies the waveform name and the marker name. </p><p>Example:</p><p>"waveform::waveform0/marker0"</p>|
|attributeID|ViAttr|Pass the ID of an attribute. |
|attributeValue|ViBoolean|Pass the value to which you want to set the attribute.|

|![ ](Aspose.Words.f64c409b-e43e-449e-924e-6094cc6b89d4.001.png)|**Note**  Some values may not be valid. The allowed values depend on the current settings of the instrument session.|
| :- | :- |

| :- | :- | :- |
## **Return Value**

|Name|Type|Description|
| :- | :- | :- |
|status|ViStatus|<p>Returns the status code of this operation. The status code either indicates success or describes an error or warning condition. Examine the status code from each call to an instrument driver function to determine if an error occurred. </p><p>To obtain a text description of the error code, call the [niRFSG_GetError](javascript:LaunchMergedHelp\('RFSG.chm','CVIRFSG.chm','cviniRFSG_GetError.html'\)) function.</p><p>The general meaning of the status code is as follows:</p>|

|**Value**|**Meaning**|
| :- | :- |
|0|Success|
|Positive Values|Warnings|
|Negative Values|Errors|

| :- | :- | :- |

# **niRFSG\_SetAttributeViSession**
## **C Function Prototype**
ViStatus niRFSG\_SetAttributeViSession (ViSession vi, ViConstString channelName, ViAttr attributeID, ViSession attributeValue);
## **Purpose**
Sets the value of a ViSession attribute.

Use this low-level function to set the values of inherent IVI attributes, class-defined attributes, and instrument-specific attributes. If the attribute represents an instrument state, this function performs instrument I/O in the following cases:

- State caching is disabled for the entire session or for the particular attribute.
- State caching is enabled, and the currently cached value is invalid or is different than the value you specify. 

NI-RFSG contains high-level functions that set most of the instrument attributes. Use the high-level driver functions as much as possible, as they handle order dependencies and multithread locking. The high-level functions also perform status checking only after setting all of the attributes. In contrast, when you set multiple attributes using the SetAttribute functions, the functions check the instrument status after each call.

Also, when state caching is enabled, the high-level functions that configure multiple attributes perform instrument I/O only for the attributes whose value you change. Thus, you can safely call the high-level functions without the penalty of redundant instrument I/O.
## **Parameters**

|*Input*|||
| :- | :- | :- |
|Name|Type|Description|
|vi|ViSession|Identifies your instrument session. The ViSession handle is obtained from the [niRFSG_init](javascript:LaunchMergedHelp\('RFSG.chm','CVIRFSG.chm','cviniRFSG_init.html'\)) function or the [niRFSG_InitWithOptions](javascript:LaunchMergedHelp\('RFSG.chm','CVIRFSG.chm','cviniRFSG_InitWithOptions.html'\)) function and identifies a particular instrument session.|
|channelName|ViConstString|<p>Specifies the waveform name and the marker name. </p><p>Example:</p><p>"waveform::waveform0/marker0"</p>|
|attributeID|ViAttr|Pass the ID of an attribute. |
|attributeValue|ViSession|Pass the value to which you want to set the attribute.|

|![ ](Aspose.Words.f64c409b-e43e-449e-924e-6094cc6b89d4.001.png)|**Note**  Some values may not be valid. The allowed values depend on the current settings of the instrument session.|
| :- | :- |

| :- | :- | :- |
## **Return Value**

|Name|Type|Description|
| :- | :- | :- |
|status|ViStatus|<p>Returns the status code of this operation. The status code either indicates success or describes an error or warning condition. Examine the status code from each call to an instrument driver function to determine if an error occurred. </p><p>To obtain a text description of the error code, call the [niRFSG_GetError](javascript:LaunchMergedHelp\('RFSG.chm','CVIRFSG.chm','cviniRFSG_GetError.html'\)) function.</p><p>The general meaning of the status code is as follows:</p>|

|**Value**|**Meaning**|
| :- | :- |
|0|Success|
|Positive Values|Warnings|
|Negative Values|Errors|

| :- | :- | :- |

# Get Attribute

# **niRFSG\_GetAttributeViInt32**
## **C Function Prototype**
ViStatus niRFSG\_GetAttributeViInt32 (ViSession vi, ViConstString channelName, ViAttr attributeID, ViInt32\* attributeValue);
## **Purpose**
Queries the value of a ViInt32 attribute.

Use this low-level function to get the values of inherent IVI attributes, class-defined attributes, and instrument-specific attributes. If the attribute represents an instrument state, this function performs instrument I/O in the following cases:

- State caching is disabled for the entire session or for the particular attribute.
- State caching is enabled, and the currently cached value is invalid. 
## **Parameters**

|*Input*|||
| :- | :- | :- |
|Name|Type|Description|
|vi|ViSession|Identifies your instrument session. The ViSession handle is obtained from the [niRFSG_init](javascript:LaunchMergedHelp\('RFSG.chm','CVIRFSG.chm','cviniRFSG_init.html'\)) function or the [niRFSG_InitWithOptions](javascript:LaunchMergedHelp\('RFSG.chm','CVIRFSG.chm','cviniRFSG_InitWithOptions.html'\)) function and identifies a particular instrument session.|
|channelName|ViConstString|<p>Specifies the waveform name and the marker name. </p><p>Example:</p><p>"waveform::waveform0/marker0"</p>|
|attributeID|ViAttr|Pass the ID of an attribute. |
|*Output*|||
|Name|Type|Description|
|attributeValue|ViInt32\*|Returns the current value of the attribute. Pass the address of a ViInt32 variable.|
## **Return Value**

|Name|Type|Description|
| :- | :- | :- |
|status|ViStatus|<p>Returns the status code of this operation. The status code either indicates success or describes an error or warning condition. Examine the status code from each call to an instrument driver function to determine if an error occurred. </p><p>To obtain a text description of the error code, call the [niRFSG_GetError](javascript:LaunchMergedHelp\('RFSG.chm','CVIRFSG.chm','cviniRFSG_GetError.html'\)) function.</p><p>The general meaning of the status code is as follows:</p>|

|**Value**|**Meaning**|
| :- | :- |
|0|Success|
|Positive Values|Warnings|
|Negative Values|Errors|

| :- | :- | :- |

# **niRFSG\_GetAttributeViInt64**
## **C Function Prototype**
ViStatus niRFSG\_GetAttributeViInt64 (ViSession vi, ViConstString Channel\_Name, ViAttr Attribute\_ID, ViInt64\* Attribute\_Value);
## **Purpose**
Queries the value of a ViInt64 attribute.

You can use this low-level function to get the values of inherent IVI attributes, class-defined attributes, and instrument-specific attributes. If the attribute represents an instrument state, this function performs instrument I/O in the following cases:

- State caching is disabled for the entire session or for the particular attribute.
- State caching is enabled, and the currently cached value is invalid.
## **Parameters**

|*Input*|||
| :- | :- | :- |
|Name|Type|Description|
|vi|ViSession|Identifies your instrument session. The ViSession handle is obtained from the [niRFSG_init](javascript:LaunchMergedHelp\('RFSG.chm','CVIRFSG.chm','cviniRFSG_init.html'\)) function or the [niRFSG_InitWithOptions](javascript:LaunchMergedHelp\('RFSG.chm','CVIRFSG.chm','cviniRFSG_InitWithOptions.html'\)) function and identifies a particular instrument session.|
|channelName|ViConstString|<p>Specifies the waveform name and the marker name. </p><p>Example:</p><p>"waveform::waveform0/marker0"</p>|
|attributeID|ViAttr|Pass the ID of an attribute. |
|*Output*|||
|Name|Type|Description|
|Attribute\_Value|ViInt64\*|Returns the current value of the attribute. Pass the address of a ViInt64 variable.|
## **Return Value**

|Name|Type|Description|
| :- | :- | :- |
|status|ViStatus|<p>Returns the status code of this operation. The status code either indicates success or describes an error or warning condition. Examine the status code from each call to an instrument driver function to determine if an error occurred. </p><p>To obtain a text description of the error code, call the [niRFSG_GetError](javascript:LaunchMergedHelp\('RFSG.chm','CVIRFSG.chm','cviniRFSG_GetError.html'\)) function.</p><p>The general meaning of the status code is as follows:</p>|

|**Value**|**Meaning**|
| :- | :- |
|0|Success|
|Positive Values|Warnings|
|Negative Values|Errors|

| :- | :- | :- |

# **niRFSG\_GetAttributeViReal64**
## **C Function Prototype**
ViStatus niRFSG\_GetAttributeViReal64 (ViSession vi, ViConstString channelName, ViAttr attributeID, ViReal64\* attributeValue);
## **Purpose**
Queries the value of a ViReal64 attribute.

Use this low-level function to get the values of inherent IVI attributes, class-defined attributes, and instrument-specific attributes. If the attribute represents an instrument state, this function performs instrument I/O in the following cases:

- State caching is disabled for the entire session or for the particular attribute.
- State caching is enabled, and the currently cached value is invalid. 
## **Parameters**

|*Input*|||
| :- | :- | :- |
|Name|Type|Description|
|vi|ViSession|Identifies your instrument session. The ViSession handle is obtained from the [niRFSG_init](javascript:LaunchMergedHelp\('RFSG.chm','CVIRFSG.chm','cviniRFSG_init.html'\)) function or the [niRFSG_InitWithOptions](javascript:LaunchMergedHelp\('RFSG.chm','CVIRFSG.chm','cviniRFSG_InitWithOptions.html'\)) function and identifies a particular instrument session.|
|channelName|ViConstString|<p>Specifies the waveform name and the marker name. </p><p>Example:</p><p>"waveform::waveform0/marker0"</p>|
|attributeID|ViAttr|Pass the ID of an attribute. |
|*Output*|||
|Name|Type|Description|
|attributeValue|ViReal64\*|Returns the current value of the attribute. Pass the address of a ViReal64 variable.|
## **Return Value**

|Name|Type|Description|
| :- | :- | :- |
|status|ViStatus|<p>Returns the status code of this operation. The status code either indicates success or describes an error or warning condition. Examine the status code from each call to an instrument driver function to determine if an error occurred. </p><p>To obtain a text description of the error code, call the [niRFSG_GetError](javascript:LaunchMergedHelp\('RFSG.chm','CVIRFSG.chm','cviniRFSG_GetError.html'\)) function.</p><p>The general meaning of the status code is as follows:</p>|

|**Value**|**Meaning**|
| :- | :- |
|0|Success|
|Positive Values|Warnings|
|Negative Values|Errors|

| :- | :- | :- |

# **niRFSG\_GetAttributeViString**
## **C Function Prototype**
ViStatus niRFSG\_GetAttributeViString (ViSession vi, ViConstString channelName, ViAttr attributeID, ViInt32 bufferSize, ViChar[] attributeValue);
## **Purpose**
Queries the value of a ViString attribute.

Use this low-level function to get the values of inherent IVI attributes, class-defined attributes, and instrument-specific attributes. If the attribute represents an instrument state, this function performs instrument I/O in the following cases:

- State caching is disabled for the entire session or for the particular attribute.
- State caching is enabled, and the currently cached value is invalid. 

You must provide a ViString (ViChar array) to serve as a buffer for the value. Pass the number of bytes in the buffer as the Buffer Size parameter. If the current value of the attribute, including the terminating NULL byte, is larger than the size you indicate in the buffer size parameter, the function copies buffer size-1 bytes into the buffer, places an ASCII NULL byte at the end of the buffer, and returns the buffer size you must pass to get the entire value. For example, if the value is "123456" and the buffer size is 4, the function places "123" into the buffer and returns 7.

To call this function to get only the required buffer size, pass 0 for the buffer size and VI\_NULL for the attribute value buffer. 
## **Parameters**

|*Input*|||
| :- | :- | :- |
|Name|Type|Description|
|vi|ViSession|Identifies your instrument session. The ViSession handle is obtained from the [niRFSG_init](javascript:LaunchMergedHelp\('RFSG.chm','CVIRFSG.chm','cviniRFSG_init.html'\)) function or the [niRFSG_InitWithOptions](javascript:LaunchMergedHelp\('RFSG.chm','CVIRFSG.chm','cviniRFSG_InitWithOptions.html'\)) function and identifies a particular instrument session.|
|channelName|ViConstString|<p>Specifies the waveform name and the marker name. </p><p>Example:</p><p>"waveform::waveform0/marker0"</p>|
|attributeID|ViAttr|Pass the ID of an attribute. |
|bufferSize|ViInt32|Pass the number of bytes in the ViChar buffer you specify for the **attributeValue** parameter. <br><br>If you pass 0, you can pass VI\_NULL for the **attributeValue** parameter.|
|*Output*|||
|Name|Type|Description|
|attributeValue|ViChar[]|The buffer in which the function returns the current value of the attribute. The buffer must be of type ViChar and have at least as many bytes as indicated in the **bufferSize** parameter.<br><br>If you specify 0 for the **bufferSize** parameter, you can pass VI\_NULL for this parameter.|
## **Return Value**

|Name|Type|Description|
| :- | :- | :- |
|status|ViStatus||

# **niRFSG\_GetAttributeViBoolean**
## **C Function Prototype**
ViStatus niRFSG\_GetAttributeViBoolean (ViSession vi, ViConstString channelName, ViAttr attributeID, ViBoolean\* attributeValue);
## **Purpose**
Queries the value of a ViBoolean attribute.

Use this low-level function to get the values of inherent IVI attributes, class-defined attributes, and instrument-specific attributes. If the attribute represents an instrument state, this function performs instrument I/O in the following cases:

- State caching is disabled for the entire session or for the particular attribute.
- State caching is enabled, and the currently cached value is invalid. 
## **Parameters**

|*Input*|||
| :- | :- | :- |
|Name|Type|Description|
|vi|ViSession|Identifies your instrument session. The ViSession handle is obtained from the [niRFSG_init](javascript:LaunchMergedHelp\('RFSG.chm','CVIRFSG.chm','cviniRFSG_init.html'\)) function or the [niRFSG_InitWithOptions](javascript:LaunchMergedHelp\('RFSG.chm','CVIRFSG.chm','cviniRFSG_InitWithOptions.html'\)) function and identifies a particular instrument session.|
|channelName|ViConstString|<p>Specifies the waveform name and the marker name. </p><p>Example:</p><p>"waveform::waveform0/marker0"</p>|
|attributeID|ViAttr|Pass the ID of an attribute. |
|*Output*|||
|Name|Type|Description|
|attributeValue|ViBoolean\*|Returns the current value of the attribute. Pass the address of a ViBoolean variable.|
## **Return Value**

|Name|Type|Description|
| :- | :- | :- |
|status|ViStatus|<p>Returns the status code of this operation. The status code either indicates success or describes an error or warning condition. Examine the status code from each call to an instrument driver function to determine if an error occurred. </p><p>To obtain a text description of the error code, call the [niRFSG_GetError](javascript:LaunchMergedHelp\('RFSG.chm','CVIRFSG.chm','cviniRFSG_GetError.html'\)) function.</p><p>The general meaning of the status code is as follows:</p>|

|**Value**|**Meaning**|
| :- | :- |
|0|Success|
|Positive Values|Warnings|
|Negative Values|Errors|

| :- | :- | :- |

# **niRFSG\_GetAttributeViSession**
## **C Function Prototype**
ViStatus niRFSG\_GetAttributeViSession (ViSession vi, ViConstString channelName, ViAttr attributeID, ViSession\* attributeValue);
## **Purpose**
Queries the value of a ViSession attribute.

Use this low-level function to get the values of inherent IVI attributes, class-defined attributes, and instrument-specific attributes. If the attribute represents an instrument state, this function performs instrument I/O in the following cases:

- State caching is disabled for the entire session or for the particular attribute.
- State caching is enabled, and the currently cached value is invalid. 
## **Parameters**

|*Input*|||
| :- | :- | :- |
|Name|Type|Description|
|vi|ViSession|Identifies your instrument session. The ViSession handle is obtained from the [niRFSG_init](javascript:LaunchMergedHelp\('RFSG.chm','CVIRFSG.chm','cviniRFSG_init.html'\)) function or the [niRFSG_InitWithOptions](javascript:LaunchMergedHelp\('RFSG.chm','CVIRFSG.chm','cviniRFSG_InitWithOptions.html'\)) function and identifies a particular instrument session.|
|channelName|ViConstString|<p>Specifies the waveform name and the marker name. </p><p>Example:</p><p>"waveform::waveform0/marker0"</p>|
|attributeID|ViAttr|Pass the ID of an attribute. |
|*Output*|||
|Name|Type|Description|
|attributeValue|ViSession\*|Returns the current value of the attribute. Pass the address of a ViSession variable.|
## **Return Value**

|Name|Type|Description|
| :- | :- | :- |
|status|ViStatus|<p>Returns the status code of this operation. The status code either indicates success or describes an error or warning condition. Examine the status code from each call to an instrument driver function to determine if an error occurred. </p><p>To obtain a text description of the error code, call the [niRFSG_GetError](javascript:LaunchMergedHelp\('RFSG.chm','CVIRFSG.chm','cviniRFSG_GetError.html'\)) function.</p><p>The general meaning of the status code is as follows:</p>|

|**Value**|**Meaning**|
| :- | :- |
|0|Success|
|Positive Values|Warnings|
|Negative Values|Errors|

| :- | :- | :- |

# Check Attribute

# **niRFSG\_CheckAttributeViInt32**
## **C Function Prototype**
ViStatus niRFSG\_CheckAttributeViInt32 (ViSession vi, ViConstString channelName, ViAttr attributeID, ViInt32 attributeValue);
## **Purpose**
Checks the validity of a value you specify for a ViInt32 attribute.
## **Parameters**

|*Input*|||
| :- | :- | :- |
|Name|Type|Description|
|vi|ViSession|Identifies your instrument session. The ViSession handle is obtained from the [niRFSG_init](javascript:LaunchMergedHelp\('RFSG.chm','CVIRFSG.chm','cviniRFSG_init.html'\)) function or the [niRFSG_InitWithOptions](javascript:LaunchMergedHelp\('RFSG.chm','CVIRFSG.chm','cviniRFSG_InitWithOptions.html'\)) function and identifies a particular instrument session.|
|channelName|ViConstString|<p>Specifies the waveform name and the marker name. </p><p>Example:</p><p>"waveform::waveform0/marker0"</p>|
|attributeID|ViAttr|Pass the ID of an attribute. |
|attributeValue|ViInt32|Pass the value that you want to verify as a valid value for the attribute.|

|![ ](Aspose.Words.f64c409b-e43e-449e-924e-6094cc6b89d4.001.png)|**Note**  Some of the values might not be valid depending on the current settings of the instrument session.|
| :- | :- |

| :- | :- | :- |
## **Return Value**

|Name|Type|Description|
| :- | :- | :- |
|status|ViStatus|<p>Returns the status code of this operation. The status code either indicates success or describes an error or warning condition. Examine the status code from each call to an instrument driver function to determine if an error occurred. </p><p>To obtain a text description of the error code, call the [niRFSG_GetError](javascript:LaunchMergedHelp\('RFSG.chm','CVIRFSG.chm','cviniRFSG_GetError.html'\)) function.</p><p>The general meaning of the status code is as follows:</p>|

|**Value**|**Meaning**|
| :- | :- |
|0|Success|
|Positive Values|Warnings|
|Negative Values|Errors|

| :- | :- | :- |

# **niRFSG\_CheckAttributeViInt64**
## **C Function Prototype**
ViStatus niRFSG\_CheckAttributeViInt64 (ViSession vi, ViConstString Channel\_Name, ViAttr Attribute\_ID, ViInt64 Attribute\_Value);
## **Purpose**
Checks the validity of a value you specify for a ViInt64 attribute.
## **Parameters**

|*Input*|||
| :- | :- | :- |
|Name|Type|Description|
|vi|ViSession|Identifies your instrument session. The ViSession handle is obtained from the [niRFSG_init](javascript:LaunchMergedHelp\('RFSG.chm','CVIRFSG.chm','cviniRFSG_init.html'\)) function or the [niRFSG_InitWithOptions](javascript:LaunchMergedHelp\('RFSG.chm','CVIRFSG.chm','cviniRFSG_InitWithOptions.html'\)) function and identifies a particular instrument session.|
|channelName|ViConstString|<p>Specifies the waveform name and the marker name. </p><p>Example:</p><p>"waveform::waveform0/marker0"</p>|
|attributeID|ViAttr|Pass the ID of an attribute. |
|Attribute\_Value|ViInt64|Pass the value that you want to verify as a valid value for the attribute.|

|![ ](Aspose.Words.f64c409b-e43e-449e-924e-6094cc6b89d4.001.png)|**Note**  Some of the values might not be valid depending on the current settings of the instrument session.|
| :- | :- |

| :- | :- | :- |
## **Return Value**

|Name|Type|Description|
| :- | :- | :- |
|status|ViStatus|<p>Returns the status code of this operation. The status code either indicates success or describes an error or warning condition. Examine the status code from each call to an instrument driver function to determine if an error occurred. </p><p>To obtain a text description of the error code, call the [niRFSG_GetError](javascript:LaunchMergedHelp\('RFSG.chm','CVIRFSG.chm','cviniRFSG_GetError.html'\)) function.</p><p>The general meaning of the status code is as follows:</p>|

|**Value**|**Meaning**|
| :- | :- |
|0|Success|
|Positive Values|Warnings|
|Negative Values|Errors|

| :- | :- | :- |

# **niRFSG\_CheckAttributeViReal64**
## **C Function Prototype**
ViStatus niRFSG\_CheckAttributeViReal64 (ViSession vi, ViConstString channelName, ViAttr attributeID, ViReal64 attributeValue);
## **Purpose**
Checks the validity of a value you specify for a ViReal64 attribute.
## **Parameters**

|*Input*|||
| :- | :- | :- |
|Name|Type|Description|
|vi|ViSession|Identifies your instrument session. The ViSession handle is obtained from the [niRFSG_init](javascript:LaunchMergedHelp\('RFSG.chm','CVIRFSG.chm','cviniRFSG_init.html'\)) function or the [niRFSG_InitWithOptions](javascript:LaunchMergedHelp\('RFSG.chm','CVIRFSG.chm','cviniRFSG_InitWithOptions.html'\)) function and identifies a particular instrument session.|
|channelName|ViConstString|<p>Specifies the waveform name and the marker name. </p><p>Example:</p><p>"waveform::waveform0/marker0"</p>|
|attributeID|ViAttr|Pass the ID of an attribute. |
|attributeValue|ViReal64|Pass the value that you want to verify as a valid value for the attribute.|

|![ ](Aspose.Words.f64c409b-e43e-449e-924e-6094cc6b89d4.001.png)|**Note**  Some of the values might not be valid depending on the current settings of the instrument session.|
| :- | :- |

| :- | :- | :- |
## **Return Value**

|Name|Type|Description|
| :- | :- | :- |
|status|ViStatus|<p>Returns the status code of this operation. The status code either indicates success or describes an error or warning condition. Examine the status code from each call to an instrument driver function to determine if an error occurred. </p><p>To obtain a text description of the error code, call the [niRFSG_GetError](javascript:LaunchMergedHelp\('RFSG.chm','CVIRFSG.chm','cviniRFSG_GetError.html'\)) function.</p><p>The general meaning of the status code is as follows:</p>|

|**Value**|**Meaning**|
| :- | :- |
|0|Success|
|Positive Values|Warnings|
|Negative Values|Errors|

| :- | :- | :- |

# **niRFSG\_CheckAttributeViString**
## **C Function Prototype**
ViStatus niRFSG\_CheckAttributeViString (ViSession vi, ViConstString channelName, ViAttr attributeID, ViConstString attributeValue);
## **Purpose**
Checks the validity of a value you specify for a ViString attribute.
## **Parameters**

|*Input*|||
| :- | :- | :- |
|Name|Type|Description|
|vi|ViSession|Identifies your instrument session. The ViSession handle is obtained from the [niRFSG_init](javascript:LaunchMergedHelp\('RFSG.chm','CVIRFSG.chm','cviniRFSG_init.html'\)) function or the [niRFSG_InitWithOptions](javascript:LaunchMergedHelp\('RFSG.chm','CVIRFSG.chm','cviniRFSG_InitWithOptions.html'\)) function and identifies a particular instrument session.|
|channelName|ViConstString|<p>Specifies the waveform name and the marker name. </p><p>Example:</p><p>"waveform::waveform0/marker0"</p>|
|attributeID|ViAttr|Pass the ID of an attribute. |
|attributeValue|ViConstString|Pass the value that you want to verify as a valid value for the attribute. The value must be a NULL-terminated string.|

|![ ](Aspose.Words.f64c409b-e43e-449e-924e-6094cc6b89d4.001.png)|**Note**  Some of the values might not be valid depending on the current settings of the instrument session.|
| :- | :- |

| :- | :- | :- |
## **Return Value**

|Name|Type|Description|
| :- | :- | :- |
|status|ViStatus|<p>Returns the status code of this operation. The status code either indicates success or describes an error or warning condition. Examine the status code from each call to an instrument driver function to determine if an error occurred. </p><p>To obtain a text description of the error code, call the [niRFSG_GetError](javascript:LaunchMergedHelp\('RFSG.chm','CVIRFSG.chm','cviniRFSG_GetError.html'\)) function.</p><p>The general meaning of the status code is as follows:</p>|

|**Value**|**Meaning**|
| :- | :- |
|0|Success|
|Positive Values|Warnings|
|Negative Values|Errors|

| :- | :- | :- |

# **niRFSG\_CheckAttributeViBoolean**
## **C Function Prototype**
ViStatus niRFSG\_CheckAttributeViBoolean (ViSession vi, ViConstString channelName, ViAttr attributeID, ViBoolean attributeValue);
## **Purpose**
Checks the validity of a value you specify for a ViBoolean attribute.
## **Parameters**

|*Input*|||
| :- | :- | :- |
|Name|Type|Description|
|vi|ViSession|Identifies your instrument session. The ViSession handle is obtained from the [niRFSG_init](javascript:LaunchMergedHelp\('RFSG.chm','CVIRFSG.chm','cviniRFSG_init.html'\)) function or the [niRFSG_InitWithOptions](javascript:LaunchMergedHelp\('RFSG.chm','CVIRFSG.chm','cviniRFSG_InitWithOptions.html'\)) function and identifies a particular instrument session.|
|channelName|ViConstString|<p>Specifies the waveform name and the marker name. </p><p>Example:</p><p>"waveform::waveform0/marker0"</p>|
|attributeID|ViAttr|Pass the ID of an attribute. |
|attributeValue|ViBoolean|Pass the value that you want to verify as a valid value for the attribute.|

|![ ](Aspose.Words.f64c409b-e43e-449e-924e-6094cc6b89d4.001.png)|**Note**  Some of the values might not be valid depending on the current settings of the instrument session.|
| :- | :- |

| :- | :- | :- |
## **Return Value**

|Name|Type|Description|
| :- | :- | :- |
|status|ViStatus|<p>Returns the status code of this operation. The status code either indicates success or describes an error or warning condition. Examine the status code from each call to an instrument driver function to determine if an error occurred. </p><p>To obtain a text description of the error code, call the [niRFSG_GetError](javascript:LaunchMergedHelp\('RFSG.chm','CVIRFSG.chm','cviniRFSG_GetError.html'\)) function.</p><p>The general meaning of the status code is as follows:</p>|

|**Value**|**Meaning**|
| :- | :- |
|0|Success|
|Positive Values|Warnings|
|Negative Values|Errors|

| :- | :- | :- |

# **niRFSG\_CheckAttributeViSession**
## **C Function Prototype**
ViStatus niRFSG\_CheckAttributeViSession (ViSession vi, ViConstString channelName, ViAttr attributeID, ViSession attributeValue);
## **Purpose**
Checks the validity of a value you specify for a ViSession attribute.
## **Parameters**

|*Input*|||
| :- | :- | :- |
|Name|Type|Description|
|vi|ViSession|Identifies your instrument session. The ViSession handle is obtained from the [niRFSG_init](javascript:LaunchMergedHelp\('RFSG.chm','CVIRFSG.chm','cviniRFSG_init.html'\)) function or the [niRFSG_InitWithOptions](javascript:LaunchMergedHelp\('RFSG.chm','CVIRFSG.chm','cviniRFSG_InitWithOptions.html'\)) function and identifies a particular instrument session.|
|channelName|ViConstString|<p>Specifies the waveform name and the marker name. </p><p>Example:</p><p>"waveform::waveform0/marker0"</p>|
|attributeID|ViAttr|Pass the ID of an attribute. |
|attributeValue|ViSession|Pass the value that you want to verify as a valid value for the attribute.|

|![ ](Aspose.Words.f64c409b-e43e-449e-924e-6094cc6b89d4.001.png)|**Note**  Some of the values might not be valid depending on the current settings of the instrument session.|
| :- | :- |

| :- | :- | :- |
## **Return Value**

|Name|Type|Description|
| :- | :- | :- |
|status|ViStatus|<p>Returns the status code of this operation. The status code either indicates success or describes an error or warning condition. Examine the status code from each call to an instrument driver function to determine if an error occurred. </p><p>To obtain a text description of the error code, call the [niRFSG_GetError](javascript:LaunchMergedHelp\('RFSG.chm','CVIRFSG.chm','cviniRFSG_GetError.html'\)) function.</p><p>The general meaning of the status code is as follows:</p>|

|**Value**|**Meaning**|
| :- | :- |
|0|Success|
|Positive Values|Warnings|
|Negative Values|Errors|

| :- | :- | :- |

# **niRFSG\_ResetAttribute**
## **C Function Prototype**
ViStatus niRFSG\_ResetAttribute (ViSession vi, ViConstString channelName, ViAttr attributeId);
## **Purpose**
Resets the attribute to its default value.

**Supported Devices**: PXI-5610, PXIe-5611, PXIe-5644/5645/5646, PXI/PXIe-5650/5651/5652, PXIe-5653/5654/5654 with PXIe-5696, PXI-5670/5671, PXIe-5672/5673/5673E, PXIe-5820/5830/5831/5832/5840/5841
## **Parameters**

|*Input*|||
| :- | :- | :- |
|Name|Type|Description|
|vi|ViSession|Identifies your instrument session. The ViSession handle is obtained from the [niRFSG_init](javascript:LaunchMergedHelp\('RFSG.chm','CVIRFSG.chm','cviniRFSG_init.html'\)) function or the [niRFSG_InitWithOptions](javascript:LaunchMergedHelp\('RFSG.chm','CVIRFSG.chm','cviniRFSG_InitWithOptions.html'\)) function and identifies a particular instrument session.|
|channelName|ViConstString|<p>Specifies the waveform name and the marker name. </p><p>Example:</p><p>"waveform::waveform0/marker0"</p>|
|attributeID|ViAttr|Pass the ID of an attribute. |
## **Return Value**

|Name|Type|Description|
| :- | :- | :- |
|status|ViStatus|<p>Returns the status code of this operation. The status code either indicates success or describes an error or warning condition. Examine the status code from each call to an instrument driver function to determine if an error occurred. </p><p>To obtain a text description of the error code, call the [niRFSG_GetError](javascript:LaunchMergedHelp\('RFSG.chm','CVIRFSG.chm','cviniRFSG_GetError.html'\)) function.</p><p>The general meaning of the status code is as follows:</p>|

|**Value**|**Meaning**|
| :- | :- |
|0|Success|
|Positive Values|Warnings|
|Negative Values|Errors|

| :- | :- | :- |


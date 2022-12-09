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

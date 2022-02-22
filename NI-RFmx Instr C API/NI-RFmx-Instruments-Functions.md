# Functions
  - [**RFmxInstr\_Initialize**](#RFmxInstr_Initialize)
  - [**Configuration**](#Configuration)
    - [**RFmxInstr\_CfgFrequencyReference**](#RFmxInstr_CfgFrequencyReference)
    - [**RFmxInstr\_CfgRFAttenuation**](#RFmxInstr_CfgRFAttenuation)
    - [**RFmxInstr\_CfgMechanicalAttenuation**](#RFmxInstr_CfgMechanicalAttenuation)
    - [**RFmxInstr\_ExportSignal**](#RFmxInstr_ExportSignal)
    - [**RFmxInstr\_SendSoftwareEdgeStartTrigger**](#RFmxInstr_SendSoftwareEdgeStartTrigger)
    - [**RFmxInstr\_SendSoftwareEdgeAdvanceTrigger**](#RFmxInstr_SendSoftwareEdgeAdvanceTrigger)
    - [**External Attenuation Table**](#External-Attenuation-Table)
      - [**RFmxInstr\_CfgExternalAttenuationTable**](#RFmxInstr_CfgExternalAttenuationTable)
      - [**RFmxInstr\_CfgSParameterExternalAttenuationType**](#RFmxInstr_CfgSParameterExternalAttenuationType)
      - [**RFmxInstr\_CfgSParameterExternalAttenuationTable**](#RFmxInstr_CfgSParameterExternalAttenuationTable)
      - [**RFmxInstr_CfgExternalAttenuationInterpolation**](#RFmxInstr_CfgExternalAttenuationInterpolation)
        - [**RFmxInstr\_CfgExternalAttenuationInterpolationNearest**](#RFmxInstr_CfgExternalAttenuationInterpolationNearest)
        - [**RFmxInstr\_CfgExternalAttenuationInterpolationLinear**](#RFmxInstr_CfgExternalAttenuationInterpolationLinear)
        - [**RFmxInstr\_CfgExternalAttenuationInterpolationSpline**](#RFmxInstr_CfgExternalAttenuationInterpolationSpline)
      - [**RFmxInstr\_LoadSParameterExternalAttenuationTableFromS2PFile**](#RFmxInstr_LoadSParameterExternalAttenuationTableFromS2PFile)
      - [**RFmxInstr\_GetExternalAttenuationTableActualValue**](#RFmxInstr_GetExternalAttenuationTableActualValue)
      - [**RFmxInstr\_GetSParameterExternalAttenuationType**](#RFmxInstr_GetSParameterExternalAttenuationType)
      - [**RFmxInstr\_SelectActiveExternalAttenuationTable**](#RFmxInstr_SelectActiveExternalAttenuationTable)
      - [**RFmxInstr\_DeleteExternalAttenuationTable**](#RFmxInstr_DeleteExternalAttenuationTable)
      - [**RFmxInstr\_DeleteAllExternalAttenuationTables**](#RFmxInstr_DeleteAllExternalAttenuationTables)
      - [**RFmxInstr\_EnableCalibrationPlane**](#RFmxInstr_EnableCalibrationPlane)
      - [**RFmxInstr\_DisableCalibrationPlane**](#RFmxInstr_DisableCalibrationPlane)
  - [**Set and Get Attributes**](#Set-and-Get-Attributes)
    - [**Set Attributes**](#Set-Attributes)
      - [**RFmxInstr\_SetAttributeString**](#RFmxInstr_SetAttributeString)
      - [**RFmxInstr\_SetAttributeI8**](#RFmxInstr_SetAttributeI8)
      - [**RFmxInstr\_SetAttributeU8**](#RFmxInstr_SetAttributeU8)
      - [**RFmxInstr\_SetAttributeI16**](#RFmxInstr_SetAttributeI16)
      - [**RFmxInstr\_SetAttributeU16**](#RFmxInstr_SetAttributeU16)
      - [**RFmxInstr\_SetAttributeI32**](#RFmxInstr_SetAttributeI32)
      - [**RFmxInstr\_SetAttributeU32**](#RFmxInstr_SetAttributeU32)
      - [**RFmxInstr\_SetAttributeI64**](#RFmxInstr_SetAttributeI64)
      - [**RFmxInstr\_SetAttributeF64**](#RFmxInstr_SetAttributeF64)
      - [**RFmxInstr\_SetAttributeF32**](#RFmxInstr_SetAttributeF32)
      - [**RFmxInstr\_SetAttributeI8Array**](#RFmxInstr_SetAttributeI8Array)
      - [**RFmxInstr\_SetAttributeI32Array**](#RFmxInstr_SetAttributeI32Array)
      - [**RFmxInstr\_SetAttributeI64Array**](#RFmxInstr_SetAttributeI64Array)
      - [**RFmxInstr\_SetAttributeU8Array**](#RFmxInstr_SetAttributeU8Array)
      - [**RFmxInstr\_SetAttributeU32Array**](#RFmxInstr_SetAttributeU32Array)
      - [**RFmxInstr\_SetAttributeF32Array**](#RFmxInstr_SetAttributeF32Array)
      - [**RFmxInstr\_SetAttributeF64Array**](#RFmxInstr_SetAttributeF64Array)
      - [**RFmxInstr\_SetAttributeNIComplexSingleArray**](#RFmxInstr_SetAttributeNIComplexSingleArray)
      - [**RFmxInstr\_SetAttributeNIComplexDoubleArray**](#RFmxInstr_SetAttributeNIComplexDoubleArray)
    - [**Get Attributes**](#Get-Attributes)
      - [**RFmxInstr\_GetAttributeString**](#RFmxInstr_GetAttributeString)
      - [**RFmxInstr\_GetAttributeI8**](#RFmxInstr_GetAttributeI8)
      - [**RFmxInstr\_GetAttributeU8**](#RFmxInstr_GetAttributeU8)
      - [**RFmxInstr\_GetAttributeI16**](#RFmxInstr_GetAttributeI16)
      - [**RFmxInstr\_GetAttributeU16**](#RFmxInstr_GetAttributeU16)
      - [**RFmxInstr\_GetAttributeI32**](#RFmxInstr_GetAttributeI32)
      - [**RFmxInstr\_GetAttributeU32**](#RFmxInstr_GetAttributeU32)
      - [**RFmxInstr\_GetAttributeI64**](#RFmxInstr_GetAttributeI64)
      - [**RFmxInstr\_GetAttributeF64**](#RFmxInstr_GetAttributeF64)
      - [**RFmxInstr\_GetAttributeF32**](#RFmxInstr_GetAttributeF32)
      - [**RFmxInstr\_GetAttributeI8Array**](#RFmxInstr_GetAttributeI8Array)
      - [**RFmxInstr\_GetAttributeI32Array**](#RFmxInstr_GetAttributeI32Array)
      - [**RFmxInstr\_GetAttributeI64Array**](#RFmxInstr_GetAttributeI64Array)
      - [**RFmxInstr\_GetAttributeU8Array**](#RFmxInstr_GetAttributeU8Array)
      - [**RFmxInstr\_GetAttributeU32Array**](#RFmxInstr_GetAttributeU32Array)
      - [**RFmxInstr\_GetAttributeF32Array**](#RFmxInstr_GetAttributeF32Array)
      - [**RFmxInstr\_GetAttributeF64Array**](#RFmxInstr_GetAttributeF64Array)
      - [**RFmxInstr\_GetAttributeNIComplexSingleArray**](#RFmxInstr_GetAttributeNIComplexSingleArray)
      - [**RFmxInstr\_GetAttributeNIComplexDoubleArray**](#RFmxInstr_GetAttributeNIComplexDoubleArray)
  - [**RFmxInstr\_Close**](#RFmxInstr_Close)
  - [**Utility**](#Utility)
    - [**RFmxInstr\_WaitForAcquisitionComplete**](#RFmxInstr_WaitForAcquisitionComplete)
    - [**RFmxInstr\_CheckAcquisitionStatus**](#RFmxInstr_CheckAcquisitionStatus)
    - [**RFmxInstr\_ResetToDefault**](#RFmxInstr_ResetToDefault)
    - [**RFmxInstr\_ResetDriver**](#RFmxInstr_ResetDriver)
    - [**RFmxInstr\_GetNIRFSASession**](#RFmxInstr_GetNIRFSASession)
    - [**RFmxInstr\_InitializeFromNIRFSASession**](#RFmxInstr_InitializeFromNIRFSASession)
    - [**RFmxInstr\_CheckIfSignalConfigurationExists**](#RFmxInstr_CheckIfSignalConfigurationExists)
    - [**RFmxInstr\_CheckIfListExists**](#RFmxInstr_CheckIfListExists)
    - [**RFmxInstr\_SaveAllConfigurations**](#RFmxInstr_SaveAllConfigurations)
    - [**RFmxInstr\_LoadAllConfigurations**](#RFmxInstr_LoadAllConfigurations)
    - [**RFmxInstr\_ResetEntireSession**](#RFmxInstr_ResetEntireSession)
    - [**RFmxInstr\_ResetAttribute**](#RFmxInstr_ResetAttribute)
    - [**RFmxInstr\_GetSignalConfigurationNames**](#RFmxInstr_GetSignalConfigurationNames)
    - [**RFmxInstr\_GetListNames**](#RFmxInstr_GetListNames)
    - [**RFmxInstr\_GetAvailablePorts**](#RFmxInstr_GetAvailablePorts)
    - [**MIMO**](#MIMO)
      - [**RFmxInstr\_GetNIRFSASessionArray**](#RFmxInstr_GetNIRFSASessionArray)
      - [**RFmxInstr\_InitializeFromNIRFSASessionArray**](#RFmxInstr_InitializeFromNIRFSASessionArray)
  - [**Build String**](#Build-String)
    - [**RFmxInstr\_BuildPortString2**](#RFmxInstr_BuildPortString2)
    - [**RFmxInstr\_BuildCalibrationPlaneString**](#RFmxInstr_BuildCalibrationPlaneString)
    - [**RFmxInstr\_BuildLOString**](#RFmxInstr_BuildLOString)
    - [**RFmxInstr\_BuildModuleString**](#RFmxInstr_BuildModuleString)
    - [**RFmxInstr\_BuildInstrumentString**](#RFmxInstr_BuildInstrumentString)
  - [**RFmxInstr\_GetError**](#RFmxInstr_GetError)
  - [**RFmxInstr\_GetErrorString**](#RFmxInstr_GetErrorString)
  - [**Calibration**](#Calibration)
    - [**RFmxInstr\_SelfCalibrate**](#RFmxInstr_SelfCalibrate)
    - [**RFmxInstr\_SelfCalibrateRange**](#RFmxInstr_SelfCalibrateRange)
    - [**RFmxInstr\_IsSelfCalibrateValid**](#RFmxInstr_IsSelfCalibrateValid)
    - [**Calibration Utility**](#Calibration-Utility)
      - [**RFmxInstr\_GetSelfCalibrateLastDateAndTime**](#RFmxInstr_GetSelfCalibrateLastDateAndTime)
      - [**RFmxInstr\_GetSelfCalibrateLastTemperature**](#RFmxInstr_GetSelfCalibrateLastTemperature)
# **RFmxInstr\_Initialize**
int32 \_\_stdcall RFmxInstr\_Initialize (char resourceName[], char optionString[], niRFmxInstrHandle \*handleOut, int32 \*isNewSession); 
## **Purpose**
Creates an RFmx session to the signal analyze you specify through the **resourceName** parameter, and returns a **handleOut** that identifies this device in all subsequent RFmx functions.

Enabling the SFP (Soft Front Panel) debug has a performance impact. For best performance, NI recommends disabling SFP debug.

On a 64-bit Windows, SFP debug can be enabled/disabled from either the RFmx Soft Front Panel, the RFSA Soft Front Panel, or the RFmx Debug Configuration Utility.

On a 32-bit Windows, SFP debug can be enabled/disabled from the RFSA Soft Front Panel or the RFmx Debug Configuration Utility.
## **Parameters**

|*Input*|||
| :- | :- | :- |
|Name|Type|Description|
|resourceName|char[]|Specifies the resource name of the device to initialize. Use comma seperated resource names for initializing MIMO session.<br><br>The following table shows examples of how to specify the resource name.|

|**Example #**|**Device Type**|**Syntax**|
| :-: | :-: | :-: |
|1|myRFmxDevice|RFmx device, device name is "myRFmxDevice"|
|2|myLogicalName|IVI logical name or virtual instrument, name is "myLogicalName"|
|3|[myRFmxDevice0, myRFmxDevice1.,]|RFmx device, device name is "myRFmxDevice0"|

|||<br><br>For NI-DAQmx devices, the syntax is the device name specified in MAX, as shown in Example 1. Typical default names for NI-DAQmx devices in MAX are Dev1 or PXI1Slot2. You can rename an NI-DAQmx device by right-clicking the name in MAX, selecting **Rename** from the pull-down menu, and entering a new name. You can also pass the name of an IVI logical name configured with the IVI Configuration utility. For additional information about IVI, refer to the IVI section of the *Measurement & Automation Explorer Help*. |
| :- | :- | :- |
|optionString|char[]|<p>Sets the initial value of certain attributes for the session.<br><br>The following attributes are used in this parameter:</p><p>- RFmxSetup</p><p>- Simulate</p><p>- AnalysisOnly</p><p><br><br>For more information about attributes used in this parameter, refer to the *NI RF Vector Signal Analyzers Help*.<br><br>The format of this string is "*AttributeName=Value*", where *AttributeName* is the name of the attribute and *Value* is the value to which the attribute is set. For example, you can simulate an PXIe-5663E using either of the following strings:<br><br>"Simulate=1, RFmxSetup=Model:5663E"<br><br>"Simulate=1, RFmxSetup=Model:5601; Digitizer:5622; LO:5652; LOBoardType:PXIe"<br><br>To set multiple attributes, separate their assignments with a comma.</p><p>To use FPGA extensions, specify the custom LabVIEW FPGA bitfile to use with the bitfile specifier within the RFmxSetup string. For example, "RFmxSetup=bitfile:yourbitfile.lvbitx" specifies that RFmx uses yourbitfile.lvbitx as the LabVIEW FPGA bitfile for the session.</p><p>To use AnalysisOnly mode, specify the string as "AnalysisOnly=1" or "AnalysisOnly=1;MaxNumWfms:n", where "n" represents the maximum number of waveforms that can be used for the MIMO measurement. In this mode, user is responsible for waveform acquisition and RFmx driver will perform analysis on user specified IQ waveform(s) or Spectrum(s). Use personality specific Analyze functions to perform measurements. </p>|

|![](Aspose.Words.3bb933b4-d408-4fa7-9d04-7e8397b23db3.001.png)|**Note** To simulate a device using the PXIe-5622 (25 MHz) digitizer, set the *Digitizer* field to 5622\_25MHz\_DDC and the *Simulate* field to 1. You can set the *Digitizer* field to 5622\_25MHz\_DDC only when using the PXIe-5665. |
| :- | :- |

||||
| :- | :- | :- |
|isNewSession|int32\*|Returns RFMXInstr\_VAL\_TRUE if the function created a new session, or RFMXInstr\_VAL\_FALSE if the function returned a reference to an existing session.|
|*Output*|||
|Name|Type|Description|
|handleOut|niRFmxInstrHandle\*|Identifies your instrument session.|
## **Return Value**

|Name|Type|Description|
| :- | :- | :- |
|status|int32|Returns the status code of this operation. The status code either indicates success or describes an error or warning condition. Examine the status code from each call to an RFmx function to determine if an error has occurred.<br><br>To obtain a text description of the status code and additional information about the error condition, call the [RFmxInstr_GetError](javascript:LaunchMergedHelp\('rfmxinstr.chm', 'rfmxinstrcvi.chm', 'cviRFmxInstr_GetError.html'\)) function.<br><br>The general meaning of the status code is as follows:|

|**Value**|**Meaning**|
| :-: | :-: |
|0|Success|
|Positive Values|Warnings|
|Negative Values|Errors|

||||
| :- | :- | :- |
||||

# Configuration

# **RFmxInstr\_CfgFrequencyReference**
int32 \_\_stdcall RFmxInstr\_CfgFrequencyReference (niRFmxInstrHandle instrumentHandle, char channelName[], char frequencyReferenceSource[], float64 frequencyReferenceFrequency); 
## **Purpose**
Configures the Reference Clock and the frequency reference source. 
## **Parameters**

|*Input*|||
| :- | :- | :- |
|Name|Type|Description|
|instrumentHandle|niRFmxInstrHandle|Identifies the instrument session. This parameter is obtained from the RFmxInstr_Initialize function or the RFmxInstr_InitializeFromNIRFSASessionArray function. |
|channelName|char[]|Specifies the channel to which the settings must be applied. Specify an empty string as the value of this parameter. |
|frequencyReferenceSource|char[]|Specifies the frequency reference source. |

|RFMXINSTR\_VAL\_ONBOARD\_CLOCK\_STR (OnboardClock)|<p>PXIe-5663/5663E: RFmx locks the PXIe-5663/5663E to the PXIe-5652 LO source onboard clock. Connect the REF OUT2 connector (if it exists) on the PXIe-5652 to the PXIe-5622 CLK IN terminal. On versions of the PXIe-5663/5663E that lack a REF OUT2 connector on the PXIe-5652, connect the REF IN/OUT connector on the PXIe-5652 to the PXIe-5622 CLK IN terminal. </p><p>PXIe-5665: RFmx locks the PXIe-5665 to the PXIe-5653 LO source onboard clock. Connect the 100 MHz REF OUT terminal on the PXIe-5653 to the PXIe-5622CLK IN terminal. </p><p>PXIe-5668: Lock the PXIe-5668 to the PXIe-5653 LO SOURCE onboard clock. Connect the LO2 OUT connector on the PXIe-5606 to the CLK IN connector on the PXIe-5624.</p><p>PXIe-5644/5645/5646, PXIe-5820/5840/5841: RFmx locks the device to its onboard clock.</p><p>PXIe-5830/5831/5832: For the PXIe-5830, connect the PXIe-5820 REF IN connector to the PXIe-3621 REF OUT connector. For the PXIe-5831, connect the PXIe-5820 REF IN connector to the PXIe-3622 REF OUT connector.</p><p>For PXIe-5832, connect the PXIe-5820 REF IN connector to the PXIe-3623 REF OUT connector. </p><p>PXIe-5831 with PXIe-5653: Connect the PXIe-5820 REF IN connector to the PXIe-3622 REF OUT connector. Connect the PXIe-5653 REF OUT (10 MHz) connector to the PXIe-3622 REF IN connector.</p><p>PXIe-5832 with PXIe-5653: Connect the PXIe-5820 REF IN connector to the PXIe-3623 REF OUT connector. Connect the PXIe-5653 REF OUT (10 MHz) connector to the PXIe-3623 REF IN connector.</p><p>PXIe-5840 with PXIe-5653: Lock onto the PXIe-5653 onboard clock. Connect the REF OUT (10 MHz) connector on the PXIe-5653 to the PXIe-5840 REF IN connector. Configure open NI-RFSG sessions to the device to use RFMXINSTR\_VAL\_REF\_IN\_STR for PXIe-5840 or RFMXINSTR\_VAL\_REF2\_IN\_STR for the PXIe-5840 with the PXIe-5653.</p>|
| :- | :- |
|RFMXINSTR\_VAL\_REF\_IN\_STR (RefIn)|<p>PXIe-5663/5663E: Connect the external signal to the PXIe-5652 REF IN/OUT connector. Connect the REF OUT2 connector (if it exists) on the PXIe-5652 to the PXIe-5622 CLK IN terminal. </p><p>PXIe-5665: Connect the external signal to the PXIe-5653 REF IN connector. Connect the 100 MHz REF OUT terminal on the PXIe-5653 to the PXIe-5622 CLK IN connector. If your external clock signal frequency is set to a frequency other than 10 MHz, set the **frequencyReferenceFrequency** parameter according to the frequency of your external clock signal. </p><p>PXIe-5668: Connect the external signal to the PXIe-5653 REF IN connector. Connect the LO2 OUT on the PXIe-5606 to the CLK IN connector on the PXIe-5622. If your external clock signal frequency is set to a frequency other than 10 MHz, set the **frequencyReferenceFrequency** parameter according to the frequency of your external clock signal.</p><p>PXIe-5644/5645/5646, PXIe-5820/5840/5841: RFmx locks the device to the signal at the external REF IN connector.</p><p>PXIe-5830/5831/5832: For PXIe-5830, connect the PXIe-5820 REF IN connector to the PXIe-3621 REF OUT connector. For the PXIe-5831, connect the PXIe-5820 REF IN connector to the PXIe-3622 REF OUT connector. For the PXIe-5832, connect the PXIe-5820 REF IN connector to the PXIe-3623 REF OUT connector. For PXIe-5830, lock the external signal to the PXIe-3621 REF IN connector. For the PXIe-5831, lock the external signal to the PXIe-3622 REF IN connector. For the PXIe-5832, lock the external signal to the PXIe-3623 REF IN connector.</p><p>PXIe-5831 with PXIe-5653: Connect the PXIe-5820 REF IN connector to the PXIe-3622 REF OUT connector. Connect the PXIe-5653 REF OUT (10 MHz) connector to the PXIe-3622 REF IN connector. Lock the external signal to the PXIe-5653 REF IN connector.</p><p>PXIe-5832 with PXIe-5653: Connect the PXIe-5820 REF IN connector to the PXIe-3623 REF OUT connector. Connect the PXIe-5653 REF OUT (10 MHz) connector to the PXIe-3623 REF IN connector. Lock the external signal to the PXIe-5653 REF IN connector.</p><p>PXIe-5840 with PXIe-5653: Lock onto the PXIe-5653 onboard clock. Connect the REF OUT (10 MHz) connector on the PXIe-5653 to the PXIe-5840 REF IN connector. Configure open NI-RFSG sessions to the device to use RFMXINSTR\_VAL\_REF\_IN\_STR for PXIe-5840 or RefIn2 for the PXIe-5840 with the PXIe-5653.</p><p>PXIe-5831 with PXIe-5653: Lock the external signal to the PXIe-5653 REF IN connector.</p><p>PXIe-5832 with PXIe-5653: Lock the external signal to the PXIe-5653 REF IN connector.</p><p>PXIe-5840 with PXIe-5653: Lock to the signal at the REF IN connector on the associated PXIe-5653. Connect the REF OUT (10 MHz) connector on the PXIe-5653 to the PXIe-5840 REF IN connector.</p>|
|RFMXINSTR\_VAL\_PXI\_CLK\_STR(PXI\_Clk)|<p>PXIe-5668: Lock the PXIe-5653 to the PXI backplane clock. Connect the PXIe-5606 LO2 OUT to the LO2 IN connector on the PXIe-5624.</p><p>PXIe-5644/5645/5646, PXIe-5663/5663E/5665, and PXIe-5820/5830/5831/5831 with PXIe-5653/5832/5832 with PXIe-5653/5840/5841/5840 with PXIe-5653:: RFmx locks these devices to the PXI backplane clock.</p>|
|RFMXINSTR\_VAL\_CLK\_IN\_STR (ClkIn)|<p>PXIe-5663/5663E: RFmx locks the PXIe-5663/5663E to an external 10 MHz signal. Connect the external signal to the PXIe-5622 CLK IN connector, and connect the PXIe-5622 CLK OUT connector to the REF IN/OUT connector on the PXIe-5652. </p><p>PXIe-5665: RFmx locks the PXIe-5665 to an external 100 MHz signal. Connect the external signal to the PXIe-5622 CLK IN connector, and connect the PXIe-5622 CLK OUT connector to the REF IN connector on the PXIe-5653. Set the **frequencyReferenceFrequency** parameter to 100 MHz. </p><p>PXIe-5668: Lock the PXIe-5668 to an external 100 MHz signal. Connect the external signal to the CLK IN connector on the PXIe-5624, and connect the PXIe-5624 CLK OUT connector to the REF IN connector on the PXIe-5653. Set the **frequencyReferenceFrequency** parameter to 100 MHz. </p><p>PXIe-5644/5645/5646, PXIe-5820/5830/5831/5831 with PXIe-5653/5832/5832 with PXIe-5653/5840/5841/5840 with PXIe-5653: This configuration does not apply.</p>|
|RFMXINSTR\_VAL\_REF2\_IN\_STR (RefIn2)|<p>PXIe-5840 with PXIe-5653: RFmx locks the reference clock to the clock sourced at the PXIe-5840 REF IN terminal that is previously configured by an NI-RFSG session. Connect the PXIe-5840 REF OUT connector to the PXIe-5653 REF IN connector. </p><p>Configure open NI-RFSG sessions to the device to use RFMXINSTR\_VAL\_REF\_IN\_STR for the PXIe-5840 or RFMXINSTR\_VAL\_ONBOARD\_CLOCK\_STR for the PXIe-5840 with PXIe-5653.</p><p>This configuration does not apply for PXIe-5663/5663E/5665/5668, PXIe-5644/5645/5646, and PXIe-5820/5830/5831/5831 with PXIe-5653/5832/5832 with PXIe-5653/5840/5841.</p><p>PXIe-5663/5663E/5665/5668, PXIe-5644/5645/5646, and PXIe-5820/5830/5831/5831 with PXIe-5653/5832/5832 with PXIe-5653/5840/5841: This configuration does not apply.</p>|
|RFMXINSTR\_VAL\_PXI\_CLKMASTER\_IN\_STR (PXI\_ClkMaster)|<p>PXIe-5831 with PXIe-5653: RFmx configures the PXIe-5653 to export the reference clock and configures the PXIe-5820 with PXIe-3622 to use RFMXINSTR\_VAL\_PXI\_CLK\_STR as the reference clock source. You must connect the PXIe-5653 REF OUT (10 MHz) connector to the PXI chassis REF IN connector. PXIe-5832 with PXIe-5653: RFmx configures the PXIe-5653 to export the reference clock and configures the PXIe-5820 with PXIe-3623 to use RFMXINSTR\_VAL\_PXI\_CLK\_STR as the reference clock source. You must connect the PXIe-5653 REF OUT (10 MHz) connector to the PXI chassis REF IN connector. </p><p>PXIe-5840 with PXIe-5653: RFmx configures the PXIe-5653 to export the reference clock, and configures PXIe-5840/5841 to use RFMXINSTR\_VAL\_PXI\_CLK\_STR. Connect the PXIe-5653 REF OUT (10 MHz) connector to the PXIe-5840 REF IN connector for this configuration. For best performance, configure all other devices in the system to use RFMXINSTR\_VAL\_PXI\_CLK\_STR as the reference clock source. PXIe-5663/5663E/5665/5668, PXIe-5644/5645/5646, PXIe-5820/5830/5831/5832/5840/5841: This configuration does not apply.</p>|

||||
| :- | :- | :- |
|frequencyReferenceFrequency|float64|Specifies the Reference Clock rate when you set the **frequencyReferenceSource** parameter to RFMXINSTR\_VAL\_CLK\_IN\_STR or RFMXINSTR\_VAL\_REF\_IN\_STR. This value is expressed in Hz. |
## **Return Value**

|Name|Type|Description|
| :- | :- | :- |
|status|int32|Returns the status code of this operation. The status code either indicates success or describes an error or warning condition. Examine the status code from each call to an RFmx function to determine if an error has occurred.<br><br>To obtain a text description of the status code and additional information about the error condition, call the [RFmxInstr_GetError](javascript:LaunchMergedHelp\('rfmxinstr.chm', 'rfmxinstrcvi.chm', 'cviRFmxInstr_GetError.html'\)) function.<br><br>The general meaning of the status code is as follows:|

|**Value**|**Meaning**|
| :-: | :-: |
|0|Success|
|Positive Values|Warnings|
|Negative Values|Errors|

||||
| :- | :- | :- |
||||

# **RFmxInstr\_CfgRFAttenuation**
int32 \_\_stdcall RFmxInstr\_CfgRFAttenuation (niRFmxInstrHandle instrumentHandle, char channelName[], int32 rfAttenuationAuto, float64 rfAttenuationValue); 
## **Purpose**
Configures the nominal attenuation and RFmx attenuation hardware settings. 

Supported devices: PXIe-5663/5663E, PXIe-5665, PXIe-5668 
## **Parameters**

|*Input*|||
| :- | :- | :- |
|Name|Type|Description|
|instrumentHandle|niRFmxInstrHandle|Identifies the instrument session. This parameter is obtained from the RFmxInstr_Initialize function or the RFmxInstr_InitializeFromNIRFSASessionArray function. |
|channelName|char[]|Specifies the channel to which the settings must be applied. Specify an empty string as the value of this parameter. |
|rfAttenuationAuto|int32|<p>Specifies whether RFmx computes the RF attenuation. </p><p>If you set this parameter to **True**, RFmx automatically chooses an attenuation setting based on the reference level configured on the personality.</p>|

|RFMXINSTR\_VAL\_RF\_ATTENUATION\_AUTO\_FALSE (0)|Specifies that RFmx uses the value configured using the **rfAttenuationValue** parameter.|
| :- | :- |
|RFMXINSTR\_VAL\_RF\_ATTENUATION\_AUTO\_TRUE (1)|Specifies that RFmx computes the RF attenuation.|

||||
| :- | :- | :- |
|rfAttenuationValue|float64|<p>Specifies the nominal attenuation setting for all attenuators that are present before the first mixer in the RF signal chain. This value is expressed in dB. </p><p>If you set the **RF Attenuation Auto** parameter to **True**, RFmx chooses an attenuation setting automatically.</p>|
## **Return Value**

|Name|Type|Description|
| :- | :- | :- |
|status|int32|Returns the status code of this operation. The status code either indicates success or describes an error or warning condition. Examine the status code from each call to an RFmx function to determine if an error has occurred.<br><br>To obtain a text description of the status code and additional information about the error condition, call the [RFmxInstr_GetError](javascript:LaunchMergedHelp\('rfmxinstr.chm', 'rfmxinstrcvi.chm', 'cviRFmxInstr_GetError.html'\)) function.<br><br>The general meaning of the status code is as follows:|

|**Value**|**Meaning**|
| :-: | :-: |
|0|Success|
|Positive Values|Warnings|
|Negative Values|Errors|

||||
| :- | :- | :- |
||||

# **RFmxInstr\_CfgMechanicalAttenuation**
int32 \_\_stdcall RFmxInstr\_CfgMechanicalAttenuation (niRFmxInstrHandle instrumentHandle, char channelName[], int32 mechanicalAttenuationAuto, float64 mechanicalAttenuationValue); 
## **Purpose**
Configures the mechanical attenuation and RFmx attenuation hardware settings.

Supported devices: PXIe-5663/5663E, PXIe-5665, PXIe-5668 
## **Parameters**

|*Input*|||
| :- | :- | :- |
|Name|Type|Description|
|instrumentHandle|niRFmxInstrHandle|Identifies the instrument session. This parameter is obtained from the RFmxInstr_Initialize function or the RFmxInstr_InitializeFromNIRFSASessionArray function. |
|channelName|char[]|Specifies the channel to which the settings must be applied. Specify an empty string as the value of this parameter. |
|mechanicalAttenuationAuto|int32|Specifies whether RFmx chooses an attenuation setting based on the hardware settings. |

|RFMXINSTR\_VAL\_MECHANICAL\_ATTENUATION\_AUTO\_FALSE (0)|Specifies that RFmx uses the value configured in the **mechanicalAttenuationValue** parameter.|
| :- | :- |
|RFMXINSTR\_VAL\_MECHANICAL\_ATTENUATION\_AUTO\_TRUE (1)|Specifies that the measurement computes the mechanical attenuation.|

||||
| :- | :- | :- |
|mechanicalAttenuationValue|float64|Specifies the level of mechanical attenuation for the RF path. This value is expressed in dB.|
## **Return Value**

|Name|Type|Description|
| :- | :- | :- |
|status|int32|Returns the status code of this operation. The status code either indicates success or describes an error or warning condition. Examine the status code from each call to an RFmx function to determine if an error has occurred.<br><br>To obtain a text description of the status code and additional information about the error condition, call the [RFmxInstr_GetError](javascript:LaunchMergedHelp\('rfmxinstr.chm', 'rfmxinstrcvi.chm', 'cviRFmxInstr_GetError.html'\)) function.<br><br>The general meaning of the status code is as follows:|

|**Value**|**Meaning**|
| :-: | :-: |
|0|Success|
|Positive Values|Warnings|
|Negative Values|Errors|

||||
| :- | :- | :- |
||||

# **RFmxInstr\_ExportSignal**
int32 \_\_stdcall RFmxInstr\_ExportSignal (niRFmxInstrHandle instrumentHandle, int32 exportSignalSource, char exportSignalOutputTerminal[]); 
## **Purpose**
Routes signals (triggers, clocks, and events) to the specified output terminal. This function is not supported on a MIMO session.
## **Parameters**

|*Input*|||
| :- | :- | :- |
|Name|Type|Description|
|instrumentHandle|niRFmxInstrHandle|Identifies the instrument session. This parameter is obtained from the RFmxInstr_Initialize function or the RFmxInstr_InitializeFromNIRFSASessionArray function. |
|exportSignalSource|int32|Controls the source used to export signals. |

|RFMXINSTR\_VAL\_START\_TRIGGER (0)|Start trigger is sourced.|
| :- | :- |
|RFMXINSTR\_VAL\_REFERENCE\_TRIGGER (1)|Reference trigger is sourced.|
|RFMXINSTR\_VAL\_ADVANCE\_TRIGGER (2)|Advance trigger is sourced.|
|RFMXINSTR\_VAL\_READY\_FOR\_START\_EVENT (3)|Ready for Start event is sourced.|
|RFMXINSTR\_VAL\_READY\_FOR\_ADVANCE\_EVENT (4)|Ready for Advance event is sourced.|
|RFMXINSTR\_VAL\_READY\_FOR\_REFERENCE\_EVENT (5)|Ready for Reference event is sourced.|
|RFMXINSTR\_VAL\_END\_OF\_RECORD\_EVENT (6)|End of Record event is sourced.|
|RFMXINSTR\_VAL\_DONE\_EVENT (7)|Done event is sourced.|
|RFMXINSTR\_VAL\_REFERENCE\_CLOCK (8)|Reference Clock is exported.|

||||
| :- | :- | :- |
|exportSignalOutputTerminal|char[]|Specifies the terminal where the signal is exported. You can also choose not to export any signal. |

|RFMXINSTR\_VAL\_DO\_NOT\_EXPORT\_STR ()|Does not export the signal. |
| :- | :- |
|RFMXINSTR\_VAL\_CLK\_OUT (CLK\_OUT)|Export the Reference Clock on the CLK OUT terminal on the digitizer. This value is not valid for the PXIe-5644/5645/5646 or PXIe-5820/5830/5831/5832/5840/5841. |
|RFMXINSTR\_VAL\_REF\_OUT (REF\_OUT)|The signal is exported to the REF IN/OUT terminal on the PXIe-5652, the REF OUT terminals on the PXIe-5653, or the REF OUT terminal on the PXIe-5644/5645/5646, or PXIe-5820/5830/5831/5832/5840/5841. |
|RFMXINSTR\_VAL\_REF\_OUT\_2 (REF\_OUT\_2)|The signal is exported to the REF OUT2 terminal on the LO. This connector exists only on some versions of the PXIe-5652. |
|RFMXINSTR\_VAL\_PFI0\_STR (PFI0)|Exports the signal to the PFI 0 connector on the PXIe-5142. |
|RFMXINSTR\_VAL\_PFI1\_STR (PFI1)|Exports the signal to the PFI 1 connector on the PXIe-5142 and PXIe-5622. |
|RFMXINSTR\_VAL\_PXI\_TRIG0\_STR (PXI\_Trig0)|Exports the signal to the PXI trigger line 0. |
|RFMXINSTR\_VAL\_PXI\_TRIG1\_STR (PXI\_Trig1)|Exports the signal to the PXI trigger line 1. |
|RFMXINSTR\_VAL\_PXI\_TRIG2\_STR (PXI\_Trig2)|Exports the signal to the PXI trigger line 2. |
|RFMXINSTR\_VAL\_PXI\_TRIG3\_STR (PXI\_Trig3)|Exports the signal to the PXI trigger line 3. |
|RFMXINSTR\_VAL\_PXI\_TRIG4\_STR (PXI\_Trig4)|Exports the signal to the PXI trigger line 4. |
|RFMXINSTR\_VAL\_PXI\_TRIG5\_STR (PXI\_Trig5)|Exports the signal to the PXI trigger line 5. |
|RFMXINSTR\_VAL\_PXI\_TRIG6\_STR (PXI\_Trig6)|Exports the signal to the PXI trigger line 6. |
|RFMXINSTR\_VAL\_PXIE\_DSTARC\_STR (PXIE\_DSTARC)|Exports the signal to the PXI DStar C trigger line. This value is valid only on PXIe-5820/5830/5831/5832/5840/5841. |

||||
| :- | :- | :- |
## **Return Value**

|Name|Type|Description|
| :- | :- | :- |
|status|int32|Returns the status code of this operation. The status code either indicates success or describes an error or warning condition. Examine the status code from each call to an RFmx function to determine if an error has occurred.<br><br>To obtain a text description of the status code and additional information about the error condition, call the [RFmxInstr_GetError](javascript:LaunchMergedHelp\('rfmxinstr.chm', 'rfmxinstrcvi.chm', 'cviRFmxInstr_GetError.html'\)) function.<br><br>The general meaning of the status code is as follows:|

|**Value**|**Meaning**|
| :-: | :-: |
|0|Success|
|Positive Values|Warnings|
|Negative Values|Errors|

||||
| :- | :- | :- |
||||

# **RFmxInstr\_SendSoftwareEdgeStartTrigger**
int32 \_\_stdcall RFmxInstr\_SendSoftwareEdgeStartTrigger (niRFmxInstrHandle instrumentHandle);
## **Purpose**
Sends a trigger to the waiting device when you choose a software version of Start trigger. You can also use this function to override a hardware trigger.
This function returns an error if: 

- You configure an invalid trigger.
- You have not previously called the RFmx Initiate function.

**Supported Devices**: PXIe-5644/5645/5646, PXIe-5663/5663E/5665/5668, PXIe-5820/5830/5831/5832/5840/5841
## **Parameters**

|*Input*|||
| :- | :- | :- |
|Name|Type|Description|
|instrumentHandle|niRFmxInstrHandle|Identifies the instrument session. This parameter is obtained from the RFmxInstr_Initialize function or the RFmxInstr_InitializeFromNIRFSASessionArray function. |
## **Return Value**

|Name|Type|Description|
| :- | :- | :- |
|status|int32|Returns the status code of this operation. The status code either indicates success or describes an error or warning condition. Examine the status code from each call to an RFmx function to determine if an error has occurred.<br><br>To obtain a text description of the status code and additional information about the error condition, call the [RFmxInstr_GetError](javascript:LaunchMergedHelp\('rfmxinstr.chm', 'rfmxinstrcvi.chm', 'cviRFmxInstr_GetError.html'\)) function.<br><br>The general meaning of the status code is as follows:|

|**Value**|**Meaning**|
| :-: | :-: |
|0|Success|
|Positive Values|Warnings|
|Negative Values|Errors|

||||
| :- | :- | :- |
||||

# **RFmxInstr\_SendSoftwareEdgeAdvanceTrigger**
int32 \_\_stdcall RFmxInstr\_SendSoftwareEdgeAdvanceTrigger (niRFmxInstrHandle instrumentHandle);
## **Purpose**
Sends a trigger to the waiting device when you choose a software version of the Advance trigger. You can also use this function to override a hardware trigger.
This function returns an error if: 

- You configure an invalid trigger.
- You have not previously called the RFmx Initiate function.

**Supported Devices**: PXIe-5644/5645/5646, PXIe-5663/5663E/5665/5668, PXIe-5820/5830/5831/5832/5840/5841 
## **Parameters**

|*Input*|||
| :- | :- | :- |
|Name|Type|Description|
|instrumentHandle|niRFmxInstrHandle|Identifies the instrument session. This parameter is obtained from the RFmxInstr_Initialize function or the RFmxInstr_InitializeFromNIRFSASessionArray function. |
## **Return Value**

|Name|Type|Description|
| :- | :- | :- |
|status|int32|Returns the status code of this operation. The status code either indicates success or describes an error or warning condition. Examine the status code from each call to an RFmx function to determine if an error has occurred.<br><br>To obtain a text description of the status code and additional information about the error condition, call the [RFmxInstr_GetError](javascript:LaunchMergedHelp\('rfmxinstr.chm', 'rfmxinstrcvi.chm', 'cviRFmxInstr_GetError.html'\)) function.<br><br>The general meaning of the status code is as follows:|

|**Value**|**Meaning**|
| :-: | :-: |
|0|Success|
|Positive Values|Warnings|
|Negative Values|Errors|

||||
| :- | :- | :- |
||||

# External Attenuation Table

# **RFmxInstr\_CfgExternalAttenuationTable**
int32 \_\_stdcall RFmxInstr\_CfgExternalAttenuationTable (niRFmxInstrHandle instrumentHandle, char selectorString[], char tableName[], float64 frequency[], float64 externalAttenuation[], int32 arraySize);
## **Purpose**
Stores the external attenuation table in the calibration plane specified by the **selectorString** parameter. On a MIMO session, the external attenuation table is stored for each MIMO port in the specified calibration plane.

If there is only one table configured in any calibration plane, it is automatically selected as the active table.

**Supported devices**: PXIe-5663/5663E, PXIe-5665, PXIe-5668, PXIe-5644/5645/5646, PXIe-5830/5831/5832/5840/5841 
## **Parameters**

|*Input*|||
| :- | :- | :- |
|Name|Type|Description|
|instrumentHandle|niRFmxInstrHandle|Identifies the instrument session. This parameter is obtained from the RFmxInstr_Initialize function or the RFmxInstr_InitializeFromNIRFSASessionArray function. |
|selectorString|char[]|<p>Specifies the calibration plane name in which the external attenuation table is stored. This input accepts the calibration plane name with the "calplane::" prefix. If you do not specify the calibration plane name, the default calibration plane instance is used. </p><p>On a MIMO session if you do not specify the port name, this configuration is applied to all MIMO ports in the session for the default calibration plane instance. To configure external attenuation table for a specific MIMO port, use the port specifier with or without the calplane name. Example: "calplane::plane1/port::myrfsa1/0".</p>|

|! function to get the valid port names. |
| :- | :- |

||||
| :- | :- | :- |
|tableName|char[]|Specifies the name to be associated with external attenuation table within a calibration plane. Provide a unique name, such as "table1" to configure the table. <br><br><br>**example:**<br>""<br>"table1"|
|frequency|float64[]|Specifies an array of frequencies in the external attenuation table. This value is expressed in Hz. |
|externalAttenuation|float64[]|Specifies an array of attenuations corresponding to the frequency specified by the **frequency** parameter. This value is expressed in dB. |
|arraySize|int32|Specifies the size of the array.|
## **Return Value**

|Name|Type|Description|
| :- | :- | :- |
|status|int32|Returns the status code of this operation. The status code either indicates success or describes an error or warning condition. Examine the status code from each call to an RFmx function to determine if an error has occurred.<br><br>To obtain a text description of the status code and additional information about the error condition, call the [RFmxInstr_GetError](javascript:LaunchMergedHelp\('rfmxinstr.chm', 'rfmxinstrcvi.chm', 'cviRFmxInstr_GetError.html'\)) function.<br><br>The general meaning of the status code is as follows:|

|**Value**|**Meaning**|
| :-: | :-: |
|0|Success|
|Positive Values|Warnings|
|Negative Values|Errors|

||||
| :- | :- | :- |
||||

# **RFmxInstr\_CfgSParameterExternalAttenuationType**
int32 \_\_stdcall RFmxInstr\_CfgSParameterExternalAttenuationType (niRFmxInstrHandle instrumentHandle, char selectorString[], int32 sParameterType); 
## **Purpose**
Configures the type of S-parameter to apply to measurements on the specified port for a Calplane. You can use the selector String input to specify the name of the Calplane and port to configure for S-parameter. **Supported devices**: PXIe-5830/5831/5832/5840/5841 
## **Parameters**

|*Input*|||
| :- | :- | :- |
|Name|Type|Description|
|instrumentHandle|niRFmxInstrHandle|Identifies the instrument session. This parameter is obtained from the RFmxInstr_Initialize function or the RFmxInstr_InitializeFromNIRFSASessionArray function. |
|selectorString|char[]|<p>Specifies the calibration plane name in which either S-parameter or external attenuation is stored. This input accepts the calibration plane name with the "calplane::" prefix. If you do not specify the calibration plane name, the default calibration plane instance is used. </p><p>On a MIMO session if you do not specify the port name, this configuration is applied to all MIMO ports in the session for the default calibration plane instance. To configure S-parameter external attenuation type for a specific MIMO port, use the port specifier with or without the calplane name. Example: "calplane::plane1/port::myrfsa1/0".</p>|

|! function to get the valid port names. |
| :- | :- |

||||
| :- | :- | :- |
|sParameterType|int32|Specifies the type of S-parameter which applies to measurements on the specified port for a Calplane. If you set this parameter to RFMXINSTR\_VAL\_SPARAMETER\_TYPE\_SCALAR or RFMXINSTR\_VAL\_SPARAMETER\_TYPE\_VECTOR, RFmx adjusts the instrument settings and the returned data to remove the effects of the external network between the instrument and the DUT. <br><br>PXIe-5831/5832: Valid values for this parameter are RFMXINSTR\_VAL\_SPARAMETER\_TYPE\_SCALAR and RFMXINSTR\_VAL\_SPARAMETER\_TYPE\_VECTOR. RFMXINSTR\_VAL\_SPARAMETER\_TYPE\_VECTOR is only supported for TRX ports in a semiconductor test system (STS). <br><br>PXIe-5840/5841: The only valid value for this parameter is RFMXINSTR\_VAL\_SPARAMETER\_TYPE\_SCALAR. |

|RFMXINSTR\_VAL\_SPARAMETER\_TYPE\_SCALAR (1)|De-embeds the measurement using the gain term. |
| :- | :- |
|RFMXINSTR\_VAL\_SPARAMETER\_TYPE\_VECTOR (2)|De-embeds the measurement using the gain term and the reflection term. |

||||
| :- | :- | :- |
## **Return Value**

|Name|Type|Description|
| :- | :- | :- |
|status|int32|Returns the status code of this operation. The status code either indicates success or describes an error or warning condition. Examine the status code from each call to an RFmx function to determine if an error has occurred.<br><br>To obtain a text description of the status code and additional information about the error condition, call the [RFmxInstr_GetError](javascript:LaunchMergedHelp\('rfmxinstr.chm', 'rfmxinstrcvi.chm', 'cviRFmxInstr_GetError.html'\)) function.<br><br>The general meaning of the status code is as follows:|

|**Value**|**Meaning**|
| :-: | :-: |
|0|Success|
|Positive Values|Warnings|
|Negative Values|Errors|

||||
| :- | :- | :- |
||||

# **RFmxInstr\_CfgSParameterExternalAttenuationTable**
int32 \_\_stdcall RFmxInstr\_CfgSParameterExternalAttenuationTable( niRFmxInstrHandle instrumentHandle, char selectorString[], char tableName[], float64 frequency[], int32 frequencyArraySize, NIComplexDouble sParameters[], int32 sParameterTableSize, int32 numberOfPorts, int32 sParameterOrientation ); 
## **Purpose**
Stores the S-parameter table in the calibration plane specified by the **Selector String** parameter. On a MIMO session, the S-parameter table is stored for each MIMO port in the specified calibration plane. 


**Supported devices**: PXIe-5830/5831/5832/5840/5841 

|![](Aspose.Words.3bb933b4-d408-4fa7-9d04-7e8397b23db3.001.png)|**Note** If there is only one table configured in any calibration plane, it is automatically selected as the active table. |
| :- | :- |
## **Parameters**

|*Input*|||
| :- | :- | :- |
|Name|Type|Description|
|instrumentHandle|niRFmxInstrHandle|Identifies the instrument session. This parameter is obtained from the RFmxInstr_Initialize function or the RFmxInstr_InitializeFromNIRFSASessionArray function. |
|selectorString|char[]|<p>Specifies the calibration plane name in which the external attenuation table is stored. This input accepts the calibration plane name with the "calplane::" prefix. If you do not specify the calibration plane name, the default calibration plane instance is used. If you do not specify the calibration plane name, the default calibration plane instance is used. </p><p>On a MIMO session if you do not specify the port name, this configuration is applied to all MIMO ports in the session for the default calibration plane instance. To configure S-parameter external attenuation table for a specific MIMO port, use the port specifier with or without the calplane name. Example: "calplane::plane1/port::myrfsa1/0".</p>|

|! function to get the valid port names. |
| :- | :- |

||||
| :- | :- | :- |
|tableName|char[]|Specifies the name to be associated with the S-parameter table within a calibration plane. Provide a unique name, such as "table1" to configure the table.<br>Example:<br>""<br>"table1"|
|frequency|float64[]|Specifies an array of frequencies in the S-parameter table. This value is expressed in Hz.|
|frequencyArraySize|int32|Specifies the size of the frequency array. |
|sParameters|NIComplexDouble[]|Specifies the S-parameters for each frequency. The first index indicates the corresponding frequency entry, the second index corresponds to the target port for the S-parameter, and the third index corresponds to the the source port. For example, to index the s21 parameter for the fourth frequency in the table, you would use {3, 1, 0} as the indexes since they are zero-based. |
|sParameterTableSize|int32|Specifies the size of the S-parameter table. |
|numberOfPorts|int32|Specifies the number of ports. |
|sParameterOrientation|int32|Specifies the orientation of the data in the S-parameter table relative to the port you specify.|


|RFMXINSTR\_VAL\_PORT1\_TOWARDS\_DUT (0)|Port 1 of the S2P is oriented towards the DUT. |
| :- | :- |
|RFMXINSTR\_VAL\_PORT2\_TOWARDS\_DUT (1)|Port 2 of the S2P is oriented towards the DUT. |
## **Return Value**

|Name|Type|Description|
| :- | :- | :- |
|status|int32|Returns the status code of this operation. The status code either indicates success or describes an error or warning condition. Examine the status code from each call to an RFmx function to determine if an error has occurred.<br><br>To obtain a text description of the status code and additional information about the error condition, call the [RFmxInstr_GetError](javascript:LaunchMergedHelp\('rfmxinstr.chm', 'rfmxinstrcvi.chm', 'cviRFmxInstr_GetError.html'\)) function.<br><br>The general meaning of the status code is as follows:|

|**Value**|**Meaning**|
| :-: | :-: |
|0|Success|
|Positive Values|Warnings|
|Negative Values|Errors|

||||
| :- | :- | :- |
||||

# RFmxInstr_CfgExternalAttenuationInterpolation

# **RFmxInstr\_CfgExternalAttenuationInterpolationNearest**
int32 \_\_stdcall RFmxInstr\_CfgExternalAttenuationInterpolationNearest (niRFmxInstrHandle instrumentHandle, char selectorString[], char tableName[]);
## **Purpose**
Selects the nearest interpolation method when interpolating S-parameters for a specified table. The parameters of the table nearest to the carrier frequency are used. 

|![](Aspose.Words.3bb933b4-d408-4fa7-9d04-7e8397b23db3.001.png)|**Note** Currently interpolation is supported only for S-parameter tables.|
| :- | :- |
**Supported devices**: PXIe-5663/5663E, PXIe-5665, PXIe-5668, PXIe-5644/5645/5646, PXIe-5830/5831/5832/5840/5841
## **Parameters**

|*Input*|||
| :- | :- | :- |
|Name|Type|Description|
|instrumentHandle|niRFmxInstrHandle|Identifies the instrument session. This parameter is obtained from the RFmxInstr_Initialize function or the RFmxInstr_InitializeFromNIRFSASessionArray function. |
|selectorString|char[]|Specifies the calibration plane name in which either S-parameter or external attenuation table is stored. This input accepts the calibration plane name with the "calplane::" prefix. If you do not specify the calibration plane name, the default calibration plane instance is used. |

|! function to get the valid port names. |
| :- | :- |

||||
| :- | :- | :- |
|tableName|char[]|Specifies the name to be associated with either the S-parameter table or the external attenuation table within a calibration plane. Provide a unique name, such as "table1" to configure the table. <br><br><br>**example:**<br>""<br>"table1"|
## **Return Value**

|Name|Type|Description|
| :- | :- | :- |
|status|int32|Returns the status code of this operation. The status code either indicates success or describes an error or warning condition. Examine the status code from each call to an RFmx function to determine if an error has occurred.<br><br>To obtain a text description of the status code and additional information about the error condition, call the [RFmxInstr_GetError](javascript:LaunchMergedHelp\('rfmxinstr.chm', 'rfmxinstrcvi.chm', 'cviRFmxInstr_GetError.html'\)) function.<br><br>The general meaning of the status code is as follows:|

|**Value**|**Meaning**|
| :-: | :-: |
|0|Success|
|Positive Values|Warnings|
|Negative Values|Errors|

||||
| :- | :- | :- |
||||

# **RFmxInstr\_CfgExternalAttenuationInterpolationLinear**
int32 \_\_stdcall RFmxInstr\_CfgExternalAttenuationInterpolationLinear( niRFmxInstrHandle instrumentHandle, char selectorString[], char tableName[], int32 format ); 
## **Purpose**
Selects the linear interpolation method when interpolating S-parameters for the specified table. If the carrier frequency does not match a row in the S-parameter table, this function performs a linear interpolation based on the entries above and below the rows in the table. 

Currently interpolation is supported only for S-parameter tables.

Supported Devices: PXIe-5663/5663E, PXIe-5665, PXIe-5668, PXIe-5644/5645/5646, PXIe-5830/5831/5832/5840/5841
## **Parameters**

|*Input*|||
| :- | :- | :- |
|Name|Type|Description|
|instrumentHandle|niRFmxInstrHandle|Identifies the instrument session. This parameter is obtained from the RFmxInstr_Initialize function or the RFmxInstr_InitializeFromNIRFSASessionArray function. |
|selectorString|char[]|Specifies the calibration plane name in which either S-parameter table or external attenuation table is stored. This input accepts the calibration plane name with the "calplane::" prefix. If you do not specify the calibration plane name, the default calibration plane instance is used. If you do not specify the calibration plane name, the default calibration plane instance is used. |

|! function to get the valid port names. |
| :- | :- |

||||
| :- | :- | :- |
|tableName|char[]|Specifies the name to be associated with either the S-parameter table or the external attenuation table within a calibration plane. Provide a unique name, such as "table1" to configure the table.<br>Example:<br>""<br>"table1"|
|format|int32|Specifies the format of parameters to interpolate. |

|RFMXINSTR\_VAL\_LINEAR\_INTERPOLATION\_FORMAT\_REAL\_AND\_IMAGINARY (0)|Results in a linear interpolation of the real portion of the complex number and a separate linear interpolation of the complex portion. |
| :- | :- |
|RFMXINSTR\_VAL\_LINEAR\_INTERPOLATION\_FORMAT\_MAGNITUDE\_AND\_PHASE (1)|Results in a linear interpolation. |
|RFMXINSTR\_VAL\_LINEAR\_INTERPOLATION\_FORMAT\_MAGNITUDE\_DB\_AND\_PHASE (2)|Results in a linear interpolation. |

||||
| :- | :- | :- |
## **Return Value**

|Name|Type|Description|
| :- | :- | :- |
|status|int32|Returns the status code of this operation. The status code either indicates success or describes an error or warning condition. Examine the status code from each call to an RFmx function to determine if an error has occurred.<br><br>To obtain a text description of the status code and additional information about the error condition, call the [RFmxInstr_GetError](javascript:LaunchMergedHelp\('rfmxinstr.chm', 'rfmxinstrcvi.chm', 'cviRFmxInstr_GetError.html'\)) function.<br><br>The general meaning of the status code is as follows:|

|**Value**|**Meaning**|
| :-: | :-: |
|0|Success|
|Positive Values|Warnings|
|Negative Values|Errors|

||||
| :- | :- | :- |
||||

# **RFmxInstr\_CfgExternalAttenuationInterpolationSpline**
int32 \_\_stdcall RFmxInstr\_CfgExternalAttenuationInterpolationSpline (niRFmxInstrHandle instrumentHandle, char selectorString[], char tableName[]);
## **Purpose**
Selects the spline interpolation method when interpolating parameters for the specified table. If the carrier frequency does not match a row in the S-parameter table, this function performs a spline interpolation based on the entries above and below the row in the table. 

|![](Aspose.Words.3bb933b4-d408-4fa7-9d04-7e8397b23db3.001.png)|**Note** Currently interpolation is supported only for S-parameter tables. |
| :- | :- |
**Supported devices**: PXIe-5663/5663E, PXIe-5665, PXIe-5668, PXIe-5644/5645/5646, PXIe-5830/5831/5832/5840/5841
## **Parameters**

|*Input*|||
| :- | :- | :- |
|Name|Type|Description|
|instrumentHandle|niRFmxInstrHandle|Identifies the instrument session. This parameter is obtained from the RFmxInstr_Initialize function or the RFmxInstr_InitializeFromNIRFSASessionArray function. |
|selectorString|char[]|Specifies the calibration plane name in which either S-parameter or external attenuation table is stored. This input accepts the calibration plane name with the "calplane::" prefix. If you do not specify the calibration plane name, the default calibration plane instance is used. |

|! function to get the valid port names. |
| :- | :- |

||||
| :- | :- | :- |
|tableName|char[]|Specifies the name to be associated with either the S-parameter table or the external attenuation table within a calibration plane. Provide a unique name, such as "table1" to configure the table. <br><br><br>**example:**<br>""<br>"table1"|
## **Return Value**

|Name|Type|Description|
| :- | :- | :- |
|status|int32|Returns the status code of this operation. The status code either indicates success or describes an error or warning condition. Examine the status code from each call to an RFmx function to determine if an error has occurred.<br><br>To obtain a text description of the status code and additional information about the error condition, call the [RFmxInstr_GetError](javascript:LaunchMergedHelp\('rfmxinstr.chm', 'rfmxinstrcvi.chm', 'cviRFmxInstr_GetError.html'\)) function.<br><br>The general meaning of the status code is as follows:|

|**Value**|**Meaning**|
| :-: | :-: |
|0|Success|
|Positive Values|Warnings|
|Negative Values|Errors|

||||
| :- | :- | :- |
||||

# **RFmxInstr\_LoadSParameterExternalAttenuationTableFromS2PFile**
int32 \_\_stdcall RFmxInstr\_LoadSParameterExternalAttenuationTableFromS2PFile( niRFmxInstrHandle instrumentHandle, char selectorString[], char tableName[], char S2PFilePath[], int32 sParameterOrientation ); 
## **Purpose**
Stores the S-parameter table from S2P file in the calibration plane specified by the **Selector String** parameter. On a MIMO session, the S-parameter table is stored for each MIMO port in the specified calibration plane. 

|![](Aspose.Words.3bb933b4-d408-4fa7-9d04-7e8397b23db3.001.png)|**Note** If there is only one table configured in any calibration plane, it is automatically selected as the active table. |
| :- | :- |

**Supported devices**: PXIe-5830/5831/5832/5840/5841 
## **Parameters**

|*Input*|||
| :- | :- | :- |
|Name|Type|Description|
|instrumentHandle|niRFmxInstrHandle|Identifies the instrument session. This parameter is obtained from the RFmxInstr_Initialize function or the RFmxInstr_InitializeFromNIRFSASessionArray function. |
|selectorString|char[]|Specifies the calibration plane name in which the external attenuation table is stored. This input accepts the calibration plane name with the "calplane::" prefix. If you do not specify the calibration plane name, the default calibration plane instance is used. If you do not specify the calibration plane name, the default calibration plane instance is used. |

|! function to get the valid port names. |
| :- | :- |

||||
| :- | :- | :- |
|tableName|char[]|Specifies the name to be associated with the S-parameter table within a calibration plane. Provide a unique name, such as "table1" to configure the table.<br><br>Example:<br>""<br>"table1"|
|S2PFilePath|char[]|Specifies the path to the S2P file that contains S-parameter table information for the specified port. |
|sParameterOrientation|int32|Specifies the orientation of the data in the S-parameter table relative to the port you specify. |

|RFMXINSTR\_VAL\_PORT1\_TOWARDS\_DUT (0)|Port 1 of the S2P is oriented towards the DUT. |
| :- | :- |
|RFMXINSTR\_VAL\_PORT2\_TOWARDS\_DUT (1)|Port 2 of the S2P is oriented towards the DUT. |

||||
| :- | :- | :- |
## **Return Value**

|Name|Type|Description|
| :- | :- | :- |
|status|int32|Returns the status code of this operation. The status code either indicates success or describes an error or warning condition. Examine the status code from each call to an RFmx function to determine if an error has occurred.<br><br>To obtain a text description of the status code and additional information about the error condition, call the [RFmxInstr_GetError](javascript:LaunchMergedHelp\('rfmxinstr.chm', 'rfmxinstrcvi.chm', 'cviRFmxInstr_GetError.html'\)) function.<br><br>The general meaning of the status code is as follows:|

|**Value**|**Meaning**|
| :-: | :-: |
|0|Success|
|Positive Values|Warnings|
|Negative Values|Errors|

||||
| :- | :- | :- |
||||

# **RFmxInstr\_GetExternalAttenuationTableActualValue**
int32 \_\_stdcall RFmxInstr\_GetExternalAttenuationTableActualValue (niRFmxInstrHandle instrumentHandle, char selectorString[], float64\* externalAttenuation);
## **Purpose**
Returns the external attenuation table actual value that is applied to the measurements for a specified signal and calibration plane. 
On a MIMO session, this function returns the external attenuation table actual value for a specified port. You can use the **selectorString** parameter to specify the name of the signal, calibration plane, and MIMO port to return the external attenuation table actual value. 

**Supported devices**: PXIe-5663/5663E, PXIe-5665, PXIe-5668, PXIe-5644/5645/5646, PXIe-5830/5831/5832/5840/5841
## **Parameters**

|*Input*|||
| :- | :- | :- |
|Name|Type|Description|
|instrumentHandle|niRFmxInstrHandle|Identifies the instrument session. This parameter is obtained from the RFmxInstr_Initialize function or the RFmxInstr_InitializeFromNIRFSASessionArray function. |
|selectorString|char[]|Specifies a Selector String comprising of the signal name and calibration plane name. This input accepts the calibration plane name with the "calplane::" prefix. If you do not specify the calibration plane name, the default calibration plane instance is used. On a MIMO session, you must use "port::<deviceName>/<channelNumber>" as part of the selector string to read the external attenuation table actual value for the specified port. If you do not specify the signal name, the value is returned for the last committed signal instance. <br><br><br>**example:**<br>""<br>"signal::sig1"<br>"calplane::plane0"<br>"signal::sig1/calplane::plane0"<br>"port::rfsa1/0"<br>"signal::sig1/port::rfsa1/0"<br>"calplane::plane0/port::rfsa1/0"<br>"signal::sig1/calplane::plane0/port::rfsa1/0"|
|*Output*|||
|Name|Type|Description|
|externalAttenuation|float64\*|Returns the external attenuation table actual value applied to the measurements for a specified signal and calibration plane. This further includes interpolation of the external attenuation table based on the specified signal. On a MIMO session, this value corresponds to a specified port. This value is expressed in dB. |
## **Return Value**

|Name|Type|Description|
| :- | :- | :- |
|status|int32|Returns the status code of this operation. The status code either indicates success or describes an error or warning condition. Examine the status code from each call to an RFmx function to determine if an error has occurred.<br><br>To obtain a text description of the status code and additional information about the error condition, call the [RFmxInstr_GetError](javascript:LaunchMergedHelp\('rfmxinstr.chm', 'rfmxinstrcvi.chm', 'cviRFmxInstr_GetError.html'\)) function.<br><br>The general meaning of the status code is as follows:|

|**Value**|**Meaning**|
| :-: | :-: |
|0|Success|
|Positive Values|Warnings|
|Negative Values|Errors|

||||
| :- | :- | :- |
||||

# **RFmxInstr\_GetSParameterExternalAttenuationType**
int32 \_\_stdcall RFmxInstr\_GetSParameterExternalAttenuationType (niRFmxInstrHandle instrumentHandle, char selectorString[], int32\* sParameterType); 
## **Purpose**
Returns the type of S-parameter that is applied to the measurements on the specified port on a Calplane. Use the Selector String input to specify the name of the Calplane and port to configure for s-parameter. 
**Supported devices**: PXIe-5830/5831/5832/5840/5841 
## **Parameters**

|*Input*|||
| :- | :- | :- |
|Name|Type|Description|
|instrumentHandle|niRFmxInstrHandle|Identifies the instrument session. This parameter is obtained from the RFmxInstr_Initialize function or the RFmxInstr_InitializeFromNIRFSASessionArray function. |
|selectorString|char[]|<p>Specifies the calibration plane name in which either S-parameter or external attenuation is stored. This input accepts the calibration plane name with the "calplane::" prefix. If you do not specify the calibration plane name, the default calibration plane instance is used. </p><p>On a MIMO session if you do not specify the port name, this VI will return an error. To get S-parameter external attenuation type from a specific MIMO port, use the port specifier with or without the calplane name. Example: "calplane::plane1/port::myrfsa1/0".</p>|

|! function to get the valid port names. |
| :- | :- |

||||
| :- | :- | :- |
|sParameterType|int32|Returns the type of S-parameter which is applied to measurements on the specified port of a Calplane.|
## **Return Value**

|Name|Type|Description|
| :- | :- | :- |
|status|int32|Returns the status code of this operation. The status code either indicates success or describes an error or warning condition. Examine the status code from each call to an RFmx function to determine if an error has occurred.<br><br>To obtain a text description of the status code and additional information about the error condition, call the [RFmxInstr_GetError](javascript:LaunchMergedHelp\('rfmxinstr.chm', 'rfmxinstrcvi.chm', 'cviRFmxInstr_GetError.html'\)) function.<br><br>The general meaning of the status code is as follows:|

|**Value**|**Meaning**|
| :-: | :-: |
|0|Success|
|Positive Values|Warnings|
|Negative Values|Errors|

||||
| :- | :- | :- |
||||

# **RFmxInstr\_SelectActiveExternalAttenuationTable**
int32 \_\_stdcall RFmxInstr\_SelectActiveExternalAttenuationTable (niRFmxInstrHandle instrumentHandle, char selectorString[], char tableName[]);
## **Purpose**
Activates the external attenuation table set by the **tableName** parameter in the calibration plane specified by the **selectorString** parameter. On a MIMO session, this function selects the active external attenuation table for the specified MIMO port. The specified table will be used for amplitude correction during measurement. 
**Supported devices**: PXIe-5663/5663E, PXIe-5665, PXIe-5668, PXIe-5644/5645/5646, PXIe-5830/5831/5832/5840/5841
## **Parameters**

|*Input*|||
| :- | :- | :- |
|Name|Type|Description|
|instrumentHandle|niRFmxInstrHandle|Identifies the instrument session. This parameter is obtained from the RFmxInstr_Initialize function or the RFmxInstr_InitializeFromNIRFSASessionArray function. |
|selectorString|char[]|<p>Specifies the calibration plane name in which either S-parameter or external attenuation table is stored. This input accepts the calibration plane name with the "calplane::" prefix. If you do not specify the calibration plane name, the default calibration plane instance is used. </p><p>On a MIMO session, the default "" (empty string) selects the active external attenuation table for all the MIMO Ports. To configure external attenuation type for a specific MIMO port, use the port specifier with or without the calplane name. Example: "calplane::plane1/port::myrfsa1/0".</p>|

|! function to get the valid port names. |
| :- | :- |

||||
| :- | :- | :- |
|tableName|char[]|Specifies the name to be associated with external attenuation table within a calibration plane. Provide a unique name, such as "table1" to configure the table. <br><br><br>**example:**<br>""<br>"table1"|
## **Return Value**

|Name|Type|Description|
| :- | :- | :- |
|status|int32|Returns the status code of this operation. The status code either indicates success or describes an error or warning condition. Examine the status code from each call to an RFmx function to determine if an error has occurred.<br><br>To obtain a text description of the status code and additional information about the error condition, call the [RFmxInstr_GetError](javascript:LaunchMergedHelp\('rfmxinstr.chm', 'rfmxinstrcvi.chm', 'cviRFmxInstr_GetError.html'\)) function.<br><br>The general meaning of the status code is as follows:|

|**Value**|**Meaning**|
| :-: | :-: |
|0|Success|
|Positive Values|Warnings|
|Negative Values|Errors|

||||
| :- | :- | :- |
||||

# **RFmxInstr\_DeleteExternalAttenuationTable**
int32 \_\_stdcall RFmxInstr\_DeleteExternalAttenuationTable (niRFmxInstrHandle instrumentHandle, char selectorString[], char tableName[]);
## **Purpose**
Deletes the external attenuation table set by the **tableName** parameter in the calibration plane specified by the **selectorString** parameter. On a MIMO session, this function deletes the external attenuation table for the specified MIMO port.
**Supported devices**: PXIe-5663/5663E, PXIe-5665, PXIe-5668, PXIe-5644/5645/5646, PXIe-5830/5831/5832/5840/5841
## **Parameters**

|*Input*|||
| :- | :- | :- |
|Name|Type|Description|
|instrumentHandle|niRFmxInstrHandle|Identifies the instrument session. This parameter is obtained from the RFmxInstr_Initialize function or the RFmxInstr_InitializeFromNIRFSASessionArray function. |
|selectorString|char[]|<p>Specifies the calibration plane name in which the external attenuation table is stored. This input accepts the calibration plane name with the "calplane::" prefix. If you do not specify the calibration plane name, the default calibration plane instance is used. </p><p>On a MIMO session, the default "" (empty string) deletes the active external attenuation table for all the MIMO Ports. To delete an external attenuation type for a specific MIMO port, use the port specifier with or without the calplane name. Example: "calplane::plane1/port::myrfsa1/0".</p>|

|! function to get the valid port names. |
| :- | :- |

||||
| :- | :- | :- |
|tableName|char[]|Specifies the name to be associated with external attenuation table within a calibration plane. Provide a unique name, such as "table1" to configure the table. <br><br><br>**example:**<br>""<br>"table1"|
## **Return Value**

|Name|Type|Description|
| :- | :- | :- |
|status|int32|Returns the status code of this operation. The status code either indicates success or describes an error or warning condition. Examine the status code from each call to an RFmx function to determine if an error has occurred.<br><br>To obtain a text description of the status code and additional information about the error condition, call the [RFmxInstr_GetError](javascript:LaunchMergedHelp\('rfmxinstr.chm', 'rfmxinstrcvi.chm', 'cviRFmxInstr_GetError.html'\)) function.<br><br>The general meaning of the status code is as follows:|

|**Value**|**Meaning**|
| :-: | :-: |
|0|Success|
|Positive Values|Warnings|
|Negative Values|Errors|

||||
| :- | :- | :- |
||||

# **RFmxInstr\_DeleteAllExternalAttenuationTables**
int32 \_\_stdcall RFmxInstr\_DeleteAllExternalAttenuationTables (niRFmxInstrHandle instrumentHandle, char selectorString[]);
## **Purpose**
Deletes all the external attenuation tables in the calibration plane specified by the **selectorString** parameter. On a MIMO session, this function deletes all the external attenuation tables for the specified MIMO port.
**Supported devices**: PXIe-5663/5663E, PXIe-5665, PXIe-5668, PXIe-5644/5645/5646, PXIe-5830/5831/5832/5840/5841
## **Parameters**

|*Input*|||
| :- | :- | :- |
|Name|Type|Description|
|instrumentHandle|niRFmxInstrHandle|Identifies the instrument session. This parameter is obtained from the RFmxInstr_Initialize function or the RFmxInstr_InitializeFromNIRFSASessionArray function. |
|selectorString|char[]|<p>Specifies the calibration plane name in which either S-parameter or external attenuation table is stored. This input accepts the calibration plane name with the "calplane::" prefix. If you do not specify the calibration plane name, the default calibration plane instance is used. </p><p>On a MIMO session, the default "" (empty string) deletes all the external attenuation tables for all MIMO Ports. To delete an external attenuation type for a specific MIMO port, use the port specifier with or without the calplane name. Example: "calplane::plane1/port::myrfsa1/0".</p>|

|! function to get the valid port names. |
| :- | :- |

||||
| :- | :- | :- |
## **Return Value**

|Name|Type|Description|
| :- | :- | :- |
|status|int32|Returns the status code of this operation. The status code either indicates success or describes an error or warning condition. Examine the status code from each call to an RFmx function to determine if an error has occurred.<br><br>To obtain a text description of the status code and additional information about the error condition, call the [RFmxInstr_GetError](javascript:LaunchMergedHelp\('rfmxinstr.chm', 'rfmxinstrcvi.chm', 'cviRFmxInstr_GetError.html'\)) function.<br><br>The general meaning of the status code is as follows:|

|**Value**|**Meaning**|
| :-: | :-: |
|0|Success|
|Positive Values|Warnings|
|Negative Values|Errors|

||||
| :- | :- | :- |
||||

# **RFmxInstr\_EnableCalibrationPlane**
int32 \_\_stdcall RFmxInstr\_EnableCalibrationPlane (niRFmxInstrHandle instrumentHandle, char selectorString[]);
## **Purpose**
Enables the calibration plane specified by the **selectorString** parameter for amplitude correction.
**Supported devices**: PXIe-5663/5663E, PXIe-5665, PXIe-5668, PXIe-5644/5645/5646, PXIe-5830/5831/5832/5840/5841
## **Parameters**

|*Input*|||
| :- | :- | :- |
|Name|Type|Description|
|instrumentHandle|niRFmxInstrHandle|Identifies the instrument session. This parameter is obtained from the RFmxInstr_Initialize function or the RFmxInstr_InitializeFromNIRFSASessionArray function. |
|selectorString|char[]|Specifies the calibration plane name in which the external attenuation table or S-parameter is stored. This input accepts the calibration plane name with the "calplane::" prefix. If you do not specify the calibration plane name, the default calibration plane instance is used. If "calplane::all" is specified, all the calibration planes are enabled.<br><br><br>**example:**<br>""<br>"calplane::plane0"<br>"calplane::all"|
## **Return Value**

|Name|Type|Description|
| :- | :- | :- |
|status|int32|Returns the status code of this operation. The status code either indicates success or describes an error or warning condition. Examine the status code from each call to an RFmx function to determine if an error has occurred.<br><br>To obtain a text description of the status code and additional information about the error condition, call the [RFmxInstr_GetError](javascript:LaunchMergedHelp\('rfmxinstr.chm', 'rfmxinstrcvi.chm', 'cviRFmxInstr_GetError.html'\)) function.<br><br>The general meaning of the status code is as follows:|

|**Value**|**Meaning**|
| :-: | :-: |
|0|Success|
|Positive Values|Warnings|
|Negative Values|Errors|

||||
| :- | :- | :- |
||||

# **RFmxInstr\_DisableCalibrationPlane**
int32 \_\_stdcall RFmxInstr\_DisableCalibrationPlane (niRFmxInstrHandle instrumentHandle, char selectorString[]);
## **Purpose**
Disables the calibration plane specified by the **selectorString** parameter for amplitude correction.
**Supported devices**: PXIe-5663/5663E, PXIe-5665, PXIe-5668, PXIe-5644/5645/5646, PXIe-5830/5831/5832/5840/5841
## **Parameters**

|*Input*|||
| :- | :- | :- |
|Name|Type|Description|
|instrumentHandle|niRFmxInstrHandle|Identifies the instrument session. This parameter is obtained from the RFmxInstr_Initialize function or the RFmxInstr_InitializeFromNIRFSASessionArray function. |
|selectorString|char[]|Specifies the calibration plane name in which the external attenuation table is stored. This input accepts the calibration plane name with the "calplane::" prefix. If you do not specify the calibration plane name, the default calibration plane instance is used. If you specify "calplane::all", all the calibration planes are disabled.<br><br><br>**example:**<br>""<br>"calplane::plane0"<br>"calplane::all"|
## **Return Value**

|Name|Type|Description|
| :- | :- | :- |
|status|int32|Returns the status code of this operation. The status code either indicates success or describes an error or warning condition. Examine the status code from each call to an RFmx function to determine if an error has occurred.<br><br>To obtain a text description of the status code and additional information about the error condition, call the [RFmxInstr_GetError](javascript:LaunchMergedHelp\('rfmxinstr.chm', 'rfmxinstrcvi.chm', 'cviRFmxInstr_GetError.html'\)) function.<br><br>The general meaning of the status code is as follows:|

|**Value**|**Meaning**|
| :-: | :-: |
|0|Success|
|Positive Values|Warnings|
|Negative Values|Errors|

||||
| :- | :- | :- |
||||

# Set and Get Attributes

# Set Attributes

# **RFmxInstr\_SetAttributeString**
int32 \_\_stdcall RFmxInstr\_SetAttributeString (niRFmxInstrHandle instrumentHandle, char selectorString[], int32 attributeID, char attrVal[]); 
## **Purpose**
Sets the value of an RFmx string attribute.
## **Parameters**

|*Input*|||
| :- | :- | :- |
|Name|Type|Description|
|instrumentHandle|niRFmxInstrHandle|Identifies the instrument session. This parameter is obtained from the RFmxInstr_Initialize function or the RFmxInstr_InitializeFromNIRFSASessionArray function. |
|selectorString|char[]|Specifies the selector string for the attribute being set. Refer to the Selector String (C/CVI) topic for more information about configuring the selector string.|
|attributeID|int32|Pass the ID of an attribute.|
|attrVal|char[]|Pass the value to which you want to set the attribute. |
## **Return Value**

|Name|Type|Description|
| :- | :- | :- |
|status|int32|Returns the status code of this operation. The status code either indicates success or describes an error or warning condition. Examine the status code from each call to an RFmx function to determine if an error has occurred.<br><br>To obtain a text description of the status code and additional information about the error condition, call the [RFmxInstr_GetError](javascript:LaunchMergedHelp\('rfmxinstr.chm', 'rfmxinstrcvi.chm', 'cviRFmxInstr_GetError.html'\)) function.<br><br>The general meaning of the status code is as follows:|

|**Value**|**Meaning**|
| :-: | :-: |
|0|Success|
|Positive Values|Warnings|
|Negative Values|Errors|

||||
| :- | :- | :- |
||||

# **RFmxInstr\_SetAttributeI8**
int32 \_\_stdcall RFmxInstr\_SetAttributeI8 (niRFmxInstrHandle instrumentHandle, char selectorString[], int32 attributeID, int8 attrVal);
## **Purpose**
Sets the value of an RFmx 8-bit integer (int8) attribute.
## **Parameters**

|*Input*|||
| :- | :- | :- |
|Name|Type|Description|
|instrumentHandle|niRFmxInstrHandle|Identifies the instrument session. This parameter is obtained from the RFmxInstr_Initialize function or the RFmxInstr_InitializeFromNIRFSASessionArray function. |
|selectorString|char[]|Specifies the selector string for the attribute being read. Refer to the Selector String (C/CVI) topic for more information about configuring the selector string.|
|attributeID|int32|Pass the ID of an attribute.|
|attrVal|int8|Pass the value to which you want to set the attribute. |
## **Return Value**

|Name|Type|Description|
| :- | :- | :- |
|status|int32|Returns the status code of this operation. The status code either indicates success or describes an error or warning condition. Examine the status code from each call to an RFmx function to determine if an error has occurred.<br><br>To obtain a text description of the status code and additional information about the error condition, call the [RFmxInstr_GetError](javascript:LaunchMergedHelp\('rfmxinstr.chm', 'rfmxinstrcvi.chm', 'cviRFmxInstr_GetError.html'\)) function.<br><br>The general meaning of the status code is as follows:|

|**Value**|**Meaning**|
| :-: | :-: |
|0|Success|
|Positive Values|Warnings|
|Negative Values|Errors|

||||
| :- | :- | :- |
||||

# **RFmxInstr\_SetAttributeU8**
int32 \_\_stdcall RFmxInstr\_SetAttributeU8 (niRFmxInstrHandle instrumentHandle, char selectorString[], int32 attributeID, uInt8 attrVal); 
## **Purpose**
Sets the value of an RFmx 8-bit unsigned integer (uInt8) attribute.
## **Parameters**

|*Input*|||
| :- | :- | :- |
|Name|Type|Description|
|instrumentHandle|niRFmxInstrHandle|Identifies the instrument session. This parameter is obtained from the RFmxInstr_Initialize function or the RFmxInstr_InitializeFromNIRFSASessionArray function. |
|selectorString|char[]|Specifies the selector string for the attribute being set. Refer to the Selector String (C/CVI) topic for more information about configuring the selector string.|
|attributeID|int32|Pass the ID of an attribute.|
|attrVal|uInt8|Pass the value to which you want to set the attribute. |
## **Return Value**

|Name|Type|Description|
| :- | :- | :- |
|status|int32|Returns the status code of this operation. The status code either indicates success or describes an error or warning condition. Examine the status code from each call to an RFmx function to determine if an error has occurred.<br><br>To obtain a text description of the status code and additional information about the error condition, call the [RFmxInstr_GetError](javascript:LaunchMergedHelp\('rfmxinstr.chm', 'rfmxinstrcvi.chm', 'cviRFmxInstr_GetError.html'\)) function.<br><br>The general meaning of the status code is as follows:|

|**Value**|**Meaning**|
| :-: | :-: |
|0|Success|
|Positive Values|Warnings|
|Negative Values|Errors|

||||
| :- | :- | :- |
||||

# **RFmxInstr\_SetAttributeI16**
int32 \_\_stdcall RFmxInstr\_SetAttributeI16 (niRFmxInstrHandle instrumentHandle, char selectorString[], int32 attributeID, int16 attrVal);
## **Purpose**
Sets the value of an RFmx 16-bit integer (int16) attribute.
## **Parameters**

|*Input*|||
| :- | :- | :- |
|Name|Type|Description|
|instrumentHandle|niRFmxInstrHandle|Identifies the instrument session. This parameter is obtained from the RFmxInstr_Initialize function or the RFmxInstr_InitializeFromNIRFSASessionArray function. |
|selectorString|char[]|Specifies the selector string for the attribute being read. Refer to the Selector String (C/CVI) topic for more information about configuring the selector string.|
|attributeID|int32|Pass the ID of an attribute.|
|attrVal|int16|Pass the value to which you want to set the attribute. |
## **Return Value**

|Name|Type|Description|
| :- | :- | :- |
|status|int32|Returns the status code of this operation. The status code either indicates success or describes an error or warning condition. Examine the status code from each call to an RFmx function to determine if an error has occurred.<br><br>To obtain a text description of the status code and additional information about the error condition, call the [RFmxInstr_GetError](javascript:LaunchMergedHelp\('rfmxinstr.chm', 'rfmxinstrcvi.chm', 'cviRFmxInstr_GetError.html'\)) function.<br><br>The general meaning of the status code is as follows:|

|**Value**|**Meaning**|
| :-: | :-: |
|0|Success|
|Positive Values|Warnings|
|Negative Values|Errors|

||||
| :- | :- | :- |
||||

# **RFmxInstr\_SetAttributeU16**
int32 \_\_stdcall RFmxInstr\_SetAttributeU16 (niRFmxInstrHandle instrumentHandle, char selectorString[], int32 attributeID, uInt16 attrVal);
## **Purpose**
Sets the value of an RFmx 16-bit unsigned integer (uInt16) attribute.
## **Parameters**

|*Input*|||
| :- | :- | :- |
|Name|Type|Description|
|instrumentHandle|niRFmxInstrHandle|Identifies the instrument session. This parameter is obtained from the RFmxInstr_Initialize function or the RFmxInstr_InitializeFromNIRFSASessionArray function. |
|selectorString|char[]|Specifies the selector string for the attribute being read. Refer to the Selector String (C/CVI) topic for more information about configuring the selector string.|
|attributeID|int32|Pass the ID of an attribute.|
|attrVal|uInt16|Pass the value to which you want to set the attribute. |
## **Return Value**

|Name|Type|Description|
| :- | :- | :- |
|status|int32|Returns the status code of this operation. The status code either indicates success or describes an error or warning condition. Examine the status code from each call to an RFmx function to determine if an error has occurred.<br><br>To obtain a text description of the status code and additional information about the error condition, call the [RFmxInstr_GetError](javascript:LaunchMergedHelp\('rfmxinstr.chm', 'rfmxinstrcvi.chm', 'cviRFmxInstr_GetError.html'\)) function.<br><br>The general meaning of the status code is as follows:|

|**Value**|**Meaning**|
| :-: | :-: |
|0|Success|
|Positive Values|Warnings|
|Negative Values|Errors|

||||
| :- | :- | :- |
||||

# **RFmxInstr\_SetAttributeI32**
int32 \_\_stdcall RFmxInstr\_SetAttributeI32 (niRFmxInstrHandle instrumentHandle, char selectorString[], int32 attributeID, int32 attrVal); 
## **Purpose**
Sets the value of an RFmx 32-bit integer (int32) attribute.
## **Parameters**

|*Input*|||
| :- | :- | :- |
|Name|Type|Description|
|instrumentHandle|niRFmxInstrHandle|Identifies the instrument session. This parameter is obtained from the RFmxInstr_Initialize function or the RFmxInstr_InitializeFromNIRFSASessionArray function. |
|selectorString|char[]|Specifies the selector string for the attribute being set. Refer to the Selector String (C/CVI) topic for more information about configuring the selector string.|
|attributeID|int32|Pass the ID of an attribute.|
|attrVal|int32|Pass the value to which you want to set the attribute. |
## **Return Value**

|Name|Type|Description|
| :- | :- | :- |
|status|int32|Returns the status code of this operation. The status code either indicates success or describes an error or warning condition. Examine the status code from each call to an RFmx function to determine if an error has occurred.<br><br>To obtain a text description of the status code and additional information about the error condition, call the [RFmxInstr_GetError](javascript:LaunchMergedHelp\('rfmxinstr.chm', 'rfmxinstrcvi.chm', 'cviRFmxInstr_GetError.html'\)) function.<br><br>The general meaning of the status code is as follows:|

|**Value**|**Meaning**|
| :-: | :-: |
|0|Success|
|Positive Values|Warnings|
|Negative Values|Errors|

||||
| :- | :- | :- |
||||

# **RFmxInstr\_SetAttributeU32**
int32 \_\_stdcall RFmxInstr\_SetAttributeU32 (niRFmxInstrHandle instrumentHandle, char selectorString[], int32 attributeID, uInt32 attrVal);
## **Purpose**
Sets the value of an RFmx 32-bit unsigned integer (uInt32) attribute.
## **Parameters**

|*Input*|||
| :- | :- | :- |
|Name|Type|Description|
|instrumentHandle|niRFmxInstrHandle|Identifies the instrument session. This parameter is obtained from the RFmxInstr_Initialize function or the RFmxInstr_InitializeFromNIRFSASessionArray function. |
|selectorString|char[]|Specifies the selector string for the attribute being read. Refer to the Selector String (C/CVI) topic for more information about configuring the selector string.|
|attributeID|int32|Pass the ID of an attribute.|
|attrVal|uInt32|Pass the value to which you want to set the attribute. |
## **Return Value**

|Name|Type|Description|
| :- | :- | :- |
|status|int32|Returns the status code of this operation. The status code either indicates success or describes an error or warning condition. Examine the status code from each call to an RFmx function to determine if an error has occurred.<br><br>To obtain a text description of the status code and additional information about the error condition, call the [RFmxInstr_GetError](javascript:LaunchMergedHelp\('rfmxinstr.chm', 'rfmxinstrcvi.chm', 'cviRFmxInstr_GetError.html'\)) function.<br><br>The general meaning of the status code is as follows:|

|**Value**|**Meaning**|
| :-: | :-: |
|0|Success|
|Positive Values|Warnings|
|Negative Values|Errors|

||||
| :- | :- | :- |
||||

# **RFmxInstr\_SetAttributeI64**
int32 \_\_stdcall RFmxInstr\_SetAttributeI64 (niRFmxInstrHandle instrumentHandle, char selectorString[], int32 attributeID, int64 attrVal);
## **Purpose**
Sets the value of an RFmx 64-bit integer (int64) attribute.
## **Parameters**

|*Input*|||
| :- | :- | :- |
|Name|Type|Description|
|instrumentHandle|niRFmxInstrHandle|Identifies the instrument session. This parameter is obtained from the RFmxInstr_Initialize function or the RFmxInstr_InitializeFromNIRFSASessionArray function. |
|selectorString|char[]|Specifies the selector string for the attribute being read. Refer to the Selector String (C/CVI) topic for more information about configuring the selector string.|
|attributeID|int32|Pass the ID of an attribute.|
|attrVal|int64|Pass the value to which you want to set the attribute. |
## **Return Value**

|Name|Type|Description|
| :- | :- | :- |
|status|int32|Returns the status code of this operation. The status code either indicates success or describes an error or warning condition. Examine the status code from each call to an RFmx function to determine if an error has occurred.<br><br>To obtain a text description of the status code and additional information about the error condition, call the [RFmxInstr_GetError](javascript:LaunchMergedHelp\('rfmxinstr.chm', 'rfmxinstrcvi.chm', 'cviRFmxInstr_GetError.html'\)) function.<br><br>The general meaning of the status code is as follows:|

|**Value**|**Meaning**|
| :-: | :-: |
|0|Success|
|Positive Values|Warnings|
|Negative Values|Errors|

||||
| :- | :- | :- |
||||

# **RFmxInstr\_SetAttributeF64**
int32 \_\_stdcall RFmxInstr\_SetAttributeF64 (niRFmxInstrHandle instrumentHandle, char selectorString[], int32 attributeID, float64 attrVal); 
## **Purpose**
Sets the value of an RFmx 64-bit floating point number (float64) attribute.
## **Parameters**

|*Input*|||
| :- | :- | :- |
|Name|Type|Description|
|instrumentHandle|niRFmxInstrHandle|Identifies the instrument session. This parameter is obtained from the RFmxInstr_Initialize function or the RFmxInstr_InitializeFromNIRFSASessionArray function. |
|selectorString|char[]|Specifies the selector string for the attribute being set. Refer to the Selector String (C/CVI) topic for more information about configuring the selector string.|
|attributeID|int32|Pass the ID of an attribute.|
|attrVal|float64|Pass the value to which you want to set the attribute. |
## **Return Value**

|Name|Type|Description|
| :- | :- | :- |
|status|int32|Returns the status code of this operation. The status code either indicates success or describes an error or warning condition. Examine the status code from each call to an RFmx function to determine if an error has occurred.<br><br>To obtain a text description of the status code and additional information about the error condition, call the [RFmxInstr_GetError](javascript:LaunchMergedHelp\('rfmxinstr.chm', 'rfmxinstrcvi.chm', 'cviRFmxInstr_GetError.html'\)) function.<br><br>The general meaning of the status code is as follows:|

|**Value**|**Meaning**|
| :-: | :-: |
|0|Success|
|Positive Values|Warnings|
|Negative Values|Errors|

||||
| :- | :- | :- |
||||

# **RFmxInstr\_SetAttributeF32**
int32 \_\_stdcall RFmxInstr\_SetAttributeF32 (niRFmxInstrHandle instrumentHandle, char selectorString[], int32 attributeID, float32 attrVal);
## **Purpose**
Sets the value of an RFmx 32-bit floating point number (float32) attribute.
## **Parameters**

|*Input*|||
| :- | :- | :- |
|Name|Type|Description|
|instrumentHandle|niRFmxInstrHandle|Identifies the instrument session. This parameter is obtained from the RFmxInstr_Initialize function or the RFmxInstr_InitializeFromNIRFSASessionArray function. |
|selectorString|char[]|Specifies the selector string for the attribute being read. Refer to the Selector String (C/CVI) topic for more information about configuring the selector string.|
|attributeID|int32|Pass the ID of an attribute.|
|attrVal|float32|Pass the value to which you want to set the attribute. |
## **Return Value**

|Name|Type|Description|
| :- | :- | :- |
|status|int32|Returns the status code of this operation. The status code either indicates success or describes an error or warning condition. Examine the status code from each call to an RFmx function to determine if an error has occurred.<br><br>To obtain a text description of the status code and additional information about the error condition, call the [RFmxInstr_GetError](javascript:LaunchMergedHelp\('rfmxinstr.chm', 'rfmxinstrcvi.chm', 'cviRFmxInstr_GetError.html'\)) function.<br><br>The general meaning of the status code is as follows:|

|**Value**|**Meaning**|
| :-: | :-: |
|0|Success|
|Positive Values|Warnings|
|Negative Values|Errors|

||||
| :- | :- | :- |
||||

# **RFmxInstr\_SetAttributeI8Array**
int32 \_\_stdcall RFmxInstr\_SetAttributeI8Array (niRFmxInstrHandle instrumentHandle, char selectorString[], int32 attributeID, int8 attrVal[], int32 arraySize);
## **Purpose**
Sets the value of an RFmx 8-bit integer (int8) attribute. You must provide a char array to serve as a buffer for the value. Pass the number of bytes in the buffer as the **arraySize** parameter. If you want to call this function just to get the required buffer size, you must pass 0 for **arraySize** and NULL for the **attrVal** buffer.

If the current value of the attribute, including the terminating NULL byte, is larger than the size you indicate in the **arraySize** parameter, the function copies buffer size - 1 bytes into the buffer, places an ASCII NULL byte at the end of the buffer, and returns the buffer size you must pass to get the entire value. For example, if the value is "123456" and the buffer size is 4, the function places "123" into the buffer and returns 7.
## **Parameters**

|*Input*|||
| :- | :- | :- |
|Name|Type|Description|
|instrumentHandle|niRFmxInstrHandle|Identifies the instrument session. This parameter is obtained from the RFmxInstr_Initialize function or the RFmxInstr_InitializeFromNIRFSASessionArray function. |
|selectorString|char[]|Specifies the selector string for the attribute being read. Refer to the Selector String (C/CVI) topic for more information about configuring the selector string.|
|attributeID|int32|Pass the ID of an attribute.|
|attrVal|int8[]|Pass the value to which you want to set the attribute. |
|arraySize|int32|Specifies the size of the array.|
## **Return Value**

|Name|Type|Description|
| :- | :- | :- |
|status|int32|Returns the status code of this operation. The status code either indicates success or describes an error or warning condition. Examine the status code from each call to an RFmx function to determine if an error has occurred.<br><br>To obtain a text description of the status code and additional information about the error condition, call the [RFmxInstr_GetError](javascript:LaunchMergedHelp\('rfmxinstr.chm', 'rfmxinstrcvi.chm', 'cviRFmxInstr_GetError.html'\)) function.<br><br>The general meaning of the status code is as follows:|

|**Value**|**Meaning**|
| :-: | :-: |
|0|Success|
|Positive Values|Warnings|
|Negative Values|Errors|

||||
| :- | :- | :- |
||||

# **RFmxInstr\_SetAttributeI32Array**
int32 \_\_stdcall RFmxInstr\_SetAttributeI32Array (niRFmxInstrHandle instrumentHandle, char selectorString[], int32 attributeID, int32 attrVal[], int32 arraySize);
## **Purpose**
Sets the value of an RFmx 32-bit integer (int32) attribute. You must provide a char array to serve as a buffer for the value. Pass the number of bytes in the buffer as the **arraySize** parameter. If you want to call this function just to get the required buffer size, you must pass 0 for **arraySize** and NULL for the **attrVal** buffer.

If the current value of the attribute, including the terminating NULL byte, is larger than the size you indicate in the **arraySize** parameter, the function copies buffer size - 1 bytes into the buffer, places an ASCII NULL byte at the end of the buffer, and returns the buffer size you must pass to get the entire value. For example, if the value is "123456" and the buffer size is 4, the function places "123" into the buffer and returns 7.
## **Parameters**

|*Input*|||
| :- | :- | :- |
|Name|Type|Description|
|instrumentHandle|niRFmxInstrHandle|Identifies the instrument session. This parameter is obtained from the RFmxInstr_Initialize function or the RFmxInstr_InitializeFromNIRFSASessionArray function. |
|selectorString|char[]|Specifies the selector string for the attribute being read. Refer to the Selector String (C/CVI) topic for more information about configuring the selector string.|
|attributeID|int32|Pass the ID of an attribute.|
|attrVal|int32[]|Pass the value to which you want to set the attribute. |
|arraySize|int32|Specifies the size of the array.|
## **Return Value**

|Name|Type|Description|
| :- | :- | :- |
|status|int32|Returns the status code of this operation. The status code either indicates success or describes an error or warning condition. Examine the status code from each call to an RFmx function to determine if an error has occurred.<br><br>To obtain a text description of the status code and additional information about the error condition, call the [RFmxInstr_GetError](javascript:LaunchMergedHelp\('rfmxinstr.chm', 'rfmxinstrcvi.chm', 'cviRFmxInstr_GetError.html'\)) function.<br><br>The general meaning of the status code is as follows:|

|**Value**|**Meaning**|
| :-: | :-: |
|0|Success|
|Positive Values|Warnings|
|Negative Values|Errors|

||||
| :- | :- | :- |
||||

# **RFmxInstr\_SetAttributeI64Array**
int32 \_\_stdcall RFmxInstr\_SetAttributeI64Array (niRFmxInstrHandle instrumentHandle, char selectorString[], int32 attributeID, int64 attrVal[], int32 arraySize);
## **Purpose**
Sets the value of an RFmx 64-bit integer (int64) attribute. You must provide a char array to serve as a buffer for the value. Pass the number of bytes in the buffer as the **arraySize** parameter. If you want to call this function just to get the required buffer size, you must pass 0 for **arraySize** and NULL for the **attrVal** buffer.

If the current value of the attribute, including the terminating NULL byte, is larger than the size you indicate in the **arraySize** parameter, the function copies buffer size - 1 bytes into the buffer, places an ASCII NULL byte at the end of the buffer, and returns the buffer size you must pass to get the entire value. For example, if the value is "123456" and the buffer size is 4, the function places "123" into the buffer and returns 7.
## **Parameters**

|*Input*|||
| :- | :- | :- |
|Name|Type|Description|
|instrumentHandle|niRFmxInstrHandle|Identifies the instrument session. This parameter is obtained from the RFmxInstr_Initialize function or the RFmxInstr_InitializeFromNIRFSASessionArray function. |
|selectorString|char[]|Specifies the selector string for the attribute being read. Refer to the Selector String (C/CVI) topic for more information about configuring the selector string.|
|attributeID|int32|Pass the ID of an attribute.|
|attrVal|int64[]|Pass the value to which you want to set the attribute. |
|arraySize|int32|Specifies the size of the array.|
## **Return Value**

|Name|Type|Description|
| :- | :- | :- |
|status|int32|Returns the status code of this operation. The status code either indicates success or describes an error or warning condition. Examine the status code from each call to an RFmx function to determine if an error has occurred.<br><br>To obtain a text description of the status code and additional information about the error condition, call the [RFmxInstr_GetError](javascript:LaunchMergedHelp\('rfmxinstr.chm', 'rfmxinstrcvi.chm', 'cviRFmxInstr_GetError.html'\)) function.<br><br>The general meaning of the status code is as follows:|

|**Value**|**Meaning**|
| :-: | :-: |
|0|Success|
|Positive Values|Warnings|
|Negative Values|Errors|

||||
| :- | :- | :- |
||||

# **RFmxInstr\_SetAttributeU8Array**
int32 \_\_stdcall RFmxInstr\_SetAttributeU8Array (niRFmxInstrHandle instrumentHandle, char selectorString[], int32 attributeID, uInt8 attrVal[], int32 arraySize);
## **Purpose**
Sets the value of an RFmx 8-bit unsigned integer (uInt8) attribute. You must provide a char array to serve as a buffer for the value. Pass the number of bytes in the buffer as the **arraySize** parameter. If you want to call this function just to get the required buffer size, you must pass 0 for **arraySize** and NULL for the **attrVal** buffer.

If the current value of the attribute, including the terminating NULL byte, is larger than the size you indicate in the **arraySize** parameter, the function copies buffer size - 1 bytes into the buffer, places an ASCII NULL byte at the end of the buffer, and returns the buffer size you must pass to get the entire value. For example, if the value is "123456" and the buffer size is 4, the function places "123" into the buffer and returns 7.
## **Parameters**

|*Input*|||
| :- | :- | :- |
|Name|Type|Description|
|instrumentHandle|niRFmxInstrHandle|Identifies the instrument session. This parameter is obtained from the RFmxInstr_Initialize function or the RFmxInstr_InitializeFromNIRFSASessionArray function. |
|selectorString|char[]|Specifies the selector string for the attribute being read. Refer to the Selector String (C/CVI) topic for more information about configuring the selector string.|
|attributeID|int32|Pass the ID of an attribute.|
|attrVal|uInt8[]|Pass the value to which you want to set the attribute. |
|arraySize|int32|Specifies the size of the array.|
## **Return Value**

|Name|Type|Description|
| :- | :- | :- |
|status|int32|Returns the status code of this operation. The status code either indicates success or describes an error or warning condition. Examine the status code from each call to an RFmx function to determine if an error has occurred.<br><br>To obtain a text description of the status code and additional information about the error condition, call the [RFmxInstr_GetError](javascript:LaunchMergedHelp\('rfmxinstr.chm', 'rfmxinstrcvi.chm', 'cviRFmxInstr_GetError.html'\)) function.<br><br>The general meaning of the status code is as follows:|

|**Value**|**Meaning**|
| :-: | :-: |
|0|Success|
|Positive Values|Warnings|
|Negative Values|Errors|

||||
| :- | :- | :- |
||||

# **RFmxInstr\_SetAttributeU32Array**
int32 \_\_stdcall RFmxInstr\_SetAttributeU32Array (niRFmxInstrHandle instrumentHandle, char selectorString[], int32 attributeID, uInt32 attrVal[], int32 arraySize);
## **Purpose**
Sets the value of an RFmx 32-bit unsigned integer (uInt32) attribute. You must provide a char array to serve as a buffer for the value. Pass the number of bytes in the buffer as the **arraySize** parameter. If you want to call this function just to get the required buffer size, you must pass 0 for **arraySize** and NULL for the **attrVal** buffer.

If the current value of the attribute, including the terminating NULL byte, is larger than the size you indicate in the **arraySize** parameter, the function copies buffer size - 1 bytes into the buffer, places an ASCII NULL byte at the end of the buffer, and returns the buffer size you must pass to get the entire value. For example, if the value is "123456" and the buffer size is 4, the function places "123" into the buffer and returns 7.
## **Parameters**

|*Input*|||
| :- | :- | :- |
|Name|Type|Description|
|instrumentHandle|niRFmxInstrHandle|Identifies the instrument session. This parameter is obtained from the RFmxInstr_Initialize function or the RFmxInstr_InitializeFromNIRFSASessionArray function. |
|selectorString|char[]|Specifies the selector string for the attribute being read. Refer to the Selector String (C/CVI) topic for more information about configuring the selector string.|
|attributeID|int32|Pass the ID of an attribute.|
|attrVal|uInt32[]|Pass the value to which you want to set the attribute. |
|arraySize|int32|Specifies the size of the array.|
## **Return Value**

|Name|Type|Description|
| :- | :- | :- |
|status|int32|Returns the status code of this operation. The status code either indicates success or describes an error or warning condition. Examine the status code from each call to an RFmx function to determine if an error has occurred.<br><br>To obtain a text description of the status code and additional information about the error condition, call the [RFmxInstr_GetError](javascript:LaunchMergedHelp\('rfmxinstr.chm', 'rfmxinstrcvi.chm', 'cviRFmxInstr_GetError.html'\)) function.<br><br>The general meaning of the status code is as follows:|

|**Value**|**Meaning**|
| :-: | :-: |
|0|Success|
|Positive Values|Warnings|
|Negative Values|Errors|

||||
| :- | :- | :- |
||||

# **RFmxInstr\_SetAttributeF32Array**
int32 \_\_stdcall RFmxInstr\_SetAttributeF32Array (niRFmxInstrHandle instrumentHandle, char selectorString[], int32 attributeID, float32 attrVal[], int32 arraySize);
## **Purpose**
Sets the value of an RFmx 32-bit floating point number (float32) attribute. You must provide a char array to serve as a buffer for the value. Pass the number of bytes in the buffer as the **arraySize** parameter. If you want to call this function just to get the required buffer size, you must pass 0 for **arraySize** and NULL for the **attrVal** buffer.

If the current value of the attribute, including the terminating NULL byte, is larger than the size you indicate in the **arraySize** parameter, the function copies buffer size - 1 bytes into the buffer, places an ASCII NULL byte at the end of the buffer, and returns the buffer size you must pass to get the entire value. For example, if the value is "123456" and the buffer size is 4, the function places "123" into the buffer and returns 7.
## **Parameters**

|*Input*|||
| :- | :- | :- |
|Name|Type|Description|
|instrumentHandle|niRFmxInstrHandle|Identifies the instrument session. This parameter is obtained from the RFmxInstr_Initialize function or the RFmxInstr_InitializeFromNIRFSASessionArray function. |
|selectorString|char[]|Specifies the selector string for the attribute being read. Refer to the Selector String (C/CVI) topic for more information about configuring the selector string.|
|attributeID|int32|Pass the ID of an attribute.|
|attrVal|float32[]|Pass the value to which you want to set the attribute. |
|arraySize|int32|Specifies the size of the array.|
## **Return Value**

|Name|Type|Description|
| :- | :- | :- |
|status|int32|Returns the status code of this operation. The status code either indicates success or describes an error or warning condition. Examine the status code from each call to an RFmx function to determine if an error has occurred.<br><br>To obtain a text description of the status code and additional information about the error condition, call the [RFmxInstr_GetError](javascript:LaunchMergedHelp\('rfmxinstr.chm', 'rfmxinstrcvi.chm', 'cviRFmxInstr_GetError.html'\)) function.<br><br>The general meaning of the status code is as follows:|

|**Value**|**Meaning**|
| :-: | :-: |
|0|Success|
|Positive Values|Warnings|
|Negative Values|Errors|

||||
| :- | :- | :- |
||||

# **RFmxInstr\_SetAttributeF64Array**
int32 \_\_stdcall RFmxInstr\_SetAttributeF64Array (niRFmxInstrHandle instrumentHandle, char selectorString[], int32 attributeID, float64 attrVal[], int32 arraySize);
## **Purpose**
Sets the value of an RFmx 64-bit floating point number (float64) attribute. You must provide a char array to serve as a buffer for the value. Pass the number of bytes in the buffer as the **arraySize** parameter. If you want to call this function just to get the required buffer size, you must pass 0 for **arraySize** and NULL for the **attrVal** buffer.

If the current value of the attribute, including the terminating NULL byte, is larger than the size you indicate in the **arraySize** parameter, the function copies buffer size - 1 bytes into the buffer, places an ASCII NULL byte at the end of the buffer, and returns the buffer size you must pass to get the entire value. For example, if the value is "123456" and the buffer size is 4, the function places "123" into the buffer and returns 7.
## **Parameters**

|*Input*|||
| :- | :- | :- |
|Name|Type|Description|
|instrumentHandle|niRFmxInstrHandle|Identifies the instrument session. This parameter is obtained from the RFmxInstr_Initialize function or the RFmxInstr_InitializeFromNIRFSASessionArray function. |
|selectorString|char[]|Specifies the selector string for the attribute being read. Refer to the Selector String (C/CVI) topic for more information about configuring the selector string.|
|attributeID|int32|Pass the ID of an attribute.|
|attrVal|float64[]|Pass the value to which you want to set the attribute. |
|arraySize|int32|Specifies the size of the array.|
## **Return Value**

|Name|Type|Description|
| :- | :- | :- |
|status|int32|Returns the status code of this operation. The status code either indicates success or describes an error or warning condition. Examine the status code from each call to an RFmx function to determine if an error has occurred.<br><br>To obtain a text description of the status code and additional information about the error condition, call the [RFmxInstr_GetError](javascript:LaunchMergedHelp\('rfmxinstr.chm', 'rfmxinstrcvi.chm', 'cviRFmxInstr_GetError.html'\)) function.<br><br>The general meaning of the status code is as follows:|

|**Value**|**Meaning**|
| :-: | :-: |
|0|Success|
|Positive Values|Warnings|
|Negative Values|Errors|

||||
| :- | :- | :- |
||||

# **RFmxInstr\_SetAttributeNIComplexSingleArray**
int32 \_\_stdcall RFmxInstr\_SetAttributeNIComplexSingleArray (niRFmxInstrHandle instrumentHandle, char selectorString[], int32 attributeID, NIComplexSingle attrVal[], int32 arraySize);
## **Purpose**
Sets the value of an RFmx NIComplexSingle attribute. You must provide a char array to serve as a buffer for the value. Pass the number of bytes in the buffer as the **arraySize** parameter. If you want to call this function just to get the required buffer size, you must pass 0 for **arraySize** and NULL for the **attrVal** buffer.

If the current value of the attribute, including the terminating NULL byte, is larger than the size you indicate in the **arraySize** parameter, the function copies buffer size - 1 bytes into the buffer, places an ASCII NULL byte at the end of the buffer, and returns the buffer size you must pass to get the entire value. For example, if the value is "123456" and the buffer size is 4, the function places "123" into the buffer and returns 7.
## **Parameters**

|*Input*|||
| :- | :- | :- |
|Name|Type|Description|
|instrumentHandle|niRFmxInstrHandle|Identifies the instrument session. This parameter is obtained from the RFmxInstr_Initialize function or the RFmxInstr_InitializeFromNIRFSASessionArray function. |
|selectorString|char[]|Specifies the selector string for the attribute being read. Refer to the Selector String (C/CVI) topic for more information about configuring the selector string.|
|attributeID|int32|Pass the ID of an attribute.|
|attrVal|NIComplexSingle[]|Pass the value to which you want to set the attribute. |
|arraySize|int32|Specifies the size of the array.|
## **Return Value**

|Name|Type|Description|
| :- | :- | :- |
|status|int32|Returns the status code of this operation. The status code either indicates success or describes an error or warning condition. Examine the status code from each call to an RFmx function to determine if an error has occurred.<br><br>To obtain a text description of the status code and additional information about the error condition, call the [RFmxInstr_GetError](javascript:LaunchMergedHelp\('rfmxinstr.chm', 'rfmxinstrcvi.chm', 'cviRFmxInstr_GetError.html'\)) function.<br><br>The general meaning of the status code is as follows:|

|**Value**|**Meaning**|
| :-: | :-: |
|0|Success|
|Positive Values|Warnings|
|Negative Values|Errors|

||||
| :- | :- | :- |
||||

# **RFmxInstr\_SetAttributeNIComplexDoubleArray**
int32 \_\_stdcall RFmxInstr\_SetAttributeNIComplexDoubleArray (niRFmxInstrHandle instrumentHandle, char selectorString[], int32 attributeID, NIComplexDouble attrVal[], int32 arraySize);
## **Purpose**
Sets the value of an RFmx NIComplexDouble attribute. You must provide a char array to serve as a buffer for the value. Pass the number of bytes in the buffer as the **arraySize** parameter. If you want to call this function just to get the required buffer size, you must pass 0 for **arraySize** and NULL for the **attrVal** buffer.

If the current value of the attribute, including the terminating NULL byte, is larger than the size you indicate in the **arraySize** parameter, the function copies buffer size - 1 bytes into the buffer, places an ASCII NULL byte at the end of the buffer, and returns the buffer size you must pass to get the entire value. For example, if the value is "123456" and the buffer size is 4, the function places "123" into the buffer and returns 7.
## **Parameters**

|*Input*|||
| :- | :- | :- |
|Name|Type|Description|
|instrumentHandle|niRFmxInstrHandle|Identifies the instrument session. This parameter is obtained from the RFmxInstr_Initialize function or the RFmxInstr_InitializeFromNIRFSASessionArray function. |
|selectorString|char[]|Specifies the selector string for the attribute being read. Refer to the Selector String (C/CVI) topic for more information about configuring the selector string.|
|attributeID|int32|Pass the ID of an attribute.|
|attrVal|NIComplexDouble[]|Pass the value to which you want to set the attribute. |
|arraySize|int32|Specifies the size of the array.|
## **Return Value**

|Name|Type|Description|
| :- | :- | :- |
|status|int32|Returns the status code of this operation. The status code either indicates success or describes an error or warning condition. Examine the status code from each call to an RFmx function to determine if an error has occurred.<br><br>To obtain a text description of the status code and additional information about the error condition, call the [RFmxInstr_GetError](javascript:LaunchMergedHelp\('rfmxinstr.chm', 'rfmxinstrcvi.chm', 'cviRFmxInstr_GetError.html'\)) function.<br><br>The general meaning of the status code is as follows:|

|**Value**|**Meaning**|
| :-: | :-: |
|0|Success|
|Positive Values|Warnings|
|Negative Values|Errors|

||||
| :- | :- | :- |
||||

# Get Attributes

# **RFmxInstr\_GetAttributeString**
int32 \_\_stdcall RFmxInstr\_GetAttributeString (niRFmxInstrHandle instrumentHandle, char selectorString[], int32 attributeID, int32 arraySize, char attrVal[]); 
## **Purpose**
Queries the value of an RFmx string attribute. You must provide a char array to serve as a buffer for the value. Pass the number of bytes in the buffer as the **arraySize** parameter. If you want to call this function just to get the required buffer size, you must pass 0 for **arraySize** and NULL for the **attrVal** buffer.

If the current value of the attribute, including the terminating NULL byte, is larger than the size you indicate in the **arraySize** parameter, the function copies buffer size - 1 bytes into the buffer, places an ASCII NULL byte at the end of the buffer, and returns the buffer size you must pass to get the entire value. For example, if the value is "123456" and the buffer size is 4, the function places "123" into the buffer and returns 7.
## **Parameters**

|*Input*|||
| :- | :- | :- |
|Name|Type|Description|
|instrumentHandle|niRFmxInstrHandle|Identifies the instrument session. This parameter is obtained from the RFmxInstr_Initialize function or the RFmxInstr_InitializeFromNIRFSASessionArray function. |
|selectorString|char[]|Specifies the selector string for the attribute being read. Refer to the Selector String (C/CVI) topic for more information about configuring the selector string.|
|attributeID|int32|Pass the ID of an attribute.|
|arraySize|int32|Specifies the size of the array. Pass the number of bytes in the char buffer you specify for the **attrVal** parameter. If you pass 0, you can pass NULL for the **attrVal** parameter. |
|*Output*|||
|Name|Type|Description|
|attrVal|char[]|Returns the current value of the attribute. This parameter must have at least as many bytes as indicated in the **arraySize** parameter. If you specify 0 for the **arraySize** parameter, you can pass NULL for this parameter. |
## **Return Value**

|Name|Type|Description|
| :- | :- | :- |
|statusOrRequiredSize|int32|Returns the status code of this operation. The status code either indicates success or describes an error or warning condition. Examine the status code from each call to an RFmx function to determine if an error has occurred.<br><br>When the **statusOrRequiredSize** return value returns the buffer size, the status code is not returned. <br><br>To obtain a text description of the status code and additional information about the error condition, call the [RFmxInstr_GetError](javascript:LaunchMergedHelp\('rfmxinstr.chm', 'rfmxinstrcvi.chm', 'cviRFmxInstr_GetError.html'\)) function.<br><br>The general meaning of the status code is as follows:|

|**Value**|**Meaning**|
| :-: | :-: |
|0|Success|
|Positive Values|Warnings|
|Negative Values|Errors|

||||
| :- | :- | :- |
||||

# **RFmxInstr\_GetAttributeI8**
int32 \_\_stdcall RFmxInstr\_GetAttributeI8 (niRFmxInstrHandle instrumentHandle, char selectorString[], int32 attributeID, int8 \*attrVal);
## **Purpose**
Queries the value of an RFmx 8-bit integer (int8) attribute.
## **Parameters**

|*Input*|||
| :- | :- | :- |
|Name|Type|Description|
|instrumentHandle|niRFmxInstrHandle|Identifies the instrument session. This parameter is obtained from the RFmxInstr_Initialize function or the RFmxInstr_InitializeFromNIRFSASessionArray function. |
|selectorString|char[]|Specifies the selector string for the attribute being set. Refer to the Selector String (C/CVI) topic for more information about configuring the selector string.|
|attributeID|int32|Pass the ID of an attribute.|
|*Output*|||
|Name|Type|Description|
|attrVal|int8\*|Returns the current value of the attribute.|
## **Return Value**

|Name|Type|Description|
| :- | :- | :- |
|status|int32|Returns the status code of this operation. The status code either indicates success or describes an error or warning condition. Examine the status code from each call to an RFmx function to determine if an error has occurred.<br><br>To obtain a text description of the status code and additional information about the error condition, call the [RFmxInstr_GetError](javascript:LaunchMergedHelp\('rfmxinstr.chm', 'rfmxinstrcvi.chm', 'cviRFmxInstr_GetError.html'\)) function.<br><br>The general meaning of the status code is as follows:|

|**Value**|**Meaning**|
| :-: | :-: |
|0|Success|
|Positive Values|Warnings|
|Negative Values|Errors|

||||
| :- | :- | :- |
||||

# **RFmxInstr\_GetAttributeU8**
int32 \_\_stdcall RFmxInstr\_GetAttributeU8 (niRFmxInstrHandle instrumentHandle, char selectorString[], int32 attributeID, uInt8 \*attrVal); 
## **Purpose**
Queries the value of an RFmx 8-bit unsigned integer (uInt8) attribute.
## **Parameters**

|*Input*|||
| :- | :- | :- |
|Name|Type|Description|
|instrumentHandle|niRFmxInstrHandle|Identifies the instrument session. This parameter is obtained from the RFmxInstr_Initialize function or the RFmxInstr_InitializeFromNIRFSASessionArray function. |
|selectorString|char[]|Specifies the selector string for the attribute being read. Refer to the Selector String (C/CVI) topic for more information about configuring the selector string.|
|attributeID|int32|Pass the ID of an attribute.|
|*Output*|||
|Name|Type|Description|
|attrVal|uInt8\*|Returns the current value of the attribute.|
## **Return Value**

|Name|Type|Description|
| :- | :- | :- |
|status|int32|Returns the status code of this operation. The status code either indicates success or describes an error or warning condition. Examine the status code from each call to an RFmx function to determine if an error has occurred.<br><br>To obtain a text description of the status code and additional information about the error condition, call the [RFmxInstr_GetError](javascript:LaunchMergedHelp\('rfmxinstr.chm', 'rfmxinstrcvi.chm', 'cviRFmxInstr_GetError.html'\)) function.<br><br>The general meaning of the status code is as follows:|

|**Value**|**Meaning**|
| :-: | :-: |
|0|Success|
|Positive Values|Warnings|
|Negative Values|Errors|

||||
| :- | :- | :- |
||||

# **RFmxInstr\_GetAttributeI16**
int32 \_\_stdcall RFmxInstr\_GetAttributeI16 (niRFmxInstrHandle instrumentHandle, char selectorString[], int32 attributeID, int16 \*attrVal);
## **Purpose**
Queries the value of an RFmx 16-bit integer (int16) attribute.
## **Parameters**

|*Input*|||
| :- | :- | :- |
|Name|Type|Description|
|instrumentHandle|niRFmxInstrHandle|Identifies the instrument session. This parameter is obtained from the RFmxInstr_Initialize function or the RFmxInstr_InitializeFromNIRFSASessionArray function. |
|selectorString|char[]|Specifies the selector string for the attribute being set. Refer to the Selector String (C/CVI) topic for more information about configuring the selector string.|
|attributeID|int32|Pass the ID of an attribute.|
|*Output*|||
|Name|Type|Description|
|attrVal|int16\*|Returns the current value of the attribute.|
## **Return Value**

|Name|Type|Description|
| :- | :- | :- |
|status|int32|Returns the status code of this operation. The status code either indicates success or describes an error or warning condition. Examine the status code from each call to an RFmx function to determine if an error has occurred.<br><br>To obtain a text description of the status code and additional information about the error condition, call the [RFmxInstr_GetError](javascript:LaunchMergedHelp\('rfmxinstr.chm', 'rfmxinstrcvi.chm', 'cviRFmxInstr_GetError.html'\)) function.<br><br>The general meaning of the status code is as follows:|

|**Value**|**Meaning**|
| :-: | :-: |
|0|Success|
|Positive Values|Warnings|
|Negative Values|Errors|

||||
| :- | :- | :- |
||||

# **RFmxInstr\_GetAttributeU16**
int32 \_\_stdcall RFmxInstr\_GetAttributeU16 (niRFmxInstrHandle instrumentHandle, char selectorString[], int32 attributeID, uInt16 \*attrVal);
## **Purpose**
Queries the value of an RFmx 16-bit unsigned integer (uInt16) attribute.
## **Parameters**

|*Input*|||
| :- | :- | :- |
|Name|Type|Description|
|instrumentHandle|niRFmxInstrHandle|Identifies the instrument session. This parameter is obtained from the RFmxInstr_Initialize function or the RFmxInstr_InitializeFromNIRFSASessionArray function. |
|selectorString|char[]|Specifies the selector string for the attribute being set. Refer to the Selector String (C/CVI) topic for more information about configuring the selector string.|
|attributeID|int32|Pass the ID of an attribute.|
|*Output*|||
|Name|Type|Description|
|attrVal|uInt16\*|Returns the current value of the attribute.|
## **Return Value**

|Name|Type|Description|
| :- | :- | :- |
|status|int32|Returns the status code of this operation. The status code either indicates success or describes an error or warning condition. Examine the status code from each call to an RFmx function to determine if an error has occurred.<br><br>To obtain a text description of the status code and additional information about the error condition, call the [RFmxInstr_GetError](javascript:LaunchMergedHelp\('rfmxinstr.chm', 'rfmxinstrcvi.chm', 'cviRFmxInstr_GetError.html'\)) function.<br><br>The general meaning of the status code is as follows:|

|**Value**|**Meaning**|
| :-: | :-: |
|0|Success|
|Positive Values|Warnings|
|Negative Values|Errors|

||||
| :- | :- | :- |
||||

# **RFmxInstr\_GetAttributeI32**
int32 \_\_stdcall RFmxInstr\_GetAttributeI32 (niRFmxInstrHandle instrumentHandle, char selectorString[], int32 attributeID, int32 \*attrVal); 
## **Purpose**
Queries the value of an RFmx 32-bit integer (int32) attribute.
## **Parameters**

|*Input*|||
| :- | :- | :- |
|Name|Type|Description|
|instrumentHandle|niRFmxInstrHandle|Identifies the instrument session. This parameter is obtained from the RFmxInstr_Initialize function or the RFmxInstr_InitializeFromNIRFSASessionArray function. |
|selectorString|char[]|Specifies the selector string for the attribute being read. Refer to the Selector String (C/CVI) topic for more information about configuring the selector string.|
|attributeID|int32|Pass the ID of an attribute.|
|*Output*|||
|Name|Type|Description|
|attrVal|int32\*|Returns the current value of the attribute.|
## **Return Value**

|Name|Type|Description|
| :- | :- | :- |
|status|int32|Returns the status code of this operation. The status code either indicates success or describes an error or warning condition. Examine the status code from each call to an RFmx function to determine if an error has occurred.<br><br>To obtain a text description of the status code and additional information about the error condition, call the [RFmxInstr_GetError](javascript:LaunchMergedHelp\('rfmxinstr.chm', 'rfmxinstrcvi.chm', 'cviRFmxInstr_GetError.html'\)) function.<br><br>The general meaning of the status code is as follows:|

|**Value**|**Meaning**|
| :-: | :-: |
|0|Success|
|Positive Values|Warnings|
|Negative Values|Errors|

||||
| :- | :- | :- |
||||

# **RFmxInstr\_GetAttributeU32**
int32 \_\_stdcall RFmxInstr\_GetAttributeU32 (niRFmxInstrHandle instrumentHandle, char selectorString[], int32 attributeID, uInt32 \*attrVal);
## **Purpose**
Queries the value of an RFmx 32-bit unsigned integer (uInt32) attribute.
## **Parameters**

|*Input*|||
| :- | :- | :- |
|Name|Type|Description|
|instrumentHandle|niRFmxInstrHandle|Identifies the instrument session. This parameter is obtained from the RFmxInstr_Initialize function or the RFmxInstr_InitializeFromNIRFSASessionArray function. |
|selectorString|char[]|Specifies the selector string for the attribute being set. Refer to the Selector String (C/CVI) topic for more information about configuring the selector string.|
|attributeID|int32|Pass the ID of an attribute.|
|*Output*|||
|Name|Type|Description|
|attrVal|uInt32\*|Returns the current value of the attribute.|
## **Return Value**

|Name|Type|Description|
| :- | :- | :- |
|status|int32|Returns the status code of this operation. The status code either indicates success or describes an error or warning condition. Examine the status code from each call to an RFmx function to determine if an error has occurred.<br><br>To obtain a text description of the status code and additional information about the error condition, call the [RFmxInstr_GetError](javascript:LaunchMergedHelp\('rfmxinstr.chm', 'rfmxinstrcvi.chm', 'cviRFmxInstr_GetError.html'\)) function.<br><br>The general meaning of the status code is as follows:|

|**Value**|**Meaning**|
| :-: | :-: |
|0|Success|
|Positive Values|Warnings|
|Negative Values|Errors|

||||
| :- | :- | :- |
||||

# **RFmxInstr\_GetAttributeI64**
int32 \_\_stdcall RFmxInstr\_GetAttributeI64 (niRFmxInstrHandle instrumentHandle, char selectorString[], int32 attributeID, int64 \*attrVal);
## **Purpose**
Queries the value of an RFmx 64-bit integer (int64) attribute.
## **Parameters**

|*Input*|||
| :- | :- | :- |
|Name|Type|Description|
|instrumentHandle|niRFmxInstrHandle|Identifies the instrument session. This parameter is obtained from the RFmxInstr_Initialize function or the RFmxInstr_InitializeFromNIRFSASessionArray function. |
|selectorString|char[]|Specifies the selector string for the attribute being set. Refer to the Selector String (C/CVI) topic for more information about configuring the selector string.|
|attributeID|int32|Pass the ID of an attribute.|
|*Output*|||
|Name|Type|Description|
|attrVal|int64\*|Returns the current value of the attribute.|
## **Return Value**

|Name|Type|Description|
| :- | :- | :- |
|status|int32|Returns the status code of this operation. The status code either indicates success or describes an error or warning condition. Examine the status code from each call to an RFmx function to determine if an error has occurred.<br><br>To obtain a text description of the status code and additional information about the error condition, call the [RFmxInstr_GetError](javascript:LaunchMergedHelp\('rfmxinstr.chm', 'rfmxinstrcvi.chm', 'cviRFmxInstr_GetError.html'\)) function.<br><br>The general meaning of the status code is as follows:|

|**Value**|**Meaning**|
| :-: | :-: |
|0|Success|
|Positive Values|Warnings|
|Negative Values|Errors|

||||
| :- | :- | :- |
||||

# **RFmxInstr\_GetAttributeF64**
int32 \_\_stdcall RFmxInstr\_GetAttributeF64 (niRFmxInstrHandle instrumentHandle, char selectorString[], int32 attributeID, float64 \*attrVal); 
## **Purpose**
Queries the value of an RFmx 64-bit floating point number (float64) attribute.
## **Parameters**

|*Input*|||
| :- | :- | :- |
|Name|Type|Description|
|instrumentHandle|niRFmxInstrHandle|Identifies the instrument session. This parameter is obtained from the RFmxInstr_Initialize function or the RFmxInstr_InitializeFromNIRFSASessionArray function. |
|selectorString|char[]|Specifies the selector string for the attribute being read. Refer to the Selector String (C/CVI) topic for more information about configuring the selector string.|
|attributeID|int32|Pass the ID of an attribute.|
|*Output*|||
|Name|Type|Description|
|attrVal|float64\*|Returns the current value of the attribute.|
## **Return Value**

|Name|Type|Description|
| :- | :- | :- |
|status|int32|Returns the status code of this operation. The status code either indicates success or describes an error or warning condition. Examine the status code from each call to an RFmx function to determine if an error has occurred.<br><br>To obtain a text description of the status code and additional information about the error condition, call the [RFmxInstr_GetError](javascript:LaunchMergedHelp\('rfmxinstr.chm', 'rfmxinstrcvi.chm', 'cviRFmxInstr_GetError.html'\)) function.<br><br>The general meaning of the status code is as follows:|

|**Value**|**Meaning**|
| :-: | :-: |
|0|Success|
|Positive Values|Warnings|
|Negative Values|Errors|

||||
| :- | :- | :- |
||||

# **RFmxInstr\_GetAttributeF32**
int32 \_\_stdcall RFmxInstr\_GetAttributeF32 (niRFmxInstrHandle instrumentHandle, char selectorString[], int32 attributeID, float32 \*attrVal);
## **Purpose**
Queries the value of an RFmx 32-bit floating point number (float32) attribute.
## **Parameters**

|*Input*|||
| :- | :- | :- |
|Name|Type|Description|
|instrumentHandle|niRFmxInstrHandle|Identifies the instrument session. This parameter is obtained from the RFmxInstr_Initialize function or the RFmxInstr_InitializeFromNIRFSASessionArray function. |
|selectorString|char[]|Specifies the selector string for the attribute being set. Refer to the Selector String (C/CVI) topic for more information about configuring the selector string.|
|attributeID|int32|Pass the ID of an attribute.|
|*Output*|||
|Name|Type|Description|
|attrVal|float32\*|Returns the current value of the attribute.|
## **Return Value**

|Name|Type|Description|
| :- | :- | :- |
|status|int32|Returns the status code of this operation. The status code either indicates success or describes an error or warning condition. Examine the status code from each call to an RFmx function to determine if an error has occurred.<br><br>To obtain a text description of the status code and additional information about the error condition, call the [RFmxInstr_GetError](javascript:LaunchMergedHelp\('rfmxinstr.chm', 'rfmxinstrcvi.chm', 'cviRFmxInstr_GetError.html'\)) function.<br><br>The general meaning of the status code is as follows:|

|**Value**|**Meaning**|
| :-: | :-: |
|0|Success|
|Positive Values|Warnings|
|Negative Values|Errors|

||||
| :- | :- | :- |
||||

# **RFmxInstr\_GetAttributeI8Array**
int32 \_\_stdcall RFmxInstr\_GetAttributeI8Array (niRFmxInstrHandle instrumentHandle, char selectorString[], int32 attributeID, int8 attrVal[], int32 arraySize, int32 \*actualArraySize);
## **Purpose**
Queries the value of an RFmx 8-bit integer (int8) attribute. You must provide a char array to serve as a buffer for the value. Pass the number of bytes in the buffer as the **arraySize** parameter. If you want to call this function just to get the required buffer size, you must pass 0 for **arraySize** and NULL for the **attrVal** buffer.

If the current value of the attribute, including the terminating NULL byte, is larger than the size you indicate in the **arraySize** parameter, the function copies buffer size - 1 bytes into the buffer, places an ASCII NULL byte at the end of the buffer, and returns the buffer size you must pass to get the entire value. For example, if the value is "123456" and the buffer size is 4, the function places "123" into the buffer and returns 7.
## **Parameters**

|*Input*|||
| :- | :- | :- |
|Name|Type|Description|
|instrumentHandle|niRFmxInstrHandle|Identifies the instrument session. This parameter is obtained from the RFmxInstr_Initialize function or the RFmxInstr_InitializeFromNIRFSASessionArray function. |
|selectorString|char[]|Specifies the selector string for the attribute being set. Refer to the Selector String (C/CVI) topic for more information about configuring the selector string.|
|attributeID|int32|Pass the ID of an attribute.|
|arraySize|int32|Specifies the size of the array. Set the **arraySize** parameter to 0 to get the size of all the arrays in the **actualArraySize** parameter.|
|*Output*|||
|Name|Type|Description|
|attrVal|int8[]|Returns the current value of the attribute.|
|actualArraySize|int32\*|Returns the actual size of the array. If you set the **arraySize** parameter to 0, it returns the required array size.|
## **Return Value**

|Name|Type|Description|
| :- | :- | :- |
|status|int32|Returns the status code of this operation. The status code either indicates success or describes an error or warning condition. Examine the status code from each call to an RFmx function to determine if an error has occurred.<br><br>To obtain a text description of the status code and additional information about the error condition, call the [RFmxInstr_GetError](javascript:LaunchMergedHelp\('rfmxinstr.chm', 'rfmxinstrcvi.chm', 'cviRFmxInstr_GetError.html'\)) function.<br><br>The general meaning of the status code is as follows:|

|**Value**|**Meaning**|
| :-: | :-: |
|0|Success|
|Positive Values|Warnings|
|Negative Values|Errors|

||||
| :- | :- | :- |
||||

# **RFmxInstr\_GetAttributeI32Array**
int32 \_\_stdcall RFmxInstr\_GetAttributeI32Array (niRFmxInstrHandle instrumentHandle, char selectorString[], int32 attributeID, int32 attrVal[], int32 arraySize, int32 \*actualArraySize);
## **Purpose**
Queries the value of an RFmx 32-bit integer (int32) attribute. You must provide a char array to serve as a buffer for the value. Pass the number of bytes in the buffer as the **arraySize** parameter. If you want to call this function just to get the required buffer size, you must pass 0 for **arraySize** and NULL for the **attrVal** buffer.

If the current value of the attribute, including the terminating NULL byte, is larger than the size you indicate in the **arraySize** parameter, the function copies buffer size - 1 bytes into the buffer, places an ASCII NULL byte at the end of the buffer, and returns the buffer size you must pass to get the entire value. For example, if the value is "123456" and the buffer size is 4, the function places "123" into the buffer and returns 7.
## **Parameters**

|*Input*|||
| :- | :- | :- |
|Name|Type|Description|
|instrumentHandle|niRFmxInstrHandle|Identifies the instrument session. This parameter is obtained from the RFmxInstr_Initialize function or the RFmxInstr_InitializeFromNIRFSASessionArray function. |
|selectorString|char[]|Specifies the selector string for the attribute being set. Refer to the Selector String (C/CVI) topic for more information about configuring the selector string.|
|attributeID|int32|Pass the ID of an attribute.|
|arraySize|int32|Specifies the size of the array. Set the **arraySize** parameter to 0 to get the size of all the arrays in the **actualArraySize** parameter.|
|*Output*|||
|Name|Type|Description|
|attrVal|int32[]|Returns the current value of the attribute.|
|actualArraySize|int32\*|Returns the actual size of the array, if you pass NULL to all output array parameters, and set the **arraySize** parameter to 0.|
## **Return Value**

|Name|Type|Description|
| :- | :- | :- |
|status|int32|Returns the status code of this operation. The status code either indicates success or describes an error or warning condition. Examine the status code from each call to an RFmx function to determine if an error has occurred.<br><br>To obtain a text description of the status code and additional information about the error condition, call the [RFmxInstr_GetError](javascript:LaunchMergedHelp\('rfmxinstr.chm', 'rfmxinstrcvi.chm', 'cviRFmxInstr_GetError.html'\)) function.<br><br>The general meaning of the status code is as follows:|

|**Value**|**Meaning**|
| :-: | :-: |
|0|Success|
|Positive Values|Warnings|
|Negative Values|Errors|

||||
| :- | :- | :- |
||||

# **RFmxInstr\_GetAttributeI64Array**
int32 \_\_stdcall RFmxInstr\_GetAttributeI64Array (niRFmxInstrHandle instrumentHandle, char selectorString[], int32 attributeID, int64 attrVal[], int32 arraySize, int32 \*actualArraySize);
## **Purpose**
Queries the value of an RFmx 64-bit integer (int64) attribute. You must provide a char array to serve as a buffer for the value. Pass the number of bytes in the buffer as the **arraySize** parameter. If you want to call this function just to get the required buffer size, you must pass 0 for **arraySize** and NULL for the **attrVal** buffer.

If the current value of the attribute, including the terminating NULL byte, is larger than the size you indicate in the **arraySize** parameter, the function copies buffer size - 1 bytes into the buffer, places an ASCII NULL byte at the end of the buffer, and returns the buffer size you must pass to get the entire value. For example, if the value is "123456" and the buffer size is 4, the function places "123" into the buffer and returns 7.
## **Parameters**

|*Input*|||
| :- | :- | :- |
|Name|Type|Description|
|instrumentHandle|niRFmxInstrHandle|Identifies the instrument session. This parameter is obtained from the RFmxInstr_Initialize function or the RFmxInstr_InitializeFromNIRFSASessionArray function. |
|selectorString|char[]|Specifies the selector string for the attribute being set. Refer to the Selector String (C/CVI) topic for more information about configuring the selector string.|
|attributeID|int32|Pass the ID of an attribute.|
|arraySize|int32|Specifies the size of the array. Set the **arraySize** parameter to 0 to get the size of all the arrays in the **actualArraySize** parameter.|
|*Output*|||
|Name|Type|Description|
|attrVal|int64[]|Returns the current value of the attribute.|
|actualArraySize|int32\*|Returns the actual size of the array, if you pass NULL to all output array parameters, and set the **arraySize** parameter to 0.|
## **Return Value**

|Name|Type|Description|
| :- | :- | :- |
|status|int32|Returns the status code of this operation. The status code either indicates success or describes an error or warning condition. Examine the status code from each call to an RFmx function to determine if an error has occurred.<br><br>To obtain a text description of the status code and additional information about the error condition, call the [RFmxInstr_GetError](javascript:LaunchMergedHelp\('rfmxinstr.chm', 'rfmxinstrcvi.chm', 'cviRFmxInstr_GetError.html'\)) function.<br><br>The general meaning of the status code is as follows:|

|**Value**|**Meaning**|
| :-: | :-: |
|0|Success|
|Positive Values|Warnings|
|Negative Values|Errors|

||||
| :- | :- | :- |
||||

# **RFmxInstr\_GetAttributeU8Array**
int32 \_\_stdcall RFmxInstr\_GetAttributeU8Array (niRFmxInstrHandle instrumentHandle, char selectorString[], int32 attributeID, uInt8 attrVal[], int32 arraySize, int32 \*actualArraySize);
## **Purpose**
Queries the value of an RFmx 8-bit unsigned integer (uInt8) attribute. You must provide a char array to serve as a buffer for the value. Pass the number of bytes in the buffer as the **arraySize** parameter. If you want to call this function just to get the required buffer size, you must pass 0 for **arraySize** and NULL for the **attrVal** buffer.

If the current value of the attribute, including the terminating NULL byte, is larger than the size you indicate in the **arraySize** parameter, the function copies buffer size - 1 bytes into the buffer, places an ASCII NULL byte at the end of the buffer, and returns the buffer size you must pass to get the entire value. For example, if the value is "123456" and the buffer size is 4, the function places "123" into the buffer and returns 7.
## **Parameters**

|*Input*|||
| :- | :- | :- |
|Name|Type|Description|
|instrumentHandle|niRFmxInstrHandle|Identifies the instrument session. This parameter is obtained from the RFmxInstr_Initialize function or the RFmxInstr_InitializeFromNIRFSASessionArray function. |
|selectorString|char[]|Specifies the selector string for the attribute being set. Refer to the Selector String (C/CVI) topic for more information about configuring the selector string.|
|attributeID|int32|Pass the ID of an attribute.|
|arraySize|int32|Specifies the size of the array. Set the **arraySize** parameter to 0 to get the size of all the arrays in the **actualArraySize** parameter.|
|*Output*|||
|Name|Type|Description|
|attrVal|uInt8[]|Returns the current value of the attribute.|
|actualArraySize|int32\*|Returns the actual size of the array, if you pass NULL to all output array parameters, and set the **arraySize** parameter to 0.|
## **Return Value**

|Name|Type|Description|
| :- | :- | :- |
|status|int32|Returns the status code of this operation. The status code either indicates success or describes an error or warning condition. Examine the status code from each call to an RFmx function to determine if an error has occurred.<br><br>To obtain a text description of the status code and additional information about the error condition, call the [RFmxInstr_GetError](javascript:LaunchMergedHelp\('rfmxinstr.chm', 'rfmxinstrcvi.chm', 'cviRFmxInstr_GetError.html'\)) function.<br><br>The general meaning of the status code is as follows:|

|**Value**|**Meaning**|
| :-: | :-: |
|0|Success|
|Positive Values|Warnings|
|Negative Values|Errors|

||||
| :- | :- | :- |
||||

# **RFmxInstr\_GetAttributeU32Array**
int32 \_\_stdcall RFmxInstr\_GetAttributeU32Array (niRFmxInstrHandle instrumentHandle, char selectorString[], int32 attributeID, uInt32 attrVal[], int32 arraySize, int32 \*actualArraySize);
## **Purpose**
Queries the value of an RFmx 32-bit unsigned integer (uInt32) attribute. You must provide a char array to serve as a buffer for the value. Pass the number of bytes in the buffer as the **arraySize** parameter. If you want to call this function just to get the required buffer size, you must pass 0 for **arraySize** and NULL for the **attrVal** buffer.

If the current value of the attribute, including the terminating NULL byte, is larger than the size you indicate in the **arraySize** parameter, the function copies buffer size - 1 bytes into the buffer, places an ASCII NULL byte at the end of the buffer, and returns the buffer size you must pass to get the entire value. For example, if the value is "123456" and the buffer size is 4, the function places "123" into the buffer and returns 7.
## **Parameters**

|*Input*|||
| :- | :- | :- |
|Name|Type|Description|
|instrumentHandle|niRFmxInstrHandle|Identifies the instrument session. This parameter is obtained from the RFmxInstr_Initialize function or the RFmxInstr_InitializeFromNIRFSASessionArray function. |
|selectorString|char[]|Specifies the selector string for the attribute being set. Refer to the Selector String (C/CVI) topic for more information about configuring the selector string.|
|attributeID|int32|Pass the ID of an attribute.|
|arraySize|int32|Specifies the size of the array. Set the **arraySize** parameter to 0 to get the size of all the arrays in the **actualArraySize** parameter.|
|*Output*|||
|Name|Type|Description|
|attrVal|uInt32[]|Returns the current value of the attribute.|
|actualArraySize|int32\*|Returns the actual size of the array, if you pass NULL to all output array parameters, and set the **arraySize** parameter to 0.|
## **Return Value**

|Name|Type|Description|
| :- | :- | :- |
|status|int32|Returns the status code of this operation. The status code either indicates success or describes an error or warning condition. Examine the status code from each call to an RFmx function to determine if an error has occurred.<br><br>To obtain a text description of the status code and additional information about the error condition, call the [RFmxInstr_GetError](javascript:LaunchMergedHelp\('rfmxinstr.chm', 'rfmxinstrcvi.chm', 'cviRFmxInstr_GetError.html'\)) function.<br><br>The general meaning of the status code is as follows:|

|**Value**|**Meaning**|
| :-: | :-: |
|0|Success|
|Positive Values|Warnings|
|Negative Values|Errors|

||||
| :- | :- | :- |
||||

# **RFmxInstr\_GetAttributeF32Array**
int32 \_\_stdcall RFmxInstr\_GetAttributeF32Array (niRFmxInstrHandle instrumentHandle, char selectorString[], int32 attributeID, float32 attrVal[], int32 arraySize, int32 \*actualArraySize);
## **Purpose**
Queries the value of an RFmx 32-bit floating point number (float32) attribute. You must provide a char array to serve as a buffer for the value. Pass the number of bytes in the buffer as the **arraySize** parameter. If you want to call this function just to get the required buffer size, you must pass 0 for **arraySize** and NULL for the **attrVal** buffer.

If the current value of the attribute, including the terminating NULL byte, is larger than the size you indicate in the **arraySize** parameter, the function copies buffer size - 1 bytes into the buffer, places an ASCII NULL byte at the end of the buffer, and returns the buffer size you must pass to get the entire value. For example, if the value is "123456" and the buffer size is 4, the function places "123" into the buffer and returns 7.
## **Parameters**

|*Input*|||
| :- | :- | :- |
|Name|Type|Description|
|instrumentHandle|niRFmxInstrHandle|Identifies the instrument session. This parameter is obtained from the RFmxInstr_Initialize function or the RFmxInstr_InitializeFromNIRFSASessionArray function. |
|selectorString|char[]|Specifies the selector string for the attribute being set. Refer to the Selector String (C/CVI) topic for more information about configuring the selector string.|
|attributeID|int32|Pass the ID of an attribute.|
|arraySize|int32|Specifies the size of the array. Set the **arraySize** parameter to 0 to get the size of all the arrays in the **actualArraySize** parameter.|
|*Output*|||
|Name|Type|Description|
|attrVal|float32[]|Returns the current value of the attribute.|
|actualArraySize|int32\*|Returns the actual size of the array, if you pass NULL to all output array parameters, and set the **arraySize** parameter to 0.|
## **Return Value**

|Name|Type|Description|
| :- | :- | :- |
|status|int32|Returns the status code of this operation. The status code either indicates success or describes an error or warning condition. Examine the status code from each call to an RFmx function to determine if an error has occurred.<br><br>To obtain a text description of the status code and additional information about the error condition, call the [RFmxInstr_GetError](javascript:LaunchMergedHelp\('rfmxinstr.chm', 'rfmxinstrcvi.chm', 'cviRFmxInstr_GetError.html'\)) function.<br><br>The general meaning of the status code is as follows:|

|**Value**|**Meaning**|
| :-: | :-: |
|0|Success|
|Positive Values|Warnings|
|Negative Values|Errors|

||||
| :- | :- | :- |
||||

# **RFmxInstr\_GetAttributeF64Array**
int32 \_\_stdcall RFmxInstr\_GetAttributeF64Array (niRFmxInstrHandle instrumentHandle, char selectorString[], int32 attributeID, float64 attrVal[], int32 arraySize, int32 \*actualArraySize);
## **Purpose**
Queries the value of an RFmx 64-bit floating point number (float64) attribute. You must provide a char array to serve as a buffer for the value. Pass the number of bytes in the buffer as the **arraySize** parameter. If you want to call this function just to get the required buffer size, you must pass 0 for **arraySize** and NULL for the **attrVal** buffer.

If the current value of the attribute, including the terminating NULL byte, is larger than the size you indicate in the **arraySize** parameter, the function copies buffer size - 1 bytes into the buffer, places an ASCII NULL byte at the end of the buffer, and returns the buffer size you must pass to get the entire value. For example, if the value is "123456" and the buffer size is 4, the function places "123" into the buffer and returns 7.
## **Parameters**

|*Input*|||
| :- | :- | :- |
|Name|Type|Description|
|instrumentHandle|niRFmxInstrHandle|Identifies the instrument session. This parameter is obtained from the RFmxInstr_Initialize function or the RFmxInstr_InitializeFromNIRFSASessionArray function. |
|selectorString|char[]|Specifies the selector string for the attribute being set. Refer to the Selector String (C/CVI) topic for more information about configuring the selector string.|
|attributeID|int32|Pass the ID of an attribute.|
|arraySize|int32|Specifies the size of the array. Set the **arraySize** parameter to 0 to get the size of all the arrays in the **actualArraySize** parameter.|
|*Output*|||
|Name|Type|Description|
|attrVal|float64[]|Returns the current value of the attribute.|
|actualArraySize|int32\*|Returns the actual size of the array, if you pass NULL to all output array parameters, and set the **arraySize** parameter to 0.|
## **Return Value**

|Name|Type|Description|
| :- | :- | :- |
|status|int32|Returns the status code of this operation. The status code either indicates success or describes an error or warning condition. Examine the status code from each call to an RFmx function to determine if an error has occurred.<br><br>To obtain a text description of the status code and additional information about the error condition, call the [RFmxInstr_GetError](javascript:LaunchMergedHelp\('rfmxinstr.chm', 'rfmxinstrcvi.chm', 'cviRFmxInstr_GetError.html'\)) function.<br><br>The general meaning of the status code is as follows:|

|**Value**|**Meaning**|
| :-: | :-: |
|0|Success|
|Positive Values|Warnings|
|Negative Values|Errors|

||||
| :- | :- | :- |
||||

# **RFmxInstr\_GetAttributeNIComplexSingleArray**
int32 \_\_stdcall RFmxInstr\_GetAttributeNIComplexSingleArray (niRFmxInstrHandle instrumentHandle, char selectorString[], int32 attributeID, NIComplexSingle attrVal[], int32 arraySize, int32 \*actualArraySize);
## **Purpose**
Queries the value of an RFmx NIComplexSingle attribute. You must provide a char array to serve as a buffer for the value. Pass the number of bytes in the buffer as the **arraySize** parameter. If you want to call this function just to get the required buffer size, you must pass 0 for **arraySize** and NULL for the **attrVal** buffer.

If the current value of the attribute, including the terminating NULL byte, is larger than the size you indicate in the **arraySize** parameter, the function copies buffer size - 1 bytes into the buffer, places an ASCII NULL byte at the end of the buffer, and returns the buffer size you must pass to get the entire value. For example, if the value is "123456" and the buffer size is 4, the function places "123" into the buffer and returns 7.
## **Parameters**

|*Input*|||
| :- | :- | :- |
|Name|Type|Description|
|instrumentHandle|niRFmxInstrHandle|Identifies the instrument session. This parameter is obtained from the RFmxInstr_Initialize function or the RFmxInstr_InitializeFromNIRFSASessionArray function. |
|selectorString|char[]|Specifies the selector string for the attribute being set. Refer to the Selector String (C/CVI) topic for more information about configuring the selector string.|
|attributeID|int32|Pass the ID of an attribute.|
|arraySize|int32|Specifies the size of the array. Set the **arraySize** parameter to 0 to get the size of all the arrays in the **actualArraySize** parameter.|
|*Output*|||
|Name|Type|Description|
|attrVal|NIComplexSingle[]|Returns the current value of the attribute.|
|actualArraySize|int32\*|Returns the actual size of the array, if you pass NULL to all output array parameters, and set the **arraySize** parameter to 0.|
## **Return Value**

|Name|Type|Description|
| :- | :- | :- |
|status|int32|Returns the status code of this operation. The status code either indicates success or describes an error or warning condition. Examine the status code from each call to an RFmx function to determine if an error has occurred.<br><br>To obtain a text description of the status code and additional information about the error condition, call the [RFmxInstr_GetError](javascript:LaunchMergedHelp\('rfmxinstr.chm', 'rfmxinstrcvi.chm', 'cviRFmxInstr_GetError.html'\)) function.<br><br>The general meaning of the status code is as follows:|

|**Value**|**Meaning**|
| :-: | :-: |
|0|Success|
|Positive Values|Warnings|
|Negative Values|Errors|

||||
| :- | :- | :- |
||||

# **RFmxInstr\_GetAttributeNIComplexDoubleArray**
int32 \_\_stdcall RFmxInstr\_GetAttributeNIComplexDoubleArray (niRFmxInstrHandle instrumentHandle, char selectorString[], int32 attributeID, NIComplexDouble attrVal[], int32 arraySize, int32 \*actualArraySize);
## **Purpose**
Queries the value of an RFmx NIComplexDouble attribute. You must provide a char array to serve as a buffer for the value. Pass the number of bytes in the buffer as the **arraySize** parameter. If you want to call this function just to get the required buffer size, you must pass 0 for **arraySize** and NULL for the **attrVal** buffer.

If the current value of the attribute, including the terminating NULL byte, is larger than the size you indicate in the **arraySize** parameter, the function copies buffer size - 1 bytes into the buffer, places an ASCII NULL byte at the end of the buffer, and returns the buffer size you must pass to get the entire value. For example, if the value is "123456" and the buffer size is 4, the function places "123" into the buffer and returns 7.
## **Parameters**

|*Input*|||
| :- | :- | :- |
|Name|Type|Description|
|instrumentHandle|niRFmxInstrHandle|Identifies the instrument session. This parameter is obtained from the RFmxInstr_Initialize function or the RFmxInstr_InitializeFromNIRFSASessionArray function. |
|selectorString|char[]|Specifies the selector string for the attribute being set. Refer to the Selector String (C/CVI) topic for more information about configuring the selector string.|
|attributeID|int32|Pass the ID of an attribute.|
|arraySize|int32|Specifies the size of the array. Set the **arraySize** parameter to 0 to get the size of all the arrays in the **actualArraySize** parameter.|
|*Output*|||
|Name|Type|Description|
|attrVal|NIComplexDouble[]|Returns the current value of the attribute.|
|actualArraySize|int32\*|Returns the actual size of the array, if you pass NULL to all output array parameters, and set the **arraySize** parameter to 0.|
## **Return Value**

|Name|Type|Description|
| :- | :- | :- |
|status|int32|Returns the status code of this operation. The status code either indicates success or describes an error or warning condition. Examine the status code from each call to an RFmx function to determine if an error has occurred.<br><br>To obtain a text description of the status code and additional information about the error condition, call the [RFmxInstr_GetError](javascript:LaunchMergedHelp\('rfmxinstr.chm', 'rfmxinstrcvi.chm', 'cviRFmxInstr_GetError.html'\)) function.<br><br>The general meaning of the status code is as follows:|

|**Value**|**Meaning**|
| :-: | :-: |
|0|Success|
|Positive Values|Warnings|
|Negative Values|Errors|

||||
| :- | :- | :- |
||||

# **RFmxInstr\_Close**
int32 \_\_stdcall RFmxInstr\_Close (niRFmxInstrHandle instrumentHandle, int32 forceDestroy);
## **Purpose**
Closes the RFmx session.
## **Parameters**

|*Input*|||
| :- | :- | :- |
|Name|Type|Description|
|instrumentHandle|niRFmxInstrHandle|Identifies the instrument session. This parameter is obtained from the RFmxInstr_Initialize function or the RFmxInstr_InitializeFromNIRFSASessionArray function. |
|forceDestroy|int32|Indicates whether to forcefully destroy the RFmx session.|

|RFMXInstr\_VAL\_FALSE (0)|Destroys the RFmx session only if you call the RFmxInstr\_Close function a number of times equal to the number of times you obtained a reference to the RFmx session.|
| :- | :- |
|RFMXInstr\_VAL\_TRUE (1)|Forcefully destroys the RFmx session. You do not have to call the RFmxInstr\_Close function multiple times. Destroying the RFmx session invalidates all references to the session.|

||||
| :- | :- | :- |
## **Return Value**

|Name|Type|Description|
| :- | :- | :- |
|status|int32|Returns the status code of this operation. The status code either indicates success or describes an error or warning condition. Examine the status code from each call to an RFmx function to determine if an error has occurred.<br><br>To obtain a text description of the status code and additional information about the error condition, call the [RFmxInstr_GetError](javascript:LaunchMergedHelp\('rfmxinstr.chm', 'rfmxinstrcvi.chm', 'cviRFmxInstr_GetError.html'\)) function.<br><br>The general meaning of the status code is as follows:|

|**Value**|**Meaning**|
| :-: | :-: |
|0|Success|
|Positive Values|Warnings|
|Negative Values|Errors|

||||
| :- | :- | :- |
||||

# Utility

# **RFmxInstr\_WaitForAcquisitionComplete**
int32 \_\_stdcall RFmxInstr\_WaitForAcquisitionComplete (niRFmxInstrHandle instrumentHandle, float64 timeout);
## **Purpose**
Waits and blocks the data flow until the acquisition is complete. This function is typically called after a specific initiate function.
## **Parameters**

|*Input*|||
| :- | :- | :- |
|Name|Type|Description|
|instrumentHandle|niRFmxInstrHandle|Identifies the instrument session. This parameter is obtained from the RFmxInstr_Initialize function or the RFmxInstr_InitializeFromNIRFSASessionArray function. |
|timeout|float64|Specifies the time to wait for an ongoing acquisition to complete before returning a timeout error. A value of -1 specifies that the function waits indefinitely for acquisition to complete. This value is expressed in seconds.|
## **Return Value**

|Name|Type|Description|
| :- | :- | :- |
|status|int32|Returns the status code of this operation. The status code either indicates success or describes an error or warning condition. Examine the status code from each call to an RFmx function to determine if an error has occurred.<br><br>To obtain a text description of the status code and additional information about the error condition, call the [RFmxInstr_GetError](javascript:LaunchMergedHelp\('rfmxinstr.chm', 'rfmxinstrcvi.chm', 'cviRFmxInstr_GetError.html'\)) function.<br><br>The general meaning of the status code is as follows:|

|**Value**|**Meaning**|
| :-: | :-: |
|0|Success|
|Positive Values|Warnings|
|Negative Values|Errors|

||||
| :- | :- | :- |
||||

# **RFmxInstr\_CheckAcquisitionStatus**
int32 \_\_stdcall RFmxInstr\_CheckAcquisitionStatus (niRFmxInstrHandle instrumentHandle, int32\* acquisitionDone);
## **Purpose**
Checks the status of the acquisition. Use this function to check for any errors that may occur during acquisition, or to check whether RFmx has completed the acquisition operation.
## **Parameters**

|*Input*|||
| :- | :- | :- |
|Name|Type|Description|
|instrumentHandle|niRFmxInstrHandle|Identifies the instrument session. This parameter is obtained from the RFmxInstr_Initialize function or the RFmxInstr_InitializeFromNIRFSASessionArray function. |
|*Output*|||
|Name|Type|Description|
|acquisitionDone|int32\*|Indicates whether the acquisition is complete. |
## **Return Value**

|Name|Type|Description|
| :- | :- | :- |
|status|int32|Returns the status code of this operation. The status code either indicates success or describes an error or warning condition. Examine the status code from each call to an RFmx function to determine if an error has occurred.<br><br>To obtain a text description of the status code and additional information about the error condition, call the [RFmxInstr_GetError](javascript:LaunchMergedHelp\('rfmxinstr.chm', 'rfmxinstrcvi.chm', 'cviRFmxInstr_GetError.html'\)) function.<br><br>The general meaning of the status code is as follows:|

|**Value**|**Meaning**|
| :-: | :-: |
|0|Success|
|Positive Values|Warnings|
|Negative Values|Errors|

||||
| :- | :- | :- |
||||

# **RFmxInstr\_ResetToDefault**
int32 \_\_stdcall RFmxInstr\_ResetToDefault (niRFmxInstrHandle instrumentHandle);
## **Purpose**
Resets the RFmxInstr attributes to their default values.
This function disables all the calibration planes.
## **Parameters**

|*Input*|||
| :- | :- | :- |
|Name|Type|Description|
|instrumentHandle|niRFmxInstrHandle|Identifies the instrument session. This parameter is obtained from the RFmxInstr_Initialize function or the RFmxInstr_InitializeFromNIRFSASessionArray function. |
## **Return Value**

|Name|Type|Description|
| :- | :- | :- |
|status|int32|Returns the status code of this operation. The status code either indicates success or describes an error or warning condition. Examine the status code from each call to an RFmx function to determine if an error has occurred.<br><br>To obtain a text description of the status code and additional information about the error condition, call the [RFmxInstr_GetError](javascript:LaunchMergedHelp\('rfmxinstr.chm', 'rfmxinstrcvi.chm', 'cviRFmxInstr_GetError.html'\)) function.<br><br>The general meaning of the status code is as follows:|

|**Value**|**Meaning**|
| :-: | :-: |
|0|Success|
|Positive Values|Warnings|
|Negative Values|Errors|

||||
| :- | :- | :- |
||||

# **RFmxInstr\_ResetDriver**
int32 \_\_stdcall RFmxInstr\_ResetDriver (niRFmxInstrHandle instrumentHandle);
## **Purpose**
Restores the NI-RFSA driver state to a default state to avoid RFmx using any hardware or driver state that was set by the RF toolkits or other custom NI-RFSA code.
Use this function when you switch back to using RFmx to perform measurements after you have used the NI-RFSA handle to perform measurements with RF toolkits or you have used other custom NI-RFSA code. Unlike the [RFmxInstr_ResettoDefault](javascript:LaunchMergedHelp\('rfmxInstr.chm', 'rfmxInstrcvi.chm', 'cviRFmxInstr_ResettoDefault.html'\)) function, the RfmxInstr Reset Driver function does not reset RFmx attributes configured on the RFmx session. Hence, you do not need to set RFmx attributes again when switching back to RFmx measurements. Refer to RFmx SpecAn CHP - WCDMA ModAcc - CHP Example (LabVIEW) for more information about using RFmx to perform measurements.
## **Parameters**

|*Input*|||
| :- | :- | :- |
|Name|Type|Description|
|instrumentHandle|niRFmxInstrHandle|Identifies the instrument session. This parameter is obtained from the RFmxInstr_Initialize function or the RFmxInstr_InitializeFromNIRFSASessionArray function. |
## **Return Value**

|Name|Type|Description|
| :- | :- | :- |
|status|int32|Returns the status code of this operation. The status code either indicates success or describes an error or warning condition. Examine the status code from each call to an RFmx function to determine if an error has occurred.<br><br>To obtain a text description of the status code and additional information about the error condition, call the [RFmxInstr_GetError](javascript:LaunchMergedHelp\('rfmxinstr.chm', 'rfmxinstrcvi.chm', 'cviRFmxInstr_GetError.html'\)) function.<br><br>The general meaning of the status code is as follows:|

|**Value**|**Meaning**|
| :-: | :-: |
|0|Success|
|Positive Values|Warnings|
|Negative Values|Errors|

||||
| :- | :- | :- |
||||

# **RFmxInstr\_GetNIRFSASession**
int32 \_\_stdcall RFmxInstr\_GetNIRFSASession (niRFmxInstrHandle instrumentHandle, uInt32 \*niRfsaSession);
## **Purpose**
Returns the NI-RFSA driver session used by the RFmx. 

|! function. Closing the NI-RFSA driver session before closing RFmx session would lead to unpredictable behavior. |
| :- | :- |
## **Parameters**

|*Input*|||
| :- | :- | :- |
|Name|Type|Description|
|instrumentHandle|niRFmxInstrHandle|Identifies the instrument session. This parameter is obtained from the RFmxInstr_Initialize function or the RFmxInstr_InitializeFromNIRFSASessionArray function. |
|*Output*|||
|Name|Type|Description|
|niRfsaSession|uInt32\*|Specifies the RFSA session for the device.|
## **Return Value**

|Name|Type|Description|
| :- | :- | :- |
|status|int32|Returns the status code of this operation. The status code either indicates success or describes an error or warning condition. Examine the status code from each call to an RFmx function to determine if an error has occurred.<br><br>To obtain a text description of the status code and additional information about the error condition, call the [RFmxInstr_GetError](javascript:LaunchMergedHelp\('rfmxinstr.chm', 'rfmxinstrcvi.chm', 'cviRFmxInstr_GetError.html'\)) function.<br><br>The general meaning of the status code is as follows:|

|**Value**|**Meaning**|
| :-: | :-: |
|0|Success|
|Positive Values|Warnings|
|Negative Values|Errors|

||||
| :- | :- | :- |
||||

# **RFmxInstr\_InitializeFromNIRFSASession**
int32 \_\_stdcall RFmxInstr\_InitializeFromNIRFSASession (uInt32 NIRFSASession, niRFmxInstrHandle \*handleOut); 
## **Purpose**
Initializes an RFmx session from an existing NI-RFSA session. This function resets all the NI-RFSA attributes to their default values and stops export of all external signals and events. This function also takes in an active NI-RFSA session and returns an RFmx Handle that identifies the device in all the subsequent RFmx functions. 

Do not close the NI-RFSA driver session before calling the RFmxInstr_Close function. Closing the NI-RFSA driver session before closing RFmx session would lead to unpredictable behavior.

Closing the RFmx session will not close the NI-RFSA driver session.
## **Parameters**

|*Input*|||
| :- | :- | :- |
|Name|Type|Description|
|NIRFSASession|uInt32|Identifies the NI-RFSA session.|
|*Output*|||
|Name|Type|Description|
|handleOut|niRFmxInstrHandle\*|Returns an RFmx instrument session.|
## **Return Value**

|Name|Type|Description|
| :- | :- | :- |
|status|int32|Returns the status code of this operation. The status code either indicates success or describes an error or warning condition. Examine the status code from each call to an RFmx function to determine if an error has occurred.<br><br>To obtain a text description of the status code and additional information about the error condition, call the [RFmxInstr_GetError](javascript:LaunchMergedHelp\('rfmxinstr.chm', 'rfmxinstrcvi.chm', 'cviRFmxInstr_GetError.html'\)) function.<br><br>The general meaning of the status code is as follows:|

|**Value**|**Meaning**|
| :-: | :-: |
|0|Success|
|Positive Values|Warnings|
|Negative Values|Errors|

||||
| :- | :- | :- |
||||

# **RFmxInstr\_CheckIfSignalConfigurationExists**
int32 \_\_stdcall RFmxInstr\_CheckIfSignalConfigurationExists( niRFmxInstrHandle instrumentHandle, char signalName[], int32\* signalConfigurationExists, int32\* personality ); 
## **Purpose**
Returns whether the signal you specify in the **signalName** parameter exists, and also returns the corresponding personality type of the signal, if the signal exists. This function does not support an empty ("") signal name. 
## **Parameters**

|*Input*|||
| :- | :- | :- |
|Name|Type|Description|
|instrumentHandle|niRFmxInstrHandle|Identifies the instrument session. This parameter is obtained from the RFmxInstr_Initialize function or the RFmxInstr_InitializeFromNIRFSASessionArray function. |
|signalName|char[]|Specifies the name of the signal. This parameter accepts the signal name with or without the "signal::" prefix. <br><br>**Example:**<br><br>"signal::sig1" <br><br>"sig1"|
|personality|int32\*|Indicates the personality of the signal if the signal exists and if this parameter is not set to NULL. |
|RFMXINSTR\_VAL\_PERSONALITY\_NONE (0)|Specifies that a signal does not exist. ||
|RFMXINSTR\_VAL\_PERSONALITY\_SPECAN (0x00000001)|Specifies the SpecAn personality. ||
|RFMXINSTR\_VAL\_PERSONALITY\_DEMOD (0x00000002)|Specifies the Demod personality.||
|RFMXINSTR\_VAL\_PERSONALITY\_LTE (0x00000004)|Specifies the LTE personality. ||
|RFMXINSTR\_VAL\_PERSONALITY\_GSM (0x00000008)|Specifies the GSM personality. ||
|RFMXINSTR\_VAL\_PERSONALITY\_WCDMA (0x00000010)|Specifies the WCDMA personality. ||
|RFMXINSTR\_VAL\_PERSONALITY\_CDMA2k (0x00000020)|Specifies the CDMA2k personality.||
|RFMXINSTR\_VAL\_PERSONALITY\_TDSCDMA (0x00000040)|Specifies the TD-SCDMA personality. ||
|RFMXINSTR\_VAL\_PERSONALITY\_EVDO (0x00000080)|Specifies the EV-DO personality. ||
|RFMXINSTR\_VAL\_PERSONALITY\_NR (0x00000100)|Specifies the NR personality. ||
|RFMXINSTR\_VAL\_PERSONALITY\_WLAN (0x00000200)|Specifies the WLAN personality. ||
|RFMXINSTR\_VAL\_PERSONALITY\_BT (0x00000400)|Specifies the BT personality. ||
|RFMXINSTR\_VAL\_PERSONALITY\_ALL (0x7FFFFFFF)|Specifies all the personalities.||
|*Output*|||
|Name|Type|Description|
|signalConfigurationExists|int32\*|Indicates whether the signal exists or not. |

|**FALSE**|Indicates that the signal does not exist.|
| :-: | :- |
|**TRUE**|Indicates that the signal exists.|

||||
| :- | :- | :- |
## **Return Value**

|Name|Type|Description|
| :- | :- | :- |
|status|int32|Returns the status code of this operation. The status code either indicates success or describes an error or warning condition. Examine the status code from each call to an RFmx function to determine if an error has occurred.<br><br>To obtain a text description of the status code and additional information about the error condition, call the [RFmxInstr_GetError](javascript:LaunchMergedHelp\('rfmxinstr.chm', 'rfmxinstrcvi.chm', 'cviRFmxInstr_GetError.html'\)) function.<br><br>The general meaning of the status code is as follows:|

|**Value**|**Meaning**|
| :-: | :-: |
|0|Success|
|Positive Values|Warnings|
|Negative Values|Errors|

||||
| :- | :- | :- |
||||

# **RFmxInstr\_CheckIfListExists**
int32 \_\_stdcall RFmxInstr\_CheckIfListExists (niRFmxInstrHandle instrumentHandle, char listName[], int32\* listExists, int32\* personality);
## **Purpose**
Returns whether the list you specify in the **listName** parameter exists, and also returns the corresponding personality of the list, if the list exists. This function does not support an empty ("") list name.
## **Parameters**

|*Input*|||
| :- | :- | :- |
|Name|Type|Description|
|instrumentHandle|niRFmxInstrHandle|Identifies the instrument session. This parameter is obtained from the RFmxInstr_Initialize function or the RFmxInstr_InitializeFromNIRFSASessionArray function. |
|listName|char[]|Specifies the name of the list. This parameter accepts the list name with or without the "list::" prefix. <br><br><br>**example:**<br>"list::samplelist1"<br>"samplelist1"|
|*Output*|||
|Name|Type|Description|
|listExists|int32\*|Indicates whether the list exists or not. |

|**FALSE**|Indicates that the list does not exist.|
| :-: | :- |
|**TRUE**|Indicates that the list exists.|

||||
| :- | :- | :- |
|personality|int32\*|Indicates the personality of the list if the list exists. |
## **Return Value**

|Name|Type|Description|
| :- | :- | :- |
|status|int32|Returns the status code of this operation. The status code either indicates success or describes an error or warning condition. Examine the status code from each call to an RFmx function to determine if an error has occurred.<br><br>To obtain a text description of the status code and additional information about the error condition, call the [RFmxInstr_GetError](javascript:LaunchMergedHelp\('rfmxinstr.chm', 'rfmxinstrcvi.chm', 'cviRFmxInstr_GetError.html'\)) function.<br><br>The general meaning of the status code is as follows:|

|**Value**|**Meaning**|
| :-: | :-: |
|0|Success|
|Positive Values|Warnings|
|Negative Values|Errors|

||||
| :- | :- | :- |
||||

# **RFmxInstr\_SaveAllConfigurations**
int32 \_\_stdcall RFmxInstr\_SaveAllConfigurations (niRFmxInstrHandle instrumentHandle, char filePath[]);
## **Purpose**
Saves all the configured attributes in the RFmx session to a file in the specified file path. Use this function to save the current state of the RFmx session. On a MIMO session, this function saves all the configured properties for the specified MIMO port. 

|![](Aspose.Words.3bb933b4-d408-4fa7-9d04-7e8397b23db3.001.png)|**Note** Reference waveforms and external attenuation tables are not saved by this function. |
| :- | :- |
## **Parameters**

|*Input*|||
| :- | :- | :- |
|Name|Type|Description|
|instrumentHandle|niRFmxInstrHandle|Identifies the instrument session. This parameter is obtained from the RFmxInstr_Initialize function or the RFmxInstr_InitializeFromNIRFSASessionArray function. |
|filePath|char[]|Specifies the complete path to the technical data management streaming (TDMS) file to which the configurations are to be saved.|
## **Return Value**

|Name|Type|Description|
| :- | :- | :- |
|status|int32|Returns the status code of this operation. The status code either indicates success or describes an error or warning condition. Examine the status code from each call to an RFmx function to determine if an error has occurred.<br><br>To obtain a text description of the status code and additional information about the error condition, call the [RFmxInstr_GetError](javascript:LaunchMergedHelp\('rfmxinstr.chm', 'rfmxinstrcvi.chm', 'cviRFmxInstr_GetError.html'\)) function.<br><br>The general meaning of the status code is as follows:|

|**Value**|**Meaning**|
| :-: | :-: |
|0|Success|
|Positive Values|Warnings|
|Negative Values|Errors|

||||
| :- | :- | :- |
||||

# **RFmxInstr\_LoadAllConfigurations**
int32 \_\_stdcall RFmxInstr\_LoadAllConfigurations (niRFmxInstrHandle instrumentHandle, char filePath[], int32 loadRFInstrConfiguration);
## **Purpose**
Loads the attributes of an RFmx session saved in a file. This file can be generated using [RFmxInstr_SaveAllConfigurations](javascript:LaunchMergedHelp\('rfmxInstr.chm', 'rfmxInstrcvi.chm', 'cviRFmxInstr_SaveAllConfigurations.html'\)) function, or the RFmx Soft Front Panel.

|! function to delete all the named signal configurations in the session. |
| :- | :- |
## **Parameters**

|*Input*|||
| :- | :- | :- |
|Name|Type|Description|
|instrumentHandle|niRFmxInstrHandle|Identifies the instrument session. This parameter is obtained from the RFmxInstr_Initialize function or the RFmxInstr_InitializeFromNIRFSASessionArray function. |
|filePath|char[]|Specifies the complete path to the technical data management streaming (TDMS) file from which the configurations are to be loaded.|
|loadRFInstrConfiguration|int32|Specifies whether to load RFmxInstr attributes saved in the file. |
## **Return Value**

|Name|Type|Description|
| :- | :- | :- |
|status|int32|Returns the status code of this operation. The status code either indicates success or describes an error or warning condition. Examine the status code from each call to an RFmx function to determine if an error has occurred.<br><br>To obtain a text description of the status code and additional information about the error condition, call the [RFmxInstr_GetError](javascript:LaunchMergedHelp\('rfmxinstr.chm', 'rfmxinstrcvi.chm', 'cviRFmxInstr_GetError.html'\)) function.<br><br>The general meaning of the status code is as follows:|

|**Value**|**Meaning**|
| :-: | :-: |
|0|Success|
|Positive Values|Warnings|
|Negative Values|Errors|

||||
| :- | :- | :- |
||||

# **RFmxInstr\_ResetEntireSession**
int32 \_\_stdcall RFmxInstr\_ResetEntireSession (niRFmxInstrHandle instrumentHandle);
## **Purpose**
Deletes all the named signal configurations in the session and resets all attributes for the default signal instances of already loaded personalities in the session.
This function disables all the calibration planes.
## **Parameters**

|*Input*|||
| :- | :- | :- |
|Name|Type|Description|
|instrumentHandle|niRFmxInstrHandle|Identifies the instrument session. This parameter is obtained from the RFmxInstr_Initialize function or the RFmxInstr_InitializeFromNIRFSASessionArray function. |
## **Return Value**

|Name|Type|Description|
| :- | :- | :- |
|status|int32|Returns the status code of this operation. The status code either indicates success or describes an error or warning condition. Examine the status code from each call to an RFmx function to determine if an error has occurred.<br><br>To obtain a text description of the status code and additional information about the error condition, call the [RFmxInstr_GetError](javascript:LaunchMergedHelp\('rfmxinstr.chm', 'rfmxinstrcvi.chm', 'cviRFmxInstr_GetError.html'\)) function.<br><br>The general meaning of the status code is as follows:|

|**Value**|**Meaning**|
| :-: | :-: |
|0|Success|
|Positive Values|Warnings|
|Negative Values|Errors|

||||
| :- | :- | :- |
||||

# **RFmxInstr\_ResetAttribute**
int32 \_\_stdcall RFmxInstr\_ResetAttribute (niRFmxInstrHandle instrumentHandle, char selectorString[], int32 attributeID);
## **Purpose**
Resets an attribute that you specify in the **attributeID** parameter to default values.
## **Parameters**

|*Input*|||
| :- | :- | :- |
|Name|Type|Description|
|instrumentHandle|niRFmxInstrHandle|Identifies the instrument session. This parameter is obtained from the RFmxInstr_Initialize function or the RFmxInstr_InitializeFromNIRFSASessionArray function. |
|selectorString|char[]|Specifies the selector string for the attribute being reset. Refer to the selector string topic for more information about configuring the selector string. |
|attributeID|int32|Pass the ID of an attribute.|
## **Return Value**

|Name|Type|Description|
| :- | :- | :- |
|status|int32|Returns the status code of this operation. The status code either indicates success or describes an error or warning condition. Examine the status code from each call to an RFmx function to determine if an error has occurred.<br><br>To obtain a text description of the status code and additional information about the error condition, call the [RFmxInstr_GetError](javascript:LaunchMergedHelp\('rfmxinstr.chm', 'rfmxinstrcvi.chm', 'cviRFmxInstr_GetError.html'\)) function.<br><br>The general meaning of the status code is as follows:|

|**Value**|**Meaning**|
| :-: | :-: |
|0|Success|
|Positive Values|Warnings|
|Negative Values|Errors|

||||
| :- | :- | :- |
||||

# **RFmxInstr\_GetSignalConfigurationNames**
int32 \_\_stdcall RFmxInstr\_GetSignalConfigurationNames( niRFmxInstrHandle instrumentHandle, char selectorString[], int32 personalityFilter, char signalNames[], int32 signalNamesSize, int32\* actualSignalNamesSize, int32 personality[], int32 personalityArraySize, int32\* actualPersonalityArraySize );
## **Purpose**
Returns the signal names and corresponding personality type, for the personality type selected in the **personalityFilter** parameter. 
## **Parameters**

|*Input*|||
| :- | :- | :- |
|Name|Type|Description|
|instrumentHandle|niRFmxInstrHandle|Identifies the instrument session. This parameter is obtained from the RFmxInstr_Initialize function or the RFmxInstr_InitializeFromNIRFSASessionArray function. |
|selectorString|char[]|Specifies a selector string. Pass an empty string.|
|personalityFilter|char[]|Specifies the personality filter to get the signal configuration names. You can specify one or more of the following personalities. The default value is RFMXINSTR\_VAL\_PERSONALITY\_ALL. |

|RFMXINSTR\_VAL\_PERSONALITY\_SPECAN (0x00000001)|Specifies the SpecAn personality. |
| :- | :- |
|RFMXINSTR\_VAL\_PERSONALITY\_DEMOD (0x00000002)|Specifies the Demod personality.|
|RFMXINSTR\_VAL\_PERSONALITY\_LTE (0x00000004)|Specifies the LTE personality. |
|RFMXINSTR\_VAL\_PERSONALITY\_GSM (0x00000008)|Specifies the GSM personality. |
|RFMXINSTR\_VAL\_PERSONALITY\_WCDMA (0x00000010)|Specifies the WCDMA personality. |
|RFMXINSTR\_VAL\_PERSONALITY\_CDMA2k (0x00000020)|Specifies the CDMA2k personality.|
|RFMXINSTR\_VAL\_PERSONALITY\_TDSCDMA (0x00000040)|Specifies the TD-SCDMA personality. |
|RFMXINSTR\_VAL\_PERSONALITY\_EVDO (0x00000080)|Specifies the EV-DO personality. |
|RFMXINSTR\_VAL\_PERSONALITY\_NR (0x00000100)|Specifies the EV-DO personality. |
|RFMXINSTR\_VAL\_PERSONALITY\_WLAN (0x00000200)|Specifies the EV-DO personality. |
|RFMXINSTR\_VAL\_PERSONALITY\_BT (0x00000400)|Specifies the EV-DO personality. |
|RFMXINSTR\_VAL\_PERSONALITY\_ALL (0x7FFFFFFF)|Specifies all the personalities.|

|||<br>Example: <br><br>To get all the signal names of SpecAn, the personalityFilter parameter should be RFMXINSTR\_VAL\_PERSONALITY\_SPECAN. <br>To get the signal names of SpecAn and LTE, the personalityFilter parameter should be RFMXINSTR\_VAL\_PERSONALITY\_SPECAN and RFMXINSTR\_VAL\_PERSONALITY\_LTE. <br>To get the signal names of all personalities, the personalityFilter parameter should be RFMXINSTR\_VAL\_PERSONALITY\_ALL. |
| :- | :- | :- |
|signalNamesSize|int32|Specifies the size of the signalNames array. Set the signalNamesSize parameter to 0 to get the size of the signalNames array in the actualSignalNamesSize parameter. |
|personalityArraySize|int32|Specifies the size of the personality array. Set the personalityArraySize parameter to 0 to get the size of the personality array in the actualPersonalityArraySize parameter. |
|*Output*|||
|Name|Type|Description|
|signalNames|char[]|Returns the comma delimited signal names. |
|actualSignalNamesSize|int32\*|Returns the actual size of the signalNames array, if you pass NULL to **signalNames** array parameter, and set the **signalNamesSize** parameter to 0. |
|personality|int32[]|Returns an array of personalities where each entry corresponds to the personality of each signal name in the signalNames array. |
|actualPersonalityArraySize|int32\*|Returns the actual size of the personality array, if you pass NULL to personality array parameter, and set the personalityArraySize parameter to 0. |
## **Return Value**

|Name|Type|Description|
| :- | :- | :- |
|status|int32|Returns the status code of this operation. The status code either indicates success or describes an error or warning condition. Examine the status code from each call to an RFmx function to determine if an error has occurred.<br><br>To obtain a text description of the status code and additional information about the error condition, call the [RFmxInstr_GetError](javascript:LaunchMergedHelp\('rfmxinstr.chm', 'rfmxinstrcvi.chm', 'cviRFmxInstr_GetError.html'\)) function.<br><br>The general meaning of the status code is as follows:|

|**Value**|**Meaning**|
| :-: | :-: |
|0|Success|
|Positive Values|Warnings|
|Negative Values|Errors|

||||
| :- | :- | :- |
||||

# **RFmxInstr\_GetListNames**
int32 \_\_stdcall RFmxInstr\_GetListNames (niRFmxInstrHandle instrumentHandle, char selectorString[], int32 personalityFilter, char listNames[], int32 listNamesSize, int32\* actualListNamesSize, int32 personality[], int32 personalityArraySize, int32\* actualPersonalityArraySize);
## **Purpose**
Returns the list names and the corresponding selected personality type from the **personalityFilter** parameter. When you set the **personalityFilter** parameter to **all**, this function returns the available list names for all supported personalities. 
## **Parameters**

|*Input*|||
| :- | :- | :- |
|Name|Type|Description|
|instrumentHandle|niRFmxInstrHandle|Identifies the instrument session. This parameter is obtained from the RFmxInstr_Initialize function or the RFmxInstr_InitializeFromNIRFSASessionArray function. |
|selectorString|char[]|Specifies a selector string. Pass an empty string.|
|personalityFilter|int32|Specifies the personality filter to get the list names. You can specify one or more of the following personalities. |
|listNames|char[]|Returns an array of the list names. |
|listNamesSize|int32|Specifies the size of the listNames array. Set the listNamesSize parameter to 0 to get the size of the listNames array in the actuallistNamesSize parameter.|
|personalityArraySize|int32|Specifies the size of the personality array. Set the personalityArraySize parameter to 0 to get the size of the personality array in the actualPersonalityArraySize parameter.|
|*Output*|||
|Name|Type|Description|
|actualListNamesSize|int32\*|Returns the actual size of the listNames array, if you pass NULL to **listNames** array parameter, and set the **listNamesSize** parameter to 0.|
|personality|int32[]|Returns an array of personalities where each entry corresponds to the personality of each list name in the listNames array.|
|actualPersonalityArraySize|int32\*|Returns the actual size of the personality array, if you pass NULL to personality array parameter, and set the personalityArraySize parameter to 0.|
## **Return Value**

|Name|Type|Description|
| :- | :- | :- |
|status|int32|Returns the status code of this operation. The status code either indicates success or describes an error or warning condition. Examine the status code from each call to an RFmx function to determine if an error has occurred.<br><br>To obtain a text description of the status code and additional information about the error condition, call the [RFmxInstr_GetError](javascript:LaunchMergedHelp\('rfmxinstr.chm', 'rfmxinstrcvi.chm', 'cviRFmxInstr_GetError.html'\)) function.<br><br>The general meaning of the status code is as follows:|

|**Value**|**Meaning**|
| :-: | :-: |
|0|Success|
|Positive Values|Warnings|
|Negative Values|Errors|

||||
| :- | :- | :- |
||||

# **RFmxInstr\_GetAvailablePorts**
int32 \_\_stdcall RFmxInstr\_GetAvailablePorts (niRFmxInstrHandle instrumentHandle, char selectorString[], int32 arraySize, char availablePorts[]);
## **Purpose**
Fetches the list of ports available for use based on your instrument configuration. On a MIMO session, this function fetches all the ports for the initialized MIMO ports.
## **Parameters**

|*Input*|||
| :- | :- | :- |
|Name|Type|Description|
|instrumentHandle|niRFmxInstrHandle|Identifies the instrument session. This parameter is obtained from the RFmxInstr_Initialize function or the RFmxInstr_InitializeFromNIRFSASessionArray function. |
|selectorString|char[]|Identifies the channel to which the settings must be applied. Specify an empty string as the value of this parameter. |
|arraySize|int32|Specifies the size of the array.|
|*Output*|||
|Name|Type|Description|
|availablePorts|char[]|Returns a list of available ports.|
## **Return Value**

|Name|Type|Description|
| :- | :- | :- |
|status|int32|Returns the status code of this operation. The status code either indicates success or describes an error or warning condition. Examine the status code from each call to an RFmx function to determine if an error has occurred.<br><br>To obtain a text description of the status code and additional information about the error condition, call the [RFmxInstr_GetError](javascript:LaunchMergedHelp\('rfmxinstr.chm', 'rfmxinstrcvi.chm', 'cviRFmxInstr_GetError.html'\)) function.<br><br>The general meaning of the status code is as follows:|

|**Value**|**Meaning**|
| :-: | :-: |
|0|Success|
|Positive Values|Warnings|
|Negative Values|Errors|

||||
| :- | :- | :- |
||||

# MIMO

# **RFmxInstr\_GetNIRFSASessionArray**
int32 \_\_stdcall RFmxInstr\_GetNIRFSASessionArray (niRFmxInstrHandle instrumentHandle, uInt32 \*niRfsaSession);
## **Purpose**
Returns the NI-RFSA driver sessions used by the RFmx. 

|! function. Closing the NI-RFSA driver sessions before closing RFmx session would lead to unpredictable behavior. |
| :- | :- |
## **Parameters**

|*Input*|||
| :- | :- | :- |
|Name|Type|Description|
|instrumentHandle|niRFmxInstrHandle|Identifies the instrument session. This parameter is obtained from the RFmxInstr_Initialize function or the RFmxInstr_InitializeFromNIRFSASessionArray function. |
|arraySize|int32|Specifies the size of the array. Set the **arraySize** parameter to 0 to get the size of all the arrays in the **actualArraySize** parameter.|
|*Output*|||
|Name|Type|Description|
|niRfsaSession|uInt32\*|Specifies the NI-RFSA sessions for the device.|
|actualArraySize|int32\*|Returns the actual size of the array, if you pass NULL to all output array parameters, and set the **arraySize** parameter to 0.|
## **Return Value**

|Name|Type|Description|
| :- | :- | :- |
|status|int32|Returns the status code of this operation. The status code either indicates success or describes an error or warning condition. Examine the status code from each call to an RFmx function to determine if an error has occurred.<br><br>To obtain a text description of the status code and additional information about the error condition, call the [RFmxInstr_GetError](javascript:LaunchMergedHelp\('rfmxinstr.chm', 'rfmxinstrcvi.chm', 'cviRFmxInstr_GetError.html'\)) function.<br><br>The general meaning of the status code is as follows:|

|**Value**|**Meaning**|
| :-: | :-: |
|0|Success|
|Positive Values|Warnings|
|Negative Values|Errors|

||||
| :- | :- | :- |
||||

# **RFmxInstr\_InitializeFromNIRFSASessionArray**
int32 \_\_stdcall RFmxInstr\_InitializeFromNIRFSASessionArray (uInt32 NIRFSASession, niRFmxInstrHandle \*handleOut); 
## **Purpose**
Initializes an RFmx session from an existing NI-RFSA sessions. This function resets all the NI-RFSA attributes to their default values and stops export of all external signals and events. This function also takes in an active NI-RFSA sessions and returns an RFmx Handle that identifies the devices in all the subsequent RFmx functions. 

Do not close the NI-RFSA driver sessions before calling the RFmxInstr_Close function. Closing the NI-RFSA driver sessions before closing RFmx session would lead to unpredictable behavior.

Closing the RFmx session will not close the NI-RFSA driver sessions.
## **Parameters**

|*Input*|||
| :- | :- | :- |
|Name|Type|Description|
|NIRFSASession|uInt32|Identifies the NI-RFSA sessions.|
|numberOfNIRFSASessions|int32|Specifies the number of NI-RFSA sessions.|
|*Output*|||
|Name|Type|Description|
|handleOut|niRFmxInstrHandle\*|Returns an RFmx instrument session.|
## **Return Value**

|Name|Type|Description|
| :- | :- | :- |
|status|int32|Returns the status code of this operation. The status code either indicates success or describes an error or warning condition. Examine the status code from each call to an RFmx function to determine if an error has occurred.<br><br>To obtain a text description of the status code and additional information about the error condition, call the [RFmxInstr_GetError](javascript:LaunchMergedHelp\('rfmxinstr.chm', 'rfmxinstrcvi.chm', 'cviRFmxInstr_GetError.html'\)) function.<br><br>The general meaning of the status code is as follows:|

|**Value**|**Meaning**|
| :-: | :-: |
|0|Success|
|Positive Values|Warnings|
|Negative Values|Errors|

||||
| :- | :- | :- |
||||

# Build String

# **RFmxInstr\_BuildPortString2**
int32 \_\_stdcall RFmxInstr\_BuildPortString2 (char selectorString[], char portName[], char deviceName[], int32 channelNumber, int32 selectorStringOutLength, char selectorStringOut[]);
## **Purpose**
Creates the port string to use as the selector string with External Attenuation Table functions. On a MIMO session, this function can be used to build port string to use as a selector string for configuring or reading port-specific properties and external attenuation table functions.
## **Parameters**

|*Input*|||
| :- | :- | :- |
|Name|Type|Description|
|selectorString|char[]|Specifies the calibration plane string when used for building port string for the external attenuation table functions. If you do not specify the calibration plane string, the default calibration plane instance is used.<br><br><br>**example:**<br>""<br>"calplane::plane0"<br>You can use the [RFmxInstr_BuildCalibrationPlaneString](javascript:LaunchMergedHelp\('rfmxInstr.chm', 'rfmxInstrcvi.chm', 'cviRFmxInstr_BuildCalibrationPlaneString.html'\)) to build the selector string.|
|portName|char[]|Specifies the port for building the selector string. |
|deviceName|char[]|Specifies the device name for building the selector string. |
|channelNumber|int32|Specifies the channel number for building the selector string. |
|selectorStringOutLength|int32|Specifies the length of the string that is returned by the **selectorStringOut** parameter. To get the minimum buffer size required to build the selector string, set the **selectorStringOutLength** parameter to 0. |
|*Output*|||
|Name|Type|Description|
|selectorStringOut|char[]|Returns the selector string created by this function. You can pass NULL for this parameter if **selectorStringLength** is set to 0, which will return the minimum buffer size required to create the signal string. If the **selectorString** buffer is not large enough to build the signal string, the function returns an error. |
## **Return Value**

|Name|Type|Description|
| :- | :- | :- |
|statusOrRequiredSize|int32|Returns the status code of this operation. The status code either indicates success or describes an error or warning condition. Examine the status code from each call to an RFmx function to determine if an error has occurred.<br><br>When the **statusOrRequiredSize** return value returns the buffer size, the status code is not returned. <br><br>To obtain a text description of the status code and additional information about the error condition, call the [RFmxInstr_GetError](javascript:LaunchMergedHelp\('rfmxinstr.chm', 'rfmxinstrcvi.chm', 'cviRFmxInstr_GetError.html'\)) function.<br><br>The general meaning of the status code is as follows:|

|**Value**|**Meaning**|
| :-: | :-: |
|0|Success|
|Positive Values|Warnings|
|Negative Values|Errors|

||||
| :- | :- | :- |
||||

# **RFmxInstr\_BuildCalibrationPlaneString**
int32 \_\_stdcall RFmxInstr\_BuildCalibrationPlaneString (char calibrationPlaneName[], int32 selectorStringLength, char selectorString[]);
## **Purpose**
Creates the selector string to use with External Attenuation Table functions.
## **Parameters**

|*Input*|||
| :- | :- | :- |
|Name|Type|Description|
|calibrationPlaneName|char[]|Specifies the calibration plane name for building the selector string. This input accepts the calibration plane name with or without the "calplane::" prefix. <br><br><br>**example:**<br>""<br>"calplane::plane0"<br>"plane0"|
|selectorStringLength|int32|Specifies the length of the selector string. Set this parameter to 0 to get the minimum buffer size required to build the selector string.|
|selectorString|char[]|Returns the selector string created by this function. |
## **Return Value**

|Name|Type|Description|
| :- | :- | :- |
|statusOrRequiredSize|int32|Returns the status code of this operation. The status code either indicates success or describes an error or warning condition. Examine the status code from each call to an RFmx function to determine if an error has occurred.<br><br>When the **statusOrRequiredSize** return value returns the buffer size, the status code is not returned. <br><br>To obtain a text description of the status code and additional information about the error condition, call the [RFmxInstr_GetError](javascript:LaunchMergedHelp\('rfmxinstr.chm', 'rfmxinstrcvi.chm', 'cviRFmxInstr_GetError.html'\)) function.<br><br>The general meaning of the status code is as follows:|

|**Value**|**Meaning**|
| :-: | :-: |
|0|Success|
|Positive Values|Warnings|
|Negative Values|Errors|

||||
| :- | :- | :- |
||||

# **RFmxInstr\_BuildLOString**
int32 \_\_stdcall RFmxInstr\_BuildLOString (char selectorString[], int32 LOIndex, int32 selectorStringOutLength, char selectorStringOut[]);
## **Purpose**
Creates the LO string to use as the selector string for LO related attributes.
## **Parameters**

|*Input*|||
| :- | :- | :- |
|Name|Type|Description|
|selectorString|char[]|Specifies the selector string. <br><br><br>**example:**<br>""|
|LOIndex|int32|Specifies the LO index for building the selector string. |
|selectorStringOutLength|int32|Specifies the length of the selector string. Set this parameter to 0 to get the minimum buffer size required to build the selector string.|
|*Output*|||
|Name|Type|Description|
|selectorStringOut|char[]|Returns the selector string created by this function. You can pass NULL for this parameter if **selectorStringLength** is set to 0, which will return the minimum buffer size required to create the signal string. If the **selectorString** buffer is not large enough to build the signal string, the function returns an error. |
## **Return Value**

|Name|Type|Description|
| :- | :- | :- |
|statusOrRequiredSize|int32|Returns the status code of this operation. The status code either indicates success or describes an error or warning condition. Examine the status code from each call to an RFmx function to determine if an error has occurred.<br><br>When the **statusOrRequiredSize** return value returns the buffer size, the status code is not returned. <br><br>To obtain a text description of the status code and additional information about the error condition, call the [RFmxInstr_GetError](javascript:LaunchMergedHelp\('rfmxinstr.chm', 'rfmxinstrcvi.chm', 'cviRFmxInstr_GetError.html'\)) function.<br><br>The general meaning of the status code is as follows:|

|**Value**|**Meaning**|
| :-: | :-: |
|0|Success|
|Positive Values|Warnings|
|Negative Values|Errors|

||||
| :- | :- | :- |
||||

# **RFmxInstr\_BuildModuleString**
int32 \_\_stdcall RFmxInstr\_BuildModuleString (char selectorString[], char moduleName[], int32 selectorStringOutLength, char selectorStringOut[]);
## **Purpose**
Configures the Module string to use as the Selector String for reading temperature of specific modules of the device.
## **Parameters**

|*Input*|||
| :- | :- | :- |
|Name|Type|Description|
|selectorString|char[]|Specifies the selector string. <br><br><br>**example:**<br>""|
|moduleName|char[]|Specifies the module for which you want the temperature to be read.|
|selectorStringOutLength|int32|Specifies the length of the selector string. Set this parameter to 0 to get the minimum buffer size required to build the selector string.|
|*Output*|||
|Name|Type|Description|
|selectorStringOut|char[]|Returns the selector string created by this function. You can pass NULL for this parameter if **selectorStringLength** is set to 0, which will return the minimum buffer size required to create the signal string. If the **selectorString** buffer is not large enough to build the signal string, the function returns an error. |
## **Return Value**

|Name|Type|Description|
| :- | :- | :- |
|statusOrRequiredSize|int32|Returns the status code of this operation. The status code either indicates success or describes an error or warning condition. Examine the status code from each call to an RFmx function to determine if an error has occurred.<br><br>When the **statusOrRequiredSize** return value returns the buffer size, the status code is not returned. <br><br>To obtain a text description of the status code and additional information about the error condition, call the [RFmxInstr_GetError](javascript:LaunchMergedHelp\('rfmxinstr.chm', 'rfmxinstrcvi.chm', 'cviRFmxInstr_GetError.html'\)) function.<br><br>The general meaning of the status code is as follows:|

|**Value**|**Meaning**|
| :-: | :-: |
|0|Success|
|Positive Values|Warnings|
|Negative Values|Errors|

||||
| :- | :- | :- |
||||

# **RFmxInstr\_BuildInstrumentString**
int32 \_\_stdcall RFmxInstr\_BuildInstrumentString (char selectorString[], int32 LOIndex, int32 selectorStringOutLength, char selectorStringOut[]);
## **Purpose**
Creates the instrument string to use as the Selector String for reading the recommended settings.
## **Parameters**

|*Input*|||
| :- | :- | :- |
|Name|Type|Description|
|selectorString|char[]|Specifies the selector string. <br><br><br>**example:**<br>""|
|instrumentNumber|int32|Specifies the instrument number for which you want the recommended settings to be read. |
|selectorStringOutLength|int32|Specifies the length of the selector string. Set this parameter to 0 to get the minimum buffer size required to build the selector string.|
|*Output*|||
|Name|Type|Description|
|selectorStringOut|char[]|Returns the selector string created by this function. You can pass NULL for this parameter if **selectorStringLength** is set to 0, which will return the minimum buffer size required to create the signal string. If the **selectorString** buffer is not large enough to build the signal string, the function returns an error. |
## **Return Value**

|Name|Type|Description|
| :- | :- | :- |
|statusOrRequiredSize|int32|Returns the status code of this operation. The status code either indicates success or describes an error or warning condition. Examine the status code from each call to an RFmx function to determine if an error has occurred.<br><br>When the **statusOrRequiredSize** return value returns the buffer size, the status code is not returned. <br><br>To obtain a text description of the status code and additional information about the error condition, call the [RFmxInstr_GetError](javascript:LaunchMergedHelp\('rfmxinstr.chm', 'rfmxinstrcvi.chm', 'cviRFmxInstr_GetError.html'\)) function.<br><br>The general meaning of the status code is as follows:|

|**Value**|**Meaning**|
| :-: | :-: |
|0|Success|
|Positive Values|Warnings|
|Negative Values|Errors|

||||
| :- | :- | :- |
||||

# **RFmxInstr\_GetError**
int32 \_\_stdcall RFmxInstr\_GetError (niRFmxInstrHandle instrumentHandle, int32\* errorCode, int32 errorDescriptionBufferSize, char errorDescription[]); 
## **Purpose**
Retrieves and then clears the error information for the session or the current execution thread. You must provide a char array to serve as a buffer for the value. Pass the number of bytes in the buffer as the **errorDescriptionBufferSize** parameter. 

If the error description, including the terminating NULL byte, is larger than the size you indicate in the **errorDescriptionBufferSize** parameter, the function copies buffer size - 1 bytes into the buffer, places an ASCII NULL byte at the end of the buffer, and returns the buffer size you must pass to get the entire value. For 
**Example**, if the value is "123456" and the buffer size is 4, the function places "123" into the buffer and returns 7.

If you want to call this function just to get the required buffer size, you must pass 0 for **errorDescriptionBufferSize** and NULL for the **errorDescription** buffer.

|![](Aspose.Words.3bb933b4-d408-4fa7-9d04-7e8397b23db3.001.png)|**Note**  Use the RFmxInstr_GetErrorString function if the RFmxInstr\_GetError function does not return an error message.|
| :- | :- |
## **Parameters**

|*Input*|||
| :- | :- | :- |
|Name|Type|Description|
|instrumentHandle|niRFmxInstrHandle|Specifies the RFmx session. If a valid session handle is passed, the last error stored in that session is retrieved. You can pass NULL to retrieve the last error stored in the current execution thread. |
|errorCode|int32\*|Returns the error code for the session or execution thread. If you pass 0 for the **errorDescriptionBufferSize** parameter, you can pass NULL for the **errorCode** parameter.|
|errorDescriptionBufferSize|int32|Passes the number of bytes in the char array you specify in the **errorDescription** parameter.<br><br>If the error description, including the terminating NULL byte, contains more bytes than you indicate in this parameter, the function copies **errorDescriptionBufferSize** – 1 bytes into the buffer, places an ASCII NULL byte at the end of the buffer, and returns the size of the buffer that you must pass to get the entire value. For example, if the value is "123456" and the buffer size is 4, the function places "123" into the buffer and returns 7.|
|errorDescription|char[]|Returns the error description for the session or execution thread. If there is no description, this function returns an empty string.<br><br>The buffer must contain at least as many elements as the value you specify with the **errorDescriptionBufferSize** parameter. |
## **Return Value**

|Name|Type|Description|
| :- | :- | :- |
|statusOrRequiredSize|int32|Returns the status code of this operation. The status code either indicates success or describes an error or warning condition. Examine the status code from each call to an RFmx function to determine if an error has occurred.<br><br>When the **statusOrRequiredSize** return value returns the buffer size, the status code is not returned. <br><br>To obtain a text description of the status code and additional information about the error condition, call the [RFmxInstr_GetError](javascript:LaunchMergedHelp\('rfmxinstr.chm', 'rfmxinstrcvi.chm', 'cviRFmxInstr_GetError.html'\)) function.<br><br>The general meaning of the status code is as follows:|

|**Value**|**Meaning**|
| :-: | :-: |
|0|Success|
|Positive Values|Warnings|
|Negative Values|Errors|

||||
| :- | :- | :- |
||||

# **RFmxInstr\_GetErrorString**
int32 \_\_stdcall RFmxInstr\_GetErrorString (niRFmxInstrHandle instrumentHandle, int32 errorCode, int32 errorDescriptionBufferSize, char errorDescription[]); 
## **Purpose**
Converts a status code returned by an RFmxInstr function into a user-readable string. You must provide a char array to serve as a buffer for the value. Pass the number of bytes in the buffer as the **errorDescriptionBufferSize** parameter. 

If the error description, including the terminating NULL byte, is larger than the size you indicate in the **errorDescriptionBufferSize** parameter, the function copies buffer size - 1 bytes into the buffer, places an ASCII NULL byte at the end of the buffer, and returns the buffer size you must pass to get the entire value. For 
**Example**, if the value is "123456" and the buffer size is 4, the function places "123" into the buffer and returns 7.

If you want to call this function just to get the required buffer size, you must pass 0 for **errorDescriptionBufferSize** and NULL for the **errorDescription** buffer.
## **Parameters**

|*Input*|||
| :- | :- | :- |
|Name|Type|Description|
|instrumentHandle|niRFmxInstrHandle|Identifies the instrument session. This parameter is obtained from the RFmxInstr_Initialize function or the RFmxInstr_InitializeFromNIRFSASessionArray function. |
|errorCode|int32|Passes the **statusOrRequiredSize** parameter that is returned from any RFmxInstr function. |
|errorDescriptionBufferSize|int32|<p>Passes the number of bytes in the char array that you specify in the **errorDescription** array. If the error description, including the terminating NULL byte, contains more bytes than you indicate in this parameter, the function copies (**errorDescriptionBufferSize** - 1) bytes into the buffer, places an ASCII NULL byte at the end of the buffer, and returns the size of the buffer that you must pass to get the entire value. For example, if the value is "123456" and the buffer size is 4, the function places "123" into the buffer and returns 7. </p><p>If a valid session handle is passed, this parameter displays the last error stored in that session. You can pass NULL to this parameter to retrieve the last error stored in the current execution thread.</p>|
|errorDescription|char[]|Returns the user-readable message string that corresponds to the error code you specify. <br><br>If you pass 0 for the **errorDescriptionBufferSize**, you can pass NULL for the **errorDescription** buffer parameter to get the size of error description message. |
## **Return Value**

|Name|Type|Description|
| :- | :- | :- |

# Calibration

# **RFmxInstr\_SelfCalibrate**
int32 \_\_stdcall RFmxInstr\_SelfCalibrate( niRFmxInstrHandle instrumentHandle, char selectorString[], int32 stepsToOmit ); 
## **Purpose**
Self-calibrates the NI-RFSA device and associated modules that support self-calibration. If self-calibration completes successfully, the new calibration constants are stored immediately in the nonvolatile memory of the module. On a MIMO session, this VI self-calibrates all NI-RFSA devices and associated modules that support self-calibration.
Refer to the specifications document for your device for more information about how often to self-calibrate. For more information about Self Calibrate, refer to the niRFSA Self Cal function topic for your device in the NI RF Vector Signal Analyzers Help. 

|! function before calling the RFmxInstr\_SelfCalibrate function, the RFSA session will become invalid upon calling the RFmxInstr\_SelfCalibrate function. <br>**Supported devices**: PXIe-5663/5663E/5665/5668, PXIe-5644/5645/5646, PXIe-5820/5830/5831/5832/5840/5841 |
| :- | :- |
## **Parameters**

|*Input*|||
| :- | :- | :- |
|Name|Type|Description|
|instrumentHandle|niRFmxInstrHandle|Identifies the instrument session. This parameter is obtained from the RFmxInstr_Initialize function or the RFmxInstr_InitializeFromNIRFSASessionArray function. |
|selectorString|char[]|Specify an empty string as the value of this parameter.|
|stepsToOmit|int32|Specifies which calibration steps to skip during the self-calibration process. The default value is an empty array, which indicates that all calibration steps are performed. The only valid value for PXIe-5820/5830/5831/5832/5840/5841 is an empty array. |

|RFMXINSTR\_VAL\_SELF\_CAL\_STEP\_PRESELECTOR\_ALIGNMENT (1)|Omits the Preselector Alignment step. If you omit this step and the niRFSA Is Self Cal Valid VI indicates the calibration data for this step is invalid, the preselector alignment specifications are not guaranteed. This step applies only to the PXIe-5605/5606. |
| :- | :- |
|RFMXINSTR\_VAL\_SELF\_CAL\_STEP\_GAIN\_REFERENCE (2)|Omits the Gain Reference step. If you omit this step and the niRFSA Is Self Cal Valid VI indicates the calibration data for this step is invalid, the absolute accuracy of the device is not guaranteed. |
|RFMXINSTR\_VAL\_SELF\_CAL\_STEP\_IF\_FLATNESS (4)|Omits the IF Flatness step. If you omit this step and the niRFSA Is Self Cal, valid VI indicates the calibration data for this step is invalid, the IF flatness specifications are not guaranteed. |
|RFMXINSTR\_VAL\_SELF\_CAL\_STEP\_DIGITIZER\_SELF\_CAL (8)|Omits the Digitizer Self Cal step. If you omit this step and the niRFSA Is Self Cal Valid VI indicates the calibration data for this step is invalid, the absolute accuracy of the device is not guaranteed. |
|RFMXINSTR\_VAL\_SELF\_CAL\_STEP\_LO\_SELF\_CAL (10)|Omits the LO Self Cal step. If you omit this step and the niRFSA Is Self Cal Valid VI indicates the calibration data for this step is invalid, the LO PLL may fail to lock.|
|RFMXINSTR\_VAL\_SELF\_CAL\_STEP\_AMPLITUDE\_ACCURACY (20)|Not used by this function. |
|RFMXINSTR\_VAL\_SELF\_CAL\_STEP\_RESIDUAL\_LO\_POWER (40)|Not used by this function. |
|RFMXINSTR\_VAL\_SELF\_CAL\_STEP\_IMAGE\_SUPPRESSION (80)|Not used by this function. |
|RFMXINSTR\_VAL\_SELF\_CAL\_STEP\_SYNTHESIZER\_ALIGNMENT (100)|Not used by this function. |
|RFMXINSTR\_VAL\_SELF\_CAL\_STEP\_DC\_OFFSET (200)|Not used by this function. |

||||
| :- | :- | :- |
## **Return Value**

|Name|Type|Description|
| :- | :- | :- |
|status|int32|Returns the status code of this operation. The status code either indicates success or describes an error or warning condition. Examine the status code from each call to an RFmx function to determine if an error has occurred.<br><br>To obtain a text description of the status code and additional information about the error condition, call the [RFmxInstr_GetError](javascript:LaunchMergedHelp\('rfmxinstr.chm', 'rfmxinstrcvi.chm', 'cviRFmxInstr_GetError.html'\)) function.<br><br>The general meaning of the status code is as follows:|

|**Value**|**Meaning**|
| :-: | :-: |
|0|Success|
|Positive Values|Warnings|
|Negative Values|Errors|

||||
| :- | :- | :- |
||||

# **RFmxInstr\_SelfCalibrateRange**
int32 \_\_stdcall RFmxInstr\_SelfCalibrateRange( niRFmxInstrHandle instrumentHandle, char selectorString[], int32 stepsToOmit, float64 minimumFrequency, float64 maximumFrequency, float64 minimumReferenceLevel, float64 maximumReferenceLevel ); 
## **Purpose**
Self-calibrates all configurations within the specified frequency and reference level limits. If there is an open session for NI-RFSG for your device, it may remain open but cannot be used while this function runs. NI recommends that no external signals are present on the RF In port while the calibration is taking place. For more information about Self Calibrate Range, refer to the niRFSA Self Calibrate Range function topic for your device in the NI RF Vector Signal Analyzers Help. On a MIMO session, this function self-calibrates all NI-RFSA devices and associated modules that support self-calibration. 

**Supported devices**: PXIe-5644/5645/5646, PXIe-5820/5830/5831/5832/5840/5841 

|![](Aspose.Words.3bb933b4-d408-4fa7-9d04-7e8397b23db3.001.png)|**Note** This function does not update self-calibration date and temperature. Self-calibration range data is not saved to your device if you restart the system. |
| :- | :- |
## **Parameters**

|*Input*|||
| :- | :- | :- |
|Name|Type|Description|
|instrumentHandle|niRFmxInstrHandle|Identifies the instrument session. This parameter is obtained from the RFmxInstr_Initialize function or the RFmxInstr_InitializeFromNIRFSASessionArray function. |
|selectorString|char[]|Specify an empty string as the value of this parameter.|
|stepsToOmit|int32|Specifies which calibration steps to skip during the self-calibration process. The default value is an empty array, which indicates that all calibration steps are performed. |

|RFMXINSTR\_VAL\_SELF\_CAL\_STEP\_PRESELECTOR\_ALIGNMENT (1)|Not used by this function. |
| :- | :- |
|RFMXINSTR\_VAL\_SELF\_CAL\_STEP\_GAIN\_REFERENCE (2)|Not used by this function. |
|RFMXINSTR\_VAL\_SELF\_CAL\_STEP\_IF\_FLATNESS (4)|Not used by this function. |
|RFMXINSTR\_VAL\_SELF\_CAL\_STEP\_DIGITIZER\_SELF\_CAL (8)|Not used by this function. |
|RFMXINSTR\_VAL\_SELF\_CAL\_STEP\_LO\_SELF\_CAL (10)|Omits the LO Self Cal step. If you omit this step and the niRFSA Is Self Cal Valid VI indicates the calibration data for this step is invalid, the LO PLL may fail to lock.|
|RFMXINSTR\_VAL\_SELF\_CAL\_STEP\_AMPLITUDE\_ACCURACY (20)|Omits the Amplitude Accuracy step. If you omit this step, the absolute accuracy of the device is not adjusted. |
|RFMXINSTR\_VAL\_SELF\_CAL\_STEP\_RESIDUAL\_LO\_POWER (40)|Omits the Residual LO Power step. If you omit this step, the Residual LO Power performance is not adjusted. |
|RFMXINSTR\_VAL\_SELF\_CAL\_STEP\_IMAGE\_SUPPRESSION (80)|Omits the Image Suppression step. If you omit this step, the Residual Sideband Image performance is not adjusted. |
|RFMXINSTR\_VAL\_SELF\_CAL\_STEP\_SYNTHESIZER\_ALIGNMENT (100)|Omits the VCO Alignment step. If you omit this step, the LO PLL will not get adjusted. |
|RFMXINSTR\_VAL\_SELF\_CAL\_STEP\_DC\_OFFSET (200)|Omits the DC Offset step. |

||||
| :- | :- | :- |
|minimumFrequency|float64|Specifies the minimum frequency for the custom self calibration range. This value is expressed in Hz. <br>Note: For the PXIe-5830/5831/5832, only the applicable ports within the specified frequency range are calibrated.|
|maximumFrequency|float64|Specifies the maximum frequency for the custom self calibration range. This value is expressed in Hz.|
|minimumReferenceLevel|float64|Specifies the minimum reference level for the custom self calibration range. This value is expressed in dBm.|
|maximumReferenceLevel|float64|Specifies the maximum reference level for the custom self calibration range. This value is expressed dBm.|
## **Return Value**

|Name|Type|Description|
| :- | :- | :- |
|status|int32|Returns the status code of this operation. The status code either indicates success or describes an error or warning condition. Examine the status code from each call to an RFmx function to determine if an error has occurred.<br><br>To obtain a text description of the status code and additional information about the error condition, call the [RFmxInstr_GetError](javascript:LaunchMergedHelp\('rfmxinstr.chm', 'rfmxinstrcvi.chm', 'cviRFmxInstr_GetError.html'\)) function.<br><br>The general meaning of the status code is as follows:|

|**Value**|**Meaning**|
| :-: | :-: |
|0|Success|
|Positive Values|Warnings|
|Negative Values|Errors|

||||
| :- | :- | :- |
||||

# **RFmxInstr\_IsSelfCalibrateValid**
int32 \_\_stdcall RFmxInstr\_IsSelfCalibrateValid( niRFmxInstrHandle instrumentHandle, char selectorString[], int32\* selfCalibrateValid, int32\* validSteps ); 
## **Purpose**
Indicates calibration steps that contain valid calibration data. To omit steps with valid calibration data from self-calibration, you can pass the Valid Steps parameter to the Steps To Omit parameter of the RFmx\_SelfCalibrate function. On a MIMO session, use the Selector String parameter to get the self-calibration validity for a specific MIMO port.

Supported Devices: PXIe-5663/5663E/5665/5668 
## **Parameters**

|*Input*|||
| :- | :- | :- |
|Name|Type|Description|
|instrumentHandle|niRFmxInstrHandle|Identifies the instrument session. This parameter is obtained from the RFmxInstr_Initialize function or the RFmxInstr_InitializeFromNIRFSASessionArray function. |
|selectorString|char[]|<p>Specifies a Selector String comprising of a MIMO port on a MIMO session.<br><br><br>**example:**<br>""<br>"port::myrfsa1/0" </p><p>You can use the RFmxInstr_BuildPortString2 function to build the selector string.</p>|
|selfCalibrateValid|int32\*|Returns **true** if all the calibration data is valid and **false** if any of the calibration data is invalid.|
|validSteps|int32\*|Returns valid steps. Note: If two or more calibration steps are valid, this parameter returns a bitwise-OR combination of the calibration steps. For example, if both RFMXINSTR\_VAL\_SELF\_CAL\_STEP\_IF\_FLATNESS and RFMXINSTR\_VAL\_SELF\_CAL\_STEP\_LO\_SELF\_CAL steps are valid, RFmx returns the following value: RFMXINSTR\_VAL\_SELF\_CAL\_STEP\_IF\_FLATNESS | RFMXINSTR\_VAL\_SELF\_CAL\_STEP\_LO\_SELF\_CAL |

|RFMXINSTR\_VAL\_SELF\_CAL\_STEP\_PRESELECTOR\_ALIGNMENT (1)|Indicates the Preselector Alignment calibration data is valid. This step generates coefficients to align the preselector across the frequency range for your device. |
| :- | :- |
|RFMXINSTR\_VAL\_SELF\_CAL\_STEP\_GAIN\_REFERENCE (2)|Indicates the Gain Reference calibration data is valid. This step measures the changes in gain since the last external calibration was run. |
|RFMXINSTR\_VAL\_SELF\_CAL\_STEP\_IF\_FLATNESS (4)|Indicates the IF Flatness calibration data is valid. This step measures the IF response of the entire system for each of the supported IF filters. |
|RFMXINSTR\_VAL\_SELF\_CAL\_STEP\_DIGITIZER\_SELF\_CAL (8)|Indicates the Digitizer Self Cal calibration data is valid. This step calls for digitizer self-calibration if the digitizer is associated with the RF downconverter. |
|RFMXINSTR\_VAL\_SELF\_CAL\_STEP\_LO\_SELF\_CAL (10)|Indicates the LO Self Cal calibration data is valid. This step calls for LO self-calibration if the LO source module is associated with the RF downconverter.|

||||
| :- | :- | :- |
## **Return Value**

|Name|Type|Description|
| :- | :- | :- |
|status|int32|Returns the status code of this operation. The status code either indicates success or describes an error or warning condition. Examine the status code from each call to an RFmx function to determine if an error has occurred.<br><br>To obtain a text description of the status code and additional information about the error condition, call the [RFmxInstr_GetError](javascript:LaunchMergedHelp\('rfmxinstr.chm', 'rfmxinstrcvi.chm', 'cviRFmxInstr_GetError.html'\)) function.<br><br>The general meaning of the status code is as follows:|

|**Value**|**Meaning**|
| :-: | :-: |
|0|Success|
|Positive Values|Warnings|
|Negative Values|Errors|

||||
| :- | :- | :- |
||||

# Calibration Utility

# **RFmxInstr\_GetSelfCalibrateLastDateAndTime**
int32 \_\_stdcall RFmxInstr\_GetSelfCalibrateLastDateAndTime( niRFmxInstrHandle instrumentHandle, char selectorString[], int64 selfCalibrateStep, CVIAbsoluteTime\* timestamp ); 
## **Purpose**
Returns the date and time of the last successful self-calibration. On a MIMO session, use the Selector String parameter to get the last successful self-calibration date and time for a specific MIMO port.

Supported Devices: PXIe-5644/5645/5646, PXIe-5663/5663E/5665/5668, PXIe-5820/5830/5831/5832/5840/5841 

|![](Aspose.Words.3bb933b4-d408-4fa7-9d04-7e8397b23db3.001.png)|**Note** For PXIe-5644/5645/5646 devices, you must select RFMXINSTR\_VAL\_SELF\_CAL\_STEP\_IMAGE\_SUPPRESSION for the **selfCalibrateStep** parameter. |
| :- | :- |
## **Parameters**

|*Input*|||
| :- | :- | :- |
|Name|Type|Description|
|instrumentHandle|niRFmxInstrHandle|Identifies the instrument session. This parameter is obtained from the RFmxInstr_Initialize function or the RFmxInstr_InitializeFromNIRFSASessionArray function. |
|selectorString|char[]|<p>Specifies a Selector String comprising of a MIMO port on a MIMO session.<br><br><br>**example:**<br>""<br>"port::myrfsa1/0" </p><p>You can use the RFmxInstr_BuildPortString2 function to build the selector string.</p>|
|selfCalibrateStep|int64|Specifies the self-calibration step to query for the last successful self-calibration date and time data. |

|RFMXINSTR\_VAL\_SELF\_CAL\_STEP\_PRESELECTOR\_ALIGNMENT (1)|Selects the Preselector Alignment self-calibration step. |
| :- | :- |
|RFMXINSTR\_VAL\_SELF\_CAL\_STEP\_GAIN\_REFERENCE (2)|Selects the Gain Reference self-calibration step. |
|RFMXINSTR\_VAL\_SELF\_CAL\_STEP\_IF\_FLATNESS (4)|Selects the IF Flatness self-calibration step. |
|RFMXINSTR\_VAL\_SELF\_CAL\_STEP\_DIGITIZER\_SELF\_CAL (8)|Selects the Digitizer Self Cal self-calibration step. |
|RFMXINSTR\_VAL\_SELF\_CAL\_STEP\_LO\_SELF\_CAL (10)|Selects the LO Self Cal self-calibration step. |
|RFMXINSTR\_VAL\_SELF\_CAL\_STEP\_AMPLITUDE\_ACCURACY (20)|Selects the Amplitude Accuracy self-calibration step. |
|RFMXINSTR\_VAL\_SELF\_CAL\_STEP\_RESIDUAL\_LO\_POWER (40)|Selects the Residual LO Power self-calibration step. |
|RFMXINSTR\_VAL\_SELF\_CAL\_STEP\_IMAGE\_SUPPRESSION (80)|Selects the Image Suppression self-calibration step.|
|RFMXINSTR\_VAL\_SELF\_CAL\_STEP\_SYNTHESIZER\_ALIGNMENT (100)|Selects the Synthesizer Alignment self-calibration step. |
|RFMXINSTR\_VAL\_SELF\_CAL\_STEP\_DC\_OFFSET (200)|Selects the DC Offset self-calibration step.|

||||
| :- | :- | :- |
|*Output*|||
|Name|Type|Description|
|timestamp|CVIAbsoluteTime\*|Returns the date and time of the last successful self-calibration in the NI-BTF format. Use the utility functions RFmxInstr\_ValuesFromTimestamp or RFmxInstr\_TimestampFromValues to convert to or from seconds.|
## **Return Value**

|Name|Type|Description|
| :- | :- | :- |
|status|int32|Returns the status code of this operation. The status code either indicates success or describes an error or warning condition. Examine the status code from each call to an RFmx function to determine if an error has occurred.<br><br>To obtain a text description of the status code and additional information about the error condition, call the [RFmxInstr_GetError](javascript:LaunchMergedHelp\('rfmxinstr.chm', 'rfmxinstrcvi.chm', 'cviRFmxInstr_GetError.html'\)) function.<br><br>The general meaning of the status code is as follows:|

|**Value**|**Meaning**|
| :-: | :-: |
|0|Success|
|Positive Values|Warnings|
|Negative Values|Errors|

||||
| :- | :- | :- |
||||

# **RFmxInstr\_GetSelfCalibrateLastTemperature**
int32 \_\_stdcall RFmxInstr\_GetSelfCalibrateLastTemperature( niRFmxInstrHandle instrumentHandle, char selectorString[], int64 selfCalibrateStep, float64\* temperature ); 
## **Purpose**
Returns the temperature at the last successful self-calibration. On a MIMO session, use the Selector String parameter to get the last successful self-calibration temperature for a specific MIMO port.

Supported Devices: PXIe-5644/5645/5646, PXIe-5663/5663E/5665/5668, PXIe-5820/5830/5831 (IF only)/5832 (IF only)/5840/5841 

|![](Aspose.Words.3bb933b4-d408-4fa7-9d04-7e8397b23db3.001.png)|**Note** For PXIe-5644/5645/5646 devices, you must select RFMXINSTR\_VAL\_SELF\_CAL\_STEP\_IMAGE\_SUPPRESSION for the **selfCalibrateStep** parameter. |
| :- | :- |
## **Parameters**

|*Input*|||
| :- | :- | :- |
|Name|Type|Description|
|instrumentHandle|niRFmxInstrHandle|Identifies the instrument session. This parameter is obtained from the RFmxInstr_Initialize function or the RFmxInstr_InitializeFromNIRFSASessionArray function. |
|selectorString|char[]|<p>Specifies a Selector String comprising of a MIMO port on a MIMO session.<br><br><br>**example:**<br>""<br>"port::myrfsa1/0" </p><p>You can use the RFmxInstr_BuildPortString2 function to build the selector string.</p>|
|selfCalibrateStep|int64|Specifies the self-calibration step to query for the last successful self-calibration temperature data. |

|RFMXINSTR\_VAL\_SELF\_CAL\_STEP\_PRESELECTOR\_ALIGNMENT (1)|Selects the Preselector Alignment self-calibration step. |
| :- | :- |
|RFMXINSTR\_VAL\_SELF\_CAL\_STEP\_GAIN\_REFERENCE (2)|Selects the Gain Reference self-calibration step. |
|RFMXINSTR\_VAL\_SELF\_CAL\_STEP\_IF\_FLATNESS (4)|Selects the IF Flatness self-calibration step. |
|RFMXINSTR\_VAL\_SELF\_CAL\_STEP\_DIGITIZER\_SELF\_CAL (8)|Selects the Digitizer Self Cal self-calibration step. |
|RFMXINSTR\_VAL\_SELF\_CAL\_STEP\_LO\_SELF\_CAL (10)|Selects the LO Self Cal self-calibration step. |
|RFMXINSTR\_VAL\_SELF\_CAL\_STEP\_AMPLITUDE\_ACCURACY (20)|Selects the Amplitude Accuracy self-calibration step. |
|RFMXINSTR\_VAL\_SELF\_CAL\_STEP\_RESIDUAL\_LO\_POWER (40)|Selects the Residual LO Power self-calibration step. |
|RFMXINSTR\_VAL\_SELF\_CAL\_STEP\_IMAGE\_SUPPRESSION (80)|Selects the Image Suppression self-calibration step.|
|RFMXINSTR\_VAL\_SELF\_CAL\_STEP\_SYNTHESIZER\_ALIGNMENT (100)|Selects the Synthesizer Alignment self-calibration step. |
|RFMXINSTR\_VAL\_SELF\_CAL\_STEP\_DC\_OFFSET (200)|Selects the DC Offset self-calibration step.|

||||
| :- | :- | :- |
|*Output*|||
|Name|Type|Description|
|temperature|float64\*|Returns the temperature at the last self-calibration. This value is expresed in degree Celsius.|
## **Return Value**

|Name|Type|Description|
| :- | :- | :- |
|status|int32|Returns the status code of this operation. The status code either indicates success or describes an error or warning condition. Examine the status code from each call to an RFmx function to determine if an error has occurred.<br><br>To obtain a text description of the status code and additional information about the error condition, call the [RFmxInstr_GetError](javascript:LaunchMergedHelp\('rfmxinstr.chm', 'rfmxinstrcvi.chm', 'cviRFmxInstr_GetError.html'\)) function.<br><br>The general meaning of the status code is as follows:|

|**Value**|**Meaning**|
| :-: | :-: |
|0|Success|
|Positive Values|Warnings|
|Negative Values|Errors|

||||
| :- | :- | :- |
||||


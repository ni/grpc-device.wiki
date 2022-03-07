# Configuration Functions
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
|status|int32|Returns the status code of this operation. The status code either indicates success or describes an error or warning condition. Examine the status code from each call to an RFmx function to determine if an error has occurred.<br><br>To obtain a text description of the status code and additional information about the error condition, call the RFmxInstr_GetError) function.<br><br>The general meaning of the status code is as follows:|

|**Value**|**Meaning**|
| :-: | :-: |
|0|Success|
|Positive Values|Warnings|
|Negative Values|Errors|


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
|status|int32|Returns the status code of this operation. The status code either indicates success or describes an error or warning condition. Examine the status code from each call to an RFmx function to determine if an error has occurred.<br><br>To obtain a text description of the status code and additional information about the error condition, call the RFmxInstr_GetError) function.<br><br>The general meaning of the status code is as follows:|

|**Value**|**Meaning**|
| :-: | :-: |
|0|Success|
|Positive Values|Warnings|
|Negative Values|Errors|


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
|status|int32|Returns the status code of this operation. The status code either indicates success or describes an error or warning condition. Examine the status code from each call to an RFmx function to determine if an error has occurred.<br><br>To obtain a text description of the status code and additional information about the error condition, call the RFmxInstr_GetError) function.<br><br>The general meaning of the status code is as follows:|

|**Value**|**Meaning**|
| :-: | :-: |
|0|Success|
|Positive Values|Warnings|
|Negative Values|Errors|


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
|status|int32|Returns the status code of this operation. The status code either indicates success or describes an error or warning condition. Examine the status code from each call to an RFmx function to determine if an error has occurred.<br><br>To obtain a text description of the status code and additional information about the error condition, call the RFmxInstr_GetError) function.<br><br>The general meaning of the status code is as follows:|

|**Value**|**Meaning**|
| :-: | :-: |
|0|Success|
|Positive Values|Warnings|
|Negative Values|Errors|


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
|status|int32|Returns the status code of this operation. The status code either indicates success or describes an error or warning condition. Examine the status code from each call to an RFmx function to determine if an error has occurred.<br><br>To obtain a text description of the status code and additional information about the error condition, call the RFmxInstr_GetError) function.<br><br>The general meaning of the status code is as follows:|

|**Value**|**Meaning**|
| :-: | :-: |
|0|Success|
|Positive Values|Warnings|
|Negative Values|Errors|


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
|status|int32|Returns the status code of this operation. The status code either indicates success or describes an error or warning condition. Examine the status code from each call to an RFmx function to determine if an error has occurred.<br><br>To obtain a text description of the status code and additional information about the error condition, call the RFmxInstr_GetError) function.<br><br>The general meaning of the status code is as follows:|

|**Value**|**Meaning**|
| :-: | :-: |
|0|Success|
|Positive Values|Warnings|
|Negative Values|Errors|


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

|![](Aspose.Words.3bb933b4-d408-4fa7-9d04-7e8397b23db3.001.png)|**Note** For PXIe-5830/5831/5832 devices, port names should also be specified along with Calplane names. Hence, the valid selector string is "calplane::<calplaneName>/port::<portName>". If you specify "port::all", all ports are considered configured. For a MIMO port, the valid selector string is "calplane::<calplaneName>/port::<deviceName>/<channelNumber>/<portName>". If you specify "port::all", all MIMO ports are considered configured. Use RFmxInstr_GetAvailablePorts function to get the valid port names. |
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
|status|int32|Returns the status code of this operation. The status code either indicates success or describes an error or warning condition. Examine the status code from each call to an RFmx function to determine if an error has occurred.<br><br>To obtain a text description of the status code and additional information about the error condition, call the RFmxInstr_GetError) function.<br><br>The general meaning of the status code is as follows:|

|**Value**|**Meaning**|
| :-: | :-: |
|0|Success|
|Positive Values|Warnings|
|Negative Values|Errors|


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

|![](Aspose.Words.3bb933b4-d408-4fa7-9d04-7e8397b23db3.001.png)|**Note** For PXIe-5830/5831/5832 devices, port names should also be specified along with Calplane names. Hence, the valid selector string is "calplane::<calplaneName>/port::<portName>". If you specify "port::all", all ports are considered configured. For a MIMO port, the valid selector string is "calplane::<calplaneName>/port::<deviceName>/<channelNumber>/<portName>". If you specify "port::all", all MIMO ports are considered configured. Use RFmxInstr_GetAvailablePorts function to get the valid port names. |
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
|status|int32|Returns the status code of this operation. The status code either indicates success or describes an error or warning condition. Examine the status code from each call to an RFmx function to determine if an error has occurred.<br><br>To obtain a text description of the status code and additional information about the error condition, call the RFmxInstr_GetError) function.<br><br>The general meaning of the status code is as follows:|

|**Value**|**Meaning**|
| :-: | :-: |
|0|Success|
|Positive Values|Warnings|
|Negative Values|Errors|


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

|![](Aspose.Words.3bb933b4-d408-4fa7-9d04-7e8397b23db3.001.png)|**Note** For PXIe-5830/5831/5832 devices, port names should also be specified along with Calplane names. Hence, the valid selector string is "calplane::<calplaneName>/port::<portName>". If you specify "port::all", all ports are considered configured. For a MIMO port, the valid selector string is "calplane::<calplaneName>/port::<deviceName>/<channelNumber>/<portName>". If you specify "port::all", all MIMO ports are considered configured. Use RFmxInstr_GetAvailablePorts function to get the valid port names. |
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
|status|int32|Returns the status code of this operation. The status code either indicates success or describes an error or warning condition. Examine the status code from each call to an RFmx function to determine if an error has occurred.<br><br>To obtain a text description of the status code and additional information about the error condition, call the RFmxInstr_GetError) function.<br><br>The general meaning of the status code is as follows:|

|**Value**|**Meaning**|
| :-: | :-: |
|0|Success|
|Positive Values|Warnings|
|Negative Values|Errors|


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

|![](Aspose.Words.3bb933b4-d408-4fa7-9d04-7e8397b23db3.001.png)|**Note** For PXIe-5830/5831/5832 devices, port names should also be specified along with Calplane names. Hence, the valid selector string is "calplane::<calplaneName>/port::<portName>". If you specify "port::all", all ports are considered configured. For a MIMO port, the valid selector string is "calplane::<calplaneName>/port::<deviceName>/<channelNumber>/<portName>". If you specify "port::all", all MIMO ports are considered configured. Use RFmxInstr_GetAvailablePorts function to get the valid port names. |
| :- | :- |

||||
| :- | :- | :- |
|tableName|char[]|Specifies the name to be associated with either the S-parameter table or the external attenuation table within a calibration plane. Provide a unique name, such as "table1" to configure the table. <br><br><br>**example:**<br>""<br>"table1"|
## **Return Value**

|Name|Type|Description|
| :- | :- | :- |
|status|int32|Returns the status code of this operation. The status code either indicates success or describes an error or warning condition. Examine the status code from each call to an RFmx function to determine if an error has occurred.<br><br>To obtain a text description of the status code and additional information about the error condition, call the RFmxInstr_GetError) function.<br><br>The general meaning of the status code is as follows:|

|**Value**|**Meaning**|
| :-: | :-: |
|0|Success|
|Positive Values|Warnings|
|Negative Values|Errors|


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

|![](Aspose.Words.3bb933b4-d408-4fa7-9d04-7e8397b23db3.001.png)|**Note** For PXIe-5830/5831/5832 devices, port names should also be specified along with Calplane names. Hence, the valid selector string is "calplane::<calplaneName>/port::<portName>". If you specify "port::all", all ports are considered configured. For a MIMO port, the valid selector string is "calplane::<calplaneName>/port::<deviceName>/<channelNumber>/<portName>". If you specify "port::all", all MIMO ports are considered configured. Use RFmxInstr_GetAvailablePorts function to get the valid port names. |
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
|status|int32|Returns the status code of this operation. The status code either indicates success or describes an error or warning condition. Examine the status code from each call to an RFmx function to determine if an error has occurred.<br><br>To obtain a text description of the status code and additional information about the error condition, call the RFmxInstr_GetError) function.<br><br>The general meaning of the status code is as follows:|

|**Value**|**Meaning**|
| :-: | :-: |
|0|Success|
|Positive Values|Warnings|
|Negative Values|Errors|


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

|![](Aspose.Words.3bb933b4-d408-4fa7-9d04-7e8397b23db3.001.png)|**Note** For PXIe-5830/5831/5832 devices, port names should also be specified along with Calplane names. Hence, the valid selector string is "calplane::<calplaneName>/port::<portName>". If you specify "port::all", all ports are considered configured. For a MIMO port, the valid selector string is "calplane::<calplaneName>/port::<deviceName>/<channelNumber>/<portName>". If you specify "port::all", all MIMO ports are considered configured. Use RFmxInstr_GetAvailablePorts function to get the valid port names. |
| :- | :- |

||||
| :- | :- | :- |
|tableName|char[]|Specifies the name to be associated with either the S-parameter table or the external attenuation table within a calibration plane. Provide a unique name, such as "table1" to configure the table. <br><br><br>**example:**<br>""<br>"table1"|
## **Return Value**

|Name|Type|Description|
| :- | :- | :- |
|status|int32|Returns the status code of this operation. The status code either indicates success or describes an error or warning condition. Examine the status code from each call to an RFmx function to determine if an error has occurred.<br><br>To obtain a text description of the status code and additional information about the error condition, call the RFmxInstr_GetError) function.<br><br>The general meaning of the status code is as follows:|

|**Value**|**Meaning**|
| :-: | :-: |
|0|Success|
|Positive Values|Warnings|
|Negative Values|Errors|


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

|![](Aspose.Words.3bb933b4-d408-4fa7-9d04-7e8397b23db3.001.png)|**Note** For PXIe-5830/5831/5832 devices, port names should also be specified along with Calplane names. Hence, the valid selector string is "calplane::<calplaneName>/port::<portName>". If you specify "port::all", all ports are considered configured. For a MIMO port, the valid selector string is "calplane::<calplaneName>/port::<deviceName>/<channelNumber>/<portName>". If you specify "port::all", all MIMO ports are considered configured. Use RFmxInstr_GetAvailablePorts function to get the valid port names. |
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
|status|int32|Returns the status code of this operation. The status code either indicates success or describes an error or warning condition. Examine the status code from each call to an RFmx function to determine if an error has occurred.<br><br>To obtain a text description of the status code and additional information about the error condition, call the RFmxInstr_GetError) function.<br><br>The general meaning of the status code is as follows:|

|**Value**|**Meaning**|
| :-: | :-: |
|0|Success|
|Positive Values|Warnings|
|Negative Values|Errors|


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
|selectorString|char[]|Specifies a Selector String) comprising of the signal name and calibration plane name. This input accepts the calibration plane name with the "calplane::" prefix. If you do not specify the calibration plane name, the default calibration plane instance is used. On a MIMO session, you must use "port::<deviceName>/<channelNumber>" as part of the selector string to read the external attenuation table actual value for the specified port. If you do not specify the signal name, the value is returned for the last committed signal instance. <br><br><br>**example:**<br>""<br>"signal::sig1"<br>"calplane::plane0"<br>"signal::sig1/calplane::plane0"<br>"port::rfsa1/0"<br>"signal::sig1/port::rfsa1/0"<br>"calplane::plane0/port::rfsa1/0"<br>"signal::sig1/calplane::plane0/port::rfsa1/0"|
|*Output*|||
|Name|Type|Description|
|externalAttenuation|float64\*|Returns the external attenuation table actual value applied to the measurements for a specified signal and calibration plane. This further includes interpolation of the external attenuation table based on the specified signal. On a MIMO session, this value corresponds to a specified port. This value is expressed in dB. |
## **Return Value**

|Name|Type|Description|
| :- | :- | :- |
|status|int32|Returns the status code of this operation. The status code either indicates success or describes an error or warning condition. Examine the status code from each call to an RFmx function to determine if an error has occurred.<br><br>To obtain a text description of the status code and additional information about the error condition, call the RFmxInstr_GetError) function.<br><br>The general meaning of the status code is as follows:|

|**Value**|**Meaning**|
| :-: | :-: |
|0|Success|
|Positive Values|Warnings|
|Negative Values|Errors|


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

|![](Aspose.Words.3bb933b4-d408-4fa7-9d04-7e8397b23db3.001.png)|**Note** For PXIe-5830/5831/5832 devices, port names should also be specified along with Calplane names. Hence, the valid selector string is "calplane::<calplaneName>/port::<portName>". If you specify "port::all", all ports are considered configured. For a MIMO port, the valid selector string is "calplane::<calplaneName>/port::<deviceName>/<channelNumber>/<portName>". If you specify "port::all", all MIMO ports are considered configured. Use RFmxInstr_GetAvailablePorts function to get the valid port names. |
| :- | :- |

||||
| :- | :- | :- |
|sParameterType|int32|Returns the type of S-parameter which is applied to measurements on the specified port of a Calplane.|
## **Return Value**

|Name|Type|Description|
| :- | :- | :- |
|status|int32|Returns the status code of this operation. The status code either indicates success or describes an error or warning condition. Examine the status code from each call to an RFmx function to determine if an error has occurred.<br><br>To obtain a text description of the status code and additional information about the error condition, call the RFmxInstr_GetError) function.<br><br>The general meaning of the status code is as follows:|

|**Value**|**Meaning**|
| :-: | :-: |
|0|Success|
|Positive Values|Warnings|
|Negative Values|Errors|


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

|![](Aspose.Words.3bb933b4-d408-4fa7-9d04-7e8397b23db3.001.png)|**Note** For PXIe-5830/5831/5832 devices, port names should also be specified along with Calplane names. Hence, the valid selector string is "calplane::<calplaneName>/port::<portName>". If you specify "port::all", all ports are considered configured. For a MIMO port, the valid selector string is "calplane::<calplaneName>/port::<deviceName>/<channelNumber>/<portName>". If you specify "port::all", all ports are considered configured. Use RFmxInstr_GetAvailablePorts function to get the valid port names. |
| :- | :- |

||||
| :- | :- | :- |
|tableName|char[]|Specifies the name to be associated with external attenuation table within a calibration plane. Provide a unique name, such as "table1" to configure the table. <br><br><br>**example:**<br>""<br>"table1"|
## **Return Value**

|Name|Type|Description|
| :- | :- | :- |
|status|int32|Returns the status code of this operation. The status code either indicates success or describes an error or warning condition. Examine the status code from each call to an RFmx function to determine if an error has occurred.<br><br>To obtain a text description of the status code and additional information about the error condition, call the RFmxInstr_GetError) function.<br><br>The general meaning of the status code is as follows:|

|**Value**|**Meaning**|
| :-: | :-: |
|0|Success|
|Positive Values|Warnings|
|Negative Values|Errors|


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

|![](Aspose.Words.3bb933b4-d408-4fa7-9d04-7e8397b23db3.001.png)|**Note** For PXIe-5830/5831/5832 devices, port names should also be specified along with Calplane names. Hence, the valid selector string is "calplane::<calplaneName>/port::<portName>". If you specify "port::all", all ports are considered configured. For a MIMO port, the valid selector string is "calplane::<calplaneName>/port::<deviceName>/<channelNumber>/<portName>". If you specify "port::all", all MIMO ports are considered configured. Use RFmxInstr_GetAvailablePorts function to get the valid port names. |
| :- | :- |

||||
| :- | :- | :- |
|tableName|char[]|Specifies the name to be associated with external attenuation table within a calibration plane. Provide a unique name, such as "table1" to configure the table. <br><br><br>**example:**<br>""<br>"table1"|
## **Return Value**

|Name|Type|Description|
| :- | :- | :- |
|status|int32|Returns the status code of this operation. The status code either indicates success or describes an error or warning condition. Examine the status code from each call to an RFmx function to determine if an error has occurred.<br><br>To obtain a text description of the status code and additional information about the error condition, call the RFmxInstr_GetError) function.<br><br>The general meaning of the status code is as follows:|

|**Value**|**Meaning**|
| :-: | :-: |
|0|Success|
|Positive Values|Warnings|
|Negative Values|Errors|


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

|![](Aspose.Words.3bb933b4-d408-4fa7-9d04-7e8397b23db3.001.png)|**Note** For PXIe-5830/5831/5832 devices, port names should also be specified along with Calplane names. Hence, the valid selector string is "calplane::<calplaneName>/port::<portName>". If you specify "port::all", all ports are considered configured. For a MIMO port, the valid selector string is "calplane::<calplaneName>/port::<deviceName>/<channelNumber>/<portName>". If you specify "port::all", all MIMO ports are considered configured. Use RFmxInstr_GetAvailablePorts function to get the valid port names. |
| :- | :- |

||||
| :- | :- | :- |
## **Return Value**

|Name|Type|Description|
| :- | :- | :- |
|status|int32|Returns the status code of this operation. The status code either indicates success or describes an error or warning condition. Examine the status code from each call to an RFmx function to determine if an error has occurred.<br><br>To obtain a text description of the status code and additional information about the error condition, call the RFmxInstr_GetError) function.<br><br>The general meaning of the status code is as follows:|

|**Value**|**Meaning**|
| :-: | :-: |
|0|Success|
|Positive Values|Warnings|
|Negative Values|Errors|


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
|status|int32|Returns the status code of this operation. The status code either indicates success or describes an error or warning condition. Examine the status code from each call to an RFmx function to determine if an error has occurred.<br><br>To obtain a text description of the status code and additional information about the error condition, call the RFmxInstr_GetError) function.<br><br>The general meaning of the status code is as follows:|

|**Value**|**Meaning**|
| :-: | :-: |
|0|Success|
|Positive Values|Warnings|
|Negative Values|Errors|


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
|status|int32|Returns the status code of this operation. The status code either indicates success or describes an error or warning condition. Examine the status code from each call to an RFmx function to determine if an error has occurred.<br><br>To obtain a text description of the status code and additional information about the error condition, call the RFmxInstr_GetError) function.<br><br>The general meaning of the status code is as follows:|

|**Value**|**Meaning**|
| :-: | :-: |
|0|Success|
|Positive Values|Warnings|
|Negative Values|Errors|

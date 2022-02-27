# Configuration Functions
  - [**Configure RF**](#configure-rf)
    - [**RFmxLTE\_CfgFrequency**](#RFmxLTE_CfgFrequency)
    - [**RFmxLTE\_CfgFrequencyReference**](#RFmxLTE_CfgFrequencyReference)
    - [**RFmxLTE\_CfgFrequencyEARFCN**](#RFmxLTE_CfgFrequencyEARFCN)
  - [**RFmxLTE\_CfgReferenceLevel**](#RFmxLTE_CfgReferenceLevel)
  - [**RFmxLTE\_CfgExternalAttenuation**](#RFmxLTE_CfgExternalAttenuation)
  - [**RFmxLTE\_CfgRFAttenuation**](#RFmxLTE_CfgRFAttenuation)
  - [**RFmxLTE\_CfgMechanicalAttenuation**](#RFmxLTE_CfgMechanicalAttenuation)
  - [**RFmxLTE\_AutoLevel**](#RFmxLTE_AutoLevel)
  - [**Trigger**](#trigger)
    - [**RFmxLTE\_DisableTrigger**](#RFmxLTE_DisableTrigger)
    - [**RFmxLTE\_CfgDigitalEdgeTrigger**](#RFmxLTE_CfgDigitalEdgeTrigger)
    - [**RFmxLTE\_CfgIQPowerEdgeTrigger**](#RFmxLTE_CfgIQPowerEdgeTrigger)
    - [**RFmxLTE\_CfgSoftwareEdgeTrigger**](#RFmxLTE_CfgSoftwareEdgeTrigger)
  - [**RFmxLTE\_SendSoftwareEdgeTrigger**](#RFmxLTE_SendSoftwareEdgeTrigger)
  - [**RFmxLTE\_CfgLinkDirection**](#RFmxLTE_CfgLinkDirection)
  - [**RFmxLTE\_CfgDuplexScheme**](#RFmxLTE_CfgDuplexScheme)
  - [**RFmxLTE\_CfgeNodeBCategory**](#RFmxLTE_CfgeNodeBCategory)
  - [**RFmxLTE\_CfgNumberOfDUTAntennas**](#RFmxLTE_CfgNumberOfDUTAntennas)
  - [**RFmxLTE\_CfgTransmitAntennaToAnalyze**](#RFmxLTE_CfgTransmitAntennaToAnalyze)
  - [**RFmxLTE\_CfgNumberOfSubblocks**](#RFmxLTE_CfgNumberOfSubblocks)
  - [**RFmxLTE\_CfgSubblockFrequencyDefinition**](#RFmxLTE_CfgSubblockFrequencyDefinition)
  - [**RFmxLTE\_CfgBand**](#RFmxLTE_CfgBand)
  - [**RFmxLTE\_CfgComponentCarrierSpacing**](#RFmxLTE_CfgComponentCarrierSpacing)
  - [**RFmxLTE\_CfgNumberOfComponentCarriers**](#RFmxLTE_CfgNumberOfComponentCarriers)
  - [**RFmxLTE\_CfgComponentCarrier**](#RFmxLTE_CfgComponentCarrier)
  - [**RFmxLTE\_CfgAutoResourceBlockDetectionEnabled**](#RFmxLTE_CfgAutoResourceBlockDetectionEnabled)
  - [**RFmxLTE\_CfgAutoDMRSDetectionEnabled**](#RFmxLTE_CfgAutoDMRSDetectionEnabled)
  - [**RFmxLTE\_CfgDownlinkTestModel**](#RFmxLTE_CfgDownlinkTestModel)
  - [**RFmxLTE\_CfgDownlinkAutoCellIDDetectionEnabled**](#RFmxLTE_CfgDownlinkAutoCellIDDetectionEnabled)
  - [**Ch Configuration**](#ch-configuration)
    - [**Uplink**](#uplink-configuration)
      - [**RFmxLTE\_CfgPUSCHModulationType**](#RFmxLTE_CfgPUSCHModulationType)
      - [**RFmxLTE\_CfgPUSCHResourceBlocks**](#RFmxLTE_CfgPUSCHResourceBlocks)
      - [**RFmxLTE\_CfgNumberOfPUSCHResourceBlockClusters**](#RFmxLTE_CfgNumberOfPUSCHResourceBlockClusters)
      - [**RFmxLTE\_BuildSubblockString**](#RFmxLTE_BuildSubblockString)
      - [**RFmxLTE\_BuildCarrierString**](#RFmxLTE_BuildCarrierString)
      - [**RFmxLTE\_BuildClusterString**](#RFmxLTE_BuildClusterString)
    - [**Downlink**](#downlink-configuration)
      - [**RFmxLTE\_CfgDownlinkChannelConfigurationMode**](#RFmxLTE_CfgDownlinkChannelConfigurationMode)
      - [**RFmxLTE\_CfgDownlinkAutoChannelDetection**](#RFmxLTE_CfgDownlinkAutoChannelDetection)
      - [**RFmxLTE\_CfgCellSpecificRatio**](#RFmxLTE_CfgCellSpecificRatio)
      - [**RFmxLTE\_CfgDownlinkSynchronizationSignal**](#RFmxLTE_CfgDownlinkSynchronizationSignal)
      - [**RFmxLTE\_CfgPBCH**](#RFmxLTE_CfgPBCH)
      - [**RFmxLTE\_CfgPDCCH**](#RFmxLTE_CfgPDCCH)
      - [**RFmxLTE\_CfgDownlinkNumberOfSubframes**](#RFmxLTE_CfgDownlinkNumberOfSubframes)
      - [**RFmxLTE\_CfgPCFICH**](#RFmxLTE_CfgPCFICH)
      - [**RFmxLTE\_CfgPHICH**](#RFmxLTE_CfgPHICH)
      - [**RFmxLTE\_CfgNumberOfPDSCHChannels**](#RFmxLTE_CfgNumberOfPDSCHChannels)
      - [**RFmxLTE\_CfgPDSCH**](#RFmxLTE_CfgPDSCH)
      - [**RFmxLTE\_BuildSubblockString**](#RFmxLTE_BuildSubblockString)
      - [**RFmxLTE\_BuildCarrierString**](#RFmxLTE_BuildCarrierString)
      - [**RFmxLTE\_BuildSubframeString**](#RFmxLTE_BuildSubframeString)
    - [**SideLink**](#sidelink-configuration)
      - [**RFmxLTE\_CfgPSSCHModulationType**](#RFmxLTE_CfgPSSCHModulationType)
      - [**RFmxLTE\_CfgPSSCHResourceBlocks**](#RFmxLTE_CfgPSSCHResourceBlocks)
      - [**RFmxLTE\_BuildSubblockString**](#RFmxLTE_BuildSubblockString)
      - [**RFmxLTE\_BuildCarrierString**](#RFmxLTE_BuildCarrierString)
  - [**NB IoT**](#nbiot-configuration)
    - [**RFmxLTE\_CfgNBIoTComponentCarrier**](#RFmxLTE_CfgNBIoTComponentCarrier)
    - [**RFmxLTE\_CfgNPUSCHFormat**](#RFmxLTE_CfgNPUSCHFormat)
    - [**RFmxLTE\_CfgAutoNPUSCHChannelDetectionEnabled**](#RFmxLTE_CfgAutoNPUSCHChannelDetectionEnabled)
    - [**RFmxLTE\_CfgNPUSCHTones**](#RFmxLTE_CfgNPUSCHTones)
    - [**RFmxLTE\_CfgNPUSCHStartingSlot**](#RFmxLTE_CfgNPUSCHStartingSlot)
    - [**RFmxLTE\_CfgNPUSCHDMRS**](#RFmxLTE_CfgNPUSCHDMRS)
  - [**RFmxLTE\_CfgEMTCAnalysisEnabled**](#RFmxLTE_CfgEMTCAnalysisEnabled)
  - [**Array Configuration**](#lte-array-configuration)
    - [**RFmxLTE\_CfgComponentCarrierArray**](#RFmxLTE_CfgComponentCarrierArray)
    - [**RFmxLTE\_CfgDownlinkTestModelArray**](#RFmxLTE_CfgDownlinkTestModelArray)
  - [**RFmxLTE\_BuildSubblockString**](#RFmxLTE_BuildSubblockString)
  - [**RFmxLTE\_BuildCarrierString**](#RFmxLTE_BuildCarrierString)
  - [**RFmxLTE\_BuildClusterString**](#RFmxLTE_BuildClusterString)
  - [**ModAcc**](#modacc-configuration)
    - [**RFmxLTE\_ModAccCfgAveraging**](#RFmxLTE_ModAccCfgAveraging)
    - [**RFmxLTE\_ModAccCfgSynchronizationModeAndInterval**](#RFmxLTE_ModAccCfgSynchronizationModeAndInterval)
    - [**RFmxLTE\_ModAccCfgEVMUnit**](#RFmxLTE_ModAccCfgEVMUnit)
    - [**RFmxLTE\_ModAccCfgFFTWindowOffset**](#RFmxLTE_ModAccCfgFFTWindowOffset)
    - [**RFmxLTE\_ModAccCfgCommonClockSourceEnabled**](#RFmxLTE_ModAccCfgCommonClockSourceEnabled)
    - [**RFmxLTE\_ModAccCfgFFTWindowPosition**](#RFmxLTE_ModAccCfgFFTWindowPosition)
    - [**RFmxLTE\_ModAccCfgInBandEmissionMaskType**](#RFmxLTE_ModAccCfgInBandEmissionMaskType)
  - [**ACP**](#acp-configuration)
    - [**RFmxLTE\_ACPCfgAveraging**](#RFmxLTE_ACPCfgAveraging)
    - [**RFmxLTE\_ACPCfgSweepTime**](#RFmxLTE_ACPCfgSweepTime)
    - [**RFmxLTE\_ACPCfgNoiseCompensationEnabled**](#RFmxLTE_ACPCfgNoiseCompensationEnabled)
    - [**RFmxLTE\_ACPCfgMeasurementMethod**](#RFmxLTE_ACPCfgMeasurementMethod)
    - [**RFmxLTE\_ACPCfgConfigurableNumberOfOffsetsEnabled**](#RFmxLTE_ACPCfgConfigurableNumberOfOffsetsEnabled)
    - [**RFmxLTE\_ACPCfgUTRAAndEUTRAOffsets**](#RFmxLTE_ACPCfgUTRAAndEUTRAOffsets)
    - [**RFmxLTE\_ACPCfgNumberOfUTRAOffsets**](#RFmxLTE_ACPCfgNumberOfUTRAOffsets)
    - [**RFmxLTE\_ACPCfgNumberOfEUTRAOffsets**](#RFmxLTE_ACPCfgNumberOfEUTRAOffsets)
    - [**RFmxLTE\_ACPCfgNumberOfGSMOffsets**](#RFmxLTE_ACPCfgNumberOfGSMOffsets)
    - [**RFmxLTE\_ACPCfgRBWFilter**](#RFmxLTE_ACPCfgRBWFilter)
    - [**RFmxLTE\_ACPCfgPowerUnits**](#RFmxLTE_ACPCfgPowerUnits)
    - [**RFmxLTE\_ACPValidateNoiseCalibrationData**](#RFmxLTE_ACPValidateNoiseCalibrationData)
    - [**RFmxLTE\_BuildSubblockString**](#RFmxLTE_BuildSubblockString)
  - [**CHP**](#chp-configuration)
    - [**RFmxLTE\_CHPCfgAveraging**](#RFmxLTE_CHPCfgAveraging)
    - [**RFmxLTE\_CHPCfgSweepTime**](#RFmxLTE_CHPCfgSweepTime)
    - [**RFmxLTE\_CHPCfgIntegrationBandwidthType**](#RFmxLTE_CHPCfgIntegrationBandwidthType)
    - [**RFmxLTE\_CHPCfgRBWFilter**](#RFmxLTE_CHPCfgRBWFilter)
    - [**RFmxLTE\_CHPValidateNoiseCalibrationData**](#RFmxLTE_CHPValidateNoiseCalibrationData)
  - [**OBW**](#obw-configuration)
    - [**RFmxLTE\_OBWCfgAveraging**](#RFmxLTE_OBWCfgAveraging)
    - [**RFmxLTE\_OBWCfgSweepTime**](#RFmxLTE_OBWCfgSweepTime)
    - [**RFmxLTE\_OBWCfgRBWFilter**](#RFmxLTE_OBWCfgRBWFilter)
  - [**SEM**](#sem-configuration)
    - [**RFmxLTE\_SEMCfgAveraging**](#RFmxLTE_SEMCfgAveraging)
    - [**RFmxLTE\_SEMCfgSweepTime**](#RFmxLTE_SEMCfgSweepTime)
    - [**RFmxLTE\_SEMCfgUplinkMaskType**](#RFmxLTE_SEMCfgUplinkMaskType)
    - [**RFmxLTE\_SEMCfgDownlinkMask**](#RFmxLTE_SEMCfgDownlinkMask)
    - [**RFmxLTE\_SEMCfgComponentCarrierMaximumOutputPower**](#RFmxLTE_SEMCfgComponentCarrierMaximumOutputPower)
    - [**RFmxLTE\_SEMCfgNumberOfOffsets**](#RFmxLTE_SEMCfgNumberOfOffsets)
    - [**RFmxLTE\_SEMCfgOffsetFrequency**](#RFmxLTE_SEMCfgOffsetFrequency)
    - [**RFmxLTE\_SEMCfgOffsetBandwidthIntegral**](#RFmxLTE_SEMCfgOffsetBandwidthIntegral)
    - [**RFmxLTE\_SEMCfgOffsetRBWFilter**](#RFmxLTE_SEMCfgOffsetRBWFilter)
    - [**RFmxLTE\_SEMCfgOffsetLimitFailMask**](#RFmxLTE_SEMCfgOffsetLimitFailMask)
    - [**RFmxLTE\_SEMCfgOffsetAbsoluteLimit**](#RFmxLTE_SEMCfgOffsetAbsoluteLimit)
    - [**RFmxLTE\_SEMCfgOffsetRelativeLimit**](#RFmxLTE_SEMCfgOffsetRelativeLimit)
    - [**RFmxLTE\_BuildSubblockString**](#RFmxLTE_BuildSubblockString)
    - [**RFmxLTE\_BuildOffsetString**](#RFmxLTE_BuildOffsetString)
    - [**Array Configuration**](#sem-array-configuration)
      - [**RFmxLTE\_SEMCfgComponentCarrierMaximumOutputPowerArray**](#RFmxLTE_SEMCfgComponentCarrierMaximumOutputPowerArray)
      - [**RFmxLTE\_SEMCfgOffsetFrequencyArray**](#RFmxLTE_SEMCfgOffsetFrequencyArray)
      - [**RFmxLTE\_SEMCfgOffsetBandwidthIntegralArray**](#RFmxLTE_SEMCfgOffsetBandwidthIntegralArray)
      - [**RFmxLTE\_SEMCfgOffsetRBWFilterArray**](#RFmxLTE_SEMCfgOffsetRBWFilterArray)
      - [**RFmxLTE\_SEMCfgOffsetLimitFailMaskArray**](#RFmxLTE_SEMCfgOffsetLimitFailMaskArray)
      - [**RFmxLTE\_SEMCfgOffsetAbsoluteLimitArray**](#RFmxLTE_SEMCfgOffsetAbsoluteLimitArray)
      - [**RFmxLTE\_SEMCfgOffsetRelativeLimitArray**](#RFmxLTE_SEMCfgOffsetRelativeLimitArray)
  - [**PVT**](#pvt-configuration)
    - [**RFmxLTE\_PVTCfgAveraging**](#RFmxLTE_PVTCfgAveraging)
    - [**RFmxLTE\_PVTCfgMeasurementMethod**](#RFmxLTE_PVTCfgMeasurementMethod)
    - [**RFmxLTE\_PVTCfgOFFPowerExclusionPeriods**](#RFmxLTE_PVTCfgOFFPowerExclusionPeriods)
  - [**SlotPhase**](#slotphase-configuration)
    - [**RFmxLTE\_SlotPhaseCfgSynchronizationModeAndInterval**](#RFmxLTE_SlotPhaseCfgSynchronizationModeAndInterval)
  - [**SlotPower**](#slotpower-configuration)
    - [**RFmxLTE\_SlotPowerCfgMeasurementInterval**](#RFmxLTE_SlotPowerCfgMeasurementInterval)
# Configure RF

# **RFmxLTE\_CfgFrequency**
int32 \_\_stdcall RFmxLTE\_CfgFrequency (niRFmxInstrHandle instrumentHandle, char selectorString[], float64 centerFrequency);
## **Purpose**
Configures the expected carrier frequency of the RF signal to acquire. The signal analyzer tunes to this frequency. 
Use "subblock<*n*>" as the selector string to configure this function. 
## **Parameters**

|*Input*|||
| :- | :- | :- |
|Name|Type|Description|
|instrumentHandle|niRFmxInstrHandle|Specifies the instrument session. The RFmx obtains this parameter from the RFmxLTE_Initialize) function.|
|selectorString|char[]|Specifies a selector string) comprising of the signal name and the subblock number. If you do not specify the signal name, the default signal instance is used. <br>Example:<br>"subblock0"<br>"signal::sig1/subblock0"<br>You can use the RFmxLTE_BuildSubblockString) function to build the selector string.|
|centerFrequency|float64|Specifies the center frequency of the acquired RF signal for a single carrier. The parameter specifies the reference frequency of the subblock for intra-band carrier aggregation. Depending on the RFMXLTE_ATTR_SUBBLOCK_FREQUENCY_DEFINITION) attribute, the center frequency can either be an absolute frequency or relative to the absolute frequency of the center frequency of the first subblock. All component carrier frequencies within the subblock are defined with respect to this frequency. The default value of this parameter is hardware dependent. |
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

# **RFmxLTE\_CfgFrequencyReference**
int32 \_\_stdcall RFmxLTE\_CfgFrequencyReference (niRFmxInstrHandle instrumentHandle, char channelName[], char frequencyReferenceSource[], float64 frequencyReferenceFrequency); 
## **Purpose**
Configures the Reference Clock and the frequency reference source.

This function is a wrapper over the RFmx Instruments API, and calls the RFmxInstr_CfgFrequencyReference) function.
## **Parameters**

|*Input*|||
| :- | :- | :- |
|Name|Type|Description|
|instrumentHandle|niRFmxInstrHandle|Specifies the instrument session. The RFmx obtains this parameter from the RFmxLTE_Initialize) function.|
|channelName|char[]|Set this parameter to "" (empty string) or NULL. |
|frequencyReferenceSource|char[]|Specifies the frequency reference source. |

|RFMXLTE\_VAL\_ONBOARD\_CLOCK\_STR (OnboardClock)|<p>PXIe-5663/5663E: The RFmx locks the PXIe-5663/5663E to the PXIe-5652 LO source onboard clock. Connect the REF OUT2 connector (if it exists) on the PXIe-5652 to the PXIe-5622 CLK IN terminal. On versions of the PXIe-5663/5663E that lack a REF OUT2 connector on the PXIe-5652, connect the REF IN/OUT connector on the PXIe-5652 to the PXIe-5622 CLK IN terminal. </p><p>PXIe-5665: The RFmx locks the PXIe-5665 to the PXIe-5653 LO source onboard clock. Connect the 100 MHz REF OUT terminal on the PXIe-5653 to the PXIe-5622CLK IN terminal. </p><p>PXIe-5668R: Lock the PXIe-5668 to the PXIe-5653 LO SOURCE onboard clock. Connect the LO2 OUT connector on the PXIe-5606 to the CLK IN connector on the PXIe-5624.</p><p>PXIe-5644/5645/5646: The RFmx locks the device to its onboard clock. </p>|
| :- | :- |
|RFMXLTE\_VAL\_REF\_IN\_STR (RefIn)|<p>PXIe-5663/5663E: Connect the external signal to the PXIe-5652 REF IN/OUT connector. Connect the REF OUT2 connector (if it exists) on the PXIe-5652 to the PXIe-5622 CLK IN terminal. </p><p>PXIe-5665: Connect the external signal to the PXIe-5653 REF IN connector. Connect the 100 MHz REF OUT terminal on the PXIe-5653 to the PXIe-5622 CLK IN connector. If your external clock signal frequency is set to a frequency other than 10 MHz, set the **frequencyReferenceFrequency** parameter according to the frequency of your external clock signal. </p><p>PXIe-5668R: Connect the external signal to the PXIe-5653 REF IN connector. Connect the LO2 OUT on the PXIe-5606 to the CLK IN connector on the PXIe-5622. If your external clock signal frequency is set to a frequency other than 10 MHz, set the **frequencyReferenceFrequency** parameter according to the frequency of your external clock signal. </p><p>PXIe-5644R/5645R/5646R: The RFmx locks the device to the signal at the external REF IN connector. </p>|
|RFMXLTE\_VAL\_PXI\_CLK\_STR(PXI\_Clk)|<p>PXIe-5668R: Lock the PXIe-5653 to the PXI backplane clock. Connect the PXIe-5606 LO2 OUT to the LO2 IN connector on the PXIe-5624R.</p><p>PXIe-5644/5645/5646, PXIe-5663/5663E/5665: The RFmx locks these devices to the PXI backplane clock. </p>|
|RFMXLTE\_VAL\_CLK\_IN\_STR (ClkIn)|<p>PXIe-5663/5663E: The RFmx locks the PXIe-5663/5663E to an external 10 MHz signal. Connect the external signal to the PXIe-5622 CLK IN connector, and connect the PXIe-5622 CLK OUT connector to the REF IN/OUT connector on the PXIe-5652. </p><p>PXIe-5665: The RFmx locks the PXIe-5665 to an external 100 MHz signal. Connect the external signal to the PXIe-5622 CLK IN connector, and connect the PXIe-5622 CLK OUT connector to the REF IN connector on the PXIe-5653. Set the **frequencyReferenceFrequency** parameter to 100 MHz. </p><p>PXIe-5668: Lock the PXIe-5668 to an external 100 MHz signal. Connect the external signal to the CLK IN connector on the PXIe-5624, and connect the PXIe-5624 CLK OUT connector to the REF IN connector on the PXIe-5653. Set the **frequencyReferenceFrequency** parameter to 100 MHz. </p><p>PXIe-5644/5645/5646: This configuration does not apply to the PXIe-5644/5645/5646. </p>|

||||
| :- | :- | :- |
|frequencyReferenceFrequency|float64|Specifies the Reference Clock rate when you set the **frequencyReferenceSource** parameter to RFMXLTE\_VAL\_CLK\_IN\_STR or RFMXLTE\_VAL\_REF\_IN\_STR. This value is expressed in Hz.|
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

# **RFmxLTE\_CfgFrequencyEARFCN**
int32 \_\_stdcall RFmxLTE\_CfgFrequencyEARFCN (niRFmxInstrHandle instrumentHandle, char selectorString[], int32 linkDirection, int32 band, int32 EARFCN);
## **Purpose**
Configures the expected carrier frequency of the RF signal to acquire. The signal analyzer tunes to the E-UTRA absolute radio frequency channel number (EARFCN) frequency. 
Use "subblock<*n*>" as the selector string to configure this function. 
## **Parameters**

|*Input*|||
| :- | :- | :- |
|Name|Type|Description|
|instrumentHandle|niRFmxInstrHandle|Specifies the instrument session. The RFmx obtains this parameter from the RFmxLTE_Initialize) function.|
|selectorString|char[]|Specifies a selector string) comprising of the signal name and the subblock number. If you do not specify the signal name, the default signal instance is used. <br>Example:<br>"subblock0"<br>"signal::sig1/subblock0"<br>You can use the RFmxLTE_BuildSubblockString) function to build the selector string.|
|linkDirection|int32|Specifies the link direction of the received signal. |

|RFMXLTE\_VAL\_LINK\_DIRECTION\_DOWNLINK (0) |The measurement uses 3GPP LTE downlink specification to measure the received signal.|
| :- | :- |
|RFMXLTE\_VAL\_LINK\_DIRECTION\_UPLINK (1) |The measurement uses 3GPP LTE uplink specification to measure the received signal.|

||||
| :- | :- | :- |
|band|int32|Specifies the E-UTRA operating frequency band of a subblock as defined in section 5.2 of the *3GPP TS 36.521* specification. Valid values are from 1 to 255, inclusive. |
|EARFCN|int32|Specifies the evolved universal terrestrial radio access (E-UTRA) absolute radio frequency channel number. |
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

# **RFmxLTE\_CfgReferenceLevel**
int32 \_\_stdcall RFmxLTE\_CfgReferenceLevel (niRFmxInstrHandle instrumentHandle, char selectorString[], float64 referenceLevel);
## **Purpose**
Configures the reference level, which represents the maximum expected power of an RF input signal.
## **Parameters**

|*Input*|||
| :- | :- | :- |
|Name|Type|Description|
|instrumentHandle|niRFmxInstrHandle|Specifies the instrument session. The RFmx obtains this parameter from the RFmxLTE_Initialize) function.|
|selectorString|char[]|Specifies a selector string) comprising of the signal name. If you do not specify the signal name, the default signal instance is used. <br>Example:<br>"signal::sig1"<br>You can use the RFmxLTE_BuildSignalString) function to build the selector string.|
|referenceLevel|float64|Specifies the reference level, which represents the maximum expected power of the RF input signal. This value is expressed in dBm for RF devices and Vpk-pk for baseband devices. The default value of this parameter is hardware dependent. |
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

# **RFmxLTE\_CfgExternalAttenuation**
int32 \_\_stdcall RFmxLTE\_CfgExternalAttenuation (niRFmxInstrHandle instrumentHandle, char selectorString[], float64 externalAttenuation);
## **Purpose**
Specifies the attenuation of a switch or cable connected to the RF IN connector of the signal analyzer.
## **Parameters**

|*Input*|||
| :- | :- | :- |
|Name|Type|Description|
|instrumentHandle|niRFmxInstrHandle|Specifies the instrument session. The RFmx obtains this parameter from the RFmxLTE_Initialize) function.|
|selectorString|char[]|Specifies a selector string) comprising of the signal name. If you do not specify the signal name, the default signal instance is used. <br>Example:<br>"signal::sig1"<br>You can use the RFmxLTE_BuildSignalString) function to build the selector string.|
|externalAttenuation|float64|Specifies the attenuation of a switch or cable connected to the RF IN connector of the signal analyzer. This value is expressed in dB. For more information about attenuation, refer to the RF Attenuation and Signal Levels topic for your device in the *NI RF Vector Signal Analyzers Help*. |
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

# **RFmxLTE\_CfgRFAttenuation**
int32 \_\_stdcall RFmxLTE\_CfgRFAttenuation (niRFmxInstrHandle instrumentHandle, char channelName[], int32 RFAttenuationAuto, float64 RFAttenuationValue);
## **Purpose**
Configures the nominal attenuation and the RFmx setting.

This function is a wrapper over the RFmx Instruments API, and calls the RFmxInstr_CfgRFAttenuation) function.
## **Parameters**

|*Input*|||
| :- | :- | :- |
|Name|Type|Description|
|instrumentHandle|niRFmxInstrHandle|Specifies the instrument session. The RFmx obtains this parameter from the RFmxLTE_Initialize) function.|
|channelName|char[]|Set this parameter to "" (empty string) or NULL. |
|RFAttenuationAuto|int32|Specifies whether the RFmx computes the RF attenuation. |

|RFMXLTE\_VAL\_RF\_ATTENUATION\_AUTO\_FALSE(0)|Specifies that the RFmx uses the value configured using the **RFAttenuationValue** parameter.|
| :- | :- |
|RFMXLTE\_VAL\_RF\_ATTENUATION\_AUTO\_TRUE(1)|Specifies that the RFmx computes the RF attenuation.|

||||
| :- | :- | :- |
|RFAttenuationValue|float64|Specifies the nominal attenuation setting for all attenuators before the first mixer in the RF signal chain when you set the **RFAttenuationAuto** parameter to RFMXLTE\_VAL\_RF\_ATTENUATION\_AUTO\_FALSE. This value is expressed in dB. |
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

# **RFmxLTE\_CfgMechanicalAttenuation**
int32 \_\_stdcall RFmxLTE\_CfgMechanicalAttenuation (niRFmxInstrHandle instrumentHandle, char channelName[], int32 mechanicalAttenuationAuto, float64 mechanicalAttenuationValue); 
## **Purpose**
Configures the mechanical attenuation and the RFmx attenuation hardware settings.

This function is a wrapper over the RFmx Instruments API, and calls the RFmxInstr_CfgMechanicalAttenuation) function.
## **Parameters**

|*Input*|||
| :- | :- | :- |
|Name|Type|Description|
|instrumentHandle|niRFmxInstrHandle|Specifies the instrument session. The RFmx obtains this parameter from the RFmxLTE_Initialize) function.|
|channelName|char[]|Set this parameter to "" (empty string) or NULL.|
|mechanicalAttenuationAuto|int32|Specifies whether the RFmx chooses an attenuation setting based on the hardware settings. |

|RFMXLTE\_VAL\_MECHANICAL\_ATTENUATION\_AUTO\_FALSE(0)|Specifies that the RFmx uses the value configured in the **mechanicalAttenuationValue** parameter.|
| :- | :- |
|RFMXLTE\_VAL\_MECHANICAL\_ATTENUATION\_AUTO\_TRUE(1)|Specifies that the measurement computes the mechanical attenuation.|

||||
| :- | :- | :- |
|mechanicalAttenuationValue|float64|Specifies the level of mechanical attenuation for the RF path. This value is expressed in dB.|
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

# **RFmxLTE\_AutoLevel**
int32 \_\_stdcall RFmxLTE\_AutoLevel (niRFmxInstrHandle instrumentHandle, char selectorString[], float64 measurementInterval, float64\* referenceLevel);
## **Purpose**
Examines the input signal to calculate the peak power level and sets it as the value of the RFMXLTE_ATTR_REFERENCE_LEVEL) attribute. Use this function to calculate an approximate setting for the reference level. 
The RFmxLTE Auto Level function completes the following tasks:
You can also specify the starting reference level using RFMXLTE_ATTR_AUTO_LEVEL_INITIAL_REFERENCE_LEVEL) attribute.
When using PXIe-5663/5665/5668R devices, NI recommends that you set an appropriate value for mechanical attenuation before calling the RFmxLTE Auto Level function. Setting an appropriate value for mechanical attenuation reduces the number of times the attenuator settings are changed by this function; thus reducing wear and tear, and maximizing the life time of the attenuator. 

1. Resets the mixer level, mixer level offset, and IF output power offset. 
1. Sets the starting reference level to the maximum reference level supported by the device based on the current RF attenuation, mechanical attenuation, and preamplifier enabled settings.
1. Iterates to adjust the reference level based on the input signal peak power. 
1. Uses immediate triggering and restores the trigger settings back to user setting after the execution.
## **Parameters**

|*Input*|||
| :- | :- | :- |
|Name|Type|Description|
|instrumentHandle|niRFmxInstrHandle|Specifies the instrument session. The RFmx obtains this parameter from the RFmxLTE_Initialize) function.|
|selectorString|char[]|Specifies a selector string) comprising of the signal name. If you do not specify the signal name, the default signal instance is used. <br>Example:<br>"signal::sig1"<br>You can use the RFmxLTE_BuildSignalString) function to build the selector string.|
|measurementInterval|float64|Specifies the acquisition length. This value is expressed in seconds. Use this value to compute the number of samples to acquire from the signal analyzer. <br>Auto Level VI does not use any trigger for acquisition. It ignores the user-configured trigger properties. NI recommends that you set a sufficiently high measurement interval to ensure that the acquired waveform is at least as long as one period of the signal.|
|*Output*|||
|Name|Type|Description|
|referenceLevel|float64\*|Returns the estimated peak power level of the input signal. This value is expressed in dBm for RF devices and Vpk-pk for baseband devices. The default value of this parameter is hardware dependent.|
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

# Trigger

# **RFmxLTE\_DisableTrigger**
int32 \_\_stdcall RFmxLTE\_DisableTrigger (niRFmxInstrHandle instrumentHandle, char selectorString[]);
## **Purpose**
Configures the device to not wait for a trigger to mark a reference point within a record. This function defines the signal triggering as immediate.
## **Parameters**

|*Input*|||
| :- | :- | :- |
|Name|Type|Description|
|instrumentHandle|niRFmxInstrHandle|Specifies the instrument session. The RFmx obtains this parameter from the RFmxLTE_Initialize) function.|
|selectorString|char[]|Specifies a selector string) comprising of the signal name. If you do not specify the signal name, the default signal instance is used. <br>Example:<br>"signal::sig1"<br>You can use the RFmxLTE_BuildSignalString) function to build the selector string.|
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

# **RFmxLTE\_CfgDigitalEdgeTrigger**
int32 \_\_stdcall RFmxLTE\_CfgDigitalEdgeTrigger (niRFmxInstrHandle instrumentHandle, char selectorString[], char digitalEdgeSource[], int32 digitalEdge, float64 triggerDelay, int32 enableTrigger);
## **Purpose**
Configures the device to wait for a digital edge trigger and then marks a reference point within the record.
## **Parameters**

|*Input*|||
| :- | :- | :- |
|Name|Type|Description|
|instrumentHandle|niRFmxInstrHandle|Specifies the instrument session. The RFmx obtains this parameter from the RFmxLTE_Initialize) function.|
|selectorString|char[]|Specifies a selector string) comprising of the signal name. If you do not specify the signal name, the default signal instance is used. <br>Example:<br>"signal::sig1"<br>You can use the RFmxLTE_BuildSignalString) function to build the selector string.|
|digitalEdgeSource|char[]|Specifies the source terminal for the digital edge trigger. This parameter is used when you set the RFMXLTE_ATTR_TRIGGER_TYPE) attribute to RFMXLTE\_VAL\_TRIGGER\_TYPE\_DIGITAL\_EDGE. The default value of this parameter is hardware dependent. |

|RFMXLTE\_VAL\_PFI0\_STR (PFI0) |The trigger is received on PFI 0. |
| :- | :- |
|RFMXLTE\_VAL\_PFI1\_STR (PFI1) |The trigger is received on PFI 1. <br>The trigger is received on PFI 1. |
|RFMXLTE\_VAL\_PXI\_TRIG0\_STR (PXI\_Trig0) |The trigger is received on PXI trigger line 0. |
|RFMXLTE\_VAL\_PXI\_TRIG1\_STR (PXI\_Trig1) |The trigger is received on PXI trigger line 1. |
|RFMXLTE\_VAL\_PXI\_TRIG2\_STR (PXI\_Trig2) |The trigger is received on PXI trigger line 2. |
|RFMXLTE\_VAL\_PXI\_TRIG3\_STR (PXI\_Trig3) |The trigger is received on PXI trigger line 3. |
|RFMXLTE\_VAL\_PXI\_TRIG4\_STR (PXI\_Trig4) |The trigger is received on PXI trigger line 4. |
|RFMXLTE\_VAL\_PXI\_TRIG5\_STR (PXI\_Trig5) |The trigger is received on PXI trigger line 5. |
|RFMXLTE\_VAL\_PXI\_TRIG6\_STR (PXI\_Trig6) |The trigger is received on PXI trigger line 6. |
|RFMXLTE\_VAL\_PXI\_TRIG7\_STR (PXI\_Trig7) |The trigger is received on PXI trigger line 7. |
|RFMXLTE\_VAL\_PXI\_STAR\_STR (PXI\_STAR) |The trigger is received on the PXI star trigger line. |
|RFMXLTE\_VAL\_PXI\_STAR\_DStarB (PXI\_DStarB) |The trigger is received on the PXI DStarB trigger line. |
|RFMXLTE\_VAL\_TimerEvent (TimerEvent) |The trigger is received from the Timer Event. |

||||
| :- | :- | :- |
|digitalEdge|int32|Specifies the source terminal for the digital edge trigger. This parameter is used when you set the RFMXLTE_ATTR_TRIGGER_TYPE) attribute to RFMXLTE\_VAL\_TRIGGER\_TYPE\_DIGITAL\_EDGE. |

|RFMXLTE\_VAL\_DIGITAL\_EDGE\_RISING\_EDGE (0) |The trigger asserts on the rising edge of the signal.|
| :- | :- |
|RFMXLTE\_VAL\_DIGITAL\_EDGE\_FALLING\_EDGE (1) |The trigger asserts on the falling edge of the signal.|

||||
| :- | :- | :- |
|triggerDelay|float64|Specifies the trigger delay time. This value is expressed in seconds. If the delay is negative, the measurement acquires pretrigger samples. If the delay is positive, the measurement acquires posttrigger samples. |
|enableTrigger|int32|Specifies whether to enable the trigger. |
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

# **RFmxLTE\_CfgIQPowerEdgeTrigger**
int32 \_\_stdcall RFmxLTE\_CfgIQPowerEdgeTrigger (niRFmxInstrHandle instrumentHandle, char selectorString[], char IQPowerEdgeSource[], int32 IQPowerEdgeSlope, float64 IQPowerEdgeLevel, float64 triggerDelay, int32 triggerMinQuietTimeMode, float64 triggerMinQuietTimeDuration, int32 IQPowerEdgeLevelType, int32 enableTrigger);
## **Purpose**
Configures the device to wait for the complex power of the I/Q data to cross the specified threshold and then marks a reference point within the record.
To trigger on bursty signals, specify a minimum quiet time, which ensures that the trigger does not occur in the middle of the burst signal. The quiet time must be set to a value smaller than the time between bursts, but large enough to ignore power changes within a burst. 
## **Parameters**

|*Input*|||
| :- | :- | :- |
|Name|Type|Description|
|instrumentHandle|niRFmxInstrHandle|Specifies the instrument session. The RFmx obtains this parameter from the RFmxLTE_Initialize) function.|
|selectorString|char[]|Specifies a selector string) comprising of the signal name. If you do not specify the signal name, the default signal instance is used. <br>Example:<br>"signal::sig1"<br>You can use the RFmxLTE_BuildSignalString) function to build the selector string.|
|IQPowerEdgeSource|char[]|Specifies the channel from which the device monitors the trigger. This parameter is used only when you set the RFMXLTE_ATTR_TRIGGER_TYPE) attribute to RFMXLTE\_VAL\_TRIGGER\_TYPE\_IQ\_POWER\_EDGE. The default value of this parameter is hardware dependent. |
|IQPowerEdgeSlope|int32|Specifies whether the device asserts the trigger when the signal power is rising or when it is falling. The device asserts the trigger when the signal power exceeds the specified level with the slope you specify. This parameter is used only when you set the RFMXLTE\_ATTR\_TRIGGER\_TYPE attribute to RFMXLTE\_VAL\_TRIGGER\_TYPE\_IQ\_POWER\_EDGE. |

|RFMXLTE\_VAL\_IQ\_POWER\_EDGE\_RISING\_SLOPE (0) |The trigger asserts when the signal power is rising.|
| :- | :- |
|RFMXLTE\_VAL\_IQ\_POWER\_EDGE\_FALLING\_SLOPE (1) |The trigger asserts when the signal power is falling.|

||||
| :- | :- | :- |
|IQPowerEdgeLevel|float64|Specifies the power level at which the device triggers. This value is expressed in dB when you set the **IQPowerEdgeLevelType** parameter to RFMXLTE\_VAL\_IQ\_POWER\_EDGE\_TRIGGER\_LEVEL\_TYPE\_RELATIVE, and this value is expressed in dBm when you set the **IQPowerEdgeLevelType** parameter to RFMXLTE\_VAL\_IQ\_POWER\_EDGE\_TRIGGER\_LEVEL\_TYPE\_ABSOLUTE. The device asserts the trigger when the signal exceeds the level specified by the value of this parameter, taking into consideration the specified slope. This parameter is used only when you set the RFMXLTE\_ATTR\_TRIGGER\_TYPE attribute to RFMXLTE\_VAL\_TRIGGER\_TYPE\_IQ\_POWER\_EDGE. The default value of this parameter is hardware dependent. |
|triggerDelay|float64|Specifies the trigger delay time. This value is expressed in seconds. If the delay is negative, the measurement acquires pretrigger samples. If the delay is positive, the measurement acquires posttrigger samples. |
|triggerMinQuietTimeMode|int32|Specifies whether the measurement computes the minimum quiet time used for triggering. |

|RFMXLTE\_VAL\_TRIGGER\_MINIMUM\_QUIET\_TIME\_MODE\_MANUAL (0) |The minimum quiet time for triggering is the value of the **minQuietTime** parameter. |
| :- | :- |
|RFMXLTE\_VAL\_TRIGGER\_MINIMUM\_QUIET\_TIME\_MODE\_AUTO (1) |The measurement computes the minimum quiet time used for triggering.|

||||
| :- | :- | :- |
|triggerMinQuietTimeDuration|float64|Specifies the time duration for which the signal must be quiet before the signal analyzer arms the I/Q power edge trigger. This value is expressed in seconds. If you set the RFMXLTE\_ATTR\_IQ\_POWER\_EDGE\_TRIGGER\_SLOPE attribute to RFMXLTE\_VAL\_IQ\_POWER\_EDGE\_RISING\_SLOPE, the signal is quiet below the trigger level. If you set the RFMXLTE\_ATTR\_IQ\_POWER\_EDGE\_TRIGGER\_SLOPE attribute to RFMXLTE\_VAL\_IQ\_POWER\_EDGE\_FALLING\_SLOPE, the signal is quiet above the trigger level. |
|IQPowerEdgeLevelType|int32|Specifies the reference for the**IQPowerEdgeLevel** parameter. The **IQPowerEdgeLevelType** parameter is used only when you set the RFMXLTE\_ATTR\_TRIGGER\_TYPE attribute to RFMXLTE\_VAL\_TRIGGER\_TYPE\_IQ\_POWER\_EDGE. |

|RFMXLTE\_VAL\_IQ\_POWER\_EDGE\_TRIGGER\_LEVEL\_TYPE\_RELATIVE (0) |The IQ Power Edge Level attribute is relative to the value of the RFMXLTE_ATTR_REFERENCE_LEVEL) attribute.|
| :- | :- |
|RFMXLTE\_VAL\_IQ\_POWER\_EDGE\_TRIGGER\_LEVEL\_TYPE\_ABSOLUTE (1) |The IQ Power Edge Level attribute specifies the absolute power.|

||||
| :- | :- | :- |
|enableTrigger|int32|Specifies whether to enable the trigger. |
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

# **RFmxLTE\_CfgSoftwareEdgeTrigger**
int32 \_\_stdcall RFmxLTE\_CfgSoftwareEdgeTrigger (niRFmxInstrHandle instrumentHandle, char selectorString[], float64 triggerDelay, int32 enableTrigger);
## **Purpose**
Configures the device to wait for a software trigger and then marks a reference point within the record.
## **Parameters**

|*Input*|||
| :- | :- | :- |
|Name|Type|Description|
|instrumentHandle|niRFmxInstrHandle|Specifies the instrument session. The RFmx obtains this parameter from the RFmxLTE_Initialize) function.|
|selectorString|char[]|Specifies a selector string) comprising of the signal name. If you do not specify the signal name, the default signal instance is used. <br>Example:<br>"signal::sig1"<br>You can use the RFmxLTE_BuildSignalString) function to build the selector string.|
|triggerDelay|float64|Specifies the trigger delay time. This value is expressed in seconds. If the delay is negative, the measurement acquires pretrigger samples. If the delay is positive, the measurement acquires posttrigger samples. |
|enableTrigger|int32|Specifies whether to enable the trigger. |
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

# **RFmxLTE\_SendSoftwareEdgeTrigger**
int32 \_\_stdcall RFmxLTE\_SendSoftwareEdgeTrigger (niRFmxInstrHandle instrumentHandle);
## **Purpose**
Sends a trigger to the device when you use the RFmxLTE\_CfgTrigger function to choose a software version of a trigger and the device is waiting for the trigger to be sent. You can also use this function to override a hardware trigger.
This function returns an error in the following situations:
## **Parameters**

|*Input*|||
| :- | :- | :- |
|Name|Type|Description|
|instrumentHandle|niRFmxInstrHandle|Specifies the instrument session. The RFmx obtains this parameter from the RFmxLTE_Initialize) function.|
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

# **RFmxLTE\_CfgLinkDirection**
int32 \_\_stdcall RFmxLTE\_CfgLinkDirection (niRFmxInstrHandle instrumentHandle, char selectorString[], int32 linkDirection);
## **Purpose**
Configures the link direction of the signal being measured. 
## **Parameters**

|*Input*|||
| :- | :- | :- |
|Name|Type|Description|
|instrumentHandle|niRFmxInstrHandle|Specifies the instrument session. The RFmx obtains this parameter from the RFmxLTE_Initialize) function.|
|selectorString|char[]|Specifies a selector string) comprising of the signal name. If you do not specify the signal name, the default signal instance is used. <br>Example:<br>"signal::sig1"<br>You can use the RFmxLTE_BuildSignalString) function to build the selector string.|
|linkDirection|int32|Specifies the link direction of the received signal. |

|RFMXLTE\_VAL\_LINK\_DIRECTION\_DOWNLINK (0) |The measurement uses 3GPP LTE downlink specification to measure the received signal.|
| :- | :- |
|RFMXLTE\_VAL\_LINK\_DIRECTION\_UPLINK (1) |The measurement uses 3GPP LTE uplink specification to measure the received signal.|
|RFMXLTE\_VAL\_LINK\_DIRECTION\_SIDELINK (2) |The measurement uses 3GPP LTE sidelink specification to measure the received signal.|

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

# **RFmxLTE\_CfgDuplexScheme**
int32 \_\_stdcall RFmxLTE\_CfgDuplexScheme (niRFmxInstrHandle instrumentHandle, char selectorString[], int32 duplexScheme, int32 uplinkDownlinkConfiguration);
## **Purpose**
Configures the duplexing technique of the signal being measured.
## **Parameters**

|*Input*|||
| :- | :- | :- |
|Name|Type|Description|
|instrumentHandle|niRFmxInstrHandle|Specifies the instrument session. The RFmx obtains this parameter from the RFmxLTE_Initialize) function.|
|selectorString|char[]|Specifies a selector string) comprising of the signal name. If you do not specify the signal name, the default signal instance is used. <br>Example:<br>"signal::sig1"<br>You can use the RFmxLTE_BuildSignalString) function to build the selector string.|
|duplexScheme|int32|Specifies the duplexing technique of the signal being measured. |

|RFMXLTE\_VAL\_DUPLEX\_SCHEME\_FDD (0) |Specifies that the duplexing technique is frequency-division duplexing. |
| :- | :- |
|RFMXLTE\_VAL\_DUPLEX\_SCHEME\_TDD (1) |Specifies that the duplexing technique is time-division duplexing. |
|RFMXLTE\_VAL\_DUPLEX\_SCHEME\_LAA (2) |Specifies that the duplexing technique is license assisted access. |

||||
| :- | :- | :- |
|uplinkDownlinkConfiguration|int32|Specifies the configuration of the LTE frame structure in the time division duplex (TDD) mode. To configure the LTE frame, refer to table 4.2-2 of the *3GPP TS 36.211* specification.|

|RFMXLTE\_VAL\_UPLINK\_DOWNLINK\_CONFIGURATION\_0 (0) |The configuration of the LTE frame structure in the TDD duplex mode is 0.|
| :- | :- |
|RFMXLTE\_VAL\_UPLINK\_DOWNLINK\_CONFIGURATION\_1 (1) |The configuration of the LTE frame structure in the TDD duplex mode is 1.|
|RFMXLTE\_VAL\_UPLINK\_DOWNLINK\_CONFIGURATION\_2 (2) |The configuration of the LTE frame structure in the TDD duplex mode is 2.|
|RFMXLTE\_VAL\_UPLINK\_DOWNLINK\_CONFIGURATION\_3 (3) |The configuration of the LTE frame structure in the TDD duplex mode is 3.|
|RFMXLTE\_VAL\_UPLINK\_DOWNLINK\_CONFIGURATION\_4 (4) |The configuration of the LTE frame structure in the TDD duplex mode is 4.|
|RFMXLTE\_VAL\_UPLINK\_DOWNLINK\_CONFIGURATION\_5 (5) |The configuration of the LTE frame structure in the TDD duplex mode is 5.|
|RFMXLTE\_VAL\_UPLINK\_DOWNLINK\_CONFIGURATION\_6 (6) |The configuration of the LTE frame structure in the TDD duplex mode is 6.|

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

# **RFmxLTE\_CfgeNodeBCategory**
int32 \_\_stdcall RFmxLTE\_CfgeNodeBCategory (niRFmxInstrHandle instrumentHandle, char selectorString[], int32 eNodeBCategory);
## **Purpose**
Configures the eNodeB category of the signal being measured. 
## **Parameters**

|*Input*|||
| :- | :- | :- |
|Name|Type|Description|
|instrumentHandle|niRFmxInstrHandle|Specifies the instrument session. The RFmx obtains this parameter from the RFmxLTE_Initialize) function.|
|selectorString|char[]|Specifies a selector string) comprising of the signal name. If you do not specify the signal name, the default signal instance is used. <br>Example:<br>"signal::sig1"<br>You can use the RFmxLTE_BuildSignalString) function to build the selector string.|
|eNodeBCategory|int32|Specifies the downlink eNodeB (Base Station) category. |

|RFMXLTE\_VAL\_ENODEB\_WIDE\_AREA\_BASE\_STATION\_CATEGORY\_A (0) |Specifies the eNodeB is Wide Area Base Station - Category A.|
| :- | :- |
|RFMXLTE\_VAL\_ENODEB\_WIDE\_AREA\_BASE\_STATION\_CATEGORY\_B\_OPTION1 (1) |Specifies the eNodeB is Wide Area Base Station - Category B Option1.|
|RFMXLTE\_VAL\_ENODEB\_WIDE\_AREA\_BASE\_STATION\_CATEGORY\_B\_OPTION2 (2) |Specifies the eNodeB is Wide Area Base Station - Category B Option2.|
|RFMXLTE\_VAL\_ENODEB\_LOCAL\_AREA\_BASE\_STATION (3) |Specifies the eNodeB is Local Area Base Station.|
|RFMXLTE\_VAL\_ENODEB\_HOME\_BASE\_STATION (4) |Specifies the eNodeB is Home Base Station.|
|RFMXLTE\_VAL\_ENODEB\_MEDIUM\_RANGE\_BASE\_STATION (5) |Specifies the eNodeB is Medium Range Base Station.|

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

# **RFmxLTE\_CfgNumberOfDUTAntennas**
int32 \_\_stdcall RFmxLTE\_CfgNumberOfDUTAntennas (niRFmxInstrHandle instrumentHandle, char selectorString[], int32 numberOfDUTAntennas);
## **Purpose**
Configures the number of physical antennas used for transmission by the DUT in a MIMO setup.
## **Parameters**

|*Input*|||
| :- | :- | :- |
|Name|Type|Description|
|instrumentHandle|niRFmxInstrHandle|Specifies the instrument session. The RFmx obtains this parameter from the RFmxLTE_Initialize) function.|
|selectorString|char[]|Specifies a selector string) comprising of the signal name. If you do not specify the signal name, the default signal instance is used. <br>Example:<br>"signal::sig1"<br>You can use the RFmxLTE_BuildSignalString) function to build the selector string.|
|numberOfDUTAntennas|int32|Specifies the number of physical antennas available at the DUT for transmission in a MIMO setup. |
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

# **RFmxLTE\_CfgTransmitAntennaToAnalyze**
int32 \_\_stdcall RFmxLTE\_CfgTransmitAntennaToAnalyze (niRFmxInstrHandle instrumentHandle, char selectorString[], int32 transmitAntennaToAnalyze);
## **Purpose**
Configures the current physical antenna of the DUT in the MIMO setup being tested.
## **Parameters**

|*Input*|||
| :- | :- | :- |
|Name|Type|Description|
|instrumentHandle|niRFmxInstrHandle|Specifies the instrument session. The RFmx obtains this parameter from the RFmxLTE_Initialize) function.|
|selectorString|char[]|Specifies a selector string) comprising of the signal name. If you do not specify the signal name, the default signal instance is used. <br>Example:<br>"signal::sig1"<br>You can use the RFmxLTE_BuildSignalString) function to build the selector string.|
|transmitAntennaToAnalyze|int32|Specifies the physical antenna connected to the analyzer. |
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

# **RFmxLTE\_CfgNumberOfSubblocks**
int32 \_\_stdcall RFmxLTE\_CfgNumberOfSubblocks (niRFmxInstrHandle instrumentHandle, char selectorString[], int32 numberOfSubblocks);
## **Purpose**
Configures the number of subblocks.
## **Parameters**

|*Input*|||
| :- | :- | :- |
|Name|Type|Description|
|instrumentHandle|niRFmxInstrHandle|Specifies the instrument session. The RFmx obtains this parameter from the RFmxLTE_Initialize) function.|
|selectorString|char[]|Specifies a selector string) comprising of the signal name. If you do not specify the signal name, the default signal instance is used. <br>Example:<br>"signal::sig1"<br>You can use the RFmxLTE_BuildSignalString) function to build the selector string.|
|numberOfSubblocks|int32|Specifies the number of subblocks that are configured in the intra-band noncontiguous carrier aggregation. |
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

# **RFmxLTE\_CfgSubblockFrequencyDefinition**
int32 \_\_stdcall RFmxLTE\_CfgSubblockFrequencyDefinition (niRFmxInstrHandle instrumentHandle, char selectorString[], int32 subblockFrequencyDefinition);
## **Purpose**
Configures the subblock center frequency definition, which can be an absolute frequency or relative to the absolute frequency of the first subblock. 
Use "subblock<*n*>" as the selector string to configure this function. 
Refer to the Center Frequency) topic for more information.
## **Parameters**

|*Input*|||
| :- | :- | :- |
|Name|Type|Description|
|instrumentHandle|niRFmxInstrHandle|Specifies the instrument session. The RFmx obtains this parameter from the RFmxLTE_Initialize) function.|
|selectorString|char[]|Specifies a selector string) comprising of the signal name and the subblock number. If you do not specify the signal name, the default signal instance is used. <br>Example:<br>"subblock0"<br>"signal::sig1/subblock0"<br>You can use the RFmxLTE_BuildSubblockString) function to build the selector string.|
|subblockFrequencyDefinition|int32|Specifies if the subblock center frequency is an absolute frequency or relative to the absolute frequency of the first subblock. This parameter is ignored for the first subblock and its center frequency is considered to be absolute by the measurement. |

|RFMXLTE\_VAL\_SUBBLOCK\_FREQUENCY\_DEFINITION\_RELATIVE (0) |Subblock center frequency is relative to the center frequency of the first subblock. |
| :- | :- |
|RFMXLTE\_VAL\_SUBBLOCK\_FREQUENCY\_DEFINITION\_ABSOLUTE (1) |Subblock center frequency is an absolute frequency.|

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

# **RFmxLTE\_CfgBand**
int32 \_\_stdcall RFmxLTE\_CfgBand (niRFmxInstrHandle instrumentHandle, char selectorString[], int32 band);
## **Purpose**
Configures the evolved universal terrestrial radio access (E-UTRA) operating frequency band of a subblock.
Use "subblock<*n*>" as the selector string to configure this function. 
## **Parameters**

|*Input*|||
| :- | :- | :- |
|Name|Type|Description|
|instrumentHandle|niRFmxInstrHandle|Specifies the instrument session. The RFmx obtains this parameter from the RFmxLTE_Initialize) function.|
|selectorString|char[]|Specifies a selector string) comprising of the signal name and the subblock number. If you do not specify the signal name, the default signal instance is used. <br>Example:<br>"subblock0"<br>"signal::sig1/subblock0"<br>You can use the RFmxLTE_BuildSubblockString) function to build the selector string.|
|band|int32|Specifies the E-UTRA operating frequency band of a subblock as defined in section 5.2 of the *3GPP TS 36.521* specification. Valid values are from 1 to 255, inclusive. |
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

# **RFmxLTE\_CfgComponentCarrierSpacing**
int32 \_\_stdcall RFmxLTE\_CfgComponentCarrierSpacing (niRFmxInstrHandle instrumentHandle, char selectorString[], int32 componentCarrierSpacingType, int32 componentCarrierAtCenterFrequency);
## **Purpose**
Configures the **componentCarrierSpacingType** and **componentCarrierAtCenterFrequency** parameters, which help to set the spacing between adjacent component carriers within a subblock.
Use "subblock<*n*>" as the selector string to configure this function. 
Refer to the Channel Spacing) and Carrier Frequency Offset Definition and Reference Frequency) topics for more information about carrier spacing. 
## **Parameters**

|*Input*|||
| :- | :- | :- |
|Name|Type|Description|
|instrumentHandle|niRFmxInstrHandle|Specifies the instrument session. The RFmx obtains this parameter from the RFmxLTE_Initialize) function.|
|selectorString|char[]|Specifies a selector string) comprising of the signal name and the subblock number. If you do not specify the signal name, the default signal instance is used. <br>Example:<br>"subblock0"<br>"signal::sig1/subblock0"<br>You can use the RFmxLTE_BuildSubblockString) function to build the selector string.|
|componentCarrierSpacingType|int32|Specifies the spacing between the two adjacent component carriers within a subblock. |

|RFMXLTE\_VAL\_COMPONENT\_CARRIER\_SPACING\_TYPE\_NOMINAL (0) |Calculates the frequency spacing between component carriers as defined in section 5.4.1A of the *3GPP TS 36.521* specification, and sets the RFMXLTE_ATTR_COMPONENT_CARRIER_FREQUENCY) attribute.|
| :- | :- |
|RFMXLTE\_VAL\_COMPONENT\_CARRIER\_SPACING\_TYPE\_MINIMUM (1) |Calculates the frequency spacing between component carriers as defined in section 5.4.1A of the *3GPP TS 36.521* specification, and sets the RFMXLTE\_ATTR\_COMPONENT\_CARRIER\_FREQUENCY attribute.|
|RFMXLTE\_VAL\_COMPONENT\_CARRIER\_SPACING\_TYPE\_USER (2) |The CC frequency that you configure in the RFMXLTE\_ATTR\_COMPONENT\_CARRIER\_FREQUENCY attribute is used.|

||||
| :- | :- | :- |
|componentCarrierAtCenterFrequency|int32|Specifies the index of the component carrier having its center at the user-configured center frequency. RFmxLTE uses this attribute along with the CC Spacing Type attribute to calculate the component carrier frequency. |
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

# **RFmxLTE\_CfgNumberOfComponentCarriers**
int32 \_\_stdcall RFmxLTE\_CfgNumberOfComponentCarriers (niRFmxInstrHandle instrumentHandle, char selectorString[], int32 numberOfComponentCarriers);
## **Purpose**
Configures the number of component carriers within a subblock. 
Use "subblock<*n*>" as the selector string to configure this function. 
## **Parameters**

|*Input*|||
| :- | :- | :- |
|Name|Type|Description|
|instrumentHandle|niRFmxInstrHandle|Specifies the instrument session. The RFmx obtains this parameter from the RFmxLTE_Initialize) function.|
|selectorString|char[]|Specifies a selector string) comprising of the signal name and the subblock number. If you do not specify the signal name, the default signal instance is used. <br>Example:<br>"subblock0"<br>"signal::sig1/subblock0"<br>You can use the RFmxLTE_BuildSubblockString) function to build the selector string.|
|numberOfComponentCarriers|int32|Specifies the number of component carriers configured within a subblock. |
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

# **RFmxLTE\_CfgComponentCarrier**
int32 \_\_stdcall RFmxLTE\_CfgComponentCarrier (niRFmxInstrHandle instrumentHandle, char selectorString[], float64 componentCarrierBandwidth, float64 componentCarrierFrequency, int32 cellID);
## **Purpose**
Configures the **componentCarrierBandwidth**, **componentCarrierFrequency**, and **cellID** of the component carrier.
Use "carrier<*k*>" or "subblock<*n*>/carrier<*k*>" as the selector string to configure this function.
## **Parameters**

|*Input*|||
| :- | :- | :- |
|Name|Type|Description|
|instrumentHandle|niRFmxInstrHandle|Specifies the instrument session. The RFmx obtains this parameter from the RFmxLTE_Initialize) function.|
|selectorString|char[]|Specifies a selector string) comprising of the signal name, subblock number and carrier number. If you do not specify the signal name, the default signal instance is used.<br>Example:<br>"subblock0/carrier0"<br>"signal::sig1/subblock0/carrier0"<br>You can use the RFmxLTE_BuildCarrierString) function to build the selector string.|
|componentCarrierBandwidth|float64|Specifies the channel bandwidths of the signal being measured. |
|componentCarrierFrequency|float64|Specifies the offsets of the component carrier from the subblock center frequency that you configure in the RFMXLTE_ATTR_CENTER_FREQUENCY) attribute. This parameter is applicable only if you set the RFMXLTE_ATTR_COMPONENT_CARRIER_SPACING_TYPE) attribute to RFMXLTE\_VAL\_COMPONENT\_CARRIER\_SPACING\_TYPE\_USER. |
|cellID|int32|Specifies the physical layer cell identities. |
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

# **RFmxLTE\_CfgAutoResourceBlockDetectionEnabled**
int32 \_\_stdcall RFmxLTE\_CfgAutoResourceBlockDetectionEnabled (niRFmxInstrHandle instrumentHandle, char selectorString[], int32 autoResourceBlockDetectionEnabled);
## **Purpose**
Configures whether the values of the RFMXLTE_ATTR_PUSCH_MODULATION_TYPE), RFMXLTE_ATTR_PUSCH_NUMBER_OF_RESOURCE_BLOCK_CLUSTERS), RFMXLTE_ATTR_PUSCH_RESOURCE_BLOCK_OFFSET), and RFMXLTE_ATTR_PUSCH_NUMBER_OF_RESOURCE_BLOCKS) attributes are automatically detected by the measurement or if you specify the values of these attributes.
The measurement ignores this function, when you set the RFMXLTE_ATTR_LINK_DIRECTION) attribute to RFMXLTE\_VAL\_LINK\_DIRECTION\_DOWNLINK.
## **Parameters**

|*Input*|||
| :- | :- | :- |
|Name|Type|Description|
|instrumentHandle|niRFmxInstrHandle|Specifies the instrument session. The RFmx obtains this parameter from the RFmxLTE_Initialize) function.|
|selectorString|char[]|Specifies a selector string) comprising of the signal name. If you do not specify the signal name, the default signal instance is used. <br>Example:<br>"signal::sig1"<br>You can use the RFmxLTE_BuildSignalString) function to build the selector string.|
|autoResourceBlockDetectionEnabled|int32|Specifies whether the values of the RFMXLTE\_ATTR\_PUSCH\_MODULATION\_TYPE, PUSCH Num Clusters, RFMXLTE\_ATTR\_PUSCH\_RESOURCE\_BLOCK\_OFFSET, and RFMXLTE\_ATTR\_PUSCH\_NUMBER\_OF\_RESOURCE\_BLOCKS attributes are automatically detected by the measurement or if you specify the values of these attributes. |

|RFMXLTE\_VAL\_AUTO\_RESOURCE\_BLOCK\_DETECTION\_ENABLED\_FALSE (0) |The values of the RFMXLTE\_ATTR\_PUSCH\_MODULATION\_TYPE, RFMXLTE\_ATTR\_PUSCH\_NUMBER\_OF\_RESOURCE\_BLOCK\_CLUSTERS, RFMXLTE\_ATTR\_PUSCH\_RESOURCE\_BLOCK\_OFFSET, and RFMXLTE\_ATTR\_PUSCH\_NUMBER\_OF\_RESOURCE\_BLOCKS attributes that you specify are used for the measurement. |
| :- | :- |
|RFMXLTE\_VAL\_AUTO\_RESOURCE\_BLOCK\_DETECTION\_ENABLED\_TRUE (1) |The values of the RFMXLTE\_ATTR\_PUSCH\_MODULATION\_TYPE, RFMXLTE\_ATTR\_PUSCH\_NUMBER\_OF\_RESOURCE\_BLOCK\_CLUSTERS, RFMXLTE\_ATTR\_PUSCH\_RESOURCE\_BLOCK\_OFFSET, and RFMXLTE\_ATTR\_PUSCH\_NUMBER\_OF\_RESOURCE\_BLOCKS attributes are detected automatically and used for the measurement.|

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

# **RFmxLTE\_CfgAutoDMRSDetectionEnabled**
int32 \_\_stdcall RFmxLTE\_CfgAutoDMRSDetectionEnabled (niRFmxInstrHandle instrumentHandle, char selectorString[], int32 autoDMRSDetectionEnabled);
## **Purpose**
Configures whether the demodulation reference signal (DMRS) parameters are configured by a user or automatically detected by a measurement.
## **Parameters**

|*Input*|||
| :- | :- | :- |
|Name|Type|Description|
|instrumentHandle|niRFmxInstrHandle|Specifies the instrument session. The RFmx obtains this parameter from the RFmxLTE_Initialize) function.|
|selectorString|char[]|Specifies a selector string) comprising of the signal name. If you do not specify the signal name, the default signal instance is used. <br>Example:<br>"signal::sig1"<br>You can use the RFmxLTE_BuildSignalString) function to build the selector string.|
|autoDMRSDetectionEnabled|int32|Specifies whether you need to configure the DMRS parameters, such as the values of the RFMXLTE_ATTR_UPLINK_GROUP_HOPPING_ENABLED), RFMXLTE_ATTR_UPLINK_SEQUENCE_HOPPING_ENABLED), RFMXLTE_ATTR_CELL_ID), RFMXLTE_ATTR_PUSCH_N_DMRS_1), RFMXLTE_ATTR_PUSCH_N_DMRS_2), and RFMXLTE_ATTR_PUSCH_DELTA_SEQUENCE_SHIFT) attributes, or if the measurement should automatically detect the values of these attributes. |

|RFMXLTE\_VAL\_AUTO\_DMRS\_DETECTION\_ENABLED\_FALSE (0) |The user-defined DMRS parameters are used.|
| :- | :- |
|RFMXLTE\_VAL\_AUTO\_DMRS\_DETECTION\_ENABLED\_TRUE (1) |The DMRS parameters are automatically detected. Measurements returns an error if you set the RFMXLTE_ATTR_MODACC_SYNCHRONIZATION_MODE) attribute to RFMXLTE\_VAL\_MODACC\_SYNCHRONIZATION\_MODE\_FRAME because it is not possible to get the frame boundary when RFmx automatically detects the DMRS parameters.|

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

# **RFmxLTE\_CfgDownlinkTestModel**
int32 \_\_stdcall RFmxLTE\_CfgDownlinkTestModel (niRFmxInstrHandle instrumentHandle, char selectorString[], int32 downlinkTestModel);
## **Purpose**
Configures the EUTRA test model type.
Use "carrier<*k*>" or "subblock<*n*>/carrier<*k*>" as the selector string to configure this function.
## **Parameters**

|*Input*|||
| :- | :- | :- |
|Name|Type|Description|
|instrumentHandle|niRFmxInstrHandle|Specifies the instrument session. The RFmx obtains this parameter from the RFmxLTE_Initialize) function.|
|selectorString|char[]|Specifies a selector string) comprising of the signal name, subblock number and carrier number. If you do not specify the signal name, the default signal instance is used.<br>Example:<br>"subblock0/carrier0"<br>"signal::sig1/subblock0/carrier0"<br>You can use the RFmxLTE_BuildCarrierString) function to build the selector string.|
|downlinkTestModel|int32|Specifies the EUTRA test model type when you set the RFMXLTE_ATTR_DOWNLINK_CHANNEL_CONFIGURATION_MODE) attribute to RFMXLTE\_VAL\_DOWNLINK\_CHANNEL\_CONFIGURATION\_MODE\_TEST\_MODEL. Refer to section 6.1.1 of the *3GPP 36.141* specification for more information regarding test model configurations. |

|RFMXLTE\_VAL\_DOWNLINK\_TEST\_MODEL\_TM1\_1 (0) |Specifies an E-UTRA Test Model 1. |
| :- | :- |
|RFMXLTE\_VAL\_DOWNLINK\_TEST\_MODEL\_TM1\_2 (1) |Specifies an E-UTRA Test Model 1.2. |
|RFMXLTE\_VAL\_DOWNLINK\_TEST\_MODEL\_TM2 (2) |Specifies an E-UTRA Test Model 2. |
|RFMXLTE\_VAL\_DOWNLINK\_TEST\_MODEL\_TM2A (3) |Specifies an E-UTRA Test Model 2a. |
|RFMXLTE\_VAL\_DOWNLINK\_TEST\_MODEL\_TM2B (8) |Specifies an E-UTRA Test Model 2b. |
|RFMXLTE\_VAL\_DOWNLINK\_TEST\_MODEL\_TM3\_1 (4) |Specifies an E-UTRA Test Model 3.1. |
|RFMXLTE\_VAL\_DOWNLINK\_TEST\_MODEL\_TM3\_1A (7) |Specifies an E-UTRA Test Mode 3.1a. |
|RFMXLTE\_VAL\_DOWNLINK\_TEST\_MODEL\_TM3\_1B (9) |Specifies an E-UTRA Test Model 3.1b. |
|RFMXLTE\_VAL\_DOWNLINK\_TEST\_MODEL\_TM3\_2 (5) |Specifies an E-UTRA Test Model 3.2. |
|RFMXLTE\_VAL\_DOWNLINK\_TEST\_MODEL\_TM3\_3 (6) |Specifies an E-UTRA Test Model 3.3. |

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

# **RFmxLTE\_CfgDownlinkAutoCellIDDetectionEnabled**
int32 \_\_stdcall RFmxLTE\_CfgDownlinkAutoCellIDDetectionEnabled (niRFmxInstrHandle instrumentHandle, char selectorString[], int32 autoCellIDDetectionEnabled);
## **Purpose**
Configures whether the cell ID is configured by the user or auto-detected by the measurement.
## **Parameters**

|*Input*|||
| :- | :- | :- |
|Name|Type|Description|
|instrumentHandle|niRFmxInstrHandle|Specifies the instrument session. The RFmx obtains this parameter from the RFmxLTE_Initialize) function.|
|selectorString|char[]|Specifies a selector string) comprising of the signal name. If you do not specify the signal name, the default signal instance is used. <br>Example:<br>"signal::sig1"<br>You can use the RFmxLTE_BuildSignalString) function to build the selector string.|
|autoCellIDDetectionEnabled|int32|Specifies whether to enable autodetection the of cell ID. If signal being measured does not contain primary and secondary sync signal (PSS/SSS), autodetection of the cell ID is not possible. |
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

# Ch Configuration

# Uplink Configuration

# **RFmxLTE\_CfgPUSCHModulationType**
int32 \_\_stdcall RFmxLTE\_CfgPUSCHModulationType (niRFmxInstrHandle instrumentHandle, char selectorString[], int32 modulationType);
## **Purpose**
Configures the modulation scheme used in the physical uplink shared channel (PUSCH) channel of the signal being measured.
Use "carrier<*k*>" or "subblock<*n*>/carrier<*k*>" as the selector string to configure this function.
## **Parameters**

|*Input*|||
| :- | :- | :- |
|Name|Type|Description|
|instrumentHandle|niRFmxInstrHandle|Specifies the instrument session. The RFmx obtains this parameter from the RFmxLTE_Initialize) function.|
|selectorString|char[]|Specifies a selector string) comprising of the signal name, subblock number and carrier number. If you do not specify the signal name, the default signal instance is used.<br>Example:<br>"subblock0/carrier0"<br>"signal::sig1/subblock0/carrier0"<br>You can use the RFmxLTE_BuildCarrierString) function to build the selector string.|
|modulationType|int32|Specifies the modulation scheme used in the PUSCH channel of the signal being measured. |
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

# **RFmxLTE\_CfgPUSCHResourceBlocks**
int32 \_\_stdcall RFmxLTE\_CfgPUSCHResourceBlocks (niRFmxInstrHandle instrumentHandle, char selectorString[], int32 resourceBlockOffset, int32 numberOfResourceBlocks);
## **Purpose**
Configures the start and number of resource blocks allocated for the physical uplink shared channel (PUSCH) cluster. 
Use "cluster<*l*>" or "carrier<*k*>" or "subblock<*n*>/carrier<*k*>/cluster<*l*>" as the selector string to configure this result.
## **Parameters**

|*Input*|||
| :- | :- | :- |
|Name|Type|Description|
|instrumentHandle|niRFmxInstrHandle|Specifies the instrument session. The RFmx obtains this parameter from the RFmxLTE_Initialize) function.|
|selectorString|char[]|Specifies a selector string) comprising of the signal name, subblock number, carrier number, and the cluster number. If you do not specify the signal name, the default signal instance is used. <br>Example:<br>"subblock0/carrier0/cluster0"<br>"signal::sig1/subblock0/carrier0/cluster0"<br>You can use the RFmxLTE_BuildClusterString) function to build the selector string.|
|resourceBlockOffset|int32|Specifies the starting resource block number of a PUSCH cluster. |
|numberOfResourceBlocks|int32|Specifies the number of consecutive resource blocks in a PUSCH cluster. |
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

# **RFmxLTE\_CfgNumberOfPUSCHResourceBlockClusters**
int32 \_\_stdcall RFmxLTE\_CfgNumberOfPUSCHResourceBlockClusters (niRFmxInstrHandle instrumentHandle, char selectorString[], int32 numberOfResourceBlockClusters);
## **Purpose**
Configures the number of clusters of resource allocations. 
Use "carrier<*k*>" or "subblock<*n*>/carrier<*k*>" as the selector string to configure this function.
## **Parameters**

|*Input*|||
| :- | :- | :- |
|Name|Type|Description|
|instrumentHandle|niRFmxInstrHandle|Specifies the instrument session. The RFmx obtains this parameter from the RFmxLTE_Initialize) function.|
|selectorString|char[]|Specifies a selector string) comprising of the signal name, subblock number and carrier number. If you do not specify the signal name, the default signal instance is used.<br>Example:<br>"subblock0/carrier0"<br>"signal::sig1/subblock0/carrier0"<br>You can use the RFmxLTE_BuildCarrierString) function to build the selector string.|
|numberOfResourceBlockClusters|int32|Specifies the number resource allocation clusters, with each cluster including one or more consecutive resource blocks. For more information about the physical uplink shared channel (PUSCH) number of clusters, refer to 5.5.2.1.1 of the *3GPP TS 36.213* specification. |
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

# **RFmxLTE\_BuildSubblockString**
int32 \_\_stdcall RFmxLTE\_BuildSubblockString (char selectorString[], int32 subblockNumber, int32 selectorStringOutLength, char selectorStringOut[]);
## **Purpose**
Creates the subblock string to use as the selector string with the subblock configuration or fetch attributes and functions.
## **Parameters**

|*Input*|||
| :- | :- | :- |
|Name|Type|Description|
|selectorString|char[]|Specifies a selector string) comprising of the signal name and the result name. If you do not specify the signal name, the default signal instance is used. If you do not specify the result name, the default result instance is used. <br>Example:<br>"signal::sig1"<br>"result::r1"<br>"signal::sig1/result::r1"<br>You can use the RFmxLTE_BuildSignalString) function to build the selector string.|
|subblockNumber|int32|Specifies the number of subblocks that are configured in the intra-band noncontiguous carrier aggregation. Set this parameter to 1, which is the default, for single carrier and intra-band contiguous carrier aggregation. |
|selectorStringOutLength|int32|Specifies the length of the string that is returned by the **selectorStringOut** parameter. To get the minimum buffer size required to build the selector string, set the **selectorStringOutLength** parameter to 0. |
|*Output*|||
|Name|Type|Description|
|selectorStringOut|char[]|Returns the selector string created by this function. |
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

# **RFmxLTE\_BuildCarrierString**
int32 \_\_stdcall RFmxLTE\_BuildCarrierString (char selectorString[], int32 carrierNumber, int32 selectorStringOutLength, char selectorStringOut[]);
## **Purpose**
Creates the carrier string to use as the selector string with the SEM and ACP carrier configuration or fetch attributes and functions.
## **Parameters**

|*Input*|||
| :- | :- | :- |
|Name|Type|Description|
|selectorString|char[]|Specifies a selector string) comprising of the signal name and the result name. If you do not specify the signal name, the default signal instance is used. If you do not specify the result name, the default result instance is used. <br>Example:<br>"signal::sig1"<br>"result::r1"<br>"signal::sig1/result::r1"<br>You can use the RFmxLTE_BuildSignalString) function to build the selector string.|
|carrierNumber|int32|Specifies the carrier number for building the selector string. |
|selectorStringOutLength|int32|Specifies the length of the string that is returned by the **selectorStringOut** parameter. To get the minimum buffer size required to build the selector string, set the **selectorStringOutLength** parameter to 0. |
|*Output*|||
|Name|Type|Description|
|selectorStringOut|char[]|Returns the selector string created by this function. |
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

# **RFmxLTE\_BuildClusterString**
int32 \_\_stdcall RFmxLTE\_BuildClusterString (char selectorString[], int32 clusterNumber, int32 selectorStringOutLength, char selectorStringOut[]);
## **Purpose**
Creates a cluster string to use as the selector string with the ModAcc cluster configuration or the fetch attributes and functions.
## **Parameters**

|*Input*|||
| :- | :- | :- |
|Name|Type|Description|
|selectorString|char[]|Specifies a selector string) comprising of the signal name and the result name. If you do not specify the signal name, the default signal instance is used. If you do not specify the result name, the default result instance is used. <br>Example:<br>"signal::sig1"<br>"result::r1"<br>"signal::sig1/result::r1"<br>You can use the RFmxLTE_BuildSignalString) function to build the selector string.|
|clusterNumber|int32|Specifies the cluster number. |
|selectorStringOutLength|int32|Specifies the length of the string that is returned by the **selectorStringOut** parameter. To get the minimum buffer size required to build the selector string, set the **selectorStringOutLength** parameter to 0. |
|*Output*|||
|Name|Type|Description|
|selectorStringOut|char[]|Returns the selector string created by this function. |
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

# Downlink Configuration

# **RFmxLTE\_CfgDownlinkChannelConfigurationMode**
int32 \_\_stdcall RFmxLTE\_CfgDownlinkChannelConfigurationMode (niRFmxInstrHandle instrumentHandle, char selectorString[], int32 channelConfigurationMode);
## **Purpose**
Configures the downlink channel configuration mode. 
## **Parameters**

|*Input*|||
| :- | :- | :- |
|Name|Type|Description|
|instrumentHandle|niRFmxInstrHandle|Specifies the instrument session. The RFmx obtains this parameter from the RFmxLTE_Initialize) function.|
|selectorString|char[]|Specifies a selector string) comprising of the signal name. If you do not specify the signal name, the default signal instance is used. <br>Example:<br>"signal::sig1"<br>You can use the RFmxLTE_BuildSignalString) function to build the selector string.|
|channelConfigurationMode|int32|Specifies the channel configuration mode. |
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

# **RFmxLTE\_CfgDownlinkAutoChannelDetection**
int32 \_\_stdcall RFmxLTE\_CfgDownlinkAutoChannelDetection (niRFmxInstrHandle instrumentHandle, char selectorString[], int32 autoPDSCHChannelDetectionEnabled, int32 autoControlChannelPowerDetectionEnabled, int32 autoPCFICHCFIDetectionEnabled, int32 reserved);
## **Purpose**
Configures whether the values of physical downlink shared channel (PDSCH) parameters, control channel signal powers, and physical control format indicator channel (PCFICH) CFI are configured by a user or auto-detected by the measurement. The measurement ignores this function, when you set the RFMXLTE_ATTR_LINK_DIRECTION) attribute to RFMXLTE\_VAL\_LINK\_DIRECTION\_UPLINK.
## **Parameters**

|*Input*|||
| :- | :- | :- |
|Name|Type|Description|
|instrumentHandle|niRFmxInstrHandle|Specifies the instrument session. The RFmx obtains this parameter from the RFmxLTE_Initialize) function.|
|selectorString|char[]|Specifies a selector string) comprising of the signal name. If you do not specify the signal name, the default signal instance is used. <br>Example:<br>"signal::sig1"<br>You can use the RFmxLTE_BuildSignalString) function to build the selector string.|
|autoPDSCHChannelDetectionEnabled|int32|Specifies whether the values of the RFMXLTE_ATTR_PDSCH_RESOURCE_BLOCK_ALLOCATION) attribute, the corresponding PDSCH CW0 Modulation Type attribute, and the PDSCH Power attribute are auto-detected by the measurement or user-specified. <br>This parameter is not valid, when you set the RFMXLTE_ATTR_DOWNLINK_CHANNEL_CONFIGURATION_MODE) attribute to RFMXLTE\_VAL\_DOWNLINK\_CHANNEL\_CONFIGURATION\_MODE\_TEST\_MODEL. |

|RFMXLTE\_VAL\_AUTO\_PDSCH\_CHANNEL\_DETECTION\_ENABLED\_FALSE (0) |The value of the RFMXLTE\_ATTR\_PDSCH\_RESOURCE\_BLOCK\_ALLOCATION attribute, the corresponding values of PDSCH CW0 Modulation Type, and the PDSCH Power attribute that you specify are used for the measurement.|
| :- | :- |
|RFMXLTE\_VAL\_AUTO\_PDSCH\_CHANNEL\_DETECTION\_ENABLED\_TRUE (1) |The value of the RFMXLTE\_ATTR\_PDSCH\_RESOURCE\_BLOCK\_ALLOCATION attribute, the corresponding values of PDSCH CW0 Modulation Type, and the PDSCH Power attribute are auto-detected and used for the measurement.|

||||
| :- | :- | :- |
|autoControlChannelPowerDetectionEnabled|int32|Specifies whether the value of PSS Power, SSS Power, PBCH Power, PDCCH Power, and PCFICH Power attributes are auto-detected by the measurement or user-specified. Currently, auto-detectionPHICH Power attribute is not supported.<br>This parameter is not valid, when you set the RFMXLTE\_ATTR\_DOWNLINK\_CHANNEL\_CONFIGURATION\_MODE attribute to RFMXLTE\_VAL\_DOWNLINK\_CHANNEL\_CONFIGURATION\_MODE\_TEST\_MODEL.|

|RFMXLTE\_VAL\_AUTO\_CONTROL\_CHANNEL\_POWER\_DETECTION\_ENABLED\_FALSE (0) |The value of the PSS Power, SSS Power, PDCCH Power, PBCH Power, PHICH Power, and PCFICH Power attributes that you specify are used for the measurement.|
| :- | :- |
|RFMXLTE\_VAL\_AUTO\_CONTROL\_CHANNEL\_POWER\_DETECTION\_ENABLED\_TRUE (1) |The value of the PSS Power, SSS Power, PDCCH Power, PBCH Power, and PCFICH Power attributes are auto-detected and used for the measurement. |

||||
| :- | :- | :- |
|autoPCFICHCFIDetectionEnabled|int32|Specifies whether the value of RFMXLTE_ATTR_PCFICH_CFI) attribute is auto-detected by the measurement or user-specified.<br>This parameter is not valid, when you set the RFMXLTE\_ATTR\_DOWNLINK\_CHANNEL\_CONFIGURATION\_MODE attribute to RFMXLTE\_VAL\_DOWNLINK\_CHANNEL\_CONFIGURATION\_MODE\_TEST\_MODEL. |

|RFMXLTE\_VAL\_AUTO\_PCFICH\_CFI\_DETECTION\_ENABLED\_FALSE (0) |The value of RFMXLTE\_ATTR\_PCFICH\_CFI attribute that you specify is used for the measurement.|
| :- | :- |
|RFMXLTE\_VAL\_AUTO\_PCFICH\_CFI\_DETECTION\_ENABLED\_TRUE (1) |The value of RFMXLTE\_ATTR\_PCFICH\_CFI attribute is auto-detected and used for the measurement. This value is obtained by decoding the PCFICH channel.|

||||
| :- | :- | :- |
|reserved|int32|This parameter is not supported in this release and it is reserved for future enhancements. |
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

# **RFmxLTE\_CfgCellSpecificRatio**
int32 \_\_stdcall RFmxLTE\_CfgCellSpecificRatio (niRFmxInstrHandle instrumentHandle, char selectorString[], int32 cellSpecificRatio);
## **Purpose**
Configures the **cellSpecificRatio** parameter.
Use "carrier<*k*>" or "subblock<*n*>/carrier<*k*>" as the selector string to configure this function.
## **Parameters**

|*Input*|||
| :- | :- | :- |
|Name|Type|Description|
|instrumentHandle|niRFmxInstrHandle|Specifies the instrument session. The RFmx obtains this parameter from the RFmxLTE_Initialize) function.|
|selectorString|char[]|Specifies a selector string) comprising of the signal name, subblock number and carrier number. If you do not specify the signal name, the default signal instance is used.<br>Example:<br>"subblock0/carrier0"<br>"signal::sig1/subblock0/carrier0"<br>You can use the RFmxLTE_BuildCarrierString) function to build the selector string.|
|cellSpecificRatio|int32|Specifies the ratio Ïb/Ïa for the cell-specific ratio of one, two, or four cell-specific antenna ports as described in Table 5.2-1 in section 5.2 of the *3GPP TS 36.213 Specifications*. This parameter determines the power of the channel resource element (RE) in the symbols that do not contain the reference symbols. |

|RFMXLTE\_VAL\_DOWNLINK\_USER\_DEFINED\_RATIO\_P\_B0 (0) |Specifies a ratio of 1 for one antenna port and 5/4 for two or four antenna ports.|
| :- | :- |
|RFMXLTE\_VAL\_DOWNLINK\_USER\_DEFINED\_RATIO\_P\_B1 (1) |Specifies a ratio of 4/5 for one antenna port and 1 for two or four antenna ports.|
|RFMXLTE\_VAL\_DOWNLINK\_USER\_DEFINED\_RATIO\_P\_B2 (2) |Specifies a ratio of 3/5 for one antenna port and 3/4 for two or four antenna ports.|
|RFMXLTE\_VAL\_DOWNLINK\_USER\_DEFINED\_RATIO\_P\_B3 (3) |Specifies a ratio of 2/5 for one antenna port and 1/2 for two or four antenna ports.|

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

# **RFmxLTE\_CfgDownlinkSynchronizationSignal**
int32 \_\_stdcall RFmxLTE\_CfgDownlinkSynchronizationSignal (niRFmxInstrHandle instrumentHandle, char selectorString[], float64 PSSPower, float64 SSSPower);
## **Purpose**
Configures the synchronization signal power relative to the cell-specific reference signal.
Use "carrier<*k*>" or "subblock<*n*>/carrier<*k*>" as the selector string to configure this function.
## **Parameters**

|*Input*|||
| :- | :- | :- |
|Name|Type|Description|
|instrumentHandle|niRFmxInstrHandle|Specifies the instrument session. The RFmx obtains this parameter from the RFmxLTE_Initialize) function.|
|selectorString|char[]|Specifies a selector string) comprising of the signal name, subblock number and carrier number. If you do not specify the signal name, the default signal instance is used.<br>Example:<br>"subblock0/carrier0"<br>"signal::sig1/subblock0/carrier0"<br>You can use the RFmxLTE_BuildCarrierString) function to build the selector string.|
|PSSPower|float64|Specifies the power of the primary synchronization signal (PSS) relative to the power of the cell-specific reference signal. This value is expressed in dB. |
|SSSPower|float64|Specifies the power of the secondary synchronization signal (SSS) relative to the power of the cell-specific reference signal. This value is expressed in dB. |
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

# **RFmxLTE\_CfgPBCH**
int32 \_\_stdcall RFmxLTE\_CfgPBCH (niRFmxInstrHandle instrumentHandle, char selectorString[], float64 PBCHPower);
## **Purpose**
Configures the power of physical broadcast channel (PBCH) power relative to the cell-specific reference signal.
Use "carrier<*k*>" or "subblock<*n*>/carrier<*k*>" as the selector string to configure this function.
## **Parameters**

|*Input*|||
| :- | :- | :- |
|Name|Type|Description|
|instrumentHandle|niRFmxInstrHandle|Specifies the instrument session. The RFmx obtains this parameter from the RFmxLTE_Initialize) function.|
|selectorString|char[]|Specifies a selector string) comprising of the signal name, subblock number and carrier number. If you do not specify the signal name, the default signal instance is used.<br>Example:<br>"subblock0/carrier0"<br>"signal::sig1/subblock0/carrier0"<br>You can use the RFmxLTE_BuildCarrierString) function to build the selector string.|
|PBCHPower|float64|Specifies the power of the PBCH relative to the power of the cell-specific reference signal. This value is expressed in dB. |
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

# **RFmxLTE\_CfgPDCCH**
int32 \_\_stdcall RFmxLTE\_CfgPDCCH (niRFmxInstrHandle instrumentHandle, char selectorString[], float64 PDCCHPower);
## **Purpose**
Configures the physical downlink control channel (PDCCH) power relative to the cell-specific reference signal.
Use "carrier<*k*>" or "subblock<*n*>/carrier<*k*>" as the selector string to configure this function.
## **Parameters**

|*Input*|||
| :- | :- | :- |
|Name|Type|Description|
|instrumentHandle|niRFmxInstrHandle|Specifies the instrument session. The RFmx obtains this parameter from the RFmxLTE_Initialize) function.|
|selectorString|char[]|Specifies a selector string) comprising of the signal name, subblock number and carrier number. If you do not specify the signal name, the default signal instance is used.<br>Example:<br>"subblock0/carrier0"<br>"signal::sig1/subblock0/carrier0"<br>You can use the RFmxLTE_BuildCarrierString) function to build the selector string.|
|PDCCHPower|float64|Specifies the power of the PDCCH relative to the power of the cell-specific reference signal. This value is expressed in dB. |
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

# **RFmxLTE\_CfgDownlinkNumberOfSubframes**
int32 \_\_stdcall RFmxLTE\_CfgDownlinkNumberOfSubframes (niRFmxInstrHandle instrumentHandle, char selectorString[], int32 numberOfSubframes);
## **Purpose**
Configures the number of unique subframes that are transmitted from the DUT.
Use "carrier<*k*>" or "subblock<*n*>/carrier<*k*>" as the selector string to configure this function.
## **Parameters**

|*Input*|||
| :- | :- | :- |
|Name|Type|Description|
|instrumentHandle|niRFmxInstrHandle|Specifies the instrument session. The RFmx obtains this parameter from the RFmxLTE_Initialize) function.|
|selectorString|char[]|Specifies a selector string) comprising of the signal name, subblock number and carrier number. If you do not specify the signal name, the default signal instance is used.<br>Example:<br>"subblock0/carrier0"<br>"signal::sig1/subblock0/carrier0"<br>You can use the RFmxLTE_BuildCarrierString) function to build the selector string.|
|numberOfSubframes|int32|Specifies the number of subframes to be configured. If you set the RFMXLTE_ATTR_DOWNLINK_CHANNEL_CONFIGURATION_MODE) attribute to RFMXLTE\_VAL\_DOWNLINK\_CHANNEL\_CONFIGURATION\_MODE\_TEST\_MODEL, this parameter will be set to 10 for FDD and 20 for TDD by default. |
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

# **RFmxLTE\_CfgPCFICH**
int32 \_\_stdcall RFmxLTE\_CfgPCFICH (niRFmxInstrHandle instrumentHandle, char selectorString[], int32 CFI, float64 power);
## **Purpose**
Configures the **CFI** and **power** parameters of the physical control format indicator channel (PCFICH).
Use "subframe<*l*>" or "carrier<*k*>" or "subblock<*n*>" or "subblock<*n*>/carrier<*k*>/subframe<*l*>" as the selector string to configure this function.
## **Parameters**

|*Input*|||
| :- | :- | :- |
|Name|Type|Description|
|instrumentHandle|niRFmxInstrHandle|Specifies the instrument session. The RFmx obtains this parameter from the RFmxLTE_Initialize) function.|
|selectorString|char[]|Specifies a selector string) comprising of the signal name, subblock number, carrier number, and subframe number. If you do not specify the signal name, the default signal instance is used.<br>Example:<br>"subblock0/carrier0/subframe0"<br>"signal::sig1/subblock0/carrier0/subframe0"<br>You can use the RFmxLTE_BuildSubframeString) function to build the selector string.|
|CFI|int32|Specifies the control format indicator (CFI) carried by PCFICH. CFI is used to compute the number of OFDM symbols which will determine the size of physical downlink control channel (PDCCH) within a subframe. |
|power|float64|Specifies the power of the PCFICH relative to the power of the cell-specific reference signal. This value is expressed in dB. |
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

# **RFmxLTE\_CfgPHICH**
int32 \_\_stdcall RFmxLTE\_CfgPHICH (niRFmxInstrHandle instrumentHandle, char selectorString[], int32 resource, int32 duration, float64 power);
## **Purpose**
Configures the **resource**, **duration**, and **power** parameters of the physical hybrid-ARQ indicator channel (PHICH).
Use "subframe<*l*>" or "carrier<*k*>" or "subblock<*n*>" or "subblock<*n*>/carrier<*k*>/subframe<*l*>" as the selector string to configure this function.
## **Parameters**

|*Input*|||
| :- | :- | :- |
|Name|Type|Description|
|instrumentHandle|niRFmxInstrHandle|Specifies the instrument session. The RFmx obtains this parameter from the RFmxLTE_Initialize) function.|
|selectorString|char[]|Specifies a selector string) comprising of the signal name, subblock number, carrier number, and subframe number. If you do not specify the signal name, the default signal instance is used.<br>Example:<br>"subblock0/carrier0/subframe0"<br>"signal::sig1/subblock0/carrier0/subframe0"<br>You can use the RFmxLTE_BuildSubframeString) function to build the selector string.|
|resource|int32|Specifies the PHICH resource value. This value is expressed in Ng. This parameter is used to calculate number of PHICH resource groups. Refer to section 6.9 of the *3GPP 36.211* specification for more information about PHICH. |
|duration|int32|Specifies the PHICH duration. |
|power|float64|Specifies the power of all BPSK symbols in a PHICH sequence. This value is expressed in dB. |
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

# **RFmxLTE\_CfgNumberOfPDSCHChannels**
int32 \_\_stdcall RFmxLTE\_CfgNumberOfPDSCHChannels (niRFmxInstrHandle instrumentHandle, char selectorString[], int32 numberOfPDSCHChannels);
## **Purpose**
Configures the number of different physical downlink shared channel (PDSCH) allocations in a subframe.
Use "subframe<*l*>" or "carrier<*k*>" or "subblock<*n*>" or "subblock<*n*>/carrier<*k*>/subframe<*l*>" as the selector string to configure this function.
## **Parameters**

|*Input*|||
| :- | :- | :- |
|Name|Type|Description|
|instrumentHandle|niRFmxInstrHandle|Specifies the instrument session. The RFmx obtains this parameter from the RFmxLTE_Initialize) function.|
|selectorString|char[]|Specifies a selector string) comprising of the signal name, subblock number, carrier number, and subframe number. If you do not specify the signal name, the default signal instance is used.<br>Example:<br>"subblock0/carrier0/subframe0"<br>"signal::sig1/subblock0/carrier0/subframe0"<br>You can use the RFmxLTE_BuildSubframeString) function to build the selector string.|
|numberOfPDSCHChannels|int32|Specifies the number of PDSCH allocations in a subframe. |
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

# **RFmxLTE\_CfgPDSCH**
int32 \_\_stdcall RFmxLTE\_CfgPDSCH (niRFmxInstrHandle instrumentHandle, char selectorString[], int32 CW0ModulationType, char resourceBlockAllocation[], float64 power);
## **Purpose**
Configures the codeword0 modulation type, resource block, and relative power of a physical downlink shared channel (PDSCH) allocation.
Use "PDSCH<*m*>" or "subframe<*l*>" or "carrier<*k*>" or "subblock<*n*>" or "subblock<*n*>/carrier<*k*>/subframe<*l*>/PDSCH<*m*>" as the selector string to configure or read this attribute.
## **Parameters**

|*Input*|||
| :- | :- | :- |
|Name|Type|Description|
|instrumentHandle|niRFmxInstrHandle|Specifies the instrument session. The RFmx obtains this parameter from the RFmxLTE_Initialize) function.|
|selectorString|char[]|Specifies a selector string) comprising of the signal name, subblock number, carrier number, subframe number, and PDSCH number. If you do not specify the signal name, the default signal instance is used.<br>Example:<br>"subblock0/carrier0/subframe0/PDSCH0"<br>"signal::sig1/subblock0/carrier0/subframe0/PDSCH0"<br>You can use the RFmxLTE_BuildPDSCHString) function to build the selector string.|
|CW0ModulationType|int32|Specifies the modulation type of Codeword0 PDSCH allocation. |
|resourceBlockAllocation|char[]|Specifies the resource blocks of the PDSCH allocation.<br>The following string formats are supported fo this attribute: <br>1) RBStartValue1-RBStopValue1,RBStartValue2-RBStopValue2 <br>2) RB1,RB2 <br>3) RBStartValue1-RBStopValue1, RB1,RBStartValue2-RBStopValue2,RB2 <br>For example: If the RB allocation is 0-5,7,8,10-15, the RB allocation string specifies contiguous resource blocks from 0 to 5, resource block 7, resource block 8, and contiguous resource blocks from 10 to 15. |
|power|float64|Specifies the PDSCH power level (Ïa) relative to the power of the cell-specific reference signal. This value is expressed in dB. Measurement uses the cell specific Ratio attribute to calculate Ïb. Refer to section 3.3 of the *3GPP 36.521* specifications for more information about Ïa. |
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

# **RFmxLTE\_BuildSubblockString**
int32 \_\_stdcall RFmxLTE\_BuildSubblockString (char selectorString[], int32 subblockNumber, int32 selectorStringOutLength, char selectorStringOut[]);
## **Purpose**
Creates the subblock string to use as the selector string with the subblock configuration or fetch attributes and functions.
## **Parameters**

|*Input*|||
| :- | :- | :- |
|Name|Type|Description|
|selectorString|char[]|Specifies a selector string) comprising of the signal name and the result name. If you do not specify the signal name, the default signal instance is used. If you do not specify the result name, the default result instance is used. <br>Example:<br>"signal::sig1"<br>"result::r1"<br>"signal::sig1/result::r1"<br>You can use the RFmxLTE_BuildSignalString) function to build the selector string.|
|subblockNumber|int32|Specifies the number of subblocks that are configured in the intra-band noncontiguous carrier aggregation. Set this parameter to 1, which is the default, for single carrier and intra-band contiguous carrier aggregation. |
|selectorStringOutLength|int32|Specifies the length of the string that is returned by the **selectorStringOut** parameter. To get the minimum buffer size required to build the selector string, set the **selectorStringOutLength** parameter to 0. |
|*Output*|||
|Name|Type|Description|
|selectorStringOut|char[]|Returns the selector string created by this function. |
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

# **RFmxLTE\_BuildCarrierString**
int32 \_\_stdcall RFmxLTE\_BuildCarrierString (char selectorString[], int32 carrierNumber, int32 selectorStringOutLength, char selectorStringOut[]);
## **Purpose**
Creates the carrier string to use as the selector string with the SEM and ACP carrier configuration or fetch attributes and functions.
## **Parameters**

|*Input*|||
| :- | :- | :- |
|Name|Type|Description|
|selectorString|char[]|Specifies a selector string) comprising of the signal name and the result name. If you do not specify the signal name, the default signal instance is used. If you do not specify the result name, the default result instance is used. <br>Example:<br>"signal::sig1"<br>"result::r1"<br>"signal::sig1/result::r1"<br>You can use the RFmxLTE_BuildSignalString) function to build the selector string.|
|carrierNumber|int32|Specifies the carrier number for building the selector string. |
|selectorStringOutLength|int32|Specifies the length of the string that is returned by the **selectorStringOut** parameter. To get the minimum buffer size required to build the selector string, set the **selectorStringOutLength** parameter to 0. |
|*Output*|||
|Name|Type|Description|
|selectorStringOut|char[]|Returns the selector string created by this function. |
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

# **RFmxLTE\_BuildSubframeString**
int32 \_\_stdcall RFmxLTE\_BuildSubframeString (char selectorString[], int32 subframeNumber, int32 selectorStringOutLength, char selectorStringOut[]);
## **Purpose**
Creates the subframe string to use as the selector string with the configuration or the fetch attributes and functions.
## **Parameters**

|*Input*|||
| :- | :- | :- |
|Name|Type|Description|
|selectorString|char[]|Specifies a selector string) comprising of the signal name, subblock number, and carrier number. If you do not specify the signal name, the default signal instance is used. <br>Example:<br>"subblock0/carrier0"<br>"signal::sig1/subblock0/carrier0"<br>You can use the RFmxLTE_BuildCarrierString) function to build the selector string.|
|subframeNumber|int32|Specifies the subframe number for building the selector string. |
|selectorStringOutLength|int32|Specifies the length of the string that is returned by the **selectorStringOut** parameter. To get the minimum buffer size required to build the selector string, set the **selectorStringOutLength** parameter to 0. |
|*Output*|||
|Name|Type|Description|
|selectorStringOut|char[]|Returns the selector string created by this function. |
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

# Sidelink Configuration

# **RFmxLTE\_CfgPSSCHModulationType**
int32 \_\_stdcall RFmxLTE\_CfgPSSCHModulationType (niRFmxInstrHandle instrumentHandle, char selectorString[], int32 modulationType);
## **Purpose**
Configures the modulation scheme used in the physical sidelink shared channel (PSSCH) channel of the signal being measured.
Use "carrier<*k*>" or "subblock<*n*>/carrier<*k*>" as the selector string to configure this function.
## **Parameters**

|*Input*|||
| :- | :- | :- |
|Name|Type|Description|
|instrumentHandle|niRFmxInstrHandle|Specifies the instrument session. The RFmx obtains this parameter from the RFmxLTE_Initialize) function.|
|selectorString|char[]|Specifies a selector string) comprising of the signal name, subblock number and carrier number. If you do not specify the signal name, the default signal instance is used.<br>Example:<br>"subblock0/carrier0"<br>"signal::sig1/subblock0/carrier0"<br>You can use the RFmxLTE_BuildCarrierString) function to build the selector string.|
|modulationType|int32|Specifies the modulation scheme used in the PSSCH channel of the signal being measured. The default value is RFMXLTE\_VAL\_PSSCH\_MODULATION\_TYPE\_QPSK |

|RFMXLTE\_VAL\_PSSCH\_MODULATION\_TYPE\_QPSK (0) |Specifies a QPSK modulation scheme.|
| :- | :- |
|RFMXLTE\_VAL\_PSSCH\_MODULATION\_TYPE\_QAM16 (1) |Specifies a 16-QAM modulation scheme.|
|RFMXLTE\_VAL\_PSSCH\_MODULATION\_TYPE\_QAM64 (2) |Specifies a 64-QAM modulation scheme.|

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

# **RFmxLTE\_CfgPSSCHResourceBlocks**
int32 \_\_stdcall RFmxLTE\_CfgPSSCHResourceBlocks (niRFmxInstrHandle instrumentHandle, char selectorString[], int32 resourceBlockOffset, int32 numberOfResourceBlocks);
## **Purpose**
Configures the start and number of resource blocks allocated for the physical sidelink shared channel (PSSCH) allocation.
Use "carrier<*k*>" or "subblock<*n*>/carrier<*k*>" as the selector string to configure this function.
## **Parameters**

|*Input*|||
| :- | :- | :- |
|Name|Type|Description|
|instrumentHandle|niRFmxInstrHandle|Specifies the instrument session. The RFmx obtains this parameter from the RFmxLTE_Initialize) function.|
|selectorString|char[]|Specifies a selector string) comprising of the signal name, subblock number and carrier number. If you do not specify the signal name, the default signal instance is used.<br>Example:<br>"subblock0/carrier0"<br>"signal::sig1/subblock0/carrier0"<br>You can use the RFmxLTE_BuildCarrierString) function to build the selector string.|
|resourceBlockOffset|int32|Specifies the starting resource block number of the PSSCH allocation. |
|numberOfResourceBlocks|int32|Specifies the number of consecutive resource blocks in the PSSCH allocation. |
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

# **RFmxLTE\_BuildSubblockString**
int32 \_\_stdcall RFmxLTE\_BuildSubblockString (char selectorString[], int32 subblockNumber, int32 selectorStringOutLength, char selectorStringOut[]);
## **Purpose**
Creates the subblock string to use as the selector string with the subblock configuration or fetch attributes and functions.
## **Parameters**

|*Input*|||
| :- | :- | :- |
|Name|Type|Description|
|selectorString|char[]|Specifies a selector string) comprising of the signal name and the result name. If you do not specify the signal name, the default signal instance is used. If you do not specify the result name, the default result instance is used. <br>Example:<br>"signal::sig1"<br>"result::r1"<br>"signal::sig1/result::r1"<br>You can use the RFmxLTE_BuildSignalString) function to build the selector string.|
|subblockNumber|int32|Specifies the number of subblocks that are configured in the intra-band noncontiguous carrier aggregation. Set this parameter to 1, which is the default, for single carrier and intra-band contiguous carrier aggregation. |
|selectorStringOutLength|int32|Specifies the length of the string that is returned by the **selectorStringOut** parameter. To get the minimum buffer size required to build the selector string, set the **selectorStringOutLength** parameter to 0. |
|*Output*|||
|Name|Type|Description|
|selectorStringOut|char[]|Returns the selector string created by this function. |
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

# **RFmxLTE\_BuildCarrierString**
int32 \_\_stdcall RFmxLTE\_BuildCarrierString (char selectorString[], int32 carrierNumber, int32 selectorStringOutLength, char selectorStringOut[]);
## **Purpose**
Creates the carrier string to use as the selector string with the SEM and ACP carrier configuration or fetch attributes and functions.
## **Parameters**

|*Input*|||
| :- | :- | :- |
|Name|Type|Description|
|selectorString|char[]|Specifies a selector string) comprising of the signal name and the result name. If you do not specify the signal name, the default signal instance is used. If you do not specify the result name, the default result instance is used. <br>Example:<br>"signal::sig1"<br>"result::r1"<br>"signal::sig1/result::r1"<br>You can use the RFmxLTE_BuildSignalString) function to build the selector string.|
|carrierNumber|int32|Specifies the carrier number for building the selector string. |
|selectorStringOutLength|int32|Specifies the length of the string that is returned by the **selectorStringOut** parameter. To get the minimum buffer size required to build the selector string, set the **selectorStringOutLength** parameter to 0. |
|*Output*|||
|Name|Type|Description|
|selectorStringOut|char[]|Returns the selector string created by this function. |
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

# Nbiot Configuration

# **RFmxLTE\_CfgNBIoTComponentCarrier**
int32 \_\_stdcall RFmxLTE\_CfgNBIoTComponentCarrier (niRFmxInstrHandle instrumentHandle, char selectorString[], int32 NCellID, int32 uplinkSubcarrierSpacing);
## **Purpose**
Configures the Ncell ID and Uplink Subcarrier Spacing parameters for the NB-IoT signal.
Use "carrier<*k*>" or "subblock<*n*>/carrier<*k*>" as the selector string to configure this function.
## **Parameters**

|*Input*|||
| :- | :- | :- |
|Name|Type|Description|
|instrumentHandle|niRFmxInstrHandle|Specifies the instrument session. The RFmx obtains this parameter from the RFmxLTE_Initialize) function.|
|selectorString|char[]|Specifies a selector string) comprising of the signal name, subblock number and carrier number. If you do not specify the signal name, the default signal instance is used.<br>Example:<br>"subblock0/carrier0"<br>"signal::sig1/subblock0/carrier0"<br>You can use the RFmxLTE_BuildCarrierString) function to build the selector string.|
|NCellID|int32|Specifies the narrowband physical layer cell identity. |
|uplinkSubcarrierSpacing|int32|Specifies the subcarrier bandwidth of an NB-IoT signal. This parameter specifies the spacing between adjacent subcarriers. |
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

# **RFmxLTE\_CfgNPUSCHFormat**
int32 \_\_stdcall RFmxLTE\_CfgNPUSCHFormat (niRFmxInstrHandle instrumentHandle, char selectorString[], int32 format);
## **Purpose**
Configures the format of the narrowband physical uplink shared channel (NPUSCH).
Use "carrier<*k*>" or "subblock<*n*>/carrier<*k*>" as the selector string to configure this function.
## **Parameters**

|*Input*|||
| :- | :- | :- |
|Name|Type|Description|
|instrumentHandle|niRFmxInstrHandle|Specifies the instrument session. The RFmx obtains this parameter from the RFmxLTE_Initialize) function.|
|selectorString|char[]|Specifies a selector string) comprising of the signal name, subblock number and carrier number. If you do not specify the signal name, the default signal instance is used.<br>Example:<br>"subblock0/carrier0"<br>"signal::sig1/subblock0/carrier0"<br>You can use the RFmxLTE_BuildCarrierString) function to build the selector string.|
|format|int32|Specifies the NPUSCH format. A value of 1 indicates that NPUSCH carries user data (UL-SCH) and a value of 2 indicates, NPUSCH carries uplink control information. |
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

# **RFmxLTE\_CfgAutoNPUSCHChannelDetectionEnabled**
int32 \_\_stdcall RFmxLTE\_CfgAutoNPUSCHChannelDetectionEnabled (niRFmxInstrHandle instrumentHandle, char selectorString[], int32 autoNPUSCHChannelDetectionEnabled);
## **Purpose**
Configures whether the values of the RFMXLTE_ATTR_NPUSCH_TONE_OFFSET), NPUSCH Num Tones, and RFMXLTE_ATTR_NPUSCH_MODULATION_TYPE) attributes for the NPUSCH channel are auto-detected by the measurement or specified by you.
## **Parameters**

|*Input*|||
| :- | :- | :- |
|Name|Type|Description|
|instrumentHandle|niRFmxInstrHandle|Specifies the instrument session. The RFmx obtains this parameter from the RFmxLTE_Initialize) function.|
|selectorString|char[]|Specifies a selector string) comprising of the signal name. If you do not specify the signal name, the default signal instance is used. <br>Example:<br>"signal::sig1"<br>You can use the RFmxLTE_BuildSignalString) function to build the selector string.|
|autoNPUSCHChannelDetectionEnabled|int32|Specifies whether the values of RFMXLTE\_ATTR\_NPUSCH\_TONE\_OFFSET, NPUSCH Number of Tones, and RFMXLTE\_ATTR\_NPUSCH\_MODULATION\_TYPE attributes are auto-detected by the measurement or specified by you. |

|RFMXLTE\_VAL\_AUTO\_NPUSCH\_CHANNEL\_DETECTION\_ENABLED\_FALSE (0) |The measurement uses the values that you specify for the RFMXLTE\_ATTR\_NPUSCH\_TONE\_OFFSET, NPUSCH Number of Tones, and NPUSCH ModType attributes.|
| :- | :- |
|RFMXLTE\_VAL\_AUTO\_NPUSCH\_CHANNEL\_DETECTION\_ENABLED\_TRUE (1) |The measurement uses the values of the RFMXLTE\_ATTR\_NPUSCH\_TONE\_OFFSET, NPUSCHÂ Number of Tones, and RFMXLTE\_ATTR\_NPUSCH\_MODULATION\_TYPE attributes that are auto-detected.|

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

# **RFmxLTE\_CfgNPUSCHTones**
int32 \_\_stdcall RFmxLTE\_CfgNPUSCHTones (niRFmxInstrHandle instrumentHandle, char selectorString[], int32 toneOffset, int32 numberOfTones, int32 modulationType);
## **Purpose**
Configures the values of **toneOffset**, **numberOfTones**, and **modulationType** parameters for NPUSCH channel.
Use "carrier<*k*>" or "subblock<*n*>/carrier<*k*>" as the selector string to configure this function.
## **Parameters**

|*Input*|||
| :- | :- | :- |
|Name|Type|Description|
|instrumentHandle|niRFmxInstrHandle|Specifies the instrument session. The RFmx obtains this parameter from the RFmxLTE_Initialize) function.|
|selectorString|char[]|Specifies a selector string) comprising of the signal name, subblock number and carrier number. If you do not specify the signal name, the default signal instance is used.<br>Example:<br>"subblock0/carrier0"<br>"signal::sig1/subblock0/carrier0"<br>You can use the RFmxLTE_BuildCarrierString) function to build the selector string.|
|toneOffset|int32|Specifies the location of the starting subcarrier (tone) within the 200 kHz bandwidth that is allocated to the NPUSCH channel. <br>For 15 kHz subcarrier spacing, the valid values are as follows:<br>For 3.75 kHz subcarrier spacing, the valid values are 0 to 47, inclusive.|
|numberOfTones|int32|Specifies the number of subcarriers (tones) within the 200 kHz bandwidth that is allocated to the NPUSCH channel. <br><br>For Format 1 and 15 kHz subcarrier spacing, the valid values are 1, 3, 6, and 12.<br>For Format 1, 3.75 kHz subcarrier spacing, and Format 2, the valid value is 1.|
|modulationType|int32|Specifies the modulation type that is used by the NPUSCH channel. <br>This parameter is valid when **numberOfTones** is equal to 1 and RFMXLTE_ATTR_NPUSCH_FORMAT) is equal to 1. The modulation type for other configurations is defined in Table 10.1.3.2-1 of the *3GPP TS 36.211* specification.|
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

# **RFmxLTE\_CfgNPUSCHStartingSlot**
int32 \_\_stdcall RFmxLTE\_CfgNPUSCHStartingSlot (niRFmxInstrHandle instrumentHandle, char selectorString[], int32 startingSlot);
## **Purpose**
Configures the starting slot of the NPUSCH burst.
Use "carrier<*k*>" or "subblock<*n*>/carrier<*k*>" as the selector string to configure this function.
## **Parameters**

|*Input*|||
| :- | :- | :- |
|Name|Type|Description|
|instrumentHandle|niRFmxInstrHandle|Specifies the instrument session. The RFmx obtains this parameter from the RFmxLTE_Initialize) function.|
|selectorString|char[]|Specifies a selector string) comprising of the signal name, subblock number and carrier number. If you do not specify the signal name, the default signal instance is used.<br>Example:<br>"subblock0/carrier0"<br>"signal::sig1/subblock0/carrier0"<br>You can use the RFmxLTE_BuildCarrierString) function to build the selector string.|
|startingSlot|int32|Specifies the starting slot number of the NPUSCH burst. |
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

# **RFmxLTE\_CfgNPUSCHDMRS**
int32 \_\_stdcall RFmxLTE\_CfgNPUSCHDMRS (niRFmxInstrHandle instrumentHandle, char selectorString[], int32 NPUSCHDMRSBaseSequenceMode, int32 NPUSCHDMRSBaseSequenceIndex, int32 NPUSCHDMRSCyclicShift, int32 NPUSCHDMRSGroupHoppingEnabled, int32 NPUSCHDMRSDeltaSS);
## **Purpose**
Configures the base sequence mode, base sequence index, cyclic shift, delta sequence shift of the narrowband physical uplink shared channel (NPUSCH) DMRS and specifies whether group hopping is enabled.
Use "carrier<*k*>" or "subblock<*n*>/carrier<*k*>" as the selector string to configure this function.
## **Parameters**

|*Input*|||
| :- | :- | :- |
|Name|Type|Description|
|instrumentHandle|niRFmxInstrHandle|Specifies the instrument session. The RFmx obtains this parameter from the RFmxLTE_Initialize) function.|
|selectorString|char[]|Specifies a selector string) comprising of the signal name, subblock number and carrier number. If you do not specify the signal name, the default signal instance is used.<br>Example:<br>"subblock0/carrier0"<br>"signal::sig1/subblock0/carrier0"<br>You can use the RFmxLTE_BuildCarrierString) function to build the selector string.|
|NPUSCHDMRSBaseSequenceMode|int32|Specifies whether the **NPUSCHDMRSBaseSequenceIndex** is computed by the measurement or user-specified. This parameter is valid when you set the **NPUSCHDMRSGroupHoppingEnabled** parameter to RFMXLTE\_VAL\_NPUSCH\_DMRS\_GROUP\_HOPPING\_ENABLED\_FALSE, the value of RFMXLTE_ATTR_NPUSCH_FORMAT) attribute to 1, and the value of NPUSCH Number of Tones attribute to 3, 6, or 12. |

|RFMXLTE\_VAL\_NPUSCH\_DMRS\_BASE\_SEQUENCE\_MODE\_MANUAL (0) |The measurement uses the value that you specify for the **NPUSCHDMRSBaseSequenceIndex** parameter.|
| :- | :- |
|RFMXLTE\_VAL\_NPUSCH\_DMRS\_BASE\_SEQUENCE\_MODE\_AUTO (1) |The measurement uses the value of RFMXLTE_ATTR_NCELL_ID) attribute to compute the **NPUSCHDMRSBaseSequenceIndex** as defined in section 10.1.4.1.2 of the *3GPP TS 36.211* specification.|

||||
| :- | :- | :- |
|NPUSCHDMRSBaseSequenceIndex|int32|Specifies the base sequence index of the NPUSCH DMRS as defined in section 10.1.4.1.2 of the *3GPP TS 36.211* specification. This parameter is valid when you set the **NPUSCHDMRSGroupHoppingEnabled** parameter to RFMXLTE\_VAL\_NPUSCH\_DMRS\_GROUP\_HOPPING\_ENABLED\_FALSE, the **NPUSCHDMRSBaseSequenceMode** parameter to RFMXLTE\_VAL\_NPUSCH\_DMRS\_BASE\_SEQUENCE\_MODE\_MANUAL, and the value of NPUSCH Number of Tones attribute to 3, 6, or 12. |
|NPUSCHDMRSCyclicShift|int32|Specifies the cyclic shift of the NPUSCH DMRS as defined in table 10.1.4.1.2-3 of the *3GPP TS 36.211* specification.<br>This parameter is valid when you set the value of RFMXLTE_ATTR_NPUSCH_NUMBER_OF_TONES) attribute to 3 or 6. If the value of RFMXLTE\_ATTR\_NPUSCH\_NUMBER\_OF\_TONES attribute is 12, the NPUSCH DMRS Cyclic Shift parameter has a fixed value of 0.|
|NPUSCHDMRSGroupHoppingEnabled|int32|Specifies whether group hopping is enabled for the NPUSCH DMRS. This parameter is valid when the value of RFMXLTE_ATTR_NPUSCH_FORMAT) is equal to 1. |

|RFMXLTE\_VAL\_NPUSCH\_DMRS\_GROUP\_HOPPING\_ENABLED\_FALSE (0) |Group hopping is disabled.|
| :- | :- |
|RFMXLTE\_VAL\_NPUSCH\_DMRS\_GROUP\_HOPPING\_ENABLED\_TRUE (1) |Group hopping is enabled. The sequence group number is calculated as defined in section 10.1.4.1.3 of the *3GPP TS 36.211* specification|

||||
| :- | :- | :- |
|NPUSCHDMRSDeltaSS|int32|Specifies the delta sequence shift of the NPUSCH DMRS that is used to calculate the sequence shift pattern, which in turn is used to compute the sequence group number as defined in section 10.1.4.1.3 of the *3GPP TS 36.211* specification. This parameter is valid when you set the **NPUSCHDMRSGroupHoppingEnabled** parameter to RFMXLTE\_VAL\_NPUSCH\_DMRS\_GROUP\_HOPPING\_ENABLED\_TRUE. The default value is 0. Valid values are 0 to 29, inclusive. |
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

# **RFmxLTE\_CfgEMTCAnalysisEnabled**
int32 \_\_stdcall RFmxLTE\_CfgEMTCAnalysisEnabled (niRFmxInstrHandle instrumentHandle, char selectorString[], int32 EMTCAnalysisEnabled);
## **Purpose**
Configures whether the component carrier contains an enhanced machine type communications (Cat-M1 or Cat-M2) transmission.
Use "carrier<*k*>" or "subblock<*n*>/carrier<*k*>" as the selector string to configure this function.
## **Parameters**

|*Input*|||
| :- | :- | :- |
|Name|Type|Description|
|instrumentHandle|niRFmxInstrHandle|Specifies the instrument session. The RFmx obtains this parameter from the RFmxLTE_Initialize) function.|
|selectorString|char[]|Specifies a selector string) comprising of the signal name, subblock number and carrier number. If you do not specify the signal name, the default signal instance is used.<br>Example:<br>"subblock0/carrier0"<br>"signal::sig1/subblock0/carrier0"<br>You can use the RFmxLTE_BuildCarrierString) function to build the selector string.|
|EMTCAnalysisEnabled|int32|Specifies whether the component carrier contains an eMTC transmission. |

|RFMXLTE\_VAL\_EMTC\_ANALYSIS\_ENABLED\_FALSE (0) |The measurement considers the signal as LTE FDD/TDD transmission.|
| :- | :- |
|RFMXLTE\_VAL\_EMTC\_ANALYSIS\_ENABLED\_TRUE (1) |Detects the eMTC half duplex pattern, narrow band hopping, and eMTC guard symbols present in the uplink transmission. |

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

# Lte Array Configuration

# **RFmxLTE\_CfgComponentCarrierArray**
int32 \_\_stdcall RFmxLTE\_CfgComponentCarrierArray (niRFmxInstrHandle instrumentHandle, char selectorString[], float64 componentCarrierBandwidth[], float64 componentCarrierFrequency[], int32 cellID[], int32 numberOfElements);
## **Purpose**
Configures an array of bandwidths, carrier offset frequencies, and cell IDs of component carriers.
Use "subblock<*n*>" as the selector string to configure this function. 
## **Parameters**

|*Input*|||
| :- | :- | :- |
|Name|Type|Description|
|instrumentHandle|niRFmxInstrHandle|Specifies the instrument session. The RFmx obtains this parameter from the RFmxLTE_Initialize) function.|
|selectorString|char[]|Specifies a selector string) comprising of the signal name and the subblock number. If you do not specify the signal name, the default signal instance is used. <br>Example:<br>"subblock0"<br>"signal::sig1/subblock0"<br>You can use the RFmxLTE_BuildSubblockString) function to build the selector string.|
|componentCarrierBandwidth|float64[]|Specifies the array of channel bandwidths of the signal being measured. |
|componentCarrierFrequency|float64[]|Specifies the array of offsets of the component carrier from the subblock center frequency that you configure in the RFMXLTE_ATTR_CENTER_FREQUENCY) attribute. This parameter is applicable only if you set the RFMXLTE_ATTR_COMPONENT_CARRIER_SPACING_TYPE) attribute to RFMXLTE\_VAL\_COMPONENT\_CARRIER\_SPACING\_TYPE\_USER. |
|cellID|int32[]|Specifies the array of the physical layer cell identities. |
|numberOfElements|int32|Specifies the number of elements in each array.|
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

# **RFmxLTE\_CfgDownlinkTestModelArray**
int32 \_\_stdcall RFmxLTE\_CfgDownlinkTestModelArray (niRFmxInstrHandle instrumentHandle, char selectorString[], int32 downlinkTestModel[], int32 numberOfElements);
## **Purpose**
Configures the EUTRA test model type for each component carrier within the subblock.
## **Parameters**

|*Input*|||
| :- | :- | :- |
|Name|Type|Description|
|instrumentHandle|niRFmxInstrHandle|Specifies the instrument session. The RFmx obtains this parameter from the RFmxLTE_Initialize) function.|
|selectorString|char[]|Specifies a selector string) comprising of the signal name and the subblock number. If you do not specify the signal name, the default signal instance is used. <br>Example:<br>"subblock0"<br>"signal::sig1/subblock0"<br>You can use the RFmxLTE_BuildSubblockString) function to build the selector string.|
|downlinkTestModel|int32[]|Specifies the array of EUTRA test model types when you set the RFMXLTE_ATTR_DOWNLINK_CHANNEL_CONFIGURATION_MODE) attribute to RFMXLTE\_VAL\_DOWNLINK\_CHANNEL\_CONFIGURATION\_MODE\_TEST\_MODEL. Refer to section 6.1.1 of the *3GPP 36.141* specification for more information regarding test model configurations. |

|RFMXLTE\_VAL\_DOWNLINK\_TEST\_MODEL\_TM1\_1 (0) |Specifies an E-UTRA Test Model 1. |
| :- | :- |
|RFMXLTE\_VAL\_DOWNLINK\_TEST\_MODEL\_TM1\_2 (1) |Specifies an E-UTRA Test Model 1.2. |
|RFMXLTE\_VAL\_DOWNLINK\_TEST\_MODEL\_TM2 (2) |Specifies an E-UTRA Test Model 2. |
|RFMXLTE\_VAL\_DOWNLINK\_TEST\_MODEL\_TM2A (3) |Specifies an E-UTRA Test Model 2a. |
|RFMXLTE\_VAL\_DOWNLINK\_TEST\_MODEL\_TM2B (8) |Specifies an E-UTRA Test Model 2b. |
|RFMXLTE\_VAL\_DOWNLINK\_TEST\_MODEL\_TM3\_1 (4) |Specifies an E-UTRA Test Model 3.1. |
|RFMXLTE\_VAL\_DOWNLINK\_TEST\_MODEL\_TM3\_1A (7) |Specifies an E-UTRA Test Mode 3.1a. |
|RFMXLTE\_VAL\_DOWNLINK\_TEST\_MODEL\_TM3\_1B (9) |Specifies an E-UTRA Test Model 3.1b. |
|RFMXLTE\_VAL\_DOWNLINK\_TEST\_MODEL\_TM3\_2 (5) |Specifies an E-UTRA Test Model 3.2. |
|RFMXLTE\_VAL\_DOWNLINK\_TEST\_MODEL\_TM3\_3 (6) |Specifies an E-UTRA Test Model 3.3. |

||||
| :- | :- | :- |
|numberOfElements|int32|Specifies the number of elements in each array.|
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

# **RFmxLTE\_BuildSubblockString**
int32 \_\_stdcall RFmxLTE\_BuildSubblockString (char selectorString[], int32 subblockNumber, int32 selectorStringOutLength, char selectorStringOut[]);
## **Purpose**
Creates the subblock string to use as the selector string with the subblock configuration or fetch attributes and functions.
## **Parameters**

|*Input*|||
| :- | :- | :- |
|Name|Type|Description|
|selectorString|char[]|Specifies a selector string) comprising of the signal name and the result name. If you do not specify the signal name, the default signal instance is used. If you do not specify the result name, the default result instance is used. <br>Example:<br>"signal::sig1"<br>"result::r1"<br>"signal::sig1/result::r1"<br>You can use the RFmxLTE_BuildSignalString) function to build the selector string.|
|subblockNumber|int32|Specifies the number of subblocks that are configured in the intra-band noncontiguous carrier aggregation. Set this parameter to 1, which is the default, for single carrier and intra-band contiguous carrier aggregation. |
|selectorStringOutLength|int32|Specifies the length of the string that is returned by the **selectorStringOut** parameter. To get the minimum buffer size required to build the selector string, set the **selectorStringOutLength** parameter to 0. |
|*Output*|||
|Name|Type|Description|
|selectorStringOut|char[]|Returns the selector string created by this function. |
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

# **RFmxLTE\_BuildCarrierString**
int32 \_\_stdcall RFmxLTE\_BuildCarrierString (char selectorString[], int32 carrierNumber, int32 selectorStringOutLength, char selectorStringOut[]);
## **Purpose**
Creates the carrier string to use as the selector string with the SEM and ACP carrier configuration or fetch attributes and functions.
## **Parameters**

|*Input*|||
| :- | :- | :- |
|Name|Type|Description|
|selectorString|char[]|Specifies a selector string) comprising of the signal name and the result name. If you do not specify the signal name, the default signal instance is used. If you do not specify the result name, the default result instance is used. <br>Example:<br>"signal::sig1"<br>"result::r1"<br>"signal::sig1/result::r1"<br>You can use the RFmxLTE_BuildSignalString) function to build the selector string.|
|carrierNumber|int32|Specifies the carrier number for building the selector string. |
|selectorStringOutLength|int32|Specifies the length of the string that is returned by the **selectorStringOut** parameter. To get the minimum buffer size required to build the selector string, set the **selectorStringOutLength** parameter to 0. |
|*Output*|||
|Name|Type|Description|
|selectorStringOut|char[]|Returns the selector string created by this function. |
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

# **RFmxLTE\_BuildClusterString**
int32 \_\_stdcall RFmxLTE\_BuildClusterString (char selectorString[], int32 clusterNumber, int32 selectorStringOutLength, char selectorStringOut[]);
## **Purpose**
Creates a cluster string to use as the selector string with the ModAcc cluster configuration or the fetch attributes and functions.
## **Parameters**

|*Input*|||
| :- | :- | :- |
|Name|Type|Description|
|selectorString|char[]|Specifies a selector string) comprising of the signal name and the result name. If you do not specify the signal name, the default signal instance is used. If you do not specify the result name, the default result instance is used. <br>Example:<br>"signal::sig1"<br>"result::r1"<br>"signal::sig1/result::r1"<br>You can use the RFmxLTE_BuildSignalString) function to build the selector string.|
|clusterNumber|int32|Specifies the cluster number. |
|selectorStringOutLength|int32|Specifies the length of the string that is returned by the **selectorStringOut** parameter. To get the minimum buffer size required to build the selector string, set the **selectorStringOutLength** parameter to 0. |
|*Output*|||
|Name|Type|Description|
|selectorStringOut|char[]|Returns the selector string created by this function. |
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

# Modacc Configuration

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

# ACP Configuration

# **RFmxLTE\_ACPCfgAveraging**
int32 \_\_stdcall RFmxLTE\_ACPCfgAveraging (niRFmxInstrHandle instrumentHandle, char selectorString[], int32 averagingEnabled, int32 averagingCount, int32 averagingType);
## **Purpose**
Configures averaging for the ACP measurement.
## **Parameters**

|*Input*|||
| :- | :- | :- |
|Name|Type|Description|
|instrumentHandle|niRFmxInstrHandle|Specifies the instrument session. The RFmx obtains this parameter from the RFmxLTE_Initialize) function.|
|selectorString|char[]|Specifies a selector string) comprising of the signal name. If you do not specify the signal name, the default signal instance is used. <br>Example:<br>"signal::sig1"<br>You can use the RFmxLTE_BuildSignalString) function to build the selector string.|
|averagingEnabled|int32|Specifies whether to enable averaging for the measurement. |

|RFMXLTE\_VAL\_ACP\_AVERAGING\_ENABLED\_FALSE (0) |The measurement is performed on a single acquisition.|
| :- | :- |
|RFMXLTE\_VAL\_ACP\_AVERAGING\_ENABLED\_TRUE (1) |The measurement is averaged over multiple acquisitions. The number of acquisitions is obtained by the **averagingCount** parameter.|

||||
| :- | :- | :- |
|averagingCount|int32|Specifies the number of acquisitions used for averaging when you set the **averagingEnabled** parameter to RFMXLTE\_VAL\_ACP\_AVERAGING\_ENABLED\_TRUE. |
|averagingType|int32|Specifies the averaging type for averaging multiple spectrum acquisitions. The averaged spectrum is used for the measurement. |

|RFMXLTE\_VAL\_ACP\_AVERAGING\_TYPE\_RMS (0) |The power spectrum is linearly averaged. RMS averaging reduces signal fluctuations but not the noise floor. |
| :- | :- |
|RFMXLTE\_VAL\_ACP\_AVERAGING\_TYPE\_LOG (1) |The power spectrum is averaged in a logarithmic scale.|
|RFMXLTE\_VAL\_ACP\_AVERAGING\_TYPE\_SCALAR (2) |The square root of the power spectrum is averaged.|
|RFMXLTE\_VAL\_ACP\_AVERAGING\_TYPE\_MAXIMUM (3) |The peak power in the spectrum at each frequency bin is retained from one acquisition to the next.|
|RFMXLTE\_VAL\_ACP\_AVERAGING\_TYPE\_MINIMUM (4) |The lowest power in the spectrum at each frequency bin is retained from one acquisition to the next.|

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

# **RFmxLTE\_ACPCfgSweepTime**
int32 \_\_stdcall RFmxLTE\_ACPCfgSweepTime (niRFmxInstrHandle instrumentHandle, char selectorString[], int32 sweepTimeAuto, float64 sweepTimeInterval);
## **Purpose**
Configures the sweep time.
## **Parameters**

|*Input*|||
| :- | :- | :- |
|Name|Type|Description|
|instrumentHandle|niRFmxInstrHandle|Specifies the instrument session. The RFmx obtains this parameter from the RFmxLTE_Initialize) function.|
|selectorString|char[]|Specifies a selector string) comprising of the signal name. If you do not specify the signal name, the default signal instance is used. <br>Example:<br>"signal::sig1"<br>You can use the RFmxLTE_BuildSignalString) function to build the selector string.|
|sweepTimeAuto|int32|Specifies whether the measurement computes the sweep time. |

|RFMXLTE\_VAL\_ACP\_SWEEP\_TIME\_AUTO\_FALSE (0) |The measurement uses the sweep time that you specify in the **sweepTimeInterval** parameter.|
| :- | :- |
|RFMXLTE\_VAL\_ACP\_SWEEP\_TIME\_AUTO\_TRUE (1) |The measurement uses a sweep time of 1 ms.|

||||
| :- | :- | :- |
|sweepTimeInterval|float64|Specifies the sweep time when you set the **sweepTimeAuto** parameter to RFMXLTE\_VAL\_ACP\_SWEEP\_TIME\_AUTO\_FALSE. This value is expressed in seconds. |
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

# **RFmxLTE\_ACPCfgNoiseCompensationEnabled**
int32 \_\_stdcall RFmxLTE\_ACPCfgNoiseCompensationEnabled (niRFmxInstrHandle instrumentHandle, char selectorString[], int32 noiseCompensationEnabled);
## **Purpose**
Configures compensation of the channel powers for the inherent noise floor of the signal analyzer.
## **Parameters**

|*Input*|||
| :- | :- | :- |
|Name|Type|Description|
|instrumentHandle|niRFmxInstrHandle|Specifies the instrument session. The RFmx obtains this parameter from the RFmxLTE_Initialize) function.|
|selectorString|char[]|Specifies a selector string) comprising of the signal name. If you do not specify the signal name, the default signal instance is used. <br>Example:<br>"signal::sig1"<br>You can use the RFmxLTE_BuildSignalString) function to build the selector string.|
|noiseCompensationEnabled|int32|Specifies whether to enable compensation of the channel powers for the inherent noise floor of the signal analyzer. |

|RFMXLTE\_VAL\_ACP\_NOISE\_COMPENSATION\_ENABLED\_FALSE (0) |Disables compensation of the channel powers for the noise floor of the signal analyzer.|
| :- | :- |
|RFMXLTE\_VAL\_ACP\_NOISE\_COMPENSATION\_ENABLED\_TRUE (1) |Enables compensation of the channel powers for the noise floor of the signal analyzer. The noise floor of the signal analyzer is measured for the RF path used by the ACP measurement and cached for future use. If signal analyzer or measurement parameters change, noise floors are remeasured.<br>**supportedDevices:** PXIe-5663/5665/5668, PXIe-5830/5831/5832 |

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

# **RFmxLTE\_ACPCfgMeasurementMethod**
int32 \_\_stdcall RFmxLTE\_ACPCfgMeasurementMethod (niRFmxInstrHandle instrumentHandle, char selectorString[], int32 measurementMethod);
## **Purpose**
Configures the method for performing the ACP measurement.
## **Parameters**

|*Input*|||
| :- | :- | :- |
|Name|Type|Description|
|instrumentHandle|niRFmxInstrHandle|Specifies the instrument session. The RFmx obtains this parameter from the RFmxLTE_Initialize) function.|
|selectorString|char[]|Specifies a selector string) comprising of the signal name. If you do not specify the signal name, the default signal instance is used. <br>Example:<br>"signal::sig1"<br>You can use the RFmxLTE_BuildSignalString) function to build the selector string.|
|measurementMethod|int32|Specifies the method for performing the ACP measurement. |

|RFMXLTE\_VAL\_ACP\_MEASUREMENT\_METHOD\_NORMAL (0) |The ACP measurement acquires the spectrum using the same signal analyzer setting across frequency bands. Use this method when measurement speed is desirable over higher dynamic range.|
| :- | :- |
|RFMXLTE\_VAL\_ACP\_MEASUREMENT\_METHOD\_DYNAMIC\_RANGE (1) |The ACP measurement acquires the spectrum using the hardware-specific optimizations for different frequency bands. Use this method to get the best dynamic range. Supported Devices: PXIe-5665/5668R|
|RFMXLTE\_VAL\_ACP\_MEASUREMENT\_METHOD\_SEQUENTIAL\_FFT (2) |The ACP measurement acquires I/Q samples specified by the RFMXLTE_ATTR_ACP_SWEEP_TIME_INTERVAL) attribute. These samples are divided into smaller chunks defined by the RFMXLTE_ATTR_ACP_SEQUENTIAL_FFT_SIZE) attribute, and FFT is computed on each of these chunks. The resultant FFTs are averaged to get the spectrum and is used to compute ACP. If the total acquired samples is not an integer multiple of the FFT size, the remaining samples at the end of the acquisition are not used. If the total acquired samples is not an integer multiple of the FFT size, the remaining samples at the end of the acquisition are not used. Use this method to optimize for speed. The accuracy of results may be reduced when using this measurement method.|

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

# **RFmxLTE\_ACPCfgConfigurableNumberOfOffsetsEnabled**
int32 \_\_stdcall RFmxLTE\_ACPCfgConfigurableNumberOfOffsetsEnabled (niRFmxInstrHandle instrumentHandle, char selectorString[], int32 configurableNumberOfOffsetsEnabled);
## **Purpose**
Configures whether the number of offsets will be computed by the measurement or configured by the user.
## **Parameters**

|*Input*|||
| :- | :- | :- |
|Name|Type|Description|
|instrumentHandle|niRFmxInstrHandle|Specifies the instrument session. The RFmx obtains this parameter from the RFmxLTE_Initialize) function.|
|selectorString|char[]|Specifies a selector string) comprising of the signal name. If you do not specify the signal name, the default signal instance is used. <br>Example:<br>"signal::sig1"<br>You can use the RFmxLTE_BuildSignalString) function to build the selector string.|
|configurableNumberOfOffsetsEnabled|int32|Specifies whether the number of offsets is computed by measurement or configured by you. When the carrier bandwidth is 200 kHz or the RFMXLTE_ATTR_LINK_DIRECTION) is RFMXLTE\_VAL\_LINK\_DIRECTION\_DOWNLINK, the default value is **false**. <br>Incase of downlink, this attribute is applicable only for number of EUTRA offsets. For the number of UTRA offsets, only 3GPP specification defined values are supported.|

|RFMXLTE\_VAL\_ACP\_CONFIGURABLE\_NUMBER\_OF\_OFFSETS\_ENABLED\_FALSE (0) |Measurement will set the number of offsets.|
| :- | :- |
|RFMXLTE\_VAL\_ACP\_CONFIGURABLE\_NUMBER\_OF\_OFFSETS\_ENABLED\_TRUE (1) |Measurement will use the user configured value for number of offsets.|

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

# **RFmxLTE\_ACPCfgUTRAAndEUTRAOffsets**
int32 \_\_stdcall RFmxLTE\_ACPCfgUTRAAndEUTRAOffsets (niRFmxInstrHandle instrumentHandle, char selectorString[], int32 numberOfUTRAOffsets, int32 numberOfEUTRAOffsets);
## **Purpose**
Configures the number of universal terrestrial radio access (UTRA) and evolved universal terrestrial radio access (E-UTRA) adjacent channels of the subblock. This function is valid only for uplink single carrier, and contiguous carrier aggregation. In case of uplink non-contiguous multi-carrier and downlink, the number of UTRA/EUTRA offsets are determined from the 3GPP specification.
Use "subblock<*n*>" as the selector string to configure this function. 
## **Parameters**

|*Input*|||
| :- | :- | :- |
|Name|Type|Description|
|instrumentHandle|niRFmxInstrHandle|Specifies the instrument session. The RFmx obtains this parameter from the RFmxLTE_Initialize) function.|
|selectorString|char[]|Specifies a selector string) comprising of the signal name and the subblock number. If you do not specify the signal name, the default signal instance is used. <br>Example:<br>"subblock0"<br>"signal::sig1/subblock0"<br>You can use the RFmxLTE_BuildSubblockString) function to build the selector string.|
|numberOfUTRAOffsets|int32|Specifies the number of UTRA adjacent channel offsets to be configured at offset positions as defined in the 3GPP specification. |
|numberOfEUTRAOffsets|int32|Specifies the number of E-UTRA adjacent channel offsets to be configured at offset positions as defined in the 3GPP specification. |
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

# **RFmxLTE\_ACPCfgNumberOfUTRAOffsets**
int32 \_\_stdcall RFmxLTE\_ACPCfgNumberOfUTRAOffsets (niRFmxInstrHandle instrumentHandle, char selectorString[], int32 numberOfUTRAOffsets);
## **Purpose**
Configures the number of universal terrestrial radio access (UTRA) adjacent channels of the subblock, when you set the ACP Configurable Number of Offset Enabled attribute to **true**.
Use "subblock<*n*>" as the selector string to configure this function. 
## **Parameters**

|*Input*|||
| :- | :- | :- |
|Name|Type|Description|
|instrumentHandle|niRFmxInstrHandle|Specifies the instrument session. The RFmx obtains this parameter from the RFmxLTE_Initialize) function.|
|selectorString|char[]|Specifies a selector string) comprising of the signal name and the subblock number. If you do not specify the signal name, the default signal instance is used. <br>Example:<br>"subblock0"<br>"signal::sig1/subblock0"<br>You can use the RFmxLTE_BuildSubblockString) function to build the selector string.|
|numberOfUTRAOffsets|int32|Specifies the number of UTRA adjacent channel offsets to be configured at offset positions, when you set the ACP Configurable Number of Offset Enabled attribute to **true**. <br>In case of downlink, only 3GPP specification defined values are supported. In case of non-contiguous carrier aggregation, the configured value will be used only for the outer offsets and the offset channels in the gap region are defined as per the 3GPP specification. Offset power reference for the outer UTRA offsets are set according to the value of RFMXLTE_ATTR_ACP_EUTRA_OFFSET_DEFINITION) attribute.|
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

# **RFmxLTE\_ACPCfgNumberOfEUTRAOffsets**
int32 \_\_stdcall RFmxLTE\_ACPCfgNumberOfEUTRAOffsets (niRFmxInstrHandle instrumentHandle, char selectorString[], int32 numberOfEUTRAOffsets);
## **Purpose**
Configures the number of evolved universal terrestrial radio access adjacent channels of the subblock, when you set the ACP Configurable Number of Offset Enabled attribute to **true**.
Use "subblock<*n*>" as the selector string to configure this function. 
## **Parameters**

|*Input*|||
| :- | :- | :- |
|Name|Type|Description|
|instrumentHandle|niRFmxInstrHandle|Specifies the instrument session. The RFmx obtains this parameter from the RFmxLTE_Initialize) function.|
|selectorString|char[]|Specifies a selector string) comprising of the signal name and the subblock number. If you do not specify the signal name, the default signal instance is used. <br>Example:<br>"subblock0"<br>"signal::sig1/subblock0"<br>You can use the RFmxLTE_BuildSubblockString) function to build the selector string.|
|numberOfEUTRAOffsets|int32|Specifies the number of E-UTRA adjacent channel offsets to be configured at offset positions, when you set the ACP Configurable Number of Offset Enabled attribute to **true**. <br>In case of non-contiguous carrier aggregation, the configured value will be used only for the outer offsets and the offset channels in the gap region are defined as per the 3GPP specification. Offset integration bandwidth and offset power reference for the outer E-UTRA offsets are set according to the value of RFMXLTE_ATTR_ACP_EUTRA_OFFSET_DEFINITION) attribute.|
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

# **RFmxLTE\_ACPCfgNumberOfGSMOffsets**
int32 \_\_stdcall RFmxLTE\_ACPCfgNumberOfGSMOffsets (niRFmxInstrHandle instrumentHandle, char selectorString[], int32 numberOfGSMOffsets);
## **Purpose**
Configures the number of GSM adjacent channels of the subblock, when you set the ACP Configurable Number of Offset Enabled attribute to **true**.
Use "subblock<*n*>" as the selector string to configure this function. 
## **Parameters**

|*Input*|||
| :- | :- | :- |
|Name|Type|Description|
|instrumentHandle|niRFmxInstrHandle|Specifies the instrument session. The RFmx obtains this parameter from the RFmxLTE_Initialize) function.|
|selectorString|char[]|Specifies a selector string) comprising of the signal name and the subblock number. If you do not specify the signal name, the default signal instance is used. <br>Example:<br>"subblock0"<br>"signal::sig1/subblock0"<br>You can use the RFmxLTE_BuildSubblockString) function to build the selector string.|
|numberOfGSMOffsets|int32|Specifies the number of GSM adjacent channel offsets to be configured when the channel bandwidth is 200 kHz (NB-IOT), when you set the ACP Configurable Number of Offset Enabled attribute to **true**.<br>The frequency offset from the center of NB-IOT carrier to the center of the first offset is 300 kHz as defined in the 3GPP specification. The center of every other offset is placed at 200 kHz from the previous offset's center.|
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

# **RFmxLTE\_ACPCfgRBWFilter**
int32 \_\_stdcall RFmxLTE\_ACPCfgRBWFilter (niRFmxInstrHandle instrumentHandle, char selectorString[], int32 RBWAuto, float64 RBW, int32 RBWFilterType);
## **Purpose**
Configures the RBW filter.
## **Parameters**

|*Input*|||
| :- | :- | :- |
|Name|Type|Description|
|instrumentHandle|niRFmxInstrHandle|Specifies the instrument session. The RFmx obtains this parameter from the RFmxLTE_Initialize) function.|
|selectorString|char[]|Specifies a selector string) comprising of the signal name. If you do not specify the signal name, the default signal instance is used. <br>Example:<br>"signal::sig1"<br>You can use the RFmxLTE_BuildSignalString) function to build the selector string.|
|RBWAuto|int32|Specifies whether the measurement computes the RBW. |

|RFMXLTE\_VAL\_ACP\_RBW\_FILTER\_AUTO\_BANDWIDTH\_FALSE (0) |The measurement uses the RBW that you specify in the **RBW** parameter. |
| :- | :- |
|RFMXLTE\_VAL\_ACP\_RBW\_FILTER\_AUTO\_BANDWIDTH\_TRUE (1) |The measurement computes the RBW.|

||||
| :- | :- | :- |
|RBW|float64|Specifies the bandwidth of the RBW filter used to sweep the acquired signal, when you set the **RBWAuto** parameter to RFMXLTE\_VAL\_ACP\_RBW\_FILTER\_AUTO\_BANDWIDTH\_FALSE. This value is expressed in Hz. |
|RBWFilterType|int32|Specifies the shape of the digital RBW filter. |

|RFMXLTE\_VAL\_ACP\_RBW\_FILTER\_TYPE\_FFT\_BASED (0) |No RBW filtering is performed. |
| :- | :- |
|RFMXLTE\_VAL\_ACP\_RBW\_FILTER\_TYPE\_GAUSSIAN (1) |An RBW filter with a Gaussian response is applied.|
|RFMXLTE\_VAL\_ACP\_RBW\_FILTER\_TYPE\_FLAT (2) |An RBW filter with a flat response is applied.|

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

# **RFmxLTE\_ACPCfgPowerUnits**
int32 \_\_stdcall RFmxLTE\_ACPCfgPowerUnits (niRFmxInstrHandle instrumentHandle, char selectorString[], int32 powerUnits);
## **Purpose**
Configures the units for absolute power.
## **Parameters**

|*Input*|||
| :- | :- | :- |
|Name|Type|Description|
|instrumentHandle|niRFmxInstrHandle|Specifies the instrument session. The RFmx obtains this parameter from the RFmxLTE_Initialize) function.|
|selectorString|char[]|Specifies a selector string) comprising of the signal name. If you do not specify the signal name, the default signal instance is used. <br>Example:<br>"signal::sig1"<br>You can use the RFmxLTE_BuildSignalString) function to build the selector string.|
|averagingEnabled|int32|Specifies the units for absolute power. |

|RFMXLTE\_VAL\_ACP\_POWER\_UNITS\_DBM (0) |The absolute powers are reported in dBm.|
| :- | :- |
|RFMXLTE\_VAL\_ACP\_POWER\_UNITS\_DBM\_BY\_HZ (1) |The absolute powers are reported in dBm/Hz.|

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

# **RFmxLTE\_ACPValidateNoiseCalibrationData**
int32 \_\_stdcall RFmxLTE\_ACPValidateNoiseCalibrationData (niRFmxInstrHandle instrumentHandle, char selectorString[], int32\* noiseCalibrationDataValid);
## **Purpose**
Indicates whether calibration data is valid for the configuration specified by the signal name in the **selectorString** parameter.
## **Parameters**

|*Input*|||
| :- | :- | :- |
|Name|Type|Description|
|instrumentHandle|niRFmxInstrHandle|Specifies the instrument session. The RFmx obtains this parameter from the RFmxLTE_Initialize) function.|
|selectorString|char[]|Specifies a selector string) comprising of the signal name. If you do not specify the signal name, the default signal instance is used. <br>Example:<br>""<br>"signal::sig1"<br>You can use the RFmxLTE_BuildSignalString) function to build the selector string.|
|*Output*|||
|Name|Type|Description|
|noiseCalibrationDataValid|int32\*|Returns whether the calibration data is valid.|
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

# **RFmxLTE\_BuildSubblockString**
int32 \_\_stdcall RFmxLTE\_BuildSubblockString (char selectorString[], int32 subblockNumber, int32 selectorStringOutLength, char selectorStringOut[]);
## **Purpose**
Creates the subblock string to use as the selector string with the subblock configuration or fetch attributes and functions.
## **Parameters**

|*Input*|||
| :- | :- | :- |
|Name|Type|Description|
|selectorString|char[]|Specifies a selector string) comprising of the signal name and the result name. If you do not specify the signal name, the default signal instance is used. If you do not specify the result name, the default result instance is used. <br>Example:<br>"signal::sig1"<br>"result::r1"<br>"signal::sig1/result::r1"<br>You can use the RFmxLTE_BuildSignalString) function to build the selector string.|
|subblockNumber|int32|Specifies the number of subblocks that are configured in the intra-band noncontiguous carrier aggregation. Set this parameter to 1, which is the default, for single carrier and intra-band contiguous carrier aggregation. |
|selectorStringOutLength|int32|Specifies the length of the string that is returned by the **selectorStringOut** parameter. To get the minimum buffer size required to build the selector string, set the **selectorStringOutLength** parameter to 0. |
|*Output*|||
|Name|Type|Description|
|selectorStringOut|char[]|Returns the selector string created by this function. |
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

# CHP Configuration

# **RFmxLTE\_CHPCfgAveraging**
int32 \_\_stdcall RFmxLTE\_CHPCfgAveraging (niRFmxInstrHandle instrumentHandle, char selectorString[], int32 averagingEnabled, int32 averagingCount, int32 averagingType);
## **Purpose**
Configures averaging for the CHP measurement.
## **Parameters**

|*Input*|||
| :- | :- | :- |
|Name|Type|Description|
|instrumentHandle|niRFmxInstrHandle|Specifies the instrument session. The RFmx obtains this parameter from the RFmxLTE_Initialize) function.|
|selectorString|char[]|Specifies a selector string) comprising of the signal name. If you do not specify the signal name, the default signal instance is used. <br>Example:<br>"signal::sig1"<br>You can use the RFmxLTE_BuildSignalString) function to build the selector string.|
|averagingEnabled|int32|Specifies whether to enable averaging for the measurement. |

|RFMXLTE\_VAL\_CHP\_AVERAGING\_ENABLED\_FALSE (0) |The measurement is performed on a single acquisition.|
| :- | :- |
|RFMXLTE\_VAL\_CHP\_AVERAGING\_ENABLED\_TRUE (1) |The measurement is averaged over multiple acquisitions. The number of acquisitions is obtained by the **averagingCount** parameter.|

||||
| :- | :- | :- |
|averagingCount|int32|Specifies the number of acquisitions used for averaging when you set the **averagingEnabled** parameter to RFMXLTE\_VAL\_CHP\_AVERAGING\_ENABLED\_TRUE. |
|averagingType|int32|Specifies the averaging type for averaging multiple spectrum acquisitions. The averaged spectrum is used for the measurement. |

|RFMXLTE\_VAL\_CHP\_AVERAGING\_TYPE\_RMS (0) |The power spectrum is linearly averaged. RMS averaging reduces signal fluctuations but not the noise floor. |
| :- | :- |
|RFMXLTE\_VAL\_CHP\_AVERAGING\_TYPE\_LOG (1) |The power spectrum is averaged in a logarithmic scale.|
|RFMXLTE\_VAL\_CHP\_AVERAGING\_TYPE\_SCALAR (2) |The square root of the power spectrum is averaged.|
|RFMXLTE\_VAL\_CHP\_AVERAGING\_TYPE\_MAXIMUM (3) |The peak power in the spectrum at each frequency bin is retained from one acquisition to the next.|
|RFMXLTE\_VAL\_CHP\_AVERAGING\_TYPE\_MINIMUM (4) |The lowest power in the spectrum at each frequency bin is retained from one acquisition to the next.|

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

# **RFmxLTE\_CHPCfgSweepTime**
int32 \_\_stdcall RFmxLTE\_CHPCfgSweepTime (niRFmxInstrHandle instrumentHandle, char selectorString[], int32 sweepTimeAuto, float64 sweepTimeInterval);
## **Purpose**
Configures the sweep time. 
## **Parameters**

|*Input*|||
| :- | :- | :- |
|Name|Type|Description|
|instrumentHandle|niRFmxInstrHandle|Specifies the instrument session. The RFmx obtains this parameter from the RFmxLTE_Initialize) function.|
|selectorString|char[]|Specifies a selector string) comprising of the signal name. If you do not specify the signal name, the default signal instance is used. <br>Example:<br>"signal::sig1"<br>You can use the RFmxLTE_BuildSignalString) function to build the selector string.|
|sweepTimeAuto|int32|Specifies whether the measurement computes the sweep time. |

|RFMXLTE\_VAL\_CHP\_SWEEP\_TIME\_AUTO\_FALSE (0) |The measurement uses the sweep time that you specify in the **sweepTimeInterval** parameter.|
| :- | :- |
|RFMXLTE\_VAL\_CHP\_SWEEP\_TIME\_AUTO\_TRUE (1) |The measurement uses a sweep time of 1 ms.|

||||
| :- | :- | :- |
|sweepTimeInterval|float64|Specifies the sweep time when you set the **sweepTimeAuto** parameter to RFMXLTE\_VAL\_CHP\_SWEEP\_TIME\_AUTO\_FALSE. This value is expressed in seconds. |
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

# **RFmxLTE\_CHPCfgIntegrationBandwidthType**
int32 \_\_stdcall RFmxLTE\_CHPCfgIntegrationBandwidthType (niRFmxInstrHandle instrumentHandle, char selectorString[], int32 integrationBandwidthType);
## **Purpose**
Configures the type of integration bandwidth (IBW), which selects one of the frequency ranges over which the CHP is measured. 
Refer to the LTE Channel Power (CHP)) topic for more information.
## **Parameters**

|*Input*|||
| :- | :- | :- |
|Name|Type|Description|
|instrumentHandle|niRFmxInstrHandle|Specifies the instrument session. The RFmx obtains this parameter from the RFmxLTE_Initialize) function.|
|selectorString|char[]|Specifies a selector string) comprising of the signal name. If you do not specify the signal name, the default signal instance is used. <br>Example:<br>"signal::sig1"<br>You can use the RFmxLTE_BuildSignalString) function to build the selector string.|
|integrationBandwidthType|int32|Specifies the integration bandwidth (IBW) type used to measure the power of the acquired signal. Integration bandwidth is the frequency interval over which the power in each frequency bin is added to measure the total power in that interval. |

|RFMXLTE\_VAL\_CHP\_INTEGRATION\_BANDWIDTH\_TYPE\_SIGNAL\_BANDWIDTH (0) |The IBW excludes the guard bands at the edges of the carrier or subblock from the power calculation. |
| :- | :- |
|RFMXLTE\_VAL\_CHP\_INTEGRATION\_BANDWIDTH\_TYPE\_CHANNEL\_BANDWIDTH (1) |The IBW includes the guard bands at the edges of the carrier or subblock from the power calculation. |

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

# **RFmxLTE\_CHPCfgRBWFilter**
int32 \_\_stdcall RFmxLTE\_CHPCfgRBWFilter (niRFmxInstrHandle instrumentHandle, char selectorString[], int32 RBWAuto, float64 RBW, int32 RBWFilterType);
## **Purpose**
Configures the RBW filter.
## **Parameters**

|*Input*|||
| :- | :- | :- |
|Name|Type|Description|
|instrumentHandle|niRFmxInstrHandle|Specifies the instrument session. The RFmx obtains this parameter from the RFmxLTE_Initialize) function.|
|selectorString|char[]|Specifies a selector string) comprising of the signal name. If you do not specify the signal name, the default signal instance is used. <br>Example:<br>"signal::sig1"<br>You can use the RFmxLTE_BuildSignalString) function to build the selector string.|
|RBWAuto|int32|Specifies whether the measurement computes the RBW. |

|RFMXLTE\_VAL\_CHP\_RBW\_FILTER\_AUTO\_BANDWIDTH\_FALSE (0) |The measurement uses the RBW that you specify in the **RBW** parameter.|
| :- | :- |
|RFMXLTE\_VAL\_CHP\_RBW\_FILTER\_AUTO\_BANDWIDTH\_TRUE (1) |The measurement computes the RBW.|

||||
| :- | :- | :- |
|RBW|float64|Specifies the bandwidth of the resolution bandwidth (RBW) filter, used to sweep the acquired signal, when you set the **RBWAuto** parameter to RFMXLTE\_VAL\_CHP\_RBW\_FILTER\_AUTO\_BANDWIDTH\_FALSE. This value is expressed in Hz. |
|RBWFilterType|int32|Specifies the shape of the digital RBW filter. |

|RFMXLTE\_VAL\_CHP\_RBW\_FILTER\_TYPE\_FFT\_BASED (0) |No RBW filtering is performed. |
| :- | :- |
|RFMXLTE\_VAL\_CHP\_RBW\_FILTER\_TYPE\_GAUSSIAN (1) |An RBW filter with a Gaussian response is applied.|
|RFMXLTE\_VAL\_CHP\_RBW\_FILTER\_TYPE\_FLAT (2) |An RBW filter with a flat response is applied.|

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

# **RFmxLTE\_CHPValidateNoiseCalibrationData**
int32 \_\_stdcall RFmxLTE\_CHPValidateNoiseCalibrationData (niRFmxInstrHandle instrumentHandle, char selectorString[], int32\* noiseCalibrationDataValid);
## **Purpose**
Indicates whether calibration data is valid for the configuration specified by the signal name in the **selectorString** parameter.
## **Parameters**

|*Input*|||
| :- | :- | :- |
|Name|Type|Description|
|instrumentHandle|niRFmxInstrHandle|Specifies the instrument session. The RFmx obtains this parameter from the RFmxLTE_Initialize) function.|
|selectorString|char[]|Specifies a selector string) comprising of the signal name. If you do not specify the signal name, the default signal instance is used. <br>Example:<br>""<br>"signal::sig1"<br>You can use the RFmxLTE_BuildSignalString) function to build the selector string.|
|*Output*|||
|Name|Type|Description|
|noiseCalibrationDataValid|int32\*|Returns whether the calibration data is valid.|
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

# OBW Configuration

# **RFmxLTE\_OBWCfgAveraging**
int32 \_\_stdcall RFmxLTE\_OBWCfgAveraging (niRFmxInstrHandle instrumentHandle, char selectorString[], int32 averagingEnabled, int32 averagingCount, int32 averagingType);
## **Purpose**
Configures averaging for the OBW measurement. 
## **Parameters**

|*Input*|||
| :- | :- | :- |
|Name|Type|Description|
|instrumentHandle|niRFmxInstrHandle|Specifies the instrument session. The RFmx obtains this parameter from the RFmxLTE_Initialize) function.|
|selectorString|char[]|Specifies a selector string) comprising of the signal name. If you do not specify the signal name, the default signal instance is used. <br>Example:<br>"signal::sig1"<br>You can use the RFmxLTE_BuildSignalString) function to build the selector string.|
|averagingEnabled|int32|Specifies whether to enable averaging for the measurement. |

|RFMXLTE\_VAL\_OBW\_AVERAGING\_ENABLED\_FALSE (0) |The measurement is performed on a single acquisition.|
| :- | :- |
|RFMXLTE\_VAL\_OBW\_AVERAGING\_ENABLED\_TRUE (1) |The measurement is averaged over multiple acquisitions. The number of acquisitions is obtained by the **averagingCount** parameter.|

||||
| :- | :- | :- |
|averagingCount|int32|Specifies the number of acquisitions used for averaging when you set the **averagingEnabled** parameter to RFMXLTE\_VAL\_OBW\_AVERAGING\_ENABLED\_TRUE. |
|averagingType|int32|Specifies the averaging type for averaging multiple spectrum acquisitions. The averaged spectrum is used for the measurement. |

|RFMXLTE\_VAL\_OBW\_AVERAGING\_TYPE\_RMS (0) |The power spectrum is linearly averaged. RMS averaging reduces signal fluctuations but not the noise floor. |
| :- | :- |
|RFMXLTE\_VAL\_OBW\_AVERAGING\_TYPE\_LOG (1) |The power spectrum is averaged in a logarithmic scale.|
|RFMXLTE\_VAL\_OBW\_AVERAGING\_TYPE\_SCALAR (2) |The square root of the power spectrum is averaged.|
|RFMXLTE\_VAL\_OBW\_AVERAGING\_TYPE\_MAXIMUM (3) |The peak power in the spectrum at each frequency bin is retained from one acquisition to the next.|
|RFMXLTE\_VAL\_OBW\_AVERAGING\_TYPE\_MINIMUM (4) |The lowest power in the spectrum at each frequency bin is retained from one acquisition to the next.|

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

# **RFmxLTE\_OBWCfgSweepTime**
int32 \_\_stdcall RFmxLTE\_OBWCfgSweepTime (niRFmxInstrHandle instrumentHandle, char selectorString[], int32 sweepTimeAuto, float64 sweepTimeInterval);
## **Purpose**
Configures the sweep time. 
## **Parameters**

|*Input*|||
| :- | :- | :- |
|Name|Type|Description|
|instrumentHandle|niRFmxInstrHandle|Specifies the instrument session. The RFmx obtains this parameter from the RFmxLTE_Initialize) function.|
|selectorString|char[]|Specifies a selector string) comprising of the signal name. If you do not specify the signal name, the default signal instance is used. <br>Example:<br>"signal::sig1"<br>You can use the RFmxLTE_BuildSignalString) function to build the selector string.|
|sweepTimeAuto|int32|Specifies whether the measurement computes the sweep time. |

|RFMXLTE\_VAL\_OBW\_SWEEP\_TIME\_AUTO\_FALSE (0) |The measurement uses the sweep time that you specify in the **sweepTimeInterval** parameter.|
| :- | :- |
|RFMXLTE\_VAL\_OBW\_SWEEP\_TIME\_AUTO\_TRUE (1) |The measurement uses a sweep time of 1 ms.|

||||
| :- | :- | :- |
|sweepTimeInterval|float64|Specifies the sweep time when you set the **sweepTimeAuto** parameter to RFMXLTE\_VAL\_OBW\_SWEEP\_TIME\_AUTO\_FALSE. This value is expressed in seconds. |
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

# **RFmxLTE\_OBWCfgRBWFilter**
int32 \_\_stdcall RFmxLTE\_OBWCfgRBWFilter (niRFmxInstrHandle instrumentHandle, char selectorString[], int32 RBWAuto, float64 RBW, int32 RBWFilterType);
## **Purpose**
Configures the RBW filter.
## **Parameters**

|*Input*|||
| :- | :- | :- |
|Name|Type|Description|
|instrumentHandle|niRFmxInstrHandle|Specifies the instrument session. The RFmx obtains this parameter from the RFmxLTE_Initialize) function.|
|selectorString|char[]|Specifies a selector string) comprising of the signal name. If you do not specify the signal name, the default signal instance is used. <br>Example:<br>"signal::sig1"<br>You can use the RFmxLTE_BuildSignalString) function to build the selector string.|
|RBWAuto|int32|Specifies whether the measurement computes the RBW. |

|RFMXLTE\_VAL\_OBW\_RBW\_FILTER\_AUTO\_BANDWIDTH\_FALSE (0) |The measurement uses the RBW that you specify in the **RBW** parameter.|
| :- | :- |
|RFMXLTE\_VAL\_OBW\_RBW\_FILTER\_AUTO\_BANDWIDTH\_TRUE (1) |The measurement computes the RBW.|

||||
| :- | :- | :- |
|RBW|float64|Specifies the bandwidth of the resolution bandwidth (RBW) filter, used to sweep the acquired signal, when you set the **RBWAuto** parameter to RFMXLTE\_VAL\_OBW\_RBW\_FILTER\_AUTO\_BANDWIDTH\_FALSE. This value is expressed in Hz. |
|RBWFilterType|int32|Specifies the shape of the digital RBW filter. |

|RFMXLTE\_VAL\_OBW\_RBW\_FILTER\_TYPE\_FFT\_BASED (0) |No RBW filtering is performed. |
| :- | :- |
|RFMXLTE\_VAL\_OBW\_RBW\_FILTER\_TYPE\_GAUSSIAN (1) |An RBW filter with a Gaussian response is applied.|
|RFMXLTE\_VAL\_OBW\_RBW\_FILTER\_TYPE\_FLAT (2) |An RBW filter with a flat response is applied.|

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

# SEM Configuration

# **RFmxLTE\_SEMCfgAveraging**
int32 \_\_stdcall RFmxLTE\_SEMCfgAveraging (niRFmxInstrHandle instrumentHandle, char selectorString[], int32 averagingEnabled, int32 averagingCount, int32 averagingType);
## **Purpose**
Configures averaging for the SEM measurement.
## **Parameters**

|*Input*|||
| :- | :- | :- |
|Name|Type|Description|
|instrumentHandle|niRFmxInstrHandle|Specifies the instrument session. The RFmx obtains this parameter from the RFmxLTE_Initialize) function.|
|selectorString|char[]|Specifies a selector string) comprising of the signal name. If you do not specify the signal name, the default signal instance is used. <br>Example:<br>"signal::sig1"<br>You can use the RFmxLTE_BuildSignalString) function to build the selector string.|
|averagingEnabled|int32|Specifies whether to enable averaging for the measurement. |

|RFMXLTE\_VAL\_SEM\_AVERAGING\_ENABLED\_FALSE (0) |The measurement is performed on a single acquisition.|
| :- | :- |
|RFMXLTE\_VAL\_SEM\_AVERAGING\_ENABLED\_TRUE (1) |The measurement is averaged over multiple acquisitions. The number of acquisitions is obtained by the **averagingCount** parameter.|

||||
| :- | :- | :- |
|averagingCount|int32|Specifies the number of acquisitions used for averaging when you set the **averagingEnabled** parameter to RFMXLTE\_VAL\_SEM\_AVERAGING\_ENABLED\_TRUE. |
|averagingType|int32|Specifies the averaging type for averaging multiple spectrum acquisitions. The averaged spectrum is used for the measurement. |

|RFMXLTE\_VAL\_SEM\_AVERAGING\_TYPE\_RMS (0) |The power spectrum is linearly averaged. RMS averaging reduces signal fluctuations but not the noise floor. |
| :- | :- |
|RFMXLTE\_VAL\_SEM\_AVERAGING\_TYPE\_LOG (1) |The power spectrum is averaged in a logarithmic scale.|
|RFMXLTE\_VAL\_SEM\_AVERAGING\_TYPE\_SCALAR (2) |The square root of the power spectrum is averaged.|
|RFMXLTE\_VAL\_SEM\_AVERAGING\_TYPE\_MAXIMUM (3) |The peak power in the spectrum at each frequency bin is retained from one acquisition to the next.|
|RFMXLTE\_VAL\_SEM\_AVERAGING\_TYPE\_MINIMUM (4) |The lowest power in the spectrum at each frequency bin is retained from one acquisition to the next.|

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

# **RFmxLTE\_SEMCfgSweepTime**
int32 \_\_stdcall RFmxLTE\_SEMCfgSweepTime (niRFmxInstrHandle instrumentHandle, char selectorString[], int32 sweepTimeAuto, float64 sweepTimeInterval);
## **Purpose**
Configures the sweep time. 
## **Parameters**

|*Input*|||
| :- | :- | :- |
|Name|Type|Description|
|instrumentHandle|niRFmxInstrHandle|Specifies the instrument session. The RFmx obtains this parameter from the RFmxLTE_Initialize) function.|
|selectorString|char[]|Specifies a selector string) comprising of the signal name. If you do not specify the signal name, the default signal instance is used. <br>Example:<br>"signal::sig1"<br>You can use the RFmxLTE_BuildSignalString) function to build the selector string.|
|sweepTimeAuto|int32|Specifies whether the measurement computes the sweep time. |

|RFMXLTE\_VAL\_SEM\_SWEEP\_TIME\_AUTO\_FALSE (0) |The measurement uses the sweep time that you specify in the **sweepTimeInterval** parameter.|
| :- | :- |
|RFMXLTE\_VAL\_SEM\_SWEEP\_TIME\_AUTO\_TRUE (1) |The measurement uses a sweep time of 1 ms.|

||||
| :- | :- | :- |
|sweepTimeInterval|float64|Specifies the sweep time when you set the **sweepTimeAuto** parameter to RFMXLTE\_VAL\_SEM\_SWEEP\_TIME\_AUTO\_FALSE. This value is expressed in seconds. |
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

# **RFmxLTE\_SEMCfgUplinkMaskType**
int32 \_\_stdcall RFmxLTE\_SEMCfgUplinkMaskType (niRFmxInstrHandle instrumentHandle, char selectorString[], int32 uplinkMaskType);
## **Purpose**
Configures the standard defined mask type that has to be used in the measurement for uplink. 
## **Parameters**

|*Input*|||
| :- | :- | :- |
|Name|Type|Description|
|instrumentHandle|niRFmxInstrHandle|Specifies the instrument session. The RFmx obtains this parameter from the RFmxLTE_Initialize) function.|
|selectorString|char[]|Specifies a selector string) comprising of the signal name. If you do not specify the signal name, the default signal instance is used. <br>Example:<br>"signal::sig1"<br>You can use the RFmxLTE_BuildSignalString) function to build the selector string.|
|uplinkMaskType|int32|Specifies the standard-defined spectrum emission mask used in the measurement for uplink. The following mask types are supported: **general**, **NS\_03orNS\_11orNS\_20orNS\_21**, **NS\_04**, **NS\_06orNS\_07**, **CA\_NS\_04**, **custom**, **generalCAClassB**, **CA\_NC\_NS\_01**, **NS\_27**, and **NS\_35**. Each mask type refers to a different Network Signalled (NS) value. **CA\_NS\_04** and **CA\_NC\_NS\_01** refers to carrier aggregation case. You must set the mask type to **CUSTOM** to configure the custom offset masks. Refer to section 6.6.2.1 of the *3GPP 36.521* specification for more information about standard-defined mask types. |

|RFMXLTE\_VAL\_SEM\_UPLINK\_MASK\_TYPE\_GENERAL\_NS01 (0) |The measurement selects the offset frequencies and limits for the SEM as defined in Table 6.6.2.1.5-1, 6.6.2.1.5-2, 6.6.2.1A.5-1, and 6.6.2.1A.5-2 in section 6.6.2 of the *3GPP TS 36.521-1* specification.|
| :- | :- |
|RFMXLTE\_VAL\_SEM\_UPLINK\_MASK\_TYPE\_NS03\_OR\_NS11\_OR\_NS20\_OR\_NS21 (1) |The measurement selects the offset frequencies and limits for the SEM as defined in Table 6.6.2.2.5.1-1 and 6.6.2.2.5.1-2 in section 6.6.2 of the *3GPP TS 36.521-1* specification. |
|RFMXLTE\_VAL\_SEM\_UPLINK\_MASK\_TYPE\_NS04 (2) |The measurement selects the offset frequencies and limits for the SEM in Table 6.6.2.2.3.2-3 in section 6.6.2 of the *3GPP TS 36.521-1* specification.<br>When RFMXLTE\_ATTR\_COMPONENT\_CARRIER\_BANDWIDTH is 1.4 MHz or 3 MHz, the measurement selects the offset frequencies and limits for the SEM as defined in Table 6.6.2.2.5.2-1 in section 6.6.2 of the *3GPP TS 36.521-1* specification.|
|RFMXLTE\_VAL\_SEM\_UPLINK\_MASK\_TYPE\_NS06\_OR\_NS07 (3) |The measurement selects the offset frequencies and limits for the SEM as defined in Table 6.6.2.2.5.3-1 and 6.6.2.2.5.3-2 in section 6.6.2 of the *3GPP TS 36.521-1* specification. |
|RFMXLTE\_VAL\_SEM\_UPLINK\_MASK\_TYPE\_CANS04 (4) |The measurement selects the offset frequencies and limits for the SEM as defined in Table 6.6.2.2A.1.5.1-1 in section 6.6.2 of the *3GPP TS 36.521-1* specification. This mask applies only for aggregated carriers.|
|RFMXLTE\_VAL\_SEM\_UPLINK\_MASK\_TYPE\_CUSTOM (5) |You need to configure the RFMXLTE_ATTR_SEM_NUMBER_OF_OFFSETS), RFMXLTE_ATTR_SEM_OFFSET_START_FREQUENCY), RFMXLTE_ATTR_SEM_OFFSET_STOP_FREQUENCY), RFMXLTE_ATTR_SEM_OFFSET_ABSOLUTE_LIMIT_START), RFMXLTE_ATTR_SEM_OFFSET_ABSOLUTE_LIMIT_STOP), RFMXLTE_ATTR_SEM_OFFSET_SIDEBAND), RFMXLTE_ATTR_SEM_OFFSET_RBW_FILTER_BANDWIDTH), RFMXLTE_ATTR_SEM_OFFSET_RBW_FILTER_TYPE), and RFMXLTE_ATTR_SEM_OFFSET_BANDWIDTH_INTEGRAL) attributes for each offset.|
|RFMXLTE\_VAL\_SEM\_UPLINK\_MASK\_TYPE\_GENERAL\_CACLASSB (6) |The measurement selects offset frequencies and limits for the SEM as defined in Table 6.6.2.1A.1.5-3 and 6.6.2.1A.1.5-4 in section 6.6.2 of *3GPP TS 36.521-1* specification.|
|RFMXLTE\_VAL\_SEM\_UPLINK\_MASK\_TYPE\_CANCNS01 (7) |The measurement selects offset frequencies and limits for the SEM as defined in Table 6.6.2.2A.3.5-1 and 6.6.2.2A.3.5-2 in section 6.6.2 of *3GPP TS 36.521-1* specification. |
|RFMXLTE\_VAL\_SEM\_UPLINK\_MASK\_TYPE\_NS27 (8) |The measurement selects offset frequencies and limits for the SEM as defined in Table 6.6.2.2.5.4-1 in section 6.6.2.2.5.4 of *3GPP TS 36.521-1* specification. |
|RFMXLTE\_VAL\_SEM\_UPLINK\_MASK\_TYPE\_NS35 (9) |The measurement selects offset frequencies and limits for the SEM as defined in Table 6.6.2.2.5.5-1 in section 6.6.2.2.5.5 of *3GPP TS 36.521-1* specification. |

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

# **RFmxLTE\_SEMCfgDownlinkMask**
int32 \_\_stdcall RFmxLTE\_SEMCfgDownlinkMask (niRFmxInstrHandle instrumentHandle, char selectorString[], int32 downlinkMaskType, float64 deltaFMaximum, float64 aggregatedMaximumPower);
## **Purpose**
Configures the **downlinkMaskType**, **deltaF\_max**, and **aggregatedMaximumOutputPower** parameters for the SEM measurement in LTE downlink.
## **Parameters**

|*Input*|||
| :- | :- | :- |
|Name|Type|Description|
|instrumentHandle|niRFmxInstrHandle|Specifies the instrument session. The RFmx obtains this parameter from the RFmxLTE_Initialize) function.|
|selectorString|char[]|Specifies a selector string) comprising of the signal name. If you do not specify the signal name, the default signal instance is used. <br>Example:<br>"signal::sig1"<br>You can use the RFmxLTE_BuildSignalString) function to build the selector string.|
|downlinkMaskType|int32|Specifies the standard-defined spectrum emission mask used in the measurement for the downlink. You must set the mask type to **CUSTOM** to configure the custom offsets and the masks. Refer to section 6.6.3 of the *3GPP 36.141* specification for more information about standard-defined mask types. |

|RFMXLTE\_VAL\_SEM\_DOWNLINK\_MASK\_TYPE\_ENODEB\_CATEGORY\_BASED (0) |Specifies limits are applied based on eNodeB Category attribute.|
| :- | :- |
|RFMXLTE\_VAL\_SEM\_DOWNLINK\_MASK\_TYPE\_BAND46 (1) |Specifies that limits are applied based on Band 46 test requirements.|
|RFMXLTE\_VAL\_SEM\_DOWNLINK\_MASK\_TYPE\_CUSTOM (5) |You need to configure the RFMXLTE_ATTR_SEM_NUMBER_OF_OFFSETS), RFMXLTE_ATTR_SEM_OFFSET_START_FREQUENCY), RFMXLTE_ATTR_SEM_OFFSET_STOP_FREQUENCY), RFMXLTE_ATTR_SEM_OFFSET_ABSOLUTE_LIMIT_START), RFMXLTE_ATTR_SEM_OFFSET_ABSOLUTE_LIMIT_STOP), SEM Offset Rel Limit Start, RFMXLTE_ATTR_SEM_OFFSET_RELATIVE_LIMIT_STOP), RFMXLTE_ATTR_SEM_OFFSET_SIDEBAND), RFMXLTE_ATTR_SEM_OFFSET_RBW_FILTER_BANDWIDTH), RFMXLTE_ATTR_SEM_OFFSET_RBW_FILTER_TYPE), and RFMXLTE_ATTR_SEM_OFFSET_BANDWIDTH_INTEGRAL) attributes for each offset.|

||||
| :- | :- | :- |
|deltaFMaximum|float64|Specifies the stop frequency for the last offset segment to be used in the measurement. This value is expressed in Hz. |
|aggregatedMaximumPower|float64|Specifies the aggregated maximum output power of all the transmit antenna connectors. This value is expressed in dBm. |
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

# **RFmxLTE\_SEMCfgComponentCarrierMaximumOutputPower**
int32 \_\_stdcall RFmxLTE\_SEMCfgComponentCarrierMaximumOutputPower (niRFmxInstrHandle instrumentHandle, char selectorString[], float64 componentCarrierMaximumOutputPower);
## **Purpose**
Configures the maximum output power of the component carrier.
Use "carrier<*k*>" or "subblock<*n*>/carrier<*k*>" as the selector string to configure this function.
## **Parameters**

|*Input*|||
| :- | :- | :- |
|Name|Type|Description|
|instrumentHandle|niRFmxInstrHandle|Specifies the instrument session. The RFmx obtains this parameter from the RFmxLTE_Initialize) function.|
|selectorString|char[]|Specifies a selector string) comprising of the signal name, subblock number and carrier number. If you do not specify the signal name, the default signal instance is used.<br>Example:<br>"subblock0/carrier0"<br>"signal::sig1/subblock0/carrier0"<br>You can use the RFmxLTE_BuildCarrierString) function to build the selector string.|
|componentCarrierMaximumOutputPower|float64|Specifies the maximum output power per carrier, which is used only to choose the limit table for Medium Range Base Station. This value is expressed in dBm. Refer to the section 6.6.3 of the *3GPP 36.141* specification for more details. |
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

# **RFmxLTE\_SEMCfgNumberOfOffsets**
int32 \_\_stdcall RFmxLTE\_SEMCfgNumberOfOffsets (niRFmxInstrHandle instrumentHandle, char selectorString[], int32 numberOfOffsets);
## **Purpose**
Configures the number of offset segments for the SEM measurement.
## **Parameters**

|*Input*|||
| :- | :- | :- |
|Name|Type|Description|
|instrumentHandle|niRFmxInstrHandle|Specifies the instrument session. The RFmx obtains this parameter from the RFmxLTE_Initialize) function.|
|selectorString|char[]|Specifies a selector string) comprising of the signal name, result name, and subblock number. If you do not specify the signal name, the default signal instance is used. If you do not specify the result name, the default result instance is used. <br>Example:<br>"subblock0"<br>"signal::sig1/subblock0"<br>"result::r1/subblock0"<br>"signal::sig1/result::r1/subblock0"<br>You can use the RFmxLTE_BuildSubblockString) function to build the selector string.|
|numberOfOffsets|int32|Specifies the number of SEM offset segments. |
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

# **RFmxLTE\_SEMCfgOffsetFrequency**
int32 \_\_stdcall RFmxLTE\_SEMCfgOffsetFrequency (niRFmxInstrHandle instrumentHandle, char selectorString[], float64 offsetStartFrequency, float64 offsetStopFrequency, int32 offsetSideband);
## **Purpose**
Configures the start and stop frequencies and the sideband of an offset segment.
Use "offset<*n*>" or "subblock<*n*>/offset<*n*>" as the selector string to configure from this function.
## **Parameters**

|*Input*|||
| :- | :- | :- |
|Name|Type|Description|
|instrumentHandle|niRFmxInstrHandle|Specifies the instrument session. The RFmx obtains this parameter from the RFmxLTE_Initialize) function.|
|selectorString|char[]|Specifies a selector string) comprising of the signal name, subblock number, and offset number. If you do not specify the signal name, the default signal instance is used. <br>Example:<br>"subblock0/offset0"<br>"signal::sig1/subblock0/offset0"<br>You can use the RFmxLTE_BuildOffsetString) function to build the selector string.|
|offsetStartFrequency|float64|Specifies the start frequency of an offset segment relative to the carrier channel bandwidth edge (single-carrier) or the subblock aggregated channel bandwidth edge (multi-carrier). This value is expressed in Hz. |
|offsetStopFrequency|float64|Specifies the stop frequency of an offset segment relative to the carrier channel bandwidth edge (single-carrier) or the subblock aggregated channel bandwidth edge (multi-carrier). This value is expressed in Hz.|
|offsetSideband|int32|Specifies whether the offset segment is present on one side, or on both sides of the carrier. |

|RFMXLTE\_VAL\_SEM\_OFFSET\_SIDEBAND\_NEGATIVE (0) |Configures a lower offset segment to the left of the leftmost carrier.|
| :- | :- |
|RFMXLTE\_VAL\_SEM\_OFFSET\_SIDEBAND\_POSITIVE (1) |Configures an upper offset segment to the right of the rightmost carrier.|
|RFMXLTE\_VAL\_SEM\_OFFSET\_SIDEBAND\_BOTH (2) |Configures both the negative and the positive offset segments.|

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

# **RFmxLTE\_SEMCfgOffsetBandwidthIntegral**
int32 \_\_stdcall RFmxLTE\_SEMCfgOffsetBandwidthIntegral (niRFmxInstrHandle instrumentHandle, char selectorString[], int32 offsetBandwidthIntegral);
## **Purpose**
Configures the bandwidth integral of the offset segments.
Use "offset<*n*>" or "subblock<*n*>/offset<*n*>" as the selector string to configure this function.
## **Parameters**

|*Input*|||
| :- | :- | :- |
|Name|Type|Description|
|instrumentHandle|niRFmxInstrHandle|Specifies the instrument session. The RFmx obtains this parameter from the RFmxLTE_Initialize) function.|
|selectorString|char[]|Specifies a selector string) comprising of the signal name, subblock number, and offset number. If you do not specify the signal name, the default signal instance is used. <br>Example:<br>"subblock0/offset0"<br>"signal::sig1/subblock0/offset0"<br>You can use the RFmxLTE_BuildOffsetString) function to build the selector string.|
|offsetBandwidthIntegral|int32|Specifies the resolution of the spectrum to compare with the spectral mask limits as an integer multiple of the RBW. <br>When you set this parameter to a value greater than 1, the measurement acquires the spectrum with a narrow resolution and then processes it digitally to get a wider resolution that is equal to the product of a bandwidth integral and a RBW. |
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

# **RFmxLTE\_SEMCfgOffsetRBWFilter**
int32 \_\_stdcall RFmxLTE\_SEMCfgOffsetRBWFilter (niRFmxInstrHandle instrumentHandle, char selectorString[], float64 offsetRBW, int32 offsetRBWFilterType);
## **Purpose**
Configures the offset RBW and the offset RBW filter type.
Use "offset<*n*>" or "subblock<*n*>/offset<*n*>" as the selector string to configure this function.
## **Parameters**

|*Input*|||
| :- | :- | :- |
|Name|Type|Description|
|instrumentHandle|niRFmxInstrHandle|Specifies the instrument session. The RFmx obtains this parameter from the RFmxLTE_Initialize) function.|
|selectorString|char[]|Specifies a selector string) comprising of the signal name, subblock number, and offset number. If you do not specify the signal name, the default signal instance is used. <br>Example:<br>"subblock0/offset0"<br>"signal::sig1/subblock0/offset0"<br>You can use the RFmxLTE_BuildOffsetString) function to build the selector string.|
|offsetRBW|float64|Specifies the bandwidth of an RBW filter used to sweep an acquired offset segment. This value is expressed in Hz.|
|offsetRBWFilterType|int32|Specifies the shape of the digital RBW filter. |

|RFMXLTE\_VAL\_SEM\_OFFSET\_RBW\_FILTER\_TYPE\_FFT\_BASED (0) |No RBW filtering is performed.|
| :- | :- |
|RFMXLTE\_VAL\_SEM\_OFFSET\_RBW\_FILTER\_TYPE\_GAUSSIAN (1) |The RBW filter has a Gaussian response.|
|RFMXLTE\_VAL\_SEM\_OFFSET\_RBW\_FILTER\_TYPE\_FLAT (2) |The RBW filter has a flat response.|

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

# **RFmxLTE\_SEMCfgOffsetLimitFailMask**
int32 \_\_stdcall RFmxLTE\_SEMCfgOffsetLimitFailMask (niRFmxInstrHandle instrumentHandle, char selectorString[], int32 limitFailMask);
## **Purpose**
Configures the limit fail mask of the offset segments that specify the criteria to determine the measurement fail status.
Use "offset<*n*>" or "subblock<*n*>/offset<*n*>" as the selector string to configure this function.
## **Parameters**

|*Input*|||
| :- | :- | :- |
|Name|Type|Description|
|instrumentHandle|niRFmxInstrHandle|Specifies the instrument session. The RFmx obtains this parameter from the RFmxLTE_Initialize) function.|
|selectorString|char[]|Specifies a selector string) comprising of the signal name, subblock number, and offset number. If you do not specify the signal name, the default signal instance is used. <br>Example:<br>"subblock0/offset0"<br>"signal::sig1/subblock0/offset0"<br>You can use the RFmxLTE_BuildOffsetString) function to build the selector string.|
|limitFailMask|int32|Specifies the criteria to determine the measurement fail status. |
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

# **RFmxLTE\_SEMCfgOffsetAbsoluteLimit**
int32 \_\_stdcall RFmxLTE\_SEMCfgOffsetAbsoluteLimit (niRFmxInstrHandle instrumentHandle, char selectorString[], float64 offsetAbsoluteLimitStart, float64 offsetAbsoluteLimitStop);
## **Purpose**
Configures the start and the stop limit of an offset segment.
Use "offset<*n*>" or "subblock<*n*>/offset<*n*>" as the selector string to configure this function.
## **Parameters**

|*Input*|||
| :- | :- | :- |
|Name|Type|Description|
|instrumentHandle|niRFmxInstrHandle|Specifies the instrument session. The RFmx obtains this parameter from the RFmxLTE_Initialize) function.|
|selectorString|char[]|Specifies a selector string) comprising of the signal name, subblock number, and offset number. If you do not specify the signal name, the default signal instance is used. <br>Example:<br>"subblock0/offset0"<br>"signal::sig1/subblock0/offset0"<br>You can use the RFmxLTE_BuildOffsetString) function to build the selector string.|
|offsetAbsoluteLimitStart|float64|Specifies the absolute power limit corresponding to the beginning of an offset segment. This value is expressed in dBm. |
|offsetAbsoluteLimitStop|float64|Specifies the absolute power limit corresponding to the end of an offset segment. This value is expressed in dBm. |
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

# **RFmxLTE\_SEMCfgOffsetRelativeLimit**
int32 \_\_stdcall RFmxLTE\_SEMCfgOffsetRelativeLimit (niRFmxInstrHandle instrumentHandle, char selectorString[], float64 relativeLimitStart, float64 relativeLimitStop);
## **Purpose**
Configures the start and stop relative limit of the offset segment.
Use "offset<*n*>" or "subblock<*n*>/offset<*n*>" as the selector string to read results from this function.
## **Parameters**

|*Input*|||
| :- | :- | :- |
|Name|Type|Description|
|instrumentHandle|niRFmxInstrHandle|Specifies the instrument session. The RFmx obtains this parameter from the RFmxLTE_Initialize) function.|
|selectorString|char[]|Specifies a selector string) comprising of the signal name, subblock number, and offset number. If you do not specify the signal name, the default signal instance is used. <br>Example:<br>"subblock0/offset0"<br>"signal::sig1/subblock0/offset0"<br>You can use the RFmxLTE_BuildOffsetString) function to build the selector string.|
|relativeLimitStart|float64|Specifies the relative power limit corresponding to the beginning of the offset segment. This value is expressed in dB. |
|relativeLimitStop|float64|Specifies the relative power limit corresponding to the end of the offset segment. This value is expressed in dB. |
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

# **RFmxLTE\_BuildSubblockString**
int32 \_\_stdcall RFmxLTE\_BuildSubblockString (char selectorString[], int32 subblockNumber, int32 selectorStringOutLength, char selectorStringOut[]);
## **Purpose**
Creates the subblock string to use as the selector string with the subblock configuration or fetch attributes and functions.
## **Parameters**

|*Input*|||
| :- | :- | :- |
|Name|Type|Description|
|selectorString|char[]|Specifies a selector string) comprising of the signal name and the result name. If you do not specify the signal name, the default signal instance is used. If you do not specify the result name, the default result instance is used. <br>Example:<br>"signal::sig1"<br>"result::r1"<br>"signal::sig1/result::r1"<br>You can use the RFmxLTE_BuildSignalString) function to build the selector string.|
|subblockNumber|int32|Specifies the number of subblocks that are configured in the intra-band noncontiguous carrier aggregation. Set this parameter to 1, which is the default, for single carrier and intra-band contiguous carrier aggregation. |
|selectorStringOutLength|int32|Specifies the length of the string that is returned by the **selectorStringOut** parameter. To get the minimum buffer size required to build the selector string, set the **selectorStringOutLength** parameter to 0. |
|*Output*|||
|Name|Type|Description|
|selectorStringOut|char[]|Returns the selector string created by this function. |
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

# **RFmxLTE\_BuildOffsetString**
int32 \_\_stdcall RFmxLTE\_BuildOffsetString (char selectorString[], int32 offsetNumber, int32 selectorStringOutLength, char selectorStringOut[]);
## **Purpose**
Creates the offset string to use as the selector string with SEM and ACP offset configuration or fetch attributes and functions.
## **Parameters**

|*Input*|||
| :- | :- | :- |
|Name|Type|Description|
|selectorString|char[]|Specifies a selector string) comprising of the signal name and the result name. If you do not specify the signal name, the default signal instance is used. If you do not specify the result name, the default result instance is used. <br>Example:<br>"signal::sig1"<br>"result::r1"<br>"signal::sig1/result::r1"<br>You can use the RFmxLTE_BuildSignalString) function to build the selector string.|
|offsetNumber|int32|Specifies the offset number for building the selector string. |
|selectorStringOutLength|int32|Specifies the length of the string that is returned by the **selectorStringOut** parameter. To get the minimum buffer size required to build the selector string, set the **selectorStringOutLength** parameter to 0. |
|*Output*|||
|Name|Type|Description|
|selectorStringOut|char[]|Returns the selector string created by this function. |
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

# SEM Array Configuration

# **RFmxLTE\_SEMCfgComponentCarrierMaximumOutputPowerArray**
int32 \_\_stdcall RFmxLTE\_SEMCfgComponentCarrierMaximumOutputPowerArray (niRFmxInstrHandle instrumentHandle, char selectorString[], float64 componentCarrierMaximumOutputPower[], int32 numberOfElements);
## **Purpose**
Configures the array of maximum output power of the component carrier.
Use "subblock<*n*>" as the selector string to configure this function.
## **Parameters**

|*Input*|||
| :- | :- | :- |
|Name|Type|Description|
|instrumentHandle|niRFmxInstrHandle|Specifies the instrument session. The RFmx obtains this parameter from the RFmxLTE_Initialize) function.|
|selectorString|char[]|Specifies a selector string) comprising of the signal name and the subblock number. If you do not specify the signal name, the default signal instance is used. <br>Example:<br>"subblock0"<br>"signal::sig1/subblock0"<br>You can use the RFmxLTE_BuildSubblockString) function to build the selector string.|
|componentCarrierMaximumOutputPower|float64[]|Specifies the array of maximum output power per carrier, which is used only to choose the limit table for Medium Range Base Station. This value is expressed in dBm. Refer to the section 6.6.3 of the *3GPP 36.141* specification for more details. |
|numberOfElements|int32|Specifies the number of elements in each array.|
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

# **RFmxLTE\_SEMCfgOffsetFrequencyArray**
int32 \_\_stdcall RFmxLTE\_SEMCfgOffsetFrequencyArray (niRFmxInstrHandle instrumentHandle, char selectorString[], float64 offsetStartFrequency[], float64 offsetStopFrequency[], int32 offsetSideband[], int32 numberOfElements);
## **Purpose**
Configures the arrays of the start and stop frequencies and the sideband of an offset segment.
Use "subblock<*n*>" as the selector string to configure this function.
## **Parameters**

|*Input*|||
| :- | :- | :- |
|Name|Type|Description|
|instrumentHandle|niRFmxInstrHandle|Specifies the instrument session. The RFmx obtains this parameter from the RFmxLTE_Initialize) function.|
|selectorString|char[]|Specifies a selector string) comprising of the signal name, result name, and subblock number. If you do not specify the signal name, the default signal instance is used. If you do not specify the result name, the default result instance is used. <br>Example:<br>"subblock0"<br>"signal::sig1/subblock0"<br>"result::r1/subblock0"<br>"signal::sig1/result::r1/subblock0"<br>You can use the RFmxLTE_BuildSubblockString) function to build the selector string.|
|offsetStartFrequency|float64[]|Specifies the array of the start frequency values of the offset segment relative to the carrier channel bandwidth edge (single-carrier) or the subblock aggregated channel bandwidth edge (multi-carrier). This value is expressed in Hz. |
|offsetStopFrequency|float64[]|Specifies the array of the stop frequency values of the offset segment relative to the carrier channel bandwidth edge (single-carrier) or the subblock aggregated channel bandwidth edge (multi-carrier). This value is expressed in Hz. |
|offsetSideband|int32[]|Specifies whether the offset segment is present on one side, or on both sides of the carrier for each offset. |

|RFMXLTE\_VAL\_SEM\_OFFSET\_SIDEBAND\_NEGATIVE (0) |Configures a lower offset segment to the left of the leftmost carrier.|
| :- | :- |
|RFMXLTE\_VAL\_SEM\_OFFSET\_SIDEBAND\_POSITIVE (1) |Configures an upper offset segment to the right of the rightmost carrier.|
|RFMXLTE\_VAL\_SEM\_OFFSET\_SIDEBAND\_BOTH (2) |Configures both the negative and the positive offset segments.|

||||
| :- | :- | :- |
|numberOfElements|int32|Specifies the number of elements in each array.|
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

# **RFmxLTE\_SEMCfgOffsetBandwidthIntegralArray**
int32 \_\_stdcall RFmxLTE\_SEMCfgOffsetBandwidthIntegralArray (niRFmxInstrHandle instrumentHandle, char selectorString[], int32 offsetBandwidthIntegral[], int32 numberOfElements);
## **Purpose**
Configures the array of the bandwidth integral of the offset segments.
Use "subblock<*n*>" as the selector string to configure this function.
## **Parameters**

|*Input*|||
| :- | :- | :- |
|Name|Type|Description|
|instrumentHandle|niRFmxInstrHandle|Specifies the instrument session. The RFmx obtains this parameter from the RFmxLTE_Initialize) function.|
|selectorString|char[]|Specifies a selector string) comprising of the signal name, result name, and subblock number. If you do not specify the signal name, the default signal instance is used. If you do not specify the result name, the default result instance is used. <br>Example:<br>"subblock0"<br>"signal::sig1/subblock0"<br>"result::r1/subblock0"<br>"signal::sig1/result::r1/subblock0"<br>You can use the RFmxLTE_BuildSubblockString) function to build the selector string.|
|offsetBandwidthIntegral|int32[]|Specifies the array of the resolution values of the spectrum to compare with the spectral mask limits as an integer multiple of the RBW. <br>When you set this parameter to a value greater than 1, the measurement acquires the spectrum with a narrow resolution and then processes it digitally to get a wider resolution that is equal to the product of a bandwidth integral and an RBW. |
|numberOfElements|int32|Specifies the number of elements in each array.|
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

# **RFmxLTE\_SEMCfgOffsetRBWFilterArray**
int32 \_\_stdcall RFmxLTE\_SEMCfgOffsetRBWFilterArray (niRFmxInstrHandle instrumentHandle, char selectorString[], float64 offsetRBW[], int32 offsetRBWFilterType[], int32 numberOfElements);
## **Purpose**
Configures the offset RBW and the offset RBW filter type arrays.
Use "subblock<*n*>" as the selector string to configure from this function.
## **Parameters**

|*Input*|||
| :- | :- | :- |
|Name|Type|Description|
|instrumentHandle|niRFmxInstrHandle|Specifies the instrument session. The RFmx obtains this parameter from the RFmxLTE_Initialize) function.|
|selectorString|char[]|Specifies a selector string) comprising of the signal name, result name, and subblock number. If you do not specify the signal name, the default signal instance is used. If you do not specify the result name, the default result instance is used. <br>Example:<br>"subblock0"<br>"signal::sig1/subblock0"<br>"result::r1/subblock0"<br>"signal::sig1/result::r1/subblock0"<br>You can use the RFmxLTE_BuildSubblockString) function to build the selector string.|
|offsetRBW|float64[]|Specifies the array of the RBW filter bandwidth values used to sweep the acquired offset segment, when you set the SEM Offset RBW Auto attribute to False. This value is expressed in Hz. |
|offsetRBWFilterType|int32[]|Specifies the array of the shape of a digital RBW filter. |

|RFMXLTE\_VAL\_SEM\_OFFSET\_RBW\_FILTER\_TYPE\_FFT\_BASED (0) |No RBW filtering is performed.|
| :- | :- |
|RFMXLTE\_VAL\_SEM\_OFFSET\_RBW\_FILTER\_TYPE\_GAUSSIAN (1) |The RBW filter has a Gaussian response.|
|RFMXLTE\_VAL\_SEM\_OFFSET\_RBW\_FILTER\_TYPE\_FLAT (2) |The RBW filter has a flat response.|

||||
| :- | :- | :- |
|numberOfElements|int32|Specifies the number of elements in each array.|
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

# **RFmxLTE\_SEMCfgOffsetLimitFailMaskArray**
int32 \_\_stdcall RFmxLTE\_SEMCfgOffsetLimitFailMaskArray (niRFmxInstrHandle instrumentHandle, char selectorString[], int32 limitFailMask[], int32 numberOfElements);
## **Purpose**
Configures the array of limit fail mask of the offset segments that specifies the criteria to determine the measurement fail status.
Use "subblock<*n*>" as the selector string to read results from this function. 
## **Parameters**

|*Input*|||
| :- | :- | :- |
|Name|Type|Description|
|instrumentHandle|niRFmxInstrHandle|Specifies the instrument session. The RFmx obtains this parameter from the RFmxLTE_Initialize) function.|
|selectorString|char[]|Specifies a selector string) comprising of the signal name, result name, and subblock number. If you do not specify the signal name, the default signal instance is used. If you do not specify the result name, the default result instance is used. <br>Example:<br>"subblock0"<br>"signal::sig1/subblock0"<br>"result::r1/subblock0"<br>"signal::sig1/result::r1/subblock0"<br>You can use the RFmxLTE_BuildSubblockString) function to build the selector string.|
|limitFailMask|int32[]|Specifies the array of criterion to determine the measurement fail status. |
|numberOfElements|int32|Specifies the number of elements in each array.|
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

# **RFmxLTE\_SEMCfgOffsetAbsoluteLimitArray**
int32 \_\_stdcall RFmxLTE\_SEMCfgOffsetAbsoluteLimitArray (niRFmxInstrHandle instrumentHandle, char selectorString[], float64 offsetAbsoluteLimitStart[], float64 offsetAbsoluteLimitStop[], int32 numberOfElements);
## **Purpose**
Configures the array of the start limit and the stop limit of the offset segments.
Use "subblock<*n*>" as the selector string to configure this function.
## **Parameters**

|*Input*|||
| :- | :- | :- |
|Name|Type|Description|
|instrumentHandle|niRFmxInstrHandle|Specifies the instrument session. The RFmx obtains this parameter from the RFmxLTE_Initialize) function.|
|selectorString|char[]|Specifies a selector string) comprising of the signal name and the subblock number. If you do not specify the signal name, the default signal instance is used. <br>Example:<br>"subblock0"<br>"signal::sig1/subblock0"<br>You can use the RFmxLTE_BuildSubblockString) function to build the selector string.|
|offsetAbsoluteLimitStart|float64[]|Specifies the array of the absolute power limits corresponding to the beginning of an offset segment. This value is expressed in dBm. |
|offsetAbsoluteLimitStop|float64[]|Specifies the array of the absolute power limits corresponding to the end of an offset segment. This value is expressed in dBm. |
|numberOfElements|int32|Specifies the number of elements in each array.|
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

# **RFmxLTE\_SEMCfgOffsetRelativeLimitArray**
int32 \_\_stdcall RFmxLTE\_SEMCfgOffsetRelativeLimitArray (niRFmxInstrHandle instrumentHandle, char selectorString[], float64 relativeLimitStart[], float64 relativeLimitStop[], int32 numberOfElements);
## **Purpose**
Configures the array of start and stop relative limits of the offset segments.
Use "subblock<*n*>" as the selector string to read results from this function. 
## **Parameters**

|*Input*|||
| :- | :- | :- |
|Name|Type|Description|
|instrumentHandle|niRFmxInstrHandle|Specifies the instrument session. The RFmx obtains this parameter from the RFmxLTE_Initialize) function.|
|selectorString|char[]|Specifies a selector string) comprising of the signal name, result name, and subblock number. If you do not specify the signal name, the default signal instance is used. If you do not specify the result name, the default result instance is used. <br>Example:<br>"subblock0"<br>"signal::sig1/subblock0"<br>"result::r1/subblock0"<br>"signal::sig1/result::r1/subblock0"<br>You can use the RFmxLTE_BuildSubblockString) function to build the selector string.|
|relativeLimitStart|float64[]|Specifies the array of relative power limits corresponding to the beginning of the offset segment. This value is expressed in dB. |
|relativeLimitStop|float64[]|Specifies the array of relative power limits corresponding to the end of the offset segment. This value is expressed in dB. |
|numberOfElements|int32|Specifies the number of elements in each array.|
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

# PVT Configuration

# **RFmxLTE\_PVTCfgAveraging**
int32 \_\_stdcall RFmxLTE\_PVTCfgAveraging (niRFmxInstrHandle instrumentHandle, char selectorString[], int32 averagingEnabled, int32 averagingCount, int32 averagingType);
## **Purpose**
Configures averaging for the power versus time (PVT) measurement.
## **Parameters**

|*Input*|||
| :- | :- | :- |
|Name|Type|Description|
|instrumentHandle|niRFmxInstrHandle|Specifies the instrument session. The RFmx obtains this parameter from the RFmxLTE_Initialize) function.|
|selectorString|char[]|Specifies a selector string) comprising of the signal name. If you do not specify the signal name, the default signal instance is used. <br>Example:<br>"signal::sig1"<br>You can use the RFmxLTE_BuildSignalString) function to build the selector string.|
|averagingEnabled|int32|Specifies whether to enable averaging for the measurement. |
|averagingCount|int32|Specifies the number of acquisitions used for averaging when you set the **averagingEnabled** parameter to **true**. |
|averagingType|int32|Specifies the averaging type for averaging multiple spectrum acquisitions. The averaged spectrum is used for the measurement. |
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

# **RFmxLTE\_PVTCfgMeasurementMethod**
int32 \_\_stdcall RFmxLTE\_PVTCfgMeasurementMethod (niRFmxInstrHandle instrumentHandle, char selectorString[], int32 measurementMethod);
## **Purpose**
Configures the method for performing the power versus time (PVT) measurement.
Refer to the LTE PVT (Power Vs Time) Measurement topic for more information about measurement method.
## **Parameters**

|*Input*|||
| :- | :- | :- |
|Name|Type|Description|
|instrumentHandle|niRFmxInstrHandle|Specifies the instrument session. The RFmx obtains this parameter from the RFmxLTE_Initialize) function.|
|selectorString|char[]|Specifies a selector string) comprising of the signal name. If you do not specify the signal name, the default signal instance is used. <br>Example:<br>"signal::sig1"<br>You can use the RFmxLTE_BuildSignalString) function to build the selector string.|
|measurementMethod|int32|Specifies the method for performing the PVT measurement. **Supported Devices**: PXIe-5644/5645/5646/5840/5841. |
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

# **RFmxLTE\_PVTCfgOFFPowerExclusionPeriods**
int32 \_\_stdcall RFmxLTE\_PVTCfgOFFPowerExclusionPeriods (niRFmxInstrHandle instrumentHandle, char selectorString[], float64 OFFPowerExclusionBefore, float64 OFFPowerExclusionAfter);
## **Purpose**
Configures the OFF power exclusion periods for the power versus time (PVT) measurement.
Refer to the LTE PVT (Power Vs Time) Measurement topic for more information about OFF power exclusion periods.
## **Parameters**

|*Input*|||
| :- | :- | :- |
|Name|Type|Description|
|instrumentHandle|niRFmxInstrHandle|Specifies the instrument session. The RFmx obtains this parameter from the RFmxLTE_Initialize) function.|
|selectorString|char[]|Specifies a selector string) comprising of the signal name. If you do not specify the signal name, the default signal instance is used. <br>Example:<br>"signal::sig1"<br>You can use the RFmxLTE_BuildSignalString) function to build the selector string.|
|OFFPowerExclusionBefore|float64|Specifies the time excluded from the OFF region before the burst. This value is expressed in seconds. |
|OFFPowerExclusionAfter|float64|Specifies the time excluded from the OFF region after the burst. This value is expressed in seconds. |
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

# Slotphase Configuration

# **RFmxLTE\_SlotPhaseCfgSynchronizationModeAndInterval**
int32 \_\_stdcall RFmxLTE\_SlotPhaseCfgSynchronizationModeAndInterval (niRFmxInstrHandle instrumentHandle, char selectorString[], int32 synchronizationMode, int32 measurementOffset, int32 measurementLength);
## **Purpose**
Configures the **synchronizationMode**, **measurementOffset**, and **measurementLength** parameters of SlotPhase measurement.
## **Parameters**

|*Input*|||
| :- | :- | :- |
|Name|Type|Description|
|instrumentHandle|niRFmxInstrHandle|Specifies the instrument session. The RFmx obtains this parameter from the RFmxLTE_Initialize) function.|
|selectorString|char[]|Specifies a selector string) comprising of the signal name. If you do not specify the signal name, the default signal instance is used. <br>Example:<br>"signal::sig1"<br>You can use the RFmxLTE_BuildSignalString) function to build the selector string.|
|synchronizationMode|int32|Specifies whether the measurement is performed from the frame or the slot boundary. |

|RFMXLTE\_VAL\_SLOTPHASE\_SYNCHRONIZATION\_MODE\_FRAME (0) |The frame boundary in the acquired signal is detected, and the measurement is performed over the number of slots specified by the **measurementLength** parameter, starting at the offset from the boundary specified by the **measurementOffset** parameter. When you set the RFMXLTE_ATTR_TRIGGER_TYPE) attribute to RFMXLTE\_VAL\_TRIGGER\_TYPE\_DIGITAL\_EDGE, the measurement expects a trigger at the frame boundary. |
| :- | :- |
|RFMXLTE\_VAL\_SLOTPHASE\_SYNCHRONIZATION\_MODE\_SLOT (1) |The slot boundary the acquired signal is detected, and the measurement is performed over the number of slots specified by the **measurementLength** parameter, starting at the offset from the boundary specified by the **measurementOffset** parameter. When you set the RFMXLTE\_ATTR\_TRIGGER\_TYPE attribute to RFMXLTE\_VAL\_TRIGGER\_TYPE\_DIGITAL\_EDGE, the measurement expects a trigger at any slot boundary.|

||||
| :- | :- | :- |
|measurementOffset|int32|Specifies the measurement offset to skip from the synchronization boundary. The synchronization boundary is specified by the Synchronization Mode parameter. This value is expressed in slots. |
|measurementLength|int32|Specifies the number of slots to be measured. This value is expressed in slots. |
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

# Slotpower Configuration

# **RFmxLTE\_SlotPowerCfgMeasurementInterval**
int32 \_\_stdcall RFmxLTE\_SlotPowerCfgMeasurementInterval (niRFmxInstrHandle instrumentHandle, char selectorString[], int32 measurementOffset, int32 measurementLength);
## **Purpose**
Configures the **measurementOffset** and **measurementLength** parameters of SlotPower measurement.
## **Parameters**

|*Input*|||
| :- | :- | :- |
|Name|Type|Description|
|instrumentHandle|niRFmxInstrHandle|Specifies the instrument session. The RFmx obtains this parameter from the RFmxLTE_Initialize) function.|
|selectorString|char[]|Specifies a selector string) comprising of the signal name. If you do not specify the signal name, the default signal instance is used. <br>Example:<br>"signal::sig1"<br>You can use the RFmxLTE_BuildSignalString) function to build the selector string.|
|measurementOffset|int32|Specifies the measurement offset to skip from the frame boundary or the marker (external trigger) location. This value is expressed in subframes. |
|measurementLength|int32|Specifies the number of subframes to be measured. This value is expressed in subframes. |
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


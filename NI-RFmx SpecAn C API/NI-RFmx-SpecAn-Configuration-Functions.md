# Configuration Functions
  - [**RFmxSpecAn\_CfgRF**](#RFmxSpecAn_CfgRF)
  - [**RFmxSpecAn\_CfgFrequency**](#RFmxSpecAn_CfgFrequency)
  - [**RFmxSpecAn\_CfgReferenceLevel**](#RFmxSpecAn_CfgReferenceLevel)
  - [**RFmxSpecAn\_AutoLevel**](#RFmxSpecAn_AutoLevel)
  - [**RFmxSpecAn\_CfgExternalAttenuation**](#RFmxSpecAn_CfgExternalAttenuation)
  - [**Trigger**](#trigger)
    - [**RFmxSpecAn\_CfgIQPowerEdgeTrigger**](#RFmxSpecAn_CfgIQPowerEdgeTrigger)
    - [**RFmxSpecAn\_CfgSoftwareEdgeTrigger**](#RFmxSpecAn_CfgSoftwareEdgeTrigger)
    - [**RFmxSpecAn\_CfgDigitalEdgeTrigger**](#RFmxSpecAn_CfgDigitalEdgeTrigger)
    - [**RFmxSpecAn\_DisableTrigger**](#RFmxSpecAn_DisableTrigger)
  - [**RFmxSpecAn\_SendSoftwareEdgeTrigger**](#RFmxSpecAn_SendSoftwareEdgeTrigger)
  - [**RFmxSpecAn\_CfgFrequencyReference**](#RFmxSpecAn_CfgFrequencyReference)
  - [**RFmxSpecAn\_CfgRFAttenuation**](#RFmxSpecAn_CfgRFAttenuation)
  - [**RFmxSpecAn\_CfgMechanicalAttenuation**](#RFmxSpecAn_CfgMechanicalAttenuation)
  - [**Analog Input**](https://github.com/ni/grpc-device/wiki/NI-RFmx-SpecAn-ACP-Configuration-Functions)
  - [**CCDF**](#ccdf-configure)
    - [**RFmxSpecAn\_CCDFCfgMeasurementInterval**](#RFmxSpecAn_CCDFCfgMeasurementInterval)
    - [**RFmxSpecAn\_CCDFCfgRBWFilter**](#RFmxSpecAn_CCDFCfgRBWFilter)
    - [**RFmxSpecAn\_CCDFCfgNumberOfRecords**](#RFmxSpecAn_CCDFCfgNumberOfRecords)
    - [**RFmxSpecAn\_CCDFCfgThreshold**](#RFmxSpecAn_CCDFCfgThreshold)
  - [**CHP**](#chp-configure)
    - [**RFmxSpecAn\_CHPCfgSpan**](#RFmxSpecAn_CHPCfgSpan)
    - [**RFmxSpecAn\_CHPCfgIntegrationBandwidth**](#RFmxSpecAn_CHPCfgIntegrationBandwidth)
    - [**RFmxSpecAn\_CHPCfgRRCFilter**](#RFmxSpecAn_CHPCfgRRCFilter)
    - [**RFmxSpecAn\_CHPCfgNumberOfCarriers**](#RFmxSpecAn_CHPCfgNumberOfCarriers)
    - [**RFmxSpecAn\_CHPCfgCarrierOffset**](#RFmxSpecAn_CHPCfgCarrierOffset)
    - [**RFmxSpecAn\_CHPValidateNoiseCalibrationData**](#RFmxSpecAn_CHPValidateNoiseCalibrationData)
    - [**RFmxSpecAn\_CHPCfgRBWFilter**](#RFmxSpecAn_CHPCfgRBWFilter)
    - [**RFmxSpecAn\_CHPCfgSweepTime**](#RFmxSpecAn_CHPCfgSweepTime)
    - [**RFmxSpecAn\_CHPCfgAveraging**](#RFmxSpecAn_CHPCfgAveraging)
    - [**RFmxSpecAn\_CHPCfgFFT**](#RFmxSpecAn_CHPCfgFFT)
  - [**Fcnt**](#fcnt-configure)
    - [**RFmxSpecAn\_FCntCfgMeasurementInterval**](#RFmxSpecAn_FCntCfgMeasurementInterval)
    - [**RFmxSpecAn\_FCntCfgRBWFilter**](#RFmxSpecAn_FCntCfgRBWFilter)
    - [**RFmxSpecAn\_FCntCfgThreshold**](#RFmxSpecAn_FCntCfgThreshold)
    - [**RFmxSpecAn\_FCntCfgAveraging**](#RFmxSpecAn_FCntCfgAveraging)
  - [**Harmonics**](#harmonics-configure)
    - [**RFmxSpecAn\_HarmCfgFundamentalRBW**](#RFmxSpecAn_HarmCfgFundamentalRBW)
    - [**RFmxSpecAn\_HarmCfgFundamentalMeasurementInterval**](#RFmxSpecAn_HarmCfgFundamentalMeasurementInterval)
    - [**RFmxSpecAn\_HarmCfgNumberOfHarmonics**](#RFmxSpecAn_HarmCfgNumberOfHarmonics)
    - [**RFmxSpecAn\_HarmCfgAutoHarmonics**](#RFmxSpecAn_HarmCfgAutoHarmonics)
    - [**RFmxSpecAn\_HarmCfgHarmonic**](#RFmxSpecAn_HarmCfgHarmonic)
    - [**RFmxSpecAn\_HarmCfgAveraging**](#RFmxSpecAn_HarmCfgAveraging)
    - [**RFmxSpecAn\_HarmCfgHarmonicArray**](#RFmxSpecAn_HarmCfgHarmonicArray)
  - [**OBW**](#obw-configure)
    - [**RFmxSpecAn\_OBWCfgSpan**](#RFmxSpecAn_OBWCfgSpan)
    - [**RFmxSpecAn\_OBWCfgBandwidthPercentage**](#RFmxSpecAn_OBWCfgBandwidthPercentage)
    - [**RFmxSpecAn\_OBWCfgPowerUnits**](#RFmxSpecAn_OBWCfgPowerUnits)
    - [**RFmxSpecAn\_OBWCfgRBWFilter**](#RFmxSpecAn_OBWCfgRBWFilter)
    - [**RFmxSpecAn\_OBWCfgSweepTime**](#RFmxSpecAn_OBWCfgSweepTime)
    - [**RFmxSpecAn\_OBWCfgAveraging**](#RFmxSpecAn_OBWCfgAveraging)
    - [**RFmxSpecAn\_OBWCfgFFT**](#RFmxSpecAn_OBWCfgFFT)
  - [**SEM**](https://github.com/ni/grpc-device/wiki/NI-RFmx-SpecAn-SEM-Configuration-Functions)
  - [**Spectrum**](#spectrum-configure)
    - [**RFmxSpecAn\_SpectrumCfgSpan**](#RFmxSpecAn_SpectrumCfgSpan)
    - [**RFmxSpecAn\_SpectrumCfgFrequencyStartStop**](#RFmxSpecAn_SpectrumCfgFrequencyStartStop)
    - [**RFmxSpecAn\_SpectrumCfgPowerUnits**](#RFmxSpecAn_SpectrumCfgPowerUnits)
    - [**RFmxSpecAn\_SpectrumCfgRBWFilter**](#RFmxSpecAn_SpectrumCfgRBWFilter)
    - [**RFmxSpecAn\_SpectrumCfgSweepTime**](#RFmxSpecAn_SpectrumCfgSweepTime)
    - [**RFmxSpecAn\_SpectrumCfgAveraging**](#RFmxSpecAn_SpectrumCfgAveraging)
    - [**RFmxSpecAn\_SpectrumCfgFFT**](#RFmxSpecAn_SpectrumCfgFFT)
    - [**RFmxSpecAn\_SpectrumCfgNoiseCompensationEnabled**](#RFmxSpecAn_SpectrumCfgNoiseCompensationEnabled)
    - [**RFmxSpecAn\_SpectrumCfgDetector**](#RFmxSpecAn_SpectrumCfgDetector)
    - [**RFmxSpecAn\_SpectrumCfgVBWFilter**](#RFmxSpecAn_SpectrumCfgVBWFilter)
    - [**RFmxSpecAn\_SpectrumValidateNoiseCalibrationData**](#RFmxSpecAn_SpectrumValidateNoiseCalibrationData)
  - [**Spur**](https://github.com/ni/grpc-device/wiki/NI-RFmx-SpecAn-Spur-Configuration-Functions)
  - [**TXP**](#txp-configure)
    - [**RFmxSpecAn\_TXPCfgMeasurementInterval**](#RFmxSpecAn_TXPCfgMeasurementInterval)
    - [**RFmxSpecAn\_TXPCfgRBWFilter**](#RFmxSpecAn_TXPCfgRBWFilter)
    - [**RFmxSpecAn\_TXPCfgThreshold**](#RFmxSpecAn_TXPCfgThreshold)
    - [**RFmxSpecAn\_TXPCfgAveraging**](#RFmxSpecAn_TXPCfgAveraging)
    - [**RFmxSpecAn\_TXPCfgVBWFilter**](#RFmxSpecAn_TXPCfgVBWFilter)
  - [**AMPM**](#ampm-configure)
    - [**RFmxSpecAn\_AMPMCfgMeasurementInterval**](#RFmxSpecAn_AMPMCfgMeasurementInterval)
    - [**RFmxSpecAn\_AMPMCfgMeasurementSampleRate**](#RFmxSpecAn_AMPMCfgMeasurementSampleRate)
    - [**RFmxSpecAn\_AMPMCfgSynchronizationMethod**](#RFmxSpecAn_AMPMCfgSynchronizationMethod)
    - [**RFmxSpecAn\_AMPMCfgDUTAverageInputPower**](#RFmxSpecAn_AMPMCfgDUTAverageInputPower)
    - [**RFmxSpecAn\_AMPMCfgReferenceWaveform**](#RFmxSpecAn_AMPMCfgReferenceWaveform)
    - [**RFmxSpecAn\_AMPMCfgReferenceWaveformSplit**](#RFmxSpecAn_AMPMCfgReferenceWaveformSplit)
    - [**RFmxSpecAn\_AMPMCfgReferencePowerType**](#RFmxSpecAn_AMPMCfgReferencePowerType)
    - [**RFmxSpecAn\_AMPMCfgAMToAMCurveFit**](#RFmxSpecAn_AMPMCfgAMToAMCurveFit)
    - [**RFmxSpecAn\_AMPMCfgAMToPMCurveFit**](#RFmxSpecAn_AMPMCfgAMToPMCurveFit)
    - [**RFmxSpecAn\_AMPMCfgThreshold**](#RFmxSpecAn_AMPMCfgThreshold)
    - [**RFmxSpecAn\_AMPMCfgAveraging**](#RFmxSpecAn_AMPMCfgAveraging)
    - [**RFmxSpecAn\_AMPMCfgCompressionPoints**](#RFmxSpecAn_AMPMCfgCompressionPoints)
  - [**DFD**](#dfd-configure)
    - [**RFmxSpecAn\_DPDCfgMeasurementInterval**](#RFmxSpecAn_DPDCfgMeasurementInterval)
    - [**RFmxSpecAn\_DPDCfgMeasurementSampleRate**](#RFmxSpecAn_DPDCfgMeasurementSampleRate)
    - [**RFmxSpecAn\_DPDCfgSynchronizationMethod**](#RFmxSpecAn_DPDCfgSynchronizationMethod)
    - [**RFmxSpecAn\_DPDCfgDUTAverageInputPower**](#RFmxSpecAn_DPDCfgDUTAverageInputPower)
    - [**RFmxSpecAn\_DPDCfgReferenceWaveform**](#RFmxSpecAn_DPDCfgReferenceWaveform)
    - [**RFmxSpecAn\_DPDCfgReferenceWaveformSplit**](#RFmxSpecAn_DPDCfgReferenceWaveformSplit)
    - [**RFmxSpecAn\_DPDCfgDPDModel**](#RFmxSpecAn_DPDCfgDPDModel)
    - [**RFmxSpecAn\_DPDCfgLookupTableStepSize**](#RFmxSpecAn_DPDCfgLookupTableStepSize)
    - [**RFmxSpecAn\_DPDCfgLookupTableAMToAMCurveFit**](#RFmxSpecAn_DPDCfgLookupTableAMToAMCurveFit)
    - [**RFmxSpecAn\_DPDCfgLookupTableAMToPMCurveFit**](#RFmxSpecAn_DPDCfgLookupTableAMToPMCurveFit)
    - [**RFmxSpecAn\_DPDCfgLookupTableThreshold**](#RFmxSpecAn_DPDCfgLookupTableThreshold)
    - [**RFmxSpecAn\_DPDCfgLookupTableType**](#RFmxSpecAn_DPDCfgLookupTableType)
    - [**RFmxSpecAn\_DPDCfgMemoryPolynomial**](#RFmxSpecAn_DPDCfgMemoryPolynomial)
    - [**RFmxSpecAn\_DPDCfgGeneralizedMemoryPolynomialCrossTerms**](#RFmxSpecAn_DPDCfgGeneralizedMemoryPolynomialCrossTerms)
    - [**RFmxSpecAn\_DPDCfgIterativeDPDEnabled**](#RFmxSpecAn_DPDCfgIterativeDPDEnabled)
    - [**RFmxSpecAn\_DPDCfgPreviousDPDPolynomial**](#RFmxSpecAn_DPDCfgPreviousDPDPolynomial)
    - [**RFmxSpecAn\_DPDCfgPreviousDPDPolynomialSplit**](#RFmxSpecAn_DPDCfgPreviousDPDPolynomialSplit)
    - [**RFmxSpecAn\_DPDCfgAveraging**](#RFmxSpecAn_DPDCfgAveraging)
    - [**RFmxSpecAn\_DPDApplyPreDPDSignalConditioning**](#RFmxSpecAn_DPDApplyPreDPDSignalConditioning)
    - [**RFmxSpecAn\_DPDApplyPreDPDSignalConditioningSplit**](#RFmxSpecAn_DPDApplyPreDPDSignalConditioningSplit)
  - [**IQ**](#iq-configure)
    - [**RFmxSpecAn\_IQCfgAcquisition**](#RFmxSpecAn_IQCfgAcquisition)
    - [**RFmxSpecAn\_IQCfgBandwidth**](#RFmxSpecAn_IQCfgBandwidth)
  - [**IM**](#im-configure)
    - [**RFmxSpecAn\_IMCfgFrequencyDefinition**](#RFmxSpecAn_IMCfgFrequencyDefinition)
    - [**RFmxSpecAn\_IMCfgFundamentalTones**](#RFmxSpecAn_IMCfgFundamentalTones)
    - [**RFmxSpecAn\_IMCfgAutoIntermodsSetup**](#RFmxSpecAn_IMCfgAutoIntermodsSetup)
    - [**RFmxSpecAn\_IMCfgMeasurementMethod**](#RFmxSpecAn_IMCfgMeasurementMethod)
    - [**RFmxSpecAn\_IMCfgNumberOfIntermods**](#RFmxSpecAn_IMCfgNumberOfIntermods)
    - [**RFmxSpecAn\_IMCfgIntermod**](#RFmxSpecAn_IMCfgIntermod)
    - [**RFmxSpecAn\_IMCfgRBWFilter**](#RFmxSpecAn_IMCfgRBWFilter)
    - [**RFmxSpecAn\_IMCfgSweepTime**](#RFmxSpecAn_IMCfgSweepTime)
    - [**RFmxSpecAn\_IMCfgAveraging**](#RFmxSpecAn_IMCfgAveraging)
    - [**RFmxSpecAn\_IMCfgFFT**](#RFmxSpecAn_IMCfgFFT)
    - [**Array Apis**](#im-array-apis)
      - [**RFmxSpecAn\_IMCfgIntermodArray**](#RFmxSpecAn_IMCfgIntermodArray)
  - [**NF**](#nf-configure)
    - [**RFmxSpecAn\_NFRecommendReferenceLevel**](#RFmxSpecAn_NFRecommendReferenceLevel)
    - [**RFmxSpecAn\_NFClearCalibrationDatabase**](#RFmxSpecAn_NFClearCalibrationDatabase)
    - [**RFmxSpecAn\_NFCfgFrequencyList\_StartStopStep**](#RFmxSpecAn_NFCfgFrequencyList_StartStopStep)
    - [**RFmxSpecAn\_NFCfgFrequencyList\_StartStopPoints**](#RFmxSpecAn_NFCfgFrequencyList_StartStopPoints)
    - [**RFmxSpecAn\_NFCfgFrequencyList**](#RFmxSpecAn_NFCfgFrequencyList)
    - [**RFmxSpecAn\_NFCfgMeasurementBandwidth**](#RFmxSpecAn_NFCfgMeasurementBandwidth)
    - [**RFmxSpecAn\_NFCfgMeasurementInterval**](#RFmxSpecAn_NFCfgMeasurementInterval)
    - [**RFmxSpecAn\_NFCfgAveraging**](#RFmxSpecAn_NFCfgAveraging)
    - [**RFmxSpecAn\_NFCfgMeasurementMethod**](#RFmxSpecAn_NFCfgMeasurementMethod)
    - [**RFmxSpecAn\_NFCfgYFactorMode**](#RFmxSpecAn_NFCfgYFactorMode)
    - [**RFmxSpecAn\_NFCfgYFactorNoiseSourceENR**](#RFmxSpecAn_NFCfgYFactorNoiseSourceENR)
    - [**RFmxSpecAn\_NFCfgYFactorNoiseSourceLoss**](#RFmxSpecAn_NFCfgYFactorNoiseSourceLoss)
    - [**RFmxSpecAn\_NFCfgYFactorNoiseSourceSettlingTime**](#RFmxSpecAn_NFCfgYFactorNoiseSourceSettlingTime)
    - [**RFmxSpecAn\_NFCfgDUTInputLoss**](#RFmxSpecAn_NFCfgDUTInputLoss)
    - [**RFmxSpecAn\_NFCfgDUTOutputLoss**](#RFmxSpecAn_NFCfgDUTOutputLoss)
    - [**RFmxSpecAn\_NFCfgCalibrationLoss**](#RFmxSpecAn_NFCfgCalibrationLoss)
    - [**RFmxSpecAn\_NFCfgColdSourceMode**](#RFmxSpecAn_NFCfgColdSourceMode)
    - [**RFmxSpecAn\_NFCfgColdSourceInputTermination**](#RFmxSpecAn_NFCfgColdSourceInputTermination)
    - [**RFmxSpecAn\_NFCfgColdSourceDUTSParameters**](#RFmxSpecAn_NFCfgColdSourceDUTSParameters)
    - [**RFmxSpecAn\_NFValidateCalibrationData**](#RFmxSpecAn_NFValidateCalibrationData)
  - [**Phasenoise**](#phasenoise-configure)
    - [**RFmxSpecAn\_PhaseNoiseCfgRangeDefinition**](#RFmxSpecAn_PhaseNoiseCfgRangeDefinition)
    - [**RFmxSpecAn\_PhaseNoiseCfgAutoRange**](#RFmxSpecAn_PhaseNoiseCfgAutoRange)
    - [**RFmxSpecAn\_PhaseNoiseCfgNumberOfRanges**](#RFmxSpecAn_PhaseNoiseCfgNumberOfRanges)
    - [**RFmxSpecAn\_PhaseNoiseCfgRangeArray**](#RFmxSpecAn_PhaseNoiseCfgRangeArray)
    - [**RFmxSpecAn\_PhaseNoiseCfgAveragingMultiplier**](#RFmxSpecAn_PhaseNoiseCfgAveragingMultiplier)
    - [**RFmxSpecAn\_PhaseNoiseCfgSmoothing**](#RFmxSpecAn_PhaseNoiseCfgSmoothing)
    - [**RFmxSpecAn\_PhaseNoiseCfgSpotNoiseFrequencyList**](#RFmxSpecAn_PhaseNoiseCfgSpotNoiseFrequencyList)
    - [**RFmxSpecAn\_PhaseNoiseCfgIntegratedNoise**](#RFmxSpecAn_PhaseNoiseCfgIntegratedNoise)
    - [**RFmxSpecAn\_PhaseNoiseCfgSpurRemoval**](#RFmxSpecAn_PhaseNoiseCfgSpurRemoval)
    - [**RFmxSpecAn\_PhaseNoiseCfgCancellation**](#RFmxSpecAn_PhaseNoiseCfgCancellation)
  - [**PAVT**](#pavt-configure)
    - [**RFmxSpecAn\_PAVTCfgMeasurementLocationType**](#RFmxSpecAn_PAVTCfgMeasurementLocationType)
    - [**RFmxSpecAn\_PAVTCfgMeasurementBandwidth**](#RFmxSpecAn_PAVTCfgMeasurementBandwidth)
    - [**RFmxSpecAn\_PAVTCfgMeasurementIntervalMode**](#RFmxSpecAn_PAVTCfgMeasurementIntervalMode)
    - [**RFmxSpecAn\_PAVTCfgNumberOfSegments**](#RFmxSpecAn_PAVTCfgNumberOfSegments)
    - [**RFmxSpecAn\_PAVTCfgSegmentType**](#RFmxSpecAn_PAVTCfgSegmentType)
    - [**RFmxSpecAn\_PAVTCfgSegmentStartTimeStep**](#RFmxSpecAn_PAVTCfgSegmentStartTimeStep)
    - [**RFmxSpecAn\_PAVTCfgSegmentStartTimeList**](#RFmxSpecAn_PAVTCfgSegmentStartTimeList)
    - [**RFmxSpecAn\_PAVTCfgMeasurementInterval**](#RFmxSpecAn_PAVTCfgMeasurementInterval)
    - [**RFmxSpecAn\_PAVTCfgSegmentMeasurementInterval**](#RFmxSpecAn_PAVTCfgSegmentMeasurementInterval)
    - [**Array Apis**](#pavt-array-apis)
      - [**RFmxSpecAn\_PAVTCfgSegmentTypeArray**](#RFmxSpecAn_PAVTCfgSegmentTypeArray)
      - [**RFmxSpecAn\_PAVTCfgSegmentMeasurementIntervalArray**](#RFmxSpecAn_PAVTCfgSegmentMeasurementIntervalArray)
# **RFmxSpecAn\_CfgRF**
int32 \_\_stdcall RFmxSpecAn\_CfgRF (niRFmxInstrHandle instrumentHandle, char selectorString[], float64 centerFrequency, float64 referenceLevel, float64 externalAttenuation); 
## **Purpose**
Configures the RF properties of the signal specified by the selector string.
## **Parameters**

|*Input*|||
| :- | :- | :- |
|Name|Type|Description|
|instrumentHandle|niRFmxInstrHandle|Identifies the RFmx session. You can obtain this parameter from the RFmxSpecAn_Initialize function.|
|selectorString|char[]|Comprises the signal name. If you do not specify the signal name, the default signal instance is used.<br><br>Example:<br><br>""<br><br>"signal::sig1"<br><br>You can use the RFmxSpecAn_BuildSignalString.|
|centerFrequency|float64|Specifies the carrier frequency, in Hz, of the RF signal that needs to be acquired. The signal analyzer tunes to this frequency.|
|referenceLevel|float64|Specifies the reference level which represents the maximum expected power of the RF input signal. This value is configured in dBm for RF devices and as Vpk-pk for baseband devices. The default of this property is hardware dependent.|
|externalAttenuation|float64|Specifies the attenuation, in dB, of a switch (or cable) connected to the RF IN connector of the signal analyzer. For more information about attenuation, refer to the Attenuation and Signal Levels topic for your device in the *NI RF Vector Signal Analyzers Help*.|
## **Return Value**

|Name|Type|Description|
| :- | :- | :- |
|status|int32|Returns the status code of this operation. The status code either indicates success or describes an error or warning condition. Examine the status code from each call to an RFmx function to determine if an error has occurred.<br><br>To obtain a text description of the status code and additional information about the error condition, call the RFmxSpecAn_GetError function.<br><br>The general meaning of the status code is as follows:|

|**Value**|**Meaning**|
| :-: | :-: |
|0|Success|
|Positive Values|Warnings|
|Negative Values|Errors|

| :- | :- | :- |

# **RFmxSpecAn\_CfgFrequency**
int32 \_\_stdcall RFmxSpecAn\_CfgFrequency (niRFmxInstrHandle instrumentHandle, char selectorString[], float64 centerFrequency); 
## **Purpose**
Configures the expected carrier frequency of the RF signal to acquire. The signal analyzer tunes to this frequency.
## **Parameters**

|*Input*|||
| :- | :- | :- |
|Name|Type|Description|
|instrumentHandle|niRFmxInstrHandle|Identifies the RFmx session. You can obtain this parameter from the RFmxSpecAn_Initialize function.|
|selectorString|char[]|Comprises the signal name. If you do not specify the signal name, the default signal instance is used.<br><br>Example:<br><br>""<br><br>"signal::sig1"<br><br>You can use the RFmxSpecAn_BuildSignalString.|
|centerFrequency|float64|Specifies the carrier frequency, in Hz, of the RF signal that needs to be acquired. The signal analyzer tunes to this frequency.|
## **Return Value**

|Name|Type|Description|
| :- | :- | :- |
|status|int32|Returns the status code of this operation. The status code either indicates success or describes an error or warning condition. Examine the status code from each call to an RFmx function to determine if an error has occurred.<br><br>To obtain a text description of the status code and additional information about the error condition, call the RFmxSpecAn_GetError function.<br><br>The general meaning of the status code is as follows:|

|**Value**|**Meaning**|
| :-: | :-: |
|0|Success|
|Positive Values|Warnings|
|Negative Values|Errors|

| :- | :- | :- |

# **RFmxSpecAn\_CfgReferenceLevel**
int32 \_\_stdcall RFmxSpecAn\_CfgReferenceLevel (niRFmxInstrHandle instrumentHandle, char selectorString[], float64 referenceLevel); 
## **Purpose**
Configures the reference level, which represents the maximum expected power of an RF input signal.
## **Parameters**

|*Input*|||
| :- | :- | :- |
|Name|Type|Description|
|instrumentHandle|niRFmxInstrHandle|Identifies the RFmx session. You can obtain this parameter from the RFmxSpecAn_Initialize function.|
|selectorString|char[]|Comprises the signal name. If you do not specify the signal name, the default signal instance is used.<br><br>Example:<br><br>""<br><br>"signal::sig1"<br><br>You can use the RFmxSpecAn_BuildSignalString.|
|referenceLevel|float64|Specifies the reference level which represents the maximum expected power of the RF input signal. This value is configured in dBm for RF devices and as Vpk-pk for baseband devices. The default of this property is hardware dependent.|
## **Return Value**

|Name|Type|Description|
| :- | :- | :- |
|status|int32|Returns the status code of this operation. The status code either indicates success or describes an error or warning condition. Examine the status code from each call to an RFmx function to determine if an error has occurred.<br><br>To obtain a text description of the status code and additional information about the error condition, call the RFmxSpecAn_GetError function.<br><br>The general meaning of the status code is as follows:|

|**Value**|**Meaning**|
| :-: | :-: |
|0|Success|
|Positive Values|Warnings|
|Negative Values|Errors|

| :- | :- | :- |

# **RFmxSpecAn\_AutoLevel**
int32 \_\_stdcall RFmxSpecAn\_AutoLevel (niRFmxInstrHandle instrumentHandle, char selectorString[], float64 bandwidth, float64 measurementInterval, float64 \*referenceLevel); 
## **Purpose**
Examines the incoming signal to calculate the peak power level and sets it as the value of the RFMXSPECAN_ATTR_REFERENCE_LEVEL attribute. Use this function to help calculate an approximate setting for the reference level.

The RFmxSpecAn\_AutoLevel function does the following: 

1. Resets the mixer level, mixer level offset, and IF output power offset.
1. Sets the starting reference level to the maximum reference level supported by the device based on the current RF attenuation, mechanical attenuation and preamp enabled settings. 
1. Iterates to adjust the reference level based on the input signal peak power. 
1. Uses immediate triggering and restores the trigger settings back to user setting after completing execution.

When using PXIe-5663, 5665, or 5668 devices, NI recommends that you set an appropriate value for mechanical attenuation before calling the RFmxSpecAn\_AutoLevel function. Setting an appropriate value for mechanical attenuation reduces the number of times the attenuator settings are changed by this function, thus reducing wear and tear, and maximizing the life time of the attenuator. You can also specify the starting reference level using the RFMXSPECAN_ATTR_AUTO_LEVEL_INITIAL_REFERENCE_LEVEL attribute.
## **Parameters**

|*Input*|||
| :- | :- | :- |
|Name|Type|Description|
|instrumentHandle|niRFmxInstrHandle|Identifies the RFmx session. You can obtain this parameter from the RFmxSpecAn_Initialize function.|
|selectorString|char[]|Comprises the signal name. If you do not specify the signal name, the default signal instance is used.<br><br>Example:<br><br>""<br><br>"signal::sig1"<br><br>You can use the RFmxSpecAn_BuildSignalString.|
|bandwidth|float64|Specifies the bandwidth, in Hz, of the signal to be analyzed. |
|measurementInterval|float64|Specifies the acquisition length. Use this value to compute the number of samples to acquire from the signal analyzer. This value is expressed in seconds. <br>Auto Level VI does not use any trigger for acquisition. It ignores the user-configured trigger properties. NI recommends that you set a sufficiently high measurement interval to ensure that the acquired waveform is at least as long as one period of the signal.|
|*Output*|||
|Name|Type|Description|
|referenceLevel|float64\*|Returns the estimated peak power level of the input signal. This value is expressed in dBm for RF devices and as Vpk-pk for baseband devices.|
## **Return Value**

|Name|Type|Description|
| :- | :- | :- |
|status|int32|Returns the status code of this operation. The status code either indicates success or describes an error or warning condition. Examine the status code from each call to an RFmx function to determine if an error has occurred.<br><br>To obtain a text description of the status code and additional information about the error condition, call the RFmxSpecAn_GetError function.<br><br>The general meaning of the status code is as follows:|

|**Value**|**Meaning**|
| :-: | :-: |
|0|Success|
|Positive Values|Warnings|
|Negative Values|Errors|

| :- | :- | :- |

# **RFmxSpecAn\_CfgExternalAttenuation**
int32 \_\_stdcall RFmxSpecAn\_CfgExternalAttenuation (niRFmxInstrHandle instrumentHandle, char selectorString[], float64 externalAttenuation); 
## **Purpose**
Specifies the attenuation of a switch (or cable) connected to the RF IN connector of the signal analyzer.
## **Parameters**

|*Input*|||
| :- | :- | :- |
|Name|Type|Description|
|instrumentHandle|niRFmxInstrHandle|Identifies the RFmx session. You can obtain this parameter from the RFmxSpecAn_Initialize function.|
|selectorString|char[]|Comprises the signal name. If you do not specify the signal name, the default signal instance is used.<br><br>Example:<br><br>""<br><br>"signal::sig1"<br><br>You can use the RFmxSpecAn_BuildSignalString.|
|externalAttenuation|float64|Specifies the attenuation, in dB, of a switch (or cable) connected to the RF IN connector of the signal analyzer. For more information about attenuation, refer to the Attenuation and Signal Levels topic for your device in the *NI RF Vector Signal Analyzers Help*.|
## **Return Value**

|Name|Type|Description|
| :- | :- | :- |
|status|int32|Returns the status code of this operation. The status code either indicates success or describes an error or warning condition. Examine the status code from each call to an RFmx function to determine if an error has occurred.<br><br>To obtain a text description of the status code and additional information about the error condition, call the RFmxSpecAn_GetError function.<br><br>The general meaning of the status code is as follows:|

|**Value**|**Meaning**|
| :-: | :-: |
|0|Success|
|Positive Values|Warnings|
|Negative Values|Errors|

| :- | :- | :- |

# Trigger

# **RFmxSpecAn\_CfgIQPowerEdgeTrigger**
int32 \_\_stdcall RFmxSpecAn\_CfgIQPowerEdgeTrigger (niRFmxInstrHandle instrumentHandle, char selectorString[], char IQPowerEdgeSource[], float64 IQPowerEdgeLevel, int32 IQPowerEdgeSlope, float64 triggerDelay, int32 triggerMinQuietTimeMode, float64 triggerMinQuietTimeDuration, int32 enableTrigger);
## **Purpose**
Configures the device to wait for the complex power of the I/Q data to cross the specified threshold and then marks a reference point within the record.
To trigger on bursty signals, specify a minimum quiet time, which ensures that the trigger does not occur in the middle of the burst signal. The quiet time must be set to a value smaller than the time between bursts, but large enough to ignore power changes within a burst. 
## **Parameters**

|*Input*|||
| :- | :- | :- |
|Name|Type|Description|
|instrumentHandle|niRFmxInstrHandle|Identifies the RFmx session. You can obtain this parameter from the RFmxSpecAn_Initialize function.|
|selectorString|char[]|Comprises the signal name. If you do not specify the signal name, the default signal instance is used.<br><br>Example:<br><br>""<br><br>"signal::sig1"<br><br>You can use the RFmxSpecAn_BuildSignalString.|
|IQPowerEdgeSource|char[]|Specifies the channel from which the device monitors the trigger. The default of this attribute is hardware dependent. |
|IQPowerEdgeLevel|float64|Specifies the power level at which the device triggers. This value is expressed in dB when you set the **IQPowerEdgeLevelType** parameter to RFMXSPECAN\_VAL\_IQ\_POWER\_EDGE\_TRIGGER\_LEVEL\_TYPE\_RELATIVE and is expressed in dBm when you set the **IQPowerEdgeLevelType** parameter to RFMXSPECAN\_VAL\_IQ\_POWER\_EDGE\_TRIGGER\_LEVEL\_TYPE\_ABSOLUTE. The device asserts the trigger when the signal exceeds the level specified by the value of this parameter, taking into consideration the specified slope. The default of this attribute is hardware dependent. |
|IQPowerEdgeSlope|int32|Specifies whether the device asserts the trigger when the signal power is rising or when it is falling. The device asserts the trigger when the signal power exceeds the specified level with the slope you specify. |

|RFMXSPECAN\_VAL\_IQ\_POWER\_EDGE\_RISING\_SLOPE (0) |The trigger asserts when the signal power is rising.|
| :- | :- |
|RFMXSPECAN\_VAL\_IQ\_POWER\_EDGE\_FALLING\_SLOPE (1) |The trigger asserts when the signal power is falling.|

| :- | :- | :- |
|triggerDelay|float64|Specifies the trigger delay time, in seconds. |
|triggerMinQuietTimeMode|int32|Specifies whether the measurement computes the minimum quiet time used for triggering. |

|RFMXSPECAN\_VAL\_TRIGGER\_MINIMUM\_QUIET\_TIME\_MODE\_MANUAL (0)|The minimum quiet time used for triggering is the value of the **triggerMinQuietTimeDuration** parameter.|
| :- | :- |
|RFMXSPECAN\_VAL\_TRIGGER\_MINIMUM\_QUIET\_TIME\_MODE\_AUTO (1)|The measurement computes the minimum quiet time used for triggering. |

| :- | :- | :- |
|triggerMinQuietTimeDuration|float64|Specifies the duration, in seconds, for which the signal must be quiet before the signal analyzer arms the I/Q Power Edge trigger. If you set the **IQPowerEdgeSlope** parameter to RFMXSPECAN\_VAL\_IQ\_POWER\_EDGE\_RISING\_SLOPE, the signal is quiet when it is below the trigger level. If you set the **IQPowerEdgeSlope** parameter to RFMXSPECAN\_VAL\_IQ\_POWER\_EDGE\_FALLING\_SLOPE, the signal is quiet when it is above the trigger level. |
|enableTrigger|int32|Specifies whether to enable the trigger. |
## **Return Value**

|Name|Type|Description|
| :- | :- | :- |
|status|int32|Returns the status code of this operation. The status code either indicates success or describes an error or warning condition. Examine the status code from each call to an RFmx function to determine if an error has occurred.<br><br>To obtain a text description of the status code and additional information about the error condition, call the RFmxSpecAn_GetError function.<br><br>The general meaning of the status code is as follows:|

|**Value**|**Meaning**|
| :-: | :-: |
|0|Success|
|Positive Values|Warnings|
|Negative Values|Errors|

| :- | :- | :- |

# **RFmxSpecAn\_CfgSoftwareEdgeTrigger**
int32 \_\_stdcall RFmxSpecAn\_CfgSoftwareEdgeTrigger (niRFmxInstrHandle instrumentHandle, char selectorString[], float64 triggerDelay, int32 enableTrigger);
## **Purpose**
Configures the device to wait for a software trigger and then marks a reference point within the record.
## **Parameters**

|*Input*|||
| :- | :- | :- |
|Name|Type|Description|
|instrumentHandle|niRFmxInstrHandle|Identifies the RFmx session. You can obtain this parameter from the RFmxSpecAn_Initialize function.|
|selectorString|char[]|Comprises the signal name. If you do not specify the signal name, the default signal instance is used.<br><br>Example:<br><br>""<br><br>"signal::sig1"<br><br>You can use the RFmxSpecAn_BuildSignalString.|
|triggerDelay|float64|Specifies the trigger delay time, in seconds. |
|enableTrigger|int32|Specifies whether to enable the trigger. |
## **Return Value**

|Name|Type|Description|
| :- | :- | :- |
|status|int32|Returns the status code of this operation. The status code either indicates success or describes an error or warning condition. Examine the status code from each call to an RFmx function to determine if an error has occurred.<br><br>To obtain a text description of the status code and additional information about the error condition, call the RFmxSpecAn_GetError function.<br><br>The general meaning of the status code is as follows:|

|**Value**|**Meaning**|
| :-: | :-: |
|0|Success|
|Positive Values|Warnings|
|Negative Values|Errors|

| :- | :- | :- |

# **RFmxSpecAn\_CfgDigitalEdgeTrigger**
int32 \_\_stdcall RFmxSpecAn\_CfgDigitalEdgeTrigger (niRFmxInstrHandle instrumentHandle, char selectorString[], char digitalEdgeSource[], int32 digitalEdge, float64 triggerDelay, int32 enableTrigger);
## **Purpose**
Configures the device to wait for a digital edge trigger and then marks a reference point within the record.
Spectral measurements are sometimes implemented with multiple acquisitions and therefore will require that digital triggers are sent for each acquisition. Multiple factors, including the desired span versus the realtime bandwidth of the hardware, affect the number of acquisitions. RFmx recommends repeating the generation until the measurement is completed in order to ensure that all the acquisitions are triggered. 
## **Parameters**

|*Input*|||
| :- | :- | :- |
|Name|Type|Description|
|instrumentHandle|niRFmxInstrHandle|Identifies the RFmx session. You can obtain this parameter from the RFmxSpecAn_Initialize function.|
|selectorString|char[]|Comprises the signal name. If you do not specify the signal name, the default signal instance is used.<br><br>Example:<br><br>""<br><br>"signal::sig1"<br><br>You can use the RFmxSpecAn_BuildSignalString.|
|digitalEdgeSource|char[]|Specifies the source terminal for the digital edge trigger. The default of this attribute is hardware dependent.|

|RFMXSPECAN\_VAL\_PFI0\_STR (PFI0) |The trigger is received on PFI 0.|
| :- | :- |
|RFMXSPECAN\_VAL\_PFI1\_STR (PFI1) |The trigger is received on PFI 1.|
|RFMXSPECAN\_VAL\_PXI\_TRIG0\_STR (PXI\_Trig0) |The trigger is received on PXI trigger line 0.|
|RFMXSPECAN\_VAL\_PXI\_TRIG1\_STR (PXI\_Trig1) |The trigger is received on PXI trigger line 1.|
|RFMXSPECAN\_VAL\_PXI\_TRIG2\_STR (PXI\_Trig2) |The trigger is received on PXI trigger line 2.|
|RFMXSPECAN\_VAL\_PXI\_TRIG3\_STR (PXI\_Trig3) |The trigger is received on PXI trigger line 3.|
|RFMXSPECAN\_VAL\_PXI\_TRIG4\_STR (PXI\_Trig4) |The trigger is received on PXI trigger line 4.|
|RFMXSPECAN\_VAL\_PXI\_TRIG5\_STR (PXI\_Trig5) |The trigger is received on PXI trigger line 5.|
|RFMXSPECAN\_VAL\_PXI\_TRIG6\_STR (PXI\_Trig6) |The trigger is received on PXI trigger line 6.|
|RFMXSPECAN\_VAL\_PXI\_TRIG7\_STR (PXI\_Trig7) |The trigger is received on PXI trigger line 7.|
|RFMXSPECAN\_VAL\_PXI\_STAR\_STR (PXI\_STAR) |The trigger is received on the PXI star trigger line.|
|RFMXSPECAN\_VAL\_PXIE\_DSTARB\_STR (PXIe\_DStarB) |The trigger is received on the PXIe DStar B trigger line. |
|RFMXSPECAN\_VAL\_TIMER\_EVENT\_STR (TimerEvent) |The trigger is received from the timer event. |

| :- | :- | :- |
|digitalEdge|int32|Specifies the trigger edge to detect. |

|RFMXSPECAN\_VAL\_DIGITAL\_EDGE\_RISING\_EDGE (0) |The trigger asserts on the rising edge of the signal.|
| :- | :- |
|RFMXSPECAN\_VAL\_DIGITAL\_EDGE\_FALLING\_EDGE (1) |The trigger asserts on the falling edge of the signal.|

| :- | :- | :- |
|triggerDelay|float64|Specifies the trigger delay time, in seconds. |
|enableTrigger|int32|Specifies whether to enable the trigger. |
## **Return Value**

|Name|Type|Description|
| :- | :- | :- |
|status|int32|Returns the status code of this operation. The status code either indicates success or describes an error or warning condition. Examine the status code from each call to an RFmx function to determine if an error has occurred.<br><br>To obtain a text description of the status code and additional information about the error condition, call the RFmxSpecAn_GetError function.<br><br>The general meaning of the status code is as follows:|

|**Value**|**Meaning**|
| :-: | :-: |
|0|Success|
|Positive Values|Warnings|
|Negative Values|Errors|

| :- | :- | :- |

# **RFmxSpecAn\_DisableTrigger**
int32 \_\_stdcall RFmxSpecAn\_DisableTrigger (niRFmxInstrHandle instrumentHandle, char selectorString[]); 
## **Purpose**
Configures the device to not wait for a trigger to mark a reference point within a record. This function defines the signal triggering as immediate.
## **Parameters**

|*Input*|||
| :- | :- | :- |
|Name|Type|Description|
|instrumentHandle|niRFmxInstrHandle|Identifies the RFmx session. You can obtain this parameter from the RFmxSpecAn_Initialize function.|
|selectorString|char[]|Comprises the signal name. If you do not specify the signal name, the default signal instance is used.<br><br>Example:<br><br>""<br><br>"signal::sig1"<br><br>You can use the RFmxSpecAn_BuildSignalString.|
## **Return Value**

|Name|Type|Description|
| :- | :- | :- |
|status|int32|Returns the status code of this operation. The status code either indicates success or describes an error or warning condition. Examine the status code from each call to an RFmx function to determine if an error has occurred.<br><br>To obtain a text description of the status code and additional information about the error condition, call the RFmxSpecAn_GetError function.<br><br>The general meaning of the status code is as follows:|

|**Value**|**Meaning**|
| :-: | :-: |
|0|Success|
|Positive Values|Warnings|
|Negative Values|Errors|

| :- | :- | :- |

# **RFmxSpecAn\_SendSoftwareEdgeTrigger**
int32 \_\_stdcall RFmxSpecAn\_SendSoftwareEdgeTrigger (niRFmxInstrHandle instrumentHandle); 
## **Purpose**
Sends a trigger to the device when you use the RFmxSpecAn Trigger functions to choose a software version of a trigger, and the device is waiting for the trigger to be sent. You can also use this function to override a hardware trigger.

This function returns an error in the following situations:

- You configure an invalid trigger.
- You have not previously called the RFmxSpecAn_Initiate function.
## **Parameters**

|*Input*|||
| :- | :- | :- |
|Name|Type|Description|
|instrumentHandle|niRFmxInstrHandle|Identifies the RFmx session. You can obtain this parameter from the RFmxSpecAn_Initialize function.|
## **Return Value**

|Name|Type|Description|
| :- | :- | :- |
|status|int32|Returns the status code of this operation. The status code either indicates success or describes an error or warning condition. Examine the status code from each call to an RFmx function to determine if an error has occurred.<br><br>To obtain a text description of the status code and additional information about the error condition, call the RFmxSpecAn_GetError function.<br><br>The general meaning of the status code is as follows:|

|**Value**|**Meaning**|
| :-: | :-: |
|0|Success|
|Positive Values|Warnings|
|Negative Values|Errors|

| :- | :- | :- |

# **RFmxSpecAn\_CfgFrequencyReference**
int32 \_\_stdcall RFmxSpecAn\_CfgFrequencyReference (niRFmxInstrHandle instrumentHandle, char channelName[], char frequencyReferenceSource[], float64 frequencyReferenceFrequency); 
## **Purpose**
Configures the Reference Clock and the frequency reference source.

This function is a wrapper over the RFmx Instruments API, and calls the RFmxInstr_CfgFrequencyReference function.
## **Parameters**

|*Input*|||
| :- | :- | :- |
|Name|Type|Description|
|instrumentHandle|niRFmxInstrHandle|Identifies the RFmx session. You can obtain this parameter from the RFmxSpecAn_Initialize function.|
|channelName|char[]|Set this parameter to "" (empty string) or NULL.|
|frequencyReferenceSource|char[]|Specifies the frequency reference source.|

|RFMXSPECAN\_VAL\_ONBOARD\_CLOCK\_STR ("Onboard Clock")|PXIe-5663/5663E: The RFmx driver locks the PXIe-5663/5663E to the PXIe-5652 LO source onboard clock. Connect the REF OUT2 connector (if it exists) on the PXIe-5652 to the PXIe-5622 CLK IN terminal. On versions of the PXIe-5663/5663E that lack a REF OUT2 connector on the PXIe-5652, connect the REF IN/OUT connector on the PXIe-5652 to the PXIe-5622 CLK IN terminal.<br><br>PXIe-5665: The RFmx driver locks the PXIe-5665 to the PXIe-5653 LO source onboard clock. Connect the 100 MHz REF OUT terminal on the PXIe-5653 to the PXIe-5622 CLK IN terminal.<br><br>PXIe-5644R/5645R/5646R, PXIe-5840: The RFmx driver locks the device to its onboard clock. |
| :- | :- |
|RFMXSPECAN\_VAL\_REF\_IN\_STR ("RefIn")|PXIe-5663/5663E: Connect the external signal to the PXIe-5652 REF IN/OUT connector. Connect the REF OUT2 connector (if it exists) on the PXIe-5652 to the PXIe-5622 CLK IN terminal.<br><br>PXIe-5665: Connect the external signal to the PXIe-5653 REF IN connector. Connect the 100 MHz REF OUT terminal on the PXIe-5653 to the PXIe-5622 CLK IN connector. If your external clock signal frequency is set to a frequency other than 10 MHz, set the **frequencyReferenceFrequency** parameter according to the frequency of your external clock signal.<br><br>PXIe-5644R/5645R/5646R, PXIe-5840: The RFmx driver locks the device to the signal at the external REF IN connector. |
|RFMXSPECAN\_VAL\_PXI\_CLK\_STR ("PXI\_Clk")|PXIe-5644R/5645R/5646R, PXIe-5663/5663E/5665, PXIe-5840: The RFmx driver locks the PXIe-5644R/5645R/5646R, PXIe-5663/5663E/5665 to the PXI backplane clock. |
|RFMXSPECAN\_VAL\_CLK\_IN\_STR ("ClkIn")|PXIe-5663/5663E: The RFmx driver locks the PXIe-5663/5663E to an external 10 MHz signal. Connect the external signal to the PXIe-5622 CLK IN connector, and connect the PXIe-5622 CLK OUT connector to the FREQ REF IN connector on the PXIe-5652.<br><br>PXIe-5665: The RFmx driver locks the PXIe-5665 to an external 100 MHz signal. Connect the external signal to the PXIe-5622 CLK IN connector, and connect the PXIe-5622 CLK OUT connector to the REF IN connector on the PXIe-5653. Set the **frequencyReferenceFrequency** parameter to 100 MHz.<br><br>PXIe-5644R/5645R/5646R, PXIe-5840: This configuration does not apply to the PXIe-5644R/5645R/5646R. |

| :- | :- | :- |
|frequencyReferenceFrequency|float64|Specifies the Reference Clock rate, in Hz, when the **frequencyReferenceSource** parameter is set to RFMXSPECAN\_VAL\_CLK\_IN\_STR or RFMXSPECAN\_VAL\_REF\_IN\_STR.|
## **Return Value**

|Name|Type|Description|
| :- | :- | :- |
|status|int32|Returns the status code of this operation. The status code either indicates success or describes an error or warning condition. Examine the status code from each call to an RFmx function to determine if an error has occurred.<br><br>To obtain a text description of the status code and additional information about the error condition, call the RFmxSpecAn_GetError function.<br><br>The general meaning of the status code is as follows:|

|**Value**|**Meaning**|
| :-: | :-: |
|0|Success|
|Positive Values|Warnings|
|Negative Values|Errors|

| :- | :- | :- |

# **RFmxSpecAn\_CfgRFAttenuation**
int32 \_\_stdcall RFmxSpecAn\_CfgRFAttenuation (niRFmxInstrHandle instrumentHandle, char channelName[], int32 RFAttenuationAuto, float64 RFAttenuationValue);
## **Purpose**
Configures the nominal attenuation and the RFmx driver setting.

This function is a wrapper over the RFmx Instruments API, and calls the RFmxInstr_CfgRFAttenuation function.
## **Parameters**

|*Input*|||
| :- | :- | :- |
|Name|Type|Description|
|instrumentHandle|niRFmxInstrHandle|Identifies the RFmx session. You can obtain this parameter from the RFmxSpecAn_Initialize function.|
|channelName|char[]|Set this parameter to "" (empty string) or NULL.|
|RFAttenuationAuto|int32|Specifies whether the RFmx driver computes the RF attenuation.|

|RFMXSPECAN\_VAL\_RF\_ATTENUATION\_AUTO\_FALSE (0)|Specifies that the RFmx driver uses the value configured using the **rfAttenuationValue** parameter. |
| :- | :- |
|RFMXSPECAN\_VAL\_RF\_ATTENUATION\_AUTO\_TRUE (1)|Specifies that the RFmx driver computes the RF attenuation automatically. |

| :- | :- | :- |
|RFAttenuationValue|float64|Specifies the nominal attenuation setting, in dB, for all attenuators before the first mixer in the RF signal chain when the **rfAttenuationAuto** parameter is set to RFMXSPECAN\_VAL\_RF\_ATTENUATION\_AUTO\_FALSE.|
## **Return Value**

|Name|Type|Description|
| :- | :- | :- |
|status|int32|Returns the status code of this operation. The status code either indicates success or describes an error or warning condition. Examine the status code from each call to an RFmx function to determine if an error has occurred.<br><br>To obtain a text description of the status code and additional information about the error condition, call the RFmxSpecAn_GetError function.<br><br>The general meaning of the status code is as follows:|

|**Value**|**Meaning**|
| :-: | :-: |
|0|Success|
|Positive Values|Warnings|
|Negative Values|Errors|

| :- | :- | :- |

# **RFmxSpecAn\_CfgMechanicalAttenuation**
int32 \_\_stdcall RFmxSpecAn\_CfgMechanicalAttenuation (niRFmxInstrHandle instrumentHandle, char channelName[], int32 mechanicalAttenuationAuto, float64 mechanicalAttenuationValue); 
## **Purpose**
Configures the mechanical attenuation and the RFmx driver attenuation hardware settings.

This function is a wrapper over the RFmx Instruments API, and calls the RFmxInstr_CfgMechanicalAttenuation function.
## **Parameters**

|*Input*|||
| :- | :- | :- |
|Name|Type|Description|
|instrumentHandle|niRFmxInstrHandle|Identifies the RFmx session. You can obtain this parameter from the RFmxSpecAn_Initialize function.|
|channelName|char[]|Set this parameter to "" (empty string) or NULL.|
|mechanicalAttenuationAuto|int32|Specifies whether the RFmx driver automatically chooses an attenuation setting based on the hardware settings.|

|RFMXSPECAN\_VAL\_MECHANICAL\_ATTENUATION\_AUTO\_FALSE (0)|Specifies that the RFmx driver uses the value configured in the **mechanicalAttenuationValue** parameter. |
| :- | :- |
|RFMXSPECAN\_VAL\_MECHANICAL\_ATTENUATION\_AUTO\_TRUE (1)|Specifies that the measurement computes the mechanical attenuation. |

| :- | :- | :- |
|mechanicalAttenuationValue|float64|Specifies the level of mechanical attenuation, in dB, for the RF path when the **mechanicalAttenuationAuto** is set to RFMXSPECAN\_VAL\_MECHANICAL\_ATTENUATION\_AUTO\_FALSE.|
## **Return Value**

|Name|Type|Description|
| :- | :- | :- |
|status|int32|Returns the status code of this operation. The status code either indicates success or describes an error or warning condition. Examine the status code from each call to an RFmx function to determine if an error has occurred.<br><br>To obtain a text description of the status code and additional information about the error condition, call the RFmxSpecAn_GetError function.<br><br>The general meaning of the status code is as follows:|

|**Value**|**Meaning**|
| :-: | :-: |
|0|Success|
|Positive Values|Warnings|
|Negative Values|Errors|

# CCDF Configure

# **RFmxSpecAn\_CCDFCfgMeasurementInterval**
int32 \_\_stdcall RFmxSpecAn\_CCDFCfgMeasurementInterval (niRFmxInstrHandle instrumentHandle, char selectorString[], float64 measurementInterval); 
## **Purpose**
Configures the acquisition time, in seconds, for the complementary cumulative distribution function (CCDF) measurement.
## **Parameters**

|*Input*|||
| :- | :- | :- |
|Name|Type|Description|
|instrumentHandle|niRFmxInstrHandle|Identifies the RFmx session. You can obtain this parameter from the RFmxSpecAn_Initialize function.|
|selectorString|char[]|Comprises the signal name. If you do not specify the signal name, the default signal instance is used.<br><br>Example:<br><br>""<br><br>"signal::sig1"<br><br>You can use the RFmxSpecAn_BuildSignalString.|
|measurementInterval|float64|Specifies the acquisition time, in seconds, for the measurement. |
## **Return Value**

|Name|Type|Description|
| :- | :- | :- |
|status|int32|Returns the status code of this operation. The status code either indicates success or describes an error or warning condition. Examine the status code from each call to an RFmx function to determine if an error has occurred.<br><br>To obtain a text description of the status code and additional information about the error condition, call the RFmxSpecAn_GetError function.<br><br>The general meaning of the status code is as follows:|

|**Value**|**Meaning**|
| :-: | :-: |
|0|Success|
|Positive Values|Warnings|
|Negative Values|Errors|

| :- | :- | :- |

# **RFmxSpecAn\_CCDFCfgRBWFilter**
int32 \_\_stdcall RFmxSpecAn\_CCDFCfgRBWFilter (niRFmxInstrHandle instrumentHandle, char selectorString[], float64 RBW, int32 RBWFilterType, float64 RRCAlpha); 
## **Purpose**
Configures the resolution bandwidth (RBW) filter to measure the power statistics of the signal as seen through this filter.
## **Parameters**

|*Input*|||
| :- | :- | :- |
|Name|Type|Description|
|instrumentHandle|niRFmxInstrHandle|Identifies the RFmx session. You can obtain this parameter from the RFmxSpecAn_Initialize function.|
|selectorString|char[]|Comprises the signal name. If you do not specify the signal name, the default signal instance is used.<br><br>Example:<br><br>""<br><br>"signal::sig1"<br><br>You can use the RFmxSpecAn_BuildSignalString.|
|RBW|float64|Specifies the bandwidth, in Hz, of the RBW filter used to measure the signal.|
|RBWFilterType|int32|Specifies the shape of the digital RBW filter. |

|RFMXSPECAN\_VAL\_CCDF\_RBW\_FILTER\_TYPE\_NONE (5)|The measurement does not use any RBW filtering. |
| :- | :- |
|RFMXSPECAN\_VAL\_CCDF\_RBW\_FILTER\_TYPE\_GAUSSIAN (1)|The RBW filter has a Gaussian response. |
|RFMXSPECAN\_VAL\_CCDF\_RBW\_FILTER\_TYPE\_FLAT (2)|The RBW filter has a flat response. |
|RFMXSPECAN\_VAL\_CCDF\_RBW\_FILTER\_TYPE\_SYNCH\_TUNED\_4 (3)|The RBW filter has a response of a 4-pole synchronously-tuned filter. |
|RFMXSPECAN\_VAL\_CCDF\_RBW\_FILTER\_TYPE\_SYNCH\_TUNED\_5 (4)|The RBW filter has a response of a 5-pole synchronously-tuned filter. |
|RFMXSPECAN\_VAL\_CCDF\_RBW\_FILTER\_TYPE\_RRC (6)|The RRC filter with the roll-off specified by the **RRCAlpha** parameter is used as the RBW filter. |

| :- | :- | :- |
|RRCAlpha|float64|Specifies the roll-off factor for the root-raised-cosine (RRC) filter. |
## **Return Value**

|Name|Type|Description|
| :- | :- | :- |
|status|int32|Returns the status code of this operation. The status code either indicates success or describes an error or warning condition. Examine the status code from each call to an RFmx function to determine if an error has occurred.<br><br>To obtain a text description of the status code and additional information about the error condition, call the RFmxSpecAn_GetError function.<br><br>The general meaning of the status code is as follows:|

|**Value**|**Meaning**|
| :-: | :-: |
|0|Success|
|Positive Values|Warnings|
|Negative Values|Errors|

| :- | :- | :- |

# **RFmxSpecAn\_CCDFCfgNumberOfRecords**
int32 \_\_stdcall RFmxSpecAn\_CCDFCfgNumberOfRecords (niRFmxInstrHandle instrumentHandle, char selectorString[], int32 numberOfRecords); 
## **Purpose**
Configures the number of acquisitions used for the complementary cumulative distribution function (CCDF) measurement.
## **Parameters**

|*Input*|||
| :- | :- | :- |
|Name|Type|Description|
|instrumentHandle|niRFmxInstrHandle|Identifies the RFmx session. You can obtain this parameter from the RFmxSpecAn_Initialize function.|
|selectorString|char[]|Comprises the signal name. If you do not specify the signal name, the default signal instance is used.<br><br>Example:<br><br>""<br><br>"signal::sig1"<br><br>You can use the RFmxSpecAn_BuildSignalString.|
|numberOfRecords|int32|Specifies the number of acquisitions used for the CCDF measurement.|
## **Return Value**

|Name|Type|Description|
| :- | :- | :- |
|status|int32|Returns the status code of this operation. The status code either indicates success or describes an error or warning condition. Examine the status code from each call to an RFmx function to determine if an error has occurred.<br><br>To obtain a text description of the status code and additional information about the error condition, call the RFmxSpecAn_GetError function.<br><br>The general meaning of the status code is as follows:|

|**Value**|**Meaning**|
| :-: | :-: |
|0|Success|
|Positive Values|Warnings|
|Negative Values|Errors|

| :- | :- | :- |

# **RFmxSpecAn\_CCDFCfgThreshold**
int32 \_\_stdcall RFmxSpecAn\_CCDFCfgThreshold (niRFmxInstrHandle instrumentHandle, char selectorString[], int32 thresholdEnabled, float64 thresholdLevel, int32 thresholdType); 
## **Purpose**
Configures the threshold level for the samples that need to be considered for the complementary cumulative distribution function (CCDF) measurement. Enable the threshold when analyzing burst signals or signals with dead time.
## **Parameters**

|*Input*|||
| :- | :- | :- |
|Name|Type|Description|
|instrumentHandle|niRFmxInstrHandle|Identifies the RFmx session. You can obtain this parameter from the RFmxSpecAn_Initialize function.|
|selectorString|char[]|Comprises the signal name. If you do not specify the signal name, the default signal instance is used.<br><br>Example:<br><br>""<br><br>"signal::sig1"<br><br>You can use the RFmxSpecAn_BuildSignalString.|
|thresholdEnabled|int32|Specifies whether to enable thresholding of the acquired samples to be used for the measurement. |

|RFMXSPECAN\_VAL\_CCDF\_THRESHOLD\_ENABLED\_FALSE (0)|All samples are considered for the measurement. |
| :- | :- |
|RFMXSPECAN\_VAL\_CCDF\_THRESHOLD\_ENABLED\_TRUE (1)|The samples above the threshold level specified in the **thresholdLevel** parameter are considered for the measurement. |

| :- | :- | :- |
|thresholdLevel|float64|Specifies either the relative or absolute threshold power level based on the value of the **thresholdType** parameter. |
|thresholdType|int32|Specifies the reference for the power level used for thresholding. |

|RFMXSPECAN\_VAL\_CCDF\_THRESHOLD\_TYPE\_RELATIVE (0)|The threshold is relative to the peak power, in dB, of the acquired samples. |
| :- | :- |
|RFMXSPECAN\_VAL\_CCDF\_THRESHOLD\_TYPE\_ABSOLUTE (1)|The threshold is the absolute power, in dBm. |

| :- | :- | :- |
## **Return Value**

|Name|Type|Description|
| :- | :- | :- |
|status|int32|Returns the status code of this operation. The status code either indicates success or describes an error or warning condition. Examine the status code from each call to an RFmx function to determine if an error has occurred.<br><br>To obtain a text description of the status code and additional information about the error condition, call the RFmxSpecAn_GetError function.<br><br>The general meaning of the status code is as follows:|

|**Value**|**Meaning**|
| :-: | :-: |
|0|Success|
|Positive Values|Warnings|
|Negative Values|Errors|

| :- | :- | :- |

# CHP Configure

# **RFmxSpecAn\_CHPCfgSpan**
int32 \_\_stdcall RFmxSpecAn\_CHPCfgSpan (niRFmxInstrHandle instrumentHandle, char selectorString[], float64 span); 
## **Purpose**
Configures the frequency range, in Hz, around the center frequency, to acquire for the CHP measurement.
## **Parameters**

|*Input*|||
| :- | :- | :- |
|Name|Type|Description|
|instrumentHandle|niRFmxInstrHandle|Identifies the RFmx session. You can obtain this parameter from the RFmxSpecAn_Initialize function.|
|selectorString|char[]|Comprises the signal name. If you do not specify the signal name, the default signal instance is used.<br><br>Example:<br><br>""<br><br>"signal::sig1"<br><br>You can use the RFmxSpecAn_BuildSignalString.|
|span|float64|Specifies the frequency range, in Hz, around the center frequency, to acquire for the measurement. |
## **Return Value**

|Name|Type|Description|
| :- | :- | :- |
|status|int32|Returns the status code of this operation. The status code either indicates success or describes an error or warning condition. Examine the status code from each call to an RFmx function to determine if an error has occurred.<br><br>To obtain a text description of the status code and additional information about the error condition, call the RFmxSpecAn_GetError function.<br><br>The general meaning of the status code is as follows:|

|**Value**|**Meaning**|
| :-: | :-: |
|0|Success|
|Positive Values|Warnings|
|Negative Values|Errors|

| :- | :- | :- |

# **RFmxSpecAn\_CHPCfgIntegrationBandwidth**
int32 \_\_stdcall RFmxSpecAn\_CHPCfgIntegrationBandwidth (niRFmxInstrHandle instrumentHandle, char selectorString[], float64 integrationBandwidth); 
## **Purpose**
Configures the frequency range, in Hz, over which the measurement integrates the power. 

Use "carrier<*n*>" as the selector string to configure this function.
## **Parameters**

|*Input*|||
| :- | :- | :- |
|Name|Type|Description|
|instrumentHandle|niRFmxInstrHandle|Identifies the RFmx session. You can obtain this parameter from the RFmxSpecAn_Initialize function.|
|selectorString|char[]|Comprises the signal name and carrier number. If you do not specify the signal name, the default signal instance is used.<br><br>Example:<br><br>"carrier0"<br><br>"signal::sig1/carrier0"<br><br>You can use the RFmxSpecAn_BuildCarrierString2. |
|integrationBandwidth|float64|Specifies the frequency range, in Hz, over which the measurement integrates the carrier power.|
## **Return Value**

|Name|Type|Description|
| :- | :- | :- |
|status|int32|Returns the status code of this operation. The status code either indicates success or describes an error or warning condition. Examine the status code from each call to an RFmx function to determine if an error has occurred.<br><br>To obtain a text description of the status code and additional information about the error condition, call the RFmxSpecAn_GetError function.<br><br>The general meaning of the status code is as follows:|

|**Value**|**Meaning**|
| :-: | :-: |
|0|Success|
|Positive Values|Warnings|
|Negative Values|Errors|

| :- | :- | :- |

# **RFmxSpecAn\_CHPCfgRRCFilter**
int32 \_\_stdcall RFmxSpecAn\_CHPCfgRRCFilter (niRFmxInstrHandle instrumentHandle, char selectorString[], int32 RRCFilterEnabled, float64 RRCAlpha); 
## **Purpose**
Configures the root raised cosine (RRC) filter to apply on the channel before measuring the channel power.

Use "carrier<*n*>" as the selector string to configure this function.
## **Parameters**

|*Input*|||
| :- | :- | :- |
|Name|Type|Description|
|instrumentHandle|niRFmxInstrHandle|Identifies the RFmx session. You can obtain this parameter from the RFmxSpecAn_Initialize function.|
|selectorString|char[]|Comprises the signal name and carrier number. If you do not specify the signal name, the default signal instance is used. <br><br>Example:<br><br>"carrier0"<br><br>"signal::sig1/carrier0"<br><br>You can use the RFmxSpecAn_BuildCarrierString2. |
|RRCFilterEnabled|int32|Specifies whether to apply the root-raised-cosine (RRC) filter on the acquired carrier channel before measuring the carrier channel power. |

|RFMXSPECAN\_VAL\_CHP\_RRC\_FILTER\_ENABLED\_FALSE (0)|The measurement measures the channel power directly on the acquired channel. |
| :- | :- |
|RFMXSPECAN\_VAL\_CHP\_RRC\_FILTER\_ENABLED\_TRUE (1)|The measurement applies the RRC filter on the acquired channel before measuring the channel power. |

| :- | :- | :- |
|RRCAlpha|float64|Specifies the roll-off factor for the root-raised-cosine (RRC) filter. |
## **Return Value**

|Name|Type|Description|
| :- | :- | :- |
|status|int32|Returns the status code of this operation. The status code either indicates success or describes an error or warning condition. Examine the status code from each call to an RFmx function to determine if an error has occurred.<br><br>To obtain a text description of the status code and additional information about the error condition, call the RFmxSpecAn_GetError function.<br><br>The general meaning of the status code is as follows:|

|**Value**|**Meaning**|
| :-: | :-: |
|0|Success|
|Positive Values|Warnings|
|Negative Values|Errors|

| :- | :- | :- |

# **RFmxSpecAn\_CHPCfgNumberOfCarriers**
int32 \_\_stdcall RFmxSpecAn\_CHPCfgNumberOfCarriers (niRFmxInstrHandle instrumentHandle, char selectorString[], int32 numberOfCarriers); 
## **Purpose**
Configures the number of carriers for a channel power (CHP) measurement.
## **Parameters**

|*Input*|||
| :- | :- | :- |
|Name|Type|Description|
|instrumentHandle|niRFmxInstrHandle|Identifies the RFmx session. You can obtain this parameter from the RFmxSpecAn_Initialize function.|
|selectorString|char[]|Comprises the signal name. If you do not specify the signal name, the default signal instance is used.<br><br>Example:<br><br>""<br><br>"signal::sig1"<br><br>You can use the RFmxSpecAn_BuildSignalString.|
|numberOfCarriers|int32|Specifies the number of carriers. |
## **Return Value**

|Name|Type|Description|
| :- | :- | :- |
|status|int32|Returns the status code of this operation. The status code either indicates success or describes an error or warning condition. Examine the status code from each call to an RFmx function to determine if an error has occurred.<br><br>To obtain a text description of the status code and additional information about the error condition, call the RFmxSpecAn_GetError function.<br><br>The general meaning of the status code is as follows:|

|**Value**|**Meaning**|
| :-: | :-: |
|0|Success|
|Positive Values|Warnings|
|Negative Values|Errors|

| :- | :- | :- |

# **RFmxSpecAn\_CHPCfgCarrierOffset**
int32 \_\_stdcall RFmxSpecAn\_CHPCfgCarrierOffset (niRFmxInstrHandle instrumentHandle, char selectorString[], float64 carrierFrequency); 
## **Purpose**
Configures the center frequency of the carrier, relative to the RF center frequency.
## **Parameters**

|*Input*|||
| :- | :- | :- |
|Name|Type|Description|
|instrumentHandle|niRFmxInstrHandle|Identifies the RFmx session. You can obtain this parameter from the RFmxSpecAn_Initialize function.|
|selectorString|char[]|Comprises the signal name and carrier number. If you do not specify the signal name, the default signal instance is used. <br><br>Example:<br><br>"carrier0"<br><br>"signal::sig1/carrier0"<br><br>You can use the RFmxSpecAn_BuildCarrierString2.|
|carrierFrequency|float64|Specifies the center frequency, in Hz, of the carrier, relative to the RF center frequency. |
## **Return Value**

|Name|Type|Description|
| :- | :- | :- |
|status|int32|Returns the status code of this operation. The status code either indicates success or describes an error or warning condition. Examine the status code from each call to an RFmx function to determine if an error has occurred.<br><br>To obtain a text description of the status code and additional information about the error condition, call the RFmxSpecAn_GetError function.<br><br>The general meaning of the status code is as follows:|

|**Value**|**Meaning**|
| :-: | :-: |
|0|Success|
|Positive Values|Warnings|
|Negative Values|Errors|

| :- | :- | :- |

# **RFmxSpecAn\_CHPValidateNoiseCalibrationData**
int32 \_\_stdcall RFmxSpecAn\_CHPValidateNoiseCalibrationData (niRFmxInstrHandle instrumentHandle, char selectorString[], int32\* noiseCalibrationDataValid);
## **Purpose**
Indicates whether calibration data is valid for the configuration specified by the signal name in the **selectorString** parameter.
## **Parameters**

|*Input*|||
| :- | :- | :- |
|Name|Type|Description|
|instrumentHandle|niRFmxInstrHandle|Identifies the RFmx session. You can obtain this parameter from the RFmxSpecAn_Initialize function.|
|selectorString|char[]|Comprises the signal name. If you do not specify the signal name, the default signal instance is used.<br><br>Example:<br><br>""<br><br>"signal::sig1"<br><br>You can use the RFmxSpecAn_BuildSignalString.|
|*Output*|||
|Name|Type|Description|
|noiseCalibrationDataValid|int32\*|Returns whether the calibration data is valid.|
## **Return Value**

|Name|Type|Description|
| :- | :- | :- |
|status|int32|Returns the status code of this operation. The status code either indicates success or describes an error or warning condition. Examine the status code from each call to an RFmx function to determine if an error has occurred.<br><br>To obtain a text description of the status code and additional information about the error condition, call the RFmxSpecAn_GetError function.<br><br>The general meaning of the status code is as follows:|

|**Value**|**Meaning**|
| :-: | :-: |
|0|Success|
|Positive Values|Warnings|
|Negative Values|Errors|

| :- | :- | :- |

# **RFmxSpecAn\_CHPCfgRBWFilter**
int32 \_\_stdcall RFmxSpecAn\_CHPCfgRBWFilter (niRFmxInstrHandle instrumentHandle, char selectorString[], int32 RBWAuto, float64 RBW, int32 RBWFilterType); 
## **Purpose**
Configures the resolution bandwidth (RBW) filter.
## **Parameters**

|*Input*|||
| :- | :- | :- |
|Name|Type|Description|
|instrumentHandle|niRFmxInstrHandle|Identifies the RFmx session. You can obtain this parameter from the RFmxSpecAn_Initialize function.|
|selectorString|char[]|Comprises the signal name. If you do not specify the signal name, the default signal instance is used.<br><br>Example:<br><br>""<br><br>"signal::sig1"<br><br>You can use the RFmxSpecAn_BuildSignalString.|
|RBWAuto|int32|Specifies whether the measurement computes the RBW. Refer to the RBW and Sweep Time section in the CHP topic for more information about RBW and sweep time. |

|RFMXSPECAN\_VAL\_CHP\_RBW\_AUTO\_FALSE (0)|The measurement uses the RBW that you specify in the **RBW** parameter. |
| :- | :- |
|RFMXSPECAN\_VAL\_CHP\_RBW\_AUTO\_TRUE (1)|The measurement computes the RBW. |

| :- | :- | :- |
|RBW|float64|Specifies the bandwidth, in Hz, of the RBW filter used to sweep the acquired carrier signal, when you set the **RBWAuto** parameter to RFMXSPECAN\_VAL\_CHP\_RBW\_AUTO\_FALSE. |
|RBWFilterType|int32|Specifies the shape of the digital RBW filter. |

|RFMXSPECAN\_VAL\_CHP\_RBW\_FILTER\_TYPE\_FFT\_BASED (0)|No RBW filtering is performed. |
| :- | :- |
|RFMXSPECAN\_VAL\_CHP\_RBW\_FILTER\_TYPE\_GAUSSIAN (1)|An RBW filter with a Gaussian response is applied. |
|RFMXSPECAN\_VAL\_CHP\_RBW\_FILTER\_TYPE\_FLAT (2)|An RBW filter with a flat response is applied. |
|RFMXSPECAN\_VAL\_CHP\_RBW\_FILTER\_TYPE\_SYNCH\_TUNED\_4 (3)|An RBW filter with a 4-pole synchronously-tuned response is applied.|
|RFMXSPECAN\_VAL\_CHP\_RBW\_FILTER\_TYPE\_SYNCH\_TUNED\_5 (4)|An RBW filter with a 5-pole synchronously-tuned response is applied.|

| :- | :- | :- |
## **Return Value**

|Name|Type|Description|
| :- | :- | :- |
|status|int32|Returns the status code of this operation. The status code either indicates success or describes an error or warning condition. Examine the status code from each call to an RFmx function to determine if an error has occurred.<br><br>To obtain a text description of the status code and additional information about the error condition, call the RFmxSpecAn_GetError function.<br><br>The general meaning of the status code is as follows:|

|**Value**|**Meaning**|
| :-: | :-: |
|0|Success|
|Positive Values|Warnings|
|Negative Values|Errors|

| :- | :- | :- |

# **RFmxSpecAn\_CHPCfgSweepTime**
int32 \_\_stdcall RFmxSpecAn\_CHPCfgSweepTime (niRFmxInstrHandle instrumentHandle, char selectorString[], int32 sweepTimeAuto, float64 sweepTimeInterval); 
## **Purpose**
Configures the sweep time.
## **Parameters**

|*Input*|||
| :- | :- | :- |
|Name|Type|Description|
|instrumentHandle|niRFmxInstrHandle|Identifies the RFmx session. You can obtain this parameter from the RFmxSpecAn_Initialize function.|
|selectorString|char[]|Comprises the signal name. If you do not specify the signal name, the default signal instance is used.<br><br>Example:<br><br>""<br><br>"signal::sig1"<br><br>You can use the RFmxSpecAn_BuildSignalString.|
|sweepTimeAuto|int32|Specifies whether the measurement computes the sweep time. |

|RFMXSPECAN\_VAL\_CHP\_SWEEP\_TIME\_AUTO\_FALSE (0)|The measurement uses the sweep time that you specify in the **sweepTimeInterval** parameter. |
| :- | :- |
|RFMXSPECAN\_VAL\_CHP\_SWEEP\_TIME\_AUTO\_TRUE (1)|The measurement calculates the sweep time based on the value of the RFMXSPECAN_ATTR_CHP_RBW_FILTER_BANDWIDTH attribute. |

| :- | :- | :- |
|sweepTimeInterval|float64|Specifies the sweep time, in seconds, when you set the **sweepTimeAuto** parameter to RFMXSPECAN\_VAL\_CHP\_SWEEP\_TIME\_AUTO\_FALSE. |
## **Return Value**

|Name|Type|Description|
| :- | :- | :- |
|status|int32|Returns the status code of this operation. The status code either indicates success or describes an error or warning condition. Examine the status code from each call to an RFmx function to determine if an error has occurred.<br><br>To obtain a text description of the status code and additional information about the error condition, call the RFmxSpecAn_GetError function.<br><br>The general meaning of the status code is as follows:|

|**Value**|**Meaning**|
| :-: | :-: |
|0|Success|
|Positive Values|Warnings|
|Negative Values|Errors|

| :- | :- | :- |

# **RFmxSpecAn\_CHPCfgAveraging**
int32 \_\_stdcall RFmxSpecAn\_CHPCfgAveraging (niRFmxInstrHandle instrumentHandle, char selectorString[], int32 averagingEnabled, int32 averagingCount, int32 averagingType); 
## **Purpose**
Configures averaging for the channel power (CHP) measurement.
## **Parameters**

|*Input*|||
| :- | :- | :- |
|Name|Type|Description|
|instrumentHandle|niRFmxInstrHandle|Identifies the RFmx session. You can obtain this parameter from the RFmxSpecAn_Initialize function.|
|selectorString|char[]|Comprises the signal name. If you do not specify the signal name, the default signal instance is used.<br><br>Example:<br><br>""<br><br>"signal::sig1"<br><br>You can use the RFmxSpecAn_BuildSignalString.|
|averagingEnabled|int32|Specifies whether to enable averaging for the measurement. |

|RFMXSPECAN\_VAL\_CHP\_AVERAGING\_ENABLED\_FALSE (0)|The measurement is performed on a single acquisition. |
| :- | :- |
|RFMXSPECAN\_VAL\_CHP\_AVERAGING\_ENABLED\_TRUE (1)|The measurement uses the **averagingCount** parameter to calculate the number of acquisitions over which the measurement is averaged. |

| :- | :- | :- |
|averagingCount|int32|Specifies the number of acquisitions used for averaging when you set the **averagingEnabled** parameter to RFMXSPECAN\_VAL\_CHP\_AVERAGING\_ENABLED\_TRUE. |
|averagingType|int32|Specifies the averaging type for averaging multiple spectrum acquisitions. The averaged spectrum is used for the measurement. Refer to the Averaging section of the Spectrum topic for more information about averaging types. |

|RFMXSPECAN\_VAL\_CHP\_AVERAGING\_TYPE\_RMS (0)|The power spectrum is linearly averaged. RMS averaging reduces signal fluctuations but not the noise floor. |
| :- | :- |
|RFMXSPECAN\_VAL\_CHP\_AVERAGING\_TYPE\_LOG (1)|The power spectrum is averaged in a logarithm scale. |
|RFMXSPECAN\_VAL\_CHP\_AVERAGING\_TYPE\_SCALAR (2)|The square root of the power spectrum is averaged. |
|RFMXSPECAN\_VAL\_CHP\_AVERAGING\_TYPE\_MAXIMUM (3)|The peak power in the spectrum at each frequency bin is retained from one acquisition to the next. |
|RFMXSPECAN\_VAL\_CHP\_AVERAGING\_TYPE\_MINIMUM (4)|The least power in the spectrum at each frequency bin is retained from one acquisition to the next. |

| :- | :- | :- |
## **Return Value**

|Name|Type|Description|
| :- | :- | :- |
|status|int32|Returns the status code of this operation. The status code either indicates success or describes an error or warning condition. Examine the status code from each call to an RFmx function to determine if an error has occurred.<br><br>To obtain a text description of the status code and additional information about the error condition, call the RFmxSpecAn_GetError function.<br><br>The general meaning of the status code is as follows:|

|**Value**|**Meaning**|
| :-: | :-: |
|0|Success|
|Positive Values|Warnings|
|Negative Values|Errors|

| :- | :- | :- |

# **RFmxSpecAn\_CHPCfgFFT**
int32 \_\_stdcall RFmxSpecAn\_CHPCfgFFT (niRFmxInstrHandle instrumentHandle, char selectorString[], int32 FFTWindow, float64 FFTPadding); 
## **Purpose**
Configures window and FFT to obtain a spectrum for the channel power (CHP) measurement.
## **Parameters**

|*Input*|||
| :- | :- | :- |
|Name|Type|Description|
|instrumentHandle|niRFmxInstrHandle|Identifies the RFmx session. You can obtain this parameter from the RFmxSpecAn_Initialize function.|
|selectorString|char[]|Comprises the signal name. If you do not specify the signal name, the default signal instance is used.<br><br>Example:<br><br>""<br><br>"signal::sig1"<br><br>You can use the RFmxSpecAn_BuildSignalString.|
|FFTWindow|int32|Specifies the FFT window type to use to reduce spectral leakage. Refer to the Window and FFT section of the Spectrum topic for more information about FFT window types. |

|RFMXSPECAN\_VAL\_CHP\_FFT\_WINDOW\_NONE (0)|Analyzes transients for which duration is shorter than the window length. You can also use this window type to separate two tones with frequencies close to each other but with almost equal amplitudes. |
| :- | :- |
|RFMXSPECAN\_VAL\_CHP\_FFT\_WINDOW\_FLAT\_TOP (1)|Measures single-tone amplitudes accurately. |
|RFMXSPECAN\_VAL\_CHP\_FFT\_WINDOW\_HANNING (2)|Analyzes transients for which duration is longer than the window length. You can also use this window type to provide better frequency resolution for noise measurements. |
|RFMXSPECAN\_VAL\_CHP\_FFT\_WINDOW\_HAMMING (3)|Analyzes closely-spaced sine waves. |
|RFMXSPECAN\_VAL\_CHP\_FFT\_WINDOW\_GAUSSIAN (4)|Provides a good balance of spectral leakage, frequency resolution, and amplitude attenuation. Hence, this windowing is useful for time-frequency analysis. |
|RFMXSPECAN\_VAL\_CHP\_FFT\_WINDOW\_BLACKMAN (5)|Analyzes single tone because it has a low maximum side lobe level and a high side lobe roll-off rate. |
|RFMXSPECAN\_VAL\_CHP\_FFT\_WINDOW\_BLACKMAN\_HARRIS (6)|Useful as a good general purpose window, having side lobe rejection >90dB and having a moderately wide main lobe. |
|RFMXSPECAN\_VAL\_CHP\_FFT\_WINDOW\_KAISER\_BESSEL (7)|Separates two tones with frequencies close to each other but with widely-differing amplitudes. |

| :- | :- | :- |
|FFTPadding|float64|Specifies the factor by which the time-domain waveform is zero-padded before FFT. The FFT size is given by the following formula: waveform size \* padding. This parameter is used only when the acquisition span is less than the device instantaneous bandwidth of the device.|
## **Return Value**

|Name|Type|Description|
| :- | :- | :- |
|status|int32|Returns the status code of this operation. The status code either indicates success or describes an error or warning condition. Examine the status code from each call to an RFmx function to determine if an error has occurred.<br><br>To obtain a text description of the status code and additional information about the error condition, call the RFmxSpecAn_GetError function.<br><br>The general meaning of the status code is as follows:|

|**Value**|**Meaning**|
| :-: | :-: |
|0|Success|
|Positive Values|Warnings|
|Negative Values|Errors|

| :- | :- | :- |

# Fcnt Configure

# **RFmxSpecAn\_FCntCfgMeasurementInterval**
int32 \_\_stdcall RFmxSpecAn\_FCntCfgMeasurementInterval (niRFmxInstrHandle instrumentHandle, char selectorString[], float64 measurementInterval); 
## **Purpose**
Configures the acquisition time, in seconds, for the frequency count (FCnt) measurement.
## **Parameters**

|*Input*|||
| :- | :- | :- |
|Name|Type|Description|
|instrumentHandle|niRFmxInstrHandle|Identifies the RFmx session. You can obtain this parameter from the RFmxSpecAn_Initialize function.|
|selectorString|char[]|Comprises the signal name. If you do not specify the signal name, the default signal instance is used.<br><br>Example:<br><br>""<br><br>"signal::sig1"<br><br>You can use the RFmxSpecAn_BuildSignalString.|
|measurementInterval|float64|Specifies the acquisition time, in seconds, for the measurement. |
## **Return Value**

|Name|Type|Description|
| :- | :- | :- |
|status|int32|Returns the status code of this operation. The status code either indicates success or describes an error or warning condition. Examine the status code from each call to an RFmx function to determine if an error has occurred.<br><br>To obtain a text description of the status code and additional information about the error condition, call the RFmxSpecAn_GetError function.<br><br>The general meaning of the status code is as follows:|

|**Value**|**Meaning**|
| :-: | :-: |
|0|Success|
|Positive Values|Warnings|
|Negative Values|Errors|

| :- | :- | :- |

# **RFmxSpecAn\_FCntCfgRBWFilter**
int32 \_\_stdcall RFmxSpecAn\_FCntCfgRBWFilter (niRFmxInstrHandle instrumentHandle, char selectorString[], float64 RBW, int32 RBWFilterType, float64 RRCAlpha); 
## **Purpose**
Configures the resolution bandwidth (RBW) filter to be applied before measuring the frequency.
## **Parameters**

|*Input*|||
| :- | :- | :- |
|Name|Type|Description|
|instrumentHandle|niRFmxInstrHandle|Identifies the RFmx session. You can obtain this parameter from the RFmxSpecAn_Initialize function.|
|selectorString|char[]|Comprises the signal name. If you do not specify the signal name, the default signal instance is used.<br><br>Example:<br><br>""<br><br>"signal::sig1"<br><br>You can use the RFmxSpecAn_BuildSignalString.|
|RBW|float64|Specifies the bandwidth, in Hz, of the RBW filter used to measure the signal.|
|RBWFilterType|int32|Specifies the shape of the digital RBW filter.|

|RFMXSPECAN\_VAL\_FCNT\_RBW\_FILTER\_TYPE\_NONE (5)|The measurement does not use any RBW filtering. |
| :- | :- |
|RFMXSPECAN\_VAL\_FCNT\_RBW\_FILTER\_TYPE\_GAUSSIAN (1)|The RBW filter has a Gaussian response. |
|RFMXSPECAN\_VAL\_FCNT\_RBW\_FILTER\_TYPE\_FLAT (2)|The RBW filter has a flat response. |
|RFMXSPECAN\_VAL\_FCNT\_RBW\_FILTER\_TYPE\_SYNCH\_TUNED\_4 (3)|The RBW filter has a response of a 4-pole synchronously-tuned filter. |
|RFMXSPECAN\_VAL\_FCNT\_RBW\_FILTER\_TYPE\_SYNCH\_TUNED\_5 (4)|The RBW filter has a response of a 5-pole synchronously-tuned filter. |
|RFMXSPECAN\_VAL\_FCNT\_RBW\_FILTER\_TYPE\_RRC (6)|The RRC filter with the roll-off specified by **RRCAlpha** parameter is used as the RBW filter. |

| :- | :- | :- |
|RRCAlpha|float64|Specifies the roll-off factor for the root-raised-cosine (RRC) filter. |
## **Return Value**

|Name|Type|Description|
| :- | :- | :- |
|status|int32|Returns the status code of this operation. The status code either indicates success or describes an error or warning condition. Examine the status code from each call to an RFmx function to determine if an error has occurred.<br><br>To obtain a text description of the status code and additional information about the error condition, call the RFmxSpecAn_GetError function.<br><br>The general meaning of the status code is as follows:|

|**Value**|**Meaning**|
| :-: | :-: |
|0|Success|
|Positive Values|Warnings|
|Negative Values|Errors|

| :- | :- | :- |

# **RFmxSpecAn\_FCntCfgThreshold**
int32 \_\_stdcall RFmxSpecAn\_FCntCfgThreshold (niRFmxInstrHandle instrumentHandle, char selectorString[], int32 thresholdEnabled, float64 thresholdLevel, int32 thresholdType); 
## **Purpose**
Configures the threshold level for the samples that need to be considered for the frequency count (FCnt) measurement. Enable the threshold when analyzing burst signals or signals with dead time.
## **Parameters**

|*Input*|||
| :- | :- | :- |
|Name|Type|Description|
|instrumentHandle|niRFmxInstrHandle|Identifies the RFmx session. You can obtain this parameter from the RFmxSpecAn_Initialize function.|
|selectorString|char[]|Comprises the signal name. If you do not specify the signal name, the default signal instance is used.<br><br>Example:<br><br>""<br><br>"signal::sig1"<br><br>You can use the RFmxSpecAn_BuildSignalString.|
|thresholdEnabled|int32|Specifies whether to enable thresholding of the acquired samples to be used for the measurement.|

|RFMXSPECAN\_VAL\_FCNT\_THRESHOLD\_ENABLED\_FALSE (0)|All samples are considered for the measurement. |
| :- | :- |
|RFMXSPECAN\_VAL\_FCNT\_THRESHOLD\_ENABLED\_TRUE (1)|The samples above the threshold level specified in the **thresholdLevel** parameter are considered for the measurement. |

| :- | :- | :- |
|thresholdLevel|float64|Specifies either the relative or absolute threshold power level based on the value of the **thresholdType** parameter. |
|thresholdType|int32|Specifies the reference for the power level used for thresholding. |

|RFMXSPECAN\_VAL\_FCNT\_THRESHOLD\_TYPE\_RELATIVE (0)|The threshold is relative to the peak power, in dB, of the acquired samples. |
| :- | :- |
|RFMXSPECAN\_VAL\_FCNT\_THRESHOLD\_TYPE\_ABSOLUTE (1)|The threshold is the absolute power, in dBm. |

| :- | :- | :- |
## **Return Value**

|Name|Type|Description|
| :- | :- | :- |
|status|int32|Returns the status code of this operation. The status code either indicates success or describes an error or warning condition. Examine the status code from each call to an RFmx function to determine if an error has occurred.<br><br>To obtain a text description of the status code and additional information about the error condition, call the RFmxSpecAn_GetError function.<br><br>The general meaning of the status code is as follows:|

|**Value**|**Meaning**|
| :-: | :-: |
|0|Success|
|Positive Values|Warnings|
|Negative Values|Errors|

| :- | :- | :- |

# **RFmxSpecAn\_FCntCfgAveraging**
int32 \_\_stdcall RFmxSpecAn\_FCntCfgAveraging (niRFmxInstrHandle instrumentHandle, char selectorString[], int32 averagingEnabled, int32 averagingCount, int32 averagingType); 
## **Purpose**
Configures averaging for the frequency count (FCnt) measurement.
## **Parameters**

|*Input*|||
| :- | :- | :- |
|Name|Type|Description|
|instrumentHandle|niRFmxInstrHandle|Identifies the RFmx session. You can obtain this parameter from the RFmxSpecAn_Initialize function.|
|selectorString|char[]|Comprises the signal name. If you do not specify the signal name, the default signal instance is used.<br><br>Example:<br><br>""<br><br>"signal::sig1"<br><br>You can use the RFmxSpecAn_BuildSignalString.|
|averagingEnabled|int32|Specifies whether to enable averaging for the measurement. |

|RFMXSPECAN\_VAL\_FCNT\_AVERAGING\_ENABLED\_FALSE (0)|The measurement is performed on a single acquisition. |
| :- | :- |
|RFMXSPECAN\_VAL\_FCNT\_AVERAGING\_ENABLED\_TRUE (1)|The measurement uses the **averagingCount** parameter to calculate the number of acquisitions over which the measurement is averaged. |

| :- | :- | :- |
|averagingCount|int32|Specifies the number of acquisitions used for averaging when you set the **averagingEnabled** parameter to RFMXSPECAN\_VAL\_FCNT\_AVERAGING\_ENABLED\_TRUE.|
|averagingType|int32|Specifies the averaging type for averaging multiple acquisitions.|

|RFMXSPECAN\_VAL\_FCNT\_AVERAGING\_TYPE\_MEAN (6)|The mean of the instantaneous signal phase difference over multiple acquisitions is used for the frequency measurement. |
| :- | :- |
|RFMXSPECAN\_VAL\_FCNT\_AVERAGING\_TYPE\_MAXIMUM (3)|The maximum instantaneous signal phase difference over multiple acquisitions is used for the frequency measurement. |
|RFMXSPECAN\_VAL\_FCNT\_AVERAGING\_TYPE\_MINIMUM (4)|The minimum instantaneous signal phase difference over multiple acquisitions is used for the frequency measurement. |
|RFMXSPECAN\_VAL\_FCNT\_AVERAGING\_TYPE\_MINMAX (7)|The maximum instantaneous signal phase difference over multiple acquisitions is used for the frequency measurement. The sign of the phase difference is ignored to find the maximum instantaneous value. |

| :- | :- | :- |
## **Return Value**

|Name|Type|Description|
| :- | :- | :- |
|status|int32|Returns the status code of this operation. The status code either indicates success or describes an error or warning condition. Examine the status code from each call to an RFmx function to determine if an error has occurred.<br><br>To obtain a text description of the status code and additional information about the error condition, call the RFmxSpecAn_GetError function.<br><br>The general meaning of the status code is as follows:|

|**Value**|**Meaning**|
| :-: | :-: |
|0|Success|
|Positive Values|Warnings|
|Negative Values|Errors|

| :- | :- | :- |

# Harmonics Configure

# **RFmxSpecAn\_HarmCfgFundamentalRBW**
int32 \_\_stdcall RFmxSpecAn\_HarmCfgFundamentalRBW (niRFmxInstrHandle instrumentHandle, char selectorString[], float64 RBW, int32 RBWFilterType, float64 RRCAlpha); 
## **Purpose**
Configures the resolution bandwidth (RBW) filter to be applied on the acquired signal. The bandwidth of the filter specified is applied on the fundamental signal.

**Supported devices**: PXIe-5665, PXIe-5668
## **Parameters**

|*Input*|||
| :- | :- | :- |
|Name|Type|Description|
|instrumentHandle|niRFmxInstrHandle|Identifies the RFmx session. You can obtain this parameter from the RFmxSpecAn_Initialize function.|
|selectorString|char[]|Comprises the signal name. If you do not specify the signal name, the default signal instance is used.<br><br>Example:<br><br>""<br><br>"signal::sig1"<br><br>You can use the RFmxSpecAn_BuildSignalString.|
|RBW|float64|Specifies the bandwidth, in Hz, of the RBW filter used to acquire the fundamental signal.|
|RBWFilterType|int32|Specifies the shape of the digital RBW filter.|

|RFMXSPECAN\_VAL\_HARM\_RBW\_FILTER\_TYPE\_NONE (5)|The measurement does not use any RBW filtering. |
| :- | :- |
|RFMXSPECAN\_VAL\_HARM\_RBW\_FILTER\_TYPE\_GAUSSIAN (1)|An RBW filter with a Gaussian response is applied. |
|RFMXSPECAN\_VAL\_HARM\_RBW\_FILTER\_TYPE\_FLAT (2)|An RBW filter with a flat response is applied. |
|RFMXSPECAN\_VAL\_HARM\_RBW\_FILTER\_TYPE\_SYNCH\_TUNED\_4 (3)|An RBW filter with a 4-pole synchronously-tuned response is applied.|
|RFMXSPECAN\_VAL\_HARM\_RBW\_FILTER\_TYPE\_SYNCH\_TUNED\_5 (4)|An RBW filter with a 5-pole synchronously-tuned response is applied.|
|RFMXSPECAN\_VAL\_HARM\_RBW\_FILTER\_TYPE\_RRC (6)|The measurement uses RRC FIR coefficients for filtering. |

| :- | :- | :- |
|RRCAlpha|float64|Specifies the roll-off factor for the root-raised-cosine (RRC) filter. |
## **Return Value**

|Name|Type|Description|
| :- | :- | :- |
|status|int32|Returns the status code of this operation. The status code either indicates success or describes an error or warning condition. Examine the status code from each call to an RFmx function to determine if an error has occurred.<br><br>To obtain a text description of the status code and additional information about the error condition, call the RFmxSpecAn_GetError function.<br><br>The general meaning of the status code is as follows:|

|**Value**|**Meaning**|
| :-: | :-: |
|0|Success|
|Positive Values|Warnings|
|Negative Values|Errors|

| :- | :- | :- |

# **RFmxSpecAn\_HarmCfgFundamentalMeasurementInterval**
int32 \_\_stdcall RFmxSpecAn\_HarmCfgFundamentalMeasurementInterval (niRFmxInstrHandle instrumentHandle, char selectorString[], float64 measurementInterval); 
## **Purpose**
Configures the acquisition time, in seconds, for acquiring the fundamental signal.

**Supported devices**: PXIe-5665, PXIe-5668
## **Parameters**

|*Input*|||
| :- | :- | :- |
|Name|Type|Description|
|instrumentHandle|niRFmxInstrHandle|Identifies the RFmx session. You can obtain this parameter from the RFmxSpecAn_Initialize function.|
|selectorString|char[]|Comprises the signal name. If you do not specify the signal name, the default signal instance is used.<br><br>Example:<br><br>""<br><br>"signal::sig1"<br><br>You can use the RFmxSpecAn_BuildSignalString.|
|measurementInterval|float64|Specifies the acquisition time, in seconds, for the measurement.|
## **Return Value**

|Name|Type|Description|
| :- | :- | :- |
|status|int32|Returns the status code of this operation. The status code either indicates success or describes an error or warning condition. Examine the status code from each call to an RFmx function to determine if an error has occurred.<br><br>To obtain a text description of the status code and additional information about the error condition, call the RFmxSpecAn_GetError function.<br><br>The general meaning of the status code is as follows:|

|**Value**|**Meaning**|
| :-: | :-: |
|0|Success|
|Positive Values|Warnings|
|Negative Values|Errors|

| :- | :- | :- |

# **RFmxSpecAn\_HarmCfgNumberOfHarmonics**
int32 \_\_stdcall RFmxSpecAn\_HarmCfgNumberOfHarmonics (niRFmxInstrHandle instrumentHandle, char selectorString[], int32 numberOfHarmonics); 
## **Purpose**
Configures the number of harmonics, including fundamental, to measure.

**Supported devices**: PXIe-5665, PXIe-5668
## **Parameters**

|*Input*|||
| :- | :- | :- |
|Name|Type|Description|
|instrumentHandle|niRFmxInstrHandle|Identifies the RFmx session. You can obtain this parameter from the RFmxSpecAn_Initialize function.|
|selectorString|char[]|Comprises the signal name. If you do not specify the signal name, the default signal instance is used.<br><br>Example:<br><br>""<br><br>"signal::sig1"<br><br>You can use the RFmxSpecAn_BuildSignalString.|
|numberOfHarmonics|int32|Specifies the number of harmonics, including fundamental, to measure.|
## **Return Value**

|Name|Type|Description|
| :- | :- | :- |
|status|int32|Returns the status code of this operation. The status code either indicates success or describes an error or warning condition. Examine the status code from each call to an RFmx function to determine if an error has occurred.<br><br>To obtain a text description of the status code and additional information about the error condition, call the RFmxSpecAn_GetError function.<br><br>The general meaning of the status code is as follows:|

|**Value**|**Meaning**|
| :-: | :-: |
|0|Success|
|Positive Values|Warnings|
|Negative Values|Errors|

| :- | :- | :- |

# **RFmxSpecAn\_HarmCfgAutoHarmonics**
int32 \_\_stdcall RFmxSpecAn\_HarmCfgAutoHarmonics (niRFmxInstrHandle instrumentHandle, char selectorString[], int32 autoHarmonicsSetupEnabled); 
## **Purpose**
Configures auto configuration of successive harmonics.

**Supported devices**: PXIe-5665, PXIe-5668
## **Parameters**

|*Input*|||
| :- | :- | :- |
|Name|Type|Description|
|instrumentHandle|niRFmxInstrHandle|Identifies the RFmx session. You can obtain this parameter from the RFmxSpecAn_Initialize function.|
|selectorString|char[]|Comprises the signal name. If you do not specify the signal name, the default signal instance is used.<br><br>Example:<br><br>""<br><br>"signal::sig1"<br><br>You can use the RFmxSpecAn_BuildSignalString.|
|autoHarmonicsSetupEnabled|int32|Specifies whether to enable auto configuration of successive harmonics. |

|RFMXSPECAN\_VAL\_HARM\_AUTO\_HARMONICS\_SETUP\_ENABLED\_FALSE (0)|The measurement uses manual configuration for the harmonic order, harmonic bandwidth, and harmonic measurement interval. |
| :- | :- |
|RFMXSPECAN\_VAL\_HARM\_AUTO\_HARMONICS\_SETUP\_ENABLED\_TRUE (1)|The measurement uses the RFMXSPECAN_ATTR_HARM_NUMBER_OF_HARMONICS attribute and configuration of the fundamental to configure successive harmonics.<br><br>Bandwidth of Nth order harmonic = N \* (Bandwidth of fundamental).<br><br>Measurement interval of Nth order harmonics = (Measurement interval of fundamental)/N |

| :- | :- | :- |
## **Return Value**

|Name|Type|Description|
| :- | :- | :- |
|status|int32|Returns the status code of this operation. The status code either indicates success or describes an error or warning condition. Examine the status code from each call to an RFmx function to determine if an error has occurred.<br><br>To obtain a text description of the status code and additional information about the error condition, call the RFmxSpecAn_GetError function.<br><br>The general meaning of the status code is as follows:|

|**Value**|**Meaning**|
| :-: | :-: |
|0|Success|
|Positive Values|Warnings|
|Negative Values|Errors|

| :- | :- | :- |

# **RFmxSpecAn\_HarmCfgHarmonic**
int32 \_\_stdcall RFmxSpecAn\_HarmCfgHarmonic (niRFmxInstrHandle instrumentHandle, char selectorString[], int32 harmonicOrder, float64 harmonicBandwidth, int32 harmonicEnabled, float64 harmonicMeasurementInterval); 
## **Purpose**
Configures the harmonic frequency, acquisition bandwidth, and acquisition time for the harmonic, when you set the RFMXSPECAN_ATTR_HARM_AUTO_SETUP_ENABLED attribute to RFMXSPECAN\_VAL\_HARM\_AUTO\_HARMONICS\_SETUP\_ENABLED\_FALSE.

Use "harmonic<*n*>" as the selector string to configure this function.

**Supported devices**: PXIe-5665, PXIe-5668
## **Parameters**

|*Input*|||
| :- | :- | :- |
|Name|Type|Description|
|instrumentHandle|niRFmxInstrHandle|Identifies the RFmx session. You can obtain this parameter from the RFmxSpecAn_Initialize function.|
|selectorString|char[]|Comprises the signal name and harmonic number. If you do not specify the signal name, the default signal instance is used. <br><br>Example:<br><br>"harmonic0"<br><br>"signal::sig1/harmonic0"<br><br>You can use the RFmxSpecAn_BuildHarmonicString2.|
|harmonicOrder|int32|Specifies the order of the harmonic.<br><br>Frequency of Nth order harmonic = N \* (Frequency of fundamental) |
|harmonicBandwidth|float64|Specifies the resolution bandwidth, in Hz, for the harmonic.|
|harmonicEnabled|int32|Specifies whether to enable a particular harmonic for measurement. Only the enabled harmonics are used to measure the total harmonic distortion (THD).|

|RFMXSPECAN\_VAL\_HARM\_HARMONIC\_ENABLED\_FALSE (0)|Disables the harmonic for measurement. |
| :- | :- |
|RFMXSPECAN\_VAL\_HARM\_HARMONIC\_ENABLED\_TRUE (1)|Enables the harmonic for measurement. |

| :- | :- | :- |
|harmonicMeasurementInterval|float64|Specifies the acquisition time, in seconds, for the harmonic.|
## **Return Value**

|Name|Type|Description|
| :- | :- | :- |
|status|int32|Returns the status code of this operation. The status code either indicates success or describes an error or warning condition. Examine the status code from each call to an RFmx function to determine if an error has occurred.<br><br>To obtain a text description of the status code and additional information about the error condition, call the RFmxSpecAn_GetError function.<br><br>The general meaning of the status code is as follows:|

|**Value**|**Meaning**|
| :-: | :-: |
|0|Success|
|Positive Values|Warnings|
|Negative Values|Errors|

| :- | :- | :- |

# **RFmxSpecAn\_HarmCfgAveraging**
int32 \_\_stdcall RFmxSpecAn\_HarmCfgAveraging (niRFmxInstrHandle instrumentHandle, char selectorString[], int32 averagingEnabled, int32 averagingCount, int32 averagingType); 
## **Purpose**
Configures averaging for the harmonics measurement.

**Supported devices**: PXIe-5665, PXIe-5668
## **Parameters**

|*Input*|||
| :- | :- | :- |
|Name|Type|Description|
|instrumentHandle|niRFmxInstrHandle|Identifies the RFmx session. You can obtain this parameter from the RFmxSpecAn_Initialize function.|
|selectorString|char[]|Comprises the signal name. If you do not specify the signal name, the default signal instance is used.<br><br>Example:<br><br>""<br><br>"signal::sig1"<br><br>You can use the RFmxSpecAn_BuildSignalString.|
|averagingEnabled|int32|Specifies whether to enable averaging for the measurement. |

|RFMXSPECAN\_VAL\_HARM\_AVERAGING\_ENABLED\_FALSE (0)|The measurement is performed on a single acquisition. |
| :- | :- |
|RFMXSPECAN\_VAL\_HARM\_AVERAGING\_ENABLED\_TRUE (1)|The measurement uses the **averagingCount** parameter to calculate the number of acquisitions over which the measurement is averaged. |

| :- | :- | :- |
|averagingCount|int32|Specifies the number of acquisitions used for averaging when you set the **averagingEnabled** parameter to RFMXSPECAN\_VAL\_HARM\_AVERAGING\_ENABLED\_TRUE.|
|averagingType|int32|Specifies the averaging type for averaging multiple spectrum acquisitions. The averaged spectrum is used for the measurement. Refer to the Averaging section of the Spectrum topic for more information about averaging types. |

|RFMXSPECAN\_VAL\_HARM\_AVERAGING\_TYPE\_RMS (0)|The power spectrum is linearly averaged. RMS averaging reduces signal fluctuations but not the noise floor. |
| :- | :- |
|RFMXSPECAN\_VAL\_HARM\_AVERAGING\_TYPE\_LOG (1)|The power spectrum is averaged in a logarithm scale. |
|RFMXSPECAN\_VAL\_HARM\_AVERAGING\_TYPE\_SCALAR (2)|The square root of the power spectrum is averaged. |
|RFMXSPECAN\_VAL\_HARM\_AVERAGING\_TYPE\_MAXIMUM (3)|The peak power in the spectrum at each frequency bin is retained from one acquisition to the next. |
|RFMXSPECAN\_VAL\_HARM\_AVERAGING\_TYPE\_MINIMUM (4)|The least power in the spectrum at each frequency bin is retained from one acquisition to the next. |

| :- | :- | :- |
## **Return Value**

|Name|Type|Description|
| :- | :- | :- |
|status|int32|Returns the status code of this operation. The status code either indicates success or describes an error or warning condition. Examine the status code from each call to an RFmx function to determine if an error has occurred.<br><br>To obtain a text description of the status code and additional information about the error condition, call the RFmxSpecAn_GetError function.<br><br>The general meaning of the status code is as follows:|

|**Value**|**Meaning**|
| :-: | :-: |
|0|Success|
|Positive Values|Warnings|
|Negative Values|Errors|

| :- | :- | :- |

# **RFmxSpecAn\_HarmCfgHarmonicArray**
int32 \_\_stdcall RFmxSpecAn\_HarmCfgHarmonicArray (niRFmxInstrHandle instrumentHandle, char selectorString[], int32 harmonicOrder[], float64 harmonicBandwidth[], int32 harmonicEnabled[], float64 harmonicMeasurementInterval[], int32 numberOfElements); 
## **Purpose**
Configures the harmonic frequency, acquisition bandwidth, and acquisition time for the harmonic, when you set the RFMXSPECAN_ATTR_HARM_AUTO_SETUP_ENABLED attribute to RFMXSPECAN\_VAL\_HARM\_AUTO\_HARMONICS\_SETUP\_ENABLED\_FALSE.

**Supported devices**: PXIe-5665, PXIe-5668
## **Parameters**

|*Input*|||
| :- | :- | :- |
|Name|Type|Description|
|instrumentHandle|niRFmxInstrHandle|Identifies the RFmx session. You can obtain this parameter from the RFmxSpecAn_Initialize function.|
|selectorString|char[]|Comprises the signal name. If you do not specify the signal name, the default signal instance is used.<br><br>Example:<br><br>""<br><br>"signal::sig1"<br><br>You can use the RFmxSpecAn_BuildSignalString.|
|harmonicOrder|int32[]|Specifies the order of the harmonic.<br><br>Frequency of Nth order harmonic = N \* (Frequency of fundamental) |
|harmonicBandwidth|float64[]|Specifies the array of resolution bandwidths, in Hz, for the harmonic.|
|harmonicEnabled|int32[]|Specifies whether to enable a particular harmonic for measurement. Only the enabled harmonics are used to measure the total harmonic distortion (THD). |

|RFMXSPECAN\_VAL\_HARM\_HARMONIC\_ENABLED\_FALSE (0)|Disables the harmonic for measurement. |
| :- | :- |
|RFMXSPECAN\_VAL\_HARM\_HARMONIC\_ENABLED\_TRUE (1)|Enables the harmonic for measurement. |

| :- | :- | :- |
|harmonicMeasurementInterval|float64[]|Specifies the array of acquisition times, in seconds, for the harmonic. |
|numberOfElements|int32|Specifies the number of elements in each array.|
## **Return Value**

|Name|Type|Description|
| :- | :- | :- |
|status|int32|Returns the status code of this operation. The status code either indicates success or describes an error or warning condition. Examine the status code from each call to an RFmx function to determine if an error has occurred.<br><br>To obtain a text description of the status code and additional information about the error condition, call the RFmxSpecAn_GetError function.<br><br>The general meaning of the status code is as follows:|

|**Value**|**Meaning**|
| :-: | :-: |
|0|Success|
|Positive Values|Warnings|
|Negative Values|Errors|

| :- | :- | :- |

# OBW Configure

# **RFmxSpecAn\_OBWCfgSpan**
int32 \_\_stdcall RFmxSpecAn\_OBWCfgSpan (niRFmxInstrHandle instrumentHandle, char selectorString[], float64 span); 
## **Purpose**
Configures the frequency range, in Hz, around the center frequency, to acquire for the measurement.
## **Parameters**

|*Input*|||
| :- | :- | :- |
|Name|Type|Description|
|instrumentHandle|niRFmxInstrHandle|Identifies the RFmx session. You can obtain this parameter from the RFmxSpecAn_Initialize function.|
|selectorString|char[]|Comprises the signal name. If you do not specify the signal name, the default signal instance is used.<br><br>Example:<br><br>""<br><br>"signal::sig1"<br><br>You can use the RFmxSpecAn_BuildSignalString.|
|span|float64|Specifies the frequency range, in Hz, around the center frequency, to acquire for the measurement.|
## **Return Value**

|Name|Type|Description|
| :- | :- | :- |
|status|int32|Returns the status code of this operation. The status code either indicates success or describes an error or warning condition. Examine the status code from each call to an RFmx function to determine if an error has occurred.<br><br>To obtain a text description of the status code and additional information about the error condition, call the RFmxSpecAn_GetError function.<br><br>The general meaning of the status code is as follows:|

|**Value**|**Meaning**|
| :-: | :-: |
|0|Success|
|Positive Values|Warnings|
|Negative Values|Errors|

| :- | :- | :- |

# **RFmxSpecAn\_OBWCfgBandwidthPercentage**
int32 \_\_stdcall RFmxSpecAn\_OBWCfgBandwidthPercentage (niRFmxInstrHandle instrumentHandle, char selectorString[], float64 bandwidthPercentage); 
## **Purpose**
Configures the percentage of the total power that is contained in the occupied bandwidth (OBW).
## **Parameters**

|*Input*|||
| :- | :- | :- |
|Name|Type|Description|
|instrumentHandle|niRFmxInstrHandle|Identifies the RFmx session. You can obtain this parameter from the RFmxSpecAn_Initialize function.|
|selectorString|char[]|Comprises the signal name. If you do not specify the signal name, the default signal instance is used.<br><br>Example:<br><br>""<br><br>"signal::sig1"<br><br>You can use the RFmxSpecAn_BuildSignalString.|
|bandwidthPercentage|float64|Specifies the percentage of the total power that is contained in the OBW.|
## **Return Value**

|Name|Type|Description|
| :- | :- | :- |
|status|int32|Returns the status code of this operation. The status code either indicates success or describes an error or warning condition. Examine the status code from each call to an RFmx function to determine if an error has occurred.<br><br>To obtain a text description of the status code and additional information about the error condition, call the RFmxSpecAn_GetError function.<br><br>The general meaning of the status code is as follows:|

|**Value**|**Meaning**|
| :-: | :-: |
|0|Success|
|Positive Values|Warnings|
|Negative Values|Errors|

| :- | :- | :- |

# **RFmxSpecAn\_OBWCfgPowerUnits**
int32 \_\_stdcall RFmxSpecAn\_OBWCfgPowerUnits (niRFmxInstrHandle instrumentHandle, char selectorString[], int32 powerUnits); 
## **Purpose**
Configures the units for the absolute power.
## **Parameters**

|*Input*|||
| :- | :- | :- |
|Name|Type|Description|
|instrumentHandle|niRFmxInstrHandle|Identifies the RFmx session. You can obtain this parameter from the RFmxSpecAn_Initialize function.|
|selectorString|char[]|Comprises the signal name. If you do not specify the signal name, the default signal instance is used.<br><br>Example:<br><br>""<br><br>"signal::sig1"<br><br>You can use the RFmxSpecAn_BuildSignalString.|
|powerUnits|int32|Specifies the units for the absolute power. |

|RFMXSPECAN\_VAL\_OBW\_POWER\_UNITS\_DBM (0)|The absolute powers are reported in dBm. |
| :- | :- |
|RFMXSPECAN\_VAL\_OBW\_POWER\_UNITS\_DBM\_PER\_HZ (1)|The absolute powers are reported in dBm/Hz. |

| :- | :- | :- |
## **Return Value**

|Name|Type|Description|
| :- | :- | :- |
|status|int32|Returns the status code of this operation. The status code either indicates success or describes an error or warning condition. Examine the status code from each call to an RFmx function to determine if an error has occurred.<br><br>To obtain a text description of the status code and additional information about the error condition, call the RFmxSpecAn_GetError function.<br><br>The general meaning of the status code is as follows:|

|**Value**|**Meaning**|
| :-: | :-: |
|0|Success|
|Positive Values|Warnings|
|Negative Values|Errors|

| :- | :- | :- |

# **RFmxSpecAn\_OBWCfgRBWFilter**
int32 \_\_stdcall RFmxSpecAn\_OBWCfgRBWFilter (niRFmxInstrHandle instrumentHandle, char selectorString[], int32 RBWAuto, float64 RBW, int32 RBWFilterType); 
## **Purpose**
Configures the resolution bandwidth (RBW) filter.
## **Parameters**

|*Input*|||
| :- | :- | :- |
|Name|Type|Description|
|instrumentHandle|niRFmxInstrHandle|Identifies the RFmx session. You can obtain this parameter from the RFmxSpecAn_Initialize function.|
|selectorString|char[]|Comprises the signal name. If you do not specify the signal name, the default signal instance is used.<br><br>Example:<br><br>""<br><br>"signal::sig1"<br><br>You can use the RFmxSpecAn_BuildSignalString.|
|RBWAuto|int32|Specifies whether the measurement computes the RBW. Refer to the RBW and Sweep Time section in the Spectrum topic for more information about RBW and sweep time. |

|RFMXSPECAN\_VAL\_OBW\_RBW\_AUTO\_FALSE (0)|The measurement uses the RBW that you specify in the **RBW** parameter. |
| :- | :- |
|RFMXSPECAN\_VAL\_OBW\_RBW\_AUTO\_TRUE (1)|The measurement computes the RBW. |

| :- | :- | :- |
|RBW|float64|Specifies the bandwidth, in Hz, of the RBW filter used to sweep the acquired carrier signal, when you set the **RBWAuto** parameter to RFMXSPECAN\_VAL\_OBW\_RBW\_AUTO\_FALSE.|
|RBWFilterType|int32|Specifies the shape of the digital RBW filter. |

|RFMXSPECAN\_VAL\_OBW\_RBW\_FILTER\_TYPE\_FFT\_BASED (0)|No RBW filtering is performed. |
| :- | :- |
|RFMXSPECAN\_VAL\_OBW\_RBW\_FILTER\_TYPE\_GAUSSIAN (1)|An RBW filter with a Gaussian response is applied. |
|RFMXSPECAN\_VAL\_OBW\_RBW\_FILTER\_TYPE\_FLAT (2)|An RBW filter with a flat response is applied. |
|RFMXSPECAN\_VAL\_OBW\_RBW\_FILTER\_TYPE\_SYNCH\_TUNED\_4 (3)|An RBW filter with a 4-pole synchronously-tuned response is applied.|
|RFMXSPECAN\_VAL\_OBW\_RBW\_FILTER\_TYPE\_SYNCH\_TUNED\_5 (4)|An RBW filter with a 5-pole synchronously-tuned response is applied.|

| :- | :- | :- |
## **Return Value**

|Name|Type|Description|
| :- | :- | :- |
|status|int32|Returns the status code of this operation. The status code either indicates success or describes an error or warning condition. Examine the status code from each call to an RFmx function to determine if an error has occurred.<br><br>To obtain a text description of the status code and additional information about the error condition, call the RFmxSpecAn_GetError function.<br><br>The general meaning of the status code is as follows:|

|**Value**|**Meaning**|
| :-: | :-: |
|0|Success|
|Positive Values|Warnings|
|Negative Values|Errors|

| :- | :- | :- |

# **RFmxSpecAn\_OBWCfgSweepTime**
int32 \_\_stdcall RFmxSpecAn\_OBWCfgSweepTime (niRFmxInstrHandle instrumentHandle, char selectorString[], int32 sweepTimeAuto, float64 sweepTimeInterval); 
## **Purpose**
Configures the sweep time.
## **Parameters**

|*Input*|||
| :- | :- | :- |
|Name|Type|Description|
|instrumentHandle|niRFmxInstrHandle|Identifies the RFmx session. You can obtain this parameter from the RFmxSpecAn_Initialize function.|
|selectorString|char[]|Comprises the signal name. If you do not specify the signal name, the default signal instance is used.<br><br>Example:<br><br>""<br><br>"signal::sig1"<br><br>You can use the RFmxSpecAn_BuildSignalString.|
|sweepTimeAuto|int32|Specifies whether the measurement computes the sweep time. |

|RFMXSPECAN\_VAL\_OBW\_SWEEP\_TIME\_AUTO\_FALSE (0)|The measurement uses the sweep time that you specify in the **sweepTimeInterval** parameter. |
| :- | :- |
|RFMXSPECAN\_VAL\_OBW\_SWEEP\_TIME\_AUTO\_TRUE (1)|The measurement calculates the sweep time based on the value of the RFMXSPECAN_ATTR_OBW_RBW_FILTER_BANDWIDTH attribute. |

| :- | :- | :- |
|sweepTimeInterval|float64|Specifies the sweep time, in seconds, when you set the **sweepTimeAuto** parameter to RFMXSPECAN\_VAL\_OBW\_SWEEP\_TIME\_AUTO\_FALSE.|
## **Return Value**

|Name|Type|Description|
| :- | :- | :- |
|status|int32|Returns the status code of this operation. The status code either indicates success or describes an error or warning condition. Examine the status code from each call to an RFmx function to determine if an error has occurred.<br><br>To obtain a text description of the status code and additional information about the error condition, call the RFmxSpecAn_GetError function.<br><br>The general meaning of the status code is as follows:|

|**Value**|**Meaning**|
| :-: | :-: |
|0|Success|
|Positive Values|Warnings|
|Negative Values|Errors|

| :- | :- | :- |

# **RFmxSpecAn\_OBWCfgAveraging**
int32 \_\_stdcall RFmxSpecAn\_OBWCfgAveraging (niRFmxInstrHandle instrumentHandle, char selectorString[], int32 averagingEnabled, int32 averagingCount, int32 averagingType); 
## **Purpose**
Configures averaging for the occupied bandwidth (OBW) measurement.
## **Parameters**

|*Input*|||
| :- | :- | :- |
|Name|Type|Description|
|instrumentHandle|niRFmxInstrHandle|Identifies the RFmx session. You can obtain this parameter from the RFmxSpecAn_Initialize function.|
|selectorString|char[]|Comprises the signal name. If you do not specify the signal name, the default signal instance is used.<br><br>Example:<br><br>""<br><br>"signal::sig1"<br><br>You can use the RFmxSpecAn_BuildSignalString.|
|averagingEnabled|int32|Specifies whether to enable averaging for the measurement. |

|RFMXSPECAN\_VAL\_OBW\_AVERAGING\_ENABLED\_FALSE (0)|The measurement is performed on a single acquisition. |
| :- | :- |
|RFMXSPECAN\_VAL\_OBW\_AVERAGING\_ENABLED\_TRUE (1)|The measurement uses the **averagingCount** parameter to calculate the number of acquisitions over which the measurement is averaged. |

| :- | :- | :- |
|averagingCount|int32|Specifies the number of acquisitions used for averaging when you set the **averagingEnabled** parameter to RFMXSPECAN\_VAL\_OBW\_AVERAGING\_ENABLED\_TRUE.|
|averagingType|int32|Specifies the averaging type for averaging multiple spectrum acquisitions. The averaged spectrum is used for the measurement. Refer to the Averaging section of the Spectrum topic for more information about averaging types. |

|RFMXSPECAN\_VAL\_OBW\_AVERAGING\_TYPE\_RMS (0)|The power spectrum is linearly averaged. RMS averaging reduces signal fluctuations but not the noise floor. |
| :- | :- |
|RFMXSPECAN\_VAL\_OBW\_AVERAGING\_TYPE\_LOG (1)|The power spectrum is averaged in a logarithm scale. |
|RFMXSPECAN\_VAL\_OBW\_AVERAGING\_TYPE\_SCALAR (2)|The square root of the power spectrum is averaged. |
|RFMXSPECAN\_VAL\_OBW\_AVERAGING\_TYPE\_MAXIMUM (3)|The peak power in the spectrum at each frequency bin is retained from one acquisition to the next. |
|RFMXSPECAN\_VAL\_OBW\_AVERAGING\_TYPE\_MINIMUM (4)|The least power in the spectrum at each frequency bin is retained from one acquisition to the next. |

| :- | :- | :- |
## **Return Value**

|Name|Type|Description|
| :- | :- | :- |
|status|int32|Returns the status code of this operation. The status code either indicates success or describes an error or warning condition. Examine the status code from each call to an RFmx function to determine if an error has occurred.<br><br>To obtain a text description of the status code and additional information about the error condition, call the RFmxSpecAn_GetError function.<br><br>The general meaning of the status code is as follows:|

|**Value**|**Meaning**|
| :-: | :-: |
|0|Success|
|Positive Values|Warnings|
|Negative Values|Errors|

| :- | :- | :- |

# **RFmxSpecAn\_OBWCfgFFT**
int32 \_\_stdcall RFmxSpecAn\_OBWCfgFFT (niRFmxInstrHandle instrumentHandle, char selectorString[], int32 FFTWindow, float64 FFTPadding); 
## **Purpose**
Configures window and FFT to obtain a spectrum for the occupied bandwidth (OBW) measurement.
## **Parameters**

|*Input*|||
| :- | :- | :- |
|Name|Type|Description|
|instrumentHandle|niRFmxInstrHandle|Identifies the RFmx session. You can obtain this parameter from the RFmxSpecAn_Initialize function.|
|selectorString|char[]|Comprises the signal name. If you do not specify the signal name, the default signal instance is used.<br><br>Example:<br><br>""<br><br>"signal::sig1"<br><br>You can use the RFmxSpecAn_BuildSignalString.|
|FFTWindow|int32|Specifies the FFT window type to use to reduce spectral leakage. Refer to the Window and FFT section of the Spectrum topic for more information about FFT window types.|

|RFMXSPECAN\_VAL\_OBW\_FFT\_WINDOW\_NONE (0)|Analyzes transients for which duration is shorter than the window length. You can also use this window type to separate two tones with frequencies close to each other but with almost equal amplitudes. |
| :- | :- |
|RFMXSPECAN\_VAL\_OBW\_FFT\_WINDOW\_FLAT\_TOP (1)|Measures single-tone amplitudes accurately. |
|RFMXSPECAN\_VAL\_OBW\_FFT\_WINDOW\_HANNING (2)|Analyzes transients for which duration is longer than the window length. You can also use this window type to provide better frequency resolution for noise measurements. |
|RFMXSPECAN\_VAL\_OBW\_FFT\_WINDOW\_HAMMING (3)|Analyzes closely-spaced sine waves. |
|RFMXSPECAN\_VAL\_OBW\_FFT\_WINDOW\_GAUSSIAN (4)|Provides a good balance of spectral leakage, frequency resolution, and amplitude attenuation. Hence, this windowing is useful for time-frequency analysis. |
|RFMXSPECAN\_VAL\_OBW\_FFT\_WINDOW\_BLACKMAN (5)|Analyzes single tone because it has a low maximum side lobe level and a high side lobe roll-off rate. |
|RFMXSPECAN\_VAL\_OBW\_FFT\_WINDOW\_BLACKMAN\_HARRIS (6)|Useful as a good general purpose window, having side lobe rejection >90dB and having a moderately wide main lobe. |
|RFMXSPECAN\_VAL\_OBW\_FFT\_WINDOW\_KAISER\_BESSEL (7)|Separates two tones with frequencies close to each other but with widely-differing amplitudes. |

| :- | :- | :- |
|FFTPadding|float64|Specifies the factor by which the time-domain waveform is zero-padded before FFT. The FFT size is given by the following formula: waveform size \* padding. This parameter is used only when the acquisition span is less than the device instantaneous bandwidth of the device.|
## **Return Value**

|Name|Type|Description|
| :- | :- | :- |
|status|int32|Returns the status code of this operation. The status code either indicates success or describes an error or warning condition. Examine the status code from each call to an RFmx function to determine if an error has occurred.<br><br>To obtain a text description of the status code and additional information about the error condition, call the RFmxSpecAn_GetError function.<br><br>The general meaning of the status code is as follows:|

|**Value**|**Meaning**|
| :-: | :-: |
|0|Success|
|Positive Values|Warnings|
|Negative Values|Errors|

# Spectrum Configure

# **RFmxSpecAn\_SpectrumCfgSpan**
int32 \_\_stdcall RFmxSpecAn\_SpectrumCfgSpan (niRFmxInstrHandle instrumentHandle, char selectorString[], float64 span); 
## **Purpose**
Configures the frequency range, in hertz (Hz), around the center frequency, to acquire for the spectrum measurement.
## **Parameters**

|*Input*|||
| :- | :- | :- |
|Name|Type|Description|
|instrumentHandle|niRFmxInstrHandle|Identifies the RFmx session. You can obtain this parameter from the RFmxSpecAn_Initialize function.|
|selectorString|char[]|Comprises the signal name. If you do not specify the signal name, the default signal instance is used.<br><br>Example:<br><br>""<br><br>"signal::sig1"<br><br>You can use the RFmxSpecAn_BuildSignalString.|
|span|float64|Specifies the frequency range, in hertz (Hz), around the center frequency, to acquire for the measurement.|
## **Return Value**

|Name|Type|Description|
| :- | :- | :- |
|status|int32|Returns the status code of this operation. The status code either indicates success or describes an error or warning condition. Examine the status code from each call to an RFmx function to determine if an error has occurred.<br><br>To obtain a text description of the status code and additional information about the error condition, call the RFmxSpecAn_GetError function.<br><br>The general meaning of the status code is as follows:|

|**Value**|**Meaning**|
| :-: | :-: |
|0|Success|
|Positive Values|Warnings|
|Negative Values|Errors|

| :- | :- | :- |

# **RFmxSpecAn\_SpectrumCfgFrequencyStartStop**
int32 \_\_stdcall RFmxSpecAn\_SpectrumCfgFrequencyStartStop (niRFmxInstrHandle instrumentHandle, char selectorString[], float64 startFrequency, float64 stopFrequency); 
## **Purpose**
Configures the start frequency and stop frequency for the spectrum measurement.
## **Parameters**

|*Input*|||
| :- | :- | :- |
|Name|Type|Description|
|instrumentHandle|niRFmxInstrHandle|Identifies the RFmx session. You can obtain this parameter from the RFmxSpecAn_Initialize function.|
|selectorString|char[]|Comprises the signal name. If you do not specify the signal name, the default signal instance is used.<br><br>Example:<br><br>""<br><br>"signal::sig1"<br><br>You can use the RFmxSpecAn_BuildSignalString.|
|startFrequency|float64|Specifies the start frequency, in hertz (Hz), for the spectrum measurement.|
|stopFrequency|float64|Specifies the stop frequency, in Hz, for the spectrum measurement.|
## **Return Value**

|Name|Type|Description|
| :- | :- | :- |
|status|int32|Returns the status code of this operation. The status code either indicates success or describes an error or warning condition. Examine the status code from each call to an RFmx function to determine if an error has occurred.<br><br>To obtain a text description of the status code and additional information about the error condition, call the RFmxSpecAn_GetError function.<br><br>The general meaning of the status code is as follows:|

|**Value**|**Meaning**|
| :-: | :-: |
|0|Success|
|Positive Values|Warnings|
|Negative Values|Errors|

| :- | :- | :- |

# **RFmxSpecAn\_SpectrumCfgPowerUnits**
int32 \_\_stdcall RFmxSpecAn\_SpectrumCfgPowerUnits (niRFmxInstrHandle instrumentHandle, char selectorString[], int32 spectrumPowerUnits); 
## **Purpose**
Configures the units for the absolute power.
## **Parameters**

|*Input*|||
| :- | :- | :- |
|Name|Type|Description|
|instrumentHandle|niRFmxInstrHandle|Identifies the RFmx session. You can obtain this parameter from the RFmxSpecAn_Initialize function.|
|selectorString|char[]|Comprises the signal name. If you do not specify the signal name, the default signal instance is used.<br><br>Example:<br><br>""<br><br>"signal::sig1"<br><br>You can use the RFmxSpecAn_BuildSignalString.|
|spectrumPowerUnits|int32|Specifies the units for the absolute power. |

|RFMXSPECAN\_VAL\_SPECTRUM\_POWER\_UNITS\_DBM (0)|The absolute powers are reported in dBm. |
| :- | :- |
|RFMXSPECAN\_VAL\_SPECTRUM\_POWER\_UNITS\_DBM\_PER\_HZ (1)|The absolute powers are reported in dBm/Hz. |
|RFMXSPECAN\_VAL\_SPECTRUM\_POWER\_UNITS\_DBW (2)|The absolute powers are reported in dBW. |
|RFMXSPECAN\_VAL\_SPECTRUM\_POWER\_UNITS\_DBV (3)|The absolute powers are reported in dBV. |
|RFMXSPECAN\_VAL\_SPECTRUM\_POWER\_UNITS\_DBMV (4)|The absolute powers are reported in dBmV. |
|RFMXSPECAN\_VAL\_SPECTRUM\_POWER\_UNITS\_DBUV (5)|The absolute powers are reported in dBuV. |
|RFMXSPECAN\_VAL\_SPECTRUM\_POWER\_UNITS\_WATTS (6)|The absolute powers are reported in W. |
|RFMXSPECAN\_VAL\_SPECTRUM\_POWER\_UNITS\_VOLTS (7)|The absolute powers are reported in volts. |
|RFMXSPECAN\_VAL\_SPECTRUM\_POWER\_UNITS\_VOLTS\_SQUARED (8)|The absolute powers are reported in volts2. |

| :- | :- | :- |
## **Return Value**

|Name|Type|Description|
| :- | :- | :- |
|status|int32|Returns the status code of this operation. The status code either indicates success or describes an error or warning condition. Examine the status code from each call to an RFmx function to determine if an error has occurred.<br><br>To obtain a text description of the status code and additional information about the error condition, call the RFmxSpecAn_GetError function.<br><br>The general meaning of the status code is as follows:|

|**Value**|**Meaning**|
| :-: | :-: |
|0|Success|
|Positive Values|Warnings|
|Negative Values|Errors|

| :- | :- | :- |

# **RFmxSpecAn\_SpectrumCfgRBWFilter**
int32 \_\_stdcall RFmxSpecAn\_SpectrumCfgRBWFilter (niRFmxInstrHandle instrumentHandle, char selectorString[], int32 RBWAuto, float64 RBW, int32 RBWFilterType); 
## **Purpose**
Configures the resolution bandwidth (RBW) filter.
## **Parameters**

|*Input*|||
| :- | :- | :- |
|Name|Type|Description|
|instrumentHandle|niRFmxInstrHandle|Identifies the RFmx session. You can obtain this parameter from the RFmxSpecAn_Initialize function.|
|selectorString|char[]|Comprises the signal name. If you do not specify the signal name, the default signal instance is used.<br><br>Example:<br><br>""<br><br>"signal::sig1"<br><br>You can use the RFmxSpecAn_BuildSignalString.|
|RBWAuto|int32|Specifies whether the measurement computes the RBW. Refer to the RBW and Sweep Time section in the Spectrum topic for more information about RBW and sweep time. |

|RFMXSPECAN\_VAL\_SPECTRUM\_RBW\_AUTO\_FALSE (0)|The measurement uses the RBW that you specify in the **RBW** parameter. |
| :- | :- |
|RFMXSPECAN\_VAL\_SPECTRUM\_RBW\_AUTO\_TRUE (1)|The measurement computes the RBW. |

| :- | :- | :- |
|RBW|float64|Specifies the bandwidth, in hertz (Hz), of the RBW filter used to sweep the acquired carrier signal, when you set the **RBWAuto** parameter to RFMXSPECAN\_VAL\_SPECTRUM\_RBW\_AUTO\_FALSE. |
|RBWFilterType|int32|Specifies the shape of the digital RBW filter. |

|RFMXSPECAN\_VAL\_SPECTRUM\_RBW\_FILTER\_TYPE\_FFT\_BASED (0)|No RBW filtering is performed. |
| :- | :- |
|RFMXSPECAN\_VAL\_SPECTRUM\_RBW\_FILTER\_TYPE\_GAUSSIAN (1)|An RBW filter with a Gaussian response is applied. |
|RFMXSPECAN\_VAL\_SPECTRUM\_RBW\_FILTER\_TYPE\_FLAT (2)|An RBW filter with a flat response is applied. |
|RFMXSPECAN\_VAL\_SPECTRUM\_RBW\_FILTER\_TYPE\_SYNCH\_TUNED\_4 (3)|An RBW filter with a 4-pole synchronously-tuned response is applied.|
|RFMXSPECAN\_VAL\_SPECTRUM\_RBW\_FILTER\_TYPE\_SYNCH\_TUNED\_5 (4)|An RBW filter with a 5-pole synchronously-tuned response is applied.|

| :- | :- | :- |
## **Return Value**

|Name|Type|Description|
| :- | :- | :- |
|status|int32|Returns the status code of this operation. The status code either indicates success or describes an error or warning condition. Examine the status code from each call to an RFmx function to determine if an error has occurred.<br><br>To obtain a text description of the status code and additional information about the error condition, call the RFmxSpecAn_GetError function.<br><br>The general meaning of the status code is as follows:|

|**Value**|**Meaning**|
| :-: | :-: |
|0|Success|
|Positive Values|Warnings|
|Negative Values|Errors|

| :- | :- | :- |

# **RFmxSpecAn\_SpectrumCfgSweepTime**
int32 \_\_stdcall RFmxSpecAn\_SpectrumCfgSweepTime (niRFmxInstrHandle instrumentHandle, char selectorString[], int32 sweepTimeAuto, float64 sweepTimeInterval); 
## **Purpose**
Configures the sweep time.
## **Parameters**

|*Input*|||
| :- | :- | :- |
|Name|Type|Description|
|instrumentHandle|niRFmxInstrHandle|Identifies the RFmx session. You can obtain this parameter from the RFmxSpecAn_Initialize function.|
|selectorString|char[]|Comprises the signal name. If you do not specify the signal name, the default signal instance is used.<br><br>Example:<br><br>""<br><br>"signal::sig1"<br><br>You can use the RFmxSpecAn_BuildSignalString.|
|sweepTimeAuto|int32|Specifies whether the measurement computes the sweep time. |

|RFMXSPECAN\_VAL\_SPECTRUM\_SWEEP\_TIME\_AUTO\_FALSE (0)|The measurement uses the sweep time that you specify in the **sweepTimeInterval** parameter. |
| :- | :- |
|RFMXSPECAN\_VAL\_SPECTRUM\_SWEEP\_TIME\_AUTO\_TRUE (1)|The measurement calculates the sweep time based on the value of the RFMXSPECAN_ATTR_SPECTRUM_RBW_FILTER_BANDWIDTH attribute. |

| :- | :- | :- |
|sweepTimeInterval|float64|Specifies the sweep time, in seconds, when you set the **sweepTimeAuto** parameter to RFMXSPECAN\_VAL\_SPECTRUM\_SWEEP\_TIME\_AUTO\_FALSE.|
## **Return Value**

|Name|Type|Description|
| :- | :- | :- |
|status|int32|Returns the status code of this operation. The status code either indicates success or describes an error or warning condition. Examine the status code from each call to an RFmx function to determine if an error has occurred.<br><br>To obtain a text description of the status code and additional information about the error condition, call the RFmxSpecAn_GetError function.<br><br>The general meaning of the status code is as follows:|

|**Value**|**Meaning**|
| :-: | :-: |
|0|Success|
|Positive Values|Warnings|
|Negative Values|Errors|

| :- | :- | :- |

# **RFmxSpecAn\_SpectrumCfgAveraging**
int32 \_\_stdcall RFmxSpecAn\_SpectrumCfgAveraging (niRFmxInstrHandle instrumentHandle, char selectorString[], int32 averagingEnabled, int32 averagingCount, int32 averagingType); 
## **Purpose**
Configures averaging for the spectrum measurement.
## **Parameters**

|*Input*|||
| :- | :- | :- |
|Name|Type|Description|
|instrumentHandle|niRFmxInstrHandle|Identifies the RFmx session. You can obtain this parameter from the RFmxSpecAn_Initialize function.|
|selectorString|char[]|Comprises the signal name. If you do not specify the signal name, the default signal instance is used.<br><br>Example:<br><br>""<br><br>"signal::sig1"<br><br>You can use the RFmxSpecAn_BuildSignalString.|
|averagingEnabled|int32|Specifies whether to enable averaging for the measurement. |

|RFMXSPECAN\_VAL\_SPECTRUM\_AVERAGING\_ENABLED\_FALSE (0)|The measurement is performed on a single acquisition. |
| :- | :- |
|RFMXSPECAN\_VAL\_SPECTRUM\_AVERAGING\_ENABLED\_TRUE (1)|The measurement uses the **averagingCount** parameter to calculate the number of acquisitions over which the measurement is averaged. |

| :- | :- | :- |
|averagingCount|int32|Specifies the number of acquisitions used for averaging when you set the **averagingEnabled** parameter to RFMXSPECAN\_VAL\_SPECTRUM\_AVERAGING\_ENABLED\_TRUE.|
|averagingType|int32|Specifies the averaging type for averaging multiple spectrum acquisitions. The averaged spectrum is used for the measurement. Refer to the Averaging section of the Spectrum topic for more information about averaging types. |

|RFMXSPECAN\_VAL\_SPECTRUM\_AVERAGING\_TYPE\_RMS (0)|The power spectrum is linearly averaged. RMS averaging reduces signal fluctuations but not the noise floor. |
| :- | :- |
|RFMXSPECAN\_VAL\_SPECTRUM\_AVERAGING\_TYPE\_LOG (1)|The power spectrum is averaged in a logarithm scale. |
|RFMXSPECAN\_VAL\_SPECTRUM\_AVERAGING\_TYPE\_SCALAR (2)|The square root of the power spectrum is averaged. |
|RFMXSPECAN\_VAL\_SPECTRUM\_AVERAGING\_TYPE\_MAXIMUM (3)|The peak power in the spectrum at each frequency bin is retained from one acquisition to the next. |
|RFMXSPECAN\_VAL\_SPECTRUM\_AVERAGING\_TYPE\_MINIMUM (4)|The least power in the spectrum at each frequency bin is retained from one acquisition to the next. |

| :- | :- | :- |
## **Return Value**

|Name|Type|Description|
| :- | :- | :- |
|status|int32|Returns the status code of this operation. The status code either indicates success or describes an error or warning condition. Examine the status code from each call to an RFmx function to determine if an error has occurred.<br><br>To obtain a text description of the status code and additional information about the error condition, call the RFmxSpecAn_GetError function.<br><br>The general meaning of the status code is as follows:|

|**Value**|**Meaning**|
| :-: | :-: |
|0|Success|
|Positive Values|Warnings|
|Negative Values|Errors|

| :- | :- | :- |

# **RFmxSpecAn\_SpectrumCfgFFT**
int32 \_\_stdcall RFmxSpecAn\_SpectrumCfgFFT (niRFmxInstrHandle instrumentHandle, char selectorString[], int32 FFTWindow, float64 FFTPadding); 
## **Purpose**
Configures window and FFT to obtain a spectrum for the spectrum measurement.
## **Parameters**

|*Input*|||
| :- | :- | :- |
|Name|Type|Description|
|instrumentHandle|niRFmxInstrHandle|Identifies the RFmx session. You can obtain this parameter from the RFmxSpecAn_Initialize function.|
|selectorString|char[]|Comprises the signal name. If you do not specify the signal name, the default signal instance is used.<br><br>Example:<br><br>""<br><br>"signal::sig1"<br><br>You can use the RFmxSpecAn_BuildSignalString.|
|FFTWindow|int32|Specifies the FFT window type to use to reduce spectral leakage. Refer to the Window and FFT section of the Spectrum topic for more information about FFT window types. |

|RFMXSPECAN\_VAL\_SPECTRUM\_FFT\_WINDOW\_NONE (0)|Analyzes transients for which duration is shorter than the window length. You can also use this window type to separate two tones with frequencies close to each other but with almost equal amplitudes. |
| :- | :- |
|RFMXSPECAN\_VAL\_SPECTRUM\_FFT\_WINDOW\_FLAT\_TOP (1)|Measures single-tone amplitudes accurately. |
|RFMXSPECAN\_VAL\_SPECTRUM\_FFT\_WINDOW\_HANNING (2)|Analyzes transients for which duration is longer than the window length. You can also use this window type to provide better frequency resolution for noise measurements. |
|RFMXSPECAN\_VAL\_SPECTRUM\_FFT\_WINDOW\_HAMMING (3)|Analyzes closely-spaced sine waves. |
|RFMXSPECAN\_VAL\_SPECTRUM\_FFT\_WINDOW\_GAUSSIAN (4)|Provides a good balance of spectral leakage, frequency resolution, and amplitude attenuation. Hence, this windowing is useful for time-frequency analysis. |
|RFMXSPECAN\_VAL\_SPECTRUM\_FFT\_WINDOW\_BLACKMAN (5)|Analyzes single tone because it has a low maximum side lobe level and a high side lobe roll-off rate. |
|RFMXSPECAN\_VAL\_SPECTRUM\_FFT\_WINDOW\_BLACKMAN\_HARRIS (6)|Useful as a good general purpose window, having side lobe rejection >90dB and having a moderately wide main lobe. |
|RFMXSPECAN\_VAL\_SPECTRUM\_FFT\_WINDOW\_KAISER\_BESSEL (7)|Separates two tones with frequencies close to each other but with widely-differing amplitudes. |

| :- | :- | :- |
|FFTPadding|float64|Specifies the factor by which the time-domain waveform is zero-padded before FFT. The FFT size is given by the following formula: waveform size \* padding. This parameter is used only when the acquisition span is less than the device instantaneous bandwidth of the device.|
## **Return Value**

|Name|Type|Description|
| :- | :- | :- |
|status|int32|Returns the status code of this operation. The status code either indicates success or describes an error or warning condition. Examine the status code from each call to an RFmx function to determine if an error has occurred.<br><br>To obtain a text description of the status code and additional information about the error condition, call the RFmxSpecAn_GetError function.<br><br>The general meaning of the status code is as follows:|

|**Value**|**Meaning**|
| :-: | :-: |
|0|Success|
|Positive Values|Warnings|
|Negative Values|Errors|

| :- | :- | :- |

# **RFmxSpecAn\_SpectrumCfgNoiseCompensationEnabled**
int32 \_\_stdcall RFmxSpecAn\_SpectrumCfgNoiseCompensationEnabled (niRFmxInstrHandle instrumentHandle, char selectorString[], int32 noiseCompensationEnabled);
## **Purpose**
Configures compensation of the spectrum for the inherent noise floor of the signal analyzer. 
## **Parameters**

|*Input*|||
| :- | :- | :- |
|Name|Type|Description|
|instrumentHandle|niRFmxInstrHandle|Identifies the RFmx session. You can obtain this parameter from the RFmxSpecAn_Initialize function.|
|selectorString|char[]|Comprises the signal name. If you do not specify the signal name, the default signal instance is used.<br><br>Example:<br><br>""<br><br>"signal::sig1"<br><br>You can use the RFmxSpecAn_BuildSignalString.|
|noiseCompensationEnabled|int32|<p>Specifies whether to enable compensation of the channel powers for the inherent noise floor of the signal analyzer. </p><p>**Supported Devices:** PXIe-5663/5665/5668, PXIe-5830/5831/5832</p>|

|RFMXSPECAN\_VAL\_SPECTRUM\_NOISE\_COMPENSATION\_ENABLED\_FALSE (0)|Disables compensation of the spectrum for the noise floor of the signal analyzer. |
| :- | :- |
|RFMXSPECAN\_VAL\_SPECTRUM\_NOISE\_COMPENSATION\_ENABLED\_TRUE (1)|Enables compensation of the spectrum for the noise floor of the signal analyzer. The noise floor of the signal analyzer is measured for the RF path used by the Spectrum measurement and cached for future use. If signal analyzer or measurement parameters change, noise floors are measured again. |

| :- | :- | :- |
## **Return Value**

|Name|Type|Description|
| :- | :- | :- |
|status|int32|Returns the status code of this operation. The status code either indicates success or describes an error or warning condition. Examine the status code from each call to an RFmx function to determine if an error has occurred.<br><br>To obtain a text description of the status code and additional information about the error condition, call the RFmxSpecAn_GetError function.<br><br>The general meaning of the status code is as follows:|

|**Value**|**Meaning**|
| :-: | :-: |
|0|Success|
|Positive Values|Warnings|
|Negative Values|Errors|

| :- | :- | :- |

# **RFmxSpecAn\_SpectrumCfgDetector**
int32 \_\_stdcall RFmxSpecAn\_SpectrumCfgDetector (niRFmxInstrHandle instrumentHandle, char selectorString[], int32 detectorType, int32 detectorPoints);
## **Purpose**
Configures the detector settings, including detector type and the number of points to be detected.
## **Parameters**

|*Input*|||
| :- | :- | :- |
|Name|Type|Description|
|instrumentHandle|niRFmxInstrHandle|Identifies the RFmx session. You can obtain this parameter from the RFmxSpecAn_Initialize function.|
|selectorString|char[]|Comprises the signal name. If you do not specify the signal name, the default signal instance is used.<br><br>Example:<br><br>""<br><br>"signal::sig1"<br><br>You can use the RFmxSpecAn_BuildSignalString.|
|detectorType|int32|Specifies the type of detector to be used. |

|RFMXSPECAN\_VAL\_SPECTRUM\_DETECTOR\_TYPE\_NONE (0) |The detector is disabled.|
| :- | :- |
|RFMXSPECAN\_VAL\_SPECTRUM\_DETECTOR\_TYPE\_SAMPLE (1) |The central point in the bucket is detected.|
|RFMXSPECAN\_VAL\_SPECTRUM\_DETECTOR\_TYPE\_NORMAL (2) |The maximum and minimum values of the samples are detected in alternate buckets.|
|RFMXSPECAN\_VAL\_SPECTRUM\_DETECTOR\_TYPE\_PEAK (3) |The maximum value of the samples in the bucket is detected.|
|RFMXSPECAN\_VAL\_SPECTRUM\_DETECTOR\_TYPE\_NEGATIVE\_PEAK (4) |The minimum value of the samples in the bucket is detected.|
|RFMXSPECAN\_VAL\_SPECTRUM\_DETECTOR\_TYPE\_AVERAGE\_RMS (5) |The average RMS of all the samples in the bucket is detected.|
|RFMXSPECAN\_VAL\_SPECTRUM\_DETECTOR\_TYPE\_AVERAGE\_VOLTAGE (6) |The average voltage of all the samples in the bucket is detected. |
|RFMXSPECAN\_VAL\_SPECTRUM\_DETECTOR\_TYPE\_AVERAGE\_LOG (7) |The average log of all the samples in the bucket is detected.|

| :- | :- | :- |
|detectorPoints|int32|Specifies the number of points after the detector is applied. |
## **Return Value**

|Name|Type|Description|
| :- | :- | :- |
|status|int32|Returns the status code of this operation. The status code either indicates success or describes an error or warning condition. Examine the status code from each call to an RFmx function to determine if an error has occurred.<br><br>To obtain a text description of the status code and additional information about the error condition, call the RFmxSpecAn_GetError function.<br><br>The general meaning of the status code is as follows:|

|**Value**|**Meaning**|
| :-: | :-: |
|0|Success|
|Positive Values|Warnings|
|Negative Values|Errors|

| :- | :- | :- |

# **RFmxSpecAn\_SpectrumCfgVBWFilter**
int32 \_\_stdcall RFmxSpecAn\_SpectrumCfgVBWFilter (niRFmxInstrHandle instrumentHandle, char selectorString[], int32 VBWAuto, float64 VBW, float64 VBWToRBWRatio);
## **Purpose**
Configures the VBW settings including VBW Auto, VBW(Hz) and VBW to RBW ratio.
## **Parameters**

|*Input*|||
| :- | :- | :- |
|Name|Type|Description|
|instrumentHandle|niRFmxInstrHandle|Identifies the RFmx session. You can obtain this parameter from the RFmxSpecAn_Initialize function.|
|selectorString|char[]|Comprises the signal name. If you do not specify the signal name, the default signal instance is used.<br><br>Example:<br><br>""<br><br>"signal::sig1"<br><br>You can use the RFmxSpecAn_BuildSignalString.|
|VBWAuto|int32|Specifies whether the VBW is expressed directly or computed based on VBW to RBW ratio. This value is expressed in Hz. |

|RFMXSPECAN\_VAL\_SPECTRUM\_VBW\_FILTER\_AUTO\_BANDWIDTH\_False (0) |Specify the video bandwidth in the **VBW** parameter. The **VBWToRBWRatio** parameter is disregarded in this mode.|
| :- | :- |
|RFMXSPECAN\_VAL\_SPECTRUM\_VBW\_FILTER\_AUTO\_BANDWIDTH\_True (1) |Specify video bandwidth in terms of the VBW to RBW ratio. The value of the video bandwidth is then computed by using the RFMXSPECAN\_ATTR\_SPECTRUM\_VBW\_FILTER\_VBW\_TO\_RBW\_RATIO attribute and the RFMXSPECAN\_ATTR\_SPECTRUM\_RBW\_FILTER\_AUTO\_BANDWIDTH attribute. The value of the **VBW** parameter is disregarded in this mode.|

| :- | :- | :- |
|VBW|float64|Specifies the video bandwidth when you set the **VBWAuto** parameter RFMXSPECAN\_VAL\_SPECTRUM\_VBW\_FILTER\_AUTO\_BANDWIDTH\_False. This value is expressed in Hz. |
|VBWToRBWRatio|float64|Specifies the VBW to RBW Ratio when you set the **VBWAuto** parameter to RFMXSPECAN\_VAL\_SPECTRUM\_VBW\_FILTER\_AUTO\_BANDWIDTH\_True. |
## **Return Value**

|Name|Type|Description|
| :- | :- | :- |
|status|int32|Returns the status code of this operation. The status code either indicates success or describes an error or warning condition. Examine the status code from each call to an RFmx function to determine if an error has occurred.<br><br>To obtain a text description of the status code and additional information about the error condition, call the RFmxSpecAn_GetError function.<br><br>The general meaning of the status code is as follows:|

|**Value**|**Meaning**|
| :-: | :-: |
|0|Success|
|Positive Values|Warnings|
|Negative Values|Errors|

| :- | :- | :- |

# **RFmxSpecAn\_SpectrumValidateNoiseCalibrationData**
int32 \_\_stdcall RFmxSpecAn\_SpectrumValidateNoiseCalibrationData (niRFmxInstrHandle instrumentHandle, char selectorString[], int32\* noiseCalibrationDataValid);
## **Purpose**
Indicates whether calibration data is valid for the configuration specified by the signal name in the **selectorString** parameter.
## **Parameters**

|*Input*|||
| :- | :- | :- |
|Name|Type|Description|
|instrumentHandle|niRFmxInstrHandle|Identifies the RFmx session. You can obtain this parameter from the RFmxSpecAn_Initialize function.|
|selectorString|char[]|Comprises the signal name. If you do not specify the signal name, the default signal instance is used.<br><br>Example:<br><br>""<br><br>"signal::sig1"<br><br>You can use the RFmxSpecAn_BuildSignalString.|
|*Output*|||
|Name|Type|Description|
|noiseCalibrationDataValid|int32\*|Returns whether the calibration data is valid.|
## **Return Value**

|Name|Type|Description|
| :- | :- | :- |
|status|int32|Returns the status code of this operation. The status code either indicates success or describes an error or warning condition. Examine the status code from each call to an RFmx function to determine if an error has occurred.<br><br>To obtain a text description of the status code and additional information about the error condition, call the RFmxSpecAn_GetError function.<br><br>The general meaning of the status code is as follows:|

|**Value**|**Meaning**|
| :-: | :-: |
|0|Success|
|Positive Values|Warnings|
|Negative Values|Errors|

# TXP Configure

# **RFmxSpecAn\_TXPCfgMeasurementInterval**
int32 \_\_stdcall RFmxSpecAn\_TXPCfgMeasurementInterval (niRFmxInstrHandle instrumentHandle, char selectorString[], float64 measurementInterval); 
## **Purpose**
Specifies the acquisition time, in seconds, for the transmit power (TXP) measurement.
## **Parameters**

|*Input*|||
| :- | :- | :- |
|Name|Type|Description|
|instrumentHandle|niRFmxInstrHandle|Identifies the RFmx session. You can obtain this parameter from the RFmxSpecAn_Initialize function.|
|selectorString|char[]|Comprises the signal name. If you do not specify the signal name, the default signal instance is used.<br><br>Example:<br><br>""<br><br>"signal::sig1"<br><br>You can use the RFmxSpecAn_BuildSignalString.|
|measurementInterval|float64|Specifies the acquisition time, in seconds, for the measurement.|
## **Return Value**

|Name|Type|Description|
| :- | :- | :- |
|status|int32|Returns the status code of this operation. The status code either indicates success or describes an error or warning condition. Examine the status code from each call to an RFmx function to determine if an error has occurred.<br><br>To obtain a text description of the status code and additional information about the error condition, call the RFmxSpecAn_GetError function.<br><br>The general meaning of the status code is as follows:|

|**Value**|**Meaning**|
| :-: | :-: |
|0|Success|
|Positive Values|Warnings|
|Negative Values|Errors|

| :- | :- | :- |

# **RFmxSpecAn\_TXPCfgRBWFilter**
int32 \_\_stdcall RFmxSpecAn\_TXPCfgRBWFilter (niRFmxInstrHandle instrumentHandle, char selectorString[], float64 RBW, int32 RBWFilterType, float64 RRCAlpha); 
## **Purpose**
Configures the resolution bandwidth (RBW) filter to measure the power of the signal as seen through this filter.
## **Parameters**

|*Input*|||
| :- | :- | :- |
|Name|Type|Description|
|instrumentHandle|niRFmxInstrHandle|Identifies the RFmx session. You can obtain this parameter from the RFmxSpecAn_Initialize function.|
|selectorString|char[]|Comprises the signal name. If you do not specify the signal name, the default signal instance is used.<br><br>Example:<br><br>""<br><br>"signal::sig1"<br><br>You can use the RFmxSpecAn_BuildSignalString.|
|RBW|float64|Specifies the bandwidth, in hertz (Hz), of the RBW filter used to measure the signal.|
|RBWFilterType|int32|Specifies the shape of the digital RBW filter. |

|RFMXSPECAN\_VAL\_TXP\_RBW\_FILTER\_TYPE\_NONE (5)|The measurement does not use any RBW filtering. |
| :- | :- |
|RFMXSPECAN\_VAL\_TXP\_RBW\_FILTER\_TYPE\_GAUSSIAN (1)|The RBW filter has a Gaussian response. |
|RFMXSPECAN\_VAL\_TXP\_RBW\_FILTER\_TYPE\_FLAT (2)|The RBW filter has a flat response. |
|RFMXSPECAN\_VAL\_TXP\_RBW\_FILTER\_TYPE\_SYNCH\_TUNED\_4 (3)|The RBW filter has a response of a 4-pole synchronously-tuned filter. |
|RFMXSPECAN\_VAL\_TXP\_RBW\_FILTER\_TYPE\_SYNCH\_TUNED\_5 (4)|The RBW filter has a response of a 5-pole synchronously-tuned filter. |
|RFMXSPECAN\_VAL\_TXP\_RBW\_FILTER\_TYPE\_RRC (6)|The RRC filter with the roll-off specified by **RRCAlpha** parameter is used as the RBW filter. |

| :- | :- | :- |
|RRCAlpha|float64|Specifies the roll-off factor for the root-raised-cosine (RRC) filter. |
## **Return Value**

|Name|Type|Description|
| :- | :- | :- |
|status|int32|Returns the status code of this operation. The status code either indicates success or describes an error or warning condition. Examine the status code from each call to an RFmx function to determine if an error has occurred.<br><br>To obtain a text description of the status code and additional information about the error condition, call the RFmxSpecAn_GetError function.<br><br>The general meaning of the status code is as follows:|

|**Value**|**Meaning**|
| :-: | :-: |
|0|Success|
|Positive Values|Warnings|
|Negative Values|Errors|

| :- | :- | :- |

# **RFmxSpecAn\_TXPCfgThreshold**
int32 \_\_stdcall RFmxSpecAn\_TXPCfgThreshold (niRFmxInstrHandle instrumentHandle, char selectorString[], int32 thresholdEnabled, float64 thresholdLevel, int32 thresholdType); 
## **Purpose**
Configures the threshold level for the samples that need to be considered for the transmit power (TXP) measurement. Enable the threshold when analyzing burst signals or signals with dead time.
## **Parameters**

|*Input*|||
| :- | :- | :- |
|Name|Type|Description|
|instrumentHandle|niRFmxInstrHandle|Identifies the RFmx session. You can obtain this parameter from the RFmxSpecAn_Initialize function.|
|selectorString|char[]|Comprises the signal name. If you do not specify the signal name, the default signal instance is used.<br><br>Example:<br><br>""<br><br>"signal::sig1"<br><br>You can use the RFmxSpecAn_BuildSignalString.|
|thresholdEnabled|int32|Specifies whether to enable thresholding of the acquired samples to be used for the measurement. |

|RFMXSPECAN\_VAL\_TXP\_THRESHOLD\_ENABLED\_FALSE (0)|All samples are considered for the measurement. |
| :- | :- |
|RFMXSPECAN\_VAL\_TXP\_THRESHOLD\_ENABLED\_TRUE (1)|The samples above the threshold level specified in the **thresholdLevel** parameter are considered for the measurement. |

| :- | :- | :- |
|thresholdLevel|float64|Specifies either the relative or absolute threshold power level based on the value of the **thresholdType** parameter. |
|thresholdType|int32|Specifies the reference for the power level used for thresholding. |

|RFMXSPECAN\_VAL\_TXP\_THRESHOLD\_TYPE\_RELATIVE (0)|The threshold is relative to the peak power, in dB, of the acquired samples. |
| :- | :- |
|RFMXSPECAN\_VAL\_TXP\_THRESHOLD\_TYPE\_ABSOLUTE (1)|The threshold is the absolute power, in dBm. |

| :- | :- | :- |
## **Return Value**

|Name|Type|Description|
| :- | :- | :- |
|status|int32|Returns the status code of this operation. The status code either indicates success or describes an error or warning condition. Examine the status code from each call to an RFmx function to determine if an error has occurred.<br><br>To obtain a text description of the status code and additional information about the error condition, call the RFmxSpecAn_GetError function.<br><br>The general meaning of the status code is as follows:|

|**Value**|**Meaning**|
| :-: | :-: |
|0|Success|
|Positive Values|Warnings|
|Negative Values|Errors|

| :- | :- | :- |

# **RFmxSpecAn\_TXPCfgAveraging**
int32 \_\_stdcall RFmxSpecAn\_TXPCfgAveraging (niRFmxInstrHandle instrumentHandle, char selectorString[], int32 averagingEnabled, int32 averagingCount, int32 averagingType); 
## **Purpose**
Configures averaging for the transmit power (TXP) measurement.
## **Parameters**

|*Input*|||
| :- | :- | :- |
|Name|Type|Description|
|instrumentHandle|niRFmxInstrHandle|Identifies the RFmx session. You can obtain this parameter from the RFmxSpecAn_Initialize function.|
|selectorString|char[]|Comprises the signal name. If you do not specify the signal name, the default signal instance is used.<br><br>Example:<br><br>""<br><br>"signal::sig1"<br><br>You can use the RFmxSpecAn_BuildSignalString.|
|averagingEnabled|int32|Specifies whether to enable averaging for the measurement. |

|RFMXSPECAN\_VAL\_TXP\_AVERAGING\_ENABLED\_FALSE (0)|The measurement is performed on a single acquisition. |
| :- | :- |
|RFMXSPECAN\_VAL\_TXP\_AVERAGING\_ENABLED\_TRUE (1)|The measurement uses the **averagingCount** parameter to calculate the number of acquisitions over which the measurement is averaged. |

| :- | :- | :- |
|averagingCount|int32|Specifies the number of acquisitions used for averaging when you set the **averagingEnabled** parameter to RFMXSPECAN\_VAL\_TXP\_AVERAGING\_ENABLED\_TRUE.|
|averagingType|int32|Specifies the averaging type for averaging the power over multiple acquisitions. The averaged power trace is used for the measurement. Refer to the Averaging section of the Spectrum topic for more information about averaging types. |

|RFMXSPECAN\_VAL\_TXP\_AVERAGING\_TYPE\_RMS (0)|The power trace is linearly averaged. RMS averaging reduces signal fluctuations but not the noise floor. |
| :- | :- |
|RFMXSPECAN\_VAL\_TXP\_AVERAGING\_TYPE\_LOG (1)|The power trace is averaged in a logarithm scale. |
|RFMXSPECAN\_VAL\_TXP\_AVERAGING\_TYPE\_SCALAR (2)|The square root of the power trace is averaged. |
|RFMXSPECAN\_VAL\_TXP\_AVERAGING\_TYPE\_MAXIMUM (3)|The peak power in the power trace at each sample instance is retained from one acquisition to the next. |
|RFMXSPECAN\_VAL\_TXP\_AVERAGING\_TYPE\_MINIMUM (4)|The least power in the power trace at each sample instance is retained from one acquisition to the next. |

| :- | :- | :- |
## **Return Value**

|Name|Type|Description|
| :- | :- | :- |
|status|int32|Returns the status code of this operation. The status code either indicates success or describes an error or warning condition. Examine the status code from each call to an RFmx function to determine if an error has occurred.<br><br>To obtain a text description of the status code and additional information about the error condition, call the RFmxSpecAn_GetError function.<br><br>The general meaning of the status code is as follows:|

|**Value**|**Meaning**|
| :-: | :-: |
|0|Success|
|Positive Values|Warnings|
|Negative Values|Errors|

| :- | :- | :- |

# **RFmxSpecAn\_TXPCfgVBWFilter**
int32 \_\_stdcall RFmxSpecAn\_TXPCfgVBWFilter (niRFmxInstrHandle instrumentHandle, char selectorString[], int32 VBWAuto, float64 VBW, float64 VBWToRBWRatio);
## **Purpose**
Configures VBW settings including the VBW mode, video bandwidth (VBW), and the VBW to RBW ratio.
## **Parameters**

|*Input*|||
| :- | :- | :- |
|Name|Type|Description|
|instrumentHandle|niRFmxInstrHandle|Identifies the RFmx session. You can obtain this parameter from the RFmxSpecAn_Initialize function.|
|selectorString|char[]|Comprises the signal name. If you do not specify the signal name, the default signal instance is used.<br><br>Example:<br><br>""<br><br>"signal::sig1"<br><br>You can use the RFmxSpecAn_BuildSignalString.|
|VBWAuto|int32|specifies whether the VBW is expressed directly or computed based on VBW to RBW ratio. The default value is **True**. |

|RFMXSPECAN\_VAL\_TXP\_VBW\_FILTER\_AUTO\_BANDWIDTH\_FALSE (0)|<p>Specify the video bandwidth in the **VBW** parameter. The **VBW to RBW Ratio** parameter is disregarded in this mode.</p><p></p>|
| :- | :- |
|RFMXSPECAN\_VAL\_TXP\_VBW\_FILTER\_AUTO\_BANDWIDTH\_TRUE (1)|<p>Specify video bandwidth in terms of the VBW to RBW ratio. The value of the video bandwidth is then computed by using the RFMXSPECAN\_ATTR\_TXP\_VBW\_FILTER\_VBW\_TO\_RBW\_RATIO attribute and the TXP RBW attribute. The value of the TXP VBW attribute is disregarded in this mode.</p><p></p>|

| :- | :- | :- |
|VBW|float64|specifies the video bandwidth when you set the VBW Auto parameter to **False**. This value is expressed in Hz. The default value is 30KHz. |
|VBWToRBWRatio|float64|Specifies the VBW to RBW Ratio when you set the VBW Auto parameter to **True**. The default value is 3.|
## **Return Value**

|Name|Type|Description|
| :- | :- | :- |
|status|int32|Returns the status code of this operation. The status code either indicates success or describes an error or warning condition. Examine the status code from each call to an RFmx function to determine if an error has occurred.<br><br>To obtain a text description of the status code and additional information about the error condition, call the RFmxSpecAn_GetError function.<br><br>The general meaning of the status code is as follows:|

|**Value**|**Meaning**|
| :-: | :-: |
|0|Success|
|Positive Values|Warnings|
|Negative Values|Errors|

| :- | :- | :- |

# AMPM Configure

# **RFmxSpecAn\_AMPMCfgMeasurementInterval**
int32 \_\_stdcall RFmxSpecAn\_AMPMCfgMeasurementInterval (niRFmxInstrHandle instrumentHandle, char selectorString[], float64 measurementInterval); 
## **Purpose**
Configures the acquisition time, in seconds, for the AMPM measurement.
## **Parameters**

|*Input*|||
| :- | :- | :- |
|Name|Type|Description|
|instrumentHandle|niRFmxInstrHandle|Identifies the RFmx session. You can obtain this parameter from the RFmxSpecAn_Initialize function.|
|selectorString|char[]|Comprises the signal name. If you do not specify the signal name, the default signal instance is used.<br><br>Example:<br><br>""<br><br>"signal::sig1"<br><br>You can use the RFmxSpecAn_BuildSignalString.|
|measurementInterval|float64|Specifies the duration, in seconds, of the reference waveform considered for the AMPM measurement. When the reference waveform contains an idle duration, the AMPM measurement neglects the idle samples in the reference waveform leading up to the start of the first active portion of the reference waveform.|
## **Return Value**

|Name|Type|Description|
| :- | :- | :- |
|status|int32|Returns the status code of this operation. The status code either indicates success or describes an error or warning condition. Examine the status code from each call to an RFmx function to determine if an error has occurred.<br><br>To obtain a text description of the status code and additional information about the error condition, call the RFmxSpecAn_GetError function.<br><br>The general meaning of the status code is as follows:|

|**Value**|**Meaning**|
| :-: | :-: |
|0|Success|
|Positive Values|Warnings|
|Negative Values|Errors|

| :- | :- | :- |

# **RFmxSpecAn\_AMPMCfgMeasurementSampleRate**
int32 \_\_stdcall RFmxSpecAn\_AMPMCfgMeasurementSampleRate (niRFmxInstrHandle instrumentHandle, char selectorString[], int32 sampleRateMode, float64 sampleRate); 
## **Purpose**
Configures the acquisition sample rate, in samples per second (S/s), for the AMPM measurement.
## **Parameters**

|*Input*|||
| :- | :- | :- |
|Name|Type|Description|
|instrumentHandle|niRFmxInstrHandle|Identifies the RFmx session. You can obtain this parameter from the RFmxSpecAn_Initialize function.|
|selectorString|char[]|Comprises the signal name. If you do not specify the signal name, the default signal instance is used.<br><br>Example:<br><br>""<br><br>"signal::sig1"<br><br>You can use the RFmxSpecAn_BuildSignalString.|
|sampleRateMode|int32|Specifies whether the acquisition sample rate is based on the reference waveform.|

|RFMXSPECAN\_VAL\_AMPM\_MEASUREMENT\_SAMPLE\_RATE\_MODE\_USER (0)|The acquisition sample rate is defined by the value of the **sampleRate** parameter. |
| :- | :- |
|RFMXSPECAN\_VAL\_AMPM\_MEASUREMENT\_SAMPLE\_RATE\_MODE\_REFERENCE\_WAVEFORM (1)|The acquisition sample rate is set to match the sample rate of the reference waveform. |

| :- | :- | :- |
|sampleRate|float64|Specifies the acquisition sample rate, in S/s, when you set the **sampleRateMode** parameter to RFMXSPECAN\_VAL\_AMPM\_MEASUREMENT\_SAMPLE\_RATE\_MODE\_USER.|
## **Return Value**

|Name|Type|Description|
| :- | :- | :- |
|status|int32|Returns the status code of this operation. The status code either indicates success or describes an error or warning condition. Examine the status code from each call to an RFmx function to determine if an error has occurred.<br><br>To obtain a text description of the status code and additional information about the error condition, call the RFmxSpecAn_GetError function.<br><br>The general meaning of the status code is as follows:|

|**Value**|**Meaning**|
| :-: | :-: |
|0|Success|
|Positive Values|Warnings|
|Negative Values|Errors|

| :- | :- | :- |

# **RFmxSpecAn\_AMPMCfgSynchronizationMethod**
int32 \_\_stdcall RFmxSpecAn\_AMPMCfgSynchronizationMethod (niRFmxInstrHandle instrumentHandle, char selectorString[], int32 synchronizationMethod); 
## **Purpose**
Configures the synchronization method used to synchronize the reference waveform and acquired waveform.
## **Parameters**

|*Input*|||
| :- | :- | :- |
|Name|Type|Description|
|instrumentHandle|niRFmxInstrHandle|Identifies the RFmx session. You can obtain this parameter from the RFmxSpecAn_Initialize function.|
|selectorString|char[]|Comprises the signal name. If you do not specify the signal name, the default signal instance is used.<br><br>Example:<br><br>""<br><br>"signal::sig1"<br><br>You can use the RFmxSpecAn_BuildSignalString.|
|synchronizationMethod|int32|Specifies the method used for synchronization of acquired waveform with reference waveform.|

|RFMXSPECAN\_VAL\_AMPM\_SYNCHRONIZATION\_METHOD\_DIRECT (0)|Synchronizes the acquired and reference waveforms assuming that sample rate is sufficient to prevent aliasing in intermediate operations. This method is recommended when the measurement sampling rate is high. |
| :- | :- |
|RFMXSPECAN\_VAL\_AMPM\_SYNCHRONIZATION\_METHOD\_ALIAS\_PROTECTED (1)|Synchronizes the acquired and reference waveforms while ascertaining that intermediate operations are not impacted by aliasing. This method is recommended for non-contiguous carriers separated by a large gap, and/or when the measurement sampling rate is low. Refer to AMPM concept help for more information. |

| :- | :- | :- |
## **Return Value**

|Name|Type|Description|
| :- | :- | :- |
|status|int32|Returns the status code of this operation. The status code either indicates success or describes an error or warning condition. Examine the status code from each call to an RFmx function to determine if an error has occurred.<br><br>To obtain a text description of the status code and additional information about the error condition, call the RFmxSpecAn_GetError function.<br><br>The general meaning of the status code is as follows:|

|**Value**|**Meaning**|
| :-: | :-: |
|0|Success|
|Positive Values|Warnings|
|Negative Values|Errors|

| :- | :- | :- |

# **RFmxSpecAn\_AMPMCfgDUTAverageInputPower**
int32 \_\_stdcall RFmxSpecAn\_AMPMCfgDUTAverageInputPower (niRFmxInstrHandle instrumentHandle, char selectorString[], float64 DUTAverageInputPower); 
## **Purpose**
Configures the average power, in dBm, of the signal at the device under test (DUT) input port.
## **Parameters**

|*Input*|||
| :- | :- | :- |
|Name|Type|Description|
|instrumentHandle|niRFmxInstrHandle|Identifies the RFmx session. You can obtain this parameter from the RFmxSpecAn_Initialize function.|
|selectorString|char[]|Comprises the signal name. If you do not specify the signal name, the default signal instance is used.<br><br>Example:<br><br>""<br><br>"signal::sig1"<br><br>You can use the RFmxSpecAn_BuildSignalString.|
|DUTAverageInputPower|float64|Specifies the average power, in dBm, of the signal at the DUT input port.|
## **Return Value**

|Name|Type|Description|
| :- | :- | :- |
|status|int32|Returns the status code of this operation. The status code either indicates success or describes an error or warning condition. Examine the status code from each call to an RFmx function to determine if an error has occurred.<br><br>To obtain a text description of the status code and additional information about the error condition, call the RFmxSpecAn_GetError function.<br><br>The general meaning of the status code is as follows:|

|**Value**|**Meaning**|
| :-: | :-: |
|0|Success|
|Positive Values|Warnings|
|Negative Values|Errors|

| :- | :- | :- |

# **RFmxSpecAn\_AMPMCfgReferenceWaveform**
int32 \_\_stdcall RFmxSpecAn\_AMPMCfgReferenceWaveform (niRFmxInstrHandle instrumentHandle, char selectorString[], float64 x0, float64 dx, NIComplexSingle referenceWaveform[], int32 arraySize, int32 idleDurationPresent, int32 signalType); 
## **Purpose**
Configures the reference waveform and its properties for the AMPM measurement.
## **Parameters**

|*Input*|||
| :- | :- | :- |
|Name|Type|Description|
|instrumentHandle|niRFmxInstrHandle|Identifies the RFmx session. You can obtain this parameter from the RFmxSpecAn_Initialize function.|
|selectorString|char[]|Comprises the signal name. If you do not specify the signal name, the default signal instance is used.<br><br>Example:<br><br>""<br><br>"signal::sig1"<br><br>You can use the RFmxSpecAn_BuildSignalString.|
|x0|float64|Specifies the start time, in seconds.|
|dx|float64|Specifies the sample duration, in seconds.|
|referenceWaveform|NIComplexSingle[]|Specifies the complex baseband samples, in volts.|
|arraySize|int32|Specifies the size of the **referenceWaveform** array.|
|idleDurationPresent|int32|Specifies whether the reference waveform contains an idle duration. |

|RFMXSPECAN\_VAL\_AMPM\_REFERENCE\_WAVEFORM\_IDLE\_DURATION\_PRESENT\_FALSE (0)|The reference waveform does not contain an idle duration. |
| :- | :- |
|RFMXSPECAN\_VAL\_AMPM\_REFERENCE\_WAVEFORM\_IDLE\_DURATION\_PRESENT\_TRUE (1)|The reference waveform contains an idle duration. |

| :- | :- | :- |
|signalType|int32|Specifies whether the reference waveform is a modulated signal or tones. |

|RFMXSPECAN\_VAL\_AMPM\_SIGNAL\_TYPE\_MODULATED (0)|The reference waveform is a cellular or connectivity standard signal. |
| :- | :- |
|RFMXSPECAN\_VAL\_AMPM\_SIGNAL\_TYPE\_TONES (1)|The reference waveform is a continuous signal of one or more tones. |

| :- | :- | :- |
## **Return Value**

|Name|Type|Description|
| :- | :- | :- |
|status|int32|Returns the status code of this operation. The status code either indicates success or describes an error or warning condition. Examine the status code from each call to an RFmx function to determine if an error has occurred.<br><br>To obtain a text description of the status code and additional information about the error condition, call the RFmxSpecAn_GetError function.<br><br>The general meaning of the status code is as follows:|

|**Value**|**Meaning**|
| :-: | :-: |
|0|Success|
|Positive Values|Warnings|
|Negative Values|Errors|

| :- | :- | :- |

# **RFmxSpecAn\_AMPMCfgReferenceWaveformSplit**
int32 \_\_stdcall RFmxSpecAn\_AMPMCfgReferenceWaveformSplit (niRFmxInstrHandle instrumentHandle, char selectorString[], float64 x0, float64 dx, float32 I[], float32 Q[], int32 arraySize, int32 idleDurationPresent, int32 signalType);
## **Purpose**
Configures the reference waveform and its attributes for the AMPM measurement.
## **Parameters**

|*Input*|||
| :- | :- | :- |
|Name|Type|Description|
|instrumentHandle|niRFmxInstrHandle|Identifies the RFmx session. You can obtain this parameter from the RFmxSpecAn_Initialize function.|
|selectorString|char[]|Comprises the signal name. If you do not specify the signal name, the default signal instance is used.<br><br>Example:<br><br>""<br><br>"signal::sig1"<br><br>You can use the RFmxSpecAn_BuildSignalString.|
|x0|float64|Specifies the start time, in seconds.|
|dx|float64|Specifies the sample duration, in seconds.|
|I|float32[]|Specifies the real part of complex baseband samples, in volts.|
|Q|float32[]|Specifies the imaginary part of complex baseband samples, in volts.|
|arraySize|int32|Specifies the size of I and Q array. |
|idleDurationPresent|int32|Specifies whether the reference waveform contains an idle duration. |

|RFMXSPECAN\_VAL\_AMPM\_REFERENCE\_WAVEFORM\_IDLE\_DURATION\_PRESENT\_FALSE (0)|The reference waveform does not contain an idle duration. |
| :- | :- |
|RFMXSPECAN\_VAL\_AMPM\_REFERENCE\_WAVEFORM\_IDLE\_DURATION\_PRESENT\_TRUE (1)|The reference waveform contains an idle duration. |

| :- | :- | :- |
|signalType|int32|Specifies whether the reference waveform is a modulated signal or tones. |

|RFMXSPECAN\_VAL\_AMPM\_SIGNAL\_TYPE\_MODULATED (0)|The reference waveform is a cellular or connectivity standard signal. |
| :- | :- |
|RFMXSPECAN\_VAL\_AMPM\_SIGNAL\_TYPE\_TONES (1)|The reference waveform is a continuous signal of one or more tones. |

| :- | :- | :- |
## **Return Value**

|Name|Type|Description|
| :- | :- | :- |

# **RFmxSpecAn\_AMPMCfgReferencePowerType**
int32 \_\_stdcall RFmxSpecAn\_AMPMCfgReferencePowerType" (niRFmxInstrHandle instrumentHandle, char selectorString[], int32 referencePowerType); 
## **Purpose**
Configures reference power used for AM to AM and AM to PM traces.
## **Parameters**

|*Input*|||
| :- | :- | :- |
|Name|Type|Description|
|instrumentHandle|niRFmxInstrHandle|Identifies the RFmx session. You can obtain this parameter from the RFmxSpecAn_Initialize function.|
|selectorString|char[]|Comprises the signal name. If you do not specify the signal name, the default signal instance is used.<br><br>Example:<br><br>""<br><br>"signal::sig1"<br><br>You can use the RFmxSpecAn_BuildSignalString.|
|averagingEnabled|int32|Specifies the reference power used for AM to AM and AM to PM traces. The default value is **Input**.|

|RFMXSPECAN\_VAL\_AMPM\_REFERENCE\_POWER\_TYPE\_INPUT (0)|The instantaneous powers at the input port of device under test (DUT) forms the x-axis of AM to AM and AM to PM traces. |
| :- | :- |
|RFMXSPECAN\_VAL\_AMPM\_REFERENCE\_POWER\_TYPE\_OUTPUT (1)|The instantaneous powers at the output port of DUT forms the x-axis of AM to AM and AM to PM traces. |

| :- | :- | :- |
## **Return Value**

|Name|Type|Description|
| :- | :- | :- |
|status|int32|Returns the status code of this operation. The status code either indicates success or describes an error or warning condition. Examine the status code from each call to an RFmx function to determine if an error has occurred.<br><br>To obtain a text description of the status code and additional information about the error condition, call the RFmxSpecAn_GetError function.<br><br>The general meaning of the status code is as follows:|

|**Value**|**Meaning**|
| :-: | :-: |
|0|Success|
|Positive Values|Warnings|
|Negative Values|Errors|

| :- | :- | :- |

# **RFmxSpecAn\_AMPMCfgAMToAMCurveFit**
int32 \_\_stdcall RFmxSpecAn\_AMPMCfgAMToAMCurveFit (niRFmxInstrHandle instrumentHandle, char selectorString[], int32 AMToAMCurveFitOrder, int32 AMToAMCurveFitType); 
## **Purpose**
Configures the degree of the polynomial and the cost-function for approximating the measured AM-to-AM response of the device under test (DUT). 
## **Parameters**

|*Input*|||
| :- | :- | :- |
|Name|Type|Description|
|instrumentHandle|niRFmxInstrHandle|Identifies the RFmx session. You can obtain this parameter from the RFmxSpecAn_Initialize function.|
|selectorString|char[]|Comprises the signal name. If you do not specify the signal name, the default signal instance is used.<br><br>Example:<br><br>""<br><br>"signal::sig1"<br><br>You can use the RFmxSpecAn_BuildSignalString.|
|AMToAMCurveFitOrder|int32|Specifies the degree of the polynomial used to approximate the AM-to-AM characteristic of the device under test. |
|AMToAMCurveFitType|int32|Specifies the polynomial approximation cost-function of the device under test AM-to-AM characteristic. |

|RFMXSPECAN\_VAL\_AMPM\_AM\_TO\_AM\_CURVE\_FIT\_TYPE\_LEAST\_SQUARE (0)|Minimizes the energy of the polynomial approximation error. |
| :- | :- |
|RFMXSPECAN\_VAL\_AMPM\_AM\_TO\_AM\_CURVE\_FIT\_TYPE\_LEAST\_ABSOLUTE\_RESIDUAL (1)|Minimizes the magnitude of the polynomial approximation error. |
|RFMXSPECAN\_VAL\_AMPM\_AM\_TO\_AM\_CURVE\_FIT\_TYPE\_BISQUARE (2)|Excludes the effect of data outliers while minimizing the energy of the polynomial approximation error. |

| :- | :- | :- |
## **Return Value**

|Name|Type|Description|
| :- | :- | :- |
|status|int32|Returns the status code of this operation. The status code either indicates success or describes an error or warning condition. Examine the status code from each call to an RFmx function to determine if an error has occurred.<br><br>To obtain a text description of the status code and additional information about the error condition, call the RFmxSpecAn_GetError function.<br><br>The general meaning of the status code is as follows:|

|**Value**|**Meaning**|
| :-: | :-: |
|0|Success|
|Positive Values|Warnings|
|Negative Values|Errors|

| :- | :- | :- |

# **RFmxSpecAn\_AMPMCfgAMToPMCurveFit**
int32 \_\_stdcall RFmxSpecAn\_AMPMCfgAMToPMCurveFit (niRFmxInstrHandle instrumentHandle, char selectorString[], int32 AMToPMCurveFitOrder, int32 AMToPMCurveFitType); 
## **Purpose**
Configures the degree of the polynomial and the cost-function, for approximating the measured AM-to-PM response of the device under test (DUT). 
## **Parameters**

|*Input*|||
| :- | :- | :- |
|Name|Type|Description|
|instrumentHandle|niRFmxInstrHandle|Identifies the RFmx session. You can obtain this parameter from the RFmxSpecAn_Initialize function.|
|selectorString|char[]|Comprises the signal name. If you do not specify the signal name, the default signal instance is used.<br><br>Example:<br><br>""<br><br>"signal::sig1"<br><br>You can use the RFmxSpecAn_BuildSignalString.|
|AMToPMCurveFitOrder|int32|Specifies the degree of the polynomial used to approximate the AM-to-PM characteristic of the device under test. |
|AMToPMCurveFitType|int32|Specifies the polynomial approximation cost-function of the device under test AM-to-PM characteristic. |

|RFMXSPECAN\_VAL\_AMPM\_AM\_TO\_PM\_CURVE\_FIT\_TYPE\_LEAST\_SQUARE (0)|Minimizes the energy of the polynomial approximation error. |
| :- | :- |
|RFMXSPECAN\_VAL\_AMPM\_AM\_TO\_PM\_CURVE\_FIT\_TYPE\_LEAST\_ABSOLUTE\_RESIDUAL (1)|Minimizes the magnitude of the polynomial approximation error. |
|RFMXSPECAN\_VAL\_AMPM\_AM\_TO\_PM\_CURVE\_FIT\_TYPE\_BISQUARE (2)|Excludes the effect of data outliers while minimizing the energy of the polynomial approximation error. |

| :- | :- | :- |
## **Return Value**

|Name|Type|Description|
| :- | :- | :- |
|status|int32|Returns the status code of this operation. The status code either indicates success or describes an error or warning condition. Examine the status code from each call to an RFmx function to determine if an error has occurred.<br><br>To obtain a text description of the status code and additional information about the error condition, call the RFmxSpecAn_GetError function.<br><br>The general meaning of the status code is as follows:|

|**Value**|**Meaning**|
| :-: | :-: |
|0|Success|
|Positive Values|Warnings|
|Negative Values|Errors|

| :- | :- | :- |

# **RFmxSpecAn\_AMPMCfgThreshold**
int32 \_\_stdcall RFmxSpecAn\_AMPMCfgThreshold (niRFmxInstrHandle instrumentHandle, char selectorString[], int32 thresholdEnabled, float64 thresholdLevel, int32 thresholdType); 
## **Purpose**
Configures the threshold level for the samples that need to be considered for the AMPM measurement. 
## **Parameters**

|*Input*|||
| :- | :- | :- |
|Name|Type|Description|
|instrumentHandle|niRFmxInstrHandle|Identifies the RFmx session. You can obtain this parameter from the RFmxSpecAn_Initialize function.|
|selectorString|char[]|Comprises the signal name. If you do not specify the signal name, the default signal instance is used.<br><br>Example:<br><br>""<br><br>"signal::sig1"<br><br>You can use the RFmxSpecAn_BuildSignalString.|
|thresholdEnabled|int32|Specifies whether to enable thresholding of the acquired samples to use for the measurement. |

|RFMXSPECAN\_VAL\_AMPM\_THRESHOLD\_ENABLED\_FALSE (0)|All samples are considered for the measurement. |
| :- | :- |
|RFMXSPECAN\_VAL\_AMPM\_THRESHOLD\_ENABLED\_TRUE (1)|The samples above the threshold level specified in the **thresholdLevel** parameter are considered for the measurement. |

| :- | :- | :- |
|thresholdLevel|float64|Specifies either the relative or absolute threshold power level based on the value of the **thresholdType** parameter. |
|thresholdType|int32|Specifies the reference for the power level used for thresholding. |

|RFMXSPECAN\_VAL\_AMPM\_THRESHOLD\_TYPE\_RELATIVE (0)|The threshold of the acquired samples is relative to the peak power, in dB. |
| :- | :- |
|RFMXSPECAN\_VAL\_AMPM\_THRESHOLD\_TYPE\_ABSOLUTE (1)|The threshold is the absolute power, in dBm. |

| :- | :- | :- |
## **Return Value**

|Name|Type|Description|
| :- | :- | :- |
|status|int32|Returns the status code of this operation. The status code either indicates success or describes an error or warning condition. Examine the status code from each call to an RFmx function to determine if an error has occurred.<br><br>To obtain a text description of the status code and additional information about the error condition, call the RFmxSpecAn_GetError function.<br><br>The general meaning of the status code is as follows:|

|**Value**|**Meaning**|
| :-: | :-: |
|0|Success|
|Positive Values|Warnings|
|Negative Values|Errors|

| :- | :- | :- |

# **RFmxSpecAn\_AMPMCfgAveraging**
int32 \_\_stdcall RFmxSpecAn\_AMPMCfgAveraging (niRFmxInstrHandle instrumentHandle, char selectorString[], int32 averagingEnabled, int32 averagingCount); 
## **Purpose**
Configures averaging for the AMPM measurement.
## **Parameters**

|*Input*|||
| :- | :- | :- |
|Name|Type|Description|
|instrumentHandle|niRFmxInstrHandle|Identifies the RFmx session. You can obtain this parameter from the RFmxSpecAn_Initialize function.|
|selectorString|char[]|Comprises the signal name. If you do not specify the signal name, the default signal instance is used.<br><br>Example:<br><br>""<br><br>"signal::sig1"<br><br>You can use the RFmxSpecAn_BuildSignalString.|
|averagingEnabled|int32|Specifies whether to enable averaging for the measurement.|

|RFMXSPECAN\_VAL\_AMPM\_AVERAGING\_ENABLED\_FALSE (0)|The measurement is performed on a single acquisition. |
| :- | :- |
|RFMXSPECAN\_VAL\_AMPM\_AVERAGING\_ENABLED\_TRUE (1)|The measurement uses the **averagingCount** parameter to calculate the number of acquisitions over which the measurement is averaged. |

| :- | :- | :- |
|averagingCount|int32|Specifies the number of acquisitions used for averaging when you set the **averagingEnabled** parameter to RFMXSPECAN\_VAL\_AMPM\_AVERAGING\_ENABLED\_TRUE.|
## **Return Value**

|Name|Type|Description|
| :- | :- | :- |
|status|int32|Returns the status code of this operation. The status code either indicates success or describes an error or warning condition. Examine the status code from each call to an RFmx function to determine if an error has occurred.<br><br>To obtain a text description of the status code and additional information about the error condition, call the RFmxSpecAn_GetError function.<br><br>The general meaning of the status code is as follows:|

|**Value**|**Meaning**|
| :-: | :-: |
|0|Success|
|Positive Values|Warnings|
|Negative Values|Errors|

| :- | :- | :- |

# **RFmxSpecAn\_AMPMCfgCompressionPoints**
int32 \_\_stdcall RFmxSpecAn\_AMPMCfgCompressionPoints( niRFmxInstrHandle instrumentHandle, char selectorString[], int32 compressionPointEnabled, float64 compressionLevel[], int32 arraySize ); 
## **Purpose**
Configures the threshold level for the samples that need to be considered for the AMPM measurement. 
## **Parameters**

|*Input*|||
| :- | :- | :- |
|Name|Type|Description|
|instrumentHandle|niRFmxInstrHandle|Identifies the RFmx session. You can obtain this parameter from the RFmxSpecAn_Initialize function.|
|selectorString|char[]|Comprises the signal name. If you do not specify the signal name, the default signal instance is used.<br><br>Example:<br><br>""<br><br>"signal::sig1"<br><br>You can use the RFmxSpecAn_BuildSignalString.|
|compressionPointEnabled|int32|Enables computation of compression points corresponding to the compression levels specified by the **Compression Level** parameter.|
|compressionLevel|float64[]|Specifies the compression levels for which the compression points are computed when the **Compression Point Enabled** parameter is set to **True**. This value is expressed in dB. |
|arraySize|int32|Specifies the size of the array. |
## **Return Value**

|Name|Type|Description|
| :- | :- | :- |
|status|int32|Returns the status code of this operation. The status code either indicates success or describes an error or warning condition. Examine the status code from each call to an RFmx function to determine if an error has occurred.<br><br>To obtain a text description of the status code and additional information about the error condition, call the RFmxSpecAn_GetError function.<br><br>The general meaning of the status code is as follows:|

|**Value**|**Meaning**|
| :-: | :-: |
|0|Success|
|Positive Values|Warnings|
|Negative Values|Errors|

| :- | :- | :- |

# DFD Configure

# **RFmxSpecAn\_DPDCfgMeasurementInterval**
int32 \_\_stdcall RFmxSpecAn\_DPDCfgMeasurementInterval (niRFmxInstrHandle instrumentHandle, char selectorString[], float64 measurementInterval); 
## **Purpose**
Specifies the duration, in seconds, of the reference waveform considered for the DPD measurement. When the reference waveform contains an idle duration, the DPD measurement neglects the idle samples in the reference waveform leading up to the start of the first active portion of the reference waveform.
## **Parameters**

|*Input*|||
| :- | :- | :- |
|Name|Type|Description|
|instrumentHandle|niRFmxInstrHandle|Identifies the RFmx session. You can obtain this parameter from the RFmxSpecAn_Initialize function.|
|selectorString|char[]|Comprises the signal name. If you do not specify the signal name, the default signal instance is used.<br><br>Example:<br><br>""<br><br>"signal::sig1"<br><br>You can use the RFmxSpecAn_BuildSignalString.|
|measurementInterval|float64|Specifies the acquisition time, in seconds, for the DPD measurement. This parameter also specifies the duration of the reference waveform considered for the DPD measurement. When the reference waveform contains an idle duration, the DPD measurement neglects the idle samples in the reference waveform leading up to the start of the first active portion of the reference waveform.|
## **Return Value**

|Name|Type|Description|
| :- | :- | :- |
|status|int32|Returns the status code of this operation. The status code either indicates success or describes an error or warning condition. Examine the status code from each call to an RFmx function to determine if an error has occurred.<br><br>To obtain a text description of the status code and additional information about the error condition, call the RFmxSpecAn_GetError function.<br><br>The general meaning of the status code is as follows:|

|**Value**|**Meaning**|
| :-: | :-: |
|0|Success|
|Positive Values|Warnings|
|Negative Values|Errors|

| :- | :- | :- |

# **RFmxSpecAn\_DPDCfgMeasurementSampleRate**
int32 \_\_stdcall RFmxSpecAn\_DPDCfgMeasurementSampleRate (niRFmxInstrHandle instrumentHandle, char selectorString[], int32 sampleRateMode, float64 sampleRate); 
## **Purpose**
Configures the acquisition sample rate, in samples per second (S/s), for the DPD measurement.
## **Parameters**

|*Input*|||
| :- | :- | :- |
|Name|Type|Description|
|instrumentHandle|niRFmxInstrHandle|Identifies the RFmx session. You can obtain this parameter from the RFmxSpecAn_Initialize function.|
|selectorString|char[]|Comprises the signal name. If you do not specify the signal name, the default signal instance is used.<br><br>Example:<br><br>""<br><br>"signal::sig1"<br><br>You can use the RFmxSpecAn_BuildSignalString.|
|sampleRateMode|int32|Specifies the acquisition sample rate configuration mode.|

|RFMXSPECAN\_VAL\_DPD\_MEASUREMENT\_SAMPLE\_RATE\_MODE\_USER (0)|The acquisition sample rate is defined by the value of the **sampleRate** parameter. |
| :- | :- |
|RFMXSPECAN\_VAL\_DPD\_MEASUREMENT\_SAMPLE\_RATE\_MODE\_REFERENCE\_WAVEFORM (1)|The acquisition sample rate is set to match the sample rate of the reference waveform.|

| :- | :- | :- |
|sampleRate|float64|Specifies the acquisition sample rate,in S/s, when you set the **sampleRateMode** parameter to RFMXSPECAN\_VAL\_DPD\_MEASUREMENT\_SAMPLE\_RATE\_MODE\_USER. |
## **Return Value**

|Name|Type|Description|
| :- | :- | :- |
|status|int32|Returns the status code of this operation. The status code either indicates success or describes an error or warning condition. Examine the status code from each call to an RFmx function to determine if an error has occurred.<br><br>To obtain a text description of the status code and additional information about the error condition, call the RFmxSpecAn_GetError function.<br><br>The general meaning of the status code is as follows:|

|**Value**|**Meaning**|
| :-: | :-: |
|0|Success|
|Positive Values|Warnings|
|Negative Values|Errors|

| :- | :- | :- |

# **RFmxSpecAn\_DPDCfgSynchronizationMethod**
int32 \_\_stdcall RFmxSpecAn\_DPDCfgSynchronizationMethod (niRFmxInstrHandle instrumentHandle, char selectorString[], int32 synchronizationMethod); 
## **Purpose**
Configures the synchronization method used to synchronize the reference waveform and acquired waveform.
## **Parameters**

|*Input*|||
| :- | :- | :- |
|Name|Type|Description|
|instrumentHandle|niRFmxInstrHandle|Identifies the RFmx session. You can obtain this parameter from the RFmxSpecAn_Initialize function.|
|selectorString|char[]|Comprises the signal name. If you do not specify the signal name, the default signal instance is used.<br><br>Example:<br><br>""<br><br>"signal::sig1"<br><br>You can use the RFmxSpecAn_BuildSignalString.|
|synchronizationMethod|int32|Specifies the method used for synchronization of acquired waveform with reference waveform.|

|RFMXSPECAN\_VAL\_DPD\_SYNCHRONIZATION\_METHOD\_DIRECT (0)|Synchronizes the acquired and reference waveforms assuming that sample rate is sufficient to prevent aliasing in intermediate operations. This method is recommended when the measurement sampling rate is high. |
| :- | :- |
|RFMXSPECAN\_VAL\_DPD\_SYNCHRONIZATION\_METHOD\_ALIAS\_PROTECTED (1)|Synchronizes the acquired and reference waveforms while ascertaining that intermediate operations are not impacted by aliasing. This method is recommended for non-contiguous carriers separated by a large gap, and/or when the measurement sampling rate is low. Refer to DPD concept help for more information. |

| :- | :- | :- |
## **Return Value**

|Name|Type|Description|
| :- | :- | :- |
|status|int32|Returns the status code of this operation. The status code either indicates success or describes an error or warning condition. Examine the status code from each call to an RFmx function to determine if an error has occurred.<br><br>To obtain a text description of the status code and additional information about the error condition, call the RFmxSpecAn_GetError function.<br><br>The general meaning of the status code is as follows:|

|**Value**|**Meaning**|
| :-: | :-: |
|0|Success|
|Positive Values|Warnings|
|Negative Values|Errors|

| :- | :- | :- |

# **RFmxSpecAn\_DPDCfgDUTAverageInputPower**
int32 \_\_stdcall RFmxSpecAn\_DPDCfgDUTAverageInputPower (niRFmxInstrHandle instrumentHandle, char selectorString[], float64 DUTAverageInputPower); 
## **Purpose**
Configures the average power, in dBm, of the signal at the device under test (DUT) input port.
## **Parameters**

|*Input*|||
| :- | :- | :- |
|Name|Type|Description|
|instrumentHandle|niRFmxInstrHandle|Identifies the RFmx session. You can obtain this parameter from the RFmxSpecAn_Initialize function.|
|selectorString|char[]|Comprises the signal name. If you do not specify the signal name, the default signal instance is used.<br><br>Example:<br><br>""<br><br>"signal::sig1"<br><br>You can use the RFmxSpecAn_BuildSignalString.|
|DUTAverageInputPower|float64|Specifies the average power, in dBm, of the signal at the DUT input port.|
## **Return Value**

|Name|Type|Description|
| :- | :- | :- |
|status|int32|Returns the status code of this operation. The status code either indicates success or describes an error or warning condition. Examine the status code from each call to an RFmx function to determine if an error has occurred.<br><br>To obtain a text description of the status code and additional information about the error condition, call the RFmxSpecAn_GetError function.<br><br>The general meaning of the status code is as follows:|

|**Value**|**Meaning**|
| :-: | :-: |
|0|Success|
|Positive Values|Warnings|
|Negative Values|Errors|

| :- | :- | :- |

# **RFmxSpecAn\_DPDCfgReferenceWaveform**
int32 \_\_stdcall RFmxSpecAn\_DPDCfgReferenceWaveform (niRFmxInstrHandle instrumentHandle, char selectorString[], float64 x0, float64 dx, NIComplexSingle referenceWaveform[], int32 arraySize, int32 idleDurationPresent, int32 signalType); 
## **Purpose**
Configures the complex baseband equivalent of the RF signal applied at the input port of the device under test (DUT) when performing the DPD measurement.
## **Parameters**

|*Input*|||
| :- | :- | :- |
|Name|Type|Description|
|instrumentHandle|niRFmxInstrHandle|Identifies the RFmx session. You can obtain this parameter from the RFmxSpecAn_Initialize function.|
|selectorString|char[]|Comprises the signal name. If you do not specify the signal name, the default signal instance is used.<br><br>Example:<br><br>""<br><br>"signal::sig1"<br><br>You can use the RFmxSpecAn_BuildSignalString.|
|x0|float64|Specifies the start time, in seconds.|
|dx|float64|Specifies the sample duration, in seconds.|
|referenceWaveform|NIComplexSingle[]|Specifies the complex baseband samples, as an array of voltage values. |
|arraySize|int32|Specifies the size of the **referenceWaveform** array.|
|idleDurationPresent|int32|Specifies whether the reference waveform contains an idle duration.|

|RFMXSPECAN\_VAL\_DPD\_REFERENCE\_WAVEFORM\_IDLE\_DURATION\_PRESENT\_FALSE (0)|The reference waveform does not contain an idle duration.|
| :- | :- |
|RFMXSPECAN\_VAL\_DPD\_REFERENCE\_WAVEFORM\_IDLE\_DURATION\_PRESENT\_TRUE (1)|The reference waveform contains an idle duration.|

| :- | :- | :- |
|signalType|int32|Specifies whether the reference waveform is a modulated signal or tones.|

|RFMXSPECAN\_VAL\_DPD\_SIGNAL\_TYPE\_MODULATED (0)|The reference waveform is a cellular or connectivity standard signal. |
| :- | :- |
|RFMXSPECAN\_VAL\_DPD\_SIGNAL\_TYPE\_TONES (1)|The reference waveform is a continuous signal of one or more tones.|

| :- | :- | :- |
## **Return Value**

|Name|Type|Description|
| :- | :- | :- |
|status|int32|Returns the status code of this operation. The status code either indicates success or describes an error or warning condition. Examine the status code from each call to an RFmx function to determine if an error has occurred.<br><br>To obtain a text description of the status code and additional information about the error condition, call the RFmxSpecAn_GetError function.<br><br>The general meaning of the status code is as follows:|

|**Value**|**Meaning**|
| :-: | :-: |
|0|Success|
|Positive Values|Warnings|
|Negative Values|Errors|

| :- | :- | :- |

# **RFmxSpecAn\_DPDCfgReferenceWaveformSplit**
int32 \_\_stdcall RFmxSpecAn\_DPDCfgReferenceWaveformSplit (niRFmxInstrHandle instrumentHandle, char selectorString[], float64 x0, float64 dx, float32 I[], float32 Q[], int32 arraySize, int32 idleDurationPresent, int32 signalType);
## **Purpose**
Configures the complex baseband equivalent of the RF signal applied at the input port of the DUT when performing the DPD measurement.
## **Parameters**

|*Input*|||
| :- | :- | :- |
|Name|Type|Description|
|instrumentHandle|niRFmxInstrHandle|Identifies the RFmx session. You can obtain this parameter from the RFmxSpecAn_Initialize function.|
|selectorString|char[]|Comprises the signal name. If you do not specify the signal name, the default signal instance is used.<br><br>Example:<br><br>""<br><br>"signal::sig1"<br><br>You can use the RFmxSpecAn_BuildSignalString.|
|x0|float64|Specifies the start time, in seconds.|
|dx|float64|Specifies the sample duration, in seconds.|
|I|float32[]|Specifies the real part of complex baseband samples, in volts.|
|Q|float32[]|Specifies the imaginary part of complex baseband samples, in volts.|
|arraySize|int32|Specifies the size of I and Q array. |
|idleDurationPresent|int32|Specifies whether the reference waveform contains an idle duration.|

|RFMXSPECAN\_VAL\_DPD\_REFERENCE\_WAVEFORM\_IDLE\_DURATION\_PRESENT\_FALSE (0)|The reference waveform does not contain an idle duration.|
| :- | :- |
|RFMXSPECAN\_VAL\_DPD\_REFERENCE\_WAVEFORM\_IDLE\_DURATION\_PRESENT\_TRUE (1)|The reference waveform contains an idle duration.|

| :- | :- | :- |
|signalType|int32|Specifies whether the reference waveform is a modulated signal or tones.|

|RFMXSPECAN\_VAL\_DPD\_SIGNAL\_TYPE\_MODULATED (0)|The reference waveform is a cellular or connectivity standard signal. |
| :- | :- |
|RFMXSPECAN\_VAL\_DPD\_SIGNAL\_TYPE\_TONES (1)|The reference waveform is a continuous signal of one or more tones.|

| :- | :- | :- |
## **Return Value**

|Name|Type|Description|
| :- | :- | :- |

# **RFmxSpecAn\_DPDCfgDPDModel**
int32 \_\_stdcall RFmxSpecAn\_DPDCfgDPDModel (niRFmxInstrHandle instrumentHandle, char selectorString[], int32 DPDModel); 
## **Purpose**
Configures the DPD model used by the DPD measurement.
## **Parameters**

|*Input*|||
| :- | :- | :- |
|Name|Type|Description|
|instrumentHandle|niRFmxInstrHandle|Identifies the RFmx session. You can obtain this parameter from the RFmxSpecAn_Initialize function.|
|selectorString|char[]|Comprises the signal name. If you do not specify the signal name, the default signal instance is used.<br><br>Example:<br><br>""<br><br>"signal::sig1"<br><br>You can use the RFmxSpecAn_BuildSignalString.|
|DPDModel|int32|Specifies the DPD model used by the DPD measurement.|

|RFMXSPECAN\_VAL\_DPD\_APPLY\_DPD\_USER\_DPD\_MODEL\_LOOKUP\_TABLE (0)|This model computes the complex gain coefficients applied to linearize systems with negligible memory effects. |
| :- | :- |
|RFMXSPECAN\_VAL\_DPD\_APPLY\_DPD\_USER\_DPD\_MODEL\_MEMORY\_POLYNOMIAL (1)|This model computes the memory polynomial predistortion coefficients used to linearize systems with moderate memory effects. |
|RFMXSPECAN\_VAL\_DPD\_APPLY\_DPD\_USER\_DPD\_MODEL\_GENERALIZED\_MEMORY\_POLYNOMIAL (2)|This model computes the generalized memory polynomial predistortion coefficients used to linearize systems with significant memory effects. |

| :- | :- | :- |
## **Return Value**

|Name|Type|Description|
| :- | :- | :- |
|status|int32|Returns the status code of this operation. The status code either indicates success or describes an error or warning condition. Examine the status code from each call to an RFmx function to determine if an error has occurred.<br><br>To obtain a text description of the status code and additional information about the error condition, call the RFmxSpecAn_GetError function.<br><br>The general meaning of the status code is as follows:|

|**Value**|**Meaning**|
| :-: | :-: |
|0|Success|
|Positive Values|Warnings|
|Negative Values|Errors|

| :- | :- | :- |

# **RFmxSpecAn\_DPDCfgLookupTableStepSize**
int32 \_\_stdcall RFmxSpecAn\_DPDCfgLookupTableStepSize (niRFmxInstrHandle instrumentHandle, char selectorString[], float64 stepSize); 
## **Purpose**
Configures the step size, in dB, of input power levels in the predistortion lookup table when you set the RFMXSPECAN_ATTR_DPD_MODEL attribute to RFMXSPECAN\_VAL\_DPD\_MODEL\_LOOKUP\_TABLE.
## **Parameters**

|*Input*|||
| :- | :- | :- |
|Name|Type|Description|
|instrumentHandle|niRFmxInstrHandle|Identifies the RFmx session. You can obtain this parameter from the RFmxSpecAn_Initialize function.|
|selectorString|char[]|Comprises the signal name. If you do not specify the signal name, the default signal instance is used.<br><br>Example:<br><br>""<br><br>"signal::sig1"<br><br>You can use the RFmxSpecAn_BuildSignalString.|
|stepSize|float64|Specifies the step size, in dB, of the input power levels in the predistortion lookup table when you set the RFMXSPECAN\_ATTR\_DPD\_MODEL attribute to RFMXSPECAN\_VAL\_DPD\_MODEL\_LOOKUP\_TABLE.|
## **Return Value**

|Name|Type|Description|
| :- | :- | :- |
|status|int32|Returns the status code of this operation. The status code either indicates success or describes an error or warning condition. Examine the status code from each call to an RFmx function to determine if an error has occurred.<br><br>To obtain a text description of the status code and additional information about the error condition, call the RFmxSpecAn_GetError function.<br><br>The general meaning of the status code is as follows:|

|**Value**|**Meaning**|
| :-: | :-: |
|0|Success|
|Positive Values|Warnings|
|Negative Values|Errors|

| :- | :- | :- |

# **RFmxSpecAn\_DPDCfgLookupTableAMToAMCurveFit**
int32 \_\_stdcall RFmxSpecAn\_DPDCfgLookupTableAMToAMCurveFit (niRFmxInstrHandle instrumentHandle, char selectorString[], int32 AMToAMCurveFitOrder, int32 AMToAMCurveFitType); 
## **Purpose**
Configures the degree of the polynomial and the approximation method used for polynomial approximation of the AM-to-AM response of the device under test (DUT) when you set the RFMXSPECAN_ATTR_DPD_MODEL attribute to RFMXSPECAN\_VAL\_DPD\_MODEL\_LOOKUP\_TABLE.
## **Parameters**

|*Input*|||
| :- | :- | :- |
|Name|Type|Description|
|instrumentHandle|niRFmxInstrHandle|Identifies the RFmx session. You can obtain this parameter from the RFmxSpecAn_Initialize function.|
|selectorString|char[]|Comprises the signal name. If you do not specify the signal name, the default signal instance is used.<br><br>Example:<br><br>""<br><br>"signal::sig1"<br><br>You can use the RFmxSpecAn_BuildSignalString.|
|AMToAMCurveFitOrder|int32|Specifies the degree of the polynomial used to approximate the AM-to-AM characteristic of the DUT when you set the RFMXSPECAN\_ATTR\_DPD\_MODEL attribute to RFMXSPECAN\_VAL\_DPD\_MODEL\_LOOKUP\_TABLE. |
|AMToAMCurveFitType|int32|Specifies the cost-function for polynomial approximation of the AM-to-AM characteristic of the DUT when you set the RFMXSPECAN\_ATTR\_DPD\_MODEL attribute to RFMXSPECAN\_VAL\_DPD\_MODEL\_LOOKUP\_TABLE.|

|RFMXSPECAN\_VAL\_DPD\_LOOKUP\_TABLE\_AM\_TO\_AM\_CURVE\_FIT\_TYPE\_LEAST\_SQUARE (0)|Minimizes the energy of the polynomial approximation error.|
| :- | :- |
|RFMXSPECAN\_VAL\_DPD\_LOOKUP\_TABLE\_AM\_TO\_AM\_CURVE\_FIT\_TYPE\_LEAST\_ABSOLUTE\_RESIDUAL (1)|Minimizes the magnitude of the polynomial approximation error.|
|RFMXSPECAN\_VAL\_DPD\_LOOKUP\_TABLE\_AM\_TO\_AM\_CURVE\_FIT\_TYPE\_BISQUARE (2)|Excludes the effect of data outliers while minimizing the energy of the polynomial approximation error. |

| :- | :- | :- |
## **Return Value**

|Name|Type|Description|
| :- | :- | :- |
|status|int32|Returns the status code of this operation. The status code either indicates success or describes an error or warning condition. Examine the status code from each call to an RFmx function to determine if an error has occurred.<br><br>To obtain a text description of the status code and additional information about the error condition, call the RFmxSpecAn_GetError function.<br><br>The general meaning of the status code is as follows:|

|**Value**|**Meaning**|
| :-: | :-: |
|0|Success|
|Positive Values|Warnings|
|Negative Values|Errors|

| :- | :- | :- |

# **RFmxSpecAn\_DPDCfgLookupTableAMToPMCurveFit**
int32 \_\_stdcall RFmxSpecAn\_DPDCfgLookupTableAMToPMCurveFit (niRFmxInstrHandle instrumentHandle, char selectorString[], int32 AMToPMCurveFitOrder, int32 AMToPMCurveFitType); 
## **Purpose**
Configures the degree of the polynomial and the approximation method used for polynomial approximation of the AM-to-PM response of the device under test (DUT) when you set the RFMXSPECAN_ATTR_DPD_MODEL attribute to RFMXSPECAN\_VAL\_DPD\_MODEL\_LOOKUP\_TABLE.
## **Parameters**

|*Input*|||
| :- | :- | :- |
|Name|Type|Description|
|instrumentHandle|niRFmxInstrHandle|Identifies the RFmx session. You can obtain this parameter from the RFmxSpecAn_Initialize function.|
|selectorString|char[]|Comprises the signal name. If you do not specify the signal name, the default signal instance is used.<br><br>Example:<br><br>""<br><br>"signal::sig1"<br><br>You can use the RFmxSpecAn_BuildSignalString.|
|AMToPMCurveFitOrder|int32|Specifies the degree of the polynomial used to approximate the AM-to-PM characteristic of the device under test when you set the RFMXSPECAN\_ATTR\_DPD\_MODEL attribute to RFMXSPECAN\_VAL\_DPD\_MODEL\_LOOKUP\_TABLE.|
|AMToPMCurveFitType|int32|Specifies the cost-function for polynomial approximation of the AM-to-PM characteristic of the device under test when you set the RFMXSPECAN\_ATTR\_DPD\_MODEL attribute to RFMXSPECAN\_VAL\_DPD\_MODEL\_LOOKUP\_TABLE.|

|RFMXSPECAN\_VAL\_DPD\_LOOKUP\_TABLE\_AM\_TO\_PM\_CURVE\_FIT\_TYPE\_LEAST\_SQUARE (0)|Minimizes the energy of the polynomial approximation error.|
| :- | :- |
|RFMXSPECAN\_VAL\_DPD\_LOOKUP\_TABLE\_AM\_TO\_PM\_CURVE\_FIT\_TYPE\_LEAST\_ABSOLUTE\_RESIDUAL (1)|Minimizes the magnitude of the polynomial approximation error.|
|RFMXSPECAN\_VAL\_DPD\_LOOKUP\_TABLE\_AM\_TO\_PM\_CURVE\_FIT\_TYPE\_BISQUARE (2)|Excludes the effect of data outliers while minimizing the energy of the polynomial approximation error. |

| :- | :- | :- |
## **Return Value**

|Name|Type|Description|
| :- | :- | :- |
|status|int32|Returns the status code of this operation. The status code either indicates success or describes an error or warning condition. Examine the status code from each call to an RFmx function to determine if an error has occurred.<br><br>To obtain a text description of the status code and additional information about the error condition, call the RFmxSpecAn_GetError function.<br><br>The general meaning of the status code is as follows:|

|**Value**|**Meaning**|
| :-: | :-: |
|0|Success|
|Positive Values|Warnings|
|Negative Values|Errors|

| :- | :- | :- |

# **RFmxSpecAn\_DPDCfgLookupTableThreshold**
int32 \_\_stdcall RFmxSpecAn\_DPDCfgLookupTableThreshold (niRFmxInstrHandle instrumentHandle, char selectorString[], int32 thresholdEnabled, float64 thresholdLevel, int32 thresholdType); 
## **Purpose**
Configures the threshold level for the samples considered for the DPD measurement when you set the RFMXSPECAN_ATTR_DPD_MODEL attribute to RFMXSPECAN\_VAL\_DPD\_MODEL\_LOOKUP\_TABLE. Set the **thresholdEnabled** parameter to RFMXSPECAN\_VAL\_DPD\_LOOKUP\_TABLE\_THRESHOLD\_ENABLED\_TRUE to reject low-power signals affected by noise and distortion.
## **Parameters**

|*Input*|||
| :- | :- | :- |
|Name|Type|Description|
|instrumentHandle|niRFmxInstrHandle|Identifies the RFmx session. You can obtain this parameter from the RFmxSpecAn_Initialize function.|
|selectorString|char[]|Comprises the signal name. If you do not specify the signal name, the default signal instance is used.<br><br>Example:<br><br>""<br><br>"signal::sig1"<br><br>You can use the RFmxSpecAn_BuildSignalString.|
|thresholdEnabled|int32|Specifies whether to enable thresholding of the acquired samples.|

|RFMXSPECAN\_VAL\_DPD\_LOOKUP\_TABLE\_THRESHOLD\_ENABLED\_FALSE (0)|All samples are considered for the measurement. |
| :- | :- |
|RFMXSPECAN\_VAL\_DPD\_LOOKUP\_TABLE\_THRESHOLD\_ENABLED\_TRUE (1)|The samples above the threshold level specified in the **thresholdLevel** parameter are considered for the measurement. |

| :- | :- | :- |
|thresholdLevel|float64|Specifies either the relative or absolute threshold power level based on the value of the **thresholdType** parameter. |
|thresholdType|int32|Specifies the reference for the power level used for thresholding.|

|RFMXSPECAN\_VAL\_DPD\_LOOKUP\_TABLE\_THRESHOLD\_TYPE\_RELATIVE (0)|The threshold of the acquired samples is relative to the peak power, in dB. |
| :- | :- |
|RFMXSPECAN\_VAL\_DPD\_LOOKUP\_TABLE\_THRESHOLD\_TYPE\_ABSOLUTE (1)|The threshold is the absolute power, in dBm. |

| :- | :- | :- |
## **Return Value**

|Name|Type|Description|
| :- | :- | :- |
|status|int32|Returns the status code of this operation. The status code either indicates success or describes an error or warning condition. Examine the status code from each call to an RFmx function to determine if an error has occurred.<br><br>To obtain a text description of the status code and additional information about the error condition, call the RFmxSpecAn_GetError function.<br><br>The general meaning of the status code is as follows:|

|**Value**|**Meaning**|
| :-: | :-: |
|0|Success|
|Positive Values|Warnings|
|Negative Values|Errors|

| :- | :- | :- |

# **RFmxSpecAn\_DPDCfgLookupTableType**
int32 \_\_stdcall RFmxSpecAn\_DPDCfgLookupTableType (niRFmxInstrHandle instrumentHandle, char selectorString[], int32 lookupTableType);
## **Purpose**
Configures the type of DPD Lookup Table.
## **Parameters**

|*Input*|||
| :- | :- | :- |
|Name|Type|Description|
|instrumentHandle|niRFmxInstrHandle|Identifies the RFmx session. You can obtain this parameter from the RFmxSpecAn_Initialize function.|
|selectorString|char[]|Comprises the signal name. If you do not specify the signal name, the default signal instance is used.<br><br>Example:<br><br>""<br><br>"signal::sig1"<br><br>You can use the RFmxSpecAn_BuildSignalString.|
|lookupTableType|int32|Specifies the type of the DPD lookup table (LUT). |

|RFMXSPECAN\_VAL\_DPD\_LOOKUP\_TABLE\_TYPE\_LOG (0) |Input powers in the LUT are specified in dBm.|
| :- | :- |
|RFMXSPECAN\_VAL\_DPD\_LOOKUP\_TABLE\_TYPE\_LINEAR (1) |Input powers in the LUT are specified in watts.|

| :- | :- | :- |
## **Return Value**

|Name|Type|Description|
| :- | :- | :- |
|status|int32|Returns the status code of this operation. The status code either indicates success or describes an error or warning condition. Examine the status code from each call to an RFmx function to determine if an error has occurred.<br><br>To obtain a text description of the status code and additional information about the error condition, call the RFmxSpecAn_GetError function.<br><br>The general meaning of the status code is as follows:|

|**Value**|**Meaning**|
| :-: | :-: |
|0|Success|
|Positive Values|Warnings|
|Negative Values|Errors|

| :- | :- | :- |

# **RFmxSpecAn\_DPDCfgMemoryPolynomial**
int32 \_\_stdcall RFmxSpecAn\_DPDCfgMemoryPolynomial (niRFmxInstrHandle instrumentHandle, char selectorString[], int32 memoryPolynomialOrder, int32 memoryPolynomialMemoryDepth); 
## **Purpose**
Configures the order and memory depth of the DPD polynomial when you set the RFMXSPECAN_ATTR_DPD_MODEL attribute to RFMXSPECAN\_VAL\_DPD\_MODEL\_MEMORY\_POLYNOMIAL or RFMXSPECAN\_VAL\_DPD\_MODEL\_GENERALIZED\_MEMORY\_POLYNOMIAL.
## **Parameters**

|*Input*|||
| :- | :- | :- |
|Name|Type|Description|
|instrumentHandle|niRFmxInstrHandle|Identifies the RFmx session. You can obtain this parameter from the RFmxSpecAn_Initialize function.|
|selectorString|char[]|Comprises the signal name. If you do not specify the signal name, the default signal instance is used.<br><br>Example:<br><br>""<br><br>"signal::sig1"<br><br>You can use the RFmxSpecAn_BuildSignalString.|
|memoryPolynomialOrder|int32|Specifies the order of the DPD polynomial when you set the RFMXSPECAN\_ATTR\_DPD\_MODEL attribute to RFMXSPECAN\_VAL\_DPD\_MODEL\_MEMORY\_POLYNOMIAL or RFMXSPECAN\_VAL\_DPD\_MODEL\_GENERALIZED\_MEMORY\_POLYNOMIAL. This value corresponds to *Ka* in the equation for the generalized memory polynomial.|
|memoryPolynomialMemoryDepth|int32|Specifies the memory depth of the DPD polynomial when you set the RFMXSPECAN\_ATTR\_DPD\_MODEL attribute to RFMXSPECAN\_VAL\_DPD\_MODEL\_MEMORY\_POLYNOMIAL or RFMXSPECAN\_VAL\_DPD\_MODEL\_GENERALIZED\_MEMORY\_POLYNOMIAL. This value corresponds to *Qa* in the equation for the generalized memory polynomial.|
## **Return Value**

|Name|Type|Description|
| :- | :- | :- |
|status|int32|Returns the status code of this operation. The status code either indicates success or describes an error or warning condition. Examine the status code from each call to an RFmx function to determine if an error has occurred.<br><br>To obtain a text description of the status code and additional information about the error condition, call the RFmxSpecAn_GetError function.<br><br>The general meaning of the status code is as follows:|

|**Value**|**Meaning**|
| :-: | :-: |
|0|Success|
|Positive Values|Warnings|
|Negative Values|Errors|

| :- | :- | :- |

# **RFmxSpecAn\_DPDCfgGeneralizedMemoryPolynomialCrossTerms**
int32 \_\_stdcall RFmxSpecAn\_DPDCfgGeneralizedMemoryPolynomialCrossTerms (niRFmxInstrHandle instrumentHandle, char selectorString[], int32 memoryPolynomialLeadOrder, int32 memoryPolynomialLagOrder, int32 memoryPolynomialLeadMemoryDepth, int32 memoryPolynomialLagMemoryDepth, int32 memoryPolynomialMaximumLead, int32 memoryPolynomialMaximumLag); 
## **Purpose**
Configures the cross terms of the generalized memory polynomial when you set the RFMXSPECAN_ATTR_DPD_MODEL function to configure the normal terms in the DPD polynomial and the cross terms when you set the RFMXSPECAN\_ATTR\_DPD\_MODEL attribute to RFMXSPECAN\_VAL\_DPD\_MODEL\_GENERALIZED\_MEMORY\_POLYNOMIAL.
## **Parameters**

|*Input*|||
| :- | :- | :- |
|Name|Type|Description|
|instrumentHandle|niRFmxInstrHandle|Identifies the RFmx session. You can obtain this parameter from the RFmxSpecAn_Initialize function.|
|selectorString|char[]|Comprises the signal name. If you do not specify the signal name, the default signal instance is used.<br><br>Example:<br><br>""<br><br>"signal::sig1"<br><br>You can use the RFmxSpecAn_BuildSignalString.|
|memoryPolynomialLeadOrder|int32|Specifies the lead order cross term of the DPD polynomial when you set the RFMXSPECAN\_ATTR\_DPD\_MODEL attribute to RFMXSPECAN\_VAL\_DPD\_MODEL\_GENERALIZED\_MEMORY\_POLYNOMIAL. This value corresponds to *Kc* in the equation for the generalized memory polynomial. |
|memoryPolynomialLagOrder|int32|Specifies the lag order cross term of the DPD polynomial when you set the RFMXSPECAN\_ATTR\_DPD\_MODEL attribute to RFMXSPECAN\_VAL\_DPD\_MODEL\_GENERALIZED\_MEMORY\_POLYNOMIAL. This value corresponds to *Kb* in the equation for the generalized memory polynomial. |
|memoryPolynomialLeadMemoryDepth|int32|Specifies the lead memory depth cross term of the DPD polynomial when you set the RFMXSPECAN\_ATTR\_DPD\_MODEL attribute to RFMXSPECAN\_VAL\_DPD\_MODEL\_GENERALIZED\_MEMORY\_POLYNOMIAL. This value corresponds to *Qc* in the equation for the generalized memory polynomial. The value of this parameter must be greater than or equal to the value of the **memoryPolynomialMaximumLead** parameter.|
|memoryPolynomialLagMemoryDepth|int32|Specifies the lag memory depth cross term of the DPD polynomial when you set the RFMXSPECAN\_ATTR\_DPD\_MODEL attribute to RFMXSPECAN\_VAL\_DPD\_MODEL\_GENERALIZED\_MEMORY\_POLYNOMIAL. This value corresponds to *Qb* in the equation for the generalized memory polynomial.|
|memoryPolynomialMaximumLead|int32|Specifies the maximum lead stagger cross term of the DPD polynomial when you set the RFMXSPECAN\_ATTR\_DPD\_MODEL attribute to RFMXSPECAN\_VAL\_DPD\_MODEL\_GENERALIZED\_MEMORY\_POLYNOMIAL. This value corresponds to *Mc* in the equation for the generalized memory polynomial.|
|memoryPolynomialMaximumLag|int32|Specifies the maximum lag stagger cross term of the DPD polynomial when you set the RFMXSPECAN\_ATTR\_DPD\_MODEL attribute to RFMXSPECAN\_VAL\_DPD\_MODEL\_GENERALIZED\_MEMORY\_POLYNOMIAL. This value corresponds to *Mb* in the equation for the generalized memory polynomial.|
## **Return Value**

|Name|Type|Description|
| :- | :- | :- |
|status|int32|Returns the status code of this operation. The status code either indicates success or describes an error or warning condition. Examine the status code from each call to an RFmx function to determine if an error has occurred.<br><br>To obtain a text description of the status code and additional information about the error condition, call the RFmxSpecAn_GetError function.<br><br>The general meaning of the status code is as follows:|

|**Value**|**Meaning**|
| :-: | :-: |
|0|Success|
|Positive Values|Warnings|
|Negative Values|Errors|

| :- | :- | :- |

# **RFmxSpecAn\_DPDCfgIterativeDPDEnabled**
int32 \_\_stdcall RFmxSpecAn\_DPDCfgIterativeDPDEnabled (niRFmxInstrHandle instrumentHandle, char selectorString[], int32 iterativeDPDEnabled); 
## **Purpose**
Configures the iterative computation of the DPD polynomial in accordance with the [indirect-learning architecture](javascript:LaunchHelp\('rfmxspecan.chm', 'DPD.html'\)) when you set the RFMXSPECAN_ATTR_DPD_MODEL attribute to RFMXSPECAN\_VAL\_DPD\_MODEL\_MEMORY\_POLYNOMIAL or RFMXSPECAN\_VAL\_DPD\_MODEL\_GENERALIZED\_MEMORY\_POLYNOMIAL.
## **Parameters**

|*Input*|||
| :- | :- | :- |
|Name|Type|Description|
|instrumentHandle|niRFmxInstrHandle|Identifies the RFmx session. You can obtain this parameter from the RFmxSpecAn_Initialize function.|
|selectorString|char[]|Comprises the signal name. If you do not specify the signal name, the default signal instance is used.<br><br>Example:<br><br>""<br><br>"signal::sig1"<br><br>You can use the RFmxSpecAn_BuildSignalString.|
|iterativeDPDEnabled|int32|Specifies whether to enable iterative computation of the DPD results DPD polynomial using the indirect-learning architecture.|

|RFMXSPECAN\_VAL\_DPD\_ITERATIVE\_DPD\_ENABLED\_FALSE (0)|The DPD results DPD polynomial is computed without considering the value of the DPD previous DPD polynomial. |
| :- | :- |
|RFMXSPECAN\_VAL\_DPD\_ITERATIVE\_DPD\_ENABLED\_TRUE (1)|The DPD Results DPD polynomial is computed based on the value of the DPD previous DPD polynomial. |

| :- | :- | :- |
## **Return Value**

|Name|Type|Description|
| :- | :- | :- |
|status|int32|Returns the status code of this operation. The status code either indicates success or describes an error or warning condition. Examine the status code from each call to an RFmx function to determine if an error has occurred.<br><br>To obtain a text description of the status code and additional information about the error condition, call the RFmxSpecAn_GetError function.<br><br>The general meaning of the status code is as follows:|

|**Value**|**Meaning**|
| :-: | :-: |
|0|Success|
|Positive Values|Warnings|
|Negative Values|Errors|

| :- | :- | :- |

# **RFmxSpecAn\_DPDCfgPreviousDPDPolynomial**
int32 \_\_stdcall RFmxSpecAn\_DPDCfgPreviousDPDPolynomial (niRFmxInstrHandle instrumentHandle, char selectorString[], NIComplexSingle previousDPDPolynomial[], int32 arraySize); 
## **Purpose**
Configures the previous DPD polynomial when you set the RFMXSPECAN_ATTR_DPD_MODEL attribute to RFMXSPECAN\_VAL\_DPD\_ITERATIVE\_DPD\_ENABLED\_TRUE to apply the previous DPD polynomial on the reference waveform. This reference waveform is used to compute the value of the DPD polynomial for the current iteration.
## **Parameters**

|*Input*|||
| :- | :- | :- |
|Name|Type|Description|
|instrumentHandle|niRFmxInstrHandle|Identifies the RFmx session. You can obtain this parameter from the RFmxSpecAn_Initialize function.|
|selectorString|char[]|Comprises the signal name. If you do not specify the signal name, the default signal instance is used.<br><br>Example:<br><br>""<br><br>"signal::sig1"<br><br>You can use the RFmxSpecAn_BuildSignalString.|
|previousDPDPolynomial|NIComplexSingle[]|Specifies an array of values for the previous DPD polynomial.|
|arraySize|int32|Specifies the size of the **previousDPDPolynomial** array.|
## **Return Value**

|Name|Type|Description|
| :- | :- | :- |
|status|int32|Returns the status code of this operation. The status code either indicates success or describes an error or warning condition. Examine the status code from each call to an RFmx function to determine if an error has occurred.<br><br>To obtain a text description of the status code and additional information about the error condition, call the RFmxSpecAn_GetError function.<br><br>The general meaning of the status code is as follows:|

|**Value**|**Meaning**|
| :-: | :-: |
|0|Success|
|Positive Values|Warnings|
|Negative Values|Errors|

| :- | :- | :- |

# **RFmxSpecAn\_DPDCfgPreviousDPDPolynomialSplit**
int32 \_\_stdcall RFmxSpecAn\_DPDCfgPreviousDPDPolynomialSplit (niRFmxInstrHandle instrumentHandle, char selectorString[], float32 I[], float32 Q[], int32 arraySize);
## **Purpose**
Configures the previous DPD polynomial when you set the RFMXSPECAN_ATTR_DPD_MODEL attribute to RFMXSPECAN\_VAL\_DPD\_MODEL\_MEMORY\_POLYNOMIAL or RFMXSPECAN\_VAL\_DPD\_MODEL\_GENERALIZED\_MEMORY\_POLYNOMIAL. Set the Iterative DPD Enabled attribute to **true**, to apply the previous DPD polynomial on the reference waveform, which is used to compute the value of the DPD polynomial for the current iteration.
## **Parameters**

|*Input*|||
| :- | :- | :- |
|Name|Type|Description|
|instrumentHandle|niRFmxInstrHandle|Identifies the RFmx session. You can obtain this parameter from the RFmxSpecAn_Initialize function.|
|selectorString|char[]|Comprises the signal name. If you do not specify the signal name, the default signal instance is used.<br><br>Example:<br><br>""<br><br>"signal::sig1"<br><br>You can use the RFmxSpecAn_BuildSignalString.|
|I|float32[]|Specifies the real part of an array of values for the previous DPD polynomial.|
|Q|float32[]|Specifies the imaginary part of an array of values for the previous DPD polynomial.|
|arraySize|int32|Specifies the size of I and Q array.|
## **Return Value**

|Name|Type|Description|
| :- | :- | :- |

# **RFmxSpecAn\_DPDCfgAveraging**
int32 \_\_stdcall RFmxSpecAn\_DPDCfgAveraging (niRFmxInstrHandle instrumentHandle, char selectorString[], int32 averagingEnabled, int32 averagingCount); 
## **Purpose**
Configures averaging for the DPD measurement.
## **Parameters**

|*Input*|||
| :- | :- | :- |
|Name|Type|Description|
|instrumentHandle|niRFmxInstrHandle|Identifies the RFmx session. You can obtain this parameter from the RFmxSpecAn_Initialize function.|
|selectorString|char[]|Comprises the signal name. If you do not specify the signal name, the default signal instance is used.<br><br>Example:<br><br>""<br><br>"signal::sig1"<br><br>You can use the RFmxSpecAn_BuildSignalString.|
|averagingEnabled|int32|Specifies whether to enable averaging for the measurement.|

|RFMXSPECAN\_VAL\_DPD\_AVERAGING\_ENABLED\_FALSE (0)|The measurement is performed on a single acquisition. |
| :- | :- |
|RFMXSPECAN\_VAL\_DPD\_AVERAGING\_ENABLED\_TRUE (1)|The measurement uses the **averagingCount** parameter to calculate the number of acquisitions over which the measurement is averaged. |

| :- | :- | :- |
|averagingCount|int32|Specifies the number of acquisitions used for averaging when you set the **averagingEnabled** parameter to RFMXSPECAN\_VAL\_DPD\_AVERAGING\_ENABLED\_TRUE.|
## **Return Value**

|Name|Type|Description|
| :- | :- | :- |
|status|int32|Returns the status code of this operation. The status code either indicates success or describes an error or warning condition. Examine the status code from each call to an RFmx function to determine if an error has occurred.<br><br>To obtain a text description of the status code and additional information about the error condition, call the RFmxSpecAn_GetError function.<br><br>The general meaning of the status code is as follows:|

|**Value**|**Meaning**|
| :-: | :-: |
|0|Success|
|Positive Values|Warnings|
|Negative Values|Errors|

| :- | :- | :- |

# **RFmxSpecAn\_DPDApplyPreDPDSignalConditioning**
int32 \_\_stdcall RFmxSpecAn\_DPDApplyPreDPDSignalConditioning (niRFmxInstrHandle instrumentHandle, char selectorString[], float64 x0In, float64 dxIn, NIComplexSingle waveformIn[], int32 arraySizeIn, int32 idleDurationPresent, float64\* x0Out, float64\* dxOut, NIComplexSingle waveformOut[], int32 arraySizeOut, int32\* actualArraySize, float64\* PAPR);
## **Purpose**
Applies crest factor reduction on the input waveform.
## **Parameters**

|*Input*|||
| :- | :- | :- |
|Name|Type|Description|
|instrumentHandle|niRFmxInstrHandle|Identifies the RFmx session. You can obtain this parameter from the RFmxSpecAn_Initialize function.|
|selectorString|char[]|Comprises the signal name. If you do not specify the signal name, the default signal instance is used.<br><br>Example:<br><br>""<br><br>"signal::sig1"<br><br>You can use the RFmxSpecAn_BuildSignalString.|
|x0In|float64|Specifies the start time, in seconds.|
|dxIn|float64|Specifies the sample duration, in seconds.|
|waveformIn|NIComplexSingle[]|Specifies the complex baseband samples, in volts.|
|arraySizeIn|int32|Specifies the size of the array. Set the **arraySize** parameter to 0 to get the size of all the arrays in the **actualArraySize** parameter.|
|idleDurationPresent|int32|Specifies whether the waveform contains an idle duration.|

|RFMXSPECAN\_VAL\_DPD\_APPLY\_DPD\_IDLE\_DURATION\_PRESENT\_FALSE (0)|The waveform does not contain an idle duration.|
| :- | :- |
|RFMXSPECAN\_VAL\_DPD\_APPLY\_DPD\_IDLE\_DURATION\_PRESENT\_TRUE (1)|The waveform contains an idle duration.|

| :- | :- | :- |
|waveformOut|NIComplexSingle[]|Returns the complex baseband samples, in volts.|
|arraySizeOut|int32|Specifies the size of the array. Set the **arraySize** parameter to 0 to get the size of all the arrays in the **actualArraySize** parameter.|
|*Output*|||
|Name|Type|Description|
|x0Out|float64\*|Returns the start time, in seconds.|
|dxOut|float64\*|Returns the sample duration, in seconds.|
|actualArraySize|int32\*|Returns the actual size of the array, if you pass NULL to all output array parameters, and set the **arraySize** parameter to 0.|
|PAPR|float64\*|Returns the peak-to-average power ratio of the waveform obtained after applying pre-DPD signal conditioning on the input waveform. This value is expressed in dB. |
## **Return Value**

|Name|Type|Description|
| :- | :- | :- |

# **RFmxSpecAn\_DPDApplyPreDPDSignalConditioningSplit**
int32 \_\_stdcall RFmxSpecAn\_DPDApplyPreDPDSignalConditioningSplit (niRFmxInstrHandle instrumentHandle, char selectorString[], float64 x0In, float64 dxIn, float32 waveformInI[], float32 waveformInQ[], int32 arraySizeIn, int32 idleDurationPresent, float64\* x0Out, float64\* dxOut, float32 waveformOutI[], float32 waveformOutQ[], int32 arraySizeOut, int32\* actualArraySize, float64\* PAPR);
## **Purpose**
Applies crest factor reduction on the input waveform.
## **Parameters**

|*Input*|||
| :- | :- | :- |
|Name|Type|Description|
|instrumentHandle|niRFmxInstrHandle|Identifies the RFmx session. You can obtain this parameter from the RFmxSpecAn_Initialize function.|
|selectorString|char[]|Comprises the signal name. If you do not specify the signal name, the default signal instance is used.<br><br>Example:<br><br>""<br><br>"signal::sig1"<br><br>You can use the RFmxSpecAn_BuildSignalString.|
|x0In|float64|Specifies the start time, in seconds.|
|dxIn|float64|Specifies the sample duration, in seconds.|
|waveformInI|float32[]|Specifies the real part of complex baseband samples, in volts.|
|waveformInQ|float32[]|Specifies the imaginary part of complex baseband samples, in volts.|
|arraySizeIn|int32|Specifies the size ofWaveformInI and WaveformInQ array. Set the **arraySize** parameter to 0 to get the size of all the arrays in the **actualArraySize** parameter.|
|idleDurationPresent|int32|Specifies whether the waveform contains an idle duration.|

|RFMXSPECAN\_VAL\_DPD\_APPLY\_DPD\_IDLE\_DURATION\_PRESENT\_FALSE (0)|The waveform does not contain an idle duration.|
| :- | :- |
|RFMXSPECAN\_VAL\_DPD\_APPLY\_DPD\_IDLE\_DURATION\_PRESENT\_TRUE (1)|The waveform contains an idle duration.|

| :- | :- | :- |
|waveformOutI|float32[]|Returns the real part of complex baseband samples, in volts.|
|waveformOutQ|float32[]|Returns the imaginary part of complex baseband samples, in volts.|
|arraySizeOut|int32|Specifies the size of WaveformOutI and WaveformOutQ array. Set the **arraySize** parameter to 0 to get the size of all the arrays in the **actualArraySize** parameter.|
|*Output*|||
|Name|Type|Description|
|x0Out|float64\*|Returns the start time, in seconds.|
|dxOut|float64\*|Returns the sample duration, in seconds.|
|actualArraySize|int32\*|Returns the actual size of the array, if you pass NULL to all output array parameters, and set the **arraySize** parameter to 0.|
|PAPR|float64\*|Returns the peak-to-average power ratio of the waveform obtained after applying pre-DPD signal conditioning on the input waveform. This value is expressed in dB. |
## **Return Value**

|Name|Type|Description|
| :- | :- | :- |

# IQ Configure

# **RFmxSpecAn\_IQCfgAcquisition**
int32 \_\_stdcall RFmxSpecAn\_IQCfgAcquisition (niRFmxInstrHandle instrumentHandle, char selectorString[], float64 sampleRate, int32 numberOfRecords, float64 acquisitionTime, float64 pretriggerTime); 
## **Purpose**
Configures the acquisition settings for the I/Q measurement.
## **Parameters**

|*Input*|||
| :- | :- | :- |
|Name|Type|Description|
|instrumentHandle|niRFmxInstrHandle|Identifies the RFmx session. You can obtain this parameter from the RFmxSpecAn_Initialize function.|
|selectorString|char[]|Comprises the signal name. If you do not specify the signal name, the default signal instance is used.<br><br>Example:<br><br>""<br><br>"signal::sig1"<br><br>You can use the RFmxSpecAn_BuildSignalString.|
|sampleRate|float64|Specifies the acquisition sample rate, in samples per second (S/s). |
|numberOfRecords|int32|Specifies the number of records to acquire.|
|acquisitionTime|float64|Specifies the acquisition time, in seconds, for the I/Q measurement.|
|pretriggerTime|float64|Specifies the pretrigger time, in seconds, for the I/Q measurement.|
## **Return Value**

|Name|Type|Description|
| :- | :- | :- |
|status|int32|Returns the status code of this operation. The status code either indicates success or describes an error or warning condition. Examine the status code from each call to an RFmx function to determine if an error has occurred.<br><br>To obtain a text description of the status code and additional information about the error condition, call the RFmxSpecAn_GetError function.<br><br>The general meaning of the status code is as follows:|

|**Value**|**Meaning**|
| :-: | :-: |
|0|Success|
|Positive Values|Warnings|
|Negative Values|Errors|

| :- | :- | :- |

# **RFmxSpecAn\_IQCfgBandwidth**
int32 \_\_stdcall RFmxSpecAn\_IQCfgBandwidth (niRFmxInstrHandle instrumentHandle, char selectorString[], int32 bandwidthAuto, float64 bandwidth); 
## **Purpose**
Configures the bandwidth for the I/Q measurement.
## **Parameters**

|*Input*|||
| :- | :- | :- |
|Name|Type|Description|
|instrumentHandle|niRFmxInstrHandle|Identifies the RFmx session. You can obtain this parameter from the RFmxSpecAn_Initialize function.|
|selectorString|char[]|Comprises the signal name. If you do not specify the signal name, the default signal instance is used.<br><br>Example:<br><br>""<br><br>"signal::sig1"<br><br>You can use the RFmxSpecAn_BuildSignalString.|
|bandwidthAuto|int32|Specifies whether the measurement computes the minimum acquisition bandwidth. |

|RFMXSPECAN\_VAL\_IQ\_AUTO\_BANDWIDTH\_FALSE (0)|The measurement uses the value of the **bandwidth** parameter as the minimum acquisition bandwidth.|
| :- | :- |
|RFMXSPECAN\_VAL\_IQ\_AUTO\_BANDWIDTH\_TRUE (1)|The measurement uses 0.8 \* sample rate as the minimum signal bandwidth. |

| :- | :- | :- |
|bandwidth|float64|Specifies the minimum acquisition bandwidth, in hertz (Hz), when you set the **bandwidthAuto** parameter to RFMXSPECAN\_VAL\_IQ\_AUTO\_BANDWIDTH\_FALSE.|
## **Return Value**

|Name|Type|Description|
| :- | :- | :- |
|status|int32|Returns the status code of this operation. The status code either indicates success or describes an error or warning condition. Examine the status code from each call to an RFmx function to determine if an error has occurred.<br><br>To obtain a text description of the status code and additional information about the error condition, call the RFmxSpecAn_GetError function.<br><br>The general meaning of the status code is as follows:|

|**Value**|**Meaning**|
| :-: | :-: |
|0|Success|
|Positive Values|Warnings|
|Negative Values|Errors|

| :- | :- | :- |

# IM Configure

# **RFmxSpecAn\_IMCfgFrequencyDefinition**
int32 \_\_stdcall RFmxSpecAn\_IMCfgFrequencyDefinition (niRFmxInstrHandle instrumentHandle, char selectorString[], int32 frequencyDefinition);
## **Purpose**
Configures whether you can specify the tones and intermod frequencies as either relative to the RF center frequency or as absolute frequencies.
## **Parameters**

|*Input*|||
| :- | :- | :- |
|Name|Type|Description|
|instrumentHandle|niRFmxInstrHandle|Identifies the RFmx session. You can obtain this parameter from the RFmxSpecAn_Initialize function.|
|selectorString|char[]|Comprises the signal name. If you do not specify the signal name, the default signal instance is used.<br><br>Example:<br><br>""<br><br>"signal::sig1"<br><br>You can use the RFmxSpecAn_BuildSignalString.|
|frequencyDefinition|int32|Specifies whether you can specify the tones and intermod frequencies as either relative to the RF center frequency or as absolute frequencies. |

|RFMXSPECAN\_VAL\_IM\_FREQUENCY\_DEFINITION\_RELATIVE (0) |The tone and intermod frequencies are relative to the RF center frequency.|
| :- | :- |
|RFMXSPECAN\_VAL\_IM\_FREQUENCY\_DEFINITION\_ABSOLUTE (1) |The tone and intermod frequencies are absolute frequencies. The measurement ignores the RF center frequency.|

| :- | :- | :- |
## **Return Value**

|Name|Type|Description|
| :- | :- | :- |
|status|int32|Returns the status code of this operation. The status code either indicates success or describes an error or warning condition. Examine the status code from each call to an RFmx function to determine if an error has occurred.<br><br>To obtain a text description of the status code and additional information about the error condition, call the RFmxSpecAn_GetError function.<br><br>The general meaning of the status code is as follows:|

|**Value**|**Meaning**|
| :-: | :-: |
|0|Success|
|Positive Values|Warnings|
|Negative Values|Errors|

| :- | :- | :- |

# **RFmxSpecAn\_IMCfgFundamentalTones**
int32 \_\_stdcall RFmxSpecAn\_IMCfgFundamentalTones (niRFmxInstrHandle instrumentHandle, char selectorString[], float64 lowerToneFrequency, float64 upperToneFrequency);
## **Purpose**
Configures the frequencies of the upper and lower frequencies in a two-tone input signal.
## **Parameters**

|*Input*|||
| :- | :- | :- |
|Name|Type|Description|
|instrumentHandle|niRFmxInstrHandle|Identifies the RFmx session. You can obtain this parameter from the RFmxSpecAn_Initialize function.|
|selectorString|char[]|Comprises the signal name. If you do not specify the signal name, the default signal instance is used.<br><br>Example:<br><br>""<br><br>"signal::sig1"<br><br>You can use the RFmxSpecAn_BuildSignalString.|
|lowerToneFrequency|float64|Specifies the frequency of the tone that has a lower frequency among the two tones in the input signal. This value is expressed in Hz. |
|upperToneFrequency|float64|Specifies the frequency of the tone that has a higher frequency among the two tones in the input signal. This value is expressed in Hz. |
## **Return Value**

|Name|Type|Description|
| :- | :- | :- |
|status|int32|Returns the status code of this operation. The status code either indicates success or describes an error or warning condition. Examine the status code from each call to an RFmx function to determine if an error has occurred.<br><br>To obtain a text description of the status code and additional information about the error condition, call the RFmxSpecAn_GetError function.<br><br>The general meaning of the status code is as follows:|

|**Value**|**Meaning**|
| :-: | :-: |
|0|Success|
|Positive Values|Warnings|
|Negative Values|Errors|

| :- | :- | :- |

# **RFmxSpecAn\_IMCfgAutoIntermodsSetup**
int32 \_\_stdcall RFmxSpecAn\_IMCfgAutoIntermodsSetup (niRFmxInstrHandle instrumentHandle, char selectorString[], int32 autoIntermodsSetupEnabled, int32 maximumIntermodOrder);
## **Purpose**
Configures whether the measurement computes the intermod frequencies or uses manually specified frequencies. 
## **Parameters**

|*Input*|||
| :- | :- | :- |
|Name|Type|Description|
|instrumentHandle|niRFmxInstrHandle|Identifies the RFmx session. You can obtain this parameter from the RFmxSpecAn_Initialize function.|
|selectorString|char[]|Comprises the signal name. If you do not specify the signal name, the default signal instance is used.<br><br>Example:<br><br>""<br><br>"signal::sig1"<br><br>You can use the RFmxSpecAn_BuildSignalString.|
|autoIntermodsSetupEnabled|int32|Specifies whether the measurement computes the intermod frequencies or uses manually specified frequencies. |

|RFMXSPECAN\_VAL\_IM\_AUTO\_INTERMODS\_SETUP\_ENABLED\_FALSE (0) |The measurement uses the values that you specify for the RFMXSpecAn_ATTR_IM_LOWER_INTERMOD_FREQUENCY attributes.|
| :- | :- |
|RFMXSPECAN\_VAL\_IM\_AUTO\_INTERMODS\_SETUP\_ENABLED\_TRUE (1) |The measurement computes intermod frequencies. The number of intermods to measure is based on the value of the **maximumIntermodOrder** parameter.|

| :- | :- | :- |
|maximumIntermodOrder|int32|Specifies the order up to which the RFmx driver measures odd order intermodulation products when you set the **autoIntermodsSetupEnabled** parameter to RFMXSPECAN\_VAL\_IM\_AUTO\_INTERMODS\_SETUP\_ENABLED\_TRUE. The lower and upper intermodulation products are measured for each order. |
## **Return Value**

|Name|Type|Description|
| :- | :- | :- |
|status|int32|Returns the status code of this operation. The status code either indicates success or describes an error or warning condition. Examine the status code from each call to an RFmx function to determine if an error has occurred.<br><br>To obtain a text description of the status code and additional information about the error condition, call the RFmxSpecAn_GetError function.<br><br>The general meaning of the status code is as follows:|

|**Value**|**Meaning**|
| :-: | :-: |
|0|Success|
|Positive Values|Warnings|
|Negative Values|Errors|

| :- | :- | :- |

# **RFmxSpecAn\_IMCfgMeasurementMethod**
int32 \_\_stdcall RFmxSpecAn\_IMCfgMeasurementMethod (niRFmxInstrHandle instrumentHandle, char selectorString[], int32 measurementMethod);
## **Purpose**
Configures the method for performing the IM measurement. 
## **Parameters**

|*Input*|||
| :- | :- | :- |
|Name|Type|Description|
|instrumentHandle|niRFmxInstrHandle|Identifies the RFmx session. You can obtain this parameter from the RFmxSpecAn_Initialize function.|
|selectorString|char[]|Comprises the signal name. If you do not specify the signal name, the default signal instance is used.<br><br>Example:<br><br>""<br><br>"signal::sig1"<br><br>You can use the RFmxSpecAn_BuildSignalString.|
|measurementMethod|int32|Specifies the method for performing the IM measurement. |

|RFMXSPECAN\_VAL\_IM\_MEASUREMENT\_METHOD\_NORMAL (0) |The IM measurement acquires the spectrum using the same signal analyzer settings across frequency bands. Use this method when the fundamental tone separation is not large. <br>**Supported devices:**PXIe-5644/5645/5646/5840/5841/5830/5831/5832, PXIe-5663/5665/5668.|
| :- | :- |
|RFMXSPECAN\_VAL\_IM\_MEASUREMENT\_METHOD\_DYNAMIC\_RANGE (1) |The IM measurement acquires a segmented spectrum using the signal analyzer specific optimizations for different frequency bands. The spectrum is acquired in segments, one per tone or intermod frequency to be measured. The span of each acquired spectral segment is equal to the frequency separation between the two input tones, or 1 MHz, whichever is smaller.<br>Use this method to configure the IM measurement and the signal analyzer for maximum dynamic range instead of measurement speed.<br>**Supported devices:**PXIe-5665/5668|
|RFMXSPECAN\_VAL\_IM\_MEASUREMENT\_METHOD\_SEGMENTED (2) |Similar to the **dynamicRange** method, this method also acquires a segmented spectrum, except that signal analyzer is not explicitly configured to provide maximum dynamic range. Use this method when the frequency separation of the two input tones is large and the measurement accuracy can be traded off for measurement speed.<br>**Supported devices:**PXIe-5644/5645/5646/5840/5841/5830/5831/5832, PXIe-5663/5665/5668|

| :- | :- | :- |
## **Return Value**

|Name|Type|Description|
| :- | :- | :- |
|status|int32|Returns the status code of this operation. The status code either indicates success or describes an error or warning condition. Examine the status code from each call to an RFmx function to determine if an error has occurred.<br><br>To obtain a text description of the status code and additional information about the error condition, call the RFmxSpecAn_GetError function.<br><br>The general meaning of the status code is as follows:|

|**Value**|**Meaning**|
| :-: | :-: |
|0|Success|
|Positive Values|Warnings|
|Negative Values|Errors|

| :- | :- | :- |

# **RFmxSpecAn\_IMCfgNumberOfIntermods**
int32 \_\_stdcall RFmxSpecAn\_IMCfgNumberOfIntermods (niRFmxInstrHandle instrumentHandle, char selectorString[], int32 numberOfIntermods);
## **Purpose**
Configures the number of intermods to measure when you set the RFMXSpecAn_ATTR_IM_AUTO_INTERMODS_SETUP_ENABLED attribute to RFMXSPECAN\_VAL\_IM\_AUTO\_INTERMODS\_SETUP\_ENABLED\_FALSE.
## **Parameters**

|*Input*|||
| :- | :- | :- |
|Name|Type|Description|
|instrumentHandle|niRFmxInstrHandle|Identifies the RFmx session. You can obtain this parameter from the RFmxSpecAn_Initialize function.|
|selectorString|char[]|Comprises the signal name. If you do not specify the signal name, the default signal instance is used.<br><br>Example:<br><br>""<br><br>"signal::sig1"<br><br>You can use the RFmxSpecAn_BuildSignalString.|
|numberOfIntermods|int32|Specifies the number of intermods to measure when you set the RFMXSpecAn\_ATTR\_IM\_AUTO\_INTERMODS\_SETUP\_ENABLED attribute to RFMXSPECAN\_VAL\_IM\_AUTO\_INTERMODS\_SETUP\_ENABLED\_FALSE. |
## **Return Value**

|Name|Type|Description|
| :- | :- | :- |
|status|int32|Returns the status code of this operation. The status code either indicates success or describes an error or warning condition. Examine the status code from each call to an RFmx function to determine if an error has occurred.<br><br>To obtain a text description of the status code and additional information about the error condition, call the RFmxSpecAn_GetError function.<br><br>The general meaning of the status code is as follows:|

|**Value**|**Meaning**|
| :-: | :-: |
|0|Success|
|Positive Values|Warnings|
|Negative Values|Errors|

| :- | :- | :- |

# **RFmxSpecAn\_IMCfgIntermod**
int32 \_\_stdcall RFmxSpecAn\_IMCfgIntermod (niRFmxInstrHandle instrumentHandle, char selectorString[], int32 intermodOrder, float64 lowerIntermodFrequency, float64 upperIntermodFrequency, int32 intermodSide, int32 intermodEnabled);
## **Purpose**
Configures the intermod order, intermod side, lower intermod frequency, and upper intermod frequency when you set the RFMXSpecAn_ATTR_IM_AUTO_INTERMODS_SETUP_ENABLED attribute to RFMXSPECAN\_VAL\_IM\_AUTO\_INTERMODS\_SETUP\_ENABLED\_FALSE.
Use "intermod<*n*>" as the selector string to configure this function.
## **Parameters**

|*Input*|||
| :- | :- | :- |
|Name|Type|Description|
|instrumentHandle|niRFmxInstrHandle|Identifies the RFmx session. You can obtain this parameter from the RFmxSpecAn_Initialize function.|
|selectorString|char[]|Specifies a selector string comprising of the signal name and intermod number. If you do not specify the signal name, the default signal instance is used. <br>Example:<br>"intermod0"<br>"signal::sig1/intermod0"<br>You can use the RFmxSpecAn_BuildIntermodString function to build the selector string.|
|intermodOrder|int32|Specifies the order of the intermod. |
|lowerIntermodFrequency|float64|Specifies the frequency of the lower intermodulation product. This value is expressed in Hz. |
|upperIntermodFrequency|float64|Specifies the frequency of the upper intermodulation product. This value is expressed in Hz. |
|intermodSide|int32|Specifies whether to measure intermodulation products corresponding to both lower and upper intermod frequencies or either one of them. |

|RFMXSPECAN\_VAL\_IM\_INTERMOD\_SIDE\_LOWER (0) |Measures the intermodulation product corresponding to the **lowerIntermodFrequency** parameter.|
| :- | :- |
|RFMXSPECAN\_VAL\_IM\_INTERMOD\_SIDE\_UPPER (1) |Measures the intermodulation product corresponding to the **upperIntermodFrequency** parameter.|
|RFMXSPECAN\_VAL\_IM\_INTERMOD\_SIDE\_BOTH (2) |Measures the intermodulation product corresponding to both **lowerIntermodFrequency** and **upperIntermodFrequency** parameters.|

| :- | :- | :- |
|intermodEnabled|int32|Specifies whether to enable an intermod for the IM measurement. |

|RFMXSPECAN\_VAL\_IM\_INTERMOD\_ENABLED\_FALSE (0) |Disables an intermod for the IM measurement. The results for the disabled intermods are displayed as NaN.|
| :- | :- |
|RFMXSPECAN\_VAL\_IM\_INTERMOD\_ENABLED\_TRUE (1) |Enables an intermod for the IM measurement.|

| :- | :- | :- |
## **Return Value**

|Name|Type|Description|
| :- | :- | :- |
|status|int32|Returns the status code of this operation. The status code either indicates success or describes an error or warning condition. Examine the status code from each call to an RFmx function to determine if an error has occurred.<br><br>To obtain a text description of the status code and additional information about the error condition, call the RFmxSpecAn_GetError function.<br><br>The general meaning of the status code is as follows:|

|**Value**|**Meaning**|
| :-: | :-: |
|0|Success|
|Positive Values|Warnings|
|Negative Values|Errors|

| :- | :- | :- |

# **RFmxSpecAn\_IMCfgRBWFilter**
int32 \_\_stdcall RFmxSpecAn\_IMCfgRBWFilter (niRFmxInstrHandle instrumentHandle, char selectorString[], int32 RBWAuto, float64 RBW, int32 RBWFilterType);
## **Purpose**
Configures the RBW filter. 
## **Parameters**

|*Input*|||
| :- | :- | :- |
|Name|Type|Description|
|instrumentHandle|niRFmxInstrHandle|Identifies the RFmx session. You can obtain this parameter from the RFmxSpecAn_Initialize function.|
|selectorString|char[]|Comprises the signal name. If you do not specify the signal name, the default signal instance is used.<br><br>Example:<br><br>""<br><br>"signal::sig1"<br><br>You can use the RFmxSpecAn_BuildSignalString.|
|RBWAuto|int32|Specifies whether the measurement computes the RBW. Refer to the RBW and Sweep Time section in the Spectral Measurements topic for more details on RBW and sweep time. |

|RFMXSPECAN\_VAL\_IM\_RBW\_FILTER\_AUTO\_BANDWIDTH\_FALSE (0) |The measurement uses the RBW that you specify in the **RBW** parameter.|
| :- | :- |
|RFMXSPECAN\_VAL\_IM\_RBW\_FILTER\_AUTO\_BANDWIDTH\_TRUE (1) |The measurement computes the RBW.|

| :- | :- | :- |
|RBW|float64|Specifies the bandwidth of the RBW filter used to sweep the acquired signal, when you set the **RBWAuto** parameter to RFMXSPECAN\_VAL\_IM\_RBW\_FILTER\_AUTO\_BANDWIDTH\_FALSE. This value is expressed in Hz. |
|RBWFilterType|int32|Specifies the response of the digital RBW filter. |

|RFMXSPECAN\_VAL\_IM\_RBW\_FILTER\_TYPE\_FFT\_BASED (0) |No RBW filtering is performed.|
| :- | :- |
|RFMXSPECAN\_VAL\_IM\_RBW\_FILTER\_TYPE\_GAUSSIAN (1) |An RBW filter with a Gaussian response is applied.|
|RFMXSPECAN\_VAL\_IM\_RBW\_FILTER\_TYPE\_FLAT (2) |An RBW filter with a flat response is applied. |
|RFMXSPECAN\_VAL\_IM\_RBW\_FILTER\_TYPE\_SYNCH\_TUNED\_4 (3) |An RBW filter with a 4-pole synchronously-tuned response is applied. |
|RFMXSPECAN\_VAL\_IM\_RBW\_FILTER\_TYPE\_SYNCH\_TUNED\_5 (4) |An RBW filter with a 5-pole synchronously-tuned response is applied. |

| :- | :- | :- |
## **Return Value**

|Name|Type|Description|
| :- | :- | :- |
|status|int32|Returns the status code of this operation. The status code either indicates success or describes an error or warning condition. Examine the status code from each call to an RFmx function to determine if an error has occurred.<br><br>To obtain a text description of the status code and additional information about the error condition, call the RFmxSpecAn_GetError function.<br><br>The general meaning of the status code is as follows:|

|**Value**|**Meaning**|
| :-: | :-: |
|0|Success|
|Positive Values|Warnings|
|Negative Values|Errors|

| :- | :- | :- |

# **RFmxSpecAn\_IMCfgSweepTime**
int32 \_\_stdcall RFmxSpecAn\_IMCfgSweepTime (niRFmxInstrHandle instrumentHandle, char selectorString[], int32 sweepTimeAuto, float64 sweepTimeInterval);
## **Purpose**
Configures the sweep time.
## **Parameters**

|*Input*|||
| :- | :- | :- |
|Name|Type|Description|
|instrumentHandle|niRFmxInstrHandle|Identifies the RFmx session. You can obtain this parameter from the RFmxSpecAn_Initialize function.|
|selectorString|char[]|Comprises the signal name. If you do not specify the signal name, the default signal instance is used.<br><br>Example:<br><br>""<br><br>"signal::sig1"<br><br>You can use the RFmxSpecAn_BuildSignalString.|
|sweepTimeAuto|int32|Specifies whether the measurement computes the sweep time. |

|RFMXSPECAN\_VAL\_IM\_SWEEP\_TIME\_AUTO\_FALSE (0) |The measurement uses the sweep time that you specify in the **sweepTimeInterval** parameter.|
| :- | :- |
|RFMXSPECAN\_VAL\_IM\_SWEEP\_TIME\_AUTO\_TRUE (1) |The measurement computes the sweep time based on the value of the RFMXSpecAn_ATTR_IM_RBW_FILTER_BANDWIDTH attribute.|

| :- | :- | :- |
|sweepTimeInterval|float64|Specifies the sweep time, in seconds, when you set the **sweepTimeAuto** parameter to RFMXSPECAN\_VAL\_IM\_SWEEP\_TIME\_AUTO\_FALSE. |
## **Return Value**

|Name|Type|Description|
| :- | :- | :- |
|status|int32|Returns the status code of this operation. The status code either indicates success or describes an error or warning condition. Examine the status code from each call to an RFmx function to determine if an error has occurred.<br><br>To obtain a text description of the status code and additional information about the error condition, call the RFmxSpecAn_GetError function.<br><br>The general meaning of the status code is as follows:|

|**Value**|**Meaning**|
| :-: | :-: |
|0|Success|
|Positive Values|Warnings|
|Negative Values|Errors|

| :- | :- | :- |

# **RFmxSpecAn\_IMCfgAveraging**
int32 \_\_stdcall RFmxSpecAn\_IMCfgAveraging (niRFmxInstrHandle instrumentHandle, char selectorString[], int32 averagingEnabled, int32 averagingCount, int32 averagingType);
## **Purpose**
Configures averaging for the IM measurement.
## **Parameters**

|*Input*|||
| :- | :- | :- |
|Name|Type|Description|
|instrumentHandle|niRFmxInstrHandle|Identifies the RFmx session. You can obtain this parameter from the RFmxSpecAn_Initialize function.|
|selectorString|char[]|Comprises the signal name. If you do not specify the signal name, the default signal instance is used.<br><br>Example:<br><br>""<br><br>"signal::sig1"<br><br>You can use the RFmxSpecAn_BuildSignalString.|
|averagingEnabled|int32|Specifies whether to enable averaging for the measurement. |

|RFMXSPECAN\_VAL\_IM\_AVERAGING\_ENABLED\_FALSE (0) |The measurement is performed on a single acquisition.|
| :- | :- |
|RFMXSPECAN\_VAL\_IM\_AVERAGING\_ENABLED\_TRUE (1) |The measurement uses the value of the **averagingCount** parameter to calculate the number of acquisitions over which the measurement is averaged.|

| :- | :- | :- |
|averagingCount|int32|Specifies the number of acquisitions used for averaging when you set the **averagingEnabled** parameter to RFMXSPECAN\_VAL\_IM\_AVERAGING\_ENABLED\_TRUE. |
|averagingType|int32|Specifies the averaging type for averaging the power over multiple acquisitions. The averaged power trace is used for the measurement. Refer to the Averaging section of the Spectrum topic for more information about averaging types. |

|RFMXSPECAN\_VAL\_IM\_AVERAGING\_TYPE\_RMS (0) |The power trace is linearly averaged. RMS averaging reduces signal fluctuations but not the noise floor. |
| :- | :- |
|RFMXSPECAN\_VAL\_IM\_AVERAGING\_TYPE\_LOG (1) |The power trace is averaged in a logarithmic scale.|
|RFMXSPECAN\_VAL\_IM\_AVERAGING\_TYPE\_SCALAR (2) |The square root of the power trace is averaged.|
|RFMXSPECAN\_VAL\_IM\_AVERAGING\_TYPE\_MAXIMUM (3) |The peak power in the power trace at each sample instance is retained from one acquisition to the next.|
|RFMXSPECAN\_VAL\_IM\_AVERAGING\_TYPE\_MINIMUM (4) |The least power in the power trace at each sample instance is retained from one acquisition to the next.|

| :- | :- | :- |
## **Return Value**

|Name|Type|Description|
| :- | :- | :- |
|status|int32|Returns the status code of this operation. The status code either indicates success or describes an error or warning condition. Examine the status code from each call to an RFmx function to determine if an error has occurred.<br><br>To obtain a text description of the status code and additional information about the error condition, call the RFmxSpecAn_GetError function.<br><br>The general meaning of the status code is as follows:|

|**Value**|**Meaning**|
| :-: | :-: |
|0|Success|
|Positive Values|Warnings|
|Negative Values|Errors|

| :- | :- | :- |

# **RFmxSpecAn\_IMCfgFFT**
int32 \_\_stdcall RFmxSpecAn\_IMCfgFFT (niRFmxInstrHandle instrumentHandle, char selectorString[], int32 FFTWindow, float64 FFTPadding);
## **Purpose**
Configures the window and FFT to obtain a spectrum for the IM measurement.
## **Parameters**

|*Input*|||
| :- | :- | :- |
|Name|Type|Description|
|instrumentHandle|niRFmxInstrHandle|Identifies the RFmx session. You can obtain this parameter from the RFmxSpecAn_Initialize function.|
|selectorString|char[]|Comprises the signal name. If you do not specify the signal name, the default signal instance is used.<br><br>Example:<br><br>""<br><br>"signal::sig1"<br><br>You can use the RFmxSpecAn_BuildSignalString.|
|FFTWindow|int32|Specifies the FFT window type to use to reduce spectral leakage. Refer to the Window and FFT section of the Spectral Measurements topic for more information about FFT window types. |

|RFMXSPECAN\_VAL\_IM\_FFT\_WINDOW\_NONE (0) |Analyzes transients for which duration is shorter than the window length. You can also use this window type to separate two tones with frequencies close to each other but with almost equal amplitudes. |
| :- | :- |
|RFMXSPECAN\_VAL\_IM\_FFT\_WINDOW\_FLAT\_TOP (1) |Measures single-tone amplitudes accurately.|
|RFMXSPECAN\_VAL\_IM\_FFT\_WINDOW\_HANNING (2) |Analyzes transients for which duration is longer than the window length. You can also use this window type to provide better frequency resolution for noise measurements.|
|RFMXSPECAN\_VAL\_IM\_FFT\_WINDOW\_HAMMING (3) |Analyzes closely-spaced sine waves.|
|RFMXSPECAN\_VAL\_IM\_FFT\_WINDOW\_GAUSSIAN (4) |Provides a balance of spectral leakage, frequency resolution, and amplitude attenuation. This windowing is useful for time-frequency analysis.|
|RFMXSPECAN\_VAL\_IM\_FFT\_WINDOW\_BLACKMAN (5) |Analyzes single tone because it has a low maximum side lobe level and a high side lobe roll-off rate. |
|RFMXSPECAN\_VAL\_IM\_FFT\_WINDOW\_BLACKMAN\_HARRIS (6) |Useful as a general purpose window, having side lobe rejection greater than 90 dB and having a moderately wide main lobe. |
|RFMXSPECAN\_VAL\_IM\_FFT\_WINDOW\_KAISER\_BESSEL (7) |Separates two tones with frequencies close to each other but with widely-differing amplitudes.|

| :- | :- | :- |
|FFTPadding|float64|Specifies the factor by which the time-domain waveform is zero-padded before FFT. The FFT size is given by the following formula: waveform size \* padding. This parameter is used only when the acquisition span is less than the device instantaneous bandwidth of the device.|
## **Return Value**

|Name|Type|Description|
| :- | :- | :- |
|status|int32|Returns the status code of this operation. The status code either indicates success or describes an error or warning condition. Examine the status code from each call to an RFmx function to determine if an error has occurred.<br><br>To obtain a text description of the status code and additional information about the error condition, call the RFmxSpecAn_GetError function.<br><br>The general meaning of the status code is as follows:|

|**Value**|**Meaning**|
| :-: | :-: |
|0|Success|
|Positive Values|Warnings|
|Negative Values|Errors|

| :- | :- | :- |

# IM Array Apis

# **RFmxSpecAn\_IMCfgIntermodArray**
int32 \_\_stdcall RFmxSpecAn\_IMCfgIntermodArray (niRFmxInstrHandle instrumentHandle, char selectorString[], int32 intermodOrder[], float64 lowerIntermodFrequency[], float64 upperIntermodFrequency[], int32 intermodSide[], int32 intermodEnabled[], int32 numberOfElements);
## **Purpose**
Configures the intermod order, intermod side, lower intermod frequency, and upper intermod frequency when you set the RFMXSPECAN_ATTR_IM_AUTO_INTERMODS_SETUP_ENABLED attribute to RFMXSPECAN\_VAL\_IM\_AUTO\_INTERMODS\_SETUP\_ENABLED\_FALSE.
## **Parameters**

|*Input*|||
| :- | :- | :- |
|Name|Type|Description|
|instrumentHandle|niRFmxInstrHandle|Identifies the RFmx session. You can obtain this parameter from the RFmxSpecAn_Initialize function.|
|selectorString|char[]|Comprises the signal name. If you do not specify the signal name, the default signal instance is used.<br><br>Example:<br><br>""<br><br>"signal::sig1"<br><br>You can use the RFmxSpecAn_BuildSignalString.|
|intermodOrder|int32[]|Specifies array of orders of the intermod. |
|lowerIntermodFrequency|float64[]|Specifies an array of the frequencies of the lower intermodulation products. This value is expressed in Hz. |
|upperIntermodFrequency|float64[]|Specifies an array of frequencies of the upper intermodulation products. This value is expressed in Hz. |
|intermodSide|int32[]|Specifies whether to measure intermodulation products corresponding to both lower and upper intermod frequencies or either one of them. |

|RFMXSPECAN\_VAL\_IM\_INTERMOD\_SIDE\_LOWER (0) |Measures the intermodulation product corresponding to the **lowerIntermodFrequency** parameter.|
| :- | :- |
|RFMXSPECAN\_VAL\_IM\_INTERMOD\_SIDE\_UPPER (1) |Measures the intermodulation product corresponding to the **upperIntermodFrequency** parameter.|
|RFMXSPECAN\_VAL\_IM\_INTERMOD\_SIDE\_BOTH (2) |Measures the intermodulation product corresponding to the **lowerIntermodFrequency** and **upperIntermodFrequency** parameters.|

| :- | :- | :- |
|intermodEnabled|int32[]|Specifies whether to enable an intermod for the IM measurement. |

|RFMXSPECAN\_VAL\_IM\_INTERMOD\_ENABLED\_FALSE (0) |Disables the intermod for the IM measurement. The results for the disabled intermods are displayed as NaN.|
| :- | :- |
|RFMXSPECAN\_VAL\_IM\_INTERMOD\_ENABLED\_TRUE (1) |Enables the intermod for the IM measurement.|

| :- | :- | :- |
|numberOfElements|int32|Specifies the number of elements in each array.|
## **Return Value**

|Name|Type|Description|
| :- | :- | :- |
|status|int32|Returns the status code of this operation. The status code either indicates success or describes an error or warning condition. Examine the status code from each call to an RFmx function to determine if an error has occurred.<br><br>To obtain a text description of the status code and additional information about the error condition, call the RFmxSpecAn_GetError function.<br><br>The general meaning of the status code is as follows:|

|**Value**|**Meaning**|
| :-: | :-: |
|0|Success|
|Positive Values|Warnings|
|Negative Values|Errors|

| :- | :- | :- |

# NF Configure

# **RFmxSpecAn\_NFRecommendReferenceLevel**
int32 \_\_stdcall RFmxSpecAn\_NFRecommendReferenceLevel (niRFmxInstrHandle instrumentHandle, char selectorString[], float64 DUTMaxGain, float64 DUTMaxNoiseFigure, float64\* referenceLevel);
## **Purpose**
Computes and sets an appropriate reference level based on the expected maximum DUT gain, maximum DUT noise figure, and other measurement and analyzer attributes. You must not set the RFMXINSTR_ATTR_MIXER_LEVEL attributes in order to obtain an appropriate recommended reference level.
## **Parameters**

|*Input*|||
| :- | :- | :- |
|Name|Type|Description|
|instrumentHandle|niRFmxInstrHandle|Identifies the RFmx session. You can obtain this parameter from the RFmxSpecAn_Initialize function.|
|selectorString|char[]|Comprises the signal name. If you do not specify the signal name, the default signal instance is used.<br><br>Example:<br><br>""<br><br>"signal::sig1"<br><br>You can use the RFmxSpecAn_BuildSignalString.|
|DUTMaxGain|float64|Returns the expected maximum gain from the DUT. This value is expressed in dB. |
|DUTMaxNoiseFigure|float64|Returns the expected maximum noise figure of the DUT. This value is expressed in dB. |
|*Output*|||
|Name|Type|Description|
|referenceLevel|float64\*|Returns the recommended reference level for the NF measurement. This value is expressed in dBm for RF devices and as Vpk-pk for baseband devices. |
## **Return Value**

|Name|Type|Description|
| :- | :- | :- |
|status|int32|Returns the status code of this operation. The status code either indicates success or describes an error or warning condition. Examine the status code from each call to an RFmx function to determine if an error has occurred.<br><br>To obtain a text description of the status code and additional information about the error condition, call the RFmxSpecAn_GetError function.<br><br>The general meaning of the status code is as follows:|

|**Value**|**Meaning**|
| :-: | :-: |
|0|Success|
|Positive Values|Warnings|
|Negative Values|Errors|

| :- | :- | :- |

# **RFmxSpecAn\_NFClearCalibrationDatabase**
int32 \_\_stdcall RFmxSpecAn\_NFClearCalibrationDatabase (niRFmxInstrHandle instrumentHandle, char calibrationSetupID[]);
## **Purpose**
Clear the noise figure calibration data for Cold Source and Y-Factor method. Calibration data associated with the selected VSA is cleared for the Cold Source method while calibration data associated with the noise source name and the VSA is cleared for the Y-Factor method.
## **Parameters**

|*Input*|||
| :- | :- | :- |
|Name|Type|Description|
|instrumentHandle|niRFmxInstrHandle|Identifies the RFmx session. You can obtain this parameter from the RFmxSpecAn_Initialize function.|
|calibrationSetupID|char[]|Associates a unique string identifier with the hardware setup used to perform calibration for the NF measurement.|
## **Return Value**

|Name|Type|Description|
| :- | :- | :- |
|status|int32|Returns the status code of this operation. The status code either indicates success or describes an error or warning condition. Examine the status code from each call to an RFmx function to determine if an error has occurred.<br><br>To obtain a text description of the status code and additional information about the error condition, call the RFmxSpecAn_GetError function.<br><br>The general meaning of the status code is as follows:|

|**Value**|**Meaning**|
| :-: | :-: |
|0|Success|
|Positive Values|Warnings|
|Negative Values|Errors|

| :- | :- | :- |

# **RFmxSpecAn\_NFCfgFrequencyList\_StartStopStep**
int32 \_\_stdcall RFmxSpecAn\_NFCfgFrequencyList\_StartStopStep (niRFmxInstrHandle instrumentHandle, char selectorString[], float64 startFrequency, float64 stopFrequency, float64 stepSize);
## **Purpose**
Configures the list of frequencies at which to perform the noise figure (NF) measurement. The start frequency and stop frequency points are inclusive in the frequency list.
## **Parameters**

|*Input*|||
| :- | :- | :- |
|Name|Type|Description|
|instrumentHandle|niRFmxInstrHandle|Identifies the RFmx session. You can obtain this parameter from the RFmxSpecAn_Initialize function.|
|selectorString|char[]|Comprises the signal name. If you do not specify the signal name, the default signal instance is used.<br><br>Example:<br><br>""<br><br>"signal::sig1"<br><br>You can use the RFmxSpecAn_BuildSignalString.|
|startFrequency|float64|Specifies the lowest frequency at which to perform the NF measurement. This value is expressed in Hz. |
|stopFrequency|float64|Specifies the highest frequency at which to perform the NF measurement. This value is expressed in Hz. |
|stepSize|float64|Specifies the spacing between adjacent frequency points in the list of frequencies at which to perform the NF measurement. This value is expressed in Hz. |
## **Return Value**

|Name|Type|Description|
| :- | :- | :- |
|status|int32|Returns the status code of this operation. The status code either indicates success or describes an error or warning condition. Examine the status code from each call to an RFmx function to determine if an error has occurred.<br><br>To obtain a text description of the status code and additional information about the error condition, call the RFmxSpecAn_GetError function.<br><br>The general meaning of the status code is as follows:|

|**Value**|**Meaning**|
| :-: | :-: |
|0|Success|
|Positive Values|Warnings|
|Negative Values|Errors|

| :- | :- | :- |

# **RFmxSpecAn\_NFCfgFrequencyList\_StartStopPoints**
int32 \_\_stdcall RFmxSpecAn\_NFCfgFrequencyList\_StartStopPoints (niRFmxInstrHandle instrumentHandle, char selectorString[], float64 startFrequency, float64 stopFrequency, int32 numberOfPoints);
## **Purpose**
Configures the list of frequencies at which the noise figure (NF) measurement has to be performed. The start frequency and stop frequency points are inclusive in the frequency list.
## **Parameters**

|*Input*|||
| :- | :- | :- |
|Name|Type|Description|
|instrumentHandle|niRFmxInstrHandle|Identifies the RFmx session. You can obtain this parameter from the RFmxSpecAn_Initialize function.|
|selectorString|char[]|Comprises the signal name. If you do not specify the signal name, the default signal instance is used.<br><br>Example:<br><br>""<br><br>"signal::sig1"<br><br>You can use the RFmxSpecAn_BuildSignalString.|
|startFrequency|float64|Specifies the lowest frequency at which to perform the NF measurement. This value is expressed in Hz. |
|stopFrequency|float64|Specifies the highest frequency at which to perform the NF measurement. This value is expressed in Hz. |
|numberOfPoints|int32|Specifies the number of frequency points in the list of frequencies at which to perform the NF measurement. This value is expressed in Hz. |
## **Return Value**

|Name|Type|Description|
| :- | :- | :- |
|status|int32|Returns the status code of this operation. The status code either indicates success or describes an error or warning condition. Examine the status code from each call to an RFmx function to determine if an error has occurred.<br><br>To obtain a text description of the status code and additional information about the error condition, call the RFmxSpecAn_GetError function.<br><br>The general meaning of the status code is as follows:|

|**Value**|**Meaning**|
| :-: | :-: |
|0|Success|
|Positive Values|Warnings|
|Negative Values|Errors|

| :- | :- | :- |

# **RFmxSpecAn\_NFCfgFrequencyList**
int32 \_\_stdcall RFmxSpecAn\_NFCfgFrequencyList (niRFmxInstrHandle instrumentHandle, char selectorString[], float64 frequencyList[], int32 arraySize);
## **Purpose**
Configures the list of frequencies at which to perform the noise figure (NF) measurement. 
## **Parameters**

|*Input*|||
| :- | :- | :- |
|Name|Type|Description|
|instrumentHandle|niRFmxInstrHandle|Identifies the RFmx session. You can obtain this parameter from the RFmxSpecAn_Initialize function.|
|selectorString|char[]|Comprises the signal name. If you do not specify the signal name, the default signal instance is used.<br><br>Example:<br><br>""<br><br>"signal::sig1"<br><br>You can use the RFmxSpecAn_BuildSignalString.|
|frequencyList|float64[]|Specifies the list of frequencies at which the NF of the DUT is computed. This value is expressed in Hz. |
|arraySize|int32|Specifies the size of the array. |
## **Return Value**

|Name|Type|Description|
| :- | :- | :- |
|status|int32|Returns the status code of this operation. The status code either indicates success or describes an error or warning condition. Examine the status code from each call to an RFmx function to determine if an error has occurred.<br><br>To obtain a text description of the status code and additional information about the error condition, call the RFmxSpecAn_GetError function.<br><br>The general meaning of the status code is as follows:|

|**Value**|**Meaning**|
| :-: | :-: |
|0|Success|
|Positive Values|Warnings|
|Negative Values|Errors|

| :- | :- | :- |

# **RFmxSpecAn\_NFCfgMeasurementBandwidth**
int32 \_\_stdcall RFmxSpecAn\_NFCfgMeasurementBandwidth (niRFmxInstrHandle instrumentHandle, char selectorString[], float64 measurementBandwidth);
## **Purpose**
Configures the effective noise-bandwidth in which power measurements are performed in the noise figure (NF) measurement.
## **Parameters**

|*Input*|||
| :- | :- | :- |
|Name|Type|Description|
|instrumentHandle|niRFmxInstrHandle|Identifies the RFmx session. You can obtain this parameter from the RFmxSpecAn_Initialize function.|
|selectorString|char[]|Comprises the signal name. If you do not specify the signal name, the default signal instance is used.<br><br>Example:<br><br>""<br><br>"signal::sig1"<br><br>You can use the RFmxSpecAn_BuildSignalString.|
|measurementBandwidth|float64|Specifies the effective noise-bandwidth in which power measurements are performed for the NF measurement. This value is expressed in Hz. |
## **Return Value**

|Name|Type|Description|
| :- | :- | :- |
|status|int32|Returns the status code of this operation. The status code either indicates success or describes an error or warning condition. Examine the status code from each call to an RFmx function to determine if an error has occurred.<br><br>To obtain a text description of the status code and additional information about the error condition, call the RFmxSpecAn_GetError function.<br><br>The general meaning of the status code is as follows:|

|**Value**|**Meaning**|
| :-: | :-: |
|0|Success|
|Positive Values|Warnings|
|Negative Values|Errors|

| :- | :- | :- |

# **RFmxSpecAn\_NFCfgMeasurementInterval**
int32 \_\_stdcall RFmxSpecAn\_NFCfgMeasurementInterval (niRFmxInstrHandle instrumentHandle, char selectorString[], float64 measurementInterval);
## **Purpose**
Configures the duration for which the signals are acquired at each frequency to perform the noise figure (NF) measurement. 
## **Parameters**

|*Input*|||
| :- | :- | :- |
|Name|Type|Description|
|instrumentHandle|niRFmxInstrHandle|Identifies the RFmx session. You can obtain this parameter from the RFmxSpecAn_Initialize function.|
|selectorString|char[]|Comprises the signal name. If you do not specify the signal name, the default signal instance is used.<br><br>Example:<br><br>""<br><br>"signal::sig1"<br><br>You can use the RFmxSpecAn_BuildSignalString.|
|measurementInterval|float64|Specifies the duration for which signals are acquired at each frequency which you specify in the RFMXSPECAN_ATTR_NF_FREQUENCY_LIST attribute. This value is expressed in seconds. |
## **Return Value**

|Name|Type|Description|
| :- | :- | :- |
|status|int32|Returns the status code of this operation. The status code either indicates success or describes an error or warning condition. Examine the status code from each call to an RFmx function to determine if an error has occurred.<br><br>To obtain a text description of the status code and additional information about the error condition, call the RFmxSpecAn_GetError function.<br><br>The general meaning of the status code is as follows:|

|**Value**|**Meaning**|
| :-: | :-: |
|0|Success|
|Positive Values|Warnings|
|Negative Values|Errors|

| :- | :- | :- |

# **RFmxSpecAn\_NFCfgAveraging**
int32 \_\_stdcall RFmxSpecAn\_NFCfgAveraging (niRFmxInstrHandle instrumentHandle, char selectorString[], int32 averagingEnabled, int32 averagingCount);
## **Purpose**
Configures averaging for the noise figure (NF) measurement.
## **Parameters**

|*Input*|||
| :- | :- | :- |
|Name|Type|Description|
|instrumentHandle|niRFmxInstrHandle|Identifies the RFmx session. You can obtain this parameter from the RFmxSpecAn_Initialize function.|
|selectorString|char[]|Comprises the signal name. If you do not specify the signal name, the default signal instance is used.<br><br>Example:<br><br>""<br><br>"signal::sig1"<br><br>You can use the RFmxSpecAn_BuildSignalString.|
|averagingEnabled|int32|Specifies whether to enable averaging for the measurement. |

|RFMXSPECAN\_VAL\_NF\_AVERAGING\_ENABLED\_FALSE (0) |The measurement is performed on a single acquisition.|
| :- | :- |
|RFMXSPECAN\_VAL\_NF\_AVERAGING\_ENABLED\_TRUE (1) |The measurement uses the value of the **averagingCount** parameter to calculate the number of acquisitions over which the measurement is averaged.|

| :- | :- | :- |
|averagingCount|int32|Specifies the number of acquisitions used for averaging when you set the **averagingEnabled** parameter to RFMXSPECAN\_VAL\_NF\_AVERAGING\_ENABLED\_TRUE. |
## **Return Value**

|Name|Type|Description|
| :- | :- | :- |
|status|int32|Returns the status code of this operation. The status code either indicates success or describes an error or warning condition. Examine the status code from each call to an RFmx function to determine if an error has occurred.<br><br>To obtain a text description of the status code and additional information about the error condition, call the RFmxSpecAn_GetError function.<br><br>The general meaning of the status code is as follows:|

|**Value**|**Meaning**|
| :-: | :-: |
|0|Success|
|Positive Values|Warnings|
|Negative Values|Errors|

| :- | :- | :- |

# **RFmxSpecAn\_NFCfgMeasurementMethod**
int32 \_\_stdcall RFmxSpecAn\_NFCfgMeasurementMethod (niRFmxInstrHandle instrumentHandle, char selectorString[], int32 measurementMethod);
## **Purpose**
Configures the noise figure (NF) measurement to use either the Y-Factor or the cold source method.
## **Parameters**

|*Input*|||
| :- | :- | :- |
|Name|Type|Description|
|instrumentHandle|niRFmxInstrHandle|Identifies the RFmx session. You can obtain this parameter from the RFmxSpecAn_Initialize function.|
|selectorString|char[]|Comprises the signal name. If you do not specify the signal name, the default signal instance is used.<br><br>Example:<br><br>""<br><br>"signal::sig1"<br><br>You can use the RFmxSpecAn_BuildSignalString.|
|measurementMethod|int32|Specifies the measurement method used to perform the NF measurement. |

|RFMXSPECAN\_VAL\_NF\_MEASUREMENT\_METHOD\_Y\_FACTOR (0) |The NF measurement computes the noise figure of the DUT using a noise source with a calibrated excess-noise ratio (ENR).<br>**supportedDevices:** PXIe-5665 (3.6 GHz), PXIe-5668, PXIe-5644/5645/5646, PXIe-5840/5841, PXIe 5830/5831/5832.<br>Refer to the NF concept topic for more information.|
| :- | :- |
|RFMXSPECAN\_VAL\_NF\_MEASUREMENT\_METHOD\_COLD\_SOURCE (1) |The NF measurement computes the noise figure of the DUT using a 50 ohm microwave termination as the noise source.<br>**supportedDevices:** PXIe-5644/5645/5646, PXIe-5840/5841, PXIe-5830/5831/5832.<br>Refer to the NF concept topic for more information.|

| :- | :- | :- |
## **Return Value**

|Name|Type|Description|
| :- | :- | :- |
|status|int32|Returns the status code of this operation. The status code either indicates success or describes an error or warning condition. Examine the status code from each call to an RFmx function to determine if an error has occurred.<br><br>To obtain a text description of the status code and additional information about the error condition, call the RFmxSpecAn_GetError function.<br><br>The general meaning of the status code is as follows:|

|**Value**|**Meaning**|
| :-: | :-: |
|0|Success|
|Positive Values|Warnings|
|Negative Values|Errors|

| :- | :- | :- |

# **RFmxSpecAn\_NFCfgYFactorMode**
int32 \_\_stdcall RFmxSpecAn\_NFCfgYFactorMode (niRFmxInstrHandle instrumentHandle, char selectorString[], int32 yFactorMode);
## **Purpose**
Configures the Y-Factor based noise figure (NF) measurement to perform the calibration step or the measurement step.
## **Parameters**

|*Input*|||
| :- | :- | :- |
|Name|Type|Description|
|instrumentHandle|niRFmxInstrHandle|Identifies the RFmx session. You can obtain this parameter from the RFmxSpecAn_Initialize function.|
|selectorString|char[]|Comprises the signal name. If you do not specify the signal name, the default signal instance is used.<br><br>Example:<br><br>""<br><br>"signal::sig1"<br><br>You can use the RFmxSpecAn_BuildSignalString.|
|yFactorMode|int32|Specifies whether the measurement should calibrate the noise characteristics of the analyzer or compute the noise characteristics of the DUT when you set the RFMXSpecAn_ATTR_NF_MEASUREMENT_METHOD attribute to RFMXSPECAN\_VAL\_NF\_MEASUREMENT\_METHOD\_Y\_FACTOR. |

|RFMXSPECAN\_VAL\_NF\_Y\_FACTOR\_MODE\_MEASURE (0) |The NF measurement computes the noise characteristics of the DUT, compensating for the noise figure of the analyzer.|
| :- | :- |
|RFMXSPECAN\_VAL\_NF\_Y\_FACTOR\_MODE\_CALIBRATE (1) |The NF measurement computes the noise characteristics of the analyzer.|

| :- | :- | :- |
## **Return Value**

|Name|Type|Description|
| :- | :- | :- |
|status|int32|Returns the status code of this operation. The status code either indicates success or describes an error or warning condition. Examine the status code from each call to an RFmx function to determine if an error has occurred.<br><br>To obtain a text description of the status code and additional information about the error condition, call the RFmxSpecAn_GetError function.<br><br>The general meaning of the status code is as follows:|

|**Value**|**Meaning**|
| :-: | :-: |
|0|Success|
|Positive Values|Warnings|
|Negative Values|Errors|

| :- | :- | :- |

# **RFmxSpecAn\_NFCfgYFactorNoiseSourceENR**
int32 \_\_stdcall RFmxSpecAn\_NFCfgYFactorNoiseSourceENR (niRFmxInstrHandle instrumentHandle, char selectorString[], float64 ENRFrequency[], float64 ENR[], float64 coldTemperature, float64 offTemperature, char noiseSourceName[], int32 arraySize);
## **Purpose**
Configures excess noise ratio (ENR) and temperature of the noise source used by the Y-Factor method.
## **Parameters**

|*Input*|||
| :- | :- | :- |
|Name|Type|Description|
|instrumentHandle|niRFmxInstrHandle|Identifies the RFmx session. You can obtain this parameter from the RFmxSpecAn_Initialize function.|
|selectorString|char[]|Comprises the signal name. If you do not specify the signal name, the default signal instance is used.<br><br>Example:<br><br>""<br><br>"signal::sig1"<br><br>You can use the RFmxSpecAn_BuildSignalString.|
|ENRFrequency|float64[]|Specifies an array of frequencies corresponding to the effective noise ratio (ENR) values specified by the ENR parameter. This value is expressed in Hz. The default value is an empty array. |
|ENR|float64[]|Specifies the array of ENR values of the noise source as a function of the frequency. This value is expressed in dB. The corresponding frequencies are specified by the **ENRFreq** parameter. This attribute is used only when you set the RFMXSPECAN_ATTR_NF_MEASUREMENT_METHOD attribute to RFMXSPECAN\_VAL\_NF\_MEASUREMENT\_METHOD\_Y\_FACTOR. This value is expressed in dB. |
|coldTemperature|float64|Specifies the calibrated cold noise temperature of the noise source used in the Y-Factor method. This value is expressed in kelvin. |
|offTemperature|float64|Specifies the physical temperature of the noise source used in the Y-Factor method when the noise source is turned off. This value is expressed in kelvin. |
|arraySize|int32|Specifies the size of the array. |
## **Return Value**

|Name|Type|Description|
| :- | :- | :- |
|status|int32|Returns the status code of this operation. The status code either indicates success or describes an error or warning condition. Examine the status code from each call to an RFmx function to determine if an error has occurred.<br><br>To obtain a text description of the status code and additional information about the error condition, call the RFmxSpecAn_GetError function.<br><br>The general meaning of the status code is as follows:|

|**Value**|**Meaning**|
| :-: | :-: |
|0|Success|
|Positive Values|Warnings|
|Negative Values|Errors|

| :- | :- | :- |

# **RFmxSpecAn\_NFCfgYFactorNoiseSourceLoss**
int32 \_\_stdcall RFmxSpecAn\_NFCfgYFactorNoiseSourceLoss (niRFmxInstrHandle instrumentHandle, char selectorString[], int32 noiseSourceLossCompensationEnabled, float64 noiseSourceLossFrequency[], float64 noiseSourceLoss[], float64 noiseSourceLossTemperature, int32 arraySize);
## **Purpose**
Configures the ohmic loss inherent to the noise source used in the Y-Factor method that is common to the calibration and the measurement steps.
## **Parameters**

|*Input*|||
| :- | :- | :- |
|Name|Type|Description|
|instrumentHandle|niRFmxInstrHandle|Identifies the RFmx session. You can obtain this parameter from the RFmxSpecAn_Initialize function.|
|selectorString|char[]|Comprises the signal name. If you do not specify the signal name, the default signal instance is used.<br><br>Example:<br><br>""<br><br>"signal::sig1"<br><br>You can use the RFmxSpecAn_BuildSignalString.|
|noiseSourceLossCompensationEnabled|int32|Specifies whether the noise figure (NF) measurement should account for ohmic losses inherent to the noise source used in the Y-Factor method common to the calibration and measurement steps. |
|noiseSourceLossFrequency|float64[]|Specifies the array of the frequencies corresponding to the ohmic loss inherent to the noise source used in the Y-Factor method specified by the **noiseSourceLoss** parameter. This value is expressed in Hz. |
|noiseSourceLoss|float64[]|Specifies an array of the ohmic losses inherent to the noise source used in the Y-Factor method. This value is expressed in dB. This loss is accounted for by the NF measurement when you set the **noiseSourceLossCompensationEnabled** parameter to **true**. <br>You must specify the frequencies at which the losses were measured using the **noiseSourceLossFrequency** parameter. |
|noiseSourceLossTemperature|float64|Specifies the physical temperature of the ohmic loss elements specified in the **noiseSourceLoss** parameter. This value is expressed in kelvin. |
|arraySize|int32|Specifies the size of the array. |
## **Return Value**

|Name|Type|Description|
| :- | :- | :- |
|status|int32|Returns the status code of this operation. The status code either indicates success or describes an error or warning condition. Examine the status code from each call to an RFmx function to determine if an error has occurred.<br><br>To obtain a text description of the status code and additional information about the error condition, call the RFmxSpecAn_GetError function.<br><br>The general meaning of the status code is as follows:|

|**Value**|**Meaning**|
| :-: | :-: |
|0|Success|
|Positive Values|Warnings|
|Negative Values|Errors|

| :- | :- | :- |

# **RFmxSpecAn\_NFCfgYFactorNoiseSourceSettlingTime**
int32 \_\_stdcall RFmxSpecAn\_NFCfgYFactorNoiseSourceSettlingTime (niRFmxInstrHandle instrumentHandle, char selectorString[], float64 settlingTime);
## **Purpose**
Configures the time required for the acquisition to wait till the noise source used in the Y-Factor method settles to hot or cold state when the noise source is powered on or off.
## **Parameters**

|*Input*|||
| :- | :- | :- |
|Name|Type|Description|
|instrumentHandle|niRFmxInstrHandle|Identifies the RFmx session. You can obtain this parameter from the RFmxSpecAn_Initialize function.|
|selectorString|char[]|Comprises the signal name. If you do not specify the signal name, the default signal instance is used.<br><br>Example:<br><br>""<br><br>"signal::sig1"<br><br>You can use the RFmxSpecAn_BuildSignalString.|
|settlingTime|float64|Specifies the time to wait till the noise source used in the Y-Factor method settles to either hot or cold state when the noise source is enabled or disabled. This value is expressed in seconds. |
## **Return Value**

|Name|Type|Description|
| :- | :- | :- |
|status|int32|Returns the status code of this operation. The status code either indicates success or describes an error or warning condition. Examine the status code from each call to an RFmx function to determine if an error has occurred.<br><br>To obtain a text description of the status code and additional information about the error condition, call the RFmxSpecAn_GetError function.<br><br>The general meaning of the status code is as follows:|

|**Value**|**Meaning**|
| :-: | :-: |
|0|Success|
|Positive Values|Warnings|
|Negative Values|Errors|

| :- | :- | :- |

# **RFmxSpecAn\_NFCfgDUTInputLoss**
int32 \_\_stdcall RFmxSpecAn\_NFCfgDUTInputLoss (niRFmxInstrHandle instrumentHandle, char selectorString[], int32 DUTInputLossCompensationEnabled, float64 DUTInputLossFrequency[], float64 DUTInputLoss[], float64 DUTInputLossTemperature, int32 arraySize);
## **Purpose**
Configures the ohmic loss, as a function of frequency, of the loss elements between the noise source and the input port of the DUT, excluding the losses that are common to the calibration step and the measurement step.
## **Parameters**

|*Input*|||
| :- | :- | :- |
|Name|Type|Description|
|instrumentHandle|niRFmxInstrHandle|Identifies the RFmx session. You can obtain this parameter from the RFmxSpecAn_Initialize function.|
|selectorString|char[]|Comprises the signal name. If you do not specify the signal name, the default signal instance is used.<br><br>Example:<br><br>""<br><br>"signal::sig1"<br><br>You can use the RFmxSpecAn_BuildSignalString.|
|DUTInputLossCompensationEnabled|int32|Specifies whether the noise figure (NF) measurement accounts for ohmic losses between the noise source and the input port of the DUT, excluding the losses that are common to calibration and the measurement steps for the Y-Factor method, which are specified by the RFMXSPECAN_ATTR_NF_Y_FACTOR_NOISE_SOURCE_LOSS attribute.|

|RFMXSPECAN\_VAL\_NF\_DUT\_INPUT\_LOSS\_COMPENSATION\_ENABLED\_FALSE (0) |The measurement ignores ohmic losses.|
| :- | :- |
|RFMXSPECAN\_VAL\_NF\_DUT\_INPUT\_LOSS\_COMPENSATION\_ENABLED\_TRUE (1) |The measurement accounts for the ohmic losses.|

| :- | :- | :- |
|DUTInputLossFrequency|float64[]|Specifies an array of frequencies corresponding to the value of the **DUTInputLoss** parameter. This value is expressed in Hz. To specify a constant loss value for all frequencies, you must set this attribute to an empty array. |
|DUTInputLoss|float64[]|Specifies an array of the the ohmic losses between the noise source and the input port of the DUT, as a function of the frequency. This value is expressed in dB. You must exclude any loss which is inherent to the noise source and is common between the calibration and measurement steps, and configure the loss using the RFMXSPECAN\_ATTR\_NF\_Y\_FACTOR\_NOISE\_SOURCE\_LOSS attribute. Specify the frequencies at which the losses were measured using the **DUTInputLossFrequency** parameter. To specify a constant loss value for all frequencies, you should set the **DUTInputLossFrequency** attribute to an empty array and set the **DUTInputLossFrequency** parameter to a single element array, where the value of that element is equal to the frequency-independent loss. This loss is accounted for by the NF measurement when you set the **DUTInputLossCompensationEnabled** parameter to RFMXSPECAN\_VAL\_NF\_DUT\_INPUT\_LOSS\_COMPENSATION\_ENABLED\_TRUE. |
|DUTInputLossTemperature|float64|Specifies the physical temperature of the ohmic loss elements considered in the **DUTInputLoss** parameter. This value is expressed in kelvin. |
|arraySize|int32|Specifies the size of the array. |
## **Return Value**

|Name|Type|Description|
| :- | :- | :- |
|status|int32|Returns the status code of this operation. The status code either indicates success or describes an error or warning condition. Examine the status code from each call to an RFmx function to determine if an error has occurred.<br><br>To obtain a text description of the status code and additional information about the error condition, call the RFmxSpecAn_GetError function.<br><br>The general meaning of the status code is as follows:|

|**Value**|**Meaning**|
| :-: | :-: |
|0|Success|
|Positive Values|Warnings|
|Negative Values|Errors|

| :- | :- | :- |

# **RFmxSpecAn\_NFCfgDUTOutputLoss**
int32 \_\_stdcall RFmxSpecAn\_NFCfgDUTOutputLoss (niRFmxInstrHandle instrumentHandle, char selectorString[], int32 DUTOutputLossCompensationEnabled, float64 DUTOutputLossFrequency[], float64 DUTOutputLoss[], float64 DUTOutputLossTemperature, int32 arraySize);
## **Purpose**
Configures the ohmic loss, as a function of frequency, of the loss elements between the output port of the DUT and the input port of the analyzer.
## **Parameters**

|*Input*|||
| :- | :- | :- |
|Name|Type|Description|
|instrumentHandle|niRFmxInstrHandle|Identifies the RFmx session. You can obtain this parameter from the RFmxSpecAn_Initialize function.|
|selectorString|char[]|Comprises the signal name. If you do not specify the signal name, the default signal instance is used.<br><br>Example:<br><br>""<br><br>"signal::sig1"<br><br>You can use the RFmxSpecAn_BuildSignalString.|
|DUTOutputLossCompensationEnabled|int32|Specifies whether the noise figure (NF) measurement accounts for ohmic losses between the output port of the DUT and the input port of the analyzer. |

|RFMXSPECAN\_VAL\_NF\_DUT\_OUTPUT\_LOSS\_COMPENSATION\_ENABLED\_FALSE (0) |The measurement ignores ohmic losses.|
| :- | :- |
|RFMXSPECAN\_VAL\_NF\_DUT\_OUTPUT\_LOSS\_COMPENSATION\_ENABLED\_TRUE (1) |The measurement accounts for the ohmic losses.|

| :- | :- | :- |
|DUTOutputLossFrequency|float64[]|Specifies the array of frequencies corresponding to the value of the RFMXSpecAn_ATTR_NF_DUT_OUTPUT_LOSS attribute. This value is expressed in Hz. |
|DUTOutputLoss|float64[]|Specifies the array of ohmic losses between the output port of the DUT and the input port of the analyzer, as a function of frequency. This value is expressed in dB. This loss is accounted for by the NF measurement when you set the **DUTOutputLossCompensationEnabled** parameter to RFMXSPECAN\_VAL\_NF\_DUT\_OUTPUT\_LOSS\_COMPENSATION\_ENABLED\_TRUE. <br>Specify the array of frequencies at which the losses were measured using the **DUTOutputLossFrequency** parameter. |
|DUTOutputLossTemperature|float64|Specifies the physical temperature of the ohmic loss elements specified by the RFMXSpecAn_ATTR_NF_DUT_OUTPUT_LOSS attribute. This value is expressed in kelvin. |
|arraySize|int32|Specifies the size of the array.|
## **Return Value**

|Name|Type|Description|
| :- | :- | :- |
|status|int32|Returns the status code of this operation. The status code either indicates success or describes an error or warning condition. Examine the status code from each call to an RFmx function to determine if an error has occurred.<br><br>To obtain a text description of the status code and additional information about the error condition, call the RFmxSpecAn_GetError function.<br><br>The general meaning of the status code is as follows:|

|**Value**|**Meaning**|
| :-: | :-: |
|0|Success|
|Positive Values|Warnings|
|Negative Values|Errors|

| :- | :- | :- |

# **RFmxSpecAn\_NFCfgCalibrationLoss**
int32 \_\_stdcall RFmxSpecAn\_NFCfgCalibrationLoss (niRFmxInstrHandle instrumentHandle, char selectorString[], int32 calibrationLossCompensationEnabled, float64 calibrationLossFrequency[], float64 calibrationLoss[], float64 calibrationLossTemperature, int32 arraySize);
## **Purpose**
Configures the ohmic loss, as a function of frequency, of the loss elements between the noise source and the input port of the analyzer during the calibration step, excluding the loss specified as the noise source loss.
## **Parameters**

|*Input*|||
| :- | :- | :- |
|Name|Type|Description|
|instrumentHandle|niRFmxInstrHandle|Identifies the RFmx session. You can obtain this parameter from the RFmxSpecAn_Initialize function.|
|selectorString|char[]|Comprises the signal name. If you do not specify the signal name, the default signal instance is used.<br><br>Example:<br><br>""<br><br>"signal::sig1"<br><br>You can use the RFmxSpecAn_BuildSignalString.|
|calibrationLossCompensationEnabled|int32|Specifies whether the noise figure (NF) measurement accounts for the ohmic losses between the noise source and input port of the analyzer during the calibration step, excluding any losses which you have specified using the RFMXSPECAN_ATTR_NF_Y_FACTOR_NOISE_SOURCE_LOSS attribute. |

|RFMXSPECAN\_VAL\_NF\_CALIBRATION\_LOSS\_COMPENSATION\_ENABLED\_FALSE (0) |The NF measurement ignores the ohmic losses.|
| :- | :- |
|RFMXSPECAN\_VAL\_NF\_CALIBRATION\_LOSS\_COMPENSATION\_ENABLED\_TRUE (1) |The NF measurement accounts for the ohmic losses.|

| :- | :- | :- |
|calibrationLossFrequency|float64[]|Specifies an array of frequencies corresponding to the ohmic losses between the source and the input port of the analyzer. This value is expressed in Hz. This parameter is applicable only when you set the RFMXSPECAN_ATTR_NF_Y_FACTOR_MODE attribute to RFMXSPECAN\_VAL\_NF\_COLD\_SOURCE\_MODE\_CALIBRATE and set the RFMXSPECAN\_ATTR\_NF\_MEASUREMENT\_METHOD attribute to RFMXSPECAN\_VAL\_NF\_MEASUREMENT\_METHOD\_COLD\_SOURCE. |
|calibrationLoss|float64[]|Specifies the array of ohmic losses between the noise source and input port of the analyzer during calibration, as a function of frequency. You must exclude any loss specified by the RFMXSPECAN_ATTR_NF_Y_FACTOR_NOISE_SOURCE_LOSS attribute. This loss is accounted for by the NF measurement when you set the **calibrationLossCompensationEnabled** parameter to RFMXSPECAN\_VAL\_NF\_CALIBRATION\_LOSS\_COMPENSATION\_ENABLED\_TRUE. <br>This parameter specifies the frequencies at which the **calibrationLossFrequency** parameter measures the losses. |
|calibrationLossTemperature|float64|Specifies the physical temperature of the ohmic loss elements specified by the RFMXSPECAN_ATTR_NF_CALIBRATION_LOSS attribute. This value is expressed in kelvin. |
|arraySize|int32|Specifies the size of the array.|
## **Return Value**

|Name|Type|Description|
| :- | :- | :- |
|status|int32|Returns the status code of this operation. The status code either indicates success or describes an error or warning condition. Examine the status code from each call to an RFmx function to determine if an error has occurred.<br><br>To obtain a text description of the status code and additional information about the error condition, call the RFmxSpecAn_GetError function.<br><br>The general meaning of the status code is as follows:|

|**Value**|**Meaning**|
| :-: | :-: |
|0|Success|
|Positive Values|Warnings|
|Negative Values|Errors|

| :- | :- | :- |

# **RFmxSpecAn\_NFCfgColdSourceMode**
int32 \_\_stdcall RFmxSpecAn\_NFCfgColdSourceMode (niRFmxInstrHandle instrumentHandle, char selectorString[], int32 coldSourceMode);
## **Purpose**
Configures the cold source based noise figure (NF) measurement to perform the calibration step or the measurement step.
## **Parameters**

|*Input*|||
| :- | :- | :- |
|Name|Type|Description|
|instrumentHandle|niRFmxInstrHandle|Identifies the RFmx session. You can obtain this parameter from the RFmxSpecAn_Initialize function.|
|selectorString|char[]|Comprises the signal name. If you do not specify the signal name, the default signal instance is used.<br><br>Example:<br><br>""<br><br>"signal::sig1"<br><br>You can use the RFmxSpecAn_BuildSignalString.|
|coldSourceMode|int32|Specifies whether the measurement should calibrate the noise characteristics of the analyzer or compute the noise characteristics of the DUT for the cold source method. |

|RFMXSPECAN\_VAL\_NF\_COLD\_SOURCE\_MODE\_MEASURE (0) |NF measurement computes the noise characteristics of the DUT and compensates for the noise figure of the analyzer.|
| :- | :- |
|RFMXSPECAN\_VAL\_NF\_COLD\_SOURCE\_MODE\_CALIBRATE (1) |NF measurement computes the noise characteristics of the analyzer.|

| :- | :- | :- |
## **Return Value**

|Name|Type|Description|
| :- | :- | :- |
|status|int32|Returns the status code of this operation. The status code either indicates success or describes an error or warning condition. Examine the status code from each call to an RFmx function to determine if an error has occurred.<br><br>To obtain a text description of the status code and additional information about the error condition, call the RFmxSpecAn_GetError function.<br><br>The general meaning of the status code is as follows:|

|**Value**|**Meaning**|
| :-: | :-: |
|0|Success|
|Positive Values|Warnings|
|Negative Values|Errors|

| :- | :- | :- |

# **RFmxSpecAn\_NFCfgColdSourceInputTermination**
int32 \_\_stdcall RFmxSpecAn\_NFCfgColdSourceInputTermination (niRFmxInstrHandle instrumentHandle, char selectorString[], float64 terminationVSWR[], float64 terminationVSWRFrequency[], float64 terminationTemperature, int32 arraySize);
## **Purpose**
Configures the characteristics of the microwave termination used as a noise source in the cold source method.
## **Parameters**

|*Input*|||
| :- | :- | :- |
|Name|Type|Description|
|instrumentHandle|niRFmxInstrHandle|Identifies the RFmx session. You can obtain this parameter from the RFmxSpecAn_Initialize function.|
|selectorString|char[]|Comprises the signal name. If you do not specify the signal name, the default signal instance is used.<br><br>Example:<br><br>""<br><br>"signal::sig1"<br><br>You can use the RFmxSpecAn_BuildSignalString.|
|terminationVSWR|float64[]|Specifies an array of voltage standing wave ratios (VSWR) as a function of frequency of the microwave termination used as the noise source in cold source method. The corresponding array of frequencies is specified by the **terminationVSWRFrequency** parameter. <br>In most cases, the exact VSWR of the microwave termination may not be known. Hence, NI recommends that you set this parameter to an empty array, in which case the noise figure (NF) measurement assumes that the VSWR of the microwave termination is unity for all frequencies. |
|terminationVSWRFrequency|float64[]|Specifies an array of frequencies corresponding to the VSWRs of the microwave termination used in the cold source method as specified by the **terminationVSWR** parameter. This value is expressed in Hz. |
|terminationTemperature|float64|Specifies the physical temperature of the microwave termination used as the noise source in the cold source method. This value is expressed in kelvin. |
|arraySize|int32|Specifies the size of the array. |
## **Return Value**

|Name|Type|Description|
| :- | :- | :- |
|status|int32|Returns the status code of this operation. The status code either indicates success or describes an error or warning condition. Examine the status code from each call to an RFmx function to determine if an error has occurred.<br><br>To obtain a text description of the status code and additional information about the error condition, call the RFmxSpecAn_GetError function.<br><br>The general meaning of the status code is as follows:|

|**Value**|**Meaning**|
| :-: | :-: |
|0|Success|
|Positive Values|Warnings|
|Negative Values|Errors|

| :- | :- | :- |

# **RFmxSpecAn\_NFCfgColdSourceDUTSParameters**
int32 \_\_stdcall RFmxSpecAn\_NFCfgColdSourceDUTSParameters (niRFmxInstrHandle instrumentHandle, char selectorString[], float64 DUTSParametersFrequency[], float64 DUTS21[], float64 DUTS12[], float64 DUTS11[], float64 DUTS22[], int32 arraySize);
## **Purpose**
Configures the scattering parameters of the DUT as a function of the frequency, for use in the cold source measurement method.
## **Parameters**

|*Input*|||
| :- | :- | :- |
|Name|Type|Description|
|instrumentHandle|niRFmxInstrHandle|Identifies the RFmx session. You can obtain this parameter from the RFmxSpecAn_Initialize function.|
|selectorString|char[]|Comprises the signal name. If you do not specify the signal name, the default signal instance is used.<br><br>Example:<br><br>""<br><br>"signal::sig1"<br><br>You can use the RFmxSpecAn_BuildSignalString.|
|DUTSParametersFrequency|float64[]|Specifies the array of frequencies corresponding to the s-parameters of the DUT specified by the **DUTS21**, **DUTS12**, **DUTS11**, and **DUTS22** parameters. This value is expressed in Hz. |
|DUTS21|float64[]|Specifies an array of the gains of the DUT as a function of frequency, when the output port of the DUT is terminated with an impedance equal to the characteristic impedance. This value is expressed in dB. The corresponding array of frequencies is specified by the **DUTSParametersFrequency** parameter. |
|DUTS12|float64[]|Specifies an array of the input-isolations of the DUT as a function of frequency, when the input port of the DUT is terminated with an impedance equal to the characteristic impedance. This value is expressed in dB. The corresponding array of frequencies is specified by the **DUTSParametersFrequency** parameter. |
|DUTS11|float64[]|Specifies an array of the input-reflections of the DUT as a function of frequency, when the output port of the DUT is terminated with an impedance equal to the characteristic impedance. This value is expressed in dB. The corresponding array of frequencies is specified by the **DUTSParametersFrequency** parameter. |
|DUTS22|float64[]|Specifies an array of the output-reflections of the DUT as a function of frequency, when the input port of the DUT is terminated with an impedance equal to the characteristic impedance. This value is expressed in dB. The corresponding array of frequencies is specified by the **DUTSParametersFrequency** parameter. |
|arraySize|int32|Specifies the size of the array. |
## **Return Value**

|Name|Type|Description|
| :- | :- | :- |
|status|int32|Returns the status code of this operation. The status code either indicates success or describes an error or warning condition. Examine the status code from each call to an RFmx function to determine if an error has occurred.<br><br>To obtain a text description of the status code and additional information about the error condition, call the RFmxSpecAn_GetError function.<br><br>The general meaning of the status code is as follows:|

|**Value**|**Meaning**|
| :-: | :-: |
|0|Success|
|Positive Values|Warnings|
|Negative Values|Errors|

| :- | :- | :- |

# **RFmxSpecAn\_NFValidateCalibrationData**
int32 \_\_stdcall RFmxSpecAn\_NFValidateCalibrationData( niRFmxInstrHandle instrumentHandle, char selectorString[], int32\* calibrationDataValid );
## **Purpose**
Indicates whether calibration data is valid for configuration specified by the signal name in the **Selector string** attribute.
## **Parameters**

|*Input*|||
| :- | :- | :- |
|Name|Type|Description|
|instrumentHandle|niRFmxInstrHandle|Identifies the RFmx session. You can obtain this parameter from the RFmxSpecAn_Initialize function.|
|selectorString|char[]|Comprises the signal name. If you do not specify the signal name, the default signal instance is used.<br><br>Example:<br><br>""<br><br>"signal::sig1"<br><br>You can use the RFmxSpecAn_BuildSignalString.|
|calibrationDataValid|int32\*|Returns whether the calibration data is valid.|


|RFMXSPECAN\_VAL\_CALIBRATION\_DATA\_VALID\_FALSE (0)|Returns false if the calibration data is not present for one or more frequency points in the list. |
| :- | :- |
|RFMXSPECAN\_VAL\_CALIBRATION\_DATA\_VALID\_TRUE (1)|Returns true if the calibration data is present for all frequencies in the list. |
## **Return Value**

|Name|Type|Description|
| :- | :- | :- |
|status|int32|Returns the status code of this operation. The status code either indicates success or describes an error or warning condition. Examine the status code from each call to an RFmx function to determine if an error has occurred.<br><br>To obtain a text description of the status code and additional information about the error condition, call the RFmxSpecAn_GetError function.<br><br>The general meaning of the status code is as follows:|

|**Value**|**Meaning**|
| :-: | :-: |
|0|Success|
|Positive Values|Warnings|
|Negative Values|Errors|

| :- | :- | :- |

# Phasenoise Configure

# **RFmxSpecAn\_PhaseNoiseCfgRangeDefinition**
int32 \_\_stdcall RFmxSpecAn\_PhaseNoiseCfgRangeDefinition (niRFmxInstrHandle instrumentHandle, char selectorString[], int32 rangeDefinition);
## **Purpose**
Specifies how the measurement computes offset subranges.
## **Parameters**

|*Input*|||
| :- | :- | :- |
|Name|Type|Description|
|instrumentHandle|niRFmxInstrHandle|Identifies the RFmx session. You can obtain this parameter from the RFmxSpecAn_Initialize function.|
|selectorString|char[]|Comprises the signal name. If you do not specify the signal name, the default signal instance is used.<br><br>Example:<br><br>""<br><br>"signal::sig1"<br><br>You can use the RFmxSpecAn_BuildSignalString.|
|rangeDefinition|int32|Specifies how the measurement computes offset subranges. |

|RFMXSPECAN\_VAL\_PHASENOISE\_RANGE\_DEFINITION\_MANUAL (0) |Specify the offset sub-ranges used for the measurement. Use the RFMXSPECAN\_ATTR\_PHASENOISE\_RANGE\_START\_FREQUENCY attribute and the RFMXSPECAN\_ATTR\_PHASENOISE\_RANGE\_STOP\_FREQUENCY attribute to configure single or multiple range start and range stop frequencies.|
| :- | :- |
|RFMXSPECAN\_VAL\_PHASENOISE\_RANGE\_DEFINITION\_AUTO (1) |Measurement computes offset sub-ranges by dividing the user configured offset range into multiple decade sub-ranges. The range is specified by the RFMXSPECAN\_ATTR\_PHASENOISE\_START\_FREQUENCY and the RFMXSPECAN\_ATTR\_PHASENOISE\_STOP\_FREQUENCY attributes.|

| :- | :- | :- |
## **Return Value**

|Name|Type|Description|
| :- | :- | :- |
|status|int32|Returns the status code of this operation. The status code either indicates success or describes an error or warning condition. Examine the status code from each call to an RFmx function to determine if an error has occurred.<br><br>To obtain a text description of the status code and additional information about the error condition, call the RFmxSpecAn_GetError function.<br><br>The general meaning of the status code is as follows:|

|**Value**|**Meaning**|
| :-: | :-: |
|0|Success|
|Positive Values|Warnings|
|Negative Values|Errors|

| :- | :- | :- |

# **RFmxSpecAn\_PhaseNoiseCfgAutoRange**
int32 \_\_stdcall RFmxSpecAn\_PhaseNoiseCfgAutoRange (niRFmxInstrHandle instrumentHandle, char selectorString[], float64 startFrequency, float64 stopFrequency, float64 RBWPercentage);
## **Purpose**
Configures the offset range and the RBW percentage when you set the RFMXSpecAn_ATTR_PHASENOISE_RANGE_DEFINITION attribute to RFMXSPECAN\_VAL\_PHASENOISE\_RANGE\_DEFINITION\_AUTO. 
## **Parameters**

|*Input*|||
| :- | :- | :- |
|Name|Type|Description|
|instrumentHandle|niRFmxInstrHandle|Identifies the RFmx session. You can obtain this parameter from the RFmxSpecAn_Initialize function.|
|selectorString|char[]|Comprises the signal name. If you do not specify the signal name, the default signal instance is used.<br><br>Example:<br><br>""<br><br>"signal::sig1"<br><br>You can use the RFmxSpecAn_BuildSignalString.|
|startFrequency|float64|Specifies the start frequency of the offset frequency when you set the RFMXSPECAN\_ATTR\_PHASENOISE\_RANGE\_DEFINITION attribute to RFMXSPECAN\_VAL\_PHASENOISE\_RANGE\_DEFINITION\_AUTO. This value is expressed in Hz. |
|stopFrequency|float64|Specifies the stop frequency of the offset frequency range when you set the RFMXSPECAN\_ATTR\_PHASENOISE\_RANGE\_DEFINITION attribute to RFMXSPECAN\_VAL\_PHASENOISE\_RANGE\_DEFINITION\_AUTO. This value is expressed in Hz. |
|RBWPercentage|float64|Specifies the RBW as a percentage of the start frequencyof each sub-range when you set the RFMXSPECAN\_ATTR\_PHASENOISE\_RANGE\_DEFINITION attribute to RFMXSPECAN\_VAL\_PHASENOISE\_RANGE\_DEFINITION\_AUTO. This value is expressed as a percentage. |
## **Return Value**

|Name|Type|Description|
| :- | :- | :- |
|status|int32|Returns the status code of this operation. The status code either indicates success or describes an error or warning condition. Examine the status code from each call to an RFmx function to determine if an error has occurred.<br><br>To obtain a text description of the status code and additional information about the error condition, call the RFmxSpecAn_GetError function.<br><br>The general meaning of the status code is as follows:|

|**Value**|**Meaning**|
| :-: | :-: |
|0|Success|
|Positive Values|Warnings|
|Negative Values|Errors|

| :- | :- | :- |

# **RFmxSpecAn\_PhaseNoiseCfgNumberOfRanges**
int32 \_\_stdcall RFmxSpecAn\_PhaseNoiseCfgNumberOfRanges (niRFmxInstrHandle instrumentHandle, char selectorString[], int32 numberOfRanges);
## **Purpose**
Configures the number of offset ranges when you set the RFMXSpecAn_ATTR_PHASENOISE_RANGE_DEFINITION attribute to **Manual**.
## **Parameters**

|*Input*|||
| :- | :- | :- |
|Name|Type|Description|
|instrumentHandle|niRFmxInstrHandle|Identifies the RFmx session. You can obtain this parameter from the RFmxSpecAn_Initialize function.|
|selectorString|char[]|Comprises the signal name. If you do not specify the signal name, the default signal instance is used.<br><br>Example:<br><br>""<br><br>"signal::sig1"<br><br>You can use the RFmxSpecAn_BuildSignalString.|
|numberOfRanges|int32|Specifies the number of manual ranges. |
## **Return Value**

|Name|Type|Description|
| :- | :- | :- |
|status|int32|Returns the status code of this operation. The status code either indicates success or describes an error or warning condition. Examine the status code from each call to an RFmx function to determine if an error has occurred.<br><br>To obtain a text description of the status code and additional information about the error condition, call the RFmxSpecAn_GetError function.<br><br>The general meaning of the status code is as follows:|

|**Value**|**Meaning**|
| :-: | :-: |
|0|Success|
|Positive Values|Warnings|
|Negative Values|Errors|

| :- | :- | :- |

# **RFmxSpecAn\_PhaseNoiseCfgRangeArray**
int32 \_\_stdcall RFmxSpecAn\_PhaseNoiseCfgRangeArray (niRFmxInstrHandle instrumentHandle, char selectorString[], float64 rangeStartFrequency[], float64 rangeStopFrequency[], float64 rangeRBWPercentage[], int32 rangeAveragingCount[], int32 numberOfElements);
## **Purpose**
Configures an array of the offset range, RBW percentage and averaging count when you set the RFMXSpecAn_ATTR_PHASENOISE_RANGE_DEFINITION attribute to RFMXSPECAN\_VAL\_PHASENOISE\_RANGE\_DEFINITION\_MANUAL.
## **Parameters**

|*Input*|||
| :- | :- | :- |
|Name|Type|Description|
|instrumentHandle|niRFmxInstrHandle|Identifies the RFmx session. You can obtain this parameter from the RFmxSpecAn_Initialize function.|
|selectorString|char[]|Comprises the signal name. If you do not specify the signal name, the default signal instance is used.<br><br>Example:<br><br>""<br><br>"signal::sig1"<br><br>You can use the RFmxSpecAn_BuildSignalString.|
|rangeStartFrequency|float64[]|Specifies the start frequency for the specified subrange when you set the RFMXSPECAN\_ATTR\_PHASENOISE\_RANGE\_DEFINITION attribute to RFMXSPECAN\_VAL\_PHASENOISE\_RANGE\_DEFINITION\_MANUAL. |
|rangeStopFrequency|float64[]|Specifies the stop frequency for the specified subrange when you set the RFMXSPECAN\_ATTR\_PHASENOISE\_RANGE\_DEFINITION attribute to RFMXSPECAN\_VAL\_PHASENOISE\_RANGE\_DEFINITION\_MANUAL. This value is expressed in Hz. |
|rangeRBWPercentage|float64[]|Specifies the RBW of the start offset of each sub-range. This value is expressed as a percentage. |
|rangeAveragingCount|int32[]|Specifies the averaging count for the specified range. |
|numberOfElements|int32|Specifies the number of elements in each array.|
## **Return Value**

|Name|Type|Description|
| :- | :- | :- |
|status|int32|Returns the status code of this operation. The status code either indicates success or describes an error or warning condition. Examine the status code from each call to an RFmx function to determine if an error has occurred.<br><br>To obtain a text description of the status code and additional information about the error condition, call the RFmxSpecAn_GetError function.<br><br>The general meaning of the status code is as follows:|

|**Value**|**Meaning**|
| :-: | :-: |
|0|Success|
|Positive Values|Warnings|
|Negative Values|Errors|

| :- | :- | :- |

# **RFmxSpecAn\_PhaseNoiseCfgAveragingMultiplier**
int32 \_\_stdcall RFmxSpecAn\_PhaseNoiseCfgAveragingMultiplier (niRFmxInstrHandle instrumentHandle, char selectorString[], int32 averagingMultiplier);
## **Purpose**
Configures the averaging multiplier.
## **Parameters**

|*Input*|||
| :- | :- | :- |
|Name|Type|Description|
|instrumentHandle|niRFmxInstrHandle|Identifies the RFmx session. You can obtain this parameter from the RFmxSpecAn_Initialize function.|
|selectorString|char[]|Comprises the signal name. If you do not specify the signal name, the default signal instance is used.<br><br>Example:<br><br>""<br><br>"signal::sig1"<br><br>You can use the RFmxSpecAn_BuildSignalString.|
|averagingMultiplier|int32|Specifies the factor by which the averaging count for each sub-range to increase. |
## **Return Value**

|Name|Type|Description|
| :- | :- | :- |
|status|int32|Returns the status code of this operation. The status code either indicates success or describes an error or warning condition. Examine the status code from each call to an RFmx function to determine if an error has occurred.<br><br>To obtain a text description of the status code and additional information about the error condition, call the RFmxSpecAn_GetError function.<br><br>The general meaning of the status code is as follows:|

|**Value**|**Meaning**|
| :-: | :-: |
|0|Success|
|Positive Values|Warnings|
|Negative Values|Errors|

| :- | :- | :- |

# **RFmxSpecAn\_PhaseNoiseCfgSmoothing**
int32 \_\_stdcall RFmxSpecAn\_PhaseNoiseCfgSmoothing (niRFmxInstrHandle instrumentHandle, char selectorString[], int32 smoothingType, float64 smoothingPercentage);
## **Purpose**
Configures the smoothing type and smoothing percentage used to smoothen the measured log plot trace.
## **Parameters**

|*Input*|||
| :- | :- | :- |
|Name|Type|Description|
|instrumentHandle|niRFmxInstrHandle|Identifies the RFmx session. You can obtain this parameter from the RFmxSpecAn_Initialize function.|
|selectorString|char[]|Comprises the signal name. If you do not specify the signal name, the default signal instance is used.<br><br>Example:<br><br>""<br><br>"signal::sig1"<br><br>You can use the RFmxSpecAn_BuildSignalString.|
|smoothingType|int32|Specifies the smoothing type used to smoothen a log plot trace. |

|RFMXSPECAN\_VAL\_PHASENOISE\_SMOOTHING\_TYPE\_NONE (0) |Smoothing is disabled. |
| :- | :- |
|RFMXSPECAN\_VAL\_PHASENOISE\_SMOOTHING\_TYPE\_LINEAR (1) |Performs linear moving average filtering on the measured phase noise log plot trace. |
|RFMXSPECAN\_VAL\_PHASENOISE\_SMOOTHING\_TYPE\_LOGARITHMIC (2) |Performs logarithmic moving average filtering on the measured phase noise log plot trace. |
|RFMXSPECAN\_VAL\_PHASENOISE\_SMOOTHING\_TYPE\_MEDIAN (3) |Performs moving median filtering on the measured phase noise log plot trace. |

| :- | :- | :- |
|smoothingPercentage|float64|Specifies the number of points to use in the moving average filter as a percentage of total number of points in the log plot trace. This value is expressed as a percentage. |
## **Return Value**

|Name|Type|Description|
| :- | :- | :- |
|status|int32|Returns the status code of this operation. The status code either indicates success or describes an error or warning condition. Examine the status code from each call to an RFmx function to determine if an error has occurred.<br><br>To obtain a text description of the status code and additional information about the error condition, call the RFmxSpecAn_GetError function.<br><br>The general meaning of the status code is as follows:|

|**Value**|**Meaning**|
| :-: | :-: |
|0|Success|
|Positive Values|Warnings|
|Negative Values|Errors|

| :- | :- | :- |

# **RFmxSpecAn\_PhaseNoiseCfgSpotNoiseFrequencyList**
int32 \_\_stdcall RFmxSpecAn\_PhaseNoiseCfgSpotNoiseFrequencyList (niRFmxInstrHandle instrumentHandle, char selectorString[], float64 frequencyList[], int32 arraySize);
## **Purpose**
Configures a list of frequencies at which the phase noise values are to be read using the smoothed log plot trace.
## **Parameters**

|*Input*|||
| :- | :- | :- |
|Name|Type|Description|
|instrumentHandle|niRFmxInstrHandle|Identifies the RFmx session. You can obtain this parameter from the RFmxSpecAn_Initialize function.|
|selectorString|char[]|Comprises the signal name. If you do not specify the signal name, the default signal instance is used.<br><br>Example:<br><br>""<br><br>"signal::sig1"<br><br>You can use the RFmxSpecAn_BuildSignalString.|
|frequencyList|float64[]|Specifies an array of offset frequencies at which the corresponding phase noise is measured using the smoothed log plot trace. This value is expressed in Hz. |
|arraySize|int32|Specifies the size of the array.|
## **Return Value**

|Name|Type|Description|
| :- | :- | :- |
|status|int32|Returns the status code of this operation. The status code either indicates success or describes an error or warning condition. Examine the status code from each call to an RFmx function to determine if an error has occurred.<br><br>To obtain a text description of the status code and additional information about the error condition, call the RFmxSpecAn_GetError function.<br><br>The general meaning of the status code is as follows:|

|**Value**|**Meaning**|
| :-: | :-: |
|0|Success|
|Positive Values|Warnings|
|Negative Values|Errors|

| :- | :- | :- |

# **RFmxSpecAn\_PhaseNoiseCfgIntegratedNoise**
int32 \_\_stdcall RFmxSpecAn\_PhaseNoiseCfgIntegratedNoise (niRFmxInstrHandle instrumentHandle, char selectorString[], int32 integratedNoiseRangeDefinition, float64 integratedNoiseStartFrequency[], float64 integratedNoiseStopFrequency[], int32 arraySize);
## **Purpose**
Configures the integrated noise ranges. The smoothed log plot trace is used when computing integrated measurements.
## **Parameters**

|*Input*|||
| :- | :- | :- |
|Name|Type|Description|
|instrumentHandle|niRFmxInstrHandle|Identifies the RFmx session. You can obtain this parameter from the RFmxSpecAn_Initialize function.|
|selectorString|char[]|Comprises the signal name. If you do not specify the signal name, the default signal instance is used.<br><br>Example:<br><br>""<br><br>"signal::sig1"<br><br>You can use the RFmxSpecAn_BuildSignalString.|
|integratedNoiseRangeDefinition|int32|Specifies whether to use the complete measurement range for computing integrated measurements, or to use the range that you specify. |
|integratedNoiseStartFrequency|float64[]|Specifies an array of the start frequencies for integrated measurement. This value is expressed in Hz. |
|integratedNoiseStopFrequency|float64[]|Specifies an array of the stop offset frequencies for integrated measurement. This value is expressed in Hz. |
|arraySize|int32|Specifies the size of the array.|
## **Return Value**

|Name|Type|Description|
| :- | :- | :- |
|status|int32|Returns the status code of this operation. The status code either indicates success or describes an error or warning condition. Examine the status code from each call to an RFmx function to determine if an error has occurred.<br><br>To obtain a text description of the status code and additional information about the error condition, call the RFmxSpecAn_GetError function.<br><br>The general meaning of the status code is as follows:|

|**Value**|**Meaning**|
| :-: | :-: |
|0|Success|
|Positive Values|Warnings|
|Negative Values|Errors|

| :- | :- | :- |

# **RFmxSpecAn\_PhaseNoiseCfgSpurRemoval**
int32 \_\_stdcall RFmxSpecAn\_PhaseNoiseCfgSpurRemoval (niRFmxInstrHandle instrumentHandle, char selectorString[], int32 spurRemovalEnabled, float64 peakExcursion);
## **Purpose**
Configures enabling or disabling of the spur removal and the peak excursion to use when spur removal is enabled.
## **Parameters**

|*Input*|||
| :- | :- | :- |
|Name|Type|Description|
|instrumentHandle|niRFmxInstrHandle|Identifies the RFmx session. You can obtain this parameter from the RFmxSpecAn_Initialize function.|
|selectorString|char[]|Comprises the signal name. If you do not specify the signal name, the default signal instance is used.<br><br>Example:<br><br>""<br><br>"signal::sig1"<br><br>You can use the RFmxSpecAn_BuildSignalString.|
|spurRemovalEnabled|int32|Specifies whether the spur removal is enabled or disabled.|

|RFMXSPECAN\_VAL\_PHASENOISE\_SPUR\_REMOVAL\_ENABLED\_FALSE (0) |Disables spur removal on the log plot trace.|
| :- | :- |
|RFMXSPECAN\_VAL\_PHASENOISE\_SPUR\_REMOVAL\_ENABLED\_TRUE (1) |Enables spur removal on the log plot trace.|

| :- | :- | :- |
|peakExcursion|float64|Specifies the minimum amplitude variation required in a signal to be considered as a peak. The signal must rise and fall above the threshold level by at least the peak excursion value to be considered as an eligible peak. The threshold is a curve fit performed on the measured phase noise.|
## **Return Value**

|Name|Type|Description|
| :- | :- | :- |
|status|int32|Returns the status code of this operation. The status code either indicates success or describes an error or warning condition. Examine the status code from each call to an RFmx function to determine if an error has occurred.<br><br>To obtain a text description of the status code and additional information about the error condition, call the RFmxSpecAn_GetError function.<br><br>The general meaning of the status code is as follows:|

|**Value**|**Meaning**|
| :-: | :-: |
|0|Success|
|Positive Values|Warnings|
|Negative Values|Errors|

| :- | :- | :- |

# **RFmxSpecAn\_PhaseNoiseCfgCancellation**
int32 \_\_stdcall RFmxSpecAn\_PhaseNoiseCfgCancellation (niRFmxInstrHandle instrumentHandle, char selectorString[], int32 cancellationEnabled, float64 cancellationThreshold, float32 frequency[], float32 referencePhaseNoise[], int32 arraySize);
## **Purpose**
Configures the enabling or disabling of the phase noise cancellation, threshold cancellation, and the reference phase noise used for cancellation.
## **Parameters**

|*Input*|||
| :- | :- | :- |
|Name|Type|Description|
|instrumentHandle|niRFmxInstrHandle|Identifies the RFmx session. You can obtain this parameter from the RFmxSpecAn_Initialize function.|
|selectorString|char[]|Comprises the signal name. If you do not specify the signal name, the default signal instance is used.<br><br>Example:<br><br>""<br><br>"signal::sig1"<br><br>You can use the RFmxSpecAn_BuildSignalString.|
|cancellationEnabled|int32|Specifies whether to enable or disable the phase noise cancellation.|

|RFMXSPECAN\_VAL\_PHASENOISE\_CANCELLATION\_ENABLED\_FALSE (0) |Disables phase noise cancellation.|
| :- | :- |
|RFMXSPECAN\_VAL\_PHASENOISE\_CANCELLATION\_ENABLED\_TRUE (1) |Enables phase noise cancellation. Specify the value to be used for phase noise cancellation in the RFMXSPECAN\_ATTR\_PHASENOISE\_CANCELLATION\_REFERENCE\_PHASE\_NOISE attribute.|

| :- | :- | :- |
|cancellationThreshold|float64|Specifies the minimum delta between the reference and pre-cancellation traces that must exist before any cancellation is performed. The delta is evaluated on a bin per bin basis. This value is expressed in dB.|
|frequency|float32[]|Specifies an array of frequency offsets where the reference phase noise has been measured. This value is expressed in Hz. |
|referencePhaseNoise|float32[]|Specifies an array of the reference phase noise at the frequency offsets. This value is expressed in dBc/Hz.|
|arraySize|int32|Specifies the size of the array.|
## **Return Value**

|Name|Type|Description|
| :- | :- | :- |
|status|int32|Returns the status code of this operation. The status code either indicates success or describes an error or warning condition. Examine the status code from each call to an RFmx function to determine if an error has occurred.<br><br>To obtain a text description of the status code and additional information about the error condition, call the RFmxSpecAn_GetError function.<br><br>The general meaning of the status code is as follows:|

|**Value**|**Meaning**|
| :-: | :-: |
|0|Success|
|Positive Values|Warnings|
|Negative Values|Errors|

| :- | :- | :- |

# PAVT Configure

# **RFmxSpecAn\_PAVTCfgMeasurementLocationType**
int32 \_\_stdcall RFmxSpecAn\_PAVTCfgMeasurementLocationType (niRFmxInstrHandle instrumentHandle, char selectorString[], int32 measurementLocationType);
## **Purpose**
Configures the measurement location type for the segments.
## **Parameters**

|*Input*|||
| :- | :- | :- |
|Name|Type|Description|
|instrumentHandle|niRFmxInstrHandle|Identifies the RFmx session. You can obtain this parameter from the RFmxSpecAn_Initialize function.|
|selectorString|char[]|Comprises the signal name. If you do not specify the signal name, the default signal instance is used.<br><br>Example:<br><br>""<br><br>"signal::sig1"<br><br>You can use the RFmxSpecAn_BuildSignalString.|
|measurementLocationType|int32|Specifies whether the location at which the segment is measured is indicated by time or trigger. |

|RFMXSPECAN\_VAL\_PAVT\_MEASUREMENT\_LOCATION\_TYPE\_TIME (0) |The measurement is performed over a single record across multiple segments separated in time. The measurement locations of the segments are specified by the RFMXSPECAN_ATTR_PAVT_SEGMENT_START_TIME attribute. The number of segments is equal to the number of segment start times.|
| :- | :- |
|RFMXSPECAN\_VAL\_PAVT\_MEASUREMENT\_LOCATION\_TYPE\_TRIGGER (1) |The measurement is performed across segments obtained in multiple records, where each record is obtained when a trigger is received. The number of segments is equal to the number of triggers (records). |

| :- | :- | :- |
## **Return Value**

|Name|Type|Description|
| :- | :- | :- |
|status|int32|Returns the status code of this operation. The status code either indicates success or describes an error or warning condition. Examine the status code from each call to an RFmx function to determine if an error has occurred.<br><br>To obtain a text description of the status code and additional information about the error condition, call the RFmxSpecAn_GetError function.<br><br>The general meaning of the status code is as follows:|

|**Value**|**Meaning**|
| :-: | :-: |
|0|Success|
|Positive Values|Warnings|
|Negative Values|Errors|

| :- | :- | :- |

# **RFmxSpecAn\_PAVTCfgMeasurementBandwidth**
int32 \_\_stdcall RFmxSpecAn\_PAVTCfgMeasurementBandwidth (niRFmxInstrHandle instrumentHandle, char selectorString[], float64 measurementBandwidth);
## **Purpose**
Configures the measurement bandwidth.
## **Parameters**

|*Input*|||
| :- | :- | :- |
|Name|Type|Description|
|instrumentHandle|niRFmxInstrHandle|Identifies the RFmx session. You can obtain this parameter from the RFmxSpecAn_Initialize function.|
|selectorString|char[]|Comprises the signal name. If you do not specify the signal name, the default signal instance is used.<br><br>Example:<br><br>""<br><br>"signal::sig1"<br><br>You can use the RFmxSpecAn_BuildSignalString.|
|measurementBandwidth|float64|Specifies the bandwidth over which the signal is measured. This value is expressed in Hz. |
## **Return Value**

|Name|Type|Description|
| :- | :- | :- |
|status|int32|Returns the status code of this operation. The status code either indicates success or describes an error or warning condition. Examine the status code from each call to an RFmx function to determine if an error has occurred.<br><br>To obtain a text description of the status code and additional information about the error condition, call the RFmxSpecAn_GetError function.<br><br>The general meaning of the status code is as follows:|

|**Value**|**Meaning**|
| :-: | :-: |
|0|Success|
|Positive Values|Warnings|
|Negative Values|Errors|

| :- | :- | :- |

# **RFmxSpecAn\_PAVTCfgMeasurementIntervalMode**
int32 \_\_stdcall RFmxSpecAn\_PAVTCfgMeasurementIntervalMode (niRFmxInstrHandle instrumentHandle, char selectorString[], int32 measurementIntervalMode);
## **Purpose**
Configures the measurement interval mode.
## **Parameters**

|*Input*|||
| :- | :- | :- |
|Name|Type|Description|
|instrumentHandle|niRFmxInstrHandle|Identifies the RFmx session. You can obtain this parameter from the RFmxSpecAn_Initialize function.|
|selectorString|char[]|Comprises the signal name. If you do not specify the signal name, the default signal instance is used.<br><br>Example:<br><br>""<br><br>"signal::sig1"<br><br>You can use the RFmxSpecAn_BuildSignalString.|
|measurementIntervalMode|int32|Specifies the mode of configuring the measurement interval. |

|RFMXSPECAN\_VAL\_PAVT\_MEASUREMENT\_INTERVAL\_MODE\_UNIFORM (0) |The time offset from the start of segment and the duration over which the measurement is performed is uniform for all segments and is given by the RFMXSPECAN_ATTR_PAVT_MEASUREMENT_OFFSET attribute respectively.|
| :- | :- |
|RFMXSPECAN\_VAL\_PAVT\_MEASUREMENT\_INTERVAL\_MODE\_VARIABLE (1) |The time offset from the start of segment and the duration over which the measurement is performed is configured separately for each segment and is given by the RFMXSPECAN_ATTR_PAVT_SEGMENT_MEASUREMENT_OFFSET attribute respectively.|

| :- | :- | :- |
## **Return Value**

|Name|Type|Description|
| :- | :- | :- |
|status|int32|Returns the status code of this operation. The status code either indicates success or describes an error or warning condition. Examine the status code from each call to an RFmx function to determine if an error has occurred.<br><br>To obtain a text description of the status code and additional information about the error condition, call the RFmxSpecAn_GetError function.<br><br>The general meaning of the status code is as follows:|

|**Value**|**Meaning**|
| :-: | :-: |
|0|Success|
|Positive Values|Warnings|
|Negative Values|Errors|

| :- | :- | :- |

# **RFmxSpecAn\_PAVTCfgNumberOfSegments**
int32 \_\_stdcall RFmxSpecAn\_PAVTCfgNumberOfSegments (niRFmxInstrHandle instrumentHandle, char selectorString[], int32 numberOfSegments);
## **Purpose**
Configures the number of segments.
## **Parameters**

|*Input*|||
| :- | :- | :- |
|Name|Type|Description|
|instrumentHandle|niRFmxInstrHandle|Identifies the RFmx session. You can obtain this parameter from the RFmxSpecAn_Initialize function.|
|selectorString|char[]|Comprises the signal name. If you do not specify the signal name, the default signal instance is used.<br><br>Example:<br><br>""<br><br>"signal::sig1"<br><br>You can use the RFmxSpecAn_BuildSignalString.|
|numberOfSegments|int32|Specifies the number of segments to be measured. |
## **Return Value**

|Name|Type|Description|
| :- | :- | :- |
|status|int32|Returns the status code of this operation. The status code either indicates success or describes an error or warning condition. Examine the status code from each call to an RFmx function to determine if an error has occurred.<br><br>To obtain a text description of the status code and additional information about the error condition, call the RFmxSpecAn_GetError function.<br><br>The general meaning of the status code is as follows:|

|**Value**|**Meaning**|
| :-: | :-: |
|0|Success|
|Positive Values|Warnings|
|Negative Values|Errors|

| :- | :- | :- |

# **RFmxSpecAn\_PAVTCfgSegmentType**
int32 \_\_stdcall RFmxSpecAn\_PAVTCfgSegmentType (niRFmxInstrHandle instrumentHandle, char selectorString[], int32 segmentType);
## **Purpose**
Configures the segment type.
## **Parameters**

|*Input*|||
| :- | :- | :- |
|Name|Type|Description|
|instrumentHandle|niRFmxInstrHandle|Identifies the RFmx session. You can obtain this parameter from the RFmxSpecAn_Initialize function.|
|selectorString|char[]|Comprises the signal name. If you do not specify the signal name, the default signal instance is used.<br><br>Example:<br><br>""<br><br>"signal::sig1"<br><br>You can use the RFmxSpecAn_BuildSignalString.|
|segmentType|int32|Specifies the type of segment. |

|RFMXSPECAN\_VAL\_PAVT\_SEGMENT\_TYPE\_PHASE\_AND\_AMPLITUDE (0) |Phase and amplitude is measured in this segment.|
| :- | :- |
|RFMXSPECAN\_VAL\_PAVT\_SEGMENT\_TYPE\_AMPLITUDE (1) |Amplitude is measured in this segment.|
|RFMXSPECAN\_VAL\_PAVT\_SEGMENT\_TYPE\_FREQUENCY\_ERROR\_MEASUREMENT (2) |Frequency error is measured in this segment.|

| :- | :- | :- |
## **Return Value**

|Name|Type|Description|
| :- | :- | :- |
|status|int32|Returns the status code of this operation. The status code either indicates success or describes an error or warning condition. Examine the status code from each call to an RFmx function to determine if an error has occurred.<br><br>To obtain a text description of the status code and additional information about the error condition, call the RFmxSpecAn_GetError function.<br><br>The general meaning of the status code is as follows:|

|**Value**|**Meaning**|
| :-: | :-: |
|0|Success|
|Positive Values|Warnings|
|Negative Values|Errors|

| :- | :- | :- |

# **RFmxSpecAn\_PAVTCfgSegmentStartTimeStep**
int32 \_\_stdcall RFmxSpecAn\_PAVTCfgSegmentStartTimeStep (niRFmxInstrHandle instrumentHandle, char selectorString[], int32 numberOfSegments, float64 segment0StartTime, float64 segmentInterval);
## **Purpose**
Configures the list of the segment start times based on **segment0StartTime** and **segmentInterval**. This function is used when the segments to be measured have equal duration.
## **Parameters**

|*Input*|||
| :- | :- | :- |
|Name|Type|Description|
|instrumentHandle|niRFmxInstrHandle|Identifies the RFmx session. You can obtain this parameter from the RFmxSpecAn_Initialize function.|
|selectorString|char[]|Comprises the signal name. If you do not specify the signal name, the default signal instance is used.<br><br>Example:<br><br>""<br><br>"signal::sig1"<br><br>You can use the RFmxSpecAn_BuildSignalString.|
|numberOfSegments|int32|Specifies the number of segments to be measured. |
|segment0StartTime|float64|Specifies the start time for segment0. This value is expressed in seconds. |
|segmentInterval|float64|Specifies the difference in the start times between consecutive segments. This value is expressed in seconds. |
## **Return Value**

|Name|Type|Description|
| :- | :- | :- |
|status|int32|Returns the status code of this operation. The status code either indicates success or describes an error or warning condition. Examine the status code from each call to an RFmx function to determine if an error has occurred.<br><br>To obtain a text description of the status code and additional information about the error condition, call the RFmxSpecAn_GetError function.<br><br>The general meaning of the status code is as follows:|

|**Value**|**Meaning**|
| :-: | :-: |
|0|Success|
|Positive Values|Warnings|
|Negative Values|Errors|

| :- | :- | :- |

# **RFmxSpecAn\_PAVTCfgSegmentStartTimeList**
int32 \_\_stdcall RFmxSpecAn\_PAVTCfgSegmentStartTimeList (niRFmxInstrHandle instrumentHandle, char selectorString[], float64 segmentStartTime[], int32 numberOfElements);
## **Purpose**
Configures the list of the segment start times. 
## **Parameters**

|*Input*|||
| :- | :- | :- |
|Name|Type|Description|
|instrumentHandle|niRFmxInstrHandle|Identifies the RFmx session. You can obtain this parameter from the RFmxSpecAn_Initialize function.|
|selectorString|char[]|Comprises the signal name. If you do not specify the signal name, the default signal instance is used.<br><br>Example:<br><br>""<br><br>"signal::sig1"<br><br>You can use the RFmxSpecAn_BuildSignalString.|
|segmentStartTime|float64[]|Specifies the start time of measurement of the segments. This value is expressed in seconds. You can use this parameter only when you set the RFMXSPECAN_ATTR_PAVT_MEASUREMENT_LOCATION_TYPE attribute to RFMXSPECAN\_VAL\_PAVT\_MEASUREMENT\_LOCATION\_TYPE\_TIME. |
|numberOfElements|int32|Specifies the number of elements in each array.|
## **Return Value**

|Name|Type|Description|
| :- | :- | :- |
|status|int32|Returns the status code of this operation. The status code either indicates success or describes an error or warning condition. Examine the status code from each call to an RFmx function to determine if an error has occurred.<br><br>To obtain a text description of the status code and additional information about the error condition, call the RFmxSpecAn_GetError function.<br><br>The general meaning of the status code is as follows:|

|**Value**|**Meaning**|
| :-: | :-: |
|0|Success|
|Positive Values|Warnings|
|Negative Values|Errors|

| :- | :- | :- |

# **RFmxSpecAn\_PAVTCfgMeasurementInterval**
int32 \_\_stdcall RFmxSpecAn\_PAVTCfgMeasurementInterval (niRFmxInstrHandle instrumentHandle, char selectorString[], float64 measurermentOffset, float64 measurermentLength);
## **Purpose**
Configures the measurement offset and measurement length for the segments.
## **Parameters**

|*Input*|||
| :- | :- | :- |
|Name|Type|Description|
|instrumentHandle|niRFmxInstrHandle|Identifies the RFmx session. You can obtain this parameter from the RFmxSpecAn_Initialize function.|
|selectorString|char[]|Comprises the signal name. If you do not specify the signal name, the default signal instance is used.<br><br>Example:<br><br>""<br><br>"signal::sig1"<br><br>You can use the RFmxSpecAn_BuildSignalString.|
|measurermentOffset|float64|Specifies the time offset from the start of the segment for which the phase and amplitude values are computed. This value is expressed in seconds. The default value is 0.|
|measurermentLength|float64|Specifies the duration within the segment over which the phase and amplitude values are computed. This value is expressed in seconds. The default value is 1 millisecond.|
## **Return Value**

|Name|Type|Description|
| :- | :- | :- |
|status|int32|Returns the status code of this operation. The status code either indicates success or describes an error or warning condition. Examine the status code from each call to an RFmx function to determine if an error has occurred.<br><br>To obtain a text description of the status code and additional information about the error condition, call the RFmxSpecAn_GetError function.<br><br>The general meaning of the status code is as follows:|

|**Value**|**Meaning**|
| :-: | :-: |
|0|Success|
|Positive Values|Warnings|
|Negative Values|Errors|

| :- | :- | :- |

# **RFmxSpecAn\_PAVTCfgSegmentMeasurementInterval**
int32 \_\_stdcall RFmxSpecAn\_PAVTCfgSegmentMeasurementInterval (niRFmxInstrHandle instrumentHandle, char selectorString[], float64 segmentMeasurementOffset, float64 segmentMeasurementLength);
## **Purpose**
Configures the segment measurement offset and length for the segments.
## **Parameters**

|*Input*|||
| :- | :- | :- |
|Name|Type|Description|
|instrumentHandle|niRFmxInstrHandle|Identifies the RFmx session. You can obtain this parameter from the RFmxSpecAn_Initialize function.|
|selectorString|char[]|Comprises the signal name. If you do not specify the signal name, the default signal instance is used.<br><br>Example:<br><br>""<br><br>"signal::sig1"<br><br>You can use the RFmxSpecAn_BuildSignalString.|
|segmentMeasurementOffset|float64|Specifies the time offset from the start of the segment for which the phase and amplitude, amplitude, or frequency error values are computed. This value is expressed in seconds. This attribute is valid only when you set the RFMXSPECAN_ATTR_PAVT_MEASUREMENT_INTERVAL_MODE attribute to RFMXSPECAN\_VAL\_PAVT\_MEASUREMENT\_INTERVAL\_MODE\_VARIABLE. |
|segmentMeasurementLength|float64|Specifies the duration within each segment over which the phase and amplitude, amplitude, or frequency error values are computed. This value is expressed in seconds. This attribute is valid when you set the RFMXSPECAN_ATTR_PAVT_MEASUREMENT_INTERVAL_MODE attribute to RFMXSPECAN\_VAL\_PAVT\_MEASUREMENT\_INTERVAL\_MODE\_VARIABLE. |
## **Return Value**

|Name|Type|Description|
| :- | :- | :- |
|status|int32|Returns the status code of this operation. The status code either indicates success or describes an error or warning condition. Examine the status code from each call to an RFmx function to determine if an error has occurred.<br><br>To obtain a text description of the status code and additional information about the error condition, call the RFmxSpecAn_GetError function.<br><br>The general meaning of the status code is as follows:|

|**Value**|**Meaning**|
| :-: | :-: |
|0|Success|
|Positive Values|Warnings|
|Negative Values|Errors|

| :- | :- | :- |

# PAVT Array Apis

# **RFmxSpecAn\_PAVTCfgSegmentTypeArray**
int32 \_\_stdcall RFmxSpecAn\_PAVTCfgSegmentTypeArray (niRFmxInstrHandle instrumentHandle, char selectorString[], int32 segmentType[], int32 numberOfElements);
## **Purpose**
Configures an array of segment types.
## **Parameters**

|*Input*|||
| :- | :- | :- |
|Name|Type|Description|
|instrumentHandle|niRFmxInstrHandle|Identifies the RFmx session. You can obtain this parameter from the RFmxSpecAn_Initialize function.|
|selectorString|char[]|Comprises the signal name. If you do not specify the signal name, the default signal instance is used.<br><br>Example:<br><br>""<br><br>"signal::sig1"<br><br>You can use the RFmxSpecAn_BuildSignalString.|
|segmentType|int32[]|Specifies the type of segment. |

|RFMXSPECAN\_VAL\_PAVT\_SEGMENT\_TYPE\_PHASE\_AND\_AMPLITUDE (0) |Phase and amplitude is measured in this segment.|
| :- | :- |
|RFMXSPECAN\_VAL\_PAVT\_SEGMENT\_TYPE\_AMPLITUDE (1) |Amplitude is measured in this segment.|
|RFMXSPECAN\_VAL\_PAVT\_SEGMENT\_TYPE\_FREQUENCY\_ERROR\_MEASUREMENT (2) |Frequency error is measured in this segment.|

| :- | :- | :- |
|numberOfElements|int32|Specifies the number of elements in each array.|
## **Return Value**

|Name|Type|Description|
| :- | :- | :- |
|status|int32|Returns the status code of this operation. The status code either indicates success or describes an error or warning condition. Examine the status code from each call to an RFmx function to determine if an error has occurred.<br><br>To obtain a text description of the status code and additional information about the error condition, call the RFmxSpecAn_GetError function.<br><br>The general meaning of the status code is as follows:|

|**Value**|**Meaning**|
| :-: | :-: |
|0|Success|
|Positive Values|Warnings|
|Negative Values|Errors|

| :- | :- | :- |

# **RFmxSpecAn\_PAVTCfgSegmentMeasurementIntervalArray**
int32 \_\_stdcall RFmxSpecAn\_PAVTCfgSegmentMeasurementIntervalArray (niRFmxInstrHandle instrumentHandle, char selectorString[], float64 segmentMeasurementOffset[], float64 segmentMeasurementLength[], int32 numberOfElements);
## **Purpose**
Configures an array of segment measurement offsets and lengths for the segments.
## **Parameters**

|*Input*|||
| :- | :- | :- |
|Name|Type|Description|
|instrumentHandle|niRFmxInstrHandle|Identifies the RFmx session. You can obtain this parameter from the RFmxSpecAn_Initialize function.|
|selectorString|char[]|Comprises the signal name. If you do not specify the signal name, the default signal instance is used.<br><br>Example:<br><br>""<br><br>"signal::sig1"<br><br>You can use the RFmxSpecAn_BuildSignalString.|
|segmentMeasurementOffset|float64[]|Specifies the time offset from the start of the segment for which the phase and amplitude, amplitude, or frequency error values are computed. This value is expressed in seconds. This attribute is valid only when you set the RFMXSPECAN_ATTR_PAVT_MEASUREMENT_INTERVAL_MODE attribute to RFMXSPECAN\_VAL\_PAVT\_MEASUREMENT\_INTERVAL\_MODE\_VARIABLE. |
|segmentMeasurementLength|float64[]|Specifies the duration within each segment over which the phase and amplitude, amplitude, or frequency error values are computed. This value is expressed in seconds. This attribute is valid when you set the RFMXSPECAN_ATTR_PAVT_MEASUREMENT_INTERVAL_MODE attribute to RFMXSPECAN\_VAL\_PAVT\_MEASUREMENT\_INTERVAL\_MODE\_VARIABLE. |
|numberOfElements|int32|Specifies the number of elements in each array.|
## **Return Value**

|Name|Type|Description|
| :- | :- | :- |
|status|int32|Returns the status code of this operation. The status code either indicates success or describes an error or warning condition. Examine the status code from each call to an RFmx function to determine if an error has occurred.<br><br>To obtain a text description of the status code and additional information about the error condition, call the RFmxSpecAn_GetError function.<br><br>The general meaning of the status code is as follows:|

|**Value**|**Meaning**|
| :-: | :-: |
|0|Success|
|Positive Values|Warnings|
|Negative Values|Errors|

| :- | :- | :- |


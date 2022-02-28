# Fetch Functions
  - [**ACP**](#acp-fetch)
    - [**RFmxSpecAn\_ACPFetchTotalCarrierPower**](#RFmxSpecAn_ACPFetchTotalCarrierPower)
    - [**RFmxSpecAn\_ACPFetchFrequencyResolution**](#RFmxSpecAn_ACPFetchFrequencyResolution)
    - [**RFmxSpecAn\_ACPFetchCarrierMeasurement**](#RFmxSpecAn_ACPFetchCarrierMeasurement)
    - [**RFmxSpecAn\_ACPFetchOffsetMeasurement**](#RFmxSpecAn_ACPFetchOffsetMeasurement)
    - [**RFmxSpecAn\_ACPFetchOffsetMeasurementArray**](#RFmxSpecAn_ACPFetchOffsetMeasurementArray)
    - [**RFmxSpecAn\_ACPFetchSpectrum**](#RFmxSpecAn_ACPFetchSpectrum)
    - [**RFmxSpecAn\_ACPFetchRelativePowersTrace**](#RFmxSpecAn_ACPFetchRelativePowersTrace)
    - [**RFmxSpecAn\_ACPFetchAbsolutePowersTrace**](#RFmxSpecAn_ACPFetchAbsolutePowersTrace)
  - [**CCDF**](#ccdf-fetch)
    - [**RFmxSpecAn\_CCDFFetchPower**](#RFmxSpecAn_CCDFFetchPower)
    - [**RFmxSpecAn\_CCDFFetchBasicPowerProbabilities**](#RFmxSpecAn_CCDFFetchBasicPowerProbabilities)
    - [**RFmxSpecAn\_CCDFFetchGaussianProbabilitiesTrace**](#RFmxSpecAn_CCDFFetchGaussianProbabilitiesTrace)
    - [**RFmxSpecAn\_CCDFFetchProbabilitiesTrace**](#RFmxSpecAn_CCDFFetchProbabilitiesTrace)
  - [**CHP**](#chp-fetch)
    - [**RFmxSpecAn\_CHPFetchSpectrum**](#RFmxSpecAn_CHPFetchSpectrum)
    - [**RFmxSpecAn\_CHPFetchCarrierMeasurement**](#RFmxSpecAn_CHPFetchCarrierMeasurement)
    - [**RFmxSpecAn\_CHPFetchTotalCarrierPower**](#RFmxSpecAn_CHPFetchTotalCarrierPower)
  - [**Fcnt**](#fcnt-fetch)
    - [**RFmxSpecAn\_FCntFetchMeasurement**](#RFmxSpecAn_FCntFetchMeasurement)
    - [**RFmxSpecAn\_FCntFetchFrequencyTrace**](#RFmxSpecAn_FCntFetchFrequencyTrace)
    - [**RFmxSpecAn\_FCntFetchPhaseTrace**](#RFmxSpecAn_FCntFetchPhaseTrace)
    - [**RFmxSpecAn\_FCntFetchPowerTrace**](#RFmxSpecAn_FCntFetchPowerTrace)
    - [**RFmxSpecAn\_FCntFetchAllanDeviation**](#RFmxSpecAn_FCntFetchAllanDeviation)
  - [**Harmonics**](#harmonics-fetch)
    - [**RFmxSpecAn\_HarmFetchTHD**](#RFmxSpecAn_HarmFetchTHD)
    - [**RFmxSpecAn\_HarmFetchHarmonicMeasurement**](#RFmxSpecAn_HarmFetchHarmonicMeasurement)
    - [**RFmxSpecAn\_HarmFetchHarmonicMeasurementArray**](#RFmxSpecAn_HarmFetchHarmonicMeasurementArray)
    - [**RFmxSpecAn\_HarmFetchHarmonicPowerTrace**](#RFmxSpecAn_HarmFetchHarmonicPowerTrace)
  - [**OBW**](#obw-fetch)
    - [**RFmxSpecAn\_OBWFetchMeasurement**](#RFmxSpecAn_OBWFetchMeasurement)
    - [**RFmxSpecAn\_OBWFetchSpectrumTrace**](#RFmxSpecAn_OBWFetchSpectrumTrace)
  - [**SEM**](#sem-fetch)
    - [**RFmxSpecAn\_SEMFetchTotalCarrierPower**](#RFmxSpecAn_SEMFetchTotalCarrierPower)
    - [**RFmxSpecAn\_SEMFetchCompositeMeasurementStatus**](#RFmxSpecAn_SEMFetchCompositeMeasurementStatus)
    - [**RFmxSpecAn\_SEMFetchFrequencyResolution**](#RFmxSpecAn_SEMFetchFrequencyResolution)
    - [**RFmxSpecAn\_SEMFetchCarrierMeasurement**](#RFmxSpecAn_SEMFetchCarrierMeasurement)
    - [**Lower Offset**](#sem-lower-offset)
      - [**RFmxSpecAn\_SEMFetchLowerOffsetPower**](#RFmxSpecAn_SEMFetchLowerOffsetPower)
      - [**RFmxSpecAn\_SEMFetchLowerOffsetMargin**](#RFmxSpecAn_SEMFetchLowerOffsetMargin)
      - [**RFmxSpecAn\_SEMFetchLowerOffsetPowerArray**](#RFmxSpecAn_SEMFetchLowerOffsetPowerArray)
      - [**RFmxSpecAn\_SEMFetchLowerOffsetMarginArray**](#RFmxSpecAn_SEMFetchLowerOffsetMarginArray)
    - [**Upper Offset**](#sem-upper-offset)
      - [**RFmxSpecAn\_SEMFetchUpperOffsetPower**](#RFmxSpecAn_SEMFetchUpperOffsetPower)
      - [**RFmxSpecAn\_SEMFetchUpperOffsetMargin**](#RFmxSpecAn_SEMFetchUpperOffsetMargin)
      - [**RFmxSpecAn\_SEMFetchUpperOffsetPowerArray**](#RFmxSpecAn_SEMFetchUpperOffsetPowerArray)
      - [**RFmxSpecAn\_SEMFetchUpperOffsetMarginArray**](#RFmxSpecAn_SEMFetchUpperOffsetMarginArray)
    - [**RFmxSpecAn\_SEMFetchSpectrum**](#RFmxSpecAn_SEMFetchSpectrum)
    - [**RFmxSpecAn\_SEMFetchRelativeMaskTrace**](#RFmxSpecAn_SEMFetchRelativeMaskTrace)
    - [**RFmxSpecAn\_SEMFetchAbsoluteMaskTrace**](#RFmxSpecAn_SEMFetchAbsoluteMaskTrace)
  - [**Spectrum**](#spectrum-fetch)
    - [**RFmxSpecAn\_SpectrumFetchMeasurement**](#RFmxSpecAn_SpectrumFetchMeasurement)
    - [**RFmxSpecAn\_SpectrumFetchSpectrum**](#RFmxSpecAn_SpectrumFetchSpectrum)
    - [**RFmxSpecAn\_SpectrumFetchPowerTrace**](#RFmxSpecAn_SpectrumFetchPowerTrace)
  - [**Spur**](#spur-fetch)
    - [**RFmxSpecAn\_SpurFetchSpurMeasurement**](#RFmxSpecAn_SpurFetchSpurMeasurement)
    - [**RFmxSpecAn\_SpurFetchMeasurementStatus**](#RFmxSpecAn_SpurFetchMeasurementStatus)
    - [**RFmxSpecAn\_SpurFetchRangeStatus**](#RFmxSpecAn_SpurFetchRangeStatus)
    - [**RFmxSpecAn\_SpurFetchRangeSpectrumTrace**](#RFmxSpecAn_SpurFetchRangeSpectrumTrace)
    - [**RFmxSpecAn\_SpurFetchRangeStatusArray**](#RFmxSpecAn_SpurFetchRangeStatusArray)
    - [**RFmxSpecAn\_SpurFetchRangeAbsoluteLimitTrace**](#RFmxSpecAn_SpurFetchRangeAbsoluteLimitTrace)
    - [**RFmxSpecAn\_SpurFetchSpurMeasurementArray**](#RFmxSpecAn_SpurFetchSpurMeasurementArray)
    - [**RFmxSpecAn\_SpurFetchAllSpurs**](#RFmxSpecAn_SpurFetchAllSpurs)
  - [**TXP**](#txp-fetch)
    - [**RFmxSpecAn\_TXPFetchMeasurement**](#RFmxSpecAn_TXPFetchMeasurement)
    - [**RFmxSpecAn\_TXPFetchPowerTrace**](#RFmxSpecAn_TXPFetchPowerTrace)
  - [**AMPM**](#ampm-fetch)
    - [**RFmxSpecAn\_AMPMFetchDUTCharacteristics**](#RFmxSpecAn_AMPMFetchDUTCharacteristics)
    - [**RFmxSpecAn\_AMPMFetchError**](#RFmxSpecAn_AMPMFetchError)
    - [**RFmxSpecAn\_AMPMFetchCurveFitCoefficients**](#RFmxSpecAn_AMPMFetchCurveFitCoefficients)
    - [**RFmxSpecAn\_AMPMFetchCurveFitResidual**](#RFmxSpecAn_AMPMFetchCurveFitResidual)
    - [**RFmxSpecAn\_AMPMFetchAMToAMTrace**](#RFmxSpecAn_AMPMFetchAMToAMTrace)
    - [**RFmxSpecAn\_AMPMFetchAMToPMTrace**](#RFmxSpecAn_AMPMFetchAMToPMTrace)
    - [**RFmxSpecAn\_AMPMFetchProcessedReferenceWaveform**](#RFmxSpecAn_AMPMFetchProcessedReferenceWaveform)
    - [**RFmxSpecAn\_AMPMFetchProcessedReferenceWaveformSplit**](#RFmxSpecAn_AMPMFetchProcessedReferenceWaveformSplit)
    - [**RFmxSpecAn\_AMPMFetchProcessedMeanAcquiredWaveform**](#RFmxSpecAn_AMPMFetchProcessedMeanAcquiredWaveform)
    - [**RFmxSpecAn\_AMPMFetchProcessedMeanAcquiredWaveformSplit**](#RFmxSpecAn_AMPMFetchProcessedMeanAcquiredWaveformSplit)
    - [**RFmxSpecAn\_AMPMFetchCompressionPoints**](#RFmxSpecAn_AMPMFetchCompressionPoints)
    - [**RFmxSpecAn\_AMPMFetchRelativePowerTrace**](#RFmxSpecAn_AMPMFetchRelativePowerTrace)
    - [**RFmxSpecAn\_AMPMFetchRelativePhaseTrace**](#RFmxSpecAn_AMPMFetchRelativePhaseTrace)
  - [**Dpd**](#dpd-fetch)
    - [**RFmxSpecAn\_DPDFetchAverageGain**](#RFmxSpecAn_DPDFetchAverageGain)
    - [**RFmxSpecAn\_DPDFetchNMSE**](#RFmxSpecAn_DPDFetchNMSE)
    - [**RFmxSpecAn\_DPDFetchLookupTable**](#RFmxSpecAn_DPDFetchLookupTable)
    - [**RFmxSpecAn\_DPDFetchLookupTableSplit**](#RFmxSpecAn_DPDFetchLookupTableSplit)
    - [**RFmxSpecAn\_DPDFetchDPDPolynomial**](#RFmxSpecAn_DPDFetchDPDPolynomial)
    - [**RFmxSpecAn\_DPDFetchDPDPolynomialSplit**](#RFmxSpecAn_DPDFetchDPDPolynomialSplit)
    - [**RFmxSpecAn\_DPDFetchProcessedReferenceWaveform**](#RFmxSpecAn_DPDFetchProcessedReferenceWaveform)
    - [**RFmxSpecAn\_DPDFetchProcessedReferenceWaveformSplit**](#RFmxSpecAn_DPDFetchProcessedReferenceWaveformSplit)
    - [**RFmxSpecAn\_DPDFetchProcessedMeanAcquiredWaveform**](#RFmxSpecAn_DPDFetchProcessedMeanAcquiredWaveform)
    - [**RFmxSpecAn\_DPDFetchProcessedMeanAcquiredWaveformSplit**](#RFmxSpecAn_DPDFetchProcessedMeanAcquiredWaveformSplit)
    - [**RFmxSpecAn\_DPDFetchApplyDPDPreCFRPAPR**](#RFmxSpecAn_DPDFetchApplyDPDPreCFRPAPR)
  - [**IQ**](#iq-fetch)
    - [**RFmxSpecAn\_IQGetRecordsDone**](#RFmxSpecAn_IQGetRecordsDone)
    - [**RFmxSpecAn\_IQFetchData**](#RFmxSpecAn_IQFetchData)
    - [**RFmxSpecAn\_IQFetchDataSplit**](#RFmxSpecAn_IQFetchDataSplit)
  - [**Apply Dpd**](#apply-dpd)
    - [**RFmxSpecAn\_DPDCfgApplyDPDConfigurationInput**](#RFmxSpecAn_DPDCfgApplyDPDConfigurationInput)
    - [**RFmxSpecAn\_DPDCfgApplyDPDLookupTableCorrectionType**](#RFmxSpecAn_DPDCfgApplyDPDLookupTableCorrectionType)
    - [**RFmxSpecAn\_DPDCfgApplyDPDMemoryModelCorrectionType**](#RFmxSpecAn_DPDCfgApplyDPDMemoryModelCorrectionType)
    - [**RFmxSpecAn\_DPDApplyDigitalPredistortion**](#RFmxSpecAn_DPDApplyDigitalPredistortion)
    - [**RFmxSpecAn\_DPDApplyDigitalPredistortionSplit**](#RFmxSpecAn_DPDApplyDigitalPredistortionSplit)
    - [**User Dpd**](#user-dpd)
      - [**RFmxSpecAn\_DPDCfgApplyDPDUserLookupTable**](#RFmxSpecAn_DPDCfgApplyDPDUserLookupTable)
      - [**RFmxSpecAn\_DPDCfgApplyDPDUserLookupTableSplit**](#RFmxSpecAn_DPDCfgApplyDPDUserLookupTableSplit)
      - [**RFmxSpecAn\_DPDCfgApplyDPDUserDPDPolynomial**](#RFmxSpecAn_DPDCfgApplyDPDUserDPDPolynomial)
      - [**RFmxSpecAn\_DPDCfgApplyDPDUserDPDPolynomialSplit**](#RFmxSpecAn_DPDCfgApplyDPDUserDPDPolynomialSplit)
  - [**IM**](#im-fetch)
    - [**RFmxSpecAn\_IMFetchIntermodMeasurementArray**](#RFmxSpecAn_IMFetchIntermodMeasurementArray)
    - [**RFmxSpecAn\_IMFetchSpectrum**](#RFmxSpecAn_IMFetchSpectrum)
    - [**RFmxSpecAn\_IMFetchInterceptPowerArray**](#RFmxSpecAn_IMFetchInterceptPowerArray)
    - [**RFmxSpecAn\_IMFetchFundamentalMeasurement**](#RFmxSpecAn_IMFetchFundamentalMeasurement)
    - [**RFmxSpecAn\_IMFetchIntermodMeasurement**](#RFmxSpecAn_IMFetchIntermodMeasurement)
    - [**RFmxSpecAn\_IMFetchInterceptPower**](#RFmxSpecAn_IMFetchInterceptPower)
  - [**NF**](#nf-fetch)
    - [**RFmxSpecAn\_NFFetchDUTNoiseFigureAndGain**](#RFmxSpecAn_NFFetchDUTNoiseFigureAndGain)
    - [**RFmxSpecAn\_NFFetchYFactors**](#RFmxSpecAn_NFFetchYFactors)
    - [**RFmxSpecAn\_NFFetchYFactorPowers**](#RFmxSpecAn_NFFetchYFactorPowers)
    - [**RFmxSpecAn\_NFFetchAnalyzerNoiseFigure**](#RFmxSpecAn_NFFetchAnalyzerNoiseFigure)
    - [**RFmxSpecAn\_NFFetchColdSourcePower**](#RFmxSpecAn_NFFetchColdSourcePower)
  - [**Phasenoise**](#phasenoise-fetch)
    - [**RFmxSpecAn\_PhaseNoiseFetchCarrierMeasurement**](#RFmxSpecAn_PhaseNoiseFetchCarrierMeasurement)
    - [**RFmxSpecAn\_PhaseNoiseFetchSpotNoise**](#RFmxSpecAn_PhaseNoiseFetchSpotNoise)
    - [**RFmxSpecAn\_PhaseNoiseFetchIntegratedNoise**](#RFmxSpecAn_PhaseNoiseFetchIntegratedNoise)
    - [**RFmxSpecAn\_PhaseNoiseFetchMeasuredLogPlotTrace**](#RFmxSpecAn_PhaseNoiseFetchMeasuredLogPlotTrace)
    - [**RFmxSpecAn\_PhaseNoiseFetchSmoothedLogPlotTrace**](#RFmxSpecAn_PhaseNoiseFetchSmoothedLogPlotTrace)
  - [**PAVT**](#pavt-fetch)
    - [**RFmxSpecAn\_PAVTFetchPhaseAndAmplitude**](#RFmxSpecAn_PAVTFetchPhaseAndAmplitude)
    - [**RFmxSpecAn\_PAVTFetchPhaseAndAmplitudeArray**](#RFmxSpecAn_PAVTFetchPhaseAndAmplitudeArray)
    - [**RFmxSpecAn\_PAVTFetchPhaseTrace**](#RFmxSpecAn_PAVTFetchPhaseTrace)
    - [**RFmxSpecAn\_PAVTFetchAmplitudeTrace**](#RFmxSpecAn_PAVTFetchAmplitudeTrace)
# ACP Fetch

# **RFmxSpecAn\_ACPFetchTotalCarrierPower**
int32 \_\_stdcall RFmxSpecAn\_ACPFetchTotalCarrierPower (niRFmxInstrHandle instrumentHandle, char selectorString[], float64 timeout, float64\* totalCarrierPower); 
## **Purpose**
Fetches the total integrated power of all the active carriers measured when you set the RFMXSPECAN_ATTR_ACP_POWER_UNITS) attribute to RFMXSPECAN\_VAL\_ACP\_POWER\_UNITS\_DBM. This function returns the power spectral density based on the power in all the active carriers measured when you set the RFMXSPECAN\_ATTR\_ACP\_POWER\_UNITS attribute to RFMXSPECAN\_VAL\_ACP\_POWER\_UNITS\_DBM\_PER\_HZ.
## **Parameters**

|*Input*|||
| :- | :- | :- |
|Name|Type|Description|
|instrumentHandle|niRFmxInstrHandle|Identifies the RFmx session. You can obtain this parameter from the RFmxSpecAn_Initialize) function.|
|selectorString|char[]|Comprises the signal name and result name. If you do not specify the signal name, the default signal instance is used. Example:<br><br>""<br><br>"signal::sig1"<br><br>"result::r1"<br><br>"signal::sig1/result::r1"<br><br>You can use the RFmxSpecAn_BuildSignalString) function to build the selector string).|
|timeout|float64|Specifies the timeout, in seconds, for fetching the specified measurement. Set this value to an appropriate time, longer than expected for fetching the measurement. A value of -1 specifies that the function waits until the measurement is complete.|
|*Output*|||
|Name|Type|Description|
|totalCarrierPower|float64\*|Returns the total integrated power of all the active carriers measured when you set the RFMXSPECAN_ATTR_ACP_POWER_UNITS) attribute to RFMXSPECAN\_VAL\_ACP\_POWER\_UNITS\_DBM. This parameter returns the power spectral density based on the power in all the active carriers measured when you set the RFMXSPECAN\_ATTR\_ACP\_POWER\_UNITS attribute to RFMXSPECAN\_VAL\_ACP\_POWER\_UNITS\_DBM\_PER\_HZ. |
## **Return Value**

|Name|Type|Description|
| :- | :- | :- |
|status|int32|Returns the status code of this operation. The status code either indicates success or describes an error or warning condition. Examine the status code from each call to an RFmx function to determine if an error has occurred.<br><br>To obtain a text description of the status code and additional information about the error condition, call the RFmxSpecAn_GetError) function.<br><br>The general meaning of the status code is as follows:|

|**Value**|**Meaning**|
| :-: | :-: |
|0|Success|
|Positive Values|Warnings|
|Negative Values|Errors|

||||
| :- | :- | :- |
||||

# **RFmxSpecAn\_ACPFetchFrequencyResolution**
int32 \_\_stdcall RFmxSpecAn\_ACPFetchFrequencyResolution (niRFmxInstrHandle instrumentHandle, char selectorString[], float64 timeout, float64\* frequencyResolution); 
## **Purpose**
Returns the frequency resolution, in Hz, of the spectrum acquired by the measurement.
## **Parameters**

|*Input*|||
| :- | :- | :- |
|Name|Type|Description|
|instrumentHandle|niRFmxInstrHandle|Identifies the RFmx session. You can obtain this parameter from the RFmxSpecAn_Initialize) function.|
|selectorString|char[]|Comprises the signal name and result name. If you do not specify the signal name, the default signal instance is used. Example:<br><br>""<br><br>"signal::sig1"<br><br>"result::r1"<br><br>"signal::sig1/result::r1"<br><br>You can use the RFmxSpecAn_BuildSignalString) function to build the selector string).|
|timeout|float64|Specifies the timeout, in seconds, for fetching the specified measurement. Set this value to an appropriate time, longer than expected for fetching the measurement. A value of -1 specifies that the function waits until the measurement is complete.|
|*Output*|||
|Name|Type|Description|
|frequencyResolution|float64\*|Returns the frequency bin spacing, in Hz, of the spectrum acquired by the measurement.|
## **Return Value**

|Name|Type|Description|
| :- | :- | :- |
|status|int32|Returns the status code of this operation. The status code either indicates success or describes an error or warning condition. Examine the status code from each call to an RFmx function to determine if an error has occurred.<br><br>To obtain a text description of the status code and additional information about the error condition, call the RFmxSpecAn_GetError) function.<br><br>The general meaning of the status code is as follows:|

|**Value**|**Meaning**|
| :-: | :-: |
|0|Success|
|Positive Values|Warnings|
|Negative Values|Errors|

||||
| :- | :- | :- |
||||

# **RFmxSpecAn\_ACPFetchCarrierMeasurement**
int32 \_\_stdcall RFmxSpecAn\_ACPFetchCarrierMeasurement (niRFmxInstrHandle instrumentHandle, char selectorString[], float64 timeout, float64\* absolutePower, float64\* totalRelativePower, float64\* carrierOffset, float64\* integrationBandwidth); 
## **Purpose**
Returns the measured carrier power.

Use "carrier<*n*>" as the selector string to read results from this function.
## **Parameters**

|*Input*|||
| :- | :- | :- |
|Name|Type|Description|
|instrumentHandle|niRFmxInstrHandle|Identifies the RFmx session. You can obtain this parameter from the RFmxSpecAn_Initialize) function.|
|selectorString|char[]|Comprises the signal name, result name, and carrier number. If you do not specify the signal name, the default signal instance is used. Example:<br><br>"carrier0"<br><br>"signal::sig1/carrier0"<br><br>"result::r1/carrier0"<br><br>"signal::sig1/result::r1/carrier0"<br><br>You can use the RFmxSpecAn_BuildCarrierString2) function to build the selector string).|
|timeout|float64|Specifies the timeout, in seconds, for fetching the specified measurement. Set this value to an appropriate time, longer than expected for fetching the measurement. A value of -1 specifies that the function waits until the measurement is complete.|
|*Output*|||
|Name|Type|Description|
|absolutePower|float64\*|Returns the measured carrier power. The carrier power is reported in dBm or dBm/Hz based on the value of the RFMXSPECAN_ATTR_ACP_POWER_UNITS) attribute.|
|totalRelativePower|float64\*|Returns the carrier power, in dB, measured relative to the total carrier power of all active carriers.|
|carrierOffset|float64\*|Returns the center frequency, in Hz, of the carrier relative to the RFMXSPECAN_ATTR_CENTER_FREQUENCY) attribute.|
|integrationBandwidth|float64\*|Returns the frequency range, in Hz, over which the measurement integrates the carrier power.|
## **Return Value**

|Name|Type|Description|
| :- | :- | :- |
|status|int32|Returns the status code of this operation. The status code either indicates success or describes an error or warning condition. Examine the status code from each call to an RFmx function to determine if an error has occurred.<br><br>To obtain a text description of the status code and additional information about the error condition, call the RFmxSpecAn_GetError) function.<br><br>The general meaning of the status code is as follows:|

|**Value**|**Meaning**|
| :-: | :-: |
|0|Success|
|Positive Values|Warnings|
|Negative Values|Errors|

||||
| :- | :- | :- |
||||

# **RFmxSpecAn\_ACPFetchOffsetMeasurement**
int32 \_\_stdcall RFmxSpecAn\_ACPFetchOffsetMeasurement (niRFmxInstrHandle instrumentHandle, char selectorString[], float64 timeout, float64\* lowerRelativePower, float64\* upperRelativePower, float64\* lowerAbsolutePower, float64\* upperAbsolutePower); 
## **Purpose**
Returns the absolute and relative powers measured in the offset channel. The relative powers are measured relative to the integrated power of the power reference carrier. The relative powers are not measured if you set the RFMXSPECAN_ATTR_ACP_CARRIER_MODE) attribute to RFMXSPECAN\_VAL\_ACP\_CARRIER\_MODE\_PASSIVE.

Use "offset<*n*>" as the selector string to read results from this function.
## **Parameters**

|*Input*|||
| :- | :- | :- |
|Name|Type|Description|
|instrumentHandle|niRFmxInstrHandle|Identifies the RFmx session. You can obtain this parameter from the RFmxSpecAn_Initialize) function.|
|selectorString|char[]|Comprises the signal name, result name, and offset number. If you do not specify the signal name, the default signal instance is used. Example:<br><br>"offset0"<br><br>"signal::sig1/offset0"<br><br>"result::r1/offset0"<br><br>"signal::sig1/result::r1/offset0"<br><br>You can use the RFmxSpecAn_BuildOffsetString2) function to build the selector string).|
|timeout|float64|Specifies the timeout, in seconds, for fetching the specified measurement. Set this value to an appropriate time, longer than expected for fetching the measurement. A value of -1 specifies that the function waits until the measurement is complete.|
|*Output*|||
|Name|Type|Description|
|lowerRelativePower|float64\*|Returns the lower offset channel power, in dB, measured relative to the integrated power of the RFMXSPECAN_ATTR_ACP_RESULTS_LOWER_OFFSET_POWER_REFERENCE_CARRIER) attribute.|
|upperRelativePower|float64\*|Returns the upper offset channel power, in dB, measured relative to the integrated power of the RFMXSPECAN_ATTR_ACP_RESULTS_UPPER_OFFSET_POWER_REFERENCE_CARRIER) attribute.|
|lowerAbsolutePower|float64\*|Returns the lower offset channel power.|
|upperAbsolutePower|float64\*|Returns the upper offset channel power.|
## **Return Value**

|Name|Type|Description|
| :- | :- | :- |
|status|int32|Returns the status code of this operation. The status code either indicates success or describes an error or warning condition. Examine the status code from each call to an RFmx function to determine if an error has occurred.<br><br>To obtain a text description of the status code and additional information about the error condition, call the RFmxSpecAn_GetError) function.<br><br>The general meaning of the status code is as follows:|

|**Value**|**Meaning**|
| :-: | :-: |
|0|Success|
|Positive Values|Warnings|
|Negative Values|Errors|

||||
| :- | :- | :- |
||||

# **RFmxSpecAn\_ACPFetchOffsetMeasurementArray**
int32 \_\_stdcall RFmxSpecAn\_ACPFetchOffsetMeasurementArray (niRFmxInstrHandle instrumentHandle, char selectorString[], float64 timeout, float64 lowerRelativePower[], float64 upperRelativePower[], float64 lowerAbsolutePower[], float64 upperAbsolutePower[], int32 arraySize, int32\* actualArraySize); 
## **Purpose**
Returns the absolute and relative powers measured in the offset channel. The relative powers are measured relative to the integrated power of the power reference carrier. The relative powers are not measured if you set the RFMXSPECAN_ATTR_ACP_CARRIER_MODE) attribute for the reference carrier to RFMXSPECAN\_VAL\_ACP\_CARRIER\_MODE\_PASSIVE.
## **Parameters**

|*Input*|||
| :- | :- | :- |
|Name|Type|Description|
|instrumentHandle|niRFmxInstrHandle|Identifies the RFmx session. You can obtain this parameter from the RFmxSpecAn_Initialize) function.|
|selectorString|char[]|Comprises the signal name and result name. If you do not specify the signal name, the default signal instance is used. Example:<br><br>""<br><br>"signal::sig1"<br><br>"result::r1"<br><br>"signal::sig1/result::r1"<br><br>You can use the RFmxSpecAn_BuildSignalString )function to build the selector string).|
|timeout|float64|Specifies the timeout, in seconds, for fetching the specified measurement. Set this value to an appropriate time, longer than expected for fetching the measurement. A value of -1 specifies that the function waits until the measurement is complete.|
|arraySize|int32|Specifies the size of the array. Set the **arraySize** parameter to 0 to get the size of all the arrays in the **actualArraySize** parameter.|
|*Output*|||
|Name|Type|Description|
|lowerRelativePower|float64[]|Returns the array of lower offset channel powers, in dB, measured relative to the integrated power of the RFMXSPECAN_ATTR_ACP_RESULTS_LOWER_OFFSET_POWER_REFERENCE_CARRIER) attribute. You can pass NULL for this parameter if you set the **arraySize** parameter to 0.|
|upperRelativePower|float64[]|Returns the array of upper offset channel powers, in dB, measured relative to the integrated power of the RFMXSPECAN_ATTR_ACP_RESULTS_UPPER_OFFSET_POWER_REFERENCE_CARRIER) attribute. You can pass NULL for this parameter if you set the **arraySize** parameter to 0.|
|lowerAbsolutePower|float64[]|Returns the array of lower offset channel powers. You can pass NULL for this parameter if you set the **arraySize** parameter to 0.|
|upperAbsolutePower|float64[]|Returns the array of upper offset channel powers. You can pass NULL for this parameter if you set the **arraySize** parameter to 0.|
|actualArraySize|int32\*|Returns the actual size of the array, if you pass NULL to all output array parameters, and set the **arraySize** parameter to 0.|
## **Return Value**

|Name|Type|Description|
| :- | :- | :- |
|status|int32|Returns the status code of this operation. The status code either indicates success or describes an error or warning condition. Examine the status code from each call to an RFmx function to determine if an error has occurred.<br><br>To obtain a text description of the status code and additional information about the error condition, call the RFmxSpecAn_GetError) function.<br><br>The general meaning of the status code is as follows:|

|**Value**|**Meaning**|
| :-: | :-: |
|0|Success|
|Positive Values|Warnings|
|Negative Values|Errors|

||||
| :- | :- | :- |
||||

# **RFmxSpecAn\_ACPFetchSpectrum**
int32 \_\_stdcall RFmxSpecAn\_ACPFetchSpectrum (niRFmxInstrHandle instrumentHandle, char selectorString[], float64 timeout, float64\* x0, float64\* dx, float32 spectrum[], int32 arraySize, int32\* actualArraySize); 
## **Purpose**
Fetches the spectrum used for adjacent channel power (ACP) measurement.
## **Parameters**

|*Input*|||
| :- | :- | :- |
|Name|Type|Description|
|instrumentHandle|niRFmxInstrHandle|Identifies the RFmx session. You can obtain this parameter from the RFmxSpecAn_Initialize) function.|
|selectorString|char[]|Comprises the signal name and result name. If you do not specify the signal name, the default signal instance is used. Example:<br><br>""<br><br>"signal::sig1"<br><br>"result::r1"<br><br>"signal::sig1/result::r1"<br><br>You can use the RFmxSpecAn_BuildSignalString )function to build the selector string).|
|timeout|float64|Specifies the timeout, in seconds, for fetching the specified measurement. Set this value to an appropriate time, longer than expected for fetching the measurement. A value of -1 specifies that the function waits until the measurement is complete.|
|arraySize|int32|Specifies the size of the **y** array. Set the **arraySize** parameter to 0 to get the size of the **y** array in the **actualArraySize** parameter. |
|*Output*|||
|Name|Type|Description|
|x0|float64\*|Returns the start frequency, in Hz.|
|dx|float64\*|Returns the frequency bin spacing, in Hz.|
|spectrum|float32[]|Returns the averaged power measured at each frequency bin. This value is expressed in dBm.|
|actualArraySize|int32\*|Returns the actual size of the array, if you pass NULL to all output array parameters, and set the **arraySize** parameter to 0.|
## **Return Value**

|Name|Type|Description|
| :- | :- | :- |
|status|int32|Returns the status code of this operation. The status code either indicates success or describes an error or warning condition. Examine the status code from each call to an RFmx function to determine if an error has occurred.<br><br>To obtain a text description of the status code and additional information about the error condition, call the RFmxSpecAn_GetError) function.<br><br>The general meaning of the status code is as follows:|

|**Value**|**Meaning**|
| :-: | :-: |
|0|Success|
|Positive Values|Warnings|
|Negative Values|Errors|

||||
| :- | :- | :- |
||||

# **RFmxSpecAn\_ACPFetchRelativePowersTrace**
int32 \_\_stdcall RFmxSpecAn\_ACPFetchRelativePowersTrace( niRFmxInstrHandle instrumentHandle, char selectorString[], float64 timeout, int32 traceIndex, float64\* x0, float64\* dx, float32 relativePowersTrace[], int32 arraySize, int32\* actualArraySize ); 
## **Purpose**
Fetches the relative powers trace for adjacent channel power (ACP) measurement.
## **Parameters**

|*Input*|||
| :- | :- | :- |
|Name|Type|Description|
|instrumentHandle|niRFmxInstrHandle|Identifies the RFmx session. You can obtain this parameter from the RFmxSpecAn_Initialize) function.|
|selectorString|char[]|Comprises the signal name and result name. If you do not specify the signal name, the default signal instance is used. Example:<br><br>""<br><br>"signal::sig1"<br><br>"result::r1"<br><br>"signal::sig1/result::r1"<br><br>You can use the RFmxSpecAn_BuildSignalString )function to build the selector string).|
|timeout|float64|Specifies the timeout, in seconds, for fetching the specified measurement. Set this value to an appropriate time, longer than expected for fetching the measurement. A value of -1 specifies that the function waits until the measurement is complete.|
|traceIndex|int32|Specifies the index of the trace to fetch. The **traceIndex** can range from 0 to (Number of carriers + 2\*Number of offsets). |
|arraySize|int32|Specifies the size of the **y** array. Set the **arraySize** parameter to 0 to get the size of the **y** array in the **actualArraySize** parameter. |
|*Output*|||
|Name|Type|Description|
|x0|float64\*|Returns the start frequency, in Hz.|
|dx|float64\*|Returns the frequency bin spacing, in Hz.|
|relativePowersTrace|float32[]|Returns the trace of relative powers measured relative to the power reference carrier in the channel specified by the **traceIndex** parameter. This value is expressed in dB.|
|actualArraySize|int32\*|Returns the actual size of the array, if you pass NULL to all output array parameters, and set the **arraySize** parameter to 0.|
## **Return Value**

|Name|Type|Description|
| :- | :- | :- |
|status|int32|Returns the status code of this operation. The status code either indicates success or describes an error or warning condition. Examine the status code from each call to an RFmx function to determine if an error has occurred.<br><br>To obtain a text description of the status code and additional information about the error condition, call the RFmxSpecAn_GetError) function.<br><br>The general meaning of the status code is as follows:|

|**Value**|**Meaning**|
| :-: | :-: |
|0|Success|
|Positive Values|Warnings|
|Negative Values|Errors|

||||
| :- | :- | :- |
||||

# **RFmxSpecAn\_ACPFetchAbsolutePowersTrace**
int32 \_\_stdcall RFmxSpecAn\_ACPFetchAbsolutePowersTrace( niRFmxInstrHandle instrumentHandle, char selectorString[], float64 timeout, int32 traceIndex, float64\* x0, float64\* dx, float32 absolutePowersTrace[], int32 arraySize, int32\* actualArraySize ); 
## **Purpose**
Fetches the absolute powers trace for the adjacent channel power (ACP) measurement.
## **Parameters**

|*Input*|||
| :- | :- | :- |
|Name|Type|Description|
|instrumentHandle|niRFmxInstrHandle|Identifies the RFmx session. You can obtain this parameter from the RFmxSpecAn_Initialize) function.|
|selectorString|char[]|Comprises the signal name and result name. If you do not specify the signal name, the default signal instance is used. Example:<br><br>""<br><br>"signal::sig1"<br><br>"result::r1"<br><br>"signal::sig1/result::r1"<br><br>You can use the RFmxSpecAn_BuildSignalString )function to build the selector string).|
|timeout|float64|Specifies the timeout, in seconds, for fetching the specified measurement. Set this value to an appropriate time, longer than expected for fetching the measurement. A value of -1 specifies that the function waits until the measurement is complete.|
|traceIndex|int32|Specifies the index of the trace to fetch. The **traceIndex** can range from 0 to (Number of carriers + 2\*Number of offsets).|
|arraySize|int32|Specifies the size of the **y** array. Set the **arraySize** parameter to 0 to get the size of the **y** array in the **actualArraySize** parameter. |
|*Output*|||
|Name|Type|Description|
|x0|float64\*|Returns the start frequency, in Hz.|
|dx|float64\*|Returns the frequency bin spacing, in Hz.|
|absolutePowersTrace|float32[]|Returns the trace of measured integrated power specified by the traceIndex parameter in dBm or power spectral density in dBm/Hz based on the power units that you specify in the RFMXSPECAN\_ATTR\_ACP\_POWER\_UNITS attribute. |
|actualArraySize|int32\*|Returns the actual size of the array, if you pass NULL to all output array parameters, and set the **arraySize** parameter to 0.|
## **Return Value**

|Name|Type|Description|
| :- | :- | :- |
|status|int32|Returns the status code of this operation. The status code either indicates success or describes an error or warning condition. Examine the status code from each call to an RFmx function to determine if an error has occurred.<br><br>To obtain a text description of the status code and additional information about the error condition, call the RFmxSpecAn_GetError) function.<br><br>The general meaning of the status code is as follows:|

|**Value**|**Meaning**|
| :-: | :-: |
|0|Success|
|Positive Values|Warnings|
|Negative Values|Errors|

||||
| :- | :- | :- |
||||

# CCDF Fetch

# **RFmxSpecAn\_CCDFFetchPower**
int32 \_\_stdcall RFmxSpecAn\_CCDFFetchPower (niRFmxInstrHandle instrumentHandle, char selectorString[], float64 timeout, float64\* meanPower, float64\* meanPowerPercentile, float64\* peakPower, int32\* measuredSamplesCount); 
## **Purpose**
Returns the mean power and peak power for the complementary cumulative distribution function (CCDF) measurement.
## **Parameters**

|*Input*|||
| :- | :- | :- |
|Name|Type|Description|
|instrumentHandle|niRFmxInstrHandle|Identifies the RFmx session. You can obtain this parameter from the RFmxSpecAn_Initialize) function.|
|selectorString|char[]|Comprises the signal name and result name. If you do not specify the signal name, the default signal instance is used. Example:<br><br>""<br><br>"signal::sig1"<br><br>"result::r1"<br><br>"signal::sig1/result::r1"<br><br>You can use the RFmxSpecAn_BuildSignalString )function to build the selector string).|
|timeout|float64|Specifies the timeout, in seconds, for fetching the specified measurement. Set this value to an appropriate time, longer than expected for fetching the measurement. A value of -1 specifies that the function waits until the measurement is complete.|
|*Output*|||
|Name|Type|Description|
|meanPower|float64\*|Returns the average power, in dBm, of all the samples. If you set the RFMXSPECAN_ATTR_CCDF_THRESHOLD_ENABLED) attribute to RFMXSPECAN\_VAL\_CCDF\_THRESHOLD\_ENABLED\_TRUE, samples above the threshold are measured.|
|meanPowerPercentile|float64\*|Returns the percentage of samples that have more power than the mean power.|
|peakPower|float64\*|Returns the peak power of the acquired signal, relative to the mean power.|
|measuredSamplesCount|int32\*|Returns the total number of samples measured.|
## **Return Value**

|Name|Type|Description|
| :- | :- | :- |
|status|int32|Returns the status code of this operation. The status code either indicates success or describes an error or warning condition. Examine the status code from each call to an RFmx function to determine if an error has occurred.<br><br>To obtain a text description of the status code and additional information about the error condition, call the RFmxSpecAn_GetError) function.<br><br>The general meaning of the status code is as follows:|

|**Value**|**Meaning**|
| :-: | :-: |
|0|Success|
|Positive Values|Warnings|
|Negative Values|Errors|

||||
| :- | :- | :- |
||||

# **RFmxSpecAn\_CCDFFetchBasicPowerProbabilities**
int32 \_\_stdcall RFmxSpecAn\_CCDFFetchBasicPowerProbabilities (niRFmxInstrHandle instrumentHandle, char selectorString[], float64 timeout, float64\* tenPercentPower, float64\* onePercentPower, float64\* oneTenthPercentPower, float64\* oneHundredthPercentPower, float64\* oneThousandthPercentPower, float64\* oneTenThousandthPercentPower); 
## **Purpose**
Returns complementary cumulative distribution function (CCDF) power probabilities.
## **Parameters**

|*Input*|||
| :- | :- | :- |
|Name|Type|Description|
|instrumentHandle|niRFmxInstrHandle|Identifies the RFmx session. You can obtain this parameter from the RFmxSpecAn_Initialize) function.|
|selectorString|char[]|Comprises the signal name and result name. If you do not specify the signal name, the default signal instance is used. Example:<br><br>""<br><br>"signal::sig1"<br><br>"result::r1"<br><br>"signal::sig1/result::r1"<br><br>You can use the RFmxSpecAn_BuildSignalString )function to build the selector string).|
|timeout|float64|Specifies the timeout, in seconds, for fetching the specified measurement. Set this value to an appropriate time, longer than expected for fetching the measurement. A value of -1 specifies that the function waits until the measurement is complete.|
|*Output*|||
|Name|Type|Description|
|tenPercentPower|float64\*|Returns the power, in dB, above the mean power, over which 10% of the total samples in the signal are present.|
|onePercentPower|float64\*|Returns the power, in dB, above the mean power, over which 1% of the total samples in the signal are present.|
|oneTenthPercentPower|float64\*|Returns the power, in dB, above the mean power, over which 0.1% of the total samples in the signal are present.|
|oneHundredthPercentPower|float64\*|Returns the power, in dB, above the mean power, over which 0.01% of the total samples in the signal are present.|
|oneThousandthPercentPower|float64\*|Returns the power, in dB, above the mean power, over which 0.001% of the total samples in the signal are present.|
|oneTenThousandthPercentPower|float64\*|Returns the power, in dB, above the mean power, over which 0.0001% of the total samples in the signal are present.|
## **Return Value**

|Name|Type|Description|
| :- | :- | :- |
|status|int32|Returns the status code of this operation. The status code either indicates success or describes an error or warning condition. Examine the status code from each call to an RFmx function to determine if an error has occurred.<br><br>To obtain a text description of the status code and additional information about the error condition, call the RFmxSpecAn_GetError) function.<br><br>The general meaning of the status code is as follows:|

|**Value**|**Meaning**|
| :-: | :-: |
|0|Success|
|Positive Values|Warnings|
|Negative Values|Errors|

||||
| :- | :- | :- |
||||

# **RFmxSpecAn\_CCDFFetchGaussianProbabilitiesTrace**
int32 \_\_stdcall RFmxSpecAn\_CCDFFetchGaussianProbabilitiesTrace (niRFmxInstrHandle instrumentHandle, char selectorString[], float64 timeout, float64\* x0, float64\* dx, float32 gaussianProbabilities[], int32 arraySize, int32\* actualArraySize); 
## **Purpose**
Fetches the Gaussian probabilities trace for the complementary cumulative distribution function (CCDF) measurement.
## **Parameters**

|*Input*|||
| :- | :- | :- |
|Name|Type|Description|
|instrumentHandle|niRFmxInstrHandle|Identifies the RFmx session. You can obtain this parameter from the RFmxSpecAn_Initialize) function.|
|selectorString|char[]|Comprises the signal name and result name. If you do not specify the signal name, the default signal instance is used. Example:<br><br>""<br><br>"signal::sig1"<br><br>"result::r1"<br><br>"signal::sig1/result::r1"<br><br>You can use the RFmxSpecAn_BuildSignalString )function to build the selector string).|
|timeout|float64|Specifies the timeout, in seconds, for fetching the specified measurement. Set this value to an appropriate time, longer than expected for fetching the measurement. A value of -1 specifies that the function waits until the measurement is complete.|
|arraySize|int32|Specifies the size of the **y** array. Set the **arraySize** parameter to 0 to get the size of the **y** array in the **actualArraySize** parameter. |
|*Output*|||
|Name|Type|Description|
|x0|float64\*|Represents the mean power.|
|dx|float64\*|Returns the bin size used by the CCDF measurement.|
|gaussianProbabilities|float32[]|Returns the Gaussian probabilities. Set the **arraySize** parameter to 0 to get the size of the **y** array. You can pass NULL for this parameter if you set the **arraySize** parameter to 0. If the **y** array is not large enough to hold all the samples, the function returns an error.|
|actualArraySize|int32\*|Returns the actual size of the array, if you pass NULL to all output array parameters, and set the **arraySize** parameter to 0.|
## **Return Value**

|Name|Type|Description|
| :- | :- | :- |
|status|int32|Returns the status code of this operation. The status code either indicates success or describes an error or warning condition. Examine the status code from each call to an RFmx function to determine if an error has occurred.<br><br>To obtain a text description of the status code and additional information about the error condition, call the RFmxSpecAn_GetError) function.<br><br>The general meaning of the status code is as follows:|

|**Value**|**Meaning**|
| :-: | :-: |
|0|Success|
|Positive Values|Warnings|
|Negative Values|Errors|

||||
| :- | :- | :- |
||||

# **RFmxSpecAn\_CCDFFetchProbabilitiesTrace**
int32 \_\_stdcall RFmxSpecAn\_CCDFFetchProbabilitiesTrace (niRFmxInstrHandle instrumentHandle, char selectorString[], float64 timeout, float64\* x0, float64\* dx, float32 probabilities[], int32 arraySize, int32\* actualArraySize); 
## **Purpose**
Returns the probabilities trace for the complementary cumulative distribution function (CCDF) measurement.
## **Parameters**

|*Input*|||
| :- | :- | :- |
|Name|Type|Description|
|instrumentHandle|niRFmxInstrHandle|Identifies the RFmx session. You can obtain this parameter from the RFmxSpecAn_Initialize) function.|
|selectorString|char[]|Comprises the signal name and result name. If you do not specify the signal name, the default signal instance is used. Example:<br><br>""<br><br>"signal::sig1"<br><br>"result::r1"<br><br>"signal::sig1/result::r1"<br><br>You can use the RFmxSpecAn_BuildSignalString )function to build the selector string).|
|timeout|float64|Specifies the timeout, in seconds, for fetching the specified measurement. Set this value to an appropriate time, longer than expected for fetching the measurement. A value of -1 specifies that the function waits until the measurement is complete.|
|arraySize|int32|Specifies the size of the **y** array. Set the **arraySize** parameter to 0 to get the size of the **y** array in the **actualArraySize** parameter. |
|*Output*|||
|Name|Type|Description|
|x0|float64\*|Returns the mean power.|
|dx|float64\*|Returns the bin size used by the CCDF measurement.|
|probabilities|float32[]|Returns the probability, as a percentage, indicating the occurrence of samples in the signal with power greater than the mean power by *x* dB. Set the **arraySize** parameter to 0 to get the size of the **y** array. You can pass NULL for this parameter if you set the **arraySize** parameter to 0. If the **y** array is not large enough to hold all the samples, the function returns an error.|
|actualArraySize|int32\*|Returns the actual size of the array, if you pass NULL to all output array parameters, and set the **arraySize** parameter to 0.|
## **Return Value**

|Name|Type|Description|
| :- | :- | :- |
|status|int32|Returns the status code of this operation. The status code either indicates success or describes an error or warning condition. Examine the status code from each call to an RFmx function to determine if an error has occurred.<br><br>To obtain a text description of the status code and additional information about the error condition, call the RFmxSpecAn_GetError) function.<br><br>The general meaning of the status code is as follows:|

|**Value**|**Meaning**|
| :-: | :-: |
|0|Success|
|Positive Values|Warnings|
|Negative Values|Errors|

||||
| :- | :- | :- |
||||

# CHP Fetch

# **RFmxSpecAn\_CHPFetchSpectrum**
int32 \_\_stdcall RFmxSpecAn\_CHPFetchSpectrum (niRFmxInstrHandle instrumentHandle, char selectorString[], float64 timeout, float64\* x0, float64\* dx, float32 spectrum[], int32 arraySize, int32\* actualArraySize); 
## **Purpose**
Fetches the spectrum used for channel power (CHP) measurement.
## **Parameters**

|*Input*|||
| :- | :- | :- |
|Name|Type|Description|
|instrumentHandle|niRFmxInstrHandle|Identifies the RFmx session. You can obtain this parameter from the RFmxSpecAn_Initialize) function.|
|selectorString|char[]|Comprises the signal name and result name. If you do not specify the signal name, the default signal instance is used. Example:<br><br>""<br><br>"signal::sig1"<br><br>"result::r1"<br><br>"signal::sig1/result::r1"<br><br>You can use the RFmxSpecAn_BuildSignalString )function to build the selector string).|
|timeout|float64|Specifies the timeout, in seconds, for fetching the specified measurement. Set this value to an appropriate time, longer than expected for fetching the measurement. A value of -1 specifies that the function waits until the measurement is complete.|
|arraySize|int32|Specifies the size of the **y** array. Set the **arraySize** parameter to 0 to get the size of the **y** array in the **actualArraySize** parameter. |
|*Output*|||
|Name|Type|Description|
|x0|float64\*|Returns the start frequency, in Hz.|
|dx|float64\*|Returns the frequency bin spacing, in Hz.|
|spectrum|float32[]|Returns the averaged power measured at each frequency bin. Set the **arraySize** parameter to 0 to get the size of the **y** array. You can pass NULL for this parameter if you set the **arraySize** parameter to 0. If the **y** array is not large enough to hold all the samples, the function returns an error. This value is expressed in dBm.|
|actualArraySize|int32\*|Returns the actual size of the array, if you pass NULL to all output array parameters, and set the **arraySize** parameter to 0.|
## **Return Value**

|Name|Type|Description|
| :- | :- | :- |
|status|int32|Returns the status code of this operation. The status code either indicates success or describes an error or warning condition. Examine the status code from each call to an RFmx function to determine if an error has occurred.<br><br>To obtain a text description of the status code and additional information about the error condition, call the RFmxSpecAn_GetError) function.<br><br>The general meaning of the status code is as follows:|

|**Value**|**Meaning**|
| :-: | :-: |
|0|Success|
|Positive Values|Warnings|
|Negative Values|Errors|

||||
| :- | :- | :- |
||||

# **RFmxSpecAn\_CHPFetchCarrierMeasurement**
int32 \_\_stdcall RFmxSpecAn\_CHPFetchCarrierMeasurement (niRFmxInstrHandle instrumentHandle, char selectorString[], float64 timeout, float64\* absolutePower, float64\* PSD, float64\* relativePower); 
## **Purpose**
Returns the averaged channel power measurements.

Use "carrier<*n*>" as the selector string to read results from this function.
## **Parameters**

|*Input*|||
| :- | :- | :- |
|Name|Type|Description|
|instrumentHandle|niRFmxInstrHandle|Identifies the RFmx session. You can obtain this parameter from the RFmxSpecAn_Initialize) function.|
|selectorString|char[]|Comprises the signal name, result name, and carrier number. If you do not specify the signal name, the default signal instance is used. If you do not specify the result name, the default result instance is used. Example:<br><br>"carrier0"<br><br>"signal::sig1/carrier0"<br><br>"result::r1/carrier0"<br><br>"signal::sig1/result::r1/carrier0"<br><br>You can use the RFmxSpecAn_BuildCarrierString2 )function to build the selector string).|
|timeout|float64|Specifies the timeout, in seconds, for fetching the specified measurement. Set this value to an appropriate time, longer than expected for fetching the measurement. A value of -1 specifies that the function waits until the measurement is complete.|
|*Output*|||
|Name|Type|Description|
|absolutePower|float64\*|Returns the absolute power, in dBm, measured in the specified integration bandwidth. |
|PSD|float64\*|Returns the power spectral density of the channel, in dBm/Hz.|
|relativePower|float64\*|Returns the carrier power, in dB, measured relative to the total carrier power.|
## **Return Value**

|Name|Type|Description|
| :- | :- | :- |
|status|int32|Returns the status code of this operation. The status code either indicates success or describes an error or warning condition. Examine the status code from each call to an RFmx function to determine if an error has occurred.<br><br>To obtain a text description of the status code and additional information about the error condition, call the RFmxSpecAn_GetError) function.<br><br>The general meaning of the status code is as follows:|

|**Value**|**Meaning**|
| :-: | :-: |
|0|Success|
|Positive Values|Warnings|
|Negative Values|Errors|

||||
| :- | :- | :- |
||||

# **RFmxSpecAn\_CHPFetchTotalCarrierPower**
int32 \_\_stdcall RFmxSpecAn\_CHPFetchTotalCarrierPower (niRFmxInstrHandle instrumentHandle, char selectorString[], float64 timeout, float64\* totalCarrierPower); 
## **Purpose**
Returns the total integrated carrier power. 
## **Parameters**

|*Input*|||
| :- | :- | :- |
|Name|Type|Description|
|instrumentHandle|niRFmxInstrHandle|Identifies the RFmx session. You can obtain this parameter from the RFmxSpecAn_Initialize) function.|
|selectorString|char[]|Comprises the signal name and result name. If you do not specify the signal name, the default signal instance is used. Example:<br><br>""<br><br>"signal::sig1"<br><br>"result::r1"<br><br>"signal::sig1/result::r1"<br><br>You can use the RFmxSpecAn_BuildSignalString )function to build the selector string).|
|timeout|float64|Specifies the timeout, in seconds, for fetching the specified measurement. Set this value to an appropriate time, longer than expected for fetching the measurement. A value of -1 specifies that the function waits until the measurement is complete.|
|*Output*|||
|Name|Type|Description|
|totalCarrierPower|float64|Returns the total integrated power of all carriers, in dBm. |
## **Return Value**

|Name|Type|Description|
| :- | :- | :- |
|status|int32|Returns the status code of this operation. The status code either indicates success or describes an error or warning condition. Examine the status code from each call to an RFmx function to determine if an error has occurred.<br><br>To obtain a text description of the status code and additional information about the error condition, call the RFmxSpecAn_GetError) function.<br><br>The general meaning of the status code is as follows:|

|**Value**|**Meaning**|
| :-: | :-: |
|0|Success|
|Positive Values|Warnings|
|Negative Values|Errors|

||||
| :- | :- | :- |
||||

# Fcnt Fetch

# **RFmxSpecAn\_FCntFetchMeasurement**
int32 \_\_stdcall RFmxSpecAn\_FCntFetchMeasurement (niRFmxInstrHandle instrumentHandle, char selectorString[], float64 timeout, float64\* averageRelativeFrequency, float64\* averageAbsoluteFrequency, float64\* meanPhase); 
## **Purpose**
Returns the frequency and phase measured using the frequency count (FCnt) measurement.
## **Parameters**

|*Input*|||
| :- | :- | :- |
|Name|Type|Description|
|instrumentHandle|niRFmxInstrHandle|Identifies the RFmx session. You can obtain this parameter from the RFmxSpecAn_Initialize) function.|
|selectorString|char[]|Comprises the signal name and result name. If you do not specify the signal name, the default signal instance is used. Example:<br><br>""<br><br>"signal::sig1"<br><br>"result::r1"<br><br>"signal::sig1/result::r1"<br><br>You can use the RFmxSpecAn_BuildSignalString )function to build the selector string).|
|timeout|float64|Specifies the timeout, in seconds, for fetching the specified measurement. Set this value to an appropriate time, longer than expected for fetching the measurement. A value of -1 specifies that the function waits until the measurement is complete.|
|*Output*|||
|Name|Type|Description|
|averageRelativeFrequency|float64\*|Returns the signal frequency relative to the RF center frequency. Only samples above the threshold are used when you set the RFMXSPECAN_ATTR_FCNT_THRESHOLD_ENABLED) attribute to RFMXSPECAN\_VAL\_FCNT\_THRESHOLD\_ENABLED\_TRUE. |
|averageAbsoluteFrequency|float64\*|Returns the RF signal frequency. Only samples above the threshold are used when you set the RFMXSPECAN\_ATTR\_FCNT\_THRESHOLD\_ENABLED attribute to RFMXSPECAN\_VAL\_FCNT\_THRESHOLD\_ENABLED\_TRUE.|
|meanPhase|float64\*|Returns the net phase of the vector sum of the I/Q samples used for frequency measurement.|
## **Return Value**

|Name|Type|Description|
| :- | :- | :- |
|status|int32|Returns the status code of this operation. The status code either indicates success or describes an error or warning condition. Examine the status code from each call to an RFmx function to determine if an error has occurred.<br><br>To obtain a text description of the status code and additional information about the error condition, call the RFmxSpecAn_GetError) function.<br><br>The general meaning of the status code is as follows:|

|**Value**|**Meaning**|
| :-: | :-: |
|0|Success|
|Positive Values|Warnings|
|Negative Values|Errors|

||||
| :- | :- | :- |
||||

# **RFmxSpecAn\_FCntFetchFrequencyTrace**
int32 \_\_stdcall RFmxSpecAn\_FCntFetchFrequencyTrace (niRFmxInstrHandle instrumentHandle, char selectorString[], float64 timeout, float64\* x0, float64\* dx, float32 frequencyTrace[], int32 arraySize, int32\* actualArraySize); 
## **Purpose**
Fetches the frequency trace for the frequency count (FCnt) measurement.
## **Parameters**

|*Input*|||
| :- | :- | :- |
|Name|Type|Description|
|instrumentHandle|niRFmxInstrHandle|Identifies the RFmx session. You can obtain this parameter from the RFmxSpecAn_Initialize) function.|
|selectorString|char[]|Comprises the signal name and result name. If you do not specify the signal name, the default signal instance is used. Example:<br><br>""<br><br>"signal::sig1"<br><br>"result::r1"<br><br>"signal::sig1/result::r1"<br><br>You can use the RFmxSpecAn_BuildSignalString )function to build the selector string).|
|timeout|float64|Specifies the timeout, in seconds, for fetching the specified measurement. Set this value to an appropriate time, longer than expected for fetching the measurement. A value of -1 specifies that the function waits until the measurement is complete.|
|arraySize|int32|Specifies the size of the **y** array. Set the **arraySize** parameter to 0 to get the size of the **y** array in the **actualArraySize** parameter. |
|*Output*|||
|Name|Type|Description|
|x0|float64\*|Returns the start time, in seconds.|
|dx|float64\*|Returns the sample duration, in seconds.|
|frequencyTrace|float32[]|Returns the frequency, in Hz, measured at each time instance. Set the **arraySize** parameter to 0 to get the size of the **y** array. You can pass NULL for this parameter if you set the **arraySize** parameter to 0. If the **y** array is not large enough to hold all the samples, the function returns an error. |
|actualArraySize|int32\*|Returns the actual size of the array, if you pass NULL to all output array parameters, and set the **arraySize** parameter to 0.|
## **Return Value**

|Name|Type|Description|
| :- | :- | :- |
|status|int32|Returns the status code of this operation. The status code either indicates success or describes an error or warning condition. Examine the status code from each call to an RFmx function to determine if an error has occurred.<br><br>To obtain a text description of the status code and additional information about the error condition, call the RFmxSpecAn_GetError) function.<br><br>The general meaning of the status code is as follows:|

|**Value**|**Meaning**|
| :-: | :-: |
|0|Success|
|Positive Values|Warnings|
|Negative Values|Errors|

||||
| :- | :- | :- |
||||

# **RFmxSpecAn\_FCntFetchPhaseTrace**
int32 \_\_stdcall RFmxSpecAn\_FCntFetchPhaseTrace (niRFmxInstrHandle instrumentHandle, char selectorString[], float64 timeout, float64\* x0, float64\* dx, float32 phaseTrace[], int32 arraySize, int32\* actualArraySize); 
## **Purpose**
Fetches the phase trace for the frequency count (FCnt) measurement.
## **Parameters**

|*Input*|||
| :- | :- | :- |
|Name|Type|Description|
|instrumentHandle|niRFmxInstrHandle|Identifies the RFmx session. You can obtain this parameter from the RFmxSpecAn_Initialize) function.|
|selectorString|char[]|Comprises the signal name and result name. If you do not specify the signal name, the default signal instance is used. Example:<br><br>""<br><br>"signal::sig1"<br><br>"result::r1"<br><br>"signal::sig1/result::r1"<br><br>You can use the RFmxSpecAn_BuildSignalString )function to build the selector string).|
|timeout|float64|Specifies the timeout, in seconds, for fetching the specified measurement. Set this value to an appropriate time, longer than expected for fetching the measurement. A value of -1 specifies that the function waits until the measurement is complete.|
|arraySize|int32|Specifies the size of the **y** array. Set the **arraySize** parameter to 0 to get the size of the **y** array in the **actualArraySize** parameter. |
|*Output*|||
|Name|Type|Description|
|x0|float64\*|Returns the start time, in seconds.|
|dx|float64\*|Returns the sample duration, in seconds.|
|phaseTrace|float32[]|Returns the averaged phase, in degrees, measured at each time instance. Set the **arraySize** parameter to 0 to get the size of the **y** array. You can pass NULL for this parameter if you set the **arraySize** parameter to 0. If the **y** array is not large enough to hold all the samples, the function returns an error.|
|actualArraySize|int32\*|Returns the actual size of the array, if you pass NULL to all output array parameters, and set the **arraySize** parameter to 0.|
## **Return Value**

|Name|Type|Description|
| :- | :- | :- |
|status|int32|Returns the status code of this operation. The status code either indicates success or describes an error or warning condition. Examine the status code from each call to an RFmx function to determine if an error has occurred.<br><br>To obtain a text description of the status code and additional information about the error condition, call the RFmxSpecAn_GetError) function.<br><br>The general meaning of the status code is as follows:|

|**Value**|**Meaning**|
| :-: | :-: |
|0|Success|
|Positive Values|Warnings|
|Negative Values|Errors|

||||
| :- | :- | :- |
||||

# **RFmxSpecAn\_FCntFetchPowerTrace**
int32 \_\_stdcall RFmxSpecAn\_FCntFetchPowerTrace (niRFmxInstrHandle instrumentHandle, char selectorString[], float64 timeout, float64\* x0, float64\* dx, float32 powerTrace[], int32 arraySize, int32\* actualArraySize); 
## **Purpose**
Fetches the power trace for the frequency count (FCnt) measurement.
## **Parameters**

|*Input*|||
| :- | :- | :- |
|Name|Type|Description|
|instrumentHandle|niRFmxInstrHandle|Identifies the RFmx session. You can obtain this parameter from the RFmxSpecAn_Initialize) function.|
|selectorString|char[]|Comprises the signal name and result name. If you do not specify the signal name, the default signal instance is used. Example:<br><br>""<br><br>"signal::sig1"<br><br>"result::r1"<br><br>"signal::sig1/result::r1"<br><br>You can use the RFmxSpecAn_BuildSignalString )function to build the selector string).|
|timeout|float64|Specifies the timeout, in seconds, for fetching the specified measurement. Set this value to an appropriate time, longer than expected for fetching the measurement. A value of -1 specifies that the function waits until the measurement is complete.|
|arraySize|int32|Specifies the size of the **y** array. Set the **arraySize** parameter to 0 to get the size of the **y** array in the **actualArraySize** parameter. |
|*Output*|||
|Name|Type|Description|
|x0|float64\*|Returns the start time, in seconds.|
|dx|float64\*|Returns the sample duration, in seconds.|
|powerTrace|float32[]|Returns the measured average power, in dBm, at each time instance. Set the **arraySize** parameter to 0 to get the size of the **y** array. You can pass NULL for this parameter if you set the **arraySize** parameter to 0. If the **y** array is not large enough to hold all the samples, the function returns an error.|
|actualArraySize|int32\*|Returns the actual size of the array, if you pass NULL to all output array parameters, and set the **arraySize** parameter to 0.|
## **Return Value**

|Name|Type|Description|
| :- | :- | :- |
|status|int32|Returns the status code of this operation. The status code either indicates success or describes an error or warning condition. Examine the status code from each call to an RFmx function to determine if an error has occurred.<br><br>To obtain a text description of the status code and additional information about the error condition, call the RFmxSpecAn_GetError) function.<br><br>The general meaning of the status code is as follows:|

|**Value**|**Meaning**|
| :-: | :-: |
|0|Success|
|Positive Values|Warnings|
|Negative Values|Errors|

||||
| :- | :- | :- |
||||

# **RFmxSpecAn\_FCntFetchAllanDeviation**
int32 \_\_stdcall RFmxSpecAn\_FCntFetchAllanDeviation (niRFmxInstrHandle instrumentHandle, char selectorString[], float64 timeout, float64\* allanDeviation);
## **Purpose**
Fetches the two-sample deviation of the measured frequency.
## **Parameters**

|*Input*|||
| :- | :- | :- |
|Name|Type|Description|
|instrumentHandle|niRFmxInstrHandle|Identifies the RFmx session. You can obtain this parameter from the RFmxSpecAn_Initialize) function.|
|selectorString|char[]|Comprises the signal name and result name. If you do not specify the signal name, the default signal instance is used. Example:<br><br>""<br><br>"signal::sig1"<br><br>"result::r1"<br><br>"signal::sig1/result::r1"<br><br>You can use the RFmxSpecAn_BuildSignalString )function to build the selector string).|
|timeout|float64|Specifies the timeout, in seconds, for fetching the specified measurement. Set this value to an appropriate time, longer than expected for fetching the measurement. A value of -1 specifies that the function waits until the measurement is complete.|
|*Output*|||
|Name|Type|Description|
|allanDeviation|float64\*|Returns the two-sample deviation of the measured frequency.|
## **Return Value**

|Name|Type|Description|
| :- | :- | :- |
|status|int32|Returns the status code of this operation. The status code either indicates success or describes an error or warning condition. Examine the status code from each call to an RFmx function to determine if an error has occurred.<br><br>To obtain a text description of the status code and additional information about the error condition, call the RFmxSpecAn_GetError) function.<br><br>The general meaning of the status code is as follows:|

|**Value**|**Meaning**|
| :-: | :-: |
|0|Success|
|Positive Values|Warnings|
|Negative Values|Errors|

||||
| :- | :- | :- |
||||

# Harmonics Fetch

# **RFmxSpecAn\_HarmFetchTHD**
int32 \_\_stdcall RFmxSpecAn\_HarmFetchTHD (niRFmxInstrHandle instrumentHandle, char selectorString[], float64 timeout, float64\* totalHarmonicDistortion, float64\* averageFundamentalPower, float64\* fundamentalFrequency); 
## **Purpose**
Returns the total harmonics distortion (THD), measured as a percentage of the power in the fundamental signal.
## **Parameters**

|*Input*|||
| :- | :- | :- |
|Name|Type|Description|
|instrumentHandle|niRFmxInstrHandle|Identifies the RFmx session. You can obtain this parameter from the RFmxSpecAn_Initialize) function.|
|selectorString|char[]|Comprises the signal name and result name. If you do not specify the signal name, the default signal instance is used. Example:<br><br>""<br><br>"signal::sig1"<br><br>"result::r1"<br><br>"signal::sig1/result::r1"<br><br>You can use the RFmxSpecAn_BuildSignalString )function to build the selector string).|
|timeout|float64|Specifies the timeout, in seconds, for fetching the specified measurement. Set this value to an appropriate time, longer than expected for fetching the measurement. A value of -1 specifies that the function waits until the measurement is complete.|
|*Output*|||
|Name|Type|Description|
|totalHarmonicDistortion|float64\*|Returns the THD, measured as a percentage of the power in the fundamental signal. THD calculation involves only the harmonics that are enabled.<br><br>THD (%) = SQRT (Total power of all enabled harmonics - Power in fundamental) \* 100 / Power in fundamental. |
|averageFundamentalPower|float64\*|Returns the average power, in dBm, measured at the fundamental frequency.|
|fundamentalFrequency|float64\*|Returns the frequency, in hertz (Hz), used as the fundamental frequency.|
## **Return Value**

|Name|Type|Description|
| :- | :- | :- |
|status|int32|Returns the status code of this operation. The status code either indicates success or describes an error or warning condition. Examine the status code from each call to an RFmx function to determine if an error has occurred.<br><br>To obtain a text description of the status code and additional information about the error condition, call the RFmxSpecAn_GetError) function.<br><br>The general meaning of the status code is as follows:|

|**Value**|**Meaning**|
| :-: | :-: |
|0|Success|
|Positive Values|Warnings|
|Negative Values|Errors|

||||
| :- | :- | :- |
||||

# **RFmxSpecAn\_HarmFetchHarmonicMeasurement**
int32 \_\_stdcall RFmxSpecAn\_HarmFetchHarmonicMeasurement (niRFmxInstrHandle instrumentHandle, char selectorString[], float64 timeout, float64\* averageRelativePower, float64\* averageAbsolutePower, float64\* RBW, float64\* frequency); 
## **Purpose**
Returns the power measured at the harmonic frequency.

Use "harmonic<*n*>" as the selector string to read results from this function.
## **Parameters**

|*Input*|||
| :- | :- | :- |
|Name|Type|Description|
|instrumentHandle|niRFmxInstrHandle|Identifies the RFmx session. You can obtain this parameter from the RFmxSpecAn_Initialize) function.|
|selectorString|char[]|Comprises the signal name, result name, and harmonic number. If you do not specify the signal name, the default signal instance is used. Example:<br><br>"harmonic0"<br><br>"signal::sig1/harmonic0"<br><br>"result::r1/harmonic0"<br><br>"signal::sig1/result::r1/harmonic0"<br><br>You can use the RFmxSpecAn_BuildHarmonicString2 )function to build the selector string).|
|timeout|float64|Specifies the timeout, in seconds, for fetching the specified measurement. Set this value to an appropriate time, longer than expected for fetching the measurement. A value of -1 specifies that the function waits until the measurement is complete.|
|*Output*|||
|Name|Type|Description|
|averageRelativePower|float64\*|Returns the average power, in dB, relative to the fundamental power measured at the harmonic.|
|averageAbsolutePower|float64\*|Returns the average absolute power, in dBm, measured at the harmonic.|
|RBW|float64\*|Returns the resolution bandwidth (RBW), in hertz (Hz), which is used by the harmonic measurement, for the harmonic.|
|frequency|float64\*|Returns the RF frequency, in Hz, of the harmonic.|
## **Return Value**

|Name|Type|Description|
| :- | :- | :- |
|status|int32|Returns the status code of this operation. The status code either indicates success or describes an error or warning condition. Examine the status code from each call to an RFmx function to determine if an error has occurred.<br><br>To obtain a text description of the status code and additional information about the error condition, call the RFmxSpecAn_GetError) function.<br><br>The general meaning of the status code is as follows:|

|**Value**|**Meaning**|
| :-: | :-: |
|0|Success|
|Positive Values|Warnings|
|Negative Values|Errors|

||||
| :- | :- | :- |
||||

# **RFmxSpecAn\_HarmFetchHarmonicMeasurementArray**
int32 \_\_stdcall RFmxSpecAn\_HarmFetchHarmonicMeasurementArray (niRFmxInstrHandle instrumentHandle, char selectorString[], float64 timeout, float64 averageRelativePower[], float64 averageAbsolutePower[], float64 RBW[], float64 frequency[], int32 arraySize, int32 \*actualArraySize); 
## **Purpose**
Returns the array of powers measured at the harmonic frequency.
## **Parameters**

|*Input*|||
| :- | :- | :- |
|Name|Type|Description|
|instrumentHandle|niRFmxInstrHandle|Identifies the RFmx session. You can obtain this parameter from the RFmxSpecAn_Initialize) function.|
|selectorString|char[]|Comprises the signal name and result name. If you do not specify the signal name, the default signal instance is used. Example:<br><br>""<br><br>"signal::sig1"<br><br>"result::r1"<br><br>"signal::sig1/result::r1"<br><br>You can use the RFmxSpecAn_BuildSignalString )function to build the selector string).|
|timeout|float64|Specifies the timeout, in seconds, for fetching the specified measurement. Set this value to an appropriate time, longer than expected for fetching the measurement. A value of -1 specifies that the function waits until the measurement is complete.|
|arraySize|int32|Specifies the size of the array. Set the **arraySize** parameter to 0 to get the size of all the arrays in the **actualArraySize** parameter.|
|*Output*|||
|Name|Type|Description|
|averageRelativePower|float64[]|Returns the array of average powers, in dB, relative to the fundamental power measured at each harmonic. You can pass NULL for this parameter if you set the **arraySize** parameter to 0.|
|averageAbsolutePower|float64[]|Returns the array of average absolute powers, in dBm, measured at each harmonic. You can pass NULL for this parameter if you set the **arraySize** parameter to 0.|
|RBW|float64[]|Returns the array of resolution bandwidths (RBW), in hertz (Hz), which is used by the harmonic measurement, for each harmonic. You can pass NULL for this parameter if you set the **arraySize** parameter to 0.|
|frequency|float64[]|Returns the array of frequencies, in Hz, of each harmonic. You can pass NULL for this parameter if you set the **arraySize** parameter to 0.|
|actualArraySize|int32\*|Returns the actual size of the array, if you pass NULL to all output array parameters, and set the **arraySize** parameter to 0.|
## **Return Value**

|Name|Type|Description|
| :- | :- | :- |
|status|int32|Returns the status code of this operation. The status code either indicates success or describes an error or warning condition. Examine the status code from each call to an RFmx function to determine if an error has occurred.<br><br>To obtain a text description of the status code and additional information about the error condition, call the RFmxSpecAn_GetError) function.<br><br>The general meaning of the status code is as follows:|

|**Value**|**Meaning**|
| :-: | :-: |
|0|Success|
|Positive Values|Warnings|
|Negative Values|Errors|

||||
| :- | :- | :- |
||||

# **RFmxSpecAn\_HarmFetchHarmonicPowerTrace**
int32 \_\_stdcall RFmxSpecAn\_HarmFetchHarmonicPowerTrace (niRFmxInstrHandle instrumentHandle, char selectorString[], float64 timeout, float64\* x0, float64\* dx, float32 y[], int32 arraySize, int32\* actualArraySize); 
## **Purpose**
Fetches the power trace for the harmonics measurement.

Use "harmonic<*n*>" as the selector string to read results from this function.
## **Parameters**

|*Input*|||
| :- | :- | :- |
|Name|Type|Description|
|instrumentHandle|niRFmxInstrHandle|Identifies the RFmx session. You can obtain this parameter from the RFmxSpecAn_Initialize) function.|
|selectorString|char[]|Comprises the signal name, result name, and harmonic number. If you do not specify the signal name, the default signal instance is used. Example:<br><br>"harmonic0"<br><br>"signal::sig1/harmonic0"<br><br>"result::r1/harmonic0"<br><br>"signal::sig1/result::r1/harmonic0"<br><br>You can use the RFmxSpecAn_BuildHarmonicString2 )function to build the selector string).|
|timeout|float64|Specifies the timeout, in seconds, for fetching the specified measurement. Set this value to an appropriate time, longer than expected for fetching the measurement. A value of -1 specifies that the function waits until the measurement is complete.|
|arraySize|int32|Specifies the size of the **y** array. Set the **arraySize** parameter to 0 to get the size of the **y** array in the **actualArraySize** parameter. |
|*Output*|||
|Name|Type|Description|
|x0|float64\*|Returns the start time, in seconds.|
|dx|float64\*|Returns the sample duration, in seconds.|
|power|float32[]|Returns the measured average power, in dBm, at each time instance. Set the **arraySize** parameter to 0 to get the size of the **y** array. You can pass NULL for this parameter if you set the **arraySize** parameter to 0. If the **y** array is not large enough to hold all the samples, the function returns an error. |
|actualArraySize|int32\*|Returns the actual size of the array, if you pass NULL to all output array parameters, and set the **arraySize** parameter to 0.|
## **Return Value**

|Name|Type|Description|
| :- | :- | :- |
|status|int32|Returns the status code of this operation. The status code either indicates success or describes an error or warning condition. Examine the status code from each call to an RFmx function to determine if an error has occurred.<br><br>To obtain a text description of the status code and additional information about the error condition, call the RFmxSpecAn_GetError) function.<br><br>The general meaning of the status code is as follows:|

|**Value**|**Meaning**|
| :-: | :-: |
|0|Success|
|Positive Values|Warnings|
|Negative Values|Errors|

||||
| :- | :- | :- |
||||

# OBW Fetch

# **RFmxSpecAn\_OBWFetchMeasurement**
int32 \_\_stdcall RFmxSpecAn\_OBWFetchMeasurement (niRFmxInstrHandle instrumentHandle, char selectorString[], float64 timeout, float64\* occupiedBandwidth, float64\* averagePower, float64\* frequencyResolution, float64\* startFrequency, float64\* stopFrequency); 
## **Purpose**
Returns the occupied bandwidth (OBW) measurement.
## **Parameters**

|*Input*|||
| :- | :- | :- |
|Name|Type|Description|
|instrumentHandle|niRFmxInstrHandle|Identifies the RFmx session. You can obtain this parameter from the RFmxSpecAn_Initialize) function.|
|selectorString|char[]|Comprises the signal name and result name. If you do not specify the signal name, the default signal instance is used. Example:<br><br>""<br><br>"signal::sig1"<br><br>"result::r1"<br><br>"signal::sig1/result::r1"<br><br>You can use the RFmxSpecAn_BuildSignalString )function to build the selector string).|
|timeout|float64|Specifies the timeout, in seconds, for fetching the specified measurement. Set this value to an appropriate time, longer than expected for fetching the measurement. A value of -1 specifies that the function waits until the measurement is complete.|
|*Output*|||
|Name|Type|Description|
|occupiedBandwidth|float64\*|Returns the occupied bandwidth, in hertz (Hz).|
|averagePower|float64\*|Returns the total integrated power of the averaged spectrum acquired by the OBW measurement when you set the RFMXSPECAN_ATTR_OBW_POWER_UNITS) attribute to RFMXSPECAN\_VAL\_OBW\_POWER\_UNITS\_DBM. This function returns the power spectral density when you set the RFMXSPECAN\_ATTR\_OBW\_POWER\_UNITS attribute to RFMXSPECAN\_VAL\_OBW\_POWER\_UNITS\_DBM\_PER\_HZ.|
|frequencyResolution|float64\*|Returns the frequency bin spacing, in hertz (Hz), of the spectrum acquired by the measurement.|
|startFrequency|float64\*|Returns the start frequency, in Hz, of the OBW. The OBW is calculated using the following formula: OBW = stop frequency - start frequency.|
|stopFrequency|float64\*|Returns the stop frequency, in Hz, of the OBW.|
## **Return Value**

|Name|Type|Description|
| :- | :- | :- |
|status|int32|Returns the status code of this operation. The status code either indicates success or describes an error or warning condition. Examine the status code from each call to an RFmx function to determine if an error has occurred.<br><br>To obtain a text description of the status code and additional information about the error condition, call the RFmxSpecAn_GetError) function.<br><br>The general meaning of the status code is as follows:|

|**Value**|**Meaning**|
| :-: | :-: |
|0|Success|
|Positive Values|Warnings|
|Negative Values|Errors|

||||
| :- | :- | :- |
||||

# **RFmxSpecAn\_OBWFetchSpectrumTrace**
int32 \_\_stdcall RFmxSpecAn\_OBWFetchSpectrumTrace (niRFmxInstrHandle instrumentHandle, char selectorString[], float64 timeout, float64\* x0, float64\* dx, float32 spectrum[], int32 arraySize, int32\* actualArraySize); 
## **Purpose**
Fetches the spectrum trace used for the OBW measurement.
## **Parameters**

|*Input*|||
| :- | :- | :- |
|Name|Type|Description|
|instrumentHandle|niRFmxInstrHandle|Identifies the RFmx session. You can obtain this parameter from the RFmxSpecAn_Initialize) function.|
|selectorString|char[]|Comprises the signal name and result name. If you do not specify the signal name, the default signal instance is used. Example:<br><br>""<br><br>"signal::sig1"<br><br>"result::r1"<br><br>"signal::sig1/result::r1"<br><br>You can use the RFmxSpecAn_BuildSignalString )function to build the selector string).|
|timeout|float64|Specifies the timeout, in seconds, for fetching the specified measurement. Set this value to an appropriate time, longer than expected for fetching the measurement. A value of -1 specifies that the function waits until the measurement is complete.|
|arraySize|int32|Specifies the size of the **y** array. Set the **arraySize** parameter to 0 to get the size of the **y** array in the **actualArraySize** parameter. |
|*Output*|||
|Name|Type|Description|
|x0|float64\*|Returns the start frequency, in Hz.|
|dx|float64\*|Returns the frequency bin spacing, in Hz.|
|spectrum|float32[]|Returns the averaged power measured at each frequency bin. Set the **arraySize** parameter to 0 to get the size of the **y** array. You can pass NULL for this parameter if you set the **arraySize** parameter to 0. If the **y** array is not large enough to hold all the samples, the function returns an error. This value is expressed in dBm.|
|actualArraySize|int32\*|Returns the actual size of the array, if you pass NULL to all output array parameters, and set the **arraySize** parameter to 0.|
## **Return Value**

|Name|Type|Description|
| :- | :- | :- |
|status|int32|Returns the status code of this operation. The status code either indicates success or describes an error or warning condition. Examine the status code from each call to an RFmx function to determine if an error has occurred.<br><br>To obtain a text description of the status code and additional information about the error condition, call the RFmxSpecAn_GetError) function.<br><br>The general meaning of the status code is as follows:|

|**Value**|**Meaning**|
| :-: | :-: |
|0|Success|
|Positive Values|Warnings|
|Negative Values|Errors|

||||
| :- | :- | :- |
||||

# SEM Fetch

# **RFmxSpecAn\_SEMFetchTotalCarrierPower**
int32 \_\_stdcall RFmxSpecAn\_SEMFetchTotalCarrierPower (niRFmxInstrHandle instrumentHandle, char selectorString[], float64 timeout, float64\* totalCarrierPower); 
## **Purpose**
Returns the total integrated power, in dBm, of all the enabled carriers measured when you set the RFMXSPECAN_ATTR_SEM_POWER_UNITS) attribute to RFMXSPECAN\_VAL\_SEM\_POWER\_UNITS\_DBM.
## **Parameters**

|*Input*|||
| :- | :- | :- |
|Name|Type|Description|
|instrumentHandle|niRFmxInstrHandle|Identifies the RFmx session. You can obtain this parameter from the RFmxSpecAn_Initialize) function.|
|selectorString|char[]|Comprises the signal name and result name. If you do not specify the signal name, the default signal instance is used. Example:<br><br>""<br><br>"signal::sig1"<br><br>"result::r1"<br><br>"signal::sig1/result::r1"<br><br>You can use the RFmxSpecAn_BuildSignalString )function to build the selector string).|
|timeout|float64|Specifies the timeout, in seconds, for fetching the specified measurement. Set this value to an appropriate time, longer than expected for fetching the measurement. A value of -1 specifies that the function waits until the measurement is complete.|
|*Output*|||
|Name|Type|Description|
|totalCarrierPower|float64\*|Returns the total integrated power, in dBm, of all the enabled carriers measured when you set the RFMXSPECAN\_ATTR\_SEM\_POWER\_UNITS attribute to RFMXSPECAN\_VAL\_SEM\_POWER\_UNITS\_DBM. Returns the power spectral density, in dBm/Hz, when you set the RFMXSPECAN\_ATTR\_SEM\_POWER\_UNITS attribute to RFMXSPECAN\_VAL\_SEM\_POWER\_UNITS\_DBM\_PER\_HZ. |
## **Return Value**

|Name|Type|Description|
| :- | :- | :- |
|status|int32|Returns the status code of this operation. The status code either indicates success or describes an error or warning condition. Examine the status code from each call to an RFmx function to determine if an error has occurred.<br><br>To obtain a text description of the status code and additional information about the error condition, call the RFmxSpecAn_GetError) function.<br><br>The general meaning of the status code is as follows:|

|**Value**|**Meaning**|
| :-: | :-: |
|0|Success|
|Positive Values|Warnings|
|Negative Values|Errors|

||||
| :- | :- | :- |
||||

# **RFmxSpecAn\_SEMFetchCompositeMeasurementStatus**
int32 \_\_stdcall RFmxSpecAn\_SEMFetchCompositeMeasurementStatus (niRFmxInstrHandle instrumentHandle, char selectorString[], float64 timeout, int32\* compositeMeasurementStatus); 
## **Purpose**
Indicates the overall SEM measurement status based on the measurement limits and the fail criteria that you set in the RFMXSPECAN_ATTR_SEM_OFFSET_LIMIT_FAIL_MASK) attribute for each offset segment.
## **Parameters**

|*Input*|||
| :- | :- | :- |
|Name|Type|Description|
|instrumentHandle|niRFmxInstrHandle|Identifies the RFmx session. You can obtain this parameter from the RFmxSpecAn_Initialize) function.|
|selectorString|char[]|Comprises the signal name and result name. If you do not specify the signal name, the default signal instance is used. Example:<br><br>""<br><br>"signal::sig1"<br><br>"result::r1"<br><br>"signal::sig1/result::r1"<br><br>You can use the RFmxSpecAn_BuildSignalString )function to build the selector string).|
|timeout|float64|Specifies the timeout, in seconds, for fetching the specified measurement. Set this value to an appropriate time, longer than expected for fetching the measurement. A value of -1 specifies that the function waits until the measurement is complete.|
|*Output*|||
|Name|Type|Description|
|compositeMeasurementStatus|int32\*|Indicates the overall measurement status based on the measurement limits and the fail criteria that you set in the RFMXSPECAN\_ATTR\_SEM\_OFFSET\_LIMIT\_FAIL\_MASK attribute for each offset segment. |

|RFMXSPECAN\_VAL\_SEM\_COMPOSITE\_MEASUREMENT\_STATUS\_FAIL (0)|Indicates that the measurement has failed. |
| :- | :- |
|RFMXSPECAN\_VAL\_SEM\_COMPOSITE\_MEASUREMENT\_STATUS\_PASS (1)|Indicates that the measurement has passed. |

||||
| :- | :- | :- |
## **Return Value**

|Name|Type|Description|
| :- | :- | :- |
|status|int32|Returns the status code of this operation. The status code either indicates success or describes an error or warning condition. Examine the status code from each call to an RFmx function to determine if an error has occurred.<br><br>To obtain a text description of the status code and additional information about the error condition, call the RFmxSpecAn_GetError) function.<br><br>The general meaning of the status code is as follows:|

|**Value**|**Meaning**|
| :-: | :-: |
|0|Success|
|Positive Values|Warnings|
|Negative Values|Errors|

||||
| :- | :- | :- |
||||

# **RFmxSpecAn\_SEMFetchFrequencyResolution**
int32 \_\_stdcall RFmxSpecAn\_SEMFetchFrequencyResolution (niRFmxInstrHandle instrumentHandle, char selectorString[], float64 timeout, float64\* frequencyResolution); 
## **Purpose**
Returns the frequency bin spacing, in hertz (Hz), of the spectrum acquired by the measurement.
## **Parameters**

|*Input*|||
| :- | :- | :- |
|Name|Type|Description|
|instrumentHandle|niRFmxInstrHandle|Identifies the RFmx session. You can obtain this parameter from the RFmxSpecAn_Initialize) function.|
|selectorString|char[]|Comprises the signal name and result name. If you do not specify the signal name, the default signal instance is used. Example:<br><br>""<br><br>"signal::sig1"<br><br>"result::r1"<br><br>"signal::sig1/result::r1"<br><br>You can use the RFmxSpecAn_BuildSignalString )function to build the selector string).|
|timeout|float64|Specifies the timeout, in seconds, for fetching the specified measurement. Set this value to an appropriate time, longer than expected for fetching the measurement. A value of -1 specifies that the function waits until the measurement is complete.|
|*Output*|||
|Name|Type|Description|
|frequencyResolution|float64\*|Returns the frequency bin spacing, in Hz, of the spectrum acquired by the measurement.|
## **Return Value**

|Name|Type|Description|
| :- | :- | :- |
|status|int32|Returns the status code of this operation. The status code either indicates success or describes an error or warning condition. Examine the status code from each call to an RFmx function to determine if an error has occurred.<br><br>To obtain a text description of the status code and additional information about the error condition, call the RFmxSpecAn_GetError) function.<br><br>The general meaning of the status code is as follows:|

|**Value**|**Meaning**|
| :-: | :-: |
|0|Success|
|Positive Values|Warnings|
|Negative Values|Errors|

||||
| :- | :- | :- |
||||

# **RFmxSpecAn\_SEMFetchCarrierMeasurement**
int32 \_\_stdcall RFmxSpecAn\_SEMFetchCarrierMeasurement (niRFmxInstrHandle instrumentHandle, char selectorString[], float64 timeout, float64\* absolutePower, float64\* peakAbsolutePower, float64\* peakFrequency, float64\* totalRelativePower); 
## **Purpose**
Returns the carrier power measurement.

Use "carrier<*n*>" as the selector string to read results from this function.
## **Parameters**

|*Input*|||
| :- | :- | :- |
|Name|Type|Description|
|instrumentHandle|niRFmxInstrHandle|Identifies the RFmx session. You can obtain this parameter from the RFmxSpecAn_Initialize) function.|
|selectorString|char[]|Comprises the signal name, result name, and carrier number. If you do not specify the signal name, the default signal instance is used. Example:<br><br>"carrier0"<br><br>"signal::sig1/carrier0"<br><br>"result::r1/carrier0"<br><br>"signal::sig1/result::r1/carrier0"<br><br>You can use the RFmxSpecAn_BuildCarrierString2 )function to build the selector string).|
|timeout|float64|Specifies the timeout, in seconds, for fetching the specified measurement. Set this value to an appropriate time, longer than expected for fetching the measurement. A value of -1 specifies that the function waits until the measurement is complete.|
|*Output*|||
|Name|Type|Description|
|absolutePower|float64\*|Returns the carrier power. The power is measured in dBm when you set the RFMXSPECAN_ATTR_SEM_POWER_UNITS) attribute to RFMXSPECAN\_VAL\_SEM\_POWER\_UNITS\_DBM, and in dBm/Hz when you set the RFMXSPECAN\_ATTR\_SEM\_POWER\_UNITS attribute to RFMXSPECAN\_VAL\_SEM\_POWER\_UNITS\_DBM\_PER\_HZ.|
|peakAbsolutePower|float64\*|Returns the peak power in the carrier channel. The power is measured in dBm when you set the RFMXSPECAN\_ATTR\_SEM\_POWER\_UNITS attribute to RFMXSPECAN\_VAL\_SEM\_POWER\_UNITS\_DBM, and in dBm/Hz when you set the RFMXSPECAN\_ATTR\_SEM\_POWER\_UNITS attribute to RFMXSPECAN\_VAL\_SEM\_POWER\_UNITS\_DBM\_PER\_HZ.|
|peakFrequency|float64\*|Returns the frequency, in hertz (Hz), at which the peak power occurs in the carrier channel.|
|totalRelativePower|float64\*|Returns the carrier power, in dB, relative to the total carrier power of all enabled carriers.|
## **Return Value**

|Name|Type|Description|
| :- | :- | :- |
|status|int32|Returns the status code of this operation. The status code either indicates success or describes an error or warning condition. Examine the status code from each call to an RFmx function to determine if an error has occurred.<br><br>To obtain a text description of the status code and additional information about the error condition, call the RFmxSpecAn_GetError) function.<br><br>The general meaning of the status code is as follows:|

|**Value**|**Meaning**|
| :-: | :-: |
|0|Success|
|Positive Values|Warnings|
|Negative Values|Errors|

||||
| :- | :- | :- |
||||

# SEM Lower Offset

# **RFmxSpecAn\_SEMFetchLowerOffsetPower**
int32 \_\_stdcall RFmxSpecAn\_SEMFetchLowerOffsetPower (niRFmxInstrHandle instrumentHandle, char selectorString[], float64 timeout, float64\* totalAbsolutePower, float64\* totalRelativePower, float64\* peakAbsolutePower, float64\* peakFrequency, float64\* peakRelativePower); 
## **Purpose**
Returns the lower offset segment power measurements.

Use "offset<*n*>" as the selector string to read parameters from this function.
## **Parameters**

|*Input*|||
| :- | :- | :- |
|Name|Type|Description|
|instrumentHandle|niRFmxInstrHandle|Identifies the RFmx session. You can obtain this parameter from the RFmxSpecAn_Initialize) function.|
|selectorString|char[]|Comprises the signal name, result name, and offset number. If you do not specify the signal name, the default signal instance is used. Example:<br><br>"offset0"<br><br>"signal::sig1/offset0"<br><br>"result::r1/offset0"<br><br>"signal::sig1/result::r1/offset0"<br><br>You can use the RFmxSpecAn_BuildOffsetString2 )function to build the selector string).|
|timeout|float64|Specifies the timeout, in seconds, for fetching the specified measurement. Set this value to an appropriate time, longer than expected for fetching the measurement. A value of -1 specifies that the function waits until the measurement is complete.|
|*Output*|||
|Name|Type|Description|
|totalAbsolutePower|float64\*|Returns the lower (negative) offset segment power measured. <br><br>The power is measured in dBm when you set the RFMXSPECAN_ATTR_SEM_POWER_UNITS) attribute to RFMXSPECAN\_VAL\_SEM\_POWER\_UNITS\_DBM, and in dBm/Hz when you set the RFMXSPECAN\_ATTR\_SEM\_POWER\_UNITS attribute to RFMXSPECAN\_VAL\_SEM\_POWER\_UNITS\_DBM\_PER\_HZ. |
|totalRelativePower|float64\*|Returns the power in the lower (negative) offset segment relative to the integrated or peak power of the reference carrier. <br><br>When you set the RFMXSPECAN_ATTR_SEM_REFERENCE_TYPE) attribute to RFMXSPECAN\_VAL\_SEM\_REFERENCE\_TYPE\_INTEGRATION, the reference carrier power is the total power in the reference carrier. When you set the RFMXSPECAN\_ATTR\_SEM\_REFERENCE\_TYPE attribute to RFMXSPECAN\_VAL\_SEM\_REFERENCE\_TYPE\_PEAK, the reference carrier power is the peak power in the reference carrier. |
|peakAbsolutePower|float64\*|Returns the peak power measured in the lower (negative) offset segment. The power is measured in dBm when you set the RFMXSPECAN\_ATTR\_SEM\_POWER\_UNITS attribute to RFMXSPECAN\_VAL\_SEM\_POWER\_UNITS\_DBM, and in dBm/Hz when you set the RFMXSPECAN\_ATTR\_SEM\_POWER\_UNITS attribute to RFMXSPECAN\_VAL\_SEM\_POWER\_UNITS\_DBM\_PER\_HZ.|
|peakFrequency|float64\*|Returns the frequency, in hertz (Hz), at which the peak power occurred in the offset segment.|
|peakRelativePower|float64\*|Returns the peak power in the lower (negative) offset segment relative to the integrated or peak power of the reference carrier.<br><br>When you set the RFMXSPECAN\_ATTR\_SEM\_REFERENCE\_TYPE attribute to RFMXSPECAN\_VAL\_SEM\_REFERENCE\_TYPE\_INTEGRATION, the reference carrier power is the total power in the reference carrier. When you set the RFMXSPECAN\_ATTR\_SEM\_REFERENCE\_TYPE attribute to RFMXSPECAN\_VAL\_SEM\_REFERENCE\_TYPE\_PEAK, the reference carrier power is the peak power in the reference carrier. |
## **Return Value**

|Name|Type|Description|
| :- | :- | :- |
|status|int32|Returns the status code of this operation. The status code either indicates success or describes an error or warning condition. Examine the status code from each call to an RFmx function to determine if an error has occurred.<br><br>To obtain a text description of the status code and additional information about the error condition, call the RFmxSpecAn_GetError) function.<br><br>The general meaning of the status code is as follows:|

|**Value**|**Meaning**|
| :-: | :-: |
|0|Success|
|Positive Values|Warnings|
|Negative Values|Errors|

||||
| :- | :- | :- |
||||

# **RFmxSpecAn\_SEMFetchLowerOffsetMargin**
int32 \_\_stdcall RFmxSpecAn\_SEMFetchLowerOffsetMargin (niRFmxInstrHandle instrumentHandle, char selectorString[], float64 timeout, int32\* measurementStatus, float64\* margin, float64\* marginFrequency, float64\* marginAbsolutePower, float64\* marginRelativePower); 
## **Purpose**
Returns the measurement status and margin from the limit line measured in the lower offset segment.

Use "offset<*n*>" as the selector string to read parameters from this function.
## **Parameters**

|*Input*|||
| :- | :- | :- |
|Name|Type|Description|
|instrumentHandle|niRFmxInstrHandle|Identifies the RFmx session. You can obtain this parameter from the RFmxSpecAn_Initialize) function.|
|selectorString|char[]|Comprises the signal name, result name, and offset number. If you do not specify the signal name, the default signal instance is used. Example:<br><br>"offset0"<br><br>"signal::sig1/offset0"<br><br>"result::r1/offset0"<br><br>"signal::sig1/result::r1/offset0"<br><br>You can use the RFmxSpecAn_BuildOffsetString2 )function to build the selector string).|
|timeout|float64|Specifies the timeout, in seconds, for fetching the specified measurement. Set this value to an appropriate time, longer than expected for fetching the measurement. A value of -1 specifies that the function waits until the measurement is complete.|
|*Output*|||
|Name|Type|Description|
|measurementStatus|int32\*|Indicates the lower offset measurement status based on measurement limits and the fail criteria that you specify in the RFMXSPECAN_ATTR_SEM_OFFSET_LIMIT_FAIL_MASK) attribute. |

|RFMXSPECAN\_VAL\_SEM\_MEASUREMENT\_STATUS\_FAIL (0)|Indicates that the measurement has failed. |
| :- | :- |
|RFMXSPECAN\_VAL\_SEM\_MEASUREMENT\_STATUS\_PASS (1)|Indicates that the measurement has passed. |

||||
| :- | :- | :- |
|margin|float64\*|Returns the margin, in dB, from the limit mask value that you set in the RFMXSPECAN\_ATTR\_SEM\_OFFSET\_LIMIT\_FAIL\_MASK attribute. Margin is defined as the maximum difference between the spectrum and the limit mask.<br><br>When you set the RFMXSPECAN\_ATTR\_SEM\_OFFSET\_LIMIT\_FAIL\_MASK attribute to RFMXSPECAN\_VAL\_SEM\_LIMIT\_FAIL\_MASK\_ABSOLUTE, the margin is with reference to the absolute limit mask.<br><br>When you set the RFMXSPECAN\_ATTR\_SEM\_OFFSET\_LIMIT\_FAIL\_MASK attribute to RFMXSPECAN\_VAL\_SEM\_LIMIT\_FAIL\_MASK\_RELATIVE, the margin is with reference to the relative limit mask.<br><br>When you set the RFMXSPECAN\_ATTR\_SEM\_OFFSET\_LIMIT\_FAIL\_MASK attribute to RFMXSPECAN\_VAL\_SEM\_LIMIT\_FAIL\_MASK\_ABSANDREL, the margin is the maximum of the margins referenced to the absolute and relative limit masks.<br><br>When you set the RFMXSPECAN\_ATTR\_SEM\_OFFSET\_LIMIT\_FAIL\_MASK attribute to RFMXSPECAN\_VAL\_SEM\_LIMIT\_FAIL\_MASK\_ABSORREL, the margin is the minimum of the margins referenced to the absolute and relative limit masks.|
|marginFrequency|float64\*|Returns the frequency, in hertz (Hz), at which the margin occurred in the lower (negative) offset.|
|marginAbsolutePower|float64\*|Returns the power, in dBm or dBm/Hz, at which the margin occurred in the lower (negative) offset segment. The power is measured in dBm when you set the RFMXSPECAN_ATTR_SEM_POWER_UNITS) attribute to RFMXSPECAN\_VAL\_SEM\_POWER\_UNITS\_DBM, and in dBm/Hz when you set the RFMXSPECAN\_ATTR\_SEM\_POWER\_UNITS attribute to RFMXSPECAN\_VAL\_SEM\_POWER\_UNITS\_DBM\_PER\_HZ.|
|marginRelativePower|float64\*|Returns the power, in dB, at which the margin occurred in the lower (negative) offset segment relative to the integrated or peak power of the reference carrier.|
## **Return Value**

|Name|Type|Description|
| :- | :- | :- |
|status|int32|Returns the status code of this operation. The status code either indicates success or describes an error or warning condition. Examine the status code from each call to an RFmx function to determine if an error has occurred.<br><br>To obtain a text description of the status code and additional information about the error condition, call the RFmxSpecAn_GetError) function.<br><br>The general meaning of the status code is as follows:|

|**Value**|**Meaning**|
| :-: | :-: |
|0|Success|
|Positive Values|Warnings|
|Negative Values|Errors|

||||
| :- | :- | :- |
||||

# **RFmxSpecAn\_SEMFetchLowerOffsetPowerArray**
int32 \_\_stdcall RFmxSpecAn\_SEMFetchLowerOffsetPowerArray (niRFmxInstrHandle instrumentHandle, char selectorString[], float64 timeout, float64 totalAbsolutePower[], float64 totalRelativePower[], float64 peakAbsolutePower[], float64 peakFrequency[], float64 peakRelativePower[], int32 arraySize, int32\* actualArraySize); 
## **Purpose**
Returns the arrays of lower offset segment power measurements.
## **Parameters**

|*Input*|||
| :- | :- | :- |
|Name|Type|Description|
|instrumentHandle|niRFmxInstrHandle|Identifies the RFmx session. You can obtain this parameter from the RFmxSpecAn_Initialize) function.|
|selectorString|char[]|Comprises the signal name and result name. If you do not specify the signal name, the default signal instance is used. Example:<br><br>""<br><br>"signal::sig1"<br><br>"result::r1"<br><br>"signal::sig1/result::r1"<br><br>You can use the RFmxSpecAn_BuildSignalString )function to build the selector string).|
|timeout|float64|Specifies the timeout, in seconds, for fetching the specified measurement. Set this value to an appropriate time, longer than expected for fetching the measurement. A value of -1 specifies that the function waits until the measurement is complete.|
|arraySize|int32|Specifies the size of the array. Set the **arraySize** parameter to 0 to get the size of all the arrays in the **actualArraySize** parameter.|
|*Output*|||
|Name|Type|Description|
|totalAbsolutePower|float64[]|Returns the array of lower (negative) offset segment powers measured. <br><br>The power is measured in dBm when you set the RFMXSPECAN_ATTR_SEM_POWER_UNITS) attribute to RFMXSPECAN\_VAL\_SEM\_POWER\_UNITS\_DBM, and in dBm/Hz when you set the RFMXSPECAN\_ATTR\_SEM\_POWER\_UNITS attribute to RFMXSPECAN\_VAL\_SEM\_POWER\_UNITS\_DBM\_PER\_HZ. You can pass NULL for this parameter if you set the **arraySize** parameter to 0. |
|totalRelativePower|float64[]|Returns the array of powers in each lower (negative) offset segment relative to the integrated or peak power of the reference carrier. <br><br>When you set the RFMXSPECAN_ATTR_SEM_REFERENCE_TYPE) attribute to RFMXSPECAN\_VAL\_SEM\_REFERENCE\_TYPE\_INTEGRATION, the reference carrier power is the total power in the reference carrier. When you set the RFMXSPECAN\_ATTR\_SEM\_REFERENCE\_TYPE attribute to RFMXSPECAN\_VAL\_SEM\_REFERENCE\_TYPE\_PEAK, the reference carrier power is the peak power in the reference carrier. You can pass NULL for this parameter if you set the **arraySize** parameter to 0. |
|peakAbsolutePower|float64[]|Returns the array of peak powers measured in each lower (negative) offset segment. The power is measured in dBm when you set the RFMXSPECAN\_ATTR\_SEM\_POWER\_UNITS attribute to RFMXSPECAN\_VAL\_SEM\_POWER\_UNITS\_DBM, and in dBm/Hz when you set the RFMXSPECAN\_ATTR\_SEM\_POWER\_UNITS attribute to RFMXSPECAN\_VAL\_SEM\_POWER\_UNITS\_DBM\_PER\_HZ. You can pass NULL for this parameter if you set the **arraySize** parameter to 0.|
|peakFrequency|float64[]|Returns the array of frequencies, in hertz (Hz), at which the peak power occurred in each offset segment. You can pass NULL for this parameter if you set the **arraySize** parameter to 0.|
|peakRelativePower|float64[]|Returns the array of peak powers in the lower (negative) offset segment relative to the integrated or peak power of the reference carrier. <br><br>When you set the RFMXSPECAN\_ATTR\_SEM\_REFERENCE\_TYPE attribute to RFMXSPECAN\_VAL\_SEM\_REFERENCE\_TYPE\_INTEGRATION, the reference carrier power is the total power in the reference carrier. When you set the RFMXSPECAN\_ATTR\_SEM\_REFERENCE\_TYPE attribute to RFMXSPECAN\_VAL\_SEM\_REFERENCE\_TYPE\_PEAK, the reference carrier power is the peak power in the reference carrier. You can pass NULL for this parameter if you set the **arraySize** parameter to 0. |
|actualArraySize|int32\*|Returns the actual size of the array, if you pass NULL to all output array parameters, and set the **arraySize** parameter to 0.|
## **Return Value**

|Name|Type|Description|
| :- | :- | :- |
|status|int32|Returns the status code of this operation. The status code either indicates success or describes an error or warning condition. Examine the status code from each call to an RFmx function to determine if an error has occurred.<br><br>To obtain a text description of the status code and additional information about the error condition, call the RFmxSpecAn_GetError) function.<br><br>The general meaning of the status code is as follows:|

|**Value**|**Meaning**|
| :-: | :-: |
|0|Success|
|Positive Values|Warnings|
|Negative Values|Errors|

||||
| :- | :- | :- |
||||

# **RFmxSpecAn\_SEMFetchLowerOffsetMarginArray**
int32 \_\_stdcall RFmxSpecAn\_SEMFetchLowerOffsetMarginArray (niRFmxInstrHandle instrumentHandle, char selectorString[], float64 timeout, int32 measurementStatus[], float64 margin[], float64 marginFrequency[], float64 marginAbsolutePower[], float64 marginRelativePower[], int32 arraySize, int32\* actualArraySize); 
## **Purpose**
Returns the array of measurement statuses and margins from the limit line measured in the lower offset segments.
## **Parameters**

|*Input*|||
| :- | :- | :- |
|Name|Type|Description|
|instrumentHandle|niRFmxInstrHandle|Identifies the RFmx session. You can obtain this parameter from the RFmxSpecAn_Initialize) function.|
|selectorString|char[]|Comprises the signal name and result name. If you do not specify the signal name, the default signal instance is used. Example:<br><br>""<br><br>"signal::sig1"<br><br>"result::r1"<br><br>"signal::sig1/result::r1"<br><br>You can use the RFmxSpecAn_BuildSignalString )function to build the selector string).|
|timeout|float64|Specifies the timeout, in seconds, for fetching the specified measurement. Set this value to an appropriate time, longer than expected for fetching the measurement. A value of -1 specifies that the function waits until the measurement is complete.|
|arraySize|int32|Specifies the size of the array. Set the **arraySize** parameter to 0 to get the size of all the arrays in the **actualArraySize** parameter.|
|*Output*|||
|Name|Type|Description|
|measurementStatus|int32[]|Returns the array of lower offset measurement statuses based on measurement limits and the fail criteria that you specify in the RFMXSPECAN_ATTR_SEM_OFFSET_LIMIT_FAIL_MASK) attribute. You can pass NULL for this parameter if you set the **arraySize** parameter to 0. |

|RFMXSPECAN\_VAL\_SEM\_MEASUREMENT\_STATUS\_FAIL (0)|Indicates that the measurement has failed. |
| :- | :- |
|RFMXSPECAN\_VAL\_SEM\_MEASUREMENT\_STATUS\_PASS (1)|Indicates that the measurement has passed. |

||||
| :- | :- | :- |
|margin|float64[]|Returns the margin, in dB, from the limit mask value that you set in the RFMXSPECAN\_ATTR\_SEM\_OFFSET\_LIMIT\_FAIL\_MASK attribute. Margin is defined as the maximum difference between the spectrum and the limit mask. You can pass NULL for this parameter if you set the **arraySize** parameter to 0.<br><br>When you set the RFMXSPECAN\_ATTR\_SEM\_OFFSET\_LIMIT\_FAIL\_MASK attribute to RFMXSPECAN\_VAL\_SEM\_LIMIT\_FAIL\_MASK\_ABSOLUTE, the margin is with reference to the absolute limit mask.<br><br>When you set the RFMXSPECAN\_ATTR\_SEM\_OFFSET\_LIMIT\_FAIL\_MASK attribute to RFMXSPECAN\_VAL\_SEM\_LIMIT\_FAIL\_MASK\_RELATIVE, the margin is with reference to the relative limit mask.<br><br>When you set the RFMXSPECAN\_ATTR\_SEM\_OFFSET\_LIMIT\_FAIL\_MASK attribute to RFMXSPECAN\_VAL\_SEM\_LIMIT\_FAIL\_MASK\_ABSANDREL, the margin is the maximum of the margins referenced to the absolute and relative limit masks.<br><br>When you set the RFMXSPECAN\_ATTR\_SEM\_OFFSET\_LIMIT\_FAIL\_MASK attribute to RFMXSPECAN\_VAL\_SEM\_LIMIT\_FAIL\_MASK\_ABSORREL, the margin is the minimum of the margins referenced to the absolute and relative limit masks.|
|marginFrequency|float64[]|Returns the array of frequencies, in hertz (Hz), at which the margin occurred in each lower (negative) offset segment. You can pass NULL for this parameter if you set the **arraySize** parameter to 0.|
|marginAbsolutePower|float64[]|Returns the array of powers, in dBm or dBm/Hz, at which the margin occurred in the lower (negative) offset segment. The power is measured in dBm when you set the RFMXSPECAN_ATTR_SEM_POWER_UNITS) attribute to RFMXSPECAN\_VAL\_SEM\_POWER\_UNITS\_DBM, and in dBm/Hz when you set the RFMXSPECAN\_ATTR\_SEM\_POWER\_UNITS attribute to RFMXSPECAN\_VAL\_SEM\_POWER\_UNITS\_DBM\_PER\_HZ. You can pass NULL for this parameter if you set the **arraySize** parameter to 0.|
|marginRelativePower|float64[]|Returns the array of powers, in dB, at which the margin occurred in each lower (negative) offset segment relative to the integrated or peak power of the reference carrier. You can pass NULL for this parameter if you set the **arraySize** parameter to 0.|
|actualArraySize|int32\*|Returns the actual size of the array, if you pass NULL to all output array parameters, and set the **arraySize** parameter to 0.|
## **Return Value**

|Name|Type|Description|
| :- | :- | :- |
|status|int32|Returns the status code of this operation. The status code either indicates success or describes an error or warning condition. Examine the status code from each call to an RFmx function to determine if an error has occurred.<br><br>To obtain a text description of the status code and additional information about the error condition, call the RFmxSpecAn_GetError) function.<br><br>The general meaning of the status code is as follows:|

|**Value**|**Meaning**|
| :-: | :-: |
|0|Success|
|Positive Values|Warnings|
|Negative Values|Errors|

||||
| :- | :- | :- |
||||

# SEM Upper Offset

# **RFmxSpecAn\_SEMFetchUpperOffsetPower**
int32 \_\_stdcall RFmxSpecAn\_SEMFetchUpperOffsetPower (niRFmxInstrHandle instrumentHandle, char selectorString[], float64 timeout, float64\* totalAbsolutePower, float64\* totalRelativePower, float64\* peakAbsolutePower, float64\* peakFrequency, float64\* peakRelativePower); 
## **Purpose**
Returns the upper offset segment power measurements.

Use "offset<*n*>" as the selector string to read parameters from this function.
## **Parameters**

|*Input*|||
| :- | :- | :- |
|Name|Type|Description|
|instrumentHandle|niRFmxInstrHandle|Identifies the RFmx session. You can obtain this parameter from the RFmxSpecAn_Initialize) function.|
|selectorString|char[]|Comprises the signal name, result name, and offset number. If you do not specify the signal name, the default signal instance is used. Example:<br><br>"offset0"<br><br>"signal::sig1/offset0"<br><br>"result::r1/offset0"<br><br>"signal::sig1/result::r1/offset0"<br><br>You can use the RFmxSpecAn_BuildOffsetString2 )function to build the selector string).|
|timeout|float64|Specifies the timeout, in seconds, for fetching the specified measurement. Set this value to an appropriate time, longer than expected for fetching the measurement. A value of -1 specifies that the function waits until the measurement is complete.|
|*Output*|||
|Name|Type|Description|
|totalAbsolutePower|float64\*|Returns the upper (positive) offset segment power measured. <br><br>The power is measured in dBm when you set the RFMXSPECAN_ATTR_SEM_POWER_UNITS) attribute to RFMXSPECAN\_VAL\_SEM\_POWER\_UNITS\_DBM, and in dBm/Hz when you set the RFMXSPECAN\_ATTR\_SEM\_POWER\_UNITS attribute to RFMXSPECAN\_VAL\_SEM\_POWER\_UNITS\_DBM\_PER\_HZ. |
|totalRelativePower|float64\*|Returns the power in the upper (positive) offset segment relative to the integrated or peak power of the reference carrier. <br><br>When you set the RFMXSPECAN_ATTR_SEM_REFERENCE_TYPE) attribute to RFMXSPECAN\_VAL\_SEM\_REFERENCE\_TYPE\_INTEGRATION, the reference carrier power is the total power in the reference carrier. When you set the RFMXSPECAN\_ATTR\_SEM\_REFERENCE\_TYPE attribute to RFMXSPECAN\_VAL\_SEM\_REFERENCE\_TYPE\_PEAK, the reference carrier power is the peak power in the reference carrier. |
|peakAbsolutePower|float64\*|Returns the peak power measured in the upper (positive) offset segment. The power is measured in dBm when you set the RFMXSPECAN\_ATTR\_SEM\_POWER\_UNITS attribute to RFMXSPECAN\_VAL\_SEM\_POWER\_UNITS\_DBM, and in dBm/Hz when you set the RFMXSPECAN\_ATTR\_SEM\_POWER\_UNITS attribute to RFMXSPECAN\_VAL\_SEM\_POWER\_UNITS\_DBM\_PER\_HZ.|
|peakFrequency|float64\*|Returns the frequency, in hertz (Hz), at which the peak power occurred in the offset segment.|
|peakRelativePower|float64\*|Returns the peak power in the upper (positive) offset segment relative to the integrated or peak power of the reference carrier. <br><br>When you set the RFMXSPECAN\_ATTR\_SEM\_REFERENCE\_TYPE attribute to RFMXSPECAN\_VAL\_SEM\_REFERENCE\_TYPE\_INTEGRATION, the reference carrier power is the total power in the reference carrier. When you set the RFMXSPECAN\_ATTR\_SEM\_REFERENCE\_TYPE attribute to RFMXSPECAN\_VAL\_SEM\_REFERENCE\_TYPE\_PEAK, the reference carrier power is the peak power in the reference carrier. |
## **Return Value**

|Name|Type|Description|
| :- | :- | :- |
|status|int32|Returns the status code of this operation. The status code either indicates success or describes an error or warning condition. Examine the status code from each call to an RFmx function to determine if an error has occurred.<br><br>To obtain a text description of the status code and additional information about the error condition, call the RFmxSpecAn_GetError) function.<br><br>The general meaning of the status code is as follows:|

|**Value**|**Meaning**|
| :-: | :-: |
|0|Success|
|Positive Values|Warnings|
|Negative Values|Errors|

||||
| :- | :- | :- |
||||

# **RFmxSpecAn\_SEMFetchUpperOffsetMargin**
int32 \_\_stdcall RFmxSpecAn\_SEMFetchUpperOffsetMargin (niRFmxInstrHandle instrumentHandle, char selectorString[], float64 timeout, int32\* measurementStatus, float64\* margin, float64\* marginFrequency, float64\* marginAbsolutePower, float64\* marginRelativePower); 
## **Purpose**
Returns the measurement status and margin from the limit line measured in the upper offset segment.

Use "offset<*n*>" as the selector string to read parameters from this function.
## **Parameters**

|*Input*|||
| :- | :- | :- |
|Name|Type|Description|
|instrumentHandle|niRFmxInstrHandle|Identifies the RFmx session. You can obtain this parameter from the RFmxSpecAn_Initialize) function.|
|selectorString|char[]|Comprises the signal name, result name, and offset number. If you do not specify the signal name, the default signal instance is used. Example:<br><br>"offset0"<br><br>"signal::sig1/offset0"<br><br>"result::r1/offset0"<br><br>"signal::sig1/result::r1/offset0"<br><br>You can use the RFmxSpecAn_BuildOffsetString2 )function to build the selector string).|
|timeout|float64|Specifies the timeout, in seconds, for fetching the specified measurement. Set this value to an appropriate time, longer than expected for fetching the measurement. A value of -1 specifies that the function waits until the measurement is complete.|
|*Output*|||
|Name|Type|Description|
|measurementStatus|int32\*|Indicates the upper offset measurement status based on measurement limits and the fail criteria that you specify in the RFMXSPECAN_ATTR_SEM_OFFSET_LIMIT_FAIL_MASK) attribute. |

|RFMXSPECAN\_VAL\_SEM\_MEASUREMENT\_STATUS\_FAIL (0)|Indicates that the measurement has failed. |
| :- | :- |
|RFMXSPECAN\_VAL\_SEM\_MEASUREMENT\_STATUS\_PASS (1)|Indicates that the measurement has passed. |

||||
| :- | :- | :- |
|margin|float64\*|Returns the margin, in dB, from the limit mask value that you set in the RFMXSPECAN_ATTR_SEM_OFFSET_LIMIT_FAIL_MASK) attribute. Margin is defined as the maximum difference between the spectrum and the limit mask.<br><br>When you set the RFMXSPECAN\_ATTR\_SEM\_OFFSET\_LIMIT\_FAIL\_MASK attribute to RFMXSPECAN\_VAL\_SEM\_LIMIT\_FAIL\_MASK\_ABSOLUTE, the margin is with reference to the absolute limit mask.<br><br>When you set the RFMXSPECAN\_ATTR\_SEM\_OFFSET\_LIMIT\_FAIL\_MASK attribute to RFMXSPECAN\_VAL\_SEM\_LIMIT\_FAIL\_MASK\_RELATIVE, the margin is with reference to the relative limit mask.<br><br>When you set the RFMXSPECAN\_ATTR\_SEM\_OFFSET\_LIMIT\_FAIL\_MASK attribute to RFMXSPECAN\_VAL\_SEM\_LIMIT\_FAIL\_MASK\_ABSANDREL, the margin is the maximum of the margins referenced to the absolute and relative limit masks.<br><br>When you set the RFMXSPECAN\_ATTR\_SEM\_OFFSET\_LIMIT\_FAIL\_MASK attribute to RFMXSPECAN\_VAL\_SEM\_LIMIT\_FAIL\_MASK\_ABSORREL, the margin is the minimum of the margins referenced to the absolute and relative limit masks.|
|marginFrequency|float64\*|Returns the frequency, in hertz (Hz), at which the margin occurred in the upper (positive) offset.|
|marginAbsolutePower|float64\*|Returns the power, in dBm or dBm/Hz, at which the margin occurred in the upper (positive) offset segment. The power is measured in dBm when you set the RFMXSPECAN_ATTR_SEM_POWER_UNITS) attribute to RFMXSPECAN\_VAL\_SEM\_POWER\_UNITS\_DBM, and in dBm/Hz when you set the RFMXSPECAN\_ATTR\_SEM\_POWER\_UNITS attribute to RFMXSPECAN\_VAL\_SEM\_POWER\_UNITS\_DBM\_PER\_HZ.|
|marginRelativePower|float64\*|Returns the power, in dB, at which the margin occurred in the upper (positive) offset segment relative to the integrated or peak power of the reference carrier.|
## **Return Value**

|Name|Type|Description|
| :- | :- | :- |
|status|int32|Returns the status code of this operation. The status code either indicates success or describes an error or warning condition. Examine the status code from each call to an RFmx function to determine if an error has occurred.<br><br>To obtain a text description of the status code and additional information about the error condition, call the RFmxSpecAn_GetError) function.<br><br>The general meaning of the status code is as follows:|

|**Value**|**Meaning**|
| :-: | :-: |
|0|Success|
|Positive Values|Warnings|
|Negative Values|Errors|

||||
| :- | :- | :- |
||||

# **RFmxSpecAn\_SEMFetchUpperOffsetPowerArray**
int32 \_\_stdcall RFmxSpecAn\_SEMFetchUpperOffsetPowerArray (niRFmxInstrHandle instrumentHandle, char selectorString[], float64 timeout, float64 totalAbsolutePower[], float64 totalRelativePower[], float64 peakAbsolutePower[], float64 peakFrequency[], float64 peakRelativePower[], int32 arraySize, int32\* actualArraySize); 
## **Purpose**
Returns the arrays of upper offset segment power measurements.
## **Parameters**

|*Input*|||
| :- | :- | :- |
|Name|Type|Description|
|instrumentHandle|niRFmxInstrHandle|Identifies the RFmx session. You can obtain this parameter from the RFmxSpecAn_Initialize) function.|
|selectorString|char[]|Comprises the signal name and result name. If you do not specify the signal name, the default signal instance is used. Example:<br><br>""<br><br>"signal::sig1"<br><br>"result::r1"<br><br>"signal::sig1/result::r1"<br><br>You can use the RFmxSpecAn_BuildSignalString )function to build the selector string).|
|timeout|float64|Specifies the timeout, in seconds, for fetching the specified measurement. Set this value to an appropriate time, longer than expected for fetching the measurement. A value of -1 specifies that the function waits until the measurement is complete.|
|arraySize|int32|Specifies the size of the array. Set the **arraySize** parameter to 0 to get the size of all the arrays in the **actualArraySize** parameter.|
|*Output*|||
|Name|Type|Description|
|totalAbsolutePower|float64[]|Returns the array of upper (positive) offset segment powers measured. <br><br>The power is measured in dBm when you set the RFMXSPECAN_ATTR_SEM_POWER_UNITS) attribute to RFMXSPECAN\_VAL\_SEM\_POWER\_UNITS\_DBM, and in dBm/Hz when you set the RFMXSPECAN\_ATTR\_SEM\_POWER\_UNITS attribute to RFMXSPECAN\_VAL\_SEM\_POWER\_UNITS\_DBM\_PER\_HZ. You can pass NULL for this parameter if you set the **arraySize** parameter to 0. |
|totalRelativePower|float64[]|Returns the array of powers measured in each upper (positive) offset segment relative to the integrated or peak power of the reference carrier. <br><br>When you set the RFMXSPECAN_ATTR_SEM_REFERENCE_TYPE) attribute to RFMXSPECAN\_VAL\_SEM\_REFERENCE\_TYPE\_INTEGRATION, the reference carrier power is the total power in the reference carrier. When you set the RFMXSPECAN\_ATTR\_SEM\_REFERENCE\_TYPE attribute to RFMXSPECAN\_VAL\_SEM\_REFERENCE\_TYPE\_PEAK, the reference carrier power is the peak power in the reference carrier. You can pass NULL for this parameter if you set the **arraySize** parameter to 0. |
|peakAbsolutePower|float64[]|Returns the array of peak powers measured in each upper (positive) offset segment. The power is measured in dBm when you set the RFMXSPECAN\_ATTR\_SEM\_POWER\_UNITS attribute to RFMXSPECAN\_VAL\_SEM\_POWER\_UNITS\_DBM, and in dBm/Hz when you set the RFMXSPECAN\_ATTR\_SEM\_POWER\_UNITS attribute to RFMXSPECAN\_VAL\_SEM\_POWER\_UNITS\_DBM\_PER\_HZ. You can pass NULL for this parameter if you set the **arraySize** parameter to 0.|
|peakFrequency|float64[]|Returns the array of frequencies, in hertz (Hz), at which the peak power occurred in each offset segment. You can pass NULL for this parameter if you set the **arraySize** parameter to 0.|
|peakRelativePower|float64[]|Returns the array of peak powers measured in each upper (positive) offset segment relative to the integrated or peak power of the reference carrier. <br><br>When you set the RFMXSPECAN\_ATTR\_SEM\_REFERENCE\_TYPE attribute to RFMXSPECAN\_VAL\_SEM\_REFERENCE\_TYPE\_INTEGRATION, the reference carrier power is the total power in the reference carrier. When you set the RFMXSPECAN\_ATTR\_SEM\_REFERENCE\_TYPE attribute to RFMXSPECAN\_VAL\_SEM\_REFERENCE\_TYPE\_PEAK, the reference carrier power is the peak power in the reference carrier. You can pass NULL for this parameter if you set the **arraySize** parameter to 0. |
|actualArraySize|int32\*|Returns the actual size of the array, if you pass NULL to all output array parameters, and set the **arraySize** parameter to 0.|
## **Return Value**

|Name|Type|Description|
| :- | :- | :- |
|status|int32|Returns the status code of this operation. The status code either indicates success or describes an error or warning condition. Examine the status code from each call to an RFmx function to determine if an error has occurred.<br><br>To obtain a text description of the status code and additional information about the error condition, call the RFmxSpecAn_GetError) function.<br><br>The general meaning of the status code is as follows:|

|**Value**|**Meaning**|
| :-: | :-: |
|0|Success|
|Positive Values|Warnings|
|Negative Values|Errors|

||||
| :- | :- | :- |
||||

# **RFmxSpecAn\_SEMFetchUpperOffsetMarginArray**
int32 \_\_stdcall RFmxSpecAn\_SEMFetchUpperOffsetMarginArray (niRFmxInstrHandle instrumentHandle, char selectorString[], float64 timeout, int32 measurementStatus[], float64 margin[], float64 marginFrequency[], float64 marginAbsolutePower[], float64 marginRelativePower[], int32 arraySize, int32\* actualArraySize); 
## **Purpose**
Returns the measurement status and margin from the limit line measured in the upper offset segments.
## **Parameters**

|*Input*|||
| :- | :- | :- |
|Name|Type|Description|
|instrumentHandle|niRFmxInstrHandle|Identifies the RFmx session. You can obtain this parameter from the RFmxSpecAn_Initialize) function.|
|selectorString|char[]|Comprises the signal name and result name. If you do not specify the signal name, the default signal instance is used. Example:<br><br>""<br><br>"signal::sig1"<br><br>"result::r1"<br><br>"signal::sig1/result::r1"<br><br>You can use the RFmxSpecAn_BuildSignalString )function to build the selector string).|
|timeout|float64|Specifies the timeout, in seconds, for fetching the specified measurement. Set this value to an appropriate time, longer than expected for fetching the measurement. A value of -1 specifies that the function waits until the measurement is complete.|
|arraySize|int32|Specifies the size of the array. Set the **arraySize** parameter to 0 to get the size of all the arrays in the **actualArraySize** parameter.|
|*Output*|||
|Name|Type|Description|
|measurementStatus|int32[]|Returns the array of upper offset measurement statuses based on measurement limits and the fail criteria that you specify in the RFMXSPECAN_ATTR_SEM_OFFSET_LIMIT_FAIL_MASK) attribute. You can pass NULL for this parameter if you set the **arraySize** parameter to 0. |

|RFMXSPECAN\_VAL\_SEM\_MEASUREMENT\_STATUS\_FAIL (0)|Indicates that the measurement has failed. |
| :- | :- |
|RFMXSPECAN\_VAL\_SEM\_MEASUREMENT\_STATUS\_PASS (1)|Indicates that the measurement has passed. |

||||
| :- | :- | :- |
|margin|float64[]|Returns the array of margins, in dB, from the limit mask value that you set in the RFMXSPECAN_ATTR_SEM_OFFSET_LIMIT_FAIL_MASK) attribute. Margin is defined as the maximum difference between the spectrum and the limit mask. You can pass NULL for this parameter if you set the **arraySize** parameter to 0.<br><br>When you set the RFMXSPECAN\_ATTR\_SEM\_OFFSET\_LIMIT\_FAIL\_MASK attribute to RFMXSPECAN\_VAL\_SEM\_LIMIT\_FAIL\_MASK\_ABSOLUTE, the margin is with reference to the absolute limit mask.<br><br>When you set the RFMXSPECAN\_ATTR\_SEM\_OFFSET\_LIMIT\_FAIL\_MASK attribute to RFMXSPECAN\_VAL\_SEM\_LIMIT\_FAIL\_MASK\_RELATIVE, the margin is with reference to the relative limit mask.<br><br>When you set the RFMXSPECAN\_ATTR\_SEM\_OFFSET\_LIMIT\_FAIL\_MASK attribute to RFMXSPECAN\_VAL\_SEM\_LIMIT\_FAIL\_MASK\_ABSANDREL, the margin is the maximum of the margins referenced to the absolute and relative limit masks.<br><br>When you set the RFMXSPECAN\_ATTR\_SEM\_OFFSET\_LIMIT\_FAIL\_MASK attribute to RFMXSPECAN\_VAL\_SEM\_LIMIT\_FAIL\_MASK\_ABSORREL, the margin is the minimum of the margins referenced to the absolute and relative limit masks.|
|marginFrequency|float64[]|Returns the array of frequencies, in hertz (Hz), at which the margin occurred in each upper (positive) offset. You can pass NULL for this parameter if you set the **arraySize** parameter to 0.|
|marginAbsolutePower|float64[]|Returns the array of powers, in dBm or dBm/Hz, at which the margin occurred in each upper (positive) offset segment. The power is measured in dBm when you set the RFMXSPECAN_ATTR_SEM_POWER_UNITS) attribute to RFMXSPECAN\_VAL\_SEM\_POWER\_UNITS\_DBM, and in dBm/Hz when you set the RFMXSPECAN\_ATTR\_SEM\_POWER\_UNITS attribute to RFMXSPECAN\_VAL\_SEM\_POWER\_UNITS\_DBM\_PER\_HZ. You can pass NULL for this parameter if you set the **arraySize** parameter to 0.|
|marginRelativePower|float64[]|Returns the array of powers, in dB, at which the margin occurred in each upper (positive) offset segment relative to the integrated or peak power of the reference carrier. You can pass NULL for this parameter if you set the **arraySize** parameter to 0.|
|actualArraySize|int32\*|Returns the actual size of the array, if you pass NULL to all output array parameters, and set the **arraySize** parameter to 0.|
## **Return Value**

|Name|Type|Description|
| :- | :- | :- |
|status|int32|Returns the status code of this operation. The status code either indicates success or describes an error or warning condition. Examine the status code from each call to an RFmx function to determine if an error has occurred.<br><br>To obtain a text description of the status code and additional information about the error condition, call the RFmxSpecAn_GetError) function.<br><br>The general meaning of the status code is as follows:|

|**Value**|**Meaning**|
| :-: | :-: |
|0|Success|
|Positive Values|Warnings|
|Negative Values|Errors|

||||
| :- | :- | :- |
||||

# **RFmxSpecAn\_SEMFetchSpectrum**
int32 \_\_stdcall RFmxSpecAn\_SEMFetchSpectrum (niRFmxInstrHandle instrumentHandle, char selectorString[], float64 timeout, float64\* x0, float64\* dx, float32 spectrum[], int32 arraySize, int32\* actualArraySize); 
## **Purpose**
Fetches the spectrum used for SEM measurement.
## **Parameters**

|*Input*|||
| :- | :- | :- |
|Name|Type|Description|
|instrumentHandle|niRFmxInstrHandle|Identifies the RFmx session. You can obtain this parameter from the RFmxSpecAn_Initialize) function.|
|selectorString|char[]|Comprises the signal name and result name. If you do not specify the signal name, the default signal instance is used. Example:<br><br>""<br><br>"signal::sig1"<br><br>"result::r1"<br><br>"signal::sig1/result::r1"<br><br>You can use the RFmxSpecAn_BuildSignalString )function to build the selector string).|
|timeout|float64|Specifies the timeout, in seconds, for fetching the specified measurement. Set this value to an appropriate time, longer than expected for fetching the measurement. A value of -1 specifies that the function waits until the measurement is complete.|
|arraySize|int32|Specifies the size of the **y** array. Set the **arraySize** parameter to 0 to get the size of the **y** array in the **actualArraySize** parameter. |
|*Output*|||
|Name|Type|Description|
|x0|float64\*|Returns the start frequency, in Hz.|
|dx|float64\*|Returns the frequency bin spacing, in Hz.|
|spectrum|float32[]|Returns the averaged power measured at each frequency bin. Set the **arraySize** parameter to 0 to get the size of the **y** array. You can pass NULL for this parameter if you set the **arraySize** parameter to 0. If the **y** array is not large enough to hold all the samples, the function returns an error. This value is expressed in dBm.|
|actualArraySize|int32\*|Returns the actual size of the array, if you pass NULL to all output array parameters, and set the **arraySize** parameter to 0.|
## **Return Value**

|Name|Type|Description|
| :- | :- | :- |
|status|int32|Returns the status code of this operation. The status code either indicates success or describes an error or warning condition. Examine the status code from each call to an RFmx function to determine if an error has occurred.<br><br>To obtain a text description of the status code and additional information about the error condition, call the RFmxSpecAn_GetError) function.<br><br>The general meaning of the status code is as follows:|

|**Value**|**Meaning**|
| :-: | :-: |
|0|Success|
|Positive Values|Warnings|
|Negative Values|Errors|

||||
| :- | :- | :- |
||||

# **RFmxSpecAn\_SEMFetchRelativeMaskTrace**
int32 \_\_stdcall RFmxSpecAn\_SEMFetchRelativeMaskTrace (niRFmxInstrHandle instrumentHandle, char selectorString[], float64 timeout, float64\* x0, float64\* dx, float32 relativeMask[], int32 arraySize, int32\* actualArraySize); 
## **Purpose**
Fetches the relative mask trace used for SEM measurement.
## **Parameters**

|*Input*|||
| :- | :- | :- |
|Name|Type|Description|
|instrumentHandle|niRFmxInstrHandle|Identifies the RFmx session. You can obtain this parameter from the RFmxSpecAn_Initialize) function.|
|selectorString|char[]|Comprises the signal name and result name. If you do not specify the signal name, the default signal instance is used. Example:<br><br>""<br><br>"signal::sig1"<br><br>"result::r1"<br><br>"signal::sig1/result::r1"<br><br>You can use the RFmxSpecAn_BuildSignalString )function to build the selector string).|
|timeout|float64|Specifies the timeout, in seconds, for fetching the specified measurement. Set this value to an appropriate time, longer than expected for fetching the measurement. A value of -1 specifies that the function waits until the measurement is complete.|
|arraySize|int32|Specifies the size of the **y** array. Set the **arraySize** parameter to 0 to get the size of the **y** array in the **actualArraySize** parameter. |
|*Output*|||
|Name|Type|Description|
|x0|float64\*|Returns the start frequency, in hertz (Hz), of the channel.|
|dx|float64\*|Returns the frequency bin spacing, in Hz.|
|relativeMask|float32[]|Returns relative mask used for the channel. Set the **arraySize** parameter to 0 to get the size of the **y** array. You can pass NULL for this parameter if you set the **arraySize** parameter to 0. If the **y** array is not large enough to hold all the samples, the function returns an error.|
|actualArraySize|int32\*|Returns the actual size of the array, if you pass NULL to all output array parameters, and set the **arraySize** parameter to 0.|
## **Return Value**

|Name|Type|Description|
| :- | :- | :- |
|status|int32|Returns the status code of this operation. The status code either indicates success or describes an error or warning condition. Examine the status code from each call to an RFmx function to determine if an error has occurred.<br><br>To obtain a text description of the status code and additional information about the error condition, call the RFmxSpecAn_GetError) function.<br><br>The general meaning of the status code is as follows:|

|**Value**|**Meaning**|
| :-: | :-: |
|0|Success|
|Positive Values|Warnings|
|Negative Values|Errors|

||||
| :- | :- | :- |
||||

# **RFmxSpecAn\_SEMFetchAbsoluteMaskTrace**
int32 \_\_stdcall RFmxSpecAn\_SEMFetchAbsoluteMaskTrace (niRFmxInstrHandle instrumentHandle, char selectorString[], float64 timeout, float64\* x0, float64\* dx, float32 absoluteMask[], int32 arraySize, int32\* actualArraySize); 
## **Purpose**
Fetches the absolute mask trace used for SEM measurement.
## **Parameters**

|*Input*|||
| :- | :- | :- |
|Name|Type|Description|
|instrumentHandle|niRFmxInstrHandle|Identifies the RFmx session. You can obtain this parameter from the RFmxSpecAn_Initialize) function.|
|selectorString|char[]|Comprises the signal name and result name. If you do not specify the signal name, the default signal instance is used. Example:<br><br>""<br><br>"signal::sig1"<br><br>"result::r1"<br><br>"signal::sig1/result::r1"<br><br>You can use the RFmxSpecAn_BuildSignalString )function to build the selector string).|
|timeout|float64|Specifies the timeout, in seconds, for fetching the specified measurement. Set this value to an appropriate time, longer than expected for fetching the measurement. A value of -1 specifies that the function waits until the measurement is complete.|
|arraySize|int32|Specifies the size of the **y** array. Set the **arraySize** parameter to 0 to get the size of the **y** array in the **actualArraySize** parameter. |
|*Output*|||
|Name|Type|Description|
|x0|float64\*|Returns the start frequency, in hertz (Hz), of the channel.|
|dx|float64\*|Returns the frequency bin spacing, in Hz.|
|absoluteMask|float32[]|Returns absolute mask used for the channel. Set the **arraySize** parameter to 0 to get the size of the **y** array. You can pass NULL for this parameter if you set the **arraySize** parameter to 0. If the **y** array is not large enough to hold all the samples, the function returns an error.|
|actualArraySize|int32\*|Returns the actual size of the array, if you pass NULL to all output array parameters, and set the **arraySize** parameter to 0.|
## **Return Value**

|Name|Type|Description|
| :- | :- | :- |
|status|int32|Returns the status code of this operation. The status code either indicates success or describes an error or warning condition. Examine the status code from each call to an RFmx function to determine if an error has occurred.<br><br>To obtain a text description of the status code and additional information about the error condition, call the RFmxSpecAn_GetError) function.<br><br>The general meaning of the status code is as follows:|

|**Value**|**Meaning**|
| :-: | :-: |
|0|Success|
|Positive Values|Warnings|
|Negative Values|Errors|

||||
| :- | :- | :- |
||||

# Spectrum Fetch

# **RFmxSpecAn\_SpectrumFetchMeasurement**
int32 \_\_stdcall RFmxSpecAn\_SpectrumFetchMeasurement (niRFmxInstrHandle instrumentHandle, char selectorString[], float64 timeout, float64\* peakAmplitude, float64\* peakFrequency, float64\* frequencyResolution); 
## **Purpose**
Fetches the peak amplitude and frequency at which the peak occurred in the spectrum.
## **Parameters**

|*Input*|||
| :- | :- | :- |
|Name|Type|Description|
|instrumentHandle|niRFmxInstrHandle|Identifies the RFmx session. You can obtain this parameter from the RFmxSpecAn_Initialize) function.|
|selectorString|char[]|Comprises the signal name and result name. If you do not specify the signal name, the default signal instance is used. Example:<br><br>""<br><br>"signal::sig1"<br><br>"result::r1"<br><br>"signal::sig1/result::r1"<br><br>You can use the RFmxSpecAn_BuildSignalString )function to build the selector string).|
|timeout|float64|Specifies the timeout, in seconds, for fetching the specified measurement. Set this value to an appropriate time, longer than expected for fetching the measurement. A value of -1 specifies that the function waits until the measurement is complete.|
|*Output*|||
|Name|Type|Description|
|peakAmplitude|float64\*|Returns the peak amplitude, of the averaged spectrum. When you set the RFMXSPECAN_ATTR_SPECTRUM_SPAN) attribute to 0, this function returns the peak amplitude in the time domain power trace.|
|peakFrequency|float64\*|Returns the frequency, in hertz (Hz), at the peak amplitude of the averaged spectrum. This parameter is not valid if you set the RFMXSPECAN\_ATTR\_SPECTRUM\_SPAN attribute to 0.|
|frequencyResolution|float64\*|Returns the frequency bin spacing, in hertz (Hz), of the spectrum acquired by the measurement. This parameter is not valid if you set the RFMXSPECAN\_ATTR\_SPECTRUM\_SPAN attribute to 0.|
## **Return Value**

|Name|Type|Description|
| :- | :- | :- |
|status|int32|Returns the status code of this operation. The status code either indicates success or describes an error or warning condition. Examine the status code from each call to an RFmx function to determine if an error has occurred.<br><br>To obtain a text description of the status code and additional information about the error condition, call the RFmxSpecAn_GetError) function.<br><br>The general meaning of the status code is as follows:|

|**Value**|**Meaning**|
| :-: | :-: |
|0|Success|
|Positive Values|Warnings|
|Negative Values|Errors|

||||
| :- | :- | :- |
||||

# **RFmxSpecAn\_SpectrumFetchSpectrum**
int32 \_\_stdcall RFmxSpecAn\_SpectrumFetchSpectrum (niRFmxInstrHandle instrumentHandle, char selectorString[], float64 timeout, float64\* x0, float64\* dx, float32 spectrum[], int32 arraySize, int32\* actualArraySize); 
## **Purpose**
Fetches the spectrum used for the Spectrum measurement.
## **Parameters**

|*Input*|||
| :- | :- | :- |
|Name|Type|Description|
|instrumentHandle|niRFmxInstrHandle|Identifies the RFmx session. You can obtain this parameter from the RFmxSpecAn_Initialize) function.|
|selectorString|char[]|Comprises the signal name and result name. If you do not specify the signal name, the default signal instance is used. Example:<br><br>""<br><br>"signal::sig1"<br><br>"result::r1"<br><br>"signal::sig1/result::r1"<br><br>You can use the RFmxSpecAn_BuildSignalString )function to build the selector string).|
|timeout|float64|Specifies the timeout, in seconds, for fetching the specified measurement. Set this value to an appropriate time, longer than expected for fetching the measurement. A value of -1 specifies that the function waits until the measurement is complete.|
|arraySize|int32|Specifies the size of the **y** array. Set the **arraySize** parameter to 0 to get the size of the **y** array in the **actualArraySize** parameter. |
|*Output*|||
|Name|Type|Description|
|x0|float64\*|Returns the start frequency, in hertz (Hz). When you set the RFMXSPECAN_ATTR_SPECTRUM_SPAN) attribute to 0, **x0** returns the start time, in seconds.|
|dx|float64\*|Returns the frequency bin spacing, in Hz. When you set the RFMXSPECAN\_ATTR\_SPECTRUM\_SPAN attribute to 0, **dx** returns the sample duration, in seconds.|
|spectrum|float32[]|Returns the averaged power, measured at each frequency bin. When you set the RFMXSPECAN\_ATTR\_SPECTRUM\_SPAN attribute to 0, the averaged power is measured at each sample instance in time. The units of power is as specified using the RFMXSPECAN_ATTR_SPECTRUM_POWER_UNITS) attribute. Set the **arraySize** parameter to 0 to get the size of the **y** array. You can pass NULL for this parameter if you set the **arraySize** parameter to 0. If the **y** array is not large enough to hold all the samples, the function returns an error.|
|actualArraySize|int32\*|Returns the actual size of the output array parameters, if you pass NULL to all output array parameters, and set the **arraySize** parameter to 0.|
## **Return Value**

|Name|Type|Description|
| :- | :- | :- |
|status|int32|Returns the status code of this operation. The status code either indicates success or describes an error or warning condition. Examine the status code from each call to an RFmx function to determine if an error has occurred.<br><br>To obtain a text description of the status code and additional information about the error condition, call the RFmxSpecAn_GetError) function.<br><br>The general meaning of the status code is as follows:|

|**Value**|**Meaning**|
| :-: | :-: |
|0|Success|
|Positive Values|Warnings|
|Negative Values|Errors|

||||
| :- | :- | :- |
||||

# **RFmxSpecAn\_SpectrumFetchPowerTrace**
int32 \_\_stdcall RFmxSpecAn\_SpectrumFetchPowerTrace (niRFmxInstrHandle instrumentHandle, char selectorString[], float64 timeout, float64\* x0, float64\* dx, float32 power[], int32 arraySize, int32\* actualArraySize); 
## **Purpose**
Fetches the power trace for the Spectrum measurement.
## **Parameters**

|*Input*|||
| :- | :- | :- |
|Name|Type|Description|
|instrumentHandle|niRFmxInstrHandle|Identifies the RFmx session. You can obtain this parameter from the RFmxSpecAn_Initialize) function.|
|selectorString|char[]|Comprises the signal name and result name. If you do not specify the signal name, the default signal instance is used. Example:<br><br>""<br><br>"signal::sig1"<br><br>"result::r1"<br><br>"signal::sig1/result::r1"<br><br>You can use the RFmxSpecAn_BuildSignalString )function to build the selector string).|
|timeout|float64|Specifies the timeout, in seconds, for fetching the specified measurement. Set this value to an appropriate time, longer than expected for fetching the measurement. A value of -1 specifies that the function waits until the measurement is complete.|
|arraySize|int32|Specifies the size of the **y** array. Set the **arraySize** parameter to 0 to get the size of the **y** array in the **actualArraySize** parameter. |
|*Output*|||
|Name|Type|Description|
|x0|float64\*|Returns the start time, in seconds.|
|dx|float64\*|Returns the sample duration, in seconds.|
|power|float32[]|Returns the measured average power, in dBm, at each time instance. Set the **arraySize** parameter to 0 to get the size of the **y** array. You can pass NULL for this parameter if you set the **arraySize** parameter to 0. If the **y** array is not large enough to hold all the samples, the function returns an error.|
|actualArraySize|int32\*|Returns the actual size of the output array parameters, if you pass NULL to all output array parameters, and set the **arraySize** parameter to 0.|
## **Return Value**

|Name|Type|Description|
| :- | :- | :- |
|status|int32|Returns the status code of this operation. The status code either indicates success or describes an error or warning condition. Examine the status code from each call to an RFmx function to determine if an error has occurred.<br><br>To obtain a text description of the status code and additional information about the error condition, call the RFmxSpecAn_GetError) function.<br><br>The general meaning of the status code is as follows:|

|**Value**|**Meaning**|
| :-: | :-: |
|0|Success|
|Positive Values|Warnings|
|Negative Values|Errors|

||||
| :- | :- | :- |
||||

# Spur Fetch

# **RFmxSpecAn\_SpurFetchSpurMeasurement**
int32 \_\_stdcall RFmxSpecAn\_SpurFetchSpurMeasurement (niRFmxInstrHandle instrumentHandle, char selectorString[], float64 timeout, float64\* spurFrequency, float64\* spurAmplitude, float64\* spurMargin, float64\* spurAbsoluteLimit); 
## **Purpose**
Fetches the information of spurious emissions (Spurs) in the range.

Use "range<*n*>/spur<*k*>" as the selector string to read results from this function.
## **Parameters**

|*Input*|||
| :- | :- | :- |
|Name|Type|Description|
|instrumentHandle|niRFmxInstrHandle|Identifies the RFmx session. You can obtain this parameter from the RFmxSpecAn_Initialize) function.|
|selectorString|char[]|Comprises the signal name, result name, range number, and spur number. If you do not specify the signal name, the default signal instance is used. Example:<br><br>"range0/spur0"<br><br>"signal::sig1/range0/spur0"<br><br>"result::r1/range0/spur0"<br><br>"signal::sig1/result::r1/range0/spur0"<br><br>You can use the RFmxSpecAn_BuildSpurString2 )function to build the selector string).|
|timeout|float64|Specifies the timeout, in seconds, for fetching the specified measurement. Set this value to an appropriate time, longer than expected for fetching the measurement. A value of -1 specifies that the function waits until the measurement is complete.|
|*Output*|||
|Name|Type|Description|
|spurFrequency|float64\*|Returns the frequency, in hertz (Hz), of the detected spur.|
|spurAmplitude|float64\*|Returns the power, in dBm, of the detected spur.|
|spurMargin|float64\*|Returns the difference between the spur amplitude and the absolute limit at the spur frequency.|
|spurAbsoluteLimit|float64\*|Returns the threshold, in dBm, used to calculate the margin of the detected spur.|
## **Return Value**

|Name|Type|Description|
| :- | :- | :- |
|status|int32|Returns the status code of this operation. The status code either indicates success or describes an error or warning condition. Examine the status code from each call to an RFmx function to determine if an error has occurred.<br><br>To obtain a text description of the status code and additional information about the error condition, call the RFmxSpecAn_GetError) function.<br><br>The general meaning of the status code is as follows:|

|**Value**|**Meaning**|
| :-: | :-: |
|0|Success|
|Positive Values|Warnings|
|Negative Values|Errors|

||||
| :- | :- | :- |
||||

# **RFmxSpecAn\_SpurFetchMeasurementStatus**
int32 \_\_stdcall RFmxSpecAn\_SpurFetchMeasurementStatus (niRFmxInstrHandle instrumentHandle, char selectorString[], float64 timeout, int32\* measurementStatus); 
## **Purpose**
Indicates the overall spurious emission (Spur) measurement status.
## **Parameters**

|*Input*|||
| :- | :- | :- |
|Name|Type|Description|
|instrumentHandle|niRFmxInstrHandle|Identifies the RFmx session. You can obtain this parameter from the RFmxSpecAn_Initialize) function.|
|selectorString|char[]|Comprises the signal name and result name. If you do not specify the signal name, the default signal instance is used. Example:<br><br>""<br><br>"signal::sig1"<br><br>"result::r1"<br><br>"signal::sig1/result::r1"<br><br>You can use the RFmxSpecAn_BuildSignalString )function to build the selector string).|
|timeout|float64|Specifies the timeout, in seconds, for fetching the specified measurement. Set this value to an appropriate time, longer than expected for fetching the measurement. A value of -1 specifies that the function waits until the measurement is complete.|
|*Output*|||
|Name|Type|Description|
|measurementStatus|int32\*|Indicates the overall measurement status. |

|RFMXSPECAN\_VAL\_SPUR\_MEASUREMENT\_STATUS\_FAIL (0)|Indicates that the amplitude of the detected spurs is greater than the value of the RFMXSPECAN_ATTR_SPUR_RESULTS_RANGE_ABSOLUTE_LIMIT) attribute. |
| :- | :- |
|RFMXSPECAN\_VAL\_SPUR\_MEASUREMENT\_STATUS\_PASS (1)|Indicates that the amplitude of the detected spurs is lower than the value of the RFMXSPECAN\_ATTR\_SPUR\_RESULTS\_RANGE\_ABSOLUTE\_LIMIT attribute. |

||||
| :- | :- | :- |
## **Return Value**

|Name|Type|Description|
| :- | :- | :- |
|status|int32|Returns the status code of this operation. The status code either indicates success or describes an error or warning condition. Examine the status code from each call to an RFmx function to determine if an error has occurred.<br><br>To obtain a text description of the status code and additional information about the error condition, call the RFmxSpecAn_GetError) function.<br><br>The general meaning of the status code is as follows:|

|**Value**|**Meaning**|
| :-: | :-: |
|0|Success|
|Positive Values|Warnings|
|Negative Values|Errors|

||||
| :- | :- | :- |
||||

# **RFmxSpecAn\_SpurFetchRangeStatus**
int32 \_\_stdcall RFmxSpecAn\_SpurFetchRangeStatus (niRFmxInstrHandle instrumentHandle, char selectorString[], float64 timeout, int32\* rangeStatus, int32\* detectedSpurs); 
## **Purpose**
Fetches the range status for spurious emission (Spur) measurements.

Use "range<*n*>" as the selector string to read results from this function.
## **Parameters**

|*Input*|||
| :- | :- | :- |
|Name|Type|Description|
|instrumentHandle|niRFmxInstrHandle|Identifies the RFmx session. You can obtain this parameter from the RFmxSpecAn_Initialize) function.|
|selectorString|char[]|Comprises the signal name, result name, and range number. If you do not specify the signal name, the default signal instance is used. Example:<br><br>"range0"<br><br>"signal::sig1/range0"<br><br>"result::r1/range0"<br><br>"signal::sig1/result::r1/range0"<br><br>You can use the RFmxSpecAn_BuildRangeString2 )function to build the selector string).|
|timeout|float64|Specifies the timeout, in seconds, for fetching the specified measurement. Set this value to an appropriate time, longer than expected for fetching the measurement. A value of -1 specifies that the function waits until the measurement is complete.|
|*Output*|||
|Name|Type|Description|
|rangeStatus|int32\*|Indicates the measurement status for the frequency range.|
|detectedSpurs|int32\*|Returns the number of detected Spurs in the specified frequency range.|
## **Return Value**

|Name|Type|Description|
| :- | :- | :- |
|status|int32|Returns the status code of this operation. The status code either indicates success or describes an error or warning condition. Examine the status code from each call to an RFmx function to determine if an error has occurred.<br><br>To obtain a text description of the status code and additional information about the error condition, call the RFmxSpecAn_GetError) function.<br><br>The general meaning of the status code is as follows:|

|**Value**|**Meaning**|
| :-: | :-: |
|0|Success|
|Positive Values|Warnings|
|Negative Values|Errors|

||||
| :- | :- | :- |
||||

# **RFmxSpecAn\_SpurFetchRangeSpectrumTrace**
int32 \_\_stdcall RFmxSpecAn\_SpurFetchSpurMeasurementArray (niRFmxInstrHandle instrumentHandle, char selectorString[], float64 timeout, float64\* x0, float64\* dx, float32 rangeSpectrum[], int32 arraySize, int32\* actualArraySize); 
## **Purpose**
Fetches the information of Spurs in the range.

Use "range<*n*>" as the selector string to read results from this function. 
## **Parameters**

|*Input*|||
| :- | :- | :- |
|Name|Type|Description|
|instrumentHandle|niRFmxInstrHandle|Identifies the RFmx session. You can obtain this parameter from the RFmxSpecAn_Initialize) function.|
|selectorString|char[]|Comprises the signal name, result name, and range number. If you do not specify the signal name, the default signal instance is used. Example:<br><br>"range0"<br><br>"signal::sig1/range0"<br><br>"result::r1/range0"<br><br>"signal::sig1/result::r1/range0"<br><br>You can use the RFmxSpecAn_BuildRangeString2 )function to build the selector string).|
|timeout|float64|Specifies the timeout, in seconds, for fetching the specified measurement. Set this value to an appropriate time, longer than expected for fetching the measurement. A value of -1 specifies that the function waits until the measurement is complete.|
|arraySize|int32|Specifies the size of the array. Set the **arraySize** parameter to 0 to get the size of all the arrays in the **actualArraySize** parameter.|
|*Output*|||
|Name|Type|Description|
|x0|float64\*|Returns the start frequency, in Hz.|
|dx|float64\*|Returns the frequency bin spacing, in Hz.|
|rangeSpectrum|float32[]|Returns the array of thresholds, in dBm, used to calculate the margin of the detected spurs. You can pass NULL for this parameter if you set the **arraySize** parameter to 0.|
|actualArraySize|int32\*|Returns the actual size of the output array parameters, if you pass NULL to all output array parameters, and set the **arraySize** parameter to 0.|
## **Return Value**

|Name|Type|Description|
| :- | :- | :- |
|status|int32|Returns the status code of this operation. The status code either indicates success or describes an error or warning condition. Examine the status code from each call to an RFmx function to determine if an error has occurred.<br><br>To obtain a text description of the status code and additional information about the error condition, call the RFmxSpecAn_GetError) function.<br><br>The general meaning of the status code is as follows:|

|**Value**|**Meaning**|
| :-: | :-: |
|0|Success|
|Positive Values|Warnings|
|Negative Values|Errors|

||||
| :- | :- | :- |
||||

# **RFmxSpecAn\_SpurFetchRangeStatusArray**
int32 \_\_stdcall RFmxSpecAn\_SpurFetchRangeStatusArray (niRFmxInstrHandle instrumentHandle, char selectorString[], float64 timeout, int32 rangeStatus[], int32 numberOfDetectedSpurs[], int32 arraySize, int32 \*actualArraySize); 
## **Purpose**
Fetches the range status for spurious emission (Spur) measurements.
## **Parameters**

|*Input*|||
| :- | :- | :- |
|Name|Type|Description|
|instrumentHandle|niRFmxInstrHandle|Identifies the RFmx session. You can obtain this parameter from the RFmxSpecAn_Initialize) function.|
|selectorString|char[]|Comprises the signal name and result name. If you do not specify the signal name, the default signal instance is used. Example:<br><br>""<br><br>"signal::sig1"<br><br>"result::r1"<br><br>"signal::sig1/result::r1"<br><br>You can use the RFmxSpecAn_BuildSignalString )function to build the selector string).|
|timeout|float64|Specifies the timeout, in seconds, for fetching the specified measurement. Set this value to an appropriate time, longer than expected for fetching the measurement. A value of -1 specifies that the function waits until the measurement is complete.|
|arraySize|int32|Specifies the size of the array. Set the **arraySize** parameter to 0 to get the size of all the arrays in the **actualArraySize** parameter.|
|*Output*|||
|Name|Type|Description|
|rangeStatus|int32[]|Indicates the array of measurement statuses for each frequency range. You can pass NULL for this parameter if you set the **arraySize** parameter to 0.|
|numberOfDetectedSpurs|int32[]|Returns the array of number of detected Spurs in each frequency range. You can pass NULL for this parameter if you set the **arraySize** parameter to 0.|
|actualArraySize|int32\*|Returns the actual size of the output array parameters, if you pass NULL to all output array parameters, and set the **arraySize** parameter to 0.|
## **Return Value**

|Name|Type|Description|
| :- | :- | :- |
|status|int32|Returns the status code of this operation. The status code either indicates success or describes an error or warning condition. Examine the status code from each call to an RFmx function to determine if an error has occurred.<br><br>To obtain a text description of the status code and additional information about the error condition, call the RFmxSpecAn_GetError) function.<br><br>The general meaning of the status code is as follows:|

|**Value**|**Meaning**|
| :-: | :-: |
|0|Success|
|Positive Values|Warnings|
|Negative Values|Errors|

||||
| :- | :- | :- |
||||

# **RFmxSpecAn\_SpurFetchRangeAbsoluteLimitTrace**
int32 \_\_stdcall RFmxSpecAn\_SpurFetchRangeAbsoluteLimitTrace (niRFmxInstrHandle instrumentHandle, char selectorString[], float64 timeout, float64\* x0, float64\* dx, float32 absoluteLimit[], int32 arraySize, int32\* actualArraySize); 
## **Purpose**
Fetches the absolute limit line used in the range.

Use "range<*n*>" as the selector string to read results from this function.
## **Parameters**

|*Input*|||
| :- | :- | :- |
|Name|Type|Description|
|instrumentHandle|niRFmxInstrHandle|Identifies the RFmx session. You can obtain this parameter from the RFmxSpecAn_Initialize) function.|
|selectorString|char[]|Comprises the signal name, result name, and range number. If you do not specify the signal name, the default signal instance is used.<br><br>Example:<br><br>"range0"<br><br>"signal::sig1/range0"<br><br>"result::r1/range0"<br><br>"signal::sig1/result::r1/range0"<br><br>You can use the RFmxSpecAn_BuildRangeString2 )function to build the selector string).|
|timeout|float64|Specifies the timeout, in seconds, for fetching the specified measurement. Set this value to an appropriate time, longer than expected for fetching the measurement. A value of -1 specifies that the function waits until the measurement is complete.|
|arraySize|int32|Specifies the size of the **y** array. Set the **arraySize** parameter to 0 to get the size of the **y** array in the **actualArraySize** parameter. |
|*Output*|||
|Name|Type|Description|
|x0|float64\*|Returns the start frequency, in hertz (Hz), of the channel.|
|dx|float64\*|Returns the frequency bin spacing, in Hz.|
|absoluteLimit|float32[]|Returns the absolute limit, in dBm, at each frequency bin in the range. Set the **arraySize** parameter to 0 to get the size of the **y** array. You can pass NULL for this parameter if you set the **arraySize** parameter to 0. If the **y** array is not large enough to hold all the samples, the function returns an error. |
|actualArraySize|int32\*|Returns the actual size of the output array parameters, if you pass NULL to all output array parameters, and set the **arraySize** parameter to 0.|
## **Return Value**

|Name|Type|Description|
| :- | :- | :- |
|status|int32|Returns the status code of this operation. The status code either indicates success or describes an error or warning condition. Examine the status code from each call to an RFmx function to determine if an error has occurred.<br><br>To obtain a text description of the status code and additional information about the error condition, call the RFmxSpecAn_GetError) function.<br><br>The general meaning of the status code is as follows:|

|**Value**|**Meaning**|
| :-: | :-: |
|0|Success|
|Positive Values|Warnings|
|Negative Values|Errors|

||||
| :- | :- | :- |
||||

# **RFmxSpecAn\_SpurFetchSpurMeasurementArray**
int32 \_\_stdcall RFmxSpecAn\_SpurFetchSpurMeasurementArray (niRFmxInstrHandle instrumentHandle, char selectorString[], float64 timeout, float64 spurFrequency[], float64 spurAmplitude[], float64 spurAbsoluteLimit[], float64 spurMargin[], int32 arraySize, int32 \*actualArraySize); 
## **Purpose**
Fetches the information of Spurs in the range.

Use "range<*n*>" as the selector string to read results from this function. 
## **Parameters**

|*Input*|||
| :- | :- | :- |
|Name|Type|Description|
|instrumentHandle|niRFmxInstrHandle|Identifies the RFmx session. You can obtain this parameter from the RFmxSpecAn_Initialize) function.|
|selectorString|char[]|Comprises the signal name, result name, and range number. If you do not specify the signal name, the default signal instance is used. Example:<br><br>"range0"<br><br>"signal::sig1/range0"<br><br>"result::r1/range0"<br><br>"signal::sig1/result::r1/range0"<br><br>You can use the RFmxSpecAn_BuildRangeString2 )function to build the selector string).|
|timeout|float64|Specifies the timeout, in seconds, for fetching the specified measurement. Set this value to an appropriate time, longer than expected for fetching the measurement. A value of -1 specifies that the function waits until the measurement is complete.|
|arraySize|int32|Specifies the size of the array. Set the **arraySize** parameter to 0 to get the size of all the arrays in the **actualArraySize** parameter.|
|*Output*|||
|Name|Type|Description|
|spurFrequency|float64[]|Returns the array of frequencies, in hertz (Hz), of the detected spurs. You can pass NULL for this parameter if you set the **arraySize** parameter to 0.|
|spurAmplitude|float64[]|Returns the array of powers, in dBm, of the detected spurs. You can pass NULL for this parameter if you set the **arraySize** parameter to 0.|
|spurAbsoluteLimit|float64[]|Returns the array of thresholds, in dBm, used to calculate the margin of the detected spurs. You can pass NULL for this parameter if you set the **arraySize** parameter to 0.|
|spurMargin|float64[]|Returns the array of differences between the spur amplitude and the absolute limit at the spur frequency. You can pass NULL for this parameter if you set the **arraySize** parameter to 0.|
|actualArraySize|int32\*|Returns the actual size of the output array parameters, if you pass NULL to all output array parameters, and set the **arraySize** parameter to 0.|
## **Return Value**

|Name|Type|Description|
| :- | :- | :- |
|status|int32|Returns the status code of this operation. The status code either indicates success or describes an error or warning condition. Examine the status code from each call to an RFmx function to determine if an error has occurred.<br><br>To obtain a text description of the status code and additional information about the error condition, call the RFmxSpecAn_GetError) function.<br><br>The general meaning of the status code is as follows:|

|**Value**|**Meaning**|
| :-: | :-: |
|0|Success|
|Positive Values|Warnings|
|Negative Values|Errors|

||||
| :- | :- | :- |
||||

# **RFmxSpecAn\_SpurFetchAllSpurs**
int32 \_\_stdcall RFmxSpecAn\_SpurFetchAllSpurs( niRFmxInstrHandle instrumentHandle, char selectorString[], float64 timeout, float64 spurFrequency[], float64 spurAmplitude[], float64 spurMargin[], float64 spurAbsoluteLimit[], int32 spurRangeIndex[], int32 arraySize, int32 \*actualArraySize ); 
## **Purpose**
Fetches all the spurs across all ranges.
## **Parameters**

|*Input*|||
| :- | :- | :- |
|Name|Type|Description|
|instrumentHandle|niRFmxInstrHandle|Identifies the RFmx session. You can obtain this parameter from the RFmxSpecAn_Initialize) function.|
|selectorString|char[]|Comprises the signal name and result name. If you do not specify the signal name, the default signal instance is used. Example:<br><br>""<br><br>"signal::sig1"<br><br>"result::r1"<br><br>"signal::sig1/result::r1"<br><br>You can use the RFmxSpecAn_BuildSignalString )function to build the selector string).|
|timeout|float64|Specifies the timeout, in seconds, for fetching the specified measurement. Set this value to an appropriate time, longer than expected for fetching the measurement. A value of -1 specifies that the function waits until the measurement is complete.|
|arraySize|int32|Specifies the size of the array. Set the **arraySize** parameter to 0 to get the size of all the arrays in the **actualArraySize** parameter.|
|*Output*|||
|Name|Type|Description|
|spurFrequency|float64[]|Returns the array of frequencies, in hertz (Hz), of all detected spurs across all ranges. |
|spurAmplitude|float64[]|Returns the array of powers, in dBm, of all detected spurs across all ranges.|
|spurMargin|float64[]|Returns the array of the differences between the spur amplitude and the absolute limit at the spur frequency.|
|spurAbsoluteLimit|float64[]|Returns the array of thresholds, in dBm, used to calculate the margin of the detected spur. |
|spurRangeIndex|int32[]|Returns the array containing range indices corresponding to the detected spurs. |
|actualArraySize|int32\*|Returns the actual size of the output array parameters, if you pass NULL to all output array parameters, and set the **arraySize** parameter to 0.|
## **Return Value**

|Name|Type|Description|
| :- | :- | :- |
|status|int32|Returns the status code of this operation. The status code either indicates success or describes an error or warning condition. Examine the status code from each call to an RFmx function to determine if an error has occurred.<br><br>To obtain a text description of the status code and additional information about the error condition, call the RFmxSpecAn_GetError) function.<br><br>The general meaning of the status code is as follows:|

|**Value**|**Meaning**|
| :-: | :-: |
|0|Success|
|Positive Values|Warnings|
|Negative Values|Errors|

||||
| :- | :- | :- |
||||

# TXP Fetch

# **RFmxSpecAn\_TXPFetchMeasurement**
int32 \_\_stdcall RFmxSpecAn\_TXPFetchMeasurement (niRFmxInstrHandle instrumentHandle, char selectorString[], float64 timeout, float64\* averageMeanPower, float64\* peakToAverageRatio, float64\* maximumPower, float64\* minimumPower); 
## **Purpose**
Returns the powers measured using the TXP measurement.
## **Parameters**

|*Input*|||
| :- | :- | :- |
|Name|Type|Description|
|instrumentHandle|niRFmxInstrHandle|Identifies the RFmx session. You can obtain this parameter from the RFmxSpecAn_Initialize) function.|
|selectorString|char[]|Comprises the signal name and result name. If you do not specify the signal name, the default signal instance is used. Example:<br><br>""<br><br>"signal::sig1"<br><br>"result::r1"<br><br>"signal::sig1/result::r1"<br><br>You can use the RFmxSpecAn_BuildSignalString )function to build the selector string).|
|timeout|float64|Specifies the timeout, in seconds, for fetching the specified measurement. Set this value to an appropriate time, longer than expected for fetching the measurement. A value of -1 specifies that the function waits until the measurement is complete.|
|*Output*|||
|Name|Type|Description|
|averageMeanPower|float64\*|Returns the mean power, in dBm, of the signal. Only the samples above the threshold are used by the measurement when you set the RFMXSPECAN_ATTR_TXP_THRESHOLD_ENABLED) attribute to RFMXSPECAN\_VAL\_TXP\_THRESHOLD\_ENABLED\_TRUE. When you set the RFMXSPECAN_ATTR_TXP_AVERAGING_ENABLED) attribute to RFMXSPECAN\_VAL\_TXP\_AVERAGING\_ENABLED\_TRUE, the mean power is measured on the power trace averaged over multiple acquisitions.|
|peakToAverageRatio|float64\*|Returns the ratio of the peak power of the signal to the mean power. Only the samples above the threshold are used by the measurement when you set the RFMXSPECAN\_ATTR\_TXP\_THRESHOLD\_ENABLED attribute to RFMXSPECAN\_VAL\_TXP\_THRESHOLD\_ENABLED\_TRUE. When you set the RFMXSPECAN\_ATTR\_TXP\_AVERAGING\_ENABLED attribute to RFMXSPECAN\_VAL\_TXP\_AVERAGING\_ENABLED\_TRUE, the mean power is measured on the power trace averaged over multiple acquisitions.|
|maximumPower|float64\*|Returns the maximum power, in dBm, of the averaged power trace.|
|minimumPower|float64\*|Returns the minimum power, in dBm, of the averaged power trace.|
## **Return Value**

|Name|Type|Description|
| :- | :- | :- |
|status|int32|Returns the status code of this operation. The status code either indicates success or describes an error or warning condition. Examine the status code from each call to an RFmx function to determine if an error has occurred.<br><br>To obtain a text description of the status code and additional information about the error condition, call the RFmxSpecAn_GetError) function.<br><br>The general meaning of the status code is as follows:|

|**Value**|**Meaning**|
| :-: | :-: |
|0|Success|
|Positive Values|Warnings|
|Negative Values|Errors|

||||
| :- | :- | :- |
||||

# **RFmxSpecAn\_TXPFetchPowerTrace**
int32 \_\_stdcall RFmxSpecAn\_TXPFetchPowerTrace (niRFmxInstrHandle instrumentHandle, char selectorString[], float64 timeout, float64\* x0, float64\* dx, float32 power[], int32 arraySize, int32\* actualArraySize); 
## **Purpose**
Fetches the power trace used for the transmit power (TXP) measurement.
## **Parameters**

|*Input*|||
| :- | :- | :- |
|Name|Type|Description|
|instrumentHandle|niRFmxInstrHandle|Identifies the RFmx session. You can obtain this parameter from the RFmxSpecAn_Initialize) function.|
|selectorString|char[]|Comprises the signal name and result name. If you do not specify the signal name, the default signal instance is used.<br><br>Example:<br><br>""<br><br>"signal::sig1"<br><br>"result::r1"<br><br>"signal::sig1/result::r1"<br><br>You can use the RFmxSpecAn_BuildSignalString )function to build the selector string).|
|timeout|float64|Specifies the timeout, in seconds, for fetching the specified measurement. Set this value to an appropriate time, longer than expected for fetching the measurement. A value of -1 specifies that the function waits until the measurement is complete.|
|arraySize|int32|Specifies the size of the **y** array. Set the **arraySize** parameter to 0 to get the size of the **y** array in the **actualArraySize** parameter. |
|*Output*|||
|Name|Type|Description|
|x0|float64\*|Returns the start time, in seconds.|
|dx|float64\*|Returns the sample duration, in seconds.|
|power|float32[]|Returns the measured average power, in dBm, at each time instance. Set the **arraySize** parameter to 0 to get the size of the **y** array. You can pass NULL for this parameter if you set the **arraySize** parameter to 0. If the **y** array is not large enough to hold all the samples, the function returns an error. |
|actualArraySize|int32\*|Returns the actual size of the output array parameters, if you pass NULL to all output array parameters, and set the **arraySize** parameter to 0.|
## **Return Value**

|Name|Type|Description|
| :- | :- | :- |
|status|int32|Returns the status code of this operation. The status code either indicates success or describes an error or warning condition. Examine the status code from each call to an RFmx function to determine if an error has occurred.<br><br>To obtain a text description of the status code and additional information about the error condition, call the RFmxSpecAn_GetError) function.<br><br>The general meaning of the status code is as follows:|

|**Value**|**Meaning**|
| :-: | :-: |
|0|Success|
|Positive Values|Warnings|
|Negative Values|Errors|

||||
| :- | :- | :- |
||||

# AMPM Fetch

# **RFmxSpecAn\_AMPMFetchDUTCharacteristics**
int32 \_\_stdcall RFmxSpecAn\_AMPMFetchDUTCharacteristics (niRFmxInstrHandle instrumentHandle, char selectorString[], float64 timeout, float64\* meanLinearGain, float64\* onedBCompressionPoint, float64\* meanRMSEVM); 
## **Purpose**
Fetches the mean linear gain, 1 dB compression point, and mean root mean square (RMS) error vector magnitude (EVM) of the device under test (DUT). 
## **Parameters**

|*Input*|||
| :- | :- | :- |
|Name|Type|Description|
|instrumentHandle|niRFmxInstrHandle|Identifies the RFmx session. You can obtain this parameter from the RFmxSpecAn_Initialize) function.|
|selectorString|char[]|Comprises the signal name and result name. If you do not specify the signal name, the default signal instance is used. Example:<br><br>""<br><br>"signal::sig1"<br><br>"result::r1"<br><br>"signal::sig1/result::r1"<br><br>You can use the RFmxSpecAn_BuildSignalString )function to build the selector string).|
|timeout|float64|Specifies the timeout, in seconds, for fetching the specified measurement. Set this value to an appropriate time, longer than expected for fetching the measurement. A value of -1 specifies that the function waits until the measurement is complete.|
|*Output*|||
|Name|Type|Description|
|meanLinearGain|float64\*|Returns the average linear gain, in dB, of the DUT, computed by rejecting signal samples containing gain compression.|
|onedBCompressionPoint|float64\*|Returns the theoretical output power, in dBm, at which the gain of the DUT drops by 1 dB from its mean linear gain. This parameter returns **NaN** when the AM-to-AM characteristics of the DUT are flat. |
|meanRMSEVM|float64\*|Returns the ratio, as a percentage, of the l2 norm of difference between the normalized reference and acquired waveforms to the l2 norm of the normalized reference waveform. |
## **Return Value**

|Name|Type|Description|
| :- | :- | :- |
|status|int32|Returns the status code of this operation. The status code either indicates success or describes an error or warning condition. Examine the status code from each call to an RFmx function to determine if an error has occurred.<br><br>To obtain a text description of the status code and additional information about the error condition, call the RFmxSpecAn_GetError) function.<br><br>The general meaning of the status code is as follows:|

|**Value**|**Meaning**|
| :-: | :-: |
|0|Success|
|Positive Values|Warnings|
|Negative Values|Errors|

||||
| :- | :- | :- |
||||

# **RFmxSpecAn\_AMPMFetchError**
int32 \_\_stdcall RFmxSpecAn\_AMPMFetchError (niRFmxInstrHandle instrumentHandle, char selectorString[], float64 timeout, float64\* gainErrorRange, float64\* phaseErrorRange, float64\* meanPhaseError); 
## **Purpose**
Fetches the gain error range, phase error range, and the mean phase error for the device under test (DUT).
## **Parameters**

|*Input*|||
| :- | :- | :- |
|Name|Type|Description|
|instrumentHandle|niRFmxInstrHandle|Identifies the RFmx session. You can obtain this parameter from the RFmxSpecAn_Initialize) function.|
|selectorString|char[]|Comprises the signal name and result name. If you do not specify the signal name, the default signal instance is used. Example:<br><br>""<br><br>"signal::sig1"<br><br>"result::r1"<br><br>"signal::sig1/result::r1"<br><br>You can use the RFmxSpecAn_BuildSignalString )function to build the selector string).|
|timeout|float64|Specifies the timeout, in seconds, for fetching the specified measurement. Set this value to an appropriate time, longer than expected for fetching the measurement. A value of -1 specifies that the function waits until the measurement is complete.|
|*Output*|||
|Name|Type|Description|
|gainErrorRange|float64\*|Returns the peak-to-peak deviation, in dB, in the gain of the DUT. |
|phaseErrorRange|float64\*|Returns the peak-to-peak deviation, in degrees, in the phase distortion of the acquired signal relative to the reference waveform caused by the DUT.|
|meanPhaseError|float64\*|Returns the mean phase error, in degrees, of the acquired signal relative to the reference waveform caused by the DUT.|
## **Return Value**

|Name|Type|Description|
| :- | :- | :- |
|status|int32|Returns the status code of this operation. The status code either indicates success or describes an error or warning condition. Examine the status code from each call to an RFmx function to determine if an error has occurred.<br><br>To obtain a text description of the status code and additional information about the error condition, call the RFmxSpecAn_GetError) function.<br><br>The general meaning of the status code is as follows:|

|**Value**|**Meaning**|
| :-: | :-: |
|0|Success|
|Positive Values|Warnings|
|Negative Values|Errors|

||||
| :- | :- | :- |
||||

# **RFmxSpecAn\_AMPMFetchCurveFitCoefficients**
int32 \_\_stdcall RFmxSpecAn\_AMPMFetchCurveFitCoefficients (niRFmxInstrHandle instrumentHandle, char selectorString[], float64 timeout, float32 AMToAMCoefficients[], float32 AMToPMCoefficients[], int32 arraySize, int32\* actualArraySize); 
## **Purpose**
Fetches the coefficients of the polynomials that approximate the AM-to-AM and AM-to-PM responses of the device under test (DUT). 
## **Parameters**

|*Input*|||
| :- | :- | :- |
|Name|Type|Description|
|instrumentHandle|niRFmxInstrHandle|Identifies the RFmx session. You can obtain this parameter from the RFmxSpecAn_Initialize) function.|
|selectorString|char[]|Comprises the signal name and result name. If you do not specify the signal name, the default signal instance is used. Example:<br><br>""<br><br>"signal::sig1"<br><br>"result::r1"<br><br>"signal::sig1/result::r1"<br><br>You can use the RFmxSpecAn_BuildSignalString )function to build the selector string).|
|timeout|float64|Specifies the timeout, in seconds, for fetching the specified measurement. Set this value to an appropriate time, longer than expected for fetching the measurement. A value of -1 specifies that the function waits until the measurement is complete.|
|arraySize|int32|Specifies the size of the array. Set the **arraySize** parameter to 0 to get the size of all the arrays in the **actualArraySize** parameter.|
|*Output*|||
|Name|Type|Description|
|AMToAMCoefficients|float32[]|Returns the coefficients of the polynomial that approximates the AM-to-AM characteristic of the device under test. |
|AMToPMCoefficients|float32[]|Returns the coefficients of the polynomial that approximates the AM-to-PM characteristic of the device under test. |
|actualArraySize|int32\*|Returns the actual size of the array, if you pass NULL to all output array parameters, and set the **arraySize** parameter to 0.|
## **Return Value**

|Name|Type|Description|
| :- | :- | :- |
|status|int32|Returns the status code of this operation. The status code either indicates success or describes an error or warning condition. Examine the status code from each call to an RFmx function to determine if an error has occurred.<br><br>To obtain a text description of the status code and additional information about the error condition, call the RFmxSpecAn_GetError) function.<br><br>The general meaning of the status code is as follows:|

|**Value**|**Meaning**|
| :-: | :-: |
|0|Success|
|Positive Values|Warnings|
|Negative Values|Errors|

||||
| :- | :- | :- |
||||

# **RFmxSpecAn\_AMPMFetchCurveFitResidual**
int32 \_\_stdcall RFmxSpecAn\_AMPMFetchCurveFitResidual (niRFmxInstrHandle instrumentHandle, char selectorString[], float64 timeout, float64\* AMToAMResidual, float64\* AMToPMResidual); 
## **Purpose**
Fetches the polynomial approximation residuals for the AM-to-AM and AM-to-PM responses of the device under test (DUT).
## **Parameters**

|*Input*|||
| :- | :- | :- |
|Name|Type|Description|
|instrumentHandle|niRFmxInstrHandle|Identifies the RFmx session. You can obtain this parameter from the RFmxSpecAn_Initialize) function.|
|selectorString|char[]|Comprises the signal name and result name. If you do not specify the signal name, the default signal instance is used. Example:<br><br>""<br><br>"signal::sig1"<br><br>"result::r1"<br><br>"signal::sig1/result::r1"<br><br>You can use the RFmxSpecAn_BuildSignalString )function to build the selector string).|
|timeout|float64|Specifies the timeout, in seconds, for fetching the specified measurement. Set this value to an appropriate time, longer than expected for fetching the measurement. A value of -1 specifies that the function waits until the measurement is complete.|
|*Output*|||
|Name|Type|Description|
|AMToAMResidual|float64\*|Returns the approximation error, in dB, in the polynomial approximation of the AM-to-AM characteristic of the DUT. |
|AMToPMResidual|float64\*|Returns the approximation error, in degrees, in the polynomial approximation of the AM-to-PM characteristic of the DUT. |
## **Return Value**

|Name|Type|Description|
| :- | :- | :- |
|status|int32|Returns the status code of this operation. The status code either indicates success or describes an error or warning condition. Examine the status code from each call to an RFmx function to determine if an error has occurred.<br><br>To obtain a text description of the status code and additional information about the error condition, call the RFmxSpecAn_GetError) function.<br><br>The general meaning of the status code is as follows:|

|**Value**|**Meaning**|
| :-: | :-: |
|0|Success|
|Positive Values|Warnings|
|Negative Values|Errors|

||||
| :- | :- | :- |
||||

# **RFmxSpecAn\_AMPMFetchAMToAMTrace**
int32 \_\_stdcall RFmxSpecAn\_AMPMFetchAMToAMTrace (niRFmxInstrHandle instrumentHandle, char selectorString[], float64 timeout, float32 referencePowers[], float32 measuredAMToAM[], float32 curveFitAMToAM[], int32 arraySize, int32\* actualArraySize); 
## **Purpose**
Fetches the AM-to-AM trace where the **inputPowers** array forms the x-axis of the trace and the **measuredAMToAM** and **curveFitAMToAM** arrays form the y-axis of the trace.
## **Parameters**

|*Input*|||
| :- | :- | :- |
|Name|Type|Description|
|instrumentHandle|niRFmxInstrHandle|Identifies the RFmx session. You can obtain this parameter from the RFmxSpecAn_Initialize) function.|
|selectorString|char[]|Comprises the signal name and result name. If you do not specify the signal name, the default signal instance is used. Example:<br><br>""<br><br>"signal::sig1"<br><br>"result::r1"<br><br>"signal::sig1/result::r1"<br><br>You can use the RFmxSpecAn_BuildSignalString )function to build the selector string).|
|timeout|float64|Specifies the timeout, in seconds, for fetching the specified measurement. Set this value to an appropriate time, longer than expected for fetching the measurement. A value of -1 specifies that the function waits until the measurement is complete.|
|arraySize|int32|Specifies the size of the array. Set the **arraySize** parameter to 0 to get the size of all the arrays in the **actualArraySize** parameter.|
|*Output*|||
|Name|Type|Description|
|Reference Powers|float32[]|Returns the array of reference powers. This value is expressed in dBm. |
|measuredAMToAM|float32[]|Returns the gain values corresponding to the reference powers. This value is expressed in dB.|
|curveFitAMToAM|float32[]|Returns the polynomial fit gain values corresponding to the reference powers. This value is expressed in dB.|
|actualArraySize|int32\*|Returns the actual size of the array, if you pass NULL to all output array parameters, and set the **arraySize** parameter to 0.|
## **Return Value**

|Name|Type|Description|
| :- | :- | :- |
|status|int32|Returns the status code of this operation. The status code either indicates success or describes an error or warning condition. Examine the status code from each call to an RFmx function to determine if an error has occurred.<br><br>To obtain a text description of the status code and additional information about the error condition, call the RFmxSpecAn_GetError) function.<br><br>The general meaning of the status code is as follows:|

|**Value**|**Meaning**|
| :-: | :-: |
|0|Success|
|Positive Values|Warnings|
|Negative Values|Errors|

||||
| :- | :- | :- |
||||

# **RFmxSpecAn\_AMPMFetchAMToPMTrace**
int32 \_\_stdcall RFmxSpecAn\_AMPMFetchAMToPMTrace (niRFmxInstrHandle instrumentHandle, char selectorString[], float64 timeout, float32 referencePowers[], float32 measuredAMToPM[], float32 curveFitAMToPM[], int32 arraySize, int32\* actualArraySize); 
## **Purpose**
Fetches the AM-to-PM trace where the **inputPowers** array forms the x-axis of the trace and the **measuredAMToPM** and **curveFitAMToPM** arrays form the y-axis of the trace.
## **Parameters**

|*Input*|||
| :- | :- | :- |
|Name|Type|Description|
|instrumentHandle|niRFmxInstrHandle|Identifies the RFmx session. You can obtain this parameter from the RFmxSpecAn_Initialize) function.|
|selectorString|char[]|Comprises the signal name and result name. If you do not specify the signal name, the default signal instance is used. Example:<br><br>""<br><br>"signal::sig1"<br><br>"result::r1"<br><br>"signal::sig1/result::r1"<br><br>You can use the RFmxSpecAn_BuildSignalString )function to build the selector string).|
|timeout|float64|Specifies the timeout, in seconds, for fetching the specified measurement. Set this value to an appropriate time, longer than expected for fetching the measurement. A value of -1 specifies that the function waits until the measurement is complete.|
|arraySize|int32|Specifies the size of the array. Set the **arraySize** parameter to 0 to get the size of all the arrays in the **actualArraySize** parameter.|
|*Output*|||
|Name|Type|Description|
|Reference Powers|float32[]|Returns the array of reference powers. This value is expressed in dBm.|
|measuredAMToPM|float32[]|Returns the polynomial fit phase distortion values corresponding to the reference powers. This value is expressed in degrees. |
|curveFitAMToPM|float32[]|Returns the phase distortion values corresponding to the reference powers. This value is expressed in degrees.|
|actualArraySize|int32\*|Returns the actual size of the array, if you pass NULL to all output array parameters, and set the **arraySize** parameter to 0.|
## **Return Value**

|Name|Type|Description|
| :- | :- | :- |
|status|int32|Returns the status code of this operation. The status code either indicates success or describes an error or warning condition. Examine the status code from each call to an RFmx function to determine if an error has occurred.<br><br>To obtain a text description of the status code and additional information about the error condition, call the RFmxSpecAn_GetError) function.<br><br>The general meaning of the status code is as follows:|

|**Value**|**Meaning**|
| :-: | :-: |
|0|Success|
|Positive Values|Warnings|
|Negative Values|Errors|

||||
| :- | :- | :- |
||||

# **RFmxSpecAn\_AMPMFetchProcessedReferenceWaveform**
int32 \_\_stdcall RFmxSpecAn\_AMPMFetchProcessedReferenceWaveform (niRFmxInstrHandle instrumentHandle, char selectorString[], float64 timeout, float64\* x0, float64\* dx, NIComplexSingle processedReferenceWaveform[], int32 arraySize, int32\* actualArraySize); 
## **Purpose**
Fetches the segment of the reference waveform used to perform the AMPM measurement.
## **Parameters**

|*Input*|||
| :- | :- | :- |
|Name|Type|Description|
|instrumentHandle|niRFmxInstrHandle|Identifies the RFmx session. You can obtain this parameter from the RFmxSpecAn_Initialize) function.|
|selectorString|char[]|Comprises the signal name and result name. If you do not specify the signal name, the default signal instance is used. Example:<br><br>""<br><br>"signal::sig1"<br><br>"result::r1"<br><br>"signal::sig1/result::r1"<br><br>You can use the RFmxSpecAn_BuildSignalString )function to build the selector string).|
|timeout|float64|Specifies the timeout, in seconds, for fetching the specified measurement. Set this value to an appropriate time, longer than expected for fetching the measurement. A value of -1 specifies that the function waits until the measurement is complete.|
|arraySize|int32|Specifies the size of the array. Set the **arraySize** parameter to 0 to get the size of all the arrays in the **actualArraySize** parameter.|
|*Output*|||
|Name|Type|Description|
|x0|float64\*|Returns the start time, in seconds|
|dx|float64\*|Returns the sample duration, in seconds.|
|processedReferenceWaveform|NIComplexSingle[]|Returns the complex baseband samples, in volts.|
|actualArraySize|int32\*|Returns the actual size of the array, if you pass NULL to all output array parameters, and set the **arraySize** parameter to 0.|
## **Return Value**

|Name|Type|Description|
| :- | :- | :- |
|status|int32|Returns the status code of this operation. The status code either indicates success or describes an error or warning condition. Examine the status code from each call to an RFmx function to determine if an error has occurred.<br><br>To obtain a text description of the status code and additional information about the error condition, call the RFmxSpecAn_GetError) function.<br><br>The general meaning of the status code is as follows:|

|**Value**|**Meaning**|
| :-: | :-: |
|0|Success|
|Positive Values|Warnings|
|Negative Values|Errors|

||||
| :- | :- | :- |
||||

# **RFmxSpecAn\_AMPMFetchProcessedReferenceWaveformSplit**
int32 \_\_stdcall RFmxSpecAn\_AMPMFetchProcessedReferenceWaveformSplit (niRFmxInstrHandle instrumentHandle, char selectorString[], float64 timeout, float64\* x0, float64\* dx, float32 I[], float32 Q[], int32 arraySize, int32\* actualArraySize);
## **Purpose**
Fetches the segment of the reference waveform used to perform the AMPM measurement.
## **Parameters**

|*Input*|||
| :- | :- | :- |
|Name|Type|Description|
|instrumentHandle|niRFmxInstrHandle|Identifies the RFmx session. You can obtain this parameter from the RFmxSpecAn_Initialize) function.|
|selectorString|char[]|Specifies a selector string) comprising of the signal name and result name. If you do not specify the signal name, the default signal instance is used. If you do not specify the result name, the default result instance is used. <br>Example:<br>""<br>"signal::sig1"<br>"result::r1"<br>"signal::sig1/result::r1"<br>You can use the RFmxSpecAn_BuildSignalString) function to build the selector string.|
|timeout|float64|Specifies the timeout, in seconds, for fetching the specified measurement. Set this value to an appropriate time, longer than expected for fetching the measurement. A value of -1 specifies that the function waits until the measurement is complete.|
|arraySize|int32|Specifies the size of I and Q array. Set the **arraySize** parameter to 0 to get the size of all the arrays in the **actualArraySize** parameter.|
|*Output*|||
|Name|Type|Description|
|x0|float64\*|Returns the start time, in seconds.|
|dx|float64\*|Returns the sample duration, in seconds.|
|I|float32[]|Returns the real part of complex baseband samples, in volts.|
|Q|float32[]|Returns the imaginary part of complex baseband samples, in volts.|
|actualArraySize|int32\*|Returns the actual size of the array, if you pass NULL to all output array parameters, and set the **arraySize** parameter to 0.|
## **Return Value**

|Name|Type|Description|
| :- | :- | :- |

# **RFmxSpecAn\_AMPMFetchProcessedMeanAcquiredWaveform**
int32 \_\_stdcall RFmxSpecAn\_AMPMFetchProcessedMeanAcquiredWaveform (niRFmxInstrHandle instrumentHandle, char selectorString[], float64 timeout, float64\* x0, float64\* dx, NIComplexSingle processedMeanAcquiredWaveform[], int32 arraySize, int32\* actualArraySize); 
## **Purpose**
Fetches the averaged acquired waveform, corrected for frequency, phase and DC offsets, used to perform the AMPM measurement.
## **Parameters**

|*Input*|||
| :- | :- | :- |
|Name|Type|Description|
|instrumentHandle|niRFmxInstrHandle|Identifies the RFmx session. You can obtain this parameter from the RFmxSpecAn_Initialize) function.|
|selectorString|char[]|Comprises the signal name and result name. If you do not specify the signal name, the default signal instance is used. Example:<br><br>""<br><br>"signal::sig1"<br><br>"result::r1"<br><br>"signal::sig1/result::r1"<br><br>You can use the RFmxSpecAn_BuildSignalString )function to build the selector string).|
|timeout|float64|Specifies the timeout, in seconds, for fetching the specified measurement. Set this value to an appropriate time, longer than expected for fetching the measurement. A value of -1 specifies that the function waits until the measurement is complete.|
|arraySize|int32|Specifies the size of the array. Set the **arraySize** parameter to 0 to get the size of all the arrays in the **actualArraySize** parameter.|
|*Output*|||
|Name|Type|Description|
|x0|float64\*|Returns the start time, in seconds.|
|dx|float64\*|Returns the sample duration, in seconds.|
|processedMeanAcquiredWaveform|NIComplexSingle[]|Returns the complex baseband samples, in volts. |
|actualArraySize|int32\*|Returns the actual size of the array, if you pass NULL to all output array parameters, and set the **arraySize** parameter to 0.|
## **Return Value**

|Name|Type|Description|
| :- | :- | :- |
|status|int32|Returns the status code of this operation. The status code either indicates success or describes an error or warning condition. Examine the status code from each call to an RFmx function to determine if an error has occurred.<br><br>To obtain a text description of the status code and additional information about the error condition, call the RFmxSpecAn_GetError) function.<br><br>The general meaning of the status code is as follows:|

|**Value**|**Meaning**|
| :-: | :-: |
|0|Success|
|Positive Values|Warnings|
|Negative Values|Errors|

||||
| :- | :- | :- |
||||

# **RFmxSpecAn\_AMPMFetchProcessedMeanAcquiredWaveformSplit**
int32 \_\_stdcall RFmxSpecAn\_AMPMFetchProcessedMeanAcquiredWaveformSplit (niRFmxInstrHandle instrumentHandle, char selectorString[], float64 timeout, float64\* x0, float64\* dx, float32 I[], float32 Q[], int32 arraySize, int32\* actualArraySize);
## **Purpose**
Fetches the averaged acquired waveform, corrected for frequency, phase and DC offsets, used to perform the AMPM measurement.
## **Parameters**

|*Input*|||
| :- | :- | :- |
|Name|Type|Description|
|instrumentHandle|niRFmxInstrHandle|Identifies the RFmx session. You can obtain this parameter from the RFmxSpecAn_Initialize) function.|
|selectorString|char[]|Specifies a selector string) comprising of the signal name and result name. If you do not specify the signal name, the default signal instance is used. If you do not specify the result name, the default result instance is used. <br>Example:<br>""<br>"signal::sig1"<br>"result::r1"<br>"signal::sig1/result::r1"<br>You can use the RFmxSpecAn_BuildSignalString) function to build the selector string.|
|timeout|float64|Specifies the timeout, in seconds, for fetching the specified measurement. Set this value to an appropriate time, longer than expected for fetching the measurement. A value of -1 specifies that the function waits until the measurement is complete.|
|arraySize|int32|Specifies the size of I and Q array. Set the **arraySize** parameter to 0 to get the size of all the arrays in the **actualArraySize** parameter.|
|*Output*|||
|Name|Type|Description|
|x0|float64\*|Returns the start time, in seconds.|
|dx|float64\*|Returns the sample duration, in seconds.|
|I|float32[]|Returns the real part of complex baseband samples, in volts.|
|Q|float32[]|Returns the imaginary part of complex baseband samples, in volts.|
|actualArraySize|int32\*|Returns the actual size of the array, if you pass NULL to all output array parameters, and set the **arraySize** parameter to 0.|
## **Return Value**

|Name|Type|Description|
| :- | :- | :- |

# **RFmxSpecAn\_AMPMFetchCompressionPoints**
int32 \_\_stdcall RFmxSpecAn\_AMPMFetchCompressionPoints( niRFmxInstrHandle instrumentHandle, char selectorString[], float64 timeout, float64 inputCompressionPoint[], float64 outputCompressionPoint[], int32 arraySize, int32\* actualArraySize ); 
## **Purpose**
Fetches the coefficients of the polynomials that approximate the AM-to-AM and AM-to-PM responses of the device under test (DUT). 
## **Parameters**

|*Input*|||
| :- | :- | :- |
|Name|Type|Description|
|instrumentHandle|niRFmxInstrHandle|Identifies the RFmx session. You can obtain this parameter from the RFmxSpecAn_Initialize) function.|
|selectorString|char[]|Comprises the signal name. If you do not specify the signal name, the default signal instance is used.<br><br>Example:<br><br>""<br><br>"signal::sig1"<br><br>You can use the RFmxSpecAn_BuildSignalString) function to build the selector string).|
|timeout|float64|Specifies the timeout, in seconds, for fetching the specified measurement. Set this value to an appropriate time, longer than expected for fetching the measurement. A value of -1 specifies that the function waits until the measurement is complete.|
|arraySize|int32|Specifies the size of the array. Set the **arraySize** parameter to 0 to get the size of all the arrays in the **actualArraySize** parameter.|
|*Output*|||
|Name|Type|Description|
|inputCompressionPoint|float64[]|Returns the theoretical input power at which the device gain drops by the compression level, specified by the **Compression Point Level** parameter, from its mean linear gain. This value is expressed in dBm.|
|outputCompressionPoint|float64[]|Returns the theoretical output power at which device gain drops by the compression level, specified by the **Compression Point Level** parameter, from its mean linear gain. This value is expressed in dBm. |
|actualArraySize|int32\*|Returns the actual size of the array, if you pass NULL to all output array parameters, and set the **arraySize** parameter to 0.|
## **Return Value**

|Name|Type|Description|
| :- | :- | :- |
|status|int32|Returns the status code of this operation. The status code either indicates success or describes an error or warning condition. Examine the status code from each call to an RFmx function to determine if an error has occurred.<br><br>To obtain a text description of the status code and additional information about the error condition, call the RFmxSpecAn_GetError) function.<br><br>The general meaning of the status code is as follows:|

|**Value**|**Meaning**|
| :-: | :-: |
|0|Success|
|Positive Values|Warnings|
|Negative Values|Errors|

||||
| :- | :- | :- |
||||

# **RFmxSpecAn\_AMPMFetchRelativePowerTrace**
int32 \_\_stdcall RFmxSpecAn\_AMPMFetchRelativePowerTrace (niRFmxInstrHandle instrumentHandle, char selectorString[], float64 timeout, float64\* x0, float64\* dx, float32 relativePower[], int32 arraySize, int32\* actualArraySize); 
## **Purpose**
Fetches the power of the processed mean acquired waveform relative to the processed reference waveform.
## **Parameters**

|*Input*|||
| :- | :- | :- |
|Name|Type|Description|
|instrumentHandle|niRFmxInstrHandle|Identifies the RFmx session. You can obtain this parameter from the RFmxSpecAn_Initialize) function.|
|selectorString|char[]|Comprises the signal name and result name. If you do not specify the signal name, the default signal instance is used. Example:<br><br>""<br><br>"signal::sig1"<br><br>"result::r1"<br><br>"signal::sig1/result::r1"<br><br>You can use the RFmxSpecAn_BuildSignalString )function to build the selector string).|
|timeout|float64|Specifies the timeout, in seconds, for fetching the specified measurement. Set this value to an appropriate time, longer than expected for fetching the measurement. A value of -1 specifies that the function waits until the measurement is complete.|
|arraySize|int32|Specifies the size of the array. Set the **arraySize** parameter to 0 to get the size of all the arrays in the **actualArraySize** parameter.|
|*Output*|||
|Name|Type|Description|
|x0|float64\*|Returns the start time, in seconds.|
|dx|float64\*|Returns the sample duration, in seconds.|
|relativePhase|float32[]|Returns the relative power trace values. |
|actualArraySize|int32\*|Returns the actual size of the array, if you pass NULL to all output array parameters, and set the **arraySize** parameter to 0.|
## **Return Value**

|Name|Type|Description|
| :- | :- | :- |
|status|int32|Returns the status code of this operation. The status code either indicates success or describes an error or warning condition. Examine the status code from each call to an RFmx function to determine if an error has occurred.<br><br>To obtain a text description of the status code and additional information about the error condition, call the RFmxSpecAn_GetError) function.<br><br>The general meaning of the status code is as follows:|

|**Value**|**Meaning**|
| :-: | :-: |
|0|Success|
|Positive Values|Warnings|
|Negative Values|Errors|

||||
| :- | :- | :- |
||||

# **RFmxSpecAn\_AMPMFetchRelativePhaseTrace**
int32 \_\_stdcall RFmxSpecAn\_AMPMFetchRelativePhaseTrace (niRFmxInstrHandle instrumentHandle, char selectorString[], float64 timeout, float64\* x0, float64\* dx, float32 relativePhase[], int32 arraySize, int32\* actualArraySize); 
## **Purpose**
Fetches the phase of the processed mean acquired waveform relative to the processed reference waveform.
## **Parameters**

|*Input*|||
| :- | :- | :- |
|Name|Type|Description|
|instrumentHandle|niRFmxInstrHandle|Identifies the RFmx session. You can obtain this parameter from the RFmxSpecAn_Initialize) function.|
|selectorString|char[]|Comprises the signal name and result name. If you do not specify the signal name, the default signal instance is used. Example:<br><br>""<br><br>"signal::sig1"<br><br>"result::r1"<br><br>"signal::sig1/result::r1"<br><br>You can use the RFmxSpecAn_BuildSignalString )function to build the selector string).|
|timeout|float64|Specifies the timeout, in seconds, for fetching the specified measurement. Set this value to an appropriate time, longer than expected for fetching the measurement. A value of -1 specifies that the function waits until the measurement is complete.|
|arraySize|int32|Specifies the size of the array. Set the **arraySize** parameter to 0 to get the size of all the arrays in the **actualArraySize** parameter.|
|*Output*|||
|Name|Type|Description|
|x0|float64\*|Returns the start time, in seconds.|
|dx|float64\*|Returns the sample duration, in seconds.|
|relativePhase|float32[]|Returns the relative phase trace values. |
|actualArraySize|int32\*|Returns the actual size of the array, if you pass NULL to all output array parameters, and set the **arraySize** parameter to 0.|
## **Return Value**

|Name|Type|Description|
| :- | :- | :- |
|status|int32|Returns the status code of this operation. The status code either indicates success or describes an error or warning condition. Examine the status code from each call to an RFmx function to determine if an error has occurred.<br><br>To obtain a text description of the status code and additional information about the error condition, call the RFmxSpecAn_GetError) function.<br><br>The general meaning of the status code is as follows:|

|**Value**|**Meaning**|
| :-: | :-: |
|0|Success|
|Positive Values|Warnings|
|Negative Values|Errors|

||||
| :- | :- | :- |
||||

# Dpd Fetch

# **RFmxSpecAn\_DPDFetchAverageGain**
int32 \_\_stdcall RFmxSpecAn\_DPDFetchAverageGain (niRFmxInstrHandle instrumentHandle, char selectorString[], float64 timeout, float64\* averageGain); 
## **Purpose**
Fetches the average gain, in dB, of the device under test (DUT) for the DPD measurement.
## **Parameters**

|*Input*|||
| :- | :- | :- |
|Name|Type|Description|
|instrumentHandle|niRFmxInstrHandle|Identifies the RFmx session. You can obtain this parameter from the RFmxSpecAn_Initialize) function.|
|selectorString|char[]|Comprises the signal name and result name. If you do not specify the signal name, the default signal instance is used. Example:<br><br>""<br><br>"signal::sig1"<br><br>"result::r1"<br><br>"signal::sig1/result::r1"<br><br>You can use the RFmxSpecAn_BuildSignalString )function to build the selector string).|
|timeout|float64|Specifies the timeout, in seconds, for fetching the specified measurement. Set this value to an appropriate time, longer than expected for fetching the measurement. A value of -1 specifies that the function waits until the measurement is complete.|
|*Output*|||
|Name|Type|Description|
|averageGain|float64\*|Returns the average gain, in dB, of the device under test.|
## **Return Value**

|Name|Type|Description|
| :- | :- | :- |
|status|int32|Returns the status code of this operation. The status code either indicates success or describes an error or warning condition. Examine the status code from each call to an RFmx function to determine if an error has occurred.<br><br>To obtain a text description of the status code and additional information about the error condition, call the RFmxSpecAn_GetError) function.<br><br>The general meaning of the status code is as follows:|

|**Value**|**Meaning**|
| :-: | :-: |
|0|Success|
|Positive Values|Warnings|
|Negative Values|Errors|

||||
| :- | :- | :- |
||||

# **RFmxSpecAn\_DPDFetchNMSE**
int32 \_\_stdcall RFmxSpecAn\_DPDFetchNMSE (niRFmxInstrHandle instrumentHandle, char selectorString[], float64 timeout, float64\* averageGain); 
## **Purpose**
Fetches the normalized mean-squared DPD modeling error.
## **Parameters**

|*Input*|||
| :- | :- | :- |
|Name|Type|Description|
|instrumentHandle|niRFmxInstrHandle|Identifies the RFmx session. You can obtain this parameter from the RFmxSpecAn_Initialize) function.|
|selectorString|char[]|Comprises the signal name and result name. If you do not specify the signal name, the default signal instance is used. Example:<br><br>""<br><br>"signal::sig1"<br><br>"result::r1"<br><br>"signal::sig1/result::r1"<br><br>You can use the RFmxSpecAn_BuildSignalString )function to build the selector string).|
|timeout|float64|Specifies the timeout, in seconds, for fetching the specified measurement. Set this value to an appropriate time, longer than expected for fetching the measurement. A value of -1 specifies that the function waits until the measurement is complete.|
|*Output*|||
|Name|Type|Description|
|NMSE|float64\*|Returns the normalized mean-squared DPD modeling error when you set the RFMXSPECAN_ATTR_DPD_NMSE_ENABLED) attribute to RFMXSPECAN\_VAL\_DPD\_NMSE\_ENABLED\_TRUE. This value is expressed in dB. |
## **Return Value**

|Name|Type|Description|
| :- | :- | :- |
|status|int32|Returns the status code of this operation. The status code either indicates success or describes an error or warning condition. Examine the status code from each call to an RFmx function to determine if an error has occurred.<br><br>To obtain a text description of the status code and additional information about the error condition, call the RFmxSpecAn_GetError) function.<br><br>The general meaning of the status code is as follows:|

|**Value**|**Meaning**|
| :-: | :-: |
|0|Success|
|Positive Values|Warnings|
|Negative Values|Errors|

||||
| :- | :- | :- |
||||

# **RFmxSpecAn\_DPDFetchLookupTable**
int32 \_\_stdcall RFmxSpecAn\_DPDFetchLookupTable (niRFmxInstrHandle instrumentHandle, char selectorString[], float64 timeout, float32 inputPowers[], NIComplexSingle complexGains[], int32 arraySize, int32\* actualArraySize); 
## **Purpose**
Fetches the predistortion lookup table when you set the RFMXSPECAN_ATTR_DPD_MODEL) attribute to RFMXSPECAN\_VAL\_DPD\_MODEL\_LOOKUP\_TABLE.
## **Parameters**

|*Input*|||
| :- | :- | :- |
|Name|Type|Description|
|instrumentHandle|niRFmxInstrHandle|Identifies the RFmx session. You can obtain this parameter from the RFmxSpecAn_Initialize) function.|
|selectorString|char[]|Comprises the signal name and result name. If you do not specify the signal name, the default signal instance is used. Example:<br><br>""<br><br>"signal::sig1"<br><br>"result::r1"<br><br>"signal::sig1/result::r1"<br><br>You can use the RFmxSpecAn_BuildSignalString )function to build the selector string).|
|timeout|float64|Specifies the timeout, in seconds, for fetching the specified measurement. Set this value to an appropriate time, longer than expected for fetching the measurement. A value of -1 specifies that the function waits until the measurement is complete.|
|arraySize|int32|Specifies the size of the array. Set the **arraySize** parameter to 0 to get the size of all the arrays in the **actualArraySize** parameter.|
|*Output*|||
|Name|Type|Description|
|inputPowers|float32[]|Returns the lookup table power levels, in dBm. |
|complexGains|NIComplexSingle[]|Returns the lookup table complex gain values, in dB, for magnitude and phase predistortion.|
|actualArraySize|int32\*|Returns the actual size of the array, if you pass NULL to all output array parameters, and set the **arraySize** parameter to 0.|
## **Return Value**

|Name|Type|Description|
| :- | :- | :- |
|status|int32|Returns the status code of this operation. The status code either indicates success or describes an error or warning condition. Examine the status code from each call to an RFmx function to determine if an error has occurred.<br><br>To obtain a text description of the status code and additional information about the error condition, call the RFmxSpecAn_GetError) function.<br><br>The general meaning of the status code is as follows:|

|**Value**|**Meaning**|
| :-: | :-: |
|0|Success|
|Positive Values|Warnings|
|Negative Values|Errors|

||||
| :- | :- | :- |
||||

# **RFmxSpecAn\_DPDFetchLookupTableSplit**
int32 \_\_stdcall RFmxSpecAn\_DPDFetchLookupTableSplit (niRFmxInstrHandle instrumentHandle, char selectorString[], float64 timeout, float32 inputPowers[], float32 I[], float32 Q[], int32 arraySize, int32\* actualArraySize);
## **Purpose**
Fetches the predistortion lookup table when RFMXSPECAN_ATTR_DPD_MODEL) attribute to RFMXSPECAN\_VAL\_DPD\_MODEL\_LOOKUP\_TABLE.
## **Parameters**

|*Input*|||
| :- | :- | :- |
|Name|Type|Description|
|instrumentHandle|niRFmxInstrHandle|Identifies the RFmx session. You can obtain this parameter from the RFmxSpecAn_Initialize) function.|
|selectorString|char[]|Specifies a selector string) comprising of the signal name and result name. If you do not specify the signal name, the default signal instance is used. If you do not specify the result name, the default result instance is used. <br>Example:<br>""<br>"signal::sig1"<br>"result::r1"<br>"signal::sig1/result::r1"<br>You can use the RFmxSpecAn_BuildSignalString) function to build the selector string.|
|timeout|float64|Specifies the timeout, in seconds, for fetching the specified measurement. Set this value to an appropriate time, longer than expected for fetching the measurement. A value of -1 specifies that the function waits until the measurement is complete.|
|arraySize|int32|Specifies the size of I and Q array. Set the **arraySize** parameter to 0 to get the size of all the arrays in the **actualArraySize** parameter.|
|*Output*|||
|Name|Type|Description|
|inputPowers|float32[]|Returns the lookup table power levels, in dBm. |
|I|float32[]|Returns the real part of the lookup table complex gain values, in dB, for magnitude and phase predistortion. |
|Q|float32[]|Returns the imaginary part of the lookup table complex gain values, in dB, for magnitude and phase predistortion. |
|actualArraySize|int32\*|Returns the actual size of the array, if you pass NULL to all output array parameters, and set the **arraySize** parameter to 0.|
## **Return Value**

|Name|Type|Description|
| :- | :- | :- |

# **RFmxSpecAn\_DPDFetchDPDPolynomial**
int32 \_\_stdcall RFmxSpecAn\_DPDFetchDPDPolynomial (niRFmxInstrHandle instrumentHandle, char selectorString[], float64 timeout, NIComplexSingle DPDPolynomial[], int32 arraySize, int32\* actualArraySize); 
## **Purpose**
Fetches the memory polynomial or generalized memory polynomial coefficients when you set the RFMXSPECAN_ATTR_DPD_MODEL) attribute to RFMXSPECAN\_VAL\_DPD\_MODEL\_MEMORY\_POLYNOMIAL or RFMXSPECAN\_VAL\_DPD\_MODEL\_GENERALIZED\_MEMORY\_POLYNOMIAL.
## **Parameters**

|*Input*|||
| :- | :- | :- |
|Name|Type|Description|
|instrumentHandle|niRFmxInstrHandle|Identifies the RFmx session. You can obtain this parameter from the RFmxSpecAn_Initialize) function.|
|selectorString|char[]|Comprises the signal name and result name. If you do not specify the signal name, the default signal instance is used. Example:<br><br>""<br><br>"signal::sig1"<br><br>"result::r1"<br><br>"signal::sig1/result::r1"<br><br>You can use the RFmxSpecAn_BuildSignalString )function to build the selector string).|
|timeout|float64|Specifies the timeout, in seconds, for fetching the specified measurement. Set this value to an appropriate time, longer than expected for fetching the measurement. A value of -1 specifies that the function waits until the measurement is complete.|
|arraySize|int32|Specifies the size of the array. Set the **arraySize** parameter to 0 to get the size of all the arrays in the **actualArraySize** parameter.|
|*Output*|||
|Name|Type|Description|
|DPDPolynomial|NIComplexSingle[]|Returns the memory polynomial or generalized memory polynomial coefficients when you set the RFMXSPECAN\_ATTR\_DPD\_MODEL attribute to RFMXSPECAN\_VAL\_DPD\_MODEL\_MEMORY\_POLYNOMIAL or RFMXSPECAN\_VAL\_DPD\_MODEL\_GENERALIZED\_MEMORY\_POLYNOMIAL. |
|actualArraySize|int32\*|Returns the actual size of the array, if you pass NULL to all output array parameters, and set the **arraySize** parameter to 0.|
## **Return Value**

|Name|Type|Description|
| :- | :- | :- |
|status|int32|Returns the status code of this operation. The status code either indicates success or describes an error or warning condition. Examine the status code from each call to an RFmx function to determine if an error has occurred.<br><br>To obtain a text description of the status code and additional information about the error condition, call the RFmxSpecAn_GetError) function.<br><br>The general meaning of the status code is as follows:|

|**Value**|**Meaning**|
| :-: | :-: |
|0|Success|
|Positive Values|Warnings|
|Negative Values|Errors|

||||
| :- | :- | :- |
||||

# **RFmxSpecAn\_DPDFetchDPDPolynomialSplit**
int32 \_\_stdcall RFmxSpecAn\_DPDFetchDPDPolynomialSplit (niRFmxInstrHandle instrumentHandle, char selectorString[], float64 timeout, float32 I[], float32 Q[], int32 arraySize, int32\* actualArraySize);
## **Purpose**
Fetches the memory polynomial or generalized memory polynomial coefficients when you set the RFMXSPECAN_ATTR_DPD_MODEL) attribute to RFMXSPECAN\_VAL\_DPD\_MODEL\_MEMORY\_POLYNOMIAL or RFMXSPECAN\_VAL\_DPD\_MODEL\_GENERALIZED\_MEMORY\_POLYNOMIAL.
## **Parameters**

|*Input*|||
| :- | :- | :- |
|Name|Type|Description|
|instrumentHandle|niRFmxInstrHandle|Identifies the RFmx session. You can obtain this parameter from the RFmxSpecAn_Initialize) function.|
|selectorString|char[]|Comprises the signal name and result name. If you do not specify the signal name, the default signal instance is used. Example:<br><br>""<br><br>"signal::sig1"<br><br>"result::r1"<br><br>"signal::sig1/result::r1"<br><br>You can use the RFmxSpecAn_BuildSignalString )function to build the selector string).|
|timeout|float64|Specifies the timeout, in seconds, for fetching the specified measurement. Set this value to an appropriate time, longer than expected for fetching the measurement. A value of -1 specifies that the function waits until the measurement is complete.|
|arraySize|int32|Specifies the size of the array. Set the **arraySize** parameter to 0 to get the size of all the arrays in the **actualArraySize** parameter.|
|*Output*|||
|Name|Type|Description|
|I|float32[]|Specifies an array of the real part of complex-valued time domain data. This array corresponds to the in-phase (I) data.|
|Q|float32[]|Specifies an array of the imaginary part of complex-valued time domain data. This array corresponds to the quadrature-phase (Q) data.|
|actualArraySize|int32\*|Returns the actual size of the array, if you pass NULL to all output array parameters, and set the **arraySize** parameter to 0.|
## **Return Value**

|Name|Type|Description|
| :- | :- | :- |

# **RFmxSpecAn\_DPDFetchProcessedReferenceWaveform**
int32 \_\_stdcall RFmxSpecAn\_DPDFetchProcessedReferenceWaveform (niRFmxInstrHandle instrumentHandle, char selectorString[], float64 timeout, float64\* x0, float64\* dx, NIComplexSingle processedReferenceWaveform[], int32 arraySize, int32\* actualArraySize); 
## **Purpose**
Fetches the segment of the reference waveform used to perform the DPD measurement.
## **Parameters**

|*Input*|||
| :- | :- | :- |
|Name|Type|Description|
|instrumentHandle|niRFmxInstrHandle|Identifies the RFmx session. You can obtain this parameter from the RFmxSpecAn_Initialize) function.|
|selectorString|char[]|Comprises the signal name and result name. If you do not specify the signal name, the default signal instance is used. Example:<br><br>""<br><br>"signal::sig1"<br><br>"result::r1"<br><br>"signal::sig1/result::r1"<br><br>You can use the RFmxSpecAn_BuildSignalString )function to build the selector string).|
|timeout|float64|Specifies the timeout, in seconds, for fetching the specified measurement. Set this value to an appropriate time, longer than expected for fetching the measurement. A value of -1 specifies that the function waits until the measurement is complete.|
|arraySize|int32|Specifies the size of the array. Set the **arraySize** parameter to 0 to get the size of all the arrays in the **actualArraySize** parameter.|
|*Output*|||
|Name|Type|Description|
|x0|float64\*|Returns the start time, in seconds.|
|dx|float64\*|Returns the sample duration, in seconds.|
|processedReferenceWaveform|NIComplexSingle[]|Returns the array of complex baseband samples, in voltage values. |
|actualArraySize|int32\*|Returns the actual size of the array, if you pass NULL to all output array parameters, and set the **arraySize** parameter to 0.|
## **Return Value**

|Name|Type|Description|
| :- | :- | :- |
|status|int32|Returns the status code of this operation. The status code either indicates success or describes an error or warning condition. Examine the status code from each call to an RFmx function to determine if an error has occurred.<br><br>To obtain a text description of the status code and additional information about the error condition, call the RFmxSpecAn_GetError) function.<br><br>The general meaning of the status code is as follows:|

|**Value**|**Meaning**|
| :-: | :-: |
|0|Success|
|Positive Values|Warnings|
|Negative Values|Errors|

||||
| :- | :- | :- |
||||

# **RFmxSpecAn\_DPDFetchProcessedReferenceWaveformSplit**
int32 \_\_stdcall RFmxSpecAn\_DPDFetchProcessedReferenceWaveformSplit (niRFmxInstrHandle instrumentHandle, char selectorString[], float64 timeout, float64\* x0, float64\* dx, float32 I[], float32 Q[], int32 arraySize, int32\* actualArraySize);
## **Purpose**
Fetches the segment of the reference waveform used to perform the DPD measurement.
## **Parameters**

|*Input*|||
| :- | :- | :- |
|Name|Type|Description|
|instrumentHandle|niRFmxInstrHandle|Identifies the RFmx session. You can obtain this parameter from the RFmxSpecAn_Initialize) function.|
|selectorString|char[]|Comprises the signal name and result name. If you do not specify the signal name, the default signal instance is used. Example:<br><br>""<br><br>"signal::sig1"<br><br>"result::r1"<br><br>"signal::sig1/result::r1"<br><br>You can use the RFmxSpecAn_BuildSignalString )function to build the selector string).|
|timeout|float64|Specifies the timeout, in seconds, for fetching the specified measurement. Set this value to an appropriate time, longer than expected for fetching the measurement. A value of -1 specifies that the function waits until the measurement is complete.|
|arraySize|int32|Specifies the size of I and Q array. Set the **arraySize** parameter to 0 to get the size of all the arrays in the **actualArraySize** parameter.|
|*Output*|||
|Name|Type|Description|
|x0|float64\*|Returns the start time, in seconds.|
|dx|float64\*|Returns the sample duration, in seconds.|
|I|float32[]|Returns the real part of complex baseband samples, in volts.|
|Q|float32[]|Returns the imaginary part of complex baseband samples, in volts.|
|actualArraySize|int32\*|Returns the actual size of the array, if you pass NULL to all output array parameters, and set the **arraySize** parameter to 0.|
## **Return Value**

|Name|Type|Description|
| :- | :- | :- |

# **RFmxSpecAn\_DPDFetchProcessedMeanAcquiredWaveform**
int32 \_\_stdcall RFmxSpecAn\_DPDFetchProcessedMeanAcquiredWaveform (niRFmxInstrHandle instrumentHandle, char selectorString[], float64 timeout, float64\* x0, float64\* dx, NIComplexSingle processedMeanAcquiredWaveform[], int32 arraySize, int32\* actualArraySize); 
## **Purpose**
Fetches the averaged acquired waveform, corrected for frequency, phase and DC offsets, used to perform the DPD measurement. 
## **Parameters**

|*Input*|||
| :- | :- | :- |
|Name|Type|Description|
|instrumentHandle|niRFmxInstrHandle|Identifies the RFmx session. You can obtain this parameter from the RFmxSpecAn_Initialize) function.|
|selectorString|char[]|Comprises the signal name and result name. If you do not specify the signal name, the default signal instance is used. Example:<br><br>""<br><br>"signal::sig1"<br><br>"result::r1"<br><br>"signal::sig1/result::r1"<br><br>You can use the RFmxSpecAn_BuildSignalString )function to build the selector string).|
|timeout|float64|Specifies the timeout, in seconds, for fetching the specified measurement. Set this value to an appropriate time, longer than expected for fetching the measurement. A value of -1 specifies that the function waits until the measurement is complete.|
|arraySize|int32|Specifies the size of the array. Set the **arraySize** parameter to 0 to get the size of all the arrays in the **actualArraySize** parameter.|
|*Output*|||
|Name|Type|Description|
|x0|float64\*|Returns the start time, in seconds.|
|dx|float64\*|Returns the sample duration, in seconds.|
|processedMeanAcquiredWaveform|NIComplexSingle[]|Returns the array of complex baseband samples, in voltage values.|
|actualArraySize|int32\*|Returns the actual size of the array, if you pass NULL to all output array parameters, and set the **arraySize** parameter to 0.|
## **Return Value**

|Name|Type|Description|
| :- | :- | :- |
|status|int32|Returns the status code of this operation. The status code either indicates success or describes an error or warning condition. Examine the status code from each call to an RFmx function to determine if an error has occurred.<br><br>To obtain a text description of the status code and additional information about the error condition, call the RFmxSpecAn_GetError) function.<br><br>The general meaning of the status code is as follows:|

|**Value**|**Meaning**|
| :-: | :-: |
|0|Success|
|Positive Values|Warnings|
|Negative Values|Errors|

||||
| :- | :- | :- |
||||

# **RFmxSpecAn\_DPDFetchProcessedMeanAcquiredWaveformSplit**
int32 \_\_stdcall RFmxSpecAn\_DPDFetchProcessedMeanAcquiredWaveformSplit (niRFmxInstrHandle instrumentHandle, char selectorString[], float64 timeout, float64\* x0, float64\* dx, float32 I[], float32 Q[], int32 arraySize, int32\* actualArraySize);
## **Purpose**
Fetches the averaged acquired waveform, corrected for frequency, phase and DC offsets, used to perform the DPD measurement. 
## **Parameters**

|*Input*|||
| :- | :- | :- |
|Name|Type|Description|
|instrumentHandle|niRFmxInstrHandle|Identifies the RFmx session. You can obtain this parameter from the RFmxSpecAn_Initialize) function.|
|selectorString|char[]|Specifies a selector string) comprising of the signal name and result name. If you do not specify the signal name, the default signal instance is used. If you do not specify the result name, the default result instance is used. <br>Example:<br>""<br>"signal::sig1"<br>"result::r1"<br>"signal::sig1/result::r1"<br>You can use the RFmxSpecAn_BuildSignalString) function to build the selector string.|
|timeout|float64|Specifies the timeout, in seconds, for fetching the specified measurement. Set this value to an appropriate time, longer than expected for fetching the measurement. A value of -1 specifies that the function waits until the measurement is complete.|
|arraySize|int32|Specifies the size of I and Q array. Set the **arraySize** parameter to 0 to get the size of all the arrays in the **actualArraySize** parameter.|
|*Output*|||
|Name|Type|Description|
|x0|float64\*|Returns the start time, in seconds.|
|dx|float64\*|Returns the sample duration, in seconds.|
|I|float32[]|Returns the real part of complex baseband samples, in volts.|
|Q|float32[]|Returns the imaginary part of complex baseband samples, in volts.|
|actualArraySize|int32\*|Returns the actual size of the array, if you pass NULL to all output array parameters, and set the **arraySize** parameter to 0.|
## **Return Value**

|Name|Type|Description|
| :- | :- | :- |

# **RFmxSpecAn\_DPDFetchApplyDPDPreCFRPAPR**
int32 \_\_stdcall RFmxSpecAn\_DPDFetchApplyDPDPreCFRPAPR(niRFmxInstrHandle instrumentHandle, char selectorString[], float64 timeout, float64\* preCFRPAPR); 
## **Purpose**
Fetches the PAPR of the pre-distorted waveform before CFR is applied to it.
## **Parameters**

|*Input*|||
| :- | :- | :- |
|Name|Type|Description|
|instrumentHandle|niRFmxInstrHandle|Identifies the RFmx session. You can obtain this parameter from the RFmxSpecAn_Initialize) function.|
|selectorString|char[]|Comprises the signal name. If you do not specify the signal name, the default signal instance is used.<br><br>Example:<br><br>""<br><br>"signal::sig1"<br><br>You can use the RFmxSpecAn_BuildSignalString) function to build the selector string).|
|timeout|float64|Specifies the timeout, in seconds, for fetching the specified measurement. Set this value to an appropriate time, longer than expected for fetching the measurement. A value of -1 specifies that the function waits until the measurement is complete.|
|*Output*|||
|Name|Type|Description|
|averageGain|float64\*|Returns the PAPR of the pre-distorted waveform before CFR is applied when you set the RFMXSPECAN_ATTR_DPD_APPLY_DPD_CFR_ENABLED) attribute to RFMXSPECAN\_VAL\_DPD\_APPLY\_DPD\_CFR\_ENABLED\_TRUE. This value is expressed in dB. When you set the RFMXSPECAN_ATTR_DPD_APPLY_DPD_CFR_ENABLED) attribute to RFMXSPECAN\_VAL\_DPD\_APPLY\_DPD\_CFR\_ENABLED\_FALSE and the the RFMXSPECAN_ATTR_DPD_MODEL) attribute to RFMXSPECAN\_VAL\_DPD\_MODEL\_LOOKUP\_TABLE, the PAPR of the pre-distorted waveform is returned. When you set the RFMXSPECAN_ATTR_DPD_APPLY_DPD_CFR_ENABLED) attribute to RFMXSPECAN\_VAL\_DPD\_APPLY\_DPD\_CFR\_ENABLED\_FALSE and the the RFMXSPECAN_ATTR_DPD_MODEL) attribute to RFMXSPECAN\_VAL\_DPD\_MODEL\_MEMORY\_POLYNOMIAL or RFMXSPECAN\_VAL\_DPD\_MODEL\_GENERALIZED\_MEMORY\_POLYNOMIAL, the PAPR of the clipped pre-distorted waveform is returned. The pre-distorted waveform is clipped such that its peak amplitude does not exceed the peak of the input waveform, scaled to DUT average input power, by 6 dB.|
## **Return Value**

|Name|Type|Description|
| :- | :- | :- |
|status|int32|Returns the status code of this operation. The status code either indicates success or describes an error or warning condition. Examine the status code from each call to an RFmx function to determine if an error has occurred.<br><br>To obtain a text description of the status code and additional information about the error condition, call the RFmxSpecAn_GetError) function.<br><br>The general meaning of the status code is as follows:|

|**Value**|**Meaning**|
| :-: | :-: |
|0|Success|
|Positive Values|Warnings|
|Negative Values|Errors|

||||
| :- | :- | :- |
||||

# IQ Fetch

# **RFmxSpecAn\_IQGetRecordsDone**
int32 \_\_stdcall RFmxSpecAn\_IQGetRecordsDone ( niRFmxInstrHandle instrumentHandle, char selectorString [], int32\* recordsDone); 
## **Purpose**
Fetches the number of records that RFmx has acquired. 
## **Parameters**

|*Input*|||
| :- | :- | :- |
|Name|Type|Description|
|instrumentHandle|niRFmxInstrHandle|Identifies the RFmx session. You can obtain this parameter from the RFmxSpecAn_Initialize) function.|
|selectorString|char[]|Comprises the signal name and result name. If you do not specify the signal name, the default signal instance is used. If you do not specify the result name, the default result instance is used. Example:<br><br>""<br><br>"signal::sig1"<br><br>"result::r1"<br><br>"signal::sig1/result::r1"<br><br>You can use the RFmxSpecAn_BuildSignalString )function to build the selector string).|
|*Output*|||
|Name|Type|Description|
|recordsDone|int32\*|Returns the number of records that RFmx has acquired. |
## **Return Value**

|Name|Type|Description|
| :- | :- | :- |
|status|int32|Returns the status code of this operation. The status code either indicates success or describes an error or warning condition. Examine the status code from each call to an RFmx function to determine if an error has occurred.<br><br>To obtain a text description of the status code and additional information about the error condition, call the RFmxSpecAn_GetError) function.<br><br>The general meaning of the status code is as follows:|

|**Value**|**Meaning**|
| :-: | :-: |
|0|Success|
|Positive Values|Warnings|
|Negative Values|Errors|

||||
| :- | :- | :- |
||||

# **RFmxSpecAn\_IQFetchData**
int32 \_\_stdcall RFmxSpecAn\_IQFetchData (niRFmxInstrHandle instrumentHandle, char selectorString[], float64 timeout, int32 recordToFetch, int64 samplesToRead, float64\* t0, float64\* dt, NIComplexSingle data[], int32 arraySize, int32\* actualArraySize); 
## **Purpose**
Fetches I/Q data from a single record in an acquisition. 

Use the following formula to calculate the array size to be allocated to the data array: 

*arraySize* = *ceil(Sample Rate (S/s)* \* *Acquisition Time (s))* + 10 

This formula gives you the array size to be allocated to fetch the data. The additional 10 samples given in the formula is to provide sufficient buffer to handle coercions in the hardware. Always use the returned actualArraySize parameter to know the exact number of samples in the data array. 
## **Parameters**

|*Input*|||
| :- | :- | :- |
|Name|Type|Description|
|instrumentHandle|niRFmxInstrHandle|Identifies the RFmx session. You can obtain this parameter from the RFmxSpecAn_Initialize) function.|
|selectorString|char[]|Comprises the signal name and result name. If you do not specify the signal name, the default signal instance is used. If you do not specify the result name, the default result instance is used. Example:<br><br>""<br><br>"signal::sig1"<br><br>"result::r1"<br><br>"signal::sig1/result::r1"<br><br>You can use the RFmxSpecAn_BuildSignalString )function to build the selector string).|
|timeout|float64|Specifies the timeout, in seconds, for fetching the specified measurement. Set this value to an appropriate time, longer than expected for fetching the measurement. A value of -1 specifies that the function waits until the measurement is complete.|
|recordToFetch|int32|Specifies the record to retrieve. Record numbers are zero-based.|
|samplesToRead|int64|Specifies the number of samples to fetch. A value of -1 specifies that RFmx fetches all samples.|
|arraySize|int32|Specifies the size of the **data** array.|
|*Output*|||
|Name|Type|Description|
|t0|float64\*|Returns the start time of the first sample. The timestamp corresponds to the difference, in seconds, between the first sample returned and the Reference Trigger location. |
|dt|float64\*|Returns the time interval between data points in the acquired signal. The I/Q data sample rate is the reciprocal of this value.|
|data|NIComplexSingle[]|Returns the complex-value time domain data array. The real and imaginary parts of this complex data array correspond to the in-phase (I) and quadrature-phase (Q) data, respectively. To calculate the instantaneous power of a sampled I/Q point, use the equation (I2 + Q2) / 2R, where R is the input impedance in ohms. For RFmx, R = 50 ohms. |
|actualArraySize|int32\*|Returns the actual size of the array, if you pass NULL to the **data** parameter and set the **arraySize** parameter to 0.|
## **Return Value**

|Name|Type|Description|
| :- | :- | :- |
|status|int32|Returns the status code of this operation. The status code either indicates success or describes an error or warning condition. Examine the status code from each call to an RFmx function to determine if an error has occurred.<br><br>To obtain a text description of the status code and additional information about the error condition, call the RFmxSpecAn_GetError) function.<br><br>The general meaning of the status code is as follows:|

|**Value**|**Meaning**|
| :-: | :-: |
|0|Success|
|Positive Values|Warnings|
|Negative Values|Errors|

||||
| :- | :- | :- |
||||

# **RFmxSpecAn\_IQFetchDataSplit**
int32 \_\_stdcall RFmxSpecAn\_IQFetchDataSplit (niRFmxInstrHandle instrumentHandle, char selectorString[], float64 timeout, int32 recordToFetch, int64 samplesToRead, float64\* t0, float64\* dt, float32 I[], float32 Q[], int32 arraySize, int32\* actualArraySize);
## **Purpose**
Fetches I and Q data from a single record in an acquisition.


Use the following formula to calculate the array size to be allocated to the data array: 

*arraySize* = *ceil(Sample Rate (S/s)* \* *Acquisition Time (s))* + 10 

This formula gives you the array size to be allocated to fetch the data. The additional 10 samples given in the formula is to provide sufficient buffer to handle coercions in the hardware. Always use the returned actualArraySize parameter to know the exact number of samples in the data array.
## **Parameters**

|*Input*|||
| :- | :- | :- |
|Name|Type|Description|
|instrumentHandle|niRFmxInstrHandle|Identifies the RFmx session. You can obtain this parameter from the RFmxSpecAn_Initialize) function.|
|selectorString|char[]|Comprises the signal name and result name. If you do not specify the signal name, the default signal instance is used. If you do not specify the result name, the default result instance is used. Example:<br><br>""<br><br>"signal::sig1"<br><br>"result::r1"<br><br>"signal::sig1/result::r1"<br><br>You can use the RFmxSpecAn_BuildSignalString )function to build the selector string).|
|timeout|float64|Specifies the timeout, in seconds, for fetching the specified measurement. Set this value to an appropriate time, longer than expected for fetching the measurement. A value of -1 specifies that the function waits until the measurement is complete.|
|recordToFetch|int32|Specifies the record to retrieve. Record numbers are zero-based.|
|samplesToRead|int64|Specifies the number of samples to fetch. A value of -1 specifies that RFmx fetches all samples.|
|arraySize|int32|Specifies the size of I and Q array. Set the **arraySize** parameter to 0 to get the size of all the arrays in the **actualArraySize** parameter.|
|*Output*|||
|Name|Type|Description|
|t0|float64\*|Returns the start time of the first sample. The timestamp corresponds to the difference, in seconds, between the first sample returned and the Reference Trigger location. |
|dt|float64\*|Returns the time interval between data points in the acquired signal. The I/Q data sample rate is the reciprocal of this value.|
|I|float32[]|Returns the real part of complex-value time domain data array.|
|Q|float32[]|Returns the imaginary part of complex-value time domain data array.|
|actualArraySize|int32\*|Returns the actual size of the array, if you pass NULL to all output array parameters, and set the **arraySize** parameter to 0.|
## **Return Value**

|Name|Type|Description|
| :- | :- | :- |

# Apply Dpd

# **RFmxSpecAn\_DPDCfgApplyDPDConfigurationInput**
int32 \_\_stdcall RFmxSpecAn\_DPDCfgApplyDPDConfigurationInput (niRFmxInstrHandle instrumentHandle, char selectorString[], int32 configurationInput); 
## **Purpose**
Configures the source of measurement settings for applying DPD.
## **Parameters**

|*Input*|||
| :- | :- | :- |
|Name|Type|Description|
|instrumentHandle|niRFmxInstrHandle|Identifies the RFmx session. You can obtain this parameter from the RFmxSpecAn_Initialize) function.|
|selectorString|char[]|Specifies a selector string) comprising of the signal name. If you do not specify the signal name, the default signal instance is used. <br>Example:<br>""<br>"signal::sig1"<br>You can use the RFmxSpecAn_BuildSignalString) function to build the selector string.|
|configurationInput|int32|Specifies the mode of configuring parameters for applying DPD.|

|RFMXSPECAN\_VAL\_DPD\_APPLY\_DPD\_CONFIGURATION\_INPUT\_MEASUREMENT (0)|Uses the computed DPD polynomial or lookup table for applying DPD on an input waveform using the same RFmx session handle. The configuration parameters for applying DPD such as the RFMXSPECAN_ATTR_DPD_DUT_AVERAGE_INPUT_POWER), RFMXSPECAN_ATTR_DPD_MODEL), RFMXSPECAN_ATTR_DPD_MEASUREMENT_SAMPLE_RATE), DPD polynomial, and lookup table are obtained from the DPD measurement configuration. |
| :- | :- |
|RFMXSPECAN\_VAL\_DPD\_APPLY\_DPD\_CONFIGURATION\_INPUT\_USER (1)|Applies DPD by using a computed DPD polynomial or lookup table on an input waveform. You must set the configuration parameters for applying DPD such as the RFMXSPECAN_ATTR_DPD_APPLY_DPD_USER_DUT_AVERAGE_INPUT_POWER), RFMXSPECAN_ATTR_DPD_APPLY_DPD_USER_DPD_MODEL), RFMXSPECAN_ATTR_DPD_APPLY_DPD_USER_MEASUREMENT_SAMPLE_RATE), DPD polynomial, and lookup table. |

||||
| :- | :- | :- |
## **Return Value**

|Name|Type|Description|
| :- | :- | :- |
|status|int32|Returns the status code of this operation. The status code either indicates success or describes an error or warning condition. Examine the status code from each call to an RFmx function to determine if an error has occurred.<br><br>To obtain a text description of the status code and additional information about the error condition, call the RFmxSpecAn_GetError) function.<br><br>The general meaning of the status code is as follows:|

|**Value**|**Meaning**|
| :-: | :-: |
|0|Success|
|Positive Values|Warnings|
|Negative Values|Errors|

||||
| :- | :- | :- |
||||

# **RFmxSpecAn\_DPDCfgApplyDPDLookupTableCorrectionType**
int32 \_\_stdcall RFmxSpecAn\_DPDCfgApplyDPDLookupTableCorrectionType (niRFmxInstrHandle instrumentHandle, char selectorString[], int32 LUTCorrectionType); 
## **Purpose**
Configures the predistortion type when you set the RFMXSPECAN_ATTR_DPD_MODEL) attribute to RFMXSPECAN\_VAL\_DPD\_MODEL\_LOOKUP\_TABLE.
## **Parameters**

|*Input*|||
| :- | :- | :- |
|Name|Type|Description|
|instrumentHandle|niRFmxInstrHandle|Identifies the RFmx session. You can obtain this parameter from the RFmxSpecAn_Initialize) function.|
|selectorString|char[]|Specifies a selector string) comprising of the signal name. If you do not specify the signal name, the default signal instance is used. <br>Example:<br>""<br>"signal::sig1"<br>You can use the RFmxSpecAn_BuildSignalString) function to build the selector string.|
|LUTCorrectionType|int32|Specifies the predistortion type when you set the RFMXSPECAN\_ATTR\_DPD\_MODEL attribute to RFMXSPECAN\_VAL\_DPD\_MODEL\_LOOKUP\_TABLE. |

|RFMXSPECAN\_VAL\_DPD\_APPLY\_DPD\_LOOKUP\_TABLE\_CORRECTION\_TYPE\_MAGNITUDE\_AND\_PHASE (0)|The measurement predistorts the magnitude and phase of the input waveform. |
| :- | :- |
|RFMXSPECAN\_VAL\_DPD\_APPLY\_DPD\_LOOKUP\_TABLE\_CORRECTION\_TYPE\_MAGNITUDE\_ONLY (1)|The measurement predistorts only the magnitude of the input waveform. |
|RFMXSPECAN\_VAL\_DPD\_APPLY\_DPD\_LOOKUP\_TABLE\_CORRECTION\_TYPE\_PHASE\_ONLY (2)|The measurement predistorts only the phase of the input waveform. |

||||
| :- | :- | :- |
## **Return Value**

|Name|Type|Description|
| :- | :- | :- |
|status|int32|Returns the status code of this operation. The status code either indicates success or describes an error or warning condition. Examine the status code from each call to an RFmx function to determine if an error has occurred.<br><br>To obtain a text description of the status code and additional information about the error condition, call the RFmxSpecAn_GetError) function.<br><br>The general meaning of the status code is as follows:|

|**Value**|**Meaning**|
| :-: | :-: |
|0|Success|
|Positive Values|Warnings|
|Negative Values|Errors|

||||
| :- | :- | :- |
||||

# **RFmxSpecAn\_DPDCfgApplyDPDMemoryModelCorrectionType**
int32 \_\_stdcall RFmxSpecAn\_DPDCfgApplyDPDMemoryModelCorrectionType (niRFmxInstrHandle instrumentHandle, char selectorString[], int32 memoryModelCorrectionType); 
## **Purpose**
Configures the predistortion type when you set the RFMXSPECAN_ATTR_DPD_MODEL) attribute to RFMXSPECAN\_VAL\_DPD\_MODEL\_MEMORY\_POLYNOMIAL or RFMXSPECAN\_VAL\_DPD\_MODEL\_GENERALIZED\_MEMORY\_POLYNOMIAL.
## **Parameters**

|*Input*|||
| :- | :- | :- |
|Name|Type|Description|
|instrumentHandle|niRFmxInstrHandle|Identifies the RFmx session. You can obtain this parameter from the RFmxSpecAn_Initialize) function.|
|selectorString|char[]|Specifies a selector string) comprising of the signal name. If you do not specify the signal name, the default signal instance is used. <br>Example:<br>""<br>"signal::sig1"<br>You can use the RFmxSpecAn_BuildSignalString) function to build the selector string.|
|memoryModelCorrectionType|int32|Specifies the predistortion type when you set the RFMXSPECAN\_ATTR\_DPD\_MODEL attribute to RFMXSPECAN\_VAL\_DPD\_MODEL\_MEMORY\_POLYNOMIAL or RFMXSPECAN\_VAL\_DPD\_MODEL\_GENERALIZED\_MEMORY\_POLYNOMIAL. |

|RFMXSPECAN\_VAL\_DPD\_APPLY\_DPD\_MEMORY\_MODEL\_CORRECTION\_TYPE\_MAGNITUDE\_AND\_PHASE (0)|The measurement predistorts the magnitude and phase of the input waveform. |
| :- | :- |
|RFMXSPECAN\_VAL\_DPD\_APPLY\_DPD\_MEMORY\_MODEL\_CORRECTION\_TYPE\_MAGNITUDE\_ONLY (1)|The measurement predistorts only the magnitude of the input waveform. |
|RFMXSPECAN\_VAL\_DPD\_APPLY\_DPD\_MEMORY\_MODEL\_CORRECTION\_TYPE\_PHASE\_ONLY (2)|The measurement predistorts only the phase of the input waveform. |

||||
| :- | :- | :- |
## **Return Value**

|Name|Type|Description|
| :- | :- | :- |
|status|int32|Returns the status code of this operation. The status code either indicates success or describes an error or warning condition. Examine the status code from each call to an RFmx function to determine if an error has occurred.<br><br>To obtain a text description of the status code and additional information about the error condition, call the RFmxSpecAn_GetError) function.<br><br>The general meaning of the status code is as follows:|

|**Value**|**Meaning**|
| :-: | :-: |
|0|Success|
|Positive Values|Warnings|
|Negative Values|Errors|

||||
| :- | :- | :- |
||||

# **RFmxSpecAn\_DPDApplyDigitalPredistortion**
int32 \_\_stdcall RFmxSpecAn\_DPDApplyDigitalPredistortion (niRFmxInstrHandle instrumentHandle, char selectorString[], float64 x0In, float64 dxIn, NIComplexSingle waveformIn[], int32 arraySizeIn, int32 idleDurationPresent, float64 measurementTimeout, float64\* x0Out, float64\* dxOut, NIComplexSingle waveformOut[], int32 arraySizeOut, int32\* actualArraySize, float64\* PAPR, float64\* powerOffset);
## **Purpose**
Scales the input waveform to the DUT average input power and then predistorts the waveform using the DPD polynomial or the lookup table. To scale the waveform correctly, specify whether the idle duration is present in the waveform.

The maximum size of **waveformOut** array is given by the following equation:

maxOutputSize = MeasurementSampleRate \* dxIn \* arraySizeIn

where

dxIn is the sample duration of the input waveform, in seconds

arraySizeIn is size of the **waveformIn** array

MeasurementSampleRate is determined as described in the following table.

|**Value**|**Condition**|
| :- | :- |
|1/sample duration of the reference waveform. **Note:** Reference waveform is the waveform used to compute DPD factors.|When you set the RFMXSPECAN\_ATTR\_DPD\_APPLY\_DPD\_CONFIGURATION\_INPUT attribute to RFMXSPECAN\_VAL\_DPD\_APPLY\_DPD\_CONFIGURATION\_INPUT\_MEASUREMENT and set the RFMXSPECAN\_ATTR\_DPD\_MEASUREMENT\_SAMPLE\_RATE\_MODE attribute to RFMXSPECAN\_VAL\_DPD\_MEASUREMENT\_SAMPLE\_RATE\_MODE\_REFERENCE\_WAVEFORM |
|RFMXSPECAN\_ATTR\_DPD\_MEASUREMENT\_SAMPLE\_RATE|When you set the RFMXSPECAN\_ATTR\_DPD\_APPLY\_DPD\_CONFIGURATION\_INPUT attribute to RFMXSPECAN\_VAL\_DPD\_APPLY\_DPD\_CONFIGURATION\_INPUT\_MEASUREMENT and set the RFMXSPECAN\_ATTR\_DPD\_MEASUREMENT\_SAMPLE\_RATE\_MODE attribute to RFMXSPECAN\_VAL\_DPD\_MEASUREMENT\_SAMPLE\_RATE\_MODE\_USER |
|RFMXSPECAN\_ATTR\_DPD\_APPLY\_DPD\_USER\_MEASUREMENT\_SAMPLE\_RATE|When you set the RFMXSPECAN\_ATTR\_DPD\_APPLY\_DPD\_CONFIGURATION\_INPUT attribute to RFMXSPECAN\_VAL\_DPD\_APPLY\_DPD\_CONFIGURATION\_INPUT\_USER |
## **Parameters**

|*Input*|||
| :- | :- | :- |
|Name|Type|Description|
|instrumentHandle|niRFmxInstrHandle|Identifies the RFmx session. You can obtain this parameter from the RFmxSpecAn_Initialize) function.|
|selectorString|char[]|Comprises the signal name and result name. If you do not specify the signal name, the default signal instance is used. If you do not specify the result name, the default result instance is used. <br>Example:<br>""<br>"signal::sig1"<br>"result::r1"<br>"signal::sig1/result::r1"<br>You can use the RFmxSpecAn_BuildSignalString) function to build the selector string.|
|x0In|float64|Specifies the start time, in seconds.|
|dxIn|float64|Specifies the sample duration, in seconds.|
|waveformIn|NIComplexSingle[]|Specifies the complex baseband samples, in volts.|
|arraySizeIn|int32|Specifies the size of the array. Set the **arraySize** parameter to 0 to get the size of all the arrays in the **actualArraySize** parameter.|
|idleDurationPresent|int32|Specifies whether the waveform contains an idle duration.|

|RFMXSPECAN\_VAL\_DPD\_APPLY\_DPD\_IDLE\_DURATION\_PRESENT\_FALSE (0)|The waveform does not contain an idle duration.|
| :- | :- |
|RFMXSPECAN\_VAL\_DPD\_APPLY\_DPD\_IDLE\_DURATION\_PRESENT\_TRUE (1)|The waveform contains an idle duration.|

||||
| :- | :- | :- |
|measurementTimeout|float64|Specifies the timeout, in seconds, for fetching the specified measurement. Set this value to an appropriate time, longer than expected for fetching the measurement. A value of -1 specifies that the function waits until the measurement is complete. |
|waveformOut|NIComplexSingle[]|Returns the complex baseband samples, in volts.|
|arraySizeOut|int32|Specifies the size of the array. Set the **arraySize** parameter to 0 to get the size of all the arrays in the **actualArraySize** parameter.|
|*Output*|||
|Name|Type|Description|
|x0Out|float64\*|Returns the start time, in seconds.|
|dxOut|float64\*|Returns the sample duration, in seconds.|
|actualArraySize|int32\*|Returns the actual size of the array, if you pass NULL to all output array parameters, and set the **arraySize** parameter to 0.|
|PAPR|float64\*|Returns the peak-to-average power ratio of the waveform obtained after applying digital predistortion. This value is expressed in dB. |
|powerOffset|float64\*|Returns the change in the average power in the waveform due to applying digital predistion. This value is expressed in dB.|
## **Return Value**

|Name|Type|Description|
| :- | :- | :- |
|status|int32|Returns the status code of this operation. The status code either indicates success or describes an error or warning condition. Examine the status code from each call to an RFmx function to determine if an error has occurred.<br><br>To obtain a text description of the status code and additional information about the error condition, call the RFmxSpecAn_GetError) function.<br><br>The general meaning of the status code is as follows:|

|**Value**|**Meaning**|
| :-: | :-: |
|0|Success|
|Positive Values|Warnings|
|Negative Values|Errors|

||||
| :- | :- | :- |
||||

# **RFmxSpecAn\_DPDApplyDigitalPredistortionSplit**
int32 \_\_stdcall RFmxSpecAn\_DPDApplyDigitalPredistortionSplit (niRFmxInstrHandle instrumentHandle, char selectorString[], float64 x0In, float64 dxIn, float32 waveformInI[], float32 waveformInQ[], int32 arraySizeIn, int32 idleDurationPresent, float64 measurementTimeout, float64\* x0Out, float64\* dxOut, float32 waveformOutI[], float32 waveformOutQ[], int32 arraySizeOut, int32\* actualArraySize, float64\* PAPR, float64\* powerOffset);
## **Purpose**
Scales the input waveform to the DUT average input power and then predistorts the waveform using the DPD polynomial or the lookup table. To scale the waveform correctly, specify whether the idle duration is present in the waveform.

The maximum size of **waveformOut** array is given by the following equation:

maxOutputSize = MeasurementSampleRate \* dxIn \* arraySizeIn

where

dxIn is the sample duration of the input waveform, in seconds

arraySizeIn is size of the **waveformIn** array

MeasurementSampleRate is determined as described in the following table.

|**Value**|**Condition**|
| :- | :- |
|1/sample duration of the reference waveform. **Note:** Reference waveform is the waveform used to compute DPD factors.|When you set the RFMXSPECAN\_ATTR\_DPD\_APPLY\_DPD\_CONFIGURATION\_INPUT attribute to RFMXSPECAN\_VAL\_DPD\_APPLY\_DPD\_CONFIGURATION\_INPUT\_MEASUREMENT and set the RFMXSPECAN\_ATTR\_DPD\_MEASUREMENT\_SAMPLE\_RATE\_MODE attribute to RFMXSPECAN\_VAL\_DPD\_MEASUREMENT\_SAMPLE\_RATE\_MODE\_REFERENCE\_WAVEFORM |
|RFMXSPECAN\_ATTR\_DPD\_MEASUREMENT\_SAMPLE\_RATE|When you set the RFMXSPECAN\_ATTR\_DPD\_APPLY\_DPD\_CONFIGURATION\_INPUT attribute to RFMXSPECAN\_VAL\_DPD\_APPLY\_DPD\_CONFIGURATION\_INPUT\_MEASUREMENT and set the RFMXSPECAN\_ATTR\_DPD\_MEASUREMENT\_SAMPLE\_RATE\_MODE attribute to RFMXSPECAN\_VAL\_DPD\_MEASUREMENT\_SAMPLE\_RATE\_MODE\_USER |
|RFMXSPECAN\_ATTR\_DPD\_APPLY\_DPD\_USER\_MEASUREMENT\_SAMPLE\_RATE|When you set the RFMXSPECAN\_ATTR\_DPD\_APPLY\_DPD\_CONFIGURATION\_INPUT attribute to RFMXSPECAN\_VAL\_DPD\_APPLY\_DPD\_CONFIGURATION\_INPUT\_USER |
## **Parameters**

|*Input*|||
| :- | :- | :- |
|Name|Type|Description|
|instrumentHandle|niRFmxInstrHandle|Identifies the RFmx session. You can obtain this parameter from the RFmxSpecAn_Initialize) function.|
|selectorString|char[]|Comprises the signal name and result name. If you do not specify the signal name, the default signal instance is used. If you do not specify the result name, the default result instance is used. <br>Example:<br>""<br>"signal::sig1"<br>"result::r1"<br>"signal::sig1/result::r1"<br>You can use the RFmxSpecAn_BuildSignalString) function to build the selector string.|
|x0In|float64|Specifies the start time, in seconds.|
|dxIn|float64|Specifies the sample duration, in seconds.|
|waveformInI|float32[]|Specifies the real part of complex baseband samples, in volts.|
|waveformInQ|float32[]|Specifies the imaginary part of complex baseband samples, in volts.|
|arraySizeIn|int32|Specifies the size of WaveformInI and WaveformInQ array. Set the **arraySize** parameter to 0 to get the size of all the arrays in the **actualArraySize** parameter.|
|idleDurationPresent|int32|Specifies whether the waveform contains an idle duration.|

|RFMXSPECAN\_VAL\_DPD\_APPLY\_DPD\_IDLE\_DURATION\_PRESENT\_FALSE (0)|The waveform does not contain an idle duration.|
| :- | :- |
|RFMXSPECAN\_VAL\_DPD\_APPLY\_DPD\_IDLE\_DURATION\_PRESENT\_TRUE (1)|The waveform contains an idle duration.|

||||
| :- | :- | :- |
|measurementTimeout|float64|Specifies the timeout, in seconds, for fetching the specified measurement. Set this value to an appropriate time, longer than expected for fetching the measurement. A value of -1 specifies that the function waits until the measurement is complete. |
|waveformOutI|float32[]|Returns the real part of complex baseband samples, in volts.|
|waveformOutQ|float32[]|Returns the imaginary part of complex baseband samples, in volts.|
|arraySizeOut|int32|Specifies the size of WaveformOutI and WaveformOutQ array. Set the **arraySize** parameter to 0 to get the size of all the arrays in the **actualArraySize** parameter.|
|*Output*|||
|Name|Type|Description|
|x0Out|float64\*|Returns the start time, in seconds.|
|dxOut|float64\*|Returns the sample duration, in seconds.|
|actualArraySize|int32\*|Returns the actual size of the array, if you pass NULL to all output array parameters, and set the **arraySize** parameter to 0.|
|PAPR|float64\*|Returns the peak-to-average power ratio of the waveform obtained after applying digital predistortion. This value is expressed in dB.|
|powerOffset|float64\*|Returns the change in the average power in the waveform due to applying digital predistion. This value is expressed in dB.|
## **Return Value**

|Name|Type|Description|
| :- | :- | :- |

# User Dpd

# **RFmxSpecAn\_DPDCfgApplyDPDUserLookupTable**
int32 \_\_stdcall RFmxSpecAn\_DPDCfgApplyDPDUserLookupTable (niRFmxInstrHandle instrumentHandle, char selectorString[], float32 LUTInputPowers[], NIComplexSingle LUTComplexGains[], int32 arraySize); 
## **Purpose**
Configures the predistortion type when you set the RFMXSPECAN_ATTR_DPD_MODEL) attribute to RFMXSPECAN\_VAL\_DPD\_MODEL\_LOOKUP\_TABLE.
## **Parameters**

|*Input*|||
| :- | :- | :- |
|Name|Type|Description|
|instrumentHandle|niRFmxInstrHandle|Identifies the RFmx session. You can obtain this parameter from the RFmxSpecAn_Initialize) function.|
|selectorString|char[]|Specifies a selector string) comprising of the signal name. If you do not specify the signal name, the default signal instance is used. <br>Example:<br>""<br>"signal::sig1"<br>You can use the RFmxSpecAn_BuildSignalString) function to build the selector string.|
|LUTInputPowers|float32[]|Specifies the array of lookup table power levels, in dBm. |
|LUTComplexGains|NIComplexSingle[]|Specifies the array of lookup table complex gain values for magnitude and phase predistortion. |
|arraySize|int32|Specifies the number of elements in the **LUTInputPowers** and **LUTComplexGains** array.|
## **Return Value**

|Name|Type|Description|
| :- | :- | :- |
|status|int32|Returns the status code of this operation. The status code either indicates success or describes an error or warning condition. Examine the status code from each call to an RFmx function to determine if an error has occurred.<br><br>To obtain a text description of the status code and additional information about the error condition, call the RFmxSpecAn_GetError) function.<br><br>The general meaning of the status code is as follows:|

|**Value**|**Meaning**|
| :-: | :-: |
|0|Success|
|Positive Values|Warnings|
|Negative Values|Errors|

||||
| :- | :- | :- |
||||

# **RFmxSpecAn\_DPDCfgApplyDPDUserLookupTableSplit**
int32 \_\_stdcall RFmxSpecAn\_DPDCfgApplyDPDUserLookupTableSplit (niRFmxInstrHandle instrumentHandle, char selectorString[], float32 LUTInputPowers[], float32 I[], float32 Q[], int32 arraySize);
## **Purpose**
Configures the predistortion lookup table when you set the RFMXSPECAN_ATTR_DPD_MODEL) attribute to RFMXSPECAN\_VAL\_DPD\_MODEL\_LOOKUP\_TABLE.
## **Parameters**

|*Input*|||
| :- | :- | :- |
|Name|Type|Description|
|instrumentHandle|niRFmxInstrHandle|Identifies the RFmx session. You can obtain this parameter from the RFmxSpecAn_Initialize) function.|
|selectorString|char[]|Specifies a selector string) comprising of the signal name. If you do not specify the signal name, the default signal instance is used. <br>Example:<br>""<br>"signal::sig1"<br>You can use the RFmxSpecAn_BuildSignalString) function to build the selector string.|
|LUTInputPowers|float32[]|Specifies the array of lookup table power levels, in dBm. |
|I|float32[]|Specifies the real part of the array of lookup table complex gain values for magnitude and phase predistortion. |
|Q|float32[]|Specifies the imaginary part of the array of lookup table complex gain values for magnitude and phase predistortion. |
|arraySize|int32|Specifies the size of I and Q array.|
## **Return Value**

|Name|Type|Description|
| :- | :- | :- |

# **RFmxSpecAn\_DPDCfgApplyDPDUserDPDPolynomial**
int32 \_\_stdcall RFmxSpecAn\_DPDCfgApplyDPDUserDPDPolynomial (niRFmxInstrHandle instrumentHandle, char selectorString[], NIComplexSingle DPDPolynomial[], int32 arraySize); 
## **Purpose**
Configures the array of memory polynomial or generalized memory polynomial coefficients when you set the RFMXSPECAN_ATTR_DPD_MODEL) attribute to RFMXSPECAN\_VAL\_DPD\_MODEL\_MEMORY\_POLYNOMIAL or RFMXSPECAN\_VAL\_DPD\_MODEL\_GENERALIZED\_MEMORY\_POLYNOMIAL.
## **Parameters**

|*Input*|||
| :- | :- | :- |
|Name|Type|Description|
|instrumentHandle|niRFmxInstrHandle|Identifies the RFmx session. You can obtain this parameter from the RFmxSpecAn_Initialize) function.|
|selectorString|char[]|Specifies a selector string) comprising of the signal name. If you do not specify the signal name, the default signal instance is used. <br>Example:<br>""<br>"signal::sig1"<br>You can use the RFmxSpecAn_BuildSignalString) function to build the selector string.|
|DPDPolynomial|NIComplexSingle[]|Specifies the array of memory polynomial or generalized memory polynomial coefficients when you set the RFMXSPECAN\_ATTR\_DPD\_MODEL attribute to RFMXSPECAN\_VAL\_DPD\_MODEL\_MEMORY\_POLYNOMIAL or RFMXSPECAN\_VAL\_DPD\_MODEL\_GENERALIZED\_MEMORY\_POLYNOMIAL.|
|arraySize|int32|Specifies the size of the **DPDPolynomial** array.|
## **Return Value**

|Name|Type|Description|
| :- | :- | :- |
|status|int32|Returns the status code of this operation. The status code either indicates success or describes an error or warning condition. Examine the status code from each call to an RFmx function to determine if an error has occurred.<br><br>To obtain a text description of the status code and additional information about the error condition, call the RFmxSpecAn_GetError) function.<br><br>The general meaning of the status code is as follows:|

|**Value**|**Meaning**|
| :-: | :-: |
|0|Success|
|Positive Values|Warnings|
|Negative Values|Errors|

||||
| :- | :- | :- |
||||

# **RFmxSpecAn\_DPDCfgApplyDPDUserDPDPolynomialSplit**
int32 \_\_stdcall RFmxSpecAn\_DPDCfgApplyDPDUserDPDPolynomialSplit (niRFmxInstrHandle instrumentHandle, char selectorString[], float32 I[], float32 Q[], int32 arraySize);
## **Purpose**
Configures the array of memory polynomial or generalized memory polynomial coefficients when you set the RFMXSPECAN_ATTR_DPD_MODEL) attribute to RFMXSPECAN\_VAL\_DPD\_MODEL\_MEMORY\_POLYNOMIAL or RFMXSPECAN\_VAL\_DPD\_MODEL\_GENERALIZED\_MEMORY\_POLYNOMIAL.
## **Parameters**

|*Input*|||
| :- | :- | :- |
|Name|Type|Description|
|instrumentHandle|niRFmxInstrHandle|Identifies the RFmx session. You can obtain this parameter from the RFmxSpecAn_Initialize) function.|
|selectorString|char[]|Specifies a selector string) comprising of the signal name. If you do not specify the signal name, the default signal instance is used. <br>Example:<br>""<br>"signal::sig1"<br>You can use the RFmxSpecAn_BuildSignalString) function to build the selector string.|
|I|float32[]|Specifies the real part of the array of memory polynomial or generalized memory polynomial coefficients when you set the RFMXSPECAN\_ATTR\_DPD\_MODEL attribute to RFMXSPECAN\_VAL\_DPD\_MODEL\_MEMORY\_POLYNOMIAL or RFMXSPECAN\_VAL\_DPD\_MODEL\_GENERALIZED\_MEMORY\_POLYNOMIAL. |
|Q|float32[]|Specifies the imaginary part of the array of memory polynomial or generalized memory polynomial coefficients when you set the RFMXSPECAN\_ATTR\_DPD\_MODEL attribute to RFMXSPECAN\_VAL\_DPD\_MODEL\_MEMORY\_POLYNOMIAL or RFMXSPECAN\_VAL\_DPD\_MODEL\_GENERALIZED\_MEMORY\_POLYNOMIAL. |
|arraySize|int32|Specifies the size of I and Q array.|
## **Return Value**

|Name|Type|Description|
| :- | :- | :- |

# IM Fetch

# **RFmxSpecAn\_IMFetchIntermodMeasurementArray**
int32 \_\_stdcall RFmxSpecAn\_IMFetchIntermodMeasurementArray (niRFmxInstrHandle instrumentHandle, char selectorString[], float64 timeout, int32 intermodOrder[], float64 lowerIntermodPower[], float64 upperIntermodPower[], int32 arraySize, int32 \*actualArraySize);
## **Purpose**
Fetches an array of peak powers of the lower and upper intermods.
## **Parameters**

|*Input*|||
| :- | :- | :- |
|Name|Type|Description|
|instrumentHandle|niRFmxInstrHandle|Identifies the RFmx session. You can obtain this parameter from the RFmxSpecAn_Initialize) function.|
|selectorString|char[]|Specifies a selector string) comprising of the signal name and result name. If you do not specify the signal name, the default signal instance is used. If you do not specify the result name, the default result instance is used. <br>Example:<br>""<br>"signal::sig1"<br>"result::r1"<br>"signal::sig1/result::r1"<br>You can use the RFmxSpecAn_BuildSignalString) function to build the selector string.|
|timeout|float64|Specifies the timeout, in seconds, for fetching the specified measurement. Set this value to an appropriate time, longer than expected for fetching the measurement. A value of -1 specifies that the function waits until the measurement is complete.|
|arraySize|int32|Specifies the size of the array. Set the **arraySize** parameter to 0 to get the size of all the arrays in the **actualArraySize** parameter.|
|*Output*|||
|Name|Type|Description|
|intermodOrder|int32[]|Returns an array of the orders of the intermods. |
|lowerIntermodPower|float64[]|Returns an array of the peak power values measured around the lower intermod frequency when you set the RFMXSPECAN_ATTR_IM_LOCAL_PEAK_SEARCH_ENABLED) attribute to RFMXSPECAN\_VAL\_IM\_LOCAL\_PEAK\_SEARCH\_ENABLED\_TRUE. This value is expressed in dBm. When you set the RFMXSPECAN\_ATTR\_IM\_LOCAL\_PEAK\_SEARCH\_ENABLED attribute to RFMXSPECAN\_VAL\_IM\_LOCAL\_PEAK\_SEARCH\_ENABLED\_FALSE, the measurement returns the power at the lower intermod frequency.|
|upperIntermodPower|float64[]|Returns an array of the peak power values measured around the upper intermod frequency when you set the RFMXSPECAN\_ATTR\_IM\_LOCAL\_PEAK\_SEARCH\_ENABLED attribute to RFMXSPECAN\_VAL\_IM\_LOCAL\_PEAK\_SEARCH\_ENABLED\_TRUE. This value is expressed in dBm. When you set the RFMXSPECAN\_ATTR\_IM\_LOCAL\_PEAK\_SEARCH\_ENABLED attribute to RFMXSPECAN\_VAL\_IM\_LOCAL\_PEAK\_SEARCH\_ENABLED\_FALSE, the measurement returns the power at the upper intermod frequency.|
|actualArraySize|int32\*|Returns the actual size of the array. If you set the **arraySize** parameter to 0, it returns the required array size.|
## **Return Value**

|Name|Type|Description|
| :- | :- | :- |
|status|int32|Returns the status code of this operation. The status code either indicates success or describes an error or warning condition. Examine the status code from each call to an RFmx function to determine if an error has occurred.<br><br>To obtain a text description of the status code and additional information about the error condition, call the RFmxSpecAn_GetError) function.<br><br>The general meaning of the status code is as follows:|

|**Value**|**Meaning**|
| :-: | :-: |
|0|Success|
|Positive Values|Warnings|
|Negative Values|Errors|

||||
| :- | :- | :- |
||||

# **RFmxSpecAn\_IMFetchSpectrum**
int32 \_\_stdcall RFmxSpecAn\_IMFetchSpectrum (niRFmxInstrHandle instrumentHandle, char selectorString[], float64 timeout, int32 spectrumIndex, float64\* x0, float64\* dx, float32 spectrum[], int32 arraySize, int32 \*actualArraySize); 
## **Purpose**
Fetches the spectrum trace in IM measurement corresponding to the specified spectrumIndex. 
## **Parameters**

|*Input*|||
| :- | :- | :- |
|Name|Type|Description|
|instrumentHandle|niRFmxInstrHandle|Identifies the RFmx session. You can obtain this parameter from the RFmxSpecAn_Initialize) function.|
|selectorString|char[]|Comprises the signal name and result name. If you do not specify the signal name, the default signal instance is used. Example:<br><br>""<br><br>"signal::sig1"<br><br>"result::r1"<br><br>"signal::sig1/result::r1"<br><br>You can use the RFmxSpecAn_BuildSignalString )function to build the selector string).|
|timeout|float64|Specifies the timeout, in seconds, for fetching the specified measurement. Set this value to an appropriate time, longer than expected for fetching the measurement. A value of -1 specifies that the function waits until the measurement is complete.|
|arraySize|int32|Specifies the size of the **y** array. Set the **arraySize** parameter to 0 to get the size of the **Spectrum** array in the **actualArraySize** parameter. |
|spectrumIndex|int32|<p>Specifies the index of the spectrum to fetch. When you set the RFMXSPECAN\_ATTR\_IM\_MEASUREMENT\_METHOD attribute to RFMXSPECAN\_VAL\_IM\_MEASUREMENT\_METHOD\_DYNAMIC\_RANGE or RFMXSPECAN\_VAL\_IM\_MEASUREMENT\_METHOD\_SEGMENTED, each of the tone and intermod has a separate spectrum. You can fetch these spectrums one at a time by using a spectrumIndex. The following list shows the spectrumIndex to use while fetching tones and intermods:</p><p>- Lower tone spectrum: 0</p><p>- Upper tone spectrum: 1</p><p>- Lower intermod<n> spectrum: 2n+2</p><p>- Upper intermod<n> spectrum: 2n+3</p><p>Hence, the spectrumIndex can range from 0 to 2\*(Number of Intermods) + 1. When you set the RFMXSPECAN\_ATTR\_IM\_MEASUREMENT\_METHOD attribute to RFMXSPECAN\_VAL\_IM\_MEASUREMENT\_METHOD\_NORMAL, the IM measurement returns only one spectrum and a spectrumIndex equal to 0 is used to fetch the spectrum. </p>|
|*Output*|||
|Name|Type|Description|
|x0|float64\*|Returns the start frequency, in Hz.|
|dx|float64\*|Returns the frequency bin spacing, in Hz.|
|spectrum|float32[]|Returns the averaged power measured at each frequency bin. This value is expressed in dBm.|
|actualArraySize|int32\*|Returns the actual size of the array, if you pass NULL to all output array parameters, and set the **arraySize** parameter to 0.|
## **Return Value**

|Name|Type|Description|
| :- | :- | :- |
|status|int32|Returns the status code of this operation. The status code either indicates success or describes an error or warning condition. Examine the status code from each call to an RFmx function to determine if an error has occurred.<br><br>To obtain a text description of the status code and additional information about the error condition, call the RFmxSpecAn_GetError) function.<br><br>The general meaning of the status code is as follows:|

|**Value**|**Meaning**|
| :-: | :-: |
|0|Success|
|Positive Values|Warnings|
|Negative Values|Errors|

||||
| :- | :- | :- |
||||

# **RFmxSpecAn\_IMFetchInterceptPowerArray**
int32 \_\_stdcall RFmxSpecAn\_IMFetchInterceptPowerArray (niRFmxInstrHandle instrumentHandle, char selectorString[], float64 timeout, int32 intermodOrder[], float64 worstCaseOutputInterceptPower[], float64 lowerOutputInterceptPower[], float64 upperOutputInterceptPower[], int32 arraySize, int32 \*actualArraySize);
## **Purpose**
Fetches the output intercept powers for the intermod.
## **Parameters**

|*Input*|||
| :- | :- | :- |
|Name|Type|Description|
|instrumentHandle|niRFmxInstrHandle|Identifies the RFmx session. You can obtain this parameter from the RFmxSpecAn_Initialize) function.|
|selectorString|char[]|Specifies a selector string) comprising of the signal name and result name. If you do not specify the signal name, the default signal instance is used. If you do not specify the result name, the default result instance is used. <br>Example:<br>""<br>"signal::sig1"<br>"result::r1"<br>"signal::sig1/result::r1"<br>You can use the RFmxSpecAn_BuildSignalString) function to build the selector string.|
|timeout|float64|Specifies the timeout, in seconds, for fetching the specified measurement. Set this value to an appropriate time, longer than expected for fetching the measurement. A value of -1 specifies that the function waits until the measurement is complete.|
|arraySize|int32|Specifies the size of the array. Set the **arraySize** parameter to 0 to get the size of all the arrays in the **actualArraySize** parameter.|
|*Output*|||
|Name|Type|Description|
|intermodOrder|int32[]|Returns an array of the orders of the intermods. |
|worstCaseOutputInterceptPower|float64[]|Returns an array of the worst case output intercept powers which are equal to the minimum of the values of the RFMXSPECAN_ATTR_IM_RESULTS_UPPER_OUTPUT_INTERCEPT_POWER) and RFMXSPECAN_ATTR_IM_RESULTS_LOWER_OUTPUT_INTERCEPT_POWER) results. This value is expressed in dBm. |
|lowerOutputInterceptPower|float64[]|Returns an array of the lower output intercept power values. This value is expressed in dBm. |
|upperOutputInterceptPower|float64[]|Returns an array of the upper output intercept power values. This value is expressed in dBm. |
|actualArraySize|int32\*|Returns the actual size of the array, if you pass NULL to all output array parameters, and set the **arraySize** parameter to 0.|
## **Return Value**

|Name|Type|Description|
| :- | :- | :- |
|status|int32|Returns the status code of this operation. The status code either indicates success or describes an error or warning condition. Examine the status code from each call to an RFmx function to determine if an error has occurred.<br><br>To obtain a text description of the status code and additional information about the error condition, call the RFmxSpecAn_GetError) function.<br><br>The general meaning of the status code is as follows:|

|**Value**|**Meaning**|
| :-: | :-: |
|0|Success|
|Positive Values|Warnings|
|Negative Values|Errors|

||||
| :- | :- | :- |
||||

# **RFmxSpecAn\_IMFetchFundamentalMeasurement**
int32 \_\_stdcall RFmxSpecAn\_IMFetchFundamentalMeasurement (niRFmxInstrHandle instrumentHandle, char selectorString[], float64 timeout, float64\* lowerTonePower, float64\* upperTonePower);
## **Purpose**
Fetches the peak powers of the two fundamental tones.
## **Parameters**

|*Input*|||
| :- | :- | :- |
|Name|Type|Description|
|instrumentHandle|niRFmxInstrHandle|Identifies the RFmx session. You can obtain this parameter from the RFmxSpecAn_Initialize) function.|
|selectorString|char[]|Specifies a selector string) comprising of the signal name and result name. If you do not specify the signal name, the default signal instance is used. If you do not specify the result name, the default result instance is used. <br>Example:<br>""<br>"signal::sig1"<br>"result::r1"<br>"signal::sig1/result::r1"<br>You can use the RFmxSpecAn_BuildSignalString) function to build the selector string.|
|timeout|float64|Specifies the timeout, in seconds, for fetching the specified measurement. Set this value to an appropriate time, longer than expected for fetching the measurement. A value of -1 specifies that the function waits until the measurement is complete.|
|*Output*|||
|Name|Type|Description|
|lowerTonePower|float64\*|Returns the peak power measured around the lower tone frequency when you set the RFMXSPECAN_ATTR_IM_LOCAL_PEAK_SEARCH_ENABLED) attribute to RFMXSPECAN\_VAL\_IM\_LOCAL\_PEAK\_SEARCH\_ENABLED\_TRUE. This value is expressed in dBm. When you set the RFMXSPECAN\_ATTR\_IM\_LOCAL\_PEAK\_SEARCH\_ENABLED attribute to RFMXSPECAN\_VAL\_IM\_LOCAL\_PEAK\_SEARCH\_ENABLED\_FALSE, the measurement returns the power at the lower tone frequency. |
|upperTonePower|float64\*|Returns the peak power measured around the upper tone frequency when you set the RFMXSPECAN\_ATTR\_IM\_LOCAL\_PEAK\_SEARCH\_ENABLED attribute to RFMXSPECAN\_VAL\_IM\_LOCAL\_PEAK\_SEARCH\_ENABLED\_TRUE. This value is expressed in dBm. When you set the RFMXSPECAN\_ATTR\_IM\_LOCAL\_PEAK\_SEARCH\_ENABLED attribute to RFMXSPECAN\_VAL\_IM\_LOCAL\_PEAK\_SEARCH\_ENABLED\_FALSE, the measurement returns the power at the upper tone frequency. |
## **Return Value**

|Name|Type|Description|
| :- | :- | :- |
|status|int32|Returns the status code of this operation. The status code either indicates success or describes an error or warning condition. Examine the status code from each call to an RFmx function to determine if an error has occurred.<br><br>To obtain a text description of the status code and additional information about the error condition, call the RFmxSpecAn_GetError) function.<br><br>The general meaning of the status code is as follows:|

|**Value**|**Meaning**|
| :-: | :-: |
|0|Success|
|Positive Values|Warnings|
|Negative Values|Errors|

||||
| :- | :- | :- |
||||

# **RFmxSpecAn\_IMFetchIntermodMeasurement**
int32 \_\_stdcall RFmxSpecAn\_IMFetchIntermodMeasurement (niRFmxInstrHandle instrumentHandle, char selectorString[], float64 timeout, int32\* intermodOrder, float64\* lowerIntermodPower, float64\* upperIntermodPower);
## **Purpose**
Fetches the peak powers of the lower and upper intermods.
Use "intermod<*n*>" as the selector string to read results from this function.
## **Parameters**

|*Input*|||
| :- | :- | :- |
|Name|Type|Description|
|instrumentHandle|niRFmxInstrHandle|Identifies the RFmx session. You can obtain this parameter from the RFmxSpecAn_Initialize) function.|
|selectorString|char[]|Specifies a selector string) comprising of the signal name, result name, and intermod number. If you do not specify the signal name, the default signal instance is used. If you do not specify the result name, the default result instance is used. <br>Example:<br>"intermod0"<br>"signal::sig1/intermod0"<br>"result::r1/intermod0"<br>"signal::sig1/result::r1/intermod0"<br>You can use the RFmxSpecAn_BuildIntermodString) function to build the selector string.|
|timeout|float64|Specifies the timeout, in seconds, for fetching the specified measurement. Set this value to an appropriate time, longer than expected for fetching the measurement. A value of -1 specifies that the function waits until the measurement is complete.|
|*Output*|||
|Name|Type|Description|
|intermodOrder|int32\*|Returns the order of the intermod. |
|lowerIntermodPower|float64\*|Returns the peak power measured around the lower intermod frequency when you set the RFMXSPECAN_ATTR_IM_LOCAL_PEAK_SEARCH_ENABLED) attribute to RFMXSPECAN\_VAL\_IM\_LOCAL\_PEAK\_SEARCH\_ENABLED\_TRUE. This value is expressed in dBm. When you set the RFMXSPECAN\_ATTR\_IM\_LOCAL\_PEAK\_SEARCH\_ENABLED attribute to RFMXSPECAN\_VAL\_IM\_LOCAL\_PEAK\_SEARCH\_ENABLED\_FALSE, the measurement returns the power at the lower intermod frequency.|
|upperIntermodPower|float64\*|Returns the peak power measured around the upper intermod frequency when you set the RFMXSPECAN_ATTR_IM_LOCAL_PEAK_SEARCH_ENABLED) attribute to RFMXSPECAN\_VAL\_IM\_LOCAL\_PEAK\_SEARCH\_ENABLED\_TRUE. This value is expressed in dBm. When you set the RFMXSPECAN\_ATTR\_IM\_LOCAL\_PEAK\_SEARCH\_ENABLED attribute to RFMXSPECAN\_VAL\_IM\_LOCAL\_PEAK\_SEARCH\_ENABLED\_FALSE, the measurement returns the power at the upper intermod frequency.|
## **Return Value**

|Name|Type|Description|
| :- | :- | :- |
|status|int32|Returns the status code of this operation. The status code either indicates success or describes an error or warning condition. Examine the status code from each call to an RFmx function to determine if an error has occurred.<br><br>To obtain a text description of the status code and additional information about the error condition, call the RFmxSpecAn_GetError) function.<br><br>The general meaning of the status code is as follows:|

|**Value**|**Meaning**|
| :-: | :-: |
|0|Success|
|Positive Values|Warnings|
|Negative Values|Errors|

||||
| :- | :- | :- |
||||

# **RFmxSpecAn\_IMFetchInterceptPower**
int32 \_\_stdcall RFmxSpecAn\_IMFetchInterceptPower (niRFmxInstrHandle instrumentHandle, char selectorString[], float64 timeout, int32\* intermodOrder, float64\* worstCaseOutputInterceptPower, float64\* lowerOutputInterceptPower, float64\* upperOutputInterceptPower);
## **Purpose**
Fetches the output intercept powers for the intermod.
Use "intermod<*n*>" as the selector string to read results from this function.
## **Parameters**

|*Input*|||
| :- | :- | :- |
|Name|Type|Description|
|instrumentHandle|niRFmxInstrHandle|Identifies the RFmx session. You can obtain this parameter from the RFmxSpecAn_Initialize) function.|
|selectorString|char[]|Specifies a selector string) comprising of the signal name, result name, and intermod number. If you do not specify the signal name, the default signal instance is used. If you do not specify the result name, the default result instance is used. <br>Example:<br>"intermod0"<br>"signal::sig1/intermod0"<br>"result::r1/intermod0"<br>"signal::sig1/result::r1/intermod0"<br>You can use the RFmxSpecAn_BuildIntermodString) function to build the selector string.|
|timeout|float64|Specifies the timeout, in seconds, for fetching the specified measurement. Set this value to an appropriate time, longer than expected for fetching the measurement. A value of -1 specifies that the function waits until the measurement is complete.|
|*Output*|||
|Name|Type|Description|
|intermodOrder|int32\*|Returns the order of the intermod. |
|worstCaseOutputInterceptPower|float64\*|Returns the worst case output intercept power which is equal to the minimum of the values of the RFMXSPECAN_ATTR_IM_RESULTS_UPPER_OUTPUT_INTERCEPT_POWER) and RFMXSPECAN_ATTR_IM_RESULTS_LOWER_OUTPUT_INTERCEPT_POWER) results. This value is expressed in dBm. |
|lowerOutputInterceptPower|float64\*|Returns the lower output intercept power. This value is expressed in dBm. |
|upperOutputInterceptPower|float64\*|Returns the upper output intercept power. This value is expressed in dBm. |
## **Return Value**

|Name|Type|Description|
| :- | :- | :- |
|status|int32|Returns the status code of this operation. The status code either indicates success or describes an error or warning condition. Examine the status code from each call to an RFmx function to determine if an error has occurred.<br><br>To obtain a text description of the status code and additional information about the error condition, call the RFmxSpecAn_GetError) function.<br><br>The general meaning of the status code is as follows:|

|**Value**|**Meaning**|
| :-: | :-: |
|0|Success|
|Positive Values|Warnings|
|Negative Values|Errors|

||||
| :- | :- | :- |
||||

# NF Fetch

# **RFmxSpecAn\_NFFetchDUTNoiseFigureAndGain**
int32 \_\_stdcall RFmxSpecAn\_NFFetchDUTNoiseFigureAndGain (niRFmxInstrHandle instrumentHandle, char selectorString[], float64 timeout, float64 DUTNoiseFigure[], float64 DUTNoiseTemperature[], float64 DUTGain[], int32 arraySize, int32 \*actualArraySize);
## **Purpose**
Fetches the DUT noise figure, noise temperature and gain results.
## **Parameters**

|*Input*|||
| :- | :- | :- |
|Name|Type|Description|
|instrumentHandle|niRFmxInstrHandle|Identifies the RFmx session. You can obtain this parameter from the RFmxSpecAn_Initialize) function.|
|selectorString|char[]|Specifies a selector string) comprising of the signal name and result name. If you do not specify the signal name, the default signal instance is used. If you do not specify the result name, the default result instance is used. <br>Example:<br>""<br>"signal::sig1"<br>"result::r1"<br>"signal::sig1/result::r1"<br>You can use the RFmxSpecAn_BuildSignalString) function to build the selector string.|
|timeout|float64|Specifies the timeout, in seconds, for fetching the specified measurement. Set this value to an appropriate time, longer than expected for fetching the measurement. A value of -1 specifies that the function waits until the measurement is complete.|
|arraySize|int32|Specifies the size of the array. Set the **arraySize** parameter to 0 to get the size of all the arrays in the **actualArraySize** parameter.|
|*Output*|||
|Name|Type|Description|
|DUTNoiseFigure|float64[]|Returns an array of the noise figures of the DUT measured at the frequencies specified by the RFMXSPECAN_ATTR_NF_FREQUENCY_LIST) attribute. This value is expressed in dB. |
|DUTNoiseTemperature|float64[]|Returns an array of the equivalent thermal noise temperatures of the DUT measured at the frequencies specified by the RFMXSPECAN_ATTR_NF_FREQUENCY_LIST) attribute. This value is expressed in kelvin. |
|DUTGain|float64[]|Returns an array of the available gains of the DUT measured at the frequencies specified by the RFMXSPECAN_ATTR_NF_FREQUENCY_LIST) attribute. This value is expressed in dB. |
|actualArraySize|int32\*|Returns the actual size of the array, if you pass NULL to all output array parameters, and set the **arraySize** parameter to 0.|
## **Return Value**

|Name|Type|Description|
| :- | :- | :- |
|status|int32|Returns the status code of this operation. The status code either indicates success or describes an error or warning condition. Examine the status code from each call to an RFmx function to determine if an error has occurred.<br><br>To obtain a text description of the status code and additional information about the error condition, call the RFmxSpecAn_GetError) function.<br><br>The general meaning of the status code is as follows:|

|**Value**|**Meaning**|
| :-: | :-: |
|0|Success|
|Positive Values|Warnings|
|Negative Values|Errors|

||||
| :- | :- | :- |
||||

# **RFmxSpecAn\_NFFetchYFactors**
int32 \_\_stdcall RFmxSpecAn\_NFFetchYFactors (niRFmxInstrHandle instrumentHandle, char selectorString[], float64 timeout, float64 measurementYFactor[], float64 calibrationYFactor[], int32 arraySize, int32 \*actualArraySize);
## **Purpose**
Returns the measurement Y-factor and calibration Y-factor values.
## **Parameters**

|*Input*|||
| :- | :- | :- |
|Name|Type|Description|
|instrumentHandle|niRFmxInstrHandle|Identifies the RFmx session. You can obtain this parameter from the RFmxSpecAn_Initialize) function.|
|selectorString|char[]|Specifies a selector string) comprising of the signal name and result name. If you do not specify the signal name, the default signal instance is used. If you do not specify the result name, the default result instance is used. <br>Example:<br>""<br>"signal::sig1"<br>"result::r1"<br>"signal::sig1/result::r1"<br>You can use the RFmxSpecAn_BuildSignalString) function to build the selector string.|
|timeout|float64|Specifies the timeout, in seconds, for fetching the specified measurement. Set this value to an appropriate time, longer than expected for fetching the measurement. A value of -1 specifies that the function waits until the measurement is complete.|
|arraySize|int32|Specifies the size of the array. Set the **arraySize** parameter to 0 to get the size of all the arrays in the **actualArraySize** parameter.|
|*Output*|||
|Name|Type|Description|
|measurementYFactor|float64[]|Returns the array of measurement Y-Factor values measured at the frequencies specified by the RFMXSPECAN_ATTR_NF_FREQUENCY_LIST) attribute. This value is expressed in dB. This function returns a valid result only when you set the RFMXSPECAN_ATTR_NF_MEASUREMENT_METHOD) attribute to RFMXSPECAN\_VAL\_NF\_MEASUREMENT\_METHOD\_Y\_FACTOR. |
|calibrationYFactor|float64[]|Returns the array of calibration Y-Factor values measured at the frequencies specified by the RFMXSPECAN\_ATTR\_NF\_FREQUENCY\_LIST attribute. This value is expressed in dB. This function returns a valid result only when you set the RFMXSPECAN_ATTR_NF_MEASUREMENT_METHOD) attribute to RFMXSPECAN\_VAL\_NF\_MEASUREMENT\_METHOD\_Y\_FACTOR. |
|actualArraySize|int32\*|Returns the actual size of the array, if you pass NULL to all output array parameters, and set the **arraySize** parameter to 0.|
## **Return Value**

|Name|Type|Description|
| :- | :- | :- |
|status|int32|Returns the status code of this operation. The status code either indicates success or describes an error or warning condition. Examine the status code from each call to an RFmx function to determine if an error has occurred.<br><br>To obtain a text description of the status code and additional information about the error condition, call the RFmxSpecAn_GetError) function.<br><br>The general meaning of the status code is as follows:|

|**Value**|**Meaning**|
| :-: | :-: |
|0|Success|
|Positive Values|Warnings|
|Negative Values|Errors|

||||
| :- | :- | :- |
||||

# **RFmxSpecAn\_NFFetchYFactorPowers**
int32 \_\_stdcall RFmxSpecAn\_NFFetchYFactorPowers (niRFmxInstrHandle instrumentHandle, char selectorString[], float64 timeout, float64 hotPower[], float64 coldPower[], int32 arraySize, int32 \*actualArraySize);
## **Purpose**
Fetches the hot and cold powers measured when the Y-Factor based noise figure (NF) measurement is performed.
## **Parameters**

|*Input*|||
| :- | :- | :- |
|Name|Type|Description|
|instrumentHandle|niRFmxInstrHandle|Identifies the RFmx session. You can obtain this parameter from the RFmxSpecAn_Initialize) function.|
|selectorString|char[]|Specifies a selector string) comprising of the signal name and result name. If you do not specify the signal name, the default signal instance is used. If you do not specify the result name, the default result instance is used. <br>Example:<br>""<br>"signal::sig1"<br>"result::r1"<br>"signal::sig1/result::r1"<br>You can use the RFmxSpecAn_BuildSignalString) function to build the selector string.|
|timeout|float64|Specifies the timeout, in seconds, for fetching the specified measurement. Set this value to an appropriate time, longer than expected for fetching the measurement. A value of -1 specifies that the function waits until the measurement is complete.|
|arraySize|int32|Specifies the size of the array. Set the **arraySize** parameter to 0 to get the size of all the arrays in the **actualArraySize** parameter.|
|*Output*|||
|Name|Type|Description|
|hotPower|float64[]|Returns an array of powers measured at the frequencies specified by the RFMXSPECAN_ATTR_NF_FREQUENCY_LIST) attribute, when the noise source is enabled. This value is expressed in dBm. A valid result is returned only when you set the RFMXSPECAN_ATTR_NF_MEASUREMENT_METHOD) attribute to RFMXSPECAN\_VAL\_NF\_MEASUREMENT\_METHOD\_Y\_FACTOR. |
|coldPower|float64[]|Returns an array of powers measured at the frequencies specified by the RFMXSPECAN_ATTR_NF_FREQUENCY_LIST) attribute, when the noise source is disabled. This value is expressed in dBm. A valid result is returned only when you set the RFMXSPECAN_ATTR_NF_MEASUREMENT_METHOD) attribute to RFMXSPECAN\_VAL\_NF\_MEASUREMENT\_METHOD\_Y\_FACTOR. |
|actualArraySize|int32\*|Returns the actual size of the array, if you pass NULL to all output array parameters, and set the **arraySize** parameter to 0.|
## **Return Value**

|Name|Type|Description|
| :- | :- | :- |
|status|int32|Returns the status code of this operation. The status code either indicates success or describes an error or warning condition. Examine the status code from each call to an RFmx function to determine if an error has occurred.<br><br>To obtain a text description of the status code and additional information about the error condition, call the RFmxSpecAn_GetError) function.<br><br>The general meaning of the status code is as follows:|

|**Value**|**Meaning**|
| :-: | :-: |
|0|Success|
|Positive Values|Warnings|
|Negative Values|Errors|

||||
| :- | :- | :- |
||||

# **RFmxSpecAn\_NFFetchAnalyzerNoiseFigure**
int32 \_\_stdcall RFmxSpecAn\_NFFetchAnalyzerNoiseFigure (niRFmxInstrHandle instrumentHandle, char selectorString[], float64 timeout, float64 analyzerNoiseFigure[], int32 arraySize, int32 \*actualArraySize);
## **Purpose**
Fetches the noise figure of the analyzer.
## **Parameters**

|*Input*|||
| :- | :- | :- |
|Name|Type|Description|
|instrumentHandle|niRFmxInstrHandle|Identifies the RFmx session. You can obtain this parameter from the RFmxSpecAn_Initialize) function.|
|selectorString|char[]|Specifies a selector string) comprising of the signal name and result name. If you do not specify the signal name, the default signal instance is used. If you do not specify the result name, the default result instance is used. <br>Example:<br>""<br>"signal::sig1"<br>"result::r1"<br>"signal::sig1/result::r1"<br>You can use the RFmxSpecAn_BuildSignalString) function to build the selector string.|
|timeout|float64|Specifies the timeout, in seconds, for fetching the specified measurement. Set this value to an appropriate time, longer than expected for fetching the measurement. A value of -1 specifies that the function waits until the measurement is complete.|
|arraySize|int32|Specifies the size of the array. Set the **arraySize** parameter to 0 to get the size of all the arrays in the **actualArraySize** parameter.|
|*Output*|||
|Name|Type|Description|
|analyzerNoiseFigure|float64[]|Returns an array of the noise figure values of the analyzer measured at the frequencies specified by the RFMXSPECAN_ATTR_NF_FREQUENCY_LIST) attribute. This value is expressed in dB. |
|actualArraySize|int32\*|Returns the actual size of the array, if you pass NULL to all output array parameters, and set the **arraySize** parameter to 0.|
## **Return Value**

|Name|Type|Description|
| :- | :- | :- |
|status|int32|Returns the status code of this operation. The status code either indicates success or describes an error or warning condition. Examine the status code from each call to an RFmx function to determine if an error has occurred.<br><br>To obtain a text description of the status code and additional information about the error condition, call the RFmxSpecAn_GetError) function.<br><br>The general meaning of the status code is as follows:|

|**Value**|**Meaning**|
| :-: | :-: |
|0|Success|
|Positive Values|Warnings|
|Negative Values|Errors|

||||
| :- | :- | :- |
||||

# **RFmxSpecAn\_NFFetchColdSourcePower**
int32 \_\_stdcall RFmxSpecAn\_NFFetchColdSourcePower (niRFmxInstrHandle instrumentHandle, char selectorString[], float64 timeout, float64 coldSourcePower[], int32 arraySize, int32 \*actualArraySize);
## **Purpose**
Fetches the power measured by the analyzer when the cold source based noise figure (NF) measurement is performed.
## **Parameters**

|*Input*|||
| :- | :- | :- |
|Name|Type|Description|
|instrumentHandle|niRFmxInstrHandle|Identifies the RFmx session. You can obtain this parameter from the RFmxSpecAn_Initialize) function.|
|selectorString|char[]|Specifies a selector string) comprising of the signal name and result name. If you do not specify the signal name, the default signal instance is used. If you do not specify the result name, the default result instance is used. <br>Example:<br>""<br>"signal::sig1"<br>"result::r1"<br>"signal::sig1/result::r1"<br>You can use the RFmxSpecAn_BuildSignalString) function to build the selector string.|
|timeout|float64|Specifies the timeout, in seconds, for fetching the specified measurement. Set this value to an appropriate time, longer than expected for fetching the measurement. A value of -1 specifies that the function waits until the measurement is complete.|
|arraySize|int32|Specifies the size of the array. Set the **arraySize** parameter to 0 to get the size of all the arrays in the **actualArraySize** parameter.|
|*Output*|||
|Name|Type|Description|
|coldSourcePower|float64[]|Returns the array of powers measured at the frequencies specified by the RFMXSPECAN_ATTR_NF_FREQUENCY_LIST) attribute. This value is expressed in dBm. A valid result is returned only when you set the RFMXSPECAN_ATTR_NF_MEASUREMENT_METHOD) attribute to RFMXSPECAN\_VAL\_NF\_MEASUREMENT\_METHOD\_COLD\_SOURCE. |
|actualArraySize|int32\*|Returns the actual size of the array, if you pass NULL to all output array parameters, and set the **arraySize** parameter to 0.|
## **Return Value**

|Name|Type|Description|
| :- | :- | :- |
|status|int32|Returns the status code of this operation. The status code either indicates success or describes an error or warning condition. Examine the status code from each call to an RFmx function to determine if an error has occurred.<br><br>To obtain a text description of the status code and additional information about the error condition, call the RFmxSpecAn_GetError) function.<br><br>The general meaning of the status code is as follows:|

|**Value**|**Meaning**|
| :-: | :-: |
|0|Success|
|Positive Values|Warnings|
|Negative Values|Errors|

||||
| :- | :- | :- |
||||

# Phasenoise Fetch

# **RFmxSpecAn\_PhaseNoiseFetchCarrierMeasurement**
int32 \_\_stdcall RFmxSpecAn\_PhaseNoiseFetchCarrierMeasurement (niRFmxInstrHandle instrumentHandle, char selectorString[], float64 timeout, float64\* carrierFrequency, float64\* carrierPower);
## **Purpose**
Fetches the carrier measurement. 
## **Parameters**

|*Input*|||
| :- | :- | :- |
|Name|Type|Description|
|instrumentHandle|niRFmxInstrHandle|Identifies the RFmx session. You can obtain this parameter from the RFmxSpecAn_Initialize) function.|
|selectorString|char[]|Specifies a selector string) comprising of the signal name and result name. If you do not specify the signal name, the default signal instance is used. If you do not specify the result name, the default result instance is used. <br>Example:<br>""<br>"signal::sig1"<br>"result::r1"<br>"signal::sig1/result::r1"<br>You can use the RFmxSpecAn_BuildSignalString) function to build the selector string.|
|timeout|float64|Specifies the timeout, in seconds, for fetching the specified measurement. Set this value to an appropriate time, longer than expected for fetching the measurement. A value of -1 specifies that the function waits until the measurement is complete.|
|*Output*|||
|Name|Type|Description|
|carrierFrequency|float64\*|Returns the measured carrier power. This value is expressed in Hz. |
|carrierPower|float64\*|Returns the measured carrier frequency. This value is expressed in dBm. |
## **Return Value**

|Name|Type|Description|
| :- | :- | :- |
|status|int32|Returns the status code of this operation. The status code either indicates success or describes an error or warning condition. Examine the status code from each call to an RFmx function to determine if an error has occurred.<br><br>To obtain a text description of the status code and additional information about the error condition, call the RFmxSpecAn_GetError) function.<br><br>The general meaning of the status code is as follows:|

|**Value**|**Meaning**|
| :-: | :-: |
|0|Success|
|Positive Values|Warnings|
|Negative Values|Errors|

||||
| :- | :- | :- |
||||

# **RFmxSpecAn\_PhaseNoiseFetchSpotNoise**
int32 \_\_stdcall RFmxSpecAn\_PhaseNoiseFetchSpotNoise (niRFmxInstrHandle instrumentHandle, char selectorString[], float64 timeout, float64 spotPhaseNoise[], int32 arraySize, int32\* actualArraySize);
## **Purpose**
Fetches the spot noise. 
## **Parameters**

|*Input*|||
| :- | :- | :- |
|Name|Type|Description|
|instrumentHandle|niRFmxInstrHandle|Identifies the RFmx session. You can obtain this parameter from the RFmxSpecAn_Initialize) function.|
|selectorString|char[]|Specifies a selector string) comprising of the signal name and result name. If you do not specify the signal name, the default signal instance is used. If you do not specify the result name, the default result instance is used. <br>Example:<br>""<br>"signal::sig1"<br>"result::r1"<br>"signal::sig1/result::r1"<br>You can use the RFmxSpecAn_BuildSignalString) function to build the selector string.|
|timeout|float64|Specifies the timeout, in seconds, for fetching the specified measurement. Set this value to an appropriate time, longer than expected for fetching the measurement. A value of -1 specifies that the function waits until the measurement is complete.|
|arraySize|int32|Specifies the size of the array. Set the **arraySize** parameter to 0 to get the size of all the arrays in the **actualArraySize** parameter.|
|*Output*|||
|Name|Type|Description|
|spotPhaseNoise|float64[]|Returns the phase noise corresponding to the value of the RFMXSPECAN\_ATTR\_PHASENOISE\_SPOT\_NOISE\_FREQUENCY\_LIST attribute, by using the smoothed log plot trace.|
|actualArraySize|int32\*|Returns the actual size of the array, if you pass NULL to all output array parameters, and set the **arraySize** parameter to 0.|
## **Return Value**

|Name|Type|Description|
| :- | :- | :- |
|status|int32|Returns the status code of this operation. The status code either indicates success or describes an error or warning condition. Examine the status code from each call to an RFmx function to determine if an error has occurred.<br><br>To obtain a text description of the status code and additional information about the error condition, call the RFmxSpecAn_GetError) function.<br><br>The general meaning of the status code is as follows:|

|**Value**|**Meaning**|
| :-: | :-: |
|0|Success|
|Positive Values|Warnings|
|Negative Values|Errors|

||||
| :- | :- | :- |
||||

# **RFmxSpecAn\_PhaseNoiseFetchIntegratedNoise**
int32 \_\_stdcall RFmxSpecAn\_PhaseNoiseFetchIntegratedNoise (niRFmxInstrHandle instrumentHandle, char selectorString[], float64 timeout, float64 integratedPhaseNoise[], float64 residualPMInRadian[], float64 residualPMInDegree[], float64 residualFM[], float64 jitter[], int32 arraySize, int32\* actualArraySize);
## **Purpose**
Fetches the integrated noise measurement. 
## **Parameters**

|*Input*|||
| :- | :- | :- |
|Name|Type|Description|
|instrumentHandle|niRFmxInstrHandle|Identifies the RFmx session. You can obtain this parameter from the RFmxSpecAn_Initialize) function.|
|selectorString|char[]|Specifies a selector string) comprising of the signal name and result name. If you do not specify the signal name, the default signal instance is used. If you do not specify the result name, the default result instance is used. <br>Example:<br>""<br>"signal::sig1"<br>"result::r1"<br>"signal::sig1/result::r1"<br>You can use the RFmxSpecAn_BuildSignalString) function to build the selector string.|
|timeout|float64|Specifies the timeout, in seconds, for fetching the specified measurement. Set this value to an appropriate time, longer than expected for fetching the measurement. A value of -1 specifies that the function waits until the measurement is complete.|
|arraySize|int32|Specifies the size of the array. Set the **arraySize** parameter to 0 to get the size of all the arrays in the **actualArraySize** parameter.|
|*Output*|||
|Name|Type|Description|
|integratedPhaseNoise|float64[]|Returns the integrated phase noise. This value is expressed in dBc. |
|residualPMInRadian|float64[]|Returns the residual PM in radians. |
|residualPMInDegree|float64[]|Returns the residual PM. This value is expressed in degrees. |
|residualFM|float64[]|Returns the residual FM. This value is expressed in Hz. |
|jitter|float64[]|Returns the jitter. This value is expressed in seconds. |
|actualArraySize|int32\*|Returns the actual size of the array, if you pass NULL to all output array parameters, and set the **arraySize** parameter to 0.|
## **Return Value**

|Name|Type|Description|
| :- | :- | :- |
|status|int32|Returns the status code of this operation. The status code either indicates success or describes an error or warning condition. Examine the status code from each call to an RFmx function to determine if an error has occurred.<br><br>To obtain a text description of the status code and additional information about the error condition, call the RFmxSpecAn_GetError) function.<br><br>The general meaning of the status code is as follows:|

|**Value**|**Meaning**|
| :-: | :-: |
|0|Success|
|Positive Values|Warnings|
|Negative Values|Errors|

||||
| :- | :- | :- |
||||

# **RFmxSpecAn\_PhaseNoiseFetchMeasuredLogPlotTrace**
int32 \_\_stdcall RFmxSpecAn\_PhaseNoiseFetchMeasuredLogPlotTrace (niRFmxInstrHandle instrumentHandle, char selectorString[], float64 timeout, float32 frequency[], float32 measuredPhaseNoise[], int32 arraySize, int32\* actualArraySize);
## **Purpose**
Fetches the log plot trace.
## **Parameters**

|*Input*|||
| :- | :- | :- |
|Name|Type|Description|
|instrumentHandle|niRFmxInstrHandle|Identifies the RFmx session. You can obtain this parameter from the RFmxSpecAn_Initialize) function.|
|selectorString|char[]|Specifies a selector string) comprising of the signal name and result name. If you do not specify the signal name, the default signal instance is used. If you do not specify the result name, the default result instance is used. <br>Example:<br>""<br>"signal::sig1"<br>"result::r1"<br>"signal::sig1/result::r1"<br>You can use the RFmxSpecAn_BuildSignalString) function to build the selector string.|
|timeout|float64|Specifies the timeout, in seconds, for fetching the specified measurement. Set this value to an appropriate time, longer than expected for fetching the measurement. A value of -1 specifies that the function waits until the measurement is complete.|
|arraySize|int32|Specifies the size of the array. Set the **arraySize** parameter to 0 to get the size of all the arrays in the **actualArraySize** parameter.|
|*Output*|||
|Name|Type|Description|
|frequency|float32[]|Returns an array of the frequency offsets where phase noise has been measured.|
|measuredPhaseNoise|float32[]|Returns an array of measured phase noise at the frequency offset. This value is expressed in dBc/Hz. |
|actualArraySize|int32\*|Returns the actual size of the array, if you pass NULL to all output array parameters, and set the **arraySize** parameter to 0.|
## **Return Value**

|Name|Type|Description|
| :- | :- | :- |
|status|int32|Returns the status code of this operation. The status code either indicates success or describes an error or warning condition. Examine the status code from each call to an RFmx function to determine if an error has occurred.<br><br>To obtain a text description of the status code and additional information about the error condition, call the RFmxSpecAn_GetError) function.<br><br>The general meaning of the status code is as follows:|

|**Value**|**Meaning**|
| :-: | :-: |
|0|Success|
|Positive Values|Warnings|
|Negative Values|Errors|

||||
| :- | :- | :- |
||||

# **RFmxSpecAn\_PhaseNoiseFetchSmoothedLogPlotTrace**
int32 \_\_stdcall RFmxSpecAn\_PhaseNoiseFetchSmoothedLogPlotTrace (niRFmxInstrHandle instrumentHandle, char selectorString[], float64 timeout, float32 frequency[], float32 smoothedPhaseNoise[], int32 arraySize, int32\* actualArraySize);
## **Purpose**
Fetches the smoothened log plot trace.
## **Parameters**

|*Input*|||
| :- | :- | :- |
|Name|Type|Description|
|instrumentHandle|niRFmxInstrHandle|Identifies the RFmx session. You can obtain this parameter from the RFmxSpecAn_Initialize) function.|
|selectorString|char[]|Specifies a selector string) comprising of the signal name and result name. If you do not specify the signal name, the default signal instance is used. If you do not specify the result name, the default result instance is used. <br>Example:<br>""<br>"signal::sig1"<br>"result::r1"<br>"signal::sig1/result::r1"<br>You can use the RFmxSpecAn_BuildSignalString) function to build the selector string.|
|timeout|float64|Specifies the timeout, in seconds, for fetching the specified measurement. Set this value to an appropriate time, longer than expected for fetching the measurement. A value of -1 specifies that the function waits until the measurement is complete.|
|arraySize|int32|Specifies the size of the array. Set the **arraySize** parameter to 0 to get the size of all the arrays in the **actualArraySize** parameter.|
|*Output*|||
|Name|Type|Description|
|frequency|float32[]|Returns an array of the frequency offsets where phase noise has been measured.|
|smoothedPhaseNoise|float32[]|Returns an array of smoothed phase noise at the frequency offset. This value is expressed in dBc/Hz.|
|actualArraySize|int32\*|Returns the actual size of the array, if you pass NULL to all output array parameters, and set the **arraySize** parameter to 0.|
## **Return Value**

|Name|Type|Description|
| :- | :- | :- |
|status|int32|Returns the status code of this operation. The status code either indicates success or describes an error or warning condition. Examine the status code from each call to an RFmx function to determine if an error has occurred.<br><br>To obtain a text description of the status code and additional information about the error condition, call the RFmxSpecAn_GetError) function.<br><br>The general meaning of the status code is as follows:|

|**Value**|**Meaning**|
| :-: | :-: |
|0|Success|
|Positive Values|Warnings|
|Negative Values|Errors|

||||
| :- | :- | :- |
||||

# PAVT Fetch

# **RFmxSpecAn\_PAVTFetchPhaseAndAmplitude**
int32 \_\_stdcall RFmxSpecAn\_PAVTFetchPhaseAndAmplitude (niRFmxInstrHandle instrumentHandle, char selectorString[], float64 timeout, float64\* meanRelativePhase, float64\* meanRelativeAmplitude, float64\* meanAbsolutePhase, float64\* meanAbsoluteAmplitude);
## **Purpose**
Fetches the mean values of phase and amplitude of the segment.
Use "segment<*n*>" as the selector string to read results from this function.
## **Parameters**

|*Input*|||
| :- | :- | :- |
|Name|Type|Description|
|instrumentHandle|niRFmxInstrHandle|Identifies the RFmx session. You can obtain this parameter from the RFmxSpecAn_Initialize) function.|
|selectorString|char[]|Specifies a selector string) comprising of the signal name, result name, and segment number. If you do not specify the signal name, the default signal instance is used. If you do not specify the result name, the default result instance is used. The default value is "segment0". <br>Example:<br>"segment0"<br>"signal::sig1/segment0"<br>"result::r1/segment0"<br>"signal::sig1/result::r1/segment0"<br>You can use the RFmxSpecAn_BuildSegmentString) function to build the selector string.|
|timeout|float64|Specifies the timeout, in seconds, for fetching the specified measurement. Set this value to an appropriate time, longer than expected for fetching the measurement. A value of -1 specifies that the function waits until the measurement is complete.|
|*Output*|||
|Name|Type|Description|
|meanRelativePhase|float64\*|Returns the mean phase of the segment relative to the first segment of the measurement. This value is expressed in degrees. |
|meanRelativeAmplitude|float64\*|Returns the mean amplitude of the segment relative to the first segment of the measurement. This value is expressed in dB. |
|meanAbsolutePhase|float64\*|Returns the mean absolute phase of the segment. This value is expressed in degrees. |
|meanAbsoluteAmplitude|float64\*|Returns the mean absolute amplitude of the segment. This value is expressed in dBm. |
## **Return Value**

|Name|Type|Description|
| :- | :- | :- |
|status|int32|Returns the status code of this operation. The status code either indicates success or describes an error or warning condition. Examine the status code from each call to an RFmx function to determine if an error has occurred.<br><br>To obtain a text description of the status code and additional information about the error condition, call the RFmxSpecAn_GetError) function.<br><br>The general meaning of the status code is as follows:|

|**Value**|**Meaning**|
| :-: | :-: |
|0|Success|
|Positive Values|Warnings|
|Negative Values|Errors|

||||
| :- | :- | :- |
||||

# **RFmxSpecAn\_PAVTFetchPhaseAndAmplitudeArray**
int32 \_\_stdcall RFmxSpecAn\_PAVTFetchPhaseAndAmplitudeArray (niRFmxInstrHandle instrumentHandle, char selectorString[], float64 timeout, float64 meanRelativePhase[], float64 meanRelativeAmplitude[], float64 meanAbsolutePhase[], float64 meanAbsoluteAmplitude[], int32 arraySize, int32\* actualArraySize);
## **Purpose**
Fetches an array of mean values of phase and amplitude of the segments.
## **Parameters**

|*Input*|||
| :- | :- | :- |
|Name|Type|Description|
|instrumentHandle|niRFmxInstrHandle|Identifies the RFmx session. You can obtain this parameter from the RFmxSpecAn_Initialize) function.|
|selectorString|char[]|Specifies a selector string) comprising of the signal name and result name. If you do not specify the signal name, the default signal instance is used. If you do not specify the result name, the default result instance is used. The default value is "segment0".<br>Example:<br>""<br>"signal::sig1"<br>"result::r1"<br>"signal::sig1/result::r1"<br>You can use the RFmxSpecAn_BuildSignalString) function to build the selector string.|
|timeout|float64|Specifies the timeout, in seconds, for fetching the specified measurement. Set this value to an appropriate time, longer than expected for fetching the measurement. A value of -1 specifies that the function waits until the measurement is complete.|
|arraySize|int32|Specifies the size of the array. Set the **arraySize** parameter to 0 to get the size of all the arrays in the **actualArraySize** parameter.|
|*Output*|||
|Name|Type|Description|
|meanRelativePhase|float64[]|Returns an array of the mean phase of the segment relative to the first segment of the measurement. This value is expressed in degrees. |
|meanRelativeAmplitude|float64[]|Returns an array of the mean amplitude of the segment relative to the first segment of the measurement. This value is expressed in dB. |
|meanAbsolutePhase|float64[]|Returns an array of the mean absolute phase of the segment. This value is expressed in degrees. |
|meanAbsoluteAmplitude|float64[]|Returns an array of the mean absolute amplitude of the segment. This value is expressed in dBm. |
|actualArraySize|int32\*|Returns the actual size of the array, if you pass NULL to all output array parameters, and set the **arraySize** parameter to 0.|
## **Return Value**

|Name|Type|Description|
| :- | :- | :- |
|status|int32|Returns the status code of this operation. The status code either indicates success or describes an error or warning condition. Examine the status code from each call to an RFmx function to determine if an error has occurred.<br><br>To obtain a text description of the status code and additional information about the error condition, call the RFmxSpecAn_GetError) function.<br><br>The general meaning of the status code is as follows:|

|**Value**|**Meaning**|
| :-: | :-: |
|0|Success|
|Positive Values|Warnings|
|Negative Values|Errors|

||||
| :- | :- | :- |
||||

# **RFmxSpecAn\_PAVTFetchPhaseTrace**
int32 \_\_stdcall RFmxSpecAn\_PAVTFetchPhaseTrace (niRFmxInstrHandle instrumentHandle, char selectorString[], float64 timeout, int32 traceIndex, float64\* x0, float64\* dx, float32 phase[], int32 arraySize, int32\* actualArraySize);
## **Purpose**
Fetches the phase trace for the measurement.
## **Parameters**

|*Input*|||
| :- | :- | :- |
|Name|Type|Description|
|instrumentHandle|niRFmxInstrHandle|Identifies the RFmx session. You can obtain this parameter from the RFmxSpecAn_Initialize) function.|
|selectorString|char[]|Specifies a selector string) comprising of the signal name and result name. If you do not specify the signal name, the default signal instance is used. If you do not specify the result name, the default result instance is used. <br>Example:<br>""<br>"signal::sig1"<br>"result::r1"<br>"signal::sig1/result::r1"<br>You can use the RFmxSpecAn_BuildSignalString) function to build the selector string.|
|timeout|float64|Specifies the timeout, in seconds, for fetching the specified measurement. Set this value to an appropriate time, longer than expected for fetching the measurement. A value of -1 specifies that the function waits until the measurement is complete.|
|traceIndex|int32|Specifies the index of the trace to fetch. The traceIndex can range from 0 to (Number of carriers + 2\*Number of offsets).|
|arraySize|int32|Specifies the size of the array. Set the **arraySize** parameter to 0 to get the size of all the arrays in the **actualArraySize** parameter.|
|*Output*|||
|Name|Type|Description|
|x0|float64\*|Returns the start frequency, in Hz.|
|dx|float64\*|Returns the frequency bin spacing, in Hz.|
|phase|float32[]|Returns the phase values of the complex baseband samples, in degrees.|
|actualArraySize|int32\*|Returns the actual size of the array, if you pass NULL to all output array parameters, and set the **arraySize** parameter to 0.|
## **Return Value**

|Name|Type|Description|
| :- | :- | :- |
|status|int32|Returns the status code of this operation. The status code either indicates success or describes an error or warning condition. Examine the status code from each call to an RFmx function to determine if an error has occurred.<br><br>To obtain a text description of the status code and additional information about the error condition, call the RFmxSpecAn_GetError) function.<br><br>The general meaning of the status code is as follows:|

|**Value**|**Meaning**|
| :-: | :-: |
|0|Success|
|Positive Values|Warnings|
|Negative Values|Errors|

||||
| :- | :- | :- |
||||

# **RFmxSpecAn\_PAVTFetchAmplitudeTrace**
int32 \_\_stdcall RFmxSpecAn\_PAVTFetchAmplitudeTrace (niRFmxInstrHandle instrumentHandle, char selectorString[], float64 timeout, int32 traceIndex, float64\* x0, float64\* dx, float32 amplitude[], int32 arraySize, int32\* actualArraySize);
## **Purpose**
Fetches the amplitude trace for the measurement.
## **Parameters**

|*Input*|||
| :- | :- | :- |
|Name|Type|Description|
|instrumentHandle|niRFmxInstrHandle|Identifies the RFmx session. You can obtain this parameter from the RFmxSpecAn_Initialize) function.|
|selectorString|char[]|Specifies a selector string) comprising of the signal name and result name. If you do not specify the signal name, the default signal instance is used. If you do not specify the result name, the default result instance is used. <br>Example:<br>""<br>"signal::sig1"<br>"result::r1"<br>"signal::sig1/result::r1"<br>You can use the RFmxSpecAn_BuildSignalString) function to build the selector string.|
|timeout|float64|Specifies the timeout, in seconds, for fetching the specified measurement. Set this value to an appropriate time, longer than expected for fetching the measurement. A value of -1 specifies that the function waits until the measurement is complete.|
|traceIndex|int32|Specifies the index of the trace to fetch. The traceIndex can range from 0 to (Number of carriers + 2\*Number of offsets).|
|arraySize|int32|Specifies the size of the array. Set the **arraySize** parameter to 0 to get the size of all the arrays in the **actualArraySize** parameter.|
|*Output*|||
|Name|Type|Description|
|x0|float64\*|Returns the start frequency, in Hz.|
|dx|float64\*|Returns the frequency bin spacing, in Hz.|
|amplitude|float32[]|Returns the amplitude values of the complex baseband samples, in dBm.|
|actualArraySize|int32\*|Returns the actual size of the array, if you pass NULL to all output array parameters, and set the **arraySize** parameter to 0.|
## **Return Value**

|Name|Type|Description|
| :- | :- | :- |
|status|int32|Returns the status code of this operation. The status code either indicates success or describes an error or warning condition. Examine the status code from each call to an RFmx function to determine if an error has occurred.<br><br>To obtain a text description of the status code and additional information about the error condition, call the RFmxSpecAn_GetError) function.<br><br>The general meaning of the status code is as follows:|

|**Value**|**Meaning**|
| :-: | :-: |
|0|Success|
|Positive Values|Warnings|
|Negative Values|Errors|

||||
| :- | :- | :- |
||||


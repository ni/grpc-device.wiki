# AMPM Attributes
  - [**RFMXSPECAN\_ATTR\_AMPM\_MEASUREMENT\_ENABLED**](#RFMXSPECAN_ATTR_AMPM_MEASUREMENT_ENABLED)
  - [**Measurement Sample Rate**](#ampm-measurement-sample-rate)
    - [**RFMXSPECAN\_ATTR\_AMPM\_MEASUREMENT\_SAMPLE\_RATE\_MODE**](#RFMXSPECAN_ATTR_AMPM_MEASUREMENT_SAMPLE_RATE_MODE)
    - [**RFMXSPECAN\_ATTR\_AMPM\_MEASUREMENT\_SAMPLE\_RATE**](#RFMXSPECAN_ATTR_AMPM_MEASUREMENT_SAMPLE_RATE)
  - [**RFMXSPECAN\_ATTR\_AMPM\_MEASUREMENT\_INTERVAL**](#RFMXSPECAN_ATTR_AMPM_MEASUREMENT_INTERVAL)
  - [**RFMXSPECAN\_ATTR\_AMPM\_SIGNAL\_TYPE**](#RFMXSPECAN_ATTR_AMPM_SIGNAL_TYPE)
  - [**RFMXSPECAN\_ATTR\_AMPM\_SYNCHRONIZATION\_METHOD**](#RFMXSPECAN_ATTR_AMPM_SYNCHRONIZATION_METHOD)
  - [**Carrier**](#ampm-carrier)
    - [**RFMXSPECAN\_ATTR\_AMPM\_AUTO\_CARRIER\_DETECTION\_ENABLED**](#RFMXSPECAN_ATTR_AMPM_AUTO_CARRIER_DETECTION_ENABLED)
    - [**RFMXSPECAN\_ATTR\_AMPM\_NUMBER\_OF\_CARRIERS**](#RFMXSPECAN_ATTR_AMPM_NUMBER_OF_CARRIERS)
    - [**RFMXSPECAN\_ATTR\_AMPM\_CARRIER\_OFFSET**](#RFMXSPECAN_ATTR_AMPM_CARRIER_OFFSET)
    - [**RFMXSPECAN\_ATTR\_AMPM\_CARRIER\_BANDWIDTH**](#RFMXSPECAN_ATTR_AMPM_CARRIER_BANDWIDTH)
  - [**RFMXSPECAN\_ATTR\_AMPM\_DUT\_AVERAGE\_INPUT\_POWER**](#RFMXSPECAN_ATTR_AMPM_DUT_AVERAGE_INPUT_POWER)
  - [**AM To AM Curve Fit**](#ampm-amam-curve-fit)
    - [**RFMXSPECAN\_ATTR\_AMPM\_AM\_TO\_AM\_CURVE\_FIT\_ORDER**](#RFMXSPECAN_ATTR_AMPM_AM_TO_AM_CURVE_FIT_ORDER)
    - [**RFMXSPECAN\_ATTR\_AMPM\_AM\_TO\_AM\_CURVE\_FIT\_TYPE**](#RFMXSPECAN_ATTR_AMPM_AM_TO_AM_CURVE_FIT_TYPE)
  - [**AM To PM Curve Fit**](#ampm-ampm-curve-fit)
    - [**RFMXSPECAN\_ATTR\_AMPM\_AM\_TO\_PM\_CURVE\_FIT\_ORDER**](#RFMXSPECAN_ATTR_AMPM_AM_TO_PM_CURVE_FIT_ORDER)
    - [**RFMXSPECAN\_ATTR\_AMPM\_AM\_TO\_PM\_CURVE\_FIT\_TYPE**](#RFMXSPECAN_ATTR_AMPM_AM_TO_PM_CURVE_FIT_TYPE)
  - [**Threshold**](#ampm-threshold)
    - [**RFMXSPECAN\_ATTR\_AMPM\_THRESHOLD\_ENABLED**](#RFMXSPECAN_ATTR_AMPM_THRESHOLD_ENABLED)
    - [**RFMXSPECAN\_ATTR\_AMPM\_THRESHOLD\_TYPE**](#RFMXSPECAN_ATTR_AMPM_THRESHOLD_TYPE)
    - [**RFMXSPECAN\_ATTR\_AMPM\_THRESHOLD\_LEVEL**](#RFMXSPECAN_ATTR_AMPM_THRESHOLD_LEVEL)
  - [**RFMXSPECAN\_ATTR\_AMPM\_FREQUENCY\_OFFSET\_CORRECTION\_ENABLED**](#RFMXSPECAN_ATTR_AMPM_FREQUENCY_OFFSET_CORRECTION_ENABLED)
  - [**RFMXSPECAN\_ATTR\_AMPM\_IQ\_ORIGIN\_OFFSET\_CORRECTION\_ENABLED**](#RFMXSPECAN_ATTR_AMPM_IQ_ORIGIN_OFFSET_CORRECTION_ENABLED)
  - [**RFMXSPECAN\_ATTR\_AMPM\_AM\_TO\_AM\_ENABLED**](#RFMXSPECAN_ATTR_AMPM_AM_TO_AM_ENABLED)
  - [**RFMXSPECAN\_ATTR\_AMPM\_AM\_TO\_PM\_ENABLED**](#RFMXSPECAN_ATTR_AMPM_AM_TO_PM_ENABLED)
  - [**RFMXSPECAN\_ATTR\_AMPM\_EVM\_ENABLED**](#RFMXSPECAN_ATTR_AMPM_EVM_ENABLED)
  - [**Equalizer**](#ampm-equalizer)
    - [**RFMXSPECAN\_ATTR\_AMPM\_EQUALIZER\_MODE**](#RFMXSPECAN_ATTR_AMPM_EQUALIZER_MODE)
    - [**RFMXSPECAN\_ATTR\_AMPM\_EQUALIZER\_FILTER\_LENGTH**](#RFMXSPECAN_ATTR_AMPM_EQUALIZER_FILTER_LENGTH)
  - [**Averaging**](#ampm-averaging)
    - [**RFMXSPECAN\_ATTR\_AMPM\_AVERAGING\_ENABLED**](#RFMXSPECAN_ATTR_AMPM_AVERAGING_ENABLED)
    - [**RFMXSPECAN\_ATTR\_AMPM\_AVERAGING\_COUNT**](#RFMXSPECAN_ATTR_AMPM_AVERAGING_COUNT)
  - [**Compression Point**](#compression-point)
    - [**RFMXSPECAN\_ATTR\_AMPM\_COMPRESSION\_POINT\_ENABLED**](#RFMXSPECAN_ATTR_AMPM_COMPRESSION_POINT_ENABLED)
    - [**RFMXSPECAN\_ATTR\_AMPM\_COMPRESSION\_POINT\_LEVEL**](#RFMXSPECAN_ATTR_AMPM_COMPRESSION_POINT_LEVEL)
  - [**RFMXSPECAN\_ATTR\_AMPM\_MAXIMUM\_TIMING\_ERROR**](#RFMXSPECAN_ATTR_AMPM_MAXIMUM_TIMING_ERROR)
  - [**RFMXSPECAN\_ATTR\_AMPM\_REFERENCE\_POWER\_TYPE**](#RFMXSPECAN_ATTR_AMPM_REFERENCE_POWER_TYPE)
  - [**RFMXSPECAN\_ATTR\_AMPM\_ALL\_TRACES\_ENABLED**](#RFMXSPECAN_ATTR_AMPM_ALL_TRACES_ENABLED)
  - [**RFMXSPECAN\_ATTR\_AMPM\_NUMBER\_OF\_ANALYSIS\_THREADS**](#RFMXSPECAN_ATTR_AMPM_NUMBER_OF_ANALYSIS_THREADS)
  - [**Results**](#ampm-results)
    - [**RFMXSPECAN\_ATTR\_AMPM\_RESULTS\_MEAN\_LINEAR\_GAIN**](#RFMXSPECAN_ATTR_AMPM_RESULTS_MEAN_LINEAR_GAIN)
    - [**RFMXSPECAN\_ATTR\_AMPM\_RESULTS\_1\_DB\_COMPRESSION\_POINT**](#RFMXSPECAN_ATTR_AMPM_RESULTS_1_DB_COMPRESSION_POINT)
    - [**RFMXSPECAN\_ATTR\_AMPM\_RESULTS\_INPUT\_COMPRESSION\_POINT**](#RFMXSPECAN_ATTR_AMPM_RESULTS_INPUT_COMPRESSION_POINT)
    - [**RFMXSPECAN\_ATTR\_AMPM\_RESULTS\_OUTPUT\_COMPRESSION\_POINT**](#RFMXSPECAN_ATTR_AMPM_RESULTS_OUTPUT_COMPRESSION_POINT)
    - [**RFMXSPECAN\_ATTR\_AMPM\_RESULTS\_MEAN\_RMS\_EVM**](#RFMXSPECAN_ATTR_AMPM_RESULTS_MEAN_RMS_EVM)
    - [**RFMXSPECAN\_ATTR\_AMPM\_RESULTS\_GAIN\_ERROR\_RANGE**](#RFMXSPECAN_ATTR_AMPM_RESULTS_GAIN_ERROR_RANGE)
    - [**RFMXSPECAN\_ATTR\_AMPM\_RESULTS\_PHASE\_ERROR\_RANGE**](#RFMXSPECAN_ATTR_AMPM_RESULTS_PHASE_ERROR_RANGE)
    - [**RFMXSPECAN\_ATTR\_AMPM\_RESULTS\_MEAN\_PHASE\_ERROR**](#RFMXSPECAN_ATTR_AMPM_RESULTS_MEAN_PHASE_ERROR)
    - [**RFMXSPECAN\_ATTR\_AMPM\_RESULTS\_AM\_TO\_AM\_CURVE\_FIT\_RESIDUAL**](#RFMXSPECAN_ATTR_AMPM_RESULTS_AM_TO_AM_CURVE_FIT_RESIDUAL)
    - [**RFMXSPECAN\_ATTR\_AMPM\_RESULTS\_AM\_TO\_PM\_CURVE\_FIT\_RESIDUAL**](#RFMXSPECAN_ATTR_AMPM_RESULTS_AM_TO_PM_CURVE_FIT_RESIDUAL)
# **RFMXSPECAN\_ATTR\_AMPM\_MEASUREMENT\_ENABLED**

|**Data Type:**|int32|
| :- | :- |
|**Access:**|read/write|
|**Functions:**|RFmxSpecAn\_SetAttributeI32<br>RFmxSpecAn\_GetAttributeI32|
|**Description:**|Specifies whether to enable the AMPM measurement.<br><br>You do not need to use a selector string to configure or read this attribute for the default signal instance. Refer to the Selector Strings topic for information about the string syntax for named signals.<br><br>The default value is RFMXSPECAN\_VAL\_FALSE.<br><br>Get Function: RFmxSpecAn\_AMPMGetMeasurementEnabled<br>Set Function: RFmxSpecAn\_AMPMSetMeasurementEnabled|

# AMPM Measurement Sample Rate

# **RFMXSPECAN\_ATTR\_AMPM\_MEASUREMENT\_SAMPLE\_RATE\_MODE**

|**Data Type:**|int32|
| :- | :- |
|**Access:**|read/write|
|**Functions:**|RFmxSpecAn\_SetAttributeI32<br>RFmxSpecAn\_GetAttributeI32|
|**Description:**|Specifies whether the acquisition sample rate is based on the reference waveform.<br><br>You do not need to use a selector string to configure or read this attribute for the default signal instance. Refer to the Selector Strings topic for information about the string syntax for named signals.<br><br>The default value is RFMXSPECAN\_VAL\_AMPM\_MEASUREMENT\_SAMPLE\_RATE\_MODE\_REFERENCE\_WAVEFORM.<br><br>Get Function: RFmxSpecAn\_AMPMGetMeasurementSampleRateMode<br>Set Function: RFmxSpecAn\_AMPMSetMeasurementSampleRateMode|
|**Values:**||

|RFMXSPECAN\_VAL\_AMPM\_MEASUREMENT\_SAMPLE\_RATE\_MODE\_USER (0)|The acquisition sample rate is defined by the value of the RFMXSPECAN\_ATTR\_AMPM\_MEASUREMENT\_SAMPLE\_RATE attribute. |
| :- | :- |
|RFMXSPECAN\_VAL\_AMPM\_MEASUREMENT\_SAMPLE\_RATE\_MODE\_REFERENCE\_WAVEFORM (1)|The acquisition sample rate is set to match the sample rate of the reference waveform. |

|||
| :- | :- |

# **RFMXSPECAN\_ATTR\_AMPM\_MEASUREMENT\_SAMPLE\_RATE**

|**Data Type:**|float64|
| :- | :- |
|**Access:**|read/write|
|**Functions:**|RFmxSpecAn\_SetAttributeF64<br>RFmxSpecAn\_GetAttributeF64|
|**Description:**|Specifies the acquisition sample rate when you set the RFMXSPECAN\_ATTR\_AMPM\_MEASUREMENT\_SAMPLE\_RATE\_MODE attribute to RFMXSPECAN\_VAL\_AMPM\_MEASUREMENT\_SAMPLE\_RATE\_MODE\_USER. This value is expressed in samples per second (S/s).<br><br>You do not need to use a selector string to configure or read this attribute for the default signal instance. Refer to the Selector Strings topic for information about the string syntax for named signals.<br><br>The default value is 120,000,000.<br><br>Get Function: RFmxSpecAn\_AMPMGetMeasurementSampleRate<br>Set Function: RFmxSpecAn\_AMPMSetMeasurementSampleRate|

# **RFMXSPECAN\_ATTR\_AMPM\_MEASUREMENT\_INTERVAL**

|**Data Type:**|float64|
| :- | :- |
|**Access:**|read/write|
|**Functions:**|RFmxSpecAn\_SetAttributeF64<br>RFmxSpecAn\_GetAttributeF64|
|**Description:**|Specifies the duration of the reference waveform considered for the AMPM measurement. When the reference waveform contains an idle duration, the AMPM measurement neglects the idle samples in the reference waveform leading up to the start of the first active portion of the reference waveform. This value is expressed in seconds.<br><br>You do not need to use a selector string to configure or read this attribute for the default signal instance. Refer to the Selector Strings topic for information about the string syntax for named signals.<br><br>The default value is 100E-6.<br><br>Get Function: RFmxSpecAn\_AMPMGetMeasurementInterval<br>Set Function: RFmxSpecAn\_AMPMSetMeasurementInterval|

# **RFMXSPECAN\_ATTR\_AMPM\_SIGNAL\_TYPE**

|**Data Type:**|int32|
| :- | :- |
|**Access:**|read/write|
|**Functions:**|RFmxSpecAn\_SetAttributeI32<br>RFmxSpecAn\_GetAttributeI32|
|**Description:**|Specifies whether the reference waveform is a modulated signal or a combination of one or more sinusoidal signals. To time-align the sinusoidal reference waveform to the acquired signal, set the RFMXSPECAN\_ATTR\_AMPM\_SIGNAL\_TYPE attribute to Tones, which switches the AMPM measurement alignment algorithm.<br><br>You do not need to use a selector string to configure or read this attribute for the default signal instance. Refer to the Selector Strings topic for information about the string syntax for named signals.<br><br>The default value is RFMXSPECAN\_VAL\_AMPM\_SIGNAL\_TYPE\_MODULATED.<br><br>Get Function: RFmxSpecAn\_AMPMGetSignalType<br>Set Function: RFmxSpecAn\_AMPMSetSignalType|
|**Values:**||

|RFMXSPECAN\_VAL\_AMPM\_SIGNAL\_TYPE\_MODULATED (0)|The reference waveform is a cellular or connectivity standard signal. |
| :- | :- |
|RFMXSPECAN\_VAL\_AMPM\_SIGNAL\_TYPE\_TONES (1)|The reference waveform is a continuous signal comprising of one or more tones. |

|||
| :- | :- |

# **RFMXSPECAN\_ATTR\_AMPM\_SYNCHRONIZATION\_METHOD**

|**Data Type:**|int32|
| :- | :- |
|**Access:**|read/write|
|**Functions:**|RFmxSpecAn\_SetAttributeI32<br>RFmxSpecAn\_GetAttributeI32|
|**Description:**|Specifies the method used for synchronization of acquired waveform with reference waveform.<br><br>You do not need to use a selector string to configure or read this attribute for the default signal instance. Refer to the Selector Strings topic for information about the string syntax for named signals.<br><br>The default value is RFMXSPECAN\_VAL\_AMPM\_SYNCHRONIZATION\_METHOD\_DIRECT.<br><br>Get Function: RFmxSpecAn\_AMPMGetSynchronizationMethod<br>Set Function: RFmxSpecAn\_AMPMSetSynchronizationMethod|
|**Values:**||

|RFMXSPECAN\_VAL\_AMPM\_SYNCHRONIZATION\_METHOD\_DIRECT (1)|Synchronizes the acquired and reference waveforms assuming that sample rate is sufficient to prevent aliasing in intermediate operations. This method is recommended when the measurement sampling rate is high. |
| :- | :- |
|RFMXSPECAN\_VAL\_AMPM\_SYNCHRONIZATION\_METHOD\_ALIAS\_PROTECTED (2)|Synchronizes the acquired and reference waveforms while ascertaining that intermediate operations are not impacted by aliasing. This method is recommended for non-contiguous carriers separated by a large gap, and/or when the measurement sampling rate is low. Refer to AMPM concept help for more information. |

|||
| :- | :- |

# AMPM Carrier

# **RFMXSPECAN\_ATTR\_AMPM\_AUTO\_CARRIER\_DETECTION\_ENABLED**

|**Data Type:**|int32|
| :- | :- |
|**Access:**|read/write|
|**Functions:**|RFmxSpecAn\_SetAttributeI32<br>RFmxSpecAn\_GetAttributeI32|
|**Description:**|Specifies if auto detection of carrier offset and carrier bandwidth is enabled.<br><br>You do not need to use a selector string to configure or read this attribute for the default signal instance. Refer to the Selector Strings topic for information about the string syntax for named signals.<br><br>The default value is RFMXSPECAN\_VAL\_AMPM\_AUTO\_CARRIER\_DETECTION\_ENABLED\_TRUE.<br><br>Get Function: RFmxSpecAn\_AMPMGetAutoCarrierDetectionEnabled<br>Set Function: RFmxSpecAn\_AMPMSetAutoCarrierDetectionEnabled|
|**Values:**||

|RFMXSPECAN\_VAL\_AMPM\_AUTO\_CARRIER\_DETECTION\_ENABLED\_FALSE (0)|Disables auto detection of carrier offset and carrier bandwidth. |
| :- | :- |
|RFMXSPECAN\_VAL\_AMPM\_AUTO\_CARRIER\_DETECTION\_ENABLED\_TRUE (1)|Enables auto detection of carrier offset and carrier bandwidth. |

|||
| :- | :- |

# **RFMXSPECAN\_ATTR\_AMPM\_NUMBER\_OF\_CARRIERS**

|**Data Type:**|int32|
| :- | :- |
|**Access:**|read/write|
|**Functions:**|RFmxSpecAn\_SetAttributeI32<br>RFmxSpecAn\_GetAttributeI32|
|**Description:**|Specifies the number of carriers in the reference waveform when you set the RFMXSPECAN\_ATTR\_AMPM\_AUTO\_CARRIER\_DETECTION\_ENABLED attribute to RFMXSPECAN\_VAL\_AMPM\_AUTO\_CARRIER\_DETECTION\_ENABLED\_FALSE.<br><br>You do not need to use a selector string to configure or read this attribute for the default signal instance. Refer to the Selector Strings topic for information about the string syntax for named signals.<br><br>The default value is 1.<br><br>Get Function: RFmxSpecAn\_AMPMGetNumberOfCarriers<br>Set Function: RFmxSpecAn\_AMPMSetNumberOfCarriers|

# **RFMXSPECAN\_ATTR\_AMPM\_CARRIER\_OFFSET**

|**Data Type:**|float64|
| :- | :- |
|**Access:**|read/write|
|**Functions:**|RFmxSpecAn\_SetAttributeF64<br>RFmxSpecAn\_GetAttributeF64|
|**Description:**|Specifies the carrier offset when you set the RFMXSPECAN\_ATTR\_AMPM\_AUTO\_CARRIER\_DETECTION\_ENABLED attribute to RFMXSPECAN\_VAL\_AMPM\_AUTO\_CARRIER\_DETECTION\_ENABLED\_FALSE. This value is expressed in Hz.<br><br>Use 'carrier(n)' as the selector string to configure or read this attribute.<br><br>The default value is 0.<br><br>Get Function: RFmxSpecAn\_AMPMGetCarrierOffset<br>Set Function: RFmxSpecAn\_AMPMSetCarrierOffset|

# **RFMXSPECAN\_ATTR\_AMPM\_CARRIER\_BANDWIDTH**

|**Data Type:**|float64|
| :- | :- |
|**Access:**|read/write|
|**Functions:**|RFmxSpecAn\_SetAttributeF64<br>RFmxSpecAn\_GetAttributeF64|
|**Description:**|Specifies the carrier bandwidth when you set the RFMXSPECAN\_ATTR\_AMPM\_AUTO\_CARRIER\_DETECTION\_ENABLED attribute to RFMXSPECAN\_VAL\_AMPM\_AUTO\_CARRIER\_DETECTION\_ENABLED\_FALSE. This value is expressed in Hz.<br><br>Use 'carrier(n)' as the selector string to configure or read this attribute.<br><br>The default value is 20 MHz.<br><br>Get Function: RFmxSpecAn\_AMPMGetCarrierBandwidth<br>Set Function: RFmxSpecAn\_AMPMSetCarrierBandwidth|

# **RFMXSPECAN\_ATTR\_AMPM\_DUT\_AVERAGE\_INPUT\_POWER**

|**Data Type:**|float64|
| :- | :- |
|**Access:**|read/write|
|**Functions:**|RFmxSpecAn\_SetAttributeF64<br>RFmxSpecAn\_GetAttributeF64|
|**Description:**|Specifies the average power of the signal at the input port of the device under test. This value is expressed in dBm.<br><br>You do not need to use a selector string to configure or read this attribute for the default signal instance. Refer to the Selector Strings topic for information about the string syntax for named signals.<br><br>The default value is -20 dBm.<br><br>Get Function: RFmxSpecAn\_AMPMGetDUTAverageInputPower<br>Set Function: RFmxSpecAn\_AMPMSetDUTAverageInputPower|

# AMPM Amam Curve Fit

# **RFMXSPECAN\_ATTR\_AMPM\_AM\_TO\_AM\_CURVE\_FIT\_ORDER**

|**Data Type:**|int32|
| :- | :- |
|**Access:**|read/write|
|**Functions:**|RFmxSpecAn\_SetAttributeI32<br>RFmxSpecAn\_GetAttributeI32|
|**Description:**|Specifies the degree of the polynomial used to approximate the AM-to-AM characteristic of the device under test (DUT).<br><br>You do not need to use a selector string to configure or read this attribute for the default signal instance. Refer to the Selector Strings topic for information about the string syntax for named signals.<br><br>The default value is 7.<br><br>Get Function: RFmxSpecAn\_AMPMGetAMToAMCurveFitOrder<br>Set Function: RFmxSpecAn\_AMPMSetAMToAMCurveFitOrder|

# **RFMXSPECAN\_ATTR\_AMPM\_AM\_TO\_AM\_CURVE\_FIT\_TYPE**

|**Data Type:**|int32|
| :- | :- |
|**Access:**|read/write|
|**Functions:**|RFmxSpecAn\_SetAttributeI32<br>RFmxSpecAn\_GetAttributeI32|
|**Description:**|Specifies the polynomial approximation cost-function of the device under test AM-to-AM characteristic.<br><br>You do not need to use a selector string to configure or read this attribute for the default signal instance. Refer to the Selector Strings topic for information about the string syntax for named signals.<br><br>The default value is RFMXSPECAN\_VAL\_AMPM\_AM\_TO\_AM\_CURVE\_FIT\_TYPE\_LEAST\_ABSOLUTE\_RESIDUAL.<br><br>Get Function: RFmxSpecAn\_AMPMGetAMToAMCurveFitType<br>Set Function: RFmxSpecAn\_AMPMSetAMToAMCurveFitType|
|**Values:**||

|RFMXSPECAN\_VAL\_AMPM\_AM\_TO\_AM\_CURVE\_FIT\_TYPE\_LEAST\_SQUARE (0)|The measurement minimizes the energy of the polynomial approximation error. |
| :- | :- |
|RFMXSPECAN\_VAL\_AMPM\_AM\_TO\_AM\_CURVE\_FIT\_TYPE\_LEAST\_ABSOLUTE\_RESIDUAL (1)|The measurement minimizes the magnitude of the polynomial approximation error. |
|RFMXSPECAN\_VAL\_AMPM\_AM\_TO\_AM\_CURVE\_FIT\_TYPE\_BISQUARE (2)|The measurement excludes the effect of data outliers while minimizing the energy of the polynomial approximation error. |

|||
| :- | :- |

# AMPM AMPM Curve Fit

# **RFMXSPECAN\_ATTR\_AMPM\_AM\_TO\_PM\_CURVE\_FIT\_ORDER**

|**Data Type:**|int32|
| :- | :- |
|**Access:**|read/write|
|**Functions:**|RFmxSpecAn\_SetAttributeI32<br>RFmxSpecAn\_GetAttributeI32|
|**Description:**|Specifies the degree of the polynomial used to approximate the AM-to-PM characteristic of the device under test.<br><br>You do not need to use a selector string to configure or read this attribute for the default signal instance. Refer to the Selector Strings topic for information about the string syntax for named signals.<br><br>The default value is 7.<br><br>Get Function: RFmxSpecAn\_AMPMGetAMToPMCurveFitOrder<br>Set Function: RFmxSpecAn\_AMPMSetAMToPMCurveFitOrder|

# **RFMXSPECAN\_ATTR\_AMPM\_AM\_TO\_PM\_CURVE\_FIT\_TYPE**

|**Data Type:**|int32|
| :- | :- |
|**Access:**|read/write|
|**Functions:**|RFmxSpecAn\_SetAttributeI32<br>RFmxSpecAn\_GetAttributeI32|
|**Description:**|Specifies the polynomial approximation cost-function of the device under test AM-to-PM characteristic.<br><br>You do not need to use a selector string to configure or read this attribute for the default signal instance. Refer to the Selector Strings topic for information about the string syntax for named signals.<br><br>The default value is RFMXSPECAN\_VAL\_AMPM\_AM\_TO\_PM\_CURVE\_FIT\_TYPE\_LEAST\_ABSOLUTE\_RESIDUAL.<br><br>Get Function: RFmxSpecAn\_AMPMGetAMToPMCurveFitType<br>Set Function: RFmxSpecAn\_AMPMSetAMToPMCurveFitType|
|**Values:**||

|RFMXSPECAN\_VAL\_AMPM\_AM\_TO\_PM\_CURVE\_FIT\_TYPE\_LEAST\_SQUARE (0)|The measurement minimizes the energy of the polynomial approximation error. |
| :- | :- |
|RFMXSPECAN\_VAL\_AMPM\_AM\_TO\_PM\_CURVE\_FIT\_TYPE\_LEAST\_ABSOLUTE\_RESIDUAL (1)|The measurement minimizes the magnitude of the polynomial approximation error. |
|RFMXSPECAN\_VAL\_AMPM\_AM\_TO\_PM\_CURVE\_FIT\_TYPE\_BISQUARE (2)|The measurement excludes the effect of data outliers while minimizing the energy of the polynomial approximation error. |

|||
| :- | :- |

# AMPM Threshold

# **RFMXSPECAN\_ATTR\_AMPM\_THRESHOLD\_ENABLED**

|**Data Type:**|int32|
| :- | :- |
|**Access:**|read/write|
|**Functions:**|RFmxSpecAn\_SetAttributeI32<br>RFmxSpecAn\_GetAttributeI32|
|**Description:**|Specifies whether to enable thresholding of the acquired samples used for the AMPM measurement.<br><br>You do not need to use a selector string to configure or read this attribute for the default signal instance. Refer to the Selector Strings topic for information about the string syntax for named signals.<br><br>The default value is RFMXSPECAN\_VAL\_AMPM\_THRESHOLD\_ENABLED\_TRUE.<br><br>Get Function: RFmxSpecAn\_AMPMGetThresholdEnabled<br>Set Function: RFmxSpecAn\_AMPMSetThresholdEnabled|
|**Values:**||

|RFMXSPECAN\_VAL\_AMPM\_THRESHOLD\_ENABLED\_FALSE (0)|All samples are considered for the AMPM measurement. |
| :- | :- |
|RFMXSPECAN\_VAL\_AMPM\_THRESHOLD\_ENABLED\_TRUE (1)|Samples above the threshold level specified in the RFMXSPECAN\_ATTR\_AMPM\_THRESHOLD\_LEVEL attribute are considered for the AMPM measurement. |

|||
| :- | :- |

# **RFMXSPECAN\_ATTR\_AMPM\_THRESHOLD\_TYPE**

|**Data Type:**|int32|
| :- | :- |
|**Access:**|read/write|
|**Functions:**|RFmxSpecAn\_SetAttributeI32<br>RFmxSpecAn\_GetAttributeI32|
|**Description:**|Specifies the reference for the power level used for thresholding.<br><br>You do not need to use a selector string to configure or read this attribute for the default signal instance. Refer to the Selector Strings topic for information about the string syntax for named signals.<br><br>The default value is RFMXSPECAN\_VAL\_AMPM\_THRESHOLD\_TYPE\_RELATIVE.<br><br>Get Function: RFmxSpecAn\_AMPMGetThresholdType<br>Set Function: RFmxSpecAn\_AMPMSetThresholdType|
|**Values:**||

|RFMXSPECAN\_VAL\_AMPM\_THRESHOLD\_TYPE\_RELATIVE (0)|The threshold is relative to the peak power of the acquired samples. |
| :- | :- |
|RFMXSPECAN\_VAL\_AMPM\_THRESHOLD\_TYPE\_ABSOLUTE (1)|The threshold is the absolute power, in dBm. |

|||
| :- | :- |

# **RFMXSPECAN\_ATTR\_AMPM\_THRESHOLD\_LEVEL**

|**Data Type:**|float64|
| :- | :- |
|**Access:**|read/write|
|**Functions:**|RFmxSpecAn\_SetAttributeF64<br>RFmxSpecAn\_GetAttributeF64|
|**Description:**|Specifies either the relative or absolute threshold power level, based on the value of the RFMXSPECAN\_ATTR\_AMPM\_THRESHOLD\_TYPE attribute.<br><br>You do not need to use a selector string to configure or read this attribute for the default signal instance. Refer to the Selector Strings topic for information about the string syntax for named signals.<br><br>The default value is -20 dB.<br><br>Get Function: RFmxSpecAn\_AMPMGetThresholdLevel<br>Set Function: RFmxSpecAn\_AMPMSetThresholdLevel|

# **RFMXSPECAN\_ATTR\_AMPM\_FREQUENCY\_OFFSET\_CORRECTION\_ENABLED**

|**Data Type:**|int32|
| :- | :- |
|**Access:**|read/write|
|**Functions:**|RFmxSpecAn\_SetAttributeI32<br>RFmxSpecAn\_GetAttributeI32|
|**Description:**|Enables frequency offset correction for the measurement.<br><br>You do not need to use a selector string to configure or read this attribute for the default signal instance. Refer to the Selector Strings topic for information about the string syntax for named signals.<br><br>The default value is RFMXSPECAN\_VAL\_AMPM\_FREQUENCY\_OFFSET\_CORRECTION\_ENABLED\_TRUE.<br><br>Get Function: RFmxSpecAn\_AMPMGetFrequencyOffsetCorrectionEnabled<br>Set Function: RFmxSpecAn\_AMPMSetFrequencyOffsetCorrectionEnabled|
|**Values:**||

|RFMXSPECAN\_VAL\_AMPM\_FREQUENCY\_OFFSET\_CORRECTION\_ENABLED\_FALSE (0)|The measurement does not perform frequency offset correction. |
| :- | :- |
|RFMXSPECAN\_VAL\_AMPM\_FREQUENCY\_OFFSET\_CORRECTION\_ENABLED\_TRUE (1)|The measurement computes and corrects any frequency offset between the reference and the acquired waveforms. |

|||
| :- | :- |

# **RFMXSPECAN\_ATTR\_AMPM\_IQ\_ORIGIN\_OFFSET\_CORRECTION\_ENABLED**

|**Data Type:**|int32|
| :- | :- |
|**Access:**|read/write|
|**Functions:**|RFmxSpecAn\_SetAttributeI32<br>RFmxSpecAn\_GetAttributeI32|
|**Description:**|Enables IQ origin offset correction for the measurement.<br><br>When you set this attribute is set to True, the measurement computes and corrects any origin offset between the reference and the acquired waveforms. When you set this attribute to False, origin offset correction is not performed.<br><br>The default value is RFMXSPECAN\_VAL\_AMPM\_IQ\_ORIGIN\_OFFSET\_CORRECTION\_ENABLED\_TRUE.<br><br>Get Function: RFmxSpecAn\_AMPMGetIQOriginOffsetCorrectionEnabled<br>Set Function: RFmxSpecAn\_AMPMSetIQOriginOffsetCorrectionEnabled|
|**Values:**||

|RFMXSPECAN\_VAL\_AMPM\_IQ\_ORIGIN\_OFFSET\_CORRECTION\_ENABLED\_FALSE (0)|Disables IQ origin offset correction. |
| :- | :- |
|RFMXSPECAN\_VAL\_AMPM\_IQ\_ORIGIN\_OFFSET\_CORRECTION\_ENABLED\_TRUE (1)|Enables IQ origin offset correction. |

|||
| :- | :- |

# **RFMXSPECAN\_ATTR\_AMPM\_AM\_TO\_AM\_ENABLED**

|**Data Type:**|int32|
| :- | :- |
|**Access:**|read/write|
|**Functions:**|RFmxSpecAn\_SetAttributeI32<br>RFmxSpecAn\_GetAttributeI32|
|**Description:**|Specifies whether to enable the results that rely on the AM to AM characteristics.<br><br>You do not need to use a selector string to configure or read this attribute for the default signal instance. Refer to the Selector Strings topic for information about the string syntax for named signals.<br><br>The default value is RFMXSPECAN\_VAL\_AMPM\_AM\_TO\_AM\_ENABLED\_TRUE.<br><br>Get Function: RFmxSpecAn\_AMPMGetAMToAMEnabled<br>Set Function: RFmxSpecAn\_AMPMSetAMToAMEnabled|
|**Values:**||

|RFMXSPECAN\_VAL\_AMPM\_AM\_TO\_AM\_ENABLED\_FALSE (0)|Disables the computation of following scalar results and traces. Empty array is returned if the disabled result is an array. NaN is returned otherwise. The following scalar results are disabled: RFMXSPECAN\_ATTR\_AMPM\_RESULTS\_MEAN\_LINEAR\_GAIN RFMXSPECAN\_ATTR\_AMPM\_RESULTS\_1\_DB\_COMPRESSION\_POINT RFMXSPECAN\_ATTR\_AMPM\_RESULTS\_INPUT\_COMPRESSION\_POINT RFMXSPECAN\_ATTR\_AMPM\_RESULTS\_OUTPUT\_COMPRESSION\_POINT RFMXSPECAN\_ATTR\_AMPM\_RESULTS\_GAIN\_ERROR\_RANGE RFMXSPECAN\_ATTR\_AMPM\_RESULTS\_AM\_TO\_AM\_CURVE\_FIT\_RESIDUAL RFMXSPECAN\_ATTR\_AMPM\_RESULTS\_AM\_TO\_AM\_CURVE\_FIT\_COEFFICIENTS The following traces are disabled: Measured AM to AM Curve Fit AM to AM Relative Power Trace |
| :- | :- |
|RFMXSPECAN\_VAL\_AMPM\_AM\_TO\_AM\_ENABLED\_TRUE (1)|Enables the computation of AM to AM results and traces. |

|||
| :- | :- |

# **RFMXSPECAN\_ATTR\_AMPM\_AM\_TO\_PM\_ENABLED**

|**Data Type:**|int32|
| :- | :- |
|**Access:**|read/write|
|**Functions:**|RFmxSpecAn\_SetAttributeI32<br>RFmxSpecAn\_GetAttributeI32|
|**Description:**|Specifies whether to enable the results that rely on AM to PM characteristics.<br><br>You do not need to use a selector string to configure or read this attribute for the default signal instance. Refer to the Selector Strings topic for information about the string syntax for named signals.<br><br>The default value is RFMXSPECAN\_VAL\_AMPM\_AM\_TO\_PM\_ENABLED\_TRUE.<br><br>Get Function: RFmxSpecAn\_AMPMGetAMToPMEnabled<br>Set Function: RFmxSpecAn\_AMPMSetAMToPMEnabled|
|**Values:**||

|RFMXSPECAN\_VAL\_AMPM\_AM\_TO\_PM\_ENABLED\_FALSE (0)|Disables the computation of following scalar results and traces. Empty array is returned if the disabled result is an array. NaN is returned otherwise. The following scalar results are disabled: RFMXSPECAN\_ATTR\_AMPM\_RESULTS\_MEAN\_PHASE\_ERROR RFMXSPECAN\_ATTR\_AMPM\_RESULTS\_PHASE\_ERROR\_RANGE RFMXSPECAN\_ATTR\_AMPM\_RESULTS\_AM\_TO\_PM\_CURVE\_FIT\_RESIDUAL AMPM Results AM to PM Curve Fit Coefficients The following traces are disabled: Measured AM to PM Curve Fit AM to PM Relative Phase Trace |
| :- | :- |
|RFMXSPECAN\_VAL\_AMPM\_AM\_TO\_PM\_ENABLED\_TRUE (1)|Enables the computation of AM to PM results and traces. |

|||
| :- | :- |

# **RFMXSPECAN\_ATTR\_AMPM\_EVM\_ENABLED**

|**Data Type:**|int32|
| :- | :- |
|**Access:**|read/write|
|**Functions:**|RFmxSpecAn\_SetAttributeI32<br>RFmxSpecAn\_GetAttributeI32|
|**Description:**|Specifies whether to enable the RFMXSPECAN\_ATTR\_AMPM\_RESULTS\_MEAN\_RMS\_EVM attribute.<br><br>You do not need to use a selector string to configure or read this attribute for the default signal instance. Refer to the Selector Strings topic for information about the string syntax for named signals.<br><br>The default value is RFMXSPECAN\_VAL\_AMPM\_EVM\_ENABLED\_TRUE.<br><br>Get Function: RFmxSpecAn\_AMPMGetEVMEnabled<br>Set Function: RFmxSpecAn\_AMPMSetEVMEnabled|
|**Values:**||

|RFMXSPECAN\_VAL\_AMPM\_EVM\_ENABLED\_FALSE (0)|Disables EVM computation. NaN is returned as Mean RMS EVM. |
| :- | :- |
|RFMXSPECAN\_VAL\_AMPM\_EVM\_ENABLED\_TRUE (1)|Enables EVM computation. |

|||
| :- | :- |

# AMPM Equalizer

# **RFMXSPECAN\_ATTR\_AMPM\_EQUALIZER\_MODE**

|**Data Type:**|int32|
| :- | :- |
|**Access:**|read/write|
|**Functions:**|RFmxSpecAn\_SetAttributeI32<br>RFmxSpecAn\_GetAttributeI32|
|**Description:**|Specifies whether the measurement equalizes the channel.<br><br>You do not need to use a selector string to configure or read this attribute for the default signal instance. Refer to the Selector Strings topic for information about the string syntax for named signals.<br><br>The default value is RFMXSPECAN\_VAL\_AMPM\_EQUALIZER\_MODE\_OFF.<br><br>Get Function: RFmxSpecAn\_AMPMGetEqualizerMode<br>Set Function: RFmxSpecAn\_AMPMSetEqualizerMode|
|**Values:**||

|RFMXSPECAN\_VAL\_AMPM\_EQUALIZER\_MODE\_OFF (0)|Equalization is not performed. |
| :- | :- |
|RFMXSPECAN\_VAL\_AMPM\_EQUALIZER\_MODE\_TRAIN (1)|The equalizer is turned on to compensate for the effect of the channel. |

|||
| :- | :- |

# **RFMXSPECAN\_ATTR\_AMPM\_EQUALIZER\_FILTER\_LENGTH**

|**Data Type:**|int32|
| :- | :- |
|**Access:**|read/write|
|**Functions:**|RFmxSpecAn\_SetAttributeI32<br>RFmxSpecAn\_GetAttributeI32|
|**Description:**|Specifies the length of the equalizer filter. The measurement maintains the filter length as an odd number by incrementing any even numbered value by one.<br><br>You do not need to use a selector string to configure or read this attribute for the default signal instance. Refer to the Selector Strings topic for information about the string syntax for named signals.<br><br>The default value is 21.<br><br>Get Function: RFmxSpecAn\_AMPMGetEqualizerFilterLength<br>Set Function: RFmxSpecAn\_AMPMSetEqualizerFilterLength|

# AMPM Averaging

# **RFMXSPECAN\_ATTR\_AMPM\_AVERAGING\_ENABLED**

|**Data Type:**|int32|
| :- | :- |
|**Access:**|read/write|
|**Functions:**|RFmxSpecAn\_SetAttributeI32<br>RFmxSpecAn\_GetAttributeI32|
|**Description:**|Specifies whether to enable averaging for the AMPM measurement.<br><br>You do not need to use a selector string to configure or read this attribute for the default signal instance. Refer to the Selector Strings topic for information about the string syntax for named signals.<br><br>The default value is RFMXSPECAN\_VAL\_AMPM\_AVERAGING\_ENABLED\_FALSE.<br><br>Get Function: RFmxSpecAn\_AMPMGetAveragingEnabled<br>Set Function: RFmxSpecAn\_AMPMSetAveragingEnabled|
|**Values:**||

|RFMXSPECAN\_VAL\_AMPM\_AVERAGING\_ENABLED\_FALSE (0)|The measurement is performed on a single acquisition. |
| :- | :- |
|RFMXSPECAN\_VAL\_AMPM\_AVERAGING\_ENABLED\_TRUE (1)|The AMPM measurement uses the RFMXSPECAN\_ATTR\_AMPM\_AVERAGING\_COUNT attribute as the number of acquisitions over which the signal for the AMPM measurement is averaged. |

|||
| :- | :- |

# **RFMXSPECAN\_ATTR\_AMPM\_AVERAGING\_COUNT**

|**Data Type:**|int32|
| :- | :- |
|**Access:**|read/write|
|**Functions:**|RFmxSpecAn\_SetAttributeI32<br>RFmxSpecAn\_GetAttributeI32|
|**Description:**|Specifies the number of acquisitions used for averaging when you set the RFMXSPECAN\_ATTR\_AMPM\_AVERAGING\_ENABLED attribute to RFMXSPECAN\_VAL\_AMPM\_AVERAGING\_ENABLED\_TRUE.<br><br>You do not need to use a selector string to configure or read this attribute for the default signal instance. Refer to the Selector Strings topic for information about the string syntax for named signals.<br><br>The default value is 10.<br><br>Get Function: RFmxSpecAn\_AMPMGetAveragingCount<br>Set Function: RFmxSpecAn\_AMPMSetAveragingCount|

# Compression Point

# **RFMXSPECAN\_ATTR\_AMPM\_COMPRESSION\_POINT\_ENABLED**

|**Data Type:**|int32|
| :- | :- |
|**Access:**|read/write|
|**Functions:**|RFmxSpecAn\_SetAttributeI32<br>RFmxSpecAn\_GetAttributeI32|
|**Description:**|Enables computation of compression points corresponding to the respective compression levels specified by the RFMXSPECAN\_ATTR\_AMPM\_COMPRESSION\_POINT\_LEVEL attribute.<br><br>You do not need to use a selector string to configure or read this attribute for the default signal instance. Refer to the Selector Strings topic for information about the string syntax for named signals.<br><br>The default value is RFMXSPECAN\_VAL\_AMPM\_COMPRESSION\_POINT\_ENABLED\_FALSE.<br><br>Get Function: RFmxSpecAn\_AMPMGetCompressionPointEnabled<br>Set Function: RFmxSpecAn\_AMPMSetCompressionPointEnabled|
|**Values:**||

|RFMXSPECAN\_VAL\_AMPM\_COMPRESSION\_POINT\_ENABLED\_FALSE (0)|Disables computation of compression points. |
| :- | :- |
|RFMXSPECAN\_VAL\_AMPM\_COMPRESSION\_POINT\_ENABLED\_TRUE (1)|Enables computation of compression points. |

|||
| :- | :- |

# **RFMXSPECAN\_ATTR\_AMPM\_COMPRESSION\_POINT\_LEVEL**

|**Data Type:**|float64 []|
| :- | :- |
|**Access:**|read/write|
|**Functions:**|RFmxSpecAn\_SetAttributeF64Array<br>RFmxSpecAn\_GetAttributeF64Array|
|**Description:**|Specifies the compression levels for which the compression points are computed when you set the RFMXSPECAN\_ATTR\_AMPM\_COMPRESSION\_POINT\_ENABLED attribute to RFMXSPECAN\_VAL\_AMPM\_COMPRESSION\_POINT\_ENABLED\_TRUE.<br><br>You do not need to use a selector string to configure or read this attribute for the default signal instance. Refer to the Selector Strings topic for information about the string syntax for named signals.<br><br>Get Function: RFmxSpecAn\_AMPMGetCompressionPointLevel<br>Set Function: RFmxSpecAn\_AMPMSetCompressionPointLevel|

# **RFMXSPECAN\_ATTR\_AMPM\_MAXIMUM\_TIMING\_ERROR**

|**Data Type:**|float64|
| :- | :- |
|**Access:**|read/write|
|**Functions:**|RFmxSpecAn\_SetAttributeF64<br>RFmxSpecAn\_GetAttributeF64|
|**Description:**|Specifies the maximum time alignment error expected between the acquired and the reference waveforms. This value is expressed in seconds.<br><br>You do not need to use a selector string to configure or read this attribute for the default signal instance. Refer to the Selector Strings topic for information about the string syntax for named signals.<br><br>The default value is 0.00002.<br><br>Get Function: RFmxSpecAn\_AMPMGetMaximumTimingError<br>Set Function: RFmxSpecAn\_AMPMSetMaximumTimingError|

# **RFMXSPECAN\_ATTR\_AMPM\_REFERENCE\_POWER\_TYPE**

|**Data Type:**|int32|
| :- | :- |
|**Access:**|read/write|
|**Functions:**|RFmxSpecAn\_SetAttributeI32<br>RFmxSpecAn\_GetAttributeI32|
|**Description:**|Specifies the reference power used for AM to AM and AM to PM traces.<br><br>You do not need to use a selector string to configure or read this attribute for the default signal instance. Refer to the Selector Strings topic for information about the string syntax for named signals.<br><br>The default value is RFMXSPECAN\_VAL\_AMPM\_REFERENCE\_POWER\_TYPE\_INPUT.<br><br>Get Function: RFmxSpecAn\_AMPMGetReferencePowerType<br>Set Function: RFmxSpecAn\_AMPMSetReferencePowerType|
|**Values:**||

|RFMXSPECAN\_VAL\_AMPM\_REFERENCE\_POWER\_TYPE\_INPUT (0)|The instantaneous powers at the input port of device under test (DUT) forms the x-axis of AM to AM and AM to PM traces. |
| :- | :- |
|RFMXSPECAN\_VAL\_AMPM\_REFERENCE\_POWER\_TYPE\_OUTPUT (1)|The instantaneous powers at the output port of DUT forms the x-axis of AM to AM and AM to PM traces. |

|||
| :- | :- |

# **RFMXSPECAN\_ATTR\_AMPM\_ALL\_TRACES\_ENABLED**

|**Data Type:**|int32|
| :- | :- |
|**Access:**|read/write|
|**Functions:**|RFmxSpecAn\_SetAttributeI32<br>RFmxSpecAn\_GetAttributeI32|
|**Description:**|Specifies whether to enable the traces to be stored and retrieved after performing the AMPM measurement.<br><br>You do not need to use a selector string to configure or read this attribute for the default signal instance. Refer to the Selector Strings topic for information about the string syntax for named signals.<br><br>The default value is RFMXSPECAN\_VAL\_FALSE.<br><br>Get Function: RFmxSpecAn\_AMPMGetAllTracesEnabled<br>Set Function: RFmxSpecAn\_AMPMSetAllTracesEnabled|

# **RFMXSPECAN\_ATTR\_AMPM\_NUMBER\_OF\_ANALYSIS\_THREADS**

|**Data Type:**|int32|
| :- | :- |
|**Access:**|read/write|
|**Functions:**|RFmxSpecAn\_SetAttributeI32<br>RFmxSpecAn\_GetAttributeI32|
|**Description:**|Specifies the maximum number of threads used for parallelism for the AMPM measurement. <br><br>The number of threads can range from 1 to the number of physical cores. However, the number of threads you set may not be used in calculations. The actual number of threads used depends on the problem size, system resources, data availability, and other considerations.<br><br>You do not need to use a selector string to configure or read this attribute for the default signal instance. Refer to the Selector Strings topic for information about the string syntax for named signals.<br><br>The default value is 1.<br><br>Get Function: RFmxSpecAn\_AMPMGetNumberOfAnalysisThreads<br>Set Function: RFmxSpecAn\_AMPMSetNumberOfAnalysisThreads|

# AMPM Results

# **RFMXSPECAN\_ATTR\_AMPM\_RESULTS\_MEAN\_LINEAR\_GAIN**

|**Data Type:**|float64|
| :- | :- |
|**Access:**|read only|
|**Functions:**|RFmxSpecAn\_GetAttributeF64|
|**Description:**|Returns the average linear gain of the device under test, computed by rejecting signal samples containing gain compression. This value is expressed in dB.<br><br><br><br>Get Function: RFmxSpecAn\_AMPMGetResultsMeanLinearGain|

# **RFMXSPECAN\_ATTR\_AMPM\_RESULTS\_1\_DB\_COMPRESSION\_POINT**

|**Data Type:**|float64|
| :- | :- |
|**Access:**|read only|
|**Functions:**|RFmxSpecAn\_GetAttributeF64|
|**Description:**|Returns the theoretical output power at which the device under test gain drops by 1 dB from its mean linear gain. This value is expressed in dBm. This attribute returns NaN when the AM-to-AM characteristics of the device under test are flat.<br><br>You do not need to use a selector string to read this result for default signal and result instance. Refer to the Selector Strings topic for information about the string syntax for named signals and results.<br><br>Get Function: RFmxSpecAn\_AMPMGetResults1dBCompressionPoint|

# **RFMXSPECAN\_ATTR\_AMPM\_RESULTS\_INPUT\_COMPRESSION\_POINT**

|**Data Type:**|float64 []|
| :- | :- |
|**Access:**|read only|
|**Functions:**|RFmxSpecAn\_GetAttributeF64Array|
|**Description:**|Returns the theoretical input power at which the device gain drops by the compression level, specified through RFMXSPECAN\_ATTR\_AMPM\_COMPRESSION\_POINT\_LEVEL attribute, from its mean linear gain. This value is expressed in dBm.<br><br>You do not need to use a selector string to configure or read this attribute for the default signal instance. Refer to the Selector Strings topic for information about the string syntax for named signals.<br><br>Get Function: RFmxSpecAn\_AMPMGetResultsInputCompressionPoint|

# **RFMXSPECAN\_ATTR\_AMPM\_RESULTS\_OUTPUT\_COMPRESSION\_POINT**

|**Data Type:**|float64 []|
| :- | :- |
|**Access:**|read only|
|**Functions:**|RFmxSpecAn\_GetAttributeF64Array|
|**Description:**|Returns the theoretical output power at which the device gain drops by the compression level, specified through RFMXSPECAN\_ATTR\_AMPM\_COMPRESSION\_POINT\_LEVEL attribute, from its mean linear gain. This value is expressed in dBm.<br><br>You do not need to use a selector string to configure or read this attribute for the default signal instance. Refer to the Selector Strings topic for information about the string syntax for named signals.<br><br>Get Function: RFmxSpecAn\_AMPMGetResultsOutputCompressionPoint|

# **RFMXSPECAN\_ATTR\_AMPM\_RESULTS\_MEAN\_RMS\_EVM**

|**Data Type:**|float64|
| :- | :- |
|**Access:**|read only|
|**Functions:**|RFmxSpecAn\_GetAttributeF64|
|**Description:**|Returns the ratio, as a percentage, of l2 norm of difference between the normalized reference and acquired waveforms, to the l2 norm of the normalized reference waveform.<br><br>You do not need to use a selector string to read this result for default signal and result instance. Refer to the Selector Strings topic for information about the string syntax for named signals and results.<br><br>Get Function: RFmxSpecAn\_AMPMGetResultsMeanRMSEVM|

# **RFMXSPECAN\_ATTR\_AMPM\_RESULTS\_GAIN\_ERROR\_RANGE**

|**Data Type:**|float64|
| :- | :- |
|**Access:**|read only|
|**Functions:**|RFmxSpecAn\_GetAttributeF64|
|**Description:**|Returns the peak-to-peak deviation of the device under test gain. This value is expressed in dB.<br><br>You do not need to use a selector string to read this result for default signal and result instance. Refer to the Selector Strings topic for information about the string syntax for named signals and results.<br><br>Get Function: RFmxSpecAn\_AMPMGetResultsGainErrorRange|

# **RFMXSPECAN\_ATTR\_AMPM\_RESULTS\_PHASE\_ERROR\_RANGE**

|**Data Type:**|float64|
| :- | :- |
|**Access:**|read only|
|**Functions:**|RFmxSpecAn\_GetAttributeF64|
|**Description:**|Returns the peak-to-peak deviation of the phase distortion of the acquired signal relative to the reference waveform caused by the device under test. This value is expressed in degrees.<br><br>You do not need to use a selector string to read this result for default signal and result instance. Refer to the Selector Strings topic for information about the string syntax for named signals and results.<br><br>Get Function: RFmxSpecAn\_AMPMGetResultsPhaseErrorRange|

# **RFMXSPECAN\_ATTR\_AMPM\_RESULTS\_MEAN\_PHASE\_ERROR**

|**Data Type:**|float64|
| :- | :- |
|**Access:**|read only|
|**Functions:**|RFmxSpecAn\_GetAttributeF64|
|**Description:**|Returns the mean phase error of the acquired signal relative to the reference waveform caused by the device under test. This value is expressed in degrees.<br><br>You do not need to use a selector string to read this result for default signal and result instance. Refer to the Selector Strings topic for information about the string syntax for named signals and results.<br><br>Get Function: RFmxSpecAn\_AMPMGetResultsMeanPhaseError|

# **RFMXSPECAN\_ATTR\_AMPM\_RESULTS\_AM\_TO\_AM\_CURVE\_FIT\_RESIDUAL**

|**Data Type:**|float64|
| :- | :- |
|**Access:**|read only|
|**Functions:**|RFmxSpecAn\_GetAttributeF64|
|**Description:**|Returns the approximation error of the polynomial approximation of the measured device under test AM-to-AM characteristic. This value is expressed in dB.<br><br>You do not need to use a selector string to read this result for default signal and result instance. Refer to the Selector Strings topic for information about the string syntax for named signals and results.<br><br>Get Function: RFmxSpecAn\_AMPMGetResultsAMToAMCurveFitResidual|

# **RFMXSPECAN\_ATTR\_AMPM\_RESULTS\_AM\_TO\_PM\_CURVE\_FIT\_RESIDUAL**

|**Data Type:**|float64|
| :- | :- |
|**Access:**|read only|
|**Functions:**|RFmxSpecAn\_GetAttributeF64|
|**Description:**|Returns the approximation error of the polynomial approximation of the measured AM-to-PM characteristic of the device under test. This value is expressed in degrees.<br><br>You do not need to use a selector string to read this result for default signal and result instance. Refer to the Selector Strings topic for information about the string syntax for named signals and results.<br><br>Get Function: RFmxSpecAn\_AMPMGetResultsAMToPMCurveFitResidual|


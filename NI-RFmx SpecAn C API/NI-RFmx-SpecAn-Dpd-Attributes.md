# Dpd Attributes
  - [**RFMXSPECAN\_ATTR\_DPD\_MEASUREMENT\_ENABLED**](#RFMXSPECAN_ATTR_DPD_MEASUREMENT_ENABLED)
  - [**Measurement Sample Rate**](#dpd-measurement-sample-rate)
    - [**RFMXSPECAN\_ATTR\_DPD\_MEASUREMENT\_SAMPLE\_RATE\_MODE**](#RFMXSPECAN_ATTR_DPD_MEASUREMENT_SAMPLE_RATE_MODE)
    - [**RFMXSPECAN\_ATTR\_DPD\_MEASUREMENT\_SAMPLE\_RATE**](#RFMXSPECAN_ATTR_DPD_MEASUREMENT_SAMPLE_RATE)
  - [**RFMXSPECAN\_ATTR\_DPD\_MEASUREMENT\_INTERVAL**](#RFMXSPECAN_ATTR_DPD_MEASUREMENT_INTERVAL)
  - [**RFMXSPECAN\_ATTR\_DPD\_SIGNAL\_TYPE**](#RFMXSPECAN_ATTR_DPD_SIGNAL_TYPE)
  - [**RFMXSPECAN\_ATTR\_DPD\_SYNCHRONIZATION\_METHOD**](#RFMXSPECAN_ATTR_DPD_SYNCHRONIZATION_METHOD)
  - [**Carrier**](#dpd-carrier)
    - [**RFMXSPECAN\_ATTR\_DPD\_AUTO\_CARRIER\_DETECTION\_ENABLED**](#RFMXSPECAN_ATTR_DPD_AUTO_CARRIER_DETECTION_ENABLED)
    - [**RFMXSPECAN\_ATTR\_DPD\_NUMBER\_OF\_CARRIERS**](#RFMXSPECAN_ATTR_DPD_NUMBER_OF_CARRIERS)
    - [**RFMXSPECAN\_ATTR\_DPD\_CARRIER\_OFFSET**](#RFMXSPECAN_ATTR_DPD_CARRIER_OFFSET)
    - [**RFMXSPECAN\_ATTR\_DPD\_CARRIER\_BANDWIDTH**](#RFMXSPECAN_ATTR_DPD_CARRIER_BANDWIDTH)
  - [**RFMXSPECAN\_ATTR\_DPD\_DUT\_AVERAGE\_INPUT\_POWER**](#RFMXSPECAN_ATTR_DPD_DUT_AVERAGE_INPUT_POWER)
  - [**RFMXSPECAN\_ATTR\_DPD\_MODEL**](#RFMXSPECAN_ATTR_DPD_MODEL)
  - [**RFMXSPECAN\_ATTR\_DPD\_TARGET\_GAIN\_TYPE**](#RFMXSPECAN_ATTR_DPD_TARGET_GAIN_TYPE)
  - [**Lookup Table**](#dpd-lookup-table)
    - [**RFMXSPECAN\_ATTR\_DPD\_LOOKUP\_TABLE\_TYPE**](#RFMXSPECAN_ATTR_DPD_LOOKUP_TABLE_TYPE)
    - [**AM To AM Curve Fit**](#dpd-amam-curve-fit)
      - [**RFMXSPECAN\_ATTR\_DPD\_LOOKUP\_TABLE\_AM\_TO\_AM\_CURVE\_FIT\_ORDER**](#RFMXSPECAN_ATTR_DPD_LOOKUP_TABLE_AM_TO_AM_CURVE_FIT_ORDER)
      - [**RFMXSPECAN\_ATTR\_DPD\_LOOKUP\_TABLE\_AM\_TO\_AM\_CURVE\_FIT\_TYPE**](#RFMXSPECAN_ATTR_DPD_LOOKUP_TABLE_AM_TO_AM_CURVE_FIT_TYPE)
    - [**AM To PM Curve Fit**](#dpd-ampm-curve-fit)
      - [**RFMXSPECAN\_ATTR\_DPD\_LOOKUP\_TABLE\_AM\_TO\_PM\_CURVE\_FIT\_ORDER**](#RFMXSPECAN_ATTR_DPD_LOOKUP_TABLE_AM_TO_PM_CURVE_FIT_ORDER)
      - [**RFMXSPECAN\_ATTR\_DPD\_LOOKUP\_TABLE\_AM\_TO\_PM\_CURVE\_FIT\_TYPE**](#RFMXSPECAN_ATTR_DPD_LOOKUP_TABLE_AM_TO_PM_CURVE_FIT_TYPE)
    - [**Threshold**](#dpd-threshold)
      - [**RFMXSPECAN\_ATTR\_DPD\_LOOKUP\_TABLE\_THRESHOLD\_ENABLED**](#RFMXSPECAN_ATTR_DPD_LOOKUP_TABLE_THRESHOLD_ENABLED)
      - [**RFMXSPECAN\_ATTR\_DPD\_LOOKUP\_TABLE\_THRESHOLD\_TYPE**](#RFMXSPECAN_ATTR_DPD_LOOKUP_TABLE_THRESHOLD_TYPE)
      - [**RFMXSPECAN\_ATTR\_DPD\_LOOKUP\_TABLE\_THRESHOLD\_LEVEL**](#RFMXSPECAN_ATTR_DPD_LOOKUP_TABLE_THRESHOLD_LEVEL)
    - [**RFMXSPECAN\_ATTR\_DPD\_LOOKUP\_TABLE\_STEP\_SIZE**](#RFMXSPECAN_ATTR_DPD_LOOKUP_TABLE_STEP_SIZE)
  - [**Memory Polynomial**](#dpd-memory-polynomial)
    - [**RFMXSPECAN\_ATTR\_DPD\_MEMORY\_POLYNOMIAL\_ORDER**](#RFMXSPECAN_ATTR_DPD_MEMORY_POLYNOMIAL_ORDER)
    - [**RFMXSPECAN\_ATTR\_DPD\_MEMORY\_POLYNOMIAL\_MEMORY\_DEPTH**](#RFMXSPECAN_ATTR_DPD_MEMORY_POLYNOMIAL_MEMORY_DEPTH)
    - [**Cross Terms**](#dpd-cross-terms)
      - [**RFMXSPECAN\_ATTR\_DPD\_MEMORY\_POLYNOMIAL\_LEAD\_ORDER**](#RFMXSPECAN_ATTR_DPD_MEMORY_POLYNOMIAL_LEAD_ORDER)
      - [**RFMXSPECAN\_ATTR\_DPD\_MEMORY\_POLYNOMIAL\_LAG\_ORDER**](#RFMXSPECAN_ATTR_DPD_MEMORY_POLYNOMIAL_LAG_ORDER)
      - [**RFMXSPECAN\_ATTR\_DPD\_MEMORY\_POLYNOMIAL\_LEAD\_MEMORY\_DEPTH**](#RFMXSPECAN_ATTR_DPD_MEMORY_POLYNOMIAL_LEAD_MEMORY_DEPTH)
      - [**RFMXSPECAN\_ATTR\_DPD\_MEMORY\_POLYNOMIAL\_LAG\_MEMORY\_DEPTH**](#RFMXSPECAN_ATTR_DPD_MEMORY_POLYNOMIAL_LAG_MEMORY_DEPTH)
      - [**RFMXSPECAN\_ATTR\_DPD\_MEMORY\_POLYNOMIAL\_MAXIMUM\_LEAD**](#RFMXSPECAN_ATTR_DPD_MEMORY_POLYNOMIAL_MAXIMUM_LEAD)
      - [**RFMXSPECAN\_ATTR\_DPD\_MEMORY\_POLYNOMIAL\_MAXIMUM\_LAG**](#RFMXSPECAN_ATTR_DPD_MEMORY_POLYNOMIAL_MAXIMUM_LAG)
  - [**RFMXSPECAN\_ATTR\_DPD\_ITERATIVE\_DPD\_ENABLED**](#RFMXSPECAN_ATTR_DPD_ITERATIVE_DPD_ENABLED)
  - [**RFMXSPECAN\_ATTR\_DPD\_FREQUENCY\_OFFSET\_CORRECTION\_ENABLED**](#RFMXSPECAN_ATTR_DPD_FREQUENCY_OFFSET_CORRECTION_ENABLED)
  - [**RFMXSPECAN\_ATTR\_DPD\_IQ\_ORIGIN\_OFFSET\_CORRECTION\_ENABLED**](#RFMXSPECAN_ATTR_DPD_IQ_ORIGIN_OFFSET_CORRECTION_ENABLED)
  - [**Averaging**](#dpd-averaging)
    - [**RFMXSPECAN\_ATTR\_DPD\_AVERAGING\_ENABLED**](#RFMXSPECAN_ATTR_DPD_AVERAGING_ENABLED)
    - [**RFMXSPECAN\_ATTR\_DPD\_AVERAGING\_COUNT**](#RFMXSPECAN_ATTR_DPD_AVERAGING_COUNT)
  - [**RFMXSPECAN\_ATTR\_DPD\_MAXIMUM\_TIMING\_ERROR**](#RFMXSPECAN_ATTR_DPD_MAXIMUM_TIMING_ERROR)
  - [**RFMXSPECAN\_ATTR\_DPD\_NMSE\_ENABLED**](#RFMXSPECAN_ATTR_DPD_NMSE_ENABLED)
  - [**Pre Dpd**](#pre-dpd)
    - [**RFMXSPECAN\_ATTR\_DPD\_PRE\_DPD\_CFR\_ENABLED**](#RFMXSPECAN_ATTR_DPD_PRE_DPD_CFR_ENABLED)
    - [**RFMXSPECAN\_ATTR\_DPD\_PRE\_DPD\_CFR\_METHOD**](#RFMXSPECAN_ATTR_DPD_PRE_DPD_CFR_METHOD)
    - [**RFMXSPECAN\_ATTR\_DPD\_PRE\_DPD\_CFR\_MAXIMUM\_ITERATIONS**](#RFMXSPECAN_ATTR_DPD_PRE_DPD_CFR_MAXIMUM_ITERATIONS)
    - [**RFMXSPECAN\_ATTR\_DPD\_PRE\_DPD\_CFR\_TARGET\_PAPR**](#RFMXSPECAN_ATTR_DPD_PRE_DPD_CFR_TARGET_PAPR)
    - [**Peak Windowing**](#dpd-peak-windowing)
      - [**RFMXSPECAN\_ATTR\_DPD\_PRE\_DPD\_CFR\_WINDOW\_LENGTH**](#RFMXSPECAN_ATTR_DPD_PRE_DPD_CFR_WINDOW_LENGTH)
      - [**RFMXSPECAN\_ATTR\_DPD\_PRE\_DPD\_CFR\_WINDOW\_TYPE**](#RFMXSPECAN_ATTR_DPD_PRE_DPD_CFR_WINDOW_TYPE)
    - [**Sigmoid**](#dpd-sigmoid)
      - [**RFMXSPECAN\_ATTR\_DPD\_PRE\_DPD\_CFR\_SHAPING\_FACTOR**](#RFMXSPECAN_ATTR_DPD_PRE_DPD_CFR_SHAPING_FACTOR)
      - [**RFMXSPECAN\_ATTR\_DPD\_PRE\_DPD\_CFR\_SHAPING\_THRESHOLD**](#RFMXSPECAN_ATTR_DPD_PRE_DPD_CFR_SHAPING_THRESHOLD)
    - [**RFMXSPECAN\_ATTR\_DPD\_PRE\_DPD\_CFR\_FILTER\_ENABLED**](#RFMXSPECAN_ATTR_DPD_PRE_DPD_CFR_FILTER_ENABLED)
    - [**RFMXSPECAN\_ATTR\_DPD\_PRE\_DPD\_CFR\_NUMBER\_OF\_CARRIERS**](#RFMXSPECAN_ATTR_DPD_PRE_DPD_CFR_NUMBER_OF_CARRIERS)
    - [**RFMXSPECAN\_ATTR\_DPD\_PRE\_DPD\_CARRIER\_OFFSET**](#RFMXSPECAN_ATTR_DPD_PRE_DPD_CARRIER_OFFSET)
    - [**RFMXSPECAN\_ATTR\_DPD\_PRE\_DPD\_CARRIER\_BANDWIDTH**](#RFMXSPECAN_ATTR_DPD_PRE_DPD_CARRIER_BANDWIDTH)
  - [**RFMXSPECAN\_ATTR\_DPD\_ALL\_TRACES\_ENABLED**](#RFMXSPECAN_ATTR_DPD_ALL_TRACES_ENABLED)
  - [**RFMXSPECAN\_ATTR\_DPD\_NUMBER\_OF\_ANALYSIS\_THREADS**](#RFMXSPECAN_ATTR_DPD_NUMBER_OF_ANALYSIS_THREADS)
  - [**Apply Dpd**](#dpd-apply-dpd)
    - [**RFMXSPECAN\_ATTR\_DPD\_APPLY\_DPD\_CONFIGURATION\_INPUT**](#RFMXSPECAN_ATTR_DPD_APPLY_DPD_CONFIGURATION_INPUT)
    - [**RFMXSPECAN\_ATTR\_DPD\_APPLY\_DPD\_LOOKUP\_TABLE\_CORRECTION\_TYPE**](#RFMXSPECAN_ATTR_DPD_APPLY_DPD_LOOKUP_TABLE_CORRECTION_TYPE)
    - [**RFMXSPECAN\_ATTR\_DPD\_APPLY\_DPD\_MEMORY\_MODEL\_CORRECTION\_TYPE**](#RFMXSPECAN_ATTR_DPD_APPLY_DPD_MEMORY_MODEL_CORRECTION_TYPE)
    - [**Crest Factor Reduction**](#crest-factor-reduction)
      - [**RFMXSPECAN\_ATTR\_DPD\_APPLY\_DPD\_CFR\_ENABLED**](#RFMXSPECAN_ATTR_DPD_APPLY_DPD_CFR_ENABLED)
      - [**RFMXSPECAN\_ATTR\_DPD\_APPLY\_DPD\_CFR\_METHOD**](#RFMXSPECAN_ATTR_DPD_APPLY_DPD_CFR_METHOD)
      - [**RFMXSPECAN\_ATTR\_DPD\_APPLY\_DPD\_CFR\_MAXIMUM\_ITERATIONS**](#RFMXSPECAN_ATTR_DPD_APPLY_DPD_CFR_MAXIMUM_ITERATIONS)
      - [**RFMXSPECAN\_ATTR\_DPD\_APPLY\_DPD\_CFR\_TARGET\_PAPR\_TYPE**](#RFMXSPECAN_ATTR_DPD_APPLY_DPD_CFR_TARGET_PAPR_TYPE)
      - [**RFMXSPECAN\_ATTR\_DPD\_APPLY\_DPD\_CFR\_TARGET\_PAPR**](#RFMXSPECAN_ATTR_DPD_APPLY_DPD_CFR_TARGET_PAPR)
      - [**Peak Windowing**](#dpd-apply-peak-windowing)
        - [**RFMXSPECAN\_ATTR\_DPD\_APPLY\_DPD\_CFR\_WINDOW\_TYPE**](#RFMXSPECAN_ATTR_DPD_APPLY_DPD_CFR_WINDOW_TYPE)
        - [**RFMXSPECAN\_ATTR\_DPD\_APPLY\_DPD\_CFR\_WINDOW\_LENGTH**](#RFMXSPECAN_ATTR_DPD_APPLY_DPD_CFR_WINDOW_LENGTH)
      - [**Sigmoid**](#dpd-apply-sigmoid)
        - [**RFMXSPECAN\_ATTR\_DPD\_APPLY\_DPD\_CFR\_SHAPING\_FACTOR**](#RFMXSPECAN_ATTR_DPD_APPLY_DPD_CFR_SHAPING_FACTOR)
        - [**RFMXSPECAN\_ATTR\_DPD\_APPLY\_DPD\_CFR\_SHAPING\_THRESHOLD**](#RFMXSPECAN_ATTR_DPD_APPLY_DPD_CFR_SHAPING_THRESHOLD)
    - [**User**](#dpd-apply-user)
      - [**RFMXSPECAN\_ATTR\_DPD\_APPLY\_DPD\_USER\_DUT\_AVERAGE\_INPUT\_POWER**](#RFMXSPECAN_ATTR_DPD_APPLY_DPD_USER_DUT_AVERAGE_INPUT_POWER)
      - [**RFMXSPECAN\_ATTR\_DPD\_APPLY\_DPD\_USER\_DPD\_MODEL**](#RFMXSPECAN_ATTR_DPD_APPLY_DPD_USER_DPD_MODEL)
      - [**RFMXSPECAN\_ATTR\_DPD\_APPLY\_DPD\_USER\_MEASUREMENT\_SAMPLE\_RATE**](#RFMXSPECAN_ATTR_DPD_APPLY_DPD_USER_MEASUREMENT_SAMPLE_RATE)
      - [**Lookup Table**](#dpd-apply-lookup-table)
        - [**RFMXSPECAN\_ATTR\_DPD\_APPLY\_DPD\_USER\_LOOKUP\_TABLE\_TYPE**](#RFMXSPECAN_ATTR_DPD_APPLY_DPD_USER_LOOKUP_TABLE_TYPE)
      - [**Memory Polynomial**](#dpd-apply-memory-polynomial)
        - [**RFMXSPECAN\_ATTR\_DPD\_APPLY\_DPD\_USER\_MEMORY\_POLYNOMIAL\_ORDER**](#RFMXSPECAN_ATTR_DPD_APPLY_DPD_USER_MEMORY_POLYNOMIAL_ORDER)
        - [**RFMXSPECAN\_ATTR\_DPD\_APPLY\_DPD\_USER\_MEMORY\_POLYNOMIAL\_MEMORY\_DEPTH**](#RFMXSPECAN_ATTR_DPD_APPLY_DPD_USER_MEMORY_POLYNOMIAL_MEMORY_DEPTH)
        - [**Cross Terms**](#dpd-apply-cross-terms)
          - [**RFMXSPECAN\_ATTR\_DPD\_APPLY\_DPD\_USER\_MEMORY\_POLYNOMIAL\_LEAD\_ORDER**](#RFMXSPECAN_ATTR_DPD_APPLY_DPD_USER_MEMORY_POLYNOMIAL_LEAD_ORDER)
          - [**RFMXSPECAN\_ATTR\_DPD\_APPLY\_DPD\_USER\_MEMORY\_POLYNOMIAL\_LAG\_ORDER**](#RFMXSPECAN_ATTR_DPD_APPLY_DPD_USER_MEMORY_POLYNOMIAL_LAG_ORDER)
          - [**RFMXSPECAN\_ATTR\_DPD\_APPLY\_DPD\_USER\_MEMORY\_POLYNOMIAL\_LEAD\_MEMORY\_DEPTH**](#RFMXSPECAN_ATTR_DPD_APPLY_DPD_USER_MEMORY_POLYNOMIAL_LEAD_MEMORY_DEPTH)
          - [**RFMXSPECAN\_ATTR\_DPD\_APPLY\_DPD\_USER\_MEMORY\_POLYNOMIAL\_LAG\_MEMORY\_DEPTH**](#RFMXSPECAN_ATTR_DPD_APPLY_DPD_USER_MEMORY_POLYNOMIAL_LAG_MEMORY_DEPTH)
          - [**RFMXSPECAN\_ATTR\_DPD\_APPLY\_DPD\_USER\_MEMORY\_POLYNOMIAL\_MAXIMUM\_LEAD**](#RFMXSPECAN_ATTR_DPD_APPLY_DPD_USER_MEMORY_POLYNOMIAL_MAXIMUM_LEAD)
          - [**RFMXSPECAN\_ATTR\_DPD\_APPLY\_DPD\_USER\_MEMORY\_POLYNOMIAL\_MAXIMUM\_LAG**](#RFMXSPECAN_ATTR_DPD_APPLY_DPD_USER_MEMORY_POLYNOMIAL_MAXIMUM_LAG)
  - [**Results**](#dpd-results)
    - [**RFMXSPECAN\_ATTR\_DPD\_RESULTS\_AVERAGE\_GAIN**](#RFMXSPECAN_ATTR_DPD_RESULTS_AVERAGE_GAIN)
    - [**RFMXSPECAN\_ATTR\_DPD\_RESULTS\_NMSE**](#RFMXSPECAN_ATTR_DPD_RESULTS_NMSE)
# **RFMXSPECAN\_ATTR\_DPD\_MEASUREMENT\_ENABLED**

|**Data Type:**|int32|
| :- | :- |
|**Access:**|read/write|
|**Functions:**|RFmxSpecAn\_SetAttributeI32<br>RFmxSpecAn\_GetAttributeI32|
|**Description:**|Specifies whether to enable DPD measurement.<br><br>You do not need to use a selector string to configure or read this attribute for the default signal instance. Refer to the Selector Strings topic for information about the string syntax for named signals.<br><br>The default value is RFMXSPECAN\_VAL\_FALSE.<br><br>Get Function: RFmxSpecAn\_DPDGetMeasurementEnabled<br>Set Function: RFmxSpecAn\_DPDSetMeasurementEnabled|

# Dpd Measurement Sample Rate

# **RFMXSPECAN\_ATTR\_DPD\_MEASUREMENT\_SAMPLE\_RATE\_MODE**

|**Data Type:**|int32|
| :- | :- |
|**Access:**|read/write|
|**Functions:**|RFmxSpecAn\_SetAttributeI32<br>RFmxSpecAn\_GetAttributeI32|
|**Description:**|Specifies the acquisition sample rate configuration mode.<br><br>You do not need to use a selector string to configure or read this attribute for the default signal instance. Refer to the Selector Strings topic for information about the string syntax for named signals.<br><br>The default value is RFMXSPECAN\_VAL\_DPD\_MEASUREMENT\_SAMPLE\_RATE\_MODE\_REFERENCE\_WAVEFORM.<br><br>Get Function: RFmxSpecAn\_DPDGetMeasurementSampleRateMode<br>Set Function: RFmxSpecAn\_DPDSetMeasurementSampleRateMode|
|**Values:**||

|RFMXSPECAN\_VAL\_DPD\_MEASUREMENT\_SAMPLE\_RATE\_MODE\_USER (0)|The acquisition sample rate is defined by the value of the RFMXSPECAN\_ATTR\_DPD\_MEASUREMENT\_SAMPLE\_RATE attribute. |
| :- | :- |
|RFMXSPECAN\_VAL\_DPD\_MEASUREMENT\_SAMPLE\_RATE\_MODE\_REFERENCE\_WAVEFORM (1)|The acquisition sample rate is set to match the sample rate of the reference waveform. |

|||
| :- | :- |

# **RFMXSPECAN\_ATTR\_DPD\_MEASUREMENT\_SAMPLE\_RATE**

|**Data Type:**|float64|
| :- | :- |
|**Access:**|read/write|
|**Functions:**|RFmxSpecAn\_SetAttributeF64<br>RFmxSpecAn\_GetAttributeF64|
|**Description:**|Specifies the acquisition sample rate when you set the RFMXSPECAN\_ATTR\_DPD\_MEASUREMENT\_SAMPLE\_RATE\_MODE attribute to RFMXSPECAN\_VAL\_DPD\_MEASUREMENT\_SAMPLE\_RATE\_MODE\_USER. This value is expressed in Samples per second (S/s).<br><br>You do not need to use a selector string to configure or read this attribute for the default signal instance. Refer to the Selector Strings topic for information about the string syntax for named signals.<br><br>The default value is 120 MHz.<br><br>Get Function: RFmxSpecAn\_DPDGetMeasurementSampleRate<br>Set Function: RFmxSpecAn\_DPDSetMeasurementSampleRate|

# **RFMXSPECAN\_ATTR\_DPD\_MEASUREMENT\_INTERVAL**

|**Data Type:**|float64|
| :- | :- |
|**Access:**|read/write|
|**Functions:**|RFmxSpecAn\_SetAttributeF64<br>RFmxSpecAn\_GetAttributeF64|
|**Description:**|Specifies the duration of the reference waveform considered for the DPD measurement. When the reference waveform contains an idle duration, the DPD measurement neglects the idle samples in the reference waveform leading up to the start of the first active portion of the reference waveform. This value is expressed in seconds.<br><br>You do not need to use a selector string to configure or read this attribute for the default signal instance. Refer to the Selector Strings topic for information about the string syntax for named signals.<br><br>The default value is 100E-6.<br><br>Get Function: RFmxSpecAn\_DPDGetMeasurementInterval<br>Set Function: RFmxSpecAn\_DPDSetMeasurementInterval|

# **RFMXSPECAN\_ATTR\_DPD\_SIGNAL\_TYPE**

|**Data Type:**|int32|
| :- | :- |
|**Access:**|read/write|
|**Functions:**|RFmxSpecAn\_SetAttributeI32<br>RFmxSpecAn\_GetAttributeI32|
|**Description:**|Specifies whether the reference waveform is a modulated signal or a combination of one or more sinusoidal signals. To time-align the sinusoidal reference waveform to the acquired signal, set the RFMXSPECAN\_ATTR\_DPD\_SIGNAL\_TYPE attribute to Tones, which switches the DPD measurement alignment algorithm.<br><br>You do not need to use a selector string to configure or read this attribute for the default signal instance. Refer to the Selector Strings topic for information about the string syntax for named signals.<br><br>The default value is RFMXSPECAN\_VAL\_DPD\_SIGNAL\_TYPE\_MODULATED.<br><br>Get Function: RFmxSpecAn\_DPDGetSignalType<br>Set Function: RFmxSpecAn\_DPDSetSignalType|
|**Values:**||

|RFMXSPECAN\_VAL\_DPD\_SIGNAL\_TYPE\_MODULATED (0)|The reference waveform is a cellular or connectivity standard signal. |
| :- | :- |
|RFMXSPECAN\_VAL\_DPD\_SIGNAL\_TYPE\_TONES (1)|The reference waveform is a continuous signal comprising one or more tones. |

|||
| :- | :- |

# **RFMXSPECAN\_ATTR\_DPD\_SYNCHRONIZATION\_METHOD**

|**Data Type:**|int32|
| :- | :- |
|**Access:**|read/write|
|**Functions:**|RFmxSpecAn\_SetAttributeI32<br>RFmxSpecAn\_GetAttributeI32|
|**Description:**|Specifies the method used for synchronization of the acquired waveform with the reference waveform.<br><br>You do not need to use a selector string to configure or read this attribute for the default signal instance. Refer to the Selector Strings topic for information about the string syntax for named signals.<br><br>The default value is RFMXSPECAN\_VAL\_DPD\_SYNCHRONIZATION\_METHOD\_DIRECT.<br><br>Get Function: RFmxSpecAn\_DPDGetSynchronizationMethod<br>Set Function: RFmxSpecAn\_DPDSetSynchronizationMethod|
|**Values:**||

|RFMXSPECAN\_VAL\_DPD\_SYNCHRONIZATION\_METHOD\_DIRECT (1)|Synchronizes the acquired and reference waveforms assuming that sample rate is sufficient to prevent aliasing in intermediate operations. This method is recommended when measurement sampling rate is high. |
| :- | :- |
|RFMXSPECAN\_VAL\_DPD\_SYNCHRONIZATION\_METHOD\_ALIAS\_PROTECTED (2)|Synchronizes the acquired and reference waveforms while ascertaining that intermediate operations are not impacted by aliasing. This method is recommended for non-contiguous carriers separated by a large gap, and/or when measurement sampling rate is low. Refer to DPD concept help for more information. |

|||
| :- | :- |

# Dpd Carrier

# **RFMXSPECAN\_ATTR\_DPD\_AUTO\_CARRIER\_DETECTION\_ENABLED**

|**Data Type:**|int32|
| :- | :- |
|**Access:**|read/write|
|**Functions:**|RFmxSpecAn\_SetAttributeI32<br>RFmxSpecAn\_GetAttributeI32|
|**Description:**|Specifies if auto detection of carrier offset and carrier bandwidth is enabled.<br><br>You do not need to use a selector string to configure or read this attribute for the default signal instance. Refer to the Selector Strings topic for information about the string syntax for named signals.<br><br>The default value is RFMXSPECAN\_VAL\_DPD\_AUTO\_CARRIER\_DETECTION\_ENABLED\_TRUE.<br><br>Get Function: RFmxSpecAn\_DPDGetAutoCarrierDetectionEnabled<br>Set Function: RFmxSpecAn\_DPDSetAutoCarrierDetectionEnabled|
|**Values:**||

|RFMXSPECAN\_VAL\_DPD\_AUTO\_CARRIER\_DETECTION\_ENABLED\_FALSE (0)|Disables auto detection of carrier offset and carrier bandwidth. |
| :- | :- |
|RFMXSPECAN\_VAL\_DPD\_AUTO\_CARRIER\_DETECTION\_ENABLED\_TRUE (1)|Enables auto detection of carrier offset and carrier bandwidth. |

|||
| :- | :- |

# **RFMXSPECAN\_ATTR\_DPD\_NUMBER\_OF\_CARRIERS**

|**Data Type:**|int32|
| :- | :- |
|**Access:**|read/write|
|**Functions:**|RFmxSpecAn\_SetAttributeI32<br>RFmxSpecAn\_GetAttributeI32|
|**Description:**|Specifies the number of carriers in the reference waveform when you set the RFMXSPECAN\_ATTR\_DPD\_AUTO\_CARRIER\_DETECTION\_ENABLED attribute to RFMXSPECAN\_VAL\_DPD\_AUTO\_CARRIER\_DETECTION\_ENABLED\_FALSE.<br><br>You do not need to use a selector string to configure or read this attribute for the default signal instance. Refer to the Selector Strings topic for information about the string syntax for named signals.<br><br>The default value is 1.<br><br>Get Function: RFmxSpecAn\_DPDGetNumberOfCarriers<br>Set Function: RFmxSpecAn\_DPDSetNumberOfCarriers|

# **RFMXSPECAN\_ATTR\_DPD\_CARRIER\_OFFSET**

|**Data Type:**|float64|
| :- | :- |
|**Access:**|read/write|
|**Functions:**|RFmxSpecAn\_SetAttributeF64<br>RFmxSpecAn\_GetAttributeF64|
|**Description:**|Specifies the carrier offset when you set the RFMXSPECAN\_ATTR\_DPD\_AUTO\_CARRIER\_DETECTION\_ENABLED attribute to RFMXSPECAN\_VAL\_DPD\_AUTO\_CARRIER\_DETECTION\_ENABLED\_FALSE. This value is expressed in Hz.<br><br>Use 'carrier(n)' as the selector string to configure or read this attribute.<br><br>The default value is 0.<br><br>Get Function: RFmxSpecAn\_DPDGetCarrierOffset<br>Set Function: RFmxSpecAn\_DPDSetCarrierOffset|

# **RFMXSPECAN\_ATTR\_DPD\_CARRIER\_BANDWIDTH**

|**Data Type:**|float64|
| :- | :- |
|**Access:**|read/write|
|**Functions:**|RFmxSpecAn\_SetAttributeF64<br>RFmxSpecAn\_GetAttributeF64|
|**Description:**|Specifies the carrier bandwidth when you set the RFMXSPECAN\_ATTR\_DPD\_AUTO\_CARRIER\_DETECTION\_ENABLED attribute to RFMXSPECAN\_VAL\_DPD\_AUTO\_CARRIER\_DETECTION\_ENABLED\_FALSE. This value is expressed in Hz.<br><br>Use 'carrier(n)' as the selector string to configure or read this attribute.<br><br>The default value is 20 MHz.<br><br>Get Function: RFmxSpecAn\_DPDGetCarrierBandwidth<br>Set Function: RFmxSpecAn\_DPDSetCarrierBandwidth|

# **RFMXSPECAN\_ATTR\_DPD\_DUT\_AVERAGE\_INPUT\_POWER**

|**Data Type:**|float64|
| :- | :- |
|**Access:**|read/write|
|**Functions:**|RFmxSpecAn\_SetAttributeF64<br>RFmxSpecAn\_GetAttributeF64|
|**Description:**|Specifies the average power of the signal at the device under test input port. This value is expressed in dBm.<br><br>You do not need to use a selector string to configure or read this attribute for the default signal instance. Refer to the Selector Strings topic for information about the string syntax for named signals.<br><br>The default value is -20 dBm.<br><br>Get Function: RFmxSpecAn\_DPDGetDUTAverageInputPower<br>Set Function: RFmxSpecAn\_DPDSetDUTAverageInputPower|

# **RFMXSPECAN\_ATTR\_DPD\_MODEL**

|**Data Type:**|int32|
| :- | :- |
|**Access:**|read/write|
|**Functions:**|RFmxSpecAn\_SetAttributeI32<br>RFmxSpecAn\_GetAttributeI32|
|**Description:**|Specifies the DPD model used by the DPD measurement.<br><br>You do not need to use a selector string to configure or read this attribute for the default signal instance. Refer to the Selector Strings topic for information about the string syntax for named signals.<br><br>The default value is RFMXSPECAN\_VAL\_DPD\_MODEL\_LOOKUP\_TABLE.<br><br>Get Function: RFmxSpecAn\_DPDGetModel<br>Set Function: RFmxSpecAn\_DPDSetModel|
|**Values:**||

|RFMXSPECAN\_VAL\_DPD\_MODEL\_LOOKUP\_TABLE (0)|This model computes the complex gain coefficients applied when performing digital predistortion to linearize systems with negligible memory effects. |
| :- | :- |
|RFMXSPECAN\_VAL\_DPD\_MODEL\_MEMORY\_POLYNOMIAL (1)|This model computes the memory polynomial predistortion coefficients used to linearize systems with moderate memory effects. |
|RFMXSPECAN\_VAL\_DPD\_MODEL\_GENERALIZED\_MEMORY\_POLYNOMIAL (2)|This model computes the generalized memory polynomial predistortion coefficients used to linearize systems with significant memory effects. |

|||
| :- | :- |

# **RFMXSPECAN\_ATTR\_DPD\_TARGET\_GAIN\_TYPE**

|**Data Type:**|int32|
| :- | :- |
|**Access:**|read/write|
|**Functions:**|RFmxSpecAn\_SetAttributeI32<br>RFmxSpecAn\_GetAttributeI32|
|**Description:**|Specifies the gain expected from the DUT after applying DPD on the input waveform.<br><br>You do not need to use a selector string to configure or read this attribute for the default signal instance. Refer to the Selector Strings topic for information about the string syntax for named signals.<br><br>The default value is RFMXSPECAN\_VAL\_DPD\_TARGET\_GAIN\_TYPE\_AVERAGE\_GAIN.<br><br>Get Function: RFmxSpecAn\_DPDGetTargetGainType<br>Set Function: RFmxSpecAn\_DPDSetTargetGainType|
|**Values:**||

|RFMXSPECAN\_VAL\_DPD\_TARGET\_GAIN\_TYPE\_AVERAGE\_GAIN (0)|The DPD polynomial or lookup table is computed by assuming that the linearized gain expected from the DUT after applying DPD on the input waveform is equal to the average power gain provided by the DUT without DPD. |
| :- | :- |
|RFMXSPECAN\_VAL\_DPD\_TARGET\_GAIN\_TYPE\_LINEAR\_REGION\_GAIN (1)|The DPD polynomial or lookup table is computed by assuming that the linearized gain expected from the DUT after applying DPD on the input waveform is equal to the gain provided by the DUT, without DPD, to the parts of the reference waveform that do not drive the DUT into non-linear gain-expansion or compression regions of its input-output characteristics. The measurement computes the linear region gain as the average gain experienced by the parts of the reference waveform that are below a threshold which is computed as shown in the following equation: Linear region threshold (dBm) = Max {-25, Min {reference waveform power} + 6, DUT Average Input Power -15} |
|RFMXSPECAN\_VAL\_DPD\_TARGET\_GAIN\_TYPE\_PEAK\_INPUT\_POWER\_GAIN (2)|The DPD polynomial or lookup table is computed by assuming that the linearized gain expected from the DUT after applying DPD on the input waveform is equal to the average power gain provided by the DUT, without DPD, to all the samples of the reference waveform for which the magnitude is greater than the peak power in the reference waveform (dBm) - 0.5dB. |

|||
| :- | :- |

# Dpd Lookup Table

# **RFMXSPECAN\_ATTR\_DPD\_LOOKUP\_TABLE\_TYPE**

|**Data Type:**|int32|
| :- | :- |
|**Access:**|read/write|
|**Functions:**|RFmxSpecAn\_SetAttributeI32<br>RFmxSpecAn\_GetAttributeI32|
|**Description:**|Specifies the type of the DPD lookup table (LUT).<br><br>You do not need to use a selector string to configure or read this attribute for the default signal instance. Refer to the Selector Strings topic for information about the string syntax for named signals.<br><br>The default value is RFMXSPECAN\_VAL\_DPD\_LOOKUP\_TABLE\_TYPE\_LOG.<br><br>Get Function: RFmxSpecAn\_DPDGetLookupTableType<br>Set Function: RFmxSpecAn\_DPDSetLookupTableType|
|**Values:**||

|RFMXSPECAN\_VAL\_DPD\_LOOKUP\_TABLE\_TYPE\_LOG (0)|Input powers in the LUT are specified in dBm. |
| :- | :- |
|RFMXSPECAN\_VAL\_DPD\_LOOKUP\_TABLE\_TYPE\_LINEAR (1)|Input powers in the LUT are specified in watts. |

|||
| :- | :- |

# Dpd Amam Curve Fit

# **RFMXSPECAN\_ATTR\_DPD\_LOOKUP\_TABLE\_AM\_TO\_AM\_CURVE\_FIT\_ORDER**

|**Data Type:**|int32|
| :- | :- |
|**Access:**|read/write|
|**Functions:**|RFmxSpecAn\_SetAttributeI32<br>RFmxSpecAn\_GetAttributeI32|
|**Description:**|Specifies the degree of the polynomial used to approximate the device under test AM-to-AM characteristic when you set the RFMXSPECAN\_ATTR\_DPD\_MODEL attribute to RFMXSPECAN\_VAL\_DPD\_MODEL\_LOOKUP\_TABLE.<br><br>You do not need to use a selector string to configure or read this attribute for the default signal instance. Refer to the Selector Strings topic for information about the string syntax for named signals.<br><br>The default value is 7.<br><br>Get Function: RFmxSpecAn\_DPDGetLookupTableAMToAMCurveFitOrder<br>Set Function: RFmxSpecAn\_DPDSetLookupTableAMToAMCurveFitOrder|

# **RFMXSPECAN\_ATTR\_DPD\_LOOKUP\_TABLE\_AM\_TO\_AM\_CURVE\_FIT\_TYPE**

|**Data Type:**|int32|
| :- | :- |
|**Access:**|read/write|
|**Functions:**|RFmxSpecAn\_SetAttributeI32<br>RFmxSpecAn\_GetAttributeI32|
|**Description:**|Specifies the polynomial approximation cost-function of the device under test AM-to-AM characteristic when you set the RFMXSPECAN\_ATTR\_DPD\_MODEL attribute to RFMXSPECAN\_VAL\_DPD\_MODEL\_LOOKUP\_TABLE.<br><br>You do not need to use a selector string to configure or read this attribute for the default signal instance. Refer to the Selector Strings topic for information about the string syntax for named signals.<br><br>The default value is RFMXSPECAN\_VAL\_DPD\_LOOKUP\_TABLE\_AM\_TO\_AM\_CURVE\_FIT\_TYPE\_LEAST\_ABSOLUTE\_RESIDUAL.<br><br>Get Function: RFmxSpecAn\_DPDGetLookupTableAMToAMCurveFitType<br>Set Function: RFmxSpecAn\_DPDSetLookupTableAMToAMCurveFitType|
|**Values:**||

|RFMXSPECAN\_VAL\_DPD\_LOOKUP\_TABLE\_AM\_TO\_AM\_CURVE\_FIT\_TYPE\_LEAST\_SQUARE (0)|Minimizes the energy of the polynomial approximation error. |
| :- | :- |
|RFMXSPECAN\_VAL\_DPD\_LOOKUP\_TABLE\_AM\_TO\_AM\_CURVE\_FIT\_TYPE\_LEAST\_ABSOLUTE\_RESIDUAL (1)|Minimizes the magnitude of the polynomial approximation error. |
|RFMXSPECAN\_VAL\_DPD\_LOOKUP\_TABLE\_AM\_TO\_AM\_CURVE\_FIT\_TYPE\_BISQUARE (2)|Excludes the effect of data outliers while minimizing the energy of the polynomial approximation error. |

|||
| :- | :- |

# Dpd AMPM Curve Fit

# **RFMXSPECAN\_ATTR\_DPD\_LOOKUP\_TABLE\_AM\_TO\_PM\_CURVE\_FIT\_ORDER**

|**Data Type:**|int32|
| :- | :- |
|**Access:**|read/write|
|**Functions:**|RFmxSpecAn\_SetAttributeI32<br>RFmxSpecAn\_GetAttributeI32|
|**Description:**|Specifies the degree of the polynomial used to approximate the device under test AM-to-PM characteristic when you set the RFMXSPECAN\_ATTR\_DPD\_MODEL attribute to RFMXSPECAN\_VAL\_DPD\_MODEL\_LOOKUP\_TABLE.<br><br>You do not need to use a selector string to configure or read this attribute for the default signal instance. Refer to the Selector Strings topic for information about the string syntax for named signals.<br><br>The default value is 7.<br><br>Get Function: RFmxSpecAn\_DPDGetLookupTableAMToPMCurveFitOrder<br>Set Function: RFmxSpecAn\_DPDSetLookupTableAMToPMCurveFitOrder|

# **RFMXSPECAN\_ATTR\_DPD\_LOOKUP\_TABLE\_AM\_TO\_PM\_CURVE\_FIT\_TYPE**

|**Data Type:**|int32|
| :- | :- |
|**Access:**|read/write|
|**Functions:**|RFmxSpecAn\_SetAttributeI32<br>RFmxSpecAn\_GetAttributeI32|
|**Description:**|Specifies the polynomial approximation cost-function of the device under test AM-to-PM characteristic when you set the RFMXSPECAN\_ATTR\_DPD\_MODEL attribute to RFMXSPECAN\_VAL\_DPD\_MODEL\_LOOKUP\_TABLE.<br><br>You do not need to use a selector string to configure or read this attribute for the default signal instance. Refer to the Selector Strings topic for information about the string syntax for named signals.<br><br>The default value is RFMXSPECAN\_VAL\_DPD\_LOOKUP\_TABLE\_AM\_TO\_PM\_CURVE\_FIT\_TYPE\_LEAST\_ABSOLUTE\_RESIDUAL.<br><br>Get Function: RFmxSpecAn\_DPDGetLookupTableAMToPMCurveFitType<br>Set Function: RFmxSpecAn\_DPDSetLookupTableAMToPMCurveFitType|
|**Values:**||

|RFMXSPECAN\_VAL\_DPD\_LOOKUP\_TABLE\_AM\_TO\_PM\_CURVE\_FIT\_TYPE\_LEAST\_SQUARE (0)|Minimizes the energy of the polynomial approximation error. |
| :- | :- |
|RFMXSPECAN\_VAL\_DPD\_LOOKUP\_TABLE\_AM\_TO\_PM\_CURVE\_FIT\_TYPE\_LEAST\_ABSOLUTE\_RESIDUAL (1)|Minimizes the magnitude of the polynomial approximation error. |
|RFMXSPECAN\_VAL\_DPD\_LOOKUP\_TABLE\_AM\_TO\_PM\_CURVE\_FIT\_TYPE\_BISQUARE (2)|Excludes the effect of data outliers while minimizing the energy of the polynomial approximation error. |

|||
| :- | :- |

# Dpd Threshold

# **RFMXSPECAN\_ATTR\_DPD\_LOOKUP\_TABLE\_THRESHOLD\_ENABLED**

|**Data Type:**|int32|
| :- | :- |
|**Access:**|read/write|
|**Functions:**|RFmxSpecAn\_SetAttributeI32<br>RFmxSpecAn\_GetAttributeI32|
|**Description:**|Specifies whether to enable thresholding of the acquired samples to be used for the DPD measurement when you set the RFMXSPECAN\_ATTR\_DPD\_MODEL attribute to RFMXSPECAN\_VAL\_DPD\_MODEL\_LOOKUP\_TABLE.<br><br>You do not need to use a selector string to configure or read this attribute for the default signal instance. Refer to the Selector Strings topic for information about the string syntax for named signals.<br><br>The default value is RFMXSPECAN\_VAL\_DPD\_LOOKUP\_TABLE\_THRESHOLD\_ENABLED\_TRUE.<br><br>Get Function: RFmxSpecAn\_DPDGetLookupTableThresholdEnabled<br>Set Function: RFmxSpecAn\_DPDSetLookupTableThresholdEnabled|
|**Values:**||

|RFMXSPECAN\_VAL\_DPD\_LOOKUP\_TABLE\_THRESHOLD\_ENABLED\_FALSE (0)|All samples are considered for the DPD measurement. |
| :- | :- |
|RFMXSPECAN\_VAL\_DPD\_LOOKUP\_TABLE\_THRESHOLD\_ENABLED\_TRUE (1)|Only samples above the threshold level which you specify in the RFMXSPECAN\_ATTR\_DPD\_LOOKUP\_TABLE\_THRESHOLD\_LEVEL attribute are considered for the DPD measurement. |

|||
| :- | :- |

# **RFMXSPECAN\_ATTR\_DPD\_LOOKUP\_TABLE\_THRESHOLD\_TYPE**

|**Data Type:**|int32|
| :- | :- |
|**Access:**|read/write|
|**Functions:**|RFmxSpecAn\_SetAttributeI32<br>RFmxSpecAn\_GetAttributeI32|
|**Description:**|Specifies the reference for the power level used for thresholding.<br><br>You do not need to use a selector string to configure or read this attribute for the default signal instance. Refer to the Selector Strings topic for information about the string syntax for named signals.<br><br>The default value is RFMXSPECAN\_VAL\_DPD\_LOOKUP\_TABLE\_THRESHOLD\_TYPE\_RELATIVE.<br><br>Get Function: RFmxSpecAn\_DPDGetLookupTableThresholdType<br>Set Function: RFmxSpecAn\_DPDSetLookupTableThresholdType|
|**Values:**||

|RFMXSPECAN\_VAL\_DPD\_LOOKUP\_TABLE\_THRESHOLD\_TYPE\_RELATIVE (0)|The threshold is relative to the peak power of the acquired samples. |
| :- | :- |
|RFMXSPECAN\_VAL\_DPD\_LOOKUP\_TABLE\_THRESHOLD\_TYPE\_ABSOLUTE (1)|The threshold is the absolute power, in dBm. |

|||
| :- | :- |

# **RFMXSPECAN\_ATTR\_DPD\_LOOKUP\_TABLE\_THRESHOLD\_LEVEL**

|**Data Type:**|float64|
| :- | :- |
|**Access:**|read/write|
|**Functions:**|RFmxSpecAn\_SetAttributeF64<br>RFmxSpecAn\_GetAttributeF64|
|**Description:**|Specifies either the relative or absolute threshold power level based on the value of the RFMXSPECAN\_ATTR\_DPD\_LOOKUP\_TABLE\_THRESHOLD\_TYPE attribute. This value is expressed in dB or dBm.<br><br>You do not need to use a selector string to configure or read this attribute for the default signal instance. Refer to the Selector Strings topic for information about the string syntax for named signals.<br><br>The default value is -20.<br><br>Get Function: RFmxSpecAn\_DPDGetLookupTableThresholdLevel<br>Set Function: RFmxSpecAn\_DPDSetLookupTableThresholdLevel|

# **RFMXSPECAN\_ATTR\_DPD\_LOOKUP\_TABLE\_STEP\_SIZE**

|**Data Type:**|float64|
| :- | :- |
|**Access:**|read/write|
|**Functions:**|RFmxSpecAn\_SetAttributeF64<br>RFmxSpecAn\_GetAttributeF64|
|**Description:**|Specifies the step size of the input power levels in the predistortion lookup table when you set the RFMXSPECAN\_ATTR\_DPD\_MODEL attribute to RFMXSPECAN\_VAL\_DPD\_MODEL\_LOOKUP\_TABLE. This value is expressed in dB.<br><br>You do not need to use a selector string to configure or read this attribute for the default signal instance. Refer to the Selector Strings topic for information about the string syntax for named signals.<br><br>The default value is 0.1 dB.<br><br>Get Function: RFmxSpecAn\_DPDGetLookupTableStepSize<br>Set Function: RFmxSpecAn\_DPDSetLookupTableStepSize|

# Dpd Memory Polynomial

# **RFMXSPECAN\_ATTR\_DPD\_MEMORY\_POLYNOMIAL\_ORDER**

|**Data Type:**|int32|
| :- | :- |
|**Access:**|read/write|
|**Functions:**|RFmxSpecAn\_SetAttributeI32<br>RFmxSpecAn\_GetAttributeI32|
|**Description:**|Specifies the order of the DPD polynomial when you set the RFMXSPECAN\_ATTR\_DPD\_MODEL attribute to RFMXSPECAN\_VAL\_DPD\_MODEL\_MEMORY\_POLYNOMIAL or RFMXSPECAN\_VAL\_DPD\_MODEL\_GENERALIZED\_MEMORY\_POLYNOMIAL. This order value corresponds to Ka in the equation for the generalized memory polynomial.<br><br>You do not need to use a selector string to configure or read this attribute for the default signal instance. Refer to the Selector Strings topic for information about the string syntax for named signals.<br><br>The default value is 3.<br><br>Get Function: RFmxSpecAn\_DPDGetMemoryPolynomialOrder<br>Set Function: RFmxSpecAn\_DPDSetMemoryPolynomialOrder|

# **RFMXSPECAN\_ATTR\_DPD\_MEMORY\_POLYNOMIAL\_MEMORY\_DEPTH**

|**Data Type:**|int32|
| :- | :- |
|**Access:**|read/write|
|**Functions:**|RFmxSpecAn\_SetAttributeI32<br>RFmxSpecAn\_GetAttributeI32|
|**Description:**|Specifies the memory depth of the DPD polynomial when you set the RFMXSPECAN\_ATTR\_DPD\_MODEL attribute to RFMXSPECAN\_VAL\_DPD\_MODEL\_MEMORY\_POLYNOMIAL or RFMXSPECAN\_VAL\_DPD\_MODEL\_GENERALIZED\_MEMORY\_POLYNOMIAL. This depth value corresponds to Qa in the equation for the generalized memory polynomial.<br><br>You do not need to use a selector string to configure or read this attribute for the default signal instance. Refer to the Selector Strings topic for information about the string syntax for named signals.<br><br>The default value is 0.<br><br>Get Function: RFmxSpecAn\_DPDGetMemoryPolynomialMemoryDepth<br>Set Function: RFmxSpecAn\_DPDSetMemoryPolynomialMemoryDepth|

# Dpd Cross Terms

# **RFMXSPECAN\_ATTR\_DPD\_MEMORY\_POLYNOMIAL\_LEAD\_ORDER**

|**Data Type:**|int32|
| :- | :- |
|**Access:**|read/write|
|**Functions:**|RFmxSpecAn\_SetAttributeI32<br>RFmxSpecAn\_GetAttributeI32|
|**Description:**|Specifies the lead order cross term of the DPD polynomial when you set the RFMXSPECAN\_ATTR\_DPD\_MODEL attribute to RFMXSPECAN\_VAL\_DPD\_MODEL\_GENERALIZED\_MEMORY\_POLYNOMIAL. This term value corresponds to Kc in the equation for the generalized memory polynomial.<br><br>You do not need to use a selector string to configure or read this attribute for the default signal instance. Refer to the Selector Strings topic for information about the string syntax for named signals.<br><br>The default value is 0.<br><br>Get Function: RFmxSpecAn\_DPDGetMemoryPolynomialLeadOrder<br>Set Function: RFmxSpecAn\_DPDSetMemoryPolynomialLeadOrder|

# **RFMXSPECAN\_ATTR\_DPD\_MEMORY\_POLYNOMIAL\_LAG\_ORDER**

|**Data Type:**|int32|
| :- | :- |
|**Access:**|read/write|
|**Functions:**|RFmxSpecAn\_SetAttributeI32<br>RFmxSpecAn\_GetAttributeI32|
|**Description:**|Specifies the lag order cross term of the DPD polynomial when you set the RFMXSPECAN\_ATTR\_DPD\_MODEL attribute to RFMXSPECAN\_VAL\_DPD\_MODEL\_GENERALIZED\_MEMORY\_POLYNOMIAL. This term value corresponds to Kb in the equation for the generalized memory polynomial.<br><br>You do not need to use a selector string to configure or read this attribute for the default signal instance. Refer to the Selector Strings topic for information about the string syntax for named signals.<br><br>The default value is 0.<br><br>Get Function: RFmxSpecAn\_DPDGetMemoryPolynomialLagOrder<br>Set Function: RFmxSpecAn\_DPDSetMemoryPolynomialLagOrder|

# **RFMXSPECAN\_ATTR\_DPD\_MEMORY\_POLYNOMIAL\_LEAD\_MEMORY\_DEPTH**

|**Data Type:**|int32|
| :- | :- |
|**Access:**|read/write|
|**Functions:**|RFmxSpecAn\_SetAttributeI32<br>RFmxSpecAn\_GetAttributeI32|
|**Description:**|Specifies the lead memory depth cross term of the DPD polynomial when you set the RFMXSPECAN\_ATTR\_DPD\_MODEL attribute to RFMXSPECAN\_VAL\_DPD\_MODEL\_GENERALIZED\_MEMORY\_POLYNOMIAL. This term value corresponds to Qc in the equation for the generalized memory polynomial. The value of the RFMXSPECAN\_ATTR\_DPD\_MEMORY\_POLYNOMIAL\_LEAD\_MEMORY\_DEPTH attribute must be greater than or equal to the value of the RFMXSPECAN\_ATTR\_DPD\_MEMORY\_POLYNOMIAL\_MAXIMUM\_LEAD attribute.<br><br>You do not need to use a selector string to configure or read this attribute for the default signal instance. Refer to the Selector Strings topic for information about the string syntax for named signals.<br><br>The default value is 0.<br><br>Get Function: RFmxSpecAn\_DPDGetMemoryPolynomialLeadMemoryDepth<br>Set Function: RFmxSpecAn\_DPDSetMemoryPolynomialLeadMemoryDepth|

# **RFMXSPECAN\_ATTR\_DPD\_MEMORY\_POLYNOMIAL\_LAG\_MEMORY\_DEPTH**

|**Data Type:**|int32|
| :- | :- |
|**Access:**|read/write|
|**Functions:**|RFmxSpecAn\_SetAttributeI32<br>RFmxSpecAn\_GetAttributeI32|
|**Description:**|Specifies the lag memory depth cross term of the DPD polynomial when you set the RFMXSPECAN\_ATTR\_DPD\_MODEL attribute to RFMXSPECAN\_VAL\_DPD\_MODEL\_GENERALIZED\_MEMORY\_POLYNOMIAL. This term value corresponds to Qb in the equation for the generalized memory polynomial.<br><br>You do not need to use a selector string to configure or read this attribute for the default signal instance. Refer to the Selector Strings topic for information about the string syntax for named signals.<br><br>The default value is 0.<br><br>Get Function: RFmxSpecAn\_DPDGetMemoryPolynomialLagMemoryDepth<br>Set Function: RFmxSpecAn\_DPDSetMemoryPolynomialLagMemoryDepth|

# **RFMXSPECAN\_ATTR\_DPD\_MEMORY\_POLYNOMIAL\_MAXIMUM\_LEAD**

|**Data Type:**|int32|
| :- | :- |
|**Access:**|read/write|
|**Functions:**|RFmxSpecAn\_SetAttributeI32<br>RFmxSpecAn\_GetAttributeI32|
|**Description:**|Specifies the maximum lead stagger cross term of the DPD polynomial when you set the RFMXSPECAN\_ATTR\_DPD\_MODEL attribute to RFMXSPECAN\_VAL\_DPD\_MODEL\_GENERALIZED\_MEMORY\_POLYNOMIAL. This term value corresponds to Mc in the equation for the generalized memory polynomial.<br><br>You do not need to use a selector string to configure or read this attribute for the default signal instance. Refer to the Selector Strings topic for information about the string syntax for named signals.<br><br>The default value is 0.<br><br>Get Function: RFmxSpecAn\_DPDGetMemoryPolynomialMaximumLead<br>Set Function: RFmxSpecAn\_DPDSetMemoryPolynomialMaximumLead|

# **RFMXSPECAN\_ATTR\_DPD\_MEMORY\_POLYNOMIAL\_MAXIMUM\_LAG**

|**Data Type:**|int32|
| :- | :- |
|**Access:**|read/write|
|**Functions:**|RFmxSpecAn\_SetAttributeI32<br>RFmxSpecAn\_GetAttributeI32|
|**Description:**|Specifies the maximum lag stagger cross term of the DPD polynomial when you set the RFMXSPECAN\_ATTR\_DPD\_MODEL attribute to RFMXSPECAN\_VAL\_DPD\_MODEL\_GENERALIZED\_MEMORY\_POLYNOMIAL. This term value corresponds to Mb in the equation for the generalized memory polynomial.<br><br>You do not need to use a selector string to configure or read this attribute for the default signal instance. Refer to the Selector Strings topic for information about the string syntax for named signals.<br><br>The default value is 0.<br><br>Get Function: RFmxSpecAn\_DPDGetMemoryPolynomialMaximumLag<br>Set Function: RFmxSpecAn\_DPDSetMemoryPolynomialMaximumLag|

# **RFMXSPECAN\_ATTR\_DPD\_ITERATIVE\_DPD\_ENABLED**

|**Data Type:**|int32|
| :- | :- |
|**Access:**|read/write|
|**Functions:**|RFmxSpecAn\_SetAttributeI32<br>RFmxSpecAn\_GetAttributeI32|
|**Description:**|Specifies whether to enable iterative computation of the DPD Results DPD Polynomial using indirect-learning architecture.<br><br>You do not need to use a selector string to configure or read this attribute for the default signal instance. Refer to the Selector Strings topic for information about the string syntax for named signals.<br><br>The default value is RFMXSPECAN\_VAL\_DPD\_ITERATIVE\_DPD\_ENABLED\_FALSE.<br><br>Get Function: RFmxSpecAn\_DPDGetIterativeDPDEnabled<br>Set Function: RFmxSpecAn\_DPDSetIterativeDPDEnabled|
|**Values:**||

|RFMXSPECAN\_VAL\_DPD\_ITERATIVE\_DPD\_ENABLED\_FALSE (0)|RFmx computes the DPD Results DPD Polynomial without considering the value of the DPD Previous DPD Polynomial. |
| :- | :- |
|RFMXSPECAN\_VAL\_DPD\_ITERATIVE\_DPD\_ENABLED\_TRUE (1)|RFmx computes the DPD Results DPD Polynomial based on the value of the DPD Previous DPD Polynomial. |

|||
| :- | :- |

# **RFMXSPECAN\_ATTR\_DPD\_FREQUENCY\_OFFSET\_CORRECTION\_ENABLED**

|**Data Type:**|int32|
| :- | :- |
|**Access:**|read/write|
|**Functions:**|RFmxSpecAn\_SetAttributeI32<br>RFmxSpecAn\_GetAttributeI32|
|**Description:**|Specifies whether to enable frequency offset correction for the DPD measurement.<br><br>You do not need to use a selector string to configure or read this attribute for the default signal instance. Refer to the Selector Strings topic for information about the string syntax for named signals.<br><br>The default value is RFMXSPECAN\_VAL\_DPD\_FREQUENCY\_OFFSET\_CORRECTION\_ENABLED\_TRUE.<br><br>Get Function: RFmxSpecAn\_DPDGetFrequencyOffsetCorrectionEnabled<br>Set Function: RFmxSpecAn\_DPDSetFrequencyOffsetCorrectionEnabled|
|**Values:**||

|RFMXSPECAN\_VAL\_DPD\_FREQUENCY\_OFFSET\_CORRECTION\_ENABLED\_FALSE (0)|The measurement computes and corrects any frequency offset between the reference and the acquired waveforms. |
| :- | :- |
|RFMXSPECAN\_VAL\_DPD\_FREQUENCY\_OFFSET\_CORRECTION\_ENABLED\_TRUE (1)|The measurement does not perform frequency offset correction. |

|||
| :- | :- |

# **RFMXSPECAN\_ATTR\_DPD\_IQ\_ORIGIN\_OFFSET\_CORRECTION\_ENABLED**

|**Data Type:**|int32|
| :- | :- |
|**Access:**|read/write|
|**Functions:**|RFmxSpecAn\_SetAttributeI32<br>RFmxSpecAn\_GetAttributeI32|
|**Description:**|Enables the IQ origin offset correction for the measurement.<br><br>When you set this attribute to True, the measurement computes and corrects any origin offset between the reference and the acquired waveforms. When you set this attribute to False, origin offset correction is not performed.<br><br>The default value is RFMXSPECAN\_VAL\_DPD\_IQ\_ORIGIN\_OFFSET\_CORRECTION\_ENABLED\_TRUE.<br><br>Get Function: RFmxSpecAn\_DPDGetIQOriginOffsetCorrectionEnabled<br>Set Function: RFmxSpecAn\_DPDSetIQOriginOffsetCorrectionEnabled|
|**Values:**||

|RFMXSPECAN\_VAL\_DPD\_IQ\_ORIGIN\_OFFSET\_CORRECTION\_ENABLED\_FALSE (0)|Disables IQ origin offset correction. |
| :- | :- |
|RFMXSPECAN\_VAL\_DPD\_IQ\_ORIGIN\_OFFSET\_CORRECTION\_ENABLED\_TRUE (1)|Enables IQ origin offset correction. |

|||
| :- | :- |

# Dpd Averaging

# **RFMXSPECAN\_ATTR\_DPD\_AVERAGING\_ENABLED**

|**Data Type:**|int32|
| :- | :- |
|**Access:**|read/write|
|**Functions:**|RFmxSpecAn\_SetAttributeI32<br>RFmxSpecAn\_GetAttributeI32|
|**Description:**|Specifies whether to enable averaging for the DPD measurement.<br><br>You do not need to use a selector string to configure or read this attribute for the default signal instance. Refer to the Selector Strings topic for information about the string syntax for named signals.<br><br>The default value is RFMXSPECAN\_VAL\_DPD\_AVERAGING\_ENABLED\_FALSE.<br><br>Get Function: RFmxSpecAn\_DPDGetAveragingEnabled<br>Set Function: RFmxSpecAn\_DPDSetAveragingEnabled|
|**Values:**||

|RFMXSPECAN\_VAL\_DPD\_AVERAGING\_ENABLED\_FALSE (0)|The measurement is performed on a single acquisition. |
| :- | :- |
|RFMXSPECAN\_VAL\_DPD\_AVERAGING\_ENABLED\_TRUE (1)|The DPD measurement uses the RFMXSPECAN\_ATTR\_DPD\_AVERAGING\_COUNT attribute as the number of acquisitions over which the signal for the DPD measurement is averaged. |

|||
| :- | :- |

# **RFMXSPECAN\_ATTR\_DPD\_AVERAGING\_COUNT**

|**Data Type:**|int32|
| :- | :- |
|**Access:**|read/write|
|**Functions:**|RFmxSpecAn\_SetAttributeI32<br>RFmxSpecAn\_GetAttributeI32|
|**Description:**|Specifies the number of acquisitions used for averaging when you set the RFMXSPECAN\_ATTR\_DPD\_AVERAGING\_ENABLED attribute to RFMXSPECAN\_VAL\_DPD\_AVERAGING\_ENABLED\_TRUE.<br><br>You do not need to use a selector string to configure or read this attribute for the default signal instance. Refer to the Selector Strings topic for information about the string syntax for named signals.<br><br>The default value is 10.<br><br>Get Function: RFmxSpecAn\_DPDGetAveragingCount<br>Set Function: RFmxSpecAn\_DPDSetAveragingCount|

# **RFMXSPECAN\_ATTR\_DPD\_MAXIMUM\_TIMING\_ERROR**

|**Data Type:**|float64|
| :- | :- |
|**Access:**|read/write|
|**Functions:**|RFmxSpecAn\_SetAttributeF64<br>RFmxSpecAn\_GetAttributeF64|
|**Description:**|Specifies the maximum time alignment error expected between the acquired and the reference waveforms. This value is expressed in seconds.<br><br>You do not need to use a selector string to configure or read this attribute for the default signal instance. Refer to the Selector Strings topic for information about the string syntax for named signals.<br><br>The default value is 0.00002.<br><br>Get Function: RFmxSpecAn\_DPDGetMaximumTimingError<br>Set Function: RFmxSpecAn\_DPDSetMaximumTimingError|

# **RFMXSPECAN\_ATTR\_DPD\_NMSE\_ENABLED**

|**Data Type:**|int32|
| :- | :- |
|**Access:**|read/write|
|**Functions:**|RFmxSpecAn\_SetAttributeI32<br>RFmxSpecAn\_GetAttributeI32|
|**Description:**|Specifies whether to enable the normalized mean-squared error (NMSE) computation.<br><br>You do not need to use a selector string to configure or read this attribute for the default signal instance. Refer to the Selector Strings topic for information about the string syntax for named signals.<br><br>The default value is RFMXSPECAN\_VAL\_DPD\_NMSE\_ENABLED\_FALSE.<br><br>Get Function: RFmxSpecAn\_DPDGetNMSEEnabled<br>Set Function: RFmxSpecAn\_DPDSetNMSEEnabled|
|**Values:**||

|RFMXSPECAN\_VAL\_DPD\_NMSE\_ENABLED\_FALSE (0)|Disables NMSE computation. NaN is returned as NMSE. |
| :- | :- |
|RFMXSPECAN\_VAL\_DPD\_NMSE\_ENABLED\_TRUE (1)|Enables NMSE computation. |

|||
| :- | :- |

# Pre Dpd

# **RFMXSPECAN\_ATTR\_DPD\_PRE\_DPD\_CFR\_ENABLED**

|**Data Type:**|int32|
| :- | :- |
|**Access:**|read/write|
|**Functions:**|RFmxSpecAn\_SetAttributeI32<br>RFmxSpecAn\_GetAttributeI32|
|**Description:**|Specifies whether to enable the crest factor reduction (CFR) when applying pre-DPD signal conditioning.<br><br>You do not need to use a selector string to configure or read this attribute for the default signal instance. Refer to the Selector Strings topic for information about the string syntax for named signals.<br><br>The default value is RFMXSPECAN\_VAL\_DPD\_PRE\_DPD\_CFR\_ENABLED\_FALSE.<br><br>Get Function: RFmxSpecAn\_DPDGetPreDPDCFREnabled<br>Set Function: RFmxSpecAn\_DPDSetPreDPDCFREnabled|
|**Values:**||

|RFMXSPECAN\_VAL\_DPD\_PRE\_DPD\_CFR\_ENABLED\_FALSE (0)|Disables the CFR. The RFmxSpecAn\_DPDApplyPreDPDSignalConditioning function returns an error when the CFR is disabled. |
| :- | :- |
|RFMXSPECAN\_VAL\_DPD\_PRE\_DPD\_CFR\_ENABLED\_TRUE (1)|Enables the CFR. |

|||
| :- | :- |

# **RFMXSPECAN\_ATTR\_DPD\_PRE\_DPD\_CFR\_METHOD**

|**Data Type:**|int32|
| :- | :- |
|**Access:**|read/write|
|**Functions:**|RFmxSpecAn\_SetAttributeI32<br>RFmxSpecAn\_GetAttributeI32|
|**Description:**|Specifies the method used to perform crest factor reduction (CFR) when you set the RFMXSPECAN\_ATTR\_DPD\_PRE\_DPD\_CFR\_ENABLED attribute to RFMXSPECAN\_VAL\_DPD\_PRE\_DPD\_CFR\_ENABLED\_TRUE. Refer to DPD concept topic for more information about CFR methods.<br><br>You do not need to use a selector string to configure or read this attribute for the default signal instance. Refer to the Selector Strings topic for information about the string syntax for named signals.<br><br>The default value is RFMXSPECAN\_VAL\_DPD\_PRE\_DPD\_CFR\_METHOD\_CLIPPING.<br><br>Get Function: RFmxSpecAn\_DPDGetPreDPDCFRMethod<br>Set Function: RFmxSpecAn\_DPDSetPreDPDCFRMethod|
|**Values:**||

|RFMXSPECAN\_VAL\_DPD\_PRE\_DPD\_CFR\_METHOD\_CLIPPING (0)|Hard clips the signal such that the target PAPR is achieved. |
| :- | :- |
|RFMXSPECAN\_VAL\_DPD\_PRE\_DPD\_CFR\_METHOD\_PEAK\_WINDOWING (1)|Scales the peaks in the signal using weighted window function to get smooth peaks and achieve the target PAPR. |
|RFMXSPECAN\_VAL\_DPD\_PRE\_DPD\_CFR\_METHOD\_SIGMOID (2)|Scales the peaks using modified sigmoid transfer function to get smooth peaks and achieve the target PAPR. This method does not support the filter operation. |

|||
| :- | :- |

# **RFMXSPECAN\_ATTR\_DPD\_PRE\_DPD\_CFR\_MAXIMUM\_ITERATIONS**

|**Data Type:**|int32|
| :- | :- |
|**Access:**|read/write|
|**Functions:**|RFmxSpecAn\_SetAttributeI32<br>RFmxSpecAn\_GetAttributeI32|
|**Description:**|Specifies the maximum number of iterations allowed to converge waveform PAPR to target PAPR, when you set the RFMXSPECAN\_ATTR\_DPD\_PRE\_DPD\_CFR\_ENABLED attribute to RFMXSPECAN\_VAL\_DPD\_PRE\_DPD\_CFR\_ENABLED\_TRUE.<br><br>You do not need to use a selector string to configure or read this attribute for the default signal instance. Refer to the Selector Strings topic for information about the string syntax for named signals.<br><br>The default value is 10.<br><br>Get Function: RFmxSpecAn\_DPDGetPreDPDCFRMaximumIterations<br>Set Function: RFmxSpecAn\_DPDSetPreDPDCFRMaximumIterations|

# **RFMXSPECAN\_ATTR\_DPD\_PRE\_DPD\_CFR\_TARGET\_PAPR**

|**Data Type:**|float64|
| :- | :- |
|**Access:**|read/write|
|**Functions:**|RFmxSpecAn\_SetAttributeF64<br>RFmxSpecAn\_GetAttributeF64|
|**Description:**|Specifies the target peak-to-average power ratio when you set the RFMXSPECAN\_ATTR\_DPD\_PRE\_DPD\_CFR\_ENABLED attribute to RFMXSPECAN\_VAL\_DPD\_PRE\_DPD\_CFR\_ENABLED\_TRUE. This value is expressed in dB.<br><br>You do not need to use a selector string to configure or read this attribute for the default signal instance. Refer to the Selector Strings topic for information about the string syntax for named signals.<br><br>The default value is 8.<br><br>Get Function: RFmxSpecAn\_DPDGetPreDPDCFRTargetPAPR<br>Set Function: RFmxSpecAn\_DPDSetPreDPDCFRTargetPAPR|

# Dpd Peak Windowing

# **RFMXSPECAN\_ATTR\_DPD\_PRE\_DPD\_CFR\_WINDOW\_LENGTH**

|**Data Type:**|int32|
| :- | :- |
|**Access:**|read/write|
|**Functions:**|RFmxSpecAn\_SetAttributeI32<br>RFmxSpecAn\_GetAttributeI32|
|**Description:**|Specifies the maximum window length to be used when you set the RFMXSPECAN\_ATTR\_DPD\_PRE\_DPD\_CFR\_ENABLED attribute to RFMXSPECAN\_VAL\_DPD\_PRE\_DPD\_CFR\_ENABLED\_TRUE and the RFMXSPECAN\_ATTR\_DPD\_PRE\_DPD\_CFR\_METHOD attribute to RFMXSPECAN\_VAL\_DPD\_PRE\_DPD\_CFR\_METHOD\_PEAK\_WINDOWING.<br><br>You do not need to use a selector string to configure or read this attribute for the default signal instance. Refer to the Selector Strings topic for information about the string syntax for named signals.<br><br>The default value is 10.<br><br>Get Function: RFmxSpecAn\_DPDGetPreDPDCFRWindowLength<br>Set Function: RFmxSpecAn\_DPDSetPreDPDCFRWindowLength|

# **RFMXSPECAN\_ATTR\_DPD\_PRE\_DPD\_CFR\_WINDOW\_TYPE**

|**Data Type:**|int32|
| :- | :- |
|**Access:**|read/write|
|**Functions:**|RFmxSpecAn\_SetAttributeI32<br>RFmxSpecAn\_GetAttributeI32|
|**Description:**|Specifies the window type to be used when you set the RFMXSPECAN\_ATTR\_DPD\_PRE\_DPD\_CFR\_ENABLED attribute to RFMXSPECAN\_VAL\_DPD\_PRE\_DPD\_CFR\_ENABLED\_TRUE and the RFMXSPECAN\_ATTR\_DPD\_PRE\_DPD\_CFR\_METHOD attribute to RFMXSPECAN\_VAL\_DPD\_PRE\_DPD\_CFR\_METHOD\_PEAK\_WINDOWING.<br><br>You do not need to use a selector string to configure or read this attribute for the default signal instance. Refer to the Selector Strings topic for information about the string syntax for named signals.<br><br>The default value is Kaiser-Bessel.<br><br>Get Function: RFmxSpecAn\_DPDGetPreDPDCFRWindowType<br>Set Function: RFmxSpecAn\_DPDSetPreDPDCFRWindowType|
|**Values:**||

|RFMXSPECAN\_VAL\_DPD\_PRE\_DPD\_CFR\_WINDOW\_TYPE\_FLAT\_TOP (1)|Uses the flat top window function to scale peaks. |
| :- | :- |
|RFMXSPECAN\_VAL\_DPD\_PRE\_DPD\_CFR\_WINDOW\_TYPE\_HANNING (2)|Uses the Hanning window function to scale peaks. |
|RFMXSPECAN\_VAL\_DPD\_PRE\_DPD\_CFR\_WINDOW\_TYPE\_HAMMING (3)|Uses the Hamming window function to scale peaks. |
|RFMXSPECAN\_VAL\_DPD\_PRE\_DPD\_CFR\_WINDOW\_TYPE\_GAUSSIAN (4)|Uses the Gaussian window function to scale peaks. |
|RFMXSPECAN\_VAL\_DPD\_PRE\_DPD\_CFR\_WINDOW\_TYPE\_BLACKMAN (5)|Uses the Blackman window function to scale peaks. |
|RFMXSPECAN\_VAL\_DPD\_PRE\_DPD\_CFR\_WINDOW\_TYPE\_BLACKMAN\_HARRIS (6)|Uses the Blackman-Harris window function to scale peaks. |
|RFMXSPECAN\_VAL\_DPD\_PRE\_DPD\_CFR\_WINDOW\_TYPE\_KAISER\_BESSEL (7)|Uses the Kaiser-Bessel window function to scale peaks. |

|||
| :- | :- |

# Dpd Sigmoid

# **RFMXSPECAN\_ATTR\_DPD\_PRE\_DPD\_CFR\_SHAPING\_FACTOR**

|**Data Type:**|float64|
| :- | :- |
|**Access:**|read/write|
|**Functions:**|RFmxSpecAn\_SetAttributeF64<br>RFmxSpecAn\_GetAttributeF64|
|**Description:**|Specifies the shaping factor to be used when you set the RFMXSPECAN\_ATTR\_DPD\_PRE\_DPD\_CFR\_ENABLED attribute to RFMXSPECAN\_VAL\_DPD\_PRE\_DPD\_CFR\_ENABLED\_TRUE and the RFMXSPECAN\_ATTR\_DPD\_PRE\_DPD\_CFR\_METHOD attribute to RFMXSPECAN\_VAL\_DPD\_PRE\_DPD\_CFR\_METHOD\_SIGMOID. Refer to the DPD concept topic for more information about shaping factor.<br><br>You do not need to use a selector string to configure or read this attribute for the default signal instance. Refer to the Selector Strings topic for information about the string syntax for named signals.<br><br>The default value is 5.<br><br>Get Function: RFmxSpecAn\_DPDGetPreDPDCFRShapingFactor<br>Set Function: RFmxSpecAn\_DPDSetPreDPDCFRShapingFactor|

# **RFMXSPECAN\_ATTR\_DPD\_PRE\_DPD\_CFR\_SHAPING\_THRESHOLD**

|**Data Type:**|float64|
| :- | :- |
|**Access:**|read/write|
|**Functions:**|RFmxSpecAn\_SetAttributeF64<br>RFmxSpecAn\_GetAttributeF64|
|**Description:**|Specifies the shaping threshold to be used when you set the RFMXSPECAN\_ATTR\_DPD\_PRE\_DPD\_CFR\_ENABLED attribute to RFMXSPECAN\_VAL\_DPD\_PRE\_DPD\_CFR\_ENABLED\_TRUE and the RFMXSPECAN\_ATTR\_DPD\_PRE\_DPD\_CFR\_METHOD attribute to RFMXSPECAN\_VAL\_DPD\_PRE\_DPD\_CFR\_METHOD\_SIGMOID. This value is expressed in dB. Refer to the DPD concept topic for more information about shaping threshold.<br><br>You do not need to use a selector string to configure or read this attribute for the default signal instance. Refer to the Selector Strings topic for information about the string syntax for named signals.<br><br>The default value is -5.<br><br>Get Function: RFmxSpecAn\_DPDGetPreDPDCFRShapingThreshold<br>Set Function: RFmxSpecAn\_DPDSetPreDPDCFRShapingThreshold|

# **RFMXSPECAN\_ATTR\_DPD\_PRE\_DPD\_CFR\_FILTER\_ENABLED**

|**Data Type:**|int32|
| :- | :- |
|**Access:**|read/write|
|**Functions:**|RFmxSpecAn\_SetAttributeI32<br>RFmxSpecAn\_GetAttributeI32|
|**Description:**|Specifies whether to enable the filtering operation when you set the RFMXSPECAN\_ATTR\_DPD\_APPLY\_DPD\_CFR\_ENABLED attribute to RFMXSPECAN\_VAL\_DPD\_APPLY\_DPD\_CFR\_ENABLED\_TRUE. Refer to DPD concept topic for more information about filtering.<br><br>You do not need to use a selector string to configure or read this attribute for the default signal instance. Refer to the Selector Strings topic for information about the string syntax for named signals.<br><br>The default value is RFMXSPECAN\_VAL\_DPD\_\_PRE\_DPD\_CFR\_FILTER\_ENABLED\_FALSE.<br><br>Get Function: RFmxSpecAn\_DPDGetPreDPDCFRFilterEnabled<br>Set Function: RFmxSpecAn\_DPDSetPreDPDCFRFilterEnabled|
|**Values:**||

|RFMXSPECAN\_VAL\_DPD\_PRE\_DPD\_CFR\_FILTER\_ENABLED\_FALSE (0)|Disables the filter operation when performing CFR. |
| :- | :- |
|RFMXSPECAN\_VAL\_DPD\_PRE\_DPD\_CFR\_FILTER\_ENABLED\_TRUE (1)|Enables filter operation when performing CFR. Filter operation is not supported when you set the RFMXSPECAN\_ATTR\_DPD\_PRE\_DPD\_CFR\_METHOD attribute to RFMXSPECAN\_VAL\_DPD\_PRE\_DPD\_CFR\_METHOD\_SIGMOID. |

|||
| :- | :- |

# **RFMXSPECAN\_ATTR\_DPD\_PRE\_DPD\_CFR\_NUMBER\_OF\_CARRIERS**

|**Data Type:**|int32|
| :- | :- |
|**Access:**|read/write|
|**Functions:**|RFmxSpecAn\_SetAttributeI32<br>RFmxSpecAn\_GetAttributeI32|
|**Description:**|Specifies the number of carriers in the input waveform when you set the RFMXSPECAN\_ATTR\_DPD\_PRE\_DPD\_CFR\_ENABLED attribute and the RFMXSPECAN\_ATTR\_DPD\_PRE\_DPD\_CFR\_FILTER\_ENABLED attribute to RFMXSPECAN\_VAL\_DPD\_PRE\_DPD\_CFR\_ENABLED\_TRUE.<br><br>You do not need to use a selector string to configure or read this attribute for the default signal instance. Refer to the Selector Strings topic for information about the string syntax for named signals.<br><br>The default value is 1.<br><br>Get Function: RFmxSpecAn\_DPDGetPreDPDCFRNumberOfCarriers<br>Set Function: RFmxSpecAn\_DPDSetPreDPDCFRNumberOfCarriers|

# **RFMXSPECAN\_ATTR\_DPD\_PRE\_DPD\_CARRIER\_OFFSET**

|**Data Type:**|float64|
| :- | :- |
|**Access:**|read/write|
|**Functions:**|RFmxSpecAn\_SetAttributeF64<br>RFmxSpecAn\_GetAttributeF64|
|**Description:**|Specifies the carrier offset relative to the center of the complex baseband equivalent of the RF signal when you set the RFMXSPECAN\_ATTR\_DPD\_PRE\_DPD\_CFR\_ENABLED attribute and the RFMXSPECAN\_ATTR\_DPD\_PRE\_DPD\_CFR\_FILTER\_ENABLED attribute to RFMXSPECAN\_VAL\_DPD\_PRE\_DPD\_CFR\_ENABLED\_TRUE. This value is expressed in Hz.<br><br>Use 'carrier(n)' as the selector string to configure or read this attribute.<br><br>The default value is 0.<br><br>Get Function: RFmxSpecAn\_DPDGetPreDPDCarrierOffset<br>Set Function: RFmxSpecAn\_DPDSetPreDPDCarrierOffset|

# **RFMXSPECAN\_ATTR\_DPD\_PRE\_DPD\_CARRIER\_BANDWIDTH**

|**Data Type:**|float64|
| :- | :- |
|**Access:**|read/write|
|**Functions:**|RFmxSpecAn\_SetAttributeF64<br>RFmxSpecAn\_GetAttributeF64|
|**Description:**|Specifies the carrier bandwidth when you set the RFMXSPECAN\_ATTR\_DPD\_PRE\_DPD\_CFR\_ENABLED attribute and the RFMXSPECAN\_ATTR\_DPD\_PRE\_DPD\_CFR\_FILTER\_ENABLED attribute to RFMXSPECAN\_VAL\_DPD\_PRE\_DPD\_CFR\_ENABLED\_TRUE. This value is expressed in Hz.<br><br>Use 'carrier(n)' as the selector string to configure or read this attribute.<br><br>The default value is 20 MHz.<br><br>Get Function: RFmxSpecAn\_DPDGetPreDPDCarrierBandwidth<br>Set Function: RFmxSpecAn\_DPDSetPreDPDCarrierBandwidth|

# **RFMXSPECAN\_ATTR\_DPD\_ALL\_TRACES\_ENABLED**

|**Data Type:**|int32|
| :- | :- |
|**Access:**|read/write|
|**Functions:**|RFmxSpecAn\_SetAttributeI32<br>RFmxSpecAn\_GetAttributeI32|
|**Description:**|Specifies whether to enable the traces to be stored and retrieved after performing the DPD measurement.<br><br>You do not need to use a selector string to configure or read this attribute for the default signal instance. Refer to the Selector Strings topic for information about the string syntax for named signals.<br><br>The default value is RFMXSPECAN\_VAL\_FALSE.<br><br>Get Function: RFmxSpecAn\_DPDGetAllTracesEnabled<br>Set Function: RFmxSpecAn\_DPDSetAllTracesEnabled|

# **RFMXSPECAN\_ATTR\_DPD\_NUMBER\_OF\_ANALYSIS\_THREADS**

|**Data Type:**|int32|
| :- | :- |
|**Access:**|read/write|
|**Functions:**|RFmxSpecAn\_SetAttributeI32<br>RFmxSpecAn\_GetAttributeI32|
|**Description:**|Specifies the maximum number of threads used for parallelism of the DPD measurement.<br><br>The number of threads can range from 1 to the number of physical cores. However, the number of threads you set may not all be used in calculations. The actual number of threads used depends on the problem size, system resources, data availability, and other considerations. <br><br>You do not need to use a selector string to configure or read this attribute for the default signal instance. Refer to the Selector Strings topic for information about the string syntax for named signals.<br><br>The default value is 1.<br><br>Get Function: RFmxSpecAn\_DPDGetNumberofAnalysisThreads<br>Set Function: RFmxSpecAn\_DPDSetNumberofAnalysisThreads|

# Dpd Apply Dpd

# **RFMXSPECAN\_ATTR\_DPD\_APPLY\_DPD\_CONFIGURATION\_INPUT**

|**Data Type:**|int32|
| :- | :- |
|**Access:**|read/write|
|**Functions:**|RFmxSpecAn\_SetAttributeI32<br>RFmxSpecAn\_GetAttributeI32|
|**Description:**|Specifies whether to use the configuration parameters used by the DPD measurement for applying DPD.<br><br>You do not need to use a selector string to configure or read this attribute for the default signal instance. Refer to the Selector Strings topic for information about the string syntax for named signals.<br><br>The default value is RFMXSPECAN\_VAL\_DPD\_APPLY\_DPD\_CONFIGURATION\_INPUT\_MEASUREMENT.<br><br>Get Function: RFmxSpecAn\_DPDGetApplyDPDConfigurationInput<br>Set Function: RFmxSpecAn\_DPDSetApplyDPDConfigurationInput|
|**Values:**||

|RFMXSPECAN\_VAL\_DPD\_APPLY\_DPD\_CONFIGURATION\_INPUT\_MEASUREMENT (0)|Uses the computed DPD polynomial or lookup table for applying DPD on an input waveform using the same RFmx session handle. The configuration parameters for applying DPD such as the RFMXSPECAN\_ATTR\_DPD\_DUT\_AVERAGE\_INPUT\_POWER, RFMXSPECAN\_ATTR\_DPD\_MODEL, RFMXSPECAN\_ATTR\_DPD\_MEASUREMENT\_SAMPLE\_RATE, DPD polynomial, and lookup table are obtained from the DPD measurement configuration. |
| :- | :- |
|RFMXSPECAN\_VAL\_DPD\_APPLY\_DPD\_CONFIGURATION\_INPUT\_USER (1)|Applies DPD by using a computed DPD polynomial or lookup table on an input waveform. You must set the configuration parameters for applying DPD such as the RFMXSPECAN\_ATTR\_DPD\_APPLY\_DPD\_USER\_DUT\_AVERAGE\_INPUT\_POWER, RFMXSPECAN\_ATTR\_DPD\_APPLY\_DPD\_USER\_DPD\_MODEL, RFMXSPECAN\_ATTR\_DPD\_APPLY\_DPD\_USER\_MEASUREMENT\_SAMPLE\_RATE, DPD polynomial, and lookup table. |

|||
| :- | :- |

# **RFMXSPECAN\_ATTR\_DPD\_APPLY\_DPD\_LOOKUP\_TABLE\_CORRECTION\_TYPE**

|**Data Type:**|int32|
| :- | :- |
|**Access:**|read/write|
|**Functions:**|RFmxSpecAn\_SetAttributeI32<br>RFmxSpecAn\_GetAttributeI32|
|**Description:**|Specifies the predistortion type when you set the RFMXSPECAN\_ATTR\_DPD\_MODEL attribute to RFMXSPECAN\_VAL\_DPD\_MODEL\_LOOKUP\_TABLE.<br><br>You do not need to use a selector string to configure or read this attribute for the default signal instance. Refer to the Selector Strings topic for information about the string syntax for named signals.<br><br>The default value is RFMXSPECAN\_VAL\_DPD\_APPLY\_DPD\_LOOKUP\_TABLE\_CORRECTION\_TYPE\_MAGNITUDE\_AND\_PHASE.<br><br>Get Function: RFmxSpecAn\_DPDGetApplyDPDLookupTableCorrectionType<br>Set Function: RFmxSpecAn\_DPDSetApplyDPDLookupTableCorrectionType|
|**Values:**||

|RFMXSPECAN\_VAL\_DPD\_APPLY\_DPD\_LOOKUP\_TABLE\_CORRECTION\_TYPE\_MAGNITUDE\_AND\_PHASE (0)|The measurement predistorts the magnitude and phase of the input waveform. |
| :- | :- |
|RFMXSPECAN\_VAL\_DPD\_APPLY\_DPD\_LOOKUP\_TABLE\_CORRECTION\_TYPE\_MAGNITUDE\_ONLY (1)|The measurement predistorts only the magnitude of the input waveform. |
|RFMXSPECAN\_VAL\_DPD\_APPLY\_DPD\_LOOKUP\_TABLE\_CORRECTION\_TYPE\_PHASE\_ONLY (2)|The measurement predistorts only the phase of the input waveform. |

|||
| :- | :- |

# **RFMXSPECAN\_ATTR\_DPD\_APPLY\_DPD\_MEMORY\_MODEL\_CORRECTION\_TYPE**

|**Data Type:**|int32|
| :- | :- |
|**Access:**|read/write|
|**Functions:**|RFmxSpecAn\_SetAttributeI32<br>RFmxSpecAn\_GetAttributeI32|
|**Description:**|Specifies the predistortion type when you set the RFMXSPECAN\_ATTR\_DPD\_MODEL attribute to RFMXSPECAN\_VAL\_DPD\_MODEL\_MEMORY\_POLYNOMIAL or RFMXSPECAN\_VAL\_DPD\_MODEL\_GENERALIZED\_MEMORY\_POLYNOMIAL.<br><br>You do not need to use a selector string to configure or read this attribute for the default signal instance. Refer to the Selector Strings topic for information about the string syntax for named signals.<br><br>The default value is RFMXSPECAN\_VAL\_DPD\_APPLY\_DPD\_MEMORY\_MODEL\_CORRECTION\_TYPE\_MAGNITUDE\_AND\_PHASE.<br><br>Get Function: RFmxSpecAn\_DPDGetApplyDPDMemoryModelCorrectionType<br>Set Function: RFmxSpecAn\_DPDSetApplyDPDMemoryModelCorrectionType|
|**Values:**||

|RFMXSPECAN\_VAL\_DPD\_APPLY\_DPD\_MEMORY\_MODEL\_CORRECTION\_TYPE\_MAGNITUDE\_AND\_PHASE (0)|The measurement predistorts the magnitude and phase of the input waveform. |
| :- | :- |
|RFMXSPECAN\_VAL\_DPD\_APPLY\_DPD\_MEMORY\_MODEL\_CORRECTION\_TYPE\_MAGNITUDE\_ONLY (1)|The measurement predistorts only the magnitude of the input waveform. |
|RFMXSPECAN\_VAL\_DPD\_APPLY\_DPD\_MEMORY\_MODEL\_CORRECTION\_TYPE\_PHASE\_ONLY (2)|The measurement predistorts only the phase of the input waveform. |

|||
| :- | :- |

# Crest Factor Reduction

# **RFMXSPECAN\_ATTR\_DPD\_APPLY\_DPD\_CFR\_ENABLED**

|**Data Type:**|int32|
| :- | :- |
|**Access:**|read/write|
|**Functions:**|RFmxSpecAn\_SetAttributeI32<br>RFmxSpecAn\_GetAttributeI32|
|**Description:**|Specifies whether to enable the crest factor reduction (CFR) on the pre-distorted waveform.<br><br>You do not need to use a selector string to configure or read this attribute for the default signal instance. Refer to the Selector Strings topic for information about the string syntax for named signals.<br><br>The default value is RFMXSPECAN\_VAL\_DPD\_APPLY\_DPD\_CFR\_ENABLED\_FALSE.<br><br>Get Function: RFmxSpecAn\_DPDGetApplyDPDCFREnabled<br>Set Function: RFmxSpecAn\_DPDSetApplyDPDCFREnabled|
|**Values:**||

|RFMXSPECAN\_VAL\_DPD\_APPLY\_DPD\_CFR\_ENABLED\_FALSE (0)|Disables CFR. The maximum increase in PAPR, after pre-distortion, is limited to 6 dB. |
| :- | :- |
|RFMXSPECAN\_VAL\_DPD\_APPLY\_DPD\_CFR\_ENABLED\_TRUE (1)|Enables CFR. |

|||
| :- | :- |

# **RFMXSPECAN\_ATTR\_DPD\_APPLY\_DPD\_CFR\_METHOD**

|**Data Type:**|int32|
| :- | :- |
|**Access:**|read/write|
|**Functions:**|RFmxSpecAn\_SetAttributeI32<br>RFmxSpecAn\_GetAttributeI32|
|**Description:**|Specifies the method used to perform the crest factor reduction (CFR) when you set the RFMXSPECAN\_ATTR\_DPD\_APPLY\_DPD\_CFR\_ENABLED attribute to RFMXSPECAN\_VAL\_DPD\_APPLY\_DPD\_CFR\_ENABLED\_TRUE.<br><br>You do not need to use a selector string to configure or read this attribute for the default signal instance. Refer to the Selector Strings topic for information about the string syntax for named signals.<br><br>The default value is RFMXSPECAN\_VAL\_DPD\_APPLY\_DPD\_CFR\_METHOD\_CLIPPING.<br><br>Get Function: RFmxSpecAn\_DPDGetApplyDPDCFRMethod<br>Set Function: RFmxSpecAn\_DPDSetApplyDPDCFRMethod|
|**Values:**||

|RFMXSPECAN\_VAL\_DPD\_APPLY\_DPD\_CFR\_METHOD\_CLIPPING (0)|Hard clips the signal such that the target PAPR is achieved. |
| :- | :- |
|RFMXSPECAN\_VAL\_DPD\_APPLY\_DPD\_CFR\_METHOD\_PEAK\_WINDOWING (1)|Scales the peaks in the signal using weighted window function to get smooth peaks and achieve the target PAPR. |
|RFMXSPECAN\_VAL\_DPD\_APPLY\_DPD\_CFR\_METHOD\_SIGMOID (2)|Scales the peaks using modified sigmoid transfer function to get smooth peaks and achieve the target PAPR. This method does not support the filter operation. |

|||
| :- | :- |

# **RFMXSPECAN\_ATTR\_DPD\_APPLY\_DPD\_CFR\_MAXIMUM\_ITERATIONS**

|**Data Type:**|int32|
| :- | :- |
|**Access:**|read/write|
|**Functions:**|RFmxSpecAn\_SetAttributeI32<br>RFmxSpecAn\_GetAttributeI32|
|**Description:**|Specifies the maximum number of iterations allowed to converge waveform PAPR to target PAPR when you set the RFMXSPECAN\_ATTR\_DPD\_APPLY\_DPD\_CFR\_ENABLED attribute to RFMXSPECAN\_VAL\_DPD\_APPLY\_DPD\_CFR\_ENABLED\_TRUE.<br><br>You do not need to use a selector string to configure or read this attribute for the default signal instance. Refer to the Selector Strings topic for information about the string syntax for named signals.<br><br>The default value is 10.<br><br>Get Function: RFmxSpecAn\_DPDGetApplyDPDCFRMaximumIterations<br>Set Function: RFmxSpecAn\_DPDSetApplyDPDCFRMaximumIterations|

# **RFMXSPECAN\_ATTR\_DPD\_APPLY\_DPD\_CFR\_TARGET\_PAPR\_TYPE**

|**Data Type:**|int32|
| :- | :- |
|**Access:**|read/write|
|**Functions:**|RFmxSpecAn\_SetAttributeI32<br>RFmxSpecAn\_GetAttributeI32|
|**Description:**|Specifies the target PAPR type when you set the RFMXSPECAN\_ATTR\_DPD\_APPLY\_DPD\_CFR\_ENABLED attribute to RFMXSPECAN\_VAL\_DPD\_APPLY\_DPD\_CFR\_ENABLED\_TRUE.<br><br>You do not need to use a selector string to configure or read this attribute for the default signal instance. Refer to the Selector Strings topic for information about the string syntax for named signals.<br><br>The default value is RFMXSPECAN\_VAL\_DPD\_APPLY\_DPD\_CFR\_TARGET\_PAPR\_TYPE\_INPUT\_PAPR.<br><br>Get Function: RFmxSpecAn\_DPDGetApplyDPDCFRTargetPAPRType<br>Set Function: RFmxSpecAn\_DPDSetApplyDPDCFRTargetPAPRType|
|**Values:**||

|RFMXSPECAN\_VAL\_DPD\_APPLY\_DPD\_CFR\_TARGET\_PAPR\_TYPE\_INPUT\_PAPR (0)|Sets the target PAPR for pre-distorted waveform equal to the PAPR of input waveform. |
| :- | :- |
|RFMXSPECAN\_VAL\_DPD\_APPLY\_DPD\_CFR\_TARGET\_PAPR\_TYPE\_CUSTOM (1)|Sets the target PAPR equal to the value that you set for the Apply DPD CFR Target PAPR attribute. |

|||
| :- | :- |

# **RFMXSPECAN\_ATTR\_DPD\_APPLY\_DPD\_CFR\_TARGET\_PAPR**

|**Data Type:**|float64|
| :- | :- |
|**Access:**|read/write|
|**Functions:**|RFmxSpecAn\_SetAttributeF64<br>RFmxSpecAn\_GetAttributeF64|
|**Description:**|Specifies the target PAPR when you set the RFMXSPECAN\_ATTR\_DPD\_APPLY\_DPD\_CFR\_ENABLED attribute to RFMXSPECAN\_VAL\_DPD\_APPLY\_DPD\_CFR\_ENABLED\_TRUE and the RFMXSPECAN\_ATTR\_DPD\_APPLY\_DPD\_CFR\_TARGET\_PAPR\_TYPE attribute to RFMXSPECAN\_VAL\_DPD\_APPLY\_DPD\_CFR\_TARGET\_PAPR\_TYPE\_CUSTOM. This value is expressed in dB.<br><br>You do not need to use a selector string to configure or read this attribute for the default signal instance. Refer to the Selector Strings topic for information about the string syntax for named signals.<br><br>The default value is 8.<br><br>Get Function: RFmxSpecAn\_DPDGetApplyDPDCFRTargetPAPR<br>Set Function: RFmxSpecAn\_DPDSetApplyDPDCFRTargetPAPR|

# Dpd Apply Peak Windowing

# **RFMXSPECAN\_ATTR\_DPD\_APPLY\_DPD\_CFR\_WINDOW\_TYPE**

|**Data Type:**|int32|
| :- | :- |
|**Access:**|read/write|
|**Functions:**|RFmxSpecAn\_SetAttributeI32<br>RFmxSpecAn\_GetAttributeI32|
|**Description:**|Specifies the window type to be used when you set the RFMXSPECAN\_ATTR\_DPD\_APPLY\_DPD\_CFR\_ENABLED attribute to RFMXSPECAN\_VAL\_DPD\_APPLY\_DPD\_CFR\_ENABLED\_TRUE and the RFMXSPECAN\_ATTR\_DPD\_APPLY\_DPD\_CFR\_METHOD attribute to RFMXSPECAN\_VAL\_DPD\_APPLY\_DPD\_CFR\_METHOD\_PEAK\_WINDOWING.<br><br>You do not need to use a selector string to configure or read this attribute for the default signal instance. Refer to the Selector Strings topic for information about the string syntax for named signals.<br><br>The default value is Kaiser-Bessel.<br><br>Get Function: RFmxSpecAn\_DPDGetApplyDPDCFRWindowType<br>Set Function: RFmxSpecAn\_DPDSetApplyDPDCFRWindowType|
|**Values:**||

|RFMXSPECAN\_VAL\_DPD\_APPLY\_DPD\_CFR\_WINDOW\_TYPE\_FLAT\_TOP (1)|Uses the flat top window function to scale peaks. |
| :- | :- |
|RFMXSPECAN\_VAL\_DPD\_APPLY\_DPD\_CFR\_WINDOW\_TYPE\_HANNING (2)|Uses the Hanning window function to scale peaks. |
|RFMXSPECAN\_VAL\_DPD\_APPLY\_DPD\_CFR\_WINDOW\_TYPE\_HAMMING (3)|Uses the Hamming window function to scale peaks. |
|RFMXSPECAN\_VAL\_DPD\_APPLY\_DPD\_CFR\_WINDOW\_TYPE\_GAUSSIAN (4)|Uses the Gaussian window function to scale peaks. |
|RFMXSPECAN\_VAL\_DPD\_APPLY\_DPD\_CFR\_WINDOW\_TYPE\_BLACKMAN (5)|Uses the Blackman window function to scale peaks. |
|RFMXSPECAN\_VAL\_DPD\_APPLY\_DPD\_CFR\_WINDOW\_TYPE\_BLACKMAN\_HARRIS (6)|Uses the Blackman-Harris window function to scale peaks. |
|RFMXSPECAN\_VAL\_DPD\_APPLY\_DPD\_CFR\_WINDOW\_TYPE\_KAISER\_BESSEL (7)|Uses the Kaiser-Bessel window function to scale peaks. |

|||
| :- | :- |

# **RFMXSPECAN\_ATTR\_DPD\_APPLY\_DPD\_CFR\_WINDOW\_LENGTH**

|**Data Type:**|int32|
| :- | :- |
|**Access:**|read/write|
|**Functions:**|RFmxSpecAn\_SetAttributeI32<br>RFmxSpecAn\_GetAttributeI32|
|**Description:**|Specifies the maximum window length to be used when you set the RFMXSPECAN\_ATTR\_DPD\_APPLY\_DPD\_CFR\_ENABLED attribute to RFMXSPECAN\_VAL\_DPD\_APPLY\_DPD\_CFR\_ENABLED\_TRUE and the RFMXSPECAN\_ATTR\_DPD\_APPLY\_DPD\_CFR\_METHOD attribute to RFMXSPECAN\_VAL\_DPD\_APPLY\_DPD\_CFR\_METHOD\_PEAK\_WINDOWING.<br><br>You do not need to use a selector string to configure or read this attribute for the default signal instance. Refer to the Selector Strings topic for information about the string syntax for named signals.<br><br>The default value is 10.<br><br>Get Function: RFmxSpecAn\_DPDGetApplyDPDCFRWindowLength<br>Set Function: RFmxSpecAn\_DPDSetApplyDPDCFRWindowLength|

# Dpd Apply Sigmoid

# **RFMXSPECAN\_ATTR\_DPD\_APPLY\_DPD\_CFR\_SHAPING\_FACTOR**

|**Data Type:**|float64|
| :- | :- |
|**Access:**|read/write|
|**Functions:**|RFmxSpecAn\_SetAttributeF64<br>RFmxSpecAn\_GetAttributeF64|
|**Description:**|Specifies the shaping factor to be used when you set the RFMXSPECAN\_ATTR\_DPD\_APPLY\_DPD\_CFR\_ENABLED attribute to RFMXSPECAN\_VAL\_DPD\_APPLY\_DPD\_CFR\_ENABLED\_TRUE and the RFMXSPECAN\_ATTR\_DPD\_APPLY\_DPD\_CFR\_METHOD attribute to RFMXSPECAN\_VAL\_DPD\_APPLY\_DPD\_CFR\_METHOD\_SIGMOID. Refer to DPD concept topic for more information about shaping factor.<br><br>You do not need to use a selector string to configure or read this attribute for the default signal instance. Refer to the Selector Strings topic for information about the string syntax for named signals.<br><br>The default value is 5.<br><br>Get Function: RFmxSpecAn\_DPDGetApplyDPDCFRShapingFactor<br>Set Function: RFmxSpecAn\_DPDSetApplyDPDCFRShapingFactor|

# **RFMXSPECAN\_ATTR\_DPD\_APPLY\_DPD\_CFR\_SHAPING\_THRESHOLD**

|**Data Type:**|float64|
| :- | :- |
|**Access:**|read/write|
|**Functions:**|RFmxSpecAn\_SetAttributeF64<br>RFmxSpecAn\_GetAttributeF64|
|**Description:**|Specifies the shaping threshold to be used when you set the RFMXSPECAN\_ATTR\_DPD\_APPLY\_DPD\_CFR\_ENABLED attribute to RFMXSPECAN\_VAL\_DPD\_APPLY\_DPD\_CFR\_ENABLED\_TRUE and the RFMXSPECAN\_ATTR\_DPD\_APPLY\_DPD\_CFR\_METHOD attribute to RFMXSPECAN\_VAL\_DPD\_APPLY\_DPD\_CFR\_METHOD\_SIGMOID. This value is expressed in dB. Refer to DPD concept topic for more information about shaping threshold.<br><br>You do not need to use a selector string to configure or read this attribute for the default signal instance. Refer to the Selector Strings topic for information about the string syntax for named signals.<br><br>The default value is -5.<br><br>Get Function: RFmxSpecAn\_DPDGetApplyDPDCFRShapingThreshold<br>Set Function: RFmxSpecAn\_DPDSetApplyDPDCFRShapingThreshold|

# Dpd Apply User

# **RFMXSPECAN\_ATTR\_DPD\_APPLY\_DPD\_USER\_DUT\_AVERAGE\_INPUT\_POWER**

|**Data Type:**|float64|
| :- | :- |
|**Access:**|read/write|
|**Functions:**|RFmxSpecAn\_SetAttributeF64<br>RFmxSpecAn\_GetAttributeF64|
|**Description:**|Specifies the average input power for the device under test that was used to compute the DPD Apply DPD User DPD Polynomial or the DPD Apply DPD User LUT Complex Gain when you set the RFMXSPECAN\_ATTR\_DPD\_APPLY\_DPD\_CONFIGURATION\_INPUT attribute to RFMXSPECAN\_VAL\_DPD\_APPLY\_DPD\_CONFIGURATION\_INPUT\_USER. This value is expressed in dBm.<br><br>You do not need to use a selector string to configure or read this attribute for the default signal instance. Refer to the Selector Strings topic for information about the string syntax for named signals.<br><br>The default value is -20 dBm.<br><br>Get Function: RFmxSpecAn\_DPDGetApplyDPDUserDUTAverageInputPower<br>Set Function: RFmxSpecAn\_DPDSetApplyDPDUserDUTAverageInputPower|

# **RFMXSPECAN\_ATTR\_DPD\_APPLY\_DPD\_USER\_DPD\_MODEL**

|**Data Type:**|int32|
| :- | :- |
|**Access:**|read/write|
|**Functions:**|RFmxSpecAn\_SetAttributeI32<br>RFmxSpecAn\_GetAttributeI32|
|**Description:**|Specifies the DPD model for applying DPD when you set the RFMXSPECAN\_ATTR\_DPD\_APPLY\_DPD\_CONFIGURATION\_INPUT attribute to RFMXSPECAN\_VAL\_DPD\_APPLY\_DPD\_CONFIGURATION\_INPUT\_USER.<br><br>You do not need to use a selector string to configure or read this attribute for the default signal instance. Refer to the Selector Strings topic for information about the string syntax for named signals.<br><br>The default value is RFMXSPECAN\_VAL\_DPD\_APPLY\_DPD\_USER\_DPD\_MODEL\_LOOKUP\_TABLE.<br><br>Get Function: RFmxSpecAn\_DPDGetApplyDPDUserDPDModel<br>Set Function: RFmxSpecAn\_DPDSetApplyDPDUserDPDModel|
|**Values:**||

|RFMXSPECAN\_VAL\_DPD\_APPLY\_DPD\_USER\_DPD\_MODEL\_LOOKUP\_TABLE (0)|This model computes the complex gain coefficients applied to linearize systems with negligible memory effects. |
| :- | :- |
|RFMXSPECAN\_VAL\_DPD\_APPLY\_DPD\_USER\_DPD\_MODEL\_MEMORY\_POLYNOMIAL (1)|This model computes the memory polynomial predistortion coefficients used to linearize systems with moderate memory effects. |
|RFMXSPECAN\_VAL\_DPD\_APPLY\_DPD\_USER\_DPD\_MODEL\_GENERALIZED\_MEMORY\_POLYNOMIAL (2)|This model computes the generalized memory polynomial predistortion coefficients used to linearize systems with significant memory effects. |

|||
| :- | :- |

# **RFMXSPECAN\_ATTR\_DPD\_APPLY\_DPD\_USER\_MEASUREMENT\_SAMPLE\_RATE**

|**Data Type:**|float64|
| :- | :- |
|**Access:**|read/write|
|**Functions:**|RFmxSpecAn\_SetAttributeF64<br>RFmxSpecAn\_GetAttributeF64|
|**Description:**|Specifies the acquisition sample rate used to compute the DPD Apply DPD User DPD Polynomial or DPD Apply DPD User LUT Complex Gain when you set the RFMXSPECAN\_ATTR\_DPD\_APPLY\_DPD\_CONFIGURATION\_INPUT attribute to RFMXSPECAN\_VAL\_DPD\_APPLY\_DPD\_CONFIGURATION\_INPUT\_USER. This value is expressed in Hz.<br><br>You do not need to use a selector string to configure or read this attribute for the default signal instance. Refer to the Selector Strings topic for information about the string syntax for named signals.<br><br>The default value is 120 MHz.<br><br>Get Function: RFmxSpecAn\_DPDGetApplyDPDUserMeasurementSampleRate<br>Set Function: RFmxSpecAn\_DPDSetApplyDPDUserMeasurementSampleRate|

# Dpd Apply Lookup Table

# **RFMXSPECAN\_ATTR\_DPD\_APPLY\_DPD\_USER\_LOOKUP\_TABLE\_TYPE**

|**Data Type:**|int32|
| :- | :- |
|**Access:**|read/write|
|**Functions:**|RFmxSpecAn\_SetAttributeI32<br>RFmxSpecAn\_GetAttributeI32|
|**Description:**|Specifies the DPD Lookup Table (LUT) type when you set the RFMXSPECAN\_ATTR\_DPD\_APPLY\_DPD\_CONFIGURATION\_INPUT attribute to RFMXSPECAN\_VAL\_DPD\_APPLY\_DPD\_CONFIGURATION\_INPUT\_USER.<br><br>You do not need to use a selector string to configure or read this attribute for the default signal instance. Refer to the Selector Strings topic for information about the string syntax for named signals.<br><br>Get Function: RFmxSpecAn\_DPDGetApplyDPDUserLookupTableType<br>Set Function: RFmxSpecAn\_DPDSetApplyDPDUserLookupTableType|
|**Values:**||

|RFMXSPECAN\_VAL\_DPD\_APPLY\_DPD\_USER\_LOOKUP\_TABLE\_TYPE\_LOG (0)|Input powers in the LUT are specified in dBm. |
| :- | :- |
|RFMXSPECAN\_VAL\_DPD\_APPLY\_DPD\_USER\_LOOKUP\_TABLE\_TYPE\_LINEAR (1)|Input powers in the LUT are specified in watts. |

|||
| :- | :- |

# Dpd Apply Memory Polynomial

# **RFMXSPECAN\_ATTR\_DPD\_APPLY\_DPD\_USER\_MEMORY\_POLYNOMIAL\_ORDER**

|**Data Type:**|int32|
| :- | :- |
|**Access:**|read/write|
|**Functions:**|RFmxSpecAn\_SetAttributeI32<br>RFmxSpecAn\_GetAttributeI32|
|**Description:**|Specifies the order of the DPD polynomial when you set the RFMXSPECAN\_ATTR\_DPD\_APPLY\_DPD\_USER\_DPD\_MODEL attribute to RFMXSPECAN\_VAL\_DPD\_APPLY\_DPD\_USER\_DPD\_MODEL\_MEMORY\_POLYNOMIAL or RFMXSPECAN\_VAL\_DPD\_APPLY\_DPD\_USER\_DPD\_MODEL\_GENERALIZED\_MEMORY\_POLYNOMIAL and set the RFMXSPECAN\_ATTR\_DPD\_APPLY\_DPD\_CONFIGURATION\_INPUT attribute to RFMXSPECAN\_VAL\_DPD\_APPLY\_DPD\_CONFIGURATION\_INPUT\_USER. This value corresponds to Ka in the equation for generalized memory polynomial.<br><br>You do not need to use a selector string to configure or read this attribute for the default signal instance. Refer to the Selector Strings topic for information about the string syntax for named signals. <br><br>The default value is 3.<br><br>Get Function: RFmxSpecAn\_DPDGetApplyDPDUserMemoryPolynomialOrder<br>Set Function: RFmxSpecAn\_DPDSetApplyDPDUserMemoryPolynomialOrder|

# **RFMXSPECAN\_ATTR\_DPD\_APPLY\_DPD\_USER\_MEMORY\_POLYNOMIAL\_MEMORY\_DEPTH**

|**Data Type:**|int32|
| :- | :- |
|**Access:**|read/write|
|**Functions:**|RFmxSpecAn\_SetAttributeI32<br>RFmxSpecAn\_GetAttributeI32|
|**Description:**|Specifies the memory depth of the DPD polynomial when you set the RFMXSPECAN\_ATTR\_DPD\_APPLY\_DPD\_USER\_DPD\_MODEL attribute to RFMXSPECAN\_VAL\_DPD\_APPLY\_DPD\_USER\_DPD\_MODEL\_MEMORY\_POLYNOMIAL or RFMXSPECAN\_VAL\_DPD\_APPLY\_DPD\_USER\_DPD\_MODEL\_GENERALIZED\_MEMORY\_POLYNOMIAL and set the RFMXSPECAN\_ATTR\_DPD\_APPLY\_DPD\_CONFIGURATION\_INPUT attribute to RFMXSPECAN\_VAL\_DPD\_APPLY\_DPD\_CONFIGURATION\_INPUT\_USER. This value corresponds to Qa in the equation for generalized memory polynomial.<br><br>You do not need to use a selector string to configure or read this attribute for the default signal instance. Refer to the Selector Strings topic for information about the string syntax for named signals. <br><br>The default value is 0.<br><br>Get Function: RFmxSpecAn\_DPDGetApplyDPDUserMemoryPolynomialMemoryDepth<br>Set Function: RFmxSpecAn\_DPDSetApplyDPDUserMemoryPolynomialMemoryDepth|

# Dpd Apply Cross Terms

# **RFMXSPECAN\_ATTR\_DPD\_APPLY\_DPD\_USER\_MEMORY\_POLYNOMIAL\_LEAD\_ORDER**

|**Data Type:**|int32|
| :- | :- |
|**Access:**|read/write|
|**Functions:**|RFmxSpecAn\_SetAttributeI32<br>RFmxSpecAn\_GetAttributeI32|
|**Description:**|Specifies the lead order cross term of the DPD polynomial when you set the RFMXSPECAN\_ATTR\_DPD\_APPLY\_DPD\_USER\_DPD\_MODEL attribute to RFMXSPECAN\_VAL\_DPD\_APPLY\_DPD\_USER\_DPD\_MODEL\_GENERALIZED\_MEMORY\_POLYNOMIAL and set the RFMXSPECAN\_ATTR\_DPD\_APPLY\_DPD\_CONFIGURATION\_INPUT attribute to RFMXSPECAN\_VAL\_DPD\_APPLY\_DPD\_CONFIGURATION\_INPUT\_USER. This value corresponds to Kc in the equation for the generalized memory polynomial.<br><br>You do not need to use a selector string to configure or read this attribute for the default signal instance. Refer to the Selector Strings topic for information about the string syntax for named signals. <br><br>The default value is 0.<br><br>Get Function: RFmxSpecAn\_DPDGetApplyDPDUserMemoryPolynomialLeadOrder<br>Set Function: RFmxSpecAn\_DPDSetApplyDPDUserMemoryPolynomialLeadOrder|

# **RFMXSPECAN\_ATTR\_DPD\_APPLY\_DPD\_USER\_MEMORY\_POLYNOMIAL\_LAG\_ORDER**

|**Data Type:**|int32|
| :- | :- |
|**Access:**|read/write|
|**Functions:**|RFmxSpecAn\_SetAttributeI32<br>RFmxSpecAn\_GetAttributeI32|
|**Description:**|Specifies the lag order cross term of the DPD polynomial when you set the RFMXSPECAN\_ATTR\_DPD\_APPLY\_DPD\_USER\_DPD\_MODEL attribute to RFMXSPECAN\_VAL\_DPD\_APPLY\_DPD\_USER\_DPD\_MODEL\_GENERALIZED\_MEMORY\_POLYNOMIAL and set the RFMXSPECAN\_ATTR\_DPD\_APPLY\_DPD\_CONFIGURATION\_INPUT attribute to RFMXSPECAN\_VAL\_DPD\_APPLY\_DPD\_CONFIGURATION\_INPUT\_USER. This value corresponds to Kb in the equation for the generalized memory polynomial.<br><br>You do not need to use a selector string to configure or read this attribute for the default signal instance. Refer to the Selector Strings topic for information about the string syntax for named signals. <br><br>The default value is 0.<br><br>Get Function: RFmxSpecAn\_DPDGetApplyDPDUserMemoryPolynomialLagOrder<br>Set Function: RFmxSpecAn\_DPDSetApplyDPDUserMemoryPolynomialLagOrder|

# **RFMXSPECAN\_ATTR\_DPD\_APPLY\_DPD\_USER\_MEMORY\_POLYNOMIAL\_LEAD\_MEMORY\_DEPTH**

|**Data Type:**|int32|
| :- | :- |
|**Access:**|read/write|
|**Functions:**|RFmxSpecAn\_SetAttributeI32<br>RFmxSpecAn\_GetAttributeI32|
|**Description:**|Specifies the lead memory depth cross term of the DPD polynomial when you set the RFMXSPECAN\_ATTR\_DPD\_APPLY\_DPD\_USER\_DPD\_MODEL attribute to RFMXSPECAN\_VAL\_DPD\_APPLY\_DPD\_USER\_DPD\_MODEL\_GENERALIZED\_MEMORY\_POLYNOMIAL and set the RFMXSPECAN\_ATTR\_DPD\_APPLY\_DPD\_CONFIGURATION\_INPUT attribute to RFMXSPECAN\_VAL\_DPD\_APPLY\_DPD\_CONFIGURATION\_INPUT\_USER. This value corresponds to Qc in the equation for the generalized memory polynomial. The value of the RFMXSPECAN\_ATTR\_DPD\_APPLY\_DPD\_USER\_MEMORY\_POLYNOMIAL\_LEAD\_MEMORY\_DEPTH attribute must be greater than or equal to the value of the RFMXSPECAN\_ATTR\_DPD\_APPLY\_DPD\_USER\_MEMORY\_POLYNOMIAL\_MAXIMUM\_LEAD attribute.<br><br>You do not need to use a selector string to configure or read this attribute for the default signal instance. Refer to the Selector Strings topic for information about the string syntax for named signals. <br><br>The default value is 0.<br><br>Get Function: RFmxSpecAn\_DPDGetApplyDPDUserMemoryPolynomialLeadMemoryDepth<br>Set Function: RFmxSpecAn\_DPDSetApplyDPDUserMemoryPolynomialLeadMemoryDepth|

# **RFMXSPECAN\_ATTR\_DPD\_APPLY\_DPD\_USER\_MEMORY\_POLYNOMIAL\_LAG\_MEMORY\_DEPTH**

|**Data Type:**|int32|
| :- | :- |
|**Access:**|read/write|
|**Functions:**|RFmxSpecAn\_SetAttributeI32<br>RFmxSpecAn\_GetAttributeI32|
|**Description:**|Specifies the lag memory depth cross term of the DPD polynomial when you set the RFMXSPECAN\_ATTR\_DPD\_APPLY\_DPD\_USER\_DPD\_MODEL attribute to RFMXSPECAN\_VAL\_DPD\_APPLY\_DPD\_USER\_DPD\_MODEL\_MEMORY\_POLYNOMIAL or RFMXSPECAN\_VAL\_DPD\_APPLY\_DPD\_USER\_DPD\_MODEL\_GENERALIZED\_MEMORY\_POLYNOMIAL and set the RFMXSPECAN\_ATTR\_DPD\_APPLY\_DPD\_CONFIGURATION\_INPUT attribute to RFMXSPECAN\_VAL\_DPD\_APPLY\_DPD\_CONFIGURATION\_INPUT\_USER. This value corresponds to Qb in the equation for the generalized memory polynomial.<br><br>You do not need to use a selector string to configure or read this attribute for the default signal instance. Refer to the Selector Strings topic for information about the string syntax for named signals. <br><br>The default value is 0.<br><br>Get Function: RFmxSpecAn\_DPDGetApplyDPDUserMemoryPolynomialLagMemoryDepth<br>Set Function: RFmxSpecAn\_DPDSetApplyDPDUserMemoryPolynomialLagMemoryDepth|

# **RFMXSPECAN\_ATTR\_DPD\_APPLY\_DPD\_USER\_MEMORY\_POLYNOMIAL\_MAXIMUM\_LEAD**

|**Data Type:**|int32|
| :- | :- |
|**Access:**|read/write|
|**Functions:**|RFmxSpecAn\_SetAttributeI32<br>RFmxSpecAn\_GetAttributeI32|
|**Description:**|Specifies the maximum lead stagger cross term of the DPD polynomial when you set the RFMXSPECAN\_ATTR\_DPD\_APPLY\_DPD\_USER\_DPD\_MODEL attribute to RFMXSPECAN\_VAL\_DPD\_APPLY\_DPD\_USER\_DPD\_MODEL\_MEMORY\_POLYNOMIAL or RFMXSPECAN\_VAL\_DPD\_APPLY\_DPD\_USER\_DPD\_MODEL\_GENERALIZED\_MEMORY\_POLYNOMIAL and set the RFMXSPECAN\_ATTR\_DPD\_APPLY\_DPD\_CONFIGURATION\_INPUT attribute to RFMXSPECAN\_VAL\_DPD\_APPLY\_DPD\_CONFIGURATION\_INPUT\_USER. This value corresponds to Mc in the equation for the generalized memory polynomial.<br><br>You do not need to use a selector string to configure or read this attribute for the default signal instance. Refer to the Selector Strings topic for information about the string syntax for named signals. <br><br>The default value is 0.<br><br>Get Function: RFmxSpecAn\_DPDGetApplyDPDUserMemoryPolynomialMaximumLead<br>Set Function: RFmxSpecAn\_DPDSetApplyDPDUserMemoryPolynomialMaximumLead|

# **RFMXSPECAN\_ATTR\_DPD\_APPLY\_DPD\_USER\_MEMORY\_POLYNOMIAL\_MAXIMUM\_LAG**

|**Data Type:**|int32|
| :- | :- |
|**Access:**|read/write|
|**Functions:**|RFmxSpecAn\_SetAttributeI32<br>RFmxSpecAn\_GetAttributeI32|
|**Description:**|Specifies the maximum lag stagger cross term of the DPD polynomial when you set the RFMXSPECAN\_ATTR\_DPD\_APPLY\_DPD\_USER\_DPD\_MODEL attribute to RFMXSPECAN\_VAL\_DPD\_APPLY\_DPD\_USER\_DPD\_MODEL\_MEMORY\_POLYNOMIAL or RFMXSPECAN\_VAL\_DPD\_APPLY\_DPD\_USER\_DPD\_MODEL\_GENERALIZED\_MEMORY\_POLYNOMIAL and set the RFMXSPECAN\_ATTR\_DPD\_APPLY\_DPD\_CONFIGURATION\_INPUT attribute to RFMXSPECAN\_VAL\_DPD\_APPLY\_DPD\_CONFIGURATION\_INPUT\_USER. This value corresponds to Mb in the equation for the generalized memory polynomial.<br><br>You do not need to use a selector string to configure or read this attribute for the default signal instance. Refer to the Selector Strings topic for information about the string syntax for named signals. <br><br>The default value is 0.<br><br>Get Function: RFmxSpecAn\_DPDGetApplyDPDUserMemoryPolynomialMaximumLag<br>Set Function: RFmxSpecAn\_DPDSetApplyDPDUserMemoryPolynomialMaximumLag|

# Dpd Results

# **RFMXSPECAN\_ATTR\_DPD\_RESULTS\_AVERAGE\_GAIN**

|**Data Type:**|float64|
| :- | :- |
|**Access:**|read only|
|**Functions:**|RFmxSpecAn\_GetAttributeF64|
|**Description:**|Returns the average gain of the device under test. This value is expressed in dB.<br><br>You do not need to use a selector string to read this result for default signal and result instance. Refer to the Selector Strings topic for information about the string syntax for named signals and results.<br><br>Get Function: RFmxSpecAn\_DPDGetResultsAverageGain|

# **RFMXSPECAN\_ATTR\_DPD\_RESULTS\_NMSE**

|**Data Type:**|float64|
| :- | :- |
|**Access:**|read only|
|**Functions:**|RFmxSpecAn\_GetAttributeF64|
|**Description:**|Returns the normalized mean-squared DPD modeling error when you set the RFMXSPECAN\_ATTR\_DPD\_NMSE\_ENABLED attribute to RFMXSPECAN\_VAL\_DPD\_NMSE\_ENABLED\_TRUE. This value is expressed in dB. NaN is returned when the RFMXSPECAN\_ATTR\_DPD\_NMSE\_ENABLED attribute is set to RFMXSPECAN\_VAL\_DPD\_NMSE\_ENABLED\_FALSE.<br><br>You do not need to use a selector string to read this result for default signal and result instance. Refer to the Selector Strings topic for information about the string syntax for named signals and results.<br><br>Get Function: RFmxSpecAn\_DPDGetResultsNMSE|


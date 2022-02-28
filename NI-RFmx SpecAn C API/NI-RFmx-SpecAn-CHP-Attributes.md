# CHP Attributes
  - [**RFMXSPECAN\_ATTR\_CHP\_MEASUREMENT\_ENABLED**](#RFMXSPECAN_ATTR_CHP_MEASUREMENT_ENABLED)
  - [**RFMXSPECAN\_ATTR\_CHP\_SPAN**](#RFMXSPECAN_ATTR_CHP_SPAN)
  - [**Carrier**](#chp-carrier)
    - [**RFMXSPECAN\_ATTR\_CHP\_NUMBER\_OF\_CARRIERS**](#RFMXSPECAN_ATTR_CHP_NUMBER_OF_CARRIERS)
    - [**RFMXSPECAN\_ATTR\_CHP\_CARRIER\_FREQUENCY**](#RFMXSPECAN_ATTR_CHP_CARRIER_FREQUENCY)
    - [**RFMXSPECAN\_ATTR\_CHP\_CARRIER\_INTEGRATION\_BANDWIDTH**](#RFMXSPECAN_ATTR_CHP_CARRIER_INTEGRATION_BANDWIDTH)
    - [**RRC Filter**](#chp-rrc-filter)
      - [**RFMXSPECAN\_ATTR\_CHP\_CARRIER\_RRC\_FILTER\_ENABLED**](#RFMXSPECAN_ATTR_CHP_CARRIER_RRC_FILTER_ENABLED)
      - [**RFMXSPECAN\_ATTR\_CHP\_CARRIER\_RRC\_FILTER\_ALPHA**](#RFMXSPECAN_ATTR_CHP_CARRIER_RRC_FILTER_ALPHA)
  - [**RBW Filter**](#chp-rbw-filter)
    - [**RFMXSPECAN\_ATTR\_CHP\_RBW\_FILTER\_AUTO\_BANDWIDTH**](#RFMXSPECAN_ATTR_CHP_RBW_FILTER_AUTO_BANDWIDTH)
    - [**RFMXSPECAN\_ATTR\_CHP\_RBW\_FILTER\_BANDWIDTH**](#RFMXSPECAN_ATTR_CHP_RBW_FILTER_BANDWIDTH)
    - [**RFMXSPECAN\_ATTR\_CHP\_RBW\_FILTER\_TYPE**](#RFMXSPECAN_ATTR_CHP_RBW_FILTER_TYPE)
    - [**RFMXSPECAN\_ATTR\_CHP\_RBW\_FILTER\_BANDWIDTH\_DEFINITION**](#RFMXSPECAN_ATTR_CHP_RBW_FILTER_BANDWIDTH_DEFINITION)
  - [**Sweep Time**](#chp-sweep-time)
    - [**RFMXSPECAN\_ATTR\_CHP\_SWEEP\_TIME\_AUTO**](#RFMXSPECAN_ATTR_CHP_SWEEP_TIME_AUTO)
    - [**RFMXSPECAN\_ATTR\_CHP\_SWEEP\_TIME\_INTERVAL**](#RFMXSPECAN_ATTR_CHP_SWEEP_TIME_INTERVAL)
  - [**Noise Calibration**](#chp-noise-calibration)
    - [**RFMXSPECAN\_ATTR\_CHP\_NOISE\_CALIBRATION\_MODE**](#RFMXSPECAN_ATTR_CHP_NOISE_CALIBRATION_MODE)
    - [**RFMXSPECAN\_ATTR\_CHP\_NOISE\_CALIBRATION\_AVERAGING\_AUTO**](#RFMXSPECAN_ATTR_CHP_NOISE_CALIBRATION_AVERAGING_AUTO)
    - [**RFMXSPECAN\_ATTR\_CHP\_NOISE\_CALIBRATION\_AVERAGING\_COUNT**](#RFMXSPECAN_ATTR_CHP_NOISE_CALIBRATION_AVERAGING_COUNT)
  - [**Noise Compensation**](#chp-noise-compensation)
    - [**RFMXSPECAN\_ATTR\_CHP\_NOISE\_COMPENSATION\_ENABLED**](#RFMXSPECAN_ATTR_CHP_NOISE_COMPENSATION_ENABLED)
    - [**RFMXSPECAN\_ATTR\_CHP\_NOISE\_COMPENSATION\_TYPE**](#RFMXSPECAN_ATTR_CHP_NOISE_COMPENSATION_TYPE)
  - [**Averaging**](#chp-averaging)
    - [**RFMXSPECAN\_ATTR\_CHP\_AVERAGING\_ENABLED**](#RFMXSPECAN_ATTR_CHP_AVERAGING_ENABLED)
    - [**RFMXSPECAN\_ATTR\_CHP\_AVERAGING\_COUNT**](#RFMXSPECAN_ATTR_CHP_AVERAGING_COUNT)
    - [**RFMXSPECAN\_ATTR\_CHP\_AVERAGING\_TYPE**](#RFMXSPECAN_ATTR_CHP_AVERAGING_TYPE)
  - [**RFMXSPECAN\_ATTR\_CHP\_MEASUREMENT\_MODE**](#RFMXSPECAN_ATTR_CHP_MEASUREMENT_MODE)
  - [**FFT**](#chp-fft)
    - [**RFMXSPECAN\_ATTR\_CHP\_FFT\_WINDOW**](#RFMXSPECAN_ATTR_CHP_FFT_WINDOW)
    - [**RFMXSPECAN\_ATTR\_CHP\_FFT\_PADDING**](#RFMXSPECAN_ATTR_CHP_FFT_PADDING)
  - [**RFMXSPECAN\_ATTR\_CHP\_AMPLITUDE\_CORRECTION\_TYPE**](#RFMXSPECAN_ATTR_CHP_AMPLITUDE_CORRECTION_TYPE)
  - [**RFMXSPECAN\_ATTR\_CHP\_ALL\_TRACES\_ENABLED**](#RFMXSPECAN_ATTR_CHP_ALL_TRACES_ENABLED)
  - [**RFMXSPECAN\_ATTR\_CHP\_NUMBER\_OF\_ANALYSIS\_THREADS**](#RFMXSPECAN_ATTR_CHP_NUMBER_OF_ANALYSIS_THREADS)
  - [**Results**](#chp-results)
    - [**RFMXSPECAN\_ATTR\_CHP\_RESULTS\_TOTAL\_CARRIER\_POWER**](#RFMXSPECAN_ATTR_CHP_RESULTS_TOTAL_CARRIER_POWER)
    - [**RFMXSPECAN\_ATTR\_CHP\_RESULTS\_FREQUENCY\_RESOLUTION**](#RFMXSPECAN_ATTR_CHP_RESULTS_FREQUENCY_RESOLUTION)
    - [**Carrier**](#chp-results-carrier)
      - [**RFMXSPECAN\_ATTR\_CHP\_RESULTS\_CARRIER\_FREQUENCY**](#RFMXSPECAN_ATTR_CHP_RESULTS_CARRIER_FREQUENCY)
      - [**RFMXSPECAN\_ATTR\_CHP\_RESULTS\_CARRIER\_INTEGRATION\_BANDWIDTH**](#RFMXSPECAN_ATTR_CHP_RESULTS_CARRIER_INTEGRATION_BANDWIDTH)
      - [**RFMXSPECAN\_ATTR\_CHP\_RESULTS\_CARRIER\_ABSOLUTE\_POWER**](#RFMXSPECAN_ATTR_CHP_RESULTS_CARRIER_ABSOLUTE_POWER)
      - [**RFMXSPECAN\_ATTR\_CHP\_RESULTS\_CARRIER\_PSD**](#RFMXSPECAN_ATTR_CHP_RESULTS_CARRIER_PSD)
      - [**RFMXSPECAN\_ATTR\_CHP\_RESULTS\_CARRIER\_RELATIVE\_POWER**](#RFMXSPECAN_ATTR_CHP_RESULTS_CARRIER_RELATIVE_POWER)
# **RFMXSPECAN\_ATTR\_CHP\_MEASUREMENT\_ENABLED**

|**Data Type:**|int32|
| :- | :- |
|**Access:**|read/write|
|**Functions:**|RFmxSpecAn\_SetAttributeI32<br>RFmxSpecAn\_GetAttributeI32|
|**Description:**|Specifies whether to enable the CHP measurement.<br><br>You do not need to use a selector string to configure or read this attribute for the default signal instance. Refer to the Selector Strings topic for information about the string syntax for named signals.<br><br>The default value is RFMXSPECAN\_VAL\_FALSE.<br><br>Get Function: RFmxSpecAn\_CHPGetMeasurementEnabled<br>Set Function: RFmxSpecAn\_CHPSetMeasurementEnabled|

# **RFMXSPECAN\_ATTR\_CHP\_SPAN**

|**Data Type:**|float64|
| :- | :- |
|**Access:**|read/write|
|**Functions:**|RFmxSpecAn\_SetAttributeF64<br>RFmxSpecAn\_GetAttributeF64|
|**Description:**|Specifies the frequency range around the center frequency, to acquire for the measurement. This value is expressed in Hz.<br><br>You do not need to use a selector string to configure or read this attribute for the default signal instance. Refer to the Selector Strings topic for information about the string syntax for named signals.<br><br>The default value is 1 MHz.<br><br>Get Function: RFmxSpecAn\_CHPGetSpan<br>Set Function: RFmxSpecAn\_CHPSetSpan|

# CHP Carrier

# **RFMXSPECAN\_ATTR\_CHP\_NUMBER\_OF\_CARRIERS**

|**Data Type:**|int32|
| :- | :- |
|**Access:**|read/write|
|**Functions:**|RFmxSpecAn\_SetAttributeI32<br>RFmxSpecAn\_GetAttributeI32|
|**Description:**|Specifies the number of carriers. <br><br>You do not need to use a selector string to configure or read this attribute for the default signal instance. Refer to the Selector Strings topic for information about the string syntax for named signals.<br><br><br><br>The default value is 1.<br><br>Get Function: RFmxSpecAn\_CHPGetNumberOfCarriers<br>Set Function: RFmxSpecAn\_CHPSetNumberOfCarriers|

# **RFMXSPECAN\_ATTR\_CHP\_CARRIER\_FREQUENCY**

|**Data Type:**|float64|
| :- | :- |
|**Access:**|read/write|
|**Functions:**|RFmxSpecAn\_SetAttributeF64<br>RFmxSpecAn\_GetAttributeF64|
|**Description:**|Specifies the center frequency of the carrier, relative to the RF center frequency. This value is expressed in Hz. <br><br>Use 'carrier(n)' as the selector string to configure or read this attribute.<br><br><br><br>The default value is 0.<br><br>Get Function: RFmxSpecAn\_CHPGetCarrierFrequency<br>Set Function: RFmxSpecAn\_CHPSetCarrierFrequency|

# **RFMXSPECAN\_ATTR\_CHP\_CARRIER\_INTEGRATION\_BANDWIDTH**

|**Data Type:**|float64|
| :- | :- |
|**Access:**|read/write|
|**Functions:**|RFmxSpecAn\_SetAttributeF64<br>RFmxSpecAn\_GetAttributeF64|
|**Description:**|Specifies the frequency range, over which the measurement integrates the power. This value is expressed in Hz.<br><br>Use 'carrier(n)' as the selector string to configure or read this attribute.<br><br>The default value is 1 MHz.<br><br>Get Function: RFmxSpecAn\_CHPGetCarrierIntegrationBandwidth<br>Set Function: RFmxSpecAn\_CHPSetCarrierIntegrationBandwidth|

# CHP RRC Filter

# **RFMXSPECAN\_ATTR\_CHP\_CARRIER\_RRC\_FILTER\_ENABLED**

|**Data Type:**|int32|
| :- | :- |
|**Access:**|read/write|
|**Functions:**|RFmxSpecAn\_SetAttributeI32<br>RFmxSpecAn\_GetAttributeI32|
|**Description:**|Specifies whether to apply the root-raised-cosine (RRC) filter on the acquired channel before measuring the channel power.<br><br>Use 'carrier(n)' as the selector string to configure or read this attribute.<br><br>The default value is RFMXSPECAN\_VAL\_CHP\_CARRIER\_RRC\_FILTER\_ENABLED\_FALSE.<br><br>Get Function: RFmxSpecAn\_CHPGetCarrierRRCFilterEnabled<br>Set Function: RFmxSpecAn\_CHPSetCarrierRRCFilterEnabled|
|**Values:**||

|RFMXSPECAN\_VAL\_CHP\_CARRIER\_RRC\_FILTER\_ENABLED\_FALSE (0)|The channel power of the acquired channel is measured directly. |
| :- | :- |
|RFMXSPECAN\_VAL\_CHP\_CARRIER\_RRC\_FILTER\_ENABLED\_TRUE (1)|The measurement applies the RRC filter on the acquired channel before measuring the channel power. |

|||
| :- | :- |

# **RFMXSPECAN\_ATTR\_CHP\_CARRIER\_RRC\_FILTER\_ALPHA**

|**Data Type:**|float64|
| :- | :- |
|**Access:**|read/write|
|**Functions:**|RFmxSpecAn\_SetAttributeF64<br>RFmxSpecAn\_GetAttributeF64|
|**Description:**|Specifies the roll-off factor of the root-raised-cosine (RRC) filter.<br><br>Use 'carrier(n)' as the selector string to configure or read this attribute.<br><br>The default value is 0.1.<br><br>Get Function: RFmxSpecAn\_CHPGetCarrierRRCFilterAlpha<br>Set Function: RFmxSpecAn\_CHPSetCarrierRRCFilterAlpha|

# CHP RBW Filter

# **RFMXSPECAN\_ATTR\_CHP\_RBW\_FILTER\_AUTO\_BANDWIDTH**

|**Data Type:**|int32|
| :- | :- |
|**Access:**|read/write|
|**Functions:**|RFmxSpecAn\_SetAttributeI32<br>RFmxSpecAn\_GetAttributeI32|
|**Description:**|Specifies whether the measurement computes the resolution bandwidth (RBW).<br><br>You do not need to use a selector string to configure or read this attribute for the default signal instance. Refer to the Selector Strings topic for information about the string syntax for named signals.<br><br>The default value is RFMXSPECAN\_VAL\_CHP\_RBW\_AUTO\_TRUE.<br><br>Get Function: RFmxSpecAn\_CHPGetRBWFilterAutoBandwidth<br>Set Function: RFmxSpecAn\_CHPSetRBWFilterAutoBandwidth|
|**Values:**||

|RFMXSPECAN\_VAL\_CHP\_RBW\_AUTO\_FALSE (0)|The measurement uses the RBW that you specify in the RFMXSPECAN\_ATTR\_CHP\_RBW\_FILTER\_BANDWIDTH attribute. |
| :- | :- |
|RFMXSPECAN\_VAL\_CHP\_RBW\_AUTO\_TRUE (1)|The measurement computes the RBW. |

|||
| :- | :- |

# **RFMXSPECAN\_ATTR\_CHP\_RBW\_FILTER\_BANDWIDTH**

|**Data Type:**|float64|
| :- | :- |
|**Access:**|read/write|
|**Functions:**|RFmxSpecAn\_SetAttributeF64<br>RFmxSpecAn\_GetAttributeF64|
|**Description:**|Specifies the bandwidth of the resolution bandwidth (RBW) filter used to sweep the acquired signal, when you set the RFMXSPECAN\_ATTR\_CHP\_RBW\_FILTER\_AUTO\_BANDWIDTH attribute to RFMXSPECAN\_VAL\_CHP\_RBW\_AUTO\_FALSE. This value is expressed in Hz.<br><br>You do not need to use a selector string to configure or read this attribute for the default signal instance. Refer to the Selector Strings topic for information about the string syntax for named signals.<br><br>The default value is 10 kHz.<br><br>Get Function: RFmxSpecAn\_CHPGetRBWFilterBandwidth<br>Set Function: RFmxSpecAn\_CHPSetRBWFilterBandwidth|

# **RFMXSPECAN\_ATTR\_CHP\_RBW\_FILTER\_TYPE**

|**Data Type:**|int32|
| :- | :- |
|**Access:**|read/write|
|**Functions:**|RFmxSpecAn\_SetAttributeI32<br>RFmxSpecAn\_GetAttributeI32|
|**Description:**|Specifies the shape of the digital resolution bandwidth (RBW) filter.<br><br>You do not need to use a selector string to configure or read this attribute for the default signal instance. Refer to the Selector Strings topic for information about the string syntax for named signals.<br><br>The default value is RFMXSPECAN\_VAL\_CHP\_RBW\_FILTER\_TYPE\_GAUSSIAN.<br><br>Get Function: RFmxSpecAn\_CHPGetRBWFilterType<br>Set Function: RFmxSpecAn\_CHPSetRBWFilterType|
|**Values:**||

|RFMXSPECAN\_VAL\_CHP\_RBW\_FILTER\_TYPE\_FFT\_BASED (0)|No RBW filtering is performed. |
| :- | :- |
|RFMXSPECAN\_VAL\_CHP\_RBW\_FILTER\_TYPE\_GAUSSIAN (1)|An RBW filter with a Gaussian response is applied. |
|RFMXSPECAN\_VAL\_CHP\_RBW\_FILTER\_TYPE\_FLAT (2)|An RBW filter with a flat response is applied. |

|||
| :- | :- |

# **RFMXSPECAN\_ATTR\_CHP\_RBW\_FILTER\_BANDWIDTH\_DEFINITION**

|**Data Type:**|int32|
| :- | :- |
|**Access:**|read/write|
|**Functions:**|RFmxSpecAn\_SetAttributeI32<br>RFmxSpecAn\_GetAttributeI32|
|**Description:**|Specifies the bandwidth definition that you use to specify the value of the RFMXSPECAN\_ATTR\_CHP\_RBW\_FILTER\_BANDWIDTH attribute.<br><br><br><br>The default value is RFMXSPECAN\_VAL\_CHP\_RBW\_FILTER\_BANDWIDTH\_DEFINITION\_3DB.<br><br>Get Function: RFmxSpecAn\_CHPGetRBWFilterBandwidthDefinition<br>Set Function: RFmxSpecAn\_CHPSetRBWFilterBandwidthDefinition|
|**Values:**||

|RFMXSPECAN\_VAL\_CHP\_RBW\_FILTER\_BANDWIDTH\_DEFINITION\_3DB (0)|Defines the RBW in terms of the 3 dB bandwidth of the RBW filter. When you set the RFMXSPECAN\_ATTR\_CHP\_RBW\_FILTER\_TYPE attribute to RFMXSPECAN\_VAL\_CHP\_RBW\_FILTER\_TYPE\_FFT\_BASED, RBW is the 3 dB bandwidth of the window specified by the RFMXSPECAN\_ATTR\_CHP\_FFT\_WINDOW attribute. |
| :- | :- |
|RFMXSPECAN\_VAL\_CHP\_RBW\_FILTER\_BANDWIDTH\_DEFINITION\_BIN\_WIDTH (2)|Defines the RBW in terms of the spectrum bin width computed using an FFT when you set the RFMXSPECAN\_ATTR\_CHP\_RBW\_FILTER\_TYPE attribute to FFT Based. |

|||
| :- | :- |

# CHP Sweep Time

# **RFMXSPECAN\_ATTR\_CHP\_SWEEP\_TIME\_AUTO**

|**Data Type:**|int32|
| :- | :- |
|**Access:**|read/write|
|**Functions:**|RFmxSpecAn\_SetAttributeI32<br>RFmxSpecAn\_GetAttributeI32|
|**Description:**|Specifies whether the measurement computes the sweep time.<br><br>You do not need to use a selector string to configure or read this attribute for the default signal instance. Refer to the Selector Strings topic for information about the string syntax for named signals.<br><br>The default value is RFMXSPECAN\_VAL\_CHP\_SWEEP\_TIME\_AUTO\_TRUE.<br><br>Get Function: RFmxSpecAn\_CHPGetSweepTimeAuto<br>Set Function: RFmxSpecAn\_CHPSetSweepTimeAuto|
|**Values:**||

|RFMXSPECAN\_VAL\_CHP\_SWEEP\_TIME\_AUTO\_FALSE (0)|The measurement uses the sweep time that you specify in the RFMXSPECAN\_ATTR\_CHP\_SWEEP\_TIME\_INTERVAL attribute. |
| :- | :- |
|RFMXSPECAN\_VAL\_CHP\_SWEEP\_TIME\_AUTO\_TRUE (1)|The measurement calculates the sweep time based on the value of the RFMXSPECAN\_ATTR\_CHP\_RBW\_FILTER\_BANDWIDTH attribute. |

|||
| :- | :- |

# **RFMXSPECAN\_ATTR\_CHP\_SWEEP\_TIME\_INTERVAL**

|**Data Type:**|float64|
| :- | :- |
|**Access:**|read/write|
|**Functions:**|RFmxSpecAn\_SetAttributeF64<br>RFmxSpecAn\_GetAttributeF64|
|**Description:**|Specifies the sweep time when you set the RFMXSPECAN\_ATTR\_CHP\_SWEEP\_TIME\_AUTO attribute to RFMXSPECAN\_VAL\_CHP\_SWEEP\_TIME\_AUTO\_FALSE. This value is expressed in seconds.<br><br>You do not need to use a selector string to configure or read this attribute for the default signal instance. Refer to the Selector Strings topic for information about the string syntax for named signals.<br><br>The default value is 0.001.<br><br>Get Function: RFmxSpecAn\_CHPGetSweepTimeInterval<br>Set Function: RFmxSpecAn\_CHPSetSweepTimeInterval|

# CHP Noise Calibration

# **RFMXSPECAN\_ATTR\_CHP\_NOISE\_CALIBRATION\_MODE**

|**Data Type:**|int32|
| :- | :- |
|**Access:**|read/write|
|**Functions:**|RFmxSpecAn\_SetAttributeI32<br>RFmxSpecAn\_GetAttributeI32|
|**Description:**|Specifies whether the noise calibration and measurement is performed manually by the user or automatically by RFmx. Refer to the measurement guidelines section in the Noise Compensation Algorithm topic for more information.<br><br>You do not need to use a selector string to configure or read this attribute for the default signal instance. Refer to the Selector Strings topic for information about the string syntax for named signals.<br><br>The default value is RFMXSPECAN\_VAL\_CHP\_NOISE\_CALIBRATION\_MODE\_AUTO.<br><br>Get Function: RFmxSpecAn\_CHPGetNoiseCalibrationMode<br>Set Function: RFmxSpecAn\_CHPSetNoiseCalibrationMode|
|**Values:**||

|RFMXSPECAN\_VAL\_CHP\_NOISE\_CALIBRATION\_MODE\_MANUAL (0)|When you set the RFMXSPECAN\_ATTR\_CHP\_MEASUREMENT\_MODE attribute to RFMXSPECAN\_VAL\_CHP\_MEASUREMENT\_MODE\_CALIBRATE\_NOISE\_FLOOR, you can initiate instrument noise calibration for the CHP measurement manually. When you set the RFMXSPECAN\_ATTR\_CHP\_MEASUREMENT\_MODE attribute to RFMXSPECAN\_VAL\_CHP\_MEASUREMENT\_MODE\_MEASURE, you can initiate the CHP measurement manually. |
| :- | :- |
|RFMXSPECAN\_VAL\_CHP\_NOISE\_CALIBRATION\_MODE\_AUTO (1)|When you set the RFMXSPECAN\_ATTR\_CHP\_NOISE\_COMPENSATION\_ENABLED attribute to RFMXSPECAN\_VAL\_CHP\_NOISE\_COMPENSATION\_ENABLED\_TRUE, RFmx sets Input Isolation Enabled to Enabled and calibrates the intrument noise in the current state of the instrument. RFmx then resets the Input Isolation Enabled attribute and performs the CHP measurement, including compensation for noise of the instrument. RFmx skips noise calibration in this mode if valid noise calibration data is already cached. When you set the RFMXSPECAN\_ATTR\_CHP\_NOISE\_COMPENSATION\_ENABLED attribute to RFMXSPECAN\_VAL\_CHP\_NOISE\_COMPENSATION\_ENABLED\_FALSE, RFmx does not calibrate instrument noise and performs only the CHP measurement without compensating for the noise contribution of the instrument. |

|||
| :- | :- |

# **RFMXSPECAN\_ATTR\_CHP\_NOISE\_CALIBRATION\_AVERAGING\_AUTO**

|**Data Type:**|int32|
| :- | :- |
|**Access:**|read/write|
|**Functions:**|RFmxSpecAn\_SetAttributeI32<br>RFmxSpecAn\_GetAttributeI32|
|**Description:**|Specifies whether RFmx automatically computes the averaging count used for instrument noise calibration.<br><br>You do not need to use a selector string to configure or read this attribute for the default signal instance. Refer to the Selector Strings topic for information about the string syntax for named signals.<br><br>The default value is RFMXSPECAN\_VAL\_CHP\_NOISE\_CALIBRATION\_AVERAGING\_AUTO\_TRUE.<br><br>Get Function: RFmxSpecAn\_CHPGetNoiseCalibrationAveragingAuto<br>Set Function: RFmxSpecAn\_CHPSetNoiseCalibrationAveragingAuto|
|**Values:**||

|RFMXSPECAN\_VAL\_CHP\_NOISE\_CALIBRATION\_AVERAGING\_AUTO\_FALSE (0)|RFmx uses the averages that you set for the RFMXSPECAN\_ATTR\_CHP\_NOISE\_CALIBRATION\_AVERAGING\_COUNT attribute. |
| :- | :- |
|RFMXSPECAN\_VAL\_CHP\_NOISE\_CALIBRATION\_AVERAGING\_AUTO\_TRUE (1)|RFmx uses a noise calibration averaging count of 32. |

|||
| :- | :- |

# **RFMXSPECAN\_ATTR\_CHP\_NOISE\_CALIBRATION\_AVERAGING\_COUNT**

|**Data Type:**|int32|
| :- | :- |
|**Access:**|read/write|
|**Functions:**|RFmxSpecAn\_SetAttributeI32<br>RFmxSpecAn\_GetAttributeI32|
|**Description:**|Specifies the averaging count used for noise calibration when you set the RFMXSPECAN\_ATTR\_CHP\_NOISE\_CALIBRATION\_AVERAGING\_AUTO attribute to RFMXSPECAN\_VAL\_CHP\_NOISE\_CALIBRATION\_AVERAGING\_AUTO\_FALSE.<br><br>You do not need to use a selector string to configure or read this attribute for the default signal instance. Refer to the Selector Strings topic for information about the string syntax for named signals.<br><br>The default value is 32.<br><br>Get Function: RFmxSpecAn\_CHPGetNoiseCalibrationAveragingCount<br>Set Function: RFmxSpecAn\_CHPSetNoiseCalibrationAveragingCount|

# CHP Noise Compensation

# **RFMXSPECAN\_ATTR\_CHP\_NOISE\_COMPENSATION\_ENABLED**

|**Data Type:**|int32|
| :- | :- |
|**Access:**|read/write|
|**Functions:**|RFmxSpecAn\_SetAttributeI32<br>RFmxSpecAn\_GetAttributeI32|
|**Description:**|Specifies whether RFmx compensates for the instrument noise when performing the measurement. To compensate for instrument noise when performing a CHP measurement, set the RFMXSPECAN\_ATTR\_CHP\_NOISE\_CALIBRATION\_MODE attribute to RFMXSPECAN\_VAL\_CHP\_NOISE\_CALIBRATION\_MODE\_AUTO, or set the RFMXSPECAN\_ATTR\_CHP\_NOISE\_CALIBRATION\_MODE attribute to RFMXSPECAN\_VAL\_CHP\_NOISE\_CALIBRATION\_MODE\_MANUAL and RFMXSPECAN\_ATTR\_CHP\_MEASUREMENT\_MODE attribute to RFMXSPECAN\_VAL\_CHP\_MEASUREMENT\_MODE\_MEASURE. Refer to the measurement guidelines section in the Noise Compensation Algorithm topic for more information.<br><br>You do not need to use a selector string to configure or read this attribute for the default signal instance. Refer to the Selector Strings topic for information about the string syntax for named signals.<br><br>The default value is RFMXSPECAN\_VAL\_CHP\_NOISE\_COMPENSATION\_ENABLED\_FALSE.<br><br>Get Function: RFmxSpecAn\_CHPGetNoiseCompensationEnabled<br>Set Function: RFmxSpecAn\_CHPSetNoiseCompensationEnabled|
|**Values:**||

|RFMXSPECAN\_VAL\_CHP\_NOISE\_COMPENSATION\_ENABLED\_FALSE (0)|Disables noise compensation. |
| :- | :- |
|RFMXSPECAN\_VAL\_CHP\_NOISE\_COMPENSATION\_ENABLED\_TRUE (1)|Enables noise compensation. |

|||
| :- | :- |

# **RFMXSPECAN\_ATTR\_CHP\_NOISE\_COMPENSATION\_TYPE**

|**Data Type:**|int32|
| :- | :- |
|**Access:**|read/write|
|**Functions:**|RFmxSpecAn\_SetAttributeI32<br>RFmxSpecAn\_GetAttributeI32|
|**Description:**|Specifies the noise compensation type. Refer to the Noise Compensation Algorithm topic for more information.<br><br>You do not need to use a selector string to configure or read this attribute for the default signal instance. Refer to the Selector Strings topic for information about the string syntax for named signals.<br><br>The default value is RFMXSPECAN\_VAL\_CHP\_NOISE\_COMPENSATION\_TYPE\_ANALYZER\_AND\_TERMINATION.<br><br>Get Function: RFmxSpecAn\_CHPGetNoiseCompensationType<br>Set Function: RFmxSpecAn\_CHPSetNoiseCompensationType|
|**Values:**||

|RFMXSPECAN\_VAL\_CHP\_NOISE\_COMPENSATION\_TYPE\_ANALYZER\_AND\_TERMINATION (0)|Compensates for noise from the analyzer and the 50 ohm termination. The measured power values are in excess of the thermal noise floor. |
| :- | :- |
|RFMXSPECAN\_VAL\_CHP\_NOISE\_COMPENSATION\_TYPE\_ANALYZER\_ONLY (1)|Compensates for the analyzer noise only. |

|||
| :- | :- |

# CHP Averaging

# **RFMXSPECAN\_ATTR\_CHP\_AVERAGING\_ENABLED**

|**Data Type:**|int32|
| :- | :- |
|**Access:**|read/write|
|**Functions:**|RFmxSpecAn\_SetAttributeI32<br>RFmxSpecAn\_GetAttributeI32|
|**Description:**|Specifies whether to enable averaging for the CHP measurement.<br><br>You do not need to use a selector string to configure or read this attribute for the default signal instance. Refer to the Selector Strings topic for information about the string syntax for named signals.<br><br>The default value is RFMXSPECAN\_VAL\_CHP\_AVERAGING\_ENABLED\_FALSE.<br><br>Get Function: RFmxSpecAn\_CHPGetAveragingEnabled<br>Set Function: RFmxSpecAn\_CHPSetAveragingEnabled|
|**Values:**||

|RFMXSPECAN\_VAL\_CHP\_AVERAGING\_ENABLED\_FALSE (0)|The measurement is performed on a single acquisition. |
| :- | :- |
|RFMXSPECAN\_VAL\_CHP\_AVERAGING\_ENABLED\_TRUE (1)|The CHP measurement uses the RFMXSPECAN\_ATTR\_CHP\_AVERAGING\_COUNT attribute as the number of acquisitions over which the CHP measurement is averaged. |

|||
| :- | :- |

# **RFMXSPECAN\_ATTR\_CHP\_AVERAGING\_COUNT**

|**Data Type:**|int32|
| :- | :- |
|**Access:**|read/write|
|**Functions:**|RFmxSpecAn\_SetAttributeI32<br>RFmxSpecAn\_GetAttributeI32|
|**Description:**|Specifies the number of acquisitions used for averaging when you set the RFMXSPECAN\_ATTR\_CHP\_AVERAGING\_ENABLED attribute to RFMXSPECAN\_VAL\_CHP\_AVERAGING\_ENABLED\_TRUE.<br><br>You do not need to use a selector string to configure or read this attribute for the default signal instance. Refer to the Selector Strings topic for information about the string syntax for named signals.<br><br>The default value is 10.<br><br>Get Function: RFmxSpecAn\_CHPGetAveragingCount<br>Set Function: RFmxSpecAn\_CHPSetAveragingCount|

# **RFMXSPECAN\_ATTR\_CHP\_AVERAGING\_TYPE**

|**Data Type:**|int32|
| :- | :- |
|**Access:**|read/write|
|**Functions:**|RFmxSpecAn\_SetAttributeI32<br>RFmxSpecAn\_GetAttributeI32|
|**Description:**|Specifies the averaging type for averaging multiple spectrum acquisitions. The averaged spectrum is used for CHP measurement.<br><br>You do not need to use a selector string to configure or read this attribute for the default signal instance. Refer to the Selector Strings topic for information about the string syntax for named signals.<br><br>The default value is RFMXSPECAN\_VAL\_CHP\_AVERAGING\_TYPE\_RMS.<br><br>Get Function: RFmxSpecAn\_CHPGetAveragingType<br>Set Function: RFmxSpecAn\_CHPSetAveragingType|
|**Values:**||

|RFMXSPECAN\_VAL\_CHP\_AVERAGING\_TYPE\_RMS (0)|The power spectrum is linearly averaged. RMS averaging reduces signal fluctuations but not the noise floor. |
| :- | :- |
|RFMXSPECAN\_VAL\_CHP\_AVERAGING\_TYPE\_LOG (1)|The power spectrum is averaged in a logarithmic scale. |
|RFMXSPECAN\_VAL\_CHP\_AVERAGING\_TYPE\_SCALAR (2)|The square root of the power spectrum is averaged. |
|RFMXSPECAN\_VAL\_CHP\_AVERAGING\_TYPE\_MAXIMUM (3)|The peak power in the spectrum at each frequency bin is retained from one acquisition to the next. |
|RFMXSPECAN\_VAL\_CHP\_AVERAGING\_TYPE\_MINIMUM (4)|The least power in the spectrum at each frequency bin is retained from one acquisition to the next. |

|||
| :- | :- |

# **RFMXSPECAN\_ATTR\_CHP\_MEASUREMENT\_MODE**

|**Data Type:**|int32|
| :- | :- |
|**Access:**|read/write|
|**Functions:**|RFmxSpecAn\_SetAttributeI32<br>RFmxSpecAn\_GetAttributeI32|
|**Description:**|Specifies whether the measurement calibrates the noise floor of analyzer or performs the CHP measurement. Refer to the measurement guidelines section in the Noise Compensation Algorithm topic for more information.<br><br>You do not need to use a selector string to configure or read this attribute for the default signal instance. Refer to the Selector Strings topic for information about the string syntax for named signals.<br><br>The default value is RFMXSPECAN\_VAL\_CHP\_MEASUREMENT\_MODE\_MEASURE.<br><br>Get Function: RFmxSpecAn\_CHPGetMeasurementMode<br>Set Function: RFmxSpecAn\_CHPSetMeasurementMode|
|**Values:**||

|RFMXSPECAN\_VAL\_CHP\_MEASUREMENT\_MODE\_MEASURE (0)|CHP measurement is performed on the acquired signal. |
| :- | :- |
|RFMXSPECAN\_VAL\_CHP\_MEASUREMENT\_MODE\_CALIBRATE\_NOISE\_FLOOR (1)|Manual noise calibration of the signal analyzer is performed for the CHP measurement. |

|||
| :- | :- |

# CHP FFT

# **RFMXSPECAN\_ATTR\_CHP\_FFT\_WINDOW**

|**Data Type:**|int32|
| :- | :- |
|**Access:**|read/write|
|**Functions:**|RFmxSpecAn\_SetAttributeI32<br>RFmxSpecAn\_GetAttributeI32|
|**Description:**|Specifies the FFT window type to use to reduce spectral leakage.<br><br>You do not need to use a selector string to configure or read this attribute for the default signal instance. Refer to the Selector Strings topic for information about the string syntax for named signals.<br><br>The default value is RFMXSPECAN\_VAL\_CHP\_FFT\_WINDOW\_FLAT\_TOP.<br><br>Get Function: RFmxSpecAn\_CHPGetFFTWindow<br>Set Function: RFmxSpecAn\_CHPSetFFTWindow|
|**Values:**||

|RFMXSPECAN\_VAL\_CHP\_FFT\_WINDOW\_NONE (0)|Analyzes transients for which duration is shorter than the window length. You can also use this window type to separate two tones with frequencies close to each other but with almost equal amplitudes. |
| :- | :- |
|RFMXSPECAN\_VAL\_CHP\_FFT\_WINDOW\_FLAT\_TOP (1)|Measures single-tone amplitudes accurately. |
|RFMXSPECAN\_VAL\_CHP\_FFT\_WINDOW\_HANNING (2)|Analyzes transients for which duration is longer than the window length. You can also use this window type to provide better frequency resolution for noise measurements. |
|RFMXSPECAN\_VAL\_CHP\_FFT\_WINDOW\_HAMMING (3)|Analyzes closely-spaced sine waves. |
|RFMXSPECAN\_VAL\_CHP\_FFT\_WINDOW\_GAUSSIAN (4)|Provides a good balance of spectral leakage, frequency resolution, and amplitude attenuation. Hence, this windowing is useful for time-frequency analysis. |
|RFMXSPECAN\_VAL\_CHP\_FFT\_WINDOW\_BLACKMAN (5)|Analyzes single tone because it has a low maximum side lobe level and a high side lobe roll-off rate. |
|RFMXSPECAN\_VAL\_CHP\_FFT\_WINDOW\_BLACKMAN\_HARRIS (6)|Useful as a good general purpose window, having side lobe rejection greater than 90 dB and having a moderately wide main lobe. |
|RFMXSPECAN\_VAL\_CHP\_FFT\_WINDOW\_KAISER\_BESSEL (7)|Separates two tones with frequencies close to each other but with widely-differing amplitudes. |

|||
| :- | :- |

# **RFMXSPECAN\_ATTR\_CHP\_FFT\_PADDING**

|**Data Type:**|float64|
| :- | :- |
|**Access:**|read/write|
|**Functions:**|RFmxSpecAn\_SetAttributeF64<br>RFmxSpecAn\_GetAttributeF64|
|**Description:**|Specifies the factor by which the time-domain waveform is zero-padded before fast Fourier transform (FFT). The FFT size is given by the following formula: <br><br>waveform size \* padding <br><br>This attribute is used only when the acquisition span is less than the device instantaneous bandwidth of the device.<br><br>You do not need to use a selector string to configure or read this attribute for the default signal instance. Refer to the Selector Strings topic for information about the string syntax for named signals.<br><br>The default value is -1.<br><br>Get Function: RFmxSpecAn\_CHPGetFFTPadding<br>Set Function: RFmxSpecAn\_CHPSetFFTPadding|

# **RFMXSPECAN\_ATTR\_CHP\_AMPLITUDE\_CORRECTION\_TYPE**

|**Data Type:**|int32|
| :- | :- |
|**Access:**|read/write|
|**Functions:**|RFmxSpecAn\_SetAttributeI32<br>RFmxSpecAn\_GetAttributeI32|
|**Description:**|Specifies whether the amplitude of the frequency bins, used in the measurement, is corrected for external attenuation at the RF center frequency, or at the individual frequency bins. Use the RFmxInstr\_CfgExternalAttenuationTable function to configure the external attenuation table.<br><br>You do not need to use a selector string to configure or read this attribute for the default signal instance. Refer to the Selector Strings topic for information about the string syntax for named signals.<br><br>The default value is RFMXSPECAN\_VAL\_CHP\_AMPLITUDE\_CORRECTION\_TYPE\_RF\_CENTER\_FREQUENCY.<br><br>Get Function: RFmxSpecAn\_CHPGetAmplitudeCorrectionType<br>Set Function: RFmxSpecAn\_CHPSetAmplitudeCorrectionType|
|**Values:**||

|RFMXSPECAN\_VAL\_CHP\_AMPLITUDE\_CORRECTION\_TYPE\_RF\_CENTER\_FREQUENCY (0)|All the frequency bins in the spectrum are compensated with a single external attenuation value that corresponds to the RF center frequency. |
| :- | :- |
|RFMXSPECAN\_VAL\_CHP\_AMPLITUDE\_CORRECTION\_TYPE\_SPECTRUM\_FREQUENCY\_BIN (1)|An individual frequency bin in the spectrum is compensated with the external attenuation value corresponding to that frequency. |

|||
| :- | :- |

# **RFMXSPECAN\_ATTR\_CHP\_ALL\_TRACES\_ENABLED**

|**Data Type:**|int32|
| :- | :- |
|**Access:**|read/write|
|**Functions:**|RFmxSpecAn\_SetAttributeI32<br>RFmxSpecAn\_GetAttributeI32|
|**Description:**|Specifies whether to enable the traces to be stored and retrieved after performing the CHP measurement.<br><br>You do not need to use a selector string to configure or read this attribute for the default signal instance. Refer to the Selector Strings topic for information about the string syntax for named signals.<br><br>The default value is RFMXSPECAN\_VAL\_FALSE.<br><br>Get Function: RFmxSpecAn\_CHPGetAllTracesEnabled<br>Set Function: RFmxSpecAn\_CHPSetAllTracesEnabled|

# **RFMXSPECAN\_ATTR\_CHP\_NUMBER\_OF\_ANALYSIS\_THREADS**

|**Data Type:**|int32|
| :- | :- |
|**Access:**|read/write|
|**Functions:**|RFmxSpecAn\_SetAttributeI32<br>RFmxSpecAn\_GetAttributeI32|
|**Description:**|Specifies the maximum number of threads used for parallelism for CHP measurement.<br><br>The number of threads can range from 1 to the number of physical cores. The number of threads you set may not be used in calculations. The actual number of threads used depends on the problem size, system resources, data availability, and other considerations. <br><br>You do not need to use a selector string to configure or read this attribute for the default signal instance. Refer to the Selector Strings topic for information about the string syntax for named signals.<br><br>The default value is 1.<br><br>Get Function: RFmxSpecAn\_CHPGetNumberOfAnalysisThreads<br>Set Function: RFmxSpecAn\_CHPSetNumberOfAnalysisThreads|

# CHP Results

# **RFMXSPECAN\_ATTR\_CHP\_RESULTS\_TOTAL\_CARRIER\_POWER**

|**Data Type:**|float64|
| :- | :- |
|**Access:**|read only|
|**Functions:**|RFmxSpecAn\_GetAttributeF64|
|**Description:**|Returns the total integrated carrier power of all carriers, in dBm.<br><br>You do not need to use a selector string to read this result for default signal and result instance. Refer to the Selector Strings topic for information about the string syntax for named signals and results.<br><br>Get Function: RFmxSpecAn\_CHPGetResultsTotalCarrierPower|

# **RFMXSPECAN\_ATTR\_CHP\_RESULTS\_FREQUENCY\_RESOLUTION**

|**Data Type:**|float64|
| :- | :- |
|**Access:**|read only|
|**Functions:**|RFmxSpecAn\_GetAttributeF64|
|**Description:**|Returns the frequency bin spacing of the spectrum acquired by the measurement. This value is expressed in Hz.<br><br>You do not need to use a selector string to read this result for default signal and result instance. Refer to the Selector Strings topic for information about the string syntax for named signals and results.<br><br>Get Function: RFmxSpecAn\_CHPGetResultsFrequencyResolution|

# CHP Results Carrier

# **RFMXSPECAN\_ATTR\_CHP\_RESULTS\_CARRIER\_FREQUENCY**

|**Data Type:**|float64|
| :- | :- |
|**Access:**|read only|
|**Functions:**|RFmxSpecAn\_GetAttributeF64|
|**Description:**|Returns the center frequency of the carrier relative to the Center Frequency attribute. This value is expressed in Hz.<br><br>Use 'carrier(n)' as the selector string to read this result.<br><br>Get Function: RFmxSpecAn\_CHPGetResultsCarrierFrequency|

# **RFMXSPECAN\_ATTR\_CHP\_RESULTS\_CARRIER\_INTEGRATION\_BANDWIDTH**

|**Data Type:**|float64|
| :- | :- |
|**Access:**|read only|
|**Functions:**|RFmxSpecAn\_GetAttributeF64|
|**Description:**|Returns the frequency range over which the measurement integrates the carrier power. This value is expressed in Hz.<br><br>Use 'carrier(n)' as the selector string to read this result.<br><br>Get Function: RFmxSpecAn\_CHPGetResultsCarrierIntegrationBandwidth|

# **RFMXSPECAN\_ATTR\_CHP\_RESULTS\_CARRIER\_ABSOLUTE\_POWER**

|**Data Type:**|float64|
| :- | :- |
|**Access:**|read only|
|**Functions:**|RFmxSpecAn\_GetAttributeF64|
|**Description:**|Returns the carrier power measured in the integration bandwidth that you specify in the RFMXSPECAN\_ATTR\_CHP\_CARRIER\_INTEGRATION\_BANDWIDTH attribute. This value is expressed in dBm.<br><br>Use 'carrier(n)' as the selector string to read this result.<br><br>Get Function: RFmxSpecAn\_CHPGetResultsCarrierAbsolutePower|

# **RFMXSPECAN\_ATTR\_CHP\_RESULTS\_CARRIER\_PSD**

|**Data Type:**|float64|
| :- | :- |
|**Access:**|read only|
|**Functions:**|RFmxSpecAn\_GetAttributeF64|
|**Description:**|Returns the power spectral density of the channel. This value is expressed in dBm/Hz.<br><br>Use 'carrier(n)' as the selector string to read this result.<br><br>Get Function: RFmxSpecAn\_CHPGetResultsCarrierPSD|

# **RFMXSPECAN\_ATTR\_CHP\_RESULTS\_CARRIER\_RELATIVE\_POWER**

|**Data Type:**|float64|
| :- | :- |
|**Access:**|read only|
|**Functions:**|RFmxSpecAn\_GetAttributeF64|
|**Description:**|Returns the carrier power measured relative to the total carrier power of all carriers. This value is expressed in dB.<br><br>Use 'carrier(n)' as the selector string to read this result.<br><br>Get Function: RFmxSpecAn\_CHPGetResultsCarrierRelativePower|


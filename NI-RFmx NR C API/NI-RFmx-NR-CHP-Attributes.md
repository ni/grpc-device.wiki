# CHP Attributes
  - [**RFMXNR\_ATTR\_CHP\_MEASUREMENT\_ENABLED**](#RFMXNR_ATTR_CHP_MEASUREMENT_ENABLED)
  - [**Sweep Time**](#sweep-time)
    - [**RFMXNR\_ATTR\_CHP\_SWEEP\_TIME\_AUTO**](#RFMXNR_ATTR_CHP_SWEEP_TIME_AUTO)
    - [**RFMXNR\_ATTR\_CHP\_SWEEP\_TIME\_INTERVAL**](#RFMXNR_ATTR_CHP_SWEEP_TIME_INTERVAL)
  - [**RFMXNR\_ATTR\_CHP\_INTEGRATION\_BANDWIDTH\_TYPE**](#RFMXNR_ATTR_CHP_INTEGRATION_BANDWIDTH_TYPE)
  - [**RFMXNR\_ATTR\_CHP\_SUBBLOCK\_INTEGRATION\_BANDWIDTH**](#RFMXNR_ATTR_CHP_SUBBLOCK_INTEGRATION_BANDWIDTH)
  - [**Component Carrier**](#chp-component-carrier)
    - [**RFMXNR\_ATTR\_CHP\_COMPONENT\_CARRIER\_INTEGRATION\_BANDWIDTH**](#RFMXNR_ATTR_CHP_COMPONENT_CARRIER_INTEGRATION_BANDWIDTH)
  - [**RBW Filter**](#rbw-filter)
    - [**RFMXNR\_ATTR\_CHP\_RBW\_FILTER\_AUTO\_BANDWIDTH**](#RFMXNR_ATTR_CHP_RBW_FILTER_AUTO_BANDWIDTH)
    - [**RFMXNR\_ATTR\_CHP\_RBW\_FILTER\_BANDWIDTH**](#RFMXNR_ATTR_CHP_RBW_FILTER_BANDWIDTH)
    - [**RFMXNR\_ATTR\_CHP\_RBW\_FILTER\_TYPE**](#RFMXNR_ATTR_CHP_RBW_FILTER_TYPE)
  - [**Noise Calibration**](#noise-calibration)
    - [**RFMXNR\_ATTR\_CHP\_NOISE\_CALIBRATION\_MODE**](#RFMXNR_ATTR_CHP_NOISE_CALIBRATION_MODE)
    - [**Averaging**](#chp-noise-calibration-averaging)
      - [**RFMXNR\_ATTR\_CHP\_NOISE\_CALIBRATION\_AVERAGING\_AUTO**](#RFMXNR_ATTR_CHP_NOISE_CALIBRATION_AVERAGING_AUTO)
      - [**RFMXNR\_ATTR\_CHP\_NOISE\_CALIBRATION\_AVERAGING\_COUNT**](#RFMXNR_ATTR_CHP_NOISE_CALIBRATION_AVERAGING_COUNT)
  - [**Noise Compensation**](#noise-compensation)
    - [**RFMXNR\_ATTR\_CHP\_NOISE\_COMPENSATION\_ENABLED**](#RFMXNR_ATTR_CHP_NOISE_COMPENSATION_ENABLED)
    - [**RFMXNR\_ATTR\_CHP\_NOISE\_COMPENSATION\_TYPE**](#RFMXNR_ATTR_CHP_NOISE_COMPENSATION_TYPE)
  - [**Averaging**](#chp-averaging)
    - [**RFMXNR\_ATTR\_CHP\_AVERAGING\_ENABLED**](#RFMXNR_ATTR_CHP_AVERAGING_ENABLED)
    - [**RFMXNR\_ATTR\_CHP\_AVERAGING\_COUNT**](#RFMXNR_ATTR_CHP_AVERAGING_COUNT)
    - [**RFMXNR\_ATTR\_CHP\_AVERAGING\_TYPE**](#RFMXNR_ATTR_CHP_AVERAGING_TYPE)
  - [**RFMXNR\_ATTR\_CHP\_MEASUREMENT\_MODE**](#RFMXNR_ATTR_CHP_MEASUREMENT_MODE)
  - [**FFT**](#fft)
    - [**RFMXNR\_ATTR\_CHP\_FFT\_WINDOW**](#RFMXNR_ATTR_CHP_FFT_WINDOW)
  - [**RFMXNR\_ATTR\_CHP\_AMPLITUDE\_CORRECTION\_TYPE**](#RFMXNR_ATTR_CHP_AMPLITUDE_CORRECTION_TYPE)
  - [**RFMXNR\_ATTR\_CHP\_ALL\_TRACES\_ENABLED**](#RFMXNR_ATTR_CHP_ALL_TRACES_ENABLED)
  - [**RFMXNR\_ATTR\_CHP\_NUMBER\_OF\_ANALYSIS\_THREADS**](#RFMXNR_ATTR_CHP_NUMBER_OF_ANALYSIS_THREADS)
  - [**Results**](#results)
    - [**RFMXNR\_ATTR\_CHP\_RESULTS\_TOTAL\_AGGREGATED\_POWER**](#RFMXNR_ATTR_CHP_RESULTS_TOTAL_AGGREGATED_POWER)
    - [**RFMXNR\_ATTR\_CHP\_RESULTS\_SUBBLOCK\_POWER**](#RFMXNR_ATTR_CHP_RESULTS_SUBBLOCK_POWER)
    - [**Component Carrier**](#chp-results-component-carrier)
      - [**RFMXNR\_ATTR\_CHP\_RESULTS\_COMPONENT\_CARRIER\_ABSOLUTE\_POWER**](#RFMXNR_ATTR_CHP_RESULTS_COMPONENT_CARRIER_ABSOLUTE_POWER)
      - [**RFMXNR\_ATTR\_CHP\_RESULTS\_COMPONENT\_CARRIER\_RELATIVE\_POWER**](#RFMXNR_ATTR_CHP_RESULTS_COMPONENT_CARRIER_RELATIVE_POWER)
# **RFMXNR\_ATTR\_CHP\_MEASUREMENT\_ENABLED**

|**Data Type:**|int32|
| :- | :- |
|**Access:**|read/write|
|**Functions:**|RFmxNR\_SetAttributeI32<br>RFmxNR\_GetAttributeI32|
|**Description:**|Specifies whether to enable the channel power measurement.<br><br>You do not need to use a selector string to configure or read this attribute for the default signal instance. Refer to the Selector Strings topic for information about the string syntax for named signals.<br><br>The default value is RFMXNR\_VAL\_FALSE.<br><br>Get Function: RFmxNR\_CHPGetMeasurementEnabled<br>Set Function: RFmxNR\_CHPSetMeasurementEnabled|

# Sweep Time

# **RFMXNR\_ATTR\_CHP\_SWEEP\_TIME\_AUTO**

|**Data Type:**|int32|
| :- | :- |
|**Access:**|read/write|
|**Functions:**|RFmxNR\_SetAttributeI32<br>RFmxNR\_GetAttributeI32|
|**Description:**|Specifies whether the measurement sets the sweep time.<br><br>You do not need to use a selector string to configure or read this attribute for the default signal instance. Refer to the Selector Strings topic for information about the string syntax for named signals.<br><br>The default value is RFMXNR\_VAL\_CHP\_SWEEP\_TIME\_AUTO\_TRUE.<br><br>Get Function: RFmxNR\_CHPGetSweepTimeAuto<br>Set Function: RFmxNR\_CHPSetSweepTimeAuto|
|**Values:**||

|RFMXNR\_VAL\_CHP\_SWEEP\_TIME\_AUTO\_FALSE (0)|The measurement uses the sweep time that you specify in the Sweep Time Interval attribute. |
| :- | :- |
|RFMXNR\_VAL\_CHP\_SWEEP\_TIME\_AUTO\_TRUE (1)|The measurement uses the sweep time based on the resolution bandwidth. |

|||
| :- | :- |

# **RFMXNR\_ATTR\_CHP\_SWEEP\_TIME\_INTERVAL**

|**Data Type:**|float64|
| :- | :- |
|**Access:**|read/write|
|**Functions:**|RFmxNR\_SetAttributeF64<br>RFmxNR\_GetAttributeF64|
|**Description:**|Specifies the sweep time when you set the RFMXNR\_ATTR\_CHP\_SWEEP\_TIME\_AUTO attribute to False. This value is expressed in seconds.<br><br>You do not need to use a selector string to configure or read this attribute for the default signal instance. Refer to the Selector Strings topic for information about the string syntax for named signals.<br><br>The default value is 1 ms.<br><br>Get Function: RFmxNR\_CHPGetSweepTimeInterval<br>Set Function: RFmxNR\_CHPSetSweepTimeInterval|

# **RFMXNR\_ATTR\_CHP\_INTEGRATION\_BANDWIDTH\_TYPE**

|**Data Type:**|int32|
| :- | :- |
|**Access:**|read/write|
|**Functions:**|RFmxNR\_SetAttributeI32<br>RFmxNR\_GetAttributeI32|
|**Description:**|Specifies the integration bandwidth (IBW) type used to measure the power of the acquired signal. Integration bandwidth is the frequency interval over which the power in each frequency bin is added to measure the total power in that interval.<br><br>You do not need to use a selector string to configure or read this attribute for the default signal instance. Refer to the Selector Strings topic for information about the string syntax for named signals.<br><br>The default value is RFMXNR\_VAL\_CHP\_INTEGRATION\_BANDWIDTH\_TYPE\_SIGNAL\_BANDWIDTH.<br><br>Get Function: RFmxNR\_CHPGetIntegrationBandwidthType<br>Set Function: RFmxNR\_CHPSetIntegrationBandwidthType|
|**Values:**||

|RFMXNR\_VAL\_CHP\_INTEGRATION\_BANDWIDTH\_TYPE\_SIGNAL\_BANDWIDTH (0)|The IBW excludes the guard bands at the edges of the carrier or subblock. |
| :- | :- |
|RFMXNR\_VAL\_CHP\_INTEGRATION\_BANDWIDTH\_TYPE\_CHANNEL\_BANDWIDTH (1)|The IBW includes the guard bands at the edges of the carrier or subblock. |

|||
| :- | :- |

# **RFMXNR\_ATTR\_CHP\_SUBBLOCK\_INTEGRATION\_BANDWIDTH**

|**Data Type:**|float64|
| :- | :- |
|**Access:**|read only|
|**Functions:**|RFmxNR\_GetAttributeF64|
|**Description:**|Specifies the integration bandwidth of the subblock. This value is expressed in Hz. It is the span from left edge of the integration bandwidth of the leftmost carrier to the right edge of the integration bandwidth of the rightmost carrier within a subblock.<br><br>Use 'subblock(n)' as the Selector Strings to read this attribute.<br><br>The default value is 0.<br><br>Get Function: RFmxNR\_CHPGetSubblockIntegrationBandwidth|

# CHP Component Carrier

# **RFMXNR\_ATTR\_CHP\_COMPONENT\_CARRIER\_INTEGRATION\_BANDWIDTH**

|**Data Type:**|float64|
| :- | :- |
|**Access:**|read only|
|**Functions:**|RFmxNR\_GetAttributeF64|
|**Description:**|Specifies the integration bandwidth of a component carrier (CC). This value is expressed in Hz.<br><br>Use 'carrier(k)' or 'subblock(n)' or 'subblock(n)/carrier(k)' as the Selector Strings to read this result.<br><br>The default value is 9 MHz.<br><br>Get Function: RFmxNR\_CHPGetComponentCarrierIntegrationBandwidth|

# RBW Filter

# **RFMXNR\_ATTR\_CHP\_RBW\_FILTER\_AUTO\_BANDWIDTH**

|**Data Type:**|int32|
| :- | :- |
|**Access:**|read/write|
|**Functions:**|RFmxNR\_SetAttributeI32<br>RFmxNR\_GetAttributeI32|
|**Description:**|Specifies whether the measurement computes the RBW.<br><br>You do not need to use a selector string to configure or read this attribute for the default signal instance. Refer to the Selector Strings topic for information about the string syntax for named signals.<br><br>The default value is RFMXNR\_VAL\_CHP\_RBW\_FILTER\_AUTO\_BANDWIDTH\_TRUE.<br><br>Get Function: RFmxNR\_CHPGetRBWFilterAutoBandwidth<br>Set Function: RFmxNR\_CHPSetRBWFilterAutoBandwidth|
|**Values:**||

|RFMXNR\_VAL\_CHP\_RBW\_FILTER\_AUTO\_BANDWIDTH\_FALSE (0)|The measurement uses the RBW that you specify in the RFMXNR\_ATTR\_CHP\_RBW\_FILTER\_BANDWIDTH attribute. |
| :- | :- |
|RFMXNR\_VAL\_CHP\_RBW\_FILTER\_AUTO\_BANDWIDTH\_TRUE (1)|The measurement computes the RBW. |

|||
| :- | :- |

# **RFMXNR\_ATTR\_CHP\_RBW\_FILTER\_BANDWIDTH**

|**Data Type:**|float64|
| :- | :- |
|**Access:**|read/write|
|**Functions:**|RFmxNR\_SetAttributeF64<br>RFmxNR\_GetAttributeF64|
|**Description:**|Specifies the bandwidth of the RBW filter, used to sweep the acquired signal, when you set the RFMXNR\_ATTR\_CHP\_RBW\_FILTER\_AUTO\_BANDWIDTH attribute to RFMXNR\_VAL\_CHP\_RBW\_FILTER\_AUTO\_BANDWIDTH\_FALSE. This value is expressed in Hz.<br><br>You do not need to use a selector string to configure or read this attribute for the default signal instance. Refer to the Selector Strings topic for information about the string syntax for named signals.<br><br>The default value is 30 kHz.<br><br>Get Function: RFmxNR\_CHPGetRBWFilterBandwidth<br>Set Function: RFmxNR\_CHPSetRBWFilterBandwidth|

# **RFMXNR\_ATTR\_CHP\_RBW\_FILTER\_TYPE**

|**Data Type:**|int32|
| :- | :- |
|**Access:**|read/write|
|**Functions:**|RFmxNR\_SetAttributeI32<br>RFmxNR\_GetAttributeI32|
|**Description:**|Specifies the shape of the digital RBW filter.<br><br>You do not need to use a selector string to configure or read this attribute for the default signal instance. Refer to the Selector Strings topic for information about the string syntax for named signals.<br><br>The default value is RFMXNR\_VAL\_CHP\_RBW\_FILTER\_TYPE\_FFT\_BASED.<br><br>Get Function: RFmxNR\_CHPGetRBWFilterType<br>Set Function: RFmxNR\_CHPSetRBWFilterType|
|**Values:**||

|RFMXNR\_VAL\_CHP\_RBW\_FILTER\_TYPE\_FFT\_BASED (0)|No RBW filtering is performed. |
| :- | :- |
|RFMXNR\_VAL\_CHP\_RBW\_FILTER\_TYPE\_GAUSSIAN (1)|An RBW filter with a Gaussian response is applied. |
|RFMXNR\_VAL\_CHP\_RBW\_FILTER\_TYPE\_FLAT (2)|An RBW filter with a flat response is applied. |

|||
| :- | :- |

# Noise Calibration

# **RFMXNR\_ATTR\_CHP\_NOISE\_CALIBRATION\_MODE**

|**Data Type:**|int32|
| :- | :- |
|**Access:**|read/write|
|**Functions:**|RFmxNR\_SetAttributeI32<br>RFmxNR\_GetAttributeI32|
|**Description:**|Specifies whether the noise calibration and measurement is performed manually by the user or automatically by RFmx. <br><br>Refer to the measurement guidelines section in the Noise Compensation Algorithm topic for more information.<br><br>You do not need to use a selector string to configure or read this attribute for the default signal instance. Refer to the Selector Strings topic for information about the string syntax for named signals.<br><br>The default value is RFMXNR\_VAL\_CHP\_NOISE\_CALIBRATION\_MODE\_AUTO.<br><br>Get Function: RFmxNR\_CHPGetNoiseCalibrationMode<br>Set Function: RFmxNR\_CHPSetNoiseCalibrationMode|
|**Values:**||

|RFMXNR\_VAL\_CHP\_NOISE\_CALIBRATION\_MODE\_MANUAL (0)|When you set RFMXNR\_ATTR\_CHP\_MEASUREMENT\_MODE attribute to RFMXNR\_VAL\_CHP\_MEASUREMENT\_MODE\_CALIBRATE\_NOISE\_FLOOR, you can initiate the instrument noise calibration for CHP manually. When you set the RFMXNR\_ATTR\_CHP\_MEASUREMENT\_MODE attribute to RFMXNR\_VAL\_CHP\_MEASUREMENT\_MODE\_MEASURE, you can initiate the CHP measurement manually. |
| :- | :- |
|RFMXNR\_VAL\_CHP\_NOISE\_CALIBRATION\_MODE\_AUTO (1)|When you set the RFMXNR\_ATTR\_CHP\_NOISE\_COMPENSATION\_ENABLED attribute to RFMXNR\_VAL\_CHP\_NOISE\_COMPENSATION\_ENABLED\_TRUE, RFmx sets the Input Isolation Enabled attribute to Enabled and calibrates the instrument noise in the current state of the instrument. Next, RFmx resets the Input Isolation Enabled attribute and performs the CHP measurement including compensation for the noise contribution of the instrument. RFmx skips noise calibration in this mode if valid noise calibration data is already cached. When you set the RFMXNR\_ATTR\_CHP\_NOISE\_COMPENSATION\_ENABLED to RFMXNR\_VAL\_CHP\_NOISE\_COMPENSATION\_ENABLED\_FALSE, RFmx does not calibrate instrument noise and performs the CHP measurement without compensating for the noise contribution of the instrument. |

|||
| :- | :- |

# CHP Noise Calibration Averaging

# **RFMXNR\_ATTR\_CHP\_NOISE\_CALIBRATION\_AVERAGING\_AUTO**

|**Data Type:**|int32|
| :- | :- |
|**Access:**|read/write|
|**Functions:**|RFmxNR\_SetAttributeI32<br>RFmxNR\_GetAttributeI32|
|**Description:**|Specifies whether RFmx automatically computes the averaging count used for instrument noise calibration.<br><br>You do not need to use a selector string to configure or read this attribute for the default signal instance. Refer to the Selector Strings topic for information about the string syntax for named signals.<br><br>The default value is RFMXNR\_VAL\_CHP\_NOISE\_CALIBRATION\_AVERAGING\_AUTO\_TRUE.<br><br>Get Function: RFmxNR\_CHPGetNoiseCalibrationAveragingAuto<br>Set Function: RFmxNR\_CHPSetNoiseCalibrationAveragingAuto|
|**Values:**||

|RFMXNR\_VAL\_CHP\_NOISE\_CALIBRATION\_AVERAGING\_AUTO\_FALSE (0)|RFmx uses the averages that you set for RFMXNR\_ATTR\_CHP\_NOISE\_CALIBRATION\_AVERAGING\_COUNT attribute. |
| :- | :- |
|RFMXNR\_VAL\_CHP\_NOISE\_CALIBRATION\_AVERAGING\_AUTO\_TRUE (1)|RFmx uses a noise calibration averaging count of 32. |

|||
| :- | :- |

# **RFMXNR\_ATTR\_CHP\_NOISE\_CALIBRATION\_AVERAGING\_COUNT**

|**Data Type:**|int32|
| :- | :- |
|**Access:**|read/write|
|**Functions:**|RFmxNR\_SetAttributeI32<br>RFmxNR\_GetAttributeI32|
|**Description:**|Specifies the averaging count used for noise calibration when you set the RFMXNR\_ATTR\_CHP\_NOISE\_CALIBRATION\_AVERAGING\_AUTO attribute to RFMXNR\_VAL\_CHP\_NOISE\_CALIBRATION\_AVERAGING\_AUTO\_FALSE.<br><br>You do not need to use a selector string to configure or read this attribute for the default signal instance. Refer to the Selector Strings topic for information about the string syntax for named signals.<br><br>The default value is 32.<br><br>Get Function: RFmxNR\_CHPGetNoiseCalibrationAveragingCount<br>Set Function: RFmxNR\_CHPSetNoiseCalibrationAveragingCount|

# Noise Compensation

# **RFMXNR\_ATTR\_CHP\_NOISE\_COMPENSATION\_ENABLED**

|**Data Type:**|int32|
| :- | :- |
|**Access:**|read/write|
|**Functions:**|RFmxNR\_SetAttributeI32<br>RFmxNR\_GetAttributeI32|
|**Description:**|Specifies whether RFmx compensates for the instrument noise when performing the measurement. To compensate for instrument noise when performing a CHP measurement, set the RFMXNR\_ATTR\_CHP\_NOISE\_CALIBRATION\_MODE attribute to RFMXNR\_VAL\_CHP\_NOISE\_CALIBRATION\_MODE\_AUTO, or set the RFMXNR\_ATTR\_CHP\_NOISE\_CALIBRATION\_MODE attribute to RFMXNR\_VAL\_CHP\_NOISE\_CALIBRATION\_MODE\_MANUAL and the RFMXNR\_ATTR\_CHP\_MEASUREMENT\_MODE attribute to RFMXNR\_VAL\_CHP\_MEASUREMENT\_MODE\_MEASURE. <br><br>Refer to the measurement guidelines section in the Noise Compensation Algorithm topic for more information.<br><br>You do not need to use a selector string to configure or read this attribute for the default signal instance. Refer to the Selector Strings topic for information about the string syntax for named signals.<br><br>The default value is RFMXNR\_VAL\_CHP\_NOISE\_COMPENSATION\_ENABLED\_FALSE.<br><br>Get Function: RFmxNR\_CHPGetNoiseCompensationEnabled<br>Set Function: RFmxNR\_CHPSetNoiseCompensationEnabled|
|**Values:**||

|RFMXNR\_VAL\_CHP\_NOISE\_COMPENSATION\_ENABLED\_FALSE (0)|Indicates that noise compensation is disabled. |
| :- | :- |
|RFMXNR\_VAL\_CHP\_NOISE\_COMPENSATION\_ENABLED\_TRUE (1)|Indicates that noise compensation is enabled. |

|||
| :- | :- |

# **RFMXNR\_ATTR\_CHP\_NOISE\_COMPENSATION\_TYPE**

|**Data Type:**|int32|
| :- | :- |
|**Access:**|read/write|
|**Functions:**|RFmxNR\_SetAttributeI32<br>RFmxNR\_GetAttributeI32|
|**Description:**|Specifies the noise compensation type. <br><br>Refer to the measurement guidelines section in the Noise Compensation Algorithm topic for more information.<br><br>You do not need to use a selector string to configure or read this attribute for the default signal instance. Refer to the Selector Strings topic for information about the string syntax for named signals.<br><br>The default value is RFMXNR\_VAL\_CHP\_NOISE\_COMPENSATION\_TYPE\_ANALYZER\_AND\_TERMINATION.<br><br>Get Function: RFmxNR\_CHPGetNoiseCompensationType<br>Set Function: RFmxNR\_CHPSetNoiseCompensationType|
|**Values:**||

|RFMXNR\_VAL\_CHP\_NOISE\_COMPENSATION\_TYPE\_ANALYZER\_AND\_TERMINATION (0)|Compensates for noise contribution of the analyzer instrument and the 50-ohm termination. The measured power values are in excess of the thermal noise floor. |
| :- | :- |
|RFMXNR\_VAL\_CHP\_NOISE\_COMPENSATION\_TYPE\_ANALYZER\_ONLY (1)|Compensates only for analyzer noise only. |

|||
| :- | :- |

# CHP Averaging

# **RFMXNR\_ATTR\_CHP\_AVERAGING\_ENABLED**

|**Data Type:**|int32|
| :- | :- |
|**Access:**|read/write|
|**Functions:**|RFmxNR\_SetAttributeI32<br>RFmxNR\_GetAttributeI32|
|**Description:**|Specifies whether to enable averaging for the CHP measurement.<br><br>You do not need to use a selector string to configure or read this attribute for the default signal instance. Refer to the Selector Strings topic for information about the string syntax for named signals.<br><br>The default value is RFMXNR\_VAL\_CHP\_AVERAGING\_ENABLED\_FALSE.<br><br>Get Function: RFmxNR\_CHPGetAveragingEnabled<br>Set Function: RFmxNR\_CHPSetAveragingEnabled|
|**Values:**||

|RFMXNR\_VAL\_CHP\_AVERAGING\_ENABLED\_FALSE (0)|The measurement is performed on a single acquisition. |
| :- | :- |
|RFMXNR\_VAL\_CHP\_AVERAGING\_ENABLED\_TRUE (1)|The CHP measurement uses the value of the RFMXNR\_ATTR\_CHP\_AVERAGING\_COUNT attribute as the number of acquisitions over which the CHP measurement is averaged. |

|||
| :- | :- |

# **RFMXNR\_ATTR\_CHP\_AVERAGING\_COUNT**

|**Data Type:**|int32|
| :- | :- |
|**Access:**|read/write|
|**Functions:**|RFmxNR\_SetAttributeI32<br>RFmxNR\_GetAttributeI32|
|**Description:**|Specifies the number of acquisitions used for averaging when you set the RFMXNR\_ATTR\_CHP\_AVERAGING\_ENABLED attribute to RFMXNR\_VAL\_CHP\_AVERAGING\_ENABLED\_TRUE.<br><br>You do not need to use a selector string to configure or read this attribute for the default signal instance. Refer to the Selector Strings topic for information about the string syntax for named signals.<br><br>The default value is 10.<br><br>Get Function: RFmxNR\_CHPGetAveragingCount<br>Set Function: RFmxNR\_CHPSetAveragingCount|

# **RFMXNR\_ATTR\_CHP\_AVERAGING\_TYPE**

|**Data Type:**|int32|
| :- | :- |
|**Access:**|read/write|
|**Functions:**|RFmxNR\_SetAttributeI32<br>RFmxNR\_GetAttributeI32|
|**Description:**|Specifies the averaging type for averaging multiple spectrum acquisitions. The averaged spectrum is used for CHP measurement.<br><br>You do not need to use a selector string to configure or read this attribute for the default signal instance. Refer to the Selector Strings topic for information about the string syntax for named signals.<br><br>The default value is RFMXNR\_VAL\_CHP\_AVERAGING\_TYPE\_RMS.<br><br>Get Function: RFmxNR\_CHPGetAveragingType<br>Set Function: RFmxNR\_CHPSetAveragingType|
|**Values:**||

|RFMXNR\_VAL\_CHP\_AVERAGING\_TYPE\_RMS (0)|The power spectrum is linearly averaged. RMS averaging reduces signal fluctuations but not the noise floor. |
| :- | :- |
|RFMXNR\_VAL\_CHP\_AVERAGING\_TYPE\_LOG (1)|The power spectrum is averaged in a logarithmic scale. |
|RFMXNR\_VAL\_CHP\_AVERAGING\_TYPE\_SCALAR (2)|The square root of the power spectrum is averaged. |
|RFMXNR\_VAL\_CHP\_AVERAGING\_TYPE\_MAXIMUM (3)|The peak power in the spectrum at each frequency bin is retained from one acquisition to the next. |
|RFMXNR\_VAL\_CHP\_AVERAGING\_TYPE\_MINIMUM (4)|The lowest power in the spectrum at each frequency bin is retained from one acquisition to the next. |

|||
| :- | :- |

# **RFMXNR\_ATTR\_CHP\_MEASUREMENT\_MODE**

|**Data Type:**|int32|
| :- | :- |
|**Access:**|read/write|
|**Functions:**|RFmxNR\_SetAttributeI32<br>RFmxNR\_GetAttributeI32|
|**Description:**|Specifies whether the measurement calibrates the noise floor of analyzer or performs the CHP measurement. <br><br>Refer to the measurement guidelines section in the Noise Compensation Algorithm topic for more information.<br><br>You do not need to use a selector string to configure or read this attribute for the default signal instance. Refer to the Selector Strings topic for information about the string syntax for named signals.<br><br>The default value is RFMXNR\_VAL\_CHP\_MEASUREMENT\_MODE\_MEASURE.<br><br>Get Function: RFmxNR\_CHPGetMeasurementMode<br>Set Function: RFmxNR\_CHPSetMeasurementMode|
|**Values:**||

|RFMXNR\_VAL\_CHP\_MEASUREMENT\_MODE\_MEASURE (0)|Performs the CHP measurement on the acquired signal. |
| :- | :- |
|RFMXNR\_VAL\_CHP\_MEASUREMENT\_MODE\_CALIBRATE\_NOISE\_FLOOR (1)|Performs manual noise calibration of the signal analyzer for the CHP measurement. |

|||
| :- | :- |

# FFT

# **RFMXNR\_ATTR\_CHP\_FFT\_WINDOW**

|**Data Type:**|int32|
| :- | :- |
|**Access:**|read/write|
|**Functions:**|RFmxNR\_SetAttributeI32<br>RFmxNR\_GetAttributeI32|
|**Description:**|Specifies the FFT window type to be used to reduce spectral leakage.<br><br>You do not need to use a selector string to configure or read this attribute for the default signal instance. Refer to the Selector Strings topic for information about the string syntax for named signals.<br><br>The default value is RFMXNR\_VAL\_CHP\_FFT\_WINDOW\_FLAT\_TOP.<br><br>Get Function: RFmxNR\_CHPGetFFTWindow<br>Set Function: RFmxNR\_CHPSetFFTWindow|
|**Values:**||

|RFMXNR\_VAL\_CHP\_FFT\_WINDOW\_NONE (0)|No spectral leakage. |
| :- | :- |
|RFMXNR\_VAL\_CHP\_FFT\_WINDOW\_FLAT\_TOP (1)|Spectral leakage is reduced using flat top window type. |
|RFMXNR\_VAL\_CHP\_FFT\_WINDOW\_HANNING (2)|Spectral leakage is reduced using Hanning window type. |
|RFMXNR\_VAL\_CHP\_FFT\_WINDOW\_HAMMING (3)|Spectral leakage is reduced using Hamming window type. |
|RFMXNR\_VAL\_CHP\_FFT\_WINDOW\_GAUSSIAN (4)|Spectral leakage is reduced using Gaussian window type. |
|RFMXNR\_VAL\_CHP\_FFT\_WINDOW\_BLACKMAN (5)|Spectral leakage is reduced using Blackman window type. |
|RFMXNR\_VAL\_CHP\_FFT\_WINDOW\_BLACKMAN\_HARRIS (6)|Spectral leakage is reduced using Blackman-Harris window type. |
|RFMXNR\_VAL\_CHP\_FFT\_WINDOW\_KAISER\_BESSEL (7)|Spectral leakage is reduced using Kaiser-Bessel window type. |

|||
| :- | :- |

# **RFMXNR\_ATTR\_CHP\_AMPLITUDE\_CORRECTION\_TYPE**

|**Data Type:**|int32|
| :- | :- |
|**Access:**|read/write|
|**Functions:**|RFmxNR\_SetAttributeI32<br>RFmxNR\_GetAttributeI32|
|**Description:**|Specifies whether the amplitude of frequency bins in the spectrum used by the measurement is corrected for external attenuation at RF center frequency or corrected for external attenuation at individual frequency bins Use the RFmxInstr\_CfgExternalAttenuationTable function to configure the external attenuation table.<br><br>You do not need to use a selector string to configure or read this attribute for the default signal instance. Refer to the Selector Strings topic for information about the string syntax for named signals.<br><br>The default value is RFMXNR\_VAL\_CHP\_AMPLITUDE\_CORRECTION\_TYPE\_RF\_CENTER\_FREQUENCY.<br><br>Get Function: RFmxNR\_CHPGetAmplitudeCorrectionType<br>Set Function: RFmxNR\_CHPSetAmplitudeCorrectionType|
|**Values:**||

|RFMXNR\_VAL\_CHP\_AMPLITUDE\_CORRECTION\_TYPE\_RF\_CENTER\_FREQUENCY (0)|All frequency bins in the spectrum are compensated with a single external attenuation value that corresponds to the RF center frequency. |
| :- | :- |
|RFMXNR\_VAL\_CHP\_AMPLITUDE\_CORRECTION\_TYPE\_SPECTRUM\_FREQUENCY\_BIN (1)|Individual frequency bin in the spectrum is compensated with the external attenuation value corresponding to that frequency. |

|||
| :- | :- |

# **RFMXNR\_ATTR\_CHP\_ALL\_TRACES\_ENABLED**

|**Data Type:**|int32|
| :- | :- |
|**Access:**|read/write|
|**Functions:**|RFmxNR\_SetAttributeI32<br>RFmxNR\_GetAttributeI32|
|**Description:**|Specifies whether to enable the traces to be stored and retrieved after performing the CHP measurement.<br><br>You do not need to use a selector string to configure or read this attribute for the default signal instance. Refer to the Selector Strings topic for information about the string syntax for named signals.<br><br>The default value is RFMXNR\_VAL\_FALSE.<br><br>Get Function: RFmxNR\_CHPGetAllTracesEnabled<br>Set Function: RFmxNR\_CHPSetAllTracesEnabled|

# **RFMXNR\_ATTR\_CHP\_NUMBER\_OF\_ANALYSIS\_THREADS**

|**Data Type:**|int32|
| :- | :- |
|**Access:**|read/write|
|**Functions:**|RFmxNR\_SetAttributeI32<br>RFmxNR\_GetAttributeI32|
|**Description:**|Specifies the maximum number of threads used for parallelism for the CHP measurement. <br><br>The number of threads can range from 1 to the number of physical cores. The number of threads you set may not be used in calculations. The actual number of threads used depends on the problem size, system resources, data availability, and other considerations.<br><br>You do not need to use a selector string to configure or read this attribute for the default signal instance. Refer to the Selector Strings topic for information about the string syntax for named signals.<br><br>The default value is 1.<br><br>Get Function: RFmxNR\_CHPGetNumberOfAnalysisThreads<br>Set Function: RFmxNR\_CHPSetNumberOfAnalysisThreads|

# Results

# **RFMXNR\_ATTR\_CHP\_RESULTS\_TOTAL\_AGGREGATED\_POWER**

|**Data Type:**|float64|
| :- | :- |
|**Access:**|read only|
|**Functions:**|RFmxNR\_GetAttributeF64|
|**Description:**|Returns the total power of all the subblocks. This value is expressed in dBm. The power in each subblock is the sum of powers of all the frequency bins over the integration bandwidth of the subblocks. This value includes the power in the inter-carrier gaps within a subblock, but it does not include the power within the subblock gaps.<br><br>You do not need to use a selector string to read this attribute for the default signal instance. Refer to the Selector Strings topic for information about the string syntax for named signals.<br><br>Get Function: RFmxNR\_CHPGetResultsTotalAggregatedPower|

# **RFMXNR\_ATTR\_CHP\_RESULTS\_SUBBLOCK\_POWER**

|**Data Type:**|float64|
| :- | :- |
|**Access:**|read only|
|**Functions:**|RFmxNR\_GetAttributeF64|
|**Description:**|Returns the sum of powers of all the frequency bins over the integration bandwidth of the subblock. This includes the power in inter-carrier gaps within a subblock. This value is expressed in dBm.<br><br>Use 'subblock(n)' as the Selector Strings to read this result.<br><br>Get Function: RFmxNR\_CHPGetResultsSubblockPower|

# CHP Results Component Carrier

# **RFMXNR\_ATTR\_CHP\_RESULTS\_COMPONENT\_CARRIER\_ABSOLUTE\_POWER**

|**Data Type:**|float64|
| :- | :- |
|**Access:**|read only|
|**Functions:**|RFmxNR\_GetAttributeF64|
|**Description:**|Returns the power measured over the integration bandwidth of the component carrier. This value is expressed in dBm.<br><br>Use 'carrier(k)' or 'subblock(n)' or 'subblock(n)/carrier(k)' as the Selector Strings to read this result.<br><br>Get Function: RFmxNR\_CHPGetResultsComponentCarrierAbsolutePower|

# **RFMXNR\_ATTR\_CHP\_RESULTS\_COMPONENT\_CARRIER\_RELATIVE\_POWER**

|**Data Type:**|float64|
| :- | :- |
|**Access:**|read only|
|**Functions:**|RFmxNR\_GetAttributeF64|
|**Description:**|Returns the component carrier power relative to its subblock power. This value is expressed in dB.<br><br>Use 'carrier(k)' or 'subblock(n)' or 'subblock(n)/carrier(k)' as the Selector Strings to read this result.<br><br>Get Function: RFmxNR\_CHPGetResultsComponentCarrierRelativePower|


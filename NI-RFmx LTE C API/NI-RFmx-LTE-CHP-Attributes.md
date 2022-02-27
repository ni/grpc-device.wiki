# CHP Attributes
  - [**RFMXLTE\_ATTR\_CHP\_MEASUREMENT\_ENABLED**](#RFMXLTE_ATTR_CHP_MEASUREMENT_ENABLED)
  - [**RFMXLTE\_ATTR\_CHP\_INTEGRATION\_BANDWIDTH\_TYPE**](#RFMXLTE_ATTR_CHP_INTEGRATION_BANDWIDTH_TYPE)
  - [**RFMXLTE\_ATTR\_CHP\_SUBBLOCK\_INTEGRATION\_BANDWIDTH**](#RFMXLTE_ATTR_CHP_SUBBLOCK_INTEGRATION_BANDWIDTH)
  - [**Component Carrier**](#chp-cc)
    - [**RFMXLTE\_ATTR\_CHP\_COMPONENT\_CARRIER\_INTEGRATION\_BANDWIDTH**](#RFMXLTE_ATTR_CHP_COMPONENT_CARRIER_INTEGRATION_BANDWIDTH)
  - [**RBW Filter**](#chp-rbwfilter)
    - [**RFMXLTE\_ATTR\_CHP\_RBW\_FILTER\_AUTO\_BANDWIDTH**](#RFMXLTE_ATTR_CHP_RBW_FILTER_AUTO_BANDWIDTH)
    - [**RFMXLTE\_ATTR\_CHP\_RBW\_FILTER\_BANDWIDTH**](#RFMXLTE_ATTR_CHP_RBW_FILTER_BANDWIDTH)
    - [**RFMXLTE\_ATTR\_CHP\_RBW\_FILTER\_TYPE**](#RFMXLTE_ATTR_CHP_RBW_FILTER_TYPE)
  - [**Sweep Time**](#chp-tweep-time)
    - [**RFMXLTE\_ATTR\_CHP\_SWEEP\_TIME\_AUTO**](#RFMXLTE_ATTR_CHP_SWEEP_TIME_AUTO)
    - [**RFMXLTE\_ATTR\_CHP\_SWEEP\_TIME\_INTERVAL**](#RFMXLTE_ATTR_CHP_SWEEP_TIME_INTERVAL)
  - [**Noise Calibration**](#chp-noisecal)
    - [**RFMXLTE\_ATTR\_CHP\_NOISE\_CALIBRATION\_MODE**](#RFMXLTE_ATTR_CHP_NOISE_CALIBRATION_MODE)
    - [**Averaging**](#chp-noisecal-averaging)
      - [**RFMXLTE\_ATTR\_CHP\_NOISE\_CALIBRATION\_AVERAGING\_AUTO**](#RFMXLTE_ATTR_CHP_NOISE_CALIBRATION_AVERAGING_AUTO)
      - [**RFMXLTE\_ATTR\_CHP\_NOISE\_CALIBRATION\_AVERAGING\_COUNT**](#RFMXLTE_ATTR_CHP_NOISE_CALIBRATION_AVERAGING_COUNT)
  - [**Noise Compensation**](#chp-noisecomp)
    - [**RFMXLTE\_ATTR\_CHP\_NOISE\_COMPENSATION\_ENABLED**](#RFMXLTE_ATTR_CHP_NOISE_COMPENSATION_ENABLED)
    - [**RFMXLTE\_ATTR\_CHP\_NOISE\_COMPENSATION\_TYPE**](#RFMXLTE_ATTR_CHP_NOISE_COMPENSATION_TYPE)
  - [**Averaging**](#chp-averaging)
    - [**RFMXLTE\_ATTR\_CHP\_AVERAGING\_ENABLED**](#RFMXLTE_ATTR_CHP_AVERAGING_ENABLED)
    - [**RFMXLTE\_ATTR\_CHP\_AVERAGING\_COUNT**](#RFMXLTE_ATTR_CHP_AVERAGING_COUNT)
    - [**RFMXLTE\_ATTR\_CHP\_AVERAGING\_TYPE**](#RFMXLTE_ATTR_CHP_AVERAGING_TYPE)
  - [**RFMXLTE\_ATTR\_CHP\_MEASUREMENT\_MODE**](#RFMXLTE_ATTR_CHP_MEASUREMENT_MODE)
  - [**RFMXLTE\_ATTR\_CHP\_AMPLITUDE\_CORRECTION\_TYPE**](#RFMXLTE_ATTR_CHP_AMPLITUDE_CORRECTION_TYPE)
  - [**RFMXLTE\_ATTR\_CHP\_ALL\_TRACES\_ENABLED**](#RFMXLTE_ATTR_CHP_ALL_TRACES_ENABLED)
  - [**RFMXLTE\_ATTR\_CHP\_NUMBER\_OF\_ANALYSIS\_THREADS**](#RFMXLTE_ATTR_CHP_NUMBER_OF_ANALYSIS_THREADS)
  - [**Results**](#chp-results)
    - [**RFMXLTE\_ATTR\_CHP\_RESULTS\_TOTAL\_AGGREGATED\_POWER**](#RFMXLTE_ATTR_CHP_RESULTS_TOTAL_AGGREGATED_POWER)
    - [**RFMXLTE\_ATTR\_CHP\_RESULTS\_SUBBLOCK\_FREQUENCY**](#RFMXLTE_ATTR_CHP_RESULTS_SUBBLOCK_FREQUENCY)
    - [**RFMXLTE\_ATTR\_CHP\_RESULTS\_SUBBLOCK\_INTEGRATION\_BANDWIDTH**](#RFMXLTE_ATTR_CHP_RESULTS_SUBBLOCK_INTEGRATION_BANDWIDTH)
    - [**RFMXLTE\_ATTR\_CHP\_RESULTS\_SUBBLOCK\_POWER**](#RFMXLTE_ATTR_CHP_RESULTS_SUBBLOCK_POWER)
    - [**Component Carrier**](#chp-results-cc)
      - [**RFMXLTE\_ATTR\_CHP\_RESULTS\_COMPONENT\_CARRIER\_ABSOLUTE\_POWER**](#RFMXLTE_ATTR_CHP_RESULTS_COMPONENT_CARRIER_ABSOLUTE_POWER)
      - [**RFMXLTE\_ATTR\_CHP\_RESULTS\_COMPONENT\_CARRIER\_RELATIVE\_POWER**](#RFMXLTE_ATTR_CHP_RESULTS_COMPONENT_CARRIER_RELATIVE_POWER)
# **RFMXLTE\_ATTR\_CHP\_MEASUREMENT\_ENABLED**

|**Data Type:**|int32|
| :- | :- |
|**Access:**|read/write|
|**Functions:**|RFmxLTE\_SetAttributeI32<br>RFmxLTE\_GetAttributeI32|
|**Description:**|Specifies whether to enable the channel power measurement.<br><br>You do not need to use a selector string to configure or read this attribute for the default signal instance. Refer to the Selector Strings topic for information about the string syntax for named signals.<br><br>The default value is RFMXLTE\_VAL\_FALSE.<br><br>Get Function: RFmxLTE\_CHPGetMeasurementEnabled<br>Set Function: RFmxLTE\_CHPSetMeasurementEnabled|

# **RFMXLTE\_ATTR\_CHP\_INTEGRATION\_BANDWIDTH\_TYPE**

|**Data Type:**|int32|
| :- | :- |
|**Access:**|read/write|
|**Functions:**|RFmxLTE\_SetAttributeI32<br>RFmxLTE\_GetAttributeI32|
|**Description:**|Specifies the integration bandwidth (IBW) type used to measure the power of the acquired signal.<br><br>Integration bandwidth is the frequency interval over which the power in each frequency bin is added to measure the total power in that interval.<br><br>You do not need to use a selector string to configure or read this attribute for the default signal instance. Refer to the Selector Strings topic for information about the string syntax for named signals.<br><br>Refer to the LTE Channel Power topic for more information about CHP IBW types.<br><br>The default value is RFMXLTE\_VAL\_CHP\_INTEGRATION\_BANDWIDTH\_TYPE\_SIGNAL\_BANDWIDTH.<br><br>Get Function: RFmxLTE\_CHPGetIntegrationBandwidthType<br>Set Function: RFmxLTE\_CHPSetIntegrationBandwidthType|
|**Values:**||

|RFMXLTE\_VAL\_CHP\_INTEGRATION\_BANDWIDTH\_TYPE\_SIGNAL\_BANDWIDTH (0)|The IBW excludes the guard bands at the edges of the carrier or subblock. |
| :- | :- |
|RFMXLTE\_VAL\_CHP\_INTEGRATION\_BANDWIDTH\_TYPE\_CHANNEL\_BANDWIDTH (1)|The IBW includes the guard bands at the edges of the carrier or subblock. |

|||
| :- | :- |

# **RFMXLTE\_ATTR\_CHP\_SUBBLOCK\_INTEGRATION\_BANDWIDTH**

|**Data Type:**|float64|
| :- | :- |
|**Access:**|read only|
|**Functions:**|RFmxLTE\_GetAttributeF64|
|**Description:**|Specifies the integration bandwidth of a subblock. This value is expressed in Hz. Integration bandwidth is the span from the left edge of the leftmost carrier to the right edge of the rightmost carrier within the subblock.<br><br>Use 'subblock(n)' as the selector string to read this result.<br><br>The default value is 0.<br><br>Get Function: RFmxLTE\_CHPGetSubblockIntegrationBandwidth|

# CHP Cc

# **RFMXLTE\_ATTR\_CHP\_COMPONENT\_CARRIER\_INTEGRATION\_BANDWIDTH**

|**Data Type:**|float64|
| :- | :- |
|**Access:**|read only|
|**Functions:**|RFmxLTE\_GetAttributeF64|
|**Description:**|Specifies the integration bandwidth of a component carrier (CC). This value is expressed in Hz.<br><br>Use 'carrier(k)' or 'subblock(n)/carrier(k)' as the selector string to read this result.<br><br>The default value is 9 MHz.<br><br>Get Function: RFmxLTE\_CHPGetComponentCarrierIntegrationBandwidth|

# CHP Rbwfilter

# **RFMXLTE\_ATTR\_CHP\_RBW\_FILTER\_AUTO\_BANDWIDTH**

|**Data Type:**|int32|
| :- | :- |
|**Access:**|read/write|
|**Functions:**|RFmxLTE\_SetAttributeI32<br>RFmxLTE\_GetAttributeI32|
|**Description:**|Specifies whether the CHP measurement computes the RBW.<br><br>You do not need to use a selector string to configure or read this attribute for the default signal instance. Refer to the Selector Strings topic for information about the string syntax for named signals.<br><br>The default value is RFMXLTE\_VAL\_CHP\_RBW\_FILTER\_AUTO\_BANDWIDTH\_TRUE.<br><br>Get Function: RFmxLTE\_CHPGetRBWFilterAutoBandwidth<br>Set Function: RFmxLTE\_CHPSetRBWFilterAutoBandwidth|
|**Values:**||

|RFMXLTE\_VAL\_CHP\_RBW\_FILTER\_AUTO\_BANDWIDTH\_FALSE (0)|The measurement uses the RBW that you specify in the RFMXLTE\_ATTR\_CHP\_RBW\_FILTER\_BANDWIDTH attribute. |
| :- | :- |
|RFMXLTE\_VAL\_CHP\_RBW\_FILTER\_AUTO\_BANDWIDTH\_TRUE (1)|The measurement computes the RBW. |

|||
| :- | :- |

# **RFMXLTE\_ATTR\_CHP\_RBW\_FILTER\_BANDWIDTH**

|**Data Type:**|float64|
| :- | :- |
|**Access:**|read/write|
|**Functions:**|RFmxLTE\_SetAttributeF64<br>RFmxLTE\_GetAttributeF64|
|**Description:**|Specifies the bandwidth of the RBW filter, used to sweep the acquired signal, when you set the RFMXLTE\_ATTR\_CHP\_RBW\_FILTER\_AUTO\_BANDWIDTH attribute to RFMXLTE\_VAL\_CHP\_RBW\_FILTER\_AUTO\_BANDWIDTH\_FALSE. This value is expressed in Hz.<br><br>You do not need to use a selector string to configure or read this attribute for the default signal instance. Refer to the Selector Strings topic for information about the string syntax for named signals.<br><br>The default value is 30000.<br><br>Get Function: RFmxLTE\_CHPGetRBWFilterBandwidth<br>Set Function: RFmxLTE\_CHPSetRBWFilterBandwidth|

# **RFMXLTE\_ATTR\_CHP\_RBW\_FILTER\_TYPE**

|**Data Type:**|int32|
| :- | :- |
|**Access:**|read/write|
|**Functions:**|RFmxLTE\_SetAttributeI32<br>RFmxLTE\_GetAttributeI32|
|**Description:**|Specifies the shape of the digital RBW filter.<br><br>You do not need to use a selector string to configure or read this attribute for the default signal instance. Refer to the Selector Strings topic for information about the string syntax for named signals.<br><br>The default value is RFMXLTE\_VAL\_CHP\_RBW\_FILTER\_TYPE\_FFT\_BASED.<br><br>Get Function: RFmxLTE\_CHPGetRBWFilterType<br>Set Function: RFmxLTE\_CHPSetRBWFilterType|
|**Values:**||

|RFMXLTE\_VAL\_CHP\_RBW\_FILTER\_TYPE\_FFT\_BASED (0)|No RBW filtering is performed. |
| :- | :- |
|RFMXLTE\_VAL\_CHP\_RBW\_FILTER\_TYPE\_GAUSSIAN (1)|An RBW filter with a Gaussian response is applied. |
|RFMXLTE\_VAL\_CHP\_RBW\_FILTER\_TYPE\_FLAT (2)|An RBW filter with a flat response is applied. |

|||
| :- | :- |

# CHP Tweep Time

# **RFMXLTE\_ATTR\_CHP\_SWEEP\_TIME\_AUTO**

|**Data Type:**|int32|
| :- | :- |
|**Access:**|read/write|
|**Functions:**|RFmxLTE\_SetAttributeI32<br>RFmxLTE\_GetAttributeI32|
|**Description:**|Specifies whether the measurement computes the sweep time.<br><br>You do not need to use a selector string to configure or read this attribute for the default signal instance. Refer to the Selector Strings topic for information about the string syntax for named signals.<br><br>The default value is RFMXLTE\_VAL\_CHP\_SWEEP\_TIME\_AUTO\_TRUE.<br><br>Get Function: RFmxLTE\_CHPGetSweepTimeAuto<br>Set Function: RFmxLTE\_CHPSetSweepTimeAuto|
|**Values:**||

|RFMXLTE\_VAL\_CHP\_SWEEP\_TIME\_AUTO\_FALSE (0)|The measurement uses the sweep time that you specify in the RFMXLTE\_ATTR\_CHP\_SWEEP\_TIME\_INTERVAL attribute. |
| :- | :- |
|RFMXLTE\_VAL\_CHP\_SWEEP\_TIME\_AUTO\_TRUE (1)|The measurement uses a sweep time of 1 ms. |

|||
| :- | :- |

# **RFMXLTE\_ATTR\_CHP\_SWEEP\_TIME\_INTERVAL**

|**Data Type:**|float64|
| :- | :- |
|**Access:**|read/write|
|**Functions:**|RFmxLTE\_SetAttributeF64<br>RFmxLTE\_GetAttributeF64|
|**Description:**|Specifies the sweep time when you set the RFMXLTE\_ATTR\_CHP\_SWEEP\_TIME\_AUTO attribute to RFMXLTE\_VAL\_CHP\_SWEEP\_TIME\_AUTO\_FALSE. This value is expressed in seconds.<br><br>You do not need to use a selector string to configure or read this attribute for the default signal instance. Refer to the Selector Strings topic for information about the string syntax for named signals.<br><br>The default value is 1 ms.<br><br>Get Function: RFmxLTE\_CHPGetSweepTimeInterval<br>Set Function: RFmxLTE\_CHPSetSweepTimeInterval|

# CHP Noisecal

# **RFMXLTE\_ATTR\_CHP\_NOISE\_CALIBRATION\_MODE**

|**Data Type:**|int32|
| :- | :- |
|**Access:**|read/write|
|**Functions:**|RFmxLTE\_SetAttributeI32<br>RFmxLTE\_GetAttributeI32|
|**Description:**|Specifies whether the noise calibration and measurement is performed automatically by the measurement or initiated by you. Refer to the Noise Compensation Algorithm topic for more information.<br><br>You do not need to use a selector string to configure or read this attribute for the default signal instance. Refer to the Selector Strings topic for information about the string syntax for named signals.<br><br>The default value is Auto<br><br>Get Function: RFmxLTE\_CHPGetNoiseCalibrationMode<br>Set Function: RFmxLTE\_CHPSetNoiseCalibrationMode|
|**Values:**||

|RFMXLTE\_VAL\_CHP\_NOISE\_CALIBRATION\_MODE\_MANUAL (0)|When you set the RFMXLTE\_ATTR\_CHP\_MEASUREMENT\_MODE attribute to Noise Calibrate, you can initiate instrument noise calibration for CHP manually. When you set the RFMXLTE\_ATTR\_CHP\_MEASUREMENT\_MODE attribute to RFMXLTE\_VAL\_CHP\_MEASUREMENT\_MODE\_MEASURE, you can initiate the CHP measurement manually. |
| :- | :- |
|RFMXLTE\_VAL\_CHP\_NOISE\_CALIBRATION\_MODE\_AUTO (1)|When you set the RFMXLTE\_ATTR\_CHP\_NOISE\_COMPENSATION\_ENABLED attribute to RFMXLTE\_VAL\_CHP\_NOISE\_COMPENSATION\_ENABLED\_TRUE, the RFmx sets the Input Isolation Enabled attribute to Enabled and calibrates the instrument noise in the current state of the instrument.The RFmx then resets the Input Isolation Enabled attribute and performs the CHP measurement, including compensation for the noise contribution of the instrument. The RFmx skips noise calibration in this mode if valid noise calibration data is already cached. |

|||
| :- | :- |

# CHP Noisecal Averaging

# **RFMXLTE\_ATTR\_CHP\_NOISE\_CALIBRATION\_AVERAGING\_AUTO**

|**Data Type:**|int32|
| :- | :- |
|**Access:**|read/write|
|**Functions:**|RFmxLTE\_SetAttributeI32<br>RFmxLTE\_GetAttributeI32|
|**Description:**|Specifies whether RFmx automatically computes the averaging count used for instrument noise calibration.<br><br>You do not need to use a selector string to configure or read this attribute for the default signal instance. Refer to the Selector Strings topic for information about the string syntax for named signals.<br><br>The default value is RFMXLTE\_VAL\_CHP\_NOISE\_CALIBRATION\_AVERAGING\_AUTO\_TRUE.<br><br>Get Function: RFmxLTE\_CHPGetNoiseCalibrationAveragingAuto<br>Set Function: RFmxLTE\_CHPSetNoiseCalibrationAveragingAuto|
|**Values:**||

|RFMXLTE\_VAL\_CHP\_NOISE\_CALIBRATION\_AVERAGING\_AUTO\_FALSE (0)|The RFmx uses the averages that you set for the RFMXLTE\_ATTR\_CHP\_NOISE\_CALIBRATION\_AVERAGING\_COUNT attribute. |
| :- | :- |
|RFMXLTE\_VAL\_CHP\_NOISE\_CALIBRATION\_AVERAGING\_AUTO\_TRUE (1)|The RFmx uses a noise calibration averaging count of 32. |

|||
| :- | :- |

# **RFMXLTE\_ATTR\_CHP\_NOISE\_CALIBRATION\_AVERAGING\_COUNT**

|**Data Type:**|int32|
| :- | :- |
|**Access:**|read/write|
|**Functions:**|RFmxLTE\_SetAttributeI32<br>RFmxLTE\_GetAttributeI32|
|**Description:**|Specifies the averaging count used for noise calibration when you set the RFMXLTE\_ATTR\_CHP\_NOISE\_CALIBRATION\_AVERAGING\_AUTO attribute to RFMXLTE\_VAL\_CHP\_NOISE\_CALIBRATION\_AVERAGING\_AUTO\_FALSE.<br><br>You do not need to use a selector string to configure or read this attribute for the default signal instance. Refer to the Selector Strings topic for information about the string syntax for named signals.<br><br>The default value is 32.<br><br>Get Function: RFmxLTE\_CHPGetNoiseCalibrationAveragingCount<br>Set Function: RFmxLTE\_CHPSetNoiseCalibrationAveragingCount|

# CHP Noisecomp

# **RFMXLTE\_ATTR\_CHP\_NOISE\_COMPENSATION\_ENABLED**

|**Data Type:**|int32|
| :- | :- |
|**Access:**|read/write|
|**Functions:**|RFmxLTE\_SetAttributeI32<br>RFmxLTE\_GetAttributeI32|
|**Description:**|Specifies whether RFmx compensates for the instrument noise when performing the measurement. To compensate for instrument noise when performing a CHP measurement, set the RFMXLTE\_ATTR\_CHP\_NOISE\_CALIBRATION\_MODE attribute to RFMXLTE\_VAL\_CHP\_NOISE\_CALIBRATION\_MODE\_AUTO, or set the RFMXLTE\_ATTR\_CHP\_NOISE\_CALIBRATION\_MODE attribute to RFMXLTE\_VAL\_CHP\_NOISE\_CALIBRATION\_MODE\_MANUAL and the RFMXLTE\_ATTR\_CHP\_MEASUREMENT\_MODE attribute to RFMXLTE\_VAL\_CHP\_MEASUREMENT\_MODE\_MEASURE. Refer to the Noise Compensation Algorithm topic for more information.<br><br>You do not need to use a selector string to configure or read this attribute for the default signal instance. Refer to the Selector Strings topic for information about the string syntax for named signals.<br><br>The default value is RFMXLTE\_VAL\_CHP\_NOISE\_COMPENSATION\_ENABLED\_FALSE.<br><br>Get Function: RFmxLTE\_CHPGetNoiseCompensationEnabled<br>Set Function: RFmxLTE\_CHPSetNoiseCompensationEnabled|
|**Values:**||

|RFMXLTE\_VAL\_CHP\_NOISE\_COMPENSATION\_ENABLED\_FALSE (0)|Disables noise compensation. |
| :- | :- |
|RFMXLTE\_VAL\_CHP\_NOISE\_COMPENSATION\_ENABLED\_TRUE (1)|Enables noise compensation. |

|||
| :- | :- |

# **RFMXLTE\_ATTR\_CHP\_NOISE\_COMPENSATION\_TYPE**

|**Data Type:**|int32|
| :- | :- |
|**Access:**|read/write|
|**Functions:**|RFmxLTE\_SetAttributeI32<br>RFmxLTE\_GetAttributeI32|
|**Description:**|Specifies the noise compensation type. Refer to the Noise Compensation Algorithm topic for more information.<br><br>You do not need to use a selector string to configure or read this attribute for the default signal instance. Refer to the Selector Strings topic for information about the string syntax for named signals.<br><br>The default value is RFMXLTE\_VAL\_CHP\_NOISE\_COMPENSATION\_TYPE\_ANALYZER\_AND\_TERMINATION.<br><br>Get Function: RFmxLTE\_CHPGetNoiseCompensationType<br>Set Function: RFmxLTE\_CHPSetNoiseCompensationType|
|**Values:**||

|RFMXLTE\_VAL\_CHP\_NOISE\_COMPENSATION\_TYPE\_ANALYZER\_AND\_TERMINATION (0)|Compensates for noise from the analyzer and the 50 ohm termination. The measured power values are in excess of the thermal noise floor. |
| :- | :- |
|RFMXLTE\_VAL\_CHP\_NOISE\_COMPENSATION\_TYPE\_ANALYZER\_ONLY (1)|Compensates only for analyzer noise. |

|||
| :- | :- |

# CHP Averaging

# **RFMXLTE\_ATTR\_CHP\_AVERAGING\_ENABLED**

|**Data Type:**|int32|
| :- | :- |
|**Access:**|read/write|
|**Functions:**|RFmxLTE\_SetAttributeI32<br>RFmxLTE\_GetAttributeI32|
|**Description:**|Specifies whether to enable averaging for the CHP measurement.<br><br>You do not need to use a selector string to configure or read this attribute for the default signal instance. Refer to the Selector Strings topic for information about the string syntax for named signals.<br><br>The default value is RFMXLTE\_VAL\_CHP\_AVERAGING\_ENABLED\_FALSE.<br><br>Get Function: RFmxLTE\_CHPGetAveragingEnabled<br>Set Function: RFmxLTE\_CHPSetAveragingEnabled|
|**Values:**||

|RFMXLTE\_VAL\_CHP\_AVERAGING\_ENABLED\_FALSE (0)|The measurement is performed on a single acquisition. |
| :- | :- |
|RFMXLTE\_VAL\_CHP\_AVERAGING\_ENABLED\_TRUE (1)|The CHP measurement uses the value of the RFMXLTE\_ATTR\_CHP\_AVERAGING\_COUNT attribute as the number of acquisitions over which the CHP measurement is averaged. |

|||
| :- | :- |

# **RFMXLTE\_ATTR\_CHP\_AVERAGING\_COUNT**

|**Data Type:**|int32|
| :- | :- |
|**Access:**|read/write|
|**Functions:**|RFmxLTE\_SetAttributeI32<br>RFmxLTE\_GetAttributeI32|
|**Description:**|Specifies the number of acquisitions used for averaging when you set the RFMXLTE\_ATTR\_CHP\_AVERAGING\_ENABLED attribute to RFMXLTE\_VAL\_CHP\_AVERAGING\_ENABLED\_TRUE.<br><br>You do not need to use a selector string to configure or read this attribute for the default signal instance. Refer to the Selector Strings topic for information about the string syntax for named signals.<br><br>The default value is 10.<br><br>Get Function: RFmxLTE\_CHPGetAveragingCount<br>Set Function: RFmxLTE\_CHPSetAveragingCount|

# **RFMXLTE\_ATTR\_CHP\_AVERAGING\_TYPE**

|**Data Type:**|int32|
| :- | :- |
|**Access:**|read/write|
|**Functions:**|RFmxLTE\_SetAttributeI32<br>RFmxLTE\_GetAttributeI32|
|**Description:**|Specifies the averaging type for averaging multiple spectrum acquisitions. The averaged spectrum is used for CHP measurement.<br><br>You do not need to use a selector string to configure or read this attribute for the default signal instance. Refer to the Selector Strings topic for information about the string syntax for named signals.<br><br>The default value is RFMXLTE\_VAL\_CHP\_AVERAGING\_TYPE\_RMS.<br><br>Get Function: RFmxLTE\_CHPGetAveragingType<br>Set Function: RFmxLTE\_CHPSetAveragingType|
|**Values:**||

|RFMXLTE\_VAL\_CHP\_AVERAGING\_TYPE\_RMS (0)|The power spectrum is linearly averaged. RMS averaging reduces signal fluctuations but not the noise floor. |
| :- | :- |
|RFMXLTE\_VAL\_CHP\_AVERAGING\_TYPE\_LOG (1)|The power spectrum is averaged in a logarithmic scale. |
|RFMXLTE\_VAL\_CHP\_AVERAGING\_TYPE\_SCALAR (2)|The square root of the power spectrum is averaged. |
|RFMXLTE\_VAL\_CHP\_AVERAGING\_TYPE\_MAXIMUM (3)|The peak power in the spectrum at each frequency bin is retained from one acquisition to the next. |
|RFMXLTE\_VAL\_CHP\_AVERAGING\_TYPE\_MINIMUM (4)|The lowest power in the spectrum at each frequency bin is retained from one acquisition to the next. |

|||
| :- | :- |

# **RFMXLTE\_ATTR\_CHP\_MEASUREMENT\_MODE**

|**Data Type:**|int32|
| :- | :- |
|**Access:**|read/write|
|**Functions:**|RFmxLTE\_SetAttributeI32<br>RFmxLTE\_GetAttributeI32|
|**Description:**|Specifies whether the measurement calibrates the noise floor of analyzer or performs the CHP measurement. Refer to the Noise Compensation Algorithm topic for more information.<br><br>You do not need to use a selector string to configure or read this attribute for the default signal instance. Refer to the Selector Strings topic for information about the string syntax for named signals.<br><br>The default value is RFMXLTE\_VAL\_CHP\_MEASUREMENT\_MODE\_MEASURE.<br><br>Get Function: RFmxLTE\_CHPGetMeasurementMode<br>Set Function: RFmxLTE\_CHPSetMeasurementMode|
|**Values:**||

|RFMXLTE\_VAL\_CHP\_MEASUREMENT\_MODE\_MEASURE (0)|CHP measurement is performed on the acquired signal. |
| :- | :- |
|RFMXLTE\_VAL\_CHP\_MEASUREMENT\_MODE\_CALIBRATE\_NOISE\_FLOOR (1)|Manual noise calibration of the signal analyzer is performed for the CHP measurement. |

|||
| :- | :- |

# **RFMXLTE\_ATTR\_CHP\_AMPLITUDE\_CORRECTION\_TYPE**

|**Data Type:**|int32|
| :- | :- |
|**Access:**|read/write|
|**Functions:**|RFmxLTE\_SetAttributeI32<br>RFmxLTE\_GetAttributeI32|
|**Description:**|Specifies whether the amplitude of the frequency bins, used in measurements, is corrected for external attenuation at the RF center frequency, or at the individual frequency bins. Use the RFmxInstr\_CfgExternalAttenuationTable function to configure the external attenuation table.<br><br>You do not need to use a selector string to configure or read this attribute for the default signal instance. Refer to the Selector Strings topic for information about the string syntax for named signals.<br><br>The default value is RFMXLTE\_VAL\_CHP\_AMPLITUDE\_CORRECTION\_TYPE\_RF\_CENTER\_FREQUENCY.<br><br>Get Function: RFmxLTE\_CHPGetAmplitudeCorrectionType<br>Set Function: RFmxLTE\_CHPSetAmplitudeCorrectionType|
|**Values:**||

|RFMXLTE\_VAL\_CHP\_AMPLITUDE\_CORRECTION\_TYPE\_RF\_CENTER\_FREQUENCY (0)|All the frequency bins in the spectrum are compensated with a single external attenuation value that corresponds to the RF center frequency. |
| :- | :- |
|RFMXLTE\_VAL\_CHP\_AMPLITUDE\_CORRECTION\_TYPE\_SPECTRUM\_FREQUENCY\_BIN (1)|An individual frequency bin in the spectrum is compensated with the external attenuation value corresponding to that frequency. |

|||
| :- | :- |

# **RFMXLTE\_ATTR\_CHP\_ALL\_TRACES\_ENABLED**

|**Data Type:**|int32|
| :- | :- |
|**Access:**|read/write|
|**Functions:**|RFmxLTE\_SetAttributeI32<br>RFmxLTE\_GetAttributeI32|
|**Description:**|Specifies whether to enable the traces to be stored and retrieved after performing the CHP measurement.<br><br>You do not need to use a selector string to configure or read this attribute for the default signal instance. Refer to the Selector Strings topic for information about the string syntax for named signals.<br><br>The default value is RFMXLTE\_VAL\_FALSE.<br><br>Get Function: RFmxLTE\_CHPGetAllTracesEnabled<br>Set Function: RFmxLTE\_CHPSetAllTracesEnabled|

# **RFMXLTE\_ATTR\_CHP\_NUMBER\_OF\_ANALYSIS\_THREADS**

|**Data Type:**|int32|
| :- | :- |
|**Access:**|read/write|
|**Functions:**|RFmxLTE\_SetAttributeI32<br>RFmxLTE\_GetAttributeI32|
|**Description:**|Specifies the maximum number of threads used for parallelism for the CHP measurement. <br><br>The number of threads can range from 1 to the number of physical cores. The number of threads you set may not be used in calculations. The actual number of threads used depends on the problem size, system resources, data availability, and other considerations.<br><br>You do not need to use a selector string to configure or read this attribute for the default signal instance. Refer to the Selector Strings topic for information about the string syntax for named signals.<br><br>The default value is 1.<br><br>Get Function: RFmxLTE\_CHPGetNumberOfAnalysisThreads<br>Set Function: RFmxLTE\_CHPSetNumberOfAnalysisThreads|

# CHP Results

# **RFMXLTE\_ATTR\_CHP\_RESULTS\_TOTAL\_AGGREGATED\_POWER**

|**Data Type:**|float64|
| :- | :- |
|**Access:**|read only|
|**Functions:**|RFmxLTE\_GetAttributeF64|
|**Description:**|Returns the total power of all the subblocks. This value is expressed in dBm. The power in each subblock is the sum of powers of all the frequency bins over the integration bandwidth of the subblocks. This value includes the power in the inter-carrier gaps within a subblock, but it does not include the power within the subblock gaps.<br><br>You do not need to use a selector string to read this attribute for the default signal instance. Refer to the Selector Strings topic for information about the string syntax for named signals.<br><br>Get Function: RFmxLTE\_CHPGetResultsTotalAggregatedPower|

# **RFMXLTE\_ATTR\_CHP\_RESULTS\_SUBBLOCK\_FREQUENCY**

|**Data Type:**|float64|
| :- | :- |
|**Access:**|read only|
|**Functions:**|RFmxLTE\_GetAttributeF64|
|**Description:**|Returns the absolute center frequency of the subblock. This value is the center of the subblock integration bandwidth. Integration bandwidth is the span from left edge of the leftmost carrier to the right edge of the rightmost carrier within the subblock. This value is expressed in Hz.<br><br>Use 'subblock(n)' as the selector string to read this result.<br><br><br><br>Get Function: RFmxLTE\_CHPGetResultsSubblockFrequency|

# **RFMXLTE\_ATTR\_CHP\_RESULTS\_SUBBLOCK\_INTEGRATION\_BANDWIDTH**

|**Data Type:**|float64|
| :- | :- |
|**Access:**|read only|
|**Functions:**|RFmxLTE\_GetAttributeF64|
|**Description:**|Returns the integration bandwidth used in calculating the power of the subblock. Integration bandwidth is the span from left edge of the leftmost carrier to the right edge of the rightmost carrier within the subblock. This value is expressed in Hz.<br><br>Use 'subblock(n)' as the selector string to read this result.<br><br><br><br>Get Function: RFmxLTE\_CHPGetResultsSubblockIntegrationBandwidth|

# **RFMXLTE\_ATTR\_CHP\_RESULTS\_SUBBLOCK\_POWER**

|**Data Type:**|float64|
| :- | :- |
|**Access:**|read only|
|**Functions:**|RFmxLTE\_GetAttributeF64|
|**Description:**|Returns the sum of total power of all the frequency bins over the integration bandwidth of the subblock. This value includes the power in inter-carrier gaps within a subblock. This value is expressed in dBm.<br><br>Use 'subblock(n)' as the selector string to read this result.<br><br><br><br>Get Function: RFmxLTE\_CHPGetResultsSubblockPower|

# CHP Results Cc

# **RFMXLTE\_ATTR\_CHP\_RESULTS\_COMPONENT\_CARRIER\_ABSOLUTE\_POWER**

|**Data Type:**|float64|
| :- | :- |
|**Access:**|read only|
|**Functions:**|RFmxLTE\_GetAttributeF64|
|**Description:**|Returns the power measured over the integration bandwidth of the component carrier. This value is expressed in dBm.<br><br>Use 'carrier(k)' or 'subblock(n)/carrier(k)' as the selector string to read this result.<br><br><br><br>Get Function: RFmxLTE\_CHPGetResultsComponentCarrierAbsolutePower|

# **RFMXLTE\_ATTR\_CHP\_RESULTS\_COMPONENT\_CARRIER\_RELATIVE\_POWER**

|**Data Type:**|float64|
| :- | :- |
|**Access:**|read only|
|**Functions:**|RFmxLTE\_GetAttributeF64|
|**Description:**|Returns the component carrier power relative to its subblock power. This value is expressed in dB.<br><br>Use 'carrier(k)' or 'subblock(n)/carrier(k)' as the selector string to read this result.<br><br><br><br>Get Function: RFmxLTE\_CHPGetResultsComponentCarrierRelativePower|


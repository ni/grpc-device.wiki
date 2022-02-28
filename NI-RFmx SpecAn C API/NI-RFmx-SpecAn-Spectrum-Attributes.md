# Spectrum Attributes
  - [**RFMXSPECAN\_ATTR\_SPECTRUM\_MEASUREMENT\_ENABLED**](#RFMXSPECAN_ATTR_SPECTRUM_MEASUREMENT_ENABLED)
  - [**RFMXSPECAN\_ATTR\_SPECTRUM\_SPAN**](#RFMXSPECAN_ATTR_SPECTRUM_SPAN)
  - [**RFMXSPECAN\_ATTR\_SPECTRUM\_POWER\_UNITS**](#RFMXSPECAN_ATTR_SPECTRUM_POWER_UNITS)
  - [**RBW Filter**](#spectrum-rbw-filter)
    - [**RFMXSPECAN\_ATTR\_SPECTRUM\_RBW\_FILTER\_AUTO\_BANDWIDTH**](#RFMXSPECAN_ATTR_SPECTRUM_RBW_FILTER_AUTO_BANDWIDTH)
    - [**RFMXSPECAN\_ATTR\_SPECTRUM\_RBW\_FILTER\_BANDWIDTH**](#RFMXSPECAN_ATTR_SPECTRUM_RBW_FILTER_BANDWIDTH)
    - [**RFMXSPECAN\_ATTR\_SPECTRUM\_RBW\_FILTER\_TYPE**](#RFMXSPECAN_ATTR_SPECTRUM_RBW_FILTER_TYPE)
    - [**RFMXSPECAN\_ATTR\_SPECTRUM\_RBW\_FILTER\_BANDWIDTH\_DEFINITION**](#RFMXSPECAN_ATTR_SPECTRUM_RBW_FILTER_BANDWIDTH_DEFINITION)
  - [**VBW Filter**](#spectrum-vbw-filter)
    - [**RFMXSPECAN\_ATTR\_SPECTRUM\_VBW\_FILTER\_AUTO\_BANDWIDTH**](#RFMXSPECAN_ATTR_SPECTRUM_VBW_FILTER_AUTO_BANDWIDTH)
    - [**RFMXSPECAN\_ATTR\_SPECTRUM\_VBW\_FILTER\_BANDWIDTH**](#RFMXSPECAN_ATTR_SPECTRUM_VBW_FILTER_BANDWIDTH)
    - [**RFMXSPECAN\_ATTR\_SPECTRUM\_VBW\_FILTER\_VBW\_TO\_RBW\_RATIO**](#RFMXSPECAN_ATTR_SPECTRUM_VBW_FILTER_VBW_TO_RBW_RATIO)
  - [**Sweep Time**](#spectrum-sweep-time)
    - [**RFMXSPECAN\_ATTR\_SPECTRUM\_SWEEP\_TIME\_AUTO**](#RFMXSPECAN_ATTR_SPECTRUM_SWEEP_TIME_AUTO)
    - [**RFMXSPECAN\_ATTR\_SPECTRUM\_SWEEP\_TIME\_INTERVAL**](#RFMXSPECAN_ATTR_SPECTRUM_SWEEP_TIME_INTERVAL)
  - [**Detector**](#spectrum-detector)
    - [**RFMXSPECAN\_ATTR\_SPECTRUM\_DETECTOR\_TYPE**](#RFMXSPECAN_ATTR_SPECTRUM_DETECTOR_TYPE)
    - [**RFMXSPECAN\_ATTR\_SPECTRUM\_DETECTOR\_POINTS**](#RFMXSPECAN_ATTR_SPECTRUM_DETECTOR_POINTS)
  - [**Noise Calibration**](#spectrum-noise-calibration)
    - [**RFMXSPECAN\_ATTR\_SPECTRUM\_NOISE\_CALIBRATION\_MODE**](#RFMXSPECAN_ATTR_SPECTRUM_NOISE_CALIBRATION_MODE)
    - [**RFMXSPECAN\_ATTR\_SPECTRUM\_NOISE\_CALIBRATION\_AVERAGING\_AUTO**](#RFMXSPECAN_ATTR_SPECTRUM_NOISE_CALIBRATION_AVERAGING_AUTO)
    - [**RFMXSPECAN\_ATTR\_SPECTRUM\_NOISE\_CALIBRATION\_AVERAGING\_COUNT**](#RFMXSPECAN_ATTR_SPECTRUM_NOISE_CALIBRATION_AVERAGING_COUNT)
  - [**Noise Compensation**](#spectrum-noise-compensation)
    - [**RFMXSPECAN\_ATTR\_SPECTRUM\_NOISE\_COMPENSATION\_ENABLED**](#RFMXSPECAN_ATTR_SPECTRUM_NOISE_COMPENSATION_ENABLED)
    - [**RFMXSPECAN\_ATTR\_SPECTRUM\_NOISE\_COMPENSATION\_TYPE**](#RFMXSPECAN_ATTR_SPECTRUM_NOISE_COMPENSATION_TYPE)
  - [**Averaging**](#spectrum-averaging)
    - [**RFMXSPECAN\_ATTR\_SPECTRUM\_AVERAGING\_ENABLED**](#RFMXSPECAN_ATTR_SPECTRUM_AVERAGING_ENABLED)
    - [**RFMXSPECAN\_ATTR\_SPECTRUM\_AVERAGING\_COUNT**](#RFMXSPECAN_ATTR_SPECTRUM_AVERAGING_COUNT)
    - [**RFMXSPECAN\_ATTR\_SPECTRUM\_AVERAGING\_TYPE**](#RFMXSPECAN_ATTR_SPECTRUM_AVERAGING_TYPE)
  - [**RFMXSPECAN\_ATTR\_SPECTRUM\_MEASUREMENT\_MODE**](#RFMXSPECAN_ATTR_SPECTRUM_MEASUREMENT_MODE)
  - [**FFT**](#spectrum-fft)
    - [**RFMXSPECAN\_ATTR\_SPECTRUM\_FFT\_WINDOW**](#RFMXSPECAN_ATTR_SPECTRUM_FFT_WINDOW)
    - [**RFMXSPECAN\_ATTR\_SPECTRUM\_FFT\_PADDING**](#RFMXSPECAN_ATTR_SPECTRUM_FFT_PADDING)
  - [**RFMXSPECAN\_ATTR\_SPECTRUM\_AMPLITUDE\_CORRECTION\_TYPE**](#RFMXSPECAN_ATTR_SPECTRUM_AMPLITUDE_CORRECTION_TYPE)
  - [**RFMXSPECAN\_ATTR\_SPECTRUM\_NUMBER\_OF\_ANALYSIS\_THREADS**](#RFMXSPECAN_ATTR_SPECTRUM_NUMBER_OF_ANALYSIS_THREADS)
  - [**Results**](#spectrum-results)
    - [**RFMXSPECAN\_ATTR\_SPECTRUM\_RESULTS\_PEAK\_AMPLITUDE**](#RFMXSPECAN_ATTR_SPECTRUM_RESULTS_PEAK_AMPLITUDE)
    - [**RFMXSPECAN\_ATTR\_SPECTRUM\_RESULTS\_PEAK\_FREQUENCY**](#RFMXSPECAN_ATTR_SPECTRUM_RESULTS_PEAK_FREQUENCY)
    - [**RFMXSPECAN\_ATTR\_SPECTRUM\_RESULTS\_FREQUENCY\_RESOLUTION**](#RFMXSPECAN_ATTR_SPECTRUM_RESULTS_FREQUENCY_RESOLUTION)
# **RFMXSPECAN\_ATTR\_SPECTRUM\_MEASUREMENT\_ENABLED**

|**Data Type:**|int32|
| :- | :- |
|**Access:**|read/write|
|**Functions:**|RFmxSpecAn\_SetAttributeI32<br>RFmxSpecAn\_GetAttributeI32|
|**Description:**|Specifies whether to enable the spectrum measurement.<br><br>You do not need to use a selector string to configure or read this attribute for the default signal instance. Refer to the Selector Strings topic for information about the string syntax for named signals.<br><br>The default value is RFMXSPECAN\_VAL\_FALSE.<br><br>Get Function: RFmxSpecAn\_SpectrumGetMeasurementEnabled<br>Set Function: RFmxSpecAn\_SpectrumSetMeasurementEnabled|

# **RFMXSPECAN\_ATTR\_SPECTRUM\_SPAN**

|**Data Type:**|float64|
| :- | :- |
|**Access:**|read/write|
|**Functions:**|RFmxSpecAn\_SetAttributeF64<br>RFmxSpecAn\_GetAttributeF64|
|**Description:**|Specifies the frequency range around the center frequency, to acquire for the measurement. This value is expressed in Hz.<br><br>You do not need to use a selector string to configure or read this attribute for the default signal instance. Refer to the Selector Strings topic for information about the string syntax for named signals.<br><br>The default value is 1 MHz.<br><br>Get Function: RFmxSpecAn\_SpectrumGetSpan<br>Set Function: RFmxSpecAn\_SpectrumSetSpan|

# **RFMXSPECAN\_ATTR\_SPECTRUM\_POWER\_UNITS**

|**Data Type:**|int32|
| :- | :- |
|**Access:**|read/write|
|**Functions:**|RFmxSpecAn\_SetAttributeI32<br>RFmxSpecAn\_GetAttributeI32|
|**Description:**|Specifies the units for the absolute power.<br><br>You do not need to use a selector string to configure or read this attribute for the default signal instance. Refer to the Selector Strings topic for information about the string syntax for named signals.<br><br>The default value is RFMXSPECAN\_VAL\_SPECTRUM\_POWER\_UNITS\_DBM\_PER\_HZ.<br><br>Get Function: RFmxSpecAn\_SpectrumGetPowerUnits<br>Set Function: RFmxSpecAn\_SpectrumSetPowerUnits|
|**Values:**||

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

|||
| :- | :- |

# Spectrum RBW Filter

# **RFMXSPECAN\_ATTR\_SPECTRUM\_RBW\_FILTER\_AUTO\_BANDWIDTH**

|**Data Type:**|int32|
| :- | :- |
|**Access:**|read/write|
|**Functions:**|RFmxSpecAn\_SetAttributeI32<br>RFmxSpecAn\_GetAttributeI32|
|**Description:**|Specifies whether the measurement computes the resolution bandwidth (RBW).<br><br>You do not need to use a selector string to configure or read this attribute for the default signal instance. Refer to the Selector Strings topic for information about the string syntax for named signals.<br><br>The default value is RFMXSPECAN\_VAL\_SPECTRUM\_RBW\_AUTO\_TRUE.<br><br>Get Function: RFmxSpecAn\_SpectrumGetRBWFilterAutoBandwidth<br>Set Function: RFmxSpecAn\_SpectrumSetRBWFilterAutoBandwidth|
|**Values:**||

|RFMXSPECAN\_VAL\_SPECTRUM\_RBW\_AUTO\_FALSE (0)|The measurement uses the RBW that you specify in the RFMXSPECAN\_ATTR\_SPECTRUM\_RBW\_FILTER\_BANDWIDTH attribute. |
| :- | :- |
|RFMXSPECAN\_VAL\_SPECTRUM\_RBW\_AUTO\_TRUE (1)|The measurement computes the RBW. |

|||
| :- | :- |

# **RFMXSPECAN\_ATTR\_SPECTRUM\_RBW\_FILTER\_BANDWIDTH**

|**Data Type:**|float64|
| :- | :- |
|**Access:**|read/write|
|**Functions:**|RFmxSpecAn\_SetAttributeF64<br>RFmxSpecAn\_GetAttributeF64|
|**Description:**|Specifies the bandwidth of the resolution bandwidth (RBW) filter used to sweep the acquired signal, when you set the RFMXSPECAN\_ATTR\_SPECTRUM\_RBW\_FILTER\_AUTO\_BANDWIDTH attribute to RFMXSPECAN\_VAL\_SPECTRUM\_RBW\_AUTO\_FALSE. This value is expressed in Hz.<br><br>You do not need to use a selector string to configure or read this attribute for the default signal instance. Refer to the Selector Strings topic for information about the string syntax for named signals.<br><br>The default value is 10 kHz.<br><br>Get Function: RFmxSpecAn\_SpectrumGetRBWFilterBandwidth<br>Set Function: RFmxSpecAn\_SpectrumSetRBWFilterBandwidth|

# **RFMXSPECAN\_ATTR\_SPECTRUM\_RBW\_FILTER\_TYPE**

|**Data Type:**|int32|
| :- | :- |
|**Access:**|read/write|
|**Functions:**|RFmxSpecAn\_SetAttributeI32<br>RFmxSpecAn\_GetAttributeI32|
|**Description:**|Specifies the shape of the digital resolution bandwidth (RBW) filter.<br><br>You do not need to use a selector string to configure or read this attribute for the default signal instance. Refer to the Selector Strings topic for information about the string syntax for named signals.<br><br>The default value is RFMXSPECAN\_VAL\_SPECTRUM\_RBW\_FILTER\_TYPE\_GAUSSIAN.<br><br>Get Function: RFmxSpecAn\_SpectrumGetRBWFilterType<br>Set Function: RFmxSpecAn\_SpectrumSetRBWFilterType|
|**Values:**||

|RFMXSPECAN\_VAL\_SPECTRUM\_RBW\_FILTER\_TYPE\_FFT\_BASED (0)|No RBW filtering is performed. |
| :- | :- |
|RFMXSPECAN\_VAL\_SPECTRUM\_RBW\_FILTER\_TYPE\_GAUSSIAN (1)|The RBW filter has a Gaussian response. |
|RFMXSPECAN\_VAL\_SPECTRUM\_RBW\_FILTER\_TYPE\_FLAT (2)|The RBW filter has a flat response. |

|||
| :- | :- |

# **RFMXSPECAN\_ATTR\_SPECTRUM\_RBW\_FILTER\_BANDWIDTH\_DEFINITION**

|**Data Type:**|int32|
| :- | :- |
|**Access:**|read/write|
|**Functions:**|RFmxSpecAn\_SetAttributeI32<br>RFmxSpecAn\_GetAttributeI32|
|**Description:**|Specifies the bandwidth definition which you use to specify the value of the RFMXSPECAN\_ATTR\_SPECTRUM\_RBW\_FILTER\_BANDWIDTH attribute.<br><br><br><br>The default value is RFMXSPECAN\_VAL\_SPECTRUM\_RBW\_FILTER\_BANDWIDTH\_DEFINITION\_3DB.<br><br>Get Function: RFmxSpecAn\_SpectrumGetRBWFilterBandwidthDefinition<br>Set Function: RFmxSpecAn\_SpectrumSetRBWFilterBandwidthDefinition|
|**Values:**||

|RFMXSPECAN\_VAL\_SPECTRUM\_RBW\_FILTER\_BANDWIDTH\_DEFINITION\_3DB (0)|Defines the RBW in terms of the 3dB bandwidth of the RBW filter. When you set the RFMXSPECAN\_ATTR\_SPECTRUM\_RBW\_FILTER\_TYPE attribute to RFMXSPECAN\_VAL\_SPECTRUM\_RBW\_FILTER\_TYPE\_FFT\_BASED, RBW is the 3dB bandwidth of the window specified by the RFMXSPECAN\_ATTR\_SPECTRUM\_FFT\_WINDOW attribute. |
| :- | :- |
|RFMXSPECAN\_VAL\_SPECTRUM\_RBW\_FILTER\_BANDWIDTH\_DEFINITION\_6DB (1)|Defines the RBW in terms of the 6dB bandwidth of the RBW filter. When you set the RFMXSPECAN\_ATTR\_SPECTRUM\_RBW\_FILTER\_TYPE attribute to FFT Based, RBW is the 6dB bandwidth of the window specified by the RFMXSPECAN\_ATTR\_SPECTRUM\_FFT\_WINDOW attribute. |
|RFMXSPECAN\_VAL\_SPECTRUM\_RBW\_FILTER\_BANDWIDTH\_DEFINITION\_BIN\_WIDTH (2)|Defines the RBW in terms of the spectrum bin width computed using FFT when you set the RFMXSPECAN\_ATTR\_SPECTRUM\_RBW\_FILTER\_TYPE attribute to FFT Based. |
|RFMXSPECAN\_VAL\_SPECTRUM\_RBW\_FILTER\_BANDWIDTH\_DEFINITION\_ENBW (3)|Defines the RBW in terms of the ENBW bandwidth of the RBW filter. When you set the RFMXSPECAN\_ATTR\_SPECTRUM\_RBW\_FILTER\_TYPE attribute to FFT Based, RBW is the ENBW bandwidth of the window specified by the RFMXSPECAN\_ATTR\_SPECTRUM\_FFT\_WINDOW attribute. |

|||
| :- | :- |

# Spectrum VBW Filter

# **RFMXSPECAN\_ATTR\_SPECTRUM\_VBW\_FILTER\_AUTO\_BANDWIDTH**

|**Data Type:**|int32|
| :- | :- |
|**Access:**|read/write|
|**Functions:**|RFmxSpecAn\_SetAttributeI32<br>RFmxSpecAn\_GetAttributeI32|
|**Description:**|Specifies whether the video bandwidth (VBW) is expressed directly or computed based on the VBW to RBW ratio.<br><br>You do not need to use a selector string to configure or read this attribute for the default signal instance. Refer to the Selector Strings topic for information about the string syntax for named signals.<br><br>The default value is RFMXSPECAN\_VAL\_SPECTRUM\_VBW\_FILTER\_AUTO\_BANDWIDTH\_True.<br><br>Get Function: RFmxSpecAn\_SpectrumGetVBWFilterAutoBandwidth<br>Set Function: RFmxSpecAn\_SpectrumSetVBWFilterAutoBandwidth|
|**Values:**||

|RFMXSPECAN\_VAL\_SPECTRUM\_VBW\_FILTER\_AUTO\_BANDWIDTH\_False (0)|Specify the video bandwidth in the RFMXSPECAN\_ATTR\_SPECTRUM\_VBW\_FILTER\_BANDWIDTH attribute. The RFMXSPECAN\_ATTR\_SPECTRUM\_VBW\_FILTER\_VBW\_TO\_RBW\_RATIO attribute is disregarded in this mode. |
| :- | :- |
|RFMXSPECAN\_VAL\_SPECTRUM\_VBW\_FILTER\_AUTO\_BANDWIDTH\_True (1)|Specify video bandwidth in terms of the VBW to RBW ratio. The value of the video bandwidth is then computed by using the RFMXSPECAN\_ATTR\_SPECTRUM\_VBW\_FILTER\_VBW\_TO\_RBW\_RATIO attribute and the RFMXSPECAN\_ATTR\_SPECTRUM\_RBW\_FILTER\_BANDWIDTH attribute. The value of the RFMXSPECAN\_ATTR\_SPECTRUM\_VBW\_FILTER\_BANDWIDTH attribute is disregarded in this mode. |

|||
| :- | :- |

# **RFMXSPECAN\_ATTR\_SPECTRUM\_VBW\_FILTER\_BANDWIDTH**

|**Data Type:**|float64|
| :- | :- |
|**Access:**|read/write|
|**Functions:**|RFmxSpecAn\_SetAttributeF64<br>RFmxSpecAn\_GetAttributeF64|
|**Description:**|Specifies the video bandwidth (VBW) in Hz when you set the RFMXSPECAN\_ATTR\_SPECTRUM\_VBW\_FILTER\_AUTO\_BANDWIDTH attribute to RFMXSPECAN\_VAL\_SPECTRUM\_VBW\_FILTER\_AUTO\_BANDWIDTH\_False.<br><br>You do not need to use a selector string to configure or read this attribute for the default signal instance. Refer to the Selector Strings topic for information about the string syntax for named signals.<br><br>The default value is 30000.<br><br>Get Function: RFmxSpecAn\_SpectrumGetVBWFilterBandwidth<br>Set Function: RFmxSpecAn\_SpectrumSetVBWFilterBandwidth|

# **RFMXSPECAN\_ATTR\_SPECTRUM\_VBW\_FILTER\_VBW\_TO\_RBW\_RATIO**

|**Data Type:**|float64|
| :- | :- |
|**Access:**|read/write|
|**Functions:**|RFmxSpecAn\_SetAttributeF64<br>RFmxSpecAn\_GetAttributeF64|
|**Description:**|Specifies the VBW to RBW Ratio when you set the RFMXSPECAN\_ATTR\_SPECTRUM\_VBW\_FILTER\_AUTO\_BANDWIDTH attribute to RFMXSPECAN\_VAL\_SPECTRUM\_VBW\_FILTER\_AUTO\_BANDWIDTH\_True .<br><br>You do not need to use a selector string to configure or read this attribute for the default signal instance. Refer to the Selector Strings topic for information about the string syntax for named signals.<br><br>The default value is 3.<br><br>Get Function: RFmxSpecAn\_SpectrumGetVBWFilterVBWToRBWRatio<br>Set Function: RFmxSpecAn\_SpectrumSetVBWFilterVBWToRBWRatio|

# Spectrum Sweep Time

# **RFMXSPECAN\_ATTR\_SPECTRUM\_SWEEP\_TIME\_AUTO**

|**Data Type:**|int32|
| :- | :- |
|**Access:**|read/write|
|**Functions:**|RFmxSpecAn\_SetAttributeI32<br>RFmxSpecAn\_GetAttributeI32|
|**Description:**|Specifies whether the measurement computes the sweep time.<br><br>You do not need to use a selector string to configure or read this attribute for the default signal instance. Refer to the Selector Strings topic for information about the string syntax for named signals.<br><br>The default value is RFMXSPECAN\_VAL\_SPECTRUM\_SWEEP\_TIME\_AUTO\_TRUE.<br><br>Get Function: RFmxSpecAn\_SpectrumGetSweepTimeAuto<br>Set Function: RFmxSpecAn\_SpectrumSetSweepTimeAuto|
|**Values:**||

|RFMXSPECAN\_VAL\_SPECTRUM\_SWEEP\_TIME\_AUTO\_FALSE (0)|The measurement uses the sweep time that you specify in the RFMXSPECAN\_ATTR\_SPECTRUM\_SWEEP\_TIME\_INTERVAL attribute. |
| :- | :- |
|RFMXSPECAN\_VAL\_SPECTRUM\_SWEEP\_TIME\_AUTO\_TRUE (1)|The measurement calculates the sweep time based on the value of the RFMXSPECAN\_ATTR\_SPECTRUM\_RBW\_FILTER\_BANDWIDTH attribute. |

|||
| :- | :- |

# **RFMXSPECAN\_ATTR\_SPECTRUM\_SWEEP\_TIME\_INTERVAL**

|**Data Type:**|float64|
| :- | :- |
|**Access:**|read/write|
|**Functions:**|RFmxSpecAn\_SetAttributeF64<br>RFmxSpecAn\_GetAttributeF64|
|**Description:**|Specifies the sweep time when you set the RFMXSPECAN\_ATTR\_SPECTRUM\_SWEEP\_TIME\_AUTO attribute to RFMXSPECAN\_VAL\_SPECTRUM\_SWEEP\_TIME\_AUTO\_FALSE. This value is expressed in seconds.<br><br>You do not need to use a selector string to configure or read this attribute for the default signal instance. Refer to the Selector Strings topic for information about the string syntax for named signals.<br><br>The default value is 0.001.<br><br>Get Function: RFmxSpecAn\_SpectrumGetSweepTimeInterval<br>Set Function: RFmxSpecAn\_SpectrumSetSweepTimeInterval|

# Spectrum Detector

# **RFMXSPECAN\_ATTR\_SPECTRUM\_DETECTOR\_TYPE**

|**Data Type:**|int32|
| :- | :- |
|**Access:**|read/write|
|**Functions:**|RFmxSpecAn\_SetAttributeI32<br>RFmxSpecAn\_GetAttributeI32|
|**Description:**|Specifies the type of detector to be used.<br><br>You do not need to use a selector string to configure or read this attribute for the default signal instance. Refer to the Selector Strings topic for information about the string syntax for named signals.<br><br>The default value is RFMXSPECAN\_VAL\_SPECTRUM\_DETECTOR\_TYPE\_NONE. <br><br>Refer to Spectral Measurements topic for more information on detector types.<br><br>Get Function: RFmxSpecAn\_SpectrumGetDetectorType<br>Set Function: RFmxSpecAn\_SpectrumSetDetectorType|
|**Values:**||

|RFMXSPECAN\_VAL\_SPECTRUM\_DETECTOR\_TYPE\_NONE (0)|The detector is disabled. |
| :- | :- |
|RFMXSPECAN\_VAL\_SPECTRUM\_DETECTOR\_TYPE\_SAMPLE (1)|The middle sample in the bucket is detected. |
|RFMXSPECAN\_VAL\_SPECTRUM\_DETECTOR\_TYPE\_NORMAL (2)|The maximum value of the samples within the bucket is detected if the signal only rises or if the signal only falls. If the signal, within a bucket, both rises and falls, then the maximum and minimum values of the samples are detected in alternate buckets. |
|RFMXSPECAN\_VAL\_SPECTRUM\_DETECTOR\_TYPE\_PEAK (3)|The maximum value of the samples in the bucket is detected. |
|RFMXSPECAN\_VAL\_SPECTRUM\_DETECTOR\_TYPE\_NEGATIVE\_PEAK (4)|The minimum value of the samples in the bucket is detected. |
|RFMXSPECAN\_VAL\_SPECTRUM\_DETECTOR\_TYPE\_AVERAGE\_RMS (5)|The average RMS of all the samples in the bucket is detected. |
|RFMXSPECAN\_VAL\_SPECTRUM\_DETECTOR\_TYPE\_AVERAGE\_VOLTAGE (6)|The average voltage of all the samples in the bucket is detected. |
|RFMXSPECAN\_VAL\_SPECTRUM\_DETECTOR\_TYPE\_AVERAGE\_LOG (7)|The average log of all the samples in the bucket is detected. |

|||
| :- | :- |

# **RFMXSPECAN\_ATTR\_SPECTRUM\_DETECTOR\_POINTS**

|**Data Type:**|int32|
| :- | :- |
|**Access:**|read/write|
|**Functions:**|RFmxSpecAn\_SetAttributeI32<br>RFmxSpecAn\_GetAttributeI32|
|**Description:**|Specifies the number of trace points after the detector is applied.<br><br>You do not need to use a selector string to configure or read this attribute for the default signal instance. Refer to the Selector Strings topic for information about the string syntax for named signals.<br><br>The default value is 1001.<br><br>Get Function: RFmxSpecAn\_SpectrumGetDetectorPoints<br>Set Function: RFmxSpecAn\_SpectrumSetDetectorPoints|

# Spectrum Noise Calibration

# **RFMXSPECAN\_ATTR\_SPECTRUM\_NOISE\_CALIBRATION\_MODE**

|**Data Type:**|int32|
| :- | :- |
|**Access:**|read/write|
|**Functions:**|RFmxSpecAn\_SetAttributeI32<br>RFmxSpecAn\_GetAttributeI32|
|**Description:**|Specifies whether the noise calibration and measurement is performed manually by the user or automatically by RFmx. Refer to the measurement guidelines section in the Noise Compensation Algorithm topic for more information.<br><br>You do not need to use a selector string to configure or read this attribute for the default signal instance. Refer to the Selector Strings topic for information about the string syntax for named signals.<br><br>The default value is RFMXSPECAN\_VAL\_SPECTRUM\_NOISE\_CALIBRATION\_MODE\_AUTO.<br><br>Get Function: RFmxSpecAn\_SpectrumGetNoiseCalibrationMode<br>Set Function: RFmxSpecAn\_SpectrumSetNoiseCalibrationMode|
|**Values:**||

|RFMXSPECAN\_VAL\_SPECTRUM\_NOISE\_CALIBRATION\_MODE\_MANUAL (0)|When you set the RFMXSPECAN\_ATTR\_SPECTRUM\_MEASUREMENT\_MODE attribute to RFMXSPECAN\_VAL\_SPECTRUM\_MEASUREMENT\_MODE\_CALIBRATE\_NOISE\_FLOOR, you can initiate instrument noise calibration for the spectrum measurement manually. When you set the RFMXSPECAN\_ATTR\_SPECTRUM\_MEASUREMENT\_MODE attribute to RFMXSPECAN\_VAL\_SPECTRUM\_MEASUREMENT\_MODE\_MEASURE, you can initiate the spectrum measurement manually. |
| :- | :- |
|RFMXSPECAN\_VAL\_SPECTRUM\_NOISE\_CALIBRATION\_MODE\_AUTO (1)|When you set the RFMXSPECAN\_ATTR\_SPECTRUM\_NOISE\_COMPENSATION\_ENABLED attribute to RFMXSPECAN\_VAL\_SPECTRUM\_NOISE\_COMPENSATION\_ENABLED\_TRUE, RFmx sets the Input Isolation Enabled attribute to Enabled and calibrates the intrument noise in the current state of the instrument. RFmx then resets the Input Isolation Enabled attribute and performs the spectrum measurement, including compensation for noise from the instrument. RFmx skips noise calibration in this mode if valid noise calibration data is already cached. When you set the RFMXSPECAN\_ATTR\_SPECTRUM\_NOISE\_COMPENSATION\_ENABLED attribute to RFMXSPECAN\_VAL\_SPECTRUM\_NOISE\_COMPENSATION\_ENABLED\_FALSE, RFmx does not calibrate instrument noise and performs only the spectrum measurement without compensating for the noise from the instrument. |

|||
| :- | :- |

# **RFMXSPECAN\_ATTR\_SPECTRUM\_NOISE\_CALIBRATION\_AVERAGING\_AUTO**

|**Data Type:**|int32|
| :- | :- |
|**Access:**|read/write|
|**Functions:**|RFmxSpecAn\_SetAttributeI32<br>RFmxSpecAn\_GetAttributeI32|
|**Description:**|Specifies whether RFmx automatically computes the averaging count used for instrument noise calibration.<br><br>You do not need to use a selector string to configure or read this attribute for the default signal instance. Refer to the Selector Strings topic for information about the string syntax for named signals.<br><br>The default value is RFMXSPECAN\_VAL\_SPECTRUM\_NOISE\_CALIBRATION\_AVERAGING\_AUTO\_TRUE.<br><br>Get Function: RFmxSpecAn\_SpectrumGetNoiseCalibrationAveragingAuto<br>Set Function: RFmxSpecAn\_SpectrumSetNoiseCalibrationAveragingAuto|
|**Values:**||

|RFMXSPECAN\_VAL\_SPECTRUM\_NOISE\_CALIBRATION\_AVERAGING\_AUTO\_FALSE (0)|RFmx uses the averages that you set for the RFMXSPECAN\_ATTR\_SPECTRUM\_NOISE\_CALIBRATION\_AVERAGING\_COUNT attribute. |
| :- | :- |
|RFMXSPECAN\_VAL\_SPECTRUM\_NOISE\_CALIBRATION\_AVERAGING\_AUTO\_TRUE (1)|RFmx uses a noise calibration averaging count of 32. |

|||
| :- | :- |

# **RFMXSPECAN\_ATTR\_SPECTRUM\_NOISE\_CALIBRATION\_AVERAGING\_COUNT**

|**Data Type:**|int32|
| :- | :- |
|**Access:**|read/write|
|**Functions:**|RFmxSpecAn\_SetAttributeI32<br>RFmxSpecAn\_GetAttributeI32|
|**Description:**|Specifies the averaging count used for noise calibration when you set the RFMXSPECAN\_ATTR\_SPECTRUM\_NOISE\_CALIBRATION\_AVERAGING\_AUTO attribute to RFMXSPECAN\_VAL\_SPECTRUM\_NOISE\_CALIBRATION\_AVERAGING\_AUTO\_FALSE.<br><br>You do not need to use a selector string to configure or read this attribute for the default signal instance. Refer to the Selector Strings topic for information about the string syntax for named signals.<br><br>The default value is 32.<br><br>Get Function: RFmxSpecAn\_SpectrumGetNoiseCalibrationAveragingCount<br>Set Function: RFmxSpecAn\_SpectrumSetNoiseCalibrationAveragingCount|

# Spectrum Noise Compensation

# **RFMXSPECAN\_ATTR\_SPECTRUM\_NOISE\_COMPENSATION\_ENABLED**

|**Data Type:**|int32|
| :- | :- |
|**Access:**|read/write|
|**Functions:**|RFmxSpecAn\_SetAttributeI32<br>RFmxSpecAn\_GetAttributeI32|
|**Description:**|Specifies whether RFmx compensates for the instrument noise while performing the measurement when you set the RFMXSPECAN\_ATTR\_SPECTRUM\_NOISE\_CALIBRATION\_MODE attribute to RFMXSPECAN\_VAL\_SPECTRUM\_NOISE\_CALIBRATION\_MODE\_AUTO, or when you set the RFMXSPECAN\_ATTR\_SPECTRUM\_NOISE\_CALIBRATION\_MODE attribute to RFMXSPECAN\_VAL\_SPECTRUM\_NOISE\_CALIBRATION\_MODE\_MANUAL and RFMXSPECAN\_ATTR\_SPECTRUM\_MEASUREMENT\_MODE to RFMXSPECAN\_VAL\_SPECTRUM\_MEASUREMENT\_MODE\_MEASURE. Refer to the Noise Compensation Algorithm topic for more information.<br><br>You do not need to use a selector string to configure or read this attribute for the default signal instance. Refer to the Selector Strings topic for information about the string syntax for named signals.<br><br>The default value is RFMXSPECAN\_VAL\_SPECTRUM\_NOISE\_COMPENSATION\_ENABLED\_FALSE. <br><br>Supported Devices: PXIe-5663/5665/5668, PXIe-5830/5831/5832<br><br>Get Function: RFmxSpecAn\_SpectrumGetNoiseCompensationEnabled<br>Set Function: RFmxSpecAn\_SpectrumSetNoiseCompensationEnabled|
|**Values:**||

|RFMXSPECAN\_VAL\_SPECTRUM\_NOISE\_COMPENSATION\_ENABLED\_FALSE (0)|Disables compensation of the spectrum for the noise floor of the signal analyzer. |
| :- | :- |
|RFMXSPECAN\_VAL\_SPECTRUM\_NOISE\_COMPENSATION\_ENABLED\_TRUE (1)|Enables compensation of the spectrum for the noise floor of the signal analyzer. The noise floor of the signal analyzer is measured for the RF path used by the Spectrum measurement and cached for future use. If signal analyzer or measurement parameters change, noise floors are measured again. |

|||
| :- | :- |

# **RFMXSPECAN\_ATTR\_SPECTRUM\_NOISE\_COMPENSATION\_TYPE**

|**Data Type:**|int32|
| :- | :- |
|**Access:**|read/write|
|**Functions:**|RFmxSpecAn\_SetAttributeI32<br>RFmxSpecAn\_GetAttributeI32|
|**Description:**|Specifies the noise compensation type. Refer to the Noise Compensation Algorithm topic for more information.<br><br>You do not need to use a selector string to configure or read this attribute for the default signal instance. Refer to the Selector Strings topic for information about the string syntax for named signals.<br><br>The default value is RFMXSPECAN\_VAL\_SPECTRUM\_NOISE\_COMPENSATION\_TYPE\_ANALYZER\_AND\_TERMINATION.<br><br>Get Function: RFmxSpecAn\_SpectrumGetNoiseCompensationType<br>Set Function: RFmxSpecAn\_SpectrumSetNoiseCompensationType|
|**Values:**||

|RFMXSPECAN\_VAL\_SPECTRUM\_NOISE\_COMPENSATION\_TYPE\_ANALYZER\_AND\_TERMINATION (0)|Compensates for noise from the analyzer and the 50 ohm termination. The measured power values are in excess of the thermal noise floor. |
| :- | :- |
|RFMXSPECAN\_VAL\_SPECTRUM\_NOISE\_COMPENSATION\_TYPE\_ANALYZER\_ONLY (1)|Compensates for the analyzer noise only. |

|||
| :- | :- |

# Spectrum Averaging

# **RFMXSPECAN\_ATTR\_SPECTRUM\_AVERAGING\_ENABLED**

|**Data Type:**|int32|
| :- | :- |
|**Access:**|read/write|
|**Functions:**|RFmxSpecAn\_SetAttributeI32<br>RFmxSpecAn\_GetAttributeI32|
|**Description:**|Specifies whether to enable averaging for the spectrum measurement.<br><br>You do not need to use a selector string to configure or read this attribute for the default signal instance. Refer to the Selector Strings topic for information about the string syntax for named signals.<br><br>The default value is RFMXSPECAN\_VAL\_SPECTRUM\_AVERAGING\_ENABLED\_FALSE.<br><br>Get Function: RFmxSpecAn\_SpectrumGetAveragingEnabled<br>Set Function: RFmxSpecAn\_SpectrumSetAveragingEnabled|
|**Values:**||

|RFMXSPECAN\_VAL\_SPECTRUM\_AVERAGING\_ENABLED\_FALSE (0)|The measurement is performed on a single acquisition. |
| :- | :- |
|RFMXSPECAN\_VAL\_SPECTRUM\_AVERAGING\_ENABLED\_TRUE (1)|The spectrum measurement uses the RFMXSPECAN\_ATTR\_SPECTRUM\_AVERAGING\_COUNT attribute as the number of acquisitions over which the spectrum measurement is averaged. |

|||
| :- | :- |

# **RFMXSPECAN\_ATTR\_SPECTRUM\_AVERAGING\_COUNT**

|**Data Type:**|int32|
| :- | :- |
|**Access:**|read/write|
|**Functions:**|RFmxSpecAn\_SetAttributeI32<br>RFmxSpecAn\_GetAttributeI32|
|**Description:**|Specifies the number of acquisitions used for averaging when you set the RFMXSPECAN\_ATTR\_SPECTRUM\_AVERAGING\_ENABLED attribute to RFMXSPECAN\_VAL\_SPECTRUM\_AVERAGING\_ENABLED\_TRUE.<br><br>You do not need to use a selector string to configure or read this attribute for the default signal instance. Refer to the Selector Strings topic for information about the string syntax for named signals.<br><br>The default value is 10.<br><br>Get Function: RFmxSpecAn\_SpectrumGetAveragingCount<br>Set Function: RFmxSpecAn\_SpectrumSetAveragingCount|

# **RFMXSPECAN\_ATTR\_SPECTRUM\_AVERAGING\_TYPE**

|**Data Type:**|int32|
| :- | :- |
|**Access:**|read/write|
|**Functions:**|RFmxSpecAn\_SetAttributeI32<br>RFmxSpecAn\_GetAttributeI32|
|**Description:**|Specifies the averaging type for averaging multiple spectrum acquisitions. The averaged spectrum is used for spectrum measurement.<br><br>You do not need to use a selector string to configure or read this attribute for the default signal instance. Refer to the Selector Strings topic for information about the string syntax for named signals.<br><br>The default value is RFMXSPECAN\_VAL\_SPECTRUM\_AVERAGING\_TYPE\_RMS.<br><br>Get Function: RFmxSpecAn\_SpectrumGetAveragingType<br>Set Function: RFmxSpecAn\_SpectrumSetAveragingType|
|**Values:**||

|RFMXSPECAN\_VAL\_SPECTRUM\_AVERAGING\_TYPE\_RMS (0)|The power spectrum is linearly averaged. RMS averaging reduces signal fluctuations but not the noise floor. |
| :- | :- |
|RFMXSPECAN\_VAL\_SPECTRUM\_AVERAGING\_TYPE\_LOG (1)|The power spectrum is averaged in a logarithmic scale. |
|RFMXSPECAN\_VAL\_SPECTRUM\_AVERAGING\_TYPE\_SCALAR (2)|The square root of the power spectrum is averaged. |
|RFMXSPECAN\_VAL\_SPECTRUM\_AVERAGING\_TYPE\_MAXIMUM (3)|The peak power in the spectrum at each frequency bin is retained from one acquisition to the next. |
|RFMXSPECAN\_VAL\_SPECTRUM\_AVERAGING\_TYPE\_MINIMUM (4)|The least power in the spectrum at each frequency bin is retained from one acquisition to the next. |

|||
| :- | :- |

# **RFMXSPECAN\_ATTR\_SPECTRUM\_MEASUREMENT\_MODE**

|**Data Type:**|int32|
| :- | :- |
|**Access:**|read/write|
|**Functions:**|RFmxSpecAn\_SetAttributeI32<br>RFmxSpecAn\_GetAttributeI32|
|**Description:**|Specifies whether the measurement calibrates the noise floor of analyzer or performs the spectrum measurement. Refer to the measurement guidelines section in the Noise Compensation Algorithm topic for more information.<br><br>You do not need to use a selector string to configure or read this attribute for the default signal instance. Refer to the Selector Strings topic for information about the string syntax for named signals.<br><br>The default value is RFMXSPECAN\_VAL\_SPECTRUM\_MEASUREMENT\_MODE\_MEASURE.<br><br>Get Function: RFmxSpecAn\_SpectrumGetMeasurementMode<br>Set Function: RFmxSpecAn\_SpectrumSetMeasurementMode|
|**Values:**||

|RFMXSPECAN\_VAL\_SPECTRUM\_MEASUREMENT\_MODE\_MEASURE (0)|Spectrum measurement is performed on the acquired signal. |
| :- | :- |
|RFMXSPECAN\_VAL\_SPECTRUM\_MEASUREMENT\_MODE\_CALIBRATE\_NOISE\_FLOOR (1)|Manual noise calibration of the signal analyzer is performed for the spectrum measurement. |

|||
| :- | :- |

# Spectrum FFT

# **RFMXSPECAN\_ATTR\_SPECTRUM\_FFT\_WINDOW**

|**Data Type:**|int32|
| :- | :- |
|**Access:**|read/write|
|**Functions:**|RFmxSpecAn\_SetAttributeI32<br>RFmxSpecAn\_GetAttributeI32|
|**Description:**|Specifies the FFT window type to use to reduce spectral leakage.<br><br>You do not need to use a selector string to configure or read this attribute for the default signal instance. Refer to the Selector Strings topic for information about the string syntax for named signals.<br><br>The default value is RFMXSPECAN\_VAL\_SPECTRUM\_FFT\_WINDOW\_FLAT\_TOP.<br><br>Get Function: RFmxSpecAn\_SpectrumGetFFTWindow<br>Set Function: RFmxSpecAn\_SpectrumSetFFTWindow|
|**Values:**||

|RFMXSPECAN\_VAL\_SPECTRUM\_FFT\_WINDOW\_NONE (0)|Analyzes transients for which duration is shorter than the window length. You can also use this window type to separate two tones with frequencies close to each other but with almost equal amplitudes. |
| :- | :- |
|RFMXSPECAN\_VAL\_SPECTRUM\_FFT\_WINDOW\_FLAT\_TOP (1)|Measures single-tone amplitudes accurately. |
|RFMXSPECAN\_VAL\_SPECTRUM\_FFT\_WINDOW\_HANNING (2)|Analyzes transients for which duration is longer than the window length. You can also use this window type to provide better frequency resolution for noise measurements. |
|RFMXSPECAN\_VAL\_SPECTRUM\_FFT\_WINDOW\_HAMMING (3)|Analyzes closely-spaced sine waves. |
|RFMXSPECAN\_VAL\_SPECTRUM\_FFT\_WINDOW\_GAUSSIAN (4)|Provides a good balance of spectral leakage, frequency resolution, and amplitude attenuation. Hence, this windowing is useful for time-frequency analysis. |
|RFMXSPECAN\_VAL\_SPECTRUM\_FFT\_WINDOW\_BLACKMAN (5)|Analyzes single tone because it has a low maximum side lobe level and a high side lobe roll-off rate. |
|RFMXSPECAN\_VAL\_SPECTRUM\_FFT\_WINDOW\_BLACKMAN\_HARRIS (6)|Useful as a good general purpose window, having side lobe rejection greater than 90 dB and having a moderately wide main lobe. |
|RFMXSPECAN\_VAL\_SPECTRUM\_FFT\_WINDOW\_KAISER\_BESSEL (7)|Separates two tones with frequencies close to each other but with widely-differing amplitudes. |

|||
| :- | :- |

# **RFMXSPECAN\_ATTR\_SPECTRUM\_FFT\_PADDING**

|**Data Type:**|float64|
| :- | :- |
|**Access:**|read/write|
|**Functions:**|RFmxSpecAn\_SetAttributeF64<br>RFmxSpecAn\_GetAttributeF64|
|**Description:**|Specifies the factor by which the time-domain waveform is zero-padded before FFT. The FFT size is given by the following formula: <br><br>waveform size \* padding <br><br>This attribute is used only when the acquisition span is less than the device instantaneous bandwidth of the device.<br><br>You do not need to use a selector string to configure or read this attribute for the default signal instance. Refer to the Selector Strings topic for information about the string syntax for named signals.<br><br>The default value is -1.<br><br>Get Function: RFmxSpecAn\_SpectrumGetFFTPadding<br>Set Function: RFmxSpecAn\_SpectrumSetFFTPadding|

# **RFMXSPECAN\_ATTR\_SPECTRUM\_AMPLITUDE\_CORRECTION\_TYPE**

|**Data Type:**|int32|
| :- | :- |
|**Access:**|read/write|
|**Functions:**|RFmxSpecAn\_SetAttributeI32<br>RFmxSpecAn\_GetAttributeI32|
|**Description:**|Specifies whether the amplitude of the frequency bins, used in the measurement, is corrected for external attenuation at the RF center frequency, or at the individual frequency bins. Use the RFmxInstr\_CfgExternalAttenuationTable function to configure the external attenuation table.<br><br>You do not need to use a selector string to configure or read this attribute for the default signal instance. Refer to the Selector Strings topic for information about the string syntax for named signals.<br><br>The default value is RFMXSPECAN\_VAL\_SPECTRUM\_AMPLITUDE\_CORRECTION\_TYPE\_RF\_CENTER\_FREQUENCY.<br><br>Get Function: RFmxSpecAn\_SpectrumGetAmplitudeCorrectionType<br>Set Function: RFmxSpecAn\_SpectrumSetAmplitudeCorrectionType|
|**Values:**||

|RFMXSPECAN\_VAL\_SPECTRUM\_AMPLITUDE\_CORRECTION\_TYPE\_RF\_CENTER\_FREQUENCY (0)|All the frequency bins in the spectrum are compensated with a single external attenuation value that corresponds to the RF center frequency. |
| :- | :- |
|RFMXSPECAN\_VAL\_SPECTRUM\_AMPLITUDE\_CORRECTION\_TYPE\_SPECTRUM\_FREQUENCY\_BIN (1)|An individual frequency bin in the spectrum is compensated with the external attenuation value corresponding to that frequency. |

|||
| :- | :- |

# **RFMXSPECAN\_ATTR\_SPECTRUM\_NUMBER\_OF\_ANALYSIS\_THREADS**

|**Data Type:**|int32|
| :- | :- |
|**Access:**|read/write|
|**Functions:**|RFmxSpecAn\_SetAttributeI32<br>RFmxSpecAn\_GetAttributeI32|
|**Description:**|Specifies the maximum number of threads used for parallelism for spectrum measurement.<br><br>The number of threads can range from 1 to the number of physical cores. The number of threads you set may not be used in calculations. The actual number of threads used depends on the problem size, system resources, data availability, and other considerations. <br><br>You do not need to use a selector string to configure or read this attribute for the default signal instance. Refer to the Selector Strings topic for information about the string syntax for named signals.<br><br>The default value is 1.<br><br>Get Function: RFmxSpecAn\_SpectrumGetNumberOfAnalysisThreads<br>Set Function: RFmxSpecAn\_SpectrumSetNumberOfAnalysisThreads|

# Spectrum Results

# **RFMXSPECAN\_ATTR\_SPECTRUM\_RESULTS\_PEAK\_AMPLITUDE**

|**Data Type:**|float64|
| :- | :- |
|**Access:**|read only|
|**Functions:**|RFmxSpecAn\_GetAttributeF64|
|**Description:**|Returns the peak amplitude, of the averaged spectrum.<br><br>When you set the RFMXSPECAN\_ATTR\_SPECTRUM\_SPAN attribute to 0, the measurement returns the peak amplitude in the time domain power trace. <br><br>The amplitude is reported in units specified by the value of the RFMXSPECAN\_ATTR\_SPECTRUM\_POWER\_UNITS attribute. <br><br>You do not need to use a selector string to read this result for default signal and result instance. Refer to the Selector Strings topic for information about the string syntax for named signals and results.<br><br>Get Function: RFmxSpecAn\_SpectrumGetResultsPeakAmplitude|

# **RFMXSPECAN\_ATTR\_SPECTRUM\_RESULTS\_PEAK\_FREQUENCY**

|**Data Type:**|float64|
| :- | :- |
|**Access:**|read only|
|**Functions:**|RFmxSpecAn\_GetAttributeF64|
|**Description:**|Returns the frequency at the peak amplitude of the averaged spectrum. This value is expressed in Hz. This attribute is not valid if you set the RFMXSPECAN\_ATTR\_SPECTRUM\_SPAN attribute to 0.<br><br>You do not need to use a selector string to read this result for default signal and result instance. Refer to the Selector Strings topic for information about the string syntax for named signals and results.<br><br>Get Function: RFmxSpecAn\_SpectrumGetResultsPeakFrequency|

# **RFMXSPECAN\_ATTR\_SPECTRUM\_RESULTS\_FREQUENCY\_RESOLUTION**

|**Data Type:**|float64|
| :- | :- |
|**Access:**|read only|
|**Functions:**|RFmxSpecAn\_GetAttributeF64|
|**Description:**|Returns the frequency bin spacing of the spectrum acquired by the measurement. This value is expressed in Hz. This attribute is not valid if you set the RFMXSPECAN\_ATTR\_SPECTRUM\_SPAN attribute to 0.<br><br>You do not need to use a selector string to read this result for default signal and result instance. Refer to the Selector Strings topic for information about the string syntax for named signals and results.<br><br>Get Function: RFmxSpecAn\_SpectrumGetResultsFrequencyResolution|


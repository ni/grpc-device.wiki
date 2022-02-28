# Spur Attributes
  - [**RFMXSPECAN\_ATTR\_SPUR\_MEASUREMENT\_ENABLED**](#RFMXSPECAN_ATTR_SPUR_MEASUREMENT_ENABLED)
  - [**Range**](#spur-range)
    - [**RFMXSPECAN\_ATTR\_SPUR\_NUMBER\_OF\_RANGES**](#RFMXSPECAN_ATTR_SPUR_NUMBER_OF_RANGES)
    - [**RFMXSPECAN\_ATTR\_SPUR\_RANGE\_ENABLED**](#RFMXSPECAN_ATTR_SPUR_RANGE_ENABLED)
    - [**RFMXSPECAN\_ATTR\_SPUR\_RANGE\_START\_FREQUENCY**](#RFMXSPECAN_ATTR_SPUR_RANGE_START_FREQUENCY)
    - [**RFMXSPECAN\_ATTR\_SPUR\_RANGE\_STOP\_FREQUENCY**](#RFMXSPECAN_ATTR_SPUR_RANGE_STOP_FREQUENCY)
    - [**RBW Filter**](#spur-rbw-filter)
      - [**RFMXSPECAN\_ATTR\_SPUR\_RANGE\_RBW\_FILTER\_AUTO\_BANDWIDTH**](#RFMXSPECAN_ATTR_SPUR_RANGE_RBW_FILTER_AUTO_BANDWIDTH)
      - [**RFMXSPECAN\_ATTR\_SPUR\_RANGE\_RBW\_FILTER\_BANDWIDTH**](#RFMXSPECAN_ATTR_SPUR_RANGE_RBW_FILTER_BANDWIDTH)
      - [**RFMXSPECAN\_ATTR\_SPUR\_RANGE\_RBW\_FILTER\_TYPE**](#RFMXSPECAN_ATTR_SPUR_RANGE_RBW_FILTER_TYPE)
      - [**RFMXSPECAN\_ATTR\_SPUR\_RANGE\_RBW\_FILTER\_BANDWIDTH\_DEFINITION**](#RFMXSPECAN_ATTR_SPUR_RANGE_RBW_FILTER_BANDWIDTH_DEFINITION)
    - [**VBW Filter**](#spur-vbw-filter)
      - [**RFMXSPECAN\_ATTR\_SPUR\_RANGE\_VBW\_FILTER\_AUTO\_BANDWIDTH**](#RFMXSPECAN_ATTR_SPUR_RANGE_VBW_FILTER_AUTO_BANDWIDTH)
      - [**RFMXSPECAN\_ATTR\_SPUR\_RANGE\_VBW\_FILTER\_BANDWIDTH**](#RFMXSPECAN_ATTR_SPUR_RANGE_VBW_FILTER_BANDWIDTH)
      - [**RFMXSPECAN\_ATTR\_SPUR\_RANGE\_VBW\_FILTER\_VBW\_TO\_RBW\_RATIO**](#RFMXSPECAN_ATTR_SPUR_RANGE_VBW_FILTER_VBW_TO_RBW_RATIO)
    - [**Sweep Time**](#spur-sweep-time)
      - [**RFMXSPECAN\_ATTR\_SPUR\_RANGE\_SWEEP\_TIME\_AUTO**](#RFMXSPECAN_ATTR_SPUR_RANGE_SWEEP_TIME_AUTO)
      - [**RFMXSPECAN\_ATTR\_SPUR\_RANGE\_SWEEP\_TIME\_INTERVAL**](#RFMXSPECAN_ATTR_SPUR_RANGE_SWEEP_TIME_INTERVAL)
    - [**Detector**](#spur-detector)
      - [**RFMXSPECAN\_ATTR\_SPUR\_RANGE\_DETECTOR\_TYPE**](#RFMXSPECAN_ATTR_SPUR_RANGE_DETECTOR_TYPE)
      - [**RFMXSPECAN\_ATTR\_SPUR\_RANGE\_DETECTOR\_POINTS**](#RFMXSPECAN_ATTR_SPUR_RANGE_DETECTOR_POINTS)
    - [**Absolute Limit**](#spur-absolute-limit)
      - [**RFMXSPECAN\_ATTR\_SPUR\_RANGE\_ABSOLUTE\_LIMIT\_MODE**](#RFMXSPECAN_ATTR_SPUR_RANGE_ABSOLUTE_LIMIT_MODE)
      - [**RFMXSPECAN\_ATTR\_SPUR\_RANGE\_ABSOLUTE\_LIMIT\_START**](#RFMXSPECAN_ATTR_SPUR_RANGE_ABSOLUTE_LIMIT_START)
      - [**RFMXSPECAN\_ATTR\_SPUR\_RANGE\_ABSOLUTE\_LIMIT\_STOP**](#RFMXSPECAN_ATTR_SPUR_RANGE_ABSOLUTE_LIMIT_STOP)
    - [**RFMXSPECAN\_ATTR\_SPUR\_RANGE\_RELATIVE\_ATTENUATION**](#RFMXSPECAN_ATTR_SPUR_RANGE_RELATIVE_ATTENUATION)
    - [**RFMXSPECAN\_ATTR\_SPUR\_RANGE\_PEAK\_THRESHOLD**](#RFMXSPECAN_ATTR_SPUR_RANGE_PEAK_THRESHOLD)
    - [**RFMXSPECAN\_ATTR\_SPUR\_RANGE\_PEAK\_EXCURSION**](#RFMXSPECAN_ATTR_SPUR_RANGE_PEAK_EXCURSION)
    - [**RFMXSPECAN\_ATTR\_SPUR\_RANGE\_NUMBER\_OF\_SPURS\_TO\_REPORT**](#RFMXSPECAN_ATTR_SPUR_RANGE_NUMBER_OF_SPURS_TO_REPORT)
  - [**Averaging**](#spur-averaging)
    - [**RFMXSPECAN\_ATTR\_SPUR\_AVERAGING\_ENABLED**](#RFMXSPECAN_ATTR_SPUR_AVERAGING_ENABLED)
    - [**RFMXSPECAN\_ATTR\_SPUR\_AVERAGING\_COUNT**](#RFMXSPECAN_ATTR_SPUR_AVERAGING_COUNT)
    - [**RFMXSPECAN\_ATTR\_SPUR\_AVERAGING\_TYPE**](#RFMXSPECAN_ATTR_SPUR_AVERAGING_TYPE)
  - [**FFT**](#spur-fft)
    - [**RFMXSPECAN\_ATTR\_SPUR\_FFT\_WINDOW**](#RFMXSPECAN_ATTR_SPUR_FFT_WINDOW)
  - [**RFMXSPECAN\_ATTR\_SPUR\_TRACE\_RANGE\_INDEX**](#RFMXSPECAN_ATTR_SPUR_TRACE_RANGE_INDEX)
  - [**RFMXSPECAN\_ATTR\_SPUR\_AMPLITUDE\_CORRECTION\_TYPE**](#RFMXSPECAN_ATTR_SPUR_AMPLITUDE_CORRECTION_TYPE)
  - [**RFMXSPECAN\_ATTR\_SPUR\_ALL\_TRACES\_ENABLED**](#RFMXSPECAN_ATTR_SPUR_ALL_TRACES_ENABLED)
  - [**RFMXSPECAN\_ATTR\_SPUR\_NUMBER\_OF\_ANALYSIS\_THREADS**](#RFMXSPECAN_ATTR_SPUR_NUMBER_OF_ANALYSIS_THREADS)
  - [**Results**](#spur-results)
    - [**RFMXSPECAN\_ATTR\_SPUR\_RESULTS\_MEASUREMENT\_STATUS**](#RFMXSPECAN_ATTR_SPUR_RESULTS_MEASUREMENT_STATUS)
    - [**Range**](#spur-results-range)
      - [**RFMXSPECAN\_ATTR\_SPUR\_RESULTS\_RANGE\_MEASUREMENT\_STATUS**](#RFMXSPECAN_ATTR_SPUR_RESULTS_RANGE_MEASUREMENT_STATUS)
      - [**Spur**](#spur-results-range-spur)
        - [**RFMXSPECAN\_ATTR\_SPUR\_RESULTS\_RANGE\_NUMBER\_OF\_DETECTED\_SPURS**](#RFMXSPECAN_ATTR_SPUR_RESULTS_RANGE_NUMBER_OF_DETECTED_SPURS)
        - [**RFMXSPECAN\_ATTR\_SPUR\_RESULTS\_RANGE\_FREQUENCY**](#RFMXSPECAN_ATTR_SPUR_RESULTS_RANGE_FREQUENCY)
        - [**RFMXSPECAN\_ATTR\_SPUR\_RESULTS\_RANGE\_MARGIN**](#RFMXSPECAN_ATTR_SPUR_RESULTS_RANGE_MARGIN)
        - [**RFMXSPECAN\_ATTR\_SPUR\_RESULTS\_RANGE\_AMPLITUDE**](#RFMXSPECAN_ATTR_SPUR_RESULTS_RANGE_AMPLITUDE)
        - [**RFMXSPECAN\_ATTR\_SPUR\_RESULTS\_RANGE\_ABSOLUTE\_LIMIT**](#RFMXSPECAN_ATTR_SPUR_RESULTS_RANGE_ABSOLUTE_LIMIT)
# **RFMXSPECAN\_ATTR\_SPUR\_MEASUREMENT\_ENABLED**

|**Data Type:**|int32|
| :- | :- |
|**Access:**|read/write|
|**Functions:**|RFmxSpecAn\_SetAttributeI32<br>RFmxSpecAn\_GetAttributeI32|
|**Description:**|Specifies whether to enable the spurious emission (Spur) measurement.<br><br>You do not need to use a selector string to read this result for default signal and result instance. Refer to the Selector Strings topic for information about the string syntax for named signals and results.<br><br>The default value is RFMXSPECAN\_VAL\_FALSE. <br><br>Supported devices: PXIe-5665/5668<br><br>Get Function: RFmxSpecAn\_SpurGetMeasurementEnabled<br>Set Function: RFmxSpecAn\_SpurSetMeasurementEnabled|

# Spur Range

# **RFMXSPECAN\_ATTR\_SPUR\_NUMBER\_OF\_RANGES**

|**Data Type:**|int32|
| :- | :- |
|**Access:**|read/write|
|**Functions:**|RFmxSpecAn\_SetAttributeI32<br>RFmxSpecAn\_GetAttributeI32|
|**Description:**|Specifies the number of ranges. <br><br>You do not need to use a selector string to configure or read this attribute for the default signal instance. Refer to the Selector Strings topic for information about the string syntax for named signals.<br><br><br><br>The default value is 1. <br><br>Supported devices: PXIe-5665/5668<br><br>Get Function: RFmxSpecAn\_SpurGetNumberOfRanges<br>Set Function: RFmxSpecAn\_SpurSetNumberOfRanges|

# **RFMXSPECAN\_ATTR\_SPUR\_RANGE\_ENABLED**

|**Data Type:**|int32|
| :- | :- |
|**Access:**|read/write|
|**Functions:**|RFmxSpecAn\_SetAttributeI32<br>RFmxSpecAn\_GetAttributeI32|
|**Description:**|Specifies whether to measure the spurious emissions (Spur) in the frequency range. <br><br>Use 'range(n)' as the selector string to configure or read this attribute.<br><br><br><br>The default value is RFMXSPECAN\_VAL\_SPUR\_RANGE\_ENABLED\_TRUE. <br><br>Supported devices: PXIe-5665/5668<br><br>Get Function: RFmxSpecAn\_SpurGetRangeEnabled<br>Set Function: RFmxSpecAn\_SpurSetRangeEnabled|
|**Values:**||

|RFMXSPECAN\_VAL\_SPUR\_RANGE\_ENABLED\_FALSE (0)|Disables the acquisition of the frequency range. |
| :- | :- |
|RFMXSPECAN\_VAL\_SPUR\_RANGE\_ENABLED\_TRUE (1)|Enables measurement of Spurs in the frequency range. |

|||
| :- | :- |

# **RFMXSPECAN\_ATTR\_SPUR\_RANGE\_START\_FREQUENCY**

|**Data Type:**|float64|
| :- | :- |
|**Access:**|read/write|
|**Functions:**|RFmxSpecAn\_SetAttributeF64<br>RFmxSpecAn\_GetAttributeF64|
|**Description:**|Specifies the start of the frequency range for the measurement. This value is expressed in Hz. <br><br>Use 'range(n)' as the selector string to configure or read this attribute.<br><br><br><br>The default value is 500 MHz. <br><br>Supported devices: PXIe-5665/5668<br><br>Get Function: RFmxSpecAn\_SpurGetRangeStartFrequency<br>Set Function: RFmxSpecAn\_SpurSetRangeStartFrequency|

# **RFMXSPECAN\_ATTR\_SPUR\_RANGE\_STOP\_FREQUENCY**

|**Data Type:**|float64|
| :- | :- |
|**Access:**|read/write|
|**Functions:**|RFmxSpecAn\_SetAttributeF64<br>RFmxSpecAn\_GetAttributeF64|
|**Description:**|Specifies the stop of the frequency range for the measurement. This value is expressed in Hz. <br><br>Use 'range(n)' as the selector string to configure or read this attribute.<br><br><br><br>The default value is 1.5 GHz. <br><br>Supported devices: PXIe-5665/5668<br><br>Get Function: RFmxSpecAn\_SpurGetRangeStopFrequency<br>Set Function: RFmxSpecAn\_SpurSetRangeStopFrequency|

# Spur RBW Filter

# **RFMXSPECAN\_ATTR\_SPUR\_RANGE\_RBW\_FILTER\_AUTO\_BANDWIDTH**

|**Data Type:**|int32|
| :- | :- |
|**Access:**|read/write|
|**Functions:**|RFmxSpecAn\_SetAttributeI32<br>RFmxSpecAn\_GetAttributeI32|
|**Description:**|Specifies whether the measurement computes the resolution bandwidth (RBW). <br><br>Use 'range(n)' as the selector string to configure or read this attribute.<br><br><br><br>The default value is RFMXSPECAN\_VAL\_SPUR\_RBW\_AUTO\_TRUE. <br><br>Supported devices: PXIe-5665/5668<br><br>Get Function: RFmxSpecAn\_SpurGetRangeRBWFilterAutoBandwidth<br>Set Function: RFmxSpecAn\_SpurSetRangeRBWFilterAutoBandwidth|
|**Values:**||

|RFMXSPECAN\_VAL\_SPUR\_RBW\_AUTO\_FALSE (0)|The measurement uses the RBW that you specify in the RFMXSPECAN\_ATTR\_SPUR\_RANGE\_RBW\_FILTER\_BANDWIDTH attribute. |
| :- | :- |
|RFMXSPECAN\_VAL\_SPUR\_RBW\_AUTO\_TRUE (1)|The measurement computes the RBW. |

|||
| :- | :- |

# **RFMXSPECAN\_ATTR\_SPUR\_RANGE\_RBW\_FILTER\_BANDWIDTH**

|**Data Type:**|float64|
| :- | :- |
|**Access:**|read/write|
|**Functions:**|RFmxSpecAn\_SetAttributeF64<br>RFmxSpecAn\_GetAttributeF64|
|**Description:**|Specifies the bandwidth of the resolution bandwidth (RBW) filter used to sweep the acquired signal, when you set the RFMXSPECAN\_ATTR\_SPUR\_RANGE\_RBW\_FILTER\_AUTO\_BANDWIDTH attribute to False. <br><br>Use 'range(n)' as the selector string to configure or read this attribute.<br><br><br><br>The default value is 10 kHz. <br><br>Supported devices: PXIe-5665/5668<br><br>Get Function: RFmxSpecAn\_SpurGetRangeRBWFilterBandwidth<br>Set Function: RFmxSpecAn\_SpurSetRangeRBWFilterBandwidth|

# **RFMXSPECAN\_ATTR\_SPUR\_RANGE\_RBW\_FILTER\_TYPE**

|**Data Type:**|int32|
| :- | :- |
|**Access:**|read/write|
|**Functions:**|RFmxSpecAn\_SetAttributeI32<br>RFmxSpecAn\_GetAttributeI32|
|**Description:**|Specifies the shape of the digital resolution bandwidth (RBW) filter. <br><br>Use 'range(n)' as the selector string to configure or read this attribute.<br><br><br><br>The default value is RFMXSPECAN\_VAL\_SPUR\_RBW\_FILTER\_TYPE\_GAUSSIAN. <br><br>Supported devices: PXIe-5665/5668<br><br>Get Function: RFmxSpecAn\_SpurGetRangeRBWFilterType<br>Set Function: RFmxSpecAn\_SpurSetRangeRBWFilterType|
|**Values:**||

|RFMXSPECAN\_VAL\_SPUR\_RBW\_FILTER\_TYPE\_FFT\_BASED (0)|No RBW filtering is performed. |
| :- | :- |
|RFMXSPECAN\_VAL\_SPUR\_RBW\_FILTER\_TYPE\_GAUSSIAN (1)|An RBW filter with a Gaussian response is applied. |
|RFMXSPECAN\_VAL\_SPUR\_RBW\_FILTER\_TYPE\_FLAT (2)|An RBW filter with a flat response is applied. |

|||
| :- | :- |

# **RFMXSPECAN\_ATTR\_SPUR\_RANGE\_RBW\_FILTER\_BANDWIDTH\_DEFINITION**

|**Data Type:**|int32|
| :- | :- |
|**Access:**|read/write|
|**Functions:**|RFmxSpecAn\_SetAttributeI32<br>RFmxSpecAn\_GetAttributeI32|
|**Description:**|Specifies the bandwidth definition which you use to specify the value of the RFMXSPECAN\_ATTR\_SPUR\_RANGE\_RBW\_FILTER\_BANDWIDTH attribute. <br><br>Use 'range(n)' as the selector string to configure or read this attribute.<br><br><br><br>The default value is RFMXSPECAN\_VAL\_SPUR\_RANGE\_RBW\_FILTER\_BANDWIDTH\_DEFINITION\_3DB.<br><br>Get Function: RFmxSpecAn\_SpurGetRangeRBWFilterBandwidthDefinition<br>Set Function: RFmxSpecAn\_SpurSetRangeRBWFilterBandwidthDefinition|
|**Values:**||

|RFMXSPECAN\_VAL\_SPUR\_RANGE\_RBW\_FILTER\_BANDWIDTH\_DEFINITION\_3DB (0)|Defines the RBW in terms of the 3dB bandwidth of the RBW filter. When you set the RFMXSPECAN\_ATTR\_SPUR\_RANGE\_RBW\_FILTER\_TYPE attribute to RFMXSPECAN\_VAL\_SPUR\_RBW\_FILTER\_TYPE\_FFT\_BASED, RBW is the 3dB bandwidth of the window specified by the RFMXSPECAN\_ATTR\_SPUR\_FFT\_WINDOW attribute. |
| :- | :- |
|RFMXSPECAN\_VAL\_SPUR\_RANGE\_RBW\_FILTER\_BANDWIDTH\_DEFINITION\_BIN\_WIDTH (2)|Defines the RBW in terms of the spectrum bin width computed using FFT when you set the RFMXSPECAN\_ATTR\_SPUR\_RANGE\_RBW\_FILTER\_TYPE attribute to FFT Based. |
|RFMXSPECAN\_VAL\_SPUR\_RANGE\_RBW\_FILTER\_BANDWIDTH\_DEFINITION\_ENBW (3)|Defines the RBW in terms of the ENBW bandwidth of the RBW filter. When you set the Spur RBW Filter Type attribute to FFT Based, RBW is the ENBW bandwidth of the window specified by the RFMXSPECAN\_ATTR\_SPUR\_FFT\_WINDOW attribute. |

|||
| :- | :- |

# Spur VBW Filter

# **RFMXSPECAN\_ATTR\_SPUR\_RANGE\_VBW\_FILTER\_AUTO\_BANDWIDTH**

|**Data Type:**|int32|
| :- | :- |
|**Access:**|read/write|
|**Functions:**|RFmxSpecAn\_SetAttributeI32<br>RFmxSpecAn\_GetAttributeI32|
|**Description:**|Specifies whether the video bandwidth (VBW) is expressed directly or computed based on the VBW to RBW ratio.<br><br>Use 'range(n)' as the selector string to configure or read this attribute.<br><br>The default value is RFMXSPECAN\_VAL\_SPUR\_RANGE\_VBW\_FILTER\_AUTO\_BANDWIDTH\_TRUE.<br><br>Get Function: RFmxSpecAn\_SpurGetRangeVBWFilterAutoBandwidth<br>Set Function: RFmxSpecAn\_SpurSetRangeVBWFilterAutoBandwidth|
|**Values:**||

|RFMXSPECAN\_VAL\_SPUR\_RANGE\_VBW\_FILTER\_AUTO\_BANDWIDTH\_FALSE (0)|Specify the video bandwidth in the RFMXSPECAN\_ATTR\_SPUR\_RANGE\_VBW\_FILTER\_BANDWIDTH attribute. The Spur VBW to RBW Ratio attribute is disregarded in this mode. |
| :- | :- |
|RFMXSPECAN\_VAL\_SPUR\_RANGE\_VBW\_FILTER\_AUTO\_BANDWIDTH\_TRUE (1)|Specify video bandwidth in terms of the VBW to RBW ratio. The value of the video bandwidth is then computed by using the RFMXSPECAN\_ATTR\_SPUR\_RANGE\_VBW\_FILTER\_VBW\_TO\_RBW\_RATIO attribute and the RFMXSPECAN\_ATTR\_SPUR\_RANGE\_RBW\_FILTER\_BANDWIDTH attribute. The value of the RFMXSPECAN\_ATTR\_SPUR\_RANGE\_VBW\_FILTER\_BANDWIDTH attribute is disregarded in this mode. |

|||
| :- | :- |

# **RFMXSPECAN\_ATTR\_SPUR\_RANGE\_VBW\_FILTER\_BANDWIDTH**

|**Data Type:**|float64|
| :- | :- |
|**Access:**|read/write|
|**Functions:**|RFmxSpecAn\_SetAttributeF64<br>RFmxSpecAn\_GetAttributeF64|
|**Description:**|Specifies the video bandwidth (VBW) in Hz when you set the RFMXSPECAN\_ATTR\_SPUR\_RANGE\_VBW\_FILTER\_AUTO\_BANDWIDTH attribute to RFMXSPECAN\_VAL\_SPUR\_RANGE\_VBW\_FILTER\_AUTO\_BANDWIDTH\_FALSE.<br><br>Use 'range(n)' as the selector string to configure or read this attribute.<br><br>The default value is 30000.<br><br>Get Function: RFmxSpecAn\_SpurGetRangeVBWFilterBandwidth<br>Set Function: RFmxSpecAn\_SpurSetRangeVBWFilterBandwidth|

# **RFMXSPECAN\_ATTR\_SPUR\_RANGE\_VBW\_FILTER\_VBW\_TO\_RBW\_RATIO**

|**Data Type:**|float64|
| :- | :- |
|**Access:**|read/write|
|**Functions:**|RFmxSpecAn\_SetAttributeF64<br>RFmxSpecAn\_GetAttributeF64|
|**Description:**|Specifies the VBW to RBW Ratio when you set the RFMXSPECAN\_ATTR\_SPUR\_RANGE\_VBW\_FILTER\_AUTO\_BANDWIDTH attribute to RFMXSPECAN\_VAL\_SPUR\_RANGE\_VBW\_FILTER\_AUTO\_BANDWIDTH\_TRUE.<br><br>Use 'range(n)' as the selector string to configure or read this attribute.<br><br>The default value is 3.<br><br>Get Function: RFmxSpecAn\_SpurGetRangeVBWFilterVBWToRBWRatio<br>Set Function: RFmxSpecAn\_SpurSetRangeVBWFilterVBWToRBWRatio|

# Spur Sweep Time

# **RFMXSPECAN\_ATTR\_SPUR\_RANGE\_SWEEP\_TIME\_AUTO**

|**Data Type:**|int32|
| :- | :- |
|**Access:**|read/write|
|**Functions:**|RFmxSpecAn\_SetAttributeI32<br>RFmxSpecAn\_GetAttributeI32|
|**Description:**|Specifies whether the measurement computes the sweep time. <br><br>Use 'range(n)' as the selector string to configure or read this attribute.<br><br><br><br>The default value is RFMXSPECAN\_VAL\_SPUR\_SWEEP\_TIME\_AUTO\_TRUE. <br><br>Supported devices: PXIe-5665/5668<br><br>Get Function: RFmxSpecAn\_SpurGetRangeSweepTimeAuto<br>Set Function: RFmxSpecAn\_SpurSetRangeSweepTimeAuto|
|**Values:**||

|RFMXSPECAN\_VAL\_SPUR\_SWEEP\_TIME\_AUTO\_FALSE (0)|The measurement uses the sweep time that you specify in the RFMXSPECAN\_ATTR\_SPUR\_RANGE\_SWEEP\_TIME\_INTERVAL attribute. |
| :- | :- |
|RFMXSPECAN\_VAL\_SPUR\_SWEEP\_TIME\_AUTO\_TRUE (1)|The measurement calculates the sweep time based on the value of the RFMXSPECAN\_ATTR\_SPUR\_RANGE\_RBW\_FILTER\_BANDWIDTH attribute. |

|||
| :- | :- |

# **RFMXSPECAN\_ATTR\_SPUR\_RANGE\_SWEEP\_TIME\_INTERVAL**

|**Data Type:**|float64|
| :- | :- |
|**Access:**|read/write|
|**Functions:**|RFmxSpecAn\_SetAttributeF64<br>RFmxSpecAn\_GetAttributeF64|
|**Description:**|Specifies the sweep time when you set the RFMXSPECAN\_ATTR\_SPUR\_RANGE\_SWEEP\_TIME\_AUTO attribute to RFMXSPECAN\_VAL\_SPUR\_SWEEP\_TIME\_AUTO\_FALSE. This value is expressed in seconds. <br><br>Use 'range(n)' as the selector string to configure or read this attribute.<br><br><br><br>The default value is 0.001. <br><br>Supported devices: PXIe-5665/5668<br><br>Get Function: RFmxSpecAn\_SpurGetRangeSweepTimeInterval<br>Set Function: RFmxSpecAn\_SpurSetRangeSweepTimeInterval|

# Spur Detector

# **RFMXSPECAN\_ATTR\_SPUR\_RANGE\_DETECTOR\_TYPE**

|**Data Type:**|int32|
| :- | :- |
|**Access:**|read/write|
|**Functions:**|RFmxSpecAn\_SetAttributeI32<br>RFmxSpecAn\_GetAttributeI32|
|**Description:**|Specifies the type of detector to be used. <br><br>Use 'range(n)' as the selector string to configure or read this attribute.<br><br>Refer to Spectral Measurements topic for more information on detector types.<br><br>The default value is RFMXSPECAN\_VAL\_SPUR\_RANGE\_DETECTOR\_TYPE\_NONE.<br><br>Get Function: RFmxSpecAn\_SpurGetRangeDetectorType<br>Set Function: RFmxSpecAn\_SpurSetRangeDetectorType|
|**Values:**||

|RFMXSPECAN\_VAL\_SPUR\_RANGE\_DETECTOR\_TYPE\_NONE (0)|The detector is disabled. |
| :- | :- |
|RFMXSPECAN\_VAL\_SPUR\_RANGE\_DETECTOR\_TYPE\_SAMPLE (1)|The middle sample in the bucket is detected. |
|RFMXSPECAN\_VAL\_SPUR\_RANGE\_DETECTOR\_TYPE\_NORMAL (2)|The maximum value of the samples within the bucket is detected if the signal only rises or if the signal only falls. If the signal, within a bucket, both rises and falls, then the maximum and minimum values of the samples are detected in alternate buckets. |
|RFMXSPECAN\_VAL\_SPUR\_RANGE\_DETECTOR\_TYPE\_PEAK (3)|The maximum value of the samples in the bucket is detected. |
|RFMXSPECAN\_VAL\_SPUR\_RANGE\_DETECTOR\_TYPE\_NEGATIVE\_PEAK (4)|The minimum value of the samples in the bucket is detected. |
|RFMXSPECAN\_VAL\_SPUR\_RANGE\_DETECTOR\_TYPE\_AVERAGE\_RMS (5)|The average RMS of all the samples in the bucket is detected. |
|RFMXSPECAN\_VAL\_SPUR\_RANGE\_DETECTOR\_TYPE\_AVERAGE\_VOLTAGE (6)|The average voltage of all the samples in the bucket is detected. |
|RFMXSPECAN\_VAL\_SPUR\_RANGE\_DETECTOR\_TYPE\_AVERAGE\_LOG (7)|The average log of all the samples in the bucket is detected. |

|||
| :- | :- |

# **RFMXSPECAN\_ATTR\_SPUR\_RANGE\_DETECTOR\_POINTS**

|**Data Type:**|int32|
| :- | :- |
|**Access:**|read/write|
|**Functions:**|RFmxSpecAn\_SetAttributeI32<br>RFmxSpecAn\_GetAttributeI32|
|**Description:**|Specifies the number of range points after the detector is applied. <br><br>Use 'range(n)' as the selector string to configure or read this attribute.<br><br><br><br>The default value is 1001.<br><br>Get Function: RFmxSpecAn\_SpurGetRangeDetectorPoints<br>Set Function: RFmxSpecAn\_SpurSetRangeDetectorPoints|

# Spur Absolute Limit

# **RFMXSPECAN\_ATTR\_SPUR\_RANGE\_ABSOLUTE\_LIMIT\_MODE**

|**Data Type:**|int32|
| :- | :- |
|**Access:**|read/write|
|**Functions:**|RFmxSpecAn\_SetAttributeI32<br>RFmxSpecAn\_GetAttributeI32|
|**Description:**|Specifies whether the absolute limit threshold is a flat line or a line with a slope. <br><br>Use 'range(n)' as the selector string to configure or read this attribute.<br><br><br><br>The default value is RFMXSPECAN\_VAL\_SPUR\_ABSOLUTE\_LIMIT\_MODE\_COUPLE. <br><br>Supported devices: PXIe-5665/5668<br><br>Get Function: RFmxSpecAn\_SpurGetRangeAbsoluteLimitMode<br>Set Function: RFmxSpecAn\_SpurSetRangeAbsoluteLimitMode|
|**Values:**||

|RFMXSPECAN\_VAL\_SPUR\_ABSOLUTE\_LIMIT\_MODE\_MANUAL (0)|The line specified by the RFMXSPECAN\_ATTR\_SPUR\_RANGE\_ABSOLUTE\_LIMIT\_START and RFMXSPECAN\_ATTR\_SPUR\_RANGE\_ABSOLUTE\_LIMIT\_STOP attribute values as the two ends is considered as the threshold. |
| :- | :- |
|RFMXSPECAN\_VAL\_SPUR\_ABSOLUTE\_LIMIT\_MODE\_COUPLE (1)|The two ends of the line are coupled to the value of the RFMXSPECAN\_ATTR\_SPUR\_RANGE\_ABSOLUTE\_LIMIT\_START attribute. |

|||
| :- | :- |

# **RFMXSPECAN\_ATTR\_SPUR\_RANGE\_ABSOLUTE\_LIMIT\_START**

|**Data Type:**|float64|
| :- | :- |
|**Access:**|read/write|
|**Functions:**|RFmxSpecAn\_SetAttributeF64<br>RFmxSpecAn\_GetAttributeF64|
|**Description:**|Specifies the absolute power limit corresponding to the beginning of the frequency range. This value is expressed in dBm. This power limit is also set as the absolute power limit for the range when you set the RFMXSPECAN\_ATTR\_SPUR\_RANGE\_ABSOLUTE\_LIMIT\_MODE attribute to RFMXSPECAN\_VAL\_SPUR\_ABSOLUTE\_LIMIT\_MODE\_COUPLE. <br><br>Use 'range(n)' as the selector string to configure or read this attribute.<br><br><br><br>The default value is -10. <br><br>Supported devices: PXIe-5665/5668<br><br>Get Function: RFmxSpecAn\_SpurGetRangeAbsoluteLimitStart<br>Set Function: RFmxSpecAn\_SpurSetRangeAbsoluteLimitStart|

# **RFMXSPECAN\_ATTR\_SPUR\_RANGE\_ABSOLUTE\_LIMIT\_STOP**

|**Data Type:**|float64|
| :- | :- |
|**Access:**|read/write|
|**Functions:**|RFmxSpecAn\_SetAttributeF64<br>RFmxSpecAn\_GetAttributeF64|
|**Description:**|Specifies the absolute power limit corresponding to the end of the frequency range. This value is expressed in dBm. The measurement ignores this attribute when you set the RFMXSPECAN\_ATTR\_SPUR\_RANGE\_ABSOLUTE\_LIMIT\_MODE attribute to RFMXSPECAN\_VAL\_SPUR\_ABSOLUTE\_LIMIT\_MODE\_COUPLE. <br><br>Use 'range(n)' as the selector string to configure or read this attribute.<br><br><br><br>The default value is -10. <br><br>Supported devices: PXIe-5665/5668<br><br>Get Function: RFmxSpecAn\_SpurGetRangeAbsoluteLimitStop<br>Set Function: RFmxSpecAn\_SpurSetRangeAbsoluteLimitStop|

# **RFMXSPECAN\_ATTR\_SPUR\_RANGE\_RELATIVE\_ATTENUATION**

|**Data Type:**|float64|
| :- | :- |
|**Access:**|read/write|
|**Functions:**|RFmxSpecAn\_SetAttributeF64<br>RFmxSpecAn\_GetAttributeF64|
|**Description:**|Specifies the attenuation relative to the external attenuation specified by the RFMXSPECAN\_ATTR\_EXTERNAL\_ATTENUATION attribute. This value is expressed in dB. Use the Spur Range Rel Attn attribute to compensate for the variations in external attenuation when offset segments are spread wide in frequency. <br><br>Use 'range(n)' as the selector string to configure or read this attribute.<br><br><br><br>The default value is 0. <br><br>Supported devices: PXIe-5665/5668<br><br>Get Function: RFmxSpecAn\_SpurGetRangeRelativeAttenuation<br>Set Function: RFmxSpecAn\_SpurSetRangeRelativeAttenuation|

# **RFMXSPECAN\_ATTR\_SPUR\_RANGE\_PEAK\_THRESHOLD**

|**Data Type:**|float64|
| :- | :- |
|**Access:**|read/write|
|**Functions:**|RFmxSpecAn\_SetAttributeF64<br>RFmxSpecAn\_GetAttributeF64|
|**Description:**|Specifies the threshold level above which the measurement detects spurs in the range that you specify using the RFMXSPECAN\_ATTR\_SPUR\_RANGE\_START\_FREQUENCY and RFMXSPECAN\_ATTR\_SPUR\_RANGE\_STOP\_FREQUENCY attributes. This value is expressed in dBm. <br><br>Use 'range(n)' as the selector string to configure or read this attribute.<br><br><br><br>The default value is -200. <br><br>Supported devices: PXIe-5665/5668<br><br>Get Function: RFmxSpecAn\_SpurGetRangePeakThreshold<br>Set Function: RFmxSpecAn\_SpurSetRangePeakThreshold|

# **RFMXSPECAN\_ATTR\_SPUR\_RANGE\_PEAK\_EXCURSION**

|**Data Type:**|float64|
| :- | :- |
|**Access:**|read/write|
|**Functions:**|RFmxSpecAn\_SetAttributeF64<br>RFmxSpecAn\_GetAttributeF64|
|**Description:**|Specifies the peak excursion value used to find the spurs in the spectrum. This value is expressed in dB. The signal should rise and fall by at least the peak excursion value, above the threshold, to be considered a spur. <br><br>Use 'range(n)' as the selector string to configure or read this attribute.<br><br><br><br>The default value is 0. <br><br>Supported devices: PXIe-5665/5668<br><br>Get Function: RFmxSpecAn\_SpurGetRangePeakExcursion<br>Set Function: RFmxSpecAn\_SpurSetRangePeakExcursion|

# **RFMXSPECAN\_ATTR\_SPUR\_RANGE\_NUMBER\_OF\_SPURS\_TO\_REPORT**

|**Data Type:**|int32|
| :- | :- |
|**Access:**|read/write|
|**Functions:**|RFmxSpecAn\_SetAttributeI32<br>RFmxSpecAn\_GetAttributeI32|
|**Description:**|Specifies the number of spurious emissions (Spur) that the measurement should report in the frequency range. <br><br>Use 'range(n)' as the selector string to configure or read this attribute.<br><br><br><br>The default value is 10. <br><br>Supported devices: PXIe-5665/5668<br><br>Get Function: RFmxSpecAn\_SpurGetRangeNumberOfSpursToReport<br>Set Function: RFmxSpecAn\_SpurSetRangeNumberOfSpursToReport|

# Spur Averaging

# **RFMXSPECAN\_ATTR\_SPUR\_AVERAGING\_ENABLED**

|**Data Type:**|int32|
| :- | :- |
|**Access:**|read/write|
|**Functions:**|RFmxSpecAn\_SetAttributeI32<br>RFmxSpecAn\_GetAttributeI32|
|**Description:**|Specifies whether to enable averaging for the spurious emission (Spur) measurement.<br><br>You do not need to use a selector string to configure or read this attribute for the default signal instance. Refer to the Selector Strings topic for information about the string syntax for named signals.<br><br>The default value is RFMXSPECAN\_VAL\_SPUR\_AVERAGING\_ENABLED\_FALSE. <br><br>Supported devices: PXIe-5665/5668<br><br>Get Function: RFmxSpecAn\_SpurGetAveragingEnabled<br>Set Function: RFmxSpecAn\_SpurSetAveragingEnabled|
|**Values:**||

|RFMXSPECAN\_VAL\_SPUR\_AVERAGING\_ENABLED\_FALSE (0)|The measurement is performed on a single acquisition. |
| :- | :- |
|RFMXSPECAN\_VAL\_SPUR\_AVERAGING\_ENABLED\_TRUE (1)|The Spur measurement uses the RFMXSPECAN\_ATTR\_SPUR\_AVERAGING\_COUNT attribute as the number of acquisitions over which the Spur measurement is averaged. |

|||
| :- | :- |

# **RFMXSPECAN\_ATTR\_SPUR\_AVERAGING\_COUNT**

|**Data Type:**|int32|
| :- | :- |
|**Access:**|read/write|
|**Functions:**|RFmxSpecAn\_SetAttributeI32<br>RFmxSpecAn\_GetAttributeI32|
|**Description:**|Specifies the number of acquisitions used for averaging when you set the RFMXSPECAN\_ATTR\_SPUR\_AVERAGING\_ENABLED attribute to RFMXSPECAN\_VAL\_SPUR\_AVERAGING\_ENABLED\_TRUE.<br><br>You do not need to use a selector string to configure or read this attribute for the default signal instance. Refer to the Selector Strings topic for information about the string syntax for named signals.<br><br>The default value is 10. <br><br>Supported devices: PXIe-5665/5668<br><br>Get Function: RFmxSpecAn\_SpurGetAveragingCount<br>Set Function: RFmxSpecAn\_SpurSetAveragingCount|

# **RFMXSPECAN\_ATTR\_SPUR\_AVERAGING\_TYPE**

|**Data Type:**|int32|
| :- | :- |
|**Access:**|read/write|
|**Functions:**|RFmxSpecAn\_SetAttributeI32<br>RFmxSpecAn\_GetAttributeI32|
|**Description:**|Specifies the averaging type for averaging multiple spectrum acquisitions. The averaged spectrum is used for spurious emission (Spur) measurement.<br><br>You do not need to use a selector string to configure or read this attribute for the default signal instance. Refer to the Selector Strings topic for information about the string syntax for named signals.<br><br>The default value is RFMXSPECAN\_VAL\_SPUR\_AVERAGING\_TYPE\_RMS. <br><br>Supported devices: PXIe-5665/5668<br><br>Get Function: RFmxSpecAn\_SpurGetAveragingType<br>Set Function: RFmxSpecAn\_SpurSetAveragingType|
|**Values:**||

|RFMXSPECAN\_VAL\_SPUR\_AVERAGING\_TYPE\_RMS (0)|The power spectrum is linearly averaged. RMS averaging reduces signal fluctuations but not the noise floor. |
| :- | :- |
|RFMXSPECAN\_VAL\_SPUR\_AVERAGING\_TYPE\_LOG (1)|The power spectrum is averaged in a logarithmic scale. |
|RFMXSPECAN\_VAL\_SPUR\_AVERAGING\_TYPE\_SCALAR (2)|The square root of the power spectrum is averaged. |
|RFMXSPECAN\_VAL\_SPUR\_AVERAGING\_TYPE\_MAXIMUM (3)|The peak power in the spectrum at each frequency bin is retained from one acquisition to the next. |
|RFMXSPECAN\_VAL\_SPUR\_AVERAGING\_TYPE\_MINIMUM (4)|The least power in the spectrum at each frequency bin is retained from one acquisition to the next. |

|||
| :- | :- |

# Spur FFT

# **RFMXSPECAN\_ATTR\_SPUR\_FFT\_WINDOW**

|**Data Type:**|int32|
| :- | :- |
|**Access:**|read/write|
|**Functions:**|RFmxSpecAn\_SetAttributeI32<br>RFmxSpecAn\_GetAttributeI32|
|**Description:**|Specifies the FFT window type to use to reduce spectral leakage.<br><br>You do not need to use a selector string to configure or read this attribute for the default signal instance. Refer to the Selector Strings topic for information about the string syntax for named signals.<br><br>The default value is RFMXSPECAN\_VAL\_SPUR\_FFT\_WINDOW\_FLAT\_TOP. <br><br>Supported devices: PXIe-5665/5668<br><br>Get Function: RFmxSpecAn\_SpurGetFFTWindow<br>Set Function: RFmxSpecAn\_SpurSetFFTWindow|
|**Values:**||

|RFMXSPECAN\_VAL\_SPUR\_FFT\_WINDOW\_NONE (0)|Analyzes transients for which duration is shorter than the window length. You can also use this window type to separate two tones with frequencies close to each other but with almost equal amplitudes. |
| :- | :- |
|RFMXSPECAN\_VAL\_SPUR\_FFT\_WINDOW\_FLAT\_TOP (1)|Measures single-tone amplitudes accurately. |
|RFMXSPECAN\_VAL\_SPUR\_FFT\_WINDOW\_HANNING (2)|Analyzes transients for which duration is longer than the window length. You can also use this window type to provide better frequency resolution for noise measurements. |
|RFMXSPECAN\_VAL\_SPUR\_FFT\_WINDOW\_HAMMING (3)|Analyzes closely-spaced sine waves. |
|RFMXSPECAN\_VAL\_SPUR\_FFT\_WINDOW\_GAUSSIAN (4)|Provides a balance of spectral leakage, frequency resolution, and amplitude attenuation. This windowing is useful for time-frequency analysis. |
|RFMXSPECAN\_VAL\_SPUR\_FFT\_WINDOW\_BLACKMAN (5)|Analyzes single tone because it has a low maximum side lobe level and a high side lobe roll-off rate. |
|RFMXSPECAN\_VAL\_SPUR\_FFT\_WINDOW\_BLACKMAN\_HARRIS (6)|Useful as a good general purpose window, having side lobe rejection greater than 90 dB and having a moderately wide main lobe. |
|RFMXSPECAN\_VAL\_SPUR\_FFT\_WINDOW\_KAISER\_BESSEL (7)|Separates two tones with frequencies close to each other but with widely-differing amplitudes. |

|||
| :- | :- |

# **RFMXSPECAN\_ATTR\_SPUR\_TRACE\_RANGE\_INDEX**

|**Data Type:**|int32|
| :- | :- |
|**Access:**|read/write|
|**Functions:**|RFmxSpecAn\_SetAttributeI32<br>RFmxSpecAn\_GetAttributeI32|
|**Description:**|Specifies the index of the range used to store and retrieve spurious emission (Spur) traces. This attribute is not used if you set the Spur All Traces Enabled Attribute to FALSE. When you set this attribute to -1, the measurement stores and retrieves traces for all enabled ranges.<br><br>You do not need to use a selector string to configure or read this attribute for the default signal instance. Refer to the Selector Strings topic for information about the string syntax for named signals.<br><br>The default value is -1. <br><br>Supported devices: PXIe-5665/5668<br><br>Get Function: RFmxSpecAn\_SpurGetTraceRangeIndex<br>Set Function: RFmxSpecAn\_SpurSetTraceRangeIndex|

# **RFMXSPECAN\_ATTR\_SPUR\_AMPLITUDE\_CORRECTION\_TYPE**

|**Data Type:**|int32|
| :- | :- |
|**Access:**|read/write|
|**Functions:**|RFmxSpecAn\_SetAttributeI32<br>RFmxSpecAn\_GetAttributeI32|
|**Description:**|Specifies whether the amplitude of the frequency bins, used in the measurement, is corrected for external attenuation at the RF center frequency, or at the individual frequency bins. Use the RFmxInstr\_CfgExternalAttenuationTable function to configure the external attenuation table.<br><br>You do not need to use a selector string to configure or read this attribute for the default signal instance. Refer to the Selector Strings topic for information about the string syntax for named signals.<br><br>The default value is RFMXSPECAN\_VAL\_SPUR\_AMPLITUDE\_CORRECTION\_TYPE\_RF\_CENTER\_FREQUENCY.<br><br>Get Function: RFmxSpecAn\_SpurGetAmplitudeCorrectionType<br>Set Function: RFmxSpecAn\_SpurSetAmplitudeCorrectionType|
|**Values:**||

|RFMXSPECAN\_VAL\_SPUR\_AMPLITUDE\_CORRECTION\_TYPE\_RF\_CENTER\_FREQUENCY (0)|All the frequency bins in the spectrum are compensated with a single external attenuation value that corresponds to the RF center frequency. |
| :- | :- |
|RFMXSPECAN\_VAL\_SPUR\_AMPLITUDE\_CORRECTION\_TYPE\_SPECTRUM\_FREQUENCY\_BIN (1)|An individual frequency bin in the spectrum is compensated with the external attenuation value corresponding to that frequency. |

|||
| :- | :- |

# **RFMXSPECAN\_ATTR\_SPUR\_ALL\_TRACES\_ENABLED**

|**Data Type:**|int32|
| :- | :- |
|**Access:**|read/write|
|**Functions:**|RFmxSpecAn\_SetAttributeI32<br>RFmxSpecAn\_GetAttributeI32|
|**Description:**|Specifies whether to enable the traces to be stored and retrieved after performing the spurious emissions (Spur) measurement.<br><br>You do not need to use a selector string to configure or read this attribute for the default signal instance. Refer to the Selector Strings topic for information about the string syntax for named signals.<br><br>The default value is RFMXSPECAN\_VAL\_FALSE. <br><br>Supported devices: PXIe-5665/5668<br><br>Get Function: RFmxSpecAn\_SpurGetAllTracesEnabled<br>Set Function: RFmxSpecAn\_SpurSetAllTracesEnabled|

# **RFMXSPECAN\_ATTR\_SPUR\_NUMBER\_OF\_ANALYSIS\_THREADS**

|**Data Type:**|int32|
| :- | :- |
|**Access:**|read/write|
|**Functions:**|RFmxSpecAn\_SetAttributeI32<br>RFmxSpecAn\_GetAttributeI32|
|**Description:**|Specifies the maximum number of threads used for parallelism for spurious emission (Spur) measurement.<br><br>The number of threads can range from 1 to the number of physical cores. The number of threads you set may not be used in calculations. The actual number of threads used depends on the problem size, system resources, data availability, and other considerations. <br><br>You do not need to use a selector string to configure or read this attribute for the default signal instance. Refer to the Selector Strings topic for information about the string syntax for named signals.<br><br>The default value is 1. <br><br>Supported devices: PXIe-5665/5668<br><br>Get Function: RFmxSpecAn\_SpurGetNumberOfAnalysisThreads<br>Set Function: RFmxSpecAn\_SpurSetNumberOfAnalysisThreads|

# Spur Results

# **RFMXSPECAN\_ATTR\_SPUR\_RESULTS\_MEASUREMENT\_STATUS**

|**Data Type:**|int32|
| :- | :- |
|**Access:**|read only|
|**Functions:**|RFmxSpecAn\_GetAttributeI32|
|**Description:**|Indicates the overall measurement status.<br><br>You do not need to use a selector string to read this result for default signal and result instance. Refer to the Selector Strings topic for information about the string syntax for named signals and results.<br><br>Supported devices: PXIe-5665/5668<br><br>Get Function: RFmxSpecAn\_SpurGetResultsMeasurementStatus|
|**Values:**||

|RFMXSPECAN\_VAL\_SPUR\_MEASUREMENT\_STATUS\_FAIL (0)|A detected spur in the range is greater than the value of the Spur Results Spur Abs Limits attribute. |
| :- | :- |
|RFMXSPECAN\_VAL\_SPUR\_MEASUREMENT\_STATUS\_PASS (1)|All detected spurs in the range are lower than the value of the Spur Results Spur Abs Limit attribute. |

|||
| :- | :- |

# Spur Results Range

# **RFMXSPECAN\_ATTR\_SPUR\_RESULTS\_RANGE\_MEASUREMENT\_STATUS**

|**Data Type:**|int32|
| :- | :- |
|**Access:**|read only|
|**Functions:**|RFmxSpecAn\_GetAttributeI32|
|**Description:**|Indicates the measurement status for the frequency range. <br><br>Use 'range(n)' as the selector string to read this result.<br><br><br><br>Supported devices: PXIe-5665/5668<br><br>Get Function: RFmxSpecAn\_SpurGetResultsRangeMeasurementStatus|
|**Values:**||

|RFMXSPECAN\_VAL\_SPUR\_RANGE\_STATUS\_FAIL (0)|The amplitude of the detected spurs is greater than the value of the RFMXSPECAN\_ATTR\_SPUR\_RESULTS\_RANGE\_ABSOLUTE\_LIMIT attribute. |
| :- | :- |
|RFMXSPECAN\_VAL\_SPUR\_RANGE\_STATUS\_PASS (1)|The amplitude of the detected spurs is lower than the value of the RFMXSPECAN\_ATTR\_SPUR\_RESULTS\_RANGE\_ABSOLUTE\_LIMIT attribute. |

|||
| :- | :- |

# Spur Results Range Spur

# **RFMXSPECAN\_ATTR\_SPUR\_RESULTS\_RANGE\_NUMBER\_OF\_DETECTED\_SPURS**

|**Data Type:**|int32|
| :- | :- |
|**Access:**|read only|
|**Functions:**|RFmxSpecAn\_GetAttributeI32|
|**Description:**|Returns the number of detected spurious emissions (Spur) in the specified frequency range. <br><br>Use 'range(n)' as the selector string to read this result.<br><br><br><br>Supported devices: PXIe-5665/5668<br><br>Get Function: RFmxSpecAn\_SpurGetResultsRangeNumberOfDetectedSpurs|

# **RFMXSPECAN\_ATTR\_SPUR\_RESULTS\_RANGE\_FREQUENCY**

|**Data Type:**|float64|
| :- | :- |
|**Access:**|read only|
|**Functions:**|RFmxSpecAn\_GetAttributeF64|
|**Description:**|Returns the frequency of the detected spurious emissions (Spur). This value is expressed in Hz. <br><br>Use 'range(n)/spur(k)' as the selector string to read this result.<br><br><br><br>Supported devices: PXIe-5665/5668<br><br>Get Function: RFmxSpecAn\_SpurGetResultsRangeFrequency|

# **RFMXSPECAN\_ATTR\_SPUR\_RESULTS\_RANGE\_MARGIN**

|**Data Type:**|float64|
| :- | :- |
|**Access:**|read only|
|**Functions:**|RFmxSpecAn\_GetAttributeF64|
|**Description:**|Returns the difference between the amplitude and the absolute limit of the detected spurious emissions (Spur) at the Spur frequency. <br><br>Use 'range(n)/spur(k)' as the selector string to read this result.<br><br><br><br>Supported devices: PXIe-5665/5668<br><br>Get Function: RFmxSpecAn\_SpurGetResultsRangeMargin|

# **RFMXSPECAN\_ATTR\_SPUR\_RESULTS\_RANGE\_AMPLITUDE**

|**Data Type:**|float64|
| :- | :- |
|**Access:**|read only|
|**Functions:**|RFmxSpecAn\_GetAttributeF64|
|**Description:**|Returns the amplitude of the detected spurious emissions (Spur). This value is expressed in dBm. <br><br>Use 'range(n)/spur(k)' as the selector string to read this result.<br><br><br><br>Supported devices: PXIe-5665/5668<br><br>Get Function: RFmxSpecAn\_SpurGetResultsRangeAmplitude|

# **RFMXSPECAN\_ATTR\_SPUR\_RESULTS\_RANGE\_ABSOLUTE\_LIMIT**

|**Data Type:**|float64|
| :- | :- |
|**Access:**|read only|
|**Functions:**|RFmxSpecAn\_GetAttributeF64|
|**Description:**|Returns the threshold used to calculate the margin of the detected spurious emissions (Spur). This value is expressed in dBm. The measurement calculates the threshold using the absolute limit line specified by the RFMXSPECAN\_ATTR\_SPUR\_RANGE\_ABSOLUTE\_LIMIT\_MODE attribute. <br><br>Use 'range(n)/spur(k)' as the selector string to read this result.<br><br><br><br>Supported devices: PXIe-5665/5668<br><br>Get Function: RFmxSpecAn\_SpurGetResultsRangeAbsoluteLimit|


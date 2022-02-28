# PAVT Attributes
  - [**RFMXSPECAN\_ATTR\_PAVT\_MEASUREMENT\_ENABLED**](#RFMXSPECAN_ATTR_PAVT_MEASUREMENT_ENABLED)
  - [**RFMXSPECAN\_ATTR\_PAVT\_MEASUREMENT\_LOCATION\_TYPE**](#RFMXSPECAN_ATTR_PAVT_MEASUREMENT_LOCATION_TYPE)
  - [**RFMXSPECAN\_ATTR\_PAVT\_MEASUREMENT\_BANDWIDTH**](#RFMXSPECAN_ATTR_PAVT_MEASUREMENT_BANDWIDTH)
  - [**RFMXSPECAN\_ATTR\_PAVT\_MEASUREMENT\_INTERVAL\_MODE**](#RFMXSPECAN_ATTR_PAVT_MEASUREMENT_INTERVAL_MODE)
  - [**RFMXSPECAN\_ATTR\_PAVT\_NUMBER\_OF\_SEGMENTS**](#RFMXSPECAN_ATTR_PAVT_NUMBER_OF_SEGMENTS)
  - [**RFMXSPECAN\_ATTR\_PAVT\_SEGMENT\_TYPE**](#RFMXSPECAN_ATTR_PAVT_SEGMENT_TYPE)
  - [**RFMXSPECAN\_ATTR\_PAVT\_SEGMENT\_START\_TIME**](#RFMXSPECAN_ATTR_PAVT_SEGMENT_START_TIME)
  - [**RFMXSPECAN\_ATTR\_PAVT\_MEASUREMENT\_OFFSET**](#RFMXSPECAN_ATTR_PAVT_MEASUREMENT_OFFSET)
  - [**RFMXSPECAN\_ATTR\_PAVT\_MEASUREMENT\_LENGTH**](#RFMXSPECAN_ATTR_PAVT_MEASUREMENT_LENGTH)
  - [**RFMXSPECAN\_ATTR\_PAVT\_SEGMENT\_MEASUREMENT\_OFFSET**](#RFMXSPECAN_ATTR_PAVT_SEGMENT_MEASUREMENT_OFFSET)
  - [**RFMXSPECAN\_ATTR\_PAVT\_SEGMENT\_MEASUREMENT\_LENGTH**](#RFMXSPECAN_ATTR_PAVT_SEGMENT_MEASUREMENT_LENGTH)
  - [**RFMXSPECAN\_ATTR\_PAVT\_PHASE\_UNWRAP\_ENABLED**](#RFMXSPECAN_ATTR_PAVT_PHASE_UNWRAP_ENABLED)
  - [**RFMXSPECAN\_ATTR\_PAVT\_FREQUENCY\_OFFSET\_CORRECTION\_ENABLED**](#RFMXSPECAN_ATTR_PAVT_FREQUENCY_OFFSET_CORRECTION_ENABLED)
  - [**RFMXSPECAN\_ATTR\_PAVT\_FREQUENCY\_TRACKING\_ENABLED**](#RFMXSPECAN_ATTR_PAVT_FREQUENCY_TRACKING_ENABLED)
  - [**RFMXSPECAN\_ATTR\_PAVT\_ALL\_TRACES\_ENABLED**](#RFMXSPECAN_ATTR_PAVT_ALL_TRACES_ENABLED)
  - [**Results**](#pavt-results)
    - [**RFMXSPECAN\_ATTR\_PAVT\_RESULTS\_MEAN\_RELATIVE\_PHASE**](#RFMXSPECAN_ATTR_PAVT_RESULTS_MEAN_RELATIVE_PHASE)
    - [**RFMXSPECAN\_ATTR\_PAVT\_RESULTS\_MEAN\_RELATIVE\_AMPLITUDE**](#RFMXSPECAN_ATTR_PAVT_RESULTS_MEAN_RELATIVE_AMPLITUDE)
    - [**RFMXSPECAN\_ATTR\_PAVT\_RESULTS\_MEAN\_ABSOLUTE\_PHASE**](#RFMXSPECAN_ATTR_PAVT_RESULTS_MEAN_ABSOLUTE_PHASE)
    - [**RFMXSPECAN\_ATTR\_PAVT\_RESULTS\_MEAN\_ABSOLUTE\_AMPLITUDE**](#RFMXSPECAN_ATTR_PAVT_RESULTS_MEAN_ABSOLUTE_AMPLITUDE)
    - [**RFMXSPECAN\_ATTR\_PAVT\_RESULTS\_FREQUENCY\_ERROR\_MEAN**](#RFMXSPECAN_ATTR_PAVT_RESULTS_FREQUENCY_ERROR_MEAN)
# **RFMXSPECAN\_ATTR\_PAVT\_MEASUREMENT\_ENABLED**

|**Data Type:**|int32|
| :- | :- |
|**Access:**|read/write|
|**Functions:**|RFmxSpecAn\_SetAttributeI32<br>RFmxSpecAn\_GetAttributeI32|
|**Description:**|Specifies whether to enable the Phase Amplitude Versus Time (PAVT) measurement.<br><br>You do not need to use a selector string to configure or read this attribute for the default signal instance. Refer to the Selector Strings topic for information about the string syntax for named signals.<br><br>The default value is RFMXSPECAN\_VAL\_FALSE.<br><br>Get Function: RFmxSpecAn\_PAVTGetMeasurementEnabled<br>Set Function: RFmxSpecAn\_PAVTSetMeasurementEnabled|

# **RFMXSPECAN\_ATTR\_PAVT\_MEASUREMENT\_LOCATION\_TYPE**

|**Data Type:**|int32|
| :- | :- |
|**Access:**|read/write|
|**Functions:**|RFmxSpecAn\_SetAttributeI32<br>RFmxSpecAn\_GetAttributeI32|
|**Description:**|Specifies whether the location at which the segment is measured is indicated by time or trigger.<br><br>You do not need to use a selector string to configure or read this attribute for the default signal instance. Refer to the Selector Strings topic for information about the string syntax for named signals.<br><br>The default value is RFMXSPECAN\_VAL\_PAVT\_MEASUREMENT\_LOCATION\_TYPE\_TIME.<br><br>Get Function: RFmxSpecAn\_PAVTGetMeasurementLocationType<br>Set Function: RFmxSpecAn\_PAVTSetMeasurementLocationType|
|**Values:**||

|RFMXSPECAN\_VAL\_PAVT\_MEASUREMENT\_LOCATION\_TYPE\_TIME (0)|The measurement is performed over a single record across multiple segments separated in time. The measurement locations of the segments are specified by the RFMXSPECAN\_ATTR\_PAVT\_SEGMENT\_START\_TIME attribute. The number of segments is equal to the number of segment start times. |
| :- | :- |
|RFMXSPECAN\_VAL\_PAVT\_MEASUREMENT\_LOCATION\_TYPE\_TRIGGER (1)|The measurement is performed across segments obtained in multiple records, where each record is obtained when a trigger is received. The number of segments is equal to the number of triggers (records). |

|||
| :- | :- |

# **RFMXSPECAN\_ATTR\_PAVT\_MEASUREMENT\_BANDWIDTH**

|**Data Type:**|float64|
| :- | :- |
|**Access:**|read/write|
|**Functions:**|RFmxSpecAn\_SetAttributeF64<br>RFmxSpecAn\_GetAttributeF64|
|**Description:**|Specifies the bandwidth over which the signal is measured. This value is expressed in Hz.<br><br>You do not need to use a selector string to configure or read this attribute for the default signal instance. Refer to the Selector Strings topic for information about the string syntax for named signals.<br><br>The default value is 10 MHz.<br><br>Get Function: RFmxSpecAn\_PAVTGetMeasurementBandwidth<br>Set Function: RFmxSpecAn\_PAVTSetMeasurementBandwidth|

# **RFMXSPECAN\_ATTR\_PAVT\_MEASUREMENT\_INTERVAL\_MODE**

|**Data Type:**|int32|
| :- | :- |
|**Access:**|read/write|
|**Functions:**|RFmxSpecAn\_SetAttributeI32<br>RFmxSpecAn\_GetAttributeI32|
|**Description:**|Specifies the mode of configuring the measurement interval.<br><br>You do not need to use a selector string to configure or read this attribute for the default signal instance. Refer to the Selector Strings topic for information about the string syntax for named signals.<br><br>The default value is RFMXSPECAN\_VAL\_PAVT\_MEASUREMENT\_INTERVAL\_MODE\_UNIFORM.<br><br>Get Function: RFmxSpecAn\_PAVTGetMeasurementIntervalMode<br>Set Function: RFmxSpecAn\_PAVTSetMeasurementIntervalMode|
|**Values:**||

|RFMXSPECAN\_VAL\_PAVT\_MEASUREMENT\_INTERVAL\_MODE\_UNIFORM (0)|The time offset from the start of segment and the duration over which the measurement is performed is uniform for all segments and is given by the RFMXSPECAN\_ATTR\_PAVT\_MEASUREMENT\_OFFSET attribute and the RFMXSPECAN\_ATTR\_PAVT\_MEASUREMENT\_LENGTH attribute respectively. |
| :- | :- |
|RFMXSPECAN\_VAL\_PAVT\_MEASUREMENT\_INTERVAL\_MODE\_VARIABLE (1)|The time offset from the start of segment and the duration over which the measurement is performed is configured separately for each segment and is given by the RFMXSPECAN\_ATTR\_PAVT\_SEGMENT\_MEASUREMENT\_OFFSET attribute and the RFMXSPECAN\_ATTR\_PAVT\_SEGMENT\_MEASUREMENT\_LENGTH attribute respectively. |

|||
| :- | :- |

# **RFMXSPECAN\_ATTR\_PAVT\_NUMBER\_OF\_SEGMENTS**

|**Data Type:**|int32|
| :- | :- |
|**Access:**|read/write|
|**Functions:**|RFmxSpecAn\_SetAttributeI32<br>RFmxSpecAn\_GetAttributeI32|
|**Description:**|Specifies the number of segments to be measured.<br><br>You do not need to use a selector string to configure or read this attribute for the default signal instance. Refer to the Selector Strings topic for information about the string syntax for named signals.<br><br>The default value is 1.<br><br>Get Function: RFmxSpecAn\_PAVTGetNumberOfSegments<br>Set Function: RFmxSpecAn\_PAVTSetNumberOfSegments|

# **RFMXSPECAN\_ATTR\_PAVT\_SEGMENT\_TYPE**

|**Data Type:**|int32|
| :- | :- |
|**Access:**|read/write|
|**Functions:**|RFmxSpecAn\_SetAttributeI32<br>RFmxSpecAn\_GetAttributeI32|
|**Description:**|Specifies the type of segment.<br><br>Use 'segment(n)' as the selector string to configure or read this attribute.<br><br>The default value is RFMXSPECAN\_VAL\_PAVT\_SEGMENT\_TYPE\_PHASE\_AND\_AMPLITUDE.<br><br>Get Function: RFmxSpecAn\_PAVTGetSegmentType<br>Set Function: RFmxSpecAn\_PAVTSetSegmentType|
|**Values:**||

|RFMXSPECAN\_VAL\_PAVT\_SEGMENT\_TYPE\_PHASE\_AND\_AMPLITUDE (0)|Phase and amplitude is measured in this segment. |
| :- | :- |
|RFMXSPECAN\_VAL\_PAVT\_SEGMENT\_TYPE\_AMPLITUDE (1)|Amplitude is measured in this segment. |
|RFMXSPECAN\_VAL\_PAVT\_SEGMENT\_TYPE\_FREQUENCY\_ERROR\_MEASUREMENT (2)|Frequency error is measured in this segment. |

|||
| :- | :- |

# **RFMXSPECAN\_ATTR\_PAVT\_SEGMENT\_START\_TIME**

|**Data Type:**|float64|
| :- | :- |
|**Access:**|read/write|
|**Functions:**|RFmxSpecAn\_SetAttributeF64<br>RFmxSpecAn\_GetAttributeF64|
|**Description:**|Specifies the start time of measurement of the segments. This value is expressed in seconds. You can use this attribute only when you set the RFMXSPECAN\_ATTR\_PAVT\_MEASUREMENT\_LOCATION\_TYPE attribute to RFMXSPECAN\_VAL\_PAVT\_MEASUREMENT\_LOCATION\_TYPE\_TIME.<br><br>Use 'segment(n)' as the selector string to configure or read this attribute.<br><br>The default value is 0.<br><br>Get Function: RFmxSpecAn\_PAVTGetSegmentStartTime<br>Set Function: RFmxSpecAn\_PAVTSetSegmentStartTime|

# **RFMXSPECAN\_ATTR\_PAVT\_MEASUREMENT\_OFFSET**

|**Data Type:**|float64|
| :- | :- |
|**Access:**|read/write|
|**Functions:**|RFmxSpecAn\_SetAttributeF64<br>RFmxSpecAn\_GetAttributeF64|
|**Description:**|Specifies the time offset from the start of the segment for which the phase and amplitude, amplitude, or frequency error values are computed. This value is expressed in seconds. This attribute is valid only when you set the RFMXSPECAN\_ATTR\_PAVT\_MEASUREMENT\_INTERVAL\_MODE attribute to RFMXSPECAN\_VAL\_PAVT\_MEASUREMENT\_INTERVAL\_MODE\_UNIFORM.<br><br>You do not need to use a selector string to configure or read this attribute for the default signal instance. Refer to the Selector Strings topic for information about the string syntax for named signals.<br><br>The default value is 0.<br><br>Get Function: RFmxSpecAn\_PAVTGetMeasurementOffset<br>Set Function: RFmxSpecAn\_PAVTSetMeasurementOffset|

# **RFMXSPECAN\_ATTR\_PAVT\_MEASUREMENT\_LENGTH**

|**Data Type:**|float64|
| :- | :- |
|**Access:**|read/write|
|**Functions:**|RFmxSpecAn\_SetAttributeF64<br>RFmxSpecAn\_GetAttributeF64|
|**Description:**|Specifies the duration within the segment over which the phase and amplitude, amplitude, or frequency error values are computed. This value is expressed in seconds. This attribute is valid only when you set the RFMXSPECAN\_ATTR\_PAVT\_MEASUREMENT\_INTERVAL\_MODE attribute to RFMXSPECAN\_VAL\_PAVT\_MEASUREMENT\_INTERVAL\_MODE\_UNIFORM.<br><br>You do not need to use a selector string to configure or read this attribute for the default signal instance. Refer to the Selector Strings topic for information about the string syntax for named signals.<br><br>The default value is 1 millisecond.<br><br>Get Function: RFmxSpecAn\_PAVTGetMeasurementLength<br>Set Function: RFmxSpecAn\_PAVTSetMeasurementLength|

# **RFMXSPECAN\_ATTR\_PAVT\_SEGMENT\_MEASUREMENT\_OFFSET**

|**Data Type:**|float64|
| :- | :- |
|**Access:**|read/write|
|**Functions:**|RFmxSpecAn\_SetAttributeF64<br>RFmxSpecAn\_GetAttributeF64|
|**Description:**|Specifies the time offset from the start of the segment for which the phase and amplitude, amplitude, or frequency error values are computed. This value is expressed in seconds. This attribute is valid only when you set the RFMXSPECAN\_ATTR\_PAVT\_MEASUREMENT\_INTERVAL\_MODE attribute to RFMXSPECAN\_VAL\_PAVT\_MEASUREMENT\_INTERVAL\_MODE\_VARIABLE.<br><br>Use 'segment(n)' as the selector string to configure or read this attribute.<br><br>The default value is 0.<br><br>Get Function: RFmxSpecAn\_PAVTGetSegmentMeasurementOffset<br>Set Function: RFmxSpecAn\_PAVTSetSegmentMeasurementOffset|

# **RFMXSPECAN\_ATTR\_PAVT\_SEGMENT\_MEASUREMENT\_LENGTH**

|**Data Type:**|float64|
| :- | :- |
|**Access:**|read/write|
|**Functions:**|RFmxSpecAn\_SetAttributeF64<br>RFmxSpecAn\_GetAttributeF64|
|**Description:**|Specifies the duration within each segment over which the phase and amplitude, amplitude, or frequency error values are computed. This value is expressed in seconds. This attribute is valid when you set the RFMXSPECAN\_ATTR\_PAVT\_MEASUREMENT\_INTERVAL\_MODE attribute to RFMXSPECAN\_VAL\_PAVT\_MEASUREMENT\_INTERVAL\_MODE\_VARIABLE.<br><br>Use 'segment(n)' as the selector string to configure or read this attribute.<br><br>The default value is 1 millisecond.<br><br>Get Function: RFmxSpecAn\_PAVTGetSegmentMeasurementLength<br>Set Function: RFmxSpecAn\_PAVTSetSegmentMeasurementLength|

# **RFMXSPECAN\_ATTR\_PAVT\_PHASE\_UNWRAP\_ENABLED**

|**Data Type:**|int32|
| :- | :- |
|**Access:**|read/write|
|**Functions:**|RFmxSpecAn\_SetAttributeI32<br>RFmxSpecAn\_GetAttributeI32|
|**Description:**|Specifies whether the phase measurement results are unwrapped or wrapped.<br><br>You do not need to use a selector string to configure or read this attribute for the default signal instance. Refer to the Selector Strings topic for information about the string syntax for named signals.<br><br>The default value is RFMXSPECAN\_VAL\_PAVT\_PHASE\_UNWRAP\_ENABLED\_FALSE.<br><br>Get Function: RFmxSpecAn\_PAVTGetPhaseUnwrapEnabled<br>Set Function: RFmxSpecAn\_PAVTSetPhaseUnwrapEnabled|
|**Values:**||

|RFMXSPECAN\_VAL\_PAVT\_PHASE\_UNWRAP\_ENABLED\_FALSE (0)|Phase measurement results are wrapped within +/-180 degrees. |
| :- | :- |
|RFMXSPECAN\_VAL\_PAVT\_PHASE\_UNWRAP\_ENABLED\_TRUE (1)|Phase measurement results are unwrapped. |

|||
| :- | :- |

# **RFMXSPECAN\_ATTR\_PAVT\_FREQUENCY\_OFFSET\_CORRECTION\_ENABLED**

|**Data Type:**|int32|
| :- | :- |
|**Access:**|read/write|
|**Functions:**|RFmxSpecAn\_SetAttributeI32<br>RFmxSpecAn\_GetAttributeI32|
|**Description:**|Specifies whether to enable frequency offset correction for the measurement.<br><br>You do not need to use a selector string to configure or read this attribute for the default signal instance. Refer to the Selector Strings topic for information about the string syntax for named signals.<br><br>The default value is RFMXSPECAN\_VAL\_PAVT\_FREQUENCY\_OFFSET\_CORRECTION\_ENABLED\_FALSE.<br><br>Get Function: RFmxSpecAn\_PAVTGetFrequencyOffsetCorrectionEnabled<br>Set Function: RFmxSpecAn\_PAVTSetFrequencyOffsetCorrectionEnabled|
|**Values:**||

|RFMXSPECAN\_VAL\_PAVT\_FREQUENCY\_OFFSET\_CORRECTION\_ENABLED\_FALSE (0)|Disables the frequency offset correction. |
| :- | :- |
|RFMXSPECAN\_VAL\_PAVT\_FREQUENCY\_OFFSET\_CORRECTION\_ENABLED\_TRUE (1)|Enables the frequency offset correction. The measurement computes and corrects any frequency offset between the reference and the acquired waveforms. |

|||
| :- | :- |

# **RFMXSPECAN\_ATTR\_PAVT\_FREQUENCY\_TRACKING\_ENABLED**

|**Data Type:**|int32|
| :- | :- |
|**Access:**|read/write|
|**Functions:**|RFmxSpecAn\_SetAttributeI32<br>RFmxSpecAn\_GetAttributeI32|
|**Description:**|Specifies whether to enable frequency offset correction per segment for the measurement. While you set this attribute to RFMXSPECAN\_VAL\_PAVT\_FREQUENCY\_TRACKING\_ENABLED\_TRUE, ensure that the RFMXSPECAN\_ATTR\_PAVT\_FREQUENCY\_OFFSET\_CORRECTION\_ENABLED attribute is set to RFMXSPECAN\_VAL\_PAVT\_FREQUENCY\_OFFSET\_CORRECTION\_ENABLED\_TRUE and the RFMXSPECAN\_ATTR\_PAVT\_SEGMENT\_TYPE attribute is set to RFMXSPECAN\_VAL\_PAVT\_SEGMENT\_TYPE\_PHASE\_AND\_AMPLITUDE.<br><br>You do not need to use a selector string to configure or read this attribute for the default signal instance. Refer to the Selector Strings topic for information about the string syntax for named signals.<br><br>The default value is RFMXSPECAN\_VAL\_PAVT\_FREQUENCY\_TRACKING\_ENABLED\_FALSE.<br><br>Get Function: RFmxSpecAn\_PAVTGetFrequencyTrackingEnabled<br>Set Function: RFmxSpecAn\_PAVTSetFrequencyTrackingEnabled|
|**Values:**||

|RFMXSPECAN\_VAL\_PAVT\_FREQUENCY\_TRACKING\_ENABLED\_FALSE (0)|Disables the drift correction for the measurement. |
| :- | :- |
|RFMXSPECAN\_VAL\_PAVT\_FREQUENCY\_TRACKING\_ENABLED\_TRUE (1)|Enables the drift correction. The measurement corrects and reports the frequency offset per segment. |

|||
| :- | :- |

# **RFMXSPECAN\_ATTR\_PAVT\_ALL\_TRACES\_ENABLED**

|**Data Type:**|int32|
| :- | :- |
|**Access:**|read/write|
|**Functions:**|RFmxSpecAn\_SetAttributeI32<br>RFmxSpecAn\_GetAttributeI32|
|**Description:**|Specifies whether to enable the traces to be stored and retrieved after performing the PAVT measurement.<br><br>You do not need to use a selector string to configure or read this attribute for the default signal instance. Refer to the Selector Strings topic for information about the string syntax for named signals.<br><br>The default value is RFMXSPECAN\_VAL\_FALSE.<br><br>Get Function: RFmxSpecAn\_PAVTGetAllTracesEnabled<br>Set Function: RFmxSpecAn\_PAVTSetAllTracesEnabled|

# PAVT Results

# **RFMXSPECAN\_ATTR\_PAVT\_RESULTS\_MEAN\_RELATIVE\_PHASE**

|**Data Type:**|float64|
| :- | :- |
|**Access:**|read only|
|**Functions:**|RFmxSpecAn\_GetAttributeF64|
|**Description:**|Returns the mean phase of the segment, relative to the phase of the reference segment. This value is expressed in degrees. <br><br><br><br>Use 'segment(n)' as the selector string to read this result.<br><br>Get Function: RFmxSpecAn\_PAVTGetResultsMeanRelativePhase|

# **RFMXSPECAN\_ATTR\_PAVT\_RESULTS\_MEAN\_RELATIVE\_AMPLITUDE**

|**Data Type:**|float64|
| :- | :- |
|**Access:**|read only|
|**Functions:**|RFmxSpecAn\_GetAttributeF64|
|**Description:**|Returns the mean amplitude of the segment, relative to the amplitude of the reference segment. This value is expressed in dB. <br><br>Mean Relative Amplitude = ai - ar <br><br>ai is the absolute amplitude of the segment i, expressed in dBm <br><br>ar is the absolute amplitude of the reference segment r, expressed in dBm <br><br>where,<br><br>r = 1, if Segment0 is configured as Frequency Error Measurement segment<br><br>r = 0, otherwise<br><br>Use 'segment(n)' as the selector string to read this result.<br><br>Get Function: RFmxSpecAn\_PAVTGetResultsMeanRelativeAmplitude|

# **RFMXSPECAN\_ATTR\_PAVT\_RESULTS\_MEAN\_ABSOLUTE\_PHASE**

|**Data Type:**|float64|
| :- | :- |
|**Access:**|read only|
|**Functions:**|RFmxSpecAn\_GetAttributeF64|
|**Description:**|Returns the mean absolute phase of the segment. This value is expressed in degrees.<br><br>Use 'segment(n)' as the selector string to read this result.<br><br>Get Function: RFmxSpecAn\_PAVTGetResultsMeanAbsolutePhase|

# **RFMXSPECAN\_ATTR\_PAVT\_RESULTS\_MEAN\_ABSOLUTE\_AMPLITUDE**

|**Data Type:**|float64|
| :- | :- |
|**Access:**|read only|
|**Functions:**|RFmxSpecAn\_GetAttributeF64|
|**Description:**|Returns the mean absolute amplitude of the segment. This value is expressed in dBm.<br><br>Use 'segment(n)' as the selector string to read this result.<br><br>Get Function: RFmxSpecAn\_PAVTGetResultsMeanAbsoluteAmplitude|

# **RFMXSPECAN\_ATTR\_PAVT\_RESULTS\_FREQUENCY\_ERROR\_MEAN**

|**Data Type:**|float64|
| :- | :- |
|**Access:**|read only|
|**Functions:**|RFmxSpecAn\_GetAttributeF64|
|**Description:**|Returns the mean frequency error of the segment. This value is expressed in Hz<br><br>Use 'segment(n)' as the selector string to read this result.<br><br>Get Function: RFmxSpecAn\_PAVTGetResultsFrequencyErrorMean|


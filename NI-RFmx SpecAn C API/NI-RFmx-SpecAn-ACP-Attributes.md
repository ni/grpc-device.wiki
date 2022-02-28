# ACP Attributes
  - [**RFMXSPECAN\_ATTR\_ACP\_MEASUREMENT\_ENABLED**](#RFMXSPECAN_ATTR_ACP_MEASUREMENT_ENABLED)
  - [**Carrier**](#carrier)
    - [**RFMXSPECAN\_ATTR\_ACP\_NUMBER\_OF\_CARRIERS**](#RFMXSPECAN_ATTR_ACP_NUMBER_OF_CARRIERS)
    - [**RFMXSPECAN\_ATTR\_ACP\_CARRIER\_MODE**](#RFMXSPECAN_ATTR_ACP_CARRIER_MODE)
    - [**RFMXSPECAN\_ATTR\_ACP\_CARRIER\_FREQUENCY**](#RFMXSPECAN_ATTR_ACP_CARRIER_FREQUENCY)
    - [**RFMXSPECAN\_ATTR\_ACP\_CARRIER\_INTEGRATION\_BANDWIDTH**](#RFMXSPECAN_ATTR_ACP_CARRIER_INTEGRATION_BANDWIDTH)
    - [**RRC Filter**](#acp-rrc-filter)
      - [**RFMXSPECAN\_ATTR\_ACP\_CARRIER\_RRC\_FILTER\_ENABLED**](#RFMXSPECAN_ATTR_ACP_CARRIER_RRC_FILTER_ENABLED)
      - [**RFMXSPECAN\_ATTR\_ACP\_CARRIER\_RRC\_FILTER\_ALPHA**](#RFMXSPECAN_ATTR_ACP_CARRIER_RRC_FILTER_ALPHA)
  - [**Offset**](#acp-offset)
    - [**RFMXSPECAN\_ATTR\_ACP\_NUMBER\_OF\_OFFSETS**](#RFMXSPECAN_ATTR_ACP_NUMBER_OF_OFFSETS)
    - [**RFMXSPECAN\_ATTR\_ACP\_OFFSET\_ENABLED**](#RFMXSPECAN_ATTR_ACP_OFFSET_ENABLED)
    - [**RFMXSPECAN\_ATTR\_ACP\_OFFSET\_FREQUENCY**](#RFMXSPECAN_ATTR_ACP_OFFSET_FREQUENCY)
    - [**RFMXSPECAN\_ATTR\_ACP\_OFFSET\_SIDEBAND**](#RFMXSPECAN_ATTR_ACP_OFFSET_SIDEBAND)
    - [**Offset Power Reference**](#acp-offset-power-reference)
      - [**RFMXSPECAN\_ATTR\_ACP\_OFFSET\_POWER\_REFERENCE\_CARRIER**](#RFMXSPECAN_ATTR_ACP_OFFSET_POWER_REFERENCE_CARRIER)
      - [**RFMXSPECAN\_ATTR\_ACP\_OFFSET\_POWER\_REFERENCE\_SPECIFIC**](#RFMXSPECAN_ATTR_ACP_OFFSET_POWER_REFERENCE_SPECIFIC)
    - [**RFMXSPECAN\_ATTR\_ACP\_OFFSET\_INTEGRATION\_BANDWIDTH**](#RFMXSPECAN_ATTR_ACP_OFFSET_INTEGRATION_BANDWIDTH)
    - [**RFMXSPECAN\_ATTR\_ACP\_OFFSET\_RELATIVE\_ATTENUATION**](#RFMXSPECAN_ATTR_ACP_OFFSET_RELATIVE_ATTENUATION)
    - [**RRC Filter**](#acp-offset-rrc-filter)
      - [**RFMXSPECAN\_ATTR\_ACP\_OFFSET\_RRC\_FILTER\_ENABLED**](#RFMXSPECAN_ATTR_ACP_OFFSET_RRC_FILTER_ENABLED)
      - [**RFMXSPECAN\_ATTR\_ACP\_OFFSET\_RRC\_FILTER\_ALPHA**](#RFMXSPECAN_ATTR_ACP_OFFSET_RRC_FILTER_ALPHA)
    - [**RFMXSPECAN\_ATTR\_ACP\_OFFSET\_FREQUENCY\_DEFINITION**](#RFMXSPECAN_ATTR_ACP_OFFSET_FREQUENCY_DEFINITION)
  - [**RBW Filter**](#acp-rbw-filter)
    - [**RFMXSPECAN\_ATTR\_ACP\_RBW\_FILTER\_AUTO\_BANDWIDTH**](#RFMXSPECAN_ATTR_ACP_RBW_FILTER_AUTO_BANDWIDTH)
    - [**RFMXSPECAN\_ATTR\_ACP\_RBW\_FILTER\_BANDWIDTH**](#RFMXSPECAN_ATTR_ACP_RBW_FILTER_BANDWIDTH)
    - [**RFMXSPECAN\_ATTR\_ACP\_RBW\_FILTER\_TYPE**](#RFMXSPECAN_ATTR_ACP_RBW_FILTER_TYPE)
    - [**RFMXSPECAN\_ATTR\_ACP\_RBW\_FILTER\_BANDWIDTH\_DEFINITION**](#RFMXSPECAN_ATTR_ACP_RBW_FILTER_BANDWIDTH_DEFINITION)
  - [**Sweep Time**](#acp-sweep-time)
    - [**RFMXSPECAN\_ATTR\_ACP\_SWEEP\_TIME\_AUTO**](#RFMXSPECAN_ATTR_ACP_SWEEP_TIME_AUTO)
    - [**RFMXSPECAN\_ATTR\_ACP\_SWEEP\_TIME\_INTERVAL**](#RFMXSPECAN_ATTR_ACP_SWEEP_TIME_INTERVAL)
  - [**RFMXSPECAN\_ATTR\_ACP\_POWER\_UNITS**](#RFMXSPECAN_ATTR_ACP_POWER_UNITS)
  - [**RFMXSPECAN\_ATTR\_ACP\_MEASUREMENT\_METHOD**](#RFMXSPECAN_ATTR_ACP_MEASUREMENT_METHOD)
  - [**Noise Calibration**](#acp-noise-calibration)
    - [**RFMXSPECAN\_ATTR\_ACP\_NOISE\_CALIBRATION\_MODE**](#RFMXSPECAN_ATTR_ACP_NOISE_CALIBRATION_MODE)
    - [**RFMXSPECAN\_ATTR\_ACP\_NOISE\_CALIBRATION\_AVERAGING\_AUTO**](#RFMXSPECAN_ATTR_ACP_NOISE_CALIBRATION_AVERAGING_AUTO)
    - [**RFMXSPECAN\_ATTR\_ACP\_NOISE\_CALIBRATION\_AVERAGING\_COUNT**](#RFMXSPECAN_ATTR_ACP_NOISE_CALIBRATION_AVERAGING_COUNT)
  - [**Noise Compensation**](#acp-noise-compensation)
    - [**RFMXSPECAN\_ATTR\_ACP\_NOISE\_COMPENSATION\_ENABLED**](#RFMXSPECAN_ATTR_ACP_NOISE_COMPENSATION_ENABLED)
    - [**RFMXSPECAN\_ATTR\_ACP\_NOISE\_COMPENSATION\_TYPE**](#RFMXSPECAN_ATTR_ACP_NOISE_COMPENSATION_TYPE)
  - [**Averaging**](#acp-averaging)
    - [**RFMXSPECAN\_ATTR\_ACP\_AVERAGING\_ENABLED**](#RFMXSPECAN_ATTR_ACP_AVERAGING_ENABLED)
    - [**RFMXSPECAN\_ATTR\_ACP\_AVERAGING\_COUNT**](#RFMXSPECAN_ATTR_ACP_AVERAGING_COUNT)
    - [**RFMXSPECAN\_ATTR\_ACP\_AVERAGING\_TYPE**](#RFMXSPECAN_ATTR_ACP_AVERAGING_TYPE)
  - [**FFT**](#acp-fft)
    - [**RFMXSPECAN\_ATTR\_ACP\_FFT\_WINDOW**](#RFMXSPECAN_ATTR_ACP_FFT_WINDOW)
    - [**RFMXSPECAN\_ATTR\_ACP\_FFT\_PADDING**](#RFMXSPECAN_ATTR_ACP_FFT_PADDING)
    - [**RFMXSPECAN\_ATTR\_ACP\_FFT\_OVERLAP\_MODE**](#RFMXSPECAN_ATTR_ACP_FFT_OVERLAP_MODE)
    - [**RFMXSPECAN\_ATTR\_ACP\_FFT\_OVERLAP**](#RFMXSPECAN_ATTR_ACP_FFT_OVERLAP)
  - [**RFMXSPECAN\_ATTR\_ACP\_MEASUREMENT\_MODE**](#RFMXSPECAN_ATTR_ACP_MEASUREMENT_MODE)
  - [**Advanced**](#acp-advanced)
    - [**RFMXSPECAN\_ATTR\_ACP\_IF\_OUTPUT\_POWER\_OFFSET\_AUTO**](#RFMXSPECAN_ATTR_ACP_IF_OUTPUT_POWER_OFFSET_AUTO)
    - [**RFMXSPECAN\_ATTR\_ACP\_NEAR\_IF\_OUTPUT\_POWER\_OFFSET**](#RFMXSPECAN_ATTR_ACP_NEAR_IF_OUTPUT_POWER_OFFSET)
    - [**RFMXSPECAN\_ATTR\_ACP\_FAR\_IF\_OUTPUT\_POWER\_OFFSET**](#RFMXSPECAN_ATTR_ACP_FAR_IF_OUTPUT_POWER_OFFSET)
    - [**RFMXSPECAN\_ATTR\_ACP\_SEQUENTIAL\_FFT\_SIZE**](#RFMXSPECAN_ATTR_ACP_SEQUENTIAL_FFT_SIZE)
  - [**RFMXSPECAN\_ATTR\_ACP\_AMPLITUDE\_CORRECTION\_TYPE**](#RFMXSPECAN_ATTR_ACP_AMPLITUDE_CORRECTION_TYPE)
  - [**RFMXSPECAN\_ATTR\_ACP\_ALL\_TRACES\_ENABLED**](#RFMXSPECAN_ATTR_ACP_ALL_TRACES_ENABLED)
  - [**RFMXSPECAN\_ATTR\_ACP\_NUMBER\_OF\_ANALYSIS\_THREADS**](#RFMXSPECAN_ATTR_ACP_NUMBER_OF_ANALYSIS_THREADS)
  - [**Results**](#acp-results)
    - [**RFMXSPECAN\_ATTR\_ACP\_RESULTS\_TOTAL\_CARRIER\_POWER**](#RFMXSPECAN_ATTR_ACP_RESULTS_TOTAL_CARRIER_POWER)
    - [**RFMXSPECAN\_ATTR\_ACP\_RESULTS\_FREQUENCY\_RESOLUTION**](#RFMXSPECAN_ATTR_ACP_RESULTS_FREQUENCY_RESOLUTION)
    - [**Carrier**](#acp-results-carrier)
      - [**RFMXSPECAN\_ATTR\_ACP\_RESULTS\_CARRIER\_FREQUENCY**](#RFMXSPECAN_ATTR_ACP_RESULTS_CARRIER_FREQUENCY)
      - [**RFMXSPECAN\_ATTR\_ACP\_RESULTS\_CARRIER\_INTEGRATION\_BANDWIDTH**](#RFMXSPECAN_ATTR_ACP_RESULTS_CARRIER_INTEGRATION_BANDWIDTH)
      - [**RFMXSPECAN\_ATTR\_ACP\_RESULTS\_CARRIER\_ABSOLUTE\_POWER**](#RFMXSPECAN_ATTR_ACP_RESULTS_CARRIER_ABSOLUTE_POWER)
      - [**RFMXSPECAN\_ATTR\_ACP\_RESULTS\_CARRIER\_TOTAL\_RELATIVE\_POWER**](#RFMXSPECAN_ATTR_ACP_RESULTS_CARRIER_TOTAL_RELATIVE_POWER)
    - [**Lower Offset**](#acp-results-lower-offset)
      - [**RFMXSPECAN\_ATTR\_ACP\_RESULTS\_LOWER\_OFFSET\_FREQUENCY\_REFERENCE\_CARRIER**](#RFMXSPECAN_ATTR_ACP_RESULTS_LOWER_OFFSET_FREQUENCY_REFERENCE_CARRIER)
      - [**RFMXSPECAN\_ATTR\_ACP\_RESULTS\_LOWER\_OFFSET\_FREQUENCY**](#RFMXSPECAN_ATTR_ACP_RESULTS_LOWER_OFFSET_FREQUENCY)
      - [**RFMXSPECAN\_ATTR\_ACP\_RESULTS\_LOWER\_OFFSET\_INTEGRATION\_BANDWIDTH**](#RFMXSPECAN_ATTR_ACP_RESULTS_LOWER_OFFSET_INTEGRATION_BANDWIDTH)
      - [**RFMXSPECAN\_ATTR\_ACP\_RESULTS\_LOWER\_OFFSET\_POWER\_REFERENCE\_CARRIER**](#RFMXSPECAN_ATTR_ACP_RESULTS_LOWER_OFFSET_POWER_REFERENCE_CARRIER)
      - [**RFMXSPECAN\_ATTR\_ACP\_RESULTS\_LOWER\_OFFSET\_ABSOLUTE\_POWER**](#RFMXSPECAN_ATTR_ACP_RESULTS_LOWER_OFFSET_ABSOLUTE_POWER)
      - [**RFMXSPECAN\_ATTR\_ACP\_RESULTS\_LOWER\_OFFSET\_RELATIVE\_POWER**](#RFMXSPECAN_ATTR_ACP_RESULTS_LOWER_OFFSET_RELATIVE_POWER)
    - [**Upper Offset**](#acp-results-upper-offset)
      - [**RFMXSPECAN\_ATTR\_ACP\_RESULTS\_UPPER\_OFFSET\_FREQUENCY\_REFERENCE\_CARRIER**](#RFMXSPECAN_ATTR_ACP_RESULTS_UPPER_OFFSET_FREQUENCY_REFERENCE_CARRIER)
      - [**RFMXSPECAN\_ATTR\_ACP\_RESULTS\_UPPER\_OFFSET\_FREQUENCY**](#RFMXSPECAN_ATTR_ACP_RESULTS_UPPER_OFFSET_FREQUENCY)
      - [**RFMXSPECAN\_ATTR\_ACP\_RESULTS\_UPPER\_OFFSET\_INTEGRATION\_BANDWIDTH**](#RFMXSPECAN_ATTR_ACP_RESULTS_UPPER_OFFSET_INTEGRATION_BANDWIDTH)
      - [**RFMXSPECAN\_ATTR\_ACP\_RESULTS\_UPPER\_OFFSET\_POWER\_REFERENCE\_CARRIER**](#RFMXSPECAN_ATTR_ACP_RESULTS_UPPER_OFFSET_POWER_REFERENCE_CARRIER)
      - [**RFMXSPECAN\_ATTR\_ACP\_RESULTS\_UPPER\_OFFSET\_ABSOLUTE\_POWER**](#RFMXSPECAN_ATTR_ACP_RESULTS_UPPER_OFFSET_ABSOLUTE_POWER)
      - [**RFMXSPECAN\_ATTR\_ACP\_RESULTS\_UPPER\_OFFSET\_RELATIVE\_POWER**](#RFMXSPECAN_ATTR_ACP_RESULTS_UPPER_OFFSET_RELATIVE_POWER)
# **RFMXSPECAN\_ATTR\_ACP\_MEASUREMENT\_ENABLED**

|**Data Type:**|int32|
| :- | :- |
|**Access:**|read/write|
|**Functions:**|RFmxSpecAn\_SetAttributeI32<br>RFmxSpecAn\_GetAttributeI32|
|**Description:**|Specifies whether to enable the ACP measurement.<br><br>You do not need to use a selector string to configure or read this attribute for the default signal instance. Refer to the Selector Strings topic for information about the string syntax for named signals.<br><br>The default value is RFMXSPECAN\_VAL\_FALSE.<br><br>Get Function: RFmxSpecAn\_ACPGetMeasurementEnabled<br>Set Function: RFmxSpecAn\_ACPSetMeasurementEnabled|

# Carrier

# **RFMXSPECAN\_ATTR\_ACP\_NUMBER\_OF\_CARRIERS**

|**Data Type:**|int32|
| :- | :- |
|**Access:**|read/write|
|**Functions:**|RFmxSpecAn\_SetAttributeI32<br>RFmxSpecAn\_GetAttributeI32|
|**Description:**|Specifies the number of carriers.<br><br>You do not need to use a selector string to configure or read this attribute for the default signal instance. Refer to the Selector Strings topic for information about the string syntax for named signals.<br><br>The default value is 1.<br><br>Get Function: RFmxSpecAn\_ACPGetNumberOfCarriers<br>Set Function: RFmxSpecAn\_ACPSetNumberOfCarriers|

# **RFMXSPECAN\_ATTR\_ACP\_CARRIER\_MODE**

|**Data Type:**|int32|
| :- | :- |
|**Access:**|read/write|
|**Functions:**|RFmxSpecAn\_SetAttributeI32<br>RFmxSpecAn\_GetAttributeI32|
|**Description:**|Specifies whether to consider the carrier power as part of the total carrier power measurement.<br><br><br><br>Use 'carrier(n)' as the selector string to configure or read this attribute. <br><br>The default value is RFMXSPECAN\_VAL\_ACP\_CARRIER\_MODE\_ACTIVE.<br><br>Get Function: RFmxSpecAn\_ACPGetCarrierMode<br>Set Function: RFmxSpecAn\_ACPSetCarrierMode|
|**Values:**||

|RFMXSPECAN\_VAL\_ACP\_CARRIER\_MODE\_PASSIVE (0)|The carrier power is not considered as part of the total carrier power. |
| :- | :- |
|RFMXSPECAN\_VAL\_ACP\_CARRIER\_MODE\_ACTIVE (1)|The carrier power is considered as part of the total carrier power. |

|||
| :- | :- |

# **RFMXSPECAN\_ATTR\_ACP\_CARRIER\_FREQUENCY**

|**Data Type:**|float64|
| :- | :- |
|**Access:**|read/write|
|**Functions:**|RFmxSpecAn\_SetAttributeF64<br>RFmxSpecAn\_GetAttributeF64|
|**Description:**|Specifies the center frequency of the carrier, relative to the RF center frequency. This value is expressed in Hz. <br><br>Use 'carrier(n)' as the selector string to configure or read this attribute.<br><br><br><br>The default value is 0.<br><br>Get Function: RFmxSpecAn\_ACPGetCarrierFrequency<br>Set Function: RFmxSpecAn\_ACPSetCarrierFrequency|

# **RFMXSPECAN\_ATTR\_ACP\_CARRIER\_INTEGRATION\_BANDWIDTH**

|**Data Type:**|float64|
| :- | :- |
|**Access:**|read/write|
|**Functions:**|RFmxSpecAn\_SetAttributeF64<br>RFmxSpecAn\_GetAttributeF64|
|**Description:**|Specifies the frequency range over which the measurement integrates the carrier power. This value is expressed in Hz. <br><br>Use 'carrier(n)' as the selector string to configure or read this attribute.<br><br><br><br>The default value is 1 MHz.<br><br>Get Function: RFmxSpecAn\_ACPGetCarrierIntegrationBandwidth<br>Set Function: RFmxSpecAn\_ACPSetCarrierIntegrationBandwidth|

# ACP RRC Filter

# **RFMXSPECAN\_ATTR\_ACP\_CARRIER\_RRC\_FILTER\_ENABLED**

|**Data Type:**|int32|
| :- | :- |
|**Access:**|read/write|
|**Functions:**|RFmxSpecAn\_SetAttributeI32<br>RFmxSpecAn\_GetAttributeI32|
|**Description:**|Specifies whether to apply the root-raised-cosine (RRC) filter on the acquired carrier channel before measuring the carrier channel power. <br><br>Use 'carrier(n)' as the selector string to configure or read this attribute.<br><br><br><br>The default value is RFMXSPECAN\_VAL\_ACP\_CARRIER\_RRC\_FILTER\_ENABLED\_FALSE.<br><br>Get Function: RFmxSpecAn\_ACPGetCarrierRRCFilterEnabled<br>Set Function: RFmxSpecAn\_ACPSetCarrierRRCFilterEnabled|
|**Values:**||

|RFMXSPECAN\_VAL\_ACP\_CARRIER\_RRC\_FILTER\_ENABLED\_FALSE (0)|The channel power of the acquired carrier channel is measured directly. |
| :- | :- |
|RFMXSPECAN\_VAL\_ACP\_CARRIER\_RRC\_FILTER\_ENABLED\_TRUE (1)|The measurement applies the RRC filter on the acquired carrier channel before measuring the carrier channel power. |

|||
| :- | :- |

# **RFMXSPECAN\_ATTR\_ACP\_CARRIER\_RRC\_FILTER\_ALPHA**

|**Data Type:**|float64|
| :- | :- |
|**Access:**|read/write|
|**Functions:**|RFmxSpecAn\_SetAttributeF64<br>RFmxSpecAn\_GetAttributeF64|
|**Description:**|Specifies the roll-off factor for the root-raised-cosine (RRC) filter. <br><br>Use 'carrier(n)' as the selector string to configure or read this attribute.<br><br><br><br>The default value is 0.1.<br><br>Get Function: RFmxSpecAn\_ACPGetCarrierRRCFilterAlpha<br>Set Function: RFmxSpecAn\_ACPSetCarrierRRCFilterAlpha|

# ACP Offset

# **RFMXSPECAN\_ATTR\_ACP\_NUMBER\_OF\_OFFSETS**

|**Data Type:**|int32|
| :- | :- |
|**Access:**|read/write|
|**Functions:**|RFmxSpecAn\_SetAttributeI32<br>RFmxSpecAn\_GetAttributeI32|
|**Description:**|Specifies the number of offset channels. <br><br>You do not need to use a selector string to configure or read this attribute for the default signal instance. Refer to the Selector Strings topic for information about the string syntax for named signals.<br><br><br><br>The default value is 1.<br><br>Get Function: RFmxSpecAn\_ACPGetNumberOfOffsets<br>Set Function: RFmxSpecAn\_ACPSetNumberOfOffsets|

# **RFMXSPECAN\_ATTR\_ACP\_OFFSET\_ENABLED**

|**Data Type:**|int32|
| :- | :- |
|**Access:**|read/write|
|**Functions:**|RFmxSpecAn\_SetAttributeI32<br>RFmxSpecAn\_GetAttributeI32|
|**Description:**|Specifies whether to enable the offset channel for ACP measurement. <br><br>Use 'offset(n)' as the selector string to configure or read this attribute.<br><br><br><br>The default value is RFMXSPECAN\_VAL\_ACP\_OFFSET\_FREQUENCY\_ENABLED\_TRUE.<br><br>Get Function: RFmxSpecAn\_ACPGetOffsetEnabled<br>Set Function: RFmxSpecAn\_ACPSetOffsetEnabled|
|**Values:**||

|RFMXSPECAN\_VAL\_ACP\_OFFSET\_FREQUENCY\_ENABLED\_FALSE (0)|Disables the offset channel for ACP measurement. |
| :- | :- |
|RFMXSPECAN\_VAL\_ACP\_OFFSET\_FREQUENCY\_ENABLED\_TRUE (1)|Enables the offset channel for ACP measurement. |

|||
| :- | :- |

# **RFMXSPECAN\_ATTR\_ACP\_OFFSET\_FREQUENCY**

|**Data Type:**|float64|
| :- | :- |
|**Access:**|read/write|
|**Functions:**|RFmxSpecAn\_SetAttributeF64<br>RFmxSpecAn\_GetAttributeF64|
|**Description:**|Specifies the center or edge frequency of the offset channel, relative to the center frequency of the closest carrier as determined by the RFMXSPECAN\_ATTR\_ACP\_OFFSET\_FREQUENCY\_DEFINITION attribute. This value is expressed in Hz. The sign of offset frequency is ignored and the RFMXSPECAN\_ATTR\_ACP\_OFFSET\_SIDEBAND attribute determines whether the upper, lower, or both offsets are measured. <br><br>Use 'offset(n)' as the selector string to configure or read this attribute.<br><br><br><br>The default value is 1 MHz.<br><br>Get Function: RFmxSpecAn\_ACPGetOffsetFrequency<br>Set Function: RFmxSpecAn\_ACPSetOffsetFrequency|

# **RFMXSPECAN\_ATTR\_ACP\_OFFSET\_SIDEBAND**

|**Data Type:**|int32|
| :- | :- |
|**Access:**|read/write|
|**Functions:**|RFmxSpecAn\_SetAttributeI32<br>RFmxSpecAn\_GetAttributeI32|
|**Description:**|Specifies whether the offset channel is present on one side, or on both sides of the carrier. <br><br>Use 'offset(n)' as the selector string to configure or read this attribute.<br><br><br><br>The default value is RFMXSPECAN\_VAL\_ACP\_OFFSET\_SIDEBAND\_BOTH.<br><br>Get Function: RFmxSpecAn\_ACPGetOffsetSideband<br>Set Function: RFmxSpecAn\_ACPSetOffsetSideband|
|**Values:**||

|RFMXSPECAN\_VAL\_ACP\_OFFSET\_SIDEBAND\_NEGATIVE (0)|Configures a lower offset segment to the left of the leftmost carrier. |
| :- | :- |
|RFMXSPECAN\_VAL\_ACP\_OFFSET\_SIDEBAND\_POSITIVE (1)|Configures an upper offset segment to the right of the rightmost carrier. |
|RFMXSPECAN\_VAL\_ACP\_OFFSET\_SIDEBAND\_BOTH (2)|Configures both negative and positive offset segments. |

|||
| :- | :- |

# ACP Offset Power Reference

# **RFMXSPECAN\_ATTR\_ACP\_OFFSET\_POWER\_REFERENCE\_CARRIER**

|**Data Type:**|int32|
| :- | :- |
|**Access:**|read/write|
|**Functions:**|RFmxSpecAn\_SetAttributeI32<br>RFmxSpecAn\_GetAttributeI32|
|**Description:**|Specifies the carrier to be used as power reference to measure the offset channel relative power. The offset channel power is measured only if you set the RFMXSPECAN\_ATTR\_ACP\_CARRIER\_MODE attribute of the reference carrier to RFMXSPECAN\_VAL\_ACP\_CARRIER\_MODE\_ACTIVE. <br><br>Use 'offset(n)' as the selector string to configure or read this attribute.<br><br><br><br>The default value is RFMXSPECAN\_VAL\_ACP\_OFFSET\_POWER\_REFERENCE\_CARRIER\_CLOSEST.<br><br>Get Function: RFmxSpecAn\_ACPGetOffsetPowerReferenceCarrier<br>Set Function: RFmxSpecAn\_ACPSetOffsetPowerReferenceCarrier|
|**Values:**||

|RFMXSPECAN\_VAL\_ACP\_OFFSET\_POWER\_REFERENCE\_CARRIER\_CLOSEST (0)|The measurement uses the power measured in the carrier closest to the offset channel center frequency, as the power reference. |
| :- | :- |
|RFMXSPECAN\_VAL\_ACP\_OFFSET\_POWER\_REFERENCE\_CARRIER\_HIGHEST (1)|The measurement uses the highest power measured among all the active carriers as the power reference. |
|RFMXSPECAN\_VAL\_ACP\_OFFSET\_POWER\_REFERENCE\_CARRIER\_COMPOSITE (2)|The measurement uses the sum of powers measured in all the active carriers as the power reference. |
|RFMXSPECAN\_VAL\_ACP\_OFFSET\_POWER\_REFERENCE\_CARRIER\_SPECIFIC (3)|The measurement uses the power measured in the carrier that has an index specified by the RFMXSPECAN\_ATTR\_ACP\_OFFSET\_POWER\_REFERENCE\_SPECIFIC attribute, as the power reference. |

|||
| :- | :- |

# **RFMXSPECAN\_ATTR\_ACP\_OFFSET\_POWER\_REFERENCE\_SPECIFIC**

|**Data Type:**|int32|
| :- | :- |
|**Access:**|read/write|
|**Functions:**|RFmxSpecAn\_SetAttributeI32<br>RFmxSpecAn\_GetAttributeI32|
|**Description:**|Specifies the index of the carrier to be used as the reference carrier. The power measured in this carrier is used as the power reference for measuring the offset channel relative power, when you set the RFMXSPECAN\_ATTR\_ACP\_OFFSET\_POWER\_REFERENCE\_CARRIER attribute to RFMXSPECAN\_VAL\_ACP\_OFFSET\_POWER\_REFERENCE\_CARRIER\_SPECIFIC. <br><br>Use 'offset(n)' as the selector string to configure or read this attribute.<br><br><br><br>The default value is 0.<br><br>Get Function: RFmxSpecAn\_ACPGetOffsetPowerReferenceSpecific<br>Set Function: RFmxSpecAn\_ACPSetOffsetPowerReferenceSpecific|

# **RFMXSPECAN\_ATTR\_ACP\_OFFSET\_INTEGRATION\_BANDWIDTH**

|**Data Type:**|float64|
| :- | :- |
|**Access:**|read/write|
|**Functions:**|RFmxSpecAn\_SetAttributeF64<br>RFmxSpecAn\_GetAttributeF64|
|**Description:**|Specifies the frequency range, over which the measurement integrates the offset channel power. This value is expressed in Hz. <br><br>Use 'offset(n)' as the selector string to configure or read this attribute.<br><br><br><br>The default value is 1 MHz.<br><br>Get Function: RFmxSpecAn\_ACPGetOffsetIntegrationBandwidth<br>Set Function: RFmxSpecAn\_ACPSetOffsetIntegrationBandwidth|

# **RFMXSPECAN\_ATTR\_ACP\_OFFSET\_RELATIVE\_ATTENUATION**

|**Data Type:**|float64|
| :- | :- |
|**Access:**|read/write|
|**Functions:**|RFmxSpecAn\_SetAttributeF64<br>RFmxSpecAn\_GetAttributeF64|
|**Description:**|Specifies the attenuation relative to the external attenuation specified by the RFMXSPECAN\_ATTR\_EXTERNAL\_ATTENUATION attribute. This value is expressed in dB. Use the ACP Offset Rel Attn attribute to compensate for variations in external attenuation when the offset channels are spread wide in frequency. <br><br>Use 'offset(n)' as the selector string to configure or read this attribute.<br><br><br><br>The default value is 0.<br><br>Get Function: RFmxSpecAn\_ACPGetOffsetRelativeAttenuation<br>Set Function: RFmxSpecAn\_ACPSetOffsetRelativeAttenuation|

# ACP Offset RRC Filter

# **RFMXSPECAN\_ATTR\_ACP\_OFFSET\_RRC\_FILTER\_ENABLED**

|**Data Type:**|int32|
| :- | :- |
|**Access:**|read/write|
|**Functions:**|RFmxSpecAn\_SetAttributeI32<br>RFmxSpecAn\_GetAttributeI32|
|**Description:**|Specifies whether to apply the root-raised-cosine (RRC) filter on the acquired offset channel before measuring the offset channel power. <br><br>Use 'offset(n)' as the selector string to configure or read this attribute.<br><br><br><br>The default value is RFMXSPECAN\_VAL\_ACP\_OFFSET\_RRC\_FILTER\_ENABLED\_FALSE.<br><br>Get Function: RFmxSpecAn\_ACPGetOffsetRRCFilterEnabled<br>Set Function: RFmxSpecAn\_ACPSetOffsetRRCFilterEnabled|
|**Values:**||

|RFMXSPECAN\_VAL\_ACP\_OFFSET\_RRC\_FILTER\_ENABLED\_FALSE (0)|The channel power of the acquired offset channel is measured directly. |
| :- | :- |
|RFMXSPECAN\_VAL\_ACP\_OFFSET\_RRC\_FILTER\_ENABLED\_TRUE (1)|The measurement applies the RRC filter on the acquired offset channel before measuring the offset channel power. |

|||
| :- | :- |

# **RFMXSPECAN\_ATTR\_ACP\_OFFSET\_RRC\_FILTER\_ALPHA**

|**Data Type:**|float64|
| :- | :- |
|**Access:**|read/write|
|**Functions:**|RFmxSpecAn\_SetAttributeF64<br>RFmxSpecAn\_GetAttributeF64|
|**Description:**|Specifies the roll-off factor for the root-raised-cosine (RRC) filter. <br><br>Use 'offset(n)' as the selector string to configure or read this attribute.<br><br><br><br>The default value is 0.1.<br><br>Get Function: RFmxSpecAn\_ACPGetOffsetRRCFilterAlpha<br>Set Function: RFmxSpecAn\_ACPSetOffsetRRCFilterAlpha|

# **RFMXSPECAN\_ATTR\_ACP\_OFFSET\_FREQUENCY\_DEFINITION**

|**Data Type:**|int32|
| :- | :- |
|**Access:**|read/write|
|**Functions:**|RFmxSpecAn\_SetAttributeI32<br>RFmxSpecAn\_GetAttributeI32|
|**Description:**|Specifies the offset frequency definition used to specify the RFMXSPECAN\_ATTR\_ACP\_OFFSET\_FREQUENCY attribute. <br><br>Use 'offset(n)' as the selector string to configure or read this attribute.<br><br><br><br>The default value is RFMXSPECAN\_VAL\_ACP\_CARRIER\_CENTER\_TO\_OFFSET\_CENTER.<br><br>Get Function: RFmxSpecAn\_ACPGetOffsetFrequencyDefinition<br>Set Function: RFmxSpecAn\_ACPSetOffsetFrequencyDefinition|
|**Values:**||

|RFMXSPECAN\_VAL\_ACP\_CARRIER\_CENTER\_TO\_OFFSET\_CENTER (0)|The offset frequency is defined from the center of the closest carrier to the center of the offset channel. |
| :- | :- |
|RFMXSPECAN\_VAL\_ACP\_CARRIER\_CENTER\_TO\_OFFSET\_EDGE (1)|The offset frequency is defined from the center of the closest carrier to the nearest edge of the offset channel. |

|||
| :- | :- |

# ACP RBW Filter

# **RFMXSPECAN\_ATTR\_ACP\_RBW\_FILTER\_AUTO\_BANDWIDTH**

|**Data Type:**|int32|
| :- | :- |
|**Access:**|read/write|
|**Functions:**|RFmxSpecAn\_SetAttributeI32<br>RFmxSpecAn\_GetAttributeI32|
|**Description:**|Specifies whether the measurement computes the resolution bandwidth (RBW).<br><br>You do not need to use a selector string to configure or read this attribute for the default signal instance. Refer to the Selector Strings topic for information about the string syntax for named signals.<br><br>The default value is RFMXSPECAN\_VAL\_ACP\_RBW\_AUTO\_TRUE.<br><br>Get Function: RFmxSpecAn\_ACPGetRBWFilterAutoBandwidth<br>Set Function: RFmxSpecAn\_ACPSetRBWFilterAutoBandwidth|
|**Values:**||

|RFMXSPECAN\_VAL\_ACP\_RBW\_AUTO\_FALSE (0)|The measurement uses the RBW that you specify in the RFMXSPECAN\_ATTR\_ACP\_RBW\_FILTER\_BANDWIDTH attribute. |
| :- | :- |
|RFMXSPECAN\_VAL\_ACP\_RBW\_AUTO\_TRUE (1)|The measurement computes the RBW. |

|||
| :- | :- |

# **RFMXSPECAN\_ATTR\_ACP\_RBW\_FILTER\_BANDWIDTH**

|**Data Type:**|float64|
| :- | :- |
|**Access:**|read/write|
|**Functions:**|RFmxSpecAn\_SetAttributeF64<br>RFmxSpecAn\_GetAttributeF64|
|**Description:**|Specifies the bandwidth of the resolution bandwidth (RBW) filter used to sweep the acquired signal, when you set the RFMXSPECAN\_ATTR\_ACP\_RBW\_FILTER\_AUTO\_BANDWIDTH attribute to RFMXSPECAN\_VAL\_ACP\_RBW\_AUTO\_FALSE. This value is expressed in Hz.<br><br>You do not need to use a selector string to configure or read this attribute for the default signal instance. Refer to the Selector Strings topic for information about the string syntax for named signals.<br><br>The default value is 10 kHz.<br><br>Get Function: RFmxSpecAn\_ACPGetRBWFilterBandwidth<br>Set Function: RFmxSpecAn\_ACPSetRBWFilterBandwidth|

# **RFMXSPECAN\_ATTR\_ACP\_RBW\_FILTER\_TYPE**

|**Data Type:**|int32|
| :- | :- |
|**Access:**|read/write|
|**Functions:**|RFmxSpecAn\_SetAttributeI32<br>RFmxSpecAn\_GetAttributeI32|
|**Description:**|Specifies the shape of the digital resolution bandwidth (RBW) filter.<br><br>You do not need to use a selector string to configure or read this attribute for the default signal instance. Refer to the Selector Strings topic for information about the string syntax for named signals.<br><br>The default value is RFMXSPECAN\_VAL\_ACP\_RBW\_FILTER\_TYPE\_GAUSSIAN.<br><br>Get Function: RFmxSpecAn\_ACPGetRBWFilterType<br>Set Function: RFmxSpecAn\_ACPSetRBWFilterType|
|**Values:**||

|RFMXSPECAN\_VAL\_ACP\_RBW\_FILTER\_TYPE\_FFT\_BASED (0)|No RBW filtering is performed. |
| :- | :- |
|RFMXSPECAN\_VAL\_ACP\_RBW\_FILTER\_TYPE\_GAUSSIAN (1)|An RBW filter with a Gaussian response is applied. |
|RFMXSPECAN\_VAL\_ACP\_RBW\_FILTER\_TYPE\_FLAT (2)|An RBW filter with a flat response is applied. |

|||
| :- | :- |

# **RFMXSPECAN\_ATTR\_ACP\_RBW\_FILTER\_BANDWIDTH\_DEFINITION**

|**Data Type:**|int32|
| :- | :- |
|**Access:**|read/write|
|**Functions:**|RFmxSpecAn\_SetAttributeI32<br>RFmxSpecAn\_GetAttributeI32|
|**Description:**|Specifies the bandwidth definition which you use to specify the value of the RFMXSPECAN\_ATTR\_ACP\_RBW\_FILTER\_BANDWIDTH attribute.<br><br>You do not need to use a selector string to configure or read this attribute for the default signal instance. Refer to the Selector Strings topic for information about the string syntax for named signals.<br><br>The default value is RFMXSPECAN\_VAL\_ACP\_RBW\_FILTER\_BANDWIDTH\_DEFINITION\_3DB.<br><br>Get Function: RFmxSpecAn\_ACPGetRBWFilterBandwidthDefinition<br>Set Function: RFmxSpecAn\_ACPSetRBWFilterBandwidthDefinition|
|**Values:**||

|RFMXSPECAN\_VAL\_ACP\_RBW\_FILTER\_BANDWIDTH\_DEFINITION\_3DB (0)|Defines the RBW in terms of the 3dB bandwidth of the RBW filter. When you set the RFMXSPECAN\_ATTR\_ACP\_RBW\_FILTER\_TYPE attribute to RFMXSPECAN\_VAL\_ACP\_RBW\_FILTER\_TYPE\_FFT\_BASED, RBW is the 3dB bandwidth of the window specified by the RFMXSPECAN\_ATTR\_ACP\_FFT\_WINDOW attribute. |
| :- | :- |
|RFMXSPECAN\_VAL\_ACP\_RBW\_FILTER\_BANDWIDTH\_DEFINITION\_BIN\_WIDTH (2)|Defines the RBW in terms of the bin width of the spectrum computed using FFT when you set the RFMXSPECAN\_ATTR\_ACP\_RBW\_FILTER\_TYPE attribute to FFT Based. |

|||
| :- | :- |

# ACP Sweep Time

# **RFMXSPECAN\_ATTR\_ACP\_SWEEP\_TIME\_AUTO**

|**Data Type:**|int32|
| :- | :- |
|**Access:**|read/write|
|**Functions:**|RFmxSpecAn\_SetAttributeI32<br>RFmxSpecAn\_GetAttributeI32|
|**Description:**|Specifies whether the measurement computes the sweep time.<br><br>You do not need to use a selector string to configure or read this attribute for the default signal instance. Refer to the Selector Strings topic for information about the string syntax for named signals.<br><br>The default value is RFMXSPECAN\_VAL\_ACP\_SWEEP\_TIME\_AUTO\_TRUE.<br><br>Get Function: RFmxSpecAn\_ACPGetSweepTimeAuto<br>Set Function: RFmxSpecAn\_ACPSetSweepTimeAuto|
|**Values:**||

|RFMXSPECAN\_VAL\_ACP\_SWEEP\_TIME\_AUTO\_FALSE (0)|The measurement uses the sweep time that you specify in the RFMXSPECAN\_ATTR\_ACP\_SWEEP\_TIME\_INTERVAL attribute. |
| :- | :- |
|RFMXSPECAN\_VAL\_ACP\_SWEEP\_TIME\_AUTO\_TRUE (1)|The measurement calculates the sweep time based on the value of the RFMXSPECAN\_ATTR\_ACP\_RBW\_FILTER\_BANDWIDTH attribute. |

|||
| :- | :- |

# **RFMXSPECAN\_ATTR\_ACP\_SWEEP\_TIME\_INTERVAL**

|**Data Type:**|float64|
| :- | :- |
|**Access:**|read/write|
|**Functions:**|RFmxSpecAn\_SetAttributeF64<br>RFmxSpecAn\_GetAttributeF64|
|**Description:**|Specifies the sweep time when you set the RFMXSPECAN\_ATTR\_ACP\_SWEEP\_TIME\_AUTO attribute to RFMXSPECAN\_VAL\_ACP\_SWEEP\_TIME\_AUTO\_FALSE. This value is expressed in seconds.<br><br>You do not need to use a selector string to configure or read this attribute for the default signal instance. Refer to the Selector Strings topic for information about the string syntax for named signals.<br><br>The default value is 0.001.<br><br>Get Function: RFmxSpecAn\_ACPGetSweepTimeInterval<br>Set Function: RFmxSpecAn\_ACPSetSweepTimeInterval|

# **RFMXSPECAN\_ATTR\_ACP\_POWER\_UNITS**

|**Data Type:**|int32|
| :- | :- |
|**Access:**|read/write|
|**Functions:**|RFmxSpecAn\_SetAttributeI32<br>RFmxSpecAn\_GetAttributeI32|
|**Description:**|Specifies the units for the absolute power.<br><br>You do not need to use a selector string to configure or read this attribute for the default signal instance. Refer to the Selector Strings topic for information about the string syntax for named signals.<br><br>The default value is RFMXSPECAN\_VAL\_ACP\_POWER\_UNITS\_DBM\_PER\_HZ.<br><br>Get Function: RFmxSpecAn\_ACPGetPowerUnits<br>Set Function: RFmxSpecAn\_ACPSetPowerUnits|
|**Values:**||

|RFMXSPECAN\_VAL\_ACP\_POWER\_UNITS\_DBM (0)|The absolute powers are reported in dBm. |
| :- | :- |
|RFMXSPECAN\_VAL\_ACP\_POWER\_UNITS\_DBM\_PER\_HZ (1)|The absolute powers are reported in dBm/Hz. |

|||
| :- | :- |

# **RFMXSPECAN\_ATTR\_ACP\_MEASUREMENT\_METHOD**

|**Data Type:**|int32|
| :- | :- |
|**Access:**|read/write|
|**Functions:**|RFmxSpecAn\_SetAttributeI32<br>RFmxSpecAn\_GetAttributeI32|
|**Description:**|Specifies the method for performing the ACP measurement.<br><br>You do not need to use a selector string to configure or read this attribute for the default signal instance. Refer to the Selector Strings topic for information about the string syntax for named signals.<br><br>The default value is RFMXSPECAN\_VAL\_ACP\_MEASUREMENT\_METHOD\_NORMAL.<br><br>Get Function: RFmxSpecAn\_ACPGetMeasurementMethod<br>Set Function: RFmxSpecAn\_ACPSetMeasurementMethod|
|**Values:**||

|RFMXSPECAN\_VAL\_ACP\_MEASUREMENT\_METHOD\_NORMAL (0)|The ACP measurement acquires the spectrum using the same signal analyzer setting across frequency bands. Use this method when measurement speed is desirable over higher dynamic range. |
| :- | :- |
|RFMXSPECAN\_VAL\_ACP\_MEASUREMENT\_METHOD\_DYNAMIC\_RANGE (1)|The ACP measurement acquires the spectrum using the hardware-specific optimizations for different frequency bands. Use this method to get the best dynamic range. Supported devices: PXIe-5665/5668 |
|RFMXSPECAN\_VAL\_ACP\_MEASUREMENT\_METHOD\_SEQUENTIAL\_FFT (2)|The ACP measurement acquires I/Q samples for a duration specified by the RFMXSPECAN\_ATTR\_ACP\_SWEEP\_TIME\_INTERVAL attribute. These samples are divided into smaller chunks. The size of each chunk is defined by the RFMXSPECAN\_ATTR\_ACP\_SEQUENTIAL\_FFT\_SIZE attribute. The overlap between the chunks is defined by the RFMXSPECAN\_ATTR\_ACP\_FFT\_OVERLAP\_MODE attribute. FFT is computed on each of these chunks. The resultant FFTs are averaged to get the spectrum and is used to compute ACP. If the total acquired samples is not an integer multiple of the FFT size, the remaining samples at the end of acquisition are not used for the measurement. Use this method to optimize ACP measurement speed. Accuracy of the results may be reduced when using this measurement method. |

|||
| :- | :- |

# ACP Noise Calibration

# **RFMXSPECAN\_ATTR\_ACP\_NOISE\_CALIBRATION\_MODE**

|**Data Type:**|int32|
| :- | :- |
|**Access:**|read/write|
|**Functions:**|RFmxSpecAn\_SetAttributeI32<br>RFmxSpecAn\_GetAttributeI32|
|**Description:**|Specifies whether the noise calibration and measurement is performed manually by the user or automatically by RFmx. Refer to the measurement guidelines section in the Noise Compensation Algorithm topic for more information.<br><br>You do not need to use a selector string to configure or read this attribute for the default signal instance. Refer to the Selector Strings topic for information about the string syntax for named signals.<br><br>The default value is RFMXSPECAN\_VAL\_ACP\_NOISE\_CALIBRATION\_MODE\_AUTO.<br><br>Get Function: RFmxSpecAn\_ACPGetNoiseCalibrationMode<br>Set Function: RFmxSpecAn\_ACPSetNoiseCalibrationMode|
|**Values:**||

|RFMXSPECAN\_VAL\_ACP\_NOISE\_CALIBRATION\_MODE\_MANUAL (0)|When you set the RFMXSPECAN\_ATTR\_ACP\_MEASUREMENT\_MODE attribute to RFMXSPECAN\_VAL\_ACP\_MEASUREMENT\_MODE\_CALIBRATE\_NOISE\_FLOOR, you can initiate instrument noise calibration for the ACP measurement manually. When you set the RFMXSPECAN\_ATTR\_ACP\_MEASUREMENT\_MODE attribute to RFMXSPECAN\_VAL\_ACP\_MEASUREMENT\_MODE\_MEASURE, you can initiate the ACP measurement manually. |
| :- | :- |
|RFMXSPECAN\_VAL\_ACP\_NOISE\_CALIBRATION\_MODE\_AUTO (1)|When you set the RFMXSPECAN\_ATTR\_ACP\_NOISE\_COMPENSATION\_ENABLED to RFMXSPECAN\_VAL\_ACP\_NOISE\_COMPENSATION\_ENABLED\_TRUE, RFmx sets the Input Isolation Enabled attribute to Enabled and calibrates the instrument noise in the current state of the instrument. RFmx then resets the Input Isolation Enabled attribute and performs the ACP measurement, including compensation for noise of the instrument. RFmx skips noise calibration in this mode if valid noise calibration data is already cached. When you set the RFMXSPECAN\_ATTR\_ACP\_NOISE\_COMPENSATION\_ENABLED attribute to RFMXSPECAN\_VAL\_ACP\_NOISE\_COMPENSATION\_ENABLED\_FALSE, RFmx does not calibrate instrument noise and only performs the ACP measurement without compensating for noise of the instrument. |

|||
| :- | :- |

# **RFMXSPECAN\_ATTR\_ACP\_NOISE\_CALIBRATION\_AVERAGING\_AUTO**

|**Data Type:**|int32|
| :- | :- |
|**Access:**|read/write|
|**Functions:**|RFmxSpecAn\_SetAttributeI32<br>RFmxSpecAn\_GetAttributeI32|
|**Description:**|Specifies whether RFmx automatically computes the averaging count used for instrument noise calibration.<br><br>You do not need to use a selector string to configure or read this attribute for the default signal instance. Refer to the Selector Strings topic for information about the string syntax for named signals.<br><br>The default value is RFMXSPECAN\_VAL\_ACP\_NOISE\_CALIBRATION\_AVERAGING\_AUTO\_TRUE.<br><br>Get Function: RFmxSpecAn\_ACPGetNoiseCalibrationAveragingAuto<br>Set Function: RFmxSpecAn\_ACPSetNoiseCalibrationAveragingAuto|
|**Values:**||

|RFMXSPECAN\_VAL\_ACP\_NOISE\_CALIBRATION\_AVERAGING\_AUTO\_FALSE (0)|RFmx uses the averages that you set for the RFMXSPECAN\_ATTR\_ACP\_NOISE\_CALIBRATION\_AVERAGING\_COUNT attribute. |
| :- | :- |
|RFMXSPECAN\_VAL\_ACP\_NOISE\_CALIBRATION\_AVERAGING\_AUTO\_TRUE (1)|When you set the RFMXSPECAN\_ATTR\_ACP\_MEASUREMENT\_METHOD attribute to RFMXSPECAN\_VAL\_ACP\_MEASUREMENT\_METHOD\_NORMAL, RFmx uses a noise calibration averaging count of 32. When you set the RFMXSPECAN\_ATTR\_ACP\_MEASUREMENT\_METHOD attribute to RFMXSPECAN\_VAL\_ACP\_MEASUREMENT\_METHOD\_DYNAMIC\_RANGE and the sweep time is less than 5 ms, RFmx uses a noise calibration averaging count of 15. When you set the RFMXSPECAN\_ATTR\_ACP\_MEASUREMENT\_METHOD attribute to RFMXSPECAN\_VAL\_ACP\_MEASUREMENT\_METHOD\_DYNAMIC\_RANGE and the sweep time is greater than or equal to 5 ms, RFmx uses a noise calibration averaging count of 5. |

|||
| :- | :- |

# **RFMXSPECAN\_ATTR\_ACP\_NOISE\_CALIBRATION\_AVERAGING\_COUNT**

|**Data Type:**|int32|
| :- | :- |
|**Access:**|read/write|
|**Functions:**|RFmxSpecAn\_SetAttributeI32<br>RFmxSpecAn\_GetAttributeI32|
|**Description:**|Specifies the averaging count used for noise calibration when you set the RFMXSPECAN\_ATTR\_ACP\_NOISE\_CALIBRATION\_AVERAGING\_AUTO attribute to RFMXSPECAN\_VAL\_ACP\_NOISE\_CALIBRATION\_AVERAGING\_AUTO\_FALSE.<br><br>You do not need to use a selector string to configure or read this attribute for the default signal instance. Refer to the Selector Strings topic for information about the string syntax for named signals.<br><br>The default value is 32.<br><br>Get Function: RFmxSpecAn\_ACPGetNoiseCalibrationAveragingCount<br>Set Function: RFmxSpecAn\_ACPSetNoiseCalibrationAveragingCount|

# ACP Noise Compensation

# **RFMXSPECAN\_ATTR\_ACP\_NOISE\_COMPENSATION\_ENABLED**

|**Data Type:**|int32|
| :- | :- |
|**Access:**|read/write|
|**Functions:**|RFmxSpecAn\_SetAttributeI32<br>RFmxSpecAn\_GetAttributeI32|
|**Description:**|Specifies whether RFmx compensates for the instrument noise while performing the measurement when you set the RFMXSPECAN\_ATTR\_ACP\_NOISE\_CALIBRATION\_MODE attribute to RFMXSPECAN\_VAL\_ACP\_NOISE\_CALIBRATION\_MODE\_AUTO, or when you set the RFMXSPECAN\_ATTR\_ACP\_NOISE\_CALIBRATION\_MODE attribute to RFMXSPECAN\_VAL\_ACP\_NOISE\_CALIBRATION\_MODE\_MANUAL and RFMXSPECAN\_ATTR\_ACP\_MEASUREMENT\_MODE to RFMXSPECAN\_VAL\_ACP\_MEASUREMENT\_MODE\_MEASURE. Refer to the Noise Compensation Algorithm topic for more information.<br><br>You do not need to use a selector string to configure or read this attribute for the default signal instance. Refer to the Selector Strings topic for information about the string syntax for named signals.<br><br>The default value is RFMXSPECAN\_VAL\_ACP\_NOISE\_COMPENSATION\_ENABLED\_FALSE.<br><br>Get Function: RFmxSpecAn\_ACPGetNoiseCompensationEnabled<br>Set Function: RFmxSpecAn\_ACPSetNoiseCompensationEnabled|
|**Values:**||

|RFMXSPECAN\_VAL\_ACP\_NOISE\_COMPENSATION\_ENABLED\_FALSE (0)|Disables noise compensation. |
| :- | :- |
|RFMXSPECAN\_VAL\_ACP\_NOISE\_COMPENSATION\_ENABLED\_TRUE (1)|Enables noise compensation. |

|||
| :- | :- |

# **RFMXSPECAN\_ATTR\_ACP\_NOISE\_COMPENSATION\_TYPE**

|**Data Type:**|int32|
| :- | :- |
|**Access:**|read/write|
|**Functions:**|RFmxSpecAn\_SetAttributeI32<br>RFmxSpecAn\_GetAttributeI32|
|**Description:**|Specifies the noise compensation type. Refer to the Noise Compensation Algorithm topic for more information.<br><br>You do not need to use a selector string to configure or read this attribute for the default signal instance. Refer to the Selector Strings topic for information about the string syntax for named signals.<br><br>The default value is RFMXSPECAN\_VAL\_ACP\_NOISE\_COMPENSATION\_TYPE\_ANALYZER\_AND\_TERMINATION.<br><br>Get Function: RFmxSpecAn\_ACPGetNoiseCompensationType<br>Set Function: RFmxSpecAn\_ACPSetNoiseCompensationType|
|**Values:**||

|RFMXSPECAN\_VAL\_ACP\_NOISE\_COMPENSATION\_TYPE\_ANALYZER\_AND\_TERMINATION (0)|Compensates for noise from the analyzer and the 50-ohm termination. The measured power values are in excess of the thermal noise floor. |
| :- | :- |
|RFMXSPECAN\_VAL\_ACP\_NOISE\_COMPENSATION\_TYPE\_ANALYZER\_ONLY (1)|Compensates for the analyzer noise only. |

|||
| :- | :- |

# ACP Averaging

# **RFMXSPECAN\_ATTR\_ACP\_AVERAGING\_ENABLED**

|**Data Type:**|int32|
| :- | :- |
|**Access:**|read/write|
|**Functions:**|RFmxSpecAn\_SetAttributeI32<br>RFmxSpecAn\_GetAttributeI32|
|**Description:**|Specifies whether to enable averaging for the ACP measurement.<br><br>You do not need to use a selector string to configure or read this attribute for the default signal instance. Refer to the Selector Strings topic for information about the string syntax for named signals.<br><br>The default value is RFMXSPECAN\_VAL\_ACP\_AVERAGING\_ENABLED\_FALSE.<br><br>Get Function: RFmxSpecAn\_ACPGetAveragingEnabled<br>Set Function: RFmxSpecAn\_ACPSetAveragingEnabled|
|**Values:**||

|RFMXSPECAN\_VAL\_ACP\_AVERAGING\_ENABLED\_FALSE (0)|The measurement is performed on a single acquisition. |
| :- | :- |
|RFMXSPECAN\_VAL\_ACP\_AVERAGING\_ENABLED\_TRUE (1)|The ACP measurement uses the RFMXSPECAN\_ATTR\_ACP\_AVERAGING\_COUNT attribute as the number of acquisitions over which the ACP measurement is averaged. |

|||
| :- | :- |

# **RFMXSPECAN\_ATTR\_ACP\_AVERAGING\_COUNT**

|**Data Type:**|int32|
| :- | :- |
|**Access:**|read/write|
|**Functions:**|RFmxSpecAn\_SetAttributeI32<br>RFmxSpecAn\_GetAttributeI32|
|**Description:**|Specifies the number of acquisitions used for averaging when you set the RFMXSPECAN\_ATTR\_ACP\_AVERAGING\_ENABLED attribute to RFMXSPECAN\_VAL\_ACP\_AVERAGING\_ENABLED\_TRUE.<br><br>You do not need to use a selector string to configure or read this attribute for the default signal instance. Refer to the Selector Strings topic for information about the string syntax for named signals.<br><br>The default value is 10.<br><br>Get Function: RFmxSpecAn\_ACPGetAveragingCount<br>Set Function: RFmxSpecAn\_ACPSetAveragingCount|

# **RFMXSPECAN\_ATTR\_ACP\_AVERAGING\_TYPE**

|**Data Type:**|int32|
| :- | :- |
|**Access:**|read/write|
|**Functions:**|RFmxSpecAn\_SetAttributeI32<br>RFmxSpecAn\_GetAttributeI32|
|**Description:**|Specifies the averaging type for averaging multiple spectrum acquisitions. The averaged spectrum is used for ACP measurement.<br><br>You do not need to use a selector string to configure or read this attribute for the default signal instance. Refer to the Selector Strings topic for information about the string syntax for named signals.<br><br>The default value is RFMXSPECAN\_VAL\_ACP\_AVERAGING\_TYPE\_RMS.<br><br>Get Function: RFmxSpecAn\_ACPGetAveragingType<br>Set Function: RFmxSpecAn\_ACPSetAveragingType|
|**Values:**||

|RFMXSPECAN\_VAL\_ACP\_AVERAGING\_TYPE\_RMS (0)|The power spectrum is linearly averaged. RMS averaging reduces signal fluctuations but not the noise floor. |
| :- | :- |
|RFMXSPECAN\_VAL\_ACP\_AVERAGING\_TYPE\_LOG (1)|The power spectrum is averaged in a logarithmic scale. |
|RFMXSPECAN\_VAL\_ACP\_AVERAGING\_TYPE\_SCALAR (2)|The square root of the power spectrum is averaged. |
|RFMXSPECAN\_VAL\_ACP\_AVERAGING\_TYPE\_MAXIMUM (3)|The peak power in the spectrum at each frequency bin is retained from one acquisition to the next. |
|RFMXSPECAN\_VAL\_ACP\_AVERAGING\_TYPE\_MINIMUM (4)|The least power in the spectrum at each frequency bin is retained from one acquisition to the next. |

|||
| :- | :- |

# ACP FFT

# **RFMXSPECAN\_ATTR\_ACP\_FFT\_WINDOW**

|**Data Type:**|int32|
| :- | :- |
|**Access:**|read/write|
|**Functions:**|RFmxSpecAn\_SetAttributeI32<br>RFmxSpecAn\_GetAttributeI32|
|**Description:**|Specifies the FFT window type to use to reduce spectral leakage.<br><br>You do not need to use a selector string to configure or read this attribute for the default signal instance. Refer to the Selector Strings topic for information about the string syntax for named signals.<br><br>The default value is RFMXSPECAN\_VAL\_ACP\_FFT\_WINDOW\_FLAT\_TOP.<br><br>Get Function: RFmxSpecAn\_ACPGetFFTWindow<br>Set Function: RFmxSpecAn\_ACPSetFFTWindow|
|**Values:**||

|RFMXSPECAN\_VAL\_ACP\_FFT\_WINDOW\_NONE (0)|Analyzes transients for which duration is shorter than the window length. You can also use this window type to separate two tones with frequencies close to each other but with almost equal amplitudes. |
| :- | :- |
|RFMXSPECAN\_VAL\_ACP\_FFT\_WINDOW\_FLAT\_TOP (1)|Measures single-tone amplitudes accurately. |
|RFMXSPECAN\_VAL\_ACP\_FFT\_WINDOW\_HANNING (2)|Analyzes transients for which duration is longer than the window length. You can also use this window type to provide better frequency resolution for noise measurements. |
|RFMXSPECAN\_VAL\_ACP\_FFT\_WINDOW\_HAMMING (3)|Analyzes closely-spaced sine waves. |
|RFMXSPECAN\_VAL\_ACP\_FFT\_WINDOW\_GAUSSIAN (4)|Provides a good balance of spectral leakage, frequency resolution, and amplitude attenuation. Hence, this windowing is useful for time-frequency analysis. |
|RFMXSPECAN\_VAL\_ACP\_FFT\_WINDOW\_BLACKMAN (5)|Analyzes single tone because it has a low maximum side lobe level and a high side lobe roll-off rate. |
|RFMXSPECAN\_VAL\_ACP\_FFT\_WINDOW\_BLACKMAN\_HARRIS (6)|Useful as a good general purpose window, having side lobe rejection greater than 90 dB and having a moderately wide main lobe. |
|RFMXSPECAN\_VAL\_ACP\_FFT\_WINDOW\_KAISER\_BESSEL (7)|Separates two tones with frequencies close to each other but with widely-differing amplitudes. |

|||
| :- | :- |

# **RFMXSPECAN\_ATTR\_ACP\_FFT\_PADDING**

|**Data Type:**|float64|
| :- | :- |
|**Access:**|read/write|
|**Functions:**|RFmxSpecAn\_SetAttributeF64<br>RFmxSpecAn\_GetAttributeF64|
|**Description:**|Specifies the factor by which the time-domain waveform is zero-padded before fast Fourier transform (FFT). The FFT size is given by the following formula: <br><br>waveform size \* padding <br><br>This attribute is used only when the acquisition span is less than the device instantaneous bandwidth of the device.<br><br>You do not need to use a selector string to configure or read this attribute for the default signal instance. Refer to the Selector Strings topic for information about the string syntax for named signals.<br><br>The default value is -1.<br><br>Get Function: RFmxSpecAn\_ACPGetFFTPadding<br>Set Function: RFmxSpecAn\_ACPSetFFTPadding|

# **RFMXSPECAN\_ATTR\_ACP\_FFT\_OVERLAP\_MODE**

|**Data Type:**|int32|
| :- | :- |
|**Access:**|read/write|
|**Functions:**|RFmxSpecAn\_SetAttributeI32<br>RFmxSpecAn\_GetAttributeI32|
|**Description:**|Specifies the overlap mode when you set the RFMXSPECAN\_ATTR\_ACP\_MEASUREMENT\_METHOD attribute to RFMXSPECAN\_VAL\_ACP\_MEASUREMENT\_METHOD\_SEQUENTIAL\_FFT.<br><br>You do not need to use a selector string to configure or read this attribute for the default signal instance. Refer to the Selector Strings topic for information about the string syntax for named signals.<br><br>The default value is RFMXSPECAN\_VAL\_ACP\_FFT\_OVERLAP\_MODE\_DISABLED.<br><br>Get Function: RFmxSpecAn\_ACPGetFFTOverlapMode<br>Set Function: RFmxSpecAn\_ACPSetFFTOverlapMode|
|**Values:**||

|RFMXSPECAN\_VAL\_ACP\_FFT\_OVERLAP\_MODE\_DISABLED (0)|Disables the overlap between the chunks. |
| :- | :- |
|RFMXSPECAN\_VAL\_ACP\_FFT\_OVERLAP\_MODE\_AUTOMATIC (1)|Measurement sets the overlap based on the value you have set for the RFMXSPECAN\_ATTR\_ACP\_FFT\_WINDOW attribute. When you set the RFMXSPECAN\_ATTR\_ACP\_FFT\_WINDOW attribute to any value other than RFMXSPECAN\_VAL\_ACP\_FFT\_WINDOW\_NONE, the number of overlapped samples between consecutive chunks is set to 50% of the value of the RFMXSPECAN\_ATTR\_ACP\_SEQUENTIAL\_FFT\_SIZE attribute. When you set the RFMXSPECAN\_ATTR\_ACP\_FFT\_WINDOW attribute to RFMXSPECAN\_VAL\_ACP\_FFT\_WINDOW\_NONE, the chunks are not overlapped and the overlap is set to 0%. |
|RFMXSPECAN\_VAL\_ACP\_FFT\_OVERLAP\_MODE\_USER\_DEFINED (2)|Measurement uses the overlap that you specify in the RFMXSPECAN\_ATTR\_ACP\_FFT\_OVERLAP attribute. |

|||
| :- | :- |

# **RFMXSPECAN\_ATTR\_ACP\_FFT\_OVERLAP**

|**Data Type:**|float64|
| :- | :- |
|**Access:**|read/write|
|**Functions:**|RFmxSpecAn\_SetAttributeF64<br>RFmxSpecAn\_GetAttributeF64|
|**Description:**|Specifies the samples to overlap between the consecutive chunks as a percentage of the RFMXSPECAN\_ATTR\_ACP\_SEQUENTIAL\_FFT\_SIZE attribute when you set the RFMXSPECAN\_ATTR\_ACP\_MEASUREMENT\_METHOD attribute to RFMXSPECAN\_VAL\_ACP\_MEASUREMENT\_METHOD\_SEQUENTIAL\_FFT and the RFMXSPECAN\_ATTR\_ACP\_FFT\_OVERLAP\_MODE attribute to RFMXSPECAN\_VAL\_ACP\_FFT\_OVERLAP\_MODE\_USER\_DEFINED. This value is expressed as a percentage.<br><br>You do not need to use a selector string to configure or read this attribute for the default signal instance. Refer to the Selector Strings topic for information about the string syntax for named signals.<br><br>The default value is 0.<br><br>Get Function: RFmxSpecAn\_ACPGetFFTOverlap<br>Set Function: RFmxSpecAn\_ACPSetFFTOverlap|

# **RFMXSPECAN\_ATTR\_ACP\_MEASUREMENT\_MODE**

|**Data Type:**|int32|
| :- | :- |
|**Access:**|read/write|
|**Functions:**|RFmxSpecAn\_SetAttributeI32<br>RFmxSpecAn\_GetAttributeI32|
|**Description:**|Specifies whether the measurement calibrates the noise floor of analyzer or performs the ACP measurement. Refer to the measurement guidelines section in the Noise Compensation Algorithm topic for more information.<br><br>You do not need to use a selector string to configure or read this attribute for the default signal instance. Refer to the Selector Strings topic for information about the string syntax for named signals.<br><br>The default value is RFMXSPECAN\_VAL\_ACP\_MEASUREMENT\_MODE\_MEASURE.<br><br>Get Function: RFmxSpecAn\_ACPGetMeasurementMode<br>Set Function: RFmxSpecAn\_ACPSetMeasurementMode|
|**Values:**||

|RFMXSPECAN\_VAL\_ACP\_MEASUREMENT\_MODE\_MEASURE (0)|ACP measurement is performed on the acquired signal. |
| :- | :- |
|RFMXSPECAN\_VAL\_ACP\_MEASUREMENT\_MODE\_CALIBRATE\_NOISE\_FLOOR (1)|Manual noise calibration of the signal analyzer is performed for the ACP measurement. |

|||
| :- | :- |

# ACP Advanced

# **RFMXSPECAN\_ATTR\_ACP\_IF\_OUTPUT\_POWER\_OFFSET\_AUTO**

|**Data Type:**|int32|
| :- | :- |
|**Access:**|read/write|
|**Functions:**|RFmxSpecAn\_SetAttributeI32<br>RFmxSpecAn\_GetAttributeI32|
|**Description:**|Specifies whether the measurement computes an IF output power level offset for the offset channels to improve the dynamic range of the ACP measurement. This attribute is used only if you set the RFMXSPECAN\_ATTR\_ACP\_MEASUREMENT\_METHOD attribute to RFMXSPECAN\_VAL\_ACP\_MEASUREMENT\_METHOD\_DYNAMIC\_RANGE.<br><br>You do not need to use a selector string to configure or read this attribute for the default signal instance. Refer to the Selector Strings topic for information about the string syntax for named signals.<br><br>The default value is RFMXSPECAN\_VAL\_ACP\_IF\_OUTPUT\_POWER\_OFFSET\_AUTO\_TRUE.<br><br>Get Function: RFmxSpecAn\_ACPGetIFOutputPowerOffsetAuto<br>Set Function: RFmxSpecAn\_ACPSetIFOutputPowerOffsetAuto|
|**Values:**||

|RFMXSPECAN\_VAL\_ACP\_IF\_OUTPUT\_POWER\_OFFSET\_AUTO\_FALSE (0)|The measurement sets the IF output power level offset using the values of the RFMXSPECAN\_ATTR\_ACP\_NEAR\_IF\_OUTPUT\_POWER\_OFFSET and RFMXSPECAN\_ATTR\_ACP\_FAR\_IF\_OUTPUT\_POWER\_OFFSET attributes. |
| :- | :- |
|RFMXSPECAN\_VAL\_ACP\_IF\_OUTPUT\_POWER\_OFFSET\_AUTO\_TRUE (1)|The measurement automatically computes an IF output power level offset for the offset channels to improve the dynamic range of the ACP measurement. |

|||
| :- | :- |

# **RFMXSPECAN\_ATTR\_ACP\_NEAR\_IF\_OUTPUT\_POWER\_OFFSET**

|**Data Type:**|float64|
| :- | :- |
|**Access:**|read/write|
|**Functions:**|RFmxSpecAn\_SetAttributeF64<br>RFmxSpecAn\_GetAttributeF64|
|**Description:**|Specifies the offset by which to adjust the IF output power level for offset channels that are near to the carrier channel to improve the dynamic range. This value is expressed in dB. This attribute is used only if you set the RFMXSPECAN\_ATTR\_ACP\_MEASUREMENT\_METHOD attribute to RFMXSPECAN\_VAL\_ACP\_MEASUREMENT\_METHOD\_DYNAMIC\_RANGE and set the RFMXSPECAN\_ATTR\_ACP\_IF\_OUTPUT\_POWER\_OFFSET\_AUTO attribute to RFMXSPECAN\_VAL\_ACP\_IF\_OUTPUT\_POWER\_OFFSET\_AUTO\_FALSE.<br><br>You do not need to use a selector string to configure or read this attribute for the default signal instance. Refer to the Selector Strings topic for information about the string syntax for named signals.<br><br>The default value is 10 dB.<br><br>Get Function: RFmxSpecAn\_ACPGetNearIFOutputPowerOffset<br>Set Function: RFmxSpecAn\_ACPSetNearIFOutputPowerOffset|

# **RFMXSPECAN\_ATTR\_ACP\_FAR\_IF\_OUTPUT\_POWER\_OFFSET**

|**Data Type:**|float64|
| :- | :- |
|**Access:**|read/write|
|**Functions:**|RFmxSpecAn\_SetAttributeF64<br>RFmxSpecAn\_GetAttributeF64|
|**Description:**|Specifies the offset by which to adjust the IF output power level for offset channels that are far from the carrier channel to improve the dynamic range. This value is expressed in dB. This attribute is used only if you set the RFMXSPECAN\_ATTR\_ACP\_MEASUREMENT\_METHOD attribute to RFMXSPECAN\_VAL\_ACP\_MEASUREMENT\_METHOD\_DYNAMIC\_RANGE and set the RFMXSPECAN\_ATTR\_ACP\_IF\_OUTPUT\_POWER\_OFFSET\_AUTO attribute to RFMXSPECAN\_VAL\_ACP\_IF\_OUTPUT\_POWER\_OFFSET\_AUTO\_FALSE.<br><br>You do not need to use a selector string to configure or read this attribute for the default signal instance. Refer to the Selector Strings topic for information about the string syntax for named signals.<br><br>The default value is 20 dB.<br><br>Get Function: RFmxSpecAn\_ACPGetFarIFOutputPowerOffset<br>Set Function: RFmxSpecAn\_ACPSetFarIFOutputPowerOffset|

# **RFMXSPECAN\_ATTR\_ACP\_SEQUENTIAL\_FFT\_SIZE**

|**Data Type:**|int32|
| :- | :- |
|**Access:**|read/write|
|**Functions:**|RFmxSpecAn\_SetAttributeI32<br>RFmxSpecAn\_GetAttributeI32|
|**Description:**|Specifies the FFT size when you set the RFMXSPECAN\_ATTR\_ACP\_MEASUREMENT\_METHOD attribute to RFMXSPECAN\_VAL\_ACP\_MEASUREMENT\_METHOD\_SEQUENTIAL\_FFT.<br><br><br><br>The default value is 512.<br><br>Get Function: RFmxSpecAn\_ACPGetSequentialFFTSize<br>Set Function: RFmxSpecAn\_ACPSetSequentialFFTSize|

# **RFMXSPECAN\_ATTR\_ACP\_AMPLITUDE\_CORRECTION\_TYPE**

|**Data Type:**|int32|
| :- | :- |
|**Access:**|read/write|
|**Functions:**|RFmxSpecAn\_SetAttributeI32<br>RFmxSpecAn\_GetAttributeI32|
|**Description:**|Specifies whether the amplitude of the frequency bins, used in the measurement, is corrected for external attenuation at the RF center frequency, or at the individual frequency bins. Use the RFmxInstr\_CfgExternalAttenuationTable function to configure the external attenuation table.<br><br>You do not need to use a selector string to configure or read this attribute for the default signal instance. Refer to the Selector Strings topic for information about the string syntax for named signals.<br><br>The default value is RFMXSPECAN\_VAL\_ACP\_AMPLITUDE\_CORRECTION\_TYPE\_RF\_CENTER\_FREQUENCY.<br><br>Get Function: RFmxSpecAn\_ACPGetAmplitudeCorrectionType<br>Set Function: RFmxSpecAn\_ACPSetAmplitudeCorrectionType|
|**Values:**||

|RFMXSPECAN\_VAL\_ACP\_AMPLITUDE\_CORRECTION\_TYPE\_RF\_CENTER\_FREQUENCY (0)|All the frequency bins in the spectrum are compensated with a single external attenuation value that corresponds to the RF center frequency. |
| :- | :- |
|RFMXSPECAN\_VAL\_ACP\_AMPLITUDE\_CORRECTION\_TYPE\_SPECTRUM\_FREQUENCY\_BIN (1)|An individual frequency bin in the spectrum is compensated with the external attenuation value corresponding to that frequency. |

|||
| :- | :- |

# **RFMXSPECAN\_ATTR\_ACP\_ALL\_TRACES\_ENABLED**

|**Data Type:**|int32|
| :- | :- |
|**Access:**|read/write|
|**Functions:**|RFmxSpecAn\_SetAttributeI32<br>RFmxSpecAn\_GetAttributeI32|
|**Description:**|Specifies whether to enable the traces to be stored and retrieved after performing the ACP measurement.<br><br>You do not need to use a selector string to configure or read this attribute for the default signal instance. Refer to the Selector Strings topic for information about the string syntax for named signals.<br><br>The default value is RFMXSPECAN\_VAL\_FALSE.<br><br>Get Function: RFmxSpecAn\_ACPGetAllTracesEnabled<br>Set Function: RFmxSpecAn\_ACPSetAllTracesEnabled|

# **RFMXSPECAN\_ATTR\_ACP\_NUMBER\_OF\_ANALYSIS\_THREADS**

|**Data Type:**|int32|
| :- | :- |
|**Access:**|read/write|
|**Functions:**|RFmxSpecAn\_SetAttributeI32<br>RFmxSpecAn\_GetAttributeI32|
|**Description:**|Specifies the maximum number of threads used for parallelism for adjacent channel power (ACP) measurement.<br><br>The number of threads can range from 1 to the number of physical cores. The number of threads you set may not be used in calculations. The actual number of threads used depends on the problem size, system resources, data availability, and other considerations. <br><br>You do not need to use a selector string to configure or read this attribute for the default signal instance. Refer to the Selector Strings topic for information about the string syntax for named signals.<br><br>The default value is 1.<br><br>Get Function: RFmxSpecAn\_ACPGetNumberOfAnalysisThreads<br>Set Function: RFmxSpecAn\_ACPSetNumberOfAnalysisThreads|

# ACP Results

# **RFMXSPECAN\_ATTR\_ACP\_RESULTS\_TOTAL\_CARRIER\_POWER**

|**Data Type:**|float64|
| :- | :- |
|**Access:**|read only|
|**Functions:**|RFmxSpecAn\_GetAttributeF64|
|**Description:**|Returns the total integrated power, in dBm, of all the active carriers measured when you set the RFMXSPECAN\_ATTR\_ACP\_POWER\_UNITS attribute to RFMXSPECAN\_VAL\_ACP\_POWER\_UNITS\_DBM. <br><br>Returns the power spectral density, in dBm/Hz, based on the power in all the active carriers measured when you set the RFMXSPECAN\_ATTR\_ACP\_POWER\_UNITS attribute to RFMXSPECAN\_VAL\_ACP\_POWER\_UNITS\_DBM\_PER\_HZ.<br><br>You do not need to use a selector string to read this result for default signal and result instance. Refer to the Selector Strings topic for information about the string syntax for named signals and results.<br><br>Get Function: RFmxSpecAn\_ACPGetResultsTotalCarrierPower|

# **RFMXSPECAN\_ATTR\_ACP\_RESULTS\_FREQUENCY\_RESOLUTION**

|**Data Type:**|float64|
| :- | :- |
|**Access:**|read only|
|**Functions:**|RFmxSpecAn\_GetAttributeF64|
|**Description:**|Returns the frequency bin spacing of the spectrum acquired by the measurement. This value is expressed in Hz.<br><br>You do not need to use a selector string to read this result for default signal and result instance. Refer to the Selector Strings topic for information about the string syntax for named signals and results.<br><br>Get Function: RFmxSpecAn\_ACPGetResultsFrequencyResolution|

# ACP Results Carrier

# **RFMXSPECAN\_ATTR\_ACP\_RESULTS\_CARRIER\_FREQUENCY**

|**Data Type:**|float64|
| :- | :- |
|**Access:**|read only|
|**Functions:**|RFmxSpecAn\_GetAttributeF64|
|**Description:**|Returns the center frequency of the carrier relative to the Center Frequency attribute. This value is expressed in Hz. <br><br>Use 'carrier(n)' as the selector string to read this result.<br><br><br><br>Get Function: RFmxSpecAn\_ACPGetResultsCarrierFrequency|

# **RFMXSPECAN\_ATTR\_ACP\_RESULTS\_CARRIER\_INTEGRATION\_BANDWIDTH**

|**Data Type:**|float64|
| :- | :- |
|**Access:**|read only|
|**Functions:**|RFmxSpecAn\_GetAttributeF64|
|**Description:**|Returns the frequency range, over which the measurement integrates the carrier power. This value is expressed in Hz. <br><br>Use 'carrier(n)' as the selector string to read this result.<br><br><br><br>Get Function: RFmxSpecAn\_ACPGetResultsCarrierIntegrationBandwidth|

# **RFMXSPECAN\_ATTR\_ACP\_RESULTS\_CARRIER\_ABSOLUTE\_POWER**

|**Data Type:**|float64|
| :- | :- |
|**Access:**|read only|
|**Functions:**|RFmxSpecAn\_GetAttributeF64|
|**Description:**|Returns the measured carrier power. <br><br>Use 'carrier(n)' as the selector string to read this result.<br><br>The carrier power is reported in dBm when you set the RFMXSPECAN\_ATTR\_ACP\_POWER\_UNITS attribute to RFMXSPECAN\_VAL\_ACP\_POWER\_UNITS\_DBM, and in dBm/Hz when you set the RFMXSPECAN\_ATTR\_ACP\_POWER\_UNITS attribute to RFMXSPECAN\_VAL\_ACP\_POWER\_UNITS\_DBM\_PER\_HZ.<br><br>Get Function: RFmxSpecAn\_ACPGetResultsCarrierAbsolutePower|

# **RFMXSPECAN\_ATTR\_ACP\_RESULTS\_CARRIER\_TOTAL\_RELATIVE\_POWER**

|**Data Type:**|float64|
| :- | :- |
|**Access:**|read only|
|**Functions:**|RFmxSpecAn\_GetAttributeF64|
|**Description:**|Returns the carrier power measured relative to the total carrier power of all active carriers. This value is expressed in dB. <br><br>Use 'carrier(n)' as the selector string to read this result.<br><br><br><br>Get Function: RFmxSpecAn\_ACPGetResultsCarrierTotalRelativePower|

# ACP Results Lower Offset

# **RFMXSPECAN\_ATTR\_ACP\_RESULTS\_LOWER\_OFFSET\_FREQUENCY\_REFERENCE\_CARRIER**

|**Data Type:**|int32|
| :- | :- |
|**Access:**|read only|
|**Functions:**|RFmxSpecAn\_GetAttributeI32|
|**Description:**|Returns the index of the carrier used as a reference to define the center frequency of the lower (negative) offset channel. Lower offset channels are channels that are to the left of the carrier. <br><br>Use 'offset(n)' as the selector string to read this result.<br><br><br><br>Get Function: RFmxSpecAn\_ACPGetResultsLowerOffsetFrequencyReferenceCarrier|

# **RFMXSPECAN\_ATTR\_ACP\_RESULTS\_LOWER\_OFFSET\_FREQUENCY**

|**Data Type:**|float64|
| :- | :- |
|**Access:**|read only|
|**Functions:**|RFmxSpecAn\_GetAttributeF64|
|**Description:**|Returns the center frequency of the lower offset channel relative to the center frequency of the closest carrier. The offset frequency has a negative value. <br><br>Use 'offset(n)' as the selector string to read this result.<br><br><br><br>Get Function: RFmxSpecAn\_ACPGetResultsLowerOffsetFrequency|

# **RFMXSPECAN\_ATTR\_ACP\_RESULTS\_LOWER\_OFFSET\_INTEGRATION\_BANDWIDTH**

|**Data Type:**|float64|
| :- | :- |
|**Access:**|read only|
|**Functions:**|RFmxSpecAn\_GetAttributeF64|
|**Description:**|Returns the integration bandwidth used to measure the power in the lower offset channel. <br><br>Use 'offset(n)' as the selector string to read this result.<br><br><br><br>Get Function: RFmxSpecAn\_ACPGetResultsLowerOffsetIntegrationBandwidth|

# **RFMXSPECAN\_ATTR\_ACP\_RESULTS\_LOWER\_OFFSET\_POWER\_REFERENCE\_CARRIER**

|**Data Type:**|int32|
| :- | :- |
|**Access:**|read only|
|**Functions:**|RFmxSpecAn\_GetAttributeI32|
|**Description:**|Returns the index of the carrier used as the power reference to measure the lower (negative) offset channel relative power.<br><br>A value of -1 indicates that the total power of all active carriers is used as the reference power. The measurement uses the RFMXSPECAN\_ATTR\_ACP\_OFFSET\_POWER\_REFERENCE\_CARRIER attribute to set the power reference. <br><br>Use 'offset(n)' as the selector string to read this result.<br><br>Get Function: RFmxSpecAn\_ACPGetResultsLowerOffsetPowerReferenceCarrier|

# **RFMXSPECAN\_ATTR\_ACP\_RESULTS\_LOWER\_OFFSET\_ABSOLUTE\_POWER**

|**Data Type:**|float64|
| :- | :- |
|**Access:**|read only|
|**Functions:**|RFmxSpecAn\_GetAttributeF64|
|**Description:**|Returns the lower offset channel power.<br><br>The offset channel power is reported in dBm when you set the RFMXSPECAN\_ATTR\_ACP\_POWER\_UNITS attribute to RFMXSPECAN\_VAL\_ACP\_POWER\_UNITS\_DBM, and in dBm/Hz when you set the RFMXSPECAN\_ATTR\_ACP\_POWER\_UNITS attribute to RFMXSPECAN\_VAL\_ACP\_POWER\_UNITS\_DBM\_PER\_HZ. <br><br>Use 'offset(n)' as the selector string to read this result.<br><br>Get Function: RFmxSpecAn\_ACPGetResultsLowerOffsetAbsolutePower|

# **RFMXSPECAN\_ATTR\_ACP\_RESULTS\_LOWER\_OFFSET\_RELATIVE\_POWER**

|**Data Type:**|float64|
| :- | :- |
|**Access:**|read only|
|**Functions:**|RFmxSpecAn\_GetAttributeF64|
|**Description:**|Returns the lower offset channel power measured relative to the integrated power of the power reference carrier. This value is expressed in dB. <br><br>Use 'offset(n)' as the selector string to read this result.<br><br><br><br>Get Function: RFmxSpecAn\_ACPGetResultsLowerOffsetRelativePower|

# ACP Results Upper Offset

# **RFMXSPECAN\_ATTR\_ACP\_RESULTS\_UPPER\_OFFSET\_FREQUENCY\_REFERENCE\_CARRIER**

|**Data Type:**|int32|
| :- | :- |
|**Access:**|read only|
|**Functions:**|RFmxSpecAn\_GetAttributeI32|
|**Description:**|Returns the index of the carrier used as a reference to define the center frequency of the upper (positive) offset channel. Upper offset channels are channels that are to the right of the carrier. <br><br>Use 'offset(n)' as the selector string to read this result.<br><br><br><br>Get Function: RFmxSpecAn\_ACPGetResultsUpperOffsetFrequencyReferenceCarrier|

# **RFMXSPECAN\_ATTR\_ACP\_RESULTS\_UPPER\_OFFSET\_FREQUENCY**

|**Data Type:**|float64|
| :- | :- |
|**Access:**|read only|
|**Functions:**|RFmxSpecAn\_GetAttributeF64|
|**Description:**|Returns the center frequency of the upper offset channel relative to the center frequency of the closest carrier. The offset frequency has a positive value. <br><br>Use 'offset(n)' as the selector string to read this result.<br><br><br><br>Get Function: RFmxSpecAn\_ACPGetResultsUpperOffsetFrequency|

# **RFMXSPECAN\_ATTR\_ACP\_RESULTS\_UPPER\_OFFSET\_INTEGRATION\_BANDWIDTH**

|**Data Type:**|float64|
| :- | :- |
|**Access:**|read only|
|**Functions:**|RFmxSpecAn\_GetAttributeF64|
|**Description:**|Returns the integration bandwidth used to measure the power in the upper offset channel. <br><br>Use 'offset(n)' as the selector string to read this result.<br><br><br><br>Get Function: RFmxSpecAn\_ACPGetResultsUpperOffsetIntegrationBandwidth|

# **RFMXSPECAN\_ATTR\_ACP\_RESULTS\_UPPER\_OFFSET\_POWER\_REFERENCE\_CARRIER**

|**Data Type:**|int32|
| :- | :- |
|**Access:**|read only|
|**Functions:**|RFmxSpecAn\_GetAttributeI32|
|**Description:**|Returns the index of the carrier used as the power reference to measure the upper (positive) offset channel relative power.<br><br>A value of -1 indicates that the total power of all active carriers is used as the reference power. The measurement uses the RFMXSPECAN\_ATTR\_ACP\_OFFSET\_POWER\_REFERENCE\_CARRIER attribute to set the power reference. <br><br>Use 'offset(n)' as the selector string to read this result.<br><br>Get Function: RFmxSpecAn\_ACPGetResultsUpperOffsetPowerReferenceCarrier|

# **RFMXSPECAN\_ATTR\_ACP\_RESULTS\_UPPER\_OFFSET\_ABSOLUTE\_POWER**

|**Data Type:**|float64|
| :- | :- |
|**Access:**|read only|
|**Functions:**|RFmxSpecAn\_GetAttributeF64|
|**Description:**|Returns the upper offset channel power.<br><br>The offset channel power is reported in dBm when you set the RFMXSPECAN\_ATTR\_ACP\_POWER\_UNITS attribute to RFMXSPECAN\_VAL\_ACP\_POWER\_UNITS\_DBM, and in dBm/Hz when you set the RFMXSPECAN\_ATTR\_ACP\_POWER\_UNITS attribute to RFMXSPECAN\_VAL\_ACP\_POWER\_UNITS\_DBM\_PER\_HZ. <br><br>Use 'offset(n)' as the selector string to read this result.<br><br>Get Function: RFmxSpecAn\_ACPGetResultsUpperOffsetAbsolutePower|

# **RFMXSPECAN\_ATTR\_ACP\_RESULTS\_UPPER\_OFFSET\_RELATIVE\_POWER**

|**Data Type:**|float64|
| :- | :- |
|**Access:**|read only|
|**Functions:**|RFmxSpecAn\_GetAttributeF64|
|**Description:**|Returns the upper offset channel power measured relative to the integrated power of the power reference carrier. This value is expressed in dB. <br><br>Use 'offset(n)' as the selector string to read this result.<br><br><br><br>Get Function: RFmxSpecAn\_ACPGetResultsUpperOffsetRelativePower|


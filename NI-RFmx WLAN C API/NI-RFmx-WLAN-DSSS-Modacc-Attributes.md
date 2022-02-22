# DSSS ModAcc Attributes
  - [**RFMXWLAN\_ATTR\_DSSSMODACC\_MEASUREMENT\_ENABLED**](#RFMXWLAN_ATTR_DSSSMODACC_MEASUREMENT_ENABLED)
  - [**RFMXWLAN\_ATTR\_DSSSMODACC\_ACQUISITION\_LENGTH\_MODE**](#RFMXWLAN_ATTR_DSSSMODACC_ACQUISITION_LENGTH_MODE)
  - [**RFMXWLAN\_ATTR\_DSSSMODACC\_ACQUISITION\_LENGTH**](#RFMXWLAN_ATTR_DSSSMODACC_ACQUISITION_LENGTH)
  - [**RFMXWLAN\_ATTR\_DSSSMODACC\_MEASUREMENT\_OFFSET**](#RFMXWLAN_ATTR_DSSSMODACC_MEASUREMENT_OFFSET)
  - [**RFMXWLAN\_ATTR\_DSSSMODACC\_MAXIMUM\_MEASUREMENT\_LENGTH**](#RFMXWLAN_ATTR_DSSSMODACC_MAXIMUM_MEASUREMENT_LENGTH)
  - [**RFMXWLAN\_ATTR\_DSSSMODACC\_PULSE\_SHAPING\_FILTER\_TYPE**](#RFMXWLAN_ATTR_DSSSMODACC_PULSE_SHAPING_FILTER_TYPE)
  - [**RFMXWLAN\_ATTR\_DSSSMODACC\_PULSE\_SHAPING\_FILTER\_PARAMETER**](#RFMXWLAN_ATTR_DSSSMODACC_PULSE_SHAPING_FILTER_PARAMETER)
  - [**RFMXWLAN\_ATTR\_DSSSMODACC\_EQUALIZATION\_ENABLED**](#RFMXWLAN_ATTR_DSSSMODACC_EQUALIZATION_ENABLED)
  - [**RFMXWLAN\_ATTR\_DSSSMODACC\_BURST\_START\_DETECTION\_ENABLED**](#RFMXWLAN_ATTR_DSSSMODACC_BURST_START_DETECTION_ENABLED)
  - [**RFMXWLAN\_ATTR\_DSSSMODACC\_EVM\_UNIT**](#RFMXWLAN_ATTR_DSSSMODACC_EVM_UNIT)
  - [**Power**](#dsss-ModAcc-power)
    - [**RFMXWLAN\_ATTR\_DSSSMODACC\_POWER\_MEASUREMENT\_ENABLED**](#RFMXWLAN_ATTR_DSSSMODACC_POWER_MEASUREMENT_ENABLED)
    - [**RFMXWLAN\_ATTR\_DSSSMODACC\_POWER\_NUMBER\_OF\_CUSTOM\_GATES**](#RFMXWLAN_ATTR_DSSSMODACC_POWER_NUMBER_OF_CUSTOM_GATES)
    - [**RFMXWLAN\_ATTR\_DSSSMODACC\_POWER\_CUSTOM\_GATE\_START\_TIME**](#RFMXWLAN_ATTR_DSSSMODACC_POWER_CUSTOM_GATE_START_TIME)
    - [**RFMXWLAN\_ATTR\_DSSSMODACC\_POWER\_CUSTOM\_GATE\_STOP\_TIME**](#RFMXWLAN_ATTR_DSSSMODACC_POWER_CUSTOM_GATE_STOP_TIME)
  - [**RFMXWLAN\_ATTR\_DSSSMODACC\_FREQUENCY\_ERROR\_CORRECTION\_ENABLED**](#RFMXWLAN_ATTR_DSSSMODACC_FREQUENCY_ERROR_CORRECTION_ENABLED)
  - [**RFMXWLAN\_ATTR\_DSSSMODACC\_CHIP\_CLOCK\_ERROR\_CORRECTION\_ENABLED**](#RFMXWLAN_ATTR_DSSSMODACC_CHIP_CLOCK_ERROR_CORRECTION_ENABLED)
  - [**RFMXWLAN\_ATTR\_DSSSMODACC\_IQ\_ORIGIN\_OFFSET\_CORRECTION\_ENABLED**](#RFMXWLAN_ATTR_DSSSMODACC_IQ_ORIGIN_OFFSET_CORRECTION_ENABLED)
  - [**RFMXWLAN\_ATTR\_DSSSMODACC\_SPECTRUM\_INVERTED**](#RFMXWLAN_ATTR_DSSSMODACC_SPECTRUM_INVERTED)
  - [**RFMXWLAN\_ATTR\_DSSSMODACC\_DATA\_DECODING\_ENABLED**](#RFMXWLAN_ATTR_DSSSMODACC_DATA_DECODING_ENABLED)
  - [**Averaging**](#dsss-ModAcc-averaging)
    - [**RFMXWLAN\_ATTR\_DSSSMODACC\_AVERAGING\_ENABLED**](#RFMXWLAN_ATTR_DSSSMODACC_AVERAGING_ENABLED)
    - [**RFMXWLAN\_ATTR\_DSSSMODACC\_AVERAGING\_COUNT**](#RFMXWLAN_ATTR_DSSSMODACC_AVERAGING_COUNT)
  - [**RFMXWLAN\_ATTR\_DSSSMODACC\_ALL\_TRACES\_ENABLED**](#RFMXWLAN_ATTR_DSSSMODACC_ALL_TRACES_ENABLED)
  - [**RFMXWLAN\_ATTR\_DSSSMODACC\_NUMBER\_OF\_ANALYSIS\_THREADS**](#RFMXWLAN_ATTR_DSSSMODACC_NUMBER_OF_ANALYSIS_THREADS)
  - [**Results**](#dsss-ModAcc-results)
    - [**RFMXWLAN\_ATTR\_DSSSMODACC\_RESULTS\_RMS\_EVM\_MEAN**](#RFMXWLAN_ATTR_DSSSMODACC_RESULTS_RMS_EVM_MEAN)
    - [**Peak EVM 802.11 2016**](#peak-evm-802.11-2016)
      - [**RFMXWLAN\_ATTR\_DSSSMODACC\_RESULTS\_PEAK\_EVM\_802\_11\_2016\_MEAN**](#RFMXWLAN_ATTR_DSSSMODACC_RESULTS_PEAK_EVM_802_11_2016_MEAN)
      - [**RFMXWLAN\_ATTR\_DSSSMODACC\_RESULTS\_PEAK\_EVM\_802\_11\_2016\_MAXIMUM**](#RFMXWLAN_ATTR_DSSSMODACC_RESULTS_PEAK_EVM_802_11_2016_MAXIMUM)
    - [**Peak EVM 802.11 2007**](#peak-evm-802.11-2007)
      - [**RFMXWLAN\_ATTR\_DSSSMODACC\_RESULTS\_PEAK\_EVM\_802\_11\_2007\_MEAN**](#RFMXWLAN_ATTR_DSSSMODACC_RESULTS_PEAK_EVM_802_11_2007_MEAN)
      - [**RFMXWLAN\_ATTR\_DSSSMODACC\_RESULTS\_PEAK\_EVM\_802\_11\_2007\_MAXIMUM**](#RFMXWLAN_ATTR_DSSSMODACC_RESULTS_PEAK_EVM_802_11_2007_MAXIMUM)
    - [**Peak EVM 802.11 1999**](#peak-evm-802.11-1999)
      - [**RFMXWLAN\_ATTR\_DSSSMODACC\_RESULTS\_PEAK\_EVM\_802\_11\_1999\_MEAN**](#RFMXWLAN_ATTR_DSSSMODACC_RESULTS_PEAK_EVM_802_11_1999_MEAN)
      - [**RFMXWLAN\_ATTR\_DSSSMODACC\_RESULTS\_PEAK\_EVM\_802\_11\_1999\_MAXIMUM**](#RFMXWLAN_ATTR_DSSSMODACC_RESULTS_PEAK_EVM_802_11_1999_MAXIMUM)
    - [**RFMXWLAN\_ATTR\_DSSSMODACC\_RESULTS\_NUMBER\_OF\_CHIPS\_USED**](#RFMXWLAN_ATTR_DSSSMODACC_RESULTS_NUMBER_OF_CHIPS_USED)
    - [**RFMXWLAN\_ATTR\_DSSSMODACC\_RESULTS\_FREQUENCY\_ERROR\_MEAN**](#RFMXWLAN_ATTR_DSSSMODACC_RESULTS_FREQUENCY_ERROR_MEAN)
    - [**RFMXWLAN\_ATTR\_DSSSMODACC\_RESULTS\_CHIP\_CLOCK\_ERROR\_MEAN**](#RFMXWLAN_ATTR_DSSSMODACC_RESULTS_CHIP_CLOCK_ERROR_MEAN)
    - [**RFMXWLAN\_ATTR\_DSSSMODACC\_RESULTS\_IQ\_GAIN\_IMBALANCE\_MEAN**](#RFMXWLAN_ATTR_DSSSMODACC_RESULTS_IQ_GAIN_IMBALANCE_MEAN)
    - [**RFMXWLAN\_ATTR\_DSSSMODACC\_RESULTS\_IQ\_QUADRATURE\_ERROR\_MEAN**](#RFMXWLAN_ATTR_DSSSMODACC_RESULTS_IQ_QUADRATURE_ERROR_MEAN)
    - [**RFMXWLAN\_ATTR\_DSSSMODACC\_RESULTS\_IQ\_ORIGIN\_OFFSET\_MEAN**](#RFMXWLAN_ATTR_DSSSMODACC_RESULTS_IQ_ORIGIN_OFFSET_MEAN)
    - [**RFMXWLAN\_ATTR\_DSSSMODACC\_RESULTS\_RMS\_MAGNITUDE\_ERROR\_MEAN**](#RFMXWLAN_ATTR_DSSSMODACC_RESULTS_RMS_MAGNITUDE_ERROR_MEAN)
    - [**RFMXWLAN\_ATTR\_DSSSMODACC\_RESULTS\_RMS\_PHASE\_ERROR\_MEAN**](#RFMXWLAN_ATTR_DSSSMODACC_RESULTS_RMS_PHASE_ERROR_MEAN)
    - [**Power**](#dsss-ModAcc-results-power)
      - [**RFMXWLAN\_ATTR\_DSSSMODACC\_RESULTS\_PREAMBLE\_AVERAGE\_POWER\_MEAN**](#RFMXWLAN_ATTR_DSSSMODACC_RESULTS_PREAMBLE_AVERAGE_POWER_MEAN)
      - [**RFMXWLAN\_ATTR\_DSSSMODACC\_RESULTS\_PREAMBLE\_PEAK\_POWER\_MAXIMUM**](#RFMXWLAN_ATTR_DSSSMODACC_RESULTS_PREAMBLE_PEAK_POWER_MAXIMUM)
      - [**RFMXWLAN\_ATTR\_DSSSMODACC\_RESULTS\_HEADER\_AVERAGE\_POWER\_MEAN**](#RFMXWLAN_ATTR_DSSSMODACC_RESULTS_HEADER_AVERAGE_POWER_MEAN)
      - [**RFMXWLAN\_ATTR\_DSSSMODACC\_RESULTS\_HEADER\_PEAK\_POWER\_MAXIMUM**](#RFMXWLAN_ATTR_DSSSMODACC_RESULTS_HEADER_PEAK_POWER_MAXIMUM)
      - [**RFMXWLAN\_ATTR\_DSSSMODACC\_RESULTS\_DATA\_AVERAGE\_POWER\_MEAN**](#RFMXWLAN_ATTR_DSSSMODACC_RESULTS_DATA_AVERAGE_POWER_MEAN)
      - [**RFMXWLAN\_ATTR\_DSSSMODACC\_RESULTS\_DATA\_PEAK\_POWER\_MAXIMUM**](#RFMXWLAN_ATTR_DSSSMODACC_RESULTS_DATA_PEAK_POWER_MAXIMUM)
      - [**RFMXWLAN\_ATTR\_DSSSMODACC\_RESULTS\_PPDU\_AVERAGE\_POWER\_MEAN**](#RFMXWLAN_ATTR_DSSSMODACC_RESULTS_PPDU_AVERAGE_POWER_MEAN)
      - [**RFMXWLAN\_ATTR\_DSSSMODACC\_RESULTS\_PPDU\_PEAK\_POWER\_MAXIMUM**](#RFMXWLAN_ATTR_DSSSMODACC_RESULTS_PPDU_PEAK_POWER_MAXIMUM)
      - [**RFMXWLAN\_ATTR\_DSSSMODACC\_RESULTS\_CUSTOM\_GATE\_AVERAGE\_POWER\_MEAN**](#RFMXWLAN_ATTR_DSSSMODACC_RESULTS_CUSTOM_GATE_AVERAGE_POWER_MEAN)
      - [**RFMXWLAN\_ATTR\_DSSSMODACC\_RESULTS\_CUSTOM\_GATE\_PEAK\_POWER\_MAXIMUM**](#RFMXWLAN_ATTR_DSSSMODACC_RESULTS_CUSTOM_GATE_PEAK_POWER_MAXIMUM)
    - [**PPDU Info**](#dsss-ModAcc-ppdu-info)
      - [**RFMXWLAN\_ATTR\_DSSSMODACC\_RESULTS\_DATA\_MODULATION\_FORMAT**](#RFMXWLAN_ATTR_DSSSMODACC_RESULTS_DATA_MODULATION_FORMAT)
      - [**RFMXWLAN\_ATTR\_DSSSMODACC\_RESULTS\_PAYLOAD\_LENGTH**](#RFMXWLAN_ATTR_DSSSMODACC_RESULTS_PAYLOAD_LENGTH)
      - [**RFMXWLAN\_ATTR\_DSSSMODACC\_RESULTS\_PREAMBLE\_TYPE**](#RFMXWLAN_ATTR_DSSSMODACC_RESULTS_PREAMBLE_TYPE)
      - [**RFMXWLAN\_ATTR\_DSSSMODACC\_RESULTS\_LOCKED\_CLOCKS\_BIT**](#RFMXWLAN_ATTR_DSSSMODACC_RESULTS_LOCKED_CLOCKS_BIT)
      - [**RFMXWLAN\_ATTR\_DSSSMODACC\_RESULTS\_HEADER\_CRC\_STATUS**](#RFMXWLAN_ATTR_DSSSMODACC_RESULTS_HEADER_CRC_STATUS)
      - [**RFMXWLAN\_ATTR\_DSSSMODACC\_RESULTS\_PSDU\_CRC\_STATUS**](#RFMXWLAN_ATTR_DSSSMODACC_RESULTS_PSDU_CRC_STATUS)
# **RFMXWLAN\_ATTR\_DSSSMODACC\_MEASUREMENT\_ENABLED**

|**Data Type:**|int32|
| :- | :- |
|**Access:**|read/write|
|**Functions:**|RFmxWLAN\_SetAttributeI32<br>RFmxWLAN\_GetAttributeI32|
|**Description:**|Specifies whether to enable the DSSSModAcc measurement, which is a measurement of the modulation accuracy on signals conforming to the DSSS PHY defined in section 15 and the High Rate DSSS PHY defined in section 16 of IEEE Standard 802.11-2016.<br><br>You do not need to use a selector string to configure or read this attribute for the default signal instance. Refer to the Selector Strings topic for information about the string syntax for named signals.<br><br>The default value is RFMXWLAN\_VAL\_FALSE.<br><br>Get Function: RFmxWLAN\_DSSSModAccGetMeasurementEnabled<br>Set Function: RFmxWLAN\_DSSSModAccSetMeasurementEnabled|

# **RFMXWLAN\_ATTR\_DSSSMODACC\_ACQUISITION\_LENGTH\_MODE**

|**Data Type:**|int32|
| :- | :- |
|**Access:**|read/write|
|**Functions:**|RFmxWLAN\_SetAttributeI32<br>RFmxWLAN\_GetAttributeI32|
|**Description:**|Specifies whether the measurement automatically computes the acquisition length of the waveform based on DSSSModAcc attributes.<br><br>You do not need to use a selector string to configure or read this attribute for the default signal instance. Refer to the Selector Strings topic for information about the string syntax for named signals.<br><br>The default value is RFMXWLAN\_VAL\_DSSSMODACC\_ACQUISITION\_LENGTH\_MODE\_AUTO.<br><br>Get Function: RFmxWLAN\_DSSSModAccGetAcquisitionLengthMode<br>Set Function: RFmxWLAN\_DSSSModAccSetAcquisitionLengthMode|
|**Values:**||

|RFMXWLAN\_VAL\_DSSSMODACC\_ACQUISITION\_LENGTH\_MODE\_MANUAL (0)|Uses the acquisition length specified by the RFMXWLAN\_ATTR\_DSSSMODACC\_ACQUISITION\_LENGTH attribute. |
| :- | :- |
|RFMXWLAN\_VAL\_DSSSMODACC\_ACQUISITION\_LENGTH\_MODE\_AUTO (1)|Computes the acquisition length based on the RFMXWLAN\_ATTR\_DSSSMODACC\_MEASUREMENT\_OFFSET attribute and the RFMXWLAN\_ATTR\_DSSSMODACC\_MAXIMUM\_MEASUREMENT\_LENGTH attribute. |

| :- | :- |

# **RFMXWLAN\_ATTR\_DSSSMODACC\_ACQUISITION\_LENGTH**

|**Data Type:**|float64|
| :- | :- |
|**Access:**|read/write|
|**Functions:**|RFmxWLAN\_SetAttributeF64<br>RFmxWLAN\_GetAttributeF64|
|**Description:**|Specifies the length of the waveform to be acquired for the DSSSModAcc measurement when you set the RFMXWLAN\_ATTR\_DSSSMODACC\_ACQUISITION\_LENGTH\_MODE attribute to RFMXWLAN\_VAL\_DSSSMODACC\_ACQUISITION\_LENGTH\_MODE\_MANUAL. This value is expressed in seconds.<br><br>You do not need to use a selector string to configure or read this attribute for the default signal instance. Refer to the Selector Strings topic for information about the string syntax for named signals.<br><br>The default value is 1 millisecond.<br><br>Get Function: RFmxWLAN\_DSSSModAccGetAcquisitionLength<br>Set Function: RFmxWLAN\_DSSSModAccSetAcquisitionLength|

# **RFMXWLAN\_ATTR\_DSSSMODACC\_MEASUREMENT\_OFFSET**

|**Data Type:**|int32|
| :- | :- |
|**Access:**|read/write|
|**Functions:**|RFmxWLAN\_SetAttributeI32<br>RFmxWLAN\_GetAttributeI32|
|**Description:**|Specifies the number of data chips to be ignored from the start of the data field for the EVM computation. This value is expressed in chips.<br><br>You do not need to use a selector string to configure or read this attribute for the default signal instance. Refer to the Selector Strings topic for information about the string syntax for named signals.<br><br>The default value is 0.<br><br>Get Function: RFmxWLAN\_DSSSModAccGetMeasurementOffset<br>Set Function: RFmxWLAN\_DSSSModAccSetMeasurementOffset|

# **RFMXWLAN\_ATTR\_DSSSMODACC\_MAXIMUM\_MEASUREMENT\_LENGTH**

|**Data Type:**|int32|
| :- | :- |
|**Access:**|read/write|
|**Functions:**|RFmxWLAN\_SetAttributeI32<br>RFmxWLAN\_GetAttributeI32|
|**Description:**|Specifies the maximum number of data chips that the measurement uses to compute EVM. This value is expressed in chips.<br><br>If you set this attribute to -1, all chips in the signal are used for measurement.<br><br>You do not need to use a selector string to configure or read this attribute for the default signal instance. Refer to the Selector Strings topic for information about the string syntax for named signals.<br><br>The default value is 1000.<br><br>Get Function: RFmxWLAN\_DSSSModAccGetMaximumMeasurementLength<br>Set Function: RFmxWLAN\_DSSSModAccSetMaximumMeasurementLength|

# **RFMXWLAN\_ATTR\_DSSSMODACC\_PULSE\_SHAPING\_FILTER\_TYPE**

|**Data Type:**|int32|
| :- | :- |
|**Access:**|read/write|
|**Functions:**|RFmxWLAN\_SetAttributeI32<br>RFmxWLAN\_GetAttributeI32|
|**Description:**|Specifies the type of pulse shaping filter used at the transmitter. This attribute is ignored when you set the RFMXWLAN\_ATTR\_DSSSMODACC\_EQUALIZATION\_ENABLED attribute to RFMXWLAN\_VAL\_DSSSMODACC\_EQUALIZATION\_ENABLED\_TRUE.<br><br>You do not need to use a selector string to configure or read this attribute for the default signal instance. Refer to the Selector Strings topic for information about the string syntax for named signals.<br><br>The default value is RFMXWLAN\_VAL\_DSSSMODACC\_PULSE\_SHAPING\_FILTER\_TYPE\_RECTANGULAR.<br><br>Get Function: RFmxWLAN\_DSSSModAccGetPulseShapingFilterType<br>Set Function: RFmxWLAN\_DSSSModAccSetPulseShapingFilterType|
|**Values:**||

|RFMXWLAN\_VAL\_DSSSMODACC\_PULSE\_SHAPING\_FILTER\_TYPE\_RECTANGULAR (0)|Specifies that the transmitter uses a rectangular pulse shaping filter. The measurement uses an impulse response as the matched filter. |
| :- | :- |
|RFMXWLAN\_VAL\_DSSSMODACC\_PULSE\_SHAPING\_FILTER\_TYPE\_RAISED\_COSINE (1)|Specifies that the transmitter uses a raised cosine pulse shaping filter. The measurement uses an impulse response as the matched filter. |
|RFMXWLAN\_VAL\_DSSSMODACC\_PULSE\_SHAPING\_FILTER\_TYPE\_ROOT\_RAISED\_COSINE (2)|Specifies that the transmitter uses a root raised cosine pulse shaping filter. The measurement uses a root raised cosine filter as the matched filter. |
|RFMXWLAN\_VAL\_DSSSMODACC\_PULSE\_SHAPING\_FILTER\_TYPE\_GAUSSIAN (3)|Specifies that the transmitter uses a gaussian pulse shaping filter. The measurement uses a gaussian filter as the matched filter. |

| :- | :- |

# **RFMXWLAN\_ATTR\_DSSSMODACC\_PULSE\_SHAPING\_FILTER\_PARAMETER**

|**Data Type:**|float64|
| :- | :- |
|**Access:**|read/write|
|**Functions:**|RFmxWLAN\_SetAttributeF64<br>RFmxWLAN\_GetAttributeF64|
|**Description:**|Specifies the value of the filter roll-off when you set the Pulse Shaping Filter Type attribute to Raised Cosine or Root Raised Cosine. This attribute is ignored if you set the Pulse Shaping Filter Type attribute to Rectangular.<br><br>This attribute is ignored when you set the RFMXWLAN\_ATTR\_DSSSMODACC\_EQUALIZATION\_ENABLED attribute to RFMXWLAN\_VAL\_DSSSMODACC\_EQUALIZATION\_ENABLED\_TRUE. <br><br>You do not need to use a selector string to configure or read this attribute for the default signal instance. Refer to the Selector Strings topic for information about the string syntax for named signals.<br><br>The default value is 0.5.<br><br>Get Function: RFmxWLAN\_DSSSModAccGetPulseShapingFilterParameter<br>Set Function: RFmxWLAN\_DSSSModAccSetPulseShapingFilterParameter|

# **RFMXWLAN\_ATTR\_DSSSMODACC\_EQUALIZATION\_ENABLED**

|**Data Type:**|int32|
| :- | :- |
|**Access:**|read/write|
|**Functions:**|RFmxWLAN\_SetAttributeI32<br>RFmxWLAN\_GetAttributeI32|
|**Description:**|Specifies whether to enable equalization. The IEEE Standard 802.11-2016 does not allow equalization for computing EVM. If you enable equalization, the measurement does not support I/Q impairment estimation.<br><br>Equalization is not supported for signals with data rates of 22 Mbps and 33 Mbps. Do not set this attribute to True when performing demodulation measurements on signals with data rates of 22 Mbps and 33 Mbps. <br><br>You do not need to use a selector string to configure or read this attribute for the default signal instance. Refer to the Selector Strings topic for information about the string syntax for named signals.<br><br>The default value is RFMXWLAN\_VAL\_DSSSMODACC\_EQUALIZATION\_ENABLED\_FALSE.<br><br>Get Function: RFmxWLAN\_DSSSModAccGetEqualizationEnabled<br>Set Function: RFmxWLAN\_DSSSModAccSetEqualizationEnabled|
|**Values:**||

|RFMXWLAN\_VAL\_DSSSMODACC\_EQUALIZATION\_ENABLED\_FALSE (0)|Disables equalization. |
| :- | :- |
|RFMXWLAN\_VAL\_DSSSMODACC\_EQUALIZATION\_ENABLED\_TRUE (1)|Enables equalization. |

| :- | :- |

# **RFMXWLAN\_ATTR\_DSSSMODACC\_BURST\_START\_DETECTION\_ENABLED**

|**Data Type:**|int32|
| :- | :- |
|**Access:**|read/write|
|**Functions:**|RFmxWLAN\_SetAttributeI32<br>RFmxWLAN\_GetAttributeI32|
|**Description:**|Specifies whether the measurement detects the rising edge of a burst in the acquired waveform.<br><br>The detected rising edge of the burst is used for the measurement. If you are using an I/Q power edge trigger or a digital edge trigger to trigger approximately and consistently at the start of a burst, set this attribute to False. If you are unable to reliably trigger at the start of a burst, set this attribute to True.<br><br>You do not need to use a selector string to configure or read this attribute for the default signal instance. Refer to the Selector Strings topic for information about the string syntax for named signals.<br><br>The default value is RFMXWLAN\_VAL\_DSSSMODACC\_BURST\_START\_DETECTION\_ENABLED\_FALSE.<br><br>Get Function: RFmxWLAN\_DSSSModAccGetBurstStartDetectionEnabled<br>Set Function: RFmxWLAN\_DSSSModAccSetBurstStartDetectionEnabled|
|**Values:**||

|RFMXWLAN\_VAL\_DSSSMODACC\_BURST\_START\_DETECTION\_ENABLED\_FALSE (0)|Disables detection of a rising edge of the burst in the acquired waveform for measurement. |
| :- | :- |
|RFMXWLAN\_VAL\_DSSSMODACC\_BURST\_START\_DETECTION\_ENABLED\_TRUE (1)|Enables detection of a rising edge of the burst in the acquired waveform for measurement. |

| :- | :- |

# **RFMXWLAN\_ATTR\_DSSSMODACC\_EVM\_UNIT**

|**Data Type:**|int32|
| :- | :- |
|**Access:**|read/write|
|**Functions:**|RFmxWLAN\_SetAttributeI32<br>RFmxWLAN\_GetAttributeI32|
|**Description:**|Specifies the unit for the EVM results.<br><br>You do not need to use a selector string to configure or read this attribute for the default signal instance. Refer to the Selector Strings topic for information about the string syntax for named signals.<br><br>The default value is RFMXWLAN\_VAL\_DSSSMODACC\_EVM\_UNIT\_PERCENTAGE.<br><br>Get Function: RFmxWLAN\_DSSSModAccGetEVMUnit<br>Set Function: RFmxWLAN\_DSSSModAccSetEVMUnit|
|**Values:**||

|RFMXWLAN\_VAL\_DSSSMODACC\_EVM\_UNIT\_PERCENTAGE (0)|Returns the EVM results as a percentage. |
| :- | :- |
|RFMXWLAN\_VAL\_DSSSMODACC\_EVM\_UNIT\_DB (1)|Returns the EVM results in dB. |

| :- | :- |

# DSSS ModAcc Power

# **RFMXWLAN\_ATTR\_DSSSMODACC\_POWER\_MEASUREMENT\_ENABLED**

|**Data Type:**|int32|
| :- | :- |
|**Access:**|read/write|
|**Functions:**|RFmxWLAN\_SetAttributeI32<br>RFmxWLAN\_GetAttributeI32|
|**Description:**|Specifies whether power measurement is performed. This measurement computes power of various fields in the PPDU.<br><br>Additionally, this measurement computes power over the custom gates that you can configure using the RFMXWLAN\_ATTR\_DSSSMODACC\_POWER\_NUMBER\_OF\_CUSTOM\_GATES, the RFMXWLAN\_ATTR\_DSSSMODACC\_POWER\_CUSTOM\_GATE\_START\_TIME and the RFMXWLAN\_ATTR\_DSSSMODACC\_POWER\_CUSTOM\_GATE\_STOP\_TIME attributes.<br><br>You do not need to use a selector string to configure or read this attribute for the default signal instance. Refer to the Selector Strings topic for information about the string syntax for named signals.<br><br>The default value is RFMXWLAN\_VAL\_DSSSMODACC\_POWER\_MEASUREMENT\_ENABLED\_FALSE.<br><br>Get Function: RFmxWLAN\_DSSSModAccGetPowerMeasurementEnabled<br>Set Function: RFmxWLAN\_DSSSModAccSetPowerMeasurementEnabled|
|**Values:**||

|RFMXWLAN\_VAL\_DSSSMODACC\_POWER\_MEASUREMENT\_ENABLED\_FALSE (0)|Disables power measurement. |
| :- | :- |
|RFMXWLAN\_VAL\_DSSSMODACC\_POWER\_MEASUREMENT\_ENABLED\_TRUE (1)|Enables power measurement. |

| :- | :- |

# **RFMXWLAN\_ATTR\_DSSSMODACC\_POWER\_NUMBER\_OF\_CUSTOM\_GATES**

|**Data Type:**|int32|
| :- | :- |
|**Access:**|read/write|
|**Functions:**|RFmxWLAN\_SetAttributeI32<br>RFmxWLAN\_GetAttributeI32|
|**Description:**|Specifies the number of custom gates used for power measurement.<br><br>You do not need to use a selector string to configure or read this attribute for the default signal instance. Refer to the Selector Strings topic for information about the string syntax for named signals.<br><br>The default value is 0.<br><br>Get Function: RFmxWLAN\_DSSSModAccGetPowerNumberOfCustomGates<br>Set Function: RFmxWLAN\_DSSSModAccSetPowerNumberOfCustomGates|

# **RFMXWLAN\_ATTR\_DSSSMODACC\_POWER\_CUSTOM\_GATE\_START\_TIME**

|**Data Type:**|float64|
| :- | :- |
|**Access:**|read/write|
|**Functions:**|RFmxWLAN\_SetAttributeF64<br>RFmxWLAN\_GetAttributeF64|
|**Description:**|Specifies the start time of the custom power gate. This value is expressed in seconds.<br><br>Use 'gate(k)' as the selector string to configure or read this attribute.<br><br>A value of 0 indicates that the start time is the start of the PPDU. The default value is 0 seconds.<br><br>Get Function: RFmxWLAN\_DSSSModAccGetPowerCustomGateStartTime<br>Set Function: RFmxWLAN\_DSSSModAccSetPowerCustomGateStartTime|

# **RFMXWLAN\_ATTR\_DSSSMODACC\_POWER\_CUSTOM\_GATE\_STOP\_TIME**

|**Data Type:**|float64|
| :- | :- |
|**Access:**|read/write|
|**Functions:**|RFmxWLAN\_SetAttributeF64<br>RFmxWLAN\_GetAttributeF64|
|**Description:**|Specifies the stop time for the custom power gate. This value is expressed in seconds.<br><br>Use 'gate(k)' as the selector string to configure or read this attribute.<br><br>The default value is 10 microseconds.<br><br>Get Function: RFmxWLAN\_DSSSModAccGetPowerCustomGateStopTime<br>Set Function: RFmxWLAN\_DSSSModAccSetPowerCustomGateStopTime|

# **RFMXWLAN\_ATTR\_DSSSMODACC\_FREQUENCY\_ERROR\_CORRECTION\_ENABLED**

|**Data Type:**|int32|
| :- | :- |
|**Access:**|read/write|
|**Functions:**|RFmxWLAN\_SetAttributeI32<br>RFmxWLAN\_GetAttributeI32|
|**Description:**|Specifies whether to enable frequency error correction.<br><br>You do not need to use a selector string to configure or read this attribute for the default signal instance. Refer to the Selector Strings topic for information about the string syntax for named signals.<br><br>The default value is RFMXWLAN\_VAL\_DSSSMODACC\_FREQUENCY\_ERROR\_CORRECTION\_ENABLED\_TRUE.<br><br>Get Function: RFmxWLAN\_DSSSModAccGetFrequencyErrorCorrectionEnabled<br>Set Function: RFmxWLAN\_DSSSModAccSetFrequencyErrorCorrectionEnabled|
|**Values:**||

|RFMXWLAN\_VAL\_DSSSMODACC\_FREQUENCY\_ERROR\_CORRECTION\_ENABLED\_FALSE (0)|Disables frequency error correction. |
| :- | :- |
|RFMXWLAN\_VAL\_DSSSMODACC\_FREQUENCY\_ERROR\_CORRECTION\_ENABLED\_TRUE (1)|Enables frequency error correction. |

| :- | :- |

# **RFMXWLAN\_ATTR\_DSSSMODACC\_CHIP\_CLOCK\_ERROR\_CORRECTION\_ENABLED**

|**Data Type:**|int32|
| :- | :- |
|**Access:**|read/write|
|**Functions:**|RFmxWLAN\_SetAttributeI32<br>RFmxWLAN\_GetAttributeI32|
|**Description:**|Specifies whether to enable chip clock error correction.<br><br>You do not need to use a selector string to configure or read this attribute for the default signal instance. Refer to the Selector Strings topic for information about the string syntax for named signals.<br><br>The default value is RFMXWLAN\_VAL\_DSSSMODACC\_CHIP\_CLOCK\_ERROR\_CORRECTION\_ENABLED\_TRUE.<br><br>Get Function: RFmxWLAN\_DSSSModAccGetChipClockErrorCorrectionEnabled<br>Set Function: RFmxWLAN\_DSSSModAccSetChipClockErrorCorrectionEnabled|
|**Values:**||

|RFMXWLAN\_VAL\_DSSSMODACC\_CHIP\_CLOCK\_ERROR\_CORRECTION\_ENABLED\_FALSE (0)|Disables the chip clock error correction. |
| :- | :- |
|RFMXWLAN\_VAL\_DSSSMODACC\_CHIP\_CLOCK\_ERROR\_CORRECTION\_ENABLED\_TRUE (1)|Enables the chip clock error correction. |

| :- | :- |

# **RFMXWLAN\_ATTR\_DSSSMODACC\_IQ\_ORIGIN\_OFFSET\_CORRECTION\_ENABLED**

|**Data Type:**|int32|
| :- | :- |
|**Access:**|read/write|
|**Functions:**|RFmxWLAN\_SetAttributeI32<br>RFmxWLAN\_GetAttributeI32|
|**Description:**|Specifies whether to enable I/Q origin offset correction.<br><br>You do not need to use a selector string to configure or read this attribute for the default signal instance. Refer to the Selector Strings topic for information about the string syntax for named signals.<br><br>The default value is RFMXWLAN\_VAL\_DSSSMODACC\_IQ\_ORIGIN\_OFFSET\_CORRECTION\_ENABLED\_TRUE.<br><br>Get Function: RFmxWLAN\_DSSSModAccGetIQOriginOffsetCorrectionEnabled<br>Set Function: RFmxWLAN\_DSSSModAccSetIQOriginOffsetCorrectionEnabled|
|**Values:**||

|RFMXWLAN\_VAL\_DSSSMODACC\_IQ\_ORIGIN\_OFFSET\_CORRECTION\_ENABLED\_FALSE (0)|Disables the I/Q origin offset correction. |
| :- | :- |
|RFMXWLAN\_VAL\_DSSSMODACC\_IQ\_ORIGIN\_OFFSET\_CORRECTION\_ENABLED\_TRUE (1)|Enables the I/Q origin offset correction. |

| :- | :- |

# **RFMXWLAN\_ATTR\_DSSSMODACC\_SPECTRUM\_INVERTED**

|**Data Type:**|int32|
| :- | :- |
|**Access:**|read/write|
|**Functions:**|RFmxWLAN\_SetAttributeI32<br>RFmxWLAN\_GetAttributeI32|
|**Description:**|Specifies whether the spectrum of the measured signal is inverted.<br><br>The inversion occurs when the I and the Q components of the baseband complex signal are swapped.<br><br>The default value is RFMXWLAN\_VAL\_DSSSMODACC\_SPECTRUM\_INVERTED\_FALSE.<br><br>Get Function: RFmxWLAN\_DSSSModAccGetSpectrumInverted<br>Set Function: RFmxWLAN\_DSSSModAccSetSpectrumInverted|
|**Values:**||

|RFMXWLAN\_VAL\_DSSSMODACC\_SPECTRUM\_INVERTED\_FALSE (0)|The spectrum of the measured signal is not inverted. |
| :- | :- |
|RFMXWLAN\_VAL\_DSSSMODACC\_SPECTRUM\_INVERTED\_TRUE (1)|The measured signal is inverted and the measurement corrects the signal by swapping the I and the Q components. |

| :- | :- |

# **RFMXWLAN\_ATTR\_DSSSMODACC\_DATA\_DECODING\_ENABLED**

|**Data Type:**|int32|
| :- | :- |
|**Access:**|read/write|
|**Functions:**|RFmxWLAN\_SetAttributeI32<br>RFmxWLAN\_GetAttributeI32|
|**Description:**|Specifies whether to decode data bits and check for the validity of the cyclic redundancy check (CRC).<br><br>Set the Maximum Measurement Length (chips) attribute to -1 to decode all chips. Data decoding is not supported if the data rate is 33 Mbps. <br><br>You do not need to use a selector string to configure or read this attribute for the default signal instance. Refer to the Selector Strings topic for information about the string syntax for named signals.<br><br>The default value is RFMXWLAN\_VAL\_DSSSMODACC\_DATA\_DECODING\_ENABLED\_FALSE.<br><br>Get Function: RFmxWLAN\_DSSSModAccGetDataDecodingEnabled<br>Set Function: RFmxWLAN\_DSSSModAccSetDataDecodingEnabled|
|**Values:**||

|RFMXWLAN\_VAL\_DSSSMODACC\_DATA\_DECODING\_ENABLED\_FALSE (0)|Disables data decoding. |
| :- | :- |
|RFMXWLAN\_VAL\_DSSSMODACC\_DATA\_DECODING\_ENABLED\_TRUE (1)|Enables data decoding. |

| :- | :- |

# DSSS ModAcc Averaging

# **RFMXWLAN\_ATTR\_DSSSMODACC\_AVERAGING\_ENABLED**

|**Data Type:**|int32|
| :- | :- |
|**Access:**|read/write|
|**Functions:**|RFmxWLAN\_SetAttributeI32<br>RFmxWLAN\_GetAttributeI32|
|**Description:**|Specifies whether to enable averaging for DSSSModAcc measurement.<br><br>You do not need to use a selector string to configure or read this attribute for the default signal instance. Refer to the Selector Strings topic for information about the string syntax for named signals.<br><br>The default value is RFMXWLAN\_VAL\_DSSSMODACC\_AVERAGING\_ENABLED\_FALSE.<br><br>Get Function: RFmxWLAN\_DSSSModAccGetAveragingEnabled<br>Set Function: RFmxWLAN\_DSSSModAccSetAveragingEnabled|
|**Values:**||

|RFMXWLAN\_VAL\_DSSSMODACC\_AVERAGING\_ENABLED\_FALSE (0)|Performs measurement on a single acquisition. |
| :- | :- |
|RFMXWLAN\_VAL\_DSSSMODACC\_AVERAGING\_ENABLED\_TRUE (1)|Measurement uses the RFMXWLAN\_ATTR\_DSSSMODACC\_AVERAGING\_COUNT attribute for the number of acquisitions using which the results are averaged. |

| :- | :- |

# **RFMXWLAN\_ATTR\_DSSSMODACC\_AVERAGING\_COUNT**

|**Data Type:**|int32|
| :- | :- |
|**Access:**|read/write|
|**Functions:**|RFmxWLAN\_SetAttributeI32<br>RFmxWLAN\_GetAttributeI32|
|**Description:**|Specifies the number of acquisitions used for averaging when you set the RFMXWLAN\_ATTR\_DSSSMODACC\_AVERAGING\_ENABLED attribute to RFMXWLAN\_VAL\_DSSSMODACC\_AVERAGING\_ENABLED\_TRUE.<br><br>You do not need to use a selector string to configure or read this attribute for the default signal instance. Refer to the Selector Strings topic for information about the string syntax for named signals.<br><br>The default value is 10.<br><br>Get Function: RFmxWLAN\_DSSSModAccGetAveragingCount<br>Set Function: RFmxWLAN\_DSSSModAccSetAveragingCount|

# **RFMXWLAN\_ATTR\_DSSSMODACC\_ALL\_TRACES\_ENABLED**

|**Data Type:**|int32|
| :- | :- |
|**Access:**|read/write|
|**Functions:**|RFmxWLAN\_SetAttributeI32<br>RFmxWLAN\_GetAttributeI32|
|**Description:**|Specifies whether to enable all the traces computed by DSSSModAcc measurement.<br><br>You do not need to use a selector string to configure or read this attribute for the default signal instance. Refer to the Selector Strings topic for information about the string syntax for named signals.<br><br>The default value is RFMXWLAN\_VAL\_FALSE.<br><br>Get Function: RFmxWLAN\_DSSSModAccGetAllTracesEnabled<br>Set Function: RFmxWLAN\_DSSSModAccSetAllTracesEnabled|

# **RFMXWLAN\_ATTR\_DSSSMODACC\_NUMBER\_OF\_ANALYSIS\_THREADS**

|**Data Type:**|int32|
| :- | :- |
|**Access:**|read/write|
|**Functions:**|RFmxWLAN\_SetAttributeI32<br>RFmxWLAN\_GetAttributeI32|
|**Description:**|Specifies the maximum number of threads used for parallelism for DSSSModAcc measurement.<br><br>The number of threads can range from 1 to the number of physical cores. The number of threads you set may not be used in calculations. The actual number of threads used depends on the problem size, system resources, data availability, and other considerations.<br><br>You do not need to use a selector string to configure or read this attribute for the default signal instance. Refer to the Selector Strings topic for information about the string syntax for named signals.<br><br>The default value is 1.<br><br>Get Function: RFmxWLAN\_DSSSModAccGetNumberOfAnalysisThreads<br>Set Function: RFmxWLAN\_DSSSModAccSetNumberOfAnalysisThreads|

# DSSS ModAcc Results

# **RFMXWLAN\_ATTR\_DSSSMODACC\_RESULTS\_RMS\_EVM\_MEAN**

|**Data Type:**|float64|
| :- | :- |
|**Access:**|read only|
|**Functions:**|RFmxWLAN\_GetAttributeF64|
|**Description:**|Returns the RMS EVM of the burst. This value is expressed as a percentage or in dB.<br><br>When you set the RFMXWLAN\_ATTR\_DSSSMODACC\_AVERAGING\_ENABLED attribute to RFMXWLAN\_VAL\_DSSSMODACC\_AVERAGING\_ENABLED\_TRUE, this result returns the mean of the RMS EVM computed for each averaging count.<br><br>You do not need to use a selector string to read this result for default signal and result instance. Refer to the Selector Strings topic for information about the string syntax for named signals and results.<br><br>Get Function: RFmxWLAN\_DSSSModAccGetResultsRMSEVMMean|

# Peak EVM 802.11 2016

# **RFMXWLAN\_ATTR\_DSSSMODACC\_RESULTS\_PEAK\_EVM\_802\_11\_2016\_MEAN**

|**Data Type:**|float64|
| :- | :- |
|**Access:**|read only|
|**Functions:**|RFmxWLAN\_GetAttributeF64|
|**Description:**|Returns the peak EVM of the burst. This value is expressed as a percentage or in dB.<br><br>This measurement is performed in accordance with section 16.3.7.9 of IEEE Standard 802.11-2016. When you set the RFMXWLAN\_ATTR\_DSSSMODACC\_AVERAGING\_ENABLED attribute to RFMXWLAN\_VAL\_DSSSMODACC\_AVERAGING\_ENABLED\_TRUE, this result returns the mean of the peak EVM computed for each averaging count. <br><br>You do not need to use a selector string to read this result for default signal and result instance. Refer to the Selector Strings topic for information about the string syntax for named signals and results.<br><br>Get Function: RFmxWLAN\_DSSSModAccGetResultsPeakEVM802\_11\_2016Mean|

# **RFMXWLAN\_ATTR\_DSSSMODACC\_RESULTS\_PEAK\_EVM\_802\_11\_2016\_MAXIMUM**

|**Data Type:**|float64|
| :- | :- |
|**Access:**|read only|
|**Functions:**|RFmxWLAN\_GetAttributeF64|
|**Description:**|Returns the peak EVM of the burst. This value is expressed as a percentage or in dB.<br><br>This measurement is performed in accordance with section 16.3.7.9 of IEEE Standard 802.11-2016. When you set the RFMXWLAN\_ATTR\_DSSSMODACC\_AVERAGING\_ENABLED attribute to RFMXWLAN\_VAL\_DSSSMODACC\_AVERAGING\_ENABLED\_TRUE, this result returns the maximum value of the peak EVM computed for each averaging count.<br><br>You do not need to use a selector string to read this result for default signal and result instance. Refer to the Selector Strings topic for information about the string syntax for named signals and results.<br><br>Get Function: RFmxWLAN\_DSSSModAccGetResultsPeakEVM802\_11\_2016Maximum|

# Peak EVM 802.11 2007

# **RFMXWLAN\_ATTR\_DSSSMODACC\_RESULTS\_PEAK\_EVM\_802\_11\_2007\_MEAN**

|**Data Type:**|float64|
| :- | :- |
|**Access:**|read only|
|**Functions:**|RFmxWLAN\_GetAttributeF64|
|**Description:**|Returns the peak EVM of the burst. This value is expressed as a percentage or in dB.<br><br>This measurement is performed in accordance with section 18.4.7.8 of IEEE Standard 802.11-2007. When you set the RFMXWLAN\_ATTR\_DSSSMODACC\_AVERAGING\_ENABLED attribute to RFMXWLAN\_VAL\_DSSSMODACC\_AVERAGING\_ENABLED\_TRUE, this result returns the mean of the peak EVM computed for each averaging count. <br><br>You do not need to use a selector string to read this result for default signal and result instance. Refer to the Selector Strings topic for information about the string syntax for named signals and results.<br><br>Get Function: RFmxWLAN\_DSSSModAccGetResultsPeakEVM802\_11\_2007Mean|

# **RFMXWLAN\_ATTR\_DSSSMODACC\_RESULTS\_PEAK\_EVM\_802\_11\_2007\_MAXIMUM**

|**Data Type:**|float64|
| :- | :- |
|**Access:**|read only|
|**Functions:**|RFmxWLAN\_GetAttributeF64|
|**Description:**|Returns the peak EVM of the burst. This value is expressed as a percentage or in dB.<br><br>This measurement is performed in accordance with section 18.4.7.8 of IEEE Standard 802.11-2007. When you set the RFMXWLAN\_ATTR\_DSSSMODACC\_AVERAGING\_ENABLED attribute to RFMXWLAN\_VAL\_DSSSMODACC\_AVERAGING\_ENABLED\_TRUE, this result returns the maximum value of the peak EVM computed for each averaging count. <br><br>You do not need to use a selector string to read this result for default signal and result instance. Refer to the Selector Strings topic for information about the string syntax for named signals and results.<br><br>Get Function: RFmxWLAN\_DSSSModAccGetResultsPeakEVM802\_11\_2007Maximum|

# Peak EVM 802.11 1999

# **RFMXWLAN\_ATTR\_DSSSMODACC\_RESULTS\_PEAK\_EVM\_802\_11\_1999\_MEAN**

|**Data Type:**|float64|
| :- | :- |
|**Access:**|read only|
|**Functions:**|RFmxWLAN\_GetAttributeF64|
|**Description:**|Returns the peak EVM of the burst. This value is expressed as a percentage or in dB.<br><br>This measurement is performed in accordance with section 18.4.7.8 of IEEE Standard 802.11b-1999. When you set the RFMXWLAN\_ATTR\_DSSSMODACC\_AVERAGING\_ENABLED attribute is set to RFMXWLAN\_VAL\_DSSSMODACC\_AVERAGING\_ENABLED\_TRUE, this result returns the mean of the peak EVM computed for each averaging count. <br><br>You do not need to use a selector string to read this result for default signal and result instance. Refer to the Selector Strings topic for information about the string syntax for named signals and results.<br><br>Get Function: RFmxWLAN\_DSSSModAccGetResultsPeakEVM802\_11\_1999Mean|

# **RFMXWLAN\_ATTR\_DSSSMODACC\_RESULTS\_PEAK\_EVM\_802\_11\_1999\_MAXIMUM**

|**Data Type:**|float64|
| :- | :- |
|**Access:**|read only|
|**Functions:**|RFmxWLAN\_GetAttributeF64|
|**Description:**|Returns the peak EVM of the burst. This value is expressed as percentage or in dB.<br><br>This measurement is performed in accordance with section 18.4.7.8 of IEEE Standard 802.11b-1999. When you set the RFMXWLAN\_ATTR\_DSSSMODACC\_AVERAGING\_ENABLED attribute to RFMXWLAN\_VAL\_DSSSMODACC\_AVERAGING\_ENABLED\_TRUE, this result returns the maximum of the peak EVM computed for each averaging count. <br><br>You do not need to use a selector string to read this result for default signal and result instance. Refer to the Selector Strings topic for information about the string syntax for named signals and results.<br><br>Get Function: RFmxWLAN\_DSSSModAccGetResultsPeakEVM802\_11\_1999Maximum|

# **RFMXWLAN\_ATTR\_DSSSMODACC\_RESULTS\_NUMBER\_OF\_CHIPS\_USED**

|**Data Type:**|int32|
| :- | :- |
|**Access:**|read only|
|**Functions:**|RFmxWLAN\_GetAttributeI32|
|**Description:**|Returns the number of chips used for the DSSSModAcc measurement.<br><br>You do not need to use a selector string to read this result for default signal and result instance. Refer to the Selector Strings topic for information about the string syntax for named signals and results.<br><br>Get Function: RFmxWLAN\_DSSSModAccGetResultsNumberOfChipsUsed|

# **RFMXWLAN\_ATTR\_DSSSMODACC\_RESULTS\_FREQUENCY\_ERROR\_MEAN**

|**Data Type:**|float64|
| :- | :- |
|**Access:**|read only|
|**Functions:**|RFmxWLAN\_GetAttributeF64|
|**Description:**|Returns the carrier frequency error of the transmitter. This value is expressed in Hz.<br><br>When you set the RFMXWLAN\_ATTR\_DSSSMODACC\_AVERAGING\_ENABLED attribute to RFMXWLAN\_VAL\_DSSSMODACC\_AVERAGING\_ENABLED\_TRUE, this result returns the mean of the carrier frequency error computed for each averaging count.<br><br>You do not need to use a selector string to read this result for default signal and result instance. Refer to the Selector Strings topic for information about the string syntax for named signals and results.<br><br>Get Function: RFmxWLAN\_DSSSModAccGetResultsFrequencyErrorMean|

# **RFMXWLAN\_ATTR\_DSSSMODACC\_RESULTS\_CHIP\_CLOCK\_ERROR\_MEAN**

|**Data Type:**|float64|
| :- | :- |
|**Access:**|read only|
|**Functions:**|RFmxWLAN\_GetAttributeF64|
|**Description:**|Returns the chip clock error of the transmitter. This value is expressed in parts per million (ppm).<br><br>When you set the RFMXWLAN\_ATTR\_DSSSMODACC\_AVERAGING\_ENABLED attribute to RFMXWLAN\_VAL\_DSSSMODACC\_AVERAGING\_ENABLED\_TRUE, this result returns the mean of the chip clock error computed for each averaging count.<br><br>You do not need to use a selector string to read this result for default signal and result instance. Refer to the Selector Strings topic for information about the string syntax for named signals and results.<br><br>Get Function: RFmxWLAN\_DSSSModAccGetResultsChipClockErrorMean|

# **RFMXWLAN\_ATTR\_DSSSMODACC\_RESULTS\_IQ\_GAIN\_IMBALANCE\_MEAN**

|**Data Type:**|float64|
| :- | :- |
|**Access:**|read only|
|**Functions:**|RFmxWLAN\_GetAttributeF64|
|**Description:**|Returns the I/Q gain imbalance. This value is expressed in dB.<br><br>I/Q gain imbalance is the ratio of the mean amplitude of the in-phase (I) signal to the mean amplitude of the quadrature-phase (Q) signal. When you set the RFMXWLAN\_ATTR\_DSSSMODACC\_AVERAGING\_ENABLED attribute to RFMXWLAN\_VAL\_DSSSMODACC\_AVERAGING\_ENABLED\_TRUE, this result returns the mean of the I/Q gain imbalance computed for each averaging count. <br><br>You do not need to use a selector string to read this result for default signal and result instance. Refer to the Selector Strings topic for information about the string syntax for named signals and results.<br><br>Get Function: RFmxWLAN\_DSSSModAccGetResultsIQGainImbalanceMean|

# **RFMXWLAN\_ATTR\_DSSSMODACC\_RESULTS\_IQ\_QUADRATURE\_ERROR\_MEAN**

|**Data Type:**|float64|
| :- | :- |
|**Access:**|read only|
|**Functions:**|RFmxWLAN\_GetAttributeF64|
|**Description:**|Returns the I/Q quadrature error. This value is expressed in degrees.<br><br>Quadrature error is the deviation in angle from 90 degrees between the in-phase (I) and quadrature-phase (Q) signals. When you set the RFMXWLAN\_ATTR\_DSSSMODACC\_AVERAGING\_ENABLED attribute to RFMXWLAN\_VAL\_DSSSMODACC\_AVERAGING\_ENABLED\_TRUE, this result returns the mean of the I/Q quadrature error computed for each averaging count. <br><br>You do not need to use a selector string to read this result for default signal and result instance. Refer to the Selector Strings topic for information about the string syntax for named signals and results.<br><br>Get Function: RFmxWLAN\_DSSSModAccGetResultsIQQuadratureErrorMean|

# **RFMXWLAN\_ATTR\_DSSSMODACC\_RESULTS\_IQ\_ORIGIN\_OFFSET\_MEAN**

|**Data Type:**|float64|
| :- | :- |
|**Access:**|read only|
|**Functions:**|RFmxWLAN\_GetAttributeF64|
|**Description:**|Returns the I/Q origin offset. This value is expressed in dB.<br><br>I/Q origin offset is the ratio of the mean value of the signal to the RMS value of the signal. When you set this RFMXWLAN\_ATTR\_DSSSMODACC\_AVERAGING\_ENABLED attribute to RFMXWLAN\_VAL\_DSSSMODACC\_AVERAGING\_ENABLED\_TRUE, this result returns the mean of the I/Q origin offset computed for each averaging count.<br><br>You do not need to use a selector string to read this result for default signal and result instance. Refer to the Selector Strings topic for information about the string syntax for named signals and results.<br><br>Get Function: RFmxWLAN\_DSSSModAccGetResultsIQOriginOffsetMean|

# **RFMXWLAN\_ATTR\_DSSSMODACC\_RESULTS\_RMS\_MAGNITUDE\_ERROR\_MEAN**

|**Data Type:**|float64|
| :- | :- |
|**Access:**|read only|
|**Functions:**|RFmxWLAN\_GetAttributeF64|
|**Description:**|Returns the RMS magnitude error of the received constellation, which is the RMS level of the one minus the magnitude error of the received constellation symbols. This value is expressed as a percentage.<br><br>When you set this RFMXWLAN\_ATTR\_DSSSMODACC\_AVERAGING\_ENABLED attribute to RFMXWLAN\_VAL\_DSSSMODACC\_AVERAGING\_ENABLED\_TRUE, this result returns the mean of the RMS magnitude error computed for each averaging count.<br><br>You do not need to use a selector string to read this result for default signal and result instance. Refer to the Selector Strings topic for information about the string syntax for named signals and results.<br><br>Get Function: RFmxWLAN\_DSSSModAccGetResultsRMSMagnitudeErrorMean|

# **RFMXWLAN\_ATTR\_DSSSMODACC\_RESULTS\_RMS\_PHASE\_ERROR\_MEAN**

|**Data Type:**|float64|
| :- | :- |
|**Access:**|read only|
|**Functions:**|RFmxWLAN\_GetAttributeF64|
|**Description:**|Returns the RMS phase error of the received constellation, which is the RMS level of difference between the ideal and the actual values of the phase of the received constellation symbols. This value is expressed in degrees.<br><br>When you set this RFMXWLAN\_ATTR\_DSSSMODACC\_AVERAGING\_ENABLED attribute to RFMXWLAN\_VAL\_DSSSMODACC\_AVERAGING\_ENABLED\_TRUE, this result returns the mean of the RMS phase error computed for each averaging count.<br><br>You do not need to use a selector string to read this result for default signal and result instance. Refer to the Selector Strings topic for information about the string syntax for named signals and results.<br><br>Get Function: RFmxWLAN\_DSSSModAccGetResultsRMSPhaseErrorMean|

# DSSS ModAcc Results Power

# **RFMXWLAN\_ATTR\_DSSSMODACC\_RESULTS\_PREAMBLE\_AVERAGE\_POWER\_MEAN**

|**Data Type:**|float64|
| :- | :- |
|**Access:**|read only|
|**Functions:**|RFmxWLAN\_GetAttributeF64|
|**Description:**|Returns the average power of the preamble field of the PPDU. This value is expressed in dBm.<br><br>When you set the RFMXWLAN\_ATTR\_DSSSMODACC\_AVERAGING\_ENABLED attribute to RFMXWLAN\_VAL\_DSSSMODACC\_AVERAGING\_ENABLED\_TRUE, this result returns the mean of the average preamble field power computed for each averaging count. <br><br>You do not need to use a selector string to read this result for default signal and result instance. Refer to the Selector Strings topic for information about the string syntax for named signals and results.<br><br>Get Function: RFmxWLAN\_DSSSModAccGetResultsPreambleAveragePowerMean|

# **RFMXWLAN\_ATTR\_DSSSMODACC\_RESULTS\_PREAMBLE\_PEAK\_POWER\_MAXIMUM**

|**Data Type:**|float64|
| :- | :- |
|**Access:**|read only|
|**Functions:**|RFmxWLAN\_GetAttributeF64|
|**Description:**|Returns the peak power of the preamble field of the PPDU. This value is expressed in dBm.<br><br>When you set the RFMXWLAN\_ATTR\_DSSSMODACC\_AVERAGING\_ENABLED attribute to RFMXWLAN\_VAL\_DSSSMODACC\_AVERAGING\_ENABLED\_TRUE, this result returns the maximum of the peak preamble field power computed for each averaging count. <br><br>You do not need to use a selector string to read this result for default signal and result instance. Refer to the Selector Strings topic for information about the string syntax for named signals and results.<br><br>Get Function: RFmxWLAN\_DSSSModAccGetResultsPreamblePeakPowerMaximum|

# **RFMXWLAN\_ATTR\_DSSSMODACC\_RESULTS\_HEADER\_AVERAGE\_POWER\_MEAN**

|**Data Type:**|float64|
| :- | :- |
|**Access:**|read only|
|**Functions:**|RFmxWLAN\_GetAttributeF64|
|**Description:**|Returns the average power of the header field of the PPDU. This value is expressed in dBm.<br><br>When you set the RFMXWLAN\_ATTR\_DSSSMODACC\_AVERAGING\_ENABLED attribute to RFMXWLAN\_VAL\_DSSSMODACC\_AVERAGING\_ENABLED\_TRUE, this result returns the mean of the average header field power computed for each averaging count.<br><br>You do not need to use a selector string to read this result for default signal and result instance. Refer to the Selector Strings topic for information about the string syntax for named signals and results.<br><br>Get Function: RFmxWLAN\_DSSSModAccGetResultsHeaderAveragePowerMean|

# **RFMXWLAN\_ATTR\_DSSSMODACC\_RESULTS\_HEADER\_PEAK\_POWER\_MAXIMUM**

|**Data Type:**|float64|
| :- | :- |
|**Access:**|read only|
|**Functions:**|RFmxWLAN\_GetAttributeF64|
|**Description:**|Returns the peak power of the header field of the PPDU. This value is expressed in dBm.<br><br>When you set the RFMXWLAN\_ATTR\_DSSSMODACC\_AVERAGING\_ENABLED attribute to RFMXWLAN\_VAL\_DSSSMODACC\_AVERAGING\_ENABLED\_TRUE, this result returns the maximum value of the peak header field power computed for each averaging count. <br><br>You do not need to use a selector string to read this result for default signal and result instance. Refer to the Selector Strings topic for information about the string syntax for named signals and results.<br><br>Get Function: RFmxWLAN\_DSSSModAccGetResultsHeaderPeakPowerMaximum|

# **RFMXWLAN\_ATTR\_DSSSMODACC\_RESULTS\_DATA\_AVERAGE\_POWER\_MEAN**

|**Data Type:**|float64|
| :- | :- |
|**Access:**|read only|
|**Functions:**|RFmxWLAN\_GetAttributeF64|
|**Description:**|Returns the average power of the data field of the PPDU. This value is expressed in dBm.<br><br>When you set the RFMXWLAN\_ATTR\_DSSSMODACC\_AVERAGING\_ENABLED attribute to RFMXWLAN\_VAL\_DSSSMODACC\_AVERAGING\_ENABLED\_TRUE, this result returns the mean of the average data field power computed for each averaging count. <br><br>You do not need to use a selector string to read this result for default signal and result instance. Refer to the Selector Strings topic for information about the string syntax for named signals and results.<br><br>Get Function: RFmxWLAN\_DSSSModAccGetResultsDataAveragePowerMean|

# **RFMXWLAN\_ATTR\_DSSSMODACC\_RESULTS\_DATA\_PEAK\_POWER\_MAXIMUM**

|**Data Type:**|float64|
| :- | :- |
|**Access:**|read only|
|**Functions:**|RFmxWLAN\_GetAttributeF64|
|**Description:**|Returns the peak power of the data field of the PPDU. This value is expressed in dBm.<br><br>When you set the RFMXWLAN\_ATTR\_DSSSMODACC\_AVERAGING\_ENABLED attribute to RFMXWLAN\_VAL\_DSSSMODACC\_AVERAGING\_ENABLED\_TRUE, this result returns the maximum value of the peak data field power computed for each averaging count. <br><br>You do not need to use a selector string to read this result for default signal and result instance. Refer to the Selector Strings topic for information about the string syntax for named signals and results.<br><br>Get Function: RFmxWLAN\_DSSSModAccGetResultsDataPeakPowerMaximum|

# **RFMXWLAN\_ATTR\_DSSSMODACC\_RESULTS\_PPDU\_AVERAGE\_POWER\_MEAN**

|**Data Type:**|float64|
| :- | :- |
|**Access:**|read only|
|**Functions:**|RFmxWLAN\_GetAttributeF64|
|**Description:**|Returns the average power of the PPDU. This value is expressed in dBm.<br><br>When you set the RFMXWLAN\_ATTR\_DSSSMODACC\_AVERAGING\_ENABLED attribute to RFMXWLAN\_VAL\_DSSSMODACC\_AVERAGING\_ENABLED\_TRUE, this result returns the mean of the average PPDU power computed for each averaging count.<br><br>You do not need to use a selector string to read this result for default signal and result instance. Refer to the Selector Strings topic for information about the string syntax for named signals and results.<br><br>Get Function: RFmxWLAN\_DSSSModAccGetResultsPPDUAveragePowerMean|

# **RFMXWLAN\_ATTR\_DSSSMODACC\_RESULTS\_PPDU\_PEAK\_POWER\_MAXIMUM**

|**Data Type:**|float64|
| :- | :- |
|**Access:**|read only|
|**Functions:**|RFmxWLAN\_GetAttributeF64|
|**Description:**|Returns the peak power of the PPDU. This value is expressed in dBm.<br><br>When you set the RFMXWLAN\_ATTR\_DSSSMODACC\_AVERAGING\_ENABLED attribute to RFMXWLAN\_VAL\_DSSSMODACC\_AVERAGING\_ENABLED\_TRUE, this result returns the maximum value of the peak PPDU power computed for each averaging count. <br><br>You do not need to use a selector string to read this result for default signal and result instance. Refer to the Selector Strings topic for information about the string syntax for named signals and results.<br><br>Get Function: RFmxWLAN\_DSSSModAccGetResultsPPDUPeakPowerMaximum|

# **RFMXWLAN\_ATTR\_DSSSMODACC\_RESULTS\_CUSTOM\_GATE\_AVERAGE\_POWER\_MEAN**

|**Data Type:**|float64|
| :- | :- |
|**Access:**|read only|
|**Functions:**|RFmxWLAN\_GetAttributeF64|
|**Description:**|Returns the average power of the custom gate. This value is expressed in dBm.<br><br>When you set the RFMXWLAN\_ATTR\_DSSSMODACC\_AVERAGING\_ENABLED attribute to RFMXWLAN\_VAL\_DSSSMODACC\_AVERAGING\_ENABLED\_TRUE, this result returns the mean value of the average custom gate power computed for each averaging count. <br><br>Use 'gate(k)' as the selector string to read the result.<br><br>Get Function: RFmxWLAN\_DSSSModAccGetResultsCustomGateAveragePowerMean|

# **RFMXWLAN\_ATTR\_DSSSMODACC\_RESULTS\_CUSTOM\_GATE\_PEAK\_POWER\_MAXIMUM**

|**Data Type:**|float64|
| :- | :- |
|**Access:**|read only|
|**Functions:**|RFmxWLAN\_GetAttributeF64|
|**Description:**|Returns the peak power of the custom gate. This value is expressed in dBm.<br><br>When you set the RFMXWLAN\_ATTR\_DSSSMODACC\_AVERAGING\_ENABLED attribute to RFMXWLAN\_VAL\_DSSSMODACC\_AVERAGING\_ENABLED\_TRUE, this result returns the maximum value of the peak custom gate power computed for each averaging count. <br><br>Use 'gate(k)' as the selector string to query the result.<br><br>Get Function: RFmxWLAN\_DSSSModAccGetResultsCustomGatePeakPowerMaximum|

# DSSS ModAcc PPDU Info

# **RFMXWLAN\_ATTR\_DSSSMODACC\_RESULTS\_DATA\_MODULATION\_FORMAT**

|**Data Type:**|int32|
| :- | :- |
|**Access:**|read only|
|**Functions:**|RFmxWLAN\_GetAttributeI32|
|**Description:**|Returns the data modulation format results of the analyzed waveform.<br><br>You do not need to use a selector string to read this result for default signal and result instance. Refer to the Selector Strings topic for information about the string syntax for named signals and results.<br><br>Get Function: RFmxWLAN\_DSSSModAccGetResultsDataModulationFormat|
|**Values:**||

|RFMXWLAN\_VAL\_DSSSMODACC\_DATA\_MODULATION\_FORMAT\_DSSS1MBPS (0)|Indicates that the modulation format is DSSS and the data rate is 1 Mbps. |
| :- | :- |
|RFMXWLAN\_VAL\_DSSSMODACC\_DATA\_MODULATION\_FORMAT\_DSSS2MBPS (1)|Indicates that the modulation format is DSSS and the data rate is 2 Mbps. |
|RFMXWLAN\_VAL\_DSSSMODACC\_DATA\_MODULATION\_FORMAT\_CCK5\_5MBPS (2)|Indicates that the modulation format is CCK and the data rate is 5.5 Mbps. |
|RFMXWLAN\_VAL\_DSSSMODACC\_DATA\_MODULATION\_FORMAT\_CCK11MBPS (3)|Indicates that the modulation format is CCK and the data rate is 11 Mbps. |
|RFMXWLAN\_VAL\_DSSSMODACC\_DATA\_MODULATION\_FORMAT\_PBCC5\_5MBPS (4)|Indicates that the modulation format is PBCC and the data rate is 5.5 Mbps. |
|RFMXWLAN\_VAL\_DSSSMODACC\_DATA\_MODULATION\_FORMAT\_PBCC11MBPS (5)|Indicates that the modulation format is PBCC and the data rate is 11 Mbps. |
|RFMXWLAN\_VAL\_DSSSMODACC\_DATA\_MODULATION\_FORMAT\_PBCC22MBPS (6)|Indicates that the modulation format is PBCC and the data rate is 22 Mbps. |
|RFMXWLAN\_VAL\_DSSSMODACC\_DATA\_MODULATION\_FORMAT\_PBCC33MBPS (7)|Indicates that the modulation format is PBCC and the data rate is 33 Mbps. |

| :- | :- |

# **RFMXWLAN\_ATTR\_DSSSMODACC\_RESULTS\_PAYLOAD\_LENGTH**

|**Data Type:**|int32|
| :- | :- |
|**Access:**|read only|
|**Functions:**|RFmxWLAN\_GetAttributeI32|
|**Description:**|Returns the payload length of the acquired burst. This value is expressed in bytes.<br><br>You do not need to use a selector string to read this result for default signal and result instance. Refer to the Selector Strings topic for information about the string syntax for named signals and results.<br><br>Get Function: RFmxWLAN\_DSSSModAccGetResultsPayloadLength|

# **RFMXWLAN\_ATTR\_DSSSMODACC\_RESULTS\_PREAMBLE\_TYPE**

|**Data Type:**|int32|
| :- | :- |
|**Access:**|read only|
|**Functions:**|RFmxWLAN\_GetAttributeI32|
|**Description:**|Returns the detected preamble type of the acquired burst.<br><br>You do not need to use a selector string to read this result for default signal and result instance. Refer to the Selector Strings topic for information about the string syntax for named signals and results.<br><br>Get Function: RFmxWLAN\_DSSSModAccGetResultsPreambleType|
|**Values:**||

|RFMXWLAN\_VAL\_DSSSMODACC\_PREAMBLE\_TYPE\_LONG (0)|Indicates that the PPDU has a long PHY preamble and header. |
| :- | :- |
|RFMXWLAN\_VAL\_DSSSMODACC\_PREAMBLE\_TYPE\_SHORT (1)|Indicates that the PPDU has a short PHY preamble and header. |

| :- | :- |

# **RFMXWLAN\_ATTR\_DSSSMODACC\_RESULTS\_LOCKED\_CLOCKS\_BIT**

|**Data Type:**|int32|
| :- | :- |
|**Access:**|read only|
|**Functions:**|RFmxWLAN\_GetAttributeI32|
|**Description:**|Returns the value of the locked clocks bit in the Long PHY SERVICE field.<br><br>A value of 1 indicates that the transmit frequency and the symbol clock are derived from the same oscillator. A value of 0 indicates that the transmit frequency and the symbol clock are derived from independent oscillators.<br><br>You do not need to use a selector string to read this result for default signal and result instance. Refer to the Selector Strings topic for information about the string syntax for named signals and results.<br><br>Get Function: RFmxWLAN\_DSSSModAccGetResultsLockedClocksBit|

# **RFMXWLAN\_ATTR\_DSSSMODACC\_RESULTS\_HEADER\_CRC\_STATUS**

|**Data Type:**|int32|
| :- | :- |
|**Access:**|read only|
|**Functions:**|RFmxWLAN\_GetAttributeI32|
|**Description:**|Returns whether the header cyclic redundancy check (CRC) is successfully passed, as defined in section 16.2.3.7 of IEEE Standard 802.11 2016.<br><br>You do not need to use a selector string to read this result for default signal and result instance. Refer to the Selector Strings topic for information about the string syntax for named signals and results.<br><br>Get Function: RFmxWLAN\_DSSSModAccGetResultsHeaderCRCStatus|
|**Values:**||

|RFMXWLAN\_VAL\_DSSSMODACC\_HEADER\_CRC\_STATUS\_FAIL (0)|Returns that the header CRC failed. |
| :- | :- |
|RFMXWLAN\_VAL\_DSSSMODACC\_HEADER\_CRC\_STATUS\_PASS (1)|Returns that the header CRC passed. |

| :- | :- |

# **RFMXWLAN\_ATTR\_DSSSMODACC\_RESULTS\_PSDU\_CRC\_STATUS**

|**Data Type:**|int32|
| :- | :- |
|**Access:**|read only|
|**Functions:**|RFmxWLAN\_GetAttributeI32|
|**Description:**|IndicatesÂ whether the cyclic redundancy check (CRC) of the received decoded PLCP service data unit (PSDU) has passed.<br><br>The measurement calculates the CRC over the decoded bits, excluding the last 32 bits. The measurement then compares this value with the CRC value in the received payload, which is represented by the last 32 bits of the PSDU. <br><br>You do not need to use a selector string to read this result for default signal and result instance. Refer to the Selector Strings topic for information about the string syntax for named signals and results.<br><br>Get Function: RFmxWLAN\_DSSSModAccGetResultsPSDUCRCStatus|
|**Values:**||

|RFMXWLAN\_VAL\_DSSSMODACC\_PSDU\_CRC\_STATUS\_FAIL (0)|Indicates that the PSDU CRC failed. |
| :- | :- |
|RFMXWLAN\_VAL\_DSSSMODACC\_PSDU\_CRC\_STATUS\_PASS (1)|Indicates that the PSDU CRC passed. |

| :- | :- |


# General Attributes
  - [**RFMXNR\_ATTR\_SELECTED\_PORTS**](#RFMXNR_ATTR_SELECTED_PORTS)
  - [**RFMXNR\_ATTR\_CENTER\_FREQUENCY**](#RFMXNR_ATTR_CENTER_FREQUENCY)
  - [**RFMXNR\_ATTR\_REFERENCE\_LEVEL**](#RFMXNR_ATTR_REFERENCE_LEVEL)
  - [**RFMXNR\_ATTR\_EXTERNAL\_ATTENUATION**](#RFMXNR_ATTR_EXTERNAL_ATTENUATION)
  - [**RFMXNR\_ATTR\_REFERENCE\_LEVEL\_HEADROOM**](#RFMXNR_ATTR_REFERENCE_LEVEL_HEADROOM)
  - [**RFMXNR\_ATTR\_LINK\_DIRECTION**](#RFMXNR_ATTR_LINK_DIRECTION)
  - [**RFMXNR\_ATTR\_GNODEB\_CATEGORY**](#RFMXNR_ATTR_GNODEB_CATEGORY)
  - [**RFMXNR\_ATTR\_GNODEB\_TYPE**](#RFMXNR_ATTR_GNODEB_TYPE)
  - [**RFMXNR\_ATTR\_TRANSMIT\_ANTENNA\_TO\_ANALYZE**](#RFMXNR_ATTR_TRANSMIT_ANTENNA_TO_ANALYZE)
  - [**RFMXNR\_ATTR\_POWER\_CLASS**](#RFMXNR_ATTR_POWER_CLASS)
  - [**RFMXNR\_ATTR\_PIBY2BPSK\_POWER\_BOOST\_ENABLED**](#RFMXNR_ATTR_PIBY2BPSK_POWER_BOOST_ENABLED)
  - [**RFMXNR\_ATTR\_DOWNLINK\_CHANNEL\_CONFIGURATION\_MODE**](#RFMXNR_ATTR_DOWNLINK_CHANNEL_CONFIGURATION_MODE)
  - [**RFMXNR\_ATTR\_AUTO\_INCREMENT\_CELL\_ID\_ENABLED**](#RFMXNR_ATTR_AUTO_INCREMENT_CELL_ID_ENABLED)
  - [**RFMXNR\_ATTR\_NUMBER\_OF\_SUBBLOCKS**](#RFMXNR_ATTR_NUMBER_OF_SUBBLOCKS)
  - [**RFMXNR\_ATTR\_SUBBLOCK\_FREQUENCY\_DEFINITION**](#RFMXNR_ATTR_SUBBLOCK_FREQUENCY_DEFINITION)
  - [**RFMXNR\_ATTR\_SUBBLOCK\_TRANSMIT\_LO\_FREQUENCY**](#RFMXNR_ATTR_SUBBLOCK_TRANSMIT_LO_FREQUENCY)
  - [**RFMXNR\_ATTR\_PHASE\_COMPENSATION\_FREQUENCY**](#RFMXNR_ATTR_PHASE_COMPENSATION_FREQUENCY)
  - [**RFMXNR\_ATTR\_FREQUENCY\_RANGE**](#RFMXNR_ATTR_FREQUENCY_RANGE)
  - [**RFMXNR\_ATTR\_BAND**](#RFMXNR_ATTR_BAND)
  - [**RFMXNR\_ATTR\_SUBBLOCK\_ENDC\_NOMINAL\_SPACING\_ADJUSTMENT**](#RFMXNR_ATTR_SUBBLOCK_ENDC_NOMINAL_SPACING_ADJUSTMENT)
  - [**RFMXNR\_ATTR\_CHANNEL\_RASTER**](#RFMXNR_ATTR_CHANNEL_RASTER)
  - [**RFMXNR\_ATTR\_COMPONENT\_CARRIER\_SPACING\_TYPE**](#RFMXNR_ATTR_COMPONENT_CARRIER_SPACING_TYPE)
  - [**RFMXNR\_ATTR\_COMPONENT\_CARRIER\_AT\_CENTER\_FREQUENCY**](#RFMXNR_ATTR_COMPONENT_CARRIER_AT_CENTER_FREQUENCY)
  - [**RFMXNR\_ATTR\_RESULT\_FETCH\_TIMEOUT**](#RFMXNR_ATTR_RESULT_FETCH_TIMEOUT)
# **RFMXNR\_ATTR\_SELECTED\_PORTS**

|**Data Type:**|char []|
| :- | :- |
|**Access:**|read/write|
|**Functions:**|RFmxNR\_SetAttributeString<br>RFmxNR\_GetAttributeString|
|**Description:**|Specifies the instrument port to be configured to acquire a signal. Use RFmxInstr\_GetAvailablePorts function to get the valid port names.<br><br>You do not need to use a selector string to configure or read this attribute for the default signal instance. Refer to the Selector Strings topic for information about the string syntax for named signals.<br><br>Valid values<br><br>PXIe-5830 if0, if1 <br><br>PXIe-5831/5832 if0, if1, rf(0-1)/port(x), where 0-1 indicates one (0) or two (1) mmRH-5582 connections and x is the port number on the mmRH-5582 front panel <br><br>Other devices '' (empty string) <br><br><br>Default values<br><br>PXIe-5830/5831/5832 if1 <br><br>Other devices '' (empty string) <br><br><br>Get Function: RFmxNR\_GetSelectedPorts<br>Set Function: RFmxNR\_SetSelectedPorts|

# **RFMXNR\_ATTR\_CENTER\_FREQUENCY**

|**Data Type:**|float64|
| :- | :- |
|**Access:**|read/write|
|**Functions:**|RFmxNR\_SetAttributeF64<br>RFmxNR\_GetAttributeF64|
|**Description:**|Specifies the center frequency of the acquired RF signal for a single carrier. This value is expressed in Hz. For intraband carrier aggregation, this attribute specifies the reference frequency of a subblock. Depending on the Subblock Frequency Definition attribute, the center frequency can either be absolute or relative to first subblock's center frequency. All component carrier frequencies within the subblock are defined with respect to this frequency.<br><br>Use 'subblock(n)' as the Selector Strings to configure or read this attribute.<br><br>The default of this attribute is hardware dependent.<br><br>Get Function: RFmxNR\_GetCenterFrequency<br>Set Function: RFmxNR\_SetCenterFrequency|

# **RFMXNR\_ATTR\_REFERENCE\_LEVEL**

|**Data Type:**|float64|
| :- | :- |
|**Access:**|read/write|
|**Functions:**|RFmxNR\_SetAttributeF64<br>RFmxNR\_GetAttributeF64|
|**Description:**|Specifies the reference level which represents the maximum expected power of the RF input signal. This value is expressed in dBm for RF devices and Vpk-pk for baseband devices.<br><br>You do not need to use a selector string to configure or read this attribute for the default signal instance. Refer to the Selector Strings topic for information about the string syntax for named signals.<br><br>The default of this attribute is hardware dependent.<br><br>Get Function: RFmxNR\_GetReferenceLevel<br>Set Function: RFmxNR\_SetReferenceLevel|

# **RFMXNR\_ATTR\_EXTERNAL\_ATTENUATION**

|**Data Type:**|float64|
| :- | :- |
|**Access:**|read/write|
|**Functions:**|RFmxNR\_SetAttributeF64<br>RFmxNR\_GetAttributeF64|
|**Description:**|Specifies the attenuation of a switch (or cable) connected to the RF IN connector of the signal analyzer. This value is expressed in dB. For more information about attenuation, refer to the Attenuation and Signal Levels topic for your device in the NI RF Vector Signal Analyzers Help.<br><br>You do not need to use a selector string to configure or read this attribute for the default signal instance. Refer to the Selector Strings topic for information about the string syntax for named signals.<br><br>The default value is 0.<br><br>Get Function: RFmxNR\_GetExternalAttenuation<br>Set Function: RFmxNR\_SetExternalAttenuation|

# **RFMXNR\_ATTR\_REFERENCE\_LEVEL\_HEADROOM**

|**Data Type:**|float64|
| :- | :- |
|**Access:**|read/write|
|**Functions:**|RFmxNR\_SetAttributeF64<br>RFmxNR\_GetAttributeF64|
|**Description:**|Specifies the margin RFmx adds to the RFMXNR\_ATTR\_REFERENCE\_LEVEL attribute. The margin avoids clipping and overflow warnings if the input signal exceeds the configured reference level.<br><br>RFmx configures the input gain to avoid clipping and associated overflow warnings provided the instantaneous power of the input signal remains within the RFMXNR\_ATTR\_REFERENCE\_LEVEL plus the RFMXNR\_ATTR\_REFERENCE\_LEVEL\_HEADROOM. If you know the input power of the signal precisely or previously included the margin in the RFMXNR\_ATTR\_REFERENCE\_LEVEL, you could improve the signal-to-noise ratio by reducing the RFMXNR\_ATTR\_REFERENCE\_LEVEL\_HEADROOM. <br><br>You do not need to use a selector string to configure or read this attribute for the default signal instance. Refer to the Selector Strings topic for information about the string syntax for named signals. <br><br>Supported devices: PXIe-5668R, PXIe-5830/5831/5832/5840/5841.<br><br>Default values<br><br>PXIe-5668 6 dB <br><br>PXIe-5830/5831/5832/5841 1 dB <br><br>PXIe-5840 0 dB <br><br><br>Get Function: RFmxNR\_GetReferenceLevelHeadroom<br>Set Function: RFmxNR\_SetReferenceLevelHeadroom|

# **RFMXNR\_ATTR\_LINK\_DIRECTION**

|**Data Type:**|int32|
| :- | :- |
|**Access:**|read/write|
|**Functions:**|RFmxNR\_SetAttributeI32<br>RFmxNR\_GetAttributeI32|
|**Description:**|Specifies the link direction of the received signal.<br><br>You do not need to use a selector string to configure or read this attribute for the default signal instance. Refer to the Selector Strings topic for information about the string syntax for named signals.<br><br>The default value is RFMXNR\_VAL\_LINK\_DIRECTION\_UPLINK.<br><br>Get Function: RFmxNR\_GetLinkDirection<br>Set Function: RFmxNR\_SetLinkDirection|
|**Values:**||

|RFMXNR\_VAL\_LINK\_DIRECTION\_DOWNLINK (0)|NR measurement uses 3GPP NR downlink specification to measure the received signal. |
| :- | :- |
|RFMXNR\_VAL\_LINK\_DIRECTION\_UPLINK (1)|NR measurement uses 3GPP NR uplink specification to measure the received signal. |


# **RFMXNR\_ATTR\_GNODEB\_CATEGORY**

|**Data Type:**|int32|
| :- | :- |
|**Access:**|read/write|
|**Functions:**|RFmxNR\_SetAttributeI32<br>RFmxNR\_GetAttributeI32|
|**Description:**|Specifies the downlink gNodeB (Base Station) category. Refer to the [3GPP 38.104](https://www.etsi.org/deliver/etsi_ts/138100_138199/138104/15.04.00_60/ts_138104v150400p.pdf) specification for more information about gNodeB category.<br><br>You do not need to use a selector string to configure or read this attribute for the default signal instance. Refer to the Selector Strings topic for information about the string syntax for named signals.<br><br>The default value is Wide Area Base Station - Category A.<br><br>Get Function: RFmxNR\_GetgNodeBCategory<br>Set Function: RFmxNR\_SetgNodeBCategory|
|**Values:**||

|RFMXNR\_VAL\_GNODEB\_CATEGORY\_WIDE\_AREA\_BASE\_STATION\_CATEGORY\_A (0)|The gNodeB type is Wide Area Base Station - Category A. |
| :- | :- |
|RFMXNR\_VAL\_GNODEB\_CATEGORY\_WIDE\_AREA\_BASE\_STATION\_CATEGORY\_B\_OPTION1 (1)|The gNodeB type is Wide Area Base Station - Category B Option1. |
|RFMXNR\_VAL\_GNODEB\_CATEGORY\_WIDE\_AREA\_BASE\_STATION\_CATEGORY\_B\_OPTION2 (2)|The gNodeB type is Wide Area Base Station - Category B Option2. |
|RFMXNR\_VAL\_GNODEB\_CATEGORY\_LOCAL\_AREA\_BASE\_STATION (3)|The gNodeB type is Local Area Base Station. |
|RFMXNR\_VAL\_GNODEB\_CATEGORY\_MEDIUM\_RANGE\_BASE\_STATION (5)|The gNodeB type is Medium Range Base Station. |
|RFMXNR\_VAL\_GNODEB\_CATEGORY\_FR2\_CATEGORY\_A (6)|The gNodeB type is FR2 Category A. |
|RFMXNR\_VAL\_GNODEB\_CATEGORY\_FR2\_CATEGORY\_B (7)|The gNodeB type is FR2 Category B. |


# **RFMXNR\_ATTR\_GNODEB\_TYPE**

|**Data Type:**|int32|
| :- | :- |
|**Access:**|read/write|
|**Functions:**|RFmxNR\_SetAttributeI32<br>RFmxNR\_GetAttributeI32|
|**Description:**|Specifies the downlink gNodeB (Base Station) type. Refer to the [3GPP 38.104](https://www.etsi.org/deliver/etsi_ts/138100_138199/138104/15.04.00_60/ts_138104v150400p.pdf) specification for more information about RFMXNR\_ATTR\_GNODEB\_TYPE.<br><br>You do not need to use a selector string to configure or read this attribute for the default signal instance. Refer to the Selector Strings topic for information about the string syntax for named signals.<br><br>The default value is Type 1-C.<br><br>Get Function: RFmxNR\_GetgNodeBType<br>Set Function: RFmxNR\_SetgNodeBType|
|**Values:**||

|RFMXNR\_VAL\_GNODEB\_TYPE\_1C (0)|Type 1-C NR base station operating at FR1 and conducted requirements apply. |
| :- | :- |
|RFMXNR\_VAL\_GNODEB\_TYPE\_1H (1)|Type 1-H base station operating at FR1 and conducted and OTA requirements apply. |
|RFMXNR\_VAL\_GNODEB\_TYPE\_1O (2)|Type 1-O base station operating at FR1 and OTA requirements apply. |
|RFMXNR\_VAL\_GNODEB\_TYPE\_2O (3)||


# **RFMXNR\_ATTR\_TRANSMIT\_ANTENNA\_TO\_ANALYZE**

|**Data Type:**|int32|
| :- | :- |
|**Access:**|read/write|
|**Functions:**|RFmxNR\_SetAttributeI32<br>RFmxNR\_GetAttributeI32|
|**Description:**|Specifies the physical antenna that is currently connected to the analyzer.<br><br>You do not need to use a selector string to configure or read this attribute for the default signal instance. Refer to the Selector Strings topic for information about the string syntax for named signals.<br><br>The default value is 0.<br><br>Get Function: RFmxNR\_GetTransmitAntennaToAnalyze<br>Set Function: RFmxNR\_SetTransmitAntennaToAnalyze|

# **RFMXNR\_ATTR\_POWER\_CLASS**

|**Data Type:**|int32|
| :- | :- |
|**Access:**|read/write|
|**Functions:**|RFmxNR\_SetAttributeI32<br>RFmxNR\_GetAttributeI32|
|**Description:**|Specifies the power class for the UE as specified in section 6.2 of 3GPP 38.101-1/2/3 specification.<br><br>This attribute impacts the spectral flatness mask for uplink.<br><br>You do not need to use a selector string to configure or read this attribute for the default signal instance. Refer to the Selector Strings topic for information about the string syntax for named signals.<br><br>The default value is 3.<br><br>Get Function: RFmxNR\_GetPowerClass<br>Set Function: RFmxNR\_SetPowerClass|

# **RFMXNR\_ATTR\_PIBY2BPSK\_POWER\_BOOST\_ENABLED**

|**Data Type:**|int32|
| :- | :- |
|**Access:**|read/write|
|**Functions:**|RFmxNR\_SetAttributeI32<br>RFmxNR\_GetAttributeI32|
|**Description:**|Specifies the power boost for PI/2 BPSK signal when you set the RFMXNR\_ATTR\_FREQUENCY\_RANGE attribute to RFMXNR\_VAL\_FREQUENCY\_RANGE\_RANGE1. This attribute is valid only for uplink direction.<br><br>For PI/2 BPSK modulation, if this attribute is set to True, Power Class attribute to 3,RFMXNR\_ATTR\_BAND attribute to 40, 41, 77, 78, or 79, and the RFMXNR\_ATTR\_PUSCH\_SLOT\_ALLOCATION attribute is set such that, at most 40% of the radio frame is active, then the EVM Equalizer spectral flatness mask specified in section 6.4.2.4.1 of 3GPP 38.101-1 is used. Otherwise the EVM Equalizer spectral flatness mask specified in section 6.4.2.4 of 3GPP 38.101-1 is used.<br><br>When you set the RFMXNR\_ATTR\_FREQUENCY\_RANGE attribute to Range 2, the measurement ignores the RFMXNR\_ATTR\_PIBY2BPSK\_POWER\_BOOST\_ENABLED attribute. In this case, when you set the RFMXNR\_ATTR\_MODACC\_SPECTRAL\_FLATNESS\_CONDITION attribute to RFMXNR\_VAL\_MODACC\_SPECTRAL\_FLATNESS\_CONDITION\_NORMAL, the equalizer spectral flatness mask as specified in section 6.4.2.5 of 3GPP TS 38.101-2 is used for the PI/2 BPSK signal. Otherwise, the equalizer spectral flatness mask as specified in section 6.4.2.4 of 3GPP 38.101-2 is used.<br><br>You do not need to use a selector string to configure or read this attribute for the default signal instance. Refer to the Selector Strings topic for information about the string syntax for named signals.<br><br>The default value is RFMXNR\_VAL\_PIBY2BPSK\_POWER\_BOOST\_ENABLED\_FALSE.<br><br>Get Function: RFmxNR\_GetPiBy2BPSKPowerBoostEnabled<br>Set Function: RFmxNR\_SetPiBy2BPSKPowerBoostEnabled|
|**Values:**||

|RFMXNR\_VAL\_PIBY2BPSK\_POWER\_BOOST\_ENABLED\_FALSE (0)|Power boost for PI/2 BPSK modulation is not enabled. |
| :- | :- |
|RFMXNR\_VAL\_PIBY2BPSK\_POWER\_BOOST\_ENABLED\_TRUE (1)|Power boost for PI/2 BPSK modulation is enabled. |


# **RFMXNR\_ATTR\_DOWNLINK\_CHANNEL\_CONFIGURATION\_MODE**

|**Data Type:**|int32|
| :- | :- |
|**Access:**|read/write|
|**Functions:**|RFmxNR\_SetAttributeI32<br>RFmxNR\_GetAttributeI32|
|**Description:**|Specifies the downlink channel configuration mode.<br><br>You do not need to use a selector string to configure or read this attribute for the default signal instance. Refer to the Selector Strings topic for information about the string syntax for named signals.<br><br>The default value is RFMXNR\_VAL\_DOWNLINK\_CHANNEL\_CONFIGURATION\_MODE\_TEST\_MODEL.<br><br>Get Function: RFmxNR\_GetDownlinkChannelConfigurationMode<br>Set Function: RFmxNR\_SetDownlinkChannelConfigurationMode|
|**Values:**||

|RFMXNR\_VAL\_DOWNLINK\_CHANNEL\_CONFIGURATION\_MODE\_USER\_DEFINED (1)|The user sets all signals and channels manually. |
| :- | :- |
|RFMXNR\_VAL\_DOWNLINK\_CHANNEL\_CONFIGURATION\_MODE\_TEST\_MODEL (2)|A Test Model needs to be selected in theDownlink Test Model attribute to configure all the signals and channels automatically, according to the section 4.9.2 of 3GPP 38.141-1/2 specification. |


# **RFMXNR\_ATTR\_AUTO\_INCREMENT\_CELL\_ID\_ENABLED**

|**Data Type:**|int32|
| :- | :- |
|**Access:**|read/write|
|**Functions:**|RFmxNR\_SetAttributeI32<br>RFmxNR\_GetAttributeI32|
|**Description:**|Specifies whether the cell ID of component carrier is auto calculated and configured by the measurement or configured by the user.<br><br>You do not need to use a selector string to configure or read this attribute for the default signal instance. Refer to the Selector Strings topic for information about the string syntax for named signals.<br><br>The default value is RFMXNR\_VAL\_AUTO\_INCREMENT\_CELL\_ID\_ENABLED\_FALSE.<br><br>Get Function: RFmxNR\_GetAutoIncrementCellIDEnabled<br>Set Function: RFmxNR\_SetAutoIncrementCellIDEnabled|
|**Values:**||

|RFMXNR\_VAL\_AUTO\_INCREMENT\_CELL\_ID\_ENABLED\_FALSE (0)|The measurement uses the user-configured cell IDs. |
| :- | :- |
|RFMXNR\_VAL\_AUTO\_INCREMENT\_CELL\_ID\_ENABLED\_TRUE (1)|The Cell ID of each CC is auto calculated as specified in section 4.9.2.3 of 3GPP 38.141 specification. |


# **RFMXNR\_ATTR\_NUMBER\_OF\_SUBBLOCKS**

|**Data Type:**|int32|
| :- | :- |
|**Access:**|read/write|
|**Functions:**|RFmxNR\_SetAttributeI32<br>RFmxNR\_GetAttributeI32|
|**Description:**|Specifies the number of subblocks configured in intraband non-contiguous carrier aggregation scenarios.<br><br>You do not need to use a selector string to configure or read this attribute for the default signal instance. Refer to the Selector Strings topic for information about the string syntax for named signals.<br><br>The default value is 1. Set this attribute to 1 for single carrier and intra-band contiguous carrier aggregation.<br><br>Get Function: RFmxNR\_GetNumberOfSubblocks<br>Set Function: RFmxNR\_SetNumberOfSubblocks|

# **RFMXNR\_ATTR\_SUBBLOCK\_FREQUENCY\_DEFINITION**

|**Data Type:**|int32|
| :- | :- |
|**Access:**|read/write|
|**Functions:**|RFmxNR\_SetAttributeI32<br>RFmxNR\_GetAttributeI32|
|**Description:**|Specifies if the subblock center frequency definition is an absolute frequency or relative to the absolute frequency of the first subblock. This attribute is ignored for the first subblock and is considered to be absolute by the measurement.<br><br>Use 'subblock(n)' as the Selector Strings to configure or read this attribute.<br><br>The default value is RFMXNR\_VAL\_SUBBLOCK\_FREQUENCY\_DEFINITION\_RELATIVE.<br><br>Get Function: RFmxNR\_GetSubblockFrequencyDefinition<br>Set Function: RFmxNR\_SetSubblockFrequencyDefinition|
|**Values:**||

|RFMXNR\_VAL\_SUBBLOCK\_FREQUENCY\_DEFINITION\_RELATIVE (0)|Subblock center frequency is relative to the center frequency of the first subblock. |
| :- | :- |
|RFMXNR\_VAL\_SUBBLOCK\_FREQUENCY\_DEFINITION\_ABSOLUTE (1)|Subblock center frequency is an absolute frequency. |


# **RFMXNR\_ATTR\_SUBBLOCK\_TRANSMIT\_LO\_FREQUENCY**

|**Data Type:**|float64|
| :- | :- |
|**Access:**|read/write|
|**Functions:**|RFmxNR\_SetAttributeF64<br>RFmxNR\_GetAttributeF64|
|**Description:**|Specifies the frequency of the transmitters local oscillator. This value is expressed in Hz. The frequency is defined per subblock and relative to the respective subblock center frequency.<br><br>Use 'subblock(n)' as the Selector String to configure or read this attribute.<br><br>The default value is 0.<br><br>Get Function: RFmxNR\_GetSubblockTransmitLOFrequency<br>Set Function: RFmxNR\_SetSubblockTransmitLOFrequency|

# **RFMXNR\_ATTR\_PHASE\_COMPENSATION\_FREQUENCY**

|**Data Type:**|float64|
| :- | :- |
|**Access:**|read/write|
|**Functions:**|RFmxNR\_SetAttributeF64<br>RFmxNR\_GetAttributeF64|
|**Description:**|Specifies the frequency used for phase compensation of the signal when you set the RFMXNR\_ATTR\_PHASE\_COMPENSATION attribute to RFMXNR\_VAL\_PHASE\_COMPENSATION\_USER\_DEFINED. This value is expressed in Hz.<br><br>Use 'subblock(n)' as the Selector String to configure or read this attribute.<br><br>The default value is 0.<br><br>Get Function: RFmxNR\_GetPhaseCompensationFrequency<br>Set Function: RFmxNR\_SetPhaseCompensationFrequency|

# **RFMXNR\_ATTR\_FREQUENCY\_RANGE**

|**Data Type:**|int32|
| :- | :- |
|**Access:**|read/write|
|**Functions:**|RFmxNR\_SetAttributeI32<br>RFmxNR\_GetAttributeI32|
|**Description:**|Specifies whether to use channel bandwidth and subcarrier spacing configuration supported in the frequency range 1 (sub 6 GHz) or the frequency range 2 (above 24 GHz).<br><br>Use 'subblock(n)' as the Selector Strings to configure or read this attribute.<br><br>The default value is RFMXNR\_VAL\_FREQUENCY\_RANGE\_RANGE1.<br><br>Get Function: RFmxNR\_GetFrequencyRange<br>Set Function: RFmxNR\_SetFrequencyRange|
|**Values:**||

|RFMXNR\_VAL\_FREQUENCY\_RANGE\_RANGE1 (0)|Measurement uses the channel bandwidth and the subcarrier spacing configuration supported in frequency range 1 (sub 6 GHz). |
| :- | :- |
|RFMXNR\_VAL\_FREQUENCY\_RANGE\_RANGE2 (1)|Measurement uses the channel bandwidth and the subcarrier spacing configuration supported in frequency range 2 (above 24 GHz). |


# **RFMXNR\_ATTR\_BAND**

|**Data Type:**|int32|
| :- | :- |
|**Access:**|read/write|
|**Functions:**|RFmxNR\_SetAttributeI32<br>RFmxNR\_GetAttributeI32|
|**Description:**|Specifies the evolved universal terrestrial radio access (E-UTRA) or NR operating frequency band of a subblock as specified in section 5.2 of the 3GPP 38.101-1/2/3 specification. RFMXNR\_ATTR\_BAND determines the spectral flatness mask and spectral emission mask.<br><br>Use 'subblock(n)' as the Selector Strings to configure or read this attribute.<br><br>The default value is 78. <br><br>Valid values for frequency range 1 are 1, 2, 3, 5, 7, 8, 12, 13, 14, 18, 20, 24, 25, 26, 28, 29, 30, 34, 38, 39, 40, 41, 47, 48, 50, 51, 53, 65, 66, 67, 70, 71, 74, 75, 76, 77, 78, 79, 80, 81, 82, 83, 84, 85, 86, 89, 90, 91, 92, 93, 94, 95, 97, and 98. <br><br>Valid values for frequency range 2 are 257, 258, 259, 260, 261, and 262.<br><br>Get Function: RFmxNR\_GetBand<br>Set Function: RFmxNR\_SetBand|

# **RFMXNR\_ATTR\_SUBBLOCK\_ENDC\_NOMINAL\_SPACING\_ADJUSTMENT**

|**Data Type:**|float64|
| :- | :- |
|**Access:**|read/write|
|**Functions:**|RFmxNR\_SetAttributeF64<br>RFmxNR\_GetAttributeF64|
|**Description:**|Specifies the adjustment of the center frequency for adjacent E-UTRA and NR Channels in case of nominal spacing. The value is expressed in Hz.<br><br>Use 'subblock(n)' as the Selector String to configure or read this attribute.<br><br>The default value is 0.<br><br>Get Function: RFmxNR\_GetSubblockENDCNominalSpacingAdjustment<br>Set Function: RFmxNR\_SetSubblockENDCNominalSpacingAdjustment|

# **RFMXNR\_ATTR\_CHANNEL\_RASTER**

|**Data Type:**|float64|
| :- | :- |
|**Access:**|read/write|
|**Functions:**|RFmxNR\_SetAttributeF64<br>RFmxNR\_GetAttributeF64|
|**Description:**|Specifies the subblock channel raster which is used for computing nominal spacing between aggregated carriers as specified in section 5.4A.1 of 3GPP 38.101-1/2 specification and section 5.4.1.2 of 3GPP TS 38.104 specification. The value is expressed in Hz.<br><br>Use 'subblock(n)' as the Selector String to configure or read this attribute.<br><br>The default value is 15 kHz.<br><br>Valid values for frequency range 1 are 15 kHz and 100kHz.<br><br>Valid values for frequency range 2 is 60 kHz.<br><br>Get Function: RFmxNR\_GetChannelRaster<br>Set Function: RFmxNR\_SetChannelRaster|

# **RFMXNR\_ATTR\_COMPONENT\_CARRIER\_SPACING\_TYPE**

|**Data Type:**|int32|
| :- | :- |
|**Access:**|read/write|
|**Functions:**|RFmxNR\_SetAttributeI32<br>RFmxNR\_GetAttributeI32|
|**Description:**|Specifies the spacing between adjacent component carriers (CCs) within a subblock.<br><br>Use 'subblock(n)' as the Selector Strings to configure or read this attribute.<br><br>The default value is RFMXNR\_VAL\_COMPONENT\_CARRIER\_SPACING\_TYPE\_NOMINAL.<br><br>Get Function: RFmxNR\_GetComponentCarrierSpacingType<br>Set Function: RFmxNR\_SetComponentCarrierSpacingType|
|**Values:**||

|RFMXNR\_VAL\_COMPONENT\_CARRIER\_SPACING\_TYPE\_NOMINAL (0)|Calculates the frequency spacing between component carriers as defined in section 5.4A.1 in the 3GPP 38.101-1/2 specification and section 5.4.1.2 in the 3GPP TS 38.104 specification and sets the RFMXNR\_ATTR\_COMPONENT\_CARRIER\_FREQUENCY attribute. |
| :- | :- |
|RFMXNR\_VAL\_COMPONENT\_CARRIER\_SPACING\_TYPE\_USER (2)|The component carrier frequency that you configure in the RFMXNR\_ATTR\_COMPONENT\_CARRIER\_FREQUENCY attribute is used. |


# **RFMXNR\_ATTR\_COMPONENT\_CARRIER\_AT\_CENTER\_FREQUENCY**

|**Data Type:**|int32|
| :- | :- |
|**Access:**|read/write|
|**Functions:**|RFmxNR\_SetAttributeI32<br>RFmxNR\_GetAttributeI32|
|**Description:**|Specifies the index of the component carrier having its center at the user-configured center frequency. The measurement uses this attribute along with RFMXNR\_ATTR\_COMPONENT\_CARRIER\_SPACING\_TYPE attribute to calculate the value of the RFMXNR\_ATTR\_COMPONENT\_CARRIER\_FREQUENCY. This attribute is ignored if you set the RFMXNR\_ATTR\_COMPONENT\_CARRIER\_SPACING\_TYPE attribute to RFMXNR\_VAL\_COMPONENT\_CARRIER\_SPACING\_TYPE\_USER.<br><br>Use 'subblock(n)' as the Selector Strings to configure or read this attribute.<br><br>Valid values are -1, 0, 1 ... n - 1, inclusive, where n is the number of component carriers in the subblock. <br><br>The default value is -1. If the value is -1, the component carrier frequency values are calculated such that the center of the subcarrier(with maximum subcarrier spacing for a frequency range), which is closest to the center of the aggregated channel bandwidth, lies at the center frequency.<br><br>Get Function: RFmxNR\_GetComponentCarrierAtCenterFrequency<br>Set Function: RFmxNR\_SetComponentCarrierAtCenterFrequency|

# **RFMXNR\_ATTR\_RESULT\_FETCH\_TIMEOUT**

|**Data Type:**|float64|
| :- | :- |
|**Access:**|read/write|
|**Functions:**|RFmxNR\_SetAttributeF64<br>RFmxNR\_GetAttributeF64|
|**Description:**|Specifies the time to wait before results are available in the RFmxNR Attribute Node. This value is expressed in seconds.<br><br>Set this value to a time longer than expected for fetching the measurement. A value of -1 specifies that the RFmx Attribute Node waits until the measurement is complete.<br><br>The default value is 10.<br><br>Get Function: RFmxNR\_GetResultFetchTimeout<br>Set Function: RFmxNR\_SetResultFetchTimeout|

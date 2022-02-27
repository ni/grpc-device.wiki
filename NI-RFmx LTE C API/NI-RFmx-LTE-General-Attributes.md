# General Attributes
  - [**RFMXLTE\_ATTR\_SELECTED\_PORTS**](#RFMXLTE_ATTR_SELECTED_PORTS)
  - [**RFMXLTE\_ATTR\_CENTER\_FREQUENCY**](#RFMXLTE_ATTR_CENTER_FREQUENCY)
  - [**RFMXLTE\_ATTR\_REFERENCE\_LEVEL**](#RFMXLTE_ATTR_REFERENCE_LEVEL)
  - [**RFMXLTE\_ATTR\_EXTERNAL\_ATTENUATION**](#RFMXLTE_ATTR_EXTERNAL_ATTENUATION)
  - [**RFMXLTE\_ATTR\_REFERENCE\_LEVEL\_HEADROOM**](#RFMXLTE_ATTR_REFERENCE_LEVEL_HEADROOM)
  - [**RFMXLTE\_ATTR\_LINK\_DIRECTION**](#RFMXLTE_ATTR_LINK_DIRECTION)
  - [**RFMXLTE\_ATTR\_DUPLEX\_SCHEME**](#RFMXLTE_ATTR_DUPLEX_SCHEME)
  - [**RFMXLTE\_ATTR\_UPLINK\_DOWNLINK\_CONFIGURATION**](#RFMXLTE_ATTR_UPLINK_DOWNLINK_CONFIGURATION)
  - [**RFMXLTE\_ATTR\_ENODEB\_CATEGORY**](#RFMXLTE_ATTR_ENODEB_CATEGORY)
  - [**RFMXLTE\_ATTR\_SPECIAL\_SUBFRAME\_CONFIGURATION**](#RFMXLTE_ATTR_SPECIAL_SUBFRAME_CONFIGURATION)
  - [**RFMXLTE\_ATTR\_NUMBER\_OF\_DUT\_ANTENNAS**](#RFMXLTE_ATTR_NUMBER_OF_DUT_ANTENNAS)
  - [**RFMXLTE\_ATTR\_TRANSMIT\_ANTENNA\_TO\_ANALYZE**](#RFMXLTE_ATTR_TRANSMIT_ANTENNA_TO_ANALYZE)
  - [**RFMXLTE\_ATTR\_NUMBER\_OF\_SUBBLOCKS**](#RFMXLTE_ATTR_NUMBER_OF_SUBBLOCKS)
  - [**RFMXLTE\_ATTR\_SUBBLOCK\_FREQUENCY\_DEFINITION**](#RFMXLTE_ATTR_SUBBLOCK_FREQUENCY_DEFINITION)
  - [**RFMXLTE\_ATTR\_BAND**](#RFMXLTE_ATTR_BAND)
  - [**RFMXLTE\_ATTR\_COMPONENT\_CARRIER\_SPACING\_TYPE**](#RFMXLTE_ATTR_COMPONENT_CARRIER_SPACING_TYPE)
  - [**RFMXLTE\_ATTR\_COMPONENT\_CARRIER\_AT\_CENTER\_FREQUENCY**](#RFMXLTE_ATTR_COMPONENT_CARRIER_AT_CENTER_FREQUENCY)
  - [**RFMXLTE\_ATTR\_RESULT\_FETCH\_TIMEOUT**](#RFMXLTE_ATTR_RESULT_FETCH_TIMEOUT)
# **RFMXLTE\_ATTR\_SELECTED\_PORTS**

|**Data Type:**|char []|
| :- | :- |
|**Access:**|read/write|
|**Functions:**|RFmxLTE\_SetAttributeString<br>RFmxLTE\_GetAttributeString|
|**Description:**|Specifies the instrument port to be configured to acquire a signal. Use RFmxInstr\_GetAvailablePorts function to get the valid port names.<br><br>You do not need to use a selector string to configure or read this attribute for the default signal instance. Refer to the Selector Strings topic for information about the string syntax for named signals.<br><br><br><br>Valid values: <br><br>PXIe-5830: if0, if1 <br><br>Other devices: (empty string) <br><br>PXIe-5831/5832: if0, if1, rf<0-1>/port, where 0-1 indicates one (0) or two (1) mmRH-5582 connections and x is the port number on the mmRH-5582 front panel <br><br><br><br>Default values: <br><br>PXIe-5830: if1 <br><br>Other devices: (empty string) <br><br><br>Get Function: RFmxLTE\_GetSelectedPorts<br>Set Function: RFmxLTE\_SetSelectedPorts |

# **RFMXLTE\_ATTR\_CENTER\_FREQUENCY**

|**Data Type:**|float64|
| :- | :- |
|**Access:**|read/write|
|**Functions:**|RFmxLTE\_SetAttributeF64<br>RFmxLTE\_GetAttributeF64|
|**Description:**|For a single carrier, this attribute specifies the center frequency of the acquired RF signal.<br><br>For intra-band carrier aggregation, this attribute specifies the reference frequency of the subblock. Depending on the RFMXLTE\_ATTR\_SUBBLOCK\_FREQUENCY\_DEFINITION attribute, the center frequency can either be an absolute frequency or relative to the absolute frequency of the center frequency of the first subblock. All component carrier frequencies within the subblock are defined with respect to this frequency. This value is expressed in Hz.<br><br>Use 'subblock(n)' as the selector string to configure or read this attribute.<br><br>Refer to the Center Frequency topic for more information.<br><br>The default value of this attribute is hardware dependent.<br><br>Get Function: RFmxLTE\_GetCenterFrequency<br>Set Function: RFmxLTE\_SetCenterFrequency|

# **RFMXLTE\_ATTR\_REFERENCE\_LEVEL**

|**Data Type:**|float64|
| :- | :- |
|**Access:**|read/write|
|**Functions:**|RFmxLTE\_SetAttributeF64<br>RFmxLTE\_GetAttributeF64|
|**Description:**|Specifies the reference level which represents the maximum expected power of the RF input signal. This value is configured in dBm for RF devices and as Vpk-pk for baseband devices.<br><br>You do not need to use a selector string to configure or read this attribute for the default signal instance. Refer to the Selector Strings topic for information about the string syntax for named signals.<br><br>The default value of this attribute is hardware dependent.<br><br>Get Function: RFmxLTE\_GetReferenceLevel<br>Set Function: RFmxLTE\_SetReferenceLevel|

# **RFMXLTE\_ATTR\_EXTERNAL\_ATTENUATION**

|**Data Type:**|float64|
| :- | :- |
|**Access:**|read/write|
|**Functions:**|RFmxLTE\_SetAttributeF64<br>RFmxLTE\_GetAttributeF64|
|**Description:**|Specifies the attenuation of a switch or cable connected to the RF IN connector of the signal analyzer. This value is expressed in dB. Refer to the RF Attenuation and Signal Levels topic for your device in the NI RF Vector Signal Analyzers Help for more information about attenuation.<br><br>You do not need to use a selector string to configure or read this attribute for the default signal instance. Refer to the Selector Strings topic for information about the string syntax for named signals.<br><br>The default value is 0.<br><br>Get Function: RFmxLTE\_GetExternalAttenuation<br>Set Function: RFmxLTE\_SetExternalAttenuation|

# **RFMXLTE\_ATTR\_REFERENCE\_LEVEL\_HEADROOM**

|**Data Type:**|float64|
| :- | :- |
|**Access:**|read/write|
|**Functions:**|RFmxLTE\_SetAttributeF64<br>RFmxLTE\_GetAttributeF64|
|**Description:**|Specifies the margin RFmx adds to the RFMXLTE\_ATTR\_REFERENCE\_LEVEL attribute. The margin avoids clipping and overflow warnings if the input signal exceeds the configured reference level.<br><br>RFmx configures the input gain to avoid clipping and associated overflow warnings provided the instantaneous power of the input signal remains within the RFMXLTE\_ATTR\_REFERENCE\_LEVEL plus the RFMXLTE\_ATTR\_REFERENCE\_LEVEL\_HEADROOM. If you know the input power of the signal precisely or previously included the margin in the RFMXLTE\_ATTR\_REFERENCE\_LEVEL, you could improve the signal-to-noise ratio by reducing the RFMXLTE\_ATTR\_REFERENCE\_LEVEL\_HEADROOM. <br><br>You do not need to use a selector string to configure or read this attribute for the default signal instance. Refer to the Selector Strings topic for information about the string syntax for named signals.<br><br>Supported devices: PXIe-5668, PXIe-5830/5831/5832/5840/5841.<br><br>Default values:<br><br>PXIe-5668: 6 dB <br><br>PXIe-5830/5831/5832/5841: 1 dB <br><br>PXIe-5840: 0 dB <br><br><br>Get Function: RFmxLTE\_GetReferenceLevelHeadroom<br>Set Function: RFmxLTE\_SetReferenceLevelHeadroom|

# **RFMXLTE\_ATTR\_LINK\_DIRECTION**

|**Data Type:**|int32|
| :- | :- |
|**Access:**|read/write|
|**Functions:**|RFmxLTE\_SetAttributeI32<br>RFmxLTE\_GetAttributeI32|
|**Description:**|Specifies the link direction of the received signal.<br><br>You do not need to use a selector string to configure or read this attribute for the default signal instance. Refer to the Selector Strings topic for information about the string syntax for named signals.<br><br>The default value is RFMXLTE\_VAL\_LINK\_DIRECTION\_UPLINK.<br><br>Get Function: RFmxLTE\_GetLinkDirection<br>Set Function: RFmxLTE\_SetLinkDirection|
|**Values:**||

|RFMXLTE\_VAL\_LINK\_DIRECTION\_DOWNLINK (0)|The measurement uses 3GPP LTE downlink specification to measure the received signal. |
| :- | :- |
|RFMXLTE\_VAL\_LINK\_DIRECTION\_UPLINK (1)|The measurement uses 3GPP LTE uplink specification to measure the received signal. |
|RFMXLTE\_VAL\_LINK\_DIRECTION\_SIDELINK (2)|The measurement uses 3GPP LTE sidelink specifications to measure the received signal. |

|||
| :- | :- |

# **RFMXLTE\_ATTR\_DUPLEX\_SCHEME**

|**Data Type:**|int32|
| :- | :- |
|**Access:**|read/write|
|**Functions:**|RFmxLTE\_SetAttributeI32<br>RFmxLTE\_GetAttributeI32|
|**Description:**|Specifies the duplexing technique of the signal being measured.<br><br>You do not need to use a selector string to configure or read this attribute for the default signal instance. Refer to the Selector Strings topic for information about the string syntax for named signals.<br><br>The default value is RFMXLTE\_VAL\_DUPLEX\_SCHEME\_FDD.<br><br>Get Function: RFmxLTE\_GetDuplexScheme<br>Set Function: RFmxLTE\_SetDuplexScheme|
|**Values:**||

|RFMXLTE\_VAL\_DUPLEX\_SCHEME\_FDD (0)|Specifies that the duplexing technique is frequency-division duplexing. |
| :- | :- |
|RFMXLTE\_VAL\_DUPLEX\_SCHEME\_TDD (1)|Specifies that the duplexing technique is time-division duplexing. |
|RFMXLTE\_VAL\_DUPLEX\_SCHEME\_LAA (2)|Specifies that the duplexing technique is license assisted access. |

|||
| :- | :- |

# **RFMXLTE\_ATTR\_UPLINK\_DOWNLINK\_CONFIGURATION**

|**Data Type:**|int32|
| :- | :- |
|**Access:**|read/write|
|**Functions:**|RFmxLTE\_SetAttributeI32<br>RFmxLTE\_GetAttributeI32|
|**Description:**|Specifies the configuration of the LTE frame structure in the time division duplex (TDD) mode. Refer to table 4.2-2 of the 3GPP TS 36.211 specification to configure the LTE frame.<br><br>You do not need to use a selector string to configure or read this attribute for the default signal instance. Refer to the Selector Strings topic for information about the string syntax for named signals.<br><br>The default value is RFMXLTE\_VAL\_UPLINK\_DOWNLINK\_CONFIGURATION\_0.<br><br>Get Function: RFmxLTE\_GetUplinkDownlinkConfiguration<br>Set Function: RFmxLTE\_SetUplinkDownlinkConfiguration|
|**Values:**||

|RFMXLTE\_VAL\_UPLINK\_DOWNLINK\_CONFIGURATION\_0 (0)|The configuration of the LTE frame structure in the TDD duplex mode is 0. |
| :- | :- |
|RFMXLTE\_VAL\_UPLINK\_DOWNLINK\_CONFIGURATION\_1 (1)|The configuration of the LTE frame structure in the TDD duplex mode is 1. |
|RFMXLTE\_VAL\_UPLINK\_DOWNLINK\_CONFIGURATION\_2 (2)|The configuration of the LTE frame structure in the TDD duplex mode is 2. |
|RFMXLTE\_VAL\_UPLINK\_DOWNLINK\_CONFIGURATION\_3 (3)|The configuration of the LTE frame structure in the TDD duplex mode is 3. |
|RFMXLTE\_VAL\_UPLINK\_DOWNLINK\_CONFIGURATION\_4 (4)|The configuration of the LTE frame structure in the TDD duplex mode is 4. |
|RFMXLTE\_VAL\_UPLINK\_DOWNLINK\_CONFIGURATION\_5 (5)|The configuration of the LTE frame structure in the TDD duplex mode is 5. |
|RFMXLTE\_VAL\_UPLINK\_DOWNLINK\_CONFIGURATION\_6 (6)|The configuration of the LTE frame structure in the TDD duplex mode is 6. |

|||
| :- | :- |

# **RFMXLTE\_ATTR\_ENODEB\_CATEGORY**

|**Data Type:**|int32|
| :- | :- |
|**Access:**|read/write|
|**Functions:**|RFmxLTE\_SetAttributeI32<br>RFmxLTE\_GetAttributeI32|
|**Description:**|Specifies the downlink eNodeB (Base station) category. Refer to the 3GPP 36.141 specification for more details.<br><br>You do not need to use a selector string to configure or read this attribute for the default signal instance. Refer to the Selector Strings topic for information about the string syntax for named signals.<br><br>The default value is Wide Area Base Station - Category A.<br><br>Get Function: RFmxLTE\_GeteNodeBCategory<br>Set Function: RFmxLTE\_SeteNodeBCategory|
|**Values:**||

|RFMXLTE\_VAL\_ENODEB\_WIDE\_AREA\_BASE\_STATION\_CATEGORY\_A (0)|Specifies eNodeB is Wide Area Base Station - Category A. |
| :- | :- |
|RFMXLTE\_VAL\_ENODEB\_WIDE\_AREA\_BASE\_STATION\_CATEGORY\_B\_OPTION1 (1)|Specifies eNodeB is Wide Area Base Station - Category B Option1. |
|RFMXLTE\_VAL\_ENODEB\_WIDE\_AREA\_BASE\_STATION\_CATEGORY\_B\_OPTION2 (2)|Specifies eNodeB is Wide Area Base Station - Category B Option2. |
|RFMXLTE\_VAL\_ENODEB\_LOCAL\_AREA\_BASE\_STATION (3)|Specifies eNodeB is Local Area Base Station. |
|RFMXLTE\_VAL\_ENODEB\_HOME\_BASE\_STATION (4)|Specifies eNodeB is Home Base Station. |
|RFMXLTE\_VAL\_ENODEB\_MEDIUM\_RANGE\_BASE\_STATION (5)|Specifies eNodeB is Medium Range Base Station. |

|||
| :- | :- |

# **RFMXLTE\_ATTR\_SPECIAL\_SUBFRAME\_CONFIGURATION**

|**Data Type:**|int32|
| :- | :- |
|**Access:**|read/write|
|**Functions:**|RFmxLTE\_SetAttributeI32<br>RFmxLTE\_GetAttributeI32|
|**Description:**|Specifies the special subframe configuration index. It defines the length of DwPTS, GP, and UpPTS for TDD transmission as defined in the section 4.2 of 3GPP 36.211 specification.<br><br>You do not need to use a selector string to configure or read this attribute for the default signal instance. Refer to the Selector Strings topic for information about the string syntax for named signals.<br><br>The default value is 0. Valid values are 0 to 9, inclusive.<br><br>Get Function: RFmxLTE\_GetSpecialSubframeConfiguration<br>Set Function: RFmxLTE\_SetSpecialSubframeConfiguration|

# **RFMXLTE\_ATTR\_NUMBER\_OF\_DUT\_ANTENNAS**

|**Data Type:**|int32|
| :- | :- |
|**Access:**|read/write|
|**Functions:**|RFmxLTE\_SetAttributeI32<br>RFmxLTE\_GetAttributeI32|
|**Description:**|Specifies the number of physical antennas available at the DUT for transmission in a MIMO setup.<br><br>You do not need to use a selector string to configure or read this attribute for the default signal instance. Refer to the Selector Strings topic for information about the string syntax for named signals.<br><br>The default value is 1. Valid values are 1, 2, and 4.<br><br>Get Function: RFmxLTE\_GetNumberOfDUTAntennas<br>Set Function: RFmxLTE\_SetNumberOfDUTAntennas|

# **RFMXLTE\_ATTR\_TRANSMIT\_ANTENNA\_TO\_ANALYZE**

|**Data Type:**|int32|
| :- | :- |
|**Access:**|read/write|
|**Functions:**|RFmxLTE\_SetAttributeI32<br>RFmxLTE\_GetAttributeI32|
|**Description:**|Specifies the physical antenna connected to the analyzer.<br><br>You do not need to use a selector string to configure or read this attribute for the default signal instance. Refer to the Selector Strings topic for information about the string syntax for named signals.<br><br>The default value is 0. Valid values are from 0 to N-1, where N is the number of DUT antennas.<br><br>Get Function: RFmxLTE\_GetTransmitAntennaToAnalyze<br>Set Function: RFmxLTE\_SetTransmitAntennaToAnalyze|

# **RFMXLTE\_ATTR\_NUMBER\_OF\_SUBBLOCKS**

|**Data Type:**|int32|
| :- | :- |
|**Access:**|read/write|
|**Functions:**|RFmxLTE\_SetAttributeI32<br>RFmxLTE\_GetAttributeI32|
|**Description:**|Specifies the number of subblocks that are configured in intra-band noncontiguous carrier aggregation.<br><br>You do not need to use a selector string to configure or read this attribute for the default signal instance. Refer to the Selector Strings topic for information about the string syntax for named signals.<br><br>The default value is 1. Set this attribute to 1 for single carrier and intra-band contiguous carrier aggregation.<br><br>Get Function: RFmxLTE\_GetNumberOfSubblocks<br>Set Function: RFmxLTE\_SetNumberOfSubblocks|

# **RFMXLTE\_ATTR\_SUBBLOCK\_FREQUENCY\_DEFINITION**

|**Data Type:**|int32|
| :- | :- |
|**Access:**|read/write|
|**Functions:**|RFmxLTE\_SetAttributeI32<br>RFmxLTE\_GetAttributeI32|
|**Description:**|Specifies if the subblock center frequency definition is an absolute frequency or relative to the absolute frequency of the first subblock. This attribute is ignored for the first subblock and is considered to be absolute by the measurement. Refer to the Center Frequency topic for more information.<br><br>Use 'subblock(n)' as the selector string to configure or read this attribute.<br><br>The default value is RFMXLTE\_VAL\_SUBBLOCK\_FREQUENCY\_DEFINITION\_RELATIVE.<br><br>Get Function: RFmxLTE\_GetSubblockFrequencyDefinition<br>Set Function: RFmxLTE\_SetSubblockFrequencyDefinition|
|**Values:**||

|RFMXLTE\_VAL\_SUBBLOCK\_FREQUENCY\_DEFINITION\_RELATIVE (0)|Subblock center frequency is relative to the center frequency of the first subblock. |
| :- | :- |
|RFMXLTE\_VAL\_SUBBLOCK\_FREQUENCY\_DEFINITION\_ABSOLUTE (1)|Subblock center frequency is an absolute frequency. |

|||
| :- | :- |

# **RFMXLTE\_ATTR\_BAND**

|**Data Type:**|int32|
| :- | :- |
|**Access:**|read/write|
|**Functions:**|RFmxLTE\_SetAttributeI32<br>RFmxLTE\_GetAttributeI32|
|**Description:**|Specifies the evolved universal terrestrial radio access (E-UTRA) operating frequency band of a subblock, as defined in section 5.2 of the 3GPP TS 36.521 specification.<br><br>Use 'subblock(n)' as the selector string to configure or read this attribute.<br><br>The default value is 1. Valid values are from 1 to 255, inclusive.<br><br>Get Function: RFmxLTE\_GetBand<br>Set Function: RFmxLTE\_SetBand|

# **RFMXLTE\_ATTR\_COMPONENT\_CARRIER\_SPACING\_TYPE**

|**Data Type:**|int32|
| :- | :- |
|**Access:**|read/write|
|**Functions:**|RFmxLTE\_SetAttributeI32<br>RFmxLTE\_GetAttributeI32|
|**Description:**|Specifies the spacing between two adjacent component carriers within a subblock.<br><br>Refer to the Channel Spacing and Carrier Frequency Offset Definition and Reference Frequency topics for more information about component carrier spacing. <br><br>Use 'subblock(n)' as the selector string to configure or read this attribute.<br><br>The default value is RFMXLTE\_VAL\_COMPONENT\_CARRIER\_SPACING\_TYPE\_NOMINAL.<br><br>Get Function: RFmxLTE\_GetComponentCarrierSpacingType<br>Set Function: RFmxLTE\_SetComponentCarrierSpacingType|
|**Values:**||

|RFMXLTE\_VAL\_COMPONENT\_CARRIER\_SPACING\_TYPE\_NOMINAL (0)|Calculates the frequency spacing between component carriers, as defined in section 5.4.1A in the 3GPP TS 36.521 specification, and sets the RFMXLTE\_ATTR\_COMPONENT\_CARRIER\_FREQUENCY attribute. |
| :- | :- |
|RFMXLTE\_VAL\_COMPONENT\_CARRIER\_SPACING\_TYPE\_MINIMUM (1)|Calculates the frequency spacing between component carriers, as defined in section 5.4.1A of the 3GPP TS 36.521 specification, and sets the RFMXLTE\_ATTR\_COMPONENT\_CARRIER\_FREQUENCY attribute. |
|RFMXLTE\_VAL\_COMPONENT\_CARRIER\_SPACING\_TYPE\_USER (2)|The CC frequency that you configure in the RFMXLTE\_ATTR\_COMPONENT\_CARRIER\_FREQUENCY attribute is used. |

|||
| :- | :- |

# **RFMXLTE\_ATTR\_COMPONENT\_CARRIER\_AT\_CENTER\_FREQUENCY**

|**Data Type:**|int32|
| :- | :- |
|**Access:**|read/write|
|**Functions:**|RFmxLTE\_SetAttributeI32<br>RFmxLTE\_GetAttributeI32|
|**Description:**|Specifies the index of the component carrier having its center at the user-configured center frequency. RFmxLTE uses this attribute along with RFMXLTE\_ATTR\_COMPONENT\_CARRIER\_SPACING\_TYPE attribute to calculate the value of the RFMXLTE\_ATTR\_COMPONENT\_CARRIER\_FREQUENCY.<br><br>Refer to the Carrier Frequency Offset Definition and Reference Frequency topic for more information about component carrier frequency.<br><br>Use 'subblock(n)' as the selector string to configure or read this attribute.<br><br>Valid values are -1, 0, 1 ... n - 1, inclusive, where n is the number of component carriers in the subblock. <br><br>The default value is -1. If the value is -1, the component carrier frequency values are calculated such that the center of aggregated carriers (subblock) lies at the Center Frequency. This attribute is ignored if you set the RFMXLTE\_ATTR\_COMPONENT\_CARRIER\_SPACING\_TYPE attribute to User.<br><br>Get Function: RFmxLTE\_GetComponentCarrierAtCenterFrequency<br>Set Function: RFmxLTE\_SetComponentCarrierAtCenterFrequency|

# **RFMXLTE\_ATTR\_RESULT\_FETCH\_TIMEOUT**

|**Data Type:**|float64|
| :- | :- |
|**Access:**|read/write|
|**Functions:**|RFmxLTE\_SetAttributeF64<br>RFmxLTE\_GetAttributeF64|
|**Description:**|Specifies the time to wait before results are available. This value is expressed in seconds.<br><br>Set this value to a time longer than expected for fetching the measurement. A value of -1 specifies that the RFmx waits until the measurement is complete.<br><br>You do not need to use a selector string to configure or read this attribute for the default signal instance. Refer to the Selector Strings topic for information about the string syntax for named signals.<br><br>The default value is 10.<br><br>Get Function: RFmxLTE\_GetResultFetchTimeout<br>Set Function: RFmxLTE\_SetResultFetchTimeout|


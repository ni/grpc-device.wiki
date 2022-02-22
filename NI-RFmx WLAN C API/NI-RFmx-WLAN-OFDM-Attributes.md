# OFDM Attributes
  - [**RFMXWLAN\_ATTR\_CHANNEL\_BANDWIDTH**](#RFMXWLAN_ATTR_CHANNEL_BANDWIDTH)
  - [**RFMXWLAN\_ATTR\_NUMBER\_OF\_FREQUENCY\_SEGMENTS**](#RFMXWLAN_ATTR_NUMBER_OF_FREQUENCY_SEGMENTS)
  - [**RFMXWLAN\_ATTR\_NUMBER\_OF\_RECEIVE\_CHAINS**](#RFMXWLAN_ATTR_NUMBER_OF_RECEIVE_CHAINS)
  - [**RFMXWLAN\_ATTR\_OFDM\_FREQUENCY\_SEGMENT\_INDEX**](#RFMXWLAN_ATTR_OFDM_FREQUENCY_SEGMENT_INDEX)
  - [**RFMXWLAN\_ATTR\_OFDM\_TRANSMIT\_POWER\_CLASS**](#RFMXWLAN_ATTR_OFDM_TRANSMIT_POWER_CLASS)
  - [**RFMXWLAN\_ATTR\_OFDM\_FREQUENCY\_BAND**](#RFMXWLAN_ATTR_OFDM_FREQUENCY_BAND)
  - [**Advanced**](#ofdm-advanced-attributes)
    - [**RFMXWLAN\_ATTR\_OFDM\_AUTO\_PPDU\_TYPE\_DETECTION\_ENABLED**](#RFMXWLAN_ATTR_OFDM_AUTO_PPDU_TYPE_DETECTION_ENABLED)
    - [**RFMXWLAN\_ATTR\_OFDM\_PPDU\_TYPE**](#RFMXWLAN_ATTR_OFDM_PPDU_TYPE)
    - [**RFMXWLAN\_ATTR\_OFDM\_HEADER\_DECODING\_ENABLED**](#RFMXWLAN_ATTR_OFDM_HEADER_DECODING_ENABLED)
    - [**RFMXWLAN\_ATTR\_OFDM\_NUMBER\_OF\_USERS**](#RFMXWLAN_ATTR_OFDM_NUMBER_OF_USERS)
    - [**RFMXWLAN\_ATTR\_OFDM\_MCS\_INDEX**](#RFMXWLAN_ATTR_OFDM_MCS_INDEX)
    - [**RFMXWLAN\_ATTR\_OFDM\_FEC\_CODING\_TYPE**](#RFMXWLAN_ATTR_OFDM_FEC_CODING_TYPE)
    - [**RFMXWLAN\_ATTR\_OFDM\_RU\_SIZE**](#RFMXWLAN_ATTR_OFDM_RU_SIZE)
    - [**RFMXWLAN\_ATTR\_OFDM\_RU\_OFFSET\_MRU\_INDEX**](#RFMXWLAN_ATTR_OFDM_RU_OFFSET_MRU_INDEX)
    - [**RFMXWLAN\_ATTR\_OFDM\_GUARD\_INTERVAL\_TYPE**](#RFMXWLAN_ATTR_OFDM_GUARD_INTERVAL_TYPE)
    - [**RFMXWLAN\_ATTR\_OFDM\_LTF\_SIZE**](#RFMXWLAN_ATTR_OFDM_LTF_SIZE)
    - [**RFMXWLAN\_ATTR\_OFDM\_PRE\_FEC\_PADDING\_FACTOR**](#RFMXWLAN_ATTR_OFDM_PRE_FEC_PADDING_FACTOR)
    - [**RFMXWLAN\_ATTR\_OFDM\_LDPC\_EXTRA\_SYMBOL\_SEGMENT**](#RFMXWLAN_ATTR_OFDM_LDPC_EXTRA_SYMBOL_SEGMENT)
    - [**RFMXWLAN\_ATTR\_OFDM\_PE\_DISAMBIGUITY**](#RFMXWLAN_ATTR_OFDM_PE_DISAMBIGUITY)
    - [**RFMXWLAN\_ATTR\_OFDM\_STBC\_ENABLED**](#RFMXWLAN_ATTR_OFDM_STBC_ENABLED)
    - [**RFMXWLAN\_ATTR\_OFDM\_NUMBER\_OF\_SPACE\_TIME\_STREAMS**](#RFMXWLAN_ATTR_OFDM_NUMBER_OF_SPACE_TIME_STREAMS)
    - [**RFMXWLAN\_ATTR\_OFDM\_SPACE\_TIME\_STREAM\_OFFSET**](#RFMXWLAN_ATTR_OFDM_SPACE_TIME_STREAM_OFFSET)
    - [**RFMXWLAN\_ATTR\_OFDM\_NUMBER\_OF\_HE\_SIG\_B\_SYMBOLS**](#RFMXWLAN_ATTR_OFDM_NUMBER_OF_HE_SIG_B_SYMBOLS)
    - [**RFMXWLAN\_ATTR\_OFDM\_DCM\_ENABLED**](#RFMXWLAN_ATTR_OFDM_DCM_ENABLED)
    - [**RFMXWLAN\_ATTR\_OFDM\_NUMBER\_OF\_LTF\_SYMBOLS**](#RFMXWLAN_ATTR_OFDM_NUMBER_OF_LTF_SYMBOLS)
    - [**RFMXWLAN\_ATTR\_OFDM\_MU\_MIMO\_LTF\_MODE\_ENABLED**](#RFMXWLAN_ATTR_OFDM_MU_MIMO_LTF_MODE_ENABLED)
    - [**Preamble Puncturing**](#preamble-puncturing)
      - [**RFMXWLAN\_ATTR\_OFDM\_PREAMBLE\_PUNCTURING\_ENABLED**](#RFMXWLAN_ATTR_OFDM_PREAMBLE_PUNCTURING_ENABLED)
      - [**RFMXWLAN\_ATTR\_OFDM\_PREAMBLE\_PUNCTURING\_BITMAP**](#RFMXWLAN_ATTR_OFDM_PREAMBLE_PUNCTURING_BITMAP)
    - [**RFMXWLAN\_ATTR\_OFDM\_PHASE\_ROTATION\_COEFFICIENT\_1**](#RFMXWLAN_ATTR_OFDM_PHASE_ROTATION_COEFFICIENT_1)
    - [**RFMXWLAN\_ATTR\_OFDM\_PHASE\_ROTATION\_COEFFICIENT\_2**](#RFMXWLAN_ATTR_OFDM_PHASE_ROTATION_COEFFICIENT_2)
    - [**RFMXWLAN\_ATTR\_OFDM\_PHASE\_ROTATION\_COEFFICIENT\_3**](#RFMXWLAN_ATTR_OFDM_PHASE_ROTATION_COEFFICIENT_3)
# **RFMXWLAN\_ATTR\_CHANNEL\_BANDWIDTH**

|**Data Type:**|float64|
| :- | :- |
|**Access:**|read/write|
|**Functions:**|RFmxWLAN\_SetAttributeF64<br>RFmxWLAN\_GetAttributeF64|
|**Description:**|Specifies the channel spacing as defined under section 3.1 of IEEE Standard 802.11â€“2016 (pp. 130). This value is specified in Hz.<br><br>You do not need to use a selector string to configure or read this attribute for the default signal instance. Refer to the Selector Strings topic for information about the string syntax for named signals.<br><br>The default value is 20M.<br><br>Get Function: RFmxWLAN\_GetChannelBandwidth<br>Set Function: RFmxWLAN\_SetChannelBandwidth|

# **RFMXWLAN\_ATTR\_NUMBER\_OF\_FREQUENCY\_SEGMENTS**

|**Data Type:**|int32|
| :- | :- |
|**Access:**|read/write|
|**Functions:**|RFmxWLAN\_SetAttributeI32<br>RFmxWLAN\_GetAttributeI32|
|**Description:**|Specifies the number of frequency segments for 802.11ac and 802.11ax signals.<br><br>You do not need to use a selector string to configure or read this attribute for the default signal instance. Refer to the Selector Strings topic for information about the string syntax for named signals.<br><br>The default value is 1. <br><br>Valid values are 1 and 2.<br><br>Get Function: RFmxWLAN\_GetNumberOfFrequencySegments<br>Set Function: RFmxWLAN\_SetNumberOfFrequencySegments|

# **RFMXWLAN\_ATTR\_NUMBER\_OF\_RECEIVE\_CHAINS**

|**Data Type:**|int32|
| :- | :- |
|**Access:**|read/write|
|**Functions:**|RFmxWLAN\_SetAttributeI32<br>RFmxWLAN\_GetAttributeI32|
|**Description:**|Specifies the number of receive chains for OFDM standards.<br><br>You do not need to use a selector string to configure or read this attribute for the default signal instance. Refer to the Selector Strings topic for information about the string syntax for named signals.<br><br>The default value is 1. <br><br>The valid values are as follows. StandardNumber of Receive Chains802.11a/g, 802.11j, 802.11p1802.11n1â€“4802.11ac, 802.11ax, 802.11be1â€“8<br><br>Get Function: RFmxWLAN\_GetNumberOfReceiveChains<br>Set Function: RFmxWLAN\_SetNumberOfReceiveChains|

# **RFMXWLAN\_ATTR\_OFDM\_FREQUENCY\_SEGMENT\_INDEX**

|**Data Type:**|int32|
| :- | :- |
|**Access:**|read/write|
|**Functions:**|RFmxWLAN\_SetAttributeI32<br>RFmxWLAN\_GetAttributeI32|
|**Description:**|Specifies the frequency segment index to be analyzed in an 80+80 MHz 802.11ax signal. You must set this attribute to either of the valid values when you want to analyze one of the two segments.<br><br>You do not need to use a selector string to configure or read this attribute for the default signal instance. Refer to the Selector Strings topic for information about the string syntax for named signals.<br><br>The default value is 0. <br><br>The valid values are 0 and 1.<br><br>Get Function: RFmxWLAN\_GetOFDMFrequencySegmentIndex<br>Set Function: RFmxWLAN\_SetOFDMFrequencySegmentIndex|

# **RFMXWLAN\_ATTR\_OFDM\_TRANSMIT\_POWER\_CLASS**

|**Data Type:**|int32|
| :- | :- |
|**Access:**|read/write|
|**Functions:**|RFmxWLAN\_SetAttributeI32<br>RFmxWLAN\_GetAttributeI32|
|**Description:**|Specifies the STA transmit power classification as defined in annexture D.2.2 of IEEE RFMXWLAN\_ATTR\_STANDARD 802.11â€“2016, if you set the RFMXWLAN\_ATTR\_STANDARD attribute to RFMXWLAN\_VAL\_STANDARD\_802\_11\_P.<br><br>If you set the RFMXWLAN\_ATTR\_SEM\_MASK\_TYPE attribute to RFMXWLAN\_VAL\_SEM\_MASK\_TYPE\_STANDARD, the value of this attribute computes mask limits for the SEM measurement.<br><br>You do not need to use a selector string to configure or read this attribute for the default signal instance. Refer to the Selector Strings topic for information about the string syntax for named signals.<br><br>The default value is RFMXWLAN\_VAL\_OFDM\_TRANSMIT\_POWER\_CLASS\_A.<br><br>Get Function: RFmxWLAN\_GetOFDMTransmitPowerClass<br>Set Function: RFmxWLAN\_SetOFDMTransmitPowerClass|
|**Values:**||

|RFMXWLAN\_VAL\_OFDM\_TRANSMIT\_POWER\_CLASS\_A (0)|Maximum STA Transmit Power is 1 mW. |
| :- | :- |
|RFMXWLAN\_VAL\_OFDM\_TRANSMIT\_POWER\_CLASS\_B (1)|Maximum STA Transmit Power is 10 mW. |
|RFMXWLAN\_VAL\_OFDM\_TRANSMIT\_POWER\_CLASS\_C (2)|Maximum STA Transmit Power is 100 mW. |
|RFMXWLAN\_VAL\_OFDM\_TRANSMIT\_POWER\_CLASS\_D (3)|Maximum STA Transmit Power is 760 mW. |

| :- | :- |

# **RFMXWLAN\_ATTR\_OFDM\_FREQUENCY\_BAND**

|**Data Type:**|int32|
| :- | :- |
|**Access:**|read/write|
|**Functions:**|RFmxWLAN\_SetAttributeI32<br>RFmxWLAN\_GetAttributeI32|
|**Description:**|Specifies the ISM frequency band. The SEM measurement uses this information to select an appropriate mask as defined in IEEE Standard 802.11n â€“ 2009 and IEEE Standard P802.11be/D1.3.<br><br>You do not need to use a selector string to configure or read this attribute for the default signal instance. Refer to the Selector Strings topic for information about the string syntax for named signals.<br><br>The default value is RFMXWLAN\_VAL\_OFDM\_FREQUENCY\_BAND\_2\_4GHZ.4 GHz.<br><br>Get Function: RFmxWLAN\_GetOFDMFrequencyBand<br>Set Function: RFmxWLAN\_SetOFDMFrequencyBand|
|**Values:**||

|RFMXWLAN\_VAL\_OFDM\_FREQUENCY\_BAND\_2\_4GHZ (0)|Corresponds to the ISM band ranging from 2.4 GHz to 2.5 GHz. |
| :- | :- |
|RFMXWLAN\_VAL\_OFDM\_FREQUENCY\_BAND\_5GHZ (1)|Corresponds to the 5 GHz band. |

| :- | :- |

# OFDM Advanced Attributes

# **RFMXWLAN\_ATTR\_OFDM\_AUTO\_PPDU\_TYPE\_DETECTION\_ENABLED**

|**Data Type:**|int32|
| :- | :- |
|**Access:**|read/write|
|**Functions:**|RFmxWLAN\_SetAttributeI32<br>RFmxWLAN\_GetAttributeI32|
|**Description:**|Specifies whether to enable auto detection of the PPDU type when performing the OFDMModAcc measurement.<br><br>You do not need to use a selector string to configure or read this attribute for the default signal instance. Refer to the Selector Strings topic for information about the string syntax for named signals.<br><br>The default value is RFMXWLAN\_VAL\_OFDM\_AUTO\_PPDU\_TYPE\_DETECTION\_ENABLED\_TRUE.<br><br>Get Function: RFmxWLAN\_GetOFDMAutoPPDUTypeDetectionEnabled<br>Set Function: RFmxWLAN\_SetOFDMAutoPPDUTypeDetectionEnabled|
|**Values:**||

|RFMXWLAN\_VAL\_OFDM\_AUTO\_PPDU\_TYPE\_DETECTION\_ENABLED\_FALSE (0)|Auto detection of the PPDU type is disabled. |
| :- | :- |
|RFMXWLAN\_VAL\_OFDM\_AUTO\_PPDU\_TYPE\_DETECTION\_ENABLED\_TRUE (1)|Auto detection of the PPDU type is enabled. |

| :- | :- |

# **RFMXWLAN\_ATTR\_OFDM\_PPDU\_TYPE**

|**Data Type:**|int32|
| :- | :- |
|**Access:**|read/write|
|**Functions:**|RFmxWLAN\_SetAttributeI32<br>RFmxWLAN\_GetAttributeI32|
|**Description:**|Specifies the PPDU type when you set the RFMXWLAN\_ATTR\_OFDM\_AUTO\_PPDU\_TYPE\_DETECTION\_ENABLED attribute to RFMXWLAN\_VAL\_OFDM\_AUTO\_PPDU\_TYPE\_DETECTION\_ENABLED\_FALSE.<br><br>You do not need to use a selector string to configure or read this attribute for the default signal instance. Refer to the Selector Strings topic for information about the string syntax for named signals.<br><br>The default value is Non-HT.<br><br>Get Function: RFmxWLAN\_GetOFDMPPDUType<br>Set Function: RFmxWLAN\_SetOFDMPPDUType|
|**Values:**||

|RFMXWLAN\_VAL\_OFDM\_PPDU\_TYPE\_NON\_HT (0)|Specifies an 802.11a, 802.11j, or 802.11p PPDU type, or 802.11n, 802.11ac, or 802.11ax PPDU type when operating in the Non-HT mode. |
| :- | :- |
|RFMXWLAN\_VAL\_OFDM\_PPDU\_TYPE\_MIXED (1)|Specifies the HT-Mixed PPDU (802.11n) type. |
|RFMXWLAN\_VAL\_OFDM\_PPDU\_TYPE\_GREENFIELD (2)|Specifies the HT-Greenfield PPDU (802.11n) type. |
|RFMXWLAN\_VAL\_OFDM\_PPDU\_TYPE\_SU (3)|Specifies the VHT SU PPDU type if you set the RFMXWLAN\_ATTR\_STANDARD attribute to RFMXWLAN\_VAL\_STANDARD\_802\_11\_AC or the HE SU PPDU type if you set the RFMXWLAN\_ATTR\_STANDARD attribute to RFMXWLAN\_VAL\_STANDARD\_802\_11\_AX. |
|RFMXWLAN\_VAL\_OFDM\_PPDU\_TYPE\_MU (4)|Specifies the VHT MU PPDU type if you set the RFMXWLAN\_ATTR\_STANDARD attribute to 802.11ac, the HE MU PPDU type if you set the RFMXWLAN\_ATTR\_STANDARD attribute to 802.11ax, or the EHT MU PPDU type if you set the RFMXWLAN\_ATTR\_STANDARD attribute to 802.11be. |
|RFMXWLAN\_VAL\_OFDM\_PPDU\_TYPE\_EXTENDED\_RANGE\_SU (5)|Specifies the HE Extended Range SU PPDU (802.11ax) type. |
|RFMXWLAN\_VAL\_OFDM\_PPDU\_TYPE\_TRIGGER\_BASED (6)|Specifies the HE TB PPDU if you set the RFMXWLAN\_ATTR\_STANDARD attribute to 802.11ax or the EHT TB PPDU if you set the RFMXWLAN\_ATTR\_STANDARD attribute to 802.11be. |

| :- | :- |

# **RFMXWLAN\_ATTR\_OFDM\_HEADER\_DECODING\_ENABLED**

|**Data Type:**|int32|
| :- | :- |
|**Access:**|read/write|
|**Functions:**|RFmxWLAN\_SetAttributeI32<br>RFmxWLAN\_GetAttributeI32|
|**Description:**|Specifies whether to enable the decoding of the header fields in the PPDU.<br><br>You do not need to use a selector string to configure or read this attribute for the default signal instance. Refer to the Selector Strings topic for information about the string syntax for named signals.<br><br>The default value is RFMXWLAN\_VAL\_OFDM\_HEADER\_DECODING\_ENABLED\_TRUE.<br><br>Get Function: RFmxWLAN\_GetOFDMHeaderDecodingEnabled<br>Set Function: RFmxWLAN\_SetOFDMHeaderDecodingEnabled|
|**Values:**||

|RFMXWLAN\_VAL\_OFDM\_HEADER\_DECODING\_ENABLED\_FALSE (0)|Header information is not read from the header fields in the PPDU. You must configure the following attributes: RFMXWLAN\_ATTR\_OFDM\_NUMBER\_OF\_USERSRFMXWLAN\_ATTR\_OFDM\_MCS\_INDEXRFMXWLAN\_ATTR\_OFDM\_RU\_SIZERFMXWLAN\_ATTR\_OFDM\_RU\_OFFSETRFMXWLAN\_ATTR\_OFDM\_GUARD\_INTERVAL\_TYPERFMXWLAN\_ATTR\_OFDM\_LTF\_SIZERFMXWLAN\_ATTR\_OFDM\_SPACE\_TIME\_STREAM\_OFFSETRFMXWLAN\_ATTR\_OFDM\_NUMBER\_OF\_HE\_SIG\_B\_SYMBOLSRFMXWLAN\_ATTR\_OFDM\_PE\_DISAMBIGUITY |
| :- | :- |
|RFMXWLAN\_VAL\_OFDM\_HEADER\_DECODING\_ENABLED\_TRUE (1)|Header information is obtained by decoding the header fields in the PPDU. |

| :- | :- |

# **RFMXWLAN\_ATTR\_OFDM\_NUMBER\_OF\_USERS**

|**Data Type:**|int32|
| :- | :- |
|**Access:**|read/write|
|**Functions:**|RFmxWLAN\_SetAttributeI32<br>RFmxWLAN\_GetAttributeI32|
|**Description:**|Specifies the number of users in a multi-user (MU) PPDU.<br><br>This attribute is ignored unless you set the RFMXWLAN\_ATTR\_OFDM\_HEADER\_DECODING\_ENABLED attribute to RFMXWLAN\_VAL\_OFDM\_HEADER\_DECODING\_ENABLED\_FALSE.<br><br>You do not need to use a selector string to configure or read this attribute for the default signal instance. Refer to the Selector Strings topic for information about the string syntax for named signals.<br><br>The default value is 1.<br><br>Get Function: RFmxWLAN\_GetOFDMNumberOfUsers<br>Set Function: RFmxWLAN\_SetOFDMNumberOfUsers|

# **RFMXWLAN\_ATTR\_OFDM\_MCS\_INDEX**

|**Data Type:**|int32|
| :- | :- |
|**Access:**|read/write|
|**Functions:**|RFmxWLAN\_SetAttributeI32<br>RFmxWLAN\_GetAttributeI32|
|**Description:**|Specifies the modulation and coding scheme (MCS) index or the data rate when you set the RFMXWLAN\_ATTR\_OFDM\_HEADER\_DECODING\_ENABLED attribute to RFMXWLAN\_VAL\_OFDM\_HEADER\_DECODING\_ENABLED\_FALSE.<br><br>For 802.11a, 802.11j, and 802.11p signals, the following MCS indices corresponds to their data rates:<br><br>Use 'user(n)' as the selector string to configure or read this attribute for MU PPDU and TB PPDU signals.<br><br>MCS Data Rate <br><br>0 1.5 Mbps, 3 Mbps, and 6 Mbps for channel bandwidths of 5 MHz, 10 MHz, and 20 MHz, respectively. <br><br>1 2.25 Mbps, 4.5 Mbps, and 9 Mbps for channel bandwidths of 5 MHz, 10 MHz, and 20 MHz, respectively. <br><br>2 3 Mbps, 6 Mbps, and 12 Mbps for channel bandwidths of 5 MHz, 10 MHz, and 20 MHz, respectively. <br><br>3 4.5 Mbps, 9 Mbps, and 18 Mbps for channel bandwidths of 5 MHz, 10 MHz, and 20 MHz, respectively. <br><br>4 6 Mbps, 12 Mbps, and 24 Mbps for channel bandwidths of 5 MHz, 10 MHz, and 20 MHz, respectively. <br><br>5 9 Mbps, 18 Mbps, and 36 Mbps for channel bandwidths of 5 MHz, 10 MHz, and 20 MHz, respectively. <br><br>6 12 Mbps, 24 Mbps, and 48 Mbps for channel bandwidths of 5 MHz, 10 MHz, and 20 MHz, respectively. <br><br>7 13.5 Mbps, 27 Mbps, and 54 Mbps for channel bandwidths of 5 MHz, 10 MHz, and 20 MHz, respectively. <br><br><br>The default value is 0.<br><br>Get Function: RFmxWLAN\_GetOFDMMCSIndex<br>Set Function: RFmxWLAN\_SetOFDMMCSIndex|

# **RFMXWLAN\_ATTR\_OFDM\_FEC\_CODING\_TYPE**

|**Data Type:**|int32|
| :- | :- |
|**Access:**|read/write|
|**Functions:**|RFmxWLAN\_SetAttributeI32<br>RFmxWLAN\_GetAttributeI32|
|**Description:**|Specifies the type of forward error correction (FEC) coding used.<br><br>The value of this attribute is used to decode PLCP service data unit (PSDU) bits. This attribute is applicable only to 802.11ax TB PPDU and 802.11be TB PPDU. <br><br>Use 'user(n)' as the selector string to configure or read this attribute for 802.11ax TB PPDU and 802.11be TB PPDU.<br><br>The default value is RFMXWLAN\_VAL\_OFDM\_FEC\_CODING\_TYPE\_LDPC.<br><br>Get Function: RFmxWLAN\_GetOFDMFECCodingType<br>Set Function: RFmxWLAN\_SetOFDMFECCodingType|
|**Values:**||

|RFMXWLAN\_VAL\_OFDM\_FEC\_CODING\_TYPE\_BCC (0)|The FEC coding type used is binary convolutional code (BCC). |
| :- | :- |
|RFMXWLAN\_VAL\_OFDM\_FEC\_CODING\_TYPE\_LDPC (1)|The FEC coding type used is low-density parity check (LDPC). |

| :- | :- |

# **RFMXWLAN\_ATTR\_OFDM\_RU\_SIZE**

|**Data Type:**|int32|
| :- | :- |
|**Access:**|read/write|
|**Functions:**|RFmxWLAN\_SetAttributeI32<br>RFmxWLAN\_GetAttributeI32|
|**Description:**|Specifies the size of the resource unit (RU) or the multiple resource unit (MRU) in terms of number of subcarriers for 802.11ax and 802.11be signals.<br><br>You must always configure this attribute for 802.11ax TB PPDU and 802.11be TB PPDU. For 802.11ax Extended Range SU, MU, and 802.11be MU PPDUs, you must configure this attribute if the RFMXWLAN\_ATTR\_OFDM\_HEADER\_DECODING\_ENABLED attribute is set to RFMXWLAN\_VAL\_OFDM\_HEADER\_DECODING\_ENABLED\_FALSE.<br><br>Use 'user(n)' as the selector string to configure or read this attribute for 802.11ax MU PPDU, 802.11ax TB PPDU, 802.11be MU PPDU, and 802.11be TB PPDU.<br><br>The default value is 26. The valid value are 26, 52, 78, 106, 132, 242, 484, 726, 996, 1480, 1722, 1992, 2476, 2988, 3472, and 3984.<br><br>Get Function: RFmxWLAN\_GetOFDMRUSize<br>Set Function: RFmxWLAN\_SetOFDMRUSize|

# **RFMXWLAN\_ATTR\_OFDM\_RU\_OFFSET\_MRU\_INDEX**

|**Data Type:**|int32|
| :- | :- |
|**Access:**|read/write|
|**Functions:**|RFmxWLAN\_SetAttributeI32<br>RFmxWLAN\_GetAttributeI32|
|**Description:**|Specifies the location of RU or MRU for a user. If an RU is configured, the RU Offset is in terms of the index of a 26-tone RU, assuming the entire bandwidth is composed of 26-tone RUs.<br><br>If an MRU is configured, the MRU Index is as defined in the Table 36-8 to Table 36-15 of IEEE P802.11be/D1.3.<br><br>This attribute is applicable for 802.11ax MU and TB PPDU, and 802.11be MU and TB PPDU signals. For 802.11ax TB PPDU and 802.11be TB PPDU, you must always configure this attribute. For 802.11ax MU PPDU and 802.11be MU PPDU, you must configure this attribute if RFMXWLAN\_ATTR\_OFDM\_HEADER\_DECODING\_ENABLED is set to RFMXWLAN\_VAL\_OFDM\_HEADER\_DECODING\_ENABLED\_FALSE.<br><br>Use 'user(n)' as the selector string to configure or read this attribute for 802.11ax MU PPDU, 802.11ax TB PPDU, 802.11be MU PPDU, and 802.11be TB PPDU.<br><br>The default value is 0. <br><br>Get Function: RFmxWLAN\_GetOFDMRUOffset<br>Set Function: RFmxWLAN\_SetOFDMRUOffset|

# **RFMXWLAN\_ATTR\_OFDM\_GUARD\_INTERVAL\_TYPE**

|**Data Type:**|int32|
| :- | :- |
|**Access:**|read/write|
|**Functions:**|RFmxWLAN\_SetAttributeI32<br>RFmxWLAN\_GetAttributeI32|
|**Description:**|Specifies the size of the guard interval of OFDM symbols.<br><br>For 802.11ax TB PPDU and 802.11be TB PPDU, you must always configure this attribute. For other signals, you must configure this attribute if the RFMXWLAN\_ATTR\_OFDM\_HEADER\_DECODING\_ENABLED attribute is set to RFMXWLAN\_VAL\_OFDM\_HEADER\_DECODING\_ENABLED\_FALSE.<br><br>You do not need to use a selector string to configure or read this attribute for the default signal instance. Refer to the Selector Strings topic for information about the string syntax for named signals.<br><br>The value of the attribute for different standards is given in the following table.<br><br>Standard Guard Interval Length <br><br>1/4 1/8 1/16 <br><br>802.11n 0.8 us 0.4 us N.A <br><br>802.11ac 0.8 us 0.4 us N.A <br><br>802.11ax, 802.11be 3.2 us 1.6 us 0.8 us <br><br><br>The default value is 1/4.<br><br>Get Function: RFmxWLAN\_GetOFDMGuardIntervalType<br>Set Function: RFmxWLAN\_SetOFDMGuardIntervalType|
|**Values:**||

|RFMXWLAN\_VAL\_OFDM\_GUARD\_INTERVAL\_TYPE\_1\_4 (0)|The guard interval is 1/4th of the IFFT duration. |
| :- | :- |
|RFMXWLAN\_VAL\_OFDM\_GUARD\_INTERVAL\_TYPE\_1\_8 (1)|The guard interval is 1/8th of the IFFT duration. |
|RFMXWLAN\_VAL\_OFDM\_GUARD\_INTERVAL\_TYPE\_1\_16 (2)|The guard interval is 1/16th of the IFFT duration. |

| :- | :- |

# **RFMXWLAN\_ATTR\_OFDM\_LTF\_SIZE**

|**Data Type:**|int32|
| :- | :- |
|**Access:**|read/write|
|**Functions:**|RFmxWLAN\_SetAttributeI32<br>RFmxWLAN\_GetAttributeI32|
|**Description:**|Specifies the LTF symbol size. This attribute is applicable only for 802.11ax and 802.11be signals.<br><br>For 802.11ax TB PPDU and 802.11be TB PPDU, you must always configure this attribute. For other signals, you must configure this attribute only when the RFMXWLAN\_ATTR\_OFDM\_HEADER\_DECODING\_ENABLED attribute is set to RFMXWLAN\_VAL\_OFDM\_HEADER\_DECODING\_ENABLED\_FALSE.<br><br>You do not need to use a selector string to configure or read this attribute for the default signal instance. Refer to the Selector Strings topic for information about the string syntax for named signals.<br><br>The valid combinations of LTF size and guard interval type are given in the following table.<br><br>PPDU Type Attribute Value LTF Size Attribute Value Guard Interval Type Attribute Value <br><br>SU PPDU, Extended Range SU PPDU 4x 1/4 <br><br>2x 1/8 <br><br>4x, 2x, 1x 1/16 <br><br>MU PPDU 4x 1/4 <br><br>2x 1/8 <br><br>4x, 2x 1/16 <br><br>TB PPDU 4x 1/4 <br><br>2x, 1x 1/8 <br><br><br>The default value is RFMXWLAN\_VAL\_OFDM\_LTF\_SIZE\_4X.<br><br>Get Function: RFmxWLAN\_GetOFDMLTFSize<br>Set Function: RFmxWLAN\_SetOFDMLTFSize|
|**Values:**||

|RFMXWLAN\_VAL\_OFDM\_LTF\_SIZE\_4X (0)|Specifies that the LTF symbol size is 4x. |
| :- | :- |
|RFMXWLAN\_VAL\_OFDM\_LTF\_SIZE\_2X (1)|Specifies that the LTF symbol size is 2x. |
|RFMXWLAN\_VAL\_OFDM\_LTF\_SIZE\_1X (2)|Specifies that the LTF symbol size is 1x. |

| :- | :- |

# **RFMXWLAN\_ATTR\_OFDM\_PRE\_FEC\_PADDING\_FACTOR**

|**Data Type:**|int32|
| :- | :- |
|**Access:**|read/write|
|**Functions:**|RFmxWLAN\_SetAttributeI32<br>RFmxWLAN\_GetAttributeI32|
|**Description:**|Specifies the pre-FEC padding factor used in 802.11ax TB PPDU and 802.11be TB PPDU for decoding PLCP service data unit (PSDU) bits.<br><br>The valid values are 1 to 4, inclusive. <br><br>You do not need to use a selector string to configure or read this attribute for the default signal instance. Refer to the Selector Strings topic for information about the string syntax for named signals.<br><br>The default value is 1.<br><br>Get Function: RFmxWLAN\_GetOFDMPreFECPaddingFactor<br>Set Function: RFmxWLAN\_SetOFDMPreFECPaddingFactor|

# **RFMXWLAN\_ATTR\_OFDM\_LDPC\_EXTRA\_SYMBOL\_SEGMENT**

|**Data Type:**|int32|
| :- | :- |
|**Access:**|read/write|
|**Functions:**|RFmxWLAN\_SetAttributeI32<br>RFmxWLAN\_GetAttributeI32|
|**Description:**|Specifies the presence of an extra OFDM symbol segment for LDPC in the 802.11ax TB PPDU and 802.11be TB PPDU.<br><br>This value is used for decoding PLCP service data unit (PSDU) bits. The valid values are 0 and 1. <br><br>You do not need to use a selector string to configure or read this attribute for the default signal instance. Refer to the Selector Strings topic for information about the string syntax for named signals.<br><br>The default value is 0.<br><br>Get Function: RFmxWLAN\_GetOFDMLDPCExtraSymbolSegment<br>Set Function: RFmxWLAN\_SetOFDMLDPCExtraSymbolSegment|

# **RFMXWLAN\_ATTR\_OFDM\_PE\_DISAMBIGUITY**

|**Data Type:**|int32|
| :- | :- |
|**Access:**|read/write|
|**Functions:**|RFmxWLAN\_SetAttributeI32<br>RFmxWLAN\_GetAttributeI32|
|**Description:**|Specifies the packet extension disambiguity information.<br><br>This attribute is applicable only for 802.11ax TB PPDU and 802.11be TB PPDU. <br><br>You do not need to use a selector string to configure or read this attribute for the default signal instance. Refer to the Selector Strings topic for information about the string syntax for named signals.<br><br>The default value is 0.<br><br>Get Function: RFmxWLAN\_GetOFDMPEDisambiguity<br>Set Function: RFmxWLAN\_SetOFDMPEDisambiguity|

# **RFMXWLAN\_ATTR\_OFDM\_STBC\_ENABLED**

|**Data Type:**|int32|
| :- | :- |
|**Access:**|read/write|
|**Functions:**|RFmxWLAN\_SetAttributeI32<br>RFmxWLAN\_GetAttributeI32|
|**Description:**|Specifies whether space-time block coding is enabled. This attribute is applicable only for 802.11ax TB PPDU.<br><br>You do not need to use a selector string to configure or read this attribute for the default signal instance. Refer to the Selector Strings topic for information about the string syntax for named signals.<br><br>The default value is RFMXWLAN\_VAL\_OFDM\_STBC\_ENABLED\_FALSE.<br><br>Get Function: RFmxWLAN\_GetOFDMSTBCEnabled<br>Set Function: RFmxWLAN\_SetOFDMSTBCEnabled|
|**Values:**||

|RFMXWLAN\_VAL\_OFDM\_STBC\_ENABLED\_FALSE (0)|Specifies that space-time block coding is disabled. |
| :- | :- |
|RFMXWLAN\_VAL\_OFDM\_STBC\_ENABLED\_TRUE (1)|Specifies that space-time block coding is enabled. |

| :- | :- |

# **RFMXWLAN\_ATTR\_OFDM\_NUMBER\_OF\_SPACE\_TIME\_STREAMS**

|**Data Type:**|int32|
| :- | :- |
|**Access:**|read/write|
|**Functions:**|RFmxWLAN\_SetAttributeI32<br>RFmxWLAN\_GetAttributeI32|
|**Description:**|Specifies the number of space time streams.<br><br>This attribute is applicable when you set the RFMXWLAN\_ATTR\_OFDM\_HEADER\_DECODING\_ENABLED attribute to RFMXWLAN\_VAL\_OFDM\_HEADER\_DECODING\_ENABLED\_FALSE for 802.11n, 802.11ac, 802.11ax, and 802.11be standards or when PPDU Type is TB for 802.11ax or 802.11be standards. <br><br>Use 'user(n)' as the selector string to configure this attribute.<br><br>The default value is 1.<br><br>Get Function: RFmxWLAN\_GetOFDMNumberOfSpaceTimeStreams<br>Set Function: RFmxWLAN\_SetOFDMNumberOfSpaceTimeStreams|

# **RFMXWLAN\_ATTR\_OFDM\_SPACE\_TIME\_STREAM\_OFFSET**

|**Data Type:**|int32|
| :- | :- |
|**Access:**|read/write|
|**Functions:**|RFmxWLAN\_SetAttributeI32<br>RFmxWLAN\_GetAttributeI32|
|**Description:**|Specifies the space time stream offset.<br><br>This attribute is applicable only to 802.11ax TB PPDU and 802.11be TB PPDU.<br><br>Use 'user(n)' as the selector string to configure or read this attribute for 802.11ax TB PPDU and 802.11be TB PPDU.<br><br>The default value is 0.<br><br>Get Function: RFmxWLAN\_GetOFDMSpaceTimeStreamOffset<br>Set Function: RFmxWLAN\_SetOFDMSpaceTimeStreamOffset|

# **RFMXWLAN\_ATTR\_OFDM\_NUMBER\_OF\_HE\_SIG\_B\_SYMBOLS**

|**Data Type:**|int32|
| :- | :- |
|**Access:**|read/write|
|**Functions:**|RFmxWLAN\_SetAttributeI32<br>RFmxWLAN\_GetAttributeI32|
|**Description:**|Specifies the number of HE-SIG-B symbols.<br><br>This attribute is applicable only to 802.11ax MU PPDU signals. You must configure this attribute if the RFMXWLAN\_ATTR\_OFDM\_HEADER\_DECODING\_ENABLED attribute is set to RFMXWLAN\_VAL\_OFDM\_HEADER\_DECODING\_ENABLED\_FALSE. <br><br>You do not need to use a selector string to configure or read this attribute for the default signal instance. Refer to the Selector Strings topic for information about the string syntax for named signals.<br><br>The default value is 1.<br><br>Get Function: RFmxWLAN\_GetOFDMNumberOfHESIGBSymbols<br>Set Function: RFmxWLAN\_SetOFDMNumberOfHESIGBSymbols|

# **RFMXWLAN\_ATTR\_OFDM\_DCM\_ENABLED**

|**Data Type:**|int32|
| :- | :- |
|**Access:**|read/write|
|**Functions:**|RFmxWLAN\_SetAttributeI32<br>RFmxWLAN\_GetAttributeI32|
|**Description:**|Specifies whether the dual carrier modulation (DCM) is applied to the data field of the 802.11ax TB PPDU signals.<br><br>You can set this attribute to True only for MCS indices 0, 1, 3, or 4. This attribute is used to compute masks for unused tone error measurements. <br><br>Use 'user(n)' as the selector string to configure or read this attribute.<br><br>The default value is RFMXWLAN\_VAL\_OFDM\_DCM\_ENABLED\_FALSE.<br><br>Get Function: RFmxWLAN\_GetOFDMDCMEnabled<br>Set Function: RFmxWLAN\_SetOFDMDCMEnabled|
|**Values:**||

|RFMXWLAN\_VAL\_OFDM\_DCM\_ENABLED\_FALSE (0)|Specifies that DCM is not applied to the data field for 802.11ax signals. |
| :- | :- |
|RFMXWLAN\_VAL\_OFDM\_DCM\_ENABLED\_TRUE (1)|Specifies that DCM is applied to the data field for 802.11ax signals. |

| :- | :- |

# **RFMXWLAN\_ATTR\_OFDM\_NUMBER\_OF\_LTF\_SYMBOLS**

|**Data Type:**|int32|
| :- | :- |
|**Access:**|read/write|
|**Functions:**|RFmxWLAN\_SetAttributeI32<br>RFmxWLAN\_GetAttributeI32|
|**Description:**|Specifies the number of HE-LTF or EHT-LTF symbols in the 802.11ax TB PPDU or 802.11be TB PPDU, respectively.<br><br>You do not need to use a selector string to configure or read this attribute for the default signal instance. Refer to the Selector Strings topic for information about the string syntax for named signals.<br><br>The valid values are 1, 2, 4, 6, and 8. The default value is 1.<br><br>Get Function: RFmxWLAN\_GetOFDMNumberOfLTFSymbols<br>Set Function: RFmxWLAN\_SetOFDMNumberOfLTFSymbols|

# **RFMXWLAN\_ATTR\_OFDM\_MU\_MIMO\_LTF\_MODE\_ENABLED**

|**Data Type:**|int32|
| :- | :- |
|**Access:**|read/write|
|**Functions:**|RFmxWLAN\_SetAttributeI32<br>RFmxWLAN\_GetAttributeI32|
|**Description:**|Specifies whether the LTF sequence corresponding to each space-time stream is masked by a distinct orthogonal code.<br><br>This attribute is valid for 802.11ax TB PPDU only.<br><br>You do not need to use a selector string to configure or read this attribute for the default signal instance. Refer to the Selector Strings topic for information about the string syntax for named signals.<br><br>The default value is RFMXWLAN\_VAL\_OFDM\_MU\_MIMO\_LTF\_MODE\_ENABLED\_FALSE.<br><br>Get Function: RFmxWLAN\_GetOFDMMUMIMOLTFModeEnabled<br>Set Function: RFmxWLAN\_SetOFDMMUMIMOLTFModeEnabled|
|**Values:**||

|RFMXWLAN\_VAL\_OFDM\_MU\_MIMO\_LTF\_MODE\_ENABLED\_FALSE (0)|Specifies that the LTF sequence uses single stream pilots. |
| :- | :- |
|RFMXWLAN\_VAL\_OFDM\_MU\_MIMO\_LTF\_MODE\_ENABLED\_TRUE (1)|Specifies that the LTF sequence is HE masked. |

| :- | :- |

# Preamble Puncturing

# **RFMXWLAN\_ATTR\_OFDM\_PREAMBLE\_PUNCTURING\_ENABLED**

|**Data Type:**|int32|
| :- | :- |
|**Access:**|read/write|
|**Functions:**|RFmxWLAN\_SetAttributeI32<br>RFmxWLAN\_GetAttributeI32|
|**Description:**|Specifies whether the 802.11ax MU PPDU or the 802.11be MU PPDU signal is preamble punctured.<br><br>Preamble puncturing is valid only when you set the RFMXWLAN\_ATTR\_CHANNEL\_BANDWIDTH attribute to 80M, 160M, or 320M. This attribute is used only for SEM measurement. <br><br>You do not need to use a selector string to configure or read this attribute for the default signal instance. Refer to the Selector Strings topic for information about the string syntax for named signals.<br><br>The default value is RFMXWLAN\_VAL\_OFDM\_PREAMBLE\_PUNCTURING\_ENABLED\_FALSE.<br><br>Get Function: RFmxWLAN\_GetOFDMPreamblePuncturingEnabled<br>Set Function: RFmxWLAN\_SetOFDMPreamblePuncturingEnabled|
|**Values:**||

|RFMXWLAN\_VAL\_OFDM\_PREAMBLE\_PUNCTURING\_ENABLED\_FALSE (0)|Indicates that preamble puncturing is disabled. |
| :- | :- |
|RFMXWLAN\_VAL\_OFDM\_PREAMBLE\_PUNCTURING\_ENABLED\_TRUE (1)|Indicates that preamble puncturing is enabled. |

| :- | :- |

# **RFMXWLAN\_ATTR\_OFDM\_PREAMBLE\_PUNCTURING\_BITMAP**

|**Data Type:**|int64|
| :- | :- |
|**Access:**|read/write|
|**Functions:**|RFmxWLAN\_SetAttributeI64<br>RFmxWLAN\_GetAttributeI64|
|**Description:**|Specifies the punctured 20 MHz sub-channels in the 802.11ax MU PPDU or the 802.11be MU PPDU signal when preamble puncturing is enabled.<br><br>The binary representation of the signed integer is interpreted as the bitmap, where a '0' bit indicates that the corresponding sub-channel is punctured. In the binary representation, the least significant bit (LSB) maps to the 20 MHz sub-channel lower in frequency, and the most significant bit (MSB) maps to the 20 MHz sub-channel higher in frequency. For a 80+80 MHz PPDU, the LSB represents the lowest sub-channel in the lower frequency segment. The puncturing information for the 20 MHz sub-channels of a 80 MHz PPDU are encoded in the least significant four bits. The puncturing information for the 20 MHz sub-channels of a 80+80 MHz PPDU or a 160 MHz PPDU is encoded in the least significant eight bits. The puncturing information for the 20 MHz sub-channels of a 320 MHz PPDU is encoded in the least significant sixteen bits. <br><br>You do not need to use a selector string to configure or read this attribute for the default signal instance. Refer to the Selector Strings topic for information about the string syntax for named signals.<br><br>The default value is 0xFFF FFFF FFFF FFFF, indicating that none of the eight 20 MHz sub-channels of a 160 MHz PPDU are punctured. The most significant 52 bits are reserved for future use.<br><br>Get Function: RFmxWLAN\_GetOFDMPreamblePuncturingBitmap<br>Set Function: RFmxWLAN\_SetOFDMPreamblePuncturingBitmap|

# **RFMXWLAN\_ATTR\_OFDM\_PHASE\_ROTATION\_COEFFICIENT\_1**

|**Data Type:**|int32|
| :- | :- |
|**Access:**|read/write|
|**Functions:**|RFmxWLAN\_SetAttributeI32<br>RFmxWLAN\_GetAttributeI32|
|**Description:**|Specifies the phase rotation coefficient 1 as defined in IEEE Standard P802.11be/D1.3.<br><br>You do not need to use a selector string to configure or read this attribute for the default signal instance. Refer to the Selector Strings topic for information about the string syntax for named signals.<br><br>The default value is +1.<br><br>Get Function: RFmxWLAN\_GetOFDMPhaseRotationCoefficient1<br>Set Function: RFmxWLAN\_SetOFDMPhaseRotationCoefficient1|
|**Values:**||

|RFMXWLAN\_VAL\_OFDM\_PHASE\_ROTATION\_COEFFICIENT\_1\_PLUS\_ONE (0)|Specifies that phase rotation coefficient 1 is +1. |
| :- | :- |
|RFMXWLAN\_VAL\_OFDM\_PHASE\_ROTATION\_COEFFICIENT\_1\_MINUS\_ONE (1)|Specifies that phase rotation coefficient 1 is -1. |

| :- | :- |

# **RFMXWLAN\_ATTR\_OFDM\_PHASE\_ROTATION\_COEFFICIENT\_2**

|**Data Type:**|int32|
| :- | :- |
|**Access:**|read/write|
|**Functions:**|RFmxWLAN\_SetAttributeI32<br>RFmxWLAN\_GetAttributeI32|
|**Description:**|Specifies the phase rotation coefficient 2 as defined in IEEE Standard P802.11be/D1.3.<br><br>You do not need to use a selector string to configure or read this attribute for the default signal instance. Refer to the Selector Strings topic for information about the string syntax for named signals.<br><br>The default value is -1.<br><br>Get Function: RFmxWLAN\_GetOFDMPhaseRotationCoefficient2<br>Set Function: RFmxWLAN\_SetOFDMPhaseRotationCoefficient2|
|**Values:**||

|RFMXWLAN\_VAL\_OFDM\_PHASE\_ROTATION\_COEFFICIENT\_2\_PLUS\_ONE (0)|Specifies that phase rotation coefficient 2 is +1. |
| :- | :- |
|RFMXWLAN\_VAL\_OFDM\_PHASE\_ROTATION\_COEFFICIENT\_2\_MINUS\_ONE (1)|Specifies that phase rotation coefficient 2 is -1. |

| :- | :- |

# **RFMXWLAN\_ATTR\_OFDM\_PHASE\_ROTATION\_COEFFICIENT\_3**

|**Data Type:**|int32|
| :- | :- |
|**Access:**|read/write|
|**Functions:**|RFmxWLAN\_SetAttributeI32<br>RFmxWLAN\_GetAttributeI32|
|**Description:**|Specifies the phase rotation coefficient 3 as defined in IEEE Standard P802.11be/D1.3.<br><br>You do not need to use a selector string to configure or read this attribute for the default signal instance. Refer to the Selector Strings topic for information about the string syntax for named signals.<br><br>The default value is -1.<br><br>Get Function: RFmxWLAN\_GetOFDMPhaseRotationCoefficient3<br>Set Function: RFmxWLAN\_SetOFDMPhaseRotationCoefficient3|
|**Values:**||

|RFMXWLAN\_VAL\_OFDM\_PHASE\_ROTATION\_COEFFICIENT\_3\_PLUS\_ONE (0)|Specifies that phase rotation coefficient 3 is +1. |
| :- | :- |
|RFMXWLAN\_VAL\_OFDM\_PHASE\_ROTATION\_COEFFICIENT\_3\_MINUS\_ONE (1)|Specifies that phase rotation coefficient 3 is -1. |

| :- | :- |


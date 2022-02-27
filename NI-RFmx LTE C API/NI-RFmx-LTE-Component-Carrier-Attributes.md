# Component Carrier Attributes
  - [**RFMXLTE\_ATTR\_NUMBER\_OF\_COMPONENT\_CARRIERS**](#RFMXLTE_ATTR_NUMBER_OF_COMPONENT_CARRIERS)
  - [**RFMXLTE\_ATTR\_COMPONENT\_CARRIER\_BANDWIDTH**](#RFMXLTE_ATTR_COMPONENT_CARRIER_BANDWIDTH)
  - [**RFMXLTE\_ATTR\_COMPONENT\_CARRIER\_FREQUENCY**](#RFMXLTE_ATTR_COMPONENT_CARRIER_FREQUENCY)
  - [**RFMXLTE\_ATTR\_CELL\_ID**](#RFMXLTE_ATTR_CELL_ID)
  - [**RFMXLTE\_ATTR\_CYCLIC\_PREFIX\_MODE**](#RFMXLTE_ATTR_CYCLIC_PREFIX_MODE)
  - [**Downlink**](#cc-downlink-attributes)
    - [**RFMXLTE\_ATTR\_DOWNLINK\_AUTO\_CELL\_ID\_DETECTION\_ENABLED**](#RFMXLTE_ATTR_DOWNLINK_AUTO_CELL_ID_DETECTION_ENABLED)
    - [**RFMXLTE\_ATTR\_DOWNLINK\_CHANNEL\_CONFIGURATION\_MODE**](#RFMXLTE_ATTR_DOWNLINK_CHANNEL_CONFIGURATION_MODE)
    - [**RFMXLTE\_ATTR\_AUTO\_PDSCH\_CHANNEL\_DETECTION\_ENABLED**](#RFMXLTE_ATTR_AUTO_PDSCH_CHANNEL_DETECTION_ENABLED)
    - [**RFMXLTE\_ATTR\_AUTO\_CONTROL\_CHANNEL\_POWER\_DETECTION\_ENABLED**](#RFMXLTE_ATTR_AUTO_CONTROL_CHANNEL_POWER_DETECTION_ENABLED)
    - [**RFMXLTE\_ATTR\_AUTO\_PCFICH\_CFI\_DETECTION\_ENABLED**](#RFMXLTE_ATTR_AUTO_PCFICH_CFI_DETECTION_ENABLED)
    - [**RFMXLTE\_ATTR\_MI\_CONFIGURATION**](#RFMXLTE_ATTR_MI_CONFIGURATION)
    - [**User Defined**](#user-defined)
      - [**RFMXLTE\_ATTR\_DOWNLINK\_USER\_DEFINED\_CELL\_SPECIFIC\_RATIO**](#RFMXLTE_ATTR_DOWNLINK_USER_DEFINED_CELL_SPECIFIC_RATIO)
      - [**RFMXLTE\_ATTR\_PSS\_POWER**](#RFMXLTE_ATTR_PSS_POWER)
      - [**RFMXLTE\_ATTR\_SSS\_POWER**](#RFMXLTE_ATTR_SSS_POWER)
      - [**RFMXLTE\_ATTR\_PBCH\_POWER**](#RFMXLTE_ATTR_PBCH_POWER)
      - [**RFMXLTE\_ATTR\_PDCCH\_POWER**](#RFMXLTE_ATTR_PDCCH_POWER)
      - [**RFMXLTE\_ATTR\_DOWNLINK\_NUMBER\_OF\_SUBFRAMES**](#RFMXLTE_ATTR_DOWNLINK_NUMBER_OF_SUBFRAMES)
      - [**PCFICH**](#pcfich)
        - [**RFMXLTE\_ATTR\_PCFICH\_CFI**](#RFMXLTE_ATTR_PCFICH_CFI)
        - [**RFMXLTE\_ATTR\_PCFICH\_POWER**](#RFMXLTE_ATTR_PCFICH_POWER)
      - [**PHICH**](#phich)
        - [**RFMXLTE\_ATTR\_PHICH\_RESOURCE**](#RFMXLTE_ATTR_PHICH_RESOURCE)
        - [**RFMXLTE\_ATTR\_PHICH\_DURATION**](#RFMXLTE_ATTR_PHICH_DURATION)
        - [**RFMXLTE\_ATTR\_PHICH\_POWER**](#RFMXLTE_ATTR_PHICH_POWER)
      - [**PDSCH**](#cc-pdsch-attributes)
        - [**RFMXLTE\_ATTR\_NUMBER\_OF\_PDSCH\_CHANNELS**](#RFMXLTE_ATTR_NUMBER_OF_PDSCH_CHANNELS)
        - [**RFMXLTE\_ATTR\_PDSCH\_CW0\_MODULATION\_TYPE**](#RFMXLTE_ATTR_PDSCH_CW0_MODULATION_TYPE)
        - [**RFMXLTE\_ATTR\_PDSCH\_RESOURCE\_BLOCK\_ALLOCATION**](#RFMXLTE_ATTR_PDSCH_RESOURCE_BLOCK_ALLOCATION)
        - [**RFMXLTE\_ATTR\_PDSCH\_POWER**](#RFMXLTE_ATTR_PDSCH_POWER)
    - [**RFMXLTE\_ATTR\_DOWNLINK\_TEST\_MODEL**](#RFMXLTE_ATTR_DOWNLINK_TEST_MODEL)
  - [**RFMXLTE\_ATTR\_AUTO\_RESOURCE\_BLOCK\_DETECTION\_ENABLED**](#RFMXLTE_ATTR_AUTO_RESOURCE_BLOCK_DETECTION_ENABLED)
  - [**RFMXLTE\_ATTR\_AUTO\_DMRS\_DETECTION\_ENABLED**](#RFMXLTE_ATTR_AUTO_DMRS_DETECTION_ENABLED)
  - [**Uplink**](#cc-uplink-attributes)
    - [**RFMXLTE\_ATTR\_UPLINK\_GROUP\_HOPPING\_ENABLED**](#RFMXLTE_ATTR_UPLINK_GROUP_HOPPING_ENABLED)
    - [**RFMXLTE\_ATTR\_UPLINK\_SEQUENCE\_HOPPING\_ENABLED**](#RFMXLTE_ATTR_UPLINK_SEQUENCE_HOPPING_ENABLED)
    - [**PUSCH**](#cc-pusch-attributes)
      - [**RFMXLTE\_ATTR\_DMRS\_OCC\_ENABLED**](#RFMXLTE_ATTR_DMRS_OCC_ENABLED)
      - [**RFMXLTE\_ATTR\_PUSCH\_N\_DMRS\_1**](#RFMXLTE_ATTR_PUSCH_N_DMRS_1)
      - [**RFMXLTE\_ATTR\_PUSCH\_DELTA\_SEQUENCE\_SHIFT**](#RFMXLTE_ATTR_PUSCH_DELTA_SEQUENCE_SHIFT)
      - [**RFMXLTE\_ATTR\_PUSCH\_MODULATION\_TYPE**](#RFMXLTE_ATTR_PUSCH_MODULATION_TYPE)
      - [**RFMXLTE\_ATTR\_PUSCH\_NUMBER\_OF\_RESOURCE\_BLOCK\_CLUSTERS**](#RFMXLTE_ATTR_PUSCH_NUMBER_OF_RESOURCE_BLOCK_CLUSTERS)
      - [**RFMXLTE\_ATTR\_PUSCH\_RESOURCE\_BLOCK\_OFFSET**](#RFMXLTE_ATTR_PUSCH_RESOURCE_BLOCK_OFFSET)
      - [**RFMXLTE\_ATTR\_PUSCH\_NUMBER\_OF\_RESOURCE\_BLOCKS**](#RFMXLTE_ATTR_PUSCH_NUMBER_OF_RESOURCE_BLOCKS)
      - [**RFMXLTE\_ATTR\_PUSCH\_N\_DMRS\_2**](#RFMXLTE_ATTR_PUSCH_N_DMRS_2)
      - [**RFMXLTE\_ATTR\_PUSCH\_CYCLIC\_SHIFT\_FIELD**](#RFMXLTE_ATTR_PUSCH_CYCLIC_SHIFT_FIELD)
      - [**RFMXLTE\_ATTR\_PUSCH\_POWER**](#RFMXLTE_ATTR_PUSCH_POWER)
    - [**SRS**](#cc-srs-pdsch-attributes)
      - [**RFMXLTE\_ATTR\_SRS\_ENABLED**](#RFMXLTE_ATTR_SRS_ENABLED)
      - [**RFMXLTE\_ATTR\_SRS\_SUBFRAME\_CONFIGURATION**](#RFMXLTE_ATTR_SRS_SUBFRAME_CONFIGURATION)
      - [**RFMXLTE\_ATTR\_SRS\_C\_SRS**](#RFMXLTE_ATTR_SRS_C_SRS)
      - [**RFMXLTE\_ATTR\_SRS\_B\_SRS**](#RFMXLTE_ATTR_SRS_B_SRS)
      - [**RFMXLTE\_ATTR\_SRS\_I\_SRS**](#RFMXLTE_ATTR_SRS_I_SRS)
      - [**RFMXLTE\_ATTR\_SRS\_n\_RRC**](#RFMXLTE_ATTR_SRS_n_RRC)
      - [**RFMXLTE\_ATTR\_SRS\_n\_SRS\_CS**](#RFMXLTE_ATTR_SRS_n_SRS_CS)
      - [**RFMXLTE\_ATTR\_SRS\_b\_HOP**](#RFMXLTE_ATTR_SRS_b_HOP)
      - [**RFMXLTE\_ATTR\_SRS\_k\_TC**](#RFMXLTE_ATTR_SRS_k_TC)
      - [**RFMXLTE\_ATTR\_SRS\_MAXIMUM\_UpPTS\_ENABLED**](#RFMXLTE_ATTR_SRS_MAXIMUM_UpPTS_ENABLED)
      - [**RFMXLTE\_ATTR\_SRS\_SUBFRAME1\_N\_RA**](#RFMXLTE_ATTR_SRS_SUBFRAME1_N_RA)
      - [**RFMXLTE\_ATTR\_SRS\_SUBFRAME6\_N\_RA**](#RFMXLTE_ATTR_SRS_SUBFRAME6_N_RA)
      - [**RFMXLTE\_ATTR\_SRS\_POWER**](#RFMXLTE_ATTR_SRS_POWER)
  - [**Sidelink**](#cc-sidelink-attributes)
    - [**PSSCH**](#cc-pssch-attributes)
      - [**RFMXLTE\_ATTR\_PSSCH\_MODULATION\_TYPE**](#RFMXLTE_ATTR_PSSCH_MODULATION_TYPE)
      - [**RFMXLTE\_ATTR\_PSSCH\_RESOURCE\_BLOCK\_OFFSET**](#RFMXLTE_ATTR_PSSCH_RESOURCE_BLOCK_OFFSET)
      - [**RFMXLTE\_ATTR\_PSSCH\_NUMBER\_OF\_RESOURCE\_BLOCKS**](#RFMXLTE_ATTR_PSSCH_NUMBER_OF_RESOURCE_BLOCKS)
      - [**RFMXLTE\_ATTR\_PSSCH\_POWER**](#RFMXLTE_ATTR_PSSCH_POWER)
  - [**LAA**](#laa)
    - [**RFMXLTE\_ATTR\_LAA\_STARTING\_SUBFRAME**](#RFMXLTE_ATTR_LAA_STARTING_SUBFRAME)
    - [**RFMXLTE\_ATTR\_LAA\_NUMBER\_OF\_SUBFRAMES**](#RFMXLTE_ATTR_LAA_NUMBER_OF_SUBFRAMES)
    - [**RFMXLTE\_ATTR\_LAA\_UPLINK\_START\_POSITION**](#RFMXLTE_ATTR_LAA_UPLINK_START_POSITION)
    - [**RFMXLTE\_ATTR\_LAA\_UPLINK\_ENDING\_SYMBOL**](#RFMXLTE_ATTR_LAA_UPLINK_ENDING_SYMBOL)
    - [**RFMXLTE\_ATTR\_LAA\_DOWNLINK\_STARTING\_SYMBOL**](#RFMXLTE_ATTR_LAA_DOWNLINK_STARTING_SYMBOL)
    - [**RFMXLTE\_ATTR\_LAA\_DOWNLINK\_NUMBER\_OF\_ENDING\_SYMBOLS**](#RFMXLTE_ATTR_LAA_DOWNLINK_NUMBER_OF_ENDING_SYMBOLS)
  - [**NB IoT**](#nbiot-attributes)
    - [**RFMXLTE\_ATTR\_NCELL\_ID**](#RFMXLTE_ATTR_NCELL_ID)
    - [**RFMXLTE\_ATTR\_NB\_IOT\_UPLINK\_SUBCARRIER\_SPACING**](#RFMXLTE_ATTR_NB_IOT_UPLINK_SUBCARRIER_SPACING)
    - [**RFMXLTE\_ATTR\_AUTO\_NPUSCH\_CHANNEL\_DETECTION\_ENABLED**](#RFMXLTE_ATTR_AUTO_NPUSCH_CHANNEL_DETECTION_ENABLED)
    - [**NPUSCH**](#cc-npusch-attributes)
      - [**RFMXLTE\_ATTR\_NPUSCH\_FORMAT**](#RFMXLTE_ATTR_NPUSCH_FORMAT)
      - [**RFMXLTE\_ATTR\_NPUSCH\_STARTING\_SLOT**](#RFMXLTE_ATTR_NPUSCH_STARTING_SLOT)
      - [**RFMXLTE\_ATTR\_NPUSCH\_TONE\_OFFSET**](#RFMXLTE_ATTR_NPUSCH_TONE_OFFSET)
      - [**RFMXLTE\_ATTR\_NPUSCH\_NUMBER\_OF\_TONES**](#RFMXLTE_ATTR_NPUSCH_NUMBER_OF_TONES)
      - [**RFMXLTE\_ATTR\_NPUSCH\_MODULATION\_TYPE**](#RFMXLTE_ATTR_NPUSCH_MODULATION_TYPE)
      - [**RFMXLTE\_ATTR\_NPUSCH\_DMRS\_BASE\_SEQUENCE\_MODE**](#RFMXLTE_ATTR_NPUSCH_DMRS_BASE_SEQUENCE_MODE)
      - [**RFMXLTE\_ATTR\_NPUSCH\_DMRS\_BASE\_SEQUENCE\_INDEX**](#RFMXLTE_ATTR_NPUSCH_DMRS_BASE_SEQUENCE_INDEX)
      - [**RFMXLTE\_ATTR\_NPUSCH\_DMRS\_CYCLIC\_SHIFT**](#RFMXLTE_ATTR_NPUSCH_DMRS_CYCLIC_SHIFT)
      - [**RFMXLTE\_ATTR\_NPUSCH\_DMRS\_GROUP\_HOPPING\_ENABLED**](#RFMXLTE_ATTR_NPUSCH_DMRS_GROUP_HOPPING_ENABLED)
      - [**RFMXLTE\_ATTR\_NPUSCH\_DMRS\_DELTA\_SEQUENCE\_SHIFT**](#RFMXLTE_ATTR_NPUSCH_DMRS_DELTA_SEQUENCE_SHIFT)
  - [**RFMXLTE\_ATTR\_EMTC\_ANALYSIS\_ENABLED**](#RFMXLTE_ATTR_EMTC_ANALYSIS_ENABLED)
# **RFMXLTE\_ATTR\_NUMBER\_OF\_COMPONENT\_CARRIERS**

|**Data Type:**|int32|
| :- | :- |
|**Access:**|read/write|
|**Functions:**|RFmxLTE\_SetAttributeI32<br>RFmxLTE\_GetAttributeI32|
|**Description:**|Specifies the number of component carriers configured within a subblock.<br><br>Use 'subblock(n)' as the selector string to configure or read this attribute.<br><br>The default value is 1.<br><br>Get Function: RFmxLTE\_GetNumberOfComponentCarriers<br>Set Function: RFmxLTE\_SetNumberOfComponentCarriers|

# **RFMXLTE\_ATTR\_COMPONENT\_CARRIER\_BANDWIDTH**

|**Data Type:**|float64|
| :- | :- |
|**Access:**|read/write|
|**Functions:**|RFmxLTE\_SetAttributeF64<br>RFmxLTE\_GetAttributeF64|
|**Description:**|Specifies the channel bandwidth of the signal being measured. This value is expressed in Hz.<br><br>Use 'carrier(k)' or 'subblock(n)/carrier(k)' as the selector string to configure or read this attribute.<br><br>The default value is 10 MHz.<br><br>Get Function: RFmxLTE\_GetComponentCarrierBandwidth<br>Set Function: RFmxLTE\_SetComponentCarrierBandwidth|

# **RFMXLTE\_ATTR\_COMPONENT\_CARRIER\_FREQUENCY**

|**Data Type:**|float64|
| :- | :- |
|**Access:**|read/write|
|**Functions:**|RFmxLTE\_SetAttributeF64<br>RFmxLTE\_GetAttributeF64|
|**Description:**|Specifies the offset of the component carrier from the subblock center frequency that you configure in the Center Frequency attribute. This value is expressed in Hz.<br><br>This attribute is applicable only if you set the RFMXLTE\_ATTR\_COMPONENT\_CARRIER\_SPACING\_TYPE attribute to RFMXLTE\_VAL\_COMPONENT\_CARRIER\_SPACING\_TYPE\_USER.<br><br>Use 'carrier(k)' or 'subblock(n)/carrier(k)' as the selector string to configure or read this attribute.<br><br>The default value is 0.<br><br>Get Function: RFmxLTE\_GetComponentCarrierFrequency<br>Set Function: RFmxLTE\_SetComponentCarrierFrequency|

# **RFMXLTE\_ATTR\_CELL\_ID**

|**Data Type:**|int32|
| :- | :- |
|**Access:**|read/write|
|**Functions:**|RFmxLTE\_SetAttributeI32<br>RFmxLTE\_GetAttributeI32|
|**Description:**|Specifies a physical layer cell identity.<br><br>Use 'carrier(k)' or 'subblock(n)/carrier(k)' as the selector string to configure or read this attribute.<br><br>The default value is 0. Valid values are 0 to 503, inclusive.<br><br>Get Function: RFmxLTE\_GetCellID<br>Set Function: RFmxLTE\_SetCellID|

# **RFMXLTE\_ATTR\_CYCLIC\_PREFIX\_MODE**

|**Data Type:**|int32|
| :- | :- |
|**Access:**|read/write|
|**Functions:**|RFmxLTE\_SetAttributeI32<br>RFmxLTE\_GetAttributeI32|
|**Description:**|Specifies the cyclic prefix (CP) duration and the number of symbols in a slot for the signal being measured.<br><br>You do not need to use a selector string to configure or read this attribute for the default signal instance. Refer to the Selector Strings topic for information about the string syntax for named signals.<br><br>The default value is RFMXLTE\_VAL\_CYCLIC\_PREFIX\_MODE\_NORMAL.<br><br>Get Function: RFmxLTE\_GetCyclicPrefixMode<br>Set Function: RFmxLTE\_SetCyclicPrefixMode|
|**Values:**||

|RFMXLTE\_VAL\_CYCLIC\_PREFIX\_MODE\_NORMAL (0)|The CP duration is 4.67 microseconds, and the number of symbols in a slot is 7. |
| :- | :- |
|RFMXLTE\_VAL\_CYCLIC\_PREFIX\_MODE\_EXTENDED (1)|The CP duration is 16.67 microseconds, and the number of symbols in a slot is 6. |

|||
| :- | :- |

# Cc Downlink Attributes

# **RFMXLTE\_ATTR\_DOWNLINK\_AUTO\_CELL\_ID\_DETECTION\_ENABLED**

|**Data Type:**|int32|
| :- | :- |
|**Access:**|read/write|
|**Functions:**|RFmxLTE\_SetAttributeI32<br>RFmxLTE\_GetAttributeI32|
|**Description:**|Specifies whether to enable autodetection of the cell ID. If the signal being measured does not contain primary and secondary sync signal (PSS/SSS), autodetection of cell ID is not possible. Detected cell ID can be fetched using RFMXLTE\_ATTR\_MODACC\_RESULTS\_DOWNLINK\_DETECTED\_CELL\_ID attribute.<br><br>You do not need to use a selector string to configure or read this attribute for the default signal instance. Refer to the Selector Strings topic for information about the string syntax for named signals.<br><br>The default value is RFMXLTE\_VAL\_DOWNLINK\_AUTO\_CELL\_ID\_DETECTION\_ENABLED\_TRUE.<br><br>Get Function: RFmxLTE\_GetDownlinkAutoCellIDDetectionEnabled<br>Set Function: RFmxLTE\_SetDownlinkAutoCellIDDetectionEnabled|
|**Values:**||

|RFMXLTE\_VAL\_DOWNLINK\_AUTO\_CELL\_ID\_DETECTION\_ENABLED\_FALSE (0)|The measurement uses the cell ID you configure. |
| :- | :- |
|RFMXLTE\_VAL\_DOWNLINK\_AUTO\_CELL\_ID\_DETECTION\_ENABLED\_TRUE (1)|The measurement autodetects the cell ID. |

|||
| :- | :- |

# **RFMXLTE\_ATTR\_DOWNLINK\_CHANNEL\_CONFIGURATION\_MODE**

|**Data Type:**|int32|
| :- | :- |
|**Access:**|read/write|
|**Functions:**|RFmxLTE\_SetAttributeI32<br>RFmxLTE\_GetAttributeI32|
|**Description:**|Specifies the channel configuration mode.<br><br>You do not need to use a selector string to configure or read this attribute for the default signal instance. Refer to the Selector Strings topic for information about the string syntax for named signals.<br><br>The default value is RFMXLTE\_VAL\_DOWNLINK\_CHANNEL\_CONFIGURATION\_MODE\_TEST\_MODEL.<br><br>Get Function: RFmxLTE\_GetDownlinkChannelConfigurationMode<br>Set Function: RFmxLTE\_SetDownlinkChannelConfigurationMode|
|**Values:**||

|RFMXLTE\_VAL\_DOWNLINK\_CHANNEL\_CONFIGURATION\_MODE\_USER\_DEFINED (1)|You have to manually set all the signals and channels. |
| :- | :- |
|RFMXLTE\_VAL\_DOWNLINK\_CHANNEL\_CONFIGURATION\_MODE\_TEST\_MODEL (2)|You need to select a test model using the RFMXLTE\_ATTR\_DOWNLINK\_TEST\_MODEL attribute, which will configure all the signals and channels automatically according to the 3GPP specification. |

|||
| :- | :- |

# **RFMXLTE\_ATTR\_AUTO\_PDSCH\_CHANNEL\_DETECTION\_ENABLED**

|**Data Type:**|int32|
| :- | :- |
|**Access:**|read/write|
|**Functions:**|RFmxLTE\_SetAttributeI32<br>RFmxLTE\_GetAttributeI32|
|**Description:**|Specifies whether the values of the RFMXLTE\_ATTR\_PDSCH\_RESOURCE\_BLOCK\_ALLOCATION attribute, the corresponding PDSCH CW0 Modulation Type attribute, and the PDSCH Power attribute are auto-detected by the measurement or user-specified.<br><br>This attribute is not valid, when you set the RFMXLTE\_ATTR\_DOWNLINK\_CHANNEL\_CONFIGURATION\_MODE attribute to RFMXLTE\_VAL\_DOWNLINK\_CHANNEL\_CONFIGURATION\_MODE\_TEST\_MODEL. The measurement ignores this attribute, when you set the RFMXLTE\_ATTR\_LINK\_DIRECTION attribute to RFMXLTE\_VAL\_LINK\_DIRECTION\_UPLINK.<br><br>You do not need to use a selector string to configure or read this attribute for the default signal instance. Refer to the Selector Strings topic for information about the string syntax for named signals.<br><br>The default value is RFMXLTE\_VAL\_AUTO\_PDSCH\_CHANNEL\_DETECTION\_ENABLED\_TRUE.<br><br>Get Function: RFmxLTE\_GetAutoPDSCHChannelDetectionEnabled<br>Set Function: RFmxLTE\_SetAutoPDSCHChannelDetectionEnabled|
|**Values:**||

|RFMXLTE\_VAL\_AUTO\_PDSCH\_CHANNEL\_DETECTION\_ENABLED\_FALSE (0)|The measurement uses the values of the PDSCH RB Allocation attribute, the corresponding values of PDSCH CW0 Modulation Type, and the PDSCH Power attribute that you specify. |
| :- | :- |
|RFMXLTE\_VAL\_AUTO\_PDSCH\_CHANNEL\_DETECTION\_ENABLED\_TRUE (1)|The measurement uses the values of the PDSCH RB Allocation attribute, the corresponding values of PDSCH CW0 Modulation Type, and the PDSCH Power attribute that are auto-detected. |

|||
| :- | :- |

# **RFMXLTE\_ATTR\_AUTO\_CONTROL\_CHANNEL\_POWER\_DETECTION\_ENABLED**

|**Data Type:**|int32|
| :- | :- |
|**Access:**|read/write|
|**Functions:**|RFmxLTE\_SetAttributeI32<br>RFmxLTE\_GetAttributeI32|
|**Description:**|Specifies whether the value of PSS Power, SSS Power, PBCH Power, PDCCH Power, and PCFICH Power attributes are auto-detected by the measurement or user-specified. Currently, auto-detection of PHICH Power attribute is not supported.<br><br>This attribute is not valid, when you set the RFMXLTE\_ATTR\_DOWNLINK\_CHANNEL\_CONFIGURATION\_MODE attribute to RFMXLTE\_VAL\_DOWNLINK\_CHANNEL\_CONFIGURATION\_MODE\_TEST\_MODEL. The measurement ignores this attribute, when you set the RFMXLTE\_ATTR\_LINK\_DIRECTION attribute to RFMXLTE\_VAL\_LINK\_DIRECTION\_UPLINK.<br><br>You do not need to use a selector string to configure or read this attribute for the default signal instance. Refer to the Selector Strings topic for information about the string syntax for named signals.<br><br>The default value is RFMXLTE\_VAL\_AUTO\_CONTROL\_CHANNEL\_POWER\_DETECTION\_ENABLED\_TRUE.<br><br>Get Function: RFmxLTE\_GetAutoControlChannelPowerDetectionEnabled<br>Set Function: RFmxLTE\_SetAutoControlChannelPowerDetectionEnabled|
|**Values:**||

|RFMXLTE\_VAL\_AUTO\_CONTROL\_CHANNEL\_POWER\_DETECTION\_ENABLED\_FALSE (0)|The value of the PSS Power, SSS Power, PDCCH Power, PBCH Power, PHICH Power, and PCFICH Power attributes that you specify are used for the measurement. |
| :- | :- |
|RFMXLTE\_VAL\_AUTO\_CONTROL\_CHANNEL\_POWER\_DETECTION\_ENABLED\_TRUE (1)|The value of the PSS Power, SSS Power, PDCCH Power, PBCH Power, and PCFICH Power attributes are auto-detected and used for the measurement. |

|||
| :- | :- |

# **RFMXLTE\_ATTR\_AUTO\_PCFICH\_CFI\_DETECTION\_ENABLED**

|**Data Type:**|int32|
| :- | :- |
|**Access:**|read/write|
|**Functions:**|RFmxLTE\_SetAttributeI32<br>RFmxLTE\_GetAttributeI32|
|**Description:**|Specifies whether the value of RFMXLTE\_ATTR\_PCFICH\_CFI attribute is auto-detected by the measurement or user-specified.<br><br>This attribute is not valid, when you set the RFMXLTE\_ATTR\_DOWNLINK\_CHANNEL\_CONFIGURATION\_MODE attribute to RFMXLTE\_VAL\_DOWNLINK\_CHANNEL\_CONFIGURATION\_MODE\_TEST\_MODEL. The measurement ignores this attribute, when you set the RFMXLTE\_ATTR\_LINK\_DIRECTION attribute to RFMXLTE\_VAL\_LINK\_DIRECTION\_UPLINK.<br><br>You do not need to use a selector string to configure or read this attribute for the default signal instance. Refer to the Selector Strings topic for information about the string syntax for named signals.<br><br>The default value is RFMXLTE\_VAL\_AUTO\_PCFICH\_CFI\_DETECTION\_ENABLED\_TRUE.<br><br>Get Function: RFmxLTE\_GetAutoPCFICHCFIDetectionEnabled<br>Set Function: RFmxLTE\_SetAutoPCFICHCFIDetectionEnabled|
|**Values:**||

|RFMXLTE\_VAL\_AUTO\_PCFICH\_CFI\_DETECTION\_ENABLED\_FALSE (0)|The value of PCFICH CFI attribute used for the measurement is specified by you. |
| :- | :- |
|RFMXLTE\_VAL\_AUTO\_PCFICH\_CFI\_DETECTION\_ENABLED\_TRUE (1)|The value of PCFICH CFI attribute used for the measurement is auto-detected. This value is obtained by decoding the PCFICH channel. |

|||
| :- | :- |

# **RFMXLTE\_ATTR\_MI\_CONFIGURATION**

|**Data Type:**|int32|
| :- | :- |
|**Access:**|read/write|
|**Functions:**|RFmxLTE\_SetAttributeI32<br>RFmxLTE\_GetAttributeI32|
|**Description:**|Specifies whether the Mi parameter is specified by section 6.1.2.6 of 3GPP TS 36.141 specification for testing E-TMs or in the Table 6.9-1 of 3GPP TS 36.211 specification. The Mi parameter determines the number of PHICH groups in each downlink subframe, when you set the RFMXLTE\_ATTR\_DUPLEX\_SCHEME attribute to RFMXLTE\_VAL\_DUPLEX\_SCHEME\_TDD.<br><br>This attribute is not valid, when you set the RFMXLTE\_ATTR\_DOWNLINK\_CHANNEL\_CONFIGURATION\_MODE attribute to RFMXLTE\_VAL\_DOWNLINK\_CHANNEL\_CONFIGURATION\_MODE\_TEST\_MODEL. The measurement ignores this attribute, when you set the RFMXLTE\_ATTR\_LINK\_DIRECTION attribute to RFMXLTE\_VAL\_LINK\_DIRECTION\_UPLINK.<br><br>You do not need to use a selector string to configure or read this attribute for the default signal instance. Refer to the Selector Strings topic for information about the string syntax for named signals.<br><br>The default value is RFMXLTE\_VAL\_MI\_CONFIGURATION\_STANDARD.<br><br>Get Function: RFmxLTE\_GetMiConfiguration<br>Set Function: RFmxLTE\_SetMiConfiguration|
|**Values:**||

|RFMXLTE\_VAL\_MI\_CONFIGURATION\_TEST\_MODEL (0)|Mi parameter is set to 1 as specified in section 6.1.2.6 of 3GPP TS 36.141 specification. |
| :- | :- |
|RFMXLTE\_VAL\_MI\_CONFIGURATION\_STANDARD (1)|Mi parameter is specified by the Table 6.9-1 of 3GPP TS 36.211 specification. |

|||
| :- | :- |

# User Defined

# **RFMXLTE\_ATTR\_DOWNLINK\_USER\_DEFINED\_CELL\_SPECIFIC\_RATIO**

|**Data Type:**|int32|
| :- | :- |
|**Access:**|read/write|
|**Functions:**|RFmxLTE\_SetAttributeI32<br>RFmxLTE\_GetAttributeI32|
|**Description:**|Specifies the ratio Rhob/Rhoa for the cell-specific ratio of one, two, or four cell-specific antenna ports as described in Table 5.2-1 in section 5.2 of the 3GPP TS 36.213 specification. This attribute determines the power of the channel resource element (RE) in the symbols that do not contain the reference symbols.<br><br>Use 'carrier(k)' or 'subblock(n)/carrier(k)' as the selector string to configure or read this attribute.<br><br>The default value is P\_B=0.<br><br>Get Function: RFmxLTE\_GetDownlinkUserDefinedCellSpecificRatio<br>Set Function: RFmxLTE\_SetDownlinkUserDefinedCellSpecificRatio|
|**Values:**||

|RFMXLTE\_VAL\_DOWNLINK\_USER\_DEFINED\_RATIO\_P\_B0 (0)|Specifies a ratio of 1 for one antenna port and 5/4 for two or four antenna ports. |
| :- | :- |
|RFMXLTE\_VAL\_DOWNLINK\_USER\_DEFINED\_RATIO\_P\_B1 (1)|Specifies a ratio of 4/5 for one antenna port and 1 for two or four antenna ports. |
|RFMXLTE\_VAL\_DOWNLINK\_USER\_DEFINED\_RATIO\_P\_B2 (2)|Specifies a ratio of 3/5 for one antenna port and 3/4 for two or four antenna ports. |
|RFMXLTE\_VAL\_DOWNLINK\_USER\_DEFINED\_RATIO\_P\_B3 (3)|Specifies a ratio of 2/5 for one antenna port and 1/2 for two or four antenna ports. |

|||
| :- | :- |

# **RFMXLTE\_ATTR\_PSS\_POWER**

|**Data Type:**|float64|
| :- | :- |
|**Access:**|read/write|
|**Functions:**|RFmxLTE\_SetAttributeF64<br>RFmxLTE\_GetAttributeF64|
|**Description:**|Specifies the power of primary synchronization signal (PSS) relative to the power of cell-specific reference signal. This value is expressed in dB.<br><br>Use 'carrier(k)' or 'subblock(n)/carrier(k)' as the selector string to configure or read this attribute.<br><br>The default value is 0.<br><br>Get Function: RFmxLTE\_GetDownlinkUserDefinedPSSPower<br>Set Function: RFmxLTE\_SetDownlinkUserDefinedPSSPower|

# **RFMXLTE\_ATTR\_SSS\_POWER**

|**Data Type:**|float64|
| :- | :- |
|**Access:**|read/write|
|**Functions:**|RFmxLTE\_SetAttributeF64<br>RFmxLTE\_GetAttributeF64|
|**Description:**|Specifies the power of secondary synchronization signal (SSS) relative to the power of cell-specific reference signal. This value is expressed in dB.<br><br>Use 'carrier(k)' or 'subblock(n)/carrier(k)' as the selector string to configure or read this attribute.<br><br>The default value is 0.<br><br>Get Function: RFmxLTE\_GetDownlinkUserDefinedSSSPower<br>Set Function: RFmxLTE\_SetDownlinkUserDefinedSSSPower|

# **RFMXLTE\_ATTR\_PBCH\_POWER**

|**Data Type:**|float64|
| :- | :- |
|**Access:**|read/write|
|**Functions:**|RFmxLTE\_SetAttributeF64<br>RFmxLTE\_GetAttributeF64|
|**Description:**|Specifies the power of physical broadcast channel (PBCH) relative to the power of cell-specific reference signal. This value is expressed in dB.<br><br>Use 'carrier(k)' or 'subblock(n)/carrier(k)' as the selector string to configure or read this attribute.<br><br>The default value is 0.<br><br>Get Function: RFmxLTE\_GetDownlinUserDefinedPBCHPower<br>Set Function: RFmxLTE\_SetDownlinUserDefinedPBCHPower|

# **RFMXLTE\_ATTR\_PDCCH\_POWER**

|**Data Type:**|float64|
| :- | :- |
|**Access:**|read/write|
|**Functions:**|RFmxLTE\_SetAttributeF64<br>RFmxLTE\_GetAttributeF64|
|**Description:**|Specifies the power of physical downlink control channel (PDCCH) relative to the power of cell-specific reference signal. This value is expressed in dB.<br><br>Use 'carrier(k)' or 'subblock(n)/carrier(k)' as the selector string to configure or read this attribute.<br><br>The default value is 0.<br><br>Get Function: RFmxLTE\_GetUserDefinedPDCCHPower<br>Set Function: RFmxLTE\_SetUserDefinedPDCCHPower|

# **RFMXLTE\_ATTR\_DOWNLINK\_NUMBER\_OF\_SUBFRAMES**

|**Data Type:**|int32|
| :- | :- |
|**Access:**|read/write|
|**Functions:**|RFmxLTE\_SetAttributeI32<br>RFmxLTE\_GetAttributeI32|
|**Description:**|Specifies the number of unique subframes transmitted by the DUT. If you set the RFMXLTE\_ATTR\_DOWNLINK\_CHANNEL\_CONFIGURATION\_MODE attribute to RFMXLTE\_VAL\_DOWNLINK\_CHANNEL\_CONFIGURATION\_MODE\_TEST\_MODEL, this attribute will be set to 10 for FDD and 20 for TDD by default.<br><br>Use 'carrier(k)' or 'subblock(n)/carrier(k)' as the selector string to configure or read this attribute.<br><br>The default value is 10. Valid values are 10 and 20.<br><br>Get Function: RFmxLTE\_GetDownlinkNumberOfSubframes<br>Set Function: RFmxLTE\_SetDownlinkNumberOfSubframes|

# PCFICH

# **RFMXLTE\_ATTR\_PCFICH\_CFI**

|**Data Type:**|int32|
| :- | :- |
|**Access:**|read/write|
|**Functions:**|RFmxLTE\_SetAttributeI32<br>RFmxLTE\_GetAttributeI32|
|**Description:**|Specifies the control format indicator (CFI) carried by physical control format indicator channel (PCFICH). CFI is used to compute the number of OFDM symbols which will determine the size of physical downlink control channel (PDCCH) within a subframe.<br><br>Use 'subframe(l)' or 'carrier(k)' or 'subblock(n)' or 'subblock(n)/carrier(k)/subframe(l)' as the selector string to configure or read this attribute.<br><br>The default value is 1.<br><br>Get Function: RFmxLTE\_GetPCFICHCFI<br>Set Function: RFmxLTE\_SetPCFICHCFI|

# **RFMXLTE\_ATTR\_PCFICH\_POWER**

|**Data Type:**|float64|
| :- | :- |
|**Access:**|read/write|
|**Functions:**|RFmxLTE\_SetAttributeF64<br>RFmxLTE\_GetAttributeF64|
|**Description:**|Specifies the power of physical control format indicator channel (PCFICH) relative to the power of cell-specific reference signal. This value is expressed in dB.<br><br>Use 'subframe(l)' or 'carrier(k)' or 'subblock(n)' or 'subblock(n)/carrier(k)/subframe(l)' as the selector string to configure or read this attribute.<br><br>The default value is 0.<br><br>Get Function: RFmxLTE\_GetDownlinkUserDefinedPCFICHPower<br>Set Function: RFmxLTE\_SetDownlinkUserDefinedPCFICHPower|

# PHICH

# **RFMXLTE\_ATTR\_PHICH\_RESOURCE**

|**Data Type:**|int32|
| :- | :- |
|**Access:**|read/write|
|**Functions:**|RFmxLTE\_SetAttributeI32<br>RFmxLTE\_GetAttributeI32|
|**Description:**|Specifies the physical channel hybridARQ indicator channel (PHICH) resource value. This value is expressed in Ng. This attribute is used to calculate number of PHICH resource groups. Refer to section 6.9 of the 3GPP 36.211 specification for more information about PHICH.<br><br>Use 'subframe(l)' or 'carrier(k)' or 'subblock(n)' or 'subblock(n)/carrier(k)/subframe(l)' as the selector string to configure or read this attribute.<br><br>The default value is 1/6.<br><br>Get Function: RFmxLTE\_GetPHICHResource<br>Set Function: RFmxLTE\_SetPHICHResource|
|**Values:**||

|RFMXLTE\_VAL\_DOWNLINK\_USER\_DEFINED\_PHICH\_RESOURCE\_ONE\_SIXTH (0)|Specifies the PHICH resource value is 1/6. |
| :- | :- |
|RFMXLTE\_VAL\_DOWNLINK\_USER\_DEFINED\_PHICH\_RESOURCE\_HALF (1)|Specifies the PHICH resource value is 1/2. |
|RFMXLTE\_VAL\_DOWNLINK\_USER\_DEFINED\_PHICH\_RESOURCE\_ONE (2)|Specifies the PHICH resource value is 1. |
|RFMXLTE\_VAL\_DOWNLINK\_USER\_DEFINED\_PHICH\_RESOURCE\_TWO (3)|Specifies the PHICH resource value is 2. |

|||
| :- | :- |

# **RFMXLTE\_ATTR\_PHICH\_DURATION**

|**Data Type:**|int32|
| :- | :- |
|**Access:**|read/write|
|**Functions:**|RFmxLTE\_SetAttributeI32<br>RFmxLTE\_GetAttributeI32|
|**Description:**|Specifies the physical hybrid-ARQ indicator channel (PHICH) duration.<br><br>Use 'subframe(l)' or 'carrier(k)' or 'subblock(n)' or 'subblock(n)/carrier(k)/subframe(l)' as the selector string to configure or read this attribute.<br><br>The default value is RFMXLTE\_VAL\_DOWNLINK\_USER\_DEFINED\_PHICH\_DURATION\_NORMAL.<br><br>Get Function: RFmxLTE\_GetPHICHDuration<br>Set Function: RFmxLTE\_SetPHICHDuration|
|**Values:**||

|RFMXLTE\_VAL\_DOWNLINK\_USER\_DEFINED\_PHICH\_DURATION\_NORMAL (0)|Orthogonal sequences of length 4 is used to extract PHICH. |
| :- | :- |

|||
| :- | :- |

# **RFMXLTE\_ATTR\_PHICH\_POWER**

|**Data Type:**|float64|
| :- | :- |
|**Access:**|read/write|
|**Functions:**|RFmxLTE\_SetAttributeF64<br>RFmxLTE\_GetAttributeF64|
|**Description:**|Specifies the power of all BPSK symbols in a physical hybrid-ARQ indicator channel (PHICH) sequence. This value is expressed in dB.<br><br>Use 'subframe(l)' or 'carrier(k)' or 'subblock(n)' or 'subblock(n)/carrier(k)/subframe(l)' as the selector string to configure or read this attribute.<br><br>The default value is 0.<br><br>Get Function: RFmxLTE\_GetDownlinkUserDefinedPhichPower<br>Set Function: RFmxLTE\_SetDownlinkUserDefinedPhichPower|

# Cc PDSCH Attributes

# **RFMXLTE\_ATTR\_NUMBER\_OF\_PDSCH\_CHANNELS**

|**Data Type:**|int32|
| :- | :- |
|**Access:**|read/write|
|**Functions:**|RFmxLTE\_SetAttributeI32<br>RFmxLTE\_GetAttributeI32|
|**Description:**|Specifies the number of physical downlink shared channel (PDSCH) allocations in a subframe.<br><br>Use 'subframe(l)' or 'carrier(k)' or 'subblock(n)' or 'subblock(n)/carrier(k)/subframe(l)' as the selector string to configure or read this attribute.<br><br>The default value is 1. Valid values are 0 to 100, inclusive.<br><br>Get Function: RFmxLTE\_GetNumberOfPDSCHChannels<br>Set Function: RFmxLTE\_SetNumberOfPDSCHChannels|

# **RFMXLTE\_ATTR\_PDSCH\_CW0\_MODULATION\_TYPE**

|**Data Type:**|int32|
| :- | :- |
|**Access:**|read/write|
|**Functions:**|RFmxLTE\_SetAttributeI32<br>RFmxLTE\_GetAttributeI32|
|**Description:**|Specifies the modulation type of codeword0 PDSCH allocation.<br><br>Use 'PDSCH(m)' or 'subframe(l)' or 'carrier(k)' or 'subblock(n)' or 'subblock(n)/carrier(k)/subframe(l)/PDSCH(m)' as the selector string to configure or read this attribute.<br><br>The default value is RFMXLTE\_VAL\_USER\_DEFINED\_PDSCH\_CW0\_MODULATION\_TYPE\_QPSK.<br><br>Get Function: RFmxLTE\_GetPDSCHCW0ModulationType<br>Set Function: RFmxLTE\_SetPDSCHCW0ModulationType|
|**Values:**||

|RFMXLTE\_VAL\_USER\_DEFINED\_PDSCH\_CW0\_MODULATION\_TYPE\_QPSK (0)|Specifies a QPSK modulation scheme. |
| :- | :- |
|RFMXLTE\_VAL\_USER\_DEFINED\_PDSCH\_CW0\_MODULATION\_TYPE\_QAM16 (1)|Specifies a 16-QAM modulation scheme. |
|RFMXLTE\_VAL\_USER\_DEFINED\_PDSCH\_CW0\_MODULATION\_TYPE\_QAM64 (2)|Specifies a 64-QAM modulation scheme. |
|RFMXLTE\_VAL\_USER\_DEFINED\_PDSCH\_CW0\_MODULATION\_TYPE\_QAM256 (3)|Specifies a 256-QAM modulation scheme. |
|RFMXLTE\_VAL\_USER\_DEFINED\_PDSCH\_CW0\_MODULATION\_TYPE\_QAM1024 (4)|Specifies a 1024-QAM modulation scheme. |

|||
| :- | :- |

# **RFMXLTE\_ATTR\_PDSCH\_RESOURCE\_BLOCK\_ALLOCATION**

|**Data Type:**|char []|
| :- | :- |
|**Access:**|read/write|
|**Functions:**|RFmxLTE\_SetAttributeString<br>RFmxLTE\_GetAttributeString|
|**Description:**|Specifies the resource blocks of the physical downlink shared channel (PDSCH) allocation.<br><br>The following string formats are supported for this attribute: <br><br>1) RBStartValue1-RBStopValue1,RBStartValue2-RBStopValue2<br><br>2) RB1,RB2<br><br>3) RBStartValue1-RBStopValue1, RB1,RBStartValue2-RBStopValue2,RB2<br><br>For example: If the RB allocation is 0-5,7,8,10-15, the RB allocation string specifies contiguous resource blocks from 0 to 5, resource block 7, resource block 8, and contiguous resource blocks from 10 to 15.<br><br>Use 'PDSCH(m)' or 'subframe(l)' or 'carrier(k)' or 'subblock(n)/carrier(k)/subframe(l)/PDSCH(m)' as the selector string to configure or read this attribute.<br><br>The default value is 0-49.<br><br>Get Function: RFmxLTE\_GetPDSCHResourceBlockAllocation<br>Set Function: RFmxLTE\_SetPDSCHResourceBlockAllocation|

# **RFMXLTE\_ATTR\_PDSCH\_POWER**

|**Data Type:**|float64|
| :- | :- |
|**Access:**|read/write|
|**Functions:**|RFmxLTE\_SetAttributeF64<br>RFmxLTE\_GetAttributeF64|
|**Description:**|Specifies the physical downlink shared channel (PDSCH) power level (Ra) relative to the power of the cell-specific reference signal. This value is expressed in dB. Measurement uses the RFMXLTE\_ATTR\_DOWNLINK\_USER\_DEFINED\_CELL\_SPECIFIC\_RATIO attribute to calculate the Rb. Refer to section 3.3 of the 3GPP 36.521 specification for more information about Ra.<br><br>Use 'PDSCH(m)' or 'subframe(l)' or 'carrier(k)' or 'subblock(n)' or 'subblock(n)/carrier(k)/subframe(l)/PDSCH(m)' as the selector string to configure or read this attribute.<br><br>The default value is 0.<br><br>Get Function: RFmxLTE\_GetUserDefinedPDSCHPower<br>Set Function: RFmxLTE\_SetUserDefinedPDSCHPower|

# **RFMXLTE\_ATTR\_DOWNLINK\_TEST\_MODEL**

|**Data Type:**|int32|
| :- | :- |
|**Access:**|read/write|
|**Functions:**|RFmxLTE\_SetAttributeI32<br>RFmxLTE\_GetAttributeI32|
|**Description:**|Specifies the E-UTRA Test Model type when you set the RFMXLTE\_ATTR\_DOWNLINK\_CHANNEL\_CONFIGURATION\_MODE attribute to RFMXLTE\_VAL\_DOWNLINK\_CHANNEL\_CONFIGURATION\_MODE\_TEST\_MODEL. Refer to section 6.1.1 of the 3GPP 36.141 specification for more information regarding test model configurations.<br><br>Use 'carrier(k)' or 'subblock(n)/carrier(k)' as the selector string to configure or read this attribute.<br><br>The default value is RFMXLTE\_VAL\_DOWNLINK\_TEST\_MODEL\_TM1\_1.1.<br><br>Get Function: RFmxLTE\_GetDownlinkTestModel<br>Set Function: RFmxLTE\_SetDownlinkTestModel|
|**Values:**||

|RFMXLTE\_VAL\_DOWNLINK\_TEST\_MODEL\_TM1\_1 (0)|Specifies an E-UTRA Test Model 1. |
| :- | :- |
|RFMXLTE\_VAL\_DOWNLINK\_TEST\_MODEL\_TM1\_2 (1)|Specifies an E-UTRA Test Model 1.2. |
|RFMXLTE\_VAL\_DOWNLINK\_TEST\_MODEL\_TM2 (2)|Specifies an E-UTRA Test Model 2. |
|RFMXLTE\_VAL\_DOWNLINK\_TEST\_MODEL\_TM2A (3)|Specifies an E-UTRA Test Model 2a. |
|RFMXLTE\_VAL\_DOWNLINK\_TEST\_MODEL\_TM2B (8)|Specifies an E-UTRA Test Model 2b. |
|RFMXLTE\_VAL\_DOWNLINK\_TEST\_MODEL\_TM3\_1 (4)|Specifies an E-UTRA Test Model 3.1. |
|RFMXLTE\_VAL\_DOWNLINK\_TEST\_MODEL\_TM3\_1A (7)|Specifies an E-UTRA Test Model 3.1a. |
|RFMXLTE\_VAL\_DOWNLINK\_TEST\_MODEL\_TM3\_1B (9)|Specifies an E-UTRA Test Model 3.1b. |
|RFMXLTE\_VAL\_DOWNLINK\_TEST\_MODEL\_TM3\_2 (5)|Specifies an E-UTRA Test Model 3.2. |
|RFMXLTE\_VAL\_DOWNLINK\_TEST\_MODEL\_TM3\_3 (6)|Specifies an E-UTRA Test Model 3.3. |

|||
| :- | :- |

# **RFMXLTE\_ATTR\_AUTO\_RESOURCE\_BLOCK\_DETECTION\_ENABLED**

|**Data Type:**|int32|
| :- | :- |
|**Access:**|read/write|
|**Functions:**|RFmxLTE\_SetAttributeI32<br>RFmxLTE\_GetAttributeI32|
|**Description:**|Specifies whether the values of the RFMXLTE\_ATTR\_PUSCH\_MODULATION\_TYPE, RFMXLTE\_ATTR\_PUSCH\_NUMBER\_OF\_RESOURCE\_BLOCK\_CLUSTERS, RFMXLTE\_ATTR\_PUSCH\_RESOURCE\_BLOCK\_OFFSET, and RFMXLTE\_ATTR\_PUSCH\_NUMBER\_OF\_RESOURCE\_BLOCKS attributes are auto-detected by the measurement or if you specify the values of these attributes.<br><br>The measurement ignores this attribute, when you set the RFMXLTE\_ATTR\_LINK\_DIRECTION attribute to RFMXLTE\_VAL\_LINK\_DIRECTION\_DOWNLINK.<br><br>You do not need to use a selector string to configure or read this attribute for the default signal instance. Refer to the Selector Strings topic for information about the string syntax for named signals.<br><br>The default value is RFMXLTE\_VAL\_AUTO\_RESOURCE\_BLOCK\_DETECTION\_ENABLED\_TRUE.<br><br>Get Function: RFmxLTE\_GetAutoResourceBlockDetectionEnabled<br>Set Function: RFmxLTE\_SetAutoResourceBlockDetectionEnabled|
|**Values:**||

|RFMXLTE\_VAL\_AUTO\_RESOURCE\_BLOCK\_DETECTION\_ENABLED\_FALSE (0)|The values of the PUSCH Mod Type, PUSCH Num Clusters, PUSCH RB Offset, and PUSCH Num RBs attributes that you specify are used for the measurement. |
| :- | :- |
|RFMXLTE\_VAL\_AUTO\_RESOURCE\_BLOCK\_DETECTION\_ENABLED\_TRUE (1)|The values of the PUSCH Mod Type, PUSCH Num Clusters, PUSCH RB Offset, and PUSCH Num RBs attributes are detected automatically and used for the measurement. |

|||
| :- | :- |

# **RFMXLTE\_ATTR\_AUTO\_DMRS\_DETECTION\_ENABLED**

|**Data Type:**|int32|
| :- | :- |
|**Access:**|read/write|
|**Functions:**|RFmxLTE\_SetAttributeI32<br>RFmxLTE\_GetAttributeI32|
|**Description:**|Specifies whether you configure the values of the demodulation reference signal (DMRS) parameters, such as RFMXLTE\_ATTR\_UPLINK\_GROUP\_HOPPING\_ENABLED, RFMXLTE\_ATTR\_UPLINK\_SEQUENCE\_HOPPING\_ENABLED, RFMXLTE\_ATTR\_CELL\_ID, RFMXLTE\_ATTR\_PUSCH\_N\_DMRS\_1, RFMXLTE\_ATTR\_PUSCH\_N\_DMRS\_2, and RFMXLTE\_ATTR\_PUSCH\_DELTA\_SEQUENCE\_SHIFT attributes, or if the values of these attributes are auto-detected by the measurement.<br><br>You do not need to use a selector string to configure or read this attribute for the default signal instance. Refer to the Selector Strings topic for information about the string syntax for named signals.<br><br>The default value is RFMXLTE\_VAL\_AUTO\_DMRS\_DETECTION\_ENABLED\_FALSE.<br><br>Get Function: RFmxLTE\_GetAutoDMRSDetectionEnabled<br>Set Function: RFmxLTE\_SetAutoDMRSDetectionEnabled|
|**Values:**||

|RFMXLTE\_VAL\_AUTO\_DMRS\_DETECTION\_ENABLED\_FALSE (0)|The user-specified DMRS parameters are used. |
| :- | :- |
|RFMXLTE\_VAL\_AUTO\_DMRS\_DETECTION\_ENABLED\_TRUE (1)|The values of the DMRS parameters are automatically detected. Measurement returns an error if you set the RFMXLTE\_ATTR\_MODACC\_SYNCHRONIZATION\_MODE attribute to RFMXLTE\_VAL\_MODACC\_SYNCHRONIZATION\_MODE\_FRAME, since it is not possible to get the frame boundary when RFmx detects DMRS parameters automatically. |

|||
| :- | :- |

# Cc Uplink Attributes

# **RFMXLTE\_ATTR\_UPLINK\_GROUP\_HOPPING\_ENABLED**

|**Data Type:**|int32|
| :- | :- |
|**Access:**|read/write|
|**Functions:**|RFmxLTE\_SetAttributeI32<br>RFmxLTE\_GetAttributeI32|
|**Description:**|Specifies whether the sequence group number hopping for demodulation reference signal (DMRS) is enabled, as defined in section 5.5.1.3 of the 3GPP TS 36.211 specification.<br><br>Use 'carrier(k)' or 'subblock(n)/carrier(k)' as the selector string to configure or read this attribute.<br><br>The default value is RFMXLTE\_VAL\_UPLINK\_GROUP\_HOPPING\_ENABLED\_FALSE.<br><br>Get Function: RFmxLTE\_GetUplinkGroupHoppingEnabled<br>Set Function: RFmxLTE\_SetUplinkGroupHoppingEnabled|
|**Values:**||

|RFMXLTE\_VAL\_UPLINK\_GROUP\_HOPPING\_ENABLED\_FALSE (0)|The measurement uses zero as the sequence group number for all the slots. |
| :- | :- |
|RFMXLTE\_VAL\_UPLINK\_GROUP\_HOPPING\_ENABLED\_TRUE (1)|Calculates the sequence group number for each slot, as defined in the section 5.5.1.3 of 3GPP 36.211 Specification. |

|||
| :- | :- |

# **RFMXLTE\_ATTR\_UPLINK\_SEQUENCE\_HOPPING\_ENABLED**

|**Data Type:**|int32|
| :- | :- |
|**Access:**|read/write|
|**Functions:**|RFmxLTE\_SetAttributeI32<br>RFmxLTE\_GetAttributeI32|
|**Description:**|Specifies whether the base sequence number hopping for the demodulation reference signal (DMRS) is enabled, as defined in section 5.5.1.3 of the 3GPP TS 36.211 specification. This attribute is only applicable only when you set the RFMXLTE\_ATTR\_PUSCH\_NUMBER\_OF\_RESOURCE\_BLOCKS attribute to a value greater than 5.<br><br>Use 'carrier(k)' or 'subblock(n)/carrier(k)' as the selector string to configure or read this attribute.<br><br>The default value is RFMXLTE\_VAL\_UPLINK\_SEQUENCE\_HOPPING\_ENABLED\_FALSE.<br><br>Get Function: RFmxLTE\_GetUplinkSequenceHoppingEnabled<br>Set Function: RFmxLTE\_SetUplinkSequenceHoppingEnabled|
|**Values:**||

|RFMXLTE\_VAL\_UPLINK\_SEQUENCE\_HOPPING\_ENABLED\_FALSE (0)|The measurement uses zero as the base sequence number for all the slots. |
| :- | :- |
|RFMXLTE\_VAL\_UPLINK\_SEQUENCE\_HOPPING\_ENABLED\_TRUE (1)|Calculates the base sequence number for each slot, as defined in the section 5.5.1.4 of 3GPP 36.211 specification. |

|||
| :- | :- |

# Cc PUSCH Attributes

# **RFMXLTE\_ATTR\_DMRS\_OCC\_ENABLED**

|**Data Type:**|int32|
| :- | :- |
|**Access:**|read/write|
|**Functions:**|RFmxLTE\_SetAttributeI32<br>RFmxLTE\_GetAttributeI32|
|**Description:**|Specifies whether orthogonal cover codes (OCCs) need to be used on the demodulation reference signal (DMRS) signal. The measurement internally sets this attribute to TRUE for multi antenna cases.<br><br>Use 'carrier(k)' or 'subblock(n)/carrier(k)' as the selector string to configure or read this attribute.<br><br>The default value is RFMXLTE\_VAL\_DMRS\_OCC\_ENABLED\_FALSE.<br><br>Get Function: RFmxLTE\_GetDMRSOCCEnabled<br>Set Function: RFmxLTE\_SetDMRSOCCEnabled|
|**Values:**||

|RFMXLTE\_VAL\_DMRS\_OCC\_ENABLED\_FALSE (0)|The measurement ignores the RFMXLTE\_ATTR\_PUSCH\_CYCLIC\_SHIFT\_FIELD and uses the RFMXLTE\_ATTR\_PUSCH\_N\_DMRS\_2 field for DMRS calculations. |
| :- | :- |
|RFMXLTE\_VAL\_DMRS\_OCC\_ENABLED\_TRUE (1)|The measurement uses the table 5.5.2.1.1-1 of 3GPP 36.211 specification to decide the value of RFMXLTE\_ATTR\_PUSCH\_N\_DMRS\_2 and [w(0) w(1)] for DMRS signal based on the values you set for the RFMXLTE\_ATTR\_PUSCH\_CYCLIC\_SHIFT\_FIELD and RFMXLTE\_ATTR\_TRANSMIT\_ANTENNA\_TO\_ANALYZE. |

|||
| :- | :- |

# **RFMXLTE\_ATTR\_PUSCH\_N\_DMRS\_1**

|**Data Type:**|int32|
| :- | :- |
|**Access:**|read/write|
|**Functions:**|RFmxLTE\_SetAttributeI32<br>RFmxLTE\_GetAttributeI32|
|**Description:**|Specifies the n\_DMRS\_1 value, which is used to calculate the cyclic shift of the demodulation reference signal (DMRS) in a frame.<br><br>The valid values for this attribute are defined in table 5.5.2.1.1-2 of the 3GPP TS 36.211 specification.<br><br>Use 'carrier(k)' or 'subblock(n)/carrier(k)' as the selector string to configure or read this attribute.<br><br>The default value is 0.<br><br>Get Function: RFmxLTE\_GetPUSCHnDMRS1<br>Set Function: RFmxLTE\_SetPUSCHnDMRS1|

# **RFMXLTE\_ATTR\_PUSCH\_DELTA\_SEQUENCE\_SHIFT**

|**Data Type:**|int32|
| :- | :- |
|**Access:**|read/write|
|**Functions:**|RFmxLTE\_SetAttributeI32<br>RFmxLTE\_GetAttributeI32|
|**Description:**|Specifies the physical uplink shared channel (PUSCH) delta sequence shift, which is used to calculate cyclic shift of the demodulation reference signal (DMRS). Refer to section 5.5.2.1.1 of the 3GPP TS 36.211 specification for more information about the PUSCH delta sequence shift.<br><br>Use 'carrier(k)' or 'subblock(n)/carrier(k)' as the selector string to configure or read this attribute.<br><br>The default value is 0.<br><br>Get Function: RFmxLTE\_GetPUSCHDeltaSequenceShift<br>Set Function: RFmxLTE\_SetPUSCHDeltaSequenceShift|

# **RFMXLTE\_ATTR\_PUSCH\_MODULATION\_TYPE**

|**Data Type:**|int32|
| :- | :- |
|**Access:**|read/write|
|**Functions:**|RFmxLTE\_SetAttributeI32<br>RFmxLTE\_GetAttributeI32|
|**Description:**|Specifies the modulation scheme used in the physical uplink shared channel (PUSCH) of the signal being measured. <br><br>Use 'carrier(k)' or 'subblock(n)/carrier(k)' as the selector string to configure or read this attribute.<br><br><br><br>The default value is RFMXLTE\_VAL\_PUSCH\_MODULATION\_TYPE\_QPSK.<br><br>Get Function: RFmxLTE\_GetPUSCHModulationType<br>Set Function: RFmxLTE\_SetPUSCHModulationType|
|**Values:**||

|RFMXLTE\_VAL\_PUSCH\_MODULATION\_TYPE\_QPSK (0)|Specifies a QPSK modulation scheme. |
| :- | :- |
|RFMXLTE\_VAL\_PUSCH\_MODULATION\_TYPE\_16\_QAM (1)|Specifies a 16-QAM modulation scheme. |
|RFMXLTE\_VAL\_PUSCH\_MODULATION\_TYPE\_64\_QAM (2)|Specifies a 64-QAM modulation scheme. |
|RFMXLTE\_VAL\_PUSCH\_MODULATION\_TYPE\_256\_QAM (3)|Specifies a 256-QAM modulation scheme. |
|RFMXLTE\_VAL\_PUSCH\_MODULATION\_TYPE\_1024\_QAM (4)|Specifies a 1024-QAM modulation scheme. |

|||
| :- | :- |

# **RFMXLTE\_ATTR\_PUSCH\_NUMBER\_OF\_RESOURCE\_BLOCK\_CLUSTERS**

|**Data Type:**|int32|
| :- | :- |
|**Access:**|read/write|
|**Functions:**|RFmxLTE\_SetAttributeI32<br>RFmxLTE\_GetAttributeI32|
|**Description:**|Specifies the number of resource allocation clusters, with each cluster including one or more consecutive resource blocks. Refer to 5.5.2.1.1 of the 3GPP TS 36.213 specification for more information about the number of channels in the physical uplink shared channel (PUSCH). <br><br>Use 'carrier(k)' or 'subblock(n)/carrier(k)' as the selector string to configure or read this attribute.<br><br><br><br>The default value is 1.<br><br>Get Function: RFmxLTE\_GetPUSCHNumberOfResourceBlockClusters<br>Set Function: RFmxLTE\_SetPUSCHNumberOfResourceBlockClusters|

# **RFMXLTE\_ATTR\_PUSCH\_RESOURCE\_BLOCK\_OFFSET**

|**Data Type:**|int32|
| :- | :- |
|**Access:**|read/write|
|**Functions:**|RFmxLTE\_SetAttributeI32<br>RFmxLTE\_GetAttributeI32|
|**Description:**|Specifies the starting resource block number of a physical uplink shared channel (PUSCH) cluster.<br><br>Use 'cluster(l)' or 'carrier(k)' or 'subblock(n)/carrier(k)'/cluster(l)' as the selector string to configure or read this attribute.<br><br><br><br>The default value is 0.<br><br>Get Function: RFmxLTE\_GetPUSCHResourceBlockOffset<br>Set Function: RFmxLTE\_SetPUSCHResourceBlockOffset|

# **RFMXLTE\_ATTR\_PUSCH\_NUMBER\_OF\_RESOURCE\_BLOCKS**

|**Data Type:**|int32|
| :- | :- |
|**Access:**|read/write|
|**Functions:**|RFmxLTE\_SetAttributeI32<br>RFmxLTE\_GetAttributeI32|
|**Description:**|Specifies the number of consecutive resource blocks in a physical uplink shared channel (PUSCH) cluster. <br><br>Use 'cluster(l)' or 'carrier(k)' or 'subblock(n)/carrier(k)'/cluster(l)' as the selector string to configure or read this attribute.<br><br><br><br>The default value is -1. If you set this attribute to -1, all available resource blocks for the specified bandwidth are configured.<br><br>Get Function: RFmxLTE\_GetPUSCHNumberofResourceBlocks<br>Set Function: RFmxLTE\_SetPUSCHNumberofResourceBlocks|

# **RFMXLTE\_ATTR\_PUSCH\_N\_DMRS\_2**

|**Data Type:**|int32|
| :- | :- |
|**Access:**|read/write|
|**Functions:**|RFmxLTE\_SetAttributeI32<br>RFmxLTE\_GetAttributeI32|
|**Description:**|Specifies the n\_DMRS\_2 value, which is used to calculate the cyclic shift of the demodulation reference signal (DMRS) in a slot. The valid values for this attribute are, as defined in table 5.5.2.1.1-1 of the 3GPP TS 36.211 specification. <br><br>Use 'carrier(k)' or 'subblock(n)/carrier(k)' as the selector string to configure or read this attribute.<br><br><br><br>The default value is 0.<br><br>Get Function: RFmxLTE\_GetPUSCHnDMRS2<br>Set Function: RFmxLTE\_SetPUSCHnDMRS2|

# **RFMXLTE\_ATTR\_PUSCH\_CYCLIC\_SHIFT\_FIELD**

|**Data Type:**|int32|
| :- | :- |
|**Access:**|read/write|
|**Functions:**|RFmxLTE\_SetAttributeI32<br>RFmxLTE\_GetAttributeI32|
|**Description:**|Specifies the cyclic shift field in uplink-related DCI format. When the RFMXLTE\_ATTR\_DMRS\_OCC\_ENABLED attribute is set to True, the measurement uses the table 5.5.2.1.1-1 of 3GPP 36.211 specification to decide the valued of n(2)DMRS and [w(0) w(1)] for DMRS signal based on RFMXLTE\_ATTR\_PUSCH\_CYCLIC\_SHIFT\_FIELD along with RFMXLTE\_ATTR\_TRANSMIT\_ANTENNA\_TO\_ANALYZE.<br><br>Use 'carrier(k)' or 'subblock(n)/carrier(k)' as the selector string to configure or read this attribute.<br><br>The default value is 0. Valid values are 0 to 7, inclusive.<br><br>Get Function: RFmxLTE\_GetPUSCHCyclicShiftField<br>Set Function: RFmxLTE\_SetPUSCHCyclicShiftField|

# **RFMXLTE\_ATTR\_PUSCH\_POWER**

|**Data Type:**|float64|
| :- | :- |
|**Access:**|read/write|
|**Functions:**|RFmxLTE\_SetAttributeF64<br>RFmxLTE\_GetAttributeF64|
|**Description:**|Specifies the power of the physical uplink shared channel (PUSCH) data relative to PUSCH DMRS for a component carrier. This value is expressed in dB.<br><br>Use 'carrier(k)' or 'subblock(n)/carrier(k)' as the selector string to configure or read this attribute.<br><br>The default value is 0.<br><br>Get Function: RFmxLTE\_GetPUSCHPower<br>Set Function: RFmxLTE\_SetPUSCHPower|

# Cc SRS PDSCH Attributes

# **RFMXLTE\_ATTR\_SRS\_ENABLED**

|**Data Type:**|int32|
| :- | :- |
|**Access:**|read/write|
|**Functions:**|RFmxLTE\_SetAttributeI32<br>RFmxLTE\_GetAttributeI32|
|**Description:**|Specifies whether the LTE signal getting measured contains SRS transmission.<br><br>Use 'carrier(k)' or 'subblock(n)/carrier(k)' as the selector string to configure or read this attribute.<br><br>The default value is RFMXLTE\_VAL\_SRS\_ENABLED\_FALSE.<br><br>Get Function: RFmxLTE\_GetSRSEnabled<br>Set Function: RFmxLTE\_SetSRSEnabled|
|**Values:**||

|RFMXLTE\_VAL\_SRS\_ENABLED\_FALSE (0)|Measurement expects signal without SRS transmission. |
| :- | :- |
|RFMXLTE\_VAL\_SRS\_ENABLED\_TRUE (1)|Measurement expects signal with SRS transmission. |

|||
| :- | :- |

# **RFMXLTE\_ATTR\_SRS\_SUBFRAME\_CONFIGURATION**

|**Data Type:**|int32|
| :- | :- |
|**Access:**|read/write|
|**Functions:**|RFmxLTE\_SetAttributeI32<br>RFmxLTE\_GetAttributeI32|
|**Description:**|Specifies the SRS subframe configuration specified in the Table 5.5.3.3-1 of 3GPP 36.211 specification. It is a cell-specific attribute. This attribute defines the subframes that are reserved for SRS transmission in a given cell.<br><br>Use 'carrier(k)' or 'subblock(n)/carrier(k)' as the selector string to configure or read this attribute.<br><br>The default value is 0. When you set the RFMXLTE\_ATTR\_DUPLEX\_SCHEME attribute to RFMXLTE\_VAL\_DUPLEX\_SCHEME\_FDD, valid values are from 0 to 14, and when you set the RFMXLTE\_ATTR\_DUPLEX\_SCHEME attribute to RFMXLTE\_VAL\_DUPLEX\_SCHEME\_TDD, valid values are from 0 to 13.<br><br>Get Function: RFmxLTE\_GetSRSSubframeConfiguration<br>Set Function: RFmxLTE\_SetSRSSubframeConfiguration|

# **RFMXLTE\_ATTR\_SRS\_C\_SRS**

|**Data Type:**|int32|
| :- | :- |
|**Access:**|read/write|
|**Functions:**|RFmxLTE\_SetAttributeI32<br>RFmxLTE\_GetAttributeI32|
|**Description:**|Specifies the cell-specific SRS bandwidth configuration CSRS . Refer to section 5.5.3.2 of 3GPP 36.211 specification for more details.<br><br>Use 'carrier(k)' or 'subblock(n)/carrier(k)' as the selector string to configure or read this attribute.<br><br>The default value is 7. Valid values are from 0 to 7, inclusive.<br><br>Get Function: RFmxLTE\_GetSRS\_C\_SRS<br>Set Function: RFmxLTE\_SetSRS\_C\_SRS|

# **RFMXLTE\_ATTR\_SRS\_B\_SRS**

|**Data Type:**|int32|
| :- | :- |
|**Access:**|read/write|
|**Functions:**|RFmxLTE\_SetAttributeI32<br>RFmxLTE\_GetAttributeI32|
|**Description:**|Specifies the UE specific SRS bandwidth configuration BSRS . Refer to section 5.5.3.2 of 3GPP 36.211 specification for more details.<br><br>Use 'carrier(k)' or 'subblock(n)/carrier(k)' as the selector string to configure or read this attribute.<br><br>The default value is 0. Valid values are from 0 to 3, inclusive.<br><br>Get Function: RFmxLTE\_GetSRS\_B\_SRS<br>Set Function: RFmxLTE\_SetSRS\_B\_SRS|

# **RFMXLTE\_ATTR\_SRS\_I\_SRS**

|**Data Type:**|int32|
| :- | :- |
|**Access:**|read/write|
|**Functions:**|RFmxLTE\_SetAttributeI32<br>RFmxLTE\_GetAttributeI32|
|**Description:**|Specifies the SRS configuration index ISRS . It is used to determine the SRS periodicity and SRS subframe offset. It is a UE specific attribute which defines whether the SRS is transmitted in the subframe reserved for SRS by SRS subframe configuration. Refer to 3GPP 36.213 specification for more details.<br><br>If the periodicity of the given SRS configuration is more than one frame, use the multi-frame generation with a digital trigger at the start of the first frame for accurate demodulation.<br><br>Use 'carrier(k)' or 'subblock(n)/carrier(k)' as the selector string to configure or read this attribute.<br><br>The default value is 0. When you set the RFMXLTE\_ATTR\_DUPLEX\_SCHEME attribute to RFMXLTE\_VAL\_DUPLEX\_SCHEME\_FDD, valid values are from 0 to 636, and when you set the RFMXLTE\_ATTR\_DUPLEX\_SCHEME attribute to RFMXLTE\_VAL\_DUPLEX\_SCHEME\_TDD, valid values are from 0 to 644.<br><br>Get Function: RFmxLTE\_GetSRS\_I\_SRS<br>Set Function: RFmxLTE\_SetSRS\_I\_SRS|

# **RFMXLTE\_ATTR\_SRS\_n\_RRC**

|**Data Type:**|int32|
| :- | :- |
|**Access:**|read/write|
|**Functions:**|RFmxLTE\_SetAttributeI32<br>RFmxLTE\_GetAttributeI32|
|**Description:**|Specifies the SRS frequency domain position nRRC . Refer to section 5.5.3.2 of 3GPP 36.211 specification for more details.<br><br>Use 'carrier(k)' or 'subblock(n)/carrier(k)' as the selector string to configure or read this attribute.<br><br>The default value is 0. Valid values are from 0 to 23, inclusive.<br><br>Get Function: RFmxLTE\_GetSRS\_n\_RRS<br>Set Function: RFmxLTE\_SetSRS\_n\_RRS|

# **RFMXLTE\_ATTR\_SRS\_n\_SRS\_CS**

|**Data Type:**|int32|
| :- | :- |
|**Access:**|read/write|
|**Functions:**|RFmxLTE\_SetAttributeI32<br>RFmxLTE\_GetAttributeI32|
|**Description:**|Specifies the cyclic shift value nSRS CS used for generating SRS base sequence. Refer to section 5.5.3.2 of 3GPP 36.211 specification for more details.<br><br>Use 'carrier(k)' or 'subblock(n)/carrier(k)' as the selector string to configure or read this attribute.<br><br>The default value is 0. Valid values are from 0 to 7, inclusive.<br><br>Get Function: RFmxLTE\_GetSRS\_n\_SRS\_CS<br>Set Function: RFmxLTE\_SetSRS\_n\_SRS\_CS|

# **RFMXLTE\_ATTR\_SRS\_b\_HOP**

|**Data Type:**|int32|
| :- | :- |
|**Access:**|read/write|
|**Functions:**|RFmxLTE\_SetAttributeI32<br>RFmxLTE\_GetAttributeI32|
|**Description:**|Specifies the SRS hopping bandwidth bhop. Frequency hopping for SRS signal is enabled when the value of RFMXLTE\_ATTR\_SRS\_b\_HOP attribute is less than the value of RFMXLTE\_ATTR\_SRS\_B\_SRS attribute.<br><br>If the given measurement interval is more than one frame, use the multi-frame generation with digital trigger at the start of the first frame for accurate demodulation, since hopping pattern will vary across frames.<br><br>Use 'carrier(k)' or 'subblock(n)/carrier(k)' as the selector string to configure or read this attribute.<br><br>The default value is 3. Valid values are from 0 to 3, inclusive.<br><br>Get Function: RFmxLTE\_GetSRS\_b\_Hop<br>Set Function: RFmxLTE\_SetSRS\_b\_Hop|

# **RFMXLTE\_ATTR\_SRS\_k\_TC**

|**Data Type:**|int32|
| :- | :- |
|**Access:**|read/write|
|**Functions:**|RFmxLTE\_SetAttributeI32<br>RFmxLTE\_GetAttributeI32|
|**Description:**|Specifies the transmission comb index. If you set this attribute to 0, SRS is transmitted on the even subcarriers in the allocated region. If you set this attribute to 1, SRS is transmitted on the odd subcarriers in the allocated region.<br><br>Use 'carrier(k)' or 'subblock(n)/carrier(k)' as the selector string to configure or read this attribute.<br><br>The default value is 0.<br><br>Get Function: RFmxLTE\_GetSRS\_k\_TC<br>Set Function: RFmxLTE\_SetSRS\_k\_TC|

# **RFMXLTE\_ATTR\_SRS\_MAXIMUM\_UpPTS\_ENABLED**

|**Data Type:**|int32|
| :- | :- |
|**Access:**|read/write|
|**Functions:**|RFmxLTE\_SetAttributeI32<br>RFmxLTE\_GetAttributeI32|
|**Description:**|Specifies SRS MaxUpPTS parameter which determines whether SRS is transmitted in all possible RBs of UpPTS symbols in LTE TDD. Refer to section 5.5.3.2 of 3GPP 36.211 specification for more details.<br><br>Use 'carrier(k)' or 'subblock(n)/carrier(k)' as the selector string to configure or read this attribute.<br><br>The default value is RFMXLTE\_VAL\_SRS\_MAXIMUM\_UpPTS\_ENABLED\_FALSE.<br><br>Get Function: RFmxLTE\_GetSRSMaximumUpPTSEnabled<br>Set Function: RFmxLTE\_SetSRSMaximumUpPTSEnabled|
|**Values:**||

|RFMXLTE\_VAL\_SRS\_MAXIMUM\_UpPTS\_ENABLED\_FALSE (0)|In special subframe, SRS is transmitted in RBs specified by SRS bandwidth configurations. |
| :- | :- |
|RFMXLTE\_VAL\_SRS\_MAXIMUM\_UpPTS\_ENABLED\_TRUE (1)|In special subframe, SRS is transmitted in all possible RBs. |

|||
| :- | :- |

# **RFMXLTE\_ATTR\_SRS\_SUBFRAME1\_N\_RA**

|**Data Type:**|int32|
| :- | :- |
|**Access:**|read/write|
|**Functions:**|RFmxLTE\_SetAttributeI32<br>RFmxLTE\_GetAttributeI32|
|**Description:**|Specifies the number of format 4 PRACH allocations in UpPTS for Subframe 1, first special subframe, in LTE TDD.<br><br>Use 'carrier(k)' or 'subblock(n)/carrier(k)' as the selector string to configure or read this attribute.<br><br>The default value is 0. Valid values are 0 to 6.<br><br>Get Function: RFmxLTE\_GetSRSSubframe1\_N\_RA<br>Set Function: RFmxLTE\_SetSRSSubframe1\_N\_RA|

# **RFMXLTE\_ATTR\_SRS\_SUBFRAME6\_N\_RA**

|**Data Type:**|int32|
| :- | :- |
|**Access:**|read/write|
|**Functions:**|RFmxLTE\_SetAttributeI32<br>RFmxLTE\_GetAttributeI32|
|**Description:**|Specifies the number of format 4 PRACH allocations in UpPTS for Subframe 6, second special subframe, in LTE TDD. It is ignored for UL/DL Configuration 3, 4, and 5.<br><br>Use 'carrier(k)' or 'subblock(n)/carrier(k)' as the selector string to configure or read this attribute.<br><br>The default value is 0. Valid values are 0 to 6.<br><br>Get Function: RFmxLTE\_GetSRSSubframe6\_N\_RA<br>Set Function: RFmxLTE\_SetSRSSubframe6\_N\_RA|

# **RFMXLTE\_ATTR\_SRS\_POWER**

|**Data Type:**|float64|
| :- | :- |
|**Access:**|read/write|
|**Functions:**|RFmxLTE\_SetAttributeF64<br>RFmxLTE\_GetAttributeF64|
|**Description:**|Specifies the average power of SRS transmission with respect to PUSCH DMRS power. This value is expressed in dB.<br><br>Use 'carrier(k)' or 'subblock(n)/carrier(k)' as the selector string to configure or read this attribute.<br><br>The default value is 0.<br><br>Get Function: RFmxLTE\_GetSRSPower<br>Set Function: RFmxLTE\_SetSRSPower|

# Cc Sidelink Attributes

# Cc PSSCH Attributes

# **RFMXLTE\_ATTR\_PSSCH\_MODULATION\_TYPE**

|**Data Type:**|int32|
| :- | :- |
|**Access:**|read/write|
|**Functions:**|RFmxLTE\_SetAttributeI32<br>RFmxLTE\_GetAttributeI32|
|**Description:**|Specifies the modulation scheme used in physical sidelink shared channel (PSSCH) of the signal being measured.<br><br>Use 'carrier(k)' or 'subblock(n)/carrier(k)' as the selector string to configure or read this attribute.<br><br>The default value is RFMXLTE\_VAL\_PSSCH\_MODULATION\_TYPE\_QPSK.<br><br>Get Function: RFmxLTE\_GetPSSCHModulationType<br>Set Function: RFmxLTE\_SetPSSCHModulationType|
|**Values:**||

|RFMXLTE\_VAL\_PSSCH\_MODULATION\_TYPE\_QPSK (0)|Specifies a QPSK modulation scheme. |
| :- | :- |
|RFMXLTE\_VAL\_PSSCH\_MODULATION\_TYPE\_QAM16 (1)|Specifies a 16-QAM modulation scheme. |
|RFMXLTE\_VAL\_PSSCH\_MODULATION\_TYPE\_QAM64 (2)|Specifies a 64-QAM modulation scheme. |

|||
| :- | :- |

# **RFMXLTE\_ATTR\_PSSCH\_RESOURCE\_BLOCK\_OFFSET**

|**Data Type:**|int32|
| :- | :- |
|**Access:**|read/write|
|**Functions:**|RFmxLTE\_SetAttributeI32<br>RFmxLTE\_GetAttributeI32|
|**Description:**|Specifies the starting resource block number of a physical sidelink shared channel (PSSCH) allocation.<br><br>Use 'carrier(k)' or 'subblock(n)/carrier(k)' as the selector string to configure or read this attribute.<br><br>The default value is 0.<br><br>Get Function: RFmxLTE\_GetPSSCHResourceBlockOffset<br>Set Function: RFmxLTE\_SetPSSCHResourceBlockOffset|

# **RFMXLTE\_ATTR\_PSSCH\_NUMBER\_OF\_RESOURCE\_BLOCKS**

|**Data Type:**|int32|
| :- | :- |
|**Access:**|read/write|
|**Functions:**|RFmxLTE\_SetAttributeI32<br>RFmxLTE\_GetAttributeI32|
|**Description:**|Specifies the number of consecutive resource blocks in a physical sidelink shared channel (PSSCH) allocation.<br><br>Use 'carrier(k)' or 'subblock(n)/carrier(k)' as the selector string to configure or read this attribute.<br><br>The default value is -1. If you set this attribute to -1, all available resource blocks for the specified bandwidth are configured.<br><br>Get Function: RFmxLTE\_GetPSSCHNumberOfResourceBlocks<br>Set Function: RFmxLTE\_SetPSSCHNumberOfResourceBlocks|

# **RFMXLTE\_ATTR\_PSSCH\_POWER**

|**Data Type:**|float64|
| :- | :- |
|**Access:**|read/write|
|**Functions:**|RFmxLTE\_SetAttributeF64<br>RFmxLTE\_GetAttributeF64|
|**Description:**|Specifies the power of the physical sidelink shared channel (PSSCH) data relative to PSSCH DMRS for a component carrier. This value is expressed in dB.<br><br>Use 'carrier(k)' or 'subblock(n)/carrier(k)' as the selector string to configure or read this attribute.<br><br>The default value is 0.<br><br>Get Function: RFmxLTE\_GetPSSCHPower<br>Set Function: RFmxLTE\_SetPSSCHPower|

# LAA

# **RFMXLTE\_ATTR\_LAA\_STARTING\_SUBFRAME**

|**Data Type:**|int32|
| :- | :- |
|**Access:**|read/write|
|**Functions:**|RFmxLTE\_SetAttributeI32<br>RFmxLTE\_GetAttributeI32|
|**Description:**|Specifies the starting subframe of an LAA burst.<br><br>Use 'carrier(k)' or 'subblock(n)/carrier(k)' as the selector string to configure or read this attribute.<br><br>The default value is 0.<br><br>Get Function: RFmxLTE\_GetLAAStartingSubframe<br>Set Function: RFmxLTE\_SetLAAStartingSubframe|

# **RFMXLTE\_ATTR\_LAA\_NUMBER\_OF\_SUBFRAMES**

|**Data Type:**|int32|
| :- | :- |
|**Access:**|read/write|
|**Functions:**|RFmxLTE\_SetAttributeI32<br>RFmxLTE\_GetAttributeI32|
|**Description:**|Specifies the number of subframes in an LAA burst including the starting subframe.<br><br>Use 'carrier(k)' or 'subblock(n)/carrier(k)' as the selector string to configure or read this attribute.<br><br>The default value is 1.<br><br>Get Function: RFmxLTE\_GetLAANumberOfSubframes<br>Set Function: RFmxLTE\_SetLAANumberOfSubframes|

# **RFMXLTE\_ATTR\_LAA\_UPLINK\_START\_POSITION**

|**Data Type:**|int32|
| :- | :- |
|**Access:**|read/write|
|**Functions:**|RFmxLTE\_SetAttributeI32<br>RFmxLTE\_GetAttributeI32|
|**Description:**|Specifies the starting position of symbol 0 in the first subframe of an LAA uplink burst. Refer to section 5.6 of the 3GPP 36.211 specification for more information regarding LAA uplink start position.<br><br>Use 'carrier(k)' or 'subblock(n)/carrier(k)' as the selector string to configure or read this attribute.<br><br>The default value is RFMXLTE\_VAL\_LAA\_UPLINK\_START\_POSITION\_00.<br><br>Get Function: RFmxLTE\_GetLAAUplinkStartPosition<br>Set Function: RFmxLTE\_SetLAAUplinkStartPosition|
|**Values:**||

|RFMXLTE\_VAL\_LAA\_UPLINK\_START\_POSITION\_00 (0)|The symbol 0 in the first subframe of an LAA uplink burst is completely occupied. There is no idle duration. |
| :- | :- |
|RFMXLTE\_VAL\_LAA\_UPLINK\_START\_POSITION\_01 (1)|The starting position of symbol 0 in the first subframe of an LAA uplink burst is calculated as per section 5.6 (frame structure type 3) of the 3GPP 36.211 specification. The symbol is partially occupied. |
|RFMXLTE\_VAL\_LAA\_UPLINK\_START\_POSITION\_10 (2)|The starting position of symbol 0 in the first subframe of an LAA uplink burst is calculated as per section 5.6 (frame structure type 3) of the 3GPP 36.211 specification. The symbol is partially occupied. |
|RFMXLTE\_VAL\_LAA\_UPLINK\_START\_POSITION\_11 (3)|The symbol 0 in the first subframe of an LAA uplink burst is completely idle. Symbol 0 is not transmitted in this case. |

|||
| :- | :- |

# **RFMXLTE\_ATTR\_LAA\_UPLINK\_ENDING\_SYMBOL**

|**Data Type:**|int32|
| :- | :- |
|**Access:**|read/write|
|**Functions:**|RFmxLTE\_SetAttributeI32<br>RFmxLTE\_GetAttributeI32|
|**Description:**|Specifies the ending symbol number in the last subframe of an LAA uplink burst. Refer to section 5.3.3.1.1A of the 3GPP 36.212 specification for more information regarding LAA uplink ending symbol.<br><br>Use 'carrier(k)' or 'subblock(n)/carrier(k)' as the selector string to configure or read this attribute.<br><br>The default value is RFMXLTE\_VAL\_LAA\_UPLINK\_ENDING\_SYMBOL\_13.<br><br>Get Function: RFmxLTE\_GetLAAUplinkEndingSymbol<br>Set Function: RFmxLTE\_SetLAAUplinkEndingSymbol|
|**Values:**||

|RFMXLTE\_VAL\_LAA\_UPLINK\_ENDING\_SYMBOL\_12 (12)|The last subframe of an LAA uplink burst ends at symbol 12. |
| :- | :- |
|RFMXLTE\_VAL\_LAA\_UPLINK\_ENDING\_SYMBOL\_13 (13)|The last subframe of an LAA uplink burst ends at symbol 13. |

|||
| :- | :- |

# **RFMXLTE\_ATTR\_LAA\_DOWNLINK\_STARTING\_SYMBOL**

|**Data Type:**|int32|
| :- | :- |
|**Access:**|read/write|
|**Functions:**|RFmxLTE\_SetAttributeI32<br>RFmxLTE\_GetAttributeI32|
|**Description:**|Specifies the starting symbol number in the first subframe of an LAA downlink burst. Refer to section 13A of the 3GPP 36.213 specification for more information regarding LAA downlink starting symbol.<br><br>Use 'carrier(k)' or 'subblock(n)/carrier(k)' as the selector string to configure or read this attribute.<br><br>The default value is RFMXLTE\_VAL\_LAA\_DOWNLINK\_STARTING\_SYMBOL\_0.<br><br>Get Function: RFmxLTE\_GetLAADownlinkStartingSymbol<br>Set Function: RFmxLTE\_SetLAADownlinkStartingSymbol|
|**Values:**||

|RFMXLTE\_VAL\_LAA\_DOWNLINK\_STARTING\_SYMBOL\_0 (0)|The first subframe of an LAA downlink burst starts at symbol 0. |
| :- | :- |
|RFMXLTE\_VAL\_LAA\_DOWNLINK\_STARTING\_SYMBOL\_7 (7)|The first subframe of an LAA downlink burst starts at symbol 7. |

|||
| :- | :- |

# **RFMXLTE\_ATTR\_LAA\_DOWNLINK\_NUMBER\_OF\_ENDING\_SYMBOLS**

|**Data Type:**|int32|
| :- | :- |
|**Access:**|read/write|
|**Functions:**|RFmxLTE\_SetAttributeI32<br>RFmxLTE\_GetAttributeI32|
|**Description:**|Specifies the number of ending symbols in the last subframe of an LAA downlink burst. Refer to section 4.3 of the 3GPP 36.211 specification for more information regarding LAA downlink number of ending symbols.<br><br>Use 'carrier(k)' or 'subblock(n)/carrier(k)' as the selector string to configure or read this attribute.<br><br>The default value is RFMXLTE\_VAL\_LAA\_DOWNLINK\_NUMBER\_OF\_ENDING\_SYMBOLS\_14.<br><br>Get Function: RFmxLTE\_GetLAADownlinkNumberOfEndingSymbols<br>Set Function: RFmxLTE\_SetLAADownlinkNumberOfEndingSymbols|
|**Values:**||

|RFMXLTE\_VAL\_LAA\_DOWNLINK\_NUMBER\_OF\_ENDING\_SYMBOLS\_3 (3)|The number of ending symbols in the last subframe of an LAA downlink burst is 3. |
| :- | :- |
|RFMXLTE\_VAL\_LAA\_DOWNLINK\_NUMBER\_OF\_ENDING\_SYMBOLS\_6 (6)|The number of ending symbols in the last subframe of an LAA downlink burst is 6. |
|RFMXLTE\_VAL\_LAA\_DOWNLINK\_NUMBER\_OF\_ENDING\_SYMBOLS\_9 (9)|The number of ending symbols in the last subframe of an LAA downlink burst is 9. |
|RFMXLTE\_VAL\_LAA\_DOWNLINK\_NUMBER\_OF\_ENDING\_SYMBOLS\_10 (10)|The number of ending symbols in the last subframe of an LAA downlink burst is 10. |
|RFMXLTE\_VAL\_LAA\_DOWNLINK\_NUMBER\_OF\_ENDING\_SYMBOLS\_11 (11)|The number of ending symbols in the last subframe of an LAA downlink burst is 11. |
|RFMXLTE\_VAL\_LAA\_DOWNLINK\_NUMBER\_OF\_ENDING\_SYMBOLS\_12 (12)|The number of ending symbols in the last subframe of an LAA downlink burst is 12. |
|RFMXLTE\_VAL\_LAA\_DOWNLINK\_NUMBER\_OF\_ENDING\_SYMBOLS\_14 (14)|The number of ending symbols in the last subframe of an LAA downlink burst is 14. |

|||
| :- | :- |

# Nbiot Attributes

# **RFMXLTE\_ATTR\_NCELL\_ID**

|**Data Type:**|int32|
| :- | :- |
|**Access:**|read/write|
|**Functions:**|RFmxLTE\_SetAttributeI32<br>RFmxLTE\_GetAttributeI32|
|**Description:**|Specifies the narrowband physical layer cell identity.<br><br>Use 'carrier(k)' or 'subblock(n)/carrier(k)' as the selector string to configure or read this attribute.<br><br>The default value is 0. Valid values are 0 to 503, inclusive.<br><br>Get Function: RFmxLTE\_GetNCellID<br>Set Function: RFmxLTE\_SetNCellID|

# **RFMXLTE\_ATTR\_NB\_IOT\_UPLINK\_SUBCARRIER\_SPACING**

|**Data Type:**|int32|
| :- | :- |
|**Access:**|read/write|
|**Functions:**|RFmxLTE\_SetAttributeI32<br>RFmxLTE\_GetAttributeI32|
|**Description:**|Specifies the subcarrier bandwidth of an NB-IoT signal. This attribute specifies the spacing between adjacent subcarriers.<br><br>Use 'carrier(k)' or 'subblock(n)/carrier(k)' as the selector string to configure or read this attribute.<br><br>The default value is RFMXLTE\_VAL\_NB\_IOT\_UPLINK\_SUBCARRIER\_SPACING\_15KHZ.<br><br>Get Function: RFmxLTE\_GetNBIoTUplinkSubcarrierSpacing<br>Set Function: RFmxLTE\_SetNBIoTUplinkSubcarrierSpacing|
|**Values:**||

|RFMXLTE\_VAL\_NB\_IOT\_UPLINK\_SUBCARRIER\_SPACING\_15KHZ (0)|The subcarrier spacing is 15 kHz. |
| :- | :- |
|RFMXLTE\_VAL\_NB\_IOT\_UPLINK\_SUBCARRIER\_SPACING\_3\_75KHZ (1)|The subcarrier spacing is 3.75 kHz. |

|||
| :- | :- |

# **RFMXLTE\_ATTR\_AUTO\_NPUSCH\_CHANNEL\_DETECTION\_ENABLED**

|**Data Type:**|int32|
| :- | :- |
|**Access:**|read/write|
|**Functions:**|RFmxLTE\_SetAttributeI32<br>RFmxLTE\_GetAttributeI32|
|**Description:**|Specifies whether the values of the RFMXLTE\_ATTR\_NPUSCH\_TONE\_OFFSET, NPUSCH Number of Tones, and RFMXLTE\_ATTR\_NPUSCH\_MODULATION\_TYPE attributes are auto-detected by the measurement or specified by you.<br><br>You do not need to use a selector string to configure or read this attribute for the default signal instance. Refer to the Selector Strings topic for information about the string syntax for named signals.<br><br>The default value is RFMXLTE\_VAL\_AUTO\_NPUSCH\_CHANNEL\_DETECTION\_ENABLED\_TRUE.<br><br>Get Function: RFmxLTE\_GetAutoNPUSCHChannelDetectionEnabled<br>Set Function: RFmxLTE\_SetAutoNPUSCHChannelDetectionEnabled|
|**Values:**||

|RFMXLTE\_VAL\_AUTO\_NPUSCH\_CHANNEL\_DETECTION\_ENABLED\_FALSE (0)|The measurement uses the values that you specify for the NPUSCH Tone Offset, NPUSCH Number of Tones, and NPUSCH Mod Type attributes. |
| :- | :- |
|RFMXLTE\_VAL\_AUTO\_NPUSCH\_CHANNEL\_DETECTION\_ENABLED\_TRUE (1)|The measurement uses the values of the NPUSCH Tone Offset, NPUSCHÂ Number of Tones, and NPUSCH Mod Type attributes that are auto-detected. |

|||
| :- | :- |

# Cc NPUSCH Attributes

# **RFMXLTE\_ATTR\_NPUSCH\_FORMAT**

|**Data Type:**|int32|
| :- | :- |
|**Access:**|read/write|
|**Functions:**|RFmxLTE\_SetAttributeI32<br>RFmxLTE\_GetAttributeI32|
|**Description:**|Specifies the NPUSCH format. A value of 1 indicates that narrowband physical uplink shared channel (NPUSCH) carries user data (UL-SCH) and a value of 2 indicates that NPUSCH carries uplink control information.<br><br>Use 'carrier(k)' or 'subblock(n)/carrier(k)' as the selector string to configure or read this attribute.<br><br>The default value is 1.<br><br>Get Function: RFmxLTE\_GetNPUSCHFormat<br>Set Function: RFmxLTE\_SetNPUSCHFormat|

# **RFMXLTE\_ATTR\_NPUSCH\_STARTING\_SLOT**

|**Data Type:**|int32|
| :- | :- |
|**Access:**|read/write|
|**Functions:**|RFmxLTE\_SetAttributeI32<br>RFmxLTE\_GetAttributeI32|
|**Description:**|Specifies the starting slot number of the NPUSCH burst.<br><br>Use 'carrier(k)' or 'subblock(n)/carrier(k)' as the selector string to configure or read this attribute.<br><br>The default value is 0.<br><br>Get Function: RFmxLTE\_GetNPUSCHStartingSlot<br>Set Function: RFmxLTE\_SetNPUSCHStartingSlot|

# **RFMXLTE\_ATTR\_NPUSCH\_TONE\_OFFSET**

|**Data Type:**|int32|
| :- | :- |
|**Access:**|read/write|
|**Functions:**|RFmxLTE\_SetAttributeI32<br>RFmxLTE\_GetAttributeI32|
|**Description:**|Specifies the location of the starting subcarrier (tone) within the 200 kHz bandwidth that is allocated to the narrowband physical uplink shared channel (NPUSCH).<br><br>Use 'carrier(k)' or 'subblock(n)/carrier(k)' as the selector string to configure or read this attribute.<br><br>The default value is 0.<br><br>For 15 kHz subcarrier spacing, the valid values are as follows:<br>for 1 tones, 0 to 11, inclusive,<br>for 3 tones, 0, 3, 6, and 9,<br>for 6 tones, 0 and 6,<br>for 12 tones, 0<br><br>For 3.75 kHz subcarrier spacing, the valid values are 0 to 47, inclusive.<br><br>Get Function: RFmxLTE\_GetNPUSCHToneOffset<br>Set Function: RFmxLTE\_SetNPUSCHToneOffset|

# **RFMXLTE\_ATTR\_NPUSCH\_NUMBER\_OF\_TONES**

|**Data Type:**|int32|
| :- | :- |
|**Access:**|read/write|
|**Functions:**|RFmxLTE\_SetAttributeI32<br>RFmxLTE\_GetAttributeI32|
|**Description:**|Specifies the number of subcarriers (tones) within the 200 kHz bandwidth that is allocated to the narrowband physical uplink shared channel (NPUSCH).<br><br>Use 'carrier(k)' or 'subblock(n)/carrier(k)' as the selector string to configure or read this attribute.<br><br>The default value is 1.<br><br>For Format 1 and 15 kHz subcarrier spacing, the valid values are 1, 3, 6, and 12.<br><br>For Format 1, 3.75 kHz subcarrier spacing, and Format 2, the valid value is 1.<br><br>Get Function: RFmxLTE\_GetNPUSCHNumberOfTones<br>Set Function: RFmxLTE\_SetNPUSCHNumberOfTones|

# **RFMXLTE\_ATTR\_NPUSCH\_MODULATION\_TYPE**

|**Data Type:**|int32|
| :- | :- |
|**Access:**|read/write|
|**Functions:**|RFmxLTE\_SetAttributeI32<br>RFmxLTE\_GetAttributeI32|
|**Description:**|Specifies the modulation type that is used by the narrowband physical uplink shared channel (NPUSCH).<br><br>This attribute is valid when RFMXLTE\_ATTR\_NPUSCH\_NUMBER\_OF\_TONES is equal to 1 and RFMXLTE\_ATTR\_NPUSCH\_FORMAT is equal to 1. The modulation type for other configurations is defined in Table 10.1.3.2-1 of the 3GPP TS 36.211 specification.<br><br>Use 'carrier(k)' or 'subblock(n)/carrier(k)' as the selector string to configure or read this attribute.<br><br>The default value is RFMXLTE\_VAL\_NPUSCH\_MODULATION\_TYPE\_BPSK.<br><br>Get Function: RFmxLTE\_GetNPUSCHModulationType<br>Set Function: RFmxLTE\_SetNPUSCHModulationType|
|**Values:**||

|RFMXLTE\_VAL\_NPUSCH\_MODULATION\_TYPE\_BPSK (0)|Specifies a BPSK modulation scheme. |
| :- | :- |
|RFMXLTE\_VAL\_NPUSCH\_MODULATION\_TYPE\_QPSK (1)|Specifies a QPSK modulation scheme. |

|||
| :- | :- |

# **RFMXLTE\_ATTR\_NPUSCH\_DMRS\_BASE\_SEQUENCE\_MODE**

|**Data Type:**|int32|
| :- | :- |
|**Access:**|read/write|
|**Functions:**|RFmxLTE\_SetAttributeI32<br>RFmxLTE\_GetAttributeI32|
|**Description:**|Specifies whether the RFMXLTE\_ATTR\_NPUSCH\_DMRS\_BASE\_SEQUENCE\_INDEX attribute is computed by the measurement or specified by you.<br><br>This attribute is valid when you set the NPUSCH Group Hopping Enabled attribute to False, the RFMXLTE\_ATTR\_NPUSCH\_FORMAT attribute to 1, and the RFMXLTE\_ATTR\_NPUSCH\_NUMBER\_OF\_TONES attribute to 3, 6, or 12.<br><br>Use 'carrier(k)' or 'subblock(n)/carrier(k)' as the selector string to configure or read this attribute.<br><br>The default value is RFMXLTE\_VAL\_NPUSCH\_DMRS\_BASE\_SEQUENCE\_MODE\_AUTO.<br><br>Get Function: RFmxLTE\_GetNPUSCHDMRSBaseSequenceMode<br>Set Function: RFmxLTE\_SetNPUSCHDMRSBaseSequenceMode|
|**Values:**||

|RFMXLTE\_VAL\_NPUSCH\_DMRS\_BASE\_SEQUENCE\_MODE\_MANUAL (0)|The measurement uses the value that you specify for the NPUSCH DMRS Base Sequence Index attribute. |
| :- | :- |
|RFMXLTE\_VAL\_NPUSCH\_DMRS\_BASE\_SEQUENCE\_MODE\_AUTO (1)|The measurement uses the value of RFMXLTE\_ATTR\_NCELL\_ID attribute to compute the NPUSCH DMRS Base Sequence Index as defined in section 10.1.4.1.2 of the 3GPP TS 36.211 specification. |

|||
| :- | :- |

# **RFMXLTE\_ATTR\_NPUSCH\_DMRS\_BASE\_SEQUENCE\_INDEX**

|**Data Type:**|int32|
| :- | :- |
|**Access:**|read/write|
|**Functions:**|RFmxLTE\_SetAttributeI32<br>RFmxLTE\_GetAttributeI32|
|**Description:**|Specifies the base sequence index of the Narrowband Physical Uplink Shared Channel (NPUSCH) DMRS as defined in section 10.1.4.1.2 of the 3GPP TS 36.211 specification.<br><br>This attribute is valid when you set the NPUSCH Group Hopping Enabled attribute to False, the RFMXLTE\_ATTR\_NPUSCH\_DMRS\_BASE\_SEQUENCE\_MODE attribute to RFMXLTE\_VAL\_NPUSCH\_DMRS\_BASE\_SEQUENCE\_MODE\_MANUAL, and the RFMXLTE\_ATTR\_NPUSCH\_NUMBER\_OF\_TONES attribute to 3, 6, or 12.<br><br>Use 'carrier(k)' or 'subblock(n)/carrier(k)' as the selector string to configure or read this attribute.<br><br>The default value is 0. For 3 tones, valid values are 0 to 11, inclusive. For 6 tones, valid values are 0 to 13, inclusive. For 12 tones, valid values are 0 to 29, inclusive.<br><br>Get Function: RFmxLTE\_GetNPUSCHDMRSBaseSequenceIndex<br>Set Function: RFmxLTE\_SetNPUSCHDMRSBaseSequenceIndex|

# **RFMXLTE\_ATTR\_NPUSCH\_DMRS\_CYCLIC\_SHIFT**

|**Data Type:**|int32|
| :- | :- |
|**Access:**|read/write|
|**Functions:**|RFmxLTE\_SetAttributeI32<br>RFmxLTE\_GetAttributeI32|
|**Description:**|Specifies the cyclic shift of the narrowband physical uplink shared channel (NPUSCH) DMRS as defined in Table 10.1.4.1.2-3 of the 3GPP TS 36.211 specification.<br><br>This attribute is valid when you set the RFMXLTE\_ATTR\_NPUSCH\_NUMBER\_OF\_TONES attribute to 3 or 6. If the value of RFMXLTE\_ATTR\_NPUSCH\_NUMBER\_OF\_TONES attribute is 12, the RFMXLTE\_ATTR\_NPUSCH\_DMRS\_CYCLIC\_SHIFT attribute has a fixed value of 0.<br><br>Use 'carrier(k)' or 'subblock(n)/carrier(k)' as the selector string to configure or read this attribute.<br><br>The default value is 0. For 3 tones, valid values are 0 to 2, inclusive. For 6 tones, valid values are 0 to 3, inclusive.<br><br>Get Function: RFmxLTE\_GetNPUSCHDMRSCyclicShift<br>Set Function: RFmxLTE\_SetNPUSCHDMRSCyclicShift|

# **RFMXLTE\_ATTR\_NPUSCH\_DMRS\_GROUP\_HOPPING\_ENABLED**

|**Data Type:**|int32|
| :- | :- |
|**Access:**|read/write|
|**Functions:**|RFmxLTE\_SetAttributeI32<br>RFmxLTE\_GetAttributeI32|
|**Description:**|Specifies whether the group hopping is enabled for narrowband physical uplink shared channel (NPUSCH) DMRS. This attribute is valid only when the RFMXLTE\_ATTR\_NPUSCH\_FORMAT is 1.<br><br>Use 'carrier(k)' or 'subblock(n)/carrier(k)' as the selector string to configure or read this attribute.<br><br>The default value is RFMXLTE\_VAL\_NPUSCH\_DMRS\_GROUP\_HOPPING\_ENABLED\_FALSE.<br><br>Get Function: RFmxLTE\_GetNPUSCHDMRSGroupHoppingEnabled<br>Set Function: RFmxLTE\_SetNPUSCHDMRSGroupHoppingEnabled|
|**Values:**||

|RFMXLTE\_VAL\_NPUSCH\_DMRS\_GROUP\_HOPPING\_ENABLED\_FALSE (0)|Group hopping is disabled. |
| :- | :- |
|RFMXLTE\_VAL\_NPUSCH\_DMRS\_GROUP\_HOPPING\_ENABLED\_TRUE (1)|Group hopping is enabled. The sequence group number is calculated as defined in section 10.1.4.1.3 of the 3GPP TS 36.211 specification. |

|||
| :- | :- |

# **RFMXLTE\_ATTR\_NPUSCH\_DMRS\_DELTA\_SEQUENCE\_SHIFT**

|**Data Type:**|int32|
| :- | :- |
|**Access:**|read/write|
|**Functions:**|RFmxLTE\_SetAttributeI32<br>RFmxLTE\_GetAttributeI32|
|**Description:**|Specifies the delta sequence shift of the narrowband physical uplink shared channel (NPUSCH) DMRS, which is used to calculate the sequence shift pattern. This value is used to compute the sequence group number as defined in section 10.1.4.1.3 of the 3GPP TS 36.211 specification. This attribute is valid when you set the RFMXLTE\_ATTR\_NPUSCH\_DMRS\_GROUP\_HOPPING\_ENABLED attribute to RFMXLTE\_VAL\_NPUSCH\_DMRS\_GROUP\_HOPPING\_ENABLED\_TRUE.<br><br>Use 'carrier(k)' or 'subblock(n)/carrier(k)' as the selector string to configure or read this attribute.<br><br>The default value is 0. Valid values are 0 to 29, inclusive.<br><br>Get Function: RFmxLTE\_GetNPUSCHDMRSDeltaSequenceShift<br>Set Function: RFmxLTE\_SetNPUSCHDMRSDeltaSequenceShift|

# **RFMXLTE\_ATTR\_EMTC\_ANALYSIS\_ENABLED**

|**Data Type:**|int32|
| :- | :- |
|**Access:**|read/write|
|**Functions:**|RFmxLTE\_SetAttributeI32<br>RFmxLTE\_GetAttributeI32|
|**Description:**|Specifies whether the component carrier contains enhanced machine type communications (Cat-M1 or Cat-M2) transmission.<br><br>Use 'carrier(k)' or 'subblock(n)/carrier(k)' as the selector string to configure or read this attribute.<br><br>The default value is RFMXLTE\_VAL\_EMTC\_ANALYSIS\_ENABLED\_FALSE.<br><br>Get Function: RFmxLTE\_GetEMTCAnalysisEnabled<br>Set Function: RFmxLTE\_SetEMTCAnalysisEnabled|
|**Values:**||

|RFMXLTE\_VAL\_EMTC\_ANALYSIS\_ENABLED\_FALSE (0)|The measurement considers the signal as LTE FDD/TDD transmission. |
| :- | :- |
|RFMXLTE\_VAL\_EMTC\_ANALYSIS\_ENABLED\_TRUE (1)|Detects the eMTC half duplex pattern, narrow band hopping, and eMTC guard symbols present in the uplink transmission. |

|||
| :- | :- |


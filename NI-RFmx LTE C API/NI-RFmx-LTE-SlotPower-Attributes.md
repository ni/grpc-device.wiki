# SlotPower Attributes
  - [**RFMXLTE\_ATTR\_SLOTPOWER\_MEASUREMENT\_ENABLED**](#RFMXLTE_ATTR_SLOTPOWER_MEASUREMENT_ENABLED)
  - [**RFMXLTE\_ATTR\_SLOTPOWER\_MEASUREMENT\_OFFSET**](#RFMXLTE_ATTR_SLOTPOWER_MEASUREMENT_OFFSET)
  - [**RFMXLTE\_ATTR\_SLOTPOWER\_MEASUREMENT\_LENGTH**](#RFMXLTE_ATTR_SLOTPOWER_MEASUREMENT_LENGTH)
  - [**RFMXLTE\_ATTR\_SLOTPOWER\_COMMON\_CLOCK\_SOURCE\_ENABLED**](#RFMXLTE_ATTR_SLOTPOWER_COMMON_CLOCK_SOURCE_ENABLED)
  - [**RFMXLTE\_ATTR\_SLOTPOWER\_SPECTRUM\_INVERTED**](#RFMXLTE_ATTR_SLOTPOWER_SPECTRUM_INVERTED)
  - [**RFMXLTE\_ATTR\_SLOTPOWER\_ALL\_TRACES\_ENABLED**](#RFMXLTE_ATTR_SLOTPOWER_ALL_TRACES_ENABLED)
# **RFMXLTE\_ATTR\_SLOTPOWER\_MEASUREMENT\_ENABLED**

|**Data Type:**|int32|
| :- | :- |
|**Access:**|read/write|
|**Functions:**|RFmxLTE\_SetAttributeI32<br>RFmxLTE\_GetAttributeI32|
|**Description:**|Specifies whether to enable the SlotPower measurement.<br><br>You do not need to use a selector string to configure or read this attribute for the default signal instance. Refer to the Selector Strings topic for information about the string syntax for named signals.<br><br>The default value is RFMXLTE\_VAL\_FALSE.<br><br>Get Function: RFmxLTE\_SlotPowerGetMeasurementEnabled<br>Set Function: RFmxLTE\_SlotPowerSetMeasurementEnabled|

# **RFMXLTE\_ATTR\_SLOTPOWER\_MEASUREMENT\_OFFSET**

|**Data Type:**|int32|
| :- | :- |
|**Access:**|read/write|
|**Functions:**|RFmxLTE\_SetAttributeI32<br>RFmxLTE\_GetAttributeI32|
|**Description:**|Specifies the measurement offset to skip from the frame boundary or the marker (external trigger) location. This value is expressed in subframe.<br><br>You do not need to use a selector string to configure or read this attribute for the default signal instance. Refer to the Selector Strings topic for information about the string syntax for named signals.<br><br>The default value is 0.<br><br>Get Function: RFmxLTE\_SlotPowerGetMeasurementOffset<br>Set Function: RFmxLTE\_SlotPowerSetMeasurementOffset|

# **RFMXLTE\_ATTR\_SLOTPOWER\_MEASUREMENT\_LENGTH**

|**Data Type:**|int32|
| :- | :- |
|**Access:**|read/write|
|**Functions:**|RFmxLTE\_SetAttributeI32<br>RFmxLTE\_GetAttributeI32|
|**Description:**|Specifies the number of subframes to be measured. This value is expressed in subframe.<br><br>You do not need to use a selector string to configure or read this attribute for the default signal instance. Refer to the Selector Strings topic for information about the string syntax for named signals.<br><br>The default value is 10.<br><br>Get Function: RFmxLTE\_SlotPowerGetMeasurementLength<br>Set Function: RFmxLTE\_SlotPowerSetMeasurementLength|

# **RFMXLTE\_ATTR\_SLOTPOWER\_COMMON\_CLOCK\_SOURCE\_ENABLED**

|**Data Type:**|int32|
| :- | :- |
|**Access:**|read/write|
|**Functions:**|RFmxLTE\_SetAttributeI32<br>RFmxLTE\_GetAttributeI32|
|**Description:**|Specifies whether the same Reference Clock is used for the local oscillator and the digital-to-analog converter in the transmitter. When the same Reference Clock is used, the carrier frequency offset is proportional to Sample Clock error.<br><br>You do not need to use a selector string to configure or read this attribute for the default signal instance. Refer to the Selector Strings topic for information about the string syntax for named signals.<br><br>The default value is RFMXLTE\_VAL\_SLOTPOWER\_COMMON\_CLOCK\_SOURCE\_ENABLED\_TRUE.<br><br>Get Function: RFmxLTE\_SlotPowerGetCommonClockSourceEnabled<br>Set Function: RFmxLTE\_SlotPowerSetCommonClockSourceEnabled|
|**Values:**||

|RFMXLTE\_VAL\_SLOTPOWER\_COMMON\_CLOCK\_SOURCE\_ENABLED\_FALSE (0)|The Sample Clock error is estimated independently. |
| :- | :- |
|RFMXLTE\_VAL\_SLOTPOWER\_COMMON\_CLOCK\_SOURCE\_ENABLED\_TRUE (1)|The Sample Clock error is estimated from carrier frequency offset. |

|||
| :- | :- |

# **RFMXLTE\_ATTR\_SLOTPOWER\_SPECTRUM\_INVERTED**

|**Data Type:**|int32|
| :- | :- |
|**Access:**|read/write|
|**Functions:**|RFmxLTE\_SetAttributeI32<br>RFmxLTE\_GetAttributeI32|
|**Description:**|Specifies whether the spectrum of the measured signal is inverted. The inversion happens when the I and the Q components of the baseband complex signal are swapped.<br><br>You do not need to use a selector string to configure or read this attribute for the default signal instance. Refer to the Selector Strings topic for information about the string syntax for named signals.<br><br>The default value is RFMXLTE\_VAL\_SLOTPOWER\_SPECTRUM\_INVERTED\_FALSE.<br><br>Get Function: RFmxLTE\_SlotPowerGetSpectrumInverted<br>Set Function: RFmxLTE\_SlotPowerSetSpectrumInverted|
|**Values:**||

|RFMXLTE\_VAL\_SLOTPOWER\_SPECTRUM\_INVERTED\_FALSE (0)|The spectrum of the measured signal is not inverted. |
| :- | :- |
|RFMXLTE\_VAL\_SLOTPOWER\_SPECTRUM\_INVERTED\_TRUE (1)|The measured signal is inverted and the measurement corrects the signal by swapping the I and the Q components. |

|||
| :- | :- |

# **RFMXLTE\_ATTR\_SLOTPOWER\_ALL\_TRACES\_ENABLED**

|**Data Type:**|int32|
| :- | :- |
|**Access:**|read/write|
|**Functions:**|RFmxLTE\_SetAttributeI32<br>RFmxLTE\_GetAttributeI32|
|**Description:**|Specifies whether to enable the traces to be stored and retrieved after performing the SlotPower measurement.<br><br>You do not need to use a selector string to configure or read this attribute for the default signal instance. Refer to the Selector Strings topic for information about the string syntax for named signals.<br><br>The default value is RFMXLTE\_VAL\_FALSE.<br><br>Get Function: RFmxLTE\_SlotPowerGetAllTracesEnabled<br>Set Function: RFmxLTE\_SlotPowerSetAllTracesEnabled|


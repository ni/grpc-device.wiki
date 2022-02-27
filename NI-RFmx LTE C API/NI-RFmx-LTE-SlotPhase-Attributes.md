# SlotPhase Attributes
  - [**RFMXLTE\_ATTR\_SLOTPHASE\_MEASUREMENT\_ENABLED**](#RFMXLTE_ATTR_SLOTPHASE_MEASUREMENT_ENABLED)
  - [**RFMXLTE\_ATTR\_SLOTPHASE\_SYNCHRONIZATION\_MODE**](#RFMXLTE_ATTR_SLOTPHASE_SYNCHRONIZATION_MODE)
  - [**RFMXLTE\_ATTR\_SLOTPHASE\_MEASUREMENT\_OFFSET**](#RFMXLTE_ATTR_SLOTPHASE_MEASUREMENT_OFFSET)
  - [**RFMXLTE\_ATTR\_SLOTPHASE\_MEASUREMENT\_LENGTH**](#RFMXLTE_ATTR_SLOTPHASE_MEASUREMENT_LENGTH)
  - [**RFMXLTE\_ATTR\_SLOTPHASE\_EXCLUSION\_PERIOD\_ENABLED**](#RFMXLTE_ATTR_SLOTPHASE_EXCLUSION_PERIOD_ENABLED)
  - [**RFMXLTE\_ATTR\_SLOTPHASE\_COMMON\_CLOCK\_SOURCE\_ENABLED**](#RFMXLTE_ATTR_SLOTPHASE_COMMON_CLOCK_SOURCE_ENABLED)
  - [**RFMXLTE\_ATTR\_SLOTPHASE\_SPECTRUM\_INVERTED**](#RFMXLTE_ATTR_SLOTPHASE_SPECTRUM_INVERTED)
  - [**RFMXLTE\_ATTR\_SLOTPHASE\_ALL\_TRACES\_ENABLED**](#RFMXLTE_ATTR_SLOTPHASE_ALL_TRACES_ENABLED)
  - [**Results**](#slotphase-results)
    - [**RFMXLTE\_ATTR\_SLOTPHASE\_RESULTS\_MAXIMUM\_PHASE\_DISCONTINUITY**](#RFMXLTE_ATTR_SLOTPHASE_RESULTS_MAXIMUM_PHASE_DISCONTINUITY)
# **RFMXLTE\_ATTR\_SLOTPHASE\_MEASUREMENT\_ENABLED**

|**Data Type:**|int32|
| :- | :- |
|**Access:**|read/write|
|**Functions:**|RFmxLTE\_SetAttributeI32<br>RFmxLTE\_GetAttributeI32|
|**Description:**|Specifies whether to enable the SlotPhase measurement.<br><br>You do not need to use a selector string to configure or read this attribute for the default signal instance. Refer to the Selector Strings topic for information about the string syntax for named signals.<br><br>The default value is RFMXLTE\_VAL\_FALSE.<br><br>Get Function: RFmxLTE\_SlotPhaseGetMeasurementEnabled<br>Set Function: RFmxLTE\_SlotPhaseSetMeasurementEnabled|

# **RFMXLTE\_ATTR\_SLOTPHASE\_SYNCHRONIZATION\_MODE**

|**Data Type:**|int32|
| :- | :- |
|**Access:**|read/write|
|**Functions:**|RFmxLTE\_SetAttributeI32<br>RFmxLTE\_GetAttributeI32|
|**Description:**|Specifies whether the measurement is performed from the frame or the slot boundary.<br><br>You do not need to use a selector string to configure or read this attribute for the default signal instance. Refer to the Selector Strings topic for information about the string syntax for named signals.<br><br>The default value is RFMXLTE\_VAL\_SLOTPHASE\_SYNCHRONIZATION\_MODE\_FRAME.<br><br>Get Function: RFmxLTE\_SlotPhaseGetSynchronizationMode<br>Set Function: RFmxLTE\_SlotPhaseSetSynchronizationMode|
|**Values:**||

|RFMXLTE\_VAL\_SLOTPHASE\_SYNCHRONIZATION\_MODE\_FRAME (0)|The frame boundary in the acquired signal is detected, and the measurement is performed over the number of slots specified by the RFMXLTE\_ATTR\_SLOTPHASE\_MEASUREMENT\_LENGTH attribute, starting at the offset from the boundary specified by the RFMXLTE\_ATTR\_SLOTPHASE\_MEASUREMENT\_OFFSET attribute. When the RFMXLTE\_ATTR\_TRIGGER\_TYPE attribute is set to Digital, the measurement expects a trigger at the frame boundary. |
| :- | :- |
|RFMXLTE\_VAL\_SLOTPHASE\_SYNCHRONIZATION\_MODE\_SLOT (1)|The slot boundary in the acquired signal is detected, and the measurement is performed over the number of slots specified by the RFMXLTE\_ATTR\_SLOTPHASE\_MEASUREMENT\_LENGTH attribute, starting at the offset from the boundary specified by the RFMXLTE\_ATTR\_SLOTPHASE\_MEASUREMENT\_OFFSET attribute. When the RFMXLTE\_ATTR\_TRIGGER\_TYPE attribute is set to Digital, the measurement expects a trigger at any slot boundary. |

|||
| :- | :- |

# **RFMXLTE\_ATTR\_SLOTPHASE\_MEASUREMENT\_OFFSET**

|**Data Type:**|int32|
| :- | :- |
|**Access:**|read/write|
|**Functions:**|RFmxLTE\_SetAttributeI32<br>RFmxLTE\_GetAttributeI32|
|**Description:**|Specifies the measurement offset to skip from the synchronization boundary. This value is expressed in slots. The synchronization boundary is specified by the RFMXLTE\_ATTR\_SLOTPHASE\_SYNCHRONIZATION\_MODE attribute.<br><br>You do not need to use a selector string to configure or read this attribute for the default signal instance. Refer to the Selector Strings topic for information about the string syntax for named signals.<br><br>The default value is 0. Valid values are 0 to 19, inclusive.<br><br>Get Function: RFmxLTE\_SlotPhaseGetMeasurementOffset<br>Set Function: RFmxLTE\_SlotPhaseSetMeasurementOffset|

# **RFMXLTE\_ATTR\_SLOTPHASE\_MEASUREMENT\_LENGTH**

|**Data Type:**|int32|
| :- | :- |
|**Access:**|read/write|
|**Functions:**|RFmxLTE\_SetAttributeI32<br>RFmxLTE\_GetAttributeI32|
|**Description:**|Specifies the number of slots to be measured. This value is expressed in slots.<br><br>You do not need to use a selector string to configure or read this attribute for the default signal instance. Refer to the Selector Strings topic for information about the string syntax for named signals.<br><br>The default value is 20.<br><br>Get Function: RFmxLTE\_SlotPhaseGetMeasurementLength<br>Set Function: RFmxLTE\_SlotPhaseSetMeasurementLength|

# **RFMXLTE\_ATTR\_SLOTPHASE\_EXCLUSION\_PERIOD\_ENABLED**

|**Data Type:**|int32|
| :- | :- |
|**Access:**|read/write|
|**Functions:**|RFmxLTE\_SetAttributeI32<br>RFmxLTE\_GetAttributeI32|
|**Description:**|Specifies whether to exclude some portions of the slots when calculating the phase. This attribute is applicable only when there is a power change at the slot boundary. Refer to section 6.5.2.1A of the 3GPP 36.521-1 specification for more information about the exclusion.<br><br>You do not need to use a selector string to configure or read this attribute for the default signal instance. Refer to the Selector Strings topic for information about the string syntax for named signals.<br><br>The default value is RFMXLTE\_VAL\_SLOTPHASE\_EXCLUSION\_PERIOD\_ENABLED\_TRUE.<br><br>Get Function: RFmxLTE\_SlotPhaseGetExclusionPeriodEnabled<br>Set Function: RFmxLTE\_SlotPhaseSetExclusionPeriodEnabled|
|**Values:**||

|RFMXLTE\_VAL\_SLOTPHASE\_EXCLUSION\_PERIOD\_ENABLED\_FALSE (0)|Phase is calculated on complete slots. |
| :- | :- |
|RFMXLTE\_VAL\_SLOTPHASE\_EXCLUSION\_PERIOD\_ENABLED\_TRUE (1)|Phase is calculated on truncated slots. The power changes at the slot boundaries are detected by the measurement, and the defined 3GPP specification period is excluded from the slots being measured. |

|||
| :- | :- |

# **RFMXLTE\_ATTR\_SLOTPHASE\_COMMON\_CLOCK\_SOURCE\_ENABLED**

|**Data Type:**|int32|
| :- | :- |
|**Access:**|read/write|
|**Functions:**|RFmxLTE\_SetAttributeI32<br>RFmxLTE\_GetAttributeI32|
|**Description:**|Specifies whether the same Reference Clock is used for local oscillator and the digital-to-analog converter. When the same Reference Clock is used, the carrier frequency offset is proportional to Sample Clock error.<br><br>You do not need to use a selector string to configure or read this attribute for the default signal instance. Refer to the Selector Strings topic for information about the string syntax for named signals.<br><br>The default value is RFMXLTE\_VAL\_SLOTPHASE\_COMMON\_CLOCK\_SOURCE\_ENABLED\_TRUE.<br><br>Get Function: RFmxLTE\_SlotPhaseGetCommonClockSourceEnabled<br>Set Function: RFmxLTE\_SlotPhaseSetCommonClockSourceEnabled|
|**Values:**||

|RFMXLTE\_VAL\_SLOTPHASE\_COMMON\_CLOCK\_SOURCE\_ENABLED\_FALSE (0)|The Sample Clock error is estimated independently. |
| :- | :- |
|RFMXLTE\_VAL\_SLOTPHASE\_COMMON\_CLOCK\_SOURCE\_ENABLED\_TRUE (1)|The Sample Clock error is estimated from carrier frequency offset. |

|||
| :- | :- |

# **RFMXLTE\_ATTR\_SLOTPHASE\_SPECTRUM\_INVERTED**

|**Data Type:**|int32|
| :- | :- |
|**Access:**|read/write|
|**Functions:**|RFmxLTE\_SetAttributeI32<br>RFmxLTE\_GetAttributeI32|
|**Description:**|Specifies whether the spectrum of the measured signal is inverted. The inversion happens when the I and the Q components of the baseband complex signal are swapped.<br><br>You do not need to use a selector string to configure or read this attribute for the default signal instance. Refer to the Selector Strings topic for information about the string syntax for named signals.<br><br>The default value is RFMXLTE\_VAL\_SLOTPHASE\_SPECTRUM\_INVERTED\_FALSE.<br><br>Get Function: RFmxLTE\_SlotPhaseGetSpectrumInverted<br>Set Function: RFmxLTE\_SlotPhaseSetSpectrumInverted|
|**Values:**||

|RFMXLTE\_VAL\_SLOTPHASE\_SPECTRUM\_INVERTED\_FALSE (0)|The spectrum of the measured signal is not inverted. |
| :- | :- |
|RFMXLTE\_VAL\_SLOTPHASE\_SPECTRUM\_INVERTED\_TRUE (1)|The measured signal is inverted and the measurement corrects the signal by swapping the I and the Q components. |

|||
| :- | :- |

# **RFMXLTE\_ATTR\_SLOTPHASE\_ALL\_TRACES\_ENABLED**

|**Data Type:**|int32|
| :- | :- |
|**Access:**|read/write|
|**Functions:**|RFmxLTE\_SetAttributeI32<br>RFmxLTE\_GetAttributeI32|
|**Description:**|Specifies whether to enable the traces to be stored and retrieved after performing the SlotPhase measurement.<br><br>You do not need to use a selector string to configure or read this attribute for the default signal instance. Refer to the Selector Strings topic for information about the string syntax for named signals.<br><br>The default value is RFMXLTE\_VAL\_FALSE.<br><br>Get Function: RFmxLTE\_SlotPhaseGetAllTracesEnabled<br>Set Function: RFmxLTE\_SlotPhaseSetAllTracesEnabled|

# Slotphase Results

# **RFMXLTE\_ATTR\_SLOTPHASE\_RESULTS\_MAXIMUM\_PHASE\_DISCONTINUITY**

|**Data Type:**|float64|
| :- | :- |
|**Access:**|read only|
|**Functions:**|RFmxLTE\_GetAttributeF64|
|**Description:**|Returns the maximum value of phase difference at the slot boundaries within the RFMXLTE\_ATTR\_SLOTPHASE\_MEASUREMENT\_LENGTH. This values is expressed in degrees.<br><br>Use 'carrier(k)' or 'subblock(n)/carrier(k)' as the selector string to read this attribute.<br><br>Get Function: RFmxLTE\_SlotPhaseGetResultsMaximumPhaseDiscontinuity|


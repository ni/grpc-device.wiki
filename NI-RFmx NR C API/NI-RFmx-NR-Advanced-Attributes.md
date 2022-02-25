# Advanced Attributes
  - [**RFMXNR\_ATTR\_ACQUISITION\_BANDWIDTH\_OPTIMIZATION\_ENABLED**](#RFMXNR_ATTR_ACQUISITION_BANDWIDTH_OPTIMIZATION_ENABLED)
  - [**RFMXNR\_ATTR\_TRANSMITTER\_ARCHITECTURE**](#RFMXNR_ATTR_TRANSMITTER_ARCHITECTURE)
  - [**RFMXNR\_ATTR\_PHASE\_COMPENSATION**](#RFMXNR_ATTR_PHASE_COMPENSATION)
  - [**RFMXNR\_ATTR\_REFERENCE\_GRID\_ALIGNMENT\_MODE**](#RFMXNR_ATTR_REFERENCE_GRID_ALIGNMENT_MODE)
  - [**RFMXNR\_ATTR\_GRID\_SIZE\_MODE**](#RFMXNR_ATTR_GRID_SIZE_MODE)
  - [**RFMXNR\_ATTR\_LIMITED\_CONFIGURATION\_CHANGE**](#RFMXNR_ATTR_LIMITED_CONFIGURATION_CHANGE)
# **RFMXNR\_ATTR\_ACQUISITION\_BANDWIDTH\_OPTIMIZATION\_ENABLED**

|**Data Type:**|int32|
| :- | :- |
|**Access:**|read/write|
|**Functions:**|RFmxNR\_SetAttributeI32<br>RFmxNR\_GetAttributeI32|
|**Description:**|Specifies whether RFmx optimizes the acquisition bandwidth. This may cause acquisition center frequency or local oscillator (LO) to be placed at different position than you configured.<br><br>You do not need to use a selector string to configure or read this attribute for the default signal instance. Refer to the Selector Strings topic for information about the string syntax for named signals.<br><br>The default value is RFMXNR\_VAL\_ACQUISITION\_BANDWIDTH\_OPTIMIZATION\_ENABLED\_FALSE.<br><br>Get Function: RFmxNR\_GetAcquisitionBandwidthOptimizationEnabled<br>Set Function: RFmxNR\_SetAcquisitionBandwidthOptimizationEnabled|
|**Values:**||

|RFMXNR\_VAL\_ACQUISITION\_BANDWIDTH\_OPTIMIZATION\_ENABLED\_FALSE (0)|RFmx does not optimize acquisition bandwidth and will be based on the Nyquist criterion. The value of the acquisition center frequency is the same as the value of the Center Frequency that you configure. |
| :- | :- |
|RFMXNR\_VAL\_ACQUISITION\_BANDWIDTH\_OPTIMIZATION\_ENABLED\_TRUE (1)|RFmx positions the acquisition center frequency to acquire the least bandwidth based on the configuration and span needed for the measurement. This helps in reducing the amount of data to process for the measurement, thus improving the speed. However this might cause the LO to be positioned at a non-dc subcarrier position, hence the measurement sensitive to it should have this attribute disabled. |

|||
| :- | :- |

# **RFMXNR\_ATTR\_TRANSMITTER\_ARCHITECTURE**

|**Data Type:**|int32|
| :- | :- |
|**Access:**|read/write|
|**Functions:**|RFmxNR\_SetAttributeI32<br>RFmxNR\_GetAttributeI32|
|**Description:**|Specifies the RF architecture at the transmitter, whether each component carriers have a separate LO or one common LO for the entire subblock.<br><br>You do not need to use a selector string to configure or read this attribute for the default signal instance. Refer to the Selector Strings topic for information about the string syntax for named signals.<br><br>The default value is RFMXNR\_VAL\_TRANSMITTER\_ARCHITECTURE\_LO\_PER\_SUBBLOCK.<br><br>Get Function: RFmxNR\_GetTransmitterArchitecture<br>Set Function: RFmxNR\_SetTransmitterArchitecture|
|**Values:**||

|RFMXNR\_VAL\_TRANSMITTER\_ARCHITECTURE\_LO\_PER\_COMPONENT\_CARRIER (0)|The Carrier IQ Origin Offset Mean (dBc) and the In-Band Emission Margin (dB) are calculated as the LO per Component Carrier, the Subblock IQ Origin Offset Mean (dBc) and the Subblock In-Band Emission Margin (dB) will not be returned. |
| :- | :- |
|RFMXNR\_VAL\_TRANSMITTER\_ARCHITECTURE\_LO\_PER\_SUBBLOCK (1)|The Subblock IQ Origin Offset Mean (dBc) and the Subblock In-Band Emission Margin (dB) are calculated as the LO per Subblock, the Carrier IQ Origin Offset Mean (dBc), and the In-Band Emission Margin (dB) will be NaN. In the case of a single carrier, the measurement returns the same value of IQ Origin Offset and In-Band Emission Margin for both components carrier and subblock results. |

|||
| :- | :- |

# **RFMXNR\_ATTR\_PHASE\_COMPENSATION**

|**Data Type:**|int32|
| :- | :- |
|**Access:**|read/write|
|**Functions:**|RFmxNR\_SetAttributeI32<br>RFmxNR\_GetAttributeI32|
|**Description:**|Specifies whether phase compensation is disabled, auto-set by the measurement or set by the you.<br><br>You do not need to use a selector string to configure or read this attribute for the default signal instance. Refer to the Selector Strings topic for information about the string syntax for the named signals.<br><br>The default value is RFMXNR\_VAL\_PHASE\_COMPENSATION\_DISABLED.<br><br>Get Function: RFmxNR\_GetPhaseCompensation<br>Set Function: RFmxNR\_SetPhaseCompensation|
|**Values:**||

|RFMXNR\_VAL\_PHASE\_COMPENSATION\_DISABLED (0)|No phase compensation is applied on the signal. |
| :- | :- |
|RFMXNR\_VAL\_PHASE\_COMPENSATION\_AUTO (1)|Phase compensation is applied on the signal using value of Center Frequency attribute as the phase compensation frequency. |
|RFMXNR\_VAL\_PHASE\_COMPENSATION\_USER\_DEFINED (2)|Phase compensation is applied on the signal using value of RFMXNR\_ATTR\_PHASE\_COMPENSATION\_FREQUENCY attribute. |

|||
| :- | :- |

# **RFMXNR\_ATTR\_REFERENCE\_GRID\_ALIGNMENT\_MODE**

|**Data Type:**|int32|
| :- | :- |
|**Access:**|read/write|
|**Functions:**|RFmxNR\_SetAttributeI32<br>RFmxNR\_GetAttributeI32|
|**Description:**|Specifies whether to align the bandwidthparts and the SSB in a component carrier to a reference resource grid automatically or manually.<br><br>You do not need to use a selector string to configure or read this attribute for the default signal instance. Refer to the Selector Strings topic for information about the string syntax for the named signals.<br><br>The default value is RFMXNR\_VAL\_REFERENCE\_GRID\_ALIGNMENT\_MODE\_AUTO.<br><br>Get Function: RFmxNR\_GetReferenceGridAlignmentMode<br>Set Function: RFmxNR\_SetReferenceGridAlignmentMode|
|**Values:**||

|RFMXNR\_VAL\_REFERENCE\_GRID\_ALIGNMENT\_MODE\_MANUAL (0)|The subcarrier spacing of the reference resource grid and the grid start of each bandwidthpart is user specified. Center of subcarrier 0 in common resource block 0 of the reference resource grid is considered as Reference Point A. |
| :- | :- |
|RFMXNR\_VAL\_REFERENCE\_GRID\_ALIGNMENT\_MODE\_AUTO (1)|The subcarrier spacing of the reference resource grid is determined by the largest subcarrier spacing among the configured bandwidthparts and the SSB. The grid start of each bandwidthpart and the SSB is computed by minimizing k0 to {0, +6} subcarriers. |

|||
| :- | :- |

# **RFMXNR\_ATTR\_GRID\_SIZE\_MODE**

|**Data Type:**|int32|
| :- | :- |
|**Access:**|read/write|
|**Functions:**|RFmxNR\_SetAttributeI32<br>RFmxNR\_GetAttributeI32|
|**Description:**|Specifies whether to set the grid size of all BWPs and SSB in a component carrier automatically or manually.<br><br>When you set this attribute to Auto, the grid size is set equal to the maximum transmission bandwidth specified in the 3GPP specification. <br><br>You do not need to use a selector string to configure or read this attribute for the default signal instance. Refer to the Selector Strings topic for information about the string syntax for the named signals.<br><br>The default value is RFMXNR\_VAL\_GRID\_SIZE\_MODE\_AUTO.<br><br>Get Function: RFmxNR\_GetGridSizeMode<br>Set Function: RFmxNR\_SetGridSizeMode|
|**Values:**||

|RFMXNR\_VAL\_GRID\_SIZE\_MODE\_MANUAL (0)|The grid size is user specified. |
| :- | :- |
|RFMXNR\_VAL\_GRID\_SIZE\_MODE\_AUTO (1)|The grid size is set equal to the maximum transmission bandwidth specified by the 3GPP specification. |

|||
| :- | :- |

# **RFMXNR\_ATTR\_LIMITED\_CONFIGURATION\_CHANGE**

|**Data Type:**|int32|
| :- | :- |
|**Access:**|read/write|
|**Functions:**|RFmxNR\_SetAttributeI32<br>RFmxNR\_GetAttributeI32|
|**Description:**|Specifies the set of attributes that are considered by RFmx in the locked signal configuration state.<br><br>If your test system performs the same measurement at different selected ports, multiple frequencies and/or power levels repeatedly, enabling this attribute can help achieve faster measurements. When you set this attribute to a value other than Disabled, the RFmx driver will use an optimized code path and skip some checks. Because RFmx skips some checks when you use this attribute, you need to be aware of the limitations of this feature, which are listed in the Limitations of the RFMXNR\_ATTR\_LIMITED\_CONFIGURATION\_CHANGE Attribute topic. <br><br>You can also use this attribute to lock a specific instrument configuration for a signal so that every time that you initiate the signal, RFmx applies the RFmxInstr attributes from a locked configuration.<br><br>NI recommends you use this attribute in conjunction with named signal configurations. Create named signal configurations for each measurement configuration in your test program and set this attribute to a value other than Disabled for one or more of the named signal configurations. This allows RFmx to precompute the acquisition settings for your measurement configurations and re-use the precomputed settings each time you initiate the measurement. You do not need to use this attribute if you create named signals for all the measurement configurations in your test program during test sequence initialization and do not change any RFInstr or personality attributes while testing each device under test. RFmx automatically optimizes that use case.<br><br>Specify the named signal configuration you are setting this attribute in the selector string input. You do not need to use a selector string to configure or read this attribute for the default signal instance. Refer to the Selector Strings topic for information about the string syntax for named signals.<br><br>The default value is RFMXNR\_VAL\_LIMITED\_CONFIGURATION\_CHANGE\_DISABLED.<br><br>Get Function: RFmxNR\_GetLimitedConfigurationChange<br>Set Function: RFmxNR\_SetLimitedConfigurationChange|
|**Values:**||

|RFMXNR\_VAL\_LIMITED\_CONFIGURATION\_CHANGE\_DISABLED (0)|This is the normal mode of RFmx operation. All configuration changes in RFmxInstr attributes or in personality attributes will be applied during RFmx Commit. |
| :- | :- |
|RFMXNR\_VAL\_LIMITED\_CONFIGURATION\_CHANGE\_NO\_CHANGE (1)|Signal configuration is locked after the first Commit of the named signal configuration. Any configuration change thereafter either in RFmxInstr attributes or personality attributes will not be considered by subsequent RFmx Commits or Initiates of this signal. Use No Change if you have created named signal configurations for all measurement configurations but are setting some RFmxInstr attributes. Refer to the Limitations of the Limited Configuration Change Attribute topic for more details about the limitations of using this mode. |
|RFMXNR\_VAL\_LIMITED\_CONFIGURATION\_CHANGE\_FREQUENCY (2)|Signal configuration, other than center frequency and external attenuation, is locked after first Commit of the named signal configuration. Thereafter, only the Center Frequency and RFMXNR\_ATTR\_EXTERNAL\_ATTENUATION attribute value changes will be considered by subsequent driver Commits or Initiates of this signal. Refer to the Limitations of the Limited Configuration Change Attribute topic for more details about the limitations of using this mode. |
|RFMXNR\_VAL\_LIMITED\_CONFIGURATION\_CHANGE\_REFERENCE\_LEVEL (3)|Signal configuration, other than the reference level, is locked after first Commit of the named signal configuration. Thereafter only the RFMXNR\_ATTR\_REFERENCE\_LEVEL attribute value change will be considered by subsequent driver Commits or Initiates of this signal. If you have configured this signal to use an IQ Power Edge Trigger, NI recommends that you set the RFMXNR\_ATTR\_IQ\_POWER\_EDGE\_TRIGGER\_LEVEL\_TYPE to RFMXNR\_VAL\_IQ\_POWER\_EDGE\_TRIGGER\_LEVEL\_TYPE\_RELATIVE so that the trigger level is automatically adjusted as you adjust the reference level. Refer to the Limitations of the Limited Configuration Change Attribute topic for more details about the limitations of using this mode. |
|RFMXNR\_VAL\_LIMITED\_CONFIGURATION\_CHANGE\_FREQUENCY\_AND\_REFERENCE\_LEVEL (4)|Signal configuration, other than center frequency, reference level, and external attenuation, is locked after first Commit of the named signal configuration. Thereafter only Center Frequency, RFMXNR\_ATTR\_REFERENCE\_LEVEL, and RFMXNR\_ATTR\_EXTERNAL\_ATTENUATION attribute value changes will be considered by subsequent driver Commits or Initiates of this signal. If you have configured this signal to use an IQ Power Edge Trigger, NI recommends you set the RFMXNR\_ATTR\_IQ\_POWER\_EDGE\_TRIGGER\_LEVEL\_TYPE to RFMXNR\_VAL\_IQ\_POWER\_EDGE\_TRIGGER\_LEVEL\_TYPE\_RELATIVE so that the trigger level is automatically adjusted as you adjust the reference level. Refer to the Limitations of the Limited Configuration Change Attribute topic for more details about the limitations of using this mode. |
|RFMXNR\_VAL\_LIMITED\_CONFIGURATION\_CHANGE\_SELECTED\_PORTS\_FREQUENCY\_AND\_REFERENCE\_LEVEL (5)|Signal configuration, other than selected ports, center frequency, reference level, external attenuation, and RFInstr configuration, is locked after first Commit or Initiate of the named signal configuration. Thereafter only Selected Ports, Center Frequency, RFMXNR\_ATTR\_REFERENCE\_LEVEL, and RFMXNR\_ATTR\_EXTERNAL\_ATTENUATION attribute value changes will be considered by subsequent driver Commits or Initiates of this signal. If you have configured this signal to use an IQ Power Edge Trigger, NI recommends you set the RFMXNR\_ATTR\_IQ\_POWER\_EDGE\_TRIGGER\_LEVEL\_TYPE to Relative so that the trigger level is automatically adjusted as you adjust the reference level. Refer to the Limitations of the Limited Configuration Change Attribute topic for more details about the limitations of using this mode. |

|||
| :- | :- |


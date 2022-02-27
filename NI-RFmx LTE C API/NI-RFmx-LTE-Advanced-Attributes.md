# Advanced Attributes
  - [**RFMXLTE\_ATTR\_AUTO\_LEVEL\_INITIAL\_REFERENCE\_LEVEL**](#RFMXLTE_ATTR_AUTO_LEVEL_INITIAL_REFERENCE_LEVEL)
  - [**RFMXLTE\_ATTR\_ACQUISITION\_BANDWIDTH\_OPTIMIZATION\_ENABLED**](#RFMXLTE_ATTR_ACQUISITION_BANDWIDTH_OPTIMIZATION_ENABLED)
  - [**RFMXLTE\_ATTR\_TRANSMITTER\_ARCHITECTURE**](#RFMXLTE_ATTR_TRANSMITTER_ARCHITECTURE)
  - [**RFMXLTE\_ATTR\_LIMITED\_CONFIGURATION\_CHANGE**](#RFMXLTE_ATTR_LIMITED_CONFIGURATION_CHANGE)
  - [**RFMXLTE\_ATTR\_CENTER\_FREQUENCY\_FOR\_LIMITS**](#RFMXLTE_ATTR_CENTER_FREQUENCY_FOR_LIMITS)
# **RFMXLTE\_ATTR\_AUTO\_LEVEL\_INITIAL\_REFERENCE\_LEVEL**

|**Data Type:**|float64|
| :- | :- |
|**Access:**|read/write|
|**Functions:**|RFmxLTE\_SetAttributeF64<br>RFmxLTE\_GetAttributeF64|
|**Description:**|Specifies the initial reference level that the RFmxLTE\_AutoLevel function uses to estimate the peak power of the input signal. This value is expressed in dBm.<br><br>You do not need to use a selector string to configure or read this attribute for the default signal instance. Refer to the Selector Strings topic for information about the string syntax for named signals.<br><br>The default value is 30.<br><br>Get Function: RFmxLTE\_GetAutoLevelInitialReferenceLevel<br>Set Function: RFmxLTE\_SetAutoLevelInitialReferenceLevel|

# **RFMXLTE\_ATTR\_ACQUISITION\_BANDWIDTH\_OPTIMIZATION\_ENABLED**

|**Data Type:**|int32|
| :- | :- |
|**Access:**|read/write|
|**Functions:**|RFmxLTE\_SetAttributeI32<br>RFmxLTE\_GetAttributeI32|
|**Description:**|Specifies whether RFmx optimizes the acquisition bandwidth. This may cause acquisition center frequency or local oscillator (LO) to be placed at different position than you configured.<br><br>You do not need to use a selector string to configure or read this attribute for the default signal instance. Refer to the Selector Strings topic for information about the string syntax for named signals.<br><br>Refer to the Acquisition Bandwidth Optimization Enabled topic for more information.<br><br>The default value is RFMXLTE\_VAL\_ACQUISITION\_BANDWIDTH\_OPTIMIZATION\_ENABLED\_TRUE.<br><br>Get Function: RFmxLTE\_GetAcquisitionBandwidthOptimizationEnabled<br>Set Function: RFmxLTE\_SetAcquisitionBandwidthOptimizationEnabled|
|**Values:**||

|RFMXLTE\_VAL\_ACQUISITION\_BANDWIDTH\_OPTIMIZATION\_ENABLED\_FALSE (0)|The RFmx does not optimize acquisition bandwidth and will be based on the Nyquist criterion. The value of the acquisition center frequency is the same as the value of the Center Frequency that you configure. |
| :- | :- |
|RFMXLTE\_VAL\_ACQUISITION\_BANDWIDTH\_OPTIMIZATION\_ENABLED\_TRUE (1)|The RFmx positions the acquisition center frequency to acquire the least bandwidth based on the configuration and span needed for the measurement. This helps in reducing the amount of data to process for the measurement, thus improving the speed. However this might cause the LO to be positioned at a non-dc subcarrier position, hence the measurement sensitive to it should have this attribute disabled. |

|||
| :- | :- |

# **RFMXLTE\_ATTR\_TRANSMITTER\_ARCHITECTURE**

|**Data Type:**|int32|
| :- | :- |
|**Access:**|read/write|
|**Functions:**|RFmxLTE\_SetAttributeI32<br>RFmxLTE\_GetAttributeI32|
|**Description:**|Specifies the RF architecture at the transmitter in case of a multicarrier. 3GPP defines different options, each component carriers within a subblock can have separate LO or one common LO for an entire subblock. Based upon the selected option, the additional results are calculated.<br><br>The measurement ignores this attribute when you set the RFMXLTE\_ATTR\_LINK\_DIRECTION attribute to RFMXLTE\_VAL\_LINK\_DIRECTION\_DOWNLINK.<br><br>You do not need to use a selector string to configure or read this attribute for the default signal instance. Refer to the Selector Strings topic for information about the string syntax for named signals.<br><br>The default value is RFMXLTE\_VAL\_TRANSMITTER\_ARCHITECTURE\_LO\_PER\_COMPONENT\_CARRIER.<br><br>Get Function: RFmxLTE\_GetTransmitterArchitecture<br>Set Function: RFmxLTE\_SetTransmitterArchitecture|
|**Values:**||

|RFMXLTE\_VAL\_TRANSMITTER\_ARCHITECTURE\_LO\_PER\_COMPONENT\_CARRIER (0)|IQ impairments and In-band emission are calculated per component carrier. |
| :- | :- |
|RFMXLTE\_VAL\_TRANSMITTER\_ARCHITECTURE\_LO\_PER\_SUBBLOCK (1)|Additional subblock based results such as Subblock IQ Offset and Subblock In band emission are calculated apart from per carrier results. |

|||
| :- | :- |

# **RFMXLTE\_ATTR\_LIMITED\_CONFIGURATION\_CHANGE**

|**Data Type:**|int32|
| :- | :- |
|**Access:**|read/write|
|**Functions:**|RFmxLTE\_SetAttributeI32<br>RFmxLTE\_GetAttributeI32|
|**Description:**|Specifies the set of attributes that are considered by RFmx in the locked signal configuration state.<br><br>If your test system performs the same measurement at different selected ports, multiple frequencies and/or power levels repeatedly, enabling this attribute can help achieve faster measurements. When you set this attribute to a value other than Disabled, the RFmx will use an optimized code path and skip some checks. Because RFmx skips some checks when you use this attribute, you need to be aware of the limitations of this feature, which are listed in the Limitations of the RFMXLTE\_ATTR\_LIMITED\_CONFIGURATION\_CHANGE Attribute topic. <br><br>You can also use this attribute to lock a specific instrument configuration for a signal so that every time that you initiate the signal, RFmx applies the RFmxInstr attributes from a locked configuration.<br><br>NI recommends you use this attribute in conjunction with named signal configurations. Create named signal configurations for each measurement configuration in your test program and set this attribute to a value other than Disabled for one or more of the named signal configurations. This allows RFmx to precompute the acquisition settings for your measurement configurations and re-use the precomputed settings each time you initiate the measurement. You do not need to use this attribute if you create named signals for all the measurement configurations in your test program during test sequence initialization and do not change any RFInstr or personality attributes while testing each device under test. The RFmx automatically optimizes that use case.<br><br>Specify the named signal configuration you are setting this attribute in the selector string input. You do not need to use a selector string to configure or read this attribute for the default signal instance. Refer to the Selector String topic for information about the string syntax for named signals.<br><br>The default value is RFMXLTE\_VAL\_LIMITED\_CONFIGURATION\_CHANGE\_DISABLED.<br><br>Get Function: RFmxLTE\_GetLimitedConfigurationChange<br>Set Function: RFmxLTE\_SetLimitedConfigurationChange|
|**Values:**||

|RFMXLTE\_VAL\_LIMITED\_CONFIGURATION\_CHANGE\_DISABLED (0)|This is the normal mode of the RFmx operation. All configuration changes in RFmxInstr attributes or in personality attributes will be applied during RFmx Commit. |
| :- | :- |
|RFMXLTE\_VAL\_LIMITED\_CONFIGURATION\_CHANGE\_NO\_CHANGE (1)|Signal configuration is locked after the first Commit of the named signal configuration. Any configuration change thereafter either in RFmxInstr attributes or personality attributes will not be considered by subsequent RFmx Commits or Initiates of this signal. Use No Change if you have created named signal configurations for all measurement configurations but are setting some RFmxInstr attributes. Refer to the Limitations of the Limited Configuration Change Attribute topic for more details about the limitations of using this mode. |
|RFMXLTE\_VAL\_LIMITED\_CONFIGURATION\_CHANGE\_FREQUENCY (2)|Signal configuration, other than center frequency and external attenuation, is locked after first Commit of the named signal configuration. Thereafter, only the Center Frequency and RFMXLTE\_ATTR\_EXTERNAL\_ATTENUATION attribute value changes will be considered by subsequent driver Commits or Initiates of this signal. Refer to the Limitations of the Limited Configuration Change Attribute topic for more details about the limitations of using this mode. |
|RFMXLTE\_VAL\_LIMITED\_CONFIGURATION\_CHANGE\_REFERENCE\_LEVEL (3)|Signal configuration, other than the reference level, is locked after first Commit of the named signal configuration. Thereafter only the RFMXLTE\_ATTR\_REFERENCE\_LEVEL attribute value change will be considered by subsequent driver Commits or Initiates of this signal. If you have configured this signal to use an IQ Power Edge Trigger, NI recommends that you set the RFMXLTE\_ATTR\_IQ\_POWER\_EDGE\_TRIGGER\_LEVEL\_TYPE to RFMXLTE\_VAL\_IQ\_POWER\_EDGE\_TRIGGER\_LEVEL\_TYPE\_RELATIVE so that the trigger level is automatically adjusted as you adjust the reference level. Refer to the Limitations of the Limited Configuration Change Attribute topic for more details about the limitations of using this mode. |
|RFMXLTE\_VAL\_LIMITED\_CONFIGURATION\_CHANGE\_FREQUENCY\_AND\_REFERENCE\_LEVEL (4)|Signal configuration, other than center frequency, reference level, and external attenuation, is locked after first Commit of the named signal configuration. Thereafter only RFMXLTE\_ATTR\_CENTER\_FREQUENCY, RFMXLTE\_ATTR\_REFERENCE\_LEVEL, and RFMXLTE\_ATTR\_EXTERNAL\_ATTENUATION attribute value changes will be considered by subsequent driver Commits or Initiates of this signal. If you have configured this signal to use an IQ Power Edge Trigger, NI recommends you set the RFMXLTE\_ATTR\_IQ\_POWER\_EDGE\_TRIGGER\_LEVEL\_TYPE attribute to Relative so that the trigger level is automatically adjusted as you adjust the reference level. Refer to the Limitations of the Limited Configuration Change Attribute topic for more details about the limitations of using this mode. |
|RFMXLTE\_VAL\_LIMITED\_CONFIGURATION\_CHANGE\_SELECTED\_PORTS\_FREQUENCY\_AND\_REFERENCE\_LEVEL (5)|Signal configuration, other than Selected Ports, Center frequency, Reference level, and External attenuation, and RFInstr configuration, is locked after first Commit or Initiate of the named signal configuration. Thereafter only RFMXLTE\_ATTR\_SELECTED\_PORTS, RFMXLTE\_ATTR\_CENTER\_FREQUENCY, RFMXLTE\_ATTR\_REFERENCE\_LEVEL, and RFMXLTE\_ATTR\_EXTERNAL\_ATTENUATION attribute value changes will be considered by subsequent driver Commits or Initiates of this signal. If you have configured this signal to use an IQ Power Edge Trigger, NI recommends you set the RFMXLTE\_ATTR\_IQ\_POWER\_EDGE\_TRIGGER\_LEVEL\_TYPE attribute to Relative so that the trigger level is automatically adjusted as you adjust the reference level. Refer to the Limitations of the Limited Configuration Change Attribute topic for more details about the limitations of using this mode. |

|||
| :- | :- |

# **RFMXLTE\_ATTR\_CENTER\_FREQUENCY\_FOR\_LIMITS**

|**Data Type:**|float64|
| :- | :- |
|**Access:**|read/write|
|**Functions:**|RFmxLTE\_SetAttributeF64<br>RFmxLTE\_GetAttributeF64|
|**Description:**|Specifies the frequency that determines the SEM mask, IBE limits and spectral flatness ranges for a given subblock. If you do not set a value for this attribute, measurement internally uses RFMXLTE\_ATTR\_CENTER\_FREQUENCY attribute for determining SEM mask, IBE limits, and spectral flatness ranges. This value is expressed in Hz.<br><br>RFMXLTE\_ATTR\_CENTER\_FREQUENCY\_FOR\_LIMITS attribute is ignored and calculated internally by the measurement when you set the RFMXLTE\_ATTR\_SUBBLOCK\_FREQUENCY\_DEFINITION attribute to RFMXLTE\_VAL\_SUBBLOCK\_FREQUENCY\_DEFINITION\_RELATIVE.The RFMXLTE\_ATTR\_SUBBLOCK\_FREQUENCY\_DEFINITION attribute is ignored for the first subblock and is considered to be absolute by the measurement.Use 'subblock(n)' as the selector string to configure or read this attribute.<br><br>Get Function: RFmxLTE\_GetCenterFrequencyForLimits<br>Set Function: RFmxLTE\_SetCenterFrequencyForLimits|


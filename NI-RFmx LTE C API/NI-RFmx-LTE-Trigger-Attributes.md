# Trigger Attributes
  - [**RFMXLTE\_ATTR\_TRIGGER\_TYPE**](#RFMXLTE_ATTR_TRIGGER_TYPE)
  - [**Digital Edge**](#digital-edge)
    - [**RFMXLTE\_ATTR\_DIGITAL\_EDGE\_TRIGGER\_SOURCE**](#RFMXLTE_ATTR_DIGITAL_EDGE_TRIGGER_SOURCE)
    - [**RFMXLTE\_ATTR\_DIGITAL\_EDGE\_TRIGGER\_EDGE**](#RFMXLTE_ATTR_DIGITAL_EDGE_TRIGGER_EDGE)
  - [**Iw Power Edge**](#iw-power-edge)
    - [**RFMXLTE\_ATTR\_IQ\_POWER\_EDGE\_TRIGGER\_SOURCE**](#RFMXLTE_ATTR_IQ_POWER_EDGE_TRIGGER_SOURCE)
    - [**RFMXLTE\_ATTR\_IQ\_POWER\_EDGE\_TRIGGER\_LEVEL**](#RFMXLTE_ATTR_IQ_POWER_EDGE_TRIGGER_LEVEL)
    - [**RFMXLTE\_ATTR\_IQ\_POWER\_EDGE\_TRIGGER\_LEVEL\_TYPE**](#RFMXLTE_ATTR_IQ_POWER_EDGE_TRIGGER_LEVEL_TYPE)
    - [**RFMXLTE\_ATTR\_IQ\_POWER\_EDGE\_TRIGGER\_SLOPE**](#RFMXLTE_ATTR_IQ_POWER_EDGE_TRIGGER_SLOPE)
  - [**RFMXLTE\_ATTR\_TRIGGER\_DELAY**](#RFMXLTE_ATTR_TRIGGER_DELAY)
  - [**Minimum Quiet Time**](#minimum-quiet-time)
    - [**RFMXLTE\_ATTR\_TRIGGER\_MINIMUM\_QUIET\_TIME\_MODE**](#RFMXLTE_ATTR_TRIGGER_MINIMUM_QUIET_TIME_MODE)
    - [**RFMXLTE\_ATTR\_TRIGGER\_MINIMUM\_QUIET\_TIME\_DURATION**](#RFMXLTE_ATTR_TRIGGER_MINIMUM_QUIET_TIME_DURATION)
# **RFMXLTE\_ATTR\_TRIGGER\_TYPE**

|**Data Type:**|int32|
| :- | :- |
|**Access:**|read/write|
|**Functions:**|RFmxLTE\_SetAttributeI32<br>RFmxLTE\_GetAttributeI32|
|**Description:**|Specifies the trigger type.<br><br>You do not need to use a selector string to configure or read this attribute for the default signal instance. Refer to the Selector Strings topic for information about the string syntax for named signals.<br><br>The default value is RFMXLTE\_VAL\_TRIGGER\_TYPE\_NONE.<br><br>Get Function: RFmxLTE\_GetTriggerType<br>Set Function: RFmxLTE\_SetTriggerType|
|**Values:**||

|RFMXLTE\_VAL\_TRIGGER\_TYPE\_NONE (0)|No Reference Trigger is configured. |
| :- | :- |
|RFMXLTE\_VAL\_TRIGGER\_TYPE\_DIGITAL\_EDGE (1)|The Reference Trigger is not asserted until a digital edge is detected. The source of the digital edge is specified using the RFMXLTE\_ATTR\_DIGITAL\_EDGE\_TRIGGER\_SOURCE attribute. |
|RFMXLTE\_VAL\_TRIGGER\_TYPE\_IQ\_POWER\_EDGE (2)|The Reference Trigger is asserted when the signal changes past the level specified by the slope (rising or falling), which is configured using the RFMXLTE\_ATTR\_IQ\_POWER\_EDGE\_TRIGGER\_SLOPE attribute. |
|RFMXLTE\_VAL\_TRIGGER\_TYPE\_SOFTWARE (3)|The Reference Trigger is not asserted until a software trigger occurs. |

|||
| :- | :- |

# Digital Edge

# **RFMXLTE\_ATTR\_DIGITAL\_EDGE\_TRIGGER\_SOURCE**

|**Data Type:**|char []|
| :- | :- |
|**Access:**|read/write|
|**Functions:**|RFmxLTE\_SetAttributeString<br>RFmxLTE\_GetAttributeString|
|**Description:**|Specifies the source terminal for the digital edge trigger. This attribute is used only when you set the RFMXLTE\_ATTR\_TRIGGER\_TYPE attribute to RFMXLTE\_VAL\_TRIGGER\_TYPE\_DIGITAL\_EDGE.<br><br>You do not need to use a selector string to configure or read this attribute for the default signal instance. Refer to the Selector Strings topic for information about the string syntax for named signals.<br><br>The default value of this attribute is hardware dependent.<br><br>Get Function: RFmxLTE\_GetDigitalEdgeTriggerSource<br>Set Function: RFmxLTE\_SetDigitalEdgeTriggerSource|
|**Values:**||

|RFMXLTE\_VAL\_PFI0\_STR (PFI0)|The trigger is received on PFI 0. |
| :- | :- |
|RFMXLTE\_VAL\_PFI1\_STR (PFI1)|The trigger is received on PFI 1. |
|RFMXLTE\_VAL\_PXI\_TRIG0\_STR (PXI\_Trig0)|The trigger is received on PXI trigger line 0. |
|RFMXLTE\_VAL\_PXI\_TRIG1\_STR (PXI\_Trig1)|The trigger is received on PXI trigger line 1. |
|RFMXLTE\_VAL\_PXI\_TRIG2\_STR (PXI\_Trig2)|The trigger is received on PXI trigger line 2. |
|RFMXLTE\_VAL\_PXI\_TRIG3\_STR (PXI\_Trig3)|The trigger is received on PXI trigger line 3. |
|RFMXLTE\_VAL\_PXI\_TRIG4\_STR (PXI\_Trig4)|The trigger is received on PXI trigger line 4. |
|RFMXLTE\_VAL\_PXI\_TRIG5\_STR (PXI\_Trig5)|The trigger is received on PXI trigger line 5. |
|RFMXLTE\_VAL\_PXI\_TRIG6\_STR (PXI\_Trig6)|The trigger is received on PXI trigger line 6. |
|RFMXLTE\_VAL\_PXI\_TRIG7\_STR (PXI\_Trig7)|The trigger is received on PXI trigger line 7. |
|RFMXLTE\_VAL\_PXI\_STAR\_STR (PXI\_STAR)|The trigger is received on the PXI star trigger line. |
|RFMXLTE\_VAL\_PXIE\_DSTARB\_STR (PXIe\_DStarB)|The trigger is received on the PXIe DStar B trigger line. |
|RFMXLTE\_VAL\_TIMER\_EVENT\_STR (TimerEvent)|The trigger is received from the Timer Event. |

|||
| :- | :- |

# **RFMXLTE\_ATTR\_DIGITAL\_EDGE\_TRIGGER\_EDGE**

|**Data Type:**|int32|
| :- | :- |
|**Access:**|read/write|
|**Functions:**|RFmxLTE\_SetAttributeI32<br>RFmxLTE\_GetAttributeI32|
|**Description:**|Specifies the active edge for the trigger. This attribute is used only when you set the RFMXLTE\_ATTR\_TRIGGER\_TYPE attribute to RFMXLTE\_VAL\_TRIGGER\_TYPE\_DIGITAL\_EDGE.<br><br>You do not need to use a selector string to configure or read this attribute for the default signal instance. Refer to the Selector Strings topic for information about the string syntax for named signals.<br><br>The default value is RFMXLTE\_VAL\_DIGITAL\_EDGE\_RISING\_EDGE.<br><br>Get Function: RFmxLTE\_GetDigitalEdgeTriggerEdge<br>Set Function: RFmxLTE\_SetDigitalEdgeTriggerEdge|
|**Values:**||

|RFMXLTE\_VAL\_DIGITAL\_EDGE\_RISING\_EDGE (0)|The trigger asserts on the rising edge of the signal. |
| :- | :- |
|RFMXLTE\_VAL\_DIGITAL\_EDGE\_FALLING\_EDGE (1)|The trigger asserts on the falling edge of the signal. |

|||
| :- | :- |

# Iw Power Edge

# **RFMXLTE\_ATTR\_IQ\_POWER\_EDGE\_TRIGGER\_SOURCE**

|**Data Type:**|char []|
| :- | :- |
|**Access:**|read/write|
|**Functions:**|RFmxLTE\_SetAttributeString<br>RFmxLTE\_GetAttributeString|
|**Description:**|Specifies the channel from which the device monitors the trigger. This attribute is used only when you set the RFMXLTE\_ATTR\_TRIGGER\_TYPE attribute to RFMXLTE\_VAL\_TRIGGER\_TYPE\_IQ\_POWER\_EDGE.<br><br>You do not need to use a selector string to configure or read this attribute for the default signal instance. Refer to the Selector Strings topic for information about the string syntax for named signals.<br><br>The default value of this attribute is hardware dependent.<br><br>Get Function: RFmxLTE\_GetIQPowerEdgeTriggerSource<br>Set Function: RFmxLTE\_SetIQPowerEdgeTriggerSource|

# **RFMXLTE\_ATTR\_IQ\_POWER\_EDGE\_TRIGGER\_LEVEL**

|**Data Type:**|float64|
| :- | :- |
|**Access:**|read/write|
|**Functions:**|RFmxLTE\_SetAttributeF64<br>RFmxLTE\_GetAttributeF64|
|**Description:**|Specifies the power level at which the device triggers. This value is expressed in dB when you set the RFMXLTE\_ATTR\_IQ\_POWER\_EDGE\_TRIGGER\_LEVEL\_TYPE attribute to RFMXLTE\_VAL\_IQ\_POWER\_EDGE\_TRIGGER\_LEVEL\_TYPE\_RELATIVE and in dBm when you set the RFMXLTE\_ATTR\_IQ\_POWER\_EDGE\_TRIGGER\_LEVEL\_TYPE attribute to RFMXLTE\_VAL\_IQ\_POWER\_EDGE\_TRIGGER\_LEVEL\_TYPE\_ABSOLUTE. The device asserts the trigger when the signal exceeds the level specified by the value of this attribute, taking into consideration the specified slope. This attribute is used only when you set the RFMXLTE\_ATTR\_TRIGGER\_TYPE attribute to RFMXLTE\_VAL\_TRIGGER\_TYPE\_IQ\_POWER\_EDGE.<br><br>You do not need to use a selector string to configure or read this attribute for the default signal instance. Refer to the Selector Strings topic for information about the string syntax for named signals.<br><br>The default value of this attribute is hardware dependent.<br><br>Get Function: RFmxLTE\_GetIQPowerEdgeTriggerLevel<br>Set Function: RFmxLTE\_SetIQPowerEdgeTriggerLevel|

# **RFMXLTE\_ATTR\_IQ\_POWER\_EDGE\_TRIGGER\_LEVEL\_TYPE**

|**Data Type:**|int32|
| :- | :- |
|**Access:**|read/write|
|**Functions:**|RFmxLTE\_SetAttributeI32<br>RFmxLTE\_GetAttributeI32|
|**Description:**|Specifies the reference for the RFMXLTE\_ATTR\_IQ\_POWER\_EDGE\_TRIGGER\_LEVEL attribute. The RFMXLTE\_ATTR\_IQ\_POWER\_EDGE\_TRIGGER\_LEVEL\_TYPE attribute is used only when you set the RFMXLTE\_ATTR\_TRIGGER\_TYPE attribute to RFMXLTE\_VAL\_TRIGGER\_TYPE\_IQ\_POWER\_EDGE.<br><br>You do not need to use a selector string to configure or read this attribute for the default signal instance. Refer to the Selector Strings topic for information about the string syntax for named signals.<br><br>The default value is RFMXLTE\_VAL\_IQ\_POWER\_EDGE\_TRIGGER\_LEVEL\_TYPE\_RELATIVE.<br><br>Get Function: RFmxLTE\_GetIQPowerEdgeTriggerLevelType<br>Set Function: RFmxLTE\_SetIQPowerEdgeTriggerLevelType|
|**Values:**||

|RFMXLTE\_VAL\_IQ\_POWER\_EDGE\_TRIGGER\_LEVEL\_TYPE\_RELATIVE (0)|The IQ Power Edge Level attribute is relative to the value of the RFMXLTE\_ATTR\_REFERENCE\_LEVEL attribute. |
| :- | :- |
|RFMXLTE\_VAL\_IQ\_POWER\_EDGE\_TRIGGER\_LEVEL\_TYPE\_ABSOLUTE (1)|The IQ Power Edge Level attribute specifies the absolute power. |

|||
| :- | :- |

# **RFMXLTE\_ATTR\_IQ\_POWER\_EDGE\_TRIGGER\_SLOPE**

|**Data Type:**|int32|
| :- | :- |
|**Access:**|read/write|
|**Functions:**|RFmxLTE\_SetAttributeI32<br>RFmxLTE\_GetAttributeI32|
|**Description:**|Specifies whether the device asserts the trigger when the signal power is rising or when it is falling. The device asserts the trigger when the signal power exceeds the specified level with the slope you specify. This attribute is used only when you set the RFMXLTE\_ATTR\_TRIGGER\_TYPE attribute to RFMXLTE\_VAL\_TRIGGER\_TYPE\_IQ\_POWER\_EDGE.<br><br>You do not need to use a selector string to configure or read this attribute for the default signal instance. Refer to the Selector Strings topic for information about the string syntax for named signals.<br><br>The default value is RFMXLTE\_VAL\_IQ\_POWER\_EDGE\_RISING\_SLOPE.<br><br>Get Function: RFmxLTE\_GetIQPowerEdgeTriggerSlope<br>Set Function: RFmxLTE\_SetIQPowerEdgeTriggerSlope|
|**Values:**||

|RFMXLTE\_VAL\_IQ\_POWER\_EDGE\_RISING\_SLOPE (0)|The trigger asserts when the signal power is rising. |
| :- | :- |
|RFMXLTE\_VAL\_IQ\_POWER\_EDGE\_FALLING\_SLOPE (1)|The trigger asserts when the signal power is falling. |

|||
| :- | :- |

# **RFMXLTE\_ATTR\_TRIGGER\_DELAY**

|**Data Type:**|float64|
| :- | :- |
|**Access:**|read/write|
|**Functions:**|RFmxLTE\_SetAttributeF64<br>RFmxLTE\_GetAttributeF64|
|**Description:**|Specifies the trigger delay time. This value is expressed in seconds.<br><br>If the delay is negative, the measurement acquires pretrigger samples. If the delay is positive, the measurement acquires posttrigger samples.<br><br>You do not need to use a selector string to configure or read this attribute for the default signal instance. Refer to the Selector Strings topic for information about the string syntax for named signals.<br><br>The default value is 0.<br><br>Get Function: RFmxLTE\_GetTriggerDelay<br>Set Function: RFmxLTE\_SetTriggerDelay|

# Minimum Quiet Time

# **RFMXLTE\_ATTR\_TRIGGER\_MINIMUM\_QUIET\_TIME\_MODE**

|**Data Type:**|int32|
| :- | :- |
|**Access:**|read/write|
|**Functions:**|RFmxLTE\_SetAttributeI32<br>RFmxLTE\_GetAttributeI32|
|**Description:**|Specifies whether the measurement computes the minimum quiet time used for triggering.<br><br>You do not need to use a selector string to configure or read this attribute for the default signal instance. Refer to the Selector Strings topic for information about the string syntax for named signals.<br><br>The default value is RFMXLTE\_VAL\_TRIGGER\_MINIMUM\_QUIET\_TIME\_MODE\_AUTO.<br><br>Get Function: RFmxLTE\_GetTriggerMinimumQuietTimeMode<br>Set Function: RFmxLTE\_SetTriggerMinimumQuietTimeMode|
|**Values:**||

|RFMXLTE\_VAL\_TRIGGER\_MINIMUM\_QUIET\_TIME\_MODE\_MANUAL (0)|The minimum quiet time for triggering is the value of the RFMXLTE\_ATTR\_TRIGGER\_MINIMUM\_QUIET\_TIME\_DURATION attribute. |
| :- | :- |
|RFMXLTE\_VAL\_TRIGGER\_MINIMUM\_QUIET\_TIME\_MODE\_AUTO (1)|The measurement computes the minimum quiet time used for triggering. |

|||
| :- | :- |

# **RFMXLTE\_ATTR\_TRIGGER\_MINIMUM\_QUIET\_TIME\_DURATION**

|**Data Type:**|float64|
| :- | :- |
|**Access:**|read/write|
|**Functions:**|RFmxLTE\_SetAttributeF64<br>RFmxLTE\_GetAttributeF64|
|**Description:**|Specifies the time duration for which the signal must be quiet before the signal analyzer arms the I/Q power edge trigger. This value is expressed in seconds.<br><br>If you set the RFMXLTE\_ATTR\_IQ\_POWER\_EDGE\_TRIGGER\_SLOPE attribute to RFMXLTE\_VAL\_IQ\_POWER\_EDGE\_RISING\_SLOPE, the signal is quiet below the trigger level. If you set the RFMXLTE\_ATTR\_IQ\_POWER\_EDGE\_TRIGGER\_SLOPE attribute to RFMXLTE\_VAL\_IQ\_POWER\_EDGE\_FALLING\_SLOPE, the signal is quiet above the trigger level.<br><br>You do not need to use a selector string to configure or read this attribute for the default signal instance. Refer to the Selector Strings topic for information about the string syntax for named signals.<br><br>The default value of this attribute is hardware dependent.<br><br>Get Function: RFmxLTE\_GetTriggerMinimumQuietTimeDuration<br>Set Function: RFmxLTE\_SetTriggerMinimumQuietTimeDuration|


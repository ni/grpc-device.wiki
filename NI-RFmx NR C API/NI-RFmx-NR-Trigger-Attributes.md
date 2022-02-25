# Trigger Attributes
  - [**RFMXNR\_ATTR\_TRIGGER\_TYPE**](#RFMXNR_ATTR_TRIGGER_TYPE)
  - [**Digital Edge**](#digital-edge)
    - [**RFMXNR\_ATTR\_DIGITAL\_EDGE\_TRIGGER\_SOURCE**](#RFMXNR_ATTR_DIGITAL_EDGE_TRIGGER_SOURCE)
    - [**RFMXNR\_ATTR\_DIGITAL\_EDGE\_TRIGGER\_EDGE**](#RFMXNR_ATTR_DIGITAL_EDGE_TRIGGER_EDGE)
  - [**IQ Power Edge**](#iq-power-edge)
    - [**RFMXNR\_ATTR\_IQ\_POWER\_EDGE\_TRIGGER\_SOURCE**](#RFMXNR_ATTR_IQ_POWER_EDGE_TRIGGER_SOURCE)
    - [**RFMXNR\_ATTR\_IQ\_POWER\_EDGE\_TRIGGER\_LEVEL**](#RFMXNR_ATTR_IQ_POWER_EDGE_TRIGGER_LEVEL)
    - [**RFMXNR\_ATTR\_IQ\_POWER\_EDGE\_TRIGGER\_LEVEL\_TYPE**](#RFMXNR_ATTR_IQ_POWER_EDGE_TRIGGER_LEVEL_TYPE)
    - [**RFMXNR\_ATTR\_IQ\_POWER\_EDGE\_TRIGGER\_SLOPE**](#RFMXNR_ATTR_IQ_POWER_EDGE_TRIGGER_SLOPE)
  - [**RFMXNR\_ATTR\_TRIGGER\_DELAY**](#RFMXNR_ATTR_TRIGGER_DELAY)
  - [**Minimum Quiet Time**](#minimum-quiet-time)
    - [**RFMXNR\_ATTR\_TRIGGER\_MINIMUM\_QUIET\_TIME\_MODE**](#RFMXNR_ATTR_TRIGGER_MINIMUM_QUIET_TIME_MODE)
    - [**RFMXNR\_ATTR\_TRIGGER\_MINIMUM\_QUIET\_TIME\_DURATION**](#RFMXNR_ATTR_TRIGGER_MINIMUM_QUIET_TIME_DURATION)
# **RFMXNR\_ATTR\_TRIGGER\_TYPE**

|**Data Type:**|int32|
| :- | :- |
|**Access:**|read/write|
|**Functions:**|RFmxNR\_SetAttributeI32<br>RFmxNR\_GetAttributeI32|
|**Description:**|Specifies the type of trigger to be used for signal acquisition.<br><br>You do not need to use a selector string to configure or read this attribute for the default signal instance. Refer to the Selector Strings topic for information about the string syntax for named signals.<br><br>The default value is RFMXNR\_VAL\_TRIGGER\_TYPE\_NONE.<br><br>Get Function: RFmxNR\_GetTriggerType<br>Set Function: RFmxNR\_SetTriggerType|
|**Values:**||

|RFMXNR\_VAL\_TRIGGER\_TYPE\_NONE (0)|No Reference Trigger is configured. |
| :- | :- |
|RFMXNR\_VAL\_TRIGGER\_TYPE\_DIGITAL\_EDGE (1)|The Reference Trigger is not asserted until a digital edge is detected. The source of the digital edge is specified using the RFMXNR\_ATTR\_DIGITAL\_EDGE\_TRIGGER\_SOURCE attribute. |
|RFMXNR\_VAL\_TRIGGER\_TYPE\_IQ\_POWER\_EDGE (2)|The Reference Trigger is asserted when the signal changes past the level specified by the slope (rising or falling), which is configured using the RFMXNR\_ATTR\_IQ\_POWER\_EDGE\_TRIGGER\_SLOPE attribute. |
|RFMXNR\_VAL\_TRIGGER\_TYPE\_SOFTWARE (3)|The Reference Trigger is not asserted until a software trigger occurs. |

|||
| :- | :- |

# Digital Edge

# **RFMXNR\_ATTR\_DIGITAL\_EDGE\_TRIGGER\_SOURCE**

|**Data Type:**|char []|
| :- | :- |
|**Access:**|read/write|
|**Functions:**|RFmxNR\_SetAttributeString<br>RFmxNR\_GetAttributeString|
|**Description:**|Specifies the source terminal for the digital edge trigger. This attribute is used only when you set the RFMXNR\_ATTR\_TRIGGER\_TYPE attribute to RFMXNR\_VAL\_TRIGGER\_TYPE\_DIGITAL\_EDGE.<br><br>You do not need to use a selector string to configure or read this attribute for the default signal instance. Refer to the Selector Strings topic for information about the string syntax for named signals.<br><br>The default oof this attribute is hardware dependent.<br><br>Get Function: RFmxNR\_GetDigitalEdgeTriggerSource<br>Set Function: RFmxNR\_SetDigitalEdgeTriggerSource|
|**Values:**||

|RFMXNR\_VAL\_PFI0\_STR (PFI0)|The trigger is received on PFI 0. |
| :- | :- |
|RFMXNR\_VAL\_PFI1\_STR (PFI1)|The trigger is received on PFI 1. |
|RFMXNR\_VAL\_PXI\_TRIG0\_STR (PXI\_Trig0)|The trigger is received on PXI trigger line 0. |
|RFMXNR\_VAL\_PXI\_TRIG1\_STR (PXI\_Trig1)|The trigger is received on PXI trigger line 1. |
|RFMXNR\_VAL\_PXI\_TRIG2\_STR (PXI\_Trig2)|The trigger is received on PXI trigger line 2. |
|RFMXNR\_VAL\_PXI\_TRIG3\_STR (PXI\_Trig3)|The trigger is received on PXI trigger line 3. |
|RFMXNR\_VAL\_PXI\_TRIG4\_STR (PXI\_Trig4)|The trigger is received on PXI trigger line 4. |
|RFMXNR\_VAL\_PXI\_TRIG5\_STR (PXI\_Trig5)|The trigger is received on PXI trigger line 5. |
|RFMXNR\_VAL\_PXI\_TRIG6\_STR (PXI\_Trig6)|The trigger is received on PXI trigger line 6. |
|RFMXNR\_VAL\_PXI\_TRIG7\_STR (PXI\_Trig7)|The trigger is received on PXI trigger line 7. |
|RFMXNR\_VAL\_PXI\_STAR\_STR (PXI\_STAR)|The trigger is received on the PXI star trigger line. |
|RFMXNR\_VAL\_PXIE\_DSTARB\_STR (PXIe\_DStarB)|The trigger is received on the PXIe DStar B trigger line. |
|RFMXNR\_VAL\_TIMER\_EVENT\_STR (TimerEvent)|The trigger is received from the timer event. |

|||
| :- | :- |

# **RFMXNR\_ATTR\_DIGITAL\_EDGE\_TRIGGER\_EDGE**

|**Data Type:**|int32|
| :- | :- |
|**Access:**|read/write|
|**Functions:**|RFmxNR\_SetAttributeI32<br>RFmxNR\_GetAttributeI32|
|**Description:**|Specifies the active edge for the trigger. This attribute is used only when you set the RFMXNR\_ATTR\_TRIGGER\_TYPE attribute to RFMXNR\_VAL\_TRIGGER\_TYPE\_DIGITAL\_EDGE.<br><br>You do not need to use a selector string to configure or read this attribute for the default signal instance. Refer to the Selector Strings topic for information about the string syntax for named signals.<br><br>The default value is RFMXNR\_VAL\_DIGITAL\_EDGE\_RISING\_EDGE.<br><br>Get Function: RFmxNR\_GetDigitalEdgeTriggerEdge<br>Set Function: RFmxNR\_SetDigitalEdgeTriggerEdge|
|**Values:**||

|RFMXNR\_VAL\_DIGITAL\_EDGE\_RISING\_EDGE (0)|The trigger asserts on the rising edge of the signal. |
| :- | :- |
|RFMXNR\_VAL\_DIGITAL\_EDGE\_FALLING\_EDGE (1)|The trigger asserts on the falling edge of the signal. |

|||
| :- | :- |

# IQ Power Edge

# **RFMXNR\_ATTR\_IQ\_POWER\_EDGE\_TRIGGER\_SOURCE**

|**Data Type:**|char []|
| :- | :- |
|**Access:**|read/write|
|**Functions:**|RFmxNR\_SetAttributeString<br>RFmxNR\_GetAttributeString|
|**Description:**|Specifies the channel from which the device monitors the trigger.<br><br>You do not need to use a selector string to configure or read this attribute for the default signal instance. Refer to the Selector Strings topic for information about the string syntax for named signals.<br><br>The default value of this attribute is hardware dependent.<br><br>Get Function: RFmxNR\_GetIQPowerEdgeTriggerSource<br>Set Function: RFmxNR\_SetIQPowerEdgeTriggerSource|

# **RFMXNR\_ATTR\_IQ\_POWER\_EDGE\_TRIGGER\_LEVEL**

|**Data Type:**|float64|
| :- | :- |
|**Access:**|read/write|
|**Functions:**|RFmxNR\_SetAttributeF64<br>RFmxNR\_GetAttributeF64|
|**Description:**|Specifies the power level at which the device triggers. This value is expressed in dB when you set the RFMXNR\_ATTR\_IQ\_POWER\_EDGE\_TRIGGER\_LEVEL\_TYPE attribute to RFMXNR\_VAL\_IQ\_POWER\_EDGE\_TRIGGER\_LEVEL\_TYPE\_RELATIVE; and in dBm when you set the RFMXNR\_ATTR\_IQ\_POWER\_EDGE\_TRIGGER\_LEVEL\_TYPE attribute to RFMXNR\_VAL\_IQ\_POWER\_EDGE\_TRIGGER\_LEVEL\_TYPE\_ABSOLUTE. The device asserts the trigger when the signal exceeds the level specified by the value of this attribute, taking into consideration the specified slope. This attribute is used only when you set the RFMXNR\_ATTR\_TRIGGER\_TYPE attribute to RFMXNR\_VAL\_TRIGGER\_TYPE\_IQ\_POWER\_EDGE.<br><br>You do not need to use a selector string to configure or read this attribute for the default signal instance. Refer to the Selector String topic for information about the string syntax for named signals.<br><br>The default value of this attribute is hardware dependent.<br><br>Get Function: RFmxNR\_GetIQPowerEdgeTriggerLevel<br>Set Function: RFmxNR\_SetIQPowerEdgeTriggerLevel|

# **RFMXNR\_ATTR\_IQ\_POWER\_EDGE\_TRIGGER\_LEVEL\_TYPE**

|**Data Type:**|int32|
| :- | :- |
|**Access:**|read/write|
|**Functions:**|RFmxNR\_SetAttributeI32<br>RFmxNR\_GetAttributeI32|
|**Description:**|Specifies the reference for the RFMXNR\_ATTR\_IQ\_POWER\_EDGE\_TRIGGER\_LEVEL attribute. The RFMXNR\_ATTR\_IQ\_POWER\_EDGE\_TRIGGER\_LEVEL\_TYPE attribute is used only when you set the RFMXNR\_ATTR\_TRIGGER\_TYPE attribute to RFMXNR\_VAL\_TRIGGER\_TYPE\_IQ\_POWER\_EDGE.<br><br>You do not need to use a selector string to configure or read this attribute for the default signal instance. Refer to the Selector String topic for information about the string syntax for named signals.<br><br>The default value is RFMXNR\_VAL\_IQ\_POWER\_EDGE\_TRIGGER\_LEVEL\_TYPE\_RELATIVE.<br><br>Get Function: RFmxNR\_GetIQPowerEdgeTriggerLevelType<br>Set Function: RFmxNR\_SetIQPowerEdgeTriggerLevelType|
|**Values:**||

|RFMXNR\_VAL\_IQ\_POWER\_EDGE\_TRIGGER\_LEVEL\_TYPE\_RELATIVE (0)|The IQ Power Edge Level attribute is relative to the value of the RFMXNR\_ATTR\_REFERENCE\_LEVEL attribute. |
| :- | :- |
|RFMXNR\_VAL\_IQ\_POWER\_EDGE\_TRIGGER\_LEVEL\_TYPE\_ABSOLUTE (1)|The IQ Power Edge Level attribute specifies the absolute power. |

|||
| :- | :- |

# **RFMXNR\_ATTR\_IQ\_POWER\_EDGE\_TRIGGER\_SLOPE**

|**Data Type:**|int32|
| :- | :- |
|**Access:**|read/write|
|**Functions:**|RFmxNR\_SetAttributeI32<br>RFmxNR\_GetAttributeI32|
|**Description:**|Specifies whether the device asserts the trigger when the signal power is rising or when it is falling. The device asserts the trigger when the signal power exceeds the specified level with the slope you specify.<br><br>You do not need to use a selector string to configure or read this attribute for the default signal instance. Refer to the Selector Strings topic for information about the string syntax for named signals.<br><br>The default value is RFMXNR\_VAL\_IQ\_POWER\_EDGE\_RISING\_SLOPE.<br><br>Get Function: RFmxNR\_GetIQPowerEdgeTriggerSlope<br>Set Function: RFmxNR\_SetIQPowerEdgeTriggerSlope|
|**Values:**||

|RFMXNR\_VAL\_IQ\_POWER\_EDGE\_RISING\_SLOPE (0)|The trigger asserts when the signal power is rising. |
| :- | :- |
|RFMXNR\_VAL\_IQ\_POWER\_EDGE\_FALLING\_SLOPE (1)|The trigger asserts when the signal power is falling. |

|||
| :- | :- |

# **RFMXNR\_ATTR\_TRIGGER\_DELAY**

|**Data Type:**|float64|
| :- | :- |
|**Access:**|read/write|
|**Functions:**|RFmxNR\_SetAttributeF64<br>RFmxNR\_GetAttributeF64|
|**Description:**|Specifies the trigger delay time. This value is expressed in seconds. If the delay is negative, the measurement acquires pre-trigger samples. If the delay is positive, the measurement acquires post-trigger samples.<br><br>You do not need to use a selector string to configure or read this attribute for the default signal instance. Refer to the Selector Strings topic for information about the string syntax for named signals.<br><br>The default value is 0.<br><br>Get Function: RFmxNR\_GetTriggerDelay<br>Set Function: RFmxNR\_SetTriggerDelay|

# Minimum Quiet Time

# **RFMXNR\_ATTR\_TRIGGER\_MINIMUM\_QUIET\_TIME\_MODE**

|**Data Type:**|int32|
| :- | :- |
|**Access:**|read/write|
|**Functions:**|RFmxNR\_SetAttributeI32<br>RFmxNR\_GetAttributeI32|
|**Description:**|Specifies whether the measurement computes the minimum quiet time used for triggering.<br><br>You do not need to use a selector string to configure or read this attribute for the default signal instance. Refer to the Selector Strings topic for information about the string syntax for named signals.<br><br>The default value is RFMXNR\_VAL\_TRIGGER\_MINIMUM\_QUIET\_TIME\_MODE\_AUTO.<br><br>Get Function: RFmxNR\_GetTriggerMinimumQuietTimeMode<br>Set Function: RFmxNR\_SetTriggerMinimumQuietTimeMode|
|**Values:**||

|RFMXNR\_VAL\_TRIGGER\_MINIMUM\_QUIET\_TIME\_MODE\_MANUAL (0)|The minimum quiet time for triggering is the value of the RFMXNR\_ATTR\_TRIGGER\_MINIMUM\_QUIET\_TIME\_DURATION attribute. |
| :- | :- |
|RFMXNR\_VAL\_TRIGGER\_MINIMUM\_QUIET\_TIME\_MODE\_AUTO (1)|The measurement computes the minimum quiet time used for triggering. |

|||
| :- | :- |

# **RFMXNR\_ATTR\_TRIGGER\_MINIMUM\_QUIET\_TIME\_DURATION**

|**Data Type:**|float64|
| :- | :- |
|**Access:**|read/write|
|**Functions:**|RFmxNR\_SetAttributeF64<br>RFmxNR\_GetAttributeF64|
|**Description:**|Specifies the time duration for which the signal must be quiet before the signal analyzer arms the I/Q power edge trigger. This value is expressed in seconds. If you set the RFMXNR\_ATTR\_IQ\_POWER\_EDGE\_TRIGGER\_SLOPE attribute to RFMXNR\_VAL\_IQ\_POWER\_EDGE\_RISING\_SLOPE, the signal is quiet below the trigger level. If you set the RFMXNR\_ATTR\_IQ\_POWER\_EDGE\_TRIGGER\_SLOPE attribute to RFMXNR\_VAL\_IQ\_POWER\_EDGE\_FALLING\_SLOPE, the signal is quiet above the trigger level.<br><br>You do not need to use a selector string to configure or read this attribute for the default signal instance. Refer to the Selector Strings topic for information about the string syntax for named signals.<br><br>The default of this attribute is hardware dependent.<br><br>Get Function: RFmxNR\_GetTriggerMinimumQuietTimeDuration<br>Set Function: RFmxNR\_SetTriggerMinimumQuietTimeDuration|


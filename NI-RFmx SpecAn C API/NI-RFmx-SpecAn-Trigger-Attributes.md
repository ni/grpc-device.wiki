# Trigger Attributes
  - [**RFMXSPECAN\_ATTR\_TRIGGER\_TYPE**](#RFMXSPECAN_ATTR_TRIGGER_TYPE)
  - [**Digital Edge**](#digital-edge)
    - [**RFMXSPECAN\_ATTR\_DIGITAL\_EDGE\_TRIGGER\_SOURCE**](#RFMXSPECAN_ATTR_DIGITAL_EDGE_TRIGGER_SOURCE)
    - [**RFMXSPECAN\_ATTR\_DIGITAL\_EDGE\_TRIGGER\_EDGE**](#RFMXSPECAN_ATTR_DIGITAL_EDGE_TRIGGER_EDGE)
  - [**IQ Power Edge**](#iq-power-edge)
    - [**RFMXSPECAN\_ATTR\_IQ\_POWER\_EDGE\_TRIGGER\_SOURCE**](#RFMXSPECAN_ATTR_IQ_POWER_EDGE_TRIGGER_SOURCE)
    - [**RFMXSPECAN\_ATTR\_IQ\_POWER\_EDGE\_TRIGGER\_LEVEL**](#RFMXSPECAN_ATTR_IQ_POWER_EDGE_TRIGGER_LEVEL)
    - [**RFMXSPECAN\_ATTR\_IQ\_POWER\_EDGE\_TRIGGER\_LEVEL\_TYPE**](#RFMXSPECAN_ATTR_IQ_POWER_EDGE_TRIGGER_LEVEL_TYPE)
    - [**RFMXSPECAN\_ATTR\_IQ\_POWER\_EDGE\_TRIGGER\_SLOPE**](#RFMXSPECAN_ATTR_IQ_POWER_EDGE_TRIGGER_SLOPE)
  - [**RFMXSPECAN\_ATTR\_TRIGGER\_DELAY**](#RFMXSPECAN_ATTR_TRIGGER_DELAY)
  - [**Min Quiet Time**](#min-quiet-time)
    - [**RFMXSPECAN\_ATTR\_TRIGGER\_MINIMUM\_QUIET\_TIME\_MODE**](#RFMXSPECAN_ATTR_TRIGGER_MINIMUM_QUIET_TIME_MODE)
    - [**RFMXSPECAN\_ATTR\_TRIGGER\_MINIMUM\_QUIET\_TIME\_DURATION**](#RFMXSPECAN_ATTR_TRIGGER_MINIMUM_QUIET_TIME_DURATION)
# **RFMXSPECAN\_ATTR\_TRIGGER\_TYPE**

|**Data Type:**|int32|
| :- | :- |
|**Access:**|read/write|
|**Functions:**|RFmxSpecAn\_SetAttributeI32<br>RFmxSpecAn\_GetAttributeI32|
|**Description:**|Specifies the trigger type.<br><br>You do not need to use a selector string to configure or read this attribute for the default signal instance. Refer to the Selector Strings topic for information about the string syntax for named signals. <br><br>The default value is None.<br><br>Get Function: RFmxSpecAn\_GetTriggerType<br>Set Function: RFmxSpecAn\_SetTriggerType|
|**Values:**||

|RFMXSPECAN\_VAL\_TRIGGER\_TYPE\_NONE (0)|No Reference Trigger is configured. |
| :- | :- |
|RFMXSPECAN\_VAL\_TRIGGER\_TYPE\_DIGITAL\_EDGE (1)|The Reference Trigger is not asserted until a digital edge is detected. The source of the digital edge is specified using the RFMXSPECAN\_ATTR\_DIGITAL\_EDGE\_TRIGGER\_SOURCE attribute. |
|RFMXSPECAN\_VAL\_TRIGGER\_TYPE\_IQ\_POWER\_EDGE (2)|The Reference Trigger is asserted when the signal changes past the level specified by the slope (rising or falling), which is configured using the RFMXSPECAN\_ATTR\_IQ\_POWER\_EDGE\_TRIGGER\_SLOPE attribute. |
|RFMXSPECAN\_VAL\_TRIGGER\_TYPE\_SOFTWARE (3)|The Reference Trigger is not asserted until a software trigger occurs. |

|||
| :- | :- |

# Digital Edge

# **RFMXSPECAN\_ATTR\_DIGITAL\_EDGE\_TRIGGER\_SOURCE**

|**Data Type:**|char []|
| :- | :- |
|**Access:**|read/write|
|**Functions:**|RFmxSpecAn\_SetAttributeString<br>RFmxSpecAn\_GetAttributeString|
|**Description:**|Specifies the source terminal for the digital edge trigger. This attribute is used only when you set the RFMXSPECAN\_ATTR\_TRIGGER\_TYPE attribute to RFMXSPECAN\_VAL\_TRIGGER\_TYPE\_DIGITAL\_EDGE.<br><br>You do not need to use a selector string to configure or read this attribute for the default signal instance. Refer to the Selector Strings topic for information about the string syntax for named signals. <br><br>The default of this attribute is hardware dependent.<br><br>Get Function: RFmxSpecAn\_GetDigitalEdgeTriggerSource<br>Set Function: RFmxSpecAn\_SetDigitalEdgeTriggerSource|
|**Values:**||

|RFMXSPECAN\_VAL\_PFI0\_STR (PFI0)|The trigger is received on PFI 0. |
| :- | :- |
|RFMXSPECAN\_VAL\_PFI1\_STR (PFI1)|The trigger is received on PFI 1. |
|RFMXSPECAN\_VAL\_PXI\_TRIG0\_STR (PXI\_Trig0)|The trigger is received on PXI trigger line 0. |
|RFMXSPECAN\_VAL\_PXI\_TRIG1\_STR (PXI\_Trig1)|The trigger is received on PXI trigger line 1. |
|RFMXSPECAN\_VAL\_PXI\_TRIG2\_STR (PXI\_Trig2)|The trigger is received on PXI trigger line 2. |
|RFMXSPECAN\_VAL\_PXI\_TRIG3\_STR (PXI\_Trig3)|The trigger is received on PXI trigger line 3. |
|RFMXSPECAN\_VAL\_PXI\_TRIG4\_STR (PXI\_Trig4)|The trigger is received on PXI trigger line 4. |
|RFMXSPECAN\_VAL\_PXI\_TRIG5\_STR (PXI\_Trig5)|The trigger is received on PXI trigger line 5. |
|RFMXSPECAN\_VAL\_PXI\_TRIG6\_STR (PXI\_Trig6)|The trigger is received on PXI trigger line 6. |
|RFMXSPECAN\_VAL\_PXI\_TRIG7\_STR (PXI\_Trig7)|The trigger is received on PXI trigger line 7. |
|RFMXSPECAN\_VAL\_PXI\_STAR\_STR (PXI\_STAR)|The trigger is received on the PXI star trigger line. |
|RFMXSPECAN\_VAL\_PXIE\_DSTARB\_STR (PXIe\_DStarB)|The trigger is received on the PXIe DStar B trigger line. |
|RFMXSPECAN\_VAL\_TIMER\_EVENT\_STR (TimerEvent)|The trigger is received from the timer event. |

|||
| :- | :- |

# **RFMXSPECAN\_ATTR\_DIGITAL\_EDGE\_TRIGGER\_EDGE**

|**Data Type:**|int32|
| :- | :- |
|**Access:**|read/write|
|**Functions:**|RFmxSpecAn\_SetAttributeI32<br>RFmxSpecAn\_GetAttributeI32|
|**Description:**|Specifies the active edge for the trigger. This attribute is used only when you set the RFMXSPECAN\_ATTR\_TRIGGER\_TYPE attribute to RFMXSPECAN\_VAL\_TRIGGER\_TYPE\_DIGITAL\_EDGE.<br><br>You do not need to use a selector string to configure or read this attribute for the default signal instance. Refer to the Selector Strings topic for information about the string syntax for named signals. <br><br>The default value is Rising Edge.<br><br>Get Function: RFmxSpecAn\_GetDigitalEdgeTriggerEdge<br>Set Function: RFmxSpecAn\_SetDigitalEdgeTriggerEdge|
|**Values:**||

|RFMXSPECAN\_VAL\_DIGITAL\_EDGE\_RISING\_EDGE (0)|The trigger asserts on the rising edge of the signal. |
| :- | :- |
|RFMXSPECAN\_VAL\_DIGITAL\_EDGE\_FALLING\_EDGE (1)|The trigger asserts on the falling edge of the signal. |

|||
| :- | :- |

# IQ Power Edge

# **RFMXSPECAN\_ATTR\_IQ\_POWER\_EDGE\_TRIGGER\_SOURCE**

|**Data Type:**|char []|
| :- | :- |
|**Access:**|read/write|
|**Functions:**|RFmxSpecAn\_SetAttributeString<br>RFmxSpecAn\_GetAttributeString|
|**Description:**|Specifies the channel from which the device monitors the trigger. This attribute is used only when you set the RFMXSPECAN\_ATTR\_TRIGGER\_TYPE attribute to RFMXSPECAN\_VAL\_TRIGGER\_TYPE\_IQ\_POWER\_EDGE.<br><br>You do not need to use a selector string to configure or read this attribute for the default signal instance. Refer to the Selector Strings topic for information about the string syntax for named signals.<br><br>The default of this attribute is hardware dependent.<br><br>Get Function: RFmxSpecAn\_GetIQPowerEdgeTriggerSource<br>Set Function: RFmxSpecAn\_SetIQPowerEdgeTriggerSource|

# **RFMXSPECAN\_ATTR\_IQ\_POWER\_EDGE\_TRIGGER\_LEVEL**

|**Data Type:**|float64|
| :- | :- |
|**Access:**|read/write|
|**Functions:**|RFmxSpecAn\_SetAttributeF64<br>RFmxSpecAn\_GetAttributeF64|
|**Description:**|Specifies the power level at which the device triggers. This value is expressed in dB when you set the RFMXSPECAN\_ATTR\_IQ\_POWER\_EDGE\_TRIGGER\_LEVEL\_TYPE attribute to RFMXSPECAN\_VAL\_IQ\_POWER\_EDGE\_TRIGGER\_LEVEL\_TYPE\_RELATIVE and is expressed in dBm when you set the RFMXSPECAN\_ATTR\_IQ\_POWER\_EDGE\_TRIGGER\_LEVEL\_TYPE attribute to RFMXSPECAN\_VAL\_IQ\_POWER\_EDGE\_TRIGGER\_LEVEL\_TYPE\_ABSOLUTE. The device asserts the trigger when the signal exceeds the level specified by the value of this attribute, taking into consideration the specified slope. This attribute is used only when you set the RFMXSPECAN\_ATTR\_TRIGGER\_TYPE attribute to RFMXSPECAN\_VAL\_TRIGGER\_TYPE\_IQ\_POWER\_EDGE.<br><br>You do not need to use a selector string to configure or read this attribute for the default signal instance. Refer to the Selector String topic for information about the string syntax for named signals.<br><br>The default of this attribute is hardware dependent.<br><br>Get Function: RFmxSpecAn\_GetIQPowerEdgeTriggerLevel<br>Set Function: RFmxSpecAn\_SetIQPowerEdgeTriggerLevel|

# **RFMXSPECAN\_ATTR\_IQ\_POWER\_EDGE\_TRIGGER\_LEVEL\_TYPE**

|**Data Type:**|int32|
| :- | :- |
|**Access:**|read/write|
|**Functions:**|RFmxSpecAn\_SetAttributeI32<br>RFmxSpecAn\_GetAttributeI32|
|**Description:**|Specifies the reference for the RFMXSPECAN\_ATTR\_IQ\_POWER\_EDGE\_TRIGGER\_LEVEL attribute. The RFMXSPECAN\_ATTR\_IQ\_POWER\_EDGE\_TRIGGER\_LEVEL\_TYPE attribute is used only when you set the RFMXSPECAN\_ATTR\_TRIGGER\_TYPE attribute to RFMXSPECAN\_VAL\_TRIGGER\_TYPE\_IQ\_POWER\_EDGE.<br><br>You do not need to use a selector string to configure or read this attribute for the default signal instance. Refer to the Selector String topic for information about the string syntax for named signals.<br><br>The default value is RFMXSPECAN\_VAL\_IQ\_POWER\_EDGE\_TRIGGER\_LEVEL\_TYPE\_ABSOLUTE.<br><br>Get Function: RFmxSpecAn\_GetIQPowerEdgeTriggerLevelType<br>Set Function: RFmxSpecAn\_SetIQPowerEdgeTriggerLevelType|
|**Values:**||

|RFMXSPECAN\_VAL\_IQ\_POWER\_EDGE\_TRIGGER\_LEVEL\_TYPE\_RELATIVE (0)|The IQ Power Edge Level attribute is relative to the value of the RFMXSPECAN\_ATTR\_REFERENCE\_LEVEL attribute. |
| :- | :- |
|RFMXSPECAN\_VAL\_IQ\_POWER\_EDGE\_TRIGGER\_LEVEL\_TYPE\_ABSOLUTE (1)|The IQ Power Edge Level attribute specifies the absolute power. |

|||
| :- | :- |

# **RFMXSPECAN\_ATTR\_IQ\_POWER\_EDGE\_TRIGGER\_SLOPE**

|**Data Type:**|int32|
| :- | :- |
|**Access:**|read/write|
|**Functions:**|RFmxSpecAn\_SetAttributeI32<br>RFmxSpecAn\_GetAttributeI32|
|**Description:**|Specifies whether the device asserts the trigger when the signal power is rising or when it is falling. The device asserts the trigger when the signal power exceeds the specified level with the slope you specify. This attribute is used only when you set the RFMXSPECAN\_ATTR\_TRIGGER\_TYPE attribute to RFMXSPECAN\_VAL\_TRIGGER\_TYPE\_IQ\_POWER\_EDGE.<br><br>You do not need to use a selector string to configure or read this attribute for the default signal instance. Refer to the Selector Strings topic for information about the string syntax for named signals. <br><br>The default value is Rising Slope.<br><br>Get Function: RFmxSpecAn\_GetIQPowerEdgeTriggerSlope<br>Set Function: RFmxSpecAn\_SetIQPowerEdgeTriggerSlope|
|**Values:**||

|RFMXSPECAN\_VAL\_IQ\_POWER\_EDGE\_RISING\_SLOPE (0)|The trigger asserts when the signal power is rising. |
| :- | :- |
|RFMXSPECAN\_VAL\_IQ\_POWER\_EDGE\_FALLING\_SLOPE (1)|The trigger asserts when the signal power is falling. |

|||
| :- | :- |

# **RFMXSPECAN\_ATTR\_TRIGGER\_DELAY**

|**Data Type:**|float64|
| :- | :- |
|**Access:**|read/write|
|**Functions:**|RFmxSpecAn\_SetAttributeF64<br>RFmxSpecAn\_GetAttributeF64|
|**Description:**|Specifies the trigger delay time. This value is expressed in seconds.<br><br>If the delay is negative, the measurement acquires pre-trigger samples. If the delay is positive, the measurement acquires post-trigger samples. <br><br>You do not need to use a selector string to configure or read this attribute for the default signal instance. Refer to the Selector Strings topic for information about the string syntax for named signals. <br><br>The default value is 0.<br><br>Get Function: RFmxSpecAn\_GetTriggerDelay<br>Set Function: RFmxSpecAn\_SetTriggerDelay|

# Min Quiet Time

# **RFMXSPECAN\_ATTR\_TRIGGER\_MINIMUM\_QUIET\_TIME\_MODE**

|**Data Type:**|int32|
| :- | :- |
|**Access:**|read/write|
|**Functions:**|RFmxSpecAn\_SetAttributeI32<br>RFmxSpecAn\_GetAttributeI32|
|**Description:**|Specifies whether the measurement computes the minimum quiet time used for triggering.<br><br>You do not need to use a selector string to configure or read this attribute for the default signal instance. Refer to the Selector Strings topic for information about the string syntax for named signals.<br><br>The default value is RFMXSPECAN\_VAL\_TRIGGER\_MINIMUM\_QUIET\_TIME\_MODE\_MANUAL.<br><br>Get Function: RFmxSpecAn\_GetTriggerMinimumQuietTimeMode<br>Set Function: RFmxSpecAn\_SetTriggerMinimumQuietTimeMode|
|**Values:**||

|RFMXSPECAN\_VAL\_TRIGGER\_MINIMUM\_QUIET\_TIME\_MODE\_MANUAL (0)|The minimum quiet time for triggering is the value of the RFMXSPECAN\_ATTR\_TRIGGER\_MINIMUM\_QUIET\_TIME\_DURATION attribute. |
| :- | :- |
|RFMXSPECAN\_VAL\_TRIGGER\_MINIMUM\_QUIET\_TIME\_MODE\_AUTO (1)|The measurement computes the minimum quiet time used for triggering. |

|||
| :- | :- |

# **RFMXSPECAN\_ATTR\_TRIGGER\_MINIMUM\_QUIET\_TIME\_DURATION**

|**Data Type:**|float64|
| :- | :- |
|**Access:**|read/write|
|**Functions:**|RFmxSpecAn\_SetAttributeF64<br>RFmxSpecAn\_GetAttributeF64|
|**Description:**|Specifies the time duration for which the signal must be quiet before the signal analyzer arms the I/Q power edge trigger. This value is expressed in seconds. If you set the RFMXSPECAN\_ATTR\_IQ\_POWER\_EDGE\_TRIGGER\_SLOPE attribute to RFMXSPECAN\_VAL\_IQ\_POWER\_EDGE\_RISING\_SLOPE, the signal is quiet below the trigger level. If you set the RFMXSPECAN\_ATTR\_IQ\_POWER\_EDGE\_TRIGGER\_SLOPE attribute to RFMXSPECAN\_VAL\_IQ\_POWER\_EDGE\_FALLING\_SLOPE, the signal is quiet above the trigger level.<br><br>You do not need to use a selector string to configure or read this attribute for the default signal instance. Refer to the Selector Strings topic for information about the string syntax for named signals. <br><br>The default of this attribute is hardware dependent.<br><br>Get Function: RFmxSpecAn\_GetTriggerMinimumQuietTimeDuration<br>Set Function: RFmxSpecAn\_SetTriggerMinimumQuietTimeDuration|


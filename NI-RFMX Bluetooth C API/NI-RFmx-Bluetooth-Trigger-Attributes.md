# Trigger Attributes
  - [**RFMXBT\_ATTR\_TRIGGER\_TYPE**](#RFMXBT_ATTR_TRIGGER_TYPE)
  - [**Digital Edge**](#digital-edge)
    - [**RFMXBT\_ATTR\_DIGITAL\_EDGE\_TRIGGER\_SOURCE**](#RFMXBT_ATTR_DIGITAL_EDGE_TRIGGER_SOURCE)
    - [**RFMXBT\_ATTR\_DIGITAL\_EDGE\_TRIGGER\_EDGE**](#RFMXBT_ATTR_DIGITAL_EDGE_TRIGGER_EDGE)
  - [**IQ Power Edge**](#iq-power-edge)
    - [**RFMXBT\_ATTR\_IQ\_POWER\_EDGE\_TRIGGER\_SOURCE**](#RFMXBT_ATTR_IQ_POWER_EDGE_TRIGGER_SOURCE)
    - [**RFMXBT\_ATTR\_IQ\_POWER\_EDGE\_TRIGGER\_LEVEL**](#RFMXBT_ATTR_IQ_POWER_EDGE_TRIGGER_LEVEL)
    - [**RFMXBT\_ATTR\_IQ\_POWER\_EDGE\_TRIGGER\_LEVEL\_TYPE**](#RFMXBT_ATTR_IQ_POWER_EDGE_TRIGGER_LEVEL_TYPE)
    - [**RFMXBT\_ATTR\_IQ\_POWER\_EDGE\_TRIGGER\_SLOPE**](#RFMXBT_ATTR_IQ_POWER_EDGE_TRIGGER_SLOPE)
  - [**RFMXBT\_ATTR\_TRIGGER\_DELAY**](#RFMXBT_ATTR_TRIGGER_DELAY)
  - [**Minimum Quiet Time**](#minimum-quiet-time)
    - [**RFMXBT\_ATTR\_TRIGGER\_MINIMUM\_QUIET\_TIME\_MODE**](#RFMXBT_ATTR_TRIGGER_MINIMUM_QUIET_TIME_MODE)
    - [**RFMXBT\_ATTR\_TRIGGER\_MINIMUM\_QUIET\_TIME\_DURATION**](#RFMXBT_ATTR_TRIGGER_MINIMUM_QUIET_TIME_DURATION)
# **RFMXBT\_ATTR\_TRIGGER\_TYPE**

|**Data Type:**|int32|
| :- | :- |
|**Access:**|read/write|
|**Functions:**|RFmxBT\_SetAttributeI32<br>RFmxBT\_GetAttributeI32|
|**Description:**|Specifies the type of trigger to be used for signal acquisition.<br><br>You do not need to use a selector string to configure or read this attribute for the default signal instance. Refer to the Selector Strings topic for information about the string syntax for named signals.<br><br>The default value is RFMXBT\_VAL\_TRIGGER\_TYPE\_IQ\_POWER\_EDGE.<br><br>Get Function: RFmxBT\_GetTriggerType<br>Set Function: RFmxBT\_SetTriggerType|
|**Values:**||

|RFMXBT\_VAL\_TRIGGER\_TYPE\_NONE (0)|No reference trigger is used for signal acquisition. |
| :- | :- |
|RFMXBT\_VAL\_TRIGGER\_TYPE\_DIGITAL\_EDGE (1)|A digital-edge trigger is used for signal acquisition. The source of the digital edge is specified using the RFMXBT\_ATTR\_DIGITAL\_EDGE\_TRIGGER\_SOURCE attribute. |
|RFMXBT\_VAL\_TRIGGER\_TYPE\_IQ\_POWER\_EDGE (2)|An I/Q power-edge trigger is used for signal acquisition, which is configured using the RFMXBT\_ATTR\_IQ\_POWER\_EDGE\_TRIGGER\_SLOPE attribute. |
|RFMXBT\_VAL\_TRIGGER\_TYPE\_SOFTWARE (3)|A software trigger is used for signal acquisition. |

| :- | :- |

# Digital Edge

# **RFMXBT\_ATTR\_DIGITAL\_EDGE\_TRIGGER\_SOURCE**

|**Data Type:**|char []|
| :- | :- |
|**Access:**|read/write|
|**Functions:**|RFmxBT\_SetAttributeString<br>RFmxBT\_GetAttributeString|
|**Description:**|Specifies the source terminal for the digital edge trigger. This attribute is used only when you set the RFMXBT\_ATTR\_TRIGGER\_TYPE attribute to RFMXBT\_VAL\_TRIGGER\_TYPE\_DIGITAL\_EDGE.<br><br>You do not need to use a selector string to configure or read this attribute for the default signal instance. Refer to the Selector Strings topic for information about the string syntax for named signals.<br><br>The default of this attribute is hardware dependent.<br><br>Get Function: RFmxBT\_GetDigitalEdgeTriggerSource<br>Set Function: RFmxBT\_SetDigitalEdgeTriggerSource|
|**Values:**||

|RFMXBT\_VAL\_PFI0\_STR (PFI0)|The trigger is received on PFI 0. |
| :- | :- |
|RFMXBT\_VAL\_PFI1\_STR (PFI1)|The trigger is received on PFI 1. |
|RFMXBT\_VAL\_PXI\_TRIG0\_STR (PXI\_Trig0)|The trigger is received on PXI trigger line 0. |
|RFMXBT\_VAL\_PXI\_TRIG1\_STR (PXI\_Trig1)|The trigger is received on PXI trigger line 1. |
|RFMXBT\_VAL\_PXI\_TRIG2\_STR (PXI\_Trig2)|The trigger is received on PXI trigger line 2. |
|RFMXBT\_VAL\_PXI\_TRIG3\_STR (PXI\_Trig3)|The trigger is received on PXI trigger line 3. |
|RFMXBT\_VAL\_PXI\_TRIG4\_STR (PXI\_Trig4)|The trigger is received on PXI trigger line 4. |
|RFMXBT\_VAL\_PXI\_TRIG5\_STR (PXI\_Trig5)|The trigger is received on PXI trigger line 5. |
|RFMXBT\_VAL\_PXI\_TRIG6\_STR (PXI\_Trig6)|The trigger is received on PXI trigger line 6. |
|RFMXBT\_VAL\_PXI\_TRIG7\_STR (PXI\_Trig7)|The trigger is received on PXI trigger line 7. |
|RFMXBT\_VAL\_PXI\_STAR\_STR (PXI\_STAR)|The trigger is received on PXI star trigger line. |
|RFMXBT\_VAL\_PXIE\_DSTARB\_STR (PXIe\_DStarB)|The trigger is received on the PXIe DStar B trigger line. |
|RFMXBT\_VAL\_TIMER\_EVENT\_STR (TimerEvent)|The trigger is received from the timer event. |

| :- | :- |

# **RFMXBT\_ATTR\_DIGITAL\_EDGE\_TRIGGER\_EDGE**

|**Data Type:**|int32|
| :- | :- |
|**Access:**|read/write|
|**Functions:**|RFmxBT\_SetAttributeI32<br>RFmxBT\_GetAttributeI32|
|**Description:**|Specifies the active edge for the trigger. This attribute is valid only when you set the RFMXBT\_ATTR\_TRIGGER\_TYPE attribute to RFMXBT\_VAL\_TRIGGER\_TYPE\_DIGITAL\_EDGE.<br><br>You do not need to use a selector string to configure or read this attribute for the default signal instance. Refer to the Selector Strings topic for information about the string syntax for named signals.<br><br>The default value is RFMXBT\_VAL\_DIGITAL\_EDGE\_RISING\_EDGE.<br><br>Get Function: RFmxBT\_GetDigitalEdgeTriggerEdge<br>Set Function: RFmxBT\_SetDigitalEdgeTriggerEdge|
|**Values:**||

|RFMXBT\_VAL\_DIGITAL\_EDGE\_RISING\_EDGE (0)|The trigger asserts on the rising edge of the signal. |
| :- | :- |
|RFMXBT\_VAL\_DIGITAL\_EDGE\_FALLING\_EDGE (1)|The trigger asserts on the falling edge of the signal. |

| :- | :- |

# IQ Power Edge

# **RFMXBT\_ATTR\_IQ\_POWER\_EDGE\_TRIGGER\_SOURCE**

|**Data Type:**|char []|
| :- | :- |
|**Access:**|read/write|
|**Functions:**|RFmxBT\_SetAttributeString<br>RFmxBT\_GetAttributeString|
|**Description:**|Specifies the channel from which the device monitors the trigger. This attribute is valid only when you set the RFMXBT\_ATTR\_TRIGGER\_TYPE attribute to RFMXBT\_VAL\_TRIGGER\_TYPE\_IQ\_POWER\_EDGE.<br><br>You do not need to use a selector string to configure or read this attribute for the default signal instance. Refer to the Selector Strings topic for information about the string syntax for named signals.<br><br>The default value of this attribute is hardware dependent.<br><br>Get Function: RFmxBT\_GetIQPowerEdgeTriggerSource<br>Set Function: RFmxBT\_SetIQPowerEdgeTriggerSource|

# **RFMXBT\_ATTR\_IQ\_POWER\_EDGE\_TRIGGER\_LEVEL**

|**Data Type:**|float64|
| :- | :- |
|**Access:**|read/write|
|**Functions:**|RFmxBT\_SetAttributeF64<br>RFmxBT\_GetAttributeF64|
|**Description:**|Specifies the power level at which the device triggers. The device asserts the trigger when the signal exceeds the level specified by the value of this parameter, taking into consideration the specified slope.<br><br>This value is expressed in dB when you set the RFMXBT\_ATTR\_IQ\_POWER\_EDGE\_TRIGGER\_LEVEL\_TYPE attribute to RFMXBT\_VAL\_IQ\_POWER\_EDGE\_TRIGGER\_LEVEL\_TYPE\_RELATIVE and in dBm when you set the RFMXBT\_ATTR\_IQ\_POWER\_EDGE\_TRIGGER\_LEVEL\_TYPE attribute to RFMXBT\_VAL\_IQ\_POWER\_EDGE\_TRIGGER\_LEVEL\_TYPE\_ABSOLUTE. This attribute is valid only when you set the RFMXBT\_ATTR\_TRIGGER\_TYPE attribute to RFMXBT\_VAL\_TRIGGER\_TYPE\_IQ\_POWER\_EDGE. <br><br>You do not need to use a selector string to configure or read this attribute for the default signal instance. Refer to the Selector Strings topic for information about the string syntax for named signals.<br><br>The default value is hardware dependent.<br><br>Get Function: RFmxBT\_GetIQPowerEdgeTriggerLevel<br>Set Function: RFmxBT\_SetIQPowerEdgeTriggerLevel|

# **RFMXBT\_ATTR\_IQ\_POWER\_EDGE\_TRIGGER\_LEVEL\_TYPE**

|**Data Type:**|int32|
| :- | :- |
|**Access:**|read/write|
|**Functions:**|RFmxBT\_SetAttributeI32<br>RFmxBT\_GetAttributeI32|
|**Description:**|Specifies the reference for the RFMXBT\_ATTR\_IQ\_POWER\_EDGE\_TRIGGER\_LEVEL attribute. The RFMXBT\_ATTR\_IQ\_POWER\_EDGE\_TRIGGER\_LEVEL\_TYPE attribute is used only when you set the RFMXBT\_ATTR\_TRIGGER\_TYPE attribute to RFMXBT\_VAL\_TRIGGER\_TYPE\_IQ\_POWER\_EDGE.<br><br>You do not need to use a selector string to configure or read this attribute for the default signal instance. Refer to the Selector Strings topic for information about the string syntax for named signals.<br><br>The default value is RFMXBT\_VAL\_IQ\_POWER\_EDGE\_TRIGGER\_LEVEL\_TYPE\_RELATIVE.<br><br>Get Function: RFmxBT\_GetIQPowerEdgeTriggerLevelType<br>Set Function: RFmxBT\_SetIQPowerEdgeTriggerLevelType|
|**Values:**||

|RFMXBT\_VAL\_IQ\_POWER\_EDGE\_TRIGGER\_LEVEL\_TYPE\_RELATIVE (0)|The IQ Power Edge Level attribute is relative to the value of the RFMXBT\_ATTR\_REFERENCE\_LEVEL attribute. |
| :- | :- |
|RFMXBT\_VAL\_IQ\_POWER\_EDGE\_TRIGGER\_LEVEL\_TYPE\_ABSOLUTE (1)|The IQ Power Edge Level attribute specifies the absolute power. |

| :- | :- |

# **RFMXBT\_ATTR\_IQ\_POWER\_EDGE\_TRIGGER\_SLOPE**

|**Data Type:**|int32|
| :- | :- |
|**Access:**|read/write|
|**Functions:**|RFmxBT\_SetAttributeI32<br>RFmxBT\_GetAttributeI32|
|**Description:**|Specifies whether the device asserts the trigger when the signal power is rising or when it is falling. The device asserts the trigger when the signal power exceeds the specified level with the slope you specify. This attribute is used only when you set the RFMXBT\_ATTR\_TRIGGER\_TYPE attribute to RFMXBT\_VAL\_TRIGGER\_TYPE\_IQ\_POWER\_EDGE.<br><br>You do not need to use a selector string to configure or read this attribute for the default signal instance. Refer to the Selector Strings topic for information about the string syntax for named signals.<br><br>The default value is RFMXBT\_VAL\_IQ\_POWER\_EDGE\_RISING\_SLOPE.<br><br>Get Function: RFmxBT\_GetIQPowerEdgeTriggerSlope<br>Set Function: RFmxBT\_SetIQPowerEdgeTriggerSlope|
|**Values:**||

|RFMXBT\_VAL\_IQ\_POWER\_EDGE\_RISING\_SLOPE (0)|The trigger asserts when the signal power is rising. |
| :- | :- |
|RFMXBT\_VAL\_IQ\_POWER\_EDGE\_FALLING\_SLOPE (1)|The trigger asserts when the signal power is falling. |

| :- | :- |

# **RFMXBT\_ATTR\_TRIGGER\_DELAY**

|**Data Type:**|float64|
| :- | :- |
|**Access:**|read/write|
|**Functions:**|RFmxBT\_SetAttributeF64<br>RFmxBT\_GetAttributeF64|
|**Description:**|Specifies the trigger delay time. This value is expressed in seconds.<br><br>If the delay is negative, the measurement acquires pretrigger samples. If the delay is positive, the measurement acquires posttrigger samples.<br><br>You do not need to use a selector string to configure or read this attribute for the default signal instance. Refer to the Selector Strings topic for information about the string syntax for named signals.<br><br>The default value is 0.<br><br>Get Function: RFmxBT\_GetTriggerDelay<br>Set Function: RFmxBT\_SetTriggerDelay|

# Minimum Quiet Time

# **RFMXBT\_ATTR\_TRIGGER\_MINIMUM\_QUIET\_TIME\_MODE**

|**Data Type:**|int32|
| :- | :- |
|**Access:**|read/write|
|**Functions:**|RFmxBT\_SetAttributeI32<br>RFmxBT\_GetAttributeI32|
|**Description:**|Specifies whether the measurement computes the minimum quiet time used for triggering.<br><br>You do not need to use a selector string to configure or read this attribute for the default signal instance. Refer to the Selector Strings topic for information about the string syntax for named signals.<br><br>The default value is RFMXBT\_VAL\_TRIGGER\_MINIMUM\_QUIET\_TIME\_MODE\_AUTO.<br><br>Get Function: RFmxBT\_GetTriggerMinimumQuietTimeMode<br>Set Function: RFmxBT\_SetTriggerMinimumQuietTimeMode|
|**Values:**||

|RFMXBT\_VAL\_TRIGGER\_MINIMUM\_QUIET\_TIME\_MODE\_MANUAL (0)|The minimum quiet time for triggering is the value of the Trigger Min Quiet Time attribute. |
| :- | :- |
|RFMXBT\_VAL\_TRIGGER\_MINIMUM\_QUIET\_TIME\_MODE\_AUTO (1)|The measurement computes the minimum quiet time used for triggering. |

| :- | :- |

# **RFMXBT\_ATTR\_TRIGGER\_MINIMUM\_QUIET\_TIME\_DURATION**

|**Data Type:**|float64|
| :- | :- |
|**Access:**|read/write|
|**Functions:**|RFmxBT\_SetAttributeF64<br>RFmxBT\_GetAttributeF64|
|**Description:**|Specifies the time duration for which the signal must be quiet before the signal analyzer arms the I/Q power edge trigger. This value is expressed in seconds.<br><br>If you set the RFMXBT\_ATTR\_IQ\_POWER\_EDGE\_TRIGGER\_SLOPE attribute to RFMXBT\_VAL\_IQ\_POWER\_EDGE\_RISING\_SLOPE, the signal is quiet below the trigger level. If you set the RFMXBT\_ATTR\_IQ\_POWER\_EDGE\_TRIGGER\_SLOPE attribute to RFMXBT\_VAL\_IQ\_POWER\_EDGE\_FALLING\_SLOPE, the signal is quiet above the trigger level.<br><br>You do not need to use a selector string to configure or read this attribute for the default signal instance. Refer to the Selector Strings topic for information about the string syntax for named signals.<br><br>The default value of this attribute is hardware dependent.<br><br>Get Function: RFmxBT\_GetTriggerMinimumQuietTimeDuration<br>Set Function: RFmxBT\_SetTriggerMinimumQuietTimeDuration|


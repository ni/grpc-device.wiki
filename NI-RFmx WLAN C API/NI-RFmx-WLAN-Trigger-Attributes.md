# Trigger Attributes
  - [**RFMXWLAN\_ATTR\_TRIGGER\_TYPE**](#RFMXWLAN_ATTR_TRIGGER_TYPE)
  - [**Digital Edge**](#digital-edge)
    - [**RFMXWLAN\_ATTR\_DIGITAL\_EDGE\_TRIGGER\_SOURCE**](#RFMXWLAN_ATTR_DIGITAL_EDGE_TRIGGER_SOURCE)
    - [**RFMXWLAN\_ATTR\_DIGITAL\_EDGE\_TRIGGER\_EDGE**](#RFMXWLAN_ATTR_DIGITAL_EDGE_TRIGGER_EDGE)
  - [**IQ Power Edge**](#iq-power-edge)
    - [**RFMXWLAN\_ATTR\_IQ\_POWER\_EDGE\_TRIGGER\_SOURCE**](#RFMXWLAN_ATTR_IQ_POWER_EDGE_TRIGGER_SOURCE)
    - [**RFMXWLAN\_ATTR\_IQ\_POWER\_EDGE\_TRIGGER\_LEVEL**](#RFMXWLAN_ATTR_IQ_POWER_EDGE_TRIGGER_LEVEL)
    - [**RFMXWLAN\_ATTR\_IQ\_POWER\_EDGE\_TRIGGER\_LEVEL\_TYPE**](#RFMXWLAN_ATTR_IQ_POWER_EDGE_TRIGGER_LEVEL_TYPE)
    - [**RFMXWLAN\_ATTR\_IQ\_POWER\_EDGE\_TRIGGER\_SLOPE**](#RFMXWLAN_ATTR_IQ_POWER_EDGE_TRIGGER_SLOPE)
  - [**RFMXWLAN\_ATTR\_TRIGGER\_DELAY**](#RFMXWLAN_ATTR_TRIGGER_DELAY)
  - [**Minimum Quiet Time**](#minimum-quiet-time)
    - [**RFMXWLAN\_ATTR\_TRIGGER\_MINIMUM\_QUIET\_TIME\_MODE**](#RFMXWLAN_ATTR_TRIGGER_MINIMUM_QUIET_TIME_MODE)
    - [**RFMXWLAN\_ATTR\_TRIGGER\_MINIMUM\_QUIET\_TIME\_DURATION**](#RFMXWLAN_ATTR_TRIGGER_MINIMUM_QUIET_TIME_DURATION)
  - [**Gating**](#gating)
    - [**RFMXWLAN\_ATTR\_TRIGGER\_GATE\_ENABLED**](#RFMXWLAN_ATTR_TRIGGER_GATE_ENABLED)
    - [**RFMXWLAN\_ATTR\_TRIGGER\_GATE\_LENGTH**](#RFMXWLAN_ATTR_TRIGGER_GATE_LENGTH)
# **RFMXWLAN\_ATTR\_TRIGGER\_TYPE**

|**Data Type:**|int32|
| :- | :- |
|**Access:**|read/write|
|**Functions:**|RFmxWLAN\_SetAttributeI32<br>RFmxWLAN\_GetAttributeI32|
|**Description:**|Specifies the trigger type.<br><br>You do not need to use a selector string to configure or read this attribute for the default signal instance. Refer to the Selector Strings topic for information about the string syntax for named signals.<br><br>The default value is RFMXWLAN\_VAL\_TRIGGER\_TYPE\_IQ\_POWER\_EDGE.<br><br>Get Function: RFmxWLAN\_GetTriggerType<br>Set Function: RFmxWLAN\_SetTriggerType|
|**Values:**||

|RFMXWLAN\_VAL\_TRIGGER\_TYPE\_NONE (0)|No reference trigger is configured. |
| :- | :- |
|RFMXWLAN\_VAL\_TRIGGER\_TYPE\_DIGITAL\_EDGE (1)|The reference trigger is not asserted until a digital edge is detected. The source of the digital edge is specified using the RFMXWLAN\_ATTR\_DIGITAL\_EDGE\_TRIGGER\_SOURCE attribute. |
|RFMXWLAN\_VAL\_TRIGGER\_TYPE\_IQ\_POWER\_EDGE (2)|The reference trigger is asserted when the signal changes past the level specified by the slope (rising or falling), which is configured using the RFMXWLAN\_ATTR\_IQ\_POWER\_EDGE\_TRIGGER\_SLOPE attribute. |
|RFMXWLAN\_VAL\_TRIGGER\_TYPE\_SOFTWARE (3)|The reference trigger is not asserted until a software trigger occurs. |

| :- | :- |

# Digital Edge

# **RFMXWLAN\_ATTR\_DIGITAL\_EDGE\_TRIGGER\_SOURCE**

|**Data Type:**|char []|
| :- | :- |
|**Access:**|read/write|
|**Functions:**|RFmxWLAN\_SetAttributeString<br>RFmxWLAN\_GetAttributeString|
|**Description:**|Specifies the source terminal for the digital edge trigger. This attribute is used only when you set the RFMXWLAN\_ATTR\_TRIGGER\_TYPE attribute to RFMXWLAN\_VAL\_TRIGGER\_TYPE\_DIGITAL\_EDGE.<br><br>On a MIMO session, this attribute configures the digital edge trigger on the master port. By default, the RFMXWLAN\_ATTR\_SELECTED\_PORTS attribute is configured to 'segment0/chain0' and is considered as the master port.<br><br>You do not need to use a selector string to configure or read this attribute for the default signal instance. Refer to the Selector Strings topic for information about the string syntax for named signals.<br><br>The default value of this attribute is hardware dependent.<br><br>Get Function: RFmxWLAN\_GetDigitalEdgeTriggerSource<br>Set Function: RFmxWLAN\_SetDigitalEdgeTriggerSource|
|**Values:**||

|RFMXWLAN\_VAL\_PFI0\_STR (PFI0)|The trigger is received on PFI 0. |
| :- | :- |
|RFMXWLAN\_VAL\_PFI1\_STR (PFI1)|The trigger is received on PFI 1. |
|RFMXWLAN\_VAL\_PXI\_TRIG0\_STR (PXI\_Trig0)|The trigger is received on PXI trigger line 0. |
|RFMXWLAN\_VAL\_PXI\_TRIG1\_STR (PXI\_Trig1)|The trigger is received on PXI trigger line 1. |
|RFMXWLAN\_VAL\_PXI\_TRIG2\_STR (PXI\_Trig2)|The trigger is received on PXI trigger line 2. |
|RFMXWLAN\_VAL\_PXI\_TRIG3\_STR (PXI\_Trig3)|The trigger is received on PXI trigger line 3. |
|RFMXWLAN\_VAL\_PXI\_TRIG4\_STR (PXI\_Trig4)|The trigger is received on PXI trigger line 4. |
|RFMXWLAN\_VAL\_PXI\_TRIG5\_STR (PXI\_Trig5)|The trigger is received on PXI trigger line 5. |
|RFMXWLAN\_VAL\_PXI\_TRIG6\_STR (PXI\_Trig6)|The trigger is received on PXI trigger line 6. |
|RFMXWLAN\_VAL\_PXI\_TRIG7\_STR (PXI\_Trig7)|The trigger is received on PXI trigger line 7. |
|RFMXWLAN\_VAL\_PXI\_STAR\_STR (PXI\_STAR)|The trigger is received on the PXI star trigger line. |
|RFMXWLAN\_VAL\_PXIE\_DSTARB\_STR (PXIe\_DStarB)|The trigger is received on the PXIe DStar B trigger line. |
|RFMXWLAN\_VAL\_TIMER\_EVENT\_STR (TimerEvent)|The trigger is received from the timer event. |

| :- | :- |

# **RFMXWLAN\_ATTR\_DIGITAL\_EDGE\_TRIGGER\_EDGE**

|**Data Type:**|int32|
| :- | :- |
|**Access:**|read/write|
|**Functions:**|RFmxWLAN\_SetAttributeI32<br>RFmxWLAN\_GetAttributeI32|
|**Description:**|Specifies the active edge for the trigger. This attribute is used only when you set the RFMXWLAN\_ATTR\_TRIGGER\_TYPE attribute to RFMXWLAN\_VAL\_TRIGGER\_TYPE\_DIGITAL\_EDGE.<br><br>You do not need to use a selector string to configure or read this attribute for the default signal instance. Refer to the Selector Strings topic for information about the string syntax for named signals.<br><br>The default value is RFMXWLAN\_VAL\_DIGITAL\_EDGE\_RISING\_EDGE.<br><br>Get Function: RFmxWLAN\_GetDigitalEdgeTriggerEdge<br>Set Function: RFmxWLAN\_SetDigitalEdgeTriggerEdge|
|**Values:**||

|RFMXWLAN\_VAL\_DIGITAL\_EDGE\_RISING\_EDGE (0)|The trigger asserts on the rising edge of the signal. |
| :- | :- |
|RFMXWLAN\_VAL\_DIGITAL\_EDGE\_FALLING\_EDGE (1)|The trigger asserts on the falling edge of the signal. |

| :- | :- |

# IQ Power Edge

# **RFMXWLAN\_ATTR\_IQ\_POWER\_EDGE\_TRIGGER\_SOURCE**

|**Data Type:**|char []|
| :- | :- |
|**Access:**|read/write|
|**Functions:**|RFmxWLAN\_SetAttributeString<br>RFmxWLAN\_GetAttributeString|
|**Description:**|Specifies the channel from which the device monitors the trigger. This attribute is used only when you set the RFMXWLAN\_ATTR\_TRIGGER\_TYPE attribute to RFMXWLAN\_VAL\_TRIGGER\_TYPE\_IQ\_POWER\_EDGE.<br><br>On a MIMO session, this attribute configures the IQ Power edge trigger on the master port. By default, the RFMXWLAN\_ATTR\_SELECTED\_PORTS attribute is configured to 'segment0/chain0' and is considered as the master port.<br><br>You do not need to use a selector string to configure or read this attribute for the default signal instance. Refer to the Selector Strings topic for information about the string syntax for named signals.<br><br>The default value of this attribute is hardware dependent.<br><br>Get Function: RFmxWLAN\_GetIQPowerEdgeTriggerSource<br>Set Function: RFmxWLAN\_SetIQPowerEdgeTriggerSource|

# **RFMXWLAN\_ATTR\_IQ\_POWER\_EDGE\_TRIGGER\_LEVEL**

|**Data Type:**|float64|
| :- | :- |
|**Access:**|read/write|
|**Functions:**|RFmxWLAN\_SetAttributeF64<br>RFmxWLAN\_GetAttributeF64|
|**Description:**|Specifies the power level at which the device triggers. This value is expressed in dB when you set the RFMXWLAN\_ATTR\_IQ\_POWER\_EDGE\_TRIGGER\_LEVEL\_TYPE attribute to RFMXWLAN\_VAL\_IQ\_POWER\_EDGE\_TRIGGER\_LEVEL\_TYPE\_RELATIVE and in dBm when you set the RFMXWLAN\_ATTR\_IQ\_POWER\_EDGE\_TRIGGER\_LEVEL\_TYPE attribute to RFMXWLAN\_VAL\_IQ\_POWER\_EDGE\_TRIGGER\_LEVEL\_TYPE\_ABSOLUTE.<br><br>The device asserts the trigger when the signal exceeds the level specified by the value of this attribute, taking into consideration the specified slope. This attribute is used only when you set the RFMXWLAN\_ATTR\_TRIGGER\_TYPE attribute to RFMXWLAN\_VAL\_TRIGGER\_TYPE\_IQ\_POWER\_EDGE.<br><br>You do not need to use a selector string to configure or read this attribute for the default signal instance. Refer to the Selector String topic for information about the string syntax for named signals.<br><br>The default value of this attribute is hardware dependent.<br><br>Get Function: RFmxWLAN\_GetIQPowerEdgeTriggerLevel<br>Set Function: RFmxWLAN\_SetIQPowerEdgeTriggerLevel|

# **RFMXWLAN\_ATTR\_IQ\_POWER\_EDGE\_TRIGGER\_LEVEL\_TYPE**

|**Data Type:**|int32|
| :- | :- |
|**Access:**|read/write|
|**Functions:**|RFmxWLAN\_SetAttributeI32<br>RFmxWLAN\_GetAttributeI32|
|**Description:**|Specifies the reference for the RFMXWLAN\_ATTR\_IQ\_POWER\_EDGE\_TRIGGER\_LEVEL attribute. The RFMXWLAN\_ATTR\_IQ\_POWER\_EDGE\_TRIGGER\_LEVEL\_TYPE attribute is used only when you set the RFMXWLAN\_ATTR\_TRIGGER\_TYPE attribute to RFMXWLAN\_VAL\_TRIGGER\_TYPE\_IQ\_POWER\_EDGE.<br><br>You do not need to use a selector string to configure or read this attribute for the default signal instance. Refer to the Selector String topic for information about the string syntax for named signals.<br><br>The default value is RFMXWLAN\_VAL\_IQ\_POWER\_EDGE\_TRIGGER\_LEVEL\_TYPE\_RELATIVE.<br><br>Get Function: RFmxWLAN\_GetIQPowerEdgeTriggerLevelType<br>Set Function: RFmxWLAN\_SetIQPowerEdgeTriggerLevelType|
|**Values:**||

|RFMXWLAN\_VAL\_IQ\_POWER\_EDGE\_TRIGGER\_LEVEL\_TYPE\_RELATIVE (0)|The IQ Power Edge Level attribute is relative to the value of the RFMXWLAN\_ATTR\_REFERENCE\_LEVEL attribute. |
| :- | :- |
|RFMXWLAN\_VAL\_IQ\_POWER\_EDGE\_TRIGGER\_LEVEL\_TYPE\_ABSOLUTE (1)|The IQ Power Edge Level attribute specifies the absolute power. |

| :- | :- |

# **RFMXWLAN\_ATTR\_IQ\_POWER\_EDGE\_TRIGGER\_SLOPE**

|**Data Type:**|int32|
| :- | :- |
|**Access:**|read/write|
|**Functions:**|RFmxWLAN\_SetAttributeI32<br>RFmxWLAN\_GetAttributeI32|
|**Description:**|Specifies whether the device asserts the trigger when the signal power is rising or falling.<br><br>The device asserts the trigger when the signal power exceeds the specified level with the slope you specify. This attribute is used only when you set the RFMXWLAN\_ATTR\_TRIGGER\_TYPE attribute to RFMXWLAN\_VAL\_TRIGGER\_TYPE\_IQ\_POWER\_EDGE.<br><br>You do not need to use a selector string to configure or read this attribute for the default signal instance. Refer to the Selector Strings topic for information about the string syntax for named signals.<br><br>The default value is RFMXWLAN\_VAL\_IQ\_POWER\_EDGE\_RISING\_SLOPE.<br><br>Get Function: RFmxWLAN\_GetIQPowerEdgeTriggerSlope<br>Set Function: RFmxWLAN\_SetIQPowerEdgeTriggerSlope|
|**Values:**||

|RFMXWLAN\_VAL\_IQ\_POWER\_EDGE\_RISING\_SLOPE (0)|The trigger asserts when the signal power is rising. |
| :- | :- |
|RFMXWLAN\_VAL\_IQ\_POWER\_EDGE\_FALLING\_SLOPE (1)|The trigger asserts when the signal power is falling. |

| :- | :- |

# **RFMXWLAN\_ATTR\_TRIGGER\_DELAY**

|**Data Type:**|float64|
| :- | :- |
|**Access:**|read/write|
|**Functions:**|RFmxWLAN\_SetAttributeF64<br>RFmxWLAN\_GetAttributeF64|
|**Description:**|Specifies the trigger delay time. This value is expressed in seconds.<br><br>If the delay is negative, the measurement acquires pre-trigger samples. If the delay is positive, the measurement acquires post-trigger samples.<br><br>You do not need to use a selector string to configure or read this attribute for the default signal instance. Refer to the Selector Strings topic for information about the string syntax for named signals.<br><br>The default value is RFmxWLAN measurement dependent.<br><br>Get Function: RFmxWLAN\_GetTriggerDelay<br>Set Function: RFmxWLAN\_SetTriggerDelay|

# Minimum Quiet Time

# **RFMXWLAN\_ATTR\_TRIGGER\_MINIMUM\_QUIET\_TIME\_MODE**

|**Data Type:**|int32|
| :- | :- |
|**Access:**|read/write|
|**Functions:**|RFmxWLAN\_SetAttributeI32<br>RFmxWLAN\_GetAttributeI32|
|**Description:**|Specifies whether the measurement computes the minimum quiet time used for triggering.<br><br>You do not need to use a selector string to configure or read this attribute for the default signal instance. Refer to the Selector Strings topic for information about the string syntax for named signals.<br><br>The default value is RFMXWLAN\_VAL\_TRIGGER\_MINIMUM\_QUIET\_TIME\_MODE\_AUTO.<br><br>Get Function: RFmxWLAN\_GetTriggerMinimumQuietTimeMode<br>Set Function: RFmxWLAN\_SetTriggerMinimumQuietTimeMode|
|**Values:**||

|RFMXWLAN\_VAL\_TRIGGER\_MINIMUM\_QUIET\_TIME\_MODE\_MANUAL (0)|The minimum quiet time for triggering is the value of the Trigger Min Quiet Time Duration attribute. |
| :- | :- |
|RFMXWLAN\_VAL\_TRIGGER\_MINIMUM\_QUIET\_TIME\_MODE\_AUTO (1)|The measurement computes the minimum quiet time used for triggering. |

| :- | :- |

# **RFMXWLAN\_ATTR\_TRIGGER\_MINIMUM\_QUIET\_TIME\_DURATION**

|**Data Type:**|float64|
| :- | :- |
|**Access:**|read/write|
|**Functions:**|RFmxWLAN\_SetAttributeF64<br>RFmxWLAN\_GetAttributeF64|
|**Description:**|Specifies the time duration for which the signal must be quiet before the signal analyzer arms the I/Q power edge trigger. This value is expressed in seconds.<br><br>If you set the RFMXWLAN\_ATTR\_IQ\_POWER\_EDGE\_TRIGGER\_SLOPE attribute to RFMXWLAN\_VAL\_IQ\_POWER\_EDGE\_RISING\_SLOPE, the signal is quiet below the trigger level. If you set the RFMXWLAN\_ATTR\_IQ\_POWER\_EDGE\_TRIGGER\_SLOPE attribute to RFMXWLAN\_VAL\_IQ\_POWER\_EDGE\_FALLING\_SLOPE, the signal is quiet above the trigger level.<br><br>You do not need to use a selector string to configure or read this attribute for the default signal instance. Refer to the Selector Strings topic for information about the string syntax for named signals.<br><br>The default value of this attribute is hardware dependent.<br><br>Get Function: RFmxWLAN\_GetTriggerMinimumQuietTimeDuration<br>Set Function: RFmxWLAN\_SetTriggerMinimumQuietTimeDuration|

# Gating

# **RFMXWLAN\_ATTR\_TRIGGER\_GATE\_ENABLED**

|**Data Type:**|int32|
| :- | :- |
|**Access:**|read/write|
|**Functions:**|RFmxWLAN\_SetAttributeI32<br>RFmxWLAN\_GetAttributeI32|
|**Description:**|Enables time-domain gating of the acquired signal for SEM measurement.<br><br>If you set this attribute to True and the required measurement interval exceeds the value you set for the RFMXWLAN\_ATTR\_TRIGGER\_GATE\_LENGTH attribute, then the measurement restricts the acquisition duration of each record to RFMXWLAN\_ATTR\_TRIGGER\_GATE\_LENGTH attribute and acquires as many additional records as necessary for the required measurement interval. If you want to ignore the idle duration between multiple PPDUs during an SEM measurement, you must set RFMXWLAN\_ATTR\_TRIGGER\_GATE\_ENABLED to True and set RFMXWLAN\_ATTR\_TRIGGER\_GATE\_LENGTH to a value less than or equal to the length of the PPDU under analysis. This value is expressed in seconds. <br><br>You do not need to use a selector string to configure or read this attribute for the default signal instance. Refer to the Selector Strings topic for information about the string syntax for named signals.<br><br>The default value is RFMXWLAN\_VAL\_TRIGGER\_GATE\_ENABLED\_FALSE.<br><br>Get Function: RFmxWLAN\_GetTriggerGateEnabled<br>Set Function: RFmxWLAN\_SetTriggerGateEnabled|
|**Values:**||

|RFMXWLAN\_VAL\_TRIGGER\_GATE\_ENABLED\_FALSE (0)|Gate for SEM measurements is disabled. |
| :- | :- |
|RFMXWLAN\_VAL\_TRIGGER\_GATE\_ENABLED\_TRUE (1)|Gate for SEM measurements is enabled. |

| :- | :- |

# **RFMXWLAN\_ATTR\_TRIGGER\_GATE\_LENGTH**

|**Data Type:**|float64|
| :- | :- |
|**Access:**|read/write|
|**Functions:**|RFmxWLAN\_SetAttributeF64<br>RFmxWLAN\_GetAttributeF64|
|**Description:**|Specifies the maximum duration of time for each record used for computing the spectrum when you are performing an SEM measurement and when you set the RFMXWLAN\_ATTR\_TRIGGER\_GATE\_ENABLED attribute to RFMXWLAN\_VAL\_TRIGGER\_GATE\_ENABLED\_TRUE.<br><br>If the measurement interval required to perform the measurement exceeds the gate length, the measurement acquires as many additional records as necessary to honor the required measurement interval. This value is expressed in seconds. <br><br>You do not need to use a selector string to configure or read this attribute for the default signal instance. Refer to the Selector Strings topic for information about the string syntax for named signals.<br><br>The default value is 1 millisecond.<br><br>Get Function: RFmxWLAN\_GetTriggerGateLength<br>Set Function: RFmxWLAN\_SetTriggerGateLength|


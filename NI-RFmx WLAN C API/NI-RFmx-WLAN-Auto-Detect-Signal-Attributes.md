# Auto Detect Signal Attributes
  - [**RFMXWLAN\_ATTR\_AUTO\_DETECT\_SIGNAL\_DETECTED\_STANDARD**](#RFMXWLAN_ATTR_AUTO_DETECT_SIGNAL_DETECTED_STANDARD)
  - [**RFMXWLAN\_ATTR\_AUTO\_DETECT\_SIGNAL\_DETECTED\_CHANNEL\_BANDWIDTH**](#RFMXWLAN_ATTR_AUTO_DETECT_SIGNAL_DETECTED_CHANNEL_BANDWIDTH)
  - [**RFMXWLAN\_ATTR\_AUTO\_DETECT\_SIGNAL\_DETECTED\_BURST\_LENGTH**](#RFMXWLAN_ATTR_AUTO_DETECT_SIGNAL_DETECTED_BURST_LENGTH)
# **RFMXWLAN\_ATTR\_AUTO\_DETECT\_SIGNAL\_DETECTED\_STANDARD**

|**Data Type:**|int32|
| :- | :- |
|**Access:**|read only|
|**Functions:**|RFmxWLAN\_GetAttributeI32|
|**Description:**|Returns the standard detected by the RFmxWLAN\_AutoDetectSignal function.<br><br>You do not need to use a selector string to configure or read this attribute for the default signal instance. Refer to the Selector Strings topic for information about the string syntax for named signals.<br><br>Get Function: RFmxWLAN\_GetDetectedStandard|

# **RFMXWLAN\_ATTR\_AUTO\_DETECT\_SIGNAL\_DETECTED\_CHANNEL\_BANDWIDTH**

|**Data Type:**|float64|
| :- | :- |
|**Access:**|read only|
|**Functions:**|RFmxWLAN\_GetAttributeF64|
|**Description:**|Returns the channel bandwidth detected by the RFmxWLAN\_AutoDetectSignal. The value is expressed in Hz.<br><br>You do not need to use a selector string to configure or read this attribute for the default signal instance. Refer to the Selector Strings topic for information about the string syntax for named signals.<br><br>Get Function: RFmxWLAN\_GetDetectedChannelBandwidth|

# **RFMXWLAN\_ATTR\_AUTO\_DETECT\_SIGNAL\_DETECTED\_BURST\_LENGTH**

|**Data Type:**|float64|
| :- | :- |
|**Access:**|read only|
|**Functions:**|RFmxWLAN\_GetAttributeF64|
|**Description:**|Returns the duration of the packet detected by the RFmxWLAN\_AutoDetectSignal function. The value is expressed in seconds.<br><br><br><br>You do not need to use a selector string to configure or read this attribute for the default signal instance. Refer to the Selector Strings topic for information about the string syntax for named signals.<br><br>Get Function: RFmxWLAN\_GetDetectedBurstLength|


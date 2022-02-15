# General Attributes
  - [**RFMXBT\_ATTR\_SELECTED\_PORTS**](#RFMXBT_ATTR_SELECTED_PORTS)
  - [**RFMXBT\_ATTR\_CENTER\_FREQUENCY**](#RFMXBT_ATTR_CENTER_FREQUENCY)
  - [**RFMXBT\_ATTR\_REFERENCE\_LEVEL**](#RFMXBT_ATTR_REFERENCE_LEVEL)
  - [**RFMXBT\_ATTR\_EXTERNAL\_ATTENUATION**](#RFMXBT_ATTR_EXTERNAL_ATTENUATION)
  - [**RFMXBT\_ATTR\_REFERENCE\_LEVEL\_HEADROOM**](#RFMXBT_ATTR_REFERENCE_LEVEL_HEADROOM)
  - [**RFMXBT\_ATTR\_CHANNEL\_NUMBER**](#RFMXBT_ATTR_CHANNEL_NUMBER)
  - [**RFMXBT\_ATTR\_RESULT\_FETCH\_TIMEOUT**](#RFMXBT_ATTR_RESULT_FETCH_TIMEOUT)
# **RFMXBT\_ATTR\_SELECTED\_PORTS**

|**Data Type:**|char []|
| :- | :- |
|**Access:**|read/write|
|**Functions:**|RFmxBT\_SetAttributeString<br>RFmxBT\_GetAttributeString|
|**Description:**|Specifies the instrument port to be configured to acquire a signal. Use RFmxInstr\_GetAvailablePorts function to get the valid port names.<br><br>You do not need to use a selector string to configure or read this attribute for the default signal instance. Refer to the Selector Strings topic for information about the string syntax for named signals.<br><br>Valid values<br><br>PXIe-5830 if0, if1 <br><br>PXIe-5831/5832 if0, if1, rf(0-1)/port(x), where 0-1 indicates one (0) or two (1) mmRH-5582 connections and x is the port number on the mmRH-5582 front panel <br><br>Other devices '' (empty string) <br><br><br>Default values<br><br>PXIe-5830/5831/5832 if1 <br><br>Other devices '' (empty string) <br><br><br>Get Function: RFmxBT\_GetSelectedPorts<br>Set Function: RFmxBT\_SetSelectedPorts|

# **RFMXBT\_ATTR\_CENTER\_FREQUENCY**

|**Data Type:**|float64|
| :- | :- |
|**Access:**|read/write|
|**Functions:**|RFmxBT\_SetAttributeF64<br>RFmxBT\_GetAttributeF64|
|**Description:**|Specifies the expected carrier frequency of the RF signal that needs to be acquired. This value is expressed in Hz. The signal analyzer tunes to this frequency.<br><br>You do not need to use a selector string to configure or read this attribute for the default signal instance. Refer to the Selector Strings topic for information about the string syntax for named signals.<br><br>The default value is hardware dependent. The default value for the devices PXIe-5645/5820 is 0 Hz. The default value for devices PXIe-5644/5646/5840/5663/5663E/5665/5668R is 2.402 GHz.<br><br>Get Function: RFmxBT\_GetCenterFrequency<br>Set Function: RFmxBT\_SetCenterFrequency|

# **RFMXBT\_ATTR\_REFERENCE\_LEVEL**

|**Data Type:**|float64|
| :- | :- |
|**Access:**|read/write|
|**Functions:**|RFmxBT\_SetAttributeF64<br>RFmxBT\_GetAttributeF64|
|**Description:**|Specifies the reference level that represents the maximum expected power of the RF input signal. This value is expressed in dBm for RF devices and Vpk-pk for baseband devices.<br><br>You do not need to use a selector string to configure or read this attribute for the default signal instance. Refer to the Selector Strings topic for information about the string syntax for named signals.<br><br>The default value of this attribute is hardware dependent.<br><br>Get Function: RFmxBT\_GetReferenceLevel<br>Set Function: RFmxBT\_SetReferenceLevel|

# **RFMXBT\_ATTR\_EXTERNAL\_ATTENUATION**

|**Data Type:**|float64|
| :- | :- |
|**Access:**|read/write|
|**Functions:**|RFmxBT\_SetAttributeF64<br>RFmxBT\_GetAttributeF64|
|**Description:**|Specifies the attenuation of a switch (or cable) connected to the RF IN connector of the signal analyzer. This value is expressed in dB.<br><br>You do not need to use a selector string to configure or read this attribute for the default signal instance. Refer to the Selector Strings topic for information about the string syntax for named signals.<br><br>For more information about attenuation, refer to the Attenuation and Signal Levels topic for your device in the NI RF Vector Signal Analyzers Help.<br><br>The default value is 0.<br><br>Get Function: RFmxBT\_GetExternalAttenuation<br>Set Function: RFmxBT\_SetExternalAttenuation|

# **RFMXBT\_ATTR\_REFERENCE\_LEVEL\_HEADROOM**

|**Data Type:**|float64|
| :- | :- |
|**Access:**|read/write|
|**Functions:**|RFmxBT\_SetAttributeF64<br>RFmxBT\_GetAttributeF64|
|**Description:**|Specifies the margin RFmx adds to the RFMXBT\_ATTR\_REFERENCE\_LEVEL attribute. The margin avoids clipping and overflow warnings if the input signal exceeds the configured reference level.<br><br>RFmx configures the input gain to avoid clipping and associated overflow warnings provided the instantaneous power of the input signal remains within the RFMXBT\_ATTR\_REFERENCE\_LEVEL plus the RFMXBT\_ATTR\_REFERENCE\_LEVEL\_HEADROOM. If you know the input power of the signal precisely or previously included the margin in the RFMXBT\_ATTR\_REFERENCE\_LEVEL, you could improve the signal-to-noise ratio by reducing the RFMXBT\_ATTR\_REFERENCE\_LEVEL\_HEADROOM. <br><br>You do not need to use a selector string to configure or read this attribute for the default signal instance. Refer to the Selector Strings topic for information about the string syntax for named signals. <br><br>Supported devices: PXIe-5668R, PXIe-5830/5831/5832/5840/5841.<br><br>Default values <br><br>PXIe-5668 6 dB <br><br>PXIe-5830/5831/5832/5841 1 dB <br><br>PXIe-5840 0 dB <br><br><br>Get Function: RFmxBT\_GetReferenceLevelHeadroom<br>Set Function: RFmxBT\_SetReferenceLevelHeadroom|

# **RFMXBT\_ATTR\_CHANNEL\_NUMBER**

|**Data Type:**|int32|
| :- | :- |
|**Access:**|read/write|
|**Functions:**|RFmxBT\_SetAttributeI32<br>RFmxBT\_GetAttributeI32|
|**Description:**|Specifies the RF channel number of the signal generated by the device under test (DUT), as defined in the bluetooth specification. This attribute is applicable when you enable the ACP measurement and when you set the RFMXBT\_ATTR\_ACP\_OFFSET\_CHANNEL\_MODE attribute to RFMXBT\_VAL\_ACP\_OFFSET\_CHANNEL\_MODE\_INBAND.<br><br>You do not need to use a selector string to configure or read this attribute for the default signal instance. Refer to the Selector Strings topic for information about the string syntax for named signals.<br><br>The default value is 0.<br><br>Get Function: RFmxBT\_GetChannelNumber<br>Set Function: RFmxBT\_SetChannelNumber|

# **RFMXBT\_ATTR\_RESULT\_FETCH\_TIMEOUT**

|**Data Type:**|float64|
| :- | :- |
|**Access:**|read/write|
|**Functions:**|RFmxBT\_SetAttributeF64<br>RFmxBT\_GetAttributeF64|
|**Description:**|Specifies the time, in seconds, to wait before results are available in the RFmxBT\_AttributeNode. Set this value to a time longer than expected for fetching the measurement. A value of -1 specifies that the RFmxBT Attribute Node waits until the measurement is complete.<br><br>You do not need to use a selector string to configure or read this attribute for the default signal instance. Refer to the Selector Strings topic for information about the string syntax for named signals.<br><br>The default value is 10.<br><br>Get Function: RFmxBT\_GetResultFetchTimeout<br>Set Function: RFmxBT\_SetResultFetchTimeout|


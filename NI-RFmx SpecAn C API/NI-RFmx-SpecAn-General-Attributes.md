# General Attributes
  - [**RFMXSPECAN\_ATTR\_SELECTED\_PORTS**](#RFMXSPECAN_ATTR_SELECTED_PORTS)
  - [**RFMXSPECAN\_ATTR\_CENTER\_FREQUENCY**](#RFMXSPECAN_ATTR_CENTER_FREQUENCY)
  - [**RFMXSPECAN\_ATTR\_REFERENCE\_LEVEL**](#RFMXSPECAN_ATTR_REFERENCE_LEVEL)
  - [**RFMXSPECAN\_ATTR\_EXTERNAL\_ATTENUATION**](#RFMXSPECAN_ATTR_EXTERNAL_ATTENUATION)
  - [**RFMXSPECAN\_ATTR\_REFERENCE\_LEVEL\_HEADROOM**](#RFMXSPECAN_ATTR_REFERENCE_LEVEL_HEADROOM)
  - [**RFMXSPECAN\_ATTR\_RESULT\_FETCH\_TIMEOUT**](#RFMXSPECAN_ATTR_RESULT_FETCH_TIMEOUT)
# **RFMXSPECAN\_ATTR\_SELECTED\_PORTS**

|**Data Type:**|char []|
| :- | :- |
|**Access:**|read/write|
|**Functions:**|RFmxSpecAn\_SetAttributeString<br>RFmxSpecAn\_GetAttributeString|
|**Description:**|Specifies the instrument port to be configured to acquire a signal. Use RFmxInstr\_GetAvailablePorts function to get the valid port names.<br><br>You do not need to use a selector string to configure or read this attribute for the default signal instance. Refer to the Selector Strings topic for information about the string syntax for named signals.<br><br>Valid values<br><br>PXIe-5830 if0, if1 <br><br>PXIe-5831/5832 if0, if1, rf(0-1)/port(x), where 0-1 indicates one (0) or two (1) mmRH-5582 connections and x is the port number on the mmRH-5582 front panel <br><br>Other devices '' (empty string) <br><br><br>Default values<br><br>PXIe-5830/5831/5832 if1 <br><br>Other devices '' (empty string) <br><br><br>Get Function: RFmxSpecAn\_GetSelectedPorts<br>Set Function: RFmxSpecAn\_SetSelectedPorts|

# **RFMXSPECAN\_ATTR\_CENTER\_FREQUENCY**

|**Data Type:**|float64|
| :- | :- |
|**Access:**|read/write|
|**Functions:**|RFmxSpecAn\_SetAttributeF64<br>RFmxSpecAn\_GetAttributeF64|
|**Description:**|Specifies the expected carrier frequency of the RF signal that needs to be acquired. This value is expressed in Hz. The signal analyzer tunes to this frequency.<br><br>You do not need to use a selector string to configure or read this attribute for the default signal instance. Refer to the Selector Strings topic for information about the string syntax for named signals.<br><br>The default of this attribute is hardware dependent.<br><br>Get Function: RFmxSpecAn\_GetCenterFrequency<br>Set Function: RFmxSpecAn\_SetCenterFrequency|

# **RFMXSPECAN\_ATTR\_REFERENCE\_LEVEL**

|**Data Type:**|float64|
| :- | :- |
|**Access:**|read/write|
|**Functions:**|RFmxSpecAn\_SetAttributeF64<br>RFmxSpecAn\_GetAttributeF64|
|**Description:**|Specifies the reference level which represents the maximum expected power of the RF input signal. This value is configured in dBm for RF devices and as Vpk-pk for baseband devices.<br><br>You do not need to use a selector string to configure or read this attribute for the default signal instance. Refer to the Selector Strings topic for information about the string syntax for named signals. <br><br>The default of this attribute is hardware dependent.<br><br>Get Function: RFmxSpecAn\_GetReferenceLevel<br>Set Function: RFmxSpecAn\_SetReferenceLevel|

# **RFMXSPECAN\_ATTR\_EXTERNAL\_ATTENUATION**

|**Data Type:**|float64|
| :- | :- |
|**Access:**|read/write|
|**Functions:**|RFmxSpecAn\_SetAttributeF64<br>RFmxSpecAn\_GetAttributeF64|
|**Description:**|Specifies the attenuation of a switch (or cable) connected to the RF IN connector of the signal analyzer. This value is expressed in dB. For more information about attenuation, refer to the Attenuation and Signal Levels topic for your device in the NI RF Vector Signal Analyzers Help.<br><br>You do not need to use a selector string to configure or read this attribute for the default signal instance. Refer to the Selector Strings topic for information about the string syntax for named signals. <br><br>The default value is 0.<br><br>Get Function: RFmxSpecAn\_GetExternalAttenuation<br>Set Function: RFmxSpecAn\_SetExternalAttenuation|

# **RFMXSPECAN\_ATTR\_REFERENCE\_LEVEL\_HEADROOM**

|**Data Type:**|float64|
| :- | :- |
|**Access:**|read/write|
|**Functions:**|RFmxSpecAn\_SetAttributeF64<br>RFmxSpecAn\_GetAttributeF64|
|**Description:**|Specifies the margin RFmx adds to the RFMXSPECAN\_ATTR\_REFERENCE\_LEVEL attribute. The margin avoids clipping and overflow warnings if the input signal exceeds the configured reference level.<br><br>RFmx configures the input gain to avoid clipping and associated overflow warnings provided the instantaneous power of the input signal remains within the RFMXSPECAN\_ATTR\_REFERENCE\_LEVEL plus the RFMXSPECAN\_ATTR\_REFERENCE\_LEVEL\_HEADROOM. If you know the input power of the signal precisely or previously included the margin in the RFMXSPECAN\_ATTR\_REFERENCE\_LEVEL, you could improve the signal-to-noise ratio by reducing the RFMXSPECAN\_ATTR\_REFERENCE\_LEVEL\_HEADROOM. <br><br>You do not need to use a selector string to configure or read this attribute for the default signal instance. Refer to the Selector Strings topic for information about the string syntax for named signals. <br><br>Supported devices: PXIe-5668, PXIe-5830/5831/5832/5840/5841.<br><br>Default values<br><br>PXIe-5668 6 dB <br><br>PXIe-5830/5831/5832/5841 1 dB <br><br>PXIe-5840 0 dB <br><br><br>Get Function: RFmxSpecAn\_GetReferenceLevelHeadroom<br>Set Function: RFmxSpecAn\_SetReferenceLevelHeadroom|

# **RFMXSPECAN\_ATTR\_RESULT\_FETCH\_TIMEOUT**

|**Data Type:**|float64|
| :- | :- |
|**Access:**|read/write|
|**Functions:**|RFmxSpecAn\_SetAttributeF64<br>RFmxSpecAn\_GetAttributeF64|
|**Description:**|Specifies the time, in seconds, to wait before results are available in the RFmxSpecAn\_AttributeNode. Set this value to a time longer than expected for fetching the measurement. A value of -1 specifies that the RFmxSpecAn Attribute Node waits until the measurement is complete.<br><br>You do not need to use a selector string to configure or read this attribute for the default signal instance. Refer to the Selector Strings topic for information about the string syntax for named signals.<br><br>The default value is 10.<br><br>Get Function: RFmxSpecAn\_GetResultFetchTimeout<br>Set Function: RFmxSpecAn\_SetResultFetchTimeout|


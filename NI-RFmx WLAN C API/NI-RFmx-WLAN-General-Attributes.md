# General Attributes
  - [**RFMXWLAN\_ATTR\_SELECTED\_PORTS**](#RFMXWLAN_ATTR_SELECTED_PORTS)
  - [**RFMXWLAN\_ATTR\_CENTER\_FREQUENCY**](#RFMXWLAN_ATTR_CENTER_FREQUENCY)
  - [**RFMXWLAN\_ATTR\_REFERENCE\_LEVEL**](#RFMXWLAN_ATTR_REFERENCE_LEVEL)
  - [**RFMXWLAN\_ATTR\_EXTERNAL\_ATTENUATION**](#RFMXWLAN_ATTR_EXTERNAL_ATTENUATION)
  - [**RFMXWLAN\_ATTR\_REFERENCE\_LEVEL\_HEADROOM**](#RFMXWLAN_ATTR_REFERENCE_LEVEL_HEADROOM)
  - [**RFMXWLAN\_ATTR\_STANDARD**](#RFMXWLAN_ATTR_STANDARD)
  - [**RFMXWLAN\_ATTR\_RESULT\_FETCH\_TIMEOUT**](#RFMXWLAN_ATTR_RESULT_FETCH_TIMEOUT)
# **RFMXWLAN\_ATTR\_SELECTED\_PORTS**

|**Data Type:**|char []|
| :- | :- |
|**Access:**|read/write|
|**Functions:**|RFmxWLAN\_SetAttributeString<br>RFmxWLAN\_GetAttributeString|
|**Description:**|Specifies the instrument port to be configured to acquire a signal. Use RFmxInstr\_GetAvailablePorts function to get the valid port names.<br><br>You do not need to use a selector string to configure or read this attribute for the default signal instance. Refer to the Selector Strings topic for information about the string syntax for named signals.<br><br>On a MIMO session, this attribute specifies one of the initialized devices. Use 'port::(deviceName)/(channelNumber)' as the format for the selected port. To perform a MIMO measurement, you must configure the selected ports attribute for the configured number of segments and chains.<br><br>For PXIe-5830/5831/5832 devices on a MIMO session, the selected port includes the instrument port in the format 'port::(deviceName)/(channelNumber)/(instrPort)'.<br><br>Example:<br><br>port::myrfsa1/0/if1<br><br>You can use the RFmxInstr\_BuildPortString function to build the selected port.<br><br>Use 'segment(m)/chain(n)' as the selector string to configure or read this attribute. You can use the RFmxWLAN\_BuildChainString function to build the selector string.<br><br>Default values<br><br>Valid valuesPXIe-5830if0, if1 PXIe-5831/5832if0, if1, rf(0-1)/port(x), where 0-1 indicates one (0) or two (1) mmRH-5582 connections and x is the port number on the mmRH-5582 front panel Other devices'' (empty string)<br><br>PXIe-5830/5831/5832 if1 <br><br>Other devices '' (empty string) <br><br><br>Get Function: RFmxWLAN\_GetSelectedPorts<br>Set Function: RFmxWLAN\_SetSelectedPorts|

# **RFMXWLAN\_ATTR\_CENTER\_FREQUENCY**

|**Data Type:**|float64|
| :- | :- |
|**Access:**|read/write|
|**Functions:**|RFmxWLAN\_SetAttributeF64<br>RFmxWLAN\_GetAttributeF64|
|**Description:**|Specifies the expected carrier frequency of the RF signal that needs to be acquired. This value is expressed in Hz. The signal analyzer tunes to this frequency.<br><br>You do not need to use a selector string to configure or read this attribute for the default signal instance. On a MIMO session, use 'segment(n)' along with a named or default signal instance as the selector string to configure or read this attribute. Refer to the Selector Strings topic for information about the string syntax for named signals.<br><br>The default value of this attribute is hardware dependent.<br><br>Get Function: RFmxWLAN\_GetCenterFrequency<br>Set Function: RFmxWLAN\_SetCenterFrequency|

# **RFMXWLAN\_ATTR\_REFERENCE\_LEVEL**

|**Data Type:**|float64|
| :- | :- |
|**Access:**|read/write|
|**Functions:**|RFmxWLAN\_SetAttributeF64<br>RFmxWLAN\_GetAttributeF64|
|**Description:**|Specifies the reference level which represents the maximum expected power of the RF input signal. This value is expressed in dBm for RF devices and Vpk-pk for baseband devices.<br><br>You do not need to use a selector string to configure or read this attribute for the default signal instance. On a MIMO session, use port::(deviceName)/(channelNumber) as a selector string to configure or read this attribute per port. If you do not specify port string, this attribute is configured for all ports. Refer to the Selector Strings topic for information about the string syntax for named signals.<br><br>The default value of this attribute is hardware dependent.<br><br>Get Function: RFmxWLAN\_GetReferenceLevel<br>Set Function: RFmxWLAN\_SetReferenceLevel|

# **RFMXWLAN\_ATTR\_EXTERNAL\_ATTENUATION**

|**Data Type:**|float64|
| :- | :- |
|**Access:**|read/write|
|**Functions:**|RFmxWLAN\_SetAttributeF64<br>RFmxWLAN\_GetAttributeF64|
|**Description:**|Specifies the attenuation of a switch (or cable) connected to the RF IN connector of the signal analyzer. This value is expressed in dB. For more information about attenuation, refer to the Attenuation and Signal Levels topic for your device in the NI RF Vector Signal Analyzers Help.<br><br>You do not need to use a selector string to configure or read this attribute for the default signal instance. On a MIMO session, use port::(deviceName)/(channelNumber) as a selector string to configure or read this attribute per port. If you do not specify port string, this attribute is configured for all ports. Refer to the Selector Strings topic for information about the string syntax for named signals.<br><br>The default value is 0.<br><br>Get Function: RFmxWLAN\_GetExternalAttenuation<br>Set Function: RFmxWLAN\_SetExternalAttenuation|

# **RFMXWLAN\_ATTR\_REFERENCE\_LEVEL\_HEADROOM**

|**Data Type:**|float64|
| :- | :- |
|**Access:**|read/write|
|**Functions:**|RFmxWLAN\_SetAttributeF64<br>RFmxWLAN\_GetAttributeF64|
|**Description:**|Specifies the margin RFmx adds to the RFMXWLAN\_ATTR\_REFERENCE\_LEVEL attribute. The margin avoids clipping and overflow warnings if the input signal exceeds the configured reference level.<br><br>RFmx configures the input gain to avoid clipping and associated overflow warnings provided the instantaneous power of the input signal remains within the RFMXWLAN\_ATTR\_REFERENCE\_LEVEL plus the RFMXWLAN\_ATTR\_REFERENCE\_LEVEL\_HEADROOM. If you know the input power of the signal precisely or previously included the margin in the RFMXWLAN\_ATTR\_REFERENCE\_LEVEL, you could improve the signal-to-noise ratio by reducing the RFMXWLAN\_ATTR\_REFERENCE\_LEVEL\_HEADROOM. <br><br>You do not need to use a selector string to configure or read this attribute for the default signal instance. Refer to the Selector Strings topic for information about the string syntax for named signals. <br><br>Supported devices: PXIe-5668, PXIe-5830/5831/5832/5840/5841.<br><br>Default values<br><br>PXIe-5668 6 dB <br><br>PXIe-5830/5831/5832/5841 1 dB <br><br>PXIe-5840 0 dB <br><br><br>Get Function: RFmxWLAN\_GetReferenceLevelHeadroom<br>Set Function: RFmxWLAN\_SetReferenceLevelHeadroom|

# **RFMXWLAN\_ATTR\_STANDARD**

|**Data Type:**|int32|
| :- | :- |
|**Access:**|read/write|
|**Functions:**|RFmxWLAN\_SetAttributeI32<br>RFmxWLAN\_GetAttributeI32|
|**Description:**|Specifies the signal under analysis as defined in IEEE RFMXWLAN\_ATTR\_STANDARD 802.11.<br><br>On a MIMO session, the supported standards are 802.11n, 802.11ac, 802.11ax, and 802.11be.You do not need to use a selector string to configure or read this attribute for the default signal instance. Refer to the Selector Strings topic for information about the string syntax for named signals.<br><br>The default value is RFMXWLAN\_VAL\_STANDARD\_802\_11\_AG.11a/g.<br><br>Get Function: RFmxWLAN\_GetStandard<br>Set Function: RFmxWLAN\_SetStandard|
|**Values:**||

|RFMXWLAN\_VAL\_STANDARD\_802\_11\_AG (0)|Corresponds to the OFDM based PPDU formats as defined in IEEE Standard 802.11a-1999 and IEEE Standard 802.11g-2003. |
| :- | :- |
|RFMXWLAN\_VAL\_STANDARD\_802\_11\_B (1)|Corresponds to the DSSS based PPDU formats as defined in IEEE Standard 802.11b-1999. |
|RFMXWLAN\_VAL\_STANDARD\_802\_11\_J (2)|Corresponds to the OFDM based PPDU formats as defined in IEEE Standard 802.11j-2004. |
|RFMXWLAN\_VAL\_STANDARD\_802\_11\_P (3)|Corresponds to the OFDM based PPDU formats as defined in IEEE Standard 802.11p-2010. |
|RFMXWLAN\_VAL\_STANDARD\_802\_11\_N (4)|Corresponds to the OFDM based PPDU formats as defined in IEEE Standard 802.11n-2009. |
|RFMXWLAN\_VAL\_STANDARD\_802\_11\_AC (5)|Corresponds to the OFDM based PPDU formats as defined in IEEE Standard 802.11ac-2013. |
|RFMXWLAN\_VAL\_STANDARD\_802\_11\_AX (6)|Corresponds to the OFDM based PPDU formats as defined in IEEE Standard P802.11ax/D8.0. |
|RFMXWLAN\_VAL\_STANDARD\_802\_11\_BE (7)|Corresponds to the OFDM based PPDU formats as defined in IEEE Standard P802.11be/D1.3. |

| :- | :- |

# **RFMXWLAN\_ATTR\_RESULT\_FETCH\_TIMEOUT**

|**Data Type:**|float64|
| :- | :- |
|**Access:**|read/write|
|**Functions:**|RFmxWLAN\_SetAttributeF64<br>RFmxWLAN\_GetAttributeF64|
|**Description:**|Specifies the time, in seconds, to wait before results are available in the RFmxWLAN\_AttributeNode. Set this value to a time longer than expected for fetching the measurement. A value of -1 specifies that the RFmxWLAN Attribute Node waits until the measurement is complete.<br><br>You do not need to use a selector string to configure or read this attribute for the default signal instance. Refer to the Selector Strings topic for information about the string syntax for named signals.<br><br>The default value is 10.<br><br>Get Function: RFmxWLAN\_GetResultFetchTimeout<br>Set Function: RFmxWLAN\_SetResultFetchTimeout|


# Auto Detect Signal Attributes
  - [**RFMXBT\_ATTR\_DETECTED\_PACKET\_TYPE**](#RFMXBT_ATTR_DETECTED_PACKET_TYPE)
  - [**RFMXBT\_ATTR\_DETECTED\_DATA\_RATE**](#RFMXBT_ATTR_DETECTED_DATA_RATE)
  - [**RFMXBT\_ATTR\_DETECTED\_PAYLOAD\_LENGTH**](#RFMXBT_ATTR_DETECTED_PAYLOAD_LENGTH)
# **RFMXBT\_ATTR\_DETECTED\_PACKET\_TYPE**

|**Data Type:**|int32|
| :- | :- |
|**Access:**|read only|
|**Functions:**|RFmxBT\_GetAttributeI32|
|**Description:**|Returns the packet type detected by the RFmxBT Auto Detect Signal function. This attribute can be queried only after calling the RFmxBT Auto Detect Signal function.<br><br>You do not need to use a selector string to read this attribute for the default signal instance. Refer to the Selector Strings topic for information about the string syntax for named signals.<br><br>The default value is Unknown.<br><br>Get Function: RFmxBT\_GetDetectedPacketType|

# **RFMXBT\_ATTR\_DETECTED\_DATA\_RATE**

|**Data Type:**|int32|
| :- | :- |
|**Access:**|read only|
|**Functions:**|RFmxBT\_GetAttributeI32|
|**Description:**|Returns the data rate detected by the RFmxBT Auto Detect Signal function. This attribute returns a valid data rate only if the Detected Packet Type attribute returns LE. This attribute can be queried only after calling the RFmxBT Auto Detect Signal function.<br><br>You do not need to use a selector string to read this attribute for the default signal instance. Refer to the Selector Strings topic for information about the string syntax for named signals.<br><br>The default value is Not Applicable.<br><br>Get Function: RFmxBT\_GetDetectedDataRate|

# **RFMXBT\_ATTR\_DETECTED\_PAYLOAD\_LENGTH**

|**Data Type:**|int32|
| :- | :- |
|**Access:**|read only|
|**Functions:**|RFmxBT\_GetAttributeI32|
|**Description:**|Returns the payload length detected by the RFmxBT Auto Detect Signal function. This attribute can be queried only after calling the RFmxBT Auto Detect Signal function.<br><br>You do not need to use a selector string to read this attribute for the default signal instance. Refer to the Selector Strings topic for information about the string syntax for named signals.<br><br>The default value is -1.<br><br>Get Function: RFmxBT\_GetDetectedPayloadLength|


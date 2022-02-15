# Packet Attributes
  - [**RFMXBT\_ATTR\_PACKET\_TYPE**](#RFMXBT_ATTR_PACKET_TYPE)
  - [**RFMXBT\_ATTR\_DATA\_RATE**](#RFMXBT_ATTR_DATA_RATE)
  - [**BD Address**](#bd-address)
    - [**RFMXBT\_ATTR\_BD\_ADDRESS\_LAP**](#RFMXBT_ATTR_BD_ADDRESS_LAP)
  - [**RFMXBT\_ATTR\_ACCESS\_ADDRESS**](#RFMXBT_ATTR_ACCESS_ADDRESS)
  - [**RFMXBT\_ATTR\_PAYLOAD\_BIT\_PATTERN**](#RFMXBT_ATTR_PAYLOAD_BIT_PATTERN)
  - [**RFMXBT\_ATTR\_PAYLOAD\_LENGTH\_MODE**](#RFMXBT_ATTR_PAYLOAD_LENGTH_MODE)
  - [**RFMXBT\_ATTR\_PAYLOAD\_LENGTH**](#RFMXBT_ATTR_PAYLOAD_LENGTH)
  - [**Direction Finding**](#direction-finding)
    - [**RFMXBT\_ATTR\_DIRECTION\_FINDING\_MODE**](#RFMXBT_ATTR_DIRECTION_FINDING_MODE)
    - [**RFMXBT\_ATTR\_CTE\_LENGTH**](#RFMXBT_ATTR_CTE_LENGTH)
    - [**RFMXBT\_ATTR\_CTE\_SLOT\_DURATION**](#RFMXBT_ATTR_CTE_SLOT_DURATION)
    - [**RFMXBT\_ATTR\_CTE\_NUMBER\_OF\_TRANSMIT\_SLOTS**](#RFMXBT_ATTR_CTE_NUMBER_OF_TRANSMIT_SLOTS)
# **RFMXBT\_ATTR\_PACKET\_TYPE**

|**Data Type:**|int32|
| :- | :- |
|**Access:**|read/write|
|**Functions:**|RFmxBT\_SetAttributeI32<br>RFmxBT\_GetAttributeI32|
|**Description:**|Specifies the type of the Bluetooth packet to be measured.<br><br>In this document, packet type is sometimes referred to by the Bluetooth physical layer (PHY) it belongs to. Supported Bluetooth physical layers are basic rate (BR), enhanced data rate (EDR) and low energy (LE).<br><br>You do not need to use a selector string to configure or read this attribute for the default signal instance. Refer to the Selector Strings topic for information about the string syntax for named signals.<br><br>The default value is RFMXBT\_VAL\_PACKET\_TYPE\_DH1.<br><br>Get Function: RFmxBT\_GetPacketType<br>Set Function: RFmxBT\_SetPacketType|
|**Values:**||

|RFMXBT\_VAL\_PACKET\_TYPE\_DH1 (0)|Specifies that the packet type is DH1. The packet belongs to BR PHY. Refer to sections 6.5.1.5 and 6.5.4.2, Part B, Volume 2 of the Bluetooth Core Specification v5.1 for more information about this packet. |
| :- | :- |
|RFMXBT\_VAL\_PACKET\_TYPE\_DH3 (1)|Specifies that the packet type is DH3. The packet belongs to BR PHY. Refer to section 6.5.4.4, Part B, Volume 2 of the Bluetooth Core Specification v5.1 for more information about this packet. |
|RFMXBT\_VAL\_PACKET\_TYPE\_DH5 (2)|Specifies that the packet type is DH5. The packet belongs to BR PHY. Refer to section 6.5.4.6, Part B, Volume 2 of the Bluetooth Core Specification v5.1 for more information about this packet. |
|RFMXBT\_VAL\_PACKET\_TYPE\_DM1 (3)|Specifies that the packet type is DM1. The packet belongs to BR PHY. Refer to sections 6.5.1.5 and 6.5.4.1, Part B, Volume 2 of the Bluetooth Core Specification v5.1 for more information about this packet. |
|RFMXBT\_VAL\_PACKET\_TYPE\_DM3 (4)|Specifies that the packet type is DM3. The packet belongs to BR PHY. Refer to section 6.5.4.3, Part B, Volume 2 of the Bluetooth Core Specification v5.1 for more information about this packet. |
|RFMXBT\_VAL\_PACKET\_TYPE\_DM5 (5)|Specifies that the packet type is DM5. The packet belongs to BR PHY. Refer to section 6.5.4.5, Part B, Volume 2 of the Bluetooth Core Specification v5.1 for more information about this packet. |
|RFMXBT\_VAL\_PACKET\_TYPE\_2\_DH1 (6)|Specifies that the packet type is 2-DH1. The packet belongs to EDR PHY. Refer to section 6.5.4.8, Part B, Volume 2 of the Bluetooth Core Specification v5.1 for more information about this packet. |
|RFMXBT\_VAL\_PACKET\_TYPE\_2\_DH3 (7)|Specifies that the packet type is 2-DH3. The packet belongs to EDR PHY. Refer to section 6.5.4.9, Part B, Volume 2 of the Bluetooth Core Specification v5.1 for more information about this packet. |
|RFMXBT\_VAL\_PACKET\_TYPE\_2\_DH5 (8)|Specifies that the packet type is 2-DH5. The packet belongs to EDR PHY. Refer to section 6.5.4.10, Part B, Volume 2 of the Bluetooth Core Specification v5.1 for more information about this packet. |
|RFMXBT\_VAL\_PACKET\_TYPE\_3\_DH1 (9)|Specifies that the packet type is 3-DH1. The packet belongs to EDR PHY. Refer to section 6.5.4.11, Part B, Volume 2 of the Bluetooth Core Specification v5.1 for more information about this packet. |
|RFMXBT\_VAL\_PACKET\_TYPE\_3\_DH3 (10)|Specifies that the packet type is 3-DH3. The packet belongs to EDR PHY. Refer to section 6.5.4.12, Part B, Volume 2 of the Bluetooth Core Specification v5.1 for more information about this packet. |
|RFMXBT\_VAL\_PACKET\_TYPE\_3\_DH5 (11)|Specifies that the packet type is 3-DH5. The packet belongs to EDR PHY. Refer to section 6.5.4.13, Part B, Volume 2 of the Bluetooth Core Specification v5.1 for more information about this packet. |
|RFMXBT\_VAL\_PACKET\_TYPE\_2\_EV3 (12)|Specifies that the packet type is 2-EV3. The packet belongs to EDR PHY. Refer to section 6.5.3.4, Part B, Volume 2 of the Bluetooth Core Specification v5.1 for more information about this packet. |
|RFMXBT\_VAL\_PACKET\_TYPE\_2\_EV5 (13)|Specifies that the packet type is 2-EV5. The packet belongs to EDR PHY. Refer to section 6.5.3.5, Part B, Volume 2 of the Bluetooth Core Specification v5.1 for more information about this packet. |
|RFMXBT\_VAL\_PACKET\_TYPE\_3\_EV3 (14)|Specifies that the packet type is 3-EV3. The packet belongs to EDR PHY. Refer to section 6.5.3.6, Part B, Volume 2 of the Bluetooth Core Specification v5.1 for more information about this packet. |
|RFMXBT\_VAL\_PACKET\_TYPE\_3\_EV5 (15)|Specifies that the packet type is 3-EV5. The packet belongs to EDR PHY. Refer to section 6.5.3.7, Part B, Volume 2 of the Bluetooth Core Specification v5.1 for more information about this packet. |
|RFMXBT\_VAL\_PACKET\_TYPE\_LE (16)|Specifies that the packet belongs to LE PHY. Refer to sections 2.1 and 2.2, Part B, Volume 6 of the Bluetooth Core Specification v5.1 for more information about this packet. |

| :- | :- |

# **RFMXBT\_ATTR\_DATA\_RATE**

|**Data Type:**|int32|
| :- | :- |
|**Access:**|read/write|
|**Functions:**|RFmxBT\_SetAttributeI32<br>RFmxBT\_GetAttributeI32|
|**Description:**|Specifies the data rate of the LE packet transmitted by the device under test (DUT). This value is expressed in bps. This attribute is applicable only to LE packet type.<br><br>You do not need to use a selector string to configure or read this attribute for the default signal instance. Refer to the Selector Strings topic for information about the string syntax for named signals.<br><br>The default value is 1M.<br><br>Get Function: RFmxBT\_GetDataRate<br>Set Function: RFmxBT\_SetDataRate|

# BD Address

# **RFMXBT\_ATTR\_BD\_ADDRESS\_LAP**

|**Data Type:**|int32|
| :- | :- |
|**Access:**|read/write|
|**Functions:**|RFmxBT\_SetAttributeI32<br>RFmxBT\_GetAttributeI32|
|**Description:**|Specifies the 24-bit lower address part (LAP) of the bluetooth device address (BD\_ADDR).<br><br>This value is used to generate the sync word if you set the burst synchronization type attribute in TXP, ACP, or ModAcc measurements to Sync Word. This attribute is applicable only to BR and EDR packet types.<br><br>You do not need to use a selector string to configure or read this attribute for the default signal instance. Refer to the Selector Strings topic for information about the string syntax for named signals.<br><br>The default value is 0.<br><br>Get Function: RFmxBT\_GetBDAddressLAP<br>Set Function: RFmxBT\_SetBDAddressLAP|

# **RFMXBT\_ATTR\_ACCESS\_ADDRESS**

|**Data Type:**|int32|
| :- | :- |
|**Access:**|read/write|
|**Functions:**|RFmxBT\_SetAttributeI32<br>RFmxBT\_GetAttributeI32|
|**Description:**|Specifies the 32-bit LE access address.<br><br>This value is used to synchronize to the start of the packet if you set the burst synchronization type attribute in TXP, ACP, or ModAcc measurements to Sync Word and the RFMXBT\_ATTR\_PACKET\_TYPE attribute to RFMXBT\_VAL\_PACKET\_TYPE\_LE.<br><br>You do not need to use a selector string to configure or read this attribute for the default signal instance. Refer to the Selector Strings topic for information about the string syntax for named signals.<br><br>The default value is 0x71764129 as specified by the bluetooth standard.<br><br>Get Function: RFmxBT\_GetAccessAddress<br>Set Function: RFmxBT\_SetAccessAddress|

# **RFMXBT\_ATTR\_PAYLOAD\_BIT\_PATTERN**

|**Data Type:**|int32|
| :- | :- |
|**Access:**|read/write|
|**Functions:**|RFmxBT\_SetAttributeI32<br>RFmxBT\_GetAttributeI32|
|**Description:**|Specifies the bit pattern present in the payload of the packet. This value is used to determine the set of ModAcc measurements to be performed.<br><br>Refer to the Payload Bit Pattern property that lists the measurements that are applicable for different payload bit patterns. <br><br><br>You do not need to use a selector string to configure or read this attribute for the default signal instance. Refer to the Selector Strings topic for information about the string syntax for named signals.<br><br>The default value is RFMXBT\_VAL\_PAYLOAD\_BIT\_PATTERN\_STANDARD\_DEFINED.<br><br>Get Function: RFmxBT\_GetPayloadBitPattern<br>Set Function: RFmxBT\_SetPayloadBitPattern|
|**Values:**||

|RFMXBT\_VAL\_PAYLOAD\_BIT\_PATTERN\_STANDARD\_DEFINED (0)|Specifies that the payload bit pattern is Standard Defined. |
| :- | :- |
|RFMXBT\_VAL\_PAYLOAD\_BIT\_PATTERN\_11110000 (1)|Specifies that the payload bit pattern is 11110000. |
|RFMXBT\_VAL\_PAYLOAD\_BIT\_PATTERN\_10101010 (2)|Specifies that the payload bit pattern is 10101010. |

| :- | :- |

# **RFMXBT\_ATTR\_PAYLOAD\_LENGTH\_MODE**

|**Data Type:**|int32|
| :- | :- |
|**Access:**|read/write|
|**Functions:**|RFmxBT\_SetAttributeI32<br>RFmxBT\_GetAttributeI32|
|**Description:**|Specifies the payload length mode of the signal to be measured. The payload length mode and Payload Length attributes decide the length of the payload to be used for measurement.<br><br>You do not need to use a selector string to configure or read this attribute for the default signal instance. Refer to the Selector Strings topic for information about the string syntax for named signals.<br><br>The default value is RFMXBT\_VAL\_PAYLOAD\_LENGTH\_MODE\_AUTO.<br><br>Get Function: RFmxBT\_GetPayloadLengthMode<br>Set Function: RFmxBT\_SetPayloadLengthMode|
|**Values:**||

|RFMXBT\_VAL\_PAYLOAD\_LENGTH\_MODE\_MANUAL (0)|Enables the value specified by the Payload Length attribute. The acquisition and measurement durations will be decided based on this value. |
| :- | :- |
|RFMXBT\_VAL\_PAYLOAD\_LENGTH\_MODE\_AUTO (1)|Enables the standard defined maximum payload length for the selected packet type. If this attribute is set to Auto, the maximum standard defined payload length for the selected Packet Type is chosen. For LE, the maximum payload length that a device under test(DUT) can generate varies from 37 to 255 bytes. When you set the payload length mode for the LE packet type to Auto, RFmx chooses 37 bytes as the payload length. |

| :- | :- |

# **RFMXBT\_ATTR\_PAYLOAD\_LENGTH**

|**Data Type:**|int32|
| :- | :- |
|**Access:**|read/write|
|**Functions:**|RFmxBT\_SetAttributeI32<br>RFmxBT\_GetAttributeI32|
|**Description:**|Specifies the payload length of the signal in bytes. This attribute is applicable only when you set the RFMXBT\_ATTR\_PAYLOAD\_LENGTH\_MODE attribute to RFMXBT\_VAL\_PAYLOAD\_LENGTH\_MODE\_MANUAL. This attribute returns the payload length used for measurement if you set the RFMXBT\_ATTR\_PAYLOAD\_LENGTH\_MODE attribute to RFMXBT\_VAL\_PAYLOAD\_LENGTH\_MODE\_AUTO.<br><br>You do not need to use a selector string to configure or read this attribute for the default signal instance. Refer to the Selector Strings topic for information about the string syntax for named signals.<br><br>The default value is 10.<br><br>Get Function: RFmxBT\_GetPayloadLength<br>Set Function: RFmxBT\_SetPayloadLength|

# Direction Finding

# **RFMXBT\_ATTR\_DIRECTION\_FINDING\_MODE**

|**Data Type:**|int32|
| :- | :- |
|**Access:**|read/write|
|**Functions:**|RFmxBT\_SetAttributeI32<br>RFmxBT\_GetAttributeI32|
|**Description:**|Specifies the mode of direction finding.<br><br>You do not need to use a selector string to configure or read this attribute for the default signal instance. Refer to the Selector Strings topic for information about the string syntax for named signals.<br><br>The default value is RFMXBT\_VAL\_DIRECTION\_FINDING\_MODE\_DISABLED.<br><br>Get Function: RFmxBT\_GetDirectionFindingMode<br>Set Function: RFmxBT\_SetDirectionFindingMode|
|**Values:**||

|RFMXBT\_VAL\_DIRECTION\_FINDING\_MODE\_DISABLED (0)|Specifies that the LE packet does not have fields required for direction finding. |
| :- | :- |
|RFMXBT\_VAL\_DIRECTION\_FINDING\_MODE\_ANGLE\_OF\_ARRIVAL (1)|Specifies that the LE packets uses the Angle of Arrival method of direction finding. |
|RFMXBT\_VAL\_DIRECTION\_FINDING\_MODE\_ANGLE\_OF\_DEPARTURE (2)|Specifies that the LE packets uses the Angle of Departure method of direction finding. |

| :- | :- |

# **RFMXBT\_ATTR\_CTE\_LENGTH**

|**Data Type:**|float64|
| :- | :- |
|**Access:**|read/write|
|**Functions:**|RFmxBT\_SetAttributeF64<br>RFmxBT\_GetAttributeF64|
|**Description:**|Specifies the length of the constant tone extension (CTE) field in the generated signal. This value is expressed in seconds. This attribute is applicable only when you set the RFMXBT\_ATTR\_DIRECTION\_FINDING\_MODE attribute to either RFMXBT\_VAL\_DIRECTION\_FINDING\_MODE\_ANGLE\_OF\_ARRIVAL or RFMXBT\_VAL\_DIRECTION\_FINDING\_MODE\_ANGLE\_OF\_DEPARTURE.<br><br>You do not need to use a selector string to configure or read this attribute for the default signal instance. Refer to the Selector Strings topic for information about the string syntax for named signals.<br><br>The default value is 160 microseconds.<br><br>Get Function: RFmxBT\_GetCTELength<br>Set Function: RFmxBT\_SetCTELength|

# **RFMXBT\_ATTR\_CTE\_SLOT\_DURATION**

|**Data Type:**|float64|
| :- | :- |
|**Access:**|read/write|
|**Functions:**|RFmxBT\_SetAttributeF64<br>RFmxBT\_GetAttributeF64|
|**Description:**|Specifies the length of the switching slots and transmit slots in the constant tone extension field in the generated signal. This attribute is applicable only when you set the RFMXBT\_ATTR\_DIRECTION\_FINDING\_MODE attribute to RFMXBT\_VAL\_DIRECTION\_FINDING\_MODE\_ANGLE\_OF\_ARRIVAL or RFMXBT\_VAL\_DIRECTION\_FINDING\_MODE\_ANGLE\_OF\_DEPARTURE.<br><br>You do not need to use a selector string to configure or read this attribute for the default signal instance. Refer to the Selector Strings topic for information about the string syntax for named signals.<br><br>The default value is 1u.<br><br>Get Function: RFmxBT\_GetCTESlotDuration<br>Set Function: RFmxBT\_SetCTESlotDuration|

# **RFMXBT\_ATTR\_CTE\_NUMBER\_OF\_TRANSMIT\_SLOTS**

|**Data Type:**|int32|
| :- | :- |
|**Access:**|read only|
|**Functions:**|RFmxBT\_GetAttributeI32|
|**Description:**|Returns the number of transmit slots in the constant time extension portion of the generated LE packet. This attribute is applicable only when you set the RFMXBT\_ATTR\_DIRECTION\_FINDING\_MODE attribute to RFMXBT\_VAL\_DIRECTION\_FINDING\_MODE\_ANGLE\_OF\_ARRIVAL or RFMXBT\_VAL\_DIRECTION\_FINDING\_MODE\_ANGLE\_OF\_DEPARTURE.<br><br>You do not need to use a selector string to configure or read this attribute for the default signal instance. Refer to the Selector Strings topic for information about the string syntax for named signals.<br><br>Get Function: RFmxBT\_GetCTENumberOfTransmitSlots|


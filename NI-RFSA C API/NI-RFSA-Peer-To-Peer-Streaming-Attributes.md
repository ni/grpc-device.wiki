# Peer To Peer Streaming Attributes
  - [**NIRFSA\_ATTR\_P2P\_ENABLED**](#NIRFSA_ATTR_P2P_ENABLED)
  - [**NIRFSA\_ATTR\_P2P\_FIFO\_ENDPOINT\_COUNT**](#NIRFSA_ATTR_P2P_FIFO_ENDPOINT_COUNT)
  - [**NIRFSA\_ATTR\_P2P\_SAMPLES\_TRANSFERRED**](#NIRFSA_ATTR_P2P_SAMPLES_TRANSFERRED)
  - [**NIRFSA\_ATTR\_P2P\_SAMPLES\_AVAILABLE\_IN\_ENDPOINT**](#NIRFSA_ATTR_P2P_SAMPLES_AVAILABLE_IN_ENDPOINT)
  - [**NIRFSA\_ATTR\_P2P\_MOST\_SAMPLES\_AVAILABLE\_IN\_ENDPOINT**](#NIRFSA_ATTR_P2P_MOST_SAMPLES_AVAILABLE_IN_ENDPOINT)
  - [**NIRFSA\_ATTR\_P2P\_ENDPOINT\_SIZE**](#NIRFSA_ATTR_P2P_ENDPOINT_SIZE)
  - [**NIRFSA\_ATTR\_P2P\_ENDPOINT\_OVERFLOW**](#NIRFSA_ATTR_P2P_ENDPOINT_OVERFLOW)
  - [**NIRFSA\_ATTR\_P2P\_ONBOARD\_MEMORY\_ENABLED**](#NIRFSA_ATTR_P2P_ONBOARD_MEMORY_ENABLED)
# **NIRFSA\_ATTR\_P2P\_ENABLED**
## **Specific Attribute** 

|**Data<br>type**|**Access**|**High Level Functions**|
| :- | :- | :- |
|ViBoolean|R/W|None|
## **Description**
Specifies whether peer-to-peer streaming is enabled for the active stream endpoint.

This attribute is endpoint based.

**Defined Values:**


|VI\_TRUE (1900)|Enables streaming.|
| :- | :- |
|VI\_FALSE (1901)|Disables streaming.|
**Default Value**: VI\_FALSE

**Supported Devices**: PXIe-5663/5663E/5665/5667/5668, PXIe-5820/5830/5831/5832/5840/5841
# **NIRFSA\_ATTR\_P2P\_FIFO\_ENDPOINT\_COUNT**
## **Specific Attribute** 

|**Data<br>type**|**Access**|**High Level Functions**|
| :- | :- | :- |
|ViInt64|RO|None|
## **Description**
Returns the number of peer-to-peer streams supported by the device.

**Default Value**: 0 

**Supported Devices**: PXIe-5663/5663E/5665/5667/5668, PXIe-5820/5830/5831/5832/5840/5841
# **NIRFSA\_ATTR\_P2P\_SAMPLES\_TRANSFERRED**
## **Specific Attribute** 

|**Data<br>type**|**Access**|**High Level Functions**|
| :- | :- | :- |
|ViInt64|RO|None|
## **Description**
Returns the number of complex samples transferred through the peer-to-peer stream endpoint since the endpoint was last reset.

**Default Value**: 0 

**Supported Devices**: PXIe-5663/5663E/5665/5668, PXIe-5820/5830/5831/5832/5840/5841
# **NIRFSA\_ATTR\_P2P\_SAMPLES\_AVAILABLE\_IN\_ENDPOINT**
## **Specific Attribute** 

|**Data<br>type**|**Access**|**High Level Functions**|
| :- | :- | :- |
|ViInt64|RO|None|
## **Description**
Returns the current number of complex samples available in the peer-to-peer endpoint.

|![Note](Aspose.Words.b68c45c1-2828-4bd2-98fb-cbcc2a3c1c10.001.png)|**Note**  The complex samples are composed of two 16-bit words with the I data as the LSB.|
| :- | :- |
**Default Value**: 0 

**Supported Devices**: PXIe-5663/5663E/5665/5667/5668, PXIe-5820/5830/5831/5832/5840/5841
# **NIRFSA\_ATTR\_P2P\_MOST\_SAMPLES\_AVAILABLE\_IN\_ENDPOINT**
## **Specific Attribute** 

|**Data<br>type**|**Access**|**High Level Functions**|
| :- | :- | :- |
|ViInt64|RO|None|
## **Description**
Returns the largest number of complex samples available in the peer-to-peer endpoint since this attribute was last read.

**Default Value**: 0 

**Supported Devices**: PXIe-5663/5663E/5665/5667/5668, PXIe-5820/5830/5831/5832/5840/5841
# **NIRFSA\_ATTR\_P2P\_ENDPOINT\_SIZE**
## **Specific Attribute** 

|**Data<br>type**|**Access**|**High Level Functions**|
| :- | :- | :- |
|ViInt64|RO|None|
## **Description**
Returns the size, in samples, of the peer-to-peer endpoint.

**Default Value**: 0

**Supported Devices**: PXIe-5663/5663E/5665/5667/5668, PXIe-5820/5830/5831/5832/5840/5841
# **NIRFSA\_ATTR\_P2P\_ENDPOINT\_OVERFLOW**
## **Specific Attribute** 

|**Data<br>type**|**Access**|**High Level Functions**|
| :- | :- | :- |
|ViBoolean|RO|None|
## **Description**
Indicates whether the endpoint has overflowed. An overflow condition occurs when data is written to the endpoint faster than it can be streamed from it. During an overflow, data in the endpoint begins to be overwritten. Reset the device or close the session to reset the overflow condition.

**Defined Values:**


|VI\_TRUE|The endpoint has overflowed.|
| :- | :- |
|VI\_FALSE|You can write additional data to the endpoint.|
**Default Value**: VI\_FALSE

**Supported Devices**: PXIe-5663/5663E/5665/5667/5668, PXIe-5820/5830/5831/5832/5840/5841
# **NIRFSA\_ATTR\_P2P\_ONBOARD\_MEMORY\_ENABLED**
## **Specific Attribute** 

|**Data<br>type**|**Access**|**High Level Functions**|
| :- | :- | :- |
|ViBoolean|R/W|None|
## **Description**
Specifies whether a limit is placed on the number of records and the size of the records by the size of the device onboard memory. When a peer-to-peer stream is enabled and onboard memory is disabled, any fetch calls result in an error.

**Default Value**: VI\_FALSE

**Supported Devices**: PXIe-5663/5663E/5665/5667/5668, PXIe-5820/5830/5831/5832/5840/5841

# Build String Functions
  - [**RFmxNR\_BuildSignalString**](#RFmxNR_BuildSignalString)
  - [**RFmxNR\_BuildSubblockString**](#RFmxNR_BuildSubblockString)
  - [**RFmxNR\_BuildOffsetString**](#RFmxNR_BuildOffsetString)
  - [**RFmxNR\_BuildCarrierString**](#RFmxNR_BuildCarrierString)
  - [**RFmxNR\_BuildBandwidthPartString**](#RFmxNR_BuildBandwidthPartString)
  - [**RFmxNR\_BuildUserString**](#RFmxNR_BuildUserString)
  - [**RFmxNR\_BuildPUSCHString**](#RFmxNR_BuildPUSCHString)
  - [**RFmxNR\_BuildPUSCHClusterString**](#RFmxNR_BuildPUSCHClusterString)
  - [**RFmxNR\_BuildPDSCHString**](#RFmxNR_BuildPDSCHString)
  - [**RFmxNR\_BuildPDSCHClusterString**](#RFmxNR_BuildPDSCHClusterString)
# **RFmxNR\_BuildSignalString**
int32 \_\_stdcall RFmxNR\_BuildSignalString (char signalName[], char resultName[], int32 selectorStringLength, char selectorString[]);
## **Purpose**
Creates selector string.
## **Parameters**

|*Input*|||
| :- | :- | :- |
|Name|Type|Description|
|signalName|char[]|Specifies the signal name for building the selector string. This input accepts the signal name with or without the "signal::" prefix. <br>Example:<br>"signal::sig1"<br>"sig1"|
|resultName|char[]|Specifies the name to be associated with measurement results. Provide a unique name, such as "r1" to enable fetching of multiple measurement results and traces. This input accepts the result name with or without the "result::" prefix. <br>Example:<br>"result::r1"<br>"r1"|
|selectorStringLength|int32|Specifies the length of the selector string. Set this parameter to 0 to get the minimum buffer size required to build the selector string.|
|selectorString|char[]|Returns the selector string. |
## **Return Value**

|Name|Type|Description|
| :- | :- | :- |

# **RFmxNR\_BuildSubblockString**
int32 \_\_stdcall RFmxNR\_BuildSubblockString (char selectorString[], int32 subblockNumber, int32 selectorStringOutLength, char selectorStringOut[]);
## **Purpose**
Creates the subblock string.
## **Parameters**

|*Input*|||
| :- | :- | :- |
|Name|Type|Description|
|selectorString|char[]|Specifies a selector string comprising of the signal name and the result name. If you do not specify the signal name, the default signal instance is used. If you do not specify the result name, the default result instance is used. <br>Example:<br>"signal::sig1"<br>"result::r1"<br>"signal::sig1/result::r1"<br>You can use the [RFmxNR_BuildSignalString](javascript:LaunchMergedHelp\('rfmxnr.chm', 'rfmxnrcvi.chm', 'cviRFmxNR_BuildSignalString.html'\)) function to build the selector string.|
|subblockNumber|int32|Specifies the number of subblocks that are configured in the non-contiguous carrier aggregation. Set this parameter to 1, which is the default, for single carrier and intra-band contiguous carrier aggregation. |
|selectorStringOutLength|int32|Specifies the length of the string that is returned by the **selectorStringOut** parameter. To get the minimum buffer size required to build the selector string, set the **selectorStringOutLength** parameter to 0. |
|*Output*|||
|Name|Type|Description|
|selectorStringOut|char[]|Returns the selector string.|
## **Return Value**

|Name|Type|Description|
| :- | :- | :- |

# **RFmxNR\_BuildOffsetString**
int32 \_\_stdcall RFmxNR\_BuildOffsetString (char selectorString[], int32 offsetNumber, int32 selectorStringOutLength, char selectorStringOut[]);
## **Purpose**
Creates the offset string.
## **Parameters**

|*Input*|||
| :- | :- | :- |
|Name|Type|Description|
|selectorString|char[]|Specifies a selector string comprising of the signal name, result name, and subblock number. If you do not specify the signal name, the default signal instance is used. If you do not specify the result name, the default result instance is used. <br>Example:<br>"subblock0"<br>"signal::sig1/subblock0"<br>"result::r1/subblock0"<br>"signal::sig1/result::r1/subblock0"<br>You can use the [RFmxNR_BuildSubblockString](javascript:LaunchMergedHelp\('rfmxnr.chm', 'rfmxnrcvi.chm', 'cviRFmxNR_BuildSubblockString.html'\)) function to build the selector string.|
|offsetNumber|int32|Specifies the offset number for building the selector string. |
|selectorStringOutLength|int32|Specifies the length of the string that is returned by the **selectorStringOut** parameter. To get the minimum buffer size required to build the selector string, set the **selectorStringOutLength** parameter to 0. |
|*Output*|||
|Name|Type|Description|
|selectorStringOut|char[]|Returns the selector string.|
## **Return Value**

|Name|Type|Description|
| :- | :- | :- |

# **RFmxNR\_BuildCarrierString**
int32 \_\_stdcall RFmxNR\_BuildCarrierString (char selectorString[], int32 carrierNumber, int32 selectorStringOutLength, char selectorStringOut[]);
## **Purpose**
Creates the carrier string.
## **Parameters**

|*Input*|||
| :- | :- | :- |
|Name|Type|Description|
|selectorString|char[]|Specifies a selector string comprising of the signal name, result name, and subblock number. If you do not specify the signal name, the default signal instance is used. If you do not specify the result name, the default result instance is used. <br>Example:<br>"subblock0"<br>"signal::sig1/subblock0"<br>"result::r1/subblock0"<br>"signal::sig1/result::r1/subblock0"<br>You can use the [RFmxNR_BuildSubblockString](javascript:LaunchMergedHelp\('rfmxnr.chm', 'rfmxnrcvi.chm', 'cviRFmxNR_BuildSubblockString.html'\)) function to build the selector string.|
|carrierNumber|int32|Specifies the carrier number for building the selector string. |
|selectorStringOutLength|int32|Specifies the length of the string that is returned by the **selectorStringOut** parameter. To get the minimum buffer size required to build the selector string, set the **selectorStringOutLength** parameter to 0. |
|*Output*|||
|Name|Type|Description|
|selectorStringOut|char[]|Returns the selector string.|
## **Return Value**

|Name|Type|Description|
| :- | :- | :- |

# **RFmxNR\_BuildBandwidthPartString**
int32 \_\_stdcall RFmxNR\_BuildBandwidthPartString (char selectorString[], int32 bandwidthPartNumber, int32 selectorStringOutLength, char selectorStringOut[]);
## **Purpose**
Creates the bandwidth part string.
## **Parameters**

|*Input*|||
| :- | :- | :- |
|Name|Type|Description|
|selectorString|char[]|Specifies a selector string comprising of the signal name, result name, subblock number, and carrier number. If you do not specify the signal name, the default signal instance is used. If you do not specify the result name, the default result instance is used. <br>Example:<br>"subblock0/carrier0"<br>"signal::sig1/subblock0/carrier0"<br>"result::r1/subblock0/carrier0"<br>"signal::sig1/result::r1/subblock0/carrier0"<br>You can use the [RFmxNR_BuildCarrierString](javascript:LaunchMergedHelp\('rfmxnr.chm', 'rfmxnrcvi.chm', 'cviRFmxNR_BuildCarrierString.html'\)) function to build the selector string.|
|bandwidthPartNumber|int32|Specifies the bandwidth part number for building the selector string. |
|selectorStringOutLength|int32|Specifies the length of the string that is returned by the **selectorStringOut** parameter. To get the minimum buffer size required to build the selector string, set the **selectorStringOutLength** parameter to 0. |
|*Output*|||
|Name|Type|Description|
|selectorStringOut|char[]|Returns the selector string.|
## **Return Value**

|Name|Type|Description|
| :- | :- | :- |

# **RFmxNR\_BuildUserString**
int32 \_\_stdcall RFmxNR\_BuildUserString (char selectorString[], int32 userNumber, int32 selectorStringOutLength, char selectorStringOut[]);
## **Purpose**
Creates the user number string. 
## **Parameters**

|*Input*|||
| :- | :- | :- |
|Name|Type|Description|
|selectorString|char[]|Specifies a selector string comprising of the signal name, result name, subblock number, and bandwidth part number. If you do not specify the signal name, the default signal instance is used. If you do not specify the result name, the default result instance is used. <br>Example:<br>"subblock0/carrier0/bwp0"<br>"signal::sig1/subblock0/carrier0/bwp0"<br>"result::r1/subblock0/carrier0/bwp0"<br>"signal::sig1/result::r1/subblock0/carrier0/bwp0"<br>You can use the [RFmxNR_BuildBandwidthPartString](javascript:LaunchMergedHelp\('rfmxnr.chm', 'rfmxnrcvi.chm', 'cviRFmxNR_BuildBandwidthPartString.html'\)) function to build the selector string.|
|userNumber|int32|Specifies the user number for building the selector string. |
|selectorStringOutLength|int32|Specifies the length of the string that is returned by the **selectorStringOut** parameter. To get the minimum buffer size required to build the selector string, set the **selectorStringOutLength** parameter to 0. |
|*Output*|||
|Name|Type|Description|
|selectorStringOut|char[]|Returns the selector string.|
## **Return Value**

|Name|Type|Description|
| :- | :- | :- |

# **RFmxNR\_BuildPUSCHString**
int32 \_\_stdcall RFmxNR\_BuildPUSCHString (char selectorString[], int32 PUSCHNumber, int32 selectorStringOutLength, char selectorStringOut[]);
## **Purpose**
Creates the PUSCH string.
## **Parameters**

|*Input*|||
| :- | :- | :- |
|Name|Type|Description|
|selectorString|char[]|Specifies a selector string comprising of the signal name, result name, subblock number, bandwidth part number, and user number. If you do not specify the signal name, the default signal instance is used. If you do not specify the result name, the default result instance is used. <br>Example:<br>"subblock0/carrier0/bwp0/user0"<br>"signal::sig1/subblock0/carrier0/bwp0/user0"<br>"signal::sig1/result::r1/subblock0/carrier0/bwp/user0"<br>"result::r1/subblock0/carrier0/bwp0/user0"<br>You can use the [RFmxNR_BuildUserString](javascript:LaunchMergedHelp\('rfmxnr.chm', 'rfmxnrcvi.chm', 'cviRFmxNR_BuildUserString.html'\)) function to build the selector string.|
|PUSCHNumber|int32|Specifies the PUSCH number for building the selector string. |
|selectorStringOutLength|int32|Specifies the length of the string that is returned by the **selectorStringOut** parameter. To get the minimum buffer size required to build the selector string, set the **selectorStringOutLength** parameter to 0. |
|*Output*|||
|Name|Type|Description|
|selectorStringOut|char[]|Returns the selector string.|
## **Return Value**

|Name|Type|Description|
| :- | :- | :- |

# **RFmxNR\_BuildPUSCHClusterString**
int32 \_\_stdcall RFmxNR\_BuildPUSCHClusterString (char selectorString[], int32 PUSCHClusterNumber, int32 selectorStringOutLength, char selectorStringOut[]);
## **Purpose**
Creates a PUSCH Cluster string.
## **Parameters**

|*Input*|||
| :- | :- | :- |
|Name|Type|Description|
|selectorString|char[]|Specifies a selector string comprising of the signal name, result name, subblock number, bandwidth part number, user number, and pusch number. If you do not specify the signal name, the default signal instance is used. If you do not specify the result name, the default result instance is used. <br>Example:<br>"subblock0/carrier0/bwp0/user0/pusch0"<br>"signal::sig1/subblock0/carrier0/bwp0/user0/pusch0"<br>"signal::sig1/result::r1/subblock0/carrier0/bwp/user0/pusch0"<br>"result::r1/subblock0/carrier0/bwp0/user0/pusch0"<br>You can use the [RFmxNR_BuildPUSCHString](javascript:LaunchMergedHelp\('rfmxnr.chm', 'rfmxnrcvi.chm', 'cviRFmxNR_BuildPUSCHString.html'\)) function to build the selector string.|
|PUSCHClusterNumber|int32|Specifies the PUSCH cluster number for building the selector string. |
|selectorStringOutLength|int32|Specifies the length of the string that is returned by the **selectorStringOut** parameter. To get the minimum buffer size required to build the selector string, set the **selectorStringOutLength** parameter to 0. |
|*Output*|||
|Name|Type|Description|
|selectorStringOut|char[]|Returns the selector string.|
## **Return Value**

|Name|Type|Description|
| :- | :- | :- |

# **RFmxNR\_BuildPDSCHString**
int32 \_\_stdcall RFmxNR\_BuildPDSCHString (char selectorString[], int32 PDSCHNumber, int32 selectorStringOutLength, char selectorStringOut[]);
## **Purpose**
Creates the PDSCH string.
## **Parameters**

|*Input*|||
| :- | :- | :- |
|Name|Type|Description|
|selectorString|char[]|Specifies a selector string comprising of the signal name, result name, subblock number, bandwidth part number, and user number. If you do not specify the signal name, the default signal instance is used. If you do not specify the result name, the default result instance is used. <br>Example:<br>"subblock0/carrier0/bwp0/user0"<br>"signal::sig1/subblock0/carrier0/bwp0/user0"<br>"signal::sig1/result::r1/subblock0/carrier0/bwp/user0"<br>"result::r1/subblock0/carrier0/bwp0/user0"<br>You can use the [RFmxNR_BuildUserString](javascript:LaunchMergedHelp\('rfmxnr.chm', 'rfmxnrcvi.chm', 'cviRFmxNR_BuildUserString.html'\)) function to build the selector string.|
|PDSCHNumber|int32|Specifies the PDSCH number for building the selector string. |
|selectorStringOutLength|int32|Specifies the length of the string that is returned by the **selectorStringOut** parameter. To get the minimum buffer size required to build the selector string, set the **selectorStringOutLength** parameter to 0. |
|*Output*|||
|Name|Type|Description|
|selectorStringOut|char[]|Returns the selector string.|
## **Return Value**

|Name|Type|Description|
| :- | :- | :- |

# **RFmxNR\_BuildPDSCHClusterString**
int32 \_\_stdcall RFmxNR\_BuildPDSCHClusterString (char selectorString[], int32 PDSCHClusterNumber, int32 selectorStringOutLength, char selectorStringOut[]);
## **Purpose**
Creates a PDSCH Cluster string.
## **Parameters**

|*Input*|||
| :- | :- | :- |
|Name|Type|Description|
|selectorString|char[]|Specifies a selector string comprising of the signal name, result name, subblock number, bandwidth part number, user number, and pdsch number. If you do not specify the signal name, the default signal instance is used. If you do not specify the result name, the default result instance is used. <br>Example:<br>"subblock0/carrier0/bwp0/user0/pdsch0"<br>"signal::sig1/subblock0/carrier0/bwp0/user0/pdsch0"<br>"signal::sig1/result::r1/subblock0/carrier0/bwp/user0/pdsch0"<br>"result::r1/subblock0/carrier0/bwp0/user0/pdsch0"<br>You can use the [RFmxNR_BuildPDSCHString](javascript:LaunchMergedHelp\('rfmxnr.chm', 'rfmxnrcvi.chm', 'cviRFmxNR_BuildPDSCHString.html'\)) function to build the selector string.|
|PDSCHClusterNumber|int32|Specifies the PDSCH cluster number for building the selector string. |
|selectorStringOutLength|int32|Specifies the length of the string that is returned by the **selectorStringOut** parameter. To get the minimum buffer size required to build the selector string, set the **selectorStringOutLength** parameter to 0. |
|*Output*|||
|Name|Type|Description|
|selectorStringOut|char[]|Returns the selector string.|
## **Return Value**

|Name|Type|Description|
| :- | :- | :- |


# Signal Detection Attributes
  - [**RFMXNR\_ATTR\_AUTO\_RESOURCE\_BLOCK\_DETECTION\_ENABLED**](#RFMXNR_ATTR_AUTO_RESOURCE_BLOCK_DETECTION_ENABLED)
# **RFMXNR\_ATTR\_AUTO\_RESOURCE\_BLOCK\_DETECTION\_ENABLED**

|**Data Type:**|int32|
| :- | :- |
|**Access:**|read/write|
|**Functions:**|RFmxNR\_SetAttributeI32<br>RFmxNR\_GetAttributeI32|
|**Description:**|Specifies whether the values of modulation type, number of resource block clusters, resource block offsets, and number of resource blocks are auto-detected by the measurement or configured by you.<br><br>When you set the RFMXNR\_ATTR\_LINK\_DIRECTION attribute to RFMXNR\_VAL\_LINK\_DIRECTION\_UPLINK, enabling RFMXNR\_ATTR\_AUTO\_RESOURCE\_BLOCK\_DETECTION\_ENABLED attribute detects the RFMXNR\_ATTR\_PUSCH\_MODULATION\_TYPE, RFMXNR\_ATTR\_PUSCH\_NUMBER\_OF\_RESOURCE\_BLOCK\_CLUSTERS, RFMXNR\_ATTR\_PUSCH\_RESOURCE\_BLOCK\_OFFSET, and RFMXNR\_ATTR\_PUSCH\_NUMBER\_OF\_RESOURCE\_BLOCKS attributes.<br><br>When you set the RFMXNR\_ATTR\_LINK\_DIRECTION attribute to RFMXNR\_VAL\_LINK\_DIRECTION\_DOWNLINK, enabling RFMXNR\_ATTR\_AUTO\_RESOURCE\_BLOCK\_DETECTION\_ENABLED attribute detects the PDSCH Mod Type, PDSCH Num RB Clusters, PDSCH RB Offset, and PDSCH Num RBs attributes.<br><br>When this attribute is enabled, the modulation type, number of resource block clusters, resource block offsets, and number of resource blocks of the received signal are assumed to be the constant in all active symbols of the received signal.<br><br>You do not need to use a selector string to configure or read this attribute for the default signal instance. Refer to the Selector Strings topic for information about the string syntax for named signals.<br><br>The default value is RFMXNR\_VAL\_AUTO\_RESOURCE\_BLOCK\_DETECTION\_ENABLED\_TRUE.<br><br>Get Function: RFmxNR\_GetAutoResourceBlockDetectionEnabled<br>Set Function: RFmxNR\_SetAutoResourceBlockDetectionEnabled|
|**Values:**||

|RFMXNR\_VAL\_AUTO\_RESOURCE\_BLOCK\_DETECTION\_ENABLED\_FALSE (0)|The values of modulation type, number of resource block clusters, resource block offsets, and number of resource blocks that you specify are used for the measurement. |
| :- | :- |
|RFMXNR\_VAL\_AUTO\_RESOURCE\_BLOCK\_DETECTION\_ENABLED\_TRUE (1)|The values of modulation type, number of resource block clusters, resource block offsets, and number of resource blocks are auto-detected by the measurement. |

|||
| :- | :- |


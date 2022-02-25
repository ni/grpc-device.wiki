# List Attributes
  - [**RFMXNR\_ATTR\_NUMBER\_OF\_STEPS**](#RFMXNR_ATTR_NUMBER_OF_STEPS)
  - [**Step**](#step)
    - [**RFMXNR\_ATTR\_LIST\_STEP\_TIMER\_UNIT**](#RFMXNR_ATTR_LIST_STEP_TIMER_UNIT)
    - [**RFMXNR\_ATTR\_LIST\_STEP\_TIMER\_DURATION**](#RFMXNR_ATTR_LIST_STEP_TIMER_DURATION)
    - [**RFMXNR\_ATTR\_LIST\_STEP\_TIMER\_OFFSET**](#RFMXNR_ATTR_LIST_STEP_TIMER_OFFSET)
# **RFMXNR\_ATTR\_NUMBER\_OF\_STEPS**

|**Data Type:**|int32|
| :- | :- |
|**Access:**|read/write|
|**Functions:**|RFmxNR\_SetAttributeI32<br>RFmxNR\_GetAttributeI32|
|**Description:**|Specifies the number of active steps in the list.<br><br>You need to use a selector string to configure or read this attribute for the list instance.<br><br>The default value is 0.<br><br>Get Function: RFmxNR\_GetNumberOfSteps<br>Set Function: RFmxNR\_SetNumberOfSteps|

# Step

# **RFMXNR\_ATTR\_LIST\_STEP\_TIMER\_UNIT**

|**Data Type:**|int32|
| :- | :- |
|**Access:**|read/write|
|**Functions:**|RFmxNR\_SetAttributeI32<br>RFmxNR\_GetAttributeI32|
|**Description:**|Specifies the units in which RFMXNR\_ATTR\_LIST\_STEP\_TIMER\_DURATION and RFMXNR\_ATTR\_LIST\_STEP\_TIMER\_OFFSET are specified.<br><br>You need to use a selector string to configure or read this attribute for the list step instance.<br><br>The default value is RFMXNR\_VAL\_LIST\_STEP\_TIMER\_UNIT\_SLOT.<br><br>Get Function: RFmxNR\_GetListStepTimerUnit<br>Set Function: RFmxNR\_SetListStepTimerUnit|
|**Values:**||

|RFMXNR\_VAL\_LIST\_STEP\_TIMER\_UNIT\_SLOT (1)|List Step Timer Duration and List Step Timer Offset are specified in units of slots. |
| :- | :- |
|RFMXNR\_VAL\_LIST\_STEP\_TIMER\_UNIT\_TIME (6)|List Step Timer Duration and List Step Timer Offset are specified in seconds. Specify the List Step Timer Duration and List Step Timer Offset in multiples of 1 ms \* (15 kHz/minimum subcarrier spacing of all carriers). All slots within this notional time duration are analysed. |

|||
| :- | :- |

# **RFMXNR\_ATTR\_LIST\_STEP\_TIMER\_DURATION**

|**Data Type:**|float64|
| :- | :- |
|**Access:**|read/write|
|**Functions:**|RFmxNR\_SetAttributeF64<br>RFmxNR\_GetAttributeF64|
|**Description:**|Specifies the duration of a given list step in units specified by RFMXNR\_ATTR\_LIST\_STEP\_TIMER\_UNIT.<br><br>You need to use a selector string to configure or read this attribute for the list step instance.<br><br>The default value is 0.<br><br>Get Function: RFmxNR\_GetListStepTimerDuration<br>Set Function: RFmxNR\_SetListStepTimerDuration|

# **RFMXNR\_ATTR\_LIST\_STEP\_TIMER\_OFFSET**

|**Data Type:**|float64|
| :- | :- |
|**Access:**|read/write|
|**Functions:**|RFmxNR\_SetAttributeF64<br>RFmxNR\_GetAttributeF64|
|**Description:**|Specifies the offset from the start of the step for which the measurements are computed. The unit for this attribute is specified by RFMXNR\_ATTR\_LIST\_STEP\_TIMER\_UNIT. This attribute is valid only when you set the RFMXNR\_ATTR\_DIGITAL\_EDGE\_TRIGGER\_SOURCE attribute to RFMXNR\_VAL\_TIMER\_EVENT\_STR.<br><br>You need to use a selector string to configure or read this attribute for the list step instance.<br><br>The default value is 0.<br><br>Get Function: RFmxNR\_GetListStepTimerOffset<br>Set Function: RFmxNR\_SetListStepTimerOffset|


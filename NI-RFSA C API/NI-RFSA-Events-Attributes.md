# Events Attributes
  - [**Ready For Start**](#ready-for-start)
    - [**NIRFSA\_ATTR\_EXPORTED\_READY\_FOR\_START\_EVENT\_OUTPUT\_TERMINAL**](#NIRFSA_ATTR_EXPORTED_READY_FOR_START_EVENT_OUTPUT_TERMINAL)
    - [**NIRFSA\_ATTR\_READY\_FOR\_START\_EVENT\_TERMINAL\_NAME**](#NIRFSA_ATTR_READY_FOR_START_EVENT_TERMINAL_NAME)
  - [**Ready For Advance**](#ready-for-advance)
    - [**NIRFSA\_ATTR\_EXPORTED\_READY\_FOR\_ADVANCE\_EVENT\_OUTPUT\_TERMINAL**](#NIRFSA_ATTR_EXPORTED_READY_FOR_ADVANCE_EVENT_OUTPUT_TERMINAL)
    - [**NIRFSA\_ATTR\_READY\_FOR\_ADVANCE\_EVENT\_TERMINAL\_NAME**](#NIRFSA_ATTR_READY_FOR_ADVANCE_EVENT_TERMINAL_NAME)
  - [**Ready For Ref**](#ready-for-ref)
    - [**NIRFSA\_ATTR\_EXPORTED\_READY\_FOR\_REF\_EVENT\_OUTPUT\_TERMINAL**](#NIRFSA_ATTR_EXPORTED_READY_FOR_REF_EVENT_OUTPUT_TERMINAL)
    - [**NIRFSA\_ATTR\_READY\_FOR\_REF\_EVENT\_TERMINAL\_NAME**](#NIRFSA_ATTR_READY_FOR_REF_EVENT_TERMINAL_NAME)
  - [**End Of Record**](#end-of-record)
    - [**NIRFSA\_ATTR\_EXPORTED\_END\_OF\_RECORD\_EVENT\_OUTPUT\_TERMINAL**](#NIRFSA_ATTR_EXPORTED_END_OF_RECORD_EVENT_OUTPUT_TERMINAL)
    - [**NIRFSA\_ATTR\_END\_OF\_RECORD\_EVENT\_TERMINAL\_NAME**](#NIRFSA_ATTR_END_OF_RECORD_EVENT_TERMINAL_NAME)
  - [**Done**](#done)
    - [**NIRFSA\_ATTR\_EXPORTED\_DONE\_EVENT\_OUTPUT\_TERMINAL**](#NIRFSA_ATTR_EXPORTED_DONE_EVENT_OUTPUT_TERMINAL)
    - [**NIRFSA\_ATTR\_DONE\_EVENT\_TERMINAL\_NAME**](#NIRFSA_ATTR_DONE_EVENT_TERMINAL_NAME)
  - [**User Source**](#user-source)
    - [**NIRFSA\_ATTR\_USER\_SOURCE\_PULSE\_WIDTH**](#NIRFSA_ATTR_USER_SOURCE_PULSE_WIDTH)
    - [**NIRFSA\_ATTR\_USER\_SOURCE\_PULSE\_WIDTH\_UNITS**](#NIRFSA_ATTR_USER_SOURCE_PULSE_WIDTH_UNITS)
# Ready For Start

# **NIRFSA\_ATTR\_EXPORTED\_READY\_FOR\_START\_EVENT\_OUTPUT\_TERMINAL**
## **Specific Attribute**

|**Data<br>type**|**Access**|**High Level Functions**|
| :- | :- | :- |
|ViString|R/W|[niRFSA_ExportSignal](#chmtopic33)|
## **Description**
Specifies the destination terminal for the Ready for Start Event.

|NIRFSA\_VAL\_DO\_NOT\_EXPORT\_STR ("")|The signal is not exported.|
| :- | :- |
|NIRFSA\_VAL\_CLK\_OUT\_STR ("ClkOut")|The signal is exported to the CLK OUT connector on the PXIe-5622/5624 front panel. |
|NIRFSA\_VAL\_REF\_OUT\_STR ("RefOut")|The signal is exported to the REF IN/OUT terminal on the PXI/PXIe-5652 and the REF OUT terminal on the PXIe-5644/5645/5646 and PXIe-5820/5830/5831/5832/5840/5841.|
|NIRFSA\_VAL\_REF\_OUT2\_STR ("RefOut2")|The signal is exported to the REF OUT2 terminal on the LO. This connector exists only on the PXIe-5652.|
|NIRFSA\_VAL\_PFI0\_STR ("PFI0")|The signal is exported to the PFI 0 connector. For the PXIe-5841 with PXIe-5655, the signal is exported to the PXIe-5841 PFI 0.|
|NIRFSA\_VAL\_PFI1\_STR ("PFI1")|The signal is exported to the PFI 1 connector on the PXI-5142 and PXIe-5622.|
|NIRFSA\_VAL\_PXI\_TRIG0\_STR ("PXI\_Trig0")|The signal is exported to the PXI trigger line 0.|
|NIRFSA\_VAL\_PXI\_TRIG1\_STR ("PXI\_Trig1")|The signal is exported to the PXI trigger line 1.|
|NIRFSA\_VAL\_PXI\_TRIG2\_STR ("PXI\_Trig2")|The signal is exported to the PXI trigger line 2.|
|NIRFSA\_VAL\_PXI\_TRIG3\_STR ("PXI\_Trig3")|The signal is exported to the PXI trigger line 3.|
|NIRFSA\_VAL\_PXI\_TRIG4\_STR ("PXI\_Trig4")|The signal is exported to the PXI trigger line 4.|
|NIRFSA\_VAL\_PXI\_TRIG5\_STR ("PXI\_Trig5")|The signal is exported to the PXI trigger line 5.|
|NIRFSA\_VAL\_PXI\_TRIG6\_STR ("PXI\_Trig6")|The signal is exported to the PXI trigger line 6.|
|NIRFSA\_VAL\_PXI\_TRIG7\_STR ("PXI\_Trig7")|The signal is exported to the PXI trigger line 7.|
|NIRFSA\_VAL\_PXI\_STAR\_STR ("PXI\_Star")|The signal is exported to the PXI star trigger line.|
|NIRFSA\_VAL\_PXIE\_DSTARC\_STR ("PXIe\_DStarC")|The trigger is received on the PXIe DStar C trigger line. This value is valid on only the PXIe-5820/5830/5831/5832/5840/5841.|
**Default Value**: "" (empty string)

**Supported Devices**: PXIe-5644/5645/5646, PXI-5661, PXIe-5663/5663E/5665/5667/5668, PXIe-5820/5830/5831/5832/5840/5841
# **NIRFSA\_ATTR\_READY\_FOR\_START\_EVENT\_TERMINAL\_NAME**
## **Specific Attribute** 

|**Data<br>type**|**Access**|**High Level Functions**|
| :- | :- | :- |
|ViString|RO|[niRFSA_GetTerminalName](#chmtopic34)|
## **Description**
Returns the fully qualified signal name as a string. 

**Default Values**: 

**PXIe-5830/5831/5832**: /*BasebandModule*/ai/0/ReadyForStartEvent, where *BasebandModule* is the name of the baseband module of your device in MAX.

**PXIe-5820/5840/5841**: /*ModuleName*/ai/0/ReadyForStartEvent, where *ModuleName* is the name of your device in MAX.

**All other devices**: /*DigitizerName*/ReadyForStartEvent, where *DigitizerName* is the name associated with your digitizer module in MAX.

**Supported Devices**: PXIe-5663/5663E/5665/5667/5668, PXIe-5820/5830/5831/5832/5840/5841

**Related Topics**

Events
# Ready For Advance

# **NIRFSA\_ATTR\_EXPORTED\_READY\_FOR\_ADVANCE\_EVENT\_OUTPUT\_TERMINAL**
## **Specific Attribute**

|**Data<br>type**|**Access**|**High Level Functions**|
| :- | :- | :- |
|ViString|R/W|[niRFSA_ExportSignal](#chmtopic33)|
## **Description**
Specifies the destination terminal for the Ready for Advance Event.

|NIRFSA\_VAL\_DO\_NOT\_EXPORT\_STR ("")|The signal is not exported.|
| :- | :- |
|NIRFSA\_VAL\_CLK\_OUT\_STR ("ClkOut")|The signal is exported to the CLK OUT connector on the PXIe-5622/5624 front panel. |
|NIRFSA\_VAL\_REF\_OUT\_STR ("RefOut")|The signal is exported to the REF IN/OUT terminal on the PXI/PXIe-5652 and the REF OUT terminal on the PXIe-5644/5645/5646 and PXIe-5820/5830/5831/5832/5840/5841.|
|NIRFSA\_VAL\_REF\_OUT2\_STR ("RefOut2")|The signal is exported to the REF OUT2 terminal on the LO. This connector exists on only the PXIe-5652.|
|NIRFSA\_VAL\_PFI0\_STR ("PFI0")|The signal is exported to the PFI 0 connector. For the PXIe-5841 with PXIe-5655, the signal is exported to the PXIe-5841 PFI 0.|
|NIRFSA\_VAL\_PFI1\_STR ("PFI1")|The signal is exported to the PFI 1 connector on the PXI-5142 and PXIe-5622.|
|NIRFSA\_VAL\_PXI\_TRIG0\_STR ("PXI\_Trig0")|The signal is exported to the PXI trigger line 0.|
|NIRFSA\_VAL\_PXI\_TRIG1\_STR ("PXI\_Trig1")|The signal is exported to the PXI trigger line 1.|
|NIRFSA\_VAL\_PXI\_TRIG2\_STR ("PXI\_Trig2")|The signal is exported to the PXI trigger line 2.|
|NIRFSA\_VAL\_PXI\_TRIG3\_STR ("PXI\_Trig3")|The signal is exported to the PXI trigger line 3.|
|NIRFSA\_VAL\_PXI\_TRIG4\_STR ("PXI\_Trig4")|The signal is exported to the PXI trigger line 4.|
|NIRFSA\_VAL\_PXI\_TRIG5\_STR ("PXI\_Trig5")|The signal is exported to the PXI trigger line 5.|
|NIRFSA\_VAL\_PXI\_TRIG6\_STR ("PXI\_Trig6")|The signal is exported to the PXI trigger line 6.|
|NIRFSA\_VAL\_PXI\_TRIG7\_STR ("PXI\_Trig7")|The signal is exported to the PXI trigger line 7.|
|NIRFSA\_VAL\_PXI\_STAR\_STR ("PXI\_Star")|The signal is exported to the PXI star trigger line.|
|NIRFSA\_VAL\_PXIE\_DSTARC\_STR ("PXIe\_DStarC")|The trigger is received on the PXIe DStar C trigger line. This value is valid on only the PXIe-5820/5830/5831/5832/5840/5841.|
**Default Value**: "" (empty string) 

**Supported Devices**: PXIe-5644/5645/5646, PXI-5661, PXIe-5663/5663E/5665/5667/5668, PXIe-5820/5830/5831/5832/5840/5841
# **NIRFSA\_ATTR\_READY\_FOR\_ADVANCE\_EVENT\_TERMINAL\_NAME**
## **Specific Attribute** 

|**Data<br>type**|**Access**|**High Level Functions**|
| :- | :- | :- |
|ViString|RO|[niRFSA_GetTerminalName](#chmtopic34)|
## **Description**
Returns the fully qualified signal name as a string. 

**Default Values**: 

**PXIe-5830/5831/5832**: /*BasebandModule*/ai/0/ReadyForAdvanceEvent, where *BasebandModule* is the name of the baseband module of your device in MAX.

**PXIe-5820/5840/5841**: /*ModuleName*/ai/0/ReadyForAdvanceEvent, where *ModuleName* is the name of your device in MAX.

**All other devices**: /*DigitizerName*/ReadyForAdvanceEvent, where *DigitizerName* is the name associated with your digitizer module in MAX.

**Supported Devices**: PXIe-5663/5663E/5665/5667/5668, PXIe-5820/5830/5831/5832/5840/5841

**Related Topics**

Events
# Ready For Ref

# **NIRFSA\_ATTR\_EXPORTED\_READY\_FOR\_REF\_EVENT\_OUTPUT\_TERMINAL**
## **Specific Attribute**

|**Data<br>type**|**Access**|**High Level Functions**|
| :- | :- | :- |
|ViString|R/W|[niRFSA_ExportSignal](#chmtopic33)|
## **Description**
Specifies the destination terminal for the Ready for Reference Event.

|NIRFSA\_VAL\_DO\_NOT\_EXPORT\_STR ("")|The signal is not exported.|
| :- | :- |
|NIRFSA\_VAL\_CLK\_OUT\_STR ("ClkOut")|The signal is exported to the CLK OUT connector on the PXIe-5622/5624 front panel. |
|NIRFSA\_VAL\_REF\_OUT\_STR ("RefOut")|The signal is exported to the REF IN/OUT terminal on the PXI/PXIe-5652 and the REF OUT terminal on the PXIe-5644/5645/5646 and PXIe-5820/5830/5831/5832/5840/5841.|
|NIRFSA\_VAL\_REF\_OUT2\_STR ("RefOut2")|The signal is exported to the REF OUT2 terminal on the LO. This connector exists on only the PXIe-5652.|
|NIRFSA\_VAL\_PFI0\_STR ("PFI0")|The signal is exported to the PFI 0 connector. For the PXIe-5841 with PXIe-5655, the signal is exported to the PXIe-5841 PFI 0.|
|NIRFSA\_VAL\_PFI1\_STR ("PFI1")|The signal is exported to the PFI 1 connector on the PXI-5142 and PXIe-5622.|
|NIRFSA\_VAL\_PXI\_TRIG0\_STR ("PXI\_Trig0")|The signal is exported to the PXI trigger line 0.|
|NIRFSA\_VAL\_PXI\_TRIG1\_STR ("PXI\_Trig1")|The signal is exported to the PXI trigger line 1.|
|NIRFSA\_VAL\_PXI\_TRIG2\_STR ("PXI\_Trig2")|The signal is exported to the PXI trigger line 2.|
|NIRFSA\_VAL\_PXI\_TRIG3\_STR ("PXI\_Trig3")|The signal is exported to the PXI trigger line 3.|
|NIRFSA\_VAL\_PXI\_TRIG4\_STR ("PXI\_Trig4")|The signal is exported to the PXI trigger line 4.|
|NIRFSA\_VAL\_PXI\_TRIG5\_STR ("PXI\_Trig5")|The signal is exported to the PXI trigger line 5.|
|NIRFSA\_VAL\_PXI\_TRIG6\_STR ("PXI\_Trig6")|The signal is exported to the PXI trigger line 6.|
|NIRFSA\_VAL\_PXI\_TRIG7\_STR ("PXI\_Trig7")|The signal is exported to the PXI trigger line 7.|
|NIRFSA\_VAL\_PXI\_STAR\_STR ("PXI\_Star")|The signal is exported to the PXI star trigger line.|
|NIRFSA\_VAL\_PXIE\_DSTARC\_STR ("PXIe\_DStarC")|The trigger is received on the PXIe DStar C trigger line. This value is valid on only the PXIe-5820/5830/5831/5832/5840/5841.|
**Default Value**: "" (empty string) 

**Supported Devices**: PXIe-5644/5645/5646, PXI-5661, PXIe-5663/5663E/5665/5667/5668, PXIe-5820/5830/5831/5832/5840/5841
# **NIRFSA\_ATTR\_READY\_FOR\_REF\_EVENT\_TERMINAL\_NAME**
## **Specific Attribute** 

|**Data<br>type**|**Access**|**High Level Functions**|
| :- | :- | :- |
|ViString|RO|[niRFSA_GetTerminalName](#chmtopic34)|
## **Description**
Returns the fully qualified signal name as a string. 

**PXIe-5830/5831/5832**: /*BasebandModule*/ai/0/ReadyForReferenceEvent, where *BasebandModule* is the name of the baseband module of your device in MAX.

**PXIe-5820/5840/5841**: /*ModuleName*/ai/0/ReadyForReferenceEvent, where *ModuleName* is the name of your device in MAX.

**All other devices**: /*DigitizerName*/ReadyForReferenceEvent, where *DigitizerName* is the name associated with your digitizer module in MAX.

**Supported Devices**: PXIe-5663/5663E/5665/5667/5668, PXIe-5820/5830/5831/5832/5840/5841

**Related Topics**

Events
# End Of Record

# **NIRFSA\_ATTR\_EXPORTED\_END\_OF\_RECORD\_EVENT\_OUTPUT\_TERMINAL**
## **Specific Attribute** 

|**Data<br>type**|**Access**|**High Level Functions**|
| :- | :- | :- |
|ViString|R/W|[niRFSA_ExportSignal](#chmtopic33)|
## **Description**
Specifies the destination terminal for the End of Record Event.

**Defined Values:**


|NIRFSA\_VAL\_DO\_NOT\_EXPORT\_STR ("")|The signal is not exported.|
| :- | :- |
|NIRFSA\_VAL\_CLK\_OUT\_STR ("ClkOut")|The signal is exported to the CLK OUT connector on the PXIe-5622/5624 front panel. |
|NIRFSA\_VAL\_REF\_OUT\_STR ("RefOut")|The signal is exported to the REF IN/OUT terminal on the PXI/PXIe-5652 and the REF OUT terminal on the PXIe-5644/5645/5646 and PXIe-5820/5830/5831/5832/5840/5841.|
|NIRFSA\_VAL\_REF\_OUT2\_STR ("RefOut2")|The signal is exported to the REF OUT2 terminal on the LO. This connector exists on only the PXIe-5652.|
|NIRFSA\_VAL\_PFI0\_STR ("PFI0")|The signal is exported to the PFI 0 connector. For the PXIe-5841 with PXIe-5655, the signal is exported to the PXIe-5841 PFI 0.|
|NIRFSA\_VAL\_PFI1\_STR ("PFI1")|The signal is exported to the PFI 1 connector on the PXI-5142 and PXIe-5622.|
|NIRFSA\_VAL\_PXI\_TRIG0\_STR ("PXI\_Trig0")|The signal is exported to the PXI trigger line 0. |
|NIRFSA\_VAL\_PXI\_TRIG1\_STR ("PXI\_Trig1")|The signal is exported to the PXI trigger line 1.|
|NIRFSA\_VAL\_PXI\_TRIG2\_STR ("PXI\_Trig2")|The signal is exported to the PXI trigger line 2.|
|NIRFSA\_VAL\_PXI\_TRIG3\_STR ("PXI\_Trig3")|The signal is exported to the PXI trigger line 3.|
|NIRFSA\_VAL\_PXI\_TRIG4\_STR ("PXI\_Trig4")|The signal is exported to the PXI trigger line 4.|
|NIRFSA\_VAL\_PXI\_TRIG5\_STR ("PXI\_Trig5")|The signal is exported to the PXI trigger line 5.|
|NIRFSA\_VAL\_PXI\_TRIG6\_STR ("PXI\_Trig6")|The signal is exported to the PXI trigger line 6.|
|NIRFSA\_VAL\_PXI\_TRIG7\_STR ("PXI\_Trig7")|The signal is exported to the PXI trigger line 7.|
|NIRFSA\_VAL\_PXI\_STAR\_STR ("PXI\_Star")|The signal is exported to the PXI star trigger line.|
|NIRFSA\_VAL\_PXIE\_DSTARC\_STR ("PXIe\_DStarC")|The trigger is received on the PXIe DStar C trigger line. This value is valid on only the PXIe-5820/5830/5831/5832/5840/5841.|
**Default Value**: "" (empty string) 

**Supported Devices**: PXIe-5644/5645/5646, PXI-5661, PXIe-5663/5663E/5665/5667/5668, PXIe-5820/5830/5831/5832/5840/5841

**Related Topics**

Triggers

Events

Signal Routing
# **NIRFSA\_ATTR\_END\_OF\_RECORD\_EVENT\_TERMINAL\_NAME**
## **Specific Attribute** 

|**Data<br>type**|**Access**|**High Level Functions**|
| :- | :- | :- |
|ViString|RO|[niRFSA_GetTerminalName](#chmtopic34)|
## **Description**
Returns the fully qualified signal name as a string. 

**Default Values**: 

**PXIe-5830/5831/5832**: /*BasebandModule*/ai/0/EndOfRecordEvent, where *BasebandModule* is the name of the baseband module of your device in MAX. 

**PXIe-5820/5840/5841**: /*ModuleName*/ai/0/EndOfRecordEvent, where *ModuleName* is the name of your device in MAX.

**All other devices**:/*DigitizerName*/EndOfRecordEvent, where *DigitizerName* is the name associated with your digitizer module in MAX.

**Supported Devices**: PXIe-5663/5663E/5665/5667/5668, PXIe-5820/5830/5831/5832/5840/5841

**Related Topics**

Events
# Done

# **NIRFSA\_ATTR\_EXPORTED\_DONE\_EVENT\_OUTPUT\_TERMINAL**
## **Specific Attribute**

|**Data<br>type**|**Access**|**High Level Functions**|
| :- | :- | :- |
|ViString|R/W|[niRFSA_ExportSignal](#chmtopic33)|
## **Description**
Specifies the destination terminal for the Done Event.

**Defined Values:**


|NIRFSA\_VAL\_DO\_NOT\_EXPORT\_STR ("")|The signal is not exported.|
| :- | :- |
|NIRFSA\_VAL\_CLK\_OUT\_STR ("ClkOut")|The signal is exported to the CLK OUT connector on the PXIe-5622/5624 front panel. |
|NIRFSA\_VAL\_REF\_OUT\_STR ("RefOut")|The signal is exported to the REF IN/OUT terminal on the PXI/PXIe-5652 and the REF OUT terminal on the PXIe-5644/5645/5646 and PXIe-5820/5830/5831/5832/5840/5841.|
|NIRFSA\_VAL\_REF\_OUT2\_STR ("RefOut2")|The signal is exported to the REF OUT2 terminal on the LO. This connector exists on only the PXIe-5652.|
|NIRFSA\_VAL\_PFI0\_STR ("PFI0")|The signal is exported to the PFI 0 connector. For the PXIe-5841 with PXIe-5655, the signal is exported to the PXIe-5841 PFI 0.|
|NIRFSA\_VAL\_PFI1\_STR ("PFI1")|The signal is exported to the PFI 1 connector on the PXI-5142 and PXIe-5622.|
|NIRFSA\_VAL\_PXI\_TRIG0\_STR ("PXI\_Trig0")|The signal is exported to the PXI trigger line 0.|
|NIRFSA\_VAL\_PXI\_TRIG1\_STR ("PXI\_Trig1")|The signal is exported to the PXI trigger line 1.|
|NIRFSA\_VAL\_PXI\_TRIG2\_STR ("PXI\_Trig2")|The signal is exported to the PXI trigger line 2.|
|NIRFSA\_VAL\_PXI\_TRIG3\_STR ("PXI\_Trig3")|The signal is exported to the PXI trigger line 3.|
|NIRFSA\_VAL\_PXI\_TRIG4\_STR ("PXI\_Trig4")|The signal is exported to the PXI trigger line 4.|
|NIRFSA\_VAL\_PXI\_TRIG5\_STR ("PXI\_Trig5")|The signal is exported to the PXI trigger line 5.|
|NIRFSA\_VAL\_PXI\_TRIG6\_STR ("PXI\_Trig6")|The signal is exported to the PXI trigger line 6.|
|NIRFSA\_VAL\_PXI\_TRIG7\_STR ("PXI\_Trig7")|The signal is exported to the PXI trigger line 7.|
|NIRFSA\_VAL\_PXI\_STAR\_STR ("PXI\_Star")|The signal is exported to the PXI star trigger line.|
|NIRFSA\_VAL\_PXIE\_DSTARC\_STR ("PXIe\_DStarC")|The trigger is received on the PXIe DStar C trigger line. This value is valid on only the PXIe-5820/5830/5831/5832/5840/5841.|
**Default Value**: "" (empty string) 

**Supported Devices**: PXIe-5644/5645/5646, PXI-5661, PXIe-5663/5663E/5665/5667/5668, PXIe-5820/5830/5831/5832/5840/5841
# **NIRFSA\_ATTR\_DONE\_EVENT\_TERMINAL\_NAME**
## **Specific Attribute**

|**Data<br>type**|**Access**|**High Level Functions**|
| :- | :- | :- |
|ViString|RO|[niRFSA_GetTerminalName](#chmtopic34)|
## **Description**
Returns the fully qualified signal name as a string. 

**Default Values**: 

**PXIe-5830/5831/5832**: /*BasebandModule*/ai/0/DoneEvent, where *BasebandModule* is the name of the baseband module of your device in MAX.

**PXIe-5820/5840/5841**: /*ModuleName*/ai/0/DoneEvent, where *ModuleName* is the name of your device in MAX.

**All other devices**:/*DigitizerName*/DoneEvent, where *DigitizerName* is the name associated with your digitizer module in MAX.

**Supported Devices**: PXIe-5663/5663E/5665/5667/5668, PXIe-5820/5830/5831/5832/5840/5841
# User Source

# **NIRFSA\_ATTR\_USER\_SOURCE\_PULSE\_WIDTH**
## **Specific Attribute** 

|**Data<br>type**|**Access**|**High Level Functions**|
| :- | :- | :- |
|ViReal64|R/W|None|
## **Description**
Specifies the pulse width for the User Source. Use the [NIRFSA_ATTR_USER_SOURCE_PULSE_WIDTH_UNITS](#chmtopic290) attribute to set the units for the pulse width.

**Default Value**: 200E(-9) 

**Supported Devices**: PXIe-5820/5830/5831/5832/5840/5841
# **NIRFSA\_ATTR\_USER\_SOURCE\_PULSE\_WIDTH\_UNITS**
## **Specific Attribute** 

|**Data<br>type**|**Access**|**High Level Functions**|
| :- | :- | :- |
|ViInt32|R/W|None|
## **Description**
Specifies the pulse width units for the User Source. When the value is NIRFSA\_VAL\_PULSE\_WIDTH\_UNITS\_SECONDS, it is assumed that the clock rate of the signal is the data clock. Use NIRFSA\_VAL\_PULSE\_WIDTH\_UNITS\_CLOCK\_PERIODS if the user source clock rate is anything else.

**Defined Values:**

|NIRFSA\_VAL\_PULSE\_WIDTH\_UNITS\_SECONDS (6200)|Units are seconds.|
| :- | :- |
|NIRFSA\_VAL\_PULSE\_WIDTH\_UNITS\_CLOCK\_PERIODS (6201)|Units are clock periods.|
**Default Value**: NIRFSA\_VAL\_PULSE\_WIDTH\_UNITS\_SECONDS

**Supported Devices**: PXIe-5820/5830/5831/5832/5840/5841

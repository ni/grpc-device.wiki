# Events Attributes
  - [**NIRFSG\_ATTR\_EXPORTED\_CONFIGURATION\_SETTLED\_EVENT\_OUTPUT\_TERMINAL**](#NIRFSG_ATTR_EXPORTED_CONFIGURATION_SETTLED_EVENT_OUTPUT_TERMINAL)
  - [**NIRFSG\_ATTR\_CONFIGURATION\_SETTLED\_EVENT\_TERMINAL\_NAME**](#NIRFSG_ATTR_CONFIGURATION_SETTLED_EVENT_TERMINAL_NAME)
  - [**NIRFSG\_ATTR\_EXPORTED\_DONE\_EVENT\_OUTPUT\_TERMINAL**](#NIRFSG_ATTR_EXPORTED_DONE_EVENT_OUTPUT_TERMINAL)
  - [**NIRFSG\_ATTR\_DONE\_EVENT\_TERMINAL\_NAME**](#NIRFSG_ATTR_DONE_EVENT_TERMINAL_NAME)
  - [**Marker**](#marker)
    - [**NIRFSG\_ATTR\_MARKER\_EVENT\_OUTPUT\_BEHAVIOR**](#NIRFSG_ATTR_MARKER_EVENT_OUTPUT_BEHAVIOR)
    - [**NIRFSG\_ATTR\_EXPORTED\_MARKER\_EVENT\_OUTPUT\_TERMINAL**](#NIRFSG_ATTR_EXPORTED_MARKER_EVENT_OUTPUT_TERMINAL)
    - [**Pulse**](#pulse)
      - [**NIRFSG\_ATTR\_MARKER\_EVENT\_PULSE\_WIDTH\_UNITS**](#NIRFSG_ATTR_MARKER_EVENT_PULSE_WIDTH_UNITS)
      - [**NIRFSG\_ATTR\_MARKER\_EVENT\_PULSE\_WIDTH**](#NIRFSG_ATTR_MARKER_EVENT_PULSE_WIDTH)
    - [**NIRFSG\_ATTR\_MARKER\_EVENT\_TERMINAL\_NAME**](#NIRFSG_ATTR_MARKER_EVENT_TERMINAL_NAME)
    - [**Toggle**](#toggle)
      - [**NIRFSG\_ATTR\_MARKER\_EVENT\_TOGGLE\_INITIAL\_STATE**](#NIRFSG_ATTR_MARKER_EVENT_TOGGLE_INITIAL_STATE)
  - [**NIRFSG\_ATTR\_EXPORTED\_STARTED\_EVENT\_OUTPUT\_TERMINAL**](#NIRFSG_ATTR_EXPORTED_STARTED_EVENT_OUTPUT_TERMINAL)
  - [**NIRFSG\_ATTR\_STARTED\_EVENT\_TERMINAL\_NAME**](#NIRFSG_ATTR_STARTED_EVENT_TERMINAL_NAME)
  - [**Timer**](#timer)
    - [**NIRFSG\_ATTR\_TIMER\_EVENT\_INTERVAL**](#NIRFSG_ATTR_TIMER_EVENT_INTERVAL)
# **NIRFSG\_ATTR\_EXPORTED\_CONFIGURATION\_SETTLED\_EVENT\_OUTPUT\_TERMINAL**
## **Specific Attribute** 

|**Numeric Value**|**Data<br>type**|**Access**|**Applies to**|**Coercion**|**High Level Functions**|
| :- | :- | :- | :- | :- | :- |
|1150129|ViString|R/W|N/A|None|None|
## **Description**
Specifies the destination terminal for exporting the Configuration Settled event. To set this attribute, the NI-RFSG device must be in the Configuration state.

**Defined Values**:

|NIRFSG\_VAL\_DO\_NOT\_EXPORT\_STR|The signal is not exported.|
| :- | :- |
|NIRFSG\_VAL\_PXI\_TRIG0\_STR|PXI trigger line 0.|
|NIRFSG\_VAL\_PXI\_TRIG1\_STR|PXI trigger line 1.|
|NIRFSG\_VAL\_PXI\_TRIG2\_STR|PXI trigger line 2.|
|NIRFSG\_VAL\_PXI\_TRIG3\_STR|PXI trigger line 3.|
|NIRFSG\_VAL\_PXI\_TRIG4\_STR|PXI trigger line 4.|
|NIRFSG\_VAL\_PXI\_TRIG5\_STR|PXI trigger line 5.|
|NIRFSG\_VAL\_PXI\_TRIG6\_STR|PXI trigger line 6.|
|NIRFSG\_VAL\_PXIE\_DSTARC\_STR|PXIe DStar C trigger line. This value is valid on only the PXIe-5820/5830/5831/5832/5840/5841.|
|NIRFSG\_VAL\_TRIG\_OUT\_STR|TRIG IN/OUT terminal.|
**Supported Devices:** PXIe-5654/5654 with PXIe-5696, PXIe-5820/5830/5831/5832/5840/5841

**Related Topics**

Triggers

Events

PFI Lines

PXI Trigger Lines
# **NIRFSG\_ATTR\_CONFIGURATION\_SETTLED\_EVENT\_TERMINAL\_NAME**

|**Numeric Value**|**Data<br>type**|**Access**|**Coercion**|**High Level Functions**|
| :- | :- | :- | :- | :- |
|1150194|ViString|RO|None|None|
## **Description**
Returns the name of the fully qualified signal name as a string.

**Supported Devices:** PXIe-5654/5654 with PXIe-5696, PXIe-5820/5830/5831/5832/5840/5841

**Default Values**:

PXIe-5654/5654 with PXIe-5696: /*ModuleName*/ConfigurationSettledEvent, where *ModuleName* is the name of your device in MAX.

PXIe-5830/5831/5832: /*BasebandModule*/ao/0/ConfigurationSettledEvent, where *BasebandModule* is the name of the baseband module of your device in MAX.

PXIe-5820/5840/5841: /*ModuleName*/ao/0/ConfigurationSettledEvent, where *ModuleName* is the name of your device in MAX.

**Related Topics**

Events

Syntax for Terminal Names
# **NIRFSG\_ATTR\_EXPORTED\_DONE\_EVENT\_OUTPUT\_TERMINAL**
## **Specific Attribute** 

|**Numeric Value**|**Data<br>type**|**Access**|**Applies to**|**Coercion**|**High Level Functions**|
| :- | :- | :- | :- | :- | :- |
|1150063|ViString|R/W|N/A|None|[niRFSG_ExportSignal](#chmtopic45)|
## **Description**
Specifies the destination terminal for exporting the Done event. To set this attribute, the NI-RFSG device must be in the Configuration state.

**Defined Values**:

|NIRFSG\_VAL\_DO\_NOT\_EXPORT\_STR|The signal is not exported.|
| :- | :- |
|NIRFSG\_VAL\_PFI0\_STR|The signal is exported to the PFI 0 connector. For the PXIe-5841 with PXIe-5655, the signal is exported to the PXIe-5841 PFI 0.|
|NIRFSG\_VAL\_PFI1\_STR|The signal is exported to the PFI 1 connector.|
|NIRFSG\_VAL\_PFI4\_STR|The signal is exported to the PFI 4 connector.|
|NIRFSG\_VAL\_PFI5\_STR|The signal is exported to the PFI 5 connector.|
|NIRFSG\_VAL\_PXI\_TRIG0\_STR|The signal is exported to the PXI trigger line 0.|
|NIRFSG\_VAL\_PXI\_TRIG1\_STR|The signal is exported to the PXI trigger line 1.|
|NIRFSG\_VAL\_PXI\_TRIG2\_STR|The signal is exported to the PXI trigger line 2.|
|NIRFSG\_VAL\_PXI\_TRIG3\_STR|The signal is exported to the PXI trigger line 3.|
|NIRFSG\_VAL\_PXI\_TRIG4\_STR|The signal is exported to the PXI trigger line 4.|
|NIRFSG\_VAL\_PXI\_TRIG5\_STR|The signal is exported to the PXI trigger line 5.|
|NIRFSG\_VAL\_PXI\_TRIG6\_STR|The signal is exported to the PXI trigger line 6.|
|NIRFSG\_VAL\_PXIE\_DSTARC\_STR|The signal is exported to the PXIe DStar C trigger line. This value is valid on only the PXIe-5820/5830/5831/5832/5840/5841.|
**Supported Devices:** PXIe-5644/5645/5646, PXI-5670/5671, PXIe-5672/5673/5673E, PXIe-5820/5830/5831/5832/5840/5841

**Related Topics**

Triggers

Events

PFI Lines

PXI Trigger Lines
# **NIRFSG\_ATTR\_DONE\_EVENT\_TERMINAL\_NAME**

|**Numeric Value**|**Data<br>type**|**Access**|**Coercion**|**High Level Functions**|
| :- | :- | :- | :- | :- |
|1150113|ViString|RO|None|[niRFSG_GetTerminalName](#chmtopic42)|
## **Description**
Returns the name of the fully qualified signal name as a string.

**Default Values**:

PXI-5670/5671, PXIe-5672/5673/5673E: /*AWGName*/DoneEvent, where *AWGName* is the name of your associated AWG module in MAX.

PXIe-5830/5831/5832: /*BasebandModule*/ao/0/DoneEvent, where *BasebandModule* is the name of the baseband module of your device in MAX.

PXIe-5820/5840/5841: /*ModuleName*/ao/0/DoneEvent, where *ModuleName* is the name of your device in MAX.

**Supported Devices:** PXI-5670/5671, PXIe-5672/5673/5673E, PXIe-5820/5830/5831/5832/5840/5841

**Related Topics**

Events

Syntax for Terminal Names
# Marker

# **NIRFSG\_ATTR\_MARKER\_EVENT\_OUTPUT\_BEHAVIOR**

|**Numeric Value**|**Data<br>type**|**Access**|**Coercion**|**High Level Functions**|
| :- | :- | :- | :- | :- |
|1150206|ViInt32|R/W|None|None|
## **Description**
Specifies the output behavior for the Marker Event. To set this attribute, the NI-RFSG device must be in the Configuration state.

**Defined Values:**

|NIRFSG\_VAL\_PULSE|Specifies the Marker Event output behavior as pulse. |
| :- | :- |
|NIRFSG\_VAL\_TOGGLE|Specifies the Marker Event output behavior as toggle. |
**Default Value:** NIRFSG\_VAL\_PULSE

**Supported Devices:** PXIe-5820/5830/5831/5832/5840/5841

**Related Topics**

Marker Events
# **NIRFSG\_ATTR\_EXPORTED\_MARKER\_EVENT\_OUTPUT\_TERMINAL**
## **Specific Attribute** 

|**Numeric Value**|**Data<br>type**|**Access**|**Applies to**|**Coercion**|**High Level Functions**|
| :- | :- | :- | :- | :- | :- |
|1150064|ViString|R/W|N/A|None|[niRFSG_ExportSignal](#chmtopic45)|
## **Description**
Specifies the destination terminal for exporting the Marker Event. To set this attribute, the NI-RFSG device must be in the Configuration state.

**Defined Values**:

|NIRFSG\_VAL\_DO\_NOT\_EXPORT\_STR|The signal is not exported.|
| :- | :- |
|NIRFSG\_VAL\_PFI0\_STR|The signal is exported to the PFI 0 connector. For the PXIe-5841 with PXIe-5655, the signal is exported to the PXIe-5841 PFI 0.|
|NIRFSG\_VAL\_PFI1\_STR|The signal is exported to the PFI 1 connector.|
|NIRFSG\_VAL\_PFI4\_STR|The signal is exported to the PFI 4 connector.|
|NIRFSG\_VAL\_PFI5\_STR|The signal is exported to the PFI 5 connector.|
|NIRFSG\_VAL\_PXI\_TRIG0\_STR|The signal is exported to PXI trigger line 0.|
|NIRFSG\_VAL\_PXI\_TRIG1\_STR|The signal is exported to PXI trigger line 1.|
|NIRFSG\_VAL\_PXI\_TRIG2\_STR|The signal is exported to PXI trigger line 2.|
|NIRFSG\_VAL\_PXI\_TRIG3\_STR|The signal is exported to PXI trigger line 3.|
|NIRFSG\_VAL\_PXI\_TRIG4\_STR|The signal is exported to PXI trigger line 4.|
|NIRFSG\_VAL\_PXI\_TRIG5\_STR|The signal is exported to PXI trigger line 5.|
|NIRFSG\_VAL\_PXI\_TRIG6\_STR|The signal is exported to PXI trigger line 6.|
|NIRFSG\_VAL\_PXIE\_DSTARC\_STR|The signal is exported to the PXIe DStar C trigger line. This value is valid on only the PXIe-5820/5830/5831/5832/5840/5841.|
**Supported Devices:** PXIe-5644/5645/5646, PXI-5670/5671, PXIe-5672/5673/5673E, PXIe-5820/5830/5831/5832/5840/5841

**Related Topics**

Marker Events

PFI Lines

PXI Trigger Lines
# Pulse

# **NIRFSG\_ATTR\_MARKER\_EVENT\_PULSE\_WIDTH\_UNITS**

|**Numeric Value**|**Data<br>type**|**Access**|**Coercion**|**High Level Functions**|
| :- | :- | :- | :- | :- |
|1150208|ViInt32|R/W|None|None|
## **Description**
Specifies the pulse width units for the Marker Event. This attribute is valid only when the [NIRFSG_ATTR_MARKER_EVENT_OUTPUT_BEHAVIOR](#chmtopic220) attribute is set to NIRFSG\_VAL\_PULSE.

To set this attribute, the NI-RFSG device must be in the Configuration state.

**Defined Values:**

|NIRFSG\_VAL\_SECONDS|Specifies the Marker Event pulse width units as seconds. |
| :- | :- |
|NIRFSG\_VAL\_SAMPLE\_CLOCK\_PERIODS|Specifies the Marker Event pulse width units as Sample Clock periods. |
**Default Value:** NIRFSG\_VAL\_SECONDS

**Supported Devices:** PXIe-5820/5830/5831/5832/5840/5841

**Related Topics**

Marker Events
# **NIRFSG\_ATTR\_MARKER\_EVENT\_PULSE\_WIDTH**

|**Numeric Value**|**Data<br>type**|**Access**|**Coercion**|**High Level Functions**|
| :- | :- | :- | :- | :- |
|1150207|ViReal64|R/W|None|None|
## **Description**
Specifies the pulse width value for the Marker Event. Use the [NIRFSG_ATTR_MARKER_EVENT_PULSE_WIDTH_UNITS](#chmtopic222) attribute to set the units for the pulse width value. This attribute is valid only when the [NIRFSG_ATTR_MARKER_EVENT_OUTPUT_BEHAVIOR](#chmtopic220) attribute is set to NIRFSG\_VAL\_PULSE.

To set this attribute, the NI-RFSG device must be in the Configuration state.

**Default Value:** 200 ns

**Supported Devices:** PXIe-5820/5830/5831/5832/5840/5841

**Related Topics**

Marker Events
# **NIRFSG\_ATTR\_MARKER\_EVENT\_TERMINAL\_NAME**

|**Numeric Value**|**Data<br>type**|**Access**|**Coercion**|**High Level Functions**|
| :- | :- | :- | :- | :- |
|1150115|ViString|RO|None|[niRFSG_GetTerminalName](#chmtopic42)|
## **Description**
Returns the name of the fully qualified signal name as a string.

**Default Values**:

PXI-5670/5671, PXIe-5672/5673/5673E: /*AWGName*/Marker*X*Event, where *AWGName* is the name of your associated AWG module in MAX and *X* is Marker Event 0 through 3.

PXIe-5830/5831/5832: /*BasebandModule*/ao/0/Marker*X*Event, where *BasebandModule* is the name of the baseband module of your device in MAX and *X* is Marker Event 0 through 3.

PXIe-5820/5840/5841: /*ModuleName*/ao/0/Marker*X*Event, where *ModuleName* is the name of your device in MAX and *X* is Marker Event 0 through 3.

**Supported Devices:** PXI-5670/5671, PXIe-5672/5673/5673E, PXIe-5820/5830/5831/5832/5840/5841

**Related Topics**

Events

Syntax for Terminal Names
# Toggle

# **NIRFSG\_ATTR\_MARKER\_EVENT\_TOGGLE\_INITIAL\_STATE**

|**Numeric Value**|**Data<br>type**|**Access**|**Coercion**|**High Level Functions**|
| :- | :- | :- | :- | :- |
|1150209|ViInt32|R/W|None|None|
## **Description**
Specifies the initial state for the Marker Event when the [NIRFSG_ATTR_MARKER_EVENT_OUTPUT_BEHAVIOR](#chmtopic220) attribute is set to NIRFSG\_VAL\_TOGGLE.

To set this attribute, the NI-RFSG device must be in the Configuration state.

**Defined Values:**

|NIRFSG\_VAL\_DIGITAL\_LOW|Specifies the initial state of the Marker Event toggle behavior as digital low. |
| :- | :- |
|NIRFSG\_VAL\_DIGITAL\_HIGH|Specifies the initial state of the Marker Event toggle behavior as digital high. |
**Default Value:** NIRFSG\_VAL\_DIGITAL\_LOW

**Supported Devices:** PXIe-5820/5830/5831/5832/5840/5841

**Related Topics**

Marker Events
# **NIRFSG\_ATTR\_EXPORTED\_STARTED\_EVENT\_OUTPUT\_TERMINAL**
## **Specific Attribute** 

|**Numeric Value**|**Data<br>type**|**Access**|**Applies to**|**Coercion**|**High Level Functions**|
| :- | :- | :- | :- | :- | :- |
|1150065|ViString|R/W|N/A|None|[niRFSG_ExportSignal](#chmtopic45)|
## **Description**
Specifies the destination terminal for exporting the Started event. To set this attribute, the NI-RFSG device must be in the Configuration state.

**Defined Values**:

|NIRFSG\_VAL\_DO\_NOT\_EXPORT\_STR|The signal is not exported.|
| :- | :- |
|NIRFSG\_VAL\_PFI0\_STR|The signal is exported to the PFI 0 connector. For the PXIe-5841 with PXIe-5655, the signal is exported to the PXIe-5841 PFI 0.|
|NIRFSG\_VAL\_PFI1\_STR|The signal is exported to the PFI 1 connector.|
|NIRFSG\_VAL\_PFI4\_STR|The signal is exported to the PFI 4 connector.|
|NIRFSG\_VAL\_PFI5\_STR|The signal is exported to the PFI 5 connector.|
|NIRFSG\_VAL\_PXI\_TRIG0\_STR|The signal is exported to the PXI trigger line 0.|
|NIRFSG\_VAL\_PXI\_TRIG1\_STR|The signal is exported to the PXI trigger line 1.|
|NIRFSG\_VAL\_PXI\_TRIG2\_STR|The signal is exported to the PXI trigger line 2.|
|NIRFSG\_VAL\_PXI\_TRIG3\_STR|The signal is exported to the PXI trigger line 3.|
|NIRFSG\_VAL\_PXI\_TRIG4\_STR|The signal is exported to the PXI trigger line 4.|
|NIRFSG\_VAL\_PXI\_TRIG5\_STR|The signal is exported to the PXI trigger line 5.|
|NIRFSG\_VAL\_PXI\_TRIG6\_STR|The signal is exported to the PXI trigger line 6.|
|NIRFSG\_VAL\_PXIE\_DSTARC\_STR|The signal is exported to the PXIe DStar C trigger line. This value is valid on only the PXIe-5820/5830/5831/5832/5840/5841.|
**Supported Devices:** PXIe-5644/5645/5646, PXI-5670/5671, PXIe-5672/5673/5673E, PXIe-5820/5830/5831/5832/5840/5841

**Related Topics**

Events

PFI Lines

PXI Trigger Lines
# **NIRFSG\_ATTR\_STARTED\_EVENT\_TERMINAL\_NAME**

|**Numeric Value**|**Data<br>type**|**Access**|**Coercion**|**High Level Functions**|
| :- | :- | :- | :- | :- |
|1150112|ViString|RO|None|[niRFSG_GetTerminalName](#chmtopic42)|
## **Description**
Returns the name of the fully qualified signal name as a string.

**Default Values**:

PXI-5670/5671, PXIe-5672/5673/5673E: /*AWGName*/StartedEvent, where *AWGName* is the name of your associated AWG module in MAX.

PXIe-5830/5831/5832: /*BasebandModule*/ao/0/StartedEvent, where *BasebandModule* is the name of the baseband module of your device in MAX.

PXIe-5820/5840/5841: /*ModuleName*/ao/0/StartedEvent, where *ModuleName* is the name of your device in MAX.

**Supported Devices:** PXI-5670/5671, PXIe-5672/5673/5673E, PXIe-5820/5830/5831/5832/5840/5841

**Related Topics**

Events

Syntax for Terminal Names
# Timer

# **NIRFSG\_ATTR\_TIMER\_EVENT\_INTERVAL**

|**Numeric Value**|**Data<br>type**|**Access**|**Coercion**|**High Level Functions**|
| :- | :- | :- | :- | :- |
|1150100|ViReal64|R/W|None|None|
## **Description**
Specifies the time before the timer emits an event after the task is started and specifies the time interval between Timer events after the first event.

|![Note](Aspose.Words.f64c409b-e43e-449e-924e-6094cc6b89d4.001.png)|**Note**  For the PXIe-5820/5840/5841, this attribute must be set for the timer to start. If you do not set this attribute, the timer is disabled.|
| :- | :- |
**Units**: seconds (s)

**Default Value:** 0

**Supported Devices:** PXIe-5644/5645/5646, PXI/PXIe-5650/5651/5652, PXIe-5654/5654 with PXIe-5696, PXIe-5673E, PXIe-5820/5830/5831/5832/5840/5841

**Related Topics**

Events

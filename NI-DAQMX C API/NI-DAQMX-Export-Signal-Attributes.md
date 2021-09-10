# Export Signal Attributes

See [how to get and set attributes](https://github.com/ni/grpc-device/wiki/NI-DAQMX-Getting-And-Setting-Attributes).

  - [**Clocks**](#clocks)
    - [**AI Convert Clock**](#ai_convert_clock)
      - [**DAQmx\_Exported\_AIConvClk\_OutputTerm**](#DAQmx_Exported_AIConvClk_OutputTerm)
      - [**Pulse**](#ai_convert_clock_pulse)
        - [**DAQmx\_Exported\_AIConvClk\_Pulse\_Polarity**](#DAQmx_Exported_AIConvClk_Pulse_Polarity)
    - [**10mhz Reference Clock**](#10mhz_reference_clock)
      - [**DAQmx\_Exported\_10MHzRefClk\_OutputTerm**](#DAQmx_Exported_10MHzRefClk_OutputTerm)
    - [**20mhz Timebase**](#20mhz_timebase)
      - [**DAQmx\_Exported\_20MHzTimebase\_OutputTerm**](#DAQmx_Exported_20MHzTimebase_OutputTerm)
    - [**Sample Clock**](#sample_clock)
      - [**DAQmx\_Exported\_SampClk\_OutputBehavior**](#DAQmx_Exported_SampClk_OutputBehavior)
      - [**DAQmx\_Exported\_SampClk\_OutputTerm**](#DAQmx_Exported_SampClk_OutputTerm)
      - [**DAQmx\_Exported\_SampClk\_DelayOffset**](#DAQmx_Exported_SampClk_DelayOffset)
      - [**Pulse**](#sample_clock_pulse)
        - [**DAQmx\_Exported\_SampClk\_Pulse\_Polarity**](#DAQmx_Exported_SampClk_Pulse_Polarity)
    - [**Sample Clock Timebase**](#sample_clock_timebase)
      - [**DAQmx\_Exported\_SampClkTimebase\_OutputTerm**](#DAQmx_Exported_SampClkTimebase_OutputTerm)
    - [**Divided Sample Clock Timebase**](#divided_sample_clock_timebase)
      - [**DAQmx\_Exported\_DividedSampClkTimebase\_OutputTerm**](#DAQmx_Exported_DividedSampClkTimebase_OutputTerm)
  - [**Triggers**](#triggers)
    - [**Advance Trigger**](#advance_trigger)
      - [**DAQmx\_Exported\_AdvTrig\_OutputTerm**](#DAQmx_Exported_AdvTrig_OutputTerm)
      - [**Pulse**](#advance_trigger_pulse)
        - [**DAQmx\_Exported\_AdvTrig\_Pulse\_Polarity**](#DAQmx_Exported_AdvTrig_Pulse_Polarity)
        - [**DAQmx\_Exported\_AdvTrig\_Pulse\_WidthUnits**](#DAQmx_Exported_AdvTrig_Pulse_WidthUnits)
        - [**DAQmx\_Exported\_AdvTrig\_Pulse\_Width**](#DAQmx_Exported_AdvTrig_Pulse_Width)
    - [**Pause Trigger**](#pause_trigger)
      - [**DAQmx\_Exported\_PauseTrig\_OutputTerm**](#DAQmx_Exported_PauseTrig_OutputTerm)
      - [**Level**](#pause_trigger_level)
        - [**DAQmx\_Exported\_PauseTrig\_Lvl\_ActiveLvl**](#DAQmx_Exported_PauseTrig_Lvl_ActiveLvl)
    - [**Reference Trigger**](#reference_trigger)
      - [**DAQmx\_Exported\_RefTrig\_OutputTerm**](#DAQmx_Exported_RefTrig_OutputTerm)
      - [**Pulse**](#reference_trigger_pulse)
        - [**DAQmx\_Exported\_RefTrig\_Pulse\_Polarity**](#DAQmx_Exported_RefTrig_Pulse_Polarity)
    - [**Start Trigger**](#start_trigger)
      - [**DAQmx\_Exported\_StartTrig\_OutputTerm**](#DAQmx_Exported_StartTrig_OutputTerm)
      - [**Pulse**](#start_trigger_pulse)
        - [**DAQmx\_Exported\_StartTrig\_Pulse\_Polarity**](#DAQmx_Exported_StartTrig_Pulse_Polarity)
  - [**Events**](#events)
    - [**Advance Complete Event**](#advance_complete_event)
      - [**DAQmx\_Exported\_AdvCmpltEvent\_OutputTerm**](#DAQmx_Exported_AdvCmpltEvent_OutputTerm)
      - [**DAQmx\_Exported\_AdvCmpltEvent\_Delay**](#DAQmx_Exported_AdvCmpltEvent_Delay)
      - [**Pulse**](#advance_complete_pulse)
        - [**DAQmx\_Exported\_AdvCmpltEvent\_Pulse\_Polarity**](#DAQmx_Exported_AdvCmpltEvent_Pulse_Polarity)
        - [**DAQmx\_Exported\_AdvCmpltEvent\_Pulse\_Width**](#DAQmx_Exported_AdvCmpltEvent_Pulse_Width)
    - [**AI Hold Complete Event**](#ai_hold_complete_event)
      - [**DAQmx\_Exported\_AIHoldCmpltEvent\_OutputTerm**](#DAQmx_Exported_AIHoldCmpltEvent_OutputTerm)
      - [**Pulse**](#ai_hold_complete_pulse)
        - [**DAQmx\_Exported\_AIHoldCmpltEvent\_PulsePolarity**](#DAQmx_Exported_AIHoldCmpltEvent_PulsePolarity)
    - [**Change Detection Event**](#change_detection_event)
      - [**DAQmx\_Exported\_ChangeDetectEvent\_OutputTerm**](#DAQmx_Exported_ChangeDetectEvent_OutputTerm)
      - [**Pulse**](#change_detection_pulse)
        - [**DAQmx\_Exported\_ChangeDetectEvent\_Pulse\_Polarity**](#DAQmx_Exported_ChangeDetectEvent_Pulse_Polarity)
    - [**Counter Output Event**](#counter_output_event)
      - [**DAQmx\_Exported\_CtrOutEvent\_OutputTerm**](#DAQmx_Exported_CtrOutEvent_OutputTerm)
      - [**DAQmx\_Exported\_CtrOutEvent\_OutputBehavior**](#DAQmx_Exported_CtrOutEvent_OutputBehavior)
      - [**Pulse**](#counter_output_pulse)
        - [**DAQmx\_Exported\_CtrOutEvent\_Pulse\_Polarity**](#DAQmx_Exported_CtrOutEvent_Pulse_Polarity)
      - [**Toggle**](#toggle)
        - [**DAQmx\_Exported\_CtrOutEvent\_Toggle\_IdleState**](#DAQmx_Exported_CtrOutEvent_Toggle_IdleState)
    - [**Handshake Event**](#handshake_event)
      - [**DAQmx\_Exported\_HshkEvent\_OutputTerm**](#DAQmx_Exported_HshkEvent_OutputTerm)
      - [**DAQmx\_Exported\_HshkEvent\_OutputBehavior**](#DAQmx_Exported_HshkEvent_OutputBehavior)
      - [**DAQmx\_Exported\_HshkEvent\_Delay**](#DAQmx_Exported_HshkEvent_Delay)
      - [**Interlocked**](#interlocked)
        - [**DAQmx\_Exported\_HshkEvent\_Interlocked\_AssertedLvl**](#DAQmx_Exported_HshkEvent_Interlocked_AssertedLvl)
        - [**DAQmx\_Exported\_HshkEvent\_Interlocked\_AssertOnStart**](#DAQmx_Exported_HshkEvent_Interlocked_AssertOnStart)
        - [**DAQmx\_Exported\_HshkEvent\_Interlocked\_DeassertDelay**](#DAQmx_Exported_HshkEvent_Interlocked_DeassertDelay)
      - [**Pulse**](#handshake_event_pulse)
        - [**DAQmx\_Exported\_HshkEvent\_Pulse\_Polarity**](#DAQmx_Exported_HshkEvent_Pulse_Polarity)
        - [**DAQmx\_Exported\_HshkEvent\_Pulse\_Width**](#DAQmx_Exported_HshkEvent_Pulse_Width)
    - [**Ready For Transfer Event**](#ready_for_transfer_event)
      - [**DAQmx\_Exported\_RdyForXferEvent\_OutputTerm**](#DAQmx_Exported_RdyForXferEvent_OutputTerm)
      - [**Level**](#ready_for_transfer_level)
        - [**DAQmx\_Exported\_RdyForXferEvent\_Lvl\_ActiveLvl**](#DAQmx_Exported_RdyForXferEvent_Lvl_ActiveLvl)
      - [**DAQmx\_Exported\_RdyForXferEvent\_DeassertCond**](#DAQmx_Exported_RdyForXferEvent_DeassertCond)
      - [**DAQmx\_Exported\_RdyForXferEvent\_DeassertCondCustomThreshold**](#DAQmx_Exported_RdyForXferEvent_DeassertCondCustomThreshold)
    - [**Data Active Event**](#data_active_event)
      - [**DAQmx\_Exported\_DataActiveEvent\_OutputTerm**](#DAQmx_Exported_DataActiveEvent_OutputTerm)
      - [**Level**](#data_active_level)
        - [**DAQmx\_Exported\_DataActiveEvent\_Lvl\_ActiveLvl**](#DAQmx_Exported_DataActiveEvent_Lvl_ActiveLvl)
    - [**Ready For Start Event**](#ready_for_start_event)
      - [**DAQmx\_Exported\_RdyForStartEvent\_OutputTerm**](#DAQmx_Exported_RdyForStartEvent_OutputTerm)
      - [**Level**](#ready_for_start_level)
        - [**DAQmx\_Exported\_RdyForStartEvent\_Lvl\_ActiveLvl**](#DAQmx_Exported_RdyForStartEvent_Lvl_ActiveLvl)
    - [**Synchronization Pulse Event**](#synchronization_pulse_event)
      - [**DAQmx\_Exported\_SyncPulseEvent\_OutputTerm**](#DAQmx_Exported_SyncPulseEvent_OutputTerm)
    - [**Watchdog Timer Expired Event**](#watchdog_timer_expired_event)
      - [**DAQmx\_Exported\_WatchdogExpiredEvent\_OutputTerm**](#DAQmx_Exported_WatchdogExpiredEvent_OutputTerm)
# Clocks

# AI Convert Clock

# **DAQmx\_Exported\_AIConvClk\_OutputTerm**

|**Data Type**:|char\*|
| :- | :- |
|**Description**:|Specifies the terminal to which to route the AI Convert Clock.|

You can get/set/reset this attribute using: 
`  `DAQmxGetExportedSignalAttribute
`  `DAQmxSetExportedSignalAttribute
`  `DAQmxResetExportedSignalAttribute
# AI Convert Clock Pulse

# **DAQmx\_Exported\_AIConvClk\_Pulse\_Polarity**

|**Data Type**:|int32|
| :- | :- |
|**Description**:|Indicates the polarity of the exported AI Convert Clock. The polarity is fixed and independent of the active edge of the source of the AI Convert Clock.|
|**Restrictions**:|Not Settable|

**Valid values**

|DAQmx\_Val\_ActiveHigh|10095|High state is the active state.|
| :- | :- | :- |
|DAQmx\_Val\_ActiveLow|10096|Low state is the active state.|

You can get this attribute using: 
`  `DAQmxGetExportedSignalAttribute
# 10mhz Reference Clock

# **DAQmx\_Exported\_10MHzRefClk\_OutputTerm**

|**Data Type**:|char\*|
| :- | :- |
|**Description**:|Specifies the terminal to which to route the 10MHz Clock.|

You can get/set/reset this attribute using: 
`  `DAQmxGetExportedSignalAttribute
`  `DAQmxSetExportedSignalAttribute
`  `DAQmxResetExportedSignalAttribute
# 20mhz Timebase

# **DAQmx\_Exported\_20MHzTimebase\_OutputTerm**

|**Data Type**:|char\*|
| :- | :- |
|**Description**:|Specifies the terminal to which to route the 20MHz Timebase.|

You can get/set/reset this attribute using: 
`  `DAQmxGetExportedSignalAttribute
`  `DAQmxSetExportedSignalAttribute
`  `DAQmxResetExportedSignalAttribute
# Sample Clock

# **DAQmx\_Exported\_SampClk\_OutputBehavior**

|**Data Type**:|int32|
| :- | :- |
|**Description**:|Specifies whether the exported Sample Clock issues a pulse at the beginning of a sample or changes to a high state for the duration of the sample.|

**Valid values**

|DAQmx\_Val\_Pulse|10265|The exported Sample Clock pulses at the beginning of each sample.|
| :- | :- | :- |
|DAQmx\_Val\_Lvl|10210|The exported Sample Clock goes high at the beginning of the sample and goes low when the last AI Convert begins.|

You can get/set/reset this attribute using: 
`  `DAQmxGetExportedSignalAttribute
`  `DAQmxSetExportedSignalAttribute
`  `DAQmxResetExportedSignalAttribute
# **DAQmx\_Exported\_SampClk\_OutputTerm**

|**Data Type**:|char\*|
| :- | :- |
|**Description**:|Specifies the terminal to which to route the Sample Clock.|

You can get/set/reset this attribute using: 
`  `DAQmxGetExportedSignalAttribute
`  `DAQmxSetExportedSignalAttribute
`  `DAQmxResetExportedSignalAttribute
# **DAQmx\_Exported\_SampClk\_DelayOffset**

|**Data Type**:|float64|
| :- | :- |
|**Description**:|Specifies in seconds the amount of time to offset the exported Sample clock. Refer to timing diagrams for generation applications in the device documentation for more information about this value.|

You can get/set/reset this attribute using: 
`  `DAQmxGetExportedSignalAttribute
`  `DAQmxSetExportedSignalAttribute
`  `DAQmxResetExportedSignalAttribute
# Sample Clock Pulse

# **DAQmx\_Exported\_SampClk\_Pulse\_Polarity**

|**Data Type**:|int32|
| :- | :- |
|**Description**:|Specifies the polarity of the exported Sample Clock if [DAQmx_Exported_SampClk_OutputBehavior](#chmtopic695) is DAQmx\_Val\_Pulse.|

**Valid values**

|DAQmx\_Val\_ActiveHigh|10095|High state is the active state.|
| :- | :- | :- |
|DAQmx\_Val\_ActiveLow|10096|Low state is the active state.|

You can get/set/reset this attribute using: 
`  `DAQmxGetExportedSignalAttribute
`  `DAQmxSetExportedSignalAttribute
`  `DAQmxResetExportedSignalAttribute
# Sample Clock Timebase

# **DAQmx\_Exported\_SampClkTimebase\_OutputTerm**

|**Data Type**:|char\*|
| :- | :- |
|**Description**:|Specifies the terminal to which to route the Sample Clock Timebase.|

You can get/set/reset this attribute using: 
`  `DAQmxGetExportedSignalAttribute
`  `DAQmxSetExportedSignalAttribute
`  `DAQmxResetExportedSignalAttribute
# Divided Sample Clock Timebase

# **DAQmx\_Exported\_DividedSampClkTimebase\_OutputTerm**

|**Data Type**:|char\*|
| :- | :- |
|**Description**:|Specifies the terminal to which to route the Divided Sample Clock Timebase.|

You can get/set/reset this attribute using: 
`  `DAQmxGetExportedSignalAttribute
`  `DAQmxSetExportedSignalAttribute
`  `DAQmxResetExportedSignalAttribute
# Triggers

# Advance Trigger

# **DAQmx\_Exported\_AdvTrig\_OutputTerm**

|**Data Type**:|char\*|
| :- | :- |
|**Description**:|Specifies the terminal to which to route the Advance Trigger.|

You can get/set/reset this attribute using: 
`  `DAQmxGetExportedSignalAttribute
`  `DAQmxSetExportedSignalAttribute
`  `DAQmxResetExportedSignalAttribute
# Advance Trigger Pulse

# **DAQmx\_Exported\_AdvTrig\_Pulse\_Polarity**

|**Data Type**:|int32|
| :- | :- |
|**Description**:|Indicates the polarity of the exported Advance Trigger.|
|**Restrictions**:|Not Settable|

**Valid values**

|DAQmx\_Val\_ActiveHigh|10095|High state is the active state.|
| :- | :- | :- |
|DAQmx\_Val\_ActiveLow|10096|Low state is the active state.|

You can get this attribute using: 
`  `DAQmxGetExportedSignalAttribute
# **DAQmx\_Exported\_AdvTrig\_Pulse\_WidthUnits**

|**Data Type**:|int32|
| :- | :- |
|**Description**:|Specifies the units of [DAQmx_Exported_AdvTrig_Pulse_Width](#chmtopic704).|

**Valid values**

|DAQmx\_Val\_Seconds|10364|Seconds.|
| :- | :- | :- |

You can get/set/reset this attribute using: 
`  `DAQmxGetExportedSignalAttribute
`  `DAQmxSetExportedSignalAttribute
`  `DAQmxResetExportedSignalAttribute
# **DAQmx\_Exported\_AdvTrig\_Pulse\_Width**

|**Data Type**:|float64|
| :- | :- |
|**Description**:|Specifies the width of an exported Advance Trigger pulse. Specify this value in the units you specify with [DAQmx_Exported_AdvTrig_Pulse_WidthUnits](#chmtopic703).|

You can get/set/reset this attribute using: 
`  `DAQmxGetExportedSignalAttribute
`  `DAQmxSetExportedSignalAttribute
`  `DAQmxResetExportedSignalAttribute
# Pause Trigger

# **DAQmx\_Exported\_PauseTrig\_OutputTerm**

|**Data Type**:|char\*|
| :- | :- |
|**Description**:|Specifies the terminal to which to route the Pause Trigger.|

You can get/set/reset this attribute using: 
`  `DAQmxGetExportedSignalAttribute
`  `DAQmxSetExportedSignalAttribute
`  `DAQmxResetExportedSignalAttribute
# Pause Trigger Level

# **DAQmx\_Exported\_PauseTrig\_Lvl\_ActiveLvl**

|**Data Type**:|int32|
| :- | :- |
|**Description**:|Specifies the active level of the exported Pause Trigger.|

**Valid values**

|DAQmx\_Val\_ActiveHigh|10095|High state is the active state.|
| :- | :- | :- |
|DAQmx\_Val\_ActiveLow|10096|Low state is the active state.|

You can get/set/reset this attribute using: 
`  `DAQmxGetExportedSignalAttribute
`  `DAQmxSetExportedSignalAttribute
`  `DAQmxResetExportedSignalAttribute
# Reference Trigger

# **DAQmx\_Exported\_RefTrig\_OutputTerm**

|**Data Type**:|char\*|
| :- | :- |
|**Description**:|Specifies the terminal to which to route the Reference Trigger.|

You can get/set/reset this attribute using: 
`  `DAQmxGetExportedSignalAttribute
`  `DAQmxSetExportedSignalAttribute
`  `DAQmxResetExportedSignalAttribute
# Reference Trigger Pulse

# **DAQmx\_Exported\_RefTrig\_Pulse\_Polarity**

|**Data Type**:|int32|
| :- | :- |
|**Description**:|Specifies the polarity of the exported Reference Trigger.|

**Valid values**

|DAQmx\_Val\_ActiveHigh|10095|High state is the active state.|
| :- | :- | :- |
|DAQmx\_Val\_ActiveLow|10096|Low state is the active state.|

You can get/set/reset this attribute using: 
`  `DAQmxGetExportedSignalAttribute
`  `DAQmxSetExportedSignalAttribute
`  `DAQmxResetExportedSignalAttribute
# Start Trigger

# **DAQmx\_Exported\_StartTrig\_OutputTerm**

|**Data Type**:|char\*|
| :- | :- |
|**Description**:|Specifies the terminal to which to route the Start Trigger.|

You can get/set/reset this attribute using: 
`  `DAQmxGetExportedSignalAttribute
`  `DAQmxSetExportedSignalAttribute
`  `DAQmxResetExportedSignalAttribute
# Start Trigger Pulse

# **DAQmx\_Exported\_StartTrig\_Pulse\_Polarity**

|**Data Type**:|int32|
| :- | :- |
|**Description**:|Specifies the polarity of the exported Start Trigger.|

**Valid values**

|DAQmx\_Val\_ActiveHigh|10095|High state is the active state.|
| :- | :- | :- |
|DAQmx\_Val\_ActiveLow|10096|Low state is the active state.|

You can get/set/reset this attribute using: 
`  `DAQmxGetExportedSignalAttribute
`  `DAQmxSetExportedSignalAttribute
`  `DAQmxResetExportedSignalAttribute
# Events

# Advance Complete Event

# **DAQmx\_Exported\_AdvCmpltEvent\_OutputTerm**

|**Data Type**:|char\*|
| :- | :- |
|**Description**:|Specifies the terminal to which to route the Advance Complete Event.|

You can get/set/reset this attribute using: 
`  `DAQmxGetExportedSignalAttribute
`  `DAQmxSetExportedSignalAttribute
`  `DAQmxResetExportedSignalAttribute
# **DAQmx\_Exported\_AdvCmpltEvent\_Delay**

|**Data Type**:|float64|
| :- | :- |
|**Description**:|Specifies the output signal delay in periods of the sample clock.|

You can get/set/reset this attribute using: 
`  `DAQmxGetExportedSignalAttribute
`  `DAQmxSetExportedSignalAttribute
`  `DAQmxResetExportedSignalAttribute
# Advance Complete Pulse

# **DAQmx\_Exported\_AdvCmpltEvent\_Pulse\_Polarity**

|**Data Type**:|int32|
| :- | :- |
|**Description**:|Specifies the polarity of the exported Advance Complete Event.|

**Valid values**

|DAQmx\_Val\_ActiveHigh|10095|High state is the active state.|
| :- | :- | :- |
|DAQmx\_Val\_ActiveLow|10096|Low state is the active state.|

You can get/set/reset this attribute using: 
`  `DAQmxGetExportedSignalAttribute
`  `DAQmxSetExportedSignalAttribute
`  `DAQmxResetExportedSignalAttribute
# **DAQmx\_Exported\_AdvCmpltEvent\_Pulse\_Width**

|**Data Type**:|float64|
| :- | :- |
|**Description**:|Specifies the width of the exported Advance Complete Event pulse.|

You can get/set/reset this attribute using: 
`  `DAQmxGetExportedSignalAttribute
`  `DAQmxSetExportedSignalAttribute
`  `DAQmxResetExportedSignalAttribute
# AI Hold Complete Event

# **DAQmx\_Exported\_AIHoldCmpltEvent\_OutputTerm**

|**Data Type**:|char\*|
| :- | :- |
|**Description**:|Specifies the terminal to which to route the AI Hold Complete Event.|

You can get/set/reset this attribute using: 
`  `DAQmxGetExportedSignalAttribute
`  `DAQmxSetExportedSignalAttribute
`  `DAQmxResetExportedSignalAttribute
# AI Hold Complete Pulse

# **DAQmx\_Exported\_AIHoldCmpltEvent\_PulsePolarity**

|**Data Type**:|int32|
| :- | :- |
|**Description**:|Specifies the polarity of an exported AI Hold Complete Event pulse.|

**Valid values**

|DAQmx\_Val\_ActiveHigh|10095|High state is the active state.|
| :- | :- | :- |
|DAQmx\_Val\_ActiveLow|10096|Low state is the active state.|

You can get/set/reset this attribute using: 
`  `DAQmxGetExportedSignalAttribute
`  `DAQmxSetExportedSignalAttribute
`  `DAQmxResetExportedSignalAttribute
# Change Detection Event

# **DAQmx\_Exported\_ChangeDetectEvent\_OutputTerm**

|**Data Type**:|char\*|
| :- | :- |
|**Description**:|Specifies the terminal to which to route the Change Detection Event.|

You can get/set/reset this attribute using: 
`  `DAQmxGetExportedSignalAttribute
`  `DAQmxSetExportedSignalAttribute
`  `DAQmxResetExportedSignalAttribute
# Change Detection Pulse

# **DAQmx\_Exported\_ChangeDetectEvent\_Pulse\_Polarity**

|**Data Type**:|int32|
| :- | :- |
|**Description**:|Specifies the polarity of an exported Change Detection Event pulse.|

**Valid values**

|DAQmx\_Val\_ActiveHigh|10095|High state is the active state.|
| :- | :- | :- |
|DAQmx\_Val\_ActiveLow|10096|Low state is the active state.|

You can get/set/reset this attribute using: 
`  `DAQmxGetExportedSignalAttribute
`  `DAQmxSetExportedSignalAttribute
`  `DAQmxResetExportedSignalAttribute
# Counter Output Event

# **DAQmx\_Exported\_CtrOutEvent\_OutputTerm**

|**Data Type**:|char\*|
| :- | :- |
|**Description**:|Specifies the terminal to which to route the Counter Output Event.|

You can get/set/reset this attribute using: 
`  `DAQmxGetExportedSignalAttribute
`  `DAQmxSetExportedSignalAttribute
`  `DAQmxResetExportedSignalAttribute
# **DAQmx\_Exported\_CtrOutEvent\_OutputBehavior**

|**Data Type**:|int32|
| :- | :- |
|**Description**:|Specifies whether the exported Counter Output Event pulses or changes from one state to the other when the counter reaches terminal count.|

**Valid values**

|DAQmx\_Val\_Pulse|10265|Send a pulse to the terminal.|
| :- | :- | :- |
|DAQmx\_Val\_Toggle|10307|Toggle the state of the terminal from low to high or from high to low.|

You can get/set/reset this attribute using: 
`  `DAQmxGetExportedSignalAttribute
`  `DAQmxSetExportedSignalAttribute
`  `DAQmxResetExportedSignalAttribute
# Counter Output Pulse

# **DAQmx\_Exported\_CtrOutEvent\_Pulse\_Polarity**

|**Data Type**:|int32|
| :- | :- |
|**Description**:|Specifies the polarity of the pulses at the output terminal of the counter when [DAQmx_Exported_CtrOutEvent_OutputBehavior](#chmtopic720) is DAQmx\_Val\_Pulse. NI-DAQmx ignores this property if [DAQmx_Exported_CtrOutEvent_OutputBehavior](#chmtopic720) is DAQmx\_Val\_Toggle.|

**Valid values**

|DAQmx\_Val\_ActiveHigh|10095|High state is the active state.|
| :- | :- | :- |
|DAQmx\_Val\_ActiveLow|10096|Low state is the active state.|

You can get/set/reset this attribute using: 
`  `DAQmxGetExportedSignalAttribute
`  `DAQmxSetExportedSignalAttribute
`  `DAQmxResetExportedSignalAttribute
# Toggle

# **DAQmx\_Exported\_CtrOutEvent\_Toggle\_IdleState**

|**Data Type**:|int32|
| :- | :- |
|**Description**:|Specifies the initial state of the output terminal of the counter when [DAQmx_Exported_CtrOutEvent_OutputBehavior](#chmtopic720) is DAQmx\_Val\_Toggle. The terminal enters this state when NI-DAQmx commits the task.|

**Valid values**

|DAQmx\_Val\_High|10192|High state.|
| :- | :- | :- |
|DAQmx\_Val\_Low|10214|Low state.|

You can get/set/reset this attribute using: 
`  `DAQmxGetExportedSignalAttribute
`  `DAQmxSetExportedSignalAttribute
`  `DAQmxResetExportedSignalAttribute
# Handshake Event

# **DAQmx\_Exported\_HshkEvent\_OutputTerm**

|**Data Type**:|char\*|
| :- | :- |
|**Description**:|Specifies the terminal to which to route the Handshake Event.|

You can get/set/reset this attribute using: 
`  `DAQmxGetExportedSignalAttribute
`  `DAQmxSetExportedSignalAttribute
`  `DAQmxResetExportedSignalAttribute
# **DAQmx\_Exported\_HshkEvent\_OutputBehavior**

|**Data Type**:|int32|
| :- | :- |
|**Description**:|Specifies the output behavior of the Handshake Event.|

**Valid values**

|DAQmx\_Val\_Interlocked|12549|Handshake Event deasserts after the Handshake Trigger asserts, plus the amount of time specified with [DAQmx_Exported_HshkEvent_Interlocked_DeassertDelay](#chmtopic728).|
| :- | :- | :- |
|DAQmx\_Val\_Pulse|10265|Handshake Event pulses with the pulse width specified in [DAQmx_Exported_HshkEvent_Pulse_Width](#chmtopic730).|

You can get/set/reset this attribute using: 
`  `DAQmxGetExportedSignalAttribute
`  `DAQmxSetExportedSignalAttribute
`  `DAQmxResetExportedSignalAttribute
# **DAQmx\_Exported\_HshkEvent\_Delay**

|**Data Type**:|float64|
| :- | :- |
|**Description**:|Specifies the number of seconds to delay after the Handshake Trigger deasserts before asserting the Handshake Event.|

You can get/set/reset this attribute using: 
`  `DAQmxGetExportedSignalAttribute
`  `DAQmxSetExportedSignalAttribute
`  `DAQmxResetExportedSignalAttribute
# Interlocked

# **DAQmx\_Exported\_HshkEvent\_Interlocked\_AssertedLvl**

|**Data Type**:|int32|
| :- | :- |
|**Description**:|Specifies the asserted level of the exported Handshake Event if [DAQmx_Exported_HshkEvent_OutputBehavior](#chmtopic724) is DAQmx\_Val\_Interlocked.|

**Valid values**

|DAQmx\_Val\_High|10192|High state.|
| :- | :- | :- |
|DAQmx\_Val\_Low|10214|Low state.|

You can get/set/reset this attribute using: 
`  `DAQmxGetExportedSignalAttribute
`  `DAQmxSetExportedSignalAttribute
`  `DAQmxResetExportedSignalAttribute
# **DAQmx\_Exported\_HshkEvent\_Interlocked\_AssertOnStart**

|**Data Type**:|bool32|
| :- | :- |
|**Description**:|Specifies to assert the Handshake Event when the task starts if [DAQmx_Exported_HshkEvent_OutputBehavior](#chmtopic724) is DAQmx\_Val\_Interlocked.|

You can get/set/reset this attribute using: 
`  `DAQmxGetExportedSignalAttribute
`  `DAQmxSetExportedSignalAttribute
`  `DAQmxResetExportedSignalAttribute
# **DAQmx\_Exported\_HshkEvent\_Interlocked\_DeassertDelay**

|**Data Type**:|float64|
| :- | :- |
|**Description**:|Specifies in seconds the amount of time to wait after the Handshake Trigger asserts before deasserting the Handshake Event if [DAQmx_Exported_HshkEvent_OutputBehavior](#chmtopic724) is DAQmx\_Val\_Interlocked.|

You can get/set/reset this attribute using: 
`  `DAQmxGetExportedSignalAttribute
`  `DAQmxSetExportedSignalAttribute
`  `DAQmxResetExportedSignalAttribute
# Handshake Event Pulse

# **DAQmx\_Exported\_HshkEvent\_Pulse\_Polarity**

|**Data Type**:|int32|
| :- | :- |
|**Description**:|Specifies the polarity of the exported Handshake Event if [DAQmx_Exported_HshkEvent_OutputBehavior](#chmtopic724) is DAQmx\_Val\_Pulse.|

**Valid values**

|DAQmx\_Val\_ActiveHigh|10095|High state is the active state.|
| :- | :- | :- |
|DAQmx\_Val\_ActiveLow|10096|Low state is the active state.|

You can get/set/reset this attribute using: 
`  `DAQmxGetExportedSignalAttribute
`  `DAQmxSetExportedSignalAttribute
`  `DAQmxResetExportedSignalAttribute
# **DAQmx\_Exported\_HshkEvent\_Pulse\_Width**

|**Data Type**:|float64|
| :- | :- |
|**Description**:|Specifies in seconds the pulse width of the exported Handshake Event if [DAQmx_Exported_HshkEvent_OutputBehavior](#chmtopic724) is DAQmx\_Val\_Pulse.|

You can get/set/reset this attribute using: 
`  `DAQmxGetExportedSignalAttribute
`  `DAQmxSetExportedSignalAttribute
`  `DAQmxResetExportedSignalAttribute
# Ready For Transfer Event

# **DAQmx\_Exported\_RdyForXferEvent\_OutputTerm**

|**Data Type**:|char\*|
| :- | :- |
|**Description**:|Specifies the terminal to which to route the Ready for Transfer Event.|

You can get/set/reset this attribute using: 
`  `DAQmxGetExportedSignalAttribute
`  `DAQmxSetExportedSignalAttribute
`  `DAQmxResetExportedSignalAttribute
# Ready For Transfer Level

# **DAQmx\_Exported\_RdyForXferEvent\_Lvl\_ActiveLvl**

|**Data Type**:|int32|
| :- | :- |
|**Description**:|Specifies the active level of the exported Ready for Transfer Event.|

**Valid values**

|DAQmx\_Val\_ActiveHigh|10095|High state is the active state.|
| :- | :- | :- |
|DAQmx\_Val\_ActiveLow|10096|Low state is the active state.|

You can get/set/reset this attribute using: 
`  `DAQmxGetExportedSignalAttribute
`  `DAQmxSetExportedSignalAttribute
`  `DAQmxResetExportedSignalAttribute
# **DAQmx\_Exported\_RdyForXferEvent\_DeassertCond**

|**Data Type**:|int32|
| :- | :- |
|**Description**:|Specifies when the ready for transfer event deasserts.|

**Valid values**

|DAQmx\_Val\_OnbrdMemMoreThanHalfFull|10237|Deassert the signal when more than half of the onboard memory of the device fills.|
| :- | :- | :- |
|DAQmx\_Val\_OnbrdMemFull|10236|Deassert the signal when the onboard memory fills.|
|DAQmx\_Val\_OnbrdMemCustomThreshold|12577|Deassert the signal when the amount of space available in the onboard memory is below the value specified with [DAQmx_Exported_RdyForXferEvent_DeassertCondCustomThreshold](#chmtopic734).|

You can get/set/reset this attribute using: 
`  `DAQmxGetExportedSignalAttribute
`  `DAQmxSetExportedSignalAttribute
`  `DAQmxResetExportedSignalAttribute
# **DAQmx\_Exported\_RdyForXferEvent\_DeassertCondCustomThreshold**

|**Data Type**:|uInt32|
| :- | :- |
|**Description**:|Specifies in samples the threshold below which the Ready for Transfer Event deasserts. This threshold is an amount of space available in the onboard memory of the device. [DAQmx_Exported_RdyForXferEvent_DeassertCond](#chmtopic733) must be DAQmx\_Val\_OnbrdMemCustomThreshold to use a custom threshold.|

You can get/set/reset this attribute using: 
`  `DAQmxGetExportedSignalAttribute
`  `DAQmxSetExportedSignalAttribute
`  `DAQmxResetExportedSignalAttribute
# Data Active Event

# **DAQmx\_Exported\_DataActiveEvent\_OutputTerm**

|**Data Type**:|char\*|
| :- | :- |
|**Description**:|Specifies the terminal to which to export the Data Active Event.|

You can get/set/reset this attribute using: 
`  `DAQmxGetExportedSignalAttribute
`  `DAQmxSetExportedSignalAttribute
`  `DAQmxResetExportedSignalAttribute
# Data Active Level

# **DAQmx\_Exported\_DataActiveEvent\_Lvl\_ActiveLvl**

|**Data Type**:|int32|
| :- | :- |
|**Description**:|Specifies the polarity of the exported Data Active Event.|

**Valid values**

|DAQmx\_Val\_ActiveHigh|10095|High state is the active state.|
| :- | :- | :- |
|DAQmx\_Val\_ActiveLow|10096|Low state is the active state.|

You can get/set/reset this attribute using: 
`  `DAQmxGetExportedSignalAttribute
`  `DAQmxSetExportedSignalAttribute
`  `DAQmxResetExportedSignalAttribute
# Ready For Start Event

# **DAQmx\_Exported\_RdyForStartEvent\_OutputTerm**

|**Data Type**:|char\*|
| :- | :- |
|**Description**:|Specifies the terminal to which to route the Ready for Start Event.|

You can get/set/reset this attribute using: 
`  `DAQmxGetExportedSignalAttribute
`  `DAQmxSetExportedSignalAttribute
`  `DAQmxResetExportedSignalAttribute
# Ready For Start Level

# **DAQmx\_Exported\_RdyForStartEvent\_Lvl\_ActiveLvl**

|**Data Type**:|int32|
| :- | :- |
|**Description**:|Specifies the polarity of the exported Ready for Start Event.|

**Valid values**

|DAQmx\_Val\_ActiveHigh|10095|High state is the active state.|
| :- | :- | :- |
|DAQmx\_Val\_ActiveLow|10096|Low state is the active state.|

You can get/set/reset this attribute using: 
`  `DAQmxGetExportedSignalAttribute
`  `DAQmxSetExportedSignalAttribute
`  `DAQmxResetExportedSignalAttribute
# Synchronization Pulse Event

# **DAQmx\_Exported\_SyncPulseEvent\_OutputTerm**

|**Data Type**:|char\*|
| :- | :- |
|**Description**:|Specifies the terminal to which to route the Synchronization Pulse Event.|

You can get/set/reset this attribute using: 
`  `DAQmxGetExportedSignalAttribute
`  `DAQmxSetExportedSignalAttribute
`  `DAQmxResetExportedSignalAttribute
# Watchdog Timer Expired Event

# **DAQmx\_Exported\_WatchdogExpiredEvent\_OutputTerm**

|**Data Type**:|char\*|
| :- | :- |
|**Description**:|Specifies the terminal to which to route the Watchdog Timer Expired Event.|

You can get/set/reset this attribute using: 
`  `DAQmxGetExportedSignalAttribute
`  `DAQmxSetExportedSignalAttribute
`  `DAQmxResetExportedSignalAttribute

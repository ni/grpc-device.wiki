# Timing Attributes

See [how to get and set attributes](https://github.com/ni/grpc-device/wiki/NI-DAQMX-Getting-And-Setting-Attributes).

  - [**Sample Quantity**](#sample_quantity)
    - [**DAQmx\_SampQuant\_SampMode**](#DAQmx_SampQuant_SampMode)
    - [**DAQmx\_SampQuant\_SampPerChan**](#DAQmx_SampQuant_SampPerChan)
  - [**DAQmx\_SampTimingType**](#DAQmx_SampTimingType)
  - [**Sample Clock**](#sample_clock)
    - [**DAQmx\_SampClk\_Rate**](#DAQmx_SampClk_Rate)
    - [**DAQmx\_SampClk\_MaxRate**](#DAQmx_SampClk_MaxRate)
    - [**DAQmx\_SampClk\_Src**](#DAQmx_SampClk_Src)
    - [**DAQmx\_SampClk\_ActiveEdge**](#DAQmx_SampClk_ActiveEdge)
    - [**DAQmx\_SampClk\_OverrunBehavior**](#DAQmx_SampClk_OverrunBehavior)
    - [**DAQmx\_SampClk\_UnderflowBehavior**](#DAQmx_SampClk_UnderflowBehavior)
    - [**DAQmx\_SampClk\_TimebaseDiv**](#DAQmx_SampClk_TimebaseDiv)
    - [**DAQmx\_SampClk\_Term**](#DAQmx_SampClk_Term)
    - [**Timebase**](#sample_clock_timebase)
      - [**DAQmx\_SampClk\_Timebase\_Rate**](#DAQmx_SampClk_Timebase_Rate)
      - [**DAQmx\_SampClk\_Timebase\_Src**](#DAQmx_SampClk_Timebase_Src)
      - [**DAQmx\_SampClk\_Timebase\_ActiveEdge**](#DAQmx_SampClk_Timebase_ActiveEdge)
      - [**DAQmx\_SampClk\_Timebase\_MasterTimebaseDiv**](#DAQmx_SampClk_Timebase_MasterTimebaseDiv)
      - [**DAQmx\_SampClkTimebase\_Term**](#DAQmx_SampClkTimebase_Term)
    - [**Digital Filter**](#sample_clock_digital_filter)
      - [**DAQmx\_SampClk\_DigFltr\_Enable**](#DAQmx_SampClk_DigFltr_Enable)
      - [**DAQmx\_SampClk\_DigFltr\_MinPulseWidth**](#DAQmx_SampClk_DigFltr_MinPulseWidth)
      - [**Timebase**](#sample_clock_digital_filter_timebase)
        - [**DAQmx\_SampClk\_DigFltr\_TimebaseSrc**](#DAQmx_SampClk_DigFltr_TimebaseSrc)
        - [**DAQmx\_SampClk\_DigFltr\_TimebaseRate**](#DAQmx_SampClk_DigFltr_TimebaseRate)
    - [**Digital Synchronization**](#sample_clock_digital_synchronization)
      - [**DAQmx\_SampClk\_DigSync\_Enable**](#DAQmx_SampClk_DigSync_Enable)
    - [**Write Waveform**](#write_waveform)
      - [**DAQmx\_SampClk\_WriteWfm\_UseInitialWfmDT**](#DAQmx_SampClk_WriteWfm_UseInitialWfmDT)
  - [**Handshake**](#handshake)
    - [**DAQmx\_Hshk\_DelayAfterXfer**](#DAQmx_Hshk_DelayAfterXfer)
    - [**DAQmx\_Hshk\_StartCond**](#DAQmx_Hshk_StartCond)
    - [**DAQmx\_Hshk\_SampleInputDataWhen**](#DAQmx_Hshk_SampleInputDataWhen)
  - [**Change Detection**](#change_detection)
    - [**Digital Input**](#digital_input)
      - [**DAQmx\_ChangeDetect\_DI\_RisingEdgePhysicalChans**](#DAQmx_ChangeDetect_DI_RisingEdgePhysicalChans)
      - [**DAQmx\_ChangeDetect\_DI\_FallingEdgePhysicalChans**](#DAQmx_ChangeDetect_DI_FallingEdgePhysicalChans)
      - [**DAQmx\_ChangeDetect\_DI\_Tristate**](#DAQmx_ChangeDetect_DI_Tristate)
  - [**On Demand**](#on_demand)
    - [**DAQmx\_OnDemand\_SimultaneousAOEnable**](#DAQmx_OnDemand_SimultaneousAOEnable)
  - [**Implicit**](#implicit)
    - [**DAQmx\_Implicit\_UnderflowBehavior**](#DAQmx_Implicit_UnderflowBehavior)
  - [**More**](#more)
    - [**AI Convert**](#ai_convert)
      - [**DAQmx\_AIConv\_Rate**](#DAQmx_AIConv_Rate)
      - [**DAQmx\_AIConv\_MaxRate**](#DAQmx_AIConv_MaxRate)
      - [**DAQmx\_AIConv\_Src**](#DAQmx_AIConv_Src)
      - [**DAQmx\_AIConv\_ActiveEdge**](#DAQmx_AIConv_ActiveEdge)
      - [**DAQmx\_AIConv\_TimebaseDiv**](#DAQmx_AIConv_TimebaseDiv)
      - [**Timebase**](#ai_convert_timebase)
        - [**DAQmx\_AIConv\_Timebase\_Src**](#DAQmx_AIConv_Timebase_Src)
      - [**Delay From Sample Clock**](#delay_from_sample_clock)
        - [**DAQmx\_DelayFromSampClk\_DelayUnits**](#DAQmx_DelayFromSampClk_DelayUnits)
        - [**DAQmx\_DelayFromSampClk\_Delay**](#DAQmx_DelayFromSampClk_Delay)
      - [**Digital Filter**](#ai_convert_digital_filter)
        - [**DAQmx\_AIConv\_DigFltr\_Enable**](#DAQmx_AIConv_DigFltr_Enable)
        - [**DAQmx\_AIConv\_DigFltr\_MinPulseWidth**](#DAQmx_AIConv_DigFltr_MinPulseWidth)
        - [**Timebase**](#ai_convert_digital_filter_timebase)
          - [**DAQmx\_AIConv\_DigFltr\_TimebaseSrc**](#DAQmx_AIConv_DigFltr_TimebaseSrc)
          - [**DAQmx\_AIConv\_DigFltr\_TimebaseRate**](#DAQmx_AIConv_DigFltr_TimebaseRate)
      - [**Digital Synchronization**](#ai_convert_digital_synchronization)
        - [**DAQmx\_AIConv\_DigSync\_Enable**](#DAQmx_AIConv_DigSync_Enable)
    - [**Master Timebase**](#master_timebase)
      - [**DAQmx\_MasterTimebase\_Rate**](#DAQmx_MasterTimebase_Rate)
      - [**DAQmx\_MasterTimebase\_Src**](#DAQmx_MasterTimebase_Src)
    - [**Reference Clock**](#reference_clock)
      - [**DAQmx\_RefClk\_Rate**](#DAQmx_RefClk_Rate)
      - [**DAQmx\_RefClk\_Src**](#DAQmx_RefClk_Src)
    - [**Synchronization Pulse**](#synchronization_pulse)
      - [**DAQmx\_SyncPulse\_Type**](#DAQmx_SyncPulse_Type)
      - [**Digital Edge**](#digital_edge)
        - [**DAQmx\_SyncPulse\_Src**](#DAQmx_SyncPulse_Src)
      - [**Time**](#time)
        - [**DAQmx\_SyncPulse\_Time\_When**](#DAQmx_SyncPulse_Time_When)
        - [**DAQmx\_SyncPulse\_Time\_Timescale**](#DAQmx_SyncPulse_Time_Timescale)
      - [**DAQmx\_SyncPulse\_SyncTime**](#DAQmx_SyncPulse_SyncTime)
      - [**DAQmx\_SyncPulse\_MinDelayToStart**](#DAQmx_SyncPulse_MinDelayToStart)
      - [**DAQmx\_SyncPulse\_ResetTime**](#DAQmx_SyncPulse_ResetTime)
      - [**DAQmx\_SyncPulse\_ResetDelay**](#DAQmx_SyncPulse_ResetDelay)
      - [**DAQmx\_SyncPulse\_Term**](#DAQmx_SyncPulse_Term)
    - [**Synchronization Clock**](#synchronization_clock)
      - [**DAQmx\_SyncClk\_Interval**](#DAQmx_SyncClk_Interval)
  - [**Advanced**](#advanced)
    - [**DAQmx\_SampTimingEngine**](#DAQmx_SampTimingEngine)
    - [**First Sample Timestamp**](#first_sample_timestamp)
      - [**DAQmx\_FirstSampTimestamp\_Enable**](#DAQmx_FirstSampTimestamp_Enable)
      - [**DAQmx\_FirstSampTimestamp\_Timescale**](#DAQmx_FirstSampTimestamp_Timescale)
      - [**DAQmx\_FirstSampTimestamp\_Val**](#DAQmx_FirstSampTimestamp_Val)
    - [**First Sample Clock Time**](#first_sample_clock_time)
      - [**DAQmx\_FirstSampClk\_When**](#DAQmx_FirstSampClk_When)
      - [**DAQmx\_FirstSampClk\_Timescale**](#DAQmx_FirstSampClk_Timescale)
      - [**DAQmx\_FirstSampClk\_Offset**](#DAQmx_FirstSampClk_Offset)
# Sample Quantity

# **DAQmx\_SampQuant\_SampMode**

|**Data Type**:|int32|
| :- | :- |
|**Description**:|Specifies if a task acquires or generates a finite number of samples or if it continuously acquires or generates samples.|

**Valid values**

|DAQmx\_Val\_FiniteSamps|10178|Acquire or generate a finite number of samples.|
| :- | :- | :- |
|DAQmx\_Val\_ContSamps|10123|Acquire or generate samples until you stop the task.|
|DAQmx\_Val\_HWTimedSinglePoint|12522|Acquire or generate samples continuously using hardware timing without a buffer. Hardware timed single point sample mode is supported only for the sample clock and change detection timing types.|

You can get/set/reset this attribute using: 
`  `DAQmxGetTimingAttribute
`  `DAQmxSetTimingAttribute
`  `DAQmxResetTimingAttribute
# **DAQmx\_SampQuant\_SampPerChan**

|**Data Type**:|uInt64|
| :- | :- |
|**Description**:|Specifies the number of samples to acquire or generate for each channel if [DAQmx_SampQuant_SampMode](#chmtopic900) is DAQmx\_Val\_FiniteSamps. If [DAQmx_SampQuant_SampMode](#chmtopic900) is DAQmx\_Val\_ContSamps, NI-DAQmx uses this value to determine the buffer size.|

You can get/set/reset this attribute using: 
`  `DAQmxGetTimingAttribute
`  `DAQmxSetTimingAttribute
`  `DAQmxResetTimingAttribute
# **DAQmx\_SampTimingType**

|**Data Type**:|int32|
| :- | :- |
|**Description**:|Specifies the type of sample timing to use for the task.|

**Valid values**

|DAQmx\_Val\_SampClk|10388|Acquire or generate samples on the specified edge of the sample clock.|
| :- | :- | :- |
|DAQmx\_Val\_BurstHandshake|12548|Determine sample timing using burst handshaking between the device and a peripheral device.|
|DAQmx\_Val\_Handshake|10389|Determine sample timing by using digital handshaking between the device and a peripheral device.|
|DAQmx\_Val\_Implicit|10451|Configure only the duration of the task.|
|DAQmx\_Val\_OnDemand|10390|Acquire or generate a sample on each read or write operation. This timing type is also referred to as static or software-timed.|
|DAQmx\_Val\_ChangeDetection|12504|Acquire samples when a change occurs in the state of one or more digital input lines. The lines must be contained within a digital input channel.|
|DAQmx\_Val\_PipelinedSampClk|14668|Device acquires or generates samples on each sample clock edge, but does not respond to certain triggers until a few sample clock edges later. Pipelining allows higher data transfer rates at the cost of increased trigger response latency. Refer to the device documentation for information about which triggers pipelining affects. This timing type allows handshaking with some devices using the Pause trigger, the Ready for Transfer event, or the Data Active event. Refer to the device documentation for more information.|

You can get/set/reset this attribute using: 
`  `DAQmxGetTimingAttribute
`  `DAQmxSetTimingAttribute
`  `DAQmxResetTimingAttribute
# Sample Clock

# **DAQmx\_SampClk\_Rate**

|**Data Type**:|float64|
| :- | :- |
|**Description**:|Specifies the sampling rate in samples per channel per second. If you use an external source for the Sample Clock, set this input to the maximum expected rate of that clock.|

You can get/set/reset this attribute using: 
`  `DAQmxGetTimingAttribute
`  `DAQmxSetTimingAttribute
`  `DAQmxResetTimingAttribute
# **DAQmx\_SampClk\_MaxRate**

|**Data Type**:|float64|
| :- | :- |
|**Description**:|Indicates the maximum Sample Clock rate supported by the task, based on other timing settings. For output tasks, the maximum Sample Clock rate is the maximum rate of the DAC. For input tasks, NI-DAQmx calculates the maximum sampling rate differently for multiplexed devices than simultaneous sampling devices.|
|**Restrictions**:|Not Settable|

You can get this attribute using: 
`  `DAQmxGetTimingAttribute
# **DAQmx\_SampClk\_Src**

|**Data Type**:|char\*|
| :- | :- |
|**Description**:|Specifies the terminal of the signal to use as the Sample Clock.|

You can get/set/reset this attribute using: 
`  `DAQmxGetTimingAttribute
`  `DAQmxSetTimingAttribute
`  `DAQmxResetTimingAttribute
# **DAQmx\_SampClk\_ActiveEdge**

|**Data Type**:|int32|
| :- | :- |
|**Description**:|Specifies on which edge of a clock pulse sampling takes place. This property is useful primarily when the signal you use as the Sample Clock is not a periodic clock.|

**Valid values**

|DAQmx\_Val\_Rising|10280|Rising edge(s).|
| :- | :- | :- |
|DAQmx\_Val\_Falling|10171|Falling edge(s).|

You can get/set/reset this attribute using: 
`  `DAQmxGetTimingAttribute
`  `DAQmxSetTimingAttribute
`  `DAQmxResetTimingAttribute
# **DAQmx\_SampClk\_OverrunBehavior**

|**Data Type**:|int32|
| :- | :- |
|**Description**:|Specifies the action to take if Sample Clock edges occur faster than the device can handle them.|

**Valid values**

|DAQmx\_Val\_StopTaskAndError|15862|Stop task and return an error.|
| :- | :- | :- |
|DAQmx\_Val\_IgnoreOverruns|15863|NI-DAQmx ignores Sample Clock overruns, and the task continues to run.|

You can get/set/reset this attribute using: 
`  `DAQmxGetTimingAttribute
`  `DAQmxSetTimingAttribute
`  `DAQmxResetTimingAttribute
# **DAQmx\_SampClk\_UnderflowBehavior**

|**Data Type**:|int32|
| :- | :- |
|**Description**:|Specifies the action to take when the onboard memory of the device becomes empty. In either case, the sample clock does not stop.|

**Valid values**

|DAQmx\_Val\_HaltOutputAndError|14615|Stop generating samples and return an error.|
| :- | :- | :- |
|DAQmx\_Val\_PauseUntilDataAvailable|14616|Pause the task until samples are available in the FIFO.|

You can get/set/reset this attribute using: 
`  `DAQmxGetTimingAttribute
`  `DAQmxSetTimingAttribute
`  `DAQmxResetTimingAttribute
# **DAQmx\_SampClk\_TimebaseDiv**

|**Data Type**:|uInt32|
| :- | :- |
|**Description**:|Specifies the number of Sample Clock Timebase pulses needed to produce a single Sample Clock pulse.|

You can get/set/reset this attribute using: 
`  `DAQmxGetTimingAttribute
`  `DAQmxSetTimingAttribute
`  `DAQmxResetTimingAttribute
# **DAQmx\_SampClk\_Term**

|**Data Type**:|char\*|
| :- | :- |
|**Description**:|Indicates the name of the internal Sample Clock terminal for the task. This property does not return the name of the Sample Clock source terminal specified with [DAQmx_SampClk_Src](#chmtopic905).|
|**Restrictions**:|Not Settable|

You can get this attribute using: 
`  `DAQmxGetTimingAttribute
# Sample Clock Timebase

# **DAQmx\_SampClk\_Timebase\_Rate**

|**Data Type**:|float64|
| :- | :- |
|**Description**:|Specifies the rate of the Sample Clock Timebase. Some applications require that you specify a rate when you use any signal other than the onboard Sample Clock Timebase. NI-DAQmx requires this rate to calculate other timing parameters.|

You can get/set/reset this attribute using: 
`  `DAQmxGetTimingAttribute
`  `DAQmxSetTimingAttribute
`  `DAQmxResetTimingAttribute
# **DAQmx\_SampClk\_Timebase\_Src**

|**Data Type**:|char\*|
| :- | :- |
|**Description**:|Specifies the terminal of the signal to use as the Sample Clock Timebase.|

You can get/set/reset this attribute using: 
`  `DAQmxGetTimingAttribute
`  `DAQmxSetTimingAttribute
`  `DAQmxResetTimingAttribute
# **DAQmx\_SampClk\_Timebase\_ActiveEdge**

|**Data Type**:|int32|
| :- | :- |
|**Description**:|Specifies on which edge to recognize a Sample Clock Timebase pulse. This property is useful primarily when the signal you use as the Sample Clock Timebase is not a periodic clock.|

**Valid values**

|DAQmx\_Val\_Rising|10280|Rising edge(s).|
| :- | :- | :- |
|DAQmx\_Val\_Falling|10171|Falling edge(s).|

You can get/set/reset this attribute using: 
`  `DAQmxGetTimingAttribute
`  `DAQmxSetTimingAttribute
`  `DAQmxResetTimingAttribute
# **DAQmx\_SampClk\_Timebase\_MasterTimebaseDiv**

|**Data Type**:|uInt32|
| :- | :- |
|**Description**:|Specifies the number of pulses of the Master Timebase needed to produce a single pulse of the Sample Clock Timebase.|

You can get/set/reset this attribute using: 
`  `DAQmxGetTimingAttribute
`  `DAQmxSetTimingAttribute
`  `DAQmxResetTimingAttribute
# **DAQmx\_SampClkTimebase\_Term**

|**Data Type**:|char\*|
| :- | :- |
|**Description**:|Indicates the name of the internal Sample Clock Timebase terminal for the task. This property does not return the name of the Sample Clock Timebase source terminal specified with [DAQmx_SampClk_Timebase_Src](#chmtopic912).|
|**Restrictions**:|Not Settable|

You can get this attribute using: 
`  `DAQmxGetTimingAttribute
# Sample Clock Digital Filter

# **DAQmx\_SampClk\_DigFltr\_Enable**

|**Data Type**:|bool32|
| :- | :- |
|**Description**:|Specifies whether to apply the pulse width filter to the signal.|

You can get/set/reset this attribute using: 
`  `DAQmxGetTimingAttribute
`  `DAQmxSetTimingAttribute
`  `DAQmxResetTimingAttribute
# **DAQmx\_SampClk\_DigFltr\_MinPulseWidth**

|**Data Type**:|float64|
| :- | :- |
|**Description**:|Specifies in seconds the minimum pulse width the filter recognizes.|

You can get/set/reset this attribute using: 
`  `DAQmxGetTimingAttribute
`  `DAQmxSetTimingAttribute
`  `DAQmxResetTimingAttribute
# Sample Clock Digital Filter Timebase

# **DAQmx\_SampClk\_DigFltr\_TimebaseSrc**

|**Data Type**:|char\*|
| :- | :- |
|**Description**:|Specifies the input terminal of the signal to use as the timebase of the pulse width filter.|

You can get/set/reset this attribute using: 
`  `DAQmxGetTimingAttribute
`  `DAQmxSetTimingAttribute
`  `DAQmxResetTimingAttribute
# **DAQmx\_SampClk\_DigFltr\_TimebaseRate**

|**Data Type**:|float64|
| :- | :- |
|**Description**:|Specifies in hertz the rate of the pulse width filter timebase. NI-DAQmx uses this value to compute settings for the filter.|

You can get/set/reset this attribute using: 
`  `DAQmxGetTimingAttribute
`  `DAQmxSetTimingAttribute
`  `DAQmxResetTimingAttribute
# Sample Clock Digital Synchronization

# **DAQmx\_SampClk\_DigSync\_Enable**

|**Data Type**:|bool32|
| :- | :- |
|**Description**:|Specifies whether to synchronize recognition of transitions in the signal to the internal timebase of the device.|

You can get/set/reset this attribute using: 
`  `DAQmxGetTimingAttribute
`  `DAQmxSetTimingAttribute
`  `DAQmxResetTimingAttribute
# Write Waveform

# **DAQmx\_SampClk\_WriteWfm\_UseInitialWfmDT**

|**Data Type**:|bool32|
| :- | :- |
|**Description**:|Specifies that the value of [DAQmx_SampClk_Rate](#chmtopic903) will be determined by the dt component of the initial DAQmx Write waveform input for Output tasks.|

You can get/set/reset this attribute using: 
`  `DAQmxGetTimingAttribute
`  `DAQmxSetTimingAttribute
`  `DAQmxResetTimingAttribute
# Handshake

# **DAQmx\_Hshk\_DelayAfterXfer**

|**Data Type**:|float64|
| :- | :- |
|**Description**:|Specifies the number of seconds to wait after a handshake cycle before starting a new handshake cycle.|

You can get/set/reset this attribute using: 
`  `DAQmxGetTimingAttribute
`  `DAQmxSetTimingAttribute
`  `DAQmxResetTimingAttribute
# **DAQmx\_Hshk\_StartCond**

|**Data Type**:|int32|
| :- | :- |
|**Description**:|Specifies the point in the handshake cycle that the device is in when the task starts.|

**Valid values**

|DAQmx\_Val\_Immediate|10198|Device is waiting for space in the FIFO (for acquisition) or waiting for samples (for generation).|
| :- | :- | :- |
|DAQmx\_Val\_WaitForHandshakeTriggerAssert|12550|Device is waiting for the Handshake Trigger to assert.|
|DAQmx\_Val\_WaitForHandshakeTriggerDeassert|12551|Device is waiting for the Handshake Trigger to deassert.|

You can get/set/reset this attribute using: 
`  `DAQmxGetTimingAttribute
`  `DAQmxSetTimingAttribute
`  `DAQmxResetTimingAttribute
# **DAQmx\_Hshk\_SampleInputDataWhen**

|**Data Type**:|int32|
| :- | :- |
|**Description**:|Specifies on which edge of the Handshake Trigger an input task latches the data from the peripheral device.|

**Valid values**

|DAQmx\_Val\_HandshakeTriggerAsserts|12552|Latch data when the Handshake Trigger asserts.|
| :- | :- | :- |
|DAQmx\_Val\_HandshakeTriggerDeasserts|12553|Latch data when the Handshake Trigger deasserts.|

You can get/set/reset this attribute using: 
`  `DAQmxGetTimingAttribute
`  `DAQmxSetTimingAttribute
`  `DAQmxResetTimingAttribute
# Change Detection

# Digital Input

# **DAQmx\_ChangeDetect\_DI\_RisingEdgePhysicalChans**

|**Data Type**:|char\*|
| :- | :- |
|**Description**:|Specifies the names of the digital lines or ports on which to detect rising edges. The lines or ports must be used by virtual channels in the task. You also can specify a string that contains a list or range of digital lines or ports.|

You can get/set/reset this attribute using: 
`  `DAQmxGetTimingAttribute
`  `DAQmxSetTimingAttribute
`  `DAQmxResetTimingAttribute
# **DAQmx\_ChangeDetect\_DI\_FallingEdgePhysicalChans**

|**Data Type**:|char\*|
| :- | :- |
|**Description**:|Specifies the names of the digital lines or ports on which to detect falling edges. The lines or ports must be used by virtual channels in the task. You also can specify a string that contains a list or range of digital lines or ports.|

You can get/set/reset this attribute using: 
`  `DAQmxGetTimingAttribute
`  `DAQmxSetTimingAttribute
`  `DAQmxResetTimingAttribute
# **DAQmx\_ChangeDetect\_DI\_Tristate**

|**Data Type**:|bool32|
| :- | :- |
|**Description**:|Specifies whether to tristate lines specified with [DAQmx_ChangeDetect_DI_RisingEdgePhysicalChans](#chmtopic925) and [DAQmx_ChangeDetect_DI_FallingEdgePhysicalChans](#chmtopic926) that are not in a virtual channel in the task. If you set this property to TRUE, NI-DAQmx tristates rising/falling edge lines that are not in a virtual channel in the task. If you set this property to FALSE, NI-DAQmx does not modify the configuration of rising/falling edge lines that are not in a virtual channel in the task, even if the lines were previously tristated. Set this property to FALSE to detect changes on lines in other tasks or to detect changes on output-only lines.|

You can get/set/reset this attribute using: 
`  `DAQmxGetTimingAttribute
`  `DAQmxSetTimingAttribute
`  `DAQmxResetTimingAttribute
# On Demand

# **DAQmx\_OnDemand\_SimultaneousAOEnable**

|**Data Type**:|bool32|
| :- | :- |
|**Description**:|Specifies whether to update all channels in the task simultaneously, rather than updating channels independently when you write a sample to that channel.|

You can get/set/reset this attribute using: 
`  `DAQmxGetTimingAttribute
`  `DAQmxSetTimingAttribute
`  `DAQmxResetTimingAttribute
# Implicit

# **DAQmx\_Implicit\_UnderflowBehavior**

|**Data Type**:|int32|
| :- | :- |
|**Description**:|Specifies the action to take when the onboard memory of the device becomes empty.|

**Valid values**

|DAQmx\_Val\_HaltOutputAndError|14615|Stop generating samples and return an error.|
| :- | :- | :- |
|DAQmx\_Val\_PauseUntilDataAvailable|14616|Pause the task until samples are available in the FIFO.|

You can get/set/reset this attribute using: 
`  `DAQmxGetTimingAttribute
`  `DAQmxSetTimingAttribute
`  `DAQmxResetTimingAttribute
# More

# AI Convert

# **DAQmx\_AIConv\_Rate**

|**Data Type**:|float64|
| :- | :- |
|**Description**:|Specifies in Hertz the rate at which to clock the analog-to-digital converter. This clock is specific to the analog input section of multiplexed devices.|

You can get/set/reset this attribute using: 
`  `DAQmxGetTimingAttribute
`  `DAQmxSetTimingAttribute
`  `DAQmxResetTimingAttribute
`  `DAQmxGetTimingAttributeEx
`  `DAQmxSetTimingAttributeEx
`  `DAQmxResetTimingAttributeEx
# **DAQmx\_AIConv\_MaxRate**

|**Data Type**:|float64|
| :- | :- |
|**Description**:|Indicates the maximum convert rate supported by the task, given the current devices and channel count.|
|**Restrictions**:|Not Settable|

You can get this attribute using: 
`  `DAQmxGetTimingAttribute
`  `DAQmxGetTimingAttributeEx
# **DAQmx\_AIConv\_Src**

|**Data Type**:|char\*|
| :- | :- |
|**Description**:|Specifies the terminal of the signal to use as the AI Convert Clock.|

You can get/set/reset this attribute using: 
`  `DAQmxGetTimingAttribute
`  `DAQmxSetTimingAttribute
`  `DAQmxResetTimingAttribute
`  `DAQmxGetTimingAttributeEx
`  `DAQmxSetTimingAttributeEx
`  `DAQmxResetTimingAttributeEx
# **DAQmx\_AIConv\_ActiveEdge**

|**Data Type**:|int32|
| :- | :- |
|**Description**:|Specifies on which edge of the clock pulse an analog-to-digital conversion takes place.|

**Valid values**

|DAQmx\_Val\_Rising|10280|Rising edge(s).|
| :- | :- | :- |
|DAQmx\_Val\_Falling|10171|Falling edge(s).|

You can get/set/reset this attribute using: 
`  `DAQmxGetTimingAttribute
`  `DAQmxSetTimingAttribute
`  `DAQmxResetTimingAttribute
`  `DAQmxGetTimingAttributeEx
`  `DAQmxSetTimingAttributeEx
`  `DAQmxResetTimingAttributeEx
# **DAQmx\_AIConv\_TimebaseDiv**

|**Data Type**:|uInt32|
| :- | :- |
|**Description**:|Specifies the number of AI Convert Clock Timebase pulses needed to produce a single AI Convert Clock pulse.|

You can get/set/reset this attribute using: 
`  `DAQmxGetTimingAttribute
`  `DAQmxSetTimingAttribute
`  `DAQmxResetTimingAttribute
`  `DAQmxGetTimingAttributeEx
`  `DAQmxSetTimingAttributeEx
`  `DAQmxResetTimingAttributeEx
# AI Convert Timebase

# **DAQmx\_AIConv\_Timebase\_Src**

|**Data Type**:|int32|
| :- | :- |
|**Description**:|Specifies the terminal of the signal to use as the AI Convert Clock Timebase.|

**Valid values**

|DAQmx\_Val\_SameAsSampTimebase|10284|Use the same source as Sample Clock timebase.|
| :- | :- | :- |
|DAQmx\_Val\_SameAsMasterTimebase|10282|Use the same source as the Master Timebase.|
|DAQmx\_Val\_100MHzTimebase|15857|Use the onboard 100 MHz timebase.|
|DAQmx\_Val\_80MHzTimebase|14636|Use the onboard 80 MHz timebase.|
|DAQmx\_Val\_20MHzTimebase|12537|Use the onboard 20 MHz timebase.|
|DAQmx\_Val\_8MHzTimebase|16023|Use the onboard 8 MHz timebase.|

You can get/set/reset this attribute using: 
`  `DAQmxGetTimingAttribute
`  `DAQmxSetTimingAttribute
`  `DAQmxResetTimingAttribute
`  `DAQmxGetTimingAttributeEx
`  `DAQmxSetTimingAttributeEx
`  `DAQmxResetTimingAttributeEx
# Delay From Sample Clock

# **DAQmx\_DelayFromSampClk\_DelayUnits**

|**Data Type**:|int32|
| :- | :- |
|**Description**:|Specifies the units of [DAQmx_DelayFromSampClk_Delay](#chmtopic937).|

**Valid values**

|DAQmx\_Val\_Seconds|10364|Seconds.|
| :- | :- | :- |
|DAQmx\_Val\_Ticks|10304|Timebase ticks.|

You can get/set/reset this attribute using: 
`  `DAQmxGetTimingAttribute
`  `DAQmxSetTimingAttribute
`  `DAQmxResetTimingAttribute
`  `DAQmxGetTimingAttributeEx
`  `DAQmxSetTimingAttributeEx
`  `DAQmxResetTimingAttributeEx
# **DAQmx\_DelayFromSampClk\_Delay**

|**Data Type**:|float64|
| :- | :- |
|**Description**:|Specifies the amount of time to wait after receiving a Sample Clock edge before beginning to acquire the sample. This value is in the units you specify with [DAQmx_DelayFromSampClk_DelayUnits](#chmtopic936).|

You can get/set/reset this attribute using: 
`  `DAQmxGetTimingAttribute
`  `DAQmxSetTimingAttribute
`  `DAQmxResetTimingAttribute
`  `DAQmxGetTimingAttributeEx
`  `DAQmxSetTimingAttributeEx
`  `DAQmxResetTimingAttributeEx
# AI Convert Digital Filter

# **DAQmx\_AIConv\_DigFltr\_Enable**

|**Data Type**:|bool32|
| :- | :- |
|**Description**:|Specifies whether to apply a digital filter to the AI Convert Clock.|

You can get/set/reset this attribute using: 
`  `DAQmxGetTimingAttribute
`  `DAQmxSetTimingAttribute
`  `DAQmxResetTimingAttribute
`  `DAQmxGetTimingAttributeEx
`  `DAQmxSetTimingAttributeEx
`  `DAQmxResetTimingAttributeEx
# **DAQmx\_AIConv\_DigFltr\_MinPulseWidth**

|**Data Type**:|float64|
| :- | :- |
|**Description**:|Specifies in seconds the minimum pulse width the filter recognizes.|

You can get/set/reset this attribute using: 
`  `DAQmxGetTimingAttribute
`  `DAQmxSetTimingAttribute
`  `DAQmxResetTimingAttribute
`  `DAQmxGetTimingAttributeEx
`  `DAQmxSetTimingAttributeEx
`  `DAQmxResetTimingAttributeEx
# AI Convert Digital Filter Timebase

# **DAQmx\_AIConv\_DigFltr\_TimebaseSrc**

|**Data Type**:|char\*|
| :- | :- |
|**Description**:|Specifies the terminal of the signal to use as the timebase of the digital filter.|

You can get/set/reset this attribute using: 
`  `DAQmxGetTimingAttribute
`  `DAQmxSetTimingAttribute
`  `DAQmxResetTimingAttribute
`  `DAQmxGetTimingAttributeEx
`  `DAQmxSetTimingAttributeEx
`  `DAQmxResetTimingAttributeEx
# **DAQmx\_AIConv\_DigFltr\_TimebaseRate**

|**Data Type**:|float64|
| :- | :- |
|**Description**:|Specifies in hertz the rate of the digital filter timebase. NI-DAQmx uses this value to compute settings for the filter.|

You can get/set/reset this attribute using: 
`  `DAQmxGetTimingAttribute
`  `DAQmxSetTimingAttribute
`  `DAQmxResetTimingAttribute
`  `DAQmxGetTimingAttributeEx
`  `DAQmxSetTimingAttributeEx
`  `DAQmxResetTimingAttributeEx
# AI Convert Digital Synchronization

# **DAQmx\_AIConv\_DigSync\_Enable**

|**Data Type**:|bool32|
| :- | :- |
|**Description**:|Specifies whether to synchronize recognition of transitions in the signal to the internal timebase of the device.|

You can get/set/reset this attribute using: 
`  `DAQmxGetTimingAttribute
`  `DAQmxSetTimingAttribute
`  `DAQmxResetTimingAttribute
`  `DAQmxGetTimingAttributeEx
`  `DAQmxSetTimingAttributeEx
`  `DAQmxResetTimingAttributeEx
# Master Timebase

# **DAQmx\_MasterTimebase\_Rate**

|**Data Type**:|float64|
| :- | :- |
|**Description**:|Specifies the rate of the Master Timebase.|

You can get/set/reset this attribute using: 
`  `DAQmxGetTimingAttribute
`  `DAQmxSetTimingAttribute
`  `DAQmxResetTimingAttribute
# **DAQmx\_MasterTimebase\_Src**

|**Data Type**:|char\*|
| :- | :- |
|**Description**:|Specifies the terminal of the signal to use as the Master Timebase. On an E Series device, you can choose only between the onboard 20MHz Timebase or the RTSI7 terminal.|

You can get/set/reset this attribute using: 
`  `DAQmxGetTimingAttribute
`  `DAQmxSetTimingAttribute
`  `DAQmxResetTimingAttribute
# Reference Clock

# **DAQmx\_RefClk\_Rate**

|**Data Type**:|float64|
| :- | :- |
|**Description**:|Specifies the frequency of the Reference Clock.|

You can get/set/reset this attribute using: 
`  `DAQmxGetTimingAttribute
`  `DAQmxSetTimingAttribute
`  `DAQmxResetTimingAttribute
# **DAQmx\_RefClk\_Src**

|**Data Type**:|char\*|
| :- | :- |
|**Description**:|Specifies the terminal of the signal to use as the Reference Clock.|

You can get/set/reset this attribute using: 
`  `DAQmxGetTimingAttribute
`  `DAQmxSetTimingAttribute
`  `DAQmxResetTimingAttribute
# Synchronization Pulse

# **DAQmx\_SyncPulse\_Type**

|**Data Type**:|int32|
| :- | :- |
|**Description**:|Specifies the type of sync pulse used in the task.|

**Valid values**

|DAQmx\_Val\_Onboard|16128|Use the synchronization pulse type specified by the device.|
| :- | :- | :- |
|DAQmx\_Val\_DigEdge|10150|Digital Edge synchronization.|
|DAQmx\_Val\_Time|15996|Time synchronization.|

You can get/set/reset this attribute using: 
`  `DAQmxGetTimingAttribute
`  `DAQmxSetTimingAttribute
`  `DAQmxResetTimingAttribute
# Digital Edge

# **DAQmx\_SyncPulse\_Src**

|**Data Type**:|char\*|
| :- | :- |
|**Description**:|Specifies the terminal of the signal to use as the synchronization pulse. The synchronization pulse resets the clock dividers and the ADCs/DACs on the device.|

You can get/set/reset this attribute using: 
`  `DAQmxGetTimingAttribute
`  `DAQmxSetTimingAttribute
`  `DAQmxResetTimingAttribute
# Time

# **DAQmx\_SyncPulse\_Time\_When**

|**Data Type**:|CVIAbsoluteTime|
| :- | :- |
|**Description**:|Specifies the start time of the sync pulse.|

You can get/set/reset this attribute using: 
`  `DAQmxGetTimingAttribute
`  `DAQmxSetTimingAttribute
`  `DAQmxResetTimingAttribute
# **DAQmx\_SyncPulse\_Time\_Timescale**

|**Data Type**:|int32|
| :- | :- |
|**Description**:|Specifies the timescale to be used for timestamps for a sync pulse.|

**Valid values**

|DAQmx\_Val\_HostTime|16126|Use the host device.|
| :- | :- | :- |
|DAQmx\_Val\_IODeviceTime|16127|Use the I/O device.|

You can get/set/reset this attribute using: 
`  `DAQmxGetTimingAttribute
`  `DAQmxSetTimingAttribute
`  `DAQmxResetTimingAttribute
# **DAQmx\_SyncPulse\_SyncTime**

|**Data Type**:|float64|
| :- | :- |
|**Description**:|Indicates in seconds the delay required to reset the ADCs/DACs after the device receives the synchronization pulse.|
|**Restrictions**:|Not Settable|

You can get this attribute using: 
`  `DAQmxGetTimingAttribute
# **DAQmx\_SyncPulse\_MinDelayToStart**

|**Data Type**:|float64|
| :- | :- |
|**Description**:|Specifies in seconds the amount of time that elapses after the master device issues the synchronization pulse before the task starts.|

You can get/set/reset this attribute using: 
`  `DAQmxGetTimingAttribute
`  `DAQmxSetTimingAttribute
`  `DAQmxResetTimingAttribute
# **DAQmx\_SyncPulse\_ResetTime**

|**Data Type**:|float64|
| :- | :- |
|**Description**:|Indicates in seconds the amount of time required for the ADCs or DACs on the device to reset. When synchronizing devices, query this property on all devices and note the largest reset time. Then, for each device, subtract the value of this property from the largest reset time and set [DAQmx_SyncPulse_ResetDelay](#chmtopic954) to the resulting value.|
|**Restrictions**:|Not Settable|

You can get this attribute using: 
`  `DAQmxGetTimingAttribute
# **DAQmx\_SyncPulse\_ResetDelay**

|**Data Type**:|float64|
| :- | :- |
|**Description**:|Specifies in seconds the amount of time to wait after the Synchronization Pulse before resetting the ADCs or DACs on the device. When synchronizing devices, query [DAQmx_SyncPulse_ResetTime](#chmtopic953) on all devices and note the largest reset time. Then, for each device, subtract the reset time from the largest reset time and set this property to the resulting value.|

You can get/set/reset this attribute using: 
`  `DAQmxGetTimingAttribute
`  `DAQmxSetTimingAttribute
`  `DAQmxResetTimingAttribute
# **DAQmx\_SyncPulse\_Term**

|**Data Type**:|char\*|
| :- | :- |
|**Description**:|Indicates the name of the internal Synchronization Pulse terminal for the task. This property does not return the name of the source terminal.|
|**Restrictions**:|Not Settable|

You can get this attribute using: 
`  `DAQmxGetTimingAttribute
# Synchronization Clock

# **DAQmx\_SyncClk\_Interval**

|**Data Type**:|uInt32|
| :- | :- |
|**Description**:|Specifies the interval, in Sample Clock periods, between each internal Synchronization Clock pulse. NI-DAQmx uses this pulse for synchronization of triggers between multiple devices at different rates. Refer to device documentation for information about how to calculate this value.|

You can get/set/reset this attribute using: 
`  `DAQmxGetTimingAttribute
`  `DAQmxSetTimingAttribute
`  `DAQmxResetTimingAttribute
# Advanced

# **DAQmx\_SampTimingEngine**

|**Data Type**:|uInt32|
| :- | :- |
|**Description**:|Specifies which timing engine to use for the task.|

You can get/set/reset this attribute using: 
`  `DAQmxGetTimingAttribute
`  `DAQmxSetTimingAttribute
`  `DAQmxResetTimingAttribute
# First Sample Timestamp

# **DAQmx\_FirstSampTimestamp\_Enable**

|**Data Type**:|bool32|
| :- | :- |
|**Description**:|Specifies whether to enable the first sample timestamp.|

You can get/set/reset this attribute using: 
`  `DAQmxGetTimingAttribute
`  `DAQmxSetTimingAttribute
`  `DAQmxResetTimingAttribute
# **DAQmx\_FirstSampTimestamp\_Timescale**

|**Data Type**:|int32|
| :- | :- |
|**Description**:|Specifies the timescale to be used for the first sample timestamp.|

**Valid values**

|DAQmx\_Val\_HostTime|16126|Use the host device.|
| :- | :- | :- |
|DAQmx\_Val\_IODeviceTime|16127|Use the I/O device.|

You can get/set/reset this attribute using: 
`  `DAQmxGetTimingAttribute
`  `DAQmxSetTimingAttribute
`  `DAQmxResetTimingAttribute
# **DAQmx\_FirstSampTimestamp\_Val**

|**Data Type**:|CVIAbsoluteTime|
| :- | :- |
|**Description**:|Indicates the timestamp of the first sample.|
|**Restrictions**:|Not Settable|

You can get this attribute using: 
`  `DAQmxGetTimingAttribute
# First Sample Clock Time

# **DAQmx\_FirstSampClk\_When**

|**Data Type**:|CVIAbsoluteTime|
| :- | :- |
|**Description**:|Specifies the time of the first sample clock pulse.|

You can get/set/reset this attribute using: 
`  `DAQmxGetTimingAttribute
`  `DAQmxSetTimingAttribute
`  `DAQmxResetTimingAttribute
# **DAQmx\_FirstSampClk\_Timescale**

|**Data Type**:|int32|
| :- | :- |
|**Description**:|Specifies the timescale to be used for the value of [DAQmx_FirstSampClk_When](#chmtopic961).|

**Valid values**

|DAQmx\_Val\_HostTime|16126|Use the host device.|
| :- | :- | :- |
|DAQmx\_Val\_IODeviceTime|16127|Use the I/O device.|

You can get/set/reset this attribute using: 
`  `DAQmxGetTimingAttribute
`  `DAQmxSetTimingAttribute
`  `DAQmxResetTimingAttribute
# **DAQmx\_FirstSampClk\_Offset**

|**Data Type**:|float64|
| :- | :- |
|**Description**:|Specifies, in seconds, the offset to apply to the [DAQmx_FirstSampClk_When](#chmtopic961) value. This offset modifies when the first sample clock occurs and is used to account for known delays in the signal path.|

You can get/set/reset this attribute using: 
`  `DAQmxGetTimingAttribute
`  `DAQmxSetTimingAttribute
`  `DAQmxResetTimingAttribute

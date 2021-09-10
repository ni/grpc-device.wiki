# Channel Attributes - Counter Output

See [how to get and set attributes](https://github.com/ni/grpc-device/wiki/NI-DAQMX-Getting-And-Setting-Attributes).

  - [**DAQmx\_CO\_OutputType**](#DAQmx_CO_OutputType)
  - [**Pulse**](#counter_output_pulse)
    - [**DAQmx\_CO\_Pulse\_IdleState**](#DAQmx_CO_Pulse_IdleState)
    - [**DAQmx\_CO\_Pulse\_Term**](#DAQmx_CO_Pulse_Term)
    - [**Time**](#counter_output_pulse_time)
      - [**DAQmx\_CO\_Pulse\_Time\_Units**](#DAQmx_CO_Pulse_Time_Units)
      - [**DAQmx\_CO\_Pulse\_HighTime**](#DAQmx_CO_Pulse_HighTime)
      - [**DAQmx\_CO\_Pulse\_LowTime**](#DAQmx_CO_Pulse_LowTime)
      - [**DAQmx\_CO\_Pulse\_Time\_InitialDelay**](#DAQmx_CO_Pulse_Time_InitialDelay)
    - [**Frequency**](#output_pulse_frequency)
      - [**DAQmx\_CO\_Pulse\_DutyCyc**](#DAQmx_CO_Pulse_DutyCyc)
      - [**DAQmx\_CO\_Pulse\_Freq\_Units**](#DAQmx_CO_Pulse_Freq_Units)
      - [**DAQmx\_CO\_Pulse\_Freq**](#DAQmx_CO_Pulse_Freq)
      - [**DAQmx\_CO\_Pulse\_Freq\_InitialDelay**](#DAQmx_CO_Pulse_Freq_InitialDelay)
    - [**Ticks**](#output_pulse_ticks)
      - [**DAQmx\_CO\_Pulse\_HighTicks**](#DAQmx_CO_Pulse_HighTicks)
      - [**DAQmx\_CO\_Pulse\_LowTicks**](#DAQmx_CO_Pulse_LowTicks)
      - [**DAQmx\_CO\_Pulse\_Ticks\_InitialDelay**](#DAQmx_CO_Pulse_Ticks_InitialDelay)
  - [**General Properties**](#counter_output_general_properties)
    - [**Counter Output Timebase**](#counter_output_timebase)
      - [**DAQmx\_CO\_CtrTimebaseSrc**](#DAQmx_CO_CtrTimebaseSrc)
      - [**DAQmx\_CO\_CtrTimebaseRate**](#DAQmx_CO_CtrTimebaseRate)
      - [**DAQmx\_CO\_CtrTimebaseActiveEdge**](#DAQmx_CO_CtrTimebaseActiveEdge)
      - [**Digital Filter**](#counter_output_digital_filter)
        - [**DAQmx\_CO\_CtrTimebase\_DigFltr\_Enable**](#DAQmx_CO_CtrTimebase_DigFltr_Enable)
        - [**DAQmx\_CO\_CtrTimebase\_DigFltr\_MinPulseWidth**](#DAQmx_CO_CtrTimebase_DigFltr_MinPulseWidth)
        - [**Timebase**](#counter_output_counter_timebase)
          - [**DAQmx\_CO\_CtrTimebase\_DigFltr\_TimebaseSrc**](#DAQmx_CO_CtrTimebase_DigFltr_TimebaseSrc)
          - [**DAQmx\_CO\_CtrTimebase\_DigFltr\_TimebaseRate**](#DAQmx_CO_CtrTimebase_DigFltr_TimebaseRate)
      - [**Digital Synchronization**](#counter_output_counter_digital_synchronization)
        - [**DAQmx\_CO\_CtrTimebase\_DigSync\_Enable**](#DAQmx_CO_CtrTimebase_DigSync_Enable)
    - [**More**](#counter_output_more)
      - [**DAQmx\_CO\_Count**](#DAQmx_CO_Count)
      - [**DAQmx\_CO\_OutputState**](#DAQmx_CO_OutputState)
      - [**DAQmx\_CO\_AutoIncrCnt**](#DAQmx_CO_AutoIncrCnt)
      - [**DAQmx\_CO\_CtrTimebaseMasterTimebaseDiv**](#DAQmx_CO_CtrTimebaseMasterTimebaseDiv)
      - [**DAQmx\_CO\_PulseDone**](#DAQmx_CO_PulseDone)
      - [**DAQmx\_CO\_EnableInitialDelayOnRetrigger**](#DAQmx_CO_EnableInitialDelayOnRetrigger)
      - [**Advanced**](#counter_output_advanced)
        - [**DAQmx\_CO\_ConstrainedGenMode**](#DAQmx_CO_ConstrainedGenMode)
        - [**Data Transfer And Memory**](#counter_output_data_transfer_and_memory)
          - [**DAQmx\_CO\_UseOnlyOnBrdMem**](#DAQmx_CO_UseOnlyOnBrdMem)
          - [**DAQmx\_CO\_DataXferMech**](#DAQmx_CO_DataXferMech)
          - [**DAQmx\_CO\_DataXferReqCond**](#DAQmx_CO_DataXferReqCond)
          - [**DAQmx\_CO\_UsbXferReqSize**](#DAQmx_CO_UsbXferReqSize)
          - [**DAQmx\_CO\_UsbXferReqCount**](#DAQmx_CO_UsbXferReqCount)
          - [**DAQmx\_CO\_MemMapEnable**](#DAQmx_CO_MemMapEnable)
        - [**DAQmx\_CO\_Prescaler**](#DAQmx_CO_Prescaler)
        - [**DAQmx\_CO\_RdyForNewVal**](#DAQmx_CO_RdyForNewVal)

# **DAQmx\_CO\_OutputType**

|**Data Type**:|int32|
| :- | :- |
|**Description**:|Indicates how to define pulses generated on the channel.|
|**Restrictions**:|Not Settable|

**Valid values**

|DAQmx\_Val\_Pulse\_Time|10269|Generate pulses defined by the time the pulse is at a low state and the time the pulse is at a high state.|
| :- | :- | :- |
|DAQmx\_Val\_Pulse\_Freq|10119|Generate digital pulses defined by frequency and duty cycle.|
|DAQmx\_Val\_Pulse\_Ticks|10268|Generate digital pulses defined by the number of timebase ticks that the pulse is at a low state and the number of timebase ticks that the pulse is at a high state.|

You can get this attribute using: 
`  `DAQmxGetChanAttribute
# Counter Output Pulse

# **DAQmx\_CO\_Pulse\_IdleState**

|**Data Type**:|int32|
| :- | :- |
|**Description**:|Specifies the resting state of the output terminal.|

**Valid values**

|DAQmx\_Val\_High|10192|High state.|
| :- | :- | :- |
|DAQmx\_Val\_Low|10214|Low state.|

You can get/set/reset this attribute using: 
`  `DAQmxGetChanAttribute
`  `DAQmxSetChanAttribute
`  `DAQmxResetChanAttribute
# **DAQmx\_CO\_Pulse\_Term**

|**Data Type**:|char\*|
| :- | :- |
|**Description**:|Specifies on which terminal to generate pulses.|

You can get/set/reset this attribute using: 
`  `DAQmxGetChanAttribute
`  `DAQmxSetChanAttribute
`  `DAQmxResetChanAttribute
# Counter Output Pulse Time

# **DAQmx\_CO\_Pulse\_Time\_Units**

|**Data Type**:|int32|
| :- | :- |
|**Description**:|Specifies the units in which to define high and low pulse time.|

**Valid values**

|DAQmx\_Val\_Seconds|10364|Seconds.|
| :- | :- | :- |

You can get/set/reset this attribute using: 
`  `DAQmxGetChanAttribute
`  `DAQmxSetChanAttribute
`  `DAQmxResetChanAttribute
# **DAQmx\_CO\_Pulse\_HighTime**

|**Data Type**:|float64|
| :- | :- |
|**Description**:|Specifies the amount of time that the pulse is at a high voltage. This value is in the units you specify with [DAQmx_CO_Pulse_Time_Units](#chmtopic558) or when you create the channel.|

You can get/set/reset this attribute using: 
`  `DAQmxGetChanAttribute
`  `DAQmxSetChanAttribute
`  `DAQmxResetChanAttribute
# **DAQmx\_CO\_Pulse\_LowTime**

|**Data Type**:|float64|
| :- | :- |
|**Description**:|Specifies the amount of time that the pulse is at a low voltage. This value is in the units you specify with [DAQmx_CO_Pulse_Time_Units](#chmtopic558) or when you create the channel.|

You can get/set/reset this attribute using: 
`  `DAQmxGetChanAttribute
`  `DAQmxSetChanAttribute
`  `DAQmxResetChanAttribute
# **DAQmx\_CO\_Pulse\_Time\_InitialDelay**

|**Data Type**:|float64|
| :- | :- |
|**Description**:|Specifies in seconds the amount of time to wait before generating the first pulse.|

You can get/set/reset this attribute using: 
`  `DAQmxGetChanAttribute
`  `DAQmxSetChanAttribute
`  `DAQmxResetChanAttribute
# Output Pulse Frequency

# **DAQmx\_CO\_Pulse\_DutyCyc**

|**Data Type**:|float64|
| :- | :- |
|**Description**:|Specifies the duty cycle of the pulses. The duty cycle of a signal is the width of the pulse divided by period. NI-DAQmx uses this ratio and the pulse frequency to determine the width of the pulses and the delay between pulses.|

You can get/set/reset this attribute using: 
`  `DAQmxGetChanAttribute
`  `DAQmxSetChanAttribute
`  `DAQmxResetChanAttribute
# **DAQmx\_CO\_Pulse\_Freq\_Units**

|**Data Type**:|int32|
| :- | :- |
|**Description**:|Specifies the units in which to define pulse frequency.|

**Valid values**

|DAQmx\_Val\_Hz|10373|Hertz.|
| :- | :- | :- |

You can get/set/reset this attribute using: 
`  `DAQmxGetChanAttribute
`  `DAQmxSetChanAttribute
`  `DAQmxResetChanAttribute
# **DAQmx\_CO\_Pulse\_Freq**

|**Data Type**:|float64|
| :- | :- |
|**Description**:|Specifies the frequency of the pulses to generate. This value is in the units you specify with [DAQmx_CO_Pulse_Freq_Units](#chmtopic563) or when you create the channel.|

You can get/set/reset this attribute using: 
`  `DAQmxGetChanAttribute
`  `DAQmxSetChanAttribute
`  `DAQmxResetChanAttribute
# **DAQmx\_CO\_Pulse\_Freq\_InitialDelay**

|**Data Type**:|float64|
| :- | :- |
|**Description**:|Specifies in seconds the amount of time to wait before generating the first pulse.|

You can get/set/reset this attribute using: 
`  `DAQmxGetChanAttribute
`  `DAQmxSetChanAttribute
`  `DAQmxResetChanAttribute
# Output Pulse Ticks

# **DAQmx\_CO\_Pulse\_HighTicks**

|**Data Type**:|uInt32|
| :- | :- |
|**Description**:|Specifies the number of ticks the pulse is high.|

You can get/set/reset this attribute using: 
`  `DAQmxGetChanAttribute
`  `DAQmxSetChanAttribute
`  `DAQmxResetChanAttribute
# **DAQmx\_CO\_Pulse\_LowTicks**

|**Data Type**:|uInt32|
| :- | :- |
|**Description**:|Specifies the number of ticks the pulse is low.|

You can get/set/reset this attribute using: 
`  `DAQmxGetChanAttribute
`  `DAQmxSetChanAttribute
`  `DAQmxResetChanAttribute
# **DAQmx\_CO\_Pulse\_Ticks\_InitialDelay**

|**Data Type**:|uInt32|
| :- | :- |
|**Description**:|Specifies the number of ticks to wait before generating the first pulse.|

You can get/set/reset this attribute using: 
`  `DAQmxGetChanAttribute
`  `DAQmxSetChanAttribute
`  `DAQmxResetChanAttribute
# Counter Output General Properties

# Counter Output Timebase

# **DAQmx\_CO\_CtrTimebaseSrc**

|**Data Type**:|char\*|
| :- | :- |
|**Description**:|Specifies the terminal of the timebase to use for the counter. Typically, NI-DAQmx uses one of the internal counter timebases when generating pulses. Use this property to specify an external timebase and produce custom pulse widths that are not possible using the internal timebases.|

You can get/set/reset this attribute using: 
`  `DAQmxGetChanAttribute
`  `DAQmxSetChanAttribute
`  `DAQmxResetChanAttribute
# **DAQmx\_CO\_CtrTimebaseRate**

|**Data Type**:|float64|
| :- | :- |
|**Description**:|Specifies in Hertz the frequency of the counter timebase. Specifying the rate of a counter timebase allows you to define output pulses in seconds rather than in ticks of the timebase. If you use an external timebase and do not specify the rate, you can define output pulses only in ticks of the timebase.|

You can get/set/reset this attribute using: 
`  `DAQmxGetChanAttribute
`  `DAQmxSetChanAttribute
`  `DAQmxResetChanAttribute
# **DAQmx\_CO\_CtrTimebaseActiveEdge**

|**Data Type**:|int32|
| :- | :- |
|**Description**:|Specifies whether a timebase cycle is from rising edge to rising edge or from falling edge to falling edge.|

**Valid values**

|DAQmx\_Val\_Rising|10280|Rising edge(s).|
| :- | :- | :- |
|DAQmx\_Val\_Falling|10171|Falling edge(s).|

You can get/set/reset this attribute using: 
`  `DAQmxGetChanAttribute
`  `DAQmxSetChanAttribute
`  `DAQmxResetChanAttribute
# Counter Output Digital Filter

# **DAQmx\_CO\_CtrTimebase\_DigFltr\_Enable**

|**Data Type**:|bool32|
| :- | :- |
|**Description**:|Specifies whether to apply the pulse width filter to the signal.|

You can get/set/reset this attribute using: 
`  `DAQmxGetChanAttribute
`  `DAQmxSetChanAttribute
`  `DAQmxResetChanAttribute
# **DAQmx\_CO\_CtrTimebase\_DigFltr\_MinPulseWidth**

|**Data Type**:|float64|
| :- | :- |
|**Description**:|Specifies in seconds the minimum pulse width the filter recognizes.|

You can get/set/reset this attribute using: 
`  `DAQmxGetChanAttribute
`  `DAQmxSetChanAttribute
`  `DAQmxResetChanAttribute
# Counter Output Counter Timebase

# **DAQmx\_CO\_CtrTimebase\_DigFltr\_TimebaseSrc**

|**Data Type**:|char\*|
| :- | :- |
|**Description**:|Specifies the input terminal of the signal to use as the timebase of the pulse width filter.|

You can get/set/reset this attribute using: 
`  `DAQmxGetChanAttribute
`  `DAQmxSetChanAttribute
`  `DAQmxResetChanAttribute
# **DAQmx\_CO\_CtrTimebase\_DigFltr\_TimebaseRate**

|**Data Type**:|float64|
| :- | :- |
|**Description**:|Specifies in hertz the rate of the pulse width filter timebase. NI-DAQmx uses this value to compute settings for the filter.|

You can get/set/reset this attribute using: 
`  `DAQmxGetChanAttribute
`  `DAQmxSetChanAttribute
`  `DAQmxResetChanAttribute
# Counter Output Counter Digital Synchronization

# **DAQmx\_CO\_CtrTimebase\_DigSync\_Enable**

|**Data Type**:|bool32|
| :- | :- |
|**Description**:|Specifies whether to synchronize recognition of transitions in the signal to the internal timebase of the device.|

You can get/set/reset this attribute using: 
`  `DAQmxGetChanAttribute
`  `DAQmxSetChanAttribute
`  `DAQmxResetChanAttribute
# Counter Output More

# **DAQmx\_CO\_Count**

|**Data Type**:|uInt32|
| :- | :- |
|**Description**:|Indicates the current value of the count register.|
|**Restrictions**:|Not Settable|

You can get this attribute using: 
`  `DAQmxGetChanAttribute
# **DAQmx\_CO\_OutputState**

|**Data Type**:|int32|
| :- | :- |
|**Description**:|Indicates the current state of the output terminal of the counter.|
|**Restrictions**:|Not Settable|

**Valid values**

|DAQmx\_Val\_High|10192|High state.|
| :- | :- | :- |
|DAQmx\_Val\_Low|10214|Low state.|

You can get this attribute using: 
`  `DAQmxGetChanAttribute
# **DAQmx\_CO\_AutoIncrCnt**

|**Data Type**:|uInt32|
| :- | :- |
|**Description**:|Specifies a number of timebase ticks by which to increase the time spent in the idle state for each successive pulse.|

You can get/set/reset this attribute using: 
`  `DAQmxGetChanAttribute
`  `DAQmxSetChanAttribute
`  `DAQmxResetChanAttribute
# **DAQmx\_CO\_CtrTimebaseMasterTimebaseDiv**

|**Data Type**:|uInt32|
| :- | :- |
|**Description**:|Specifies the divisor for an external counter timebase. You can divide the counter timebase in order to generate slower signals without causing the count register to roll over.|

You can get/set/reset this attribute using: 
`  `DAQmxGetChanAttribute
`  `DAQmxSetChanAttribute
`  `DAQmxResetChanAttribute
# **DAQmx\_CO\_PulseDone**

|**Data Type**:|bool32|
| :- | :- |
|**Description**:|Indicates if the task completed pulse generation. Use this value for retriggerable pulse generation when you need to determine if the device generated the current pulse. For retriggerable tasks, when you query this property, NI-DAQmx resets it to FALSE.|
|**Restrictions**:|Not Settable|

You can get this attribute using: 
`  `DAQmxGetChanAttribute
# **DAQmx\_CO\_EnableInitialDelayOnRetrigger**

|**Data Type**:|bool32|
| :- | :- |
|**Description**:|Specifies whether to apply the initial delay to retriggered pulse trains.|

You can get/set/reset this attribute using: 
`  `DAQmxGetChanAttribute
`  `DAQmxSetChanAttribute
`  `DAQmxResetChanAttribute
# Counter Output Advanced

# **DAQmx\_CO\_ConstrainedGenMode**

|**Data Type**:|int32|
| :- | :- |
|**Description**:|Specifies constraints to apply when the counter generates pulses. Constraining the counter reduces the device resources required for counter operation. Constraining the counter can also allow additional analog or counter tasks on the device to run concurrently. For continuous counter tasks, NI-DAQmx consumes no device resources when the counter is constrained. For finite counter tasks, resource use increases with the frequency regardless of the constraint mode. However, fixed frequency constraints significantly reduce resource usage, and fixed duty cycle constraint marginally reduces it.|

**Valid values**

|DAQmx\_Val\_Unconstrained|14708|Counter has no restrictions on pulse generation.|
| :- | :- | :- |
|DAQmx\_Val\_FixedHighFreq|14709|Pulse frequency must be above 7.63 Hz and cannot change while the task runs. In this mode, the duty cycle has 8 bits of resolution.|
|DAQmx\_Val\_FixedLowFreq|14710|Pulse frequency must be below 366.21 Hz and cannot change while the task runs. In this mode, the duty cycle has 16 bits of resolution.|
|DAQmx\_Val\_Fixed50PercentDutyCycle|14711|Pulse duty cycle must be 50 percent. The frequency can change while the task runs.|

You can get/set/reset this attribute using: 
`  `DAQmxGetChanAttribute
`  `DAQmxSetChanAttribute
`  `DAQmxResetChanAttribute
# Counter Output Data Transfer And Memory

# **DAQmx\_CO\_UseOnlyOnBrdMem**

|**Data Type**:|bool32|
| :- | :- |
|**Description**:|Specifies whether to write samples directly to the onboard memory of the device, bypassing the memory buffer. Generally, you cannot update onboard memory directly after you start the task. Onboard memory includes data FIFOs.|

You can get/set/reset this attribute using: 
`  `DAQmxGetChanAttribute
`  `DAQmxSetChanAttribute
`  `DAQmxResetChanAttribute
# **DAQmx\_CO\_DataXferMech**

|**Data Type**:|int32|
| :- | :- |
|**Description**:|Specifies the data transfer mode for the device. For buffered operations, use DMA or USB Bulk. For non-buffered operations, use Polled.|

**Valid values**

|DAQmx\_Val\_DMA|10054|Direct Memory Access. Data transfers take place independently from the application.|
| :- | :- | :- |
|DAQmx\_Val\_Interrupts|10204|Data transfers take place independently from the application. Using interrupts increases CPU usage because the CPU must service interrupt requests. Typically, you should use interrupts if the device is out of DMA channels.|
|DAQmx\_Val\_ProgrammedIO|10264|Data transfers take place when you call an NI-DAQmx Read function or an NI-DAQmx Write function.|
|DAQmx\_Val\_USBbulk|12590|Data transfers take place independently from the application using a USB bulk pipe.|

You can get/set/reset this attribute using: 
`  `DAQmxGetChanAttribute
`  `DAQmxSetChanAttribute
`  `DAQmxResetChanAttribute
# **DAQmx\_CO\_DataXferReqCond**

|**Data Type**:|int32|
| :- | :- |
|**Description**:|Specifies under what condition to transfer data from the buffer to the onboard memory of the device.|

**Valid values**

|DAQmx\_Val\_OnBrdMemEmpty|10235|Transfer data to the device only when there is no data in the onboard memory of the device.|
| :- | :- | :- |
|DAQmx\_Val\_OnBrdMemHalfFullOrLess|10239|Transfer data to the device any time the onboard memory is less than half full.|
|DAQmx\_Val\_OnBrdMemNotFull|10242|Transfer data to the device any time the onboard memory of the device is not full.|

You can get/set/reset this attribute using: 
`  `DAQmxGetChanAttribute
`  `DAQmxSetChanAttribute
`  `DAQmxResetChanAttribute
# **DAQmx\_CO\_UsbXferReqSize**

|**Data Type**:|uInt32|
| :- | :- |
|**Description**:|Specifies the maximum size of a USB transfer request in bytes. Modify this value to affect performance under different combinations of operating system and device.|

You can get/set/reset this attribute using: 
`  `DAQmxGetChanAttribute
`  `DAQmxSetChanAttribute
`  `DAQmxResetChanAttribute
# **DAQmx\_CO\_UsbXferReqCount**

|**Data Type**:|uInt32|
| :- | :- |
|**Description**:|Specifies the maximum number of simultaneous USB transfers used to stream data. Modify this value to affect performance under different combinations of operating system and device.|

You can get/set/reset this attribute using: 
`  `DAQmxGetChanAttribute
`  `DAQmxSetChanAttribute
`  `DAQmxResetChanAttribute
# **DAQmx\_CO\_MemMapEnable**

|**Data Type**:|bool32|
| :- | :- |
|**Description**:|Specifies for NI-DAQmx to map hardware registers to the memory space of the application, if possible. Normally, NI-DAQmx maps hardware registers to memory accessible only to the kernel. Mapping the registers to the memory space of the application increases performance. However, if the application accesses the memory space mapped to the registers, it can adversely affect the operation of the device and possibly result in a system crash.|

You can get/set/reset this attribute using: 
`  `DAQmxGetChanAttribute
`  `DAQmxSetChanAttribute
`  `DAQmxResetChanAttribute
# **DAQmx\_CO\_Prescaler**

|**Data Type**:|uInt32|
| :- | :- |
|**Description**:|Specifies the divisor to apply to the signal you connect to the counter source terminal. Pulse generations defined by frequency or time take this setting into account, but pulse generations defined by ticks do not. You should use a prescaler only when you connect an external signal to the counter source terminal and when that signal has a higher frequency than the fastest onboard timebase.|

You can get/set/reset this attribute using: 
`  `DAQmxGetChanAttribute
`  `DAQmxSetChanAttribute
`  `DAQmxResetChanAttribute
# **DAQmx\_CO\_RdyForNewVal**

|**Data Type**:|bool32|
| :- | :- |
|**Description**:|Indicates whether the counter is ready for new continuous pulse train values.|
|**Restrictions**:|Not Settable|

You can get this attribute using: 
`  `DAQmxGetChanAttribute

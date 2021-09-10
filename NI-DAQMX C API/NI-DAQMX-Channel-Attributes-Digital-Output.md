# Channel Attributes - Digital Output

See [how to get and set attributes](https://github.com/ni/grpc-device/wiki/NI-DAQMX-Getting-And-Setting-Attributes).

  - [**DAQmx\_DO\_OutputDriveType**](#DAQmx_DO_OutputDriveType)
  - [**DAQmx\_DO\_InvertLines**](#DAQmx_DO_InvertLines)
  - [**DAQmx\_DO\_NumLines**](#DAQmx_DO_NumLines)
  - [**DAQmx\_DO\_Tristate**](#DAQmx_DO_Tristate)
  - [**Line States**](#line_states)
    - [**DAQmx\_DO\_LineStates\_StartState**](#DAQmx_DO_LineStates_StartState)
    - [**DAQmx\_DO\_LineStates\_PausedState**](#DAQmx_DO_LineStates_PausedState)
    - [**DAQmx\_DO\_LineStates\_DoneState**](#DAQmx_DO_LineStates_DoneState)
  - [**DAQmx\_DO\_LogicFamily**](#DAQmx_DO_LogicFamily)
  - [**Overcurrent**](#overcurrent)
    - [**DAQmx\_DO\_Overcurrent\_Limit**](#DAQmx_DO_Overcurrent_Limit)
    - [**DAQmx\_DO\_Overcurrent\_AutoReenable**](#DAQmx_DO_Overcurrent_AutoReenable)
    - [**DAQmx\_DO\_Overcurrent\_ReenablePeriod**](#DAQmx_DO_Overcurrent_ReenablePeriod)
  - [**General Properties**](#digital_output_general_properties)
    - [**Advanced**](#digital_output_advanced)
      - [**Data Transfer And Memory**](#digital_output_data_transfer_and_memory)
        - [**DAQmx\_DO\_UseOnlyOnBrdMem**](#DAQmx_DO_UseOnlyOnBrdMem)
        - [**DAQmx\_DO\_DataXferMech**](#DAQmx_DO_DataXferMech)
        - [**DAQmx\_DO\_DataXferReqCond**](#DAQmx_DO_DataXferReqCond)
        - [**DAQmx\_DO\_UsbXferReqSize**](#DAQmx_DO_UsbXferReqSize)
        - [**DAQmx\_DO\_UsbXferReqCount**](#DAQmx_DO_UsbXferReqCount)
        - [**DAQmx\_DO\_MemMapEnable**](#DAQmx_DO_MemMapEnable)
      - [**DAQmx\_DO\_GenerateOn**](#DAQmx_DO_GenerateOn)

# **DAQmx\_DO\_OutputDriveType**

|**Data Type**:|int32|
| :- | :- |
|**Description**:|Specifies the drive type for digital output channels.|

**Valid values**

|DAQmx\_Val\_ActiveDrive|12573|Drive the output pin to approximately 0 V for logic low and +3.3 V or +5 V, depending on the device, for logic high.|
| :- | :- | :- |
|DAQmx\_Val\_OpenCollector|12574|Drive the output pin to 0 V for logic low. For logic high, the output driver assumes a high-impedance state and does not drive a voltage.|

You can get/set/reset this attribute using: 
`  `DAQmxGetChanAttribute
`  `DAQmxSetChanAttribute
`  `DAQmxResetChanAttribute
# **DAQmx\_DO\_InvertLines**

|**Data Type**:|bool32|
| :- | :- |
|**Description**:|Specifies whether to invert the lines in the channel. If you set this property to TRUE, the lines are at high logic when off and at low logic when on.|

You can get/set/reset this attribute using: 
`  `DAQmxGetChanAttribute
`  `DAQmxSetChanAttribute
`  `DAQmxResetChanAttribute
# **DAQmx\_DO\_NumLines**

|**Data Type**:|uInt32|
| :- | :- |
|**Description**:|Indicates the number of digital lines in the channel.|
|**Restrictions**:|Not Settable|

You can get this attribute using: 
`  `DAQmxGetChanAttribute
# **DAQmx\_DO\_Tristate**

|**Data Type**:|bool32|
| :- | :- |
|**Description**:|Specifies whether to stop driving the channel and set it to a high-impedance state. You must commit the task for this setting to take effect.|

You can get/set/reset this attribute using: 
`  `DAQmxGetChanAttribute
`  `DAQmxSetChanAttribute
`  `DAQmxResetChanAttribute
# Line States

# **DAQmx\_DO\_LineStates\_StartState**

|**Data Type**:|int32|
| :- | :- |
|**Description**:|Specifies the state of the lines in a digital output task when the task starts.|

**Valid values**

|DAQmx\_Val\_High|10192|Logic high.|
| :- | :- | :- |
|DAQmx\_Val\_Low|10214|Logic low.|
|DAQmx\_Val\_Tristate|10310|High-impedance state. You can select this state only on devices with bidirectional lines. You cannot select this state for dedicated digital output lines. On some devices, you can select this value only for entire ports.|
|DAQmx\_Val\_NoChange|10160|Do not change the state of the lines. On some devices, you can select this value only for entire ports.|

You can get/set/reset this attribute using: 
`  `DAQmxGetChanAttribute
`  `DAQmxSetChanAttribute
`  `DAQmxResetChanAttribute
# **DAQmx\_DO\_LineStates\_PausedState**

|**Data Type**:|int32|
| :- | :- |
|**Description**:|Specifies the state of the lines in a digital output task when the task pauses.|

**Valid values**

|DAQmx\_Val\_High|10192|Logic high.|
| :- | :- | :- |
|DAQmx\_Val\_Low|10214|Logic low.|
|DAQmx\_Val\_Tristate|10310|High-impedance state. You can select this state only on devices with bidirectional lines. You cannot select this state for dedicated digital output lines. On some devices, you can select this value only for entire ports.|
|DAQmx\_Val\_NoChange|10160|Do not change the state of the lines. On some devices, you can select this value only for entire ports.|

You can get/set/reset this attribute using: 
`  `DAQmxGetChanAttribute
`  `DAQmxSetChanAttribute
`  `DAQmxResetChanAttribute
# **DAQmx\_DO\_LineStates\_DoneState**

|**Data Type**:|int32|
| :- | :- |
|**Description**:|Specifies the state of the lines in a digital output task when the task completes execution.|

**Valid values**

|DAQmx\_Val\_High|10192|Logic high.|
| :- | :- | :- |
|DAQmx\_Val\_Low|10214|Logic low.|
|DAQmx\_Val\_Tristate|10310|High-impedance state. You can select this state only on devices with bidirectional lines. You cannot select this state for dedicated digital output lines. On some devices, you can select this value only for entire ports.|
|DAQmx\_Val\_NoChange|10160|Do not change the state of the lines. On some devices, you can select this value only for entire ports.|

You can get/set/reset this attribute using: 
`  `DAQmxGetChanAttribute
`  `DAQmxSetChanAttribute
`  `DAQmxResetChanAttribute
# **DAQmx\_DO\_LogicFamily**

|**Data Type**:|int32|
| :- | :- |
|**Description**:|Specifies the logic family to use for generation. A logic family corresponds to voltage thresholds that are compatible with a group of voltage standards. Refer to the device documentation for information on the logic high and logic low voltages for these logic families.|

**Valid values**

|DAQmx\_Val\_2point5V|14620|Compatible with 2.5 V CMOS signals.|
| :- | :- | :- |
|DAQmx\_Val\_3point3V|14621|Compatible with LVTTL signals.|
|DAQmx\_Val\_5V|14619|Compatible with TTL and 5 V CMOS signals.|

You can get/set/reset this attribute using: 
`  `DAQmxGetChanAttribute
`  `DAQmxSetChanAttribute
`  `DAQmxResetChanAttribute
# Overcurrent

# **DAQmx\_DO\_Overcurrent\_Limit**

|**Data Type**:|float64|
| :- | :- |
|**Description**:|Specifies the current threshold in Amperes for the channel. A value of 0 means the channel observes no limit. Devices can monitor only a finite number of current thresholds simultaneously. If you attempt to monitor additional thresholds, NI-DAQmx returns an error.|

You can get/set/reset this attribute using: 
`  `DAQmxGetChanAttribute
`  `DAQmxSetChanAttribute
`  `DAQmxResetChanAttribute
# **DAQmx\_DO\_Overcurrent\_AutoReenable**

|**Data Type**:|bool32|
| :- | :- |
|**Description**:|Specifies whether to automatically reenable channels after they no longer exceed the current limit specified by [DAQmx_DO_Overcurrent_Limit](#chmtopic297).|

You can get/set/reset this attribute using: 
`  `DAQmxGetChanAttribute
`  `DAQmxSetChanAttribute
`  `DAQmxResetChanAttribute
# **DAQmx\_DO\_Overcurrent\_ReenablePeriod**

|**Data Type**:|float64|
| :- | :- |
|**Description**:|Specifies the delay in seconds between the time a channel no longer exceeds the current limit and the reactivation of that channel, if [DAQmx_DO_Overcurrent_AutoReenable](#chmtopic298) is TRUE.|

You can get/set/reset this attribute using: 
`  `DAQmxGetChanAttribute
`  `DAQmxSetChanAttribute
`  `DAQmxResetChanAttribute
# Digital Output General Properties

# Digital Output Advanced

# Digital Output Data Transfer And Memory

# **DAQmx\_DO\_UseOnlyOnBrdMem**

|**Data Type**:|bool32|
| :- | :- |
|**Description**:|Specifies whether to write samples directly to the onboard memory of the device, bypassing the memory buffer. Generally, you cannot update onboard memory after you start the task. Onboard memory includes data FIFOs.|

You can get/set/reset this attribute using: 
`  `DAQmxGetChanAttribute
`  `DAQmxSetChanAttribute
`  `DAQmxResetChanAttribute
# **DAQmx\_DO\_DataXferMech**

|**Data Type**:|int32|
| :- | :- |
|**Description**:|Specifies the data transfer mode for the device.|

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
# **DAQmx\_DO\_DataXferReqCond**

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
# **DAQmx\_DO\_UsbXferReqSize**

|**Data Type**:|uInt32|
| :- | :- |
|**Description**:|Specifies the maximum size of a USB transfer request in bytes. Modify this value to affect performance under different combinations of operating system and device.|

You can get/set/reset this attribute using: 
`  `DAQmxGetChanAttribute
`  `DAQmxSetChanAttribute
`  `DAQmxResetChanAttribute
# **DAQmx\_DO\_UsbXferReqCount**

|**Data Type**:|uInt32|
| :- | :- |
|**Description**:|Specifies the maximum number of simultaneous USB transfers used to stream data. Modify this value to affect performance under different combinations of operating system and device.|

You can get/set/reset this attribute using: 
`  `DAQmxGetChanAttribute
`  `DAQmxSetChanAttribute
`  `DAQmxResetChanAttribute
# **DAQmx\_DO\_MemMapEnable**

|**Data Type**:|bool32|
| :- | :- |
|**Description**:|Specifies for NI-DAQmx to map hardware registers to the memory space of the application, if possible. Normally, NI-DAQmx maps hardware registers to memory accessible only to the kernel. Mapping the registers to the memory space of the application increases performance. However, if the application accesses the memory space mapped to the registers, it can adversely affect the operation of the device and possibly result in a system crash.|

You can get/set/reset this attribute using: 
`  `DAQmxGetChanAttribute
`  `DAQmxSetChanAttribute
`  `DAQmxResetChanAttribute
# **DAQmx\_DO\_GenerateOn**

|**Data Type**:|int32|
| :- | :- |
|**Description**:|Specifies on which edge of the sample clock to generate samples.|

**Valid values**

|DAQmx\_Val\_SampClkActiveEdge|14617|Active edges.|
| :- | :- | :- |
|DAQmx\_Val\_SampClkInactiveEdge|14618|Inactive edges.|

You can get/set/reset this attribute using: 
`  `DAQmxGetChanAttribute
`  `DAQmxSetChanAttribute
`  `DAQmxResetChanAttribute

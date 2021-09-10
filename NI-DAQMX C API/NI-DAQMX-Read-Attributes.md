# Read Attributes

See [how to get and set attributes](https://github.com/ni/grpc-device/wiki/NI-DAQMX-Getting-And-Setting-Attributes).

  - [**DAQmx\_Read\_RelativeTo**](#DAQmx_Read_RelativeTo)
  - [**DAQmx\_Read\_Offset**](#DAQmx_Read_Offset)
  - [**DAQmx\_Read\_ChannelsToRead**](#DAQmx_Read_ChannelsToRead)
  - [**DAQmx\_Read\_ReadAllAvailSamp**](#DAQmx_Read_ReadAllAvailSamp)
  - [**DAQmx\_Read\_AutoStart**](#DAQmx_Read_AutoStart)
  - [**DAQmx\_Read\_OverWrite**](#DAQmx_Read_OverWrite)
  - [**Logging**](#logging)
    - [**DAQmx\_Logging\_FilePath**](#DAQmx_Logging_FilePath)
    - [**DAQmx\_Logging\_Mode**](#DAQmx_Logging_Mode)
    - [**Tdms**](#tdms)
      - [**DAQmx\_Logging\_TDMS\_GroupName**](#DAQmx_Logging_TDMS_GroupName)
      - [**DAQmx\_Logging\_TDMS\_Operation**](#DAQmx_Logging_TDMS_Operation)
    - [**DAQmx\_Logging\_Pause**](#DAQmx_Logging_Pause)
    - [**DAQmx\_Logging\_SampsPerFile**](#DAQmx_Logging_SampsPerFile)
    - [**DAQmx\_Logging\_FileWriteSize**](#DAQmx_Logging_FileWriteSize)
    - [**DAQmx\_Logging\_FilePreallocationSize**](#DAQmx_Logging_FilePreallocationSize)
  - [**Status**](#status)
    - [**DAQmx\_Read\_CurrReadPos**](#DAQmx_Read_CurrReadPos)
    - [**DAQmx\_Read\_AvailSampPerChan**](#DAQmx_Read_AvailSampPerChan)
    - [**DAQmx\_Read\_TotalSampPerChanAcquired**](#DAQmx_Read_TotalSampPerChanAcquired)
    - [**Common Mode Range Error**](#common_mode_range_error)
      - [**DAQmx\_Read\_CommonModeRangeErrorChansExist**](#DAQmx_Read_CommonModeRangeErrorChansExist)
      - [**DAQmx\_Read\_CommonModeRangeErrorChans**](#DAQmx_Read_CommonModeRangeErrorChans)
    - [**Excitation Fault**](#excitation_fault)
      - [**DAQmx\_Read\_ExcitFaultChansExist**](#DAQmx_Read_ExcitFaultChansExist)
      - [**DAQmx\_Read\_ExcitFaultChans**](#DAQmx_Read_ExcitFaultChans)
    - [**Overcurrent**](#overcurrent)
      - [**DAQmx\_Read\_OvercurrentChansExist**](#DAQmx_Read_OvercurrentChansExist)
      - [**DAQmx\_Read\_OvercurrentChans**](#DAQmx_Read_OvercurrentChans)
    - [**Overtemperature**](#overtemperature)
      - [**DAQmx\_Read\_OvertemperatureChansExist**](#DAQmx_Read_OvertemperatureChansExist)
      - [**DAQmx\_Read\_OvertemperatureChans**](#DAQmx_Read_OvertemperatureChans)
    - [**Open Channels**](#open_channels)
      - [**DAQmx\_Read\_OpenChansExist**](#DAQmx_Read_OpenChansExist)
      - [**DAQmx\_Read\_OpenChans**](#DAQmx_Read_OpenChans)
      - [**DAQmx\_Read\_OpenChansDetails**](#DAQmx_Read_OpenChansDetails)
    - [**Open Current Loop**](#open_current_loop)
      - [**DAQmx\_Read\_OpenCurrentLoopChansExist**](#DAQmx_Read_OpenCurrentLoopChansExist)
      - [**DAQmx\_Read\_OpenCurrentLoopChans**](#DAQmx_Read_OpenCurrentLoopChans)
    - [**Open Thermocouple**](#open_thermocouple)
      - [**DAQmx\_Read\_OpenThrmcplChansExist**](#DAQmx_Read_OpenThrmcplChansExist)
      - [**DAQmx\_Read\_OpenThrmcplChans**](#DAQmx_Read_OpenThrmcplChans)
    - [**Overload**](#overload)
      - [**DAQmx\_Read\_OverloadedChansExist**](#DAQmx_Read_OverloadedChansExist)
      - [**DAQmx\_Read\_OverloadedChans**](#DAQmx_Read_OverloadedChans)
    - [**Input Limits Fault**](#input_limits_fault)
      - [**DAQmx\_Read\_InputLimitsFaultChansExist**](#DAQmx_Read_InputLimitsFaultChansExist)
      - [**DAQmx\_Read\_InputLimitsFaultChans**](#DAQmx_Read_InputLimitsFaultChans)
    - [**Phase-Locked Loop**](#phase-locked_loop)
      - [**DAQmx\_Read\_PLL\_UnlockedChansExist**](#DAQmx_Read_PLL_UnlockedChansExist)
      - [**DAQmx\_Read\_PLL\_UnlockedChans**](#DAQmx_Read_PLL_UnlockedChans)
    - [**Power Supply Fault**](#power_supply_fault)
      - [**DAQmx\_Read\_PowerSupplyFaultChansExist**](#DAQmx_Read_PowerSupplyFaultChansExist)
      - [**DAQmx\_Read\_PowerSupplyFaultChans**](#DAQmx_Read_PowerSupplyFaultChans)
    - [**Synchronization**](#synchronization)
      - [**DAQmx\_Read\_Sync\_UnlockedChansExist**](#DAQmx_Read_Sync_UnlockedChansExist)
      - [**DAQmx\_Read\_Sync\_UnlockedChans**](#DAQmx_Read_Sync_UnlockedChans)
    - [**Accessory**](#accessory)
      - [**DAQmx\_Read\_AccessoryInsertionOrRemovalDetected**](#DAQmx_Read_AccessoryInsertionOrRemovalDetected)
      - [**DAQmx\_Read\_DevsWithInsertedOrRemovedAccessories**](#DAQmx_Read_DevsWithInsertedOrRemovedAccessories)
    - [**Advanced**](#status_advanced)
      - [**Changedetection**](#changedetection)
        - [**DAQmx\_Read\_ChangeDetect\_HasOverflowed**](#DAQmx_Read_ChangeDetect_HasOverflowed)
  - [**Advanced**](#advanced)
    - [**DAQmx\_Read\_RawDataWidth**](#DAQmx_Read_RawDataWidth)
    - [**DAQmx\_Read\_NumChans**](#DAQmx_Read_NumChans)
    - [**Digital Input**](#digital_input)
      - [**DAQmx\_Read\_DigitalLines\_BytesPerChan**](#DAQmx_Read_DigitalLines_BytesPerChan)
    - [**DAQmx\_Read\_WaitMode**](#DAQmx_Read_WaitMode)
    - [**DAQmx\_Read\_SleepTime**](#DAQmx_Read_SleepTime)
# **DAQmx\_Read\_RelativeTo**

|**Data Type**:|int32|
| :- | :- |
|**Description**:|Specifies the point in the buffer at which to begin a read operation. If you also specify an offset with [DAQmx_Read_Offset](#chmtopic789), the read operation begins at that offset relative to the point you select with this property. The default value is DAQmx\_Val\_CurrReadPos unless you configure a Reference Trigger for the task. If you configure a Reference Trigger, the default value is DAQmx\_Val\_FirstPretrigSamp.|

**Valid values**

|DAQmx\_Val\_FirstSample|10424|Start reading samples relative to the first sample acquired.|
| :- | :- | :- |
|DAQmx\_Val\_CurrReadPos|10425|Start reading samples relative to the last sample returned by the previous read. For the first read operation, this position is the first sample acquired or the first pretrigger sample if you configured a reference trigger for the task.|
|DAQmx\_Val\_RefTrig|10426|Start reading samples relative to the first sample after the reference trigger occurred.|
|DAQmx\_Val\_FirstPretrigSamp|10427|Start reading samples relative to the first pretrigger sample. You specify the number of pretrigger samples to acquire when you configure a reference trigger.|
|DAQmx\_Val\_MostRecentSamp|10428|Start reading samples relative to the next sample acquired. For example, use this value and set [DAQmx_Read_Offset](#chmtopic789) to -1 to read the last sample acquired.|

You can get/set/reset this attribute using: 
`  `DAQmxGetReadAttribute
`  `DAQmxSetReadAttribute
`  `DAQmxResetReadAttribute
# **DAQmx\_Read\_Offset**

|**Data Type**:|int32|
| :- | :- |
|**Description**:|Specifies an offset in samples per channel at which to begin a read operation. This offset is relative to the location you specify with [DAQmx_Read_RelativeTo](#chmtopic788).|

You can get/set/reset this attribute using: 
`  `DAQmxGetReadAttribute
`  `DAQmxSetReadAttribute
`  `DAQmxResetReadAttribute
# **DAQmx\_Read\_ChannelsToRead**

|**Data Type**:|char\*|
| :- | :- |
|**Description**:|Specifies a subset of channels in the task from which to read.|

You can get/set/reset this attribute using: 
`  `DAQmxGetReadAttribute
`  `DAQmxSetReadAttribute
`  `DAQmxResetReadAttribute
# **DAQmx\_Read\_ReadAllAvailSamp**

|**Data Type**:|bool32|
| :- | :- |
|**Description**:|Specifies whether subsequent read operations read all samples currently available in the buffer or wait for the buffer to become full before reading. NI-DAQmx uses this setting for finite acquisitions and only when the number of samples to read is -1. For continuous acquisitions when the number of samples to read is -1, a read operation always reads all samples currently available in the buffer.|

You can get/set/reset this attribute using: 
`  `DAQmxGetReadAttribute
`  `DAQmxSetReadAttribute
`  `DAQmxResetReadAttribute
# **DAQmx\_Read\_AutoStart**

|**Data Type**:|bool32|
| :- | :- |
|**Description**:|Specifies if an NI-DAQmx Read function automatically starts the task if you did not start the task explicitly by using DAQmxStartTask(). The default value is TRUE. When an NI-DAQmx Read function starts a finite acquisition task, it also stops the task after reading the last sample.|

You can get/set/reset this attribute using: 
`  `DAQmxGetReadAttribute
`  `DAQmxSetReadAttribute
`  `DAQmxResetReadAttribute
# **DAQmx\_Read\_OverWrite**

|**Data Type**:|int32|
| :- | :- |
|**Description**:|Specifies whether to overwrite samples in the buffer that you have not yet read.|

**Valid values**

|DAQmx\_Val\_OverwriteUnreadSamps|10252|When an acquisition encounters unread data in the buffer, the acquisition continues and overwrites the unread samples with new ones. You can read the new samples by setting [DAQmx_Read_RelativeTo](#chmtopic788) to DAQmx\_Val\_MostRecentSamp and setting [DAQmx_Read_Offset](#chmtopic789) to the appropriate number of samples.|
| :- | :- | :- |
|DAQmx\_Val\_DoNotOverwriteUnreadSamps|10159|The acquisition stops when it encounters a sample in the buffer that you have not read.|

You can get/set/reset this attribute using: 
`  `DAQmxGetReadAttribute
`  `DAQmxSetReadAttribute
`  `DAQmxResetReadAttribute
# Logging

# **DAQmx\_Logging\_FilePath**

|**Data Type**:|char\*|
| :- | :- |
|**Description**:|Specifies the path to the TDMS file to which you want to log data. If the file path is changed while the task is running, this takes effect on the next sample interval (if Logging.SampsPerFile has been set) or when DAQmx Start New File is called. New file paths can be specified by ending with "\" or "/". Files created after specifying a new file path retain the same name and numbering sequence.|

You can get/set/reset this attribute using: 
`  `DAQmxGetReadAttribute
`  `DAQmxSetReadAttribute
`  `DAQmxResetReadAttribute
# **DAQmx\_Logging\_Mode**

|**Data Type**:|int32|
| :- | :- |
|**Description**:|Specifies whether to enable logging and whether to allow reading data while logging. Log mode allows for the best performance. However, you cannot read data while logging if you specify this mode. If you want to read data while logging, specify Log and Read mode.|

**Valid values**

|DAQmx\_Val\_Off|10231|Disable logging for the task.|
| :- | :- | :- |
|DAQmx\_Val\_Log|15844|Enable logging for the task. You cannot read data using an NI-DAQmx Read function when using this mode. If you require access to the data, read from the TDMS file.|
|DAQmx\_Val\_LogAndRead|15842|Enable both logging and reading data for the task. You must use an NI-DAQmx Read function to read samples for NI-DAQmx to stream them to disk.|

You can get/set/reset this attribute using: 
`  `DAQmxGetReadAttribute
`  `DAQmxSetReadAttribute
`  `DAQmxResetReadAttribute
# Tdms

# **DAQmx\_Logging\_TDMS\_GroupName**

|**Data Type**:|char\*|
| :- | :- |
|**Description**:|Specifies the name of the group to create within the TDMS file for data from this task. If you append data to an existing file and the specified group already exists, NI-DAQmx appends a number symbol and a number to the group name, incrementing that number until finding a group name that does not exist. For example, if you specify a group name of Voltage Task, and that group already exists, NI-DAQmx assigns the group name Voltage Task #1, then Voltage Task #2.|

You can get/set/reset this attribute using: 
`  `DAQmxGetReadAttribute
`  `DAQmxSetReadAttribute
`  `DAQmxResetReadAttribute
# **DAQmx\_Logging\_TDMS\_Operation**

|**Data Type**:|int32|
| :- | :- |
|**Description**:|Specifies how to open the TDMS file.|

**Valid values**

|DAQmx\_Val\_Open|10437|Open an existing TDMS file, and append data to that file. If the file does not exist, NI-DAQmx returns an error.|
| :- | :- | :- |
|DAQmx\_Val\_OpenOrCreate|15846|Open an existing TDMS file, and append data to that file. If the file does not exist, NI-DAQmx creates a new TDMS file.|
|DAQmx\_Val\_CreateOrReplace|15847|Create a new TDMS file, or replace an existing TDMS file.|
|DAQmx\_Val\_Create|15848|Create a new TDMS file. If the file already exists, NI-DAQmx returns an error.|

You can get/set/reset this attribute using: 
`  `DAQmxGetReadAttribute
`  `DAQmxSetReadAttribute
`  `DAQmxResetReadAttribute
# **DAQmx\_Logging\_Pause**

|**Data Type**:|bool32|
| :- | :- |
|**Description**:|Specifies whether logging is paused while a task is executing. If [DAQmx_Logging_Mode](#chmtopic795) is set to Log and Read mode, this value is taken into consideration on the next call to DAQmx Read, where data is written to disk. If [DAQmx_Logging_Mode](#chmtopic795) is set to Log Only mode, this value is taken into consideration the next time that data is written to disk. A new TDMS group is written when logging is resumed from a paused state.|

You can get/set/reset this attribute using: 
`  `DAQmxGetReadAttribute
`  `DAQmxSetReadAttribute
`  `DAQmxResetReadAttribute
# **DAQmx\_Logging\_SampsPerFile**

|**Data Type**:|uInt64|
| :- | :- |
|**Description**:|Specifies how many samples to write to each file. When the file reaches the number of samples specified, a new file is created with the naming convention of <filename>\_####.tdms, where #### starts at 0001 and increments automatically with each new file. For example, if the file specified is C:\data.tdms, the next file name used is C:\data\_0001.tdms. To disable file spanning behavior, set this attribute to 0. If [DAQmx_Logging_FilePath](#chmtopic794) is changed while this attribute is set, the new file path takes effect on the next file created.|

You can get/set/reset this attribute using: 
`  `DAQmxGetReadAttribute
`  `DAQmxSetReadAttribute
`  `DAQmxResetReadAttribute
# **DAQmx\_Logging\_FileWriteSize**

|**Data Type**:|uInt32|
| :- | :- |
|**Description**:|Specifies the size, in samples, in which data will be written to disk. The size must be evenly divisible by the volume sector size, in bytes.|

You can get/set/reset this attribute using: 
`  `DAQmxGetReadAttribute
`  `DAQmxSetReadAttribute
`  `DAQmxResetReadAttribute
# **DAQmx\_Logging\_FilePreallocationSize**

|**Data Type**:|uInt64|
| :- | :- |
|**Description**:|Specifies a size in samples to be used to pre-allocate space on disk. Pre-allocation can improve file I/O performance, especially in situations where multiple files are being written to disk. For finite tasks, the default behavior is to pre-allocate the file based on the number of samples you configure the task to acquire.|

You can get/set/reset this attribute using: 
`  `DAQmxGetReadAttribute
`  `DAQmxSetReadAttribute
`  `DAQmxResetReadAttribute
# Status

# **DAQmx\_Read\_CurrReadPos**

|**Data Type**:|uInt64|
| :- | :- |
|**Description**:|Indicates in samples per channel the current position in the buffer.|
|**Restrictions**:|Not Settable|

You can get this attribute using: 
`  `DAQmxGetReadAttribute
# **DAQmx\_Read\_AvailSampPerChan**

|**Data Type**:|uInt32|
| :- | :- |
|**Description**:|Indicates the number of samples available to read per channel. This value is the same for all channels in the task.|
|**Restrictions**:|Not Settable|

You can get this attribute using: 
`  `DAQmxGetReadAttribute
# **DAQmx\_Read\_TotalSampPerChanAcquired**

|**Data Type**:|uInt64|
| :- | :- |
|**Description**:|Indicates the total number of samples acquired by each channel. NI-DAQmx returns a single value because this value is the same for all channels. For retriggered acquisitions, this value is the cumulative number of samples across all retriggered acquisitions.|
|**Restrictions**:|Not Settable|

You can get this attribute using: 
`  `DAQmxGetReadAttribute
# Common Mode Range Error

# **DAQmx\_Read\_CommonModeRangeErrorChansExist**

|**Data Type**:|bool32|
| :- | :- |
|**Description**:|Indicates if the device(s) detected a common mode range violation for any virtual channel in the task. Common mode range violation occurs when the voltage of either the positive terminal or negative terminal to ground are out of range. Reading this property clears the common mode range violation status for all channels in the task. You must read this property before you read [DAQmx_Read_CommonModeRangeErrorChans](#chmtopic806). Otherwise, you will receive an error.|
|**Restrictions**:|Not Settable|

You can get this attribute using: 
`  `DAQmxGetReadAttribute
# **DAQmx\_Read\_CommonModeRangeErrorChans**

|**Data Type**:|char\*|
| :- | :- |
|**Description**:|Indicates a list of names of any virtual channels in the task for which the device(s) detected a common mode range violation. You must read [DAQmx_Read_CommonModeRangeErrorChansExist](#chmtopic805) before you read this property. Otherwise, you will receive an error.|
|**Restrictions**:|Not Settable|

You can get this attribute using: 
`  `DAQmxGetReadAttribute
# Excitation Fault

# **DAQmx\_Read\_ExcitFaultChansExist**

|**Data Type**:|bool32|
| :- | :- |
|**Description**:|Indicates if the device(s) detected an excitation fault condition for any virtual channel in the task. Reading this property clears the excitation fault status for all channels in the task. You must read this property before you read [DAQmx_Read_ExcitFaultChans](#chmtopic808). Otherwise, you will receive an error.|
|**Restrictions**:|Not Settable|

You can get this attribute using: 
`  `DAQmxGetReadAttribute
# **DAQmx\_Read\_ExcitFaultChans**

|**Data Type**:|char\*|
| :- | :- |
|**Description**:|Indicates a list of names of any virtual channels in the task for which the device(s) detected an excitation fault condition. You must read [DAQmx_Read_ExcitFaultChansExist](#chmtopic807) before you read this property. Otherwise, you will receive an error.|
|**Restrictions**:|Not Settable|

You can get this attribute using: 
`  `DAQmxGetReadAttribute
# Overcurrent

# **DAQmx\_Read\_OvercurrentChansExist**

|**Data Type**:|bool32|
| :- | :- |
|**Description**:|Indicates if the device(s) detected an overcurrent condition for any virtual channel in the task. Reading this property clears the overcurrent status for all channels in the task. You must read this property before you read [DAQmx_Read_OvercurrentChans](#chmtopic810). Otherwise, you will receive an error.|
|**Restrictions**:|Not Settable|

You can get this attribute using: 
`  `DAQmxGetReadAttribute
# **DAQmx\_Read\_OvercurrentChans**

|**Data Type**:|char\*|
| :- | :- |
|**Description**:|Indicates a list of names of any virtual channels in the task for which the device(s) detected an overcurrent condition. You must read [DAQmx_Read_OvercurrentChansExist](#chmtopic809) before you read this property. Otherwise, you will receive an error. On some devices, you must restart the task for all overcurrent channels to recover.|
|**Restrictions**:|Not Settable|

You can get this attribute using: 
`  `DAQmxGetReadAttribute
# Overtemperature

# **DAQmx\_Read\_OvertemperatureChansExist**

|**Data Type**:|bool32|
| :- | :- |
|**Description**:|Indicates if the device(s) detected an overtemperature condition in any virtual channel in the task. Reading this property clears the overtemperature status for all channels in the task. You must read this property before you read [DAQmx_Read_OvertemperatureChans](#chmtopic812). Otherwise, you will receive an error.|
|**Restrictions**:|Not Settable|

You can get this attribute using: 
`  `DAQmxGetReadAttribute
# **DAQmx\_Read\_OvertemperatureChans**

|**Data Type**:|char\*|
| :- | :- |
|**Description**:|Indicates a list of names of any overtemperature virtual channels. You must read [DAQmx_Read_OvertemperatureChansExist](#chmtopic811) before you read this property. Otherwise, you will receive an error.|
|**Restrictions**:|Not Settable|

You can get this attribute using: 
`  `DAQmxGetReadAttribute
# Open Channels

# **DAQmx\_Read\_OpenChansExist**

|**Data Type**:|bool32|
| :- | :- |
|**Description**:|Indicates if the device or devices detected an open channel condition in any virtual channel in the task. Reading this property clears the open channel status for all channels in this task. You must read this property before you read [DAQmx_Read_OpenChans](#chmtopic814). Otherwise, you will receive an error.|
|**Restrictions**:|Not Settable|

You can get this attribute using: 
`  `DAQmxGetReadAttribute
# **DAQmx\_Read\_OpenChans**

|**Data Type**:|char\*|
| :- | :- |
|**Description**:|Indicates a list of names of any open virtual channels. You must read [DAQmx_Read_OpenChansExist](#chmtopic813) before you read this property. Otherwise you will receive an error.|
|**Restrictions**:|Not Settable|

You can get this attribute using: 
`  `DAQmxGetReadAttribute
# **DAQmx\_Read\_OpenChansDetails**

|**Data Type**:|char\*|
| :- | :- |
|**Description**:|Indicates a list of details of any open virtual channels. You must read [DAQmx_Read_OpenChansExist](#chmtopic813) before you read this property. Otherwise you will receive an error.|
|**Restrictions**:|Not Settable|

You can get this attribute using: 
`  `DAQmxGetReadAttribute
# Open Current Loop

# **DAQmx\_Read\_OpenCurrentLoopChansExist**

|**Data Type**:|bool32|
| :- | :- |
|**Description**:|Indicates if the device(s) detected an open current loop for any virtual channel in the task. Reading this property clears the open current loop status for all channels in the task. You must read this property before you read [DAQmx_Read_OpenCurrentLoopChans](#chmtopic817). Otherwise, you will receive an error.|
|**Restrictions**:|Not Settable|

You can get this attribute using: 
`  `DAQmxGetReadAttribute
# **DAQmx\_Read\_OpenCurrentLoopChans**

|**Data Type**:|char\*|
| :- | :- |
|**Description**:|Indicates a list of names of any virtual channels in the task for which the device(s) detected an open current loop. You must read [DAQmx_Read_OpenCurrentLoopChansExist](#chmtopic816) before you read this property. Otherwise, you will receive an error.|
|**Restrictions**:|Not Settable|

You can get this attribute using: 
`  `DAQmxGetReadAttribute
# Open Thermocouple

# **DAQmx\_Read\_OpenThrmcplChansExist**

|**Data Type**:|bool32|
| :- | :- |
|**Description**:|Indicates if the device(s) detected an open thermocouple connected to any virtual channel in the task. Reading this property clears the open thermocouple status for all channels in the task. You must read this property before you read [DAQmx_Read_OpenThrmcplChans](#chmtopic819). Otherwise, you will receive an error.|
|**Restrictions**:|Not Settable|

You can get this attribute using: 
`  `DAQmxGetReadAttribute
# **DAQmx\_Read\_OpenThrmcplChans**

|**Data Type**:|char\*|
| :- | :- |
|**Description**:|Indicates a list of names of any virtual channels in the task for which the device(s) detected an open thermcouple. You must read [DAQmx_Read_OpenThrmcplChansExist](#chmtopic818) before you read this property. Otherwise, you will receive an error.|
|**Restrictions**:|Not Settable|

You can get this attribute using: 
`  `DAQmxGetReadAttribute
# Overload

# **DAQmx\_Read\_OverloadedChansExist**

|**Data Type**:|bool32|
| :- | :- |
|**Description**:|Indicates if the device(s) detected an overload in any virtual channel in the task. Reading this property clears the overload status for all channels in the task. You must read this property before you read [DAQmx_Read_OverloadedChans](#chmtopic821). Otherwise, you will receive an error.|
|**Restrictions**:|Not Settable|

You can get this attribute using: 
`  `DAQmxGetReadAttribute
# **DAQmx\_Read\_OverloadedChans**

|**Data Type**:|char\*|
| :- | :- |
|**Description**:|Indicates a list of names of any overloaded virtual channels in the task. You must read [DAQmx_Read_OverloadedChansExist](#chmtopic820) before you read this property. Otherwise, you will receive an error.|
|**Restrictions**:|Not Settable|

You can get this attribute using: 
`  `DAQmxGetReadAttribute
# Input Limits Fault

# **DAQmx\_Read\_InputLimitsFaultChansExist**

|**Data Type**:|bool32|
| :- | :- |
|**Description**:|Indicates if the device or devices detected a sample that was outside the upper or lower limits configured for each channel in the task. Reading this property clears the input limits fault channel status for all channels in the task. You must read this property before you read [DAQmx_Read_InputLimitsFaultChans](#chmtopic823). Otherwise, you will receive an error. Note: Fault detection applies to both positive and negative inputs. For instance, if you specify a lower limit of 2 mA and an upper limit of 12 mA, NI-DAQmx detects a fault at 15 mA and -15 mA, but not at -6 mA because it is in the range of -12 mA to -2 mA.|
|**Restrictions**:|Not Settable|

You can get this attribute using: 
`  `DAQmxGetReadAttribute
# **DAQmx\_Read\_InputLimitsFaultChans**

|**Data Type**:|char\*|
| :- | :- |
|**Description**:|Indicates the virtual channels that have detected samples outside the upper or lower limits configured for each channel in the task. You must read [DAQmx_Read_InputLimitsFaultChansExist](#chmtopic822) before you read this property. Otherwise, you will receive an error.|
|**Restrictions**:|Not Settable|

You can get this attribute using: 
`  `DAQmxGetReadAttribute
# Phase-Locked Loop

# **DAQmx\_Read\_PLL\_UnlockedChansExist**

|**Data Type**:|bool32|
| :- | :- |
|**Description**:|Indicates whether the PLL is currently locked, or whether it became unlocked during the previous acquisition. Devices may report PLL Unlock either during acquisition or after acquisition.|
|**Restrictions**:|Not Settable|

You can get this attribute using: 
`  `DAQmxGetReadAttribute
# **DAQmx\_Read\_PLL\_UnlockedChans**

|**Data Type**:|char\*|
| :- | :- |
|**Description**:|Indicates the channels that had their PLLs unlock.|
|**Restrictions**:|Not Settable|

You can get this attribute using: 
`  `DAQmxGetReadAttribute
# Power Supply Fault

# **DAQmx\_Read\_PowerSupplyFaultChansExist**

|**Data Type**:|bool32|
| :- | :- |
|**Description**:|Indicates if the device or devices detected a power supply fault condition in any virtual channel in the task. Reading this property clears the power supply fault status for all channels in this task. You must read this property before you read [DAQmx_Read_PowerSupplyFaultChans](#chmtopic827). Otherwise, you will receive an error.|
|**Restrictions**:|Not Settable|

You can get this attribute using: 
`  `DAQmxGetReadAttribute
# **DAQmx\_Read\_PowerSupplyFaultChans**

|**Data Type**:|char\*|
| :- | :- |
|**Description**:|Indicates the virtual channels that have detected a power supply fault. You must read [DAQmx_Write_PowerSupplyFaultChansExist](#chmtopic1138) before you read this property. Otherwise, you will receive an error.|
|**Restrictions**:|Not Settable|

You can get this attribute using: 
`  `DAQmxGetReadAttribute
# Synchronization

# **DAQmx\_Read\_Sync\_UnlockedChansExist**

|**Data Type**:|bool32|
| :- | :- |
|**Description**:|Indicates whether the target is currently locked to the grand master. Devices may report PLL Unlock either during acquisition or after acquisition.|
|**Restrictions**:|Not Settable|

You can get this attribute using: 
`  `DAQmxGetReadAttribute
# **DAQmx\_Read\_Sync\_UnlockedChans**

|**Data Type**:|char\*|
| :- | :- |
|**Description**:|Indicates the channels from devices in an unlocked target.|
|**Restrictions**:|Not Settable|

You can get this attribute using: 
`  `DAQmxGetReadAttribute
# Accessory

# **DAQmx\_Read\_AccessoryInsertionOrRemovalDetected**

|**Data Type**:|bool32|
| :- | :- |
|**Description**:|Indicates if any device(s) in the task detected the insertion or removal of an accessory since the task started. Reading this property clears the accessory change status for all channels in the task. You must read this property before you read [DAQmx_Read_DevsWithInsertedOrRemovedAccessories](#chmtopic831). Otherwise, you will receive an error.|
|**Restrictions**:|Not Settable|

You can get this attribute using: 
`  `DAQmxGetReadAttribute
# **DAQmx\_Read\_DevsWithInsertedOrRemovedAccessories**

|**Data Type**:|char\*|
| :- | :- |
|**Description**:|Indicates the names of any devices that detected the insertion or removal of an accessory since the task started. You must read [DAQmx_Read_AccessoryInsertionOrRemovalDetected](#chmtopic830) before you read this property. Otherwise, you will receive an error.|
|**Restrictions**:|Not Settable|

You can get this attribute using: 
`  `DAQmxGetReadAttribute
# Status Advanced

# Changedetection

# **DAQmx\_Read\_ChangeDetect\_HasOverflowed**

|**Data Type**:|bool32|
| :- | :- |
|**Description**:|Indicates if samples were missed because change detection events occurred faster than the device could handle them. Some devices detect overflows differently than others.|
|**Restrictions**:|Not Settable|

You can get this attribute using: 
`  `DAQmxGetReadAttribute
# Advanced

# **DAQmx\_Read\_RawDataWidth**

|**Data Type**:|uInt32|
| :- | :- |
|**Description**:|Indicates in bytes the size of a raw sample from the task.|
|**Restrictions**:|Not Settable|

You can get this attribute using: 
`  `DAQmxGetReadAttribute
# **DAQmx\_Read\_NumChans**

|**Data Type**:|uInt32|
| :- | :- |
|**Description**:|Indicates the number of channels that an NI-DAQmx Read function reads from the task. This value is the number of channels in the task or the number of channels you specify with [DAQmx_Read_ChannelsToRead](#chmtopic790).|
|**Restrictions**:|Not Settable|

You can get this attribute using: 
`  `DAQmxGetReadAttribute
# Digital Input

# **DAQmx\_Read\_DigitalLines\_BytesPerChan**

|**Data Type**:|uInt32|
| :- | :- |
|**Description**:|Indicates the number of bytes per channel that NI-DAQmx returns in a sample for line-based reads. If a channel has fewer lines than this number, the extra bytes are FALSE.|
|**Restrictions**:|Not Settable|

You can get this attribute using: 
`  `DAQmxGetReadAttribute
# **DAQmx\_Read\_WaitMode**

|**Data Type**:|int32|
| :- | :- |
|**Description**:|Specifies how an NI-DAQmx Read function waits for samples to become available.|

**Valid values**

|DAQmx\_Val\_WaitForInterrupt|12523|Check for available samples when the system receives an interrupt service request. This mode is the most CPU efficient, but results in lower possible sampling rates.|
| :- | :- | :- |
|DAQmx\_Val\_Poll|12524|Repeatedly check for available samples as fast as possible. This mode allows for the highest sampling rates at the expense of CPU efficiency.|
|DAQmx\_Val\_Yield|12525|Repeatedly check for available samples, but yield control to other threads after each check. This mode offers a balance between sampling rate and CPU efficiency.|
|DAQmx\_Val\_Sleep|12547|Check for available samples once per the amount of time specified in [DAQmx_Read_SleepTime](#chmtopic837).|

You can get/set/reset this attribute using: 
`  `DAQmxGetReadAttribute
`  `DAQmxSetReadAttribute
`  `DAQmxResetReadAttribute
# **DAQmx\_Read\_SleepTime**

|**Data Type**:|float64|
| :- | :- |
|**Description**:|Specifies in seconds the amount of time to sleep after checking for available samples if [DAQmx_Read_WaitMode](#chmtopic836) is DAQmx\_Val\_Sleep.|

You can get/set/reset this attribute using: 
`  `DAQmxGetReadAttribute
`  `DAQmxSetReadAttribute
`  `DAQmxResetReadAttribute

# Channel Attributes

See [how to get and set attributes](https://github.com/ni/grpc-device/wiki/NI-DAQMX-Getting-And-Setting-Attributes).

  - [**Analog Input**](https://github.com/ni/grpc-device/wiki/NI-DAQMX-Channel-Attributes-Analog-Input)
  - [**Analog Output**](https://github.com/ni/grpc-device/wiki/NI-DAQMX-Channel-Attributes-Analog-Output)
  - [**Digital Input**](https://github.com/ni/grpc-device/wiki/NI-DAQMX-Channel-Attributes-Digital-Input)
  - [**Digital Output**](https://github.com/ni/grpc-device/wiki/NI-DAQMX-Channel-Attributes-Digital-Output)
  - [**Counter Input**](https://github.com/ni/grpc-device/wiki/NI-DAQMX-Channel-Attributes-Counter-Input)
  - [**Counter Output**](https://github.com/ni/grpc-device/wiki/NI-DAQMX-Channel-Attributes-Counter-Output)
  - [**General Properties**](#general_properties)
    - [**DAQmx\_ChanType**](#DAQmx_ChanType)
    - [**DAQmx\_PhysicalChanName**](#DAQmx_PhysicalChanName)
    - [**DAQmx\_ChanDescr**](#DAQmx_ChanDescr)
    - [**DAQmx\_ChanIsGlobal**](#DAQmx_ChanIsGlobal)
    - [**DAQmx\_Chan\_SyncUnlockBehavior**](#DAQmx_Chan_SyncUnlockBehavior)

# General Properties

# **DAQmx\_ChanType**

|**Data Type**:|int32|
| :- | :- |
|**Description**:|Indicates the type of the virtual channel.|
|**Restrictions**:|Not Settable|

**Valid values**

|DAQmx\_Val\_AI|10100|Analog input channel.|
| :- | :- | :- |
|DAQmx\_Val\_AO|10102|Analog output channel.|
|DAQmx\_Val\_DI|10151|Digital input channel.|
|DAQmx\_Val\_DO|10153|Digital output channel.|
|DAQmx\_Val\_CI|10131|Counter input channel.|
|DAQmx\_Val\_CO|10132|Counter output channel.|

You can get this attribute using: 
`  `DAQmxGetChanAttribute
# **DAQmx\_PhysicalChanName**

|**Data Type**:|char\*|
| :- | :- |
|**Description**:|Specifies the name of the physical channel upon which this virtual channel is based.|

You can get/set this attribute using: 
`  `DAQmxGetChanAttribute
`  `DAQmxSetChanAttribute
# **DAQmx\_ChanDescr**

|**Data Type**:|char\*|
| :- | :- |
|**Description**:|Specifies a user-defined description for the channel.|

You can get/set/reset this attribute using: 
`  `DAQmxGetChanAttribute
`  `DAQmxSetChanAttribute
`  `DAQmxResetChanAttribute
# **DAQmx\_ChanIsGlobal**

|**Data Type**:|bool32|
| :- | :- |
|**Description**:|Indicates whether the channel is a global channel.|
|**Restrictions**:|Not Settable|

You can get this attribute using: 
`  `DAQmxGetChanAttribute
# **DAQmx\_Chan\_SyncUnlockBehavior**

|**Data Type**:|int32|
| :- | :- |
|**Description**:|Specifies the action to take if the target loses its synchronization to the grand master.|

**Valid values**

|DAQmx\_Val\_StopTaskAndError|15862|Stop task and return an error.|
| :- | :- | :- |
|DAQmx\_Val\_IgnoreLostSyncLock|16129|Ignore the loss of synchronization and do nothing.|

You can get/set/reset this attribute using: 
`  `DAQmxGetChanAttribute
`  `DAQmxSetChanAttribute
`  `DAQmxResetChanAttribute

# Persisted Channel Attributes

See [how to get and set attributes](https://github.com/ni/grpc-device/wiki/NI-DAQMX-Getting-And-Setting-Attributes).

  - [**DAQmx\_PersistedChan\_Author**](#DAQmx_PersistedChan_Author)
  - [**DAQmx\_PersistedChan\_AllowInteractiveEditing**](#DAQmx_PersistedChan_AllowInteractiveEditing)
  - [**DAQmx\_PersistedChan\_AllowInteractiveDeletion**](#DAQmx_PersistedChan_AllowInteractiveDeletion)
# **DAQmx\_PersistedChan\_Author**

|**Data Type**:|char\*|
| :- | :- |
|**Description**:|Indicates the author of the global channel.|
|**Restrictions**:|Not Settable|

You can get this attribute using: 
`  `DAQmxGetPersistedChanAttribute
# **DAQmx\_PersistedChan\_AllowInteractiveEditing**

|**Data Type**:|bool32|
| :- | :- |
|**Description**:|Indicates whether the global channel can be edited in the DAQ Assistant.|
|**Restrictions**:|Not Settable|

You can get this attribute using: 
`  `DAQmxGetPersistedChanAttribute
# **DAQmx\_PersistedChan\_AllowInteractiveDeletion**

|**Data Type**:|bool32|
| :- | :- |
|**Description**:|Indicates whether the global channel can be deleted through MAX.|
|**Restrictions**:|Not Settable|

You can get this attribute using: 
`  `DAQmxGetPersistedChanAttribute

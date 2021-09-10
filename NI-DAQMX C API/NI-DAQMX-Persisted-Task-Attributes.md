# Persisted Task Attributes

See [how to get and set attributes](https://github.com/ni/grpc-device/wiki/NI-DAQMX-Getting-And-Setting-Attributes).

  - [**DAQmx\_PersistedTask\_Author**](#DAQmx_PersistedTask_Author)
  - [**DAQmx\_PersistedTask\_AllowInteractiveEditing**](#DAQmx_PersistedTask_AllowInteractiveEditing)
  - [**DAQmx\_PersistedTask\_AllowInteractiveDeletion**](#DAQmx_PersistedTask_AllowInteractiveDeletion)
# **DAQmx\_PersistedTask\_Author**

|**Data Type**:|char\*|
| :- | :- |
|**Description**:|Indicates the author of the task.|
|**Restrictions**:|Not Settable|

You can get this attribute using: 
`  `DAQmxGetPersistedTaskAttribute
# **DAQmx\_PersistedTask\_AllowInteractiveEditing**

|**Data Type**:|bool32|
| :- | :- |
|**Description**:|Indicates whether the task can be edited in the DAQ Assistant.|
|**Restrictions**:|Not Settable|

You can get this attribute using: 
`  `DAQmxGetPersistedTaskAttribute
# **DAQmx\_PersistedTask\_AllowInteractiveDeletion**

|**Data Type**:|bool32|
| :- | :- |
|**Description**:|Indicates whether the task can be deleted through MAX.|
|**Restrictions**:|Not Settable|

You can get this attribute using: 
`  `DAQmxGetPersistedTaskAttribute

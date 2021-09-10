# Task Attributes

See [how to get and set attributes](https://github.com/ni/grpc-device/wiki/NI-DAQMX-Getting-And-Setting-Attributes).

  - [**DAQmx\_Task\_Name**](#DAQmx_Task_Name)
  - [**DAQmx\_Task\_Channels**](#DAQmx_Task_Channels)
  - [**DAQmx\_Task\_NumChans**](#DAQmx_Task_NumChans)
  - [**DAQmx\_Task\_Devices**](#DAQmx_Task_Devices)
  - [**DAQmx\_Task\_NumDevices**](#DAQmx_Task_NumDevices)
  - [**DAQmx\_Task\_Complete**](#DAQmx_Task_Complete)
# **DAQmx\_Task\_Name**

|**Data Type**:|char\*|
| :- | :- |
|**Description**:|Indicates the name of the task.|
|**Restrictions**:|Not Settable|

You can get this attribute using: 
`  `DAQmxGetTaskAttribute
# **DAQmx\_Task\_Channels**

|**Data Type**:|char\*|
| :- | :- |
|**Description**:|Indicates the names of all virtual channels in the task.|
|**Restrictions**:|Not Settable|

You can get this attribute using: 
`  `DAQmxGetTaskAttribute
# **DAQmx\_Task\_NumChans**

|**Data Type**:|uInt32|
| :- | :- |
|**Description**:|Indicates the number of virtual channels in the task.|
|**Restrictions**:|Not Settable|

You can get this attribute using: 
`  `DAQmxGetTaskAttribute
# **DAQmx\_Task\_Devices**

|**Data Type**:|char\*|
| :- | :- |
|**Description**:|Indicates an array containing the names of all devices in the task.|
|**Restrictions**:|Not Settable|

You can get this attribute using: 
`  `DAQmxGetTaskAttribute
# **DAQmx\_Task\_NumDevices**

|**Data Type**:|uInt32|
| :- | :- |
|**Description**:|Indicates the number of devices in the task.|
|**Restrictions**:|Not Settable|

You can get this attribute using: 
`  `DAQmxGetTaskAttribute
# **DAQmx\_Task\_Complete**

|**Data Type**:|bool32|
| :- | :- |
|**Description**:|Indicates whether the task completed execution.|
|**Restrictions**:|Not Settable|

You can get this attribute using: 
`  `DAQmxGetTaskAttribute

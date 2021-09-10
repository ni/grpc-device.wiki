# System Attributes

See [how to get and set attributes](https://github.com/ni/grpc-device/wiki/NI-DAQMX-Getting-And-Setting-Attributes).

  - [**DAQmx\_Sys\_GlobalChans**](#DAQmx_Sys_GlobalChans)
  - [**DAQmx\_Sys\_Scales**](#DAQmx_Sys_Scales)
  - [**DAQmx\_Sys\_Tasks**](#DAQmx_Sys_Tasks)
  - [**DAQmx\_Sys\_DevNames**](#DAQmx_Sys_DevNames)
  - [**System**](#system)
    - [**NI-DAQ Version**](#ni-daq_version)
      - [**DAQmx\_Sys\_NIDAQMajorVersion**](#DAQmx_Sys_NIDAQMajorVersion)
      - [**DAQmx\_Sys\_NIDAQMinorVersion**](#DAQmx_Sys_NIDAQMinorVersion)
      - [**DAQmx\_Sys\_NIDAQUpdateVersion**](#DAQmx_Sys_NIDAQUpdateVersion)
# **DAQmx\_Sys\_GlobalChans**

|**Data Type**:|char\*|
| :- | :- |
|**Description**:|Indicates an array that contains the names of all global channels saved on the system.|
|**Restrictions**:|Not Settable|

You can get this attribute using: 
`  `DAQmxGetSystemInfoAttribute
# **DAQmx\_Sys\_Scales**

|**Data Type**:|char\*|
| :- | :- |
|**Description**:|Indicates an array that contains the names of all custom scales saved on the system.|
|**Restrictions**:|Not Settable|

You can get this attribute using: 
`  `DAQmxGetSystemInfoAttribute
# **DAQmx\_Sys\_Tasks**

|**Data Type**:|char\*|
| :- | :- |
|**Description**:|Indicates an array that contains the names of all tasks saved on the system.|
|**Restrictions**:|Not Settable|

You can get this attribute using: 
`  `DAQmxGetSystemInfoAttribute
# **DAQmx\_Sys\_DevNames**

|**Data Type**:|char\*|
| :- | :- |
|**Description**:|Indicates the names of all devices installed in the system.|
|**Restrictions**:|Not Settable|

You can get this attribute using: 
`  `DAQmxGetSystemInfoAttribute
# System

# NI-DAQ Version

# **DAQmx\_Sys\_NIDAQMajorVersion**

|**Data Type**:|uInt32|
| :- | :- |
|**Description**:|Indicates the major portion of the installed version of NI-DAQmx, such as 7 for version 7.0.|
|**Restrictions**:|Not Settable|

You can get this attribute using: 
`  `DAQmxGetSystemInfoAttribute
# **DAQmx\_Sys\_NIDAQMinorVersion**

|**Data Type**:|uInt32|
| :- | :- |
|**Description**:|Indicates the minor portion of the installed version of NI-DAQmx, such as 0 for version 7.0.|
|**Restrictions**:|Not Settable|

You can get this attribute using: 
`  `DAQmxGetSystemInfoAttribute
# **DAQmx\_Sys\_NIDAQUpdateVersion**

|**Data Type**:|uInt32|
| :- | :- |
|**Description**:|Indicates the update portion of the installed version of NI-DAQmx, such as 1 for version 9.0.1.|
|**Restrictions**:|Not Settable|

You can get this attribute using: 
`  `DAQmxGetSystemInfoAttribute

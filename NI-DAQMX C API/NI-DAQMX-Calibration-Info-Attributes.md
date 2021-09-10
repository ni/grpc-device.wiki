# Calibration Info Attributes

See [how to get and set attributes](https://github.com/ni/grpc-device/wiki/NI-DAQMX-Getting-And-Setting-Attributes).

  - [**Self Calibration**](#self_calibration)
    - [**DAQmx\_SelfCal\_Supported**](#DAQmx_SelfCal_Supported)
    - [**DAQmx\_SelfCal\_LastTemp**](#DAQmx_SelfCal_LastTemp)
  - [**External Calibration**](#external_calibration)
    - [**DAQmx\_ExtCal\_RecommendedInterval**](#DAQmx_ExtCal_RecommendedInterval)
    - [**DAQmx\_ExtCal\_LastTemp**](#DAQmx_ExtCal_LastTemp)
  - [**User-Defined Information**](#user-defined_information)
    - [**DAQmx\_Cal\_UserDefinedInfo**](#DAQmx_Cal_UserDefinedInfo)
    - [**DAQmx\_Cal\_UserDefinedInfo\_MaxSize**](#DAQmx_Cal_UserDefinedInfo_MaxSize)
  - [**More**](#more)
    - [**DAQmx\_Cal\_DevTemp**](#DAQmx_Cal_DevTemp)
    - [**DAQmx\_Cal\_AccConnectionCount**](#DAQmx_Cal_AccConnectionCount)
    - [**DAQmx\_Cal\_RecommendedAccConnectionCountLimit**](#DAQmx_Cal_RecommendedAccConnectionCountLimit)
# Self Calibration

# **DAQmx\_SelfCal\_Supported**

|**Data Type**:|bool32|
| :- | :- |
|**Description**:|Indicates whether the device supports self-calibration.|
|**Restrictions**:|Not Settable|

You can get this attribute using: 
`  `DAQmxGetCalInfoAttribute
# **DAQmx\_SelfCal\_LastTemp**

|**Data Type**:|float64|
| :- | :- |
|**Description**:|Indicates in degrees Celsius the temperature of the device at the time of the last self-calibration. Compare this temperature to the current onboard temperature to determine if you should perform another calibration.|
|**Restrictions**:|Not Settable|

You can get this attribute using: 
`  `DAQmxGetCalInfoAttribute
# External Calibration

# **DAQmx\_ExtCal\_RecommendedInterval**

|**Data Type**:|uInt32|
| :- | :- |
|**Description**:|Indicates in months the National Instruments recommended interval between each external calibration of the device.|
|**Restrictions**:|Not Settable|

You can get this attribute using: 
`  `DAQmxGetCalInfoAttribute
# **DAQmx\_ExtCal\_LastTemp**

|**Data Type**:|float64|
| :- | :- |
|**Description**:|Indicates in degrees Celsius the temperature of the device at the time of the last external calibration. Compare this temperature to the current onboard temperature to determine if you should perform another calibration.|
|**Restrictions**:|Not Settable|

You can get this attribute using: 
`  `DAQmxGetCalInfoAttribute
# User-Defined Information

# **DAQmx\_Cal\_UserDefinedInfo**

|**Data Type**:|char\*|
| :- | :- |
|**Description**:|Specifies a string that contains arbitrary, user-defined information. This number of characters in this string can be no more than [DAQmx_Cal_UserDefinedInfo_MaxSize](#chmtopic32).|

You can get/set this attribute using: 
`  `DAQmxGetCalInfoAttribute
`  `DAQmxSetCalInfoAttribute
# **DAQmx\_Cal\_UserDefinedInfo\_MaxSize**

|**Data Type**:|uInt32|
| :- | :- |
|**Description**:|Indicates the maximum length in characters of [DAQmx_Cal_UserDefinedInfo](#chmtopic31).|
|**Restrictions**:|Not Settable|

You can get this attribute using: 
`  `DAQmxGetCalInfoAttribute
# More

# **DAQmx\_Cal\_DevTemp**

|**Data Type**:|float64|
| :- | :- |
|**Description**:|Indicates in degrees Celsius the current temperature of the device.|
|**Restrictions**:|Not Settable|

You can get this attribute using: 
`  `DAQmxGetCalInfoAttribute
# **DAQmx\_Cal\_AccConnectionCount**

|**Data Type**:|uInt32|
| :- | :- |
|**Description**:|Specifies the number of times a particular connection that results in tangible wear and tear of onboard components has been made on the accessory. This connection count is useful for tracking accessory life and usage.|

You can get/set this attribute using: 
`  `DAQmxGetCalInfoAttribute
`  `DAQmxSetCalInfoAttribute
# **DAQmx\_Cal\_RecommendedAccConnectionCountLimit**

|**Data Type**:|uInt32|
| :- | :- |
|**Description**:|Indicates the recommended connection count limit for an accessory. If the accessory connection count exceeds this limit, the accessory could require maintenance.|
|**Restrictions**:|Not Settable|

You can get this attribute using: 
`  `DAQmxGetCalInfoAttribute

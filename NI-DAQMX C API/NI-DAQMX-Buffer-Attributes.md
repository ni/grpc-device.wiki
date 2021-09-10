# Buffer Attributes

See [how to get and set attributes](https://github.com/ni/grpc-device/wiki/NI-DAQMX-Getting-And-Setting-Attributes).

  - [**Input**](#input)
    - [**DAQmx\_Buf\_Input\_BufSize**](#DAQmx_Buf_Input_BufSize)
    - [**DAQmx\_Buf\_Input\_OnbrdBufSize**](#DAQmx_Buf_Input_OnbrdBufSize)
  - [**Output**](#output)
    - [**DAQmx\_Buf\_Output\_BufSize**](#DAQmx_Buf_Output_BufSize)
    - [**DAQmx\_Buf\_Output\_OnbrdBufSize**](#DAQmx_Buf_Output_OnbrdBufSize)
# Input

# **DAQmx\_Buf\_Input\_BufSize**

|**Data Type**:|uInt32|
| :- | :- |
|**Description**:|Specifies the number of samples the input buffer can hold for each channel in the task. Zero indicates to allocate no buffer. Use a buffer size of 0 to perform a hardware-timed operation without using a buffer. Setting this property overrides the automatic input buffer allocation that NI-DAQmx performs.|

You can get/set/reset this attribute using: 
`  `DAQmxGetBufferAttribute
`  `DAQmxSetBufferAttribute
`  `DAQmxResetBufferAttribute
# **DAQmx\_Buf\_Input\_OnbrdBufSize**

|**Data Type**:|uInt32|
| :- | :- |
|**Description**:|Indicates in samples per channel the size of the onboard input buffer of the device.|
|**Restrictions**:|Not Settable|

You can get this attribute using: 
`  `DAQmxGetBufferAttribute
# Output

# **DAQmx\_Buf\_Output\_BufSize**

|**Data Type**:|uInt32|
| :- | :- |
|**Description**:|Specifies the number of samples the output buffer can hold for each channel in the task. Zero indicates to allocate no buffer. Use a buffer size of 0 to perform a hardware-timed operation without using a buffer. Setting this property overrides the automatic output buffer allocation that NI-DAQmx performs.|

You can get/set/reset this attribute using: 
`  `DAQmxGetBufferAttribute
`  `DAQmxSetBufferAttribute
`  `DAQmxResetBufferAttribute
# **DAQmx\_Buf\_Output\_OnbrdBufSize**

|**Data Type**:|uInt32|
| :- | :- |
|**Description**:|Specifies in samples per channel the size of the onboard output buffer of the device.|

You can get/set/reset this attribute using: 
`  `DAQmxGetBufferAttribute
`  `DAQmxSetBufferAttribute
`  `DAQmxResetBufferAttribute

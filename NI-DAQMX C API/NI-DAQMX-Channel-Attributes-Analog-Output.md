# Channel Attributes - Analog Output

See [how to get and set attributes](https://github.com/ni/grpc-device/wiki/NI-DAQMX-Getting-And-Setting-Attributes).

  - [**DAQmx\_AO\_Max**](#DAQmx_AO_Max)
  - [**DAQmx\_AO\_Min**](#DAQmx_AO_Min)
  - [**DAQmx\_AO\_CustomScaleName**](#DAQmx_AO_CustomScaleName)
  - [**DAQmx\_AO\_OutputType**](#DAQmx_AO_OutputType)
  - [**Voltage**](#output_voltage)
    - [**DAQmx\_AO\_Voltage\_Units**](#DAQmx_AO_Voltage_Units)
    - [**DAQmx\_AO\_Voltage\_CurrentLimit**](#DAQmx_AO_Voltage_CurrentLimit)
  - [**Current**](#output_current)
    - [**DAQmx\_AO\_Current\_Units**](#DAQmx_AO_Current_Units)
  - [**Function Generation**](#function_generation)
    - [**DAQmx\_AO\_FuncGen\_Type**](#DAQmx_AO_FuncGen_Type)
    - [**DAQmx\_AO\_FuncGen\_Freq**](#DAQmx_AO_FuncGen_Freq)
    - [**DAQmx\_AO\_FuncGen\_Amplitude**](#DAQmx_AO_FuncGen_Amplitude)
    - [**DAQmx\_AO\_FuncGen\_Offset**](#DAQmx_AO_FuncGen_Offset)
    - [**Square**](#square)
      - [**DAQmx\_AO\_FuncGen\_Square\_DutyCycle**](#DAQmx_AO_FuncGen_Square_DutyCycle)
    - [**Modulation**](#modulation)
      - [**DAQmx\_AO\_FuncGen\_ModulationType**](#DAQmx_AO_FuncGen_ModulationType)
      - [**DAQmx\_AO\_FuncGen\_FMDeviation**](#DAQmx_AO_FuncGen_FMDeviation)
  - [**General Properties**](#analog_output_general_properties)
    - [**Output Configuration**](#output_configuration)
      - [**DAQmx\_AO\_OutputImpedance**](#DAQmx_AO_OutputImpedance)
      - [**DAQmx\_AO\_LoadImpedance**](#DAQmx_AO_LoadImpedance)
      - [**DAQmx\_AO\_IdleOutputBehavior**](#DAQmx_AO_IdleOutputBehavior)
      - [**DAQmx\_AO\_TermCfg**](#DAQmx_AO_TermCfg)
      - [**DAQmx\_AO\_Common\_Mode\_Offset**](#DAQmx_AO_Common_Mode_Offset)
    - [**Dac**](#dac)
      - [**DAQmx\_AO\_ResolutionUnits**](#DAQmx_AO_ResolutionUnits)
      - [**DAQmx\_AO\_Resolution**](#DAQmx_AO_Resolution)
      - [**Range**](#range)
        - [**DAQmx\_AO\_DAC\_Rng\_High**](#DAQmx_AO_DAC_Rng_High)
        - [**DAQmx\_AO\_DAC\_Rng\_Low**](#DAQmx_AO_DAC_Rng_Low)
      - [**Reference Voltage**](#reference_voltage)
        - [**DAQmx\_AO\_DAC\_Ref\_ConnToGnd**](#DAQmx_AO_DAC_Ref_ConnToGnd)
        - [**DAQmx\_AO\_DAC\_Ref\_AllowConnToGnd**](#DAQmx_AO_DAC_Ref_AllowConnToGnd)
        - [**DAQmx\_AO\_DAC\_Ref\_Src**](#DAQmx_AO_DAC_Ref_Src)
        - [**DAQmx\_AO\_DAC\_Ref\_ExtSrc**](#DAQmx_AO_DAC_Ref_ExtSrc)
        - [**DAQmx\_AO\_DAC\_Ref\_Val**](#DAQmx_AO_DAC_Ref_Val)
      - [**Offset Voltage**](#offset_voltage)
        - [**DAQmx\_AO\_DAC\_Offset\_Src**](#DAQmx_AO_DAC_Offset_Src)
        - [**DAQmx\_AO\_DAC\_Offset\_ExtSrc**](#DAQmx_AO_DAC_Offset_ExtSrc)
        - [**DAQmx\_AO\_DAC\_Offset\_Val**](#DAQmx_AO_DAC_Offset_Val)
      - [**DAQmx\_AO\_ReglitchEnable**](#DAQmx_AO_ReglitchEnable)
    - [**Filter**](#output_filter)
      - [**DAQmx\_AO\_FilterDelay**](#DAQmx_AO_FilterDelay)
      - [**DAQmx\_AO\_FilterDelayUnits**](#DAQmx_AO_FilterDelayUnits)
      - [**DAQmx\_AO\_FilterDelayAdjustment**](#DAQmx_AO_FilterDelayAdjustment)
    - [**Advanced**](#output_advanced)
      - [**Gain**](#gain)
        - [**DAQmx\_AO\_Gain**](#DAQmx_AO_Gain)
      - [**Data Transfer And Memory**](#analog_output_data_transfer_and_memory)
        - [**DAQmx\_AO\_UseOnlyOnBrdMem**](#DAQmx_AO_UseOnlyOnBrdMem)
        - [**DAQmx\_AO\_DataXferMech**](#DAQmx_AO_DataXferMech)
        - [**DAQmx\_AO\_DataXferReqCond**](#DAQmx_AO_DataXferReqCond)
        - [**DAQmx\_AO\_UsbXferReqSize**](#DAQmx_AO_UsbXferReqSize)
        - [**DAQmx\_AO\_UsbXferReqCount**](#DAQmx_AO_UsbXferReqCount)
        - [**DAQmx\_AO\_MemMapEnable**](#DAQmx_AO_MemMapEnable)
      - [**Device Scaling Coefficients**](#output_device_scaling_coefficients)
        - [**DAQmx\_AO\_DevScalingCoeff**](#DAQmx_AO_DevScalingCoeff)
      - [**DAQmx\_AO\_EnhancedImageRejectionEnable**](#DAQmx_AO_EnhancedImageRejectionEnable)

# **DAQmx\_AO\_Max**

|**Data Type**:|float64|
| :- | :- |
|**Description**:|Specifies the maximum value you expect to generate. The value is in the units you specify with a units property. If you try to write a value larger than the maximum value, NI-DAQmx generates an error. NI-DAQmx might coerce this value to a smaller value if other task settings restrict the device from generating the desired maximum.|

You can get/set/reset this attribute using: 
`  `DAQmxGetChanAttribute
`  `DAQmxSetChanAttribute
`  `DAQmxResetChanAttribute
# **DAQmx\_AO\_Min**

|**Data Type**:|float64|
| :- | :- |
|**Description**:|Specifies the minimum value you expect to generate. The value is in the units you specify with a units property. If you try to write a value smaller than the minimum value, NI-DAQmx generates an error. NI-DAQmx might coerce this value to a larger value if other task settings restrict the device from generating the desired minimum.|

You can get/set/reset this attribute using: 
`  `DAQmxGetChanAttribute
`  `DAQmxSetChanAttribute
`  `DAQmxResetChanAttribute
# **DAQmx\_AO\_CustomScaleName**

|**Data Type**:|char\*|
| :- | :- |
|**Description**:|Specifies the name of a custom scale for the channel.|

You can get/set/reset this attribute using: 
`  `DAQmxGetChanAttribute
`  `DAQmxSetChanAttribute
`  `DAQmxResetChanAttribute
# **DAQmx\_AO\_OutputType**

|**Data Type**:|int32|
| :- | :- |
|**Description**:|Indicates whether the channel generates voltage, current, or a waveform.|
|**Restrictions**:|Not Settable|

**Valid values**

|DAQmx\_Val\_Voltage|10322|Voltage generation.|
| :- | :- | :- |
|DAQmx\_Val\_Current|10134|Current generation.|
|DAQmx\_Val\_FuncGen|14750|Function generation.|

You can get this attribute using: 
`  `DAQmxGetChanAttribute
# Output Voltage

# **DAQmx\_AO\_Voltage\_Units**

|**Data Type**:|int32|
| :- | :- |
|**Description**:|Specifies in what units to generate voltage on the channel. Write data to the channel in the units you select.|

**Valid values**

|DAQmx\_Val\_Volts|10348|Volts.|
| :- | :- | :- |
|DAQmx\_Val\_FromCustomScale|10065|Units a custom scale specifies. If you select this value, you must specify a custom scale name.|

You can get/set/reset this attribute using: 
`  `DAQmxGetChanAttribute
`  `DAQmxSetChanAttribute
`  `DAQmxResetChanAttribute
# **DAQmx\_AO\_Voltage\_CurrentLimit**

|**Data Type**:|float64|
| :- | :- |
|**Description**:|Specifies the current limit, in amperes, for the voltage channel.|

You can get/set/reset this attribute using: 
`  `DAQmxGetChanAttribute
`  `DAQmxSetChanAttribute
`  `DAQmxResetChanAttribute
# Output Current

# **DAQmx\_AO\_Current\_Units**

|**Data Type**:|int32|
| :- | :- |
|**Description**:|Specifies in what units to generate current on the channel. Write data to the channel in the units you select.|

**Valid values**

|DAQmx\_Val\_Amps|10342|Amperes.|
| :- | :- | :- |
|DAQmx\_Val\_FromCustomScale|10065|Units a custom scale specifies. If you select this value, you must specify a custom scale name.|
|DAQmx\_Val\_FromTEDS|12516|Units defined by TEDS information associated with the channel.|

You can get/set/reset this attribute using: 
`  `DAQmxGetChanAttribute
`  `DAQmxSetChanAttribute
`  `DAQmxResetChanAttribute
# Function Generation

# **DAQmx\_AO\_FuncGen\_Type**

|**Data Type**:|int32|
| :- | :- |
|**Description**:|Specifies the kind of the waveform to generate.|

**Valid values**

|DAQmx\_Val\_Sine|14751|Sine wave.|
| :- | :- | :- |
|DAQmx\_Val\_Triangle|14752|Triangle wave.|
|DAQmx\_Val\_Square|14753|Square wave.|
|DAQmx\_Val\_Sawtooth|14754|Sawtooth wave.|

You can get/set/reset this attribute using: 
`  `DAQmxGetChanAttribute
`  `DAQmxSetChanAttribute
`  `DAQmxResetChanAttribute
# **DAQmx\_AO\_FuncGen\_Freq**

|**Data Type**:|float64|
| :- | :- |
|**Description**:|Specifies the frequency of the waveform to generate in hertz.|

You can get/set/reset this attribute using: 
`  `DAQmxGetChanAttribute
`  `DAQmxSetChanAttribute
`  `DAQmxResetChanAttribute
# **DAQmx\_AO\_FuncGen\_Amplitude**

|**Data Type**:|float64|
| :- | :- |
|**Description**:|Specifies the zero-to-peak amplitude of the waveform to generate in volts. Zero and negative values are valid.|

You can get/set/reset this attribute using: 
`  `DAQmxGetChanAttribute
`  `DAQmxSetChanAttribute
`  `DAQmxResetChanAttribute
# **DAQmx\_AO\_FuncGen\_Offset**

|**Data Type**:|float64|
| :- | :- |
|**Description**:|Specifies the voltage offset of the waveform to generate.|

You can get/set/reset this attribute using: 
`  `DAQmxGetChanAttribute
`  `DAQmxSetChanAttribute
`  `DAQmxResetChanAttribute
# Square

# **DAQmx\_AO\_FuncGen\_Square\_DutyCycle**

|**Data Type**:|float64|
| :- | :- |
|**Description**:|Specifies the square wave duty cycle of the waveform to generate.|

You can get/set/reset this attribute using: 
`  `DAQmxGetChanAttribute
`  `DAQmxSetChanAttribute
`  `DAQmxResetChanAttribute
# Modulation

# **DAQmx\_AO\_FuncGen\_ModulationType**

|**Data Type**:|int32|
| :- | :- |
|**Description**:|Specifies if the device generates a modulated version of the waveform using the original waveform as a carrier and input from an external terminal as the signal.|

**Valid values**

|DAQmx\_Val\_AM|14756|Amplitude modulation.|
| :- | :- | :- |
|DAQmx\_Val\_FM|14757|Frequency modulation.|
|DAQmx\_Val\_None|10230|No modulation.|

You can get/set/reset this attribute using: 
`  `DAQmxGetChanAttribute
`  `DAQmxSetChanAttribute
`  `DAQmxResetChanAttribute
# **DAQmx\_AO\_FuncGen\_FMDeviation**

|**Data Type**:|float64|
| :- | :- |
|**Description**:|Specifies the FM deviation in hertz per volt when [DAQmx_AO_FuncGen_ModulationType](#chmtopic241) is DAQmx\_Val\_FM.|

You can get/set/reset this attribute using: 
`  `DAQmxGetChanAttribute
`  `DAQmxSetChanAttribute
`  `DAQmxResetChanAttribute
# Analog Output General Properties

# Output Configuration

# **DAQmx\_AO\_OutputImpedance**

|**Data Type**:|float64|
| :- | :- |
|**Description**:|Specifies in ohms the impedance of the analog output stage of the device.|

You can get/set/reset this attribute using: 
`  `DAQmxGetChanAttribute
`  `DAQmxSetChanAttribute
`  `DAQmxResetChanAttribute
# **DAQmx\_AO\_LoadImpedance**

|**Data Type**:|float64|
| :- | :- |
|**Description**:|Specifies in ohms the load impedance connected to the analog output channel.|

You can get/set/reset this attribute using: 
`  `DAQmxGetChanAttribute
`  `DAQmxSetChanAttribute
`  `DAQmxResetChanAttribute
# **DAQmx\_AO\_IdleOutputBehavior**

|**Data Type**:|int32|
| :- | :- |
|**Description**:|Specifies the state of the channel when no generation is in progress.|

**Valid values**

|DAQmx\_Val\_ZeroVolts|12526|Generate 0 V.|
| :- | :- | :- |
|DAQmx\_Val\_HighImpedance|12527|Set the channel to high-impedance, effectively disconnecting the analog output circuitry from the I/O connector.|
|DAQmx\_Val\_MaintainExistingValue|12528|Continue generating the current value.|

You can get/set/reset this attribute using: 
`  `DAQmxGetChanAttribute
`  `DAQmxSetChanAttribute
`  `DAQmxResetChanAttribute
# **DAQmx\_AO\_TermCfg**

|**Data Type**:|int32|
| :- | :- |
|**Description**:|Specifies the terminal configuration of the channel.|

**Valid values**

|DAQmx\_Val\_RSE|10083|Referenced Single-Ended.|
| :- | :- | :- |
|DAQmx\_Val\_Diff|10106|Differential.|
|DAQmx\_Val\_PseudoDiff|12529|Pseudodifferential.|

You can get/set/reset this attribute using: 
`  `DAQmxGetChanAttribute
`  `DAQmxSetChanAttribute
`  `DAQmxResetChanAttribute
# **DAQmx\_AO\_Common\_Mode\_Offset**

|**Data Type**:|float64|
| :- | :- |
|**Description**:|Specifies the common-mode offset of the AO channel. Use the property only when Terminal Configuration is set to Differential.|

You can get/set/reset this attribute using: 
`  `DAQmxGetChanAttribute
`  `DAQmxSetChanAttribute
`  `DAQmxResetChanAttribute
# Dac

# **DAQmx\_AO\_ResolutionUnits**

|**Data Type**:|int32|
| :- | :- |
|**Description**:|Specifies the units of [DAQmx_AO_Resolution](#chmtopic249).|

**Valid values**

|DAQmx\_Val\_Bits|10109|Bits.|
| :- | :- | :- |

You can get/set/reset this attribute using: 
`  `DAQmxGetChanAttribute
`  `DAQmxSetChanAttribute
`  `DAQmxResetChanAttribute
# **DAQmx\_AO\_Resolution**

|**Data Type**:|float64|
| :- | :- |
|**Description**:|Indicates the resolution of the digital-to-analog converter of the channel. This value is in the units you specify with [DAQmx_AO_ResolutionUnits](#chmtopic248).|
|**Restrictions**:|Not Settable|

You can get this attribute using: 
`  `DAQmxGetChanAttribute
# Range

# **DAQmx\_AO\_DAC\_Rng\_High**

|**Data Type**:|float64|
| :- | :- |
|**Description**:|Specifies the upper limit of the output range of the device. This value is in the native units of the device. On E Series devices, for example, the native units is volts.|

You can get/set/reset this attribute using: 
`  `DAQmxGetChanAttribute
`  `DAQmxSetChanAttribute
`  `DAQmxResetChanAttribute
# **DAQmx\_AO\_DAC\_Rng\_Low**

|**Data Type**:|float64|
| :- | :- |
|**Description**:|Specifies the lower limit of the output range of the device. This value is in the native units of the device. On E Series devices, for example, the native units is volts.|

You can get/set/reset this attribute using: 
`  `DAQmxGetChanAttribute
`  `DAQmxSetChanAttribute
`  `DAQmxResetChanAttribute
# Reference Voltage

# **DAQmx\_AO\_DAC\_Ref\_ConnToGnd**

|**Data Type**:|bool32|
| :- | :- |
|**Description**:|Specifies whether to ground the internal DAC reference. Grounding the internal DAC reference has the effect of grounding all analog output channels and stopping waveform generation across all analog output channels regardless of whether the channels belong to the current task. You can ground the internal DAC reference only when [DAQmx_AO_DAC_Ref_Src](#chmtopic254) is DAQmx\_Val\_Internal and [DAQmx_AO_DAC_Ref_AllowConnToGnd](#chmtopic253) is TRUE.|

You can get/set/reset this attribute using: 
`  `DAQmxGetChanAttribute
`  `DAQmxSetChanAttribute
`  `DAQmxResetChanAttribute
# **DAQmx\_AO\_DAC\_Ref\_AllowConnToGnd**

|**Data Type**:|bool32|
| :- | :- |
|**Description**:|Specifies whether to allow grounding the internal DAC reference at run time. You must set this property to TRUE and set [DAQmx_AO_DAC_Ref_Src](#chmtopic254) to DAQmx\_Val\_Internal before you can set [DAQmx_AO_DAC_Ref_ConnToGnd](#chmtopic252) to TRUE.|

You can get/set/reset this attribute using: 
`  `DAQmxGetChanAttribute
`  `DAQmxSetChanAttribute
`  `DAQmxResetChanAttribute
# **DAQmx\_AO\_DAC\_Ref\_Src**

|**Data Type**:|int32|
| :- | :- |
|**Description**:|Specifies the source of the DAC reference voltage. The value of this voltage source determines the full-scale value of the DAC.|

**Valid values**

|DAQmx\_Val\_Internal|10200|Internal to the device.|
| :- | :- | :- |
|DAQmx\_Val\_External|10167|External to the device.|

You can get/set/reset this attribute using: 
`  `DAQmxGetChanAttribute
`  `DAQmxSetChanAttribute
`  `DAQmxResetChanAttribute
# **DAQmx\_AO\_DAC\_Ref\_ExtSrc**

|**Data Type**:|char\*|
| :- | :- |
|**Description**:|Specifies the source of the DAC reference voltage if [DAQmx_AO_DAC_Ref_Src](#chmtopic254) is DAQmx\_Val\_External. The valid sources for this signal vary by device.|

You can get/set/reset this attribute using: 
`  `DAQmxGetChanAttribute
`  `DAQmxSetChanAttribute
`  `DAQmxResetChanAttribute
# **DAQmx\_AO\_DAC\_Ref\_Val**

|**Data Type**:|float64|
| :- | :- |
|**Description**:|Specifies in volts the value of the DAC reference voltage. This voltage determines the full-scale range of the DAC. Smaller reference voltages result in smaller ranges, but increased resolution.|

You can get/set/reset this attribute using: 
`  `DAQmxGetChanAttribute
`  `DAQmxSetChanAttribute
`  `DAQmxResetChanAttribute
# Offset Voltage

# **DAQmx\_AO\_DAC\_Offset\_Src**

|**Data Type**:|int32|
| :- | :- |
|**Description**:|Specifies the source of the DAC offset voltage. The value of this voltage source determines the full-scale value of the DAC.|

**Valid values**

|DAQmx\_Val\_Internal|10200|Internal to the device.|
| :- | :- | :- |
|DAQmx\_Val\_External|10167|External to the device.|

You can get/set/reset this attribute using: 
`  `DAQmxGetChanAttribute
`  `DAQmxSetChanAttribute
`  `DAQmxResetChanAttribute
# **DAQmx\_AO\_DAC\_Offset\_ExtSrc**

|**Data Type**:|char\*|
| :- | :- |
|**Description**:|Specifies the source of the DAC offset voltage if [DAQmx_AO_DAC_Offset_Src](#chmtopic257) is DAQmx\_Val\_External. The valid sources for this signal vary by device.|

You can get/set/reset this attribute using: 
`  `DAQmxGetChanAttribute
`  `DAQmxSetChanAttribute
`  `DAQmxResetChanAttribute
# **DAQmx\_AO\_DAC\_Offset\_Val**

|**Data Type**:|float64|
| :- | :- |
|**Description**:|Specifies in volts the value of the DAC offset voltage. To achieve best accuracy, the DAC offset value should be hand calibrated.|

You can get/set/reset this attribute using: 
`  `DAQmxGetChanAttribute
`  `DAQmxSetChanAttribute
`  `DAQmxResetChanAttribute
# **DAQmx\_AO\_ReglitchEnable**

|**Data Type**:|bool32|
| :- | :- |
|**Description**:|Specifies whether to enable reglitching. The output of a DAC normally glitches whenever the DAC is updated with a new value. The amount of glitching differs from code to code and is generally largest at major code transitions. Reglitching generates uniform glitch energy at each code transition and provides for more uniform glitches. Uniform glitch energy makes it easier to filter out the noise introduced from glitching during spectrum analysis.|

You can get/set/reset this attribute using: 
`  `DAQmxGetChanAttribute
`  `DAQmxSetChanAttribute
`  `DAQmxResetChanAttribute
# Output Filter

# **DAQmx\_AO\_FilterDelay**

|**Data Type**:|float64|
| :- | :- |
|**Description**:|Specifies the amount of time between when the sample is written by the host device and when the sample is output by the DAC. This value is in the units you specify with [DAQmx_AO_FilterDelayUnits](#chmtopic262).|

You can get/set/reset this attribute using: 
`  `DAQmxGetChanAttribute
`  `DAQmxSetChanAttribute
`  `DAQmxResetChanAttribute
# **DAQmx\_AO\_FilterDelayUnits**

|**Data Type**:|int32|
| :- | :- |
|**Description**:|Specifies the units of [DAQmx_AO_FilterDelay](#chmtopic261) and [DAQmx_AO_FilterDelayAdjustment](#chmtopic263).|

**Valid values**

|DAQmx\_Val\_Seconds|10364|Seconds.|
| :- | :- | :- |
|DAQmx\_Val\_SampleClkPeriods|10286|Sample Clock Periods.|

You can get/set/reset this attribute using: 
`  `DAQmxGetChanAttribute
`  `DAQmxSetChanAttribute
`  `DAQmxResetChanAttribute
# **DAQmx\_AO\_FilterDelayAdjustment**

|**Data Type**:|float64|
| :- | :- |
|**Description**:|Specifies an additional amount of time to wait between when the sample is written by the host device and when the sample is output by the DAC. This delay adjustment is in addition to the value indicated by [DAQmx_AO_FilterDelay](#chmtopic261). This delay adjustment is in the units you specify with [DAQmx_AO_FilterDelayUnits](#chmtopic262).|

You can get/set/reset this attribute using: 
`  `DAQmxGetChanAttribute
`  `DAQmxSetChanAttribute
`  `DAQmxResetChanAttribute
# Output Advanced

# Gain

# **DAQmx\_AO\_Gain**

|**Data Type**:|float64|
| :- | :- |
|**Description**:|Specifies in decibels the gain factor to apply to the channel.|

You can get/set/reset this attribute using: 
`  `DAQmxGetChanAttribute
`  `DAQmxSetChanAttribute
`  `DAQmxResetChanAttribute
# Analog Output Data Transfer And Memory

# **DAQmx\_AO\_UseOnlyOnBrdMem**

|**Data Type**:|bool32|
| :- | :- |
|**Description**:|Specifies whether to write samples directly to the onboard memory of the device, bypassing the memory buffer. Generally, you cannot update onboard memory directly after you start the task. Onboard memory includes data FIFOs.|

You can get/set/reset this attribute using: 
`  `DAQmxGetChanAttribute
`  `DAQmxSetChanAttribute
`  `DAQmxResetChanAttribute
# **DAQmx\_AO\_DataXferMech**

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
# **DAQmx\_AO\_DataXferReqCond**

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
# **DAQmx\_AO\_UsbXferReqSize**

|**Data Type**:|uInt32|
| :- | :- |
|**Description**:|Specifies the maximum size of a USB transfer request in bytes. Modify this value to affect performance under different combinations of operating system and device.|

You can get/set/reset this attribute using: 
`  `DAQmxGetChanAttribute
`  `DAQmxSetChanAttribute
`  `DAQmxResetChanAttribute
# **DAQmx\_AO\_UsbXferReqCount**

|**Data Type**:|uInt32|
| :- | :- |
|**Description**:|Specifies the maximum number of simultaneous USB transfers used to stream data. Modify this value to affect performance under different combinations of operating system and device.|

You can get/set/reset this attribute using: 
`  `DAQmxGetChanAttribute
`  `DAQmxSetChanAttribute
`  `DAQmxResetChanAttribute
# **DAQmx\_AO\_MemMapEnable**

|**Data Type**:|bool32|
| :- | :- |
|**Description**:|Specifies for NI-DAQmx to map hardware registers to the memory space of the application, if possible. Normally, NI-DAQmx maps hardware registers to memory accessible only to the kernel. Mapping the registers to the memory space of the application increases performance. However, if the application accesses the memory space mapped to the registers, it can adversely affect the operation of the device and possibly result in a system crash.|

You can get/set/reset this attribute using: 
`  `DAQmxGetChanAttribute
`  `DAQmxSetChanAttribute
`  `DAQmxResetChanAttribute
# Output Device Scaling Coefficients

# **DAQmx\_AO\_DevScalingCoeff**

|**Data Type**:|float64\*|
| :- | :- |
|**Description**:|Indicates the coefficients of a linear equation that NI-DAQmx uses to scale values from a voltage to the native format of the device. Each element of the array corresponds to a term of the equation. The first element of the array corresponds to the y-intercept, and the second element corresponds to the slope. Scaling coefficients do not account for any custom scales that may be applied to the channel.|
|**Restrictions**:|Not Settable|

You can get this attribute using: 
`  `DAQmxGetChanAttribute
# **DAQmx\_AO\_EnhancedImageRejectionEnable**

|**Data Type**:|bool32|
| :- | :- |
|**Description**:|Specifies whether to enable the DAC interpolation filter. Disable the interpolation filter to improve DAC signal-to-noise ratio at the expense of degraded image rejection.|

You can get/set/reset this attribute using: 
`  `DAQmxGetChanAttribute
`  `DAQmxSetChanAttribute
`  `DAQmxResetChanAttribute

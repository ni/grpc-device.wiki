# Physical Channel Attributes

See [how to get and set attributes](https://github.com/ni/grpc-device/wiki/NI-DAQMX-Getting-And-Setting-Attributes).

  - [**Analog Input**](#analog_input)
    - [**DAQmx\_PhysicalChan\_AI\_SupportedMeasTypes**](#DAQmx_PhysicalChan_AI_SupportedMeasTypes)
    - [**Input Configuration**](#input_configuration)
      - [**DAQmx\_PhysicalChan\_AI\_TermCfgs**](#DAQmx_PhysicalChan_AI_TermCfgs)
      - [**DAQmx\_PhysicalChan\_AI\_InputSrcs**](#DAQmx_PhysicalChan_AI_InputSrcs)
    - [**Signal Conditioning**](#signal_conditioning)
      - [**Sensor Power**](#sensor_power)
        - [**DAQmx\_PhysicalChan\_AI\_SensorPower\_Types**](#DAQmx_PhysicalChan_AI_SensorPower_Types)
        - [**DAQmx\_PhysicalChan\_AI\_SensorPower\_VoltageRangeVals**](#DAQmx_PhysicalChan_AI_SensorPower_VoltageRangeVals)
        - [**Power Control**](#power_control)
          - [**DAQmx\_PhysicalChan\_AI\_PowerControl\_Voltage**](#DAQmx_PhysicalChan_AI_PowerControl_Voltage)
          - [**DAQmx\_PhysicalChan\_AI\_PowerControl\_Enable**](#DAQmx_PhysicalChan_AI_PowerControl_Enable)
          - [**DAQmx\_PhysicalChan\_AI\_PowerControl\_Type**](#DAQmx_PhysicalChan_AI_PowerControl_Type)
        - [**Status**](#status)
          - [**DAQmx\_PhysicalChan\_AI\_SensorPower\_OpenChan**](#DAQmx_PhysicalChan_AI_SensorPower_OpenChan)
          - [**DAQmx\_PhysicalChan\_AI\_SensorPower\_Overcurrent**](#DAQmx_PhysicalChan_AI_SensorPower_Overcurrent)
  - [**Analog Output**](#analog_output)
    - [**DAQmx\_PhysicalChan\_AO\_SupportedOutputTypes**](#DAQmx_PhysicalChan_AO_SupportedOutputTypes)
    - [**DAQmx\_PhysicalChan\_AO\_SupportedPowerUpOutputTypes**](#DAQmx_PhysicalChan_AO_SupportedPowerUpOutputTypes)
    - [**Output Configuration**](#output_configuration)
      - [**DAQmx\_PhysicalChan\_AO\_TermCfgs**](#DAQmx_PhysicalChan_AO_TermCfgs)
    - [**Advanced**](#advanced)
      - [**Manual Control**](#manual_control)
        - [**DAQmx\_PhysicalChan\_AO\_ManualControlEnable**](#DAQmx_PhysicalChan_AO_ManualControlEnable)
        - [**DAQmx\_PhysicalChan\_AO\_ManualControl\_ShortDetected**](#DAQmx_PhysicalChan_AO_ManualControl_ShortDetected)
        - [**DAQmx\_PhysicalChan\_AO\_ManualControlAmplitude**](#DAQmx_PhysicalChan_AO_ManualControlAmplitude)
        - [**DAQmx\_PhysicalChan\_AO\_ManualControlFreq**](#DAQmx_PhysicalChan_AO_ManualControlFreq)
      - [**Power Amplifier**](#power_amplifier)
        - [**DAQmx\_AO\_PowerAmp\_ChannelEnable**](#DAQmx_AO_PowerAmp_ChannelEnable)
        - [**DAQmx\_AO\_PowerAmp\_ScalingCoeff**](#DAQmx_AO_PowerAmp_ScalingCoeff)
        - [**DAQmx\_AO\_PowerAmp\_Overcurrent**](#DAQmx_AO_PowerAmp_Overcurrent)
        - [**Calibration**](#calibration)
          - [**DAQmx\_AO\_PowerAmp\_Gain**](#DAQmx_AO_PowerAmp_Gain)
          - [**DAQmx\_AO\_PowerAmp\_Offset**](#DAQmx_AO_PowerAmp_Offset)
  - [**Digital Input**](#digital_input)
    - [**DAQmx\_PhysicalChan\_DI\_PortWidth**](#DAQmx_PhysicalChan_DI_PortWidth)
    - [**Timing**](#input_timing)
      - [**DAQmx\_PhysicalChan\_DI\_SampClkSupported**](#DAQmx_PhysicalChan_DI_SampClkSupported)
      - [**DAQmx\_PhysicalChan\_DI\_SampModes**](#DAQmx_PhysicalChan_DI_SampModes)
      - [**DAQmx\_PhysicalChan\_DI\_ChangeDetectSupported**](#DAQmx_PhysicalChan_DI_ChangeDetectSupported)
  - [**Digital Output**](#digital_output)
    - [**DAQmx\_PhysicalChan\_DO\_PortWidth**](#DAQmx_PhysicalChan_DO_PortWidth)
    - [**Timing**](#output_timing)
      - [**DAQmx\_PhysicalChan\_DO\_SampClkSupported**](#DAQmx_PhysicalChan_DO_SampClkSupported)
      - [**DAQmx\_PhysicalChan\_DO\_SampModes**](#DAQmx_PhysicalChan_DO_SampModes)
  - [**Counter Input**](#counter_input)
    - [**DAQmx\_PhysicalChan\_CI\_SupportedMeasTypes**](#DAQmx_PhysicalChan_CI_SupportedMeasTypes)
  - [**Counter Output**](#counter_output)
    - [**DAQmx\_PhysicalChan\_CO\_SupportedOutputTypes**](#DAQmx_PhysicalChan_CO_SupportedOutputTypes)
  - [**TEDS**](#teds)
    - [**DAQmx\_PhysicalChan\_TEDS\_MfgID**](#DAQmx_PhysicalChan_TEDS_MfgID)
    - [**DAQmx\_PhysicalChan\_TEDS\_ModelNum**](#DAQmx_PhysicalChan_TEDS_ModelNum)
    - [**DAQmx\_PhysicalChan\_TEDS\_SerialNum**](#DAQmx_PhysicalChan_TEDS_SerialNum)
    - [**DAQmx\_PhysicalChan\_TEDS\_VersionNum**](#DAQmx_PhysicalChan_TEDS_VersionNum)
    - [**DAQmx\_PhysicalChan\_TEDS\_VersionLetter**](#DAQmx_PhysicalChan_TEDS_VersionLetter)
    - [**DAQmx\_PhysicalChan\_TEDS\_BitStream**](#DAQmx_PhysicalChan_TEDS_BitStream)
    - [**DAQmx\_PhysicalChan\_TEDS\_TemplateIDs**](#DAQmx_PhysicalChan_TEDS_TemplateIDs)
# Analog Input

# **DAQmx\_PhysicalChan\_AI\_SupportedMeasTypes**

|**Data Type**:|int32\*|
| :- | :- |
|**Description**:|Indicates the measurement types supported by the channel.|
|**Restrictions**:|Not Settable|

**Valid values**

|DAQmx\_Val\_Voltage|10322|Voltage measurement.|
| :- | :- | :- |
|DAQmx\_Val\_VoltageRMS|10350|Voltage RMS measurement.|
|DAQmx\_Val\_Current|10134|Current measurement.|
|DAQmx\_Val\_CurrentRMS|10351|Current RMS measurement.|
|DAQmx\_Val\_Voltage\_CustomWithExcitation|10323|Voltage measurement with an excitation source. You can use this measurement type for custom sensors that require excitation, but you must use a custom scale to scale the measured voltage.|
|DAQmx\_Val\_Bridge|15908|Measure voltage ratios from a Wheatstone bridge.|
|DAQmx\_Val\_Freq\_Voltage|10181|Frequency measurement using a frequency to voltage converter.|
|DAQmx\_Val\_Resistance|10278|Resistance measurement.|
|DAQmx\_Val\_Temp\_TC|10303|Temperature measurement using a thermocouple.|
|DAQmx\_Val\_Temp\_Thrmstr|10302|Temperature measurement using a thermistor.|
|DAQmx\_Val\_Temp\_RTD|10301|Temperature measurement using an RTD.|
|DAQmx\_Val\_Temp\_BuiltInSensor|10311|Temperature measurement using a built-in sensor on a terminal block or device. On SCXI modules, for example, this could be the CJC sensor.|
|DAQmx\_Val\_Strain\_Gage|10300|Strain measurement.|
|DAQmx\_Val\_Rosette\_Strain\_Gage|15980|Strain measurement using a rosette strain gage.|
|DAQmx\_Val\_Position\_LVDT|10352|Position measurement using an LVDT.|
|DAQmx\_Val\_Position\_RVDT|10353|Position measurement using an RVDT.|
|DAQmx\_Val\_Position\_EddyCurrentProximityProbe|14835|Position measurement using an eddy current proximity probe.|
|DAQmx\_Val\_Accelerometer|10356|Acceleration measurement using an accelerometer.|
|DAQmx\_Val\_Acceleration\_Charge|16104|Acceleration measurement using a charge-based sensor.|
|DAQmx\_Val\_Acceleration\_4WireDCVoltage|16106|Acceleration measurement using a 4 wire DC voltage based sensor.|
|DAQmx\_Val\_Velocity\_IEPESensor|15966|Velocity measurement using an IEPE Sensor.|
|DAQmx\_Val\_Force\_Bridge|15899|Force measurement using a bridge-based sensor.|
|DAQmx\_Val\_Force\_IEPESensor|15895|Force measurement using an IEPE Sensor.|
|DAQmx\_Val\_Pressure\_Bridge|15902|Pressure measurement using a bridge-based sensor.|
|DAQmx\_Val\_SoundPressure\_Microphone|10354|Sound pressure measurement using a microphone.|
|DAQmx\_Val\_Torque\_Bridge|15905|Torque measurement using a bridge-based sensor.|
|DAQmx\_Val\_TEDS\_Sensor|12531|Measurement type defined by TEDS.|
|DAQmx\_Val\_Charge|16105|Charge measurement.|

You can get this attribute using: 
`  `DAQmxGetPhysicalChanAttribute
# Input Configuration

# **DAQmx\_PhysicalChan\_AI\_TermCfgs**

|**Data Type**:|int32|
| :- | :- |
|**Description**:|Indicates the list of terminal configurations supported by the channel.|
|**Restrictions**:|Not Settable|
**Valid values**

|DAQmx\_Val\_Bit\_TermCfg\_RSE|1|RSE terminal configuration|
| :- | :- | :- |
|DAQmx\_Val\_Bit\_TermCfg\_NRSE|2|NRSE terminal configuration|
|DAQmx\_Val\_Bit\_TermCfg\_Diff|4|Differential terminal configuration|
|DAQmx\_Val\_Bit\_TermCfg\_PseudoDIFF|8|Pseudodifferential terminal configuration|

You can get this attribute using: 
`  `DAQmxGetPhysicalChanAttribute
# **DAQmx\_PhysicalChan\_AI\_InputSrcs**

|**Data Type**:|char\*|
| :- | :- |
|**Description**:|Indicates the list of input sources supported by the channel. Channels may support using the signal from the I/O connector or one of several calibration signals.|
|**Restrictions**:|Not Settable|

You can get this attribute using: 
`  `DAQmxGetPhysicalChanAttribute
# Signal Conditioning

# Sensor Power

# **DAQmx\_PhysicalChan\_AI\_SensorPower\_Types**

|**Data Type**:|int32\*|
| :- | :- |
|**Description**:|Indicates the types of power supplied to the sensor supported by this channel.|
|**Restrictions**:|Not Settable|

**Valid values**

|DAQmx\_Val\_DC|10050|Sensor power supply generates a single DC voltage level.|
| :- | :- | :- |
|DAQmx\_Val\_AC|10045|Sensor power supply generates an AC voltage.|
|DAQmx\_Val\_BipolarDC|16147|Sensor power supply generates a pair of DC voltage levels.|

You can get this attribute using: 
`  `DAQmxGetPhysicalChanAttribute
# **DAQmx\_PhysicalChan\_AI\_SensorPower\_VoltageRangeVals**

|**Data Type**:|float64\*|
| :- | :- |
|**Description**:|Indicates pairs of sensor power voltage ranges supported by this channel. Each pair consists of the low value followed by the high value.|
|**Restrictions**:|Not Settable|

You can get this attribute using: 
`  `DAQmxGetPhysicalChanAttribute
# Power Control

# **DAQmx\_PhysicalChan\_AI\_PowerControl\_Voltage**

|**Data Type**:|float64|
| :- | :- |
|**Description**:|Specifies the voltage level for the sensor's power supply.|

You can get/set/reset this attribute using: 
`  `DAQmxGetPhysicalChanAttribute
`  `DAQmxSetPhysicalChanAttribute
`  `DAQmxResetPhysicalChanAttribute
# **DAQmx\_PhysicalChan\_AI\_PowerControl\_Enable**

|**Data Type**:|bool32|
| :- | :- |
|**Description**:|Specifies whether to turn on the sensor's power supply.|

You can get/set/reset this attribute using: 
`  `DAQmxGetPhysicalChanAttribute
`  `DAQmxSetPhysicalChanAttribute
`  `DAQmxResetPhysicalChanAttribute
# **DAQmx\_PhysicalChan\_AI\_PowerControl\_Type**

|**Data Type**:|int32|
| :- | :- |
|**Description**:|Specifies the type of power supplied to the sensor.|

**Valid values**

|DAQmx\_Val\_DC|10050|Sensor power supply generates a single DC voltage level.|
| :- | :- | :- |
|DAQmx\_Val\_AC|10045|Sensor power supply generates an AC voltage.|
|DAQmx\_Val\_BipolarDC|16147|Sensor power supply generates a pair of DC voltage levels.|

You can get/set/reset this attribute using: 
`  `DAQmxGetPhysicalChanAttribute
`  `DAQmxSetPhysicalChanAttribute
`  `DAQmxResetPhysicalChanAttribute
# Status

# **DAQmx\_PhysicalChan\_AI\_SensorPower\_OpenChan**

|**Data Type**:|bool32|
| :- | :- |
|**Description**:|Indicates whether there is an open channel or undercurrent condition on the channel.|
|**Restrictions**:|Not Settable|

You can get this attribute using: 
`  `DAQmxGetPhysicalChanAttribute
# **DAQmx\_PhysicalChan\_AI\_SensorPower\_Overcurrent**

|**Data Type**:|bool32|
| :- | :- |
|**Description**:|Indicates whether there is an overcurrent condition on the channel.|
|**Restrictions**:|Not Settable|

You can get this attribute using: 
`  `DAQmxGetPhysicalChanAttribute
# Analog Output

# **DAQmx\_PhysicalChan\_AO\_SupportedOutputTypes**

|**Data Type**:|int32\*|
| :- | :- |
|**Description**:|Indicates the output types supported by the channel.|
|**Restrictions**:|Not Settable|

**Valid values**

|DAQmx\_Val\_Voltage|10322|Voltage generation.|
| :- | :- | :- |
|DAQmx\_Val\_Current|10134|Current generation.|
|DAQmx\_Val\_FuncGen|14750|Function generation.|

You can get this attribute using: 
`  `DAQmxGetPhysicalChanAttribute
# **DAQmx\_PhysicalChan\_AO\_SupportedPowerUpOutputTypes**

|**Data Type**:|int32\*|
| :- | :- |
|**Description**:|Indicates the power up output types supported by the channel.|
|**Restrictions**:|Not Settable|

**Valid values**

|DAQmx\_Val\_|10322|Voltage output.|
| :- | :- | :- |
|DAQmx\_Val\_|10134|Current output.|
|DAQmx\_Val\_|12527|High-impedance state.|

You can get this attribute using: 
`  `DAQmxGetPhysicalChanAttribute
# Output Configuration

# **DAQmx\_PhysicalChan\_AO\_TermCfgs**

|**Data Type**:|int32|
| :- | :- |
|**Description**:|Indicates the list of terminal configurations supported by the channel.|
|**Restrictions**:|Not Settable|
**Valid values**

|DAQmx\_Val\_Bit\_TermCfg\_RSE|1|RSE terminal configuration|
| :- | :- | :- |
|DAQmx\_Val\_Bit\_TermCfg\_NRSE|2|NRSE terminal configuration|
|DAQmx\_Val\_Bit\_TermCfg\_Diff|4|Differential terminal configuration|
|DAQmx\_Val\_Bit\_TermCfg\_PseudoDIFF|8|Pseudodifferential terminal configuration|

You can get this attribute using: 
`  `DAQmxGetPhysicalChanAttribute
# Advanced

# Manual Control

# **DAQmx\_PhysicalChan\_AO\_ManualControlEnable**

|**Data Type**:|bool32|
| :- | :- |
|**Description**:|Specifies if you can control the physical channel externally via a manual control located on the device. You cannot simultaneously control a channel manually and with NI-DAQmx.|

You can get/set/reset this attribute using: 
`  `DAQmxGetPhysicalChanAttribute
`  `DAQmxSetPhysicalChanAttribute
`  `DAQmxResetPhysicalChanAttribute
# **DAQmx\_PhysicalChan\_AO\_ManualControl\_ShortDetected**

|**Data Type**:|bool32|
| :- | :- |
|**Description**:|Indicates whether the physical channel is currently disabled due to a short detected on the channel.|
|**Restrictions**:|Not Settable|

You can get this attribute using: 
`  `DAQmxGetPhysicalChanAttribute
# **DAQmx\_PhysicalChan\_AO\_ManualControlAmplitude**

|**Data Type**:|float64|
| :- | :- |
|**Description**:|Indicates the current value of the front panel amplitude control for the physical channel in volts.|
|**Restrictions**:|Not Settable|

You can get this attribute using: 
`  `DAQmxGetPhysicalChanAttribute
# **DAQmx\_PhysicalChan\_AO\_ManualControlFreq**

|**Data Type**:|float64|
| :- | :- |
|**Description**:|Indicates the current value of the front panel frequency control for the physical channel in hertz.|
|**Restrictions**:|Not Settable|

You can get this attribute using: 
`  `DAQmxGetPhysicalChanAttribute
# Power Amplifier

# **DAQmx\_AO\_PowerAmp\_ChannelEnable**

|**Data Type**:|bool32|
| :- | :- |
|**Description**:|Specifies whether to enable or disable a channel for amplification. This property can also be used to check if a channel is enabled.|

You can get/set/reset this attribute using: 
`  `DAQmxGetPhysicalChanAttribute
`  `DAQmxSetPhysicalChanAttribute
`  `DAQmxResetPhysicalChanAttribute
# **DAQmx\_AO\_PowerAmp\_ScalingCoeff**

|**Data Type**:|float64\*|
| :- | :- |
|**Description**:|Indicates the coefficients of a polynomial equation used to scale from pre-amplified values.|
|**Restrictions**:|Not Settable|

You can get this attribute using: 
`  `DAQmxGetPhysicalChanAttribute
# **DAQmx\_AO\_PowerAmp\_Overcurrent**

|**Data Type**:|bool32|
| :- | :- |
|**Description**:|Indicates if the channel detected an overcurrent condition.|
|**Restrictions**:|Not Settable|

You can get this attribute using: 
`  `DAQmxGetPhysicalChanAttribute
# Calibration

# **DAQmx\_AO\_PowerAmp\_Gain**

|**Data Type**:|float64|
| :- | :- |
|**Description**:|Indicates the calibrated gain of the channel.|
|**Restrictions**:|Not Settable|

You can get this attribute using: 
`  `DAQmxGetPhysicalChanAttribute
# **DAQmx\_AO\_PowerAmp\_Offset**

|**Data Type**:|float64|
| :- | :- |
|**Description**:|Indicates the calibrated offset of the channel in volts.|
|**Restrictions**:|Not Settable|

You can get this attribute using: 
`  `DAQmxGetPhysicalChanAttribute
# Digital Input

# **DAQmx\_PhysicalChan\_DI\_PortWidth**

|**Data Type**:|uInt32|
| :- | :- |
|**Description**:|Indicates in bits the width of digital input port.|
|**Restrictions**:|Not Settable|

You can get this attribute using: 
`  `DAQmxGetPhysicalChanAttribute
# Input Timing

# **DAQmx\_PhysicalChan\_DI\_SampClkSupported**

|**Data Type**:|bool32|
| :- | :- |
|**Description**:|Indicates if the sample clock timing type is supported for the digital input physical channel.|
|**Restrictions**:|Not Settable|

You can get this attribute using: 
`  `DAQmxGetPhysicalChanAttribute
# **DAQmx\_PhysicalChan\_DI\_SampModes**

|**Data Type**:|int32\*|
| :- | :- |
|**Description**:|Indicates the sample modes supported by devices that support sample clocked digital input.|
|**Restrictions**:|Not Settable|

**Valid values**

|DAQmx\_Val\_FiniteSamps|10178|Acquire or generate a finite number of samples.|
| :- | :- | :- |
|DAQmx\_Val\_ContSamps|10123|Acquire or generate samples until you stop the task.|
|DAQmx\_Val\_HWTimedSinglePoint|12522|Acquire or generate samples continuously using hardware timing without a buffer. Hardware timed single point sample mode is supported only for the sample clock and change detection timing types.|

You can get this attribute using: 
`  `DAQmxGetPhysicalChanAttribute
# **DAQmx\_PhysicalChan\_DI\_ChangeDetectSupported**

|**Data Type**:|bool32|
| :- | :- |
|**Description**:|Indicates if the change detection timing type is supported for the digital input physical channel.|
|**Restrictions**:|Not Settable|

You can get this attribute using: 
`  `DAQmxGetPhysicalChanAttribute
# Digital Output

# **DAQmx\_PhysicalChan\_DO\_PortWidth**

|**Data Type**:|uInt32|
| :- | :- |
|**Description**:|Indicates in bits the width of digital output port.|
|**Restrictions**:|Not Settable|

You can get this attribute using: 
`  `DAQmxGetPhysicalChanAttribute
# Output Timing

# **DAQmx\_PhysicalChan\_DO\_SampClkSupported**

|**Data Type**:|bool32|
| :- | :- |
|**Description**:|Indicates if the sample clock timing type is supported for the digital output physical channel.|
|**Restrictions**:|Not Settable|

You can get this attribute using: 
`  `DAQmxGetPhysicalChanAttribute
# **DAQmx\_PhysicalChan\_DO\_SampModes**

|**Data Type**:|int32\*|
| :- | :- |
|**Description**:|Indicates the sample modes supported by devices that support sample clocked digital output.|
|**Restrictions**:|Not Settable|

**Valid values**

|DAQmx\_Val\_FiniteSamps|10178|Acquire or generate a finite number of samples.|
| :- | :- | :- |
|DAQmx\_Val\_ContSamps|10123|Acquire or generate samples until you stop the task.|
|DAQmx\_Val\_HWTimedSinglePoint|12522|Acquire or generate samples continuously using hardware timing without a buffer. Hardware timed single point sample mode is supported only for the sample clock and change detection timing types.|

You can get this attribute using: 
`  `DAQmxGetPhysicalChanAttribute
# Counter Input

# **DAQmx\_PhysicalChan\_CI\_SupportedMeasTypes**

|**Data Type**:|int32\*|
| :- | :- |
|**Description**:|Indicates the measurement types supported by the channel.|
|**Restrictions**:|Not Settable|

**Valid values**

|DAQmx\_Val\_CountEdges|10125|Count edges of a digital signal.|
| :- | :- | :- |
|DAQmx\_Val\_Freq|10179|Measure the frequency of a digital signal.|
|DAQmx\_Val\_Period|10256|Measure the period of a digital signal.|
|DAQmx\_Val\_PulseWidth|10359|Measure the width of a pulse of a digital signal.|
|DAQmx\_Val\_SemiPeriod|10289|Measure the time between state transitions of a digital signal.|
|DAQmx\_Val\_PulseFrequency|15864|Pulse measurement, returning the result as frequency and duty cycle.|
|DAQmx\_Val\_PulseTime|15865|Pulse measurement, returning the result as high time and low time.|
|DAQmx\_Val\_PulseTicks|15866|Pulse measurement, returning the result as high ticks and low ticks.|
|DAQmx\_Val\_DutyCycle|16070|Measure the duty cycle of a digital signal.|
|DAQmx\_Val\_Position\_AngEncoder|10360|Angular position measurement using an angular encoder.|
|DAQmx\_Val\_Position\_LinEncoder|10361|Linear position measurement using a linear encoder.|
|DAQmx\_Val\_Velocity\_AngEncoder|16078|Angular velocity measurement using an angular encoder.|
|DAQmx\_Val\_Velocity\_LinEncoder|16079|Linear velocity measurement using a linear encoder.|
|DAQmx\_Val\_TwoEdgeSep|10267|Measure time between edges of two digital signals.|
|DAQmx\_Val\_GPS\_Timestamp|10362|Timestamp measurement, synchronizing the counter to a GPS receiver.|

You can get this attribute using: 
`  `DAQmxGetPhysicalChanAttribute
# Counter Output

# **DAQmx\_PhysicalChan\_CO\_SupportedOutputTypes**

|**Data Type**:|int32\*|
| :- | :- |
|**Description**:|Indicates the output types supported by the channel.|
|**Restrictions**:|Not Settable|

**Valid values**

|DAQmx\_Val\_Pulse\_Time|10269|Generate pulses defined by the time the pulse is at a low state and the time the pulse is at a high state.|
| :- | :- | :- |
|DAQmx\_Val\_Pulse\_Freq|10119|Generate digital pulses defined by frequency and duty cycle.|
|DAQmx\_Val\_Pulse\_Ticks|10268|Generate digital pulses defined by the number of timebase ticks that the pulse is at a low state and the number of timebase ticks that the pulse is at a high state.|

You can get this attribute using: 
`  `DAQmxGetPhysicalChanAttribute
# TEDS

# **DAQmx\_PhysicalChan\_TEDS\_MfgID**

|**Data Type**:|uInt32|
| :- | :- |
|**Description**:|Indicates the manufacturer ID of the sensor.|
|**Restrictions**:|Not Settable|

You can get this attribute using: 
`  `DAQmxGetPhysicalChanAttribute
# **DAQmx\_PhysicalChan\_TEDS\_ModelNum**

|**Data Type**:|uInt32|
| :- | :- |
|**Description**:|Indicates the model number of the sensor.|
|**Restrictions**:|Not Settable|

You can get this attribute using: 
`  `DAQmxGetPhysicalChanAttribute
# **DAQmx\_PhysicalChan\_TEDS\_SerialNum**

|**Data Type**:|uInt32|
| :- | :- |
|**Description**:|Indicates the serial number of the sensor.|
|**Restrictions**:|Not Settable|

You can get this attribute using: 
`  `DAQmxGetPhysicalChanAttribute
# **DAQmx\_PhysicalChan\_TEDS\_VersionNum**

|**Data Type**:|uInt32|
| :- | :- |
|**Description**:|Indicates the version number of the sensor.|
|**Restrictions**:|Not Settable|

You can get this attribute using: 
`  `DAQmxGetPhysicalChanAttribute
# **DAQmx\_PhysicalChan\_TEDS\_VersionLetter**

|**Data Type**:|char\*|
| :- | :- |
|**Description**:|Indicates the version letter of the sensor.|
|**Restrictions**:|Not Settable|

You can get this attribute using: 
`  `DAQmxGetPhysicalChanAttribute
# **DAQmx\_PhysicalChan\_TEDS\_BitStream**

|**Data Type**:|uInt8\*|
| :- | :- |
|**Description**:|Indicates the TEDS binary bitstream without checksums.|
|**Restrictions**:|Not Settable|

You can get this attribute using: 
`  `DAQmxGetPhysicalChanAttribute
# **DAQmx\_PhysicalChan\_TEDS\_TemplateIDs**

|**Data Type**:|uInt32\*|
| :- | :- |
|**Description**:|Indicates the IDs of the templates in the bitstream in [DAQmx_PhysicalChan_TEDS_BitStream](#chmtopic786).|
|**Restrictions**:|Not Settable|

You can get this attribute using: 
`  `DAQmxGetPhysicalChanAttribute

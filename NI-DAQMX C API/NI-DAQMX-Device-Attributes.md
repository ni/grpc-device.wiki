# Device Attributes

See [how to get and set attributes](https://github.com/ni/grpc-device/wiki/NI-DAQMX-Getting-And-Setting-Attributes).

  - [**DAQmx\_Dev\_IsSimulated**](#DAQmx_Dev_IsSimulated)
  - [**Identification**](#identification)
    - [**DAQmx\_Dev\_ProductCategory**](#DAQmx_Dev_ProductCategory)
    - [**DAQmx\_Dev\_ProductType**](#DAQmx_Dev_ProductType)
    - [**DAQmx\_Dev\_ProductNum**](#DAQmx_Dev_ProductNum)
    - [**DAQmx\_Dev\_SerialNum**](#DAQmx_Dev_SerialNum)
    - [**Accessory**](#accessory)
      - [**DAQmx\_Dev\_Accessory\_ProductTypes**](#DAQmx_Dev_Accessory_ProductTypes)
      - [**DAQmx\_Dev\_Accessory\_ProductNums**](#DAQmx_Dev_Accessory_ProductNums)
      - [**DAQmx\_Dev\_Accessory\_SerialNums**](#DAQmx_Dev_Accessory_SerialNums)
    - [**DAQmx\_Carrier\_SerialNum**](#DAQmx_Carrier_SerialNum)
    - [**Fielddaq**](#fielddaq)
      - [**DAQmx\_FieldDAQ\_DevName**](#DAQmx_FieldDAQ_DevName)
      - [**DAQmx\_FieldDAQ\_BankDevNames**](#DAQmx_FieldDAQ_BankDevNames)
  - [**Chassis**](#chassis)
    - [**DAQmx\_Dev\_Chassis\_ModuleDevNames**](#DAQmx_Dev_Chassis_ModuleDevNames)
  - [**Triggering**](#triggering)
    - [**DAQmx\_Dev\_AnlgTrigSupported**](#DAQmx_Dev_AnlgTrigSupported)
    - [**DAQmx\_Dev\_DigTrigSupported**](#DAQmx_Dev_DigTrigSupported)
    - [**DAQmx\_Dev\_TimeTrigSupported**](#DAQmx_Dev_TimeTrigSupported)
  - [**I/O Type**](#i/o_type)
    - [**Analog Input**](#analog_input)
      - [**DAQmx\_Dev\_AI\_PhysicalChans**](#DAQmx_Dev_AI_PhysicalChans)
      - [**DAQmx\_Dev\_AI\_SupportedMeasTypes**](#DAQmx_Dev_AI_SupportedMeasTypes)
      - [**Timing**](#analog_input_timing)
        - [**DAQmx\_Dev\_AI\_MaxSingleChanRate**](#DAQmx_Dev_AI_MaxSingleChanRate)
        - [**DAQmx\_Dev\_AI\_MaxMultiChanRate**](#DAQmx_Dev_AI_MaxMultiChanRate)
        - [**DAQmx\_Dev\_AI\_MinRate**](#DAQmx_Dev_AI_MinRate)
        - [**DAQmx\_Dev\_AI\_SimultaneousSamplingSupported**](#DAQmx_Dev_AI_SimultaneousSamplingSupported)
        - [**DAQmx\_Dev\_AI\_NumSampTimingEngines**](#DAQmx_Dev_AI_NumSampTimingEngines)
        - [**DAQmx\_Dev\_AI\_SampModes**](#DAQmx_Dev_AI_SampModes)
        - [**DAQmx\_Dev\_AI\_NumSyncPulseSrcs**](#DAQmx_Dev_AI_NumSyncPulseSrcs)
      - [**Trigger**](#analog_input_trigger)
        - [**DAQmx\_Dev\_AI\_TrigUsage**](#DAQmx_Dev_AI_TrigUsage)
      - [**Voltage**](#analog_input_voltage)
        - [**DAQmx\_Dev\_AI\_VoltageRngs**](#DAQmx_Dev_AI_VoltageRngs)
        - [**Internal Excitation**](#voltage_internal_excitation)
          - [**DAQmx\_Dev\_AI\_VoltageIntExcitDiscreteVals**](#DAQmx_Dev_AI_VoltageIntExcitDiscreteVals)
          - [**DAQmx\_Dev\_AI\_VoltageIntExcitRangeVals**](#DAQmx_Dev_AI_VoltageIntExcitRangeVals)
      - [**Charge**](#charge)
        - [**DAQmx\_Dev\_AI\_ChargeRngs**](#DAQmx_Dev_AI_ChargeRngs)
      - [**Current**](#analog_input_current)
        - [**DAQmx\_Dev\_AI\_CurrentRngs**](#DAQmx_Dev_AI_CurrentRngs)
        - [**Internal Excitation**](#current_internal_excitation)
          - [**DAQmx\_Dev\_AI\_CurrentIntExcitDiscreteVals**](#DAQmx_Dev_AI_CurrentIntExcitDiscreteVals)
      - [**Bridge**](#bridge)
        - [**DAQmx\_Dev\_AI\_BridgeRngs**](#DAQmx_Dev_AI_BridgeRngs)
      - [**Resistance**](#resistance)
        - [**DAQmx\_Dev\_AI\_ResistanceRngs**](#DAQmx_Dev_AI_ResistanceRngs)
      - [**Frequency**](#frequency)
        - [**DAQmx\_Dev\_AI\_FreqRngs**](#DAQmx_Dev_AI_FreqRngs)
      - [**DAQmx\_Dev\_AI\_Gains**](#DAQmx_Dev_AI_Gains)
      - [**DAQmx\_Dev\_AI\_Couplings**](#DAQmx_Dev_AI_Couplings)
      - [**Filter**](#filter)
        - [**Analog Low Pass**](#analog_low_pass)
          - [**Cutoff Frequency**](#analog_cutoff_frequency)
            - [**DAQmx\_Dev\_AI\_LowpassCutoffFreqDiscreteVals**](#DAQmx_Dev_AI_LowpassCutoffFreqDiscreteVals)
            - [**DAQmx\_Dev\_AI\_LowpassCutoffFreqRangeVals**](#DAQmx_Dev_AI_LowpassCutoffFreqRangeVals)
        - [**Digital Filter**](#digital_filter)
          - [**DAQmx\_AI\_DigFltr\_Types**](#DAQmx_AI_DigFltr_Types)
          - [**Low Pass**](#low_pass)
            - [**Cutoff Frequency**](#digital_cutoff_frequency)
              - [**DAQmx\_Dev\_AI\_DigFltr\_LowpassCutoffFreqDiscreteVals**](#DAQmx_Dev_AI_DigFltr_LowpassCutoffFreqDiscreteVals)
              - [**DAQmx\_Dev\_AI\_DigFltr\_LowpassCutoffFreqRangeVals**](#DAQmx_Dev_AI_DigFltr_LowpassCutoffFreqRangeVals)
    - [**Analog Output**](#analog_output)
      - [**DAQmx\_Dev\_AO\_PhysicalChans**](#DAQmx_Dev_AO_PhysicalChans)
      - [**DAQmx\_Dev\_AO\_SupportedOutputTypes**](#DAQmx_Dev_AO_SupportedOutputTypes)
      - [**Timing**](#analog_output_timing)
        - [**DAQmx\_Dev\_AO\_MaxRate**](#DAQmx_Dev_AO_MaxRate)
        - [**DAQmx\_Dev\_AO\_MinRate**](#DAQmx_Dev_AO_MinRate)
        - [**DAQmx\_Dev\_AO\_SampClkSupported**](#DAQmx_Dev_AO_SampClkSupported)
        - [**DAQmx\_Dev\_AO\_NumSampTimingEngines**](#DAQmx_Dev_AO_NumSampTimingEngines)
        - [**DAQmx\_Dev\_AO\_SampModes**](#DAQmx_Dev_AO_SampModes)
        - [**DAQmx\_Dev\_AO\_NumSyncPulseSrcs**](#DAQmx_Dev_AO_NumSyncPulseSrcs)
      - [**Trigger**](#analog_output_trigger)
        - [**DAQmx\_Dev\_AO\_TrigUsage**](#DAQmx_Dev_AO_TrigUsage)
      - [**Voltage**](#analog_output_voltage)
        - [**DAQmx\_Dev\_AO\_VoltageRngs**](#DAQmx_Dev_AO_VoltageRngs)
      - [**Current**](#analog_output_current)
        - [**DAQmx\_Dev\_AO\_CurrentRngs**](#DAQmx_Dev_AO_CurrentRngs)
      - [**DAQmx\_Dev\_AO\_Gains**](#DAQmx_Dev_AO_Gains)
    - [**Digital Input**](#digital_input)
      - [**DAQmx\_Dev\_DI\_Lines**](#DAQmx_Dev_DI_Lines)
      - [**DAQmx\_Dev\_DI\_Ports**](#DAQmx_Dev_DI_Ports)
      - [**Timing**](#digital_input_timing)
        - [**DAQmx\_Dev\_DI\_MaxRate**](#DAQmx_Dev_DI_MaxRate)
        - [**DAQmx\_Dev\_DI\_NumSampTimingEngines**](#DAQmx_Dev_DI_NumSampTimingEngines)
      - [**Trigger**](#digital_input_trigger)
        - [**DAQmx\_Dev\_DI\_TrigUsage**](#DAQmx_Dev_DI_TrigUsage)
    - [**Digital Output**](#digital_output)
      - [**DAQmx\_Dev\_DO\_Lines**](#DAQmx_Dev_DO_Lines)
      - [**DAQmx\_Dev\_DO\_Ports**](#DAQmx_Dev_DO_Ports)
      - [**Timing**](#digital_output_timing)
        - [**DAQmx\_Dev\_DO\_MaxRate**](#DAQmx_Dev_DO_MaxRate)
        - [**DAQmx\_Dev\_DO\_NumSampTimingEngines**](#DAQmx_Dev_DO_NumSampTimingEngines)
      - [**Trigger**](#digital_output_trigger)
        - [**DAQmx\_Dev\_DO\_TrigUsage**](#DAQmx_Dev_DO_TrigUsage)
    - [**Counter Input**](#counter_input)
      - [**DAQmx\_Dev\_CI\_PhysicalChans**](#DAQmx_Dev_CI_PhysicalChans)
      - [**DAQmx\_Dev\_CI\_SupportedMeasTypes**](#DAQmx_Dev_CI_SupportedMeasTypes)
      - [**Trigger**](#counter_input_trigger)
        - [**DAQmx\_Dev\_CI\_TrigUsage**](#DAQmx_Dev_CI_TrigUsage)
      - [**Timing**](#counter_input_timing)
        - [**DAQmx\_Dev\_CI\_SampClkSupported**](#DAQmx_Dev_CI_SampClkSupported)
        - [**DAQmx\_Dev\_CI\_SampModes**](#DAQmx_Dev_CI_SampModes)
      - [**DAQmx\_Dev\_CI\_MaxSize**](#DAQmx_Dev_CI_MaxSize)
      - [**DAQmx\_Dev\_CI\_MaxTimebase**](#DAQmx_Dev_CI_MaxTimebase)
    - [**Counter Output**](#counter_output)
      - [**DAQmx\_Dev\_CO\_PhysicalChans**](#DAQmx_Dev_CO_PhysicalChans)
      - [**DAQmx\_Dev\_CO\_SupportedOutputTypes**](#DAQmx_Dev_CO_SupportedOutputTypes)
      - [**Timing**](#counter_output_timing)
        - [**DAQmx\_Dev\_CO\_SampClkSupported**](#DAQmx_Dev_CO_SampClkSupported)
        - [**DAQmx\_Dev\_CO\_SampModes**](#DAQmx_Dev_CO_SampModes)
      - [**Trigger**](#counter_output_trigger)
        - [**DAQmx\_Dev\_CO\_TrigUsage**](#DAQmx_Dev_CO_TrigUsage)
      - [**DAQmx\_Dev\_CO\_MaxSize**](#DAQmx_Dev_CO_MaxSize)
      - [**DAQmx\_Dev\_CO\_MaxTimebase**](#DAQmx_Dev_CO_MaxTimebase)
  - [**TEDS**](#teds)
    - [**DAQmx\_Dev\_TEDS\_HWTEDSSupported**](#DAQmx_Dev_TEDS_HWTEDSSupported)
  - [**Bus**](#bus)
    - [**DAQmx\_Dev\_NumDMAChans**](#DAQmx_Dev_NumDMAChans)
  - [**Location**](#location)
    - [**DAQmx\_Dev\_BusType**](#DAQmx_Dev_BusType)
    - [**Pci**](#pci)
      - [**DAQmx\_Dev\_PCI\_BusNum**](#DAQmx_Dev_PCI_BusNum)
      - [**DAQmx\_Dev\_PCI\_DevNum**](#DAQmx_Dev_PCI_DevNum)
    - [**Pxi**](#pxi)
      - [**DAQmx\_Dev\_PXI\_ChassisNum**](#DAQmx_Dev_PXI_ChassisNum)
      - [**DAQmx\_Dev\_PXI\_SlotNum**](#DAQmx_Dev_PXI_SlotNum)
    - [**Compactdaq**](#compactdaq)
      - [**DAQmx\_Dev\_CompactDAQ\_ChassisDevName**](#DAQmx_Dev_CompactDAQ_ChassisDevName)
      - [**DAQmx\_Dev\_CompactDAQ\_SlotNum**](#DAQmx_Dev_CompactDAQ_SlotNum)
    - [**Compactrio**](#compactrio)
      - [**DAQmx\_Dev\_CompactRIO\_ChassisDevName**](#DAQmx_Dev_CompactRIO_ChassisDevName)
      - [**DAQmx\_Dev\_CompactRIO\_SlotNum**](#DAQmx_Dev_CompactRIO_SlotNum)
    - [**Tcp/ip**](#tcp/ip)
      - [**DAQmx\_Dev\_TCPIP\_Hostname**](#DAQmx_Dev_TCPIP_Hostname)
      - [**DAQmx\_Dev\_TCPIP\_EthernetIP**](#DAQmx_Dev_TCPIP_EthernetIP)
      - [**DAQmx\_Dev\_TCPIP\_WirelessIP**](#DAQmx_Dev_TCPIP_WirelessIP)
  - [**DAQmx\_Dev\_Terminals**](#DAQmx_Dev_Terminals)
  - [**Time**](#time)
    - [**DAQmx\_Dev\_NumTimeTrigs**](#DAQmx_Dev_NumTimeTrigs)
    - [**DAQmx\_Dev\_NumTimestampEngines**](#DAQmx_Dev_NumTimestampEngines)
# **DAQmx\_Dev\_IsSimulated**

|**Data Type**:|bool32|
| :- | :- |
|**Description**:|Indicates if the device is a simulated device.|
|**Restrictions**:|Not Settable|

You can get this attribute using: 
`  `DAQmxGetDeviceAttribute
# Identification

# **DAQmx\_Dev\_ProductCategory**

|**Data Type**:|int32|
| :- | :- |
|**Description**:|Indicates the product category of the device. This category corresponds to the category displayed in MAX when creating NI-DAQmx simulated devices.|
|**Restrictions**:|Not Settable|

**Valid values**

|DAQmx\_Val\_MSeriesDAQ|14643|M Series DAQ.|
| :- | :- | :- |
|DAQmx\_Val\_XSeriesDAQ|15858|X Series DAQ.|
|DAQmx\_Val\_ESeriesDAQ|14642|E Series DAQ.|
|DAQmx\_Val\_SSeriesDAQ|14644|S Series DAQ.|
|DAQmx\_Val\_BSeriesDAQ|14662|B Series DAQ.|
|DAQmx\_Val\_SCSeriesDAQ|14645|SC Series DAQ.|
|DAQmx\_Val\_USBDAQ|14646|USB DAQ.|
|DAQmx\_Val\_AOSeries|14647|AO Series.|
|DAQmx\_Val\_DigitalIO|14648|Digital I/O.|
|DAQmx\_Val\_TIOSeries|14661|TIO Series.|
|DAQmx\_Val\_DynamicSignalAcquisition|14649|Dynamic Signal Acquisition.|
|DAQmx\_Val\_Switches|14650|Switches.|
|DAQmx\_Val\_CompactDAQChassis|14658|CompactDAQ chassis.|
|DAQmx\_Val\_CompactRIOChassis|16144|CompactRIO Chassis.|
|DAQmx\_Val\_CSeriesModule|14659|C Series I/O module.|
|DAQmx\_Val\_SCXIModule|14660|SCXI module.|
|DAQmx\_Val\_SCCConnectorBlock|14704|SCC Connector Block.|
|DAQmx\_Val\_SCCModule|14705|SCC Module.|
|DAQmx\_Val\_NIELVIS|14755|NI ELVIS.|
|DAQmx\_Val\_NetworkDAQ|14829|Network DAQ.|
|DAQmx\_Val\_SCExpress|15886|SC Express.|
|DAQmx\_Val\_FieldDAQ|16151|FieldDAQ.|
|DAQmx\_Val\_Unknown|12588|Unknown category.|

You can get this attribute using: 
`  `DAQmxGetDeviceAttribute
# **DAQmx\_Dev\_ProductType**

|**Data Type**:|char\*|
| :- | :- |
|**Description**:|Indicates the product name of the device.|
|**Restrictions**:|Not Settable|

You can get this attribute using: 
`  `DAQmxGetDeviceAttribute
# **DAQmx\_Dev\_ProductNum**

|**Data Type**:|uInt32|
| :- | :- |
|**Description**:|Indicates the unique hardware identification number for the device.|
|**Restrictions**:|Not Settable|

You can get this attribute using: 
`  `DAQmxGetDeviceAttribute
# **DAQmx\_Dev\_SerialNum**

|**Data Type**:|uInt32|
| :- | :- |
|**Description**:|Indicates the serial number of the device. This value is zero if the device does not have a serial number.|
|**Restrictions**:|Not Settable|

You can get this attribute using: 
`  `DAQmxGetDeviceAttribute
# Accessory

# **DAQmx\_Dev\_Accessory\_ProductTypes**

|**Data Type**:|char\*|
| :- | :- |
|**Description**:|Indicates the model names of accessories connected to the device. Each array element corresponds to a connector. For example, index 0 corresponds to connector 0. The array contains an empty string for each connector with no accessory connected.|
|**Restrictions**:|Not Settable|

You can get this attribute using: 
`  `DAQmxGetDeviceAttribute
# **DAQmx\_Dev\_Accessory\_ProductNums**

|**Data Type**:|uInt32\*|
| :- | :- |
|**Description**:|Indicates the unique hardware identification number for accessories connected to the device. Each array element corresponds to a connector. For example, index 0 corresponds to connector 0. The array contains 0 for each connector with no accessory connected.|
|**Restrictions**:|Not Settable|

You can get this attribute using: 
`  `DAQmxGetDeviceAttribute
# **DAQmx\_Dev\_Accessory\_SerialNums**

|**Data Type**:|uInt32\*|
| :- | :- |
|**Description**:|Indicates the serial number for accessories connected to the device. Each array element corresponds to a connector. For example, index 0 corresponds to connector 0. The array contains 0 for each connector with no accessory connected.|
|**Restrictions**:|Not Settable|

You can get this attribute using: 
`  `DAQmxGetDeviceAttribute
# **DAQmx\_Carrier\_SerialNum**

|**Data Type**:|uInt32|
| :- | :- |
|**Description**:|Indicates the serial number of the device carrier. This value is zero if the carrier does not have a serial number.|
|**Restrictions**:|Not Settable|

You can get this attribute using: 
`  `DAQmxGetDeviceAttribute
# Fielddaq

# **DAQmx\_FieldDAQ\_DevName**

|**Data Type**:|char\*|
| :- | :- |
|**Description**:|Indicates the parent device which this bank is located in.|
|**Restrictions**:|Not Settable|

You can get this attribute using: 
`  `DAQmxGetDeviceAttribute
# **DAQmx\_FieldDAQ\_BankDevNames**

|**Data Type**:|char\*|
| :- | :- |
|**Description**:|Indicates an array containing the names of the banks in the FieldDAQ.|
|**Restrictions**:|Not Settable|

You can get this attribute using: 
`  `DAQmxGetDeviceAttribute
# Chassis

# **DAQmx\_Dev\_Chassis\_ModuleDevNames**

|**Data Type**:|char\*|
| :- | :- |
|**Description**:|Indicates an array containing the names of the modules in the chassis.|
|**Restrictions**:|Not Settable|

You can get this attribute using: 
`  `DAQmxGetDeviceAttribute
# Triggering

# **DAQmx\_Dev\_AnlgTrigSupported**

|**Data Type**:|bool32|
| :- | :- |
|**Description**:|Indicates if the device supports analog triggering.|
|**Restrictions**:|Not Settable|

You can get this attribute using: 
`  `DAQmxGetDeviceAttribute
# **DAQmx\_Dev\_DigTrigSupported**

|**Data Type**:|bool32|
| :- | :- |
|**Description**:|Indicates if the device supports digital triggering.|
|**Restrictions**:|Not Settable|

You can get this attribute using: 
`  `DAQmxGetDeviceAttribute
# **DAQmx\_Dev\_TimeTrigSupported**

|**Data Type**:|bool32|
| :- | :- |
|**Description**:|Indicates whether the device supports time triggering.|
|**Restrictions**:|Not Settable|

You can get this attribute using: 
`  `DAQmxGetDeviceAttribute
# I/O Type

# Analog Input

# **DAQmx\_Dev\_AI\_PhysicalChans**

|**Data Type**:|char\*|
| :- | :- |
|**Description**:|Indicates an array containing the names of the analog input physical channels available on the device.|
|**Restrictions**:|Not Settable|

You can get this attribute using: 
`  `DAQmxGetDeviceAttribute
# **DAQmx\_Dev\_AI\_SupportedMeasTypes**

|**Data Type**:|int32\*|
| :- | :- |
|**Description**:|Indicates the measurement types supported by the physical channels of the device. Refer to [DAQmx_PhysicalChan_AI_SupportedMeasTypes](#chmtopic750) for information on specific channels.|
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
`  `DAQmxGetDeviceAttribute
# Analog Input Timing

# **DAQmx\_Dev\_AI\_MaxSingleChanRate**

|**Data Type**:|float64|
| :- | :- |
|**Description**:|Indicates the maximum rate for an analog input task if the task contains only a single channel from this device.|
|**Restrictions**:|Not Settable|

You can get this attribute using: 
`  `DAQmxGetDeviceAttribute
# **DAQmx\_Dev\_AI\_MaxMultiChanRate**

|**Data Type**:|float64|
| :- | :- |
|**Description**:|Indicates the maximum sampling rate for an analog input task from this device. To find the maximum rate for the task, take the minimum of [DAQmx_Dev_AI_MaxSingleChanRate](#chmtopic614) or the indicated sampling rate of this device divided by the number of channels to acquire data from (including cold-junction compensation and autozero channels).|
|**Restrictions**:|Not Settable|

You can get this attribute using: 
`  `DAQmxGetDeviceAttribute
# **DAQmx\_Dev\_AI\_MinRate**

|**Data Type**:|float64|
| :- | :- |
|**Description**:|Indicates the minimum rate for an analog input task on this device. NI-DAQmx returns a warning or error if you attempt to sample at a slower rate.|
|**Restrictions**:|Not Settable|

You can get this attribute using: 
`  `DAQmxGetDeviceAttribute
# **DAQmx\_Dev\_AI\_SimultaneousSamplingSupported**

|**Data Type**:|bool32|
| :- | :- |
|**Description**:|Indicates if the device supports simultaneous sampling.|
|**Restrictions**:|Not Settable|

You can get this attribute using: 
`  `DAQmxGetDeviceAttribute
# **DAQmx\_Dev\_AI\_NumSampTimingEngines**

|**Data Type**:|uInt32|
| :- | :- |
|**Description**:|Indicates the number of Analog Input sample timing engines supported by the device.|
|**Restrictions**:|Not Settable|

You can get this attribute using: 
`  `DAQmxGetDeviceAttribute
# **DAQmx\_Dev\_AI\_SampModes**

|**Data Type**:|int32\*|
| :- | :- |
|**Description**:|Indicates sample modes supported by devices that support sample clocked analog input.|
|**Restrictions**:|Not Settable|

**Valid values**

|DAQmx\_Val\_FiniteSamps|10178|Acquire or generate a finite number of samples.|
| :- | :- | :- |
|DAQmx\_Val\_ContSamps|10123|Acquire or generate samples until you stop the task.|
|DAQmx\_Val\_HWTimedSinglePoint|12522|Acquire or generate samples continuously using hardware timing without a buffer. Hardware timed single point sample mode is supported only for the sample clock and change detection timing types.|

You can get this attribute using: 
`  `DAQmxGetDeviceAttribute
# **DAQmx\_Dev\_AI\_NumSyncPulseSrcs**

|**Data Type**:|uInt32|
| :- | :- |
|**Description**:|Indicates the number of Analog Input synchronization pulse sources supported by the device.|
|**Restrictions**:|Not Settable|

You can get this attribute using: 
`  `DAQmxGetDeviceAttribute
# Analog Input Trigger

# **DAQmx\_Dev\_AI\_TrigUsage**

|**Data Type**:|int32|
| :- | :- |
|**Description**:|Indicates the triggers supported by this device for an analog input task.|
|**Restrictions**:|Not Settable|
**Valid values**

|DAQmx\_Val\_Bit\_TriggerUsageTypes\_Advance|1|Device supports advance triggers|
| :- | :- | :- |
|DAQmx\_Val\_Bit\_TriggerUsageTypes\_Pause|2|Device supports pause triggers|
|DAQmx\_Val\_Bit\_TriggerUsageTypes\_Reference|4|Device supports reference triggers|
|DAQmx\_Val\_Bit\_TriggerUsageTypes\_Start|8|Device supports start triggers|
|DAQmx\_Val\_Bit\_TriggerUsageTypes\_Handshake|16|Device supports handshake triggers|
|DAQmx\_Val\_Bit\_TriggerUsageTypes\_ArmStart|32|Device supports arm start triggers|

You can get this attribute using: 
`  `DAQmxGetDeviceAttribute
# Analog Input Voltage

# **DAQmx\_Dev\_AI\_VoltageRngs**

|**Data Type**:|float64\*|
| :- | :- |
|**Description**:|Indicates pairs of input voltage ranges supported by this device. Each pair consists of the low value, followed by the high value.|
|**Restrictions**:|Not Settable|

You can get this attribute using: 
`  `DAQmxGetDeviceAttribute
# Voltage Internal Excitation

# **DAQmx\_Dev\_AI\_VoltageIntExcitDiscreteVals**

|**Data Type**:|float64\*|
| :- | :- |
|**Description**:|Indicates the set of discrete internal voltage excitation values supported by this device. If the device supports ranges of internal excitation values, use [DAQmx_Dev_AI_VoltageIntExcitRangeVals](#chmtopic624) to determine supported excitation values.|
|**Restrictions**:|Not Settable|

You can get this attribute using: 
`  `DAQmxGetDeviceAttribute
# **DAQmx\_Dev\_AI\_VoltageIntExcitRangeVals**

|**Data Type**:|float64\*|
| :- | :- |
|**Description**:|Indicates pairs of internal voltage excitation ranges supported by this device. Each pair consists of the low value, followed by the high value. If the device supports a set of discrete internal excitation values, use [DAQmx_Dev_AI_VoltageIntExcitDiscreteVals](#chmtopic623) to determine the supported excitation values.|
|**Restrictions**:|Not Settable|

You can get this attribute using: 
`  `DAQmxGetDeviceAttribute
# Charge

# **DAQmx\_Dev\_AI\_ChargeRngs**

|**Data Type**:|float64\*|
| :- | :- |
|**Description**:|Indicates in coulombs pairs of input charge ranges for the device. Each pair consists of the low value followed by the high value.|
|**Restrictions**:|Not Settable|

You can get this attribute using: 
`  `DAQmxGetDeviceAttribute
# Analog Input Current

# **DAQmx\_Dev\_AI\_CurrentRngs**

|**Data Type**:|float64\*|
| :- | :- |
|**Description**:|Indicates the pairs of current input ranges supported by this device. Each pair consists of the low value, followed by the high value.|
|**Restrictions**:|Not Settable|

You can get this attribute using: 
`  `DAQmxGetDeviceAttribute
# Current Internal Excitation

# **DAQmx\_Dev\_AI\_CurrentIntExcitDiscreteVals**

|**Data Type**:|float64\*|
| :- | :- |
|**Description**:|Indicates the set of discrete internal current excitation values supported by this device.|
|**Restrictions**:|Not Settable|

You can get this attribute using: 
`  `DAQmxGetDeviceAttribute
# Bridge

# **DAQmx\_Dev\_AI\_BridgeRngs**

|**Data Type**:|float64\*|
| :- | :- |
|**Description**:|Indicates pairs of input voltage ratio ranges, in volts per volt, supported by devices that acquire using ratiometric measurements. Each pair consists of the low value followed by the high value.|
|**Restrictions**:|Not Settable|

You can get this attribute using: 
`  `DAQmxGetDeviceAttribute
# Resistance

# **DAQmx\_Dev\_AI\_ResistanceRngs**

|**Data Type**:|float64\*|
| :- | :- |
|**Description**:|Indicates pairs of input resistance ranges, in ohms, supported by devices that have the necessary signal conditioning to measure resistances. Each pair consists of the low value followed by the high value.|
|**Restrictions**:|Not Settable|

You can get this attribute using: 
`  `DAQmxGetDeviceAttribute
# Frequency

# **DAQmx\_Dev\_AI\_FreqRngs**

|**Data Type**:|float64\*|
| :- | :- |
|**Description**:|Indicates the pairs of frequency input ranges supported by this device. Each pair consists of the low value, followed by the high value.|
|**Restrictions**:|Not Settable|

You can get this attribute using: 
`  `DAQmxGetDeviceAttribute
# **DAQmx\_Dev\_AI\_Gains**

|**Data Type**:|float64\*|
| :- | :- |
|**Description**:|Indicates the input gain settings supported by this device.|
|**Restrictions**:|Not Settable|

You can get this attribute using: 
`  `DAQmxGetDeviceAttribute
# **DAQmx\_Dev\_AI\_Couplings**

|**Data Type**:|int32|
| :- | :- |
|**Description**:|Indicates the coupling types supported by this device.|
|**Restrictions**:|Not Settable|
**Valid values**

|DAQmx\_Val\_Bit\_CouplingTypes\_AC|1|Device supports AC coupling|
| :- | :- | :- |
|DAQmx\_Val\_Bit\_CouplingTypes\_DC|2|Device supports DC coupling|
|DAQmx\_Val\_Bit\_CouplingTypes\_Ground|4|Device supports ground coupling|
|DAQmx\_Val\_Bit\_CouplingTypes\_HFReject|8|Device supports High Frequency Reject coupling|
|DAQmx\_Val\_Bit\_CouplingTypes\_LFReject|16|Device supports Low Frequency Reject coupling|
|DAQmx\_Val\_Bit\_CouplingTypes\_NoiseReject|32|Device supports Noise Reject coupling|

You can get this attribute using: 
`  `DAQmxGetDeviceAttribute
# Filter

# Analog Low Pass

# Analog Cutoff Frequency

# **DAQmx\_Dev\_AI\_LowpassCutoffFreqDiscreteVals**

|**Data Type**:|float64\*|
| :- | :- |
|**Description**:|Indicates the set of discrete lowpass cutoff frequencies supported by this device. If the device supports ranges of lowpass cutoff frequencies, use [DAQmx_Dev_AI_LowpassCutoffFreqRangeVals](#chmtopic634) to determine supported frequencies.|
|**Restrictions**:|Not Settable|

You can get this attribute using: 
`  `DAQmxGetDeviceAttribute
# **DAQmx\_Dev\_AI\_LowpassCutoffFreqRangeVals**

|**Data Type**:|float64\*|
| :- | :- |
|**Description**:|Indicates pairs of lowpass cutoff frequency ranges supported by this device. Each pair consists of the low value, followed by the high value. If the device supports a set of discrete lowpass cutoff frequencies, use [DAQmx_Dev_AI_LowpassCutoffFreqDiscreteVals](#chmtopic633) to determine the supported frequencies.|
|**Restrictions**:|Not Settable|

You can get this attribute using: 
`  `DAQmxGetDeviceAttribute
# Digital Filter

# **DAQmx\_AI\_DigFltr\_Types**

|**Data Type**:|int32\*|
| :- | :- |
|**Description**:|Indicates the AI digital filter types supported by the device.|
|**Restrictions**:|Not Settable|

**Valid values**

|DAQmx\_Val\_Lowpass|16071|Lowpass filter.|
| :- | :- | :- |
|DAQmx\_Val\_Highpass|16072|Highpass filter.|
|DAQmx\_Val\_Bandpass|16073|Bandpass filter.|
|DAQmx\_Val\_Notch|16074|Notch filter.|
|DAQmx\_Val\_Custom|10137|Custom filter.|

You can get this attribute using: 
`  `DAQmxGetDeviceAttribute
# Low Pass

# Digital Cutoff Frequency

# **DAQmx\_Dev\_AI\_DigFltr\_LowpassCutoffFreqDiscreteVals**

|**Data Type**:|float64\*|
| :- | :- |
|**Description**:|Indicates the set of discrete lowpass cutoff frequencies supported by this device. If the device supports ranges of lowpass cutoff frequencies, use AI.DigFltr.Lowpass.CutoffFreq.RangeVals to determine supported frequencies.|
|**Restrictions**:|Not Settable|

You can get this attribute using: 
`  `DAQmxGetDeviceAttribute
# **DAQmx\_Dev\_AI\_DigFltr\_LowpassCutoffFreqRangeVals**

|**Data Type**:|float64\*|
| :- | :- |
|**Description**:|Indicates pairs of lowpass cutoff frequency ranges supported by this device. Each pair consists of the low value, followed by the high value. If the device supports a set of discrete lowpass cutoff frequencies, use AI.DigFltr.Lowpass.CutoffFreq.DiscreteVals to determine the supported frequencies.|
|**Restrictions**:|Not Settable|

You can get this attribute using: 
`  `DAQmxGetDeviceAttribute
# Analog Output

# **DAQmx\_Dev\_AO\_PhysicalChans**

|**Data Type**:|char\*|
| :- | :- |
|**Description**:|Indicates an array containing the names of the analog output physical channels available on the device.|
|**Restrictions**:|Not Settable|

You can get this attribute using: 
`  `DAQmxGetDeviceAttribute
# **DAQmx\_Dev\_AO\_SupportedOutputTypes**

|**Data Type**:|int32\*|
| :- | :- |
|**Description**:|Indicates the generation types supported by the physical channels of the device. Refer to [DAQmx_PhysicalChan_AO_SupportedOutputTypes](#chmtopic760) for information on specific channels.|
|**Restrictions**:|Not Settable|

**Valid values**

|DAQmx\_Val\_Voltage|10322|Voltage generation.|
| :- | :- | :- |
|DAQmx\_Val\_Current|10134|Current generation.|
|DAQmx\_Val\_FuncGen|14750|Function generation.|

You can get this attribute using: 
`  `DAQmxGetDeviceAttribute
# Analog Output Timing

# **DAQmx\_Dev\_AO\_MaxRate**

|**Data Type**:|float64|
| :- | :- |
|**Description**:|Indicates the maximum analog output rate of the device.|
|**Restrictions**:|Not Settable|

You can get this attribute using: 
`  `DAQmxGetDeviceAttribute
# **DAQmx\_Dev\_AO\_MinRate**

|**Data Type**:|float64|
| :- | :- |
|**Description**:|Indicates the minimum analog output rate of the device.|
|**Restrictions**:|Not Settable|

You can get this attribute using: 
`  `DAQmxGetDeviceAttribute
# **DAQmx\_Dev\_AO\_SampClkSupported**

|**Data Type**:|bool32|
| :- | :- |
|**Description**:|Indicates if the device supports the sample clock timing type for analog output tasks.|
|**Restrictions**:|Not Settable|

You can get this attribute using: 
`  `DAQmxGetDeviceAttribute
# **DAQmx\_Dev\_AO\_NumSampTimingEngines**

|**Data Type**:|uInt32|
| :- | :- |
|**Description**:|Indicates the number of Analog Output sample timing engines supported by the device.|
|**Restrictions**:|Not Settable|

You can get this attribute using: 
`  `DAQmxGetDeviceAttribute
# **DAQmx\_Dev\_AO\_SampModes**

|**Data Type**:|int32\*|
| :- | :- |
|**Description**:|Indicates sample modes supported by devices that support sample clocked analog output.|
|**Restrictions**:|Not Settable|

**Valid values**

|DAQmx\_Val\_FiniteSamps|10178|Acquire or generate a finite number of samples.|
| :- | :- | :- |
|DAQmx\_Val\_ContSamps|10123|Acquire or generate samples until you stop the task.|
|DAQmx\_Val\_HWTimedSinglePoint|12522|Acquire or generate samples continuously using hardware timing without a buffer. Hardware timed single point sample mode is supported only for the sample clock and change detection timing types.|

You can get this attribute using: 
`  `DAQmxGetDeviceAttribute
# **DAQmx\_Dev\_AO\_NumSyncPulseSrcs**

|**Data Type**:|uInt32|
| :- | :- |
|**Description**:|Indicates the number of Analog Output synchronization pulse sources supported by the device.|
|**Restrictions**:|Not Settable|

You can get this attribute using: 
`  `DAQmxGetDeviceAttribute
# Analog Output Trigger

# **DAQmx\_Dev\_AO\_TrigUsage**

|**Data Type**:|int32|
| :- | :- |
|**Description**:|Indicates the triggers supported by this device for analog output tasks.|
|**Restrictions**:|Not Settable|
**Valid values**

|DAQmx\_Val\_Bit\_TriggerUsageTypes\_Advance|1|Device supports advance triggers|
| :- | :- | :- |
|DAQmx\_Val\_Bit\_TriggerUsageTypes\_Pause|2|Device supports pause triggers|
|DAQmx\_Val\_Bit\_TriggerUsageTypes\_Reference|4|Device supports reference triggers|
|DAQmx\_Val\_Bit\_TriggerUsageTypes\_Start|8|Device supports start triggers|
|DAQmx\_Val\_Bit\_TriggerUsageTypes\_Handshake|16|Device supports handshake triggers|
|DAQmx\_Val\_Bit\_TriggerUsageTypes\_ArmStart|32|Device supports arm start triggers|

You can get this attribute using: 
`  `DAQmxGetDeviceAttribute
# Analog Output Voltage

# **DAQmx\_Dev\_AO\_VoltageRngs**

|**Data Type**:|float64\*|
| :- | :- |
|**Description**:|Indicates pairs of output voltage ranges supported by this device. Each pair consists of the low value, followed by the high value.|
|**Restrictions**:|Not Settable|

You can get this attribute using: 
`  `DAQmxGetDeviceAttribute
# Analog Output Current

# **DAQmx\_Dev\_AO\_CurrentRngs**

|**Data Type**:|float64\*|
| :- | :- |
|**Description**:|Indicates pairs of output current ranges supported by this device. Each pair consists of the low value, followed by the high value.|
|**Restrictions**:|Not Settable|

You can get this attribute using: 
`  `DAQmxGetDeviceAttribute
# **DAQmx\_Dev\_AO\_Gains**

|**Data Type**:|float64\*|
| :- | :- |
|**Description**:|Indicates the output gain settings supported by this device.|
|**Restrictions**:|Not Settable|

You can get this attribute using: 
`  `DAQmxGetDeviceAttribute
# Digital Input

# **DAQmx\_Dev\_DI\_Lines**

|**Data Type**:|char\*|
| :- | :- |
|**Description**:|Indicates an array containing the names of the digital input lines available on the device.|
|**Restrictions**:|Not Settable|

You can get this attribute using: 
`  `DAQmxGetDeviceAttribute
# **DAQmx\_Dev\_DI\_Ports**

|**Data Type**:|char\*|
| :- | :- |
|**Description**:|Indicates an array containing the names of the digital input ports available on the device.|
|**Restrictions**:|Not Settable|

You can get this attribute using: 
`  `DAQmxGetDeviceAttribute
# Digital Input Timing

# **DAQmx\_Dev\_DI\_MaxRate**

|**Data Type**:|float64|
| :- | :- |
|**Description**:|Indicates the maximum digital input rate of the device.|
|**Restrictions**:|Not Settable|

You can get this attribute using: 
`  `DAQmxGetDeviceAttribute
# **DAQmx\_Dev\_DI\_NumSampTimingEngines**

|**Data Type**:|uInt32|
| :- | :- |
|**Description**:|Indicates the number of Digital Input sample timing engines supported by the device.|
|**Restrictions**:|Not Settable|

You can get this attribute using: 
`  `DAQmxGetDeviceAttribute
# Digital Input Trigger

# **DAQmx\_Dev\_DI\_TrigUsage**

|**Data Type**:|int32|
| :- | :- |
|**Description**:|Indicates the triggers supported by this device for digital input tasks.|
|**Restrictions**:|Not Settable|
**Valid values**

|DAQmx\_Val\_Bit\_TriggerUsageTypes\_Advance|1|Device supports advance triggers|
| :- | :- | :- |
|DAQmx\_Val\_Bit\_TriggerUsageTypes\_Pause|2|Device supports pause triggers|
|DAQmx\_Val\_Bit\_TriggerUsageTypes\_Reference|4|Device supports reference triggers|
|DAQmx\_Val\_Bit\_TriggerUsageTypes\_Start|8|Device supports start triggers|
|DAQmx\_Val\_Bit\_TriggerUsageTypes\_Handshake|16|Device supports handshake triggers|
|DAQmx\_Val\_Bit\_TriggerUsageTypes\_ArmStart|32|Device supports arm start triggers|

You can get this attribute using: 
`  `DAQmxGetDeviceAttribute
# Digital Output

# **DAQmx\_Dev\_DO\_Lines**

|**Data Type**:|char\*|
| :- | :- |
|**Description**:|Indicates an array containing the names of the digital output lines available on the device.|
|**Restrictions**:|Not Settable|

You can get this attribute using: 
`  `DAQmxGetDeviceAttribute
# **DAQmx\_Dev\_DO\_Ports**

|**Data Type**:|char\*|
| :- | :- |
|**Description**:|Indicates an array containing the names of the digital output ports available on the device.|
|**Restrictions**:|Not Settable|

You can get this attribute using: 
`  `DAQmxGetDeviceAttribute
# Digital Output Timing

# **DAQmx\_Dev\_DO\_MaxRate**

|**Data Type**:|float64|
| :- | :- |
|**Description**:|Indicates the maximum digital output rate of the device.|
|**Restrictions**:|Not Settable|

You can get this attribute using: 
`  `DAQmxGetDeviceAttribute
# **DAQmx\_Dev\_DO\_NumSampTimingEngines**

|**Data Type**:|uInt32|
| :- | :- |
|**Description**:|Indicates the number of Digital Output synchronization pulse sources supported by the device.|
|**Restrictions**:|Not Settable|

You can get this attribute using: 
`  `DAQmxGetDeviceAttribute
# Digital Output Trigger

# **DAQmx\_Dev\_DO\_TrigUsage**

|**Data Type**:|int32|
| :- | :- |
|**Description**:|Indicates the triggers supported by this device for digital output tasks.|
|**Restrictions**:|Not Settable|
**Valid values**

|DAQmx\_Val\_Bit\_TriggerUsageTypes\_Advance|1|Device supports advance triggers|
| :- | :- | :- |
|DAQmx\_Val\_Bit\_TriggerUsageTypes\_Pause|2|Device supports pause triggers|
|DAQmx\_Val\_Bit\_TriggerUsageTypes\_Reference|4|Device supports reference triggers|
|DAQmx\_Val\_Bit\_TriggerUsageTypes\_Start|8|Device supports start triggers|
|DAQmx\_Val\_Bit\_TriggerUsageTypes\_Handshake|16|Device supports handshake triggers|
|DAQmx\_Val\_Bit\_TriggerUsageTypes\_ArmStart|32|Device supports arm start triggers|

You can get this attribute using: 
`  `DAQmxGetDeviceAttribute
# Counter Input

# **DAQmx\_Dev\_CI\_PhysicalChans**

|**Data Type**:|char\*|
| :- | :- |
|**Description**:|Indicates an array containing the names of the counter input physical channels available on the device.|
|**Restrictions**:|Not Settable|

You can get this attribute using: 
`  `DAQmxGetDeviceAttribute
# **DAQmx\_Dev\_CI\_SupportedMeasTypes**

|**Data Type**:|int32\*|
| :- | :- |
|**Description**:|Indicates the measurement types supported by the physical channels of the device. Refer to [DAQmx_PhysicalChan_CI_SupportedMeasTypes](#chmtopic779) for information on specific channels.|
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
`  `DAQmxGetDeviceAttribute
# Counter Input Trigger

# **DAQmx\_Dev\_CI\_TrigUsage**

|**Data Type**:|int32|
| :- | :- |
|**Description**:|Indicates the triggers supported by this device for counter input tasks.|
|**Restrictions**:|Not Settable|
**Valid values**

|DAQmx\_Val\_Bit\_TriggerUsageTypes\_Advance|1|Device supports advance triggers|
| :- | :- | :- |
|DAQmx\_Val\_Bit\_TriggerUsageTypes\_Pause|2|Device supports pause triggers|
|DAQmx\_Val\_Bit\_TriggerUsageTypes\_Reference|4|Device supports reference triggers|
|DAQmx\_Val\_Bit\_TriggerUsageTypes\_Start|8|Device supports start triggers|
|DAQmx\_Val\_Bit\_TriggerUsageTypes\_Handshake|16|Device supports handshake triggers|
|DAQmx\_Val\_Bit\_TriggerUsageTypes\_ArmStart|32|Device supports arm start triggers|

You can get this attribute using: 
`  `DAQmxGetDeviceAttribute
# Counter Input Timing

# **DAQmx\_Dev\_CI\_SampClkSupported**

|**Data Type**:|bool32|
| :- | :- |
|**Description**:|Indicates if the device supports the sample clock timing type for counter input tasks.|
|**Restrictions**:|Not Settable|

You can get this attribute using: 
`  `DAQmxGetDeviceAttribute
# **DAQmx\_Dev\_CI\_SampModes**

|**Data Type**:|int32\*|
| :- | :- |
|**Description**:|Indicates sample modes supported by devices that support sample clocked counter input.|
|**Restrictions**:|Not Settable|

**Valid values**

|DAQmx\_Val\_FiniteSamps|10178|Acquire or generate a finite number of samples.|
| :- | :- | :- |
|DAQmx\_Val\_ContSamps|10123|Acquire or generate samples until you stop the task.|
|DAQmx\_Val\_HWTimedSinglePoint|12522|Acquire or generate samples continuously using hardware timing without a buffer. Hardware timed single point sample mode is supported only for the sample clock and change detection timing types.|

You can get this attribute using: 
`  `DAQmxGetDeviceAttribute
# **DAQmx\_Dev\_CI\_MaxSize**

|**Data Type**:|uInt32|
| :- | :- |
|**Description**:|Indicates in bits the size of the counters on the device.|
|**Restrictions**:|Not Settable|

You can get this attribute using: 
`  `DAQmxGetDeviceAttribute
# **DAQmx\_Dev\_CI\_MaxTimebase**

|**Data Type**:|float64|
| :- | :- |
|**Description**:|Indicates in hertz the maximum counter timebase frequency.|
|**Restrictions**:|Not Settable|

You can get this attribute using: 
`  `DAQmxGetDeviceAttribute
# Counter Output

# **DAQmx\_Dev\_CO\_PhysicalChans**

|**Data Type**:|char\*|
| :- | :- |
|**Description**:|Indicates an array containing the names of the counter output physical channels available on the device.|
|**Restrictions**:|Not Settable|

You can get this attribute using: 
`  `DAQmxGetDeviceAttribute
# **DAQmx\_Dev\_CO\_SupportedOutputTypes**

|**Data Type**:|int32\*|
| :- | :- |
|**Description**:|Indicates the generation types supported by the physical channels of the device. Refer to [DAQmx_PhysicalChan_CO_SupportedOutputTypes](#chmtopic780) for information on specific channels.|
|**Restrictions**:|Not Settable|

**Valid values**

|DAQmx\_Val\_Pulse\_Time|10269|Generate pulses defined by the time the pulse is at a low state and the time the pulse is at a high state.|
| :- | :- | :- |
|DAQmx\_Val\_Pulse\_Freq|10119|Generate digital pulses defined by frequency and duty cycle.|
|DAQmx\_Val\_Pulse\_Ticks|10268|Generate digital pulses defined by the number of timebase ticks that the pulse is at a low state and the number of timebase ticks that the pulse is at a high state.|

You can get this attribute using: 
`  `DAQmxGetDeviceAttribute
# Counter Output Timing

# **DAQmx\_Dev\_CO\_SampClkSupported**

|**Data Type**:|bool32|
| :- | :- |
|**Description**:|Indicates if the device supports Sample Clock timing for counter output tasks.|
|**Restrictions**:|Not Settable|

You can get this attribute using: 
`  `DAQmxGetDeviceAttribute
# **DAQmx\_Dev\_CO\_SampModes**

|**Data Type**:|int32\*|
| :- | :- |
|**Description**:|Indicates sample modes supported by devices that support sample clocked counter output.|
|**Restrictions**:|Not Settable|

**Valid values**

|DAQmx\_Val\_FiniteSamps|10178|Acquire or generate a finite number of samples.|
| :- | :- | :- |
|DAQmx\_Val\_ContSamps|10123|Acquire or generate samples until you stop the task.|
|DAQmx\_Val\_HWTimedSinglePoint|12522|Acquire or generate samples continuously using hardware timing without a buffer. Hardware timed single point sample mode is supported only for the sample clock and change detection timing types.|

You can get this attribute using: 
`  `DAQmxGetDeviceAttribute
# Counter Output Trigger

# **DAQmx\_Dev\_CO\_TrigUsage**

|**Data Type**:|int32|
| :- | :- |
|**Description**:|Indicates the triggers supported by this device for counter output tasks.|
|**Restrictions**:|Not Settable|
**Valid values**

|DAQmx\_Val\_Bit\_TriggerUsageTypes\_Advance|1|Device supports advance triggers|
| :- | :- | :- |
|DAQmx\_Val\_Bit\_TriggerUsageTypes\_Pause|2|Device supports pause triggers|
|DAQmx\_Val\_Bit\_TriggerUsageTypes\_Reference|4|Device supports reference triggers|
|DAQmx\_Val\_Bit\_TriggerUsageTypes\_Start|8|Device supports start triggers|
|DAQmx\_Val\_Bit\_TriggerUsageTypes\_Handshake|16|Device supports handshake triggers|
|DAQmx\_Val\_Bit\_TriggerUsageTypes\_ArmStart|32|Device supports arm start triggers|

You can get this attribute using: 
`  `DAQmxGetDeviceAttribute
# **DAQmx\_Dev\_CO\_MaxSize**

|**Data Type**:|uInt32|
| :- | :- |
|**Description**:|Indicates in bits the size of the counters on the device.|
|**Restrictions**:|Not Settable|

You can get this attribute using: 
`  `DAQmxGetDeviceAttribute
# **DAQmx\_Dev\_CO\_MaxTimebase**

|**Data Type**:|float64|
| :- | :- |
|**Description**:|Indicates in hertz the maximum counter timebase frequency.|
|**Restrictions**:|Not Settable|

You can get this attribute using: 
`  `DAQmxGetDeviceAttribute
# TEDS

# **DAQmx\_Dev\_TEDS\_HWTEDSSupported**

|**Data Type**:|bool32|
| :- | :- |
|**Description**:|Indicates whether the device supports hardware TEDS.|
|**Restrictions**:|Not Settable|

You can get this attribute using: 
`  `DAQmxGetDeviceAttribute
# Bus

# **DAQmx\_Dev\_NumDMAChans**

|**Data Type**:|uInt32|
| :- | :- |
|**Description**:|Indicates the number of DMA channels on the device.|
|**Restrictions**:|Not Settable|

You can get this attribute using: 
`  `DAQmxGetDeviceAttribute
# Location

# **DAQmx\_Dev\_BusType**

|**Data Type**:|int32|
| :- | :- |
|**Description**:|Indicates the bus type of the device.|
|**Restrictions**:|Not Settable|

**Valid values**

|DAQmx\_Val\_PCI|12582|PCI.|
| :- | :- | :- |
|DAQmx\_Val\_PCIe|13612|PCI Express.|
|DAQmx\_Val\_PXI|12583|PXI.|
|DAQmx\_Val\_PXIe|14706|PXI Express.|
|DAQmx\_Val\_SCXI|12584|SCXI.|
|DAQmx\_Val\_SCC|14707|SCC.|
|DAQmx\_Val\_PCCard|12585|PC Card/PCMCIA.|
|DAQmx\_Val\_USB|12586|USB.|
|DAQmx\_Val\_CompactDAQ|14637|CompactDAQ.|
|DAQmx\_Val\_CompactRIO|16143|CompactRIO.|
|DAQmx\_Val\_TCPIP|14828|TCP/IP.|
|DAQmx\_Val\_Unknown|12588|Unknown bus type.|
|DAQmx\_Val\_SwitchBlock|15870|SwitchBlock.|

You can get this attribute using: 
`  `DAQmxGetDeviceAttribute
# Pci

# **DAQmx\_Dev\_PCI\_BusNum**

|**Data Type**:|uInt32|
| :- | :- |
|**Description**:|Indicates the PCI bus number of the device.|
|**Restrictions**:|Not Settable|

You can get this attribute using: 
`  `DAQmxGetDeviceAttribute
# **DAQmx\_Dev\_PCI\_DevNum**

|**Data Type**:|uInt32|
| :- | :- |
|**Description**:|Indicates the PCI slot number of the device.|
|**Restrictions**:|Not Settable|

You can get this attribute using: 
`  `DAQmxGetDeviceAttribute
# Pxi

# **DAQmx\_Dev\_PXI\_ChassisNum**

|**Data Type**:|uInt32|
| :- | :- |
|**Description**:|Indicates the PXI chassis number of the device, as identified in MAX.|
|**Restrictions**:|Not Settable|

You can get this attribute using: 
`  `DAQmxGetDeviceAttribute
# **DAQmx\_Dev\_PXI\_SlotNum**

|**Data Type**:|uInt32|
| :- | :- |
|**Description**:|Indicates the PXI slot number of the device.|
|**Restrictions**:|Not Settable|

You can get this attribute using: 
`  `DAQmxGetDeviceAttribute
# Compactdaq

# **DAQmx\_Dev\_CompactDAQ\_ChassisDevName**

|**Data Type**:|char\*|
| :- | :- |
|**Description**:|Indicates the name of the CompactDAQ chassis that contains this module.|
|**Restrictions**:|Not Settable|

You can get this attribute using: 
`  `DAQmxGetDeviceAttribute
# **DAQmx\_Dev\_CompactDAQ\_SlotNum**

|**Data Type**:|uInt32|
| :- | :- |
|**Description**:|Indicates the slot number in which this module is located in the CompactDAQ chassis.|
|**Restrictions**:|Not Settable|

You can get this attribute using: 
`  `DAQmxGetDeviceAttribute
# Compactrio

# **DAQmx\_Dev\_CompactRIO\_ChassisDevName**

|**Data Type**:|char\*|
| :- | :- |
|**Description**:|Indicates the name of the CompactRIO chassis that contains this module.|
|**Restrictions**:|Not Settable|

You can get this attribute using: 
`  `DAQmxGetDeviceAttribute
# **DAQmx\_Dev\_CompactRIO\_SlotNum**

|**Data Type**:|uInt32|
| :- | :- |
|**Description**:|Indicates the slot number of the CompactRIO chassis where this module is located.|
|**Restrictions**:|Not Settable|

You can get this attribute using: 
`  `DAQmxGetDeviceAttribute
# Tcp/ip

# **DAQmx\_Dev\_TCPIP\_Hostname**

|**Data Type**:|char\*|
| :- | :- |
|**Description**:|Indicates the IPv4 hostname of the device.|
|**Restrictions**:|Not Settable|

You can get this attribute using: 
`  `DAQmxGetDeviceAttribute
# **DAQmx\_Dev\_TCPIP\_EthernetIP**

|**Data Type**:|char\*|
| :- | :- |
|**Description**:|Indicates the IPv4 address of the Ethernet interface in dotted decimal format. This property returns 0.0.0.0 if the Ethernet interface cannot acquire an address.|
|**Restrictions**:|Not Settable|

You can get this attribute using: 
`  `DAQmxGetDeviceAttribute
# **DAQmx\_Dev\_TCPIP\_WirelessIP**

|**Data Type**:|char\*|
| :- | :- |
|**Description**:|Indicates the IPv4 address of the 802.11 wireless interface in dotted decimal format. This property returns 0.0.0.0 if the wireless interface cannot acquire an address.|
|**Restrictions**:|Not Settable|

You can get this attribute using: 
`  `DAQmxGetDeviceAttribute
# **DAQmx\_Dev\_Terminals**

|**Data Type**:|char\*|
| :- | :- |
|**Description**:|Indicates a list of all terminals on the device.|
|**Restrictions**:|Not Settable|

You can get this attribute using: 
`  `DAQmxGetDeviceAttribute
# Time

# **DAQmx\_Dev\_NumTimeTrigs**

|**Data Type**:|uInt32|
| :- | :- |
|**Description**:|Indicates the number of time triggers available on the device.|
|**Restrictions**:|Not Settable|

You can get this attribute using: 
`  `DAQmxGetDeviceAttribute
# **DAQmx\_Dev\_NumTimestampEngines**

|**Data Type**:|uInt32|
| :- | :- |
|**Description**:|Indicates the number of timestamp engines available on the device.|
|**Restrictions**:|Not Settable|

You can get this attribute using: 
`  `DAQmxGetDeviceAttribute

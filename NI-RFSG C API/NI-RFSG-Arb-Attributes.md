# Arb Attributes
  - [**Advanced**](#arb-advanced)
    - [**NIRFSG\_ATTR\_COMPENSATE\_FOR\_FILTER\_GROUP\_DELAY**](#NIRFSG_ATTR_COMPENSATE_FOR_FILTER_GROUP_DELAY)
    - [**NIRFSG\_ATTR\_ARB\_DIGITAL\_GAIN**](#NIRFSG_ATTR_ARB_DIGITAL_GAIN)
    - [**NIRFSG\_ATTR\_OVERFLOW\_ERROR\_REPORTING**](#NIRFSG_ATTR_OVERFLOW_ERROR_REPORTING)
  - [**NIRFSG\_ATTR\_ARB\_CARRIER\_FREQUENCY**](#NIRFSG_ATTR_ARB_CARRIER_FREQUENCY)
  - [**NIRFSG\_ATTR\_ARB\_POWER**](#NIRFSG_ATTR_ARB_POWER)
  - [**Data Transfer**](#data-transfer)
    - [**Advanced**](#data-transfer-advanced)
      - [**NIRFSG\_ATTR\_HOST\_DMA\_BUFFER\_SIZE**](#NIRFSG_ATTR_HOST_DMA_BUFFER_SIZE)
      - [**NIRFSG\_ATTR\_DATA\_TRANSFER\_MAXIMUM\_IN\_FLIGHT\_READS**](#NIRFSG_ATTR_DATA_TRANSFER_MAXIMUM_IN_FLIGHT_READS)
      - [**NIRFSG\_ATTR\_DATA\_TRANSFER\_PREFERRED\_PACKET\_SIZE**](#NIRFSG_ATTR_DATA_TRANSFER_PREFERRED_PACKET_SIZE)
    - [**NIRFSG\_ATTR\_DATA\_TRANSFER\_BLOCK\_SIZE**](#NIRFSG_ATTR_DATA_TRANSFER_BLOCK_SIZE)
    - [**NIRFSG\_ATTR\_DIRECT\_DOWNLOAD**](#NIRFSG_ATTR_DIRECT_DOWNLOAD)
    - [**NIRFSG\_ATTR\_DATA\_TRANSFER\_MAXIMUM\_BANDWIDTH**](#NIRFSG_ATTR_DATA_TRANSFER_MAXIMUM_BANDWIDTH)
    - [**Streaming**](#streaming)
      - [**NIRFSG\_ATTR\_STREAMING\_SPACE\_AVAILABLE\_IN\_WAVEFORM**](#NIRFSG_ATTR_STREAMING_SPACE_AVAILABLE_IN_WAVEFORM)
      - [**NIRFSG\_ATTR\_STREAMING\_ENABLED**](#NIRFSG_ATTR_STREAMING_ENABLED)
      - [**NIRFSG\_ATTR\_STREAMING\_WAVEFORM\_NAME**](#NIRFSG_ATTR_STREAMING_WAVEFORM_NAME)
      - [**NIRFSG\_ATTR\_STREAMING\_WRITE\_TIMEOUT**](#NIRFSG_ATTR_STREAMING_WRITE_TIMEOUT)
  - [**NIRFSG\_ATTR\_DIGITAL\_EQUALIZATION\_ENABLED**](#NIRFSG_ATTR_DIGITAL_EQUALIZATION_ENABLED)
  - [**NIRFSG\_ATTR\_DIGITAL\_PATTERN**](#NIRFSG_ATTR_DIGITAL_PATTERN)
  - [**NIRFSG\_ATTR\_GENERATION\_MODE**](#NIRFSG_ATTR_GENERATION_MODE)
  - [**NIRFSG\_ATTR\_IQ\_RATE**](#NIRFSG_ATTR_IQ_RATE)
  - [**NIRFSG\_ATTR\_IQ\_SWAP\_ENABLED**](#NIRFSG_ATTR_IQ_SWAP_ENABLED)
  - [**NIRFSG\_ATTR\_MEMORY\_SIZE**](#NIRFSG_ATTR_MEMORY_SIZE)
  - [**NIRFSG\_ATTR\_PHASE\_CONTINUITY\_ENABLED**](#NIRFSG_ATTR_PHASE_CONTINUITY_ENABLED)
  - [**NIRFSG\_ATTR\_ARB\_PRE\_FILTER\_GAIN**](#NIRFSG_ATTR_ARB_PRE_FILTER_GAIN)
  - [**Pulse Shaping**](#pulse-shaping)
    - [**NIRFSG\_ATTR\_ARB\_FILTER\_TYPE**](#NIRFSG_ATTR_ARB_FILTER_TYPE)
    - [**NIRFSG\_ATTR\_ARB\_FILTER\_RAISED\_COSINE\_ALPHA**](#NIRFSG_ATTR_ARB_FILTER_RAISED_COSINE_ALPHA)
    - [**NIRFSG\_ATTR\_ARB\_FILTER\_ROOT\_RAISED\_COSINE\_ALPHA**](#NIRFSG_ATTR_ARB_FILTER_ROOT_RAISED_COSINE_ALPHA)
  - [**NIRFSG\_ATTR\_SELECTED\_SCRIPT**](#NIRFSG_ATTR_SELECTED_SCRIPT)
  - [**NIRFSG\_ATTR\_SIGNAL\_BANDWIDTH**](#NIRFSG_ATTR_SIGNAL_BANDWIDTH)
  - [**NIRFSG\_ATTR\_DEVICE\_INSTANTANEOUS\_BANDWIDTH**](#NIRFSG_ATTR_DEVICE_INSTANTANEOUS_BANDWIDTH)
  - [**NIRFSG\_ATTR\_ARB\_WAVEFORM\_SOFTWARE\_SCALING\_FACTOR**](#NIRFSG_ATTR_ARB_WAVEFORM_SOFTWARE_SCALING_FACTOR)
  - [**Waveform Attributes**](#waveform-attributes)
    - [**NIRFSG\_ATTR\_WAVEFORM\_IQ\_RATE**](#NIRFSG_ATTR_WAVEFORM_IQ_RATE)
    - [**NIRFSG\_ATTR\_WAVEFORM\_PAPR**](#NIRFSG_ATTR_WAVEFORM_PAPR)
    - [**NIRFSG\_ATTR\_WAVEFORM\_RUNTIME\_SCALING**](#NIRFSG_ATTR_WAVEFORM_RUNTIME_SCALING)
    - [**NIRFSG\_ATTR\_WAVEFORM\_RF\_BLANKING**](#NIRFSG_ATTR_WAVEFORM_RF_BLANKING)
    - [**NIRFSG\_ATTR\_WAVEFORM\_SIGNAL\_BANDWIDTH**](#NIRFSG_ATTR_WAVEFORM_SIGNAL_BANDWIDTH)
  - [**Waveform Capabilities**](#waveform-capabilities)
    - [**NIRFSG\_ATTR\_ARB\_MAX\_NUMBER\_WAVEFORMS**](#NIRFSG_ATTR_ARB_MAX_NUMBER_WAVEFORMS)
    - [**NIRFSG\_ATTR\_ARB\_WAVEFORM\_SIZE\_MAX**](#NIRFSG_ATTR_ARB_WAVEFORM_SIZE_MAX)
    - [**NIRFSG\_ATTR\_ARB\_WAVEFORM\_SIZE\_MIN**](#NIRFSG_ATTR_ARB_WAVEFORM_SIZE_MIN)
    - [**NIRFSG\_ATTR\_ARB\_SELECTED\_WAVEFORM**](#NIRFSG_ATTR_ARB_SELECTED_WAVEFORM)
    - [**NIRFSG\_ATTR\_ARB\_WAVEFORM\_QUANTUM**](#NIRFSG_ATTR_ARB_WAVEFORM_QUANTUM)
  - [**NIRFSG\_ATTR\_ARB\_WAVEFORM\_REPEAT\_COUNT**](#NIRFSG_ATTR_ARB_WAVEFORM_REPEAT_COUNT)
  - [**NIRFSG\_ATTR\_ARB\_WAVEFORM\_REPEAT\_COUNT\_IS\_FINITE**](#NIRFSG_ATTR_ARB_WAVEFORM_REPEAT_COUNT_IS_FINITE)
  - [**Write Waveform Burst Detection**](#write-waveform-burst-detection)
    - [**NIRFSG\_ATTR\_WRITE\_WAVEFORM\_BURST\_DETECTION**](#NIRFSG_ATTR_WRITE_WAVEFORM_BURST_DETECTION)
    - [**NIRFSG\_ATTR\_WRITE\_WAVEFORM\_BURST\_DETECTION\_MINIMUM\_BURST\_TIME**](#NIRFSG_ATTR_WRITE_WAVEFORM_BURST_DETECTION_MINIMUM_BURST_TIME)
    - [**NIRFSG\_ATTR\_WRITE\_WAVEFORM\_BURST\_DETECTION\_MINIMUM\_QUIET\_TIME**](#NIRFSG_ATTR_WRITE_WAVEFORM_BURST_DETECTION_MINIMUM_QUIET_TIME)
    - [**NIRFSG\_ATTR\_WRITE\_WAVEFORM\_BURST\_DETECTION\_MODE**](#NIRFSG_ATTR_WRITE_WAVEFORM_BURST_DETECTION_MODE)
    - [**NIRFSG\_ATTR\_WRITE\_WAVEFORM\_BURST\_DETECTION\_POWER\_THRESHOLD**](#NIRFSG_ATTR_WRITE_WAVEFORM_BURST_DETECTION_POWER_THRESHOLD)
  - [**NIRFSG\_ATTR\_WRITE\_WAVEFORM\_NORMALIZATION**](#NIRFSG_ATTR_WRITE_WAVEFORM_NORMALIZATION)
# Arb Advanced

# **NIRFSG\_ATTR\_COMPENSATE\_FOR\_FILTER\_GROUP\_DELAY**

|**Numeric Value**|**Data<br>type**|**Access**|**Coercion**|**High Level Functions**|
| :- | :- | :- | :- | :- |
|1152832|ViBoolean|R/W|None|None|
## **Description**
Enables or disables compensation for filter group delay on the AWG module. This attribute also accounts for the upconverter group delay and aligns the RF output with the Started Event, Done Event, and Marker Events.

At a low I/Q rate, the group delay can become so large that some devices may not be able to align the events with the RF output, in which case you must increase the I/Q rate or disable this attribute.

**Defined Values:**

|VI\_TRUE|Enables compensation for filter group delay.|
| :- | :- |
|VI\_FALSE|Disables compensation for filter group delay.|
**Default Value:** VI\_FALSE

**Supported Devices:** PXIe-5672
# **NIRFSG\_ATTR\_ARB\_DIGITAL\_GAIN**

|**Numeric Value**|**Data<br>type**|**Access**|**Coercion**|**High Level Functions**|
| :- | :- | :- | :- | :- |
|1150204|ViReal64|R/W|None|None|
## **Description**
Specifies the digital gain, in decibels. The digital gain is applied to the waveform data after filtering. Use this attribute to adjust the output power of the device while keeping the analog path fixed. This may cause clipping, overflows, or quantization noise if used improperly.

To set this attribute, the NI-RFSG device must be in the Configuration or Generation state.

**Default Value:** 0 dB

**Supported Devices:** PXIe-5644/5645/5646, PXIe-5820/5830/5831/5832/5840/5841
# **NIRFSG\_ATTR\_OVERFLOW\_ERROR\_REPORTING**

|**Numeric Value**|**Data<br>type**|**Access**|**Coercion**|**High Level Functions**|
| :- | :- | :- | :- | :- |
|1150228|ViInt32|R/W|None|None|
## **Description**
Configures error reporting for onboard signal processing (OSP) overflows. Overflows lead to clipping of the waveform.

**Defined Values:**

|NIRFSG\_VAL\_ERROR\_REPORTING\_WARNING|NI-RFSG returns a warning when an OSP overflow occurs. |
| :- | :- |
|NIRFSG\_VAL\_ERROR\_REPORTING\_DISABLED|NI-RFSG does not return an error or a warning when an OSP overflow occurs. |
**Default Value:** NIRFSG\_VAL\_ERROR\_REPORTING\_WARNING

**Supported Devices:** PXIe-5820/5830/5831/5832/5840/5841
# **NIRFSG\_ATTR\_ARB\_CARRIER\_FREQUENCY**

|**Numeric Value**|**Data<br>type**|**Access**|**Coercion**|**High Level Functions**|
| :- | :- | :- | :- | :- |
|1150015|ViReal64|RW|None|None|
## **Description**
Indicates the carrier frequency generated by the arbitrary waveform generator (AWG) module. The specified carrier frequency is related to the RF output as shown in the following equations:

|**Device**|**Equation**|
| :-: | :-: |
|PXI-5610, PXI-5670/5671, PXIe-5672|RF Frequency (MHz) = *Upconverter Center Frequency* + *Arb Carrier Frequency* – 25 MHz|
|PXIe-5644/5645/5646, PXIe- 5673/5673E, PXIe-5830/5831/5832/5840/5841|RF Frequency (MHz) = *Upconverter Center Frequency* + *Arb Carrier Frequency* |

|![](Aspose.Words.f64c409b-e43e-449e-924e-6094cc6b89d4.001.png)|**Note**  The [NIRFSG_ATTR_UPCONVERTER_CENTER_FREQUENCY](#chmtopic328) attribute and the NIRFSG\_ATTR\_ARB\_CARRIER\_FREQUENCY attribute cannot be set at the same time. The only time the carrier frequency is nonzero on these devices is when in-band retuning is used.|
| :- | :- |

| :- | :- |


|![](Aspose.Words.f64c409b-e43e-449e-924e-6094cc6b89d4.001.png)|**Note**   Use this attribute to associate a carrier frequency with a waveform.|
| :- | :- |


|![](Aspose.Words.f64c409b-e43e-449e-924e-6094cc6b89d4.001.png)|**Note**   This attribute is read-only on the PXI-5670/5671 and PXIe-5672.|
| :- | :- |
**Units**: hertz (Hz)

**Supported Devices:** PXI-5610, PXIe-5644/5645/5646, PXI-5670/5671, PXIe-5672/5673/5673E, PXIe-5830/5831/5832/5840/5841 

**Related Topics**

Assigning Properties or Attributes to a Waveform—Refer to this topic for more information about using this attribute to associate a carrier frequency with a waveform.
# **NIRFSG\_ATTR\_ARB\_POWER**

|**Numeric Value**|**Data<br>type**|**Access**|**Coercion**|**High Level Functions**|
| :- | :- | :- | :- | :- |
|1150016|ViReal64|RO|None|None|
## **Description**
Indicates the average output power from the PXI-5421, PXI-5441, PXIe-5442, and PXIe-5450 AWG module. If an arbitrary waveform is being generated, this attribute specifies either the average power or the peak power of the signal, depending on the [NIRFSG_ATTR_POWER_LEVEL_TYPE](#chmtopic325) attribute setting.

**Units**: dBm

**Supported Devices:** PXI-5670/5671, PXIe-5672/5673/5673E 
# Data Transfer

# Data Transfer Advanced

# **NIRFSG\_ATTR\_HOST\_DMA\_BUFFER\_SIZE**
## **Specific Attribute** 

|**Data<br>type**|**Access**|**High Level Functions**|
| :- | :- | :- |
|ViInt64|R/W|None|
## **Description**
Specifies the size of the DMA buffer in computer memory, in bytes. To set this attribute, the NI-RFSG device must be in the Configuration state.

A sufficiently large host DMA buffer improves performance by allowing large writes to be transferred more efficiently.

**Units:** bytes

**Default Value:** 8 MB

**Supported Devices**: PXIe-5820/5830/5831/5832/5840/5841
# **NIRFSG\_ATTR\_DATA\_TRANSFER\_MAXIMUM\_IN\_FLIGHT\_READS**

|**Numeric Value**|**Data<br>type**|**Access**|**Coercion**|**High Level Functions**|
| :- | :- | :- | :- | :- |
|1150088|ViInt32|R/W|Yes|None|
## **Description**
Specifies the maximum number of concurrent PCI Express read requests the RF signal generator can issue.

When transferring data from computer memory to device onboard memory across the PCI Express bus, the signal generator can issue multiple memory reads at the same time. In general, the larger the number of read requests, the more efficiently the device uses the bus because the multiple read requests keep the data flowing, even in a PCI Express topology that has high latency due to PCI Express switches in the data path. Most NI devices can issue a large number of read requests (typically 8 or 16). By default, this attribute is set to the highest value the RF signal generator supports.

If other devices in your system cannot tolerate long data latencies, it may be helpful to decrease the number of in-flight read requests the RF signal generator issues. This helps to reduce the amount of data the signal generator reads at one time.

**Units**: number of packets

**Default Value**: Device maximum

**Supported Devices:** PXI-5670/5671, PXIe-5672/5673/5673E 

**Related Topics**

Improving Streaming Performance
# **NIRFSG\_ATTR\_DATA\_TRANSFER\_PREFERRED\_PACKET\_SIZE**

|**Numeric Value**|**Data<br>type**|**Access**|**Coercion**|**High Level Functions**|
| :- | :- | :- | :- | :- |
|1150087|ViInt32|R/W|Yes|None|
## **Description**
Specifies the preferred size of the data field in a PCI Express read request packet.

In general, the larger the packet size, the more efficiently the device uses the bus. By default, NI RF signal generators use the largest packet size allowed by the system. However, due to different system implementations, some systems may perform better with smaller packet sizes.

Recommended values for this attribute are powers of two between 64 and 512.

|![Note](Aspose.Words.f64c409b-e43e-449e-924e-6094cc6b89d4.001.png)|**Note**  In some cases, the RF signal generator generates packets smaller than the preferred size you set with this attribute.|
| :- | :- |
**Units**: bytes

**Default Value**: Device maximum

**Supported Devices:** PXI-5670/5671, PXIe-5672/5673/5673E 

**Related Topics**

Improving Streaming Performance
# **NIRFSG\_ATTR\_DATA\_TRANSFER\_BLOCK\_SIZE**

|**Numeric Value**|**Data<br>type**|**Access**|**Coercion**|**High Level Functions**|
| :- | :- | :- | :- | :- |
|1150048|ViInt32|R/W|None|None|
## **Description**
Indicates the number of samples to transfer at one time from the device to host memory. This attribute is useful when the total data to be transferred to onboard memory is large.

**Units**: samples (s)

**Default Value**: 1 Ms

**Supported Devices:** PXIe-5672/5673/5673E 
# **NIRFSG\_ATTR\_DIRECT\_DOWNLOAD**

|**Numeric Value**|**Data<br>type**|**Access**|**Coercion**|**High Level Functions**|
| :- | :- | :- | :- | :- |
|1150042|ViInt32|R/W|None|None|
## **Description**
Specifies whether the [niRFSG_WriteArbWaveform](#chmtopic6) function immediately writes waveforms to the device or copies the waveform to host memory for later download. NI-RFSG reads and validates this attribute when an arbitrary waveform is first allocated.

For the PXI-5670, direct download is always disabled. For all other devices, direct download is always enabled.

PXI-5671: To increase performance when using large waveforms, enable direct download. To maximize reconfigurability, disable direct download.

Perform the following steps to enable direct download:

\1. Set the I/Q rate to less than or equal to 8.33 MS/s with the [NIRFSG_ATTR_IQ_RATE](#chmtopic132) attribute.

\2. Set the [NIRFSG_ATTR_POWER_LEVEL_TYPE](#chmtopic325) attribute to NIRFSG\_VAL\_PEAK\_POWER.

\3. Disable the [NIRFSG_ATTR_IQ_SWAP_ENABLED](#chmtopic133) attribute.

\4. Disable the [NIRFSG_ATTR_DIGITAL_EQUALIZATION_ENABLED](#chmtopic129) attribute.

**Defined Values:**

|NIRFSG\_VAL\_ENABLE|Direct download is enabled.|
| :- | :- |
|NIRFSG\_VAL\_DISABLE|Direct download is disabled.|
**Supported Devices:** PXIe-5644/5645/5646, PXI-5670/5671, PXIe-5672/5673/5673E, PXIe-5820/5840/5841
# **NIRFSG\_ATTR\_DATA\_TRANSFER\_MAXIMUM\_BANDWIDTH**

|**Numeric Value**|**Data<br>type**|**Access**|**Coercion**|**High Level Functions**|
| :- | :- | :- | :- | :- |
|1150086|ViReal64|R/W|Yes|None|
## **Description**
Specifies the maximum amount of bus bandwidth to use for data transfers.

**Units**: bytes per second

**Default Value**: Device maximum

**Supported Devices:** PXI-5670/5671, PXIe-5672/5673/5673E 

**Related Topics**

Improving Streaming Performance
# Streaming

# **NIRFSG\_ATTR\_STREAMING\_SPACE\_AVAILABLE\_IN\_WAVEFORM**

|**Numeric Value**|**Data<br>type**|**Access**|**Coercion**|**High Level Functions**|
| :- | :- | :- | :- | :- |
|1150047|ViInt64|RO|None|None|
## **Description**
Indicates the space available, in samples, in the streaming waveform for writing new data. For optimal performance, write new data to the waveform in a fixed size that is an integer divisor of the total size of the streaming waveform. This waveform size ensures that writes do not have to wrap around from the end to the beginning of the waveform buffer. 

To read this attribute, the NI-RFSG device must be in the Committed state. 

**Units**: samples

**Supported Devices:** PXIe-5672/5673/5673E, PXIe-5820/5830/5831/5832/5840/5841

**Related Topics**

Streaming
# **NIRFSG\_ATTR\_STREAMING\_ENABLED**

|**Numeric Value**|**Data<br>type**|**Access**|**Coercion**|**High Level Functions**|
| :- | :- | :- | :- | :- |
|1150045|ViBoolean|R/W|None|None|
## **Description**
Enables and disables continuous streaming of waveform data. 

**Defined Values:**

|VI\_TRUE|Streaming is enabled.|
| :- | :- |
|VI\_FALSE|Streaming is disabled.|
**Default Value:** VI\_FALSE

**Supported Devices:** PXIe-5672/5673/5673E, PXIe-5820/5830/5831/5832/5840/5841

**Related Topics**

Streaming
# **NIRFSG\_ATTR\_STREAMING\_WAVEFORM\_NAME**

|**Numeric Value**|**Data<br>type**|**Access**|**Coercion**|**High Level Functions**|
| :- | :- | :- | :- | :- |
|1150046|ViString|R/W|None|None|
## **Description**
Specifies the name of the waveform used to continually stream data during generation. 

**Default Value:** "" (empty string)

**Supported Devices:** PXIe-5672/5673/5673E, PXIe-5820/5830/5831/5832/5840/5841 

**Related Topics**

Streaming

Streaming Waveform Data
# **NIRFSG\_ATTR\_STREAMING\_WRITE\_TIMEOUT**

|**Numeric Value**|**Data<br>type**|**Access**|**Coercion**|**High Level Functions**|
| :- | :- | :- | :- | :- |
|1150140|ViReal64|R/W|None|None|
## **Description**
Indicates the maximum amount of time allowed to complete a streaming write operation. 

**Default Value:** 10.0 seconds

**Supported Devices:** PXIe-5672/5673/5673E, PXIe-5820/5830/5831/5832/5840/5841

**Related Topics**

Streaming

Streaming Waveform Data
# **NIRFSG\_ATTR\_DIGITAL\_EQUALIZATION\_ENABLED**

|**Numeric Value**|**Data<br>type**|**Access**|**Coercion**|**High Level Functions**|
| :- | :- | :- | :- | :- |
|1150012|ViInt32|R/W|None|None|
## **Description**
When this attribute is enabled, NI-RFSG equalizes the waveform data to correct for variations in the response of the NI-RFSG device. Enabling digital equalization improves the modulation error rates (MER) and error vector magnitude (EVM) for signals with large bandwidths (> 500 kHz), but it increases tuning times. 

On the PXI-5670/5671, equalization is performed in the software, so tuning time is increased. On the PXIe-5672, equalization is performed in the hardware so that there is no compromise in performance.

This attribute applies only when the [NIRFSG_ATTR_GENERATION_MODE](#chmtopic131) attribute is set to NIRFSG\_VAL\_ARB\_WAVEFORM or NIRFSG\_VAL\_SCRIPT. To set this attribute, the NI-RFSG device must be in the Configuration state.

PXIe-5644/5645/5646, PXIe-5820/5830/5831/5832/5840/5841: NIRFSG\_VAL\_ENABLE is the only supported value for this device.

**Defined Values:**

|NIRFSG\_VAL\_ENABLE|Filter is applied.|
| :- | :- |
|NIRFSG\_VAL\_DISABLE|Filter is not applied|
**Default Value:**

PXI-5670/5671: NIRFSG\_VAL\_DISABLE

PXIe-5644/5645/5646, PXIe-5672, PXIe-5820/5830/5831/5832/5840/5841: NIRFSG\_VAL\_ENABLE

**Supported Devices:** PXIe-5644/5645/5646, PXI-5670/5671, PXIe-5672, PXIe-5820/5830/5831/5832/5840/5841

**Related Topics**

Response and Software Equalization—Refer to this topic for more information about equalization performed in software.

Frequency Tuning Times
# **NIRFSG\_ATTR\_DIGITAL\_PATTERN**

|**Numeric Value**|**Data<br>type**|**Access**|**Coercion**|**High Level Functions**|
| :- | :- | :- | :- | :- |
|1150044|ViBoolean|R/W|None|None|
## **Description**
Enables or disables digital pattern on the PXI-5421/5441 AWG module. This attribute must be set to VI\_TRUE to enable signal routing to and from the Digital Data & Control connector.

To set this attribute, the NI-RFSG device must be in the Configuration state.

**Defined Values:**

|VI\_TRUE|Signal routing enabled.|
| :- | :- |
|VI\_FALSE|Signal routing disabled.|
**Default Value:** VI\_FALSE

**Supported Devices:** PXI-5670/5671
# **NIRFSG\_ATTR\_GENERATION\_MODE**

|**Numeric Value**|**Data<br>type**|**Access**|**Applies to**|**Coercion**|**High Level Functions**|
| :- | :- | :- | :- | :- | :- |
|1150018|ViInt32|R/W|N/A|None|[niRFSG_ConfigureGenerationMode](#chmtopic5)|
## **Description**
Specifies whether to generate a continuous wave (CW) signal, the arbitrary waveform specified by the [NIRFSG_ATTR_ARB_SELECTED_WAVEFORM](#chmtopic152) attribute, or the script specified by the [NIRFSG_ATTR_SELECTED_SCRIPT](#chmtopic140) attribute, upon calling the [niRFSG_Initiate](#chmtopic79) function.

To set this attribute, the NI-RFSG device must be in the Configuration state.

**Defined Values:**

|NIRFSG\_VAL\_CW|Configures the RF signal generator to generate a CW signal.|
| :- | :- |
|NIRFSG\_VAL\_ARB\_WAVEFORM|Configures the RF signal generator to generate the arbitrary waveform specified by the NIRFSG\_ATTR\_ARB\_SELECTED\_WAVEFORM attribute.|
|NIRFSG\_VAL\_SCRIPT|Configures the RF signal generator to generate arbitrary waveforms as directed by the NIRFSG\_ATTR\_SELECTED\_SCRIPT attribute. |
**Default Value:** NIRFSG\_VAL\_CW

**Supported Devices:** PXIe-5644/5645/5646, PXI/PXIe-5650/5651/5652, PXIe-5653/5654/5654 with PXIe-5696 (CW support only), PXI-5670/5671, PXIe-5672/5673/5673E, PXIe-5820/5830/5831/5832/5840/5841

**Related Topics**

Assigning Properties or Attributes to a Waveform

Scripting Instructions—Refer to this topic for more information about scripting.
# **NIRFSG\_ATTR\_IQ\_RATE**

|**Numeric Value**|**Data<br>type**|**Access**|**Coercion**|**High Level Functions**|
| :- | :- | :- | :- | :- |
|1250452|ViReal64|R/W|None|None|
## **Description**
This attribute specifies the I/Q rate of the arbitrary waveform. The I/Q rate is coerced to a value the hardware can achieve. Read this value back after setting it to see the actual I/Q rate. NI-RFSG internally uses an FIR filter with flat response up to (0.4 × IQ rate). Given a desired signal with the maximum frequency content *f*, sample the signal at an I/Q rate greater than or equal to (*f*/0.4).

This attribute applies only when the [NIRFSG_ATTR_GENERATION_MODE](#chmtopic131) attribute is set to NIRFSG\_VAL\_ARB\_WAVEFORM or NIRFSG\_VAL\_SCRIPT.

|![Note](Aspose.Words.f64c409b-e43e-449e-924e-6094cc6b89d4.001.png)|**Note**  Use this attribute to associate an I/Q rate with a waveform.|
| :- | :- |
To set this attribute, the NI-RFSG device must be in the Configuration state.

**Valid Values:**

|**Device**|**I/Q Rates**|
| :-: | :-: |
|PXIe-5644/5645|Up to 120 MS/s.|
|PXIe-5646|Up to 250 MS/s.|
|PXI-5670 |50 MS/s\*|
||100 MS/s|
|PXI-5671|50 MS/s\*|
||100 MS/s|
||\*(100 MS/s)/*n*, where *n* is divisible by 2 between 12 to 512, and divisible by 4 between 512 to 1,024 (*n* = 12, 14, 16, ..., 512, 516, 520, ..., 1,024). Setting the I/Q rate to one of these value enables the DUC.|
|PXIe-5672 |Up to 100 MS/s.|
|PXIe-5673/5673E|Up to 200 MS/s. |

|![Note](Aspose.Words.f64c409b-e43e-449e-924e-6094cc6b89d4.001.png)|**Note**  If an PXIe-5450 with module revisions A or B is used as part of your PXIe-5673/5673E, the NI-FGEN NIFGEN\_ATTR\_COMPENSATE\_FOR\_FILTER\_GROUP\_DELAY attribute is disabled if the requested I/Q rate is less than 1.5 MS/s.|
| :- | :- |

| :- | :- |
|PXIe-5820/5830/5831/5832/5840/5841|Up to 1.25 GS/s.|
|<p>Setting this attribute to 50 MS/s on the PXI-5670/5671 and PXIe-5672 has the following implications: </p><p>- NI-RFSG is forced to place the carrier frequency at 18 MHz ± 1 MHz to avoid aliasing. Forcing the IF carrier frequency to that point implies that NI-RFSG cannot select a carrier frequency that could optimize the waveform size if phase continuity is enabled.</p><p>- Output signal bandwidth must be <5 MHz to avoid aliasing. </p><p>- Close-in phase noise is higher.</p>||
**Supported Devices:** PXIe-5644/5645/5646, PXI-5670/5671, PXIe-5672/5673/5673E, PXIe-5820/5830/5831/5832/5840/5841

**Related Topics**

Streaming

Assigning Properties or Attributes to a Waveform—Refer to this topic for more information about using this attribute to associate an I/Q rate with a waveform.

Digital Upconverter
# **NIRFSG\_ATTR\_IQ\_SWAP\_ENABLED**

|**Numeric Value**|**Data<br>type**|**Access**|**Coercion**|**High Level Functions**|
| :- | :- | :- | :- | :- |
|1250404|ViBoolean|R/W|None|None|
## **Description**
Enables or disables the inverse phase rotation of the I/Q signal by swapping the I and Q inputs.

To set this attribute, the NI-RFSG device must be in the Configuration state.

**Defined Values:**

|VI\_TRUE|NI-RFSG device applies noninverse phase rotation of the I/Q signal.|
| :- | :- |
|VI\_FALSE|NI-RFSG device applies inverse phase rotation of the I/Q signal.|
**Default Value:** VI\_FALSE

**Supported Devices:** PXIe-5644/5645/5646, PXI-5670/5671, PXIe-5672/5673/5673E, PXIe-5820/5830/5831/5832/5840/5841
# **NIRFSG\_ATTR\_MEMORY\_SIZE**

|**Numeric Value**|**Data<br>type**|**Access**|**Coercion**|**High Level Functions**|
| :- | :- | :- | :- | :- |
|1150061|ViInt32|RO|None|None|
## **Description**
The total amount of memory on the signal generator in bytes.

|![Note](Aspose.Words.f64c409b-e43e-449e-924e-6094cc6b89d4.001.png)|**Note**  Not all onboard memory is available for waveform storage. A portion of onboard memory stores scripts that specify how the waveforms are generated. These scripts typically require less than 1 KB of onboard memory.|
| :- | :- |
**Units:** bytes

**Supported Devices:** PXIe-5644/5645/5646, PXI-5670/5671, PXIe-5672/5673/5673E, PXIe-5820/5830/5831/5832/5840/5841

**Related Topics**

Memory Options

Phase Continuity
# **NIRFSG\_ATTR\_PHASE\_CONTINUITY\_ENABLED**

|**Numeric Value**|**Data<br>type**|**Access**|**Coercion**|**High Level Functions**|
| :- | :- | :- | :- | :- |
|1150005|ViInt32|R/W|None|None|
## **Description**
Specifies whether the driver maintains phase continuity in the arbitrary waveforms. When this attribute is set to NIRFSG\_VAL\_ENABLE, NI-RFSG may increase the waveform size. When this attribute is set to NIRFSG\_VAL\_ENABLE, the [NIRFSG_ATTR_FREQUENCY_TOLERANCE](#chmtopic311) attribute specifies the maximum allowable frequency error that can be introduced when keeping the signal phase-continuous. To set the NIRFSG\_ATTR\_PHASE\_CONTINUITY\_ENABLED attribute, the NI-RFSG device must be in the Configuration state. NIRFSG\_ATTR\_PHASE\_CONTINUITY\_ENABLED applies only when the [NIRFSG_ATTR_GENERATION_MODE](#chmtopic131) attribute is set to NIRFSG\_VAL\_ARB\_WAVEFORM or NIRFSG\_VAL\_SCRIPT.

PXI-5671: When using the PXI-5671 with I/Q rates less than or equal to 8.33 MS/s, an input phase-continuous signal is always phase-continuous upon output, and this attribute has no effect.

PXIe-5644/5645/5646, PXIe-5672/5673/5673E, PXIe-5820/5830/5831/5832/5840/5841: Phase continuity is *always* enabled on this device.

**Defined Values:**

|**NIRFSG\_ATTR\_PHASE\_CONTINUITY\_ENABLED Attribute Setting**|**NIRFSG\_ATTR\_PHASE\_CONTINUITY\_ENABLED Attribute Settings with I/Q Rates > 8.33 MS/s.** ||
| :-: | :-: | :- |
||**NIRFSG\_VAL\_ARB\_WAVEFORM**|**NIRFSG\_VAL\_SCRIPT**|
|NIRFSG\_VAL\_AUTO|The arbitrary waveform may be repeated to ensure phase continuity after upconversion. This setting could cause waveform size to increase.|Warning condition—NI-RFSG cannot guarantee a phase-continuous output signal in Script mode. Phase continuity is automatically disabled in Script mode and the arbitrary waveform plays back without regard to any possible phase discontinuities introduced by upconversion.|
|NIRFSG\_VAL\_ENABLE|The arbitrary waveform may be repeated to ensure phase continuity after upconversion. Enabling this attribute could cause waveform size to increase.|Error condition—NI-RFSG cannot guarantee a phase-continuous output signal in Script mode.|
|NIRFSG\_VAL\_DISABLED|The arbitrary waveform plays back without regard to any possible phase discontinuities introduced by upconversion. The time duration of the original waveform is maintained.|The arbitrary waveform plays back without regard to any possible phase discontinuities introduced by upconversion. The time duration of the original waveform is maintained.|
**Default Value:** NIRFSG\_VAL\_AUTO

**Supported Devices:** PXIe-5644/5645/5646, PXI-5670/5671, PXIe-5672/5673/5673E, PXIe-5820/5830/5831/5832/5840/5841

**Related Topics**

Phase Continuity

Arb Waveform Mode Tuning Speed Factors
# **NIRFSG\_ATTR\_ARB\_PRE\_FILTER\_GAIN**
## **Specific Attribute** 

|**Numeric Value**|**Data<br>type**|**Access**|**Applies to**|**Coercion**|**High Level Functions**|
| :- | :- | :- | :- | :- | :- |
|1150025|ViReal64|R/W|N/A|None|None|
## **Description**
Specifies the AWG prefilter gain. The prefilter gain is applied to the waveform data before any other signal processing. Reduce this value to prevent overflow in the AWG interpolation filters. Other gains on the NI-RFSG device are automatically adjusted to compensate for nonunity AWG prefilter gain. The PXI-5671, PXIe-5672 must be in the Configuration state to use this attribute. However, the PXIe-5644/5645/5646, PXIe-5673/5673E, and PXIe-5820/5830/5831/5832/5840/5841 can be in either the Configuration or the Generation state to use this attribute. 

On the PXI-5671, this attribute applies only when the [NIRFSG_ATTR_IQ_RATE](#chmtopic132) attribute is set to a value less than or equal to 8.33 MS/s. On the PXIe-5644/5645/5646, PXIe-5672/5673/5673E, and PXIe-5820/5830/5831/5832/5840/5841, this attribute is always applicable.

**Units**: dB

**Default Value:** 0 dB

**Supported Devices:** PXIe-5644/5645/5646, PXI-5671, PXIe-5672/5673/5673E, PXIe-5820/5830/5831/5832/5840/5841
# Pulse Shaping

# **NIRFSG\_ATTR\_ARB\_FILTER\_TYPE**

|**Numeric Value**|**Data<br>type**|**Access**|**Applies to**|**Coercion**|**High Level Functions**|
| :- | :- | :- | :- | :- | :- |
|1150056|ViInt32|R/W|N/A|None|None|
## **Description**
Specifies the pulse-shaping filter type for the FIR filter. You can use this attribute only with signal generators that support onboard signal processing (OSP). NI-RFSG returns an error if you use this attribute with a device that does not support OSP. 

**Defined Values:**

|NIRFSG\_VAL\_ARB\_FILTER\_TYPE\_NONE|No filter type is applied.|
| :- | :- |
|NIRFSG\_VAL\_ARB\_FILTER\_TYPE\_ROOT\_RAISED\_COSINE|Applies a root-raised cosine filter to the data with the alpha value specified with the [NIRFSG_ATTR_ARB_FILTER_ROOT_RAISED_COSINE_ALPHA](#chmtopic139) attribute.|
|NIRFSG\_VAL\_ARB\_FILTER\_TYPE\_RAISED\_COSINE|Applies a raised cosine filter to the data with the alpha value specified with the [NIRFSG_ATTR_ARB_FILTER_RAISED_COSINE_ALPHA](#chmtopic138) attribute.|
**Default Value:** NIRFSG\_VAL\_ARB\_FILTER\_TYPE\_NONE

**Supported Devices:** PXI-5670/5671, PXIe-5672/5673/5673E
# **NIRFSG\_ATTR\_ARB\_FILTER\_RAISED\_COSINE\_ALPHA**

|**Numeric Value**|**Data<br>type**|**Access**|**Coercion**|**High Level Functions**|
| :- | :- | :- | :- | :- |
|1150060|ViReal64|R/W|None|None|
## **Description**
Specifies the alpha value to use when calculating the pulse-shaping filter coefficients. You can use this attribute only when the [NIRFSG_ATTR_ARB_FILTER_TYPE](#chmtopic137) attribute is set to NIRFSG\_VAL\_ARB\_RAISED\_COSINE and with signal generators that support onboard signal processing (OSP). NI-RFSG returns an error if you use this attribute with a device that does not support OSP. 

**Supported Devices:** PXI-5671, PXIe-5672/5673/5673E
# **NIRFSG\_ATTR\_ARB\_FILTER\_ROOT\_RAISED\_COSINE\_ALPHA**

|**Numeric Value**|**Data<br>type**|**Access**|**Coercion**|**High Level Functions**|
| :- | :- | :- | :- | :- |
|1150057|ViReal64|R/W|None|None|
## **Description**
Specifies the alpha value to use when calculating the pulse-shaping FIR filter coefficients. You can use this attribute only when the [NIRFSG_ATTR_ARB_FILTER_TYPE](#chmtopic137) attribute is set to NIRFSG\_VAL\_ARB\_ROOT\_RAISED\_COSINE and with signal generators that support onboard signal processing (OSP). NI-RFSG returns an error if you use this attribute with a device that does not support OSP.

**Supported Devices:** PXI-5671, PXIe-5672/5673/5673E
# **NIRFSG\_ATTR\_SELECTED\_SCRIPT**
## **Specific Attribute** 

|**Numeric Value**|**Data<br>type**|**Access**|**Applies to**|**Coercion**|**High Level Functions**|
| :- | :- | :- | :- | :- | :- |
|1150023|ViString|R/W|N/A|None|None|
## **Description**
Specifies the script in onboard memory to generate upon calling the [niRFSG_Initiate](#chmtopic79) function when the [NIRFSG_ATTR_GENERATION_MODE](#chmtopic131) attribute is set to NIRFSG\_VAL\_SCRIPT.

The NIRFSG\_ATTR\_SELECTED\_SCRIPT attribute is ignored when the NIRFSG\_ATTR\_GENERATION\_MODE attribute is set to NIRFSG\_VAL\_ARB\_WAVEFORM or NIRFSG\_VAL\_CW. To set the NIRFSG\_ATTR\_SELECTED\_SCRIPT attribute, the NI-RFSG device must be in the Configuration state.

**Supported Devices:** PXIe-5644/5645/5646, PXI-5670/5671, PXIe-5672/5673/5673E, PXIe-5820/5830/5831/5832/5840/5841

**Related Topics**

Assigning Properties or Attributes to a Waveform

Scripting Instructions
# **NIRFSG\_ATTR\_SIGNAL\_BANDWIDTH**

|**Numeric Value**|**Data<br>type**|**Access**|**Coercion**|**High Level Functions**|
| :- | :- | :- | :- | :- |
|1150007|ViReal64|R/W|None|None|
## **Description**
Specifies the bandwidth of the arbitrary signal. This value must be less than or equal to (0.8 × [I/Q rate](#chmtopic132)).

NI-RFSG defines *signal bandwidth* as twice the maximum baseband signal deviation from 0 Hz. Usually, the baseband signal center frequency is 0 Hz. In such cases, the signal bandwidth is simply the baseband signal's minimum frequency subtracted from its maximum frequency, or *f*max - *f*min. 

This attribute applies only when the [NIRFSG_ATTR_GENERATION_MODE](#chmtopic131) attribute is set to NIRFSG\_VAL\_ARB\_WAVEFORM or NIRFSG\_VAL\_SCRIPT, except for when using the PXIe-5830/5831/5832/5840/5841, which supports setting this attribute in all supported generation modes. To set the NIRFSG\_ATTR\_SIGNAL\_BANDWIDTH attribute, the NI-RFSG device must be in the Configuration state. 

PXI-5670/5671, PXIe-5672: Based on your signal bandwidth, NI-RFSG determines whether to configure the upconverter center frequency in increments of 1 MHz or 5 MHz. Failure to configure this attribute may result in the signal being placed outside the upconverter passband.

PXIe-5644/5645/5646, PXIe-5673/5673E: This attribute is used only for error-checking purposes. Otherwise, this attribute is ignored.

PXIe-5820/5830/5831/5832/5840/5841: Based on your signal bandwidth, NI-RFSG decides the equalized bandwidth. If this attribute is not set, NI-RFSG uses the maximum available signal bandwidth. For the PXIe-5840/5841, the maximum allowed signal bandwidth depends on the upconverter center frequency. Refer to the specifications document for your device for more information about signal bandwidth. The device specifications depend on the signal bandwidth.

**Units**: hertz (Hz)

**Supported Devices:** PXI-5610, PXIe-5611, PXIe-5644/5645/5646, PXI-5670/5671, PXIe-5672/5673/5673E, PXIe-5820/5830/5831/5832/5840/5841

**Related Topics**

Phase-Locked Loop Bandwidth

Frequency Tuning Times

PXIe-5830 Frequency and Bandwidth Selection

PXIe-5831/5832 Frequency and Bandwidth Selection

PXIe-5841 Frequency and Bandwidth Selection
# **NIRFSG\_ATTR\_DEVICE\_INSTANTANEOUS\_BANDWIDTH**
## **Specific Attribute** 

|**Numeric Value**|**Data<br>type**|**Access**|**Coercion**|**High Level Functions**|
| :- | :- | :- | :- | :- |
|1150226|ViReal64|R/W|None|None|
## **Description**
Specifies the bandwidth of the device. The instantaneous bandwidth is the effective real-time bandwidth of the signal path for your configuration.

The [signal bandwidth](#chmtopic141), centered at the [RF frequency](#chmtopic308) must fit within the device instantaneous bandwidth, which is centered at the [upconverter center frequency](#chmtopic328).

**Units**: Hz

**Default Value**: N/A

**Supported Devices**: PXIe-5820/5830/5831/5832/5840/5841

**Related Topics**

PXIe-5830 Frequency and Bandwidth Selection

PXIe-5831/5832 Frequency and Bandwidth Selection

PXIe-5841 Frequency and Bandwidth Selection
# **NIRFSG\_ATTR\_ARB\_WAVEFORM\_SOFTWARE\_SCALING\_FACTOR**

|**Numeric Value**|**Data<br>type**|**Access**|**Coercion**|**High Level Functions**|
| :- | :- | :- | :- | :- |
|1150052|ViReal64|R/W|None|None|
## **Description**
Specifies how much to scale the data before writing it with the [niRFSG_WriteArbWaveform](#chmtopic6) function. The resulting waveform must be smaller than 1.0 in complex magnitude. This attribute is supported only if you set the [NIRFSG_ATTR_POWER_LEVEL_TYPE](#chmtopic325) attribute to NIRFSG\_VAL\_PEAK\_POWER. 

**Default Value:** 1.0

**Supported Devices:** PXIe-5644/5645/5646, PXI-5670/5671, PXIe-5672/5673/5673E, PXIe-5820/5830/5831/5832/5840/5841

**Related Topics**

Spurious Performance
# Waveform Attributes

# **NIRFSG\_ATTR\_WAVEFORM\_IQ\_RATE**

|**Numeric Value**|**Data<br>type**|**Access**|**Coercion**|**High Level Functions**|
| :- | :- | :- | :- | :- |
|1150263|ViReal64|R/W|None|None|
## **Description**
Specifies the I/Q rate of the waveform. To set this attribute, the NI-RFSG device must be in the Configuration state.

**Supported Devices:** PXIe-5820/5830/5831/5832/5840/5841

**Related Topics**

Streaming

Assigning Properties or Attributes to a Waveform—Refer to this topic for more information about using this attribute to associate an I/Q rate with a waveform.

Digital Upconverter
# **NIRFSG\_ATTR\_WAVEFORM\_PAPR**

|**Numeric Value**|**Data<br>type**|**Access**|**Coercion**|**High Level Functions**|
| :- | :- | :- | :- | :- |
|1150266|ViReal64|R/W|None|None|
## **Description**
Specifies the peak-to-average power ratio (PAPR).

**Supported Devices:** PXIe-5820/5830/5831/5832/5840/5841
# **NIRFSG\_ATTR\_WAVEFORM\_RUNTIME\_SCALING**

|**Numeric Value**|**Data<br>type**|**Access**|**Coercion**|**High Level Functions**|
| :- | :- | :- | :- | :- |
|1150265|ViReal64|R/W|None|None|
## **Description**
Specifies the waveform runtime scaling. The waveform runtime scaling is applied to the waveform data before any other signal processing.

**Units**: dB

**Supported Devices:** PXIe-5820/5830/5831/5832/5840/5841, PXIe-5841 with PXIe-5655
# **NIRFSG\_ATTR\_WAVEFORM\_RF\_BLANKING**

|**Numeric Value**|**Data<br>type**|**Access**|**Coercion**|**High Level Functions**|
| :- | :- | :- | :- | :- |
|1150278|ViInt32|R/W|None|None|
## **Description**
Enables or disables RF blanking.

|**NIRFSG\_ATTR\_RF\_BLANKING\_SOURCE**|**NIRFSG\_ATTR\_WAVEFORM\_RF\_BLANKING**|**Behaviour**|
| :-: | :-: | :-: |
|"" (empty string)|NIRFSG\_VAL\_DISABLE|No blanking performed.|
|"" (empty string)|NIRFSG\_VAL\_ENABLE|Blanking performed based on burst start and stop values and blanking source set to private marker.|
|NIRFSG\_VAL\_MARKER0, NIRFSG\_VAL\_MARKER1, NIRFSG\_VAL\_MARKER2, or NIRFSG\_VAL\_MARKER3|NIRFSG\_VAL\_DISABLE|Blanking performed based on the marker locations for the marker that the user set in the blanking source.|
|NIRFSG\_VAL\_MARKER0, NIRFSG\_VAL\_MARKER1, NIRFSG\_VAL\_MARKER2, or NIRFSG\_VAL\_MARKER3|NIRFSG\_VAL\_ENABLE|Error is shown.|
**Defined Values:**

|NIRFSG\_VAL\_ENABLE|RF blanking is enabled.|
| :- | :- |
|NIRFSG\_VAL\_DISABLE|RF blanking is disabled.|
**Default Value:** NIRFSG\_VAL\_DISABLED

**Supported Devices:** PXIe-5820/5830/5831/5832/5840/5841

**Related Topics**

Marker Events
# **NIRFSG\_ATTR\_WAVEFORM\_SIGNAL\_BANDWIDTH**

|**Numeric Value**|**Data<br>type**|**Access**|**Coercion**|**High Level Functions**|
| :- | :- | :- | :- | :- |
|1150264|ViReal64|R/W|None|None|
## **Description**
Specifies the bandwidth of the arbitrary signal. This value must be less than or equal to (0.8 × [I/Q rate](#chmtopic132)).

**Units**: hertz (Hz)

**Supported Devices:** PXIe-5820/5830/5831/5832/5840/5841
# Waveform Capabilities

# **NIRFSG\_ATTR\_ARB\_MAX\_NUMBER\_WAVEFORMS**

|**Numeric Value**|**Data<br>type**|**Access**|**Coercion**|**High Level Functions**|
| :- | :- | :- | :- | :- |
|1250454|ViInt32|RO|None|[niRFSG_QueryArbWaveformCapabilities](#chmtopic96)|
## **Description**
Returns the maximum number of waveforms the device can hold in memory.

**Supported Devices:** PXIe-5644/5645/5646, PXI-5670/5671, PXIe-5672/5673/5673E, PXIe-5820/5830/5831/5832/5840/5841 
# **NIRFSG\_ATTR\_ARB\_WAVEFORM\_SIZE\_MAX**

|**Numeric Value**|**Data<br>type**|**Access**|**Coercion**|**High Level Functions**|
| :- | :- | :- | :- | :- |
|1250457|ViInt32|RO|None|[niRFSG_QueryArbWaveformCapabilities](#chmtopic96)|
## **Description**
Returns the size of the largest waveform that is allowed.

To read this attribute, the NI-RFSG device must be in the Configuration state.

For the PXI-5671 and PXIe-5672, the value of this attribute depends on the I/Q rate. Set the [I/Q rate](#chmtopic132) before reading this attribute. For the PXIe-5673/5673E, the maximum waveform size is reduced to account for the amount of device memory currently used.

|![Note](Aspose.Words.f64c409b-e43e-449e-924e-6094cc6b89d4.001.png)|**Note**  Not all onboard memory is available for waveform storage. A portion of onboard memory stores scripts that specify how the waveforms are generated. These scripts typically require less than 1 KB of onboard memory.|
| :- | :- |
**Supported Devices:** PXIe-5644/5645/5646, PXI-5670/5671, PXIe-5672/5673/5673E, PXIe-5820/5830/5831/5832/5840/5841
# **NIRFSG\_ATTR\_ARB\_WAVEFORM\_SIZE\_MIN**

|**Numeric Value**|**Data<br>type**|**Access**|**Coercion**|**High Level Functions**|
| :- | :- | :- | :- | :- |
|1250456|ViInt32|RO|None|[niRFSG_QueryArbWaveformCapabilities](#chmtopic96)|
## **Description**
Returns the smallest allowable waveform size. For the PXI-5671 and PXIe-5672, the value of this attribute depends on the I/Q rate. Set the [NIRFSG_ATTR_IQ_RATE](#chmtopic132) attribute before reading this attribute.

**Supported Devices:** PXIe-5644/5645/5646, PXI-5670/5671, PXIe-5672/5673/5673E, PXIe-5820/5830/5831/5832/5840/5841
# **NIRFSG\_ATTR\_ARB\_SELECTED\_WAVEFORM**

|**Numeric Value**|**Data<br>type**|**Access**|**Coercion**|**High Level Functions**|
| :- | :- | :- | :- | :- |
|1250451|ViString|R/W|None|[niRFSG_SelectArbWaveform](#chmtopic13)|
## **Description**
Specifies the waveform in onboard memory to generate upon calling the [niRFSG_init](#chmtopic3) function when the [NIRFSG_ATTR_GENERATION_MODE](#chmtopic131) attribute is set to NIRFSG\_VAL\_ARB\_WAVEFORM. The NIRFSG\_ATTR\_ARB\_SELECTED\_WAVEFORM attribute is ignored when the NIRFSG\_ATTR\_GENERATION\_MODE attribute is set to NIRFSG\_VAL\_SCRIPT or NIRFSG\_VAL\_CW. To set the NIRFSG\_ATTR\_ARB\_SELECTED\_WAVEFORM attribute, the NI-RFSG device must be in the Configuration state.

**Default Value:** "" (empty string)

**Supported Devices:** PXIe-5644/5645/5646, PXI-5670/5671, PXIe-5672/5673/5673E, PXIe-5820/5830/5831/5832/5840/5841

**Related Topics**

Assigning Properties or Attributes to a Waveform
# **NIRFSG\_ATTR\_ARB\_WAVEFORM\_QUANTUM**

|**Numeric Value**|**Data<br>type**|**Access**|**Coercion**|**High Level Functions**|
| :- | :- | :- | :- | :- |
|1250455|ViInt32|RO|None|[niRFSG_QueryArbWaveformCapabilities](#chmtopic96)|
## **Description**
Returns the waveform quantum for the device. The number of samples in a waveform must be an integer multiple of the waveform quantum. The other restrictions on the length of the waveform are the [minimum](#chmtopic151) and [maximum](#chmtopic150) arbitrary waveform sizes. 

PXI-5671, PXIe-5672: The value of this attribute depends on the I/Q rate. Set the [NIRFSG_ATTR_IQ_RATE](#chmtopic132) attribute before reading this attribute.

**Supported Devices:** PXIe-5644/5645/5646, PXI-5670/5671, PXIe-5672/5673/5673E, PXIe-5820/5830/5831/5832/5840/5841 
# **NIRFSG\_ATTR\_ARB\_WAVEFORM\_REPEAT\_COUNT**

|**Numeric Value**|**Data<br>type**|**Access**|**Coercion**|**High Level Functions**|
| :- | :- | :- | :- | :- |
|1150158|ViInt32|R/W|None|None|
## **Description**
Specifies the repeat count of a waveform when you set the [NIRFSG_ATTR_ARB_WAVEFORM_REPEAT_COUNT_IS_FINITE](#chmtopic155) attribute to VI\_TRUE. This attribute is valid only when you set the [NIRFSG_ATTR_GENERATION_MODE](#chmtopic131) attribute to NIRFSG\_VAL\_ARB\_WAVEFORM. To set this attribute, the NI-RFSG device must be in the Configuration state. 

**Default Value:** 1

**Supported Devices:** PXIe-5644/5645/5646, PXI-5670/5671, PXIe-5672/5673/5673E, PXIe-5820/5830/5831/5832/5840/5841
# **NIRFSG\_ATTR\_ARB\_WAVEFORM\_REPEAT\_COUNT\_IS\_FINITE**

|**Numeric Value**|**Data<br>type**|**Access**|**Coercion**|**High Level Functions**|
| :- | :- | :- | :- | :- |
|1150157|ViBoolean|R/W|None|None|
## **Description**
Specifies the repetition mode of a waveform when you set the [NIRFSG_ATTR_GENERATION_MODE](#chmtopic131) attribute to NIRFSG\_VAL\_ARB\_WAVEFORM. If you set this attribute to VI\_TRUE, the number of repetitions is determined by the [NIRFSG_ATTR_ARB_WAVEFORM_REPEAT_COUNT](#chmtopic154) attribute. To set this attribute, the NI-RFSG device must be in the Configuration state.

**Defined Values:**

|VI\_TRUE|Repeats the waveform a finite number of times.|
| :- | :- |
|VI\_FALSE|Repeats the waveform continuously until you abort the generation.|
**Default Value:** VI\_FALSE

**Supported Devices:** PXIe-5644/5645/5646, PXI-5670/5671, PXIe-5672/5673/5673E, PXIe-5820/5830/5831/5832/5840/5841
# Write Waveform Burst Detection

# **NIRFSG\_ATTR\_WRITE\_WAVEFORM\_BURST\_DETECTION**

|**Numeric Value**|**Data<br>type**|**Access**|**Coercion**|**High Level Functions**|
| :- | :- | :- | :- | :- |
|1150273|ViInt32|R/W|None|None|
## **Description**
Enables the detection of burst start and burst stop locations in the waveform. You can read the detected burst start and burst stop locations using [niRFSG_Get_Waveform_Burst_Start_Locations](#chmtopic349) and [niRFSG_Get_Waveform_Burst_Stop_Locations](#chmtopic350) functions respectively.

|![Note](Aspose.Words.f64c409b-e43e-449e-924e-6094cc6b89d4.001.png)|**Note**  When you download a waveform using [niRFSG_Read_and_Download_Waveform_From_file_(TDMS)](#chmtopic351) function and if [NIRFSG_ATTR_WAVEFORM_RF_BLANKING](#chmtopic147) attribute is enabled, you must set the NIRFSG\_ATTR\_WRITE\_WAVEFORM\_BURST\_DETECTION attribute to NIRFSG\_VAL\_DISABLE.|
| :- | :- |
**Defined Values:**

|NIRFSG\_VAL\_ENABLE|Burst detection is enabled.|
| :- | :- |
|NIRFSG\_VAL\_DISABLE|Burst detection is disabled.|
**Default Value:** NIRFSG\_VAL\_DISABLED

**Supported Devices:**PXIe-5820/5830/5831/5832/5840/5841
# **NIRFSG\_ATTR\_WRITE\_WAVEFORM\_BURST\_DETECTION\_MINIMUM\_BURST\_TIME**

|**Numeric Value**|**Data<br>type**|**Access**|**Coercion**|**High Level Functions**|
| :- | :- | :- | :- | :- |
|1150277|ViReal64|R/W|None|None|
## **Description**
Specifies the minimum duration of the detected bursts. Any detected burst with a duration smaller than the value of this attribute is ignored by NI-RFSG. This attribute is ignored when you disable the [NIRFSG_ATTR_WRITE_WAVEFORM_BURST_DETECTION](#chmtopic156) attribute or when you set the [NIRFSG_ATTR_WRITE_WAVEFORM_BURST_DETECTION_MODE](#chmtopic159) attribute to NIRFSG\_VAL\_AUTO. 

**Units:** seconds(s)

**Default Value:** 0

**Supported Devices:** PXIe-5820/5830/5831/5832/5840/5841
# **NIRFSG\_ATTR\_WRITE\_WAVEFORM\_BURST\_DETECTION\_MINIMUM\_QUIET\_TIME**

|**Numeric Value**|**Data<br>type**|**Access**|**Coercion**|**High Level Functions**|
| :- | :- | :- | :- | :- |
|1150275|ViReal64|R/W|None|None|
## **Description**
Specifies a time duration for which the signal must be quiet before a valid burst start location or after a valid burst stop location. This attribute is ignored when you disable the [NIRFSG_ATTR_WRITE_WAVEFORM_BURST_DETECTION](#chmtopic156) attribute or when you set the [NIRFSG_ATTR_WRITE_WAVEFORM_BURST_DETECTION_MODE](#chmtopic159) attribute to NIRFSG\_VAL\_AUTO. 

The default value of this attribute is 0, which means NI-RFSG does not look for a quiet time before or after detected burst start and stop locations. This attribute is useful for detecting burst locations in signals containing multiple bursts. However, each burst must have large changes in signal power within itself. By configuring the NIRFSG\_ATTR\_WRITE\_WAVEFORM\_BURST\_DETECTION\_MINIMUM\_QUIET\_TIME attribute to a value that is less than or equal to the minimum time between two adjacent bursts in the waveform, you can ensure that the burst start and stop locations are detected at the beginning and end of a burst respectively, rather than at the signal power change within a burst.

**Units:** seconds(s)

**Default Value:** 0

**Supported Devices:** PXIe-5820/5830/5831/5832/5840/5841
# **NIRFSG\_ATTR\_WRITE\_WAVEFORM\_BURST\_DETECTION\_MODE**

|**Numeric Value**|**Data<br>type**|**Access**|**Coercion**|**High Level Functions**|
| :- | :- | :- | :- | :- |
|1150274|ViInt32|R/W|None|None|
## **Description**
Specifies the algorithm that NI-RFSG uses to detect the burst start and burst stop locations in the waveform when burst detection is enabled using the [NIRFSG_ATTR_WRITE_WAVEFORM_BURST_DETECTION](#chmtopic156) attribute. When you set NIRFSG\_ATTR\_WRITE\_WAVEFORM\_BURST\_DETECTION\_MODE to NIRFSG\_VAL\_AUTO, NI-RFSG automatically detects the burst start and burst stop locations by analyzing the waveform. To fine-tune the burst detection process parameters yourself, you can set this attribute to NIRFSG\_VAL\_MANUAL and specify the burst detection parameters using the [NIRFSG_ATTR_WRITE_WAVEFORM_BURST_DETECTION_MINIMUM_QUIET_TIME](#chmtopic158), [NIRFSG_ATTR_WRITE_WAVEFORM_BURST_DETECTION_POWER_THRESHOLD](#chmtopic160), [NIRFSG_ATTR_WRITE_WAVEFORM_BURST_DETECTION_MINIMUM_BURST_TIME](#chmtopic157) attributes. 

**Defined Values:**

|NIRFSG\_VAL\_AUTO|NI-RFSG automatically detects the burst start and burst stop locations by analyzing the waveform.|
| :- | :- |
|NIRFSG\_VAL\_MANUAL|User sets the burst detection parameters.|
**Default Value:** NIRFSG\_VAL\_AUTO

**Supported Devices:** PXIe-5820/5830/5831/5832/5840/5841
# **NIRFSG\_ATTR\_WRITE\_WAVEFORM\_BURST\_DETECTION\_POWER\_THRESHOLD**

|**Numeric Value**|**Data<br>type**|**Access**|**Coercion**|**High Level Functions**|
| :- | :- | :- | :- | :- |
|1150276|ViReal64|R/W|None|None|
## **Description**
Specifies the relative power level at which burst start or stop locations are detected. The threshold is relative to the peak power in the waveform. NI-RFSG detects burst start (or burst stop) locations when the signal exceeds (or falls below) the level specified by this attribute. This attribute is ignored when you disable the [NIRFSG_ATTR_WRITE_WAVEFORM_BURST_DETECTION](#chmtopic156) attribute or when you set the [NIRFSG_ATTR_WRITE_WAVEFORM_BURST_DETECTION_MODE](#chmtopic159) attribute to NIRFSG\_VAL\_AUTO. 

**Units:** dB

**Default Value:** 0

**Supported Devices:** PXIe-5820/5830/5831/5832/5840/5841
# **NIRFSG\_ATTR\_WRITE\_WAVEFORM\_NORMALIZATION**

|**Numeric Value**|**Data<br>type**|**Access**|**Coercion**|**High Level Functions**|
| :- | :- | :- | :- | :- |
||ViInt32|R/W|None|None|
## **Description**
Specifies whether to perform the normalization on a waveform.

|![Note](Aspose.Words.f64c409b-e43e-449e-924e-6094cc6b89d4.001.png)|**Note**  You can not set NIRFSG\_ATTR\_WRITE\_WAVEFORM\_NORMALIZATION and NIRFSG\_ATTR\_POWER\_LEVEL\_TYPE attributes at the same time.|
| :- | :- |
**Defined Values:**

|NIRFSG\_VAL\_ENABLE|Enables normalization on a waveform to transform the waveform data so that its maximum is 1.00 and its minimum is -1.00|
| :- | :- |
|NIRFSG\_VAL\_DISABLE|Disables normalization on the waveform.|
**Default Value:** NIRFSG\_VAL\_DISABLED

**Supported Devices:** PXIe-5820/5830/5831/5832/5840/5841

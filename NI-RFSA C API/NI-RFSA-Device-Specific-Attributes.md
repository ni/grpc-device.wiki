# Device Specific Attributes
  - [**Vector Signal Transceiver**](#vector-signal-transceiver)
    - [**Signal Path**](#signal-path)
      - [**NIRFSA\_ATTR\_INPUT\_PORT**](#NIRFSA_ATTR_INPUT_PORT)
      - [**NIRFSA\_ATTR\_LO\_IN\_POWER**](#NIRFSA_ATTR_LO_IN_POWER)
      - [**NIRFSA\_ATTR\_LO\_OUT\_POWER**](#NIRFSA_ATTR_LO_OUT_POWER)
      - [**NIRFSA\_ATTR\_ABSOLUTE\_DELAY**](#NIRFSA_ATTR_ABSOLUTE_DELAY)
      - [**NIRFSA\_ATTR\_DECIMATION\_DELAY**](#NIRFSA_ATTR_DECIMATION_DELAY)
      - [**NIRFSA\_ATTR\_LO\_FREQUENCY\_STEP\_SIZE**](#NIRFSA_ATTR_LO_FREQUENCY_STEP_SIZE)
      - [**NIRFSA\_ATTR\_LO\_VCO\_FREQUENCY\_STEP\_SIZE**](#NIRFSA_ATTR_LO_VCO_FREQUENCY_STEP_SIZE)
      - [**NIRFSA\_ATTR\_LO\_PLL\_FRACTIONAL\_MODE\_ENABLED**](#NIRFSA_ATTR_LO_PLL_FRACTIONAL_MODE_ENABLED)
    - [**Acquisition**](#acquisition)
      - [**Advanced**](#advanced)
        - [**NIRFSA\_ATTR\_DOWNCONVERTER\_FREQUENCY\_OFFSET**](#NIRFSA_ATTR_DOWNCONVERTER_FREQUENCY_OFFSET)
    - [**Triggers**](#triggers)
      - [**Ref**](#ref)
        - [**IQ Analog Edge**](#iq-analog-edge)
          - [**NIRFSA\_ATTR\_IQ\_ANALOG\_EDGE\_REF\_TRIGGER\_SOURCE**](#NIRFSA_ATTR_IQ_ANALOG_EDGE_REF_TRIGGER_SOURCE)
          - [**NIRFSA\_ATTR\_IQ\_ANALOG\_EDGE\_REF\_TRIGGER\_HYSTERESIS**](#NIRFSA_ATTR_IQ_ANALOG_EDGE_REF_TRIGGER_HYSTERESIS)
          - [**NIRFSA\_ATTR\_IQ\_ANALOG\_EDGE\_REF\_TRIGGER\_SLOPE**](#NIRFSA_ATTR_IQ_ANALOG_EDGE_REF_TRIGGER_SLOPE)
          - [**NIRFSA\_ATTR\_IQ\_ANALOG\_EDGE\_REF\_TRIGGER\_LEVEL**](#NIRFSA_ATTR_IQ_ANALOG_EDGE_REF_TRIGGER_LEVEL)
      - [**Synchronization**](#synchronization)
        - [**NIRFSA\_ATTR\_SYNC\_START\_TRIGGER\_MASTER**](#NIRFSA_ATTR_SYNC_START_TRIGGER_MASTER)
        - [**NIRFSA\_ATTR\_SYNC\_START\_TRIGGER\_DIST\_LINE**](#NIRFSA_ATTR_SYNC_START_TRIGGER_DIST_LINE)
        - [**NIRFSA\_ATTR\_SYNC\_REF\_TRIGGER\_MASTER**](#NIRFSA_ATTR_SYNC_REF_TRIGGER_MASTER)
        - [**NIRFSA\_ATTR\_SYNC\_REF\_TRIGGER\_DIST\_LINE**](#NIRFSA_ATTR_SYNC_REF_TRIGGER_DIST_LINE)
        - [**NIRFSA\_ATTR\_SYNC\_ADVANCE\_TRIGGER\_MASTER**](#NIRFSA_ATTR_SYNC_ADVANCE_TRIGGER_MASTER)
        - [**NIRFSA\_ATTR\_SYNC\_ADVANCE\_TRIGGER\_DIST\_LINE**](#NIRFSA_ATTR_SYNC_ADVANCE_TRIGGER_DIST_LINE)
        - [**NIRFSA\_ATTR\_SYNC\_SAMPLE\_CLOCK\_MASTER**](#NIRFSA_ATTR_SYNC_SAMPLE_CLOCK_MASTER)
        - [**NIRFSA\_ATTR\_SYNC\_SAMPLE\_CLOCK\_DIST\_LINE**](#NIRFSA_ATTR_SYNC_SAMPLE_CLOCK_DIST_LINE)
        - [**NIRFSA\_ATTR\_SYNC\_REF\_TRIGGER\_DELAY\_ENABLED**](#NIRFSA_ATTR_SYNC_REF_TRIGGER_DELAY_ENABLED)
    - [**IQ In Port**](#iq-in-port)
      - [**NIRFSA\_ATTR\_IQ\_IN\_PORT\_CARRIER\_FREQUENCY**](#NIRFSA_ATTR_IQ_IN_PORT_CARRIER_FREQUENCY)
      - [**NIRFSA\_ATTR\_IQ\_IN\_PORT\_VERTICAL\_RANGE**](#NIRFSA_ATTR_IQ_IN_PORT_VERTICAL_RANGE)
      - [**NIRFSA\_ATTR\_IQ\_IN\_PORT\_TERMINAL\_CONFIGURATION**](#NIRFSA_ATTR_IQ_IN_PORT_TERMINAL_CONFIGURATION)
      - [**NIRFSA\_ATTR\_COMMON\_MODE**](#NIRFSA_ATTR_COMMON_MODE)
      - [**NIRFSA\_ATTR\_IQ\_IN\_PORT\_TEMPERATURE**](#NIRFSA_ATTR_IQ_IN_PORT_TEMPERATURE)
    - [**Device Characteristics**](#device-characteristics)
      - [**NIRFSA\_ATTR\_FPGA\_BITFILE\_PATH**](#NIRFSA_ATTR_FPGA_BITFILE_PATH)
    - [**Noise Source Power Enabled**](#noise-source-power-enabled)
      - [**NIRFSA\_ATTR\_MAX\_DEVICE\_INSTANTANEOUS\_BANDWIDTH**](#NIRFSA_ATTR_MAX_DEVICE_INSTANTANEOUS_BANDWIDTH)
      - [**NIRFSA\_ATTR\_MAX\_IQ\_RATE**](#NIRFSA_ATTR_MAX_IQ_RATE)
  - [**NI 5606**](#ni-5606)
    - [**NIRFSA\_ATTR\_NOISE\_SOURCE\_POWER\_ENABLED**](#NIRFSA_ATTR_NOISE_SOURCE_POWER_ENABLED)
# Vector Signal Transceiver

# Signal Path

# **NIRFSA\_ATTR\_INPUT\_PORT**

|**Data<br>type**|**Access**|**High Level Functions**|
| :- | :- | :- |
|ViInt32|R/W|None|
## **Description**
Specifies the connector(s) to use to acquire the signal. To set this attribute, the NI-RFSA device must be in the Configuration state. 

**Defined Values:**

|NIRFSA\_VAL\_RF\_IN (2000)|Enables the RF IN port.|
| :- | :- |
|NIRFSA\_VAL\_IQ\_IN (2001)|Enables the I/Q IN port.|
|NIRFSA\_VAL\_CAL\_IN (2002)|Enables the CAL IN port.|
|NIRFSA\_VAL\_I\_ONLY (2003)|Enables the I terminals of the I/Q IN port.|
**Default Values**:

**PXIe-5820**: NIRFSA\_VAL\_IQ\_IN

**All other devices**: NIRFSA\_VAL\_RF\_IN

**Supported Devices:** PXIe-5644/5645/5646, PXIe-5820/5830/5831/5832/5840/5841
# **NIRFSA\_ATTR\_LO\_IN\_POWER**

|**Data<br>type**|**Access**|**High Level Functions**|
| :- | :- | :- |
|ViReal64|R/W|None|
## **Description**
Returns the power level, in dBm, expected at the LO IN terminal when the [NIRFSA_ATTR_LO_SOURCE](#chmtopic177) attribute is set to NIRFSA\_VAL\_LO\_IN\_STR.

|![Note](Aspose.Words.b68c45c1-2828-4bd2-98fb-cbcc2a3c1c10.001.png)|**Note**  For the PXIe-5644/5645/5646, this attribute is always read-only.|
| :- | :- |
**Supported Devices:** PXIe-5644/5645/5646, PXIe-5830/5831/5832/5840/5841
# **NIRFSA\_ATTR\_LO\_OUT\_POWER**

|**Data<br>type**|**Access**|**High Level Functions**|
| :- | :- | :- |
|ViReal64|R/W|None|
## **Description**
Specifies the power level, in dBm, of the signal at the LO OUT terminal when the [NIRFSA_ATTR_EXPORT_ENABLED](#chmtopic178) attribute is set to VI\_TRUE.

To use this attribute for the PXIe-5830/5831/5832, you must use the channelName parameter of the niRFSA_SetAttributeViReal64 function to specify the name of the channel you are configuring. You can configure the LO1 and LO2 channels by using lo1 or lo2 as the channel string, or set the channel string to lo1,lo2 to configure both channels. For all other devices, the the only valid value for the channel string is "" (empty string).

**Units:** dBm

**Supported Devices:** PXIe-5830/5831/5832/5840/5841
# **NIRFSA\_ATTR\_ABSOLUTE\_DELAY**

|**Data<br>type**|**Access**|**High Level Functions**|
| :- | :- | :- |
|ViReal64|R/W|None|
## **Description**
Specifies the sub-sample clock delay, in seconds, to apply to the acquired signal. Use this attribute to reduce the trigger jitter when synchronizing multiple devices with NI-TClk. This attribute can also help maintain synchronization repeatability by writing the absolute delay value of a previous measurement to the current session.

To set this attribute, the NI-RFSA device must be in the Configuration state.

|![Note](Aspose.Words.b68c45c1-2828-4bd2-98fb-cbcc2a3c1c10.001.png)|**Note**  If this attribute is set, NI-TClk cannot do any sub-sample clock adjustment.|
| :- | :- |
**Units:** Seconds

**Valid Values:** Plus or minus half of one sample clock period

**Default Value**: 0

**Supported Devices:** PXIe-5668, PXIe-5820/5830/5831/5832/5840/5841
# **NIRFSA\_ATTR\_DECIMATION\_DELAY**

|**Data<br>type**|**Access**|**High Level Functions**|
| :- | :- | :- |
|ViReal64|R/W|None|
## **Description**
Specifies the sub-sample delay, in seconds, to apply to the acquired signal. To set this attribute, the NI-RFSA device must be in the Configuration state.

**Valid Values:** -4.16 ns to +4.16 ns

**Default Value**: 0

**Supported Devices:** PXIe-5644/5645/5646
# **NIRFSA\_ATTR\_LO\_FREQUENCY\_STEP\_SIZE**

|**Data<br>type**|**Access**|**High Level Functions**|
| :- | :- | :- |
|ViReal64|R/W|None|
## **Description**
Specifies the step size for tuning the local oscillator (LO) phase-locked loop (PLL).

You can only tune the LO frequency by multiples of the NIRFSA\_ATTR\_LO\_FREQUENCY\_STEP\_SIZE attribute. For the PXIe-5644/5645/5646 and PXIe-5840/5841, the LO frequency can therefore be offset from the requested center frequency by as much as half of the NIRFSA\_ATTR\_LO\_FREQUENCY\_STEP\_SIZE attribute. This offset is corrected by digitally frequency shifting the NIRFSA\_ATTR\_LO\_FREQUENCY attribute to the value requested in either the [NIRFSA_ATTR_IQ_CARRIER_FREQUENCY](#chmtopic207) attribute or the [NIRFSA_ATTR_SPECTRUM_CENTER_FREQUENCY](#chmtopic217) attribute.

|![Note](Aspose.Words.b68c45c1-2828-4bd2-98fb-cbcc2a3c1c10.001.png)|**Note**  For the PXIe-5831 with PXIe-5653 and PXIe-5832 with PXIe-5653, this attribute is ignored if the PXIe-5653 is used as the LO source.|
| :- | :- |
The valid values for this attribute depend on the [NIRFSA_ATTR_LO_PLL_FRACTIONAL_MODE_ENABLED](#chmtopic373) attribute.

**PXIe-5644/5645/5646**—If the NIRFSA\_ATTR\_LO\_PLL\_FRACTIONAL\_MODE\_ENABLED attribute is set to NIRFSA\_VAL\_DISABLED, the specified value is coerced to the closest valid value.

**PXIe-5840/5841**—If the NIRFSA\_ATTR\_LO\_PLL\_FRACTIONAL\_MODE\_ENABLED attribute is set to NIRFSA\_VAL\_DISABLED, the specified value is coerced to the nearest valid value that is less than or equal to the desired step size.

|**NI\_RFSA\_ATTR\_LO\_PLL\_FRACTIONAL\_MODE\_ENABLED Attribute Setting**|**LO Frequency Step Size Attribute Valid Values on PXIe-5644/5645**|**LO Frequency Step Size Attribute Valid Values on PXIe-5646**|**LO Frequency Step Size Attribute Valid Values on PXIe-5840/5841**|**LO Frequency Step Size Attribute Valid Values on PXIe-5830/5831/5832**||**LO Frequency Step Size Attribute Valid Values on PXIe-5841 with PXIe-5655\***|
| :-: | :-: | :-: | :-: | :-: | :- | :-: |
|||||**LO1**|**LO2**||
|NIRFSA\_VAL\_ENABLED|50 kHz to 24 MHz|50 kHz to 25 MHz|50 kHz to 100 MHz|8 Hz to 400 MHz|4 Hz to 400 MHz|1 nHz to 50 MHz|
|NIRFSA\_VAL\_DISABLED|4 MHz, 5 MHz, 6 MHz, 12 MHz, 24 MHz|2 MHz, 5 MHz, 10 MHz, 25 MHz|1 MHz, 5 MHz, 10 MHz, 25 MHz, 50 MHz, 100 MHz|—|—||
|\* Values up to 100 MHz are coerced to 50 MHz|||||||


|!Note) topic for more information about available ports for your hardware configuration. |
| :- | :- |
**Default Values:**

**PXIe-5644/5645/5646:** 200 kHz

**PXIe-5830:** 2 MHz

**PXIe-5831/5832 (RF port):** 8 MHz

**PXIe-5831/5832 (IF port):** 2 MHz, 4 MHz

**PXIe-5840/5841:**

- Fractional mode: 500 kHz
- Integer mode: 10 MHz for frequencies less than or equal to 4 GHz. 20 MHz for frequencies greater than 4 GHz.

**PXIe-5841 with PXIe-5655:** 500 kHz

**Supported Devices:** PXIe-5644/5645/5646, PXIe-5830/5831/5832/5840/5841
# **NIRFSA\_ATTR\_LO\_VCO\_FREQUENCY\_STEP\_SIZE**
## **Specific Attribute**

|**Data<br>type**|**Access**|**High Level Functions**|
| :- | :- | :- |
|ViReal64|R/W|None|
## **Description**
Specifies the step size for tuning the internal voltage-controlled oscillator (VCO) used to generate the LO signal. 

|![Note](Aspose.Words.b68c45c1-2828-4bd2-98fb-cbcc2a3c1c10.001.png)|**Note**  Do not set this attribute with the [NIRFSA_ATTR_LO_FREQUENCY_STEP_SIZE](#chmtopic371) attribute.|
| :- | :- |
**Valid Values**:

LO1: 1 Hz to 50 MHz

LO2: 1 Hz to 100 MHz

**Default Values**: 1 MHz

**Supported Devices**: PXIe-5830/5831/5832
# **NIRFSA\_ATTR\_LO\_PLL\_FRACTIONAL\_MODE\_ENABLED**

|**Data<br>type**|**Access**|**High Level Functions**|
| :- | :- | :- |
|ViInt32|R/W|None|
## **Description**
Specifies whether to use fractional mode for the local oscillator (LO) phase-locked loop (PLL). Fractional mode gives a finer frequency step resolution, but it may result in non harmonic spurs. Refer to the device specifications for your device for more information about fractional mode and non harmonic spurs.

|![Note](Aspose.Words.b68c45c1-2828-4bd2-98fb-cbcc2a3c1c10.001.png)|**Note**  The NIRFSA\_ATTR\_LO\_PLL\_FRACTIONAL\_MODE\_ENABLED attribute is applicable only when using the internal LO.|
| :- | :- |


|![Note](Aspose.Words.b68c45c1-2828-4bd2-98fb-cbcc2a3c1c10.001.png)|**Note**  For the PXIe-5831 with PXIe-5653 and PXIe-5832 with PXIe-5653, this attribute is ignored if the PXIe-5653 is used as the LO source. For the PXIe-5841 with PXIe-5655, this attribute is ignored if the PXIe-5655 is used as the LO source.|
| :- | :- |
To use this attribute for the PXIe-5830/5831/5832, you must use the channelName parameter of the niRFSA_SetAttributeViInt32 function to specify the name of the channel you are configuring. You can configure the LO1 and LO2 channels by using lo1 or lo2 as the channel string, or set the channel string to lo1,lo2 to configure both channels. For all other devices, the the only valid value for the channel string is "" (empty string).

**Defined Values:**

|NIRFSA\_VAL\_DISABLED (1900)|The attribute is disabled.|
| :- | :- |
|NIRFSA\_VAL\_ENABLED (1901)|The attribute is enabled.|
**Default Value**: NIRFSA\_VAL\_ENABLED

**Supported Devices:** PXIe-5644/5645/5646, PXIe-5830/5831/5832/5840/5841
# Acquisition

# Advanced

# **NIRFSA\_ATTR\_DOWNCONVERTER\_FREQUENCY\_OFFSET**

|**Data<br>type**|**Access**|**High Level Functions**|
| :- | :- | :- |
|ViReal64|R/W|None|
## **Description**
Specifies an offset from the I/Q carrier frequency for the downconverter. If you set this attribute, any measurements outside the instantaneous bandwidth of the device are invalid. After you set this attribute, the RF downconverter is locked to that frequency offset until the value is changed or the attribute is reset.

**Valid Values:**

**PXIe-5646:** -100 MHz to +100 MHz

**PXIe-5830/5831/5832/5840/5841:** -625 MHz to +625 MHz

**All other devices:** -42 MHz to +42 MHz

**Default Values:** For spectrum acquisition types the driver automatically calculates the default to avoid residual LO power. For I/Q acquisition types the default is 0 Hz. If the center frequency is set to a non-multiple of the [NIRFSA_ATTR_SIGNAL_PATH_LO_FREQUENCY_STEP_SIZE](#chmtopic371) attribute, the NIRFSA\_ATTR\_DOWNCONVERTER\_FREQUENCY\_OFFSET attribute is set to compensate for the difference.

**Supported Devices:** PXIe-5644/5645/5646, PXIe-5830/5831/5832/5840/5841

**Related Topics**

PXIe-5830 Frequency and Bandwidth Selection

PXIe-5831/5832 Frequency and Bandwidth Selection

PXIe-5841 Frequency and Bandwidth Selection
# Triggers

# Ref

# IQ Analog Edge

# **NIRFSA\_ATTR\_IQ\_ANALOG\_EDGE\_REF\_TRIGGER\_SOURCE**

|**Data<br>type**|**Access**|**High Level Functions**|
| :- | :- | :- |
|ViString|R/W|None|
## **Description**
Specifies the channel from which the device monitors the trigger. Use a value of "I" to monitor the I channel. Use a value of "Q" to monitor the Q channel. Use a value of "I,Q" to monitor both I and Q channels. This attribute affects the device operation only when the [NIRFSA_ATTR_REF_TRIGGER_TYPE](#chmtopic256) attribute is set to NIRFSA\_VAL\_IQ\_ANALOG\_EDGE.

**Valid Values:** "I", "Q", "I,Q", "Q,I" 

**Default Value:** "I" 

**Supported Devices:** PXIe-5644/5645
# **NIRFSA\_ATTR\_IQ\_ANALOG\_EDGE\_REF\_TRIGGER\_HYSTERESIS**

|**Data<br>type**|**Access**|**High Level Functions**|
| :- | :- | :- |
|ViReal64|R/W|None|
## **Description**
Specifies the size of the hysteresis window on either side of the trigger level. The device triggers when the signal passes through the threshold you specify with the [NIRFSA_ATTR_IQ_ANALOG_EDGE_REF_TRIGGER_LEVEL](#chmtopic378) attribute, has the slope you specify with the [NIRFSA_ATTR_IQ_ANALOG_EDGE_REF_TRIGGER_SLOPE](#chmtopic377) attribute, and passes through the hysteresis window that you specify with this attribute. This attribute affects the device operation only when the [NIRFSA_ATTR_REF_TRIGGER_TYPE](#chmtopic256) attribute is set to NIRFSA\_VAL\_IQ\_ANALOG\_EDGE.

**Valid Values:** 0 to (Voltage Range/2 + Trigger Level) for Rising Slope. 0 to (Voltage Range/2 – Trigger Level) for Falling Slope. These values limit the hysteresis to the entire voltage range that is below the trigger level for Rising Slope or that is above the trigger level for Falling Slope.

**Default Value:** The default is calculated by the driver as (Range x 0.025).

**Supported Devices:** PXIe-5644/5645R
# **NIRFSA\_ATTR\_IQ\_ANALOG\_EDGE\_REF\_TRIGGER\_SLOPE**

|**Data<br>type**|**Access**|**High Level Functions**|
| :- | :- | :- |
|ViInt32|R/W|None|
## **Description**
Specifies whether the device asserts the trigger when the voltage level is rising or falling. When you set the [NIRFSA_ATTR_REF_TRIGGER_TYPE](#chmtopic256) attribute to NIRFSA\_VAL\_IQ\_ANALOG\_EDGE, the device asserts the trigger when the signal level exceeds the specified level with the slope you specify. This attribute affects the device operation only when the [NIRFSA_ATTR_REF_TRIGGER_TYPE](#chmtopic256) attribute is set to NIRFSA\_VAL\_IQ\_ANALOG\_EDGE.

**Defined Values:**

|NIRFSA\_VAL\_RISING\_SLOPE (1000)|The trigger asserts when the signal power is rising.|
| :- | :- |
|NIRFSA\_VAL\_FALLING\_SLOPE (1001)|The trigger asserts when the signal power is falling.|
**Default Value**: NIRFSA\_VAL\_RISING\_SLOPE

**Supported Devices:** PXIe-5644/5645
# **NIRFSA\_ATTR\_IQ\_ANALOG\_EDGE\_REF\_TRIGGER\_LEVEL**

|**Data<br>type**|**Access**|**High Level Functions**|
| :- | :- | :- |
|ViReal64|R/W|None|
## **Description**
Specifies the analog level, in volts, at which the device triggers. The device asserts the trigger when the signal exceeds the level specified by the value of this attribute, taking into consideration the specified slope. This attribute affects the device operation only when the [NIRFSA_ATTR_REF_TRIGGER_TYPE](#chmtopic256) attribute is set to NIRFSA\_VAL\_IQ\_ANALOG\_EDGE.

**Default Value:** 0 V

**Supported Devices:** PXIe-5644/5645
# Synchronization

# **NIRFSA\_ATTR\_SYNC\_START\_TRIGGER\_MASTER**

|**Data<br>type**|**Access**|**High Level Functions**|
| :- | :- | :- |
|ViBoolean|R/W|None|
## **Description**
Specifies whether the device is the master for synchronizing the shared Start Trigger between multiple devices. The master device distributes the synchronized Start Trigger to all devices in the system through the Start Trigger distribution line.

When synchronizing the Start Trigger, one device must always be designated as the master. When the device is configured as a master, it actively drives the Start Trigger distribution line. When the device is configured as a slave, set the [NIRFSA_ATTR_START_TRIGGER_TYPE](#chmtopic251) attribute to NIRFSA\_VAL\_DIGITAL\_EDGE, and the [NIRFSA_ATTR_DIGITAL_EDGE_START_TRIGGER_SOURCE](#chmtopic252) attribute to NIRFSA\_VAL\_SYNC\_START\_TRIGGER\_STR.

Refer to the *Synchronization Using NI-RFSA and NI-RFSG* topic appropriate to your device in the *NI RF Vector Signal Analyzers Help* for more information about device synchronization for vector signal transceivers.

**Defined Values:**

|VI\_TRUE|The device is the master device for synchronizing the Start Trigger.|
| :- | :- |
|VI\_FALSE|The device is not the master device for synchronizing the Start Trigger.|
**Default Value**: VI\_FALSE

**Supported Devices:** PXIe-5644/5645/5646
# **NIRFSA\_ATTR\_SYNC\_START\_TRIGGER\_DIST\_LINE**

|**Data<br>type**|**Access**|**High Level Functions**|
| :- | :- | :- |
|ViString|R/W|None|
## **Description**
Specifies which external trigger line distributes the synchronized Start Trigger signal. When synchronizing the Start Trigger, configure all devices to use the same Start Trigger distribution line.

Refer to the *Synchronization Using NI-RFSA and NI-RFSG* topic appropriate to your device in the *NI RF Vector Signal Analyzers Help* for more information about device synchronization for vector signal transceivers.

**Valid Values:** PXI\_Trig0, PXI\_Trig1, PXI\_Trig2, PXI\_Trig3, PXI\_Trig4, PXI\_Trig5, PXI\_Trig6, PXI\_Trig7, PFI0 

**Default Value**: "" (empty string) 

**Supported Devices**: PXIe-5644/5645/5646
# **NIRFSA\_ATTR\_SYNC\_REF\_TRIGGER\_MASTER**

|**Data<br>type**|**Access**|**High Level Functions**|
| :- | :- | :- |
|ViBoolen|R/W|None|
## **Description**
Specifies whether the device is the master for synchronizing the shared Reference Trigger between multiple devices. The master device distributes the synchronized Reference Trigger to all devices in the system through the Reference Trigger distribution line.

When synchronizing the Reference Trigger, one device must always be designated as the master. When the device is configured as a master, it actively drives the Reference Trigger distribution line. When the device is configured as a slave, set the [NIRFSA_ATTR_REF_TRIGGER_TYPE](#chmtopic256) attribute to NIRFSA\_VAL\_DIGITAL\_EDGE, and the [NIRFSA_ATTR_DIGITAL_EDGE_REF_TRIGGER_SOURCE](#chmtopic259) attribute to NIRFSA\_VAL\_SYNC\_REF\_TRIGGER\_STR.

Refer to the *Synchronization Using NI-RFSA and NI-RFSG* topic appropriate to your device in the *NI RF Vector Signal Analyzers Help* for more information about device synchronization for vector signal transceivers.

**Defined Values:**

|VI\_TRUE|The device is the master device for synchronizing the Ref Trigger.|
| :- | :- |
|VI\_FALSE|The device is not the master device for synchronizing the Ref Trigger.|
**Default Value**: VI\_FALSE

**Supported Devices:** PXIe-5644/5645/5646
# **NIRFSA\_ATTR\_SYNC\_REF\_TRIGGER\_DIST\_LINE**

|**Data<br>type**|**Access**|**High Level Functions**|
| :- | :- | :- |
|ViString|R/W|None|
## **Description**
Specifies which external trigger line distributes the synchronized Reference Trigger signal. When synchronizing the Reference Trigger, configure all devices to use the same Reference Trigger distribution line.

Refer to the *Synchronization Using NI-RFSA and NI-RFSG* topic appropriate to your device in the *NI RF Vector Signal Analyzers Help* for more information about device synchronization for vector signal transceivers.

**Valid Values:** PXI\_Trig0, PXI\_Trig1, PXI\_Trig2, PXI\_Trig3, PXI\_Trig4, PXI\_Trig5, PXI\_Trig6, PXI\_Trig7, PFI0 

**Default Value**: "" (empty string) 

**Supported Devices:** PXIe-5644/5645/5646
# **NIRFSA\_ATTR\_SYNC\_ADVANCE\_TRIGGER\_MASTER**

|**Data<br>type**|**Access**|**High Level Functions**|
| :- | :- | :- |
|ViBoolean|R/W|None|
## **Description**
Specifies whether the device is the master for synchronizing the shared Advance Trigger between multiple devices. The master device distributes the synchronized Advance Trigger to all devices in the system through the Advance Trigger distribution line.

When synchronizing the Advance Trigger, one device must always be designated as the master. When the device is configured as a master, it actively drives the Advance Trigger distribution line. When the device is configured as a slave, set the [NIRFSA_ATTR_ADVANCE_TRIGGER_TYPE](#chmtopic270) attribute to NIRFSA\_VAL\_DIGITAL\_EDGE, and the [NIRFSA_ATTR_DIGITAL_EDGE_ADVANCE_TRIGGER_SOURCE](#chmtopic271) attribute to NIRFSA\_VAL\_SYNC\_ADVANCE\_TRIGGER\_STR.

Refer to the *Synchronization Using NI-RFSA and NI-RFSG* topic appropriate to your device in the *NI RF Vector Signal Analyzers Help* for more information about device synchronization for vector signal transceivers.

**Defined Values:**

|VI\_TRUE|The device is the master device for synchronizing the Advance Trigger.|
| :- | :- |
|VI\_FALSE|The device is not the master device for synchronizing the Advance Trigger.|
**Default Value**: VI\_FALSE

**Supported Devices:** PXIe-5644/5645/5646
# **NIRFSA\_ATTR\_SYNC\_ADVANCE\_TRIGGER\_DIST\_LINE**

|**Data<br>type**|**Access**|**High Level Functions**|
| :- | :- | :- |
|ViString|R/W|None|
## **Description**
Specifies which external trigger line distributes the synchronized Advance Trigger signal. When synchronizing the Advance Trigger, configure all devices to use the same Advance Trigger distribution line.

Refer to the *Synchronization Using NI-RFSA and NI-RFSG* topic appropriate to your device in the *NI RF Vector Signal Analyzers Help* for more information about device synchronization for vector signal transceivers.

**Valid Values:** PXI\_Trig0, PXI\_Trig1, PXI\_Trig2, PXI\_Trig3, PXI\_Trig4, PXI\_Trig5, PXI\_Trig6, PXI\_Trig7, PFI0

**Default Value**: "" (empty string)

**Supported Devices:** PXIe-5644/5645/5646
# **NIRFSA\_ATTR\_SYNC\_SAMPLE\_CLOCK\_MASTER**

|**Data<br>type**|**Access**|**Coercion**|**High Level Functions**|
| :- | :- | :- | :- |
|ViBoolean|R/W|None|None|
## **Description**
Specifies whether the device is the master device for synchronizing the Sample Clock between multiple devices. The master device distributes the Sample Clock sync signal to all devices in the system through the Sample Clock sync distribution line.

When synchronizing the Sample Clock, one device must always be designated as the master. The master device actively drives the Sample Clock sync distribution line.

Refer to Synchronization Using NI-RFSA and NI-RFSG for more information about PXIe-5646 device synchronization.

**Defined Values:**

|VI\_TRUE|The device is the master device for synchronizing the Sample Clock.|
| :- | :- |
|VI\_FALSE|The device is not the master for synchronizing the Sample Clock.|
**Default Value:** VI\_FALSE

**Supported Devices:** PXIe-5646
# **NIRFSA\_ATTR\_SYNC\_SAMPLE\_CLOCK\_DIST\_LINE**

|**Data<br>type**|**Access**|**Coercion**|**High Level Functions**|
| :- | :- | :- | :- |
|ViString|R/W|None|None|
## **Description**
Specifies which external trigger line distributes the Sample Clock sync signal. When synchronizing the Sample Clock, configure all devices to use the same Sample Clock distribution line.

Refer to Synchronization Using NI-RFSA and NI-RFSG for more information about PXIe-5646 device synchronization.

**Valid Values:** PXI\_Trig0, PXI\_Trig1, PXI\_Trig2, PXI\_Trig3, PXI\_Trig4, PXI\_Trig5, PXI\_Trig6, PXI\_Trig7, PFI0

**Default Value:** "" (empty string)

**Supported Devices:** PXIe-5646
# **NIRFSA\_ATTR\_SYNC\_REF\_TRIGGER\_DELAY\_ENABLED**

|**Data<br>type**|**Access**|**High Level Functions**|
| :- | :- | :- |
|ViInt32|R/W|None|
## **Description**
Specifies whether the Reference Trigger is delayed with the data. Set this attribute to NIRFSA\_VAL\_DISABLED when the [NIRFSA_ATTR_REF_TRIGGER_TYPE](#chmtopic256) attribute is set to NIRFSA\_VAL\_IQ\_POWER\_EDGE or NIRFSA\_VAL\_IQ\_ANALOG\_EDGE.

Refer to the *Synchronization Using NI-RFSA and NI-RFSG* topic appropriate to your device in the *NI RF Vector Signal Analyzers Help* for more information about device synchronization for vector signal transceivers.

**Defined Values:**

|NIRFSA\_VAL\_DISABLED (1900)|The attribute is disabled.|
| :- | :- |
|NIRFSA\_VAL\_ENABLED (1901)|The attribute is enabled.|
**Default Value**: NIRFSA\_VAL\_DISABLED

**Supported Devices:** PXIe-5644/5645/5646
# IQ In Port

# **NIRFSA\_ATTR\_IQ\_IN\_PORT\_CARRIER\_FREQUENCY**

|**Data<br>type**|**Access**|**High Level Functions**|
| :- | :- | :- |
|ViReal64|R/W|None|
## **Description**
Configures the frequency of the signal. The onboard signal processing (OSP) frequency shifts the signal at this frequency to baseband prior to acquiring it.

|![Note](Aspose.Words.b68c45c1-2828-4bd2-98fb-cbcc2a3c1c10.001.png)|**Note**  For the PXIe-5645, this attribute is ignored if you are using the RF ports.|
| :- | :- |
**Valid Values**: 

**PXIe-5645**: -60 MHz to +60 MHz

**PXIe-5820**: -500 MHz to +500 MHz

**Default Value**: 0 

**Supported Devices**: PXIe-5645, PXIe-5820
# **NIRFSA\_ATTR\_IQ\_IN\_PORT\_VERTICAL\_RANGE**

|**Data<br>type**|**Access**|**High Level Functions**|
| :- | :- | :- |
|ViReal64|R/W|None|
## **Description**
Specifies the voltage range for the I/Q terminals.

To use this attribute, you must use the channelName parameter of the niRFSA_SetAttributeViReal64 function to specify the name of the channel you are configuring. For the PXIe-5645, you can configure the I and Q channels by using I or Q as the channel string, or set the channel string to "" (empty string) to configure both channels. For the PXIe-5820, the only valid value for the channel string is "" (empty string).

The voltage range in differential terminal configuration is configurable from 2 Vpk-pk to 0.032 Vpk-pk in 1 dB steps. In single-ended terminal configuration, valid ranges are half those for differential. Values are always coerced up to the next valid range.

|![Note](Aspose.Words.b68c45c1-2828-4bd2-98fb-cbcc2a3c1c10.001.png)|**Note**  For the PXIe-5645, this attribute is ignored if you are using the RF ports.|
| :- | :- |
**Valid Values:**

**PXIe-5645**: 0 Vpk-pk to 2 Vpk-pk for differential terminal configuration, 0 Vpk-pk to 1 Vpk-pk for single-ended terminal configuration.

**PXIe-5820**: 0 Vpk-pk to 4 Vpk-pk for differential terminal configuration.

**Default Value**: 2 Vpk-pk

**Supported Devices:** PXIe-5645, PXIe-5820
# **NIRFSA\_ATTR\_IQ\_IN\_PORT\_TERMINAL\_CONFIGURATION**

|**Data<br>type**|**Access**|**High Level Functions**|
| :- | :- | :- |
|ViInt32|R/W|None|
## **Description**
Configures the terminal configuration of the I/Q port. 

To use this attribute, you must use the channelName parameter of the niRFSA_SetAttributeViInt32 function to specify the name of the channel you are configuring. For the PXIe-5645, you can configure the I and Q channels by using I or Q as the channel string, or set the channel string to "" (empty string) to configure both channels. For the PXIe-5820, the only valid value for the channel string is "" (empty string).

|![Note](Aspose.Words.b68c45c1-2828-4bd2-98fb-cbcc2a3c1c10.001.png)|**Note**  For the PXIe-5645, this attribute is ignored if you are using the RF ports.|
| :- | :- |
**PXIe-5820**—The only valid value for this attribute is NIRFSA\_VAL\_DIFFERENTIAL.

**Defined Values:**

|NIRFSA\_VAL\_DIFFERENTIAL (2100)|Sets the terminal configuration to differential.|
| :- | :- |
|NIRFSA\_VAL\_SINGLE\_ENDED (2101)|Sets the terminal configuration to single-ended.|
**Default Value**: NIRFSA\_VAL\_DIFFERENTIAL

**Supported Devices:** PXIe-5645, PXIe-5820
# **NIRFSA\_ATTR\_COMMON\_MODE**

|**Data<br>type**|**Access**|**High Level Functions**|
| :- | :- | :- |
|ViReal64|R/W|None|
## **Description**
Specifies the common-mode level presented at each differential input terminal. Common-mode level shifts both positive and negative terminals in the same direction. This must match the common-mode level of the device under test (DUT).

**Units**: volts

**Default Value**: 0 V

**Supported Devices**: PXIe-5820
# **NIRFSA\_ATTR\_IQ\_IN\_PORT\_TEMPERATURE**

|**Data<br>type**|**Access**|**High Level Functions**|
| :- | :- | :- |
|ViReal64|RO|None|
## **Description**
Returns the temperature of the I/Q IN circuitry on the device.

**Units:** degrees C

**Supported Devices:** PXIe-5645, PXIe-5820
# Device Characteristics

# **NIRFSA\_ATTR\_FPGA\_BITFILE\_PATH**

|**Data<br>type**|**Access**|**Coercion**|**High Level Functions**|
| :- | :- | :- | :- |
|ViString|RO|None|None|
## **Description**
Returns a string containing the path to the location of the current NI-RFSA instrument driver FPGA extensions bitfile, a .lvbitx file, that is programmed on the device. You can specify the bitfile location using the Driver Setup string in the **optionString** parameter of the [niRFSA_InitWithOptions](#chmtopic4) function.

NI-RFSA instrument driver FPGA extensions enable you to use pre-compiled FPGA bitfiles to customize the behavior of the device FPGA while maintaining the functionality of the NI-RFSA instrument driver.

Refer to NI-RFSA Instrument Driver FPGA Extensions for more information about using NI-RFSA instrument driver FPGA extensions for NI devices.

**Supported Devices:** PXIe-5644/5645/5646, PXIe-5668, PXIe-5820/5830/5831/5832/5840/5841
# Noise Source Power Enabled

# **NIRFSA\_ATTR\_MAX\_DEVICE\_INSTANTANEOUS\_BANDWIDTH**
## **Specific Attribute** 

|**Data<br>type**|**Access**|**High Level Functions**|
| :- | :- | :- |
|ViReal64|R|N/A|
## **Description**
Returns the maximum instantaneous bandwidth of the device.

**Default Value**: N/A

**Supported Devices**: PXI-5600, PXIe-5601/5603/5605/5606 (external digitizer mode), PXIe-5644/5645/5646, PXI-5661, PXIe-5663/5663E/5665/5667/5668, PXIe-5693/5694, PXIe-5820/5830/5831/5832/5840/5841
# **NIRFSA\_ATTR\_MAX\_IQ\_RATE**
## **Specific Attribute** 

|**Data<br>type**|**Access**|**High Level Functions**|
| :- | :- | :- |
|ViReal64|R|N/A|
## **Description**
Returns the maximum I/Q rate.

**Default Value**: N/A

**Supported Devices**: PXIe-5644/5645/5646, PXI-5661, PXIe-5663/5663E/5665/5667/5668, PXIe-5820/5830/5831/5832/5840/5841
# NI 5606

# **NIRFSA\_ATTR\_NOISE\_SOURCE\_POWER\_ENABLED**
## **Specific Attribute**

|**Data<br>type**|**Access**|**High Level Functions**|
| :- | :- | :- |
|ViReal64|R/W|None|
## **Description**
Enables the 28 V DC source on the device front panel.

**PXIe-5668 with PXIe-5698**—When this attribute is set to NIRFSA\_VAL\_ENABLED, the PXIe-5698 noise source is used instead of the PXIe-5668 noise source. 

**Units**: dB

**Default Value**: NIRFSA\_VAL\_DISABLED 

**Supported Devices**: PXIe-5606, PXIe-5668, PXIe-5698

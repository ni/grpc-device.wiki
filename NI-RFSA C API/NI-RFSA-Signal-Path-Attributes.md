# Signal Path Attributes
  - [**NIRFSA\_ATTR\_DIGITAL\_IF\_EQUALIZATION\_ENABLED**](#NIRFSA_ATTR_DIGITAL_IF_EQUALIZATION_ENABLED)
  - [**NIRFSA\_ATTR\_LO\_FREQUENCY**](#NIRFSA_ATTR_LO_FREQUENCY)
  - [**NIRFSA\_ATTR\_LO\_SOURCE**](#NIRFSA_ATTR_LO_SOURCE)
  - [**NIRFSA\_ATTR\_LO\_EXPORT\_ENABLED**](#NIRFSA_ATTR_LO_EXPORT_ENABLED)
  - [**NIRFSA\_ATTR\_LO2\_EXPORT\_ENABLED**](#NIRFSA_ATTR_LO2_EXPORT_ENABLED)
  - [**NIRFSA\_ATTR\_RF\_OUT\_LO\_EXPORT\_ENABLED**](#NIRFSA_ATTR_RF_OUT_LO_EXPORT_ENABLED)
  - [**NIRFSA\_ATTR\_LO\_OUT\_EXPORT\_CONFIGURE\_FROM\_RFSG**](#NIRFSA_ATTR_LO_OUT_EXPORT_CONFIGURE_FROM_RFSG)
  - [**NIRFSA\_ATTR\_ENABLE\_FRACTIONAL\_RESAMPLING**](#NIRFSA_ATTR_ENABLE_FRACTIONAL_RESAMPLING)
  - [**NIRFSA\_ATTR\_DIGITIZER\_DITHER\_ENABLED**](#NIRFSA_ATTR_DIGITIZER_DITHER_ENABLED)
  - [**NIRFSA\_ATTR\_IF\_FILTER\_BANDWIDTH**](#NIRFSA_ATTR_IF_FILTER_BANDWIDTH)
  - [**Advanced**](#advanced)
    - [**NIRFSA\_ATTR\_DOWNCONVERTER\_LOOP\_BANDWIDTH**](#NIRFSA_ATTR_DOWNCONVERTER_LOOP_BANDWIDTH)
    - [**NIRFSA\_ATTR\_INPUT\_ISOLATION\_ENABLED**](#NIRFSA_ATTR_INPUT_ISOLATION_ENABLED)
    - [**NIRFSA\_ATTR\_LO\_INJECTION\_SIDE**](#NIRFSA_ATTR_LO_INJECTION_SIDE)
    - [**NIRFSA\_ATTR\_FREQUENCY\_SETTLING\_UNITS**](#NIRFSA_ATTR_FREQUENCY_SETTLING_UNITS)
    - [**NIRFSA\_ATTR\_FREQUENCY\_SETTLING**](#NIRFSA_ATTR_FREQUENCY_SETTLING)
    - [**NIRFSA\_ATTR\_LO\_YIG\_MAIN\_COIL\_DRIVE**](#NIRFSA_ATTR_LO_YIG_MAIN_COIL_DRIVE)
    - [**NIRFSA\_ATTR\_DOWNCONVERTER\_PRESELECTOR\_ENABLED**](#NIRFSA_ATTR_DOWNCONVERTER_PRESELECTOR_ENABLED)
    - [**NIRFSA\_ATTR\_NOTCH\_FILTER\_ENABLED**](#NIRFSA_ATTR_NOTCH_FILTER_ENABLED)
    - [**NIRFSA\_ATTR\_RF\_PRESELECTOR\_FILTER**](#NIRFSA_ATTR_RF_PRESELECTOR_FILTER)
    - [**NIRFSA\_ATTR\_LOW\_FREQUENCY\_BYPASS\_ENABLED**](#NIRFSA_ATTR_LOW_FREQUENCY_BYPASS_ENABLED)
    - [**NIRFSA\_ATTR\_IF\_CONDITIONING\_DOWN\_CONVERSION\_ENABLED**](#NIRFSA_ATTR_IF_CONDITIONING_DOWN_CONVERSION_ENABLED)
    - [**NIRFSA\_ATTR\_RF\_HIGH\_PASS\_FILTERING**](#NIRFSA_ATTR_RF_HIGH_PASS_FILTERING)
    - [**NIRFSA\_ATTR\_SELECTED\_PORTS**](#NIRFSA_ATTR_SELECTED_PORTS)
    - [**NIRFSA\_ATTR\_AVAILABLE\_PORTS**](#NIRFSA_ATTR_AVAILABLE_PORTS)
    - [**NI 5663**](#ni-5663)
      - [**NIRFSA\_ATTR\_IF\_FILTER**](#NIRFSA_ATTR_IF_FILTER)
      - [**NIRFSA\_ATTR\_RF\_ATTENUATION\_TABLE**](#NIRFSA_ATTR_RF_ATTENUATION_TABLE)
      - [**NIRFSA\_ATTR\_RF\_ATTENUATION\_INDEX**](#NIRFSA_ATTR_RF_ATTENUATION_INDEX)
      - [**NIRFSA\_ATTR\_IF\_ATTENUATION**](#NIRFSA_ATTR_IF_ATTENUATION)
      - [**NIRFSA\_ATTR\_IF1\_ATTEN\_VALUE**](#NIRFSA_ATTR_IF1_ATTEN_VALUE)
      - [**NIRFSA\_ATTR\_IF2\_ATTEN\_VALUE**](#NIRFSA_ATTR_IF2_ATTEN_VALUE)
    - [**NI 5694**](#ni-5694)
      - [**NIRFSA\_ATTR\_SIGNAL\_CONDITIONING\_ENABLED**](#NIRFSA_ATTR_SIGNAL_CONDITIONING_ENABLED)
# **NIRFSA\_ATTR\_DIGITAL\_IF\_EQUALIZATION\_ENABLED**
## **Specific Attribute** 

|**Data<br>type**|**Access**|**High Level Functions**|
| :- | :- | :- |
|ViBoolean|R/W|None|
## **Description**
Enables use of the digital equalization filter for the RF downconverter.

**PXIe-5820/5830/5831/5832/5840/5841**—The only valid value for this attribute is VI\_TRUE. 

|![Note](Aspose.Words.b68c45c1-2828-4bd2-98fb-cbcc2a3c1c10.001.png)|**Note**  For PXIe-5665/5667 devices, digital IF equalization is supported only with a 150 MHz clock. You cannot set this attribute to VI\_TRUE if the [NIRFSA_ATTR_DIGITIZER_SAMPLE_CLOCK_TIMEBASE_SOURCE](#chmtopic247) attribute is set to NIRFSA\_VAL\_LO\_REF\_CLK\_STR.|
| :- | :- |


|![Note](Aspose.Words.b68c45c1-2828-4bd2-98fb-cbcc2a3c1c10.001.png)|**Note**  For the PXIe-5665 (14 GHz)/5667 (7 GHz)/5668, the preselector is not part of the IF filter path, so NI-RFSA does not equalize the preselector distortions. |
| :- | :- |
**Defined Values:**


|VI\_TRUE|Enables digital IF equalization on the RF downconverter.|
| :- | :- |
|VI\_FALSE|Disables digital IF equalization on the RF downconverter.|
**Default Value**: VI\_TRUE, if the device configuration is supported. 

**Supported Devices**: PXI-5661, PXIe-5663/5663E/5665/5667/5668, PXIe-5820/5830/5831/5832/5840/5841 
# **NIRFSA\_ATTR\_LO\_FREQUENCY**
## **Specific Attribute** 

|**Data<br>type**|**Access**|**High Level Functions**|
| :- | :- | :- |
|ViReal64|R/W|None|
## **Description**
Specifies the LO signal frequency for the configured center frequency.

If you are using the NI RF vector signal analyzer with an external LO, use this attribute to specify the LO frequency that the external LO source passes into the LO IN or LO1 IN connector on the RF downconverter front panel. If you are using an external LO, reading the value of this attribute after configuring the rest of the parameters returns the LO frequency needed by the device.

Set this attribute to the actual LO frequency because NI-RFSA corrects for any difference between expected and actual LO frequencies.

To use this attribute for the PXIe-5830/5831/5832, you must use the channelName parameter of the niRFSA_SetAttributeViReal64 function to specify the name of the channel you are configuring. You can configure the LO1 and LO2 channels by using lo1 or lo2 as the channel string, or set the channel string to lo1,lo2 to configure both channels. For all other devices, the the only valid value for the channel string is "" (empty string).

**Default Values**: 

**PXIe-5694**: 215 MHz

**All other devices**: 0 

**Supported Devices**: PXIe-5601/5603/5605/5606 (external digitizer mode), PXIe-5644/5645/5646, PXIe-5663/5663E/5665/5667/5668, PXIe-5694, PXIe-5830/5831/5832/5840/5841

**Related Topics**

PXIe-5830 Frequency and Bandwidth Configuration

PXIe-5831/5832 Frequency and Bandwidth Configuration

PXIe-5841 Frequency and Bandwidth Configuration
# **NIRFSA\_ATTR\_LO\_SOURCE**
## **Specific Attribute**

|**Data<br>type**|**Access**|**High Level Functions**|
| :- | :- | :- |
|Vistring|R/W|None|
## **Description**
Specifies the LO signal source used to downconvert the RF input signal. If no signal downconversion is required, this attribute is ignored. If this attribute is set to "" (empty string), NI-RFSA uses the internal LO source.

To use this attribute for the PXIe-5830/5831/5832, you must use the channelName parameter of the niRFSA_SetAttributeViString function to specify the name of the channel you are configuring. You can configure the LO1 and LO2 channels by using lo1 or lo2 as the channel string, or set the channel string to lo1,lo2 to configure both channels. For all other devices, the the only valid value for the channel string is "" (empty string).

|![Note](Aspose.Words.b68c45c1-2828-4bd2-98fb-cbcc2a3c1c10.001.png)|**Note** For the PXIe-5841 with PXIe-5655, RF list mode is not supported when this attribute is set to NIRFSA\_VAL\_LO\_SOURCE\_SG\_SA\_SHARED\_STR.|
| :- | :- |
**Defined Values:**

|NIRFSA\_VAL\_NONE\_STR|Specifies that no LO source is required to downconvert the RF input signal.|
| :- | :- |
|NIRFSA\_VAL\_LO\_IN\_STR ("LO\_In")|Specifies that the LO source used to downconvert the RF input signal is connected to the LO IN connector on the front panel.|
|NIRFSA\_VAL\_ONBOARD\_STR ("Onboard")|Specifies that the onboard synthesizer is used to generate the LO signal that downconverts the RF input signal.<br><br>**PXIe-5831/5832**—This configuration uses the onboard LO of the PXIe-3622, using the LO2 stage.<br><br>**PXIe-5831/5832 with PXIe-5653**—This configuration uses the onboard LO of the PXIe-5653 when associated with the PXIe-3622.<br><br>**PXIe-5841 with PXIe-5655**—This configuration uses the onboard LO of the PXIe-5655.|
|NIRFSA\_VAL\_LO\_SOURCE\_SECONDARY\_STR ("Secondary")|Uses the PXIe-5831/5840 internal LO as the LO source. This value is valid on only the PXIe-5831 with PXIe-5653 (LO1 stage only) or PXIe-5832 with PCIe-5653 (LO1 stage only).|
|NIRFSA\_VAL\_LO\_SOURCE\_SG\_SA\_SHARED\_STR ("SG\_SA\_Shared")|Uses the same internal LO during NI-RFSA and NI-RFSG sessions. NI-RFSA selects an internal synthesizer and the synthesizer signal is switched to both the RF Out and RF In mixers. This value is valid on only the PXIe-5830/5831/5832/5841 with PXIe-5655.|
**Default Value**: NIRFSA\_VAL\_ONBOARD\_STR ("Onboard")

**Supported Devices**: PXIe-5644/5645/5646, PXIe-5694, PXIe-5830/5831/5832/5840/5841

**Related Topics**

PXIe-5830 LO Sharing Using NI-RFSA and NI-RFSG

PXIe-5831/5832 LO Sharing Using NI-RFSA and NI-RFSG
# **NIRFSA\_ATTR\_LO\_EXPORT\_ENABLED**
## **Specific Attribute** 

|**Data<br>type**|**Access**|**High Level Functions**|
| :- | :- | :- |
|ViBoolean|R/W|None|
## **Description**
Specifies whether to enable the LO OUT terminals on the installed devices.

**PXIe-5601**—The only valid value for this attribute is VI\_TRUE.

**PXIe-5603/5605/5606**—If you want to daisy-chain multiple devices together using the same LO source, set this attribute to TRUE to export the LO input signals on the LO1 IN, LO2 IN, and LO3 IN terminals to LO1 OUT, LO2 OUT, and LO3 OUT, respectively.

**PXIe-5694**—You can enable this attribute only if you set the [NIRFSA_ATTR_LO_SOURCE](#chmtopic177) attribute to NIRFSA\_VAL\_LO\_IN\_STR, or if you set the NIRFSA\_ATTR\_LO\_SOURCE attribute to NIRFSA\_VAL\_ONBOARD\_STR and the [NIRFSA_ATTR_IF_CONDITIONING_DOWN_CONVERSION_ENABLED](#chmtopic195) attribute to NIRFSA\_VAL\_ENABLED.

**PXIe-5830/5831**—To use this attribute for the PXIe-5830/5831/5832, you must use the channelName parameter of the niRFSA_SetAttributeViBoolean function to specify the name of the channel you are configuring. You can configure the LO1 and LO2 channels by using lo1 or lo2 as the channel string, or set the channel string to lo1,lo2 to configure both channels. For all other devices, the only valid value for the channel string is "" (empty string).

|![Note](Aspose.Words.b68c45c1-2828-4bd2-98fb-cbcc2a3c1c10.001.png)|**Note**  If you are sharing an LO for the PXIe-5830/5831/5832 between an NI-RFSA and NI-RFSG session, ensure both sessions use the same shared setting. |
| :- | :- |
**Defined Values:** 

|VI\_TRUE|Enables the LO OUT terminals. |
| :- | :- |
|VI\_FALSE|Disables the LO OUT terminals.|
**Default Values**:

**PXIe-5601, PXIe-5663/5663E**—VI\_TRUE

**PXIe-5603/5605/5606, PXIe-5644/5645/5646, PXIe-5665/5667/5668, PXIe-5694, PXIe-5830/5831/5832/5840/5841**—VI\_FALSE

**Supported Devices**: PXIe-5601/5603/5605 (external digitizer mode), PXIe-5644/5645/5646, PXIe-5663/5663E/5665/5667, PXIe-5694, PXIe-5830/5831/5832/5840/5841
# **NIRFSA\_ATTR\_LO2\_EXPORT\_ENABLED**

|**Data<br>type**|**Access**|**Coercion**|**High Level Functions**|
| :- | :- | :- | :- |
|ViBoolean|R/W|None|None|
## **Description**
Specifies whether to enable the LO2 OUT terminal on the installed devices.

Set this attribute to TRUE to export the 4 GHz LO signal from the device LO2 IN terminal to the LO2 OUT terminal.

You can also export the LO2 signal by setting the [NIRFSA_ATTR_LO_EXPORT_ENABLED](#chmtopic178) attribute and the [NIRFSA_ATTR_DIGITIZER_SAMPLE_CLOCK_TIMEBASE_SOURCE](#chmtopic247) attribute.

**Defined Values:**

|VI\_TRUE|Enables the LO2 OUT terminal.|
| :- | :- |
|VI\_FALSE|Disables the LO2 OUT terminal.|
**Default Value:** VI\_FALSE

**Supported Devices:** PXIe-5603/5605/5606 (external digitizer mode), PXIe-5665/5668
# **NIRFSA\_ATTR\_RF\_OUT\_LO\_EXPORT\_ENABLED**
## **Specific Attribute** 

|**Data<br>type**|**Access**|**High Level Functions**|
| :- | :- | :- |
|ViInt32|R/W|None|
## **Description**
Specifies whether to enable the RF OUT LO OUT terminal on the PXIe-5840/5841.

When this attribute is enabled, if the [NIRFSA_ATTR_LO_SOURCE](#chmtopic177) attribute is set to NIRFSA\_VAL\_LO\_IN\_STR and you do not set the [NIRFSA_ATTR_LO_FREQUENCY](#chmtopic176) or [NIRFSA_ATTR_DOWNCONVERTER_CENTER_FREQUENCY](#chmtopic240) attributes, NI-RFSA rounds the LO frequency to approximately an LO step size as if the source was NIRFSA\_VAL\_ONBOARD\_STR. This ensures that when you configure NI-RFSA and NI-RFSG with compatible settings that result in the same LO frequency, the rounding also is compatible.

**Defined Values:**


|NIRFSA\_VAL\_DISABLED (1900)|The LO signal is not exported from the RF OUT LO OUT terminal.|
| :- | :- |
|NIRFSA\_VAL\_ENABLED (1901)|The LO signal is exported from the RF OUT LO OUT terminal.|
|NIRFSA\_VAL\_UNSPECIFIED (1902)|The LO signal may or may not be exported to the RF OUT LO OUT terminal, because NI-RFSG may be controlling it.|
**Default Value:** NIRFSA\_VAL\_UNSPECIFIED

**Supported Devices**: PXIe-5840/5841
# **NIRFSA\_ATTR\_LO\_OUT\_EXPORT\_CONFIGURE\_FROM\_RFSG**
## **Specific Attribute** 

|**Data<br>type**|**Access**|**High Level Functions**|
| :- | :- | :- |
|ViInt32|R/W|None|
## **Description**
Specifies whether to allow NI-RFSG to control the NI-RFSA LO out export.

Set this attribute to NIRFSA\_VAL\_ENABLED to allow NI-RFSG to control the LO out export. Use the NIRFSG\_ATTR\_RF\_IN\_LO\_EXPORT\_ENABLED attribute to control the NI-RFSA LO out export from NI-RFSG.

**Defined Values:**


|NIRFSA\_VAL\_DISABLED (1900)|Does not allow NI-RFSG to control the NI-RFSA local oscillator export.|
| :- | :- |
|NIRFSA\_VAL\_ENABLED (1901)|Enables NI-RFSG to control the NI-RFSA local oscillator export.|
**Default Value:** NIRFSA\_VAL\_DISABLED

**Supported Devices**: PXIe-5840/5841
# **NIRFSA\_ATTR\_ENABLE\_FRACTIONAL\_RESAMPLING**
## **Specific Attribute** 

|**Data<br>type**|**Access**|**High Level Functions**|
| :- | :- | :- |
|ViBoolean|R/W|None|
## **Description**
Specifies whether fractional resampling is enabled on the digitizer. Fractional resampling allows the digitizer to achieve very fine resolution on the I/Q rate value. Setting this attribute to VI\_FALSE improves spectral performance. 

**PXIe-5644/5645/5646, PXIe-5820/5830/5831/5832/5840/5841**—The only valid value for this attribute is VI\_TRUE.

**PXIe-5668**—When using a 400 MHz FPGA image, the only valid value for this attribute is VI\_TRUE. When using a 800 MHz FPGA image, the only valid value for this attribute is VI\_FALSE. Refer to NI-RFSA Instrument Driver FPGA Extensions for more information about FPGA images.

**Defined Values:**


|VI\_TRUE|Enables fractional resampling.|
| :- | :- |
|VI\_FALSE|Disables fractional resampling.|
**Default Value**: VI\_TRUE

**Supported Devices**: PXIe-5644/5645/5646, PXIe-5663/5663E/5665/5667/5668, PXIe-5820/5830/5831/5832/5840/5841
# **NIRFSA\_ATTR\_DIGITIZER\_DITHER\_ENABLED**
## **Specific Attribute** 

|**Data<br>type**|**Access**|**High Level Functions**|
| :- | :- | :- |
|ViInt32|R/W|None|
## **Description**
Specifies whether dithering is enabled on the digitizer.

Dithering adds band-limited noise in the analog signal path to help reduce the quantization effects of the A/D converter and improve spectral performance. On the PXIe-5622, this out-of-band noise is added at low frequencies up to approximately 12 MHz. On the PXIe-5624, this out-of-band noise is added at low frequencies up to approximately 50 MHz.

**PXIe-5663/5663E/5665/5667**—When you enable dithering, the maximum signal level is reduced by up to 3 dB. This signal level reduction is accounted for in the nominal input ranges of the PXIe-5622. Therefore, you can overrange the input by up to 3 dB with dither disabled. For example, the +4 dBm input range can handle signal levels up to +7 dBm with dither disabled. For wider bandwidth acquisitions, such as 40 MHz, disable dithering to eliminate residual leakage of the dither signal into the lower frequencies of the IF passband, which starts at 12.5 MHz and ends at 62.5 MHz. This leakage can slightly raise the noise floor in the lower frequencies, thus degrading the performance in high-sensitivity applications. When taking spectral measurements, this leakage can also appear as a wide, low-amplitude signal near 12.5 MHz and 62.5 MHz. The width and amplitude of the signal depends on your resolution bandwidth and the type of time-domain window you apply to your FFT.

**PXIe-5668**—When you enable dithering, the maximum signal level is reduced by up to 2 dB. For the PXIe-5624, the maximum input power with dither off is 8 dBm and the maximum input power with dither on is 6 dBm. When acquiring an 800 MHz bandwidth signal, the I/Q data contains the dither even if the dither signal is not in the displayed spectrum. The dither can affect actions like power level triggering.

|![Note](Aspose.Words.b68c45c1-2828-4bd2-98fb-cbcc2a3c1c10.001.png)|**Note**  For the PXIe-5668, disabling dithering can negatively affect absolute amplitude accuracy.|
| :- | :- |
**Defined Values:**


|NIRFSA\_VAL\_DISABLED (1900)|Disables dithering.|
| :- | :- |
|NIRFSA\_VAL\_ENABLED (1901)|Enables dithering.|


|![Note](Aspose.Words.b68c45c1-2828-4bd2-98fb-cbcc2a3c1c10.001.png)|**Note**  For the PXIe-5820/5830/5831/5832/5840/5841, only NIRFSA\_VAL\_ENABLED is supported.|
| :- | :- |
**Default Value**: NIRFSA\_VAL\_ENABLED

**Supported Devices**: PXIe-5663/5663E/5665/5667/5668, PXIe-5820/5830/5831/5832/5840/5841
# **NIRFSA\_ATTR\_IF\_FILTER\_BANDWIDTH**
## **Specific Attribute** 

|**Data<br>type**|**Access**|**High Level Functions**|
| :- | :- | :- |
|ViReal64|R/W|None|
## **Description**
Specifies the IF filter path bandwidth for your device configuration.

|![Note](Aspose.Words.b68c45c1-2828-4bd2-98fb-cbcc2a3c1c10.001.png)|**Note**  For composite devices, such as the PXIe-5665/5667/5668, the IF filter path bandwidth includes all IF filters across the component modules of a composite device.|
| :- | :- |
NI-RFSA uses this attribute in conjunction with the [NIRFSA_ATTR_DEVICE_INSTANTANEOUS_BANDWIDTH](#chmtopic206) attribute and the [NIRFSA_ATTR_DIGITAL_IF_EQUALIZATION_ENABLED](#chmtopic175) attribute to determine the settings for your measurement. NI-RFSA selects the next highest available filter based on the value you specify. The following table lists the IF filters available for NI devices. You may specify a higher value than your device instantaneous bandwidth if your measurement requires it, but specifying a lower value returns an error.

|**Device** |**IF Filter Bandwidth Range**|**IF Filter**|
| :-: | :-: | :-: |
|PXIe-5603/5665 (3.6 GHz)|≤300 kHz|300 kHz IF filter|
||>300 kHz and ≤5 MHz|Through IF filter|
||>5 MHz|Through IF filter|
|PXIe-5605/5665 (14 GHz)|≤300 kHz|300 kHz IF filter|
||>300 kHz and ≤5 MHz|5 MHz IF filter|
||>5 MHz|Through IF filter|
|PXIe-5668|≤300 kHz|300 kHz IF filter|
||>300 kHz and ≤5 MHz|5 MHz IF filter|
||>5 MHz and ≤100 MHz|100 MHz IF filter|
||>100 MHz and ≤320 MHz|320 MHz IF filter|
||>320 MHz|765 MHz IF filter|
**Valid Values**:

**PXIe-5603/5605**: 0 to 80 MHz

**PXIe-5665/5667**: 0 to 50 MHz

**PXIe-5668**: 0 to 765 MHz

**PXIe-5694**: 0 to 50 MHz

|![Note](Aspose.Words.b68c45c1-2828-4bd2-98fb-cbcc2a3c1c10.001.png)|**Note**  To set this attribute to values greater than 20 MHz, you must set the [NIRFSA_ATTR_SIGNAL_CONDITIONING_ENABLED](#chmtopic205) attribute to NIRFSA\_VAL\_SIGNAL\_CONDITIONING\_BYPASSED|
| :- | :- |
**Default Values:** For spectrum acquisition types the default is greater than or equal to the [NIRFSA_ATTR_SPECTRUM_SPAN](#chmtopic218) attribute. NI-RFSA chooses the default value of the NIRFSA\_ATTR\_IF\_FILTER\_BANDWIDTH attribute to correspond to the appropriate IF filter. For I/Q acquisition types NI-RFSA chooses the default value corresponding to the widest IF filter possible for your equipment setup.

**Supported Devices**: PXIe-5603/5605/5606, PXIe-5665/5667/5668, PXIe-5694
# Advanced

# **NIRFSA\_ATTR\_DOWNCONVERTER\_LOOP\_BANDWIDTH**
## **Specific Attribute** 

|**Data<br>type**|**Access**|**High Level Functions**|
| :- | :- | :- |
|ViInt32|R/W|None|
## **Description**
Configures the loop bandwidth of the RF downconverter tuning PLLs. To set this attribute, the NI-RFSA device must be in the Configuration state.

**PXI-5600/5661**—For signal bandwidths greater than 10 MHz, NIRFSA\_VAL\_WIDE is the only value supported for this attribute.

**PXIe-5601/5663/5663E**—The PXIe-5601 does not support the NIRFSA\_VAL\_MEDIUM value. This attribute is not supported if you are using an external LO.

**PXIe-5830/5831/5832/5840/5841**—The PXIe-5840/5841 supports only NIRFSA\_VAL\_MEDIUM for this attribute. This attribute is not supported if you are using an external LO.

To use this attribute for the PXIe-5830/5831/5832, you must use the channelName parameter of the niRFSA_SetAttributeViInt32 function to specify the name of the channel you are configuring. You can configure the LO1 and LO2 channels by using lo1 or lo2 as the channel string, or set the channel string to lo1,lo2 to configure both channels. For all other devices, the the only valid value for the channel string is "" (empty string).

**Defined Values:**


|NIRFSA\_VAL\_NARROW (800)|Specifies that the downconverter module uses a narrow loop bandwidth. |
| :- | :- |
|NIRFSA\_VAL\_MEDIUM (801)|Specifies that the downconverter module uses a medium loop bandwidth. |
|NIRFSA\_VAL\_WIDE (802)|Specifies that the downconverter module uses a wide loop bandwidth. |
**Default Values**: 

**PXI-5600**—NIRFSA\_VAL\_WIDE

**PXIe-5601**—NIRFSA\_VAL\_NARROW

**PXIe-5644/5645/5646, PXIe-5830/5831/5832/5840/5841**—NIRFSA\_VAL\_MEDIUM

**Supported Devices**: PXI-5600, PXIe-5601 (external digitizer mode), PXIe-5644/5645/5646, PXI-5661, PXIe-5663/5663E, PXIe-5830/5831/5832/5840/5841
# **NIRFSA\_ATTR\_INPUT\_ISOLATION\_ENABLED**
## **Specific Attribute** 

|**Data<br>type**|**Access**|**High Level Functions**|
| :- | :- | :- |
|ViInt32|R/W|None|
## **Description**
Specifies whether input isolation is enabled.

Enabling this attribute isolates the input signal at the RF IN connector on the RF downconverter from the rest of the RF downconverter signal path. Disabling this attribute reintegrates the input signal into the RF downconverter signal path.

|![Note](Aspose.Words.b68c45c1-2828-4bd2-98fb-cbcc2a3c1c10.001.png)|**Note**  If you enable input isolation for your device, the device impedance is changed from the characteristic 50 Ω impedance. A change in the device impedance may also cause a VSWR value higher than the device specifications.|
| :- | :- |
For the PXIe-5830/5831/5832, input isolation is supported for all available ports for your hardware configuration.

**Defined Values:**


|NIRFSA\_VAL\_ENABLED|Enables input isolation on the RF downconverter.|
| :- | :- |
|NIRFSA\_VAL\_DISABLED|Disables input isolation on the RF downconverter.|
**Default Value**: NIRFSA\_VAL\_DISABLED, if the device configuration is supported. 

**Supported Devices**: PXIe-5601/5603/5605/5606 (external digitizer mode), PXIe-5644/5645/5646, PXIe-5663/5663E/5665/5667/5668, PXIe-5693, PXIe-5820/5830/5831/5832/5840/5841 
# **NIRFSA\_ATTR\_LO\_INJECTION\_SIDE**
## **Specific Attribute** 

|**Data<br>type**|**Access**|**High Level Functions**|
| :- | :- | :- |
|ViInt32|R/W|None|
## **Description**
Specifies the LO injection side. 

**PXIe-5601/5663/5663E**—For frequencies below 517.5 MHz or above 6.4125 GHz, the LO injection side is fixed and NI-RFSA returns an error if you specify the incorrect value. If you do not configure this attribute, NI-RFSA selects the default LO injection side based on the downconverter center frequency. Reset this attribute to return to automatic behavior.

**PXIe-5603/5605/5665 (3.6 GHz)/5667 (3.6 GHz)**—Setting this attribute to NIRFSA\_VAL\_LO\_INJECTION\_LOW\_SIDE is not supported for this device.

**PXIe-5605/5665 (14 GHz)/5667 (7 GHz)**—Setting this attribute to NIRFSA\_VAL\_LO\_INJECTION\_LOW\_SIDE is supported for this device for frequencies greater than 4 GHz, but this configuration is not calibrated, and device specifications are not guaranteed.

**PXIe-5606/5668**—Setting this attribute to NIRFSA\_VAL\_LO\_INJECTION\_LOW\_SIDE is supported for certain frequencies in high band, varying by final IF frequency. This configuration is not calibrated and device specifications are not guaranteed.

**Defined Values:**


|NIRFSA\_VAL\_LO\_INJECTION\_HIGH\_SIDE (1300)|Configures the LO signal that the NI-RFSA device generates at a frequency higher than the RF frequency. This LO frequency is given by the formula *fLO = fRF + fIF* .|
| :- | :- |
|NIRFSA\_VAL\_LO\_INJECTION\_LOW\_SIDE (1301)|Configures the LO signal that the NI-RFSA device generates at a frequency lower than the RF frequency. This LO frequency is given by the formula *fLO = fRF – fIF* . |
**Default Values**:

**PXIe-5601 (external digitizer mode), PXIe-5663/5663E (frequencies < 3.0 GHz)**—NIRFSA\_VAL\_LO\_INJECTION\_HIGH\_SIDE 

**PXIe-5601 (external digitizer mode), PXIe-5663/5663E (frequencies ≥ 3.0 GHz)**—NIRFSA\_VAL\_LO\_INJECTION\_LOW\_SIDE

**PXIe-5603/5605/5606 (external digitizer mode), PXIe-5665/5667/5668**—NIRFSA\_VAL\_LO\_INJECTION\_HIGH\_SIDE 

**Supported Devices**: PXIe-5601/5603/5605/5606 (external digitizer mode), PXIe-5663/5663E/5665/5667/5668
# **NIRFSA\_ATTR\_FREQUENCY\_SETTLING\_UNITS**
## **Specific Attribute** 

|**Data<br>type**|**Access**|**High Level Functions**|
| :- | :- | :- |
|ViInt32|R/W|None|
## **Description**
Specifies the delay duration units and interpretation for LO settling. Specify the actual settling value using the [NIRFSA_ATTR_FREQUENCY_SETTLING](#chmtopic189) attribute. This attribute is not supported if you are using an external LO. 

**Defined Values:**


|NIRFSA\_VAL\_FSU\_PPM (2000)|Specifies the frequency settling time in parts per million (PPM).|
| :- | :- |
|NIRFSA\_VAL\_FSU\_SECONDS\_AFTER\_LOCK (2001)|Specifies the frequency settling in time after lock (seconds).|
|NIRFSA\_VAL\_FSU\_SECONDS\_AFTER\_IO (2002)|Specifies the frequency settling time after I/O (seconds).|
**Default Value**: NIRFSA\_VAL\_FSU\_PPM

**Supported Devices**: PXIe-5601/5603/5605/5606 (external digitizer mode), PXIe-5644/5645/5646, PXIe-5663/5663E/5665/5667/5668, PXIe-5830/5831/5832/5840/5841
# **NIRFSA\_ATTR\_FREQUENCY\_SETTLING**
## **Specific Attribute** 

|**Data<br>type**|**Access**|**High Level Functions**|
| :- | :- | :- |
|ViReal64|R/W|None|
## **Description**
Specifies the value used for local oscillator (LO) frequency settling. The units and interpretation for this scalar value are specified using the [NIRFSA_ATTR_FREQUENCY_SETTLING_UNITS](#chmtopic188) attribute. This attribute is not supported if you are using an external LO. 

The valid values for this attribute depend on the [NIRFSA_ATTR_FREQUENCY_SETTLING_UNITS](#chmtopic188) attribute.

**Valid Values**:

|**Device**|**NIRFSA\_ATTR\_FREQUENCY\_SETTLING\_UNITS Attribute Value**|||
| :-: | :-: | :- | :- |
||**NIRFSA\_VAL\_FSU\_SECONDS\_AFTER\_LOCK**|**NIRFSA\_VAL\_FSU\_SECONDS\_AFTER\_IO**|**NIRFSA\_VAL\_FSU\_PPM**|
|PXIe-5663/5663E|2 microseconds1 to 80 milliseconds, resolution of approximately 2 microseconds|0 microseconds to 80 milliseconds2, resolution of 1 microsecond|1.0, 0.1, 0.01|
|PXIe-5665/5667/5668|4 microseconds to 80 milliseconds, resolution of approximately 4 microseconds|0 microseconds to 80 milliseconds2, resolution of 1 microsecond|1.0, 0.1, 0.01, 0.001|
|PXIe-5644/5645/5646|1 microsecond1 to 65 milliseconds, resolution of 1 microsecond|1 microsecond1 to 65 milliseconds, resolution of 1 microsecond|1.0, 0.1, 0.01|
|PXIe-5830/5831/5832/5840/5841|1 microsecond1 to 10 seconds, resolution of 1 microsecond|0 microseconds to 10 seconds, resolution of 1 microsecond|1.0 to 0.01|
|PXIe-5831/5832 with PXIe-5653 (using PXIe-3622 LO)3||||
|PXIe-5831/5832 with PXIe-5653 (using PXIe-5653 LO)3|4 microseconds to 80 milliseconds, resolution of approximately 4 microseconds|0 microseconds to 80 milliseconds, resolution of 1 microsecond||
|1If the NIRFSA\_ATTR\_FREQUENCY\_SETTLING\_UNITS attribute is set to NIRFSA\_VAL\_FSU\_TIME\_AFTER\_LOCK and the [NIRFSA_ATTR_DOWNCONVERTER_LOOP_BANDWIDTH](#chmtopic185) attribute is set to NIRFSA\_VAL\_NARROW, NI recommends a minimum settling time of 128 microseconds to ensure that the phase-locked loop (PLL) lock stabilizes. If the NIRFSA\_ATTR\_DOWNCONVERTER\_LOOP\_BANDWIDTH is set to NIRFSA\_VAL\_WIDE, NI recommends a minimum settling time of 16 microseconds.<br>2When in RF list mode, the valid values for NIRFSA\_VAL\_FSU\_TIME\_AFTER\_IO are 0 microseconds to 50 milliseconds.<br>3The valid values for this configuration depend on the module used as the LO source. Refer to the [NIRFSA_ATTR_LO_SOURCE](#chmtopic177) attribute for more information. ||||
**Default Value**: 0.1 

**Supported Devices**: PXIe-5601/5603/5605/5606 (external digitizer mode), PXIe-5644/5645/5646, PXIe-5663/5663E/5665/5667/5668, PXIe-5830/5831/5832/5840/5841
# **NIRFSA\_ATTR\_LO\_YIG\_MAIN\_COIL\_DRIVE**

|**Data<br>type**|**Access**|**High Level Functions**|
| :- | :- | :- |
|ViInt32|R/W|None|
## **Description**
Adjusts the dynamics of the current driving the YIG main coil. 

|![Note](Aspose.Words.b68c45c1-2828-4bd2-98fb-cbcc2a3c1c10.001.png)|**Note**  Setting this attribute to NIRFSA\_VAL\_LO\_YIG\_MAIN\_COIL\_DRIVE\_FAST allows the frequency to settle significantly faster for some frequency transitions at the expense of increased phase noise. This attribute is not supported if you are using an external LO.|
| :- | :- |
**Defined Values:**

|NIRFSA\_VAL\_LO\_YIG\_MAIN\_COIL\_DRIVE\_NORMAL (2400)|Adjusts the YIG main coil on the LO for an underdamped response. |
| :- | :- |
|NIRFSA\_VAL\_LO\_YIG\_MAIN\_COIL\_DRIVE\_FAST (2401)|Adjusts the YIG main coil on the LO for an overdamped response.|
**Default Value**: NIRFSA\_VAL\_LO\_YIG\_MAIN\_COIL\_DRIVE\_NORMAL

**Supported Devices:** PXIe-5603/5605/5606 (external digitizer mode), PXIe-5665/5667/5668
# **NIRFSA\_ATTR\_DOWNCONVERTER\_PRESELECTOR\_ENABLED**

|**Data<br>type**|**Access**|**High Level Functions**|
| :- | :- | :- |
|ViInt32|R/W|None|
## **Description**
Specifies whether the tunable preselector is enabled on the downconverter. 

|![Note](Aspose.Words.b68c45c1-2828-4bd2-98fb-cbcc2a3c1c10.001.png)|**Note**  All devices support setting this attribute to NIRFSA\_VAL\_DISABLED or NIRFSA\_VAL\_PRESELECTOR\_ENABLED\_WHEN\_IN\_SIGNAL\_PATH. Only devices with a preselector support setting this attribute to NIRFSA\_VAL\_PRESELECTOR\_ENABLED.|
| :- | :- |
**Defined Values:**


|NIRFSA\_VAL\_PRESELECTOR\_DISABLED (2600)|Disables the preselector.|
| :- | :- |
|NIRFSA\_VAL\_PRESELECTOR\_ENABLED\_WHEN\_IN\_SIGNAL\_PATH (2601)|The preselector is automatically enabled when it is in the signal path and is automatically disabled when it is not in the signal path. Use the [NIRFSA_ATTR_PRESELECTOR_PRESENT](#chmtopic302) attribute to determine if the downconverter has an preselector. |
|NIRFSA\_VAL\_PRESELECTOR\_ENABLED (2602)|Enables the preselector. If the preselector is not in the signal path or if the preselector is not supported on the device, NI-RFSA returns an error. Select the NIRFSA\_VAL\_PRESELECTOR\_ENABLED\_WHEN\_IN\_SIGNAL\_PATH whenever possible avoid an error. |
**Default Value**: NIRFSA\_VAL\_PRESELECTOR\_DISABLED if the device has no preselector. NIRFSA\_VAL\_PRESELECTOR\_ENABLED\_WHEN\_IN\_SIGNAL\_PATH if the device has a preselector. 

**Supported Devices:** PXI-5600, PXIe-5601/5603/5605/5606 (external digitizer mode), PXIe-5644/5645/5646, PXI-5661, PXIe-5663/5663E/5665/5667/5668, PXIe-5830/5831/5832/5840/5841
# **NIRFSA\_ATTR\_NOTCH\_FILTER\_ENABLED**
## **Specific Attribute** 

|**Data<br>type**|**Access**|**High Level Functions**|
| :- | :- | :- |
|ViInt32|R/W|None|
## **Description**
Specifies whether the notch filter is enabled on the RF conditioning module.

|![Note](Aspose.Words.b68c45c1-2828-4bd2-98fb-cbcc2a3c1c10.001.png)|**Note**  The PXI-5661 and PXIe-5663/5663E/5665 only support setting this attribute to NIRFSA\_VAL\_NOTCH\_FILTER\_DISABLED.|
| :- | :- |
**Defined Values**: 

|NIRFSA\_VAL\_NOTCH\_FILTER\_DISABLED (3400)|Disables the notch filter.|
| :- | :- |
|NIRFSA\_VAL\_NOTCH\_FILTER\_ENABLED\_WHEN\_IN\_SIGNAL\_PATH (3401)|The notch filter is automatically enabled when it is in the signal path and automatically disabled when it is not in the signal path.|
|NIRFSA\_VAL\_NOTCH\_FILTER\_ENABLED (3402)|Enables the notch filter. If the notch filter is not in the signal path or if the notch filter is not supported on the device, NI-RFSA returns an error. Select NIRFSA\_VAL\_NOTCH\_FILTER\_ENABLED\_WHEN\_IN\_SIGNAL\_PATH whenever possible to avoid an error.|
**Default Value**: NIRFSA\_VAL\_NOTCH\_FILTER\_DISABLED

**Supported Devices**: PXI-5661, PXIe-5663/5663E/5665/5667, PXIe-5693
# **NIRFSA\_ATTR\_RF\_PRESELECTOR\_FILTER**
## **Specific Attribute**

|**Data<br>type**|**Access**|**High Level Functions**|
| :- | :- | :- |
|ViInt32|R/W|None|
## **Description**
Specifies the RF preselector filter to use.

|![](Aspose.Words.b68c45c1-2828-4bd2-98fb-cbcc2a3c1c10.001.png)|**Note**  You can write to this attribute when using only the PXIe-5693 as a stand-alone device. |
| :- | :- |
**Defined Values**:

|NIRFSA\_VAL\_RF\_PRESELECTOR\_FILTER\_PATH\_NONE (3300)|Specifies that no preselector path is used.|
| :- | :- |
|NIRFSA\_VAL\_RF\_PRESELECTOR\_FILTER\_PATH\_1 (3301)|Specifies that the 19 MHz to 35 MHz preselector filter is used.|
|NIRFSA\_VAL\_RF\_PRESELECTOR\_FILTER\_PATH\_2 (3302)|Specifies that the 33 MHz to 61 MHz preselector filter is used.|
|NIRFSA\_VAL\_RF\_PRESELECTOR\_FILTER\_PATH\_3 (3303)|Specifies that the 59 MHz to 110 MHz preselector filter is used.|
|NIRFSA\_VAL\_RF\_PRESELECTOR\_FILTER\_PATH\_4 (3304)|Specifies that the 90 MHz to 170 MHz preselector filter is used.|
|NIRFSA\_VAL\_RF\_PRESELECTOR\_FILTER\_PATH\_5 (3305)|Specifies that the 140 MHz to 245 MHz preselector filter is used.|
|NIRFSA\_VAL\_RF\_PRESELECTOR\_FILTER\_PATH\_6 (3306)|Specifies that the 205 MHz to 370 MHz preselector filter is used. |
|NIRFSA\_VAL\_RF\_PRESELECTOR\_FILTER\_PATH\_7 (3307)|Specifies that the 330 MHz to 575 MHz preselector filter is used.|
|NIRFSA\_VAL\_RF\_PRESELECTOR\_FILTER\_PATH\_8 (3308)|Specifies that the 530 MHz to 975 MHz preselector filter is used.|
|NIRFSA\_VAL\_RF\_PRESELECTOR\_FILTER\_PATH\_9 (3309)|Specifies that the 910 MHz to 1,640 MHz preselector filter is used.|
|NIRFSA\_VAL\_RF\_PRESELECTOR\_FILTER\_PATH\_10 (3310)|Specifies that the 1,560 MHz to 2,040 MHz preselector filter is used.|
|NIRFSA\_VAL\_RF\_PRESELECTOR\_FILTER\_PATH\_11 (3311)|Specifies that the 1,960 MHz to 2,540 MHz pre-elector filter is used.|
|NIRFSA\_VAL\_RF\_PRESELECTOR\_FILTER\_PATH\_12 (3312)|Specifies that the 2,460 MHz to 3,040 MHz preselector filter is used.|
|NIRFSA\_VAL\_RF\_PRESELECTOR\_FILTER\_PATH\_13 (3313)|Specifies that the 2,960 MHz to 3,840 MHz preselector filter is used.|
|NIRFSA\_VAL\_RF\_PRESELECTOR\_FILTER\_PATH\_14 (3314)|Specifies that the 3,760 MHz to 4,640 MHz preselector filter is used.|
|NIRFSA\_VAL\_RF\_PRESELECTOR\_FILTER\_PATH\_15 (3315)|Specifies that the 4,560 MHz to 5,840 MHz preselector filter is used.|
|NIRFSA\_VAL\_RF\_PRESELECTOR\_FILTER\_PATH\_16 (3316)|Specifies that the 5,760 MHz to 7,040 MHz preselector filter is used.|
|NIRFSA\_VAL\_RF\_PRESELECTOR\_FILTER\_PATH\_EXTERNAL\_FILTER (3317)|Specifies that the 20 MHz to 3.04 GHz external filter filter path is used.|
**Default Values**: 

**PXIe-5667, PXIe-5693**: NIRFSA\_VAL\_RF\_PRESELECTOR\_FILTER\_PATH\_9

**PXIe-5665**: NIRFSA\_VAL\_RF\_PRESELECTOR\_FILTER\_PATH\_NONE

**Supported Devices**: PXIe-5665/5667, PXIe-5693
# **NIRFSA\_ATTR\_LOW\_FREQUENCY\_BYPASS\_ENABLED**
## **Specific Attribute** 

|**Data<br>type**|**Access**|**High Level Functions**|
| :- | :- | :- |
|ViInt32|R/W|None|
## **Description**
Specifies whether to use the low-frequency bypass path for the incoming RF signal.

|NIRFSA\_VAL\_DISABLED (1900)|Disables the low-frequency bypass path.|
| :- | :- |
|NIRFSA\_VAL\_ENABLED (1901)|Enables the low-frequency bypass path.|
**Default Value**: NIRFSA\_VAL\_DISABLED

**Supported Devices**: PXIe-5693, PXIe-5667
# **NIRFSA\_ATTR\_IF\_CONDITIONING\_DOWN\_CONVERSION\_ENABLED**
## **Specific Attribute** 

|**Data<br>type**|**Access**|**High Level Functions**|
| :- | :- | :- |
|ViInt32|R/W|None|
## **Description**
Specifies whether downconversion to 21.4 MHz is enabled for the IF conditioning module. The IF output frequency is 21.4 MHz when you enable this attribute, and it is 193.6 MHz when you disable this attribute.

|![Note](Aspose.Words.b68c45c1-2828-4bd2-98fb-cbcc2a3c1c10.001.png)|**Note**  If you set the [NIRFSA_ATTR_SIGNAL_CONDITIONING_ENABLED](#chmtopic205) attribute to NIRFSA\_VAL\_SIGNAL\_CONDITIONING\_BYPASSED, you cannot set the NIRFSA\_ATTR\_IF\_CONDITIONING\_DOWN\_CONVERSION\_ENABLED attribute to NIRFSA\_VAL\_ENABLED.|
| :- | :- |


|![Note](Aspose.Words.b68c45c1-2828-4bd2-98fb-cbcc2a3c1c10.001.png)|**Note**  For the PXI-5661, PXIe-5663/5663E/5665, the only valid value for this attribute is NIRFSA\_VAL\_DISABLED.|
| :- | :- |
**Defined Values:**


|NIRFSA\_VAL\_ENABLED (1901)|The attribute is enabled. |
| :- | :- |
|NIRFSA\_VAL\_DISABLED (1900)|The attribute is disabled.|
**Default Values**: NIRFSA\_VAL\_DISABLED

**Supported Devices**: PXIe-5667, PXIe-5694
# **NIRFSA\_ATTR\_RF\_HIGH\_PASS\_FILTERING**
## **Specific Attribute**

|**Data<br>type**|**Access**|**High Level Functions**|
| :- | :- | :- |
|ViReal64|R/W|None|
## **Description**
Specifies the maximum corner frequency of the highpass filter in the RF signal path. The device uses the highest frequency highpass filter option below or equal to the value you specify and returns a coerced value. Specifying a value of 0 disables highpass filtering.

For multispan acquisitions, the device uses the appropriate filter for each subspan during acquisition, depending on the details of your application and the value you specify. In multispan acquisition spectrum applications, this attribute returns the value you specified rather than a coerced value if multiple highpass filters are used during the acquisition.

The PXIe-5606 features highpass filters at 1.35 GHz and 2.2 GHz. 

**Valid Values**: 0 to 26.5

**Default Value**: 0

**Supported Devices**: PXIe-5606, PXIe-5668
# **NIRFSA\_ATTR\_SELECTED\_PORTS**
## **Specific Attribute**

|**Data<br>type**|**Access**|**High Level Functions**|
| :- | :- | :- |
|ViString|R/W|None|
## **Description**
Specifies the port to configure.

|![Note](Aspose.Words.b68c45c1-2828-4bd2-98fb-cbcc2a3c1c10.001.png)|**Note**  When using RF list mode, ports cannot be shared with NI-RFSA.|
| :- | :- |
**Valid Values**:

**PXIe-5644/5645/5646, PXIe-5820/5840/5841**: "" (empty string)

**PXIe-5830**: if0, if1

**PXIe-5831/5832**: if0, if1, rf*<0-1>*/port*<x>*, where *0-1* indicates one (*0*) or two (*1*) mmRH-5582 connections and *x* is the port number on the mmRH-5582 front panel.

**Default Value:**

**PXIe-5830/5831/5832:** if1

**PXIe-5644/5645/5646, PXIe-5820/5840/5841**: "" (empty string)

**Supported Devices**: PXIe-5644/5645/5646, PXIe-5820/5830/5831/5832/5840/5841

**Related Topics**

[NIRFSA_ATTR_AVAILABLE_PORTS](#chmtopic198)
# **NIRFSA\_ATTR\_AVAILABLE\_PORTS**
## **Specific Attribute**

|**Data<br>type**|**Access**|**High Level Functions**|
| :- | :- | :- |
|ViString|RO|None|
## **Description**
Returns a comma-separated list of the available ports for use based on your instrument configuration.

**Supported Devices**: PXIe-5644/5645/5646, PXIe-5820/5830/5831/5832/5840/5841
# NI 5663

# **NIRFSA\_ATTR\_IF\_FILTER**
## **Specific Attribute** 

|**Data<br>type**|**Access**|**High Level Functions**|
| :- | :- | :- |
|ViInt32|R/W|None|
## **Description**
Specifies the desired IF filter path, regardless of the RF band chosen by NI-RFSA.

**Defined Values:**


|NIRFSA\_VAL\_187\_5\_MHZ\_WIDE (1400)|The device uses the 187.5 MHz wide bandwidth filter.|
| :- | :- |
|NIRFSA\_VAL\_187\_5\_MHZ\_NARROW (1401)|The device uses the 187.5 MHz narrow bandwidth filter.|
|NIRFSA\_VAL\_53\_MHZ (1402)|The device uses the 53 MHz filter.|
|NIRFSA\_VAL\_BYPASS (1403)|The device bypasses the IF filter.|
**Default Value**: N/A 

**Supported Devices**: PXIe-5601
# **NIRFSA\_ATTR\_RF\_ATTENUATION\_TABLE**
## **Specific Attribute** 

|**Data<br>type**|**Access**|**High Level Functions**|
| :- | :- | :- |
|ViInt32|R/W|None|
## **Description**
Specifies which RF attenuator table to use.

**Valid Values**: 0 to 1

**Default Value**: N/A 

**Supported Devices**: PXIe-5601 (external digitizer mode), PXIe-5663/5663E
# **NIRFSA\_ATTR\_RF\_ATTENUATION\_INDEX**
## **Specific Attribute** 

|**Data<br>type**|**Access**|**High Level Functions**|
| :- | :- | :- |
|ViInt32|R/W|None|
## **Description**
Specifies the value of the RF attenuation from a table of valid configurations. This attribute is valid only during a calibration session and when you set the [NIRFSA_ATTR_LOW_FREQUENCY_BYPASS_ENABLED](#chmtopic194) attribute to NIRFSA\_VAL\_DISABLED.

**Valid Values**: 0 to 64

**Default Value**: N/A

**Supported Devices**: PXIe-5693
# **NIRFSA\_ATTR\_IF\_ATTENUATION**
## **Specific Attribute** 

|**Data<br>type**|**Access**|**High Level Functions**|
| :- | :- | :- |
|ViReal64|R/W|None|
## **Description**
Configures the device attenuation to a value that has the actual calibrated IF attenuation closest to the desired value.

**Valid Values**: 0 to 30

**Default Value**: N/A

**Supported Devices**: PXIe-5601/5603/5605 (external digitizer mode), PXIe-5663/5663E/5665/5667, PXIe-5693
# **NIRFSA\_ATTR\_IF1\_ATTEN\_VALUE**
## **Specific Attribute** 

|**Data<br>type**|**Access**|**High Level Functions**|
| :- | :- | :- |
|ViReal64|R/W|None|
## **Description**
Specifies the IF1 attenuation, in dB. The device IF1 attenuator is set to this nominal value. Use this attribute, along with the [NIRFSA_ATTR_IF2_ATTEN_VALUE](#chmtopic204) attribute, when you set the [NIRFSA_ATTR_IF_FILTER](#chmtopic199) attribute to NIRFSA\_VAL\_BYPASS.

**Valid Values**: 0 to 15

**Units**: dB

**Default Value**: N/A

**Supported Devices**: PXIe-5601 (external digitizer mode), PXIe-5663/5663E
# **NIRFSA\_ATTR\_IF2\_ATTEN\_VALUE**
## **Specific Attribute** 

|**Data<br>type**|**Access**|**High Level Functions**|
| :- | :- | :- |
|ViReal64|R/W|None|
## **Description**
Specifies the IF2 attenuation, in dB. The device IF2 attenuator is set to this nominal value. Use this attribute, along with the [NIRFSA_ATTR_IF1_ATTEN_VALUE](#chmtopic203) attribute, when you set the [NIRFSA_ATTR_IF_FILTER](#chmtopic199) attribute to NIRFSA\_VAL\_BYPASS.

**Valid Values**: 0 to 15

**Units**: dB

**Default Value**: N/A 

**Supported Devices**: PXIe-5601 (external digitizer mode), PXIe-5663/5663E
# NI 5694

# **NIRFSA\_ATTR\_SIGNAL\_CONDITIONING\_ENABLED**
## **Specific Attribute** 

|**Data<br>type**|**Access**|**High Level Functions**|
| :- | :- | :- |
|ViInt32|R/W|None|
## **Description**
Specifies whether all signal conditioning is enabled on the PXIe-5694.

|![Note](Aspose.Words.b68c45c1-2828-4bd2-98fb-cbcc2a3c1c10.001.png)|**Note**  If you set this attribute to NIRFSA\_VAL\_SIGNAL\_CONDITIONING\_BYPASSED, NI-RFSA bypasses all signal conditioning, prevents any signal downconversion, and fixes the values for [NIRFSA_ATTR_DOWNCONVERTER_GAIN](#chmtopic155) attribute, the [NIRFSA_ATTR_DEVICE_INSTANTANEOUS_BANDWIDTH](#chmtopic206) attribute, and the [NIRFSA_ATTR_IF_FILTER_BANDWIDTH](#chmtopic184) attribute.|
| :- | :- |
**Defined Values:**


|NIRFSA\_VAL\_SIGNAL\_CONDITIONING\_ENABLED (3600)|Enables signal conditioning.|
| :- | :- |
|NIRFSA\_VAL\_SIGNAL\_CONDITIONING\_BYPASSED (3601)|Bypasses all signal conditioning.|
**Default Value**: NIRFSA\_VAL\_SIGNAL\_CONDITIONING\_ENABLED

**Supported Devices**: PXIe-5694

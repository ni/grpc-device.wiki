# Acquisition Attributes
  - [**NIRFSA\_ATTR\_DEVICE\_INSTANTANEOUS\_BANDWIDTH**](#NIRFSA_ATTR_DEVICE_INSTANTANEOUS_BANDWIDTH)
  - [**IQ**](#iq)
    - [**NIRFSA\_ATTR\_IQ\_CARRIER\_FREQUENCY**](#NIRFSA_ATTR_IQ_CARRIER_FREQUENCY)
    - [**NIRFSA\_ATTR\_SIGNAL\_BANDWIDTH**](#NIRFSA_ATTR_SIGNAL_BANDWIDTH)
    - [**NIRFSA\_ATTR\_IQ\_RATE**](#NIRFSA_ATTR_IQ_RATE)
    - [**NIRFSA\_ATTR\_NUMBER\_OF\_SAMPLES\_IS\_FINITE**](#NIRFSA_ATTR_NUMBER_OF_SAMPLES_IS_FINITE)
    - [**NIRFSA\_ATTR\_NUMBER\_OF\_SAMPLES**](#NIRFSA_ATTR_NUMBER_OF_SAMPLES)
    - [**NIRFSA\_ATTR\_NUMBER\_OF\_RECORDS\_IS\_FINITE**](#NIRFSA_ATTR_NUMBER_OF_RECORDS_IS_FINITE)
    - [**NIRFSA\_ATTR\_ALLOW\_MORE\_RECORDS\_THAN\_MEMORY**](#NIRFSA_ATTR_ALLOW_MORE_RECORDS_THAN_MEMORY)
    - [**NIRFSA\_ATTR\_NUMBER\_OF\_RECORDS**](#NIRFSA_ATTR_NUMBER_OF_RECORDS)
    - [**NIRFSA\_ATTR\_PHASE\_OFFSET**](#NIRFSA_ATTR_PHASE_OFFSET)
    - [**Advanced**](#iq-advanced)
      - [**NIRFSA\_ATTR\_CONTIGUOUS\_MULTIRECORD**](#NIRFSA_ATTR_CONTIGUOUS_MULTIRECORD)
  - [**Spectrum**](#spectrum)
    - [**NIRFSA\_ATTR\_SPECTRUM\_CENTER\_FREQUENCY**](#NIRFSA_ATTR_SPECTRUM_CENTER_FREQUENCY)
    - [**NIRFSA\_ATTR\_SPECTRUM\_SPAN**](#NIRFSA_ATTR_SPECTRUM_SPAN)
    - [**NIRFSA\_ATTR\_POWER\_SPECTRUM\_UNITS**](#NIRFSA_ATTR_POWER_SPECTRUM_UNITS)
    - [**NIRFSA\_ATTR\_RESOLUTION\_BANDWIDTH**](#NIRFSA_ATTR_RESOLUTION_BANDWIDTH)
    - [**NIRFSA\_ATTR\_RESOLUTION\_BANDWIDTH\_TYPE**](#NIRFSA_ATTR_RESOLUTION_BANDWIDTH_TYPE)
    - [**NIRFSA\_ATTR\_NUMBER\_OF\_SPECTRAL\_LINES**](#NIRFSA_ATTR_NUMBER_OF_SPECTRAL_LINES)
    - [**NIRFSA\_ATTR\_SPECTRUM\_AVERAGING\_MODE**](#NIRFSA_ATTR_SPECTRUM_AVERAGING_MODE)
    - [**NIRFSA\_ATTR\_SPECTRUM\_NUMBER\_OF\_AVERAGES**](#NIRFSA_ATTR_SPECTRUM_NUMBER_OF_AVERAGES)
    - [**NIRFSA\_ATTR\_FFT\_WINDOW\_TYPE**](#NIRFSA_ATTR_FFT_WINDOW_TYPE)
    - [**NIRFSA\_ATTR\_FFT\_WINDOW\_SHAPE\_FACTOR**](#NIRFSA_ATTR_FFT_WINDOW_SHAPE_FACTOR)
    - [**NIRFSA\_ATTR\_FFT\_WINDOW\_SIZE**](#NIRFSA_ATTR_FFT_WINDOW_SIZE)
    - [**NIRFSA\_ATTR\_FFT\_SIZE**](#NIRFSA_ATTR_FFT_SIZE)
    - [**NIRFSA\_ATTR\_SPECTRUM\_OSP\_SAMPLING\_RATIO**](#NIRFSA_ATTR_SPECTRUM_OSP_SAMPLING_RATIO)
    - [**NIRFSA\_ATTR\_FFT\_WIDTH**](#NIRFSA_ATTR_FFT_WIDTH)
    - [**NIRFSA\_ATTR\_SMOOTH\_SPECTRUM\_ENABLED**](#NIRFSA_ATTR_SMOOTH_SPECTRUM_ENABLED)
    - [**NIRFSA\_ATTR\_SUBSPAN\_OVERLAP**](#NIRFSA_ATTR_SUBSPAN_OVERLAP)
  - [**Fetch**](#fetch)
    - [**NIRFSA\_ATTR\_FETCH\_RELATIVE\_TO**](#NIRFSA_ATTR_FETCH_RELATIVE_TO)
    - [**NIRFSA\_ATTR\_FETCH\_OFFSET**](#NIRFSA_ATTR_FETCH_OFFSET)
    - [**NIRFSA\_ATTR\_RECORDS\_DONE**](#NIRFSA_ATTR_RECORDS_DONE)
    - [**NIRFSA\_ATTR\_DATA\_TRANSFER\_MAXIMUM\_BANDWIDTH**](#NIRFSA_ATTR_DATA_TRANSFER_MAXIMUM_BANDWIDTH)
    - [**NIRFSA\_ATTR\_DATA\_TRANSFER\_BLOCK\_SIZE**](#NIRFSA_ATTR_DATA_TRANSFER_BLOCK_SIZE)
    - [**NIRFSA\_ATTR\_HOST\_DMA\_BUFFER\_SIZE**](#NIRFSA_ATTR_HOST_DMA_BUFFER_SIZE)
  - [**Advanced**](#advanced)
    - [**NIRFSA\_ATTR\_DOWNCONVERTER\_FREQUENCY\_OFFSET\_MODE**](#NIRFSA_ATTR_DOWNCONVERTER_FREQUENCY_OFFSET_MODE)
    - [**NIRFSA\_ATTR\_DOWNCONVERTER\_CENTER\_FREQUENCY**](#NIRFSA_ATTR_DOWNCONVERTER_CENTER_FREQUENCY)
    - [**NIRFSA\_ATTR\_IF\_OUTPUT\_FREQUENCY**](#NIRFSA_ATTR_IF_OUTPUT_FREQUENCY)
    - [**NIRFSA\_ATTR\_ALLOW\_OUT\_OF\_SPECIFICATION\_USER\_SETTINGS**](#NIRFSA_ATTR_ALLOW_OUT_OF_SPECIFICATION_USER_SETTINGS)
# **NIRFSA\_ATTR\_DEVICE\_INSTANTANEOUS\_BANDWIDTH**
## **Specific Attribute** 

|**Data<br>type**|**Access**|**High Level Functions**|
| :- | :- | :- |
|ViReal64|R/W|N/A|
## **Description**
Specifies the instantaneous bandwidth of the device in hertz (Hz). The instantaneous bandwidth is the effective real-time bandwidth of the signal path for your configuration.

Specify the maximum instantaneous bandwidth needed for your measurement. NI-RFSA coerces the actual IF filter to use based on other measurement constraints such as the [NIRFSA_ATTR_IF_FILTER_BANDWIDTH](#chmtopic184) attribute and the [NIRFSA_ATTR_DIGITAL_IF_EQUALIZATION_ENABLED](#chmtopic175) attribute.

To change the value that NI-RFSA uses for the maximum size of multispan acquisition subspans, use the [NIRFSA_ATTR_FFT_WIDTH](#chmtopic230) attribute.

|![Note](Aspose.Words.b68c45c1-2828-4bd2-98fb-cbcc2a3c1c10.001.png)|**Note**  If your application uses the PXIe-5622 IF digitizer, your maximum device instantaneous bandwidth is constrained to 50 MHz or 25 MHz, depending on the digitizer option you purchased. If your application uses the PXIe-5624 digitizer, your maximum device instantaneous bandwidth is constrained by the hardware option you purchased and your FPGA image.|
| :- | :- |
**PXI-5661**—The PXI-5600 RF downconverter instantaneous bandwidth is 20 MHz.

**PXIe-5663/5663E**—Your maximum allowed instantaneous bandwidth depends on the downconverter center frequency you use. Refer to the PXIe-5601 RF Signal Downconverter Overview for more information about instantaneous bandwidth.

|![Note](Aspose.Words.b68c45c1-2828-4bd2-98fb-cbcc2a3c1c10.001.png)|**Note**  For the PXIe-5663/5663E, NI-RFSA does not support multispan acquisitions from frequency ranges that correspond with different instantaneous bandwidths. For example, you cannot configure a multispan acquisition that acquires one span from 110 MHz to 120 MHz and a second from 120 MHz to 130 MHz because the instantaneous bandwidth for frequencies above 120 MHz is different than the instantaneous bandwidth for frequencies less than 120 MHz, which are 20 MHz and 10 MHz respectively.|
| :- | :- |
**PXIe-5665**—Your maximum allowed instantaneous bandwidth is independent of the downconverter center frequency. Refer to the *NI PXIe-5665 Specifications* for more information about instantaneous bandwidth.

**PXIe-5665 (14 GHz), PXIe-5668**—If you have enabled the preselector for the PXIe-5605/5606, the device instantaneous bandwidth value is only a typical specification. For multispan acquisitions, NI-RFSA uses this typical specification as the maximum size for the acquisition subspans.

|![](Aspose.Words.b68c45c1-2828-4bd2-98fb-cbcc2a3c1c10.001.png)|**Note**  When used with an external digitizer, the PXIe-5603 and the low band signal path of the PXIe-5605 provide a nominal 80 MHz bandwidth at –6 dB. At frequencies greater than 3.6 GHz, the PXIe-5605 provides a typical bandwidth of 47 MHz at –6 dB with the preselector (YIG-tuned filter) enabled.|
| :- | :- |


|![](Aspose.Words.b68c45c1-2828-4bd2-98fb-cbcc2a3c1c10.001.png)|**Note**  For PXIe-5606 devices, the 765 MHz IF filter is available only at center frequencies above 3.6 GHz.|
| :- | :- |
**PXIe-5693**—This attribute is read-only for the PXIe-5693. The value for the device instantaneous bandwidth depends on the value for the RF preselector filter. 

**PXIe-5694/PXIe-5667**—If your application uses the PXIe-5694 as part of an PXIe-5667 spectrum monitoring receiver or the PXIe-5694 as a stand-alone device, NI-RFSA determines the appropriate IF filter to use based on the value that you set for this attribute.

|![Note](Aspose.Words.b68c45c1-2828-4bd2-98fb-cbcc2a3c1c10.001.png)|**Note**  Device instantaneous bandwidths greater than 20 MHz are available only when you bypass all signal conditioning by setting the [NIRFSA_ATTR_SIGNAL_CONDITIONING_ENABLED](#chmtopic205) attribute to NIRFSA\_VAL\_SIGNAL\_CONDITIONING\_BYPASSED.|
| :- | :- |

|**Device Instantaneous Bandwidth Attribute Value Frequency Range**|**IF Filter**|
| :-: | :-: |
|≤30 kHz ([NIRFSA_ATTR_IF_CONDITIONING_DOWN_CONVERSION_ENABLED](#chmtopic195) attribute set to NIRFSA\_VAL\_ENABLED)|30 kHz|
|>30 kHz and ≤400 kHz|400 kHz|
|>400 kHz and ≤1.4 MHz|1.4 MHz|
|>1.4 MHz and ≤5 MHz|5 MHz|
|>5 MHz and ≤20 MHz|20 MHz|
|>20 MHz (NIRFSA\_ATTR\_SIGNAL\_CONDITIONING\_ENABLED attribute set to NIRFSA\_VAL\_SIGNAL\_CONDITIONING\_BYPASSED)|Bypass|

| :- | :- |
**PXIe-5644/5645/5646**—This attribute is read-only for the PXIe-5644/5645/5646. Refer to the specifications document for your device for more information about instantaneous bandwidth.

**PXIe-5840/5841**—Your maximum allowed instantaneous bandwidth depends on the downconverter center frequency you use. Refer to the *PXIe-5840 Specifications* for more information about instantaneous bandwidth. Set this attribute to select different device instantaneous bandwidths for a given downconverter center frequency. The device instantaneous bandwidth that you select is greater than or equal to the requested instantaneous bandwidth. If this attribute is not set, NI-RFSA uses the maximum allowed instantaneous bandwidth.

**Default Value**: N/A 

**Supported Devices**: PXI-5600, PXIe-5601/5603/5605/5606 (external digitizer mode), PXIe-5644/5645/5646, PXI-5661, PXIe-5663/5663E/5665/5667/5668, PXIe-5693/5694, PXIe-5820/5830/5831/5832/5840/5841

**Related Topics**

PXIe-5830 Frequency and Bandwidth Selection

PXIe-5831/5832 Frequency and Bandwidth Selection

PXIe-5841 Frequency and Bandwidth Selection
# IQ

# **NIRFSA\_ATTR\_IQ\_CARRIER\_FREQUENCY**
## **Specific Attribute** 

|**Data<br>type**|**Access**|**High Level Functions**|
| :- | :- | :- |
|ViReal64|R/W|[niRFSA_ConfigureIQCarrierFrequency](#chmtopic10)|
## **Description**
Specifies the expected carrier frequency of the incoming signal for demodulation. The NI-RFSA device tunes to this frequency. NI-RFSA may coerce this value based on hardware settings and the RF downconverter specifications.

|![Note](Aspose.Words.b68c45c1-2828-4bd2-98fb-cbcc2a3c1c10.001.png)|**Note**  For the PXIe-5645, this attribute is ignored if you are using the I/Q ports.|
| :- | :- |
**Units**: hertz (Hz) 

**Default Values**:

**PXIe-5644/5645/5646, PXIe-5840/5841**: 1 GHz 

**PXIe-5820**: 0 Hz 

**PXIe-5830/5831/5832**: 6.5 GHz

**All other devices**: 100 MHz 

**Supported Devices**: PXIe-5644/5645/5646, PXI-5661, PXIe-5663/5663E/5665/5667/5668, PXIe-5820/5830/5831/5832/5840/5841

**Related Topics**

Carrier Wave

I/Q Modulation
# **NIRFSA\_ATTR\_SIGNAL\_BANDWIDTH**
## **Specific Attribute**

|**Data<br>type**|**Access**|**High Level Functions**|
| :- | :- | :- |
|ViReal64|R/W|None|
## **Description**
Specifies the bandwidth of the input signal around the [I/Q carrier frequency](#chmtopic207). This value must be less than or equal to (0.8 × [I/Q rate](#chmtopic209)).

NI-RFSA defines *signal bandwidth* as twice the maximum I/Q signal deviation from 0 Hz. Usually, the baseband signal center frequency is 0 Hz. In such cases, the signal bandwidth is simply the baseband signal's minimum frequency subtracted from its maximum frequency, or *f*max - *f*min. 

If you do not set this attribute, NI-RFSA uses the maximum available signal bandwidth. Depending on your device settings, setting this attribute enables certain optimizations. Based on the specified signal bandwidth, NI-RFSA decides the minimum equalized bandwidth and equalizer gain.

|![Note](Aspose.Words.b68c45c1-2828-4bd2-98fb-cbcc2a3c1c10.001.png)|**Note**  You must set this attribute to enable the [NIRFSA_ATTR_DOWNCONVERTER_FREQUENCY_OFFSET_MODE](#chmtopic239) attribute.|
| :- | :- |
Ensure you set the signal bandwidth wide enough to encompass all significant anticipated input power. In cases where NI-RFSA optimizes the input gain based on the signal bandwidth, significant input power outside the signal bandwidth can lead to clipping and associated overflow warnings if you do not have enough margin in your [reference level.](#chmtopic150)

**Units**: Hz

**Default Value**: 0 Hz

**Supported Devices:** PXIe-5820/5830/5831/5832/5840/5841

**Related Topics**

PXIe-5830 Frequency and Bandwidth Selection

PXIe-5831/5832 Frequency and Bandwidth Selection

PXIe-5841 Frequency and Bandwidth Selection
# **NIRFSA\_ATTR\_IQ\_RATE**
## **Specific Attribute** 

|**Data<br>type**|**Access**|**High Level Functions**|
| :- | :- | :- |
|ViReal64|R/W|[niRFSA_ConfigureIQRate](#chmtopic11)|
## **Description**
Specifies the I/Q rate for the acquisition. The value is expressed in samples per second (S/s). 

Refer to the [NIRFSA_ATTR_DEVICE_INSTANTANEOUS_BANDWIDTH](#chmtopic206) attribute for more information about device specific instantaneous bandwidth limits. You can also refer to the *NI PXIe-5665 Specifications* for more information about instantaneous bandwidth device specifications.

|![Note](Aspose.Words.b68c45c1-2828-4bd2-98fb-cbcc2a3c1c10.001.png)|<p>**Note**  For the PXIe-5663/5663E/5665/5667/5668, NI-RFSA enables dithering by default. At I/Q rates above 50 MS/s, the dither noise can affect phase coherency performance and leak into the lower frequencies and the upper frequencies of the IF passband. Refer to the [NIRFSA_ATTR_DIGITIZER_DITHER_ENABLED](#chmtopic183) attribute for more information about dithering. </p><p>For the PXIe-5663/5663E/5665/5667, when you set the [NIRFSA_ATTR_DIGITIZER_SAMPLE_CLOCK_TIMEBASE_SOURCE](#chmtopic247) attribute to NIRFSA\_VAL\_ONBOARD\_CLOCK\_STR, the downconverter instantaneous bandwidth is greater than or equal to the coerced I/Q rate times 0.8. For the PXIe-5665, the actual signal bandwidth is further limited by the combination of the chosen IF filter and anti-aliasing filter.</p>|
| :- | :- |
**PXI-5661—**You should not need to configure an I/Q rate higher than 25 megasamples per second (MS/s) because the PXI-5600 RF downconverter bandwidth is 20 MHz. If you configure a higher I/Q rate, you may see aliasing effects at negative frequencies because the IF frequency of the PXI-5600 is 15 MHz.

**PXIe-5663/5663E—**Your maximum allowed instantaneous bandwidth depends on the I/Q carrier frequency you use. Refer to the PXIe-5601 RF downconverter overview for more information about instantaneous bandwidth.

**PXIe-5665—**Your maximum allowed instantaneous bandwidth depends on the downconverter center frequency if you have enabled the preselector (YIG-tuned filter).

**PXIe-5667**—Your maximum allowed instantaneous bandwidth depends on the selected [RF preselector filter](#chmtopic193) and whether the preselector on the [RF downconverter](#chmtopic191) is enabled.

**PXIe-5668—**Your maximum allowed instantaneous bandwidth depends on the downconverter center frequency you use and whether or not you enable the highpass filter or preselector (YIG-tuned filter).

**Units**: S/s

**Default Value**: 1 MHz 

**Supported Devices**: PXIe-5644/5645/5646, PXI-5661, PXIe-5663/5663E/5665/5667/5668, PXIe-5820/5830/5831/5832/5840/5841

**Related Topics**

I/Q Modulation
# **NIRFSA\_ATTR\_NUMBER\_OF\_SAMPLES\_IS\_FINITE**
## **Specific Attribute** 

|**Data<br>type**|**Access**|**High Level Functions**|
| :- | :- | :- |
|ViBoolean|R/W|[niRFSA_ConfigureNumberOfSamples](#chmtopic12)|
## **Description**
Specifies whether the device acquires a finite number of samples or acquires continuously.

**Defined Values:**


|VI\_TRUE|Acquire a finite number of samples.|
| :- | :- |
|VI\_FALSE|Acquire continuously until you abort the acquisition.|
**Default Value**: VI\_TRUE

**Supported Devices**: PXIe-5644/5645/5646, PXI-5661, PXIe-5663/5663E/5665/5667/5668, PXIe-5820/5830/5831/5832/5840/5841

**Related Topics**

I/Q Modulation
# **NIRFSA\_ATTR\_NUMBER\_OF\_SAMPLES**
## **Specific Attribute** 

|**Data<br>type**|**Access**|**High Level Functions**|
| :- | :- | :- |
|ViInt64|R/W|[niRFSA_ConfigureNumberOfSamples](#chmtopic12)|
## **Description**
Specifies the number of samples to acquire. This attribute is valid only if the [NIRFSA_ATTR_NUM_SAMPLES_IS_FINITE](#chmtopic212) attribute is set to VI\_TRUE.

**Default Value**: 1,000 

**Supported Devices**: PXIe-5644/5645/5646, PXI-5661, PXIe-5663/5663E/5665/5667/5668, PXIe-5820/5830/5831/5832/5840/5841

**Related Topics**

I/Q Modulation
# **NIRFSA\_ATTR\_NUMBER\_OF\_RECORDS\_IS\_FINITE**
## **Specific Attribute** 

|**Data<br>type**|**Access**|**High Level Functions**|
| :- | :- | :- |
|ViBoolean|R/W|[niRFSA_ConfigureNumberOfRecords](#chmtopic13)|
## **Description**
Specifies whether the device stops after acquiring the specified number of records or acquires records continuously.

**Defined Values:**


|VI\_TRUE|Acquire a finite number of records.|
| :- | :- |
|VI\_FALSE|Acquire records continuously until you abort the acquisition.|
**Default Value**: VI\_TRUE

**Supported Devices**: PXIe-5644/5645/5646, PXI-5661, PXIe-5663/5663E/5665/5667/5668, PXIe-5820/5830/5831/5832/5840/5841

**Related Topics**

I/Q Modulation
# **NIRFSA\_ATTR\_ALLOW\_MORE\_RECORDS\_THAN\_MEMORY**
## **Specific Attribute** 

|**Data<br>type**|**Access**|**High Level Functions**|
| :- | :- | :- |
|ViBoolean|R/W|None|
## **Description**
Specifies whether to allow the device to acquire more records than can fit in the device memory of the PXIe-5622/5624.

|![Note](Aspose.Words.b68c45c1-2828-4bd2-98fb-cbcc2a3c1c10.001.png)|**Note**  If you set the attribute to FALSE and attempt to acquire more records than can fit into the PXIe-5622/5624 device memory, NI-RFSA returns an error. If this attribute is set to TRUE, NI-RFSA returns an error only in the event of an acquisition buffer overflow.|
| :- | :- |


|![Note](Aspose.Words.b68c45c1-2828-4bd2-98fb-cbcc2a3c1c10.001.png)|**Note**  This attribute is always set to VI\_TRUE for the PXIe-5644/5645/5646 and PXIe-5820/5830/5831/5832/5840/5841.|
| :- | :- |
**Defined Values:**


|VI\_TRUE|Allows acquisition of more records than fit in device memory.|
| :- | :- |
|VI\_FALSE|Does not allow acquisitions of more records than fit in device memory.|
**Default Value**: VI\_FALSE

**Supported Devices**: PXIe-5644/5645/5646, PXI-5661, PXIe-5663/5663E/5665/5667/5668, PXIe-5820/5830/5831/5832/5840/5841
# **NIRFSA\_ATTR\_NUMBER\_OF\_RECORDS**
## **Specific Attribute** 

|**Data<br>type**|**Access**|**High Level Functions**|
| :- | :- | :- |
|ViInt64|R/W|[niRFSA_ConfigureNumberOfRecords](#chmtopic13)|
## **Description**
Specifies the number of records to acquire if the [NIRFSA_ATTR_NUM_RECORDS_IS_FINITE](#chmtopic212) attribute is set to VI\_TRUE.

**Default Value**: 1 

**Supported Devices**: PXIe-5644/5645/5646, PXI-5661, PXIe-5663/5663E/5665/5667/5668, PXIe-5820/5830/5831/5832/5840/5841

**Related Topics**

I/Q Modulation
# **NIRFSA\_ATTR\_PHASE\_OFFSET**
## **Specific Attribute** 

|**Data<br>type**|**Access**|**High Level Functions**|
| :- | :- | :- |
|ViReal64|R/W|None|
## **Description**
Specifies the offset to apply to the initial I and Q phases.

**Valid Values**: –180 to 180

**Default Value**: 0 

**Supported Devices**: PXIe-5644/5645/5646, PXI-5661, PXIe-5663/5663E/5665/5667/5668, PXIe-5820/5830/5831/5832/5840/5841
# IQ Advanced

# **NIRFSA\_ATTR\_CONTIGUOUS\_MULTIRECORD**
## **Specific Attribute** 

|**Data<br>type**|**Access**|**High Level Functions**|
| :- | :- | :- |
|ViInt32|R/W|None|
## **Description**
This attribute is not for customer use.
# Spectrum

# **NIRFSA\_ATTR\_SPECTRUM\_CENTER\_FREQUENCY**
## **Specific Attribute** 

|**Data<br>type**|**Access**|**High Level Functions**|
| :- | :- | :- |
|ViReal64|R/W|[niRFSA_ConfigureSpectrumFrequencyCenterSpan](#chmtopic15)|
## **Description**
Specifies the center frequency in a spectrum acquisition. The value is expressed in hertz (Hz). An acquisition consists of a span of data surrounding the center frequency.

|![Note](Aspose.Words.b68c45c1-2828-4bd2-98fb-cbcc2a3c1c10.001.png)|**Note**  Use this attribute to tune the downconverter when using external digitizer mode. |
| :- | :- |
**Units**: hertz (Hz)

**Default Values**: 

**PXIe-5694**: 193.6 MHz

**PXIe-5820**: 0 Hz 

**PXIe-5830/5831/5832**: 6.5 GHz 

**All other devices**: 1 GHz 

**Supported Devices**: PXI-5600, PXIe-5601/5603/5605/5606 (external digitizer mode), PXIe-5644/5645/5646, PXI-5661, PXIe-5663/5663E/5665/5667/5668, PXIe-5693/5694/5698, PXIe-5820/5830/5831/5832/5840/5841
# **NIRFSA\_ATTR\_SPECTRUM\_SPAN**
## **Specific Attribute** 

|**Data<br>type**|**Access**|**High Level Functions**|
| :- | :- | :- |
|ViReal64|R/W|[niRFSA_ConfigureSpectrumFrequencyCenterSpan](#chmtopic15)|
## **Description**
Specifies the frequency range of the computed spectrum in hertz (Hz). For example, if you specify a center frequency of 1 GHz and a span of 100 MHz, the spectrum ranges from 950 MHz to 1,050 MHz after zoom processing. This value may be coerced based on hardware settings and RF downconverter specifications.

NI-RFSA performs multispan acquisitions by dividing the total requested span into equally sized subspans based on the device instantaneous bandwidth at the range of frequencies you specify. NI-RFSA combines these subspans to yield a multispan acquisition. You can use the [NIRFSA_ATTR_FFT_WIDTH](#chmtopic230) attribute to improve amplitude accuracy and avoid unwanted effects such as filter roll-off and spurs across the span you select.

|![](Aspose.Words.b68c45c1-2828-4bd2-98fb-cbcc2a3c1c10.001.png)|**Note**  If you configure the spectrum span to a value larger than the hardware instantaneous bandwidth, NI-RFSA performs multiple acquisitions and combines them into a spectrum of the size you requested.|
| :- | :- |


|![Note](Aspose.Words.b68c45c1-2828-4bd2-98fb-cbcc2a3c1c10.001.png)|**Note**   For the PXIe-5663/5663E/5665/5667/5668, NI-RFSA enables dithering by default. The dither noise can appear in your passband and affect measurements. Refer to the [NIRFSA_ATTR_DIGITIZER_DITHER_ENABLED](#chmtopic183) attribute for more information about dithering.|
| :- | :- |
**PXIe-5663/5663E**—NI-RFSA does not support multispan acquisitions from frequency ranges that correspond with different instantaneous bandwidths. For example, you cannot configure a multispan acquisition that acquires one span from 110 MHz to 120 MHz and a second from 120 MHz to 130 MHz because the instantaneous bandwidth for frequencies above 120 MHz is different than instantaneous bandwidth for frequencies less than 120 MHz, which are 20 MHz and 10 MHz respectively. 

**PXIe-5665 (14 GHz)/5667 (7 GHz)**—If you enable the downconverter preselector filter, the device instantaneous bandwidth is only a typical specification. 

**Default Value**: 10 MHz 

**Supported Devices**: PXIe-5644/5645/5646, PXI-5661, PXIe-5663/5663E/5665/5667/5668, PXIe-5820/5840/5841
# **NIRFSA\_ATTR\_POWER\_SPECTRUM\_UNITS**
## **Specific Attribute** 

|**Data<br>type**|**Access**|**High Level Functions**|
| :- | :- | :- |
|ViInt32|R/W|None|
## **Description**
Specifies the units of the power spectrum.

**Defined Values:** 

|NIRFSA\_VAL\_DBM (200)|Units are dB with reference to 1 milliwatt.|
| :- | :- |
|NIRFSA\_VAL\_VOLTS\_SQUARED (201)|Units are in volts squared.|
|NIRFSA\_VAL\_DBMV (202)|Units are dB with reference to 1 millivolt.|
|NIRFSA\_VAL\_DBUV (203)|Units are dB with reference to 1 microvolt.|
|NIRFSA\_VAL\_VOLTS (204)|Units are in volts.|
|NIRFSA\_VAL\_WATTS (205)|Units are in watts.|
**Default Value**: NIRFSA\_VAL\_DBM

**Supported Devices**: PXIe-5644/5645/5646, PXI-5661, PXIe-5663/5663E/5665/5667/5668, PXIe-5820/5830/5831/5832/5840/5841
# **NIRFSA\_ATTR\_RESOLUTION\_BANDWIDTH**
## **Specific Attribute** 

|**Data<br>type**|**Access**|**High Level Functions**|
| :- | :- | :- |
|ViReal64|R/W|[niRFSA_ConfigureResolutionBandwidth](#chmtopic17)|
## **Description**
Specifies the resolution along the x-axis of the spectrum. NI-RFSA uses the resolution bandwidth value to determine the acquisition size. If specified, the [NIRFSA_ATTR_NUMBER_OF_SPECTRAL_LINES](#chmtopic222) attribute value overrides this value.

**Units**: hertz (Hz)

**Default Value**: 100 kHz 

**Supported Devices**: PXIe-5644/5645/5646, PXI-5661, PXIe-5663/5663E/5665/5667/5668, PXIe-5820/5830/5831/5832/5840/5841
# **NIRFSA\_ATTR\_RESOLUTION\_BANDWIDTH\_TYPE**
## **Specific Attribute** 

|**Data<br>type**|**Access**|**High Level Functions**|
| :- | :- | :- |
|ViInt32|R/W|None|
## **Description**
Specifies how the [NIRFSA_ATTR_RESOLUTION_BANDWIDTH](#chmtopic220) attribute is expressed.

**Defined Values:**


|NIRFSA\_VAL\_RBW\_3DB (300)|Defines the resolution bandwidth (RBW) in terms of the 3 dB bandwidth of the window specified by the [NIRFSA_ATTR_FFT_WINDOW_TYPE](#chmtopic225) attribute.|
| :- | :- |
|NIRFSA\_VAL\_RBW\_6DB (301)|Defines the RBW in terms of the 6 dB bandwidth of the window specified by the [NIRFSA_ATTR_FFT_WINDOW_TYPE](#chmtopic225) attribute.|
|NIRFSA\_VAL\_RBW\_BIN\_WIDTH (302)|Defines the RBW in terms of the display resolution, which is the ratio of the sampling frequency to the number of samples that you acquire.|
|NIRFSA\_VAL\_RBW\_ENBW (303)|Defines the RBW in terms of the equivalent noise bandwidth (ENBW) of the window specified by the [NIRFSA_ATTR_FFT_WINDOW_TYPE](#chmtopic225) attribute.|
**Default Value**: NIRFSA\_VAL\_RBW\_3DB

**Supported Devices**: PXIe-5644/5645/5646, PXI-5661, PXIe-5663/5663E/5665/5667/5668, PXIe-5820/5830/5831/5832/5840/5841
# **NIRFSA\_ATTR\_NUMBER\_OF\_SPECTRAL\_LINES**
## **Specific Attribute** 

|**Data<br>type**|**Access**|**High Level Functions**|
| :- | :- | :- |
|ViInt32|R/W|None|
## **Description**
Specifies the number of spectral lines expected with the current power spectrum configuration. If you do not configure this attribute, NI-RFSA selects an appropriate value based on the [NIRFSA_ATTR_RESOLUTION_BANDWIDTH](#chmtopic220) attribute. If you configure this attribute, NI-RFSA coerces the [NIRFSA_ATTR_RESOLUTION_BANDWIDTH](#chmtopic220) value based on the number of spectral lines requested and the value of the [NIRFSA_ATTR_SPECTRUM_SPAN](#chmtopic218) attribute.

**Default Value**: N/A 

**Supported Devices**: PXIe-5644/5645/5646, PXI-5661, PXIe-5663/5663E/5665/5667/5668, PXIe-5820/5830/5831/5832/5840/5841
# **NIRFSA\_ATTR\_SPECTRUM\_AVERAGING\_MODE**
## **Specific Attribute** 

|**Data<br>type**|**Access**|**High Level Functions**|
| :- | :- | :- |
|ViInt32|R/W|None|
## **Description**
Specifies the averaging mode for the spectrum acquisition.

**Defined Values:**


|NIRFSA\_VAL\_NO\_AVERAGING (400)|Configures NI-RFSA to perform no averaging on acquisitions.|
| :- | :- |
|NIRFSA\_VAL\_RMS\_AVERAGING (401)|Configures NI-RFSA for root-mean-square (RMS) averaging. RMS averaging reduces signal fluctuations but not the noise floor. RMS averaging averages the energy, or power, of the signal. This averaging prevents noise floor reduction and gives averaged RMS quantities of single-channel measurements zero phase. RMS averaging for dual-channel measurements preserves important phase information.|
|NIRFSA\_VAL\_VECTOR\_AVERAGING (402)|Configures NI-RFSA for vector averaging. Vector averaging reduces noise from synchronous signals. Vector averaging computes the average of complex quantities directly, which means that it allows separate averaging for real and imaginary parts. Complex averaging such as vector averaging reduces noise and usually requires a trigger to improve block-to-block phase coherence.|
|NIRFSA\_VAL\_PEAK\_HOLD\_AVERAGING (403)|Configures NI-RFSA for peak-hold averaging. Peak-hold averaging retains the RMS peak levels of the averaged quantities. The peak-hold averaging process performs peak-hold at each frequency bin separately to retain peak RMS levels from one FFT record to the next.|
**Default Value**: NIRFSA\_VAL\_NO\_AVERAGING

**Supported Devices**: PXIe-5644/5645/5646, PXI-5661, PXIe-5663/5663E/5665/5667/5668, PXIe-5820/5830/5831/5832/5840/5841
# **NIRFSA\_ATTR\_SPECTRUM\_NUMBER\_OF\_AVERAGES**
## **Specific Attribute** 

|**Data<br>type**|**Access**|**High Level Functions**|
| :- | :- | :- |
|ViInt32|R/W|None|
## **Description**
Specifies the number of acquisitions to average. The averaging process returns the final result after the number of averages is complete.

**Default Value**: 10 

**Supported Devices**: PXIe-5644/5645/5646, PXI-5661, PXIe-5663/5663E/5665/5667/5668, PXIe-5820/5830/5831/5832/5840/5841
# **NIRFSA\_ATTR\_FFT\_WINDOW\_TYPE**
## **Specific Attribute**

|**Data<br>type**|**Access**|**High Level Functions**|
| :- | :- | :- |
|ViInt32|R/W|None|
## **Description**
Specifies the time-domain window type.

**Defined Values:**


|NIRFSA\_VAL\_UNIFORM (500)|No window is applied.|
| :- | :- |
|NIRFSA\_VAL\_HANNING (501)|<p>The Hanning window is useful for analyzing transients longer than the time duration of the window, and also for general-purpose applications. A Hanning window is applied to the waveform using the following equation: </p><p>*y*[*i*] = 0.5 × *x*[*i*] × [1–cos(*w*)]</p><p>where *w* = (2![](Aspose.Words.b68c45c1-2828-4bd2-98fb-cbcc2a3c1c10.002.png))*i*/*n* and *n* = waveform size.</p>|
|NIRFSA\_VAL\_HAMMING (502)|<p>A Hamming window is applied to the waveform using the following equation: </p><p>*y*[*i*] = *x*[*i*] × [0.54 – 0.46cos(*w*)]</p><p>where *w* = (2![](Aspose.Words.b68c45c1-2828-4bd2-98fb-cbcc2a3c1c10.002.png))*i*/*n* and *n* = the waveform size.</p>|

|![Note](Aspose.Words.b68c45c1-2828-4bd2-98fb-cbcc2a3c1c10.001.png)|**Note**  Hanning and Hamming windows are somewhat similar. However, in the time domain, the Hamming window does not get as close to zero near the edges as does the Hanning window.|
| :- | :- |

| :- | :- |
|NIRFSA\_VAL\_BLACKMAN\_HARRIS (503)|<p>A Blackman-Harris window is applied to the waveform using the following equation: </p><p>*y*[*i*] = *x*[*i*] × [0.42323 – 0.49755cos(*w*) + 0.07922cos(2*w*)]</p><p>where *w* = (2![](Aspose.Words.b68c45c1-2828-4bd2-98fb-cbcc2a3c1c10.002.png))*i*/*n* and *n* = the waveform size.</p>|
|NIRFSA\_VAL\_EXACT\_BLACKMAN (504)|<p>An Exact Blackman window is applied to the waveform using the following equation:</p><p>*y*[*i*] = *x*[*i*] × [*a*0 – *a*1cos(*w*) + a2cos(2*w*)]</p><p>where   *w* = (2![](Aspose.Words.b68c45c1-2828-4bd2-98fb-cbcc2a3c1c10.002.png))*i*/*n*</p><p>*n* = the waveform size</p><p>*a*0 = 7938/18608</p><p>*a*1 = 9240/18608</p><p>*a*2 = 1430/18608</p>|
|NIRFSA\_VAL\_BLACKMAN (505)|<p>A Blackman window is useful for analyzing transient signals, and provides similar windowing to Hanning and Hamming windows but adds one additional cosine term to reduce ripple. A Blackman window is applied to the waveform using the following equation:</p><p>*y*[*i*] = x[*i*] × [0.42 – 0.50cos(*w*) + 0.08cos(2*w*)]</p><p>where *w* = (2![](Aspose.Words.b68c45c1-2828-4bd2-98fb-cbcc2a3c1c10.002.png))*i*/*n* and *n* = the waveform size.</p>|
|NIRFSA\_VAL\_FLAT\_TOP (506)|<p>The fifth-order Flat Top window has the best amplitude accuracy of all the window functions. The increased amplitude accuracy (±0.02 dB for signals exactly between integral cycles) is at the expense of frequency selectivity. The Flat Top window is most useful in accurately measuring the amplitude of single frequency components with little nearby spectral energy in the signal.</p><p>A fifth-order Flat Top window is applied to the waveform using the following equation:</p><p>*y*[*i*] = x[*i*] × [*a*0 – *a*1cos(*w*) + *a*2cos(2*w*) – *a*3cos(3*w*) + *a*4cos(4*w*)]</p><p>where   *w* = (2![](Aspose.Words.b68c45c1-2828-4bd2-98fb-cbcc2a3c1c10.002.png))*i*/*n*</p><p>*n* is the waveform size</p><p>*a*0 = 0.215578948</p><p>*a*1 = 0.41663158</p><p>*a*2 = 0.277263158</p><p>*a*3 = 0.083578947</p><p>*a*4 = 0.006947368.</p>|
|NIRFSA\_VAL\_4\_TERM\_BLACKMAN\_HARRIS (507)|<p>A 4-term Blackman-Harris window is a general purpose window; it has side-lobe rejection in the upper 90 dB, with moderately wide side lobe. A 4-term Blackman Harris window is applied to the waveform using the following equation:</p><p>*w*(*i*) = x[*i*] × [*a*0 – *a*1cos(*w*) + *a*2cos(2*w*) – *a*3cos(3*w*)]</p><p>where *w* = (2![](Aspose.Words.b68c45c1-2828-4bd2-98fb-cbcc2a3c1c10.002.png)*i*)/*N*</p><p>*N* is the waveform size</p><p>*a*0 = 0.35875</p><p>*a*1 = 0.48829</p><p>*a*2 = 0.14128</p><p>*a*3 = 0.01168</p>|
|NIRFSA\_VAL\_7\_TERM\_BLACKMAN\_HARRIS (508)|<p>A 7-term Blackman-Harris window has the highest dynamic range; it is ideal for signal-to-noise ratio applications. A 7-term Blackman Harris window is applied to the waveform using the following equation:</p><p>*y*[*i*] = x[*i*] × [*a*0 – *a*1cos(*w*) + *a*2cos(2*w*) – *a*3cos(3*w*) + *a*4cos(4*w*) – *a*5cos(5*w*) + *a*6cos(6*w*)]</p><p>where   *w* = (2![](Aspose.Words.b68c45c1-2828-4bd2-98fb-cbcc2a3c1c10.002.png))*i*/*n*</p><p>*n* is the waveform size</p><p>*a*0 = 0.27105140069342</p><p>*a*1 = 0.43329793923448</p><p>*a*2 = 0.21812299954311</p><p>*a*3 = 0.06592544638803</p><p>*a*4 = 0.01081174209837</p><p>*a*5 = 0.00077658482522</p><p>*a*6 = 0.00001388721735.</p>|
|NIRFSA\_VAL\_LOW\_SIDE\_LOBE (509)|<p>The Low Side Lobe window further reduces the size of the main lobe. The following equation defines the Low Side Lobe window.</p><p>![](Aspose.Words.b68c45c1-2828-4bd2-98fb-cbcc2a3c1c10.003.png)</p><p>where   *N* is the length of window</p><p>*w* = (2![](Aspose.Words.b68c45c1-2828-4bd2-98fb-cbcc2a3c1c10.002.png)*n*)/*N*</p><p>a0 = 0.323215218</p><p>a1 = 0.471492057</p><p>a2 = 0.17553428</p><p>a3 = 0.028497078</p><p>a4 = 0.001261367</p>|
|NIRFSA\_VAL\_GAUSSIAN (510)|<p>A Gaussian window is applied to the waveform using the following equation:</p><p>*y*[*i*] = *x*[*i*] × *e*((-0.5(*i* - (*N*-1)/0.5) / (*σ*(*N*-1)/0.5))</p><p>where *N* is the length of the window and *σ* ≤ 0.5</p><p> </p>|
|NIRFSA\_VAL\_KAISER\_BESSEL (511)|<p>A Kaiser-Bessel window is applied to the waveform using the following equation:</p><p>*y*[*i*] = *x*[*i*] × I0 × (*π* × *α*(1 - (2*i*/ (*N*-1)-1)2)0.5) / (I0 × *π* × *α*)</p><p>where *i* ≥ 0 and *i* ≤ *N*-1</p><p>*N* is the length of the window</p><p>*π* determines the shape of the window</p><p>I0 is the zeroth order Modified Bessel function of the first kind</p><p> </p>|
**Default Values**:

**PXIe-5644/5645/5646, PXI-5661, PXIe-5663/5663E/5665/5668, PXIe-5820/5830/5831/5832/5840/5841**: NIRFSA\_VAL\_7\_TERM\_BLACKMAN\_HARRIS

**PXIe-5667**: NIRFSA\_VAL\_4\_TERM\_BLACKMAN\_HARRIS

**Supported Devices**: PXIe-5644/5645/5646, PXI-5661, PXIe-5663/5663E/5665/5668, PXIe-5820/5830/5831/5832/5840/5841

**Related Topics**

Resolution Bandwidth
# **NIRFSA\_ATTR\_FFT\_WINDOW\_SHAPE\_FACTOR**
## **Specific Attribute** 

|**Data<br>type**|**Access**|**High Level Functions**|
| :- | :- | :- |
|ViReal64|RO|None|
## **Description**
Returns the shape factor of the window used in the fast Fourier transform (FFT). The window shape factor is defined as the ratio of the 60 dB to 6 dB bandwidths.

The following table shows the shape factor for each NI-RFSA FFT window type.

|**Window Type**|**Shape Factor**|
| :-: | :-: |
|Uniform|1.57:1|
|Hanning|1.94:1|
|Hamming|2.13:1|
|Exact Blackman|2.52:1|
|Flat Top|2.0:1|
|4-term Blackman-Harris|2.5:1|
|7-term Blackman-Harris|4.1:1|
|Low Side Lobe|2.78:1|
|Gaussian|2.3:1|
|Kaiser Bessel|2.55:1|
**Default Value**: N/A 

**Supported Devices**: PXI-5661, PXIe-5663/5663E/5665/5667/5668, PXIe-5820/5840/5841
# **NIRFSA\_ATTR\_FFT\_WINDOW\_SIZE**
## **Specific Attribute** 

|**Data<br>type**|**Access**|**High Level Functions**|
| :- | :- | :- |
|ViInt32|RO|None|
## **Description**
Returns the size of the window used in the fast Fourier transform (FFT), in terms of the number of samples in the window.

**Default Value**: N/A

**Supported Devices**: PXIe-5644/5645/5646, PXI-5661, PXIe-5663/5663E/5665/5667/5668, PXIe-5820/5830/5831/5832/5840/5841
# **NIRFSA\_ATTR\_FFT\_SIZE**
## **Specific Attribute** 

|**Data<br>type**|**Access**|**High Level Functions**|
| :- | :- | :- |
|ViInt32|RO|None|
## **Description**
Returns the size of the fast Fourier transform (FFT).

**Default Value**: N/A 

**Supported Devices**: PXIe-5644/5645/5646, PXI-5661, PXIe-5663/5663E/5665/5667/5668, PXIe-5820/5830/5831/5832/5840/5841
# **NIRFSA\_ATTR\_SPECTRUM\_OSP\_SAMPLING\_RATIO**
## **Specific Attribute** 

|**Data<br>type**|**Access**|**High Level Functions**|
| :- | :- | :- |
|ViReal64|R/W|None|
## **Description**
Specifies the oversampling ratio used by the digitizer onboard signal processing (OSP) when you are in spectrum acquisition mode. This attribute allows you to acquire a larger bandwidth in hardware and reduce that bandwidth in software, decreasing the possibility of hardware data path overflows.

**PXIe-5644/5645/5646**—The only valid value for this attribute is 1.

**Default Value**: 1.0 

**Supported Devices**: PXIe-5644/5645/5646, PXI-5661, PXIe-5663/5663E/5665/5667/5668, PXIe-5820/5830/5831/5832/5840/5841
# **NIRFSA\_ATTR\_FFT\_WIDTH**
## **Specific Attribute** 

|**Data<br>type**|**Access**|**High Level Functions**|
| :- | :- | :- |
|ViReal64|R/W|None|
## **Description**
Specifies the FFT width of the device. The FFT width is the effective bandwidth of the signal path during each signal acquisition. 

|![](Aspose.Words.b68c45c1-2828-4bd2-98fb-cbcc2a3c1c10.001.png)|**Note**  The maximum FFT width when using the PXIe-5622 is constrained to 50 MHz or 25 MHz, depending on the digitizer option you purchased. The maximum FFT width when using thing PXIe-5624 is constrained to 400 MHz or 765 MHz, depending on the digitizer configuration.|
| :- | :- |


|![](Aspose.Words.b68c45c1-2828-4bd2-98fb-cbcc2a3c1c10.001.png)|**Note**  You can use the NIRFSA\_ATTR\_FFT\_WIDTH attribute with in-band retuning. For more information about in-band retuning, refer to the [NIRFSA_ATTR_DOWNCONVERTER_CENTER_FREQUENCY](#chmtopic240) attribute.|
| :- | :- |
NI-RFSA treats the *device instantaneous bandwidth* as the effective real-time bandwidth of the signal path. The *span* specifies the frequency range of the computed spectrum. An RF vector signal analyzer can acquire a bandwidth only within the device instantaneous bandwidth frequency. If the span you choose is greater than the device instantaneous bandwidth, NI-RFSA obtains multiple acquisitions and combines them into a single spectrum. By specifying the FFT width, you can control the specific bandwidth obtained in each signal acquisition. If you read the NIRFSA\_ATTR\_FFT\_WIDTH attribute without setting it, NI-RFSA returns the value of the [NIRFSA_ATTR_DEVICE_INSTANTANEOUS_BANDWIDTH](#chmtopic206) attribute.

**Valid Values**:

The lower limit for all FFT width supported devices using the PXIe-5622 IF digitizer is 7.325 kHz. The lower limit for all FFT width supported devices using the PXIe-5624 IF digitizer is 400 MHz or 800 MHz, depending on the FPGA image that is downloaded upon opening the session to the PXIe-5624 IF digitizer.

**PXIe-5663/5663E**—The FFT width upper limit for the PXIe-5663/5663E depends on the downconverter center frequency and on the module revision of the PXIe-5601 as illustrated in the following table. Refer to the Identifying Module Revision topic for more information about determining which revision of the PXIe-5601 RF downconverter you have installed. 

|**Downconverter Center Frequency**|**PXIe-5601 Instantaneous Bandwidth**|**FFT Width Upper Limit**|
| :-: | :-: | :-: |
|10 MHz to <120 MHz|10 MHz|10 MHz (Revision E), 20 MHz\* (Revision G or later)|
|120 MHz to <330 MHz|20 MHz|20 MHz (Revision E), 30 MHz\* (Revision G or later)|
|330 MHz to <6.6 GHz|50 MHz|50 MHz|
|\*National Instruments does not guarantee device specifications if you set the NIRFSA\_ATTR\_FFT\_WIDTH attribute greater than the warranted instantaneous bandwidth specification.|||
**PXIe-5665/5667/5668**—The upper limit of the FFT width is the maximum device instantaneous bandwidth. 

|![Note](Aspose.Words.b68c45c1-2828-4bd2-98fb-cbcc2a3c1c10.001.png)|<p>**Note**  If you do not set the [NIRFSA_ATTR_DEVICE_INSTANTANEOUS_BANDWIDTH](#chmtopic206) attribute, NI-RFSA determines the appropriate IF filter to use based on the value that you set for the FFT width and your specific device. Refer to the following tables to determine which IF filter corresponds to each FFT width frequency range for your device. </p><p>If you set the NIRFSA\_ATTR\_DEVICE\_INSTANTANEOUS\_BANDWIDTH attribute, NI-RFSA selects the appropriate IF filter based on the NIRFSA\_ATTR\_DEVICE\_INSTANTANEOUS\_BANDWIDTH attribute and the NIRFSA\_ATTR\_FFT\_WIDTH attribute determines how much bandwidth of that filter is used during acquisition. Refer to the NIRFSA\_ATTR\_DEVICE\_INSTANTANEOUS\_BANDWIDTH attribute to determine which IF filter corresponds to the NIRFSA\_ATTR\_DEVICE\_INSTANTANEOUS\_BANDWIDTH attribute setting.</p><p><br></p>|
| :- | :- |

|**Device** |**NIRFSA\_ATTR\_FFT\_WIDTH Attribute Value Frequency Range**|**IF Filter**|
| :-: | :-: | :-: |
|PXIe-5603/5665 (3.6 GHz)|≤300 kHz|300 kHz IF filter|
||>300 kHz and ≤5 MHz|Through IF filter|
||>5 MHz|Through IF filter|
|PXIe-5605/5665 (14 GHz)|≤300 kHz|300 kHz IF filter|
||>300 kHz and ≤5 MHz|5 MHz IF filter|
||>5 MHz|Through IF filter|
|PXIe-5667|≤30 kHz ([NIRFSA_ATTR_IF_CONDITIONING_DOWN_CONVERSION_ENABLED](#chmtopic195) attribute set to NIRFSA\_VAL\_ENABLED)|30 kHz|
||>30 kHz and ≤400 kHz|400 kHz|
||>400 kHz and ≤1.4 MHz|1.4 MHz|
||>1.4 MHz and ≤5 MHz|5 MHz|
||>5 MHz and ≤20 MHz|20 MHz|
||>20 MHz (NIRFSA\_ATTR\_SIGNAL\_CONDITIONING\_ENABLED attribute set to NIRFSA\_VAL\_SIGNAL\_CONDITIONING\_BYPASSED)|Bypass|
|PXIe-5668|≤300 kHz|300 kHz|
||>300 kHz and ≤5 MHz|5 MHz|
||>5 MHz and ≤100 MHz|100 MHz|
||>100 MHz and ≤320 MHz|320 MHz|
||>320 MHz and ≤400 MHz|(high band) 765 MHz|
|||(low band) 320 MHz|

| :- | :- |


|![](Aspose.Words.b68c45c1-2828-4bd2-98fb-cbcc2a3c1c10.001.png)|**Note**  At frequencies greater than 3.6 GHz, the PXIe-5605 provides a typical bandwidth of 47 MHz at –6 dB with the preselector enabled. The NIRFSA\_ATTR\_FFT\_WIDTH attribute can override the typical bandwidth of the PXIe-5605 up to 57 MHz using an external digitizer and up to 50 MHz or 25 MHz depending on the PXIe-5622 digitizer option you purchased. The increase in bandwidth results in faster signal acquisitions, but amplitude accuracy is decreased for spectrum acquisitions, and magnitude and phase accuracy is decreased for I/Q acquisitions. National Instruments does not guarantee device specifications if you set the NIRFSA\_ATTR\_FFT\_WIDTH attribute greater than the warranted instantaneous bandwidth specification.|
| :- | :- |


|![](Aspose.Words.b68c45c1-2828-4bd2-98fb-cbcc2a3c1c10.001.png)|**Note**  When using the PXIe-5606, the 765 MHz IF filter is only available at center frequencies of 3.6 GHz and above.|
| :- | :- |
**Default Value**: N/A 

**Supported Devices**: PXIe-5663/5663E/5665/5667/5668
# **NIRFSA\_ATTR\_SMOOTH\_SPECTRUM\_ENABLED**
## **Specific Attribute** 

|**Data<br>type**|**Access**|**High Level Functions**|
| :- | :- | :- |
|ViInt32|R/W|None|
## **Description**
Specifies that an optimized IF filtering selection is made at different spectrum frequency ranges during spectrum acquisition.

The IF filter used depends on the configured RF center frequency, as shown in the following table.

|**Center Frequency**|**IF Filter**|
| :-: | :-: |
|≥20 Hz and <80 MHz|300 kHz|
|≥80 MHz|50 MHz|


|![](Aspose.Words.b68c45c1-2828-4bd2-98fb-cbcc2a3c1c10.001.png)|**Note**  Setting this attribute to **Enabled** prevents you from setting [NIRFSA_ATTR_IF_FILTER_BANDWIDTH](#chmtopic184) or [NIRFSA_ATTR_DEVICE_INSTANTANEOUS_BANDWIDTH](#chmtopic206).|
| :- | :- |
**Defined Values:**


|NIRFSA\_VAL\_DISABLED|The attribute is disabled.|
| :- | :- |
|NIRFSA\_VAL\_ENABLED|The attribute is enabled.|
**Default Value**: NIRFSA\_VAL\_DISABLED

**Supported Devices**: PXIe-5665/5668
# **NIRFSA\_ATTR\_SUBSPAN\_OVERLAP**
## **Specific Attribute** 

|**Data<br>type**|**Access**|**High Level Functions**|
| :- | :- | :- |
|ViReal64|R/W|N/A|
## **Description**
Specifies the amount of overlap between consecutive subspans in a multispan acquisition. Overlapping subspans can reduce the power level of spurs in acquired data. The value you specify determines the amount of shift as a percentage of subspan width.

Specifying a value of 0 disables subspan overlap. In this case, NI-RFSA uses either a single-span acquisition or a multispan acquisition without overlap, depending on the frequency range requested and the current device settings.

Specifying a value greater than 0 causes NI-RFSA to use a multispan acquisition with the specified overlap even in situations in which it would normally use a single-span acquisition. NI-RFSA acquires data within the overlapped percentage and uses the minimum of the acquired values.

|![](Aspose.Words.b68c45c1-2828-4bd2-98fb-cbcc2a3c1c10.001.png)|**Note** NI-RFSA may apply further shifts to the specified value to accommodate fixed-frequency edges of components such as preselectors.|
| :- | :- |
**Valid Values**: 

**PXIe-5665/5668**: 0 to <100

**PXIe-5820/5830/5831/5832/5840/5841**: 0

**Default Value**: 0

**Supported Devices:** PXIe-5665/5668, PXIe-5820/5830/5831/5832/5840/5841
# Fetch

# **NIRFSA\_ATTR\_FETCH\_RELATIVE\_TO**
## **Specific Attribute** 

|**Data<br>type**|**Access**|**High Level Functions**|
| :- | :- | :- |
|ViInt32|R/W|None|
## **Description**
Specifies the reference location within the acquired record from which to begin fetching.

**Defined Values:**


|NIRFSA\_VAL\_MOST\_RECENT\_SAMPLE (700)|Fetching occurs relative to the most recently acquired data. The value of the [NIRFSA_ATTR_FETCH_OFFSET](#chmtopic234) attribute must be negative.|
| :- | :- |
|NIRFSA\_VAL\_FIRST\_SAMPLE (701)|Fetching occurs at the first sample acquired by the device. If the device wraps its buffer, the first sample is no longer available. In this case, NI-RFSA returns an error if the fetch offset is in the overwritten data.|
|NIRFSA\_VAL\_REF\_TRIGGER (702)|Fetching occurs relative to the Reference Trigger. This value behaves like NIRFSA\_VAL\_FIRST\_SAMPLE if no Reference Trigger is configured.|
|NIRFSA\_VAL\_FIRST\_PRETRIGGER\_SAMPLE (703)|Fetching occurs relative to the first pretrigger sample acquired.|
|NIRFSA\_VAL\_CURRENT\_READ\_POSITION (704)|Fetching occurs after the last fetched sample.|
**Default Value**: N/A 

**Supported Devices**: PXIe-5644/5645/5646, PXI-5661, PXIe-5663/5663E/5665/5667/5668, PXIe-5820/5830/5831/5832/5840/5841
# **NIRFSA\_ATTR\_FETCH\_OFFSET**
## **Specific Attribute** 

|**Data<br>type**|**Access**|**High Level Functions**|
| :- | :- | :- |
|ViInt64|R/W|None|
## **Description**
Specifies the offset relative to the position specified by the [NIRFSA_ATTR_FETCH_RELATIVE_TO](#chmtopic233) attribute from which to start fetching data. Offset can be a positive or negative value.

**Default Value**: 0 

**Supported Devices**: PXIe-5644/5645/5646, PXI-5661, PXIe-5663/5663E/5665/5667/5668, PXIe-5820/5830/5831/5832/5840/5841
# **NIRFSA\_ATTR\_RECORDS\_DONE**
## **Specific Attribute** 

|**Data<br>type**|**Access**|**High Level Functions**|
| :- | :- | :- |
|ViInt64|RO|None|
## **Description**
Returns the number of records the RF vector signal analyzer has acquired.

**Default Value**: N/A 

**Supported Devices**: PXIe-5644/5645/5646, PXI-5661, PXIe-5663/5663E/5665/5667/5668, PXIe-5820/5830/5831/5832/5840/5841
# **NIRFSA\_ATTR\_DATA\_TRANSFER\_MAXIMUM\_BANDWIDTH**
## **Specific Attribute** 

|**Datatype**|**Access**|**High Level Functions**|
| :- | :- | :- |
|ViReal64|R/W|None|
## **Description**
Specifies the maximum bandwidth that the device can consume. 

|![Note](Aspose.Words.b68c45c1-2828-4bd2-98fb-cbcc2a3c1c10.001.png)|**Note**  The NI device limits itself to transfer fewer bytes per second on the PCI Express bus than the value you specify for this attribute.|
| :- | :- |
**Default Value**: N/A 

**Supported Devices:** PXI-5661, PXIe-5663/5663E/5665
# **NIRFSA\_ATTR\_DATA\_TRANSFER\_BLOCK\_SIZE**
## **Specific Attribute** 

|**Data<br>type**|**Access**|**High Level Functions**|
| :- | :- | :- |
|ViInt32|R/W|None|
## **Description**
Specifies the maximum number of samples to transfer at one time from the device to host memory. Increasing this number should result in better fetching performance because the driver does not need to restart the transfers as often. However, increasing this number may increase the amount of page-locked memory required from the system.

**Default Values**:

**PXIe-5668**—0x2,000,000

**All Other Devices**—0x400,000

**Supported Devices:** PXI-5661, PXIe-5663/5663E/5665/5667/5668
# **NIRFSA\_ATTR\_HOST\_DMA\_BUFFER\_SIZE**
## **Specific Attribute** 

|**Data<br>type**|**Access**|**High Level Functions**|
| :- | :- | :- |
|ViInt64|R/W|None|
## **Description**
Specifies the size of the DMA buffer in computer memory, in bytes. To set this attribute, the NI-RFSA device must be in the Configuration state.

A sufficiently large host DMA buffer improves performance by allowing large fetches to be transferred more efficiently.

**Default Value:** 8 MB

**Supported Devices**: PXI-5820/5830/5831/5840/5841
# Advanced

# **NIRFSA\_ATTR\_DOWNCONVERTER\_FREQUENCY\_OFFSET\_MODE**
## **Specific Attribute**

|**Data<br>type**|**Access**|**High Level Functions**|
| :- | :- | :- |
|ViInt32|R/W|None|
## **Description**
Specifies whether to allow NI-RFSA to select the downconveter frequency offset. You can either set an offset yourself or let NI-RFSA select one for you.

Placing the downconverter center frequency outside the bandwidth of your input signal can help avoid issues such as LO leakage. 

To set an offset yourself, set this attribute to NIRFSA\_VAL\_AUTOMATIC or NIRFSA\_VAL\_USER\_DEFINED, and set either the [NIRFSA_ATTR_DOWNCONVERTER_CENTER_FREQUENCY](#chmtopic240) or the [NIRFSA_ATTR_DOWNCONVERTER_FREQUENCY_OFFSET](#chmtopic374) attributes.

To allow NI-RFSA to automatically select the downconverter frequency offset, set this attribute to NIRFSA\_VAL\_AUTOMATIC or NIRFSA\_VAL\_ENABLED and configure the [NIRFSA_ATTR_SIGNAL_BANDWIDTH](#chmtopic208) attribute to describe your expected input signal. The signal bandwidth must be no greater than half the specified value of the [NIRFSA_ATTR_DEVICE_INSTANTANEOUS_BANDWIDTH](#chmtopic206) attribute, minus a device-specific guard band. Do not set the NIRFSA\_ATTR\_DOWNCONVERTER\_CENTER\_FREQUENCY or NIRFSA\_ATTR\_DOWNCONVERTER\_FREQUENCY\_OFFSET attributes. If all conditions are met, NI-RFSA places the downconverter center frequency outside the signal bandwidth. Set this attribute to NIRFSA\_VAL\_ENABLED if you want to receive an error any time NI-RFSA is unable to apply automatic offset.

When you set an offset yourself or do not use an offset, the reference frequency for gain is near the downconverter center frequency, and NIRFSA\_ATTR\_DOWNCONVERTER\_FREQUENCY\_OFFSET\_MODE returns NIRFSA\_VAL\_USER\_DEFINED. When NI-RFSA automatically sets an offset, the reference frequency for gain is the [I/Q carrier frequency](#chmtopic207), and NIRFSA\_ATTR\_DOWNCONVERTER\_FREQUENCY\_OFFSET\_MODE returns NIRFSA\_VAL\_ENABLED. Refer to the specifications document for your device for more information about gain, flatness, and reference frequencies.

|![Note](Aspose.Words.b68c45c1-2828-4bd2-98fb-cbcc2a3c1c10.001.png)|**Note**  Below 120 MHz, the PXIe-5841 does not use an LO and NIRFSA\_VAL\_ENABLED is unavailable. Refer to the *PXIe-5841 Automatic Frequency Offset* topic for more information about using an automatic offset with an external LO.|
| :- | :- |
**Defined Values:**


|NIRFSA\_VAL\_ENABLED (1901)|NI-RFSA places the downconverter center frequency outside of the signal bandwidth if the NIRFSA\_ATTR\_SIGNAL\_BANDWIDTH attribute has been set and can be avoided. NI-RFSA returns an error if the NIRFSA\_ATTR\_SIGNAL\_BANDWIDTH attribute has not been set, or if the signal bandwidth is too large.|
| :- | :- |
|NIRFSA\_VAL\_AUTOMATIC (1903)|NI-RFSA places the downconverter center frequency outside of the signal bandwidth if the NIRFSA\_ATTR\_SIGNAL\_BANDWIDTH attribute has been set and can be avoided.|
|NIRFSA\_VAL\_USER\_DEFINED (1904)|NI-RFSA uses the offset that you specified with the NIRFSA\_ATTR\_DOWNCONVERTER\_FREQUENCY\_OFFSET or NIRFSA\_ATTR\_DOWNCONVERTER\_CENTER\_FREQUENCY attributes.|
**Default Value:** NIRFSA\_VAL\_AUTOMATIC

**Supported Devices**: PXIe-5830/5831/5832/5841

**Related Topics**

PXIe-5830 Automatic Frequency Offset

PXIe-5831/5832 Automatic Frequency Offset

PXIe-5841 Automatic Frequency Offset
# **NIRFSA\_ATTR\_DOWNCONVERTER\_CENTER\_FREQUENCY**
## **Specific Attribute** 

|**Data<br>type**|**Access**|**High Level Functions**|
| :- | :- | :- |
|ViReal64|R/W|None|
## **Description**
Enables in-band retuning and specifies the current frequency, in hertz (Hz), of the RF downconverter. If you set this attribute, any measurements outside the instantaneous bandwidth of the device are invalid. To disable in-band retuning, reset the attribute or call the niRFSA_ResetDevice function.

After you set this attribute, the downconverter is locked to that frequency until the value is changed or the attribute is reset. Locking the downconverter to a fixed value allows frequencies within the instantaneous bandwidth of the downconverter to be measured with minimal overhead, decreasing tuning time.

**Valid Values**: Any supported tuning frequency of the device

**PXIe-5820**: The only valid value for this attribute is 0 Hz.

**Default Value**: 

**PXIe-5694**: The default value for the PXIe-5694 is 193.6 MHz unless you set the [NIRFSA_ATTR_SIGNAL_CONDITIONING](#chmtopic205) attribute to NIRFSA\_VAL\_SIGNAL\_CONDITIONING\_BYPASSED, in which case the default value is 187.5 MHz.

**All other devices**: The carrier frequency or spectrum center frequency. NI-RFSA sets this attribute to the default value based on the value of the [NIRFSA_ATTR_ACQUISITION_TYPE](#chmtopic148) attribute.

**Supported Devices**: PXIe-5601/5603/5605/5606 (external digitizer mode), PXIe-5644/5645/5646, PXIe-5663/5663E/5665/5667/5668, PXIe-5694, PXIe-5820/5830/5831/5832/5840/5841
# **NIRFSA\_ATTR\_IF\_OUTPUT\_FREQUENCY**
## **Specific Attribute** 

|**Data<br>type**|**Access**|**High Level Functions**|
| :- | :- | :- |
|ViReal64|RO|None|
## **Description**
Returns the center frequency of the IF output signal that corresponds to the configured RF center frequency.

The downconverter translates the RF input frequency to the IF output frequency by mixing it with the LO signal. The nominal values for the IF output frequency are shown in the following table.

|**Downconverter**|**Nominal IF Output Frequency**|
| :-: | :-: |
|PXI-5600|15 MHz|
|PXIe-5601|53 MHz or 187.5 MHz|
|PXIe-5603|187.5 MHz or 199 MHz|
|PXIe-5605|187.5 MHz, 190 MHz, or 199 MHz|
|PXIe-5606|187.5 MHz, 190 MHz, 199 MHz, 507.5 MHz, or 730 MHz|
|PXIe-5694|<p>[NIRFSA_ATTR_SIGNAL_CONDITIONING_ENABLED](#chmtopic205) set to NIRFSA\_VAL\_SIGNAL\_CONDITIONING\_ENABLED and [NIRFSA_ATTR_IF_CONDITIONING_DOWN_CONVERSION_ENABLED](#chmtopic195) set to NIRFSA\_VAL\_DISABLED: 193.6 MHz </p><p>NIRFSA\_ATTR\_IF\_CONDITIONING\_DOWN\_CONVERSION\_ENABLED set to NIRFSA\_VAL\_ENABLED: 21.4 MHz</p><p>NIRFSA\_ATTR\_SIGNAL\_CONDITIONING\_ENABLED set to NIRFSA\_VAL\_SIGNAL\_CONDITIONING\_BYPASSED: 162.5 MHz to 212.5 MHz</p>|
The coarse nature of the LO settings can cause the downconverter to be unable to tune to the exact LO frequency that would produce the nominal IF output frequency. Any coercion in the actual LO frequency results in the IF output frequency being slightly off from the nominal value.

Additionally, if you use the [NIRFSA_ATTR_DOWNCONVERTER_CENTER_FREQUENCY](#chmtopic240) and [NIRFSA_ATTR_LO_FREQUENCY](#chmtopic176) attributes to program the downconverter, the IF output frequency could vary from the nominal value. NI-RFSA adjusts the acquired spectrum or I/Q data for the difference between nominal and actual IF output frequency. If you use an external digitizer with a RF downconverter, use this attribute to specify the actual IF output frequency. 

**Default Value**: N/A 

**Supported Devices**:PXI-5600, PXIe-5601/5603/5605/5606 (external digitizer mode), PXI-5661, PXIe-5663/5663E/5665/5667/5668, PXIe-5694
# **NIRFSA\_ATTR\_ALLOW\_OUT\_OF\_SPECIFICATION\_USER\_SETTINGS**
## **Specific Attribute**

|**Data<br>type**|**Access**|**High Level Functions**|
| :- | :- | :- |
|ViInt32|R/W|None|
## **Description**
Enables or disables warnings and errors when you set frequency, power, or bandwidth values beyond the limits of the NI-RFSA device specifications. When you set this attribute to NIRFSA\_VAL\_ENABLED, the driver does not report out-of-specification warnings and errors.

**Defined Values:**


|NIRFSA\_VAL\_DISABLED|The attribute is disabled.|
| :- | :- |
|NIRFSA\_VAL\_ENABLED|The attribute is enabled.|
**Default Value**: NIRFSA\_VAL\_DISABLED

**Supported Devices:** PXIe-5820/5830/5831/5840/5841
